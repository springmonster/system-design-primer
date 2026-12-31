# 第十五章 fragments（阶段 1；交给阶段 2–5）

## 阶段 0 配置 / 边界

- 仓库：`system-design-primer`；分支：`feature/system-design-qa-remaining`。
- `system-design-interview/GLOSSARY.md` 已存在；子代理只提供术语贡献，不改共享词汇表或输出要求。
- 源 PDF：`system-design-interview/System Design Interview by Alex Xu.pdf`。工具：PyMuPDF，使用纯文本提取、书签、metadata 和 `Page.get_image_info()` 计数；没有读取、渲染、转储任何页面图像，也没有打开 PDF/PNG。
- PDF metadata：269 页；书签 `CHAPTER 15: DESIGN GOOGLE DRIVE` 起于 PDF 物理页 244，`CHAPTER 16` 起于 264；章节正文最后一页 262，参考文献在 263。故核实范围为物理页 244–263（含参考文献）。
- 页图像对象合计 15，与图号数量一致：15-1 p244、15-2 p245、15-3 p248、15-4 p249、15-5/15-6 p250、15-7 p251、15-8/15-9 p252、15-10 p253、15-11 p255、15-12 p256、15-13 p257、15-14 p258、15-15 p259；p246–247、254、260–263 无本章图像对象。
- OCR：本机临时 OCR 输出（不入库），逐图结论见 [Q&A-第十五章.md 图示审查表](../Q&A-第十五章.md#图示审查表)。图 15-8 的冲突标签置信度 0.30；p248 一条分隔线置信度 0.50；图 15-2 一个小 UI 标签置信度 0.30。不要据此硬读图。主文逐图列出 15 张图，需人工复核处已单列。
- Markdown 源：`system-design-interview/markdown/System Design Interview by Alex Xu.md:4125-4527`；第 16 章从 4529 开始。主文依照源码页码和图注，不依据页面图像外观。
- 目标样例：`system-design-interview/Q&A/Q&A-第八章.md` 问题 1–2；按其正文密度、术语表、图示审查表、60 分钟脚本和第二遍重读结构组织。

## 候选问题与三类框架

| 编号 | 候选边界 | 解决它 | 绕开它 | 消除它 | 处理决定 |
|---|---|---|---|---|---|
| Q1 | p246–249 配额、日流入、QPS、物理容量是否混为一谈 | 分开 quota / logical / physical / replica / backup 口径 | 按活跃度、留存和冷热策略限增长 | 按需存储，不给每个账号预留等额物理盘 | 独立题，附录复算数字 |
| Q2 | resumable session、块校验、pending/uploaded 和最终发布 | 会话状态机、校验、幂等回调、事务发布 manifest | 客户端直传对象存储；小对象一次写完 | 低规模/小文件场景不引入块会话 | 独立题 |
| Q3 | 固定/内容定义分块、delta sync、摘要去重、压缩加密成本 | 实测块策略、摘要和完整性验证 | 先整文件版本或用工作负载过滤低收益文件 | 不需要历史/低带宽同步时取消差量 | 独立题；4 MB 只作为书中历史引用 |
| Q4 | 文件路径身份、改名/移动/删除、版本和对象回收 | 稳定 ID、父目录关系、墓碑、引用计数和延迟 GC | 限制 MVP 目录/共享操作 | 不需要文件树时用不可变对象 + 指针 | 独立题 |
| Q5 | 两设备并发写与「先处理者胜」 | 基线版本 CAS，冲突保留两份 | 短期排他锁；单设备写 | 只读/单设备消除冲突 | 独立题 |
| Q6 | 长轮询断线、重复通知、离线补拉、分页 | 持久 change feed + cursor + 幂等应用 | 客户端定时 poll | 无近实时需求不建 push 层 | 独立题；Dropbox 当前文档 403 不用于正文结论 |
| Q7 | 分享权限、密钥、租户隔离、去重泄漏 | 对 metadata/block 访问做 ACL 检查 | 先限制为账户私有空间 | 公开文件场景取消用户 ACL | 独立题；兼顾全书安全与 API 契约遗漏 |
| Q8 | 区域复制、版本、冷数据、备份恢复 | 独立备份、元数据/对象一致恢复点、演练 | 对低价值数据降保留等级 | 可重建数据按业务目标不备份 | 独立题，纳入 RPO/RTO |

## U 项清单（阶段 1 编号；阶段 2 结论在查证文件）

| U | 待核实内容 |
|---|---|
| U1 | PDF 物理页/书签和第 15 章起止边界、图像对象数及图号对应关系。 |
| U2 | 50M × 10 GB = 500 PB 是配额总和，还是已占物理空间。 |
| U3 | 10M DAU、每日 2 个 500 KB 文件对应的平均写入 QPS 与每日字节数。 |
| U4 | 4 MB 块是当前 Dropbox 参数还是书中历史引用；现行 Dropbox 文档能否访问。 |
| U5 | Google Drive 当前 resumable upload 的会话、分块对齐和续传状态语义。 |
| U6 | Google Drive `storageQuota` 公开字段能否支持「逻辑配额不等于物理用量」的区分。 |
| U7 | Google Drive 变更分页 token 与 push notification 是否是两个机制。 |
| U8 | Google Drive 权限文档能否确认角色/ACL/继承机制；这不等于其内部数据库设计。 |
| U9 | 文件资源公开版本/摘要字段；不能据此推断 Google 内部 schema 或并发提交语义。 |
| U10 | S3 multipart 未完成会话是否需显式清理；与本章元数据 commit 是不同层次。 |
| U11 | S3 checksum、versioning、replication 的官方语义；复制是否能直接视为备份。 |
| U12 | 图 15-8 OCR 低置信度文字；需以 caption/正文定结论，不能假装目视确认。 |
| U13 | 「先处理者胜」是不是产品事实；本章只给了面试设计，需与实际 Drive API 边界区分。 |
| U14 | Figure 15-14 画的 metadata/content 并行是否有原子提交或回调幂等保证。 |
| U15 | 序列化 ID、字节大小、时间戳和 API 错误契约，本章是否有完整定义。 |

## 交接说明

### 候选链接

- Google Drive: [resumable uploads](https://developers.google.com/drive/api/guides/manage-uploads)、[changes](https://developers.google.com/drive/api/guides/manage-changes)、[push notifications](https://developers.google.com/drive/api/guides/push)、[sharing](https://developers.google.com/drive/api/guides/manage-sharing)、[About](https://developers.google.com/drive/api/reference/rest/v3/about)、[files](https://developers.google.com/drive/api/reference/rest/v3/files)。
- AWS: [multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)、[checksums](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity.html)、[versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)、[replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)。
- Dropbox developer API 的 upload session 和 list-folder 文档 HEAD 返回 403；没有抓正文，也没有再试其他路径。只在书中历史引文中说明，当前行为标未核实。

### 三类框架汇总

| 解决它（补组件/规则） | 绕开它（换路径/读写方案） | 消除它（移除需求或问题） |
|---|---|---|
| 上传事务、块清单、CAS 冲突、ACL、游标、独立备份 | 客户端直传、整文件版本、轮询、限制共享/移动、冷热迁移 | 小文件单请求、单设备写/只读、不建近实时通知、不支持目录或不备份可重建数据 |

### 写作坑

- 不能把书里的 Google Drive 设计说成 Google 的真实内部架构；只以 Google 官方 API 证明它公开承诺的接口字段和流程。
- p.246 的 500 PB 是 quota 上限，不是 physical disk；p.247 QPS 的 240 是取整后才乘 2 得 480；日流入 10 TB/day 是本文复算假设。
- 图 15-8 标签置信度 0.30；以图注和正文确定冲突，不解读低置信度字样；所有 PNG/PDF 均未打开。
- 书中 Dropbox 4 MB 以及 2012 长连接容量是历史引用，当前 Dropbox API docs 403，不能称为今天产品参数。
- 每题严格 8 个 §3 结构块；每个方案表先写「解决/绕开/消除」；伪代码围栏为 `text`，只给最佳实践，8–25 行且含失败路径/中文注释。
- 整机章需要 60 分钟脚本、逐图审查表、逐题漏网方案、至少 5 项未解决问题和所有 U 的终态。
