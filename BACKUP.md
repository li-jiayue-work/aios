# Backup Guide

> 换电脑或重装后，一分钟恢复 AIOS。

---

## 必须备份

这些文件定义了 AIOS 的全部逻辑，丢失则无法恢复。

```
AIOS/
├── automations/              ← 所有模块的 prompt / config / quality
├── shared/                   ← profile / contracts / templates / prompts
├── docs/                     ← 开发规范和原则
├── health/                   ← 运行状态（可选，丢失后首次运行即恢复）
├── dashboard.md              ← 系统仪表盘
├── RECOVERY.md               ← 恢复指南（本文件依赖它）
└── BACKUP.md                 ← 本文件
```

**备份方式：** ZIP 打包 → 云盘 / GitHub 私有仓库。

---

## 不需要备份

这些文件可以随时重建，备份它们浪费空间。

```
AIOS/
├── cache/                    ← 运行时缓存
├── logs/                     ← 运行日志
└── reports/                  ← 历史报告（除非你想保留阅读记录）
```

---

## 敏感文件

以下文件**不在 AIOS 目录内**，但也需要备份：

| 文件 | 位置 | 说明 |
|------|------|------|
| Claude 配置 | `~/.claude/` | MCP 配置、权限设置 |
| Windows 定时任务 | 任务计划程序 | 导出为 XML（待开发后添加） |
| 飞书 Webhook | 飞书开放平台 | 记下 URL，不放 AIOS 目录内 |

---

## 恢复耗时

| 步骤 | 预计时间 |
|------|----------|
| 安装 Claude Code | 5 分钟 |
| 恢复 MCP 配置 | 2 分钟 |
| 解压 AIOS 目录 | 1 分钟 |
| 手动验证一次执行 | 5 分钟 |
| **总计** | **< 15 分钟** |
