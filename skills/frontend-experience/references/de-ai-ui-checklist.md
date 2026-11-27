# De-AI UI: Business Clarity Before Decoration

Use for “去 AI 味”, generic generated UI, or business-dashboard polish, including a small component change. This is a scoped critique lens, not a universal style preset or evidence of whether AI authored a screen. Preserve the project's brand, contrast, accessibility and useful information density. Reuse [dashboard composition](dashboard-composition.md) for decision hierarchy and data semantics; do not restart a redesign for a local fix.

## Seven lessons

1. **Reduce competing surface effects.** When broad purple/blue gradients, glow or glass obscure financial content, identify which treatment competes with meaning and rebalance color, surface effects and hierarchy from the actual brand, content and task. Keep strong color where it carries brand, series, status or action meaning. The case's black/gray treatment is one solution, not a neutral-base default or a ban on branded color, gradients, glass or light themes.
2. **Remove decorative hype from metrics.** Replace emoji and exaggerated punctuation such as `🔥 +12%!!` with a readable value and valid comparison, such as `+12% vs last month`. Keep meaningful icons and accessible labels; punctuation alone is not evidence of poor design.
3. **Write operational copy.** Prefer the actual reporting period, metric name, unit and comparison basis to promotional greetings or excitement. Distinguish percentage change from percentage-point change, and month-over-month from year-over-year. A month name is an example, not a hard-coded reporting period.
4. **Simplify component framing.** Where pills, badges and oversized radii all compete, use the established ordinary card geometry, restrained borders and fewer status decorations. Preserve genuine tags, filters, severity markers and adequate interaction targets. Quiet separators must not erase boundaries needed to identify controls or understand data.
5. **Make hierarchy follow real tasks and data.** Distinguish navigation, page identity, metric summaries and chart/detail regions by purpose. Use actual amounts, periods and plan/member counts when relevant; do not invent numbers or add irrelevant KPIs to make a mockup appear real. Clearly label illustrative data and show honest empty/error states when data is unavailable.
6. **Use a stable spacing system.** Reuse project spacing tokens for grouping, alignment and density rather than random large gaps. `8/12/16/24` are examples; the supplied case annotation `8–46px` is not a token scale to copy. Account for content, localization, zoom and target sizes rather than enforcing one pixel ladder.
7. **Make charts interpretable.** Choose appropriate axes/scales, units, time ranges, series labels or legends, and positive/negative treatment when the data needs them. Do not add meaningless negative zones or redundant legends to every chart. Replace decorative bars or glow with truthful scale and comparison; preserve readable labels and non-color cues.

## Post-generation self-check（生成后自检）

Apply only to the changed surface; the arrows below are candidate corrections when the listed treatment harms the task, not automatic replacements.

1. Large purple/blue gradients, glow or glass competing with content? → Reassign color and effect weight from the actual brand, content and task; keep intentional brand and semantic treatment that remains readable rather than automatically replacing it with a neutral base.
2. Emoji, `!!`, or promotional welcome copy competing with business meaning? → Use neutral operational copy and the actual period/comparison basis.
3. Too many pills, colored badges or oversized corners? → Consolidate to project radii, restrained borders and a few meaningful status markers; keep control and status semantics.
4. Specific, credible data? → Check relevant amounts, currency, months, year/month comparison and plan/member counts against the source. Never manufacture production values.
5. Stable spacing tokens? → Reuse the project's scale; `8/12/16/24` illustrates consistency, not a required system.
6. Charts behave like a real product? → Verify scale, units, time range, legend/direct labels and sign treatment as applicable, with representative data and readable accessible output.

Inspect the resulting target surface, not just source code: hierarchy, label wrapping, focus/contrast, responsive density and representative data must remain usable. Use the existing skill verification gate; this checklist is not a substitute for runtime acceptance.

<a id="squint-test"></a>
## Blur-assisted spacing check（模糊法 / squint test / 眯眼测试）

Use for a component or layout whose 视觉间距、留白 or 视觉重心 feels wrong despite numerical alignment; it is also useful outside de-AI critiques. Start from the established grid and spacing tokens, then compare visual weight rather than forcing equal margins or absolute symmetry.

