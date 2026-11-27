# 动效工艺门槛（Emil Kowalski 体系）

来源：emilkowalski/skills（MIT，2026-11-14 装入 ~/.codex/skills/emil-kowalski-skills，19 个子技能合集）。
读它的时候：写动效前定门槛、审已有动效、或判断“这段动画到底该不该存在”。具体数值/曲线要去子技能里拿，本文只给判断标准。

## 十条不可谈判的门槛

1. 动效必须有理由：空间连续性、状态提示、反馈、解释、或避免生硬变化。“好看”在高频元素上是阻塞项。
2. 频率决定动效：键盘触发 / 100+ 次每天 → 不做；几十次每天 → 减弱；偶尔 → 标准；罕见/首次 → 可以惊喜。
3. 入场用 ease-out 或强自定义贝塞尔；UI 上用 ease-in 是阻塞项（它把用户最关注的那一下延后了）。内置缓动太弱，要自定义 cubic-bezier。
4. UI 动效 < 300ms；modal/drawer/sheet/toast 是文档化例外，其他超了要理由。
5. 原点物理：popover/dropdown/tooltip 从触发元素缩放（transform-origin），不从中心；永远不要从 scale(0) 开始，用 scale(0.9–0.97) + opacity（modal 例外，它居中）。
6. 可中断：高频或手势驱动的动效必须能中途转向（transition / spring 从当前状态重定向），不能用每次从零重放的关键帧。
7. 只动合成属性：优先 transform / opacity；clip-path 与量高展开是例外。动 width/height/margin/padding/top/left 就是性能问题。
8. 无障碍：prefers-reduced-motion 要兑现——减弱而不是清零（保留 opacity/color，去掉位移）；hover 动效要用 @media (hover: hover) and (pointer: fine) 门控。
9. 进/出场不对称：主动动作（按下、长按、破坏性确认）慢；系统响应快。按下-松手对称计时是问题。
10. 一致性与性格：动效应匹配组件与产品的性格；不确定时就删。

## 看到就抓的写法

- transition: all
- scale(0) 入场 / 纯淡入无初始 transform
- UI 上用 ease-in；故意动效用弱内置缓动
- 键盘快捷键 / 命令面板 / 高频动作上挂动效
- UI 时长 > 300ms 且无理由
- 从触发元素长出的浮层用 transform-origin: center
- toast / toggle 等高频元素用关键帧
- 动布局属性（width/height/margin/padding/top/left），除非量高展开
- 在父级改 CSS 变量驱动子级 transform（样式重算风暴）
- 位移类动效没有 prefers-reduced-motion
- 未门控的 :hover 动效
- 一整块同时入场，而 30–80ms 的错峰才合理

## 修法优先级（先删再修）

1. 删掉这个动画（高频 / 无目的 / 键盘触发）
2. 减弱（更短、幅度更小、少动几个属性）
3. 修缓动（ease-in → ease-out / 自定义曲线）
4. 修原点与物理感（transform-origin、scale(0) → scale(0.95)+opacity）
5. 改成可中断（关键帧 → transition / spring）
6. 移到合成层（布局属性 → transform/opacity）
7. 进出不对称（主动慢、响应快）
8. 打磨（blur 过渡、错峰、@starting-style、spring）
9. 无障碍与一致性（reduced-motion、hover 门控、性格匹配）

## 审查输出格式（直接可用）

先给一张表：| Before | After | Why |，一行一个问题，写清具体属性与值，不用“改前/改后”双列表。
再按影响分层给结论（最重在前）：①破坏手感的回归②本该删/大幅减的动效③性能④可中断与计时⑤原点与一致性⑥无障碍。
最后给明确结论：Block（出现破坏手感、高频/键盘动效、scale(0)/ease-in、易修的合成属性问题）或 Approve（无声感回归、无该删的动效、时长与缓动在范围内、可中断与 reduced-motion 已处理）。

## 子技能定位（装在本机的那份）

~/.codex/skills/emil-kowalski-skills/ 下 19 个，常用：

- 新建：animate → choreograph → animation-performance
- 审查：review-animations → remove-animations → improve-animations
- 说不清要什么：animation-vocabulary（把“弹一下的东西”翻成术语）
- 手势/拖拽：gestures（跟手 1:1、可中断）
- 移动端：mobile-native；原生参考：apple-design；RN：animate-expo
- 把纠正变规则：learn-taste（写进 DESIGN.md / 项目 skill / lint）
- 选库：pick-ui-library；压力测试：break-ui（超长名字/零条目/巨大数量）

## 与既有条目的关系

- references/motion-curves-scenario-map.md：场景 → 曲线映射；本文管“该不该动、动多长、怎么审”。
- references/component-motion-tokens.md、motion-description-vocabulary.md：token 与描述词；本文是它们的验收标准。
- references/interaction-feedback-patterns.md：打击感/反馈强度；游戏强度不得当 UI 默认值。