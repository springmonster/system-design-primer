# 第四章 fragments（限流器 · grilling 探索稿）

> 工作标题：限流器那一章，书里没讲完的事
> 规则：碎片可读即可，不要求冷读者看懂；本文件只进不出，结构化到 Q&A-第四章.md 时从这里取料。
> 素材：markdown 第 755–1199 行（PDF p.52–70）；17 张图全部 tesseract OCR（模型看不了图）。

## 挖掘方式备忘

- grilling 纪律：书的每个论断当决策树节点，问「它成立吗 / 缺什么前提 / 反例是什么 / 挂了会怎样」。
- 三批 frontier：A 书中提出没解决的 → B 图暴露的 → C 我没想透的。
- 每个候选按三类框架自查：解决它（修组件）/ 绕开它（改路径）/ 消除它（让问题不存在）。
- §10：每个数字给来源；算完反推架构（几台 Redis / 网关）。

## A. 书中提出但没解决的（候选 → 验证结果）

1. **算法怎么选**：p.54 列五种算法，说「helps to choose the right algorithm」却从不给选择方法；全章唯一的选择提示在 p.69 监控节「flash sale → token bucket」。✅ 成立。附带发现：「漏桶」一词两义——书的定义是 FIFO 队列排队处理（p.58），但 Shopify 文档（书 ref [7]）的 leaky bucket 是「桶满即拒、连续漏出、允许突发」= 计量式，与令牌桶同构；nginx/Cloudflare 也用计量式。书把 Shopify 当队列式例子是误读。固定窗口还有书中没提的「整点踩踏」（Kong 博客）。
2. **INCR+EXPIRE 两步非原子**：p.62「Redis offers two commands: INCR and EXPIRE」；图 4-12 正文「fetches counter… increments the counter and saves it back」= 读-改-写。p.66 竞态节的解法只甩两个链接（Lua、sorted set），零代码。Redis 官方 INCR 页自己写「In the above code there is a race condition… the key will be leaked」。✅ 成立，且官方文档给了 Lua 修法，可直接引用。
3. **滑动窗口日志内存没量化**：p.61 只说「consumes a lot of memory」。更要命：p.60 正文明说「this request is rejected even though the timestamp remains in the log」——被拒请求也存时间戳。Kong 文档证实这种「惩罚」语义会导致「API is blocked indefinitely」。✅ 成立。要补量化 + 指出设计缺陷。
4. **参数怎么调**：p.56 令牌桶 cons「challenging to tune them properly」；p.58 漏桶同样。无方法。Stripe 博客给方法：「Dark launch each rate limiter to watch the traffic they would block」「After analyzing our traffic patterns, we added the ability to briefly burst」。✅ 成立。
5. **限流器自己挂了怎么办**：p.52 需求「High fault tolerance… cache server goes offline, it does not affect the entire system」，但图 4-13/4-16 没有任何 Redis 故障分支；图 4-16 单个 Redis 就是 SPOF。书全程不说 fail-open / fail-closed。Stripe 明说 fail open；Envoy failure_mode_deny 默认 false；Lyft 分层（deadline → I/O timeout → TCP_USER_TIMEOUT）。✅ 成立。
6. **放哪一层**：p.52–53 给了 4 条「guidelines」全是「看情况」。缺：纵深分层、gateway vs library 的具体代价。✅ 成立。
7. **响应契约**：p.64 三个头 X-Ratelimit-Remaining/Limit/Retry-After 全是非标；标准是 RFC 6585 的 429 + MAY Retry-After；RFC 9110 §10.2.3 定义 Retry-After；IETF draft-ietf-httpapi-ratelimit-headers-12（2026-11-20 仍是草案）定义 RateLimit 结构化头。nginx 默认返回 503 不是 429。✅ 成立。

## B. 图暴露的（17 张全部 OCR）

