# Motion 动效规范

所有前端项目使用 `framer-motion`（Motion）实现交互动效。纯装饰/视频动画可用 GSAP。

**核心原则**：用户触发的状态切换必须有连续动画反馈，禁止瞬切。

---

## 1. Tab / Segmented Control

所有 Tab 切换必须实现以下两层动画。

### 1.1 指示器 Morphing（layoutId）

激活背景块在 tab 之间滑动，而非瞬间切换。

```tsx
import { motion } from "framer-motion";

<div className="flex gap-0.5 bg-neutral-200 rounded-lg p-0.5 relative">
  {tabs.map((tab) => (
    <button
      key={tab}
      onClick={() => setActiveTab(tab)}
      className="relative flex-1 py-1.5 text-[10px] font-medium rounded-md z-[1]"
    >
      {activeTab === tab && (
        <motion.div
          layoutId="your-unique-tab-id"
          className="absolute inset-0 bg-white rounded-md"
          transition={{ type: "spring", stiffness: 500, damping: 35 }}
        />
      )}
      <span className={`relative z-[1] transition-colors duration-200 ${
        activeTab === tab ? "text-neutral-800" : "text-neutral-400"
      }`}>
        {tab.label}
      </span>
    </button>
  ))}
</div>
```

**要点：**
- `layoutId` 在同一页面内必须唯一，用组件名前缀（如 `"perspective-tab-indicator"`）
- spring 参数 `stiffness: 500, damping: 35` — 快速但不弹跳，类似 iOS segmented control
- 文字颜色用 CSS `transition-colors duration-200` 而非 framer-motion，避免多余 layout 计算

### 1.2 内容切换（AnimatePresence）

Tab 内容沿 tab 方向水平滑入/滑出。

```tsx
import { AnimatePresence, motion } from "framer-motion";

<AnimatePresence mode="popLayout" initial={false}>
  {activeTab === "first" ? (
    <motion.div
      key="first"
      initial={{ opacity: 0, x: -16 }}
      animate={{ opacity: 1, x: 0 }}
      exit={{ opacity: 0, x: -16 }}
      transition={{ duration: 0.2, ease: "easeOut" }}
    >
      {/* 左侧 tab 内容 */}
    </motion.div>
  ) : (
    <motion.div
      key="second"
      initial={{ opacity: 0, x: 16 }}
      animate={{ opacity: 1, x: 0 }}
      exit={{ opacity: 0, x: 16 }}
      transition={{ duration: 0.2, ease: "easeOut" }}
    >
      {/* 右侧 tab 内容 */}
    </motion.div>
  )}
</AnimatePresence>
```

**要点：**
- `mode="popLayout"` — 退出元素脱离文档流，进入元素立即占位，避免高度跳动
- `initial={false}` — 首次渲染不播动画
- 滑动方向与 tab 位置一致：左边 tab 用 `x: -16`，右边 tab 用 `x: 16`（空间隐喻）
- 位移量 16px — 足够感知方向，不影响阅读

### Checklist

```
□ layoutId 唯一命名
□ spring stiffness: 500, damping: 35
□ AnimatePresence mode="popLayout" initial={false}
□ 内容滑动方向与 tab 位置对应
□ duration: 0.2, ease: "easeOut"
```

---

## 2. Button Group / Option Selector

多选一的按钮组（模式切换、颜色方案选择等），激活态背景块必须用 `layoutId` morph 滑动。

### 模式

```tsx
import { motion } from "framer-motion";

<div className="flex gap-1 bg-neutral-100 rounded-lg p-1">
  {options.map((option) => (
    <button
      key={option.value}
      onClick={() => setSelected(option.value)}
      className="relative flex-1 py-1.5 px-2 text-[10px] font-medium rounded-lg z-[1]"
    >
      {selected === option.value && (
        <motion.div
          layoutId="your-unique-button-group-id"
          className="absolute inset-0 bg-neutral-800 rounded-lg"
          transition={{ type: "spring", stiffness: 500, damping: 35 }}
        />
      )}
      <span className={`relative z-[1] transition-colors duration-200 ${
        selected === option.value ? "text-white" : "text-neutral-500"
      }`}>
        {option.label}
      </span>
    </button>
  ))}
</div>
```

**要点：**
- 与 Tab 相同的 `layoutId` + spring 模式，区别仅在于样式（深色激活态 `bg-neutral-800 text-white`）
- `layoutId` 必须唯一，用场景前缀（如 `"mode-selector-indicator"`）
- 禁止用纯 CSS `transition-all` 做选中态切换 — 背景色无法跨元素过渡

### ❌ 禁止：纯 CSS 瞬切

```tsx
// 错误：选中态背景色在不同 button 之间瞬间跳变，无滑动效果
<button className={`${selected ? "bg-neutral-800 text-white" : "bg-neutral-100"}`}>
```

---

## 3. 通用 Spring 参数

| 场景 | stiffness | damping | 效果 |
|------|-----------|---------|------|
| Tab / Button Group 指示器 | 500 | 35 | 快速到位，无弹跳 |
| 弹出面板 / 下拉 | 400 | 30 | 稍慢，柔和 |
| 微交互（tooltip、badge） | 600 | 40 | 极快响应 |

**禁止使用 `duration` 型 transition 做位置/尺寸动画** — 始终用 spring，保持物理感一致。`duration` 仅用于 opacity、color 等非布局属性。

---

## 4. AnimatePresence 使用规则

| 场景 | mode | initial |
|------|------|---------|
| Tab 内容切换 | `popLayout` | `false` |
| 列表项增删 | `popLayout` | `true` |
| 模态框/弹出 | `wait` | `true` |
| 路由切换 | `wait` | `false` |

---

## 总则

- 用户操作引起的离散状态变化（选中/取消、展开/收起、切换）→ **必须** framer-motion
- 连续数值变化（slider 拖拽、滚动）→ CSS transition 或原生即可
- 纯装饰/品牌动画 → GSAP 或 Remotion
