# UI 资源索引

适用：编写 UI 前按具体行为、目标框架寻找现成组件或交互参考；制作产品演示视频时寻找视频组件。
不适用：为追逐演示效果迁移框架、批量安装资源库，或把视频场景当作可操作产品界面。
许可：逐项、逐版本检查；公开预览、可复制源码与商用/再分发授权是不同事实。
安装状态：Stageshow 全局技能已安装（含上游 kit、示例及各自许可）；其余条目仅登记资源入口，不代表已安装。未向任何项目安装运行时依赖，未购买资源或复制文章媒体；上游示例资产不随 frontend-experience 公共包发布。

## 按用途检索

字阶、中文混排或动效字缺少合适方法时，查已安装 visual-set 的 [排版资源候选索引](../../visual-set/references/typography-resource-index.md)（#422，逐项许可与平台限制）。该索引也含文档/视频工具，按实际交付域路由，不全部作为前端依赖；独立分发缺少 visual-set 时不得声称已读取或已安装这些候选。

| 名称 / URL | 类型与适用场景 | 许可 / 付费边界 | 检索词 |
| --- | --- | --- | --- |
| [React Bits](https://reactbits.dev/) / [源码](https://github.com/DavidHDev/react-bits) | React/Next.js 动效组件源码，JS/TS 与 CSS/Tailwind 变体；按一个具体效果选择，见 [GSAP / Lenis / React Bits 选型与验收方案](gsap-lenis-react-bits.md)。 | 非纯 MIT：当次 LICENSE 为 MIT + Commons Clause，允许作为应用/网站组成部分商用，但限制组件本身（含合集/移植版）再分发。Pro、外部资产另查；CLI可改依赖，不自动安装。 | animated React、FadeContent、text animation、background、copy source |
| [Stageshow](https://github.com/benjitaylor/skills/tree/main/stageshow) | React 产品示意图、feature card、cursor demo、bento；见 [融合配方](stageshow-ui-demos.md)，不是生产控件或真实操作自动化。 | 源码 MIT；品牌图标、商标及示例媒体遵循 NOTICE 与逐项许可。全局技能已安装不等于项目具备 React/预览/拍摄依赖。 | faux UI、product illustration、still、cursor walkthrough、bento、film rehearsal |
| [Bencho](https://bencho.dev/) | React 交互组件与 micro-interactions；按 Hover / Press / Drag 等行为查按钮、上传、语音、时间选择、卡片、图表。以具体 live demo 研究手感，再核对源码是否可获取。 | 来源包提及 Get Pro；本次未取得完整许可条款，不认定可任意商用或再分发。组件、音效和社区作品分别核对权限；不能从可预览推导可复制。 | button press、hover、drag、upload dropzone、voice note、picker wheel、Bench |
| [SnapCN](https://snapcn.dev/) / [仓库](https://github.com/shadcn-labs/snapcn) | React / Remotion 视频组件注册表；文字动画、字幕、设备 mockup、完整场景，适合品牌视频、产品发布与社媒素材；不是通用网页控件库。 | [代码 MIT](https://raw.githubusercontent.com/shadcn-labs/snapcn/main/LICENSE)，保留版权/许可通知；字体、图片、音乐、品牌素材及 Remotion 自身许可另查。组件免费不等于整个制作/渲染链免费。 | text-reveal、captions、device frame、logo、product demo、Remotion、shadcn registry |
| [ReactDrops](https://reactdrops.dev/) | 单个 React 视觉组件、hero、产品卡片和 agent 状态视觉；细节见 [现有配方](reactdrops-component-patterns.md)。 | 自定义源码可用许可，非 MIT；成品集成与组件/模板再分发权限不同。复制前按现有配方核对所选版本及访问权限。 | Showcase Pointer、Refracted Text、Liquid Glass Orb、Fractal Glass |
| [Planes](https://useplanes.com/) | 归档中的 animated React / shadcn 组件候选；适合检索卡片、菜单、输入、旋钮等交互，再核实实际源文件与依赖。 | 归档记录免费/Pro 分层及组件再分发限制；本次未实时核实条款、价格或框架版本，不将归档价格当当前报价。 | Motion、Tailwind、Physical Knob、Command Palette、Swipe Card Deck、Liquid Headline |

## 最小复用流程

1. 先查项目已有组件，再查本索引与匹配的归档；按需求主动打开相关官方目录/组件页找候选，不要求每次遍历全部网站。已有组件足够时直接复用；网页无法访问时明确证据缺口，不宣称查过或复用成功。
2. 复制前检查具体源文件、依赖、许可、目标平台、键盘/触摸/reduced-motion 与真实数据契约。选择复用或最小改造；不适合时说明原因再写新实现，不为资源引入新框架。新增生产依赖仍需授权。
3. SnapCN 官方示例 `npx shadcn@latest add @snapcn/text-reveal` 仅供后续获授权集成：已有 React/Remotion 项目与 `components.json` 是前提；默认写入 `components/snap-cn/`，实际由配置决定。没有独立 snapcn 运行时包不代表安装器不改 `package.json` / lockfile；它可同时安装所需依赖，执行前检查所选 registry item，执行后检查变更。本次未运行命令。
4. 交互参考须在实际控件中验收，视频组件须在实际时间轴/导出成片中验收；来源页、源码与预览不能代替本项目可用性。音效不自动启用，保持产品静音/用户控制边界。

## 来源与核实范围（2026-11-01）

- 已读取 Bencho 官网目录，确认 React 交互分类；未操作 live demo，也未核实资源包所述 130 音效、Bench 画布参数或完整付费许可，不把这些数量/演示设置固化为功能承诺。
- 已读取 SnapCN 官网、仓库与 LICENSE：官网当前标示 **52** 组件，来稿 **42** 为旧快照；`snapcndev/snapcn` 当前重定向到 `shadcn-labs/snapcn`。数量会变化，不作为选型条件。
- ReactDrops 沿用已维护参考的证据边界；Planes 来源为 archive-book `2026-10-28-planes-animated-react-components-xhs/KNOWLEDGE.md`，本次仅阅读归档。使用时核对官方所选组件，不照搬旧价格、依赖版本或宣传效果。

<a id="design-reference-resources"></a>
## 按页面部位找设计参考与素材（2026-11-03 核验）

适用：设计方向已明确，但导航、首屏、页脚、CTA、风格映射或装饰素材仍缺一个具体参考。先问要解决什么，再打开匹配站点；不把八站遍历变成所有 UI 任务的前置流程。下表记录官方页面内容核验，不代表已经操作 demo、取得付费资源或完成目标项目验收。

| 来源 | 选型与落地场景 / 检索词 | 核验与复用边界 |
| --- | --- | --- |
| [Scrolltide](https://www.scrolltide.co/) | scroll-driven、cinematic、hero、3D、shader；寻找滚动站点的构图/时序参考，或按项目选择一个模板/组件候选。实现仍走本技能的 scroll-motion/video 与技术选型路线。 | 官网确有模板、提示词和部分源码交付，含免费与付费分层，并非全部开源。[条款](https://www.scrolltide.co/terms)区分个人/客户成品使用与模板、prompt、营销媒体再分发；不把所购内容复制进公共 skill。逐项确认权限、实际代码和依赖，不把宣传的 production-ready 当验收。 |
| [Navbar Gallery](https://www.navbar.gallery/) | navbar、mega menu、dropdown、sidebar、breadcrumbs；比较入口分组和导航层级。后台具体选型接 [菜单配方](dashboard-menu-patterns.md)。 | 官方目录可按导航类型找案例并访问原站；截图不证明键盘、触屏或折叠行为，不提供默认源码授权。 |
| [Footer Design](https://www.footer.design/) | footer、typographic、grid、animated；研究页尾信息层级、链接分组和收束节奏。 | 官网用途与口播所说“页脚库”吻合；归档音译不是域名证据。按实际法务/联系/导航内容适配，勿复制案例品牌或假链接。 |
| [CTA Gallery](https://www.cta.gallery/) | CTA、button、form、newsletter、pricing；比较行动文案、主次与表单上下文，不仅是“下单按钮”。 | 官网提供多类 CTA 参考，声明截图权利属原作者；不据被收录推断更高转化率，不搬运截图作自有作品。实际控件反馈接 [交互反馈配方](interaction-feedback-patterns.md)。 |
| [Refero Styles](https://styles.refero.design/) | DESIGN.md、design tokens、typography、spacing；把选定风格拆成可讨论的颜色/字阶/间距，映射到项目设计系统。 | 已打开 [Linear 示例](https://styles.refero.design/style/90ce5883-bb24-4466-93f7-801cd617b0d1)，有 DESIGN.md、CSS Variables、Tailwind v4 等入口。它是 Refero 对站点的风格资料，不等于品牌官方规范，也不等于已调用 Refero MCP；不因导出格式迁移框架或替换现有 tokens。 |
| [Supahero](https://supahero.io/) | hero、above-the-fold、首屏；研究标题、视觉主体、证明信息与主行动的相对位置。 | 官网明确为 hero section library，现标示属于 screensdesign。归档 `superhero.io` 当次实际返回投资交易网站，排除该地址；`supahero.io` 是用途吻合的候选纠正，尚未由原视频画面确证。不是默认可复制模板库。 |
| [3dicons](https://3dicons.co/) | 3D icon、onboarding、empty state、装饰插图；需要统一视角/材质的现成图标时考虑，不替代需要可读轮廓的功能图标。 | [V1 集合页](https://3dicons.co/collection/b68cf8-v1)明确标注 CC0，并列 Blender/FBX/PNG；官网同时存在 Pro。CC0 结论限已核实集合，不能外推全部付费素材/编辑服务。按目标选择静态渲染或模型，模型下载不等于适合直接用于实时渲染。 |

待核实：`glass.samasanjay.com`（玻璃质感 / glass）本轮网页读取失败，直接 HTTPS 请求报 SSL 连接错误，搜索未找到可信官方身份佐证。不判定永久失效，也不猜域名后安装或复制；保留为待核实来源，不列可用工具。若任务本身需要玻璃效果，使用既有 [技术选型中的玻璃材质路线](technology-selection.md)，与该站是否可用无关。

落地时只在现有任务记录中写清：选了哪个页面/素材、借鉴哪一项结构或行为、如何映射到项目 tokens、哪些权利或运行表现尚未确认。参考截图不代替原站交互观察，更不代替本项目目标尺寸与输入方式验收。

<a id="contract-led-delivery"></a>
## Fable Design：共享契约与验收方法候选

检索词：Fable Design、fable-design、共享契约、section ownership、CONTRACT、FAN-OUT、PORTÃO、JUÍZO。适合从零制作或大幅改版的多区块页面，尤其已决定分工且存在共享样式/接口冲突时；不为单按钮修复增加流程。

核验对象是 [ustoppble/fable-design](https://github.com/ustoppble/fable-design)，当次 API 返回 7 stars、未声明许可证；审阅版本为 [`dc6a9ba`](https://github.com/ustoppble/fable-design/commit/dc6a9ba14bb97367dffccbfb98b07b36a52cde96)。视频口播只描述一般设计规范，封面也未给仓库地址：主题相似不构成同款确认。这里只记相关候选，不安装、不复制源码、模板或原样规则，也不把“公开仓库”写成已获开源许可。

其 [README](https://github.com/ustoppble/fable-design/blob/dc6a9ba14bb97367dffccbfb98b07b36a52cde96/README.md) / SKILL / 模板描述共享契约→六执行者→脚本门禁→截图判断；[`check.mjs`](https://github.com/ustoppble/fable-design/blob/dc6a9ba14bb97367dffccbfb98b07b36a52cde96/portao/check.mjs)确有 0–17 共 18 项检查。流程说明不是已经运行的调度器，也不能证明任一项目经过该流程。未执行这些脚本。

只将以下三点独立整理为对现有工作流的补充，不搬运上游配方：

1. **共享部分先跑通。** 已需分工时，先验证现有共享 shell、tokens、数据接口与动画所有权能共同编译/运行；各贡献者负责边界明确的区块，不能各自重造全局样式或滚动引擎。只补当前项目需要的契约，不创建固定六段页面或多余框架。
2. **把声明变成可观察验收。** 依赖安装、源码 import、截图文件存在，各自只证明窄事实；需检查目标页实际呈现了所需内容和行为。上游的“3D”检查主要搜索 import/shader 字串，reduced-motion 检查只要求部分标题/正文样式可见，不能把脚本绿灯当成真实 3D 或完整减少动态效果验收。沿用本技能实际运行验收，不引入新的签名/审计流程。
3. **按失败层修复。** 区分共享接口、局部区块、运行结果和测量脚本自身的问题，把具体失败交回相应责任处；自动检查之后仍检查真实画面与主任务，不为追满分修改产品需求。作者自报分数及变化中的指标不能作独立、同预算或普遍能力提升证明。

不吸收为默认要求：固定六个代理/六段页面、特定模型、强制虚拟滚动、倒计时 preloader、3D/shader、颜色数量/字阶比、整段反色、统一帧率门槛或专属 DOM 标记。它们是该候选的配方约定，不覆盖项目设计系统、平台正确性或本技能现有技术选型。

来源：archive-book `2026-11-02-fable-design-frontend-skill-xhs` 与 `2026-11-02-8-design-websites-xhs` 的 KNOWLEDGE/source；本轮另查上述官方页面、候选 README/SKILL/模板与 checker，并查看第一条封面。未逐帧复核两段视频、未取得付费内容或运行上游检查；域名纠正与无法确认项如上分别记录。
