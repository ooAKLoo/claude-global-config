# SwiftUI 最佳实践（iOS / iPadOS / macOS）

写或改 SwiftUI 界面前先过一遍「速查清单」；动到列表、常驻页面、动画、手势、网络图片时再读对应小节。每条都来自真实项目里查实的问题，附出处与数据。

维护规则见全局 `CLAUDE.md`「平台实践沉淀」。本文件只收**可跨项目复用、非显然、查实过根因**的做法；项目专属的命令和路径只作为出处举例。

## 速查清单

1. 卡顿先测后改：跑基准拿基线，`sample` 抓主线程调用栈，看到热点再动手。（§诊断）
2. 列表行只吃纯值模型并实现 `Equatable`，不把整个 store 传进行里现查。（§视图失效）
3. 页面数据在 `body` 顶部一遍算完，下面各处只读这一份。（§视图失效）
4. 订阅高频 store 的页面用「Feed 隔离」：页面要的子集变了才写进 `@State`。（§视图失效）
5. `@Observable` 属性只在值真的变化时才写；写同样的值也会通知。（§视图失效）
6. 一直在动的小动画（运行指示、呼吸灯）交给 Core Animation 图层，不用 `TimelineView` + `Canvas` 逐帧重画。（§动画与时间）
7. `TimelineView(.periodic(from:by:))` 的起点用固定的 `@State`，不写 `.now`。（§动画与时间）
8. 可能很长的列表用 `LazyVStack`；只有几行且频繁更新的用普通 `VStack`。（§列表）
9. 监听几何只要离散结果时用 `onGeometryChange(for:)` 映射成 `Bool` 等小值，不用 `GeometryReader` + `onChange` 每帧回调。（§列表）
10. 竖滚列表里的横滑手势用 UIKit 平移识别器按方向裁决，竖向直接让给滚动。（§手势）
11. 解密、解码、大 JSON、写文件、同步 XPC 一律离开主线程。（§主线程）
12. ActivityKit 等系统同步接口：内容没变不调、合并节流、失败退避。（§主线程）
13. 本地化取词别在热路径上走「`LocalizedStringResource` 设 `locale` 再 `String(localized:)`」。（§文案）
14. 长文本先截断再交给 `Text` 排版。（§列表）
15. 网络图片按显示尺寸要缩图，全局限流、分优先级、按校验值缓存。（§资源加载）
16. 打开页面先显示上次缓存的结果，再在后台刷新。（§资源加载）

## 诊断

### 先拿基线和调用栈，不要猜
- **做法**：给关键交互（首页滚动、翻页、推送更新时的整页刷新）写默认跳过的基准测试，用环境变量开启，在 Release 配置下跑（`ENABLE_TESTABILITY=YES`）。卡顿时让基准循环推送更新，同时 `sample <pid> 5` 抓调用栈，按 App 自己的帧聚合，看哪个 `body` 或函数最热。改完再跑一遍，对比前后数字。
- **原因**：靠读代码猜，常常改了不热的地方。下面「文案」「TimelineView」「写同样的值」三条，都是只有看调用栈才会发现的问题。
- **出处**：守夜 iOS `5a0e599`（2026-12-11 产物页翻页卡顿）。`iOS/Tests/*BenchmarkTests.swift`，开关 `TEST_RUNNER_TICK_BENCH=1`，采样开关 `TEST_RUNNER_TICK_BENCH_SAMPLE=1`。

## 视图失效与重算

### 列表行吃纯值模型，并按值比较
- **做法**：把行需要显示的字段整理成 `struct XxxRowModel: Equatable`（只放要显示的值，比如截好的文本和格式化好的时间）。行视图实现 `Equatable` 并加 `.equatable()`。卡片视图也一样：比较它收到的行数组和几个标志位。
- **原因**：行里持有 store、在 `body` 里现查时，store 任何变化都会让所有行重算。按值比较后，只有真变了的行才重算。
- **Swift 6 写法**：
  ```swift
  nonisolated static func == (a: Self, b: Self) -> Bool {
      MainActor.assumeIsolated { a.store === b.store && a.row == b.row && a.closed == b.closed }
  }
  ```
  引用类型用 `===`。**闭包不参与比较**，所以闭包只捕获稳定的 id，调用时再去 store 取最新值，不能捕获会变的值。
