# Motion curves by scenario（按场景选择运动曲线）

检索词：Linear、Ease-in、Ease-out、Ease-in-out、cubic-bezier、入场、离场、页面内位移、品牌运动节奏。用于给已明确的状态转移选择缓动；不替代手势物理、弹簧、运动路径或项目已有 motion tokens。

## 先定目的，再选候选曲线

先确认元素、触发、起终态、入场/离场/场内移动、反向和打断行为，再查表。以下场景来自本次视频，是设计起点而非平台规范；四组参数与标准 CSS 等价关系已核对 [W3C CSS Easing Functions](https://www.w3.org/TR/css-easing-1/#cubic-bezier-easing-functions)。它们不是 Apple 官方曲线或任何品牌的设计系统。

| 场景 | 候选曲线 / CSS 参数 | 为什么考虑它 |
| --- | --- | --- |
| 旋转、恒速循环 | `linear`；在 0–1 区间等价于 `cubic-bezier(0, 0, 1, 1)` | 连续匀速，无每圈加减速造成的顿挫；还需确认首尾画面与速度连续。 |
| 元素加速离开：浮层关闭、页面退出 | `ease-in` = `cubic-bezier(0.42, 0, 1, 1)` | 从较慢起步到快速出画，把“离开”表达为加速远离；不是所有关闭动作的默认值。 |
| 入场：弹窗出现、抽屉滑入、卡片进入 | `ease-out` = `cubic-bezier(0, 0, 0.58, 1)` | 较快建立可见反馈，接近目的地减速，强调及时响应和平稳落位。 |
| 页面内位移、模块展开/收起、页面切换 | `ease-in-out` = `cubic-bezier(0.42, 0, 0.58, 1)` | 起终点都在观察范围时，以慢—快—慢保持过程可追踪；高频反馈不应因慢起步显得迟钝。 |
| 产品统一节奏、品牌运动风格 | 经项目选择的 `cubic-bezier(x1, y1, x2, y2)` | 针对所需的起步、加速和停下手感调参，再按用途复用；不凭空指定一条“品牌曲线”。 |

图的横轴是输入进度，纵轴是输出进度，斜率体现进度变化速度；它不是物体在屏幕里的轨迹，也不是速度—时间图。`x1`、`x2` 须在 `[0,1]` 内，`y` 可超出该范围；超调需检查具体属性是否有意义。恒定进度不保证非均匀路径上的恒定空间速度。一个 cubic Bézier 也不等于具有连续速度响应的物理弹簧。

## 与已有规则的关系和常见误用

- **不能把离场用 ease-out 判为错误。** [Emil 实用检查](component-motion-tokens.md#emil-practical-checks) 保留了其“入场和离场均可 ease-out”的建议，强调响应快；本视频的 ease-in 离场强调加速离开。按项目合同、实际可见路径、重复频率和关闭反馈选择，不以新视频覆盖已验证的旧方案。
- **入场 ease-in 可能让起步显得迟缓。** 需要立即反馈时先试 ease-out；若产品有明确的蓄势/加速意图，ease-in 可以成立，不作绝对禁令。
- **全程 linear 可能显得机械，但机械/恒速就是有效目的。** 不给旋转器每圈强加 ease-in-out，也不为指针直接跟随强加时间缓动；松手后的惯性/回弹由既有手势模型控制。
- **曲线不补救状态或几何错误。** 关闭与收起要按真实语义区分；不借曲线掩盖跳帧、拉伸文字、过期结果或延迟操作。保留 [状态反馈合同](interaction-feedback-patterns.md) 的真实结果、焦点、取消与反向规则。
- **类型表与参数表分工。** [八种缓动归档](../../../../Apps/LingTai/stations/archive-bot/knowledge/archive-book/entries/2026-10-17-easing-types-cheatsheet-xhs/KNOWLEDGE.md) 用于检索 overshoot、elastic、bounce、steps 等类型，本页用于场景判断和标准参数。旧表的 `(.4,0,1,1)`、`(0,0,.2,1)` 是自定义变体，不分别等同于 CSS `ease-in`、`ease-out`；不能原样当标准别名复制。spring/分段缓动按所选运行时确认，不能靠单条 Bézier 冒充。

## 最小 JS 配置示例（不是新动画控制器）

只演示候选参数如何交给项目已有 WAAPI 动画所有者；时长由项目传入，视频没有提供毫秒值。`role` 来自内部已选用途，不是外部自由输入；项目已有 token 时使用原 token，不另建平行动效系统。

```js
const easingByRole = {
  constant: 'linear',
  enter: 'cubic-bezier(0, 0, 0.58, 1)',
  leaveAccelerating: 'cubic-bezier(0.42, 0, 1, 1)',
  relocate: 'cubic-bezier(0.42, 0, 0.58, 1)',
};

function motionOptions(role, durationMs, reducedMotion) {
  return {
    duration: reducedMotion ? 0 : durationMs,
    easing: easingByRole[role],
  };
}
```

调用方仍负责从当前画面接续、取消旧动画、提交终态和管理焦点，不应把示例扩展成按时长关闭弹窗的定时器。这里 reduced motion 是明确的直接状态转换选项；零时长本身不负责更新 DOM、焦点或状态播报。CSS 项目可以直接采用表中关键字/四参数，不需为选曲线引入 JS 依赖。自定义品牌曲线先在项目中确认，再复用其既有语义 token。

## 最小验收与证据边界

在目标项目比较同一元素、同一路径与时长的候选曲线：输入后是否及时可见、入场是否稳定落位、离场是否拖沓、场内移动能否跟踪。检查正反向、快速开关/重入、中断后的连续性和明确终态；恒速循环检查接缝；减少动态效果时仍有同样的信息与操作结果。遵循原有键盘、触屏和焦点合同，不为这份参考另建验收体系。

来源：本次已读 [2026-11-06 五类运动曲线归档](../../../../Apps/LingTai/stations/archive-bot/knowledge/archive-book/entries/2026-11-06-motion-curves-five-types-xhs/KNOWLEDGE.md) 的 KNOWLEDGE、source、learning，并查看 `assets/curves_overview.png`，参数与总览帧一致；未完整播放 90.7s 视频。八类型归档只核对文本。本页为重新组织的工程选型参考，不复制媒体。视频未给时长、弹簧/阻尼或品牌参数；文档校验不证明动效质量或目标设备表现。
