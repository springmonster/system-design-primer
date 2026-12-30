# Q&A-第三章：系统设计面试的四步框架

> 配套书：`System Design Interview by Alex Xu` 第三章 A FRAMEWORK FOR SYSTEM DESIGN INTERVIEWS（PDF 第 42–50 页，markdown 第 553–754 行；p.51 已是第四章）。
> 素材与查证底稿：`Q&A/notes/第三章-查证-面试流程与评分.md`、`Q&A/notes/第三章-查证-图示安全.md`、`Q&A/.scratch/第三章-fragments.md`。
> 链接检查日期：2026-12-30（HTTP 状态见附录 B）。

## 怎么读这篇文档

这一章只有 9 页，教的是「怎么打这场面试」：四步框架、时间分配、Dos/Don'ts。它不是架构知识，但全书后面 13 道设计题都按这四步走，所以框架里的坑会被每一章复制。本文做两件事：一是补书里「给了原则没给做法」的部分——时间跑偏了砍什么、澄清问题问什么、trade-off 怎么说出口、卡住了怎么开口；二是审查 4 张示例图，它们是全书第一次出现架构草图，但画法有安全隐患（令牌放 URL、CDN 挡在个性化接口前），而且第 11 章原样复用了这些图。读完你应该能带着一张检查清单进面试，而不是背四步名字。

## 一句话结论速查

| # | 书中遗留问题 | ⭐ 最佳实践 | 不建议默认用 |
|---|---|---|---|
| 1 | 考官按什么打分，书只给了形容词 | 用「需求 / 设计 / 深度 / 沟通」四个方向自检，每个方向留下一件可观察证据（写下的假设、比较过的方案、画出的失败路径、复述过的反馈）；公司评分表不公开，别信「XX 公司 rubric」 | 背 Dos/Don'ts 当表演脚本；堆技术名词不说解决什么 |
| 2 | 澄清问题只有 4 个例子，没清单 | 两段式：功能 3 问（谁用、做什么、不做什么）+ 非功能 4 问（规模、延迟、可用性、一致性），用「假设确认式」逐条让面试官点头 | 开放式乱问；只问规模不问延迟和一致性 |
| 3 | 图 3-1 / 3-3 把 auth_token 放 URL | 令牌放 `Authorization: Bearer` 头；白板图上口头说明「token 在 header，不在 URL」 | `?auth_token=...`（进日志、历史、Referer；RFC 9700 明令禁止） |
| 4 | trade-off 天天挂嘴边，没教怎么说出口 | 条件句模板：「在 X 条件下选 A，因为 Y；如果 Z 变了就换 B」；平时用 ADR 五段练 | 「各有优劣」；没权衡的环节硬造权衡 |
| 5 | 示例图只画正常路径：CDN 挡个性化接口、无持久层、无 miss 回边、认证与限流无先后 | 画完图过五问：数据存哪、miss 回哪、谁挂了会怎样、认证在限流前还是后、CDN 前面是不是公共内容 | 照抄图 3-4 的 CDN 位置；把缓存当唯一存储 |
| 6 | deep dive 挑不出重点、卡住没话术 | 进门先问「你想重点看哪块」，再用三准则定；卡住用三句话求助 | 沉默硬想两分钟；死磕不熟的组件 |
| 7 | 四步框架没有安全 / 韧性 / 选型的位置 | 每步一个检查点：Step 2 画完问「箭头都可信吗」，Step 3 每个组件问「挂了会怎样、备选是谁、数据怎么保护」，Step 4 列改进 | 把安全和运维留到「有时间再讲」 |
| 8 | 时间分配只有一张表，跑偏了怎么办没讲 | 三个 checkpoint + 最小输出物；落后先砍深入广度不砍收尾；60 分钟按 4/3 换算（无来源，按比例推） | 没有检查点，一口气画到面试官喊停 |

## 名词与缩写速查

