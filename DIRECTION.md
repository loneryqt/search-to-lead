# 做独立站，不想再白烧广告费？交给 AI 落地的建站与数据分析蓝图（`DIRECTION.md`）

> **定位声明**：这是一份**彻底脱敏的开源工程蓝图（Blueprint / Spec / Anti-Pitfall Playbook）**，沉淀自真实独立站从 `0 → 1` 建站、合规审核、询盘闭环、搜索引擎与 AI 搜索接入、源站安全加固到归因工作台的全链路实战踩坑。
>
> **这不是**一套代码模板、脚手架或“开发版”仓库；**不包含**任何真实域名、品牌、公司主体、IP、账号、项目号、邮箱或特定行业私有数据。

---

## 写在前面

为什么要做这件事？因为做独立站投流、广告分析和效果复盘，往往太吃亏了。

靠 SimilarWeb、Semrush、Ahrefs、SpyFu 这类第三方平台看数据，本质上大多是**平台抽样估算与推测**：来源归拢不清晰，滞后性严重，**新站点甚至根本没有数据**。其实 Google 早就提供了完整的官方 API，完全可以定制开发自己的 BI 数据分析；但在过去，这类开发成本高又繁琐，动辄 10 万起步，还要加上后期的持续维护费。更残酷的是广告费——在看不清真实归因的情况下烧掉几十万甚至上百万再正常不过，确实冤枉。这些坑我真实踩过，也亏过不少钱、浪费了太多时间和精力。

AI 很好，但不管怎么样，用 AI 都必须建立在**真实的业务场景和真实的需求**之上。我自己做的这套东西，也是从实际需求一点点长出来的，确实没有太多精力去另做一份“通用版”，更别说长期维护升级。

所以我认为最好的方式就是：**公布一份蓝图、一份文档、一条 Prompt，让你的 AI 自行发挥。**

这是最好的时代，也是最坏的时代，共勉。

---

## 零、为什么只给蓝图，不维护“开发版”模板？

我**不会**在这个仓库里维护一套“开箱即跑的开发版模板代码”，原因很简单：

1. **每个人的起点完全不同**：有人用 Next.js / Astro / Hugo，有人用 WordPress / Shopify，有人偏好纯静态 HTML + 零依赖 Node 或 Cloudflare Workers；
2. **每个人的能力视角与需求完全不同**：零代码外贸/DTC 卖家只需要先让网站“可信、被搜到、不丢询盘”，独立开发者关注部署成本和自动化，全栈工程师则想深度定制归因看板与安全规则；
3. **万能模板的维护成本极高且容易过时**：强行绑定某一门框架和一套目录结构，半年就会被依赖更新和接口变动拖成负担；
4. **AI 已经足够成熟**：现代 AI 编程助手（Claude Code、Codex、Cursor、Windsurf、Antigravity、Gemini CLI 等）完全有能力**读懂一份高质量的蓝图、结合你现有的项目结构与个人水平，量身生成最适合你的代码并完成校验**。

**本文件的唯一目标**：把真正稀缺且保值的部分——**架构判断、真实踩坑记录、防误杀/防丢单/防报错红线、验证标准与人机分工边界**——整理干净，剩下的实现交给你的 AI 自由发挥。

> **维护边界说明**：作者仅随后续实战补充新原则与踩坑条目，不承诺适配特定框架代码、不接受绑定某套技术栈的模板 PR，也不提供一对一部署排错。你可以按 `MIT`（思路/规则参考）或 `CC BY 4.0`（文档改编）的方式自由使用与二次创作。

---

## 一、如何使用这份蓝图（交给你的 AI · 3 步启动）

1. **新建或打开你的项目目录**，把本文件放进对话上下文（或直接粘贴给你的 AI 助手）；
2. **复制下面的启动提示词发给 AI**，回答它针对你实际情况提出的几个问题；
3. **按模块渐进落地**：不要一口气全上，先跑通最小闭环，再逐个叠加进阶模块。

### 可直接复制的 AI 启动提示词

```text
请先通读这份《DIRECTION.md》开源蓝图。
不要照搬任何预设框架，也不要一次性给我堆砌全部模块。

第一步：先向我确认以下 6 项背景（用简洁问题问我）：
1. 我的行业与商业模式（B2B 询盘 / 批发零售 / DTC 电商 / SaaS / 服务型 / 内容站）；
2. 目标市场与主要合规/审核需求（如 EU/UK GDPR、德语区 Impressum、北美广告开户、产品安规等）；
3. 网站当前状态与偏好技术栈（从零新建 / 已有代码或 SaaS 站点）；
4. 托管与部署方式（Cloudflare Pages/Workers、Vercel、低配 VPS、云主机、托管建站平台等）；
5. 我自己的技术水平与网络环境（是否熟悉命令行/Git/DNS、是否需要配置代理访问海外 API）；
6. 我本轮最想先解决的 1–2 个问题（建站上线 / 信任与合规 / 表单不丢单 / SEO 与 AI 搜索 / 统计归因 / 安全加固 / Search-to-Lead 看板）。

第二步：根据我的回答，从蓝图的 M1–M7 中裁剪出「本轮必做（MVP）」「后续再做」「无需采用」三档清单，并明确区分：
- 哪些步骤由你（AI）自主编码、测试并按每章验收标准自检；
- 哪些步骤涉及账号登录、2FA、DNS 授权、真实素材、法务承诺或外发邮件，必须由我亲手确认执行。

第三步：确认方案后，按我选择的栈量身实现，每完成一个模块就给出实际验证证据，严禁跳过验收。
```

### 按场景与人群裁剪参考

| 你的情况 | 本轮优先取用模块 | 可暂时跳过的部分 |
|---|---|---|
| **零代码/半技术卖家，刚准备上线独立站** | `M1` 核心直出与路由、`M2` 信任与买家盲审、`M3` 不丢单表单、`M4` 第 1–2 梯队收录 | 复杂四层 VPS 加固（改用托管平台如 Cloudflare Pages/Netlify）、自建 SQLite 看板 |
| **已有 B2B 官网，但一直没询盘或广告不过审** | `M2`（重点做多角色买家 AI 评审）、`M3` 邮件认证四件套、`M4` Schema 与独立着陆页、`M5` 转化漏斗 | 重构整站技术栈 |
| **自建 VPS + 独立开发 / 技术型团队** | `M1`–`M6` 全链路基线（含发包与防绕过规则） | 无（按业务裁剪字段即可） |
| **已上线且有自然搜索/投放流量，想做归因复盘** | `M5` 零 PII 事件 + API 自动化、`M7` Search-to-Lead 本地归因工作台 | 建站与重装部署部分 |

