# Q&A-第七章：设计分布式系统中的唯一 ID 生成器

> 配套书：`System Design Interview by Alex Xu` 第七章 DESIGN A UNIQUE ID GENERATOR IN DISTRIBUTED SYSTEMS（PDF 第 110–118 页，pdftotext 分页符核实：p.109 是第六章末页、p.119 是第八章首页；markdown 第 1741–1904 行）。
> 素材与查证底稿：`Q&A/notes/第七章-查证-原始来源.md`、`Q&A/notes/第七章-查证-生产实现.md`、`Q&A/.scratch/第七章-fragments.md`、`Q&A/notes/第七章-术语沉淀.md`。
> 链接检查日期：2026-12-30（正文链接 curl 全部 200，并抓到正文原话；本机不可达的列在附录 B）。raw.githubusercontent.com 的 5 个链接抓取时 200，2026-12-31 复检时 000（本机网络抖动，非 404），抓到的原文件副本存放在 `Q&A/notes/sources/第七章/`。

## 怎么读这篇文档

这一章只有 9 页、7 张图，是全书最短的章节之一，却把「每张架构图都要用」的组件讲完了：数据库表的主键从哪来。书的结构很清楚：先列需求（唯一、纯数字、64 位、按日期有序、每秒 1 万个），再给四个方案（多主库自增、UUID、ticket server、Twitter snowflake），最后选 snowflake，讲位布局、时间戳、序列号，收尾时提了三个「有空再讲」的点（时钟同步、位宽调整、高可用）。它的盲区有四个。一是**每个方案都和原始来源对不上**：图 7-2 的「多主库复制」没有画复制；图 7-4 的 ticket server 被 Flickr 原文打脸——人家是两台奇偶分工、不同步，书却说「多台要数据同步」；UUID 一节只说 v4，把「UUID 不随时间递增」当成 UUID 的属性。二是**位布局图只画数据结构不画角色**：snowflake 到底是库还是服务、worker ID 谁分配、同一毫秒超过 4096 个怎么办、时钟回拨怎么办，书一句「超出本书范围」就过去了。三是**需求没有反推**：每秒 1 万个 ID 这个数出自 Twitter README 的「每进程每秒 1 万」，书全章再没用它算过一台机器够不够。四是**四个全书性缺失主题在本章都有特有形态**：安全 = 可枚举 ID 与 JS 53 位精度丢失（图 7-1 的 19 位 ID 正好踩中）、韧性 = 时钟回拨时调用方怎么办、选型 = 书给清单不给决策树、备份与恢复 = 发号器状态从旧快照恢复就会重号。本文 8 个问题按固定结构展开，7 张图用目视原图 + tesseract 交叉审查（图 7-5 vs 7-6 做了逐像素差分，图 7-7 的每个数字都用 Python 与 `date -u` 双路复算）。读完你应该能回答：什么场景该用哪个方案、snowflake 的位宽怎么算、时钟回拨时谁来兜底、为什么不能用 JSON 数字传 64 位 ID。

## 一句话结论速查

| # | 书中遗留问题 | ⭐ 最佳实践 | 不建议默认用 |
|---|---|---|---|
| 1 | 图 7-2「多主库自增」没画复制，每号一次写，加减机器要重排 | 两台独立库 + 奇偶起点（Flickr 原版）+ 应用轮询故障切换；超过两三台就换号段或本地生成 | 把「步长 = 机器数」当可扩展方案 |
| 2 | UUID 一节只讲 v4；「不随时间递增」以偏概全；128 位的真实代价没说 | 64 位不是硬要求 → UUIDv7（RFC 9562 SHOULD）；64 位硬要求 → snowflake 类 | 把 UUID 当 36 字符主键存进 MySQL |
| 3 | ticket server 画成单台 SPOF，「多台要数据同步」与 Flickr 原文相反 | 号段（一次取 N 个）+ 双 buffer；步长 = 高峰 QPS × 600 | 每个号都写一次数据库 |
| 4 | 位布局图没说参数怎么定、溢出怎么办、机器号谁分配 | 默认 Twitter 布局、进程内库模式、worker ID 由协调服务分配、溢出等下一毫秒 | 手工配 worker ID 不校验 |
| 5 | 「时钟同步超出范围」；「多核」说法把问题说偏 | 检测回拨就拒绝 + NTP 只微调不跳钟 + 启动比对 + 调用方换节点 / 降级 | 回拨时继续发号或借未来时间 |
| 6 | 安全整类缺失：可枚举 ID、JS 53 位失真、随机源 | 对外不暴露内部 ID；JSON 用字符串传 64 位 ID；CSPRNG 并在 fork 后重播种 | 把 user_id 直接放 URL / JSON 数字 |
| 7 | 选型没方法论：四个方案 + 号段 / UUIDv7 / ULID / ObjectId 怎么选 | 决策树：要不要 64 位 → 要不要有序 → 要不要单调 → 要不要无空洞 → 要不要不可预测 | 背「snowflake 最好」 |
| 8 | 备份与恢复整类缺失：发号器状态恢复 = 重号 | 恢复时把 max_id 向前推到安全位置；snowflake 用持久 worker ID + 启动比对上次发号时间 | 直接恢复旧快照的计数器 |

## 名词与缩写速查