| 图 | 页 | OCR 要点 | 问题 |
|---|---|---|---|
| 4-1 | p.53 | Client → HTTP request → 服务器内含 rate limiter → API Servers | 没画计数器存哪；无失败路径 |
| 4-2 | p.53 | Client → Rate limiter → API Servers | 同上；中间件成了必经点却没画「它挂了」 |
| 4-3 | p.54 | 3 请求 → 2 过、1 → "429: Too many requests" | 只画状态码，没画 p.64 要求的 X-Ratelimit-* 头；没 Retry-After |
| 4-4 | p.55 | refiller → bucket（capacity 4）, overflow | ⚠️ 「refiller」暗示独立线程持续放令牌；ClassDojo 批评 naive 实现「several million users, each refill a write = unsustainable」。真实实现是惰性计算 |
| 4-5 | p.56 | requests → enough tokens? no → drop; yes → go through | 「drop」没说是回 429 还是静默丢 |
| 4-6 | p.57 | 1:00:00 start 4, 1 consumed; 1:00:05 start 3, 3 pass; 1:00:20 start 0, dropped; 1:01:00 4 refilled at 1 minute interval | 与正文一致；但「4 tokens refilled at 1 minute interval」是整分钟批量补，与「refill rate 每秒」的连续速率不是一回事 |
| 4-7 | p.58 | requests → queue full? no → drop; yes → queue → processed at fixed rate | 队列里等超时怎么办没画；队列满回什么没画 |
| 4-8 | p.59 | 1:00:00–1:00:04 每秒 3 successful，多出 rate limited | 与正文一致 |
| 4-9 | p.59 | 2:00:00/2:01:00/2:02:00，10 requests 跨窗口 | 与正文一致；OCR 没抓到「5」刻度，需人工复核 |
| 4-10 | p.60 | Allow 2 requests per minute; 1:00:01, 1:00:30, 1:00:50, 1:01:40 | 与正文一致；被拒的 1:00:50 仍留在 log——设计缺陷不只是「缺点」 |
| 4-11 | p.61 | **"Rate limit: 5 requests/min"**（OCR 置信度 91.6%）、previous/current minute、Current time | ⚠️ 与正文「7 requests per minute」矛盾。按图 5：3+5×0.7=6.5>5 应拒绝，正文结论「can go through」不成立。需人工复核 |
| 4-12 | p.62 | Client → Rate limiter middleware → API Servers; middleware ↔ Redis | 正文描述读-改-写三步 = 4-14 竞态根源；无 Redis 失败分支 |
| 4-13 | p.65 | Workers → CACHE (Cached rules); success → API Servers; rate limited → Redis → "option ?" 429 request dropped; Message queue | OCR 只抓一个 option 标签（读作 "option 4"，疑为 "option 1"），第二个未抓到，需复核；Redis 单点；队列无深度上限 |
| 4-14 | p.66 | Original 3; request 1 & 2 都 read 3; check_and_increment → 4; "Counter should be: 5" | 与正文一致；「check_and_increment」名字像原子操作却仍竞态 |
| 4-15 | p.67 | 左：Client 1→RL1, Client 2→RL2；右：两 client → 两 RL | 与正文一致；没画无同步的后果（额度翻倍） |
| 4-16 | p.67 | Client 1/2 → RL 1/2 → Redis（单个） | ⚠️ 单 Redis = SPOF，与 p.52「High fault tolerance」矛盾 |
| 4-17 | p.68 | Cloudflare edge 地图（source [10]），194 edge 2020 | 静态图；没画 edge 间计数怎么同步、时钟怎么对齐；2020 数据 |

## C. 书没提但每张图都踩着的（§10 / §11 候选）

8. **多机房的时钟与计数同步**（p.68 两句话带过）：IETF RateLimit 草案 FAQ #5 明说「不用 UNIX 时间戳，因为需要时钟同步协议，时钟偏移、非单调都是问题」；Cloudflare 文档「counters … per-data-center scope」「delay of up to a few seconds」；Cloudflare 博客：anycast 保证同 IP 到同 PoP，所以各 PoP 本地计数、不做全局同步；Kong 给 overage 公式。→ 问题 4。
9. **限流器自身容量**（§10 反推）：p.52「large number of requests」无数字；p.56「10,000 requests per second」全局桶；p.67「millions of users」。Kong 博客「even Redis = milliseconds of additional latency for every request」。Cloudflare/Lyft 用本地缓存过限 key 把 Redis 挪出热路径。锚点：第一章 Redis 单实例 ~18 万 SET/s。→ 问题 9。
10. **背压与限流**（§11 全书缺失）：图 4-13 option 2 message queue、p.64「enqueue the rate-limited requests」——无界排队 = 内存爆炸；哪些请求能排队（幂等）；Kong throttling 220KB/连接；Stripe load shedding 503；IETF FAQ #6 「503 + Retry-After 表示饱和」。→ 问题 10。

## D. 三类框架自查（每题至少想到三类）

