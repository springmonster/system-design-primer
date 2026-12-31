# Q&A-第八章：设计短链服务

> 配套书：`System Design Interview by Alex Xu` 第八章 DESIGN A URL SHORTENER（PDF 第 119–131 页，pdftotext 分页符核实：p.118 是第七章末页、p.119 是第八章首页、p.131 是参考文献页、p.132 是第九章首页；markdown 第 1905–2140 行）。
> 素材与查证底稿：`Q&A/notes/第八章-查证-原始来源.md`、`Q&A/notes/第八章-查证-生产实现.md`、`Q&A/.scratch/第八章-fragments.md`、`Q&A/notes/第八章-术语沉淀.md`。
> 链接检查日期：2026-12-31（正文链接 curl 全部 200，并抓到正文原话；本机不可达的列在附录 B）。GitHub 来源抓到的原文件副本存放在 `Q&A/notes/sources/第八章/`（shlink 走 GitHub contents API 的 base64 通道，因 raw 在 develop 分支上超时）。
> 章节类型：整机类（第 8–15 章）+ 算法类 + 含估算小节。按输出要求 §10 / §11 / §14 追加，并按 §9 第 7 条交付「60 分钟口述脚本」。

## 怎么读这篇文档

这是全书第一个「整机类」章节：书用第三章的四步框架把一个完整系统走了一遍——澄清、估算、高层图、深潜、收尾。它的结构值得学，内容却有三处硬伤和一整类空白。硬伤一：**书的存储估算多乘了一次 10 年**（p.120：3650 亿条已经含 10 年，再乘「10 年」得 365 TB，实际 36.5 TB）。硬伤二：**书自己的图打脸自己的正文**——p.122 说「301 会被浏览器缓存，后续请求不再发到短链服务」，而 p.121 贴的 tinyurl 真实截图里写着 `cache-control: max-age=0, no-cache, private`；2026-12-31 实测 tinyurl 更是 `no-store`，而且站点在 Cloudflare 后面。硬伤三：**两章没对齐**——本章说短码 7 位、ID 用第七章的分布式发号器，可 Snowflake 级别的 ID 转 base62 要 11 位；书的示例 ID 2009215674938 既不是 Snowflake（按 Twitter 纪元解码只到上线后 8 分钟），也不是一个自增计数器能到的数（比 10 年总量还大 5 倍）。空白是五个全书性缺失主题在本章都有特有形态：安全 = 短链是钓鱼跳板 + 顺序短码可枚举（表 8-3 自己提了没解）；韧性 = 发号器挂了写路径怎么办；选型 = 关系库 vs KV 库、按什么分片；备份 = 映射表是印在海报和二维码里的真相，丢了无法再生；序列化边界 = BIGINT 过 JSON、大小写敏感的短码、长 URL 截断。本文 12 个问题按固定结构展开，12 张图用目视原图 + tesseract 交叉审查（图 8-1 的 `no-cache, private` 放大 3 倍后置信度 93 / 96），所有数字用 Python 独立复算。读完你应该能回答：301 和 302 到底选哪个、短码用哈希还是发号器还是随机数、7 位够不够、碰撞和幂等怎么一次做对、读路径缺哪几条路、以及 60 分钟里怎么讲。

## 一句话结论速查

| # | 书中遗留问题 | ⭐ 最佳实践 | 不建议默认用 |
|---|---|---|---|
| 1 | 301 vs 302「各有优劣」后没选；图 8-1 自证 301 也能不缓存 | 状态码管语义（301 永久 / 302 临时）、`Cache-Control` 管缓存；要统计就 `301 + no-store`，要省负载就 `301 + max-age=N`；边缘做黑名单 | 用「302 才能统计」做理由 |
| 2 | 哈希 vs 发号器没给默认；表 8-3 说「碰撞不可能」；顺序短码「安全问题」没解 | 默认：随机短码（CSPRNG + base62/36）或计数器 + 加扰；哈希截断只在「同链必须同码」时用；n 由 62^n ≥ 总量 × 10 定 | CRC32 / 哈希截断当默认；裸自增当短码 |
| 3 | 图 8-5 把「已存在」等同「碰撞」；无重试上限；先查后插竞态；图 8-7 存库后不返回 | 唯一键 + `INSERT … ON CONFLICT DO NOTHING RETURNING` 一条语句；有界重试 3 次；布隆过滤器先算内存（3650 亿条 ≈ 437 GB） | 先 SELECT 再 INSERT；无上限循环 |
| 4 | 存储多乘 10 年（365 TB → 36.5 TB）；7 位的含义混了顺序与随机；大小写没提 | n = ⌈log₆₂(总量 × 10)⌉；随机短码按负载率 α 算重试率；存储按行大小 + 索引 + 副本算；字母表按场景选 62 / 36 / 32 | 按均值 100 字节定列长度 |
| 5 | 「longURL in DB?」没索引、没规范化；共享短码的隐私没提；3 列表撑不起真实功能 | 长链哈希列 + 唯一索引 + RFC 3986 规范化；是否共享由产品决定（shlink 做成 `findIfExists` 开关）；表加 `expires_at` / `user_id` / `is_custom` | 按原始字符串全表扫描查重 |
| 6 | 图 8-8 只有命中路径；404 / 410、回填、热点、副本延迟都没画 | cache-aside 回填 + 负缓存（TTL 60 s，创建时删）+ singleflight + 写后短时间读主；DB 超时 503 | 不存在的短码每次都打到数据库 |
| 7 | 安全只有一句 rate limiter；开放重定向、scheme、鉴权、真实 IP 都没提 | scheme 白名单 + 恶意 URL 黑名单 + 登录创建 + 按 API key 限流 + 边缘头只在可信层校验 | 任意匿名 POST 创建短链 |
| 8 | 发号器 / 缓存 / DB 任一挂掉的路径没画 | 发号器 = 随机数（无状态）或本地库；缓存挂直落 DB；DB 超时有界重试后 503；写失败烧号可接受 | 发号器故障时退回本地自增 |
| 9 | 「存关系数据库」没理由；「分片」没说按什么分 | 不更新、只按主键读的 KV 负载可用 KV 库；要唯一约束 / 事务就关系库；分片键 = 短码，幂等表按长链哈希分片 | 按长链分片后跳转要全分片扫 |
| 10 | 可用 / 一致 / 可靠一句「见第一章」 | 半同步复制 + binlog PITR；恢复后计数器对齐 MAX(id)；缓存与布隆过滤器可重建 | 只靠每日全量备份 |
| 11 | id 列 BIGINT、短码大小写、长 URL 长度三个边界没提 | id 序列化为字符串（RFC 8259 §6）；短码字母表明确是否区分大小写；长链 `TEXT` + 上限 2 MB–8 KB 之间取值 | `VARCHAR(255)` 存长链；JSON 数字传 id |
| 12 | `GET api/v1/shortUrl` 不是真实接口；返回值、状态码、错误格式没说 | `POST` → 201 + JSON body；`GET /{code}` → 301/302 + `Location`，不存在 404、过期 410；错误用 RFC 9457 | 返回裸字符串；用 200 包错误 |

## 名词与缩写速查