- **出处**：守夜 iOS `5741663`（`TaskRowModel`、`FoldCard`、`EndedRow`）。

### 页面数据一遍算完
- **做法**：在 `body` 顶部写 `let home = store.homeLists()`，一次算出各段列表、计数、筛选项，下面只读 `home.xxx`。`.animation(value:)` 也绑在这份结果上。
- **原因**：`body` 里多处调用 store 的计算属性，每次都会重新筛选和排序。这样还会让同一帧里各处的数据不一致。
- **出处**：守夜 iOS `5741663`。

### Feed 隔离：高频 store 不直接驱动整页
- **做法**：页面只显示 store 里的一个子集，而 store 更新很频繁（比如运行中的会话每秒推步骤）时，用一个隐藏的子视图专门观察 store，算出页面要的子集并比较，**真变了**才写进页面的 `@State`：
  ```swift
  @State private var groups: [Group]          // init 里用 store 初值填好
  .background { GroupsFeed(store: store) { if $0 != groups { groups = $0 } } }

  private struct GroupsFeed: View {
      var store: AppStore; var update: ([Group]) -> Void
      var body: some View {
          Color.clear.onChange(of: Grouping.groups(store.items), initial: true) { _, new in update(new) }
      }
  }
  ```
- **原因**：Observation 按属性追踪，页面读了 store 的某个属性，这个属性一变整页就重算，哪怕变的部分和页面无关。重算时 `TabView` 或分页滚动可能被打断，表现为翻页卡顿。Feed 只让这个空视图重算，页面不动。
- **出处**：守夜 iOS `5a0e599` 产物页和查看页（`ArtifactGroupsFeed`、`ViewerLookupFeed`）。

### `@Observable` 只在值真的变化时写
- **做法**：会被每条事件调用的 setter 先比较再写：`if connection != .online { connection = .online }`。
- **原因**：`@Observable` 不会去掉重复写入，写同样的值也会通知所有读这个属性的视图。
- **出处**：守夜 iOS `5a0e599`（`markOnline()`），调用栈采样时发现。

## 动画与时间

### 常驻小动画用 Core Animation
- **做法**：列表里每行都在动的指示器，用 `UIViewRepresentable` 包一个 `UIView`，在子图层上挂循环的 `CAKeyframeAnimation`。要多处同步闪动时，用 `beginTime` 按墙上时钟对齐相位。回到前台（`willEnterForeground`）时重新挂动画。关闭隐式动画：`layer.actions = ["opacity": NSNull(), ...]`。尊重 `accessibilityReduceMotion`。
- **原因**：`TimelineView(.animation)` + `Canvas` 每帧在主线程重画，行越多越贵，滚动时还和列表抢帧。Core Animation 在渲染服务里跑，主线程不参与。
- **数据**：12 个在跑行静置时 CPU 从约 8% 降到约 0。
- **出处**：守夜 iOS `5741663`（`NineDotsUIView`）。

### `TimelineView` 起点固定
- **做法**：`@State private var tickStart = Date()`，然后写 `TimelineView(.periodic(from: tickStart, by: 15))`。
- **原因**：写 `.now` 的话，外层每次刷新都会生成新的时间表，`ctx.date` 跟着变，按值比较的子视图永远不相等，整屏的「多久以前」都要重算。
- **出处**：守夜 iOS `5a0e599`（产物页），调用栈采样时发现。

## 列表

### 惰性栈要看行数
- **做法**：可能攒到几十上百行的段落用 `LazyVStack`；通常只有几行、又频繁更新的段落用普通 `VStack`。
- **数据**：行数少时 `LazyVStack` 每次更新多约 1 ms 开销。
- **出处**：守夜 iOS `5741663`（「已结束」用惰性栈，「在跑」用普通栈）。