| 术语 | 一句话解释 | 参考 |
|---|---|---|
| UUID | 128 位标识符；v4 随机 122 位、v1 含时间戳和 MAC、v7 含 48 位毫秒时间戳可排序 | [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.txt) |
| 生日界 | N 个值里随机取 n 个出现重复的概率 ≈ 1 − e^(−n²/2N)；v4 每秒 10 亿个约 86 年到 50% | [RFC 9562 §6.7](https://www.rfc-editor.org/rfc/rfc9562.txt) |
| auto_increment_increment / offset | MySQL 自增的步长与起点；(2,1) 发奇数、(2,2) 发偶数 | [Flickr ticket server](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/) |
| Ticket server | 专用 DB 用 REPLACE INTO + LAST_INSERT_ID() 一次发一个整数；Flickr 两台奇偶 | 同上 |
| 号段 / Segment | 一次从 DB 取一段 ID 放内存慢慢发，DB 压力降到 1/step；Leaf 双 buffer | [美团 Leaf](https://tech.meituan.com/2017/04/21/mt-leaf.html) / [PostgreSQL CREATE SEQUENCE](https://www.postgresql.org/docs/current/sql-createsequence.html) |
| Snowflake ID | 1 + 41 + 5 + 5 + 12 位；Twitter 2010 年的 Thrift 服务 | [snowflake-2010 README](https://raw.githubusercontent.com/twitter-archive/snowflake/snowflake-2010/README.mkd) / [IdWorker.scala](https://raw.githubusercontent.com/twitter-archive/snowflake/snowflake-2010/src/main/scala/com/twitter/service/snowflake/IdWorker.scala) |
| 自定义纪元（custom epoch） | 时间戳从哪一刻数起；Twitter 用 1288834974657 = 2010-11-04 01:42:54 UTC，69 年后溢出 | IdWorker.scala L25 |
| worker ID / datacenter ID | 区分节点的 10 位，全局不能重；Leaf 用 ZooKeeper 持久顺序节点分配 | [Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html) |
| k-sorted | Twitter 对 snowflake 的原始承诺：大致按时间有序（1 秒内），跨机器同毫秒不保证先后 | snowflake-2010 README |
| 时钟回拨（clock rollback） | 系统时钟往回跳；snowflake 记住上次发号时间，回拨就拒绝 | snowflake-2010 README / Leaf 博客 |
| NTP step / ADJ | 偏差超过 125 ms 直接跳钟（可能倒退），小于则微调；1000 s 是 panic 阈值 | [RFC 5905 §12](https://www.rfc-editor.org/rfc/rfc5905.txt) |
| CLOCK_REALTIME | Linux 的系统级墙上时钟，会被跳钟和 NTP 频率调整影响——不是每核一个 | [man7 clock_gettime](https://man7.org/linux/man-pages/man2/clock_gettime.2.html) |
| MAX_SAFE_INTEGER | JS 只能精确表示 ±(2^53 − 1)，64 位 ID 经 JSON 会失真 | [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER) / [RFC 8259 §6](https://www.rfc-editor.org/rfc/rfc8259.txt) |
| CSPRNG | 密码学安全伪随机数生成器；RFC 9562 要求 UUID 用它，fork 后要重播种 | [RFC 9562 §6.9](https://www.rfc-editor.org/rfc/rfc9562.txt) |
| 趋势递增 / 单调递增 / 无空洞 | 整体随时间变大 / 下一个一定更大 / 连续不跳号；序列和 snowflake 都不保证无空洞 | [PostgreSQL CREATE SEQUENCE](https://www.postgresql.org/docs/current/sql-createsequence.html) |
| 位域拼接（bit packing） | 按位宽把几个字段移位后「或」进一个整数；书叫 divide and conquer 是误用 | IdWorker.scala L91-94 |
| ULID | 128 位 = 48 位毫秒 + 80 位随机，26 字符 Base32，字符串字典序即时间序 | [ulid/spec](https://raw.githubusercontent.com/ulid/spec/master/README.md) |
| ObjectId | MongoDB 的 96 位 ID：4 字节秒时间戳 + 5 字节进程随机值 + 3 字节计数器 | [MongoDB](https://www.mongodb.com/docs/manual/reference/method/ObjectId/) |
| Sonyflake | Sony 的变体：39 位 10 ms + 8 位序列 + 16 位机器，寿命 174 年 | [Sonyflake README](https://raw.githubusercontent.com/sony/sonyflake/master/README.md) |
| Leaf | 美团分布式 ID 系统：号段模式 + snowflake 模式，ZK 分配 worker ID | [Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html) |
| SPOF | 单点故障（第一章已收录） | — |

## 图示审查表

7 张图全部直接目视原图，再用 tesseract（psm 3；可疑处放大 4–5 倍 + tsv 看置信度）交叉验证，零「读不到标签」。图 7-5 vs 7-6 用 `pdfimages` 抽原图做逐像素差分；图 7-7 的每个数字用 Python 与 macOS `date -u` 双路复算。

| 图 | 页 | 读到的 | 问题 | 影响 |
|---|---|---|---|---|
| 图 7-1 | p.110 | 单列表 user_id，5 个 19 位 ID；199 ppi（其余 6 张 150，后期补图） | 五个数用 Twitter 纪元解码全是 snowflake 布局（2020-02～04，一个 2022-09）——讨论方案前就把答案的输出亮出来却不说明；列名 user_id + 顺序 ID = 对外可枚举；19 位 > 2^53，JS 失真书未提 | → 问题 6、7 |
| 图 7-2 | p.112 | 两个「My SQL」方框，箭头「1, 3, 5 …」「2, 4, 6 …」指向 Web servers 框（框内是服务器机架图标） | 两个库之间**没有复制连线**——「multi-master replication」的 replication 不存在；箭头方向 = web 服务器去库里取号，每号一次 DB 写没算；奇数库挂了奇数号全停没画 | → 问题 1 |
| 图 7-3 | p.113 | 4 个「Web SeLver」（拼写错误，OCR 读作 Sever）+ 虚线 ID gen | ID gen 画在 web 服务器内（库模式）；没画随机源；没标 UUID 版本 | → 问题 2、6 |
| 图 7-4 | p.113 | 4 个 Web Server 各一条**无箭头**线汇到一个 Ticket Server 方框（无数据库图标） | 单台 = SPOF（书承认），但 Flickr 原文是两台奇偶；没画 SQL、没画挂了怎么办 | → 问题 3、8 |
| 图 7-5 | p.114 | 1 bit / 41 bits / 5 bits / 5 bits / 12 bits → 0 / timestamp / datacenter ID / machine ID / sequence number | 位宽和 = 64 ✓；「sign bit 留作未来用」是误读；没画纪元、没画 >4096/ms 的行为、没画谁分配机器号 | → 问题 4 |
| 图 7-6 | p.115 | 与 7-5 逐像素相同，仅标题数字不同（差异 bbox 496–512 × 128–150） | 正文声明「relisted」，不算缺陷；但 deep dive 阶段复用同一张图，等于「深入设计」没有新信息 | → 问题 4 |
| 图 7-7 | p.115 | 位串 → 297616116568 → +1288834974657 → 1586451091225 → Apr 09 2020 16:51:31 UTC | 全部数字独立复算一致（16:51:31.225 UTC）；只画正常路径，没有时钟回拨分支 | → 问题 5 |

![图 7-2：两个 MySQL 之间没有复制连线，箭头从库指向 Web servers——这是「两台各发奇偶号的独立库」，不是 multi-master replication](../markdown/assets/p112-img01.png)

![图 7-4：单一 Ticket Server 方框、连线无箭头、没有数据库图标，也没有挂了怎么办](../markdown/assets/p113-img01.png)

![图 7-5：位布局只画数据结构——没画纪元、没画溢出、没画谁分配 datacenter ID / machine ID](../markdown/assets/p114-img01.png)

## 问题 1：图 7-2「多主库自增」——没有复制、每号一次写、加减机器要重排

**书中在哪**：p.112「Multi-master replication」小节与图 7-2；正文三句：「increase it by k, where k is the number of database servers」「next ID … plus 2」，缺点三条：难跨机房、跨机器不随时间递增、加减机器扩不动。

**问题是什么**：书给这个方案起名「多主库复制」，但图上两台 MySQL 之间一根线都没有，画的其实是两台互不相干的自增库：一台设步长 2 起点 1 发奇数，另一台步长 2 起点 2 发偶数。这件事的真实出处是 Flickr 2010 年的 ticket server 文章——Flickr 的两台发号库就是这样配置的，而且明说「replicating between the boxes would be problematic」，也就是**故意不复制**。所以第一个问题是怎么做才对：图上箭头从库指向 Web servers，意思是每发一个号 web 服务器都要去写一次库再读回自增值，10,000 个号/秒就是 10,000 次写/秒打在一台 MySQL 上，书没算这笔账。第二个问题是失败路径：奇数库挂了，奇数号就发不出来，图上一个叉都没画。第三个问题是书的第三条缺点「加减机器扩不动」说对了但没给解法：机器数从 2 变 3，步长从 2 变 3，已有两台的起点都得重排，美团 2017 年的文章形容为「简直是噩梦」。

**图示审查**：图 7-2 的「My SQL」中间多了一个空格；Web servers 框里画的是服务器机架 / 数据库图标，和右侧文字不匹配；两个箭头标注「1, 3, 5 …」「2, 4, 6 …」是图里唯一正确的信息。缺的三样：库与库之间的「不复制」声明、web 服务器到库的失败分支、机器数变化的处理。

**名词先看懂**：auto_increment_increment / auto_increment_offset——MySQL 的两个变量，前者是自增步长，后者是起点；两台库分别设 (2, 1) 和 (2, 2)，一台只出奇数一台只出偶数，不用同步就不会重。REPLACE INTO + LAST_INSERT_ID()——Flickr 的发号 SQL：往一张只有一行的表 REPLACE 一条记录，让自增列加一，再读回这个新值。SPOF（Single Point of Failure，单点故障）——一个部件坏了全系统停（第一章已收录）。

**可选方案**（三类框架：解决 = 把两台库配对并加故障切换；绕开 = 一次取一段号少碰库；消除 = 本地生成不碰库）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 两台独立库 + 奇偶起点 + 轮询 | 业界通用（特定场景） | 库 A (2,1)、库 B (2,2)，应用轮询，一台超时换另一台；启动时校验两台起点不同 | 最多两三台；跨机房难；每号一次写 | 单机房、要连续整数、QPS 不高（Flickr 2006 起） |
| 多台步长 = 机器数 | 过渡方案 | N 台各设步长 N、起点 0…N−1 | 加减机器要全量重排；美团：「简直是噩梦」 | 机器数固定不变 |
| 号段（一次取 N 个） | 业界通用（主流） | 应用一次 `UPDATE max_id = max_id + step`，在内存里慢慢发 | ID 有空洞；DB 仍是一致性来源 | 中大规模、要 64 位趋势递增（问题 3） |
| 本地生成（snowflake / UUIDv7） | 业界通用（主流） | 进程内算，不碰库 | 强依赖时钟或 128 位（问题 2、4） | 大规模、跨机房 |

**⭐ 最佳实践**：先承认这个方案的真实身份——它不是「多主库复制」，而是 Flickr ticket server 的高可用形态，正确做法是两台独立库、奇偶起点、应用轮询并在失败时换另一台，启动时校验两台的起点确实不同（配错成一样就会重号）。它的适用边界很清楚：单机房、最多两三台、需要连续的 64 位整数、每秒几千个以内。一旦要跨机房、机器数会变、或者 QPS 上万，就按问题 3（号段）或问题 4（本地生成）换掉。本文说的「启动校验起点」是业界通用做法，不是本文发明；「每秒几千个以内」是本文按单机 MySQL 写能力给的假设，不是标准。

**伪代码（最佳实践：两台奇偶库 + 轮询 + 故障切换，应用进程内执行）**：

```text
function alloc_id():                          # 应用进程内执行，每次发一个号
    for db in rotate([ticket_a, ticket_b]):   # 轮询，上次成功的那台放后面
        try:
            return db.query("REPLACE INTO Tickets64 (stub) VALUES ('a');
                             SELECT LAST_INSERT_ID();")   # 一次写 + 一次读
        catch TIMEOUT or CONN_ERROR:          # 失败路径 1：这台挂了，换另一台
            mark_down(db); continue
    raise NO_ID_SERVER                        # 失败路径 2：两台都不通，宁可报错不重号

function startup_check():                     # 启动时执行一次
    a, b = read_offsets(ticket_a), read_offsets(ticket_b)
    if a.increment != 2 or b.increment != 2 or a.offset == b.offset:
        raise CONFIG_ERROR                    # 失败路径 3：起点配成一样 → 会重号，拒绝服务
```

**延伸阅读**：[Flickr：Ticket Servers: Distributed Unique Primary Keys on the Cheap](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/)（两台奇偶、「不复制」的原话）；[美团 Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html)（把这套配置归于 Flickr，并给出扩容为什么是噩梦）。

## 问题 2：图 7-3 UUID——「UUID」不是一种东西，128 位的真实代价书没说

**书中在哪**：p.113「UUID」小节与图 7-3；引用 Wikipedia「after generating 1 billion UUIDs every second for approximately 100 years would the probability of creating a single duplicate reach 50%」[1]；缺点三条：128 位超 64 位需求、不随时间递增、可能非数字。

**问题是什么**：书把 UUID 当成一种东西讲，其实它是一个家族。RFC 9562（2024 年 5 月，废止了 2005 年的 RFC 4122）列了 v1、v4、v5、v6、v7、v8 等版本：v4 是 122 位纯随机，才是书说的「不随时间递增」；v1 自古就是按时间排的（100 纳秒计数 + 网卡 MAC）；v7 是 2024 年标准化的新版本，48 位毫秒时间戳 + 74 位随机，按时间可排，RFC 原话是「Implementations SHOULD utilize UUIDv7 instead of UUIDv1 and UUIDv6 if possible」。所以书的第二条缺点是以偏概全。第二，「IDs could be non-numeric」也不是缺点——UUID 本来就是 128 位数，非数字只是你选择用 36 字符的字符串存它；真正的代价是 128 位 = 16 字节，做 MySQL 主键时每个二级索引都跟着变长，Flickr 2010 年拒绝 GUID 的理由就是「GUIDs are big, and they index badly in MySQL」，书没说。第三，书引的「每秒 10 亿个、约 100 年到 50%」出自 Wikipedia（本机不可达，未核实），本文按 122 位随机独立算了一遍：50% 落在 86 年——量级对，但这是生日界公式算出来的，不是「UUID 保证不重复」。

**图示审查**：图 7-3 四个方框写的是「Web SeLver」（5 倍放大目视，OCR 读作 Sever），是书的拼写错误。更重要的是图缺三样：ID gen 画在 web 服务器内部（这是「进程内库」模式，和 snowflake 原版的独立服务不同），但没画随机数从哪来（RFC 9562 §6.9 要求用 CSPRNG，并提醒进程 fork 后要重新播种，否则子进程会发出重复的随机数）；没标版本（v4 和 v7 的取舍是本题核心）；没画 128 位怎么对外（16 字节还是 36 字符）。

**名词先看懂**：UUID（Universally Unique Identifier，通用唯一标识符）——128 位的标识符，不靠协调就能保证几乎不重。版本 v4 / v1 / v7——随机版 / 时间 + MAC 版 / 毫秒时间 + 随机版。生日界（birthday bound）——N 个可能值里随机取 n 个，至少一次重复的概率 ≈ 1 − e^(−n²/2N)。CSPRNG（Cryptographically Secure Pseudorandom Number Generator，密码学安全伪随机数生成器）——既难预测又不易重复的随机源。聚集索引（clustered index）——InnoDB 按主键顺序存行，每个二级索引行都带一份主键，所以主键越短越好（MySQL 官方页本机 403，此为美团博客转引）。

**可选方案**（三类框架：解决 = 换版本让它有序；绕开 = 存二进制缩短索引；消除 = 放弃 64 位需求或放弃 UUID）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| UUIDv4 | 业界通用（主流） | CSPRNG 取 122 位随机 | 无序、128 位、做 InnoDB 主键索引大 | 不需要顺序的内部标识、请求 ID |
| UUIDv7 | 业界通用（主流） | 48 位毫秒 + 74 位随机，可选同毫秒计数器保证单调 | 128 位；依赖时钟但回拨也唯一（只影响顺序） | 新系统默认（RFC SHOULD；PostgreSQL 18 内置 uuidv7()） |
| UUIDv1 / v6 | 过渡方案 | 100 ns 时间戳 + MAC 节点 | 泄露 MAC（RFC 9562 §1 列为隐私问题）；RFC 建议迁 v7 | 遗留系统 |
| 截断 / 压缩 UUID 到 64 位 | 不推荐 | 取前 64 位或哈希 | 随机位减半，碰撞概率从 2^−122 升到 2^−62 | — |
| 放弃 UUID 用 64 位 snowflake | 业界通用（主流） | 见问题 4 | 需要分配 worker ID、依赖时钟 | 64 位是硬要求（问题 4） |

**⭐ 最佳实践**：先问「64 位是不是硬要求」。如果不是——新系统默认 UUIDv7：它有 v4 的无协调、无 worker ID 分配，又有按时间排序，RFC 9562 明确推荐，PostgreSQL 18 已经内置 `uuidv7()`；存库用 16 字节二进制而不是 36 字符字符串。如果 64 位是硬要求（比如主键列已经是 BIGINT、或要和外部系统的 64 位 ID 对齐），UUID 整个家族都不满足，直接进问题 4。本书出版时（2020 年）v7 还是草案；今天面试再答「UUID 无序」就过时了。本文说的「新系统默认 v7」来自 RFC 的 SHOULD；PostgreSQL 内置函数这件事是文档事实；具体的存储格式是工程选择，不是标准。

**伪代码（最佳实践：UUIDv7 生成，进程内库，含同毫秒计数器溢出与随机源失败）**：

```text
function uuidv7():                              # 进程内执行，无协调
    ms = unix_millis()                          # 48 位毫秒时间戳
    if ms < last_ms:                            # 失败路径 1：时钟回拨——v7 仍唯一，只失去单调
        counter = 0                             #   不拒绝发号，只把计数器归零
    elif ms == last_ms:
        counter += 1                            # 同毫秒用 12 位计数器保证单调
        if counter >= 2^12:                     # 失败路径 2：同毫秒超过 4096 个
            ms = wait_next_ms(last_ms)          #   RFC 9562 §6.2：冻结计数器等时间前进
            counter = 0
    else:
        counter = secure_rand(12)               # 新毫秒：计数器从随机起点开始（RFC 可选项）
    rand62 = csprng(62)                         # RFC 9562 §6.9：必须用 CSPRNG
    if rand62 is unavailable: raise NO_ENTROPY  # 失败路径 3：没有安全随机源就报错，别用弱随机
    last_ms = ms
    return (ms << 80) | (0b0111 << 76) | (counter << 64) | (0b10 << 62) | rand62
```

**延伸阅读**：[RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.txt)（§5.7 v7 布局、§6.2 计数器溢出、§6.9 CSPRNG、§1 MAC 隐私）；[PostgreSQL 18 UUID 函数](https://www.postgresql.org/docs/18/functions-uuid.html)（内置 uuidv7()）；[Flickr ticket server](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/)（「GUIDs are big, and they index badly in MySQL」）。

## 问题 3：图 7-4 ticket server——SPOF 的真假，以及「每个号写一次库」怎么少写

**书中在哪**：p.113「Ticket server」小节与图 7-4（书把 Flickr 拼成「Flicker」）；优点：数值 ID、易实现、适合中小规模；缺点：「Single point of failure … To avoid a single point of failure, we can set up multiple ticket servers. However, this will introduce new challenges such as data synchronization.」

**问题是什么**：书对 ticket server 的描述有一半是错的。原始来源 Flickr 的文章里，ticket server 从一开始就是**两台**，用奇偶起点切分 ID 空间、不做复制（原文：「replicating between the boxes would be problematic」）——也就是书的「多台要数据同步」这个挑战，Flickr 在 2006 年就用问题 1 的办法绕开了，根本不存在。书把两台画成一台，再把两台的解法当成另一个方案的缺点，这是对原始来源的误读。第二个问题书没提：ticket server 每发一个号要写一次库再读一次（REPLACE INTO + LAST_INSERT_ID），书的「10,000 个/秒」就是 10,000 次写/秒打在一台 MySQL 上，Flickr 2010 年的量级只是「60+ photos a second」。第三个问题是 DB 挂了怎么办：按书的架构，库一停全站发不出 ID；美团把这点列为「致命问题」，并用号段模式解决——一次从库里取 1000 个号放内存慢慢发，库里只存「发到哪了」，DB 压力降到 1/1000，DB 挂了内存里的号段还能撑一会儿。

**图示审查**：图 7-4 四个 Web Server 各一条线汇到 Ticket Server，连线**没有箭头**（看不出谁调谁、是拉还是推），方框里没有数据库圆柱图标，没写一行 SQL，没画库挂了的分支。书正文说「use a centralized auto_increment feature in a single database server」，和图一致、和 Flickr 不一致——按原始来源统一口径：两台、奇偶、不复制。

**名词先看懂**：REPLACE INTO——MySQL 的非标准写法，主键或唯一键冲突时先删旧行再插新行；Flickr 用它让一行表的自增列每次加一。号段（segment）——应用一次从 DB 领一段连续 ID（如 1000 个）缓存到内存慢慢发；PostgreSQL 的 `CREATE SEQUENCE … CACHE` 是同一思路。双 buffer——Leaf-segment 在当前号段用到 10% 时就异步去 DB 预取下一段，用完无缝切换，避免「用完了才去取」的尾延迟。趋势递增——整体随时间变大，但多台机器之间会乱序、有空洞。

**可选方案**（三类框架：解决 = 给 ticket server 加主从；绕开 = 一次取一段、少碰库；消除 = 不依赖库）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 单台 ticket server | 过渡方案 | REPLACE INTO + LAST_INSERT_ID() | SPOF；每号一次写 | 原型、内部工具 |
| 两台奇偶（问题 1） | 业界通用（特定场景） | 两台独立、奇偶起点、轮询 | 仍每号一次写；最多两三台 | Flickr 2006–2010 |
| 号段 + 双 buffer（Leaf-segment） | 业界通用（主流） | `UPDATE max_id = max_id + step` 一次领 step 个，用到 10% 异步预取 | ID 有空洞、可推算业务量；DB 仍是一致性来源 | 美团金融 / 外卖 / 酒店；要 64 位趋势递增 |
| 数据库序列 CACHE | 业界通用（特定场景） | PostgreSQL `CACHE n` 每会话预分配 n 个 | 多会话并发时序号乱序（官方文档明说） | 单库内部 |
| 本地生成 | 业界通用（主流） | snowflake / UUIDv7 | 问题 4 / 5 的时钟与 worker ID | DB 挂了也不能停发号 |

**⭐ 最佳实践**：要 64 位、要趋势递增、又不想碰时钟——用号段 + 双 buffer。步长按美团的经验公式「高峰期 QPS × 600」（即 10 分钟的量）：书的 10,000 个/秒对应步长 600 万，DB 挂了还能发 10–20 分钟；这是本文按书的需求套美团公式的假设，不是标准。号段模式的两个固有代价要主动说：ID 有空洞（进程重启丢一段），以及 ID 可推算业务量（美团自己因此另做了 snowflake 模式给订单用）。DB 本身用一主两从半同步，但要承认极端情况下主从切换仍可能重号——这正是问题 8 的入口。

**伪代码（最佳实践：号段 + 双 buffer，应用进程内执行，含 DB 挂了和号段耗尽）**：

```text
state: cur = {min, max, next}, next = null, step = 6000000    # step = 高峰 QPS × 600（假设）
function alloc_id():                               # 进程内执行，几乎不碰 DB
    if cur.next > cur.max:                         # 当前段用完
        if next == null: raise SEGMENT_EXHAUSTED  # 失败路径 1：下一段没准备好 → 报错不重号
        cur, next = next, null                     # 切换到预取好的下一段
    if next == null and cur.next > cur.min + (cur.max - cur.min) * 0.1:
        async prefetch()                           # 用到 10% 就异步预取（双 buffer）
    return cur.next++                              # 内存里加一，O(1)

function prefetch():                               # 另一个线程执行
    try:
        row = db.query("UPDATE leaf_alloc SET max_id = max_id + step WHERE biz_tag = ?
                       SELECT max_id, step FROM leaf_alloc WHERE biz_tag = ?")
        next = {min: row.max_id - row.step + 1, max: row.max_id}   # DB 已先推进 max_id
    catch DB_DOWN:                                 # 失败路径 2：DB 挂了，用剩余号段撑着
        schedule_retry(backoff); return
```

**延伸阅读**：[Flickr ticket server](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/)（原始做法、60 张/秒的量级）；[美团 Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html)（号段、双 buffer、600 倍步长、DB 宕机容灾）；[PostgreSQL CREATE SEQUENCE](https://www.postgresql.org/docs/current/sql-createsequence.html)（CACHE 预分配与「不保证 gapless」）。

## 问题 4：图 7-5 / 7-6 位布局——参数怎么定、溢出怎么办、机器号谁分配

**书中在哪**：p.114「Twitter snowflake approach」与图 7-5；p.115 图 7-6（与 7-5 相同）、Datacenter ID / machine ID「chosen at the startup time … require careful review」、Timestamp 小节（2^41 − 1 ms ≈ 69 年）、Sequence number 小节（2^12 = 4096，「maximum of 4096 new IDs per millisecond」）；p.115 wrap-up「Section length tuning」。

**问题是什么**：书把 snowflake 的位布局画对了（1 + 41 + 5 + 5 + 12 = 64，与 Twitter 2010 年的 Scala 源码一致），但三件事没讲。第一，**参数怎么定**：wrap-up 只说「少序列位、多时间位适合低并发长期应用」，没给换算方法。三个位宽各管一件事——序列位 = 单机每毫秒上限（4096），时间位 × 精度 = 寿命（41 位毫秒 = 69 年；Sonyflake 用 39 位 10 毫秒，174 年但单实例只有 256 个/10 毫秒），机房位 + 机器位 = 节点上限（1024）。按书的 10,000 个/秒反推，单机上限是需求的 409 倍，默认布局够用，要改的只有「节点 > 1024」或「寿命 > 69 年」。第二，**溢出怎么办**：书说「理论上限 4096」就停了。Twitter 源码在序列归零时自旋等到下一毫秒（`tilNextMillis`）——批量导入 10,000 行会在同一毫秒要 10,000 个号，结果是多等 3 毫秒而不是失败。第三，**机器号谁分配**：书说「启动时选好、改了会冲突、要小心评审」——不是方案。Twitter 原版靠配置传入、启动时校验范围（源码第 41–49 行）；美团 Leaf 用 ZooKeeper 持久顺序节点分配、本机文件缓存。书的「sign bit 留作未来用」是误读：它恒为 0 只是因为有符号 64 位整数置 1 会变负数。

**图示审查**：图 7-6 与 7-5 逐像素差分只在标题数字（bbox 496–512 × 128–150），正文声明「relisted」，不算缺陷；但深入设计阶段复用同一张图，溢出、回拨、分配三件事都没画。图 7-5 没写纪元，没画「在哪运行」。

**名词先看懂**：自定义纪元（custom epoch）——时间戳从哪一刻数起；Twitter 用 1288834974657（2010-11-04），41 位到 2080 年用完；换纪元后存量 ID 的解码口径就变了。worker ID / datacenter ID——10 位节点号，全局不能重。k-sorted——Twitter 的原始承诺「(Roughly) Time Ordered … promising 1s」，跨机器同毫秒不保证先后，书的需求「ordered by date」说强了。位域拼接（bit packing）——按位宽移位后「或」成一个整数；书叫 divide and conquer 是误用。

**可选方案**（三类框架：解决 = 按需求重算位宽；绕开 = 用现成变体；消除 = 不用时间位）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| Twitter 布局 1+41+5+5+12 | 业界通用（主流） | 进程内库或独立服务，纪元自定 | 节点 ≤ 1024、寿命 69 年、单机 4096/ms | 绝大多数 64 位场景（Twitter、美团 Leaf-snowflake） |
| Sonyflake 39（10 ms）+8+16 | 业界通用（特定场景） | 时间精度放粗到 10 ms，机器位 16 | 单实例 256/10 ms ≈ 2.56 万/秒；寿命 174 年 | 节点很多、并发低、要长寿（Sony） |
| 调时间精度 / 纪元 | 业界通用（特定场景） | 纪元设成上线日、毫秒改秒或 10 ms | 存量 ID 解码口径变；秒级精度同秒冲突更多 | 寿命敏感 |
| 协调服务分配 worker ID | 业界通用（主流） | ZooKeeper 持久顺序节点（Leaf 做法），或由部署系统按实例序号下发 | 多一个依赖；Leaf 做了本机缓存弱依赖 | 节点会动态伸缩 |
| 静态配置不校验 | 不推荐 | 人工配 workerId | 两台配成一样就重号，书说「careful review」不算方案 | — |

**⭐ 最佳实践**：默认用 Twitter 布局，纪元设成自己的上线日期（别照抄 2010 年的 Twitter 纪元）。位宽按三个问题反推：节点超过 1024 加机器位、寿命超过 69 年把毫秒放粗成 10 毫秒（Sonyflake 的取舍）、单机每毫秒超过 4096 加序列位。换算方法三者并列——理论公式「位宽 = ⌈log₂ 上限⌉」；实验值 Leaf 的「序列随机起点 0–99」和 Sonyflake 的「10 ms 单位」；运维自检监控序列溢出次数和各节点 ID 解码时间与本机时间的偏差。运行形态选**进程内库**：snowflake 只做移位和或运算，放在 web 进程里零网络开销，也不会被发号服务拖累（Twitter 原版是 Thrift 服务）。worker ID 由部署系统或 ZooKeeper 分配，**启动时校验范围并在本机缓存**；序列溢出时等下一毫秒而不是报错。「纪元设成上线日」「库模式优先」是本文的工程判断，不是标准。

**伪代码（最佳实践：snowflake 生成，进程内库，含启动校验、溢出等待、回拨拒绝）**：

```text
function init(worker_id, dc_id):                     # 启动时执行一次
    if worker_id > 31 or dc_id > 31: raise CONFIG_ERROR   # 失败路径 1：位宽放不下，拒绝启动
    if worker_id in used_by_other_live_process: raise DUPLICATE_WORKER   # 失败路径 2：机器号重复
    last_ts = -1; seq = 0

function next_id():                                  # 进程内、单锁
    ts = now_millis()                                # 墙上时钟（CLOCK_REALTIME）
    if ts < last_ts:                                 # 失败路径 3：时钟回拨，交给问题 5
        raise CLOCK_MOVED_BACKWARDS(last_ts - ts)    #   Twitter 原版：拒绝发号
    if ts == last_ts:
        seq = (seq + 1) & 0xFFF                      # 同毫秒：序列加一
        if seq == 0:                                 # 失败路径 4：4096 个用完
            while now_millis() <= last_ts: pass     #   自旋等下一毫秒（tilNextMillis）
            ts = now_millis()
    else:
        seq = random_below(100)                      # 新毫秒：随机起点，ID 不可推算（Leaf 做法）
    last_ts = ts
    return ((ts - EPOCH) << 22) | (dc_id << 17) | (worker_id << 12) | seq   # 位域拼接
```

**延伸阅读**：[IdWorker.scala（snowflake-2010 tag）](https://raw.githubusercontent.com/twitter-archive/snowflake/snowflake-2010/src/main/scala/com/twitter/service/snowflake/IdWorker.scala)（第 41–49 行校验、74–79 行回拨、81–88 行溢出、91–94 行拼接）；[snowflake-2010 README](https://raw.githubusercontent.com/twitter-archive/snowflake/snowflake-2010/README.mkd)（「(Roughly) Time Ordered」「minimum 10k ids per second per process」）；[Sonyflake README](https://raw.githubusercontent.com/sony/sonyflake/master/README.md)（39/8/16 的取舍与可配位宽）。

## 问题 5：图 7-7 与 wrap-up 的「时钟同步」——回拨时谁来兜底

**书中在哪**：p.115 图 7-7（二进制 → UTC 的换算）；p.115 wrap-up 第一条：「This assumption might not be true when a server is running on multiple cores … Solutions to clock synchronization are out of the scope of this book … Network Time Protocol is the most popular solution」。

**问题是什么**：这是本章最大的未解问题，书用「超出范围」跳过了。先把问题说准：书说「多核时假设可能不成立」说偏了——Linux 的墙上时钟 `CLOCK_REALTIME` 是**系统级**的（man7：「A settable system-wide clock」），不是每核一个；真正的风险是**时钟往回跳**：NTP 偏差超过 125 毫秒直接跳钟（RFC 5905 §12，可能向后）、闰秒、VM 暂停恢复、手动改时间。回拨对 snowflake 是致命的：时间退回上一毫秒，序列号从 0 重数，就会发出和刚才一样的 ID。Twitter 2010 年源码的处理是：记住上次发号时间，发现现在更早就抛异常拒绝发号（「Clock moved backwards.  Refusing to generate id for %d milliseconds」），README 还建议「run in a mode where ntp won't move the clock backwards」。美团 Leaf 更细：启动时拿本机时间和 ZooKeeper 记录的上次时间、其他节点的平均时间比，偏差大就拒绝启动并报警；运行中每 3 秒上报；回拨不超过 5 毫秒等两倍时间再试，超过就报错——2017 年闰秒那次靠这套策略没出事。第二个问题是书完全没提的：**调用方怎么办**——发号器拒绝发号，等价于业务进程的一个依赖挂了，调用方要有超时、换节点或降级的预案。

**图示审查**：图 7-7 的每个数字都独立复算一致：41 位二进制 = 297616116568，加纪元 = 1586451091225 毫秒 = 2020-04-09 16:51:31.225 UTC（Python 与 macOS `date -u` 双路）。但它只画「二进制 → 时间」这条正常路径，没有画反方向「时间退回去」时发号器该怎么办——这正是 wrap-up 承认没讲的那个问题。

**名词先看懂**：时钟回拨（clock rollback）——系统时钟往回跳，墙上时间比上次发号还早。NTP 的 step 与 ADJ——RFC 5905 规定偏差超过步进阈值 125 毫秒就直接跳钟，小于就慢慢微调；跳钟是回拨的主要来源。时钟偏移（clock skew）与闰秒涂抹（leap smearing）——第四章已收录；偏移是机器之间「现在」不一致，回拨是同一台机器时间倒退，不是一回事。

**可选方案**（三类框架：解决 = 检测回拨并处理；绕开 = 让 NTP 别跳钟；消除 = 不依赖时钟）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 检测到回拨就拒绝（Twitter） | 业界通用（主流） | 记上次发号时间，回拨抛异常 | 发号器在这段时间不可用 | 所有 snowflake 实现的基础 |
| 小回拨等待、大回拨报错（Leaf） | 业界通用（主流） | ≤5 ms 等两倍时间再试；否则报错并报警 | 阈值是经验值；等待占用调用方 | 美团 Leaf-snowflake |
| 启动比对 + 定期上报（Leaf） | 业界通用（特定场景） | 和 ZooKeeper 记录、其他节点平均时间比，偏差大不启动 | 多一个 ZooKeeper 依赖 | 节点可动态伸缩 |
| NTP 只微调不跳钟 + 闰秒涂抹 | 业界通用（主流） | 配 NTP 为只微调；用 AWS Time Sync 等涂抹源 | 大偏差要人工介入；具体 ntpd 配置名本机未核实 | 所有依赖时钟的服务 |
| 借用未来时间 | 过渡方案 | 回拨时把时间戳记为 last_ts + 1 继续发 | 提前消耗寿命；ID 时间不再可信 | 不能停发的场景 |
| 不依赖时钟 | 业界通用（特定场景） | UUIDv4 / 号段 | 放弃有序或增加 DB 依赖 | 时钟不可信的环境 |

**⭐ 最佳实践**：分三层。第一层在发号器：记上次发号时间，回拨就拒绝，小回拨（几毫秒）等一等再试，大回拨报错并报警——别借未来时间。第二层在运维：NTP 配成只微调不跳钟（Twitter README 原话「run in a mode where ntp won't move the clock backwards」），云上用带闰秒涂抹的时间源；启动时把本机时间和协调服务记录的时间比一次。第三层在调用方（这是书完全没提的韧性落点）：发号是本地库调用时，异常直接抛给业务，由业务的错误处理决定重试还是失败；发号是独立服务时，调用方设超时、换一个节点重试一次——换节点是安全的，因为每个节点的 worker ID 不同，不会重号；如果 ID 不受 64 位约束（比如只是追踪 ID），降级到 UUIDv4。「≤5 ms」是美团经验值；三层划分是本文的归纳，不是标准。

**伪代码（最佳实践：调用方对发号失败的分层处理，业务进程内执行）**：

```text
function get_id(key_type):                          # 业务进程内执行
    try:
        return local_snowflake.next_id(timeout = 50ms)   # 优先进程内库，零网络
    catch CLOCK_MOVED_BACKWARDS as e:
        if e.offset_ms <= 5:                        # 小回拨：等两倍时间再试一次（Leaf 阈值）
            sleep(e.offset_ms * 2)
            try: return local_snowflake.next_id()
            except CLOCK_MOVED_BACKWARDS: pass      # 还是回拨，往下走
    except TIMEOUT or CONN_ERROR: pass              # 库不可用或服务超时，往下走
    try:
        return remote_id_service.any_other_node(timeout = 100ms)   # 换节点：worker ID 不同，不会重号
    except ALL_NODES_FAILED:                        # 失败路径 1：所有发号器都不可用
        if key_type == NON_KEY:                     #   追踪 ID / 请求 ID 这类不受 64 位约束
            return uuidv4()                         #   降级为 UUIDv4（无序，但唯一）
        raise NO_ID_AVAILABLE                       # 失败路径 2：主键类 ID 宁可报错，不发可能重号的值
```

**延伸阅读**：[RFC 5905 §12 / §15](https://www.rfc-editor.org/rfc/rfc5905.txt)（125 ms 步进阈值、1000 s panic 阈值、认证不等于时间正确）；[man7 clock_gettime(2)](https://man7.org/linux/man-pages/man2/clock_gettime.2.html)（CLOCK_REALTIME 是 system-wide、受跳钟影响）；[美团 Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html)（启动比对、3 秒上报、5 ms 阈值、2017 闰秒事件）；[AWS Time Sync](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/set-time.html)（闰秒涂抹）。

## 问题 6：全书性缺失——安全：可枚举的 ID、丢精度的 JSON、没画的随机源

**书中在哪**：图 7-1（列名 user_id 的 5 个顺序 ID）、图 7-3（没画随机源的 ID gen）、p.113 UUID 缺点、p.115 wrap-up（没有任何安全条目）。

**问题是什么**：本章的安全缺失有三个特有形态。第一，**可枚举**：图 7-1 直接把 `user_id` 列和五个按时间递增的 19 位 ID 亮出来——这就是「把内部主键放 URL 里」的教坏习惯。顺序 ID 让人能遍历用户、按 ID 差值估算业务量，美团把这一点列为和「单调递增」互斥的第四需求：「竞对在两天中午12点分别下单，通过订单id号相减就能大致计算出公司一天的订单量」。第二，**JS 精度丢失**：书要求 64 位 ID，图 7-1 的 ID 约 1.2 × 10^18，是 JS 安全整数上限 9007199254740991（2^53 − 1）的 136 倍；经 JSON 以数字形式送到浏览器会被取整，MDN 的例子是 `Number.MAX_SAFE_INTEGER + 1 === Number.MAX_SAFE_INTEGER + 2` 为 true；RFC 8259 §6 明说超出 binary64 范围的整数有互操作问题。全书没有一处提醒。第三，**随机源**：图 7-3 把 ID gen 画成一个框，但 UUID v4 / v7 和 Leaf 的随机序列起点都依赖随机数生成器；RFC 9562 §6.9 要求用 CSPRNG，并特别提醒进程 fork 后要重新播种——两个子进程带着相同的随机状态启动，就会发出重复的「随机」ID。另有两处术语层面的安全点：书说「UUID 可能非数字」，却没提 v1 会把网卡 MAC 写进 ID（RFC 9562 把它列为隐私问题）；书说「NTP 是最流行的方案」，却没提 RFC 5905 §15 的前提——客户端只有到主服务器的路径都经过认证才能声称时间可信，而且「authentication … does not necessarily imply the time is correct」，时钟被推回就是问题 5 的回拨。

**图示审查**：图 7-1 的五个 ID 用 Twitter 纪元解码都是 snowflake 布局（2020-02-11 到 2020-04-08，一个解码到 2022-09-08，是否真实推文 ID 属推断）——意味着这些 ID 不仅能数出来，还能反解出生成时间；图没有任何「这是内部 ID」的标注。图 7-3 没有随机源、没有对外接口、没有序列化格式。

**名词先看懂**：可枚举 ID（enumerable ID）——按顺序发出的 ID，能被遍历、能推算业务量。CSPRNG——密码学安全伪随机数生成器，难预测且不易重复；「播种」（seed）是给它一个起始状态，fork 后状态相同就要重播。MAC 地址——网卡硬件地址，UUIDv1 把它写进节点字段，RFC 9562：「Exposed MAC addresses can be used as an attack surface」。JSON 大数失真——JS 的 Number 是 64 位双精度浮点，只有 53 位整数精度。

**可选方案**（三类框架：解决 = 把 ID 变得不可预测；绕开 = 对外另发一套 ID；消除 = 不暴露 ID）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 对外另发不透明 ID | 业界通用（主流） | 内部主键照旧，API / URL 用随机 public_id（UUIDv4 / ULID）并建映射 | 多一列、多一次查找 | 任何把 ID 暴露给终端用户的系统 |
| JSON 里 ID 用字符串 | 业界通用（主流） | 序列化层把 64 位 ID 转成字符串 | 客户端要按字符串处理 | 所有 64 位 ID 过 JSON |
| 序列随机起点 / 随机位 | 业界通用（特定场景） | Leaf 每毫秒序列从 0–99 随机起步；v7 随机位 | 只增加不可预测性，时间戳仍可解 | 要保留 snowflake 布局又要难猜 |
| 加密 / 混淆 ID | 过渡方案 | 对外用加密后的 ID | 密钥管理、长度变化 | 需要可逆时 |
| 直接暴露顺序 ID | 不推荐 | user_id 放 URL | 可枚举、可估算业务量、可反解时间 | — |

**⭐ 最佳实践**：三件事分开做。对外接口不暴露内部顺序 ID，另发一个随机的不透明 ID 并存映射——这是消除类，比加密混淆简单；内部主键该是 snowflake 还是 snowflake。64 位 ID 过 JSON 时一律序列化为字符串（RFC 8259 的 53 位互操作线），在序列化层统一做，别让每个接口自己决定。随机源用操作系统提供的 CSPRNG，框架在 fork 后重新播种（Go / Java 的运行时默认这么做，自己写原生代码时要确认）。「另发 public_id」和「字符串序列化」是业界通用做法；本文没有抓到某个厂商的公开文档把它写成规范，面试里说清原理即可。

**伪代码（最佳实践：序列化层的 ID 保护，应用进程内执行）**：

```text
function to_json(obj):                              # API 序列化层统一处理
    out = {}
    for field in obj:
        if field.type is ID64:                      # 规则 1：64 位 ID 永远输出字符串
            out[field] = string(obj[field])         #   避免 JS 把 1.2e18 取整
        elif field is "internal_id":                # 规则 2：内部顺序 ID 不出 API
            continue
        else:
            out[field] = obj[field]
    try:
        out["public_id"] = lookup_public_id(obj.id) # 规则 3：对外用随机 ID
    except MAPPING_MISSING:                         # 失败路径：没映射就报错，别回退到裸 ID
        raise API_SERIALIZE_ERROR("no public id for object")
    return out

function create_object(...):                       # 写入时同时生成映射
    internal = snowflake.next_id()                  # 内部主键：顺序、可反解时间
    public = uuidv4_from_csprng()                   # 对外 ID：CSPRNG；fork 后已重播种
    db.insert(internal, public, ...)                # 两列一起写，映射不缺
```

**延伸阅读**：[RFC 9562 §1 / §6.9](https://www.rfc-editor.org/rfc/rfc9562.txt)（MAC 隐私、CSPRNG 与 fork 重播种）；[RFC 8259 §6](https://www.rfc-editor.org/rfc/rfc8259.txt)（「numbers … in the range [-(2^53)+1, (2^53)-1] are interoperable」）；[MDN Number.MAX_SAFE_INTEGER](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER)（53 位精度）；[美团 Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html)（「信息安全」需求与订单量泄露）。

## 问题 7：全书性缺失——选型方法论：六个方案怎么选

**书中在哪**：p.110–115 Step 2 的四个方案清单 + p.115 Step 4「We settle on snowflake as it supports all our use cases」；书没有解释「怎么选」，只解释了「选了什么」。

**问题是什么**：书给清单不给决策树。读者背完会以为「snowflake 最好」，但 snowflake 只是「64 位 + 有序 + 高 QPS」这个格子的答案。要建决策树，先把需求拆成书没分的四类——美团的文章分得最清楚：① 全局唯一；② 趋势递增（InnoDB 聚集索引要有序主键，写入快）；③ 单调递增（下一个一定比上一个大，事务版本号、增量消息这类）；④ 信息安全（不可推算业务量）。而且 ③ 和 ④ 互斥：严格单调的 ID 一定能数出业务量。再补一个书和美团都没强调的维度——**无空洞**（gapless，连续不跳号）：PostgreSQL 文档明说序列「cannot be used if "gapless" assignment of sequence numbers is needed」，因为事务回滚不退还序号；snowflake 重启、号段丢弃也留空洞——发票号这类需求只能单独用加锁计数器。有了这五个维度，六个方案各就各位：UUIDv4 只满足 ①；UUIDv7 / ULID 满足 ①②④（128 位）；snowflake 类满足 ①②、128 位换成 64 位的代价是时钟依赖和 worker ID；号段满足 ①②、无时钟依赖但 DB 依赖；单机 DB 序列满足 ①②③、无 HA；加锁计数器满足 ①②③无空洞、最慢。还要回答「谁在用、谁换了」：Twitter 2010 年发布 snowflake（Thrift 服务），仓库 master 现在只剩退役声明，但推文 ID 至今是同一布局（图 7-1 样例解码为 2020–2022 年，属推断）；Flickr 的两台奇偶 ticket server 被美团评为扩容噩梦后改成号段；RFC 4122 的 v1 被 RFC 9562 判为遗留、推荐 v7；MongoDB 的 ObjectId 是 96 位的第三条路（4 字节秒 + 5 字节进程随机 + 3 字节计数，不用分配机器号）。

**图示审查**：书没有选型图——四张方案图（7-2 / 7-3 / 7-4 / 7-5）并列出现，没有一张图标明「各自满足哪条需求、代价是什么」。图 7-1 在讨论方案之前就把 snowflake 格式的样例亮出来，等于先给答案再讲理由。

**名词先看懂**：趋势递增 vs 单调递增 vs 无空洞——整体随时间变大但可乱序 / 下一个一定更大 / 连续不跳号。决策树——按需求逐层筛选方案的流程，每一层是一个问题。聚集索引（clustered index）——InnoDB 按主键物理顺序存行，随机主键会造成页分裂，有序主键写入快。ULID（Universally Unique Lexicographically Sortable Identifier）——128 位 = 48 位毫秒 + 80 位随机，26 字符 Base32，字符串字典序即时间序。

**可选方案**（三类框架：解决 = 按需求选；绕开 = 组合两个方案各取所长；消除 = 改需求）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 需求五维决策树 | 业界通用（主流） | 唯一 → 64 位? → 有序? → 单调? → 无空洞? → 不可预测? | 要先问清需求 | 所有系统 |
| 内部 snowflake + 对外 UUID | 业界通用（主流） | 各取所长：内部有序 64 位，对外不可预测 | 两列映射 | 用户可见对象（问题 6） |
| 号段 + snowflake 双模式 | 业界通用（特定场景） | Leaf 同时提供，按业务线选 | 运维两套 | 订单要不可预测、日志可推算 |
| 放弃 64 位需求 | 过渡方案 | 改主键列为 128 位 | 存储与索引变大 | 128 位可接受时 → UUIDv7 |
| 不问需求默认 snowflake | 不推荐 | 一套打天下 | 时钟依赖、worker ID 分配对不需要有序的系统是白担的 | — |

**⭐ 最佳实践**：面试里先画决策树再选方案。第一问「64 位是不是硬要求」——不是就 UUIDv7（RFC SHOULD，PostgreSQL 18 内置），到此为止，不用碰时钟和 worker ID。第二问「要不要按时间排」——要且 64 位，snowflake 类进程内库（问题 4）；要但不依赖时钟，号段（问题 3）。第三问「要不要严格单调 / 无空洞」——事务版本号、发票号这类才需要，用 DB 序列或加锁计数器并接受 DB 依赖和空洞取舍。第四问「要不要不可预测」——和单调互斥，用双 ID（问题 6）。本文的决策树是对美团四需求 + PostgreSQL gapless 说明的归纳，不是标准；各家面试官的问法不同，但「先问需求再选方案」的顺序是通用的。

**伪代码（最佳实践：需求五维决策树，架构澄清阶段执行）**：

```text
function choose_id_scheme(req):                     # req：澄清阶段问出来的需求
    if not req.unique: raise CLARIFY("唯一性没有商量余地")   # 失败路径 1：需求没问清就别往下
    if req.gapless:                                 # 发票号类：连续不跳号
        return DB_COUNTER_WITH_LOCK                 #   接受 DB 依赖、最慢、单机
    if not req.must_64bit:
        if req.time_ordered: return UUIDV7          # RFC 9562 SHOULD；PostgreSQL 18 内置
        return UUIDV4                               # 只要唯一
    if req.strictly_monotonic:                      # 下一个一定大于上一个
        if req.small_scale: return DB_SEQUENCE      # 单库可以；全局 + 大规模做不到
        raise NEEDS_CONFLICT("64 位 + 全局严格单调 + 大规模：需求冲突，回去澄清")   # 失败路径 2
    if req.time_ordered:
        if req.no_clock_dependency: return SEGMENT_WITH_DOUBLE_BUFFER   # 问题 3
        return SNOWFLAKE_IN_PROCESS_LIBRARY                             # 问题 4 / 5
    raise NEEDS_CONFIRM("64 位 + 只要唯一：只能截断随机数，碰撞升到 2^-62，需显式确认")   # 失败路径 3
```

**延伸阅读**：[美团 Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html)（四需求及 ③④ 互斥、号段与 snowflake 双模式）；[RFC 9562 §5.7](https://www.rfc-editor.org/rfc/rfc9562.txt)（v7 推荐）；[PostgreSQL CREATE SEQUENCE](https://www.postgresql.org/docs/current/sql-createsequence.html)（gapless 的代价）；[MongoDB ObjectId](https://www.mongodb.com/docs/manual/reference/method/ObjectId/)（96 位方案）。

## 问题 8：全书性缺失——备份与恢复：发号器的状态恢复 = 重号

**书中在哪**：图 7-4（ticket server）、p.113「data synchronization」一句、p.115「High availability」一句；全书没有「备份 / 恢复」字样。

**问题是什么**：发号器是全书少有的「有状态」组件，而它的状态恰恰不能往回恢复。分三种形态看。**数据库发号**（ticket server / 号段）：状态就是计数器 `max_id`。如果运维从昨晚的备份恢复发号库，计数器回到昨晚——但昨晚到现在发出去的 ID 已经存在用户表、消息队列、甚至对外 URL 里，接下来发的号会撞上它们。PostgreSQL 文档从反面说明了这件事：序列「never rolled back」是为了不留空洞，但也意味着**序列值只能向前**；美团博客提到「主从切换时的不一致可能会导致重复发号」，是同一个问题的主从版本。**号段模式**更隐蔽：应用内存里可能还攥着一段已从 DB 领走但没发完的号，DB 从备份恢复后 `max_id` 倒退，新领的段会和内存里的段重叠。**snowflake** 看似无状态——时间戳来自时钟、序列来自内存——但它有两样隐性状态：worker ID（Leaf 用 ZooKeeper 持久顺序节点分配并缓存在本机文件；如果 ZooKeeper 从备份恢复而旧节点还活着，新节点可能拿到同一个 worker ID，两台同时发号就是重号）和「上次发号时间」（只在内存，重启后丢失，所以启动时 Leaf 要和 ZooKeeper 里记录的时间比一次）。书对 HA 只说了一句「must be highly available」，没有碰这层。

**图示审查**：图 7-4 的 Ticket Server 是一个没有状态的方框——看不出里面有计数器、更看不出「计数器不能回退」；图 7-5 的位布局没画 worker ID 的来源，所以「ZooKeeper 恢复 → 机器号重分配」这条失败路径在图上无处安放。

**名词先看懂**：RPO / RTO（第一章已收录）——最多能丢多少数据 / 多久恢复；对发号器来说 RPO 不是「丢」而是「重」。max_id——号段表里「已经分配到哪个号」的计数器，只能向前推。持久顺序节点——ZooKeeper 里创建时自动编号、不会随会话消失的节点，Leaf 用它保证同一台机器重启后拿回同一个 worker ID。脑裂——两个进程都以为自己是某个 worker ID 的唯一持有者。

**可选方案**（三类框架：解决 = 恢复时把计数器推到安全位置；绕开 = 不用可恢复的状态；消除 = 状态由时间派生）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 恢复后向前推 + 校验 | 业界通用（主流） | 恢复发号库前，把 max_id 推到「备份时间 + 最大可能发出量」之上；恢复后先核对业务库最大 ID | 要知道备份期间的最大发号速率 | 所有 DB 发号 / 号段 |
| 发号库不恢复、只重建 | 业界通用（特定场景） | 发号库丢了就从业务库 MAX(id) + 余量重建 | 要扫业务表 | 发号库和业务库分开的架构 |
| worker ID 用持久节点 + 本机缓存 | 业界通用（主流） | Leaf：持久顺序节点、本机文件、启动比对上次发号时间 | 依赖 ZooKeeper 的恢复也要向前 | snowflake 类 |
| 状态由时钟派生 | 业界通用（主流） | snowflake 不存计数器，重启后时间自然向前 | 回拨例外（问题 5） | snowflake 类 |
| 直接恢复旧快照 | 不推荐 | 计数器倒退 | 重号；ID 已对外发出无法收回 | — |

**⭐ 最佳实践**：把发号器的状态当成「只能向前、不能回退」的日志来对待。恢复 DB 发号 / 号段库时，先算「备份时刻到现在最多可能发了多少号」（备份间隔 × 峰值 QPS × 安全系数），把 `max_id` 推到这个余量之上再放流量；恢复后用业务库的 MAX(id) 再核一次。snowflake 类不存计数器，天然没有这个问题，但 worker ID 的分配记录（ZooKeeper 节点、本机缓存）要和「上次发号时间」一起校验，节点恢复后旧进程必须先下线。「安全系数取 2、余量按峰值算」是本文假设，不是标准；「不能回退」的原则来自 PostgreSQL 文档对序列的描述和美团对主从切换重号的说明。

**伪代码（最佳实践：发号库恢复流程，DBA / 运维执行）**：

```text
function restore_allocator(backup, now):            # 恢复前先算余量
    max_rate = peak_qps_last_7d() * 2               # 假设：峰值 × 安全系数 2
    gap_seconds = now - backup.taken_at             # 备份到现在多久
    safe_max = backup.max_id + max_rate * gap_seconds   # 这段时间最多可能发了这么多
    restore(backup)                                 # 先恢复
    try:
        biz_max = business_db.query("SELECT MAX(id) FROM orders")   # 业务库实际发到哪
    except BIZ_DB_DOWN: pass                        # 失败路径 1：业务库不可用，只用推算值
    target = max(backup.max_id, biz_max, safe_max) + 1000       # 取三者最大，再多留 1000
    if target <= backup.max_id: raise RESTORE_REFUSED   # 失败路径 2：推不动说明有更旧的快照在写
    db.exec("UPDATE leaf_alloc SET max_id = ? WHERE biz_tag = ? AND max_id < ?", target, tag, target)
    if rows_affected == 0: raise CONCURRENT_WRITER       # 失败路径 3：还有别的发号器在写，先隔离
    verify_allocators_drained()                     # 所有应用实例的内存号段必须清空再放流量
```

**延伸阅读**：[PostgreSQL CREATE SEQUENCE](https://www.postgresql.org/docs/current/sql-createsequence.html)（序列不回滚、gapless 的代价）；[美团 Leaf 博客](https://tech.meituan.com/2017/04/21/mt-leaf.html)（主从切换重号风险、ZooKeeper 持久节点与本机缓存、启动比对上次发号时间）。

## 最佳实践速查表

| 场景 | 用什么 | 关键参数 / 动作 | 来源 |
|---|---|---|---|
| 64 位不是硬要求、要有序 | UUIDv7 | 48 位毫秒 + 74 位随机；CSPRNG；存 16 字节 | RFC 9562 §5.7 / PostgreSQL 18 |
| 64 位 + 有序 + 不碰时钟 | 号段 + 双 buffer | 步长 = 高峰 QPS × 600；用到 10% 预取 | 美团 Leaf |
| 64 位 + 有序 + 大规模 | snowflake 进程内库 | 1+41+5+5+12；纪元设上线日；溢出等下一毫秒 | IdWorker.scala |
| 小规模 + 要连续整数 | 两台奇偶 ticket server | (2,1) / (2,2)；轮询 + 故障切换 + 启动校验 | Flickr |
| 严格单调 / 无空洞 | DB 序列或加锁计数器 | 接受 DB 依赖；序列不保证 gapless | PostgreSQL CREATE SEQUENCE |
| 机器号分配 | ZooKeeper 持久顺序节点 + 本机缓存 | 启动校验范围与重复 | 美团 Leaf |
| 时钟回拨 | 检测拒绝；≤5 ms 等两倍；启动比对；NTP 只微调 | 调用方换节点 / 非 key ID 降级 v4 | snowflake README / RFC 5905 §12 / Leaf |
| 对外 ID | 不暴露内部顺序 ID；JSON 字符串 | 内部 snowflake + 对外 UUIDv4 映射 | RFC 8259 §6 / MDN |
| 恢复发号库 | max_id 推到「备份 + 峰值 × 间隔 × 2」之上 | 恢复后核对业务库 MAX(id)；清空内存号段 | PostgreSQL / Leaf（原则）+ 本文假设 |
| 位宽怎么定 | 节点 > 1024 加机器位；寿命 > 69 年放粗到 10 ms；单机 > 4096/ms 加序列位 | 监控溢出次数与解码时间偏差 | Sonyflake / 本文算法 |

## 第二遍重读

### 每题的漏网方案（第一版没想到的）

| 题 | 第一版漏掉的方案 | 归类 | 为什么漏 |
|---|---|---|---|
| 1 多主库 | Flickr 原文「按业务分多张序列表」（Photos / Accounts / OfflineTasks 各一张），避免一个业务把计数推得太大、也便于迁移 | 绕开 | 第一版只把 ticket server 当单一计数器 |
| 2 UUID | UUIDv6（v1 的字段重排，时间高位在前便于 DB 局部性）——RFC 9562 判为遗留过渡 | 解决 | 只看了 v4 / v7 |
| 3 ticket server | 数据库内置序列 `CACHE n`：号段思路在 DB 里早就有，不用自建 leaf_alloc 表 | 绕开 | 第一版只写了 Leaf |
| 4 位布局 | 「借用未来时间」处理溢出（RFC 9562 §6.2 的第二选项：increment the timestamp ahead of the actual time） | 解决 | 第一版只写了等下一毫秒 |
| 5 时钟 | PTP（IEEE 1588）作为 NTP 的亚微秒替代——本机未核实；以及用 `CLOCK_MONOTONIC` 测「距上次发号过了多久」来识别回拨 | 解决 | 只查了 NTP |
| 6 安全 | 「ID 加密后对外」与「另发 public_id」的分界：需要可逆（短链）时用加密 | 绕开 | 第一版把加密归为过渡 |
| 7 选型 | ObjectId 的「随机值按进程生成、重启即换」——不分配机器号也能唯一，是 snowflake 的无协调替代 | 消除 | 第一版把 96 位当成第三条路却没写机制 |
| 8 备份恢复 | 号段模式的「max_id 可自定义」用于从旧 ID 方案迁移（Leaf 原文优点）——迁移时把起点设在旧系统最大 ID 之上 | 绕开 | 只看了灾难恢复，没看迁移 |

### 我还没想透的问题

1. **Twitter 博客原文（不可达）到底怎么讲 ticket server 和 UUID 的对比**：README 只有 128 位那一句；书的叙述顺序（ticket server → snowflake）是不是照博客写的，没法核。博客 000，Sonyflake README 里的链接也指向它。
2. **「按日期有序」在面试里该承诺到什么程度**：Twitter 说 k-sorted、1 秒内；如果面试官要「同一用户的 ID 严格有序」，snowflake 跨机器做不到——是加会话粘性、还是业务层排序？两者的代价没比。
3. **跨机房 snowflake 的回拨频率**：5 位机房 + 5 位机器够用，但各机房有自己的时间源，回拨是否更常见？要不要每机房一套 worker ID 分配？没找到跨机房部署的公开案例。
4. **号段与 snowflake 双模式混用的边界**：同一业务线只用一种就行，但跨业务线引用时 ID 不可比（号段 ID 比同时间的 snowflake ID 小得多）——排序、归档策略怎么统一没想清。
5. **加密 ID 对外的性能与长度**：64 位加密后仍是 64 位但不可按时间排序，短链场景（第八章）会用到；两章的衔接、密钥轮换后旧链接怎么办，没展开。
6. **`CLOCK_MONOTONIC` / `System.nanoTime()` 能不能减少回拨面**：单调时钟不是墙上时间，不能直接做时间戳，只能用来测「距上次发号过了多久」——用它识别回拨是否比直接比 `currentTimeMillis` 更稳？待查 Linux man page 的描述后写进问题 5。
7. **闰秒 2035 年前取消对回拨问题的影响**：AWS 页提到 CGPM 决定「abandon leap seconds by or before 2035」——取消后闰秒回拨消失，但 NTP 跳钟和 VM 暂停仍在；问题 5 的方案权重会不会变？

## 附录 A：数字与来源

| 数字 | 值 | 来源 / 性质 |
|---|---|---|
| 10,000 ID/s | 书的需求 | 本书 p.110；出处是 Twitter README「minimum 10k ids per second per process」（每进程） |
| 1288834974657 | Twitter 纪元 | 本书 p.114；IdWorker.scala L25；= 2010-11-04 01:42:54 UTC（`date -u` 核实） |
| 2^41 − 1 = 2199023255551 ms ≈ 69 年 | 时间戳寿命 | 本书 p.115；按 365.25 天算 69.68 年；Twitter 纪元 → 2080-07-10 溢出（本文计算） |
| 4096/ms = 409.6 万/秒 | 单机每毫秒上限 | 本书 p.115；IdWorker.scala L31；美团博客同数 |
| 297616116568 / 1586451091225 / 16:51:31 UTC | 图 7-7 | 独立复算一致（Python + `date -u`） |
| 122 位 / 86 年 / 60.8% | v4 随机位 / 50% 重复时间 / 100 年时概率 | RFC 9562 §5.4；生日界计算（Wikipedia「约 100 年」未核实） |
| 125 ms / 1000 s | NTP 步进阈值 / panic 阈值 | RFC 5905 §12 |
| 60+ photos/s | Flickr 2010 量级 | Flickr 博客 |
| 1,000（step 示例）/ 10% / 600 倍 / 10–20 分钟 / 5 ms / 3 s / 5 万 QPS / TP999 1 ms / 5 个 9 | Leaf 的经验值 | 美团博客（条件：4C8G、2017 年） |
| 39 / 8 / 16 / 174 年 / 10 ms / 2.56 万/秒 | Sonyflake 位宽、寿命、单实例上限 | Sonyflake README；上限为本文换算 |
| 48 / 80 / 26 | ULID 时间位 / 随机位 / 字符数 | ulid/spec |
| 4 + 5 + 3 字节 | ObjectId | MongoDB 文档 |
| 2^53 − 1 = 9007199254740991；136 倍 | JS 安全整数；图 7-1 ID 与它的比值 | MDN；RFC 8259 §6；比值为本文计算 |
| step 600 万、等 3 ms、1 台够用 / 3 台 HA、每 0.1 s 一次 DB | 问题 3 / 4 的反推 | **本文假设，不是标准** |
| 安全系数 2、余量 1000 | 问题 8 的恢复余量 | **本文假设，不是标准** |

## 附录 B：未核实清单（本机不可访问，未进正文）

| 来源 | 书中位置 | 用途 | 状态 |
|---|---|---|---|
| en.wikipedia.org/wiki/Universally_unique_identifier | ref [1]、p.113「50%」引文 | 碰撞概率原话 | 000；改用 RFC 9562 + 独立计算 |
| en.wikipedia.org/wiki/Network_Time_Protocol | ref [4] | NTP 定义 | 000；改用 RFC 5905 |
| blog.twitter.com/engineering/en_us/a/2010/announcing-snowflake.html | ref [3] | snowflake 原始博客 | 000（blog.x.com / x.com 也 000）；改用 snowflake-2010 tag 的 README.mkd + IdWorker.scala |
| developer.x.com（Twitter API `id_str`） | 问题 6 | 64 位 ID 过 JSON 的厂商案例 | 000；改用 RFC 8259 §6 + MDN，正文不提 id_str |
| dev.mysql.com（auto_increment_increment / offset、InnoDB 自增持久化、聚集索引） | 问题 1 / 2 / 6 | MySQL 官方语义 | 403（HEAD 与 GET 均 403）；改用 Flickr 配置块 + 美团转引；「offset > increment 被忽略」「8.0 计数器持久化」未进正文 |
| docs.ntp.org（`tinker panic 0`） | 问题 5 | 「NTP 不回拨」的具体配置 | 000；正文只写「只微调不跳钟」不写配置名 |
| discord.com/developers/docs（42 位变体） | 问题 7 | snowflake 变体对照 | 000；未进正文 |
| Medium（Instagram 41+13+17 分片 ID） | 问题 7 | 生产案例 | 000；未进正文 |
| github.com/baidu/uid-generator | 问题 7 | 百度实现 | raw 000；未进正文 |
| mariadb.com/kb（MySQL 变量的替代文档） | 问题 1 | MySQL 语义替代 | 旧路径重定向到文档首页，.md 版同样；未再试 |
| raw.githubusercontent.com（snowflake-2010 README / IdWorker.scala、Leaf、Sonyflake、ulid/spec） | 问题 2–8 | 原始来源与生产实现 | 抓取时 200 并抽到正文；2026-12-31 复检 000（本机网络抖动，非 404）；原文件副本在 `notes/sources/第七章/` |
| chrony-project.org | 问题 5 | chrony 配置替代 ntpd | 404（凭记忆路径）；未再试 |
| 图 7-1 五个 ID 是否真实推文 ID | 问题 6 | 「先给答案」的佐证 | 解码为 snowflake 布局是计算；来源是推断 |

需人工复核的图（7 张里 3 张）：图 7-1（五个样例 ID 的来源与「讨论方案前先给答案」的写法；199 ppi 后期补图）、图 7-2（「multi-master replication」名不副实——两库无复制连线；Web servers 框内画的是机架图标）、图 7-3（方块文字 5 倍放大目视为「Web SeLver」、OCR 读作「Sever」，两者都是错拼，请以纸面为准）。图 7-7 全部数字复算一致、图 7-6 与 7-5 像素相同，无需复核。
