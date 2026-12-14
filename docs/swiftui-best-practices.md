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
17. 原生按钮叠在 `WKWebView` 上、又要用 CSS 变量告诉页面让位时，`scrollView.contentInsetAdjustmentBehavior = .never`，变量直接等于「安全区 + 按钮条高度」。（§网页视图）
18. 状态栏文字要跟网页内容的明暗走时，在全屏容器上用 `.preferredColorScheme`，同时把 `WKWebView.overrideUserInterfaceStyle` 钉回系统外观。（§网页视图）
19. 全屏 `fullScreenCover` 里的 `onDisappear` 不做释放、断桥，放到 `dismantleUIView`。（§网页视图）
20. 按内容定高的弹层根视图忽略底部安全区、自己给底边距，高度在 `ignoresSafeArea` 里面量。（§常见坑）
21. 大图里「下拉关闭」的平移手势要给 UIScrollView 的捏合让位：两者可同时识别，捏合一开始就取消下拉。（§手势）
22. 模拟器录屏（`simctl io recordVideo`）只在画面变化时出帧，判断黑屏、卡顿、延迟要用截图或 App 内逐帧记录交叉核对。（§诊断）
23. XCUITest 的 `pinch` 要打在照片的缩放视图上，不要打在窗口上。（§诊断）
24. 模拟器解不了相机的 HDR 10 位 HEIC（大图全黑），验收大图用 SDR 照片或上真机。（§诊断）
25. SwiftUI 网格当「从格子放大」的来源：格子用 `onGeometryChange` 把窗口位置报进一个不发布的字典，只有「正在看哪一格」才发布。（§动画与时间）
26. 网页容器打开时第一帧就用页面的底色：按下入口时从本地 HTML 的 `<head>` 读 `theme-color`（没有就看是否只声明一种 `color-scheme`），WebView 设透明。（§网页视图）
27. 在隔离的 `WKContentWorld` 里判断「页面画出内容」不要只靠 `PerformanceObserver`：按帧查 `performance.getEntriesByName('first-contentful-paint')`。（§网页视图）
28. `dismantleUIView` 里不要同步写 `@Published`：不带转场撤掉弹层时会撞上 SwiftUI 的独占访问检查直接崩溃，界面状态放到下一轮再清。（§常见坑）
29. 屏幕边缘平移识别器在 `shouldBegin` 里拿到的速度可能是 (0, 0)：判方向先看速度、为 0 时看位移、都为 0 就放行。（§手势）
30. 公共卡片容器（背景 + 圆角包一段内容）自己 `.frame(maxWidth: .infinity, alignment: .leading)`，不靠里面的 `Spacer` / `Toggle` 撑宽。（§常见坑）
31. 在 `fullScreenCover` 里自己做「缩回入口」的转场：落定那一帧先把弹层内容设透明、露出入口，下一轮再撤弹层；不要指望 `disablesAnimations` 关掉系统的下滑退出。（§动画与时间）
32. 页面底色挂在竖向 `ScrollView` 上时，内容根写 `.frame(maxWidth: .infinity)`（内容可能整个没有时挂在 `ScrollView` 自己身上）；整页加载占位在 `ScrollView` 里用 `containerRelativeFrame(.vertical)` 取可见高度再居中。（§常见坑）

## 诊断

### 先拿基线和调用栈，不要猜
- **做法**：给关键交互（首页滚动、翻页、推送更新时的整页刷新）写默认跳过的基准测试，用环境变量开启，在 Release 配置下跑（`ENABLE_TESTABILITY=YES`）。卡顿时让基准循环推送更新，同时 `sample <pid> 5` 抓调用栈，按 App 自己的帧聚合，看哪个 `body` 或函数最热。改完再跑一遍，对比前后数字。
- **原因**：靠读代码猜，常常改了不热的地方。下面「文案」「TimelineView」「写同样的值」三条，都是只有看调用栈才会发现的问题。
- **出处**：守夜 iOS `5a0e599`（2026-12-11 产物页翻页卡顿）。`iOS/Tests/*BenchmarkTests.swift`，开关 `TEST_RUNNER_TICK_BENCH=1`，采样开关 `TEST_RUNNER_TICK_BENCH_SAMPLE=1`。

