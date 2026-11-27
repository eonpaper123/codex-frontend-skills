---
name: design-handoff-to-ai
description: |
  把说不清的设计意图翻译成 AI 能读、能执行、能验收的输入——用草图/时序图、结构图（如等高线高度图）、实时调参面板替代形容词长句。关键词：草图、色块、三帧、调参、滑块、DialKit、动画不可打断、塑料感、没光影、手感不对、改了多轮还不对、高级感验收、Figma 交接。Use when an AI-built UI or prototype "runs but feels wrong"、when handing design intent to Codex/Claude/Cursor、when the user asks how to make AI understand a design、or when prompting has stalled after many rounds. Does NOT cover brand strategy, design systems, or accessibility audits.
version: 1.0.0
last_changed_at: "2026-11-26T13:38:00Z"
tags: [design, ai, figma, codex, motion, workflow, handoff]
---

# Design handoff to AI

AI 不缺执行力，缺的是「你到底要什么」的可执行表示。形容词（高级感、丝滑、自然）不是输入；**图、结构、参数**才是。

## When this applies

| 症状 | 用哪一招 |
|---|---|
| 动画不可打断 / 点另一个没反应 / 必须等上一动画结束 | ① 时序草图 |
| 有形状但塑料感 / 没光影 / 地面是平的 | ② 诊断师 + 高度图 |
| 能跑但手感不对：太齐、太硬、撞击力不对 | ③ 实时调参面板 |
| 已改 5+ 轮提示词还在原地 | 直接跳到 ②/③，不要继续堆词 |

## Core principle: three translations

1. **时间 → 三帧图**：把「何时可中断、谁接管」画成三个时刻，而不是写成句子。
2. **空间 → 结构图**：把看不见的 3D/层级（光照、起伏、分层）画成 2D 图（高度图/剖面图/分层图）。
3. **感觉 → 参数**：把「手感」拆成 3–6 个可命名、可调范围的数值，做成滑块。

## Procedure

### ① 时序草图（Figma 色块 → Codex）

1. 新建 Figma 文件，不需要组件库。
2. 建 3 个画板横排（或一个大画板横向三组），一帧 = 一个时刻。
3. 每帧两个高饱和纯色矩形（红=A、蓝=B），尺寸一致，不用渐变/阴影。
4. 三帧：① 点 A（箭头标 `click`）② A 进行到一半时点 B（标 `half-way`）③ B 立即接管（标 `takeover`）。
5. 帧间加箭头 + 一句「同一交互的三个时刻」。
6. 只截这三个画板（不带工具栏/图层树）。
7. 发给 AI：截图 + 现有代码 + 「这是同一交互的三个时刻：①点A ②A动到一半时点B ③B立即接管。要求任何时刻可中断、可切换，不等待上一动画结束。」
8. 验收：中途点另一张，动画立即转向。

### ② 诊断师 + 结构图（视觉假）

1. 先按正常方式让 AI 生成（如：视频→网页着色器，像素级还原）。
2. 结果不对时，别加长提示词：把「目标参考 + 当前结果」发给第二个模型，问「为什么它就是不懂我要什么？」
3. 按诊断补三类信息：光从哪来、影子怎么投、把画面拆成 N 块（原文案例 N=6）。
4. 让第二个模型把看不见的结构画成图（原文：草地下的高低 → 等高线/等高级高度图），再喂回生成模型。
5. 验收：结构体现在结果里（草叶长在起伏上、影子方向一致），不是均匀表面。

### ③ 实时调参面板（手感不对）

1. 列出 3–6 个手感参数与范围（如：长度、深度、风力、阻尼）。
2. 用 DialKit（React，MIT）或自写控件生成面板：数值=滑杆，图层/干扰项=开关。
3. 调参顺序：先关表层看底层结构 → 再开表层调细节 → 最后调动态参数。
4. 定稿把面板数值回写代码默认值。
5. 何时用：同一参数描述 3 轮仍说不清（原文案例：91 轮提示词）。

## Acceptance checklist（审美三法则）

- 一页一个主角：眯眼/模糊看首屏，第一眼落哪？主按钮唯一吗？
- 动效服务理解：每个动效写一句「它让用户理解了什么」，写不出就删。
- 敢删：首屏元素逐个问「删了用户还能完成任务吗」，能就删。

## Tools

- **DialKit** `joshpuckett/dialkit`（MIT）：把弹簧物理、颜色、间距、Shader 变量变滑块/曲线面板；React/Solid/Svelte/Vue/vanilla 都有适配器。安装、控件表、面板 API 见 `references/dialkit.md`。
- **Blossom Carousel** `jespervos/blossom-carousel`（Apache-2.0）：native-first 轮播 + 指针拖拽，适合「原生滚动 + 拖拽」的手感。安装与它**自带的官方 Agent Skills**（`npx skills add https://www.blossom-carousel.com`）见 `references/blossom-carousel.md`。
- 任何能出静态图的工具（Figma / Excalidraw / 纸笔）都可做 ①② 的图。

## Constraints

- 图只承担「结构与时序」，不追求好看；颜色高对比、标注少而准。
- 不要用图替代验收标准：交付时必须能说出「怎样算对」。
- 高度图/结构图是「补信息」，不是「换风格」；风格由参考图决定。
- 文中案例的尺寸、画板数量、提示词原文未公开；本技能中的数量为可复现的最小做法，不是原文。

## References

- `references/techniques-sop.md` — 操作级 SOP（原文/还原标注、图片证据、边界）。
- `references/dialkit.md` — DialKit 安装表、控件定义、面板选项/控制器、何时用。
- `references/blossom-carousel.md` — Blossom Carousel 安装表、特性、官方 Agent Skills 安装命令、验收点。

Source: 公众号·地瓜《把Figma当草稿纸！Apple合作设计师教你如何用Codex打造高级感作品》（2026-11-05）的实践提炼；案例为 Shopify 设计负责人 Marvin 在播客中的分享（人物/期数未独立核实）。
