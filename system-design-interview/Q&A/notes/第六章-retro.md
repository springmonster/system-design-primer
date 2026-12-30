# 第六章 retro（本章特有的写作规则、流程改进、对本 Prompt 的修正）

> 子代理模式：阶段 0 / 1 由上一个子代理完成（fragments 429 行），本次从阶段 2 续跑到阶段 5。额度约 1900 credits，实际流程：批量 curl 60 个 URL → 抓 50 页正文 → grep 原话 → 3 份查证 → 术语沉淀 → 14 题正文 → 本 retro。

## 1. 本章特有的写作规则（建议主会话合并进「章节Q&A输出要求.md」）

1. **算法类章节要逐个核「书点名的系统是不是真用了这个算法」**。本章书说「Dynamo and Cassandra adopt eventual consistency」然后整节讲 vector clock——Cassandra 2009 论文明确因为「写要先读」放弃向量时钟改用时间戳；DynamoDB 产品用条件写。§14 第 8 条「原始来源自己后来换了什么」要有显式的检查项：**书点名的每个系统 × 书说的每个算法，各查一次「现在用什么」**。
2. **无出处的断言要反向核实**。书 p.99「requires at least two independent sources of information to mark a server down」没有任何引用；回 Dynamo §4.8.3 发现立场相反（「a purely local notion of failure detection is entirely sufficient」，且「obviates the need for a global view of failure state」）。规则：书里带「usually / requires / must」却没出处的句子，一律回原始来源找反例。
3. **术语误用要统一口径并在第一次出现时点明**（本章五处）：「asynchronously」（实际是同时推 N 台等 W 台）、「Memory cache」（memtable，不可淘汰）、「partition」（图 6-3 画的是节点死）、「server」（图 6-7 应用服务器 vs 图 6-9 协调节点）、「hash each key」（Dynamo 原话是 hash value）。Quorum 一词两义（Raft 多数派投票 vs Dynamo 读写集合重叠）在第一次出现时点明。
4. **图与图矛盾时正文统一口径，不跟着图走**：coordinator 三张图三个样（6-6 / 6-12 环外方框、6-17 环上节点），正文按 Dynamo 原话统一成「任何节点都能当协调者」。
5. **总结表不能直接背**：表 6-2「HA writes → vector clocks」因果颠倒（功臣是 sloppy quorum）、「permanent failures → Merkle tree」漏 anti-entropy 和 read repair、整张表没有存储引擎。正文把它作为「总结表别直接背」的提醒，而不是复述。
6. **默认值三并列**（§14 第 10 条）在本章的落点：N / W / R = 实验值（Dynamo 生产 (3,2,2)）+ 理论算式（尾延迟：W=2 等 3 台里第 2 快的，本文假设 0.5 ms / 1% / 10×）+ 运维手段（Cassandra 一致性级别逐请求指定）。书只给了「Usually N=3, W=R=2」一句。
7. **估算类章节的「新组件自身开销」清单要列全**：本章新组件 = bloom filter（内存）、Merkle 树（建树内存）、hint（磁盘堆积）、推测读（多一份请求）、compaction（空间 / 写放大）。fragments 列了 (a)–(h)，正文问题 14 收成 (a)–(c) 三组；**存储估算要含 compaction 余量**（fragments 原算 8 台漏了这一项，正文改 16 台）。
8. **全书性缺失主题的落点要写「本章特有形态」**：安全 = 去中心化 KV 的信任边界（节点间 TLS、gossip 伪造、被攻破节点借反熵注入）；韧性 = 「等 W 个 ACK」这种法定人数等待 + 推测读 + 重试预算；选型 = Dynamo 式存储在选型树上的位置。通则引用第一章，不重写。

## 2. 流程改进（本次验证有效的做法）