### 模拟器录屏不能单独当证据
- **做法**：用 `xcrun simctl io <udid> recordVideo` 抽帧看过渡时，另外在关键时刻截图（`simctl io screenshot`）或在 App 里临时打逐帧记录（位置、缩放），两边对上了再下结论。逐帧记录代码验证完删掉。
- **原因**：录屏只在画面变化时出帧。画面静止的那段在抽帧里会变成重复帧，或者一长段黑屏，看起来像卡住。
- **数据**：一次下拉关闭的录屏里有约 4 秒「黑屏」，而松手 1.5 秒后的截图已经回到上一页；录屏帧间隔约 16.7 ms，静止时没有帧。
- **出处**：oVita iOS，2026-12-13（相册大图转场实测）。

### 模拟器里相机 HDR 照片的原图是黑的
- **做法**：在模拟器里验收照片大图时挑 SDR 照片（截图、普通 JPEG）；HDR 的显示效果只在真机上判断。看到大图全黑先查控制台有没有 ImageIO 的解码报错，不要先怀疑转场或图层。
- **原因**：模拟器的 ImageIO 解 iPhone 相机的 HDR 10 位 HEIC 时报 `'BGRA' request returned planar data - not handled 'xf20'`，拿到的是空像素。缩略图组件如果优先用已缓存的原图，看过的格子也会跟着变黑。
- **数据**：关掉自定义转场、照常用系统方式打开，同一张照片同样全黑；截图类 SDR 照片正常。
- **出处**：oVita iOS，2026-12-13（相簿 / 人物 / 搜索 / 地点入口实测）。

### XCUITest 捏合打在缩放视图上
- **做法**：`pinch(withScale:velocity:)` 对着层级里承载照片的那个 scrollView 调（例如最深的、高度大于 300 的 scrollView），不要对 `app.windows` 调。
- **原因**：对窗口捏合时起始手指可能落在缩放视图外，UIScrollView 的捏合识别不会开始，测试看起来像「捏合没反应」。
- **数据**：对窗口捏合 3 次缩放都是 1.000；对缩放视图捏合 1 次就生效。
- **出处**：oVita iOS，2026-12-13。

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

### SwiftUI 网格作为转场来源：位置只记不发布
- **做法**：格子挂一个修饰符，用 `onGeometryChange(for: CGRect.self)` 把自己在窗口里的位置写进来源对象的普通字典（不是 `@Published`）；来源对象只把「大图正在看哪一格」做成 `@Published`，用来把那一格藏起来。关闭时那一格不在屏幕上，就用 `ScrollViewReader` 滚过去、等一轮布局再取位置，取不到就原地淡出。
- **原因**：位置随滚动每帧都变，发布出去会让整个网格每帧重算；而转场只在打开和关闭那一刻需要读一次。SwiftUI 滚动后新位置要到下一轮布局才上报，所以取位置必须是异步的。
- **数据**：相簿、搜索结果、地点三个 `LazyVGrid` 入口实测，翻页后关闭能飞回新的那一格，滚出屏幕的格子先滚回再飞回，录屏抽帧连续。
- **出处**：oVita iOS `311b3807a`（`PhotoViewerZoomTransition.swift` 的 `photoZoomCell` / `PhotoViewerZoomSource`），2026-12-13。

### 自绘「缩回入口」转场：撤弹层前先把内容藏掉
- **做法**：`fullScreenCover`（背景透明）里自己把内容缩回入口那一格时，动画用 `completionCriteria: .logicallyComplete`；完成回调里不带动画地把内容 `opacity` 置 0，同时露出入口那一格，然后 `DispatchQueue.main.async` 里再用 `withTransaction(disablesAnimations)` 撤掉弹层。右滑关闭等其他收尾走同一个函数。
- **原因**：`disablesAnimations` 能让弹层不带转场地出现，但撤下时系统仍按全屏弹层下滑退出。这时内容已经缩成图标大小、正盖在入口上，于是一枚图标往下滑走，看起来像图标「向下闪一下」。另外 `.removed` 要等弹簧的亚像素尾巴，落定后还要多停约 0.5 秒才收尾。
- **数据**：iPhone 17 Pro 模拟器（iOS 26.2），从置顶图标打开、关闭放映室各 3 次，录屏逐帧检查图标下方那一列。修复前每次落定约 0.36 秒后出现约 22 帧往下滑的图标，修复后 0 帧。真机上用户也看到了同样的现象。
- **出处**：oVita iOS `a8b51c59b`（`SiteViewer.finishClose`），2026-12-13。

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

