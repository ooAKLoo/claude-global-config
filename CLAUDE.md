# 全局规范

本文件是所有项目通用的 Claude 指令索引。各主题的详细规范存放在 `~/.claude/docs/` 目录下。

生成前端代码时，**必须先读取对应的规范文件**再动手。

---

## 规范索引

| 主题 | 文件 | 何时读取 |
|------|------|----------|
| 设计系统 | `~/.claude/docs/design-system.md` | 生成任何 UI / 前端代码时 |
| 动效规范 | `~/.claude/docs/motion.md` | 生成含交互状态切换的 UI 时（Tab、按钮组、弹出等） |
| UI 映射表 | `~/.claude/docs/ui-map.md` | 新建项目需要 SectionLabel click-to-copy 时，或用户粘贴了 `[组件名] 描述 — 路径` 格式的内容时 |

---

## 技术栈偏好

- **框架**: React + TypeScript
- **构建**: Vite
- **样式**: Tailwind CSS（避免自定义 CSS，除非绝对必要）
- **动效**: Motion (Framer Motion) / GSAP
- **代码风格**: 函数组件 + Hooks，避免过度抽象

## Git 提交

使用 `<type>(<scope>): <中文摘要>`：type/scope 英文小写，冒号后一个空格，摘要用简体中文且末尾无句号。示例：`feat(miniapp): 重构成长页面为闪光时刻`。提交范围不混入无关改动；用户在当前任务中明确指定其他格式时从其要求。

<!-- LAN_4090_POLICY_START -->

## 局域网主机与交叉编译

- “Ubuntu / 4090”默认指公共开发机 `ubuntuerver`。连接、安装依赖、构建或使用去背景服务前，先读 `~/.codex/memories/lan_gpu_server.md`；主机身份、动态发现、SSH 校验与凭据定位只在该文件维护。
- Linux / 板端交叉编译默认在 4090 执行，不自动启动 Mac Docker Desktop；Apple SDK 构建与 USB 部署留在 Mac。远端离线时报告，用户明确要求后才改用 Mac。项目入口沿用各仓构建指南。
- 去背景优先使用全局 `rmbg-lan` MCP；无 MCP 时按上述记忆中的动态发现与 HTTP 流程执行，不写死 IP、不在项目重复配置。

<!-- LAN_4090_POLICY_END -->
