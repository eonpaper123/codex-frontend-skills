# Stageshow: authored product illustrations and cursor demos

Use for faux product UI in a still, feature card, marketing/docs hero, cursor walkthrough, or bento composition. Do not use it as a production component system, a replacement for a working application, or evidence of a real transaction. Keep the established framework: the upstream kit is React, while the composition method can inform other stacks without a migration.

## Choose the deliverable before the effect

| Output | Starting point | Acceptance focus |
| --- | --- | --- |
| Still / feature card | A recognizable product fragment with one focal result; upstream `examples/static-card` | Readable context, hierarchy, crop, and result at the actual slot size |
| Cursor demo | One meaningful action and its consequence; `examples/hero-demo` | Measured targets, press-before-result, causal motion and a legible payoff |
| System story | A consequence that moves between related surfaces; `examples/payout-flow` | Explain the relationship without adding an unnecessary simulated cursor |
| Bento grid | One leading tile, supporting UI details, and different content types; `examples/bento` | Judge the whole grid, not just each tile; one motion focus and readable reflow |

Use the [UI resource index](ui-resource-index.md) to find fitting source components first. Stageshow owns the authored presentation and rehearsal; [interaction feedback](interaction-feedback-patterns.md) owns genuine button/input response rules. A staged cursor press is not a DOM click: upstream `a.click()` animates the cursor, while `a.set()` changes authored scene state. Do not connect an illustrative script to payments, submissions or other live operations merely to make a demo look convincing.

## Compose a believable fragment

1. Define where it will appear, still versus animated playback, the focal object, the action, the payoff, and what can be omitted. Start from the closest upstream example when the kit fits, keeping its useful layout and replacing its identity with the actual brief; otherwise reuse the project's existing components. Do not copy only the demo's name and call it an adaptation.
2. Preserve enough product structure to explain the task. Put legible words and values on the subject and result; peripheral placeholder bars may simplify an explicitly illustrative screen. They are not permission to fabricate production data, uptime or customer claims. Avoid both an empty wireframe and an unreadably complete miniature screen.
3. Frame at the final display size. Crop supporting content rather than labels, controls or the payoff; give a supporting object a real explanatory role and keep it off important content. Prefer hierarchy from proportion, overlap and surface contrast to repeated bordered boxes. Full windows and uncropped layouts remain valid when the brief calls for them.
4. Design a compact composition instead of shrinking desktop text. Reposition or remove secondary objects while retaining the action and payoff. Upstream values such as a 400×300 card, a 358px phone column or a 390px test viewport are useful examples, not universal breakpoints or accessibility standards.
5. Treat bento as one composition: vary density and content type, establish a lead tile, avoid several competing cursor loops, and keep page headings outside scaled scene canvases. Reflow by readability; do not impose the upstream tile ratios, word budgets, neutral palette or type sizes on an established design system.

## Choreograph causes, not decoration

- Write a short beat sequence ending in an understandable result. Upstream's three-to-five beats and 10–16 second hero loops are starting recipes, not minimum lengths. A single action can be sufficient; reading and task feedback outrank a duration target.
- Measure named scene targets (`data-target`, `rect()` in the kit), including compact layouts; do not guess cursor coordinates. A carried object follows the measured pickup point, a selection follows its text target, and overlays stay anchored. Pointer versus touch cues should match the depicted platform.
- Keep object identity during label, size and layout transitions. Retain exiting content until its departure finishes; let neighbors make room and keep text from stretching. Reuse the main skill's continuity and interruption rules rather than adding another animation owner.
- The result follows its depicted cause. Reset through an understandable undo/close or a concealed scene boundary, not an unexplained visible data rewind. Hold the payoff long enough to read and inspect the seam into the next loop.
- Choose a settled poster that explains the result independently. Reduced motion is an intentional still or simplified presentation, never a frozen half-morph. Keep a text alternative/caption for meaningful information; decorative fake controls must not masquerade as keyboard-operable real controls. Actual playback controls remain accessible, and ongoing automatic motion needs usable pause/stop behavior where applicable.

## Rehearse and inspect the pixels

First inspect the opening and payoff at the shipping wide and compact widths; compare with the chosen reference for hierarchy, framing and density. Only then inspect the full animation, busiest intermediate frames, each press/menu/drag/handoff, interruption, and one loop plus the next start. Check the real host page as well as an isolated preview, since host CSS, clipping and scaling can change the result.

When using the installed kit and its approved tooling, read upstream `references/craft.md`, `framing.md`, `motion.md`, `rehearse.md`, and `verify.md`; add `bento.md` for grids and the relevant `kit.md` API entries. The upstream capture workflow is:

```sh
node scripts/film.mjs "<preview>/?capture=<example>" --select '#example' --still --out still.png
node scripts/film.mjs "<preview>/?capture=<example>" --gate
node scripts/film.mjs "<preview>/?capture=<example>" --width 390 --gate
node scripts/film.mjs "<preview>/?capture=<example>" --states --gate
```

Commands are instructions, not evidence of execution. Use the real selector/route and target widths; inspect the generated contact sheets and live playback. A clean gate or virtual-clock geometry check does not prove visual quality, frame rate, keyboard behavior or touch behavior. Missing/short capture coverage remains unverified. Fix composition before motion polish; do not hide a failing object just to silence the detector. Record what was reused, changed, captured and not checked in the project's existing acceptance notes (upstream calls this `REHEARSAL.md`).

