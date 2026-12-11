# 画布 / 3D 渲染技术选型规范

> 本规范适用于任何涉及 Canvas 画布、3D 透视、WebGL 渲染的 Playground / 组件开发。
> **做技术选型前必须通读本文档，禁止凭直觉选技术。**

---

## 核心原则：选定一条技术路线，就贯彻到底

**❌ 反模式：混搭技术栈**

```
R3F Canvas + CSS transform: scale() 布局 + html-to-image 导出
```

这种混搭会产生：
- R3F 的 ResizeObserver 与 CSS 固定尺寸冲突，导致画布偏移
- html-to-image 无法正确捕获 WebGL canvas
- DOM 叠加层和 WebGL 坐标系不一致，标题超出画面

**✅ 正确：每条路线有完整的 渲染 → 布局 → 导出 闭环**

---

## 技术路线决策树

```
需求分析
  │
  ├─ 纯 2D 几何（线条、形状、渐变）？
  │   ├─ 需要矢量导出（SVG/PDF）？ ──→ SVG
  │   └─ 不需要矢量导出？ ──→ SVG 或 Canvas 2D（都行，SVG 更简单）
  │
  ├─ 2D + 贴图（图片需要透视变形）？
  │   └─ ──→ R3F（CSS 3D 有边缘锯齿和导出问题）
  │
  ├─ 真 3D（光照、材质、旋转）？
  │   └─ ──→ R3F
  │
  ├─ 2D + 将来可能加贴图/3D？
  │   └─ ──→ R3F（一步到位，避免返工）
  │
  └─ Shader 效果（GLSL）？
      └─ ──→ R3F + custom ShaderMaterial
```

**关键判断**：如果有任何"将来可能需要"3D/贴图/光照的迹象，**直接选 R3F**。从 SVG/CSS 迁移到 R3F 的成本远高于一开始就用 R3F。

---

## 四种方案完整对比

### 1. SVG

| 维度 | 评价 |
|------|------|
| **适用场景** | 纯几何海报、图标、数据可视化 |
| **渲染** | 浏览器原生矢量，无限缩放 |
| **布局** | 直接嵌入 DOM，天然响应式 |
| **导出** | 原生矢量（复制 SVG DOM），或 svg-to-png |
| **贴图** | `<image>` 只能裁切，不能透视变形 |
| **交互** | DOM 事件原生支持 |
| **Remotion** | 完美兼容（纯 DOM） |
| **性能瓶颈** | >1000 个 DOM 节点时变慢 |

**典型用例**：IsometricPoster、SwissGridPoster

### 2. Canvas 2D

| 维度 | 评价 |
|------|------|
| **适用场景** | 像素级绘制、粒子系统、自绘图表 |
| **渲染** | 单 canvas 元素，JS 逐帧绘制 |
| **布局** | 固定像素尺寸，需手动处理 DPR |
| **导出** | `canvas.toDataURL()` 直接导出 |
| **贴图** | `drawImage` 可以，但透视变形需手动三角剖分 |
| **交互** | 需手动 hit-testing |
| **Remotion** | 兼容（用 useCurrentFrame 驱动绘制） |
| **性能瓶颈** | 单线程 JS，复杂绘制会阻塞主线程 |

**典型用例**：Background Playground 中的 Canvas 特效

### 3. CSS 3D（`perspective` + `transform-style: preserve-3d`）

| 维度 | 评价 |
|------|------|
| **适用场景** | 简单翻转卡片、3D 菜单等 UI 效果 |
| **渲染** | 浏览器合成层，GPU 加速 |
| **布局** | DOM 原生 |
| **导出** | html-to-image 对 3D transform 支持差，经常错位 |
| **贴图** | div 内容即贴图，自然支持 |
| **交互** | DOM 事件原生 |
| **Remotion** | 基本可以，headless Chrome 偶有渲染差异 |
| **性能瓶颈** | 面与面之间有锯齿/缝隙（浏览器已知问题），多元素时 DOM 节点爆炸 |

**⚠️ 不推荐用于"海报/画布"类场景。** 适合 UI 交互动效，不适合精确渲染。

### 4. R3F（React Three Fiber）

| 维度 | 评价 |
|------|------|
| **适用场景** | 任何涉及 3D、透视、贴图、光照的画布 |
| **渲染** | WebGL GPU 渲染，抗锯齿好 |
| **布局** | Canvas 填满容器，Camera 控制可见范围 |
| **导出** | `gl.domElement.toDataURL()` + Canvas 2D 合成 DOM 叠加层 |
| **贴图** | UV 映射原生支持，透视校正自动 |
| **交互** | Raycasting，drei 提供丰富工具 |
| **Remotion** | `@remotion/three` 官方支持 |
| **性能瓶颈** | WebGL Context 限制（同页面最多 ~8-16 个），初始加载略重 |

**典型用例**：TypoArchitecture、PerspectiveBox、任何需要贴图的海报

---

## R3F 画布组件实现规范

选择 R3F 后，**必须**遵守以下架构，避免混搭 hack。

### 1. Canvas 布局：填满容器，不固定像素

```tsx
// ✅ 正确：Canvas 自适应容器
<div ref={containerRef} className="flex-1 min-w-0 rounded-2xl overflow-hidden">
  <Canvas orthographic camera={{ ... }}>
    <CameraSetup />  {/* 根据 size 动态调整 */}
    <SceneContent />
  </Canvas>
</div>

// ❌ 错误：固定像素 + CSS scale
<div style={{ width: 900, height: 640, transform: `scale(${s})` }}>
  <Canvas style={{ width: 900, height: 640 }}>
```

