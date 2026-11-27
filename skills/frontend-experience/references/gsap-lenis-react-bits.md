# GSAP / Lenis / React Bits：前端依赖与源码选型

适用：展示型网页的多段动画编排、滚动手感或特定 React 动效组件；不是每个网站必备的三件套，也不是装到 AI 就自动改善设计的三个 skill。先复用项目现有能力，CSS/WAAPI 足够时不引入库。原生 App、小程序不能直接套 DOM 方案。

## 官方核验快照（2026-11-08）

| 对象 | 版本与平台 | 许可与选型边界 |
| --- | --- | --- |
| GSAP | npm `latest` 与仓库 package.json 均为 **3.15.1**。框架无关的 JS 动画库，可用于原生 Web JS、React、Vue 等；React 可选 `@gsap/react` 生命周期封装，不是必需依赖。 | [标准许可](https://gsap.com/standard-license/)允许普通商业网站/应用免费使用，包括原 members-only 插件；不是 MIT。限制未经书面同意用于与 Webflow 可视化动画构建能力竞争的无代码工具，保留版权通知。AI 生成 GSAP 代码本身不属禁止用途。具体产品落入竞争工具边界时先向权利方确认，不能概括成无限制商用。 |
| Lenis | npm `latest` 与 GitHub release 均为 **1.3.27**；原生 JS 核心，发布包含 `lenis/react`、`lenis/vue` / Nuxt 路线。该版本 peer 范围为可选 React ≥17、Vue ≥3，不是实际项目兼容性验收。 | [MIT LICENSE](https://github.com/darkroomengineering/lenis/blob/v1.3.27/LICENSE)，保留通知。适合明确需要惯性/统一滚动时间源的展示站；不要为普通表单、阅读页或业务工作台默认改写滚动手感。 |
| React Bits | [官方介绍](https://reactbits.dev/get-started/introduction)：React/Next.js 的可复制组件，JS/TS × CSS/Tailwind 四种变体。本轮 GitHub latest-release 返回 404，根 package.json 为 private、0.0.0，**不能当组件发行版本**；用提交 `4dc7b5b7772e1217c8fb8d2a7aa074302180e5b4` 固定本次核验。 | [该提交 LICENSE.md](https://github.com/DavidHDev/react-bits/blob/4dc7b5b7772e1217c8fb8d2a7aa074302180e5b4/LICENSE.md)为 MIT + Commons Clause 的具体条款：允许作为应用/网站/产品组成部分用于商业项目，但禁止出售、再许可或再分发组件本身（含合集、移植版）。不能按纯 MIT 装入公共组件包/skill 素材包；Pro 与外部资产另查条款。 |

版本仅为当日快照，不自动升级项目。React Bits 在本条核验的是 React 源码；不能直接放入 Vue/vanilla 项目，不为一处效果迁移框架。官方支持手动复制与 registry CLI，CLI 可能改依赖/config，不等于无需审查的 `npm install react-bits`。只选择实际需要的变体与文件，记录来源提交、改动及许可；后续维护由集成项目承担。

## 使用与生命周期边界

1. **编排与滚动分开选。** GSAP 负责时间轴/属性，ScrollTrigger 负责滚动关联；Lenis 仅在目标确实要求平滑滚动时选择。ScrollTrigger 不依赖 Lenis，不同时启用 Lenis、ScrollSmoother 和其他平滑滚动所有者；同一属性不被 GSAP、CSS、Motion 同时改写。
2. **插件按需、生命周期完整。** 显式注册实际使用的 GSAP 插件，按所选版本核对导出与许可，不沿用“收费插件必须购买 Club”的过时口径，也不把全部插件打进包。DOM 初始化放在客户端挂载后；用项目既有 cleanup 或 `gsap.context()`/`matchMedia()` 清理本组件动画、触发器与样式，不全局 kill 其他页面动画。React Strict Mode 重挂载、路由退出、刷新尺寸不得留下重复监听/时间轴。[React 官方指南](https://gsap.com/resources/React/)
3. **一个 Lenis 驱动循环。** 单用时选择 autoRaf 或自管 raf；接 GSAP ticker 时关闭额外 autoRaf/自管循环，ticker 秒数乘 `1000` 传入 `lenis.raf`，Lenis scroll 通知 ScrollTrigger.update。卸载移除自己添加的 ticker/listener 并 destroy Lenis。README 的 `lagSmoothing(0)` 会改全局 ticker 策略，不盲目粘贴到共享运行时；由项目动画所有者决定并检查其他动画。[Lenis 集成说明](https://github.com/darkroomengineering/lenis/blob/v1.3.27/README.md)
4. **尊重 reduced motion，不只改 CSS。** 已查 v1.3.27 的源码，`respectReducedMotion` 默认 true；偏好启用时滚动直接跟随、程序滚动即时定位，偏好读取可响应运行中变化。保留该行为，不能设置 false；它不会自动停掉 GSAP 或组件自身动画。GSAP 使用 [matchMedia](https://gsap.com/docs/v3/GSAP/gsap.matchMedia/) 或项目既有媒体状态，设定清晰的静态/简化状态并处理实时切换。旧锁定版本先核验，不把新 API 假定存在。
5. **嵌套滚动与导航要实测。** 弹窗、侧栏、代码区优先明确 `prevent` / `data-lenis-prevent` 范围；选择 `allowNestedScroll` 时注意其每事件检查 DOM 的成本。背景锁定不锁死弹窗滚动，关闭后恢复；检查触摸、滚轮、键盘、焦点滚入、锚点、返回历史与 hash。Lenis anchors 配置要显式决定，不把拦截点击当导航完成；不并用冲突的 CSS smooth-scroll/scroll-snap 策略。iframe wheel、iOS syncTouch 等受实际浏览器限制，不将 README 的帧率描述视为所有 Safari 的测量结果。
6. **复制源码仍需适配。** 逐个看依赖、客户端/SSR 边界、样式作用域、键盘/触摸、屏幕阅读与 reduced motion；不同组件可依赖 GSAP、Motion、Three.js 等，不能把“可复制”误当零依赖。只调整需要的组件，不整库搬运；开源交付尤其不能将组件作为可再分发素材包。
7. **无 JS 与低性能是设计状态，不是静默兜底。** 对内容型展示页，基础 HTML/SSR 中内容和链接应已可用，增强动画不得把核心内容永久隐藏；若产品本身必须 JS，则明确提示要求，不声称无 JS 可用。低性能时先量测并减少当前方案成本，不添加自动 UA 猜设备、换库或失败时悄悄切换渲染器。若需求选定低动效档，事先定义可见终态与切换方式；本次不编写任何降级代码。

## 最小 demo 验收方案（仅方案，未创建/安装/运行）

后续明确授权试验时：在项目外隔离的 React Web 演示页放两个内容区、一个锚点链接与一个可滚动的详情面板。仅接入一个 Lenis 实例、一张由 GSAP/ScrollTrigger 驱动的 transform 卡片、一个 React Bits **FadeContent TS-CSS** 内容块。两种动画使用不同元素；不引入其他背景、3D 或整套模板。React 只为这个三者联合试验选择，不要求已有非 React 项目迁移。

选择 [FadeContent 源文件](https://github.com/DavidHDev/react-bits/blob/4dc7b5b7772e1217c8fb8d2a7aa074302180e5b4/src/ts-default/Animations/FadeContent/FadeContent.tsx) 的理由：已查 import，复用 GSAP/ScrollTrigger，不另加动画引擎。只用普通 fade、无 blur/noise/scrub。源码当前初始 `visibility:hidden`，且仅在 effect 执行时取一次 reduced-motion；不能直接认定满足无 JS 或偏好实时切换要求。试验需让基础内容可见、仅在正常 motion 初始化成功后设置动画起态，并用既有媒体状态处理切换与 cleanup；这些是待做改造，未在此实现。不要让装饰完成回调提交业务结果。

| 检查 | 操作与通过条件 |
| --- | --- |
| 输入与滚动所有权 | 滚轮、触摸板、触摸、PageDown/方向键、拖动滚动条、嵌套面板、锚点、历史返回；不双重平滑、不抢嵌套滚动/焦点、不锁住页面。检查 DOM位置、触发区与视觉一致。 |
| 状态与回收 | 正反滚动、快慢拖动、resize、路由卸载/重挂载、Strict Mode；卡片往返正确、无重复 ticker/监听、控制台无错误。 |
| reduced motion | 分别在加载前设置 reduce、运行中双向切换；无平滑追赶、无大位移/循环/blur，内容与按钮始终可见可用，无重复初始化。 |
| 无 JS | 对该内容展示 demo 禁用 JS 后重载：HTML/SSR 内容、链接、原生滚动仍可用；不能只在 hydrated SPA 中检查动画关闭就声称通过。 |
| 低端设备帧时间 | 用同一构建、视口、DPR、滚动路径，对比基础页与三者组合；在实际目标低端手机上记录机型/系统/浏览器/刷新率，暖机后各做三轮约 30 秒滚动，记录帧时间 p50/p95、长帧及主线程工作。开发工具 CPU 节流仅作补充，不代表真实 GPU/设备。 |
| 性能通过条件 | 在实施前依目标刷新率设预算：例如目标60Hz时帧预算约16.7ms，这是试验目标非库保证；重点检查持续掉帧和相对基线退化、输入延迟、内容稳定。未达预算则减少实际成本并重测，不以平均 FPS 或换成静态截图掩盖问题。 |

## 核验来源与未采用项

- npm 元数据：[gsap/latest](https://registry.npmjs.org/gsap/latest)、[lenis/latest](https://registry.npmjs.org/lenis/latest)；Lenis [v1.3.27](https://github.com/darkroomengineering/lenis/releases/tag/v1.3.27) 与 [核心源码](https://github.com/darkroomengineering/lenis/blob/v1.3.27/packages/core/src/lenis.ts)。
- [React Bits 安装文档](https://reactbits.dev/get-started/installation)与上述固定提交源码/许可。免费库不代表 Pro、第三方字体/图片等采用同一许可。
- [归档 #424 source.txt](D:/rawle/Apps/LingTai/stations/archive-bot/knowledge/archive-book/entries/2026-11-08-three-web-skills-gsap-lenis-reactbits/source.txt)仅作为推荐线索，未复看视频/帧。未采用“网站都必须装三者”“装进 AI 就自动好看”、视频固定移动/旋转参数或“复制即生产可用”的宣传结论。

本次仅官网/仓库/API 与选定源码只读核验；未安装库/插件/MCP、未复制组件到项目或公共 skill、未生成 demo、未测帧率、未修改生产代码。后续使用时以实际锁定版本和当时许可为准。
