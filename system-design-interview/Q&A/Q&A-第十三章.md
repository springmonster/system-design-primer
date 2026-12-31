# Q&A-第十三章：设计搜索自动补全系统

> 配套书：`System Design Interview by Alex Xu` 第十三章 DESIGN A SEARCH AUTOCOMPLETE SYSTEM，PDF 物理页 200–219；PyMuPDF 书签与首末页文本确认 p.200 为第十三章起始、p.220 为第十四章起始。Markdown 源码行 3331–3665。
> 素材与查证：`Q&A/.scratch/第十三章-fragments.md`；`Q&A/notes/第十三章-查证-估算与Unicode.md`、`第十三章-查证-索引与生产实现.md`、`第十三章-查证-客户端安全与新鲜度.md`；`Q&A/notes/第十三章-术语沉淀.md`。
> 章节类型：整机类 + 估算 + Unicode/安全/搜索索引。外部链接状态与正文双通道记录在以上查证文件中，日期 2026-12-31。Facebook 参考链接返回 403；书中 p.201 的 100ms 只作为场景输入，不当成现行行业标准。
> 图示限制：原书插图只审查父会话 OCR 与几何坐标、Markdown 正文，没有看图或渲染图像。OCR confidence=1.00 不是目视确认；表中明确标了仍需人工复核处。

## 怎么读这篇文档

本章最值得保留的主线是“离线收集 query → 聚合频率 → 建立前缀索引 → API 返回 top-5”。书给出了 Trie 和每节点 top-k 的方向，但没有替你回答几个生产问题：p.202 的 20 bytes 是 ASCII 假设而非 Unicode 通用值；top-k 在多 shard 如何精确合并；周快照如何兼顾突发趋势；过滤层失效时怎样不泄露私有/不当词；IME 组合和乱序响应如何处理。书中算出的约 24k 平均 QPS、48k 峰值是粗估，上下文明确是 10M DAU 与“每个字符一个请求”，不能直接变成机器数。下面按八个问题逐项补足；文内所有容量、窗口、SLO 示例数值都标为本文假设。

## 一句话结论速查

| # | 书中遗留问题 | ⭐ 最佳实践 |
|---|---|---|
| 1 | 产品需求未涵盖个性化、隐私、新鲜度和 API 预算 | 先约定公共/个性化候选、排名、K、时效及端到端 SLO，再定组件 |
| 2 | ASCII 存储估算不能推广到 UTF-8，索引容量被忽略 | 先复算请求与唯一 query，再用 UTF-8 byte histogram + 行/索引/副本测容量 |
| 3 | Trie 复杂度只算读路径，不算 top-k 的内存和更新 | 本书场景先评估有权重的 FST completion；严格定制再自建版本化 Trie/FST |
| 4 | 图 13-15 未解答跨 shard exact top-k | query 先完整聚合并定义 shard 所有权；跨片时 fanout 和全局 merge，必要时明确近似 |
| 5 | 周快照不能回答热点突发 | 长期基线 + 短 TTL trending overlay，成功构建后版本化原子切换 |
| 6 | 内容过滤不等于 ACL，query/缓存/日志都有隐私边界 | 服务端每请求授权；deny-list 版本快失效；私有建议不进共享缓存、原始敏感词不进日志 |
| 7 | Unicode、IME 与迟到响应未处理 | 明确规范化/长度单位；组合完成后请求；AbortController + request sequence 防旧响应覆盖 |
| 8 | 100ms 没有预算拆分，组件失败没有一致降级 | 定义 latency/freshness SLI；旧快照只在安全且未过期时用，超预算就空建议而不是拖慢主搜索 |

## 名词与缩写速查