### 几何监听用 `onGeometryChange`
- **做法**：`content.onGeometryChange(for: Bool.self) { g in 算出是否可见 } action: { visible in ... }`，只在结果翻转时回调。
- **原因**：`GeometryReader` + `onChange(of: frame)` 滚动时每帧都触发闭包，还常在闭包里写状态，又引起重算。
- **出处**：守夜 iOS `5741663`（`NeedVisibility`）。

### 长文本先截断
- **做法**：列表里的摘要先按字数截断（例如 160 字），再交给 `Text`，并配合 `lineLimit`。
- **原因**：`lineLimit` 只限制显示，排版仍然要量完整段文本。
- **出处**：守夜 iOS `5741663`。

## 手势

### 竖滚列表里的横滑用 UIKit 平移识别器
- **做法**：iOS 18 起用 `UIGestureRecognizerRepresentable` 包一个 `UIPanGestureRecognizer`，在 `gestureRecognizerShouldBegin` 里按速度方向裁决：竖向直接失败，把触摸交给 `ScrollView`；横向才接管。iOS 17 退回 SwiftUI 的 `simultaneousGesture`。
- **原因**：SwiftUI 的 `DragGesture` 和列表滚动同时识别，竖滑时行会跟着抖动，滚动也会被拖慢。
- **出处**：守夜 iOS `e37a342`（`SwipeToClear` / `HorizontalPan`）。

## 主线程

### 重活离开主线程
- **做法**：解密、解码、大 JSON 解析、写分享用的临时文件，都放进 `Task.detached` 或 `nonisolated` 函数里做。主线程只接收结果。
- **出处**：守夜 iOS `e37a342`（中转和直连的解密与解码）、2026-12-11 分享文件写盘。

### ActivityKit 这类同步 XPC：不变不调、合并、退避
- **做法**：先在内存里算出目标内容，和上次交给系统的比较（忽略时间戳），没变就不调用；变了也合并成约 0.8 秒一次。`Activity.activities` 和 `request` 放到主线程以外。当前活动用 `activityUpdates` 维护，不每次去问系统。申请失败后按 30 秒、2 分钟、10 分钟、30 分钟退避。
- **原因**：ActivityKit 的查询和申请都是同步 XPC，被系统限流时能把调用线程卡住好几秒。
- **出处**：守夜 iOS `e37a342`（`LiveActivityController`）。

## 文案

### 热路径上的本地化取词
- **做法**：App 内切换界面语言时，先缓存对应 `.lproj` 的 `Bundle`，取词写 `String(localized: resource.defaultValue, table: resource.table, bundle: lprojBundle, locale: locale)`，并用测试核对结果和旧写法逐字相同。
- **原因**：给 `LocalizedStringResource` 设 `locale` 再调用 `String(localized:)`，每次都会从磁盘重读文案表，一次几十到上百微秒。列表刷新时主线程连续调用几百次就会掉帧。
- **出处**：守夜 `5a0e599`（`RemoteKit/Localization.swift` 与 `UITextLookupTests`），调用栈采样时发现。

## 资源加载

### 网络图片
- **做法**：图片请求带上显示尺寸，让服务端按 fit 缩图。拿到数据后在后台解码，并缩到用途需要的像素（例如缩略图 720、全屏 2048）。子资源全局限流，可见的优先；失败重试；按内容校验值缓存。
- **原因**：大图在主线程上第一次绘制时才解码，滚动中会卡住一帧到几帧。
- **出处**：守夜 iOS `e37a342`（`ArtifactLoader`）。

### 先显示缓存，再刷新
- **做法**：上次的列表结果存到本地，打开页面时立刻显示，后台再刷新并替换。
- **出处**：守夜 iOS `ea9f083`（发起页仓库列表）。

## 常见坑

- 同一个视图上挂两个 `.sheet`，后挂的可能弹不出来。第二个挂到 `.background { Color.clear.sheet(...) }` 上。（守夜 iOS 查看页）
- 自绘 `Shape` 和动效的关键帧（包括弹簧过冲的那一帧），先用 `ImageRenderer` 按放大尺寸和 3x 实际尺寸离屏渲染出来，自己看过再装真机。只看代码会漏掉旋转方向写反、部件互相穿插这类问题。（守夜 iOS 左滑清除，2026-12-07）
