# GLOSSARY（系统设计面试 · 跨章节术语库）

> 用法：每个章节的 Q&A 文档里的「名词与缩写速查」表，最终上收到这里。
> 本章术语库只有一个上下文（单 bounded context），ADR 以后需要时放 `system-design-interview/docs/adr/`。
> 规则：每个术语 = 缩写全称 + 一句白话 + 权威链接。新增术语优先来自已查证来源，未查证的标「待核实」。

## 已收录（按章节）

### 第一章（已收录，来源见 Q&A/Q&A-第一章.md 与 notes/ 查证文件）

- **SPOF**（Single Point of Failure，单点故障）：一个部件坏了全系统停；第一章每个架构图都要问「谁挂了会怎样」。
- **LB**（Load Balancer，负载均衡器）：把流量分给多台服务器；自身高可用靠 DNS 多 A、VRRP VIP 或云跨 AZ。[NGINX 负载均衡](https://www.nginx.com/resources/glossary/load-balancing/)
- **DNS / TTL**：域名 → IP 的电话簿；TTL 是记录有效期，故障切换速度受它限制。[MDN DNS](https://developer.mozilla.org/en-US/docs/Glossary/DNS)
- **主从复制 / 半同步 / 异步**：主写从读；异步写完即返回（丢最近数据），半同步等从库 ack（默认 AFTER_SYNC 不丢已提交事务），完全同步每写都等（几乎不用）。[MySQL 半同步](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync.html)
- **GTID / LSN**：复制位点，记录「同步到哪了」；选新主时挑位点最新的从库。
- **脑裂 / 围栏**：出现两个主库同时写；用 fencing 给旧主加隔离标记阻止它继续写。
- **共识 / Raft / Quorum**：多节点多数派投票；3 节点至少 2 个同意才提交。Quorum 一词两义：这里是多数派投票达成共识；Dynamo 的 W / R 只是读写集合重叠、没有共识，见第六章「N / W / R 读写法定人数」。[Raft](https://raft.github.io/)
- **RPO / RTO**：最多能丢多少数据 / 故障后多久恢复；异步复制 RPO>0，半同步 RPO=0。
- **Cache Aside / Lease**：先查缓存、未命中查库回填、写时删缓存；Lease 租约（miss 发 token、delete 作废旧 token）挡住「旧值后写回」。[AWS 缓存模式](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html) / [NSDI'13 Memcache](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf)
- **CDC**：Change Data Capture，监听数据库变更日志转发失效/同步，如 Debezium。[Debezium](https://debezium.io/documentation/)
- **穿透 / 击穿 / 雪崩**：查不存在数据 / 热点 key 过期 / 大量 key 同时过期；对策是布隆过滤器、随机 TTL、singleflight（布隆过滤器独立条目见第六章）。
- **一致性哈希 / 哈希槽**：节点增减只迁移部分 key；Redis Cluster 用 16384 个槽（完整定义与「环 vs 槽」的分界见第五章）。[Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- **熔断 / 降级 / singleflight**：依赖故障停止调用返回兜底；同 key 只允许一个回源。[Martin Fowler CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html) / [Go singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight)
- **CDN / 回源 / Origin Shield**：边缘节点缓存静态资源；回源收敛层减少打到源站的请求。[MDN CDN](https://developer.mozilla.org/en-US/docs/Glossary/CDN)
- **GeoDNS / GSLB / Anycast**：按地理位置返回最近机房 IP；多个地点宣告同一 IP 让网络就近路由。[Route 53 故障转移](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html) / [RFC 4786](https://www.rfc-editor.org/rfc/rfc4786)
- **Session / JWT / PASETO / 无状态**：服务端保存登录态；或发签名令牌让服务器无状态，任意实例都能处理请求。[OWASP Session](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) / [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519)
- **HPA / ASG**：按 QPS/CPU/P95/队列深度自动增减实例；有滞后，需冷却与预热。[K8s HPA](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- **消息队列 / ack / 幂等 / DLQ**：异步缓冲；消费者处理成功再确认；同请求执行多次结果相同；重试仍失败进死信队列。[Kafka 文档](https://kafka.apache.org/documentation/) / [Stripe 幂等键](https://docs.stripe.com/api/idempotent_requests)
- **Outbox / Saga / TCC**：业务与消息同事务落表再投递；跨服务多步每步可补偿；Try-Confirm-Cancel 业务自实现柔性事务。[Microservices Outbox](https://microservices.io/patterns/data/transactional-outbox.html) / [Seata TCC](https://seata.apache.org/docs/user/mode/tcc)
- **分片 / 热 key / CQRS**：按分片键拆表；热点 key 单独治理（本地缓存/副本/加盐）；读写分离的查询读模型。[Martin Fowler CQRS](https://martinfowler.com/bliki/CQRS.html)
- **可观测性**：日志 + 指标 + 链路追踪，旁路上报不拖慢业务。[OpenTelemetry](https://opentelemetry.io/docs/)

### 第二章（已收录，来源见 Q&A/notes/ 查证文件）

- **SLI**（Service Level Indicator）：对服务某一侧面的量化测量，如可用性、延迟、错误率。
- **SLO**（Service Level Objective）：由 SLI 测量的目标值，如「99.9% 请求在 300ms 内完成」。
- **SLA**（Service Level Agreement）：带「达不成目标有什么后果」条款的合同；没有后果的只是 SLO。判据：问「不达标会怎样」，没有后果就是 SLO。[SRE Book SLO 章](https://landing.google.com/sre/sre-book/chapters/service-level-objectives)
- **错误预算**（Error Budget）：1 − SLO 目标，允许不可靠的额度；用完冻结发布。
- **burn rate**：相对 SLO 消耗错误预算的速度；标准告警 14.4×/1h、6×/6h、1×/3d。
- **nines（几个九）**：可用性的俗称；99.9% = 三个九。99.9% ≈ 每年 8.77 小时停机。
- **QPS**：每秒请求/查询数。**DAU / MAU**：日活 / 月活用户。**峰值系数**：峰值 QPS ÷ 均值 QPS，普通服务 2–10×，事件驱动 10–20×。
- **1024 进制（KiB/MiB/GiB/TiB/PiB）**：IEC 二进制单位。[NIST 二进制前缀](https://physics.nist.gov/cuu/Units/binary.html)
- **1000 进制（KB/MB/GB/TB/PB）**：SI 十进制；硬盘厂商和云账单用这个口径。
- **延迟量级（2020s）**：内存 ~80–100ns；NVMe 随机读 ~70–110µs；同机房 RTT 数百 µs；跨洲 100ms+。查 [Colin Scott 交互工具](https://colin-scott.github.io/personal_website/research/interactive_latency.html)（2012 后为外推值）。
- **zstd / lz4 / brotli / gzip**：压缩算法；文本类压缩比 2.7–4.5×，lz4/zstd 压缩吞吐 500MB/s 以上。
- **Snowflake ID**：64 位唯一 ID（1 符号位 + 41 时间位 + 10 机器位 + 12 序列位）= 8 字节。
- **egress 费用**：云出网流量费；AWS 美区约 0.05–0.09 美元/GB（随日期变动）。
- **Zipf 定律 / 80-20**：少量热门数据占大头，是缓存容量估算的依据。

### 第三章（已收录，来源见 Q&A/notes/第三章-查证-*.md 与 第三章-术语沉淀.md）

- **四步框架**（4-step framework）：系统设计面试的通用流程——理解问题定范围 → 高层设计并获认可 → 深入设计 → 收尾；45 分钟参考 3–10 / 10–15 / 10–25 / 3–5（书自述 rough guide）。本书 p.42–50。
- **功能需求 / 非功能需求**（Functional Requirement / Non-Functional Requirement，FR / NFR）：系统「要做什么」vs「要做得怎样」（规模、延迟、可用性、一致性、安全、合规）；澄清阶段两类都要问。工业界常用的 NFR 分类见云厂商架构框架。[Azure Well-Architected 五支柱](https://learn.microsoft.com/en-us/azure/well-architected/) / [AWS Well-Architected 六支柱](https://aws.amazon.com/architecture/well-architected/)
- **buy-in**：面试官对你的方案点头认可，再往下走；Step 2 的出口条件。本书 p.44。
- **deep dive**（深入设计）：挑 1–2 个关键组件讲到数据结构、选型理由和失败路径，不是每个组件都讲。本书 p.46–47。
- **red flag / over-engineering**（减分信号 / 过度设计）：面试官警惕的表现——为「设计纯粹」堆组件、忽略代价；思维狭隘、固执也是。本书 p.42。
- **trade-off**（权衡）：选 A 得到什么、放弃什么、什么条件下该换 B；口头表达用条件句「在 X 下选 A 因为 Y，Z 变了换 B」。本书 p.42、p.50。
- **ADR**（Architecture Decision Record，架构决策记录）：一页纸记录一个决策，五段：标题 / 背景（冲突的「力」，价值中立）/ 决策（"We will …"）/ 状态 / 后果；是 trade-off 的书面版。[adr.github.io](https://adr.github.io/) / [Nygard 2011](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- **rubric / 评分锚点**（rubric / anchor）：评分表 / 每个分数档对应的「可观察表现」；锚点按级别变，同一设计 mid 与 senior 得分不同。公司官方评分表不公开，流传版均为重构。[interviewersignal 整理（第三方）](https://interviewersignal.com/blog/system-design-interview-scoring-rubric)
- **Bearer token / Authorization 头**：令牌放请求头 `Authorization: Bearer <token>` 传给服务器；不要放 URL 查询参数。与第一章「Session / JWT / PASETO」条目互补（那里讲令牌内容，这里讲传输位置）。[RFC 6750 §2.1](https://www.rfc-editor.org/rfc/rfc6750)
- **OAuth 2.0 安全 BCP**（RFC 9700，2025-01）：OAuth 2.0 最佳现行实践，§4.3.2 明确「Clients MUST NOT pass access tokens in a URI query parameter」；本书第 3、11 章的 `?auth_token=` 画法违反此条。[RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)
- **共享缓存 / 私有缓存**（shared cache / private cache）：CDN、代理是共享缓存——一份响应发给很多人；浏览器是私有缓存——只给一个人。个性化内容绝不能进共享缓存。[MDN Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control) / [RFC 9111 §5.2.2.7](https://www.rfc-editor.org/rfc/rfc9111)
- **`Cache-Control: private`**：HTTP 响应头，告诉共享缓存「这是个人内容，别存」；忘加的后果是个人信息泄露给其他用户。同上。
- **load shedding（负载减载）**：过载时主动拒绝多余请求、保住能处理的；限流分两层——认证前按 IP 粗限流，认证后按用户细限流（限流器本体与分层细节见第四章条目）。[AWS Builders' Library](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/)
- **fan-out**（fan-out on write / on read，推 / 拉）：一条帖子分发给所有好友的过程；写时预计算（读快、热 key 问题）或读时实时聚合（不活跃用户省资源、读慢）。本书 p.171–173（第十一章正式展开）。
- **信封估算**（back-of-the-envelope estimation）：用常见性能数字手算量级，判断方案是否可行。第二章核心术语，此处补收。本书第二章。
- **checkpoint / 最小输出物**（检查点 / minimum output）：面试流程术语——每个阶段到点检查是否有「最小可交付物」（假设清单、能走通一条请求的图、一个组件讲到失败路径、三条改进），没有就收缩。来源是第三章 Q&A 问题 8 的最佳实践，书中无此说法。

### 第四章（已收录，来源见 Q&A/notes/第四章-查证-*.md）

- **限流器**（Rate Limiter）：控制「一个客户端一段时间内最多发多少请求」，超了就拒；三要素：按谁算（key）、多长时间（window）、超过怎么办（action）。[Cloudflare 规则文档](https://developers.cloudflare.com/waf/rate-limiting-rules/)
- **令牌桶**（Token Bucket）：桶里攒令牌、按速率补、满了溢出；每请求拿走一个，没令牌就拒。两参数：桶容量（burst）和补充速率（refill rate）。[AWS API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html) / [Stripe](https://stripe.com/blog/rate-limiters)
- **漏桶**（Leaky Bucket）：一词两义——**计量式**（Shopify/nginx/Cloudflare：按速率漏出、桶满即拒、允许突发，与令牌桶同构）与**队列式**（本书 p.58：排队、固定速率消费、队满即丢）。谈漏桶先问是哪一种。[Shopify](https://shopify.dev/docs/api/usage/limits) / [nginx limit_req](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)
- **固定窗口计数器**（Fixed Window Counter）：时间切等长格子，每格一个计数器，到顶就拒；边界处能放过约 2 倍额度。Kong OSS 与 Lyft 默认用它。[Kong 博客](https://konghq.com/blog/engineering/how-to-design-a-scalable-rate-limiting-algorithm)
- **滑动窗口日志**（Sliding Window Log）：记每个请求的时间戳，来新请求时删掉窗口外的、数剩下的；最精确但内存随请求数线性涨。[ClassDojo](https://engineering.classdojo.com/blog/2015/02/06/rolling-rate-limiter/)
- **滑动窗口计数器**（Sliding Window Counter，近似算法）：只存「上一窗口计数 + 本窗口计数」，按当前窗口进度加权估计；Cloudflare 实测 4 亿请求误判 0.003%，Kong 与 Cloudflare 默认它。[Cloudflare 博客](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
- **惩罚期**（mitigation timeout / penalty）：触限后固定封一段时间；对应「被拒请求也计数」语义。[Cloudflare](https://developers.cloudflare.com/waf/rate-limiting-rules/) / [Kong adv](https://developer.konghq.com/plugins/rate-limiting-advanced/)
- **读-改-写竞态**（get-then-set race）：两进程同时读旧值、各自加一、互相覆盖，计数少加。[Kong 博客](https://konghq.com/blog/engineering/how-to-design-a-scalable-rate-limiting-algorithm)
- **先写后判**（set-then-get）：先 INCR 拿到新值再判断是否超限，INCR 原子所以不丢数。[Redis INCR](https://redis.io/docs/latest/commands/incr/)
- **INCR / EXPIRE / MULTI**：INCR 原子加一，EXPIRE 设过期；两条分开发不原子（INCR 后崩、EXPIRE 没发 = key 永不过期）；用 MULTI…EXEC 或 Lua 绑成一步。[Redis INCR rate limiter pattern](https://redis.io/docs/latest/commands/incr/)
- **Lua 脚本**（Redis EVAL）：多条命令送服务端一次执行、中途不插队；限流「判断 + 计数 + 设 TTL」的标准写法。[Redis EVAL](https://redis.io/docs/latest/commands/eval/)
- **Sorted Set**（ZSET）：按 score 排序的集合；滑动窗口日志用时间戳做 score。[ClassDojo](https://engineering.classdojo.com/blog/2015/02/06/rolling-rate-limiter/)
- **粘性会话**（Sticky Session）：同一客户端总打同一台限流器，省掉跨节点同步；节点故障丢状态、负载不均，书和 Kong 都不推荐。[Kong 博客](https://konghq.com/blog/engineering/how-to-design-a-scalable-rate-limiting-algorithm)
- **最终一致性**（Eventual Consistency）：各节点先各记各的、过一会儿同步；额度最多被放大「同步间隔 × 节点数 × 单节点速率」。[Kong adv](https://developer.konghq.com/plugins/rate-limiting-advanced/)
- **过限 key 本地缓存**（over-limit cache）：已超限的 key 在网关内存里记一下，后续不再查 Redis。Lyft 与 Cloudflare 都用。[Lyft ratelimit](https://github.com/envoyproxy/ratelimit)
- **时钟偏移**（Clock Skew）：不同机器的「现在」差几毫秒到几秒还可能回拨；IETF RateLimit 草案因此只用相对秒数不用 UNIX 时间戳。[IETF draft](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)
- **NTP / 闰秒涂抹**（Leap Smearing）：NTP 对齐时钟；闰秒时云厂商把一秒摊到一天里慢慢抹掉，避免时钟倒退。[AWS Time Sync](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/set-time.html)
- **fail-open / fail-closed**：依赖挂了是放行还是拒绝。Stripe、Envoy 默认 fail-open；登录/支付端点应 fail-closed。[Stripe](https://stripe.com/blog/rate-limiters) / [Envoy](https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/rate_limit_filter)
- **本地降级**（fallback to local）：Redis 断了改用节点内存计数、恢复后同步。[Kong adv](https://developer.konghq.com/plugins/rate-limiting-advanced/)
- **PoP**（Point of Presence，接入点）：云厂商全球边缘机房；anycast 让同一 IP 总落同一 PoP，所以 Cloudflare 按 PoP 各算各的限流。[Cloudflare 博客](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
- **Redis Sentinel / Cluster**：Sentinel 监控主从自动切；Cluster 按 16384 槽分片。[Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/) / [Cluster spec](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- **429 Too Many Requests**：RFC 6585 的「请求太多」状态码；SHOULD 带说明、MAY 带 `Retry-After`。[RFC 6585 §4](https://www.rfc-editor.org/rfc/rfc6585)
- **Retry-After**：RFC 9110 §10.2.3 标准头，告诉客户端等多少秒再来；书里的 `X-Ratelimit-Retry-After` 是非标拼法。[RFC 9110 §10.2.3](https://www.rfc-editor.org/rfc/rfc9110)
- **RateLimit / RateLimit-Policy 头**（IETF 草案）：正在标准化的限流头 `RateLimit: "policy";a=剩余;w=窗口秒数`；2026-11 仍是 draft-12。[draft-ietf-httpapi-ratelimit-headers](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)
- **X-Ratelimit-Limit/Remaining/Reset**：事实上的厂商惯例头，Reset 语义各家不同。[IETF draft 附录](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)
- **503 vs 429**：429 = 你发太多（客户端的错）；503 = 我整体过载（服务端的错）。nginx limit_req 默认回 503。[nginx](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) / [Stripe](https://stripe.com/blog/rate-limiters)
- **API Gateway**（API 网关）：所有 API 流量统一入口，顺手做鉴权、限流、TLS 终止。[Kong 博客](https://konghq.com/blog/engineering/how-to-design-a-scalable-rate-limiting-algorithm)
- **纵深分层限流**：边缘按 IP 粗限 → 网关按租户/API key 限 → 服务内按业务规则限；AWS API Gateway 四层按序生效。[AWS API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)
- **影子模式**（Shadow Mode / Dry Run）：规则只记指标不真拦，用来观察会拦多少正常流量再调阈值；Stripe 叫 dark launch，nginx 叫 `limit_req_dry_run`。[Stripe](https://stripe.com/blog/rate-limiters) / [nginx](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)
- **near_limit 指标**：Lyft ratelimit 统计「达到阈值 80% 但没超」的请求数。[Lyft ratelimit](https://github.com/envoyproxy/ratelimit)
- **背压**（Backpressure）：下游忙不过来时把「慢」的信号传回上游；限流是最粗暴的背压。队列必须有界、有超时。[Kong FAQ](https://developer.konghq.com/plugins/rate-limiting-advanced/)
- **负载脱落**（Load Shedding）：系统吃紧时主动丢低优先级请求保高优先级；Stripe 对非关键方法超 80% 配额回 503。[Stripe](https://stripe.com/blog/rate-limiters)
- **kill switch**（限流器开关）：规则本身出错时能一键关掉。[Stripe](https://stripe.com/blog/rate-limiters)

### 第五章（已收录，来源见 Q&A/notes/第五章-查证-*.md 与 第五章-术语沉淀.md）

- **一致性哈希**（Consistent Hashing）：把服务器和 key 都哈希到同一个环上，key 顺时针找下一个服务器；节点增减只动相邻区段的 key。Karger 等 1997 年提出（原论文本机未达，经 Dynamo / CS168 参考文献确认标题）；「只迁移 k/n」是**期望值**，有方差（CS168：「in expectation, adding the nth server causes only a 1/n fraction of the objects to relocate… There is non-trivial variance」）。与哈希槽的分界：无协调者（客户端 / LB 各自算）用环，有协调者用槽。[CS168 Lecture #1](http://theory.stanford.edu/~tim/s16/l/l1.pdf)
- **哈希环 / 哈希空间**（Hash Ring / Hash Space）：哈希函数的输出范围（SHA-1 是 0 到 2^160−1）首尾相连成一个圆；服务器按名字 / IP 的哈希落在圆上，key 也落在圆上。Dynamo：「the output range of a hash function is treated as a fixed circular space or "ring"」。[Dynamo §4.2](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- **重哈希问题**（Rehashing Problem）：`hash(key) % N` 在 N 变化时几乎全部 key 换位置，缓存全 miss、源站被打爆。HAProxy 叫 `map-based`：「most mappings are changed when the server count changes… inconvenient with caches」。[HAProxy hash-type](https://docs.haproxy.org/2.9/configuration.html)
- **虚拟节点**（Virtual Node，vnode / token）：一台物理机在环上占多个点；解决「环段大小随机」和「key 分布不均」。**一词两义**：Tom White 把它叫「replicas of cache points」；Dynamo / Cassandra / Swift 里的 replica 是**数据副本**（replication factor），两者不是一回事。[Cassandra 架构文档](https://cassandra.apache.org/doc/latest/architecture/dynamo.html) / [Tom White](https://tom-e-white.com/2007/11/consistent-hashing.html)
- **分区 / 段**（Partition / token range）：环上相邻两个 token 之间的哈希区间，由顺时针方向的下一个节点负责；一个物理节点有 vnode 后负责多个分区。[Cassandra 架构文档](https://cassandra.apache.org/doc/latest/architecture/dynamo.html)
- **受影响区间**（Affected Range）：加 / 删一个节点后需要迁移的 key 范围——从新节点位置逆时针走到上一个服务器为止（本书 p.82–83）。书图 5-14 与图 5-8 像素相同，没有画出区间。
- **确定性 token 分配**（deterministic token allocation）：不随机选 token，而是算出一组让环均匀的少量 token；Cassandra 3.x+ 用它取代 2.x 的「随机 256 个 token」。原话：「intelligently picks tokens such that the ring is optimally balanced while requiring a much lower number of tokens per physical node」。[Cassandra 架构文档](https://cassandra.apache.org/doc/latest/architecture/dynamo.html)
- **异构加权**（heterogeneous nodes / weight）：性能强的机器多占 vnode。CS168：「if one server is twice as big as another, it should have twice as many virtual copies」；Envoy：「inserting 100 entries on the ring for host A and 200 entries for host B」。本书没提。[CS168](http://theory.stanford.edu/~tim/s16/l/l1.pdf) / [Envoy](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers)
- **负载偏差 / 标准差**（standard deviation of load）：各节点 key 数偏离均值的程度，衡量「环平不平」。Tom White 模拟 10 节点 1 万 key：200 副本 ≈ 5%、100 副本 ≈ 10%；CS168 给 k ≈ log₂ n。本书 p.82 的「100–200 个」省了实验条件。[Tom White](https://tom-e-white.com/2007/11/consistent-hashing.html)
- **固定分区 / 哈希槽**（Fixed Partition / Hash Slot）：先把哈希空间切成固定数量的槽，再把槽分给节点；元数据 O(槽)、迁移按槽搬。Redis Cluster 的 16384 槽见第四章条目；Dynamo 最终的 Strategy 3「Q/S tokens per node, equal-sized partitions」，「reduces the size of membership information… by three orders of magnitude」；Swift 叫「Partitioned consistent hashing ring」。[Dynamo §6.2](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) / [Redis Cluster spec](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- **哈希标签**（Hash Tag）：Redis Cluster 里 key 含 `{...}` 时只对花括号里的内容做哈希，让相关 key 落同一槽（如 `{user1000}.following` 与 `{user1000}.followers`）。[Redis Cluster spec](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- **MOVED / ASK 重定向**：Redis Cluster 客户端找错节点时收到 MOVED（槽永久在别处，更新本地映射）或 ASK（槽正在迁移，这次去目标节点问，下次还来原节点）。[Redis Cluster spec](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- **Ketama**：memcached 客户端最早的一致性哈希实现（Last.fm），现在 nginx `hash … consistent` 和 Envoy ring hash 都用这个名字。[nginx upstream](https://nginx.org/en/docs/http/ngx_http_upstream_module.html) / [Envoy](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers)
- **Maglev**：Google 的一致性哈希负载均衡算法，固定 65537 项查找表；查找和建表比 ring hash 快（约 5×/10×），但删节点时「approximately double the keys will move」。原论文本机未达，仅引 Envoy 文档。[Envoy](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers)
- **有界负载一致性哈希**（Bounded-Load Consistent Hashing）：查找时如果目标节点负载超过「平均 × factor」，就顺延到下一个节点；HAProxy `hash-balance-factor`「Reasonable values are from 125 to 200」。原论文（Microsoft Research）本机未达。[HAProxy](https://docs.haproxy.org/2.9/configuration.html)
- **惰性迁移 vs 主动迁移**（lazy vs eager rebalancing）：缓存场景可以不搬——请求 miss 后自然回源，旧副本等 TTL 过期（CS168：「one can get away with doing nothing」）；存储场景必须搬，还要处理迁移中的读写（ASK）。存储场景的新节点加入（bootstrap）必须 eager，且搬失败要能重试：Cassandra「In the case of any unavailable replica, the consistent bootstrap process will fail.」（第六章）。[CS168](http://theory.stanford.edu/~tim/s16/l/l1.pdf)
- **哈希键**（Hash Key）：拿什么去做哈希——服务器侧用名字或 IP，请求侧用 URL / 用户 ID / cookie。用 IP 的坑：云主机换 IP 整环重排；多台 LB 要保证「all servers have the exact same IDs」。[HAProxy](https://docs.haproxy.org/2.9/configuration.html)
- **哈希函数混合性**（mixing / avalanche）：哈希输出要均匀分散；Tom White「it is important to have a hash function that mixes well… MD5 hashes are recommended」；HAProxy 默认 sdbm + avalanche；Redis 用 CRC16。[Tom White](https://tom-e-white.com/2007/11/consistent-hashing.html) / [HAProxy](https://docs.haproxy.org/2.9/configuration.html)
- **环视图**（Ring View / membership）：每个客户端或 LB 本地保存的「谁在环上、在哪」；视图不一致 = 同一 key 两边算出不同节点 = 缓存击穿。Tom White：「it is only the client that needs to implement the consistent hashing algorithm」；Cassandra 靠 gossip 传播 token 映射。[Tom White](https://tom-e-white.com/2007/11/consistent-hashing.html) / [Cassandra](https://cassandra.apache.org/doc/latest/architecture/dynamo.html)
- **临时故障 vs 永久移除**：节点崩溃不该立即重平衡，否则它负责的 key 全部 miss；只有运维确认缩容才摘。Cassandra：「Cassandra will never remove a node from gossip state without explicit instruction from an operator… to allow Cassandra nodes to temporarily fail without causing data to needlessly re-balance」。[Cassandra](https://cassandra.apache.org/doc/latest/architecture/dynamo.html)
- **热 key 与一致性哈希的关系**（第五章对第一章「热 key」条目的纠正）：一致性哈希**不**解决单个热 key，只让 key 空间均匀；Dynamo 原话「assuming the access distribution of keys is not highly skewed… enough keys in the popular end」。热 key 治理方法见第一章「分片 / 热 key / CQRS」条目。[Dynamo §6.2](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- **算法复杂度攻击 / hash-flooding**（Algorithmic Complexity Attacks）：攻击者构造一批哈希到同一桶的输入，让哈希表退化成链表（O(n²)）；落到一致性哈希 = 把海量请求挤到同一个节点。Crosby & Wallach 2003：「if each element hashes to the same bucket, the hash table will also degenerate to a linked list… universal hash functions can be used to make hash functions that are not predictable by an attacker」。对策：加密哈希 / 带密钥哈希（SipHash，未核实）/ 限制单 key 速率。[Crosby & Wallach, USENIX Security 2003](https://www.usenix.org/legacy/events/sec03/tech/full_papers/crosby/crosby.pdf)

### 第六章（已收录，来源见 Q&A/notes/第六章-查证-*.md 与 第六章-术语沉淀.md）

- **CAP 定理**（Consistency, Availability, Partition tolerance）：分布式系统遇到网络分区时，一致性和可用性只能保一个；C 的严格定义是「线性一致」。Gilbert & Lynch 2002 §2.1：「Atomic, or linearizable, consistency is the…」；「分区」是网络断连不是节点宕机，图 6-3 把它画成节点打叉是误画。[Gilbert & Lynch 2002（NUS 自存档）](https://www.comp.nus.edu.sg/~gilbert/pubs/BrewersConjecture-SigAct.pdf) / [Cassandra Guarantees 页的 CAP 版本](https://cassandra.apache.org/doc/latest/cassandra/architecture/guarantees.html)
- **PACELC**（Partition? Else Latency vs Consistency）：分区时选 C 还是 A；没分区时还要在延迟和一致之间选。Abadi 2012 提出——未核实（本机不可访问），正文只作术语提及。
- **N / W / R 读写法定人数**（read/write quorum；N = replication factor 副本因子）：N 份副本里写等 W 份确认、读等 R 份返回。Dynamo：「Setting R and W such that R + W > N yields a quorum-like system. In this model, the latency of a get (or put) operation is dictated by the slowest of the R (or W) replicas.」与第一章「共识 / Raft / Quorum」一词两义：Raft 的 quorum 是多数派投票达成共识，Dynamo 的 W/R 只是读写集合重叠。典型值「A typical value of N used by Dynamo's users is 3」，生产实例 (3,2,2)。[Dynamo §4.5 / §6](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- **一致性级别**（Consistency Level，CL）：Cassandra 把 W/R 包装成菜单：ONE / TWO / THREE / QUORUM（n/2 + 1）/ ALL / LOCAL_QUORUM / EACH_QUORUM / LOCAL_ONE / ANY。「Write operations are always sent to all replicas, regardless of consistency level. The consistency level simply controls how many responses the coordinator waits for.」[Cassandra 架构页](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)
- **LOCAL_QUORUM / EACH_QUORUM**（机房内 / 每机房法定人数）：只在本机房凑多数派，别等跨洋。「reads are guaranteed to see the latest write from within the same datacenter. This is often sufficient as clients homed to a single datacenter will read their own writes.」同上。
- **一致性模型谱系**（consistency models）：从「读到的一定是最新」（强 / 线性一致）到「各自各的、迟早一致」（最终一致，见第四章）的谱系，中间还有 read-your-writes / 会话一致 / 因果一致；书只给两端不给中间档。Dynamo 把写协调者选成「the node that replied fastest to the previous read operation… increasing the chances of getting "read-your-writes" consistency」。[Gilbert & Lynch](https://www.comp.nus.edu.sg/~gilbert/pubs/BrewersConjecture-SigAct.pdf) / [DynamoDB 读一致性（默认最终一致）](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)
- **LWW**（Last-Write-Wins，最后写入胜出）：用时间戳比大小，新的盖旧的，不管内容；时钟不准会丢写（见第四章「时钟偏移」）。Cassandra：「Updates resolve according to the conflict resolution rule of last write wins. Cassandra's correctness does depend on these clocks, so make sure a proper time synchronization process is running such as NTP.」[Cassandra 架构页](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)
- **LWT**（Lightweight Transaction，轻量事务）：Cassandra 用 `IF NOT EXISTS` / `IF` 条件写做「比较并交换」，底层是 Paxos，线性一致但慢。「using IF NOT EXISTS will incur a non-negligible performance cost, because Paxos is used」。[Cassandra CQL DML](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/dml.html) / [Guarantees 页](https://cassandra.apache.org/doc/latest/cassandra/architecture/guarantees.html)
- **Coordinator / 协调节点**：接客户端请求、把读写扇出到副本、等够 W/R 个回应再答复客户端的节点。Dynamo：「Any Dynamo node can act as a coordinator for a read request. Write requests on the other hand will be coordinated by a node in the key's current preference list.」书的三张图画法各异，以这句为准。[Dynamo §6.4](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- **Preference list / 副本优先列表**：一个 key 的前 N 个健康节点，比 N 长、跳过不健康节点；跨 DC 时按 DC 分散。「Read and write operations involve the first N healthy nodes in the preference list, skipping over those that are down or inaccessible.」[Dynamo §4.3 / §5](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- **Vector clock / 向量时钟**（版本向量 version vector）：给每个版本挂一张「谁改过几次」的清单，判断两个版本谁先谁后；比得出先后的叫祖先（ancestor），比不出的叫兄弟（sibling = 冲突，两份都保留给客户端合并）。Dynamo 的截断方案：「When the number of (node, counter) pairs in the vector clock reaches a threshold (say 10), the oldest pair is removed… this problem has not surfaced in production.」注意 Cassandra 从未用过向量钟（2009 论文因写要先读改用时间戳）。[Dynamo §4.4](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- **Dotted version vector**（DVV）：向量钟改良版，时钟长度只跟协调者数量有关。Riak 用——未核实（docs.riak.com 子页不可达）。
- **CRDT**（Conflict-free Replicated Data Type，无冲突复制数据类型）：让数据结构天生可合并（计数器相加、集合取并），冲突不需要人解。Shapiro et al. 2011——未核实（hal.inria.fr 反爬）。
- **Sloppy quorum**（松散法定人数）：副本挂了就跳过它，用优先列表里下一个健康节点凑数，先保证写得进去。「all read and write operations are performed on the first N healthy nodes from the preference list, which may not always be the first N nodes encountered while walking the consistent hashing ring.」[Dynamo §4.6](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- **Hinted handoff**（提示移交）：替挂掉的节点暂存数据，带一张「这是替谁存的」便签，等它回来再交还（与第五章「临时故障 vs 永久移除」互引：崩溃不重平衡，靠 handoff 补）。Cassandra：「Hints are stored in flat files in the coordinator node's… directory… New hints will be retained for up to max_hint_window_in_ms of downtime (defaults to 3 h).」[Cassandra hints 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/hints.html) / [Dynamo §4.6](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- **Snitch / NetworkTopologyStrategy**（机架 / 机房感知放置）：让副本落在不同机房 / 机架，同机房挂了别一起没。「it allows Cassandra to spread replicas around your cluster to avoid correlated failures… Cassandra will do its best not to have more than one replica on the same "rack"」；CQL 示例 `{'class': 'NetworkTopologyStrategy', 'DC1' : 1, 'DC2' : 3}`。[Cassandra snitch 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/snitch.html) / [CQL DDL](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/ddl.html)
- **Gossip protocol**（八卦协议）：每个节点周期性随机挑一个同伴交换「我听说的 everyone 的状态」；状态用 (generation, version) 版本化——节点重启 generation 加一、version 每秒加一，旧状态自动被盖掉。「versioned with a vector clock of (generation, version) tuples, where the generation is a monotonic timestamp and version is a logical clock that increments roughly every second… Every second, every node… Picks a random other node in the cluster to exchange gossip endpoint state with.」[Cassandra 架构页](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)
- **Phi accrual failure detector**（φ 累积故障检测器）：不数「漏了几次心跳」，按历史延迟算「这台这么久没回有多不正常」，给个分数自己定阈值。Cassandra 2009：「Accrual Failure Detectors are very good in both their accuracy and their speed and they also adjust well to network conditions」；阈值 `phi_convict_threshold`「Default Value: 8」。[Cassandra LADIS 2009](http://www.cs.cornell.edu/Projects/ladis2009/papers/Lakshman-ladis2009.PDF) / [cassandra.yaml](https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html)
- **SWIM / 间接探测**（indirect probing）：我 ping 不通它，就请几个旁人替我 ping，都不通才算它死。「selects members at random and sends each a ping-req(M_j) message. Each of these members in turn… pings M_j and forwards the ack from M_j (if received) back」。[SWIM, OSDI 2002](https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf) / [Consul gossip 页](https://developer.hashicorp.com/consul/docs/architecture/gossip)
- **Anti-entropy / 反熵**：副本之间定期比对、把落后的补齐。Cassandra：「These techniques [read repair, hinted handoff] are only best-effort, however, and to guarantee eventual consistency Cassandra implements anti-entropy repair where replicas calculate hierarchical hash trees over their datasets called Merkle trees.」[Cassandra 架构页](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)
- **Merkle tree / 哈希树**：把数据两两哈希建成的树，比根就知道两边一不一样，顺着不同往下走定位到哪块不同。RFC 9162 §2.1.1：「these entries will be hashed to form the leaves of the Merkle Tree」；Dynamo：「leaves are hashes of the values of individual keys」。[RFC 9162 §2.1.1](https://www.rfc-editor.org/rfc/rfc9162.txt) / [Dynamo §4.7](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- **Repair（full / incremental / sub-range）**：Cassandra 的反熵修复，手动 `nodetool repair`；增量只修上次之后写过的分区，偶尔仍要 full。「Incremental repairs only repair data that's been written since the previous incremental repair… For this reason, full repairs should still be run occasionally.」「it's not run automatically by Cassandra. It is run by the operator via nodetool.」[Cassandra repair 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/repair.html)
- **Read repair / 读修复**：读的时候发现副本答案不一样，顺手把落后的修好。Dynamo：「repairs replicas that have missed a recent update at an opportunistic time and relieves the anti-entropy protocol from having to do it」；Cassandra 4.0+ 默认 blocking：「a response is not returned to the client until the read repair has completed」。[Dynamo §4.5](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) / [Cassandra read repair 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/read_repair.html)
- **Speculative retry / 推测读**：等太久就再发一份给别的副本，谁先回用谁。Cassandra 表选项默认 `99PERCENTILE`：「speculative retry may issue a redundant read request to an extra replica if the original replicas have not responded within a specified time window.」[Cassandra CQL DDL](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/ddl.html)
- **SSTable**（Sorted String Table）：按 key 排好序、写完就不改的磁盘文件，允许同一 key 多条记录。igvita：「a file which contains a set of arbitrary, sorted key-value pairs inside. Duplicate keys are fine」。[书 ref [9] igvita](https://www.igvita.com/2012/02/06/sstable-and-log-structured-storage-leveldb/) / [Cassandra storage engine 页](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html)
- **Memtable**（内存表；书叫「memory cache」，是误称）：内存里有序的写缓冲，满了整张刷成 SSTable；不是缓存、不能淘汰。RocksDB：「Once a memtable is full, it becomes immutable and replaced by a new memtable. A background thread will flush the content of the memtable into a SST file」；Cassandra：「Cassandra will stop accepting writes when the limit is exceeded until a flush completes.」[RocksDB MemTable wiki](https://github.com/facebook/rocksdb/wiki/MemTable) / [cassandra.yaml](https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html)
- **Commit log / WAL**（Write-Ahead Log，预写日志）：先把写操作顺序追加到磁盘日志再改内存，崩了可以重放。ACK 时机三选一：`commitlog_sync` = periodic（默认，10000 ms）/ group / batch（「Cassandra won't ack writes until the commit log has been flushed to disk」）。[Cassandra storage engine 页](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html) / [cassandra.yaml](https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html)
- **LSM-tree**（Log-Structured Merge Tree，日志结构合并树）：「先写内存 + 日志、再刷成有序文件、再后台合并」这套存储引擎的总称。Cassandra：「Compaction is a necessary background activity required by the 'merge' phase of Log Structured Merge trees.」[Cassandra storage engine 页](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html)
- **Compaction / 压实**（STCS / LCS / TWCS）：后台把多个 SSTable 合并成一个，顺手丢掉被覆盖的旧版本和删除标记；代价是写放大。「Compaction creates write amplification when several small SSTables on disk are read, merged, updates and deletes processed, and a new SSTable is re-written.」默认 STCS（「default: 4」）。书全章未出现。[Cassandra compaction / STCS](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/compaction/stcs.html)
- **Tombstone / 删除标记**：删除不真删，先写一个「已删」标记，等 compaction 时再清；超过 `gc_grace_seconds`（默认 864000 = 10 天）才回收。「Time to wait before garbage collecting tombstones (deletion markers)」。[CQL DDL](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/ddl.html)
- **Bloom filter / 布隆过滤器**：用很少内存回答「这个 key 一定不在 / 可能在」，可能误判有、绝不漏判（第一章「穿透 / 击穿 / 雪崩」提到的缓存穿透对策）。Cassandra：「The data definitely does not exist in the given file, or The data probably exists in the given file.」「stored in RAM, but are stored offheap」；默认假阳性率 0.01（Leveled 为 0.1）。[Cassandra bloom filters 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/bloom_filters.html) / [Redis BF 文档](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/)
- **读放大 / 写放大 / 空间放大**（read / write / space amplification）：一次逻辑读要碰几个文件、一次逻辑写要写几次磁盘、数据占的空间是原值几倍。Cassandra：「Every write of data in Cassandra is re-written multiple times, known as write amplification」；STCS 页：「This phenomenon is known as space amplification」。[Cassandra storage engine 页](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html)