| 术语 | 白话解释 | 参考 |
|---|---|---|
| Trie / 前缀树 | 共享相同开头的字符串路径；走到某节点就是一个前缀 | [书 p.207–210](../markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-13-design-a-search-autocomplete-system) |
| FST | 可压缩共享状态的有限状态转换结构，可作为补全索引 | [本章索引查证](notes/第十三章-查证-索引与生产实现.md) |
| Completion suggester | 搜索引擎基于已索引候选执行快速字首建议 | [Elastic](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-suggesters#completion-suggester) |
| Edge n-gram | 索引阶段把词的若干开头长度预先展开为 token | [OpenSearch](https://docs.opensearch.org/latest/search-plugins/searching-data/autocomplete/) |
| `search_as_you_type` | 面向多词、末词前缀和部分 infix 的搜索字段 | [OpenSearch](https://docs.opensearch.org/latest/search-plugins/searching-data/autocomplete/) |
| Unicode code point / grapheme cluster | 编码值与用户感知“一个字符”不是同一计数单位 | [UAX #29](https://www.unicode.org/reports/tr29/) |
| UTF-8 | Unicode 文本在线路/存储中的变长字节编码 | [RFC 3629](https://www.rfc-editor.org/rfc/rfc3629.txt) |
| NFC / NFKC | Unicode 两种规范化；后者还会折叠一些兼容性差异 | [UAX #15](https://www.unicode.org/reports/tr15/) |
| IME composition | 输入法将多个按键暂存为一段待确认输入的过程 | [MDN compositionstart](https://developer.mozilla.org/en-US/docs/Web/API/Element/compositionstart_event) |
| Debounce / 防抖 | 输入停止一小段时间才发一次请求；减少流量但增加等待 | 本文实现假设 |
| SLO / QPS / DAU | 服务目标 / 每秒请求数 / 日活用户 | 见 [GLOSSARY.md](../GLOSSARY.md) |

## 图示审查表

| 图/表 | 页码与 OCR 确认内容 | 问题 / 影响 | 判定与人工复核 |
|---|---|---|---|
| [图 13-1](../markdown/assets/p200-img01.png) | p.200，搜索框输入 dinner，出现 dinner ideas、recipes、near me 等候选 | 只展示公共建议 UI；举报入口没有连到审核、撤回路径 | OCR 图标标签乱码；审图不判图标形状 |
| [图 13-2](../markdown/assets/p203-img01.png) | p.203，twitch/twitter/twillo 输入后更新 Query Frequency 表 | 没有去重、机器人过滤、身份、批处理边界或计数修正 | OCR 字段可读；不推断写入箭头 |
| [表 13-1](../markdown/assets/p204-img03.png) | p.204，query/frequency 示例数据 | 频次是累计还是窗口值不清 | 表标签可读 |
| [图 13-3](../markdown/assets/p204-img02.png) | p.204，`tw` 对应热门候选列表 | 展示 top 5，不展示并列顺序或时效 | 标签可读 |
| [图 13-4](../markdown/assets/p204-img01.png) | p.204，prefix `LIKE`、frequency 降序、LIMIT 5 的 SQL | 只适合小集；索引、collation、匹配范围排序都未说明 | OCR SQL 可读 |
| [表 13-2](../markdown/assets/p207-img01.png) / [图 13-5](../markdown/assets/p207-img02.png) | p.207，tree/try/true/toy/wish/win 频次与 Trie 分支 | 只画结构，没有非英语字符、边界/终端标志 | 标签可读；分支按坐标辅助确认 |
| [图 13-6](../markdown/assets/p208-img01.png) | p.208，Trie 终端节点带频率 | 不清楚频率统计窗口和更新策略 | OCR 可读 |
| [图 13-7](../markdown/assets/p209-img01.png) | p.209，从 `tr` 找 tree/true/try 并取 top-2 | 展示完整子树枚举；书的 c 同时像是“单节点孩子数”和“子树候选数”，复杂度表达容易误读 | OCR 有 top-2；子树语义由正文交叉核对 |
| [图 13-8](../markdown/assets/p210-img01.png) | p.210，节点存 top 结果数组 | 省遍历成本但每 prefix 复制候选，权重变化要更新祖先 | 候选数组分组不清，需人工复核，不据 OCR 改书值 |
| [表 13-3](../markdown/assets/p211-img01.png) / [图 13-9](../markdown/assets/p211-img02.png) | p.211，日志样例和 Analytics Logs→Aggregators→Workers→Trie DB/Cache | 未画队列重放、迟到事件、原子切换、构建失败、版本回滚；每周快照可能陈旧 | 组件文字 OCR 可读，箭头触发方式不完全确认 |
| [表 13-4](../markdown/assets/p212-img01.png) | p.212，按周聚合频数 | 未定义窗口边界、迟到修正、衰减与保留期 | 日期/数字 OCR 可读，行关系谨慎处理 |
| [图 13-10](../markdown/assets/p213-img01.png) | p.213，Trie 节点映射到 KV key/value | 每 prefix 一个 key 仍有 key 数/值大小/更新代价，KV 只是换了存法 | OCR 数组换行有歧义 |
| [图 13-11](../markdown/assets/p214-img01.png) | p.214，用户、LB、API、Trie Cache、Trie DB | 故障分支、旧快照、回填和超时未画全 | 箭头 OCR 不完整，需人工复核 |
| [图 13-12](../markdown/assets/p215-img01.png) | p.215，Google DevTools 请求及 cache-control 响应头 | 2019 单次样本不能代表当前策略；请求字段不完整，是否用户级缓存不明 | URL/OCR 有乱码；不外推 |
| [图 13-13](../markdown/assets/p216-img02.png) | p.216，beer 频次变化后更新节点和祖先候选 | 未画并发、窗口衰减、计数下降或构建失败 | 数组细节需人工复核 |
| [图 13-14](../markdown/assets/p216-img01.png) | p.216，Filter Layer 置于 Trie Cache 查询之前 | 异步删数据到下次 rebuild 有陈旧窗口；过滤器自身故障如何 fail closed 未交代 | OCR 能确认标签，箭头方向需人工复核 |
| [图 13-15](../markdown/assets/p217-img01.png) | p.217，Shard map manager 与多 shard 查找步骤 | prefix 跨范围时的 fanout/全局 top-k merge、映射切换、热 shard 故障未画 | 路由箭头需人工复核；不补猜测拓扑 |

**图审计总数**：19 个嵌入图片对象均有 OCR 分节，对应图 13-1–13-15 和表 13-1–13-4。PDF p.218–219 无嵌图。图 13-8、13-11、13-12、13-13、13-14、13-15 的局部标签、字段或箭头仍需人工复核；全章未目视原图。

## 问题 1：需求不只是“打字就返回 5 个词”

**书中在哪**：p.200–203 的问题澄清、Requirements 和初始估算；图 13-1。书把匹配限定为查询开头、结果数设为 5、按历史频率排序、不支持拼写纠正、假设英语小写字母；用户规模设为 10M DAU。p.201 采用不到 100ms 的目标并引用 Facebook Engineering 参考 [1]，但该链接当前返回 403，所以此处只把它当书给定的面试目标。

**问题是什么**：这组约束适合回答“公共热门搜索词如何补全”，并不等于真实产品已经定义清楚。排序到底是全站历史频率、近一周频率、当前国家热度，还是用户自己的历史？相同前缀是否给所有人一样的候选？query 是否可能含医疗、财务、工作机密等敏感词？当候选词有冒犯/违法内容时，系统是过滤、降权还是完全不记录？这些决定候选集、缓存粒度、日志策略和时延。把这些问题先问出来，比一开始争论 Trie 还是 Redis 更重要。

图 13-1 只是一个输入框截图 OCR，且有“举报不当预测”的入口；图中没有从举报到审核、撤回、缓存失效的后台流程。面试时可以先确认它只展示公共匿名建议，还是会展示私有/个人建议；二者的权限和缓存要求完全不同。建议把 API 契约说清楚：输入是当前完整前缀和语言/地区；输出最多 K 个候选、排名版本、是否为部分结果；没有匹配时返回空数组，不阻塞正式搜索提交。书的“前缀匹配”也不是“任意位置匹配”：如果产品要求输入第二个词或中间词，底层索引和排序会变。

**图示审查**：图 13-1 提供公共候选 UI 的正例，但未表示用户身份、地域、报告处理或隐私边界。原书 Markdown 也没有把举报入口连接到图 13-14 的过滤层；这属于正文补充的运维闭环，不是 OCR 能证明的连线。

![图 13-1](../markdown/assets/p200-img01.png)

**名词先看懂**：
- **top-k**：按已经约定的排名顺序，最多返回 K 条候选；书中 K=5。
- **公共建议**：同一语言/地区看到相同候选，不使用用户私有历史。
- **个性化建议**：排名或候选受用户、租户权限或个人历史影响，缓存和授权都要以身份为边界。
- **SLO（Service Level Objective，服务级别目标）**：衡量体验的目标数值，必须说明是浏览器端到端还是 API 服务端。

**可选方案**：先按三类想。**解决它**：澄清并实现 `公共热门词 / 地区热门词 / 用户私有词` 的候选合并与排名；**绕开它**：首版只支持公共前缀，私有历史不进入建议；**消除它**：对敏感搜索页关闭自动补全，只在用户提交后检索。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 公共历史频率 top-5 | 业界通用（主流） | 对已聚合 query 计数，按 prefix 返回固定 K | 不能反映个体意图，热点会有时间滞后 | 搜索引擎、商品公共词 |
| 地区/语言分层 | 业界通用（特定场景） | 每种 locale/region 独立统计或加权 | 词典和缓存副本增加；需明确地域来源 | 多语言、跨国服务 |
| 用户个性化 | 业界通用（特定场景） | 权限过滤后加入个人历史/偏好 | 身份缓存高基数，隐私和撤权复杂 | 登录产品、工作区搜索 |
| 禁止自动补全 | 业界通用（特定场景） | 敏感页面只在提交后执行搜索 | 少了减少输入的便利 | 医疗、金融或敏感内部检索 |

**⭐ 最佳实践**：面试先口头复述一个可验证的最小版本：“只做公共、精确前缀、每种语言/地区独立热榜、最多 5 条、不做拼写纠正；用户私有词不混入公共 Trie；服务端端到端目标沿用题目给的 100ms，但需要拆出网络与索引预算。”若面试官确认个性化或实时性，再扩展设计。这个顺序能避免把业务歧义藏进缓存 key。查询词是用户输入，不应默认可无限留存；记录策略要先和产品隐私要求一致。此处“100ms”是书中目标，不是普遍 SLA。

**伪代码**：

```text
函数 自动补全(输入, 主体, locale):
    若 输入为空: 返回 200空列表
    若 UTF8Bytes(输入)超过允许上限: 返回 400
    若 主体无权访问该词典: 返回 403                 # 权限先于缓存读
    规范前缀 := 按 locale 生成检索 key(输入)          # 保留原文用于显示
    候选 := 词典.查前缀(规范前缀, K=5, locale)
    若 词典超时: 返回空候选 + degraded=true           # 不拖慢正式搜索
    安全候选 := 过滤当前撤回版本(候选, 主体)
    返回 安全候选, snapshot_version
```

**延伸阅读**：[书第十三章 p.200–203](../markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-13-design-a-search-autocomplete-system)、[OpenSearch Autocomplete](https://docs.opensearch.org/latest/search-plugins/searching-data/autocomplete/)、[Elastic completion suggester](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-suggesters#completion-suggester)。

## 问题 2：QPS 算得差不多，字节和总容量还没有算完

**书中在哪**：p.202 “Back of the envelope estimation”；表 13-3/13-4（p.211–212）展示日志和周聚合的数据形态。

**问题是什么**：按书中假设重算：1,000 万 DAU × 10 次完整搜索 = 1 亿次完整搜索/日；每个 query 20 个输入字符、每字符一请求，则 20 亿次补全请求/日，平均 23,148 QPS，峰值乘 2 是 46,296 QPS。书写约 24k 和 48k 是粗略取整，不是算错。新 query 的原始 ASCII 文本是 1 亿 ×20%×20B=4 亿 bytes/日，即 0.4 十进制 GB/日；十年 1.46TB。问题在“20B”只对 ASCII 成立，且这不是 Trie/倒排索引实际占用。

按示例假设 20 个 Unicode scalar values/完整 query，UTF-8 的示例可能分别是 ASCII 20B、CJK 60B、四字节标量 80B。按 2,000 万条新字符串/日，十年原始文本约 1.46、4.38、5.84TB。不要把 grapheme cluster 直接当 code point 或 bytes：一个视觉字符可能由基础字符和组合符号构成，emoji 也可能由多个 code points 组成。请求数由输入事件、IME 和 debounce 决定，不会因为 UTF-8 字节变多就自动增加；但网络请求的 query payload 会变长。若每个 20 字符 query 都发 1…20 字符所有前缀，平均累计 210 字符/次，1 亿次/日就是 21B ASCII bytes，示例按 CJK 三字节为 63GB/日，不含 HTTP/TLS 开销。

还有一个语义陷阱：书中的 20% “new query”应理解成每天新增 2,000 万个唯一字符串，才可乘以字符数估存储；如果只是“新输入事件”而非唯一字符串，重复 query 会让估算过高。反过来，若 2,000 万唯一 query 每天持续 10 年且永不淘汰，就是 73B distinct strings，不可能仅靠 1.46TB 原始字符推断索引够用。还要测每种语言的字节直方图、每个 query 的频次字段、词典数量、Trie/FST 构建峰值、日志保留、复制、压缩、快照回滚以及双版本发布时的额外内存。没有目标机压测数据就不能从 QPS 直接报机器数。

**图示审查**：p.202 的主要数字是文字，不是图；表 13-3/13-4只举了少数日志/周频次值，未提供编码字节、索引、压缩或副本成本。图表样例不能被当成容量实测。

**名词先看懂**：
- **UTF-8 byte**：字符串传输/存储字节；一个 Unicode scalar value 可占 1–4 bytes。
- **Code point**：Unicode 编码空间中的编号；**grapheme cluster** 是用户感知字符的近似单位。
- **唯一 query**：去重后的完整搜索字符串，和 query 请求次数不同。
- **峰值系数**：峰值 QPS 除以平均 QPS；书假设为 2。

**可选方案**：估算的三类框架：**解决它**：按 UTF-8 bytes、索引和副本逐项测；**绕开它**：客户端 debounce、最短前缀阈值、只采样最终 query；**消除它**：不存全文日志，只保留脱敏/聚合计数，缩小存储对象。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| UTF-8 byte histogram + 真索引压测 | 业界通用（主流） | 统计各语言分布并对目标 engine 构建/查询/发布压测 | 需要有代表性脱敏数据和保留政策 | 所有正式容量规划 |
| 每输入变化都发请求 | 过渡方案 | 依书中的每字符一请求模型估峰值 | CJK 输入法和快速键入时造成额外请求，成本高 | 面试粗算上界 |
| debounce + 最短前缀 + 客户端缓存 | 业界通用（主流） | 输入稳定后再发，复用最近前缀结果 | 参数改变交互延迟；必须处理旧响应 | 浏览器/移动端 |
| 只保留聚合数据 | 业界通用（特定场景） | 原始日志短保留或不持久化，只存窗口计数 | 难做长期审计与重新计算 | 隐私敏感、趋势需求清楚 |

**⭐ 最佳实践**：先把书中值和本文值分列：书给 DAU、完整搜索数、每字符请求和 ASCII 长度；本文测 UTF-8 query 的 P50/P95/P99 bytes、unique ratio、index bytes/entry、每 prefix 记录数、双版本 build peak。用 23.1k/46.3k QPS做基线，用真实输入事件回放修正客户端降载；对 20M 新 query/日分别按 20B、60B、80B 的示例计算只是估原始 payload，存储还要乘测出的索引膨胀、副本和快照余量。上面 60B/80B 是编码示例假设，不是各语言平均；应测生产允许的语言和文本。若出于隐私改成聚合计数，容量模型也要同步去掉原始全文日志，不能一边说不存词一边按十年原始 query 配容量。

**伪代码**：

```text
函数 估算(DAU, 搜索数, 输入单位数, 新增比例, locale样本):
    完整搜索 := DAU * 搜索数
    请求数 := 完整搜索 * 每次发请求数(输入单位数)     # 与 UTF-8 bytes 分开
    平均QPS := 请求数 / 86400
    峰值QPS := 平均QPS * 峰值系数
    唯一新增 := 完整搜索 * 新增比例
    每条Bytes := 样本.规范化后UTF8_P95_BYTES(locale样本)
    原始日存储 := 唯一新增 * 每条Bytes
    索引容量 := 原始日存储 * 实测索引膨胀倍数          # 禁止凭空填倍数
    若 样本缺语言或索引倍数未测: 标记估算不完整
    返回 平均QPS, 峰值QPS, 原始日存储, 索引容量
```

**延伸阅读**：[RFC 3629 §3](https://www.rfc-editor.org/rfc/rfc3629.txt)、[Unicode UAX #15](https://www.unicode.org/reports/tr15/)、[Unicode UAX #29](https://www.unicode.org/reports/tr29/)。

## 问题 3：Trie、FST 还是搜索引擎——要按更新与匹配语义选

**书中在哪**：p.204–210 的 SQL prefix 查询、Trie、频率字段、`tr` 子树排序和每节点缓存 top-k；图 13-3–13-8、表 13-1/13-2。

**问题是什么**：书指出对大表用 `LIKE prefix% ORDER BY frequency DESC LIMIT 5` 会成为瓶颈，然后给出 Trie。Trie 的查找路径确实只与前缀长度有关；但书前面直接遍历子树时还要看该前缀下有多少候选，排序所有候选不是 O(1)。把每个节点的 top-k 预存起来，查询才接近 O(prefix length + K)，代价是每个 distinct prefix 都保留一份候选引用，且频率变化时要沿路径更新祖先。规模估算可用 `P × K × (ID + score)`；例如本文假设 50M prefix、K=5、每条候选 12B，仅列表就 3GB，尚未算 Trie 边、文本、对象开销、副本和发布双版本。

对书中明确的“全 query 字首、K=5、周级基线更新”场景，生产起步可先用 OpenSearch/Elasticsearch completion 字段：先把已聚合的完整 query 和权重作为候选写入，查询指定 prefix 和 size=5。OpenSearch 与 Elastic 官方文档都说明 completion 以 FST 做快速 prefix lookup，结构驻内存；Elastic 给出的默认 size 是 5，并提醒跨 shard 会有协调成本，建议先从单 shard 起步，同时监控 heap。它不是免费内存：Elastic 对输入长度默认有 50 UTF-16 code points 上限；候选内容、语言/地区 context、source fetch 和 refresh 都要压测。Lucene 的 `FSTCompletionBuilder` 是进程内可控的另一条路，但官方 API 默认将权重离散进 10 个 bucket，权重相近的候选未必保留精确频次顺序，而且 builder 需要排序输入。若产品想匹配中间词或多词末词前缀，应转看 `search_as_you_type` 或 edge n-gram；它们会索引更多 token，不等同于书的完整 query 热门榜。

**图示审查**：图 13-7 画出枚举 `tr` 的整棵子树并取 top-2；图 13-8 则把候选列表放到节点上。前者耗时取决于匹配候选量和排序方式，后者将运行时成本换成内存和更新写放大。图 13-8 数组 OCR 分组不清，因此只依据相邻正文说明“节点存 top 5”，不把模糊列表作为数字证据。

![图 13-8](../markdown/assets/p210-img01.png)

**名词先看懂**：
- **FST（Finite-State Transducer，有限状态转换器）**：把候选与输出/权重编码进可共享状态的结构，适合大量前缀查询。
- **Completion suggester**：搜索引擎对预先索引的候选做快速 prefix suggestion。
- **Edge n-gram**：索引期生成词开头的多个前缀 token；最长 20 字符就可能生成近 20 个 token。
- **Search-as-you-type**：借助 shingles 和前缀索引处理多词部分输入，索引量高于单纯字首候选。

**可选方案**：三类框架：**解决它**：Trie top-k 或 completion FST 优化字首查询；**绕开它**：查询经由单个只读索引/缓存，避免每个 API 请求扫 SQL；**消除它**：若只需固定公共热词，预计算候选快照，不保存任意全文搜索索引。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| OpenSearch/Elasticsearch completion | 业界通用（主流） | 聚合后写候选和权重，按 prefix 查询 size=5 | FST 内存驻留，refresh/多 shard 有代价；复杂 ACL 需单独验证 | 字首候选、已有搜索集群 |
| 应用内构建带权 FST | 业界通用（特定场景） | 预构建带权索引，进程内读快照 | 自行维护构建、发布与恢复，权重精度按实现验证 | 离线 snapshot、需控制服务拓扑 |
| Trie + 节点 top-k | 业界通用（特定场景） | 每个节点保存 K 个候选引用 | `P×K` 空间；排名更新沿祖先传播 | K 小、词典可控、匹配语义简单 |
| `search_as_you_type` / edge n-gram | 业界通用（主流） | 索引期生成多个 token/shingle，再按相关性排序 | 索引膨胀，不自然等于频率榜单 | 需要多词/infix 或常规全文相关性 |
| SQL 前缀扫描 | 过渡方案 | 小表上 prefix 索引或 LIKE 查询 | 热前缀下需读/排序大量匹配行 | 原型、小字典 |

**⭐ 最佳实践**：给本题一个明确而可验证的默认：若团队已有 OpenSearch，先选 **单逻辑 shard 的 completion 字段 + 预聚合 query 频次 + size=5** 做基准；这能匹配书的精确字首和 K，且官方 API 默认值相同。单 shard 是起步建议，不是无限容量方案。压测到 heap、构建时间或更新 SLA 不满足时，再切成分区 FST/Trie snapshot；若需要中间词匹配，再改 `search_as_you_type` 并为新增索引空间付费。不要把 FST 的 fast prefix lookup 描述为能替代 query 聚合、分片一致性、ACL 或实时趋势。

**伪代码**：

```text
函数 建立候选索引(频率快照, locale, version):
    候选 := 聚合相同规范query(频率快照, locale)
    移除空串、超长串和已撤回项
    若 候选数量超过预算: 返回 构建失败，不发布
    索引 := 新建completion索引(version, shards=1)       # 先压测单逻辑shard
    对每个 query in 候选:
        写入(input=query, weight=有界整数频率(query))
    refresh(索引)
    若 抽样prefix的top5或heap检查失败: 删除新索引并告警
    返回 已校验版本                                  # 原版本仍服务
```

**延伸阅读**：[OpenSearch Autocomplete](https://docs.opensearch.org/latest/search-plugins/searching-data/autocomplete/)、[Elasticsearch completion field](https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/completion)。

## 问题 4：图 13-15 的分片路由不等于全局精确 top-k

**书中在哪**：p.217「Scale the storage」与图 13-15；书按历史 query 分布划分前缀区间，并用 shard map manager 决定数据在哪个 shard。

**问题是什么**：按首字母切分简单，但各字母热度不同；书提出依据历史分布调整范围，这是负载均衡方向，不是完整的 top-k 算法。比如 `a` 被继续拆成 `aa–ag`、`ah–an` 等范围，那么查询前缀 `a` 需要问多个 shard；`ab` 若完全落在一个 shard 才能单点读取。更关键的是，跨片只收每片 top-K 是否精确，取决于每个 query 的频次有没有先汇总完整。若同一个 query 的 count 分散在多个 shard，每片局部 top-1 可能都看不到它，但它的全局总数可能最高。本文反例：三片各有 alpha=4，且分别由不同 query 得本地 top-1 为 A=5、B=5、C=5；alpha 总数 12，是全局第一却不在任一片的 top-1。

如果完整 query 的总频次先聚合到单一 home shard，且各片使用同一排名规则，那么每片取本地 top-K 后再归并，足以覆盖全局 top-K：全局前 K 的元素不可能在其 home shard 排到 K 名以外。否则要么对候选计数做全局归并并带严格上界继续扩展，要么预构建上层 prefix 的全局摘要；不能声称“每片多取 2 倍/5 倍就精确”。固定 overfetch 只是近似，如果没有分布上界或候选分值上界，就不能证明停在某个倍数安全。图上有 map manager 也不代表 map 负责候选的全局频次聚合。

**图示审查**：图 13-15 OCR 能读到“询问 shard”与“从 shard 取数据”的步骤，以及 map manager 和多个 shard；箭头具体方向与 query 是否 fanout 不能仅凭标签确认，标为人工复核。书正文讲历史负载均衡，但没有画重分片时旧映射与新映射的同时存在，也没讲 map version 和 Trie snapshot 如何保持一致。

![图 13-15](../markdown/assets/p217-img01.png)

**名词先看懂**：
- **prefix range**：一段字典序前缀区间；短 prefix 可能覆盖多个子区间。
- **home shard**：同一完整 query 的汇总计数最终归属的唯一逻辑分区。
- **exact top-k**：不仅返回 K 条，还能证明任何未返回候选都不可能排进前 K。
- **fanout + merge**：短 prefix 并行访问多个 shard，再按同一分值、并列规则归并。

**可选方案**：**解决它**：完整 query 先合并计数并定义全局排序，然后精确 merge；**绕开它**：让完整前缀子树共置到单一逻辑 shard，避免读路径 fanout；**消除它**：当前容量装得下时先不拆榜单，热点用只读副本而不是拆分同一个 query 的统计值。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 单逻辑 shard owning 完整 query count | 业界通用（主流） | 频次按 query 完整归并，prefix 查询按字典范围路由 | 短 prefix 仍可能访问多个 shard；热点范围可倾斜 | 要精确、K 固定的热榜 |
| 全部相关 shard fanout + merge | 业界通用（主流） | 各片返回局部候选，协调层按统一 ranking 聚合/排序 | 网络尾延迟；必须保证局部候选能覆盖全局候选 | prefix 跨区间且片数适中 |
| 每片固定 overfetch | 过渡方案 | 每片返回 m>K 候选，归并后截 K | 无分布界时不保证精确；需标 approximate 并评 Recall@K | 可以接受近似的个性化/趋势层 |
| 暂不拆 shard，扩内存/副本 | 业界通用（特定场景） | 完整榜单先驻留单节点，读副本承载 QPS | 单份索引内存上限、复制和发布需规划 | 当前索引可装下、只读流量高 |

**⭐ 最佳实践**：先决定“同一完整 query 的全局频次在哪里聚合”，再定前缀路由。对于书的历史频率排名，建议每个 query 先按标准化 key 合并，再把完整权重写入唯一逻辑分区；短 prefix 跨范围时执行 fanout，协调层基于统一计数和 tie-break 规则返回结果。若要分散同一 query 的统计值，就必须设计精确候选扩展/界限证明，否则明确说近似并离线评估 Recall@5。Shard map 与索引快照要共用版本号，发布时先准备新数据与路由，再原子激活；不要先切路由再等数据迁完。

**伪代码**：

```text
函数 查全局TopK(prefix, version):
    map := 读取与version绑定的路由表()
    shards := map.匹配所有覆盖prefix的逻辑分区()
    若 shards为空: 返回空候选
    responses := 并行查询(shards, prefix, localK=5, version)
    若 任一响应超时且需求要求exact: 返回可重试错误
    若 计数已在单一home shard完整聚合:
        merged := 按全局权重合并(responses)
    否则:
        merged := 执行有上界候选扩展(responses)         # 不可证明时不得标exact
    若 merged未证明覆盖全局前5: 返回 partial=true
    返回 按权重和稳定tie-break排序(merged)[0:5]
```

**延伸阅读**：[OpenSearch completion 查询](https://docs.opensearch.org/latest/mappings/supported-field-types/completion/)、[Elastic completion suggester 的多 shard 说明](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-suggesters#completion-suggester)、[书 p.217 图 13-15](../markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-13-design-a-search-autocomplete-system)。

## 问题 5：周快照与突发趋势要分成基线和增量层

**书中在哪**：p.211–213 图 13-9、表 13-3/13-4、图 13-10；p.216 图 13-13；p.219 关于 trending（实时热门）的后续问题。

**问题是什么**：书用日志→Aggregator→Workers→Trie DB→Trie Cache 描述收集到查询的路径，并选择每周 rebuild，因为很多热门词不会每天变化；但同一章又指出新闻突发会让周级 worker 太慢。把 Trie 改成“实时写每个节点”并不能解决全部问题：一个事件可能重复到达，日志晚到时要不要改旧窗口，查询频次下降时如何从祖先 top-k 删除候选，构建中途失败时读者看到哪一版？如果只做离线全量重建，freshness 上限接近一个周；如果每个输入都更新整棵树，写放大会影响读路径。

更稳妥的是分层：长期基线由可靠日志按日/周重算；短时趋势由小窗口计数维护一个有限候选 overlay；API 合并基线和 overlay 后再排序。示例评分可以是 `base_count + λ × Σ(recent_count × e^(-age/τ))`，其中 λ 和 τ 是本文假设，必须用历史回放比较 Recall@5 和突发响应，不能从书中推导。采样会改变计数，必须在频率权重里说明采样率或将结果标为近似；客户端重试要用事件去重，否则重复请求会虚增热度。周表只证明书用了周聚合例子，不证明所有产品一周刷新就够。

**图示审查**：图 13-9 有 Analytics Logs、Aggregators、Workers、Trie DB/Cache 和 weekly snapshot 文字；没有画队列重放、窗口水位、worker 超时、build 校验、原子切换和回滚。图 13-13 展示 query 频率提高后沿祖先更新，但没有降低频率或候选跌出 top-k 的反向路径。图 13-14 过滤删除异步落库，也要随新快照发布统一版本。

![图 13-9](../markdown/assets/p211-img02.png)

![表 13-4](../markdown/assets/p212-img01.png)

**名词先看懂**：
- **基线 snapshot**：从完整日志重算的长期热度排序，构建后只读发布。
- **trend overlay**：只装最近窗口热点的轻量层，短 TTL 后过期。
- **事件时间窗口**：按事件发生时间聚合，而不是只按 worker 收到日志的时间；迟到记录需有明确处理方式。
- **原子版本切换**：新索引完整通过校验后，再一次性切换读流量指向的版本。

**可选方案**：**解决它**：实时更新 Trie 全路径；**绕开它**：周基线之外单独加趋势 overlay；**消除它**：如果产品对热点不敏感，明确采用日/周榜并移除实时 trending 要求。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 定时全量快照 | 业界通用（主流） | durable log 聚合后构建完整 Trie/FST，原子发布 | 构建延迟大，快照间隔决定陈旧上限 | 稳定公共热门词 |
| 每事件同步更新 Trie | 过渡方案 | 每次 query 更新终端与所有祖先 | 高频写放大，日志重放/并发顺序复杂 | 小字典、低吞吐原型 |
| 基线 + 短时 trend overlay | 业界通用（特定场景） | 近线窗口计数仅存近期候选，与基线合并 | 分值、去重、窗口边界更复杂 | 新闻热点或实时社交搜索 |
| 禁止实时趋势 | 业界通用（特定场景） | 定时榜单并把最大数据年龄写进产品契约 | 突发词出现较慢 | 电商目录、低变化词库 |

**⭐ 最佳实践**：选“定时基线 + 有界趋势 overlay”，且新版本必须不可变构建。worker 从固定日志范围读取，规范 query 后聚合，校验计数/候选数/采样率，构建 snapshot 并预热；通过 active version 指针原子切换，保留上一版回滚。持久日志或聚合归档应作为可重建输入，定期演练从快照/日志恢复；Trie/FST 是派生数据，不能是唯一备份。本文可用一个演示假设：基线 24h 内更新，趋势 overlay 每 5m 更新、只保留最近 15m；这些不是标准值，应通过真实热点回放和用户调研设置。若 overlay 缺失，仍可提供安全的基线候选并标注陈旧；若 deny-list 版本过期，则不能以“旧快照可用”为由返回已撤回建议。

**伪代码**：

```text
函数 构建词典(日志范围, version):
    事件 := 读取持久日志(日志范围)
    对每条 e in 事件:
        若 e.invalid 或 e.缺少授权/locale: 计入拒绝指标; 继续
        key := 规范化query(e.query, e.locale)
        若 event_id已处理: 继续                         # 重放不重复计数
        累加(基线计数, key, e.weight)
    新快照 := 构建Trie或FST(基线计数, version)
    若 校验失败或worker超时: 保留旧快照并告警
    预热新快照()
    原子设置active_version(version)
    保留上一版直到回滚窗口结束
```

**延伸阅读**：[书 p.211–219](../markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-13-design-a-search-autocomplete-system)、[Elastic completion 的 refresh/near-real-time 行为](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-suggesters#completion-suggester)。

## 问题 6：不当词过滤、私有 query 和当前 ACL 必须分开处理

**书中在哪**：p.216 “Delete”及图 13-14 的 Filter Layer；图 13-9 的查询日志；p.215 图 13-12 的请求/响应头 OCR。书提到过滤仇恨、暴力、色情或危险候选，并将删除数据异步落库、下次 rebuild 后更新数据集。

**问题是什么**：内容安全、访问权限和隐私不是同一个 filter。内容安全是全局撤回某个候选；ACL 是某个用户是否有权看到候选；隐私则决定某个输入是否可以记录、用于训练或进入共享缓存。若把 ACL 放在 top-5 之后过滤，候选不足 5 个之外，还可能泄露“有一个私有词曾排在前面”这类信息；若只在建 Trie 时过滤，权限刚被撤销时旧 Cache、CDN 或本地 snapshot 仍可能返回。图 13-14 的 OCR 显示过滤层在 API 读取侧之前，正文又说数据库物理删除是异步的、要等下一轮重建，二者之间存在陈旧窗口。应有独立的撤回版本/deny-list，而不是等整棵 Trie 重建。

公开 query 的 URL 参数也不等于可无限记录。普通词表可按产品选择经同意后的聚合分析；若 query 可能含账户名、医疗信息或企业内部词，GET URL 可能进入代理日志、浏览器历史、缓存和 telemetry。需要字段级日志屏蔽、短保留、访问隔离；敏感 query 可考虑不采集原文或改用不暴露在 URL 的请求体，但请求方法本身不替代权限和日志治理。搜索索引里是否允许出现私有候选，要与数据权限模型一起设计；统计频率也可能泄露私有行为，不能默认所有汇总都匿名安全。

**图示审查**：图 13-14 画出 Filter Layer，但 OCR 没有标明版本、撤回事件来源、失效时间、失败策略或跨缓存传播；此处属于图缺少的信息，不能从 OCR 猜出过滤层是实时同步。图 13-9 的 Analytics Logs 也没有 retention 或 query redaction 组件。

![图 13-14](../markdown/assets/p216-img01.png)

**名词先看懂**：
- **ACL（Access Control List，访问控制列表）**：按用户/角色/资源决定能否看一条候选；必须对每个请求在服务端校验。
- **Deny-list / 撤回表**：优先拒绝的一小组词或对象，可在大词典重建前快速生效。
- **授权版本（policy epoch）**：权限规则变化时递增的版本；作为缓存键/快照元数据，让旧权限结果失效。
- **query-string exposure**：敏感值放 URL query 后，可能被日志、历史、缓存或 telemetry 收集。

**可选方案**：**解决它**：API 层每请求做 ACL 与内容过滤，并在候选生成前施加约束；**绕开它**：私有词典单独分区/索引和缓存，公共热榜只含可公开聚合的词；**消除它**：敏感搜索页禁用 autocomplete，或不保存原始 query。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 查询时服务端 ACL + 内容过滤 | 业界通用（主流） | 取候选前按主体/tenant 过滤，撤回词额外 deny-list | 过滤多一项延迟；必须验证引擎扩展点的真实执行顺序 | 私有和公共混合语料 |
| 公共/私有独立索引与缓存 | 业界通用（特定场景） | 私有缓存按主体或授权域分区，禁止共享缓存复用 | 缓存键高基数，内存与运维增加 | 多租户、工作区搜索 |
| Sensitive query 不采集原文 | 业界通用（主流） | 日志只记长度、locale、状态/延迟，或只存受控聚合 | 降低事后还原某词为何入榜的能力 | 隐私敏感产品 |
| 仅异步删除、等下周重建 | 不推荐作为唯一保护 | 内容从 source DB 删除，等 batch snapshot 覆盖 | 陈旧窗口太长；CDN/旧版本也未失效 | 仅低风险公开词典可作最终清理 |

**⭐ 最佳实践**：在任何候选被返回或缓存之前，按当前主体执行授权，并用当前撤回版本过滤；公开和私有结果分开统计/缓存。权限服务或过滤版本不可用时，私有结果 fail closed，不能把“旧快照还活着”当授权通过；公共榜单若版本未过安全时限，可降级为仅含审核过的 curated list。更新 ACL/deny-list 时递增 policy epoch，通知 API 节点、分布式缓存和 CDN 缩短或失效旧结果。日志默认不写 raw query；如业务必须保留，先确认数据分类、同意、字段脱敏和 retention。

**伪代码**：

```text
函数 返回候选(prefix, principal, locale):
    policy := 获取当前授权与撤回版本()
    若 policy不可用或版本已过期: 返回空候选 + safe_degraded
    若 principal无权访问词典(locale): 返回 403
    cacheKey := (locale, principal.授权域, policy.epoch, prefix)
    raw := 读取缓存(cacheKey) 或 索引.在查询中应用ACL(prefix, principal)
    allowed := 再校验授权版本(raw, principal, policy.epoch)  # 防止旧缓存绕过撤权
    safe := 过滤denyList和内容策略(allowed, policy.epoch)
    若 safe少于5且索引支持扩展: safe := 有界扩展候选并重新过滤()
    若 query敏感: 不记录原文，仅记录长度与延迟
    返回 按排名取前5(safe), policy.epoch
```

**延伸阅读**：[OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)、[OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)、[OWASP query-string exposure](https://owasp.org/www-community/vulnerabilities/Information_exposure_through_query_strings_in_url)。

## 问题 7：Unicode 前缀、IME 合成和乱序响应是三件不同的事

**书中在哪**：p.203 把 query 定义为 20 个英文字符并假设 ASCII；p.218 的 wrap-up 只说可以在 Trie 节点存 Unicode 字符。图 13-1 是英文输入示例；图 13-12 只是一次 Google 请求/缓存头 OCR。

**问题是什么**：把“字符”当作一个长度单位会导致三个边界混乱。存储与网络要限 UTF-8 bytes；算法索引通常按 Unicode code points 或分析器 tokens；UI 的删除、光标移动和用户理解更接近 grapheme clusters。某些视觉字符由多个 code points 构成，所以“最多 20 个字符”既不等于 20 bytes，也不等于 20 个 UTF-16 code units。第二，输入法在用户敲字期间可能先产生组合态，若每一次临时变化都发请求，会显示无效前缀或浪费 QPS。第三，用户输入 `a` 后很快变成 `ab`，如果 `a` 的慢响应晚到，单靠取消请求不一定阻止已完成的旧响应覆盖当前列表。

检索 key 可对输入做 NFC 规范化以统一 canonical equivalent；但大小写、重音、全半角、标点、语言分词和 transliteration 是产品语义，不是“一律 lower-case”。NFKC 会折叠一些兼容性差异，若直接用来显示候选或标识用户原始 query，可能抹掉有意义区别。建议保留原始显示串，另建确定版本的 locale-specific lookup key；服务端和构建 worker 必须使用同一规范化版本，否则写入词典与查询前缀不同形，结果会漏。对中文、日文、泰文等不能假定空格 tokenization 就够用。

**图示审查**：p.218 的多语言说明只把 Unicode 加进 Trie，没有画输入法 composition、规范化、locale tokenizer、最大 bytes 限制或返回原始显示字符串。图 13-12 的请求 URL 由 OCR 读取到 query 部分，但存在乱码且截断，不能拿它推断前缀编码、大小写或当前浏览器行为。

![图 13-12](../markdown/assets/p215-img01.png)

**名词先看懂**：
- **NFC/NFKC**：两种 Unicode normalization；检索是否兼容折叠由产品明确。
- **IME（Input Method Editor，输入法编辑器）**：把多个按键转换成一个或多个最终字符的输入工具。
- **compositionstart/end**：浏览器事件，分别表示输入法合成开始和结束/取消。
- **latest-request-wins**：只展示与当前输入版本相同的响应；AbortController 是取消旧网络请求的补充。

**可选方案**：**解决它**：给每个 locale 定义正规化/分词，识别 IME 合成态并校验响应版本；**绕开它**：短词只查客户端缓存或 curated suggestions，降低服务器往返；**消除它**：合成未提交前不发远端请求，且对敏感页面关闭自动补全。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 保留原文 + NFC lookup key | 业界通用（主流） | 展示值与检索 key 分开，统一 canonical normalization | 仍需决定 case/diacritic/locale 规则 | 多语言词典 |
| 每个 input event 立刻请求 | 不推荐 | 每次按键/组合变化都请求 | IME 中间态、QPS 和乱序响应问题 | 仅作最坏流量上界 |
| composition 完成后 debounce | 业界通用（主流） | 输入法提交后等短窗口，再发送当前前缀 | 等待窗增加首个建议延迟 | 中英文混合客户端 |
| 拼音/音译/模糊查询 | 业界通用（特定场景） | 把输入转换成多候选检索 key | 候选召回、排序与误匹配变复杂 | 用户明确需要拼写/输入法扩展 |

**⭐ 最佳实践**：前端记录 composition 状态；合成期间不触发网络调用，compositionend 后对当前文本做 locale policy，再 debounce。每次发送递增 sequence，创建 AbortController 取消旧请求；响应到达仍要求 sequence 与当前值一致才应用。API 同时限制 code points 与 UTF-8 bytes，例如最大 bytes 由产品上限决定，不拿书中 20 ASCII bytes 当全球上限。只在读/写、缓存 key 与统计 pipeline 共用一套可版本化 normalization 函数后，才宣称某前缀归一化相等。NFC/NFKC 选择和最大长度都是产品假设，应使用 Unicode 边界样本回归测试，而不是仅用英文 `dinner` 验证。

**伪代码**：

```text
状态 composing := false; 当前序号 := 0; 当前控制器 := 空
on compositionstart: composing := true
on input(event):
    若 event.isComposing 或 composing: 暂停发送       # 输入法中间态不是最终前缀
    否则 安排debounce(发送当前值)
on compositionend: composing := false; 安排debounce(发送当前值)
函数 发送当前值():
    raw := 输入框.value; key := normalize(raw, locale, policyVersion)
    若 UTF8Bytes(key)>上限: 清空建议并提示输入过长; 返回
    当前序号 += 1; 当前控制器.abort(); 当前控制器 := 新AbortController()
    请求序号 := 当前序号
    尝试: res := fetch(key, signal=当前控制器.signal)
    捕获超时或取消: 返回
    若 请求序号 != 当前序号 或 输入框.value != raw: 丢弃旧响应  # 取消请求后仍需防迟到响应
    否则 显示(res.suggestions)
```

**延伸阅读**：[Unicode UAX #15](https://www.unicode.org/reports/tr15/)、[Unicode UAX #29](https://www.unicode.org/reports/tr29/)、[MDN compositionend](https://developer.mozilla.org/en-US/docs/Web/API/Element/compositionend_event)。

## 问题 8：把 100ms 拆成预算，并给每个组件一条失败路

**书中在哪**：p.201 采用快速响应目标；图 13-9 的 workers/snapshot、图 13-11 的 API/Trie Cache/Trie DB、图 13-14 的 Filter Layer、图 13-15 的 shard map manager；p.214 说 cache miss 后从 DB 补齐。

**问题是什么**：书的 100ms 是用户体验目标，但没有说明是浏览器端到端还是服务器处理时间，也没有拆给 LB、API、索引、权限、网络和客户端渲染。图里也缺 Redis/Trie Cache 丢失、某 shard 超时、worker 失败、旧索引发布不完整、权限服务不可用时怎么做。自动补全不是主搜索提交本身；如果建议端一直重试，反而拖慢用户正式搜索。故障降级也不能只说“返回旧 cache”：旧版可能已超过允许时效、权限已被撤销，或过滤词在旧版本仍可见。要为数据 freshness 和授权 freshness 分开设界线。Trie/FST 可从持久日志和聚合表重建，但必须保留可恢复输入、snapshot 校验和跨故障域副本；不能把 worker 当前内存当备份。恢复演练要验证从指定版本恢复后路由表、词典版本和撤回版本一致，再放开流量。

至少监测：浏览器端到端 p95/p99、服务端延迟、空建议/超时比例、每片 tail latency、snapshot age、trend overlay age、denied/撤回版本传播时长、index build 失败率、query 日志脱敏率。建议的示例假设：端到端 p95 ≤100ms、API p95 ≤50ms、趋势 p95 新鲜度 ≤5min、撤回词传播 ≤30s；其中 100ms 来自书中题目，其余是本文假设，不是标准。实际按设备网络、地区、峰值压测与产品预期确认。版本切换期间旧/新两套索引并存，容量也要按峰值双份算，而不是只按 serving steady state 算。

**图示审查**：图 13-11 有缓存 miss 回填说明，但没画 DB 超时和 cache outage；图 13-9 没有 build retry/校验/回滚；图 13-14 的撤回层故障策略未画；图 13-15 没有 map manager 不可用或 shard partial response。单台 LB 的面试草图可以口头说明，但每个必须依赖的索引、授权、路由状态都要有超时、版本和退路。

![图 13-11](../markdown/assets/p214-img01.png)

![图 13-14](../markdown/assets/p216-img01.png)

**名词先看懂**：
- **SLI（Service Level Indicator）**：实际测得的指标，如端到端完成延迟。
- **Freshness SLO**：数据年龄的目标，与服务可用性/响应延迟目标不同。
- **Last-known-good snapshot**：最近一次通过校验且未超过安全时限的只读版本。
- **Fail closed**：权限或安全状态未知时不返回可能泄漏的结果。

**可选方案**：**解决它**：每个依赖设置预算、超时、指标与回滚；**绕开它**：API 从进程本地快照读，cache outage 不必逐请求回数据库；**消除它**：超出补全预算就返回空建议，让主搜索继续，而不是无限重试。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 多副本 versioned snapshot + 旧版回滚 | 业界通用（主流） | 新索引校验、预热后原子切换，保留 last-known-good | 发布峰值内存接近双份；旧版有最大年龄 | 周/日快照词典 |
| API 进程本地只读缓存 | 业界通用（特定场景） | 每实例持有同一版本，cache 层故障时不增加网络跳数 | 副本内存乘实例数；版本同步要可靠 | 延迟敏感、只读候选 |
| 超时后无限重试各 shard | 不推荐 | 请求失败就继续重发 | 放大故障、挤占主搜索资源、超出端到端预算 | — |
| 超预算返回空/安全白名单 | 业界通用（主流） | 设置服务端截止时间，失败时快速降级 | 用户少看建议但仍能提交搜索 | 自动补全非核心链路 |

**⭐ 最佳实践**：将用户体验目标拆成预算并设最大陈旧年龄。公开词库在依赖短时故障时，可使用未过期、已审核的 last-known-good snapshot；超过最大年龄则降级为空或静态公开候选。私有词必须有可验证的当前授权版本；权限失效时 fail closed。撤回策略失效则不返可能违规的旧词。每个 API 请求只做有界尝试，不能对每个逐字前缀开启指数流量；失败率上升时熔断建议服务，保留主搜索提交。发布作业要校验快照与映射版本一致，并演练回滚和双版本内存峰值。

**伪代码**：

```text
函数 查询(prefix, principal, deadline):
    version := 读取当前已验证snapshot版本()
    若 version超过公开词典最大年龄: version := 静态安全词典   # 只允许安全公共词回退
    若 principal是私有范围且授权版本不可验证: 返回空建议 + degraded # 旧缓存不能替代当前授权
    若 deadline剩余小于索引预算: 返回空建议 + degraded
    候选 := 本地索引查prefix(prefix, version, timeout=索引预算)
    若 shard缺失且要求exact: 不伪称完整，返回partial或空
    若 过滤/撤回版本不可用: 候选 := 仅审核过的公共安全列表
    若 过滤/撤回版本仍不可验证: 返回空建议 + safe_degraded
    返回 候选, version, freshness, degraded状态
```

**延伸阅读**：[书第十三章 p.201、p.211–219](../markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-13-design-a-search-autocomplete-system)、[Elastic completion suggester 的刷新与多 shard 说明](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-suggesters#completion-suggester)、[OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)。

## 60 分钟口述脚本

1. **0–3 分钟，澄清范围**：只补全完整 query，还是任意字段/文档？候选最多几条？
2. **3–6 分钟，问排名**：历史全量、最近趋势、地区热度、个性化分别占不占？并列如何排序？
3. **6–8 分钟，问质量边界**：支持哪些语言/输入法？拼写纠错是否在范围？
4. **8–10 分钟，问隐私与安全**：是否会输入敏感 query？登录用户能否看到私有候选？
5. **10–12 分钟，问 freshness/latency**：100ms 是端到端目标吗？热门词允许陈旧多久？
6. **12–15 分钟，估读流量**：沿用书的 10M DAU、10 search/day、20 prefix calls，算 2B 请求/日、约 23k 平均 QPS。
7. **15–18 分钟，估容量**：指出 ASCII 20B 假设，按目标语言 bytes histogram 再算，并把索引/副本单列。
8. **18–22 分钟，画数据收集**：请求日志或事件→去重/规范化→按窗口聚合→持久化计数。
9. **22–26 分钟，画索引构建**：离线 worker 构建 Trie/FST 或 completion index，校验后版本化发布。
10. **26–30 分钟，画读路径**：客户端→LB/API→当前索引→授权/撤回过滤→返回 top-5。
11. **30–35 分钟，选择索引**：明确书场景是字首+频率榜；用 single-shard completion 先压测，精确需求下保留全局计数。
12. **35–40 分钟，深潜 1：复杂度**：比较 SQL prefix sort、Trie 子树遍历、节点 top-k、FST 内存和建索引成本。
13. **40–45 分钟，深潜 2：分片**：判断 prefix 是否跨 shard、query 计数是否拆分，说明 exact top-k merge 条件。
14. **45–49 分钟，趋势**：解释周快照与新闻突发的矛盾，提出基线+短窗口 overlay。
15. **49–53 分钟，隐私/ACL**：候选生成前在服务端授权，缓存键包含授权域/版本，敏感 query 脱敏或不采集。
16. **53–56 分钟，客户端**：IME composition 完成后 debounce；新请求序号阻止旧响应覆盖。
17. **56–58 分钟，故障**：旧安全快照有龄期上限，index build 失败不发布，查询超时返回空建议。
18. **58–60 分钟，总结**：复述主路径、关键假设、freshness/latency SLO 和容量待压测项。

## 最佳实践速查表

| 决策点 | 推荐答案 | 前提/警告 |
|---|---|---|
| 初始需求 | 公共精确前缀、top-5、每 locale 独立频率、明确 freshness | 先问是否个性化/敏感词 |
| 容量 | 书数值独立复算，UTF-8 bytes 和索引膨胀实测 | ASCII 20B 不能推广；QPS 本身不决定机器数 |
| 索引 | OpenSearch/Elastic completion + 聚合候选，single logical shard 起步压测 | FST 内存驻留、多 shard 需要协调；有特殊语义再自建 |
| top-k | 完整 query count 先聚合；跨 shard 按统一分值和 tie-break merge | 固定 overfetch 不能保证 exact |
| 更新 | 离线基线 + 有界趋势 overlay，快照校验后原子切换 | 5m/24h/15m 都是本文假设，不是标准 |
| 权限/安全 | 每请求 server-side ACL，deny-list epoch 快速失效，敏感日志脱敏 | 旧快照不得绕过撤权或撤回 |
| 客户端 | IME 结束后 debounce；AbortController + sequence check | 按 locale 设输入门槛，bytes/codepoint/grapheme 分别计 |
| 故障 | 有界预算；公开词用未过期安全旧版本，私有状态未知则 fail closed | 补全失败不应阻塞正式搜索 |

## 第二遍重读

| # | 第一遍漏掉的方案 | 补充原因 |
|---|---|---|
| 1 | 敏感页面完全关闭 autocomplete | 不一定要在每个页面都证明私有建议安全；可把风险功能从范围里消掉 |
| 2 | 只存聚合计数、不留原始 query | 省隐私与日志容量，但牺牲长期审计/重算能力，应在采集前选而非后期补丁 |
| 3 | 用户感知字符上限与 UTF-8 byte 上限同时设 | 只按 bytes 会给用户难以理解的限额；只按 grapheme 又无法限制真实内存 |
| 4 | 让完整 query count 归属唯一 home shard | 比单纯“按 prefix 分片”更容易保证精确排名；短 prefix fanout 是读路径代价 |
| 5 | 把实时趋势独立成有 TTL 的 overlay | 避免每个 query 都更新整棵 Trie，同时能满足短时热门需求 |
| 6 | 安全撤回版本独立于每周内容索引 | 不应等整份榜单重建才能下架有害/违规词 |
| 7 | 本地缓存回退需要授权 epoch 和 freshness 上限 | “last known good”只对没撤权、未过期的公开数据成立 |
| 8 | completion input 先聚合相同 query | 多 document 重复建议和 shard 分数会破坏预期频次排序；索引层不是计数聚合器 |

**还没想透、需业务或压测回答的问题**：

1. 每种 locale 的短前缀最小长度是否相同？中文一个 grapheme 的候选数量是否足以产生成本/隐私风险？
2. “历史频率”采用全量累计、固定窗口还是衰减值？旧 query 是否有退休期限？
3. 如果授权服务短时不可用，公开词典与 private dictionary 分别允许多旧？
4. 同一个 query 的频次在多个消费分区产生时，谁负责全局归并并防止重复日志？
5. 若产品接受 approximate top-5，离线评估的最低 Recall@5 与 freshness 目标由谁签字？
6. 趋势突发 overlay 是否允许负向/撤销计数？如何避免采样偏差把单一事件推成全站热词？
7. 搜索 query 是否进入 browser replay、APM 或第三方分析？如何验证测试敏感词确实未被采集？
8. 双版本发布的真实 FST heap、构建时间和节点预热时间是多少？应基于何种 P95/P99 词表规模压测？

## OCR 审查附注

本章页面范围与图像对象元数据由 PyMuPDF 文字/书签/`get_image_info()` 核实，父 OCR 文件按 pXXX 提供标签与归一化坐标。由于禁止读取或渲染原图，审查只对可读标签、书中正文和几何对应负责；图 13-8、13-11、13-12、13-13、13-14、13-15 的局部数组/箭头仍需人工复核。不要把 OCR confidence=1.00 解释为视觉确认，也不要从 p.215 单次 2019 截图推断现行浏览器缓存行为。
