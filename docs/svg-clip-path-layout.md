# 不规则形状容器布局：SVG → clip-path 方案

## 适用场景

UI 中出现**非矩形容器**（内凹曲线、波浪边缘、斜切角等），且容器内需要放置可交互元素（按钮、导航、标签等）。

---

## 核心流程

```
Figma 设计稿 → 导出 SVG path d 属性 → clip-path: path("...") → 普通 div 容器 → 子元素正常布局
```

### Step 1: 设计师交付

设计师在 Figma / Sketch 中画好不规则形状，导出 SVG，开发只需要其中 `<path d="...">` 的 `d` 属性字符串。

### Step 2: 解析几何参数

从 path 数据中提取关键坐标，确定**可用布局区域**的边界。

```
示例 path: M0 0H181C138 0 176 50 133 50H16C7.163 50 0 57.163 0 66V0Z

分解：
  M0 0      → 起点 (0,0)
  H181      → 顶边到 (181,0)
  C...133 50 → 贝塞尔曲线终点 (133,50) — 右侧内凹
  H16       → 底部平坦搁板到 (16,50)
  C...0 66  → 左下圆角到 (0,66)
  V0 Z      → 闭合

可用搁板区域：y≈18~46, x: 16→133 (约 117px 宽)
```

### Step 3: 实现方案

#### 方案 A — `clip-path: path()`（推荐）

把 div 本身裁成曲线形状，子元素正常布局：

```tsx
<div
  style={{
    width: 181,
    height: 66,
    clipPath: 'path("M0 0H181C138 0 176 50 133 50H16C7.163 50 0 57.163 0 66V0Z")',
    background: "white",
  }}
>
  <div className="flex items-center justify-evenly" style={{ marginTop: 18, marginLeft: 16, width: 117 }}>
    <button>A</button>
    <button>B</button>
    <button>C</button>
  </div>
</div>
```

**优点**：容器是真实 div，子元素正常参与 CSS 布局（flex/grid），点击事件自然生效，裁掉的区域不接收事件。

**注意**：`clip-path: path()` 只接受固定 px 值，不支持百分比。如需响应式，用方案 B。

#### 方案 B — SVG `<clipPath>` 引用 + 百分比 viewBox

```tsx
<svg className="absolute w-0 h-0">
  <defs>
    <clipPath id="notch-clip" clipPathUnits="objectBoundingBox">
      {/* 坐标归一化到 0~1 范围 */}
      <path d="M0 0H1C0.762 0 0.972 0.758 0.735 0.758H0.088C0.04 0.758 0 0.866 0 1V0Z" />
    </clipPath>
  </defs>
</svg>

<div
  style={{ width: "100%", height: 66, clipPath: "url(#notch-clip)" }}
  className="bg-white"
>
  {/* 子元素正常布局 */}
</div>
```

**优点**：支持响应式宽度。**缺点**：需要手动将坐标归一化到 0~1。

#### 方案 C — SVG 覆盖 + absolute 定位（兜底）

当 `clip-path` 兼容性不满足时的降级方案：

```tsx
<div className="relative" style={{ width: 181, height: 66 }}>
  {/* SVG 形状做视觉遮罩 */}
  <svg className="absolute inset-0 pointer-events-none" ...>
    <path d="..." fill="white" />
  </svg>

  {/* 按钮用 absolute 卡在搁板区域 */}
  <div
    className="absolute flex items-center justify-evenly"
    style={{ left: 16, top: 18, width: 117, height: 28 }}
  >
    <button>A</button>
    <button>B</button>
    <button>C</button>
  </div>
</div>
```

**缺点**：SVG 不是真正的裁剪，只是视觉覆盖；需要手动计算按钮定位坐标。

---

## 方案对比

| | clip-path: path() | SVG clipPath url() | SVG 覆盖 + absolute |
|---|---|---|---|
| 容器是真实 div | Yes | Yes | No |
| 子元素正常布局 | Yes | Yes | No，需手动定位 |
| 点击穿透 | 自然裁剪 | 自然裁剪 | 需 pointer-events hack |
| 响应式 | 不支持 % | 支持 | 不支持 |
| 浏览器兼容 | Chrome 88+ | 全部 | 全部 |
| 复杂度 | 低 | 中 | 高 |

---

## 实践要点

1. **从 path 中提取布局边界** — 不规则形状内并非所有区域都可用，需要找到平坦/宽敞的子区域作为按钮的布局空间
2. **按钮尺寸 ≤ 可用区域** — 先算出可用宽度，再决定按钮数量和尺寸，避免溢出曲线
3. **动效用 layoutId** — 在不规则容器内做 tab 切换指示器时，Motion 的 `layoutId` 可以在固定位置间做 spring 动画
4. **clip-path 不影响 box model** — 元素的实际占位仍是矩形，只是渲染被裁剪，注意相邻元素的间距计算
5. **调试技巧** — 开发时先把 `clip-path` 注释掉，确认子元素布局正确后再加裁剪
