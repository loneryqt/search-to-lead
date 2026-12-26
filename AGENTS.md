---
description: Search-to-Lead open-source blueprint guardrails (strict de-identification & on-demand doc loading)
---

# Search-to-Lead 开源蓝图仓规则 (`AGENTS.md`)

> 定位：公开开源、**去行业化且技术栈解耦**的独立站建设与归因工程蓝图（MIT License）。主线入口见 [DIRECTION.md](DIRECTION.md)，专题细则见 `docs/01`–`05`。

## 公开开源脱敏铁律（发布/提交前必检）
1. **严禁泄露私有与单行业信息**：不得写入任何真实品牌名、真实域名、公司主体、服务器 IP/端口、个人邮箱、GA4/GTM/Cloudflare 账号 ID、真实买家或供应商数据及任何密钥/Token。
2. **保持去行业化与非模板定位**：不绑定单一框架代码模板，经验沉淀抽象为通用商业模式与托管形态（对照 [docs/05-pitfalls-and-checklists.md](docs/05-pitfalls-and-checklists.md) 的脱敏防泄露自检清单）。
3. **对外发布需确认**：未经明确授权不得 `git push`、打 tag 或发布 GitHub Release；提交前先确认 `git status` / `git diff` 不含未审草稿。

## 上下文按需加载原则
- 先读 [DIRECTION.md](DIRECTION.md) 或 [README.md](README.md) 的文档地图，**只按本轮修改目标读取对应的 `docs/01`–`05` 子页**，避免一次性全量读入全部长文档。
