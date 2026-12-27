# Changelog

本仓库记录的是**蓝图原则、架构决策与实战避坑规则**的演进，不维护绑定特定技术栈的模板代码。

## v1.2.0 · 2026-12-27

同步独立专版仓 `search-to-lead-workbench` `v1.1.0` 审计升级（基于外部深度审查评估与 2026 年末平台变更实测核验）：

- **M4 / M5 上游防污染、AI 双口径与配额边界**：
  - 纳入 GA4 2026-09 原生 `Hostname Include` 白名单过滤器、冷启动 `Device-based` 报告身份（防 Google Signals 隐私阈值隐藏低样本）、GA4 2026-05 原生 `AI Assistant` + 自定义正则双口径、`Generative AI pages report (BETA)` 口径说明；
  - 注明 GA4 Consent Mode v2 行为建模门槛（1,000/天×7 天）、Safari ITP 7 天上限及同源 `HttpOnly` Cookie 首次/末次着陆页归因桥；补充 `returnPropertyQuota`（14,000/h 上限）与 `runFunnelReport` `v1alpha` 风险提示。
- **M6 2026 爬虫生态、AI Crawl Control 与 GDPR 边界**：
  - 更新 Google 官方 IP 清单至 `common-crawlers.json`（预警旧 `googlebot.json` 已弃用迁址、未跟随重定向易失效或陈旧），补齐 Anthropic `claude.com/crawling/bots.json` 与 Perplexity `perplexity.ai/*.json`，校准 `Web Bot Auth`（RFC 9421）为辅助信号；
  - 新增 Cloudflare 2026-09-15 AI Crawl Control **`Disallow AI Training`** 避坑（勿误用硬 `Block` 误伤 `Googlebot`）、HTML 限速建议放宽至 `15–20 reqs / 10s` 或 Challenge、离线免费 ASN 标注（`datacenter_suspected`）与 GDPR 动态 IP **VPS 内存清洗**约束。
- **M7 工作台归因硬锁、GSC 机器点击预警与冷启动路线**：
  - 链接专版仓新增的栈无关 `schema/sqlite-v1.sql` 与 `tests/golden-fixtures.json`（8 组边界断言）；
  - 模块 ④ 硬锁 GSC `page` `LEFT JOIN` GA4 `landingPage`（限 `Organic Search / google`，严禁 `pagePath`），模块 ⑥ 升级为同源脱敏归因桥，防失真红线扩至 8 条（新增 **GSC 4 信号机器人“幽灵点击”预警**、**4 天滚动回补 `data_state` + `n < 100` Wilson 95% 区间门控**）；
  - 明确 Cloudflare Free 套餐 `firewallEventsAdaptive` 限制与短窗 RUM `sampleInterval = 1` 核查，重构为冷启动友好的 **Phase 0 → Phase 3** 落地节奏并同步更新 `DIRECTION.md`、`README.md` 与 `docs/05-pitfalls-and-checklists.md`。

## v1.1.0 · 2026-12-26

