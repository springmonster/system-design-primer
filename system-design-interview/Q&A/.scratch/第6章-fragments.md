# 第六章 fragments（设计键值存储 · grilling 探索稿）

> 状态：**只完成阶段 0 + 阶段 1**（主会话额度限制）。阶段 2–5 由续跑者从本文件接手，见文末「交接说明」。
> 规则：碎片可读即可，不要求冷读者看懂；本文件只进不出，结构化到 Q&A-第6章.md 时从这里取料。
> 本文件引用的 RFC / 标准编号一律视为待核实；本章未引用 RFC。书 ref 里的编号 [1]–[10] 是书的参考文献序号，不是标准号。
> OCR 控制成本：每张图最多 psm 默认 + psm 11 两遍；读不出的小标签直接记「需人工复核」。

## 阶段 0：页码 / 行号 / 图清单

### 页码区间（已核实）

- **PDF 页码区间：p.87–p.109（共 23 页）**。
  - 核实方法：`pdftotext -f N -l N -layout` 逐页看首页行。p.86 首行 `Reference materials`（第五章参考文献）；p.87 首行 `CHAPTER 6: DESIGN A KEY-VALUE STORE`；p.108 首行 `Summary`；p.109 首行 `Reference materials`（本章参考文献，[1]–[10]）；p.110 首行 `CHAPTER 7: DESIGN A UNIQUE ID GENERATOR IN DISTRIBUTED SYSTEMS`。
  - 再用 `pdftotext -f 87 -l 109` 按分页符 `\f` 切分，得到 23 个非空页块，与页码差一致。
  - **与主会话粗核一致**。
- **markdown 行号区间：第 1351–1740 行**。
  - 核实方法：grep `^# CHAPTER` 得第 1351 行 `# CHAPTER 6: DESIGN A KEY-VALUE STORE`，第 1737 行 `# Reference materials`，第 1741 行 `# CHAPTER 7`。故本章 = 1351–1740（1739 行是参考文献单行，1740 空行）。
  - 注意：markdown 把 10 条参考文献挤在**一行**（第 1739 行），且图 6-2 与 6-3 的引用被断行拆成 `Figure 6-\n2` / `Figure 6-\n3`，grep 时要留心。
- 页码 → 行号映射（便于引用）：p.87≈1351–1365；p.88≈1373–1389；p.89≈1391–1399（单机 KV）；p.90≈1401–1427（CAP）；p.91≈1429–1437；p.92≈1441–1449；p.93≈1451–1487（组件清单 + 数据分区）；p.94≈1497–1501（复制）；p.95≈1507–1519（N/W/R 定义）；p.96≈1521–1549；p.97≈1551–1563（版本冲突图 6-7/6-8）；p.98≈1565–1577（vector clock 定义 + 图 6-9）；p.99≈1579–1600（祖先/兄弟判定 + 缺点 + 失败检测开头）；p.100≈1603–1631（gossip 图 6-10/6-11）；p.101≈1633–1645（sloppy quorum / hinted handoff 图 6-12 + anti-entropy 开头）；p.102≈1647–1663（Merkle 步骤 1–3，图 6-13/6-14/6-15）；p.103≈1665–1669（图 6-16 + 比较 + 100 万桶）；p.103–104≈1671–1673（数据中心宕机）；p.104≈1675–1693（架构图 6-17）；p.105≈1695–1703（图 6-18 + 写路径开头）；p.106≈1705–1729（SSTable 注 + 读路径图 6-20/6-21）；p.108≈1731–1735（总结表）；p.109≈1737–1739（参考文献）。
  - 说明：页码→行号的边界靠 pdftotext 分页与 markdown 段落对齐推断，个别段落跨页（如 p.105/p.106 的写路径三条）以 pdftotext 分页为准。

### `pdfimages -list -f 87 -l 109` 图清单（23 张）

| # | PDF 页 | 资产文件 | 尺寸(px) | ppi | 大小 | 备注 |
|---|---|---|---|---|---|---|
| 1 | 87 | p087-img01 | 941×267 | 150 | 18.6K | 数据片段示例图（非 Figure 编号） |
| 2 | 90 | p090-img01 | 657×657 | 150 | 20.1K | 图 6-1 CAP 三角 |
| 3 | 91 | p091-img01 | 933×873 | **205** | 52.1K | 图 6-2 理想情况（三副本） |
| 4 | 92 | p092-img01 | 933×873 | **201** | 53.4K | 图 6-3 n3 宕机 |
| 5 | 93 | p093-img01 | 1059×1143 | **194** | 76.6K | 图 6-4 环上 8 台服务器 |
| 6 | 94 | p094-img01 | 675×741 | 150 | 22.2K | 图 6-5 复制 N=3 |
| 7 | 95 | p095-img01 | 639×633 | 150 | 29.6K | 图 6-6 N/W/R 例 |
| 8 | 97 | p097-img02 | 780×492 | 150 | 25.8K | 图 6-7 两副本同值 |
| 9 | 97 | p097-img01 | 798×407 | 150 | 19.8K | 图 6-8 两副本冲突 |
| 10 | 98 | p098-img01 | 805×892 | 150 | 36.7K | 图 6-9 vector clock 例 |
| 11 | 100 | p100-img02 | 610×657 | 150 | 34.1K | 图 6-10 all-to-all |
| 12 | 100 | p100-img01 | 941×402 | 150 | 31.1K | 图 6-11 gossip |
| 13 | 101 | p101-img01 | 1143×1143 | **218** | 109K | 图 6-12 hinted handoff |
| 14 | 102 | p102-img03 | 1353×528 | **216** | 76.0K | 图 6-13 分桶 |
| 15 | 102 | p102-img02 | 940×200 | 150 | 27.5K | 图 6-14 桶内哈希 |
| 16 | 102 | p102-img01 | 940×276 | 150 | 38.2K | 图 6-15 每桶一个哈希节点 |
| 17 | 103 | p103-img01 | 940×490 | 150 | 47.4K | 图 6-16 向上建树 |
| 18 | 104 | p104-img01 | 941×570 | 150 | 32.3K | 图 6-17 系统架构 |
| 19 | 105 | p105-img02 | 658×705 | 150 | 34.5K | 图 6-18 节点职责 |
| 20 | 105 | p105-img01 | 940×499 | 150 | 27.6K | 图 6-19 写路径 |
| 21 | 106 | p106-img02 | 940×478 | 150 | 29.8K | 图 6-20 读路径命中内存 |
| 22 | 106 | p106-img01 | 940×472 | 150 | 31.7K | 图 6-21 读路径走磁盘 |
| 23 | 108 | p108-img01 | 1355×1056 | **216** | 210K | 总结表（非 Figure 编号） |

- **ppi 异常（非 150，疑为后期重绘/补图）共 7 张**：p091（205）、p092（201）、p093（194）、p101（218）、p102-img03（216）、p108（216）。
  - 这 7 张尺寸也明显比同章其他图大或分辨率高。写作时若图文有出入，优先怀疑这几张是后改的，与正文原话可能不同步。
  - 同一页三张 Merkle 图（6-13/6-14/6-15）ppi 不同：6-13 是 216，6-14/6-15 是 150 → 三步图不是同一批画的，风格可能不一致。
- 无图的页：p.88、89、96、99、103（仅图 6-16）、107、109。

### 环境

- tesseract、pdftotext、pdfimages、python3 + PIL 均可用。
- 临时目录：`/private/var/folders/1d/b7_57xpj3qd05mxxy0kp1s3m0000gn/T/opencode/ch6/`（分页文本 `ch6_paged.txt`、OCR 输出、pdfimages 抽出的原图）。

## 阶段 1-A：图示逐张审查（23 张，全部直接目视原图 + tesseract psm 3/11 交叉；标注「目视」= 我看了图片本身，不是猜 OCR）

> 方法说明：本次 Read 工具能直接显示 PNG，所以 23 张图都以目视为准、OCR 做交叉验证。psm 3 对环上小标签（s0–s7、n0–n7）几乎全失败，psm 11 也只读出 `keyo`；目视全部可读，**本章没有一张图需要人工复核小标签**。需人工复核的只剩「图本身画错/画漏」的几处（见表）。
> 相邻图差分：图 6-2 vs 6-3 用 `pdfimages -f 91 -l 92` 抽原图逐像素差分（阈值 40），差异 bbox (553,592)-(893,858) 共 3127 px，**全部在 n3 气缸区域**（红叉 + 附近），三条连线一个像素没变；图 6-20 vs 6-21 整图 25659 px 不同，是真重画不是复用。