| 术语 | 一句话解释 | 参考 |
|---|---|---|
| 301 / 308 永久重定向、302 / 307 临时重定向 | 告诉浏览器「地址搬了」；307 / 308 是「不许把 POST 改 GET」的版本 | [RFC 9110 §15.4](https://www.rfc-editor.org/rfc/rfc9110.txt) |
| 启发式可缓存（heuristically cacheable） | 没写 `Cache-Control` 时缓存可以「猜」新鲜期；清单含 301 / 404 / 410，不含 302 / 307 | [RFC 9110 §15.1](https://www.rfc-editor.org/rfc/rfc9110.txt) / [RFC 9111 §4.2.2](https://www.rfc-editor.org/rfc/rfc9111.txt) |
| `Cache-Control: no-cache` vs `no-store` | no-cache = 可存但每次用前要问源站；no-store = 根本不许存 | [RFC 9111 §5.2.2](https://www.rfc-editor.org/rfc/rfc9111.txt) |
| 410 Gone | 「曾经有、故意没了、不会再有」；限时短链到期用它 | [RFC 9110 §15.5.11](https://www.rfc-editor.org/rfc/rfc9110.txt) |
| base62 / base36 | 用 62 个（含大写）或 36 个（全小写）字符表示整数；YOURLS 默认 36 | [YOURLS config-sample.php](https://raw.githubusercontent.com/YOURLS/YOURLS/master/user/config-sample.php) |
| 短码（short code / slug / keyword） | `tinyurl.com/` 后面那段；书叫 hashValue，shlink 叫 short code，YOURLS 叫 keyword | [shlink ShortUrl.php](https://raw.githubusercontent.com/shlinkio/shlink/develop/module/Core/src/ShortUrl/Entity/ShortUrl.php) |
| 哈希截断 | 把哈希砍到前 n 位当短码；CRC32 只有 32 位，7 个 hex 字符只有 2.7 亿 | [RFC 1952 §2.3.1](https://www.rfc-editor.org/rfc/rfc1952.txt) / [RFC 1321](https://www.rfc-editor.org/rfc/rfc1321.txt) |
| NanoID | CSPRNG 从指定字母表随机取 n 个字符；shlink 用它生成短码，默认 5 位 | [shlink functions.php](https://raw.githubusercontent.com/shlinkio/shlink/develop/module/Core/functions/functions.php) |
| 加扰计数器（Sqids / Hashids） | 顺序号经可逆洗牌后对外：唯一且不可枚举；黑名单变化会让同输入多输出 | [Sqids README](https://raw.githubusercontent.com/sqids/sqids/main/README.md) |
| 原子插入 | `INSERT … ON CONFLICT DO NOTHING … RETURNING` 一条语句完成「查 + 插」 | [PostgreSQL INSERT](https://www.postgresql.org/docs/current/sql-insert.html) / [MariaDB INSERT IGNORE](https://mariadb.com/kb/en/insert-ignore/) |
| 负缓存（negative caching） | 「这个 key 不存在」也缓存一小会儿，防穿透 | [OWASP API4](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) |
| 写后读（read-your-writes） | 刚写完立刻读却落到没同步的副本上 → 404 | 见问题 6 |
| URL 规范化 | host 转小写、去默认端口、去 `..` 段、百分号编码归一；路径大小写敏感 | [RFC 3986 §6.2](https://www.rfc-editor.org/rfc/rfc3986.txt) |
| 未校验重定向（开放重定向） | 把用户给的 URL 原样当跳转目标，域名就成了钓鱼跳板 | [OWASP Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html) |
| `CF-Connecting-IP` / `X-Forwarded-For` / `Forwarded` | 经 CDN / LB 后真实 IP 所在的头，客户端可伪造、只能信受信代理那层 | [Cloudflare 请求头](https://developers.cloudflare.com/fundamentals/reference/http-headers/) / [RFC 7239](https://www.rfc-editor.org/rfc/rfc7239.txt) |
| `cf-cache-status` | Cloudflare 边缘缓存状态：HIT / MISS / BYPASS / DYNAMIC… | [Cloudflare cache-responses](https://developers.cloudflare.com/cache/concepts/cache-responses/) |
| Problem Details（RFC 9457） | API 错误的标准 JSON 格式 `application/problem+json` | [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.txt) |
| Cuckoo filter | 能删除的布隆过滤器替代，低误判率下更省空间 | [cuckoofilter README](https://raw.githubusercontent.com/efficient/cuckoofilter/master/README.md) |
| Crockford Base32 | 去掉 I / L / O / U 的大小写不敏感 32 字符字母表 | [crockford.com/base32](https://crockford.com/base32.html) |
| Chromium `kMaxURLChars` | 浏览器可接受 2 MB 的 URL | [url_constants.h](https://raw.githubusercontent.com/chromium/chromium/main/url/url_constants.h) |
| Bloom filter / 生日界 / Snowflake / 可枚举 ID / MAX_SAFE_INTEGER / singleflight / RPO | 前章已收录，见第六、七、一章条目 | — |

## 图示审查表

| 图号 | 页 | 图里有什么 | 问题 / 影响 | 判定 |
|---|---|---|---|---|
| 图 8-1 | 121 | tinyurl 真实 DevTools 截图：`GET tinyurl.com/qtj5opu` → 301，`cache-control: max-age=0, no-cache, private`，`cf-cache-status: DYNAMIC`，Remote Address `2606:4700:10::6814:391e` | **与 p.122 正文矛盾**：正文说 301 会被浏览器缓存、后续请求不回源，截图却明写 no-cache / private，边缘 DYNAMIC（不缓存）。IPv6 段 `2606:4700::/32` 在 Cloudflare 官方列表里 → 真实 tinyurl 在 Cloudflare 后面，图 8-8 没有这个框。`no-cache, private` 放大 3 倍 OCR 置信 93 / 96，已放大字形确认 | 图文矛盾，进问题 1 / 6 |
| 图 8-2 | 122 | 时序图：Client → tinyurl server → 301 + location → Amazon server | 只画正常路径：短码不存在回什么没画；没有 LB / 缓存 / DB，粒度与图 8-8 不一致 | 正常路径图，进问题 6 |
| 图 8-3 | 123 | `longURL → fx(hash) → tinyurl.com/qtj5opu` | 把「短码由长链决定」画成纯函数；后文选的发号器方案里短码与长链无关——**图 8-3 的模型只在哈希方案下成立**，换方案后没回头改图 | 图与后文不一致，进问题 2 |
| 图 8-4 | 124（200 ppi 补图） | `url Table`：`PK id (auto increment)`、`shortURL`、`longURL` | ① `auto increment` 与 p.128「用第七章分布式发号器」矛盾；② **没有 `longURL` 索引**，图 8-7 步骤 2 却要按长链查；③ 没有 `shortURL` 唯一约束；④ 没有 `created_at` / `expires_at` / `user_id`；⑤ 长链没长度定义 | 图文矛盾 + 缺索引，进问题 5 / 11 |
| 表 8-1 | 125 | 62 的 1–7 次幂 | Python 复算 7 行全部一致 ✓。审查点在正文：3.5 万亿对顺序计数器是「容量」、对随机短码是「生日界」（√ ≈ 188 万条就 50% 撞过，1160/s 下 1.1 天） | 数字正确、含义混用，进问题 4 |
| 表 8-2 | 125（202 ppi 补图） | CRC32 / MD5 / SHA-1 对同一 URL 的十六进制输出 | Python 复算三个值一致 ✓。但列名是「Hexadecimal」，p.126「first 7 characters」没说单位：7 个 hex = 2.7 亿、7 个 base62 = 3.5 万亿；**CRC32 只有 32 位 < 3650 亿**，不该列为候选 | 单位缺失 + 候选错误，进问题 2 |
| 图 8-5 | 126 | 哈希 → `exist in DB?` → yes → `longURL + predefined string` 回环；no → `save to DB` → end | ① 「已存在 → 碰撞」把幂等命中误判为碰撞，重复提交会生成第二条短链；② 无重试上限；③ `save to DB` 无失败路径（并发先查后插竞态）；④ 没画返回 shortURL；⑤ 布隆过滤器只在正文 | 流程错误，进问题 3 |
| 图 8-6 | 127 | 竖式除法 11157 → [2, T, X] | 复算一致 ✓（OCR 把 X 读成 xX，目视为 X）。markdown 把下标丢成 `1115710` / `622`——排版坑。没画「不足 7 位怎么补」 | 正确；排版坑记写作注意 |
| 表 8-3 | 127（204 ppi 补图） | 两方案四行对照 | 「Collision is impossible because ID is unique」过度声明（碰撞推给了发号器）；「security concern」提了没解；缺「同链重复提交」「自定义别名」「过期」三行 | 逐行核因果，进问题 2 |
| 图 8-7 | 128（203 ppi 补图） | 1 输入 → 2 `longURL in DB?` → yes 3 返回 / no → 4 生成 ID → 5 转 base62 → 6 存库 | ① 步骤 6 后**没有返回**；② 步骤 2 要长链索引（图 8-4 没有）；③ ID 来源没画；④ 存库无失败路径；⑤ 示例 ID 2009215674938 既非自增也非 Snowflake | 流程缺口，进问题 3 / 5 / 8 |
| 表 8-4 | 128 | `2009215674938 / zn9edcu / Systems_design` | base62 复算一致 ✓。ID < 2^53 但 Snowflake 级 ID > 2^53，JSON 会失真 | 正确；边界进问题 11 |
| 图 8-8 | 129 | User → LB → Web servers（3 台虚线框）→ Cache / Database → ⑤ Return long URL | ① 没有缓存 miss → DB → 回填；② 没有 404 / 410；③ 没有热点 / 负缓存；④ 没有副本延迟；⑤ 依赖挂掉没画；⑥ **与图 8-1 矛盾**（真实站在 Cloudflare 后）；⑦「Return long URL」措辞不准（是 301 + Location）；⑧ 单 LB 是面试草图惯例，可口头放过 | 缺路径，进问题 6 / 8 |

本章无相邻同尺寸图（p125 / p127 / p128 各两张尺寸都不同），未做 pdfimages 差分；表 8-1 OCR psm 6 因表格线读不出，以目视 + Python 复算为准。需人工复核的图：**无**（图 8-1 的关键头已放大确认）。

## 问题 1：301 还是 302——书没选，而且书自己的截图已经否定了它的理由

**书中在哪**：p.122「301 redirect vs 302 redirect」段；图 8-1（p.121）、图 8-2（p.122）。

**问题是什么**：书说 301 是「永久」、浏览器会缓存、后续请求不再发到短链服务，所以省负载；302 是「临时」，每次都回源，所以利于统计。然后一句「各有优劣」就过去了。这个叙述有两处不成立。第一，**决定缓不缓存的不是状态码，是 `Cache-Control` 头**：RFC 9110 §15.4.2 写明 301「is heuristically cacheable … unless otherwise indicated by the method definition or explicit cache controls」——「默认可缓存」可以被显式指令推翻。第二，**书自己贴的图 8-1 就是反例**：tinyurl 回的是 301，却附了 `cache-control: max-age=0, no-cache, private`，边缘 `cf-cache-status: DYNAMIC`；本次实测（2026-12-31）tinyurl 甚至升级成 `no-store, no-cache, must-revalidate`。也就是说 tinyurl 用 301 但每次都回源——它既要「永久」的语义，又要每次点击的统计。所以「302 才能统计」是个假两难。面试里真正要回答的是：产品要不要每次点击都回源？回答回源用哪个开关？

![图 8-1](../markdown/assets/p121-img01.png)

**图示审查**：图 8-1 的 `cache-control: max-age=0, no-cache, private` 与 p.122「browser caches the response, and subsequent requests … will not be sent to the URL shortening service」直接矛盾；`cf-ray` / `alt-svc h3` / IPv6 `2606:4700::` 说明站点在 Cloudflare 后面，而图 8-8 的架构图里没有任何边缘 / CDN 框。图 8-2 只画了「访问短链 → 301 → 访问长链」的正常路径。

**名词先看懂**：
- **301 / 308 永久重定向**：「这个地址永久搬到别处了」（RFC 9110 §15.4.2：「any future references to this resource ought to use one of the enclosed URIs」）。
- **302 / 307 临时重定向**：「暂时在别处，以后还用原地址」（§15.4.3：「the client ought to continue to use the target URI for future requests」）。307 / 308 是「不许把 POST 改成 GET」的版本，对 GET 短链跳转没有差别。
- **启发式可缓存**：没写 `Cache-Control` 时缓存可以自己猜一个新鲜期。RFC 9110 §15.1 清单里有 301、404、410，**没有 302 和 307**——这是 301 与 302 在缓存上唯一的 RFC 级差别，但只是默认值。
- **`Cache-Control: no-cache`**（RFC 9111 §5.2.2.4）：可以存，但「MUST NOT be used to satisfy any other request without forwarding it for validation」——每次用都要问源站。**`no-store`**（§5.2.2.5）：根本不许存。**`max-age=N`**（§5.2.2.1）：N 秒内直接用缓存副本。
- **`cf-cache-status`**：Cloudflare 告诉你边缘有没有替源站挡这次请求；`DYNAMIC` = 「determined at request time that the asset is not eligible for cache」。

**可选方案**：三类框架都想过——**解决它**：把「缓不缓存」从状态码里剥出来，用 `Cache-Control` 精确控制；**绕开它**：让边缘 / CDN 替源站挡一部分点击；**消除它**：统计不依赖回源，走边缘日志或异步队列，状态码就可以随便选。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| `301 + Cache-Control: no-store`（或不带缓存头但每次回源） | 业界通用（主流） | 永久语义 + 每次点击回源统计 | 每次点击都打源站；但 11,600 读/秒对单库不是问题（见问题 4） | 要点击统计、要能随时改目标（书假设不可改，真实产品都可改） |
| `301 + max-age=N`（N 取 60–86400） | 业界通用（主流） | 永久语义 + N 秒内浏览器 / 边缘直接跳 | 统计少算「同一用户 N 秒内重复点击」；改目标后最长 N 秒生效 | 不做统计、目标永不变、热链接多 |
| `302`（不带缓存头） | 业界通用（特定场景） | 临时语义，默认不缓存 | 每次回源，与方案 1 效果相同却少了「永久」语义；搜索引擎不会把权重转给目标 | 目标会变、A/B 测试、促销页 |
| `307 / 308` | 过渡方案（对本场景） | 同 302 / 301，但不许改方法 | 对 GET 无差别 | 书没提；知道即可，面试里说一句加分 |
| 统计走边缘日志 / 异步队列，状态码按语义选 | 业界通用（主流） | 消除类：点击事件在边缘或 fire-and-forgent 队列里记，跳转本身与统计解耦 | 多一套日志 / 队列；统计有延迟 | 规模大到回源成本显著、或统计维度多 |

**⭐ 最佳实践**：**状态码按语义选，缓存按产品需求选，两者分开决定。** 默认 `301 + Cache-Control: no-store`——短链的语义就是永久的（书 p.122 这点没错），而统计和「随时改目标」是真实产品的常态（tinyurl 两次样本都这么做）。如果产品明确不要统计、目标不变，改 `301 + max-age=N`，N 从 60 秒起步（热链接的重复点击基本都在 60 秒内），用边缘命中率数据再调。面试时一句话：「301 vs 302 我按语义选 301；要不要回源我用 Cache-Control 控制，默认 no-store 保证每次点击可统计；如果负载成问题，给 max-age 而不是换状态码。」适用前提：目标 URL 允许被改动（书假设不可改，真实产品都允许，见问题 5）。

**伪代码**（跳转响应怎么发）：

```text
函数 处理跳转(短码):
    长链, 状态 := 查找(短码)                 # 问题 6 的读路径
    若 状态 == 不存在: 返回 404               # 从未存在过
    若 状态 == 已过期: 返回 410               # 曾存在、故意下线（RFC 9110 §15.5.11）
    若 状态 == 已禁用: 返回 451 或跳到提示页   # 命中黑名单（问题 7）
    头 := {
        "Location": 长链,                      # RFC 9110 §15.4.2 SHOULD
        "Cache-Control": 配置.缓存策略(短码)    # 默认 "no-store"；不要统计时 "max-age=60"
    }
    若 配置.统计开关:
        异步.投递(点击事件{短码, 时间, Referer, 真实IP})   # 失败只记日志，不影响跳转
    返回 301 + 头
```

**延伸阅读**：[RFC 9110 §15.4](https://www.rfc-editor.org/rfc/rfc9110.txt)、[RFC 9111 §5.2.2](https://www.rfc-editor.org/rfc/rfc9111.txt)、[MDN Redirections](https://developer.mozilla.org/en-US/docs/Web/HTTP/Redirections)。

## 问题 2：哈希还是发号器——默认选哪个、谁在用、参数怎么定

**书中在哪**：p.125–128「Hash value length」「Hash + collision resolution」「Base 62 conversion」「Comparison of the two approaches」；图 8-3、图 8-5、图 8-6、表 8-1、8-2、8-3、8-4。

**问题是什么**：书给了两个方案，说「Base 62 conversion is used in our design」，理由只有表 8-3 的四行对照——典型的「给清单不给默认」：没说谁在用、哈希方案的参数怎么定。逐条核下来：表 8-3「Collision is impossible because ID is unique」是过度声明，碰撞只是从哈希推给了发号器（第七章问题 5）；「security concern」书自己提了（顺序 ID 可猜）然后没解；表 8-2 比的是十六进制长度，p.126「取前 7 个字符」没说单位——7 个 hex 字符只有 2.7 亿、7 个 base62 才是 3.5 万亿，CRC32 只有 32 位（43 亿）根本不够；最后是跨章矛盾：Snowflake 级 ID（约 1.25×10^18）转 base62 要 **11 位**，示例 ID 2009215674938 两种发号器都对不上。

![图 8-6](../markdown/assets/p127-img02.png)

**图示审查**：图 8-3 把短码画成长链的纯函数 `fx(longURL)`，只在哈希方案下成立，图 8-7 换方案后没回头改图。图 8-6 竖式除法复算一致（11157 → 2TX），但没画「不足 7 位怎么补零」。

**名词先看懂**：
- **哈希截断**：把哈希砍到前 n 位当短码，碰撞率由截断后的位宽决定。
- **base62 / base36**：62 字符含大写；36 字符全小写（YOURLS 默认）。
- **随机短码**：CSPRNG 从字母表随机取 n 位；shlink 用 NanoID，默认 5 位、最小 4 位，靠 `shortCodeIsInUseWithLock` + 重新生成保证唯一。
- **加扰计数器**（Sqids）：顺序号经可逆洗牌后对外，唯一且不可枚举；黑名单变化会让同一输入多输出，不能当哈希用。
- **生日界**（第七章已收）：随机取到 √空间 个就有 50% 概率撞过；62^7 是 188 万条，1160 写/秒下约 1.1 天。
- **负载率 α**：已用数 ÷ 空间；随机插入的碰撞概率 ≈ α。

**可选方案**：先想「能不能不选」——**消除它**：随机短码，不需要哈希也不需要发号器，只要 CSPRNG + 唯一键；**绕开它**：计数器 + 加扰，保留唯一性、去掉可枚举性；**解决它**：哈希截断 + 唯一键重试，只在「同链必须同码」时才值得。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 随机短码 + 唯一键重试 | 业界通用（主流） | CSPRNG 从 62 字母表取 7 位；插入撞唯一键就重试 | 不能由长链推出短码（幂等要另查库）；重试率 ≈ α | 绝大多数短链服务：shlink（NanoID，默认 5 位）、tinyurl 短码样本（小写 + 数字） |
| 计数器 + 加扰（Sqids / Hashids） | 业界通用（特定场景） | 自增 / 号段 → 可逆洗牌 → 短码 | 要发号器（第七章的全部问题都回来了）；黑名单变化会让输出不唯一 | 需要「短码大致按时间有序」或「不依赖随机源」 |
| 顺序计数器 + base62（书选的） | 过渡方案 | 自增或 Snowflake → base62 | **可枚举**（表 8-3 自己说是安全问题）；Snowflake 要 11 位；单库自增 = 单点 | 内部系统、不对外公开的短链 |
| 哈希截断 + 碰撞重试（书方案 1） | 业界通用（特定场景） | MD5 / SHA-1 → base62 → 取前 7 位 → 撞了加后缀重算 | 同链同码是优点也是隐私风险（问题 5）；CRC32 不可用；碰撞在 188 万条后变常见 | 离线 / 无协调场景：多个节点不通信也要给同一长链同一短码 |
| CRC32 / 非 crypto 哈希 | 不推荐 | 32 位校验码 | 位宽不够（2^32 ≈ 43 亿 < 3650 亿）；线性校验码、长链用户可控时可人为构造碰撞 | — |

**谁在用**：YOURLS = 顺序计数器 + base36/62 + 按长链查重（书方案的忠实实现，但默认不用 base62）；shlink = 随机短码 + 带锁检查 + 递归重试（**也没有上限**，与图 8-5 同一个错）；Sqids = 加扰计数器；tinyurl 两个样本都只有小写 + 数字，算法未知。哈希截断在可达的开源实现里没找到使用者。

**参数怎么定**（三者并列）：**理论公式** n = ⌈log₆₂(10 年总量 × 10 倍余量)⌉ = 7；**实验值** shlink 默认 5 位（单实例）、tinyurl 7 位（2020）→ 8 位（2026）；**运维自检** 随机短码看「重试率」超 1% 就加一位，顺序计数器看「当前 ID 接近 62^n」。字母表：会离开屏幕就用 base36 / Base32。10 倍余量、1% 重试率是本文假设。

**⭐ 最佳实践**：**默认随机短码（CSPRNG + base62，7 位）+ 唯一键重试。** 它同时消除了发号器（第七章的时钟、worker ID、号段）和哈希（位宽、截断单位、CRC32 陷阱）两类复杂度，唯一依赖是数据库的唯一约束——那是碰撞处理的最后防线。shlink 就是这条路的现成实现。要「同链同码」再加按长链查重（问题 5），要「按时间大致有序」才换计数器 + 加扰。顺序计数器直接对外不推荐：表 8-3 自己指出的可枚举问题，真实形态就是「竞争对手遍历短码统计业务量」。适用前提：能接受「同链两次提交可能两条短码」，或做问题 5 的查重。

**伪代码**（随机短码 + 有界重试；「key 首次创建」边界在这里是「短码首次插入」）：

```text
函数 生成短码(长度 n, 最大重试 3):
    已试 := 0
    当 已试 < 最大重试:
        候选 := base62(随机整数(0, 62^n))        # CSPRNG；不足 n 位左侧补 0（图 8-6 没画的）
        行 := INSERT (short_url=候选, …) ON CONFLICT DO NOTHING RETURNING *   # 原子插入
        若 行 非空: 返回 候选                     # 首次创建成功
        已试 += 1                                  # 撞唯一键 = 碰撞
    若 重试率指标 > 1%: 报警("扩位到 n+1")          # 运维自检
    返回 错误 500 "短码空间不足"                   # 有界失败，不无限循环
```

**延伸阅读**：[shlink functions.php](https://raw.githubusercontent.com/shlinkio/shlink/develop/module/Core/functions/functions.php)、[YOURLS urlconvert](https://yourls.org/urlconvert)、[Sqids README](https://raw.githubusercontent.com/sqids/sqids/main/README.md)。

## 问题 3：碰撞、幂等与并发——图 8-5 / 8-7 的四个坑，以及布隆过滤器该多大

**书中在哪**：p.126「Hash + collision resolution」；图 8-5（p.126）、图 8-7（p.128）；p.126 布隆过滤器一句。

**问题是什么**：图 8-5 的流程是「哈希 → 存在？→ 是就加后缀重算 → 否就存库」，图 8-7 是「按长链查库 → 没有就生成 ID → 存库」。两张图共有四个坑。① **「存在」≠「碰撞」**：同一个长链第二次提交，哈希出的短码必然已存在，但那是幂等命中，该直接返回原短码；按图走会追加后缀、生成第二条短链。② **先查后插的竞态**：两个请求同时查到「不存在」，各自插入，后者撞唯一键——图里没有这条失败路径。③ **无重试上限**：碰撞持续发生（或攻击者构造）就无限循环——shlink 的递归实现也犯了这个错。④ **图 8-7 存库后没有「返回 shortURL」**。书对性能的补救是「布隆过滤器」，但没算它多大：3650 亿条、1% 误判率需要约 **437 GB**（独立计算，m/n = −ln p / (ln 2)² ≈ 9.6 bit/元素），装不进一台机器，而且不能删除——书「不可删除」的假设一放宽就不成立。

![图 8-5](../markdown/assets/p126-img01.png)

**图示审查**：图 8-5 的菱形 `exist in DB?` 只有 yes / no 两支，缺「存在且 longURL 相同 → 返回」的第三支；回环没有计数器；`save to DB` 直接到 `end`，既没有失败分支也没有返回值。图 8-7 同样在步骤 6 停住。正文说的布隆过滤器没画进任一张图。

**名词先看懂**：
- **原子插入**：`INSERT … ON CONFLICT DO NOTHING … RETURNING`——PostgreSQL 原话「ON CONFLICT DO NOTHING simply avoids inserting a row as its alternative action」「Only rows that were successfully inserted … will be returned」。没有行返回 = 已存在。「查 + 插」在一个语句里，天然没有竞态。MariaDB / MySQL 的 `INSERT IGNORE`「all errors are converted to warnings」把所有错误都降级，比定向的 `ON CONFLICT` 粗。
- **布隆过滤器**（第六章已收）：「一定不在 / 可能在」，误判有、漏判无。RedisBloom 的参数是 `BF.RESERVE key errorRate capacity`——预期元素数和误判率决定内存。
- **Cuckoo filter**：能删除的替代——「they do not support deletion. Their variances to enable deletion … usually require much more space」；低误判率（< 3%）下比布隆过滤器省。
- **TOCTOU**（Time-Of-Check To Time-Of-Use）：检查完到使用之间状态变了。并发写里最常见的形式就是「先 SELECT 再 INSERT」。

**可选方案**：三类框架——**解决它**：让数据库一条语句做「查 + 插」（唯一约束 + 原子插入 + 有界重试）；**绕开它**：布隆过滤器 / Cuckoo filter 前置，大部分检查不碰数据库；**消除它**：换一个不需要「查存在」的方案——随机短码的唯一性检查就是插入本身，没有独立的「查」步骤；幂等查重则改为客户端带幂等键（第一章「Stripe 幂等键」）。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 唯一键 + 原子插入 + 有界重试 | 业界通用（主流） | `INSERT … ON CONFLICT DO NOTHING RETURNING`；撞了重试 3 次后报错 | 每次插入一次数据库写（本来就要写）；随机短码重试率 ≈ α | 所有短链服务 |
| 布隆过滤器前置 | 业界通用（特定场景） | 先问布隆过滤器「一定不在」就直接插；「可能在」再查库 | 3650 亿条 ≈ 437 GB（1%），不能删除；只在「大部分检查是 miss」时有收益——本章写路径恰恰相反 | 读路径的「短码一定不存在」快速拒绝（问题 6） |
| Cuckoo filter 前置 | 业界通用（特定场景） | 同上，但支持删除 | 实现少、要确保删除的元素真在里面 | 短链可过期 / 可删除的产品 |
| 先 SELECT 再 INSERT（书的图） | 不推荐 | 查完再插 | TOCTOU 竞态；两次往返；图 8-5 把幂等命中误判为碰撞 | — |
| `INSERT IGNORE` | 过渡方案 | MySQL / MariaDB 下用 | 把所有错误都降级成警告，掩盖真错误 | 已是 MySQL 且不想改表约束 |

**⭐ 最佳实践**：**唯一约束 + 原子插入 + 有界重试**。理由：短码的唯一性是数据层的硬约束，不应该由应用层「先查后插」来保证——那是把正确性押在时序上。原子插入把「查」和「插」合成数据库的一个动作，竞态由数据库串行化；没返回行就是「已存在」，这时再判断是幂等命中（长链相同 → 返回原短码）还是真碰撞（长链不同 → 重试）。重试上限 3 次是本文假设：随机 7 位短码在 10% 负载率下三次都撞的概率是 0.1%，超过就说明空间该扩了（问题 2 的运维自检）。布隆过滤器不放在写路径——本章的写路径每次都要「确认存在」，布隆过滤器帮不上；它更适合读路径的快速拒绝。适用前提：数据库支持 `ON CONFLICT`（PostgreSQL）或能用 `INSERT IGNORE` + 唯一键（MySQL）；KV 库用条件写（第六章 DynamoDB `AttributeNotExists`）。

**伪代码**（幂等创建 + 有界重试）：

```text
函数 创建短链(长链, 用户):
    规范化长链 := 规范化(长链)                      # 问题 5：host 小写、去默认端口
    已有 := SELECT * FROM url WHERE long_url_hash = sha256(规范化长链)   # 幂等查重
    若 已有 非空 且 已有.用户 == 用户: 返回 已有.short_url               # 同链同用户 → 复用
    重试 := 0
    当 重试 < 3:
        候选 := base62(随机整数(0, 62^7))
        行 := INSERT (id=发号(), short_url=候选, long_url=规范化长链, long_url_hash=…, user_id=用户)
              ON CONFLICT DO NOTHING RETURNING *
        若 行 非空:
            删缓存键("neg:" + 候选)                  # 负缓存键可能已被写入（问题 6）
            回填缓存(候选 → 规范化长链, TTL 24h)       # 写时回填，消除写后读问题
            返回 行.short_url
        重试 += 1                                    # 撞唯一键（短码或长链哈希）
    返回 错误 500 "短码空间不足，请重试"              # 有界失败，不无限循环
```

**延伸阅读**：[PostgreSQL INSERT](https://www.postgresql.org/docs/current/sql-insert.html)、[MariaDB INSERT IGNORE](https://mariadb.com/kb/en/insert-ignore/)、[RedisBloom](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/)、[cuckoofilter README](https://raw.githubusercontent.com/efficient/cuckoofilter/master/README.md)。

## 问题 4：短码长度、字母表与存储估算——书多乘了一次 10 年

**书中在哪**：p.120「Back of the envelope estimation」；p.125「Hash value length」、表 8-1；p.119 澄清段「As short as possible」「numbers (0-9) and characters (a-z, A-Z)」。

**问题是什么**：书 p.120 写「Storage requirement over 10 years: 365 billion * 100 bytes * 10 years = 365 TB」。可 3650 亿这个数**已经**是「1 亿 × 365 天 × 10 年」——再乘一次「10 years」是重复计算。独立复算：3650 亿 × 100 B = **36.5 TB**，书大了 10 倍。这决定结论是「分 100 多台」还是「一个主从集群装得下」。第二个缺口是「7 位」的含义：表 8-1 七行都对，但 3.5 万亿对**顺序计数器**是「容量」（用到 10.4%），对**随机短码或哈希截断**却是「生日界」——取到 √(62^7) ≈ 188 万条时就有 50% 概率撞过，1160 写/秒下只要 **1.1 天**。随机方案下碰撞是常态，7 位仍够用（重试率 ≈ 10%），但理由不同。第三个缺口是字母表：书说字符集含 `a-z` 和 `A-Z`，没说这意味着短码**区分大小写**。

**图示审查**：表 8-1 的七个数复算一致，问题在正文把「容量」和「生日界」混成一个「more than enough」。图 8-6 没画「不足 7 位怎么补零」；表 8-3 第 1 行承认发号器方案长度不固定。

**名词先看懂**：
- **容量 vs 生日界**：容量 = 空间能装多少；生日界 = 随机取到 √空间 个时重复概率 50%。顺序分配只受容量约束，随机分配先撞上生日界。
- **负载率 α**：已用数 ÷ 空间；随机插入的碰撞概率 ≈ α。
- **base62 / base36 / Crockford Base32**：62 字符区分大小写；36 全小写；32 去 I / L / O / U 等易混字符、大小写不敏感。同样 3.65 万亿下：62 要 7 位，36 要 8 位（36^8 ≈ 2.8×10^12），32 要 8 位（32^8 ≈ 1.1×10^12）。

**可选方案**：估算类的三类框架——**消除它**：把「平均 100 字节」换成上限、交给计算器；**绕开它**：长度按需增长 + 补零；**解决它**：把 n、字母表、行大小、索引、副本都算进公式。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| n = ⌈log₆₂(10 年总量 × 10)⌉，base62 | 业界通用（主流） | 公式定 7 位；随机方案按 α 看重试率 | 区分大小写；印刷 / 语音场景易错 | 线上短链（bit.ly / 书 / shlink STRICT） |
| base36 + 8 位 | 业界通用（主流） | 全小写，不区分大小写 | 多 1 位；36^8 ≈ 2.8 万亿，余量只有 7.8 倍 | 线下印刷、口播、短信（YOURLS 默认；tinyurl 样本） |
| Crockford Base32 + 8 位 | 业界通用（特定场景） | 去易混字符，大小写不敏感 | 多 1–2 位；生态小 | 二维码 / OCR / 电话客服 |
| 按需增长（1 位起） | 过渡方案 | 短码从 1 位开始发，用完加 1 位 | 早期短码极短但 1–5 位空间几天就满（62^5 ≈ 9 亿，1160/s 下 9 天）；空间利用率 100% | 想追求「最短」的产品，必须顺序分配 |
| 按书公式 ×10 年 | 不推荐 | 365 TB | 算错 10 倍，后面的分片决策全错 | — |

**数字与来源**（估算类追加要求）：
- 全书口径：十进制（1 TB = 10^12 B）、一年 365 天、10 年。
- **来源值**：1 亿 / 天、读写 10:1、10 年、平均 100 B（本书 p.120，均为书的假设）；62^1…62^7（表 8-1，复算一致）；写 1160/s、读 11,600/s（p.120）。
- **本文计算**：36.5 TB；行 ≈ 165 B（id 8 + 短码 7 + 长链 100 + 开销 25 + 哈希索引 26）→ 60 TB 主本、含一份副本 120 TB；**假设**每台 2 TB → 约 60 台。缓存**假设**只放最热 0.1%（约 55 GB），一台大内存 Redis 可装；布隆过滤器 3650 亿条 @ 1% ≈ 437 GB。
- **反推架构**：**假设**缓存命中 90% → 数据库读写各 1160/s，单实例（**假设** 5000 简单查询/秒）够用；Redis 引第一章锚点（约 18 万 SET/s、同机房 0.5 ms），一台够、两台为高可用。**结论：机器数由存储容量决定，不由 QPS 决定**——分片是为了装得下，不是为了扛流量（问题 9）。
- 10 倍余量、90% 命中、2 TB / 台、5000 查询/秒、165 B / 行都是本文假设，不是标准。

**⭐ 最佳实践**：**把估算算对，再把「7 位」按发号方式分开解释。** 公式 n = ⌈log_字母表大小(10 年总量 × 10)⌉；顺序分配说「容量够 10 倍」，随机分配说「10 年后重试率约 10%，看指标扩位」。字母表先问产品「短链会不会离开屏幕」——会，就 base36 或 Base32 多一位换大小写不敏感；不会，base62。存储按行 + 索引 + 副本算，别用「平均 URL 长度」当行大小，更别把 10 年乘两遍。适用前提：书的四个假设每个变了结论都会变，面试时先确认。

**伪代码**（估算脚本——估算题的「伪代码」就是把口径写清楚）：

```text
函数 估算(日写入 W=1e8, 读写比 R=10, 年数 Y=10, 平均长链 L=100, 字母表 A=62, 余量 M=10):
    总量 N := W * 365 * Y                      # 3650 亿；不要再乘 Y
    n := ceil(log(N * M) / log(A))             # 7 位（A=62）；A=36 或 32 时打印 8
    行字节 := 8 + n + L + 25 + 26              # id + 短码 + 长链 + 行开销(假设) + 哈希索引(假设)
    存储 TB := N * 行字节 / 1e12               # ≈ 60 TB（本文假设值）
    若 存储 TB 与书不同: 打印 "书 365 TB 多乘了一次 Y"     # 失败路径：与书不一致时要能说出原因
    写 QPS := W / 86400; 读 QPS := 写 QPS * R    # 1160 / 11600
    DB 读 := 读 QPS * (1 - 缓存命中率 0.9)        # 假设值
    若 DB 读 + 写 QPS > 单实例上限 5000: 返回 "先扩缓存，再谈分片"   # 假设值
    机器数 := ceil(存储 TB / 2) * (1 + 副本数 1)   # ≈ 60 台；由容量不由 QPS 决定
```

**延伸阅读**：[Crockford Base32](https://crockford.com/base32.html)、[YOURLS urlconvert](https://yourls.org/urlconvert)、[RFC 9562 §6.7 生日界](https://www.rfc-editor.org/rfc/rfc9562.txt)（第七章已核）。

## 问题 5：同一长链重复提交——幂等、规范化、隐私，以及 3 列表撑不起的真实功能

**书中在哪**：图 8-7 步骤 2「The system checks if the longURL is in the database」（p.128）；图 8-4 表结构（p.124）；p.119「For simplicity, let us assume shortened URLs cannot be deleted or updated」。

**问题是什么**：图 8-7 第一步就是「按长链查库」，可图 8-4 的表**没有 longURL 的索引**——3650 亿行的全表扫描。就算加了索引，还有三个问题书没提。① **规范化**：`HTTP://Example.com:80/a` 和 `http://example.com/a` 是同一个页面，但按字符串查重会判成两条、发两个短码。② **要不要共享**：两个用户缩短同一个长链，该给同一个短码吗？给了省空间、也是书的流程；不给更私密——否则任何拿到长链的人都能反查出短码，再从公开的点击统计里看到别人的访问量（推断，具体产品各异）。③ **「不可删改」的假设把表设计废掉了**：真实短链都有过期、自定义别名、禁用（钓鱼投诉后下线）、按用户列出「我的短链」——这些功能需要的列在图 8-4 里一个都没有。shlink 的 `ShortUrl` 实体就有 `validSince` / `validUntil` / `maxVisits` / `domain` / `tags` / `customSlugWasProvided`。

![图 8-7](../markdown/assets/p128-img02.png)

**图示审查**：图 8-4 只有 `id / shortURL / longURL` 三列，没有索引、没有时间、没有归属。图 8-7 步骤 2 依赖一个图 8-4 不存在的索引；步骤 6 之后没有返回。两图之间的这条「隐形依赖」是本问题的根。

**名词先看懂**：
- **幂等**（第一章已收「同请求执行多次结果相同」）：本章的形态是「同一长链 → 同一短码」，实现是服务端按长链查重，与第一章「客户端带幂等键」不同。
- **URL 规范化**（RFC 3986 §6.2）：§6.2.2 语法规范化——「the scheme and host are case-insensitive and therefore should be normalized to lowercase」、百分号编码归一、去 `.` / `..` 段；§6.2.3 scheme 规范化——「has a default port of "80", and defines an empty path to be equivalent to "/"」。**路径大小写敏感**，不能动。
- **`findIfExists`**（shlink）：幂等开关是**客户端选项**——`if (!$creation->findIfExists) { return null; }`，默认不查重、每次新建。
- **自定义别名（custom slug / keyword）**：用户指定短码，如 `tinyurl.com/my-promo`。要校验：字符集、保留字（`api` / `admin` / `health` / `preview`）、与随机短码共用空间时的唯一性。

**可选方案**：三类框架——**解决它**：长链存哈希列 + 唯一索引 + 规范化后再查；**绕开它**：不共享——每次新建（shlink 默认），隐私最好，存储多一点；**消除它**：客户端带幂等键（第一章），服务端不再按长链内容判断。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 规范化 + 哈希列唯一索引 + 服务端查重（书 / YOURLS） | 业界通用（主流） | `long_url_hash = sha256(规范化长链)`，`UNIQUE`；先查后原子插入 | 任何人拿到长链就能反查短码（隐私）；规范化规则要和客户端一致 | 内部工具、匿名服务、以省空间为先 |
| 不共享 + 客户端可选 `findIfExists`（shlink） | 业界通用（主流） | 默认每次新建；客户端要幂等时带参数 | 同一长链多行；统计按短码不按长链 | 多租户 SaaS、用户各自要独立统计 |
| 客户端幂等键 | 业界通用（特定场景） | `Idempotency-Key` 头（IETF 草案 draft-09），服务端以键为准 | 只防「重试」，不防「两个用户同链」 | 支付类接口，不是短链的主路径 |
| 按原始字符串查重（书的图） | 不推荐 | `WHERE longURL = ?` 无索引 | 全表扫描；大小写 / 端口 / 编码差异判成不同 | — |

**⭐ 最佳实践**：**长链规范化后存 SHA-256 哈希列并建唯一索引；查重结果按「同一用户」或「全局」由产品决定；表至少补齐 `user_id / created_at / expires_at / is_custom / is_disabled`。** 理由：哈希列让索引从约 110 B/行降到 32 B，且固定长度；规范化保证「同一页面只有一个哈希」；是否跨用户共享是产品决策不是技术决策——面试里要把它作为一个澄清问题抛出来（「两个用户缩短同一个 URL，要不要给同一个短码？」），shlink 把它做成开关就是这个原因。表结构按真实功能设计，「不可删改」只能当面试的简化假设，不能当 schema。适用前提：规范化规则固定并写入客户端 SDK（否则服务端和客户端算出不同哈希）；`expires_at` 为空表示永久。

**伪代码**（幂等创建的「查重」分支；完整流程见问题 3）：

```text
函数 查重(原始长链, 用户, 产品.共享模式):
    规范 := 规范化(原始长链)                       # RFC 3986 §6.2：host 小写、去 :80/:443、去 .. 段
    若 长度(规范) > 上限 8192: 返回 400 "URL too long"   # 假设上限；书均 100 B，浏览器上限 2 MB
    h := sha256(规范)
    若 产品.共享模式 == "全局":
        已有 := SELECT short_url FROM url WHERE long_url_hash = h      # 唯一索引，一次点查
        若 已有 非空: 返回 已有.short_url                                 # 幂等命中，不是碰撞
    否则:                                                       # 按用户 / 不共享
        已有 := SELECT … WHERE long_url_hash = h AND user_id = 用户
        若 已有 非空: 返回 已有.short_url
    行 := INSERT (…, long_url_hash = h, …) ON CONFLICT (long_url_hash) DO NOTHING RETURNING *
    若 行 为空: 返回 SELECT … WHERE long_url_hash = h              # 并发下别人先插了：取他的
    返回 行.short_url
```

**延伸阅读**：[RFC 3986 §6.2](https://www.rfc-editor.org/rfc/rfc3986.txt)、[shlink UrlShortener.php](https://raw.githubusercontent.com/shlinkio/shlink/develop/module/Core/src/ShortUrl/UrlShortener.php)、[YOURLS functions-shorturls.php](https://raw.githubusercontent.com/YOURLS/YOURLS/master/includes/functions-shorturls.php)。

## 问题 6：跳转读路径——图 8-8 只画了命中，缺了四条最常见的路

**书中在哪**：p.129「URL redirecting deep dive」；图 8-8（p.129）；p.122「hashTable.get(shortURL)」。

**问题是什么**：图 8-8 的箭头是「Web servers → Cache」「Web servers → Database」，只有去没有回。真实读路径至少有五条，图上只有一条。① **缓存 miss → 查 DB → 回填缓存**：这是冷启动后每个短链的第一次点击，也是最常见的路径，图里没有。② **短码不存在**：正文步骤 4 说「likely a user entered an invalid shortURL」，但「likely」之外还有两种——**已过期 / 已禁用**（该回 410 不是 404）和**副本延迟**（刚创建、读落到没同步的只读副本）。爬虫和枚举攻击会制造大量「不存在」，每次都打到数据库就是缓存穿透。③ **热点短链**：11,600 读/秒是均值，一条病毒式传播的链接单独就能打几万 / 秒，缓存过期瞬间所有请求涌向数据库（击穿）。④ **依赖挂掉**：缓存挂了要能直落 DB；DB 挂了要能继续服务缓存命中的部分。另外 p.122 说「最直观的方式是哈希表」——多台 web 服务器各有一张本地哈希表是不一致的，书在图 8-8 直接换成「Cache」没解释，这一步跳跃本身就是「为什么需要分布式缓存」的答案。

![图 8-8](../markdown/assets/p129-img01.png)

**图示审查**：图 8-8 缺：回填箭头（DB → Cache）、404 / 410 分支、负缓存、singleflight、依赖故障分支；「Return long URL」措辞不准——返回的是 `301 + Location`（问题 1）。与图 8-1 矛盾：真实 tinyurl 在 Cloudflare 后，图里没有边缘层；而 `cf-cache-status: DYNAMIC` 说明边缘也**没**替它挡——所以图 8-8 的「LB → Web servers」在 tinyurl 的现实里前面还有一整层。

**名词先看懂**：
- **cache-aside**：读时先查缓存，miss 查库再回填；写时直接写库（或同时回填缓存）。
- **负缓存**：「不存在」也缓存一小会儿（如 60 s）。新建短码时要主动删掉对应的负缓存键。
- **singleflight**（第一章已收）：同一个 key 同时只允许一个请求回源，其余等结果。
- **写后读**（read-your-writes）：写完立刻读要能读到。跨副本时靠「写后 N 秒读主」或「写时回填缓存」。
- **410 Gone**（RFC 9110 §15.5.11）：「Such an event is common for limited-time, promotional services」——带过期时间的短链到期就回它；410 也是启发式可缓存的。

**可选方案**：三类框架——**解决它**：补全路径——回填、负缓存、singleflight、404 / 410 区分；**绕开它**：读主库躲副本延迟；边缘挡掉一部分；**消除它**：创建时直接回填缓存，让「第一次 miss」不存在。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| cache-aside + 负缓存 + singleflight | 业界通用（主流） | miss 回填 24 h；不存在缓存 60 s；热点 key 合并回源 | 负缓存键要在创建时删除；singleflight 需要进程内或 Redis 实现 | 所有短链服务 |
| 写时回填缓存 | 业界通用（主流） | 创建成功后 `SET short→long TTL`，第一次点击就命中 | 创建路径多一步 Redis 写（失败可忽略，只是回退到 cache-aside） | 创建后立即被点击的场景（几乎都是） |
| 写后 N 秒读主库 | 业界通用（特定场景） | 创建响应里带时间戳，或服务端记「最近创建」集合 | 主库读压力；实现复杂 | 有只读副本且副本延迟大 |
| 边缘缓存 301 | 业界通用（特定场景） | `301 + max-age`，CDN / Cloudflare 挡热点 | 放弃那部分点击统计（问题 1） | 热链接多、不要统计 |
| 只画命中路径（书的图） | 不推荐 | — | 不存在 / 过期 / 热点 / 故障四种情况全没处理 | — |

**⭐ 最佳实践**：**cache-aside 回填 + 负缓存（TTL 60 s，创建时删）+ singleflight + 写时回填；404 给从未存在、410 给过期 / 禁用；DB 超时有界重试后 503，缓存故障直落 DB。** 理由：这套组合是第一章「穿透 / 击穿 / 雪崩」三个问题在短链读路径的具体形态——负缓存防穿透、singleflight 防击穿、TTL 加随机抖动防雪崩；「写时回填」是消除类答案，它把最常见的 miss（创建后第一次点击）直接消灭。404 和 410 要分开：RFC 9110 §15.5.5 明说「the 410 (Gone) status code is preferred over 404 if the origin server knows … that the condition is likely to be permanent」，过期短链正是这种情况。适用前提：缓存 key 是短码本身；TTL 24 h / 60 s 是本文假设；有只读副本时另加「写后读主」或依赖写时回填。

**伪代码**（读路径，含「key 首次创建时的 TTL」分支——负缓存键）：

```text
函数 查找长链(短码):
    v := 缓存.GET(短码)
    若 v == 长链: 返回 (v, 正常)                          # 命中
    若 v == "∅": 返回 (空, 不存在)                        # 负缓存命中（爬虫 / 枚举在这里被挡）
    结果 := singleflight(短码, 回源)                     # 热点 key 只放一个去回源
    若 结果 为空: 返回 (空, 不存在)
    返回 (结果.长链, 结果.状态)                            # 正常 / 已过期 / 已禁用

函数 回源(短码):
    行 := 数据库.查(短码)  超时 50ms  重试 1 次             # 有界；两次都超时 → 抛 503
    若 行 为空:
        若 缓存可用: 缓存.SET("neg:" + 短码, 1, EX 60s)     # key 首次创建：必须带 TTL，否则永久误判
        返回 空
    若 缓存可用: 缓存.SET(短码 → 行, EX 24h + 随机 0–600s)   # 抖动防雪崩；缓存写失败只记日志
    返回 行

函数 跳转(短码):
    尝试: 长链, 状态 := 查找长链(短码)
    捕获 数据库超时: 返回 503 + Retry-After: 2             # 第四章：有界失败
    若 长链 为空: 返回 404; 若 状态 == 过期或禁用: 返回 410
    返回 301 + Location + Cache-Control（问题 1）
```

**延伸阅读**：[RFC 9110 §15.5](https://www.rfc-editor.org/rfc/rfc9110.txt)、[OWASP API4](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)、[Cloudflare cache-responses](https://developers.cloudflare.com/cache/concepts/cache-responses/)。

## 问题 7：全书性缺失——安全：短链是钓鱼跳板，书只提了一句限流

**书中在哪**：p.130 wrap-up「Rate limiter」；表 8-3「This can be a security concern」；p.121 API 设计（无鉴权）。

**问题是什么**：书对安全的全部叙述是「恶意用户发大量创建请求，按 IP 限流」。短链服务在现实里是**钓鱼和恶意软件分发的基础设施**——因为它的本质就是把任意 URL 包进一个可信域名（OWASP：「Unvalidated redirects and forwards are possible when a web application accepts untrusted input」）。本章的安全缺口有六处：① 创建接口 `POST api/v1/data/shorten` 没有鉴权——任何人无限创建；② 长链没有 scheme 校验——`javascript:` / `data:` 这类 scheme 跳转后不是网页；③ 没有恶意 URL 检查；④ 表 8-3 自己说顺序 ID「can be a security concern」然后没解——可枚举短码让竞争对手遍历你的业务量、让攻击者猜出别人的短链；⑤ 按 IP 限流在 Cloudflare / LB 后面拿到的不是真实 IP；⑥ §11 第 5 条 hash-flooding 在本章的落点：书把 CRC32 列为候选，而长链是用户可控输入、CRC32 是线性校验码——攻击者可以故意构造碰撞，把写路径拖进重试循环。

**图示审查**：图 8-8 的 User → LB 箭头隐含「未加密、无鉴权、无限流」；图 8-1 的真实截图里 tinyurl 发了 `strict-transport-security: max-age=31536000; includeSubDomains; preload`、`x-robots-tag: noindex`、`content-security-policy: … frame-ancestors 'none'`——真实产品在响应头里做了四层防护，图 8-8 一个都没有。

**名词先看懂**：
- **未校验重定向 / 开放重定向**：应用把用户给的 URL 原样当跳转目标。OWASP 对策：「allow-list explicitly approved destinations」「Use a maintained URL parser compatible with the redirect API and browser URL interpretation」「Reject userinfo and ambiguous input, and redirect using the validated URL rather than transforming it afterward」。
- **`CF-Connecting-IP` / `X-Forwarded-For` / `Forwarded`（RFC 7239）**：真实客户端 IP 在这些头里，但客户端也能伪造，只能信「受信代理」加的那一层。Cloudflare：「CF-Connecting-IP provides the client IP address connecting to Cloudflare to the origin web server」。
- **可枚举 ID**（第七章已收）：顺序短码 = 可枚举；对策是随机短码（问题 2）或加扰计数器。
- **hash-flooding**（第五章已收）：本章落点 = CRC32 线性 + 长链用户可控。随机短码方案的 key 不含用户输入，整类消除。

**可选方案**：三类框架——**解决它**：创建时校验 scheme、查黑名单、鉴权、限流；跳转时再查一次黑名单（创建时干净的 URL 之后可能变坏）；**绕开它**：让边缘做（Cloudflare 的 WAF / Bot Management——tinyurl 的 `__cf_bm` cookie 就是在用）；加插页（点开先看目标再跳）；**消除它**：不公开创建——登录才能建、按 API key 计费，滥用成本就有了价格。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 登录创建 + API key + 按 key 限流，IP 只做粗限流 | 业界通用（主流） | 第四章的分层限流；key 维度精确、IP 维度兜底 | 匿名创建不可用（或低配额） | 所有公开短链服务 |
| scheme 白名单 + URL 解析器校验 | 业界通用（主流） | 只允许 `http` / `https`；用标准解析器解析后再跳，不用字符串前缀 | 无 | 所有短链服务 |
| 恶意 URL 黑名单（创建时 + 跳转时） | 业界通用（主流） | Google Safe Browsing（本机未核实）/ OpenPhish / URLhaus；命中则 451 或插页 | 外部依赖、延迟、误杀 | 公开服务 |
| 随机短码 / 加扰计数器（不可枚举） | 业界通用（主流） | 问题 2 的方案 | 多一次唯一性检查 | 所有公开服务 |
| 边缘防护（WAF / Bot Management / 插页） | 业界通用（特定场景） | Cloudflare 等 | 成本；插页损害体验 | 大规模公开服务 |
| 只按 IP 限流 + 匿名创建（书的方案） | 不推荐 | — | XFF 可伪造；匿名无限创建；没有 scheme 校验 | — |

**⭐ 最佳实践**：**创建侧：登录 / API key + 按 key 限流 + scheme 白名单 + 黑名单；跳转侧：黑名单复查 + 不可枚举短码；IP 维度的限流只在可信边缘层做。** 理由：短链的滥用成本必须落在「创建」这一步——跳转是只读、不可能限流（否则正常用户也打不开）；而创建是有账号、有配额、可以计费的动作。scheme 白名单一行代码，OWASP 要求「redirect using the validated URL rather than transforming it afterward」——存库时就存解析过的规范 URL。不可枚举由随机短码天然解决，这也是问题 2 选随机方案的第二个理由。适用前提：黑名单来源可达（本机未核实 Safe Browsing API 条款，OpenPhish / URLhaus 仅确认站点可达）；插页是产品决策。

**伪代码**（创建侧校验，含失败路径）：

```text
函数 校验长链(原始):
    u := 标准解析器.解析(原始)                        # OWASP：用与浏览器一致的解析器
    若 失败: 返回 400 "invalid URL"
    若 u.scheme 不在 {http, https}: 返回 400          # 拒 javascript: / data: / file:
    若 u.含 userinfo (user:pass@): 返回 400           # OWASP：reject userinfo
    若 黑名单.包含(u): 返回 451 "URL blocked"           # 创建时检查；外部服务超时 → 放行并标记待复查
    返回 规范化(u)

函数 创建入口(请求):
    身份 := 鉴权(请求)                                # API key 或会话
    若 身份 为空: 返回 401
    若 限流器.允许(身份.key, 100/小时) == 否: 返回 429 + Retry-After   # 第四章；按 key 不按 IP
    若 限流器.允许(真实IP(请求), 1000/小时) == 否: 返回 429           # IP 粗限流；真实IP 只信边缘头
    长链 := 校验长链(请求.longUrl); 若 是错误: 返回 该错误
    返回 创建短链(长链, 身份)                          # 问题 3 / 5
```

**延伸阅读**：[OWASP Unvalidated Redirects](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html)、[Cloudflare 请求头](https://developers.cloudflare.com/fundamentals/reference/http-headers/)、[OWASP API4](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)。

## 问题 8：全书性缺失——调用韧性：发号器、缓存、数据库任一挂掉，写路径和读路径怎么办

**书中在哪**：p.128「The distributed unique ID generator … refer back to Chapter 7」；p.130「Since the web tier is stateless, it is easy to scale」；图 8-7、图 8-8。

**问题是什么**：图 8-7 的步骤 4「Generate a new ID」是一个黑盒，图 8-8 的 Cache / Database 是两个方框——书没画任何一个挂掉的情况。写路径有三种故障：① **发号器故障或时钟回拨**（第七章问题 5 的调用方视角）：这时不能退回「本地自增」——两台机器各自从 0 数就会发出重复 ID；正确做法是让创建失败。② **ID 发出后写库失败**：号烧掉了，有空洞——短链场景可以接受（空洞不是问题，重复才是）。③ **写库超时但不知道成功没有**：客户端重试会创建第二条短链（如果幂等按长链做了，问题 5 的 `ON CONFLICT` 会兜住）。读路径的故障在问题 6 已处理（缓存挂直落 DB、DB 超时 503）。还有一处书自己的矛盾：p.130 说 web 层「stateless」容易扩展，可第七章默认的进程内 Snowflake 库有 worker ID 状态——**无状态扩缩容和进程内发号器不能同时成立**，除非 worker ID 由协调服务分配（第七章问题 4）。

**图示审查**：图 8-7 步骤 4 没有「发号失败」分支；步骤 6 没有「写失败」分支。图 8-8 没有依赖故障分支。p.130「stateless」与第七章进程内发号器的 worker ID 状态冲突。

**名词先看懂**：
- **时钟回拨**（第七章已收）：系统时间往回跳，Snowflake 拒绝发号。调用方（本章的创建接口）要做的是**失败而不是降级到会重号的方案**。
- **熔断 / 降级**（第一章已收）：依赖故障时停止调用、返回兜底。本章的兜底是「缓存命中照常服务，miss 返回 503」。
- **烧号**：ID 发出但没用于一条记录。短链场景空洞无害。
- **有界重试**：重试次数和时间都有上限（问题 3 的 3 次、问题 6 的 50 ms × 2）。

**可选方案**：三类框架——**解决它**：发号器本地库 + 多节点 + 回拨拒绝；写库失败有界重试；**绕开它**：缓存故障直落 DB（短时间可承受）；DB 超时 503；**消除它**：发号器换成随机数——没有状态、没有时钟、没有协调，整类故障不存在。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 随机短码（无发号器） | 业界通用（主流） | CSPRNG + 唯一键（问题 2） | 没有顺序 | 默认 |
| 进程内 Snowflake 库 + 协调分配 worker ID | 业界通用（特定场景） | 第七章方案；回拨时拒绝发号 → 创建返回 503 | worker ID 分配依赖（ZooKeeper 等）；11 位短码 | 需要 ID 有时间序 |
| 号段（Leaf-segment） | 业界通用（特定场景） | 一次取一段，DB 短暂不可用时用内存段 | 段用完才碰 DB；重启丢段（空洞） | 写 QPS 高、能接受空洞 |
| 发号器故障时退回本地自增 | 不推荐 | — | 多机各自从 0 数 → 重复 ID → 覆盖别人的短链 | — |
| 缓存挂了跳转全部失败 | 不推荐 | — | 读 11,600/s 直落 DB 短时间可承受（问题 4 反推），不该全挂 | — |

**⭐ 最佳实践**：**默认用随机短码消除发号器这一类故障；若必须用发号器（需要时间序），回拨 / 故障时让创建失败（503）而不是降级到会重号的方案，worker ID 由协调服务分配以保证「无状态扩缩容」成立；写库失败有界重试后返回错误，客户端靠长链幂等（问题 5）避免重试产生第二条短链；缓存故障直落 DB 并记熔断，DB 故障只服务缓存命中。** 理由：短链的写入量只有 1160/s，发号器带来的全部复杂度（第七章的时钟、机器号、号段）在默认方案下都可以省掉；如果非要有序，「宁可失败不可重复」是 ID 语义的底线，因为重复 ID 意味着一条短链覆盖另一条——印在海报上的链接会指向别人的页面。适用前提：读路径有缓存且命中率够高（问题 4 的 90% 是假设）；DB 故障期间 miss 返回 503 是可接受的降级。

**伪代码**（写路径韧性；读路径见问题 6）：

```text
函数 创建短链(长链, 用户):
    已有 := 查重(长链, 用户); 若 已有 非空: 返回 已有              # 幂等：重试不产生第二条
    重试 := 0
    当 重试 < 3:
        若 配置.短码模式 == "随机": 候选 := 随机短码(7)
        否则:
            尝试: id := 本地发号器.下一个()                      # 进程内库
            捕获 回拨或溢出: 返回 503 "发号不可用" + Retry-After   # 宁可失败，不降级到本地自增
            候选 := base62(id)                                  # Snowflake 级 id 会是 11 位
        尝试:
            行 := INSERT … ON CONFLICT DO NOTHING RETURNING *     # 超时 100ms，重试 1 次
        捕获 数据库超时:
            若 已重试 1 次: 返回 503 "请稍后重试"                   # 有界失败；客户端重试会走幂等查重
            继续重试
        若 行 非空:
            若 缓存可用: 回填(候选 → 长链); 删负缓存(候选)         # 缓存写失败只记日志
            返回 201 + 行.short_url
        重试 += 1                                                # 唯一键冲突
    返回 500
```

**延伸阅读**：[第七章 Q&A 问题 5「时钟回拨时谁来兜底」](Q&A-第七章.md)、[Martin Fowler CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html)（第一章已核）、[RFC 9110 §15.6.4 503](https://www.rfc-editor.org/rfc/rfc9110.txt)。

## 问题 9：全书性缺失——选型方法论：为什么是关系库？分片按什么分？

**书中在哪**：p.124「A better option is to store <shortURL, longURL> mapping in a relational database」；p.130「Database scaling: Database replication and sharding are common techniques」。

**问题是什么**：书说「存关系数据库」没给理由，说「分片」没说按什么分。这两个缺口连在一起会出大事：如果按**短码**分片，跳转是一次点查（好），但图 8-7 步骤 2「按长链查库」要问每一个分片（scatter-gather）；如果按**长链**分片，反过来跳转要广播。书的两张流程图恰好各用一种键——同一张表不可能同时按两个键分片。选型也是：短链的工作负载是「只按主键读、几乎不更新、不 join、不要复杂事务」，这是教科书式的 KV 负载；关系库的价值只剩「唯一约束」和「一条语句的原子插入」（问题 3）。

**图示审查**：图 8-8 只画一个 Database 圆柱，没有分片、没有副本；图 8-7 步骤 2（按长链）与图 8-8 ③（按短码）用的是两种键，书没注意到它们冲突。

**名词先看懂**：
- **分片键（shard key）**：决定一行落在哪个分片的列。每张表只能有一个；按别的列查就要广播或另建索引表。
- **scatter-gather**：不知道数据在哪个分片时问所有分片再合并。延迟 = 最慢的分片。
- **全局二级索引（GSI）**：DynamoDB 等按另一个键建的索引，本质是系统替你维护的「双写表」。
- **三问决策**（第一章 retro 沉淀的数据库选型方法论）：要不要事务 / 唯一约束？按什么键读？要不要二级索引？

**可选方案**：三类框架——**解决它**：关系库 + 唯一约束 + 按 short_url 分片 + 为幂等查重另建一张按 long_url_hash 分片的索引表（双写）；**绕开它**：不分片——用副本扛读、用更大磁盘扛写；把「按长链查」交给一个 KV 表（DynamoDB 条件写，第六章）；**消除它**：放弃服务端查重（问题 5 的 shlink 模式），表上只剩一个键，分片键就唯一了。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 不分片：关系库主从（半同步） | 业界通用（主流） | 36.5 TB 量级单集群；副本扛读；问题 4 反推 QPS 够 | 单集群上限（表大小 / 连接数）；恢复慢（问题 10） | 书的规模（10 年 3650 亿条）就够用 |
| 关系库按 short_url 哈希分片 + 幂等索引表按 long_url_hash 分片 | 业界通用（特定场景） | 双写两张表，跳转与查重各一次点查 | 两张表一致性（同一事务 / 同步复制）；删除要双删 | 超过单集群上限、要查重 |
| KV 库（DynamoDB / RocksDB 类）主表按短码 + GSI 按长链哈希 | 业界通用（主流） | 条件写 `AttributeNotExists` 做原子插入（第六章 LWT 条目） | GSI 最终一致（查重可能漏）；成本 | 云原生、要无限水平扩展 |
| 按长链分片、跳转广播 | 不推荐 | — | 读是写的 10 倍，广播打在最贵的路径上 | — |
| 范围分片 + 顺序 ID | 不推荐 | — | 写全落在最后一个分片（热尾）；与第五章「热 key」同病 | — |

**⭐ 最佳实践**：**书的规模下先不分片：关系库主从（半同步复制），理由是唯一约束和原子插入是碰撞 / 幂等处理的根基；真要分片时按 short_url 哈希分，幂等查重另建按 long_url_hash 分片的索引表（或 KV 库的 GSI），永远不要让跳转路径广播。** 理由：分片是为容量不是为了 QPS（问题 4 反推），而分片的代价恰好打在书的两条流程上——两条流程用两种键，分片必须二选一再补一张表。关系库 vs KV 的决策条件写明：需要唯一约束 + 原子插入 → 关系库（或支持条件写的 KV）；只按主键读且不要查重 → 任何 KV 都行；云上要免运维 → DynamoDB 类 + GSI。适用前提：半同步复制（第一章锚点：RPO = 0）。

**伪代码**（按短码分片 + 幂等索引表的双写）：

```text
函数 创建短链(长链, 用户):
    h := sha256(规范化(长链))
    已有 := 幂等表.按 long_url_hash=h 点查                     # 落在 hash(h) 分片
    若 已有 非空: 返回 已有.short_url
    候选 := 随机短码(7); 主分片 := hash(候选) % 分片数           # 跳转表按短码分片
    事务 {
        行 := 跳转表[主分片].INSERT … ON CONFLICT DO NOTHING RETURNING *
        若 行 为空: 抛 碰撞                                   # 回滚，外层重试
        幂等表.INSERT (long_url_hash=h, short_url=候选) ON CONFLICT DO NOTHING
        若 幂等表.受影响行数 == 0: 抛 他人已先创建               # 回滚跳转表；改取幂等表里的那条
    }
    捕获 碰撞 或 他人已先创建: 重试计数 += 1; 若 ≥ 3: 返回 500; 否则 重来
    返回 行.short_url

函数 跳转(短码):
    行 := 跳转表[hash(短码) % 分片数].点查(短码)              # 一次点查，不广播
    若 行 为空: 返回 404                                      # 失败路径：分片不可达 → 503
```

**延伸阅读**：[第一章 Q&A 数据库选型](Q&A-第一章.md)、[第六章 Q&A DynamoDB 条件写](Q&A-第六章.md)、[DynamoDB ConditionExpression](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ConditionExpression.html)（正文 JS 渲染未抓到原话，未核实）。

## 问题 10：全书性缺失——备份与恢复：印在海报上的链接改不了

**书中在哪**：p.130「Availability, consistency, and reliability … We discussed them in detail in Chapter 1」；p.129 图 8-8 的 Database。

**问题是什么**：书用一句「见第一章」带过。短链的备份有一个别的系统没有的特点：**短码一旦印在海报、二维码、短信里就收不回来**，映射表是这个世界上唯一能把它还原成目标地址的东西——丢了不是「功能不可用」，是「几亿个已经发出去的链接永久失效」。所以 RPO 必须是 0：上次备份之后创建的所有短链都必须能恢复。具体有四个缺口：① 全量备份 + 每日导出不够，备份到故障之间的短链会丢——要 binlog 时间点恢复（PITR）；② 3650 亿行的全量恢复要数小时到数天，期间所有 miss 都 404——恢复方案要考虑「用副本顶上」而不是「从备份重建」；③ 恢复后计数器 / 发号器状态要对齐（第七章问题 8）：如果用自增且从旧快照恢复，计数器倒退会发出重复 ID；④ 恢复后负缓存和布隆过滤器里可能有过期的「不存在」记录，必须清掉或重建。

**图示审查**：图 8-8 只有一个 Database 圆柱，没有副本、没有备份；图 8-7 的发号器黑盒没有「恢复后状态从哪来」。

**名词先看懂**：
- **RPO / RTO**（第一章已收）：最多丢多少数据 / 故障后多久恢复。本章 RPO = 0。
- **PITR**（Point-In-Time Recovery，时间点恢复）：全量备份 + 重放日志到指定时刻。
- **半同步复制**（第一章已收）：主写完等至少一个从库 ack（默认 AFTER_SYNC 不丢已提交事务），RPO = 0。
- **烧号 / 空洞**：第七章「趋势递增 vs 单调递增 vs 无空洞」——短链允许空洞，不允许重复。

**可选方案**：三类框架——**解决它**：半同步复制 + binlog PITR + 定期恢复演练；**绕开它**：恢复时发号器从 `MAX(id)` 之上起步（第七章问题 8 的做法）；用副本顶替而不是从备份重建；**消除它**：这一项消除不了——短码不能再生，映射表丢了就是丢了。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| 半同步复制 + binlog PITR + 每月恢复演练 | 业界通用（主流） | 从库实时顶；故障后重放 binlog 到故障前一秒 | binlog 存储；半同步写延迟 + 一次往返 | 所有短链服务 |
| 每日全量导出到对象存储 | 过渡方案 | 作为 PITR 的基底 + 误删的保险 | 单独用 RPO 最多 24 h | 辅助手段 |
| 从备份重建主库 | 不推荐 | 3650 亿行要数小时到数天 | 期间 miss 全 404 | 只在没有副本时 |
| 发号器从旧快照恢复 | 不推荐 | — | 计数器倒退 → 重复 ID → 覆盖 | — |

**⭐ 最佳实践**：**半同步复制（RPO = 0）+ 每日全量 + binlog PITR + 每月从备份恢复到临时环境抽样比对；恢复后第一步核对 `MAX(id)` 并把计数器推到其上、清空负缓存、重建布隆过滤器。** 理由：印出去的链接决定了 RPO = 0 不是「尽量」而是「必须」；半同步复制让主库故障时从库直接顶上（RTO 分钟级），PITR 处理「主库和从库同时坏」和「误删」两种情况；发号器对齐是第七章问题 8 的同一件事。适用前提：binlog 保留期 ≥ 你愿意承受的最长故障发现时间（本文假设 7 天）。

**伪代码**（恢复流程）：

```text
函数 恢复(目标时刻 t):
    选最新从库 S; 若 S.延迟 > 可接受: 从全量备份重建到 t-Δ，再重放 binlog 到 t   # PITR
    提升为主; 标记只读直到校验完成
    max_id := SELECT MAX(id) FROM url; 失败: 中止并报警                      # 失败路径：表损坏
    发号器.设置计数器(max_id + 余量 1_000_000)                                 # 第七章问题 8：只能向前
    清空所有负缓存键("neg:*")                                               # 旧「不存在」可能已失效
    重建布隆过滤器(若启用)                                                    # 437 GB，后台跑
    抽样 1000 条: 缓存里的长链 == 库里的长链; 不一致: 逐出该键                 # 副本延迟留下的脏缓存
    切换写流量; 取消只读; 记录 RTO 实际值
```

**延伸阅读**：[第一章 Q&A「主从复制 / 半同步」](Q&A-第一章.md)、[第七章 Q&A 问题 8](Q&A-第七章.md)、[PostgreSQL PITR](https://www.postgresql.org/docs/current/continuous-archiving.html)（链接未抓正文，未核实）。

## 问题 11：全书性缺失——序列化边界：BIGINT 过 JSON、大小写敏感的短码、会截断的长 URL

**书中在哪**：图 8-4 `id (auto increment)`；表 8-4 `id = 2009215674938`；p.119「characters (a-z, A-Z)」；p.120「Assume average URL length is 100」。

**问题是什么**：§11 候选第五项「序列化边界」要求对每个对外传输的数字 / 标识字段问「客户端能精确表示吗」。本章三个字段各踩一个坑。① **`id`**：表 8-4 的 2009215674938 < 2^53 没事，但第七章的 Snowflake ID 约 1.25×10^18 > 2^53 ≈ 9.0×10^15——经 JSON 数字传到浏览器会被取整（RFC 8259 §6：「numbers that are integers and are in the range [-(2^53)+1, (2^53)-1] are interoperable」）。书的公开接口只返回 shortURL 字符串所以没事，但管理接口、导出、点击统计都会带 id。② **短码大小写**：书说字符集含 `a-z` 和 `A-Z`，即 `zn9edcu` 与 `ZN9EDCU` 是两条不同的链接。URL 的 host 不区分大小写、路径区分（RFC 3986 §6.2.2.1：「the scheme and host are case-insensitive … The other generic syntax components are assumed to be case-sensitive」）——用户看到 `TinyURL.COM/ZN9EDCU` 会以为整条都不区分。印刷体大写、手机自动大写、口播、OCR 都会把 `a` 变 `A`。③ **长 URL 长度**：书按「平均 100 字节」估算，列类型若跟着均值定成 `VARCHAR(255)`，超过的 URL 会被**静默截断**——跳到一个错地址，用户还以为短链坏了。浏览器能接受 2 MB（Chromium `kMaxURLChars = 2 * 1024 * 1024`），服务端要定一个上限并拒绝而不是截断。

**图示审查**：图 8-4 没有列类型与长度；`shortURL` 没有标明 collation（大小写敏感与否）；表 8-4 的 id 恰好小于 2^53，掩盖了问题。

**名词先看懂**：
- **MAX_SAFE_INTEGER / JSON 大数失真**（第七章已收）：JS 只能精确表示 ±(2^53 − 1)。
- **collation（排序规则）**：数据库比较字符串时「算不算相等」的规则；`utf8mb4_bin` 区分大小写，`utf8mb4_general_ci` 不区分。短码列必须是前者，否则 `zn9edcu` 和 `ZN9EDCU` 插不进两条。
- **静默截断**：非严格模式下超长字符串被截断后只给警告——与问题 3 的 `INSERT IGNORE` 同一类「降级掩盖真错误」。
- **`Location` 头**：值必须是合法的 URI 引用（RFC 3986）；含非 ASCII 字符要百分号编码，含控制字符会被当成头注入（OWASP：「Reject userinfo and ambiguous input」）。

**可选方案**：三类框架——**解决它**：id 序列化为字符串、短码列用 binary collation、长链 `TEXT` + 应用层上限；**绕开它**：换成大小写不敏感的字母表（base36 / Base32）多一位；**消除它**：对外接口不传 id（只传短码字符串），id 只做内部主键。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| id 走 JSON 时序列化为字符串 | 业界通用（主流） | `"id": "2009215674938"`；或干脆不传 id | 客户端要按字符串处理 | 所有带 64 位 ID 的 API（第七章同结论） |
| 短码列 `_bin` collation + 文档明说「区分大小写」 | 业界通用（主流） | `short_url VARCHAR(16) COLLATE utf8mb4_bin UNIQUE` | 用户侧可能输错大小写 | base62 方案 |
| base36 / Crockford Base32 + 8 位 | 业界通用（主流） | 多一位换大小写不敏感 | 多一位；余量变窄（问题 4） | 会离开屏幕的短链 |
| 长链 `TEXT` + 上限 8 KB（假设）+ 超限 400 | 业界通用（主流） | 存全、校验长度、不截断 | 行变长、溢出页 | 所有短链服务 |
| `VARCHAR(255)` + 非严格模式 | 不推荐 | — | 静默截断 → 跳错地址 | — |
| 按原始字符串拼 `Location` | 不推荐 | — | 非 ASCII / 控制字符 → 头注入 | — |

**⭐ 最佳实践**：**对外只传短码字符串，id 若必须出现就序列化为字符串；短码列用 binary collation 并在产品层面决定「区分大小写」还是「换 base36 多一位」；长链用 `TEXT` 存全、应用层设上限（本文假设 8 KB）并返回 400 而不是截断；`Location` 用标准解析器输出的规范 URL。** 理由：三个边界都是「数据离开数据库那一刻」的问题——id 出 JSON、短码出 URL、长链出 `Location` 头，每一处都是信任边界，边界上的规则是「要么完整要么拒绝，不要静默改写」。适用前提：8 KB 是本文假设（书均 100 B、浏览器上限 2 MB，中间取一个服务端能承受的值）。

**伪代码**（API 响应序列化 + 边界校验）：

```text
函数 序列化(行):
    返回 {
        "id": 字符串(行.id),                 # 不是数字：Snowflake 级 id > 2^53（RFC 8259 §6）
        "shortUrl": 配置.域名 + "/" + 行.short_url,
        "longUrl": 行.long_url,              # 原样，不截断
        "createdAt": ISO8601(行.created_at)
    }

函数 校验长度(长链):
    若 字节长度(长链) > 8192: 返回 400 "URL too long"     # 假设上限；不是 2 MB——那是浏览器上限
    若 长链 含 控制字符 或 换行: 返回 400                  # Location 头注入
    若 长链 含 非ASCII: 长链 := 百分号编码(长链)             # RFC 3986 §2.1，存编码后的规范形式
    返回 长链
```

**延伸阅读**：[RFC 8259 §6](https://www.rfc-editor.org/rfc/rfc8259.txt)、[RFC 3986 §6.2.2](https://www.rfc-editor.org/rfc/rfc3986.txt)、[Chromium url_constants.h](https://raw.githubusercontent.com/chromium/chromium/main/url/url_constants.h)、[MDN MAX_SAFE_INTEGER](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER)。

## 问题 12：API 契约——`GET api/v1/shortUrl` 不是真实接口，返回值和错误格式书都没说

**书中在哪**：p.121「API Endpoints」：`POST api/v1/data/shorten`（request `{longUrl}`，return shortURL）；`GET api/v1/shortUrl`（Return longURL for HTTP redirection）。

**问题是什么**：书的两个端点有三处与真实短链服务不符。① **跳转接口写错了**：真实跳转是 `GET https://tinyurl.com/{短码}`——短码就在短域名的路径里，不是 `/api/v1/shortUrl`（图 8-1 的截图自己就是 `GET https://tinyurl.com/qtj5opu`）。② **返回值是裸字符串**：`return shortURL` 没说是 JSON 还是纯文本、状态码是 200 还是 201；客户端拿不到 longUrl 回显、拿不到 id、拿不到过期时间。③ **没有错误契约**：长链非法回 400 还是 422？短码不存在回 404 还是 410？限流回 429 带不带 `Retry-After`？错误体什么格式？这些在第四章（429）、本章问题 6（404 / 410）都有答案，书的 API 节一个都没接上。还有两个参数缺口：没有鉴权头（问题 7），没有自定义别名 / 过期时间参数（问题 5）。

**图示审查**：图 8-2 的时序图是「访问短链 → 301 → 访问长链」，与书的 `GET api/v1/shortUrl` 对不上；图 8-1 的真实请求行是 `GET https://tinyurl.com/qtj5opu`。书自己的两张图都不是它写的 API。

**名词先看懂**：
- **201 Created**：创建成功的标准状态码，响应应带 `Location` 头指向新资源。
- **Problem Details（RFC 9457，废止 7807）**：出错时的标准 JSON 格式 `application/problem+json`（`type` / `title` / `status` / `detail`），客户端用一种格式解析所有错误。
- **`Idempotency-Key`**：IETF 草案（draft-09）里的请求头，客户端生成一个键、服务端保证同键只执行一次。第一章「Stripe 幂等键」是同一思路的现成实现。
- **404 vs 410**：问题 6。**429 + `Retry-After`**：第四章。

**可选方案**：三类框架——**解决它**：按 REST 约定补齐方法、路径、状态码、错误体；**绕开它**：把契约交给 API 网关 / OpenAPI 生成，避免手写不一致；**消除它**：跳转根本不走「API」——它是网站路由，不要 `/api` 前缀、不要版本号（印出去的链接改不了版本）。

| 方案 | 是否业界通用 | 做法 | 代价或限制 | 适用场景 |
|---|---|---|---|---|
| `POST /v1/shorturls` → 201 + JSON body + `Location`；`GET /{code}` → 301 / 302 / 404 / 410；错误用 RFC 9457 | 业界通用（主流） | 跳转是网站路由不是 API；创建是 API | 两套路径风格并存（本来就该如此） | 所有短链服务 |
| 返回裸字符串 + 200（书的写法） | 不推荐 | — | 客户端无法区分错误；拿不到元数据 | — |
| `GET /api/v1/shortUrl`（书的写法） | 不推荐 | — | 短码必须在路径里才够短；真实产品都不是这样 | — |
| `Idempotency-Key` 头 | 业界通用（特定场景） | 草案；或用第一章 Stripe 式实现 | 多一层存储 | 创建接口要防客户端重试 |

**⭐ 最佳实践**：**创建：`POST /v1/shorturls`，请求 `{longUrl, customSlug?, expiresAt?}`，鉴权 + 按 key 限流（问题 7），成功 201 + `Location` + JSON `{id(字符串), shortUrl, longUrl, createdAt, expiresAt}`；跳转：`GET /{code}` 不带 `/api`、不带版本，成功 301 + `Location`（问题 1），从未存在 404、过期 / 禁用 410（问题 6）；所有错误用 RFC 9457 的 `application/problem+json`。** 理由：跳转路径是要被印在海报上的，它越短越好、永不变动——所以它不是 API，不该继承 API 的前缀和版本；创建才是 API，要按 REST 约定给状态码和错误体。书的参考 [1] restapitutorial.com（curl 200）讲的就是这套约定，书自己的两个端点却没按它写。适用前提：短域名与 API 域名可以是同一个（`tinyurl.com/abc` 是跳转、`tinyurl.com/v1/shorturls` 是创建），保留字要排除（问题 5）。

**伪代码**（两个端点的契约；实现见问题 3 / 6 / 7）：

```text
POST /v1/shorturls
  请求头: Authorization: Bearer <token>
  请求体: {"longUrl": "https://…", "customSlug"?: "promo-2026", "expiresAt"?: "2027-01-01T00:00:00Z"}
  201 → 头 Location: https://tinyurl.com/promo-2026
        体 {"id": "2009215674938", "shortUrl": "https://tinyurl.com/promo-2026", "longUrl": "https://…", "expiresAt": …}
  400 → problem+json {"title": "Invalid URL", "detail": "scheme must be http or https"}     # 校验失败
  401 → problem+json {"title": "Unauthorized"}                                              # 无 / 错 token
  409 → problem+json {"title": "Slug already in use"}                                       # 自定义别名被占（失败路径）
  429 → 头 Retry-After: 60; problem+json {"title": "Rate limited"}

GET /{code}            # 跳转不是 API：无前缀、无版本
  301 → 头 Location: <longUrl>; Cache-Control: no-store
  404 → 从未存在;  410 → 过期 / 禁用;  503 → 头 Retry-After: 2（依赖故障）
```

**延伸阅读**：[RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.txt)、[RFC 9110 §15.3.2 201 Created](https://www.rfc-editor.org/rfc/rfc9110.txt)、[REST API Tutorial](https://www.restapitutorial.com/index.html)（书的参考 [1]）。

## 60 分钟口述脚本

按第三章四步框架给时间盒。原则：先画框再深潜；每一步先说假设再说结论；两个 deep dive 一个给「怎么生成」一个给「怎么读」。

| 时间 | 步骤 | 说什么 / 画什么 |
|---|---|---|
| 0–5 分钟 | 澄清 | 问六个问题：① 读写比多少（书假设 10:1）？② 短码多长、字符集要不要区分大小写、会不会印到线下？③ 短链能不能删改 / 过期 / 自定义别名？④ 两个用户缩同一个 URL 要不要同一个短码？⑤ 要不要点击统计（决定 301 还是 302、要不要回源）？⑥ 公开创建还是登录创建？面试官不答就自己定假设并说出口 |
| 5–10 分钟 | 估算 | 写 1160 / 11,600 QPS；3650 亿条；**36.5 TB**（说一句「书这里多乘了一次 10 年」）；n = ⌈log₆₂(3650 亿 × 10)⌉ = 7；结论一句：「单集群装得下，机器数由容量定不由 QPS 定」 |
| 10–20 分钟 | 高层图 | 画五个框：Client → LB → Web（无状态 ×N）→ Cache（Redis）→ DB（主从）。两条流程各画一遍：创建 = 校验 → 规范化 → 查重 → 随机短码 → 原子插入；跳转 = 查缓存 → 查库 → `301 + Location`。先说「跳转路径不是 API，是网站路由」 |
| 20–35 分钟 | deep dive ①：短码怎么生成 | 三方案各一句：哈希截断（同链同码，但 CRC32 位宽不够、碰撞在 188 万条后变常态）、顺序计数器 + base62（书选的，可枚举、Snowflake 要 11 位）、**随机短码 + 唯一键（默认，shlink 就这么做）**。再说碰撞处理：「唯一约束 + `INSERT … ON CONFLICT DO NOTHING RETURNING` 一条语句，有界重试 3 次，不做先查后插」 |
| 35–45 分钟 | deep dive ②：读路径 | cache-aside 回填 + 负缓存 60 s + singleflight + 写时回填；404 给从未存在、410 给过期；DB 超时 503、缓存挂直落 DB。补一句 301 / 302：「状态码按语义选，缓不缓存用 `Cache-Control` 控制，tinyurl 发 301 却 `no-store`」 |
| 45–52 分钟 | 没时间也得的三个点 | 安全：登录创建 + scheme 白名单 + 黑名单 + 不可枚举短码；韧性：发号器故障宁可 503 不降级到本地自增；备份：RPO = 0（链接印出去就收不回）+ 半同步 + PITR |
| 52–58 分钟 | 被追问时的备胎 | 分片：按短码分 + 幂等表按长链哈希分，不让跳转广播；布隆过滤器：写路径不用，读路径快速拒绝，3650 亿条要 437 GB；字母表：会离开屏幕就 base36 多一位 |
| 58–60 分钟 | 收尾 | 一句复述（「随机短码 + 关系库唯一约束 + cache-aside 读路径 + 301」）+ 三个权衡（统计 vs 负载、共享 vs 隐私、顺序 vs 随机）+ 一句「我会先做不分片的主从，容量到了再按短码分」 |

卡住时的口诀（第三章问题 6）：挑「读写关键路径上、面试官暗示过、自己最熟」的交集；答不上就给两个方向请面试官指一个。

## 最佳实践速查表

| 场景 | 用什么 | 关键参数 / 动作 | 来源 |
|---|---|---|---|
| 跳转状态码与缓存 | `301` + `Cache-Control` 按产品定 | 要统计 `no-store`；要省负载 `max-age=60` 起；302 只在目标会变时 | RFC 9110 §15.4.2 / RFC 9111 §5.2.2 / tinyurl 实测 |
| 短码生成 | 随机短码（CSPRNG + base62，7 位） | 重试率 ≈ 负载率 α；超 1% 扩位 | shlink functions.php / 本文计算 |
| 需要「同链同码」 | 长链规范化 + SHA-256 哈希列唯一索引 | RFC 3986 §6.2；共享与否按产品 | YOURLS / shlink `findIfExists` |
| 需要时间序 | 计数器 + 加扰（Sqids）或 Snowflake 进程内库 | Snowflake → base62 11 位；回拨宁可 503 | Sqids README / 第七章 |
| 碰撞 / 并发 | `INSERT … ON CONFLICT DO NOTHING RETURNING` + 有界重试 3 | 不先 SELECT 再 INSERT；MySQL 用 `INSERT IGNORE` 注意它降级所有错误 | PostgreSQL / MariaDB |
| 布隆过滤器 | 只放读路径做快速拒绝 | 3650 亿条 @ 1% ≈ 437 GB；可删除换 Cuckoo filter | RedisBloom / cuckoofilter |
| 读路径 | cache-aside + 负缓存 60 s（创建时删）+ singleflight + 写时回填 | 404 / 410 分开；DB 超时 503 + Retry-After | 第一章 / RFC 9110 §15.5 |
| 创建安全 | 登录 / API key + 按 key 限流 + scheme 白名单 + 黑名单 | IP 限流只在可信边缘层用 `CF-Connecting-IP` | OWASP / Cloudflare |
| 选型 / 分片 | 不分片的关系库主从；要分按短码哈希 + 幂等表按长链哈希 | 跳转永不广播 | 本文 / 第一章三问 |
| 备份 | 半同步 + 每日全量 + PITR + 恢复后对齐 `MAX(id)` | RPO = 0；清负缓存、重建布隆 | 第一章 / 第七章问题 8 |
| 序列化 | id 字符串化；短码 `_bin` collation；长链 `TEXT` + 上限 8 KB 返回 400 | 不截断、不静默改写 | RFC 8259 §6 / Chromium |
| API 契约 | `POST /v1/shorturls` → 201 + JSON；`GET /{code}` → 301/404/410；RFC 9457 错误体 | 跳转路径无 `/api` 无版本 | RFC 9457 / RFC 9110 |

## 第二遍重读

### 每题的漏网方案（第一版没想到的）

| # | 漏网方案 | 类别 | 第一版的缺口 |
|---|---|---|---|
| 1 | `307 / 308`「不许改方法」——对 GET 无差别但面试提一句加分 | 解决 | 只写了 301 / 302 |
| 2 | Sqids 的「同输入多输出」（黑名单变化）说明加扰计数器不能当哈希用 | 绕开 | 第一版把加扰当成哈希的替代 |
| 3 | Cuckoo filter（可删除）；布隆过滤器放读路径不放写路径 | 绕开 | 第一版跟着书把布隆过滤器放在写路径 |
| 4 | 按需增长（1 位起发）= 100% 空间利用但只能顺序分配 | 消除 | 只算了固定 7 位 |
| 5 | 「不共享」作为隐私默认值（shlink 默认）；客户端幂等键 | 消除 | 第一版默认共享 |
| 6 | 边缘缓存 301（放弃部分统计） | 绕开 | 第一版只在源站想 |
| 7 | 边缘 WAF / Bot Management；插页预览 | 绕开 | **整类缺失**：第一版把安全只当源站校验 |
| 8 | 号段模式（DB 短暂不可用时用内存段） | 绕开 | 第一版只写了随机与 Snowflake |
| 9 | KV 库 GSI（系统替你双写） | 绕开 | 第一版只写了手写双表 |
| 10 | 用副本顶替而不是从备份重建 | 绕开 | 第一版只写了 PITR |
| 11 | 对外不传 id（只传短码） | 消除 | 第一版只写了「id 字符串化」 |
| 12 | 跳转路径「不是 API」——无前缀无版本 | 消除 | 第一版只改了路径没说为什么 |

### 我还没想透的问题

1. **tinyurl 的短码到底怎么生成的**：两个样本（`qtj5opu` / `22cjcg9l`）都是小写 + 数字，7 位变 8 位——是 base36 随机、哈希小写化，还是别的？没有可达的官方说明。bit.ly 需登录才能创建，跳转头没抓到。
2. **哈希截断方案有没有真实使用者**：书说「straightforward solution」，可达的开源实现（YOURLS / shlink）都没用。是生产里真的没人用，还是我没找到？这决定方案表里它该标「特定场景」还是「过渡方案」。
3. **「同链同码」的隐私风险到底多大**：理论上拿到长链就能反查短码，再看公开统计；但真实产品的统计页是否按短码公开（tinyurl 有 `/preview.php?c=`）、是否有访问控制，没查。
4. **随机短码 + B-tree 的页分裂**：随机主键导致插入点分散、页分裂比顺序主键多；对 1160 写/秒这不是问题，但量大时的「随机 vs 顺序」存储代价没量化。
5. **base36 / Base32 的「多一位」用户感知**：8 位 vs 7 位在口播 / 印刷场景的出错率有没有数据？只找到了字母表的「易混字符」理由，没找到出错率实验。
6. **负缓存与「创建后立刻访问」的竞态**：创建时删了负缓存键，但删之前另一个请求可能刚写进去——「删 → 回填」的顺序是否能完全消除？可能需要回填后用 `SETNX` 覆盖负缓存。伪代码里的顺序是对的方向，没验证极端时序。
7. **ClickHouse 类列存做点击统计的延迟 / 成本**：问题 1 的「统计走异步队列」只画了投递，没算 11,600 事件/秒的下游成本。
8. **分片后「我的短链」列表**：按短码分片后，按 `user_id` 列出短链要广播或另建按 user 分片的索引表——第三张表。问题 9 只处理了长链查重那一张。

## 附录 A：数字与来源

| 数字 | 值 | 来源 / 性质 |
|---|---|---|
| 1 亿 / 天、读写 10:1、10 年、平均 100 B | 书的假设 | 本书 p.120 |
| 1160 / 11,600 QPS | 复算 1157.4 / 11,574 | 本书 p.120；四舍五入 |
| 3650 亿条 | 1 亿 × 365 × 10 | 本书 p.120 |
| **36.5 TB**（书 365 TB） | 3650 亿 × 100 B | 独立复算；书多乘一次 10 年 |
| 62^1…62^7 | 62 / 3,844 / 238,328 / 14,776,336 / 916,132,832 / 56,800,235,584 / 3,521,614,606,208 | 表 8-1；Python 复算一致 |
| √(62^7) ≈ 188 万、1.1 天 | 50% 碰撞概率的条数 / 1160 写/秒下到达时间 | 本文计算（第七章生日界公式） |
| 负载率 10.4% | 3650 亿 ÷ 62^7 | 本文计算 |
| CRC32 = 32 位 ≈ 43 亿；16^7 ≈ 2.7 亿 | 都 < 3650 亿 | 本文计算；RFC 1952 §2.3.1 |
| Snowflake 级 ID ≈ 1.25×10^18 → base62 11 位 | 以 2020-04 Twitter 纪元估 | 本文计算（第七章 IdWorker 布局） |
| 示例 ID 2009215674938 → zn9edcu；右移 22 位 = 479034 ms | 复算一致；作为 Snowflake 是纪元后 8 分钟 | 表 8-4；本文计算 |
| 布隆过滤器 437 GB @ 1% / 656 GB @ 0.1% | m/n = −ln p / (ln 2)² | 本文计算；RedisBloom 参数语义 |
| 行 ≈ 165 B、主本 60 TB、60 台 | id 8 + 短码 7 + 长链 100 + 开销 25 + 索引 26；2 TB / 台 × 2 份 | **本文假设** |
| 90% 缓存命中、5000 查询/秒、8 KB 长链上限、重试 3 次、负缓存 60 s、缓存 24 h | — | **本文假设** |
| Redis 约 18 万 SET/s；同机房 ~0.5 ms | 第一章锚点（50 并发、3 字节值、无 pipeline） | Q&A-第一章 L117 / L105 |
| tinyurl 2020：301 + `max-age=0, no-cache, private` + DYNAMIC；2026：301 + `no-store, no-cache, must-revalidate` + MISS | 图 8-1 截图目视 + OCR；2026-12-31 实测 | 本书 p.121；`notes/sources/第八章/tinyurl-redirect-headers-2026-12-31.txt` |
| `2606:4700::/32` = Cloudflare | 官方 IP 列表 | cloudflare.com/ips-v6 |
| shlink 默认 5 位 / 最小 4 位；YOURLS 默认 base36 | `config/constants.php`；`user/config-sample.php` | GitHub 源文件 |
| Chromium `kMaxURLChars = 2 * 1024 * 1024` | 浏览器上限 | url_constants.h L71 |

## 附录 B：未核实清单（本机不可访问或未抓到正文，未进正文结论）

- Chrome 移除 `expect-ct` 头的时间（blog.google 不可达）——只在图示审查里作旁证提了一句「已过时」，不给年份。
- Google Safe Browsing API 条款（developers.google.com 不可达）；OpenPhish / URLhaus 只确认站点可达，未抓 API 文档。
- bit.ly 短链跳转的实际响应头（创建需登录；首页 302 不是短链跳转）；is.gd 本机 000。
- NIST 弃用 SHA-1 的年份（csrc.nist.gov 未抓）。
- IE 2083 字符 URL 上限（Wikipedia 不可达）。
- Wikipedia「Bloom filter」（书的参考 [2]，不可达）——用 RedisBloom 文档替代。
- `Idempotency-Key` 草案条文（datatracker 可达，只确认 draft-09 标题，未引条文）。
- DynamoDB `AttributeNotExists` 原话（页面 JS 渲染抓不到正文）——引用第六章 GLOSSARY 条目。
- MySQL `INSERT IGNORE` 官方语义（dev.mysql.com 403）——用 MariaDB KB 替代，同名关键字。
- PostgreSQL PITR 文档（continuous-archiving）——链接未抓正文。
- tinyurl 短码生成算法——两个样本不足以断言。