---

## 二、全链路模块地图

```mermaid
flowchart LR
    M1["M1 架构与静态直出"] --> M2["M2 信任、合规与盲审"]
    M2 --> M3["M3 询盘闭环与邮件引擎"]
    M3 --> M4["M4 SEO / GEO / 多平台接入"]
    M4 --> M5["M5 零 PII 统计与 API 自动化"]
    M5 --> M6["M6 安全加固、运维与发包"]
    M6 --> M7["M7 Search-to-Lead 归因工作台"]
    M7 -.->|"高潜词 / 漏斗卡点 / 独立着陆页"| M1
    M7 -.->|"补强文案与信任证据"| M2
    M7 -.->|"拓展精准长尾词与广告承接"| M4
```

> 所有模块均**与技术栈解耦**。下面每个模块只讲：**核心原则、真实踩坑、以及交给 AI 自检的验收标准**。

---

## 三、模块 M1 · 站点架构、静态直出与前端工程基线

### 1. 核心原则与踩坑红线

1. **消灭 CSR 空容器，核心内容必须静态 HTML 直出 + 无闪烁水合**
   - 导航、页脚、分类/产品目录、解决方案、FAQ 等核心内容**严禁**只在初始 HTML 留一个空 `<div>` 靠客户端 JS 渲染。
   - 若项目使用前端数据驱动生成页面，构建/发包前应运行**幂等静态预渲染脚本**（含标签深度平衡校验），确保 `Googlebot`、`Bingbot`、`OAI-SearchBot`、`PerplexityBot` 首字节直读完整正文。
   - 客户端 JS 水合时先检测容器是否已有预渲染节点；默认无筛选/无本地角标变化时**跳过重写 `innerHTML`**，保持 `CLS = 0` 且零闪烁。
   - **跑马灯/无缝轮播静态去重**：静态源文只输出 **1 组**主卡片（防止搜索引擎与源码里出现双倍重复文本和重复 `<h3>`）；浏览器水合后再克隆第二组衔接容器，并给克隆节点加上 `aria-hidden="true"`、`inert` 与 `tabindex="-1"`；同时防止自动平滑滚动与手动左右箭头冲突。

2. **单一数据源（Single Source of Truth）+ 编码统一 + 无损兼容**
   - 把目录/方案/FAQ/主体信息集中在同一份结构化数据源，驱动静态预渲染、客户端筛选与 JSON-LD 生成，杜绝“页面写一套、Schema 写一套、文档写一套”。
   - 从第一天起统一 SKU / 产品 / 路由命名体系（避免混用多套前缀或把年份写死进长期编码）；若中途改名，在前端维护一张旧标识映射表，自动迁移用户本地缓存（如 `localStorage` 清单）并重定向旧锚点（`#sku-OLD` → `#sku-NEW`）。

3. **规范 URL、无后缀干净路由与过渡页隔离**
   - 站内返回首页链接统一写 `./`（或 `/`），锚点写 `./#faq`，不写 `./index.html`。
   - 服务端/CDN 统一配置 `301` 归一：`www.<domain>` → `<domain>`、`/index.html` → `/`。
   - 废弃页/过渡跳转页保持 `noindex, follow` + `robots.txt Disallow` + **零统计代码**（避免跳转双计 PV）。

4. **真实用户与海外环境细节坑**
   - **避免滥用 `<code>` 标签**：浏览器网页翻译插件遇到内联 `<code>` 常会出现空括号 `()` 或字符串位移乱码；法务/合规页与正文优先使用普通文本排版。
   - **隐藏态兜底 CSS**：全局补充 `[hidden] { display: none !important; }`，防止被 `.form-field { display: flex/grid; }` 之类的布局规则意外覆盖导致条件表单项删不掉。
   - **字体自托管（EU/DE 合规）**：面向欧盟尤其是德国市场时，优先自托管 Web 字体而非外链第三方字体 CDN（避免类似德国 *LG München 2022* 判例的 GDPR 风险）。
   - **多端响应式底线**：除了常见手机（`390px`）与桌面（`1440px`），务必测试平板（`768px`）和**短高屏笔记本（如 `1024×640`）**；右下角浮动客服/即时通讯按钮应在滚至页脚区域时自动淡出隐藏，避免遮挡页脚关键链接或版权说明。
   - **可访问性与字阶**：辅助小标签/eyebrow/页脚说明不要为了“高级感”缩到不可读的极小字号，确保对比度达标。

### 2. 交给 AI 的验收标准（M1）

- [ ] 禁用 JS 查看每个核心规范页的初始 HTML，标题、正文、导航、页脚、目录与 FAQ 均可完整读取；
- [ ] 全站规范页无 `noindex`、无重复主卡片文本、无死链、无控制台报错与失效图片；
- [ ] `www` 与 `/index.html` 均返回 `301` 到主域规范 URL；
- [ ] 在 `390px`、`768px`、`1024×640`、`1440px` 下全部核心页面 `overflowX === false`（零横向溢出），浮动按钮不遮挡页脚交互元素。

---

## 四、模块 M2 · 信任构建、合规披露与“多角色买家 AI 对抗盲审”

很多独立站视觉上已经超过同行，却依然零询盘——核心问题往往不是“不够好看”，而是**像空壳、怕翻车、不敢信**。

### 1. 六条信任与合规硬规则

1. **必须有公开直连联系方式 + 真人感 + 地址/办公时区**
   - “全站只能填表”在 B2B 买家眼里几乎等同于空壳或低信任度。至少公开：企业域名邮箱（建议带一键复制按钮）、办公所在城市/区域、办公时间与明确时区（如 `GMT+8` / `EST`），以及官方真实使用的即时通讯或电话。
   - 若同时提供直连邮箱与表单，区分不同接待职责（如业务询盘邮箱 vs 合规/法务邮箱）。

