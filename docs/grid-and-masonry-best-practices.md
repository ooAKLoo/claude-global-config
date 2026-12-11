# Grid & Masonry (瀑布流) 布局最佳实践

当实现资源库、图片库、卡片列表等需要展示大量数据的页面时，必须遵循本文档的分层架构，避免一次性加载全量数据导致首次渲染卡顿。

---

## 核心原则

1. **永远不要一次性加载全量数据** — 首屏只加载一页（30-50条），后续按需加载
2. **固定高度优先** — 能用固定高度就不要用动态高度，浏览器 Layout 开销差距巨大
3. **虚拟化按需引入** — 不要过早优化，但架构上要留好接入口
4. **分层职责清晰** — 数据获取、布局计算、虚拟化渲染三层解耦

---

## 一、Grid 布局（等高卡片）

### 适用场景
- 卡片高度一致或可固定（书签卡片、文件卡片、笔记卡片等）
- 不需要保留内容原始宽高比

### 推荐实现

#### 布局：CSS Grid auto-fill
```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  grid-auto-rows: 280px;        /* 固定行高，关键性能点 */
  gap: 20px;
  content-visibility: auto;      /* 浏览器跳过不可见区域 Layout */
  contain-intrinsic-size: 220px 280px;  /* 配合 content-visibility 预估尺寸 */
}
```

**为什么用 CSS Grid 而非 JS 计算：**
- 浏览器原生实现，性能远优于 JS 计算位置
- `auto-fill` + `minmax()` 自动响应式，无需监听 resize 手动算列数
- 固定 `grid-auto-rows` 让浏览器跳过逐行高度计算

#### 数据加载：分页 + 滚动触底
```
┌─────────────────────────┐
│  首屏：加载第1页（50条）    │
│                          │
│  ┌──┐ ┌──┐ ┌──┐ ┌──┐    │  ← 浏览器视窗
│  └──┘ └──┘ └──┘ └──┘    │
│  ┌──┐ ┌──┐ ┌──┐ ┌──┐    │
│  └──┘ └──┘ └──┘ └──┘    │
├─────────────────────────┤
│  距底部 < 300px 时        │  ← 触发加载下一页
│  追加第2页数据到列表末尾    │
└─────────────────────────┘
```

**分页参数：**
- `PAGE_SIZE`: 30-50 条（一屏能显示的 2-3 倍）
- `TRIGGER_DISTANCE`: 300px（距底部多远触发加载）
- 加载时需防抖/节流，避免连续触发

#### 性能分级策略

| 数据量 | 策略 | 说明 |
|---|---|---|
| < 500 条 | CSS Grid + 分页 | 足够，无需额外优化 |
| 500 - 2000 条 | + `content-visibility: auto` | 一行 CSS 让浏览器跳过不可见 Layout |
| > 2000 条 | + 虚拟化（react-virtuoso VirtuosoGrid） | DOM 节点控制在可见范围内 |

---

## 二、Masonry 瀑布流布局（不等高卡片）

### 适用场景
- 内容有不同的宽高比需要保留（图片、设计稿、截图等）
- 追求视觉紧凑，减少空白

### 推荐实现

#### 布局算法：贪心最短列（Greedy Shortest Column）

这是 Pinterest、小红书等产品的标准算法：

```
输入：items[], containerWidth, gap
输出：每个 item 的 { column, top, height }

1. 根据 containerWidth 计算列数和列宽
2. 初始化每列高度数组 heights = [0, 0, ..., 0]
3. 遍历每个 item：
   a. 找到当前最矮的列 → targetColumn
   b. 根据 item 宽高比计算实际高度 = columnWidth × (原始高/原始宽)
   c. 宽高比 clamp 到 [0.3, 3.0]，防止极端尺寸
   d. 记录 item 位置：{ column: targetColumn, top: heights[targetColumn] }
   e. 更新列高：heights[targetColumn] += height + gap
```

**列数响应式策略（参考值）：**

| 容器宽度 | 列数 | 列间距 |
|---|---|---|
| ≤ 400px | 2 列 | 8px |
| ≤ 600px | 3 列 | 10px |
| ≤ 900px | 4 列 | 12px |
| ≤ 1200px | 5 列 | 14px |
| > 1200px | 6 列 | 14px |

#### 虚拟化：列级视口过滤（Column-Level Viewport Filtering）

**为什么不能用行级虚拟化（react-window 等）：**
- 瀑布流每列高度不同，不存在整齐的"行"
- 行级虚拟化需要知道每行高度，对不等高 masonry 不适用

