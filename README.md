# Claude Global Config

跨项目的个人偏好与按需实现参考。

将 `CLAUDE.md` 链接到 `~/.claude/CLAUDE.md`，将 `docs/` 链接到 `~/.claude/docs`。Claude 自动读取入口；参考文件只在相关任务需要时读取。

`docs/` 包含 UI、动效、布局、Canvas、Tauri 与 UI 组件映射参考，以及各平台的实践沉淀（`*-best-practices.md`，由 Agent 按 `CLAUDE.md`「平台实践沉淀」持续补充）。示例不是跨项目强制规范，使用前核对项目与依赖。新增内容只记录可复用且非显然的知识，不累积固定审美、通用教程或单次故障的全局禁令。

Git 提交规范统一写在 `CLAUDE.md`，不再另建 `rules/git-commit-message.md`。局域网主机的执行摘要也在入口；身份、服务与凭据定位只查 `~/.codex/memories/lan_gpu_server.md`。项目约束留在各仓根目录及确有专属规则的子项目。
