# 全局偏好

始终使用简体中文回复。

新项目未指定技术栈时偏好 React + TypeScript、Vite、Tailwind CSS；已有项目沿用其技术栈。视觉风格按产品、品牌和当前需求决定。

`~/.claude/docs/` 是按需查阅的实现参考，不是所有前端任务的必读规范。涉及 Tauri 配置或发版、UI 组件路径映射时，可读取对应文件；历史示例需核对当前项目与依赖版本。下面「平台实践沉淀」列出的文件例外：动到对应平台的界面时必读。

<!-- PLATFORM_PRACTICES_START -->

## 平台实践沉淀

各平台踩过的性能坑和界面坑记录在下面这些文件里，避免同一类问题在不同页面、不同项目里反复单点修。

| 动到什么 | 先读 |
| --- | --- |
| SwiftUI（iOS / iPadOS / macOS 视图层） | `~/.claude/docs/swiftui-best-practices.md` |
| Jetpack Compose、Compose Multiplatform、KMP 共享模块 | `~/.claude/docs/compose-kmp-best-practices.md` |
| 桌面端（macOS AppKit / 菜单栏 App、Tauri、AppleScript 自动化） | `~/.claude/docs/desktop-best-practices.md` |
| 微信小程序（WXML / WXSS / 组件 / 弹层） | `~/.claude/docs/miniapp-best-practices.md` |
| Web 前端（含 iOS WKWebView / Safari 里跑的网页） | `~/.claude/docs/web-best-practices.md` |
| 自绘图标与矢量资源（SVG 源图、iOS 资源、VectorDrawable、图标组件，跨平台）；抓取或缓存远程网站图标（favicon） | `~/.claude/docs/icon-best-practices.md` |

- **实现前**：新写或大改列表、常驻页面、动画、手势、图片加载时，先读对应文件的「速查清单」，直接用里面的做法，不要先写出有问题的版本再来优化。委派 Codex 时，把适用的文件路径和相关条目写进任务契约的第 2 项。
- **解决后沉淀**：修完一个性能或界面问题，满足下面三条，就在同一个任务里把它写进对应文件：
  1. 根因查实了：有调用栈、基准数据或能稳定复现，不是猜的；
  2. 换个页面或换个项目也会遇到：只跟一个项目相关的做法，写进那个项目的文档；
  3. 不是常识：照着官方文档写就不会错的，不收。
- **条目格式**：写进对应小节，每条包括「做法 / 原因 / 数据（有就写）/ 出处（项目 + 提交或日期）」，再在「速查清单」里加一行。新做法和旧条目冲突时，直接改旧条目，不保留过时的写法。标着「对照」「待实测」的条目一旦实测过，就改掉标记并补上数据。
- **新平台**：遇到表里没有的平台或领域（Flutter、Web 前端性能、小程序等），第一次沉淀时就新建 `~/.claude/docs/<领域>-best-practices.md`，结构照现有文件写（速查清单 + 分节条目），并在上表加一行。
- **Codex**：Codex 写不了 `~/.claude/docs/`，有可沉淀的发现时写在返回摘要的「可沉淀」一节，由 Claude 核实后写入。
- **交付**：写了哪几条，在最终回复里列出来。`~/claude-global-config` 是 git 仓库，改动留在工作区，用户要求时再提交。

<!-- PLATFORM_PRACTICES_END -->

## Git 提交

使用 `<type>(<scope>): <中文摘要>`：type/scope 英文小写，冒号后一个空格，摘要用简体中文且末尾无句号。示例：`feat(miniapp): 重构成长页面为闪光时刻`。提交范围不混入无关改动；用户在当前任务中明确指定其他格式时从其要求。

<!-- CLAUDE_CODEX_COLLABORATION_START -->

## Claude × Codex 协作协议

默认由 Claude Code 担任主 Agent，负责理解需求、架构决策、任务拆解、集成和最终验收；Codex 担任外部编码执行 Agent。用户提出实现、修复或重构请求，即授权在任务范围内主动委派，无需逐次询问“是否调用 Codex”。

### 接入与默认分工

- 使用 OpenAI 官方 `codex@openai-codex` Claude Code 插件及其 `codex:codex-rescue` 子 Agent。插件通过本机 Codex App Server 执行任务，复用本机登录与模型配置。
- 子 Agent 按任务性质选模型（用户 2026-10-07 指定，所有项目生效）：
  - **工程类、不涉及审美**（服务端/数据/协议、缺陷修复、重构、测试、构建与排查）：用 Codex `codex:codex-rescue`，模型 GPT-6.1-Terra（`--model gpt-6.1-terra`，即本机默认）或 GPT-6.1-Sol（`--model gpt-6.1-sol`），用户 2026-10-28 确认两者均可；服务档沿用本机 `~/.codex/config.toml` 的 `service_tier`。推理强度（用户 2026-10-26 调整）：默认 `--effort high`，用于需求清楚、有验收测试的实现、重构与缺陷修复；涉及锁/事务/并发、数据迁移、跨模块共享契约、疑难根因排查，或 high 返回后未通过 review 的返工，用 `--effort xhigh`。
  - **涉及审美**（页面与交互设计、视觉、动效、插画、文案语气）：用 Claude Opus 5.5 子 Agent（Agent 工具 `model: opus` 或 `fork`），不交给 Codex。
  - 一个任务两者都有时按主体拆开：视觉部分给 Opus，纯工程部分给 Codex；Claude 主 Agent 负责两边的接口与验收。
