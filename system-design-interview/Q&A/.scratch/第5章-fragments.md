# 第五章 fragments（一致性哈希 · grilling 探索稿）

> 工作标题：哈希环那一章，书里没讲完的事
> 规则：碎片可读即可，不要求冷读者看懂；本文件只进不出，结构化到 Q&A-第五章.md 时从这里取料。
> 素材：markdown 第 1203–1350 行（PDF p.71–86，pdftotext 分页符核实：p.070 为第四章参考文献末页，p.087 为第六章首页）；17 张图（p072–p084）全部 tesseract OCR + 颜色/角度分析（模型看不了图）。
> 本文件引用的 RFC / 标准编号一律视为待核实；本章未引用 RFC。

## 挖掘方式备忘

- grilling 纪律：书的每个论断当决策树节点，问「它成立吗 / 缺什么前提 / 反例是什么 / 挂了会怎样 / 谁来做」。
- 三批 frontier：A 书中提出没解决的 → B 图暴露的 → C 我没想透的。
- 每个候选按三类框架自查：解决它（修组件）/ 绕开它（改路径）/ 消除它（让问题不存在）。
- §14 算法类：书列「取模 → 基本一致性哈希 → 虚拟节点」一串方案，必须回答「默认选哪个、谁在用、怎么定参数」，并查书引用的原始来源有没有术语误读。
- OCR 读不到的环上小标签用三种办法补救：裁剪放大 OCR、按颜色找色点再算环心角度、相邻图逐像素差分。读不到就是读不到，记「需人工复核」。

## 图示 OCR 记录（17 张，阶段 1 产出；结论以 OCR/像素分析为准，需人工复核）

