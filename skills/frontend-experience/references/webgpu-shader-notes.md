# WebGPU shader engineering / WebGPU 渲染工程

Search: `WebGPU`, `WGSL`, `shader`, `vgpu`, `typed bindings`, `Gpu context`, `explicit frame`, `Dawn`, `GPU 特效`, `像素回归`.

## When it changes the implementation choice

Consider [vgpu](https://github.com/vercel-labs/vgpu) only when custom GPU effects, compute, or a deliberate browser/headless rendering path serves the task and the actual target supports WebGPU. Examples: pointer-driven refraction or a procedural background beyond CSS/SVG; a GPU visualization with a defined data-to-pixel mapping; repeatable stills from the same shader for an approved image-export workflow. A simple control transition does not need it. Preserve working Three.js/WebGL/native renderers unless a concrete requirement justifies changing that layer.

## Reusable engineering patterns

1. **Typed shader boundary:** use the selected version's WGSL module/reflection integration to derive binding names, types and layouts instead of duplicating handwritten declarations. Match the build plugin and shader import contract to that project. Types reduce host/shader drift; they do not prove shader compilation on the target, correct pixels or frame time.
2. **Explicit context ownership:** pass the `Gpu` returned by `init()` through the renderer's resources and operations. Define who acquires and disposes it and its resources; avoid hidden singleton state. This is a lifecycle boundary, not a rule that an entire product may have only one GPU context.
3. **Explicit frame/pass ownership:** keep passes, targets, clears, draws and input/time updates visible in one owning render loop. For vgpu, the README illustrates `frame(gpu, f => f.pass(target, effect))`. Do not add a second loop that competes with the project's existing frame owner.
4. **Measured delivery budget:** prune unused shader declarations and measure the actual shipped feature with the project's build/compression settings. Set a project-specific CI budget and inspect an increase before accepting it. The upstream README's 25KB gzip fullscreen-effect fixture is not a ceiling for every effect, the whole library, Node/Dawn dependencies or total application delivery; bundle size is not GPU performance.

## Runtime and tool selection

| Surface | Appropriate evidence and boundary |
| --- | --- |
| Browser WebGPU | Actual adapter/features, target browser/device, integration, accessibility outside the canvas, resize/DPR and frame-time measurements. Documentation or Node output does not establish browser support. |
| `vgpu/node` with Dawn | A headless rendering candidate for batch images or deterministic frame capture after that backend is configured and exercised. Headless does not mean CPU-only, universally GPU-free, or real-time; backend availability and performance need their own evidence. |
| `vgpu/mock` | Deterministic checks of the API/resource/command behavior its implementation models. Do not treat mock success or mock-returned bytes as evidence of real shader pixels. Use the [rendering regression recipe](../../verification-loop/references/rendering-regression.md) for the separate real-pixel gate. |

For future authorized use, inspect the project's package manifest/lockfile and use its existing local CLI and bundled docs. The documented commands include `docs`, `examples` and shader `check`; these are discovery/static checks, not visual acceptance. Prefer an already-resolved local binary or `npm exec --no -- vgpu …`; bare `npx vgpu` may install a missing package, so it is not a read-only presence check. Inspect matching example source before adaptation and retain applicable MIT notices; do not install a library merely to read this note.

## Source and absorption boundary

Checked 2026-11-19 against the official **canary source and hosted documentation**, not an installed vgpu version:

- [README](https://github.com/vercel-labs/vgpu/blob/canary/README.md): typed WGSL, explicit context/frame and runtime separation; its size claim is fixture-specific.
- [Official skill source](https://github.com/vercel-labs/vgpu/blob/canary/skills/vgpu/SKILL.md): a thin router to package-versioned docs, not an API reference to copy into this skill.
- [MCP guide](https://vgpu.sh/docs/mcp), [agents.md](https://vgpu.sh/agents.md), [llms.txt](https://vgpu.sh/llms.txt): current docs describe read-only hosted discovery and version-matched local documentation. Skill/MCP **source and documentation now exist**; this supersedes the archive's “待核” snapshot only at that evidence level. Neither is installed or connected by this integration. A docs/examples MCP is not a rendering service; current docs keep local MCP downloads read-only on Windows.

Archive retrieval: `2026-11-19-vgpu-webgpu-for-agents-xhs` (`KNOWLEDGE.md`, `source.txt`, `frame-analysis.md`). Its video is context, not runtime proof; popularity and “CPU 出图” claims are not selection gates. This learning update installs nothing, runs no renderer, changes no production code and publishes nothing. Apply the existing authorization rules before any later dependency/backend setup.
