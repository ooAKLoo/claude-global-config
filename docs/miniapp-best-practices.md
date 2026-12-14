# 微信小程序最佳实践（界面层）

写或改小程序页面（WXML / WXSS / 组件 / 弹层）前，先过一遍「速查清单」。项目自己的规则（素材白名单、旧 WebView 兼容、bottom-sheet、back-guard）写在各仓库的 AGENTS.md，这里只收跨项目都会碰到的坑。

维护规则见全局 `CLAUDE.md`「平台实践沉淀」。

## 速查清单

1. 元素有带 `both` / `forwards` 填充的进场动画时，不能再靠改 class 里的 `opacity` 把它藏起来；收起也用一段动画（或先把 animation 换掉）。（§动画）
2. 输入框 `adjust-position="{{false}}"` 自己托起面板时，除了 `bindkeyboardheightchange`，还要在 `bindblur` / `bindconfirm` 里把键盘高度清零。（§键盘）
3. lottie-web（含小程序 canvas 适配）用 `playSegments` 分段播时，结尾帧取 JSON 的 `op`，不要取 `totalFrames`；`autoplay: false` 时加载好要先 `goToAndStop(0, true)`，否则停帧图撤掉后是空画布。（§动画）
4. 小图标（箭头、勾、叉）不要用竖线 + 旋转方框的 CSS 拼接，用一张 SVG（data URI 背景）画，按状态换颜色版本。（§图标）

## 动画

### 进场动画的填充会盖过普通样式
- **做法**：提示文字用 `animation: fade-in … both` 进场，之后要隐藏时不要只加 `.x--off { opacity: 0 }`；改成 `.x--off { animation: fade-out 240ms ease both }`，或在隐藏态里先 `animation: none`。
- **原因**：CSS 层叠里动画的值优先于普通声明，`both`/`forwards` 让动画结束后一直保持最后一帧的 `opacity: 1`，class 上的 `opacity: 0` 不生效。界面表现是该消失的东西一直在，和换上来的内容叠在一起。
- **出处**：Lula 家人页拆包装提示与页码重叠，4ad8ced47（2026-12-12）。

### lottie-web 分段播放：totalFrames 会变成当前段的长度
- **做法**：一份 JSON 里放“等待段 + 播放段”时，播放段写 `playSegments([from, json.op], true)`，帧号从 JSON（`animationData.op` 或自己存的常量）取；`autoplay: false` 的播放器在 `DOMLoaded` 里先 `goToAndStop(0, true)` 画出第一帧再撤停帧图。
- **原因**：`playSegments` 之后 `totalFrames` 只剩上一段的帧数，拿它当结尾等于播一个空段，画面停在原地，然后 `complete` 照样触发。`autoplay: false` 时 lottie-web 加载完不渲染任何帧。
- **数据**：拆礼物设计稿里等待段 0–90 播完后 `totalFrames` = 90，`playSegments([90, totalFrames])` 不动；改用 `op` 后正常。
- **出处**：Lula 家人页拆礼物缎带动画，1d35f317b（2026-12-12）。

## 键盘

### 键盘收起不一定再回调高度 0
- **做法**：`adjust-position="{{false}}"` 的输入框把键盘高度交给底部面板做托起时，同时绑定 `bindblur`、`bindconfirm`，失焦就把高度清零。
- **原因**：真机上收起键盘后 `keyboardheightchange` 不一定再派发 `height: 0`，面板一直按键盘还在排版，正文溢出盖住底部按钮，按钮点不到。触发条件（机型 / 收起方式）**待实测**；同仓库留言面板早先也是靠失焦清零规避的。
- **出处**：Lula 孩子资料面板改完小名保存按钮点不到，4ad8ced47（2026-12-12）。

## 图标

### rpx 拼接的小箭头尖角会缺一块
- **做法**：按钮里的箭头、勾这类小图标写成一张 SVG（`stroke-linecap/linejoin: round`），作 data URI 背景放进 WXSS；不同状态（禁用灰、启用白）各放一份颜色版本，用 class 切换。
- **原因**：竖线 + `border-top/left` 旋转 45° 的方框拼出来的箭头，rpx 换算成小数像素后两段各自取整，尖角处对不齐，真机上缺一角或错开一像素。
- **出处**：Lula 绘本发送钮，ea51af3e9（2026-12-08）；12-14 对话式创作页沿用同一张 SVG。

