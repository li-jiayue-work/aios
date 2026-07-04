# AI News 日报

> 从 github-trending 模板复制，验证 AIOS 模板可复用性。

---

## 功能

每日自动抓取 AI 领域重要新闻，去重筛选后生成结构化日报，标注每条新闻的价值判断和行动建议。

## 输入

| 来源 | 说明 |
|------|------|
| Hacker News | 技术社区头条，筛选 AI 相关 |
| GitHub Trending（日榜） | 今日热门 AI 项目 |
| 综合搜索 | WebSearch 补充专业媒体视角 |

## 输出

| 项目 | 说明 |
|------|------|
| 文件路径 | `reports/{year}/ai-news-{YYYY-MM-DD}.md` |
| 格式 | Markdown，继承 `shared/templates/report-base.md` |
| 模板 | `shared/templates/ai-news-report.md` |
| 长度限制 | ≤ 150 行（手机 3 分钟阅读） |

## Prompt

采用 AIOS 分层 Prompt 架构（`[SHARED]` / `[CONFIG]` / `[MODULE]`）：

| 层级 | 标记 | 来源 |
|------|------|------|
| System Prompt | `[SHARED]` | 继承自 github-trending 模板 |
| User Prompt | `[MODULE]` | AI 新闻聚合任务 |
| Source | `[MODULE]` | 多源新闻采集 |
| Filter | `[CONFIG]` | 引用 config.md |
| Output | `[SHARED]` | 继承自 github-trending 模板 |
| Quality Check | `[SHARED]` | 继承自 github-trending 模板 |
| Error Handle | `[SHARED]` | 继承自 github-trending 模板 |

> 架构文档：`shared/prompts/workflow-pattern.md`

## Config

配置分为两级，定义在 `config.md`：

| 级别 | 说明 | 示例 |
|------|------|------|
| `[长期]` | 基本不变，修改记入 CHANGELOG | 关注主题、输出路径、推送渠道 |
| `[当期]` | 每期可调，不记入 CHANGELOG | 排除规则、数量上限 |

## Schedule

| 字段 | 值 |
|------|-----|
| 频率 | 每日 08:00（UTC+8） |
| 执行方式 | 手动触发 / 后续定时调度 |

详细定义见 `schedule.md`。

## 飞书

| 状态 | 说明 |
|------|------|
| ⏳ 待接入 | 后续通过飞书机器人自动推送日报到指定群聊 |

接入后，`config.md` → 推送配置 中新增飞书 Webhook URL。

## 用户偏好

执行时自动读取 `shared/profile/user-profile.md`，按目标领域和输出偏好调整内容侧重。修改偏好文件后全系统所有模块自动生效。

## 未来扩展

- [ ] 飞书自动推送
- [ ] 多语言新闻源（英文 + 中文）
- [ ] 每周 AI 趋势汇总（日报聚合）
- [ ] 重要新闻 Push 通知

## 质量评估

每次执行后按 `QUALITY.md` 逐项自检，覆盖执行、内容、推送、行动四个维度。不合格则修正后重新生成。

## 模块文件

| 文件 | 用途 |
|------|------|
| `README.md` | 模块说明（本文件） |
| `META.md` | 模块元信息 |
| `VERSION.md` | 版本号与兼容性 |
| `CHANGELOG.md` | 变更记录 |
| `prompt.md` | 分层 Prompt |
| `config.md` | 长期 + 当期配置 |
| `schedule.md` | 执行计划 |
| `QUALITY.md` | 质量评估标准 |
