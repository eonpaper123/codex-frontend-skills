# Experience-led technology selection

Use this when a rendering, interaction, animation, sensing, or delivery-layer choice is actually needed. These are capability boundaries, not a package installation list. Check current official documentation for the chosen runtime's APIs, licensing, platform support, and deployment constraints before relying on them.

## Choose the target surface first

- **Web:** use semantic HTML/CSS/SVG for content, forms, accessible controls, and search-visible pages. Graphics layers must coexist with the product's navigable interface when both are required.
- **Mobile/native:** select native UI or the project's cross-platform runtime against gestures, lifecycle, accessibility, device integration, and delivery requirements. Do not apply web marketing-page rules to app flows.
- **Mini programs:** work within the actual platform's component, canvas, packaging, permission, and device constraints; use its installed development tools and verify on the intended surface.
- **Desktop:** account for windowing, keyboard workflows, OS integration, input devices, packaging, and the existing desktop runtime. Consider GPUIX only for a new native GPU-rendered React/Solid surface that can accept GPUI JSX/API and pre-1.0 constraints; its browser build is a separate Wasm/WebGPU-WebGL2 delivery, not the meaning of its desktop “no webview” claim.
- **Engine-led real-time 2D/3D:** consider Unity when the experience benefits from its scene, asset, interaction, and build workflow. Do not assume an Editor, license, build target, CLI, or MCP connection exists. Verify the required runtime and a real scene/test/build before claiming the toolchain works. Do not introduce an engine merely to animate conventional controls.

## Choose only the layers that serve the experience

