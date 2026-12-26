# M6 实操与避坑：安全加固、缓存治理与稳定发包规范

> [← 上一页：M4–M5 SEO 与统计](./02-seo-geo-and-analytics.md) · [返回主线 DIRECTION.md](../DIRECTION.md) · [验收总表](./05-pitfalls-and-checklists.md)

不同托管形态的安全与运维工作量差异极大。本页将方案拆为 **三类托管形态（Serverless 托管 / 全托管 SaaS / 自建 VPS）**，并沉淀缓存防串、独立验包与跨平台打包的实战红线。

---

## 一、上线前后的双闸门（所有托管形态通用）

- **预览期防误收录**：HTML `<meta name="robots" content="noindex, nofollow, noarchive">` + HTTP 响应头 `X-Robots-Tag: noindex, nofollow, noarchive` 双重保险（若平台支持预览域鉴权更佳）。
- **上线日双端同步解除**：先备份旧配置 → 同步移除 HTML 与服务端 `X-Robots-Tag` → 实测每个规范页返回 `200`、响应头无 `X-Robots-Tag`、HTML 零 `noindex` → 再向搜索引擎与 IndexNow 提交。

---

## 二、按托管形态分轨：你该关注哪些安全层？

| 托管形态 | 必须重点管好的项 | 可以交由平台代管（不必自己折腾）的项 |
|---|---|---|
| **轨道 A · Serverless / 边缘托管平台**（Cloudflare Pages/Workers、Vercel、Netlify 等） | ① 边缘 WAF（拦截敏感路径扫描、放行真搜索/AI 爬虫与合规扫描器）；② 边缘缓存排除规则（不缓存 API/动态地理分流 HTML/`robots.txt`/`sitemap.xml`/可选 `llms.txt`）；③ 环境变量与密钥仅存平台加密 Secrets、绝不暴露到前端包；④ 表单/Webhook 接口防刷、幂等与外部持久化权限 | 操作系统内核更新、SSH 端口、iptables/ufw 防火墙、源站直连防绕过、本地 `logrotate` 与 Swap 调优 |
| **轨道 B · 全托管 SaaS 建站平台**（Shopify、Webflow、Wix 等） | ① 账号 2FA、最小权限协作者与第三方插件审计；② 隐私政策与后台原生 Consent / 地区合规设置同步；③ 表单/结账防机器人与发信域名 DNS 四件套 | 底层服务器、反代、源站防绕过及通常不可自定义的底层 WAF / 动态 HTML `Vary` 头（若需精细地理分流或自定义根目录文件，须先核实平台能力边界） |
| **轨道 C · 自建低配 VPS + 反代（Nginx/Caddy）+ CDN** | 下面完整 **四层纵深防护**、反代/缓存坑、日志轮转与发包/独立验包铁律 | 无（以下每条都是生产级实战避坑） |

---

## 三、自建 VPS + CDN 四层纵深防护与踩坑清单

| 防护层 | 关键设计 | 最容易踩爆的真实大坑 |
|---|---|---|
| **1. CDN / 边缘 WAF** | 自定义规则（以 Cloudflare 为例）：① 拦截伪造官方爬虫 UA（`<爬虫 UA> and not cf.client.bot`）；② 边缘拦截常见敏感扫描路径（`/wp-admin`、`/wp-login`、`/xmlrpc.php`、`/phpmyadmin`、`/admin`、`/login`、`/.env*`、`/.git*`、`/.aws*`）。 | **致命坑**：Zone 级 WAF 规则会波及同主域下的后台/运维子域！拦截 `/login`、`/admin` 的规则**必须显式豁免管理子域**（例如 Cloudflare 写法 `http.host ne "<panel-subdomain>"`），否则管理后台登录接口会被边缘直接 `403` 且源站查无日志。同时保持关闭“封锁 AI 爬虫”。 |
| **2. 管理面访问控制** | 运维面板或后台绑定独立子域 + Zero Trust Access（如邮箱 OTP/SSO），彻底关闭公网裸奔管理端口。 | 含随机安全入口路径的运维面板，根路径 `/` 故意返回 `404` 属正常行为，首次必须访问完整入口；面板内置 WAF 若误伤保存配置，可对已受 Zero Trust 保护的管理子域做精确豁免。 |
| **3. 防火墙与源站防绕过** | 防火墙 `80/443` 仅放行 CDN 官方 IPv4/IPv6 网段；反代拒绝绕过 CDN 的直连回源（如 Nginx 返回 `444`）；对表单/登录接口配置速率限制（如 `10r/m burst=5`）。 | **致命坑**：Nginx 启用 Real-IP 还原访客真实 IP 后，原生 `allow/deny` 检查的是**改写后的访客 IP**，直接写 `allow <CDN-IP>; deny all;` 会把全站正常访客全部 `403`！**必须改用 `geo $realip_remote_addr` 检查真实 TCP 对端 IP**。 |
| **4. 应用与系统层** | 入口折叠前导多斜杠；SSH 禁密码登录 + 改非默认端口；保持运行时在受支持 LTS 版本并卸载 EOL 旧版；关停无用后台组件；限制 `journald` 体积（如 `SystemMaxUse=50M`）并配按日 `logrotate`（如压缩保留 365 天 + `kill -USR1` 重开日志）。 | ① **Node `new URL(req.url, base)` 协议相对路径绕过**：请求 `//xmlrpc.php?rsd` 会被当成 host 而 `pathname` 解析成 `/`，导致恶意扫描拿到首页假 `200`！入口处必须先折叠前导多斜杠 `replace(/^\/+/, "/")`；② **Ubuntu 24.04 `ssh.socket` 机制**：修改 SSH 端口必须同步修改 systemd `ssh.socket.d/listen.conf`，且先确认新端口已连通再关闭旧端口！ |

