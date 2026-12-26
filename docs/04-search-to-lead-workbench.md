# M7 实操与避坑：Search-to-Lead 本地归因工作台蓝图

> [← 上一页：M6 安全与发包](./03-security-ops-and-release.md) · [返回主线 DIRECTION.md](../DIRECTION.md) · [验收总表](./05-pitfalls-and-checklists.md)
>
> **只想搭建本地归因工作台，不需要整套建站与托管流程？** 已单独拆出独立公开仓库 [**search-to-lead-workbench**](https://github.com/loneryqt/search-to-lead-workbench)（纯工作台蓝图 + 专属 AI 启动指令 + 防失真口径、安全与前端可视化完整专题，开箱即用）。

当独立站已经按 `M1–M6` 稳定运行并产生自然搜索曝光、投放点击或转化行为后，可把本页交给 AI 单独构建一套轻量、全本地的归因工作台，用 Google 官方免费 API 回答最核心的商业问题：

> **到底哪组搜索词、哪个着陆页真正带来了高意向线索、注册或成交？访客又是在哪一步流失的？**

---

## 一、产品定位与通用架构原则

- **Local-First（全本地部署 · 数据零外传）**：推荐单进程轻量全栈（如 React / Next.js / Vue + 轻量 API + **本地 SQLite**，语言框架不限），所有 OAuth Token、历史词表与统计数据全部保存在你自己的电脑或私有主机，**不设任何中心化数据采集库**。
- **两层解耦 + 配置驱动（适用所有商业模式）**：
  - **核心必选层**：只依赖 **Google Analytics Admin/Data API + Google Search Console API**，开箱即可跨行业复用；所有主转化、直连互动、非目标分流与微转化漏斗事件均通过**外部配置文件（如 `events.config.json`）**自由映射（不写死为 B2B、电商或 SaaS 任一行业的事件名）；
  - **可选扩展适配器（Plugin Adapters）**：后端脱敏业务/订单/邮件健康对账、源站 Nginx/CDN 真假爬虫与合规扫描器日志解析、Bing Webmaster / 广告平台消耗数据对接等。
- **多站点隔离与零追踪站点兼容**：若一套工作台同时看多个域名（例如主业务站 + 零追踪合规/品牌核验静态站），各站必须维护**独立统计起始日**（汇总视图按各站基线独立起算并标明起算日），本地 SQLite 快照裁剪按 `site_id` / `zone_label` 分区保留（严禁全局 `LIMIT` 导致高频主站顶掉副站唯一快照）；对未接 GA4/源站的零追踪站点，汇总字段须显式做有限非负整数兜底、AI 简报按能力开关条件输出，防止 `Math.min(undefined, ...)` 静默产出 `NaN`。

---

## 二、授权方案定案：`gcloud` 能力边界与三档渐进式授权

### 1. 为什么不能写“无头浏览器自动点网页配 Google Cloud”？
1. **登录墙与风控拦截**：Google 登录受密码、手机 2FA、Passkey 与人机校验保护，无头浏览器自动登录极易触发风控，且存在主账号凭据泄露隐患；
2. **控制台 UI 改版频繁**：Google Cloud（如原 OAuth 同意屏幕已迁入 `Google Auth Platform`）与 GA4 后台菜单经常变动，写死点击路径很快就会失效；
3. **官方早已提供静默 CLI**：建项目与启用 API 只需几条标准 `gcloud` 命令即可稳定完成。

### 2. `gcloud` CLI 的真实能力边界
- **可 100% 静默完成（替代约 80% 网页点选操作）**：
  ```bash
  gcloud auth login
  gcloud projects create my-analytics-dash --name="Search-to-Lead Dashboard"
  gcloud config set project my-analytics-dash
  gcloud services enable analyticsadmin.googleapis.com analyticsdata.googleapis.com searchconsole.googleapis.com
  ```
  *(服务账号模式下)* 可直接用 `gcloud iam service-accounts` 在终端创建服务账号并导出 JSON 密钥，完全跳过 OAuth 同意屏幕。
- **做不到的两条硬红线（Google 政策限制，勿硬撞）**：
  1. 旧命令 `gcloud alpha iap oauth-clients` 仅专供 IAP 且后端接口已下线，无法纯靠 `gcloud` 创建通用 `Desktop app` / `Web` OAuth 客户端与同意屏幕；
  2. `gcloud` 默认自带的公共客户端 ID 被限制请求 `analytics.readonly` / `webmasters.readonly` 等分析范围，必须通过 `--client-id-file=client_secret.json` 传入自己的客户端或使用已过审应用。

### 3. 三档渐进式授权体系（按技术背景任选其一）

| 档位 | 适用人群 | 是否需要进 Google Cloud 网页 | 实现路径 |
|---|---|---|---|
| **A 档 · 一键授权（产品化终极形态）** | 不懂代码的普通用户 | **零配置** | 若未来面向公众发布托管或桌面应用：以正式官网、隐私条款与简短演示录屏通过 Google OAuth 验证。**`analytics.readonly` + `webmasters.readonly` 属 Sensitive Scope（非 Restricted），免昂贵 CASA 第三方安全审计，免费可过审**。过审后用户点一次 “Sign in with Google” 即可授权，Token 仅存本机。*(需要自动修改 Key Events 时再将 `analytics.edit` 拆为可选管理员模式。)* |
| **B 档 · 纯命令静默服务账号** | 自托管开发者 / 定时任务 | **不碰网页 OAuth，只跑 CLI** | `gcloud` 静默建项 + 开 3 个 API + `gcloud iam service-accounts` 生成 JSON 密钥；将生成的 `bot@<PROJECT_ID>.iam.gserviceaccount.com` 添入 GA4（查看者）和 GSC（只读用户）即可，无 Refresh Token 过期烦恼。 |
| **C 档 · `gcloud` + Desktop JSON + AI 伴飞** | 习惯“一处登录读名下全部站点”的自建用户 | **`gcloud` 开 API + 网页点 1 次下 JSON** | `gcloud` 建项目开 API 后精准打开创建 `Desktop app` 客户端页面；**人在正常浏览器亲自过登录和 2FA，AI 在旁核对 Scope/测试用户并接管本地 `client_secret.json` 解析、授权回调与资源匹配**。 |

---

## 三、第 0 步前置准备与开机 `doctor` 自检（零基础扫盲）

1. **网络环境与代理分流（最容易卡死的 3 个坑）**：
   - 需要稳定访问 `console.cloud.google.com`、`accounts.google.com`、`analytics.google.com`、`search.google.com/search-console` 与 `googleapis.com`（固定出口更少触发验证码）；
   - **浏览器通 ≠ 终端程序通**：本地 Node / Python / `gcloud` 常不自动继承浏览器代理。工作台应提供显式代理地址配置（自动注入 `HTTP_PROXY` / `HTTPS_PROXY`），或提示用户开启代理客户端的 **TUN 虚拟网卡模式**；
   - **本机环回回调必须免代理绕过（Bypass）**：桌面 OAuth 回跳 `http://127.0.0.1:<port>/oauth2callback` 时，代理软件必须把 **`127.0.0.1` 与 `localhost`** 加入直连绕过列表（部署在海外 VPS 则无此坑）。
2. **账号与组织策略**：准备 1 个同时具备目标站点 GA4（查看者/编辑者）与 GSC 验证权限的 Google 账号；企业 Google Workspace 账号需确认管理员未禁止未验证第三方应用接入。
3. **100% 免费且无需外币信用卡**：`searchconsole.googleapis.com`、`analyticsadmin.googleapis.com`、`analyticsdata.googleapis.com` 在标准配额内**完全免费**，建项目、开 API、建 OAuth 客户端或服务账号**均不需要绑定 Billing Account（信用卡）**（仅超额申请提额或混用 BigQuery/Cloud VM 等付费云服务时才需绑卡）。首次进入控制台仅需选地区并同意条款（偶见新号手机号校验）。
4. **建议内置开机 `doctor` 自检器**：
   - ① 检测 3 个官方 API 域名的 TLS 连通性与代理是否真正生效；
   - ② 检测 `127.0.0.1` 回调端口（`EADDRINUSE` 自动切换空闲端口 `0`）、绕过状态与旧标签过期 `state` 容错；
   - ③ 检测 3 个 API 启用状态、Token 权限范围完整度，并通过 `accountSummaries → dataStreams` 按域名/`G-XXXX` 精确匹配目标媒体资源。
5. **OAuth 7 天过期防线与本地回环安全基线（极易忽略）**：
   - **避免 OAuth 同意屏幕长期停在 `Testing`**：GCP OAuth 同意屏幕处于 `Testing` 状态时，Refresh Token 会被 Google 强制 **7 天失效**；自用工作台可将 Audience 切为 `Production`（以未验证状态自用，限 100 用户、首次需在警告页点 `Advanced` 放行，且**切换后须重新授权一次**刷新 Token）或直接选用 B 档服务账号，彻底摆脱每周重登；
   - **本地回环服务的纵深防护**：仅监听 `127.0.0.1` 并不能防 DNS Rebinding 或跨站 `POST`。服务端须强校验回环 `Host`（含 `[::1]` 与合法端口）、写接口强校验回环 `Origin` + 自定义防 CSRF 请求头、设置严格 `CSP`（`script-src 'self'`、`form-action 'none'`）与 `Cache-Control: no-store`；OAuth `state` 严格纯内存持有且在 `?error=` 分支**之前**强制校验（防止恶意页面触发 `<img>` 中止授权或在 `.env` 残留死键）；写回本地 `.env` 时拒绝 `\r`/`\n` 注入并走临时文件 `0600` 原子替换；出站 HTTP 客户端设响应体积上限（如 `25 MB`）；
   - **Windows 远程拉源站日志避坑**：若工作台需通过 `ssh` 执行远端日志解析脚本，切忌把长脚本 Base64 拼进命令行参数（Windows 极易触发 `spawn ENAMETOOLONG`），应通过 `ssh ... -- <host> 'python3 - <args>'` 经 `stdin` 管道直传，配 stdout 体积与超时双上限，并对所有主机参数做白名单校验（拒绝 `-` 开头并强制加 `--` 防 SSH 选项注入）。

---

## 四、工作台功能版图（核心 4 大基石 + 5 个扩展模块）

### 核心 4 大基石（MVP 必做）
1. **① 实时 30 分钟动态与事件验真流（`runRealtimeReport`）**：发版、上线着陆页或开新广告后的秒级验真器，即时确认配置的核心转化与互动事件入库，不必苦等标准报表 24–48 小时延迟。
2. **② 近 7 / 30 天转化总览与渠道/客群纯度拆分**：同屏汇总配置的主转化（如表单提交 / 下单 / 注册试用）、直连互动（邮箱/IM/预约）及辅助社媒互动（不混入转化率）；同步展示非目标分流占比，监控流量纯度。
3. **③ GSC 核心搜索词与着陆页排名（`searchAnalytics.query`）**：展示 Impressions / Clicks / CTR / Position，支持按 `query`、`page`、`country`、`date` 多维拆解。
4. **④ Search-to-Lead 落地页效率宽表**：以**规范页面路径**为主键合并 GSC 搜索表现与 GA4 真实转化，一眼定位：
   - **有流量却接不住转化** → 回到 `M2` 补信任证据、改首屏或精简表单；
   - **转化率高但排名靠后（第 2–3 页）** → 回到 `M1 / M4` 补内链、独立着陆页或优先开付费广告承接。

### 高价值扩展模块（⑤–⑨ · 按需迭代）
5. **⑤ 微转化漏斗 & 核心对象热度榜**：串联配置好的漏斗步骤（例如选品/看定价 → 加清单/购物车 → 打开表单/结账 → 最终转化），区分是“引流词不准”还是“中间步骤太繁琐/信任不足”；筛出高微转化但自然排名仍在第 2 页的产品/方案，优先建独立着陆页。
6. **⑥ 后端真实业务 & 通知健康对账面板（可选适配器）**：广告拦截器与 Consent Mode 会导致前端统计漏报约 **10%–30%**。仅拉取服务端**脱敏汇总指标**（日/周真实落盘线索或订单数、业务类型占比、`/healthz` 邮件/通知引擎健康状态，**严禁读取任何客户隐私原文**），用来校准前端损耗并及时发现通知通道故障。
7. **⑦ SEO 机会词雷达、收录监控 & 真假爬虫/合规扫描器巡检**：
   - 自动筛出“高曝光、排名第 6–20、CTR 偏低”的 Quick-Win 词；
   - 监控 GSC `sitemaps.list` 状态与 IndexNow 推送记录；
   - 可选解析源站日志，按官方 IP 段/rDNS 及 `Web Bot Auth`（RFC 9421）区分真假搜索与 AI 爬虫（`Googlebot`、`Bingbot`、`OAI-SearchBot`、`ClaudeBot`、`PerplexityBot`）及抓取进度（如部署可选 `/llms.txt` 可顺带观察），并把 **合规/监测扫描器（如 `Cookiebot/1.0` 等探针）单独归栏**，既不在 WAF 误封也不混入真人 PV。
8. **⑧ 来源媒介、AI 引荐归栏、三层数据洁净默认开关 & 发版时间标线（Deploy Annotations）**：
   - 对比自然搜索 / AI 引荐（`chatgpt.com`、`perplexity.ai`、`copilot.microsoft.com` / `copilot` 等）/ 社媒 / 邮件 UTM / 付费广告表现（早期 AI 引荐体量通常很小，仅作基线追踪）；
   - **默认开启三层洁净过滤开关（防历史测试与扫描器污染判断）**：
     1. **生产主域锁定（`hostName === '<your-prod-domain>'`）**：永久剥离 `127.0.0.1`、`localhost`、`file://` 与预览域测试数据（另提供「仅看测试域」一键切换供发版验真）；
     2. **正式统计起始日截断**：默认屏蔽上线前密集验收期的测试数据（可手动展开查看）；
     3. **目标市场 + 非内部流量过滤（`traffic_type != 'internal'`）** + 针对 GA4 API 无法按 UA/IP 过滤的合规扫描器流量，默认优先展示 **Engaged Sessions + 真实互动/转化事件**，并提供「排除无停留纯 `page_view` 异常峰值」去噪开关，结合模块 ⑥/⑦ 跨源核对；
   - 在折线图叠加改版、上线或广告调价的时间标线（Deploy Annotations），真实复盘每次动作的前后变化。
9. **⑨ 本地 SQLite 增量历史库 + 一键导出“AI 参谋简报”**：
   - 每日增量落盘本地 SQLite，突破 GSC 官方默认仅保留 **16 个月** 与单日配额限制，永久沉淀同比曲线；
   - 一键导出精简脱敏的 Markdown / JSON 周报，直接喂给任意大模型生成下周标题改写、落地页优化与广告调价建议。

---

## 五、实战防失真口径与控制台可视化避坑

1. **统计口径六条防失真红线**（详尽拆解见独立专版仓库 [**search-to-lead-workbench**](https://github.com/loneryqt/search-to-lead-workbench)）：
   - **跨层不重复计数，静态缓存不稀释恶意率**：边缘 404/403 与源站 404/403 直接相加会双计，把 80%+ 静态资源缓存直出塞进总请求分母会把真实恶意率严重稀释。非静态总入口应定义为 `边缘净硬拦（扣源站 403/429）+ 源站非静态回源`，且**仅对边缘与源站的日期交集**做跨层合成；静态缓存直出单独用徽标呈现；
   - **跨天去重拒绝拍脑袋系数（如 `* 0.72`）**：在采集端用**内存临时随机盐截断哈希**实算跨天后缀并集（零原始 IP 落盘）；源站同步固定拉满最长统计窗（如 28 天），查询时双端校验 `start_date` 与 `end_date` 完全命中，不匹配则显式降级而非静默拿短窗数据除长窗天数；
   - **「去自测地区」防纯自测窗口回退反向泄露**：当某时间窗全为站长所在地区自测流量时，剔除该地区会得到空数组——切忌用 `rows.length > 0` 作为是否回退主表的条件（否则反而把自测流量全量放回）；应检查国家表是否存在任意行，并基于含真实停留时长的宽表判定零互动爬虫日，无国家列的子表显式标注全地区口径；
   - **跨时区对齐与半日假警报**：源站日志按 `%z` 偏移统一转 UTC；48h 活跃告警用精确 UTC 毫秒时间戳 `Date.now() - 48h`（防止本地凌晨零点跨日吞掉数小时前的高危扒站）；牢记 GSC 日期口径是太平洋时间 **PT（`America/Los_Angeles`）**；发版对比若包含未结束 UTC 当日，须显式标注「当日进行中」，避免报“流量腰斩”假警报；
   - **系统协议文件、非 `GET` 与地区代码归一化**：落地页宽表主动剔除 `/llms.txt`、IndexNow 校验 `.txt` 等系统文件；真人页面浏览严格限定 `GET` + `200/304`；统一使用标准地区映射（如 `Intl.DisplayNames` + ISO-3→ISO-2）合并国家代码后再做 `LIMIT` 截断；
   - **同屏指标自洽与量级分面**：同一屏的 KPI 卡、分流条与日柱图必须共用同一套分子分母，异常雷达筛选项按互斥全集划分（总和恒等于明细行数）；数百次爬虫与十余位真人访客切忌压在同一 Y 轴，改用独立纵轴的分面同步趋势（Small Multiples）。
2. **控制台前端与 Windows 渲染四个暗坑**：
   - **单调三次样条零过冲**：累计曲线与零基线趋势禁用普通 Catmull-Rom 样条（平台期会鼓包“先升后降”甚至穿破 0 轴），改用 **Fritsch-Carlson 单调三次 Hermite 样条（`monotoneX`）**；
   - **Windows 1px 纵向假滚动条**：横向标签栏设 `overflow-x: auto` 会隐式激活 `overflow-y: auto`，叠加 `bottom: -1px` 下划线在 Windows Chromium 下会恒常出现假滚动条，应改 `bottom: 0` + `overflow-y: hidden; scrollbar-width: none;`；
   - **切换竞态、监听泄漏与弹出层体验**：快速切换站点/天数必须配 `AbortController` + 序列号守卫防慢响应反覆写；持久容器事件防重复绑定泄漏；多个 `<details>` 弹出层互斥并支持 `Esc` / 点击空白关闭；
   - **安全 Markdown 预览与 `1024px` 首屏排版**：导出简报做前端预览时先 `escape` 再渲染富文本并保留原文切换；`900–1180px` 宽度采用紧凑单行布局，避免 `1024×768` 首屏被 KPI 卡片塌成多行挤占主内容区。

---

## 六、推荐落地节奏

1. **Phase 1（自用 MVP）**：搭起独立本地工程 + SQLite 增量库，接通 GSC + GA4 API（带生产主域/起始日/非内部流量默认洁净开关），先上线 **①–④ + ⑤ + ⑦ 机会词** 跑通业务闭环；
2. **Phase 2（体验与扩展完善）**：事件映射与站点配置全外置化，补齐 `doctor` 自检、代理配置、可选 `gcloud` 初始化脚本、后端脱敏对账适配器与合规扫描器去噪；
3. **Phase 3（可选对外公开发布）**：若打算提供给非技术用户零配置使用，用稳定界面录屏提交 `analytics.readonly` + `webmasters.readonly`（Sensitive 级、免 CASA）Google OAuth 验证，开放一键授权。

---

> 下一步：[跨模块高频踩坑速查、M1–M7 验收总表与人机边界 →](./05-pitfalls-and-checklists.md) · [返回主线 DIRECTION.md](../DIRECTION.md)
