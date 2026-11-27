# Responsive typography

Use this reference when establishing or materially changing a responsive type system. The goal is a durable hierarchy that works with real content, real font metrics, language, localization, zoom, and platform text scaling—not a copied screenshot scale.

## Production rules

1. **Separate semantics from appearance.** Choose `h1`–`h6` from document structure, then map them to visual roles such as display, title, heading, label, and body. Do not change heading level merely to obtain a size, and do not assume every `h1` must use the largest display token.
2. **Build roles from content and containers.** Define only the roles the product needs. Use `rem`/`em`, unitless line-height, and `clamp()` only when fluid interpolation improves the real layout. Breakpoints belong to content failure points, not to a specimen's device labels.
3. **Measure text in the script being shipped.** A Latin measure expressed in `ch` is at most a starting hypothesis. For Chinese and mixed CJK/Latin content, inspect actual characters per line, punctuation, word breaking, scanning, and reading context; do not apply an English character-count target mechanically.
4. **Tune line-height with the actual font.** Size, weight, x-height, script, column width, and density all affect vertical rhythm. Headings often need a tighter line-height than body copy, while Chinese or mixed-script paragraphs can require more room. Validate rather than copying a percentage.
5. **Treat tracking as typeface-specific.** Start from the font's kerning/default tracking. Broad negative tracking—especially in body or CJK text—can create collisions and poor punctuation rhythm. Verify uppercase, numerals, variable-font optical sizing, fallback runs, and every weight actually used.
6. **Validate font delivery.** Confirm the intended family and glyph coverage, correct weight files or variable axes, fallback metric shifts during loading, and synthetic bold/italic behavior. A design review performed with a missing or substituted font is not type-system acceptance.
7. **Accessibility is a layout state.** Preserve browser zoom and platform text scaling. Verify at 200% browser zoom where applicable, narrow reflow, long localized labels, large text/Dynamic Type on native targets, and that content is neither clipped nor replaced by ellipses where meaning is lost.

## Archived marketing-page specimen

Source: `D:\rawle\Apps\LingTai\stations\archive-bot\knowledge\archive-book\entries\2026-09-28-web-typography-guide-xhs`. Table sizes are CSS-pixel examples; the recording's Desktop 1440 / Tablet 1439–800 / Phone labels are not mandatory breakpoints. Native platforms retain their own text styles and scaling.

The archived tutorial showed one responsive marketing-page treatment. Keep these numbers only as provenance and a test specimen—not global defaults:

| Token in source | Desktop | Tablet | Mobile |
| --- | ---: | ---: | ---: |
| H1 | 80 | 64 | 44 |
| H2 | 56 | 56 | 32 |
| H3 | 32 | 32 | 28 |
| H4 | 20 | 20 | 18 |
| Large body | 18 | 18 | 16 |

The same specimen proposed body line-height `140–175%`, heading line-height `100–120%`, Latin line length `50–60` characters, body tracking `-2%`, heading tracking `-6%`, and all-caps tracking `+1%`. These are source-example values, not universal defaults. They require re-evaluation for the chosen font, language, content density, and accessibility target; the negative tracking values are especially unsuitable as an automatic CJK rule.

## Acceptance pass

If deliberately translating design-tool tracking relative to font size, −2%/−6%/+1% correspond to −0.02em/−0.06em/+0.01em; do not adopt them automatically. `ch` measures the zero-glyph advance, not arbitrary characters or Chinese character count. Keep user text-spacing overrides usable without clipping, and avoid viewport-only font sizing that defeats enlargement.

- Render representative short and long headings, paragraphs, lists, data, names, URLs, and error/status text—not lorem ipsum alone.
- Include Chinese, Latin, mixed-script, punctuation-heavy, numeric, and localized samples that the product will actually show.
- Inspect all shipped font weights after the webfont or app font has loaded, plus the intended fallback/loading state.
- Check target viewport widths, orientation or window resizing, 200% zoom where applicable, and native text scaling.
- Confirm semantic outline separately from visual hierarchy with accessibility tooling or the rendered accessibility tree.

## Editorial text pass（归档 #421，2026-11-07）

用于正文、长文与中西文混排的局部验收，不替换上面的响应式规则。[来源口播](D:/rawle/Apps/LingTai/stations/archive-bot/knowledge/archive-book/entries/2026-11-07-typography-6-steps-xhs/source.txt)提出六个检查维度；数字是作者建议，不是六条硬标准。

1. 层级由语义与阅读优先级决定，用现有字号/字重/空间角色区分；不把“标题和正文要么一样、要么差很多”当唯一比例。
2. 正文 `line-height: 1.5` 是试排起点，大标题可更紧；依语言、字形和容器调整，检查放大与用户文字间距覆盖时不裁切。
3. `45–75` 字符是来源明确限定的西文行长建议；不能按 `ch` 当中文字数，也不能为凑行长破坏窄屏重排。
4. “字体不超过两种”指减少随意的展示字体，非技术上限；中西文字体配对、代码字体与缺字替补不算设计失败。先利用已有家族字重，核实实际字形和授权。
5. 中西文间约 `1/4` 字宽是来源建议，不给整段自动插空格或改写用户原文；按字体、语言、标点与排版引擎决定间距，检查复制粘贴、搜索和选择内容不被破坏。
6. 按标点类别检查行首/行尾禁则；尽量避免孤立段尾单字，但不能靠大量不换行空格、强制换行或不可拆长串制造溢出。先确认语言标记与目标引擎的换行能力，再在代表性窄宽/字号中检查。[W3C 中文排版需求](https://www.w3.org/TR/clreq/)用于语言规则参考，其当前版本为 Group Note Draft，并非浏览器支持保证。

本次读取源文本与标准参考，未复看视频或渲染任何具体页面；海报的自由文字构图不反向改变正文阅读顺序。
