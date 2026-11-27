# Dimensional drawing（UI 尺寸图 / 规格交付层）

来源：enesozturk/dimensional-drawing + dimensional-drawing-motion（MIT，2026-11-14 装入 ~/.codex/skills/dimensional-drawing{,-motion}）。
读它的时候：需要把一屏 UI 反推成可交付的规格（anatomy / spec sheet / redline），或要把结构讲成一段 ~11 秒的拆解动画。日常做页面不用它。

## 六条房规（照做，不要即兴）

1. 单色：黑线白纸，只用灰度；靠线宽、虚线样式、剖面线、浅灰填充区分对象。禁一切强调色。
2. 画架构不画内容：UI 只画槽位——TITLE SLOT · FLEX、CONTENT SLOT · FILL、ACTION (hug)；出现真实文案就错了。尺寸词三个：HUG（内容撑开）/ FLEX（吃掉剩余）/ FILL（父级宽度）。
3. 标变量不标数：图上每个尺寸是一个代号，表格给 代号 / 变量名 / 值；派生值写公式带结果，如 R2 = R1 − B − S6 = 11、H1 = 2·S1 + H3 = 64。
4. 不出现品牌：无厂名、logo、专有名；中性命名 UI-CARD-001。
5. 不编数：源里没有的一律 [TBD]，按比例画示意。
6. 量真东西：从真实源（repo 文件 / Storybook / URL）用 Playwright 跑 getBoundingClientRect + getComputedStyle，取 padding/gap/radius/border/min-height；再用 grep 统计所有实例，让变量反映系统而不是某一个样本。

## 代号体系（够用版）

| 前缀 | 含义 | 例 |
|---|---|---|
| S# | 间距 | S1 容器内边距、S3 堆叠间隙、S6 内嵌缩进 |
| H# / Z# / I# | 高度 / 方形尺寸 / 图标尺寸 | H1 头部最小高、Z1 引导、I1 图标 |
| B, W | 边框、宽度 | W = 420–680 |
| R# | 圆角 | R1 容器、R2 内嵌（派生 R1−B−S6）、R4 胶囊 = h ÷ 2 |
| Y, BL, SP, E# | 阴影偏移/模糊/扩散、包络 | E1/E2/E3 上/侧/下 |
| T1, V1, MH | 触控最小、视口边距、最大高 | MH = 100vh − 2·V1 |

## 一张纸的结构

- 标题块（HTML，非 SVG）：DWG NO. / REV / SHEETS / UNITS / SCALE / SOURCE + 两栏 NOTES（不缩放；单位；槽位是占位；代号与公式；HUG/FLEX/FILL；[TBD]；灰度）。
- 图纸（一张 SVG，viewBox 0 0 1700 1060）：左上角注记（带编号 [1] 与图上编号对应）→ 中上平面视图（槽位线框 + 上下链式尺寸 + 左右链式尺寸 + 圆角标注 + 点划线中心线 + 细节圈）→ 注记下方阴影包络 → 左下轴测分解（canvas → scrim → shadow → container → 内嵌面 → 槽位与控件）→ 底行嵌套圆角/半径/内部细节 → 右列变量表。
- 只加第二张纸的前提是“一张放不下且仍可读”，并写 SEE SHEET 2 互引。

## 交付前自检

- 图上每个代号都出现在表里；每个公式闭合（整体 = 各段之和）。
- 无品牌文字；无彩色（grep 灰度 token 以外的 hex）；无内容依赖宽度。
- 用 Playwright 1800px 渲染一次，看截图抓重叠与越界，一次修完再交付。

## 动效版（dimensional-drawing-motion）

- 结构：一个 SVG + 一台相机；render(t) 必须是时间的纯函数（不读上一帧），才能任意跳帧/无头渲染。
- 11 秒五拍：①近景头部（~4.4×）笔线自画 → ②拉回平面（~1.7×，其余结构调整为边动边画）→ ③图层抬起成轴测（描边先、填充后，错 0.55–1.25s 防止白填闪一下）→ ④拉回整张（1.0×，注记/表格/细节 0.3–0.5s 逐块画完）→ ⑤极慢推进收尾（z 0.998→0.988）。
- 相机用对数缩放（exp(lerp(log z0, log z1, p))），否则近远景速度不均。
- 动效风格：同一时刻只有一件事在领舞台（尺寸在几何之后、标签在引线之后）；相机与描边 ease-in-out、淡入 ease-out；无弹跳、无过冲、无色彩、无音乐。

## 与既有条目的关系

- references/stageshow-ui-demos.md = 做出“像真的产品界面”；本文件 = 把那个界面拆成规格。成对使用：先 Stageshow 定形，再 dimensional-drawing 出图，最后 dimensional-drawing-motion 出讲解片。
- references/safe-area-layout.md / responsive-typography.md 提供具体数值口径，本文件只负责“如何把数值画成可交付的一张纸”。