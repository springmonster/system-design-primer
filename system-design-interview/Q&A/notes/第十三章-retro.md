# 第十三章 retro（贡献文件，由主会话合并）

> 范围：第十三章特有写作规则、过程记录、fragment 更正、跨书主题检查与后续合并建议。没有修改 `GLOSSARY.md`、章节输出要求、阅读路线或其他章节。
> 交付：`Q&A/Q&A-第十三章.md`（8题、8段伪代码、19个OCR图对象/15图4表审查）；3份查证 note；术语贡献 note；阶段 1 fragments；整机章 60 分钟口述脚本。
> 页码：PyMuPDF 文本/书签确认 PDF 物理页 200–219；第十四章从 p.220 开始。逐页复算是 19 个图像对象，匹配 OCR 清单，修正初稿的 18。

## 1. 本章特有写作与验证规则（建议主会话择优吸收）

1. **把字数单位分成三套**：完整 query 次数、发送给 autocomplete 的前缀请求次数、query 的 Unicode 表示 bytes。书的 ASCII 20B 假设不能推广成多语言容量；一个 grapheme cluster 可能对应多个 code points，UTF-8 又是变长编码。容量至少分别报请求 QPS、原始文本 byte、索引/副本测量值。
2. **不要把书里的粗估写成设备计划**：10M DAU×10 搜索/日×20 前缀请求/次 = 2B 请求/日，平均 23,148 QPS、峰值系数 2 得 46,296 QPS；书的 24k/48k 是粗略取整。机器数还取决于真实索引大小、候选分布、P99、heap、refresh 与发布双版本峰值。
3. **给 top-k 复杂度的空间和写入对偶**：Trie 节点缓存 top-k 能降查询路径，却产生 P×K 候选引用空间和祖先更新写放大。FST/Trie/Search-as-you-type 各有语义区别；至少给一个工作量模型，不用“Trie 查询 O(1)”代替容量说明。
4. **排名与分片必须一起说**：若完整 query count 在唯一 home shard 聚合，局部 top-K 合并有明确条件；如果相同 query 的统计被拆分，固定倍率 overfetch 不保证精确。候选文档不应只要求“画 shard map”。
5. **更新源与读取索引是两条系统**：每周 snapshot 适合稳定榜单，但无法满足突发热点；将 base snapshot 与短窗口 overlay 分层，注明采样、重放去重、迟到窗口、原子发布和回滚。
6. **安全 filter 与 ACL 不要合并成一个框**：内容撤回、当前主体授权、敏感 query 日志和用户个性化分别有不同失效路径。缓存和快照要有授权/撤回 epoch；权限未知时私有候选 fail closed。
7. **客户端文字输入不是按键计数**：IME composition、debounce、网络取消和旧响应 sequence 校验各自解决不同问题；后端同时限制 UTF-8 bytes 和产品定义的字符数。
8. **文档只写可证的图结论**：本章遵守“只读父 OCR + 几何，不读 PDF/图像”的条件。OCR 标签置信度不是视觉确认，图 13-8、13-11、13-12、13-13、13-14、13-15 的局部关系需人工复核，不能把猜测连线写成书上事实。
9. **摘录限制**：外部资料在查证 notes 以 section/页码定位并改写要点，没有复制抓取页面的逐字文本。书中 p.201 Facebook 参考返回 403，100ms 只作本题输入。若后续维护者需要原句，请直接打开可访问的一手来源并独立确认，不要把该值当作统一标准。

## 2. 全书性缺失主题检查：本章特有形态

| 固定主题 | 本章特有形态 | 交付落点 |
|---|---|---|
| 安全 | 恶意/不当建议撤回；公共 query 与用户私有 query 区分；ACL/denied version 必须在候选返回前生效；输入查询可能进 URL、APM、浏览器历史、日志；机器人/短前缀形成资源消耗 | Q6、Q7；防御建议限于最小权限、过滤、日志脱敏、请求预算 |
| 调用韧性 | API→索引/缓存→DB、路由 map、policy filter、离线 builder 每条边都可能超时；逐字符重试会放大故障；公开旧快照可有龄期上限，私有权限状态未知必须 fail closed | Q8 的 SLI/SLO、snapshot 和失败路径 |
| 选型方法论 | SQL prefix sort、Trie/top-k、FST completion、edge n-gram、search_as_you_type 按前缀/中间匹配、更新、heap、索引成本和 ACL 来选，不按“名词高级度”选 | Q3；Q4 明确 routing 条件 |
| 备份与恢复 | Trie/FST 是可重建派生物；必须保留持久日志/聚合归档与有校验的版本快照；恢复时 routing map、词典 version、过滤 epoch 必须一致 | Q5、Q8 增加恢复输入和回滚说明；不新增独立题号 |
| 序列化边界（候选第五项） | query 的 UTF-8 bytes、Unicode code point、grapheme cluster 三个单位不同；用户 query 进入 URL 会被额外记录；请求/响应 payload 上限不能用 ASCII 字数替代 | Q2、Q6、Q7；RFC 3629/UAX #29 一手链接 |
| API 契约边界（候选第六项） | 书说明“返回五条建议”，未定义超时空列表/partial、snapshot 版本、拒绝/过长输入、授权失败或降级标识；要保证主搜索提交与建议 API 解耦 | Q1、Q8 伪代码与指标 |

