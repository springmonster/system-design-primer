# system-design-primer 学习路径

从零到能独立拆解系统设计题的五阶段计划。先读概念，再读扩展组件，接着读数据层，然后拆案例，最后做 OOP 与复盘。每个阶段以能画出结构图、讲清取舍为完成标准。

- 主线阅读版：[README-zh-Hans.html](README-zh-Hans.html)
- 英文对照：[README.html](README.html)
- 配套电子书：[System Design Interview by Alex Xu.pdf](<System Design Interview by Alex Xu.pdf>)

## 学习路线总览

1. **基础概念** → 性能、延迟、CAP、一致性、可用性
2. **扩展组件** → DNS、CDN、负载均衡、反向代理、应用层
3. **数据层** → 数据库、缓存、异步、通信、安全
4. **案例** → 按四步法与估算拆项目案例
5. **OOP** → 六道面向对象题与代码复盘

## 项目地图

- `README-zh-Hans.md`：中文主线，精读本体
- `README.md`：英文原版，用于对照术语
- `solutions/system_design/`：8 个案例、模板与缓存示例
- `solutions/object_oriented_design/`：6 道 OOP 题与 Python 实现
- `resources/`：学习指引图与 Anki 卡片
- `images/`：架构配图

快速入口：[抽认卡](README-zh-Hans.html#抽认卡)、[互动编程挑战](README-zh-Hans.html#代码资源互动式编程挑战)。

## 阶段 1：基础概念（1–2 天）

目标：能解释可扩展性、可用性与一致性的取舍。

必读章节（每节末尾有延伸阅读）：

- [性能与可扩展性](README-zh-Hans.html#性能与可扩展性)
- [延迟与吞吐量](README-zh-Hans.html#延迟与吞吐量)
- [可用性与一致性（CAP、CP 与 AP）](README-zh-Hans.html#可用性与一致性)
- [一致性模式（弱、最终、强）](README-zh-Hans.html#一致性模式)
- [可用性模式（故障切换、复制、可用性数字）](README-zh-Hans.html#可用性模式)
- 附录：[2 的次方表](README-zh-Hans.html#2-的次方表) 与 [每个程序员都应该知道的延迟数](README-zh-Hans.html#每个程序员都应该知道的延迟数)

自测：口述 CAP 两种选择；解释弱一致与强一致的适用场景；说明主动-被动与主动-主动的差异。

## 阶段 2：请求链路与扩展组件（2–3 天）

先看[学习指引](README-zh-Hans.html#学习指引)的两份材料：可扩展性视频讲座、可扩展性文章。再按请求链路顺序读 README：

`DNS → CDN → 负载均衡 → 反向代理 → 应用层`

- [DNS](README-zh-Hans.html#域名系统)：解析与缓存
- [CDN](README-zh-Hans.html#内容分发网络cdn)：推送与拉取两种模式
- [负载均衡](README-zh-Hans.html#负载均衡器)：四层、七层、水平扩展
- [反向代理](README-zh-Hans.html#反向代理web-服务器)：与负载均衡的区别
- [应用层](README-zh-Hans.html#应用层)：微服务与服务发现

自测：画出浏览器到应用服务器的完整路径，标出每层职责与失效影响。

## 阶段 3：数据、缓存与异步（3–4 天）

按依赖顺序阅读：

1. [数据库](README-zh-Hans.html#数据库)：主从复制、主主复制、联合、分片、非规范化、SQL 调优
2. [NoSQL](README-zh-Hans.html#nosql)：键值、文档、宽列、图数据库；[SQL 还是 NoSQL](README-zh-Hans.html#sql-还是-nosql)
3. [缓存](README-zh-Hans.html#缓存)：客户端、CDN、Web 服务器、数据库、应用、查询级、对象级缓存
4. [缓存更新](README-zh-Hans.html#何时更新缓存)：缓存模式、直写、回写、刷新
5. [异步](README-zh-Hans.html#异步)：消息队列、任务队列、背压
6. [通讯](README-zh-Hans.html#通讯)：TCP、UDP、RPC、REST
7. [安全](README-zh-Hans.html#安全)

自测：给一个读多写少的场景，选一种数据库与一种缓存更新策略，写出取舍。

## 阶段 4：用四步法拆案例（1–2 周）

先读[如何处理一个系统设计的面试题](README-zh-Hans.html#如何处理一个系统设计的面试题)的四步法，以及[预估计算量](README-zh-Hans.html#预估计算量)。每道案例先自己写 20 分钟方案，再读题解与 solutions 代码，最后列出自己漏掉的点。README 总题解在[系统设计的面试题和解答](README-zh-Hans.html#系统设计的面试题和解答)。

| 顺序 | 案例 | 主要考察 | 题解 | 配套代码 |
|---|---|---|---|---|
| 1 | [Pastebin / Bit.ly](README-zh-Hans.html#设计-pastebincom-或者-bitly) | 编码、存储估算 | [题解](solutions/pastebin.html) | [pastebin.py](../solutions/system_design/pastebin/pastebin.py) |
| 2 | [Twitter 时间线与搜索](README-zh-Hans.html#设计-twitter-时间线和搜索-或者-facebook-feed-和搜索) | 推送与拉取、缓存 | [题解](solutions/twitter.html) | 仅题解与图 |
| 3 | [网页爬虫](README-zh-Hans.html#设计一个网页爬虫) | 队列、去重、调度 | [题解](solutions/web_crawler.html) | [web_crawler_snippets.py](../solutions/system_design/web_crawler/web_crawler_snippets.py)、[web_crawler_mapreduce.py](../solutions/system_design/web_crawler/web_crawler_mapreduce.py) |
| 4 | [Mint.com](README-zh-Hans.html#设计-mintcom) | 数据聚合、批处理 | [题解](solutions/mint.html) | [mint_snippets.py](../solutions/system_design/mint/mint_snippets.py)、[mint_mapreduce.py](../solutions/system_design/mint/mint_mapreduce.py) |
| 5 | [社交网络数据结构](README-zh-Hans.html#为一个社交网络设计数据结构) | 图模型、查询 | [题解](solutions/social_graph.html) | [social_graph_snippets.py](../solutions/system_design/social_graph/social_graph_snippets.py) |
| 6 | [搜索引擎 key-value](README-zh-Hans.html#为搜索引擎设计一个-key-value-储存) | 存储引擎设计 | 仅 README 题解 | 无 |
| 7 | [Amazon 分类销售排名](README-zh-Hans.html#设计按类别分类的-amazon-销售排名) | 离线计算 | [题解](solutions/sales_rank.html) | [sales_rank_mapreduce.py](../solutions/system_design/sales_rank/sales_rank_mapreduce.py) |
| 8 | [AWS 百万用户扩展](README-zh-Hans.html#在-aws-上设计一个百万用户级别的系统) | 综合扩展方案 | [题解](solutions/scaling_aws.html) | 无 |

辅助材料：[缓存示例 query_cache](solutions/query_cache.html)、[缓存示例代码](../solutions/system_design/query_cache/query_cache_snippets.py)、[设计模板 template.graffle](../solutions/system_design/template/template.graffle)。

## 阶段 5：OOP 设计与复盘（3–5 天）

[OOP 题解总表](README-zh-Hans.html#面向对象设计的面试问题及解答)列出六道题。按由易到难推进，并直接读对应 Python 实现：

1. [hash_table](../solutions/object_oriented_design/hash_table/hash_map.py)：数据结构基础（[ipynb](../solutions/object_oriented_design/hash_table/hash_map.ipynb)）
2. [lru_cache](../solutions/object_oriented_design/lru_cache/lru_cache.py)：缓存淘汰（[ipynb](../solutions/object_oriented_design/lru_cache/lru_cache.ipynb)）
3. [deck_of_cards](../solutions/object_oriented_design/deck_of_cards/deck_of_cards.py)：类设计（[ipynb](../solutions/object_oriented_design/deck_of_cards/deck_of_cards.ipynb)）
4. [call_center](../solutions/object_oriented_design/call_center/call_center.py)：多角色与调度（[ipynb](../solutions/object_oriented_design/call_center/call_center.ipynb)）
5. [parking_lot](../solutions/object_oriented_design/parking_lot/parking_lot.py)：状态与计费（[ipynb](../solutions/object_oriented_design/parking_lot/parking_lot.ipynb)）
6. [online_chat](../solutions/object_oriented_design/online_chat/online_chat.py)：并发与消息（[ipynb](../solutions/object_oriented_design/online_chat/online_chat.ipynb)）

每题先读 README 题解，再看 Python 实现，最后自己重写一遍。

复盘动作：用 Anki 卡片复习概念（[System Design Exercises](<../resources/flash_cards/System Design Exercises.apkg>)、[System Design](<../resources/flash_cards/System Design.apkg>)、[OO Design](<../resources/flash_cards/OO Design.apkg>)）；用 `system-design-review` skill 对自己的方案做一次架构评审。

## 节奏与完成标准

| 阶段 | 建议时间 | 产出 | 完成标准 |
|---|---|---|---|
| 1 基础概念 | 1–2 天 | 概念笔记 | 能讲清 CAP 与一致性取舍 |
| 2 扩展组件 | 2–3 天 | 请求链路图 | 能标出每层职责与单点 |
| 3 数据与异步 | 3–4 天 | 数据层方案 | 能选型并说出后果 |
| 4 拆解案例 | 1–2 周 | 8 份设计草稿 | 先写后读，差距可列 |
| 5 OOP 与复盘 | 3–5 天 | 6 道题重写 | 能口述设计理由 |