### 2. Camera 动态适配：用 useThree 响应 resize

```tsx
function CameraSetup() {
  const { camera, size } = useThree();
  useEffect(() => {
    const ortho = camera as THREE.OrthographicCamera;
    // 将像素尺寸映射到世界坐标
    ortho.zoom = Math.min(size.width / WORLD_W, size.height / WORLD_H);
    ortho.updateProjectionMatrix();
  }, [camera, size]);
  return null;
}
```

### 3. DOM 叠加层：absolute 定位 + zIndex

如果需要在 WebGL 画面上叠加文字/UI：

```tsx
<div className="relative overflow-hidden" style={{ width, height }}>
  {/* R3F Canvas 占满容器 */}
  <div className="absolute inset-0">
    <Canvas>...</Canvas>
  </div>
  {/* DOM 叠加层 */}
  <div className="absolute inset-0 pointer-events-none" style={{ zIndex: 1 }}>
    <h1>Title</h1>
  </div>
</div>
```

### 4. 导出：gl.toDataURL + Canvas 2D 合成

```tsx
function exportImage(gl: THREE.WebGLRenderer, overlayEl: HTMLElement) {
  // 1. 从 WebGL 获取底图
  const webglDataUrl = gl.domElement.toDataURL("image/png");

  // 2. 用 Canvas 2D 合成 DOM 叠加层
  const canvas = document.createElement("canvas");
  const ctx = canvas.getContext("2d")!;
  // ... 绘制 webglDataUrl 作为底图
  // ... 用 html-to-image 单独捕获叠加层并绘制
  // 或者用 Canvas 2D 直接绘制文字

  return canvas.toDataURL("image/png");
}
```

**⚠️ 必须设置 `gl={{ preserveDrawingBuffer: true }}` 才能 toDataURL。**

### 5. Remotion 集成

```tsx
// 用 @remotion/three 的 ThreeCanvas 替代普通 Canvas
import { ThreeCanvas } from "@remotion/three";

<ThreeCanvas
  width={1920}
  height={1080}
  camera={{ ... }}
>
  <SceneContent frame={useCurrentFrame()} />
</ThreeCanvas>
```

---

## 常见错误 & 教训

### 错误 1：CSS 3D 做画布渲染

**场景**：用 `perspective` + `rotateX/Y` 构建 3D 建筑群海报

**问题**：
- 面与面之间有 1px 缝隙（浏览器渲染精度）
- `html-to-image` 导出时 3D transform 丢失或错位
- 不同浏览器渲染结果不一致

**教训**：CSS 3D 适合 UI 交互（卡片翻转、3D 菜单），不适合精确的画布/海报渲染。

### 错误 2：R3F + CSS scale 混搭

**场景**：Canvas 设固定 900x640，外层用 `transform: scale()` 缩放适配容器

**问题**：
- R3F 内部 ResizeObserver 获取到的是 CSS scale 前的 900x640
- Camera 投影矩阵和实际显示尺寸不匹配
- DOM 叠加层的坐标和 WebGL 内容偏移

**教训**：让 R3F Canvas 自己管理尺寸。用 Camera zoom/frustum 控制可见范围，不要用 CSS transform。

### 错误 3：html-to-image 捕获 WebGL

**场景**：用 `toPng(containerEl)` 导出包含 R3F Canvas 的容器

**问题**：
- WebGL canvas 默认不保留绘制缓冲区（`preserveDrawingBuffer: false`）
- `toPng` 通过 SVG foreignObject 捕获，对 WebGL canvas 支持不可靠
- 导出图片中 WebGL 部分可能是空白或上一帧

**教训**：WebGL 导出用 `gl.domElement.toDataURL()`，然后用 Canvas 2D 合成其他 DOM 内容。

### 错误 4：先选简单方案，后来发现要迁移

**场景**：用 SVG 做透视盒子海报，后来用户要加贴图

**问题**：SVG 不支持透视变形贴图，需要重写为 R3F

**教训**：如果有"未来可能加贴图/3D"的需求信号，**一开始就选 R3F**。迁移成本 >> 一开始多写一点。

---

## 决策 Checklist

开始实现画布/3D 组件前，回答以下问题：

```
□ 需要贴图/图片且要透视变形？ → R3F
□ 需要真实光照/材质/阴影？ → R3F
□ 将来可能升级为 3D？ → R3F
□ 需要做成 Remotion 视频模板？ → 确认 @remotion/three 兼容性
□ 纯 2D 几何且确定不加贴图？ → SVG
□ 导出需求：矢量 → SVG；像素 → Canvas 2D toDataURL 或 WebGL toDataURL
□ 混搭检查：同一组件内只用一种渲染技术，禁止 CSS 3D + R3F 混用
□ 布局方案：R3F 用 Camera 控制，不用 CSS transform: scale()
```

---

## 项目中已有的技术选型

| 组件 | 技术 | 原因 |
|------|------|------|
| IsometricPoster | SVG | 纯几何，无贴图需求 |
| SwissGridPoster | SVG + DOM | 网格布局 + 图片裁切（非透视变形） |
| BauhausGrid | CSS box-shadow | 纯 2D 挤出效果 |
| PerspectiveBox | R3F | 透视盒子，未来加贴图 |
| TypoArchitecture | R3F | 3D 建筑群 + 面纹理 + 透视投影 |
| Background Playground | Canvas 2D / WebGL Shader | 实时动画特效 |