| # | 图/表 | 页 | 资产 | 目视内容 | 与正文 | 缺什么 / 问题 | 复核 |
|---|---|---|---|---|---|---|---|
| 1 | 表 6-1 | p.87 | p087-img01 | Key/value：145→john、147→bob、160→Julia | ✓ | 正文说「短 key 更好」没给理由；三个 key 都是短数字 | — |
| 2 | 图 6-1 | p.90 | p090-img01 | 三个两两相交圆：Consistency（蓝，上）、Availability（绿，左下）、Partition Tolerance（黄，右下）；交集标 CA / CP / AP；**三圆中心没有 CAP 标签** | ✓ 与「三选二」一致 | CA 区域画得和 CP/AP 一样大、一样实，正文却说「CA 系统在现实中不存在」——图没有任何视觉区分（虚线/打叉）。整张图是 Brewer 自己后来都嫌误会的「2-of-3」画法（PACELC 待查）。也没标 Dynamo/Cassandra 落在哪个区 | 需人工复核（设计层面：CA 区该不该画） |
| 3 | 图 6-2 | p.91 | p091-img01 | 三个数据库气缸 n1（上）、n2（左下）、n3（右下），三条**无箭头实线**连成三角 | 正文「写入 n1 自动复制到 n2、n3」 | 没有箭头→看不出谁复制给谁；没有客户端→谁写 n1？没有数据→「复制了什么」看不到；205 ppi 后期重绘 | — |
| 4 | 图 6-3 | p.92 | p092-img01 | 与 6-2 逐像素相同，**仅 n3 气缸多一个红叉**；n1–n3、n2–n3 连线仍是实线 | 正文「n3 宕机，无法与 n1 n2 通信」 | **图文矛盾**：红叉 = 节点崩溃，连线没断 = 网络没分区。CAP 的 P 是**网络分区**（链路断、节点活着），图把「节点宕机」当成「分区」画。正文后面「如果数据写到 n3 但还没传到 n1 n2」这个场景图上完全没画（没有任何数据/箭头） | 需人工复核（术语：partition ≠ node down） |
| 5 | 图 6-4 | p.93 | p093-img01 | 灰环，8 台服务器 s0–s7 **严格等距 45°**（s0 顶部、s1 右上、s2 右、s3 右下、s4 底、s5 左下、s6 左、s7 左上）；key0 是灰色实心点，落在 s0 与 s1 之间偏 s0；一条顺时针弧形箭头 key0→s1 | ✓「key0 存在 s1」 | 与第五章图 5-7 同样的教学理想化（等距）；**没有虚拟节点**，紧接着正文就说「Heterogeneity: vnode 数与容量成比例」；谁在走环（coordinator）没画；无图例 | — |
| 6 | 图 6-5 | p.94 | p094-img01 | 同一灰环，s1/s2/s3 填**绿色**，key0 仍在 s0–s1 之间；6-4 那根箭头**被去掉了** | ✓「key0 复制在 s1 s2 s3」 | 绿色没有图例；没有异步复制的箭头（coordinator→副本）；正文说「副本放不同数据中心」，图上三个副本在同一个环、没有任何 DC 标注；正文说「有 vnode 时顺时针前 N 个可能属于少于 N 台物理机」，图上没画 vnode，读者无法验证这句话 | — |
| 7 | 图 6-6 | p.95 | p095-img01 | 环上 3 个蓝圆 s0（顶）、s1（右）、s2（底）；**coordinator 画成环外的独立方框**（左侧，压在环上）；实线双向箭头 coordinator↔s0（put(key1,val1) / ACK）；虚线双向箭头 coordinator↔s1、coordinator↔s2 | 正文「若收到 s1 的 ACK 就不用等 s0 s2」 | **图文不一致**：图上实线（被计入 quorum 的那条）是 s0，正文例子说的是 s1。实/虚线没有图例。图上没有写 W=1、没有 R。正文紧接着说「coordinator 是客户端与节点之间的代理」——图把它画成独立组件，与 p.104「无单点」和图 6-17 画在环上矛盾 | 需人工复核（实线 s0 vs 正文 s1） |
| 8 | 图 6-7 | p.97 | p097-img02 | 左边两个绿色机架图标「server 1」「server 2」，各发 get("name") 到右边数据库 n1 / n2，返回 "john"；n1–n2 一条无箭头竖线；n1 n2 都标 `name: john` | ✓ | **一词两义**：这里的「server 1/2」是应用服务器（客户端角色），n1/n2 才是存储节点；下一张图 6-9 的 Sx/Sy/Sz 却是存储节点。同一页两种「server」 | — |
| 9 | 图 6-8 | p.97 | p097-img01 | server 1 put("name","johnSanFrancisco")→n1，n1 标红字 `name: johnSanFrancisco`；server 2 put("name","johnNewYork")→n2，n2 标红字 `name: johnNewYork`；n1–n2 连线仍是实线 | ✓ 两个冲突值 | 正文说「称为 v1 和 v2」，**图上没有任何 v1/v2 标签**；正文说「同时」，图上无法体现同时；n1–n2 实线相连却数据不同步，没解释为什么连着还不一致（因为两个 put 由不同节点协调、还没反熵）；没有 coordinator 角色 | — |
| 10 | 图 6-9 | p.98 | p098-img01 | 菱形：D1([Sx,1]) → D2([Sx,2]) → 分叉 D3([Sx,2],[Sy,1]) 与 D4([Sx,2],[Sz,1]) → 合并 D5([Sx,3],[Sy,1],[Sz,1])；编号 ①②「write handled by Sx」③ Sy ④ Sz ⑤「reconciled and written by Sx」；标注 (source: [4]) | ✓ 五步与正文一致 | 图上「write handled by Sx」里的 Sx 实际是**协调者**（接收写请求的节点），不是数据所在节点；vector clock 存在哪、谁比较（读的时候协调者比较）没画；冲突怎么「reconcile」（合并？二选一？）没画 | — |
| 11 | 图 6-10 | p.100 | p100-img02 | 环上 4 个白圆 s0–s3，**每两点之间双向箭头**（6 对 × 2 = 12 根） | ✓ all-to-all | 只有 4 台，看不出正文说的「inefficient when many servers」；没有标 n(n−1) 的消息数 | — |
| 12 | 图 6-11 | p.100 | p100-img01 | 左：`s0's membership list` 表，列 Member ID / Heartbeat counter / Time；行 0→10232/12:00:01，1→10224/12:00:10，**2→9908/11:58:02（红字）**，3→10237/12:00:20，4→10234/12:00:34；右：环上 s0（顶）、s1（右）、s2（左，红叉）、s3、s4、s5，箭头 s0→s1、s0→s3、s3→s4、s3→s5；s0 旁标 `detected s2 is down` | 部分 | **硬伤 1**：环上 6 台（s0–s5），成员表只有 5 行（ID 0–4），s5 不在表里。**硬伤 2**：正文说「标记下线需要至少两个独立信息来源」，图上只有 s0 单方面判定后向外传播，没有任何「其他节点确认后回传」的箭头。**3**：心跳计数器 ~10200，member 2 是 9908（落后 ~320 次），时间落后 ~2.5 分钟→反推心跳周期 ~0.5 s，正文没给周期和「predefined periods」到底是几次。**4**：红叉 = 已判定，没有「怀疑中 / 已确认」两态，也没有误报和重新加入的处理 | 需人工复核（成员表缺 s5） |
| 13 | 图 6-12 | p.101 | p101-img01 | 环上 4 个蓝圆 s0（顶）、s1（右）、s2（底）、s3（左）；coordinator 环外方框；实线双向 coordinator↔s0、coordinator↔s1（put/ACK）；coordinator→s2 **虚线 + 红叉**（put(key1,val1) 失败）；**s3 一根箭头都没有** | **✗ 矛盾** | 正文「Since s2 is unavailable, reads and writes will be handled by s3 temporarily. When s2 comes back online, s3 will hand the data back to s2」——图上既没有 coordinator→s3 的写，也没有 s3→s2 的「交还」箭头，更没有「hint」标签和 hint 的 TTL。**图只画了失败，没画 hinted handoff 本身**。218 ppi 后期重绘，说明是改过的图 | 需人工复核（图文矛盾） |
| 14 | 图 6-13 | p.102 | p102-img03 | server 1 / server 2 各 4 个桶：[1,2,3]、[**空白**,5,6]、[7,**8（红）**,9]、[10,11,12]；server 2 第三桶中间是**红色空白块**（无数字） | ✓ 分桶 | **key 4 在两边都是空白格**：12 个 key 分 4 桶应每桶 3 个，第二桶只有 5、6。整套 Merkle 图（6-13～6-16）都没有 key 4——要么画漏，要么故意省，正文没说。216 ppi（6-14/6-15 是 150 ppi）→ 三步图不是同一批画的 | 需人工复核（key 4 去哪了） |
| 15 | 图 6-14 | p.102 | p102-img02 | 同 4 桶，每格 `key→hash`：1→2343、2→1456、3→9865 ｜ (空)、5→2145、6→7456 ｜ 7→9654、**8→1358（红）**、9→4358 ｜ 10→3542、11→8705、12→3697；server 2 第三桶中间是红色空块 | ✓ | 正文说「hash each key」——哈希的是 **key** 不是 value，这样只能发现「key 有没有」，发现不了「同一个 key 值不同」（正是 vector clock 那节的冲突场景）。原文到底哈希什么待查（Dynamo §5.4 / Cassandra repair） | — |
| 16 | 图 6-15 | p.102 | p102-img01 | 每桶上方一个哈希节点：server 1 = 6901、6773、**8601（红）**、7812；server 2 = 6901、6773、**7975（红）**、7812 | ✓ | 哈希值是玩具数字，无法独立复算；只能做结构校验（见下） | — |
| 17 | 图 6-16 | p.103 | p103-img01 | 完整二叉树：server 1 根 **5387（红）** → 左 3545 → [6901, 6773]，右 **4603（红）** → [**8601（红）**, 7812]；server 2 根 **9213（红）** → 左 3545 → [6901, 6773]，右 **2960（红）** → [**7975（红）**, 7812] | ✓ | 红色路径 = 根→右子树→桶 3→key 8，**结构上自洽**：相同子树哈希相同（6901/6773/7812/3545 两边一致），不同子树从叶到根全不同。没有画「比较」这个动作（谁跟谁比、传输多少字节） | — |
| 18 | 图 6-17 | p.104 | p104-img01 | Client 方框 →(read/write 实线)→ **n6（环上白圆，下方标 coordinator）** → n6 实线→n0/n1/n2（三个蓝圆），三蓝圆虚线→n6；n6 虚线→Client (response)。环上另有 n3 n4 n5 n7 白圆，顺序顺时针 n0 n1 n2 n3 n4 n5 n6 n7 | ✓ 与「coordinator 是节点」一致 | **与 6-6/6-12 画法矛盾**（那两张 coordinator 在环外）。**没画 key 落点**：为什么副本是 n0 n1 n2 而不是紧挨 n6 的 n7？读者无法验证。蓝色无图例。没有 DC 标注。正文说「完全去中心化、无单点」——但客户端若固定连 n6，n6 就是单点，正文没说客户端怎么选节点 | 需人工复核（coordinator 画法三张图不一致） |
| 19 | 图 6-18 | p.105 | p105-img02 | 大圆「node」内 8 个小框：Client API、Failure detection、Conflict resolution、Failure repair mechanism、Replication、Storage engine、两个「…」 | ✓ | 列了组件没画交互；「…」里到底是什么书没说（按 Dynamo/Cassandra 应有：membership/gossip、hinted handoff 存储、anti-entropy、compaction、commit log 回放）。**compaction 全章没出现** | — |
| 20 | 图 6-19 | p.105 | p105-img01 | Client → Write → 分叉：①向下 Commit log（DISK），②向右 Memory cache（绿色，MEMORY）→③ Flush→ SSTables（2×3 六个小方块，DISK） | 正文写 1→2→3 顺序，图画 ①② 并行 | 没有「何时 ACK 客户端」（commit log fsync 之后？memtable 之后？）——这直接决定 W 的延迟和持久性；「Memory cache」这个词误导（它是 memtable 写缓冲，不可淘汰）；SSTable 画了 6 个却没有 compaction；没有删除/ tombstone；没有失败路径（盘满、flush 失败） | — |
| 21 | 图 6-20 | p.106 | p106-img02 | Client → Read request →① Memory cache → 虚线 Return result → Client；DISK 区画着 Result data / SSTables / Bloom filter 三个框但**没有箭头** | ✓ 命中 | 未使用的三个框是干扰 | — |
| 22 | 图 6-21 | p.106 | p106-img01 | ① Memory cache →② Bloom filter（**画在 DISK 区**）→③ SSTables →④ Result data →⑤ 虚线 Return result | ✓ 五步一致 | **Bloom filter 画成单个、画在磁盘**：实际是每个 SSTable 一个、通常放内存；「SSTables return the result」没画**多版本合并**（同一 key 在多个 SSTable 有多个版本时要挑最新/返回冲突）；没有 false positive 分支；没有 read repair | 需人工复核（bloom filter 位置） |
| 23 | 表 6-2 | p.108 | p108-img01 | 10 行 Goal→Technique：big data→consistent hashing；HA reads→replication / multi-DC；**HA writes→vector clocks**；partition / incremental scalability / heterogeneity→consistent hashing ×3；tunable consistency→quorum；temporary failures→sloppy quorum + hinted handoff；permanent failures→Merkle tree；DC outage→cross-DC replication | 部分 | **因果颠倒**：高可用写的功臣是 sloppy quorum，vector clock 是它制造冲突后的补救，表却把两者对调。**永久故障的technique 是 anti-entropy，Merkle tree 只是省流量的手段**，表漏了 anti-entropy 和 read repair。**整张表没有存储引擎**（commit log / memtable / SSTable / bloom filter 全缺），也没有 gossip、没有「低延迟」（p.88 的需求之一） | 需人工复核（表本身的问题） |

### 图示总结论（进正文问题列表的）

1. **图 6-12 只画失败不画 handoff**：s3 零箭头，hint 存储、TTL、交还全无 → 问题「hinted handoff 的生命周期」。
2. **图 6-3 把「节点宕机」当「网络分区」**：红叉在节点上、连线没断 → 问题「CAP 的 P 到底指什么」。
3. **图 6-11 成员表缺 s5、无确认回路**：与「两个独立来源」正文矛盾 → 问题「gossip 判定阈值与误报」。
4. **coordinator 画法三张图三个样**（6-6/6-12 环外方框；6-17 环上节点）→ 问题「coordinator 是谁、客户端怎么找到它」。
5. **图 6-6 实线 s0 vs 正文 s1**；实/虚线无图例 → 审查表记录。
6. **Merkle 图 key 4 消失**；「hash each key」措辞 → 问题「反熵到底比什么」。
7. **图 6-21 单个 bloom filter 画在磁盘、无多版本合并、无 read repair** → 问题「读路径没接上 versioning」。
8. **图 6-19 无 ACK 时机、无 compaction、无删除** → 问题「memtable 刷盘阈值与 compaction 缺失」。
9. **表 6-2 因果颠倒 + 存储引擎整块缺席** → 审查表 + 正文提醒。
10. **所有环图都是等距理想布局**（6-4 严格 45°、6-6/6-10/6-12 严格 90°）；6-17 稍微不均。与第五章图 5-7 同病。

## 阶段 1-B：候选问题清单（grilling：书里每个论断当决策树节点，问「成立吗 / 缺什么前提 / 反例 / 挂了怎样 / 谁来做」）

