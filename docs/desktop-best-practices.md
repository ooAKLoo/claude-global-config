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
9. Tauri 原生资源（缓存会话、租约、监听）按「窗口 + 前端会话 id」登记时，同一 id 的打开要计数、关到零才释放；前端会话 id 若用 `useRef` 固定，StrictMode 或换源重开会让上一次迟到的 close 删掉新的打开。（§生命周期）
10. 给苹果设备（WKWebView / AVPlayer）转 AAC 时用 `aformat=channel_layouts=mono|stereo|5.1` 收成标准布局；5.1(side) 等非标准布局会写成 PCE，CoreAudio 打不开、整轨无声。（§媒体）
11. 远程操作终端窗口（关窗、收起等）时，写前复核不通过就回到观察、按当前进程状态换动作，在一个总期限内收敛，不要一次复核失败就放弃；进程和窗口各自变化，复核时状态往往只是在过渡。（§自动化）
12. 自定义标题栏的窗口（Tauri `Overlay`、`FullSizeContentView`、`decorations: false`）一建好就检查拖拽区：每种布局下顶栏都要能拖、能双击缩放。WebView 盖住标题栏后不会拖窗口；外部网址的页面没有 IPC，`data-tauri-drag-region` 不起作用，要用原生视图接管顶部那条。（§窗口）

## 窗口

### 自定义标题栏：每种布局都要留可拖动的区域
- **做法**：窗口一改成自定义标题栏，就把「能拖、能双击缩放」当验收项，每种布局（标准、沉浸、全屏）各试一遍。自己的前端页面用 `data-tauri-drag-region`，并给那个窗口或 WebView 的 capability 加 `core:window:allow-start-dragging`（Windows 自绘栏同样需要）。加载外部网址的 WebView 没有 IPC，或已移除 `ipc` 消息处理，这时在 WebView 的父视图里、紧贴它的上方加一个原生 `NSView`，只盖页面让出的顶部那条（高度跟着页面避让变量走，标准布局时隐藏）。在 `mouseDown:` 里调 `[window performWindowDragWithEvent:]`；`clickCount == 2` 时读 `AppleActionOnDoubleClick`，`Minimize` 最小化，`None` 不动，其余缩放；同时设 `acceptsFirstMouse` 为 YES。红绿灯和挂在标题栏容器上的按钮仍在它上层，不受影响；只用来展示的图标让 `hitTest:` 返回 nil，拖动能落到下面。
- **原因**：`TitleBarStyle::Transparent` 不铺满内容，系统标题栏自己能拖；一旦切到 `NSWindowStyleMaskFullSizeContentView`（Tauri `Overlay` 或运行时改 styleMask），WKWebView 就盖住了标题栏区域，标题栏上的点击都交给 WebView，而 WKWebView 不会拖窗口，整个窗口就拖不动了。窗口能拖本来是系统给的，改造时容易漏掉，平时开的又多是标准布局，问题会一直留到用户打开沉浸页才暴露。
- **数据**：单元测试通过、已打包装机；真机拖动效果待用户确认（待实测）。
- **出处**：oVita Desktop `8e43b89db`（`src-tauri/src/site_window/toolbar.m`，小站沉浸窗口），2026-12-13。

## I/O

### 不变的数据只读一次，并在启动时预热
- **做法**：「会话记录路径 → 记录里的 cwd」这类写下后不再改的映射，读一次就缓存。本机 HTTP 和加密中转这样的多个入口共用一份缓存。App 启动后在后台先扫一遍。每次扫描后只保留这次还在的条目，防止缓存无限增长。
- **原因**：每次请求都重读几百个会话记录的开头，手机打开仓库列表会明显慢。
- **出处**：守夜 Mac `3203672`（`Workspaces.swift`）。

### 只读需要的那一段
- **做法**：只需要首行时，按块读取，读到换行就停，并设上限（例如 256KB），超过上限还没换行就截断。
- **原因**：首行可能有几十 KB（例如带完整指令），整个文件读进来就更大了。
- **出处**：守夜 Mac `3203672`。

## 生命周期（Tauri 前端 ↔ 原生）

