# Web 前端最佳实践（含 iOS WKWebView / Safari）

## 速查清单

- `<dialog>.showModal()` 打开底部面板：给 dialog 加 `tabindex="-1"`，打开后 `dialog.focus({preventScroll:true})`，并给 dialog 写 `outline:none`。

- 视频叠在图片上播放（Live 照片、封面动效）：下层图片一直留着，等 `requestVideoFrameCallback` 确认首帧已画出再淡入视频。（§媒体）
- `AnimatePresence` 的退场元素不会再按新 state 重绘：要立刻停下或藏起来的媒体直接改 DOM。（§动画）
- `AnimatePresence` 里按 key 切换、新旧两份同时挂着的元素不用共用对象 ref：用只清自己的回调 ref，否则翻页后 ref 变成 null，缩放、播放等全部静默失效。（§动画）
- 测 WKWebView 的触控板捏合：用 `CGEvent` 合成 magnify 事件，直接交给 `webView.magnify(with:)`。（§测试）
- 排查「模糊」先看源分辨率和放大倍数：WebKit 里 CSS transform 容器中的 `<video>` / `<img>` 是按设备像素画的，不用绕开 transform。（§媒体）
- `document.startViewTransition` 的更新回调里不要等 `requestAnimationFrame`：判断新页面画好用 MutationObserver 加 setTimeout，并设上限。（§动画）
- 平台注入的默认样式要排在页面样式（含 Tailwind 的层）之后生效：放进 `@layer` 并把 `<style>` `prepend` 到 `<head>` 最前面。（§动画）
- Playwright WebKit 的 `page.route` 拦不到同步 XHR：要测同步请求就起一个本机 HTTP 服务。（§测试）
- 模态面板里的输入框按 Esc 只想取消输入：在 keydown 里 `preventDefault()`，WebKit 就不会顺带关掉面板。（§弹层与焦点）
- 第一下点击会重绘被点元素时，WebKit 不发 `dblclick`：双击改看 `click` 的 `event.detail === 2`。（§指针与拖拽）
- Playwright WebKit 的 `locator.dragTo` 能走完 HTML5 拖放（dragstart / dragover / drop），拖图进文件夹这类交互可直接测。（§测试）

## 弹层与焦点

### showModal 后焦点落在面板本身，不落在关闭按钮

- **做法**：`<dialog tabindex="-1">`，`showModal()` 之后立刻 `dialog.focus({preventScroll: true})`，dialog 自身 `outline: none`。焦点仍然被困在模态框里，读屏和 Esc 不受影响。
- **原因**：`showModal()` 默认把焦点交给第一个可聚焦元素，通常是右上角的关闭按钮。如果之前的焦点在搜索框等一直显示焦点的元素上，WebKit 会把 `:focus-visible` 状态带到这个按钮上，即使用户是用手指点开的，页面里 `button:focus-visible { outline: … }` 也会在 ✕ 外画出一圈方框。
- **数据**：Playwright WebKit 先 `focus("#q")` 再点开面板，修复前 `document.activeElement` 是关闭按钮、描边可见（断言失败）；修复后焦点在 dialog 上，按钮 `outline-style: none`。
- **出处**：oVita 小站素材库，2c5d703fc（2026-12-12），验收脚本 `tools/sites/library-filters.browser.mjs`。

### 模态面板里的输入框按 Esc：preventDefault 才不会把面板一起关掉

- **做法**：`<dialog>` 里的输入框自己处理 Esc（清空、取消新建、退出改名）时，在 `keydown` 里先 `event.preventDefault()`，再做自己的事；需要关面板时再显式 `dialog.close()` 或走 history。
- **原因**：WebKit 把 Esc 同时当成输入框的按键和模态框的取消，不阻止默认行为就会触发 dialog 的 `cancel`，面板连同正在输入的内容一起被关掉。
- **数据**：在 Playwright WebKit 小测试页上复现过：不调 `preventDefault()` 时按 Esc，面板随之关闭；调用后面板保持打开。素材库验收里新建文件夹按 Esc 的用例覆盖这条。
- **出处**：oVita 小站素材库（新建文件夹、标签输入），ffd2eeffa（2026-12-13），`tools/sites/library-organize.browser.mjs`。

## 指针与拖拽

### 第一下点击重绘了元素时，WebKit 不发 dblclick

- **做法**：同一个元素既要单击（选中、换高亮）又要双击（改名、打开）时，不监听 `dblclick`，在 `click` 里看 `event.detail === 2`。
- **原因**：单击处理常会重新渲染这一行（换选中态、重建按钮）。WebKit 要求两次点击落在同一个元素上才合成 `dblclick`，第一下之后元素已被替换，`dblclick` 就不发了；`click` 的 `detail` 计数不受影响。
- **数据**：在 Playwright WebKit 小测试页上复现过：单击时重建按钮后再双击，`dblclick` 不触发；改看 `click` 的 `detail` 后，侧栏双击改名的验收用例通过。
- **出处**：oVita 小站素材库侧栏文件夹双击改名，ffd2eeffa（2026-12-13）。