**列级虚拟化原理：**
```
┌─ Column 0 ─┬─ Column 1 ─┬─ Column 2 ─┐
│  [padding]  │  [padding]  │  [padding]  │  ← CSS padding 占位，无 DOM
│             │             │             │
├─────────────┼─────────────┼─────────────┤  ← viewport - overscan
│  ┌───────┐  │  ┌───────┐  │  ┌───────┐  │
│  │ item  │  │  │ item  │  │  │ item  │  │  ← 实际渲染 DOM
│  └───────┘  │  └───────┘  │  └───────┘  │
│  ┌───────┐  │  ┌───────┐  │  ┌───────┐  │
│  │ item  │  │  │ item  │  │  │ item  │  │
│  └───────┘  │  └───────┘  │  └───────┘  │
├─────────────┼─────────────┼─────────────┤  ← viewport + overscan
│             │             │             │
│  [padding]  │  [padding]  │  [padding]  │  ← CSS padding 占位，无 DOM
└─────────────┴─────────────┴─────────────┘
```

**关键参数：**
- `OVERSCAN`: 600-1000px（视口上下各预渲染的缓冲区）
- 每列独立过滤：`item.top + item.height >= windowTop && item.top <= windowBottom`
- 不可见区域用 `paddingTop` / `paddingBottom` 占位，保持滚动条正确

**触底加载阈值应更大：**
- Grid: 300px 够用（固定高度，加载后布局无抖动）
- Masonry: 建议 1500-2000px（不等高布局计算需要时间，提前加载避免白屏）

---

## 三、通用数据加载层

不管 Grid 还是 Masonry，数据加载逻辑应该一致：

### 分页加载模式
```
┌──────────────────────────────────┐
│           usePagedData()          │
│                                   │
│  state:                           │
│    items: []        已加载的数据    │
│    offset: 0        当前偏移量     │
│    hasMore: true    是否还有更多    │
│    isLoading: false 加载中状态     │
│                                   │
│  actions:                         │
│    loadMore()   追加下一页          │
│    refresh()    重置并重新加载首页   │
│    reload()     保持位置刷新当前数据 │
│                                   │
│  rules:                           │
│    - loadMore 需防抖（300ms）       │
│    - isLoading 时忽略重复调用       │
│    - 返回数 < PAGE_SIZE → hasMore=false │
│    - 筛选条件变化 → 自动 refresh    │
└──────────────────────────────────┘
```

### 滚动位置保存与恢复
当用户从列表进入详情页再返回时，必须恢复滚动位置：
- 进入详情前：`savedPosition = container.scrollTop`
- 返回列表后：`requestAnimationFrame(() => container.scrollTop = savedPosition)`

---

## 四、决策流程图

当需要实现资源列表页时，按以下流程选择方案：

```
内容是否有不同的宽高比需要保留？
  │
  ├─ 否 → Grid 布局
  │        │
  │        ├─ CSS Grid auto-fill + 固定行高
  │        ├─ 分页加载（50条/页，300px 触底）
  │        └─ 数据量 > 2000 时加虚拟化
  │
  └─ 是 → Masonry 瀑布流
           │
           ├─ 贪心最短列算法 + 列级虚拟化
           ├─ 分页加载（50条/页，2000px 触底）
           └─ 虚拟化默认开启（overscan 800px）
```

---

## 五、反模式清单

### 绝对禁止

| 反模式 | 后果 | 正确做法 |
|---|---|---|
| 首次加载全量数据 `SELECT * FROM table` | 万条数据首屏卡死 3-5 秒 | 分页 `LIMIT 50 OFFSET 0` |
| 瀑布流用 CSS `column-count` | 顺序错乱（先填满第一列再第二列） | JS 贪心最短列算法 |
| Grid 用 JS 计算每个 item 的 x/y | 性能差、响应式难维护 | CSS Grid auto-fill |
| 不等高列表用 react-window 行级虚拟化 | 行高估算不准导致滚动跳跃 | 列级视口过滤 |
| 滚动加载无防抖 | 连续触发多次加载 | 300ms 节流 + isLoading 锁 |
| 详情返回不恢复滚动位置 | 用户回到顶部，体验差 | 保存/恢复 scrollTop |

### 常见陷阱

- **图片未指定宽高** → 加载后布局抖动（CLS）。图片卡片必须预知宽高或用 `aspect-ratio` 占位
- **ResizeObserver 未清理** → 内存泄漏。组件卸载时必须 `observer.disconnect()`
- **瀑布流 overscan 过小** → 快速滚动时出现白屏闪烁。建议不低于 600px
