# 第十三章查证：页码、容量、Unicode 与图 OCR

> 查证日期：2026-12-31。正文证据分为书中值、独立计算、官方规范和本文假设。原书仅由 PyMuPDF 读取文字、书签与图片元数据；未读取或渲染任何图片像素。OCR 原始输出为本机临时文件（不入库），逐图结论见 [Q&A-第十三章.md 图示审查表](../Q&A-第十三章.md#图示审查表)。
> 链接双通道：下表的 HTTP 状态来自 `curl -sS -L --max-time 8 -o /dev/null -w`；正文由 webfetch 抓取并按下列段落定位。未在正文复制抓取页面的逐字内容。

## 阶段 0：书页与图像元数据

- 书籍 PDF：`system-design-interview/System Design Interview by Alex Xu.pdf`，PyMuPDF 打开 269 页。书签将第十三章放在物理页 200，第十四章放在物理页 220；第 200 页文本含第十三章标题，第 220 页文本含第十四章标题。因此章节物理页为 200–219，不是按提示猜测。
- `Page.get_image_info(xrefs=True)` 返回该范围 19 个嵌入图片对象；页分布 200:1、203:1、204:3、207:2、208:1、209:1、210:1、211:2、212:1、213:1、214:1、215:1、216:2、217:1；其余章节页为 0。尺寸元数据已在 fragments 记录。19 个对象与 OCR pXXX 文件名逐一对应。
- OCR 共覆盖 19 个对象，包括图 13-1–13-15 和表 13-1–13-4。标签 confidence=1.00 只能表示 OCR 自身置信度，不能证明箭头、边框、表格分组或图文关系准确。p.210 图 13-8、p.214 图 13-11、p.215 图 13-12、p.216 图 13-13/13-14、p.217 图 13-15 标记需人工复核。p.218–219 无嵌图，不是 OCR 漏页。
- 原书 Markdown 对应 `system-design-interview/markdown/System Design Interview by Alex Xu.md:3331-3665`，含 p.200–219 的本章正文与参考文献。第十四章从行 3667 开始。

## 书中估算复算

本章 p.201–202 假设为：DAU 10,000,000；每人每天 10 次完整搜索；每次平均 20 个字符；每字符发 1 次补全请求；ASCII 每字符 1 byte；20% 每日搜索文本为新 query。

| 项目 | 独立计算 | 判断 |
|---|---:|---|
| 完整搜索 | 10,000,000 × 10 = 100,000,000 / 日 | 书中输入假设 |
| 自动补全请求 | 100,000,000 × 20 = 2,000,000,000 / 日 | 假设每字符一次请求，不含输入法、debounce 或客户端缓存 |
| 平均 QPS | 2,000,000,000 ÷ 86,400 = 23,148.15 | 书中约 24,000 为合理粗略上取整 |
| 峰值 QPS | 23,148.15 × 2 = 46,296.30 | 书中约 48,000 为合理粗略上取整 |
| 新 query 字符串 | 100,000,000 × 20% × 20 ASCII bytes = 400,000,000 bytes/日 | 0.4 十进制 GB/日正确，但不是索引/Trie 容量 |
| 10 年原始 ASCII 字符串 | 0.4 × 365 × 10 = 1.46 十进制 TB | 尚未计行开销、索引、频率、Trie/FST、日志、副本或备份 |

UTF-8 的一段文本不能以字符数直接当字节数。RFC 3629 §3 规定 UTF-8 编码单个 Unicode scalar value 时可占 1–4 octets；ASCII 兼容且占 1 octet。为展示书里 20-byte 假设的影响，假设完整 query 恰有 20 个 scalar values：ASCII 20B、常见汉字编码 60B、每个标量值为四字节时 80B。按每日 2,000 万条新字符串计算，分别为 0.4、1.2、1.6 十进制 GB/日；十年为 1.46、4.38、5.84 TB 原始文本。这里的 3B/4B 是示例输入，不是所有语言平均值；组合附加符号、emoji ZWJ 序列和归一化形式都可能使“显示字符数”与 code point 数不同。生产应统计规范化后的 UTF-8 byte histogram，而非把字符数乘一个固定倍数。

如果完整查询有 20 个 code points 且每个前缀都发一次请求，则一次输入发送长度 1…20 的前缀，共 210 个字符。每天 1 亿次完整搜索意味着 21B 前缀字符/日：纯 ASCII 为 21GB/日；示例按 CJK 三字节为 63GB/日；四字节为 84GB/日。该数字只计算 query 文本本身，不含 HTTP/TLS/JSON/重试；IME 组合事件与 debounce 会改变请求数，因此不能当作真实带宽承诺。

top-k 缓存和索引没有可由书中推导出的固定容量。示例用本文假设 P=50M distinct prefix nodes、K=5、每个候选只存 8B ID 和 4B score，得到 3.0GB 候选引用下界；结点、边、对象头、查询文本、副本、构建双版本余量都未计。edge n-gram 的另一项粗估是假设 20M 条新 query、每条最长 20 字符且索引 1–20 字符前缀，上限约 400M term occurrences；Lucene/OpenSearch 压缩后磁盘/堆字节要以数据集实测，不能把 token 数冒充字节数。

## Unicode 与来源状态

| U | 状态 | 查证结果与正文边界 |
|---|---|---|
| U1 | ✅ | 页边界和 19 个图片对象由 PyMuPDF 书签、页面文字和元数据确认；不等于目视审图。 |
| U2 | ✅ | Python 独立复算得到 23,148.15 QPS、46,296.30 峰值、0.4GB/日 ASCII 原始文本、1.46TB/10年；书中 QPS 做粗略上取整。 |
| U3 | ✅ | RFC 3629 §3 支持 ASCII 单字节与 UTF-8 每标量值 1–4 octets；字符数不能替代 byte count。HTTP 200，webfetch 抓到 `.txt` 原文。 |
| U4 | ✅ | UAX #15 §1.1–1.2 说明 canonical equivalence 与兼容等价的区别；NFC/NFD 保留 canonical 等价，NFKC/NFKD 会折叠一些兼容区别。检索 key 可采用经产品确认的 NFC；不可对显示文本或所有语言盲目做 NFKC。HTTP 200，webfetch 抓到正文。 |
| U13 | ⚠️ | 19 个 OCR 文件名映射、图题和部分组件文字可复核；无像素级或视觉方向确认。需复核的标签和箭头见正文审查表。 |
| U14 | ✅/假设 | 书 p.211–219 明确把基线 Trie 设为每周重建，同时称实时趋势超出本章范围；本文提出分钟级 overlay 是设计选项，不是书或厂商保证。具体窗口与 freshness SLO 待产品定。 |
| U15 | ✅ | 反例：三片各存 alpha=4，且分别有不同本地 top-1 A=5、B=5、C=5；全局 alpha=12 却不在任何 shard 的 top-1。若同一 query 的统计被拆分，仅取每 shard 局部 top-k 后合并不保证全局精确 top-k；任意固定 oversample 倍数也无普适保证。 |
| U16 | ⚠️/假设 | 图 13-9/11/14/15 没给故障和陈旧限制。正文示例的服务端 50ms、端到端 100ms、trend 5m、deny-list 30s 都必须醒目标为本文假设，投产前压测与业务签字。 |
| U17 | ⚠️ | 图 13-12 是书中标为 2019-12-17 的一次 Google 响应截图 OCR；不得外推为当前 Google 或所有 autocomplete 的缓存政策。OCR 请求字段有歧义。 |
| U18 | ⚠️ | 书 p.201 所引 Facebook Engineering 页面 HTTP 403，没有正文，因此 100ms 只保留为书给定的访谈目标。 |
| U19 | ✅ | [Unicode UAX #29](https://www.unicode.org/reports/tr29/) HTTP 200、webfetch 抓正文：grapheme cluster 是对用户感知字符的近似，不等于 UTF-8 bytes；数据大小限制应单独按 bytes 设定。 |

书中的 Facebook 工程链接（参考 [1]，用于 p.201 的 100ms 论据）状态检查为 HTTP 403，没有取到正文。因此本章只称“书中采用的目标”，不把该链接写成已独立验证的现行行业标准。书中 Medium Prefixy 链接只做状态检查为 HTTP 200，未抓取正文，不使用其结论。书中 Berkeley PHT `.pdf` 仅做 HTTP 状态检查为 200；按本任务约束没有读取 PDF，也不将其作为查证依据。

## 原始链接双通道状态

| 来源 | 状态检查 | 正文通道 | 用途 |
|---|---|---|---|
| [RFC 3629](https://www.rfc-editor.org/rfc/rfc3629.txt) | 200 | webfetch `.txt` | UTF-8 bytes 与非法序列/规范化安全边界 |
| [Unicode UAX #15](https://www.unicode.org/reports/tr15/) | 200 | webfetch HTML | normalization 形式和等价性 |
| [Unicode UAX #29](https://www.unicode.org/reports/tr29/) | 200 | webfetch HTML | grapheme cluster 与 code point 的区别 |
| Facebook Engineering 参考 [1] | 403 | 未取得 | 不用于外部论据，只保留书 p.201 的场景值 |
| Prefixy Medium 参考 [2] | 200 | 未抓正文 | 不引用其结论 |
| Berkeley PHT 参考 [3] | 200 | 明确未读取 PDF | 不用作查证证据 |