## 媒体

### 视频叠在图片上播放：下层别藏，首帧画出来再淡入

- **做法**：静态图一直留在视频下面；视频透明度先为 0，`seek` 到位 → `play()` → 等 `requestVideoFrameCallback` 回调（没有这个接口时看 `currentTime` 开始走动）之后再用过渡把透明度提到 1；播完或提前结束时淡出，淡出结束再 `pause()`。带声音的 `play()` 被拒绝时退回静音再播一次。
- **原因**：开始播放时把图片隐藏、视频首帧还没到，中间这段就是黑的；`playing` 事件也早于首帧真正交给合成器。
- **数据**：WebKit（设备像素比 2）里旧写法从点击到首帧约 250 ms 全黑，画面平均亮度 9.3/255；改后全程亮度 125–136，没有黑帧。
- **出处**：oVita Desktop `8764f0225`（`src/features/livePhoto/useLivePlayback.ts`），2026-12-13。

### 「不清晰」先量源分辨率和放大倍数

- **做法**：先用 `ffprobe` 看源文件分辨率、码率，对照元素的 `videoWidth/videoHeight` 和当前缩放倍数；再截图比较梯度能量（和「按设备像素缩放的参考图」「按 1 倍栅格化再放大的参考图」各比一次）。确认是源分辨率上限后，能做的是：播原件、别在放大状态下开始播、下面常驻最清晰的静态图。
- **原因**：WebKit 里放在 CSS transform（缩放平移容器）里的 `<video>` 和 `<img>` 是按设备像素栅格化的，不会先按 1 倍画再放大，所以模糊通常不是 transform 造成的。
- **数据**：设备像素比 2 下，变换容器里的视频梯度能量 12.16，按设备像素的参考 13.53，按 1 倍栅格化的参考 8.14；真正的差距来自源：Live 视频 1728×1296 对静态图 4096×3072（线性 42%），以及旧实现允许在 2.72 倍放大下播放。
- **出处**：oVita Desktop `8764f0225`，2026-12-13。

## 动画

### View Transition 更新回调里 rAF 不会跑

- **做法**：`document.startViewTransition(async () => { 换页; await 等新页面画好; })` 里判断「新页面画好」用 MutationObserver：DOM 停止变化约 30–60 ms 就算好，另设 300 ms 上限；只用 setTimeout / MessageChannel 计时。
- **原因**：拍下旧画面后到更新回调结束前，文档的渲染被挂起，`requestAnimationFrame` 回调和 ResizeObserver 都不会执行。在回调里等 rAF 会一直挂到浏览器自己的超时，转场被跳过，页面卡住一两秒。
- **数据**：Playwright WebKit（Safari 26.6 内核）在更新回调里 `Promise.race([rAF, 1500 ms 计时器])`，结果是计时器先到（1630 ms），rAF 始终没来。
- **出处**：oVita 小站 SDK `contracts/sites/motion.js`（`8f9190ec2`），探针见 2026-12-13 会话。

### 平台注入的默认样式放最低优先级的层，并插在 head 最前面

- **做法**：替页面兜底的样式（点按反馈、去点击灰框之类）写在 `@layer xxx-base { … }` 里，`<style>` 用 `document.head.prepend()` 插入，不要 `append`。
- **原因**：层的先后由它在样式表里第一次出现的顺序决定，越早出现优先级越低。页面用 Tailwind v4 时它自己的 base / components / utilities 也是层；如果平台的层出现在它们后面，平台的默认值反而会盖过页面的工具类。页面里不在层里的样式永远比层里的优先。
- **出处**：oVita 小站 SDK `contracts/sites/motion.js`（`8f9190ec2`），回归 `tools/sites/motion.browser.mjs`「默认层优先级低于页面样式」，2026-12-13。

### AnimatePresence 的退场元素保留旧 props，要立即生效的改动直接改 DOM

- **做法**：翻页、关闭时需要「马上停下 / 藏起来」的媒体元素，在事件里直接 `el.pause()`、`el.style.opacity = "0"`（并关掉过渡）。多页共用的 ref 见下一条。
- **原因**：motion 的 `AnimatePresence` 让退场元素带着卸载那一刻的 props 继续渲染到动画结束，之后的 state 变化不会再传给它。
- **数据**：改之前翻页后 60 ms 退场页上的视频透明度仍是 1；改之后是 0。
- **出处**：oVita Desktop `8764f0225`（`PhotoViewer.tsx`），2026-12-13。

### 新旧两份同时挂着的元素不能共用对象 ref：旧的卸载会把 ref 清成 null