> 分组：A 书中提出但没解决（核心机制）｜B 图暴露的｜C 全书性缺失（§11）｜D 估算（§10）｜E 与前五章重叠、只写增量的。
> 每条格式：**书中在哪** → **问题是什么** → **三类框架**（解决 / 绕开 / 消除）→ **需要什么外部证据**（阶段 2 要查的点 + 候选链接；所有链接未 curl，域名已知不可达的已标）。
> 本章性质：架构章 + 算法类 + 估算。§14 的六个固定追问（默认是什么 / 谁在用 / 参数怎么定 / 一词两义 / cons 是不是语义选择 / 原始来源后来换成什么）已在 A1、A2、A3、A9、A11、A12 逐条过；§10 在 D 组。

### A. 书中提出但没解决（核心机制）

**A1. 「W + R > N 就保证强一致」——必要不充分**（p.96 第 1525–1527 行；图 6-6）
- 问题是什么：书原话「If W + R > N, strong consistency is guaranteed because there must be at least one overlapping node that has the latest data」。重叠只保证读集合里**有一个**节点拿到过那次写，不保证读出来的就是它：(1) 读到的多个版本得有人比新旧——这正是 vector clock / 时间戳的活，书把两节切开讲了；(2) sloppy quorum（p.101）下 W 个健康节点和 R 个健康节点可以是不同机器，重叠直接失效；(3) 写法定人数里的那台恰好下线、补上来的是旧副本，也失效。书对「通常 N=3, W=R=2」没说这是**最低配**而不是「强一致保证」。
- 三类框架：**解决**它 → 读写法定人数 + 版本比较 + read repair（读时把落后副本修好）；**绕开**它 → 不走法定人数，用单主 / 共识（LWT、etcd）或读写粘同一协调者（read-your-writes）；**消除**它 → 不用副本法定人数做一致性来源，把「需要强一致」的 key 交给共识存储，KV 只做可丢失数据。
- 需要证据：Dynamo §5.3–5.4 关于 R+W>N 和 sloppy quorum 的原话（allthingsdistributed.com PDF，第五章已抓过，可复用）；Cassandra 文档对 QUORUM 的限定条件（cassandra.apache.org/doc/latest/…）；Bailis et al.「Probabilistically Bounded Staleness」（PBSP）或 CACM「Eventual Consistency Today」对 partial quorum 的分析（候选：db.cs.berkeley.edu 或 vldb.org）；DDIA 第一章作者网上文章「Strong consistency ≠ quorum」候选（kleppmann.com 可达性未测）。

**A2. N / W / R 默认怎么定？为什么「通常 N=3, W=R=2」？**（p.95–96；图 6-6）
- 问题是什么：书列了四种配置（R=1/W=N、W=1/R=N、W+R>N、W+R≤N），没说默认选哪个、数字从哪来。N=3 的来源是「能容忍 1 台宕机」；W=R=2 的来源是「等 3 台里第 2 快的那台」——这是尾延迟的算术，书没算。§14 参数三并列还没做：实验值（Cassandra 推荐 RF=3）/ 理论公式（容错 ⌊(N−1)/2⌋；W = ⌈(N+1)/2⌉）/ 运维手段（看 P99 读延迟与 timeout 率）。
- 三类框架：**解决** → 按请求类型分别设 W/R（写关键数据 W=QUORUM，写日志 W=ONE）；**绕开** → 读写都走同一协调者 + 会话粘性，用 W=R=1 也能 read-your-writes；**消除** → 不调参数，用共识存储把 N/W/R 藏掉（etcd/ZooKeeper 的语义），或者干脆单主复制。
- 需要证据：Cassandra 文档 consistency levels 页（cassandra.apache.org/doc/latest/cql/dml.html 或 /architecture/…，确认 ONE/QUORUM/LOCAL_QUORUM 定义与「默认」）；DataStax Java driver 默认 consistency level（3.x 是 ONE、4.x 据说改成 LOCAL_QUORUM——**待核实**）；Dynamo 论文里生产 N/R/W 的实际值（§6.2 提到 N=3 为主）；DynamoDB 强一致读的 RCU 计费（aws.amazon.com 可达性未测，文档说强一致读消耗 2× RCU——待核实）；HBase 默认 RF=3（hbase.apache.org）。

**A3. 一致性模型清单没默认、缺「因果一致」**（p.96「Consistency models」）
- 问题是什么：书给三档（强 / 弱 / 最终一致），然后一句「Dynamo 和 Cassandra 用最终一致，我们也推荐它」。但两个系统都是**按请求可调**的，不是固定最终一致；而且三档之间缺了业界最常用的中间档——read-your-writes / 会话一致 / 因果一致（Cassandra LWT 提供线性化写，Spanner 叫 external consistency）。§14 第一条：「默认是什么」比清单重要。
- 三类框架：**解决** → 分级：默认 ONE + 关键路径 QUORUM/LWT；**绕开** → 会话粘性 + 客户端缓存版本号实现 read-your-writes，不动服务端；**消除** → 把需要强一致的少量 key 挪到共识存储。
- 需要证据：Cassandra LWT 文档（SERIAL consistency，lightweight transactions——「Paxos」原话）；DynamoDB 文档「Eventually consistent reads / Strongly consistent reads」；CockroachDB / Spanner 对 external consistency 的定义（cockroachlabs.com/docs 可达性未测）；Abadi PACELC 论文（cs.yale.edu 可达性未测，备用 cs.umd.edu/~abadi/papers.htm）。

**A4. CAP 的「分区」被画成「节点宕机」；CP 的描述「block all writes」不对；银行例子有反例**（p.90–92；图 6-1、6-2、6-3）
- 问题是什么：三件事。① 图 6-3 红叉打在 n3 节点上、三根连线没变——这是「节点崩了」不是「网络分区」（P 是链路断、两边都活着）。② 正文说 CP 系统「must block all write operations to n1 and n2」——真实 CP 系统（Raft/ZooKeeper/Cassandra LWT）在分区时**多数派一侧照常读写**，只有少数派被拒。③「银行系统极端要求一致、分区时报错」——经典反例是 ATM 离线也允许小额取款（可用性 + 事后对账），银行内部大量用最终一致 + 补偿。另外 Brewer 2012「CAP Twelve Years Later」自己说三属性不是二选一而是有程度，Abadi 的 PACELC 补了「无分区时延迟 vs 一致」这一维——书停留在「三选二」。
- 三类框架：**解决** → 区分三种故障（崩溃 / 分区 / 慢）分别给策略；**绕开** → 用 DC 内多数派（LOCAL_QUORUM）绕开跨 DC 分区；**消除** → 单 DC 部署消除 P（但引入 DC 级单点）或单节点（不是分布式系统，CAP 不适用）。
- 需要证据：Gilbert & Lynch 2002 证明 PDF（第一章已用 NUS 自存档链接，可复用）；Brewer 2012「CAP Twelve Years Later: How the "Rules" Have Changed」（computer.org / cs.berkeley.edu/~brewer/… 可达性未测）；Abadi PACELC（cs.umd.edu）；第一章 Q&A 问题 13 已有 CAP 一句定义（用 Wikipedia 链接，本机不可达——本章要给可达替代）；ATM 离线取款例子（Brewer 2012 或 Abadi 文中有提到，待 grep）。

**A5. coordinator 是谁？三张图三种画法；客户端怎么找到它？**（p.95 第 1521 行、p.104 第 1685 行；图 6-6 / 6-12 环外方框 vs 图 6-17 环上节点 n6）
- 问题是什么：正文两句定义（「proxy between the client and the nodes」「a node that acts as a proxy」），图上 6-6/6-12 画成环外独立组件（像单点），6-17 画成环上普通节点（n6）。在 Dynamo/Cassandra 里**任何节点**都能当协调者，客户端驱动持有 token 映射、随机挑一个联系点；书没说这一点，也没说客户端「固定连 n6」就是单点（与 p.104「无单点」矛盾）。与第五章问题 5「谁来算哈希」重叠——**本章只写增量**：存储不能像缓存那样绕开（下一 vnode 会 miss），必须协调者转发或 MOVED/ASK 重定向。
- 三类框架：**解决** → 驱动维护环视图（gossip/配置中心推），每个请求随机选协调者；**绕开** → 前面放 LB，但 LB 不按 key 路由会二次跳转；**消除** → 客户端自算 + 直连副本（Dynamo 论文提到 client-side coordination 可选；DynamoDB SDK 直连 partition）。
- 需要证据：Cassandra 文档「any node can act as coordinator」（/architecture/dynamo.html 第五章抓过，可 grep）；Dynamo §5.1–5.2 协调者由「first N healthy nodes on preference list」里的第一个健康节点担任（原话待抓）；Redis Cluster MOVED/ASK（第五章已有）。

**A6. hinted handoff 的生命周期：hint 存哪、存多久、s3 也挂了怎么办、s2 长期不回怎么办？**（p.101 第 1637–1639 行；图 6-12）
- 问题是什么：图 6-12 只画了「写 s2 失败（红叉）」，s3 一根箭头都没有——正文说的「读写暂由 s3 处理」「s2 回来后 s3 交还」全在图上缺席。书没讲：hint 落盘还是内存、有没有 TTL、交还是否限流、s3 在交还前也宕机（hint 丢失 → 只能靠反熵）、s2 几天不回（hint 堆积 → 磁盘压力）、以及 sloppy quorum 下写进去的 R 个健康节点和之后读的 R 个可能不是同一批。
- 三类框架：**解决** → hint 落盘 + TTL + 交还限流（Cassandra 的 max_hint_window / throttle）；**绕开** → hint 过期就交给 anti-entropy；或读也走持有 hint 的节点；**消除** → 不做 hint，只靠 read repair + 反熵（代价：恢复慢）；或同步复制 W=N 消除「临时不一致」（代价：可用性）。
- 三类之外还要答「s3 也挂」：这是「解决」类的边界——hint 本身也要复制或接受丢失。
- 需要证据：Dynamo §5.4 hinted handoff 原话（「hinted replica… delivers… when it recovers」；「only temporary failures」的限定）；Cassandra 文档 hinted handoff 配置项（cassandra.yaml: max_hint_window_in_ms 默认 3h、hinted_handoff_throttle_in_kb、hints ttl——**数值待核实**）；Cassandra 4.0 hints 格式变化（待核实）；Riak hinted handoff 文档（docs.riak.com 可达性未测）。

**A7. gossip 判定：「predefined periods」是几次？「两个独立来源」怎么算？误报和重新加入怎么办？**（p.99–100 第 1605–1631 行；图 6-10、6-11）
- 问题是什么：① 图 6-11 成员表只有 5 行（ID 0–4），环上却有 6 台（s5 没进表）。② 正文「requires at least two independent sources」——图上只有 s0 单方面判定再传播，没有「别人确认后回传」的箭头。③ 「predefined periods」没给数字；图反推心跳 ~0.5 s（9908 落后 ~320 次、时间差 2.5 分钟）。④ 红叉只有「已判死」一态，没有「怀疑中」，没说误判（节点只是慢）和「复活后怎么回到环」（Cassandra 用 generation 计数防旧状态覆盖新状态）。⑤ 心跳计数器模型 vs. Cassandra 实际用的 phi accrual 自适应判定——**一词两义**候选。
- 三类框架：**解决** → phi accrual（按网络状况自适应阈值）或 SWIM 间接探测（找 K 个旁人代为 ping）；**绕开** → 协调者不等全局判定，直接超时换节点（Dynamo 的协调者本来就是「试 N 台」）；**消除** → 不做全局失败检测，客户端超时 + 重试到别的节点（但写会变 sloppy）。
- 需要证据：Dynamo §4.6「Failure detection」原话（「not required for correctness」? 待抓）；Cassandra 架构 gossip 页 + phi 阈值（phi_threshold 默认 8——**待核实**）+ generation 机制（/architecture/gossip.html）；Redis Cluster cluster-node-timeout 默认 15000 ms（redis.io 可达）；SWIM 论文（Das et al. 2002，PDF 可能在 pages.cs.wisc.edu/~sonia/papers/… 或 research.cs.cornell.edu，可达性未测；备用 HashiCorp Serf 文档 swim 讲解）； 第一章「调用韧性」查证文件里的超时/重试锚点可复用。

