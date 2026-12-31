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
- **Snowflake ID**：Twitter 2010 年的 64 位 ID 布局——1 符号位（恒 0，有符号 64 位下置 1 会变负数）+ 41 位毫秒时间戳（自定义 epoch 1288834974657，69 年）+ 5 位机房 + 5 位机器 + 12 位序列（每毫秒 4096，超出则等下一毫秒）；无协调、大致按时间有序（k-sorted）、强依赖时钟（回拨即拒绝发号）。Twitter 原版是 Thrift 服务，美团 Leaf-snowflake 沿用。[snowflake-2010 README](https://raw.githubusercontent.com/twitter-archive/snowflake/snowflake-2010/README.mkd) / [IdWorker.scala](https://raw.githubusercontent.com/twitter-archive/snowflake/snowflake-2010/src/main/scala/com/twitter/service/snowflake/IdWorker.scala)（第七章改写）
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
- **Bloom filter / 布隆过滤器**：用很少内存回答「这个 key 一定不在 / 可能在」，可能误判有、绝不漏判（第一章「穿透 / 击穿 / 雪崩」提到的缓存穿透对策） 参数怎么定：RedisBloom `BF.RESERVE key errorRate capacity`——误判率 p 与预期元素数 n 决定内存，m/n = −ln p / (ln 2)² bit/元素；3650 亿条、1% 误判 → 约 437 GB（第八章独立计算），「省内存」只是相对全量映射而言。[RedisBloom 文档](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/)。Cassandra：「The data definitely does not exist in the given file, or The data probably exists in the given file.」「stored in RAM, but are stored offheap」；默认假阳性率 0.01（Leveled 为 0.1）。[Cassandra bloom filters 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/bloom_filters.html) / [Redis BF 文档](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/)
- **读放大 / 写放大 / 空间放大**（read / write / space amplification）：一次逻辑读要碰几个文件、一次逻辑写要写几次磁盘、数据占的空间是原值几倍。Cassandra：「Every write of data in Cassandra is re-written multiple times, known as write amplification」；STCS 页：「This phenomenon is known as space amplification」。[Cassandra storage engine 页](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html)

### 第七章（已收录，来源见 Q&A/notes/第七章-查证-*.md 与 第七章-术语沉淀.md）

- **UUID**（Universally Unique Identifier，通用唯一标识符）：128 位的标识符；**一词多义**——v4 是 122 位纯随机（无序），v1 是 100 ns 时间戳 + MAC 节点（泄露网卡地址），v7 是 48 位毫秒时间戳 + 74 位随机（按时间可排）。RFC 9562（2024-05，废止 RFC 4122）：「Implementations SHOULD utilize UUIDv7 instead of UUIDv1 and UUIDv6 if possible.」书里的「UUID」只指 v4。[RFC 9562 §5.4 / §5.7](https://www.rfc-editor.org/rfc/rfc9562.txt)
- **生日界**（birthday bound）：在 N 个可能值里随机取 n 个，出现至少一次重复的概率 ≈ 1 − e^(−n²/2N)。UUIDv4 每秒 10 亿个，约 86 年后重复概率到 50%（Wikipedia 原话「约 100 年」本机未核实，此为独立计算）。[RFC 9562 §6.7](https://www.rfc-editor.org/rfc/rfc9562.txt)
- **CSPRNG**（Cryptographically Secure Pseudorandom Number Generator，密码学安全伪随机数生成器）：生成既难预测又不易重复的随机数；RFC 9562 要求 UUID 随机位用它，并提醒「CSPRNG state is properly reseeded upon state changes, such as process forks」——fork 出的子进程不重播种会发重复随机数。[RFC 9562 §6.9](https://www.rfc-editor.org/rfc/rfc9562.txt)
- **auto_increment_increment / auto_increment_offset**：MySQL 自增的「步长」和「起点」；两台库分别设 (2, 1) 和 (2, 2)，就一台只发奇数、一台只发偶数，互不重复也不用同步。[Flickr ticket server](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/)
- **Ticket server**（发号服务器）：一台专用数据库，每次 `REPLACE INTO Tickets64 (stub) VALUES ('a'); SELECT LAST_INSERT_ID();` 拿一个全局唯一整数。Flickr 2006 年起用，**两台**奇偶分工，不做复制（书 7.3 画成单台 SPOF 是误读）。[Flickr ticket server](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/)
- **号段 / Segment**：一次从数据库取一段连续 ID（如 1000 个）放进应用内存慢慢发，数据库压力降到 1/step；Leaf-segment 用双 buffer，当前段用到 10% 就异步预取下一段，步长建议「高峰期 QPS × 600」。PostgreSQL 的 `CREATE SEQUENCE … CACHE` 是同一思路。[美团 Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html) / [PostgreSQL CREATE SEQUENCE](https://www.postgresql.org/docs/current/sql-createsequence.html)
- **自定义纪元（custom epoch / twepoch）**：时间戳位从哪一刻开始数。Twitter 用 1288834974657 ms（2010-11-04 01:42:54 UTC）；41 位毫秒只有 69 年，起点越近越晚溢出（Twitter 的到 2080-07）。[IdWorker.scala L25](https://raw.githubusercontent.com/twitter-archive/snowflake/snowflake-2010/src/main/scala/com/twitter/service/snowflake/IdWorker.scala)
- **worker ID / datacenter ID**（机器号 / 机房号）：snowflake 里区分节点的 10 位，**全局不能重**，启动时校验 0–31 / 0–1023；美团 Leaf 用 ZooKeeper 持久顺序节点自动分配并在本机文件缓存（弱依赖 ZK），Twitter 原版靠配置。[Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html) / [IdWorker.scala L41-49](https://raw.githubusercontent.com/twitter-archive/snowflake/snowflake-2010/src/main/scala/com/twitter/service/snowflake/IdWorker.scala)
- **时钟回拨**（clock rollback）：同一台机器的系统时钟被 NTP 跳钟、闰秒、VM 暂停或手动改时间往回拨（与第四章「时钟偏移」区分：偏移是机器之间「现在」不一致，回拨是同一台机器时间倒退）。snowflake 记住「上次发号时间」，发现现在更早就拒绝发号：Twitter 抛 `InvalidSystemClock`，Leaf 回拨 ≤5 ms 等两倍时间再试、否则报错并报警。[snowflake-2010 README](https://raw.githubusercontent.com/twitter-archive/snowflake/snowflake-2010/README.mkd) / [Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html)
- **NTP 步进 vs 微调（step vs ADJ）**：RFC 5905 规定偏差超过 125 ms 的步进阈值就直接跳钟（可能向后跳）、小于则慢慢调；1000 s 以上是 panic 阈值（第四章「NTP / 闰秒涂抹」讲的是闰秒，这里讲的是跳钟）。跳钟是回拨的主要来源，所以 snowflake 建议「run in a mode where ntp won't move the clock backwards」。[RFC 5905 §12](https://www.rfc-editor.org/rfc/rfc5905.txt)
- **k-sorted**（大致按时间有序）：Twitter 对 snowflake 的原始承诺——「(Roughly) Time Ordered … within a reasonable bound (we're promising 1s, but shooting for 10's of ms)」；跨机器同一毫秒不保证先后，与「严格单调」区分。[snowflake-2010 README](https://raw.githubusercontent.com/twitter-archive/snowflake/snowflake-2010/README.mkd)
- **趋势递增 vs 单调递增 vs 无空洞**：趋势递增 = 整体随时间变大但允许乱序；单调递增 = 下一个一定比上一个大；无空洞（gapless）= 连续不跳号。PostgreSQL：「nextval and setval calls are never rolled back, sequence objects cannot be used if "gapless" assignment of sequence numbers is needed」——事务回滚、重启、号段丢弃都会留空洞，发票号要单独加锁计数。[PostgreSQL CREATE SEQUENCE](https://www.postgresql.org/docs/current/sql-createsequence.html) / [Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html)
- **位域拼接（bit packing / bit-field layout）**：按位宽把多个字段拼进一个整数（`<<` 移位后 `|` 或起来）。书叫「divide and conquer」是误用，分治是递归划分子问题的算法范式。[IdWorker.scala L91-94](https://raw.githubusercontent.com/twitter-archive/snowflake/snowflake-2010/src/main/scala/com/twitter/service/snowflake/IdWorker.scala)
- **MAX_SAFE_INTEGER / JSON 大数失真**：JS 数字只有 53 位安全整数（9,007,199,254,740,991），64 位 ID 经 JSON 传到浏览器会被取整；RFC 8259 §6：「numbers that are integers and are in the range [-(2^53)+1, (2^53)-1] are interoperable」。[MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER) / [RFC 8259 §6](https://www.rfc-editor.org/rfc/rfc8259.txt)
- **可枚举 ID**（enumerable / predictable ID）：按顺序发的 ID 会暴露业务量（美团：「竞对在两天中午12点分别下单，通过订单id号相减就能大致计算出公司一天的订单量」）、可被遍历爬取；与「单调递增」需求互斥。[Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html)
- **ULID**（Universally Unique Lexicographically Sortable Identifier）：128 位 = 48 位毫秒时间戳 + 80 位随机，26 字符 Base32 字符串，字符串字典序就是时间序；与 UUID 兼容。[ulid/spec](https://raw.githubusercontent.com/ulid/spec/master/README.md)
- **ObjectId**（MongoDB）：96 位 = 4 字节秒级时间戳 + 5 字节每进程随机值 + 3 字节计数器；进程内生成、不分配机器号。[MongoDB 文档](https://www.mongodb.com/docs/manual/reference/method/ObjectId/)
- **Sonyflake**：Sony 的 snowflake 变体——39 位 10 ms 时间 + 8 位序列 + 16 位机器号，寿命 174 年，位长可配；单实例上限 256 / 10 ms。[Sonyflake README](https://raw.githubusercontent.com/sony/sonyflake/master/README.md)
- **Leaf**（美团点评分布式 ID 系统）：两种模式——Leaf-segment（数据库号段 + 双 buffer）与 Leaf-snowflake（Twitter 布局 + ZooKeeper 分配 workerID + 启动 / 运行中时钟检测），4C8G 压测近 5 万 QPS、TP999 1 ms。[Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html)
- **InnoDB 聚簇索引与主键长度**：InnoDB 每个二级索引行都带主键，主键越长索引越大；UUID 做 MySQL 主键不划算（Flickr：「GUIDs are big, and they index badly in MySQL」）。MySQL 官方页本机 403，转引美团博客。[Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html)

### 第八章（已收录，来源见 Q&A/notes/第八章-查证-*.md 与 第八章-术语沉淀.md）

- **301 / 308 永久重定向、302 / 307 临时重定向**：告诉浏览器「这个地址搬到别处了」。301 / 308 = 永久（RFC 9110 §15.4.2：「any future references to this resource ought to use one of the enclosed URIs」），302 / 307 = 临时（§15.4.3：「the client ought to continue to use the target URI for future requests」）。307 / 308 是「不许把 POST 改成 GET」的版本（§15.4.8：「the user agent MUST NOT change the request method」），对 GET 短链跳转无差别。[RFC 9110 §15.4](https://www.rfc-editor.org/rfc/rfc9110.txt)
- **启发式可缓存（heuristically cacheable）**，旧名 cacheable by default：没写 `Cache-Control` 时，缓存可以「猜」一个新鲜期。RFC 9110 §15.1 的清单：200 / 203 / 204 / 206 / 300 / **301** / 308 / 404 / 405 / 410 / 414 / 501——**302 和 307 不在清单里**；但清单只是默认值，「unless otherwise indicated by … explicit cache controls」。短链站 tinyurl 发 301 却附 `no-store`，就是用显式指令推翻默认。[RFC 9110 §15.1](https://www.rfc-editor.org/rfc/rfc9110.txt) / [RFC 9111 §4.2.2](https://www.rfc-editor.org/rfc/rfc9111.txt)
- **`Cache-Control: no-cache` vs `no-store`**：两个都像「别缓存」但意思不同——`no-cache`（RFC 9111 §5.2.2.4）= 可以存，但「MUST NOT be used to satisfy any other request without forwarding it for validation」，每次用都要问源站；`no-store`（§5.2.2.5）= 根本不许存。tinyurl 2020 年发 `max-age=0, no-cache, private`，2026 年升级成 `no-store, no-cache, must-revalidate`。与第三章「`Cache-Control: private`」（共享缓存不许存）互补。[RFC 9111 §5.2.2](https://www.rfc-editor.org/rfc/rfc9111.txt)
- **410 Gone**：「这个东西曾经有、现在故意没了、而且不会再有」。RFC 9110 §15.5.11：「Such an event is common for limited-time, promotional services」——带过期时间的短链到期就该回 410；从未存在过回 404（§15.5.5：「the 410 (Gone) status code is preferred over 404 if the origin server knows … that the condition is likely to be permanent」）。410 也是启发式可缓存的。[RFC 9110 §15.5.11](https://www.rfc-editor.org/rfc/rfc9110.txt)
- **base62 / base36（短码进制）**：把一个整数用 62 个字符（0-9 a-z A-Z）或 36 个字符（0-9 a-z）表示，比十六进制短。书的短链是 base62；YOURLS 默认 base36 全小写（`define( 'YOURLS_URL_CONVERT', 36 )`），官方说明「The number represent the "base" a sequential or random number will be converted in」。选 36 还是 62 的本质是「要不要区分大小写」。[YOURLS config-sample.php](https://raw.githubusercontent.com/YOURLS/YOURLS/master/user/config-sample.php) / [yourls.org/urlconvert](https://yourls.org/urlconvert)
- **短码 / slug / keyword（short code）**：短链里 `tinyurl.com/` 后面那一段。同一个东西三个名字：书叫 hashValue / shortURL，shlink 叫 short code / custom slug，YOURLS 叫 keyword。[shlink ShortUrl.php](https://raw.githubusercontent.com/shlinkio/shlink/develop/module/Core/src/ShortUrl/Entity/ShortUrl.php)
- **哈希截断（hash truncation）**：把哈希值砍到前 n 位当短码。位宽决定碰撞率：CRC32 只有 32 位（2³² ≈ 43 亿 < 3650 亿）不截断都不够；7 个十六进制字符只有 16⁷ ≈ 2.7 亿；7 个 base62 字符才是 3.5 万亿。书表 8-2 的列名是「Hexadecimal」，p.126 的「first 7 characters」没说单位。[RFC 1952 §2.3.1](https://www.rfc-editor.org/rfc/rfc1952.txt) / [RFC 1321](https://www.rfc-editor.org/rfc/rfc1321.txt)
- **NanoID**：用 CSPRNG 从指定字母表随机取 n 个字符的 ID 生成器（比 UUID 短）。shlink 的 `generateRandomShortCode` 就是 `NanoidClient()->formattedId($alphabet, $length)`，STRICT 模式 base62、LOOSE 模式 base36，默认 5 位、最小 4 位。随机短码不需要发号器，靠唯一键 + 重试兜底。[shlink functions.php](https://raw.githubusercontent.com/shlinkio/shlink/develop/module/Core/functions/functions.php)
- **加扰计数器（obfuscated counter，Sqids / Hashids）**：把顺序号经过一次可逆的「洗牌式」编码再对外——既有顺序号的唯一性，又不像自增那样可枚举。Sqids 自述「basically a decimal to hexademical conversion, but with a few extra features」，用 `prefix` 字符「to randomize sequential inputs」；黑名单 / `minLength` 变化会让同一输入对应多个输出，所以不能当「同链同码」的哈希用。第七章 L451 / L461 说的「加密 ID 用于短链」就是这一类。[Sqids README](https://raw.githubusercontent.com/sqids/sqids/main/README.md)
- **原子插入（`INSERT … ON CONFLICT DO NOTHING … RETURNING`）**：让数据库一条语句完成「查 + 插」，没有「先查后插」的竞态。PostgreSQL：「ON CONFLICT DO NOTHING simply avoids inserting a row as its alternative action」「Only rows that were successfully inserted … will be returned」→ 没返回行 = 已存在。MySQL / MariaDB 的 `INSERT IGNORE`「all errors are converted to warnings」把所有错误都降级，比定向的 `ON CONFLICT` 粗。[PostgreSQL INSERT](https://www.postgresql.org/docs/current/sql-insert.html) / [MariaDB INSERT IGNORE](https://mariadb.com/kb/en/insert-ignore/)
- **负缓存（negative caching）**：「这个 key 不存在」也缓存一小会儿。短链服务 11,600 读/秒里若有大量乱猜的短码（爬虫、枚举攻击），每次都打到数据库就是缓存穿透；把「不存在」以短 TTL（如 60 s）缓存，新建短码时再主动删掉这个负缓存键。[OWASP API4](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)
- **写后读（read-your-writes）与副本延迟**：用户刚创建短链立刻点，读请求落到了还没同步到的只读副本 → 404。对策：写后 N 秒内读主库、写时直接回填缓存、或缓存条目里带「最近创建」标记。书图 8-8 只有一套数据库，没画副本。见第一章「主从复制 / 半同步 / 异步」条目
- **URL 规范化（URL normalization）**：把「同一个页面但写法不同」的 URL 归一后再查重。RFC 3986 §6.2.2 语法规范化 = scheme / host 转小写（「<HTTP://www.EXAMPLE.com/> is equivalent to <http://www.example.com/>」）、百分号编码归一、去掉 `.` / `..` 段；§6.2.3 scheme 规范化 = 去掉默认端口 `:80` / `:443`、空路径补 `/`。**路径大小写敏感**，规范化不能碰。YOURLS 的 `yourls_long_url_exists` 查重前先 `yourls_sanitize_url`。[RFC 3986 §6.2](https://www.rfc-editor.org/rfc/rfc3986.txt)
- **未校验重定向 / 开放重定向（Unvalidated Redirects and Forwards）**：应用把用户给的 URL 原样当跳转目标，攻击者就能用你的域名做钓鱼跳板——短链服务天然是这个形态。OWASP 对策：「allow-list explicitly approved destinations」「Use a maintained URL parser compatible with the redirect API and browser URL interpretation」「Reject userinfo and ambiguous input, and redirect using the validated URL rather than transforming it afterward」。[OWASP Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)
- **真实客户端 IP 头：`CF-Connecting-IP` / `X-Forwarded-For` / `Forwarded`**：请求经过 CDN / LB 后，服务器看到的来源 IP 是代理的；真实 IP 在这些头里，但**客户端也能伪造**，只能信「受信代理」加的那一层。Cloudflare：「CF-Connecting-IP provides the client IP address connecting to Cloudflare to the origin web server」；标准头是 RFC 7239 的 `Forwarded`。短链服务按 IP 限流（书 p.130）站在这层后面就绕不开它。[Cloudflare 请求头](https://developers.cloudflare.com/fundamentals/reference/http-headers/) / [RFC 7239](https://www.rfc-editor.org/rfc/rfc7239.txt)
- **`cf-cache-status`（边缘缓存状态头）**：Cloudflare 回 `HIT / MISS / EXPIRED / STALE / BYPASS / DYNAMIC …`，告诉你这次是不是边缘替源站挡了。`DYNAMIC` = 「Cloudflare determined at request time that the asset is not eligible for cache, so the request went to the origin web server without a cache lookup」；`BYPASS` = 源站回了不可缓存的 `Cache-Control`。书图 8-1 的 tinyurl 截图是 `DYNAMIC`——边缘不替它挡跳转。[Cloudflare cache-responses](https://developers.cloudflare.com/cache/concepts/cache-responses/)
- **Problem Details（RFC 9457，废止 7807）**：API 出错时的标准 JSON 格式 `application/problem+json`（`type` / `title` / `status` / `detail`），让客户端用一种格式解析所有错误。[RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.txt)
- **Cuckoo filter**：能删除的布隆过滤器替代——「they do not support deletion. Their variances to enable deletion (like counting Bloom filters) usually require much more space」；在低误判率（< 3%）下比布隆过滤器省空间；`Delete(item)` 前必须确保元素真在过滤器里。短链一旦支持过期 / 删除，布隆过滤器就不能用了。[cuckoofilter README](https://raw.githubusercontent.com/efficient/cuckoofilter/master/README.md)
- **大小写不敏感字母表（Crockford Base32）**：32 个字符、去掉易混的 I / L / O / U（「I Can be confused with 1 … O Can be confused with 0 … U Accidental obscenity」），解码时大小写都认。语音、印刷、二维码、OCR 场景下 base62 的 `a` / `A` 会被读错，32⁸ ≈ 1.1 万亿，8 位即可覆盖 3650 亿。[crockford.com/base32](https://crockford.com/base32.html)
- **浏览器 URL 长度上限 2 MB（Chromium `kMaxURLChars`）**：`inline constexpr size_t kMaxURLChars = 2 * 1024 * 1024;`。书的「平均 100 字节」是均值不是上限——列按均值定（`VARCHAR(255)`）就会截断，截断 = 跳到错地址。[chromium url_constants.h](https://raw.githubusercontent.com/chromium/chromium/main/url/url_constants.h)

### 第九章（网页爬虫）

- **种子 URL（seed URL）**：爬虫出发时已知的网址，之后从页面链接逐步发现其他可抓取页面。[书第九章](markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-9-design-a-web-crawler)
- **URL 前沿（URL frontier）**：存放尚未处理网址并决定下次抓哪个的调度结构。[第九章查证](Q%26A/notes/第九章-查证-RFC与现代爬虫.md)
- **机器人排除协议（Robots Exclusion Protocol，REP）**：网站通过 `robots.txt` 表达对自动抓取器的规则；它不替代登录或访问控制。[第九章查证](Q%26A/notes/第九章-查证-RFC与现代爬虫.md)
- **抓取礼貌（crawl politeness）**：控制对单个站点的并发和请求节奏，避免抓取给目标造成过载。[第九章问答](Q%26A/Q%26A-第九章.md)
- **爬虫陷阱（spider trap）**：链接可以生成近乎无穷的地址，爬虫花掉大量预算却没有得到相应的新内容。[第九章问答](Q%26A/Q%26A-第九章.md)
- **内容指纹（content fingerprint）**：对下载内容计算的摘要，用来判断页面内容是否重复；判定对象不同于 URL 去重。[第九章查证](Q%26A/notes/第九章-查证-估算与去重.md)
- **重访（recrawl / revisit）**：隔一段时间重新抓取已知页面，以查到更新、重定向或删除。[第九章问答](Q%26A/Q%26A-第九章.md)

### 第十章（通知）

- **通知意图（notification intent）**：持久记录一项需要通知谁、因何通知的业务决定；它可以派生多条渠道投递。[第十章问答](Q%26A/Q%26A-第十章.md)
- **提供商接受（provider accepted）与送达回执（delivery receipt）**：提供商接受是第三方收下请求，回执描述它可报告的下游状态，两者均不直接证明用户看到了通知。[第十章问答](Q%26A/Q%26A-第十章.md)
- **歧义结果（ambiguous outcome）**：调用超时后，调用方不知道对方未处理、处理途中还是处理成功但回应丢了。[第十章问答](Q%26A/Q%26A-第十章.md)
- **重试预算（retry budget）**：在指定时间或负载范围内允许的重试上限，防止失败引起更多负载。[第十章问答](Q%26A/Q%26A-第十章.md)
- **退订屏障（unsubscribe barrier）**：退订状态生效后，旧任务在发送前也必须通过最新的偏好校验。[第十章问答](Q%26A/Q%26A-第十章.md)
- **渠道折叠键（collapse key）**：把可相互替代的待投通知分到一组，允许只保留其中较新的状态提示。[第十章问答](Q%26A/Q%26A-第十章.md)

### 第十一章（信息流）

- **信息流候选集（feed candidate set）**：准备给读者评估的一批帖子标识，经过可见性检查和排序后才可返回。[第十一章：收件箱与补齐](Q%26A/Q%26A-第十一章.md#问题-3收件箱存-id-后怎么快速补齐帖子)
- **对象补齐（hydration）**：用候选标识成批取得帖子和作者对象，得到前端能展示的记录。[书 §Newsfeed retrieval deep dive](markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#newsfeed-retrieval-deep-dive)
- **复合游标（composite cursor）**：用多个排序字段定位分页断点，主排序值重复时还能用下一字段分出先后。[第十一章：分页](Q%26A/Q%26A-第十一章.md#问题-6固定什么边界才能翻页)
- **刷新上界（refresh watermark）**：一次浏览会话确认的候选窗口上端，新于上界的内容留到刷新后的窗口。[第十一章：分页](Q%26A/Q%26A-第十一章.md#问题-6固定什么边界才能翻页)
- **派生索引（derived index）**：由事实数据计算出来、丢了能重建的查询资料，读者收件箱是本章的例子。[第十一章：恢复](Q%26A/Q%26A-第十一章.md#问题-7丢了缓存该从哪里重来)

### 第十二章（聊天）

- **持久接受确认（durable acceptance ACK）**：发送方收到的服务端确认，表示消息已到达事前约定的持久化边界；不代表收件设备已收到。[第十二章问答](Q%26A/Q%26A-第十二章.md)
- **已读回执（read receipt）**：表示收件方客户端报告阅读进度；它与已接受和设备送达分属不同阶段。[第十二章问答](Q%26A/Q%26A-第十二章.md)
- **会话内局部有序（per-conversation ordering）**：为同一个会话内的消息约定先后关系，不为不同会话建立全局顺序。[第十二章问答](Q%26A/Q%26A-第十二章.md)
- **连续提交水位（contiguous committed watermark）**：到该位置为止，每条应交付的记录都已有确定结果；它可能小于最大已见序号。[第十二章问答](Q%26A/Q%26A-第十二章.md)
- **游标缺口（cursor gap）**：断点和新记录之间仍有客户端没确认的区间，需要补齐或以快照重新同步。[第十二章问答](Q%26A/Q%26A-第十二章.md)
- **连接租约（connection lease）**：连接归属在有限时间内有效，需要续约；代次字段帮助识别重连后的旧连接事件。[第十二章问答](Q%26A/Q%26A-第十二章.md)

### 第十三章（搜索自动补全）

- **自动补全（autocomplete / typeahead）**：用户仍在输入时，根据已输入的前缀给出可选择的候选词或短语。[第十三章问答](Q%26A/Q%26A-第十三章.md)
- **前缀树（trie / prefix tree）**：有相同前缀的字符串共享路径，沿前缀走到节点即可查其候选。[第十三章查证](Q%26A/notes/第十三章-查证-索引与生产实现.md)
- **有限状态转换器（Finite-State Transducer，FST）**：在处理输入串状态转移时产生输出，也可用于紧凑表示大量词条与对应数据。[第十三章查证](Q%26A/notes/第十三章-查证-索引与生产实现.md)
- **边缘 n 元片段（edge n-gram）**：只截取从词开头起的若干长度片段，以便用普通查索引机制找前缀。[第十三章查证](Q%26A/notes/第十三章-查证-索引与生产实现.md)
- **扩展字素簇（extended grapheme cluster）**：Unicode 分段规则定义的一个用户感知字符单位，可以由多个码点组成。[第十三章查证](Q%26A/notes/第十三章-查证-估算与Unicode.md)
- **输入法编辑器（Input Method Editor，IME）**：把按键组合成目标字符；组合期间的文本可能还未提交。[第十三章查证](Q%26A/notes/第十三章-查证-客户端安全与新鲜度.md)
- **防抖（debounce）**：等短时间内输入暂时稳定再触发查询，减少跟不上输入速度的请求。[第十三章问答](Q%26A/Q%26A-第十三章.md)

### 第十四章（视频服务）

- **自适应码率（Adaptive Bitrate，ABR）**：播放器根据可用带宽和缓冲情况改选更低或更高码率的可播放版本。[第十四章查证](Q%26A/notes/第十四章-查证-转码播放与恢复.md)
- **图像组（Group of Pictures，GOP）**：视频编码中按帧间引用组织的一组画面；并不是任意一段上传字节。[第十四章问答](Q%26A/Q%26A-第十四章.md)
- **媒体分段（media segment）**：播放器按播放清单拉取的短段媒体；它的边界与上传分片不必相同。[第十四章查证](Q%26A/notes/第十四章-查证-转码播放与恢复.md)
- **编码梯度（encoding ladder）**：同一视频可选的画质、分辨率和码率组合。[第十四章问答](Q%26A/Q%26A-第十四章.md)
- **分段对象上传（multipart upload）**：先上传一个对象的多段字节，再用完成操作让整体对象可用。[第十四章查证](Q%26A/notes/第十四章-查证-上传与安全.md)
- **预签名 URL（presigned URL）**：在地址上带有签名，有效期间允许持有者按限定方式访问对象。[第十四章查证](Q%26A/notes/第十四章-查证-上传与安全.md)
- **数字版权管理（Digital Rights Management，DRM）**：用受控解密和授权机制限制媒体如何播放；它不是单纯的传输加密。[第十四章问答](Q%26A/Q%26A-第十四章.md)
- **有向无环图（Directed Acyclic Graph，DAG）**：用有方向且不能绕回起点的依赖边描述哪些任务先于哪些任务。[第十四章查证](Q%26A/notes/第十四章-查证-转码播放与恢复.md)

### 第十五章（网盘）

- **存储配额（storage quota）**：允许账户占用的逻辑容量上限，与对象副本占用的物理磁盘量不同。[第十五章查证](Q%26A/notes/第十五章-查证-原始来源.md)
- **可恢复上传（resumable upload）与上传会话（upload session）**：先建立有状态的临时会话，重连后按服务端已接收的范围继续传。[第十五章查证](Q%26A/notes/第十五章-查证-生产实现.md)
- **文件版本清单（file version manifest）**：按顺序列出组成一个文件版本的块及校验信息，用来重建那个版本。[第十五章问答](Q%26A/Q%26A-第十五章.md)
- **内容定义分块（content-defined chunking）**：根据内容特征找边界，插入字节后多个后续块仍可能保持相同边界。[第十五章问答](Q%26A/Q%26A-第十五章.md)
- **比较并交换（Compare-And-Swap，CAS）**：只有状态仍等于预期的旧值时才写新值；文件同步用它检查更新基于的版本。[第十五章问答](Q%26A/Q%26A-第十五章.md)
- **访问控制列表（Access Control List，ACL）**：记录主体可以对哪些资源执行哪些操作的规则列表。[第十五章查证](Q%26A/notes/第十五章-查证-生产实现.md)
- **变更游标（change cursor / page token）**：保存变更流的续读位置，以便断线重连后仍能追到缺失更新。[第十五章查证](Q%26A/notes/第十五章-查证-生产实现.md)
- **删除墓碑（tombstone）**：留下一条可同步的删除标记，避免旧客户端缓存或迟到事件让数据复活。[第十五章问答](Q%26A/Q%26A-第十五章.md)

### 第十六章（持续学习）

- **一手来源 / 二手技术综述（primary / secondary source）**：前者由机制的作者或负责方直接发布，后者由第三方整理；引用关键主张时优先查前者原文。[第十六章查证](Q%26A/notes/第十六章-查证-资源状态与来源等级.md)
- **历史架构快照（historical architecture snapshot）**：对某时间、负载和约束下架构的公开记录；不能自行推广为当前部署。[第十六章查证](Q%26A/notes/第十六章-查证-一手案例与方法.md)
- **规范 URL（canonical URL）**：在引用场景中指内容发布方可直接定位该材料的地址，区别于短链或转载入口。[第十六章问答](Q%26A/Q%26A-第十六章.md)
- **证据边界（evidence boundary）**：一份材料足以支持的结论与不能外推的结论之间的界线。[第十六章问答](Q%26A/Q%26A-第十六章.md)
- **迁移练习（transfer exercise）**：改变原案例的需求或约束，用同一思路重做设计，并解释哪些方案应该随之改变。[第十六章问答](Q%26A/Q%26A-第十六章.md)
