# 第九章 fragments：设计网络爬虫

> 状态：阶段 0–2 底稿；编号 U 项在对应查证笔记中给出结论。只供本章写作交接，不修改共享输出要求、术语总表或阅读路线。
> 复核日期：2026-12-31。

## 阶段 0：范围与素材

- 目标 PDF：`system-design-interview/System Design Interview by Alex Xu.pdf`，PyMuPDF 文本接口核对，共 269 页。
- 物理页码：132 页以 `CHAPTER 9: DESIGN A WEB CRAWLER` 开始；150 页为参考资料；151 页开始第十章。第九章范围为 PDF p.132–150（含首尾页）。
- 原书 Markdown：`system-design-interview/markdown/System Design Interview by Alex Xu.md`，第 2141–2469 行；第 2471 行开始第十章。
- 图像盘点：PyMuPDF `Page.get_image_info(xrefs=True)` 在 p.132–150 内得到 11 个页面图像对象；未读取或打开 PDF 图像。

| PDF 页 | 图号 / 表号 | 图像像素 | OCR 观察 | 审查限制 |
|---|---|---:|---|---|
| 132 | 图 9-1 | 777×904 | 三个种子站点与多个页面标签，标签置信度 1.00 | OCR 不提供箭头几何；方向需人工目视复核 |
| 136 | 图 9-2 | 940×708 | Seed URLs、URL Frontier、DNS Resolver、HTML Downloader、Content Parser、Content Storage、URL Filter、URL Seen? 均可识别 | 组件箭头未进入 OCR；缺失路径的判断须结合正文，箭头需人工复核 |
| 138 | 图 9-3 | 940×525 | HTML 片段、4 个链接及 Figure 9-3，标签置信度 1.00 | OCR 不能确认图中连线方向或文字细节 |
| 139 | 图 9-4 | 940×700 | 组件标签与步骤编号可识别；正文给出 1–11 步流程 | OCR 不提供箭头；重复内容分支须人工目视核实 |
| 140 | 图 9-5 | 825×723 | wikipedia.com 与 page1/page2/pageN 结构可识别 | OCR 不提供箭头；图中链接方向需人工目视复核 |
| 141 | 图 9-6 | 785×808 | Queue router、Queue selector、Mapping Table、worker 标签可识别；省略号置信度 0.50 | 不推断省略号代表的队列数量；箭头需人工目视复核 |
| 142 | 表 9-1 | 1178×561 | Host、Queue 及已识别行可见；中间 Host 行置信度 0.30、对应 Queue 行置信度 0.50 | 不补猜低置信度单元格；需人工核对原图 |
| 143 | 图 9-7 | 748×788 | Prioritizer、f1/f2/fn、Queue selector 标签可识别；省略号置信度 0.30 | 不推断队列细节；箭头需人工目视复核 |
| 144 | 图 9-8 | 702×1302 | Front queue selector、Back queue router、Mapping Table、worker 标签可识别 | 省略号置信度 0.50；箭头需人工目视复核 |
| 146 | 图 9-9 | 722×603 | URL Frontier、多个 distribute URLs 标签、HTML Downloaders 可识别 | 分区到 worker 的具体映射与箭头方向需人工复核 |
| 147 | 图 9-10 | 940×640 | Seed URLs、URL Frontier、PNG Downloader、Web Monitor、Extension Module 可识别 | OCR 不提供箭头；扩展模块接入方向需人工目视复核 |

