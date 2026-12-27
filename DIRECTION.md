# Search-to-Lead 通用独立站与归因蓝图 · 主线总览（`DIRECTION.md`）

> **定位声明**：这是一份**彻底脱敏、与技术栈和行业解耦的开源工程主线蓝图**。它把独立站从 `0 → 1` 建站、建立信任、打通转化闭环、获取搜索与 AI 流量、合规统计防污染、安全稳定发包，到自建本地 Search-to-Lead 归因工作台的**核心决策路径**浓缩在一页之中。
>
> **阅读方式**：先用 5 分钟通读本页理清主线与模块边界，再按需进入 [`docs/`](./docs/) 对应的专题子页查看具体实操细则、高频避坑与验收清单。

---

## 零、为什么只给蓝图，不维护“开发版”代码模板？

1. **起点与技术栈千差万别**：有人用 Next.js / Astro / Hugo，有人用 WordPress / Shopify / Webflow，有人偏好纯静态 HTML + 零依赖运行时或边缘计算；
2. **商业模式与需求阶段不同**：B2B 询盘、DTC 电商、SaaS 试用、专业服务预约、内容站各自关心的信任证据、Schema、转化事件与合规要求完全不同；
3. **重型模板极易过时**：强行绑定某套框架与目录结构，很快就会被依赖升级和接口变动拖垮；
4. **AI 编程助手已足够成熟**：把**稀缺且长效的架构判断、踩坑红线与验收标准**交给 AI，它就能结合你的项目现状生成最贴合的实现代码。

> **维护边界**：作者随实战踩坑持续更新本蓝图原则与避坑条目，不接受绑定单一框架的模板 PR，也不提供一对一部署排错。你可以按 `MIT` 协议自由使用与改编。

---

## 一、如何交给 AI 落地（3 步启动 + 按场景裁剪）

### 1. 启动步骤
1. 将本仓库（`DIRECTION.md` 与 `docs/`）放入项目上下文，或直接发给你的 AI 助手；
2. 发送下方启动指令，回答 AI 关于你业务与技术环境的 6 个问题；
3. **只挑当前最急需的 1–2 个模块先跑通验收**，再按需扩展，严禁一次性堆满全部复杂度。

### 2. 可直接复制的 AI 启动指令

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

### 3. 按场景与业务形态快速裁剪

