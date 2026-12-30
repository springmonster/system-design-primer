# Q&A-第四章：设计一个限流器

> 配套书：`System Design Interview by Alex Xu` 第四章 DESIGN A RATE LIMITER（PDF 第 52–70 页，markdown 第 755–1199 行）。
> 素材与查证底稿：`Q&A/notes/` 下 3 份查证文件（算法与 Redis 实现 / 分布式与故障 / HTTP 契约与容量）、`Q&A/.scratch/第四章-fragments.md`、`Q&A/notes/第四章-术语沉淀.md`。
> 链接检查日期：2026-12-30（正文 19 个链接全部 HTTP 200；未访问到的列在附录 B）。

## 怎么读这篇文档

这一章书里讲得很顺：五个算法、一个 Redis、几张架构图。但它有三个盲区：一是列了清单不给「默认选哪个」，而业界的默认答案和书暗示的不一样；二是每张图都只画正常路径——Redis 挂了、时钟歪了、队列满了，一概没有；三是它属于估算类章节（§10）却一个容量数字都没算。本文把 10 个问题按「书中在哪 → 问题是什么 → 图示审查 → 名词 → 可选方案 → 最佳实践 → 伪代码」展开，17 张图全部 OCR 审查（模型看不了图，以 OCR 为准）。和前两章的交叉点：第一章缺数字、第二章缺应用，本章是「新组件加进热路径要付多少代价」——读完你应该能回答「10k QPS 要几台 Redis、几台网关、Redis 挂了放行还是拒绝」。

## 一句话结论速查

| # | 书中遗留问题 | ⭐ 最佳实践 | 不建议默认用 |
|---|---|---|---|
| 1 | 五种算法列了优缺点，没给「怎么选」 | 默认滑动窗口计数器；要突发/配额换令牌桶；低 QPS 高价值端点才用滑动窗口日志 | 照书暗示默认令牌桶；把 Shopify 当「排队式漏桶」 |
| 2 | INCR+EXPIRE 两步非原子、读-改-写竞态只甩链接 | Lua 把 INCR+判断+EXPIRE 绑成一步（Redis 官方写法） | 应用侧 GET 再 SET 回去；分布式锁 |
| 3 | 滑动窗口日志内存没量化，被拒也记时间戳 | 默认换滑动窗口计数器（两个数字）；被拒走惩罚期不存时间戳 | 每请求存时间戳 + 被拒也存 |
| 4 | 多机房只讲两句，时钟偏移和「各算各的」没提 | 按 PoP 分额度本地计数；Lua 用 Redis TIME；对外只给相对秒数 | 全局强一致计数 |
| 5 | 令牌桶两个参数「难调」没方法 | refill = 压测容量 × 0.75，bucket = refill × 突发秒数；影子模式跑一周再开 | 拍脑袋写死；后台 refiller 线程 |
| 6 | 需求写了「高容错」，设计图没画 Redis 挂了 | 超时 50 ms + 端点分级（登录/支付 fail-closed，其余 fail-open）+ Sentinel + kill switch | 一律 fail-closed；图 4-16 的单 Redis |
| 7 | 429 的头是非标拼法，Retry-After 没提 | 429 + `Retry-After: <秒>` + `RateLimit: "p";a=剩余;w=秒`，过渡期双发 X-RateLimit-* | `X-Ratelimit-Retry-After`；Reset 用时间戳 |
| 8 | 放哪一层只给四条「看情况」 | 纵深三层：边缘 IP 粗限 → 网关租户配额 → 服务内业务规则 | 客户端限流；只画一层 |
| 9 | 限流器自身容量零估算（§10） | 算三笔账（Redis ops/s、内存、延迟）再反推：10k QPS → 1 主 2 副 + 2 网关 | 不算就上；100k QPS 还同步查 Redis |
| 10 | 排队的请求去哪了（背压，§11 整类缺失） | 默认快速失败 429；可等的请求用有界队列 + 超时；饱和时 load shedding 503 | 图 4-13 的无界 message queue |

## 名词与缩写速查