---

## 四、真假爬虫与合规扫描器识别原则

- **绝不盲信 UA，也绝不因冒名流量盲封 UA**：恶意扫描器高频冒用 `GPTBot`、`OAI-SearchBot`、`ChatGPT-User`、`Googlebot`、`bingbot` 去探测 `/.env` 或 `/config.json`——对敏感路径正常返回 `403`/`404` 即可，千万别顺手把真爬虫 UA 全封了。
- **判定真伪只认权威源**：
  - **OpenAI**：官方公布的 JSON IP 段（`openai.com/searchbot.json`、`gptbot.json`、`chatgpt-user.json`）；
  - **Bing**：官方 `bing.com/toolbox/bingbot.json` 或 rDNS `*.search.msn.com`；
  - **Google**：rDNS `*.googlebot.com` + 正向解析反查（FCrDNS）；
  - **CDN 边缘字段**：如 Cloudflare 的 `cf.client.bot`；
  - **`Web Bot Auth`（IETF 草案 / RFC 9421 HTTP Message Signatures）**：自动化/Agent 请求正从 UA/IP 列表转向非对称密码学签名（例如 OpenAI 的云端浏览/Agent 流量已采用，Cloudflare / Akamai / AWS / Vercel 等边缘已支持验证）。注意它只解决**身份验证**，放行或限流策略仍由站点自行决定。
- **严禁误封合规与可用性扫描器**：若启用了云端 CMP 扫描器（如 `Cookiebot/1.0`，常来自欧洲节点）或合规巡检探针，WAF 与防火墙**必须放行**（否则后台在线检测会报错失效），仅在日志分析与统计看板中单独归栏、不与真人流量混算。
- **反商业 SEO 侦察爬虫与免费版边缘 WAF 三个实战坑**：
  - **商业情报爬虫常在 CDN `Verified Bot` 白名单内**：像 `AhrefsBot`、`SemrushBot`（含 `SiteAuditBot`）、`MJ12bot`、`DataForSeo`、`DotBot` 等商业 SEO/情报爬虫在部分 CDN（如 Cloudflare）中命中 `cf.client.bot`。若阻断规则习惯性加上 `not cf.client.bot` 会直接失效——针对商业情报/采集工具的自定义 `403` 规则应刻意**不加 `not cf.client.bot`**，并可配合 `robots.txt` 显式 `Disallow: /` 降噪（同时保持 Google / Bing / ChatGPT / Claude / Perplexity 等官方搜索与 AI 助手正常放行）；同时须保持客观预期：WAF + `robots.txt` 可挡住外部工具直抓站内结构与源码，但无法阻止其通过公开搜索引擎结果页（SERP）与第三方外链间接推算公开排名。
  - **免费套餐限速配额整合**：免费边缘套餐限速规则往往极少（如 Cloudflare Free 全 Zone 仅 1 条 Rate Limiting 规则，固定 `10s` 窗口返回 `429`），建议将 `/api/*` 与非静态 HTML 合并到同一条温和限速规则，并显式排除静态资源路径（如 `/assets/`、`.css`/`.js`）与 `cf.client.bot`。
  - **自用批量审计零污染通道**：用本地爬虫或无头浏览器（Screaming Frog / Playwright / Python）自查自家站点时，**严禁为了跑审计临时关掉线上 WAF**，也勿用极短裸 UA（易撞边缘 Browser Integrity Check 返回 `403`）；应采用“标准现代浏览器 UA 前缀 + 专属审计尾标（如 `<Brand>QA/1.0`）”并限速（如每页间隔 ≥ 1.5s），在 WAF 中精确豁免并在日志分析中自动归入 `Self-QA`，既稳定放行又不污染真实访客统计。