| 你的当前场景 | 本轮 MVP 优先模块 | 可暂缓或大幅简化的部分 |
|---|---|---|
| **从零建站（非技术 / 轻技术团队）** | `M1` 直出与响应式、`M2` 信任与盲审、`M3` 不丢单表单/发信、`M4` 第 1–2 梯队收录 | 复杂 VPS 防护（优先用 Cloudflare Pages / Vercel / Netlify / 托管平台）、自建看板 |
| **已有官网 / 独立站，但没转化或广告不过审** | `M2` 多角色访客盲审与合规页、`M3` 邮件认证与防滥用、`M4` Schema 与独立着陆页、`M5` 转化事件与合规横幅 | 推翻重做整站技术栈 |
| **DTC 电商 / SaaS / 内容变现站** | 按各子页的**商业模式对照表**替换 `M2` 信任锚点、`M4` Schema 类型（如 `Product`/`SoftwareApplication`/`Article`）与 `M5` 转化漏斗 | 仅面向 B2B 询价篮或无标价目录的条款 |
| **自建 VPS + 反代 / 工程团队** | `M1`–`M6` 全链路基线（含三类托管安全选型、地理分流防串缓存、跨平台发包与独立验包） | 无（按业务裁剪字段即可） |
| **已有自然搜索或投放流量，想看清真实归因** | `M5` 零 PII 埋点 + 四层防污染 + API 拉数、`M7` Search-to-Lead 本地归因工作台（或直接使用独立拆分的 [**search-to-lead-workbench**](https://github.com/loneryqt/search-to-lead-workbench) 工作台专版仓） | 建站与重装部署部分 |

---

## 二、全链路模块地图

```mermaid
flowchart LR
    M1["M1 架构与静态直出"] --> M2["M2 信任、合规与盲审"]
    M2 --> M3["M3 转化闭环与邮件引擎"]
    M3 --> M4["M4 SEO / GEO / 多平台接入"]
    M4 --> M5["M5 隐私统计与防污染"]
    M5 --> M6["M6 安全加固与稳定发包"]
    M6 --> M7["M7 Search-to-Lead 归因工作台"]
    M7 -.->|"高潜词 / 漏斗卡点 / 独立着陆页"| M1
    M7 -.->|"补强信任证据与文案"| M2
    M7 -.->|"扩展精准长尾词与广告承接"| M4
```

> **核心闭环思想**：`M1–M6` 负责把网站建扎实、收口合规、接稳每一笔线索/订单并拿到干净数据；`M7` 负责把搜索词（GSC）与真实转化（GA4 + 可选后端对账）打通，反哺 `M1 / M2 / M4` 持续迭代，不再盲目烧广告费。

---

## 三、M1–M7 主线决策概览

下面每个模块只保留 **目标 + 主线步骤 + 致命红线 + 子页入口**；展开细则、反例与排错全部沉淀在 [`docs/`](./docs/)。

### M1 · 站点架构、静态直出与前端工程基线
- **核心目标**：确保搜索引擎、AI 爬虫与各终端用户首字节即读完整内容，版本迭代不坏链、不乱版。
- **主线动作**：
  1. 核心内容（导航、页脚、目录/定价、方案/特性、FAQ）必须**静态 HTML 直出（SSG/SSR/预渲染）**，浏览器端采用无闪烁水合；
  2. 建立**单一数据源（Single Source of Truth）**，同步驱动页面、筛选器与结构化数据，统一路由/SKU 命名并兼容历史迁移；
  3. 规范主域与无后缀干净 URL（`www` 与 `/index.html` 做 `301` 归一），过渡跳转页严格隔离统计与索引；
  4. 覆盖 `390px`、`768px`、`1024×640`（短高屏）、`1440px` 四类视口与吸顶锚点偏移检查。
- **致命红线**：严禁初始 HTML 留空容器仅靠 CSR 渲染；严禁发包时不核验预渲染产物与动态筛选计数是否一致。
- **详看细则**：[`docs/01-site-trust-and-inquiry.md#m1`](./docs/01-site-trust-and-inquiry.md#m1--站点架构静态直出与前端工程基线)

### M2 · 信任构建、合规披露与多角色对抗盲审
- **核心目标**：消除访客“像空壳、怕翻车、不敢付钱/留资”的心理阻力，同时满足目标市场法务与广告审核基线。
- **主线动作**：
  1. 提供公开直连联系渠道、真实运营主体/地域与响应时区（杜绝“全站只能填黑盒表单”）；
  2. 使用经得起核验的真实素材、诚实的价格/起订/交期/服务边界参考，避免夸大或自相矛盾；
  3. 合规与资质分层披露（首页放精炼锚点、专页区分现成文件 vs 组件/第三方基础设施级资质 vs 按需文件），法务页（`Contact` / `Privacy` / `Terms` + 区域法定页）与实际追踪策略 100% 同步；
  4. 上线前让 AI 扮演 **4–6 类挑剔的真实目标客群/审核视角**做盲审，清零 `P0` 信任硬伤。
- **致命红线**：绝不把未核实参数、第三方/组件级资质或未经证实的履约能力写成对外承诺；隐私政策文案不得与站点实际 Cookie/广告行为冲突。
- **详看细则**：[`docs/01-site-trust-and-inquiry.md#m2`](./docs/01-site-trust-and-inquiry.md#m2--信任构建合规披露与多角色对抗盲审)

### M3 · 表单/转化闭环、防滥用与邮件送达
- **核心目标**：确保每一条高价值线索/请求 100% 落盘不丢单，邮件进收件箱不进垃圾箱，同时防止表单被当作垃圾邮件跳板。
- **主线动作**（按商业模式适配自建表单 / 订单与订阅 Webhook / 预约 / Double Opt-In）：
  1. 严格执行服务端 **“先校验限流 → 再幂等原子持久化（如自建存储放 Web 根目录外）→ 最后异步/降级发通知”** 铁律；
  2. 区分目标转化与非目标分流（如大宗采购 vs 零买、商务合作 vs 售后支持）；如自建导出/上传，做好 CSV 公式注入转义与附件白名单/大小限制；
  3. 自动回执加防滥用护栏（蜜罐 + 无感人机校验 + 日发信上限 + 不原样回显未清洗的访客姓名/URL）；
  4. 配齐域名邮件认证四件套（`MX`、`SPF`、`DKIM`、`_dmarc`），如自建 SMTP 则用本地 Mock SMTP 验证成功发信与断连降级两条路径。
- **致命红线**：严禁仅 `console.log` 或强依赖第三方发信成功才返回成功；严禁把未清洗的用户输入原样拼进发给任意邮箱的自动回执。
- **详看细则**：[`docs/01-site-trust-and-inquiry.md#m3`](./docs/01-site-trust-and-inquiry.md#m3--表单转化闭环防滥用与邮件送达)

### M4 · 技术 SEO、Schema.org、GEO（AI 搜索）与多平台接入
- **核心目标**：用最小维护成本同时拿稳传统搜索引擎（Google / Bing / 区域引擎）与 AI 搜索引擎（ChatGPT / Perplexity / Claude）的准确收录。
- **主线动作**：
  1. 按商业模式正确构建 JSON-LD `@graph`（`Organization`、`WebSite`、`BreadcrumbList`、`FAQPage` + 匹配业务的 `Product` / `ItemList` / `SoftwareApplication` / `Service` / `Article`）；
  2. 按 ROI 梯队接入：**GSC（网域 DNS TXT 验证） → Bing（从 GSC 免验证一键导入）+ IndexNow 秒推 → GEO（基础 SEO + 一手内容与站外实体印证 + 按业务配 `Content-Signal` + 测量基线；`/llms.txt` 降级为可选、不当 KPI）→ 视觉/社媒 `sameAs` 与区域引擎**；
  3. 为核心投放词与高意图主题建设**独立静态着陆页**，不把所有搜索与广告流量都丢进首页。
- **致命红线**：无公开标价/评价的页面严禁硬套电商 `Product` Schema（必报红）；新增 DNS 验证 TXT 时只允许 `Add record`，严禁覆盖既有邮件记录；内容无实质变更时严禁篡改发布日期/`<lastmod>` 假装新鲜，新品牌勿照抄默认模板盲写 `ai-train=no`。
- **详看细则**：[`docs/02-seo-geo-and-analytics.md#m4`](./docs/02-seo-geo-and-analytics.md#m4--技术-seoschemaorggeoai-搜索与多平台接入)

### M5 · 零 PII 统计、隐私合规分流与防污染体系
- **核心目标**：在合法合规前提下拿到干净、可归因、不被自测与扫描器污染的第一方数据，并用脚本自动化管理与拉数。
- **主线动作**：
  1. 一站点一独立媒体资源，优先原生衡量 ID；所有自定义事件严守 **零 PII 红线**，主转化（`ONCE_PER_SESSION`）与辅助社媒/非目标行为严格分离；
  2. 按业务角色与目标市场选配隐私方案：**免弹窗无 Cookie 模式** / **开源免费横幅** / **认证 CMP**；若兼顾欧盟严格同意与北美广告再营销，在服务端/边缘按 CDN 国家头做**欧美地理分流 + 浏览器 `GPC` 自动拒绝广告 + 页脚偏好弹窗**；
  3. 建齐 **四层防污染防线**：关闭 GTM 默认自动采集用户数据并「提交发布」、GA4 启用 **2026-09 `Hostname Include` 白名单与冷启动 `Device-based` 报告身份**、**自动化测试脚本一律拦截统计域名改断言 `window.dataLayer`**、为站长准备专用免统计浏览器（低流量新站难触达 Consent Mode 建模门槛且受 Safari ITP 7 天限制，核心表单建议补同源 `HttpOnly` Cookie 归因桥）；
  4. 按需通过 Desktop OAuth + Admin/Data API 双 Scope（`analytics.edit` + `analytics.readonly`）自动同步事件与拉取实时/标准报表。
- **致命红线**：`gtag('consent', 'default', ...)` 必须同步先于 `gtag.js` 执行；任何埋点事件严禁携带姓名、邮箱、电话、地址或正文；自动化验收脚本严禁向生产统计发包。
- **详看细则**：[`docs/02-seo-geo-and-analytics.md#m5`](./docs/02-seo-geo-and-analytics.md#m5--零-pii-埋点隐私合规分流与防污染)

### M6 · 安全加固、缓存治理与稳定发包规范
- **核心目标**：按托管形态做好恰到好处的安全边界，拦恶意扫描不误伤真搜索引擎/AI 爬虫/合规扫描器，并杜绝跨平台发包事故。
- **主线动作**：
  1. 落实**预览期双重 `noindex` → 上线日双端同步解除**的双闸门；
  2. 按托管形态分轨加固：**Serverless / 边缘托管** 管 WAF、缓存排除与平台 Secrets；**全托管 SaaS** 管账号 2FA、插件审计与隐私合规；**自建 VPS + 反代** 落实四层纵深防护（边缘 WAF 豁免管理子域 + 管理面 Zero Trust + 源站 `geo $realip_remote_addr` 防绕过 + 系统/日志轮转与前导多斜杠折叠）；
  3. 用最新官方 IP JSON（Google 已迁至 **`common-crawlers.json`**、Anthropic/Perplexity `.ai`）、rDNS 或 CDN 边缘校验字段区分真假爬虫（`Web Bot Auth` 仅作辅助信号），**不封禁合规扫描器**，Cloudflare AI Crawl Control 选用 **`Disallow AI Training`** 勿误拦 `Googlebot`；启用按国家分流 HTML 时必配 **`Vary` 国家头 + 分区 `ETag`** 防串缓存；
  4. 上线前对**实际待发产物包**做独立验收，永不覆盖线上持久化目录（自建打包由 Windows 发往 Linux 时强制 POSIX `/` 路径 + SHA-256 校验 + UTC 时间戳对齐）。
- **致命红线**：严禁仅凭 UA 封禁真爬虫；严禁在地理分流动态 HTML 上开启无 `Vary` 的边缘共享缓存；严禁自建发包时覆盖持久化目录或使用 Windows `Compress-Archive` 向 Linux 发包。
- **详看细则**：[`docs/03-security-ops-and-release.md`](./docs/03-security-ops-and-release.md)

### M7 · Search-to-Lead 本地归因工作台蓝图
- **核心目标**：低成本、全本地（Local-First）合并 GSC 搜索词与 GA4/后端真实转化数据，回答“哪组词、哪张页真带来了有效客户，访客卡在哪一步”。
- **独立专版仓库**：如果你已经拥有运行中的独立站，只想聚焦“本地归因与流量巡检工作台”而跳过 `M1–M6` 建站流程，可直接前往独立拆分的 [**search-to-lead-workbench**](https://github.com/loneryqt/search-to-lead-workbench)。
- **主线动作**：
  1. 采用 **全本地轻量全栈 + SQLite 增量历史库**（随独立专版仓提供栈无关 `schema/sqlite-v1.sql` 与 `tests/golden-fixtures.json` 契约），将核心层（GSC + GA4 + 可配置事件映射）与可选插件层（第一方同源 `HttpOnly` 脱敏线索归因桥、VPS 内存清洗日志、Bing/CDN）解耦，并支持多站隔离与零追踪站点兼容；
  2. 放弃脆弱的无头浏览器点网页配置方案，在 **三档授权** 中首选 **B 档服务账号**（避免 OAuth 7 天过期与 Token 上限）；配套开机 **`doctor` 自检**（含 GA4 `returnPropertyQuota` 14,000/h 余量与 Cloudflare Free GraphQL 边界）及 **本地回环安全加固**；
  3. 遵循冷启动友好的 **Phase 0–3** 路线与 **8 条防失真口径**（锁定 `landingPage` + Google Organic 关联、`n < 100` Wilson 95% 区间门控、**GSC 4 信号机器点击预警**、4 天滚动回补 `data_state`、跨层不双计与静态缓存不稀释）。
- **致命红线**：绝不上传凭据或客户 PII；严禁误用 GA4 `pagePath` 代替 `landingPage` 或漏查 GSC 机器点击；禁止静态缓存稀释恶意率、边缘与源站 404 双计及把 EU 裸日志拉回境外清洗。
- **详看细则**：[`docs/04-search-to-lead-workbench.md`](./docs/04-search-to-lead-workbench.md) · 独立专版 [**search-to-lead-workbench**](https://github.com/loneryqt/search-to-lead-workbench)

---

## 四、专题子页与验收总索引

| 子页 | 核心内容 | 对应模块 |
|---|---|---|
| [`docs/01-site-trust-and-inquiry.md`](./docs/01-site-trust-and-inquiry.md) | 静态直出与响应基线、5 类商业模式信任/盲审对照、先落盘后发信、防自动回执滥用与邮件认证 | `M1` `M2` `M3` |
| [`docs/02-seo-geo-and-analytics.md`](./docs/02-seo-geo-and-analytics.md) | 5 类商业模式 Schema/事件对照、4 梯队搜索与 GEO、免费 CMP 与认证边界、欧美地理分流 + GPC、GTM/GA4 四层防污染与 API 自动化 | `M4` `M5` |
| [`docs/03-security-ops-and-release.md`](./docs/03-security-ops-and-release.md) | 托管平台 vs 自建 VPS 安全基线、四层防线踩坑、真假爬虫与合规扫描器、地理分流缓存防串、Windows→Linux 发包与独立验包 | `M6` |
| [`docs/04-search-to-lead-workbench.md`](./docs/04-search-to-lead-workbench.md) | Local-First 工作台架构与多站/零追踪兼容、`gcloud` 与 A/B/C 授权、代理/`doctor` 与回环安全、①–⑨ 模块、8 条防失真口径与前端避坑（亦提供独立专版仓） | `M7` |
| [`docs/05-pitfalls-and-checklists.md`](./docs/05-pitfalls-and-checklists.md) | 跨模块高频大坑速查表、M1–M7 逐章完整验收清单、人机分工边界、公开/开源前脱敏与密钥防泄露清单 | 全局 |
