# islandcn：常驻状态条的「活动栈 + 四形态」模型

来源：opencoredev/islandcn（MIT，引擎 lib/island；skill 已装入 ~/.codex/skills/islandcn，含 references/api.md、design.md、recipes.md）。
读它的时候：要做“全局进行中任务”的常驻 UI（上传/下载、倒计时、正在播放、来电、ETA、录音、构建、实时比分、双活动并行），或想借它的状态机与弹簧参数。不是通用 toast 库。

## 安装与挂载

- 引擎：npx shadcn@latest add https://islandcn.dev/r/island-core.json（React 19，不新增 npm 依赖）
- 内容套件：island-content + progress-ring + linear-progress；其余按需一项一项加（ticking-time、countdown-ring、step-progress、sparkline、metric、tail-text、level-meter、island-button、artwork、avatar、spinner、shimmer-text）
- 图标是 Hugeicons free（MIT）；形状不在集合里的，用 glyphFrom 把任意 free 图标转成 glyph；实心形状传 { parts: "fill" }
- 挂载：一个 IslandProvider + 一个 <Island placement="viewport" />，放在能启动活动的组件之上（Next App Router 放 use client 文件）；不要挂第二个

## 四形态（引擎选，你供内容）

| 形态 | 何时 | 你提供 |
|---|---|---|
| idle | 无活动 | 无 |
| compact | 一个活动 | compact.leading（标志）+ compact.trailing（短值） |
| minimal | 两个活动并行（分屏）时的降级 | 无新内容，用 <MinimalPair> 复用两边 compact 对 |
| expanded | 长按 / island.expand(id) / 告警 | expanded 顶部行 leading/center/trailing + bottom（详情与控件） |

- 永远提供 compact，并给 minimal 降级；只要展开有内容/操作就要给 expanded。
- 两个活动：priority 高（同则先起）的保住胶囊，另一个变成右侧丸子。荚球固定 62.18 宽、22pt 字形后约剩 20pt → compact.trailing 控制在六字符 / 72pt 以内，否则用 withBubble 换一个更窄的表征。
- 同源多活动（同一商店的订单、同一 agent 的多次运行）给同一个 group：轮流显示而不是分屏；不同任务（计时 + 音乐）不要 group，让它们并行。
- alert 只给“现在必须知道”（来电、任务失败、送达）；普通进度永远不 alert；需要等用户回答（审批）用 island.expand(id)，不用 alert。

## 把任意事件映上去：三个问题

1. 它是什么 → 一个一眼能认的标志（glyph/crest/cover/avatar/ring）= compact.leading
2. 一眼需要什么 → 一个短值（还剩几分钟/比分/百分比/门号/心率/验证码）= compact.trailing
3. 细看需要什么 → 详情与操作 = expanded

## 动效模型（最值得抄的部分）

- 弹簧用 **SwiftUI 参数**：response（无阻尼周期，秒）+ dampingFraction（阻尼比），**闭式求解**（spring.ts）；不引第三方动画库。
- **重定向从当前值与速度开始**，所以“展开到一半改收起”不会跳；blendDuration 用于从飞行中的运动混入新弹簧。
- motion.ts 里每个值都是对着手机模拟器拟合的（scripts/fidelity/fit.ts），并标注来源 take。关键过渡（response / dampingFraction）：appear 0.483/0.62；expand 边缘 0.517/0.824、高度 0.497/0.825；collapse 边缘先朝 idle 0.479/0.894、0.311s 后重定向 0.46/0.555，高度 0.453/0.928，顶部上提 1.4；dismiss 0.442/0.97；resize 0.5/0.82。
- **内容跟随容器**：每层按自己的静止形状布局；变形过程中每个槽位保持中心在当前形状宽高的同一比例，并按 (宽比 × 高比) ^ (follow/2) 缩放。效果是内容永远不会被还没变完的外形切掉或发糊。
- **交叉淡入**：出层与入层重叠，所以岛不出现黑空档；presence p 驱动 blur=(1−p)×blur、scale、opacity=p^fade（fade<1 时层会亮着模糊，跟真机一样）。
- **传感器外壳画在内容之上且永不移动**：滑到它下面的内容被遮住，这就是真机上那个月牙。
- 告警更新：先按原内容展开，展开开始后 motion.alertContentDelay(0.12s) 再就地应用更新（数字再晚一点）。
- **帧循环不重渲染 React**：直接写 SVG path、内容 transform 和 clip path。这是“高频动效不卡”的关键结构。

## 可访问性与交互

- 提供长按展开、外部点击收起、告警自动回收（motion.alertHold）；reduced-motion 在引擎里。
- 自己要补：活动更新用 aria-live 播报（引擎管视觉，不管读屏），且不要与项目自带 toast/通知系统抢同一个位置。

## 边界

- 它是网页里的顶部胶囊，不是系统级组件；商用前需自查商标：Dynamic Island 属 Apple，官方声明不含 Apple 资产。
- 预设是例子不是菜单：用户要的不是预定场景时，按上面的三问题在引擎上写新活动（recipes.md 有现成文件模式）。
- 本仓自标缺口：拟合用的原始录像不在 repo、/compare 空、一个读录像的测试 skip。

## 与已有条目的关系

- references/component-motion-tokens.md、motion-curves-scenario-map.md：曲线与 token；本文件是“弹簧怎么拟合、重定向怎么做”的实现级参考。
- references/stageshow-ui-demos.md：做假 UI 演示；本文件是真实可交互的常驻状态条。
- references/emil-animation-craft-bar.md 的十条门槛同样适用（尤其：可中断、只动合成属性、reduced-motion）。