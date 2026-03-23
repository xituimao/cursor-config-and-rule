# cursor-config-and-rule

团队/个人通用的 Cursor 配置备份仓库。

当前备份内容：
- `.cursor/agents/`
  - `product-manager.md`
  - `software-architect.md`
  - `software-developer.md`
  - `software-test-engineer.md`
- `.cursor/skills/team/SKILL.md`

## 目标

- 跨电脑备份，避免本地 `~/.cursor` 丢失。
- 支持在新机器快速恢复自定义 subagent 与 skill。

## 恢复建议

将仓库中的 `.cursor/agents` 与 `.cursor/skills` 同步到：
- Windows: `C:\Users\<用户名>\.cursor\agents` 与 `C:\Users\<用户名>\.cursor\skills`