- **先 Read 原图再 OCR 交叉**：上一个子代理用 Read 直接目视 23 张图，零「读不到标签」，比第五章 OCR 10 轮省得多。建议固化为阶段 1 的默认顺序：Read 原图 → 目视记录 → tesseract 只做交叉验证 → 相邻图差分。
- **相邻图逐像素差分仍必要**：6-2 vs 6-3 差分证明「只画了个叉、连线没断」，这是「partition ≠ 节点宕机」这个问题的直接证据。
- **ppi 异常 → 优先怀疑图文不同步**：本章 ppi 异常 7 张（6-2 / 6-3 / 6-4 / 6-12 / 6-13 / 表 6-2），其中 6-3（图文矛盾）、6-12（只画失败）、6-13（不同批）、表 6-2（因果颠倒）都是人工复核项——第五章 retro 的这条经验再次成立。
- **批量 curl + 下载抽正文 grep 原话，比逐页 webfetch 省额度**：60 个 URL 批量 curl（`-r 0-4095` 取状态码）→ 50 页抓正文（HTML 用 python 去标签、PDF 用 pdftotext）→ grep 关键词。本次没有逐页 webfetch，已在三份查证文件头注明；正文 28 个链接全部 200/206。规则建议改为「双通道 = curl 状态码 + 第二次抓取抽正文（webfetch 或 curl 下载均可），查证文件头注明用的是哪种」。
- **PDF 论文用 `pdftotext` 不带 `-layout`**：layout 版两栏交错，原话难读；flow 版按阅读顺序输出，grep 到行后 `sed -n` 打印即可。Dynamo / LADIS / SWIM 三篇都这样做。
- **文档子页路径要先抓 index 再抓子页**：Cassandra 5.0 文档从 `/doc/latest/architecture/…` 迁到 `/doc/latest/cassandra/…`，凭记忆拼的 7 个旧路径全部 404。抓 index 页 grep href 一次拿到 40 个子页路径。第五章用的 dynamo.html 旧路径会 302，仍可用；其他页面不会。
- **U 项逐条结论表放在「竞争方案」查证文件末尾**：32 条待核实项逐条给 ✅ / ⚠️ / ❌ + 证据，retro 和 fragments 更正直接引用，不用翻查证正文。
- **fragments 的「交接说明」是有效的续跑模板**：本次零重读原书、零重看图，直接按交接说明的候选链接清单和 U 项清单干活。建议第五章 retro 提出的「交接说明」固化为 fragments 末尾的必填节（候选链接 / U 项 / 三类框架表 / 写作坑）。

## 3. 对本 Prompt（§13 流程）的修正建议

1. 阶段 2 加一句：「先 curl 文档站的 index 页发现子页路径，别凭记忆拼 URL；凭记忆拼的路径 404 不算『本机不可达』，要再找新路径」。
2. 阶段 2 加一句：「PDF 论文用 `pdftotext`（不加 `-layout`），grep 到行号后按行段打印原话」。
3. 阶段 2 的「双通道」措辞放宽为：「curl 状态码 + 第二次抓取抽正文（webfetch 或 curl 下载均可），查证文件头注明用的是哪种」。原文「每个链接 curl + webfetch 双通道」在 60 个链接的章节里额度不够。
4. §14 加一条：「书点名的每个系统 × 书说的每个算法，各查一次『现在用什么、为什么换』（第六章：Cassandra × vector clock、Dynamo × 全局失败检测）」。
5. §14 加一条：「书里带 usually / requires / must 却没出处的断言，回原始来源找反例（第六章：『两个独立来源』vs Dynamo 本地判定足够）」。
6. 阶段 4 验收脚本要注意：按「## 问题 N」切分时，**最后一题会把速查表 / 附录带进去**，字数要截断到「## 最佳实践速查表」之前再算（本次第一版误判问题 14 超长， trimmed 后发现真实字数 771）。
7. 子代理模式的任务说明里「额度有限」一句很有效：它逼出了「批量 curl + 抽正文」的省额度流程。建议保留并给出具体数字（候选链接数 × 抓取页数）。
8. 文件命名：任务说明用「第六章-」前缀，fragments 用「第6章-」（上一个子代理按 §13 模板命名）。两种都保留，主会话合并时注意 `notes/第5章-*` 与 `notes/第六章-*` 混排；建议下一章统一为中文数字。

## 4. 全书性缺失主题检查（§11）

| 主题 | 本章增量 | 写在 |
|---|---|---|
| 安全 | 去中心化 KV 的信任边界：客户端 / 节点间 TLS、gossip 伪造（generation）、被攻破节点借 hint 交还 / 反熵注入、hash-flooding 跨章引用 | 问题 13 |
| 调用韧性 | 「等 W 个 ACK」的法定人数等待：超时（写 2 s / 读 5 s）、推测读（99PERCENTILE）、重试预算、慢节点（动态 snitch）、memtable 背压、flapping 与 hint 窗口 | 问题 13（背压在问题 10） |
| 选型方法论 | Dynamo 式存储在选型树上的位置：数据量超内存 + 写多读少 + 可接受最终一致；memcached / Redis / DynamoDB 三种 KV 的区别 | 问题 14 |
| **备份与恢复（新发现的整类缺失）** | 去中心化存储的快照 + commit log 回放、repair 时的备份一致性——书没有，本文也只在第二遍重读里记了一笔（Cassandra backups 页本次未抓） | 建议作为后续章节的 §11 第四个固定检查项 |

## 5. 没做完的

- 28 个正文链接只做了 curl + 一次抓取，没有逐页 webfetch（见 §2）。
- 附录 B 里 15 条未核实项中，Brewer 2012 / PACELC / PBS / CRDT / DVV 五条是本章「竞争方案」的理论源头，全部不可达——正文只能引生产实现的文档替代。
- 问题 14 的估算全部是本文假设，没有做「小规模压测外推」的实证。
