# Q&A-第十四章：设计 YouTube / 视频分享服务

> 配套书：`System Design Interview by Alex Xu` 第十四章 DESIGN YOUTUBE。PDF 物理页 220–243；PyMuPDF 书签把本章起点定位在 p.220，第十五章从 p.244 开始；源 Markdown 行 3667–4123。章节 Q&A 只分析面试设计，不宣称这就是 YouTube 的现网架构。
> 阶段材料：[`第十四章-fragments.md`](.scratch/第十四章-fragments.md)、[`估算与 CDN 查证`](notes/第十四章-查证-估算与CDN.md)、[`上传与安全查证`](notes/第十四章-查证-上传与安全.md)、[`转码播放与恢复查证`](notes/第十四章-查证-转码播放与恢复.md)、[`术语贡献`](notes/第十四章-术语沉淀.md)。
> 检查日期：2026-12-31。正文外链全部经过 `curl -sIL` 状态码与第二次正文抽取；RFC 8216 / RFC 9110 另 grep 官方 `.txt` 原文。图形只依据父会话 OCR、相对资源映射和 PyMuPDF 元数据，没有打开、渲染或交给视觉模型；图中箭头 / 颜色 / 小字需人工复核处会明示。

## 怎么读这篇文档

书里设计的是「能快速上传、可平滑观看、能切画质、成本可控」的面试系统。它的容量乘法大体正确，真正没补完的是假设、保留周期、网络出流、转码吞吐和「什么时候才算可播放」。本文围绕八个问题补上这些边界：重新算规模与 worker slot、解释 CDN 长尾取舍、把断点续传写成可恢复的上传会话、区分授权与加密、补 DAG 的重试语义、解释 GOP 与播放分段的边界、把 READY 做成原子发布、最后补安全 / API / 恢复 / 可观测性。全书数字都按十进制单位；题面值和本文情景值分开标，不把 2020 统计说成现在的 YouTube 规模。

## 一句话结论速查

| # | 书中遗留问题 | ⭐ 最佳实践 | 不建议默认用 |
|---|---|---|---|
| 1 | 每日播放流量与新增原片算了，但没有完整保留周期、转码并发和价格阶梯复核 | 按题面复算：7.5 PB egress/day、150 TB 新原片/day；再把留存、观看完成率、峰值、编码基准显式设为变量 | 把 150 TB/day 当总库容量；把书里的 `$0.02/GB` 当现行统一单价 |
| 2 | 「热门进 CDN、冷门进视频服务器」没有命中率 / 区域 / 盈亏线 | 先用实际请求、字节与用户分布测热点；小规模先用 CDN，规模证实后再分层 / ISP 合作 | 因为一张长尾图就自建全球 CDN |
| 3 | GOP 分段与断点续传没有会话、校验、完成、过期清理语义 | API 发短期、限定对象的上传会话；客户端按 part 重试，checksum 校验后显式 complete | 断线后从头传；把 S3 URL 当一次性、把任意分块当可播放视频 |
| 4 | 预签名上传 URL、视频加密、DRM、水印混称「保护」 | 上传和播放分别授权；需要版权控制时另选媒体加密 / DRM，按威胁模型验证 | URL 签名就能防盗录或让视频字节保密 |
| 5 | DAG / 队列只画了组件，没有重投、幂等、反压和 worker 上限 | 持久化 DAG 状态 + 有界并发 + 幂等输出 + 有限重试 / DLQ | 假设队列 exactly-once，或认为加队列会消除任务依赖 |
| 6 | 书把 GOP、上传 chunk 和独立播放单元混在一起 | 先按协议生成对齐的多码率 rendition / manifest；上传 part 只负责传输恢复 | 任意 chunk 都能被播放器独立解码 |
| 7 | 上传、元数据、转码、CDN 分发异步并行，`ready` 没有提交条件 | 输出文件全部校验后发布不可变 manifest，再原子切换元数据版本到 READY | 任何一个 worker 发出完成消息便标为可播放 |
| 8 | 错误清单没有状态契约、下架、恢复目标和监控闭环 | 上传完成返回 202 + 状态 URL；READY 后才发播放权限；对象 / 元数据 / 密钥一起演练恢复 | 收到原片就回 200「上传成功且可播放」 |

## 阶段 0：原书页与图像元数据盘点

本机 PyMuPDF 仅读 PDF 书签、页面文字边界与 `Page.get_image_info(xrefs=True)` 元数据，没有取图 / 渲染。物理页 220 的目录书签为第十四章，页 244 起第十五章；p.220–243 共 24 页。Markdown 中有 28 个图像引用，PyMuPDF 在 18 个有图页上共盘到 28 个图像放置项；两边数量一致。图像像素尺寸来自嵌入对象元数据，不等同 DPI，也不用于猜图形内容。

| PDF 物理页 | 图像数 | 元数据像素尺寸（本页放置顺序） |
|---|---:|---|
| 220 | 1 | 1267×637 |
| 222 | 1 | 1216×610 |
| 223 | 1 | 695×512 |
| 224 | 1 | 752×980 |
| 226 | 1 | 832×1111 |
| 227 | 1 | 357×694 |
| 228 | 1 | 388×510 |
| 230 | 1 | 881×652 |
| 231 | 2 | 658×666；941×355 |
| 232 | 3 | 941×355；507×150；1110×486 |
| 233 | 2 | 941×355；940×597 |
| 234 | 2 | 941×355；941×340 |
| 235 | 3 | 941×367；576×696；940×367 |
| 236 | 3 | 940×357；1382×222；1353×393 |
| 237 | 2 | 940×711；940×343 |
| 238 | 1 | 940×591 |
| 239 | 1 | 840×529 |
| 240 | 1 | 639×571 |

OCR 摘要及未确认项见下方「图示审查表」。OCR 读不到箭头，因视觉审查被明确禁止，本章不会假装确认图上所有连线方向；多张相同底图的微小高亮差异也未做像素差分。

## 问题 1：估算要从「每日数字」走到「整机与并行任务」

**书中在哪**：p.221–222「Back of the envelope estimation」；图 14-1、图 14-2；转码输出示例图 14-9。

**问题是什么**：题面给 500 万 DAU、每人每天看 5 个视频、10% 每天上传 1 个、原片均值 300 MB，书据此算出 150 TB/日新增与 `$150,000/日` CDN 费。乘法本身成立，但 150 TB 是每天新增的原片，不是总库存；出网算式把每次播放当成完整传 300 MB；图 14-2 的 `$0.02` 是美国区每月超过 5 PB 的最末档，不是各档混合后的统一平均价。还有两个会改变机器规模的空白：原片保留多久、转码一个视频占用多少 worker 时间。

**图示审查**：图 14-1 是首页截图，不是容量图；OCR 中有一个右侧卡片文字置信度 0.30，与算式无关。图 14-2 的档位文字及价格 OCR 置信度均为 1.00，能读到首 10 TB `$0.085/GB` 到超 5 PB `$0.020/GB`；图注标「per month」，正文却直接用最末档乘日流量。图 14-9 列了五种分辨率，只能支持「可能有五个输出」，不支持输出大小等于原片或固定 worker 数。

![图 14-2：书中的 CDN 月阶梯价格](../markdown/assets/p222-img01.png)

**名词先看懂**：
- **DAU**（Daily Active Users，日活用户）：一天内使用过服务的独立用户数，不等于同时在线人数。
- **Egress（出网）**：数据从平台传到观看者产生的网络流量；视频大小乘播放次数只是粗估。
- **Rendition（编码版本）**：同一原片按不同分辨率、码率或 codec 转出来的播放版本。
- **Worker slot（工作槽）**：一个可同时运行的编码任务名额；slot 数不能直接等同物理服务器数。

**可选方案**：三类都检查过。**消除它**：用观看时长 / 实际传输字节取代「每次完整 300 MB」，不要给未确认的 10 年留存做精确结论；**绕开它**：热门内容缓存、冷内容按需编码或延迟预热；**解决它**：分别算 ingest、留存、egress 与转码 slot，再补峰值和副本。

| 方案 | 三类 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 以真实播放字节建模 | 消除它 | 业界通用（主流） | 分设备、地区、视频长短统计观看字节 / 完成率，不把原片大小当每次播放量 | 需要埋点与历史数据；题目没给时只能先列变量 | 生产容量 / 预算预测 |
| 题面假设 + 场景上下界 | 绕开它 | 业界通用（主流） | 保留书中 300 MB full-play 作为上界，再算 25% / 50% 播放情景 | 情景不是实测；峰值另设系数 | 面试时间有限、题目未给看完比例 |
| 端到端 worker 基准 | 解决它 | 业界通用（特定场景） | 按片长、输出档位和实际硬件 benchmark 计算 slot-hours | 硬件代际、codec、质量预设变化时需重测 | 转码资源预算与扩容 |

