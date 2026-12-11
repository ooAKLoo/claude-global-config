# 桌面端最佳实践（macOS 原生 / Tauri）

写或改桌面端（macOS 菜单栏 App、AppKit、桌面版 SwiftUI、Tauri）前，先过一遍「速查清单」。SwiftUI 视图层面的做法看 `swiftui-best-practices.md`；Tauri 的配置和发版看 `tauri-guide.md` 和 `tauri-release.md`。本文件只收桌面端特有的问题。

维护规则见全局 `CLAUDE.md`「平台实践沉淀」。

## 速查清单

1. 不会变的东西只读一次：会话记录开头这类写下后不再改的内容，读完放进内存缓存，多个服务入口共用一份。（§I/O）
2. 只需要文件开头时只读开头：读到换行就停，并设读取上限。（§I/O）
3. App 启动后在后台预热常用数据，用户第一次打开时不用从头读。（§I/O）
4. AppleScript 控制「终端」或 iTerm2：批量读取窗口 ID，跳过 `missing value`；只认仍有进程的标签页。（§自动化）
5. AppleScript 遇到瞬时错误，按短间隔补试一两次，补试前重新核对目标，总时长不超过原定期限。（§自动化）
6. 涉及真实用户配置（钩子、设置文件）的安装逻辑，一律在临时目录里测试。（§安全）
7. 本机 IPC 用 `interprocess` 的 Unix 域套接字时，先建 0700 目录再绑定，绑定后 chmod 0600 并校验对端 UID；macOS 上 `ListenerOptionsExt::mode` 不可用。（§安全）
8. 在 Mac 上给 Tauri 交叉编译 Windows：`cargo xwin build` + 把 Rust 自带的 `rust-lld` 软链成 `lld-link`，加 `--features tauri/custom-protocol`，不经 `tauri build`。（§发版）

## I/O

### 不变的数据只读一次，并在启动时预热
- **做法**：「会话记录路径 → 记录里的 cwd」这类写下后不再改的映射，读一次就缓存。本机 HTTP 和加密中转这样的多个入口共用一份缓存。App 启动后在后台先扫一遍。每次扫描后只保留这次还在的条目，防止缓存无限增长。
- **原因**：每次请求都重读几百个会话记录的开头，手机打开仓库列表会明显慢。
- **出处**：守夜 Mac `3203672`（`Workspaces.swift`）。

### 只读需要的那一段
- **做法**：只需要首行时，按块读取，读到换行就停，并设上限（例如 256KB），超过上限还没换行就截断。
- **原因**：首行可能有几十 KB（例如带完整指令），整个文件读进来就更大了。
- **出处**：守夜 Mac `3203672`。

## 自动化（AppleScript / 辅助功能）

### 遍历窗口时容忍幽灵对象
- **做法**：「终端」的窗口 ID 和标签页 tty 用一条语句批量读取，跳过 `missing value`。已结束的标签页会残留旧 tty，而 tty 可能被新窗口复用，所以发送和关闭只认仍有进程的标签页。iTerm2 逐个窗口遍历时，每个窗口单独做容错。
- **原因**：「终端」会留下读不到 id 的幽灵窗口，逐个遍历读到它时会报 -1728，整次查找失败。
- **出处**：守夜 Mac `f8fecda`。

### 瞬时错误补试
- **做法**：窗口正在开关、「终端」正忙或刚重启时，会报 -1728、-1719、-27001、-1712、-609、-600 这类错误。只在脚本还没产生副作用（没输出就绪标记、没写入）时补试，间隔 0.15 秒、0.4 秒，最多两次，总时长不超过原定期限，每次补试前重新核对目标会话。
- **原因**：这些错误多半过一会儿就好；已经写入过再补试，会重复输入。
- **出处**：守夜 Mac `9707507`。

## 安全

- 改用户真实配置的逻辑（Claude / Codex 钩子、`settings.json`、`config.toml`），只在临时目录里测试。真实安装只能由用户在 App 里点按钮触发。钩子桥必须失败即放行：出任何异常都以退出码 0、无输出立即结束。（守夜 `AGENTS.md`）

### 本机套接字只给当前用户
- **做法**：用 `interprocess` 的本地套接字时，Unix 上先建好 0700 的专属目录再绑定，绑定后把套接字设为 0600，收发两端都校验对端的有效 UID。Windows 命名管道用只含当前用户的安全描述符。
- **原因**：`ListenerOptionsExt::mode` 在 macOS 上返回 `Unsupported`，靠它设权限会静默失效。
- **数据**：回归测试核对了目录和套接字权限，并确认第二个监听器抢不走端点。
- **出处**：守夜 Desktop `4bca6ff`（`crates/core/src/hook_socket.rs`）。

## 发版

### 在 Mac 上交叉编译 Tauri 的 Windows 版
- **做法**：`cargo install --locked cargo-xwin`；把 `$(rustc --print sysroot)/lib/rustlib/<host>/bin/rust-lld` **软链**成名为 `lld-link` 的文件放进 PATH，并把 Homebrew `llvm/bin`（`clang-cl`、`llvm-lib`，`ring` 要用）放进 PATH；先 `pnpm build` 出前端，再 `cargo xwin build -p <app> --release --target x86_64-pc-windows-msvc --features tauri/custom-protocol`。sidecar 用同样方式先编好，按 `<名字>-x86_64-pc-windows-msvc.exe` 放进 `src-tauri/binaries/`。没有 `makensis` 时只能发便携 zip。
- **原因**：本机 Homebrew 装不了 lld/NSIS（要 `sudo chown /usr/local/libexec`）；写成 `rust-lld -flavor link` 的包装脚本不行，flavor 要靠 argv[0] 是 `lld-link` 才生效。`pnpm tauri build --runner cargo-xwin` 的 `beforeBuildCommand` 若用普通 cargo 编 sidecar，交叉编译会失败；绕开 CLI 时不加 `custom-protocol`，exe 会去连 devUrl 而不是内嵌前端。混着用两种方式构建后出现过宿主 proc-macro dylib 损坏（`mis-aligned LINKEDIT string pool`），删 `target/release` 重编即可。
- **数据**：守夜 Desktop 冷编约 5 分钟，Tick.exe 20 MB，zip 8.5 MB。
- **出处**：守夜 `Desktop/scripts/package-windows.sh`（`841ca24`，2026-12-11）。