**Operation:** capture the current UI at its intended display size and duplicate the screenshot in Figma/Photoshop; blur the duplicate until glyph detail recedes but groups remain distinguishable. A radius around 1–3% of the reviewed region's short side is only a starting experiment; adjust for region size and display zoom. A temporary DevTools `filter: blur(12px)` on the inspected region is another preview, not production styling or a universal radius; use the screenshot route when a live filter changes layout/positioning. Compare with the original, hide selection guides, and change one factor at a time.

1. **Surrounding whitespace weight:** inspect the four sides and adjacent groups for an unintended heavy/tight edge. Keep deliberate asymmetry and hierarchy; equal perceived weight does not require equal pixel values.
2. **Icon inside its button:** check whether the visible shape looks too high, left or otherwise off-center; an icon may already be optically corrected. Keep any justified adjustment inside the component, preserving the external grid, hit area and focus geometry.
3. **Text-block side margins:** compare the visible glyph edges with the intended text/container alignment, not only the text box. Correct an unintended cramped side while respecting font metrics, baselines, reading direction and the chosen composition; do not center all text or force left/right equality. Reuse [responsive typography](responsive-typography.md) for type-system checks.
4. **Card inner/outer spacing:** judge the relationship between content padding, intra-card groups and gaps between cards. Use the project's token scale to express grouping; proportional rhythm is the goal, not identical inner/outer distances or a fixed ratio.

**Unblurred recheck:** remove the temporary effect and compare before/after at actual size and relevant viewport, theme, text/zoom states. Recheck optical balance, glyph/baseline alignment, wrapping/clipping, focus visibility, hit areas and actual text/control contrast. Accept only a correction that still works in the real UI; a blurred screenshot is not runtime acceptance.

**Scope and source:** blur suppresses detail; grayscale removes color cues, so they can complement each other but neither replaces contrast measurements or WCAG/accessibility checks. This merges the component-local optical-alignment principle from archive #408, preserves #417's composition-specific spacing (no blanket symmetry), and complements the #401/#402 [color review](#color-review) below. Source: [2026-11-19 archived transcript](D:/rawle/Apps/LingTai/stations/archive-bot/knowledge/archive-book/entries/2026-11-19-blur-method-ui-spacing-xhs/source.txt). The transcript and two supplied stills were inspected; the stills show the icon/text examples, not a verified before/after blur comparison. No project UI improvement or perceptual/neuroscience claim was tested in this integration.

## Source and limits

Source supplied by Rawle via LingTai: @heydamir, EmberAI financial dashboard before/after comparison, archive index 321; absorbed 2026-10-28. This reference distills the supplied seven-point breakdown. The original comparison images and reported pixel annotations were not independently inspected in this update, and no before/after usability improvement was measured. Search terms: 去 AI 味, de-AI UI, EmberAI, heydamir, financial dashboard, business copy, restrained components.

<a id="color-review"></a>
## Color review（配色自检，不等于去色）

For a muddy gradient, vibrating boundary, merged shapes or missing visual focus, use the installed `color-audit` skill and its `reference/gradient.md`, `relations.md` and `checklist.md` as needed. Read its **Reviewed qualifications** first: color-space assumptions, grayscale limits and fixed-ratio claims in the original package are qualified there. This is visual/color review, not animation, brand strategy, print certification or a reason to neutralize a branded UI.

Inspect the real fault before choosing adjacent hues/an intermediate stop/an explicit interpolation space, a neutral separator, an outline, or an accent. A composition can already have adequate hierarchy without an accent. Preserve project tokens and semantic colors; judge the result in the colored view and grayscale, at actual size and relevant themes, with the required text/control contrast. If the diagnosed boundary or silhouette fault calls for local geometry, a 1–4px divider or 1–2px outline is an adjustable component-level starting point, not a palette rule or acceptance quota. Derive any color area and visual weight from the brand-color method, content and actual composition rather than a fixed ratio.

Source: archive-bot's 2026-11-06 synthesis of #401 (Ben Design) and #402 (五星设计5X Design). This update read all three packaged references and checked CSS interpolation against [CSS Color 4](https://www.w3.org/TR/css-color-4/#interpolation-space); original videos, historical attributions and print output were not independently validated. No source media or implementation is redistributed here.