**⭐ 最佳实践**：先按书的输入复算，再把未知参数写出来。每天 25,000,000 次播放 × 0.3 GB = 7,500,000 GB（7.5 PB）出网，均值约 694 Gbit/s；500,000 次上传 × 300 MB = 150 TB 新原片 / 日，入口均值约 13.9 Gbit/s。照图 14-2 分段算 30 日价格约 `$4.539M`，不是 `$4.5M` 的精确当代账单；图表只是书内价。若 365 天不删除原片，年末原片约 54.75 PB，十年约 547.5 PB，尚未加编码版本。转码也要算：假设每个视频 5 分钟、五档、每档一个 1× realtime slot、70% 利用率，示例约 12,400 并行 slot；题面没给片长和 benchmark，故不把它换算成机器台数。本文所有假设值都不是行业标准。

**伪代码**（估算公式；未知时明确停下而不是补猜）：

```text
函数 估算(DAU, 每人播放数, 上传比例, 原片GB, 实际播放GB, 片长分钟, 档数, 留存年, 实时倍率, 利用率):
    # 题面缺任何参数时先列假设，不用平均值冒充上限
    若 任一输入未知: 返回错误「待问或做情景值」     # 参数不完整时不要产出伪精确结果
    播放量 := DAU * 每人播放数
    新增原片GB := DAU * 上传比例 * 原片GB
    出网GB := 播放量 * 实际播放GB             # 实际传输可能小于完整原片
    留存PB := 新增原片GB * 365 * 留存年 / 1e6  # 十进制单位；只算原片
    slotHours := DAU * 上传比例 * 片长分钟 * 档数 / 60 / 实时倍率
    并发slot := slotHours / 24 / 利用率
    若 实时倍率 <= 0 或 利用率 <= 0 或 利用率 > 1: 返回「检查基准参数」
    若 实际播放GB > 原片GB: 返回「输入矛盾，检查单位」
    返回 (新增原片GB, 出网GB, 留存PB, 并发slot) # slot 不等于机器台数
```

