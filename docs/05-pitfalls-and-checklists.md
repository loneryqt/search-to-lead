# 高频踩坑速查、M1–M7 验收总表与人机边界

> [← 上一页：M7 归因工作台](./04-search-to-lead-workbench.md) · [返回主线 DIRECTION.md](../DIRECTION.md) · [文档地图](../README.md#文档地图主线--5-个专题子页)

本页将全链路中最值钱的 **避坑速查表**、**逐模块验收清单**、**人机分工边界** 与 **发布前脱敏审计清单** 集中归档，供日常排障与交付前一键核对。

---

## 一、跨模块高频大坑速查表（按症状反查）

| 常见症状 / 报错 | 真实根因 | 正确修法 | 所属模块 |
|---|---|---|---|
| 页面看起来正常，但搜索引擎抓不到正文或筛选数与按钮不符 | 初始 HTML 为空容器纯 CSR，或发包时预渲染快照过期未更新 | 构建前跑幂等静态预渲染；发包验收直接核对最终待发包静态内容与动态筛选计数 | `M1` / `M6` |
| 点页内 `#hash` 锚点后标题被吸顶顶栏挡住半截 | 吸顶导航覆盖文档流顶部 | 给带 `id` 的目标区块（如 `section[id], article[id]`）加 `scroll-margin-top` | `M1` |
| 浏览器网页翻译后条款页出现空括号 `()` 或末尾文字错位 | 正文/法务页滥用内联 `<code>` 标签 | 商业正文与法务条款改用普通文本排版 | `M1` |
| Google Search Console 全量报红 `offers / review / aggregateRating` 缺失 | 给没有公开零售单价的目录页乱打了 `@type: "Product"` | 无标价目录改用 `CollectionPage` + `ItemList`；有公开真实价格/评价才用 `Product` + `Offer` | `M4` |
| 提交 Sitemap 瞬间变红「无法抓取」且上次读取时间为空 | 多为 GSC 异步队列前端延迟，或 Windows 压缩包导致文件 `Last-Modified` 超前 UTC | 先查日志确认 `Googlebot` 是否 `200`；部署 Linux 后执行 UTC `touch` 对齐再刷新重提 | `M4` / `M6` |
| `robots.txt` 加 `Content-Signal` 后 GSC 报 `Syntax not understood`，或新品牌照抄 `ai-train=no` | `Content-Signal` 属扩展偏好声明，Google 尚未原生解析；默认模板偏向出版商版权策略 | 报错不影响抓取与 SEO（可忽略或关托管注入）；新品牌 B2B/SaaS 改用 `ai-train=yes` 或省略 `ai-train` | `M4` |
| 表单自动回执被用来借自家域名发钓鱼垃圾邮件 | 自动回执把访客填写的 `name`/文本原样发给任意提交邮箱，换 IP 绕过限流 | 加蜜罐 + 无感人机校验 + 每日自动回执上限 + 回执不原样回显未清洗文本/URL | `M3` |
| 修改了 GTM 设置或关了自动采集用户数据，线上却没生效 | 在 GTM 网页里只点了「保存」（草稿），没点「提交 → 发布」 | 每次改完 GTM 必须点击「提交 → 发布」新版本并刷新复核 | `M5` |
| GA4 报表混入大量 `127.0.0.1`、自测转化或无停留峰值 | 自动化脚本向生产发包；主机名过滤误填正则；云端合规扫描器未去噪 | 自动化测试拦截统计域名改断言 `window.dataLayer`；GA4 主机名用纯子串「包含」；看板开三层洁净过滤 | `M5` / `M7` |
| 按国家分流隐私横幅后，美国访客看到欧盟弹窗或反之 | CDN 缓存了动态 HTML，或缺少 `Vary` 国家头与地区分区 `ETag` | HTML 保持 `no-cache` 不走共享缓存，响应加 `Vary: Accept-Encoding, <Country-Header>` 与分区 `ETag` | `M5` / `M6` |
| 移动端 CMP 横幅三个按钮挤在一起重叠或德/法文被裁切 | 外层 wrapper 与内层 buttons 同时设 3 列 Grid，且写了 `white-space: nowrap` | 外层 `display: block`、内层 `repeat(3, 1fr)`，移动端改 `white-space: normal` | `M5` |
| 调 GA4 Data API 报表报 `403 ACCESS_TOKEN_SCOPE_INSUFFICIENT` | OAuth 只授了 `analytics.edit`，漏了 `analytics.readonly` | 同项目启用 Admin + Data API，并同时申请 `analytics.edit` 与 `analytics.readonly` | `M5` / `M7` |
| VPS 配完 Nginx 防绕过规则后，所有真实买家全变 `403` | 启用 Real-IP 还原后，Nginx `allow/deny` 查的是访客真实 IP 而非 CDN IP | 改用 `geo $realip_remote_addr` 检查真实 TCP 对端 IP | `M6` |
| 开启边缘 WAF 拦截 `/login` 后，同主域下的管理面板无法登录且源站无日志 | Zone 级规则误伤管理子域 | 在 WAF 规则中显式豁免管理子域（`http.host ne "<panel-subdomain>"`） | `M6` |
| 请求 `//xmlrpc.php?rsd` 竟返回首页 `200` | Node `new URL(req.url, base)` 把 `//xmlrpc.php` 当协议相对 host 解析出 pathname `/` | 应用入口第一时间折叠前导多斜杠 `replace(/^\/+/, "/")` | `M6` |
| 反代管理面板的普通 `POST` 登录请求无限挂死、100s 后报 `499` | Nginx 写死了 `proxy_set_header Connection "upgrade";` | 改用 `map $http_upgrade $connection_upgrade` 仅在 WebSocket 请求时升级 | `M6` |
| Windows 打的 ZIP 传到 Linux 解压后目录全扁平错位 | 使用了 PowerShell `Compress-Archive`（写入反斜杠 `\`） | 改用 Python `zipfile` 强制 POSIX `/` 路径，并配 `SHA256SUMS` 与解压后 `touch` | `M6` |
| 桌面 OAuth 授权成功却回跳失败或 CLI 报 TLS 超时 | 浏览器走了代理但终端没走代理，或代理没把 `127.0.0.1`/`localhost` 设为直连绕过 | CLI 显式配 `HTTP_PROXY`/`HTTPS_PROXY`（或开 TUN），并将 `127.0.0.1` / `localhost` 加入代理 Bypass | `M7` |
| Cloudflare 边缘规则拦 `AhrefsBot`/`SemrushBot` 却依然放行 | 商业 SEO 爬虫多位于 `cf.client.bot` 白名单内，规则误加了 `not cf.client.bot` | 阻断商业 SEO/采集工具的自定义规则刻意不加 `not cf.client.bot`，并可配合 `robots.txt` 显式拒绝 | `M6` |
| 日志清洗把最新 `Firefox 150+` 或缺失 `/favicon.ico` 的真实访客整日抹除 | 古董浏览器正则未锁低版本上界；`404` 判定排在已核验爬虫与静态图标之前触发同 IP 连坐 | 旧浏览器正则严格锁死低版本上界；核验爬虫、`Self-QA` 与缺失静态资源优先于 `404` 判定 | `M6` / `M7` |
| 本地工作台每周都要重新登 Google，或 Windows 远程拉日志报 `ENAMETOOLONG` | GCP OAuth 同意屏幕停在 `Testing`（7 天失效）；把长脚本 Base64 塞进 Windows `ssh` 命令行参数 | OAuth 切 `Production` 并重新授权一次（未验证自用限 100 用户）或用服务账号；远端脚本改经 `ssh ... -- <host>` 的 `stdin` 管道直传 | `M7` |
| 看板恶意率被大幅稀释、跨天去重乱跳、去自测窗口反向泄露或零追踪站显示 `NaN` | 静态缓存直出混入分母、边缘与源站 404 双计、短窗覆盖长窗、空数组错误回退或漏判可选数据源 | 仅对日期交集做非静态净合表；盐哈希实算并校验双端日期；按任意行判断回退；零追踪站显式兜底 | `M7` |
| 累计折线图在平台期“先升后降”穿破 0 轴，或 Windows 标签栏出现 1px 假滚动条 | 普通 Catmull-Rom 样条过冲；`overflow-x: auto` 隐式激活 `overflow-y: auto` 叠加 `bottom: -1px` | 改用 Fritsch-Carlson `monotoneX` 单调样条；标签栏底线改 `bottom: 0` 并显式 `overflow-y: hidden` | `M7` |
| GSC 深层排名突爆高点击却零转化，或模块 ④ 宽表里 `/contact` 独占全部转化 | 2026 年末 GSC 桌面端机器“幽灵点击”污染；宽表误用 GA4 `pagePath` 且漏滤 Google 自然渠道 | GSC 加 4 信号机器点击预警；硬锁 `page` `LEFT JOIN` `landingPage`（`Organic Search / google`）且 `n < 100` 门控 | `M4` / `M7` |
| Cloudflare 拦 AI Training 后 `Googlebot` 报 `403`，或按旧 `googlebot.json` 漏认真爬虫 | 硬 `Block` Training 误伤多用途爬虫；2026-03 起官方清单迁至 `common-crawlers.json` | 改选 **`Disallow AI Training`**；切换 `/crawling/ipranges/common-crawlers.json` 并补 Anthropic/Perplexity `.ai` JSON | `M6` / `M7` |
| 调 Cloudflare Free GraphQL 报无权限，或长窗 RUM 返回 10 的倍数 | `firewallEventsAdaptiveGroups` 仅限 Pro+；跨长窗查 RUM 触发 10x ABR 采样 | 改用 `firewallEventsAdaptive` 本地聚合；RUM 切 ≤4–7 天短窗核查 `avg { sampleInterval } = 1` | `M7` |
| 冷启动 GA4 报表大片空白，或拉取 EU 裸日志回境外踩 GDPR 红线 | Google Signals 低流量数据阈值；动态 IP 属个人数据跨境转移 | 冷启动设 `Device-based`；盐哈希、离线 ASN 与 6 级聚合 100% 在远端 VPS 内存完成 | `M5` / `M7` |

---

## 二、M1–M7 完整验收清单（交给 AI 与人工逐项勾核）

### M1 · 架构与静态直出
- [ ] 禁用 JS 查看全部核心规范页的初始 HTML，标题、正文、导航、页脚、目录/定价与 FAQ 均可完整直读；
- [ ] 全站规范页无意外 `noindex`、无重复主卡片文本、无死链、无控制台报错与失效图片；
- [ ] 主域 `www` 与 `/index.html` 均 `301` 归一到规范 URL；过渡跳转页保持 `noindex` 且零统计注入；
- [ ] 在 `390px`、`768px`、`1024×640`、`1440px` 视口下全部核心页面 `overflowX === false`，锚点跳转不被吸顶栏遮挡，浮动按钮不遮挡页脚链接。

### M2 · 信任、合规与对抗盲审
- [ ] 全站可快速找到真实企业邮箱、办公地域/时区与合法主体标识；零 `Preview` / `Placeholder` / 内部调试残留；
- [ ] 产品/服务参数、价格/门槛参考区间与资质范围无自相矛盾，硬件组件或底层云/第三方基础设施资质与自身整体产品/应用边界清晰；
- [ ] `Contact`、`Privacy`、`Terms`（及目标市场法定页）齐全且已纳入路由与 Sitemap，隐私政策与实际追踪/广告/地理分流行为 100% 一致；
- [ ] 完成一轮 4–6 角色模拟挑剔访客盲审并清零 `P0` 级信任硬伤；**真图、真实资质原件与法务条文由人确认**。

### M3 · 转化闭环与邮件引擎
- [ ] 核心转化路径（询盘落库 / 订单或订阅 Webhook / 预约 / Double Opt-In）具备幂等持久化与失败降级，不因通知通道抖动丢单；
- [ ] （如自建表单/附件/导出）空包、非法后缀、超大附件与超频请求返回预期 `4xx`；CSV 导出已做公式注入转义；公网直接访问持久化目录（如 `/data/*`、`/uploads/*`）返回 `404`/`403`；
- [ ] （如自建自动回执/SMTP）已用本地自签名 TLS Mock SMTP 验证“成功发信”与“通道断连仍落盘不丢单”；蜜罐/人机校验生效，回执不原样回显未清洗输入且设每日总量上限；
- [ ] `/healthz`（如有）零敏感信息；发信域名 DNS 可解析 `MX`/`SPF`/`DKIM`/`_dmarc` 四件套；**真实外网收件或真实交易验收须经人授权后执行**。

### M4 · SEO / GEO 与多平台接入
- [ ] 所有 JSON-LD 可无错解析，Schema 类型与商业模式匹配（无公开标价目录未误用 `Product`），`FAQPage` 与可见正文逐条对应；
- [ ] `sitemap.xml` 仅含规范可索引页，排除 `noindex` 与过渡页，MIME 与 `<lastmod>` 正常；
- [ ] `robots.txt`、`sitemap.xml` 及 `<indexnow-key>.txt` 公网可直读 `200`（如部署可选的 `/llms.txt`，仅作无害辅助、不当 KPI）；若配置 `Content-Signal`，策略已按商业模式选取（新品牌勿盲写 `ai-train=no`），关键数字已加时间限定且未篡改日期/`<lastmod>` 刷新鲜度；
- [ ] 已按需接入 Bing AI Performance、GSC 生成式 AI 报告/展示开关（已区分 `Google-Extended`）与 GA4 原生 `AI Assistant` + 自定义正则双口径（若发布 `Generative AI pages report`，已注明其不与原生 GA4 会话交叉制表），站外实体与 `Organization.sameAs` 保持一致；
- [ ] 新增验证 DNS `TXT` 前后既有企业邮箱记录完整无损；**各平台账号授权、认领与广告关联由人完成**。

### M5 · 隐私统计与防污染
- [ ] `gtag('consent', 'default', ...)` 在源码与运行顺序上严格先于 `gtag.js`；若启用横幅，验证事前拦截、选项视觉对等、分类开关清晰、页脚常驻撤回入口（如涉及 EEA/UK/CH 广告联盟变现，已用集成 IAB TCF 的 Google 认证 CMP）；
- [ ] 若启用地理分流：实测 EU/未知国家返回横幅与默认拒绝、非欧免弹且遇 `GPC` 自动拒绝广告、`Your Privacy Choices` 偏好弹窗可用；
- [ ] 全量事件审计零 PII 泄露；主转化设 `ONCE_PER_SESSION`，社媒与非目标分流未标 Key Event；
- [ ] GTM 已关闭默认自动采集用户数据并已「发布」；GA4 已启用 2026-09 `Hostname Include` 白名单与冷启动 `Device-based` 报告身份（及内部/开发者过滤）；自动化测试脚本已拦截统计域名改断言 `window.dataLayer`；核心表单已评估同源 `HttpOnly` 首次/末次着陆页归因桥；API Token 文件已在 `.gitignore` 排除。

### M6 · 安全、缓存与发包（按托管轨道分项核对）
- [ ] **通用**：最终待发产物已独立校验（不边测边修），历史版本/回滚快照留存；`//xmlrpc.php`、`/.env` 等探测返回 `403`/`404` 而非首页 `200`；API、`/healthz`、`robots.txt`、`sitemap.xml`、（若部署）`llms.txt` 与地理分流 HTML 未被错误共享缓存；地理分流 HTML 带 `Vary` 国家头与分区 `ETag`；安全头无重复；Cloudflare AI Crawl Control 选用 `Disallow AI Training`（未误拦 `Googlebot`）；商业 SEO 规则未误加 `not cf.client.bot`，`Self-QA` 通道已放行，爬虫清单已迁至 `common-crawlers.json`；
- [ ] **轨道 A（Serverless / 边缘托管）**：密钥仅存平台加密 Secrets 且未打入前端构建产物，边缘 WAF 放行真爬虫与合规扫描器，缓存排除规则生效；
- [ ] **轨道 B（全托管 SaaS）**：后台账号 2FA 与最小权限协作者已收口，第三方插件已精简审计，隐私/地区设置与隐私条款一致；
- [ ] **轨道 C（自建 VPS + 反代）**：直连源站 IP 被拒（`geo $realip_remote_addr`）；自建发包路径全为 POSIX `/` 且 SHA-256 一致、不含 `.env*` 与持久化数据、解压后时间戳与 UTC 对齐；日志轮转已干跑验证；**防火墙/SSH 改端口前须确认备选连接畅通并经人确认**。

### M7 · Search-to-Lead 归因工作台（完整契约与独立验收表亦见 [`search-to-lead-workbench`](https://github.com/loneryqt/search-to-lead-workbench)）
- [ ] `doctor` 自检通过：3 个 API 连通性、代理/`127.0.0.1` 绕过、Scope 完整度、GA4 `returnPropertyQuota`（防 14,000/h 超限）与媒体资源精确匹配全绿；优先 B 档服务账号或 OAuth 切 `Production`；Cloudflare Free 未误调 Pro+ `firewallEventsAdaptiveGroups`，RUM 短窗核查 `sampleInterval = 1`；
- [ ] 本地回环服务已加固：校验回环 `Host` / `Origin` + CSRF 头 + 严格 `CSP` + `no-store`、`state` 纯内存且先于 `?error=` 校验、`.env` 原子写回；远端脚本走 `stdin` + `--` 防注入且盐哈希/离线 ASN/聚合 100% 在 VPS 内存完成；
- [ ] 拉数层默认启用三层洁净过滤；按 `schema/sqlite-v1.sql` 分时区建表并每日回溯 4 天幂等 `UPSERT`；模块 ④ 锁定 **`landingPage` + Google Organic** 与 `n < 100` Wilson 95% 区间门控；通过 8 组防失真断言（含 **GSC 4 信号机器点击预警**、跨层不双计、静态缓存不稀释）；
- [ ] 业务事件映射与站点配置全部外置，零敏感客户隐私入库；折线图零过冲（冷启动优先复用成熟轻量库）、同屏口径一致、切换站点/时间窗无竞态覆写。

---

## 三、人机协作红线（AI 自主做 vs 必须由人亲手确认）

| 交给 AI 自主发挥并验证 | 必须由人亲自操作或明确授权 |
|---|---|
| 静态预渲染脚本、Schema `@graph` 生成与校验、干净路由、响应式与锚点偏移精修 | 账号注册/登录、密码、2FA、Passkey、人机验证（Google / CDN / 邮箱 / CMP 后台） |
| 多角色挑剔访客对抗盲审、排查文案与参数/隐私条款矛盾 | 真实照片/视频素材提供、真实业务参数、资质原件核验、法务条文定稿 |
| 表单持久化、CSV 防注入、防回执滥用、Mock SMTP 测试、POSIX 打包与独立验包脚本 | DNS 新增/核验真实授权、开启付费广告账户、提升付费 API 配额上限 |
| 编写 `doctor` 自检、GA4/GSC API 同步与报表代码、Local-First 归因看板与数据洁净开关 | 向真实客户外发邮件/消息、提交真实外部表单、不可逆删除数据或覆盖线上持久化目录 |
| 生成 WAF/反代/logrotate 配置草稿与无头浏览器脱敏回归脚本（拦截生产统计） | 在生产防火墙/SSH 改端口前确认备选连接畅通；正式发布上线到生产环境 |

---

## 四、公开 / 开源前脱敏与密钥防泄露自检清单

在提交代码到公开仓库或对外分享你的蓝图/实现前，务必让 AI 用自动化检索扫一遍全仓：

- [ ] `.gitignore` 已排除 `.env`、`.env.*`（仅保留 `.env.example`）、OAuth 凭据/Refresh Token、本地 SQLite 数据库、客户上传附件与运行日志；
- [ ] 全文检索确认零真实域名/子域、零真实邮箱/电话/IM/社媒账号、零公司抬头/工商号/税号、零测试报告或证书编号、零服务器 IP/私有端口/SSH 别名；
- [ ] 零 Google Cloud 项目 ID/项目号、GA4 媒体资源/衡量/数据流 ID、GTM 容器 ID、CMP 账户 ID、IndexNow 真实密钥、OAuth Client Secret 或 Refresh Token；
- [ ] 零本机盘符或用户目录私有绝对路径（如 `/Users/<name>/...`、`D:\...`）、零内部产品编码或可反推真实业务的行业私有细节。

---

> [← 返回主线蓝图 DIRECTION.md](../DIRECTION.md) · [返回仓库首页 README.md](../README.md)
