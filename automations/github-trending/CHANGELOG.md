# CHANGELOG

> 记录每次 Prompt / Config / Template 的变更，半年后你能知道为什么 Prompt 长成今天这样。

---

## v1.2.0 (2026-07-04)

**变更类型：** Template Freeze — `[SHARED]` 层去业务化

**Prompt 变更（`[SHARED]` 层）：**
- Output：模板路径和文件命名移至 config.md，`[SHARED]` 只保留通用规则（编码、格式、覆盖策略、长度限制、schema 引用）
- Quality Check：`语言分类` → `分组维度`，`star 数` → `数据`，措辞完全通用化
- Error Handle：`GitHub Trending 页面` → `数据源`，`语言分类页面` → `分组数据源`，所有业务词汇替换为通用词汇
- Filter：`每种语言 N 个` → `每个分组维度 N 个`，`star 阈值` → `数据阈值`

**影响：**
- 与 `ai-news/prompt.md` 的 `[SHARED]` 层现在逐字相同
- 新增模块时，`[SHARED]` 层零修改即可复用

---

## v1.1.0 (2026-07-04)

**变更类型：** 质量体系 + 全局偏好

**新增：**
- `QUALITY.md` — 模块质量评估标准（执行/内容/推送/行动 四维度 13 项检查）
- `shared/profile/user-profile.md` — 全局用户偏好（目标领域、关注偏好、输出风格）
- `docs/AIOS_PRINCIPLES.md` — AIOS 架构 8 条原则

**Prompt 变更：**
- System Prompt 新增偏好设置：执行前读取 `user-profile.md`
- Quality Check 新增：关联 `QUALITY.md` 整体评估 + `user-profile.md` 偏好对齐
- 以上变更为 `[SHARED]` 层，所有模块自动受益

**文档变更：**
- README 新增「质量评估」「用户偏好」章节
- 根 README 新增「开发路线」和「架构原则」章节
- `module-template.md` 新增 QUALITY.md 作为标准文件

---

## v1.0.0 (2026-07-04)

**变更类型：** 初始版本

**Prompt：**
- 建立分层 Prompt 架构（System → User → Source → Filter → Output → Quality Check → Error Handle）
- System Prompt 提取为 `[SHARED]`，未来所有模块复用
- User Prompt 定义 GitHub Trending 抓取任务

**Config：**
- 拆分长期配置与当期配置
- 关注语言：Python / TypeScript / Go / Rust
- 过滤规则：排除教程/Awesome 列表，优先 star > 500

**Template：**
- 新建通用报告基模板 `shared/templates/report-base.md`
- github-trending 报告模板继承基模板

**输出：**
- 首期周报 Week 27 生成
