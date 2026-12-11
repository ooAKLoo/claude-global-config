# Tauri 2 配置指南

## 窗口配置

macOS 使用 Overlay titlebar 风格（交通灯嵌入内容区）：

```json
// src-tauri/tauri.conf.json → app.windows[0]
{
  "titleBarStyle": "Overlay",
  "trafficLightPosition": { "x": 16, "y": 23 },
  "decorations": true,
  "transparent": false
}
```

前端 TitleBar 组件需要：
- `data-tauri-drag-region` 属性启用拖拽
- 左侧 `w-[78px]` spacer 为交通灯留空
- 高度 `h-[52px]`

```json
// tauri.conf.json → app
"macOSPrivateApi": true  // Overlay titlebar 必需
```

## 插件系统

Tauri 2 插件需要 **三处配置**，缺一不可：

### 1. Cargo.toml 依赖

```toml
tauri-plugin-shell = "2"
tauri-plugin-fs = "2"
tauri-plugin-dialog = "2"
tauri-plugin-store = "2"
tauri-plugin-os = "2"
```

### 2. main.rs 注册

```rust
tauri::Builder::default()
    .plugin(tauri_plugin_store::Builder::default().build())
    .plugin(tauri_plugin_shell::init())
    .plugin(tauri_plugin_fs::init())
    .plugin(tauri_plugin_dialog::init())
    .plugin(tauri_plugin_os::init())
```

### 3. capabilities/default.json 权限

每个插件需要显式声明权限，否则前端调用会被拒绝。

## Sidecar 配置 ⚠️

Sidecar 是 Tauri 运行外部二进制的机制。需要 **四处配置**：

### 1. tauri.conf.json 声明

```json
"bundle": {
  "externalBin": ["binaries/audioscope-sidecar"]
}
```

### 2. 开发用 shell wrapper

放在 `src-tauri/binaries/` 下，文件名必须带平台后缀：

```
audioscope-sidecar-aarch64-apple-darwin          # macOS ARM
audioscope-sidecar-x86_64-apple-darwin           # macOS Intel
audioscope-sidecar-x86_64-pc-windows-msvc.exe    # Windows
```

获取当前平台后缀: `rustc -vV | grep host | cut -d' ' -f2`

**路径注意**: Tauri 会将 sidecar 复制到 `src-tauri/target/debug/`，所以 wrapper 中的相对路径需要从该位置算起（`../../../` 到项目根目录）。

### 3. capabilities 中 shell scope（关键！）

```json
{
  "identifier": "shell:allow-execute",
  "allow": [{ "name": "binaries/audioscope-sidecar", "sidecar": true }]
},
{
  "identifier": "shell:allow-spawn",
  "allow": [{ "name": "binaries/audioscope-sidecar", "sidecar": true }]
}
```

不加 scope 会报 `Scoped command not found` 错误。unscoped 的 `shell:allow-execute` / `shell:allow-spawn` 不覆盖 sidecar。

### 4. 前端调用

```typescript
import { Command } from "@tauri-apps/plugin-shell";
const command = Command.sidecar("binaries/audioscope-sidecar");
const child = await command.spawn();
await child.write(JSON.stringify({ type: "ping" }) + "\n");
```

## NDJSON 通信协议

Sidecar 使用 stdin/stdout 的 NDJSON（每行一个 JSON）通信：

```
Frontend → stdin:  {"type":"ping"}\n
Frontend → stdin:  {"type":"analyze","filePath":"/path/to/file.mp3"}\n

Sidecar → stdout:  {"type":"ready"}\n
Sidecar → stdout:  {"type":"pong","version":"0.1.0"}\n
Sidecar → stdout:  {"type":"progress","stage":"bpm","percent":30}\n
Sidecar → stdout:  {"type":"result","data":{...}}\n
Sidecar → stdout:  {"type":"error","message":"..."}\n
```

支持 progress 事件流，适合长时间运行的分析任务。

## Zustand Store 模式

按领域分离为独立 store：

| Store | 职责 |
|-------|------|
| `useAppStore` | 视图状态（当前视图、sidecar 状态） |
| `useFileStore` | 文件列表、当前选择 |
| `useAnalysisStore` | 分析结果 map、进度 |

添加新领域时创建新 store，不要将所有状态放在一个 store 里。

## Tailwind v4 注意事项

本项目使用 **Tailwind CSS v4**，与 v3 有显著区别：

- 入口: `@import "tailwindcss"`（不是 `@tailwind base/components/utilities`）
- 无 `tailwind.config.js` / `tailwind.config.ts`
- Vite 插件: `@tailwindcss/vite`（不是 `tailwindcss` PostCSS 插件）
- 自定义工具类用 `@layer utilities { ... }` 定义在 CSS 中

## 新增功能 Checklist

```
□ 组件放在 src/components/
□ 遵循设计规范（见 docs/design-system.md）
□ 状态放在对应的 Zustand store
□ 如需新领域状态，创建新 store 文件
□ 如需 Tauri API，确认 capabilities/default.json 已声明权限
□ 如需新 sidecar 命令，更新 Python 脚本的 HANDLERS dict
□ 如需新插件，三处配置：Cargo.toml + main.rs + capabilities
```
