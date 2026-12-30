# 第七章 fragments（Design a Unique ID Generator in Distributed Systems）

> 阶段 1 产物。页码 = PDF 页码（pdftotext 分页符核实）。行号 = `markdown/System Design Interview by Alex Xu.md`。
> 本文件里所有 RFC 编号、数值、链接都是「凭记忆 / 待核实」，已编号成 U 项；结论见 `notes/第七章-查证-*.md` 末尾的结论表。

## 0. 阶段 0 核实结果

- PDF 页码区间：**p.110–p.118**（p.110 开头 `CHAPTER 7: DESIGN A UNIQUE ID GENERATOR IN`，p.119 开头 `CHAPTER 8: DESIGN A URL SHORTENER`）。任务说明的页码正确。
- markdown 行号：1741（章标题）–1904（Reference materials）。
- `pdfimages -list -f 110 -l 118`：共 7 张图，全部 jpeg、rgb。

| 页 | 宽×高 | ppi | 文件 | 图号 | 备注 |
|---|---|---|---|---|---|
| 110 | 603×757 | **199** | p110-img01.png | 图 7-1 | ppi 与其余 6 张（150）不同 → 后期补图；是表格截图不是架构图 |
| 112 | 715×402 | 150 | p112-img01.png | 图 7-2 | |
| 113 | 940×284 | 150 | p113-img02.png | 图 7-3 | assets 里 img01/img02 的编号与 pdfimages 序号相反（markdown 引用时 img02=UUID、img01=ticket） |
| 113 | 940×393 | 150 | p113-img01.png | 图 7-4 | |
| 114 | 940×150 | 150 | p114-img01.png | 图 7-5 | |
| 115 | 940×150 | 150 | p115-img02.png | 图 7-6 | 与 7-5 同尺寸 |
| 115 | 940×808 | 150 | p115-img01.png | 图 7-7 | markdown 引用顺序 img02=7-6、img01=7-7 |

## 1. 逐图目视记录（Read 原图）+ OCR 交叉验证

审图顺序：先 Read 原图目视，再 tesseract 默认 psm 交叉，可疑处放大 + tsv 看置信度。本章 7 张图零「读不到标签」。

### 图 7-1（p110，199 ppi）
- 内容：单列表 `user_id`，5 个 19 位 ID：1227238262110117894 / 1241107244890099715 / 1243643959492173824 / 1247686501489692673 / 1567981766075453440。
- OCR：前 4 个与目视一致；最后一个 OCR 读成 `...45344e`（末位 0 误读，目视为 0）。
- 独立解码（U20，Python：`(id >> 22) + 1288834974657`）：2020-02-11 14:29:37 / 2020-03-20 21:00:00 / 2020-03-27 21:00:00 / 2020-04-08 00:43:37 / **2022-09-08** 21:02:39 UTC；dc=11×4、dc=27×1。→ 这 5 个数就是 snowflake 布局的数（疑似真实推文 ID），书在讨论任何方案之前就把「答案的输出」亮出来，却没说它是什么。第 5 个解码到 2022 年，晚于书出版年（2020），来源存疑（不影响结论）。
- 审查点：① 列名 `user_id` + 可预测的 19 位 ID → 对外可枚举（安全缺失）；② 19 位 > 2^53（9007199254740991，16 位）→ JS 客户端精度丢失，书全文未提；③ 书说「IDs fit into 64-bit」却没说 signed 还是 unsigned（19 位 ID 接近 2^63）。

### 图 7-2（p112）
- 内容：两个「My SQL」方框（带空格），箭头 `1, 3, 5 ...` / `2, 4, 6 ...` 指向右侧「Web servers」大框；框内画的是绿色服务器机架图标。虚线圆角框包住全部。
- OCR：`4, 3,5`（糊）、`2,4,6...`、`My SOL`。以目视为准。
- 审查点：① 两个 MySQL 之间**没有任何连线**——「multi-master replication」的「replication」在图里不存在，画的是两台互不相干的自增库；② 箭头方向 DB→Web servers：web 服务器去库里取号，每号一次 DB 写（书没算这笔开销）；③ Web servers 框里画的是服务器机架/数据库图标，图标语义混乱；④ 增删机器时 k 变化、奇数库挂掉时奇数号全停——没画；⑤ 没画机器数从 2 变 3 时已有 offset 的处理。