| 术语 | 一句话解释 | 参考 |
|---|---|---|
| 限流器（Rate Limiter） | 控制「一个客户端一段时间内最多发多少请求」，三要素：按谁算、多长窗口、超过怎么办 | [Cloudflare](https://developers.cloudflare.com/waf/rate-limiting-rules/) |
| 令牌桶（Token Bucket） | 桶里攒令牌、按速率补；请求拿一个令牌，没令牌就拒。参数：桶容量（突发）、补充速率（平均） | [AWS API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html) |
| 漏桶（Leaky Bucket） | 一个词两义：**计量式**（桶满即拒、允许突发，Shopify/nginx/Cloudflare）和**队列式**（排队等处理，本书 p.58） | [Shopify](https://shopify.dev/docs/api/usage/limits) |
| 固定窗口计数器 | 时间切格子、每格一个计数器；边界放过 2 倍、整点踩踏 | 本书 p.59 |
| 滑动窗口日志 | 每请求存时间戳，最精确、最吃内存 | [ClassDojo](https://engineering.classdojo.com/blog/2015/02/06/rolling-rate-limiter/) |
| 滑动窗口计数器 | 只存「上一窗口 + 本窗口」两个数加权估算；Cloudflare 实测误判 0.003% | [Cloudflare 博客](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/) |
| 惩罚期（mitigation timeout） | 触限后固定封一段时间，不管后续速率；对应「被拒也计数」 | [Cloudflare](https://developers.cloudflare.com/waf/rate-limiting-rules/) |
| 读-改-写竞态 | 两个进程同时读旧值、各自加一、互相覆盖 | 本书 p.66 图 4-14 |
| 先写后判（set-then-get） | 先 INCR 拿新值再判断，INCR 本身原子 | [Redis INCR](https://redis.io/docs/latest/commands/incr/) |
| Lua 脚本（Redis EVAL） | 多条命令送服务端一次执行、不插队，限流原子化的标准写法 | [Redis EVAL](https://redis.io/docs/latest/commands/eval/) |
| INCR / EXPIRE / MULTI | 加一 / 设过期 / 事务打包；分开发不原子，INCR 后崩会让 key 永生 | [Redis INCR](https://redis.io/docs/latest/commands/incr/) |
| Sorted Set（ZSET） | 按 score 排序的集合，时间戳做 score 实现滑动窗口日志 | [ClassDojo](https://engineering.classdojo.com/blog/2015/02/06/rolling-rate-limiter/) |
| 粘性会话（Sticky Session） | 同一客户端总打同一台限流器；书和 Kong 都说不推荐 | 本书 p.67 |
| 最终一致性 | 各节点先各记各的、过一会同步；额度最多放大「同步间隔 × 节点数 × 单节点速率」 | [Kong](https://developer.konghq.com/plugins/rate-limiting-advanced/) |
| 过限 key 本地缓存 | 已超限的 key 在网关内存记一下，后续不再查 Redis | [Lyft ratelimit](https://github.com/envoyproxy/ratelimit) |
| 时钟偏移（Clock Skew） | 不同机器「现在」不一样，还会回拨；IETF 限流头草案因此不用绝对时间戳 | [IETF draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/) |
| NTP / 闰秒涂抹 | 机器时钟对齐协议；云厂商把闰秒摊到一天里避免倒退 | [AWS Time Sync](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/set-time.html) |
| fail-open / fail-closed | 依赖挂了是放行还是拒绝；Stripe、Envoy 默认 fail-open | [Stripe](https://stripe.com/blog/rate-limiters) / [Envoy](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/rate_limit_filter) |
| 本地降级 | Redis 断了改节点内存计数、恢复后同步（Kong） | [Kong](https://developer.konghq.com/plugins/rate-limiting-advanced/) |
| PoP（Point of Presence） | 云厂商的边缘接入点；anycast 让同一 IP 总落同一 PoP | [Cloudflare 博客](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/) |
| Redis Sentinel / Cluster | 主挂自动切换 / 按 16384 槽分片 | [Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/) |
| 429 Too Many Requests | RFC 6585 定义；MAY 带 Retry-After；被攻击时可直接断连 | [RFC 6585 §4](https://www.rfc-editor.org/rfc/rfc6585) |
| Retry-After / delay-seconds | RFC 9110 §10.2.3 标准头，告诉客户端等几秒 | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) |
| RateLimit 头（IETF 草案） | `RateLimit: "p";a=剩余;w=秒`；2026-11 仍 draft-12 非 RFC | [draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/) |
| API Gateway | 所有 API 的统一入口，顺手做鉴权、限流；限流放这里 = 一处配置、成必经点 | [Kong 博客](https://konghq.com/blog/engineering/how-to-design-a-scalable-rate-limiting-algorithm) |
| 影子模式（Shadow / Dry Run） | 规则只记指标不真拦，看误拦率再开 | [nginx](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) |
| 背压（Backpressure） | 下游忙不过来时把「慢」传回上游；限流是最粗暴的背压 | [Kong throttling](https://developer.konghq.com/plugins/rate-limiting-advanced/) |
| 负载脱落（Load Shedding） | 系统吃紧时主动丢低优先级请求保关键请求 | [Stripe](https://stripe.com/blog/rate-limiters) |

## 图示审查表

17 张图全部用 tesseract OCR 提取文字后审查（默认 psm 3 + psm 11 复核；图 4-11 另做词级置信度）。请以 OCR 结果为准自行复核。

| 图 | 页 | OCR 读到的内容 | 问题 | 影响 |
|---|---|---|---|---|
| 4-1 | p.53 | Client → HTTP request → 服务器（内含 rate limiter）→ API Servers | 没画计数器存哪；无失败路径 | 读者不知道状态放哪，也不知道 Redis 挂了怎么办 |
| 4-2 | p.53 | Client → Rate limiter → API Servers | 中间件成必经点，没画它挂了/容量 | → 问题 6、8、9 |
| 4-3 | p.54 | 3 请求，2 过、1 → "429: Too many requests" | 只画状态码，没画 p.64 要求的响应头 | → 问题 7 |
| 4-4 | p.55 | refiller → bucket（容量 4）→ overflow | ⚠️ 独立「refiller」暗示后台线程；真实实现是惰性计算 | → 问题 5 |
| 4-5 | p.56 | requests → enough tokens? no → drop；yes → go through | 「drop」没说是回 429 还是静默丢 | 影响客户端体验 |
| 4-6 | p.57 | 1:00:00 start 4；1:00:05 start 3，3 pass；1:00:20 start 0，dropped；1:01:00 4 refilled at 1 minute interval | 与正文一致；但「整分钟批量补」与「每秒补充」的连续速率不是一回事 | 读者以为 refill 是离散事件 |
| 4-7 | p.58 | requests → queue full? no → drop；yes → queue → processed at fixed rate | 没画等多久超时、队满回什么 | → 问题 10 |
| 4-8 | p.59 | 1:00:00–1:00:04 每秒 3 successful，多出 rate limited | 与正文一致 | — |
| 4-9 | p.59 | 2:00:00 / 2:01:00 / 2:02:00，10 requests 跨窗口 | 与正文一致；OCR 没抓到「5」刻度，需人工复核 | — |
| 4-10 | p.60 | Allow 2 requests per minute；1:00:01、1:00:30、1:00:50、1:01:40 | 与正文一致；被拒的 1:00:50 仍留在 log——惩罚语义被画成唯一做法 | → 问题 3 |
| 4-11 | p.61 | **"Rate limit: 5 requests/min"**（置信度 91.6%）、previous/current minute | ⚠️ 正文说 7 requests/min；按 5 算 3+5×0.7=6.5>5 应拒绝，正文结论「can go through」不成立 | 图文矛盾，需人工复核 |
| 4-12 | p.62 | Client → Rate limiter middleware → API Servers；middleware ↔ Redis | 正文是读-改-写三步，正是 4-14 竞态的根源；无 Redis 失败分支 | → 问题 2、6 |
| 4-13 | p.65 | Workers → CACHE（Cached rules）；success → API Servers；rate limited → Redis → "option ?" 429 request dropped；Message queue | OCR 只抓到一个 option 标签（读作 "option 4"，疑为 "option 1"），第二个未抓到，需复核；Redis 单点；队列无深度上限；无故障分支 | → 问题 6、10 |
| 4-14 | p.66 | Original 3；request 1、2 都 read 3；check_and_increment → 4；"Counter should be: 5" | 与正文一致；「check_and_increment」名字像原子操作却仍竞态 | 读者以为叫这名就安全 |
| 4-15 | p.67 | 左：Client 1→RL1，Client 2→RL2；右：两 client → 两 RL | 与正文一致；没画无同步的后果（额度翻倍） | — |
| 4-16 | p.67 | Client 1/2 → RL 1/2 → Redis（单个） | ⚠️ 单 Redis = SPOF，与 p.52「High fault tolerance」矛盾；无副本、无故障分支 | → 问题 6 |
| 4-17 | p.68 | Cloudflare edge 地图（source [10]），194 edge 2020 | 静态地图；没画 edge 间计数怎么同步、时钟怎么对齐；2020 数据 | → 问题 4 |

![图 4-11：滑动窗口计数器。图上标签是 "Rate limit: 5 requests/min"（已放大字形确认为 5），与正文 7 矛盾](../markdown/assets/p061-img01.png)

![图 4-16：集中式 Redis。两个限流器共用一个 Redis，无副本、无故障分支](../markdown/assets/p067-img01.png)

## 问题 1：五种算法列了优缺点，没给「怎么选」

**书中在哪**：p.54–61，图 4-4 到 4-11；全章唯一的选择提示在 p.69 监控节「flash sale → token bucket is a good fit」。

**问题是什么**：书用 8 页讲五种算法，每种都给 pros/cons，最后只说「understanding them at high-level helps to choose the right algorithm」——拿到需求仍不知道选哪个。还有一个术语坑：书把「漏桶」定义成 FIFO 队列排队处理（p.58），并把 Shopify 当例子；但 Shopify 文档里的 leaky bucket 是「请求进桶、按速率漏出、桶满即拒、允许突发」——和令牌桶是同一个东西，根本不排队。Kong 和 Cloudflare 的「默认答案」也不是令牌桶，是滑动窗口计数器。

**图示审查**：图 4-4（p.55）画了一个独立的「refiller」持续往桶里放令牌——真实实现没有这个线程，几百万用户每人一个桶、每次补充写一次 Redis 扛不住（ClassDojo 原话），都是请求到来时按「上次补充时间戳」惰性算。图 4-11 正文说 7 requests/min，图上标签是 5（OCR 置信度 91.6%，再把该字形放大逐像素核对，有中横和底部弯钩，确认是 5 不是 7）：按 5 算，3 + 5 × 0.7 = 6.5 > 5 应拒绝，正文「can go through」就不成立。这是书自身的图文矛盾，以正文 7 为准理解公式即可。

**名词先看懂**：令牌桶、漏桶（两种）、固定窗口、滑动窗口日志、滑动窗口计数器、惩罚期——见名词速查表。

**可选方案**（三类框架：解决 = 选对算法；绕开 = 分层各用一种；消除 = 交给网关默认）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 滑动窗口计数器做默认 | 业界通用（主流） | 两个数字近似滚动窗口；Kong、Cloudflare 默认 | 假设上一窗口均匀分布，误差约 6%（Cloudflare 4 亿样本） | 绝大多数 API 保护 |
| 令牌桶 + 惰性补充 | 业界通用（主流） | 请求到来时按时间差算令牌，无后台线程；AWS、Stripe 在用 | 两个参数要调（见问题 5） | 要允许突发、按租户配额 |
| 队列式漏桶（nginx 式 burst） | 业界通用（特定场景） | 超速请求延迟处理，超 burst 才拒 | 持有连接占内存 | 「稍等也能接受」的请求、整形出站流量 |
| 固定窗口计数器 | 过渡方案 | 每格一个计数器，一行 INCR 搞定 | 边界 2 倍突发 + 整点踩踏 | 原型、内部工具、按天配额 |
| 滑动窗口日志 | 业界通用（特定场景） | 每请求存时间戳，精确 | 内存随请求数线性涨（见问题 3） | 低 QPS 高价值端点：登录、支付、验证码 |
| 分层各用一种（绕开类） | 业界通用（主流） | 边缘固定窗口粗限、网关滑动窗口、服务内令牌桶 | 三处配置要一致 | 大型系统 |
| 不选，用网关默认（消除类） | 业界通用（主流） | 直接用 Kong/Cloudflare/AWS 的默认滑动窗口 | 算法不可定制 | 小团队、标准 API |

**⭐ 最佳实践**：默认滑动窗口计数器；需要「允许短时突发」或「按租户分配配额」时换令牌桶；只有登录/支付这类「一次都不能多」的低 QPS 端点才用滑动窗口日志；队列式漏桶只用于整形出站流量。选之前问三个问题：要精确还是要便宜？要不要允许突发？超限是拒还是等？答案唯一指向算法。

**伪代码（最佳实践：三问选算法）**：

```text
function choose_algorithm(requirement):
    if requirement.unknown:                            # 失败路径：需求不清，取最通用默认
        return "sliding_window_counter"
    if requirement.action == "queue":                  # 超限想等一等再处理
        return "leaky_bucket_queue(burst=N)"           # nginx 式，有界队列
    if requirement.exact and requirement.qps < 100:    # 低 QPS + 一次都不能多
        return "sliding_window_log"                    # 登录/支付/验证码
    if requirement.allow_burst or requirement.per_tenant_quota:
        return "token_bucket(lazy_refill)"             # 惰性补充，无后台线程
    return "sliding_window_counter"                    # 默认：两个数字，误差约 6%
```

**延伸阅读**：[Kong：How to Design a Scalable Rate Limiting Algorithm](https://konghq.com/blog/engineering/how-to-design-a-scalable-rate-limiting-algorithm)、[Cloudflare：How we built rate limiting](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)、[Shopify API limits](https://shopify.dev/docs/api/usage/limits)。

## 问题 2：INCR + EXPIRE 两步不是原子的，读-改-写竞态书里只甩了链接

**书中在哪**：p.62 图 4-12 与「INCR / EXPIRE」两命令描述；p.65–66 竞态节 + 图 4-14。

**问题是什么**：书说 Redis「offers two commands: INCR and EXPIRE」，图 4-12 的文字是「fetches the counter… increments the counter and saves it back」——三步读-改-写，两个请求同时读到 3、各写 4，应该是 5（图 4-14 自己画出了这个 bug）。书给的解法只有「Lua script and sorted sets」两句加两个链接，一行代码没有。还有一个书没提的坑：INCR 和 EXPIRE 分开发，INCR 成功后进程崩了、EXPIRE 没发，这个 key 永不过期——用户永久被封。Redis 官方文档自己写着「In the above code there is a race condition… the key will be leaked」。

**图示审查**：图 4-12（p.62）只画了「middleware ↔ Redis」一根线，没画读、判、写是三次往返；图 4-14 把「check_and_increment」画成一个框，名字像原子操作却仍然竞态——正确画法应拆成 read → check → write 并标出两线程交错点。

![图 4-12：高层架构。middleware 与 Redis 之间没画出读-改-写三步，也没有失败分支](../markdown/assets/p062-img01.png)

**名词先看懂**：读-改-写竞态、先写后判、Lua 脚本、INCR/EXPIRE/MULTI——见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| Lua 脚本一次执行（解决类） | 业界通用（主流） | INCR + 判断 + EXPIRE 写进一个脚本，Redis 单线程保证不插队 | 要懂一点 Lua；Cluster 下 key 必须同槽 | 所有 Redis 集中计数 |
| MULTI/EXEC 事务（解决类） | 业界通用（主流） | 把 INCR 和 EXPIRE 包进一个事务（Redis 官方 rate limiter 1） | 只能包固定命令，不能「按结果分支」 | 固定窗口 |
| 先 INCR 再判断（绕开类） | 业界通用（主流） | 先加一拿返回值，超限就拒并 DECR 回滚（Kong「set-then-get」） | 多一次 DECR；回滚竞态无害 | 不想写 Lua 的团队 |
| 分布式锁 | 不推荐 | 每个 key 加锁再读改写 | 锁是瓶颈，书和 Kong 都明说慢 | 不建议 |
| 本地单线程计数（消除类） | 业界通用（特定场景） | 单实例进程内计数，根本不需要跨进程原子 | 多实例不准（见问题 4） | 单机、原型 |

**⭐ 最佳实践**：固定窗口用 Lua 把 INCR + EXPIRE + 判断绑成一步（Redis 官方给的就是这个）；更复杂的窗口用 sorted set 或哈希 + Lua。永远不要从应用侧 GET 再 SET 回去。

**伪代码（最佳实践：Lua 固定窗口，原子 + 失败路径）**：

```text
-- Redis Lua（EVAL）：KEYS[1]=计数 key，ARGV[1]=窗口秒数，ARGV[2]=上限
local current = redis.call("INCR", KEYS[1])
if current == 1 then                              -- 第一个请求：设过期，防 key 永生
    redis.call("EXPIRE", KEYS[1], ARGV[1])
end
if current > tonumber(ARGV[2]) then               -- 失败路径：超限
    return {0, redis.call("TTL", KEYS[1])}        -- 拒绝，返回剩余 ttl 给 Retry-After
end
return {1, redis.call("TTL", KEYS[1])}            -- 放行

-- 应用侧
local ok, allowed, ttl = pcall(eval_script, key, window, limit)
if not ok then                                     -- 失败路径：Redis 超时/断连
    return fallback_decide(endpoint)               -- 见问题 6：分级 fail-open/closed
end
if ttl < 0 then ttl = window end                   -- 边界：TTL=-1 说明过期没设上，按整窗口算
return allowed == 1 and pass() or reject_429(ttl)
```

**延伸阅读**：[Redis INCR（含 rate limiter pattern 与竞态说明）](https://redis.io/docs/latest/commands/incr/)、[Redis EVAL](https://redis.io/docs/latest/commands/eval/)、[ClassDojo：Better Rate Limiting With Redis Sorted Sets](https://engineering.classdojo.com/blog/2015/02/06/rolling-rate-limiter/)。

## 问题 3：滑动窗口日志的内存没量化，而且「被拒也记时间戳」是个设计选择

**书中在哪**：p.60 图 4-10 与四步算法；p.61 cons「consumes a lot of memory」。

**问题是什么**：书只说「耗内存」，没说耗多少。补算：Redis sorted set 每条时间戳估算约 100 字节（估算，未实测；对照 nginx 每 key 固定 128 字节）。一个攻击者以 1000 req/s 打 1 分钟窗口，单 key 存 60,000 条 ≈ 6 MB；1000 个这样的 key ≈ 6 GB——而滑动窗口计数器同样的 key 只占两个数字。更隐蔽的是 p.60 那句「this request is rejected even though the timestamp remains in the log」：被拒请求也存，意味着客户端持续超限就永远被锁死（Kong 文档原话「the API is blocked indefinitely」）。这是「惩罚」语义，不是 bug，但书没告诉读者这是一个选择。

**图示审查**：图 4-10（p.60）四行日志里，1:00:50 被拒却仍在 log 中——图本身没错，但它把「惩罚语义」画成了唯一做法，没有「只记通过的」分支。

![图 4-10：滑动窗口日志。被拒的 1:00:50 仍留在日志里——惩罚语义被画成唯一做法](../markdown/assets/p060-img01.png)

**名词先看懂**：滑动窗口日志、滑动窗口计数器、Sorted Set、惩罚期——见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 换滑动窗口计数器（绕开类） | 业界通用（主流） | 两个数字近似；Cloudflare 实测误判 0.003%、平均误差 6% | 不精确 | 绝大多数端点 |
| 只记通过的请求（解决类） | 业界通用（特定场景） | 被拒不 ZADD，或被拒后回滚（Kong `disable_penalty=true`） | 客户端可以贴着上限探测 | 想给客户端「退避就好」的体验 |
| 被拒走惩罚期（消除类） | 业界通用（主流） | 触限后在网关内存记「封到 T 时刻」，不存时间戳（Cloudflare Duration / Lyft over-limit cache） | 惩罚期长度要定 | 高 QPS 端点、防刷 |
| 滑动窗口日志原样 | 过渡方案 | 按书实现 | 内存随请求数线性涨；攻击放大 | 低 QPS 端点 |
| 每请求存完整请求 ID | 不推荐 | 存更多上下文 | 内存翻倍没换精度 | 不建议 |

**⭐ 最佳实践**：默认滑动窗口计数器。确实需要精确的低 QPS 端点用滑动窗口日志，但被拒请求用「惩罚期」处理而不是存时间戳。内存预算按「窗口秒数 × 预期峰值 QPS × 100 B × 活跃 key 数」估，超过单实例内存 10% 就降到计数器。

**伪代码（最佳实践：滑动窗口计数器 Lua，只记通过的）**：

```text
-- KEYS[1]=当前窗口 key, KEYS[2]=上一窗口 key, ARGV[1]=窗口秒, ARGV[2]=上限
local t   = redis.call("TIME")                     -- 用 Redis 时钟，不用 app 服务器时钟
local now = tonumber(t[1])
local win = tonumber(ARGV[1])
local cur_start = now - (now % win)                -- 当前窗口起点（自然对齐）
local cur  = tonumber(redis.call("GET", KEYS[1]) or "-1")
local prev = tonumber(redis.call("GET", KEYS[2]) or "-1")
if cur < 0 then cur = 0; redis.call("SET", KEYS[1], 0, "EX", win * 2) end   -- 首次见 key
if prev < 0 then prev = 0 end                      -- 上一窗口没数据按 0
local elapsed  = now - cur_start
local weighted = prev * (win - elapsed) / win + cur
if weighted + 1 > tonumber(ARGV[2]) then           -- 失败路径：超限，不计数（无惩罚）
    return {0, win - elapsed}                      -- Retry-After = 窗口剩余
end
redis.call("INCR", KEYS[1])                        -- 只记通过的
return {1, win - elapsed}
```

**延伸阅读**：[Cloudflare 博客（0.003% 与「两个数字」）](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)、[Kong Rate Limiting Advanced（disable_penalty 与「blocked indefinitely」警告）](https://developer.konghq.com/plugins/rate-limiting-advanced/)、[nginx limit_req（128 B/key）](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)。

## 问题 4：多机房只讲了两句话——时钟不同步和「各算各的」都没提

**书中在哪**：p.68 性能优化：多机房 + 「synchronize data with an eventual consistency model」两句；图 4-17。

**问题是什么**：两个坑书都没讲。①时钟：滑动窗口、令牌补充、TTL 全依赖「现在」，不同机房时钟差几毫秒到几秒甚至回拨，同一个请求在不同 edge 算出不同窗口；IETF 限流头草案明说因此只用「相对秒数」不用 UNIX 时间戳。②同步：「最终一致」的代价可以算——额度最多被放大「同步间隔 × 节点数 × 单节点速率」，Kong 文档的例子：10 节点、0.5 秒同步、每节点 20 req/s，上限 1000 的规则最坏放过 1100。Cloudflare 干脆不做全局同步：anycast 让同一 IP 总落同一 PoP，每个 PoP 各算各的，文档承认「计数有按数据中心的作用域，可能延迟数秒」。

**图示审查**：图 4-17（p.68）是 Cloudflare 边缘分布静态地图（2020 年 194 个节点），没有任何箭头表示计数怎么同步、时钟怎么对齐——它回答「机房在哪」，没回答「计数器怎么协调」。

![图 4-17：Cloudflare 边缘节点地图（2020）。没有计数同步与时钟对齐的箭头](../markdown/assets/p068-img01.png)

**名词先看懂**：时钟偏移、NTP/闰秒涂抹、PoP、最终一致性——见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 按 PoP 分额度、本地计数、不同步（绕开类） | 业界通用（主流） | anycast/GeoDNS 把同一客户端钉到同一 PoP；全局额度 ÷ PoP 数 | PoP 数变化要重算；跨 PoP 漂移的客户端额度翻倍 | 边缘限流、防滥用 |
| 统一时钟源 + 集中 Redis（解决类） | 业界通用（特定场景） | Lua 里用 Redis TIME；Redis 跨机房复制 | 跨机房延迟；复制滞后仍会多放 | 精确配额（计费） |
| 本地计数 + 异步同步（绕开类） | 业界通用（主流） | 节点内存计数，每 N 秒推中心存储 | 额度放大 = 同步间隔 × 节点数 × 单节点速率 | 后端保护 |
| 相对时间代替绝对时间戳（消除类） | 业界通用（主流） | 窗口用 delay-seconds、Retry-After 用秒数 | 客户端要自己算绝对时刻 | HTTP 契约、多机房 |
| 全局强一致计数 | 不推荐 | 每次请求等所有机房 ack | 延迟 = 最远机房 RTT | 不建议 |

**⭐ 最佳实践**：把「限流精度」按用途分两档——「计费/配额」必须精确，用统一时钟源 + 集中存储，接受跨机房延迟；「防滥用/保护后端」不要求精确，按 PoP 本地计数、额度按 PoP 数均分、不做全局同步。时钟三件事：Lua 内用 Redis TIME、机房内 NTP 对齐、对外只给相对秒数。

**伪代码（最佳实践：按 PoP 分额度 + 时钟回拨保护）**：

```text
function pop_quota(global_limit_per_min, pop_count):
    if pop_count <= 0: return error("PoP 数非法")         # 失败路径
    return ceil(global_limit_per_min / pop_count)         # 向上取整，略宽松

function allow(pop_id, key, now_ms):
    last = local_cache.get("last_seen:" + key) or 0
    if now_ms < last:                                     # 失败路径：时钟回拨
        now_ms = last                                     # 用单调时间，不倒退
        log_warn("clock_skew", key)
    local_cache.put("last_seen:" + key, now_ms)
    count = sliding_window_counter(pop_id, key, now_ms)   # 见问题 3，PoP 内 Redis
    if count > pop_quota(global_limit, active_pops()):    # 失败路径：超限
        return reject_429(retry_after=window_remaining)
    return pass()
# PoP 内 Redis 用 Sentinel，不做跨 PoP 复制；active_pops() 从配置读，PoP 上下线触发额度重算
```

**延伸阅读**：[Cloudflare 博客（anycast → 按 PoP 计数）](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)、[Cloudflare 限流规则（per-data-center scope、数秒延迟）](https://developers.cloudflare.com/waf/rate-limiting-rules/)、[IETF RateLimit 头草案 FAQ #5（为何不用时间戳）](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)。

## 问题 5：令牌桶的桶大小和补充速率怎么定，书只说「难调」

**书中在哪**：p.56 cons「challenging to tune them properly」；p.58 漏桶同样两句；图 4-4。

**问题是什么**：两个参数（bucket size、refill rate）书没给任何定法，Cloudflare 博客也承认「two parameters that are not always easy to tune properly」。但业内有成熟做法：Stripe 先「dark launch」——规则只记指标不真拦，看会拦多少正常流量再调，分析流量模式后「加了短时突发」；Lyft 统计 near_limit（达到阈值 80% 但没超）的比例。另外图 4-4 的「refiller」是误导：真实实现没有后台补充线程，是请求到来时按「上次补充时间戳」惰性计算——这决定了 refill rate 可以是小数（每天 5 次 = 5/86400 令牌/秒），书的「每秒放 2 个」整数描述做不到。

**图示审查**：图 4-4（p.55）独立的「refiller」方块——ClassDojo 直言这种实现「several million users, each refill a write = unsustainable load on Redis」；图 4-6 又画成「4 tokens refilled at 1 minute interval」整分钟批量补，与「每秒补充」的连续速率不是一回事。

![图 4-4：令牌桶。独立的 refiller 暗示后台线程，真实实现是惰性计算](../markdown/assets/p055-img01.png)

**名词先看懂**：令牌桶、影子模式、过限 key 本地缓存——见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 影子模式灰度（绕开类） | 业界通用（主流） | 规则先只记指标不拦，看一周误拦率再开 | 要有指标；上线周期长 | 所有新规则 |
| 从流量分位数推（解决类） | 业界通用（主流） | refill = p95 正常 QPS；bucket = refill × 允许突发秒数 | 需历史数据；分位数口径要标 | 有流量的服务 |
| 从下游容量反推（消除类） | 业界通用（主流） | 限流值 = 压测容量 × 0.7–0.8；bucket = 容量 × 可接受排队秒数 | 要先压测 | 保护脆弱下游 |
| 按租户等级写死 | 过渡方案 | 免费 10/s、付费 100/s | 拍脑袋；与容量无关 | 产品早期 |
| 不设限观察 | 不推荐 | 出事再调 | 被打一次才知道 | 不建议 |

**⭐ 最佳实践**：refill rate 从下游压测容量反推（容量 × 0.7–0.8），再用历史 p95 校验「正常用户碰不到」；bucket = refill × 允许突发秒数（Stripe 式短暂突发，2–5 秒）；上线前影子模式跑一周，看 near_limit 与 over_limit 比例，误拦正常用户超过 0.1% 就放宽。实现一律惰性补充，不要后台线程。0.7–0.8、2–5 秒、0.1% 都是本文假设，不是标准。

**伪代码（最佳实践：容量反推 + 影子验证）**：

```text
function derive_params(downstream, history, shadow_days):
    capacity = load_test(downstream)                   # 压测得单实例容量
    if capacity <= 0: return error("容量未知，先压测")  # 失败路径
    refill = capacity * 0.75 / instances               # 安全系数（假设值）
    if history.p95_qps > refill:                       # 失败路径：正常流量就会被拦
        refill = history.p95_qps * 1.2
        warn("容量不足，限流值已按流量上调，需扩容")
    bucket = refill * 3                                # 允许 3 秒突发（假设值）
    shadow_mode(rule(refill, bucket), shadow_days)     # 只记指标不拦
    if metrics.over_limit_ratio > 0.001 or metrics.near_limit_ratio > 0.2:
        return {refill: refill * 1.5, bucket: bucket * 1.5, mode: "shadow"}   # 再观察
    return {refill, bucket, mode: "enforce"}           # 开启拦截
# 惰性补充：tokens = min(bucket, tokens + (now - last_refill) * refill)；now 取 Redis TIME，回拨按 0 处理
```

**延伸阅读**：[Stripe：Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)、[Lyft ratelimit README（shadow_mode、near_limit）](https://github.com/envoyproxy/ratelimit)、[nginx limit_req（dry_run）](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)。

## 问题 6：限流器自己挂了——fail-open 还是 fail-closed，书里只写了需求没画设计

**书中在哪**：p.52 需求「High fault tolerance… a cache server goes offline, it does not affect the entire system」；p.65 图 4-13；p.67 图 4-16。

**问题是什么**：需求说要高容错，但详细设计图 4-13 没有任何「Redis 挂了」的分支，图 4-16 用一个集中式 Redis 解决同步问题——这个 Redis 本身就是单点，与需求直接矛盾。书全程不出现 fail-open（挂了放行）和 fail-closed（挂了拒绝）两个词。业内：Stripe 明说「if Redis were to go down… fail open」；Envoy 的 `failure_mode_deny` 默认 false 即默认放行；Lyft 分层：deadline 超时 → I/O timeout（否则连接挂约 15 分钟）→ TCP_USER_TIMEOUT 兜底；Kong 退到本地计数。所以「高容错」不是一个开关，是「超时 + 分级 fail mode + 本地降级 + Redis HA」四件事。

**图示审查**：图 4-16（p.67）两个限流器共用一个 Redis，没有副本、没有 Sentinel、没有「Redis 不可达」的箭头；图 4-13 的「rate limited → option 1/2」只画了业务分支，没有故障分支。

![图 4-16：集中式 Redis。单点，与 p.52「High fault tolerance」需求矛盾](../markdown/assets/p067-img01.png)

**名词先看懂**：fail-open/fail-closed、本地降级、Redis Sentinel/Cluster——见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 按端点分级 fail mode（消除类） | 业界通用（主流） | 登录/验证码/支付 fail-closed；读接口/搜索 fail-open | 要维护端点分级表 | 所有系统 |
| 本地降级计数（绕开类） | 业界通用（主流） | Redis 不可达时用节点内存计数，恢复后同步（Kong） | 每 N 个节点额度最多放大 N 倍 | 多节点网关 |
| Redis HA：Sentinel / Cluster（解决类） | 业界通用（主流） | 1 主 2 副 + Sentinel 自动切换；Cluster 按 16384 槽分片 | 成本 ×3；切换期间仍需超时保护 | 所有生产 Redis |
| 严格超时 + kill switch（解决类） | 业界通用（主流） | 请求 deadline 50 ms；规则可一键关（Stripe feature flag） | 阈值要调 | 所有系统 |
| 一律 fail-closed | 不推荐 | Redis 挂 = 全站 5xx | 把保护变成了故障 | 不建议 |
| 一律 fail-open | 过渡方案 | 简单，Stripe 默认 | 攻击期间保护失效 | 非安全端点 |

**⭐ 最佳实践**：先设超时（Lyft 推荐 `REDIS_TIMEOUT=1s`，请求级 deadline 更短），再按端点分级：安全敏感端点 fail-closed（回 503 非 429：「我坏了」），其余 fail-open 并记指标；Redis 用 Sentinel 或 Cluster；配 kill switch。

**伪代码（最佳实践：超时 + 分级 + 本地降级）**：

```text
SAFE_ENDPOINTS = {"/login", "/verify", "/pay"}      # 需要 fail-closed 的端点

function check(key, endpoint):
    try:
        allowed, ttl = redis_eval(lua_script, key, deadline=50ms)   # 解决类：先限超时
        if not allowed: return reject_429(ttl)
        return pass()
    except Timeout, ConnError:                              # 失败路径：Redis 挂了
        metrics.inc("ratelimit_fallback")
        if kill_switch.on(endpoint): return pass()           # 人工逃生阀
        if endpoint in SAFE_ENDPOINTS:
            return reject_503(retry_after=5)                 # fail-closed：我坏了，不是你多了
        local = local_counter.incr(key, window=60s)          # 绕开类：本地降级
        if local > local_limit: return reject_429(window_remaining)
        return pass()                                       # fail-open，但仍有本地上限
# 恢复后：本地计数异步合并回 Redis（取 max 不累加），避免重复计数
```

**延伸阅读**：[Stripe（fail open、kill switch）](https://stripe.com/blog/rate-limiters)、[Envoy rate limit filter（failure_mode_deny）](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/rate_limit_filter)、[Lyft ratelimit README（Redis failover 分层）](https://github.com/envoyproxy/ratelimit)。

## 问题 7：429 的响应契约——书里的头是非标拼法，Retry-After 没提

**书中在哪**：p.54 图 4-3；p.63–64「Exceeding the rate limit」「Rate limiter headers」；p.69 客户端建议。

**问题是什么**：书让 API 返回 429，并定义三个头：X-Ratelimit-Remaining / Limit / Retry-After。问题是：标准里的头叫 `Retry-After`（RFC 9110 §10.2.3；RFC 6585 §4 说 429 响应 MAY 带它），书里的 `X-Ratelimit-Retry-After` 是自造拼法——IETF 草案列出的「常用非标头」清单里都没有它。草案指出 `X-RateLimit-Reset` 各家语义不一（秒/毫秒/时间戳），正用结构化头 `RateLimit: "policy";a=剩余;w=秒` 收口——2026 年 11 月仍是 draft-12，不是 RFC，但 Kong 已按它发头。还有分叉：nginx limit_req 默认回 503 不是 429；Stripe 让你在 429（你发太多）与 503（我过载）间按场景选；RFC 6585 §7.2 还说被攻击时直接断连比逐个回 429 更省资源。

**图示审查**：图 4-3（p.54）「429: Too many requests」是唯一标注，没有 Retry-After、没有剩余额度；p.64 的三个头没出现在任何图里。

![图 4-3：2 过 1 拒。只画了 429，没画响应头](../markdown/assets/p054-img01.png)

**名词先看懂**：429、Retry-After/delay-seconds、RateLimit 头草案、X-Ratelimit-*、503 vs 429——见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 429 + Retry-After(秒) + RateLimit-* 头（解决类） | 业界通用（主流） | 按 RFC 6585/9110 发标准头；RateLimit 按草案；过渡期双发 X-RateLimit-* | 草案可能变；多头发两套 | 对外 API |
| 沿用书的 X-Ratelimit-* 三件套 | 过渡方案 | 照书发 | Retry-After 拼错客户端认不出；Reset 无定义 | 内部 API |
| 客户端 SDK 封装（绕开类） | 业界通用（主流） | 服务端发什么无所谓，SDK 解析后给调用方 wait() | 只帮自家 SDK 用户 | 有 SDK 的平台 |
| 过载回 503 + Retry-After | 业界通用（特定场景） | 区分「你太多」(429) 与「我过载」(503) | 客户端要分别处理 | 全局限流、load shedding |
| 被攻击直接断连（消除类） | 业界通用（特定场景） | 不回 429，TCP 层丢（RFC 6585 §7.2） | 客户端不知道为什么；不能用于正常租户 | L7 DoS、单 IP 洪水 |

**⭐ 最佳实践**：对外 API 一律 `429 + Retry-After: <秒> + RateLimit: "<策略>";a=剩余;w=窗口秒`，过渡期同时发 `X-RateLimit-Limit/Remaining/Reset`（Reset 用秒数，避免时钟偏移）。全局过载用 503。客户端收到 429 必须「按 Retry-After 等待 + 指数退避 + 抖动」，不是立刻重试。被单 IP 洪水攻击时在边缘直接断连。

**伪代码（最佳实践：服务端头 + 客户端退避）**：

```text
# 服务端：每个响应都带状态头，被拒时 429 + Retry-After
function write_headers(resp, limit, remaining, window_left):
    resp["RateLimit"] = '"default";a=%d;w=%d' % (remaining, window_left)   # 草案格式
    resp["X-RateLimit-Limit"], resp["X-RateLimit-Remaining"] = limit, remaining  # 兼容旧客户端
    resp["X-RateLimit-Reset"] = window_left                                 # 秒数，不是时间戳
    if remaining <= 0 and resp.status == 429:
        if window_left < 1: window_left = 1                                 # 边界：至少等 1 秒
        resp["Retry-After"] = window_left                                    # RFC 9110 delay-seconds
    return resp

# 客户端：收到 429 的处理
function on_429(resp, attempt):
    wait = resp.retry_after or (2 ** attempt)            # 优先听服务端的
    wait = min(wait, 60) + random_jitter(0.5)            # 失败路径：加抖动防整点踩踏
    if attempt > 5: return give_up()                     # 失败路径：别无限重试
    sleep(wait); return retry()
```

**延伸阅读**：[RFC 6585 §4（429）](https://www.rfc-editor.org/rfc/rfc6585)、[RFC 9110 §10.2.3（Retry-After）](https://www.rfc-editor.org/rfc/rfc9110)、[IETF RateLimit 头草案](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)。

## 问题 8：限流放哪一层——书给了四条「看情况」，没有取舍表

**书中在哪**：p.52–53 图 4-1（服务端内）、图 4-2（中间件）、图 4-3；「Where to put the rate limiter?」四条 guidelines。

**问题是什么**：书列了客户端/服务端/中间件/API gateway 四个位置，然后说「no absolute answer, depends on tech stack, resources, priorities」——等于没说。缺的是一张取舍表：每层能拿到什么 key、改一处还是改 N 处、谁成单点、精度如何。业内做法是分层：AWS API Gateway 四层按序生效（per-client → per-method → account → regional）；Cloudflare 在边缘按 IP、JA3 指纹等维度粗限，把「性能和内存成本挪到边缘」；Lyft/Envoy 把限流做成独立服务由网关调用；Kong 明确两种用例——「每笔交易都要算准」用集中存储，「只保护后端」用本地计数。书里 Lyft 规则格式的 `domain` 字段本身就暗示「按服务各自配置」。

**图示审查**：图 4-1（p.53）把限流器画在服务器内部但没画计数器存哪；图 4-2（p.53）把它画成独立中间件却没画它成为必经点后的容量与故障问题；两张图都没画「分层」。

![图 4-2：限流器作为独立中间件——成为必经点](../markdown/assets/p053-img01.png)

**名词先看懂**：API Gateway、纵深分层限流——见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 纵深分层（消除类） | 业界通用（主流） | 边缘按 IP 固定窗口粗限 → 网关按租户滑动窗口 → 服务内按业务规则令牌桶 | 三处配置一致性要管 | 中大型系统 |
| 只放网关（解决类） | 业界通用（主流） | Kong/Envoy/AWS API Gateway 插件，一处配置全局生效 | 网关成单点与瓶颈；要查 DB 的业务规则做不了 | 微服务、标准 API |
| 只放服务内库（绕开类） | 业界通用（特定场景） | 每个服务引库，规则随服务走 | N 个服务 N 份逻辑，版本漂移 | 服务少、规则跟业务强绑定 |
| 边缘限流（绕开类） | 业界通用（主流） | Cloudflare 式，在 PoP 按 IP/指纹粗限 | 只有 IP 级粒度；登录用户换 IP 绕过 | 防 DoS、爬虫 |
| 客户端限流 | 不推荐 | 请求可伪造、不可控（书 p.52 已说） | 恶意客户端无视 | 仅做体验优化 |
| 自建限流服务 | 业界通用（特定场景） | Lyft 式独立 gRPC 服务 + Redis | 要维护一个服务 | 大规模、多语言栈 |

**⭐ 最佳实践**：三层各管一段——边缘防 DoS（IP 粗限，不要求精确）、网关管配额（租户/API key，集中存储）、服务内管业务（需要业务上下文的规则）。小团队起步只做网关一层；规则需要查数据库的，放服务内。

**伪代码（最佳实践：三层各管一段）**：

```text
function handle(req):
    # 第 1 层：边缘，按 IP，固定窗口，本地内存，不要求精确
    if edge_counter.incr(req.client_ip, 1s) > 200:       # 失败路径：洪水
        return drop_connection()                         # RFC 6585 §7.2：攻击时直接断
    # 第 2 层：网关，按租户，滑动窗口计数器，Redis 集中
    tenant = authenticate(req.api_key)                   # 先鉴权才有租户 key
    if tenant == null: return 401()                      # 失败路径：伪造 key
    if not sliding_window_counter("t:" + tenant.id, limit=tier(tenant), 60s):
        return reject_429_with_headers()                 # 见问题 7
    # 第 3 层：服务内，业务规则（需要查 DB），令牌桶
    if req.path == "/send_marketing" and not token_bucket("m:" + tenant.id, 5/day):
        return reject_429_with_headers()
    return business_logic(req)
```

**延伸阅读**：[AWS API Gateway（四层限流顺序）](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)、[Kong Rate Limiting Advanced（两种用例）](https://developer.konghq.com/plugins/rate-limiting-advanced/)、[Lyft ratelimit README](https://github.com/envoyproxy/ratelimit)。

## 问题 9：限流器自身的容量没估算——每个请求多一次 Redis 往返，几台够用？

**书中在哪**：p.52「handle a large number of requests」（无数字）；p.56「10,000 requests per second」全局桶；p.67「millions of users」；p.68 Cloudflare 194 edge（2020）。

**问题是什么**：书里没有任何容量计算（§10 估算类章节）。限流器是热路径上的新组件：每个请求多一次 Redis 往返（Kong 博客：毫秒级额外延迟），计数器占内存，Redis 单线程有上限。不算这些就答不出「10k QPS 要几台 Redis、几台网关」。反推：Redis 单实例约 18 万 SET/s（第一章锚点）→ 10k QPS 一台主够，但必须 1 主 2 副防单点；网关每请求 +0.5 ms，单机 nginx 级别可扛 10k QPS、要 N+1；内存 = 活跃 key × 128 B，1000 万 key ≈ 1.3 GB。再大别硬扛：Cloudflare 异步增量、Lyft 本地缓存过限 key，把 Redis 挪出热路径。

**图示审查**：图 4-12/4-13 的「middleware ↔ Redis」是一根无标注的线——没画往返次数、超时、副本。

**名词先看懂**：过限 key 本地缓存、PoP、QPS——见名词速查表。

**口径**：QPS 按每秒；1 MB = 10⁶ 字节；Redis 锚点与 0.5 ms 往返见第一、二章；无 1024/1000 换算。

**可选方案**（解决 = 加 Redis；绕开 = 异步同步；消除 = 把 Redis 挪出热路径）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| Redis 同步计数 + Sentinel（解决类） | 业界通用（主流） | 每请求一次 Lua；1 主 2 副 | 主约 10 万 ops/s 量级上限；+1 往返 | ≤ 数万 QPS |
| 本地计数 + 异步同步（绕开类） | 业界通用（主流） | 节点内存计数，每 N 秒推 Redis；额度放大可算（Kong 公式） | 不精确 | 后端保护、高 QPS |
| 过限 key 本地缓存 / 异步增量（消除类） | 业界通用（主流） | Cloudflare/Lyft 式：热路径不查 Redis | 接受几秒延迟 | 超高 QPS、边缘 |
| Redis Cluster 分片（解决类） | 业界通用（特定场景） | 按 key 分 16384 槽；Lyft 还按窗口拆两个实例 | 运维复杂 | 单主不够时 |
| 商业网关托管（消除类） | 业界通用（主流） | 买 Cloudflare/AWS 配额 | 费用；算法不可定制 | 不想自建 |

**⭐ 最佳实践**：先算三笔账——Redis ops/s = QPS、内存 = 活跃 key × 100–130 B、网关额外延迟 ≈ 一次同机房往返——再反推：10k QPS → 1 主 2 副 Redis + 2 台网关；100k QPS 以上 → 本地计数异步同步，或过限 key 本地缓存。「单机网关 10k QPS」是本文假设。

**伪代码（最佳实践：容量三笔账 + 反推）**：

```text
REDIS_OPS_PER_SEC = 180_000       # 第一章锚点：官方基准，50 并发/3 字节值/无 pipeline
BYTES_PER_KEY     = 128           # nginx 64 位平台；滑动窗口计数器两个数字，同量级
RTT_MS            = 0.5           # 同机房一次往返，第二章锚点量级

function plan(qps_peak, active_keys):
    if qps_peak <= 0 or active_keys <= 0: return error("输入非法")   # 失败路径
    redis_primary = ceil(qps_peak / (REDIS_OPS_PER_SEC * 0.5))       # 只用一半容量
    mem_gb = active_keys * BYTES_PER_KEY / 1e6
    gateway_instances = ceil(qps_peak / 10_000) + 1                   # 单机 10k QPS 假设，+1 冗余
    if redis_primary > 1:                                            # 失败路径：单主扛不住
        return {mode: "local_counter_async_sync", redis: redis_primary + 1, mem_gb, gateway_instances}
    return {mode: "redis_sync", redis: redis_primary + 2,            # 1 主 2 副 Sentinel
            mem_gb, gateway_instances, extra_latency_ms: RTT_MS}
# 反推：10k QPS、1000 万活跃 key → 1 主 2 副、约 1.3 GB、2 台网关、+0.5 ms
```

**延伸阅读**：[Redis 官方基准](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/)、[Kong 博客（每请求毫秒级延迟）](https://konghq.com/blog/engineering/how-to-design-a-scalable-rate-limiting-algorithm)、[Cloudflare 博客（异步增量、40 万 req/s）](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)。

## 问题 10：排队的请求去哪了——背压与限流的关系（全书性缺失）

**书中在哪**：p.64「we may enqueue the rate-limited requests to be processed later」；p.65 图 4-13「option 2: message queue」；p.69「Hard vs soft rate limiting」一句带过。

**问题是什么**：这是 §11 检查出的全书性缺失——第一章 retro 已发现「服务间调用韧性（超时/重试/熔断/背压）」书从不讲，本章是它唯一露头的地方：图 4-13 画了一个消息队列当「option 2」，但没画队列深度上限、没画等多久超时、没说哪些请求能排队。无界队列不是限流，是把「拒绝」换成了「内存爆炸 + 延迟无限涨」。Kong 的 throttling 实现给了数字：每个排队连接约占 220 KB 内存，队列满或重试次数用尽才回 429。Stripe 的判据最清楚：如果用户把请求摊开不影响结果，限流合适；如果实时性要求高（不能等），需要的不是限流而是更多容量。还有第三条路——load shedding：系统吃紧时主动丢低优先级请求、回 503。

**图示审查**：图 4-13（p.65）「Message queue」方块只有入箭头，没有容量、没有出队速率、没有超时；OCR 只抓到一个 option 标签（读作 "option 4"，疑为 "option 1"），第二个标签未抓到，需人工复核。

![图 4-13：详细设计。队列无界、Redis 单点、无故障分支](../markdown/assets/p065-img01.png)

**名词先看懂**：背压、负载脱落、503 vs 429——见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 快速失败 429，客户端自己排队（消除类） | 业界通用（主流） | 不在服务端排队，Retry-After 让客户端等 | 客户端必须实现退避 | 绝大多数同步 API |
| 有界队列 + 超时（解决类） | 业界通用（主流） | 队列上限 Q、等待上限 T、满了或超时回 429；只排幂等请求 | 每连接约 220 KB；占文件描述符 | 可以稍等的结果（Kong throttling） |
| nginx 式 delay + burst | 业界通用（特定场景） | 超速请求延迟到速率内，超 burst 拒 | 持有连接 | 出站整形 |
| Load shedding 503 | 业界通用（主流） | 系统级饱和时丢低优先级，保关键请求 | 要定义优先级 | 事故期间 |
| 无界入队（图的 option 2） | 不推荐 | 被限的都丢进队列 | 内存爆炸、延迟无上限、幂等没保障 | 不建议 |
| 加容量 | 业界通用（特定场景） | Stripe：不能等就要更多容量 | 贵 | 实时性要求高 |

**⭐ 最佳实践**：同步 API 默认快速失败（429 + Retry-After），不在服务端排队。确实可以「稍等」的请求（幂等、非实时）用有界队列：深度上限、等待超时、超限回 429，且被拒请求不计数（否则队列永远满，Kong 文档的警告）。系统级饱和用 load shedding 回 503 保关键路径。书的 option 2 必须补上「有界」二字才成立。

**伪代码（最佳实践：有界排队 + 超时 + 幂等检查）**：

```text
QUEUE_LIMIT, MAX_WAIT_MS = 10_000, 2000          # 有界：深度与时间双上限（假设值）

function on_rate_limited(req):
    if not idempotent(req):                       # 失败路径：非幂等请求不能排队
        return reject_429(retry_after=ttl)
    if queue.depth() >= QUEUE_LIMIT:              # 失败路径：队满
        metrics.inc("queue_full"); return reject_429(retry_after=ttl)
    ticket = queue.push(req, enqueue_at=now())
    deadline = now() + MAX_WAIT_MS
    while now() < deadline:                       # 失败路径：等待超时
        if ticket.admitted(): return forward(req)
        if client_disconnected(req): queue.cancel(ticket); return abort()
        sleep(50ms)
    queue.cancel(ticket)                          # 回滚，不占队列名额
    metrics.inc("queue_timeout")
    return reject_429(retry_after=ttl)            # 超时仍回 429，不是无期限挂
# 被拒请求不计数（disable_penalty），否则队列永远满
```

**延伸阅读**：[Kong Rate Limiting Advanced（throttling 与内存 FAQ）](https://developer.konghq.com/plugins/rate-limiting-advanced/)、[nginx limit_req（delay/burst）](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)、[Stripe（限流 vs load shedding）](https://stripe.com/blog/rate-limiters)。

## 第二遍重读：漏掉的方案和我还没想透的问题

### 每题还漏了什么

| 问题 | 第一版漏掉的方案 | 一句话说明 | 我的评估 |
|---|---|---|---|
| 1 算法选型 | 不选，用网关默认（消除类） | 大多数团队不需要自己选算法 | 已补进方案表 |
| 2 原子性 | 先 INCR 再判断（绕开类） | 不写 Lua 也能原子 | 已补进方案表 |
| 3 内存 | 被拒走惩罚期（消除类） | 根本不存时间戳 | 已补进方案表 |
| 4 多机房 | 相对时间代替时间戳（消除类） | IETF 草案的思路 | 已补进方案表 |
| 5 参数 | 从下游容量反推（消除类） | 限流值不是拍的，是容量算的 | 已补进方案表 |
| 6 fail mode | 按端点分级（消除类） | 一刀切的问题拆成两个小问题 | 已补进方案表 |
| 7 响应契约 | 被攻击直接断连（消除类） | RFC 6585 §7.2 | 已补进方案表 |
| 8 放哪层 | 纵深分层（消除类） | 「放哪一层」的答案是「各管一段」 | 已补进方案表 |
| 9 容量 | 过限 key 本地缓存（消除类） | 把 Redis 挪出热路径 | 已补进方案表 |
| 10 背压 | 快速失败让客户端排队（消除类） | 服务端不排队 | 整类缺失（§11），已补 |
| 10 背压 | load shedding 503 | 系统饱和丢低优先级 | 整类缺失（§11），已补 |

### 我自己还没完全想透的问题

1. **客户端跨 PoP 漂移到底多常见**：按 PoP 分额度假设同一客户端总落同一 PoP（anycast）。VPN 切换、路由变化时额度翻倍。Cloudflare 脚注只说「rare enough」，没有数字。
2. **滑动窗口计数器的误差边界**：Cloudflare 的 6% 平均误差是在它的流量形态下测的。窗口很长（按天配额）或流量极稀疏时，上一窗口「均匀分布」假设会不会让误差放大？没找到数据。
3. **fail-closed 回 503 后客户端该怎么退避**：503 本身是「重试」信号，但这时重试只会继续打已经挂掉的 Redis 链路。503 和 429 的客户端退避策略该不该不同？
4. **多维度 key 的维度上限**：user × endpoint × method 的组合会让 key 数爆炸。Cloudflare 的 counting expression 很灵活，但没找到「几个维度算多」的指导。
5. **Redis Cluster 下滑动窗口计数器的 Lua**：脚本要求所有 key 同槽，「上一窗口 key + 当前窗口 key」要用 hash tag 绑在一起。书没提，我也没在主流文档里找到明确写法，需要实测。
6. **RateLimit 草案会不会最终不发布**：2026-11 仍是 draft-12，「Intended RFC status: (None)」。Kong 已按它发头但注明「may change」。现在就跟还是等 RFC？我倾向跟（Kong、Envoy 都在动），但没有把握。

### 这次教训

算法类章节的坑不是「组件挂了会怎样」，而是「默认是什么」：书列清单不给默认，而业界默认（滑动窗口计数器）和书暗示的（令牌桶）不一样。§10 在本章的落点不是书里的数字（书里根本没有 QPS 估算），而是「新组件给热路径加了多少开销」——每章都该问这一句。三类框架里「消除类」再次占多数：10 题里 9 题的最佳答案或关键方案来自消除/绕开。

## 附录 A：最佳实践落地顺序

1. 先定三要素「按谁算、多长窗口、超过怎么办」；算法默认滑动窗口计数器（问题 1）。
2. Redis 计数一律 Lua 原子化，INCR 必带 EXPIRE（问题 2）。
3. 响应契约标准化：429 + Retry-After + RateLimit 头（问题 7）。
4. 设超时 + 端点分级 fail mode + Redis HA + kill switch（问题 6）。
5. 影子模式灰度参数，从下游容量反推（问题 5）。
6. 规模上来后：本地计数异步同步 / 过限 key 本地缓存（问题 9）；多机房按 PoP 分额度（问题 4）。
7. 分层放置：边缘粗限、网关配额、服务内业务（问题 8）；排队必须有界（问题 10）。

## 附录 B：引用与核实说明

- 书中原文：`../markdown/System Design Interview by Alex Xu.md` 第 755–1199 行；PDF 第 52–70 页。
- 查证底稿：`Q&A/notes/第四章-查证-算法与Redis实现.md`、`第四章-查证-分布式与故障.md`、`第四章-查证-HTTP契约与容量.md`；术语贡献 `第四章-术语沉淀.md`；碎片 `.scratch/第四章-fragments.md`。
- **OCR 审查注明**：本模型无法直接查看图片，17 张图全部用 tesseract 提取（默认 psm 3 + psm 11 复核），图 4-11 另做 TSV 词级置信度 + 字形放大逐像素复核（确认是 5）。**请以 OCR 结果为准自行复核**，尤其两处：图 4-13 的 option 标号（OCR 读作 "option 4"）、图 4-9 的「5」刻度。
- 正文 19 个链接 2026-12-30 全部 HTTP 200（curl -sIL）。

### 数字溯源表

| 数字 | 出处 | 来源 | 状态 |
|---|---|---|---|
| 2 posts/s、10 accounts/day、5 rewards/week | 书 p.52 | 书中举例 | 假设值 |
| Twitter 300 tweets/3h | 书 p.52 引 [2] | 2020 版 Twitter 文档 | ⚠️ 现值未核实（docs.x.com 本机不可访问） |
| Google Docs 300/60s | 书 p.52 引 [3] | Google 文档 | ⚠️ 未核实（developers.google.com 本机不可访问） |
| bucket 4、refill 2/s | 书 p.55 图 4-4 | 书中举例 | OCR 核实一致 |
| bucket 4、refill 4/min | 书 p.57 图 4-6 | 书中举例 | OCR 核实一致 |
| 3 req/s | 书 p.59 图 4-8 | 书中举例 | OCR 核实 |
| 5 req/min | 书 p.59 图 4-9 | 书中举例 | OCR 核实 |
| 2 req/min | 书 p.60 图 4-10 | 书中举例 | OCR 核实 |
| 7 req/min（正文）/ 5（图 4-11） | 书 p.61 | ⚠️ 图文矛盾 | 图上 5 已放大字形逐像素确认；按 5 算公式结论反转，以正文 7 为准 |
| 3 + 5 × 0.7 = 6.5 → 6 | 书 p.61 | 数学核实 3 + 3.5 = 6.5 | ✅ |
| 10,000 req/s 全局桶 | 书 p.56 | 书中举例 | 假设值 |
| Lyft 5/day、5/min | 书 p.63–64 | Lyft 规则示例 | 与 README 格式一致 |
| 194 edge servers（5/20/2020） | 书 p.68 引 [14] | Cloudflare 2020 | ⚠️ 已过时，2026 现值未核实 |
| 400M 请求、0.003% 误判 | 书 p.61 引 [10] | Cloudflare 博客 | ✅ 核实：400M/270,000 来源，平均误差 6% |
| Redis 约 18 万 SET/s | Q&A-第一章 | [Redis 官方基准](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/) | ✅ 项目锚点（50 并发/3 字节/无 pipeline） |
| 128 B/key | nginx 文档 | 官方 | ✅ |
| 220 KB/排队连接 | Kong FAQ | 官方 | ✅ |
| 400,000 req/s 单域攻击 | Cloudflare 博客 | 官方 | ✅ |
| 约 15 分钟 OS 关闭挂起连接 | Lyft README | 官方 | ✅ |
| Retry-After 至少 1 秒 | Envoy 文档 | 官方 | ✅ |
| 同机房往返约 0.5 ms | Q&A-第二章 | 项目锚点 | ✅ |
| sorted set 每条约 100 B | 本文估算 | 无来源 | ⚠️ 未实测 |
| 安全系数 0.7–0.8、突发 2–5 s、误拦线 0.1%、单机网关 10k QPS、队列 10,000/2 s | 本文假设 | 无一手来源 | ⚠️ 正文已标「假设」 |
| Kong overage 例：1000 + 100 = 1100 | Kong 文档 | 官方 | ✅ |

### 未核实项清单

| 项 | 原因 | 处理 |
|---|---|---|
| GCP《Rate-limiting strategies and techniques》（书 ref [1]） | cloud.google.com 本机 curl/webfetch 均 000 | 不进正文 |
| SRE Book《Handling Overload》 | sre.google / landing.google.com 本机 000 | 不进正文，客户端自适应节流未引用 |
| X/Twitter API 现行限额 | docs.x.com 本机 000 | 书中「300/3h」按 2020 版标注 |
| Google Docs API 现行限额 | developers.google.com 本机 000 | 同上 |
| Cloudflare 边缘节点 2026 现值 | 未查 | 标 2020 值 |
| Redis sorted set 每条字节数 | 未实测（需 `MEMORY USAGE`） | 正文标「估算」 |
| NTP 典型偏移毫秒数 | 未找到官方数字页 | 正文不写具体值 |
| redis-cell / GCRA | README 未读到（raw 下载 000） | 不进正文 |
| 图 4-13 / 4-9 的 OCR 结果 | 模型看不了图 | 附录注明，请人工复核（图 4-11 的 5 已逐像素确认，不再列入） |