| Capability needed | Candidate and boundary |
| --- | --- |
| Simple local UI transitions | Native CSS or Web Animations on web; corresponding native animation APIs on native surfaces. |
| OTP, verification-code, PIN, or short segmented-input feedback | Semantic form controls plus CSS and the Web Animations API. CSS owns resting, focus, error, and reduced-motion states; WAAPI owns interruptible fan/stagger and edge-lap effects. No new runtime dependency is needed. |
| React state, layout, presence, and gestures | Motion when it fits the React project. Do not impose React APIs on Vue/Svelte/native code. |
| Precisely sequenced timelines, scroll choreography, or coordinated DOM/SVG/canvas/3D animation | GSAP. Assign ownership of animated properties and lifecycle cleanup; use intentional sequences rather than motion for its own sake. |
| Scroll-driven narrative with generated keyframes/video, product transformations, or pointer-controlled media | `oil-motion` for concept contract, storyboard, Pilot, media budgeting/compilation, runtime mapping, and QA. External generation remains a separately authorized operation. |
| Designer-authored interactive vector assets | Rive when artboards and state machines are the appropriate asset/behavior workflow; verify the target runtime. |
| Stateful morphs between stroke-based icons | Morphicons via the installed skill and the target framework's integration. Preserve accessible button state and reduced-motion behavior. |
| Motion inside one Lucide-style icon in React | Add only the chosen [Lucide Animated](https://github.com/pqoqubbw/icons) shadcn registry item, for example `npx shadcn@latest add "https://lucide-animated.com/r/activity.json"`. `@lucide-animated/<icon>` is a registry name, not an npm package. Inspect the exact component/export; it brings `motion` and expects registry conventions such as `@/lib/utils`. Confirm a new production dependency before adding it. Component code is MIT and retains its notice; the README permits personal/commercial component use but says the supplied tutorials/demos are available as-is and may not be redistributed or resold, so do not treat those materials as redistributable project assets. Add focus/touch/reduced-motion behavior beyond hover-only defaults. Use Morphicons instead when the requirement is a stateful stroke-glyph morph. |
| Interactive 3D scenes, viewers, cameras, lighting, and materials | Three.js; React Three Fiber when React scene composition improves the implementation. Use `3dviz-pro-max` for a grounded scene/explainer workflow and `img2threejs` for suitable reference-image-to-procedural-model work. |
| Playable browser 3D game | Three.js or the project's existing Three.js wrapper, with a game-state/simulation layer, input actions, camera, HUD, audio and an explicit QA seam. Prove one complete loop before content expansion. React may compose UI/scene structure but should not own every simulation sample. The external `threejs-game-skills` pack is an optional workflow/scaffold source, not a runtime requirement or proof of tests. |
| Generated game model, concept/texture, or audio asset | An explicitly selected provider pipeline such as Tripo, Gemini, or ElevenLabs only with authorization, credentials, current usage-rights review, provenance, and runtime-budget checks. Core Three.js gameplay and procedural/local assets do not require those keys. Generated meshes remain subject to scale/pivot/material/topology, animation/rig, loading, visual, and license acceptance. |
| High-volume interactive 2D graphics or sprite-heavy scenes | PixiJS when DOM/SVG is no longer the appropriate rendering model. |
| Low-level GPU rendering, custom pipelines, or compute | WebGL/WebGPU only when direct control is justified; otherwise select a suitable engine. Verify browser/device support for the chosen backend. For a WebGPU-specific workload, consult [typed WGSL and vgpu engineering patterns](webgpu-shader-notes.md); this is an optional candidate, not an installed runtime or a reason to replace an existing renderer. |
| Custom GPU materials, deformation, particles, simulation, or post-processing | Shaders when standard materials cannot express the goal. Match the language/abstraction to the selected engine and backend. |
| On-device perception of camera/image/audio/text input | MediaPipe Tasks when its current task and target-platform support match. Treat sensors and biometric-like inputs as privacy-sensitive boundaries; design consent and data handling before integration. |
| Browser-based 2D rigid bodies, collisions, or constraints | Matter.js. For 3D physics choose a runtime-compatible 3D engine, not Matter.js. |
| Agent-editable vector canvas, `.fig` conversion, or design-to-code handoff | [OpenPencil](https://github.com/ZSeven-W/openpencil) (MIT) when an editable JSON-based `.op` artifact, CLI/MCP canvas operations, or repeated frame/code export serves the workflow. Its implemented generators cover React, Vue, Svelte, HTML, Flutter, SwiftUI, Jetpack Compose, and React Native, but every output remains a scaffold requiring target-runtime review. |

<a id="webmotion-six-2365"></a>
### 网页视觉与动效资源选型（WEBMOTION-6-2365）

用于把“网页有质感 / aesthetic web”拆成明确效果和候选实现；这是选型参考，不是安装清单，也不将源码公开等同于宽松开源许可。星数仅保留档案bot提供的 2026-11-23 快照，未重新精确计数，不代表质量、兼容性或授权。

| 场景 / 想要的效果 | 库与使用边界 | 仓库 | 归档星数 | 许可与取用条件 |
| --- | --- | --- | --- | --- |
| 可自由探索的沉浸式 3D 网站 | React Three Fiber：React 的 Three.js 渲染层；需自行完成场景、镜头、导航和输入，不是整站模板，不为它迁移非 React 项目。 | [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) | 33,882 | [MIT](https://github.com/pmndrs/react-three-fiber/blob/master/LICENSE)，保留版权/许可通知；模型与贴图另核。 |
| 文字、按钮、鼠标交互 | React Bits：按具体效果选源码变体，依赖和可访问性逐件检查；复用 [已有 React Bits 指引](gsap-lenis-react-bits.md)。 | [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) · [Demo](https://reactbits.dev/) | 52,489 | 自定义许可（Other）：[MIT + Commons Clause](https://github.com/DavidHDev/react-bits/blob/main/LICENSE.md)，不是纯 MIT；**商用前读条款或联系作者**，尤其核组件、工具和导出物单独再分发限制。 |
| 液态金属 LOGO | Liquid Logo：Logo 材质效果/示例应用候选，保留标志识别性；不能把同组织的其他库许可套给它。 | [paper-design/liquid-logo](https://github.com/paper-design/liquid-logo) · [Demo](https://liquid.paper.design/) | 1,498 | 自定义许可（Other）：[PolyForm Shield 1.0.0](https://github.com/paper-design/liquid-logo/blob/main/LICENSE)，含竞争用途限制；**商用前读条款或联系作者**。 |
| 水晶玻璃界面 | Liquid Glass JS：WebGL 玻璃组件源码候选；先按 [玻璃机制](#select-glass-materials-by-mechanism) 判断是否需要折射。 | [dashersw/liquid-glass-js](https://github.com/dashersw/liquid-glass-js) | 1,845 | [MIT](https://github.com/dashersw/liquid-glass-js/blob/main/LICENSE)，保留通知；源码许可不证明成熟度或跨浏览器可用。 |
| 颜色流动的艺术背景 | ShaderGradient：React/Framer 等对应入口的渐变渲染候选；核所用包与 peer dependencies，背景不能压过正文。 | [ruucm/shadergradient](https://github.com/ruucm/shadergradient) · [Demo](https://shadergradient.co/) | 3,235 | 归档记“无 License 文件”，当前根目录未见独立 LICENSE，但 [README 声明 MIT](https://github.com/ruucm/shadergradient#license)；**商用前读条款或联系作者**，核采用版本/包的完整授权，不能据缺文件断言完全未授权，也不把一句声明当全包许可已验收。 |
| 零依赖 canvas shader、纹理/遮罩特效 | Paper Shaders：原生 JS 核心与 React 适配分开选；“零依赖”是核心定位，不代表无 GPU 成本或任意框架即插即用。 | [paper-design/shaders](https://github.com/paper-design/shaders) · [Demo](https://shaders.paper.design/) | 4,007 | [Apache-2.0](https://github.com/paper-design/shaders/blob/main/LICENSE)，分发时遵守 LICENSE / NOTICE 等条件；不扩展为 Liquid Logo 的许可。 |

**多库编排：**先从简报确定 1–2 个 hero 效果（例如一个 3D 主体加一个局部文字交互），不是至少要两个，更不是六件套全上。每个效果说明它服务的内容、触发、受控对象与静止终态；沿用项目框架、品牌色和组件，CSS/SVG 足够时不引库。避免两个引擎争同一属性/滚动进度，给渲染循环和生命周期明确归属；动效不能破坏键盘/触摸、焦点、文字对比或 reduced-motion 状态。实际集成再测目标设备帧时间和资源预算，选型本身不证明性能。

**能力核对：**Liquid Glass JS 当前 README 仍把 npm 打包、React/Vue 封装、无障碍与移动触摸优化列在 roadmap，不能沿用归档“全部可 npm/React 接入”的说法。React Bits 现许可还覆盖工具/声音及其导出物的单独销售或再分发限制，实际取用时读当前条款；原有固定提交指引保留其历史范围。Paper Shaders 与 Liquid Logo 的用途和许可分别判断。

来源：[档案 #487](D:/rawle/Apps/LingTai/stations/archive-bot/knowledge/archive-book/entries/2026-11-23-web-animation-6-open-source-xhs/KNOWLEDGE.md)，@恒瑞的人生实验室。2026-11-23 读取归档并核对六个官方仓库及上述许可页面；未观看演示、安装依赖、构建、复制组件到项目或修改生产代码。后续落地以实际锁定版本、许可与目标运行结果为准。

<a id="card-carousel-selection"></a>
### 卡片轮播选型 / Card carousel selection

先确定用户在欣赏、顺序浏览还是查找/比较，再选择形态；沿用项目已有组件、渲染栈和上层 stateful-motion 手势结算规则。

| 任务与内容 | 选型与边界 |
| --- | --- |
| 作品集、图库、产品主视觉；图片为主，远近层次本身服务展示 | 环形景深是候选，选定后读已安装的 [kubai-ring-cards](../../kubai-ring-cards/SKILL.md)。需要足够展示空间和目标设备实测；不把效果挤进密集信息区。任务书的 ≤22 张是示例工作量，22 不是硬上限。 |
| 一组推荐、同类图片或逐项浏览；顺序和清晰文字比空间戏剧性重要 | 普通横向滑动/轮播，保留清楚的前后关系与非拖动导航；优先复用已有组件，不为此引入环形渲染器。 |
| 精确查找、筛选、多项比较，尤其价格/规格与后台密集信息 | 网格、列表或比较表。任务书的 >30 张提示重新评估浏览成本，不是一个自动换布局阈值。 |

环形的视觉排列不等于逻辑阅读必须非线性。若选环形，仍提供稳定的项目顺序、可读名称/当前项、前后导航、可键盘操作的环内/环外切换及参数控件；屏幕阅读器不能落入不可见卡片的重复副本。需要线性查找时优先普通布局，但不将键盘或读屏用户排除在环形方案外。若产品另有自动轮播，提供停止/恢复并按焦点与悬停暂停；参照 [WAI carousel pattern](https://www.w3.org/WAI/ARIA/apg/patterns/carousel/)，不是只给调参面板键盘支持。

#### 任务书参数表（原文存照）

以下完整保留 2026-11-20 任务书的默认值与调参描述，作为源演示复刻起点；实施时同时采用紧随其后的核对说明，不把示例边界当所有项目的规范。

| 项 | 默认值 | 调参含义 |
|---|---|---|
| 环内透视 | 860px | 改小→画面立马变“扁”，不要低于 600px |
| 环外透视 | 1500px | 同上，与环内要拉开差异 |
| 玻璃边 | 两侧各 160px，色散 25% | 玻璃边太宽会吃掉卡片内容 |
| 环外景深 | 最大模糊 14px，远处淡化 50% | 模糊>20px 会看不清；淡化<35% 层次不够 |
| 卡片 | 180×300px，间距 18px，共 22 张 | 张数上限 22 是节奏而非硬限 |
| 流速 | 20% | 渐变流动速度，太快抢注意力 |
| 连续圆角 | 32px | 环形排列时圆角要跟着曲率连续 |

**核对后的执行口径：**

- 表中“透视改小变扁”方向有误：已装技能的投影为 `P/(P-z)`，在相同有效深度下减小 P 会增强近大远小，增大 P 才更平缓；与 [MDN perspective](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/perspective#description) 一致。600px 是源面板下界，不是平台通用安全值；保留技能的近眼裁剪并按实际画幅检查，不保证任意尺寸都可见五张。
- 20px、35%、22 张等是任务书的视觉提醒，不是可读性/性能定律。远处淡化 50% 在源技能里是向页面背景混色，不直接等同于 alpha=0.5；原白底混白做法用于其他主题时需重新验收。32px 是源连续圆角半径，不是让卡片轮廓随环半径任意形变。
- 面板按源技能命名核对：Inside 为 Perspective、Glass rim、Dispersion、Flow、Corner；Outside 为 Perspective、Depth blur、Far fade、Flow、Corner。每个视图五项、合计七类控制，Perspective 有两套默认；下方原清单“六项”计数不一致，不据此编造控件。面板放置/可见性按实际任务决定，不强制暴露给所有产品用户。

#### 实现要点与交付边界

- 同一组卡片用有符号曲率切换环内/环外，并连续经过展开状态，保留卡片身份；不重建两套组件或瞬切普通动效。沿用源技能的弯曲、惯性、吸附及新手势中断旧运动契约。
- 玻璃边的完整效果按源技能先渲染卡片纹理，再做边缘采样位移与色散；clip/mask 只约束区域，本身不产生折射。检查没有折返、重复卡片或缝隙，色散不损害内容辨识。
- 环外从中间清晰向两侧/远处增加模糊并淡化；源技能在像素采样中处理边缘覆盖、图片 mipmap 与细节，不用覆盖在运动内容上的 backdrop blur 冒充同等效果。保持裁切余量，避免闪烁或硬边。
- 翻面从中间向两侧展开并可反向/中断，背面图片方向正确。任务书的 40–80ms 是 stagger 调节示例；源技能实际是 1800ms 总进度加按弧距的非线性 lag，两者不是同一时序算法，不把两套延迟叠加。
- 按本任务的 reduced-motion 意图关闭流体运动与翻面，直接呈现清晰静态状态；仍可切换视图和访问卡片内容。源技能的短滑动上限不意味着还必须播放滑动，也不授权缺 GPU 时自动换成简化 CSS 版本。
- 普通布局变换优先使用现有 transform/opacity 路径；完整流体/景深依所选 GPU 管线更新，不能把“避免每帧重算滤镜”解释成冻结必要动画。只用现有栈；测实际设备、画幅与像素密度，不把作者的 60fps 描述当本机结果。低于清单目标时定位瓶颈，在已授权调参范围内试减模糊并复测，不加入自动降质策略。

#### 验收清单（任务书原文，保留未勾选状态）

用于选择了源演示复刻目标后的自检，五张、22 张、14px/50% 等对应上述默认构图；其他画幅/内容按已选设计验收，不将它们强加给普通横滑或网格。

- [ ] 环内一屏恰好可见 **5 张**；两侧卡片明显更大更近
- [ ] 环内→环外切换时整排卡片平滑弯曲，无跳帧、无瞬切
- [ ] 环外正中清晰，两侧与后排按距离递减模糊，最远 14px / 淡化 50%
- [ ] 翻面从中间向两侧依次发生，stagger 可观察到
- [ ] 所有六项参数可在面板实时调节，且不影响布局稳定性
- [ ] `prefers-reduced-motion` 下降级正常
- [ ] 卡片数 22 时帧率稳定（目标 60fps，低于 45fps 要降模糊半径）

清单原句“按距离递减模糊”与源技能冲突，实际应随远离焦点增加模糊、降低清晰度；“六项”按上面的命名控件核对。普通动效下检验平滑弯曲，reduced motion 下检验直接到达清晰状态，二者分别验收。补查真实键盘/读屏/触摸、明暗主题、当前项和焦点、连续中断、图片正反方向、无玻璃重复与无景深闪烁；滑块实时更新/重置不破坏布局。

来源：[Rawle 任务书](D:/rawle/Apps/LingTai/stations/archive-bot/work/codex_msg_ringcards_2325.md)与已装技能，2026-11-20 核对。这里只融合选型参考与源清单，没有安装依赖、修改生产代码或实测原演示。`kubai-message-bubbles` 属于聊天气泡材质/动效，与轮播选型无直接关系，不作为本方案依赖或调用前提。

### 3D asset creation, viewing, and delivery

Keep creation, display, and handoff as separate boundary decisions:

- **Creation route:** `img2threejs`-style work reconstructs editable Three.js assets from reference images; a generative provider (e.g. Tripo) targets a usable mesh with optional auto-rigging/animation and engine exports (FBX/GLB). Choose by how much post-generation editability the target needs, not by provider fashion. Provider defaults, view counts, quality tiers, and polygon caps change between versions, so read the provider's current official limits instead of copying one tutorial's numbers.
- **Reference consistency:** choose from what the target can express programmatically, required editability, shape complexity, and the availability and consistency of real multiview evidence. Neither procedural reconstruction nor a generative mesh guarantees fidelity. A multiview route still needs mutually consistent views — same subject, proportions, palette, and pose — and one view cannot resolve hidden sides, so supply missing angles and validate the resulting model against them.
- **Pose and rigging:** read the selected rigger or API's current input contract before creating the asset. Some require or benefit from a T-pose or A-pose with limbs clear, and the target animation set may impose a skeleton or rest pose; use those actual requirements rather than a universal pose rule. A DCC workflow can re-pose, rebuild, or rebind later, but that may require redoing skinning and weights, so treat pose mismatch as rework cost rather than impossibility.
- **Whole vs parts:** choose partitioning from deformation, authoring/swapping, material, draw-call, and culling needs. Static geometry may be merged when those budgets support it; animation does not automatically require separate objects, because a continuous skinned mesh can deform, while independently moving rigid parts may need their own hierarchy.
- **Topology and budget:** derive density and topology from the target runtime instead of a universal polygon count — the lightest glTF/GLB that holds the shape for web/AR, the engine's own conventions for games, a watertight mesh for print — and treat any single “good” triangle count or decimation limit as tool- and version-specific.
- **Delivery layer:** [model-viewer](https://modelviewer.dev/) is a display/interaction layer for glTF/GLB, not an authoring tool. On the web it renders glTF/GLB only; a USDZ-only source shows no model, because USDZ belongs to AR Quick Look rather than web display. It loads DRACO, KTX2/Basis, and Meshopt compressed glTF through decoders that load on demand, so weigh decoder size against the file savings. It plays glTF animations (`autoplay`, `animation-name`, speed, crossfade, simultaneous clips), supports posters and capture of the current render to a canvas/blob image (`idealAspect` for a poster-matched aspect), and hands off to AR — WebXR (default; needs HTTPS and `xr-spatial-tracking`), Scene Viewer, or Quick Look with auto-generated USDZ; use `ios-src` (`.usdz`/`.reality`) when the auto-generated USDZ is not adequate, and note that auto-generated USDZ does not support animations yet. It scales render resolution to hold frame rate; decide whether auto-rotation is affordable from measured frame time on target devices rather than disabling it from model complexity alone. It complements rather than replaces img2threejs-style procedural reconstruction: authoring vs shipping.

### Choose a 3D production route

- Use `3dviz-pro-max` when the deliverable is an authored scene, explainer, spatial puzzle, or interactive model whose subject, representation, camera, materials, and behavior need to agree. Search its catalog only for the unresolved decision, copy any selected scaffold or kit into the project before installing project dependencies, and inspect real frames. A valid skill or successful catalog query proves discovery, not rendering or visual quality.
- Use `img2threejs` when one object or character reference should become editable procedural Three.js geometry. Use an existing licensed mesh or the project's asset pipeline when it already fits better.
- Consider [Image Blaster](https://github.com/neilsonnn/image-blaster) when the input is one scene photograph and the intended upstream result is a layered world: a static Gaussian-splat environment (`.spz`), separately addressable object meshes (`.glb`/`.obj`), and ambient or event sound (`.mp3`). Keep stable object IDs, coordinate frame, world scale, units, origins, and asset provenance in one manifest before parallelizing independent object or audio work. A splat is appearance data, not collision, navigation, occlusion, or semantic truth; author and verify the geometry or proxies those behaviors need.
- Image Blaster is an MIT-licensed Claude skillset, not an installed Codex runtime. Its documented full generation path uses World Labs and FAL services and named image, mesh, world, and sound models. Repository licensing does not establish provider cost, input privacy, or generated-output rights. Call a selected provider only with explicit authorization, configured credentials, and current terms; otherwise stop at scene decomposition, the asset contract, prompts, and integration skeleton. The project's “under five minutes” statement is a project claim, not a delivery estimate or acceptance result.
- On integration, load the real target scene and inspect registration between splat and meshes, scale and pivots, depth/occlusion, collider and navigation ownership, PBR and lighting consistency, audio loop/event binding, load size, frame time, input, and accessible DOM/native controls. Separate assets produced from frames actually observed. The archived study is at `D:\rawle\Apps\LingTai\stations\archive-bot\knowledge\archive-book\entries\2026-10-07-image-blaster-xhs` (search: `Image Blaster`, `image-to-world`, `Gaussian splat`, `.spz`, `图生3D`).

### Select glass materials by mechanism

Use the target surface's material model rather than treating every translucent panel as the same effect:

| Desired mechanism | Preferred route and boundary |
| --- | --- |
| Native frosted/vibrant surface | Use the current platform's material or vibrancy API inside its existing UI stack. Verify appearance against real window content, active/inactive state, light/dark mode, increased contrast, and reduced-transparency settings; another platform's glass language is not a migration reason. |
| Web glassmorphism or frosted layer | Use a controlled translucent fill, `backdrop-filter` blur where the target browser supports it, restrained border/highlight and inner/outer shadow or gradient. Keep the effect local and test scrolling/compositing cost; backdrop blur softens pixels behind the element but does not refract them. |
| Actual liquid edge or refraction | Use a defined distortion/displacement mechanism in the selected native renderer, SVG/filter pipeline, canvas, WebGL/WebGPU, or shader stack. State what bends, its displacement bounds, and who owns motion. Do not label plain blur or a scaled backdrop as physical refraction. |
| Figma direction or simulation | Layer blur, mask/distortion, highlight, and text to communicate the intended material, then reselect the mechanism for the real runtime. A convincing design-file stack is not runtime proof. |

- Use blur to establish depth only when foreground content stays sharp and the background has enough structure to reveal separation. Avoid nested glass surfaces that compound blur and transparency; spacing, solid grouping, and hierarchy still carry the interface. In dashboards, alerts, freshness, live state, data and actions outrank glass—see [dashboard composition](dashboard-composition.md).
- Derive tint, opacity, border luminance, shadow, noise and type treatment from the actual background and contrast requirements. Archived Figma demonstrations include blur around `40–60`, a `20%` white fill, a `0 8 24 / 15%` shadow, dual blur around `20 + 80`, and a separate `1%`-fill liquid-glass stack with radial strokes and multiple inner shadows. These are specimen readings, not defaults or a requirement to reproduce every layer.
- If foreground ink or glass luminance adapts to the content underneath, define and test that mapping across real extremes; never let moving imagery make text, focus, charts, or status illegible. Prefer a controlled surface/tint when reliable sampling is unavailable. Treat reduced transparency as a designed more-opaque state and keep content hierarchy intact.
- Route scroll-owned edge highlight, luminance, and distortion through [the existing Liquid Glass motion vocabulary](motion-description-vocabulary.md#液态玻璃栏--liquid-glass). Give each animated property one owner, keep reverse motion coherent, and provide a composed reduced-motion still rather than making readability depend on movement.
- Inspect real light/dark backgrounds, focus and interaction states, platform accessibility preferences, clipping at rounded corners, scrolling, resize, and target-device frame time. The archived collection is at `D:\rawle\Apps\LingTai\stations\archive-bot\knowledge\archive-book\entries\2026-10-09-liquid-glass-collection` (search: `Liquid Glass`, `liquidglass`, `glassmorphism`, `frosted glass`, `毛玻璃`, `Depth Rhythm`).

### Select OpenPencil, Figma, or direct code

- Use OpenPencil for a versionable agent-editable canvas, `.fig` conversion, headless/batch canvas work, or repeatable multi-target handoff when the actual `op` binary or MCP surface is available. This selection refers to `ZSeven-W/openpencil` / `op.zseven.tech`, not the separate project at `openpencil.dev`.
- Keep Figma when the organization depends on its shared component libraries, comments, prototypes, permissions, plugins, or established review flow. A supported `.fig` importer does not prove lossless parity or round-trip editing.
- Prefer direct code when an established product implementation is already the source of truth, the requested change is bounded, or semantics, responsive runtime behavior, data, and application state matter more than an intermediate canvas artifact.
- Before writes, verify the selected surface: on the CLI path run `op status` and `op tools`; on a direct MCP path use equivalent connection/ping, tool discovery, and read-only layout calls without requiring a CLI binary. Inspect the target file and layout when one already exists; for a new draft, use an explicitly chosen blank document after readiness passes. Do not hard-code the default port as proof of availability. After authorized edits, export the affected frame/page or chosen code target and inspect it in the real target runtime; code generation is not production acceptance.
- Treat provider-backed AI as a separate data and authorization boundary. A local `.op` document and deterministic MCP operations do not imply that prompts/assets remain local or authorize a configured provider call.

### Evaluate GPUIX as a pre-1.0 candidate

[GPUIX](https://github.com/remorses/gpuix) (Apache-2.0) batches React/Solid mutations into a Rust `RetainedTree` that GPUI rebuilds and paints through Metal, DirectX, or Vulkan; layout, text, and input are GPUI elements rather than DOM. Keep the selection bounded:

- exact-pin the selected adapter (`@gpuix/react` or `@gpuix/solid`) and `@gpuix/native` as direct dependencies and upgrade them together; `@gpuix/cli` publishes independently and is not part of that lockstep pair;
- prove the real target OS, input, text, accessibility, automation, packaging, and update path with a runnable spike; advertised platform support is not local acceptance, and at the 2026-09-24 official snapshot Linux lacks the headless test renderer used on the other native targets;
- evaluate the browser path separately: it needs Wasm plus matching tooling, cross-origin isolation headers, and observed WebGPU or WebGL2 behavior; a working native build proves none of those conditions;
- preserve Electron or Tauri when the product depends on DOM/webview compatibility or its established packaging and integrations. GPUIX is not an automatic migration or superiority claim.

## Implement continuity-driven interaction

- Use the target framework's shared-layout support, native layout-animation APIs, or a FLIP-style measurement when an object keeps its identity while position, size, or radius changes. Keep stable keys/identity and animate one rendered object rather than swapping two complete layouts.
- Keep high-frequency pointer, drag, scroll, tilt, and highlight values in animation/runtime values or the platform gesture system. Commit application state at meaningful transitions; do not rerender the whole component tree for every input sample.
- Model multi-stage interactions as explicit states and transitions. Timelines may orchestrate ordered phases, but semantic state owns pending, success, selection, commit, and cancel. Cleanup or cancel animation work when the component leaves or a new transition supersedes it.
- Assign each animated property to one owner. GSAP, Motion, CSS/native animation, Rive, Three.js, and gesture code may cooperate across separate layers, but two systems must not independently write the same property.
- Use ordinary transforms, perspective, masks/clipping, gradients, SVG path drawing, and spring/layout APIs before reaching for a canvas, shader, physics engine, or 3D engine. Select a heavier renderer only when the experience actually needs its capability.

## Select advanced interaction techniques

Map a named technique from the [Advanced Interaction Techniques（高级交互十式）](../SKILL.md#advanced-interaction-techniques) table to the lightest layer that preserves it, then implement from the recorded reference parameters instead of guessing thresholds. For a single-loop participatory site, also read [Design playable, shareable micro-sites](../SKILL.md#playable-shareable-micro-sites): its sample is a visual/play-loop reference, not a technology or engagement claim.

| Technique | Preferred layer and boundary |
| --- | --- |
| FAN, PARABOLA, COLLAPSE | CSS transforms and `transform-origin`, or WAAPI / scroll-linked CSS properties when scroll drives them. Use independent channels or a supported motion path for a genuine curve; one owner per property. Derive geometry such as `(W - W * S) / 2` from measured size. |
| INERTIA, SHEET, STICKY | Platform gesture recognizer or Pointer Events plus one `requestAnimationFrame` loop holding velocity/displacement in animation values. Integrate decay against elapsed time, keep inertia and snap ordered, and commit sheet/sticky state at the stated threshold. |
| REORDER, FLIP | Measured FLIP/shared-layout with `transform`; preserve stable keys and focus order during drag, commit the logical/semantic order afterward, and release an inverted FLIP state only after the target runtime has committed it. |
| STROKE | Pointer Events with `getCoalescedEvents` where supported and a canvas or SVG path; sample in the event handler, keep geometry/rendering in one loop, and clamp calculated width to a positive range. |
| 页面转场 (page transition) | The platform's view/page-transition API or two layered surfaces with coordinated outgoing recession/dimming and incoming motion. Define the source/destination geometry, coverage/commit point, focus transfer, reverse/interruption behavior, and reduced-motion state rather than freezing the old surface as an unrelated sticker. |

These map onto the continuity rules above and do not justify a new runtime dependency. Preserve follow/threshold/snap for drag, selection, and release-settlement interactions; for click/stroke/page transitions verify their actual trigger, path or feedback, terminal state, reverse/interruption behavior, and designed reduced-motion state.

## Select OTP and segmented-input motion

Default to native form controls, CSS, and WAAPI. Let the framework own code value, validation state, and the verification request; do not rerender on animation samples. Let CSS own stable visual states and `prefers-reduced-motion`, and give WAAPI exclusive ownership of transient transforms so paste, autofill, correction, and unmount can cancel or retarget cleanly.

Use an SVG outline only as a decorative per-slot layer. A `rect` normalized with `pathLength="1"` makes one edge lap straightforward with dash values while leaving the input, label, focus, status, and submit behavior in ordinary DOM semantics. Do not add GSAP, Motion, canvas, or a component package solely for this recipe; reuse an existing project runtime only when it already owns the same interaction layer without property conflicts.

## Select scroll-driven motion and delivery

For GSAP timelines, Lenis smooth scrolling or React Bits source candidates, read [the dependency-selection and minimal-demo note](gsap-lenis-react-bits.md). Choose each independently; it records verified license/version boundaries, one-loop ownership, reduced-motion and nested-scroll checks, and an unexecuted validation plan—not a mandatory stack or installed capability.

Choose the lightest layer that can preserve the intended change:

| Experience | Layer and boundary |
| --- | --- |
| Text, layout, opacity, transforms, masks, or SVG drawing tied to scroll | Native scroll-driven CSS where the project/browser target supports it, or the existing animation layer. Use GSAP for coordinated multi-stage choreography; keep semantic state outside the timeline. |
| Pre-rendered cinematic journey whose frame must follow scroll | A seek-optimized H.264 MP4 plus one persistent `HTMLVideoElement` and a frame-scrub controller. Scroll selects `currentTime`; the video owns camera and semantic motion. Use `oil-motion` when asset generation, chaining, compilation, or media budgeting is required. |
| Camera, geometry, lighting, or material changes in a real-time scene | Three.js/R3F and shaders as needed. Drive one normalized progress value into the scene loop; do not make React rerender the scene on every scroll event. |
| Generated semantic transformation, complex occlusion/contact, or cinematic camera chain | `oil-motion` media workflow. Lock keyframe states and continuity, then let its budget choose baked video, chroma video, or an alpha atlas independently from the runtime controller. |
| Pointer-following avatar, product, or scene | First classify the parameter space as linear, circular, or two-dimensional. Use deterministic geometry when sufficient; use sampled/generated media only when the poses themselves require semantic generation. |

Choose the scroll driver independently from the video format:

- **Custom progress plus `requestAnimationFrame`:** use when one local stage only needs normalized scroll progress mapped to video time. It is the smallest no-dependency route; the scroll handler records a target and one frame loop owns seeking.
- **GSAP ScrollTrigger:** use when the project already uses GSAP or needs coordinated pinning, named ranges, responsive refresh, and synchronized DOM/SVG choreography. `scrub: true` follows scroll directly; numeric scrub adds intentional catch-up. Feed its progress into the single video-seek owner, register the plugin, and clean up the trigger with the component lifecycle.
- **CSS/WAAPI scroll timelines:** use for supported CSS properties and compositor-friendly overlay motion when the target browser matrix allows it. `ScrollTimeline` is not universally available, and CSS `animation-timeline` cannot set `HTMLVideoElement.currentTime`; video seeking still needs JavaScript. Do not introduce a dual implementation merely to claim native support—select the route that covers the actual target browsers and experience.

For every route, distinguish three concerns:

1. **Navigation:** how the page moves—continuous document scroll, sticky section, or paged sections.
2. **Time control:** continuous scrub, threshold-triggered segment playback, or autonomous playback.
3. **Delivery:** DOM/SVG, real-time canvas/WebGL, sprite atlas, chroma video, or baked video.

Do not infer one from another: a paged section can scrub a continuous asset, while ordinary scrolling can trigger self-playing segments. Define local scroll ranges and stable state anchors; input callbacks update a target, and a single animation/render loop applies the latest value. Generated-media timing must come from the compiled asset manifest rather than duplicated constants in components.

Before choosing generated media, separate semantic motion from deterministic geometry. Whole-layer position, scale, rotation, clipping, paths, camera transforms, lighting parameters, and text overlays belong in code. Identity-sensitive articulation, structure/material transformation, contact, and occlusion may justify generated keyframes/video. Lock whether the background belongs to the page or the media, and produce native desktop/mobile aspect ratios from the real container instead of relying on a universal `1:1` source.

External image/video generation requires an explicitly authorized provider and configured credential. If the task needs new generated assets and either is absent, deliver only the concept contract, storyboard, keyframe and prompt plan, asset manifest, and implementation skeleton; do not call the provider. Existing user-supplied video or frames can still pass through deterministic analysis, Pilot, budgeting, compilation, and runtime integration without a model credential. Install `oil-motion` Python requirements only when one of those media-production routes is selected.

Reduced motion and the pre-media loading composition are explicit designed states. A provider, decoder, WebGL, or resource failure must release interaction locks and surface the error; it does not authorize an automatic provider, format, or static-media fallback. Any route change is a new production decision governed by the user brief and project rules.

## Select and construct loading indicators

Choose the indicator from the information available to the user, then choose its rendering form:

| Need | Preferred form and boundary |
| --- | --- |
| Measurable completion | Determinate native or project progress component driven by real progress. Do not present invented percentages. |
| Known content structure | A restrained skeleton matching the final geometry; do not skeletonize unrelated controls or keep it after content settles. |
| Short, local, indeterminate wait | The project's existing spinner or a self-contained CSS/animated SVG indicator. Do not add an animation runtime only for a decorative loader. |
| Host-controlled color, motion, or semantics | Inline SVG using `currentColor`, CSS custom properties, and `prefers-reduced-motion`. Scope IDs and styles when several copies share a document. |
| Isolated reusable asset | External SVG through `<img>`, CSS background, or `<object>`. Its own CSS animation can run without JavaScript, but host styling is limited, so select or provide the correct light/dark file explicitly. |

Reusable SVG construction patterns:

- **Radar sweep:** approximate a conic tail with `N` angular wedges whose opacity changes across the sweep. Derive each blip's animation phase from its polar bearing, modulo one rotation, so it flares as the leading edge crosses rather than on an unrelated timer.
- **Projected ring:** a side-view circle projects to horizontal radius `R * abs(cos(t))`. Animate an ellipse's `rx` from `R` to `0` and back, or apply the equivalent centered x-scale, to make a gyroscope ring turn through edge-on without fake opacity. Nested groups can counter-rotate or undo the parent plane's squash when a bead must remain circular on an elliptical orbit.
- **Seamless tide:** draw an integer number of identical wave periods beyond the clipped viewport, then translate the path by exactly one period. The start and end phases must match; arbitrary path length or travel distance creates a seam.
- **Geometry carries the effect:** prefer a real eccentric arc/pivot for iris-like blades and put visual mass at a moving trail's leading edge for cascade-like motion. Derive the motion from the shape or phase relationship before adding easing or filters.

[Circle Loaders](https://circleloaders.dominikakissi.com/) is a reference source for these patterns and for copyable standalone SVGs. When adapting one, keep the smallest chosen asset, expose intentional color/tempo/diameter controls, retain its reduced-motion still frame, verify its current license, and inspect it on the actual background and target size.

## Decision and acceptance

For a material choice, state the desired capability, chosen layer, important cost/constraint, and how it will be verified. Use the project's existing package manager and architecture. Preserve a working stack unless a concrete requirement warrants changing it; obtain any additional authority needed for migration or new production dependencies.

Judge the result against the actual target devices and inputs, accessibility and reduced-motion needs, asset workflow, loading/bundle/runtime costs, and relevant measured frame-time or interaction budgets. A small scoped edit does not need a new benchmark suite or architecture memo.
