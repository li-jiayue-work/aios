# Regression Checklist

> 修改 `shared/` 下任何文件后，必须执行此清单。
>
> 目的：保证 shared 层的改动不会悄悄破坏已有模块。

---

## 检查项目

### github-trending

- [ ] 是否能生成周报？（执行 prompt → 输出到 `reports/`）
- [ ] 报告格式是否仍符合 `shared/contracts/report.schema.md`？
- [ ] config 结构是否仍符合 `shared/contracts/config.schema.md`？
- [ ] QUALITY 结构是否仍符合 `shared/contracts/quality.schema.md`？
- [ ] QUALITY 自检是否通过（≥ 10 项）？
- [ ] 内容偏好与 `shared/profile/user-profile.md` 一致？

### ai-news

- [ ] 是否能生成日报？
- [ ] 报告格式是否仍符合 `shared/contracts/report.schema.md`？
- [ ] config 结构是否仍符合 `shared/contracts/config.schema.md`？
- [ ] QUALITY 结构是否仍符合 `shared/contracts/quality.schema.md`？
- [ ] QUALITY 自检是否通过（≥ 10 项）？
- [ ] 内容偏好与 `shared/profile/user-profile.md` 一致？

---

## 修改范围 → 检查范围

| 修改的 shared 文件 | 必须检查 |
|---------------------|----------|
| `templates/report-base.md` | github-trending + ai-news 报告格式 |
| `profile/user-profile.md` | github-trending + ai-news 内容相关性 |
| `prompts/workflow-pattern.md` | github-trending + ai-news prompt 结构完整性 |
| `contracts/report.schema.md` | github-trending + ai-news 报告是否符合新约定 |
| `contracts/config.schema.md` | github-trending + ai-news config 是否符合新约定 |
| `contracts/quality.schema.md` | github-trending + ai-news QUALITY 是否符合新约定 |
| `templates/{module}-report.md` | 仅该模块 |
| `AIOS_PRINCIPLES.md`（在 docs/） | 人工审查，无需重新生成 |
| `module-template.md`（在 docs/） | 人工审查，无需重新生成 |

---

## 执行时机

- 每次修改 `shared/` 下任何文件后
- 每次升级 AIOS 版本号前
- 每新增一个模块后（验证已有模块未被影响）
