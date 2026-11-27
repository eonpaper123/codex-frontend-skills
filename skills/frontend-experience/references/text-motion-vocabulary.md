# 文字动效六词 / Text Motion Vocabulary

- **适用场景**：标题揭示、叙事文本、品牌字效、信息带与真实指标变化的命名和实现 brief。
- **不适用场景**：正文阅读、重要错误或操作指导被动画拖延；每个标题都动；以模拟打字冒充真实生成进度。
- **许可**：视觉术语与本文件自拟提示词可作方法指导；原视频、字体、素材和选用库各有权利，未获整套转载授权。
- **是否安装**：未安装动画包或实现组件；优先既有组件、CSS/平台 API，确需库时再核授权。

先明确语义/场景，再选词：出现内容→Reveal；叙事节奏→Typewriter；展示字形→Gradient/Split；持续流→Marquee；真实数值变化→Ticker。补齐 [motion-description-vocabulary.md](motion-description-vocabulary.md) 的触发、主体、结果、取消和输入模式。每屏以 1–2 个重点动效作为克制起点，不是数量合规测试；必要状态反馈不能被此限制删掉。

## 六词与可改写提示词

| 术语 | 场景 / 实现边界 | 提示词模板（参数只是起点） |
| --- | --- | --- |
| Typewriter 打字机 | 叙事开场、终端风格。按完整 grapheme 而非 UTF-16 单元切分，保留中文/组合字符；不无限重打、不延迟紧急文本。 | “将［短叙事］逐字显现一次，可跳过；按内容调节节奏，停止后显示完整正文，光标不持续闪烁。” |
| Text Reveal 遮罩揭示 | 品牌标语、章节标题；按行 clip/mask 揭示而非把文字拉伸。字体加载/换行后重新检查边界。 | “［标题］从下向上按行揭示，示例错峰 80ms、800ms easing；不裁掉字形，结束后可选择复制。” |
| Gradient Text 渐变文字 | 有品牌理由的大字，不是 AI 产品默认风格。色彩流动每一阶段都检查实际背景对比；保留语义文字。 | “对［关键词］应用品牌渐变并缓慢移动色场，其余正文静止；验证全部色相位置与明暗背景的可读性。” |
| Split Text 拆分文字 | 发布/作品集重点标题，按字符/词/行分层错峰；防布局跳动，保留原始阅读顺序。 | “［标题］按词拆分，示例 30ms 错峰、translateY(20px)+opacity、600ms；不改变原文语义、链接或焦点顺序。” |
| Marquee 跑马灯 | 非关键 Logo 墙、内容流；不能作为必须抢读的唯一公告。重复副本不得重复播报或产生重复 tab 停靠。 | “Logo 带无缝横移；hover/focus 暂停，并提供可持续生效的暂停/继续按钮；触摸也可操作，reduced motion 静止展示可访问的全部内容。” |
| Number Ticker 数字滚动 | 已确认指标的状态更新；tabular-nums 保持宽度，处理小数、符号、货币/单位。不伪造融资、用户数或加载百分比。 | “将［真实旧值］过渡至［真实新值］，示例 1.2s ease-out；保留可复制的实际值，不逐帧播报；reduced motion 直接更新。” |

## 语义、可访问性和生命周期

- 对 Typewriter/Split/Reveal 保留一份完整且语义正确的标题或文本供辅助技术读取；视觉拆分副本设为装饰并避免重复焦点。不要机械给任意 generic span 加 `aria-label` 就声称已可访问；检查实际 accessibility tree 和阅读顺序，保留可选/可复制文本。
- Number Ticker 的动画值是展示层，不能驱动业务逻辑。使用稳定的真实值文本；确需状态通知时，只在语义结果变化后简短播报一次，不把每一帧数字放进 `aria-live`。[MDN aria-live](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-live)
- 对需要暂停的持续运动，hover/focus 暂停只是便利交互，不能替代不占用焦点的持久暂停/停止控制；遵守 [WCAG Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html)。提供触摸/键盘控制并验证停止后仍能阅读内容。
- 所有模式预先设计 reduced-motion 状态：完整文本、真实最终值、静止而完整的内容，不是空白。Gradient Text 的打印样式和支持范围应在设计时明确；不要自动添加未经要求的失败 fallback 或第二套实现。
- 页面切换、重复触发、内容更新和卸载要取消或重定向已有动画；一属性一个控制者。测实际字体、长文、多语言、窄屏、缩放和目标设备性能，不能只验一张截图。

来源：2026-11-01 读取归档 `2026-10-26-text-motion-six-words-xhs/KNOWLEDGE.md`（Mason，18.6s 无代码演示）。参数为归档示例；本次未逐帧复看视频。官方可访问性来源于本次读取的上述 W3C/MDN 页面。检索词：Typewriter、Text Reveal、Gradient Text、Split Text、Marquee、Number Ticker、文字动效。