OCR 来源：本机临时输出（不入库），逐图结论见 [Q&A-第九章.md 图示审查表](../Q&A-第九章.md#图示审查表)。图中标签多为 1.00 置信度；上述低置信度内容不作事实推断。图审查表必须明确「箭头未由 OCR 证实」，不能写成已目视确认。

## 阶段 1：候选问题与三类框架

| # | 候选问题 | 书中位置 | 解决它 | 绕开它 | 消除它 |
|---|---|---|---|---|---|
| 1 | 容量估算混用 500k 单位、平均与峰值；30 PB 只覆盖原始内容 | p.135 | 明确十进制 / 二进制口径，分别算平均页率、峰值、带宽、保留量 | 压缩、去重、分层存储，但标出保留与可恢复代价 | 先明确可索引内容、保留期与重复页策略，避免为无价值页面付存储费 |
| 2 | 单一 FIFO/BFS 不处理优先级、饥饿与 spider trap | p.140、143–145、148 | 分级队列、aging、公平调度、深度/页数/字节预算 | 拒绝异常增长的 URL 空间并隔离来源 | 限定种子、域名与产品目标，避免无边界地探索整个链接图 |
| 3 | 每 worker 每 host 的礼貌约束可能在分布式部署中被乘以 worker 数 | p.141–142、146 | 对 origin 使用共享并发/延迟预算、退避与熔断 | 将同一 host 固定路由到一个调度分区 | 只抓获授权的静态数据源，或使用站点提供的导出/Feed |
| 4 | robots.txt 被写成「允许爬取」规则，未解释不是鉴权、Crawl-delay 与错误处理 | p.145–146 | 实现 RFC 9309 解析、缓存、重定向与状态分支 | 运营策略可以比 RFC 更保守，遇到不确定状态先暂停 | 对需登录或有权限边界的数据改用正式 API/数据导出，不用爬虫猜访问权 |
| 5 | URL 去重、内容去重和语义等价被混为一谈；重复内容可能仍含新链接 | p.136–139、148 | 分开 URL identity 与 content fingerprint；Bloom 命中回查精确账本 | 先消重昂贵的存储或索引，不跳过链接提取 | 使用 canonical URL / sitemap / 官方变更 Feed，减少重复发现 |
| 6 | freshness 只说「按历史与重要性重爬」，没有把 revisit 与 duplicate filtering 分开 | p.144–145 | 以 `next_fetch_at` 排程、用变更历史与价值分配预算 | 优先使用站点 sitemap、ETag/Last-Modified 等可用提示 | 对只需一次性归档的数据关闭周期性 recrawl |
| 7 | 任意网页抓取边界缺少 SSRF、重定向、响应大小与解析资源隔离 | p.132、136–139、147–148；图 9-10 | URL 解析、目标范围校验、受控 egress、重定向再校验、解析沙箱 | 把下载器隔离在无凭据网络区 | 固定授权目标集，不允许从网页无限扩张到任意目标 |
| 8 | URL Frontier 及内容状态恢复、重复投递与失败重试语义不完整 | p.144–147、149–150 | 持久 frontier、租约、幂等落库、有限重试与隔离队列 | 失效时降低吞吐并从检查点恢复 | 将可重建派生数据延后生成，缩小需要强持久化的状态面 |

## 阶段 1：待核实 U 项

- **U01**：p.135 的估算是否算错；`500k` 应按十进制还是二进制；平均/峰值和五年总量如何表述。
- **U02**：RFC 9309 关于 REP 非访问授权、4xx/5xx/network、重定向、缓存有效期的原文条款。
- **U03**：`Crawl-delay` 是否是 RFC 9309 标准指令；现代爬虫如何实际设置延迟。
- **U04**：现代爬虫的 robots、每域并发/延迟、AutoThrottle 与任务恢复实现及默认值。
- **U05**：书的 [4] Mercator 与 [5] Web Crawling 引用能否直接访问；不把不可读来源当实现证据。
- **U06**：书 p.136 的「29% duplicate content」是否有可靠来源；正文不复用该统计值。
- **U07**：OWASP 对 crawler outbound request 的防御建议，限于 SSRF 架构控制。
- **U08**：11 个图/表中 OCR 未捕获的箭头、表 9-1 低置信度单元格；必须标需人工复核。
- **U09**：RFC 3986 normalization 与内容重复的边界；规范化只代表有限的 URI 等价规则。

## 交接说明

### 候选链接

- RFC 9309 原文：`https://www.rfc-editor.org/rfc/rfc9309.txt`
- RFC 3986 原文：`https://www.rfc-editor.org/rfc/rfc3986.txt`
- Scrapy settings：`https://docs.scrapy.org/en/latest/topics/settings.html`
- Scrapy AutoThrottle：`https://docs.scrapy.org/en/latest/topics/autothrottle.html`
- Scrapy jobs：`https://docs.scrapy.org/en/latest/topics/jobs.html`
- OWASP SSRF Prevention Cheat Sheet：`https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html`
- 书中 [4] Springer 文章页返回 403，书中 [5] Stanford PDF 链接返回 404；这两项不进入正文延伸阅读。

### 三类框架交接

| 本章主题 | 解决它 | 绕开它 | 消除它 |
|---|---|---|---|
| Frontier | 分级、公平队列 | 固定来源分区与降速 | sitemap/API/限定授权范围 |
| 礼貌 | 共享 per-origin budget | 单 host 单调度分区 | 使用站点导出或授权 API |
| 去重 | URL 账本 + 内容指纹 | Bloom 仅作预筛 | canonical URL / 变更 Feed |
| Freshness | 定时重访 | 服务器 validators | 一次性归档不重爬 |
| 可靠性 | durable frontier | 检查点恢复 | 派生数据延后或不生成 |

### 写作坑

1. RFC 9309 的 MUST/MAY 与本产品更保守的策略分开写；不要把 robots.txt 说成授权。
2. `Crawl-delay` 不能标成 RFC 要求。RFC 9309 §2.2.4 允许解析非协议记录，但没有定义该字段。
3. 不把主机、origin、注册域和 IP 混成一个 politeness key；同一 origin 的预算必须跨 worker 汇总。
4. URL canonicalization 只表达本产品确认的等价关系；不能把不同路径或 query 粗暴合并。
5. URL Seen、Content Seen、recrawl eligibility 是三种状态；任何一个 Bloom false positive 都不能静默永久丢数据。
6. 不复述未核实的「29%」统计；不声称 Mercator 论文证实了本章每个组件。
7. Spider trap 限制须有深度、页面数、字节数、重定向数与时间预算的失败路径。
8. SSRF 只写防御边界、隔离与允许目标；不写绕过、探测或访问非授权目标的方法。
9. 11 个图/表需全列审查；OCR 没有箭头信息的地方标「需人工复核」，不能从布局猜箭头。

### 阶段 2–5 下一步

1. 完成并核对 1–3 份查证笔记中的 U01–U08 判定与短原文证据。
2. 写术语贡献文件；不编辑共享 `GLOSSARY.md`。
3. 写 8 题 Q&A，每题八个固定块、600–1200 Word-style 字、一个 8–25 行 `text` 伪代码块。
4. 对每题做第二遍漏网方案表；补至少 5 个仍需人工/生产验证的问题。
5. 写 retro，记录 U 项改判、题目合并/删除、全书性缺失的本章形态和图示限制。
