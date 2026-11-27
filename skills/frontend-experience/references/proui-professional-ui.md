# ProUI for professional desktop and tool interfaces

Use this reference when the task is a professional workstation: a multi-panel editor, DAW, video or image tool, game engine, PCB workspace, or mission planner. It captures a commercial product option and its interaction patterns; it is not a default component library for ordinary sites.

## What it offers

[ProUI](https://pro-ui.dev/) sells editable-source components and application templates for React/Electron, SwiftUI, and GPUI. Its value proposition is the workstation interaction grammar and composed workspaces, rather than a large count of basic controls.

As checked on **2026-10-30**, the official site advertises a React catalog of 77 components and 107 icons, plus six application templates. The supplied GPUI README reports 76 components; counts can differ by platform or catalog revision, so treat these as product claims and inspect the current target-platform registry before selecting a source package. The React guide requires React 19, TypeScript, Tailwind CSS 4, and shadcn. SwiftUI is delivered as a local source kit; GPUI is a Rust source crate and its official guide currently targets GPUI 0.2.2 / Rust 1.92. Check the live guide for current platform availability and prerequisites.

The main offer is workstation controls (Controls, Bars, Panels, and 21 Forms & inputs categories) composed with familiar shadcn families. Six example workspaces are:

| Template | Intended workspace |
| --- | --- |
| Forma | Image editing |
| Cadence | Digital audio workstation |
| Splice | Video editing |
| Foundry | Game engine |
| Trace | PCB design |
| Apogee | Orbital mission planning |

Each template is presented as a web app plus a thin Electron project. Treat its processing, simulation, and domain operations as demonstration starting points; inspect the actual source and replace simplified behavior before relying on them as production engines.

## Decide whether to use it

- For editors, DAWs, video/image tools, game engines, PCB work, mission planning, or another high-density multi-panel workstation, inspect the ProUI template and component contracts before building controls and panels from scratch.
- For marketing pages, simple dashboards, and lightweight forms, start with the project's design system or a free option such as shadcn, Radix, or Base UI. A professional-tool library does not create professional product behavior by itself.
- If its visual system conflicts with the product, reuse only the needed interaction contract or component and keep the existing brand, accessibility, keyboard behavior, and app architecture.
- Compare time saved in precision controls and workspace composition against license cost, target-platform maturity, integration work, and the cost of owning copied source.

## Interaction contracts worth preserving

ProUI's examples are useful for the small behaviors that make desktop tools feel deliberate. Confirm the selected component's actual implementation before relying on these details:

- **Controls:** Button, Slider, Menu, and Knob. Check pressed-state continuity across frames; sliders support value entry, drag, keyboard, and reset, while knobs track the gesture. Keep value changes reversible and make the thumb land precisely.
- **Bars:** Action Bar, Sub Bar, Toolbar, and Scopebar. Reserve enough trigger width for the longest label and keep selection/action state legible in dense groups.
- **Panels:** Titlebar, Inspector, Disclosure Group, and Statusbar. A collapsed disclosure can retain a concise value summary. Keep status information quiet but findable.
- **Forms and inputs:** the guide describes 21 input categories; choose by the task and inspect keyboard, focus, value-entry, reset, and disabled behavior rather than copying surface styling alone.
- **Electron:** titlebar drag regions must exclude interactive descendants with `pro-no-drag`; native window buttons and OS actions still belong to the host bridge.

Keep keyboard access, visible focus, correct names and values, and state restoration when adapting any desktop pattern. Do not treat a live demo as an accessibility or production-readiness audit.

## React installation and agent discovery

Read the official [agent catalog](https://pro-ui.dev/llms.txt) and [setup guide](https://pro-ui.dev/guide.md) first. The catalog says `pro-button`, `pro-titlebar`, and `pro-theme` are free without a registry token. The normal source-install command is:

```sh
npx shadcn@latest add @proui/pro-button
```

Direct registry URLs are also supported, for example:

```sh
npx shadcn@latest add https://pro-ui.dev/r/pro-button.json
```

The shared `pro-theme` styles are installed automatically as needed. Paid registry entries and app templates require an authorized license token. Do not put a bearer token into the registry configuration unless it is actually available: the official guide warns that a configured authorization header can make even free installs require the token. Do not install anything for a task that only asks for a recommendation or reference.

Official live examples: [image editor](https://pro-ui.dev/examples/image-editor), [DAW](https://pro-ui.dev/examples/daw), [video editor](https://pro-ui.dev/examples/video-editor), [game engine](https://pro-ui.dev/examples/game-engine), [PCB designer](https://pro-ui.dev/examples/pcb-designer), and [mission planner](https://pro-ui.dev/examples/orbital). The requested `agent-brief.txt` URL was not found at the time checked; use the current `llms.txt` and guide instead.

Source placement follows the project's shadcn aliases/configuration; `components/ui/pro-button.tsx` is a typical destination, not a path to force onto another architecture. Inspect the registry's declared dependencies and shared styles before an authorized install.

## Price and license boundary

The official pricing page currently lists **US$99 once for one platform** (React, SwiftUI, or GPUI) and **US$149 once for all three**, with the Complete Bundle including a Native SDK when it ships. The pricing copy says lifetime updates, unlimited projects and seats, commercial use, and the right to keep and modify the source. These are vendor claims; recheck the live offer and applicable license before purchase or delivery.

The homepage FAQ explicitly permits client work and products you sell, and prohibits redistributing ProUI itself as a competing component library or template kit. Do not confuse a finished client product with resale of reusable development assets. For cases not explicitly settled there, such as transfer of a standalone source kit, check the actual purchase/license terms before distribution. Free registry entries may be installed without a paid token, but still retain their stated license and attribution requirements. SwiftUI and GPUI source kits have separate platform-specific access requirements; follow their official setup guides.

## Limits and anti-patterns

The supplied 39-second promotional video is not an independent review. Treat the GPUI port as an early candidate until its target platform, packaging and interaction behavior are demonstrated in the actual project.

- Do not buy or add a full workstation library to make an ordinary page look more “professional.”
- Do not copy a paid template from its live preview into a project or represent it as free/open-source.
- Do not assume a component's polish proves its accessibility, performance, platform parity, or long-term maintenance; independently test the target version and surface.
- Do not copy visual styling while dropping keyboard input, focus management, drag-region exclusions, precise value editing, or recoverable state.
- Do not treat the simplified processing or simulation in a template as a production-grade domain engine.

### Official sources checked

- [ProUI homepage and current pricing](https://pro-ui.dev/)
- [Machine-readable component and install catalog](https://pro-ui.dev/llms.txt)
- [React setup guide](https://pro-ui.dev/guide.md)
- [GPUI setup guide](https://pro-ui.dev/guide/gpui.md)
