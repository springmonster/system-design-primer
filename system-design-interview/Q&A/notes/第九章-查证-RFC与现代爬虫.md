# 第九章查证：RFC 9309 与现代爬虫

> 检查日期：2026-12-31。方法：先用 `curl -sSIL` 核对 HTTP 状态，再用第二次 `curl -fsSL` 抽取原文；未引用未抓到正文的内容。

## RFC 9309：Robots Exclusion Protocol

来源：[RFC 9309 原文](https://www.rfc-editor.org/rfc/rfc9309.txt)，状态检查 200；第二次抓取 `.txt` 原文并用条文号定位。引文保持短句。

| 条文 | 原文证据 | 对本章写作的结论 |
|---|---|---|
| §1，原文 95–100 行 | “These rules are not a form of access authorization.” | robots.txt 是要求 crawler 遵守的协调协议，不是鉴权、访问许可或保密机制。站点需要访问控制时必须使用认证/授权等应用层措施。 |
| §2.2.4，原文 338–347 行 | “Crawlers MAY interpret other records that are not part of the robots.txt protocol” | `Crawl-delay` 不由 RFC 9309 定义；不得将其写成标准 MUST。某个 parser 是否支持扩展要单独核实。 |
| §2.3.1.2，原文 373–385 行 | “SHOULD follow at least five consecutive redirects, even across authorities” | robots 文件允许重定向；到达的规则按最初 authority 解释。超过五次可按 unavailable 处理。 |
| §2.3.1.3，原文 387–396 行 | 4xx 表示 unavailable；crawler “MAY access any resources on the server.” | RFC 允许访问，不等于产品必须访问。面向授权/礼貌场景可以在 4xx 时暂停、降速或要求运营确认。 |
| §2.3.1.4，原文 398–408 行 | “MUST assume complete disallow”；长期 undefined 时可改按 unavailable 或继续使用缓存副本 | 5xx 与网络不可达时必须按完全禁止处理；只有持续很久（示例 30 天）时 RFC 才允许采取替代处理。 |
| §2.3.1.5，原文 410–413 行 | “MUST try to parse each line” and “MUST use the parseable rules.” | 格式坏一行不能让 crawler 忽略其余可解析规则。 |
| §2.4，原文 415–420 行 | “SHOULD NOT use the cached version for more than 24 hours, unless the robots.txt file is unreachable.” | robots 缓存要有过期策略；不可达时可保留缓存副本。 |
| §2.5，原文 422–425 行 | parsing limit “MUST be at least 500 kibibytes [KiB].” | parser 要有资源上限，但不能把实现上限设得低于规范要求。 |

## U 项结论

| U | 判定 | 证据 / 写作处理 |
|---|---|---|
| U02 | ✅ 已核 | RFC 9309 §1、§2.3.1.2–2.4 原文已抓取；4xx 的 MAY 与 5xx/network 的 MUST complete disallow 分开表达。 |
| U03 | ✅ 已核 | RFC 9309 §2.2.4 将协议外记录与明确定义记录分开；`Crawl-delay` 未在规范中定义，具体支持需查 crawler。 |
| U04 | ✅ 已核 | Scrapy settings、AutoThrottle 与 jobs 页面均状态 200 且正文已抓；仅作一个现代实现实例，不外推为全行业机制。 |

原文没有 `Crawl-delay` 指令定义。结论限定为「非 RFC 9309 规范字段」，不是说任何 crawler 都不支持扩展字段。

## Scrapy：当前官方实现文档

来源均为 Scrapy 官方文档，状态检查 200；每页第二次抓取后按设置名抽正文。

| 来源 | 原文证据 | 可安全得出的结论 |
|---|---|---|
| [settings: ROBOTSTXT_OBEY](https://docs.scrapy.org/en/latest/topics/settings.html#robotstxt-obey)，原文 2120–2129 行 | 设置默认值为 `True`，历史 fallback 为 `False`；生成的 `settings.py` 默认启用 | 项目必须显式确认配置，不能依赖不同层级的默认值。Scrapy 的 `ROBOTSTXT_OBEY` 是实际开关，不代表 RFC 对爬取授权作判断。 |
| [settings: ROBOTSTXT_USER_AGENT](https://docs.scrapy.org/en/latest/topics/settings.html#robotstxt-user-agent)，原文 2139–2144、2484–2489 行 | 规则匹配可用请求 User-Agent；文档建议用能识别 crawler 且可联系的标识 | 公共 crawler 应用稳定名称和维护者联系入口，便于站点方请求调整；不要伪装成浏览器。 |
| [settings: CONCURRENT_REQUESTS_PER_DOMAIN](https://docs.scrapy.org/en/latest/topics/settings.html#concurrent-requests-per-domain)，原文 923–930 行 | 限定对单个 domain 同时发出的请求数；可用 `DOWNLOAD_SLOTS` 按 domain 改设置 | 现代 crawler 可把并发控制落在 domain slot；文档没有证明多进程/多集群之间共享预算。 |
| [settings: DOWNLOAD_DELAY](https://docs.scrapy.org/en/latest/topics/settings.html#download-delay)，原文 1234–1255 行 | 两个连续请求间最小等待时间；可降低有效并发；可按 domain 设置 | 固定间隔是可执行机制；与请求并发上限共同决定吞吐。 |
| [AutoThrottle](https://docs.scrapy.org/en/latest/topics/autothrottle.html)，原文 326–376 行 | 以响应 latency / target concurrency 计算目标 delay；下限受 `DOWNLOAD_DELAY` 限制，上限受 `AUTOTHROTTLE_MAX_DELAY` 限制 | 这是按服务器响应时间调节负载的实现例，不是普遍适用的每站许可或跨集群速率协议。 |
| [Jobs: pausing and resuming crawls](https://docs.scrapy.org/en/latest/topics/jobs.html)，状态检查 200，第二次抓取正文 | scheduler 将待执行 requests 持久化到磁盘；duplicate filter 将已访问 requests 持久化；干净停止后可恢复 | 当前 crawler 也需要同时保存 frontier 与去重状态；单独恢复 URL 队列会造成重复/遗漏。JOBDIR 不应被不同 job 共用。 |

## 给 Q&A 的边界

- RFC 规范层：robots 规则的匹配、抓取状态和缓存语义。
- 运营策略层：允许目标列表、4xx 的更保守处理、每站预算、联系方式、暂停开关。
- 实现层：Scrapy 的 domain slots、delay、AutoThrottle 与任务目录仅是一个可查证实例；不外推成 Googlebot 或所有生产 crawler 的实现。
- 访问只针对文档站点。没有对任意目标网站执行 crawler、DNS 查询、端口探测或写操作。