2. **真实素材防穿帮（避开两大雷区）**
   - **雷区 A（纯 AI 概念图伪装实拍）**：买手与专业采购顾问很快能看出渲染痕迹，一旦被判定“虚假门面”，信任直接归零。哪怕先放几张手机实拍（门头/办公环境/产线/样品/仓库/打包台），也远胜精美但失真的假场景图。
   - **雷区 B（直接搬用零售平台旧图）**：专业买手会用 Google Lens / 反向搜图。若搜出同款零售店铺，会立即引发“渠道冲突 / 是否会在电商平台跟我抢生意”的戒备。

3. **商业信息给参考区间，拒绝满屏“确认后告知”**
   - 把 MOQ、交期、样品政策、付款与贸易术语写成诚实、可执行的参考区间（并注明最终以正式报价单为准），不要让所有卡片都写“Confirmed on quote”，否则成熟买手根本不会填表试探。

4. **主体与合规分层披露（反防御感写法）**
   - 首页只放精炼的信任锚点（核心资质/测试徽标、产地、直连入口），不要在首页大段堆砌测试报告编号和法律术语（读起来像在辩解）。
   - 合规专页清晰分层：
     - **现成可立即核验的基线文件**（如基准型号测试报告，注意标清实验室资质与适用型号范围）；
     - **组件级认证 vs 整机报告**（严禁拿电源/配件厂的证书冒充整机认证，必须紧贴标注适用范围）；
     - **按订单/型号/客户要求补测或签发的文件**（如定制版声明、最新法规批次测试、带包装/运输要求的文件）。
   - **多主体/关联品牌管理**：如果存在多个关联实体（例如工厂/贸易主体、本地化结算关联主体、早期零售测试线），务必讲清各自职责边界、避免在主站制造渠道冲突与“空壳注册地”联想；必要时为关联主体建一个**极简、零追踪、双向互链的纯净核验单页站**（静态托管即可），供买手背调互证。
   - **公开外部记录一致性自检**：确保官网自述与公开工商/税务号（可直链官方核验入口）、商标记录、海关/贸易数据、收款对公账户抬头、以及视频连线/第三方验厂（PSI）承诺**相互印证**；遇到容易被误读的注册地址（如园区内办公间），主动前置“欢迎实时视频看厂/办公与第三方验货”。

5. **法务与审核基础页齐全（兼顾广告开户）**
   - 必备独立页面：`Contact`、`Privacy Policy`、`Terms of Service`；面向德国等特定法域时补齐 `Impressum` 等法定披露页。
   - **数据边界诚实原则**：未核实的产品参数、防护等级、尺寸、交期、认证范围**绝不写成对外承诺**；不同字段间严禁自相矛盾（例如卡片标高规格而备注写“待确认”）。

6. **独门实用法：上线前让 AI 做“多角色买家对抗盲审”**
   - 不要只问 AI“我网站哪里可以优化”，而要让它**分别扮演 4–6 位挑剔的真实目标角色**（例如：① 大型批发采购总监 ② 连锁零售品类经理 ③ 注重法规的欧洲进口商 ④ 自有品牌/贴牌卖家 ⑤ 中小独立店主 ⑥ 专查公开记录的第三方背调顾问）。
   - 每位角色按固定剧本审查：**10 秒第一印象 → 查产品数据一致性 → 查主体/图片/合规漏洞 → 回答“会不会发询盘、哪里扣分、最想看到什么”**，最后汇总出 `P0 / P1 / P2` 整改表。

### 2. 交给 AI 的验收标准（M2）

- [ ] 全站至少可找到真实企业邮箱、办公地域/时区与合法主体标识；零 `Preview` / `Placeholder` / 内部调试字段残留；
- [ ] 全站产品/服务参数无自相矛盾，外购组件认证与整机报告边界清晰；
- [ ] `Contact`、`Privacy`、`Terms`（及目标市场法定页）全部可访问、已纳入路由与 Sitemap；
- [ ] 完成一轮多角色模拟买家盲审并清零所有 `P0` 级信任硬伤；**真图、真实地址、真实法务承诺与资质原件核验须由人完成**。

---

## 五、模块 M3 · 询盘 / 表单闭环与零依赖邮件引擎

### 1. 前端交互与安全设计

- **跨页持久化清单（Quote Sheet / 意向篮）**：B2B 买家常在多个系列间挑选；使用 `localStorage` 跨页保存已选条目与规格，支持一键导出 CSV 清单。
- **CSV 导出防公式注入**：导出前对以 `=`、`+`、`-`、`@`（或前导空白后接上述字符）开头的单元格做安全转义（如前置单引号 `'`），防止用户用 Excel 打开时触发公式执行。
- **可选附件上传**：限制白名单扩展名、单文件与总大小上限、最大文件数，后端清洗文件名并按随机唯一参考单号（如 `RFQ-xxxx`）分目录存放，**目录必须在 Web 公开根目录之外**（公网请求 `/data/*`、`/uploads/*` 必须 `404`/`403`）。
- **意向分流与条件字段**：
  - 提供明确的目标/非目标意向开关（例如 `B2B 采购` vs `个人零买/其他`），避免个人零买混入 B2B 询盘转化统计；
  - 仅在特定路由下显隐附属必填项（如选“本地仓协调”才显示 `Delivery ZIP`）。

### 2. 服务端“先落盘、后通知”铁律

- **绝不允许“只打 `console.log`”或“只依赖第三方发信成功才返回成功”**：
  1. 校验请求体、频率限制（Rate Limit）与附件安全；
  2. **先**完成原子持久化（追加写入 `JSONL` 索引 + 单独单据 `.json` + 附件落盘，位于公开目录之外）；
  3. **再**触发内部新询盘通知（附带采购附件 + `Reply-To` 设为访客邮箱）与访客自动回执（注明唯一参考单号、收到的内容摘要与承诺回复时限）；
  4. **安全降级**：即使 SMTP 尚未配置或偶发超时/断连，仍保证数据 **100% 不丢失**并正常向访客返回成功单号，同时记录错误日志供排查。
- **脱敏健康探针（`/healthz`）**：只返回 `{ status, version, mode, smtpConfigured }` 这类非敏感布尔/状态值，严禁暴露密码、路径、环境变量或任何客户数据。

### 3. 企业邮箱 SMTP 与 DNS 认证四件套防踩坑