**A8. anti-entropy 比什么、谁触发、多久一次？Merkle 树的建树代价？「hash each key」对不对？100 万桶的数字从哪来？read repair 去哪了？**（p.101–103 第 1645–1669 行；图 6-13～6-16；表 6-2）
- 问题是什么：① 正文「hash each key in a bucket」——哈希 key 只能发现「有没有这个 key」，发现不了「同一个 key 值不同」，而后者正是 vector clock 那节的冲突场景；到底哈希 key、value 还是 (key, version) 要查原始来源。② 「one million buckets per one billion keys」是书自己举的例子还是 Dynamo 原话？③ 建树要全量扫描，节点加入导致 key range 变化要重建（Dynamo 自己承认的缺点）——书只讲比较便宜，不讲建树贵。④ 1M 叶 × 20 B 哈希 ≈ 20 MB/树，一台机 256 个 vnode 就是 5 GB+ 内存——这是 §10「新组件自身开销」。⑤ 谁触发、多久跑一次？Cassandra 是**手动** `nodetool repair`（建议每 gc_grace_seconds 一次，默认 10 天——**待核实**），不跑的后果是删除的数据复活。⑥ read repair（读时发现副本不一致顺手修）是 Dynamo/Cassandra 修不一致的主路径，书全章没提，表 6-2 把「永久故障→Merkle tree」其实是「anti-entropy」。
- 三类框架：**解决** → 固定分区建树 + 后台限流 repair + 定期全量 repair；**绕开** → read repair 在读路径上修，不靠后台扫描；**消除** → 同步复制消除不一致；或 CRDT 让冲突可自动合并（不需要「修」）。
- 需要证据：Dynamo §5.4（「Merkle tree… each leaf… hash of…」原话；「anti-entropy… throttled」；§6.2 提到 Merkle 树的缺点）；Cassandra repair 文档（/doc/latest/operating/…/repair，incremental repair vs full repair；gc_grace_seconds 默认值；max_merkle_trees 配置）；Riak anti-entropy hashtree 文档；Merkle 1987 原论文（ISOPP，可达性未测，备用 Wikipedia 不可达→用 Cassandra 文档替代）。

**A9. vector clock 之后：谁在用、谁换了、规则表述对不对、冲突到底怎么解？**（p.96–99 第 1551–1597 行；图 6-7～6-9）—— §14 第 8 条的核心
- 问题是什么：① 书说「Dynamo 和 Cassandra 用最终一致 + vector clock」——**Cassandra 从来没用过 vector clock**（它用时间戳 LWW），**DynamoDB（2012 产品）也放弃了 vector clock**，改用单项版本号 + 条件写；仍在用的是 Riak（后来换 dotted version vectors）。这就是「原始来源自己后来换了方案」。② 规则表述：「A vector clock is a [server, version] pair」应为列表；祖先判定写成「for each participant in Y…」方向反了（应检查 X 的每个参与者在 Y 里都 ≥，且 X 不能有 Y 没有的参与者——否则 D([s0,2],[s1,1]) 会被误判为 D([s0,1]) 的后代）；兄弟判定只写了单向。③ 「the oldest pairs are removed」+「Amazon 没遇到这个问题，所以对多数公司可接受」——Amazon 的访问模式不典型，而且他们自己换了方案。④ 冲突「由客户端解决」只是三选一：客户端语义合并 / LWW 时间戳 / CRDT 自动合并——书没给默认。⑤ 图 6-7/6-8 的「server 1/2」是应用服务器，图 6-9 的 Sx/Sy/Sz 是协调节点——同一节两种「server」。
- 三类框架：**解决** → 用 dotted version vectors（Riak）把时钟大小限制在协调 vnode 数；**绕开** → LWW 时间戳绕开合并逻辑（代价：时钟偏移丢写，Cassandra 的已知坑）；**消除** → 单主复制消除并发写；或 CRDT（计数器 / 集合 / 寄存器）让冲突可自动合并。
- 需要证据：Dynamo §4.4「Conflict detection」原话（时钟截断阈值、「has not surfaced as a problem」原句）+ §4.5「Conflict resolution… semantic… LWW for some applications」；Cassandra 2009 论文（Lakshman & Malik，PDF 在 cs.cornell.edu/projects/ladis2009/papers/lakshman-ladis2009.pdf 可达性未测）关于 LWW 的原话；Cassandra 文档「timestamps / last write wins」+ 时钟偏差警告（/doc/latest/architecture/… 或 cql/dml.html）；DynamoDB 条件写文档（aws.amazon.com 可达性未测）；Riak DVV 文档（docs.riak.com）；CRDT 综述 Shapiro et al. 2011（hal.inria.fr/inria-00609399 可达性未测）。

**A10. 复制「asynchronously」的误导 + 副本怎么放进不同数据中心 + DC 级一致性 + DC 宕机时 RF 怎么配**（p.94 第 1499–1505 行；p.103 第 1673 行；图 6-5；表 6-2）
- 问题是什么：① 正文「data must be replicated asynchronously over N servers」——但紧接着的 quorum（等 W 个 ACK）说明写请求是**同时推给 N 台、等 W 台**，不是「主写完再异步传」（那是 MySQL binlog 的模型）。两个词混用，读者会以为 W=N 也可能丢数据。② 「replicas are placed in distinct data centers」只有一句，没给机制：环上顺时针前 N 个唯一节点怎么保证跨 DC？（Dynamo 的 preference list 跳过同 DC 节点；Cassandra 靠 NetworkTopologyStrategy + snitch。）③ 跨 DC 复制后，一致性级别必须 DC-aware（LOCAL_QUORUM），否则每次写都等跨洋 RTT——书没提。④ 「Handling data center outage」一段只有两句：RF=3 放 3 个 DC 各一份时，1 个 DC 宕机仍可达 QUORUM=2；2 个 DC 宕机就只剩 1 份，QUORUM 不可用、ONE 可用——RF/DC 数/一致性级别的三角书没画。
- 三类框架：**解决** → DC-aware 放置 + LOCAL_QUORUM（DC 内多数派）+ EACH_QUORUM 按需；**绕开** → 跨 DC 走异步多活（接受跨区延迟一致）；**消除** → 单 DC 消除跨 DC 延迟（引入 DC 单点）。
- 需要证据：Cassandra 文档 NetworkTopologyStrategy + snitch + LOCAL_QUORUM/EACH_QUORUM 定义（/doc/latest/architecture/dynamo.html 复制策略部分 + cql/dml.html）；Dynamo §6.2 多 DC「every data center contains a full copy」「preference list… distinct」原话；DynamoDB global tables（多活，aws 文档可达性未测）。

**A11. 写路径：什么时候 ACK 客户端？memtable 阈值多少？compaction 全章没出现；没有 delete**（p.105–106 第 1699–1707 行；图 6-18、6-19）
- 问题是什么：① 图 6-19 把 commit log（①）和 memory cache（②）画成并行分叉，正文写成 1→2→3 顺序；最关键的「什么时候给客户端回 ACK」没画——commit log fsync 之后？memtable 写入之后？这决定 W 的延迟和「掉电丢几秒」。Cassandra 有 `commitlog_sync: periodic`（默认，不等 fsync，最多丢 10 s——**待核实**）和 `batch`（每写 fsync）两档，是教科书级的持久性 vs 延迟取舍，书一个字没提。② 「predefined threshold」没给数字也没给怎么定（按内存：memtable 总内存 × 阈值 / 每表上限）。③ **compaction 全章缺席**：SSTable 只增不减，同一个 key 的多个版本散在多个 SSTable，读放大随时间恶化；没有 compaction 也无法清理旧版本和 tombstone。④ API 只有 put/get 没有 delete——但 put 同一个 key 就是「覆盖」，覆盖后的旧版本谁来清？答案就是 compaction，书没接上。⑤ 「Memory cache」这个名字误导：它是 memtable（写缓冲，不可淘汰，满了只能刷盘），不是缓存（可淘汰）。**一词两义**候选。
- 三类框架：**解决** → 显式选 fsync 策略；阈值按内存反推；后台 compaction（size-tiered 或 leveled）；**绕开** → 写不下去时背压（拒绝写 / 排队），不让 memtable 无限涨；或用 B+树绕开 LSM 的 compaction（交换写放大为读放大）；**消除** → 纯内存 + 快照（Redis）消除 LSM；或只做 append-only 日志（无覆盖）消除多版本。
- 需要证据：Cassandra 文档 commitlog_sync / commitlog_sync_period_in_ms（cassandra.yaml 页）；memtable 设置页（memtable_cleanup_threshold / commitlog_segment_size_in_mb）；compaction 策略页（SizeTiered vs Leveled 的 read/write amplification 原话）；RocksDB wiki write_buffer_size 默认 64 MB（github.com/facebook/rocksdb/wiki 可达性未测）；BigTable 论文 §5.3 minor/major compaction（static.googleusercontent.com 本机已知不可达→用 Cassandra/RocksDB 替代）；书 ref [9] igvita.com 的 LevelDB 博文（可达性未测，书用它解释 SSTable）。

**A12. 读路径：多个 SSTable 多版本怎么合并？bloom filter 放哪、多大、误判怎么办？read repair 缺席**（p.106–107 第 1711–1729 行；图 6-20、6-21）
- 问题是什么：① 图 6-21 把「Bloom filter」画成 DISK 区一个单独的框——实际是**每个 SSTable 一个** bloom filter，而且通常放内存（ Cassandra off-heap、RocksDB block cache），画在磁盘上会让人以为每次读要先读盘查过滤器。② 正文「The bloom filter is used to figure out which SSTables might contain the key」——「might」承认了假阳性，但没给假阳性率怎么定（Cassandra bloom_filter_fp_chance 默认 0.01——**待核实**）、内存多大（≈ 10 bit/key @ 1%）、假阳性之后怎么办（白读一次 SSTable）。③ 「SSTables return the result of the data set」——同一个 key 在多个 SSTable 有多个版本（本章自己设计的「不可变版本」），读出来要按版本挑最新或返回冲突让客户端 reconcile（p.96 说的）；读路径和版本那一节**没接上**。④ read repair 没出现（见 A8）。⑤ 没有缓存层（row cache / block cache），「memory cache」一旦被理解为缓存就更乱。
- 三类框架：**解决** → 每 SSTable 一个 bloom filter + 新→旧查找 + 找到即停 + 多版本按 vector clock 合并；**绕开** → row cache 挡在前面；**消除** → compaction 把多版本合成一个，读只查一处（代价：写放大）。
- 需要证据：Cassandra 读路径文档（/architecture/…/reads 或 /doc/latest/…，含 bloom filter off-heap、假阳性率）；RocksDB bloom filter wiki（「bloom_filter_bits_per_key」默认 10）；Bloom 1970 原论文（书 ref [10] 是 Wikipedia，本机不可达→用 Cassandra/RocksDB 文档或 Bloom 原论文替代；原论文 PDF 在 ... 可达性未测）；Cassandra read_repair_chance 默认 0.1 / dclocal_read_repair_chance 0.1（**待核实**）。

**A13. 「Automatic scaling」只有一句——新节点加入怎么搬数据、搬的过程中读写怎么办？**（p.88 第 1385 行需求；p.93 第 1491 行「Automatic scaling: servers could be added and removed automatically depending on the load」；图 6-17）
- 问题是什么：需求列了「自动伸缩」，正文只重复一句「可以自动加减」，但存储（不是缓存）加节点必须把属于它的 key 从邻居搬过来；Dynamo §6.2 承认随机 token 下「bootstrapping has taken almost a day to complete」（第五章已抓到这句）；搬的期间这个节点算不算在环上、读写该不该找它；谁来决定「该加了」（负载阈值？磁盘水位？）。与第五章问题 2（vnode 代价）和问题 7（怎么搬）重叠——**本章只写增量**：缓存可以 lazy，存储必须 eager；bootstrap 期间节点状态（Cassandra: joining → normal）；以及「automatic」的触发条件书里完全没有。
- 三类框架：**解决** → 流式分批搬 + 搬完才进环（或进环但标记 joining 不接读）；**绕开** → 搬迁期间读写继续打旧节点，客户端无感；**消除** → 固定分区 + 槽迁移（第五章答案）；或托管服务自动分裂分区（DynamoDB partition auto-split）。
- 需要证据：Dynamo §6.2 Strategy 1 的 bootstrap 代价原话（复用第五章查证文件 notes/第5章-查证-原始来源.md）；Cassandra 文档 bootstrap / streaming（/doc/latest/operating/…/…，「joining」状态）；DynamoDB partitions 自动拆分文档（aws 可达性未测）。

