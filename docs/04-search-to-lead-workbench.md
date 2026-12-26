# M7 实操与避坑：Search-to-Lead 本地归因工作台蓝图

> [← 上一页：M6 安全与发包](./03-security-ops-and-release.md) · [返回主线 DIRECTION.md](../DIRECTION.md) · [验收总表](./05-pitfalls-and-checklists.md)

当独立站已经按 `M1–M6` 稳定运行并产生自然搜索曝光、投放点击或转化行为后，可把本页交给 AI 单独构建一套轻量、全本地的归因工作台，用 Google 官方免费 API 回答最核心的商业问题：

> **到底哪组搜索词、哪个着陆页真正带来了高意向线索、注册或成交？访客又是在哪一步流失的？**

---

## 一、产品定位与通用架构原则

- **Local-First（全本地部署 · 数据零外传）**：推荐单进程轻量全栈（如 React / Next.js / Vue + 轻量 API + **本地 SQLite**，语言框架不限），所有 OAuth Token、历史词表与统计数据全部保存在你自己的电脑或私有主机，**不设任何中心化数据采集库**。
- **两层解耦 + 配置驱动（适用所有商业模式）**：
  - **核心必选层**：只依赖 **Google Analytics Admin/Data API + Google Search Console API**，开箱即可跨行业复用；所有主转化、直连互动、非目标分流与微转化漏斗事件均通过**外部配置文件（如 `events.config.json`）**自由映射（不写死为 B2B、电商或 SaaS 任一行业的事件名）；
  - **可选扩展适配器（Plugin Adapters）**：后端脱敏业务/订单/邮件健康对账、源站 Nginx/CDN 真假爬虫与合规扫描器日志解析、Bing Webmaster / 广告平台消耗数据对接等。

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

## 五、推荐落地节奏

1. **Phase 1（自用 MVP）**：搭起独立本地工程 + SQLite 增量库，接通 GSC + GA4 API（带生产主域/起始日/非内部流量默认洁净开关），先上线 **①–④ + ⑤ + ⑦ 机会词** 跑通业务闭环；
2. **Phase 2（体验与扩展完善）**：事件映射与站点配置全外置化，补齐 `doctor` 自检、代理配置、可选 `gcloud` 初始化脚本、后端脱敏对账适配器与合规扫描器去噪；
3. **Phase 3（可选对外公开发布）**：若打算提供给非技术用户零配置使用，用稳定界面录屏提交 `analytics.readonly` + `webmasters.readonly`（Sensitive 级、免 CASA）Google OAuth 验证，开放一键授权。

---

> 下一步：[跨模块高频踩坑速查、M1–M7 验收总表与人机边界 →](./05-pitfalls-and-checklists.md) · [返回主线 DIRECTION.md](../DIRECTION.md)