## Installation, dependencies and rights

- [Upstream repository](https://github.com/benjitaylor/skills/tree/main/stageshow), [skill](https://github.com/benjitaylor/skills/blob/main/stageshow/SKILL.md), and [README](https://github.com/benjitaylor/skills/blob/main/stageshow/README.md). Source reviewed at commit `802057409787133703c56001080169e347305572`, package version `0.1.0`. These identify the reviewed snapshot, not a claim that future upstream releases match it.
- The upstream install entry is `npx skills add benjitaylor/skills --skill stageshow`. A Codex skill installer can instead copy the `stageshow/` directory with its `SKILL.md`, kit, examples, references and tools. Skill installation is not runtime dependency installation; follow the host's skill-discovery rules. If absent, this standalone recipe still applies with the project's existing components; do not auto-install it.
- Kit: React 18+, react-dom, and lucide-react for relevant kit parts; no third-party animation runtime. Preview: Node ≥20.19, Vite/TypeScript and declared development dependencies. Filming: playwright-core plus local Chrome or `CHROME_PATH`; CSS checking additionally uses postcss. Inspect scripts before execution and install only in the authorized project or isolated test workspace, never an unrelated application's directory.
- [MIT](https://github.com/benjitaylor/skills/blob/main/stageshow/LICENSE) covers upstream source; preserve Benji Taylor's notice when copying code. [NOTICE.md](https://github.com/benjitaylor/skills/blob/main/stageshow/NOTICE.md) excludes bundled app-icon artwork from that blanket grant, identifies CC0 example photos, and points to per-asset brand notices (MIT/Apache-2.0/CC0 and official brand terms). No third-party fonts are bundled according to the reviewed notice. MIT does not grant trademarks or endorsement; use approved assets for the depicted product. This reference summarizes methods and redistributes no upstream kit or media.

## Small documentation-level exercise

Brief: an explicitly illustrative feature card shows a user changing a button's accent color in a generic editor. Reuse the project's control and palette; use no borrowed product logo. Plan the beats as select button → open anchored color picker → choose swatch → button updates → hold the result. Only the chosen layer, color value and result need detailed text. Frame the picker and button whole; compact mode moves the inspector rather than scaling all text. The poster shows the final color with a readable caption. The authored click updates scene state only, not a real service.

Review questions: can the viewer identify the result without motion; does the picker fit in both crops; do measured targets still align after resize; does the reduced-motion poster explain the same feature; is the scene clearly an illustration rather than proof a live product operation succeeded? This is a reproducible planning exercise, not a rendered-demo acceptance claim.

## Reference-led demo and Bento Grid workflow（参考驱动演示与主次层级）

Apply these three practical rules within the composition and rehearsal requirements above:

1. **Start with one interaction.** Choose one action, a visible consequence and an understandable reset before expanding to a multi-scene story. For example, an illustrative inbox can show swipe → row departure and gap closure → count change → undo. Preserve item identity through the return; this is an authored scene, not a production archive operation.
2. **Use the actual product's visual evidence.** Start with available, authorized screenshots, App code/components and design tokens; map typography, color, spacing and shell treatment before inventing a look. Existing local components can be sufficient: do not require a new screenshot upload when the needed reference is already present. Remove sensitive content from demo inputs and exports; access to local product code does not authorize sending it to an external service.
3. **Plan Bento hierarchy across the whole grid.** Give the lead tile the main feature story; assign supporting tiles distinct jobs such as a UI closeup, a stat, a relationship diagram or an integration collection. Share the product's tokens and spacing rhythm while varying information density and visual weight. Equal-sized tiles are valid when hierarchy remains clear. Do not invent a metric to fill a tile: use substantiated values or clearly labeled illustrative data. Retain the lead story in compact reflow and avoid competing autonomous loops.

### Three steps: reference → plan → capture/review

1. **Reference:** identify the target slot/platform, shipping wide and compact sizes, reusable product UI/tokens, and the single result viewers should understand.
2. **Plan:** choose the closest fitting example or existing component; write action → consequence → payoff → reset, select the settled poster, and assign each Bento tile a role if a grid is required. Start with the one interaction before adding supporting scenes.
3. **Capture/review:** render in the real host, inspect opening and payoff at both target sizes, then inspect playback, intermediate frames and the next-loop seam using the rehearsal checks above. Correct hierarchy, crop and text readability before fine motion; report what was actually observed rather than treating a prompt or completed plan as rendered acceptance.

### Learning-source example and evidence limits

The archived Stageshow video (`6aea06c20000000016012e0b`, learning package msg1714) combines multiple examples. Frame `05-claude-command.png` requests a Fernline demo; `06-skill-running.png` instead shows a Kestrel iPhone plan: reference screenshot, `swipe` starting example, left swipe, row collapse, count 5→4, undo. Do not merge these into one verified product/run. Frame `07-plan.png`, despite its filename, shows a Fernline Bento result with a leading feedback UI and supporting stat, integrations, ranking and status tiles; its displayed percentage is example content, not a verified customer claim.

Frame `08-iphone-inbox.png` shows a dark Inbox, count 4, one detailed issue and peripheral placeholder bars. A still does not prove a loading transition, a functioning swipe/undo loop, or a successful live operation. The narration supports describing an interaction and supplying screenshots or code; the three practical rules above are a synthesis with the existing Stageshow guidance, not a verbatim transcript or a measured speed/quality claim.