### 图 7-3（p113）
- 内容：4 个「Web SeLver」方框（**拼写错误**，5 倍放大目视为 `SeLver`，OCR 读作 `Sever`），每个下方一个虚线「ID gen」。
- 审查点：① 拼写错误 ×4；② ID gen 画在 web 服务器内部 = 库模式，没画随机源（熵）；③ 没标 UUID 版本——v4 随机 vs v1 含时间戳+MAC；④ 没画 128 位如何对外（36 字符字符串 vs 16 字节）。

### 图 7-4（p113）
- 内容：4 个「Web Sever」（同样错拼）各一条**无箭头**连线汇到一个「Ticket Server」方框（无数据库圆柱图标）。
- 审查点：① 无箭头 = 没交代谁调谁、拉还是推；② 没画 SQL（Flickr 原文是 `REPLACE INTO ... ; SELECT LAST_INSERT_ID()`，U4）；③ 书的 SPOF 结论对，但「多台要求数据同步」与 Flickr 原文的两台奇偶分工相悖（U4，反向核实 R1）。

### 图 7-5（p114）与 图 7-6（p115）
- 内容：`1 bit | 41 bits | 5 bits | 5 bits | 12 bits` → `0 | timestamp | datacenter ID | machine ID | sequence number`。1+41+5+5+12 = 64 ✓。
- pdfimages 抽原图差分（p114raw-000 vs p115raw-000）：差异 bbox (496,128)-(512,150)，只在标题数字「5」↔「6」——**图 7-6 ≡ 图 7-5**，正文已声明「relisted」，不算缺陷。
- 审查点：① sign bit 书的解释「reserved for future uses / distinguish signed and unsigned」是误读——它为 0 只是因为 Java `long` 等有符号 64 位整数下置 1 会变负数；② 没画 epoch；③ 没画同一毫秒超过 4096 时的行为（Twitter 原码是等下一毫秒，U35）。

### 图 7-7（p115）
- 内容：位串 `0-00100010101001011010011011000101101011000-01010-01100-000000000000` → to decimal 297616116568 → + Twitter epoch 1288834974657 → 1586451091225 → Apr 09 2020 16:51:31 UTC。
- 独立复算（Python + macOS `date -u` 双路）：41 位 = 297616116568 ✓；加法 ✓；1586451091225 ms = 2020-04-09 16:51:31.225 UTC ✓；epoch = 2010-11-04 01:42:54 UTC ✓（U1）；dc=10、machine=12、seq=0。tsv 置信度 89–97。**图 7-7 全部自洽，无矛盾**。
- 写作坑：我心算时把 2020-04-09 00:00 UTC 的 epoch 秒记成 1586380800（实为 1586390400），差点制造「19:31 vs 16:51」假矛盾——独立复算也要两个工具交叉。
- 审查点：只画正常路径，没画时钟回拨分支。

## 2. 正文要点与「没给解决方案」的点（grilling）

