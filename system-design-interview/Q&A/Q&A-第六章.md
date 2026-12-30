# Q&A-第六章：设计键值存储

> 配套书：`System Design Interview by Alex Xu` 第六章 DESIGN A KEY-VALUE STORE（PDF 第 87–109 页，pdftotext 分页符核实：p.086 是第五章参考文献、p.110 是第七章首页；markdown 第 1351–1740 行）。
> 素材与查证底稿：`Q&A/notes/` 下 3 份查证文件（原始来源 / 生产实现 / 竞争方案）、`Q&A/.scratch/第6章-fragments.md`、`Q&A/notes/第六章-术语沉淀.md`。
> 链接检查日期：2026-12-30（正文链接 curl 全部 200/206，并经 pdftotext 或抽取正文抓到原话；本机不可达的列在附录 B）。

## 怎么读这篇文档

这一章 23 页，是全书第一次把「一个存储系统」从分区、复制、一致性、冲突、故障一路讲到写路径和读路径，内容来自 Dynamo、Cassandra、Bigtable 三个系统。它的盲区有四个。一是**书把三个系统揉成一个**，读者会以为「Dynamo 和 Cassandra 都用最终一致 + 向量时钟」——Cassandra 从未用过向量时钟，DynamoDB 产品也不是；而且书说 gossip 失败检测「更好」，Dynamo 论文自己却放弃了全局失败视图。二是**每根箭头都没画时间和失败**：图 6-6 的 put→ACK 没画超时，图 6-12 的 hinted handoff 只画了失败没画交还，图 6-19 的写路径没画「什么时候回 ACK」，图 6-21 的读路径没画多版本合并。三是**compaction 全章缺席**：SSTable 写下去只增不减，旧版本和删除标记靠什么清，书一个字没提，表 6-2 的总结也整块没有存储引擎。四是**本章零估算**：唯一的数字是「< 10 KB」，没有 QPS、存储量、机器数，新引入的每个组件（bloom filter、Merkle 树、hint）都没算自身开销。本文把 14 个问题按固定结构展开，23 张图用目视原图 + tesseract 交叉审查（相邻图做了逐像素差分）。读完你应该能回答：W + R > N 为什么不是「强一致保证」、协调者到底是谁、一个节点挂了数据怎么交还、向量时钟之后业界换成了什么、一个 10 亿 key 的 KV 集群要几台机器。

## 一句话结论速查

| # | 书中遗留问题 | ⭐ 最佳实践 | 不建议默认用 |
|---|---|---|---|
| 1 | CAP 的 P 画成「节点宕机」；CP 写成「拒绝所有写」 | 区分崩溃 / 分区 / 慢三种故障；分区时多数派照常读写，只有少数派被拒；按 key 的业务分级决定 CP 还是 AP | 把系统贴成 CP / AP 标签；银行例子一刀切 |
| 2 | 「W + R > N 强一致有保证」是必要不充分 | 法定人数 + 版本比较 + read repair；关键路径用 LWT / 共识 | 以为 W=R=2 就万事大吉 |
| 3 | N/W/R 没默认、一致性模型缺中间档 | RF=3、默认 LOCAL_QUORUM、关键路径 LWT、日志类 ONE；按请求类型分级 | 全部 ONE；全部 ALL |
| 4 | coordinator 三张图三种画法 | 任何节点都能当协调者；驱动随机挑一个、不合适就转发；客户端固定连一个 = 单点 | 把协调者画成独立组件 |
| 5 | 「异步复制」误导；跨 DC 放置没机制；DC 宕机只有两句 | 写永远发给全部副本，CL 只决定等几个；snitch + NetworkTopologyStrategy + LOCAL_QUORUM | 跨 DC 等 EACH_QUORUM |
| 6 | 「Dynamo 和 Cassandra 用向量时钟」是错的 | 时间戳 LWW 为主、关键路径 LWT、需要合并语义的业务用 CRDT / DVV（未核实）；时钟不准会丢写 | 默认向量时钟 + 客户端合并 |
| 7 | gossip「预设周期」没数字；「两个独立来源」没出处 | Φ 累积检测器（阈值 8）或 SWIM 间接探测；协调者不等全局判定，超时直接换节点 | 单一来源判死就从环上摘掉 |
| 8 | hinted handoff 只画失败不画交还 | hint 落盘 + 3 小时窗口 + 限流交还；过期交给 read repair / repair | 内存 hint、无限期保存 |
| 9 | 反熵「hash each key」措辞不准；read repair 缺席 | 叶子哈希 value；repair 是手动的、增量 + 偶尔全量；read repair 是主路径 | 只靠 Merkle 树 |
| 10 | 写路径没画 ACK 时机；compaction 缺席 | 显式选 commitlog_sync（默认 periodic 最多丢 10 s）；memtable 按堆 1/4 限、满了停写；后台 STCS 压实 | 以为写进内存就持久 |
| 11 | 读路径单个 bloom filter 画在磁盘；无多版本合并 | 每个 SSTable 一个 bloom filter（堆外内存、FPR 1%）；新→旧查、找到即停、按时间戳合并 | 以为 bloom filter 说「有」就一定有 |
| 12 | 「Automatic scaling」只有一句 | 加节点 = 流式搬 + 搬完才算成员；搬失败可续传；一致 bootstrap 遇副本不可用就失败 | 边搬边接读 |
| 13 | 安全 / 韧性整类缺失 | 节点间 + 客户端 TLS；推测读 + 重试预算；memtable 满 = 背压停写 | 内网裸奔；无限重试 |
| 14 | 零估算；选型没方法论 | 10 亿 key × 10 KB × RF 3 × 2 倍压实余量 ≈ 60 TB → 16 台 4 TB 节点（本文假设）；放得进内存用 Redis、要事务用关系库 | 直接背表 6-2 |

## 名词与缩写速查

