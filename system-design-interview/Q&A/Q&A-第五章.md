# Q&A-第五章：设计一致性哈希

> 配套书：`System Design Interview by Alex Xu` 第五章 DESIGN CONSISTENT HASHING（PDF 第 71–86 页，pdftotext 分页符核实：p.070 是第四章参考文献末页、p.087 是第六章首页；markdown 第 1203–1350 行）。
> 素材与查证底稿：`Q&A/notes/` 下 2 份查证文件（原始来源 / 生产实现）、`Q&A/.scratch/第5章-fragments.md`、`Q&A/notes/第5章-术语沉淀.md`。
> 链接检查日期：2026-12-30（正文 11 个链接 curl 全部 HTTP 200，并经 webfetch / pdftotext 抓到正文；本机不可达的列在附录 B）。

## 怎么读这篇文档

这一章只有 16 页，是全书最短的章节之一，讲得也很顺：取模出问题 → 换成环 → 环不均匀 → 加虚拟节点 → 找受影响区间。但它有四个盲区。一是属于算法类章节（§14），书列了一串方案却不给「默认选哪个、谁在用、参数怎么定」，100–200 个虚拟节点这个数字还是从一篇 10 节点、1 万 key 的模拟博客里抄来的，条件被省了。二是 p.85 说一致性哈希能「缓解热 key」，这是对 Dynamo 论文的误读——它只让 key 均匀，不解决单个热 key。三是虚拟节点的代价一个字没写，而 Dynamo 自己就是因为运维代价把它换成了固定分区。四是 17 张图没有一张画了「谁来算哈希、环视图从哪来、节点是崩了还是被删了」。本文把 8 个问题按固定结构展开，所有图用 OCR + 颜色/角度分析 + 像素差分审查（模型看不了图）。读完你应该能回答：100 个节点该设多少虚拟节点、什么时候该用哈希槽而不是环、节点抖动时要不要重平衡、缓存和存储的迁移为什么不一样。

## 一句话结论速查

| # | 书中遗留问题 | ⭐ 最佳实践 | 不建议默认用 |
|---|---|---|---|
| 1 | 虚拟节点数「可调」但没说怎么调；100–200 的出处省了实验条件 | 按「可接受偏差」反推并用每节点落点数自检；按容量加权；节点多时按 log₂ n 放大 | 照抄 200；所有节点同一数量的点 |
| 2 | p.85「一致性哈希缓解热 key」是误读 | 一致性哈希只管 key 均匀；热 key 靠复制到多节点 / 子分区 / 本地缓存 | 指望换哈希函数解决热 key |
| 3 | 虚拟节点的代价没写（迁移扇出、bootstrapping 慢、故障组合、repair 变慢） | 存储集群用固定分区 + 确定性分配（Redis Cluster / Cassandra 3+ / Dynamo Strategy 3）；LB 用有界负载把溢出顺延 | 节点越多点数越多的随机 vnode |
| 4 | 哈希函数只说「假设 SHA-1」；哈希键用 IP | 用混合性好的哈希，键用稳定名字不用 IP；多 LB 保证 server ID 一致 | 用 IP 做键；用可预测的非加密哈希处理用户可控 key |
| 5 | 没画谁来算哈希、环视图怎么同步 | 缓存客户端自算 + 版本号推送环视图；有代理就代理算；存储用服务端 MOVED/ASK 重定向 | 让每个客户端自己猜节点列表 |
| 6 | 「goes offline」把崩溃和缩容混为一谈 | 临时故障等宽限期、留在环上、路由时跳过；只有运维确认才摘节点并迁移 | 节点一超时就从环上删掉 |
| 7 | 受影响 key 只讲「怎么找区间」，不讲谁搬、搬到一半怎么办 | 缓存不搬（miss 回源 + TTL）；存储先宣告导入中、限速搬、原子切换、失败回滚 | 不限速地扫全表搬数据 |
| 8 | 一致性哈希与哈希槽混在一条术语里 | 缓存路由 / 无代理场景用环；有协调者的存储集群用固定槽位 | 以为「一致性哈希」是所有分片的默认答案 |

## 名词与缩写速查

