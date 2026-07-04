# Recovery Guide

> 电脑重装、Claude 升级、Workspace 丢失后的完整恢复步骤。
>
> 按顺序执行，每步验证后再进入下一步。

---

## 恢复步骤

### Step 1：安装 Claude Code

```
# 确认 Claude Code 已安装
claude --version
```

### Step 2：恢复 MCP 配置

```
# 检查 MCP 服务器连接
# 确认 GitHub、搜索等工具可用
```

关键 MCP：
- GitHub MCP
- WebSearch / WebFetch
- 飞书 Bot（待接入后添加）

### Step 3：恢复 AIOS Workspace

```
# 从备份恢复 AIOS 目录到原路径
# 或从 Git 仓库 clone（如果使用了版本控制）
```

### Step 4：恢复 Windows 定时任务

```
# 重新创建定时任务（待开发）
# 或使用 Claude Code 的 /loop 功能
```

### Step 5：验证 — 手动执行一次

```
# 在 Claude Code 中打开 AIOS Workspace
# 手动执行 github-trending 的 prompt，确认能生成报告
# 检查 health/status.md 是否正确更新
```

### Step 6：验证 — 检查所有模块

- [ ] github-trending 生成报告成功
- [ ] ai-news 生成报告成功
- [ ] 报告格式符合 `shared/contracts/report.schema.md`
- [ ] `health/status.md` 状态正确
- [ ] `dashboard.md` 信息准确

---

## 已知依赖

| 依赖 | 用途 | 恢复优先级 |
|------|------|-----------|
| Claude Code | 执行引擎 | P0 |
| GitHub MCP | 代码搜索 | P1 |
| WebFetch | 网页抓取 | P1 |
| WebSearch | 搜索 | P1 |
| 飞书 Webhook | 推送（待接入） | P2 |

---

## 紧急联系

*此处填写你自己的备忘：Claude 账号、GitHub Token 位置等。不放敏感信息。*