| 术语 | 一句话解释 | 参考 |
|---|---|---|
| CAP 定理 | 分区时一致性和可用性只能保一个；C 的严格定义是线性一致 | [Gilbert & Lynch 2002](https://www.comp.nus.edu.sg/~gilbert/pubs/BrewersConjecture-SigAct.pdf) |
| N / W / R（读写法定人数） | N 份副本，写等 W 份确认、读等 R 份返回。**一词两义**：Raft 的 quorum 是多数派投票，这里的只是读写集合重叠 | [Dynamo §4.5](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) |
| 一致性级别（CL） | Cassandra 把 W/R 包成菜单：ONE / QUORUM / LOCAL_QUORUM / EACH_QUORUM / ANY | [Cassandra 架构页](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html) |
| Sloppy quorum | 副本挂了就跳过，用优先列表里下一个健康节点凑数 | [Dynamo §4.6](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) |
| Hinted handoff | 替挂掉的节点暂存数据，带「替谁存的」便签，回来再交还 | [Cassandra hints](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/hints.html) |
| Coordinator / 协调节点 | 接请求、扇出到副本、等够 W/R 个回应的节点；任何节点都能当 | [Dynamo §6.4](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) |
| Preference list / 副本优先列表 | 一个 key 的前 N 个健康节点，比 N 长、跳过不健康节点、跨 DC 分散 | [Dynamo §4.3](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) |
| Vector clock / 向量时钟 | 给每个版本挂一张「谁改过几次」的清单，判断谁先谁后还是打架 | [Dynamo §4.4](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) |
| 祖先 / 兄弟 | 向量钟能比出先后叫祖先；比不出叫兄弟（= 冲突，两份都留） | 同上 |
| LWW（Last-Write-Wins） | 时间戳新的盖旧的；Cassandra 默认，时钟不准会丢写 | [Cassandra 架构页](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html) |
| LWT（Lightweight Transaction） | Cassandra 的条件写，底层 Paxos，线性一致但慢 | [Cassandra CQL DML](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/dml.html) |
| Gossip protocol | 每秒随机挑一个同伴交换「我听说的所有节点状态」 | [Cassandra 架构页](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html) |
| Generation / version | gossip 状态的版本号：重启 generation 加一、version 每秒加一 | 同上 |
| Phi accrual 故障检测器 | 按历史延迟算「这么久没回有多不正常」，给分数定阈值（默认 8） | [cassandra.yaml](https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html) |
| SWIM / 间接探测 | ping 不通就请几个旁人代为 ping，都不通才算死 | [SWIM 2002](https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf) |
| Anti-entropy / 反熵 | 副本定期比对补齐；Cassandra 叫 repair，手动跑 | [Cassandra repair](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/repair.html) |
| Merkle tree / 哈希树 | 两两哈希建树，比根知同异，顺不同往下定位；叶子是 value 的哈希 | [RFC 9162 §2.1.1](https://www.rfc-editor.org/rfc/rfc9162.txt) |
| Read repair | 读时发现副本不一致顺手修好；Cassandra 4.0+ 默认阻塞式 | [Cassandra read repair](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/read_repair.html) |
| Speculative retry | 等太久就再发一份给别的副本，谁先回用谁（默认 99PERCENTILE） | [Cassandra CQL DDL](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/ddl.html) |
| SSTable | 按 key 排好序、写完不改的磁盘文件，允许同一 key 多条 | [igvita](https://www.igvita.com/2012/02/06/sstable-and-log-structured-storage-leveldb/) |
| Memtable（书叫 memory cache，误称） | 内存写缓冲，满了整张刷成 SSTable，不能淘汰 | [RocksDB MemTable](https://github.com/facebook/rocksdb/wiki/MemTable) |
| Commit log / WAL | 先顺序追加日志再改内存；ACK 时机由 commitlog_sync 决定 | [cassandra.yaml](https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html) |
| LSM-tree | 「内存 + 日志 → 刷成有序文件 → 后台合并」这套引擎的总称 | [Cassandra 存储引擎](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html) |
| Compaction / 压实 | 后台合并 SSTable，顺手清旧版本和删除标记（默认 STCS） | [Cassandra STCS](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/compaction/stcs.html) |
| Tombstone | 删除先写标记，超过 gc_grace_seconds（默认 10 天）才清 | [Cassandra CQL DDL](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/ddl.html) |
| Bloom filter | 「一定不在 / 可能在」；每个 SSTable 一个、堆外内存、假阳性率默认 1% | [Cassandra bloom filters](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/bloom_filters.html) |
| 读 / 写 / 空间放大 | 一次读碰几个文件 / 一次写写几次盘 / 数据占原值几倍 | [Cassandra 存储引擎](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html) |
| Snitch / NetworkTopologyStrategy | 把副本分散到不同机房 / 机架 | [Cassandra snitch](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/snitch.html) |

## 图示审查表

23 张图全部直接目视原图，再用 tesseract（psm 3 / psm 11）交叉验证；环上小标签目视全部可读。相邻图 6-2 vs 6-3、6-20 vs 6-21 用 `pdfimages` 抽原图做逐像素差分。图示审查为子代理目视 + OCR 交叉，需人工复核处以 `Q&A/.scratch/第6章-fragments.md` 阶段 1-A 为准。

| 图 | 页 | 读到的 | 问题 | 影响 |
|---|---|---|---|---|
| 表 6-1 | p.87 | 145→john、147→bob、160→Julia | 正文说「短 key 更好」没给理由 | — |
| 图 6-1 | p.90 | 三个两两相交圆（C / A / P），交集标 CA / CP / AP | **CA 区画得和 CP / AP 一样实**，正文却说 CA 现实不存在；也没标 Cassandra 落在哪 | → 问题 1，需人工复核（设计层面） |
| 图 6-2 | p.91 | 三气缸 n1 n2 n3，三条**无箭头**实线 | 看不出谁复制给谁；205 ppi 后期重绘 | — |
| 图 6-3 | p.92 | 与 6-2 逐像素相同，**仅 n3 多一个红叉**（差异 3127 px 全在 n3 区） | **图文矛盾**：红叉 = 节点崩溃，连线没断 = 没分区；正文说的是 partition | → 问题 1，需人工复核 |
| 图 6-4 | p.93 | 8 台服务器严格等距 45°，key0 落 s0–s1 之间，箭头→s1 | 教学理想化；**没有 vnode**，紧接着正文就讲 vnode；谁在走环没画 | — |
| 图 6-5 | p.94 | s1 s2 s3 填绿，6-4 的箭头被去掉 | 绿色无图例；无复制箭头；**三个副本画在同一个环上，没有任何 DC 标注**，正文却说放不同 DC | → 问题 5 |
| 图 6-6 | p.95 | coordinator 画成**环外独立方框**；实线↔s0、虚线↔s1 s2 | 实线是 s0，正文例子说「收到 s1 的 ACK」；无 W/R 标注；coordinator 当独立组件与「无单点」矛盾 | → 问题 2 / 4，需人工复核 |
| 图 6-7 | p.97 | server 1、server 2 各发 get 到 n1 n2，都返回 john | 「server」这里是应用服务器，图 6-9 的 Sx/Sy/Sz 却是存储节点——同一节两种 server | → 问题 6 |
| 图 6-8 | p.97 | 两个 server 并发 put 不同值到 n1 n2 | 正文说「称为 v1 和 v2」，**图上没有任何版本标签**；n1–n2 连着却不同步，没解释 | → 问题 6 |
| 图 6-9 | p.98 | 菱形 D1→D2→D3/D4→D5，①–⑤，(source: [4]) | 「write handled by Sx」的 Sx 是协调者；时钟存在哪、谁比较、怎么 reconcile 都没画 | → 问题 6 |
| 图 6-10 | p.100 | 4 台服务器每两点双向箭头（12 根） | 只有 4 台，看不出「低效」；没标 n(n−1) 消息数 | → 问题 7 |
| 图 6-11 | p.100 | 成员表 5 行（ID 0–4，member 2 红字 9908/11:58:02）；环上 **6 台** s0–s5；s0 向 s1 s3 传播 | **成员表缺 s5**；只有 s0 单方面判定，**没有「其他节点确认后回传」箭头**，与「两个独立来源」矛盾；心跳数字反推周期约 0.5 s，书没给 | → 问题 7，需人工复核 |
| 图 6-12 | p.101 | coordinator→s2 虚线 + 红叉；**s3 一根箭头都没有** | **图文矛盾**：正文说「s3 暂时处理读写、s2 回来后交还」，图上没有写 s3、没有交还、没有 hint / TTL。218 ppi 后期重绘 | → 问题 8，需人工复核 |
| 图 6-13 | p.102 | 两台 server 各 4 桶 [1,2,3][空,5,6][7,8 红,9][10,11,12] | **key 4 在整套 Merkle 图里都缺失**（第二桶顶格空白），正文说 key space 1–12；216 ppi 与 6-14/6-15 的 150 不同批 | → 问题 9，需人工复核 |
| 图 6-14 | p.102 | 每格 key→hash（8→1358 红） | 正文「hash each key」——哈希 key 只能发现「有没有 key」，发现不了「同 key 值不同」；Dynamo 原话是哈希 value | → 问题 9 |
| 图 6-15 | p.102 | 每桶一个哈希节点（8601 vs 7975 红） | 玩具数字，无法独立复算 | — |
| 图 6-16 | p.103 | 完整二叉树，红色路径根→右子树→桶 3→key 8 | 结构自洽（相同子树哈希相同）；没画「谁跟谁比、传多少字节」 | — |
| 图 6-17 | p.104 | Client→**n6（环上节点，标 coordinator）**→n0 n1 n2 蓝圆 | coordinator 在环上，**与 6-6 / 6-12 画法矛盾**；没画 key 落点（为什么副本是 n0–n2 不是 n7）；客户端固定连 n6 = 单点 | → 问题 4，需人工复核 |
| 图 6-18 | p.105 | node 内 8 个小框 + 两个「…」 | 列组件没画交互；「…」里没有 compaction、hint 存储、read repair | → 问题 10 |
| 图 6-19 | p.105 | Write 分叉：①commit log（DISK）②memory cache（MEMORY）→③flush→SSTables | 正文写 1→2→3，图画 ①② 并行；**没有「何时 ACK」**；SSTable 画了 6 个却没有 compaction；没有删除 | → 问题 10 |
| 图 6-20 | p.106 | Memory cache 命中直接返回 | DISK 区三个框没箭头，是干扰 | — |
| 图 6-21 | p.106 | ①memory cache→②**Bloom filter（画在 DISK 区，单个）**→③SSTables→④result→⑤return | bloom filter 实际每个 SSTable 一个、在内存；「SSTables return the result」没画多版本合并；无假阳性分支；无 read repair | → 问题 11，需人工复核 |
| 表 6-2 | p.108 | 10 行 Goal→Technique | **「HA writes → vector clocks」因果颠倒**（功臣是 sloppy quorum）；「permanent failures → Merkle tree」漏了 anti-entropy 和 read repair；**整张表没有存储引擎、没有 gossip、没有低延迟** | 需人工复核；正文作为「总结表别直接背」 |

![图 6-3：红叉打在 n3 节点上，三条连线一个像素没变——这是「节点崩了」，不是正文说的「网络分区」](../markdown/assets/p092-img01.png)

![图 6-12：coordinator 写 s2 失败（虚线 + 红叉），但正文说的「s3 暂时接管、s2 回来后交还」在图上一根箭头都没有](../markdown/assets/p101-img01.png)

![图 6-17：这里 coordinator 是环上的 n6，而图 6-6 / 6-12 把它画成环外独立方框——三张图三种画法](../markdown/assets/p104-img01.png)

## 问题 1：CAP 的「分区」被画成「节点宕机」，CP 被写成「拒绝所有写」

**书中在哪**：p.90–92，图 6-1（CAP 三角）、图 6-2（理想情况）、图 6-3（n3 宕机）；CP 的定义句在 p.92「we must block all write operations to n1 and n2」。

**问题是什么**：书讲 CAP 时有三处把概念换了。第一，图 6-3 用「n3 上打个红叉」表示分区，但红叉是节点崩溃，分区是**链路断了、两边都活着**；两者在 CAP 里完全是两回事——节点崩了可以重试别的节点，分区意味着有一部分客户端就是联系不上另一部分。第二，书说 CP 系统在分区时「必须拒绝 n1 和 n2 的所有写」，而真实的 CP 系统（Raft、ZooKeeper、Cassandra 的 LWT）是**多数派一侧照常读写，只有少数派被拒**；Cassandra 自己的 Guarantees 页把 C 定义成「every read receives the most recent write **or errors out**」——出错的是落在少数派上的那一小部分请求，不是全部。第三，银行例子被当成「极端要求一致、分区就报错」的典型，但银行内部大量用最终一致 + 事后对账，ATM 离线也允许小额取款；这个反例在 Brewer 2012 的文章里有讨论（本机不可达，未核实），正文不引。读者如果按书背「银行 = CP、KV = AP」，面试时一追问「ZooKeeper 挂了一台还能写吗」就答不上。

**图示审查**：图 6-2 与 6-3 逐像素差分（阈值 40）只有 3127 px 不同，全部在 n3 气缸区域，三条连线一个像素没变——所以这张图确实只画了「节点死」，没有画「网络断」。图 6-1 把 CA 区域画得和 CP / AP 一样实心，正文却说 CA 现实不存在，图上没有任何视觉区分，也没标 Dynamo / Cassandra 落在哪个区。

**名词先看懂**：CAP 定理——分区时一致性和可用性只能保一个，C 的严格定义是「线性一致」（Gilbert & Lynch：「Atomic, or linearizable, consistency」）；多数派——N 个节点里超过一半的那部分；PACELC——Abadi 对 CAP 的补充（没分区时还要在延迟和一致之间选），本机未核实。

**可选方案**（三类框架：解决 = 把三种故障分开处理；绕开 = 用机房内多数派躲开跨机房分区；消除 = 不跨机房）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 按故障类型分别处理 | 业界通用（主流） | 崩溃 → 跳过换节点；分区 → 多数派照常、少数派拒绝或降级；慢 → 推测读 / 超时换节点 | 要有故障检测和按 key 的业务分级 | 所有分布式存储 |
| 机房内多数派（LOCAL_QUORUM） | 业界通用（主流） | 只在本机房凑够 W / R，不等跨洋；跨机房靠异步复制补齐 | 机房间短暂不一致 | 多机房部署 |
| 单机房部署 | 业界通用（特定场景） | 没有跨机房链路就没有跨机房分区 | 机房级单点 | 数据量不大、可接受机房级故障 |
| 按 key 分级 CP / AP | 业界通用（特定场景） | 账户余额等 key 分区时报错，购物车等 key 继续写、事后合并 | 要维护 key 的业务等级 | 同一系统里混合业务 |
| 给系统贴 CP / AP 标签 | 不推荐 | 一句话说「某库是 CP」 | CAP 描述的是分区那一刻的选择，不是数据库的日常属性 | — |

**⭐ 最佳实践**：面试里讲 CAP，先说清三件事。一，「分区」是网络断不是节点死，节点死是可用性问题（换节点），分区才逼你在 C 和 A 之间选。二，选 C 不等于「拒绝所有写」，是「多数派一侧照常、少数派被拒」——所以 CP 系统在分区时仍然是可用的，只是对少数派客户端不可用。三，选 C 还是 A 不是系统级一刀切，而是按 key 的业务等级：余额、库存分区时报错，购物车、会话、日志分区时照写。跨机房部署用 LOCAL_QUORUM 把「跨洋分区」变成「机房内一致」，这是绕开 CAP 的最常用手段。本文说的「按 key 分级」「机房内多数派」都是业界通用做法，不是本文发明；具体的 key 分级清单是业务决定，不是标准。

**伪代码（最佳实践：按故障类型和 key 等级决定行为）**：

```text
function coordinator_put(key, value, class):      # class：key 的业务等级（本文假设分两级）
    replicas = preference_list(key)                 # 前 N 个健康节点（含跨机房）
    ok, err = write_quorum(replicas, W = quorum)    # 先按机房内多数派写
    if ok: return SUCCESS
    if err == NODE_DOWN:                            # 失败路径 1：节点崩，换下一个健康节点
        replicas = next_healthy(replicas, skip = err.node)
        return retry_write_quorum(replicas, W = quorum)
    if err == PARTITION:                            # 失败路径 2：分区，本机房凑不够多数派
        if class == CRITICAL: return ERROR_503      #   余额类：宁可报错
        local = healthy_nodes_in_local_dc(replicas) #   购物车类：本机房先写，带版本号
        if local.is_empty(): return ERROR_503       #   一台都写不进也只能报错
        write_quorum(local, W = 1, tag = "sloppy")  #   事后靠 read repair / 反熵合并
        return SUCCESS_WITH_VERSION
    return ERROR_TIMEOUT                            # 失败路径 3：慢节点拖超时，交给问题 13
```

**延伸阅读**：[Gilbert & Lynch 2002（NUS 自存档）](https://www.comp.nus.edu.sg/~gilbert/pubs/BrewersConjecture-SigAct.pdf)（C = 线性一致的原始定义）；[Cassandra Guarantees 页](https://cassandra.apache.org/doc/latest/cassandra/architecture/guarantees.html)（「every read receives the most recent write or errors out」与 LWT 的 Paxos 说明）；[Dynamo §2.3](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（「strong consistency and high data availability cannot be achieved simultaneously」）。

## 问题 2：「W + R > N 强一致有保证」是必要不充分

**书中在哪**：p.95–96，图 6-6；原话「If W + R > N, strong consistency is guaranteed because there must be at least one overlapping node that has the latest data」。

**问题是什么**：W + R > N 只保证读写两个集合**有交集**，不保证你读出来的就是新值。三个漏洞。一，交集里那台节点拿到过写，但读回来的是 R 份**可能不同的版本**，谁新谁旧得有人比——这正是下一节向量时钟 / 时间戳的活，书把两节切开讲了，读者不知道它们是一件事。二，sloppy quorum（p.101）下，写时的 W 个健康节点和读时的 R 个健康节点可以是不同机器，交集直接没了——Dynamo 自己只敢说「R + W > N yields a **quorum-like** system」，还提醒「low values of W and R can increase the risk of inconsistency」。三，写进去的那台恰好下线、补上来的是旧副本，也失效。所以生产的标配是「法定人数 + 版本比较 + read repair」三件套：读的时候发现某份副本旧了，顺手修好。Cassandra 4.0 之后 read repair 默认是阻塞式的，为的就是「两次法定人数读不会越读越旧」（原文「monotonic quorum reads」）。图 6-6 还有个小毛病：实线（计入 W 的那条）画的是 s0，正文例子却说「收到 s1 的 ACK」——两个例子都合法，但实 / 虚线没有图例。

**图示审查**：图 6-6 的 put(key1, val1) 从环外方框发到三台，实线到 s0、虚线到 s1 s2，没有标 W=1、没有标超时；读者看不出「等够 W 个就返回」这个核心，更看不出 R 份回应还要比版本。

**名词先看懂**：quorum-like——像法定人数但不是投票（Dynamo 原话）；read repair——读时发现副本不一致顺手修；sloppy quorum——副本挂了就用下一个健康节点凑数；LWT——Cassandra 用 Paxos 做的条件写，线性一致但「non-negligible performance cost, because Paxos is used」。

**可选方案**（三类框架：解决 = 补上版本比较和修复；绕开 = 读写走同一个协调者；消除 = 不靠副本法定人数做一致性来源）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 法定人数 + 版本比较 + read repair | 业界通用（主流） | 协调者收 R 份，按时间戳 / 向量钟挑最新，旧副本顺手修 | 读路径多一次写回；LWW 依赖时钟 | Cassandra / Dynamo 默认 |
| 读写粘同一协调者 | 业界通用（特定场景） | Dynamo：写协调者选「上次读里回得最快的那台」，「increasing the chances of getting read-your-writes」 | 只保证读自己写的，不保证读别人写的 | 会话类数据 |
| LWT / 共识 | 业界通用（特定场景） | 关键路径用 Paxos 条件写，其余仍走法定人数 | 慢（Paxos 轮次） | 计数器、库存、去重 |
| 强一致 key 交给共识存储 | 业界通用（特定场景） | etcd / ZooKeeper 存少量强一致 key，KV 只放可丢数据 | 多一套系统 | 配置、锁、元数据 |
| 单主复制 | 业界通用（主流） | 一个主接受写，从库只读 | 主挂要切、写不能水平扩 | 关系库、Redis |
| 以为 W=R=2 就「强一致」 | 不推荐 | 只看交集不看版本 | sloppy quorum、旧副本补位都会破 | — |

**⭐ 最佳实践**：把「W + R > N」当成**必要条件**而不是保证：它让读写有交集，剩下的交给三件事——版本比较（时间戳或向量钟）、read repair（顺手修旧副本）、关键路径 LWT（真正要线性一致的少数 key）。单机房默认 RF=3、读写都用 QUORUM（2/3）；需要「读自己写的」又不想要 LWT 的代价，用 Dynamo 的「写协调者 = 上次读最快的那台」。面试里被问「W+R>N 能保证强一致吗」，正确回答是「保证有交集，不保证读到的是最新，除非再加版本比较和 read repair」。本文的「RF=3、QUORUM」是 Cassandra / Dynamo 的常见配置，不是标准；业务上哪些 key 要 LWT 是业务决定。

**伪代码（最佳实践：法定人数读 + 版本比较 + read repair）**：

```text
function coordinator_get(key, R):
    replicas = healthy_replicas(key, count = R)
    responses = parallel_get(replicas, R, timeout = read_timeout)   # 默认 5000 ms（cassandra.yaml）
    if responses.count < R:                              # 失败路径 1：不够 R 份
        responses += speculative_get(extra_replica(key))  #   追加一份给别的副本（问题 13）
        if responses.count < R: return ERROR_TIMEOUT
    newest = pick_latest_by_timestamp(responses)        # Cassandra：LWW
    stale = responses.where(r -> r.version < newest.version)
    for r in stale: send_writeback(r.node, newest)       # read repair：顺手修旧副本
    if has_sibling(responses):                           # 失败路径 2：并发版本比不出先后
        return newest, siblings = sibling_versions       #   两份都交给客户端合并
    return newest
```

**延伸阅读**：[Dynamo §4.5](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（「quorum-like」「read repair… relieves the anti-entropy protocol」）；[Cassandra 架构页](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)（一致性级别菜单与 W + R > RF 的措辞）；[Cassandra read repair 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/read_repair.html)（阻塞式 read repair 与 monotonic quorum reads）。

## 问题 3：N / W / R 的默认值从哪来，一致性模型缺中间档

**书中在哪**：p.96「Usually N = 3, W = R = 2」四种配置、「Consistency models」小节；p.96 末「Dynamo and Cassandra adopt eventual consistency, which is our recommended consistency model」。

**问题是什么**：书给了四种配置（R=1/W=N、W=1/R=N、W+R>N、W+R≤N），没说默认选哪个、数字从哪来。查了原始来源：Dynamo §6 说「A typical value of N used by Dynamo's users is 3」，生产实例跑的是 (N, R, W) = (3, 2, 2)——书的「通常 N=3、W=R=2」是对的，但它只是「一个典型值」，不是「强一致保证」（见问题 2）。为什么是 2 不是 3？因为「the latency of a get (or put) operation is dictated by the slowest of the R (or W) replicas」，W=2 等 3 台里第 2 快的、一台慢不拖累，W=3 要等最慢的那台——这是尾延迟的算术，书没算（本文在最佳实践里补一个，标本文假设）。第二个缺口是一致性模型：书只给强 / 弱 / 最终三档，然后说「Dynamo 和 Cassandra 用最终一致，我们也推荐」。实际上两个系统都是**按请求可调**的：Cassandra 有 ONE / QUORUM / LOCAL_QUORUM / LWT 菜单，DynamoDB 默认最终一致但可选强一致读（「Eventually consistent reads are half the cost of strongly consistent reads」）。三档之间还缺了业界最常用的中间档——read-your-writes、会话一致、因果一致。§14 的第一条：**默认是什么**比清单重要。

**图示审查**：图 6-6 是本章唯一画出 W 的图，但 W=1 的例子（「收到 s1 的 ACK 就不再等 s0 s2」）恰好是最危险的配置——书没提 W=1 意味着「只要一台写成功就返回，另外两台可能还没有」。

**名词先看懂**：RF（replication factor，副本因子）= N；一致性级别（CL）——Cassandra 把 W/R 包成的菜单；read-your-writes——自己写的一定能读到；尾延迟——P99 这类「最慢的那 1%」；LOCAL_QUORUM——本机房多数派。

**可选方案**（三类框架：解决 = 按请求类型分级；绕开 = 会话粘性；消除 = 用共识存储把 N/W/R 藏掉）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 按请求类型分级 CL | 业界通用（主流） | 关键写 LWT / QUORUM，普通读写 LOCAL_QUORUM，日志 / 指标 ONE | 要给每类请求定等级 | Cassandra 用户的标准做法 |
| 全部 QUORUM | 业界通用（特定场景） | 读写都 2/3，一致性最好 | 尾延迟受最慢副本影响；跨机房慢 | 小集群、单机房 |
| 会话粘性 + 读写同协调者 | 业界通用（特定场景） | Dynamo：写协调者 = 上次读最快的那台 | 只保证读自己写的 | 会话、购物车 |
| 共识存储 / 单主 | 业界通用（特定场景） | etcd / ZooKeeper / 关系库，N/W/R 对客户端不可见 | 吞吐、运维 | 强一致 key 少 |
| 全部 ONE | 不推荐 | 最快 | 一台写成功就返回；副本挂了丢数据 | 仅可丢数据 |
| 全部 ALL | 不推荐 | 最一致 | 任何一台挂写就失败 | 几乎不用 |

**⭐ 最佳实践**：RF=3 是起点（能容忍 1 台宕机、2/3 多数派）；默认读写用 LOCAL_QUORUM（单机房就是 QUORUM），关键路径用 LWT，日志 / 指标 / 可丢数据用 ONE。为什么默认不是 ALL、也不是 ONE，用尾延迟算一下（本文假设：单副本往返中位数 0.5 ms，来自第一章同机房锚点；每台「慢」（10× = 5 ms）的概率 1%，各台独立）：W=3 要等最慢的，P(至少一台慢) ≈ 3%，尾延迟 5 ms；W=2 只要有两台快，P(至少两台慢) ≈ 0.03%——尾延迟从 3% 的请求变慢降到万分之三。所以 N=3/W=2 是「一台慢不拖累」的最低配，不是拍脑袋。面试里答「一致性模型」别只说三档，补一句「默认按请求分级：关键路径强一致、其他最终一致」。0.5 ms、1%、10× 都是本文假设，不是标准；RF=3 与 (3,2,2) 有 Dynamo 原文出处。

**伪代码（最佳实践：按请求类型选一致性级别，超时不静默降级）**：

```text
function kv_put(key, value, kind):                   # kind：请求类型（本文假设三类）
    cl = ONE          if kind == LOG                 # 日志 / 指标：一台成功即返回
    cl = LOCAL_QUORUM if kind == NORMAL              # 普通业务：机房内 2/3
    cl = LWT          if kind == CRITICAL            # 关键路径：Paxos 条件写
    if cl == LWT:
        ok = paxos_compare_and_set(key, expected, value)
        if not ok: return CONFLICT                   # 失败路径 1：条件不成立，别静默覆盖
        return SUCCESS
    try:
        return write_with_cl(key, value, cl, timeout = 2000ms)   # write_request_timeout 默认
    catch WriteTimeout:
        retry_once(key, value, cl)                   # 失败路径 2：同级别重试一次
        if still_timeout: return ERROR_503           #   不降级成 ONE，避免「成功但其实没写够」
```

**延伸阅读**：[Cassandra 架构页](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)（一致性级别定义与 W + R > RF）；[cassandra.yaml](https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html)（read / write_request_timeout 默认值）；[DynamoDB 读一致性](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)（默认最终一致、强一致读价格两倍）。

## 问题 4：coordinator 是谁，客户端怎么找到它

**书中在哪**：p.95「A coordinator acts as a proxy between the client and the nodes」；p.104「A coordinator is a node that acts as a proxy」；图 6-6 / 6-12（环外方框）vs 图 6-17（环上 n6）。

**问题是什么**：正文给的两个定义其实不一样——「acts as a proxy between the client and the nodes」像在说一个独立组件，「a node that acts as a proxy」又说它是普通节点；图上 6-6 / 6-12 画成环外方框（像单点），6-17 画成环上节点 n6。Dynamo 的答案很明确：「Any Dynamo node can act as a coordinator for a read request. Write requests on the other hand will be coordinated by a node in the key's current preference list」。也就是：客户端随机连一台，这台就是协调者；如果它不在这个 key 的优先列表里，读可以照常协调，写则转发给优先列表里的第一台。书没说这一点，也没说「客户端固定连 n6」就是单点——这和 p.104「no single point of failure」自相矛盾。还有一层与第五章的衔接：缓存客户端算错节点可以「顺延到下一个 vnode」（大不了 miss），**存储不能这样绕**——下一台没有这份数据，必须转发或重定向（Redis Cluster 的 MOVED / ASK 是同一种思路）。

**图示审查**：三张图三种画法：图 6-6 / 6-12 把 coordinator 画成环外的独立方框，图 6-17 画成环上普通节点 n6；图 6-17 还没画 key 落点——为什么副本是 n0 n1 n2 而不是紧挨 n6 的 n7，读者无法验证「顺时针前 N 个」。

**名词先看懂**：coordinator——接请求、扇出到副本、等够 W / R 个回应的节点；preference list——一个 key 的前 N 个健康节点；token map——谁负责哪段哈希空间的表，靠 gossip 同步（第五章「环视图」）；MOVED / ASK——Redis Cluster 的两种重定向（第五章）。

**可选方案**（三类框架：解决 = 驱动维护环视图、随机挑协调者、节点转发；绕开 = 前面放 LB；消除 = 客户端自己协调）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 随机挑节点 + 节点转发 | 业界通用（主流） | 驱动随机连一台，这台当协调者；写不在优先列表就转发 | 多一跳；驱动要处理「节点挂了换一台」 | Cassandra / Dynamo 默认 |
| 驱动维护环视图直连副本 | 业界通用（主流） | 驱动持 token map，直接找优先列表里的节点 | 视图过期 = 找错节点，要能重定向 | 延迟敏感、驱动成熟 |
| LB 前置 | 过渡方案 | 客户端只连 LB，LB 按随机转发 | LB 不按 key 路由时每笔都二次跳转；LB 自身要高可用 | 客户端很薄、不想维护环视图 |
| 客户端自己协调 | 业界通用（特定场景） | Dynamo §6.4「move the state machine to the client nodes」 | 驱动复杂；每客户端一份状态机 | 延迟极致、客户端可控 |
| 客户端固定连一个节点 | 不推荐 | 简单 | 那个节点就是单点，挂了全部失败 | — |

**⭐ 最佳实践**：统一口径——**任何节点都能当协调者**，别跟着图把它画成独立组件。客户端每次请求随机挑一个节点当联系点，节点发现自己是读请求就照常协调、是写请求且不在优先列表就转发给优先列表里第一个健康节点；联系点超时就换一台重试（问题 13）。想省掉那一跳，就让驱动维护 token map 直连副本，但要处理视图过期（第五章问题 5 的版本号推送）。面试里画架构图时，把 coordinator 画成环上一个普通节点加一个箭头标「任何节点均可」，比画个方框准确得多。本文的「随机挑一台」是 Cassandra 驱动的通行做法，具体策略（随机 / 按机架就近 / 按延迟）是实现细节，不是标准。

**伪代码（最佳实践：任意节点当协调者 + 写转发）**：

```text
function client_put(key, value):
    contact = random_alive_node()                   # 随机挑一台，避免单点
    resp = contact.put(key, value)                  # 失败路径 1：联系点不可达
    if resp == UNREACHABLE:
        contact = random_alive_node(exclude = contact)
        if contact == null: return ERROR_NO_NODE    #   一台都连不上，只能报错
        resp = contact.put(key, value)
    return resp

function node_put(key, value):                      # 跑在被连上的那台节点上
    plist = preference_list(key)                    # 前 N 个健康节点（gossip 给的环视图）
    if this not in plist:                           # 我不在优先列表：读可协调，写要转发
        return forward_put(plist.first_healthy(), key, value)
    return write_quorum(plist, W = LOCAL_QUORUM)    # 问题 3 的分级
```

**延伸阅读**：[Dynamo §6.4](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（「Any Dynamo node can act as a coordinator」与客户端协调方案）；[Cassandra 架构页](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)（协调者哈希 partition key、按策略复制）；[Redis Cluster 规范](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)（MOVED / ASK：存储不能像缓存那样绕开）。

## 问题 5：「异步复制」的误导、跨机房放置与机房宕机

**书中在哪**：p.94「data must be replicated asynchronously over N servers」与「replicas are placed in distinct data centers」；p.103「Handling data center outage」只有两句；表 6-2「cross-DC replication」；图 6-5。

**问题是什么**：第一，词用错了。书说复制是「异步」的，但紧接着 p.95 的 quorum 要等 W 台 ACK——这说明写请求是**同时推给 N 台、等够 W 台就返回**，不是「主写完再异步传」（那是 MySQL binlog 的模型）。两个词混用，读者会以为 W=N 也可能丢数据。Cassandra 文档一句说清：「Write operations are always sent to all replicas, regardless of consistency level. The consistency level simply controls how many responses the coordinator waits for」。第二，跨机房放置只有一句，没机制。Dynamo 的做法是「the preference list of a key is constructed such that the storage nodes are spread across multiple data centers」；Cassandra 靠 snitch 把机器分到「datacenters / racks」，再用 NetworkTopologyStrategy 按机房配副本数。第三，跨机房之后一致性级别必须机房感知：LOCAL_QUORUM 只在本机房凑多数派，EACH_QUORUM 每个机房都要凑——用错就每次写都等跨洋 RTT。第四，「机房宕机」一段只有两句，RF / 机房数 / 一致性级别这三者的三角书没画：RF=3 分放 3 个机房各一份，1 个机房挂 QUORUM（2/3）仍可用；2 个机房挂就只剩 1 份，QUORUM 不可用、ONE 可用——这时是报错还是降级读旧数据，是个要提前定的决策。

**图示审查**：图 6-5 把 s1 s2 s3 涂绿表示「key0 的三个副本」，但三台画在同一个环上，没有任何机房标注，也没有复制箭头——正文说「放不同机房」，图上看不出怎么放。

**名词先看懂**：snitch——告诉 Cassandra 每台机器在哪个机房、哪个机架；NetworkTopologyStrategy——按机房各配几份副本的复制策略；LOCAL_QUORUM / EACH_QUORUM——本机房多数派 / 每机房多数派；RTT——往返时延，跨机房几十到上百毫秒（第一章锚点）。

**可选方案**（三类框架：解决 = 机房感知放置 + 机房内多数派；绕开 = 跨机房异步多活；消除 = 单机房）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 机房感知放置 + LOCAL_QUORUM | 业界通用（主流） | 每机房放 RF 份（如 3 机房 × 3），本机房凑 2/3，跨机房异步补齐 | 机房间短暂不一致 | 多机房 |
| 跨机房异步多活 | 业界通用（特定场景） | 各机房独立写，事后合并（vector clock / LWW） | 冲突要解；读可能旧 | 全球部署、可接受延迟一致 |
| 单机房 | 业界通用（特定场景） | 不跨机房就没有跨机房问题 | 机房级单点 | 中小规模 |
| 跨机房 EACH_QUORUM 当默认 | 不推荐 | 最一致 | 每笔写等最远机房，尾延迟被跨洋 RTT 拖垮 | 仅极少数强一致 key |
| 以为「异步」= W=N 也丢数据 | 不推荐 | 词用错导致错误推论 | — | — |

**⭐ 最佳实践**：画架构图时把「复制」画成「协调者同时推给 N 台、等够 W 台返回」，别用「异步」一个词概括。多机房部署三件套：snitch 配机房 / 机架、NetworkTopologyStrategy 按机房配副本、默认 LOCAL_QUORUM。提前写下一个「机房宕机决策表」：1 机房挂 → 仍 LOCAL_QUORUM；2 机房挂（只剩 1 份）→ 关键 key 报错、可丢 key 降级 ONE。面试里被问「跨机房怎么保证一致」，先问「要多一致」——机房间通常接受最终一致，机房内才要强一致。本文「3 机房 × 3 副本」是举例，副本数按机房数和容错目标定，不是标准。

**伪代码（最佳实践：跨机房放副本 + 机房内多数派 + 机房宕机决策）**：

```text
function place_replicas(key, dc_config):            # dc_config 如 {DC1:3, DC2:3, DC3:3}
    plist = preference_list(key, skip_same_dc_until_each_has_one)   # 先每个机房一份
    return plist.first(RF)
function coordinator_put(key, value, dc_status):
    replicas = place_replicas(key)
    if dc_status.unreachable_dcs >= 2:               # 失败路径 1：只剩一个机房，凑不够 2/3
        if key.class == CRITICAL: return ERROR_503   #   关键 key 宁可报错
        return write_quorum(replicas.in_local_dc(), W = ONE, tag = "sloppy")  #   其余降级
    ok = write_quorum(replicas, W = LOCAL_QUORUM)    # 本机房 2/3，不等跨洋
    if not ok: return ERROR_TIMEOUT                  # 失败路径 2：本机房都不够，别去等远端
    async_replicate(replicas.in_remote_dcs(), key, value)   # 跨机房异步补齐（hint / 反熵接力）
    return SUCCESS
```

**延伸阅读**：[Dynamo §6.2](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（优先列表跨机房构造与「network latencies between datacenters affect the response time」）；[Cassandra snitch 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/snitch.html)（datacenters / racks 与「not have more than one replica on the same rack」）；[Cassandra CQL DDL](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/ddl.html)（NetworkTopologyStrategy 示例 `{'DC1':1,'DC2':3}`）。

## 问题 6：向量时钟之后——谁在用、谁换了、冲突到底怎么解

**书中在哪**：p.96 末「Dynamo and Cassandra adopt eventual consistency」；p.97–99 整节「Inconsistency resolution: versioning」；图 6-7 / 6-8 / 6-9；p.99 两条判定规则与「Amazon has not yet encountered this problem in production」。

**问题是什么**：这是 §14「原始来源自己后来换了什么」在本章最关键的一题，书错了四处。第一，**「Dynamo 和 Cassandra 都用最终一致 + 向量时钟」是错的**：Cassandra 2009 论文对比 Dynamo 之后明确说向量时钟「requires a read to be performed for managing the vector timestamps. This can be very limiting… high write throughput」，然后选了时间戳 LWW（「figure out the latest response based on timestamp」）；Cassandra 文档今天仍然写「Updates resolve according to the conflict resolution rule of last write wins」；DynamoDB 产品用条件写 + 可选强一致读。向量时钟在主流系统里基本只剩 Riak（ dotted version vector，本机未核实）。第二，书的祖先判定方向写反了：它说「X 是 Y 的祖先，如果 Y 的每个参与者计数 ≥ X」，漏了「X 不能有 Y 没有的参与者」——按书的规则，D([s0,1],[s1,1]) 会被误判成 D([s0,2]) 的祖先，实际两者是兄弟。正确写法：对 X 里的每个 (节点， 计数)，Y 里对应计数都要 ≥。第三，「Amazon 没遇到截断问题」引用没错（Dynamo 原话「threshold (say 10), the oldest pair is removed… has not surfaced in production」），但 Amazon 自己的访问模式不典型，而且 Dynamo 论文本身就说 session 服务用 LWW——冲突解法是**按服务选**的。第四，「冲突由客户端解决」只是三选一（业务合并 / LWW / CRDT），书没给默认。还有一词两义：图 6-7 / 6-8 的「server 1 / server 2」是应用服务器，图 6-9 的 Sx / Sy / Sz 却是协调节点。

**图示审查**：图 6-8 正文说「称为 v1 和 v2」，图上没有任何版本标签；n1–n2 实线相连却数据不同步，没解释（两个 put 由不同协调者处理、还没反熵）。图 6-9 五步与正文一致，但「write handled by Sx」的 Sx 是协调者，时钟存在哪、读时谁比较、怎么 reconcile 都没画。

**名词先看懂**：向量时钟——每个版本一张「(节点， 计数) 列表」；祖先 / 兄弟——比得出先后 / 比不出（冲突）；LWW——时间戳新的盖旧的，Cassandra 默认，依赖 NTP；LWT——Paxos 条件写；CRDT——天生可合并的数据结构（计数器相加、集合并），本机未核实；时钟偏移——第四章条目，LWW 的已知坑。

**可选方案**（三类框架：解决 = 换更小的时钟或限制时钟长度；绕开 = 用 LWW / LWT 跳过合并逻辑；消除 = 单主让并发写不存在）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 时间戳 LWW | 业界通用（主流） | 每次写带时间戳，协调者挑最大 | 时钟不准丢写；无语义合并 | Cassandra 默认；绝大多数 KV |
| LWT / Paxos 条件写 | 业界通用（特定场景） | 关键 key 用 CAS，避免并发版本 | 慢 | 计数器、库存 |
| 向量时钟 + 客户端合并 | 业界通用（特定场景） | 保留所有兄弟版本，业务合并（购物车） | 时钟变长要截断；客户端复杂；写要先读 | 业务能合并的数据（Dynamo 购物车） |
| Dotted version vector | 业界通用（特定场景） | 时钟长度只跟协调者数有关 | 本机未核实 Riak 文档 | Riak |
| CRDT 自动合并 | 业界通用（特定场景） | 计数器 / 集合 / 寄存器天生可合并 | 数据类型受限；本机未核实 | 协作编辑、计数 |
| 单主复制 | 业界通用（主流） | 一个主写，没有并发写 | 写不能水平扩 | 关系库、Redis |
| 所有数据默认向量时钟 | 不推荐 | 「最终一致」一套打天下 | 写放大、客户端复杂 | — |

**⭐ 最佳实践**：默认 LWW + 关键路径 LWT，并把 NTP 当作基础设施的一部分（Cassandra 原话「Cassandra's correctness does depend on these clocks」）。只有「业务能合并」的数据（购物车、协作）才上向量时钟或 CRDT，且写之前要读（Dynamo 的 vector clock 写要先读）。面试里如果被问「冲突怎么解」，先问「数据能不能合并」：能合并用向量时钟 / CRDT，不能就 LWW + LWT。写祖先判定时按「X 的每个参与者在 Y 里都 ≥ 且 X 没有 Y 缺的参与者」。本文「默认 LWW」是 Cassandra 的做法，不是标准；哪些 key 用 LWT 是业务决定。

**伪代码（最佳实践：正确的祖先判定 + 按策略 reconcile）**：

```text
function is_ancestor(X, Y):                          # X、Y 是向量时钟 {node: count}
    for (node, count) in X:                          # 正确方向：遍历 X 的每个参与者
        if Y[node] is missing: return false          # 失败路径 1：X 有 Y 没有的节点 → 兄弟
        if Y[node] < count: return false
    return true                                      # X 的每个计数都被 Y 盖住 → X 是祖先

function reconcile(versions, policy):
    latest = versions.where(v -> no_sibling(v, versions))
    if latest.count == 1: return latest.first        # 无冲突
    if policy == LWW:                                # 默认：时间戳最大的赢
        return versions.max_by(v -> v.timestamp)     #   注意：NTP 不准会丢写
    if policy == MERGE: return client_merge(versions) # 失败路径 2：客户端合并失败
    if merge_failed: return ERROR_CONFLICT           #   两份都返回，别静默丢
    return versions                                  # 把兄弟版本交给业务
```

**延伸阅读**：[Dynamo §4.4 与 §6](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（截断方案、「not surfaced in production」、按服务选 LWW / 业务合并）；[Cassandra LADIS 2009](http://www.cs.cornell.edu/Projects/ladis2009/papers/Lakshman-ladis2009.PDF)（为什么不用向量时钟）；[Cassandra 架构页](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)（LWW 与 NTP）；[DynamoDB 条件写](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)。

## 问题 7：gossip 判定——「预设周期」几次、「两个独立来源」怎么算、误报怎么办

**书中在哪**：p.99–100，图 6-10（all-to-all）、图 6-11（gossip）；原话「it requires at least two independent sources of information to mark a server down」「If the heartbeat has not increased for more than predefined periods, the member is considered as offline」。

**问题是什么**：第一，「至少两个独立来源」**不是 Dynamo 的说法**，Dynamo 的立场恰好相反：「a purely local notion of failure detection is entirely sufficient: node A may consider node B failed if node B does not respond to node A's messages (even if B is responsive to node C's messages)」，而且「Later it was determined that the explicit node join and leave methods obviates the need for a global view of failure state」。机制上最接近「两个独立来源」的是 SWIM 的间接探测——ping 不通就请几个成员代为 ping，但 SWIM 也没规定人数是 2。第二，「predefined periods」没数字；Cassandra 的 gossip 版本「increments roughly every second」，判定用 Φ 累积检测器、阈值 `phi_convict_threshold` 默认 8——不是数心跳漏了几次，而是算「这么久没回有多不正常」。图 6-11 的数字反推周期约 0.5 s，是画图者的选择。第三，图上只有「已判死」一态，没有「怀疑中」，没说误判（节点只是慢）和「复活后怎么回到环」——Cassandra 用 generation 计数防止旧状态覆盖新状态（节点重启 generation 加一，旧 gossip 消息自动被忽略）。第四，一词两义：书的「心跳计数器 + 预设周期」是简化模型，生产默认是 Φ 累积（Cassandra 2009 就是 accrual）。

**图示审查**：图 6-11 环上 6 台（s0–s5），成员表只有 5 行（ID 0–4），**s5 不在表里**；只有 s0 单方面判定后向外传播，没有「其他节点确认后回传」的箭头——与正文「两个独立来源」自相矛盾。图 6-10 只有 4 台，看不出「all-to-all 在服务器多时低效」。

**名词先看懂**：gossip——每秒随机挑一个同伴交换所有节点状态；generation / version——gossip 状态的版本号；Φ accrual 故障检测器——按历史延迟算不正常程度；SWIM 间接探测——请旁人代为 ping；误报——节点只是慢被判死；flapping——节点反复 up / down。

**可选方案**（三类框架：解决 = 换更准的检测器；绕开 = 数据面不等全局判定；消除 = 客户端超时重试）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| Φ 累积检测器 + generation | 业界通用（主流） | 按延迟分布算分数，阈值 8；重启 generation 加一 | 参数难解释；要历史窗口 | Cassandra |
| SWIM 间接探测 | 业界通用（主流） | ping 不通请 K 个成员代为 ping，代转 ack；「suspect → confirmed」两态 | 多一轮消息 | Consul / Serf 类系统 |
| 数据面不等 gossip | 业界通用（主流） | 协调者超时就换下一台健康节点（Dynamo 立场） | 读可能变 sloppy | Dynamo / Cassandra 写路径 |
| 客户端超时重试 | 业界通用（特定场景） | 客户端换节点重试 | 重试风暴；写可能落 sloppy | 客户端可控 |
| 单一来源判死就从环摘掉 | 不推荐 | 快 | 误判导致重平衡 / hint 泛滥 | — |

**⭐ 最佳实践**：把失败检测分两层。**数据面不等 gossip**：协调者等不到某台就在超时后换下一台健康节点，这是 Dynamo 和 Cassandra 的实际做法。**控制面用 Φ 累积或 SWIM**：保留「怀疑中 → 已确认」两态，用 generation 防旧状态，周期 1 s 为 Cassandra 默认。面试里别照图 6-11 讲「两次心跳没来就判死」，要说「判死有阈值、有怀疑态、有复活机制」。本文「1 s」「阈值 8」是 Cassandra 默认值，不是标准；多少秒算「长」取决于机房内 RTT，要实测。

**伪代码（最佳实践：怀疑 → 间接探测确认 → 带 generation 判定；复活自动恢复）**：

```text
function on_heartbeat_timeout(target):                 # 本地先怀疑，不直接判死
    state[target] = SUSPECT
    acks = indirect_probe(target, k = 3, via = random_members(3))   # SWIM：请旁人代为 ping
    if acks > 0:                                       # 有人能联系上 → 只是慢
        state[target] = ALIVE; phi[target].reset(); return
    if phi[target].score > phi_convict_threshold:      # 默认 8（Cassandra）
        gossip.mark_down(target, generation = known_generation[target])
function on_gossip(msg):                               # 失败路径：旧状态回来覆盖新状态
    if msg.generation < state[msg.node].generation: return   #   旧消息直接丢
    if msg.generation > state[msg.node].generation:          #   节点重启过 → 自动复活
        state[msg.node] = ALIVE; known_generation[msg.node] = msg.generation
    else: state[msg.node] = max_version(state[msg.node], msg)
```

**延伸阅读**：[Dynamo §4.8.3](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（「a purely local notion of failure detection is entirely sufficient」）；[Cassandra 架构页](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)（generation / version 与每秒 gossip）；[cassandra.yaml](https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html)（`phi_convict_threshold` 默认 8）；[SWIM 2002](https://www.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf)（间接探测）。

## 问题 8：hinted handoff 的生命周期——存哪、存多久、替身也挂了怎么办

**书中在哪**：p.101「Handling temporary failures」，图 6-12；原话「Since s2 is unavailable… reads and writes will be handled by s3 temporarily. When s2 comes back online, s3 will hand the data back to s2」。

**问题是什么**：书用两句话讲完 hinted handoff，图上只画了「写 s2 失败」。缺的四件事都能在原始来源里找到答案。一，**hint 存哪**：Dynamo 说「Nodes that receive hinted replicas will keep them in a separate local database that is scanned periodically」；Cassandra 存成平文件（「Hints are stored in flat files… LZ4Compressor」），每条含「目标节点、序列化的写、原始时间戳」，所以「hint application is idempotent and cannot overwrite a future mutation」。二，**存多久**：Dynamo 论文没给 TTL；Cassandra 的 `max_hint_window` 默认 3 h——超过 3 h 就不再为它生成新 hint。三，**替身 s3 也挂了**：Dynamo 承认「hinted replicas become unavailable before they can be returned to the original replica node. To handle this… anti-entropy」；Cassandra 说得更直白：「the destination replica will be permanently out of sync until either read-repair or full/incremental anti-entropy repair propagates the mutation」。四，**s2 长期不回**：hint 堆积——Cassandra 有 `max_hints_size_per_host` 上限（到了就不再生成）、交还限流 `hinted_handoff_throttle` 默认 1024 KiB/s 每线程、默认 2 个交还线程。另外写超时（默认 2 s）也会留 hint；sloppy quorum 下写进去的健康节点和之后读的健康节点可能不是同一批。本文算一笔账（本文假设）：某节点每秒承接 1000 次写、value 10 KB，宕机 3 h 的 hint ≈ 1000 × 10 KB × 10800 s ≈ 108 GB——这就是为什么必须有窗口和上限。

**图示审查**：图 6-12 的 s3 一根箭头都没有——既没有 coordinator→s3 的写，也没有 s3→s2 的交还，没有 hint 标签、没有 TTL。218 ppi 后期重绘，说明改过图，但改的只是「失败」部分，「handoff 本身」仍然没画。

**名词先看懂**：hint——「替谁存的」便签 + 那份数据；sloppy quorum——用下一个健康节点凑数；窗口（max_hint_window）——最多替它存多久；限流（throttle）——交还时别打爆刚恢复的节点；幂等——重复交还结果一样；read repair / repair——hint 兜不住时的兜底。

**可选方案**（三类框架：解决 = 把 hint 做扎实；绕开 = 过期交给读修复 / 反熵；消除 = 不做 hint）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| hint 落盘 + 窗口 + 限流 | 业界通用（主流） | 平文件 / 单独库，3 h 窗口，交还限流，节点恢复后流式交还 | 占磁盘；要定期扫描 | Cassandra / Dynamo |
| 过期交给 read repair / repair | 业界通用（主流） | hint 过期就不再管，由读修复和反熵接力 | 恢复慢；要跑 repair | 与上一行组合使用 |
| 读也走持 hint 的节点 | 业界通用（特定场景） | 读时优先查保存 hint 的替身，避免读到旧值 | 路由变复杂 | 读多写少 |
| 不做 hint，只靠 read repair + 反熵 | 业界通用（特定场景） | 省掉 hint 存储 | 短暂宕机后恢复慢 | 写少、能接受延迟 |
| 同步复制 W=N | 不推荐（作默认） | 没有「临时不一致」 | 任何一台挂写就失败 | — |

**⭐ 最佳实践**：hint 必须落盘、有窗口（Cassandra 默认 3 h）、交还限流，过期就明确交给 read repair 和 repair——三层接力是设计出来的，不是巧合。面试里讲 hinted handoff 要讲完整生命周期：写失败 → 替身落盘带便签 → 节点恢复后限流交还 → 交还成功才删 → 替身也挂或过期则靠反熵。别只说「s3 暂时处理」。本文「1000 写/s、10 KB、108 GB」是假设值，不是标准；3 h、1024 KiB/s、2 线程是 Cassandra 默认值。

**伪代码（最佳实践：协调者写失败留 hint，恢复后交还，过期交 repair）**：

```text
function coordinator_put(key, value):
    for replica in preference_list(key):              # 前 N 个健康节点
        resp = replica.put(key, value, timeout = 2000ms)
        if resp == TIMEOUT or resp == DOWN:           # 失败路径 1：这台写不进
            hint = Hint(target = replica, mutation = (key, value, ts = original_ts))
            if not hint_store.append(hint):           # 失败路径 2：hint 盘满
                if acked < W: return ERROR_503        #   凑不够 W 只能报错
        else: acked += 1
    return SUCCESS if acked >= W else ERROR_503
function on_node_recovered(node):                     # gossip 说它回来了
    for hint in hint_store.scan(target = node):
        if hint.age > max_hint_window:                # 失败路径 3：过期，不交了
            hint_store.delete(hint); repair_scheduler.mark_range(node.range); continue
        ok = stream_hint(node, hint, throttle = 1024KiB_per_s)   # 限流交还
        if ok: hint_store.delete(hint)               #   交还成功才删（幂等，带原时间戳）
```

**延伸阅读**：[Dynamo §4.6–4.7](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（hint 元数据、单独库、替身也会挂）；[Cassandra hints 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/hints.html)（平文件、3 h、写超时也留 hint、过期靠 repair）；[cassandra.yaml](https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html)（max_hint_window、throttle、max_hints_size_per_host 默认值）。

## 问题 9：反熵比什么、谁触发、多久一次——read repair 去哪了

**书中在哪**：p.101–103「Handling permanent failures」，图 6-13～6-16；p.102「hash each key in a bucket」、p.103「one million buckets per one billion keys」；表 6-2「permanent failures → Merkle tree」。

**问题是什么**：第一，措辞不准：书说「hash each key」，但哈希 key 只能发现「有没有这个 key」，发现不了「同一个 key 值不同」——而后者正是上一节向量时钟处理的冲突。Dynamo 原话是「leaves are hashes of the **values** of individual keys」。第二，「100 万桶 / 10 亿 key」不是 Dynamo 原话（全文无此句），是书自己的例子。第三，书只讲比较便宜，不讲**建树贵**：Dynamo 自己承认「many key ranges change when a node joins or leaves the system thereby requiring the tree(s) to be recalculated」，Cassandra 文档说 repair「can result in a lot of disk and network io, it's not run automatically… run by the operator via nodetool」。第四，谁触发、多久一次：Cassandra 是**手动** `nodetool repair`，增量修复是默认，但要偶尔跑全量；不跑的后果是 tombstone 过期（默认 10 天）后删除的数据复活。第五，**read repair 全章缺席**：读时发现副本旧了顺手修，是 Dynamo / Cassandra 修不一致的主路径（「relieves the anti-entropy protocol from having to do it」）。表 6-2 把「永久故障 → Merkle tree」，其实是「永久故障 → anti-entropy（Merkle 是省流量的手段）」，还漏了 read repair。本文算一下新组件的自身开销（§10，本文假设）：100 万叶子 × 20 B 哈希 × 2（内部节点）≈ 40 MB / 棵树，一个节点有几十个 vnode 就要几 GB 内存——这是「为什么 Dynamo 最后换固定分区、Cassandra 把修复拆成子区间」的直接原因。

**图示审查**：图 6-13～6-16 整套 Merkle 图里 **key 4 都缺失**（第二桶顶格空白），正文说 key space 是 1–12、4 桶应每桶 3 个；图 6-13 是 216 ppi、6-14 / 6-15 是 150 ppi，三步图不是同一批画的。图 6-16 结构自洽（相同子树哈希相同：6901 / 6773 / 7812 / 3545 两边一致），但没画「谁跟谁比、传多少字节」。

**名词先看懂**：anti-entropy / 反熵——副本定期比对补齐；Merkle 树——叶子是 value 的哈希，比根知同异；read repair——读时顺手修；repair——Cassandra 的反熵（full / incremental / sub-range）；tombstone——删除标记，gc_grace_seconds（默认 10 天）后回收。

**可选方案**（三类框架：解决 = 把反熵做成定期任务并省流量；绕开 = 读时顺手修；消除 = 让不一致不存在）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 增量 repair 为主 + 定期全量 | 业界通用（主流） | 比对 Merkle 树，只传不同叶子；增量只修上次之后的分区 | IO / 网络重；要人跑 | Cassandra 运维必备 |
| read repair | 业界通用（主流） | 读 R 份发现旧副本顺手修 | 读路径多一次写回；只修被读到的 key | 热数据 |
| sub-range repair | 业界通用（特定场景） | 把树拆小，只比某个区间 | 树多 | 大集群 |
| 同步复制 | 不推荐（作默认） | 没有不一致 | 可用性差 | — |
| CRDT | 业界通用（特定场景） | 冲突自动合并，不需要「修」 | 类型受限；本机未核实 | 协作 / 计数 |
| 只靠 Merkle 树、从不跑 repair | 不推荐 | 以为反熵自动发生 | 删除复活、数据丢失 | — |

**⭐ 最佳实践**：反熵是**三层接力**：hint（小时级，写路径）、read repair（读时）、repair（天级，手动、增量为主 + 偶尔全量）。Merkle 树比的是 value 不是 key；建树内存 = 叶子数 × 哈希大小 × 2，vnode 多的集群要把树拆成子区间。面试里讲完 Merkle 树，补一句「谁来触发」——Cassandra 是运维 `nodetool repair`，不跑就会删除复活。本文「40 MB / 棵」「20 B」是假设值，不是标准；10 天、手动 repair、增量默认是 Cassandra 文档原话。

**伪代码（最佳实践：按区间比树，只同步不同叶子，失败重排）**：

```text
function anti_entropy(range, peer):                   # 运维定时触发（如每天）
    mine = merkle_tree(range); theirs = peer.tree(range)
    if mine.root_hash == theirs.root_hash: return     # 一致，什么都不传
    diff_leaves = walk_diff(mine, theirs)             # 从根往下，只走不同的子树
    for leaf in diff_leaves:                          # 叶子 = 该 key 的 value 哈希
        if mine.leaf_hash(leaf) != peer.leaf_hash(leaf):
            sync_key(leaf.key, from = newer, to = older)   # 带原时间戳，幂等
    mark_repaired(range, now())                       # 增量修复：下次只看之后的
    if not ok: repair_scheduler.retry(range, backoff = 1h)   # 失败路径：对方不可达 → 重排
```

**延伸阅读**：[Dynamo §4.5 与 §4.7](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（叶子是 value 哈希、read repair、建树代价）；[Cassandra repair 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/repair.html)（手动、增量默认、偶尔全量）；[RFC 9162 §2.1.1](https://www.rfc-editor.org/rfc/rfc9162.txt)（Merkle Tree Hash 的标准定义）。

## 问题 10：写路径——什么时候 ACK、memtable 阈值多少、compaction 全章缺席

**书中在哪**：p.105–106「Write path」，图 6-18（节点职责）、图 6-19；正文「the proposed designs for write/read paths are primarily based on the architecture of Cassandra [8]」。

**问题是什么**：书的三步写路径（commit log → memory cache → flush 成 SSTable）方向对，但漏了三个决定性行为。第一，**什么时候给客户端回 ACK**：图 6-19 把 commit log（①）和 memory cache（②）画成并行分叉，正文写成 1→2→3，都没说「ACK 在哪一步之后」。Cassandra 的 `commitlog_sync` 三选一：`periodic`（默认，「writes may be acked immediately」，每 10000 ms 才 fsync，最多丢 10 s）、`group`（1000 ms 内攒一批）、`batch`（「Cassandra won't ack writes until the commit log has been flushed to disk」，每写都 fsync）——这是教科书级的持久性 vs 延迟取舍，Cassandra 2009 论文就写了「fast sync mode… potential of data loss on machine crash」，书一个字没提。第二，**「predefined threshold」是多少**：Cassandra 的 memtable 总内存默认各 2048 MiB（不设则堆的 1/4），`memtable_cleanup_threshold` 默认 0.11；到了上限「Cassandra will stop accepting writes until a flush completes」——这就是背压（第四章）。RocksDB 的 `write_buffer_size` 默认 64 MB。第三，**compaction 全章缺席**：SSTable 是不可变的、「Duplicate keys are fine」（igvita），所以同一个 key 的多个版本散在多个 SSTable，只增不减；Cassandra 文档说「Compaction is a necessary background activity… Every write of data in Cassandra is re-written multiple times, known as write amplification」。书的 API 没有 delete，但 put 同一个 key 就是覆盖，旧版本谁来清？答案就是 compaction（默认 STCS，攒够 4 个同尺寸 SSTable 触发）。第四，**「Memory cache」是误称**：它是 memtable——写缓冲，满了只能刷盘，不可淘汰。

**图示审查**：图 6-19 没有 ACK 箭头、没有失败路径（盘满、flush 失败）、SSTable 画了 6 个却没有 compaction 把它们合并；图 6-18 列了 8 个组件没画交互，「…」里没有 compaction、hint 存储、read repair。

**名词先看懂**：commit log / WAL——先顺序追加日志再改内存；commitlog_sync——什么时候 fsync（决定丢几秒）；memtable——内存写缓冲（书叫 memory cache）；flush——memtable 整张刷成 SSTable；LSM-tree——这套引擎的总称；compaction——后台合并 SSTable、清旧版本和 tombstone（STCS / LCS / TWCS）；写放大 / 空间放大——一次写写几次盘 / 占原值几倍；背压——满了停写。

**可选方案**（三类框架：解决 = 显式选 fsync 策略 + 按内存定阈值 + 后台 compaction；绕开 = 背压 / 换 B+ 树；消除 = 纯内存 / append-only）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 显式 fsync 策略 + 阈值 + STCS | 业界通用（主流） | 按丢数据容忍度选 periodic / batch；memtable 按堆比例；STCS 起步 | 写放大；STCS 空间放大 | Cassandra / RocksDB 默认 |
| Leveled compaction | 业界通用（特定场景） | 读放大低、空间放大低 | 写放大更高 | 读多写少 |
| 背压（满了停写） | 业界通用（主流） | memtable 超限拒绝写直到 flush 完成 | 客户端看到错误 / 排队 | 所有 LSM 引擎 |
| B+ 树（关系库） | 业界通用（主流） | 原地更新，无 compaction | 写放大换成读放大 / 随机写 | MySQL / PG |
| 纯内存 + 快照 | 业界通用（主流） | 没有 LSM | 放不进内存就没戏 | Redis |
| 以为写进内存就持久 | 不推荐 | 跳过 commit log | 掉电全丢 | — |

**⭐ 最佳实践**：写路径三问——ACK 在 fsync 之后还是 memtable 之后（默认 periodic 最多丢 10 s，金融类用 batch）；memtable 多大（按堆的 1/4 起步，RocksDB 64 MB，满了停写不是淘汰）；compaction 选哪个（STCS 起步，读放大大再换 LCS）。面试里画写路径，在 commit log 旁边标「fsync 策略」、在 SSTable 旁边标「后台 compaction」，比书的三步图完整。本文「按堆 1/4」是 Cassandra 默认策略，不是标准；10 s、1000 ms、2048 MiB、0.11、64 MB、4 个 SSTable 都是文档默认值。

**伪代码（最佳实践：commit log 先落、ACK 看 fsync 策略、memtable 满停写、后台压实）**：

```text
function local_put(key, value):
    entry = commit_log.append(key, value, ts = now())   # 顺序追加
    if not entry.ok: return ERROR_DISK_FULL              # 失败路径 1：日志写失败，拒绝写
    if commitlog_sync == BATCH: fsync(commit_log)        # 每写 fsync，ACK 前已持久
    elif commitlog_sync == PERIODIC and last_fsync.age > 10000ms: fsync_async()
    if memtable.total_bytes > memtable_limit:            # 失败路径 2：memtable 满 → 背压
        block_until_flush_completes()                    #   停写，不是淘汰
    memtable.insert(key, value, ts)                      # 不可变版本（旧版本留着给 compaction）
    trigger_compaction_if(similar_sstables >= 4)         # STCS：合并时清旧版本与 tombstone
    return SUCCESS                                       # ACK：periodic 模式下此刻可能还没 fsync
```

**延伸阅读**：[cassandra.yaml](https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html)（commitlog_sync 三档、memtable 上限与「stop accepting writes」）；[Cassandra 存储引擎页](https://cassandra.apache.org/doc/latest/cassandra/architecture/storage-engine.html)（WAL / memtable / SSTable 与写放大）；[RocksDB MemTable](https://github.com/facebook/rocksdb/wiki/MemTable)（64 MB 默认、满了不可变）；[Cassandra LADIS 2009](http://www.cs.cornell.edu/Projects/ladis2009/papers/Lakshman-ladis2009.PDF)（fast sync 的丢数据风险）。

## 问题 11：读路径——多个 SSTable 多版本怎么合并、bloom filter 放哪多大

**书中在哪**：p.106–107「Read path」，图 6-20（命中内存）、图 6-21（走磁盘）；原话「The bloom filter is used to figure out which SSTables might contain the key」「SSTables return the result of the data set」。

**问题是什么**：第一，图 6-21 把「Bloom filter」画成 DISK 区**一个单独的框**——实际是**每个 SSTable 一个**，而且通常在内存：Cassandra 2009 论文说 bloom filter「stored in each data file and also kept in memory」，文档今天仍写「Bloom filters are stored in RAM, but are stored offheap」。画在磁盘上会让人以为每次读要先读盘查过滤器。第二，正文说「might contain」承认了假阳性，但没给假阳性率怎么定、内存多大、假阳性之后怎么办。Cassandra 默认 `bloom_filter_fp_chance` 0.01（Leveled 压实是 0.1），文档提醒「0.01 will require about three times as much memory as… 0.1」；本文按公式估（本文假设，≈ 1.44 × log₂(1/p) ≈ 10 bit/key）：10 亿 key 约 1.2 GB / 副本。假阳性之后只是白读一次 SSTable，不漏判。第三，「SSTables return the result」把最关键的一步省了：同一个 key 在多个 SSTable 有多个版本（本章自己设计的「不可变版本」+ igvita 说的「Duplicate keys are fine」），读出来要按新→旧找、按时间戳合并，或者返回冲突让客户端 reconcile（p.96 说过的）——读路径和版本那一节**没接上**。第四，read repair 没出现（见问题 9），也没有缓存层（row cache），「memory cache」一旦被理解成缓存就更乱。

**图示审查**：图 6-20 的 DISK 区画着 Result data / SSTables / Bloom filter 三个没箭头的框，是干扰；图 6-21 的 bloom filter 在 DISK 区、单个，没有假阳性分支、没有多版本合并、没有 read repair。

**名词先看懂**：bloom filter——「一定不在 / 可能在」，可能误判有、绝不漏判；假阳性率（FPR）——说「有」其实没有的概率；读放大——一次逻辑读要碰几个 SSTable；read repair；speculative retry——等太久再发一份给别的副本。

**可选方案**（三类框架：解决 = 把读路径补完整；绕开 = 缓存挡在前面 / 推测读；消除 = compaction 把多版本合成一个）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 每 SSTable 一个 bloom + 新→旧查 + 版本合并 | 业界通用（主流） | memtable 命中即返；否则按新→旧查 bloom、找到即停、按时间戳合并 | 假阳性白读一次；SSTable 多了读放大 | Cassandra / RocksDB 默认 |
| read repair | 业界通用（主流） | 多副本读时发现旧副本顺手修 | 读路径多一次写回 | 与法定人数读搭配 |
| 推测读（speculative retry） | 业界通用（主流） | 99 分位还没回就再发一份给别的副本 | 多一倍读请求 | 尾延迟敏感 |
| row cache | 业界通用（特定场景） | 热行缓存挡在 memtable 前面 | 一致性要自己保证 | 读多写少 |
| compaction 合成单版本 | 业界通用（主流） | 合并后读只查一处 | 写放大 | 所有 LSM 引擎 |
| 以为 bloom 说「有」就一定有 | 不推荐 | 跳过实际读取 | 假阳性会返回空 | — |

**⭐ 最佳实践**：读路径画五步就够，但每步要带一个「失败 / 边界」：memtable 未命中 → 每个 SSTable 查 bloom（内存）→ 假阳性就白读一次 → 多版本按时间戳合并 → 发现旧副本 read repair → 等太久推测读。面试里别把 bloom filter 画在磁盘、别画成一个。本文「1.2 GB / 副本」「10 bit/key」是按公式估的假设值，不是标准；0.01 / 0.1、堆外内存、99PERCENTILE 是 Cassandra 文档默认值。

**伪代码（最佳实践：新→旧查、版本合并、read repair、推测读）**：

```text
function local_get(key, deadline):
    if memtable.has(key): return memtable.get(key)        # 命中内存直接返回
    versions = []
    for sst in sstables.newest_to_oldest():              # 新 → 旧
        if not sst.bloom.may_contain(key): continue       # 一定不在：跳过（内存里查）
        v = sst.read(key)                                 # 假阳性：这里会读空，白读一次
        if v != null: versions.append(v)
    if versions.is_empty(): return NOT_FOUND              # 失败路径 1：真没有
    result = versions.max_by(v -> v.timestamp)            # 多版本合并（问题 6 的策略）
    if now() > deadline - speculative_window:             # 失败路径 2：快超时了还没齐
        fire_speculative_read(extra_replica(key))          #   再发一份给别的副本
    return result
```

**延伸阅读**：[Cassandra bloom filters 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/bloom_filters.html)（每文件一个、堆外内存、FPR 默认与内存关系）；[Cassandra LADIS 2009](http://www.cs.cornell.edu/Projects/ladis2009/papers/Lakshman-ladis2009.PDF)（「newest to oldest」、bloom 在内存）；[Redis Bloom filter 文档](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/)（false positive 概率可配）；[Cassandra CQL DDL](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/ddl.html)（speculative_retry 默认 99PERCENTILE）。

## 问题 12：「Automatic scaling」只有一句——新节点怎么搬数据、搬的过程中读写怎么办

**书中在哪**：p.88 需求「Automatic scaling: the addition/deletion of servers should be automatic based on traffic」；p.93 只重复了一句「servers could be added and removed automatically depending on the load」；图 6-17；p.104「adding and moving nodes can be automatic」。

**问题是什么**：书把「自动伸缩」列为需求，正文却只有两句话。存储（不是缓存）加节点必须把属于它的 key 从邻居搬过来，这里有四个没答的问题。一，**搬多久**：Dynamo 随机 token 下「the bootstrapping has taken almost a day to complete」（第五章已抓）；Cassandra 的新节点「will pick current replicas of the token ranges… to stream data from… By default it will stream from the primary replica of each token range in order to guarantee data in the new node will be consistent with the current state」。二，**搬的期间这个节点算不算在环上、读该不该找它**：Cassandra 有 joining 状态，搬完才 normal；一致 bootstrap「In the case of any unavailable replica, the consistent bootstrap process will fail」。三，**搬失败怎么办**：Cassandra 2.2+ 可以续传（原文「if the bootstrap process fails, it's possible to resume」）。四，**谁来决定「该加了」**——负载阈值？磁盘水位？书里完全没有，「automatic」的触发条件是空的。这一题与第五章问题 2（vnode 代价）、问题 7（怎么搬）重叠，本章只写**增量**：缓存可以 lazy（miss 回源），存储必须 eager；以及「一致 bootstrap 遇副本不可用就失败」这个生产细节。

**图示审查**：图 6-17 只画了稳态的 8 节点环，没有 joining 状态、没有数据流箭头、没有「谁触发」；读者看完不知道加一台机器要做什么。

**名词先看懂**：bootstrap——新节点加入时拉数据的过程；streaming——按区间从副本流式传数据；joining——搬数据中的节点状态；token——节点在环上的位置（第五章）；惰性 vs 主动迁移——第五章条目（缓存不搬 / 存储必须搬）。

**可选方案**（三类框架：解决 = 流式搬 + 搬完才算成员；绕开 = 搬迁期读写继续打旧节点；消除 = 固定分区 / 托管）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 流式分批搬 + 搬完进环 | 业界通用（主流） | 新节点标 joining，从副本按区间流式拉，可续传，搬完才 normal | 大集群搬一天 | Cassandra / Dynamo |
| 搬迁期读写打旧节点 | 业界通用（主流） | joining 节点不接读，客户端无感 | 旧节点多扛一段时间 | 与上一行组合 |
| 固定分区 + 槽迁移 | 业界通用（主流） | 按槽搬，元数据 O(槽) | 槽数固定 | Redis Cluster / Dynamo Strategy 3 |
| 托管自动分裂 | 业界通用（特定场景） | 服务自动拆分区，用户不管 | 成本、锁定 | DynamoDB 类 |
| 边搬边接读 | 不推荐 | 快 | 读到半截数据 | — |

**⭐ 最佳实践**：面试里被问「怎么扩容」，分三句话：**搬什么**（新 token 负责的区间，从副本流式拉）、**搬的时候能不能读**（joining 不接读，读写继续打旧节点）、**搬失败怎么办**（续传；一致 bootstrap 遇副本不可用就失败，这是保证不丢数据的代价）。「自动」的触发条件要自己补：按磁盘水位或 P99 延迟阈值，而不是「看流量」。本文「磁盘水位 70%」之类阈值是假设值，不是标准；「almost a day」「consistent bootstrap will fail」「possible to resume」是原文。

**伪代码（最佳实践：joining → 流式搬 → 校验 → normal，失败续传）**：

```text
function bootstrap(new_node, cluster):
    tokens = allocate_tokens(cluster)                   # 确定性分配（第五章）
    gossip.announce(new_node, state = JOINING)          # 搬完之前不接读
    for range in ranges_of(tokens):
        source = primary_replica(range)
        if source.is_down:                              # 失败路径 1：一致 bootstrap 要求副本都在
            return FAIL_AND_RESUME_LATER(range)         #   不降级，宁可不加入
        ok = stream(range, from = source, throttle = 磁盘水位可承受)
        if not ok: resume_from_checkpoint(range)        # 失败路径 2：断了续传
        if not merkle_verify(range): repair(range)      # 校验不一致就修
    gossip.announce(new_node, state = NORMAL)           # 全部搬完才对外服务
```

**延伸阅读**：[Dynamo §6.2](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（随机 token 下 bootstrap「almost a day」与换固定分区的原因）；[Cassandra topo changes 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/topo_changes.html)（bootstrap、流式来源、一致 bootstrap 失败、续传）；第五章问题 7（缓存不搬 / 存储必须搬的分界）。

## 问题 13：全书性缺失——去中心化 KV 的安全边界与调用韧性

**书中在哪**：全书性缺失主题（§11），落点在图 6-17 的每根箭头（Client→n6→副本、副本→副本）和图 6-6 / 6-12 的 put→ACK；p.104「There is no single point of failure as every node has the same set of responsibilities」。

**问题是什么**：本章设计的是一个无 LB、无代理的去中心化存储——客户端驱动直连节点、节点之间 gossip 互信、替身节点替别人存数据再交还、副本之间互相比 Merkle 树同步。每根箭头都隐含两个前提：**对方是可信的**、**对方会在合理时间内回**。安全上，书一个字没提：一个被攻破的节点可以在「交还」或「反熵」时注入数据——Merkle 比较只能发现两边不一样，不能判断谁对；gossip 消息没有签名，伪造「某节点已下线」就能让它被摘掉。Cassandra 提供 client-to-node 和 node-to-node 两层 TLS，Consul 的 gossip 池有专门加密 key——这些都是默认配置里要手动开的。另外 key 用户可控时的 hash-flooding 第五章 GLOSSARY 已收，跨章引用即可。韧性上，书也没提：协调者等 W 个 ACK 要等多久（Cassandra `read_request_timeout` 5000 ms、`write_request_timeout` 2000 ms）、等不够怎么办（Dynamo 的读状态机是「if too few replies were received within a given time bound, fail the request」，Cassandra 的做法是推测读——「may issue a redundant read request to an extra replica if the original replicas have not responded within a specified time window」，默认 99PERCENTILE）、驱动重试会不会放大负载（第四章限流章）、慢节点（Cassandra 的动态 snitch「monitors read latencies to avoid reading from hosts that have slowed down」）、memtable 满了要背压（问题 10）、节点反复 up / down 让 hint 反复生成又交还（问题 8 的窗口就是为它设的）。第一章已覆盖通用安全 / 韧性，本题只写「去中心化 KV」这个特殊形态。

**图示审查**：图 6-17 的每根箭头都没画超时、重试、认证；图 6-6 / 6-12 的 put→ACK 没有「等不到」的分支；图 6-11 的 gossip 消息没有签名 / 版本。

**名词先看懂**：mTLS——双向 TLS，节点之间互相验证证书；推测读（speculative retry）；重试预算——客户端最多重试几次，防止重试风暴；背压——下游满了把「慢」传回上游（第四章）；flapping——节点反复 up / down；hash-flooding——构造哈希碰撞把请求挤到一个节点（第五章）。

**可选方案**（三类框架，安全一行、韧性一行：解决 = 把边界做出来；绕开 = 网络隔离 / 换节点避开慢的；消除 = 交给托管 / 共识存储）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 节点间 + 客户端 TLS、gossip 签名 | 业界通用（主流） | client-to-node / node-to-node 加密；gossip 带 generation 防伪造旧状态 | 证书运维、延迟略增 | 所有生产集群 |
| 私网隔离 + 安全组 | 过渡方案 | 不加密但不可达 | 内网被攻破即裸奔 | 小团队、单机房 |
| 托管服务 | 业界通用（主流） | 网络边界交给云厂商 | 成本、锁定 | 不想运维安全 |
| 推测读 + 重试上限 | 业界通用（主流） | 超时前追加一份；客户端最多重试 1–2 次 | 多一份读请求；重试要退避 | 尾延迟敏感 |
| 动态 snitch / 换协调者 | 业界通用（特定场景） | 按历史延迟避开慢节点 | 要收集延迟指标 | 多机房、异构机器 |
| 共识存储 | 业界通用（特定场景） | etcd / ZooKeeper 自带超时语义，客户端不算 | 吞吐 | 强一致 key |

**⭐ 最佳实践**：去中心化存储的安全边界画三条线：客户端到节点（TLS + 认证）、节点到节点（mTLS）、gossip 消息（generation / 版本号防伪造）。韧性上给「等 W 个 ACK」配三个数：超时（写 2 s、读 5 s 是 Cassandra 默认）、推测窗口（99 分位）、重试上限（本文假设 1 次，且必须退避）。面试里画完图 6-17，主动说一句「这里每根箭头我都要加超时和认证」，比等考官问强。本文「重试 1 次」是假设值，不是标准；TLS 两层、超时默认值、99PERCENTILE 是 Cassandra 文档原话。

**伪代码（最佳实践：客户端重试有上限、协调者推测读、节点验证 gossip）**：

```text
function client_put_with_retry(key, value, budget = 1):
    try: return contact.put(key, value, timeout = 2000ms, tls = on)
    catch Timeout or Unreachable:
        if budget == 0: return ERROR_503              # 失败路径 1：重试用完，别再放大负载
        sleep(backoff_jitter())                       #   退避 + 抖动（第一章韧性）
        return client_put_with_retry(key, value, budget - 1, contact = another_node())
function on_gossip(msg):
    if not tls_verified(msg.peer): return DROP        # 失败路径 2：来源不可信
    if msg.generation < state[msg.node].generation: return DROP   # 伪造旧状态（问题 7）
    apply(msg)
```

**延伸阅读**：[Cassandra security 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/security.html)（client-to-node / node-to-node TLS）；[cassandra.yaml](https://cassandra.apache.org/doc/latest/cassandra/managing/configuration/cass_yaml_file.html)（read / write_request_timeout 默认值）；[Consul gossip 页](https://developer.hashicorp.com/consul/docs/architecture/gossip)（gossip 加密 key）；[Crosby & Wallach 2003](https://www.usenix.org/legacy/events/sec03/tech/full_papers/crosby/crosby.pdf)（hash-flooding，第五章已收）。

## 问题 14：本章零估算——新组件自身开销，以及这类存储在选型树上的位置

**书中在哪**：p.87–88 需求（「less than 10 KB」「big data」「automatic scaling」）、p.96（N=3、W=R=2）、p.103（100 万桶 / 10 亿 key）、图 6-17（8 节点环）、表 6-2；p.87 第一段「such as Amazon dynamo [1], Memcached [2], Redis [3]」。

**问题是什么**：本章一个估算都没做。全章的数字只有「< 10 KB」（Dynamo 原文其实是「usually less than 1 MB」）、「N=3 / W=R=2」、「8 台服务器」、「100 万桶 / 10 亿 key」，没有一个反推到「几台机器」。§10 第 6 条要求本章引入的每个新组件都算自身开销：bloom filter、Merkle 树、hint、W=2 与 W=3 的尾延迟——下面在「最佳实践」里补上，全部标本文假设。第二个缺口是选型：书第一段点名 DynamoDB / memcached / Redis，整章设计的却是 Cassandra / Dynamo 式的**磁盘 LSM + 环形多副本**存储——memcached 无持久化、Redis 单主内存、DynamoDB 托管分区，三种东西完全不同。本题只补「Dynamo 式存储在选型树上的位置」：**数据量超内存 + 写多读少 + 可接受最终一致**时选它；需要 ad-hoc 查询、强一致事务、放得进内存时不该选。

**图示审查**：图 6-17 的 8 节点环是教学规模，没有任何数据量 / QPS 标注；表 6-2 是技术清单，不是选型表（没有「什么时候不用」一行）。

**名词先看懂**：RF / N；bloom filter 假阳性率；Merkle 树；hint 窗口；尾延迟；写放大 / 空间放大；选型三问（第一章：数据量、一致性、查询模式）。

**可选方案**（三类框架：解决 = 建一张每组件开销表反推机器数；绕开 = 小规模压测拿真实数字再外推；消除 = 换存储类型让问题不存在）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 每组件开销表 → 机器数 | 业界通用（主流） | 存储 × RF × 压实余量 ÷ 单盘；内存按 bloom + memtable + Merkle 加 | 假设要标清 | 设计面试 |
| 小规模压测外推 | 业界通用（主流） | 10 台压出单机写放大 / 读放大，再外推 | 要有环境 | 上线前 |
| 自建 Cassandra / ScyllaDB | 业界通用（特定场景） | 有运维能力、数据量大 | 要跑 repair、管 compaction | 大规模、最终一致 |
| 托管 DynamoDB | 业界通用（主流） | 不自己算、不自己修 | 成本、锁定 | 不想运维 |
| 放得进内存 → Redis；要事务 → 关系库 | 业界通用（主流） | 消除整个问题域 | 不满足时别硬上 | 中小规模 |
| 直接背表 6-2 | 不推荐 | 技术清单当选型 | 因果颠倒、缺存储引擎 | — |

**⭐ 最佳实践**：先算再选。口径 1000 进制（DynamoDB 文档用 1024，差异 < 3%）。**本文假设**：10 亿 key × 10 KB、RF 3、compaction 空间放大 2×、单机数据盘 4 TB、bloom 1%、hint 窗口 3 h。推算：(a) 存储 10 TB / 副本 → × 3 = 30 TB → × 2 余量 = 60 TB → ÷ 4 TB ≈ **16 台**（裸容量 8 台是下限，图 6-17 的 8 节点环「刚好是教学规模」）；(b) bloom ≈ 10 bit/key → 1.2 GB / 副本，Merkle 100 万叶 × 20 B × 2 ≈ 40 MB / 棵，hint 3 h × 1000 写/s × 10 KB ≈ 108 GB / 节点；(c) 写 / 读路径的磁盘操作和尾延迟见问题 3 / 10 / 11。算完反推架构：16 台每台约 6K 读/s，瓶颈在磁盘随机读和 repair 的 IO，不在 CPU。选型上：放不进内存、写多读少、能接受最终一致 → Dynamo 式合适；少一个条件就回去用 Redis 或关系库。以上 a–c 全部是本文假设，不是标准；只有「< 1 MB」和「(3,2,2)」是 Dynamo 原文。

**伪代码（最佳实践：先估机器数，再过选型三问）**：

```text
function estimate_and_decide(req):                     # req：假设清单
    raw = req.keys * req.value_size                    # 10 亿 × 10 KB = 10 TB / 副本
    total = raw * req.rf * req.compaction_headroom    # × 3 × 2 = 60 TB（本文假设）
    nodes = ceil(total / req.disk_per_node)            # ÷ 4 TB ≈ 15 → 16 台
    mem = req.keys * 10bit / 8 + req.memtable_limit + merkle_bytes(req.keys / 1e6 * 20B * 2)
    if req.fits_in_memory: return REDIS                # 消除：放得进内存别上 LSM
    if req.needs_transactions or req.needs_adhoc_query: return RELATIONAL   # 消除：要事务 / 查询
    if not req.ops_team: return MANAGED_DYNAMODB       # 绕开：没运维能力用托管
    if nodes < 4: return RECONSIDER                    # 失败路径：4 台都不到，问题域太小
    return CASSANDRA, nodes, mem                       # 解决：自建，带上估算表
```

**延伸阅读**：[Dynamo §2.3 与 §6.2](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（「usually less than 1 MB」、「A typical value of N… is 3」、(3,2,2)）；[Cassandra bloom filters 页](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/bloom_filters.html)（FPR 与内存关系）；[DynamoDB Service Quotas](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ServiceQuotas.html)（1000 / 1024 口径说明）。

## 最佳实践速查表

| 场景 | 用什么 | 关键参数 / 动作 | 来源 |
|---|---|---|---|
| 分区时的行为 | 多数派照常、少数派拒绝；按 key 业务等级定 CP / AP | 余额报错、购物车照写 | Gilbert & Lynch / Cassandra Guarantees |
| 一致性级别 | 按请求分级：关键 LWT、普通 LOCAL_QUORUM、日志 ONE | RF=3；不静默降级 | Cassandra 架构页 / Dynamo §6 |
| 协调者 | 任何节点都能当；随机挑一台，写不在优先列表就转发 | 别固定连一台 | Dynamo §6.4 |
| 跨机房 | snitch + NetworkTopologyStrategy + LOCAL_QUORUM | 提前写机房宕机决策表 | Cassandra snitch / CQL DDL |
| 冲突 | 默认 LWW + NTP；能合并的数据才上向量时钟 / CRDT | 祖先判定按 X 的每个参与者 | Cassandra / LADIS 2009 |
| 失败检测 | 数据面超时换节点；控制面 Φ（阈值 8）或 SWIM；generation 防旧状态 | 别单一来源判死 | Dynamo §4.8.3 / cassandra.yaml |
| hinted handoff | 落盘 + 3 h 窗口 + 限流交还；过期交 repair | hint 带原时间戳，幂等 | Cassandra hints 页 |
| 反熵 | hint（小时）→ read repair（读时）→ repair（天级，手动，增量 + 偶尔全量） | 叶子哈希 value | Dynamo §4.7 / Cassandra repair 页 |
| 写路径 | commitlog_sync 按丢数据容忍度选；memtable 按堆 1/4、满了停写；STCS 起步 | periodic 最多丢 10 s | cassandra.yaml / 存储引擎页 |
| 读路径 | 每 SSTable 一个 bloom（堆外、1%）；新→旧查、时间戳合并；推测读 99PERCENTILE | 假阳性白读一次不漏判 | Cassandra bloom / read repair 页 |
| 加节点 | joining 不接读、流式搬、可续传、搬完才 normal | 一致 bootstrap 遇副本不可用就失败 | Cassandra topo changes 页 |
| 安全 / 韧性 | 客户端 + 节点间 TLS；gossip 验 generation；重试 1 次带退避；超时写 2 s 读 5 s | — | Cassandra security / cassandra.yaml |
| 估算 | 10 亿 × 10 KB × RF 3 × 2 ÷ 4 TB ≈ 16 台（本文假设） | 放得进内存用 Redis，要事务用关系库 | Dynamo §2.3 |

## 第二遍重读

### 每题的漏网方案（第一版没想到的）

| 题 | 第一版漏掉的方案 | 归类 | 为什么漏 |
|---|---|---|---|
| 1 CAP | 单调读（monotonic reads）：分区恢复后让客户端别读到比上次更旧的数据——Cassandra 用阻塞 read repair 保证 | 解决 | 只盯着分区那一刻，没看恢复之后 |
| 2 W+R>N | 写后立即读自己写的那台副本（read-your-writes via coordinator stickiness），W=R=1 也能成立 | 绕开 | 以为必须靠交集 |
| 3 默认值 | Cassandra 的 ANY：「the coordinator may store a hint」——比 ONE 更弱的级别，只保证「至少有人接了」 | 绕开 | 书没列，文档菜单里有 |
| 4 协调者 | Dynamo 写协调者 = 上次读最快的那台，本身就是「避开慢节点」的路由策略 | 绕开 | 把它只当 read-your-writes 手段 |
| 5 跨机房 | 跨机房异步多活 + 条件写（DynamoDB global tables 的「multi-Region eventual」模式，文档只抓到一句） | 绕开 | 第一版只写了 LOCAL_QUORUM |
| 6 冲突 | 截断的向量时钟 = 「无法判定」应当作兄弟处理而不是祖先（伪代码已补） | 解决 | 书没说截断后怎么比 |
| 7 失败检测 | Redis Cluster 的「多数派 + NODE_TIMEOUT」是第三种模型，可作对照 | 解决 | 第一版只比了 Dynamo 和 SWIM |
| 8 hint | hint 过期后「读也走持 hint 的节点」可避免读到旧值 | 绕开 | 只想到修，没想到绕 |
| 9 反熵 | sub-range repair：把 Merkle 树拆小到单分区粒度——直接解掉「建树内存大」 | 解决 | 第一版只写了增量 |
| 10 写路径 | commit log 总空间上限（`commitlog_total_space`）会逼出更多 flush——空间和 flush 频率的耦合 | 解决 | 只看了 memtable 阈值 |
| 11 读路径 | row cache 的一致性问题：写要先更新缓存还是先写 memtable | 绕开 | 第一版只写了「挡在前面」 |
| 12 加节点 | 加节点时同时触发 Merkle 树重算（Dynamo 原话「requiring the tree(s) to be recalculated」）——扩容和反熵是耦合的 | 解决 | 两题分开写了 |
| 13 安全 / 韧性 | **整类缺失**：备份与恢复——去中心化存储的「快照 + commit log 回放」书没有、本文也没展开 | 整类缺失 | Cassandra backups 页本次未抓 |
| 14 估算 | 删除的代价：tombstone 在 gc_grace 之前占空间，空间放大里要算进去 | 解决 | 只算了 compaction |

### 我还没想透的问题

1. **Cassandra 两页文档的 bloom_filter_fp_chance 默认值不一致**（ddl 页 0.00075 vs bloom_filters 页 0.01 / 0.1）：是 5.0 改了默认还是 ddl 页写错？要看源码 `TableParams`。
2. **DynamoDB 产品到底用什么做版本**：文档只抓到条件写和强一致读；「单项版本号 + 条件写」的说法未核实，2012 ATC 论文本机未试。
3. **向量时钟写要先读**（LADIS 2009 的理由）在 Dynamo 里具体怎么省——Dynamo §6 说写协调者是「上次读最快的那台」，是不是就把这次读省掉了？待回论文 §5.3 对齐。
4. **Cassandra 一致 bootstrap 遇副本不可用就失败**：那 RF=3 挂一台时根本加不了节点？运维上是不是要先 repair 再加？文档只说「set the JVM flag… false」会「potentially miss data」。
5. **PACELC 的「延迟 vs 一致」维度在生产里怎么配**：Abadi 原文不可达；Cassandra 的一致性级别菜单是不是就是它的工程化答案？待查可达来源。
6. **hint 的 3 h 窗口和 gc_grace 的 10 天之间的关系**：节点挂 4 天回来，hint 已过期、tombstone 还在——此时 repair 会不会把已删除的数据复活？两条默认值的交互没想清。
7. **W=2 vs W=3 的尾延迟估算**用了「各副本独立慢」的假设，真实机房里慢往往是相关的（同一台交换机）；相关慢时 W=2 的优势会缩小，本文没算。

## 附录 A：数字与来源

| 数字 | 值 | 来源 / 性质 |
|---|---|---|
| < 10 KB | 书的单对 KV 假设 | 本书 p.88；Dynamo 原文是「usually less than 1 MB」 |
| N=3、W=R=2 | 书的「通常」 | Dynamo §6：「A typical value of N used by Dynamo's users is 3」；生产实例「(3,2,2)」 |
| 100 万桶 / 10 亿 key | 书的例子 | 本书 p.103；**不是 Dynamo 原话**（全文无 million buckets） |
| 「say 10」 | 向量时钟截断阈值 | Dynamo §4.4，举例不是配置 |
| 每秒 gossip | Cassandra gossip 周期 | 架构页「increments roughly every second」；图 6-11 反推约 0.5 s 是画图者选择 |
| 8 | `phi_convict_threshold` 默认 | cassandra.yaml |
| 3 h | `max_hint_window` 默认 | cassandra.yaml / hints 页 |
| 1024 KiB/s、2 线程 | hint 交还限流 / 线程数 | cassandra.yaml |
| 10000 ms | `commitlog_sync_period` 默认（periodic 最多丢 10 s） | cassandra.yaml |
| 1000 ms / batch | `commitlog_sync_group_window` / batch 每写 fsync | cassandra.yaml |
| 2048 MiB、0.11 | memtable 堆 / 堆外上限、`memtable_cleanup_threshold` | cassandra.yaml |
| 64 MB | RocksDB `write_buffer_size` 默认 | RocksDB MemTable wiki |
| 864000（10 天） | `gc_grace_seconds` 默认 | CQL DDL |
| 0.01 / 0.1 | `bloom_filter_fp_chance` 默认（非 Leveled / Leveled） | Cassandra bloom_filters 页；ddl 页表格列为 0.00075，两页不一致 |
| 99PERCENTILE | `speculative_retry` 默认 | CQL DDL |
| 5000 ms / 2000 ms | read / write_request_timeout 默认 | cassandra.yaml / hints 页 |
| 4 个同尺寸 SSTable | STCS 触发条件 | Cassandra STCS 页 |
| 「half the cost」 | DynamoDB 强一致读价格 = 2× 最终一致读 | DynamoDB 读一致性文档 |
| 10 亿 × 10 KB × 3 × 2 ÷ 4 TB ≈ 16 台 | 问题 14 的机器数 | **本文假设，不是标准** |
| 1.2 GB / 副本（bloom）、40 MB / 棵（Merkle）、108 GB / 节点（hint）、0.5 ms / 1% / 10×（尾延迟）、1000 写/s | 问题 3 / 8 / 9 / 11 / 14 的开销与尾延迟 | **本文假设，不是标准**（0.5 ms 来自第一章同机房锚点） |
| 1000 进制 | 问题 14 的口径 | 本文取整；DynamoDB 文档用 1024 |

## 附录 B：未核实清单（本机不可访问，未进正文）

| 来源 | 书中位置 | 用途 | 状态 |
|---|---|---|---|
| en.wikipedia.org/wiki/Merkle_tree | ref [7]、p.102 引文 | Merkle 定义 | 000；改用 RFC 9162 §2.1.1 |
| en.wikipedia.org/wiki/Bloom_filter | ref [10] | Bloom filter 定义 | 000；改用 Cassandra / Redis 文档 |
| static.googleusercontent.com/…/bigtable-osdi06.pdf | ref [6] | Bigtable §5.3 compaction | 000；改用 LADIS 2009 转述 + Cassandra 存储引擎页 |
| infoq.com / cs.berkeley.edu/~brewer/cap12-revised-Feb-2012.pdf | 问题 1 | Brewer 2012「程度化 / ATM」 | 405 / 404；正文标「未核实」 |
| cs.umd.edu/~abadi、dbmsmusings.blogspot.com | 问题 1 | PACELC | 404 / 空响应；正文只作术语提及 |
| vldb.org（Bailis PBS） | 问题 2 | partial quorum 的 staleness 界 | 返回 HTML 不是 PDF；用 Dynamo「quorum-like」替代 |
| hal.inria.fr（Shapiro CRDT） | 问题 6 / 9 | CRDT 定义 | Anubis 反爬；正文标「未核实」 |
| docs.riak.com/…/dotted-version-vectors | 问题 6 | DVV | 跳回首页；正文标「未核实」 |
| docs.datastax.com（Java driver 默认 CL） | 问题 3 | 驱动默认 LOCAL_QUORUM | 404；正文不写 |
| redis cluster-node-timeout 15000 | 问题 7 | 对照模型的默认值 | 规范页只有 NODE_TIMEOUT 语义；正文不写数值 |
| DynamoDB 400 KB 单项上限 | 问题 14 | 「< 10 KB」对比 | ServiceQuotas 页未命中；正文不写 |
| RocksDB bloom「10 bit/key」 | 问题 11 | bloom 内存估算 | 该页未抓；正文用公式估算并标假设 |
| memcached UDP 警告 / Cloudflare memcrashed | 问题 13 | 安全落点 | 首页无此内容；URL 凭记忆未命中，未再试 |
| HBase 默认 RF=3 | 问题 3 | RF 默认值对照 | 未抓；正文只写 Dynamo |
| Cassandra TLS 默认是否关闭 | 问题 13 | 「要手动开」的依据 | security 页未抓到默认值原句 |
| Merkle 1987 / Bloom 1970 原论文 | 问题 9 / 11 | 原始出处 | 未尝试；用 RFC 9162 / 文档替代 |

需人工复核的图（23 张里 9 张）：图 6-1（CA 区该不该画）、图 6-3（红叉 = 节点死 ≠ 分区）、图 6-6（实线 s0 vs 正文 s1）、图 6-11（成员表缺 s5、无确认回路）、图 6-12（只画失败不画 handoff）、图 6-13～6-16（key 4 缺失；6-13 与 6-14/6-15 不同批）、图 6-17（coordinator 三张图三种画法、无 key 落点）、图 6-21（bloom filter 位置 / 数量）、表 6-2（HA writes 因果颠倒、无存储引擎行）。
