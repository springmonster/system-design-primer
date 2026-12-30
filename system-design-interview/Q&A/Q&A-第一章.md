# Q&A-第一章

> 对应《System Design Interview by Alex Xu》Chapter 1：Scale from Zero to Millions of Users，PDF p.5–33。
> 书籍提取稿：`../markdown/System Design Interview by Alex Xu.md`；图片：`../markdown/assets/`。
> 本文是工程实践整理，不是书中原文。方案按初中级开发可读的方式写，所有链接已做可访问性检查（2026-12-29）。

## 怎么读这篇文档

- 先看“一句话结论速查”，知道每个问题业内的最佳实践。
- 再看“名词与缩写速查”，遇到不懂的词回来查。
- 每个问题按同一结构展开：书中位置 → 问题是什么 → 图示审查 → 名词 → 方案表 → 最佳实践 → 伪代码 → 延伸阅读。
- `⭐ 最佳实践` 不是唯一真理。它表示大多数团队在常见场景下的默认选择；特殊场景会写清条件。

## 一句话结论速查

| # | 书中遗留问题 | ⭐ 最佳实践 | 不建议默认用 |
|---|---|---|---|
| 1 | 主库挂了怎么切，怎么不丢数据 | 云托管 Multi-AZ；自建用半同步 + 自动选主 + 围栏 | 默认多主、无围栏手工切主 |
| 2 | 读写分离后读到旧数据 | 写接口返回结果 / 写后短窗口读主；关键业务用位点等待 | 所有读都走主库 |
| 3 | 缓存和数据库不一致 | Cache Aside：先写库，再删缓存，TTL 兜底 | 先改缓存再异步写库 |
| 4 | 缓存单点、雪崩、热 key | 主从 + Sentinel 或 Cluster；singleflight + 随机 TTL + 降级 | 缓存挂了直接打数据库 |
| 5 | 负载均衡器自己挂了 | 多台 LB 跨可用区 + DNS 健康检查；自建可 VRRP | 单台 LB |
| 6 | 会话存储单点、扩缩容 | 集中会话存储或短期签名令牌；指标驱动扩缩容 | 长期粘性会话 |
| 7 | CDN 挂了、内容不更新、回源打爆源站 | 版本化 URL + 客户端回源 + 源站限流/回源收敛 | 永久缓存、不做回源降级 |
| 8 | 多机房流量调度与数据同步 | GeoDNS 主备 + 容量冗余 + 单写区域异步复制 | 直接上多主双活 |
| 9 | 消息丢失、重复、顺序 | 持久化队列 + 手动 ack + 幂等消费 + 死信队列 | 自动 ack、只存内存 |
| 10 | 分片扩容、重分片、热点 key | 一致性哈希或哈希槽 + 预分片；热点单独治理 | `user_id % N` 长期取模 |
| 11 | 跨分片查询、事务、全局 ID | 共置聚合 + 索引表/CQRS 读模型 + Outbox/Saga + 号段 ID | 跨分片 JOIN、默认 2PC |
| 12 | 日志、指标、自动化怎么落地 | 旁路上报 + SLO 告警 + IaC/CI-CD + 定期演练 | 同步写日志到请求路径 |
| 13 | 该用关系库还是 NoSQL | 默认关系型，按数据模型→一致性→扩展三问决策 | 一看量大就换 NoSQL |
| 14 | 公网安全（加密/认证/限流） | 边缘 TLS 终止 + 全程加密 + Argon2id 存密码 + 双维度限流回 429 | 只加密边缘、内网明文 |
| 15 | 慢依赖拖垮服务 | 每次调用设超时 + 单层重试退避抖动 + 熔断降级 + 背压 | 不设超时裸调 |

## 名词与缩写速查