### 同一会话 id 的打开按次数计数
- **做法**：原生侧以「窗口 label + 前端会话 id」为键登记的会话（视频缓存、播放租约等），open 时已有就计数加一，close 减一，到零才移除；窗口销毁时一次清空。依赖会话存活的后台任务（下载器）在后续心跳里发现「有会话但任务已退出」就重新拉起。
- **原因**：前端会话 id 存在 `useRef` 里，React StrictMode（开发版）会让 effect 跑「开 → 关 → 开」，换源也会同 id 重开；三次 IPC 并发执行，第一次的 close 常晚于第二次 open 到达，直接 `remove(owner)` 会把新的打开一起删掉。后台下载器看到没有会话就退出，WebView 的回环读取干等到超时，Rova 上一个请求都没有。
- **数据**：出错时板端 0 条取流请求，本地稀疏缓存文件占用 0 字节；30 s 报首帧超时，60 s 报 MediaError 4。
- **出处**：oVita Desktop `8a7b0032b`（`src-tauri/src/video_cache/mod.rs`），2026-12-11。

## 媒体

### 转给苹果设备的 AAC 只用标准声道布局
- **做法**：ffmpeg 转码 AAC 时加 `-filter:a:0 aformat=channel_layouts=mono|stereo|5.1`，多声道下混到 5.1；检查已有文件时读 `esds` 里 AudioSpecificConfig 的 `channelConfiguration`，为 0（PCE）就重转。`ffprobe` 显示 `channel_layout=unknown` 是同一个信号。
- **原因**：DTS / AC-3 常见的 5.1(side) 直接转 AAC，ffmpeg 只能用 PCE 描述声道；CoreAudio 不支持，WKWebView 与 AVPlayer 播放时画面正常、整条音轨静音，不报错。
- **数据**：`afinfo` 对 PCE-AAC 报 `Couldn't open input file`，同内容标准 5.1 正常解码；本机 ffmpeg 8.0 实测 5.1(side)、5.0(side)、quad、4.0、6.1、7.1 经 aformat 都落到 5.1，2.1 落到 stereo，全部能被 CoreAudio 打开。
- **出处**：oVita Server `2cde1ec42`（`foundation/playback-form`），2026-12-12。

## 自动化（AppleScript / 辅助功能）

### 遍历窗口时容忍幽灵对象
- **做法**：「终端」的窗口 ID 和标签页 tty 用一条语句批量读取，跳过 `missing value`。已结束的标签页会残留旧 tty，而 tty 可能被新窗口复用，所以发送和关闭只认仍有进程的标签页。iTerm2 逐个窗口遍历时，每个窗口单独做容错。
- **原因**：「终端」会留下读不到 id 的幽灵窗口，逐个遍历读到它时会报 -1728，整次查找失败。
- **出处**：守夜 Mac `f8fecda`。

### 瞬时错误补试
- **做法**：窗口正在开关、「终端」正忙或刚重启时，会报 -1728、-1719、-27001、-1712、-609、-600 这类错误。只在脚本还没产生副作用（没输出就绪标记、没写入）时补试，间隔 0.15 秒、0.4 秒，最多两次，总时长不超过原定期限，每次补试前重新核对目标会话。
- **原因**：这些错误多半过一会儿就好；已经写入过再补试，会重复输入。
- **出处**：守夜 Mac `9707507`。

### 关窗这类多步操作用收敛循环，不用一次性分支
- **做法**：每轮先读 tty 上的进程，按当前状态选动作：会话还活着就发信号，只剩空闲 shell 就关容器，tty 空了就按已结束窗口关；osascript 写前复核不通过、定位瞬时失败、shell 正在退出时都回到观察，只有出现非 shell 进程、未授权、终端不支持或总期限到时才结束。tty 读失败不能当作空。已结束窗口只在剩下的 shell 早于原会话启动时才关，排除 tty 被新窗口复用。
- **原因**：「终端」执行 `.command` 实为 `'<脚本>'; exit`，工具退出后外层 zsh 会自己存历史并 exit。osascript 启动要一两百毫秒，回调复核时 shell 已退，旧代码按「复核失败」放弃，窗口停在「[进程已完成]」（用户的「shell 退出时」设为不关闭窗口时必现）。
- **数据**：回归测试中第一次写前授权因 shell 退出被撤回，第二轮按空 tty 关窗成功；多标签窗口只发一次 `exit`。
- **出处**：守夜 Mac `d12aef8`、`119e9ba`（2026-12-12）。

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