1. **区分免费/标准版与付费企业域 SMTP 主机名**：部分邮箱服务商的普通版与付费自定义域版使用不同发信域名（例如 `smtp.<provider>` vs `smtppro.<provider>`），照搬网上教程极易认证失败。优先使用 `465`（TLS）或 `587`（STARTTLS），主账号登录 + 已配置别名作 `From` + 业务邮箱作 `Reply-To`。
2. **开启两步验证（2FA）并使用应用专用密码**：复制粘贴时注意去掉自动分组的空格；在邮箱后台勾选“保存已发送邮件的副本”，便于人工核对回执是否发出。
3. **DNS 邮件四件套缺一不可**（否则邮件进垃圾箱或被拒收）：
   - `MX`（收件路由）
   - `SPF`（`v=spf1 ... ~all`）
   - `DKIM`（发信签名公钥）
   - **`_dmarc`**（建议起步：`v=DMARC1; p=none; rua=mailto:<monitor@yourdomain>; fo=1`，观察期后再考虑收紧策略）
   - *API 坑*：通过部分 DNS API（如 Cloudflare API）写入 `TXT` 记录时，确认 `content` 按要求带规范外层双引号。

### 4. 交给 AI 的验收标准（M3）

- [ ] 表单空包/非法后缀/超大附件/超频请求返回预期 `4xx`；
- [ ] 使用**本地临时自签名 TLS Mock SMTP** 跑端到端自动化测试：同时验证“带附件成功发双信（内部通知 + 客户回执）”与“SMTP 断连时仍安全落盘返回 `2xx` 不丢单”；
- [ ] 公网直接请求持久化目录文件（如 `/data/...`）返回 `404` 或 `403`；
- [ ] `/healthz` 返回预期版本且无敏感信息；DNS 工具可解析到 `MX` / `SPF` / `DKIM` / `_dmarc` 四项；
- [ ] 真实外网测试收件须由人确认授权后执行一次完整验收。

---

## 六、模块 M4 · 技术 SEO、Schema.org、GEO（AI 搜索）与多平台接入

### 1. B2B 无标价目录的结构化数据（JSON-LD）铁律

- **严禁给没有公开零售单价的商品乱打 `@type: "Product"`**！否则 Google Search Console 会全量报红：*"Either 'offers', 'review', or 'aggregateRating' should be specified"*。**严禁为了消报错编造虚假价格或评价。**
- **推荐标准 `@graph` 写法**：
  - `Organization`（品牌名、法定主体名、可核验注册/税号、产地、`knowsAbout`、`contactPoint`、官方社媒 `sameAs`）
  - `WebSite`
  - `CollectionPage` / `AboutPage` / `ContactPage`
  - `BreadcrumbList`
  - **`ItemList`（内嵌 `ListItem`，指向每个条目的 `#sku-<CODE>` 独立锚点 URL、图片与规格摘要）**
  - **`FAQPage`（必须与当前页面可见 HTML 问答 100% 同步）**
- 若后续为重点付费广告或核心大单品建设了**有公开明确报价/有效评价**的独立单品页，再按 Google 规范启用 `Product` Schema。

### 2. 按 ROI 排序的多平台接入梯队

| 梯队 | 平台 / 协议 | 覆盖范围与价值 | 实操避坑要点 |
|---|---|---|---|
| **第 1 梯队** | **Google Search Console (GSC)** | Google 自然搜索核心数据与收录控制 | 选 **网域（Domain）** 属性（非“网址前缀”），优先用 **DNS `TXT` 验证**（零代码入侵、覆盖全子域）。**铁律：只能 `Add record` 新增，严禁修改/覆盖现有企业邮箱 `SPF`、`DKIM`、`DMARC` 或其他验证 TXT！** 提交 `sitemap.xml` 后，对首批核心页手动做一次 `URL Inspection → Request Indexing` 加速冷启动。 |
| **第 2 梯队** | **Bing Webmaster Tools + IndexNow + CDN Crawler Hints** | 覆盖 Bing / Edge / Copilot / ChatGPT Search / DuckDuckGo / Yahoo / Yandex 等 | 用同一 Google 会话登录 Bing Webmaster Tools，选择 **`Import from Google Search Console`**，1 分钟免 DNS 验证同步全部站点与 Sitemap。同时在根目录部署 32 位 hex 的 **IndexNow** 密钥 `<KEY>.txt`，发版即 `POST https://api.indexnow.org/indexnow` 秒推更新（返回 `200`/`202` 即入队）；若用 Cloudflare，打开 `Caching → Configuration → Crawler Hints`。 |
| **第 3 梯队** | **AI 搜索 / GEO 优化（`llms.txt`）** | 如今大量买手发询盘前会直接问 ChatGPT / Perplexity / Claude “这家公司是谁、靠不靠谱” | ① 确认 CDN/WAF **未开启** `Block AI Scrapers / AI Labyrinth`；② `robots.txt` 保持 `Allow: /`（仅拦 `/api/`、过渡页、后台路径）；③ 在根目录部署纯净 Markdown 事实摘要 **`/llms.txt`**（主体、关联关系、核心产品线与锚点、方案边界、合规基线，**零虚构参数**）。 |
| **第 4 梯队** | **视觉搜索、社媒互证与区域引擎** | 长尾被动搜索 + Google 品牌知识图谱锁定 | 企业号认领域名（如 Pinterest Business 用 DNS TXT 认领后配合 OG 标签自动激活 Rich Pins）；建好 LinkedIn / YouTube / Instagram / Facebook 官方主页后回填 `Organization.sameAs` 重跑预渲染；开发东欧/韩国/中欧市场时再按需接入 Yandex / Naver / Seznam（其中后两者也支持 IndexNow）。 |

- **识别 GSC「无法抓取」假报错**：提交 Sitemap 后若瞬间显示红色「无法抓取」且「上次读取时间」为空，先查源站日志里是否有真实 `Googlebot/2.1` 对 `/sitemap.xml` 的 `200` 记录；若有，多为 GSC 异步队列前端延迟，稍后刷新或重提即可变绿。
- **投放与搜索意图承接原则**：不要把所有关键词和广告流量都扔进首页！为重点意图/品类建立**独立静态着陆页**（独立 Title/Description、对应规格与信任证据、预选询盘入口），大幅提升相关性与转化率。

### 3. 交给 AI 的验收标准（M4）

