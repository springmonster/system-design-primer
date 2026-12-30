# Q&A-第二章：信封背面的估算

> 配套书：`System Design Interview by Alex Xu` 第二章 BACK-OF-THE-ENVELOPE ESTIMATION（PDF 第 35–41 页，markdown 第 453–549 行）。
> 素材与查证底稿：`Q&A/notes/` 下 4 份查证文件、`Q&A/.scratch/第二章-fragments.md`。

## 怎么读这篇文档

这一章不画架构图，教的是「算账」：每秒多少请求、要多少存储、多久停机一次。但书里的数字有两个毛病：一半来自 2010 年的硬件，一半没讲清从哪来、怎么用。本文把每个问题按「书中在哪 → 问题是什么 → 名词 → 可选方案 → 最佳实践 → 伪代码」展开，并在结尾补上第二遍重读漏掉的方案。和第一章的交叉点是：第一章缺数字、本章缺应用——读完本文，你应该能把本章算出来的 QPS 反推回第一章的架构图，判断「几台机器够用」。

## 一句话结论速查

| 问题 | 最佳实践 | 不建议默认用 |
|---|---|---|
| SLA/SLO/SLI 混为一谈 | 先定 SLI，再定 SLO，要合同后果才包成 SLA；小项目没有合同方就只要 SLO | 把「99.9%」当 SLA 背，不知道后果条款 |
| 延迟数字过时 | 记量级 + 维护活数字表，用 Colin Scott 工具查；物理常量（同机房 500µs、跨洲 150ms）直接背 | 只背 2010 表，seek=10ms 当今日真相 |
| 1024 与 1000 打架 | 估算统一 1000 进制并写清口径，落库用 KiB/MiB/GiB | 全用 1024，跟硬盘、带宽、云账单对不上 |
| 例题漏算带宽和缓存 | 完整流水线：存储+带宽+缓存+机器数；每个数字标口径 | 只算媒体存储就下结论 |
| 峰值系数拍脑袋 2× | 按业务分级 3–5×，事件驱动 10×+，压测校准；说不出依据就明说「假设」 | 一切业务统一 2× |
| 缺方法论骨架 | 九步流水线 + 反推架构；面试讲过程，真实工作按 SRE 预测→压测→N+2 | 只背 4 条 tips |
| 压缩结论没数字 | 文本压 zstd，媒体不重压，短数据批量压；或直接交给 CDN | 一律开 gzip 就完事 |
| 怎么做到 n 个九没讲 | 先算停机损失，再选冗余；错误预算驱动投入；云托管吃 SLA | 背表，不背每个九的架构代价 |

## 名词与缩写速查