| 术语 | 一句话解释 | 参考 |
|---|---|---|
| 四步框架 | 理解问题定范围 → 高层设计 → 深入设计 → 收尾 | 本书 p.42–50 |
| 功能需求 / 非功能需求（NFR） | 系统要做什么 vs 系统要做得怎样（规模、延迟、可用性、一致性、安全） | [Azure Well-Architected 五支柱](https://learn.microsoft.com/en-us/azure/well-architected/)、[AWS Well-Architected 六支柱](https://aws.amazon.com/architecture/well-architected/) |
| buy-in | 面试官对你的方案点头认可，再往下走 | 本书 p.44 |
| deep dive | 深入设计：挑 1–2 个关键组件讲到数据结构和失败路径 | 本书 p.46–47 |
| red flag / over-engineering | 减分信号 / 过度设计：为了「纯粹」堆组件，忽略代价 | 本书 p.42 |
| trade-off | 权衡：选 A 得到什么、放弃什么、什么条件下该换 | 本书 p.42、p.50 |
| rubric / 评分锚点 | 评分表 / 每个分数档对应的「可观察表现」；锚点按级别变 | [interviewersignal 整理（第三方，非官方）](https://interviewersignal.com/blog/system-design-interview-scoring-rubric) |
| ADR（Architecture Decision Record） | 一页纸记录一个架构决策：标题 / 背景 / 决策 / 状态 / 后果 | [adr.github.io](https://adr.github.io/)、[Nygard 2011](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) |
| Bearer token / Authorization 头 | 令牌放请求头 `Authorization: Bearer <token>` 传给服务器 | [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) |
| OAuth 2.0 安全 BCP（RFC 9700） | 2025 年发布的 OAuth 最佳实践，§4.3.2 禁止令牌走 URL 查询参数 | [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) |
| 共享缓存 / 私有缓存 | CDN、代理是共享缓存（一份响应给多人）；浏览器是私有缓存（只给一个人） | [MDN Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control)、[RFC 9111](https://www.rfc-editor.org/rfc/rfc9111) |
| `Cache-Control: private` | 告诉共享缓存「这是个人内容，别存」 | 同上 |
| 限流 / load shedding | 限制单位时间调用次数 / 过载时主动拒绝多余请求；可认证前按 IP、认证后按用户 | [OWASP API4:2023](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)、[AWS Builders' Library](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/) |
| fan-out | 一条帖子分发给所有好友；写时推（push）或读时拉（pull） | 本书 p.171–173 |
| checkpoint / 最小输出物 | 到点检查有没有阶段产出（本文引入，书无此说法） | 本文问题 8 |

## 图示审查表

| 图/表 | 位置 | 问题 | 影响 |
|---|---|---|---|
| 图 3-1 发布流高层设计 | p.45 | ① `POST /v1/me/feed?content=Hello&auth_token={auth_token}`：认证令牌放 URL 查询参数 ② 只有 Post Cache，没有 Post DB（第 11 章 p.169 正文却说 "persist post in the database and cache"） ③ Notification Service 画了但无箭头，不知道通知发往哪 ④ 单台 LB | ①教坏安全习惯（进日志 / 历史 / Referer） ②按图理解帖子不持久化，缓存淘汰即丢 ③④草图可接受，但面试要口头补 |
| 图 3-2 读流高层设计 | p.46 | ① 请求路径只有 News Feed Cache，没有缓存未命中回 DB 的边 ② 单台 LB | 按图理解缓存是唯一存储；读者把「只画正常路径」当成画图规范 |
| 图 3-3 发布流详细设计 | p.48 | ① 仍把 auth_token 放 URL ② Authentication 与 Rate Limiting 画成并列方框，无先后 ③ 仍无 Post DB ④ 单台 LB；与第 11 章图 11-4 是同一张图 | ②先限流再认证只能按 IP 限，按用户限流必须先认证 ③图文矛盾 |
| 图 3-4 读流详细设计 | p.49 | ① CDN 画在客户端与 LB 之间，挡在个性化接口 `/v1/me/feed` 前——第 11 章 p.174 正文却说 CDN 放的是 "media content" ② 无 miss 回 DB 的边 ③ 认证与限流仍并列 ④ 单台 LB；与图 11-7 是同一张图 | ①每用户内容不能进共享缓存；图教的心智模型是「CDN 是 API 第一跳」，配置错就是隐私泄露 |
| 表：时间分配 | p.50 | 只有 45 分钟一张表；无 checkpoint、无最小输出物、无跑偏处理；书自述 "a very rough guide" | 读者不知道落后了砍什么 |

![图 3-4：读流详细设计，CDN 画在客户端与 LB 之间、挡在 /v1/me/feed 前](../markdown/assets/p049-img01.png)

## 问题 1：考官按什么打分，书只给了形容词

**书中在哪**：p.42 开篇「What is an interviewer looking for」：协作、抗压、处理歧义、会提问；red flags：过度设计、狭隘、固执。p.50 Dos/Don'ts 15 条。

**问题是什么**：书告诉你面试官「想看什么」，但没告诉你「怎么算做到了」。对候选人的后果是：不知道哪句话加分、哪句话减分，只能凭感觉。业界公开的信息比书多一点，但也不多。Meta 公开的系统设计考察方向是四个（经第三方整理，官方页本次未核实）：Problem navigation——能不能把模糊问题收敛成一组需求；Solution design——设计能不能跑通；Technical excellence——该深入时深入、说出依赖和权衡、处理风险和故障点；Technical communication——讲清理由、接住反馈。Amazon 的建议是澄清需求、拆 5–7 个高层模块、覆盖运维与韧性、多方案时比较后选一个并说明理由。Google 只说「每个候选用同一套 rubric、看思路不看答案」。三家公司都没公开面试官填的表，网上流传的「XX 公司评分表」都是重构。对候选人最有用的是把四个方向变成四件可观察的事：写下来的假设清单、能走通一条请求路径的图、一个讲到失败处理的组件、每次改方案都说「因为你刚才说 X」。面试官最后写评语靠的是这些事实，不是印象。

**名词先看懂**：rubric / 评分锚点、red flag、over-engineering，见名词速查表。

**可选方案**（先按三类框架自查：解决它 / 绕开它 / 消除它）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 四方向自检（解决它） | 业界通用（主流） | 用 Meta 公开的四个方向做自检表，每个方向准备一件「可观察证据」 | 方向是公司公开的，权重不公开 | 所有面试 |
| 第三方六维评分表（解决它） | 业界通用（特定场景） | 需求 / 高层设计 / 数据模型 / 扩展与可靠性 / 权衡 / 沟通六维，每维 1–5 分按级别锚点 | 供应商整理，非官方；权重是起点不是标准 | 模拟面试互评、面试官训练 |
| 留证据不猜表（消除类） | 业界通用（主流） | 不猜标准，专注把「假设、方案比较、失败路径、理由」留在白板上，证据自然覆盖所有方向 | 不保证命中特定公司的权重 | 所有面试 |
| 只背 Dos/Don'ts | 过渡方案 | 背 15 条行为清单 | 知道该做什么，不知道做到了没 | 第一遍准备 |
| 猜考官 rubric 表演 | 不推荐 | 按网上流传的「大厂评分表」逐条表演 | 表不公开；表演痕迹本身就是 red flag | 不建议 |

**⭐ 最佳实践**：留证据，不猜表。你能控制的只有让事实可见：假设写在白板一角；每个关键选择说一个备选和不选的原因；至少一个组件讲到「它挂了会怎样」；被纠正后先复述对方的点再改。这四件事分别对应四个方向，也是书里 Dos 的可执行版。

**伪代码（最佳实践：面试中的自检回路）**：

```text
# 每完成一个阶段花 10 秒自检；漏的记到白板角落，收尾时补
function self_check(stage):
    evidence = {
        "假设可见": board.has("假设区"),            # 导航
        "说过备选": last_decision.alternative != null,  # 权衡
        "失败路径": diagram.has_miss_or_failure_edge(), # 深度
        "复述反馈": last_feedback.repeated_back,     # 沟通
    }
    missing = [k for k in evidence if not evidence[k]]
    if stage == "wrap_up" and missing:
        return "收尾前补：" + missing              # 失败路径：漏了就在收尾补
    if len(missing) >= 3:
        return "暂停深入，先补 " + missing[0]       # 失败路径：落后太多，先补最关键的
    return "继续"
```

**延伸阅读**：[Amazon SDE III 面试准备（官方，系统设计部分为视频）](https://amazon.jobs/content/en/how-we-hire/sde-iii-interview-prep)、[oneby7：各公司公开的评分维度整理（第三方）](https://oneby7.com/system-design/how-a-system-design-interview-is-scored)、[interviewersignal 六维评分表（第三方）](https://interviewersignal.com/blog/system-design-interview-scoring-rubric)。

## 问题 2：澄清问题只有 4 个例子，没给清单

**书中在哪**：p.43 Step 1 的 4 个问题（功能、用户数、增长、技术栈）+ p.44 news feed 示例对话（6 问）。

**问题是什么**：书的示例对话问的是：移动还是 Web、最重要的功能、排序方式、好友上限 5000、10M DAU、有没有媒体。全是「功能 + 规模」，一个字没问延迟、可用性、一致性、数据保留、合规——也就是非功能需求（NFR：系统要做得怎样，而不是做什么）。读者背下这 6 个例子，换一道题（短链接、聊天）就不知道该问什么。donnemartin 的 system-design-primer 给了 8 个通用问题（谁用、怎么用、多少用户、系统做什么、输入输出、多少数据、每秒请求、读写比），同样偏功能与规模。工业界对 NFR 的分类可以借云厂商的架构框架：Azure 五支柱（可靠性、安全、成本、运维、性能效率）、AWS 六支柱。面试不要求全问，但「延迟目标、可用性目标、一致性要求、数据保留多久」几乎每道题都该碰一下，因为它们直接决定选型：要强一致就不能随便加缓存，要几个九决定要不要多机房。

**名词先看懂**：功能需求 / NFR、信封估算，见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 两段式清单（解决它） | 业界通用（主流） | 功能 3 问（谁用、做什么、明确不做什么）+ 非功能 4 问（规模、延迟、可用性、一致性），再加 1 问「最看重什么」 | 要控制在 10 分钟内 | 所有面试 |
| 假设确认式提问（消除类） | 业界通用（主流） | 不问开放题，先给假设「我假设读多写少、可最终一致、P99 500ms，对吗？」让面试官点头或纠正 | 假设要合理，乱猜显得不专业 | 熟悉的题型、面试官话少 |
| 从数字推导缺什么（绕开类） | 业界通用（特定场景） | 先问 DAU 和读写比，算出 QPS 再看缺延迟还是缺存储，缺什么问什么 | 要心算快；可能漏合规类需求 | 估算型题、时间紧 |
| 照抄书中 4 问 | 过渡方案 | 功能 / 用户数 / 增长 / 技术栈 | 漏 NFR，设计出来不知道为谁优化 | 第一遍练手 |
| 不问直接画 | 不推荐 | 上来就画 LB + 服务 + DB | 书明说这是 red flag | 不建议 |

**⭐ 最佳实践**：两段式清单 + 假设确认式。1 分钟问功能和范围（含「不做什么」），再用 1–2 分钟用假设句抛出 NFR。每条得到确认就写到白板「假设区」。好处是把开放题变选择题，面试官话少也能推进；代价是假设错的时候要大方接受纠正——书里说「写假设到白板，后面可能要用」，正是为了收尾时回查。

**伪代码（最佳实践：两段式澄清）**：

```text
function clarify(interviewer):
    functional = ["谁用", "做什么", "明确不做什么"]
    nfr = {规模: "DAU 与读写比", 延迟: "P99 目标", 可用性: "几个九", 一致性: "强一致还是最终一致"}
    for q in functional:
        scope[q] = interviewer.ask(q)                 # 开放问，拿到范围
    board.write("假设区", scope)
    for k in nfr:
        guess = default_assumption(k, scope)          # 先给自己的假设
        reply = interviewer.confirm(k + " 我假设 " + guess + "，对吗？")
        if reply == "你定":
            board.append("假设区", k + "=" + guess)   # 面试官不答：写下来继续
        else:
            board.append("假设区", k + "=" + reply)   # 被纠正：以面试官为准
        if elapsed_minutes() >= 10:                   # 失败路径：澄清超时
            board.append("假设区", "其余按默认假设")
            break
    return scope
```

**延伸阅读**：[donnemartin/system-design-primer Step 1 问题清单](https://github.com/donnemartin/system-design-primer)、[Azure Well-Architected 五支柱](https://learn.microsoft.com/en-us/azure/well-architected/)、[AWS Well-Architected 六支柱](https://aws.amazon.com/architecture/well-architected/)。

## 问题 3：图 3-1 和 3-3 把认证令牌放在 URL 里

**书中在哪**：p.45 图 3-1、p.48 图 3-3，请求行写成 `POST /v1/me/feed?content=Hello&auth_token={auth_token}`；第 11 章 p.168 的正式 API 定义同样把 `auth_token` 列为 Params；图 11-4（p.171）与图 3-3 是同一张图。

**问题是什么**：这是全书第一次出现带认证的 API，画法是令牌跟在 URL 查询参数里。问题不是随手一画——第 11 章正式定义 API 时也这么写，说明作者把它当成了正常做法。但 URL 会留在三处：服务器访问日志、浏览器历史、指向第三方资源的 Referer 头。令牌进了日志，运维和日志系统都能看到；进了历史，共用电脑的人能翻到；进了 Referer，页面上任何一张第三方图片都能拿到。所以 2025 年发布的 OAuth 2.0 安全最佳实践 RFC 9700 直接写了「Clients MUST NOT pass access tokens in a URI query parameter」；更早的 RFC 6750 说「除非没办法放进 Authorization 头或请求体，否则 SHOULD NOT 用 URL」；OWASP 会话管理清单的理由一样。对面试的意义：面试官如果懂安全，看到 `?auth_token=` 会扣分；如果不懂，你主动说一句「token 应该在 Authorization 头里，这里只是简化」就是加分。

**图示审查**：图 3-1 与图 3-3 的请求行；第 11 章图 11-4 原样复用，API 定义 p.168 也是参数式。

![图 3-3：发布流详细设计，auth_token 在 URL 查询参数里](../markdown/assets/p048-img01.png)

**名词先看懂**：Bearer token / Authorization 头、RFC 9700，见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| Authorization 头传 Bearer token（解决它） | 业界通用（主流） | `Authorization: Bearer <token>`，服务器从头上读 | 移动端 / Web 端都要能设请求头（浏览器 fetch 可以） | 所有 API |
| HttpOnly Cookie（解决它） | 业界通用（主流） | 浏览器自动带，JS 读不到，防 XSS 窃取；配 Secure + SameSite | 有 CSRF 风险要配 Token；跨域麻烦 | 浏览器 Web 应用 |
| 白板口头修正（绕开类） | 业界通用（特定场景） | 图照书画，嘴上说「token 实际在 header」 | 图本身还是错的，考官不一定在听 | 时间紧、照书复习 |
| 不画认证细节（消除类） | 业界通用（特定场景） | 白板只画一个 Auth 框，不写具体传法 | 考官追问传法时要答得上 | 高层图阶段 |
| 请求体传令牌 | 过渡方案 | 只适合 POST | GET 没有请求体，读接口用不了 | 极少数无法设头的客户端 |
| URL 查询参数 | 不推荐 | `?auth_token=...` | 进日志 / 历史 / Referer；RFC 9700 MUST NOT | 不建议 |

**⭐ 最佳实践**：白板上写 `Authorization: Bearer <token>` 或只画一个 Auth 框；浏览器端产品用 HttpOnly Cookie，纯 API / 移动端用 Authorization 头。适用前提：HTTPS——令牌不管放哪，明文传输都等于裸奔。考官按书追问「token 放 URL 有什么问题」，答三处泄露加一句 RFC 9700 就够。

**伪代码（最佳实践：网关层认证）**：

```text
function authenticate(request):
    auth = request.headers["Authorization"]          # 只从头读，不读 URL
    if auth is missing or not auth.startswith("Bearer "):
        return 401 + "WWW-Authenticate: Bearer"      # 失败路径：没带或格式错
    token = auth.remove_prefix("Bearer ")
    if request.url.query.contains("auth_token"):      # 兼容老客户端的兜底
        log_security_event("token_in_url", request.path)  # 只记路径，不记完整 URL
        token = request.url.query["auth_token"]
    claims = verify_signature_and_expiry(token)      # 验签 + 过期
    if claims is invalid:
        return 401                                   # 失败路径：伪造或过期
    if not claims.audience.contains(service_name):
        return 403                                   # 失败路径：别人的令牌
    request.user = claims.sub
    access_log.write(path_only(request))             # 日志不含查询串
    return continue(request)
```

**延伸阅读**：[RFC 9700 §4.3.2 Access Token in Browser History](https://www.rfc-editor.org/rfc/rfc9700)、[RFC 6750 §2.3 URI Query Parameter](https://www.rfc-editor.org/rfc/rfc6750)、[OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)。

## 问题 4：trade-off 天天挂嘴边，但没教怎么说出口

**书中在哪**：p.42「delight in design purity and ignore tradeoffs」；p.44 Step 2「Ask for feedback」；p.50 Dos「Suggest multiple approaches if possible」。

**问题是什么**：书反复说权衡重要、过度设计是病、要「suggest multiple approaches」，但从头到尾没给一句「怎么说权衡」。读者知道该讲，开口却只有「各有优劣」四个字。说不清的根因是缺结构：没说清在什么条件下选谁、为什么、什么情况下会换。业界书面版的结构是 ADR（Architecture Decision Record，架构决策记录）：Nygard 2011 年提的五段——标题、背景（写清互相冲突的「力」，价值中立，只描述事实）、决策（「We will …」）、状态、后果（决策后的新局面）。口头版压成一句条件句：「在 X 条件下我选 A，因为 Y；如果 Z 变了就换 B」。这句话同时证明三件事：你知道条件（需求）、知道代价（Y）、知道边界（Z）。Nygard 说不写决策记录的后果是新人只能「盲目接受」或「盲目推翻」；面试里说不清权衡的后果是考官只能「盲目打分」。

**名词先看懂**：trade-off、ADR，见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 条件句模板（解决它） | 业界通用（主流） | 「在 X 条件下选 A 因为 Y；Z 变了换 B」 | 要事先想清 X / Y / Z，临时组织会卡 | 面试口头 |
| ADR 五段（解决它） | 业界通用（主流） | 标题 / 背景 / 决策 / 状态 / 后果，一页一个决策 | 面试没时间写，适合模拟后复盘 | 书面记录、团队评审 |
| 默认最佳实践跳过（消除类） | 业界通用（主流） | 没有真实权衡的环节直接用业界默认（HTTPS、幂等键），一句带过，把时间留给真有权衡的地方 | 要分得清哪些是默认、哪些是权衡 | 所有面试 |
| 先结论后理由（绕开类） | 业界通用（特定场景） | 「我选 A。理由两条……备选是 B，不选因为……」 | 没说切换条件，深度不够 | 时间紧 |
| 每个点硬造权衡 | 不推荐 | 没有真正差异的选择也说「各有优劣」 | 浪费时间，显得没有判断 | 不建议 |

**⭐ 最佳实践**：条件句模板，平时用 ADR 练。面试里每个关键选择只说一个备选，用条件句收尾；没权衡的直接说「这是业界默认，不展开」。适用前提：你真的能说出 Y（代价）——说不出来就说明还没想清，这时候宁可不提备选，把球抛给考官。

**伪代码（最佳实践：口头权衡的结构化表达）**：

```text
# 每个关键选择按「结论 → 条件 → 代价 → 切换条件」说
function state_tradeoff(decision):
    alt = decision.alternative
    if alt is null:
        return "选 " + decision.choice + "，这是业界默认，不展开"    # 消除类
    cost = decision.cost_of(alt)                # 备选的代价，如「运维多一套组件」
    trigger = decision.switch_trigger()         # 什么条件下备选更好
    if cost is unknown:
        return "选 " + decision.choice + "；备选 " + alt + " 的代价我还没想清"  # 失败路径：坦白
    if trigger is null:
        return "在 " + decision.context + " 下选 " + decision.choice +
               "，因为 " + cost + "；切换条件我没想到，你怎么看？"  # 失败路径：把球给考官
    return "在 " + decision.context + " 下选 " + decision.choice +
           "，因为 " + cost + "；如果 " + trigger + "，换 " + alt
```

**延伸阅读**：[adr.github.io](https://adr.github.io/)、[Michael Nygard：Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)。

## 问题 5：示例图只画了正常路径——CDN 挡在个性化接口前，缓存没有回源边

**书中在哪**：p.45 图 3-1、p.46 图 3-2、p.48 图 3-3、p.49 图 3-4；书说细节在第 11 章解释（p.44）。第 11 章图 11-4（p.171）、11-7（p.174）与图 3-3、3-4 是同一张图。

**问题是什么**：四张图是全书的「面试白板图范本」，但它们只画了请求成功时的路径，有三类问题。第一类是位置错：图 3-4 把 CDN 画在客户端和负载均衡器之间，挡在个性化接口 `/v1/me/feed` 前面。CDN 是共享缓存——一份响应发给很多人——而每个用户的 feed 恰恰不能共享；第 11 章正文自己说 CDN 放的是「media content」，图却画在 API 路径上。现代 CDN 默认不缓存带 `Set-Cookie` 或 `Cache-Control: private` 的响应，所以照图配置多数情况不会真的泄露；但它教的心智模型是错的：CDN 应该挂在媒体和静态资源的旁路上，不该是 API 的第一跳。第二类是缺存储：图 3-1 和 3-3 只有 Post Cache 没有 Post DB，第 11 章正文却写「persist post in the database and cache」；读路径六步全在缓存里，缓存未命中回哪里没有一个字，只用一句「cache miss rate is low」带过。按图理解，缓存是唯一存储，淘汰即丢。第三类是缺顺序：认证和限流画成并列方框，而按用户限流必须先认证。这三类都是第一章 retro 说的「只画正常路径」。

**图示审查**：见开头图示审查表；下图是发布流，只有 Post Cache 没有 Post DB。

![图 3-1：发布流高层设计，Post Cache 是唯一存储](../markdown/assets/p045-img01.png)

**名词先看懂**：共享缓存 / 私有缓存、`Cache-Control: private`、限流 / load shedding、fan-out，见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 画完图过「五问」（解决它） | 业界通用（主流） | 数据存哪、miss 回哪、谁挂了会怎样、认证在限流前还是后、CDN 前面是不是公共内容 | 多花 2 分钟 | 白板图画完、评审 |
| 修正画法（解决它） | 业界通用（主流） | CDN 只连媒体 / 静态资源；补 Post DB 和 News Feed DB；缓存画 miss 回源虚线；认证 → 限流串行；LB 画两条 | 图更密，面试时间紧 | 详细设计阶段 |
| 口头补一句（绕开类） | 业界通用（特定场景） | 图照书，「这里简化了：缓存 miss 回 DB，CDN 只放媒体」 | 考官不一定在听；图错了就是错了 | 高层图阶段 |
| 分层画图（消除类） | 业界通用（特定场景） | 先画客户端 / 服务 / 存储三层，确认再加组件；不确定的组件不画 | 少展示细节，深度分可能低 | 不熟的题、时间紧 |
| 照抄图 3-4 | 不推荐 | CDN 挡在 API 前、缓存当唯一存储 | 安全与正确性都错 | 不建议 |

**⭐ 最佳实践**：高层图阶段口头补一句，详细图阶段修正画法。具体改法：CDN 从 API 路径上拿掉，画在 News Feed Service 旁边指向「媒体 URL」；Post Cache 旁加 Post DB，News Feed Cache 旁加 News Feed DB，画一条虚线「miss → DB」；Authentication → Rate Limiting 画成串行，边缘再加一个「IP 粗限流」在认证前。适用前提：面试官想看深度——高层图阶段把图画太密就是过度设计。

**伪代码（最佳实践：读路径带 miss 回源与分层限流）**：

```text
function get_feed(request):
    if not ip_limit.allow(request.ip):            # 认证前的粗限流，挡 DoS
        return 429 + "Retry-After"                # 失败路径：超限
    user = authenticate(request)                  # 认证在前
    if user is null: return 401                   # 失败路径：未登录
    if not user_limit.allow(user.id):             # 认证后按用户限流
        return 429 + "Retry-After"                # 失败路径：超限

    ids = news_feed_cache.get(user.id)
    if ids is null:                               # 失败路径：缓存 miss
        ids = news_feed_db.fetch(user.id)         # 回源
        if ids is empty:
            ids = fanout_on_read(user.id)         # 惰性构建，不活跃用户常见
        if ids is not null:
            news_feed_cache.put(user.id, ids)     # 回填；回填失败不影响响应
    if db_unreachable and ids is null:
        return 503 + "Retry-After"                # 失败路径：DB 也挂，降级

    posts = post_cache.mget(ids) or post_db.mget(ids)   # miss 回 DB
    media_urls = cdn.sign(posts.media)            # CDN 只服务媒体
    return hydrate(posts, media_urls) + "Cache-Control: private"   # 禁共享缓存
```

**延伸阅读**：[MDN Cache-Control（private 与共享缓存）](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control)、[RFC 9111 HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111)、[Cloudflare 默认缓存行为](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/)、[OWASP API4:2023 Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)。

## 问题 6：deep dive 挑不出重点，卡住了没话术

**书中在哪**：p.46 Step 3「identify and prioritize components」；p.47 两个示例（短链接看哈希函数、聊天看延迟和在线状态）；p.50「If you get stuck, don't hesitate to ask for hints」。

**问题是什么**：书说要和面试官一起挑组件、卡住要问提示，但没说怎么挑、怎么开口。两个缺口。挑组件：书给了两个例子，没给准则。卡住：书只有一句「don't hesitate」，没给话术，而「卡住」有两种——不知道怎么做，和知道做法但被追问逼到墙角——两种开口方式不一样。面试官沉默不配合也没讲。准则其实不复杂：优先深入「在读写关键路径上、面试官暗示过、你自己最熟」三者交集最大的那个组件；三者冲突时，面试官的暗示 > 关键路径 > 自己的熟悉。卡住的解法是把「我不知道」改成「我在这两个方向里选，你指一个」——面试官愿意接这种球。书里 p.46 其实给了暗示：「Sometimes, the interviewer may give off hints」——提示是一直在给的，看你会不会接。

**名词先看懂**：deep dive、buy-in，见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 开门问重点（消除类） | 业界通用（主流） | 进 deep dive 前问「你想重点看哪块？我建议看 X 和 Y」 | 面试官可能说「你定」，那就要自己有备选 | 所有面试 |
| 三准则挑组件（解决它） | 业界通用（特定场景） | 关键路径 ∩ 面试官暗示 ∩ 自己最熟，取交集最大 | 准则是经验，不是定律 | 面试官不指定时 |
| 三句话求助（解决它） | 业界通用（主流） | 说我试过什么 → 说我卡在哪 → 问一个具体的方向问题 | 暴露短板，但比沉默好 | 真的卡住 |
| 卡住换组件（绕开类） | 业界通用（特定场景） | 「这块我先放一下，先看 Y，等会儿回来」 | 回不来就是漏；要记在白板上 | 对某个组件没思路 |
| 沉默硬想 | 不推荐 | 一个人盯白板两分钟 | 书明说 don't think in silence | 不建议 |
| 死磕不熟组件 | 不推荐 | 面试官暗示换，你偏不换 | 书里的 red flag：固执 | 不建议 |

**⭐ 最佳实践**：进门先问重点，再用三准则定；卡住用三句话求助。话术：「我试过 A 和 B，问题是 X；你觉得该往存储层还是往缓存层想？」适用前提：真的试过——没试过就问，是在要答案，考官听得出来。

**伪代码（最佳实践：挑组件 + 卡住求助）**：

```text
function pick_deep_dive(components, interviewer):
    hinted = interviewer.hints()                 # 考官点名或点头的组件
    if hinted is empty:
        hinted = interviewer.ask("我想深入 X 和 Y，你更想看哪个？")   # 开门问
    candidates = [c for c in components
                  if c.on_critical_path and c in hinted and i.know(c)]
    if candidates is empty:                      # 失败路径：三者无交集
        candidates = hinted or [c for c in components if c.on_critical_path]
    return max(candidates, key=importance)

function when_stuck(problem, tried, interviewer):
    if silence_minutes() >= 1:                   # 失败路径：沉默一分钟就该开口
        interviewer.say("我试过 " + tried + "，卡在 " + problem +
                        "；该往存储层还是缓存层想？")        # 三句话
        hint = interviewer.reply()
        if hint is null:                         # 失败路径：考官不接
            board.park(problem)                  # 记到「待回头」区
            return next_component()              # 换组件继续，收尾时回头
        return apply(hint)
```

**延伸阅读**：[donnemartin/system-design-primer Step 3–4](https://github.com/donnemartin/system-design-primer)、本书第 11 章 p.171–173（deep dive 实例：fan-out 两种模型的权衡）。

## 问题 7：四步框架里没有安全、韧性、选型的位置（全书性缺失）

**书中在哪**：p.42–50 四步框架全文；Step 4（p.49）提到 error cases 和 operation issues「值得聊」，但只是「可以聊」。

**问题是什么**：第一章 retro 发现书从头到尾不讲安全、调用韧性和数据库选型方法论。到了讲「面试流程」的这一章，这三个主题依然没有位置：Step 1 的问题清单没有「合规 / 安全要求」，Step 2 的组件清单没有「认证 / 加密」，Step 3 的深入示例没有「超时 / 重试」，只有 Step 4 把错误案例和运维列为可选话题。按框架走的候选人，设计里天然没有安全与韧性。Amazon 公开的面试建议明确要求「覆盖运维与韧性」（经第三方整理）——说明业界面试是看的。本章的四张图就是证据：令牌放 URL、认证与限流无先后、没有失败路径，全都是「框架里没有位置」的直接后果。修法不是加第五步，而是给每步加一个检查点，把交叉关切揉进现有四步。

**名词先看懂**：load shedding、限流、ADR，见名词速查表；熔断 / 超时 / 重试见第一章 Q&A 问题 14–15；选型三问见第一章问题 13。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 每步加检查点（解决它） | 业界通用（主流） | Step 1 问一句合规；Step 2 画完问「箭头都可信吗」；Step 3 每个组件问「挂了会怎样、为什么选它、数据怎么保护」；Step 4 列改进 | 每步多 30 秒 | 所有面试 |
| 交叉关切清单（消除类） | 业界通用（特定场景） | 开场确认「今天要不要覆盖安全 / 运维」，不要就不花时间 | 面试官说「要」而你没准备 | 范围明确的面试 |
| 全放 Step 4（绕开类） | 业界通用（特定场景） | 收尾时统一讲错误案例、运维、安全、选型理由 | 时间不够就讲不到；设计里没体现 | 时间被前面占满 |
| 面试官问才讲 | 过渡方案 | 被问到再答 | 主动提才是加分 | 第一遍练手 |
| 完全不讲 | 不推荐 | 设计完就停 | 过载、故障、选型理由都是面试必考 | 不建议 |

**⭐ 最佳实践**：每步一个检查点，写成白板角落的四个小标签：合规 / 箭头可信 / 挂了会怎样 / 选型理由。Step 3 深入任何一个组件时固定问三句：它挂了会怎样（超时、重试、降级）、它为什么是这个选型（备选是谁）、它的数据怎么保护（认证、加密）。适用前提：面试官没有明确说「今天只看 X」——说了就按面试官的来，但收尾时提一句「安全 / 运维我今天没覆盖」。

**伪代码（最佳实践：框架内的交叉关切检查点）**：

```text
function run_interview(question, interviewer):
    scope = clarify(question, interviewer)
    scope.compliance = interviewer.ask("有合规或安全要求吗？")   # Step 1 检查点
    design = high_level(scope)
    for arrow in design.arrows:                     # Step 2 检查点：箭头可信吗
        if arrow.to in ["DB", "cache", "queue"] and not arrow.has_timeout:
            design.annotate(arrow, "timeout + retry")   # 补韧性
    component = pick_deep_dive(design, interviewer)
    for q in ["挂了会怎样", "备选是谁，为什么选它", "数据怎么保护"]:   # Step 3
        if i.cannot_answer(q):                      # 失败路径：答不上
            board.park(q)                           # 记下，收尾坦白
            continue
        explain(q)
    wrap_up(design, parked=board.parked)            # Step 4：改进项 + 没答上的
    if elapsed_minutes() > 40:                      # 失败路径：超时
        return summarize_in_one_sentence(design)    # 保住 recap
```

**延伸阅读**：[AWS Builders' Library：Using load shedding to avoid overload](https://aws.amazon.com/builders-library/using-load-shedding-to-avoid-overload/)、[OWASP API Security Top 10 2023 — API4](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)、本仓库 `Q&A-第一章.md` 问题 13–15（选型方法论、安全、调用韧性）。

## 问题 8：时间分配只有一张表，跑偏了怎么办没讲

**书中在哪**：p.50 时间分配表（Step 1 3–10 分钟、Step 2 10–15、Step 3 10–25、Step 4 3–5），书自己说「a very rough guide」；p.46「Time management is essential」。

**问题是什么**：表只给正常情况。真实面试会跑偏：澄清问太久、高层图画到考官打哈欠、深入一个组件出不来。书没讲三件事：怎么发现跑偏（没有检查点）、落后了砍什么（砍深入广度还是砍收尾？）、60 分钟怎么换算。第三方整理的时长可以对照（均非官方）：interviewersignal 给的 45–60 分钟典型分布是需求 5–10、高层 10–15、数据模型 10、扩展与可靠性 10–15；reintech 给的 60 分钟是 5 + 10 / 15 / 15 / 10 改需求 / 5 提问。它们和书大同小异，差别都在「改需求」那 10 分钟——考官中途改约束是常见操作，要预留。原则有两条：落后先砍深入的广度（少深入一个组件），不砍收尾，因为收尾是考官记忆最深的三分钟；主动收比被叫停好。

**名词先看懂**：checkpoint / 最小输出物（见名词速查表）、deep dive。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 每步 checkpoint + 最小输出物（解决它） | 业界通用（主流） | 到点看产出：Step 1 假设清单、Step 2 能走通一条路径的图、Step 3 一个组件讲到失败路径、Step 4 三条改进 | 要看表，考官可能觉得你在赶 | 所有面试 |
| 落后砍广度不砍收尾（绕开类） | 业界通用（主流） | 深入从两个组件减到一个，recap 保留 | 少展示一个组件 | 落后 5 分钟以上 |
| 开场对齐重点（消除类） | 业界通用（特定场景） | 开场问「今天重点考察哪一步」，分配跟着重点走 | 考官可能说「都看」 | 考官经验丰富 |
| 60 分钟按 4/3 换算 | 过渡方案 | 各步时长乘 4/3，多出的 15 分钟给深入和改需求 | 无来源，按比例推 | 60 分钟面试 |
| 没有检查点 | 不推荐 | 一口气画到考官喊停 | 常见结局：没深入、没收尾 | 不建议 |

**⭐ 最佳实践**：设三个 checkpoint，到点检查最小输出物：第 10 分钟假设清单写完；第 25 分钟高层图能走通一条请求；第 40 分钟一个组件讲完失败路径。落后超过 5 分钟，深入减到一个组件；落后超过 10 分钟，口头说「时间关系，我讲一下这个组件的失败路径就收尾」。60 分钟按比例乘 4/3，多出的时间优先给「中途改需求」。

**伪代码（最佳实践：带 checkpoint 的时间盒）**：

```text
minimum_output = {clarify: "假设清单", high_level: "能走通一条请求的图",
                  deep_dive: "一个组件讲到失败路径", wrap_up: "三条改进"}
deadline = {clarify: 10, high_level: 25, deep_dive: 40, wrap_up: 45}   # 60 分钟乘 4/3

function on_checkpoint(step, board):
    done = board.has(minimum_output[step])
    late = elapsed_minutes() - deadline[step]
    if not done and late > 10:                   # 失败路径：落后 10 分钟
        return announce("时间关系，我讲完这一点就收尾")   # 主动收
    if not done and late > 5:                    # 失败路径：落后 5 分钟还没产出
        shrink(step)                             # 澄清：按默认假设；深入：减到一个组件
    if done and late < -5:                       # 超前：别急着往下走
        use_spare("deep_dive 或改需求")           # 多出的时间给深入
    return continue(next_step)
```

**延伸阅读**：[interviewersignal 六维评分表（含 45–60 分钟时长分布，第三方）](https://interviewersignal.com/blog/system-design-interview-scoring-rubric)、[reintech：How to Run and Score a System Design Interview（第三方）](https://reintech.io/hiring/system-design-interview)、本书 p.50 时间分配表。

## 第二遍重读：漏掉的方案和我还没想透的问题

### 每题还漏了什么

| 问题 | 第一版漏掉的方案 | 一句话说明 | 我的评估 |
|---|---|---|---|
| 1 评分 | 留证据不猜表（消除类） | 不猜 rubric，让白板上的事实覆盖所有方向 | 已补进方案表 |
| 2 澄清 | 假设确认式（消除类）、从数字推导缺什么（绕开类） | 开放题变选择题；算出 QPS 再看缺什么 | 已补进方案表 |
| 3 令牌 | 不画认证细节（消除类）、白板口头修正（绕开类） | 高层图只画 Auth 框 | 已补进方案表 |
| 4 权衡 | 默认最佳实践跳过（消除类）、先结论后理由（绕开类） | 没权衡的环节一句带过 | 已补进方案表 |
| 5 图示 | 分层画图（消除类）、口头补一句（绕开类） | 不确定的组件不画 | 已补进方案表 |
| 6 深入 | 开门问重点（消除类）、卡住换组件（绕开类） | 问一句消除猜测；换组件回头补 | 已补进方案表 |
| 7 交叉关切 | 交叉关切清单（消除类）、全放 Step 4（绕开类） | 开场确认要不要覆盖 | 已补进方案表；**整类缺失**（安全 / 韧性 / 选型在框架里无位置） |
| 8 时间 | 开场对齐重点（消除类）、砍广度不砍收尾（绕开类） | 分配跟着重点走 | 已补进方案表 |

### 我自己还没完全想透的问题

1. **认证前要不要限流、阈值怎么定**：边缘按 IP 粗限流能挡 DoS，但 NAT 后面的公司用户共享一个 IP，容易被误伤。粗限流的阈值该按什么定，我没找到依据。
2. **图 3-4 的 CDN 到底是作者本意什么**：第 11 章正文说 CDN 放媒体，图却画在 API 路径上。是画错，还是当年「CDN 加速 API」的思路？没找到作者解释。
3. **条件句里的「代价 Y」要不要量化**：「运维多一套组件」是定性说法；面试里要不要给数字（多几台机器、多几毫秒）？书里没标准，第二章的估算方法可以接上，但我没想清接口。
4. **评分锚点按哪个级别准备**：第三方说同一个设计 mid / senior / staff 得分不同；初中级读者该按「当前职级」还是「目标职级」的锚点准备？我倾向目标职级，但没有依据。
5. **60 分钟多出的 15 分钟给谁**：按 4/3 换算没有任何来源；interviewersignal 把多出时间给深入，reintech 给改需求。两者冲突时怎么选，没有结论。
6. **「主动收尾」的边界**：落后 10 分钟就主动收，会不会让考官觉得你放弃了？书只说「never give up」，没讲主动收缩和放弃的界线。

### 这次教训

这一章的坑和前两章都不一样：第一章是「组件挂了会怎样」，第二章是「数字从哪来」，第三章是「图教了什么习惯」。四张示例图不是架构题的答案，是白板图范本——范本里的安全隐患（令牌放 URL、CDN 挡个性化接口）会被读者原样复用到每一章。图示审查要把「作者后文怎么解释这张图」一起核对：图 3-3 / 3-4 与图 11-4 / 11-7 是同一张图，缺陷原样保留，正文和图还互相矛盾。另外 fragments 阶段引用的 RFC 8725 并没有「令牌不放 URL」的条文，查证阶段纠正为 RFC 9700 §4.3.2 和 RFC 6750 §2.3——引用 RFC 前必须打开原文 grep 条文，不能凭记忆写链接。

## 附录 A：最佳实践落地顺序

1. 开场前：白板分四区（假设区 / 图 / 待回头 / 改进项），设三个 checkpoint（10 / 25 / 40 分钟）。
2. Step 1：两段式澄清（功能 3 问 + 非功能 4 问），假设写下来；加一句合规。
3. Step 2：先画三层再补组件；画完过五问；每个关键选择用条件句说权衡。
4. Step 3：开门问重点；组件讲到「挂了会怎样、备选是谁、数据怎么保护」。
5. Step 4：三条改进 + 没答上的问题；落后就主动收，保住 recap。
6. 画图习惯：令牌在 Authorization 头；CDN 只连媒体；缓存画 miss 回源；认证 → 限流串行；LB 画两条。

## 附录 B：引用与核实说明

- 书中原文：`../markdown/System Design Interview by Alex Xu.md`，第三章在第 553–754 行（PDF p.42–50，pdftotext 核实；p.51 已是第四章）；第 11 章对照在第 2795–2931 行（PDF p.168–174）。
- 查证底稿：`Q&A/notes/第三章-查证-面试流程与评分.md`、`Q&A/notes/第三章-查证-图示安全.md`。
- 图示审查：本模型无法直接查看图片，图 3-1～3-4 与图 11-4、11-7 共 6 张图用 OCR（tesseract）提取文字后审查，**请以 OCR 结果为准自行复核**。
- 链接检查日期 2026-12-30。已验证 HTTP 200：RFC 9700 / 6750 / 9111、OWASP Session Management / API4、MDN Cache-Control / Referer、Cloudflare 缓存文档（2 页）、AWS Builders' Library、AWS / Azure Well-Architected、adr.github.io、Cognitect 博客、oneby7、interviewersignal、reintech、amazon.jobs SDE III 准备页。donnemartin/system-design-primer 的 github.com 页面在本次会话早段 200、后段超时；引用内容自 raw.githubusercontent.com 的 README（200）读取。
- 未核实 / 需注意：
  - Meta 官方页（400）、Google re:Work（本机不可达）、Medium 工程博客（不可达）、Palantir 博客正文（JS 渲染，archive 快照不可达）——四家的评分维度均经 oneby7 整理或搜索快照获得，未直接核对原文；
  - Amazon 系统设计「六个目标」原文在视频转写里，未提取；
  - ISO/IEC 25010（403）与 Wikipedia NFR / ADR 条目（不可达），NFR 分类改用 Azure / AWS Well-Architected 支柱；
  - 「60 分钟按 4/3 换算」无来源；时间分配表书自述 rough guide，业界无统一标准；
  - 边缘 IP 粗限流阈值无来源。
- 更正：fragments 阶段写的「RFC 8725：令牌不应放 URL」有误，RFC 8725 无此条文；正确出处是 RFC 9700 §4.3.2 与 RFC 6750 §2.3 / §5.3。fragments 里「时间表 p.51」有误，实为 p.50。
