# Q&A-第九章：设计网络爬虫

> 配套书：《System Design Interview by Alex Xu》第九章 DESIGN A WEB CRAWLER，PDF（Portable Document Format，便携式文档格式）p.132–150（PyMuPDF 文本边界：p.132 章首、p.150 参考资料、p.151 第十章）；Markdown p.2141–2469。
> 查证底稿：`Q&A/.scratch/第九章-fragments.md`、`Q&A/notes/第九章-查证-RFC与现代爬虫.md`、`Q&A/notes/第九章-查证-估算与去重.md`、`Q&A/notes/第九章-查证-引用与安全.md`、`Q&A/notes/第九章-术语沉淀.md`。
> 链接检查日期：2026-12-31。Request for Comments（RFC）、Scrapy 与 OWASP 链接通过状态检查并抓到正文；Mercator 文章页与书中 survey PDF 无法核正文，未作为论据。
> 章节类型：整机类 + 流程/调度类；增加 60 分钟口述脚本。图审查基于给定 OCR 与原书 Markdown；箭头未由 OCR 证实，列为需人工复核，不声称看过原图。

## 怎么读这篇文档

爬虫不是「把 URL（Uniform Resource Locator，统一资源定位符）放进 FIFO（First In, First Out，先进先出队列），然后尽量开更多线程」。它是一个持续发现、调度、抓取、解析、去重、存储和重访的系统；每个新链接都来自不完全可信的数据。面试回答的主线是：先限定授权范围和保留目标，再估算吞吐，最后把 frontier、每站预算、robots 规则和失败恢复连起来。本文有八个问题，覆盖书中估算、图示遗漏与生产实现边界。

书中给出的每月 10 亿页约为 386 页/秒，取整成 400 合理；峰值约 772 页/秒，取整成 800 合理。500 TB（十进制 terabyte，10¹² 字节）/月与 30 PB（十进制 petabyte，10¹⁵ 字节）/五年仅在页面大小按十进制 500,000 字节、只算原始内容时成立。robots.txt 表达站点请求，不是访问授权；对未授权目标不应因为没有 robots 文件就自动开始抓取。

## 一句话结论速查

| # | 书中遗留问题 | ⭐ 最佳实践 | 不建议默认用 |
|---|---|---|---|
| 1 | 页面单位、平均/峰值与 5 年存储边界不清 | 先定义 bytes、保留与副本口径，再算吞吐、带宽、raw storage 和并发 | 把 30 PB 当含索引、副本的完整容量 |
| 2 | 单一队列不提供价值排序、公平性或 spider-trap 上限 | 分级优先队列 + aging + 每 seed/域名/任务硬预算 | 无界 FIFO 与无上限重试 |
| 3 | 每 worker 的 per-host 限制无法保证多 worker 全局礼貌 | 同一策略域共享并发/延迟预算，过载退避 | 每个 worker 各自发一个并发请求 |
| 4 | robots.txt 被写成允许列表，未说清标准状态语义 | 区分标准规则、运营授权和保守失败策略 | 把 404 当成许可，或把 robots 当鉴权 |
| 5 | URL 去重、内容去重、规范化与重访混用 | 分开 URL ledger、内容指纹和 revisit 状态 | Bloom 命中就永久丢页面 |
| 6 | Freshness 只给方向，没有预算化重访 | 独立 due queue，按变更概率/价值排期，保留失败状态 | 定时重抓全部 URL |
| 7 | 下载器可触达任意 URL，缺 SSRF（Server-Side Request Forgery，服务端请求伪造）边界与解析资源限制 | 授权目标范围 + egress 隔离 + redirect 再校验 + 沙箱 | 从网页发现的新 URL 无条件直连 |
| 8 | Frontier 恢复、重复投递与 worker 失败语义不足 | 持久任务、租约、幂等落库、有界重试和隔离队列 | 只保存内容，不保存抓取状态 |

## 名词与缩写速查

