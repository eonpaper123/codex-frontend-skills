# Chart selection and presentation / 图表选型与表现

Use when selecting or reviewing charts in a client interface. Start with the reader's question and data relationship, not a wish for a more unusual shape. These twelve candidates are not exhaustive; ordinary lines, bars and tables remain valid. For whole-page hierarchy, use [dashboard composition](dashboard-composition.md).

## Choose from the data relationship

Before choosing, establish the entities, measure/unit, period or cohort, aggregation and denominator that affect interpretation. Distinguish missing values from zero and identify whether negative values are meaningful. Give a short choice reason: “The reader needs to compare X; this encoding supports Y.” Do not create a separate process document for one chart.

| Relationship / question | Candidate | Required meaning and selection boundary |
| --- | --- | --- |
| 流向：从哪里来到哪里去 | Sankey / 桑基图 | Link width encodes compatible flow quantities; name source, destination and unit, and account for losses or imbalances. Do not invent links or mix money with counts. Use bars/table when tracing dense crossings becomes harder than comparing values. |
| 日历上的活跃密度 | Calendar heatmap / 日历热力图 | Aggregate consistently by day and relevant timezone; distinguish no observation from zero. Keep a shared color domain for comparable calendars. Use a line when precise temporal change matters more than recurring calendar patterns. |
| 多类别或层级构成 | Treemap / 矩形树图 | Area represents nonnegative, additive parts; nesting represents a real hierarchy. Prefer sorted bars for precise comparison, and do not create unreadable tiny labels or silently group categories as “other.” It is not automatically better than a pie chart. |
| 一个有界指标的目标完成度 | Gauge / 半环仪表 | Show value, unit, range and target; define what overachievement means and do not silently clamp it to 100%. Progress bars or bullets are often clearer for compact/multiple comparisons. The arc is optional presentation, not extra evidence. |
| 流程目前到哪一步 | Stepper / 节点步骤图 | Derive actual step count and completed/current/pending/error states from the workflow. Five dots are an example, not a limit; equal spacing does not imply equal effort, elapsed time or quantitative completion. |
| 同一群体的阶段转化与流失 | Funnel / 漏斗图 | Stages must describe a comparable cohort/window and nested progression; state count and rate denominators. Do not force unrelated counts into a narrowing funnel or infer the cause of loss from shape alone. |
| 起点经增减贡献到终点 | Waterfall / 瀑布图 | Opening total plus signed changes must reconcile to closing total. Anchor totals clearly, label signs, and avoid counting subtotals twice. Useful for revenue-to-profit bridges, not unrelated category comparisons. |
| 指标旁的简短时间趋势 | Sparkline / 迷你折线 | Retain time order, period and a readable headline value/unit. Do not turn missing periods into zero or silently interpolate. Share domains when comparing magnitude; label independent scaling if only shape is being compared. |
| 同一对象的两个时期或条件 | Dumbbell / 哑铃图 | Label both endpoints and compare like-for-like measures on one scale. Missing endpoints are not zero; the connecting line expresses a difference, not a causal explanation. |
| 实际值对目标值 | Bullet / 子弹图 | Show actual value, target, unit and readable baseline. Add qualitative bands only when thresholds have real definitions; “above target” is not always good, such as cost or defects. |
| 一个或多个总量的内部构成 | Segmented/stacked bar / 分段或堆叠条 | Parts need mutually exclusive, complete definitions and a common denominator. Label 100% normalization and show totals when their differences matter; interior segments are weak for exact comparison. Negative values are not ordinary nonnegative part-whole composition. |
| 排名与大小比较 | Horizontal ranking bars / 横向排行条 | Sort by the metric used for rank, with a clear tie policy where needed; allow space for full category names. Preserve natural time, stage or ordinal order when that relationship matters more than rank. |

## Seven presentation decisions

