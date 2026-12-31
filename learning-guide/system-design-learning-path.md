# System Design Primer 学习路线：从读懂到独立设计

**建议顺序：先用书的第 1–3 章搭框架，配合 Primer 学组件和估算；再独立做整题，最后用中文 Q&A 检查方案。** 两部分不用各读一遍再开始练习。基础课读到能画出读写路径，就可以做短链；碰到生疏的组件，再回 Primer 查对应小节。

## 两部分怎么用

| 材料 | 用它解决什么 | 什么时候打开 |
|---|---|---|
| **System Design Primer**：[中文 README](../README-zh-Hans.md) · [离线中文页](README-zh-Hans.html) · [英文原版](../README.md) | 学通用概念、组件职责和选型代价；用 `solutions/system_design/` 的题解对照另一种拆法。 | 第一次学某个组件，或做题时卡在「为什么需要它」。 |
| **Alex Xu《System Design Interview》**：[PDF](../system-design-interview/System%20Design%20Interview%20by%20Alex%20Xu.pdf) · [书籍 Markdown](../system-design-interview/markdown/System%20Design%20Interview%20by%20Alex%20Xu.md) · [章节路线与 Q&A 索引](../system-design-interview/Q%26A/阅读路线.md) | 学一个完整系统如何从需求推进到接口、数据流和设计取舍。章后 Q&A 补充图示问题、失败路径、参考来源和伪代码。 | 先按书的题目独立画一版，再看书的方案，最后用 Q&A 复盘。缩写随手查[术语表](../system-design-interview/GLOSSARY.md)。 |

## P0 · 先打地基：三次学习

如果已有后端经验，可以直接做每次的验收题；能不看答案完成，就跳到整题。时间是建议，不是进度门槛。