| 行号 | 书说了什么 | 追问 | 框架 |
|---|---|---|---|
| 1753–1773 | 需求：唯一、纯数字、64 位、按日期有序、>10,000/s | 「按日期有序」= 全局单调还是仅可排序？64 位 signed/unsigned？要不要不可预测？谁来生成（客户端/代理/服务）？**全书再也没回到 10,000/s 这个数**（反推架构缺失） | 消除 |
| 1795 | 步进 k = 机器数；三个缺点 | 每号一次 DB 写；图没画复制；MySQL 原语义（U8/U9） | 解决/绕开/消除 |
| 1805 | UUID 128 位；Wikipedia「每秒 10 亿 × 100 年 → 50% 重复」[1] | 出处不可达（U5）；UUID ≠ v4（v1/v7 有序，U6/U7）；「non-numeric」是表示问题；「collusion」拼错（collision） | 消除 |
| 1827–1841 | Flickr ticket server（书拼成 Flicker）；SPOF；多台要数据同步 | Flickr 原文是两台奇偶、无同步（U4/R1）；号段模式书没提（U12） | 解决/绕开 |
| 1853–1861 | 1/41/5/5/12；Twitter epoch；sequence 每毫秒清零 | 参数怎么定（wrap-up 只说「可调」）；workerID 谁分配（「careful review」）；溢出怎么办 | 解决 |
| 1869 | dc/machine ID 启动时定、改了会冲突 | 没给分配机制：静态配置 / ZK / 环境变量 / K8s StatefulSet 序号（U12） | 解决/绕开 |
| 1877–1881 | 2^41-1 ms ≈ 69 年；公式单位链写乱（/1000 seconds / 365 days / 24 hours / 3600 seconds） | 69.7 年（365d）/ 69.68（365.25d）U24 ✓；到 2080 年前后溢出；「换 epoch」= 存量 ID 解码口径变 | — |
| 1885 | 12 位 = 4096/ms「理论上限」 | 超过怎么办（Twitter 原码 tilNextMillis 自旋等下一毫秒，U35）；批量导入 1 万行 → 同一毫秒要 1 万个号 | 解决 |
| 1893 | wrap-up：时钟同步「多核时假设可能不成立」；NTP 最流行；超出本书范围 | **本章最大的未解问题**。多核说法可疑（CLOCK_REALTIME 是系统级，U25/R3）；真正的问题是 NTP 回拨 / VM 暂停 / 闰秒；Twitter 原码抛异常拒绝发号（U34）；调用方怎么办 | 解决/绕开/消除 |
| 1895 | section length tuning「少 sequence 多 timestamp 适合低并发长期」 | 给换算方法（峰值→seq 位；寿命→ts 位；机器数→worker 位）；Sonyflake / Discord 的不同取舍（U13/U14） | 解决 |
| 1897 | 「must be highly available」 | 怎么做到：库模式（无网络依赖）vs 独立服务 × N vs 号段 buffer | 消除/绕开 |

书未提的整类主题（§11）：安全（可枚举 / JS 2^53 / 随机源 / v1 MAC / NTP 未认证）、调用韧性（时钟回拨 = 发号器自身故障、调用方兜底）、选型方法论（4 选 1 没有决策树；「严格连续无空洞」需求没出现）、备份与恢复（发号器状态：ticket DB 从旧备份恢复 → 计数器倒退 → 重号；snowflake 无状态但 workerId 配置要一致）。

### 三类框架表（阶段 1 初判）

| 问题 | 解决它 | 绕开它 | 消除它 |
|---|---|---|---|
| DB 自增发号 | 多主 + 奇偶 offset（书方案） | 号段（一次取 N 个）| 本地生成，不碰 DB（UUID / snowflake 库模式）|
| UUID 128 位 | 压缩 / 截断（不推荐，破坏唯一性）| 用 v7 换有序性 | 放弃 64 位需求 / 放弃数值需求 |
| ticket SPOF | 主从复制 | 预取号段 buffer | 独立节点无共享状态（奇偶 / snowflake）|
| 时钟回拨 | NTP slew-only + 监控 | 等待追上 / 换节点 | 不依赖时钟（随机 v4 / DB 号段）|
| workerID 分配 | 静态配置 + 评审 | ZK 临时顺序节点 | 用 MAC/IP 派生（有坑）|
| 可枚举 ID | 加密 / 混淆 ID | 对外另发随机 public_id | 不暴露内部 ID |

## 3. U 项清单（全部待核实）