| 图 | 页 | 文件 | OCR / 分析读到的 | 问题 / 待复核 |
|---|---|---|---|---|
| 表 5-1 | p.72 | p072-img01 | 8 个 key + 哈希值（18358617…22530351），表头 `hash % 4`；**取模结果列一个数字都没抓到**（tsv 显示该列 L≈636 处无词） | 取模列需人工复核；我按哈希独立计算 %4 = 1,0,2,0,1,3,2,3 |
| 图 5-1 | p.73 | p073-img02 | `serverIndex = hash % 4`，Server Index 0–3，服务器 0–3，key0–key7 | 分组未抓到；按计算 s0:{k1,k3} s1:{k0,k4} s2:{k2,k6} s3:{k5,k7}（2/2/2/2） |
| 表 5-2 | p.73 | p073-img01 | 同 8 个 key，表头 `hash % 3`；取模列同样没抓到 | 独立计算 %3 = 0,0,1,2,1,0,1,0 |
| 图 5-2 | p.74 | p074-img01 | `hash % 3`，Server Index 0–2 | 按计算 s0:{k0,k1,k5,k7} s1:{k2,k4,k6} s2:{k3}；**6/8 key 换服务器，key1 与 key4 没换**——正文 "most" 准确，但图上没有任何「哪些换了」的标注 |
| 图 5-3 | p.75 | p075-img02 | x0 … xn 一条线 | 只有端点标签；正文说 0 到 2^160−1 |
| 图 5-4 | p.75 | p075-img01 | 环，x0/xn 收拢（OCR 把中间标签读成 "Nap"） | — |
| 图 5-5 | p.76 | p076-img02 | 4 个服务器在环上 45°/134°/226°/315°（三点定圆：圆心 (455,320) R=258）；顶部标签 OCR "f (server 0)" | 正文「map servers based on server IP or name」——用 IP 做哈希键，IP 一变整环重排；图上没体现 |
| 图 5-6 | p.76 | p076-img01 | + 4 个 key 在 110°/193°/258°/350° | — |
| 图 5-7 | p.77 | p077-img01 | 顺时针查找：k0→s0 k1→s1 k2→s2 k3→s3 | 每个环段恰好一个 key、服务器等距——教学理想化；真实随机布局就是图 5-11 那样 |
| 图 5-8 | p.78 | p078-img01 | s4 加在 20°（绿色实心圆，内部白名单 OCR 读到 "s4"，位图可见 "4"）；s0 在 46°（绿字 "s0"，9 票）；s1 蓝圆 134°；s3 橙圆 315°；k0 350°；**图例只有 s0–s3 与 k0–k3，没有 s4**；环内 (485,177) 有一个红色实心图形（≈30×30 px，形似心形/箭头，OCR 不可读） | 图例漏 s4；红色标注含义不明 → 需人工复核。按角度布局：从 s4 逆时针先遇 s3（315°）再遇 k0（350°）——与 p.82 "(s3)" 自洽，k0 原属 s0（因为 5-7 里 k0 顺时针先遇 45° 的 s0）也与 p.77 自洽 |
| 图 5-9 | p.79 | p079-img01 | 与 5-6 同底图（圆心 (455,273)）；s1 蓝点仍在 134°，颜色变暗为 (165,89,119)（正常蓝 (60,179,221)）；图例仍列 s1 | 「移除」画成变暗，没有叉/虚线；读者要靠颜色深浅判断 → 需人工复核 |
| 图 5-10 | p.80 | p080-img02 | 4 个服务器 + 双向箭头标 s2 的分区；环上小标签 OCR 不可读 | 正文「if s1 is removed, s2's partition is twice as large」——图上 s1 还在，是「假设移除后」的示意；需人工复核 |
| 图 5-11 | p.80 | p080-img01 | 服务器色点挤在 0°/94°/250°/355° 附近，环大半空着；key 标签没抓到 | 与正文「most keys on server 2; s1 and s3 no data」一致（服务器聚在一起）；需人工复核 |
| 图 5-12 | p.81 | p081-img01 | 图例 s0/s1；环上虚拟节点标签只能零星读到 's01'、's04'、'1' 等碎片 | 虚拟节点标签 s0_0…s1_2 不可读 → 需人工复核 |
| 图 5-13 | p.82 | p082-img01 | 图例 s0/s1；环上只读到 's0_'、'10' 碎片 | 正文「k0 → s1_1」无法从 OCR 验证 → 需人工复核 |
| 图 5-14 | p.83 | p083-img01 | **与图 5-8 除标题外逐像素相同**：pdfimages 抽出 p78/p83 两图，差分阈值>30 仅 1601 px，全部在 y 664–694 的标题行（"Figure 5-8" vs "5-14"） | 正文说「受影响区间从 s4 逆时针到 s3」——图上**没有任何区间标注**，直接复用 5-8；读者看不到「区间」在哪 |
| 图 5-15 | p.84 | p084-img01 | 1174×844（187 ppi，其余 150 ppi，像后期补图）；图例 s0–s3 k0–k3；(800,566) 有红色元素（s1 位置附近） | 与 5-9 不同，这张用红色标「被移除的 s1」；两套画法不一致；需人工复核 |

图示总结论：
1. 图 5-14 ≡ 图 5-8（像素级），「Find affected keys」的加节点半边没有图。
2. 图例漏 s4（5-8/5-14）；移除服务器两种画法（5-9 变暗 vs 5-15 标红）。
3. 表 5-1/5-2 的取模列 OCR 不可读，数值已独立验证，6/8 迁移成立。
4. 图 5-7 的理想布局（等距、每段一 key）掩盖了图 5-10/5-11 自己承认的随机性问题。
5. 全部环图都没画：**谁**做查找（客户端/代理）、环视图从哪来、视图不一致会怎样、节点是「崩了」还是「被删了」。

## A. 书中提出但没解决的（候选 → 验证结果）