| 术语 | 一句话解释 | 参考 |
|---|---|---|
| SLI | 服务某一侧面的量化测量：可用性、延迟、错误率 | [SRE Book](https://landing.google.com/sre/sre-book/chapters/service-level-objectives) |
| SLO | 用 SLI 测量的目标值，如「99.9% 请求 300ms 内完成」 | 同上 |
| SLA | 带后果条款的合同；判据：不达标会怎样，没后果只是 SLO | 同上 |
| 错误预算 | 1 − SLO 目标；用完冻结发布 | 同上 |
| burn rate | 错误预算消耗速度；标准告警 14.4×/1h、6×/6h、1×/3d | [SRE Workbook](https://landing.google.com/sre/workbook/chapters/alerting-on-slos/) |
| nines（几个九） | 可用性俗称：99.9% = 三个九 | 本书 p.38 |
| QPS | 每秒请求数 | 本书 p.39 |
| DAU / MAU | 日活 / 月活用户 | 本书 p.39 |
| 峰值系数 | 峰值 QPS ÷ 均值 QPS | [Curalate 黑五压测](http://engineering.curalate.com/2017/12/21/expected-traffic-load-testing.html) |
| KiB/MiB/GiB/TiB/PiB | 1024 进制单位（IEC 标准） | [NIST 二进制前缀](https://physics.nist.gov/cuu/Units/binary.html) |
| KB/MB/GB/TB/PB | 1000 进制单位（SI），硬盘与云账单口径 | 同上 |
| 延迟量级（2020s） | 内存 ~80–100ns、NVMe 随机读 ~70–110µs、同机房 RTT 数百 µs、跨洲 100ms+ | [Colin Scott 工具](https://colin-scott.github.io/personal_website/research/interactive_latency.html) |
| zstd / lz4 / brotli / gzip | 压缩算法；文本压缩比 2.7–4.5× | [zstd 官方](https://github.com/facebook/zstd/blob/v1.5.7/README.md) |
| Snowflake ID | 64 位唯一 ID = 8 字节 | [Snowflake ID](https://en.wikipedia.org/wiki/Snowflake_ID) |
| UTF-8 | 字符编码：ASCII 1 字节，中文 3 字节 | [MDN](https://developer.mozilla.org/zh-CN/docs/Glossary/UTF-8) |
| egress 费用 | 云出网流量费，AWS 美区约 0.05–0.09 美元/GB | [AWS 定价](https://aws.amazon.com/ec2/pricing/on-demand/) |
| Zipf 定律 / 80-20 | 少量热门数据占大头，缓存估算依据 | 本书 p.40 提及 |

## 图示审查表

| 图/表 | 位置 | 问题 | 影响 |
|---|---|---|---|
| 表 2-1 幂次 | p.35 | 只有 1024 进制列，没有 1000 进制列和 KiB/MiB；「近似值 Thousand/Million」暗示 2^10≈10^3 可混用 | 读者分不清估算该用哪个口径，与例题（1000 进制）自相矛盾 |
| 表 2-2 延迟 | p.36 | 2010 年数字：disk seek 10ms 是机械盘时代；SSD 随机读 16µs、seek 2ms 已在图 2-1 更新，正文没跟上 | 读者会把「读磁盘比读内存慢 10 万倍」当成今天的事实 |
| 图 2-1 可视化 | p.37 | 2020 工具静态截图，丢失交互钻取；2012 年后数值是外推不是实测；对数刻度截图后易误读；图里没标出处 | 读者把外推值当实测，把截图当权威 |
| 表 2-3 nines | p.38 | 数字本身全对（365.25 天/年），但周边文字把 SLA 定义成「uptime 协议」，缺 SLO/SLI/错误预算 | 读者以为背下停机时长就等于懂了可用性 |

![图 2-1：延迟可视化截图（2020）](../markdown/assets/p037-img01.png)

## 问题 1：SLA、SLO、SLI 被混成一个词

**书中在哪**：p.38 可用性数字小节，把 SLA 解释为「服务正常运行时间的协议，通常以九的个数衡量」。

**问题是什么**：这段话缺了两层概念。真实世界是三件事：SLI 是测量值（比如「过去 30 天 99.95% 请求成功」），SLO 是目标（「要达到 99.9%」），SLA 是带后果的合同（「达不到 99.9% 就赔钱」）。书把三件事压缩成「uptime 协议」一个词，读者学完只会背「99.9% 三个九」，不知道 99.9% 到底是什么、给谁看、达不成怎么办。判断方法来自 SRE Book：问一句「不达标会怎样」，没有后果条款的就是 SLO，不是 SLA。大多数人口中的「我们 SLA 是 99.9%」，其实是 SLO。

**名词先看懂**：SLI / SLO / SLA / 错误预算 / burn rate，见名词速查表。

**可选方案**（先按三类框架自查：解决它 / 绕开它 / 消除它）：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 三层模型 SLI→SLO→SLA | 业界通用（主流） | 先定义测量什么（SLI），再定目标（SLO），需要合同才包成 SLA | 要花时间定义 SLI，团队要会用监控系统 | 所有有用户的服务 |
| 错误预算 + burn rate 告警 | 业界通用（主流） | 预算 = 1 − SLO；按 14.4×/1h 等倍率告警，预算用完冻结发布 | 告警要调优，否则误报 | 有持续发布的服务 |
| 直接抄云厂商 4 个九 | 业界通用（特定场景） | 把 AWS EC2 多 AZ 的 99.99% 当自己的目标 | 那是云厂商按自然月结算的赔偿口径，不是你的用户感知目标 | 起步阶段参考 |
| 沿用书里「uptime 协议」说法 | 不推荐 | 只记 nines 和停机时长 | 概念缺要件，面试和设计都说不清 | 不建议 |
| 只 SLO 不要 SLA（消除类） | 业界通用（主流） | 没有外部合同方的小项目，直接不签 SLA，内部只维护 SLO | 对外没有承诺，出故障无赔偿义务 | 内部工具、早期产品 |

**⭐ 最佳实践**：内部一律用 SLI + SLO + 错误预算管理；只有当存在外部合同方、且有赔付条款时才升级成 SLA，且 SLA 承诺值要低于 SLO（留缓冲）。小项目连 SLO 都可以从宽：先保证能测量，再谈目标。

**伪代码（最佳实践：错误预算驱动）**：

```text
SLO_TARGET = 0.999              # 99.9% 可用性目标
budget = 1 - SLO_TARGET         # 错误预算 0.1%

function check_burn_rate(errors, total, window_hours):
    error_ratio = errors / total
    burn = error_ratio / budget  # 相对预算的消耗速度
    if window_hours <= 1 and burn >= 14.4:
        page("错误预算 1 小时内烧掉 2%，立即查")       # 失败路径：快速恶化
    if window_hours <= 6 and burn >= 6:
        alert("6 小时内烧掉 5%，白天处理")
    if window_hours <= 72 and burn >= 1:
        notify("3 天内烧掉 10%，安排排查")
    if burn > 0 and budget_left(burn) <= 0:
        freeze_release()          # 失败路径：预算耗尽，冻结发布
    return "ok"
```

**延伸阅读**：[SRE Book SLO 章节](https://landing.google.com/sre/sre-book/chapters/service-level-objectives)、[AWS 计算 SLA 页](https://aws.amazon.com/compute/sla/)。

## 问题 2：2010 年的延迟数字，书没给今天的值

**书中在哪**：p.36 表 2-2（Jeff Dean 2010）与 p.37 图 2-1（2020 截图）。正文说「有些数字过时了」，但没给新值。

**问题是什么**：表 2-2 里 disk seek 10ms、读 1MB 顺序磁盘 30ms——这是机械盘的数字。书自己的图 2-1（2020）已经把 seek 改成 2ms、加了 SSD 随机读 16µs，但结论「内存比磁盘快得多，别用磁盘 seek」没更新。到 2026 年还要再修一轮：NVMe 随机读约 70–110µs，机械盘 seek 5–16ms，内存 80–100ns 基本冻结了十几年。真正变的是「内存 vs 存储」的差距：从 2010 年的约 10 万倍缩到约 1000 倍。估算时用 10ms 会高估磁盘延迟约 100 倍。图 2-1 还有个隐蔽陷阱：它是 Colin Scott 交互工具的静态截图，工具里 2012 年之后的数值是线性外推、不是实测（GitHub issue 有说明），截图还把对数刻度弄丢了。

**名词先看懂**：L1/L2 缓存、内存、SSD/NVMe、RTT，见名词速查表的「延迟量级」。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 记量级 + 活数字表 | 业界通用（主流） | 只背数量级（ns/µs/ms），精确值维护一张自己的表，每年更新 | 要定期核实来源 | 日常估算 |
| Colin Scott 工具查 | 业界通用（主流） | 需要数字时打开交互页查 | 2012 后是外推值，不能当实测引用 | 面试前复习、写文档 |
| 只记物理常量（消除类） | 业界通用（特定场景） | 只背同机房 RTT 500µs、跨洲 150ms 这两个光速决定的量，硬件数字不背 | 覆盖不了存储类估算 | 画架构、算多机房时 |
| 只背 2010 表 | 不推荐 | 把表 2-2 当永恒事实 | seek=10ms 已错一个量级 | 不建议 |

**⭐ 最佳实践**：记忆层面只记数量级 + 两个物理常量；精确数字放活数字表（内存 ~100ns、NVMe 随机读 ~100µs、同机房 RTT ~500µs、跨洲 ~150ms）。面试引用延迟时先说明年份，被问到「今天呢」能答出 SSD 时代约 100µs 量级。

**伪代码（最佳实践：按组件拆延迟预算）**：

```text
def latency_budget(component):
    table = {                       # 活数字表，2020s 量级
        "cache_hit": 100e-9,        # L2 命中，秒
        "memory": 100e-9,
        "nvme_rand_read": 100e-6,   # 100µs
        "same_dc_rtt": 500e-6,      # 500µs
        "cross_continent": 150e-3,  # 150ms
    }
    if component not in table:
        return unknown(component)   # 失败路径：没记的量，查工具而不是拍脑袋
    return table[component]

def budget_check(request_plan):
    total = sum(latency_budget(c) for c in request_plan)
    if total > 300e-3:              # 目标：用户感知 < 300ms
        warn("延迟预算超支，先砍跨洲往返")
    return total
```

**延伸阅读**：[Jeff Dean LADIS 2009 原始幻灯片](https://cs.cornell.edu/projects/ladis2009/talks/dean-keynote-ladis2009.pdf)、[Colin Scott 交互工具](https://colin-scott.github.io/personal_website/research/interactive_latency.html)、[Zen 4 内存实测](https://chipsandcheese.com/p/amds-zen-4-part-2-memory-subsystem-and-conclusion)。

## 问题 3：1024 和 1000 两套口径，书只讲了一半

**书中在哪**：p.35 表 2-1「幂次表」+ p.39 例题全程用 1000 进制却没声明。

**问题是什么**：表 2-1 只给了 2^10=1024 这一套，第二列写「Thousand / Million」当近似值——这暗示 2^10 和 10^3 可以混着用。然后例题算 55PB 时悄悄全用 1000 进制（54,750TB 直接叫 55PB）。读者会困惑：到底哪套对？答案是两套都在用：内存和操作系统按 1024（所以有 KiB/MiB/GiB 这种 IEC 单位），硬盘厂商、网络带宽、云账单按 1000。书没提 KiB/MiB 的存在，也没说例题的口径。

**名词先看懂**：KiB/MiB/GiB 与 KB/MB/GB 的区别，见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 估算 1000 + 落库 IEC | 业界通用（主流） | 信封估算统一 1000 进制近似，写文档时声明口径；精确存储换算用 KiB/MiB | 两套并存，要养成标口径的习惯 | 日常估算与容量设计 |
| 全用 1024 | 不推荐 | 所有场景按 2 的幂 | 与硬盘容量、带宽（Mbps）、云账单全部对不上 | 不建议 |
| 双列表格 | 过渡方案 | 教学时两列都列 | 实际工程没人查这种表 | 教学、文档 |
| 字节 + 科学计数（消除类） | 业界通用（特定场景） | 估算全程不换算单位，用字节和 10^n 算，最后一步再转 TB | 数字大，心算难 | 表格/计算器辅助时 |

**⭐ 最佳实践**：估算一律用 1000 进制并写清「按 1TB=10^12 字节估算」；涉及操作系统、数据库页大小、内存分配等场景才切 KiB/MiB。写任何存储数字都标单位来源——这比纠结哪套对更重要。

**伪代码（最佳实践：存储估算，双口径输出）**：

```text
def storage_estimate(bytes_per_item, items_per_day, years):
    if bytes_per_item <= 0 or items_per_day < 0:
        raise "假设非法，检查输入"        # 失败路径
    daily = bytes_per_item * items_per_day
    total = daily * 365 * years
    tb  = total / 1e12                     # 1000 进制，对齐云账单
    tib = total / 2**40                    # 1024 进制，对齐 OS 显示
    return {"total_bytes": total, "tb": round(tb, 1),
            "tib": round(tib, 1), "base": "声明口径"}
```

**延伸阅读**：[NIST 二进制前缀](https://physics.nist.gov/cuu/Units/binary.html)。

## 问题 4：Twitter 例题漏算了带宽和缓存，还有两处笔误

**书中在哪**：p.39–40 Twitter 例题。

**问题是什么**：书算出了 QPS 3500、媒体存储 30TB/天、5 年 55PB，数学全对（3472≈3500、30TB×365×5=54,750TB≈55PB）。但漏了三块：文本存储、带宽、缓存。补上：文本 300M 条/天 × 约 100 字节 ≈ 30GB/天，5 年约 55TB——比媒体小三个数量级，几乎免费，但书连提都没提；带宽 30TB/天 ≈ 2.8Gbps 均值、峰值 5.6Gbps——这是买网卡和限流的依据；缓存容量和命中率——第一章架构图里那台缓存多大，全章没给公式。两处笔误：tweet_id 写「64 bytes」，Snowflake 是 64 bit = 8 字节，差了 8 倍；「text 140 bytes」混淆了字符和字节——140 是字符上限（2017 年后英文 280），UTF-8 下一个中文字 3 字节，实际平均推文只有 33–34 字符，按 140 字节估偏大了约 40%。

**名词先看懂**：Snowflake ID、UTF-8、egress 费用，见名词速查表。

**图示审查**：本章无架构图；此处用第一章图 1-14 对照——例题算出的 QPS 该落在几台机器上，书没回填。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 完整流水线重算 | 业界通用（主流） | 假设→QPS→峰值→存储→带宽→缓存→机器数，一遍算完 | 步骤多，但每步就一个乘除法 | 所有容量估算 |
| 每个数字标口径 | 业界通用（主流） | 写出「按 1000 进制」「假设人均 2 条」这类注脚 | 多写几行字 | 文档、评审 |
| 只算媒体 | 不推荐 | 按书只算最大头 | 漏带宽→架构没有网卡和限流预算 | 不建议 |
| 计算器/模板（消除类） | 业界通用（特定场景） | 用现成表格填假设，公式固定 | 模板要维护 | 团队内部反复估算 |

**⭐ 最佳实践**：按完整流水线重算，每个数字带口径注脚。本章补算结论：媒体 30TB/天（2.8Gbps 均值、5.6Gbps 峰值）、文本 ~30GB/天可忽略、缓存按 80-20 加 Zipf 估算、机器数用第一章锚点反推。

**伪代码（最佳实践：完整流水线）**：

```text
def full_estimate(users, dau_ratio, req_per_user, media_ratio, media_size, years):
    if dau_ratio <= 0 or req_per_user <= 0:
        raise "假设必须大于 0"            # 失败路径
    dau = users * dau_ratio
    daily_requests = dau * req_per_user
    qps = daily_requests / 86400
    peak_qps = qps * 2                   # 面试可用 2×；真实场景见问题 5
    daily_media = daily_requests * media_ratio * media_size
    bandwidth = daily_media * 8 / 86400  # 字节转比特
    storage_5y = daily_media * 365 * years / 1e12
    cache_gb = daily_media * 0.2 * 0.05  # 80-20：只缓存热门 20% 的 5%
    machines = peak_qps / per_machine_qps(1000)
    return {qps, peak_qps, bandwidth_gbps, storage_tb, cache_gb, machines}
```

**延伸阅读**：[highscalability：Jeff Dean 的信封计算](http://highscalability.com/blog/2011/1/26/google-pro-tip-use-back-of-the-envelope-calculations-to-choo.html)、本书配套仓库 README 的估算节（本仓库 `../README.md`）。

## 问题 5：峰值系数统一拍成 2×，没有依据

**书中在哪**：p.39「Peak QPS = 2 × QPS」，且全书 4 个例题都用 2×。

**问题是什么**：2× 在书里是拍脑袋的。真实世界普通在线服务峰值是均值 3–5×，某些服务日内波动能到 15×；事件驱动的业务黑五当天比平时高 10×（Curalate 官方压测博客）；Prime Day 2016 移动分析单个服务 +1661%（约 17×）。秒杀场景业内常说 20×+，但没有任何一手来源能证实这个数。统一 2× 的后果是容量只按两倍均值建，事件型业务在真峰值面前缺一半以上的机器。面试里 2× 可以接受，但必须补一句「2 是假设，依据是××」——Jeff Dean 的原则是过程比结果重要。

**名词先看懂**：峰值系数、DAU/MAU、QPS，见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 按业务分级拍系数 | 业界通用（主流） | 普通业务 3–5×；事件驱动 10×；秒杀类 20×+ 且必须压测 | 分级界限主观，要记录依据 | 容量规划 |
| 压测校准 | 业界通用（主流） | 用真实流量或压测找出峰值/均值比 | 压测成本和环境要接近生产 | 已有流量的服务 |
| 统一 2× | 过渡方案 | 面试速算用，声明是假设 | 真实容量会不足 | 面试、毛估 |
| 挡掉峰值（绕开类） | 业界通用（特定场景） | 限流+排队+降级，容量按可服务量设计，超出的请求拒绝或排队 | 用户看到限流/排队体验 | 抢购、秒杀、不需要扛峰值的场景 |

**⭐ 最佳实践**：有历史数据的按实测峰值系数；没有的按业务类型分级，并写清假设来源。挡峰值只适合「排不上队也无妨」的业务；支付、即时通讯这类必须扛峰值的场景要按分级系数建容量。

**伪代码（最佳实践：分级 + 压测校准）**：

```text
def choose_peak_ratio(business_type, history):
    if history:                          # 有实测数据，用数据说话
        return max(history["peak_qps"] / history["avg_qps"], 2)
    ratios = {"normal": 4, "event": 10, "seckill": 20}
    if business_type not in ratios:
        return conservative(3)           # 失败路径：类型未知，取保守值并标注
    if business_type == "seckill":
        return load_test_or(ratios["seckill"])  # 秒杀必须先压测
    return ratios[business_type]
```

**延伸阅读**：[Curalate 黑五压测](http://engineering.curalate.com/2017/12/21/expected-traffic-load-testing.html)、[AWS Prime Day 2016](https://aws.amazon.com/blogs/aws/how-aws-powered-amazons-biggest-day-ever/)。

## 问题 6：只有 4 条 tips，缺方法论骨架，也不教反推架构

**书中在哪**：p.40–41 Tips 节（四舍五入、写假设、标单位、练习）。

**问题是什么**：tips 是对的，但不是方法。读者学完不知道从哪下手、算完不知道干什么用。更关键的缺口：第一章画了 23 张架构图没给数字，本章算完数字却从不回填架构——「算出 3500 QPS 之后呢？几台 Web？要不要分库？」书没教。真实工作还有另一套：Google SRE 的流程是预测→负载测试→N+2 冗余→持续验证，不是算完就交差。

**名词先看懂**：QPS、DAU、峰值系数，见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 九步流水线 + 反推架构 | 业界通用（主流） | 假设→DAU→QPS→峰值→存储→带宽→缓存→机器数→反推架构 | 每步要写假设 | 面试与日常设计 |
| 结果回填第一章锚点 | 业界通用（主流） | 用第一章的容量锚点（nginx 14.5 万 RPS 静态极限、Redis 18 万 SET/s）把 QPS 换成机器数 | 锚点是静态极限，动态业务要打折 | 架构判断题 |
| 面试过程论 | 业界通用（主流） | Jeff Dean 原则：面试看过程和数量级，不看精确值 | 要有口算练习 | 面试 |
| 真实工作 SRE 版 | 业界通用（主流） | 预测→负载测试→N+2→持续验证，假设可追溯 | 周期长，要工具 | 生产容量 |
| 只背 tips | 不推荐 | 4 条背下来 | 不成体系，拿到题不会做 | 不建议 |

**⭐ 最佳实践**：面试用九步流水线，全程大声说出假设和口径；真实工作按 SRE 版闭环，估算值必须能追溯到假设来源。最后一步永远是把数字反推回架构：比如 115 QPS 均值（第一章百万日活例子）→ 峰值 500 QPS → 2–4 台 Web + 1 台 DB + 1 台 Redis 就够，第一章那 23 张图立刻有了判断力。

**伪代码（最佳实践：九步流水线 + 反推）**：

```text
def estimate_pipeline(assumptions):
    validate(assumptions)                 # 失败路径：假设缺失直接报错
    dau = assumptions.users * assumptions.dau_ratio
    qps = dau * assumptions.req_per_user / 86400
    peak = qps * choose_peak_ratio(assumptions.business, None)
    storage = ...      # 见问题 4
    bandwidth = ...    # 30TB/天 ≈ 2.8Gbps 这类换算
    cache = ...        # 80-20 + Zipf
    machines = peak / capacity_per_machine  # 动态业务按锚点 3 折起
    arch = reverse_to_architecture(machines, storage, bandwidth)
    # 反推：machines>4 → 加 LB；storage>单机 → 分片；带宽>网卡 → 限流/CDN
    return arch, trace(assumptions)       # 每个数字带假设来源
```

**延伸阅读**：[highscalability Jeff Dean pro-tip](http://highscalability.com/blog/2011/1/26/google-pro-tip-use-back-of-the-envelope-calculations-to-choo.html)、[SRE Book：容量规划](https://landing.google.com/sre/sre-book/chapters/embracing-risk/)。

## 问题 7：「简单压缩很快」——结论对，但没数字

**书中在哪**：p.37 结论「Simple compression algorithms are fast」。

**问题是什么**：结论正确但没法用。实测（Silesia 语料、zstd 官方表）：lz4 压缩比 2.1×、吞吐 700MB/s；zstd 级别 1 压缩比 2.9×、510MB/s；gzip 2.7×、95MB/s；brotli 2.7×、395MB/s。生产上 Cloudflare 测文本日志 zstd 压缩比 4.5×、gzip 3.6×。三个容易被忽略的点：短数据单条压缩无效（Twitter 140 字符压了等于没压，要批量）；媒体（图片/视频）出厂就压缩过，再压浪费 CPU；「快」是相对的——gzip 95MB/s 在万兆网卡面前反而是瓶颈。

**名词先看懂**：zstd/lz4/brotli/gzip，见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 按数据形态决策 | 业界通用（主流） | 文本类压 zstd；媒体类不重压；短数据批量压 | 要判断数据形态 | 日志、API 响应、存储 |
| 看瓶颈再决定 | 业界通用（主流） | 压缩省带宽 vs 耗 CPU，算清楚再选 | 要测 CPU 利用率 | 吞吐敏感服务 |
| 一律开 gzip | 过渡方案 | 默认配置不调 | 吞吐比 zstd 慢 5 倍 | 起步阶段 |
| 交给 CDN/HTTP（消除类） | 业界通用（主流） | CDN 边缘压缩 + HTTP 内容协商，应用层不管 | 依赖 CDN 能力 | 静态内容、对外 API |

**⭐ 最佳实践**：文本类（日志、JSON、HTML）用 zstd——压缩比和 gzip 相当甚至更高、速度是 5 倍；媒体类不重压；短数据（单条推文）批量后再压或干脆不压。有 CDN 的静态内容直接交给边缘压缩。

**伪代码（最佳实践：按形态选算法）**：

```text
def choose_compression(payload_type, bottleneck):
    if payload_type == "media":
        return "不重压，已出厂压缩"         # 消除类
    if payload_type == "short_text":
        return "批量后压，单条不压"         # 失败路径：单条压了也白压
    if bottleneck == "cpu":
        return "zstd 或 lz4"                # CPU 余量少，选快算法
    if bottleneck == "bandwidth":
        return "zstd 高压缩级别或 brotli"   # 带宽贵，换压缩比
    return "zstd -1"                        # 默认：比 gzip 快 5 倍
```

**延伸阅读**：[zstd 官方 README](https://github.com/facebook/zstd/blob/v1.5.7/README.md)、[Cloudflare brotli 实验](https://blog.cloudflare.com/results-experimenting-brotli/)、[Cloudflare zstd 生产数据](https://blog.cloudflare.com/squeezing-the-firehose/)。

## 问题 8：nines 表全对，但「怎么做到」一句没讲

**书中在哪**：p.38 表 2-3（99% 到 99.9999% 的停机时长，经核实全部正确，按 365.25 天/年）。

**问题是什么**：表只告诉你「三个九每年停 8.77 小时」，不告诉你三个九要什么架构、四个九要多花多少钱。缺失的映射：99.9% 一台机器 + 备份就行；99.99% 要跨可用区冗余（云厂商三巨头单实例 SLA 只有 99.5%–99.9%，跨 AZ 才给 99.99%）；99.999% 要异地多活 + 自动故障转移。还有个反差数据：阿里云/腾讯云单实例敢给 99.975%，比三巨头单实例高——口径是「赔偿阈值」不是真实故障率。不知道这个映射，读者会犯「单机跑着还吹自己 4 个九」的错。

**名词先看懂**：nines、错误预算、SLA，见名词速查表。

**可选方案**：

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| nines→冗余映射表 | 业界通用（主流） | 每个九对应一层架构：单机→多 AZ→多地域 | 映射随云厂商能力变化 | 架构选型 |
| 云托管吃 SLA | 业界通用（主流） | 用托管服务跨 AZ，SLA 由云厂商承担 | 费用高，绑定厂商 | 中小团队 |
| 错误预算驱动投入 | 业界通用（主流） | 达不到预算再买冗余，达标就停 | 要真实监控数据 | 持续运营 |
| 只背表 | 不推荐 | 记停机时长数字 | 没有架构含义 | 不建议 |
| 可用性折成钱（消除类） | 业界通用（主流） | 停机一小时损失 < 冗余成本时，不追九 | 业务损失数字难估 | 决策「要几个九」的第一步 |

**⭐ 最佳实践**：先算钱——停机一小时损失多少，再对照冗余成本选九。99.9% 是绝大多数互联网业务的理性起点；99.99% 及以上用云托管跨 AZ 换，别自建。追九靠错误预算驱动，不靠拍脑袋。

**伪代码（最佳实践：先钱后九）**：

```text
def availability_plan(revenue_per_hour, tiers):
    # tiers: {nines: 年停机小时, 成本/年}
    best = None
    for nines, tier in tiers.items():
        downtime_hours = downtime(nines)          # 365.25 天换算
        loss = downtime_hours * revenue_per_hour
        if loss >= tier["cost"] or best is None:
            best = {"nines": nines, "loss": loss, "cost": tier["cost"]}
    if best is None:
        return "先按 99.9% 起步，攒数据再调"      # 失败路径：无数据不拍板
    return best
```

**延伸阅读**：[AWS 计算 SLA](https://aws.amazon.com/compute/sla/)、[GCP 计算 SLA](https://cloud.google.com/compute/sla)、[Azure VM SLA](https://azure.microsoft.com/en-us/support/legal/sla/virtual-machines/)。

## 第二遍重读：漏掉的方案和我还没想透的问题

### 每题还漏了什么

| 问题 | 第一版漏掉的方案 | 一句话说明 | 我的评估 |
|---|---|---|---|
| 1 SLA/SLO | 只 SLO 不要 SLA（消除类） | 没有合同方就不签 SLA，问题直接不存在 | 已补进方案表 |
| 2 延迟数字 | 只记物理常量（消除类） | 光速决定的量不会过时，硬件数字不背 | 已补进方案表 |
| 3 口径 | 科学计数不换算（消除类） | 估算全程用字节，不碰 TB/PB 换算 | 已补进方案表 |
| 4 例题 | 现成计算器模板（消除类） | 公式固定，只填假设 | 已补进方案表 |
| 5 峰值 | 限流排队挡峰值（绕开类） | 容量按可服务量设计，峰值请求排队 | 已补进方案表 |
| 6 方法论 | 真实工作 SRE 版 | 预测→压测→N+2→持续验证 | 已补进方案表 |
| 7 压缩 | 交给 CDN/HTTP 协商（消除类） | 应用层完全不管压缩 | 已补进方案表 |
| 8 nines | 可用性折成钱（消除类） | 停机损失小于冗余成本就不追九 | 已补进方案表 |

### 我自己还没完全想透的问题

1. **云厂商 SLA 口径差异**：三巨头单实例只给 99.5%–99.9%，阿里云/腾讯云单实例敢给 99.975%。是真实故障率差异，还是赔偿口径不同（把免责条款算进去了）？我没找到官方解释。
2. **「必须扛峰值」和「可排队挡峰值」的判据**：支付、即时通讯必须扛；秒杀可以挡。中间地带（普通电商大促）的通用判据是什么，我没有结论。
3. **假设误差怎么传导**：估算里假设错 2×，最终机器数错多少？有没有简单的敏感性分析方法，能把「哪个假设最关键」标出来。
4. **缓存命中率对容量的量化影响**：95% 和 99% 命中率分别意味着缓存多大、DB 扛多少 QPS，业界没有权威数字，只有经验值。
5. **活数字表谁来维护**：Colin Scott 工具 2012 年后是外推值，业界似乎没有 2026 年统一维护的权威延迟表。我的活数字表只能自己攒。
6. **「一台机器扛多少」的动态折算**：第一章锚点是 nginx 静态极限 14.5 万 RPS，真实业务代码 CPU 密集时差多少倍，没有通用系数——只能靠压测。

### 这次教训

估算类章节和架构类章节的坑不一样：架构章的坑是「组件挂了会怎样」，估算章的坑是「数字从哪来、给谁看」。写本章时先问三类框架（解决/绕开/消除）比第一章更管用——8 个问题里 5 个的最佳答案来自「消除类」或「绕开类」。这条已写进输出要求。

## 附录 A：估算落地顺序

1. 先定口径：1000 进制、假设清单、单位标注。
2. 再算主线：DAU→QPS→峰值→存储→带宽。
3. 然后补漏：缓存容量、压缩选择、机器数反推架构。
4. 最后校准：有流量后压测修正峰值系数，用错误预算驱动容量投入。

## 附录 B：引用与核实说明

- 书中原文：`../markdown/System Design Interview by Alex Xu.md`，第二章在第 453–549 行。
- 查证底稿：`Q&A/notes/` 下 4 份文件（延迟数字、可用性、例题与单位、方法论）。
- 本书表 2-3 的 8 个停机数字全部核实正确（365.25 天/年口径）。
- 未核实/需注意：Colin Scott 工具 2012 年后为外推值；「秒杀 20×」无一手来源；sre.google 本机访问受限，改用 landing.google.com 镜像；缓存命中率典型值无权威来源；阿里/亚马逊峰值比无官方数字；AWS egress 价格随日期变动（本次按 2026-12 查询）。
- 图示审查：本模型无法直接查看图片，图 2-1 等 4 张图用 OCR（tesseract）提取文字后审查，请以 OCR 结果为准自行复核。
