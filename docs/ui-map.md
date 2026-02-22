# UI 组件映射表规范

## 目的

消除用户与 Claude 之间对 UI 元素的描述误差。用户点击界面上任意区域的标签 → 自动复制该组件的结构化描述到剪贴板 → 粘贴到对话中 → Claude 精确定位要修改的组件和文件。

**解决的问题**：用户说「右边那个面板」「上面那个条」，Claude 猜不准。有了映射表，用户粘贴的是 `[WaveformPanel] 波形显示面板 — src/components/WaveformPanel.tsx`，零歧义。

---

## 复制格式

```
[组件名] 中文描述 — 源文件路径
```

示例：
```
[SpectrumPanel] 能量/频谱可视化面板（Mel 频谱图 + RMS 能量曲线） — src/components/SpectrumPanel.tsx
```

---

## 实现模式

### 1. 定义 UI_MAP 常量

在项目中创建一个集中的映射数据源：

```tsx
// src/components/SectionLabel.tsx

export const UI_MAP: Record<string, {
  label: string;           // 界面上显示的标签文字
  componentName: string;   // React 组件名
  descCN: string;          // 中文功能描述（简洁，含关键技术词）
  file: string;            // 源文件相对路径
}> = {
  waveform: {
    label: "WAVEFORM",
    componentName: "WaveformPanel",
    descCN: "波形显示面板（wavesurfer.js 实例，点击播放/暂停）",
    file: "src/components/WaveformPanel.tsx",
  },
  settings: {
    label: "SETTINGS",
    componentName: "SettingsPanel",
    descCN: "设置面板（配置项管理）",
    file: "src/components/SettingsPanel.tsx",
  },
  // ... 每个可交互区域一条
};
```

### 2. SectionLabel 组件

替代手写的 section label `<span>`，自带 click-to-copy：

```tsx
interface SectionLabelProps {
  id: keyof typeof UI_MAP;
  children?: React.ReactNode;
}

export const SectionLabel: React.FC<SectionLabelProps> = ({ id, children }) => {
  const meta = UI_MAP[id];

  const handleClick = () => {
    const text = `[${meta.componentName}] ${meta.descCN} — ${meta.file}`;
    navigator.clipboard.writeText(text);
    // 可选：toast 提示已复制
  };

  return (
    <div className="flex items-center justify-between">
      <span
        onClick={handleClick}
        className="text-[9px] font-medium text-neutral-400 uppercase tracking-wide cursor-pointer hover:text-neutral-600 transition-colors"
      >
        {meta.label}
      </span>
      {children}
    </div>
  );
};
```

### 3. 非 SectionLabel 场景

对于不使用 SectionLabel 的组件（如标题栏、弹窗），直接引用 UI_MAP：

```tsx
import { UI_MAP } from "./SectionLabel";

const meta = UI_MAP.glossary;
const text = `[${meta.componentName}] ${meta.descCN} — ${meta.file}`;
navigator.clipboard.writeText(text);
```

---

## descCN 编写要求

- **简洁**：一句话，不超过 40 字
- **含关键技术词**：让 Claude 能定位技术实现（如「wavesurfer.js 实例」「Mel 频谱图」）
- **含交互行为**：如「点击播放/暂停」「拖拽排序」「滑出面板」
- **格式**：`功能名（技术实现，交互行为）`

---

## 项目集成 Checklist

每个新项目启用 UI Map 时：

```
□ 创建 src/components/SectionLabel.tsx（含 UI_MAP + SectionLabel 组件）
□ 所有面板/区域的 section label 替换为 <SectionLabel id="xxx" />
□ 创建 docs/ui-map.md 记录当前项目的完整映射表
□ 新增组件时同步更新 UI_MAP + docs/ui-map.md
```

---

## 文档模板

每个项目的 `docs/ui-map.md` 应包含：

```markdown
# UI 组件映射表

点击任意面板的标题标签 → 自动复制该组件的结构化描述到剪贴板。

| ID | 标签文字 | 组件名 | 描述 | 源文件 |
|----|----------|--------|------|--------|
| xxx | XXX | XxxPanel | 功能描述 | src/components/XxxPanel.tsx |

## 布局结构

（ASCII 布局图，标注各组件位置）
```