1. **虚拟节点数怎么定**：p.82「with one or two hundred virtual nodes, the standard deviation is between 5% (200) and 10% (100) of the mean… we can tune the number of virtual nodes to fit our system requirements」——给了两个点，没给「从需求反推」的方法，也没说实验条件。原始来源 Tom White 2007 博客（书 ref [2]）：模拟「storing 10,000 objects in 10 caches」，原话「a figure of one or two hundred replicas achieves an acceptable balance (a standard deviation that is roughly between 5% and 10% of the mean)」——书把「10 个缓存、1 万对象」的条件省了，结论只对这个规模成立。✅ 成立。各系统默认差异极大：Cassandra 2.x 随机 token 默认 256，3.x+ 改确定性分配器；Envoy 要显式设 min/max_ring_size 并监控 min/max_hashes_per_host；CS168 讲义给 k ≈ log₂ n。Dynamo/CS168/Envoy 都有「vnode 数按节点容量成比例」——书完全没提加权/异构。
2. **vnode 的代价书没讲**：p.82 只说「more spaces are needed to store data about virtual nodes」。真实代价（Dynamo §6.2 Strategy 1）：新节点加入要扫本地存储「bootstrapping has taken almost a day to complete」；Merkle 树要重算；无法整体快照。Cassandra 文档列三条：(1)「Every token introduces up to 2 * (RF - 1) additional neighbors… the higher the probability of an outage」(2) repair 变慢 (3) 跨范围操作变慢。✅ 成立 → 要给替代方案（固定分区/哈希槽、确定性 token、bounded-load）。
3. **「缓解热 key」是误读**：p.85「Mitigate hotspot key problem… Consistent hashing helps to mitigate the problem by distributing the data more evenly」。一致性哈希只让 **key** 均匀，一个热 key 仍然只落在一个节点。Dynamo §6.2 原话：「A uniform key distribution can help us achieve uniform load distribution **assuming the access distribution of keys is not highly skewed**. In particular, Dynamo's design assumes that even where there is a significant skew in the access distribution there are enough keys in the popular end of the distribution so that the load of handling popular keys can be spread across the nodes」。Karger 论文标题里的 "hot spots" 指的是 key 空间不均匀，不是单个热 key。✅ 成立，且是术语误读。
4. **哈希函数与哈希键怎么选**：p.75「Assume SHA-1 is used… 0 to 2^160 − 1」——只是举例。Tom White 用 Java hashCode/MD5 并说「it is important to have a hash function that mixes well」；Redis Cluster 用 CRC16；HAProxy 默认「sdbm and avalanche if no hash function is specified」；Cassandra 用 Murmur3（待核实）。哈希键：图 5-5「based on server IP or name」——用 IP 做键，云主机换 IP 就整环重排；HAProxy 原话「In order to get the same distribution on multiple load balancers, it is important that all servers have the exact same IDs」。✅ 成立。安全延伸（§11）：哈希键若用户可控（URL 做 key），非加密哈希可被构造碰撞 → hash-flooding。
5. **谁来算哈希、环视图怎么同步**：全章没画。Tom White：「it is only the client that needs to implement the consistent hashing algorithm - the memcached server is unchanged」——每个客户端一份环；视图不一致 = 同一 key 两边算出不同服务器 = 缓存击穿。Envoy ring hash 要指定 hash key（`envoy.lb` metadata）。HAProxy 要求各 LB 的 server ID 完全一致。✅ 成立 → §11 调用韧性/一致性问题。
6. **「下线」是崩了还是删了**：p.73「if server 1 goes offline, the size of the server pool becomes 3」——把崩溃和缩容混为一谈。对缓存：节点抖动时立刻把它从环上摘掉 = 它负责的 key 全部 miss（Tom White 原话「This can be catastrophic since the originating content servers are swamped」）；对存储：真删了才迁移。Cassandra 文档：「Cassandra will never remove a node from gossip state without explicit instruction from an operator… to allow Cassandra nodes to temporarily fail without causing data to needlessly re-balance」。✅ 成立。
7. **受影响 key 怎么搬**：p.82–83 只讲「怎么找区间」，没讲谁搬、搬到一半来读写怎么办。CS168 脚注：缓存场景「one can get away with doing nothing」——请求 miss 后自然回源，旧副本「will never be used again… eventually time out and be deleted」；存储场景必须搬（Redis Cluster 用 ASK/MOVED 重定向；Dynamo 说 scan「highly resource intensive」）。✅ 成立。配合图 5-14 ≡ 5-8（没画区间）。
8. **一致性哈希 vs 哈希槽**：GLOSSARY 一章把两者放一行。Redis Cluster 规范「HASH_SLOT = CRC16(key) mod 16384」+ MOVED/ASK 重定向 = 固定分区方案（Dynamo Strategy 3「Q/S tokens per node, equal-sized partitions」；Cassandra 3.x+ 确定性分配；Swift「Partitioned consistent hashing ring」）。Dynamo 原话：Strategy 3「reduces the size of membership information maintained at each node by three orders of magnitude」。✅ 成立 → 回答「什么时候不该用环」。
9. **「只迁移 k/n」是期望值**：p.75 Wikipedia 引文「only k/n keys need to be remapped **on average**」——书没解释 average 的含义。CS168：「in expectation, adding the nth server causes only a 1/n fraction of the objects to relocate… (There is non-trivial variance; below we explain how to reduce it via replication.)」✅ 成立，并入问题 1/2。

