# Compose 与 Kotlin 最佳实践（Android / KMP）

写或改 Jetpack Compose、Compose Multiplatform 界面，或者写 KMP 共享模块前，先过一遍「速查清单」。

维护规则见全局 `CLAUDE.md`「平台实践沉淀」。每条标出来源：**实测**是在真实项目里查实过的；**对照**是从 SwiftUI 同类问题（见 `swiftui-best-practices.md`）换算过来、还没有在 Compose 上测过的，第一次实测后把标记改掉，并补上数据和出处。

## 速查清单

1. 测性能只用 release 包（R8 + Baseline Profile），debug 包里的 Compose 慢一个量级，测出来的数没有参考价值。（§诊断）
2. 先用 Layout Inspector 看重组次数，再用 Perfetto 或 Macrobenchmark 看帧耗时，找到热点再改。（§诊断）
3. 列表行只收不可变的行模型（`@Immutable data class`），不把整个 store 或 ViewModel 传进行里现查。（§重组）
4. 状态流只在值真的变化时发射；`StateFlow` 自带去重，自己写的 `MutableState` 和 `SharedFlow` 写之前先比较。（§重组）
5. 滚动驱动的派生值（是否可见、是否显示回顶按钮）用 `derivedStateOf`，不在每帧都写状态。（§重组）
6. 动画值在 `graphicsLayer {}`、`drawBehind {}`、`Modifier.offset {}` 这些 lambda 里读，只重绘不重组。（§动画）
7. 一直在动的指示器用 `rememberInfiniteTransition`，值只在绘制阶段读。（§动画）
8. `LazyColumn` 的 `items` 一律给 `key`，类型不同的行给 `contentType`。（§列表）
9. 解密、解码、JSON、写文件放到 `Dispatchers.Default` 或 `Dispatchers.IO`，主线程只接收结果。（§主线程）
10. 打开页面先显示上次缓存的结果，再在后台刷新。（§资源加载）

## 诊断

### 只在 release 包上测
- **做法**：性能结论只用 release 包（开 R8）得出，最好再装上 Baseline Profile。卡顿看 Perfetto 系统跟踪，或者 `adb shell dumpsys gfxinfo <包名> framestats`。重组次数用 Android Studio Layout Inspector 的 recomposition counts 看。
- **原因**：debug 包关掉了 Compose 运行时的优化，而且不会跑 AOT 编译，帧耗时会高出好几倍。
- **来源**：通用经验。

## 重组

### 行模型要稳定，比较要按值
- **做法**：行要显示的字段整理成 `@Immutable data class XxxRow(...)`。字段里有 `List` 时，换成 `kotlinx.collections.immutable` 的 `ImmutableList`，或者给整个类标 `@Immutable`。回调只捕获 id，调用时再去取最新数据。
- **原因**：Kotlin 2.0.20 起默认开启 strong skipping。不稳定的参数按**引用**比较，所以每次发射一个内容相同但实例不同的 `List`，所有行都会重组。参数稳定才会按 `equals` 比较，没变的行直接跳过。
- **来源**：对照 SwiftUI「列表行吃纯值模型，并按值比较」。Compose 的比较规则是通用知识。

### 高频数据源不直接驱动整页
- **做法**：页面只用数据源里的一个子集时，在 ViewModel 里写 `flow.map { 取出子集 }.distinctUntilChanged()`，页面收集这个子集。Compose 里用 `collectAsStateWithLifecycle()`。
- **原因**：上游每推一条和页面无关的更新，页面就整页重组，翻页和滚动可能被打断。
- **来源**：对照 SwiftUI「Feed 隔离」（守夜产物页翻页卡顿）。

### 滚动派生值用 `derivedStateOf`
- **做法**：`val visible by remember { derivedStateOf { listState.firstVisibleItemIndex > 0 } }`。
- **原因**：直接读 `listState.firstVisibleItemScrollOffset`，滚动时每帧都会重组。
- **来源**：通用经验；对应 SwiftUI 的 `onGeometryChange`。

## 动画

### 只在绘制阶段读动画值
- **做法**：位移写 `Modifier.offset { IntOffset(x.value.roundToInt(), 0) }`，透明度和缩放写 `Modifier.graphicsLayer { alpha = a.value }`，自绘写 `drawBehind {}`。
- **原因**：在组合阶段读动画值，每帧都会重组；在这些 lambda 里读，只会重新布局或重绘。
- **来源**：通用经验；对应 SwiftUI「常驻小动画用 Core Animation」。

### 多处同步的循环动画
- **做法**：`rememberInfiniteTransition` 的值只在 `drawBehind` 里读。要多处同步闪动时，相位按 `withFrameMillis` 的帧时间对齐到墙上时钟，不要各自从 0 开始。
- **来源**：对照守夜 iOS 九点动画。

## 列表

- `items(list, key = { it.id }, contentType = { it.kind })`：没有 `key` 时，插入和删除会让后面的行全部重组，行内状态也会串到别的行上。
- 列表里的长文本先截断，再交给 `Text(maxLines = …)`。`maxLines` 只限制显示，排版仍然要量完整段文本。（对照 SwiftUI）
- 竖滚列表里的横滑手势用 `detectHorizontalDragGestures`，或者在 `awaitPointerEventScope` 里按方向裁决：竖向不消费事件，交给列表滚动。（对照 SwiftUI）

## 主线程

- 解密、解码、大 JSON、写文件都用 `withContext(Dispatchers.Default / IO)`。图片解码时按显示尺寸设 `inSampleSize`，或者交给 Coil 的 `size()`。
- 和系统服务的同步交互（通知、前台服务更新）：内容不变不调用，频繁更新要合并节流。（对照 SwiftUI「ActivityKit」）

## 资源加载

- 打开页面先显示上次缓存的列表，后台刷新后再替换。（对照守夜 iOS `ea9f083`）

## KMP 共享模块

- 共享模块只放纯模型、协议和业务逻辑，平台 UI 各写各的（Compose 写 Android，SwiftUI 写 iOS），除非项目已经选了 Compose Multiplatform。
- 跨语言的模型要有一份真源，再用同一组样例数据验证各端编解码结果一致，不靠人工对照字段。（守夜 `RemoteKit` 与 Kotlin 镜像 + 跨语言样例）
- 共享模块对 iOS 暴露 `Flow` 和 `suspend` 时，用 SKIE 或 KMP-NativeCoroutines 包一层，不让 Swift 端手写回调桥。（通用经验，待项目实测）