| 术语 | 一句话解释 | 参考链接 |
|---|---|---|
| DNS | 把域名翻译成 IP 地址的“电话簿” | [MDN DNS](https://developer.mozilla.org/en-US/docs/Glossary/DNS) |
| TTL | Time To Live，缓存或 DNS 记录的有效时间 | [MDN Caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) |
| LB（Load Balancer） | 负载均衡器，把流量分给多台服务器 | [NGINX 负载均衡](https://www.nginx.com/resources/glossary/load-balancing/) |
| SPOF | Single Point of Failure，单点故障；一个部件坏了全系统停 | [AWS 负载均衡](https://aws.amazon.com/what-is/load-balancing/) |
| 主从复制 | 主库写，从库复制主库数据并承担读请求 | [MySQL 复制](https://dev.mysql.com/doc/refman/8.0/en/replication.html) |
| 半同步复制 | 主库至少等一个从库确认收到日志，才向客户端返回成功 | [MySQL 半同步](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync.html) |
| 异步复制 | 主库写完就返回，从库稍后追赶；故障时可能丢最近数据 | [MySQL 复制](https://dev.mysql.com/doc/refman/8.0/en/replication.html) |
| GTID / LSN | 数据库复制位点，用来记录“数据同步到哪了” | [MySQL 复制](https://dev.mysql.com/doc/refman/8.0/en/replication.html) |
| 脑裂 | 主库故障时出现两个主库同时接收写入，数据分叉 | [Raft](https://raft.github.io/) |
| 围栏 / fencing | 给旧主加隔离标记，阻止它恢复后继续写 | [Patroni](https://patroni.readthedocs.io/en/latest/) |
| 共识 / Raft | 多个节点投票达成一致，多数派同意才能写入 | [Raft](https://raft.github.io/) |
| Quorum | 多数派，例如 3 个节点至少 2 个同意 | [Raft](https://raft.github.io/) |
| Multi-AZ | 云厂商把实例部署在多个可用区，自动主备切换 | [AWS RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) |
| 多主复制 | 多个节点都能写，需要解决冲突 | [MySQL 组复制](https://dev.mysql.com/doc/refman/8.0/en/group-replication.html) |
| CRDT | 一类可自动合并的数据结构，常用于多主冲突解决 | [Dynamo 论文](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) |
| RPO / RTO | 最多能丢多少数据 / 故障后多久恢复 | [MySQL 复制](https://dev.mysql.com/doc/refman/8.0/en/replication.html) |
| 读己所写 | 用户写入后马上读，必须读到自己的新数据 | [MySQL 复制](https://dev.mysql.com/doc/refman/8.0/en/replication.html) |
| 复制延迟 | 从库落后主库的时间 | [MySQL 复制](https://dev.mysql.com/doc/refman/8.0/en/replication.html) |
| 强一致 / 最终一致 | 所有人立刻看到同一结果 / 过一小段时间后一致 | [Dynamo 论文](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) |
| Cache Aside | 先查缓存，未命中查库并回填；写时更新库并删缓存 | [AWS 缓存模式](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html) |
| Write Through / Write Behind | 写请求同步写库 / 先写缓存再异步刷库 | [AWS 缓存模式](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html) |
| CDC | Change Data Capture，监听数据库变更日志并转发 | [Debezium](https://debezium.io/documentation/) |
| 缓存穿透 / 击穿 / 雪崩 | 查不存在数据 / 热点 key 过期 / 大量 key 同时过期 | [MDN Caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) |
| 热 key | 某个 key 访问量特别大，打爆单个缓存节点 | [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) |
| 一致性哈希 | 节点变化时只迁移一小部分 key 的哈希方法 | [Dynamo 论文](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) |
| 哈希槽 | Redis Cluster 把 key 分到固定数量的槽，再分配到节点 | [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) |
| Sentinel / 哨兵 | Redis 主从自动故障转移组件 | [Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/) |
| singleflight | 同一时刻相同 key 只允许一个请求回源，其他请求等结果 | [Go singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight) |
| 熔断 / 降级 | 依赖故障时停止调用并返回兜底结果，防止故障扩散 | [Martin Fowler CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html) |
| CDN | 内容分发网络，把静态资源放到离用户近的边缘节点 | [MDN CDN](https://developer.mozilla.org/en-US/docs/Glossary/CDN) |
| 回源 | CDN 没命中缓存时，回到源站取内容 | [AWS CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| Origin Shield | CDN 的回源收敛层，减少直接打到源站的请求 | [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| GeoDNS / GSLB | 按用户地理位置返回不同机房 IP 的 DNS / 全局流量调度 | [Route 53 故障转移](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html) |
| Anycast | 多个地点宣告同一个 IP，网络把用户带到最近节点 | [RFC 4786](https://www.rfc-editor.org/rfc/rfc4786) |
| VIP / VRRP | 虚拟 IP / 主备节点共享 VIP 并在故障时漂移 | [RFC 5798](https://www.rfc-editor.org/rfc/rfc5798) |
| 会话 / Session | 服务端保存的用户登录态数据 | [OWASP Session](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) |
| Cookie | 浏览器保存并随请求发送的小段数据 | [MDN Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie) |
| JWT / PASETO | 带签名的令牌，服务端验签即可识别用户 | [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) |
| 无状态 | 服务器不保存用户会话，任意实例都能处理请求 | [Kubernetes HPA](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) |
| HPA / ASG | 按指标自动增减实例数的扩缩容机制 | [K8s HPA](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) |
| 消息队列 | 生产者发送消息、消费者异步处理的缓冲组件 | [Kafka 文档](https://kafka.apache.org/documentation/) |
| ack / 手动确认 | 消费者处理成功后再告诉队列“这条可以删了” | [Kafka 文档](https://kafka.apache.org/documentation/) |
| 幂等 | 同一请求执行多次，结果和执行一次相同 | [Stripe 幂等键](https://docs.stripe.com/api/idempotent_requests) |
| 死信队列 DLQ | 多次重试仍失败的消息转到另一个队列等待处理 | [Kafka 文档](https://kafka.apache.org/documentation/) |
| Outbox | 业务表和待发消息放同一个事务，再由中继投递 | [Microservices Outbox](https://microservices.io/patterns/data/transactional-outbox.html) |
| Saga | 跨服务事务拆成多步，每步有补偿动作 | [Microservices Saga](https://microservices.io/patterns/data/saga.html) |
| 分片 / Sharding | 把一份大表按分片键拆到多个数据库实例 | [Dynamo 论文](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) |
| CQRS | 读写分离架构，单独构建适合查询的读模型 | [Martin Fowler CQRS](https://martinfowler.com/bliki/CQRS.html) |
| UUIDv7 | 按时间有序的全局唯一 ID，插入索引更友好 | [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562) |
| 可观测性 | 通过日志、指标、链路追踪了解系统内部状态 | [OpenTelemetry](https://opentelemetry.io/docs/) |
| SLI / SLO / SLA | 指标 / 目标 / 对外承诺 | [Prometheus 概览](https://prometheus.io/docs/introduction/overview/) |
| IaC | Infrastructure as Code，用代码管理基础设施配置 | [Terraform 简介](https://developer.hashicorp.com/terraform/intro) |
| LWW | Last Write Wins，冲突时最后写入胜出；简单但可能丢数据 | [Dynamo 论文](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) |
| PASETO | 另一种带签名的令牌格式，可替代 JWT | [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) |
| Lease 租约 | 缓存 miss 时发 token，set 必须带 token；delete 作废旧 token，挡住旧值写回 | [NSDI'13 Memcache 论文](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf) |
| TCC | Try-Confirm-Cancel 柔性事务，业务自己实现预留、提交、回滚三个方法 | [Seata TCC](https://seata.apache.org/docs/user/mode/tcc) |

## 容量数字锚点（补课）

第一章画了 23 张架构图，却一个数字都没给：一台 Web 能扛多少 QPS、一台数据库能扛多少写、缓存能快多少。没有这些锚点，“百万用户”只是口号。下面是常见量级，读图时拿它们当尺子。

### 延迟量级

| 操作 | 典型延迟 | 说明 |
|---|---|---|
| 内存读 | ~100 ns | 机器内部最快操作 |
| SSD 随机读 | ~150 µs | 比内存慢一千倍以上 |
| 同机房网络往返 | ~0.5 ms | 两个服务互调一次 |
| 磁盘寻道 | ~10 ms | 机械盘时代遗留量级 |
| 跨洲数据中心往返 | ~150 ms | 光速限制，多机房必须面对 |

这些是 Jeff Dean 的经典参考数字（2009 年前后），量级至今适用；来源页 [Numbers Everyone Should Know](https://gist.github.com/jboner/2841832) 本机网络受限无法验证，浏览器可访问。

### 单机吞吐量级

| 组件 | 参考数字 | 来源与口径 |
|---|---|---|
| nginx 静态文件（1 核） | 约 14.5 万 RPS | [nginx 官方博客](https://blog.nginx.org/blog/testing-the-performance-of-nginx-and-nginx-plus-web-servers) 2017 压测，HTTP 0KB；这是静态极限，动态业务远低于此 |
| nginx 静态文件（4 核） | 约 54 万 RPS（HTTP）、约 32 万 RPS（HTTPS） | 同上，1KB 约 26 万 |
| Redis 单实例 | 约 18 万 SET/s（50 并发、3 字节值、无 pipeline） | [Redis 官方基准](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/)，HPE DL380 裸金属；Redis 单线程，吃满多核要开多实例 |
| Redis pipeline=16 | SET/GET 150 万+/s | 同上；pipeline 是真实加速手段 |
| MySQL/PostgreSQL | 无官方基准 | 内存命中点查常见数千到数万 QPS、写数千 QPS；这是业界常见量级参考，必须按自己的硬件实测 |

### 用锚点换算“百万用户”

100 万日活 × 人均 10 次请求 ÷ 86400 秒 ≈ **115 QPS 均值**。峰值按均值的 3–10 倍，约数百到一千 QPS。对照上表：2–4 台 Web + 1 台数据库 + 1 台 Redis 就够支撑。所以书的架构图方向对，但缺了这个换算，读者无法判断“哪台机器会先扛不住”。读完第二章的容量估算再回头看这里，两条线就合上了。

## 图示审查表

书中的架构图大多只画“正常路径”。下面列出 23 张图里暴露的问题。

| 图 | 书中位置 | 图示问题 | 影响 |
|---|---|---|---|
| 图 1-1 | p.6 | 正文说单机含 Web、DB、缓存，图中只有 Web 服务器 | 图文不一致 |
| 图 1-2 | p.6 | 第 3 步箭头写 IP 地址，实际是 HTTP 请求；未画 DNS 缓存 | 误导协议流程 |
| 图 1-3 | p.8 | 单 Web 直连单 DB，无连接池、超时、故障转移 | 单点 |
| 图 1-4 | p.10 | 只有一台 LB，无健康检查、TLS、DNS TTL | LB 是单点 |
| 图 1-5 | p.12 | 一主多从，未画复制延迟、主库故障、脑裂处理 | 数据层单点 |
| 图 1-6 | p.14 | 加入 LB 后仍是单 LB、单主、单从 | 单点仍在 |
| 图 1-7 | p.15 | 把“缓存未命中回填”画成 DB 指向缓存，缺 Web 查 DB 的回边 | 逻辑错误 |
| 图 1-8 | p.16 | 用路由器库存图表示缓存服务器，无多副本设计 | 误导 |
| 图 1-9 | p.17 | 只比较 CDN 40ms 与源站 120ms，没有命中率、成本和失效 | 只讲收益 |
| 图 1-10 | p.17 | 单源站、无回源降级、无刷新、无源站保护 | 源站单点 |
| 图 1-11 | p.19 | 正文说多台缓存服务器，图上只画一台 | 图文矛盾 |
| 图 1-12 | p.20 | 会话与头像存在本机，服务器故障即丢，无 LB | 有状态 |
| 图 1-13 | p.21 | 三台 Web 共享一台存储，存储是单点，每请求都取状态 | 单点与性能瓶颈 |
| 图 1-14 | p.22 | 单缓存、单 NoSQL、单 LB；标了 Auto scale 但无扩缩容控制器 | 多个单点 |
| 图 1-15 | p.23 | 画了全局 LB 做 Geo-routed，与正文的 geoDNS 分层不符 | 层次错误 |
| 图 1-16 | p.24 | 故障时 100% 流量进另一机房，未算容量余量、切换耗时 | 缺容量与演练 |
| 图 1-17 | p.25 | 正文说队列 durable，又说存内存；无确认、重试、死信 | 语义矛盾 |
| 图 1-18 | p.25 | Worker 不连结果存储与数据库，没有任务状态与重试 | 路径缺失 |
| 图 1-19 | p.27 | Tools 箭头向上指进机房，像在请求路径上；Worker 仍未连存储 | 箭头错误 |
| 图 1-20 | p.28 | 只对比垂直与水平，未画 LB、数据分片、一致性代价 | 只讲收益 |
| 图 1-21 | p.29 | `user_id % 4` 随分片数变化要全量重分片，无副本与路由层 | 难扩容 |
| 图 1-22 | p.29 | 只按 user_id 分片，无副本、二级索引、全局 ID | 查询与事务受限 |
| 图 1-23 | p.31 | 汇总图仍有单 LB、单缓存、无副本分片，NoSQL 画在机房外 | 单点汇总 |

---

## 问题 1：数据库主从切换会丢数据，还可能脑裂

**书中在哪**：p.12 数据库复制，p.14 主库下线后提升从库。书里说从库数据可能不是最新，需要数据恢复脚本，然后把多主和环形复制列为超出范围。

**问题是什么**：主库挂了，从库要接替。如果从库还没同步完，接替后最近几秒的写入就丢了。如果网络抖动导致旧主没死，旧主和新主同时接受写入，数据就分叉了。这个分叉叫“脑裂”。

**图示审查**：图 1-5 只画了一主三从，没有画切换流程，也没有画数据落到哪里算成功。

![图 1-5：一主三从](../markdown/assets/p012-img01.png)

**名词先看懂**：

- **主从复制**：主库负责写，从库复制主库数据并承担读。参考 [MySQL 复制](https://dev.mysql.com/doc/refman/8.0/en/replication.html)。
- **半同步复制**：主库至少等一个从库确认收到日志，才返回成功。
- **GTID / LSN**：复制位点，表示从库已经同步到哪条日志。
- **脑裂**：两个主库同时写入，数据不一致。
- **围栏 / fencing**：给旧主加隔离标记，阻止它恢复后继续写。
- **共识 / Raft**：多个节点投票，多数派同意才算写入成功。参考 [Raft](https://raft.github.io/)。

**细节补课：半同步的“确认”到底确认了什么**：半同步复制不是“从库执行完才返回”，而是主库把事务的 binlog 事件发给从库，等至少一个从库把事件**写入 relay log 并刷盘**后 ack（只等“收到并落盘”，不等从库执行或提交）。如果等不到，主库会阻塞到 `rpl_semi_sync_source_timeout`（默认 10 秒）后**退化为异步复制**，有从库追平后再自动回到半同步；等待的从库数量由 `rpl_semi_sync_source_wait_for_replica_count` 控制（默认 1，只等一个）。还有一个关键开关 `wait_point`：默认 `AFTER_SYNC`，即写完 binlog、发给从库并收到 ack **之后**才向存储引擎提交，这样主库崩溃切换时，所有已提交的事务都已到了从库的 relay log，切换不丢数据（lossless）；如果改成 `AFTER_COMMIT`，主库先提交再等 ack，崩溃切换时“客户端已经看到成功”的事务可能丢——所以默认值就是正确的选择。另外官方文档特别提醒：半同步下主库故障切换后，**故障旧主不要再拿来重用**，因为它可能持有从库从未 ack 的事务。代价是每次提交多一次到从库的网络往返，只适合同机房或低延迟链路，不适合远距离从库。参考 [半同步复制](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync.html)、[半同步接口与参数](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync-interface.html)。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 云托管 Multi-AZ | 业界通用（主流） | 云厂商部署主备并自动切换 | 成本高，受厂商能力约束 | 大多数团队首选 |
| 半同步 + 外部控制器 + 围栏 | 业界通用（自建主流） | 主库等从库确认，控制器选最新从库提升，旧主隔离 | 要维护控制器；确认从库挂了会退化 | 自建 MySQL/PostgreSQL |
| 共识组复制 | 业界通用（特定场景） | Raft/Paxos 或 MySQL Group Replication 多数派确认 | 写延迟高，运维复杂 | 核心元数据、账务 |
| 多主 / 环形复制 + 冲突合并 | 特定场景，不推荐默认 | 多节点可写，用版本向量或 CRDT 合并 | 冲突复杂，默认 LWW 会静默丢数据 | 多活写入、离线优先 |
| 异步复制 + 明确 RPO/RTO 预案 | 业界通用（低成本） | 接受丢几秒数据，靠备份和手工脚本恢复 | 会丢数据，依赖人工 | 内部系统、可容忍缺失 |

**⭐ 最佳实践**：多数团队直接用云托管 Multi-AZ，把切换交给云厂商。自建时选“半同步 + 自动选主 + 围栏”。只有对数据正确性要求很高，并且能承担写延迟时，才上共识组复制。不要默认用多主，除非业务明确需要多地写入并设计了冲突合并。

**伪代码（最佳实践：自动选主 + 围栏）**：

```text
function on_primary_timeout():
    alive_replicas = get_healthy_replicas()
    if len(alive_replicas) < 2:
        alert("无法安全选主，进入只读")   # 避免少数派选主
        return

    new_primary = pick_replica_with_latest_gtid(alive_replicas)
    fence(old_primary)                    # 隔离旧主，防止双写
    promote(new_primary)                  # 提升从库
    update_route(new_primary)             # 切换流量
    attach_other_replicas(new_primary)    # 其余从库挂到新主
    if replication_lag(new_primary) > 0:
        enqueue_data_repair(new_primary)  # 记录并补偿丢失窗口
```

**延伸阅读**：

- [AWS RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [MySQL Group Replication](https://dev.mysql.com/doc/refman/8.0/en/group-replication.html)
- [Raft 共识算法](https://raft.github.io/)

---

## 问题 2：读写分离后，用户会读到旧数据

**书中在哪**：p.12 写操作走主库、读操作走从库；图 1-5 和图 1-6 都把读写分离画成没有代价。

**问题是什么**：主库写入后，从库需要一点时间复制。用户刚改完昵称就刷新页面，如果这次读走了还没同步的从库，就会看到旧昵称。这叫“读己所写”问题。

**名词先看懂**：

- **复制延迟**：从库落后主库的时间。
- **读己所写**：用户写入后马上读，必须看到自己的新值。
- **最终一致**：过一段时间后所有副本一致，但中间短暂看到旧值。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 写后短窗口读主库 | 业界通用（主流） | 写入后把该用户标记一段时间，期间读走主库 | 主库读压力略增 | 资料页、订单页 |
| 位点等待 | 业界通用（中大型） | 写返回位点，读从库前检查位点是否已同步 | 需要代理或 SDK 支持 | 对一致性有要求的读 |
| 同一事务内写读都走主库 | 业界通用（读者补充） | 写和紧跟着的读放在同一个事务、同一个连接里，事务内读能看到自己刚写的值 | 只覆盖同一次请求内的读；长事务持锁 | 下单后立刻返回订单详情 |
| 写接口直接返回结果（消除类） | 业界通用（主流） | `INSERT/UPDATE ... RETURNING` 让数据库直接返回新行；或写接口把新实体放进响应体，前端用它渲染，不再发第二次读 | 只消除“写完立刻读”这一次，跨页面、跨设备的读仍需其他方案 | 创建、修改类接口的返回 |
| 乐观 UI（消除类） | 业界通用（前端） | 前端先乐观显示新值，后台再校验；失败就回滚提示 | 需要额外的前端状态处理 | 交互型页面、弱一致场景 |
| 延迟摘除从库 | 业界通用 | 复制延迟超过阈值时暂时不把读分给它 | 延迟高时读容量下降 | 从库数量多的读池 |
| 所有读都走主库 | 不推荐默认 | 放弃读写分离 | 主库压力大，扩展性差 | 小流量或强一致核心读 |

你的“同一事务写读”完全成立，我当初漏掉它，是因为按“从库怎么追上”的框架在列方案，把事务内读主库当成了读主库的普通变体，没有单列。补上之后可以看到读己所写其实有三类解法：**读主库**（短窗口、事务内、`RETURNING`）、**让从库追上**（位点等待、延迟摘除）、**消除这次读**（写接口直接返回结果、乐观 UI）。第三类我在第一版整类漏掉——能消除的读就不该花成本去“解决”它。事务方案的限制：只对同一个请求内、同一条连接上的读写有效；页面刷新（新请求）或用户换设备就失效；事务拉长会增加锁持有时间，所以只适合“写后立刻读一次”的场景。

**⭐ 最佳实践**：优先“消除这次读”——创建/修改接口用 `RETURNING` 或直接在响应里返回新实体，前端不再发第二次读。消除不掉的读，默认读写分离：写完后短时间内的个人读请求走主库；关键业务用位点等待；同时监控复制延迟并自动摘除太慢的从库。

**伪代码（最佳实践：写后短窗口读主）**：

```text
function write_user(user_id, data):
    write_to_primary(user_id, data)
    session.mark_recent_write(user_id, ttl=5s)  # 标记 5 秒内读主

function read_user(user_id):
    if session.has_recent_write(user_id):
        return read_from_primary(user_id)       # 读己所写
    replica = pick_healthy_replica()
    if replication_lag(replica) > 1s:
        return read_from_primary(user_id)       # 从库太慢，改读主
    return read_from_replica(replica, user_id)
```

**延伸阅读**：

- [MySQL 复制](https://dev.mysql.com/doc/refman/8.0/en/replication.html)

---

## 问题 3：缓存和数据库怎么保持一致

**书中在哪**：p.15 缓存层，p.17–18 缓存注意事项。书里说数据库和缓存不在同一个事务里会不一致，然后引用 Facebook 的 Memcache 论文，没有给出具体做法。

**问题是什么**：用户更新了数据库，缓存里还是旧值。如果先改缓存再写库，写库失败时会留下错误缓存。如果先删缓存再写库，并发读可能在写库前把旧值又填回缓存。

**图示审查**：图 1-7 把“缓存未命中时回填”画成数据库指向缓存，读者会误以为数据库会主动改缓存。实际应由应用层查数据库后回填。

![图 1-7：缓存回填路径](../markdown/assets/p015-img02.png)

**名词先看懂**：

- **Cache Aside**：读先查缓存，未命中查库并回填；写时更新库再删缓存。参考 [AWS 缓存模式](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html)。
- **Write Through / Write Behind**：写请求同步写库 / 先写缓存再异步刷库。
- **CDC**：监听数据库变更日志，把变更转成消息。参考 [Debezium](https://debezium.io/documentation/)。
- **TTL**：缓存过期时间，兜底防止永久脏数据。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| Cache Aside：写库后删缓存 + TTL + 重试 | 业界通用（主流） | 写库成功后删缓存，失败进重试；缓存设 TTL | 极短窗口可能读旧值 | 绝大多数业务 |
| 延迟双删 | 业界通用（补充手段） | 写库后删缓存，延迟再删一次 | 延迟参数难定，写放大 | 读回填很慢的热点 key |
| CDC / binlog 订阅删除 | 业界通用（中大型） | 监听数据库变更消息，消费者删缓存 | 链路更长，有秒级延迟 | 多服务共享数据 |
| Write Through / Write Behind | 业界通用（特定场景） | 写请求经过缓存层，同步或异步写库 | 写延迟上升；异步可能丢数据 | 计数、排行榜等派生数据 |
| Facebook lease 租约 | 业界通用（进阶） | miss 时缓存发给客户端一个 64 位租约 token，set 必须带 token；delete 会使未失效的 token 作废，带作废 token 的旧值写回被拒绝；默认每个 key 每 10 秒只发一个 token 防雪崩 | 需要改造缓存客户端协议 | 多写方并发写同一 key 的大规模场景 |
| 先改缓存再异步写库 | 不推荐 | 先更新缓存，后台写数据库 | 写库失败留下脏缓存 | 除特殊设计外不建议 |
| 不缓存强一致数据（消除类） | 业界通用（主流） | 对一致性要求高的数据根本不缓存，读直接查库 | 读负载落在数据库，需要数据库扛得住 | 余额、库存等强一致数据 |

**细节补课：Facebook lease 租约的完整时序**：lease 解决“旧值后写回”这个 Cache Aside 的经典竞态——客户端 C1 未命中拿到租约 L1，慢查询读到旧值 v1；同时 C2 更新数据库为 v2 并发删除缓存（delete 到达时使 L1 作废）；C2 未命中拿到 L2，读到 v2 写入缓存成功；C1 拿着已作废的 L1 想写回 v1，被缓存拒绝，缓存留下的是 v2。这类似 CPU 的 load-link/store-conditional：先“带租约读”，提交时租约已作废就写不进去。默认每 key 每 10 秒只发一个 token，其余 miss 收到“稍等片刻”后重试，同时解决缓存击穿；论文实测热点 key 打到数据库的峰值从 1.7 万 QPS 降到 1300。局限：租约只防“旧值写回”，不防“读到旧值”；能容忍短暂旧值的应用可以直接用 recently-deleted 区域的 stale 值，不等回填。参考 [Scaling Memcache at Facebook（NSDI'13）](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf)、[MIT 6.824 论文 FAQ](https://pdos.csail.mit.edu/6.824/papers/memcache-faq.txt)。

**⭐ 最佳实践**：用 Cache Aside。写请求先写数据库，成功后删除缓存。删除失败进重试队列，TTL 兜底。热点冲突明显时加延迟双删；中大型系统用 CDC 补偿；多写方并发写同一 key 且对“旧值写回”零容忍时，用 lease 租约协议。不要默认先改缓存，也不要先删缓存再写库。

**伪代码（最佳实践：Cache Aside）**：

```text
function read(key):
    value = cache.get(key)
    if value != null:
        return value
    value = db.query(key)
    if value != null:
        cache.set(key, value, ttl=300s + random(0, 60)s)  # 随机 TTL 防雪崩
    return value

function update(key, new_value):
    db.update(key, new_value)           # 第一步：写数据库
    ok = cache.delete(key)              # 第二步：删缓存
    if not ok:
        retry_queue.push(key)           # 删除失败，异步重试
    # TTL 兜底；下次读会从库里取新值
```

**延伸阅读**：

- [AWS 数据库缓存模式](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html)
- [Debezium CDC 文档](https://debezium.io/documentation/)

---

## 问题 4：缓存单点、雪崩和热 key

**书中在哪**：p.16 提到单台缓存是潜在单点，建议部署多台并预留内存；p.19 图 1-11 却只画了一台缓存。分片、雪崩和热 key 都没有展开。

**问题是什么**：所有请求都依赖缓存。一台缓存挂了，请求全打到数据库，数据库可能被打垮。大量缓存同时过期也会造成同样的问题。某个明星 key 特别热，会把负责它的单个缓存节点打满。

**名词先看懂**：

- **Sentinel / 哨兵**：Redis 主从自动故障转移。参考 [Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)。
- **Redis Cluster**：按哈希槽把数据分到多个节点。参考 [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)。
- **缓存雪崩**：大量 key 同一时间过期或缓存整体故障，流量压到数据库。
- **缓存击穿**：一个热点 key 过期瞬间，大量请求同时回源。
- **singleflight**：相同 key 同一时刻只允许一个请求回源，其他请求等结果。参考 [singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight)。
- **熔断 / 降级**：依赖故障时暂停调用并返回兜底结果。参考 [CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html)。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| Redis 主从 + Sentinel | 业界通用（中小规模） | 一主多从，哨兵自动选主 | 容量受单机内存限制 | 缓存量不大，优先高可用 |
| Redis Cluster 哈希槽 | 业界通用（大规模） | key 分到 16384 个槽，多节点分担 | 多键操作受限，运维复杂 | 数据量大、QPS 高 |
| 客户端一致性哈希 | 业界通用 | 客户端按哈希环选节点，节点变化只迁部分 key | 需要客户端支持 | 自研缓存层 |
| 本地缓存 + 分布式缓存 | 业界通用（热点场景） | 极热 key 放本机短 TTL 缓存 | 多实例短期不一致 | 热 key、读 QPS 极高 |
| 随机 TTL + singleflight + 限流降级 | 业界通用（必备保护） | 打散过期时间；同 key 合并回源；超阈值降级 | 会返回旧值 | 所有缓存系统 |
| 不设保护直连数据库 | 不推荐 | 缓存挂了直接查库 | 数据库雪崩 | 不建议 |

**⭐ 最佳实践**：中小规模用 Redis 主从 + Sentinel；数据量或写入量大时升级到 Redis Cluster。不管哪种，都要加随机 TTL、singleflight、熔断限流和降级。热点 key 再加本地缓存、副本或按后缀打散。

**伪代码（最佳实践：防击穿 + 降级）**：

```text
function get_or_load(key):
    value = cache.get(key)
    if value != null:
        return value

    return singleflight.run(key, function():   # 同 key 只放一个请求回源
        value = cache.get(key)                  # 再查一次，防止重复回填
        if value != null:
            return value

        if not bloom_filter.might_exist(key):   # 挡掉不存在的 key
            return NULL

        if circuit_breaker.is_open():           # 数据库压力过大
            return cache.get_stale(key)         # 返回旧值或降级页

        value = db.query(key)
        if value != null:
            cache.set(key, value, ttl=300s + random(0, 60)s)
        return value
    )
```

**延伸阅读**：

- [Redis Cluster 规范](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
- [singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight)

---

## 问题 5：负载均衡器自己挂了怎么办

**书中在哪**：p.10 图 1-4 用一台负载均衡器把公网流量分给两台 Web；p.14 图 1-6、p.22 图 1-14 继续沿用单 LB。

**问题是什么**：LB 把流量分给多台服务器，但它自己只有一台。它挂了，整个网站都进不来。DNS 切换又有缓存延迟，客户端可能很久还指着坏掉的 IP。

**图示审查**：图 1-4 只有一台 LB 暴露公网 IP，没有健康检查、TLS 终止和 DNS TTL。

![图 1-4：单负载均衡器](../markdown/assets/p010-img01.png)

**名词先看懂**：

- **LB**：负载均衡器。参考 [NGINX 负载均衡](https://www.nginx.com/resources/glossary/load-balancing/)。
- **健康检查**：定期探测后端是否可用，失败就摘掉。
- **DNS 多 A 记录**：一个域名返回多个 IP。参考 [Route 53 故障转移](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html)。
- **VRRP / VIP**：主备节点共享虚拟 IP，主挂了备用接管。参考 [RFC 5798](https://www.rfc-editor.org/rfc/rfc5798)。
- **Anycast**：多地宣告同一个 IP，网络把用户带到最近节点。参考 [RFC 4786](https://www.rfc-editor.org/rfc/rfc4786)。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 多台 LB 跨可用区 + DNS 多 A/健康检查 | 业界通用（主流） | DNS 返回多个 LB IP，健康检查摘除故障 IP | 受 DNS TTL 影响 | 云上通用入口 |
| 云托管 LB 跨可用区 | 业界通用（主流） | 使用云 LB，由云保证自身多副本 | 有厂商依赖与费用 | 大多数云上业务 |
| VRRP/Keepalived VIP 主备 | 业界通用（自建） | 主备 LB 共享 VIP，故障时漂移 | 备机闲置，同网段限制 | 自建机房 |
| Anycast / GSLB | 业界通用（全球/大规模） | 同一 IP 多地宣告，网络层选最近节点 | 网络门槛高、成本高 | 全球用户、高可用 |
| 单台 LB | 不推荐 | 只有一台入口 | 单点故障 | 不适用于生产 |

**⭐ 最佳实践**：至少两台 LB 跨可用区，域名配多 A 记录和健康检查，TTL 设短一些。云上优先用云托管 LB；自建机房可用 Keepalived 主备；全球业务再加 Anycast 或 GSLB。

**伪代码（最佳实践：DNS 多 IP + 失败重试）**：

```text
function request_with_failover(domain, request):
    ips = dns.resolve_all(domain, health_check=True)  # 只取健康 IP
    for ip in ips:
        try:
            return http.send(ip, request, timeout=2s)
        except Timeout or ConnectionError:
            mark_unhealthy(ip, ttl=30s)               # 标记坏 IP
            continue
    return fallback_page()                            # 全部失败，返回降级页
```

**延伸阅读**：

- [AWS Route 53 故障转移](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html)
- [AWS Global Accelerator](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html)

---

## 问题 6：会话放哪里，Web 怎么自动扩缩容

**书中在哪**：p.20 图 1-12 有状态架构，p.21 图 1-13 共享存储，p.22 图 1-14 无状态 Web 与自动扩缩容。书里只说把会话移到共享存储，再按流量扩缩容。

**问题是什么**：用户的登录态存在某台服务器上，这台服务器挂了用户就要重新登录。共享存储解决了这个问题，但共享存储自己也可能挂。扩容也不是口号：根据什么指标扩、扩多快、缩容时正在处理的请求怎么办，都要设计。

**图示审查**：图 1-12 把会话和头像存在本机，三台服务器必须粘住用户；图 1-13 的三台 Web 共享一台存储，存储成了新单点。

![图 1-12：有状态服务器](../markdown/assets/p020-img01.png)

**名词先看懂**：

- **Session**：服务端保存的会话数据。参考 [OWASP Session](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)。
- **Cookie**：浏览器保存的小段数据。参考 [MDN Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)。
- **JWT**：带签名的令牌，服务端验签即可识别用户。参考 [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519)。
- **粘性会话**：把同一用户固定分到同一台服务器。
- **HPA / ASG**：按指标自动增减实例数。参考 [K8s HPA](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 集中式会话存储 Redis + TTL | 业界通用（传统 Web 主流） | 会话写 Redis 多副本，Web 无状态 | 每请求查一次存储 | 服务端渲染、需要即时踢下线 |
| 短期签名令牌 + 刷新令牌（消除/绕开类） | 业界通用（API/移动端主流） | 访问令牌短效，服务端验签；刷新令牌可撤销 | 主动撤销有延迟 | API、移动端、多机房 |
| 粘性会话 | 过渡方案，不推荐长期 | 同一用户固定到同一台 Web | 故障丢会话，扩缩容不均 | 遗留系统改造过渡 |
| 指标驱动扩缩容 | 业界通用 | 按 CPU、QPS、延迟或队列长度扩缩 | 指标滞后、需处理冷启动 | 无状态 Web 与 Worker |
| 本地文件存会话 | 不推荐 | 会话写本机磁盘 | 故障丢、无法水平扩展 | 不建议生产使用 |

**⭐ 最佳实践**：传统 Web 用集中式会话存储，例如多副本 Redis，键设 TTL；API 或移动端用短期签名令牌，刷新令牌保存在服务端支持撤销。Web 无状态后，用 QPS、CPU、P95 延迟或队列积压驱动扩缩容，设置冷却时间和实例预热。

**伪代码（最佳实践：会话校验 + 指标扩缩容）**：

```text
function handle_request(request):
    session_id = request.cookie.get("sid")
    session = redis.get("session:" + session_id)
    if session == null:
        return redirect_to_login()            # 会话过期或不存在

    redis.expire("session:" + session_id, 30m)  # 活跃续期
    return business_logic(request, session.user_id)

function autoscaler_tick():
    qps_per_instance = metrics.qps() / current_instances()
    if qps_per_instance > 1000 and cooldown_ok():
        scale_out(step=2)                     # 扩容前等新实例预热
    if qps_per_instance < 300 and cooldown_ok():
        drain_and_scale_in(step=1)            # 先摘流量，等请求排空
```

**延伸阅读**：

- [Kubernetes HPA](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [AWS Auto Scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

---

## 问题 7：CDN 挂了、内容不更新、回源打爆源站

**书中在哪**：p.17 图 1-9 与图 1-10，p.18 CDN 注意事项。书里提到成本、过期时间、CDN 故障回源和文件失效，但没有给回源机制，也没有画源站保护。

**问题是什么**：静态资源放在 CDN 后，CDN 故障时用户就打不开页面。资源更新后，如果 CDN 缓存还没过期，用户会看到旧文件。缓存过期瞬间大量请求回源，源站可能扛不住。

**图示审查**：图 1-10 只有单个源站，没有画回源降级、刷新路径和回源收敛。

![图 1-10：CDN 工作流](../markdown/assets/p017-img02.png)

**名词先看懂**：

- **CDN**：把静态资源放到离用户近的边缘节点。参考 [MDN CDN](https://developer.mozilla.org/en-US/docs/Glossary/CDN)。
- **回源**：CDN 没命中缓存时回源站取内容。
- **版本化 URL**：文件名带内容哈希，例如 `app.a1b2c3.js`，内容变 URL 就变。
- **Cache-Control**：HTTP 缓存控制头。参考 [MDN Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control)。
- **stale-while-revalidate**：先返回旧缓存，同时在后台刷新。参考 [MDN Caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 版本化 URL | 业界通用（最常用） | 文件名带内容哈希，旧 URL 长缓存，新 URL 首次回源 | 需要构建系统配合 | 前端 JS/CSS/图片 |
| CDN 刷新 API | 业界通用（补充） | 发布后主动调用刷新接口 | 有频率限制，传播有延迟 | 紧急修正、HTML |
| 客户端回源降级（绕开类） | 业界通用 | CDN 加载失败时前端重试源站或备用域名 | 源站要有容量，重试会放大流量 | 关键静态资源 |
| 多 CDN 调度 | 业界通用（大型） | 接入多家 CDN，按健康与权重切换 | 缓存同步与成本复杂 | 全球业务、高可用 |
| Origin Shield / 回源收敛 | 业界通用（高流量） | 合并回源、区域缓存层、源站限流 | 多一层架构与配置 | 高流量站点 |
| 永久缓存不刷新 | 不推荐 | 资源永不更新 | 用户永远拿旧版本 | 不适用于会变的资源 |

**⭐ 最佳实践**：静态资源用内容哈希版本化 URL，设长缓存；HTML 设短缓存或不缓存。CDN 刷新作为补充手段；客户端在失败时回源或切备用域名；源站加限流和回源收敛。大型业务再加多 CDN。

**伪代码（最佳实践：版本化 + 回源降级）**：

```text
# 构建阶段：资源文件名带内容哈希
function build_asset(name, content):
    version = sha256(content)[0:8]
    return f"/static/{name}.{version}.js"

# 服务端响应头
if path.startswith("/static/"):
    set_header("Cache-Control", "public, max-age=31536000, immutable")
else:
    set_header("Cache-Control", "no-cache")       # HTML 每次校验

# 浏览器加载失败时回源
script.onerror = function():
    if retries < 1:
        retries += 1
        script.src = origin_domain + script.path      # 备用源站域名
```

**延伸阅读**：

- [MDN HTTP 缓存](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)
- [MDN Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control)
- [AWS CloudFront 文档](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)

---

## 问题 8：多机房怎么切流量、怎么同步数据

**书中在哪**：p.23 图 1-15 与 p.24 图 1-16。正文说 geoDNS 按地域分流、故障时导到健康机房、跨机房复制数据，实现细节指向 Netflix 论文。

**问题是什么**：一个机房挂了，所有流量切到另一个机房。另一个机房平时只承接一半流量，突然接全部会扛不住。用户数据写哪个机房，另一个机房什么时候能看到，故障切换会不会丢数据，都要回答。

**图示审查**：图 1-15 画了全局 LB 做 Geo-routed，和正文的 geoDNS 分层不一致；共享 NoSQL 画在两个机房外，成了跨机房单点。

![图 1-15：多机房流量与共享存储](../markdown/assets/p023-img01.png)

**名词先看懂**：

- **GeoDNS**：按用户位置返回不同机房 IP 的 DNS。参考 [Route 53 故障转移](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html)。
- **GSLB**：全局流量调度器，按健康、延迟、权重选机房。
- **单写区域**：每类数据只有一个主区域接收写入，其他区域只读。
- **双活**：两个机房同时承接读写。冲突用 CRDT 或业务规则合并。
- **LWW**：Last Write Wins，最后写入胜出。简单但可能静默覆盖别人的修改。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| GeoDNS 主备 + 容量冗余 | 业界通用（起步主流） | 按地域解析，故障时切健康机房；按单机房故障预留容量 | DNS 缓存影响切换时间，成本高 | 大多数多机房业务 |
| GSLB / 全局流量管理 | 业界通用 | 按延迟、权重、健康状态调度流量 | 厂商依赖与成本 | 多区域双活 |
| 单写区域 + 异步复制（绕开类） | 业界通用（数据层主流） | 用户归属一个主区域写入，其他区域异步复制只读 | 跨区写延迟，切换有丢数据窗口 | 社交资料、订单 |
| 多区域双活 + 冲突合并 | 业界通用（特定场景） | 各地都能写，用 CRDT/版本向量/业务规则合并 | 冲突复杂，测试难，成本高 | 购物车、在线状态 |
| 默认 LWW 多主 | 不推荐 | 多地可写，冲突时最后写入胜出 | 会静默丢数据 | 不建议直接用于订单等数据 |

**⭐ 最佳实践**：先做 GeoDNS 主备，按“最坏一个机房故障”预留容量，数据层用单写区域 + 异步复制。业务确实需要本地写、并且能设计冲突规则时，再考虑双活。每个季度演练一次机房切换。

**伪代码（最佳实践：地域路由与故障切换）**：

```text
function choose_region(user_region, health):
    preferred = nearest_region(user_region)
    if health[preferred] == "healthy":
        return preferred

    backup = next_nearest_healthy(health)
    if backup != null and capacity_ok(backup):
        return backup                       # 确认容量足够再接全量
    return "degraded_read_only"             # 没有健康机房，降级只读

function write_data(user, data):
    home = routing_table.home_region(user.id)   # 用户归属区域
    primary = choose_region(home, health)
    write_to(primary, data)                      # 只写主区域
    async_replicate_to_other_regions(primary)    # 异步复制到只读区域
```

**延伸阅读**：

- [AWS Route 53 故障转移](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover.html)
- [AWS Global Accelerator](https://docs.aws.amazon.com/global-accelerator/latest/dg/what-is-global-accelerator.html)

---

## 问题 9：消息队列会不会丢消息，重复消费怎么办

**书中在哪**：p.25 图 1-17 与图 1-18。正文说消息队列是 durable component，又说 stored in memory；用图片处理举例，Worker 异步处理任务。

**问题是什么**：消息队列把耗时任务放到后台，但消息可能丢，可能重复投递，顺序也可能乱。消费者处理失败时，没有确认的消息要去哪里，用户怎么知道任务完成了，都需要设计。

**图示审查**：图 1-18 中 Worker 没有连结果存储和数据库，没有任务状态与重试路径。图 1-17 的正文说队列持久化又存在内存，语义矛盾。

![图 1-18：图片处理异步任务](../markdown/assets/p025-img02.png)

**名词先看懂**：

- **生产者 / 消费者**：发消息的一方 / 取消息处理的一方。
- **ack / 手动确认**：处理成功后再告诉队列可以删除这条消息。参考 [Kafka 文档](https://kafka.apache.org/documentation/)。
- **至少一次投递**：消息至少送达一次，失败重试时可能重复。
- **幂等**：同一个请求执行多次，结果和执行一次相同。参考 [Stripe 幂等键](https://docs.stripe.com/api/idempotent_requests)。
- **死信队列 DLQ**：多次重试仍失败的消息转到这里，等待人工或补偿处理。
- **Outbox**：业务表和待发消息放在同一个数据库事务，再由中继投递。参考 [Microservices Outbox](https://microservices.io/patterns/data/transactional-outbox.html)。
- **Saga**：跨服务长事务拆成多步，每步有补偿动作。参考 [Microservices Saga](https://microservices.io/patterns/data/saga.html)。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 持久化队列 + 手动 ack + 重试 + DLQ | 业界通用（主流） | 消息落盘多副本，处理成功再确认，失败重试，超限进死信 | 至少一次投递，需要幂等 | 大多数异步任务 |
| Outbox 事务消息 | 业界通用（业务一致） | 业务表和消息表同事务提交，中继投递 | 多一张表与中继组件 | 订单、支付、积分 |
| 幂等消费 | 业界通用（必备） | 用唯一键、去重表或状态机防重复生效 | 去重表要清理 | 所有至少一次队列 |
| 分区键保证局部有序 | 业界通用 | 同业务键的消息放同一分区，分区内有序 | 热点键集中单分区 | 订单状态流转 |
| 自动 ack / 只存内存队列 | 不推荐 | 收到消息就删，或只放内存 | 消费失败或重启会丢消息 | 不建议用于重要任务 |
| Kafka 事务 Exactly Once | 特定场景 | 消费、处理、输出在同一事务 | 配置复杂，跨系统仍需幂等 | Kafka 内部流处理 |

**⭐ 最佳实践**：用持久化消息队列。生产端用 Outbox 保证“数据库提交成功，消息一定发出去”；消费端手动 ack + 幂等 + 重试退避 + 死信队列。需要顺序时按业务键分区。不要依赖自动 ack。

**伪代码（最佳实践：Outbox + 幂等消费）**：

```text
# 生产端：业务写库和消息落库在同一个事务
function create_order(order):
    db.transaction(function():
        db.insert("orders", order)
        db.insert("outbox", {event: "order.created", payload: order})
    )                                   # 事务提交后，中继服务异步投递

# 消费端：至少一次 + 幂等
function on_message(msg):
    if db.exists("processed_messages", msg.id):
        ack(msg)                        # 已处理过，直接确认
        return
    try:
        db.transaction(function():
            handle(msg)                # 执行业务
            db.insert("processed_messages", {id: msg.id})
        )
        ack(msg)                        # 业务成功后确认
    except Exception:
        retry_with_backoff(msg)         # 失败重试
        if msg.attempts > 5:
            send_to_dlq(msg)            # 超过次数进死信队列
            ack(msg)
```

**延伸阅读**：

- [Kafka 文档](https://kafka.apache.org/documentation/)
- [Transactional Outbox 模式](https://microservices.io/patterns/data/transactional-outbox.html)
- [Idempotent Consumer 模式](https://microservices.io/patterns/communication-style/idempotent-consumer.html)

---

## 问题 10：分片扩容、重分片和热点 key

**书中在哪**：p.28–30 图 1-20 到图 1-22。书里给出 `user_id % 4` 分片，随后承认分片耗尽要重分片、明星 key 会打爆单分片，方案只写“给明星单独分片”和“一致哈希见第五章”。

**问题是什么**：表太大要拆到多个数据库，这叫分片。按 `user_id % 4` 分片，以后加一台变成 `% 5`，几乎所有数据都要搬家。某个明星的 key 很热，会打爆它所在的分片。扩容如何不停服，也需要流程。

**图示审查**：图 1-21 用取模分片，分片数从 4 变 5 时映射几乎全变。图 1-22 没有副本、二级索引和全局 ID。

![图 1-21：user_id % 4 分片](../markdown/assets/p029-img02.png)

**名词先看懂**：

- **分片 / Sharding**：把大表按分片键拆到多个数据库实例。分片键是用来决定数据放哪片的字段。
- **一致性哈希**：节点变化时只迁移一小部分 key。参考 [Dynamo 论文](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)。
- **哈希槽**：把 key 分到固定数量槽位，再把槽分给节点。参考 [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)。
- **预分片**：一开始建很多逻辑分片，扩容时只搬逻辑分片。
- **热 key / 倾斜**：某个 key 或某个分片访问量远高于其他。
- **在线重分片**：双写、回填、校验、切读，全程不停服。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 先不拆：索引/缓存/读写分离/分区表（消除类） | 业界通用（主流） | 先榨干单库能力：加索引、加缓存、读写分离、冷热分区 | 单机有上限，到顶后还是要拆 | 数据量在单机可承受范围时 |
| 一致性哈希或哈希槽 | 业界通用（主流） | key 哈希到环或槽，节点增减只迁部分数据 | 范围查询弱，多键操作受限 | 按主键访问的 KV 与缓存 |
| 范围分片 + 路由表 | 业界通用 | 按范围切，记录范围到分片的映射 | 单调递增 key 集中写最新分片 | 时序数据、范围查询 |
| 预分片 + 目录路由 | 业界通用（大规模） | 先建多逻辑分片，目录表记录逻辑到物理映射 | 目录表维护复杂 | 自建分库分表、多租户 |
| 热点 key 专门治理 | 业界通用 | 本地缓存、多副本、后缀加盐打散、独立分片、限流 | 分桶聚合逻辑复杂 | 明星账号、爆款商品 |
| 在线重分片流程 | 业界通用 | 双写 → 回填 → 校验 → 切读 → 停旧写 | 双写冲突与 IO 成本 | 在线扩容与拆分 |
| `user_id % N` 取模 | 不推荐长期 | 简单取模 | 分片数变化几乎全量迁移 | 固定分片数的小系统 |

**⭐ 最佳实践**：先优化索引、缓存和读写分离，确需分片时用一致性哈希或哈希槽，配合预分片与目录路由。不要长期用取模。热点 key 用本地缓存、多副本、加盐分桶或独立分片。扩容走双写、回填、校验、切读的在线流程。

**伪代码（最佳实践：哈希槽路由 + 在线重分片）**：

```text
function route(key):
    slot = crc16(key) % 16384            # Redis Cluster 风格哈希槽
    node = slot_to_node[slot]             # 查映射表
    return nodes[node]

function migrate_slot(slot, target_node):
    enable_dual_write(slot, target_node)  # 双写新旧节点
    copy_snapshot(slot, target_node)      # 回填存量数据
    copy_incremental_changes(slot, target_node)  # 追上增量
    if checksum(slot, target_node) == OK:
        switch_reads(slot, target_node)   # 灰度切读
        disable_dual_write(slot)          # 停旧写
    else:
        rollback_slot(slot)               # 校验失败，回滚
```

**延伸阅读**：

- [Redis Cluster 规范](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Dynamo 论文（一致性哈希）](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)

---

## 问题 11：跨分片查询、事务和全局 ID

**书中在哪**：p.30 图 1-22 之后只给“反范式化，让查询落在单表”。书里没有讲跨分片分页、聚合、事务与全局唯一 ID。

**问题是什么**：用户表按 user_id 分片后，按手机号登录怎么查？跨分片列表怎么排序分页？跨分片转账怎么保证原子性？新用户 ID 怎么生成而不冲突？反范式化后数据一致性怎么维护？

**名词先看懂**：

- **CQRS**：读写分离，单独构建适合查询的读模型。
- **读模型 / 宽表**：为查询预先拼好的表，可能冗余但查得快。
- **Saga**：把跨服务事务拆成多步，每步有补偿动作。
- **2PC / XA**：两阶段提交，强一致但锁多、性能差。
- **全局 ID**：多分片下不会重复的主键生成方式。
- **号段模式**：一次从数据库领一批 ID 缓存在应用里。
- **UUIDv7**：按时间有序的全局唯一 ID。参考 [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 共置聚合 | 业界通用（首选建模方式） | 经常一起查改的数据放同一分片键 | 需要提前设计模型 | 订单与明细、用户与设置 |
| 索引表 + 应用层聚合 | 业界通用 | 非分片键查询先查索引表拿主键，再回各分片取数据 | 索引与主表要一致 | 手机号、邮箱、订单号查单条 |
| CQRS 读模型 / 搜索索引 | 业界通用（复杂查询） | 异步消费变更，构建宽表或 ES 索引 | 最终一致，多一套存储 | 搜索、后台筛选、聚合 |
| Saga + Outbox | 业界通用（跨服务事务） | 本地事务 + 事件 + 补偿 | 要写补偿与幂等 | 订单、支付、库存 |
| 2PC / XA | 业界通用但少用 | 协调者两阶段提交 | 性能差，协调者故障阻塞 | 强一致、低频、小范围 |
| TCC | 业界通用（特定场景） | Try 预留资源（冻结额度/占库存），Confirm 提交执行，Cancel 回滚释放；业务代码自己实现三个方法 | 侵入业务，实现复杂；要求幂等、空回滚、防悬挂 | 高性能核心系统、国内大厂跨库事务 |
| 跨分片 JOIN | 不推荐 | 应用层拉多分片数据做 JOIN | 网络开销大，难扩展 | 尽量避免 |
| 号段 / Snowflake / UUIDv7 | 业界通用 | 分段领号或时间有序 ID | 时钟回拨、索引碎片要注意 | 分片主键、订单号 |

**细节补课：TCC 三步怎么走**：TCC 是 Try-Confirm-Cancel，本质是把两阶段提交做进业务代码，业务自己实现资源管理，因此完全独立于底层数据库，能跨库、跨服务。Try 是一阶段：预留资源，比如冻结账户金额、预占库存，不真正生效；Confirm 是二阶段提交：执行真正的业务动作，比如扣款、发货；Cancel 是二阶段回滚：释放预留，比如解冻金额。它和 2PC/XA 的区别是锁在业务层、锁粒度可控、锁持有时间短，代价是侵入业务、三个方法都要自己写。Seata 用 `@TwoPhaseBusinessAction(name=..., commitMethod=..., rollbackMethod=...)` 标注资源，`@GlobalTransactional` 开启全局事务。三个方法都必须满足三条工程要求：**幂等**（同一分支可能被重复调用，用全局事务 xid + 分支 branchId 去重）、**空回滚**（Cancel 到达时 Try 可能根本没执行过——比如 Try 超时或请求丢失后全局回滚——Cancel 必须允许“没有可回滚的资源”直接成功）、**防悬挂**（Cancel 先于 Try 到达时，后来的 Try 必须拒绝执行，避免预留悬挂不释放）。参考 [Seata TCC 模式](https://seata.apache.org/docs/user/mode/tcc)。

**⭐ 最佳实践**：建模时让常用查询带分片键，把相关数据共置。非分片键查询用索引表或 CQRS 读模型。跨分片写用 Saga + Outbox 保证最终一致，避免默认 2PC；需要业务层资源预留的高性能场景再上 TCC。主键用号段模式或 UUIDv7，减少单表自增依赖。

**伪代码（最佳实践：索引查询 + Outbox 跨分片流程 + 号段 ID）**：

```text
# 1) 非分片键查询：先查索引表，再回主分片取数据
function find_user_by_phone(phone):
    user_id = index_table.get(phone)       # 索引表按 phone 分片
    if user_id == null:
        return NULL
    return shard_route(user_id).get_user(user_id)

# 2) 跨分片写：本地事务写业务和 Outbox，后续异步补偿
function place_order(order):
    db.transaction(function():
        db.insert("orders", order)          # 订单和明细放同一分片键
        db.insert("outbox", {event: "order.created", order_id: order.id})
    )
    # 下游库存服务消费事件；失败走 Saga 补偿或重试

# 3) 全局 ID：号段模式
function next_order_id():
    if local_segment.empty():
        local_segment = db.allocate_segment("order_id", step=1000)
    return local_segment.next()
```

**延伸阅读**：

- [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Saga 模式](https://microservices.io/patterns/data/saga.html)
- [UUIDv7 RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)

---

## 问题 12：日志、指标、自动化和图 1-19 的箭头

**书中在哪**：p.26–27 日志、指标、自动化，图 1-19 把这些工具画在机房框内并拉了一根向上的箭头。

**问题是什么**：日志、指标、链路追踪能帮我们发现问题，但它们应该是旁路，不应该拖慢业务请求。告警不能只盯 CPU，要看用户感受。自动化也不只是 CI，还包括扩缩容、故障自愈和演练。

**图示审查**：图 1-19 把 Tools 箭头画成向上指进机房，看起来像请求路径上的组件；Worker 仍未连结果存储，NoSQL 仍在机房外。

![图 1-19：Tools 箭头指向机房](../markdown/assets/p027-img01.png)

**名词先看懂**：

- **可观测性**：通过日志、指标、链路追踪了解系统内部状态。参考 [OpenTelemetry](https://opentelemetry.io/docs/)。
- **日志 / 指标 / 链路追踪**：记录事件 / 记录数值 / 记录一次请求经过哪些服务。
- **SLI / SLO**：服务水平指标 / 目标。参考 [Prometheus 概览](https://prometheus.io/docs/introduction/overview/)。
- **错误预算**：允许出错的额度，用完就冻结发布。
- **IaC**：用代码管理基础设施和监控配置。
- **混沌演练**：主动注入故障，验证系统能否恢复。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 旁路日志 + 指标 + 链路追踪 | 业界通用（主流） | 应用异步上报，按 trace_id 关联，后端故障不影响业务 | 存储成本，需采样 | 所有分布式系统 |
| SLO 驱动告警 | 业界通用（推荐） | 按用户可用性、延迟目标与错误预算告警 | 需要定义 SLI/SLO | 在线服务 |
| 单机 CPU 阈值告警 | 基础但不足 | CPU 超阈值就报警 | 容易误报漏报 | 辅助监控 |
| IaC + CI/CD | 业界通用 | 配置与基础设施代码化，灰度发布与回滚 | 初期投入大 | 多环境、多机房 |
| 混沌演练 + 自动自愈 | 业界通用（成熟团队） | 注入故障、验证恢复；有限度自动重启/摘除 | 演练有风险，要维护规则 | 核心链路 |
| 请求路径同步写日志 | 不推荐 | 在请求里同步调用日志服务 | 日志服务挂了拖慢业务 | 不建议 |

**⭐ 最佳实践**：应用异步上报日志、指标和链路追踪，给每条请求注入 `trace_id` 做关联。用 SLO 和错误预算告警，CPU 阈值只做辅助。基础设施和监控配置用 IaC 管理，配合 CI/CD 灰度发布。定期做故障演练。

**伪代码（最佳实践：旁路上报 + SLO 告警）**：

```text
function handle_request(request):
    trace_id = request.headers.get("x-trace-id") or new_id()
    start = now()
    try:
        response = business_logic(request)
        metrics.increment("requests_total", tags={status: response.status})
        return response
    finally:
        duration = now() - start
        metrics.observe("request_duration_ms", duration)
        log_queue.push({trace_id: trace_id, duration: duration})  # 异步旁路
        # 后台线程发送，队列满时采样丢弃，不阻塞请求

function check_slo():
    error_rate = sli.errors / sli.total
    budget = 1 - slo_target              # 例如 SLO 99.9%，预算 0.001
    if error_rate > budget * 14.4:       # 快速消耗错误预算
        pager.alert("SLO burn rate too high")
```

**延伸阅读**：

- [OpenTelemetry 文档](https://opentelemetry.io/docs/)
- [Prometheus 概览](https://prometheus.io/docs/introduction/overview/)

---

## 问题 13：该用关系数据库还是 NoSQL

**书中在哪**：p.10「Which databases to use?」小节。

**问题是什么**：书给的判据只有三条：数据非结构化、量大、不需要 JOIN，就用 NoSQL。这个清单会误导读者：一是没讲 CAP 定理，读者不知道选 NoSQL 默认要接受什么代价；二是把 KV、文档、列族、图混成一个「NoSQL」；三是暗示「量大就得离开关系库」——实际上 Instagram、Cloudflare、Meta 这类巨型流量系统的主力存储至今还是 PostgreSQL/MySQL。

**图示审查**：本节书里没有对应插图，选型只靠文字清单，无法直观看到决策路径。

**名词先看懂**：

- **CAP 定理**：网络分区发生时，一致性和可用性只能二选一；分区不是选项而是日常故障。参考 [CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem)。
- **强一致 / 最终一致 / 因果一致**：任何时候读到最新值 / 停止写入后各副本最终收敛，收敛前可能读到旧值 / 有因果关系的写入保证按顺序可见。参考 [Dynamo 论文](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)。
- **NoSQL 四类**：键值（Redis）、文档（MongoDB）、列族（Cassandra/HBase）、图（Neo4j），各有各的数据模型。参考 [NoSQL Distilled 要点](https://martinfowler.com/articles/nosqlKeyPoints.html)。
- **Polyglot Persistence**：关系库打底，按服务边界引入专用库，而不是二选一。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 默认关系型 + 按需加专用库 | 业界通用（主流） | 三问决策：数据模型 → 一致性 → 扩展；关系库打底，Redis 做缓存、ES 做搜索、图库做推荐 | 每引入一种存储都增加运维复杂度，要有明确理由 | 绝大多数业务系统 |
| 单机顶不住先架构扩容（绕开类） | 业界通用（主流） | 先加索引、缓存、读写分离、分片（Citus/Vitess），仍留在关系库 | 分片后 JOIN、事务受限 | 关系模型清晰但量大 |
| 数据模型驱动选 NoSQL | 业界通用（特定场景） | 整体读写选 MongoDB；深关系查询选图库；写多读少事件选列族 | 跨聚合 JOIN 要在应用层拼 | 数据模型天然非关系 |
| 分区时按业务选 C 或 A | 业界通用（特定场景） | 钱、库存、账号选一致性；点赞、计数、缓存选可用性 | 选一致性要牺牲可用性 | 分布式多副本系统 |
| 一看量大就换 NoSQL | 不推荐 | 因为「量大」弃关系库 | 最常见的选型误解 | 不建议 |

**⭐ 最佳实践**：默认 PostgreSQL/MySQL，按三问顺序决策：先问数据模型（关系、文档还是图），再问一致性（钱与库存要强一致），最后才问扩展（单机 + 缓存 + 读写分离 + 分片都试过仍不够，才考虑换库）。「连数据模型都答不上来时更要选关系型」——schema 约束会逼你把模型想清楚，之后要改也比从 NoSQL 迁回关系型容易。成熟团队的最终形态是关系库打底 + 按服务边界引入专用库。

**伪代码（最佳实践：三问选型）**：

```text
function choose_storage(model_hint, consistency_need, scale):
    # 先问数据模型
    if model_hint == "graph":      # 核心价值在多跳关系查询
        return "Neo4j"
    if model_hint == "document":   # 每次读写一个自包含整体
        return "MongoDB"
    storage = "PostgreSQL/MySQL"   # 默认关系型，schema 逼你想清模型
    # 再问一致性：弱一致数据交给 Redis 做缓存/计数
    if consistency_need == "weak":
        storage += " + Redis"
    # 最后问扩展：先架构扩容，不急着换库
    if scale.qps > single_db_limit:
        storage += " + 读写分离 + 分片(Citus/Vitess)"
        if scale.needs_join_across_shards:
            plan = "应用层聚合 JOIN"   # 失败路径：分片丢事务，兜底方案
    return storage
```

**延伸阅读**：

- [NoSQL Distilled 要点（含「默认关系型」原话）](https://martinfowler.com/articles/nosqlKeyPoints.html)
- [Amazon Dynamo 论文（可调一致性 N/R/W）](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [CAP 定理](https://en.wikipedia.org/wiki/CAP_theorem)

---

## 问题 14：公网安全，书里一个字都没提

**书中在哪**：全书未提。第一章 p.5–33 的架构图全部面向公网用户，但没有任何一节讲 TLS、认证、密码存储、限流防滥用。

**问题是什么**：图 1-4 的负载均衡器已经是公网入口，用户的密码、会话 Cookie、API 令牌都在这些链路上传输。书不写安全，读者会默认「明文 HTTP + 明文存密码」也没问题。第一章建出来的系统，攻击面上有四个洞：传输不加密、密码可被拖库还原、登录接口可被暴力破解、接口可被刷。

**图示审查**：图 1-4 客户端到 LB 的箭头没标 TLS；全书 23 张图没有一张出现 HTTPS 或认证组件。

**名词先看懂**：

- **TLS / HTTPS**：HTTPS = HTTP over TLS；TLS 提供加密、身份验证、完整性三件事。参考 [MDN TLS](https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security)。
- **TLS 终止**：在 LB/CDN/网关完成握手与加解密，证书集中管理；终止点之后要不要再加密取决于对内网的信任度，生产环境最佳实践是全程加密。参考 [Cloudflare SSL 模式](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/)。
- **慢哈希（KDF）**：Argon2id > scrypt > bcrypt，专为「难暴力破解」设计，必须加随机盐。参考 [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)。
- **限流四算法**：固定窗口、滑动窗口、令牌桶（允许可控突发，最常用）、漏桶。参考 [Redis Rate Limiting 术语表](https://redis.io/glossary/rate-limiting/)。
- **HTTP 429**：请求过多，响应带 `Retry-After` 头；429 不能缓存。参考 [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585)。
- **OWASP Top 10**：当前版本是 2025（2025-11 发布），A01 越权、A04 加密失败、A07 认证失败。参考 [OWASP Top 10](https://owasp.org/Top10/)。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 边缘 TLS 终止 + 全程加密 | 业界通用（主流） | LB/CDN 终止 TLS，回源也加密（Full strict），证书集中管理 | 需要内网证书体系 | 所有公网服务 |
| 慢哈希 + 随机盐存密码 | 业界通用（主流） | Argon2id + 随机盐 + 调高 work factor；绝不存明文或可逆加密 | 登录验证 CPU 开销变大 | 所有存密码的系统 |
| 分层限流，回 429 | 业界通用（主流） | 边缘限流 + 应用内按用户/API key 限流；登录按 IP + 用户名双维度；超限回 429 + Retry-After | 要维护计数状态，参数要调 | 登录、API、活动接口 |
| 托管安全服务（消除类） | 业界通用（主流） | 云 WAF、托管身份认证、云密钥管理，不自建 | 供应商锁定，有费用 | 中小团队 |
| 按 OWASP Top 10 逐项自查（绕开类） | 业界通用 | 上线前用 Top 10:2025 清单做威胁建模 | 需要安全工程投入 | 上线前评审 |
| 只加密边缘、内网明文 | 不推荐 | 只加密用户到 LB 这一段 | 内网窃听、篡改无防护 | 不建议 |

**⭐ 最佳实践**：公网段强制 TLS，边缘终止 + 全程加密。密码用 Argon2id + 随机盐存储。登录接口按 IP + 用户名双维度限流（只按 IP 会被僵尸网络绕过，只按用户名会被撞库打穿），超限回 429 + Retry-After；关键接口再在应用内按用户/API key 限流做纵深防御。上线前按 OWASP Top 10:2025 逐项自查。

**伪代码（最佳实践：带限流的登录 + 慢哈希比对）**：

```text
function login(username, password, client_ip):
    # 第一道防线：登录限流，IP 与用户名双维度
    if rate_limiter.hit(client_ip, "login") == blocked:
        return 429, {"Retry-After": 60}
    if rate_limiter.hit(username, "login") == blocked:
        return 429, {"Retry-After": 60}
    user = db.find_user(username)
    if user == null:
        return 401            # 账号不存在，不暴露细节
    # 慢哈希比对；数据库里只存 hash，绝不存明文
    if not argon2id.verify(password, user.password_hash):
        return 401            # 失败走同一分支，防账号枚举
    session_id = random_token()      # 随机会话 ID，非用户信息
    session_store.set(session_id, user.id, ttl=30分钟)
    return 200, Set-Cookie(session_id, HttpOnly, Secure, SameSite=Lax)
```

**延伸阅读**：

- [RFC 6585：429 与 Retry-After](https://www.rfc-editor.org/rfc/rfc6585)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [MDN：Transport Layer Security](https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security)

---

## 问题 15：服务间调用韧性，慢依赖会拖垮全服务

**书中在哪**：全书未提。第一章架构图里 Web 层到缓存、数据库、队列的每个箭头都是一次远程调用。

**问题是什么**：远程调用可能变慢、可能失败，但书里的箭头看起来像「调用永远成功」。请求变慢时，客户端一直占着线程等——用 Little's Law 算：100 消息/秒 × 100ms 平均延迟 = 平均 10 个线程；延迟突然飙到 10 秒，就需要 1000 个线程，线程池瞬间耗尽，整个服务被一个慢依赖拖垮。书没有讲超时、重试、熔断、背压这四件事。

**图示审查**：图 1-14 的箭头只画了方向，没有超时、重试、熔断任何标注，强化了「调用不会失败」的错觉。

**名词先看懂**：

- **超时**：每个远程调用必须设超时，连接超时和请求超时分开设。参考 [AWS Builders Library](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)。
- **指数退避 + 抖动**：重试等待时间每轮翻倍，再加随机抖动；无抖动退避是「明显输家」（AWS 模拟结论）。参考 [AWS 博客](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)。
- **熔断器**：Closed 正常放行 → 失败率达标转 Open 快速失败 → 一段时间后半开试探。参考 [Fowler CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html)。
- **背压**：队列深度超阈值时反向收紧入口限流；HTTP 最标准的背压信号是 429 + Retry-After。参考 [Azure Rate Limiting pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/rate-limiting-pattern)。
- **Bulkhead（舱壁）**：按下游拆线程池/连接池，一个慢依赖只淹没自己的池。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 每次调用设超时 | 业界通用（主流） | 先定可接受假超时率（如 0.1%），取下游对应分位数（p99.9）作超时值 | 设太短会引发重试雪崩 | 所有远程调用 |
| 单层重试 + 退避抖动 | 业界通用（主流） | 重试只在调用栈单一层，指数退避封顶 + 随机抖动；只重试幂等操作；可用本地令牌桶限重试速率 | 非幂等操作不能盲目重试 | 瞬时故障、部分失败 |
| 熔断器 + 降级（绕开类） | 业界通用（主流） | 失败率达标即快速失败，返回缓存/默认值，半开试探恢复 | Amazon 提示熔断难测试、可能拖长恢复 | 下游不稳定时 |
| 缓存/CDN 消除远程调用（消除类） | 业界通用（主流） | 高频数据本地缓存、静态资源 CDN，根本不发起远程调用 | 一致性要另行处理 | 读多写少数据 |
| 队列 + 背压 | 业界通用（特定场景） | 队列削峰；队列深度超阈值反向收紧入口限流 | 增加延迟，要监控队列深度 | 突发流量、削峰 |
| 不设超时裸调 | 不推荐 | 直接调用依赖 | 一个慢依赖拖垮全服务 | 不建议 |

**⭐ 最佳实践**：所有远程调用设超时（按假超时率定 p99.9）。重试只在单层，指数退避 + 随机抖动，只重试幂等操作。慢依赖用熔断器快速失败并降级返回缓存或默认值。队列深度超阈值时用 429 + Retry-After 向上游传背压。高频读数据用缓存/CDN 直接消除远程调用。

**伪代码（最佳实践：带超时、退避抖动、熔断的调用）**：

```text
function call_downstream(request):
    deadline = now() + timeout_for(downstream)  # 超时 = 下游 p99.9
    for attempt in 1..max_attempts:
        try:
            return http.get(downstream, request, timeout=deadline-now())
        except TimeoutError:
            if not idempotent(request):
                raise        # 失败路径：非幂等操作不重试
            wait(backoff(attempt) + random_jitter())
    circuit.record_failure()          # 重试耗尽，计入熔断统计
    if circuit.is_open():
        return fallback_from_cache(request)  # 熔断：快速失败，返回缓存
    raise
```

**延伸阅读**：

- [AWS Builders Library：超时、重试、退避与抖动](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [AWS Architecture Blog：指数退避与抖动](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [Martin Fowler：CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html)

---

## 第二遍重读：漏掉的方案和我还没想透的问题

### 每题还漏了什么

| 问题 | 第一版漏掉的方案 | 一句话说明 | 我的评估 |
|---|---|---|---|
| 1 主从切换 | 延迟从库；备份 + PITR；数据库代理统一路由 | 延迟从库落后主库几小时，防逻辑误删；PITR 从备份回滚到误删前；ProxySQL 类代理收拢读写路由和切换 | 都应补进预案 |
| 2 读己所写 | 同事务写读；`RETURNING`；写接口返回实体；乐观 UI | 见上文讨论 | 读者发现，已补 |
| 3 缓存一致 | Facebook lease 租约；版本号比较；PG LISTEN/NOTIFY | 租约挡“旧值后写回”；版本号在 CAS 失败时重试；NOTIFY 主动触发失效 | 租约是进阶必修 |
| 4 缓存单点 | 缓存预热与冷缓存处理；多区域缓存复制 | 故障切换后新主缓存是冷的，要预热或限流回源 | 补 |
| 5 LB | 被动健康检查；连接排空；内部流量用 sidecar 客户端负载均衡 | Envoy outlier detection；下线时 drain 存量连接；服务网格做东西向流量 | 内部流量场景 |
| 6 会话与扩缩容 | 加密 Cookie 会话；refresh token 轮换与重用检测；按队列深度扩缩容 | 无状态客户端会话；防令牌重放；KEDA 队列驱动 worker 数量 | 补 |
| 7 CDN | `stale-if-error`；surrogate key 精确清除；签名 URL | 源站故障时继续用旧缓存；按标签精确失效一批页面；私有内容授权访问 | 补 |
| 8 多机房 | pilot light / 暖备分级；单元化 cell；区域级数据库 | 成本阶梯；按业务单元切分流量与数据；Spanner/CockroachDB 跨区强一致 | 单写区域的进阶替代 |
| 9 MQ | 生产者幂等；消费者预取与背压；任务表 + 结果存储 | 防生产端重复；防压垮消费者；worker 结果落库供查询 | 补 |
| 10 分片 | 广播表；时间分区滚动；用分布式 SQL 库替代手工分片 | 小表复制到全部分片；按时间分区淘汰旧数据；TiDB/CockroachDB 免手工分片 | “不分片”也是方案 |
| 11 跨分片 | TCC；最大努力通知 + 对账；全局二级索引 | Try-Confirm-Cancel 柔性事务；可靠异步通知 + 对账兜底；DynamoDB 式 GSI | TCC 国内大厂常用（已查透，见问题 11 细节补课） |
| 12 可观测 | Exemplar；连续剖析；错误追踪 + RUM/合成监控 | 指标关联到 trace；定位 CPU 热点；前端真实用户监控 | 补 |
| 13 数据库选型 | 整类缺失：CAP、NoSQL 四类、三问决策框架、关系库能扛大流量 | 第一版完全没覆盖选型方法论 | 已补问题 13 |
| 14 安全 | 整类缺失：TLS、密码哈希、限流、OWASP Top 10 | 第一版只在图示审查提了一句「无 TLS」 | 已补问题 14 |
| 15 调用韧性 | 整类缺失：超时、退避抖动、熔断、背压 | 第一版只把熔断用在缓存降级场景 | 已补问题 15 |

### 我自己还没完全想透的问题

读第一章之后，下面这些是我真没完全懂、需要继续查的问题。它们比书里的“错误”更重要。

1. **staleness 预算怎么定量**：缓存和从库到底能容忍几秒旧值，业务怎么给出这个数，工程怎么监控达标。我现在只有“业务拍个数”的直觉，没有方法论。
2. **半同步复制的确认语义细节**：MySQL 里 AFTER_COMMIT 和 AFTER_SYNC 的区别，确认的那个从库宕机时主库怎么办。✅ 已查透，见“问题 1 细节补课”：默认 `AFTER_SYNC` 等 ack 后才提交，切换不丢已提交事务；从库超时后主库退化为异步复制，从库追平后自动恢复。
3. **Facebook lease 租约的完整时序**：为什么租约能挡住“旧值后写回”，论文里的竞态我没逐条还原。✅ 已查透，见“问题 3 细节补课”：delete 作废旧租约，旧客户端写回被拒；每 key 每 10 秒一个 token 同时防雪崩。
4. **单写区域下用户切换归属区域**：切换瞬间写路由怎么走、旧区域的未同步日志怎么追平、怎么防止双写。书没提，我也没有完整方案。
5. **区域故障的恢复时长**：DNS TTL 生效延迟、存量长连接要多久才能全部切走。我没量过，需要实验。
6. **端到端 exactly-once 的边界**：幂等表存哪里、保留多久、对账周期怎么定。消息系统的闭环我没做完。
7. **分片键选择的方法论**：“分布均匀”和“查询都带键”冲突时怎么权衡，key 基数分析和热点探测怎么做。
8. **自动扩缩容的滞后与冷启动量化**：从指标触发到实例就绪要多少秒，这个延迟下突发流量保护的上限是多少。第一章没有数字。
9. **第一章没有容量数字模型**：每类组件一台机器的 QPS、IOPS 量级，书到第二章才给估算。读第一章时我最缺这个锚点，所以“百万用户”一直没有定量支撑。✅ 已查透，见“容量数字锚点（补课）”：延迟量级 + nginx/Redis 实测 + 百万日活换算 ≈ 115 QPS 均值。
10. **元方法**：书的叙事是线性加组件，但每个新组件都带来新失败模式。正确读法是每加一个组件就问“它挂了会怎样”——书没教这个。

### 这次教训

列方案前先问一句：**这个问题能不能不存在？** 每个问题都至少有三类解法——解决它、绕开它、消除它。我第一版只覆盖前两类，第三类整类漏掉，而且不止问题 2 一处。这份清单会写进输出要求，后续每章都按三类框架自查。

## 附录 A：最佳实践落地顺序

1. 先消除单点：入口多 LB、数据库多可用区或主从切换、缓存多副本。
2. 再保证数据正确：缓存一致性、消息幂等、读写一致。
3. 然后做容量与性能：CDN、缓存命中率、异步队列、分片。
4. 最后做多机房与自动化：GeoDNS 主备、容量冗余、SLO 告警、演练。

## 附录 B：引用与核实说明

- 书中原文：`../markdown/System Design Interview by Alex Xu.md`，第一章在第 71–450 行。
- 书中插图：`../markdown/assets/p006-img01.png` 到 `p031-img01.png`。
- 页码对应：PDF 第 5–33 页，图 1-1 到 1-23。
- 方案来源：行业常见实践与官方文档，属于工程建议，不是书中原文。
- 链接检查：上述链接于 2026-12-29 检查可访问；后续如失效，按官方文档首页重新查找。
- 未核实项：具体云服务参数、版本行为和性能数字，落地前需按团队环境复核。
- 本轮查证来源：MySQL 半同步复制（[语义](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync.html)、[接口与参数](https://dev.mysql.com/doc/refman/8.0/en/replication-semisync-interface.html)）；Facebook memcache 租约（[NSDI'13 论文 PDF](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf)、[MIT 6.824 FAQ](https://pdos.csail.mit.edu/6.824/papers/memcache-faq.txt)）；Seata [TCC 模式](https://seata.apache.org/docs/user/mode/tcc)；nginx [性能压测博客](https://blog.nginx.org/blog/testing-the-performance-of-nginx-and-nginx-plus-web-servers)；Redis [官方基准](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/)；Jeff Dean 延迟数字（[gist](https://gist.github.com/jboner/2841832)，本机 curl 网络受限未验证）。MySQL 没有官方 QPS 基准，文中的数据库量级是业界常见参考，须实测。
- 问题 13 查证来源：[CAP theorem](https://en.wikipedia.org/wiki/CAP_theorem)、[Gilbert-Lynch 证明（NUS 自存档 PDF）](https://www.comp.nus.edu.sg/~gilbert/pubs/BrewersConjecture-SigAct.pdf)、[NoSQL Distilled 要点](https://martinfowler.com/articles/nosqlKeyPoints.html)、[Dynamo 论文](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)、[Cloudflare + Citus 约 100 万分片](https://blog.cloudflare.com/scaling-out-postgresql-for-cloudflare-analytics-using-citusdb)、[Meta Messenger 从 HBase 迁回 MySQL](https://engineering.fb.com/2018/06/26/core-infra/migrating-messenger-storage-to-optimize-performance/)。未验证（本机被反爬拦截，搜索引擎索引确认存在）：Instagram 两篇工程博文、InfoQ《CAP Twelve Years Later》。
- 问题 14/15 查证来源：[RFC 6585](https://www.rfc-editor.org/rfc/rfc6585)、[OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)、[OWASP Top 10（2025 版）](https://owasp.org/Top10/)、[AWS Builders Library 超时重试退避抖动](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)、[AWS 博客 指数退避与抖动](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)、[AWS Builders Library 队列积压](https://aws.amazon.com/builders-library/avoiding-insurmountable-queue-backlogs/)、[Fowler CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html)、[MDN TLS](https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security)、[Azure Rate Limiting pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/rate-limiting-pattern)。Cloudflare 学习中心页面 curl 被机器人防护拦截但浏览器可访问；sre.google 本网络不可达，相关结论已由 AWS Builders Library 覆盖。
