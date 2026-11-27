# Blossom Carousel（jespervos/blossom-carousel，Apache-2.0）

「第一个基于浏览器原生滚动、而不是替换它」的轮播库：保留真实滚动容器的性能与可访问性，只额外给指针设备加一层物理拖拽。

来源：https://github.com/jespervos/blossom-carousel（README 摘录，2026-11-26）

## 特性

- 原生滚动：完整性能与无障碍能力（键盘、屏幕阅读器、滚动语义）。
- 拖拽：所有指针类型的自定义物理拖拽。
- 导航控件：Previous / Next / Dots，dot 可自定义渲染。
- 无抽象：兼容所有原生 Web API；可用 CSS scroll-snap、position: sticky、scroll-driven animations。
- 触屏 0kb：只在检测到精细指针设备时才加载。
- 框架就绪：React / Vue / Svelte / Web Components 组件。
- 实验性循环滚动（cyclical）。

## 安装

| 框架 | 命令 |
|---|---|
| Vue | npm install @blossom-carousel/vue |
| React | npm install @blossom-carousel/react |
| Svelte | npm install @blossom-carousel/svelte |
| Web Component | npm install @blossom-carousel/web |
| Core | npm install @blossom-carousel/core |

文档站：https://blossom-carousel.com/docs/（含 examples 与 Embla / Swiper / Splide / Slick / Flickity 的迁移指南）

## 它自带的 Agent Skills（重要）

Blossom Carousel 官方提供 Agent Skills，让 AI 编程助手拿到该库的专用指导：

    npx skills add https://www.blossom-carousel.com

安装后 Cursor / Claude Code 等兼容 agent 可自动发现并使用。本技能不复制它的内容，只指路——需要更细的 API 时先装它的官方 skill 或读文档站。

## 在 design-handoff 中的用法

- 适用：需要「原生滚动手感 + 指针拖拽」的轮播/画廊/卡片带；尤其是不想引入重型轮播抽象时。
- 不适用：需要完全自绘的物理动画（那更适合自己写 + DialKit 调参）。
- 验收：触屏上不加载 JS 仍可滚动；桌面拖拽有惯性且松手不弹回；键盘/屏幕阅读器可用。