### B. 图暴露的（详细见「阶段 1-A」表，这里只列进正文的编号）

- B-6-12：图 6-12 只画失败不画 handoff → 并入 A6。
- B-6-3：图 6-3 节点红叉 ≠ 网络分区 → 并入 A4。
- B-6-11：图 6-11 成员表缺 s5、无确认回路 → 并入 A7。
- B-coordinator：coordinator 三张图三种画法 → 并入 A5。
- B-6-6：图 6-6 实线 s0 vs 正文 s1；实/虚线无图例 → 审查表记录，正文 A2 开头提一句。
- B-Merkle：图 6-13～6-16 key 4 消失；「hash each key」→ 并入 A8。
- B-6-21：单个 bloom filter 画在磁盘、无多版本合并 → 并入 A12。
- B-6-19：无 ACK 时机、无 compaction → 并入 A11。
- B-表 6-2：**「Highly available writes → Versioning and conflict resolution with vector clocks」因果颠倒**（高可用写的功臣是 sloppy quorum，vector clock 是它制造冲突后的补救）；「permanent failures → Merkle tree」漏了 anti-entropy 和 read repair；**整张表没有存储引擎**（commit log / memtable / SSTable / bloom filter 全缺），也没有 gossip 和「低延迟」→ 审查表必记，正文作为「总结表不能直接背」的提醒。
- 图 6-1：CA 区域与 CP/AP 同等实心，正文却说 CA 不存在 → 并入 A4。

### C. 全书性缺失（§11：安全、调用韧性、选型方法论）——本章增量

**C14. 安全边界：client → coordinator → 副本这条链隐含未加密、未认证；hash-flooding 跨章引用**（图 6-17 每根箭头都踩在上面）
- 问题是什么：本章设计的是一个无 LB、无代理的去中心化存储，客户端驱动直连节点、节点之间 gossip 互信——隐含「内网可信」。但书开头点名的 Redis / memcached 恰恰是「暴露公网被删库勒索」（2016–2017 大批 MongoDB/Redis 事件）和「memcached UDP 放大攻击」（2018 GitHub 1.35 Tbps）的主角。本章该落的点：① 节点间 gossip 与 hinted handoff 的信任边界（一个被攻破的节点可以在「交还」时注入数据，anti-entropy 的 Merkle 比较只能发现不一致、不能判断谁对）；② key 用户可控时非加密哈希把请求挤到一个节点（第五章 GLOSSARY「算法法复杂度攻击」已收，**跨章引用即可**）；③ 客户端到节点的 TLS / 认证（Cassandra client-to-node / node-to-node TLS 选项）。
- 三类框架：**解决** → 节点间 mTLS + 客户端认证；**绕开** → 私网隔离 + 安全组，不加密但不可达；**消除** → 用托管服务把网络边界交给云厂商。
- 需要证据：Cassandra 文档 security 页（client-to-node / node-to-node TLS）；memcached 官方关于 UDP 的警告（`-U 0`，memcached.org 可达）；第一章「安全与韧性」查证文件可复用的链接（OWASP 等）。**注意**：第一章问题已覆盖通用安全，本章只写「去中心化 KV 的信任边界」这一小块，避免重复。

**C15. 调用韧性：coordinator 等 W 个 ACK 的超时、重试风暴、慢节点拖尾、memtable 满时的背压、flapping 节点、hint 队列积压**（图 6-6/6-12/6-17 的箭头都没画超时）
- 问题是什么：本章每根「put → ACK」箭头都隐含「对方会在合理时间内回」。书没讲：① 等不够 W 个 ACK 怎么办——超时返回错误？还是降级成 W=1？（Dynamo：读写都在超时后**追加发送**到更多节点，这就是 speculative read 的雏形——原话待查）② 驱动层重试会把负载放大（重试风暴），与第四章限流章联动；③ W=2 等「第 2 快」本身就比 W=3 等「第 3 快」抗尾延迟——这是 §10 可算的；④ memtable / commit log 磁盘满时写要背压（Cassandra 会把 commitlog 标记为满并拒绝写——待核实）；⑤ 节点反复 up/down（flapping）会让 hint 反复生成又交还。第一章「调用韧性」已覆盖通用超时/重试/熔断，**本章只写「法定人数等待」这一特殊形态**。
- 三类框架：**解决** → 超时后追加发送（hedged request）+ 驱动侧重试上限；**绕开** → 写 W=1 读 R=N 之类的重组，避开等待慢节点；**消除** → 共识存储自带超时语义，客户端不自己算。
- 需要证据：Dynamo §5.x「if R responses are not received within a time limit, … send to additional nodes」原话（待抓）；Cassandra 驱动重试策略文档（datastax.com/dev/docs 可达性未测；java-driver github wiki 可达性未测）；Cassandra WriteTimeoutException 文档；第一章韧性查证文件的锚点。

**C16. 选型方法论：本章设计的「Dynamo 式 AP 存储」和书开头点名的 DynamoDB / memcached / Redis 是三种不同的东西**（p.87 第 1361 行 vs 全章）
- 问题是什么：书第一段说「value 被当 opaque object，如 Amazon Dynamo [1]、Memcached [2]、Redis [3]」，然后整章设计的其实是一个 Cassandra/Dynamo 式的**磁盘 LSM + 环形多副本**存储——memcached 没有持久化、Redis 是单主内存复制、DynamoDB 是托管分区存储（没有客户端环）。读者看完会把「设计一个 KV 存储」等同于「造一个 Redis」。第一章已有数据库选型方法论（三问决策），**本章增量**：在同一棵选型树上，Dynamo 式存储的位置是什么——「数据量超内存 + 写多读少 + 可接受最终一致」；什么时候不该选它（需要 ad-hoc 查询、强一致事务、数据量 < 内存）。
- 三类框架：这一题不是「解决问题」而是「怎么选」，三类框架改写为：**解决** → 自建 Cassandra/ScyllaDB（有运维能力）；**绕开** → 用托管 DynamoDB / 云厂商产品绕开运维；**消除** → 数据量不够大就别上，用 Redis / 关系库消除整个问题域。
- 需要证据：第一章 Q&A 问题 13 的选型三问（复用）；DynamoDB 设计文档「Amazon DynamoDB: A Scalable, Predictably Performant, and Fully Managed NoSQL Database Service」（USENIX ATC 2022，usenix.org 可达性未测）；ScyllaDB / Cassandra 对比页（厂商文档，标注厂商立场）。

### D. 估算（§10）——本章一个数字都没算

**D17. 本章零估算：没有 QPS、存储量、机器数；新组件自身开销全未算**
- 书的数字：只有「< 10 KB」（p.88）、「N=3 / W=R=2」（p.96）、「8 台服务器」（图 6-4）、「12 key / 4 桶」（p.102）、「100 万桶 / 10 亿 key / 每桶 1000」（p.103）、图 6-11 的心跳数字。没有一个反推到「几台机器」。
- 要补的估算（全部标「本文假设」）：
  - (a) 单次写开销：每个副本 1 次 commit log 顺序写 + 1 次 memtable 插入；协调者到 N 台并行发、等 W 台 → 关键路径 = 第 W 快的那台（跨章锚点：第一章同机房 0.5 ms、Redis 18 万 SET/s，只标测试条件）。
  - (b) 单次读开销：1 次 memtable 查 + k 个 SSTable 各 1 次 bloom filter（内存）+ 最多 k 次磁盘读（k = 可能含该 key 的 SSTable 数，由 compaction 决定）。
  - (c) bloom filter 内存：≈ 1.2 × log2(1/p) bit/key，p=1% → ~9.6 bit → 10 亿 key ≈ 1.2 GB/副本（BigTable 论文说「几 GB 内存换掉大量磁盘 seek」，Google 系不可达，改用 RocksDB wiki）。
  - (d) Merkle 树内存：1M 叶 × 20 B（SHA-1）× ~2 ≈ 40 MB/树；256 vnode → 10 GB——算出来就知道为什么 Dynamo 最后换固定分区、Cassandra 要限 max_merkle_trees。**这是本章最该算的一个数**（把 p.103「100 万桶」和第五章 vnode 代价接起来）。
  - (e) hint 存储：宕机时长 × 该节点的写 QPS × 10 KB；1 小时 × 1000 写/s × 10 KB = 36 GB/节点——hint 为什么必须有 TTL 和限流。
  - (f) W=2 vs W=3 的延迟：3 台里第 2 快 vs 第 3 快；用第一章 0.5 ms 同机房往返 + 假设 P99 = 10× 中位数算一下，说明 N=3/W=2 是「1 台慢不拖累」的最低配。
  - (g) 存储：10 亿 key × 10 KB = 10 TB/副本，N=3 → 30 TB 裸容量；按单机 4 TB 数据盘 → 8 台（×3 副本已含）——反推到图 6-17 的 8 节点环「刚好是教学规模，真实 10 亿 key 要 ×2～3 的余量」。
  - (h) 「< 10 KB」对比：DynamoDB 单项上限 400 KB（aws 文档可达性未测，待核实）、Dynamo 论文「objects are typically small」（原话待抓）。
- 三类框架（§10 第 5 条）：估算类「消除」= 用托管服务不自己算；「绕开」= 先做小规模压测拿真实数字再外推；「解决」= 按上面 (a)–(g) 建一张每组件开销表反推机器数。

### E. 与前五章重叠、本章只写增量的（去重提示给续跑者）

| 本章内容 | 前章已覆盖 | 本章增量 |
|---|---|---|
| 一致性哈希、vnode、异构加权（p.93） | 第五章问题 1–4、GLOSSARY 第五章「一致性哈希 / 虚拟节点 / 异构加权」 | 只引用；增量是「存储场景加节点必须搬数据」（A13） |
| 环视图 / 谁来算哈希（图 6-17） | 第五章问题 5 | 增量：存储不能像缓存那样绕开（A5） |
| 临时故障 vs 永久移除（p.101） | 第五章问题 6、GLOSSARY「临时故障 vs 永久移除」 | 增量：hint TTL + anti-entropy 接力（A6/A8） |
| Merkle 树（p.102） | 第五章名词速查表一句「反熵校验用的哈希树」 | 本章展开（A8） |
| gossip（p.100） | 第五章名词速查表一句 | 本章展开（A7） |
| 布隆过滤器（p.106） | 第一章「穿透 / 击穿 / 雪崩」一句 | 增量：每 SSTable 一个 + FPR + 内存（A12） |
| 最终一致性（p.96） | 第四章 GLOSSARY「最终一致性」 | 增量：与 W/R 的关系、因果一致缺档（A3） |
| LWW / 多主复制（p.96） | 第一章问题「多主 / 环形复制 + 冲突合并」 | 增量：Cassandra = LWW、DynamoDB 换方案（A9） |
| CAP 定理（p.90） | 第一章问题 13 一句定义（Wikipedia 链接不可达） | 本章展开 + 可达替代链接（A4） |
| Quorum（p.95） | 第一章 GLOSSARY「共识 / Raft / Quorum」 | **一词两义**：Raft 的 quorum 是多数派投票达成共识；Dynamo 的 W/R quorum 只是读写集合重叠、没有共识。本章必须点明 |
| 限流 / 重试风暴（C15） | 第四章 | 只引用限流章，不重写算法 |
| 安全 / 韧性通则（C14/C15） | 第一章问题（安全与韧性） | 只写本章特有形态 |

## 阶段 1-C：书中所有数字清单（供阶段 4 数字溯源表；页码为 PDF 页）