### 大图下拉关闭的平移要给捏合让位
- **做法**：下拉关闭的 `UIPanGestureRecognizer` 与 UIScrollView 的 `pinchGestureRecognizer` 设为可同时识别；下拉在 `.changed` 里发现捏合已经开始，就取消这次下拉、把照片弹回原位，由捏合接手。只设 `maximumNumberOfTouches = 1` 不够：它只忽略后落下的手指，不会让已经开始的下拉失败。
- **原因**：两根手指很少同时落下，第一根先动时下拉先被认出，默认互斥会让捏合永远开始不了；照片于是按一根手指「跟手缩小」，偏向那根手指，看起来像捏合时画面跳了一下。
- **数据**：修复前捏合全程缩放 1.000、照片中心偏移 (+20, +57) pt；修复后缩放 0.80～0.667，中心漂移 0.3 pt 以内，回弹每帧上下边对称变化（-5/+5、-16/+16、-21/+22）。
- **出处**：oVita iOS `077574301`（`PagedImageView.swift`），2026-12-13。

### 边缘平移识别器判方向不能只看速度
- **做法**：`UIScreenEdgePanGestureRecognizer` 的 `gestureRecognizerShouldBegin` 里，速度不为 0 时按速度判方向；速度为 (0, 0) 时改看 `translation`；两者都为 0 就放行（从边缘起手本来就是横向的），松手时再按位移和速度决定关不关。
- **原因**：判定开始时速度可能还没算出来，只写 `velocity.x > 0` 会让手势永远开始不了，页面一点都不跟手。
- **数据**：iPhone 17 Pro 模拟器 iOS 26.2，XCUITest 合成的左边缘右滑，`shouldBegin` 日志 `velocity 0.000000 0.000000`，改后右滑关闭、没过半弹回两个用例都通过。真机手指是否同样出现待实测。
- **出处**：oVita 小站外壳 `c5ecef826`（`SiteOpenTransition.swift` 的 `SiteEdgeClose`），2026-12-13。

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

## 网页视图（WKWebView）

### 叠原生按钮时视口原点要固定
- **做法**：WebView 铺满全屏、原生按钮叠在上面、再用 CSS 变量（如按钮条底边距离）告诉页面让位时，设 `scrollView.contentInsetAdjustmentBehavior = .never`，变量 = `safeAreaInsets.top + 按钮条高度`；底部让页面自己用 `env(safe-area-inset-bottom)`。更稳的默认是不叠：原生栏占自己的高度、WebView 放在栏下面，页面完全不用让位，只有页面显式声明要全屏时才叠。
- **原因**：`.automatic` 时 WebKit 对两类页面的视口原点不同：写了 `viewport-fit=cover` 的页面视口从屏幕顶开始（`innerHeight` 只扣底部安全区），没写的从缩进下面开始。按「安全区 − adjustedContentInset」算出的变量对前者偏小 62pt，页面顶栏就被状态栏和按钮压住。
- **数据**：iPhone 17 Pro 模拟器 iOS 26.2，WebView 874pt，安全区上 62 下 34，`adjustedContentInset.top = 62`；cover 页 `innerHeight = 840`、内容顶在 0，原算法给出 46，实际需要 108。
- **出处**：oVita 小站外壳 `6d07d4002`（2026-12-11）。

### 状态栏跟网页明暗走，但不改网页自己的深浅色
- **做法**：全屏容器上 `.preferredColorScheme(底色是亮色 ? .light : .dark)`，同时 `webView.overrideUserInterfaceStyle = windowScene.traitCollection.userInterfaceStyle`，并用 `registerForTraitChanges` 跟随系统切换。
- **原因**：`.preferredColorScheme` 会传到容器里的 UIKit 视图，网页的 `prefers-color-scheme` 跟着翻转，页面配色被外壳改掉。实测从该容器弹出的 sheet 不受影响。
- **出处**：oVita 小站外壳 `6d07d4002`（2026-12-11）。