| 术语 | 一句话解释 | 参考 |
|---|---|---|
| 一致性哈希（Consistent Hashing） | 服务器和 key 都哈希到一个环上，key 顺时针找下一个服务器；节点增减只动相邻区段的 key | [CS168](http://theory.stanford.edu/~tim/s16/l/l1.pdf) |
| 哈希环（Hash Ring） | 哈希输出范围首尾相连成的圆；SHA-1 的范围是 0 到 2^160−1 | [Dynamo §4.2](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) |
| 重哈希问题（Rehashing Problem） | `hash % N` 在 N 变化时几乎全部 key 换位置 | [HAProxy](https://docs.haproxy.org/2.9/configuration.html) |
| 虚拟节点（vnode / token） | 一台物理机在环上占多个点。一词两义：Tom White 叫它「replicas of cache points」，而 Dynamo/Cassandra 的 replica 是数据副本 | [Cassandra](https://cassandra.apache.org/doc/latest/architecture/dynamo.html) |
| 分区 / 受影响区间 | 环上相邻 token 之间的区段；加删节点后要迁移的 key 范围 | 本书 p.82–83 |
| 负载偏差 / 标准差 | 各节点 key 数偏离均值的程度，衡量环平不平；10 节点 200 点约 5% | [Tom White](https://tom-e-white.com/2007/11/consistent-hashing.html) |
| 确定性 token 分配 | 算出一组让环均匀的少量 token，取代随机多点；Cassandra 3.x+ | [Cassandra](https://cassandra.apache.org/doc/latest/architecture/dynamo.html) |
| 固定分区 / 哈希槽（Hash Slot） | 先切固定数量的槽再分给节点；Redis Cluster 16384 槽，Dynamo 最终方案 | [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/) |
| MOVED / ASK | Redis Cluster 的两种重定向：槽永久在别处 / 槽正在迁移 | 同上 |
| Ketama | memcached 客户端最早的一致性哈希实现名，nginx、Envoy 沿用 | [nginx](https://nginx.org/en/docs/http/ngx_http_upstream_module.html) |
| Maglev | Google 的一致性哈希 LB，65537 项查表；快但删节点时迁移 key 约翻倍 | [Envoy](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers) |
| 有界负载一致性哈希（Bounded-Load） | 目标节点超过「平均 × factor」就顺延到下一个；HAProxy factor 125–200 | [HAProxy](https://docs.haproxy.org/2.9/configuration.html) |
| 哈希键（Hash Key） | 拿什么做哈希：服务器用名字，请求用 URL / 用户 ID | [HAProxy](https://docs.haproxy.org/2.9/configuration.html) |
| 环视图（Ring View） | 每个客户端 / LB 本地保存的「谁在环上、在哪」 | [Tom White](https://tom-e-white.com/2007/11/consistent-hashing.html) |
| 热 key（Hot Key） | 单个 key 访问量远超其他；一致性哈希不解决它 | [Dynamo §6.2](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf) |
| 算法复杂度攻击 / hash-flooding | 构造一批哈希到同一桶的输入，把请求挤到一个节点 | [Crosby & Wallach 2003](https://www.usenix.org/legacy/events/sec03/tech/full_papers/crosby/crosby.pdf) |
| 异构加权 | 性能强的机器多占 vnode | [CS168](http://theory.stanford.edu/~tim/s16/l/l1.pdf) |

## 图示审查表

17 张图全部用 tesseract OCR（默认 psm + psm 11 + tsv 词级置信度）。环上的小标签 OCR 读不到，补做了三件事：按颜色找色点、用三个色点定圆算角度、相邻图逐像素差分。请以 OCR / 像素分析结果为准自行复核。

| 图 | 页 | OCR / 分析读到的 | 问题 | 影响 |
|---|---|---|---|---|
| 表 5-1 | p.72 | 8 个 key 与哈希值；**取模结果列一个数字都没抓到** | 按哈希独立算 %4 = 1,0,2,0,1,3,2,3；取模列需人工复核 | — |
| 图 5-1 | p.73 | `serverIndex = hash % 4`，Server Index 0–3 | 分组未抓到；按计算 2/2/2/2 | — |
| 表 5-2 | p.73 | 同 8 个 key，`hash % 3`；取模列同样没抓到 | 独立算 %3 = 0,0,1,2,1,0,1,0 | — |
| 图 5-2 | p.74 | `hash % 3`，Server Index 0–2 | 按计算 s0:{k0,k1,k5,k7} s1:{k2,k4,k6} s2:{k3}；**6/8 换、key1 与 key4 没换**——正文 "most" 准确，但图上没标哪些换了 | 读者要逐个算才知道「most」是多少 |
| 图 5-3 | p.75 | x0 … xn 一条线 | 只有端点标签 | — |
| 图 5-4 | p.75 | 环，x0/xn 收拢（中间标签 OCR 读成 "Nap"） | — | — |
| 图 5-5 | p.76 | 4 个服务器在环上 45°/134°/226°/315°；顶部标签 `f (server 0)` | 正文「map servers based on server IP or name」——用 IP 做键，换 IP 整环重排，图上没体现 | → 问题 4 |
| 图 5-6 | p.76 | + 4 个 key 在 110°/193°/258°/350° | — | — |
| 图 5-7 | p.77 | 顺时针查找 k0→s0 k1→s1 k2→s2 k3→s3 | 服务器等距、每段恰好一个 key——教学理想化；真实随机布局就是图 5-11 | → 问题 1 开场 |
| 图 5-8 | p.78 | s4 加在 20°（绿圆内放大 8 倍 OCR 读到 "s4"，位图可见字形）；s0 在 46°；**图例只有 s0–s3 与 k0–k3，没有 s4**；环内 (485,177) 有一个约 30×30 px 的红色实心图形，OCR 不可读 | 图例漏 s4；红色标注含义不明 → 需人工复核。按角度：从 s4 逆时针先遇 s3 再遇 k0，与 p.82「(s3)」自洽 | → 问题 7 |
| 图 5-9 | p.79 | 与 5-6 同底图；s1 蓝点仍在 134° 但颜色变暗（蓝 (60,179,221) → (165,89,119)）；图例仍列 s1 | 「移除」画成变暗，没有叉 / 虚线 → 需人工复核 | → 问题 6 |
| 图 5-10 | p.80 | 4 个服务器 + 双向箭头标 s2 的分区；环上标签不可读 | 正文「if s1 is removed」是假设，图上 s1 还在 → 需人工复核 | — |
| 图 5-11 | p.80 | 服务器色点挤在 0°/94°/250°/355° 附近，环大半空着 | 与正文「most keys on server 2; s1 and s3 no data」一致；key 标签没抓到 → 需人工复核 | → 问题 1 |
| 图 5-12 | p.81 | 图例 s0/s1；环上虚拟节点标签只能零星读到 's01'、's04' | s0_0…s1_2 不可读 → 需人工复核 | → 问题 3 |
| 图 5-13 | p.82 | 图例 s0/s1；环上只读到 's0_' 碎片 | 正文「k0 → s1_1」无法验证 → 需人工复核 | — |
| 图 5-14 | p.83 | **与图 5-8 除标题外逐像素相同**：pdfimages 抽出 p.78 与 p.83 两图，阈值 >30 的差异仅 1601 px，全在 y 664–694 的标题行 | 正文说「受影响区间从 s4 逆时针到 s3」，图上**没有任何区间标注**，直接复用 5-8 | → 问题 7 |
| 图 5-15 | p.84 | 1174×844、187 ppi（其余图 150 ppi，像后期补图）；(800,566) 有红色元素 | 与 5-9 用变暗不同，这张用红色标被移除的 s1，两套画法不一致 → 需人工复核 | → 问题 6 |

![图 5-8：加入 server 4。绿色圆点内是 s4（放大 8 倍 OCR 读出），环内红色图形含义不明，右侧图例没有 s4](../markdown/assets/p078-img01.png)

![图 5-14：正文说这张图标出了「受影响区间」，但它与图 5-8 除标题外逐像素相同，没有任何区间标注](../markdown/assets/p083-img01.png)

![图 5-11：四个服务器挤在环的一侧，大半环空着——这就是随机放置的真实样子，图 5-7 的等距布局是理想化](../markdown/assets/p080-img01.png)

## 问题 1：虚拟节点数「可调」，但没说怎么调

**书中在哪**：p.80–82，图 5-10 到 5-13；唯一的具体数字在 p.82「with one or two hundred virtual nodes, the standard deviation is between 5% (200 virtual nodes) and 10% (100 virtual nodes) of the mean」。

**问题是什么**：书说环上服务器随机放置会「有大有小」（图 5-10）、会「key 全堆在一个服务器上」（图 5-11），解法是每台服务器多占几个点（虚拟节点）。多点确实更均匀，但书只给了「100 或 200」两个数字，然后说「可以按系统需求调」——需求是什么、怎么从需求算出点数、谁在用多少，一个都没说。还有两个前提被藏起来了。第一，那个 5%/10% 是 Tom White 2007 年用 **10 个缓存节点、10,000 个 key** 模拟出来的（书 ref [2] 原话「simulating storing 10,000 objects in 10 caches」），换到 10 个节点、1 亿 key 的系统结论就不一样了。第二，书里所有服务器的虚拟节点数都一样，而真实集群机器配置不一样，性能强的应该多占点——Dynamo、CS168 讲义、Envoy 都有「按容量成比例」这一条，书一个字没提。第三，点数不是免费的——它直接决定每个客户端 / LB 的环视图有多大。算一笔小账（§10，本文假设的条目大小）：100 节点 × 200 点 × 16 字节（8 字节哈希 + 8 字节指针）≈ 320 KB，每个客户端一份、每台 LB 一份；节点上到 1000 就是 3.2 MB。Dynamo 说这个开销「increases linearly with the number of nodes」，它最终的 Strategy 3 把成员信息降了「three orders of magnitude」。

**图示审查**：图 5-7 把四台服务器画成等距（45°/134°/226°/315°），每个环段恰好一个 key，这是教学用的理想布局；到了图 5-11 服务器挤在环的一侧，才承认随机放置会长这样。读者如果只看 5-7 会以为不加虚拟节点也挺均匀。图 5-12 的环上标签 s0_0…s1_2 OCR 只能零星读到碎片（需人工复核），正文说「3 是随便选的、真实系统大得多」，但没给「大」是多少。

**名词先看懂**：虚拟节点、负载偏差 / 标准差、异构加权——见名词速查表。

**可选方案**（三类框架：解决 = 把点数算对；绕开 = 不靠点数，换分配方式；消除 = 换固定槽位）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 随机虚拟节点 + 经验值 | 业界通用（主流） | 每节点 100–200 个随机点；nginx ketama、HAProxy consistent、Envoy ring hash、memcached 客户端都是这个思路 | 偏差只对参考规模成立；元数据 = 节点 × 点数 | 缓存路由、LB、100 节点以内 |
| 按落点数自检调参 | 业界通用（主流） | 显式设 min/max_ring_size，监控每主机实际点数（Envoy `min/max_hashes_per_host`），偏差大就加点 | 要有指标；调参靠观察 | 用 Envoy / HAProxy 的 LB 场景 |
| 按容量加权 | 业界通用（特定场景） | 点数 = 基准 × 节点权重 / 平均权重（Envoy「100 entries for host A and 200 for host B」；CS168「twice as big → twice as many virtual copies」） | 权重要维护；换机器要重算点数 | 机器配置不统一的集群 |
| 确定性 token 分配（绕开类） | 业界通用（主流） | 不随机，算出一组让环均匀的少量 token；Cassandra 3.x+ 默认 | 要知道全集群节点数；加节点要重算 | 存储集群（Cassandra） |
| 固定槽位（消除类） | 业界通用（主流） | 先切 16384 槽再分节点，不存在「点数」问题（见问题 8） | 槽数固定、扩缩容按槽搬 | 有协调者的存储集群 |

**⭐ 最佳实践**：缓存路由 / LB 场景用随机虚拟节点，起点取 100–200（Tom White 的 5–10%），但必须做两件事：按容量加权，以及用「每节点实际落点数」自检——Envoy 文档原话「monitor the min_hashes_per_host and max_hashes_per_host gauges to ensure good distribution」。节点数上到几百时按 CS168 的 k ≈ log₂ n 放大基准（10 节点 200、1000 节点约 2000，这是本文按公式的推算，不是标准）。存储集群别用随机点数堆均匀，用确定性分配或固定槽位。一句话：**点数不是信仰，是「可接受偏差」的反推值**；5%、1.5× 都是本文假设，不是标准。

**伪代码（最佳实践：加权 + 自检的建环）**：

```text
function build_ring(nodes, base_vnodes):           # base_vnodes：基准点数，本文假设 200
    if nodes.is_empty():                           # 失败路径：环为空，任何查找都无意义
        raise NoNodeError
    ring = SortedMap()                             # 哈希值 -> 节点
    avg_w = average(n.weight for n in nodes)
    for node in nodes:                             # 异构加权：容量 2 倍 -> 点数 2 倍
        v = max(1, round(base_vnodes * node.weight / avg_w))
        for i in 0..v-1:
            h = hash(node.stable_name + "#" + i)   # 用稳定名字，不用 IP（问题 4）
            if ring.has(h): continue               # 失败路径：哈希碰撞，丢掉重复点
            ring.put(h, node)
    counts = count_per_node(ring)                  # 自检：每节点实际落点数
    if max(counts) > 1.5 * base_vnodes or min(counts) < 0.5 * base_vnodes:
        log_warn("ring skewed, retry with more vnodes")   # 失败路径：偏差超预期
        return build_ring(nodes, base_vnodes * 2)
    return Ring(ring, version = now())             # 版本号给问题 5 的环视图用
```

**延伸阅读**：[Tom White：Consistent Hashing](https://tom-e-white.com/2007/11/consistent-hashing.html)（5%/10% 的出处与实验条件）；[CS168 Lecture #1](http://theory.stanford.edu/~tim/s16/l/l1.pdf)（k ≈ log₂ n 与加权）；[Envoy Ring hash](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/load_balancers)（自检指标）；[Cassandra 架构文档](https://cassandra.apache.org/doc/latest/architecture/dynamo.html)（256 → 确定性分配）。

## 问题 2：「一致性哈希缓解热 key」是误读

**书中在哪**：p.85 Wrap up 第三条「Mitigate hotspot key problem. Excessive access to a specific shard could cause server overload. Imagine data for Katy Perry, Justin Bieber, and Lady Gaga all end up on the same shard. Consistent hashing helps to mitigate the problem by distributing the data more evenly.」

**问题是什么**：书说一致性哈希能把「Katy Perry、Justin Bieber、Lady Gaga 三个大 V 落在同一个分片」的问题缓解掉，理由是「分布更均匀」。这句话半对半错。如果这三个人是**三个不同的 key**恰好落在同一个节点，虚拟节点确实能降低这种「撞车」的概率；但如果热的是**一个 key**（比如 Katy Perry 一条帖子被每秒打 100 万次），一致性哈希一点忙都帮不上——它只会把这个 key 固定放到某一个节点，然后那个节点被打爆。Dynamo 论文说得很清楚（§6.2 原话）：「A uniform key distribution can help us achieve uniform load distribution **assuming the access distribution of keys is not highly skewed**」，并且假设「there are enough keys in the popular end of the distribution」——也就是热门 key **够多**，才能靠分区把它们摊开。Karger 论文标题里的「relieving hot spots」指的是 key 空间不均匀，不是单个热 key。书把两件事混成了一个。

**图示审查**：全章没有一张图画「同一个 key 被反复访问」——图 5-7 到 5-15 每个 key 都只出现一次、放在环上一个位置。这是「数据分片」视角，不是「请求负载」视角。读者看完会以为哈希分片 = 负载均衡，实际前者只保证**数据**均匀，后者还要看**访问**分布（第一章 Q&A 的「分片 / 热 key」条目讲的就是这件事）。

**名词先看懂**：热 key、访问倾斜（skewed access）——见名词速查表。

**可选方案**（三类框架：解决 = 让热 key 的副本多起来；绕开 = 挡在环前面；消除 = 换哈希键）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 热 key 复制到多个节点 | 业界通用（主流） | 检测到热 key 后，把它复制到 N 个节点，请求在副本间轮询；Dynamo 的假设反过来说就是「热门 key 不够多就复制」 | 一致性由业务容忍（缓存可以，账本不行） | 缓存、读多写少 |
| 子分区 / 加盐 | 业界通用（特定场景） | 把一个热 key 拆成 `key#1…key#N` 分散到 N 个节点（第一章「加盐」） | 读要合并 N 份；写要广播 | 计数器、排行榜 |
| 本地缓存（绕开类） | 业界通用（主流） | 进程内 LRU 先挡一层，环只接 miss | 多实例各自一份，短暂不一致 | 几乎所有读服务 |
| 按租户而不是按 key 哈希（消除类） | 过渡方案 | 哈希键换成 user_id / tenant_id，一个租户的 key 落同一节点——但热租户照样热 | 没消除问题，只是换了粒度 | 多租户按租户隔离 |
| 换哈希函数 | 不推荐 | 一致性哈希换 CRC16 / Murmur3 / SHA 都一样，热 key 还是热 | 无效 | — |

**⭐ 最佳实践**：先把「数据均匀」和「访问均匀」分开说：一致性哈希只负责前者。热 key 走另一条线——检测（本文假设 1 秒内超过 1000 次就算热，不是标准）→ 复制到 N 个节点（本文假设 N=3）→ 请求在副本间轮询；副本不可达时退回原节点而不是报错。面试里被问「一致性哈希能不能解决热 key」，正确答案是「不能，它只让 key 空间均匀；热 key 要靠复制或子分区」。

**伪代码（最佳实践：热 key 复制路由）**：

```text
function route(key):
    node = ring.lookup(key)                     # 一致性哈希：只保证 key 均匀
    if hot_detector.is_hot(key):                # 本文假设：1 秒 > 1000 次
        if not replica_map.has(key):
            replicas = pick_n(ring.nodes, key, 3)      # 选 3 个其他节点（本文假设）
            replicate(key, node, replicas)             # 异步复制，不阻塞请求
            replica_map.put(key, replicas)
        replicas = replica_map.get(key)
        target = round_robin(replicas + [node])
        if target.reachable(): return target
        # 失败路径：选中的副本挂了 -> 退回原节点
    if node.reachable(): return node
    return fail_over(key)                       # 原节点也不可达 -> 问题 6 的宽限期逻辑
```

**延伸阅读**：[Dynamo §6.2](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（访问倾斜的原话）；[CS168 Lecture #1](http://theory.stanford.edu/~tim/s16/l/l1.pdf)（k/n 是期望值、有方差）。

## 问题 3：虚拟节点不是免费的——代价与替代

**书中在哪**：p.79–82。书列了基本环的两个问题（分区大小不均、key 分布不均），然后说「A technique called virtual nodes or replicas is used to solve these problems」；代价只提了一句「more spaces are needed to store data about virtual nodes」（p.82）。

**问题是什么**：虚拟节点解决了均匀性，但引入了新的运维问题，书几乎没讲。Dynamo 论文（书 ref [3]）自己的 §6.2 说，随机 token 方案（就是书讲的 vnode）在生产里踩了三个坑：新节点加入要从多个邻居「偷」数据，邻居得扫本地存储，「during busy shopping season… the bootstrapping has taken almost a day to complete」；节点变动后 Merkle 树要重算；没法对整个 key 空间做快照。Cassandra 文档列了另外三条：每个 token 多出最多 2×(RF−1) 个邻居，「more combinations of node failures where we lose availability」；repair 变慢；跨 token 范围的操作变慢。还有一个书没提的开销：vnode 数越多，每个客户端 / LB 的环视图越大（Dynamo：成员信息「increases linearly with the number of nodes」）。所以业界后来走了两条路：**存储集群**从随机 vnode 换成固定分区（Dynamo 最终的 Strategy 3、Redis Cluster 的 16384 槽、Cassandra 3.x+ 的确定性 token）；**负载均衡器**保留环但加「有界负载」把溢出顺延。

**图示审查**：图 5-12/5-13 只画「虚拟节点让分区变多」，没画「节点加入时要从几个邻居各拉一点」——Dynamo 说的「bootstrapping 慢」正是这个扇出造成的。环上标签 OCR 不可读，需人工复核。

**名词先看懂**：固定分区 / 哈希槽、确定性 token 分配、有界负载一致性哈希、Merkle 树（反熵校验用的哈希树）——见名词速查表。

**可选方案**（三类框架：解决 = 让 vnode 便宜点；绕开 = 不改环，改查找；消除 = 换固定分区）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 随机 vnode + 限制迁移扇出 | 业界通用（特定场景） | 新节点从每个邻居只拉一小段，后台低优先级扫描 | 扇出仍随 vnode 数线性涨；修不好 bootstrapping 慢 | 小集群 |
| 确定性 token 分配（绕开类） | 业界通用（主流） | Cassandra 3.x+：算出均匀的少量 token，不必 256 个 | 要知道集群规模；加节点要重算 | 存储集群 |
| 固定分区 / 哈希槽（消除类） | 业界通用（主流） | 先切 Q 个等大的槽再分节点；Dynamo Strategy 3、Redis Cluster、Swift；元数据「by three orders of magnitude」更小 | 槽数固定；扩缩容按槽搬 | 有协调者的存储 |
| 有界负载（绕开类） | 业界通用（特定场景） | 目标节点超过「平均 × factor」就顺延到下一个 vnode；HAProxy `hash-balance-factor` 125–200 | 严格一致性被打破（同一 key 可能落两个节点） | LB / 无状态服务 |
| Maglev 查表 | 业界通用（特定场景） | 固定 65537 表，查表 O(1)；Envoy 说比 ring hash 快 5–10× | 删节点时「approximately double the keys will move」 | 大流量 LB |

**⭐ 最佳实践**：先问「这是缓存 / LB 还是存储」。缓存和 LB 保留随机 vnode（元数据小、节点少），均匀性不够就加有界负载而不是无限制加点；存储集群用固定分区（Redis Cluster）或确定性分配（Cassandra 3+），别用随机 vnode 堆均匀——Dynamo 和 Cassandra 都是这么走过来的。面试里能说出「vnode 的代价是迁移扇出和可用性，所以 Dynamo 最后换了固定分区」是加分项。

**伪代码（最佳实践：有界负载查找，绕开类）**：

```text
function lookup_bounded_load(key, ring, loads):  # loads：每节点当前并发数
    if ring.is_empty():                          # 失败路径：环为空
        raise NoNodeError
    h = hash(key)
    start = ring.successor_index(h)              # 顺时针第一个虚拟节点
    avg = average(loads.values())
    for step in 0..ring.size-1:                  # 最多绕一圈
        i = (start + step) % ring.size
        node = ring.node_at(i)
        if loads[node] <= avg * FACTOR:          # FACTOR：HAProxy 建议 125–200，本文取 1.25
            loads[node] += 1
            return node
        # 失败路径：该节点过载 -> 顺延到下一个 vnode（牺牲严格一致性）
    return ring.node_at(start)                   # 全部过载 -> 退回普通一致性哈希
```

**延伸阅读**：[Dynamo §6.2](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（三种策略对比与运维代价）；[Cassandra 架构文档](https://cassandra.apache.org/doc/latest/architecture/dynamo.html)（vnode 的收益与代价各三条）；[HAProxy `hash-balance-factor`](https://docs.haproxy.org/2.9/configuration.html)（有界负载）。

## 问题 4：哈希函数和哈希键怎么选

**书中在哪**：p.75「Assume SHA-1 is used as the hash function f… SHA-1's hash space goes from 0 to 2^160 − 1」；p.75「we map servers based on server IP or name onto the ring」（图 5-5）。

**问题是什么**：书用 SHA-1 举例说哈希空间是 2^160，但它没说清楚三件事。第一，**用什么哈希都行，关键是「混合均匀」**：Tom White 的博客（书 ref [2]）用的是 Java `hashCode` 和 MD5，并说「it is important to have a hash function that mixes well. Most implementations of Object's hashCode do not mix well」；Redis Cluster 用 CRC16，HAProxy 默认「sdbm and avalanche」。SHA-1 没错，但它慢，而且一致性哈希不需要加密强度——除非哈希键是**用户可控**的。第二，**服务器侧用什么做键**：书说「IP 或名字」。用 IP 的坑是云主机换 IP 就整环重排（所有 key 的归属都可能变）；HAProxy 文档说得很直接：「In order to get the same distribution on multiple load balancers, it is important that all servers have the exact same IDs」。第三，**用户可控键的安全问题**（§11 全书性缺失）：如果拿 URL 当哈希键做 CDN / 缓存路由，攻击者可以构造一批哈希到同一个点的 URL，把流量全挤到一个节点——Crosby & Wallach 2003 的「算法复杂度攻击」就是这个原理（「if each element hashes to the same bucket, the hash table will also degenerate to a linked list」）。非加密哈希（CRC16、取模、简单 hash）的碰撞是可以算出来的。反过来说，**请求侧**拿什么做键也要想清楚：CDN 用完整 URL（同一资源带不同查询参数会落到不同节点，命中率下降），API 用用户 ID 或会话 ID（让同一用户的请求尽量落同一节点，方便本地缓存），这两者不能混用。书里只写了「hash the key」，没说 key 是什么。

**图示审查**：图 5-5 标签是 `f(server 0)`，正文说用 IP 或名字——图上没区分，也没画「换 IP 会怎样」。

**名词先看懂**：哈希键、混合性 / avalanche、算法复杂度攻击——见名词速查表。

**可选方案**（三类框架：解决 = 选对哈希和键；绕开 = 加一层间接；消除 = 交给托管服务）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 非加密哈希（Murmur3 / xxHash / CRC16 / FNV） | 业界通用（主流） | 快、均匀；Redis Cluster CRC16、HAProxy sdbm+avalanche | 键用户可控时可被构造碰撞 | 键来自内部（用户 ID、服务名） |
| 加密哈希（SHA-256 / MD5） | 业界通用（特定场景） | 碰撞不可构造，防 hash-flooding；Tom White 推荐 MD5 | 比非加密哈希慢（具体倍数未核实） | 键来自用户（URL、参数） |
| 稳定名字做服务器键 | 业界通用（主流） | 用主机名 / StatefulSet 名 / 区域+实例 ID，不用 IP | 要有稳定的命名体系 | 云环境、K8s |
| 带 salt / 密钥的哈希（绕开类） | 业界通用（特定场景） | 哈希时加随机前缀，让攻击者猜不到 | 多客户端要共享 salt；换 salt 整环重排 | 多租户、公开 API |
| 托管服务默认（消除类） | 业界通用（主流） | Redis Cluster、memcached 客户端、Envoy 的默认哈希 | 不可定制 | 小团队 |

**⭐ 最佳实践**：服务器侧用**稳定名字**（主机名 / StatefulSet 名）做键，绝不裸用 IP；哈希函数：键来自内部用 Murmur3 / CRC16 这类快哈希，键来自用户（URL、参数）用 SHA-256 或带 salt 的哈希；多台 LB / 多个客户端必须用**完全相同的键和哈希**，上线前用同一组样本在两边算一遍比对（本文建议的验证动作）。SHA-1 的 2^160 只是举例，不表示「必须 SHA-1」。

**伪代码（最佳实践：选哈希键与函数）**：

```text
function node_ring_key(node):                       # 服务器侧：稳定键
    if node.stable_name: return node.stable_name    # 主机名 / StatefulSet 名
    if node.az and node.instance_id: return node.az + "/" + node.instance_id
    raise ConfigError("no stable id; refusing IP-only ring")   # 失败路径：只有 IP -> 换 IP 整环重排

function ring_hash(input, user_controlled):
    if input is nil or input.len == 0:              # 失败路径：空键
        raise InvalidKey
    if user_controlled:                             # URL / 参数等用户可控键
        return sha256(SALT + input)[0:8]            # 加密哈希 + salt，防构造碰撞
    return murmur3_64(input)                        # 内部键用快哈希

# 上线前自检：两个客户端 / 两台 LB 对同一组样本算出的节点必须一致
assert map(ring_hash, samples, client_A) == map(ring_hash, samples, client_B)
```

**延伸阅读**：[Crosby & Wallach, USENIX Security 2003](https://www.usenix.org/legacy/events/sec03/tech/full_papers/crosby/crosby.pdf)（算法复杂度攻击）；[HAProxy `hash-type`](https://docs.haproxy.org/2.9/configuration.html)（server ID 一致、默认哈希）；[Tom White](https://tom-e-white.com/2007/11/consistent-hashing.html)（混合性）。

## 问题 5：谁来算哈希、环视图怎么保持一致

**书中在哪**：全章。图 5-1 到 5-15 只有环、服务器、key 三个元素，没有「客户端」「代理」「协调者」任何一个角色。

**问题是什么**：书里的「查找」永远是「从 key 的位置顺时针走」，但没说是**谁**在走。两种部署形态的答案完全不同。**客户端自算**——每个客户端进程都保存一份环（谁在环上、在哪个位置），本地 O(log N) 查一下就直接连目标节点，没有代理；Tom White 原话「it is only the client that needs to implement the consistent hashing algorithm - the memcached server is unchanged」，Redis Cluster、memcached 客户端、Cassandra 驱动都是这样。**代理算**——Envoy / HAProxy / nginx 做哈希，客户端不知道环的存在，Envoy 文档说环哈希「is only effective when protocol routing is used that specifies a value to hash on」。两种形态共同的坑是**环视图不一致**：客户端 A 的环里有 5 台、B 的环里有 4 台（还没收到新增通知），同一个 key 两边算出不同节点——对缓存就是击穿，对存储就是写错地方。Cassandra 靠 gossip 传播 token 映射（「As token information propagates via gossip it is also the control plane for teaching nodes which endpoints own what data」），Redis Cluster 靠 MOVED 重定向让客户端自己纠正。书里一个字没提。

**图示审查**：全部 15 张环图都缺「角色」——环画在中间，没有箭头说明「谁读它」。这是全章最大的图示缺失，也是 §11「调用韧性」在本章的落点：环视图过期时怎么办，等价于「服务发现数据过期时怎么办」。

**名词先看懂**：环视图、MOVED / ASK 重定向、gossip——见名词速查表。

**可选方案**（三类框架：解决 = 让视图传播更快更准；绕开 = 把计算集中到代理；消除 = 服务端重定向，客户端不用环）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 客户端环 + 版本号推送 | 业界通用（主流） | 环带单调递增版本号，从配置中心 / gossip 推给所有客户端；旧版本丢弃 | 推送有延迟；客户端要实现协议 | memcached 客户端、Cassandra 驱动 |
| 代理算哈希（绕开类） | 业界通用（主流） | Envoy ring hash / HAProxy consistent / nginx ketama；客户端无感 | 代理是必经点，要多副本；每副本视图要一致 | K8s 服务网格、LB |
| 服务端重定向（消除类） | 业界通用（主流） | Redis Cluster：客户端连错节点收 MOVED / ASK，自己更新映射 | 多一跳；客户端要处理两种错误 | 存储集群 |
| 客户端定期拉全量 | 过渡方案 | 每隔 N 秒拉一次节点列表重建环 | 窗口期内不一致；拉全量有冲击 | 小规模、变更少 |
| 不做一致性保证 | 不推荐 | 各客户端各自发现节点 | 同 key 不同节点，缓存击穿 | — |

**⭐ 最佳实践**：有代理（Envoy / HAProxy / nginx）就让代理算，客户端不管环；没有代理就用「客户端环 + 版本号」：环每次变更版本号 +1，客户端只接受更高版本，收到后**原子替换**（读者拿快照，不加锁）。存储集群再加一层服务端重定向兜底（MOVED / ASK）。无论哪种形态，上线前验证「同一 key 在所有客户端 / 所有 LB 上算出同一个节点」。本文建议版本号用单调递增整数，不是标准。

**伪代码（最佳实践：带版本号的环视图更新与查找）**：

```text
function on_ring_update(new_ring):              # 从配置中心 / gossip 收到新环
    if new_ring.version <= local_ring.version:  # 失败路径：乱序或旧消息
        return                                  # 直接丢弃
    diff = diff(local_ring, new_ring)
    local_ring = new_ring                       # 原子替换引用，读者不加锁
    metrics.gauge("ring_version", new_ring.version)
    if diff.removed_nodes.size > ring.size / 3: # 失败路径：一次下线超过 1/3（本文假设）
        alert("mass ring change; suspect network partition, not decommission")

function get(key, mode):                       # mode：cache 或 storage
    r = local_ring.snapshot()                   # 拿快照，中途被替换也不影响本次
    node = r.lookup(key)
    if node.reachable(): return node
    if mode == cache: return next_vnode(r, key) # 缓存读可绕开（会 miss，不致命）
    return redirect(node)                       # 存储：不能绕，交给 MOVED/ASK 或报错
```

**延伸阅读**：[Tom White](https://tom-e-white.com/2007/11/consistent-hashing.html)（客户端实现 TreeMap + tailMap）；[Cassandra 架构文档](https://cassandra.apache.org/doc/latest/architecture/dynamo.html)（gossip 传播 token 映射）；[Redis Cluster spec](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)（MOVED / ASK）；[groupcache/consistenthash](https://pkg.go.dev/github.com/golang/groupcache/consistenthash)（客户端库的样子）。

## 问题 6：「goes offline」是崩了还是删了——临时故障不该重平衡

**书中在哪**：p.73「if server 1 goes offline, the size of the server pool becomes 3」；p.78 Remove a server（图 5-9）；p.83（图 5-15）。

**问题是什么**：书从取模讲到环，「server 1 goes offline」和「remove a server」是同一件事：节点没了，key 要重新分配。但真实系统里这是两种完全不同的事件。**崩溃 / 网络抖动**：节点几分钟就回来了，它负责的缓存还在；如果你在它超时的那一刻就把它从环上摘掉，它负责的所有 key 立刻 miss、全去打源站——这正是 Tom White 说的「This can be catastrophic since the originating content servers are swamped」。**计划内缩容**：运维确认要下线，数据要先迁走再摘。Cassandra 文档的原则是：「Cassandra will never remove a node from gossip state without explicit instruction from an operator via a decommission operation… to allow Cassandra nodes to temporarily fail without causing data to needlessly re-balance」，而且同时迁移多个副本会「violate monotonic consistency and can even cause data loss」。书把两者混为一谈，读者会在生产里做出「一超时就摘节点」的灾难操作。反过来，对**存储**来说，「真删了却不摘」也有代价：被删节点的 key 没人接管，读写都报错。所以两种事件各有一个正确动作——临时故障：留在环上、读走副本或顺延；永久删除：先迁走再摘。判断依据不是「超时多久」，而是「有没有人确认它是真的走了」。

**图示审查**：图 5-9 把被移除的 s1 画成**颜色变暗**（像素分析：蓝色 (60,179,221) 变成 (165,89,119)），图例里 s1 还在；图 5-15 同一场景却用**红色**标被移除的 s1。两张图、两种画法，都没说这是「崩了」还是「删了」，也没画「如果它回来了怎么办」。需人工复核颜色含义。

**名词先看懂**：临时故障 vs 永久移除、宽限期——见名词速查表。

**可选方案**（三类框架：解决 = 给摘节点加条件；绕开 = 临时故障时路由跳过；消除 = 缓存场景靠 TTL）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 宽限期 + 运维确认才摘 | 业界通用（主流） | 节点不可达先标 suspect，超过宽限期且运维确认 decommission 才从环上删并迁移 | 恢复慢的故障期间该节点 key 持续 miss | 存储、有运维的团队 |
| 临时故障路由跳过（绕开类） | 业界通用（主流） | 节点留在环上，查找时如果它不可达就顺延到下一个 vnode（缓存读） | 牺牲严格一致性；存储写不能这么做 | 缓存、无状态读 |
| 惰性过期（消除类） | 业界通用（主流） | 缓存节点崩溃不摘，请求打过去失败就回源；节点回来缓存还在 | 期间 miss 率上升 | 纯缓存 |
| 一超时就摘 | 不推荐 | 书 p.73 的字面意思 | 抖动一次全量 miss；Dynamo 说重平衡代价很大 | — |
| 多副本 + 故障切换 | 业界通用（主流） | 每个 vnode 有 RF 份副本，主挂了读副本；Cassandra / Redis Cluster | 存储 × RF | 存储 |

**⭐ 最佳实践**：区分两种事件：**不可达**只标 suspect，节点留在环上，读请求顺延到下一个 vnode（缓存）或读副本（存储），**不迁移数据**；超过宽限期（本文假设 30 秒，Envoy 故障检测量级，具体默认值未核实）且运维确认 decommission，才从环上删除并触发问题 7 的迁移。节点恢复时只清 suspect 标记，缓存原样可用。一句话：**环的变化是运维动作，不是超时动作**。

**伪代码（最佳实践：suspect → 宽限期 → 确认后摘除）**：

```text
function on_node_unreachable(node):             # 心跳失败
    if node.suspect_since is nil: node.suspect_since = now()   # 只标记，不动环

function reconcile():                           # 周期任务，每秒
    for node in ring.nodes:
        if node.reachable:                      # 恢复：清标记，缓存原样可用
            node.suspect_since = nil; continue
        if node.suspect_since is nil: continue
        if now() - node.suspect_since < GRACE:   # GRACE 本文假设 30s
            continue                             # 宽限期内：留在环上，读请求顺延（问题 5）
        if operator.confirmed_decommission(node):
            affected = ring.remove(node)         # 确认缩容才摘
            start_migration(affected, node)      # 触发问题 7
        # 失败路径：超时但没确认 -> 什么都不做，等人工判断
```

**延伸阅读**：[Cassandra 架构文档](https://cassandra.apache.org/doc/latest/architecture/dynamo.html)（不自动摘节点的原因）；[Tom White](https://tom-e-white.com/2007/11/consistent-hashing.html)（摘节点 = 缓存风暴）；[Redis Cluster spec](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)（副本迁移）。

## 问题 7：受影响的 key 怎么搬——缓存和存储的答案相反

**书中在哪**：p.82–83「Find affected keys」两段 + 图 5-14 / 5-15。

**问题是什么**：书讲清了「受影响区间怎么找」：加节点时从新节点逆时针走到上一个服务器；删节点时从被删节点逆时针走到上一个服务器，这段 key 搬到下一个服务器。然后就没有了——**谁**去搬、**什么时候**搬、搬到一半来了读写怎么办、搬到一半目标节点又挂了怎么办，一个字没提。而且答案取决于场景。**缓存**可以什么都不搬（CS168 脚注原话「In the original Web caching context, one can get away with doing nothing」）——请求打到新节点 miss，回源一次就好，旧节点上的副本没人再访问，等 TTL 过期自动消失。**存储**必须搬，而且要在搬的过程中同时处理读写：Redis Cluster 用 ASK 重定向（槽正在迁移时让客户端去目标节点问），Dynamo 说扫描本地存储搬数据「scans are highly resource intensive operations」，得低优先级后台跑，忙季「almost a day」。

**图示审查**：这是本章最硬的一个图示问题——**图 5-14 与图 5-8 除标题外逐像素相同**（pdfimages 抽出 p.78 与 p.83 两图，阈值 >30 的差异仅 1601 像素，全部在标题行 "Figure 5-8" vs "Figure 5-14"）。正文说「In Figure 5-14… The affected range starts from s4 and moves anticlockwise around the ring until a server is found (s3)」，但图上没有任何区间标注、没有箭头、没有 s3 到 s4 的高亮，读者看到的就是加节点那张图。图 5-8 本身图例漏了 s4、环内还有一个 OCR 不可读的红色图形（需人工复核）。按角度布局（s4 在 20°、s3 在 315°、k0 在 350°）正文的「逆时针到 s3」是对的，只是图没画。

**名词先看懂**：受影响区间、惰性迁移 vs 主动迁移、ASK 重定向——见名词速查表。

**可选方案**（三类框架：解决 = 把搬运做成协议；绕开 = 迁移中重定向；消除 = 缓存不搬）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 缓存不搬，靠 miss + TTL（消除类） | 业界通用（主流） | 换了归属的 key 第一次访问 miss 回源；旧副本等过期 | 新节点短时回源压力大（Tom White 的「swamped」） | 纯缓存 |
| 后台限速搬运 + 导入中状态 | 业界通用（主流） | 目标节点先宣告「导入中」，低优先级扫描、分批搬，完成后原子切换；Cassandra bootstrap | 慢（Dynamo 忙季近一天）；要限速 | 存储 |
| 迁移中重定向（绕开类） | 业界通用（主流） | Redis Cluster ASK：迁移中的 key 这次去目标节点拿，下次还回原节点 | 客户端要实现 ASK；多一跳 | 存储 |
| 双写过渡 | 业界通用（特定场景） | 迁移期间新旧节点都写，读旧节点 | 写放大 2×；何时停双写要判断 | 强一致存储 |
| 同步全量搬完再切 | 不推荐 | 停写 → 搬 → 切 | 停机；Dynamo 说过扫描很重 | — |

**⭐ 最佳实践**：先分场景。**缓存**：不搬，接受新节点短时 miss；想减轻回源就预热——搬一小部分最热的 key（本文建议，不是标准）。**存储**：目标节点先以「导入中」身份加入环（此时查询走旧节点），后台限速扫描受影响区间、分批复制，每批可中断可回滚，全部完成后原子切换归属。失败路径三种：运维叫停 → 暂停并保持导入中；目标节点挂了 → 回滚，范围回到原节点；源节点挂了 → 从副本读。面试里说清「缓存靠 miss 回源、存储要限速搬 + ASK」就到位了。

**伪代码（最佳实践：存储的限速迁移，含三种失败路径）**：

```text
function migrate(range, sources, target, mode):   # mode：cache 或 storage
    if mode == cache: return                    # 消除类：缓存不搬，靠 miss + TTL
    if not target.reachable():                  # 失败路径 0：目标一开始就不可达
        return FAILED
    target.join_as_importing(range)             # 先宣告导入中：读仍走旧节点
    for key in sources.scan(range, rate_limit = LOW):   # 低优先级、限速扫描
        if stop_requested: return PAUSED        # 失败路径 1：运维叫停 -> 保持导入中
        if not target.reachable():              # 失败路径 2：目标挂了 -> 回滚
            target.leave_importing(range); return FAILED
        src = pick_alive(sources, key)          # 失败路径 3：源挂了 -> 从副本读
        if src is nil: log_skip(key); continue
        target.put(key, src.get(key))
    ring.apply(range -> target)                 # 全部完成：原子切换归属
    sources.delete_later(range)                 # 旧副本延迟清理
    return DONE
```

**延伸阅读**：[Redis Cluster spec](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)（ASK 重定向）；[Dynamo §4.2 / §6.2](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（扫描代价与三种策略）；[CS168 脚注 6](http://theory.stanford.edu/~tim/s16/l/l1.pdf)（缓存不搬的理由）。

## 问题 8：环还是槽——什么时候不该用一致性哈希

**书中在哪**：全章；GLOSSARY 第一章把「一致性哈希 / 哈希槽」放在同一行。

**问题是什么**：书把一致性哈希当成「分片的答案」，但另一条路线书里没讲：**固定分区 / 哈希槽**——先把哈希空间切成固定数量的槽（Redis Cluster 是 16384 个，「HASH_SLOT = CRC16(key) mod 16384」），再把槽分给节点。它和环的区别是：环上服务器位置是随机的、每个 key 归属靠「顺时针找下一个」；槽位是预先切好的、每个 key 归属靠「取模到槽、查槽→节点表」。Dynamo 论文 §6.2 记录了从随机 token（Strategy 1）到固定分区（Strategy 3「Q/S tokens per node, equal-sized partitions」）的演变，原话：「Compared to Strategy 1, Strategy 3 achieves better efficiency and reduces the size of membership information maintained at each node by three orders of magnitude」。Cassandra 3.x+ 的确定性 token 分配、OpenStack Swift 的「Partitioned consistent hashing ring」都是往「固定分区 + 确定性映射」靠。**什么时候不该用环**：有协调者（Redis Cluster 的 gossip、Cassandra 的 gossip）、需要客户端缓存「槽→节点」表、希望扩缩容按槽整块搬——这些场景槽位更简单、元数据更小。**什么时候该用环**：没有协调者（memcached 客户端直连）、节点列表由外部配置给出、LB 场景——这时槽位需要的「全局一致的分区表」反而难维护。

**图示审查**：书没有一张槽位图，这是整类方案缺失。GLOSSARY 把两个术语并成一行，读者会以为是同一件事。

**名词先看懂**：固定分区 / 哈希槽、确定性 token 分配、哈希标签——见名词速查表。

**可选方案**（三类框架：解决 = 把环调好；绕开 = 确定性 token；消除 = 固定槽位）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 一致性哈希环 + vnode | 业界通用（主流） | 随机点、顺时针查找；nginx / HAProxy / Envoy / memcached 客户端 | 元数据随节点×vnode 线性涨；位置随机 | 无协调者：缓存、LB |
| 确定性 token（绕开类） | 业界通用（主流） | 保留环的查找方式，但 token 位置算出来而非随机 | 要知道集群规模 | Cassandra 3.x+ |
| 固定槽位（消除类） | 业界通用（主流） | Redis Cluster 16384 槽、Dynamo Strategy 3、Swift | 槽数固定；要维护槽→节点表 | 有协调者的存储 |
| Maglev 查表 | 业界通用（特定场景） | 65537 项表，O(1) 查找 | 删节点迁移约翻倍；表固定 | 大流量 LB |
| 取模 | 不推荐 | `hash % N` | 扩缩容几乎全量迁移 | — |

**⭐ 最佳实践**：用三个问题决定。① 有没有协调者（配置中心、gossip、控制面）？没有 → 环 + vnode（问题 1）。② 客户端能不能缓存「槽→节点」表并处理重定向？能 → 固定槽位（Redis Cluster 模式）。③ 需不需要加权 / 异构机器？需要 → 环 + 加权 vnode，或槽位按机器数量不均等分。大团队常见组合是：**缓存层用环、存储层用槽**，两者不冲突。面试里能说出「Redis Cluster 没有一致性哈希环，它是固定槽位」就是一个区分点。

**伪代码（最佳实践：三问选分区方案）**：

```text
function choose_partitioning(req):
    if req.nodes.is_empty:                      # 失败路径：节点列表为空
        raise NoNodeError
    if req.coordinator is nil:                  # 问 1：没有协调者
        return ring_hash(vnodes = tuned_by_skew(req))      # 环 + vnode（问题 1）
    if req.client_can_cache_map:                # 问 2：客户端能缓存槽表并处理 MOVED/ASK
        return fixed_slots(count = 16384)       # Redis Cluster 路线
    if req.is_storage:                          # 问 3：存储但不能改客户端
        return deterministic_tokens()           # Cassandra 3.x+ 路线
    return ring_hash(vnodes = 200, weighted = req.heterogeneous)   # 兜底：默认环
```

**延伸阅读**：[Redis Cluster spec](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)（16384 槽、hash tag、MOVED/ASK）；[Dynamo §6.2](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)（三种策略）；[OpenStack Swift ring](https://docs.openstack.org/swift/latest/ring.html)（Partitioned consistent hashing）。

## 最佳实践速查表

| 场景 | 用什么 | 关键参数 / 动作 | 来源 |
|---|---|---|---|
| 缓存客户端路由（memcached） | 环 + 随机 vnode，客户端自算 | 起点 100–200 点；用稳定名字做键；版本号推环视图 | Tom White / CS168 |
| LB（Envoy / HAProxy / nginx） | 环 + vnode，或 Maglev | Envoy 监控 min/max_hashes_per_host；HAProxy factor 125–200 | Envoy / HAProxy / nginx 文档 |
| 存储集群（Redis） | 固定槽位 16384 | 客户端处理 MOVED / ASK；hash tag 聚合相关 key | Redis Cluster spec |
| 存储集群（Cassandra） | 确定性 token | 2.x 随机 256 → 3.x+ 确定性少量；临时故障不摘节点 | Cassandra 文档 |
| 节点抖动 | 只标 suspect，不摘 | 宽限期（本文假设 30s）+ 运维确认 | Cassandra 文档 |
| 加 / 删节点迁移 | 缓存不搬；存储限速搬 + 导入中 | 可中断、可回滚、原子切换 | Dynamo / CS168 |
| 热 key | 复制 / 子分区 / 本地缓存 | 一致性哈希不解决 | Dynamo §6.2 |
| 用户可控哈希键 | 加密哈希 + salt | 防构造碰撞 | Crosby & Wallach 2003 |

## 第二遍重读

### 每题的漏网方案（第一版没想到的）

| 题 | 第一版漏掉的方案 | 归类 | 为什么漏 |
|---|---|---|---|
| 1 vnode 数 | Rendezvous / HRW（最高随机权重）：没有环、每次对所有节点算 `hash(key, node)` 取最大、天然加权、少迁移 | 解决 | 本次未查到可达来源，只记名字（待核实） |
| 2 热 key | 一致性哈希 + 请求级「功率选择」（power of two choices）：随机挑两个 vnode 把请求发给负载低的那个 | 绕开 | Envoy least-request 文档里有 P2C，但那是 LB 层不是哈希层 |
| 3 vnode 代价 | 把 vnode 当「逻辑节点」做机架感知：同一物理机的 vnode 跨机架分散 | 解决 | Cassandra 的 snitch / rack awareness，书第六章才讲 |
| 4 哈希键 | 对 key 做规范化（小写、去尾斜杠）再哈希，避免同一资源两个落点 | 消除 | CDN 场景常见，本次没找到可达来源 |
| 5 环视图 | 客户端只缓存「槽→节点」而不是整个环（Redis Cluster 做法），减少不一致窗口 | 消除 | 已在问题 8 提到，问题 5 第一版没想到交叉引用 |
| 6 崩 vs 删 | 「有界负载」本身就是临时故障的绕开手段（过载顺延 = 不可达顺延） | 绕开 | 问题 3 和问题 6 的方案可以互通 |
| 7 迁移 | 整类缺失：**迁移期间的监控**（迁移速率、剩余 key 数、目标磁盘水位）和 **背压**（目标写不进就暂停） | 整类缺失 | 书没有、查证来源也只提了「限速」 |
| 8 环 vs 槽 | 槽位也可以做一致性哈希式的「最少迁移」——Dynamo Strategy 3「When a node leaves the system, its tokens are randomly distributed to the remaining nodes」 | 消除 | 第一版以为槽位一定要人工重分片 |

### 我还没想透的问题

1. **Maglev 的「稳定性差一倍」是在什么拓扑下测的？** 只有 Envoy 一家的转述，原论文不可达；如果只有 3 个节点，65537 的表够不够均匀？
2. **Rendezvous / HRW 为什么没有成为主流？** 每次 O(N) 计算、无环、天然加权——在 N ≤ 100 的 LB 场景应该够快。是网络库实现少，还是有别的坑（比如删除节点时的迁移量）？待查可达来源。
3. **有界负载的 factor 怎么定？** HAProxy 说 125–200「reasonable」，但原论文（Microsoft Research）不可达；factor 和 vnode 数、节点数的关系不清楚。
4. **确定性 token 分配加节点时要重算全部 token 吗？** Cassandra 文档说「intelligently picks tokens」，但重算会不会导致已有 key 大量迁移？如果是，它和随机 vnode 的「只迁移 1/N」矛盾。待读 Cassandra 源码或 design doc。
5. **Cassandra 当前 `num_tokens` 默认值**（cassandra.yaml 页面抓取失败）：只知道「256 → 更低」，具体是 16 还是 32 未核实。
6. **客户端环视图的「版本号」在无协调者场景从哪来？** memcached 客户端通常靠配置列表，没有版本号；Ketama 实现之间怎么保证多客户端一致？可能是「根本不保证，靠运维同时改配置」——这是一个值得追问的空白。
7. **哈希函数跨语言一致性**：Java 的 `hashCode` 和 Python 的 `hash()` 对同一字符串结果不同；用 MD5/SHA 则一致。一致性哈希库选型时「同一 key 两边算出同一个点」需要实测，本文只给了 assert 建议，没给验证方法。

## 附录 A：数字与来源

| 数字 | 值 | 来源 / 性质 |
|---|---|---|
| k/n 迁移比例 | 期望值，有方差 | CS168：「in expectation… only a 1/n fraction… There is non-trivial variance」 |
| 5% / 10% 标准差 | 200 / 100 个副本 | Tom White 模拟：**10 个缓存、10,000 个 key**（书省略了条件） |
| k ≈ log₂ n | CS168 的参数建议 | CS168 Lecture #1 §1.4 |
| 256 | Cassandra 2.x 随机 token 默认值 | Cassandra 架构文档 |
| 16384 | Redis Cluster 槽数 | Redis Cluster spec |
| 65537 | Maglev 固定表大小 | Envoy 文档转述（原论文未核实） |
| 125–200 | HAProxy `hash-balance-factor` 建议值 | HAProxy 2.9 配置手册 |
| 「almost a day」 | Dynamo 忙季 bootstrap 时长 | Dynamo §6.2 |
| 「three orders of magnitude」 | Strategy 3 比 Strategy 1 节省的成员信息量 | Dynamo §6.2 |
| 2×(RF−1) | 每个 token 引入的额外邻居数上限 | Cassandra 架构文档 |
| 6/8 | 表 5-1 → 5-2 换服务器的 key 数 | 本文按哈希值独立计算（取模列 OCR 不可读） |
| 30 秒宽限期、1000 次/秒、N=3、1.5×、1/3 | 问题 2 / 5 / 6 的阈值 | **本文假设，不是标准** |
| 「10 节点 200、1000 节点约 2000」 | 按 k ≈ log₂ n 的推算 | 本文推算，不是标准 |

## 附录 B：未核实清单（本机不可访问，未进正文）

| 来源 | 书中位置 | 用途 | 状态 |
|---|---|---|---|
| en.wikipedia.org/wiki/Consistent_hashing | ref [1]、p.75 引文 | k/n 定义 | 000，本机不可访问；改用 CS168 |
| blog.discord.com（Medium） | ref [5] | Discord 的用法 | 000，本机不可访问；正文未提 Discord |
| static.googleusercontent.com/…/44824.pdf（Maglev 原论文） | ref [7] | Maglev §3.4 / §5.3 | 000；只引 Envoy 文档的转述 |
| Karger et al. 1997（ACM DL 403 / CMU 404 / citeseerx 301） | p.79「Karger et al. at MIT [1]」 | 原始论文 | 未达；标题经 Dynamo / CS168 参考文献确认 |
| github.com/RJ/ketama（nginx/Envoy 提到的 ketama 原始库） | — | 每 server 点数 | webfetch 超时 |
| raw.githubusercontent.com（groupcache cache.go） | — | 默认 replicas | 000 |
| cassandra.apache.org/…/cass_yaml_file.html | — | `num_tokens` 当前默认值 | 页面抓取为空 |
| Microsoft Research 的 bounded-load 论文 | — | factor 的理论依据 | 未尝试（Microsoft 系本机不可达）；只引 HAProxy |
| SipHash 作为 hash-flooding 对策 | 问题 4 | 带密钥哈希 | 未查可达来源；Crosby 论文提的是 universal hashing |
| Murmur3 是 Cassandra 的哈希函数 | 问题 4 | 哈希函数举例 | 常见说法，未抓到官方页面 |
| Envoy 故障检测的默认超时 | 问题 6 | 宽限期参考 | 未查；正文标「未核实」 |

需人工复核的图（17 张里 9 张）：表 5-1 / 表 5-2（取模列）、图 5-8（图例漏 s4、红色图形）、图 5-9（变暗含义）、图 5-10（s1 是否画成「将移除」）、图 5-11（key 标签）、图 5-12 / 5-13（虚拟节点标签）、图 5-14（确认无区间标注）、图 5-15（红色含义）。