| 页 | 数字 / 原值 | 性质 | 备注 |
|---|---|---|---|
| p.87 | key 例 `last_logged_in_at`、`253DDEC4`；表 6-1：145→john、147→bob、160→Julia | 举例 | — |
| p.88 | 「less than 10 KB」（单对 KV 大小） | **书的假设** | 全章唯一规模数字，后文再没用过；对比 DynamoDB 单项上限（待核实 400 KB） |
| p.91 | 三副本 n1 n2 n3 | 举例 | — |
| p.93 | 「eight servers, s0…s7」；key0 → s1 | 举例 | 图 6-4 等距 45° |
| p.94 | 「N = 3」；key0 复制到 s1 s2 s3 | **默认值**（无来源） | — |
| p.95 | 「N = 3」「W = 1」；图 6-6 put(key1,val1) | 举例 | — |
| p.96 | R=1 / W=N；W=1 / R=N；W+R>N；**「Usually N = 3, W = R = 2」**；W+R<=N | **书的默认值** | 「usually」没有出处；A2 要查谁在用 |
| p.97 | v1 / v2（正文提到，图上没有） | — | 图 6-8 无 v 标签 |
| p.98 | D1([Sx,1]) D2([Sx,2]) D3([Sx,2],[Sy,1]) D4([Sx,2],[Sz,1]) D5([Sx,3],[Sy,1],[Sz,1]) | 举例 | 图 6-9，source [4] |
| p.99 | 祖先例 D([s0,1],[s1,1]) ⊂ D([s0,1],[s1,2])；兄弟例 D([s0,1],[s1,2]) vs D([s0,2],[s1,1]) | 举例 | 注意这里用小写 s0/s1，图 6-9 用大写 Sx——同一页两套记号 |
| p.99 | 「set a threshold for the length」 | **无数字** | Dynamo 原文阈值待查 |
| p.99 | 「at least two independent sources of information」 | **书的断言** | 原始出处待查（A7） |
| p.100 | 图 6-11 心跳：10232 / 10224 / **9908** / 10237 / 10234；时间 12:00:01 / 12:00:10 / **11:58:02** / 12:00:20 / 12:00:34；Member ID 0–4 | 举例 | 反推心跳周期 ≈ 0.5 s（320 次 / 2.5 min），书没给；成员表只有 5 行但环上 6 台 |
| p.100 | 「predefined periods」 | **无数字** | A7 |
| p.102 | 「key space is from 1 to 12」「4 buckets」；哈希 2343 1456 9865 (4 空白) 2145 7456 9654 **1358** 4358 3542 8705 3697 | 举例 | **key 4 缺失**（图 6-13～6-16） |
| p.102 | 桶哈希 6901 / 6773 / **8601 vs 7975** / 7812 | 举例 | 玩具数字，无法复算，只做结构校验 |
| p.103 | 根 5387 vs 9213；左子树 3545；右子树 4603 vs 2960 | 举例 | 红色路径结构自洽 |
| p.103 | 「one million buckets per one billion keys, so each bucket only contains 1000 keys」 | **书的假设** | 是否 Dynamo 原话待 grep；D17(d) 要算建树内存 |
| p.105 | 写路径 3 步；「predefined threshold」 | **无数字** | A11：Cassandra memtable 阈值待查 |
| p.106–107 | 读路径 5 步 | — | — |
| p.108 | 表 6-2 10 行 | 总结 | 因果颠倒 + 存储引擎缺席 |

全书没有出现的数字（阶段 4 要补并标「本文假设」）：QPS、总存储、机器数、单请求延迟目标、W 个 ACK 的超时、bloom filter 假阳性率、memtable 大小、compaction 频率、hint TTL、gossip 周期与判定次数。D17 列了 (a)–(h)。

## 阶段 1-D：参考文献（p.109）逐条抄录 + 域名可达性预判

| 编号 | 原文 | 域名 | 本机预判 | 替代 / 备注 |
|---|---|---|---|---|
| [1] | Amazon DynamoDB: https://aws.amazon.com/dynamodb/ | aws.amazon.com | 未测（第四章 GLOSSARY 用过 docs.aws.amazon.com 链接，AWS 系可能可达） | — |
| [2] | memcached: https://memcached.org/ | memcached.org | 未测 | — |
| [3] | Redis: https://redis.io/ | redis.io | 可达（第四、五章已用） | — |
| [4] | Dynamo: Amazon's Highly Available Key-value Store: https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf | allthingsdistributed.com | 可达（第五章已抓） | **本章核心原始来源**，A1/A5/A6/A7/A8/A9/A13 都要回这里 grep 原话 |
| [5] | Cassandra: https://cassandra.apache.org/ | cassandra.apache.org | 可达（第五章已用） | — |
| [6] | Bigtable: A Distributed Storage System for Structured Data: https://static.googleusercontent.com/media/research.google.com/en//archive/bigtable-osdi06.pdf | static.googleusercontent.com | **本机已知不可达**（Google 系；第五章 Maglev 论文同域名 000） | 替代：Cassandra 文档对 BigTable 血统的说明、RocksDB wiki、书 ref [9] igvita 博文 |
| [7] | Merkle tree: https://en.wikipedia.org/wiki/Merkle_tree | wikipedia.org | **本机已知不可达** | 替代：Cassandra repair 文档；Merkle 1987 原论文（可达性未测）；RFC 9162 用到 Merkle 树——**RFC 编号待核实**，必须打开 .txt grep 才能进正文 |
| [8] | Cassandra architecture: https://cassandra.apache.org/doc/latest/architecture/ | cassandra.apache.org | 可达（第五章用过 /architecture/dynamo.html） | 本章 A2/A5/A7/A8/A10/A11/A12 的生产实现来源 |
| [9] | SStable: https://www.igvita.com/2012/02/06/sstable-and-log-structured-storage-leveldb/ | igvita.com | 未测（独立博客，可能可达） | 书用 LevelDB 博文解释 SSTable 而不是 BigTable 论文；A11/A12 可用 |
| [10] | Bloom filter https://en.wikipedia.org/wiki/Bloom_filter | wikipedia.org | **本机已知不可达** | 替代：RocksDB wiki bloom filter 页（github.com 可达性未测）、Cassandra bloom_filter_fp_chance 文档、Bloom 1970 原论文 |

注：书的 [1]–[10] 是参考文献序号，不是标准编号。本章**没有引用任何 RFC**。若阶段 2 想用 RFC 9162（证书透明度，Merkle 树）做「权威替代」，必须 `curl https://www.rfc-editor.org/rfc/rfc9162.txt` 后 grep 到条文。

## 阶段 1-E：术语候选（术语 + 一句白话 + 对照 GLOSSARY.md 的去重结果）

> GLOSSARY.md 已有（第五章段）：一致性哈希、哈希环、虚拟节点、分区/段、确定性 token 分配、异构加权、负载偏差、固定分区/哈希槽、Ketama、Maglev、有界负载、惰性迁移 vs 主动迁移、环视图、临时故障 vs 永久移除、热 key 与一致性哈希、算法复杂度攻击（hash-flooding）。第一章段：主从复制、共识/Raft/Quorum、穿透/击穿/雪崩、一致性哈希/哈希槽、分片/热 key/CQRS。第四章段：最终一致性、时钟偏移、背压、本地降级、fail-open/closed 等。**本章这些不重收，只在重复处标注。**

| # | 术语（全称） | 一句白话 | 去重结果 | 候选链接（均未 curl） |
|---|---|---|---|---|
| 1 | **CAP 定理**（Consistency, Availability, Partition tolerance） | 分布式系统遇到网络分区时，一致性和可用性只能保一个 | 第一章 Q&A 问题 13 正文有一句（用 Wikipedia 链接，本机不可达），GLOSSARY **无条目** → 新增；合并时把第一章那句的 Wikipedia 链接换掉 | Gilbert & Lynch 2002 PDF（NUS 自存档，第一章用过）；Brewer 2012 |
| 2 | **PACELC**（Partition? Else Latency vs Consistency） | 分区时选 C 还是 A，没分区时还要在延迟和一致之间选 | 新增 | Abadi 论文页 |
| 3 | **N / W / R 读写法定人数**（read/write quorum；N = replication factor 副本因子） | N 份副本里写等 W 份确认、读等 R 份返回 | **可能重复**：第一章有「Quorum：多数派，例如 3 个节点至少 2 个同意」——**一词两义**：Raft 的 quorum 是多数派投票达成共识，Dynamo 的 W/R 只是读写集合重叠、没有共识。新增独立条目并在两处互相标注 | Dynamo §5；Cassandra consistency levels |
| 4 | **强 / 最终 / 因果一致 / read-your-writes / 线性一致**（consistency models） | 从「读到的一定是最新」到「各自各的、迟早一致」的谱系 | **可能重复**：第四章 GLOSSARY 有「最终一致性」条目 → 新增「一致性模型谱系」一条，最终一致那半句引用第四章 | Cassandra LWT 文档；DynamoDB 读一致性文档 |
| 5 | **Sloppy quorum**（松散法定人数） | 副本挂了就跳过它，用环上下一个健康节点凑数，先保证写得进去 | 新增 | Dynamo §5.4 |
| 6 | **Hinted handoff**（提示移交） | 替挂掉的节点暂存数据，带一张「这是替谁存的」便签，等它回来再交还 | 新增（第五章「临时故障 vs 永久移除」提到崩溃不重平衡，但没讲 handoff）→ 新增并互引 | Dynamo §5.4；Cassandra hinted handoff 配置 |
| 7 | **Coordinator / 协调节点** | 接客户端请求、把读写扇出到副本、等够 W/R 个回应再答复客户端的那个节点；任何节点都能当 | 新增（第五章「环视图」提到 Cassandra 驱动，但无 coordinator 条目） | Cassandra /architecture/dynamo.html；Dynamo §5.1 |
| 8 | **Vector clock / 向量时钟**（版本向量 version vector） | 给每个版本挂一张「谁改过几次」的清单，用来判断两个版本谁先谁后还是打架 | 新增（第一章方案表提到「版本向量」一词，无条目） | Dynamo §4.4；Riak 文档 |
| 9 | **祖先 / 兄弟**（ancestor / sibling） | 向量钟能比出先后的叫祖先、比不出先后的叫兄弟（= 冲突） | 并入 #8 | Dynamo §4.4 |
| 10 | **Dotted version vector**（DVV） | Riak 后来用的向量钟改良版，时钟长度只跟协调者数量有关 | 新增 | Riak 文档（可达性未测） |
| 11 | **LWW**（Last-Write-Wins，最后写入胜出） | 用时间戳比大小，新的盖旧的，不管内容 | **可能重复**：Q&A-第一章 名词速查表有 LWW 行（链接 Dynamo 论文），GLOSSARY.md **未收** → 建议合并时补进 GLOSSARY 第一章段并加「Cassandra 用它、时钟偏移会丢写」 | Cassandra timestamps 文档 |
| 12 | **CRDT**（Conflict-free Replicated Data Type，无冲突复制数据类型） | 让数据结构天生可合并（计数器相加、集合取并），冲突不需要人解 | 新增（第一章方案表提过一次） | Shapiro et al. 2011 |
| 13 | **Gossip protocol**（八卦协议） | 每个节点周期性随机挑几个同伴交换「我听说的 everyone 的状态」，像传八卦一样让全网知道谁死了 | 新增（第五章名词速查表无行，GLOSSARY「环视图」正文里提过 gossip 一词） | Cassandra /architecture/gossip.html；Dynamo §4.6 |
| 14 | **Phi accrual failure detector**（φ 累积故障检测器） | 不数「漏了几次心跳」，而是按历史延迟算「这台这么久没回有多不正常」，给个分数自己定阈值 | 新增 | Cassandra gossip 文档 |
| 15 | **SWIM / 间接探测**（indirect probing） | 我 ping 不通它，就请几个旁人替我 ping，都不通才算它死——书的「两个独立来源」就是这意思 | 新增 | SWIM 论文（可达性未测）/ HashiCorp Serf 文档 |
| 16 | **Anti-entropy / 反熵** | 副本之间定期比对、把落后的补齐，防止「熵」越积越多 | 新增（第五章 Q&A 正文有一句「Merkle 树（反熵校验用的哈希树）」，无条目） | Dynamo §5.4；Cassandra repair |
| 17 | **Merkle tree / 哈希树** | 把一堆数据两两哈希建成的树，比根就知道两边一不一样，顺着不同往下走就能定位到哪一块不同 | 新增（同上，第五章只一句） | Cassandra repair；Merkle 1987 |
| 18 | **Read repair / 读修复** | 读的时候发现副本给的答案不一样，顺手把落后的那份修好 | 新增 | Cassandra read_repair_chance |
| 19 | **SSTable**（Sorted Strings Table） | 按 key 排好序、写完就不改的磁盘文件 | 新增 | 书 ref [9]；RocksDB wiki |
| 20 | **Memtable**（内存表；书叫「memory cache」，是误称） | 内存里有序的写缓冲，满了整张刷成 SSTable；不是缓存、不能淘汰 | 新增（标注书的术语） | Cassandra memtable 文档；RocksDB wiki |
| 21 | **Commit log / WAL**（Write-Ahead Log，预写日志） | 先把写操作顺序追加到磁盘日志再改内存，崩了可以重放 | 新增（第一章有主从复制但无 WAL 条目） | Cassandra commitlog 文档 |
| 22 | **LSM-tree**（Log-Structured Merge Tree，日志结构合并树） | 「先写内存 + 日志、再刷成有序文件、再后台合并」这套存储引擎的总称 | 新增 | 书 ref [9]；RocksDB wiki |
| 23 | **Compaction / 压实** | 后台把多个 SSTable 合并成一个，顺手丢掉被覆盖的旧版本和删除标记 | 新增（**全章未出现**） | Cassandra compaction 策略页 |
| 24 | **Tombstone / 删除标记** | 删除不真删，先写一个「已删」标记，等 compaction 时再清 | 新增（本章 API 无 delete，但讲 compaction 必须带） | Cassandra 文档 |
| 25 | **Bloom filter / 布隆过滤器** | 用很少内存回答「这个 key 一定不在 / 可能在」，可能误判有、绝不漏判 | **可能重复**：第一章 GLOSSARY「穿透 / 击穿 / 雪崩」条目里提到「对策是布隆过滤器」，无独立条目 → 新增并互引 | RocksDB wiki；Cassandra bloom filter 文档 |
| 26 | **读放大 / 写放大 / 空间放大**（read / write / space amplification） | 一次逻辑读要碰几个文件、一次逻辑写要写几次磁盘、数据占的空间是原值几倍 | 新增 | RocksDB wiki；Cassandra compaction 页 |
| 27 | **Snitch / NetworkTopologyStrategy**（机架 / 机房感知放置） | 让副本落在不同机房 / 机架，同机房挂了别一起没 | 新增 | Cassandra 文档 |
| 28 | **LOCAL_QUORUM / EACH_QUORUM**（机房内法定人数） | 只在本机房凑多数派，别等跨洋 | 并入 #3 | Cassandra cql/dml.html |
| 29 | **Bootstrap / 流式搬运**（新节点加入） | 新节点先从邻居拉数据、拉完才算正式成员 | **可能重复**：第五章 GLOSSARY「惰性迁移 vs 主动迁移」已收迁移两分法 → 本章只补「存储场景必须 eager」一句到该条目 | Cassandra bootstrap 文档 |
| 30 | **Speculative read / hedged request**（推测读 / 对冲请求） | 等太久就再发一份给别的副本，谁先回用谁 | 新增（第一章韧性查证文件可能有，待对照 notes/第一章-查证-安全与韧性.md） | Dynamo §5.x |
| 31 | **Hash-flooding** | — | **重复，不新增**：第五章 GLOSSARY 已收 | — |
| 32 | **一致性哈希 / vnode / 异构加权 / 环视图 / 临时故障 vs 永久移除** | — | **重复，不新增**：第五章已收；本章只在正文引用 | — |