- **独立拆分工作台专版仓库**：
  - 拆出独立公开仓库 [`loneryqt/search-to-lead-workbench`](https://github.com/loneryqt/search-to-lead-workbench)，专门服务已有网站、仅需搭建 Local-First 归因与流量巡检工作台的用户（脱离 M1–M6 整站建设内容，自带专属 AI 启动指令与完整专题子页）；本仓继续保留 `M1–M7` 全链路并在 `README.md`、`DIRECTION.md` 与 `docs/04` 提供双仓互链。
- **M4 AI 搜索 / GEO 校准（对齐 2026 官方口径与实证研究）**：
  - 将 `/llms.txt` 从“GEO 抓手”降级为“可选、低成本、无害、不当 KPI”，明确 Google Search 官方 `ai-optimization-guide` 不要求 AI 专用文件、机械 chunking、专门面向 AI 改写或特殊 Schema；
  - 将 `Content-Signal` 改为按商业模式决策（区分出版商与新品牌 B2B/SaaS/工具站，避免盲写 `ai-train=no`），注明省略语义、声明性边界、GSC `Syntax not understood` 无害提示及 GSC 生成式 AI 开关与 `Google-Extended` 的区别；
  - 补入非同质化一手内容、站外实体一致性（应对 `query fan-out`）、关键数字时间限定（严禁无实质变更篡改日期/`lastmod`）、Bing AI Performance / GSC / GA4 AI 引荐分组测量基线、`Web Bot Auth`（RFC 9421）爬虫身份核验，以及基于 `arXiv:2607.14035` 的证据强度梯度边界；
  - 同步对齐 `DIRECTION.md`、`README.md`、`docs/03-security-ops-and-release.md`、`docs/04-search-to-lead-workbench.md` 与 `docs/05-pitfalls-and-checklists.md`。
- **M6 边缘反商业爬虫与源站日志清洗实战升级**：
  - 补充 Cloudflare Free 套餐三大边缘坑：商业 SEO 爬虫（Ahrefs/Semrush/MJ12/DataForSEO 等）常在 `cf.client.bot` 白名单内须单独阻断（附带 SERP 间接估算的客观边界）、单条限速规则与排除策略，以及自用批量审计的零污染 `Self-QA` 专用放行通道；
  - 补充日志侧防误杀与高阶反爬指纹：旧浏览器正则锁死低版本上界防误杀 `Firefox 150+`、核验爬虫与缺失静态图标优先于 `404` 判定防同 IP 连坐、WebP+JPG 双图整站扒站器零误伤指纹。
- **M7 工作台防失真口径、本地回环安全与跨平台前端避坑**：
  - 新增 6 条统计口径防失真红线（跨层不双计且静态缓存不稀释恶意率、内存盐哈希跨天去重、纯自测地区窗口回退防泄露、UTC/PT 跨时区对齐与半日假警报、系统协议文件剔除与 ISO 国家代码归一化、同屏一致分子分母与独立纵轴分面趋势），并补充多站隔离与零追踪站点防 `NaN` 兜底；
  - 新增本地回环安全与工程防线（OAuth 切 `Production` 防 7 天过期、`state` 纯内存先于 `?error=` 校验、回环 `Host`/`Origin`/CSRF/`CSP`/`no-store`、`.env` 原子 `0600` 写回、出站 25MB 上限、Windows 经 `ssh` `stdin` 管道传脚本防 `ENAMETOOLONG` 与 `--` 选项注入）；
  - 新增控制台前端避坑（Fritsch-Carlson `monotoneX` 单调样条防过冲、Windows 1px 纵向假滚动条、`AbortController` 切换竞态守卫、监听防泄漏、弹出层互斥、安全 Markdown 预览与 `1024px` 紧凑排版）。
- **仓库护栏完善**：新增去私有化的 `AGENTS.md` 开源脱敏与按需加载规则，并在 `.gitignore` 补齐 `.obsidian/` 忽略项。

## v1.0.0 · 2026-12-20

首个模块化正式发行版（Modular Blueprint Release）：

- **结构拆分（主线清晰化）**：
  - 将原先 430+ 行的单文件长文拆分为轻量主线总览 [`DIRECTION.md`](./DIRECTION.md) + [`docs/`](./docs/) 下 5 个专题子页，清晰隔离「主线决策」与「实操注意事项 / 避坑细则 / 验收总表」；
  - 更新 `README.md` 与 AI 启动指令，支持 AI 先读主线定 MVP、再按需加载对应子页。
- **通用性升级（去行业化、去单栈绑定）**：
  - 全链路补齐 **B2B 询盘 / DTC 电商 / SaaS / 专业服务 / 内容站** 5 类商业模式的信任锚点、Schema 结构化数据、核心转化漏斗与可选后端对账对照；
  - 安全与发包模块明确拆分为 **Serverless / 边缘托管**、**全托管 SaaS 建站平台** 与 **自建 VPS + 反代** 三类托管形态。
- **M5 / M6 隐私合规与地理分流实战补强**：
  - 新增 GDPR/ePrivacy 法律边界与 Google AdSense IAB TCF 平台认证边界说明，附 5 类免费 CMP 方案选型表；
  - 新增 Consent Mode v2 Advanced 手动拦截顺序、基于 CDN 边缘国家头（如 `CF-IPCountry` / `CloudFront-Viewer-Country` / `X-Vercel-IP-Country`）的欧美地理分流、浏览器 `GPC` 自动拒绝广告、`Vary` + 分区 `ETag` 防串缓存与移动端横幅 CSS 网格防重叠避坑。
- **M5 / M7 数据防污染体系升级**：
  - 新增 GTM 容器「保存 ≠ 发布」坑与默认开启自动采集用户数据（PII 风险）拦截；
  - 汇总四层防污染闭环：GA4 网页端三项过滤器、自动化验收脚本拦截统计域名改断言 `window.dataLayer`、本地免统计浏览器、以及工作台默认三层洁净开关与合规扫描器去噪。
- **M1 / M3 / M4 / M6 工程安全补强**：
  - 新增自动回执防垃圾邮件中继（防原样回显访客姓名/URL + 蜜罐/人机校验 + 日上限）；
  - 新增独立核验待发包静态产物防预渲染过期、吸顶导航锚点偏移（`scroll-margin-top`），以及 `llms.txt` 与 IndexNow 实测爬取规律。

## 2026-12-19（初始发布）

- 首次发布彻底脱敏的独立站与 Search-to-Lead 开源蓝图单页初稿（`README.md`、`DIRECTION.md`、`LICENSE`）。