### `fullScreenCover` 打开时可能多一次 onDisappear
- **做法**：`onDisappear` 里只暂停媒体，不释放视图引用、不拆 JS 桥；断开放在 `UIViewRepresentable.dismantleUIView`。
- **原因**：打开全屏内容时 SwiftUI 可能先发一次 `onDisappear` 再 `onAppear`，WebView 并不重建；在 `onDisappear` 断开后，返回、让位变量、显隐都打不到页面。
- **数据**：模拟器夹具 4 次打开里 3 次出现；真机待实测。
- **出处**：oVita 小站外壳 `6d07d4002`（2026-12-11）。

### 打开网页容器第一帧就是页面的底色
- **做法**：WebView `isOpaque = false`，`backgroundColor` 与 `scrollView.backgroundColor` 都设 `.clear`，底下由原生容器画页面底色和启动画面。底色依次取：上次打开时页面报来的颜色 → 按下入口时从本地包入口 HTML 的 `<head>` 读的 `theme-color`（没写时只声明了 `color-scheme: dark` 或 `light` 就取对应画布色）→ 系统明暗的中性色。读 `<head>` 只读文件开头十几 KiB，按下到松手之间就读完。
- **原因**：等 WebView 开始加载、从数据流里嗅到 `<head>` 时已经晚了几百毫秒，这段时间只能用中性底，浅色系统里打开深色页面就是先白后黑。
- **数据**：iPhone 17 Pro 模拟器 iOS 26.2，深色页面首次打开逐帧亮度：改前启动画面白（253）约 470 ms 后一帧跳到 18；改后从按下的格子放大，亮度 238 → 219 → 182 → 80 → 30 → 18 在约 0.27 s 内单调变暗，之后一直是深色，没有白帧。
- **出处**：oVita 小站外壳 `8070b3ecb`、`215de7ba7`（`SitesStore.loadEntryHint`、`SitesRepository.entryHead`），2026-12-13。

### 隔离 content world 里判断首次内容绘制
- **做法**：注入到 `.defaultClient` 等隔离世界的脚本，每帧 `requestAnimationFrame` 查一次 `performance.getEntriesByName('first-contentful-paint')`，读到就停（设上限）；`PerformanceObserver` 只作补充。`load` 后的兜底只在页面里已经有文字、图片、SVG、画布或视频时才用，并且再等两帧给 FCP 记上的机会，否则会在单页应用的数据回来之前把空页露出来。
- **原因**：隔离世界里 `getEntriesByType('paint')` 读得到 FCP，`PerformanceObserver` 的回调却一直不来。
- **数据**：同一页面里页面世界与隔离世界都读到 `first-contentful-paint:419`；只用观察者时 5 次打开 `painted` 全是 false（都靠 load 兜底）；改成按帧查并加内容判断后 5 次全是 true，耗时等于淡出时刻。
- **出处**：oVita 小站外壳 `8070b3ecb`（`SiteShellScripts.paint`），2026-12-13。

### 沙箱网页共用一个不落盘的数据存储
- **做法**：所有不透明来源（CSP sandbox、不带 `allow-same-origin`）的页面共用一个 `WKWebsiteDataStore.nonPersistent()`，不要每个 WebView 新建一个。
- **原因**：每次新建存储，WebKit 要为它另起网络会话；这类页面本来就存不了 Cookie 与本地存储，共用不会互相看到东西。
- **数据**：模拟器同一次运行里第二次打开，从松手到 WebView 开始显示（didCommit）从 448 / 439 ms 降到 372 / 359 ms；冷启动后第一次打开无变化。按下时先建一个空白 WebView 预热进程只快约 30 ms，不值得多占一个网页进程，没有采用。
- **出处**：oVita 小站外壳 `8070b3ecb`，2026-12-13。

## 常见坑

