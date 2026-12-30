# 第四章查证 ③：HTTP 响应契约、放哪一层、限流器自身容量、排队与背压

> 查证日期：2026-12-30。本文只查事实，不写分析文档。
> 链接状态：✅ 已抓取正文；🔍 仅 HTTP 200 未读正文；⚠️ 未核实。
> 书中位置：PDF p.52–54（放哪层）、p.54（429）、p.63–65（headers、图 4-13 队列）、p.68–69（wrap-up）。

---

## 1. 429 与 Retry-After：标准怎么写

- ✅ [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585)（2012-04，Standards Track）§4：「The 429 status code indicates that the user has sent too many requests in a given amount of time ("rate limiting"). The response representations SHOULD include details explaining the condition, and **MAY include a Retry-After header** indicating how long to wait before making a new request.」示例 `Retry-After: 3600`。「Responses with the 429 status code MUST NOT be stored by a cache.」
- ✅ RFC 6585 §7.2 安全考量：「When a server is under attack or just receiving a very large number of requests from a single party, responding to each with a 429 status code will consume resources. Therefore, servers are not required to use the 429 status code; when limiting resource usage, it may be more appropriate to **just drop connections**, or take other steps.」
- ✅ [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) §10.2.3：「Servers send the "Retry-After" header field to indicate how long the user agent ought to wait before making a follow-up request. When sent with a 503 (Service Unavailable) response, Retry-After indicates how long the service is expected to be unavailable」「Retry-After = HTTP-date / delay-seconds」「delay-seconds = 1*DIGIT」。
- ✅ [MDN 429](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429)（2026-06-22 更新）：「A Retry-After header may be included to this response to indicate how long a client should wait before making the request again」；规范引用 RFC 6585 §4。
- 书 p.64 的三个头 `X-Ratelimit-Remaining` / `X-Ratelimit-Limit` / `X-Ratelimit-Retry-After` 全是非标；标准里叫 `Retry-After`，不叫 `X-Ratelimit-Retry-After`。

## 2. IETF RateLimit 头草案：2026 年仍是草案

- ✅ [draft-ietf-httpapi-ratelimit-headers-12](https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)：状态「Active Internet-Draft (httpapi WG)」，Last updated 2026-11-20，Expires 24 May 2027，「Intended RFC status: (None)」。**不是 RFC，不能当标准引用**。
- 字段形态（附录示例）：`RateLimit: "default";a=0;w=50`（a=remaining 可用额度，w=window 剩余秒数）；`RateLimit-Policy: "basic";q=100;w=60`（q=limit）。
- 草案列出现状混乱：「Commonly used header field names are: X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset」，且 X-RateLimit-Reset 语义各异（秒 / 毫秒 / UNIX 时间戳 / HTTP 日期），不同实现拼法不同（X-RateLimit vs X-Rate-Limit）。书里的 `X-Ratelimit-Retry-After` 连「常用」清单都没进。
- FAQ #6：「A semantic way to limit concurrency is to return **503 + Retry-After** in case of resource saturation… A problematic way to limit concurrency is connection dropping, especially when connections are multiplexed (e.g., HTTP/2)」。
- FAQ #7：剩余额度 >0 不代表未来请求一定被服务。
- 草案 A.1.3：限流头也可用于「limiting concurrency, advertising limits that are lower than the usual ones in case of saturation」——与背压相关。
- ✅ Kong 已按草案发头：「The headers RateLimit-Limit, RateLimit-Remaining, and RateLimit-Reset are based on the Internet-Draft… may change」；429 时另发 `Retry-After`；JSON body `{ "message": "API rate limit exceeded" }`。
- ✅ Envoy rate limit filter：「When enable_retry_after_header is enabled and the filter enforces a 429 response, the response includes Retry-After using the delay-seconds form… clamped to at least one second… disabled by default」。
- ✅ nginx limit_req：`limit_req_status` **默认 503**，不是 429。
- ✅ Stripe：「you should decide if you want HTTP 429 (Too Many Requests) or HTTP 503 (Service Unavailable) and what is the most accurate depending on the situation」；其 fleet usage load shedder 对非关键请求返回 503。
- ✅ AWS API Gateway：超过速率返回 429。
- ✅ Shopify：「The recommended backoff time is one second」；「Your code should stop making additional API requests until enough time has passed to retry」。

## 3. 放哪一层：gateway vs library vs 分层