| 次序 | 读什么 | 动手做什么 | 过关标准 |
|---|---|---|---|
| **1. 请求和数据怎么走** | [书第 1 章](../system-design-interview/markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-1-scale-from-zero-to-millions-of-users)先看扩容顺序；再查 Primer 的[延迟与吞吐量](../README-zh-Hans.md#延迟与吞吐量)、[负载均衡](../README-zh-Hans.md#负载均衡器)、[数据库](../README-zh-Hans.md#数据库)、[缓存](../README-zh-Hans.md#缓存)和[异步](../README-zh-Hans.md#异步)。 | 给一个读多写少的服务画客户端、应用、数据库、缓存和后台任务。标出缓存未命中以及写请求确认的位置。 | 能解释每个框解决什么瓶颈；能说出缓存或数据库不可用时用户看到什么。 |
| **2. 用数字决定架构** | [书第 2 章](../system-design-interview/markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-2-back-of-the-envelope-estimation)；Primer 的[预估计算量](../README-zh-Hans.md#预估计算量)用于对照。 | 假设每天 100 万读、1 万写，平均每次存 1 KB。算平均与峰值每秒请求数、30 天原始写入量，再说清峰值和留存假设。 | 留下单位和公式；让一个数字改变方案，比如说明现阶段为什么只用单库，达到什么量级再考虑分片。 |
| **3. 学会组织一次设计讨论** | [书第 3 章](../system-design-interview/markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-3-a-framework-for-system-design-interviews)；对照 Primer 的[四步法](../README-zh-Hans.md#如何处理一个系统设计的面试题)。 | 选短链先写一页草稿：功能范围、量级、接口和高层图。圈出两个最值得深挖的点，并说一个不做的功能。 | 能在约 10 分钟内从澄清走到一张可讨论的图；讲完知道下一步该验证什么。 |

第一次遇到 CDN（内容分发网络）时，再补 [DNS](../README-zh-Hans.md#域名系统)、[CDN](../README-zh-Hans.md#内容分发网络cdn)和[反向代理](../README-zh-Hans.md#反向代理web-服务器)。做跨副本或跨区设计前，补[可用性与一致性](../README-zh-Hans.md#可用性与一致性)；练聊天前补[通讯](../README-zh-Hans.md#通讯)。每张设计图都过一遍[安全](../README-zh-Hans.md#安全)：哪些请求需要身份，哪些数据不能被共享或重新暴露。

## P1 · 主线整题：按新增能力排序

建议每题安排一次 45–60 分钟练习。每行先开书中题目，只读需求；完成草稿后再看 Q&A 和 Primer 题解。前三题在两套材料中有可比案例，用同一张草稿即可；如果题目范围不同，先把差异写下来。

| 次序 | 章节与对照题 | 练习重点 | 不看材料时要能回答 |
|---|---|---|---|
| **1. 短链** | [书第 8 章](../system-design-interview/markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-8-design-a-url-shortener) · [Q&A](../system-design-interview/Q%26A/Q%26A-第八章.md) · [Primer Pastebin / Bit.ly](../solutions/system_design/pastebin/README.md) | 从一条「短码 → 长链接」映射练接口、唯一性和缓存。Primer 的粘贴板还包含文本内容存储，别把它当成同一个需求。 | 碰撞或客户端重试会发生什么？状态码和缓存指令各控制什么？ |
| **2. 信息流** | [书第 11 章](../system-design-interview/markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-11-design-a-news-feed-system) · [Q&A](../system-design-interview/Q%26A/Q%26A-第十一章.md) · [Primer Twitter](../solutions/system_design/twitter/README.md) | 分开发布与读取；画出写时分发、读时聚合，以及何时用混合方案。Primer 另有搜索用例，第一遍可跳过。 | 大作者发帖时，哪条路径先到瓶颈？旧收件箱里的帖子在撤权后为什么不能照旧返回？ |
| **3. 网页爬虫** | [书第 9 章](../system-design-interview/markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-9-design-a-web-crawler) · [Q&A](../system-design-interview/Q%26A/Q%26A-第九章.md) · [Primer 爬虫](../solutions/system_design/web_crawler/README.md) | 把在线请求思路换成后台调度。两份材料都适合对照抓取和去重；Primer 还延伸到搜索。 | 谁保证同一站点的全局抓取节奏？下载任务失败后怎样重新入队并控制重试？ |
| **4. 聊天** | [书第 12 章](../system-design-interview/markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-12-design-a-chat-system) · [Q&A](../system-design-interview/Q%26A/Q%26A-第十二章.md) | 练长连接、服务端确认和多端同步。Primer 的 [Online Chat](../solutions/object_oriented_design/online_chat/online_chat.py) 是面向对象练习，留到复盘，不替代分布式设计。 | 服务端确认代表什么？一台设备断线后从哪里续读，怎样避免丢失或重复展示消息？ |
| **5. 视频服务** | [书第 14 章](../system-design-interview/markdown/System%20Design%20Interview%20by%20Alex%20Xu.md#chapter-14-design-youtube) · [Q&A](../system-design-interview/Q%26A/Q%26A-第十四章.md) · 回查 Primer 的 [CDN](../README-zh-Hans.md#内容分发网络cdn)和[异步](../README-zh-Hans.md#异步) | 把前面学的分发、异步和容量合到同一题。分开上传、转码、发布和播放。 | 上传成功与可播放为何是两个状态？哪些成本决定热门和长尾视频如何分发？ |

**时间有限：**做完 P0 和短链、信息流、聊天三题，再做一次闭卷模拟。若工作重点是后台任务，把聊天换成爬虫；面试确实要讲媒体或大文件时，再提前视频。**时间充足：**按表做完五题，再选下面一条深挖路线。

## P2 · 按目标补，不急着全读

| 你的目标或卡点 | 补读顺序 | 交一个可检验的结果 |
|---|---|---|
| **后端数据与分布式存储** | Primer 的[缓存更新](../README-zh-Hans.md#何时更新缓存) → [查询结果缓存题](../solutions/system_design/query_cache/README.md) → [第 6 章键值存储](../system-design-interview/Q%26A/Q%26A-第六章.md) → [第 15 章文件同步](../system-design-interview/Q%26A/Q%26A-第十五章.md) | 比较丢了能重建的缓存与持久存储。为断网重连或两端同时写同一个文件画出恢复与冲突路径。卡在分片变更时查[第 5 章一致性哈希](../system-design-interview/Q%26A/Q%26A-第五章.md)。 |
| **后台任务与外部依赖** | [第 10 章通知](../system-design-interview/Q%26A/Q%26A-第十章.md) → [Primer Mint](../solutions/system_design/mint/README.md) | 模拟第三方超时但实际成功，说明如何查询状态、限制重试、避免重复副作用。卡在配额时查[第 4 章限流](../system-design-interview/Q%26A/Q%26A-第四章.md)。 |
| **检索、排行与社交图** | [第 13 章自动补全](../system-design-interview/Q%26A/Q%26A-第十三章.md) → [Primer 销售排行](../solutions/system_design/sales_rank/README.md)；关心社交关系再做[社交图题](../solutions/system_design/social_graph/README.md)。 | 画出预计算和在线查询两条路径，解释数据多久更新、热前缀或热门类目怎么处理。 |
| **扩容评审与运维取舍** | 重做书第 1–2 章估算 → [Primer AWS 百万用户案例](../solutions/system_design/scaling_aws/README.md) → [第 16 章持续学习](../system-design-interview/Q%26A/Q%26A-第十六章.md) | 给同一个系统写两份不同规模的图，说清在哪个指标下升级，以及升级后如何验证。用第 16 章方法查一条外部案例的时间、范围和证据。 |
| **需要练低层或面向对象设计** | [Primer OOP 题目](../README-zh-Hans.md#面向对象设计的面试问题及解答)：先独立做哈希表或 LRU（最近最少使用）缓存，再选停车场或呼叫中心。 | 写出类职责、状态转换和一个边界测试。面试若只考高层系统设计，这部分可延后。 |

第 7 章是[唯一 ID 生成参考](../system-design-interview/Q%26A/Q%26A-第七章.md)：短链或聊天真正需要跨节点的 ID 时再查，先分清唯一、趋势有序和严格有序。其余章节的完整次序与自测题以[书内阅读路线](../system-design-interview/Q%26A/阅读路线.md)为准；它负责选章节，本页负责把两套材料串起来。

## 每道题的学习闭环

1. **先做 20 分钟。** 只读题目和约束。写两条功能、两条非功能约束、一个量级估算；画读写路径，标记事实数据放在哪里。
2. **对照一本，再对照另一本。** 看书怎么取舍；若有 Primer 同题，找一个关键差异，说明是范围不同还是设计选得不同。
3. **用 Q&A 改一处。** 选一个图、错算或失败路径，改自己的图或接口。记下「原来的判断 → 证据 → 新方案」。正文未核实的主张留作问题，不当成结论。
4. **隔天只看题目重讲。** 用 5 分钟讲清需求、瓶颈、取舍和失败后的行为。再改一个约束，例如峰值翻倍或网络间歇断开，看方案是否要变。

每题只保留一页：**约束、带单位的估算、主路径图、一个备选、两个失败场景、一条待验证项**。最后挑一道没见过的题，在约 45 分钟内从零完成这六项，再用熟题的[章节 Q&A](../system-design-interview/Q%26A/阅读路线.md)回看有没有漏掉共通问题。能解释为什么换方案，比记住组件名称更能说明学会了。

补充材料：要回看术语，用 [Primer 抽认卡入口](../README-zh-Hans.md#抽认卡)；想对照旧版题解的离线页面，从[离线中文 Primer](README-zh-Hans.html)进入。两者都可以在主线练习之后再用。
