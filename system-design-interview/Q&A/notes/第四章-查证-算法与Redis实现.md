# 第四章查证 ①：五种限流算法与 Redis 实现（Rate limiter algorithms & Redis）

> 查证日期：2026-12-30。本文只查事实，不写分析文档。
> 链接状态：✅ 已抓取正文；🔍 仅 HTTP 200 未读正文；⚠️ 未核实（抓取失败/超时）。
> 书中位置：PDF p.54–62（markdown 839–1045 行）。

---

## 1. 五种算法的「业界默认」是谁在用

| 算法 | 书中归属（页码） | 查证结果 | 来源 |
|---|---|---|---|
| 令牌桶 Token bucket | Amazon [5]、Stripe [6]（p.55） | ✅ AWS API Gateway：「throttles requests to your API using the token bucket algorithm, where a token counts for a request」；「Both throttles and quotas are applied on a best-effort basis and should be thought of as targets rather than guaranteed request ceilings」。✅ Stripe：「We use the token bucket algorithm… every Stripe user has a bucket」 | [AWS API Gateway throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html) / [Stripe blog](https://stripe.com/blog/rate-limiters) |
| 漏桶 Leaking bucket | Shopify [7]（p.58，书的定义 = FIFO 队列按固定速率消费） | ⚠️ **术语混淆**：Shopify 文档的 leaky bucket 是「Each API request tosses some number of marbles into the bucket… The bucket leaks continuously at that API's restore rate… If the bucket fills, you get a throttle error」且「as long as your average stays under the restore rate, a short burst above it still succeeds」——这是**计量式**（桶满即拒、不排队、允许突发），与令牌桶同构，不是书里「排队等待处理」的**队列式**。nginx 文档也自称 leaky bucket：「Excessive requests are delayed until their number exceeds the maximum burst size in which case the request is terminated with an error」——这是队列式+burst。Cloudflare 博客把 nginx 的做法叫 leaky bucket 并描述为「incrementing a counter when each request comes in… decremented over time」= 计量式 | [Shopify API limits](https://shopify.dev/docs/api/usage/limits) / [nginx limit_req](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) / [Cloudflare 博客](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/) |
| 固定窗口 Fixed window | 无归属（p.59） | ✅ Kong OSS 默认：「defaults to rate limiting by IP address using fixed windows」；Lyft/envoy ratelimit 服务用 second/minute/hour/day 固定窗口。Kong 博客补书中没提的缺点：「if many consumers wait for a reset window, they may stampede your API at the same time at the top of the hour」（整点踩踏） | [Kong 博客 2021-01-15](https://konghq.com/blog/engineering/how-to-design-a-scalable-rate-limiting-algorithm) / [Lyft ratelimit README](https://github.com/envoyproxy/ratelimit) |
| 滑动窗口日志 Sliding window log | Redis sorted set [8]（p.60） | ✅ ClassDojo 博客（即书 ref [8]）：ZREMRANGEBYSCORE → ZRANGE → ZADD → 设 TTL，用 MULTI 原子执行。Kong 博客：「it can be costly to store an unlimited number of logs for every request… does not scale well to handle large bursts of traffic or denial of service attacks」。Cloudflare 博客：「huge processing and memory requirements… especially if you want to rate limit over long period of time (for instance 5,000 req per hour)」 | [ClassDojo 2015-02-06](https://engineering.classdojo.com/blog/2015/02/06/rolling-rate-limiter/) |
| 滑动窗口计数器 Sliding window counter | Cloudflare [10]（p.61） | ✅ Cloudflare 博客原文：「rate = 42 * ((60-15)/60) + 18 = 49.5」；「Tiny memory usage: only two numbers per counter」；「0.003% of requests have been wrongly allowed or rate limited」「An average difference of 6% between real rate and the approximate rate」「3 sources have been allowed despite generating traffic slightly above the threshold (false negatives), the actual rate was less than 15% above」「None of the mitigated sources was below the threshold (false positives)」——样本是「400 million requests from 270,000 distinct sources」（书只说 400 million）。✅ Kong Rate Limiting Advanced：「Sliding window (default)… The default (and recommended)」；Kong 博客：「We recommend the sliding window approach」 | 同上两处 Cloudflare / [Kong adv](https://developer.konghq.com/plugins/rate-limiting-advanced/) |

**结论**：业界「默认答案」不是书里暗示的令牌桶。网关产品（Kong、Cloudflare）默认滑动窗口计数器；云厂商 API 限流（AWS、Stripe）用令牌桶；nginx 这种「整形而非拒绝」场景用队列式漏桶；固定窗口只在最简单的场景（Kong OSS、Lyft）。

---

## 2. 「被拒请求也计数」是语义选择，不是 bug——但书没讲后果

- 书 p.60：「this request is rejected even though the timestamp remains in the log」。
- ✅ ClassDojo：「blocked actions still count as actions. So, if a user continually exceeds the rate limit, none of their actions will be allowed (after the first few), instead of allowing occasional actions through」——作者明说这是他们接受的取舍。
- ✅ Kong Rate Limiting Advanced 有显式开关 `disable_penalty`：默认 `false`「The denied request still counts against the limit」；`true` 时「Denied requests don't count… rolls back the counter」。文档警告：「if you set disable_penalty to false, all requests, including denied ones, will still be counted toward the rate limit. This can lead to a situation where every subsequent window immediately reaches the limit, causing all requests to be denied」。
- ✅ Kong window types 页：「The algorithm counts the response 429 and the API is blocked indefinitely… If the client reduces the number of requests, then you get the response 200 again」。
- ✅ Cloudflare 规则文档把「惩罚期」做成参数：「Duration (or mitigation timeout): Once the rate is reached, the rate limiting rule blocks further requests for the period of time defined in this field」「By default, Cloudflare will apply the rule action for the configured duration, regardless of the request rate during this period」。[链接](https://developers.cloudflare.com/waf/rate-limiting-rules/)（dateModified 2026-12-18）

---

## 3. Redis INCR + EXPIRE 的竞态——官方文档自己承认

来源：✅ [Redis INCR 文档](https://redis.io/docs/latest/commands/incr/)（已抓取，2026-12-30）

- 「Pattern: rate limiter 1」：每 IP 每秒一个 key，用 `MULTI … INCR … EXPIRE … EXEC` 保证两步原子。
- 「Pattern: rate limiter 2」：GET → 判断 → INCR → `if value == 1 then EXPIRE`。文档原文：「**In the above code there is a race condition**. If for some reason the client performs the INCR command but does not perform the EXPIRE the key will be leaked until we'll see the same IP address again.」
- 官方修法：Lua 脚本
  ```lua
  local current
  current = redis.call("incr",KEYS[1])
  if current == 1 then
      redis.call("expire",KEYS[1],1)
  end
  ```
  「only available since Redis version 2.6」。
- 另一修法：Redis list + RPUSHX（文档说仍有一个「not a problem」的小竞态）。
- INCR 本身：「limited to 64 bit signed integers」；复杂度 O(1)；flags: write/denyoom/fast。

其他 Redis 命令页（✅ 200）：
- [EVAL](https://redis.io/docs/latest/commands/eval/)：「Scripts should only access keys whose names are given as input arguments」；「Starting with Redis 7.4, Redis evicts scripts loaded with EVAL… least recently used」。
- [TIME](https://redis.io/docs/latest/commands/time/)：「returns the current server time as a two items lists: a Unix timestamp and the amount of microseconds」——可作 Lua 内单一时钟源。
- [SET](https://redis.io/docs/latest/commands/set/)（🔍 200，用于 `SET key 0 EX 60 NX` 预建窗口）。
- [Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)、[Cluster spec](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)（🔍 200，HA 方案）。

---

## 4. 令牌桶「refiller」的真实实现与参数难点

- 书图 4-4 画了一个独立的「refiller」往桶里放令牌。
- ✅ ClassDojo（ref [8]）：「the naive implementation has a big flaw – some process needs to keep refilling the buckets. With several million users, and each refill operation requiring a write, this would be an unsustainable load on our Redis instance」；改进版存「timestamp of the last refill」惰性计算，但「at least two trips to redis」在多进程下有竞态（两个进程都算出有 1 个令牌、都放行、都写 0）。
- ✅ Cloudflare 博客谈 leaky bucket：「It has two parameters (average rate and burst) that are not always easy to tune properly」——与书 p.56/p.58 的 cons 一致。
- ✅ Stripe 调参方法：「Dark launch each rate limiter to watch the traffic they would block. Evaluate if it is the correct decision to block that traffic and tune accordingly」；「After analyzing our traffic patterns, we added the ability to briefly burst above the cap for sudden spikes in usage during real-time events (e.g. a flash sale)」。
- ✅ Lyft README：`shadow_mode: true` 让规则只记指标不拦截；`NEAR_LIMIT_RATIO` 默认 0.8，「Number of rule hits over the NearLimit ratio threshold (currently 80%) but under the threshold rate」——用来观察「快触顶」的流量。
- ✅ nginx：`limit_req_dry_run on` 「requests processing rate is not limited, however… the number of excessive requests is accounted as usual」。
- ✅ Envoy rate limit filter 统计项含 `shadow_over_limit`；Lyft README 的 `ratelimit.service.rate_limit.*.*.over_limit.shadow_mode` 指标。

---

## 5. 内存：每 key 多少字节

- ✅ nginx limit_req 文档：「The stored state always occupies 64 bytes on 32-bit platforms and 128 bytes on 64-bit platforms. One megabyte zone can keep about 16 thousand 64-byte states or about 8 thousand 128-byte states」「If the zone storage is exhausted, the least recently used state is removed」——计量式漏桶每 key 128 B（64 位），LRU 淘汰。
- ✅ Cloudflare：滑动窗口计数器「only two numbers per counter」。
- ⚠️ Redis sorted set 每条 member 的字节数：本次未实测（需 `MEMORY USAGE` 对真实 key 跑一次）。按 robj + sds + dictEntry + skiplist node 估算约 100 B/条，**标「估算，未核实」**。Redis 官方 [MEMORY USAGE](https://redis.io/docs/latest/commands/memory-usage/) 页 ✅ 200 可作实测工具。

---

## 6. 未核实项

- ⚠️ GCP《Rate-limiting strategies and techniques》（书 ref [1]）：curl 与 webfetch 均 000（本机无法访问 cloud.google.com），未读到正文，不进正文。
- ⚠️ redis-cell（GCRA / CL.THROTTLE）：github 页 200，但 raw README 下载 000，「GCRA」描述凭记忆，不进正文。
