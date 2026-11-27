# DialKit（joshpuckett/dialkit，MIT）

实时调参面板：把界面参数、状态、数值做成可视控件，在运行中的应用里直接拖。支持 React / Solid / Svelte / Vue / 纯 JS，vanilla 适配器零运行时依赖。

来源：https://github.com/joshpuckett/dialkit（README 摘录，2026-11-26）

## 安装

| 适配器 | 安装 | import |
|---|---|---|
| React | `npm install dialkit motion` | `dialkit` |
| Solid | `npm install dialkit motion` | `dialkit/solid` |
| Svelte | `npm install dialkit` | `dialkit/svelte` |
| Vue | `npm install dialkit motion motion-v` | `dialkit/vue` |
| 纯 JS | `npm install dialkit` | `dialkit/vanilla` |

框架版本：React 18+、Solid 1.6+、Svelte 5.8+、Vue 3.3+。整个页面只需要挂一个 `<DialRoot />`。

## 最简用法（React）

```tsx
import { DialRoot, useDialKit } from "dialkit";
import "dialkit/styles.css";

export default function App() {
  const values = useDialKit("Card", {
    radius: [24, 0, 64],
    color: "#a78bfa",
  });
  return (
    <>
      <div style={{ borderRadius: values.radius, background: values.color }}>Card</div>
      <DialRoot />
    </>
  );
}
```

Next.js App Router 中把 DialKit 放在 client component。

## 控件定义

| 控件 | 写法 | 返回值 |
|---|---|---|
| 滑杆 | `radius: [24, 0, 64]` | number |
| 带步长滑杆 | `radius: [24, 0, 64, 2]` | number |
| 推断滑杆 | `scale: 1.2` | number |
| 开关 | `visible: true` | boolean |
| 文本 | `title: "Hello"` | string |
| 颜色 | `accent: "#a78bfa"`（hex/RGB/HSL/OKLCH/P3） | CSS color |
| 下拉 | `layout: { type: "select", options: ["stack","grid"] }` | string |
| 图片 | `cover: { type: "image", options: ["/cover.jpg"] }` | URL/data URL（本地上传 ≤10MB，不上传服务器） |
| XY 面板 | `position: { type: "pad" }` | `{x, y}` |
| 弹簧 | `motion: { type: "spring", visualDuration: 0.3, bounce: 0.2 }` | TransitionConfig |
| 缓动 | `motion: { type: "easing", duration: 0.3, ease: [0.25,0.1,0.25,1] }` | TransitionConfig |
| 动作 | `replay: { type: "action" }` | 触发 `onAction(path)` |
| 文件夹 | `shadow: { blur: [12, 0, 40] }` | 嵌套对象 |

滑杆四元组是 `[默认值, 最小, 最大, 步长?]`；文件夹里加 `_collapsed: true` 默认收起。

## 面板选项与控制器

- 选项：`id`（跨挂载共享）、`persist`（localStorage 持久化，默认 false）、`defaultCollapsed`、`onAction`、`shortcuts`。
- 控制器（`useDialKitController` / `createDialKitController`）：`setValue(path, v)`、`setValues({...})`、`resetValues()`、`setOpen(bool)`、读 `dial.values`。
- 版本：保存页面快照为缩略图版本，可切换/重命名/删除；Copy 把当前值 + 应用说明拷到剪贴板。
- 纯 JS：`createDialRoot()` + `createDialKit("Card", {...})` + `kit.subscribe()`；无 bundler 时拷 `dist/vanilla/browser.global.js` 与 `styles.css`，离线可用。

## 在 design-handoff 中的用法

- 适用：参数微调（间距/弹性/颜色/Shader/风力/阻尼）。
- 不适用：纯视觉参考（该用参考图）、逻辑 bug。
- 定稿：面板调好后用 Copy 或 `dial.values` 把数值回写代码默认值。