- **源站日志清洗防误杀与高阶扒站器指纹（对接 M7）**：
  - **旧浏览器黑名单正则必须锁死低版本上界**：拦截古董浏览器版本时严禁写高段通配（例如匹配 `<110` 的 Firefox 须严格限制低段上界），否则会随浏览器正常演进把 `Firefox 150+` 等真实新版本访客全数误杀为伪造 UA；
  - **验证爬虫、`Self-QA` 与缺失静态图标必须优先于 `404` 判定**：真实访客浏览器自动请求缺失的 `/favicon.ico` 或 `/apple-touch-icon.png` 触发几次 `404` 属正常现象；若把 `status == 404` 排在静态资源与已核验爬虫之前，极易触发同 IP 连坐把当天正常访客浏览全数抹除；
  - **绕过“零静态资源”规则的高阶扒站器指纹**：为保护企业办公楼共享 NAT 不宜一刀切封禁高并发，但可用两条零误伤硬指纹自动剥离整站扒站器：① 单秒无 `Referer` 高并发拉取多页，或伴随敏感路径（如 `/.docker/config.json`、`/.env`）探测；② 极短时间按 DOM 顺序遍历全站并同时下载多组 `<picture>` 中的 `.webp` 与降级 `.jpg/.png` 双份图片（真实现代浏览器绝不会同时拉取同一张图的 WebP 与降级 JPG）。

---

## 五、反代、缓存治理与地理分流防串缓存

1. **按国家地理分流的 HTML 防串缓存铁律**：
   - 若服务端/边缘函数根据国家头（如 `CF-IPCountry` / `CloudFront-Viewer-Country` / `X-Vercel-IP-Country`）输出不同隐私横幅或页面版本：
     - CDN 边缘**严禁**对 HTML 开启忽略国家头的共享缓存（保持 HTML `Cache-Control: no-cache` / 边缘直通动态回源，如 Cloudflare `DYNAMIC`）；
     - 动态 HTML 响应必须返回 **`Vary: Accept-Encoding, <Country-Header>`**，且 **`ETag` 必须包含地区分桶标识**（防止同一浏览器/代理切换出口地区后命中旧地区 `304`）；
     - 返回 `304 Not Modified` 时按 HTTP 规范省略 `Content-Length`；
     - 不参与改写的纯过渡/静态页不附加无关 `Vary` 头。
2. **CDN 静态缓存排除清单**：对图片/CSS/JS/字体开启长缓存与防缓存欺骗保护（如 Cloudflare 的 Cache Deception Armor），但**必须显式排除**：`/api/*`、`/healthz`、`robots.txt`、`sitemap.xml`、（若部署）`llms.txt`、动态地理分流 HTML 以及管理子域；发版更新带版本号的静态资源后按需执行 Purge Cache。
3. **反代 WebSocket 型管理面板的大坑**：以 Nginx 为例，**严禁写死 `proxy_set_header Connection "upgrade";`**（常见于 `gevent` / `Socket.IO` 等异步 WebSocket 服务，会导致普通带 Body `POST` 登录请求无限挂死、超时报 `499`）；必须改用 `map $http_upgrade $connection_upgrade`（非 WebSocket 请求自动发 `close`）。另外部分面板会对裸 `curl` 非浏览器 UA 返回假 `404`，排查时带正常浏览器 UA。
4. **安全响应头去重**：当应用与反代同时输出 `X-Content-Type-Options: nosniff` 时，在反代层去重（如 Nginx 加 `proxy_hide_header X-Content-Type-Options;`）避免客户端收到重复响应头；应用与反代之间配置 `keepalive` 连接池，关闭磁盘 `proxy_cache` 避免双层脏缓存。
5. **小内存 VPS 构建红线**：1C / 1G 左右低配主机严禁原地跑重型 `npm install && npm run build`（极易 OOM 拖死线上服务），坚持**本地或 CI 构建、只传成品包**，停用无用闲置组件释放内存。

---

## 六、发包规范、独立验包与跨平台打包避坑

1. **独立核验最终待发产物（所有平台/CI 通用，不边测边修）**：
   - 预览态验证与**待发包（Release Candidate）验证**必须分离：校验待发产物时直接检验包内静态 HTML、版本号、路由与断言，**绝不在验收过程中悄悄重跑预渲染或修补产物**，防止把过期的静态内容送上生产；
   - 保留历史版本包或部署回滚快照，严禁原地破坏性覆盖；多主机/多环境场景在项目规则中写明唯一目标环境，杜绝误发。
2. **永不覆盖持久化目录与凭证（自建/有状态部署通用）**：发版脚本严禁清空或覆盖 `data/`、`uploads/`、`logs/`、`.env.local` 与进程管理配置；线上密钥文件权限锁死 `chmod 600`（`umask 077`）。
3. **Windows → Linux 自建打包两项跨平台避坑**：
   - **严禁使用 PowerShell `Compress-Archive`**：默认写入反斜杠 `\` 路径分隔符，Linux 解压易产生扁平错位文件；改用跨平台打包脚本（如 Python `zipfile` 强制规范为 POSIX `/` 路径），并随包产出 `SHA256SUMS` 校验清单；
   - **解压后必做 UTC 时间戳校验/对齐**：Windows（如 `UTC+8`）压缩包在 Linux 解压后，文件 `mtime` 可能比服务器当前 UTC **超前数小时**，导致 HTTP `Last-Modified > Date` 引发 Sitemap 抓取或缓存校验异常；部署解压到暂存目录后核对时间并执行 `find <stage_dir> -exec touch {} +`。

---

> 下一步：[M7：Search-to-Lead 本地归因工作台蓝图 →](./04-search-to-lead-workbench.md) · [返回主线 DIRECTION.md](../DIRECTION.md)