- 算法选型：解决=选对算法；绕开=分层（边缘粗+服务细）；消除=不自己写，用商业网关默认。
- 原子性：解决=Lua/MULTI；绕开=先 INCR 再判断（set-then-get）；消除=本地单线程计数不需要跨进程原子。
- 日志内存：解决=只记通过的；绕开=滑动窗口计数器近似；消除=惩罚期（mitigation timeout）根本不记时间戳。
- 多机房：解决=统一时钟 + 全局同步；绕开=按 PoP 分额度本地计数；消除=用相对时间（delay-seconds）不用绝对时间戳。
- 参数调优：解决=压测定参；绕开=shadow 模式灰度观察；消除=从下游容量反推（限流值 = 容量 × 系数）。
- fail mode：解决=Redis HA；绕开=本地降级计数；消除=按端点分级——安全端点 fail-closed，廉价读端点 fail-open，问题拆没。
- 响应契约：解决=发标准头；绕开=客户端 SDK 封装；消除=被攻击直接断连不回 429（RFC 6585 §7.2）。
- 放哪层：解决=网关插件；绕开=服务内库；消除=分层各管一段。
- 容量：解决=Redis 集群；绕开=本地计数异步同步；消除=过限 key 本地缓存。
- 背压：解决=有界队列+超时；绕开=快速失败 429 让客户端排队；消除=无界队列直接禁掉。

## E. 数字清单（溯源用，详见 Q&A 附录 B）

书中：2 posts/s、10 accounts/day、5 rewards/week（p.52）；Twitter 300/3h、Google 300/60s（p.52，2026 现值未核实——docs.x.com / developers.google.com 本机不可访问）；bucket 4 / refill 2/s（图 4-4）；refill 4/min（图 4-6）；3 req/s（图 4-8）；5 req/min（图 4-9）；2 req/min（图 4-10）；7（正文）/ 5（图 4-11）；10,000 req/s（p.56）；Lyft 5/day、5/min（p.63–64）；Cloudflare 194 edge（2020，p.68）；400M 请求 0.003%（p.61，✅ 博客核实：270,000 来源、平均误差 6%）。
补的：nginx 128B/key（64 位平台，官方文档）；Kong 220KB/排队连接（官方 FAQ）；Cloudflare 400k req/s 单域攻击（博客）；Lyft 无 I/O timeout 连接挂 ~15 分钟（README）；Envoy Retry-After ≥1s（文档）；Redis 单实例 ~18 万 SET/s（第一章锚点）；sorted set 每条 ~100B（**估算，未实测**）。

## F. 待查证 → 已查证（见 notes/第四章-查证-*.md）

- [x] RFC 6585 §4 / §7.2 ✅；RFC 9110 §10.2.3 ✅；IETF ratelimit-headers-12 ✅（仍草案）
- [x] Redis INCR 页 rate limiter pattern + race condition 原文 ✅；EVAL ✅；TIME ✅；SENTINEL/CLUSTER ✅（200）
- [x] Stripe：token bucket、fail open、dark launch ✅
- [x] Cloudflare 博客：0.003%、两数字、异步增量、per-PoP ✅；Cloudflare 规则文档：per-data-center scope、mitigation timeout ✅
- [x] Kong adv：disable_penalty、fallback local、overage 公式、throttling 220KB ✅；Kong window types ✅；Kong 博客 ✅
- [x] Envoy rate limit filter：failure_mode_deny 默认 false、Retry-After ✅
- [x] nginx limit_req：leaky bucket、burst/nodelay、默认 503、128B/key、dry_run ✅
- [x] AWS API Gateway：token bucket、best-effort、4 屧顺序 ✅；AWS Time Sync ✅
- [x] Shopify limits：leaky bucket 计量式定义、backoff 1s ✅
- [x] Lyft/envoy ratelimit README：local cache、deadline/timeout 分层、shadow_mode、near_limit 80% ✅
- [x] ClassDojo：naive refiller 批评、sorted set、blocked still count ✅
- [x] MDN 429 ✅
- [ ] GCP rate-limiting strategies（书 ref [1]）：000 ✗ 未核实
- [ ] SRE Book Handling Overload：000 ✗ 未核实
- [ ] X/Twitter API 现行限额：000 ✗ 未核实
- [ ] Google docs API limits：000 ✗ 未核实
- [ ] redis-cell（GCRA）：链接 200 但 README 未读到 ✗ 未核实

## 输出要求模板（写作阶段用）

每题固定结构：书中在哪 → 问题是什么 → 图示审查（配一张关键图）→ 名词先看懂 → 可选方案表（三类框架标注）→ ⭐最佳实践 → 伪代码（8–25 行含失败路径）→ 延伸阅读。开头速查表 + 名词表 + 图示审查表；结尾第二遍重读 + 附录 A/B。
