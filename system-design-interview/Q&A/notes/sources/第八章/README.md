# 第八章离线证据（抓取时间 2026-12-31 UTC，复检状态见每行）

| 文件 | 来源 | 抓取方式 | 复检 |
|---|---|---|---|
| rfc9110.txt / rfc9111.txt / rfc3986.txt / rfc9457.txt / rfc1952.txt / rfc1321.txt / rfc6234.txt / rfc7239.txt | https://www.rfc-editor.org/rfc/rfcNNNN.txt | curl 直下 .txt，grep 条文号与原句 | 首次 200；rfc-editor 稳定 |
| rfc8259.txt | 复制自 `../第七章/rfc8259.txt` | — | 第七章已核 |
| tinyurl-redirect-headers-2026-12-31.txt | `curl -D - https://tinyurl.com/22cjcg9l`（本书图 8-1 同站的实时响应头） | curl 头部 | 2026-12-31 00:14 UTC 实测；短码 `22cjcg9l` 由 tinyurl 公开 API `api-create.php?url=https://example.com/ch8-test` 创建 |
| yourls-user-config-sample.php | raw.githubusercontent.com/YOURLS/YOURLS/master/user/config-sample.php | raw | 200；`YOURLS_URL_CONVERT` 默认 36 |
| yourls-includes-functions.php / yourls-includes-functions-shorturls.php | 同上 includes/ | raw | 200；`yourls_get_next_decimal` / `yourls_long_url_exists` / `yourls_insert_link_in_db` |
| yourls-org-urlconvert.txt | https://yourls.org/urlconvert | curl + 去标签 | 200 |
| shlink-*.php（8 份） | api.github.com/repos/shlinkio/shlink/contents/…?ref=develop（base64 解码） | **API 备用通道**：raw.githubusercontent 在 develop 分支上抖动 000 / 超时，改走 contents API 一次成功 | 2026-12-31；仓库已改名（API 返回 Moved Permanently，`-L` 跟随） |
| sqids-README.md | raw.githubusercontent.com/sqids/sqids/main/README.md | raw | 200 |
| efficient-cuckoofilter-README.md | raw.githubusercontent.com/efficient/cuckoofilter/master/README.md | raw | 200 |
| chromium-url-url_constants.h | raw.githubusercontent.com/chromium/chromium/main/url/url_constants.h | raw | 200；`kMaxURLChars = 2 * 1024 * 1024` |

未存档（正文只引链接）：Cloudflare `cache-responses` / `http-headers` 文档、Redis Bloom 文档、PostgreSQL `sql-insert`、MariaDB `INSERT IGNORE`、OWASP Unvalidated Redirects、MDN、datatracker、Crockford——均 curl 200 + 去标签抽到原话（见 `notes/第八章-查证-*.md`）。
