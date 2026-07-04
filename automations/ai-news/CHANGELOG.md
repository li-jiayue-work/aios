# CHANGELOG

> 记录每次 Prompt / Config / Template 的变更。

---

## v1.1.0 (2026-07-04)

**变更类型：** Template Freeze — `[SHARED]` 层与 github-trending 同步更新

**Prompt 变更（`[SHARED]` 层）：**
- Output / Quality Check / Error Handle 与 github-trending 完全对齐
- 所有业务词汇替换为通用词汇（数据源 / 分组维度 / 数据阈值）
- `[SHARED]` 层现与 github-trending 逐字相同

---

## v1.0.0 (2026-07-04)

**变更类型：** 初始版本（从 github-trending v1.1.0 模板复制）

**复用：**
- System Prompt / Output / Quality Check / Error Handle 全部继承自模板，未修改
- 分层架构 `[SHARED]` / `[CONFIG]` / `[MODULE]` 完整保留

**模块化：**
- User Prompt 定义为 AI 新闻日报聚合
- Source 定义为多源 AI 新闻采集
- Config 关注主题替换为 LLM / AI Agent / 开源 / 产品

**Template：**
- 新建 `shared/templates/ai-news-report.md`，继承 `report-base.md`
