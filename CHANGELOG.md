# Changelog

本仓库记录的是**蓝图原则、架构决策与实战避坑规则**的演进，不维护绑定特定技术栈的模板代码。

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