## B. 图暴露的（见上表）

- 图 5-14 ≡ 5-8：没有受影响区间标注 → 问题 7。
- 图例漏 s4；移除的两种画法 → 审查表。
- 图 5-5 用 IP 做键 → 问题 4。
- 图 5-7 理想布局 → 问题 1 的开场。
- 所有图没画「谁算、视图哪来、崩了还是删了」→ 问题 5、6。

## C. 我没想透的（带进第二遍重读）

1. Maglev 原论文本机不可达（static.googleusercontent.com 000），只有 Envoy 文档的转述（65537 表、比 ring hash 快 10×/5×、删节点时「approximately double the keys will move」）。Maglev 和 ring hash 的「稳定性 vs 查找速度」权衡只看了 Envoy 一家的话。
2. Rendezvous / HRW（highest random weight）：没有环、O(N) 每次查、天然加权、少迁移。本章没来得及查证可达来源，可能漏了一个该列的方案。
3. bounded-load consistent hashing（HAProxy `hash-balance-factor` 125–200）：原论文是 Microsoft Research（本机不可达），只有 HAProxy 一家实现的原话；其他实现（Envoy？）未查。
4. Discord 的用法（书 ref [5]）在 Medium 上不可达，不知道它用的是 vnode 还是别的。
5. Cassandra 3.x+ 默认 num_tokens 具体值（cassandra.yaml 页面抓取失败），只知道「256 → 更低」。
6. 「key 首次创建」的边界：环为空（没有节点）时 lookup 该返回什么——Tom White 的代码 `if (circle.isEmpty()) return null`；这个边界怎么处理还没想好放哪题。
7. 哈希函数跨语言一致性：不同语言 MD5 实现一致，但 Java hashCode 不一致（Tom White 提到「Most implementations of Object's hashCode do not mix well」）；一致性哈希库选型时怎么验证「同一个 key 两边算出同一个点」。

## 三类框架自查（每题都要过）

| 题 | 解决它 | 绕开它 | 消除它 |
|---|---|---|---|
| 1 vnode 数 | 按偏差目标反推 + 加权 | 用确定性 token 分配器 | 用固定槽位，不需要 vnode |
| 2 热 key | 热 key 复制/子分区 | 本地缓存挡在环前面 | 换「按租户」而不是「按 key」做哈希键 |
| 3 vnode 代价 | 限制扇出、分批迁移 | bounded-load 把溢出转到下一节点 | 固定分区（哈希槽）消除随机 token |
| 4 哈希函数/键 | 用 Murmur3/xxhash + 主机名 | 加密哈希（SHA-256）防碰撞攻击 | 用托管服务（Redis Cluster/Memcached 客户端默认） |
| 5 谁算/视图 | 版本号 + 推送环视图 | 代理算（Envoy/HAProxy），客户端不管 | 用服务端重定向（MOVED/ASK） |
| 6 崩 vs 删 | 区分临时/永久（宽限期） | 临时故障走下一 vnode（仅缓存读） | 缓存场景 lazy（不摘节点，靠 TTL） |
| 7 怎么搬 | 后台分批 + 双写 | 迁移中重定向（ASK） | 缓存不搬（靠 miss 回源 + 旧副本过期） |
| 8 环 vs 槽 | — | — | 固定槽位消除环的随机性；环消除槽数固定的问题 |