1. **Palette expresses meaning.** One hue with ordered lightness is a useful candidate for ordered magnitude, not a rule for nominal categories. Record the number and roles of distinguishable data hues, excluding neutral surfaces; keep category meanings stable. Use diverging colors around a meaningful reference or semantic colors where justified. Avoid rainbow ordering and do not rely on color alone: labels, position, shapes or patterns must carry the distinction too.
2. **Remove redundant gridlines, not reading aids.** Remove decorative/heavy grids when direct labels make them unnecessary. Retain the zero baseline, useful ticks, reference/target lines and restrained grids when they support comparison. Inspect whether a reader can still estimate an unlabeled value.
3. **Label directly where it reduces lookup.** Supply the needed value, category/series and unit, not a number without meaning. Label selected points/endpoints when every label would collide; a legend remains legitimate for dense multi-series charts. Essential facts must not exist only in hover tooltips.
4. **Order for the question.** Sort ranking bars by the chosen measure; preserve chronology, workflow and meaningful ordinal order. Keep category order and color semantics stable across charts being compared unless the changed ordering is the point and is clearly shown.
5. **Give attention a destination.** One or two annotations are a starting point for a focused story, not a hard cap that suppresses relevant alerts. Mark a genuine peak, exception, comparison or target with its evidence; avoid explanatory prose on every mark or invented causal claims.
6. **Keep scales and definitions honest.** Length/area encodings need an honest zero reference: ordinary bars start at zero, and negative bars diverge from zero. Merely disclosing a truncated bar axis does not repair misleading lengths; choose a position-based dot/line chart when a narrowed range is needed. Nonzero line-chart domains can be useful when visible and justified. Label log scales and do not plot zero/negative values on a log scale. Use comparable domains for comparable metrics, preserve units/periods/denominators and disclose normalization; avoid dual-axis comparisons that imply unsupported relationships.
7. **Interaction clarifies real data.** Keep hover detail available through keyboard and touch where applicable; show active filters and truthful empty/loading/error states. Animate only when it helps track a change, with a meaningful reduced-motion state. Do not animate values into a misleading intermediate story or add a library solely for ornament.

## Checkable acceptance

Use the checks relevant to the changed chart. Review real rendered output and a known data sample; a written checklist or chart-library installation is not acceptance.

| Check | Observable pass evidence |
| --- | --- |
| Choice reason | State the reader's question, relationship and why the chosen encoding fits; check the relevant boundary in the table above. |
| Data agreement | Compare displayed totals, selected values, rates and labels with the source sample; missing/zero, cohort, aggregation and denominator agree. Test negative, tied or extreme values only where the data contract allows them. |
| Main-color count | Count and name data-hue roles; each extra hue has a categorical, semantic or divergence purpose. Ordered colors have a readable order and comparison charts reuse the same meaning. |
| Gridlines | List what was removed/retained and why; a reader can locate zero/target and estimate the values required by the task. |
| Direct labels | Values and series/category/unit associations are unambiguous; long labels and dense areas neither overlap nor clip. Essential facts remain available without hovering. |
| Sorting | Rank order matches the selected measure; chronology/ordinal meaning is preserved where needed. Ties and cross-chart ordering do not imply a false difference. |
| Scale and metric definitions | Axis domains, ticks, units, time windows and percentage denominators are visible where needed; bar lengths use zero, normalization/log/independent scaling are disclosed and valid. |
| Small-screen readability | Inspect at the project's supported small width and relevant text zoom; labels, targets and controls remain readable. Adapt the arrangement or detail level deliberately without dropping the main answer or silently changing its meaning. |
| Color-vision and text access | Inspect a color-vision simulation and non-color encodings; necessary text/graphical distinctions meet applicable contrast requirements. Supply an accessible chart name and a meaningful text description, with a structured data table or equivalent detail where needed. Do not flatten a navigable table into one long accessible label. |
| Interaction, if present | Exercise keyboard, touch, filter changes and reduced motion on the target surface; visible values, selected state and accessible information remain synchronized. |

## Provenance and non-adopted claims

- Learning package #425, 2026-11-08: [archived source transcript](D:/rawle/Apps/LingTai/stations/archive-bot/knowledge/archive-book/entries/2026-11-08-12-chart-types-ai/source.txt), [integration brief](D:/rawle/Apps/LingTai/stations/archive-bot/work/codex_msg_chart_selection_1984.md), [original post](https://xhslink.cn/o/1AmaPzMRiSK). This integration inspected the transcript, not every video frame. The twelve candidates and three closing style tips come from the source; the expanded seven-decision framing combines archive synthesis with the qualifications here, not seven verbatim author rules.
- Accessibility basis: [W3C WAI — Complex Images](https://www.w3.org/WAI/tutorials/images/complex/) supports identifying a chart and exposing its essential information, including values, scales, relationships and trends, through appropriate text/structured detail. This does not prove any future chart has passed accessibility testing.
- Do not adopt “ordinary line/bar charts are ugly,” “treemaps always beat pies,” “remove all grids,” “only one hue,” or “five workflow steps” as universal rules. They ignore the question, encoding and data structure.
- The author's advertised skill/code was not publicly supplied in this package. Do not claim it is installed, reproduce unseen code, or seek private access on the user's behalf. This reference adds selection guidance only: no component code, runtime dependency, production change or rendered demo is delivered by this integration.
