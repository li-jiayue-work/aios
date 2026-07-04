# GitHub Trending 周报

> AIOS 第一个标准模块。同时也是所有后续自动化的 **Template Module**。

---

## 功能

每周自动抓取 GitHub Trending 热门仓库，按编程语言分类整理，输出结构化 Markdown 周报。

## 输入

| 来源 | 说明 |
|------|------|
| GitHub Trending（全语言） | `https://github.com/trending?since=weekly` |
| GitHub Trending（分类） | Python / TypeScript / Go / Rust 各语言分类页 |

## 输出

| 项目 | 说明 |
|------|------|
| 文件路径 | `reports/{year}/github-trending-week-{week}.md` |
| 格式 | Markdown，继承 `shared/templates/report-base.md` |
| 模板 | `shared/templates/github-trending-report.md` |
| 长度限制 | ≤ 200 行 |

## Prompt

采用 AIOS 分层 Prompt 架构（`[SHARED]` / `[CONFIG]` / `[MODULE]`）：

| 层级 | 标记 | 复用性 |
|------|------|--------|
| System Prompt | `[SHARED]` | 所有模块复用 |
| User Prompt | `[MODULE]` | 本模块特有 |
| Source | `[MODULE]` | 本模块特有 |
| Filter | `[CONFIG]` | 引用 config.md |
| Output | `[SHARED]` | 所有模块复用 |
| Quality Check | `[SHARED]` | 所有模块复用 |
| Error Handle | `[SHARED]` | 所有模块复用 |

> 架构文档：`shared/prompts/workflow-pattern.md`

## Config

配置分为两级，定义在 `config.md`：

| 级别 | 说明 | 示例 |
|------|------|------|
| `[长期]` | 基本不变，修改记入 CHANGELOG | 关注语言、输出路径、推送渠道 |
| `[当期]` | 每期可调，不记入 CHANGELOG | star 阈值、数量上限、排除规则 |

## Schedule

| 字段 | 值 |
|------|-----|
| 频率 | 每周一 09:00（UTC+8） |
| 执行方式 | 手动触发 / 后续定时调度 |

详细定义见 `schedule.md`。

## Workflow v1（Experimental）

> Status：**Experimental**
>
> 当前 Workflow 将进入实际使用阶段。根据后续阅读体验决定是否升级为 Stable Workflow。

**推送流程：**

```
抓取 GitHub Trending
  → 生成 Markdown 报告（完整版）→ 保存到 reports/
  → 导入飞书文档（docx）
  → 向飞书群发送通知卡片（附飞书文档链接）
```

**通知卡片格式：** 见 `config.md` → 通知卡片配置

**飞书推送群：** GitHub趋势周报

## 用户偏好

执行时自动读取 `shared/profile/user-profile.md`，按目标领域和输出偏好调整内容侧重。修改偏好文件后全系统所有模块自动生效。

## 未来方向

后续工作重点：
- 保证 GitHub Trending 稳定运行
- 保证飞书推送稳定
- 收集真实使用体验
- 根据体验优化 Prompt，而非提前设计

新模块（Product Hunt / Job Monitor 等）暂不开发。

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