## 阶段 1-F：三类框架自查汇总（解决它 / 绕开它 / 消除它；每题三类都已想过，续跑者直接取用）

| 题 | 解决它（修组件） | 绕开它（改读/写路径） | 消除它（让问题不存在） |
|---|---|---|---|
| A1 W+R>N 不充分 | 法定人数 + 版本比较 + read repair | 读写粘同一协调者 / LWT | 共识存储；KV 只放可丢数据 |
| A2 N/W/R 默认 | 按请求类型分别设 W/R；从尾延迟反推 | 会话粘性 + W=R=1 实现 read-your-writes | 用共识/单主把 N/W/R 藏掉 |
| A3 一致性模型 | 分级：ONE 默认 + 关键路径 QUORUM/LWT | 客户端版本号缓存 | 强一致 key 挪到共识存储 |
| A4 CAP 分区 | 区分崩溃/分区/慢三种故障 | LOCAL_QUORUM 绕开跨 DC 分区 | 单 DC / 单节点消除 P |
| A5 coordinator | 驱动维护环视图 + 随机协调者 | LB 前置（需按 key 路由） | 客户端自算直连副本 |
| A6 hinted handoff | hint 落盘 + TTL + 交还限流 | hint 过期交给 anti-entropy；读引到持 hint 节点 | 不做 hint 只靠 read repair；或 W=N |
| A7 gossip 判定 | phi accrual / SWIM 间接探测 | 协调者超时换节点不等全局判定 | 客户端超时重试（写变 sloppy） |
| A8 anti-entropy | 固定分区建树 + 限流后台 + 定期全量 repair | read repair 在读时修 | 同步复制；CRDT |
| A9 vector clock | DVV 限制时钟长度 | LWW 时间戳 | 单主消除并发写；CRDT |
| A10 跨 DC 复制 | DC-aware 放置 + LOCAL_QUORUM | 跨 DC 异步多活 | 单 DC |
| A11 写路径 | 显式 fsync 策略 + 阈值按内存反推 + compaction | 背压（拒写/排队）；B+树换 LSM | 纯内存 + 快照；append-only 无覆盖 |
| A12 读路径 | 每 SSTable 一个 bloom filter + 新→旧查找即停 + 版本合并 | row cache 前置 | compaction 合成单版本 |
| A13 自动伸缩 | 流式分批搬 + 搬完进环 | 搬迁期读写继续打旧节点 | 固定分区 + 槽迁移；托管自动分裂 |
| C14 安全边界 | mTLS + 客户端认证 | 私网隔离 | 托管服务 |
| C15 调用韧性 | 超时后追加发送 + 驱动重试上限 | 重组 W/R 避开慢节点 | 共识存储自带超时语义 |
| C16 选型 | 自建 Cassandra/ScyllaDB | 托管 DynamoDB | 数据量不够大就别上 |
| D17 估算 | 每组件开销表反推机器数 | 小规模压测外推 | 托管服务不自己算 |

**§14 六问对照结果**：默认是什么 → A2（N/W/R）、A3（一致性级别）、A9（冲突解法）三题都欠一个「业界默认」，阶段 2 必查；谁在用 → A9 最关键（Cassandra 从未用 vector clock，DynamoDB 换了）；参数怎么定 → A2（从容错/尾延迟反推）、A7（周期/次数）、A11（memtable 阈值）；一词两义 → Quorum（Raft vs Dynamo）、Memory cache（memtable 误称）、server（应用服务器 vs 协调节点）、partition（网络分区 vs 节点宕机）四处；cons 是否语义选择 → 「vector clock 增加客户端复杂度」不是缺陷而是把冲突暴露给业务（LWW 则是静默丢）；原始来源后来换成什么 → A9（DynamoDB）、A8（Cassandra incremental repair 不靠 Merkle）、A13（Dynamo 换固定分区，第五章已查）。
**§10 对照结果**：本章零估算；D17 列了 (a)–(h) 八项要补的开销，其中 Merkle 树内存（d）和 hint 存储（e）是书里新引入组件的自身开销，必须算；W=2 vs W=3（f）要引第一章 0.5 ms 锚点。
**§11 对照结果**：C14 安全（去中心化 KV 的信任边界）、C15 韧性（法定人数等待 + 重试风暴 + 背压）、C16 选型（Dynamo 式存储在选型树上的位置）三块都是本章增量，通则引用第一章不重写。

## 阶段 1-G：未核实清单 + 需人工复核的图

### 未核实项（全部是我凭记忆写的「待核实」数值/论断，阶段 2 必须逐条 curl + webfetch 或 grep 原文；核不到就标「未核实」或删）

| # | 待核实内容 | 出处（我记忆中的） | 对应题 |
|---|---|---|---|
| U1 | Cassandra `commitlog_sync` 默认 `periodic`、`commitlog_sync_period_in_ms` 默认 10000 ms（最多丢 10 s） | cassandra.yaml | A11 |
| U2 | Cassandra `bloom_filter_fp_chance` 默认 0.01（SizeTiered） | cassandra.yaml | A12 |
| U3 | Cassandra `read_repair_chance` 默认 0.1、`dclocal_read_repair_chance` 0.1 | cassandra.yaml | A12 |
| U4 | Cassandra `max_hint_window_in_ms` 默认 3 小时；hints 有 TTL | cassandra.yaml | A6 |
| U5 | Cassandra phi 阈值默认 8；gossip 用 generation 计数 | cassandra.yaml / gossip 文档 | A7 |
| U6 | Cassandra `gc_grace_seconds` 默认 10 天；repair 建议按此周期手动跑 | cassandra.yaml | A8 |
| U7 | Cassandra 2.1+ incremental repair 不用 Merkle 树（用 repairedAt）；full repair 才用 | Cassandra 文档 | A8 |
| U8 | Cassandra Java driver 默认 consistency level：3.x ONE，4.x LOCAL_QUORUM | DataStax 文档 | A2 |
| U9 | Cassandra 2009 论文有「不用 vector clock、用 LWW」原话 | Lakshman & Malik, LADIS 2009 | A9 |
| U10 | DynamoDB 用单项版本号 + 条件写，不用 vector clock | DynamoDB 文档 | A9 |
| U11 | DynamoDB 强一致读消耗 2× RCU；单项上限 400 KB | AWS 文档 | A2 / D17 |
| U12 | Dynamo §4.4 时钟截断阈值「say 10」+「has not surfaced as a problem」原句 | Dynamo 论文 | A9 |
| U13 | Dynamo §5.4「read repair」「anti-entropy throttled」「hinted handoff 只处理 temporary failures」原句 | Dynamo 论文 | A6 / A8 |
| U14 | Dynamo §5.x「超时后向更多节点发读」原句 | Dynamo 论文 | C15 |
| U15 | Dynamo §6.2 多 DC「every data center contains a full copy」 | Dynamo 论文 | A10 |
| U16 | 「one million buckets per one billion keys」是否来自 Dynamo | Dynamo §5.4 | A8 / D17 |
| U17 | Merkle 树叶子哈希的是 key 还是 value（Dynamo / Cassandra 各自） | Dynamo §5.4；Cassandra repair 文档 | A8 |
| U18 | Brewer 2012「CAP Twelve Years Later」对程度化 / ATM 离线取款的表述 | computer.org 或 brewer 主页 | A4 |
| U19 | Abadi PACELC 论文可达链接 | cs.umd.edu/~abami | A4 |
| U20 | Bailis et al. 对 partial quorum / PBS 的分析链接 | Berkeley / VLDB | A1 |
| U21 | Riak DVV 文档链接可达性 | docs.riak.com | A9 |
| U22 | CRDT 综述 Shapiro 2011 链接可达性 | hal.inria.fr | A9 |
| U23 | SWIM 论文 / Serf 文档链接可达性 | wisc / cornell / consul.io | A7 |
| U24 | RocksDB wiki（write_buffer_size 64 MB、bloom 10 bit/key）可达性 | github.com | A11 / A12 |
| U25 | igvita.com（书 ref [9]）可达性 | — | A11 / A12 |
| U26 | Redis Cluster `cluster-node-timeout` 默认 15000 ms | redis.io | A7 |
| U27 | BigTable 论文本机不可达 → 用什么替代其 §5.3 compaction 原话 | — | A11 |
| U28 | memcached 官方对 UDP 放大攻击的警告（`-U 0`） | memcached.org | C14 |
| U29 | Merkle 1987 原论文可达性；RFC 9162 条文（若要用） | — | A8 |
| U30 | 「requires at least two independent sources」是否出自 Dynamo 或其他原始来源 | — | A7 |
| U31 | Cassandra / Dynamo / HBase 的默认 RF=3 | 各自文档 | A2 |
| U32 | 所有「业界通用」标注：Cassandra（Dynamo 式 + BigTable 引擎）、Riak（vector clock）、DynamoDB（托管）、ScyllaDB | 各自官网 | 全部方案表 |

