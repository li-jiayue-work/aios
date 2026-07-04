# Workflow Pattern

> AIOS 分层 Prompt 架构文档。所有自动化模块共用此架构。
>
> **Template Freeze (v1.3)：** `[SHARED]` 层已完全去业务化，在两个模块（github-trending / ai-news）中逐字相同。新增模块时只需替换 `[MODULE]` 区域。

---

## 架构总览

```
Prompt
├── System Prompt     [SHARED]   ← 所有模块逐字相同
├── User Prompt       [MODULE]   ← 各模块替换
├── Source            [MODULE]   ← 各模块替换
├── Filter            [CONFIG]   ← 引用 config.md
├── Output            [SHARED]   ← 所有模块逐字相同（模板和路径由 config 指定）
├── Quality Check     [SHARED]   ← 所有模块逐字相同（全部使用通用词汇）
└── Error Handle      [SHARED]   ← 所有模块逐字相同（全部使用通用词汇）
```

## 标记系统

| 标记 | 含义 | 修改规则 |
|------|------|----------|
| `[SHARED]` | 框架层，所有模块内容逐字相同 | 修改需在 ALL 模块的 CHANGELOG 记录，并通过 REGRESSION_CHECKLIST |
| `[CONFIG]` | 配置层，引用 config.md | 不在 prompt.md 中硬编码值，只引用配置项名称 |
| `[MODULE]` | 模块层，本模块专属 | 自由修改，新增自动化时替换此区域 |

## 各层职责

### System Prompt `[SHARED]` — AIOS 执行器角色定义

定义 Agent 的身份、行为准则和通用流程。所有模块使用同一份 System Prompt。

**包含（通用词汇，零业务耦合）：**
- 角色定义（"你是 AIOS 自动化执行器"）
- 通用执行流程（理解任务 → 采集 → 筛选 → 输出 → 质检 → 异常处理）
- 偏好设置（读取 `user-profile.md`）
- 行为准则（不编造数据、不过度总结、不跳过质检）

### User Prompt `[MODULE]` — 本次任务定义

描述本次执行的具体目标。每个模块的核心差异在此层。

**包含：**
- 任务目标（各模块不同）
- 执行步骤（与 System Prompt 的通用流程对应）

### Source `[MODULE]` — 数据来源

定义数据从哪里来。URL、API、文件路径。

**包含：**
- 来源名称
- 访问地址
- 说明

### Filter `[CONFIG]` — 数据筛选规则

引用 config.md 中的过滤规则。不在此处硬编码具体数值。

**包含（使用通用词汇）：**
- 排除规则引用
- 阈值引用
- 分组维度上限引用

### Output `[SHARED]` — 输出规则

**模板和路径由 `config.md` 指定。** 此处只定义所有模块通用的输出规则。

**包含（通用词汇，零业务耦合）：**
- 文件编码：UTF-8
- 格式：Markdown
- 覆盖策略：同一周期只保留最新
- 长度限制
- Schema 引用：`shared/contracts/report.schema.md`

### Quality Check `[SHARED]` — 质量检查清单

交付前的核对清单。所有模块完全相同。全部使用通用词汇。

**包含（通用词汇，零业务耦合）：**
- 数据溯源检查（"每条数据有 URL"）
- 规则执行检查（"过滤规则已全部执行"）
- 数据准确性（"数值与来源一致"）
- 格式完整检查（"概览 → 分组 → 洞察 → 页脚"）
- 分组维度检查（"无重复或遗漏"——不指定具体维度名）
- 偏好对齐（"与 user-profile.md 一致"）

### Error Handle `[SHARED]` — 异常处理策略

定义各类异常的应对方式。所有模块完全相同。全部使用通用词汇。

**包含（通用词汇，零业务耦合）：**
- 数据源不可用 → 重试 + 标注 + 日志
- 分组数据为空 → 标注 + 不阻塞
- 过滤后无数据 → 输出简报
- 输出目录不存在 → 自动创建
- 数据解析失败 → 标注不编造

---

## Template Freeze 保证

**v1.3 起，以下内容在所有模块中逐字相同：**

- System Prompt（从 "你是 AIOS 自动化执行器" 到 "QUALITY.md 逐项自检"）
- Output（从 "模板和输出路径由 config.md 指定" 到 "report.schema.md 的结构约定"）
- Quality Check（9 条检查项，全部使用通用词汇）
- Error Handle（5 种异常场景，全部使用通用词汇）

**模块开发者只需替换：**
- User Prompt（任务目标 + 执行步骤）
- Source（数据来源列表）

---

## 新增自动化操作指南

1. 复制任意成熟模块（推荐 `github-trending`）
2. 替换 `[MODULE]` 标记的章节（User Prompt、Source）← **仅此两步涉及 prompt.md**
3. 修改 META.md、VERSION.md、config.md、schedule.md、QUALITY.md
4. 初始化 CHANGELOG.md
5. 创建对应的报告模板（继承 `report-base.md`，遵守 `contracts/report.schema.md`）
6. 在根 README.md 注册