- 公共卡片容器（`VStack { content }.padding().background().clipShape()`）要在容器里写 `.frame(maxWidth: .infinity, alignment: .leading)`。`VStack` 按内容定宽：平时行里有 `Spacer`、`Toggle` 把卡片撑满，看不出问题；换个身份或状态，内容只剩两行 `Text`（例如成员看不到开关，只看到「远程访问 / 已开启」）时，卡片会缩成文字那么宽，在页面中间浮着，像个按钮。修在容器上，所有调用点一起好；Compose 对应的 `Surface` 默认就写了 `fillMaxWidth()`，所以只有 iOS 出问题。（oVita 设备详情 `ec39178b5`，2026-12-13，用成员身份夹具复现）
- 竖向 `ScrollView` 的宽度跟着内容走：滚动方向（竖）上占满，横向只取内容的理想宽度。页面底色写成 `ScrollView { … }.background(页面色.ignoresSafeArea())` 时，内容里平时有卡片、`Spacer` 撑满看不出来；一旦整页只剩一个 `ProgressView`（或内容为空），`ScrollView` 连同底色缩成中间一条，两边露出导航栈默认的白底。做法：内容根写 `.frame(maxWidth: .infinity)`；内容可能整个不存在（`if let x { … }`）时把 `.frame(maxWidth: .infinity, maxHeight: .infinity)` 挂在 `ScrollView` 上、`.background` 之前。整页加载占位放在 `ScrollView` 里时，竖向拿不到确定的高度，`.frame(maxHeight: .infinity)` 不起作用、只能贴顶；用自定义 `Layout` 在 `proposal.height == nil` 时取子视图的理想高度，子视图套 `.containerRelativeFrame(.vertical)`，得到的就是滚动视图扣掉导航栏和底部安全区后的可见高度，转圈正好在可见区中心；不在滚动视图里时按给定尺寸铺满，同一个组件两处都能用。数据：修复前转圈所在的灰条实测 52 pt 宽，正好是 `ProgressView` 20 pt 加左右各 16 的内边距；修复后底色铺满、转圈落在导航栏以下可见区的正中。（oVita 设置「整理进度」与 `PageLoadingView`，2026-12-14，iPhone 17 Pro 模拟器 iOS 26 加载夹具复现）
- `UIViewRepresentable.dismantleUIView` 里不要同步写 `@Published`（例如关闭时把 `videoPlaying`、`canGoBack` 置回 false）。用 `withTransaction(disablesAnimations)` 撤掉 `fullScreenCover` 时，拆视图发生在 SwiftUI 更新视图树的过程中，这时发布会触发 Swift 独占访问检查直接崩溃（栈顶 `swift_beginAccess` ← `GraphHost.asyncTransaction` ← `ObservableObjectPublisher.send`）。拆视图时只同步停声音、断引用，界面状态 `DispatchQueue.main.async` 再清，并且只在值变了才写。（oVita 小站外壳 `8070b3ecb`，2026-12-13，模拟器稳定复现）
- 同一个视图上挂两个 `.sheet`，后挂的可能弹不出来。第二个挂到 `.background { Color.clear.sheet(...) }` 上。（守夜 iOS 查看页）
- 按内容定高的弹层（`.presentationDetents([.height(h)])`）不要用「内容高 + 安全区」直接算：iOS 26 的半高弹层是悬浮的，底边与安全区的关系和老系统不同，这样算在 iOS 26.2 上会多出约 80pt 空白。先给估计值，量出「内容要的高度 − 实际给到的高度」再校正一次，新老系统都对。（守夜 iOS「模型与思考」弹层，2026-12-11）
- iOS 26 悬浮弹层里系统照样报约 34pt 的底部安全区：内容停在安全区线上，弹层底部空出一条「底座」，高度一没校正准，内容就在这条线上被硬切。做法：弹层根视图 `.ignoresSafeArea(.container, edges: .bottom)`，底边距自己给（iOS 26 与两侧同为 12，和圆角同心；老系统 `max(30, 安全区 + 6)`）。量「实际给到的高度」的 `onGeometryChange` 要放在 `ignoresSafeArea` **里面**，放在外面量到的仍是安全区以内的高度，校正后多出整整一个安全区（iOS 26.2 实测底部空 44pt，挪进去后 11pt）；安全区本身则在外面量。（守夜 iOS「模型与思考」弹层，2026-12-12）
- 深色界面上要做「亮玻璃」（透出下面内容的高光滑块）不要用 `.ultraThinMaterial`：深色模式下它自带暗色调，看起来是一块不透明的灰胶囊、压住下面的字。改用白 0.10–0.16 填充 + 1px 白 0.3 描边 + 顶部高光，被它盖住的文字层放在它之上。（守夜 iOS 思考强度滑块，2026-12-11）
- 自绘 `Shape` 和动效的关键帧（包括弹簧过冲的那一帧），先用 `ImageRenderer` 按放大尺寸和 3x 实际尺寸离屏渲染出来，自己看过再装真机。只看代码会漏掉旋转方向写反、部件互相穿插这类问题。（守夜 iOS 左滑清除，2026-12-07）
