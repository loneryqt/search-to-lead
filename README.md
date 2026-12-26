# Search-to-Lead：交给 AI 落地的通用独立站建设与归因蓝图

> 不维护绑定单一框架的“开发版”代码模板。这里提供一套经过真实生产踩坑、**去行业化与技术栈解耦**的开源 **Blueprint（工程蓝图）**——从搭建可被搜索抓取的站点、建立真实信任与合规防线、保障表单/转化闭环、接入搜索引擎与 AI 搜索、做好零 PII 统计与多地区隐私分流、完成安全与稳定发包，到用 Google 官方免费 API 看清**哪组搜索词与着陆页真正带来了客户或成交**。
>
> **用法很简单**：把本仓库主线文档 [`DIRECTION.md`](./DIRECTION.md) 与一条启动指令交给你的 AI 编程助手，让它按你的商业模式（B2B 询盘 / DTC 电商 / SaaS / 服务型 / 内容站）、技术栈和现状按需裁剪、读取对应子页并落地验收。
>
> **已有成熟网站、只想要「本地归因与流量巡检工作台」？** 我们已将 M7 工作台拆出为独立公开专版仓库：[**loneryqt/search-to-lead-workbench**](https://github.com/loneryqt/search-to-lead-workbench)（纯工作台蓝图与专属 AI 启动指令，不含整站建站步骤，直接按需取用）。

**[阅读主线蓝图 DIRECTION.md](./DIRECTION.md) · [工作台独立专版仓 ↗](https://github.com/loneryqt/search-to-lead-workbench) · [本次更新要点（v1.1.0）](#本次更新要点v110--2026-12-26) · [复制 AI 启动指令](#怎么用3-步交给你的-ai) · [文档地图](#文档地图主线--5-个专题子页) · [CHANGELOG](./CHANGELOG.md) · [LICENSE (MIT)](./LICENSE)**

---

## 本次更新要点（v1.1.0 · 2026-12-26）

- **独立拆分「工作台专版」仓库（按需分流，告别无关建站上下文）**
  - 新建独立开源专版 [**loneryqt/search-to-lead-workbench**](https://github.com/loneryqt/search-to-lead-workbench)：面向已有网站、只想搭建 Local-First 归因与流量巡检控制台的团队，彻底剥离 M1–M6 建站细节，提供专属 AI 启动指令与 4 篇工作台专题细则；本仓库继续承担 `M1–M7` 全链路独立站建设与归因主线。
- **M4 AI 搜索 / GEO 口径校准（对齐 2026 官方口径与实证研究）**
  - 将 `/llms.txt` 降级为「可选、低成本、无害、不当 KPI」；`Content-Signal` 改为按商业模式决策（区分出版商与新品牌 B2B/SaaS，避免盲写 `ai-train=no`）；补齐一手内容、站外实体印证（应对 `query fan-out`）、关键数字时间限定（严禁伪刷新 `<lastmod>`）、Bing AI Performance / GSC / GA4 AI 引荐测量基线、`Web Bot Auth`（RFC 9421）与 `arXiv:2607.14035` 证据强度梯度边界。
- **M6 边缘反商业爬虫与日志防误杀实战补强**
  - 沉淀 Cloudflare Free 套餐三大边缘坑（商业 SEO 爬虫多位于 `cf.client.bot` 白名单须单独拦截、全 Zone 单条限速规则合并策略、自用批量审计零污染 `Self-QA` 通道）；
  - 补入源站日志清洗防误杀铁律（旧浏览器正则锁死低版本上界防误杀 `Firefox 150+`、核验爬虫与缺失静态图标优先于 `404` 判定防同 IP 连坐、WebP+JPG 双图整站扒站器零误伤指纹）。
- **M7 工作台防失真口径、本地回环安全与跨平台前端避坑**
  - 沉淀 6 条数据防失真红线（跨层不双计且静态缓存不稀释恶意率、内存盐哈希跨天去重、纯自测地区窗口回退防泄露、UTC/PT 跨时区与半日假警报、系统协议文件剔除与地区代码归一化、同屏一致分子分母与独立纵轴分面），并补齐多站独立基线与零追踪站防 `NaN`；
  - 补齐本地回环服务安全基线（OAuth 切 `Production` 防 7 天过期、`state` 纯内存先于 `?error=` 校验、Host/Origin/CSRF/CSP、`.env` 原子写回、Windows `ssh` `stdin` 管道防 `ENAMETOOLONG` 与选项注入），以及 `monotoneX` 单调样条、Windows 1px 假滚动条与 `AbortController` 并发守卫。
- **仓库工程护栏**：新增去私有化的 [`AGENTS.md`](./AGENTS.md) 脱敏与按需加载规则，并在 [`.gitignore`](./.gitignore) 补齐 `.obsidian/` 忽略项。历史版本要点见 [`CHANGELOG.md`](./CHANGELOG.md)。

---

## 写在前面

做独立站投流、广告分析和效果复盘，往往太吃亏了。

靠 SimilarWeb、Semrush、Ahrefs、SpyFu 这类第三方平台看数据，本质上大多是**平台抽样估算与推测**：来源归拢不清晰，滞后性严重，**新站点甚至根本没有数据**。其实 Google 早就提供了完整的官方 API，完全可以定制开发自己的 BI 数据分析；但在过去，这类开发动辄 10 万起步，还要加上后期的持续维护费。更残酷的是广告费——在看不清真实归因的情况下烧掉几十万甚至上百万再正常不过，确实冤枉。这些坑我真实踩过，也亏过不少钱、浪费了太多时间和精力。

AI 很好，但再强的 AI，也必须建立在**真实的业务场景和真实的需求**之上。我自己做的这套东西，也是从实际需求一点点长出来的，没有太多精力去另做一份“通用版代码”，更别说长期维护升级。

所以我认为最好的方式就是：**公布一份清晰分层的蓝图、一套可按需调用的专题文档、一条 Prompt，让你的 AI 按你的真实场景自行发挥。**

这是最好的时代，也是最坏的时代，共勉。

---

## 怎么用（3 步交给你的 AI）

1. **打开或新建你的网站项目目录**，把本仓库（[`DIRECTION.md`](./DIRECTION.md) 及 [`docs/`](./docs/) 目录）放进上下文，或直接让你的 AI 编程助手（Claude Code、Codex、Cursor、Windsurf、Antigravity、Gemini CLI 等）拉取/读取本仓库；
2. **复制下面整段指令发给 AI**，回答它问你的几个简单问题；
3. **先跑通最小闭环，再按需叠加**：让 AI 只针对你本轮选定的 1–2 个模块读取对应子页并严格验收，不要一口气堆砌全部模块。

```text
请先通读本仓库主线文档《DIRECTION.md》，先不要一次性读取或堆砌全部子页细节。

第一步：用简洁问题向我确认以下 6 项背景：
1. 我的商业模式与核心转化目标（B2B 询盘 / DTC 电商成交 / SaaS 注册试用 / 本地或专业服务预约 / 内容订阅变现）；
2. 目标市场与主要合规/审核要求（如 EU/UK GDPR、德语区法定披露、加州 CCPA/GPC、广告开户、产品或行业资质）；
3. 网站当前状态与偏好技术栈（从零新建 / 已有代码 / Shopify·WordPress 等建站平台）；
4. 托管与部署形态（Serverless 托管如 Cloudflare Pages·Vercel·Netlify / 自建 VPS+反代 / 托管 SaaS）；
5. 我的技术背景与网络环境（是否熟悉命令行·Git·DNS，是否需要配置代理访问海外 API）；
6. 我本轮最想先解决的 1–2 个核心问题（建站直出 / 信任与合规 / 表单与邮件闭环 / SEO 与 AI 搜索 / 隐私统计与防污染 / 安全运维与发包 / Search-to-Lead 归因看板）。

第二步：结合我的回答，从 M1–M7 中输出「本轮 MVP 必做」「后续迭代」「当前跳过」三档计划，并明确区分：
- 哪些步骤由你（AI）按对应 docs/ 子页细则自主实现并自检；
- 哪些步骤涉及账号登录、2FA、DNS 变更、真实素材、法务定稿或对外发信，必须由我亲自确认执行。

第三步：方案确认后，只加载本轮 MVP 对应的 docs/ 专题子页与《docs/05-pitfalls-and-checklists.md》，按我选择的技术栈量身落地，每完成一个模块必须给出可复现的验证证据，严禁跳过验收。
```

---

## 文档地图（主线 + 5 个专题子页）

本仓库将 **“做什么（主线）”** 与 **“怎么避坑和验收（子页）”** 彻底解耦：

| 文件 | 定位 | 什么时候读 |
|---|---|---|
| [`DIRECTION.md`](./DIRECTION.md) | **主线总览（必读入口）** | 了解整体设计哲学、AI 启动方法、5 类业务裁剪建议与 M1–M7 主线决策 |
| [`docs/01-site-trust-and-inquiry.md`](./docs/01-site-trust-and-inquiry.md) | **M1–M3 实操与避坑** | 静态直出/水合/响应式、信任与多角色买家盲审、不丢单表单/防回执滥用与邮件四件套 |
| [`docs/02-seo-geo-and-analytics.md`](./docs/02-seo-geo-and-analytics.md) | **M4–M5 实操与避坑** | 按商业模式选 Schema、4 梯队搜索与 GEO（一手内容/实体印证/`Content-Signal`/测量基线；`llms.txt` 可选）、免费 CMP 与欧美地理分流、GA4/GTM 防污染与 API 自动化 |
| [`docs/03-security-ops-and-release.md`](./docs/03-security-ops-and-release.md) | **M6 实操与避坑** | 托管平台 vs 自建 VPS 安全基线、四层防护、真假爬虫与合规扫描器、地理分流缓存防串、跨平台发包与独立验包 |
| [`docs/04-search-to-lead-workbench.md`](./docs/04-search-to-lead-workbench.md) | **M7 本地归因工作台** | Local-First 架构、多站隔离与零追踪兜底、三档授权与回环安全、防失真口径、①–⑨ 模块与前端可视化避坑（亦提供独立专版仓 [`search-to-lead-workbench`](https://github.com/loneryqt/search-to-lead-workbench)） |
| [`docs/05-pitfalls-and-checklists.md`](./docs/05-pitfalls-and-checklists.md) | **踩坑速查与验收总表** | 按症状反查高频大坑、M1–M7 完整验收清单、人机协作红线、开源/发布前脱敏防泄露自检 |

---

## 7 个模块速览（说人话版）

| 模块 | 说人话：解决什么问题 | 深入细则 |
|---|---|---|
| **M1 · 建站底座与网页直出** | 别让搜索引擎和 AI 打开网页看到空白；手机、平板、短屏笔记本都不乱版；发包前验证静态内容不过期 | [01-site-trust-and-inquiry.md](./docs/01-site-trust-and-inquiry.md#m1--站点架构静态直出与前端工程基线) |
| **M2 · 让访客敢信你 + 合规检查** | 为什么页面好看却没人下单/询盘？公开真实联系与主体证据、防假图与渠道冲突、用 AI 扮演多类挑剔访客做盲审 | [01-site-trust-and-inquiry.md](./docs/01-site-trust-and-inquiry.md#m2--信任构建合规披露与多角色对抗盲审) |
| **M3 · 表单/转化不丢单 + 邮件送达** | 先存数据再发邮件，发信服务挂了也不丢单；防 CSV 公式注入与自动回执被利用发垃圾邮件；配齐 DNS 邮件四件套 | [01-site-trust-and-inquiry.md](./docs/01-site-trust-and-inquiry.md#m3--表单转化闭环防滥用与邮件送达) |
| **M4 · 让 Google、Bing 和 AI 搜到你** | 按商业模式正确写 JSON-LD（无公开标价别乱套电商 Schema）；一键接 Bing/IndexNow 与 AI 测量基线；以一手内容、站外实体印证与按业务配置的 `Content-Signal` 应对 AI 搜索（`/llms.txt` 降级为可选） | [02-seo-geo-and-analytics.md](./docs/02-seo-geo-and-analytics.md#m4--技术-seoschemaorggeoai-搜索与多平台接入) |
| **M5 · 合规统计、地理分流与防污染** | 欧盟免弹窗/免费同意横幅与认证边界；按地区分流兼顾欧美合规与归因；挡住测试脚本和 GTM 误采 PII 污染数据 | [02-seo-geo-and-analytics.md](./docs/02-seo-geo-and-analytics.md#m5--零-pii-埋点隐私合规分流与防污染) |
| **M6 · 安全防护、轻量运维与稳定发包** | 区分托管平台与自建 VPS 各自关注点；挡扫描器和假爬虫但不误杀真爬虫/合规探针；防地理分流串缓存与跨平台打包坑 | [03-security-ops-and-release.md](./docs/03-security-ops-and-release.md) |
| **M7 · 看懂“哪来的客户”本地看板** | 用 Google 官方免费 API（免绑外币信用卡）把搜索词数据与真实转化合表，数据只存你本机；自带三层洁净过滤、防失真口径与 `doctor` 自检 | [04-search-to-lead-workbench.md](./docs/04-search-to-lead-workbench.md) · [独立专版仓 ↗](https://github.com/loneryqt/search-to-lead-workbench) |

---

## 本仓库「不包含」什么

- **没有“开发版”模板代码**：不绑定 Next.js / Astro / WordPress / Shopify / Cloudflare / VPS 任何一家，也不承诺维护框架代码或一对一部署排错；
- **没有任何真实私密或单行业私有信息**：全仓彻底脱敏且去行业化，不含真实域名、主体、IP、账号、项目号、邮箱或密钥；
- **不会替你越过安全与真实性底线**：账号登录/2FA、真实实拍与资质核验、法务条文定稿、DNS 变更、对外发信等动作仍需你自己确认执行。

## 版本与许可

- 版本历史见 [`CHANGELOG.md`](./CHANGELOG.md)，正式发行版同步发布在 GitHub **Releases**；
- 采用 [MIT License](./LICENSE)，欢迎自由参考、二次改编或直接交给你的 AI 使用。
