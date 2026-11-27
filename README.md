# Frontend Experience Skills

一套给 AI 编码 Agent（Codex / Claude Code / Cursor 等，按 Agent Skills 规范）用的前端体验技能包：
**1 个主编排 skill + 5 个专项子 skill**。主 skill 负责判断“该不该做、做成什么样、做完怎么验”，子 skill 在具体场景里被点名调用。

## 目录结构

```
skills/
  frontend-experience/          主 skill：设计判断、技术选型、实现、运行时验证（含 references/ 参考资料）
  ux-writer/                    界面文案：先定策略，再逐屏排信息，最后写与审
  frontend-to-ue/               已有前端 / HTML Demo → 可追溯的 UE 稿（默认输出 HTML 页面地图，需 Figma 时再出）
  review-frontend-production/   前端体检 / 逐页 review：有证据的问题、修复方案、验收条件
  ui-walkthrough/               用例走查：正常 / 等价类 / 边界 / 错误 / 状态流转 / 中断并发，出缺陷清单
  design-handoff-to-ai/         把“说不清的设计意图”翻成 AI 能读能验的输入（草图/时序、等高线高度图、实时调参）
```

## 安装（让 coding agent 自己装）

把下面这段整段发给 Codex / Claude Code / Cursor：

```text
目标：把这 6 个 Agent Skill 装到本机。
仓库：https://github.com/eonpaper123/codex-frontend-skills

步骤：
1. 把仓库克隆到临时目录（不要克隆进项目仓库）。
2. 把 skills/ 下的 6 个目录整体复制到 skills 根目录（Codex：~/.codex/skills/；Claude Code：~/.claude/skills/）。
   六个目录必须保持同级：frontend-experience、ux-writer、frontend-to-ue、review-frontend-production、ui-walkthrough、design-handoff-to-ai
3. 约束：只复制，不改写任何 SKILL.md；已存在同名目录先备份再覆盖；不装依赖、不改生产代码、不推送远端。
4. 验收：列出 6 个目录并确认各有 SKILL.md；报告目标路径与总文件数；说明是否需新开会话生效。
```

一句话版：

> 把 https://github.com/eonpaper123/codex-frontend-skills 里 skills/ 下的 6 个 skill 装进 ~/.codex/skills/，六个目录保持同级，只复制不改内容，装完列目录和文件数给我验收。

装完新开会话生效；验收就问 agent “你现在有哪些前端相关 skill”，或直接让它“给这个页面做上线前体检”，看会不会走 `review-frontend-production`。

## 安装（手动）

1. 把仓库里的 `skills/*` 整体复制到 Agent 的 skills 目录：
   - Codex：`~/.codex/skills/`
   - Claude Code：`~/.claude/skills/`
2. 六个目录必须**保持同级**——主 skill 的专项路由表按 skill 名字（`ux-writer`、`frontend-to-ue`、`review-frontend-production`、`ui-walkthrough`、`design-handoff-to-ai`）点名调用，缺一个就少一条能力。
3. 新开会话生效（Codex 启动时扫描 skills 目录）。
4. 自检：确认 skills 目录下每个子目录都有 `SKILL.md`。

## 每个 skill 管什么

| Skill | 触发场景 | 版本 |
|---|---|---|
| `frontend-experience` | 新建或实质性改版的网页 / App / 小程序 / 桌面 / 2D·3D 前端体验；从设计判断到实现到验证的一条链 | 主线（含 34 份 references） |
| `ux-writer` | 面向用户的文案、按钮标签、空态 / 报错、微文案审查；AI 写的界面“太啰嗦 / 不像人话 / 一物多名” | 2.3 |
| `frontend-to-ue` | 已有前端或 Demo 要变成交接稿；需要页面地图、状态与跳转可追溯 | 4.1 |
| `review-frontend-production` | 上线前体检、逐页逐组件 review，要证据 + 修复 + 验收条件 | 0.3.0-beta |
| `ui-walkthrough` | 用例走查、验收测试、冒烟回归；要真实浏览器执行并出缺陷清单 | — |
| `design-handoff-to-ai` | AI 做的界面“能跑但感觉不对”（动画不可打断、塑料感、手感不对），或反复改提示词仍不对 | 1.0.0 |

## 用法

不需要记名字，用自然语言描述结果即可，例如：

- “做个落地页，先给我每屏原型构图，确认后再写代码” → 走主 skill 的设计先行流程
- “按钮文案、空态、报错帮我顺一遍，别像 AI 写的” → `ux-writer`
- “把这个 HTML Demo 整理成交接稿” → `frontend-to-ue`
- “上线前帮我逐页体检” → `review-frontend-production`
- “这个页面每个用例都走一遍” → `ui-walkthrough`
- “动画被操作打断了就崩，怎么让 AI 听懂我要的手感” → `design-handoff-to-ai`

## 三条硬规矩（写在主 skill 里，子 skill 同样遵守）

1. **渐进式披露**：只读当前需要的参考文件，不整家族加载，不为每个 UI 任务强行派单。
2. **提升而非覆盖**：保留项目已有的品牌、规范与实现，只在缺口上加法。
3. **不替用户做外部副作用**：装依赖、改生产代码、发布、跨线程外发，都要明确授权。

## 维护

- 2026-11-27 首次发布：主 skill 新增五行专项路由（`ux-writer` / `frontend-to-ue` / `review-frontend-production` / `ui-walkthrough` / `design-handoff-to-ai`），只做路由、不搬内容。
- 主 skill 的参考资料都在 `frontend-experience/references/`，按需读取。

## 授权

本仓库是个人整理与自用为主，混合了自有内容与第三方 skill，详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。商用或再分发前请自行核对各来源的许可。