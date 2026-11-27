# Procedural pixel-game effects

适用：像素风游戏需要程序化特效、可复现效果参数，或导出 sprite sheet 给游戏引擎使用时；也可借鉴其逐帧制作与检查方法。
不适用：普通 Web 控件、表单、加载状态或产品 UI 的通用装饰；不要因效果库存在就把游戏粒子自动转成 UI fallback。
许可：官方仓库说明代码与特效采用 MIT，可商用；保留 MIT 版权与许可声明。部分代码改编自其他 MIT 特效，按仓库 `NOTICE.md` 核对归属。画廊中的 Patch Pixel 字体明确不包含在 MIT 授权内；字体、NOTICE 或其他素材须按各自条款处理。
是否安装：未安装、未运行、未验证集成；本文只读核对官方 README 与 LICENSE（2026-11-01）。

## 项目范围与可复核事实

[patch-gg/pixelfx 官方 README](https://github.com/patch-gg/pixelfx) 将 pixelfx 描述为用 JavaScript 代码绘制的像素游戏特效库，效果文件位于 `src/fx/<category>/<name>.js`。README 说明网页游戏可直接使用代码，Godot、Unity、GameMaker、Defold、LÖVE、Bevy 等可导出序列帧；这些是上游用法描述，不证明本机已安装、目标项目兼容或性能合格。

归档摘要称 20 类；核对当日官方 README 的分类表实际列出 21 个名称：moves、fire、explosions、water、ice、lightning、sci-fi、melee、impacts、projectiles、spawn & death、arcane、holy、shadow、status、nature、weather、ui、pickups、transitions、critters。**20/21 是来源文案与目录名称数量的差异，不应抹平或宣称口径已统一。**归档视频/摘要称 232 个效果；核对当日官方 README 的计数标记为 244。两者是不同时间/来源的目录口径，不是运行时常量或产品承诺；当前数量可变。

README 展示的 API 包括 `createFrame`、`clearFrame`、`createFx`、`composite` 及单项效果模块导入；效果选项示例含 `flip`、`angle`、`seed`、`palette`、`light`。官方导出脚本 `node tools/render.mjs <effect-id> --sheet` 生成透明 PNG 帧图和包含帧矩形、时长、fps、loop、pivot 等元数据的 JSON；README 说明该输出可供 Godot/Unity 等导入。此处只记录接口形状，不执行安装、源码或导出命令。

README 给出的制作回路是：让 Claude 起草效果，渲染后检查联系表/动图或逐帧结果，修改最差问题，再渲染检查；可用 `--all` 查看帧，用 `tools/check.mjs` 检查特效问题。它是上游作者工作方式的总结，不表示 Codex 已调用 Claude、运行该工具链或验收了任何效果。使用这套方法时，应以实际目标尺寸和帧序列逐帧看节奏、轮廓、循环接缝和像素密度，不以代码生成成功代替视觉验收。

## 使用边界

- 这是游戏素材生产参考，不是普通 UI 组件库。页面控件、表单、状态提示和常规 loading 应先遵循产品本身的语义与设计系统；不得自动改用粒子或特效来兜底。
- 先确认目标游戏/渲染器、像素分辨率、缩放方式、特效生命周期、叠加顺序、目标设备和导出格式，再决定是否采用代码效果或帧图。大量同时播放的效果仍需在目标设备测量帧时与内存。
- `seed`、调色板、镜像、角度与光照是上游展示的参数能力，不代表每个效果都支持同样参数；按选中效果的源码/API 核实后再用。若需要可复现视觉检查，记录实际 seed 和输入参数。
- Sprite sheet 可用于不支持该 JavaScript 运行时的引擎，但这属于明确的生产/资产路线选择，不是遇到运行失败后自动切换的 fallback。
- 游戏反馈如果借用到产品界面，另见 [interaction-feedback-patterns.md](interaction-feedback-patterns.md)：保持状态语义权威、降低强度、支持 reduced motion，并避免闪烁、震屏或阻塞交互。

## 来源与授权核对

- 官方项目：[README](https://github.com/patch-gg/pixelfx) 与 [LICENSE](https://github.com/patch-gg/pixelfx/blob/main/LICENSE)，只读核对于 2026-11-01。
- LICENSE 正文列出 2026 Patch 与 Hugo Duprez 版权行，并要求在副本或实质部分保留版权和许可声明。README 另称部分效果基于 Hugo Duprez 与 Hollow Crown 的 MIT 内容，并指向 `NOTICE.md`；字体 `gallery/fonts` 不受该仓库 MIT 许可覆盖。
- 这份参考不包含仓库源码、特效实现、导出的图片或字体，不安装 Skill/插件，不执行源码，不购买或发布生产素材。实际复制、打包或商用前，应对所用文件及其 `NOTICE.md` 来源逐项复核。

来源：archive-book `2026-10-31-pixelfx-pixel-effects-xhs`；官方 README 与 LICENSE 的上述事实于 2026-11-01 只读确认。归档摘要的 232 与官方 README 当时的 244 计数差异已保留为来源/时间口径差异。