- [ ] 所有 JSON-LD 可被无错解析，无标价目录未误用 `@type: "Product"`，`FAQPage` 与可见正文逐条对应；
- [ ] `sitemap.xml` 仅含规范可索引页，排除 `noindex` 页与过渡跳转页，XML MIME 正确且 `<lastmod>` 合理；
- [ ] `robots.txt`、`llms.txt`、`<indexnow-key>.txt` 公网可直读 `200`；
- [ ] 既有邮件 DNS 记录在新增验证 TXT 前后完整无损；**各平台账号授权、认领与广告关联由人亲自完成**。

---

## 七、模块 M5 · 零 PII 埋点、Consent Mode v2 与 API 自动化

### 1. 媒体资源隔离与隐私合规顺序

1. **一品牌一独立媒体资源**：新品牌站务必新建独立 GA4 媒体资源，**物理隔离**旧站或 C 端/其他业务历史数据，才能干净地与 GSC 1:1 绑定；纯关联主体核验站保持**零追踪纯净页**。
2. **原生衡量 ID（`G-XXXX`）优先**：当平台同时给出自动容器 `GTM-XXXX`（有时会默认开启自动抓取页面邮箱/电话）与原生 `G-XXXX` 时，优先使用原生 `G-XXXX` 减少误采 PII 风险。
3. **Consent Mode v2 同步前置（免弹窗无 Cookie 合规）**：
   - `gtag('consent', 'default', ...)` **必须**写在异步 `<script async src=".../gtag/js">` **之前**同步执行；
   - 典型安全策略：对 EEA 30 国 + UK + CH 默认 `analytics_storage: 'denied'`（不写 Cookie，仅发匿名无 Cookie 信号，可免去遮挡首屏的 Cookie 弹窗），其他地区按自身法务评估设置；全球默认关闭广告数据共享（`ad_storage` / `ad_user_data` / `ad_personalization` 为 `'denied'`）。

### 2. 零 PII 事件分类体系（推荐直接套用并按业务映射）

> **绝对红线**：任何统计事件**严禁**携带访客姓名、邮箱、电话、公司名、地址或备注原文。

| 类别 | 建议事件名 | 是否标为 Key Event（转化） | 计数方式与说明 |
|---|---|---|---|
| **主转化** | `generate_lead` | **是** | **`ONCE_PER_SESSION`**；仅在后端接口真正返回 `2xx` 时触发，只带业务路由/国家代码/条目数/附件数等枚举与计数。 |
| **直连转化** | `contact_email` | **是** | **`ONCE_PER_SESSION`**；区分点击 `mailto` vs 复制邮箱，区分接待邮箱角色（如 `sales` / `compliance`）。 |
| **直连转化** | `contact_whatsapp`（或其他 IM） | **是** | **`ONCE_PER_SESSION`**；区分入口位置（浮动按钮 / 页脚 / 正文）。 |
| **辅助社媒互动** | `contact_social` | **否** | 记录社媒平台与位置；**绝不标为 Key Event**，避免稀释广告出价算法信号。 |
| **客群纯度分流** | `retail_interest_note`（或自定义非目标意向） | **否** | 把非目标客群（如 B2B 站中的个人零买意向）单独剥离，不污染主转化率。 |
| **微转化漏斗** | `select_item` → `add_to_quote` → `open_quote_drawer` → `export_quote_csv` → 原生 `form_start` | **否** | 用来定位访客到底卡在“选品/没打开清单/没开表单/还是表单太长放弃”。 |

- **建议同步注册的事件级自定义维度**：`contact_channel`、`email_role`、`social_platform`、`link_location`、`source_page`、`inquiry_scope`（均严格为枚举/规范化路径，零 PII）。

### 3. GA4 Admin / Data API 自动化脚本避坑（若需要脚本自动管理/拉数）

1. **OAuth 客户端类型必选「桌面应用（Desktop App）」**：本机 CLI / 环回回调原生支持 `http://127.0.0.1:<port>/oauth2callback` 任意空闲端口；误选「Web 应用」且未提前配置精确 URI 会报 `redirect_uri_mismatch`。
2. **双 API + 双 Scope 缺一不可**：
   - 管理接口（`analyticsadmin.googleapis.com/v1beta`：查资源/数据流、创建与修改 Key Events、自定义维度）需要 **`https://www.googleapis.com/auth/analytics.edit`**；
   - 报表接口（`analyticsdata.googleapis.com/v1beta`：`:runReport` / `:runRealtimeReport`）要求 **`https://www.googleapis.com/auth/analytics.readonly`**——只授 `edit` 调报表会报 **`403 ACCESS_TOKEN_SCOPE_INSUFFICIENT`**；
   - 同项目内必须同时启用 **Google Analytics Admin API** 与 **Google Analytics Data API**（接 `M7` 再加 **Search Console API**）。
3. **按 `measurementId` 反查资源，防跨站误写**：先调 `accountSummaries`，再遍历 `dataStreams` 精确匹配 `G-XXXX`，防止同一账号下存在同名空壳测试资源导致写错目标。
4. **本机环回监听健壮性**：服务器必须先 `listen` 成功（遇 `EADDRINUSE` 自动回退到端口 `0`）再打印授权 URL；浏览器旧标签重放导致过期 `state` 时只返回 `400` 提示而**不退出进程**；Refresh Token 仅存未入仓本地 `.env*.local`。

### 4. 交给 AI 的验收标准（M5）

- [ ] `consent default` 在源码与运行顺序上严格先于 `gtag.js` 执行；
- [ ] 全量事件代码审计零姓名/邮箱/电话/备注原文泄露；
- [ ] 关键转化设为 `ONCE_PER_SESSION`，社媒/非目标分流未误标 Key Event；
- [ ] 若接了 API 脚本：已验证真实报表/实时接口（`runRealtimeReport`）可读到事件，且 Token 文件已在 `.gitignore` 中排除。

---

## 八、模块 M6 · 四层安全纵深防护、轻量运维与跨平台发包规范

> 如果你的站点托管在 Cloudflare Pages / Vercel / Netlify 等纯 Serverless 平台，可将第 2–3 层大幅简化，只关注边缘 WAF、缓存策略与环境变量安全；如果你用**自建低配 VPS + Nginx + CDN**，下面每一条都是真金白银换来的避坑指南。

### 1. 预览期与正式期的双闸门

