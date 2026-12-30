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
- **共识 / Raft / Quorum**：多节点多数派投票；3 节点至少 2 个同意才提交。[Raft](https://raft.github.io/)
- **RPO / RTO**：最多能丢多少数据 / 故障后多久恢复；异步复制 RPO>0，半同步 RPO=0。
- **Cache Aside / Lease**：先查缓存、未命中查库回填、写时删缓存；Lease 租约（miss 发 token、delete 作废旧 token）挡住「旧值后写回」。[AWS 缓存模式](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html) / [NSDI'13 Memcache](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf)
- **CDC**：Change Data Capture，监听数据库变更日志转发失效/同步，如 Debezium。[Debezium](https://debezium.io/documentation/)
- **穿透 / 击穿 / 雪崩**：查不存在数据 / 热点 key 过期 / 大量 key 同时过期；对策是布隆过滤器、随机 TTL、singleflight。
- **一致性哈希 / 哈希槽**：节点增减只迁移部分 key；Redis Cluster 用 16384 个槽。[Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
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