**延伸阅读**：[CloudFront 定价模型](https://aws.amazon.com/cloudfront/pricing/)、[Netflix Open Connect 官方介绍](https://openconnect.netflix.com/en/)、[AWS MediaConvert job / queue 概念](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html)。

## 问题 2：冷热内容分层不是「热门进 CDN、冷门自建」一句话

**书中在哪**：p.222–223 CDN 成本估算；p.240「Cost-saving optimization」；图 14-2、图 14-28。

**问题是什么**：图 14-28 的思路是热门视频从 CDN 提供、其他视频走高容量 video servers。它把分层方向点出来了，却没回答缓存多长、按什么范围判断热门、冷内容谁来回源、边缘 miss 会不会把源站压垮，以及多一个地区复制的成本是否低于节约的跨网流量。视频热度还会变：刚发布的片可能突发热门，旧片也可能突然被带火。以固定「80/20」当成所有区域的事实，会把某些地区缓存容量花在不看的内容上；一次性全量预热则把冷视频的带宽和存储成本提前付掉。

**图示审查**：图 14-28 的 OCR（文字置信度 1.00）读出 `most popular videos`、`other videos`、`CDN`、`Video servers`；它表达冷热分流，但 OCR 没读到回源箭头、淘汰规则或区域标签，本轮不猜。书 p.240 同时提到只在部分区域分发、低热内容少做编码、短视频按需编码，这些是独立成本杠杆，图中未展开。

![图 14-28：热门与其他视频的交付分层](../markdown/assets/p240-img01.png)

**名词先看懂**：
- **长尾分布**：少数内容被反复访问，大量内容访问很少；每个地区的「热门」可能不同。
- **Cache hit ratio（缓存命中率）**：请求命中 CDN 边缘缓存的比例；还要看命中字节数，不能只看请求数。
- **Origin（源站）**：缓存未命中时负责返回原始对象的存储或服务。
- **ISP 内本地交付**：内容网络和互联网服务商合作，把流量留在离用户更近的网络位置；Netflix Open Connect 是公开例子，不代表小团队都应自建。

**可选方案**：**消除它**：只为有观看需求的视频生成对应码率与区域副本；**绕开它**：由 CDN 承担默认交付、按热度做区域预置与缓存层级；**解决它**：用真实字节成本和命中指标比较云 CDN、源站、存储、转码与运营。

| 方案 | 三类 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 全部视频走托管 CDN | 绕开它 | 业界通用（主流） | CDN 统一做全球入口，边缘命中热点、未命中回源 | 费用随流量 / 区域 / 请求而变；需保护源站 | 初期、流量分布未知、团队不运营网络 |
| 热门边缘预置 + 冷内容区域源站 | 绕开它 | 业界通用（主流） | 以地区热度和字节量决定预热、淘汰、回源路径 | 热度迁移会带来 cache churn；需要热点预测与回源限速 | 内容目录大、访问长尾明显 |
| ISP 合作 / 自建内容交付网 | 绕开它 | 业界通用（特定场景） | 在 ISP 网络或互联点放缓存设备，与对等网络分流 | 设备、运维、互联、选点和内容填充都要长期投入 | 超大规模、稳定流量、可与 ISP 合作的内容平台 |
| 所有冷内容全量预热 | 解决它 | 不推荐 | 无论请求都复制到每个边缘 | 存储与填充带宽按目录增长，冷对象副本浪费 | — |

**⭐ 最佳实践**：先把成本统一到「实际播放字节 × 地区分布」：出网、请求数、源站读、存储、预热 / 填充、编码和运营都要看。初期默认托管 CDN，保护源站并记录按地区的请求命中率、字节命中率、回源峰值、启动延迟和重缓冲率；指标稳定后再按区域做热度阈值与滞回（避免刚好过线就反复搬）。对冷内容可以少做编码档位或按首次观看触发编码，但要明确首次播放的等待体验。Netflix 的公开 Open Connect 资料证明 ISP 内本地化是大型内容网络可用的运营模式；它没有给出「对任意规模都便宜」的结论。适用前提：能获得足够匿名化的观看统计并按用户隐私策略保留。

**伪代码**（按地区热度更新分层，遥测不可用时保守回退）：

```text
函数 更新内容层级(视频, 地区, 窗口指标):
    若 指标缺失或延迟过大: 保持当前层级; 报警; 返回   # 不用陈旧遥测移动对象
    命中字节 := 窗口指标.CDN命中字节
    请求字节 := 窗口指标.总播放字节
    若 请求字节 == 0: 将该地区副本标记为冷; 返回       # 没有流量时不除零
    热度 := 命中字节 / 请求字节
    成本差 := 源站回源成本 - 边缘存储与填充成本
    若 热度 > 进入阈值 且 成本差 > 0 持续多个窗口: 安排预热  # 滞回避免抖动
    若 热度 < 退出阈值 持续多个窗口: 允许自然淘汰
    若 预热失败: 保留源站路径; 限制回源并发; 返回告警    # 不能让源站被击穿
    记录层级变更和成本估计
```

**延伸阅读**：[CloudFront 定价（当前模型需重查）](https://aws.amazon.com/cloudfront/pricing/)、[Netflix Open Connect](https://openconnect.netflix.com/en/)。

## 问题 3：断点续传要恢复的是上传会话，不是把视频任意切块

**书中在哪**：p.236–239「parallelize video uploading」和「pre-signed upload URL」；图 14-22、14-23、14-27。

**问题是什么**：书用 GOP 对齐切视频，解释失败后只重传片段，并由 API 发预签名 URL 让客户端直传。方向可行，但缺了最关键的会话协议：谁创建 upload session、客户端如何证明自己仍是资源所有者、每段的序号 / 校验结果存在哪、complete 时如何确认缺片、客户端重试 complete 是否幂等、失败后谁 abort，以及过期 parts 如何清理。书把 GOP 和传输 chunk 连在一起，容易让人误以为任意 part 都可独立解码；对象存储的 part 只是待拼接字节，未必具备视频帧边界。

**图示审查**：图 14-22 的 OCR 读到 `Split by GOP alignment`；图 14-23 有 GOP1 / GOP2 / GOP3 标签；图 14-27 有 `POST /upload` 和 `<pre-signed URL>`。这能确认书的上传意图，但 OCR 没读到 upload ID、part checksum、过期时间或 abort 路径；不能据此判断箭头是否漏画，也不能认为图里有完整安全策略。

![图 14-22：按 GOP 对齐的上传分片概念](../markdown/assets/p236-img02.png)

**名词先看懂**：
- **Multipart upload**：对象存储的「发起会话 → 上传 parts → complete」流程，断线时可只重传失败 part。
- **Upload ID / part number**：一次上传会话的 ID / 段序号；完成请求要提交已上传段的清单。
- **Checksum（校验和）**：验证收到的字节与发送端一致；不能只依赖 ETag，因为 multipart 对象的 ETag 不一定是整体 MD5。
- **预签名 URL**：限时 bearer token；谁拿到谁可按签名范围发请求，且有效期内可能被重复使用。

**可选方案**：**消除它**：不用自建中转层，让客户端直接传对象存储；**绕开它**：网络断开只重传失败 parts；**解决它**：服务端保存 session、所有者、对象代次与 checksum，在 complete 前验证并清理孤儿会话。

| 方案 | 三类 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 单请求整文件 PUT | 消除它（小文件场景） | 业界通用（特定场景） | 客户端一次上传完整对象 | 中断重来成本高；1 GB 文件在弱网下失败损失大 | 小文件 / 稳定高速网络 |
| 对象存储 multipart + session（推荐） | 解决它 | 业界通用（主流） | API 鉴权创建会话，客户端传 parts，校验后 complete | parts 与 session 状态需清理；调并发可能挤占移动端带宽 | 大文件、断点续传、跨地域上传 |
| 应用服务器代理转发 | 绕开它 | 过渡方案 | API 服务器接收再写对象存储 | 双倍带宽与连接占用，API 成为瓶颈 | 小规模、必须做同步内容检查 |
| GOP-aware 上传 / 媒体切分 | 解决它（媒体边界） | 业界通用（特定场景） | 媒体解析器在可恢复帧边界拆分，服务端再组装或直接生成分片素材 | codec / 容器 / 老客户端复杂；不是普通 multipart 的前提 | 需要边上传边预处理或低延迟片段处理 |

**⭐ 最佳实践**：视频上传走直接对象存储 multipart；应用进程只签发短期、单对象 / 单方法能力，暂存对象 key 带不可复用的 upload generation。创建 session 时记归属用户、声明大小上限、内容类型、目标对象与过期点；每个 part 失败只重试该 part，服务端用 list/checksum 核实后再 complete。complete 成功才触发一次幂等「原片已接收」事件；失败要保留可续传状态或显式 abort。S3 文档特别说明未完成 multipart 不会自动过期，parts 会继续计费，因此必须配置生命周期清理。预签名 URL 本身不是一次性凭证，也不等于文件已安全可播。所有端点都要有超时、限流、请求大小限制和失败状态。适用前提：使用支持 multipart 和校验和的对象存储；GOP 解析只在确实需要媒体边界时另加。

**伪代码**（服务端上传会话；包括重试、过期与失败）：

```text
函数 创建上传(用户, 声明大小, 类型):
    若 用户未授权 或 声明大小 > 1GB: 返回 403 / 413  # 拒绝未授权或超上限请求
    会话 := 对象存储.Initiate(唯一暂存Key, checksum算法) # 暂存 key 不覆盖已发布代次
    数据库.保存(用户, 会话ID, key, 声明大小, 类型, expiresAt, generation)
    返回 201 + 限时的 part 上传授权
函数 完成上传(用户, 会话ID, parts):
    行 := 数据库.按用户和会话查找(用户, 会话ID)
    若 行为空 或 已过期: 返回 404 / 410               # 会话过期不能继续写入
    若 已完成: 返回已有结果
    若 parts 缺号或 checksum 不匹配: 返回 400; 保留会话供重传
    尝试: 对象存储.Complete(会话ID, parts)             # complete 才形成正式对象
    捕获超时: 查询对象是否已完成; 仍不确定则返回 503  # 不盲目重复拼接
    标记状态 := ORIGINAL_RECEIVED; 幂等投递处理事件
    返回 202 + 状态查询地址
```

**延伸阅读**：[S3 Multipart Upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)、[S3 预签名 URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)、[RFC 9110 §15.3 `201 / 202`](https://www.rfc-editor.org/rfc/rfc9110.txt)。

## 问题 4：预签名上传、播放授权与版权保护是三种不同控制

**书中在哪**：p.239「Safety optimization: pre-signed upload URL」；p.239–240「protect your videos」；图 14-27；p.230 水印任务与图 14-8。

**问题是什么**：图 14-27 只讲客户端拿预签名 URL 后直接上传，正文随后把 DRM、AES 加密、水印并列成保护视频的方案。缺口是这几种机制各自回答不同问题：预签名 URL 授权一次对象操作；播放授权决定某用户能否取流；媒体加密 / DRM 决定哪些播放端能够解密；水印偏向标识传播副本。它们不能相互代替。对象存储 presigned URL 是 bearer token，复制者在过期前仍可能按范围访问；即使上传链路使用 HTTPS，拿到原片对象的授权人仍可以读取原片。若把「URL 有签名」当成「版权内容被加密」，最终保护目标就没有实现。

**图示审查**：图 14-27 OCR 读到 `POST /upload` 和 `<pre-signed URL>`，没读到对象 key 范围、过期、签发用户或内容大小限制；不代表原图里一定没有，只表示 OCR / 书文没有解释。图 14-8 将 watermark 画成独立 DAG 任务，图中任务能证明的是「可叠加水印处理」，不能证明它是访问控制或防复制机制。

![图 14-27：预签名上传流程](../markdown/assets/p239-img01.png)

**名词先看懂**：
- **Bearer capability（持有即授权的能力凭据）**：拿到令牌的人可在范围和有效期内使用；要像密码一样保护。
- **S3 pre-signed URL**：由服务端签出、绑定对象和 HTTP 方法的短期 URL，用于上传 / 下载对象。
- **CDN signed URL / cookie**：业务先判断观看权限，再给播放器有限时的边缘访问权。
- **DRM**（Digital Rights Management）：播放器 / 设备与许可服务协作控制解密资格；不是防止所有录屏的保证。
- **Watermark（水印）**：把标识叠进画面或音轨；它有助追溯，不是加密。

**可选方案**：**消除它**：若视频本来就公开，不对每个 segment 加用户级授权；**绕开它**：私有对象只通过经过身份验证的播放入口 / 边缘签名交付；**解决它**：明确威胁模型后分别部署上传授权、访问授权与内容保护。

| 方案 | 三类 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 公开对象 + 不受限 CDN | 消除它（仅公开内容） | 过渡方案 | 任何拿到路径的人均可取内容 | 不适合私有 / 付费视频，撤销路径慢 | 确认可公开的免费素材 |
| 上传预签名 + 播放 CDN 签名 | 绕开它 | 业界通用（主流） | 上传和播放分开鉴权；上传 URL 限对象 / 方法 / 时间，播放 URL 按订阅或权限发放 | URL 可转发；期限内难逐请求撤销，日志也可能意外保存 query | 私有视频、会员内容、租赁播放 |
| DRM / 媒体加密 | 解决它 | 业界通用（特定场景） | 播放器向授权服务取得许可证 / 密钥，媒体按协议加密 | 设备兼容、许可证服务、密钥轮换与运营成本 | 商业版权、设备生态需要 DRM 时 |
| 可见水印 / forensic watermark | 解决它（追溯） | 业界通用（特定场景） | 画面叠品牌或用户 / 会话标识以辅助识别副本来源 | 不阻止复制；个性化水印增加转码与隐私管理成本 | 追踪泄漏、版权归属说明 |

**⭐ 最佳实践**：创建上传会话先验证用户和配额，再给一个仅能写入新暂存对象的短时授权；原始 bucket 保持私有，未经审核 / 转码完成的素材不发公开播放链接。播放请求经业务鉴权后发短期 CDN signed URL 或 cookie，授权失败时不返回可直接访问的源地址。若要求付费版权保护，再评估 DRM 与媒体加密，密钥不与视频文件或签名 URL 混放；TLS、存储加密和用户播放权也要分开列。水印只作为标识 / 追溯措施，不能承诺阻止拷贝。AWS 文档证明签名 URL / DRM 是真实生产机制示例，但本章不推断 YouTube 对任何内容实际启用了哪些措施。适用前提：产品先定义公开视频、私有视频、儿童 / 版权内容与下架规则。

**伪代码**（先授权，再签出对应方向的能力；依赖不可用时不泄露源地址）：

```text
函数 请求上传(用户, 文件声明):
    若 身份服务不可用: 返回 503                      # 依赖故障，不签发能力
    若 用户无上传权限 或 配额不足: 返回 403            # 上传鉴权和播放权限分开
    若 文件声明超过上限: 返回 413                    # 不接受超大对象
    对象Key := 暂存前缀 + 随机代次 + 不可变文件名
    URL := 签发(对象Key, PUT, 短有效期, checksum约束)
    记录签发者、对象Key、有效期和审计ID               # 不把完整 URL 写入普通日志
    返回 URL 与上传会话ID
函数 请求播放(用户, 视频代次):
    若 视频状态 == PROCESSING: 返回 409 + statusUrl  # 资源当前状态还不能播放
    若 视频不存在: 返回 404
    若 用户无播放权 或 视频状态 == BLOCKED: 返回 403   # 暂时限制或权限不足
    若 视频状态 == TOMBSTONED: 返回 410              # 确认永久移除
    若 用户不具备观看权: 返回 403
    若 签名服务不可用: 返回 503; 不回退到公开源地址    # fail closed
    返回 短期CDN授权(不可变manifest路径)
```

**延伸阅读**：[S3 预签名 URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)、[CloudFront signed URLs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-urls.html)、[AWS MediaConvert DRM 能力](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html)。

## 问题 5：DAG 和队列不自动提供 exactly-once、反压或容量

**书中在哪**：p.230–235「DAG model / transcoding architecture」；p.238「parallelism everywhere」；p.242 错误处理；图 14-8、14-10、14-15、14-17、14-19、14-26。

**问题是什么**：书用 DAG 表示检测、视频 / 音频编码、缩略图、水印等依赖，再用任务队列、worker 队列、运行队列和 scheduler 把任务分配给 worker。它列了「失败就重试 / 换 worker」的原则，却没说明任务状态放哪、进程崩溃后由谁接管、重复消息如何防止重复写成片、永久坏输入如何停止、队列积压多久会耗完临时存储。队列能解耦生产者与消费者的时间，并不能让依赖输入尚未生成的子任务凭空并行。实际消息队列可能至少投递一次；没有幂等键、租约 / 超时和 DLQ，就会重做昂贵的编码并持续放大积压。

**图示审查**：图 14-17 的 OCR 能读到 task / worker / running queues 及 scheduler 文字；图 14-26 有 message queue、download、encoding module。OCR 标签重复但不含箭头端点，不能断言队列是否持久、资源队列是否单点或哪些任务已可运行。书 p.4081–4089 写了重试、重排和副本，但没有最大重试数、退避、幂等输出或 poison task 的隔离。

![图 14-17：任务队列与 worker 调度](../markdown/assets/p234-img01.png)

**名词先看懂**：
- **DAG**（Directed Acyclic Graph，有向无环图）：任务节点与先后依赖组成的无环图；只有输入依赖都完成才可调度。
- **Visibility timeout**：消费者领取消息后的隐藏期限；没 ack / delete 会再次可见。
- **At-least-once delivery**：消息至少送达一次，可能重复；业务要幂等，不可把它说成 exactly-once。
- **DLQ**（Dead-Letter Queue，死信队列）：超过重试策略的任务隔离起来，避免反复占用正常 worker。

**可选方案**：**消除它**：能在单个多输出编码 job 中共享输入 / 解码的工作，不拆成无意义小任务；**绕开它**：托管转码服务管理编码 job 队列与并行资源；**解决它**：自建持久 DAG 状态、worker lease、幂等输出和有界重试。

| 方案 | 三类 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 单机串行 pipeline | 消除它（小规模） | 过渡方案 | 进程顺序处理整条视频 | 吞吐受单机限制；节点故障从头重来 | 原型 / 小流量 |
| 托管转码 jobs + queues | 绕开它 | 业界通用（主流） | 按 job / template 生成多输出，托管队列管理并行资源 | 云厂商绑定、按 job / 输出计费；业务仍要管状态与发布 | 团队没有媒体基础设施能力 |
| 自建 DAG + 持久队列 | 解决它 | 业界通用（特定场景） | 状态库保存依赖、attempt、lease、输出代次；worker 幂等 | 状态模型与排障成本较高，队列不是事务数据库 | 多种内容处理、需定制调度和质量检测 |
| 失败任务无限重试 | 解决它（错误做法） | 不推荐 | 任何异常都重新入主队列 | 坏输入占满 worker，账单和积压失控 | — |

**⭐ 最佳实践**：让 DAG 状态库作为「事实来源」，队列只做通知 / 缓冲；消息含视频代次、节点 ID、配置版本与输入版本。worker 获得有期限的租约并周期性续租，结果写到不可变输出路径；成功后先原子记录节点成功，再 ack。短暂网络 / 服务错误做有上限的指数退避，格式损坏等非恢复错误转 FAILED；超过策略进入 DLQ 并告警。临时存储按代次 TTL 清理；队列年龄、最老任务、worker slot 使用率、编码耗时 / 片长比和重试率都要监控。AWS MediaConvert 的官方文档展示了真实的 job / queue / 多输出托管机制；SQS 官方文档明确标准队列 at-least-once，因此这些通用规则不是 YouTube 专属事实。机器数仍由问题 1 的基准决定，不能单靠队列长度推导。

**伪代码**（幂等任务执行；重试有上限，失败不丢状态）：

```text
函数 执行任务(任务ID):
    任务 := 状态库.领取租约(任务ID, worker, lease时长)
    若 任务不存在 或 前置节点未完成: 不执行; 返回    # 不能越过 DAG 依赖
    若 输出校验和已记录: 队列.ack(任务); 返回        # 重复投递时复用成功结果
    尝试: 结果 := 处理(任务输入版本, 任务配置版本)
    捕获 格式损坏: 状态库.标记FAILED(任务ID); 队列.ack(任务); 返回 # 非恢复错误不重试
    捕获 可恢复错误:
        若 任务.attempt >= 最大重试: DLQ.投递(任务); 状态库.标记FAILED # 阻止无限重试
        否则: 延迟重试(指数退避); 保留状态                  # 给下游恢复空间
        返回
    对象存储.写入(不可变输出路径, 结果, checksum)
    状态库.比较并交换(任务ID, RUNNING, SUCCEEDED, 输出版本) # 旧 worker 不覆盖新代次
    队列.ack(任务)
```

**延伸阅读**：[AWS MediaConvert jobs / queues](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html)、[Amazon SQS visibility timeout 与重复投递](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)。

## 问题 6：ABR 要对齐播放边界，GOP 不是网络 chunk 的同义词

**书中在哪**：p.228「Video streaming flow / protocols」；p.230–232 DAG / 视频编码；p.236「parallelize video uploading」；图 14-7、14-9、14-22、14-23。

**问题是什么**：书指出播放器可以在多分辨率 / 码率间切换，也展示 360p 到 4K 输出；它又说 GOP 是「chunk」且每段通常几秒、可独立播放，于是很容易把三个边界混成一个：对象上传 part 让传输可重试，GOP 是 codec 的帧依赖结构，HLS Media Segment 是播放列表里的媒体资源。三者可以刻意对齐，但不天然相等。若不同 rendition 的时间轴或关键帧边界错开，播放器切档可能要等、丢帧或重缓冲；仅生成多个分辨率文件并不能让客户端知道何时、如何切换。

**图示审查**：图 14-9 的 OCR 列出 360p、480p、720p、1080p、4K；图 14-22 有 `Split by GOP alignment`；图 14-23 有 GOP1/2/3。对应正文 p.3911–3921 只解释预处理与 GOP，没有清单样例、跨档位同步点、音频 / 字幕时间线或 codec 能力协商。RFC 8216 是 Informational RFC，不是 Internet Standards Track；其 §2 定义多个 Variant Stream / Media Playlist，§3 要求媒体分段编码流连续，H.264 视频分段 SHOULD 含 IDR，不能把 SHOULD 改写成对所有场景的绝对 MUST。

![图 14-9：多分辨率输出示例](../markdown/assets/p231-img02.png)

**名词先看懂**：
- **Master Playlist / Media Playlist**：HLS 总清单列可选 Variant Stream，媒体清单列有序 segment。
- **ABR**（Adaptive Bitrate）：播放器根据网络和缓冲选择 / 切换 Variant Stream。
- **GOP**：视频编码中一组有帧依赖的图片；不是 upload part 的协议术语。
- **IDR**：H.264 的解码刷新关键帧，常作为可随机起播边界。
- **Media Segment**：播放清单中的媒体资源，需满足容器、时间戳和解码连续性约束。

**可选方案**：**消除它**：没有真实设备 / 带宽需求的编码档不生成；**绕开它**：采用成熟 HLS packager / 托管输出模板，不手写容器细节；**解决它**：统一输出 ladder、关键帧 / segment 边界、音视频时间戳与 manifest。

| 方案 | 三类 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 单个渐进式文件 | 消除它（无需 ABR 时） | 业界通用（特定场景） | 下载 / 播放一个 MP4 文件 | 网络变化时不易平滑切码率；长文件启动 / seek 受格式影响 | 下载、内部小视频、简单播放器 |
| 多个孤立 MP4（书图输出） | 绕开它（固定选档） | 过渡方案 | 生成多分辨率文件，由客户端另行挑一个 | 没有标准清单、码率与切档边界未声明 | 原型 / 固定网络环境 |
| HLS 多 Variant + 对齐 Media Segment | 解决它 | 业界通用（主流） | Master Playlist 列版本，Media Playlist 列 segments，播放器按网络切换 | 需要编码器 / packager / 播放器兼容与 ABR 测试 | Web / 移动 / TV 分发 |
| 上传 part 直接当播放分片 | 解决它（错误做法） | 不推荐 | 用上传 chunk 顺序拼成播放列表 | 任意字节边界不保证容器、时间戳或关键帧可解码 | — |

**⭐ 最佳实践**：把输入编码为经过设备矩阵验证的一组 rendition，每个版本给清楚 codec、码率、分辨率、帧率和音频 / 字幕关联；封装器在共同的时间轴和关键帧位置生成播放分段与 manifest。客户端下载 master manifest 后根据测得带宽和播放缓冲切换；服务端监控起播时间、重缓冲、档位切换与错误率。GOP 可作为编码并行或随机访问边界，但播放器读取的是协议定义的 Media Segment，上传 multipart 的 part 甚至可能只是任意字节范围。RFC 8216 提供 HLS 的清单和 segment 机制；具体时长、码率梯度和设备支持必须用真实播放器 / 编码设置验证，书没有给通用最优值。

**伪代码**（只有所有播放输出校验后才写入清单）：

```text
函数 生成播放清单(视频代次, 预期档位):
    输出 := 查询该代次的已完成编码结果
    若 输出缺任一必需音轨或档位: 返回 PROCESSING # 不发布半成品清单
    对每个档位:
        若 codec 不在设备策略允许集合: 标记为不可发布; 继续
        若 segment 时间戳不连续 或 校验失败: 返回 FAILED # 播放时间线必须连续
        若关键帧边界未通过播放探测: 返回 FAILED    # H.264 segment 检查 IDR
    可用档位 := 通过校验的输出
    若 可用档位为空: 返回 FAILED「无可播放编码」
    生成每档 Media Playlist 和 Master Playlist
    写入不可变 manifest 路径并校验可读               # 代次路径避免覆盖旧版本
    返回 manifest版本
```

**延伸阅读**：[RFC 8216 HTTP Live Streaming](https://www.rfc-editor.org/rfc/rfc8216.txt)、[AWS MediaConvert 多输出与 ABR packaging 概览](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html)。

## 问题 7：`READY` 必须等成片 manifest，而不能等「原片收到」

**书中在哪**：p.224–227 上传 / 元数据流程；p.235–240 转码产物与 CDN；图 14-4、14-5、14-6、14-20、14-25、14-28。

**问题是什么**：书的上传图把原片上传、转码、输出对象存储、completion queue、handler 更新元数据 / cache 和 CDN 分发连成流程；文字明确写出转码存储与完成事件并行。它却没有给出 API 在哪一刻通知「可观看」，也没定义 completion handler 是否等待全部必需 rendition、manifest 与源对象可读。收到原片只能说明 ingest 完成，不表示编码成功；某个 worker 完成也不表示音轨、字幕、所有输出版本齐全。若数据库先标 `READY`，播放器可能读到不存在的对象；若 metadata cache 仍是旧版本，可能返回旧 manifest。书的文字没有明确说一定发生这种竞态，因此审查结论是「提交屏障未定义」，不是断言现网 bug。

**图示审查**：图 14-5 OCR 读到 3a 输出存储 / CDN 与 3b completion queue / handler 的分支编号，图 14-6 单独画 metadata update；图 14-4 / 14-5 有「transcoding complete」字样。OCR 不能判定分支 join、API 回执条件或队列顺序；书 p.3819–3823 的正文也只说明两个分支并行、随后 API 告知成功。因此正文应补「ready 的前置条件」和失败状态。

![图 14-5：输出存储和完成事件的并行步骤](../markdown/assets/p226-img01.png)

**名词先看懂**：
- **Processing state（处理状态）**：把接收、处理中、可播放、失败、下架区分开，客户端不靠猜 HTTP 超时判断。
- **Manifest generation（清单代次）**：一次完整编码输出集合的不可变版本号，防止旧新版本混读。
- **原子发布**：多个对象不能一起做跨对象事务；先落完对象，再用一个 metadata pointer 切到新 manifest。
- **Strong read-after-write**：S3 单对象成功写入后可立即读取；不代表多对象、数据库和 CDN 同时提交。

**可选方案**：**消除它**：先把所有输出写成不可变代次，只有一个指针能让该代次被读到；**绕开它**：播放器只请求已发布 manifest，缓存 key 带 generation；**解决它**：completion handler 检查每个输出与 checksum，再条件更新状态。

| 方案 | 三类 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 上传原片后立即标 READY | 解决它（错误做法） | 不推荐 | API 在对象上传完成时通知播放成功 | 转码 / manifest / CDN 源文件可能尚未完成 | — |
| 代次化输出 + manifest commit | 消除它 | 业界通用（主流） | 输出写不可变 key；全部校验后原子切 metadata manifest pointer | 多一层状态与清单校验；旧版本需生命周期回收 | 多输出转码 / CDN 播放 |
| 播放时逐个探测对象 | 绕开它 | 过渡方案 | 每次请求去检查某个 rendition 是否存在 | 每次请求变慢，边缘缓存与权限逻辑复杂 | 小规模过渡 / 调试 |
| 等 CDN 所有边缘预热后才 READY | 解决它（错误做法） | 不推荐 | 等全网每个 PoP 拉齐内容 | 用户地域未知，永远可能有冷边缘；把正常冷启动误当未发布 | — |

**⭐ 最佳实践**：状态至少拆 `UPLOADING → ORIGINAL_RECEIVED → PROCESSING → READY`，并有 `FAILED` / `BLOCKED` / `DELETED`；上传 API 成功只确认原片接收。每次重编码分配新 generation，worker 写 `videoId/generation/...` 不覆盖旧对象；completion handler 验证所需视频、音频、manifest 与元数据版本，再以数据库条件更新一次 `READY` 指针。CDN 源对象可读、权限策略已配置后即可发布，不要求全世界边缘都预热；未命中由 CDN 正常回源。S3 文档确认单 key 强读后写且更新原子，同时明确不同 key 间没有原子更新；所以「所有输出一起发布」是应用层屏障。事件重复时 generation / event ID 去重，缓存指针用版本键或失效，失败时旧 READY 版本继续服务。适用前提：能用元数据数据库做单记录条件更新，并有生命周期清理旧代次。

**伪代码**（只在全部输出校验后原子切换 manifest）：

```text
函数 发布视频(videoID, generation):
    任务 := DAG.读取代次(videoID, generation)
    若 任务未全部成功: 返回 PROCESSING              # 不能把部分完成冒充 READY
    清单 := 任务.输出清单
    对每个必需输出:
        若 对象不存在 或 checksum不匹配: 标记任务重试; 返回 FAILED_OR_RETRY # 可能是乱序或写入失败
    若 清单缺音频 / 必需档位 / 时长元数据: 返回 FAILED
    manifest := 写不可变manifest(清单, generation)
    若 manifest不可读: 保持旧READY代次; 返回 RETRY # 原子切换前旧版本继续服务
    更新 := DB.CAS(视频当前代次, generation, 状态=READY, manifest路径)
    若 更新失败: 重新读取状态; 若已是同generation READY则成功; 否则冲突报警 # 重复事件幂等
    清除旧metadata缓存或切到版本化cache key
    投递幂等VIDEO_READY事件
    返回 READY
```

**延伸阅读**：[S3 consistency model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel)、[RFC 9110 §15.3.3 `202 Accepted`](https://www.rfc-editor.org/rfc/rfc9110.txt)。

## 问题 8：把「可用 / 安全 / 可恢复」变成状态契约与演练

**书中在哪**：p.221 澄清 encryption / 1 GB 上限；p.224 metadata DB / cache；p.239 上传授权；p.242–243 error handling / wrap-up。

**问题是什么**：书列出了 API server 挂了换节点、cache 挂了用副本、数据库主库挂了提升从库等动作，但没有把这些动作连到用户能理解的状态和服务目标：上传接口何时返回、客户端去哪里查进度、错误是否可重试、视频下架后多久停止播放、对象与 metadata 如何一起恢复。图里有 CDN、DB、queue，却没有安全访问边界、服务间超时与背压、备份 / 灾难恢复和观测指标。只写「高可用」无法回答一个 worker 积压 10 小时、对象已经写完但数据库还没标 READY、用户撤回视频但 CDN 仍持有缓存时会发生什么。

**图示审查**：图 14-3 / 14-4 / 14-27 的 OCR 能读到 Client、API、CDN、storage、metadata 和签名 URL 标签；OCR 不显示 TLS、身份、超时 / retry、访问日志或删除路径。p.242–243 列的组件故障恢复说明了若干组件策略，但没有端到端 SLO、RPO / RTO、下架传播目标或恢复演练证据。

![图 14-27：上传 API 与预签名对象能力](../markdown/assets/p239-img01.png)

**名词先看懂**：
- **202 Accepted**：HTTP 请求已被接受，但异步工作尚未完成；RFC 9110 建议响应说明当前状态并指出状态监控资源。
- **RPO / RTO**：最多容忍丢多少数据 / 故障后多久恢复；对象、数据库、密钥与状态队列可能有不同目标。
- **Takedown（下架）**：让内容停止被发现 / 新授权 / 播放；需同时处理 metadata、播放授权和边缘缓存。
- **SLO**（Service Level Objective，服务目标）：例如上传成功率、起播时间、重缓冲率；用指标而不是「很可靠」表述。

**可选方案**：**消除它**：用状态 API 代替客户端长连接等待编码完成；下架时不再签新播放 URL；**绕开它**：对 READY 内容允许缓存继续服务，未就绪 / 鉴权依赖故障时明确返回状态；**解决它**：定义身份、API、超时、队列、备份与可观测性责任，并定期演练。

| 方案 | 三类 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 同步上传并等待全部转码 | 解决它（等待模式） | 过渡方案 | 一次请求等到 READY 才返回 | 长连接、重试与 worker 扩容复杂，用户体验差 | 极小文件 / 低延迟内部流程 |
| 异步资源状态契约 | 消除它（长连接等待） | 业界通用（主流） | 创建 upload resource；complete 返回 202 + status URL；状态到 READY / FAILED | 客户端要轮询 / 收事件；状态迁移要定义 | 大文件与秒到小时级处理 |
| 多区域全 active-active | 绕开它（区域故障） | 业界通用（特定场景） | API、元数据、对象、队列与播放全跨区部署 | 数据复制、写冲突、密钥与成本复杂；题面并未要求 | 已有全球规模与严格区域可用目标 |
| 只备份 metadata DB | 解决它（错误做法） | 不推荐 | 认为对象能重传、数据库快照足够 | 已发布链接对应的对象 / manifest / 密钥可能丢失或错代 | — |

**⭐ 最佳实践**：API 的状态和媒体生命周期一致：创建上传资源用 201；客户端 complete 后若还要转码就回 202 + 可查询状态 URL；状态资源明确 `UPLOADING / PROCESSING / READY / FAILED / BLOCKED`，play 路径只读 READY 代次。RFC 9110 明确 202 不代表处理已完成，也不保证最终一定成功。创建 / 播放授权按用户或租户限额；下架后停止签新 URL、将状态转为 BLOCKED、失效或等待短期缓存 / token 到期，并记录审计。跨服务调用设置超时、有限重试与退避，队列积压时限流新上传而不是无限接收。对象、manifest、metadata、队列重建依据和密钥版本要分别备份 / 保留，业务定义 RPO/RTO 并做恢复演练；不要把复制等同备份，也不要假设对象存储与关系库有跨服务事务。监控上传分片失败率、从上传到 READY 的 P95、编码队列年龄、播放起播 / rebuffer、区域字节命中、下架传播时延和恢复结果。适用前提：产品能为公开 / 私有内容、保留期限和恢复成本做明确决策。

状态码也跟生命周期一致：仍在处理的已知资源用 409 + status URL；暂时禁用或无权播放用 403；从未存在用 404；只有确认永久移除时用 410。RFC 9110 §15.5.5 / §15.5.11 明确 404 不区分暂时 / 永久，而 410 用于已知很可能永久不可用的资源。

**伪代码**（API 回执与播放契约；含依赖故障）：

```text
POST /v1/videos:
    鉴权失败 -> 401; 超配额 -> 429 + Retry-After     # 429 用于速率限制
    创建上传资源与限定对象的授权 -> 201 + uploadId / expiresAt # 返回已创建资源
POST /v1/videos/{id}/complete:
    checksum或大小不符 -> 400 / 413; 对象存储超时 -> 503 # 失败分支可重试
    接收完成并排入转码 -> 202 + statusUrl
GET /v1/videos/{id}/status:
    返回 UPLOADING / PROCESSING / READY / FAILED / BLOCKED / TOMBSTONED # 区分暂时封禁与永久移除
GET /watch/{id}:
    READY 且用户有权 -> 发短期 CDN 授权             # 未授权不暴露源对象
    PROCESSING -> 409 + statusUrl; 无播放权 / 暂时封禁 -> 403
    从未存在 -> 404; 确认永久移除 -> 410
恢复演练:
    同时核对对象、manifest、metadata、密钥引用和队列重建点
    任一校验失败 -> 不开放 READY; 保留旧代次或告警人工处理 # 恢复不完整时 fail closed
```

**延伸阅读**：[RFC 9110 §15.3.2–15.3.3、§15.5.2–15.5.11、§15.6.4](https://www.rfc-editor.org/rfc/rfc9110.txt)、[RFC 6585 §4 `429`](https://www.rfc-editor.org/rfc/rfc6585.txt)、[S3 versioning / replication / consistency](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel)。

## 图示审查表

PDF 图像数 / 页面尺寸见「阶段 0」；以下逐图映射以本章 Markdown 与父会话 OCR 为依据。资源链接都是相对路径。OCR 无法读取箭头、线型与颜色，故此表审查的是文字和正文一致性，不冒充原图目视结论。

| 图号 | 页 / 相对资源 | OCR / 正文对应 | 问题或影响 / 复核状态 |
|---|---|---|---|
| 14-1 | p.220 / [p220-img01.png](../markdown/assets/p220-img01.png) | YouTube 首页、视频卡片；正文用于引出设计范围。 | 不是架构图。右侧一词 OCR 置信度 0.30，非系统结论；需人工复核该词即可。 |
| 14-2 | p.222 / [p222-img01.png](../markdown/assets/p222-img01.png) | 月度按区出网阶梯价格；美国档位 OCR 数值置信度 1.00。 | 正文把最高档 `$0.02/GB` 直接当日均价；按月阶梯复算后稍高。价格属于书内快照，不是 2026 现价。 |
| 14-3 | p.223 / [p223-img01.png](../markdown/assets/p223-img01.png) | Client、CDN、API servers；对应播放与其他 API 流量分开。 | OCR 没读到箭头，流向按 p.3763–3767 正文解释；没有安全 / 失败路径文字。 |
| 14-4 | p.224 / [p224-img01.png](../markdown/assets/p224-img01.png) | Original / transcoded storage、metadata cache / DB、transcoding servers、queue / handler、CDN。 | OCR 只能确认组件文字；一个队列符号置信度 0.50；是否有依赖 / 完成屏障需人工核图。 |
| 14-5 | p.226 / [p226-img01.png](../markdown/assets/p226-img01.png) | 上传步骤 2、3a、3b、3b.1、4；与正文的并行存储 / completion event 对应。 | OCR 看不到连接方向；书文未给两个分支 join 与 API READY 条件，进问题 7。 |
| 14-6 | p.227 / [p227-img01.png](../markdown/assets/p227-img01.png) | metadata update、API servers、metadata cache / DB。 | 单独的 metadata flow 未说明与原片对象 / 转码 generation 的原子性；箭头未确认。 |
| 14-7 | p.228 / [p228-img01.png](../markdown/assets/p228-img01.png) | Client / TV、streaming video、CDN。 | OCR 无箭头 / manifest / 播放授权文字；协议细节在正文问题 6 补。 |
| 14-8 | p.230 / [p230-img01.png](../markdown/assets/p230-img01.png) | Original video 分解到 inspection、video / audio encoding、thumbnail、watermark、assemble。 | 展示 DAG 类型任务；执行状态、权限和错误分支未由 OCR 读出。 |
| 14-9 | p.231 / [p231-img02.png](../markdown/assets/p231-img02.png) | 360p / 480p / 720p / 1080p / 4K 输出。 | OCR 的 `360p` 大小写有噪声；是示例，不含码率、codec 或 ladder 决策。 |
| 14-10 | p.231 / [p231-img01.png](../markdown/assets/p231-img01.png) | Preprocessor、DAG scheduler、resource manager、workers、temporary storage、encoded video。 | OCR 标签给出模块，不足以确认调度箭头 / 故障路径。 |
| 14-11 | p.232 / [p232-img03.png](../markdown/assets/p232-img03.png) | 与图 14-10 相同的架构标签。 | OCR 没有读取差异化高亮；按正文作为预处理阶段图，不推断图中变化。 |
| 14-12 | p.232 / [p232-img02.png](../markdown/assets/p232-img02.png) | Download → Transcode 简化 DAG。 | OCR 不能确认依赖箭头细节；正文用它解释两节点任务。 |
| 14-13 | p.232 / [p232-img01.png](../markdown/assets/p232-img01.png) | `download-input` / `transcode` 配置节点。 | 少数字符 OCR 置信度较低，不引用为精确配置语法；图没有重试 / 输出校验字段。 |
| 14-14 | p.233 / [p233-img02.png](../markdown/assets/p233-img02.png) | Preprocessor / DAG scheduler / resource manager 架构标签。 | OCR 与 14-10 相似；不做视觉差分，不能断言新增高亮。 |
| 14-15 | p.233 / [p233-img01.png](../markdown/assets/p233-img01.png) | Stage 1 视频 / 音频 / metadata，Stage 2 编码与 thumbnail。 | OCR 文字与正文 stage 描述吻合；失败、超时、取消状态未显示。 |
| 14-16 | p.234 / [p234-img02.png](../markdown/assets/p234-img02.png) | 重复的六模块架构标签。 | OCR 无法确认该阶段特有变化；只按正文的 resource manager 章节定位。 |
| 14-17 | p.234 / [p234-img01.png](../markdown/assets/p234-img01.png) | task / worker / running queues、resource manager、scheduler。 | 一个运行队列标签 OCR 噪声；高优先级选择已读到，持久性 / HA / 可见性超时没从图中文字识别。 |
| 14-18 | p.235 / [p235-img03.png](../markdown/assets/p235-img03.png) | 重复的转码系统模块图。 | 与其他架构图 OCR 相似，微小布局差异待人工复核。 |
| 14-19 | p.235 / [p235-img02.png](../markdown/assets/p235-img02.png) | workers 运行 watermark、encoder、thumbnail、merger。 | 中央连线标记置信度 0.50；不能据此判定并行依赖。 |
| 14-20 | p.235 / [p235-img01.png](../markdown/assets/p235-img01.png) | 重复的六模块图。 | OCR 无法区分高亮 / 箭头变化；按正文对应 temporary storage。 |
| 14-21 | p.236 / [p236-img03.png](../markdown/assets/p236-img03.png) | 重复的六模块图。 | 图片边界 / 标题有 OCR；正文转到 encoded video，本轮不推断图中标记。 |
| 14-22 | p.236 / [p236-img02.png](../markdown/assets/p236-img02.png) | `Split by GOP alignment`。 | 书把 GOP 与上传分片联系，图本身无 multipart 协议 / 重试字段；chunk ≠ GOP ≠ segment。 |
| 14-23 | p.236 / [p236-img01.png](../markdown/assets/p236-img01.png) | Original storage 与 GOP1 / GOP2 / GOP3、client。 | OCR 能读 GOP 列表，不能确认每 GOP 独立解码或 IV 字段含义；需人工复核。 |
| 14-24 | p.237 / [p237-img02.png](../markdown/assets/p237-img02.png) | North America / Asia / Europe / South America 上传中心。 | 地理站点示意未给地域容量、路由失败或跨区复制机制。 |
| 14-25 | p.237 / [p237-img01.png](../markdown/assets/p237-img01.png) | original / segmented / encoded videos、upload / download / encoding modules。 | `module` 一处 OCR 置信度 0.30；错误重试 / checksum / 最终 publish 没读到。 |
| 14-26 | p.238 / [p238-img01.png](../markdown/assets/p238-img01.png) | 三个 Message queue、Download / Upload / Encoding module。 | OCR 标签能读出队列，不说明 ack、重复、顺序或积压；进问题 5。 |
| 14-27 | p.239 / [p239-img01.png](../markdown/assets/p239-img01.png) | `POST /upload`、`<pre-signed URL>`、User / API / storage。 | 未读到过期、HTTP 方法限制、用户归属或 checksum；进问题 3 / 4。 |
| 14-28 | p.240 / [p240-img01.png](../markdown/assets/p240-img01.png) | most popular videos / other videos / CDN / video servers。 | OCR 无回源、区域热点、淘汰规则；进问题 2。 |

需人工复核项：图 14-1 单个右侧首页词；14-4 / 14-5 的队列与完成屏障箭头；14-13 DSL 低置信字符；14-19 连线标记；14-25 `module` 标签；以及所有多张重复底图的微小高亮差异。这里不把 OCR 不确定项写成图错。

## 名词与缩写速查

| 术语 | 白话解释 | 参考 |
|---|---|---|
| DAU / Egress | 日活用户 / 传给用户的出网流量 | [CloudFront Pricing](https://aws.amazon.com/cloudfront/pricing/) |
| CDN / Cache hit ratio | 全球边缘交付网络 / 请求或字节命中缓存的比例 | [Netflix Open Connect](https://openconnect.netflix.com/en/) |
| ABR / Variant Stream | 自适应码率 / 同内容不同码率或分辨率的可切换版本 | [RFC 8216 §2](https://www.rfc-editor.org/rfc/rfc8216.txt) |
| HLS Master / Media Playlist | 多版本总清单 / 具体媒体分段清单 | [RFC 8216 §2–4](https://www.rfc-editor.org/rfc/rfc8216.txt) |
| GOP / IDR / Media Segment | 编码帧组 / 解码刷新帧 / 播放协议中的媒体片段 | [RFC 8216 §3](https://www.rfc-editor.org/rfc/rfc8216.txt) |
| Rendition / codec / container | 编码版本 / 压缩算法 / 媒体封装 | [MediaConvert overview](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) |
| Multipart upload / Upload ID | 分段对象上传 / 一次上传会话的标识 | [S3 Multipart](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html) |
| ETag / checksum | part 回执标记 / 用于校验数据完整性的摘要 | [S3 Multipart](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html) |
| Pre-signed URL / CDN signed URL | 上传对象能力 / 经过业务授权后的播放能力 | [S3 URL](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)、[CloudFront URL](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-signed-urls.html) |
| DRM / watermark | 解密资格管理 / 内容标记或追溯 | [MediaConvert overview](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) |
| DAG / visibility timeout / DLQ | 依赖图 / 消息隐藏租期 / 死信队列 | [SQS timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) |
| Atomic publish / generation | 全部输出校验后切换不可变清单版本 | [S3 consistency](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel) |
| 202 Accepted | 已收请求，但异步处理尚未完成 | [RFC 9110 §15.3.3](https://www.rfc-editor.org/rfc/rfc9110.txt) |
| RPO / RTO / SLO | 可接受丢失量 / 恢复时间 / 服务目标 | 见 `GLOSSARY.md` 第一章与第二章已收录条目 |

## 最佳实践速查表

| 场景 | 用什么 | 关键动作 / 约束 |
|---|---|---|
| 容量估算 | 播放字节 + 原片 / 编码留存 + worker slot 公式 | 题面假设与实测值分开；峰值、留存、片长要问清 |
| CDN 成本 | 先托管 CDN，再按区域热度逐步分层 | 计算边缘命中字节、源站峰值、请求 / 存储 / 运维全成本 |
| 上传 | 直接 multipart 到私有对象存储 | 会话归属、大小限制、checksum、complete / abort、孤儿清理 |
| 播放鉴权 | 经业务 entitlement 后签发短期 CDN URL / Cookie | 签名不是内容加密；过期时间与下架传播需定义 |
| 版权保护 | 按威胁模型选媒体加密 / DRM / 水印 | 不把水印当访问控制，不承诺 DRM 阻止所有录屏 |
| 转码 DAG | 持久状态 + 幂等输出 + 有界重试 / DLQ | 队列可能重复；监控积压 / lease / worker slots |
| ABR 播放 | Master Playlist + 多 rendition + 时间对齐 segment | GOP、上传 part、HLS segment 不混为一谈 |
| 发布 | 完整输出 → 校验 manifest → 原子切 READY generation | 不要求全 CDN 预热，但 origin 和权限应已就绪 |
| 接口 | 上传资源 + complete 返回 202 + status URL | `READY` 代表可播；错误 / 限流 / 失败状态可机器处理 |
| 备份与恢复 | 对象、manifest、metadata、密钥引用、状态重建一起演练 | 分别定义 RPO / RTO；复制不自动等于备份 |

## 60 分钟口述脚本

| 时间盒 | 面试动作与可交付物 |
|---|---|
| 0–2 分钟 | 问清设计对象：点播视频还是含直播；上传端、播放端和审核流程是否在范围内。 |
| 2–4 分钟 | 问客户端：Web / iOS / Android / TV；最低网络、codec 与分辨率范围。 |
| 4–6 分钟 | 问文件：最大大小、平均时长 / 大小、可接受上传耗时、支持断点续传吗。 |
| 6–8 分钟 | 问观看：每天播放数、平均看多久、热门 / 区域分布、起播和重缓冲目标。 |
| 8–10 分钟 | 问生命周期：公开视频 / 私有 / 付费、审核下架、保留期、恢复目标。 |
| 10–12 分钟 | 写题面假设：5M DAU、5 次播放、10% 上传、300 MB；注明 2020 题面不是当前事实。 |
| 12–14 分钟 | 算 25M 播放 / 日、500K 上传 / 日；指出题面无峰值和完成率。 |
| 14–16 分钟 | 算 7.5 PB egress / 日、150 TB 新原片 / 日；追问留存和多码率存储。 |
| 16–18 分钟 | 指出图 14-2 是月阶梯价；`$0.02` 是书内高流量档，不直接当当前报价。 |
| 18–20 分钟 | 画高层图：Client → API / Upload session → Object Storage → DAG / Queue / Workers → Manifest / Metadata → CDN → Player。 |
| 20–22 分钟 | 用两种颜色分开上传数据面和控制面；API 不代理大视频字节。 |
| 22–24 分钟 | 讲上传：签发 scoped URL、multipart parts、checksum、complete / abort。 |
| 24–26 分钟 | 讲状态：UPLOADING、PROCESSING、READY、FAILED、BLOCKED；接收成功不是可播放。 |
| 26–28 分钟 | Deep dive ①：DAG 节点、输入 / 输出版本、幂等 key、重试上限、DLQ。 |
| 28–30 分钟 | 说明 queue at-least-once；worker 崩溃靠 lease 超时重派，不宣称 exactly-once。 |
| 30–32 分钟 | 估转码并发公式：上传量 × 时长 × 输出档数 ÷ real-time factor；实际值靠 benchmark。 |
| 32–34 分钟 | Deep dive ②：HLS master / media playlist、多 rendition、segment / IDR 时间轴。 |
| 34–36 分钟 | 把 GOP、对象 multipart part、HLS segment 三个概念说开。 |
| 36–38 分钟 | 讲 CDN：先托管边缘；按区域字节命中、热点和源站带宽做预热 / 长尾策略。 |
| 38–40 分钟 | 讲访问：私有源站、用户 entitlement、短期 CDN signed URL；签名不等于加密。 |
| 40–42 分钟 | 讲 DRM / AES / watermark 各自威胁模型；若题面不要求版权保护则不堆方案。 |
| 42–44 分钟 | 讲发布屏障：所有必需输出和 manifest 验证后 CAS 切 READY；CDN 冷边缘允许正常回源。 |
| 44–46 分钟 | 讲失败：part 重试、转码有限退避、DLQ、DB / object store 超时、队列反压。 |
| 46–48 分钟 | 讲下架：停止新授权、BLOCKED 状态、缓存失效 / 短 TTL、审计记录。 |
| 48–50 分钟 | 讲恢复：对象 + metadata + manifest + key reference 一起恢复，定义 RPO / RTO 并演练。 |
| 50–53 分钟 | 讲指标：upload completion、queue age、encode real-time factor、起播 P95、rebuffer、区域 CDN 命中字节。 |
| 53–56 分钟 | 面试官追问成本时用书内 tier 假设复算，并标记请求费 / 现价 / 片长 / 实际观看量未知。 |
| 56–58 分钟 | 面试官追问可靠性时说明状态幂等与恢复流程，不用「多副本」当完整答案。 |
| 58–60 分钟 | 收尾：复述数据流与两项关键 trade-off（缓存成本 vs 热点延迟；发布速度 vs 成片正确性），说清下一步压测 / benchmark。 |

## 第二遍重读

### 每题的漏网方案（第一版没想到的）

| # | 漏网方案 | 类别 | 第一版的缺口 |
|---|---|---|---|
| 1 | 原片留存周期、部分观看字节、转码 worker slot-hours | 消除 / 解决 | 第一版把 daily intake 当 capacity，没有累积与 compute 维度。 |
| 2 | 按地区统计 bytes hit 与热度变化；用滞回避免频繁预热 / 淘汰 | 绕开 | 第一版把「热点」当固定全局标签。 |
| 3 | multipart upload 的 abort / lifecycle 清理、complete 幂等、checksum | 解决 | 第一版只讲「失败只重传一片」，没讲孤儿会话仍计费。 |
| 4 | 播放 entitlement 与 upload capability 分开；签名 URL 可复用直至失效 | 解决 | 第一版把 URL 签名统称「视频安全」。 |
| 5 | at-least-once 重复投递、DAG state store、DLQ 与队列反压 | 解决 | 第一版只想到「失败重试」。 |
| 6 | 低热内容少做编码档位 / 按需编码；segment 边界要解码连续 | 消除 / 解决 | 第一版从 360p–4K 文件清单跳到了 ABR 可用。 |
| 7 | 不等 CDN 所有边缘热身；用 manifest generation 做应用级 commit | 消除 | 第一版容易把「CDN 已全量分发」误当 READY 前置。 |
| 8 | 下架停止签发新 URL + 审计；RPO/RTO 需涵盖对象 / 元数据 / 密钥；202 带 status URL | 消除 / 解决 | 第一版只按组件列「主挂提升从」，缺业务状态与整机恢复。 |

### 我还没想透的问题

1. 书中的 300 MB 原片与实际播放字节差多少，应该用哪些匿名化的播放器事件估算？
2. 题面 500,000 uploads/day 下的平均时长 / codec / 质量档位分布若长尾很重，编码队列峰值如何估？
3. 不同移动网络地区的首次起播延迟目标和 CDN / ISP 合作的盈亏线如何一起评估？
4. multipart parts 是否应由客户端保存状态，还是服务器维护可续传清单；移动端卸载后怎样恢复？
5. DRM license 服务的可用性和区域密钥策略如何纳入 RPO / RTO？本章资料只验证了概念分层。
6. 热点突发时，边缘 miss、Origin Shield、源站限并发与预热的最优组合需用实测验证。
7. 编码器队列堆积时，按用户、视频、清晰度哪个维度做 load shedding 才最公平？
8. 对象版本、DB metadata generation、CDN cache key 变更如何确保长期旧 URL 不把用户送到错版本？

## 附录 A：估算数字与来源口径

| 数字 | 值 | 来源 / 性质 |
|---|---:|---|
| DAU / 每日播放 | 5M / 每人 5 次 | 书 p.221 面试假设，不是当前 YouTube 数字。 |
| 上传比例 / 平均文件 | 10% 每日 1 个 / 300 MB | 书 p.221 假设；最大 1 GB。 |
| 播放量 | 25M / 日 ≈ 289.4 / 秒均值 | 题面乘法；无峰值系数。 |
| 原片新增 | 150 TB / 日 | 500K × 300 MB，十进制。 |
| 出网 | 7.5 PB / 日，约 694.4 Gbit/s 平均 | 假设每次播放完整传 300 MB；不是实测峰值。 |
| 图 14-2 书内阶梯价 | `$0.085` → `$0.020` / GB / 月，按档 | 父会话 OCR 置信度均 1.00；仅书图价格快照。 |
| 30 日按书图边际价 | 约 `$4.539M` | 225 PB / 30 日分档复算；不含其他费用，不是当前报价。 |
| 原片累计（不删） | 54.75 PB / 年；547.5 PB / 十年 | 推算值；不含 rendition、版本和副本。 |
| 五档输出任务 | 2.5M rendition outputs / 日 | 500K 上传 × 5 档；档数来自图 14-9 示例。 |
| 转码示例并发 | ~12,400 slots | 假设 5 分钟 / 片、每档 1× real-time slot、70% 利用率；非机器台数。 |
| 图片元数据 | 24 PDF pages；28 image placements；28 MD refs | PyMuPDF 元数据与 source MD 计数一致。 |

## 附录 B：U 项 verdict 与未核实边界

| U | verdict | 正文处理 |
|---|---|---|
| U1 | ✅ 题面算术正确 | 只称书中假设。 |
| U2 | ✅ 留存条件下算术正确；真实 retention 未知 | 547.5 PB 写成「不删十年」的情景值。 |
| U3 | ✅ 书图分档重算；⚠️ 当代报价未核 | 不把 2 美分说成当前价格。 |
| U4 | ⚠️ slot 示例可算，物理机数量未核 | 公式 + 假设，不推硬件台数。 |
| U5 | ✅ Netflix Open Connect ISP-localization 有一手官方来源；盈亏线 ⚠️ | 只写它证明一种大规模生产机制，不外推到 YouTube。 |
| U6–U9 | ✅ S3 multipart / signed URL、CloudFront signed URL、RFC 8216 与 MediaConvert 文档已核；具体 DRM license 未核 | 用于区分机制，不保证防盗录。 |
| U10 | ⚠️ Facebook SVE 引用的 PDF 未读取 | 不把它表述成已确认当前 Facebook 生产架构。 |
| U11 | ✅ SQS at-least-once / visibility timeout / DLQ 已核 | 伪代码按可重复消费设计。 |
| U12 | ⚠️ 并行 slot 是明确假设示例 | 实际编码基准要在目标硬件测。 |
| U13–U14 | ✅ RFC 8216 §2–3 原文核对 | RFC 是 Informational；不称为 Standards Track。 |
| U15 | ⚠️ 最佳编码梯度需按设备与质量验证 | 不给无来源的固定 ladder 参数。 |
| U16 | ✅ 单 key 强一致；跨 key / DB / CDN 无事务 | manifest generation 屏障是应用设计。 |
| U17 | ✅ 书的分支顺序未说明 | 只指出「未定义」；不声称实际线上必然发生竞态。 |
| U18 | ✅ S3 versioning / replication / lifecycle 机制已核 | 具体策略未给，按业务决定。 |
| U19 | ⚠️ 整个平台 RPO / RTO 无法从题面推出 | 需要对象、DB、密钥、队列共同恢复演练。 |
| U20 | ✅ 题面统计属于 2020 叙述 | 正文不沿用作当前事实。 |

未核实项：真实观看完成率 / 峰值系数 / 保留期；云厂商今天的实际阶梯价与合同折扣；具体 worker 实例数；Facebook SVE 原论文内容（本任务禁止读取 PDF）；YouTube 内部用的 CDN、对象存储、编码器和 DRM 细节。没有任何 YouTube 私有架构主张进入正文。