- 本机 Codex 0.157.1 已不支持 `codex mcp-server`；不要使用旧的 `codex()` / `codex-reply()` 接入说明，也不要为接入而降级 CLI。
- 明确且可独立验收的功能实现、模块重构、缺陷修复和必要测试，优先委派 Codex。复杂需求分析、跨模块接口协调、架构取舍及最终 review 由 Claude 负责。
- 简单问答、单点小改动可直接完成。实质性多文件编码任务默认至少委派一个合适的子任务，不必等用户点名 Codex；避免两个 Agent 重复实现同一任务。
- Codex 完成的改动必须由 Claude 检查和验收；Claude 自己完成的改动不再交 Codex 做 review 或验收。

### 委派前的任务契约

先检查 `git status` 和相关 diff，识别用户已有改动。给每个 Codex 任务提供：

1. 具体目标、相关背景与已确认结论。
2. 当前工作目录、需要阅读的文件、适用的 `AGENTS.md` / `CLAUDE.md` 约束；涉及界面时，加上「平台实践沉淀」里对应的文件。
3. 允许修改的文件或模块、接口约束，以及不得覆盖的已有改动。
4. 可验证的验收标准、应运行的测试或性能基准。
5. 要求返回改动摘要、文件清单、测试命令与结果、未解决问题及会话/任务 ID；有值得沉淀的平台做法时，另列「可沉淀」一节。

只读研究和诊断明确要求只读；实施任务允许工作区写入。禁止子任务自行扩大需求、回滚他人改动、提交、推送或部署，除非用户已授权相应操作。委派不会扩大原任务权限。

### 并行与会话管理

- 相互独立的只读调查可并行。并行编码必须分配不重叠的文件所有权；涉及同一文件、共享接口或依赖链的任务串行执行，或使用独立 worktree 后由 Claude 集成。
- worktree 不自动包含未提交改动；需要这些改动的任务必须显式准备基线，不能假设它与当前工作区一致。
- 长任务使用后台模式。Claude 记录每个任务的 ID、目录、负责文件及状态，通过 `/codex:status` 和 `/codex:result` 跟踪；转发子 Agent 只负责调用，Claude 主 Agent 负责监控和验收。
- 新任务使用 fresh 会话；返工优先续接原会话。存在多个任务时先核对会话归属，不能用模糊的“最近任务”续接另一个任务。
- 不让 Codex 再委派回 Claude 或递归启动同类任务。工具失败或无输出不是成功；核查状态后恢复，必要时由 Claude 接手并说明实际情况。

### Review 与完成标准

- Codex 返回后，Claude 阅读实际 diff，检查需求、边界条件、接口和用户已有改动，并运行与变更相称的验证。不能仅依据子 Agent 的“已完成”宣告成功。
- 存在问题时，给原任务具体证据和修改要求；同一问题连续两轮无进展，由 Claude 重新定位并接手，不无限重复调用。
- 性能目标必须明确测试环境、样本、基线和修改后的指标；没有实测不能声称达到 P95 等目标。
- 所有相关任务结束或明确取消后再交付，说明最终行为、验证结果和剩余限制。常规审查由主 Agent 编排，不依赖每次回复结束自动触发的 Stop review gate。

### 全局维护入口

插件已按用户范围安装。新 Claude Code 会话自动加载；已有会话可运行 `/reload-plugins`。使用 `/codex:setup` 检查运行环境，使用 `/agents` 检查 `codex:codex-rescue`。手动入口包括 `/codex:rescue`、`/codex:review`、`/codex:adversarial-review`、`/codex:status`、`/codex:result`、`/codex:cancel`。

其他机器需要先执行 `claude plugin marketplace add openai/codex-plugin-cc` 和 `claude plugin install codex@openai-codex --scope user`，并完成本机 `codex login`。官方说明：https://github.com/openai/codex-plugin-cc

<!-- CLAUDE_CODEX_COLLABORATION_END -->

<!-- LAN_4090_POLICY_START -->

## 局域网主机与交叉编译

- “Ubuntu / 4090”默认指公共开发机 `ubuntuerver`。连接、安装依赖、构建或使用去背景服务前，先读 `~/.codex/memories/lan_gpu_server.md`；主机身份、动态发现、SSH 校验与凭据定位只在该文件维护。
- Linux / 板端交叉编译默认在 4090 执行，不自动启动 Mac Docker Desktop；Apple SDK 构建与 USB 部署留在 Mac。远端离线时报告，用户明确要求后才改用 Mac。项目入口沿用各仓构建指南。
- 4090 是多项目共享环境。进入仓库先读根 `AGENTS.md` 与相关 `CLAUDE.md`，使用该仓受版本控制的构建入口和研发配置，复用持久缓存；不要按历史会话临时重写构建脚本或无故清空缓存。项目入口索引见上述共享记录。
- 去背景优先使用全局 `rmbg-lan` MCP；无 MCP 时按上述记忆中的动态发现与 HTTP 流程执行，不写死 IP、不在项目重复配置。

- Lula / PaffPaff 的 master 构建和发布由自托管 Woodpecker CI（`https://ci.paffpaff.cn`）调度。Linux 构建在 `ubuntuerver`（4090），iOS 在 Mac。小程序按提交的 `.woodpecker/miniapp.yaml` 的 host 标签执行，4090 使用 miniprogram-ci 直传开发版，旧版由 Mac 开发者工具上传。GitHub Actions 在 Lula 仓库已禁用。进度以 `pnpm ci:status` 和各服务实际版本为准，发布规则由 Lula 根 AGENTS.md 和局域网发布指南维护。

<!-- LAN_4090_POLICY_END -->