| 术语 | 一句话解释 | 参考 |
|---|---|---|
| RFC | Request for Comments，由 IETF（Internet Engineering Task Force）发布的编号技术文档 | [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.txt) |
| URL | Uniform Resource Locator，统一资源定位符 | [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986.txt) |
| URI | Uniform Resource Identifier，统一资源标识符；URL 是常见的一类 URI | [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986.txt) |
| HTTP | Hypertext Transfer Protocol，网页请求与响应所用的协议 | [RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.txt) |
| HTML | HyperText Markup Language，网页结构标记语言 | 本书第九章 p.132–150 |
| DNS | Domain Name System，把域名解析为网络地址的系统 | 本书第九章 p.137 |
| IP | Internet Protocol，网络层地址与转发协议 | [OWASP SSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) |
| QPS | Queries Per Second，每秒请求数；本章容量更常用 pages/s | 本书第九章 p.135 |
| KiB / TB / PB | KiB 为 1024 字节；TB/PB 通常按十进制 10¹²/10¹⁵ 字节 | 本章问题 1 |
| PDF | Portable Document Format，便携式文档格式 | 本书第九章 p.132–150 |
| FIFO | First In, First Out，先进先出队列 | 本书第九章 p.140–145 |
| BFS / DFS | Breadth-First Search / Depth-First Search，广度/深度优先搜索 | 本书第九章 p.140 |
| API | Application Programming Interface，应用程序接口 | 本章问题 4 |
| URL Frontier | 待抓取、待重访的任务队列，同时承载优先级、礼貌与恢复状态 | [Scrapy jobs](https://docs.scrapy.org/en/latest/topics/jobs.html) |
| Seed URL | 运营方提供的抓取起点；它不自动授权递归发现的所有目标 | 本书 p.134–135 |
| REP / robots.txt | Robots Exclusion Protocol；站点公开表达希望 crawler 遵守的 URI 规则，不是鉴权 | [RFC 9309 §1](https://www.rfc-editor.org/rfc/rfc9309.txt) |
| Product token / User-Agent | crawler 在 robots 规则与 HTTP 请求中使用的名称，应稳定、可识别并提供联系入口 | [RFC 9309 §2.2.1](https://www.rfc-editor.org/rfc/rfc9309.txt) / [Scrapy setting](https://docs.scrapy.org/en/latest/topics/settings.html#robotstxt-user-agent) |
| Crawl politeness | 控制同一站点策略范围内的并发、延迟、退避与重试，避免压垮对方 | [Scrapy settings](https://docs.scrapy.org/en/latest/topics/settings.html) |
| `Crawl-delay` | RFC 9309 未定义的扩展字段；具体 parser 是否支持需要核实 | [RFC 9309 §2.2.4](https://www.rfc-editor.org/rfc/rfc9309.txt) |
| URL normalization | 按已确认的语法规则归一 URL；不意味着不同 URL 内容相同 | [RFC 3986 §6.2](https://www.rfc-editor.org/rfc/rfc3986.txt) |
| URL Seen / Content Seen | 前者防止同一 URL 重复入队；后者判断响应内容是否已存储 | 本书 p.136–139 |
| Content fingerprint | 由内容生成的摘要，用来查找完全相同或近似相同的页面 | 本书 p.136、p.148 |
| Spider trap | 让发现队列持续增长或循环的页面结构，需用硬预算保护资源 | 本书 p.148 |
| Recrawl / revisit | 对已经发现的 URL 按更新价值重新排期，不等于重复抓取去重 | 本书 p.144–145 |
| SLO | Service-Level Objective，服务级目标；用于表达可接受的 freshness 或可用性边界 | 本章问题 6 |
| CPU | Central Processing Unit，中央处理器；parser 的计算预算之一 | 本章问题 7 |
| AutoThrottle | Scrapy 按响应延迟调节下载 delay 的单一实现；仍受并发与 delay 上下限约束 | [Scrapy AutoThrottle](https://docs.scrapy.org/en/latest/topics/autothrottle.html) |
| SSRF containment | 通过目标范围和出站网络策略，限制下载服务能连接的位置 | [OWASP SSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) |
| Backpressure | 下游处理跟不上时减少上游任务交付，避免队列、内存或存储失控 | 本题问题 8 |

## 图示审查表

| 图号 | 页 | OCR 能确认的内容 | 问题 / 影响 | 判定 |
|---|---:|---|---|---|
| 图 9-1 | [132](../markdown/assets/p132-img01.png) | 三个种子站点和多层页面标签，置信度 1.00 | 只呈现发现过程，没有授权范围、停止条件、重复过滤或失败状态；不能据 OCR 判断箭头方向 | 缺边界；箭头需人工复核 |
| 图 9-2 | [136](../markdown/assets/p136-img01.png) | Seed URLs、Frontier、DNS、Downloader、Parser、Content Storage、Filter、Seen 等标签，置信度 1.00 | 高层框图未显示 robots 规则门、分布式每站预算、目标网络隔离、错误回队列或资源限制；OCR 未保留箭头 | 缺控制面和失败路径；箭头需人工复核 |
| 图 9-3 | [138](../markdown/assets/p138-img01.png) | HTML 片段与 4 个抽取链接，标签置信度 1.00 | 展示链接抽取但没有 URL 解析、相对路径基址验证、授权目标过滤与规范化边界 | 细节缺失；连线需人工复核 |
| 图 9-4 | [139](../markdown/assets/p139-img01.png) | Parser、Content Seen、Link Extractor、URL Filter、URL Seen、Frontier 标签与步骤编号 | 正文说内容已见就丢弃；若页面尚有新出链，先终止会漏发现。URL Seen 与 Content Seen 也必须是独立状态 | 流程风险进入问题 5；箭头需人工复核 |
| 图 9-5 | [140](../markdown/assets/p140-img01.png) | wikipedia.com 与 page1/page2/pageN 标签 | 支持「FIFO 可能连续处理同 host 页面」的讨论；未给每站并发预算或跨 worker 协调 | 进入问题 2 / 3；箭头需人工复核 |
| 图 9-6 | [141](../markdown/assets/p141-img01.png) | Queue router、Queue selector、Mapping Table、多个 worker 标签；省略号置信度 0.50 | 图示按 host 分队列，但没有说明映射表是否跨集群共享，也没有 worker 故障后租约恢复 | 进入问题 3 / 8；省略号与箭头需人工复核 |
| 表 9-1 | [142](../markdown/assets/p142-img01.png) | Host 与 Queue 列；中间 Host 置信度 0.30、对应 Queue 置信度 0.50 | 不猜中间行内容；表格无法证明同一 host 在不同 downloader 之间有全局串行化 | 需人工复核低置信度单元格 |
| 图 9-7 | [143](../markdown/assets/p143-img01.png) | Prioritizer、f1/f2/fn 与 Queue selector 标签；省略号置信度 0.30 | 高优先级队列可长期压住低优先级；图未表达 aging、配额或 starvation 指标 | 进入问题 2；省略号与箭头需人工复核 |
| 图 9-8 | [144](../markdown/assets/p144-img01.png) | Front queue selector、Back queue router、Mapping Table、worker 标签；省略号置信度 0.50 | 前队列排序与后队列礼貌的职责可辨，但未画排队任务的确认、租约、重试、持久化或背压 | 进入问题 2 / 8；箭头需人工复核 |
| 图 9-9 | [146](../markdown/assets/p146-img01.png) | Frontier 到多个 Downloader 的分发标签，置信度 1.00 | 若按 URL 分片，同一 host 可能落到多个 downloader；必须在分发前维护共享预算或按策略域分区 | 进入问题 3；分区箭头需人工复核 |
| 图 9-10 | [147](../markdown/assets/p147-img01.png) | PNG Downloader、Web Monitor、Extension Module 标签，置信度 1.00 | 扩展模块增加内容类型与代码边界，图未表示插件隔离、响应字节/解析时间预算 | 进入问题 7 / 8；箭头需人工复核 |

**图审限制**：以上图像清单来自 PyMuPDF `get_image_info()` 的 11 个页面图像对象与给定 OCR 文本/坐标/置信度；没有打开原图。任何依赖箭头方向或低置信度文字的结论都标「需人工复核」。

## 问题 1：估算 400 页/秒不等于容量够了

**书中在哪**：p.135「Back of the envelope estimation」；Markdown 第 2203–2213 行；高层图见图 9-2（p.136）。

**问题是什么**：书用每月 10 亿页除以 30 天，得到约 400 页/秒，再用 2 倍峰值系数得到 800 页/秒。独立复算分别是 385.8 和 771.6，书的取整没有错。更容易出错的是后面的存储：`500k` 没说是 500,000 bytes 还是 500 KiB。按前者是 500 TB/月、30 PB/五年；按后者是 512 TB/月、30.72 PB/五年。两者都只表示原始网页字节，没有包含副本、索引、队列、备份、响应头、压缩与重试。五年存储是最大的成本项，但图 9-2 没把它与下载带宽或解析资源接起来。

还要区分 page QPS 与网络流量。按 500,000 字节一页，平均流入约 193 MB/s，峰值约 386 MB/s；如果页面平均延迟 1 秒，平均同时下载数约 386，峰值约 772。这个 1 秒是示例假设，不是书给的测量值。实际并发还要受每个站点的礼貌预算约束，不能为了达到全局 800 页/秒就把单站请求并行推高。讨论机器数前先问：抓取是否包含定期重访、保存多久、页面压缩前还是压缩后计数、失败页面是否计入、每页平均响应字节是多少？

**图示审查**：图 9-2 列出 Frontier、Downloader、Parser 与 Storage，但没有标 QPS、平均延迟、网络带宽、存储副本或五年保留策略。图中箭头未由 OCR 证实，不能依据 OCR 声称具体数据流方向。

**名词先看懂**：
- **QPS**：每秒处理的请求数；这里更准确地说是 pages/s，因为一个页面可能触发多个 HTTP 请求。
- **峰值系数**：峰值吞吐除以平均吞吐；书假设为 2，面试中应问峰值持续多久。
- **十进制 TB/PB**：分别按 10¹² / 10¹⁵ 字节；书的 500 TB 与 30 PB 按这个口径成立。
- **Little 定律**：稳定系统里的平均在途任务数约等于到达速率乘平均停留时间；下载延迟必须作为假设注明。

**可选方案**：三类框架都过一遍。**消除它**：先限定有效页面范围、保留期与重复页策略，不为无价值页面付存储费。**绕开它**：压缩、冷存储和内容去重降低持有成本，但都要计入读取与恢复代价。**解决它**：把页面单位、重访率、峰值、带宽、存储副本和解析能力分别建模。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 明确单位后分层估算 | 业界通用（主流） | 分别算 pages/s、bytes/s、raw storage、索引/副本与 parser capacity | 需要给假设，不能只报一个机器数 | 面试与容量规划 |
| 压缩与冷热分层 | 业界通用（主流） | 热内容留快存储，旧内容压缩转冷层 | 查询延迟与恢复时间上升 | 长期归档 |
| 只用 30 PB 作为总容量 | 不推荐 | 把书的 raw content 乘法当完整集群估算 | 漏副本、索引、日志和备份 | — |

**⭐ 最佳实践**：先把输入口径写在白板上，再做两层估算。第一层算平均与峰值页率、每秒字节和五年 raw bytes；第二层按可用性要求加入副本、索引、压缩率、恢复空间和队列。面试里不要把假设藏在结果里：`500,000 bytes/page`、`30 days/month`、`2× peak`、`60 months retention` 都要标为题目值或自设值。本文的约 193 MB/s 平均带宽、约 386 MB/s 峰值带宽按十进制 500,000 bytes/page 算，是网络入口的原始下限，不含协议开销。并发估算使用平均响应延迟；再用 per-site budget 校验可行性。谁来做：面试候选人提出假设，容量规划/爬虫调度器将它们变成可观测配额；下载 worker 不能自行用全局平均数突破站点预算。

**伪代码**（容量估算；未提供的数值必须作为假设输入）：

```text
函数 估算(页数, 天数, 字节每页, 峰值系数, 保留月数, 平均延迟秒):
    平均页率 := 页数 / (天数 * 24 * 3600)        # 书的 10亿页/30天得 385.8，约 400
    峰值页率 := 平均页率 * 峰值系数              # 2 倍是假设，不是标准
    平均带宽 := 平均页率 * 字节每页              # 500,000 B 时约 193 MB/s
    原始容量 := 页数 * 字节每页 * 保留月数      # 先不含副本、索引、队列和备份
    并发需求 := 峰值页率 * 平均延迟秒           # 延迟未知时不得输出确定机器数
    若 字节每页单位未标明: 返回 需澄清单位       # 500k 与 500 KiB 差 2.4%
    若 并发需求 > 礼貌预算总和: 返回 调低目标页率 # 不以压垮单站换全局吞吐
    输出 平均页率, 峰值页率, 平均带宽, 原始容量
    另列副本、索引、压缩、重访和恢复空间假设   # 避免把 raw 当总量
```

**延伸阅读**：[本书第二章「Back-of-the-envelope estimation」](../markdown/System%20Design%20Interview%20by%20Alex%20Xu.md)、[Scrapy AutoThrottle](https://docs.scrapy.org/en/latest/topics/autothrottle.html)。

## 问题 2：Frontier 不能只靠 FIFO，也不能无限扩张

**书中在哪**：p.140「DFS vs BFS」；p.143–145「Priority」「URL frontier」「Freshness」；p.148「Spider traps」；图 9-5、9-7、9-8。

**问题是什么**：FIFO/BFS 能按发现顺序处理，但它不理解价值。书指出从一个页面发现的链接常集中在同一 host，直接并行会压向同一站；它也指出高价值主页与随机论坛帖子不应同优先级。图 9-7 按优先级拆队列，却没有展示低优先级是否会一直等不到；如果调度器总从最高队列取任务，系统会出现饥饿。相反，固定比例轮转又可能把低价值任务与有时效的任务排成一样。frontier 需要同时回答「先抓谁」「等多久再抓」「何时停止」三件事。

Spider trap 让这三件事更重要。书举无限深目录，并建议 URL 长度上限、识别异常站点后人工隔离。只靠 URL 字符数并不够：短 URL 也可能循环生成，长 URL 也可能是合法内容。还要限制单 seed 的页面数、抓取深度、重定向次数、响应字节、处理时间和队列增长率。触顶后应标记原因并停止扩展，不要用无界重试把异常源放大。这个问题聚焦 Frontier 的选择与预算；跨 worker 对同一站的请求速率由问题 3 单独处理。

**图示审查**：图 9-7 的高优先级队列被更高概率选中，却没有 aging 或公平份额；图 9-8 把前队列用于 prioritization、后队列用于 politeness，但没有配额、任务超时或队列溢出处理。图 9-5 表示同 host 链接聚集；箭头方向和图 9-7 省略号的含义需人工复核。

**名词先看懂**：
- **Frontier**：调度任务的持久队列，不只是内存 FIFO。
- **Priority aging**：任务等待越久，优先级逐步提高，避免低优先级永远饿死。
- **Spider trap**：导致 URL 集合持续增长或循环的来源；它是资源消耗问题，不是「爬虫再快一点」的问题。
- **预算**：给每个 seed、任务或站点设定最大页面数、字节、深度和时间；任一触顶都要能停。

**可选方案**：三类框架。**消除它**：只抓明确授权的种子集合，或优先采用站点 sitemap/API，不递归探索不需要的 URL 空间。**绕开它**：按来源隔离队列、暂停异常增长来源、给低优先级保留最低份额。**解决它**：分级优先队列加 aging 与明确的每任务预算。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 分级优先队列 + aging + 预算 | 业界通用（主流） | 按用途/时效排序，同时保证最低公平份额并限制总量 | 需要定义业务价值与告警阈值 | 多站点长期抓取 |
| FIFO + 最大深度/页数 | 业界通用（特定场景） | 保持简单顺序，但用硬上限停止扩张 | 不区分页面价值，可能漏掉高价值页面 | 小型授权站点、一次性任务 |
| 最高优先级永远先取 | 不推荐 | 不做 aging 或低队列保底 | 低优先级队列可能永久饥饿 | — |
| 无上限递归 + 只设 URL 长度 | 不推荐 | 只检查字符串长度 | 不能阻止短 URL 循环、重复发现或队列无限增长 | — |

**⭐ 最佳实践**：用一个可解释的优先级分层，再加公平性与硬预算。比如「变更频繁且重要」进入快队列，「普通新发现」进入标准队列，「低价值或待复核」进入慢队列；每轮调度给各层最低份额，等待太久就 aging。每个 seed 和站点都有页面数、总字节与持续时间上限，任务停下时留下可审计原因。不要把异常网页自动判为恶意；先隔离并观察增长率，再按授权方策略恢复或排除。谁来做：调度器维护优先级、预算和停止原因；下载 worker 只执行已分配且未过期的任务。适用前提是产品确实需要持续发现链接；有限名单的归档作业可以用更简单的 FIFO。

**伪代码**（预算化公平调度，含异常停止路径）：

```text
函数 取下一个任务(队列, 现在):
    对每个优先级层计算等待时长            # aging 让低层任务不会永久饥饿
    层 := 选择达到最低份额且有可运行任务的层
    若 没有层: 返回 空                    # 所有任务都在等待时间或预算
    任务 := 层.弹出最早到期任务()
    若 任务.seed已达页面数上限: 隔离(任务, 页面预算); 返回 继续
    若 任务.累计字节已达上限: 隔离(任务, 字节预算); 返回 继续
    若 字节长度(任务.url) > 配置.URL字节上限: 隔离(任务, URL预算); 返回 继续
    若 任务.depth > 配置.最大深度: 隔离(任务, 深度预算); 返回 继续
    若 现在 > 任务.deadline: 结束(任务, 超时); 返回 继续
    若 来源增长率触发告警: 暂停该来源并请求复核   # 不自动扩大抓取范围
    返回 任务
```

**延伸阅读**：[本书第九章 p.140–148](../markdown/System%20Design%20Interview%20by%20Alex%20Xu.md)、[Scrapy jobs](https://docs.scrapy.org/en/latest/topics/jobs.html)（任务持久化实例）。

## 问题 3：单 worker 礼貌不等于集群礼貌

**书中在哪**：p.141–142「Politeness」；p.146「Distributed crawl」；图 9-6、表 9-1、图 9-9。

**问题是什么**：书的图 9-6 把 host 映射到一个队列，再由 worker 逐个下载，并可增加延迟。这个设计在一个调度器里容易理解；图 9-9 又把 Frontier 分发到多台 downloader。若同一个站点的 URL 被路由到多台机器，而每台机器只限制自己的并发，总速率就会随机器数增加。每台各发一个请求并不意味着对站点只有一个请求。关键是不变量：同一策略范围的任务必须共享一个预算，或者始终进入同一个逻辑调度分区。

「host」也要明确定义。网页可能有多个子域名指向同一服务，也可能多个 host 共用托管平台；单纯按解析到的 IP 合并会把共享主机上的无关站点绑在一起。稳妥做法是以运营方配置的站点策略 key 为基础，通常从 scheme、hostname、port 形成细粒度 key，再由站点所有者或产品策略决定是否合并多个名称。robots.txt 的 scope 与 politeness 的业务分组并非一回事。全局抓取速度不能覆盖每站限制。

现代实现可以提供本地 per-domain concurrency 与 delay。Scrapy 文档说明 `CONCURRENT_REQUESTS_PER_DOMAIN` 限制单域同时请求数，`DOWNLOAD_DELAY` 限制连续请求的最小等待时间；AutoThrottle 根据响应延迟调节等待时间。但这些是单个 Scrapy crawler 的机制，不证明多集群共享一个全局 token bucket。遇到 429、5xx、超时或站点所有者请求降速时，应暂停该站或增加等待，不应靠更多 worker 重试。

![图 9-6](../markdown/assets/p141-img01.png)

**图示审查**：图 9-6 的 host→queue→worker 关系由 OCR 标签确认，队列省略号置信度 0.50；图 9-9 画出多个 downloader，但 OCR 没有跨 worker 的预算或箭头语义。需要人工复核图中的箭头；本问题针对的是书没有说明映射表是否全局一致。

**名词先看懂**：
- **并发上限**：同一时间最多有多少请求在途。
- **请求间隔**：前一个请求后至少等多久才发下一个；与并发上限不同。
- **策略域 key**：应用用来共享礼貌预算的逻辑站点标识；应可配置并可观测。
- **AutoThrottle**：依响应时间调节 crawler 自己的请求间隔；它不是跨集群协调协议。

**可选方案**：三类框架。**解决它**：按策略域维护共享并发/延迟预算，并对超时、429、5xx 做有界退避。**绕开它**：同一策略域固定到一个 Frontier 分区，再让多 worker 领取不同 host 的任务。**消除它**：有正式数据 Feed 或批量导出时，用它替代页面抓取。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 分布式共享 per-site budget | 业界通用（特定场景） | 原子领取预算与下一可运行时间，按策略域全局限并发/间隔 | 协调器和热点 key 需要扩展设计 | 多 downloader 集群 |
| 同 host 固定到一个逻辑分区 | 业界通用（特定场景） | 用 host key 路由到一个 queue owner，多个 worker 仍受该 owner 控制 | 热站点可能成为分区热点；迁移要保留预算 | 站点数多且可稳定分区 |
| 每 worker 独立限速 | 过渡方案 | 每进程设置并发和 delay | worker 数扩张时总速率被乘大 | 单实例开发或低风险内网任务 |
| 重试直到成功 | 不推荐 | 不看响应码与站点负载持续请求 | 可能加重故障，也违背礼貌目标 | — |

**⭐ 最佳实践**：先定义一个能由调度系统共享的站点策略 key，再在该 key 上原子管理「最多几个在途请求」和「最早何时可再发」。遇到慢响应时按有界退避延长间隔；站点拒绝或明确要求暂停时，将任务放回延后队列并保留原因。自动扩容只增加其他站点的吞吐，不提高被限站点的预算。Scrapy 的 per-domain 限制和 AutoThrottle 是单 crawler 的落地参考；如果采用它们，仍要在集群路由层确认同一站点不会被多个独立 scheduler 同时放行。参数从站点文档、响应延迟和小流量试运行得出，不预设统一「每秒几次」。谁来做：Frontier 的分区 owner 分配预算；下载器在发请求前领取，完成或超时后释放；运维可一键暂停站点。此架构只适用于已获授权的抓取对象。

**伪代码**（共享策略域预算与降速）：

```text
函数 领取抓取许可(策略域, 现在):
    状态 := 原子读取并更新共享预算(策略域)   # 不能使用每 worker 私有计数
    若 状态.paused: 返回 暂停至状态.resume_at
    若 状态.inflight >= 状态.max_concurrency: 返回 等待状态.next_allowed_at
    若 现在 < 状态.next_allowed_at: 返回 等待状态.next_allowed_at
    状态.inflight += 1
    状态.next_allowed_at := 现在 + 状态.min_delay
    返回 许可

函数 完成请求(策略域, 响应):
    原子减少inflight(策略域)               # worker 崩溃时由租约超时回收
    若 响应.status 属于 {429, 500, 502, 503, 504}:
        增加退避并写入resume_at(策略域)       # 失败分支：不立即重试
    若 站点所有者要求暂停: 设置paused(策略域)
```

**延伸阅读**：[Scrapy per-domain settings](https://docs.scrapy.org/en/latest/topics/settings.html#concurrent-requests-per-domain)、[Scrapy AutoThrottle](https://docs.scrapy.org/en/latest/topics/autothrottle.html)。

## 问题 4：robots.txt 是规则协调，不是授权系统

**书中在哪**：p.145「Robots.txt」；Markdown 第 2385–2391 行。书将 robots.txt 称为说明可下载页面的标准，建议抓取前检查并周期性缓存。

**问题是什么**：robots.txt 的确是 crawler 应遵守的公开规则，但 RFC 9309 §1 原文明确说这些规则「不是访问授权」。它不保护内容，也不证明网站同意爬取；站点要限制数据必须另用认证/授权。对安全爬虫来说，首先要有由业务/站点所有者确定的目标范围，再根据 robots 规则收窄范围。不能因为 `/robots.txt` 返回 404 就推断目标获准抓取。

失败路径也有标准语义。RFC 9309 §2.3.1.3 说 4xx 表示 robots 文件 unavailable，crawler **可以**访问资源；这是允许而非必须。§2.3.1.4 规定 robots 文件因 5xx 或网络错误 unreachable 时必须按 complete disallow。重定向应至少跟随连续 5 次；若五次内到达 robots 文件，成功取得的规则用于最初 authority。缓存通常不应超过 24 小时，文件 unreachable 时例外。某一行语法错误不代表整份文件都忽略，规范要求继续解析可解析行。

如果遇到 `Crawl-delay` 记录，它属于 RFC 9309 未定义的扩展字段。§2.2.4 允许 crawler 解释协议外记录；具体 parser 是否支持、单位和作用范围都要按实现确认。Scrapy 提供 `ROBOTSTXT_OBEY`、domain concurrency、delay 与 AutoThrottle 设置，展示了实际可配置控制；这些设置不是所有 crawler 的默认，也不是跨集群授权。

**图示审查**：图 9-2 的 OCR 标签没有 robots gate；p.145 正文另讲 robots，但没有展示缓存失效、重定向、4xx/5xx 分支或目标授权检查。图 9-9 的分布式下载也未表明各 worker 共享哪份规则。箭头方向未由 OCR 证实。

**名词先看懂**：
- **REP**：Robots Exclusion Protocol；定义 crawler 如何读取站点表达的规则。
- **User-Agent product token**：crawler 在 robots 文件匹配的产品名，应与 HTTP 请求身份保持一致。
- **Unavailable**：RFC 中以 4xx 为例，crawler MAY 访问资源；产品可以设置更保守的暂停策略。
- **Unreachable**：网络或服务器错误导致 robots 不可达；RFC 要求 complete disallow。
- **`Crawl-delay`**：未由 RFC 9309 标准化的扩展字段，不能当作所有爬虫都必须执行的标准。

**可选方案**：三类框架。**解决它**：实现 RFC 9309 的匹配、重定向、缓存与失败语义。**绕开它**：对许可或状态不明确的站点采取暂停、限速和人工复核的更保守策略。**消除它**：需要权限的数据通过正式 API、站点导出或授权 Feed 获取，不靠爬虫猜访问权。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 显式授权范围 + RFC 9309 + 更保守运营策略 | 业界通用（主流） | 先确定可抓目标，再遵守 robots；错误状态分支可收紧 | 需要维护站点策略和例外审计 | 对外公开 crawler |
| RFC 允许 4xx 时直接抓取 | 业界通用（特定场景） | 仅在抓取范围已获授权且业务政策允许时采用 | 规范允许不等于站点授权 | 已有合同/书面许可的站点 |
| 将 robots 当成鉴权或隐私保护 | 不推荐 | 依赖 Disallow 隐藏页面 | 规则公开，路径仍可被直接访问 | — |
| 把 Crawl-delay 当成规范 MUST | 不推荐 | 不核实 parser 支持就照此假设 | 各实现不一致，可能漏遵运营策略 | — |

**⭐ 最佳实践**：将「目标授权」「robots 规则」「站点礼貌预算」存成三类状态。新站点先确认授权边界，再获取 robots；使用稳定、可联系的 User-Agent，并记录抓取时间、缓存过期时间和规则版本。按 RFC 至少跟随连续五次重定向，并对初始 authority 应用结果；超过五次时可以按 unavailable 处理。规则缓存通常 24 小时内刷新。遇到 5xx/网络不可达时停止该站点；遇到 4xx 时 RFC 允许访问，但本产品只有在目标已经授权且运营策略明确时才继续，否则暂停等待确认。将 `Crawl-delay` 配成明确的产品参数，不能依赖规范或未知 parser。robots 文件不替代网络访问控制，也不允许 crawler 顺着网页访问任意内部地址。谁来做：robots middleware 决定某 URL 是否满足站点规则，授权策略服务决定目标是否在许可范围，Frontier 决定何时可重试。

**伪代码**（站点规则门与失败路径）：

```text
函数 是否可抓(目标, 现在):
    若 目标不在授权范围: 返回 拒绝               # robots 不是授权判断
    规则 := 缓存读取(目标.authority)
    若 规则已过期: 规则 := 获取robots并至少跟随连续5次
    若 获取结果是 5xx 或网络错误: 返回 暂停站点   # RFC 9309 complete disallow
    若 获取结果是 4xx 且无缓存规则:
        若 授权策略未明确允许: 返回 等待人工确认 # RFC MAY 不等于必须抓
        返回 授权策略允许的结果
    若 获取结果重定向超过5次: 返回 暂停站点
    若 规则解析部分失败: 继续使用所有可解析规则
    缓存规则不超过24小时，除非文件不可达     # RFC 9309 §2.4
    若 规则匹配目标路径且为 Disallow: 返回 拒绝
    返回 允许
```

**延伸阅读**：[RFC 9309 原文](https://www.rfc-editor.org/rfc/rfc9309.txt)、[Scrapy `ROBOTSTXT_OBEY`](https://docs.scrapy.org/en/latest/topics/settings.html#robotstxt-obey)。

## 问题 5：URL 去重、内容去重与提取新链接是三件事

**书中在哪**：p.136–139「Content Seen?」「URL Seen?」与 workflow；p.148「Redundant content」；图 9-2、9-4。

**问题是什么**：书画出两个去重器：URL Seen 记录抓过或已在 Frontier 的 URL；Content Seen 判断响应内容是否已存储。它们不能合并。URL 规范化是第三件事：把已确认语法等价的 URI 表示归一，避免大小写、点段或编码差异造成重复。RFC 3986 §6.2 给了语法归一规则，也明确 scheme-specific 处理要按协议语义来做。它不允许 crawler 随便删除 query 参数或改路径大小写；很多站点正是靠 query 或大小写区分内容。

图 9-4 的文字流程称，如果 content 已在 storage 中就 discard；只有新内容才进入 Link Extractor。这样会漏掉重复页面上首次出现的外链。两条 URL 即使返回相同正文，也可能拥有不同的出链、状态和更新时间。页面正文可以只存一份，但 URL 关系和链接发现仍应保留。Bloom filter 适合在大集合前快速筛查；它可能误报「已见」，所以命中不能直接成为永久丢弃依据。必须查询精确 ledger，或者接受漏页风险并把它明示为产品取舍。

![图 9-4](../markdown/assets/p139-img01.png)

**图示审查**：图 9-4 两个 Seen? 组件都能从 OCR 标签读出，但箭头不在 OCR 中。书的步骤 6–7 文本说明 duplicate content 会被丢弃，链接提取只在 unseen content 分支；这会漏掉 duplicate page 的新链接。URL Seen 与 Content Seen 的状态和保留期也未区分。

**名词先看懂**：
- **URL ledger**：每条规范化 URL 的状态记录，区分未排队、在队、抓取中、完成、失败与待重访。
- **内容指纹**：对响应体或提取后的正文计算摘要，用来复用内容存储；不替代 URL 记录。
- **规范化**：只应用确认安全的语法归一；不自动等同于内容相同。
- **Bloom filter**：内存占用较少的预筛；可能说「可能存在」，因此不能单独作删除决定。

**可选方案**：三类框架。**解决它**：URL ledger、内容指纹、canonicalization 分开；Bloom 阳性后查精确记录。**绕开它**：把正文与 URL 元数据分开存储，重复正文可复用 blob，但仍保存多条 URL 与链接关系。**消除它**：站点提供规范 URL、sitemap 或内容版本接口时，优先用这些数据减少重复发现。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 规范 URL ledger + 独立内容指纹 | 业界通用（主流） | URL 状态决定是否抓取；内容摘要决定是否复用正文 | 需定义规范化规则与状态迁移 | 持续型 crawler |
| Bloom 预筛 + 精确存储确认 | 业界通用（特定场景） | 阴性快速判新，阳性再查 ledger | 多一层一致性与重建管理；不能因阳性直接丢页 | URL 数量巨大 |
| 重复正文不再解析链接 | 不推荐 | 内容重复就跳过整个页面 | 可能漏掉该 URL 的新出链和状态变化 | — |
| 粗暴删掉 query 或统一路径大小写 | 不推荐 | 用字符串规则把不同 URL 合并 | 可能把真实不同页面当成一个 | — |

**⭐ 最佳实践**：把页面内容存储与页面关系图分开。每次抓取先把本次 URL 和响应状态记到 ledger，再计算内容指纹；如果正文已存在，可以复用已存内容，但仍提取并登记该 URL 的出链，或用经过验证的链接索引证明这些出链已完整处理。对 URL 只做 RFC 3986 支持的语法归一和业务确认过的规则；保留可能有语义的 query 与路径差异。Bloom 过滤器只用于降低查表次数，阳性必须查精确账本，阴性则继续建立记录。失败时不要把 URL 标成永久完成，按状态保留重试或人工检查机会。谁来做：解析器产出链接，URL ledger 管发现状态，内容存储管 blob 去重，策略层决定 canonicalization。适用前提是系统既要发现页面，也需要保持 URL 与内容的可追溯关系。

**伪代码**（URL 与内容分离，duplicate 页面仍发现链接）：

```text
函数 处理页面(url, response):
    key := 按策略规范化URL(url)                 # 只归一已确认等价的 URI
    URLLedger.记录响应(key, response.status)
    若 response 非可解析HTML: 保存状态并结束   # 失败路径：类型或格式不支持
    digest := 指纹(response.body)
    已有内容 := 精确内容索引.查(digest)           # Bloom 阳性不能直接丢弃
    若 已有内容: 复用已存正文引用
    否则: 内容存储.写入(digest, response.body)
    links := 解析链接(response.body, base=url)   # duplicate 也继续提取
    对每个 link: 若 目标在授权范围: Frontier.登记(link)
    若 解析失败: 标记需复核，不把 URL 标成永久完成
```

**延伸阅读**：[RFC 3986 §6.2](https://www.rfc-editor.org/rfc/rfc3986.txt)、[Scrapy jobs](https://docs.scrapy.org/en/latest/topics/jobs.html)（已访问请求去重与持久化实例）。

## 问题 6：重访不是重复抓取，Freshness 必须有预算

**书中在哪**：p.144–145「Freshness」；Markdown 第 2367–2373 行；图 9-8 的 Front/Back queue。

**问题是什么**：书建议根据页面更新历史安排重抓，并优先重访重要页面；这给出方向，却没有解释重访任务如何避开 URL Seen。若 URL Seen 只是一个永久布隆集合，第一次抓过的 URL 永远进不了队；若每次重访都当新任务，又可能重复排入多份。系统必须同时保存「URL 是否已知」「是否正在队列」「上次抓取结果」「下次可访问时间」和「已存内容版本」。

重访也消耗同一份下载带宽、解析 CPU 和每站礼貌预算。不能把每个页面都按固定短 TTL 重抓；变化慢的页面会浪费预算，变化快的页面可能错过更新。可根据历史改动频率、页面价值、最近抓取错误和用户需求算 `next_fetch_at`，再由 Frontier 按站点预算执行。robots 规则、授权范围和 spider-trap 上限对重访同样生效，不能因为曾经抓过就永久例外。页面删除、短暂 5xx、robots 禁止和内容未变化要有不同状态，避免把失败当成删除或误把旧内容标新。

**图示审查**：图 9-8 的两层队列表达优先级与礼貌，OCR 未显示独立 revisit due-time、已知 URL 再排队状态或最近抓取版本。书正文只列「按历史」与「重要页面频繁」两条策略，没有预算分配和失败状态。

**名词先看懂**：
- **Freshness**：数据集与当前网页状态之间的新鲜程度；产品要先定义可接受的过期窗口。
- **Revisit queue**：只收已知 URL 的到期重访任务，与新 URL 发现队列分开管理。
- **`next_fetch_at`**：某 URL 在满足授权、robots 和站点预算后最早可重访的时间。
- **Change rate**：历史内容改变的频率估计；只是调度信号，不是页面未来必变的保证。

**可选方案**：三类框架。**解决它**：用每 URL 的到期时间和价值/变化率调度重访。**绕开它**：订阅站点 sitemap、Feed 或变更通知，再只抓变化条目。**消除它**：一次性归档或需求不要求新鲜度时关闭周期重访。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 变化率 + 价值驱动的 revisit queue | 业界通用（主流） | 估计页面变化概率，结合价值分配重访周期 | 需要保存历史和监控 freshness SLO | 搜索索引、监控 |
| Sitemap / Feed / 变更通知优先 | 业界通用（特定场景） | 让站点提供更新线索，crawler 只校验或抓变化 URL | 覆盖取决于站点提供的信息 | 合作站点、授权数据源 |
| 固定周期重抓所有页面 | 过渡方案 | 按统一 TTL 重访 | 浪费带宽；热页与冷页一视同仁 | 小型静态范围 |
| 只在第一次 URL Seen 时允许入队 | 不推荐 | 已抓取 URL 永久不再调度 | 无法更新数据集 | — |

**⭐ 最佳实践**：让 `URL Seen` 判断身份，让 `revisit scheduler` 判断到期；不要让一个去重位同时表示「曾经抓过」与「永不再抓」。每个 URL 保存上次成功抓取时间、最近内容指纹、最近错误类别和下一次计划时间。先为产品定义 freshness SLO，再用历史变化频率与页面价值分配预算；队列调度仍要检查 robots、授权和站点预算。超时或 5xx 只延后重试，不应刷新成功时间；若返回内容未变，可以减少存储写入，但仍更新抓取时间和响应状态。变化频繁的页面可更常抓，长期不变的页面逐步拉长间隔。谁来做：revisit scheduler 生成 due tasks，Frontier 与新发现任务共用礼貌预算；存储层保留版本，分析层报告新鲜度。适用前提是业务确实要求持续更新；归档任务以完整性和保留策略为先，不需要频繁重访。

**伪代码**（重访到期调度）：

```text
函数 计算下次重访(url记录, 现在):
    若 url记录 不在授权范围: 返回 停止
    若 robots策略禁止: 返回 暂停并记录策略版本
    间隔 := 按历史变化率与页面价值计算(url记录)  # 结果受总预算上限约束
    若 url记录.最近结果是临时失败: 间隔 := 有界退避(url记录.failures)
    若 url记录.最近结果是 robots 网络错误: 返回 暂停站点
    目标时间 := max(现在 + 间隔, url记录.site_budget_next_at)
    若 目标时间超过任务保留期: 记录未满足 freshness SLO
    持久化(url记录.next_fetch_at = 目标时间)      # 不覆盖最近成功时间
    到期时将同一 URL 作为 revisit task 入队
```

**延伸阅读**：[本书第九章 p.144–145](../markdown/System%20Design%20Interview%20by%20Alex%20Xu.md)、[Scrapy jobs](https://docs.scrapy.org/en/latest/topics/jobs.html)。

## 问题 7：下载器的网络边界也是系统边界

**书中在哪**：p.132–136 的种子与高层图；p.138–139 的链接提取和过滤；p.147–148 的扩展模块、恶意链接与异常内容；图 9-2、9-3、9-10。

**问题是什么**：爬虫从网页中继续抽取 URL，并由 downloader 发起网络请求。若解析器只检查「看起来像 URL」，而 worker 可以连接任意地址，系统就把网页内容变成了出站请求控制面。风险并不只来自明确恶意页面；重定向、DNS 变化、非预期协议和异常大响应都可能把下载器带出授权目标，或让 parser 消耗过多资源。图 9-2 只画 DNS Resolver 和 HTML Downloader，图 9-10 增加 PNG Downloader、Web Monitor 插件，却没有显示下载网络与插件之间的隔离。

安全边界应放在架构层：明确许可的目标集合、受控 egress、请求前验证解析后的目的地、每个重定向目标重新检查、下载器无内部凭据、响应体和解析时间有上限。允许抓取的站点可能会托管不同内容类型，所以要按内容类型走隔离的 handler，不能让一个插件自动获得所有网络权限。对不属于授权范围的链接要拒绝或等待复核，不要尝试探测它是否存在。OWASP 指出仅靠域名 allowlist 仍不能抵御 DNS rebinding，建议验证解析到的 IP 并确保 HTTP client 连接到已验证地址；本章只把这个作为架构防御要求，不展开绕过方法。

**图示审查**：图 9-3 显示从 HTML 提取链接，图 9-10 显示可插拔下载器与监控模块；OCR 能识别组件名，但无法证实连接方向。两图没有显示目标范围验证、redirect 再验证、网络隔离、无凭据身份或资源配额，因此加入问题。箭头均需人工复核。

![图 9-10](../markdown/assets/p147-img01.png)

**名词先看懂**：
- **SSRF**（Server-Side Request Forgery）：服务端按不可信输入发起请求，可能接触到原本不应开放给调用者的网络位置。
- **受控 egress**：把下载器出站流量限制在网络策略允许的目的范围。
- **DNS rebinding**：同一域名的解析结果可能变化；校验域名字符串本身不足以约束最终连接地址。
- **解析器沙箱**：限制 HTML、图片等解析模块可用的 CPU、内存、文件与网络资源。

**可选方案**：三类框架。**解决它**：在调度、HTTP client 和网络 egress 三层校验目标；每次重定向重新校验。**绕开它**：将 downloader 放在隔离网段，经专用出站代理访问许可目标。**消除它**：固定授权站点用正式 API/Feed，不从任意页面递归扩展目标。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 目标 allowlist + egress policy + redirect revalidation | 业界通用（主流） | 解析 URI、校验授权范围和最终网络目的地，下载器无内网凭据 | 目标变更需更新策略；验证逻辑要覆盖所有 handler | 面向公网运行的 crawler |
| 独立 fetch proxy / sandbox | 业界通用（特定场景） | 下载器只连隔离代理，parser 在资源受限环境运行 | 增加运维与网络跳数 | 多租户或处理不可信内容 |
| 仅在 URL 字符串上做前缀检查 | 不推荐 | 用字符串判断是否允许 | 不能覆盖重定向、解析差异或 DNS 变化 | — |
| 任意页面链接都直接交给 worker | 不推荐 | 无授权范围和 egress 策略 | 形成不可审计的出站请求路径 | — |

**⭐ 最佳实践**：把下载 worker 当成受限的数据处理器，而不是拥有通用网络权限的浏览器。业务先提供允许的目标范围；Frontier 对新链接做 URI 解析和 scope 检查，HTTP client 在连接时检查最终解析地址，redirect 每一跳重复相同策略，egress 层再强制限制网络去向。worker 不持有数据库、云平台或内部服务凭据；解析器对响应字节、解压后大小、CPU 时间和内存设置上限。插件按内容类型分开运行，新增插件不能自动扩大网络权限。若检查无法确定，返回「需复核」并停止该任务，而不是试着连一次。OWASP 的 DNS rebinding 说明提醒我们域名 allowlist 不够，因此系统必须约束实际连接目的地。谁来做：策略服务定义 scope，调度器过滤 URL，fetch proxy 约束连接，sandbox 限制解析；日志只记录必要的决策结果。此设计只支持经授权的抓取，不用于绕开站点限制。

**伪代码**（安全目标检查，仅描述防御边界）：

```text
函数 获取许可请求(url, redirect_chain):
    若 url.scheme 不在允许协议: 返回 拒绝
    parsed := 标准URI解析器(url)
    若 parsed.authority 不在授权范围: 返回 拒绝
    若 redirect_chain 超过配置上限: 返回 终止
    targets := 受控DNS解析(parsed.host)
    若 targets 不满足出站网络策略: 返回 拒绝  # SSRF 防护失败即关闭
    连接 := 只连接到已验证的目的地址
    响应 := 下载器请求(连接, 无内部凭据, 最大字节数)
    若 响应是redirect: 对新目标重新执行本函数
    若 响应超过字节/时间预算: 中止并记录原因
    返回 在沙箱中解析(响应, CPU与内存上限)
```

**延伸阅读**：[OWASP SSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)、[RFC 3986](https://www.rfc-editor.org/rfc/rfc3986.txt)。

## 问题 8：持久化 Frontier 还要定义失败语义

**书中在哪**：p.145「Storage for URL Frontier」；p.146「Save crawl states and data」；p.149–150 wrap-up；图 9-8、9-9。

**问题是什么**：书指出数亿个待抓 URL 不能都放内存，也不能只放慢磁盘；采用磁盘队列加内存 buffer，并建议保存 crawl state 以便故障后恢复。这说明了存储位置，却没有回答任务在 worker 崩溃时处于什么状态：如果任务已从队列删除但还没存内容，就会丢页；如果下载完成但尚未确认队列，就可能重复执行。分布式 crawler 通常要接受任务至少可能重复，靠幂等状态更新和内容指纹安全重试，而不能假设 exactly-once 网络抓取。

失败处理还要有界。临时 DNS/HTTP 错误可以退避重试；robots 5xx/network 不可达要停止该站；格式不支持或超预算要隔离；持续失败的 URL 不能无限占住队列。worker 领取任务时需要租约或可恢复 claim，worker 崩溃后租约到期才允许重新排队。ack 的顺序要保证持久记录先于任务删除。队列接近容量上限时，应对新发现施加背压或暂停低优先级来源，而不是耗尽内存。Scrapy Jobs 文档将 scheduler 队列和 duplicate filter 都持久化，并支持干净停止后恢复，是一个现代实现例；它并不替代多集群租约与数据恢复设计。

**图示审查**：图 9-8 只标出两级队列和 worker；图 9-9 表示多 downloader 分布；图中 OCR 不含 ack、租约、检查点、退避、队列满或 worker 崩溃路径。书 p.146 只说保存状态，没有定义恢复时是否重复执行。所有箭头需人工复核。

**名词先看懂**：
- **Durable frontier**：待处理 URL 及状态在进程退出后仍能恢复。
- **Lease / 租约**：任务领取方在有限时间拥有处理权；过期后可以重新分配。
- **幂等**：同一个 URL 的重复处理不会产生重复内容或破坏最终状态。
- **Backpressure**：下游队列或存储过载时限制新任务进入，优先保证已领取任务有序完成。

**可选方案**：三类框架。**解决它**：持久队列、租约、检查点、幂等写和有限重试。**绕开它**：发生故障时暂停新发现，先恢复持久状态，再逐步恢复抓取。**消除它**：只在一次性授权任务中使用可重建的临时队列，并在任务结束后验证完整性。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 持久 Frontier + lease + 幂等 sink | 业界通用（主流） | 领取可过期、写入可重放、成功后再确认任务 | 需要设计状态迁移与幂等键 | 长期分布式抓取 |
| Scrapy JOBDIR 类本地恢复 | 业界通用（特定场景） | 持久待处理请求和去重状态，干净停止后续跑 | 不等于跨集群协调；目录不能混用 | 单 crawler / 单机 job |
| 仅内存队列 | 过渡方案 | 重启后从 seed 重建 | 已抓取状态和任务可能丢失、重复 | 短期开发任务 |
| 无上限重试、无队列背压 | 不推荐 | 失败 URL 不断重入，继续接收新链接 | 故障会转为资源耗尽 | — |

**⭐ 最佳实践**：将抓取任务建模为明确状态机：queued→leased→fetched→stored→done，失败进入带类别、次数和下次重试时间的 delayed 状态；无法自动恢复的进入 quarantine。worker 先持久化响应与内容引用，再提交 URL 状态并 ack 任务；重复执行时用 URL key 与内容指纹保证幂等。租约设置过期时间，worker 崩溃时允许恢复；重试次数、总时长和队列容量都有上限。队列接近上限时先削减低优先级的新发现，不丢失 robots、授权和到期状态。运行指标至少按策略域观察队列年龄、在途请求、429/5xx、超时、重试率、解析失败、重复率、字节流入和 freshness。谁来做：Frontier 存状态并发放租约，worker 抓取并报告结果，存储确认后才 ack，运维通过暂停/恢复开关控制范围。适用前提是系统需要跨重启继续运行；一次性小任务可用更简单的本地 JOBDIR。

**伪代码**（持久任务、幂等写与失败路径）：

```text
函数 处理任务(task):
    lease := Frontier.领取并持久化租约(task, 期限)
    若 lease 失败: 返回 忙碌
    response := 按授权与robots策略抓取(task.url)
    若 response 是临时错误:
        Frontier.延后(task, 有界退避(task.failures)) # worker 不无限循环
        返回 失败已记录
    若 response 超预算或不可解析:
        Frontier.隔离(task, 原因); 返回 需复核
    blob := ContentStore.幂等写入(task.url, 指纹(response.body))
    若 blob 持久化失败: 保留租约可恢复状态并报警
    Frontier.标记完成并ack(task, blob.ref)          # 数据成功后才确认队列
    若 Frontier.接近容量上限: 暂停低优先级新发现 # 背压，不扩大负载
```

**延伸阅读**：[Scrapy jobs: pausing and resuming crawls](https://docs.scrapy.org/en/latest/topics/jobs.html)、[本书第九章 p.145–146](../markdown/System%20Design%20Interview%20by%20Alex%20Xu.md)。

## 60 分钟口述脚本

按第三章四步框架走：理解问题、提出高层设计并获得认可、深入设计、收尾。以下 20 个话术检查点用于面试时间盒，不是必须逐字背诵的答案。

| # | 时间 | 阶段 | 说 / 画 / 检查什么 |
|---:|---|---|---|
| 1 | 0–1 | 澄清 | 问爬取用途：索引、归档还是监控？ |
| 2 | 1–2 | 澄清 | 问哪些站点已获授权，种子 URL 从谁提供？ |
| 3 | 2–3 | 澄清 | 问只抓 HTML 还是也抓 PDF/图片，是否执行 JavaScript？ |
| 4 | 3–4 | 澄清 | 问月页量、峰值系数、平均响应大小、存储年限与 freshness SLO。 |
| 5 | 4–5 | 澄清 | 问 robots 失败、站点限速和数据删除怎么处理；答不出时明确保守假设。 |
| 6 | 5–7 | 高层图 | 先画 Seed/Scope → Frontier → Scheduler → Downloader → Parser → Content/URL Storage。 |
| 7 | 7–8 | 高层图 | 在 Downloader 前加 robots gate、每站预算与受控 egress。 |
| 8 | 8–9 | 高层图 | 画出 URL Ledger 与 Content Fingerprint 两个独立状态。 |
| 9 | 9–10 | 高层图 | 标出失败回队列、租约、暂停站点与背压箭头；承认需人工核图。 |
| 10 | 10–12 | 估算 | 复算 10 亿页 / 30 天 = 386 页/s，2×峰值约 772 页/s。 |
| 11 | 12–14 | 估算 | 明确 500k 是 bytes 还是 KiB；按十进制给出 500 TB/月、30 PB/五年 raw。 |
| 12 | 14–15 | 估算 | 用平均延迟 × 峰值页率估在途请求，再受每站预算约束。 |
| 13 | 15–24 | Deep dive 1 | 讲 Frontier：优先级、aging、公平份额、每 seed 预算与 spider-trap 隔离。 |
| 14 | 24–28 | Deep dive 1 | 讲分布式 politeness：同策略域共享预算，不是每 worker 各限一次。 |
| 15 | 28–34 | Deep dive 2 | 讲 robots：不是授权；4xx MAY、5xx/network complete disallow、24h cache、Crawl-delay 非 RFC 指令。 |
| 16 | 34–40 | Deep dive 2 | 讲 dedup：URL identity、内容 fingerprint 和 revisit 状态分开；重复正文仍可能有新链接。 |
| 17 | 40–45 | Deep dive 2 | 讲 fetch safety：授权 scope、redirect 再校验、受控 egress、解析资源上限。 |
| 18 | 45–51 | 故障 | 讲持久任务、租约、幂等落库、有界重试、隔离队列与背压。 |
| 19 | 51–56 | 观测 | 给出队列年龄、站点请求速率、错误率、重复率、存储增长与 freshness 指标。 |
| 20 | 56–60 | 收尾 | 总结取舍：吞吐服从礼貌预算；复用正文不丢 URL；robots 不替代授权；按 scope 渐进扩容。 |

## 最佳实践速查表

| 场景 | 用什么 | 关键动作 | 依据 |
|---|---|---|---|
| 容量 | pages/s + bytes/s + raw storage 分开算 | 标记十进制/二进制、重访、峰值、保留和副本假设 | 本书 p.135；Python 独立复算 |
| Frontier | 分级队列 + aging + 每 seed 预算 | 监测低优先级等待时间与异常增长 | 本书 p.140–145、p.148 |
| 礼貌 | 每策略域共享并发与间隔预算 | 多 worker 不得各自放大总速率 | Scrapy settings / AutoThrottle |
| robots | RFC 9309 + 明确授权范围 | 4xx 与 5xx 分开；`Crawl-delay` 不标成 RFC 要求 | RFC 9309 §1、§2.2.4、§2.3、§2.4 |
| 去重 | URL ledger + Content fingerprint + revisit queue | Bloom 阳性做精确查询；重复页面仍可提取新链接 | RFC 3986 §6.2；本书 p.136–139 |
| Freshness | 价值/变化率驱动的 due queue | 失败时间与最近成功时间分开存 | 本书 p.144–145 |
| 抓取安全 | scope + 受控 egress + redirect revalidation | worker 无内部凭据，parser 有字节/时间/内存上限 | OWASP SSRF Prevention |
| 恢复 | durable task + lease + 幂等 sink | 内容落盘后 ack，重试有上限，队列满时背压 | Scrapy jobs；本书 p.145–146 |

## 第二遍重读

### 每题的漏网方案（第一版没想到的）

| # | 漏网方案 / 检查点 | 类别 | 第一版的缺口 |
|---|---|---|---|
| 1 | 把平均下载延迟乘页率估在途并发；将响应体与协议开销拆开 | 解决 | 第一版容易只报 storage 与 QPS |
| 2 | 给低优先级最低份额并做 aging；将 spider-trap 预算拆成深度、字节、页面数、时间 | 解决 | 第一版容易只提 URL 长度 |
| 3 | 多 host 共用后端时由运营配置分组，不用 IP 盲目合并 | 绕开 | 第一版把 host 等同单个 server |
| 4 | 4xx 的 RFC MAY 与「本产品授权策略」分开 | 消除 | 第一版可能把 404 当作许可 |
| 5 | duplicate 页面仍可新增 URL 边；内容 blob 复用但保留多个 URL 记录 | 解决 | 第一版把 content seen 当整页结束 |
| 6 | one-off archive 可关闭重访；freshness SLO 改变后才加 due queue | 消除 | 第一版默认持续重爬所有 URL |
| 7 | 校验重定向每一跳与最终连接目的地；域名 allowlist 单独不够 | 解决 | 第一版只检查抽取的 URL 字符串 |
| 8 | worker 租约过期重放，数据落库后再 ack | 解决 | 第一版写了保存状态但没写顺序 |

### 我还没想透的问题

1. **同一企业的子域名如何共享礼貌预算**：没有站点所有者提供的映射时，按 eTLD+1 合并会误伤共享托管，按 hostname 则可能对同一服务发出多份预算。
2. **内容去重的可接受误判代价**：是否只识别字节完全相同，还是允许正文抽取后的近似相似；误合并会丢掉哪些链接与更新时间？
3. **跨集群 lease 的最长安全时间**：下载延迟长尾、暂停恢复和时钟漂移如何影响租约过期后的重复抓取？
4. **Robots 4xx 的产品默认策略**：RFC 允许访问，但哪些授权证据足以让公开 crawler 继续？
5. **更新率估计的冷启动**：新 URL 没有历史时，如何分配首次重访时间而不挤占新发现任务？
6. **目标站点要求紧急撤回时的传播时间**：暂停规则如何跨 Frontier、正在下载的 worker 与缓存快速生效？
7. **近似重复正文的索引质量与成本**：需要多大抽取与指纹计算预算，是否会影响抓取延迟？
8. **5 年内容恢复演练的 RTO**：30 PB raw 下，冷存储恢复、元数据索引重建和 URL 关系重建分别需要多久？

## 附录：未核实与人工复核

| 编号 | 结论 | 处理 |
|---|---|---|
| U01 | 已核；书中取整合理，500k 单位仍需题目澄清 | 正文标十进制/二进制两种容量，不称算错 |
| U02 | RFC 9309 原文已核 | 正文逐条写标准语义并与运营策略分开 |
| U03 | Crawl-delay 不由 RFC 9309 定义 | 正文称非规范扩展，按具体 parser 验证 |
| U04 | Scrapy 官方文档已核；不外推为全行业机制 | 正文标为一个现代实现实例 |
| U05 | 书目可核；Mercator 页面 403、survey PDF 404 | 不用其内部机制支撑正文结论 |
| U06 | 「29%」来源未核 | 不复述百分比 |
| U07 | OWASP SSRF 与 RFC 3986 内容已核 | 只写防御架构，不写探测或绕过方法 |
| U08 | 需人工复核图中箭头和表 9-1 低置信度行 | 不依据 OCR 猜方向/单元格 |
| U09 | RFC 3986 normalization 边界已核 | 与 content dedup 分开 |
