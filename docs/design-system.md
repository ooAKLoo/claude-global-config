# 设计系统规范

## 核心理念

极简、扁平、Linear/ScreenStudio 风格。**通过背景色层级交替 + 圆角模块分割建立视觉层次，不使用 border 和 shadow。**

---

## 颜色层级系统

通过 白→灰→白→灰 交替嵌套区分层级：

| 层级 | 颜色 | Tailwind | 用途 |
|------|------|----------|------|
| L0 页面底色 | `#f8f8f8` | `bg-[#f8f8f8]` | 最外层 body/page |
| L1 面板 | `#ffffff` | `bg-white` | 主内容面板、卡片、模态框 |
| L2 容器 | `neutral-100` | `bg-neutral-100` | 预览区、控制面板外壳、分组容器底色 |
| L3 嵌套 | `neutral-50` | `bg-neutral-50` | 输入框内底、代码片段底色 |
| L4 控件轨道 | `neutral-200` | `bg-neutral-200` | 滑块轨道、分割线替代 |

**规则：相邻层级永远交替（白灰白灰），不可连续同色。**

---

## 文字颜色

| 用途 | Tailwind |
|------|----------|
| 标题 | `text-neutral-700` |
| 区块标签 | `text-neutral-400` |
| 正文/描述 | `text-neutral-500` |
| 强调数值 | `text-neutral-700` |
| 激活态文字 | `text-white`（配合 `bg-neutral-800`） |

---

## 圆角层级

由外到内递减，保持层次感：

| 元素 | Tailwind | 场景 |
|------|----------|------|
| `rounded-3xl` | 24px | 最外层面板、模态框 |
| `rounded-2xl` | 16px | 内容容器、区块 |
| `rounded-xl` | 12px | 卡片、列表项 |
| `rounded-lg` | 8px | 按钮、输入框、小组件 |

**规则：外层圆角 > 内层圆角，逐级递减。**

---

## 字号层级

| 级别 | 大小 | 用途 | 完整 class |
|------|------|------|-----------|
| 标题 | 13-14px | 面板标题 | `text-[13px] font-medium text-neutral-700` |
| 副标题 | 11px | 条目名称、正文 | `text-[11px] font-medium text-neutral-700` |
| 控件 | 10px | 按钮文字、描述 | `text-[10px] font-medium` |
| 标签 | 9px | 区块标签、数值 | `text-[9px] font-medium text-neutral-400 uppercase tracking-wide` |
| 微型 | 8px | badge、图例 | `text-[8px] text-neutral-400` |

---

## 交互状态

统一的选中/未选中二态：

```
选中态:     bg-neutral-800 text-white
未选中态:   bg-neutral-100 text-neutral-500 hover:bg-neutral-200
图标按钮:   bg-neutral-100 hover:bg-neutral-200 text-neutral-400 hover:text-neutral-600
```

---

## 组件模板

### 卡片

```tsx
<div className="bg-white rounded-xl p-3 mb-2">
  <div className="text-[9px] font-medium text-neutral-400 uppercase tracking-wide mb-2">
    SECTION LABEL
  </div>
  {/* 内容 */}
</div>
```

### 滑块控件

```tsx
<div>
  <div className="flex items-center justify-between mb-1">
    <span className="text-[9px] font-medium text-neutral-400 uppercase tracking-wide">
      {label}
    </span>
    <span className="text-[9px] font-semibold text-neutral-700 tabular-nums">
      {value}
    </span>
  </div>
  <input
    type="range"
    className="w-full h-1 bg-neutral-200 rounded-full appearance-none cursor-pointer"
  />
</div>
```

### Pill 选择器

```
容器: flex gap-1.5 overflow-x-auto scrollbar-hide
Pill: px-2.5 py-1.5 rounded-lg text-[10px] font-medium whitespace-nowrap
激活: bg-neutral-800 text-white
非激活: bg-neutral-100 text-neutral-500 hover:bg-neutral-200
```

### 颜色预设方块

用 `w-6 h-6` 小方块 + `flex flex-wrap gap-1.5`，不用 grid 大方块。

### 模态框

```
白色 rounded-3xl 容器 (max-w-[640px], max-h-[85vh])
  ├─ Header: 标题 + 副标题 + 关闭按钮
  └─ 滚动内容区
      ├─ neutral-100 rounded-2xl 区块
      │     └─ 白色 rounded-xl 卡片
      │           └─ neutral-50 rounded-lg 嵌套区
      └─ neutral-800 rounded-2xl 深色强调区块（可选）
```

---

## 布局原则

- 页面底色 `bg-[#f8f8f8]`，全屏 `h-screen`
- 主面板 `bg-white rounded-3xl`，通过 padding 和 gap 留白
- 侧边导航固定宽度（如 64px），图标式
- 内容区 flex 布局，画布区与控制面板比例约 3:2
- 间距使用 Tailwind 标准 spacing（`p-3`, `gap-3`, `gap-4`, `mb-2`）

---

## 禁止事项

- **不使用 border** — 用背景色层级区分
- **不使用 shadow** — 保持完全扁平
- **不使用鲜艳色彩** — 仅 neutral 灰度色系（内容区/画布除外）
- **控件文字不超过 10px**
- **不在画布/内容区上叠加控件** — 控件在独立面板
- **圆角不可内外同级** — 必须外大内小逐级递减
