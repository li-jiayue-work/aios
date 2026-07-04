# AIOS — 个人 AI 自动化中心

把重复的信息收集、内容整理、定时提醒交给 AI，我只做决策。

---

## 目录结构

```
AIOS/
├── automations/              ← 自动化模块（每个模块统一结构）
│   └── {module-name}/
│       ├── README.md         ← 模块说明
│       ├── META.md           ← 元信息
│       ├── VERSION.md        ← 版本与兼容性
│       ├── CHANGELOG.md      ← 变更记录
│       ├── prompt.md         ← 分层 Prompt
│       ├── config.md         ← 配置（长期 + 当期）
│       ├── schedule.md       ← 执行计划
│       └── QUALITY.md        ← 质量评估标准
│
├── shared/                   ← 跨模块共享资源
│   ├── contracts/            ← 接口约定（config/quality/report schema）
│   ├── profile/              ← 用户长期偏好（全系统生效）
│   ├── prompts/              ← 通用 Prompt 架构文档
│   ├── templates/            ← 报告模板（基模板 + 各模块模板）
│   ├── configs/              ← 全局配置
│   └── utils/                ← 工具
│
├── reports/                  ← 最终产出（按年归档）
│   └── 2026/
│
├── health/                    ← 运行状态（status / last-run / heartbeat）
├── cache/                    ← 运行时缓存（可随时清理）
├── logs/                     ← 运行日志
├── docs/                     ← 开发规范与整体文档
├── dashboard.md              ← 系统仪表盘（打开第一眼）
├── RECOVERY.md               ← 灾难恢复指南
├── BACKUP.md                 ← 备份策略
└── REGRESSION_CHECKLIST.md   ← Shared 层回归检查清单
```

## 自动化模块

| 模块 | 状态 | 分类 | 说明 |
|------|------|------|------|
| [github-trending](automations/github-trending/) | ✅ 已上线 (v1.2.0) | content-aggregation | GitHub 趋势周报 |
| [ai-news](automations/ai-news/) | ✅ 已上线 (v1.1.0) | content-aggregation | AI 新闻日报 |
| product-hunt | ⏳ 待开发 | content-aggregation | Product Hunt 精选 |
| job-monitor | ⏳ 待开发 | monitor | 求职岗位监控 |
| study-reminder | ⏳ 待开发 | reminder | 学习提醒 |
| feishu | ⏳ 待开发 | integration | 飞书自动化 |

## Prompt 架构

所有模块共享同一套分层 Prompt 架构：

```
System Prompt  [SHARED]  ← 所有模块复用
User Prompt    [MODULE]  ← 各模块替换
Source         [MODULE]  ← 各模块替换
Filter         [CONFIG]  ← 引用 config.md
Output         [SHARED]  ← 所有模块复用
Quality Check  [SHARED]  ← 所有模块复用
Error Handle   [SHARED]  ← 所有模块复用
```

> 详见：[shared/prompts/workflow-pattern.md](shared/prompts/workflow-pattern.md)

## 开发路线

| 版本 | 内容 | 状态 |
|------|------|------|
| V1.0 | GitHub Trending 模板模块 + 分层 Prompt | ✅ 完成 |
| V1.1 | Shared 层（QUALITY + user-profile + PRINCIPLES + contracts） | ✅ 完成 |
| V1.2 | AI News Validation — 复制模板，验证可复用 | ✅ 完成 |
| V1.3 | Template Freeze — `[SHARED]` 层去业务化，两个模块逐字对齐 | ✅ 完成 |
| V1.4 | Operational Stability — 健康监控 + 仪表盘 + 恢复/备份 + 飞书 + 定时运行 | 🚧 当前 |
| V1.5 | Platform Stable — 连续运行验证通过，宣布稳定 | ⏳ 待验证 |
| V2.0 | Plugin Ecosystem — Product Hunt / Job Monitor / Learning | ⏳ 规划中 |

## 架构原则

详见 [AIOS_PRINCIPLES.md](docs/AIOS_PRINCIPLES.md)。核心 9 条，每次新增功能前先对照。

## 用户偏好

所有模块执行时自动读取 [shared/profile/user-profile.md](shared/profile/user-profile.md)。修改偏好文件后全系统生效，无需逐个模块更新 Prompt。
