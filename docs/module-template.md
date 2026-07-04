# Module Template

> AIOS 自动化模块开发规范。新增任何自动化模块前，先读此文档。

---

## 目录规范

每个自动化模块位于 `automations/{module-name}/`，包含以下文件：

```
automations/{module-name}/
├── README.md          ← 模块说明（功能、输入、输出、配置、扩展）
├── META.md            ← 模块元信息（名称、版本、状态、分类）
├── VERSION.md         ← 版本号与 AIOS 兼容性
├── CHANGELOG.md       ← Prompt / Config / Template 变更记录
├── prompt.md          ← 分层 Prompt（标记 [SHARED] / [CONFIG] / [MODULE]）
├── config.md          ← 长期配置 + 当期配置
├── schedule.md        ← 执行计划
└── QUALITY.md         ← 质量评估标准
```

> **所有模块文件必须遵守 `shared/contracts/` 中定义的接口约定：**
> - `config.md` → 遵守 `config.schema.md`
> - `QUALITY.md` → 遵守 `quality.schema.md`
> - 报告模板 → 遵守 `report.schema.md`

## 新建模块步骤

### Step 1：复制模板

复制一个成熟模块（推荐 `github-trending`）作为起点：

```
cp -r automations/github-trending automations/{new-module}
```

### Step 2：修改 [MODULE] 区域

编辑 `prompt.md`，找到标记为 `[MODULE]` 的章节，替换为你的业务内容：

- **User Prompt** — 定义你的任务
- **Source** — 定义你的数据来源

**不可修改的区域：** System Prompt、Output、Quality Check、Error Handle（均为 `[SHARED]`）。

### Step 3：配置文件

编辑 `config.md`：
- `[长期]` — 关注维度、输出路径、推送渠道
- `[当期]` — 过滤阈值、数量上限

### Step 4：报告模板

在 `shared/templates/` 中创建 `{module-name}-report.md`，文件头部声明继承自 `report-base.md`。

### Step 5：质量评估

编辑 `QUALITY.md`，定义本模块的成功标准：
- 执行标准（频率、数据溯源、去重）
- 内容标准（长度、风格、准确性）
- 推送标准（渠道、格式）
- 行动标准（洞察质量、建议可执行性）

### Step 6：元信息

更新：
- `META.md` — 模块名称、分类
- `VERSION.md` — 版本号
- `CHANGELOG.md` — 初始记录

### Step 7：注册

在根目录 `README.md` 的「自动化模块」表格中新增一行。

## 分类体系

| 分类 | 说明 | 示例 |
|------|------|------|
| `content-aggregation` | 信息聚合 | github-trending、ai-news |
| `monitor` | 监控告警 | job-monitor |
| `reminder` | 定时提醒 | study-reminder |
| `integration` | 外部集成 | feishu |

## 版本规范

- 格式：`{major}.{minor}.{patch}`
- `major`：架构重构，prompt 分层变化
- `minor`：新增功能（新数据源、新输出渠道）
- `patch`：Prompt 措辞微调、Config 调整

所有版本变更记录在 CHANGELOG.md。