- 书 p.52–53：4 条「guidelines」全是看情况。
- ✅ AWS API Gateway 四层限流与生效顺序：「1. Per-client or per-method throttling limits… 2. Per-method throttling limits that you set for an API stage 3. Account-level throttling per Region 4. AWS Regional throttling」——每层不能高于上一层。
- ✅ Envoy + Lyft ratelimit 架构：Envoy 作为网关过滤器调用独立 ratelimit 服务（gRPC），服务「reads the configuration from disk via runtime… composes a cache key, and talks to the Redis cache」；规则按 domain + descriptor 组织（即书 p.63 引用的 Lyft 格式）；支持 `shadow_mode`。
- ✅ Cloudflare：在边缘做限流，「their origin servers are not bothered by excessive traffic or layer 7 attacks… the performance and memory cost of rate limiting is offloaded to the edge」；计数维度不止 IP：IP、NAT 支持、Query、Host、Headers、Cookie、ASN、Country、Path、JA3/JA4 指纹、JSON 字段、Body、Custom。
- ✅ Cloudflare 博客对比 nginx 本地限流：「if the incoming requests are spread across a large number of servers, this doesn't work any more」→ 需要 Lua + 集中存储。
- 书 p.69 wrap-up：客户端限流「client is an unreliable place… requests can easily be forged」（p.52）。

## 4. 限流器自身的容量：每个请求多一次往返

- ✅ Kong 博客：「even checking a fast data store like Redis would result in **milliseconds of additional latency** for every request」。
- ✅ nginx：每个 key 状态 128 B（64 位平台），1 MB 共享内存约 8 千个状态。
- ✅ Cloudflare 博客：单域 400,000 req/s 攻击；「the increment jobs are run asynchronously without slowing down the requests」。
- ✅ Lyft README：Local Cache 缓存「over-the-limit」key；两 Redis 实例分担 per-second 与其他窗口。
- ✅ Kong throttling FAQ：「the average memory consumption of each open connection is around 220 KB」（nginx 头缓冲 32 KB + 内核 TCP 缓冲约 200 KB）；「Configuring a large config.throttling.queue_limit can also consume significant memory」。
- 项目内锚点：Q&A-第一章 p.117 行「Redis 单实例约 18 万 SET/s（50 并发、3 字节值、无 pipeline）」，来源 [Redis 官方基准](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/)。
- ⚠️ 书中数字：p.52「large number of requests」无数字；p.56「10,000 requests per second」全局桶是举例；p.67「millions of users」；p.68「as of 5/20 2020, Cloudflare has 194 geographically distributed edge servers」——2026 现值未核实。

## 5. 排队 vs 拒绝 vs 背压

- 书 p.64：「we may enqueue the rate-limited requests to be processed later」；图 4-13「option 2: message queue」——无深度上限、无超时、无幂等约束。
- ✅ Kong throttling（v3.12+）：「requests that exceed the rate limit threshold can be delayed and retried, rather than immediately rejected with a 429」；有 `throttling.queue_limit`、`retry_times`、`interval`；FAQ 警告：「client requests are held open for a longer duration during the throttling period compared to normal rejections. This extended occupation of resources (like memory and file descriptors) can reduce the data plane's ability to handle other new requests」。并建议 throttling 时「set disable_penalty to true」，否则被拒也计数会让队列永远满。
- ✅ nginx limit_req 默认就是排队式：「Excessive requests are delayed until their number exceeds the maximum burst size in which case the request is terminated with an error」；`nodelay` 让 burst 内的请求立即通过。
- ✅ Stripe：「If your users can afford to change the pace at which they hit your API endpoints without affecting the outcome of their requests, then a rate limiter is appropriate. If spacing out their requests is not an option (typically for real-time events), then you'll need another strategy… (most of the time you just need more infrastructure capacity)」；「load shedding… drop low-priority requests to make sure that more critical requests get through… non-critical request over their 80% allocation would be rejected with status code 503」。
- ✅ RFC 6585 §7.2：被攻击时直接断连（见 §1）。
- ⚠️ SRE Book《Handling Overload》未访问到，客户端自适应节流（probability）的论述未引用。

## 6. 未核实项汇总（本章）

| 项 | 原因 | 处理 |
|---|---|---|
| GCP《Rate-limiting strategies and techniques》（书 ref [1]） | cloud.google.com 本机 000 | 不进正文 |
| SRE Book《Handling Overload》 | sre.google / landing.google.com 本机 000 | 不进正文 |
| X/Twitter API 现行限额（书 p.52「300 per 3 hours」） | docs.x.com 本机 000 | 书中数字按 2020 版标注，现值未核实 |
| Google Docs API 现行限额（书 p.52「300 per 60 seconds」） | developers.google.com 本机 000 | 同上 |
| Cloudflare 边缘节点 2026 现值（书 p.68「194，2020」） | 未查 | 标 2020 值 |
| Redis sorted set 每条约 100 B | 未实测 | 正文标「估算」 |
| NTP 典型偏移毫秒数 | 未找到官方数字页 | 不写具体值 |
| redis-cell / GCRA | README 未读到 | 不进正文 |