- **预览期**：HTML `<meta name="robots" content="noindex, nofollow, noarchive">` + Nginx `X-Robots-Tag: noindex, nofollow, noarchive` 双重防误收录。
- **上线日**：备份旧配置 → 双端同步移除 → 检查规范页响应头中 `X-Robots-Tag` 为空、正文无 `noindex` → 再向搜索引擎提交。

### 2. 四层纵深防护架构

| 防护层 | 关键设计 | 最容易踩的坑 |
|---|---|---|
| **1. CDN / 边缘 WAF** | Custom Rules：① 拦截伪造官方爬虫 UA（`<爬虫 UA> and not cf.client.bot`）；② 边缘拦截敏感扫描路径（`/wp-admin`、`/wp-login`、`/xmlrpc.php`、`/phpmyadmin`、`/admin`、`/login`、`/.env*`、`/.git*`、`/.aws*`）。 | **致命坑**：Zone 级规则会波及同域下的管理面板子域！拦截 `/login`、`/admin` 的规则**必须豁免管理子域**（`http.host ne "<panel-subdomain>"`），否则面板登录接口 `POST /login` 会被边缘直接 `403` 且源站无日志。同时保持关闭“封锁 AI 爬虫”。 |
| **2. 管理面访问控制** | 运维面板绑独立子域 + Zero Trust Access（如邮箱 OTP/SSO），彻底关闭公网直连面板端口。 | 若用含随机安全入口的面板，根路径 `/` 故意返回 `404` 是正常行为，首次必须访问完整安全入口；面板自身内置 WAF 可能会误伤保存配置，可对已受 Zero Trust 保护的管理子域单独豁免。 |
| **3. 防火墙与源站防绕过** | 防火墙 `80/443` 仅放行 CDN 官方 IPv4/IPv6 网段；Nginx 阻止绕过 CDN 的直连回源（返回 `444`）；表单接口做限流（如 `10r/m burst=5`）。 | **致命坑**：启用 Real-IP 还原后，Nginx 原生 `allow/deny` 检查的是改写后的访客真实 IP，直接写 `allow <CF-IP>; deny all;` 会把所有正常买家全部 `403`！**必须改用 `geo $realip_remote_addr` 检查真实 TCP 对端 IP**。 |
| **4. 应用与系统层** | 折叠前导多斜杠；SSH 禁密码 + 改非默认端口；升级受支持 Node/运行时 LTS，卸载旧版 EOL 运行时；关停无用硬件/遗留服务；限制 `journald` 日志体积（如 `SystemMaxUse=50M`）并配按日 `logrotate`（如压缩保留 365 天 + `kill -USR1` 重开）。 | ① **Node `new URL(req.url, base)` 协议相对路径绕过**：请求 `//xmlrpc.php?rsd` 会被当成 host 而 pathname 解析为 `/`，导致首页假 `200`！入口处先折叠前导多斜杠 `replace(/^\/+/, "/")`；② **Ubuntu 24.04 `ssh.socket` 激活机制**：改 SSH 端口须同步改 systemd `ssh.socket.d/listen.conf`，且先确认新端口已放行再关旧端口！ |

### 3. 真假爬虫识别标准（不盲信、不盲封 UA）

- 恶意扫描器常冒用 `GPTBot`、`OAI-SearchBot`、`ChatGPT-User`、`Googlebot`、`bingbot` 去扫 `/.env` 或 `/config.json`。
- **铁律**：绝不只看 UA，也绝不因冒名流量盲封 UA（敏感路径正常 `403/404` 即可）。判定真伪只认：
  - **OpenAI**：官方公布 JSON IP 段（`openai.com/searchbot.json`、`gptbot.json`、`chatgpt-user.json`）；
  - **Bing**：官方 `bing.com/toolbox/bingbot.json` 或 rDNS `*.search.msn.com`；
  - **Google**：rDNS `*.googlebot.com` + 正向解析反查（FCrDNS）；
  - **Cloudflare 边缘**：`cf.client.bot` 字段。
- 正常爬虫常先抓 `robots.txt`，隔数日才抓正文；只看到 `robots.txt` 请求不代表被屏蔽。

### 4. 反代与缓存高频踩坑

- **反代 WebSocket 型管理面板**：**严禁写死 `proxy_set_header Connection "upgrade";`**（会导致基于 geventwebsocket 等服务的普通带 Body `POST` 登录请求无限挂死、100s 后报 `499`）；必须改用 `map $http_upgrade $connection_upgrade`（非 WebSocket 请求自动发 `close`）。另外部分面板对裸 `curl` 非浏览器 UA 返回假 `404`，调试时请带正常浏览器 UA。
- **CDN 边缘缓存规则**：对静态资源/CSS/JS 开长缓存与防缓存欺骗（Cache Deception Armor），但**必须显式排除 `/api/*`、`/healthz`、`robots.txt`、`sitemap.xml`、`llms.txt` 与管理子域**；Nginx 到后端配 `keepalive` 连接池并关闭磁盘 `proxy_cache` 避免双层脏缓存；发版更新静态资源后执行 Purge Cache。
- **单例安全头去重**：应用与 Nginx 同时输出 `X-Content-Type-Options: nosniff` 时，在 Nginx 加 `proxy_hide_header X-Content-Type-Options;` 防止双头响应。
- **低配 VPS 构建红线**：1C / 1G 左右小内存主机禁止原地跑全量 `npm install && npm run build`，坚持本地构建、只传成品包；无用组件（如纯 Node 站里的闲置 PHP-FPM / FTP / 闲置面板后台）按需停用可省出大量内存。

### 5. Windows → Linux 跨平台发包铁律

