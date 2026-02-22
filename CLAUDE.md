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