- **做法**：`AnimatePresence`（`popLayout` 或默认模式）里按 key 切换的页面，页内元素或组件实例（`<video>`、缩放库的实例等）要让外层拿到当前这份时，不写 `ref={xxxRef}`，改用带清理函数的稳定回调 ref（React 19）：挂上时 `ref.current = instance`，清理时只在 `ref.current === instance` 才置空。多处用就收成一个 hook（oVita Desktop `src/lib/currentInstanceRef.ts` 的 `useCurrentInstanceRef`）。`mode="wait"` 是旧的先卸、新的后挂，不受影响；同一个 key 在退场途中又出现时会复用原来那份，也不受影响。
- **原因**：新页先挂上，ref 指向新实例；旧页退场动画结束才卸载，React 卸载对象 ref 时不管它现在指向谁，直接写 null。之后所有 `ref.current?.xxx()` 都静默跳过：直接点开的第一张一切正常，翻过一页就失效，很像手势本身有问题。
- **数据**：oVita 大图在 WKWebView 里合成捏合（每步 ×1.1，共 5 步）：不翻页缩到 1.61 倍；按 → 翻一页后同样的捏合停在 1 倍，`+` 键和工具栏缩放也没反应。改成回调 ref 后，翻页（含 → → ←）后都能缩到 1.61 倍，锚点位置与公式一致。同一页的普通视频 ref 也有这个问题（翻页后空格不能播放 / 暂停），一并改了。
- **出处**：oVita Desktop `709d0e37d`（`PhotoViewer.tsx`、`src/lib/currentInstanceRef.ts`），2026-12-14。

## 测试

### Playwright WebKit 拦不到同步 XHR

- **做法**：页面里有同步 XHR（`xhr.open(method, url, false)`）要测时，用 Node 的 `http.createServer` 起一个本机服务提供页面和接口，不要用 `page.route`。带 CSP 沙箱的页面，`connect-src` 里要写上这个服务的来源。
- **原因**：WebKit 的同步请求不经过 Playwright 的请求拦截，直接发往真实网络。用假域名时得到「TLS 错误」或「访问控制检查」失败，看起来像 CORS 配错。
- **数据**：同一页面里，异步 `fetch` 被 `page.route` 正常接住（200）；同步 XHR 打到真实的 `site.invalid`，报 TLS 错误，抛 NetworkError。改用本机 HTTP 服务后，带 `sandbox allow-scripts` 的 CSP 页面（`self.origin === "null"`）同步 XHR 正常返回。
- **出处**：oVita 小站 SDK `tools/sites/persist.browser.mjs`（`78293d75a` 起），2026-12-13。

### WKWebView 的触控板捏合可以合成出来测

- **做法**：Swift 小程序里开 `NSWindow` + `WKWebView` 加载页面（本机 Vite 起的真实组件），用 `CGEvent(source: nil)` 造手势事件：`type = 29`，字段 110 = 8（放大缩小），113 = 这一步的增量（0.1 即 ×1.1），132 = 阶段（1 开始 / 2 变化 / 4 结束），51、91、92 填窗口号；`NSEvent(cgEvent:)` 转出来就是 `.magnify`，直接 `webView.magnify(with:)`，不需要辅助功能权限，也不动真实光标。合成事件的 `locationInWindow` 固定在窗口左上角外一点（约 `(-1, 窗口高 + 1)`），要指定页面上的捏合点，就挪 WebView 的 frame，让这一点落到想要的页面坐标上。读 `.react-transform-component` 的 computed transform 判断缩放结果。
- **原因**：WebKit 把触控板捏合以 `gesturestart / gesturechange / gestureend` 事件交给页面（`allowsMagnification` 为 false 时也会发，Tauri / wry 默认就是 false），`clientX/Y` 是指针位置；Playwright 和 Chromium 都发不出这类事件。
- **数据**：探针页收到 `gesturestart scale=1` → 5 次 `gesturechange` 到 1.611 → `gestureend`，坐标与指定点一致；oVita 大图捏合回归就是用这个方法复现、验收的。
- **出处**：oVita Desktop 大图捏合 `709d0e37d`，2026-12-14。

### Playwright WebKit 的 dragTo 能测 HTML5 拖放

- **做法**：拖图进文件夹、拖到标签上这类 HTML5 拖放，直接用 `locator.dragTo(target)` 测，并断言 drop 之后的写入与界面变化。
- **原因**：WebKit 下 `dragTo` 会派发完整的 dragstart / dragover / drop 序列，`dataTransfer` 能在 drop 里读到 dragstart 写入的数据，不必自己拼事件。
- **数据**：素材库验收里把图拖到侧栏文件夹，桩数据桥收到 `albums.add {id, photo_ids}`，提示「已放进「客户」」；拖到标签上收到 `tags.add`。两条都在 WebKit 下通过。
- **出处**：oVita `tools/sites/library-organize.browser.mjs`，ffd2eeffa（2026-12-13）。