1. **严禁使用 PowerShell `Compress-Archive`**：会生成反斜杠 `\` 路径分隔符破坏 Linux 解压目录；统一用 Python `zipfile` 强制将路径改为 POSIX `/`，并随包生成 `SHA256SUMS` 校验文件。
2. **解压后必做 UTC `touch` 对齐时间戳**：Windows（如 `UTC+8`）打出的压缩包在 Linux 解压后，文件 `mtime` 会导致 HTTP `Last-Modified` 比当前 UTC **超前数小时**，易引发 Sitemap 或缓存验证异常；每次解压后执行 `find <stage_dir> -exec touch {} +`。
3. **永不覆盖持久化目录与凭证**：发版严禁清空或覆盖 `data/`、`uploads/`、`logs/`、`.env.local` 与进程管理配置；线上 `.env.local` 设为 `chmod 600`（`umask 077`）。
4. **多机/多业务物理隔离 + 滚动留版**：在项目规则文件里写明唯一目标主机/目录，严禁跨机误部署；保留历史版本包与回滚备份，不原地破坏性覆盖。

### 6. 交给 AI 的验收标准（M6）

- [ ] 压缩包经脚本验证内部路径全为 POSIX `/` 且 SHA-256 一致，不含 `.env*`、持久化数据或 `node_modules`（如纯原生模式）；
- [ ] `//xmlrpc.php`、`/.env` 等测试请求返回 `403`/`404` 而非首页 `200`；`curl` 直连源站 IP（若已接 CDN 防绕过）被拒；
- [ ] API、`/healthz`、`sitemap.xml`、`robots.txt`、`llms.txt` 未被 CDN 误缓存；安全头无重复输出；
- [ ] 日志轮转已干跑验证（`logrotate -d`），新旧日志切换正常；**涉及防火墙/SSH 改端口/删除放行规则时须确保备选会话通畅且经人确认**。

---

## 九、模块 M7 · Search-to-Lead 本地归因工作台蓝图

当你的独立站已经按 `M1–M6` 跑起来并开始有自然搜索曝光、投放或询盘后，可以把 **`M7` 交给 AI 单独建一个轻量本地归因工作台**，回答最核心的业务问题：

> **到底哪组搜索词、哪个着陆页真正带来了高意向询盘和直连客户？访客又是在哪一步流失的？**

### 1. 产品定位与架构原则

- **Local-First（全本地部署 · 数据零外传）**：推荐单进程轻量全栈（如 React / Next.js + 轻量 API + **本地 SQLite**），所有 Token、历史词表、统计全部保存在你自己的电脑或私有主机，**不设任何中心化数据采集库**。
- **两层解耦设计**：
  - **核心必选层**：只依赖 **GA4 Admin/Data API + GSC API**，通过配置文件自定义转化事件映射（不写死特定业务事件名）；
  - **可选扩展适配器（Plugin Adapters）**：后端脱敏询盘/SMTP 健康对账、源站 Nginx 真假爬虫日志解析、Bing Webmaster / CDN 统计等。

### 2. 核心议题定案：为什么不能“让无头浏览器自动点网页配 Google Cloud”？

1. **登录墙与风控拦截**：Google 登录受密码、手机 2FA、Passkey 与人机检测保护，自动无头登录极易触发风控且存在主账号安全隐患；
2. **控制台 UI 变动极快**：Google Cloud / GA4 菜单经常改版，写死的点击路径几个月就失效；
3. **官方早已提供静默 CLI 能力**：建项目和启用 API 一条命令就能完成。

#### `gcloud` CLI 的真实能力边界

- **可 100% 静默完成（替代 80% 网页点选）**：
  ```bash
  gcloud auth login
  gcloud projects create my-analytics-dash --name="Search-to-Lead Dashboard"
  gcloud config set project my-analytics-dash
  gcloud services enable analyticsadmin.googleapis.com analyticsdata.googleapis.com searchconsole.googleapis.com
  ```
  *(服务账号模式下)* 可直接用 `gcloud iam service-accounts` 在终端静默生成服务账号与 JSON 密钥，完全跳过 OAuth 同意屏幕。
- **做不到的两条红线**：
  1. 旧命令 `gcloud alpha iap oauth-clients` 仅专供 IAP 且后端接口已下线，无法纯靠 `gcloud` 创建通用 `Desktop app` OAuth 客户端与同意屏幕；
  2. `gcloud` 默认自带的公共客户端 ID 被限制请求 `analytics.readonly` / `webmasters.readonly` 等分析范围，必须传入 `--client-id-file=client_secret.json` 或使用已过审应用。

#### 三档渐进式授权体系（按你的技术水平任选其一）

| 档位 | 适用人群 | 是否需要碰 Google Cloud | 实现路径 |
|---|---|---|---|
| **A 档 · 一键授权（产品化终极形态）** | 不懂代码的普通用户 | **零配置** | 若你未来打算对外正式发布托管应用：以正式官网、隐私条款与简短演示视频通过 Google OAuth 验证。**`analytics.readonly` + `webmasters.readonly` 属 Sensitive Scope（非 Restricted），免昂贵 CASA 第三方审计，免费可过审。** 过审后用户只需点一次 “Sign in with Google”。*(可选把 `analytics.edit` 拆为管理员增强模式。)* |
| **B 档 · 纯命令静默服务账号** | 自托管开发者 / 定时任务 | **不碰网页 OAuth，只跑命令** | 脚本调 `gcloud` 静默建项 + 开 3 个 API + 生成服务账号 JSON；只需把 `bot@<PROJECT_ID>.iam.gserviceaccount.com` 添入 GA4（查看者）和 GSC（只读用户），无 Token 过期限制。 |
| **C 档 · `gcloud` + Desktop JSON + AI 伴飞** | 习惯“一处登录读全部站点”的自建用户 | **`gcloud` 开 API + 网页点 1 次下 JSON** | `gcloud` 建项目开 API 后精准打开创建 `Desktop app` 页面；**人在正常浏览器亲自过登录和 2FA，AI 在旁核对 Scope/测试用户并接管本地 `client_secret.json` 解析、授权与资源匹配。** |

### 3. 第 0 步前置准备与 `doctor` 开机自检（零基础扫盲）

1. **网络环境与代理分流（最常踩的 3 个坑）**：
   - 需要稳定访问 `console.cloud.google.com`、`accounts.google.com`、`analytics.google.com`、`search.google.com/search-console` 与 `googleapis.com`（固定出口更少触发验证码）；
   - **浏览器通 ≠ 终端通**：务必让工具支持显式配置代理地址（自动设置 `HTTP_PROXY` / `HTTPS_PROXY`）或提示开启代理客户端的 **TUN 虚拟网卡模式**；
   - **本机回调必须免代理绕过（Bypass）**：桌面 OAuth 回跳 `http://127.0.0.1:<port>/oauth2callback` 时，代理软件必须把 **`127.0.0.1` 与 `localhost`** 加入直连绕过列表（海外 VPS 部署则无此坑）。