| U | 待核实内容 | 来源计划 |
|---|---|---|
| U1 | Twitter epoch 1288834974657 = 2010-11-04 01:42:54 UTC | 已用 `date -u` 计算核实 ✅ |
| U2 | twitter-archive/snowflake README：41/5/5/12、69 年、worker/datacenter id 需配置 | GitHub raw |
| U3 | Twitter 博客「Announcing Snowflake」URL 是否可达；内容（Scala、Thrift、NTP、时钟是 SPOF） | curl + webfetch |
| U4 | Flickr ticket server：`REPLACE INTO` + `LAST_INSERT_ID()`；两台 `auto_increment_increment=2` 奇偶、互不同步；MyISAM | code.flickr.net |
| U5 | Wikipedia「1 billion/s × ~100 年 → 50%」原话 | Wikipedia 不可达 → 独立计算生日界 |
| U6 | RFC 4122 已被 RFC 9562（2024-05）废止；v7 = 48 位 ms 时间戳 + 随机；是否推荐新应用用 v7 | rfc-editor .txt |
| U7 | UUIDv1 含 60 位时间（1582 年起 100ns）+ MAC 节点 | RFC 9562 § |
| U8 | MySQL `auto_increment_increment` / `auto_increment_offset` 语义（offset > increment 时被忽略；为环形复制设计） | dev.mysql.com |
| U9 | MySQL 8.0 自增计数器持久化（5.7 重启回退到 MAX+1） | dev.mysql.com |
| U10 | `Number.MAX_SAFE_INTEGER` = 2^53−1 = 9007199254740991 | MDN |
| U11 | Twitter API `id_str`：id 超过 53 位 | developer.twitter.com / developer.x.com |
| U12 | 美团 Leaf：Leaf-segment 双 buffer、默认步长；Leaf-snowflake 用 ZK 分配 workerID + 时钟回拨检测周期/阈值 | tech.meituan.com |
| U13 | Sonyflake：39 位（10ms）+ 8 位 seq + 16 位 machine = 174 年 | GitHub README |
| U14 | Discord snowflake：42 位 ms（2015-01-01 epoch）+ 5 worker + 5 process + 12 increment | Discord docs |
| U15 | NTP：`tinker panic 0` 只 slew 不 step；EC2 Amazon Time Sync leap smearing | docs.ntp.org / AWS |
| U16 | ULID：48 位 ms + 80 位随机、Crockford base32、字典序可排 | github ulid/spec |
| U17 | MongoDB ObjectId：96 位 = 4 字节秒时间戳 + 5 字节随机 + 3 字节计数器 | mongodb.com |
| U18 | 百度 uid-generator：RingBuffer、CachedUidGenerator | GitHub |
| U19 | PostgreSQL `CREATE SEQUENCE ... CACHE / INCREMENT`；序列非事务性 → 空洞 | postgresql.org |
| U20 | 图 7-1 五个 ID 是 snowflake 布局（解码到 2020-02～04、2022-09） | 已计算 ✅；是否真推文 ID 属推断 |
| U21 | RFC 8259 §6：超出 IEEE 754 双精度的大数有互操作问题 | rfc-editor .txt |
| U22 | Instagram 2011：41+13+17，每分片两条 Postgres 序列奇偶 | Medium 不可达 → 未核实 |
| U23 | Twitter 博客原文是否提到 UUID 太大 / ticket server | webfetch |
| U24 | 2^41−1 ms = 69.7 年（365d） | 已计算 ✅ |
| U25 | `CLOCK_REALTIME` 是系统级时钟（非每核） | man7.org |
| U26 | snowflake 仓库已 archived | GitHub API |
| U27 | RFC 9562：v4 只有 122 位随机 | .txt |
| U28 | Twitter 原码 `Clock moved backwards` 异常 + 等待毫秒数 | IdWorker.scala |
| U29 | Twitter 原码 sequence 溢出 → `tilNextMillis` 自旋 | IdWorker.scala |
| U30 | PostgreSQL 18 原生 `uuidv7()` | postgresql.org |
| U31 | 美团 Leaf-segment：DB 挂了可撑多久 = 剩余号段 / QPS（书式反推） | Leaf 博客 |

### 反向核实清单（书里无出处的强断言）
- R1（p113）：「multiple ticket servers … introduce new challenges such as data synchronization」← Flickr 原文两台奇偶无同步（U4）。
- R2（p113）：「UUID … IDs do not go up with time」← v1 / v7 反例（U6/U7）。
- R3（p115）：「assumption might not be true when a server is running on multiple cores」← CLOCK_REALTIME 系统级（U25）。
- R4（p110 vs p114）：需求「IDs are ordered by date」vs snowflake 跨机器同毫秒不保证先后——书没区分「可排序」与「单调」。
- R5（p113）：Wikipedia 50% 原话——独立计算 n²/2N（N=2^122）。

## 4. 候选链接（四层各抓，不撒网）