### 需人工复核的图（我目视确认了「图上就是这样」，但「书是不是画错了 / 要不要在正文说图错」由人决定）

| 图 | 页 | 复核点 | 我的判断 |
|---|---|---|---|
| 图 6-3 | p.92 | 红叉打在节点上、连线没断 → 画的是「节点宕机」不是「网络分区」 | **图文不符**（正文说 partition），建议正文点明并配 CAP 正确语义 |
| 图 6-6 | p.95 | 实线（计入 quorum）是 s0，正文例子说「收到 s1 的 ACK」 | 小不一致，两例都合法，审查表记一笔即可 |
| 图 6-11 | p.100 | 成员表 5 行（ID 0–4）vs 环上 6 台（s0–s5）；无「其他节点确认」回箭头 | **图漏 s5**；确认回路缺失与正文「两个独立来源」矛盾 |
| 图 6-12 | p.101 | s3 零箭头；hint / TTL / 交还全无 | **图文矛盾**（正文核心机制图上没有） |
| 图 6-13～6-16 | p.102–103 | key 4 在所有 Merkle 图中缺失（第二桶顶格空白） | **画漏或故意省**，正文说 1–12 应每桶 3 个；建议正文脚注 |
| 图 6-17 | p.104 | coordinator 在环上（n6）；无 key 落点；与 6-6/6-12 画法不一致 | 三张图三种画法，正文要统一口径 |
| 图 6-21 | p.106 | 单个 Bloom filter 画在 DISK 区 | **位置/数量误导**，正文要纠正为「每 SSTable 一个、通常在内存」 |
| 图 6-1 | p.90 | CA 区域与 CP/AP 同等实心 | 设计层面争议（2-of-3 画法），正文配 PACELC |
| 表 6-2 | p.108 | HA writes → vector clocks 因果颠倒；无存储引擎行 | **表本身有误**，正文作为「总结表别直接背」 |

小标签 OCR 全部失败但目视全部可读，**没有一张图因「读不到标签」需要人工复核**。

## 交接说明（给续跑者：从阶段 2 开始，不用重读原书）

### 已做（阶段 0 + 阶段 1，全部在本文件）
- 阶段 0：页码 p.87–109、markdown 1351–1740、23 张图的 pdfimages 清单与 ppi 异常标注、页码→行号映射。
- 阶段 1：23 张图逐张目视审查（含相邻图差分）；A1–A13 核心机制问题 + B 图暴露 + C14–C16 全书性缺失 + D17 估算 + E 重叠表；三类框架汇总；§14/§10/§11 对照结论；数字清单；参考文献逐条 + 域名预判；32 条术语候选（含 5 条可能重复、2 组不新增）；32 条未核实项；9 张需人工复核的图。

### 未做（额度用尽，按顺序接手）
1. **阶段 2 查证**：先对「阶段 1-G 未核实清单」U1–U32 和参考文献 10 条批量 `curl -sIL`，再按主题拆 3 份 `Q&A/notes/第6章-查证-*.md`：
   - `第6章-查证-原始来源.md`：Dynamo 论文（书 ref [4]，allthingsdistributed.com 可达）§4.2 / §4.4 / §4.5 / §4.6 / §5.1–5.4 / §6.2 原话——A1/A5/A6/A7/A8/A9/A10/A13 全部回这里；Cassandra 2009 论文（U9）；Gilbert & Lynch + Brewer 2012 + Abadi PACELC（A4）。
   - `第6章-查证-生产实现.md`：Cassandra 文档（书 ref [5][8]，可达）consistency levels / gossip / hinted handoff / repair / commitlog / memtable / compaction / bloom filter / snitch——A2/A6/A7/A8/A10/A11/A12；RocksDB wiki（U24）；Redis Cluster timeout（U26）。
   - `第6章-查证-竞争方案.md`：Cassandra LWW vs vector clock（A9 一词两义 / 原始来源换方案）、DynamoDB 条件写（U10–U11）、Riak DVV（U21）、CRDT（U22）、SWIM/Serf（U23）、Bailis PBS（U20）、安全（U28）。
   - 每条 U 项核到原话就写「」+ 来源；核不到写「未核实」并删掉我写的数值。**本机不可达域名（Wikipedia / Google 系 / Medium / archive.org / ISO / Meta）直接找替代，不重试。**
2. **阶段 3 术语沉淀**：`Q&A/notes/第6章-术语沉淀.md`，从「阶段 1-E」32 条里取，合并时注意 5 条「可能重复」（#3 Quorum、#4 最终一致、#11 LWW、#25 Bloom filter、#29 bootstrap）要和既有条目互标而不是重收。
3. **阶段 4 写作**：`Q&A/Q&A-第6章.md`。建议问题数 12–14：A1–A13 全部 + C14–C16 合成一题「去中心化 KV 的安全/韧性边界」+ D17 合进开头「本章零估算」或单独一题；B 组和表 6-2 进「图示审查表」。每题 7 块齐全、600–1200 字（Word 口径）、伪代码 8–25 行含失败路径；图用 `../markdown/assets/pXXX-imgNN.png`。数字溯源表用「阶段 1-C」。
4. **阶段 5 retro**：`Q&A/notes/第6章-retro.md`。本章特有的流程发现可写：(a) Read 工具能直接看图，23 张图零「读不到标签」，比第五章 OCR 10 轮省得多——**建议以后先 Read 原图再 OCR 交叉**；(b) 相邻图差分仍是必要的（6-2/6-3 证明「分区」只画了个叉）；(c) ppi 异常的 7 张（6-2/6-3/6-4/6-12/6-13/表 6-2）恰好都是图文有出入的图，**「ppi 异常 → 优先怀疑图文不同步」这条经验在本章再次成立**；(d) 算法类章节要专门查「书点名的系统是不是真用了这个算法」（Cassandra × vector clock）。
5. **合并**：GLOSSARY.md 和 章节Q&A输出要求.md 只由主会话合并。

### 写作时容易踩的坑（本章特有）
- coordinator 画法三张图三个样，正文要统一成「任何节点都能当协调者」，别跟着图走。
- 「Memory cache」一律写成 memtable 并括注书的叫法。
- 「partition」在图 6-3 指节点宕机，正文区分清楚。
- Quorum 一词两义（Raft vs Dynamo）必须在第一次出现时点明。
- 所有「默认值」（N=3、W=R=2、心跳周期、hint TTL、FPR、fsync 周期）书里要么没给要么没出处，正文标「本文假设」或查到的来源，别混。
- 「Cassandra 用 vector clock」是书的错误，正文要明说并给 LWW 来源。
- 本文件所有链接均未 curl，全部按「未核实」处理。

## 阶段 2 更正（续跑子代理追加，2026-12-30；以上原文一字未改）

> 候选链接批量 curl 60 个、抓正文 50 页；原话见 `Q&A/notes/第六章-查证-原始来源.md`、`-生产实现.md`、`-竞争方案.md`。正文 `Q&A/Q&A-第六章.md` 14 题、771–918 字、伪代码 9–15 行。以下是对本文件阶段 1 各节的更正。

### 候选问题的合并与去留

| fragments 编号 | 正文处理 | 说明 |
|---|---|---|
| A2 + A3 | 合并为问题 3 | 「N/W/R 默认」与「一致性模型缺中间档」共用同一张方案表（按请求分级） |
| A1、A4、A5、A6、A7、A8、A9、A10、A11、A12、A13 | 各成一题（问题 1、2、4、5、6、7、8、9、10、11、12） | 结构未变 |
| C14 + C15 | 合并为问题 13 | 安全与韧性都是「图 6-17 每根箭头的隐含前提」，合题更省字数 |
| C16 + D17 | 合并为问题 14 | 选型结论「放不进内存才上 Dynamo 式」由估算表直接推出 |
| B 组全部 | 并入对应 A 题（与交接说明一致） | 图 6-6 实线 s0 vs 正文 s1 只在审查表记一笔 |
| E 组重叠 | 只引用第五章，不重写 | — |

### U1–U32 的核实结果（详见查证 ③ §3）

- ✅ 核实：U1（periodic / 10000 ms）、U2（0.01 / Leveled 0.1；ddl 页另写 0.00075，两页不一致）、U4（3 h）、U5（phi 8 + generation）、U6（gc_grace 864000 + 手动 repair）、U9（LADIS 2009 原话）、U12（「say 10」+「has not surfaced in production」）、U17（叶子哈希 value）、U23（SWIM PDF + Consul 页）、U25（igvita 200）、U29（RFC 9162 §2.1.1 原文）、U27（Bigtable 替代：LADIS 转述 + Cassandra 存储引擎页）。
- ⚠️ 部分核实、其余删除：U3（`read_repair_chance 0.1` **删除**，5.0 文档改为 `read_repair = BLOCKING` 默认）、U7（「增量修复不用 Merkle」**改写**为文档原话「只修上次之后的分区」，repairedAt 不进正文）、U10（条件写核实，「单项版本号」不写）、U11（「half the cost」核实，400 KB **删除**）、U13（read repair 与「transient」核实，「throttled」全文无命中**删除**）、U24（64 MB 核实，10 bit/key 不写）、U26（NODE_TIMEOUT 语义核实，15000 不写）、U31（只写 Dynamo「(3,2,2)」，Cassandra / HBase 默认 RF 不写）、U32（Riak DVV / ScyllaDB 不标）。
- ❌ 未核实（本机不可访问，不进正文）：U8（docs.datastax.com 404）、U18（Brewer 2012：InfoQ 405 / berkeley 404）、U19（PACELC：umd 404 / blogspot 空）、U20（PBS：vldb 返回 HTML）、U21（Riak DVV 跳回首页）、U22（CRDT：hal Anubis 反爬）、U28（memcached.org 首页无 UDP 说明）。
- ❌ **反向核实（原文相反或误记）**：U14（Dynamo 读状态机是「fail the request」，不是「超时后向更多节点发读」；推测读改引 Cassandra `speculative_retry`）、U15（「every data center contains a full copy」全文无命中，原话是「the preference list… spread across multiple data centers」）、U16（「one million buckets」不是 Dynamo 原话，标书的假设）、U30（「两个独立来源」不出自 Dynamo，Dynamo 立场是「purely local… entirely sufficient」且放弃了全局失败视图）。

### 估算更正（D17）

- (g) 存储：原算「10 亿 × 10 KB × 3 ÷ 4 TB ≈ 8 台」漏了 compaction 空间放大余量；正文按 ×2 余量改 **16 台**（8 台是裸容量下限）。
- (e) hint：原按 1 h 算 36 GB；正文按 Cassandra 默认窗口 3 h 算 **108 GB**（1000 写/s × 10 KB 仍是假设）。
- (c) bloom：公式 ≈ 1.44·log₂(1/p) 是本文计算；可引的来源只有 Cassandra 页「0.01 需要约 3 倍于 0.1 的内存」。
- (f) 尾延迟：W=2 vs W=3 用「各副本独立慢」假设，相关性慢未算（已进第二遍重读）。

### 其他更正

- Cassandra 5.0 文档路径已迁移到 `/doc/latest/cassandra/…`，本文件「阶段 1-D」和 A 组里写的旧路径（`/architecture/gossip.html`、`/cql/dml.html`、`/configuration/cass_yaml_file.html`）全部 404；正文一律用新路径。
- 「ppi 异常共 7 张」中 p091（6-2）、p093（6-4）图文无出入；「ppi 异常 → 图文不同步」对 6-3 / 6-12 / 6-13 / 表 6-2 成立，对 6-2 / 6-4 不成立——retro 已按此措辞。
- 需人工复核的图不变（9 张），正文图示审查表已逐张标注「以本文件阶段 1-A 为准」。
- 术语沉淀按任务说明写 `notes/第六章-术语沉淀.md`（本文件名用「第6章-」，两种前缀并存，主会话合并时注意）。