2. **账号与组织策略**：准备 1 个同时拥有目标站点 GA4（查看者/编辑者）与 GSC 验证权限的 Google 账号；企业 Workspace 账号需确认管理员未禁连未验证第三方应用。
3. **免费且无需外币信用卡**：`searchconsole.googleapis.com`、`analyticsadmin.googleapis.com`、`analyticsdata.googleapis.com` 在标准免费配额内**100% 免费**，建项目、开 API、建客户端/服务账号**均无需绑定 Billing Account（信用卡）**（仅超额提额或混用付费云服务时才需要）。首次进入控制台仅需选地区并同意条款（偶见新号手机号校验）。
4. **开机 `doctor` 自检器（建议让 AI 一并实现）**：自动检测 ① 三个官方 API 域名 TLS 连通性与代理生效状态；② `127.0.0.1` 回调端口占用（`EADDRINUSE` 自动切空闲端口 `0`）、绕过状态及过期 `state` 容错；③ 3 个 API 启用情况、Token 范围完整度、以及按域名/`G-` ID 精确匹配目标媒体资源。

### 4. 工作台功能版图（首页 4 大基石 + 5 个高价值模块）

#### 核心 4 大基石（MVP 必做）
1. **① 实时 30 分钟动态与刚点击事件流（`runRealtimeReport`）**：发版、上线着陆页、开广告后的秒级验真器，不必苦等标准报表 24–48 小时入账。
2. **② 近 7 / 30 天转化总览与渠道/纯度拆分**：同屏汇总表单转化、直连邮箱（`mailto` vs 复制 / 接待角色）、即时通讯（入口位置）及社媒辅助互动；同步展示非目标/零售分流占比，检验客群纯度。
3. **③ GSC 核心词与着陆页排名（`searchAnalytics.query`）**：Impressions / Clicks / CTR / Position，支持按 `query`、`page`、`country`、`date` 拆解。
4. **④ Search-to-Lead 落地页效率宽表**：以**页面路径**为主键合并 GSC 搜索表现与 GA4 真实转化，一眼分辨：**哪些页有流量接不住单（补信任/文案）、哪些页转化高但排名靠后（加内链/开广告）**。

#### 高价值补充模块（⑤–⑨ · 按需迭代）
5. **⑤ 微转化漏斗 & 产品热度榜**：串联选品 → 加清单 → 开抽屉 → 导出 → `form_start` → 提交成功，区分是“流量不准”还是“表单太繁琐/信任不足”；挑出高微转化但仍在第 2 页的产品，优先做独立着陆页。
6. **⑥ 后端真实询盘 & SMTP 健康对账面板（可选插件）**：浏览器拦截插件与 Consent Mode 会造成前端埋点漏报约 **10%–30%**。只拉取服务端**脱敏汇总指标**（日/周落盘单数、业务路由占比、`/healthz` SMTP 状态与发信成功率，**绝不读买家隐私原文**），用来校准损耗并预警邮件故障。
7. **⑦ SEO 机会词雷达、收录监控 & 真假爬虫巡检**：筛出“高曝光、排名第 6–20、CTR 偏低”的 Quick-Win 词；监控 `sitemaps.list` 与 IndexNow 推送日志；可选解析源站日志区分真假搜索/AI 爬虫及 `/llms.txt` 抓页进度。
8. **⑧ 来源媒介、目标市场过滤 & 发版时间标线（Deploy Annotations）**：对比自然搜索 / 社媒 / 邮件 UTM / Paid Ads；一键“仅看目标海外国家”剔除内部自测噪音；在折线图叠加改版发版时间标线复盘真实效果。
9. **⑨ 本地 SQLite 增量历史库 + 一键导出“AI 参谋简报”**：突破 GSC 默认仅保留 **16 个月** 与日配额限制，永久沉淀曲线；一键导出精简脱敏的 Markdown / JSON 周报，直接喂给大模型产出下周改稿与投放建议。

### 5. 推荐落地节奏

1. **Phase 1（自用 MVP）**：搭起独立本地工程 + SQLite 增量库，接通 GSC + GA4 API，先做 **①–④ + ⑤ + ⑦ 机会词** 跑通业务闭环；
2. **Phase 2（体验打磨与自动化）**：配置全外置化，补齐 `doctor` 自检、代理配置、可选 `gcloud` 初始化脚本与后端脱敏对账适配器；
3. **Phase 3（可选公开发布）**：若需要面向他人一键使用，再走 `analytics.readonly` + `webmasters.readonly`（Sensitive 级、免 CASA）Google OAuth 审核。

---

## 附录：人机协作红线与脱敏自检清单

### A. AI 自主做 vs 必须由人亲手确认

| 交给 AI 自主发挥并验证 | 必须由人亲自操作或明确授权 |
|---|---|
| 静态预渲染脚本、Schema `@graph` 生成与校验、干净路由、响应式精修 | 账号注册/登录、密码、2FA、Passkey、人机验证（如 Google / Cloudflare / 邮箱后台） |
| 模拟多角色买家盲审、发现文案与参数矛盾 | 真实照片/视频素材提供、工厂/办公真实参数、合规文件原件真实性、法务承诺定稿 |
| 表单持久化、CSV 防注入、Mock SMTP 端到端测试、POSIX 打包脚本 | 在 DNS 添加/核验真实授权、开启付费广告账户、提升付费 API 配额上限 |
| 编写 `doctor` 自检、GA4/GSC API 同步与报表代码、Local-First 看板 | 向真实客户外发邮件/消息、提交真实外部联系表单、不可逆删除数据或覆盖生产持久化目录 |
| 生成 WAF/Nginx/logrotate 配置草稿与回归校验脚本 | 在生产防火墙/SSH 改端口前确认备选连接畅通 |

### B. 公开/开源前脱敏与密钥防泄露清单

提交代码或对外分享你的实现与蓝图前，务必让 AI 帮你扫一遍：

- [ ] `.gitignore` 已排除 `.env`、`.env.*`（仅保留 `.env.example`）、本地令牌、SQLite 数据库、客户附件与日志；
- [ ] 全文检索确认零真实域名/子域、零真实邮箱/电话/社媒账号、零公司抬头/税号/统一社会信用代码、零测试报告编号、零服务器 IP/私有端口/SSH 别名；
- [ ] 零 Google Cloud 项目号、GA4 媒体资源/衡量/数据流 ID、IndexNow 真实密钥、OAuth Client Secret 或 Refresh Token；
- [ ] 零本地盘符私有绝对路径、零内部产品编码或可反推真实业务的行业私有细节。