- 书 ref：[2] code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/ ；[3] blog.twitter.com/engineering/en_us/a/2010/announcing-snowflake.html ；[1][4] Wikipedia（预期不可达，curl 一次即止）。
- 原始来源：github.com/twitter-archive/snowflake（README + IdWorker.scala）；rfc-editor.org/rfc/rfc4122.txt、rfc9562.txt、rfc5905.txt、rfc8259.txt。
- 官方文档：dev.mysql.com（replication-options-master、innodb-auto-increment-handling）；postgresql.org（functions-uuid PG18、sql-createsequence）；MDN MAX_SAFE_INTEGER；discord.com/developers/docs/reference#snowflakes；mongodb.com ObjectId；docs.ntp.org miscopt；man7.org clock_gettime；developer.x.com / developer.twitter.com id_str。
- 生产实现：tech.meituan.com/2017/04/21/mt-leaf.html + github Meituan-Dianping/Leaf；github sony/sonyflake；github baidu/uid-generator；github ulid/spec。

## 5. 写作坑（供阶段 4）
- assets 里 p113-img01 = 图 7-4（ticket）、p113-img02 = 图 7-3（UUID）；p115-img01 = 图 7-7、p115-img02 = 图 7-6。引用时别按编号猜。
- 书的 typo 别抄进正文：Flicker→Flickr、collusion→collision、Web SeLver/Sever→Server；「divide and conquer」实为位域拼接（bit packing），不是分治算法。
- 每题都要落到「谁来做」：客户端自算 / 代理算 / 服务端发号 / **应用进程内库**（本章最常见的第四种）。
- 估算反推（§10）：10,000/s ÷ 4096/ms → 1 台机器理论够用，3 台为 HA；DB 发号 10,000 写/s 单机 MySQL 的写瓶颈；号段步长 1000 → DB 每 0.1 s 一次写。
- 伪代码必须含：workerId 未配置 / 首次启动分支、时钟回拨分支、sequence 溢出分支、号段耗尽分支。

## 6. 交接说明

- 阶段状态：阶段 0 ✅、阶段 1 ✅（本文件）。阶段 2 从「§4 候选链接批量 curl」开始，结论写 `notes/第七章-查证-原始来源.md`、`notes/第七章-查证-生产实现.md`（必要时 `第七章-查证-竞争方案.md`）。
- 候选问题合并意见：wrap-up 的「section length tuning」并入位布局问题；「high availability」并入 ticket/号段问题；「clock synchronization」独立成题。安全 / 选型 / 备份 各一题。
- 零重读交接：图事实见 §1，正文追问见 §2，U 项见 §3。

## 7. 查证后更正（阶段 5 回写，2026-12-31）

- 五阶段已一次跑完；查证结论见 `notes/第七章-查证-原始来源.md` §7 / 反向核实表，本文 §3 的 U 项以那边为准。摘要：
  - ✅ U1、U2、U4、U6、U7、U10、U12、U13、U16、U17、U19、U20、U21、U24、U25、U26、U27、U28、U29、U30、U31；⚠️ U3、U5、U8、U15、U23；❌ U9、U11、U14、U18、U22（不进正文）。
  - **§1 图 7-4 的「U4：Flickr 原文是 REPLACE INTO / MyISAM」有误**：原文建表是 `ENGINE=InnoDB`，MyISAM 是误记；「两台奇偶、不复制」核实成立。
  - **§3 U15「tinker panic 0」未核实**，替代为 RFC 5905 §12（步进阈值 **125 ms**，不是记忆中的 128 ms；panic 1000 s）。
  - **§2 R1–R4、R6 全部成立**（书误读 / 以偏概全 / 说偏 / 说强 / 丢条件）；R5 原话不可达、量级一致（86 年）。
  - **§2 三类框架表补第四种「谁来做」**：应用进程内库（snowflake / UUIDv7 / 号段的默认形态）。
- 候选问题合并：wrap-up「section length tuning」→ 问题 4；「high availability」→ 问题 4 / 8；「clock synchronization」→ 问题 5；「需求没分可排序 / 单调」→ 问题 7；「10,000/s 没反推」→ 问题 4。Flickr 多张序列表降为第二遍重读的漏网方案。
- 候选链接结果：Wikipedia / blog.twitter.com / x.com / developer.x.com / discord.com / docs.ntp.org / Medium / github.com 网页 000；dev.mysql.com 403；raw.githubusercontent.com 抓取时 200、复检 000（抖动），原文件副本在 `notes/sources/第七章/`。
- 写作坑补充：字数验收以「含中文标点的 Word 口径」为准（比纯汉字高 15–20%），初稿问题 4 超长 20% 后精简。