## 3. 对 fragments 的更正（单列）

| 类别 | 阶段 1 候选 | 阶段 4/5 决定 |
|---|---|---|
| 保留 | 8 个候选问题：需求、估算、索引、top-k/分片、aggregation/trending、安全/ACL、Unicode/IME、可用性/SLO | 全部单独成题；每题都有独立方案表和伪代码 |
| 合并/删除 | 无 | 8→8，没有删除或合并 |
| U1–U7 | PDF范围/数学/UTF-8/NFC/Elastic/OpenSearch/Lucene | U1–U6 ✅；U7 ⚠️ Apache 原始文档返回 403，不收录该版本的具体默认值。 |
| U8–U12 | IME/AbortController/Unicode安全/OWASP授权/query隐私 | ✅；stale-response 序号校验是本文补充逻辑，不伪称 MDN 有该保证 |
| U13–U17 | OCR图拓扑、每周与趋势、top-k证明、SLO数值、Google截图 | U13 ⚠️ OCR-only，六处人工复核；U14 ✅ 书里周基线与实时缺口，数值未定；U15 ✅ 反例证明；U16 ⚠️ 数字是本文假设；U17 ⚠️ 2019截图不能外推 |
| U18–U19 | Facebook <100ms 引用和 Unicode grapheme/codepoint 边界 | U18 ⚠️ 书中 URL 403；U19 ✅ UAX #29 一手页面 HTTP 200、正文已读 |
| 未采纳外部书目 | Facebook 工程页 403；Prefixy Medium 只检查 HTTP 200 未抓正文；Berkeley PHT PDF 仅看 HTTP 状态、按约束未读取 PDF | 均未作为正文论据；没有 GitHub 离线源码证据 |

## 4. 流程记录与下一章建议

- **阶段 0**：确认 GLOSSARY 存在；PyMuPDF 书签与首末文本确认 p.200–219；19 个图像元数据对象与 OCR 文件名一致。未目视查看图片。
- **阶段 1**：fragments 记录 8 个候选、三类框架和 19 对象审查。图标签置信度都高不代表视觉箭头完整；书正文与 OCR 共同支持结论。阶段 1 文档建立前曾做少量候选来源发现/链接探测；正式 U 状态在 fragments 固定后写入查证 notes，这是本次次序偏差，后续按“先锁定候选，再外部验证”避免。
- **阶段 2**：三份查证文件分别覆盖容量/Unicode、索引/生产实现、客户端/安全/新鲜度；每个用于正文的外部链接都做状态检查+正文抓取。Facebook 403 已停止，不重试。没有读任何 PDF 或图像，没有采用 GitHub raw/API。
- **阶段 3**：术语贡献列出 10 个新增候选和去重关系；QPS/DAU/峰值系数、SLO、分片等已有术语不重复。只由主会话合并 GLOSSARY。
- **阶段 4**：8 题均含 §3 八个结构块；正文按中文 Word-style 近似计数均处于 600–1200 范围；8 个伪代码块均为 `text` 围栏，9–15 行，含失败/边界路径和中文注释；正文引用图片使用 `../markdown/assets/` 相对路径。
- **阶段 5**：跨书主题落点见第 2 节，fragment 更正见第 3 节；没有回写共享说明文档。

## 5. 对共享输出要求的合并建议（仅建议，不自行改共享文件）

1. 在 §10 估算类规则增加：字符编码章节同时报 QPS、UTF-8 byte histogram、索引/内存倍率，分开 code point 和 user-perceived grapheme。
2. 在 §14 算法/分片规则增加：分布式 top-k 需说明“候选完整性条件”；固定倍率 overfetch 不能无上界地叫 exact。
3. 在整机类建议加输入法/异步 UI 请求的客户端检查：IME composition、取消机制和旧响应 sequence guard。
4. 在 §11 全书性主题中把“可恢复的派生索引”纳入备份检查：原始/聚合输入、快照校验、active version 与路由/ACL 版本一致、恢复演练。
5. 外部查证笔记可接受以一手 URL + section/page + 可验证结论为主；若要求逐字引文，应与本机 DLP 不复述抓取输出的策略先对齐。
