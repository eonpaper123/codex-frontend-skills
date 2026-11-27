# 图标选用决策树 / Icon Selection

适用于新 UI、选图标、图标状态切换。先查可复用源码；不要为了展示动画替换现有图标系统。候选不代表已安装或获得使用授权。

## 决策顺序

1. **平台原生**：真正的原生界面先查平台符号与原生状态动画；不要仅因运行在 Windows/macOS 浏览器就套用系统字体。
2. **项目既有设计系统 / 品牌**：保留已确定的符号、尺寸、weight、stroke 和同一语义映射；品牌识别优先使用批准的 Logo 资产，不能用通用图标拼凑。平台优先是选型检查顺序，不是强制迁移既有系统。
3. **通用开源库**：按下表选一套契合语言的库；检查目标框架、按需导入、实际许可证和具体图标覆盖。
4. **自绘**：前三者无法表达必要语义或品牌时才自绘 SVG；记录缺口并统一 viewBox、stroke、光学尺寸、命名及可访问名。自绘图形不等于手写 morph 插值引擎。

## 场景矩阵

| 场景 | 候选与边界 |
| --- | --- |
| iOS/macOS 原生 | [SF Symbols](https://developer.apple.com/sf-symbols/)，跟随系统 weight/scale 与目标 OS 的可用符号；核 Apple 使用限制，不当作可随意导出的跨平台开源资产。 |
| Windows / Fluent | [Fluent System Icons](https://github.com/microsoft/fluentui-system-icons) 或 [Segoe Fluent Icons](https://learn.microsoft.com/en-us/windows/apps/design/iconography/segoe-fluent-icons-font)；SVG 库与系统字体分别核许可和部署条件。 |
| Android / Material | [Material Symbols](https://developers.google.com/fonts/docs/material_symbols)，variable font 可调 fill、weight、grade、optical size；同一符号的原生轴变化可直接用平台能力，不必另加 morph 库。 |
| 通用 Web / SaaS | [Lucide](https://lucide.dev/) 作为没有既定系统时的默认候选，重视一致 stroke；不是更换项目原库的理由。 |
| Tailwind 项目 | [Heroicons](https://heroicons.com/)，按设计选择 outline/solid；使用 Tailwind 不强制使用它。 |
| 密集企业表格 / 工具 | [Tabler](https://tabler.io/icons)，先核具体业务符号覆盖和小尺寸辨识度。 |
| 多字重 / 多风格 | [Phosphor](https://phosphoricons.com/)，在同一界面固定各风格的语义用途，不随意混搭。 |
| 品牌 Logo / 产品识别 | 批准的自定义 SVG 或品牌原资产，不按通用图标风格重绘商标。 |
| menu↔close、play↔pause、sun↔moon、outline↔fill 或确有需要的跨库互变 | [Morphicons](https://morphicons.com/llms-full.txt) 负责 glyph 变形；先看平台/既有组件是否已提供该行为，再用匹配版本的 Morphicons。跨库需校准 viewBox、stroke/fill 与视觉一致性，不代表应当混用风格。 |

## Morphicons 接入契约

实际集成前读 [morphicons 技能](../../morphicons/SKILL.md) 与匹配框架参考，确认项目版本和依赖授权。以下为 2026-10-30 官方文档快照，不是已执行安装：

```sh
npm install morphicons
```

沿用项目包管理器；示例还需要已存在或另行授权的 `lucide` 数据包，不是 `lucide-react` 组件。

```tsx
import { MorphIcon } from "morphicons/react";
import { Menu, X } from "lucide";

// open / setOpen 来自真实应用状态；控件拥有语义与可访问名。
<button type="button" aria-label={open ? "关闭菜单" : "打开菜单"}
  aria-expanded={open} onClick={() => setOpen(!open)}>
  <MorphIcon icon={open ? X : Menu} reducedMotion="user" />
</button>

// 手势或滚动控制时才由调用者驱动进度：
<MorphIcon from={Menu} to={X} progress={0.4} reducedMotion="user" />
```

- 默认用 `icon` 随状态变更；受控 `from/to/progress` 优先于 `icon`。必要序列可用 ref 的 `morphTo(X)`，`set(X)` 直接设定；不要同时让多个机制控制同一几何。
- `spring`：`"snappy"` 默认、`"smooth"`、`"bouncy"` 或 `{ stiffness, damping }`。`size/color/strokeWidth/absoluteStrokeWidth` 与 lucide-react 的同名属性语义一致。
- `label` 给图标自身可访问名；未传时图标 `aria-hidden`。若外层 button 已有名称，内部装饰图标保持隐藏，避免重复播报。`reducedMotion="user"` 显式跟随系统，官方当前默认是 `"never"`。
- 图标输入是 `IconNode` 或 path `d` 字符串。跨库 SVG 用 `svgToIcon`（`morphicons/adapters`）或构建时预处理；解析 viewBox，不把所有来源都假设为 24×24。保留 source 的 fill 信息，不能把填充图随意当开放描边路径。
- 当前官方支持 filled morph：任一端为填充时，两端按填充区域处理，region 代码首次需要时加载；文档标约 5.4 KB gzip，是版本相关预算，不是零成本保证。低端设备长列表可在构建时用 `morphicons/region` 的 `toRegion(icon)` 预计算，避免逐项运行时归一化。`maskTarget` 与 `canvasTarget` 当前仍仅绘制 strokes。
- 官方描述 SSR 输出最终 SVG；项目仍须验证初始状态、hydrate、首次填充代码加载及快速中断，不能将文档描述当成本项目“必不闪”的验收结论。
- Morphicons 只拥有图标几何；按钮容器、卡片、布局和业务 pending/success 仍由既有状态/动效系统控制。

## 可访问性、性能与许可

- 装饰图标隐藏；独立有意义图标给名称；有动作的图标放在原生 button/link 等可操作控件中。模糊语义配可见文字，不能只靠 hover tooltip。
- 触控目标按产品要求至少 44×44（Web 为 CSS px，原生用平台单位/规范），这是命中区域，不是图标画布。不要误称 WCAG AA 统一要求：Web 44×44 对应 [WCAG 2.5.5 Enhanced / AAA](https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced.html)，规范有例外。用实际文本、图形与背景检查适用 WCAG 对比度，保留焦点及非颜色状态线索。
- 按需导入，不整库打包；动画用于有意义状态切换，不加装饰性无限循环。验证双向、连续点击、取消、键盘、触摸、reduced motion、SSR 以及目标设备长列表成本。
- Morphicons 官方标 MIT；Lucide、Tabler、Heroicons、Material Symbols、Phosphor 各自保留许可证，平台字体/符号又是另一类授权。采用前核所选版本的 LICENSE、字体/图标资产权利与 notice；“开源”不是忽略条款的许可，商用也不等于一律禁止。

## 反模式

- 同界面混用三套以上无协调的图标风格，或同一语义随处换图标；不是“混两套必然正确”。
- 为已有状态动画手写 path 插值；用 CSS transition 把两个不兼容 SVG 硬切并称为 morph。
- 正式工具 UI 默认用 emoji 代替系统图标，或删除必要文字标签；品牌明确要求的 emoji 不在此一刀切禁止。
- 按通用库风格重绘品牌 Logo；用演示动画假装操作已经成功。

来源：Rawle 图标学习包；Morphicons 官方完整文档与上述 Apple、Microsoft、Google、W3C 页面于 2026-10-30 核对。库候选是场景建议，不是跨平台最佳排名；本次没有安装、构建或运行图标。
