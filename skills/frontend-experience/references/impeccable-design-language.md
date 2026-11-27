# Impeccable：设计语言与确定性检查

**适用：** 需要对既有 Web 产品做定向设计调整、设计评审或静态/渲染检查时，挑选有用的命令或检测方式。

**不适用：** 把命令或检测规则当作完整审美标准；不要为使用工具而重做产品设计系统，也不要把它当作所有 UI 类型的通用设计方案。

**许可：** [pbakaus/impeccable](https://github.com/pbakaus/impeccable) 为 Apache-2.0。

**安装状态：** 此处仅作参考，未安装 Impeccable，也未接入或批准 hook。不要因读到本文件而安装、改写项目文件或启用 hook。

先检查并复用项目已有的 `PRODUCT.md`（产品受众、目标与约束）和 `DESIGN.md`（现有视觉系统）；仅在实际使用该工具且文件缺失时，才考虑由其 `init` / `document` 流程创建，避免覆盖已有产品上下文。

## 命令范围

README 将命令分为五组：

- **Steer：** `bolder`、`quieter`、`distill`、`colorize`、`typeset`、`layout`、`animate`、`delight`、`overdrive`
- **Review：** `critique`、`audit`
- **Finish：** `polish`、`harden`、`clarify`、`adapt`、`optimize`、`onboard`
- **Iterate live：** `live`、`generate`
- **Plan/setup：** `shape`、`init`、`document`、`extract`

官方 README 当前列 24 条命令，其中 `craft` 是 deprecated alias；视频记录为 23 条。README 还列出 62 条确定性检测规则，视频为 61 条。数字随版本变化，使用时以官方 README 为准。规则用于抓常见界面问题，是检查下限，不是审美上限；设计判断仍须服从产品目标、既有品牌与真实数据。

## 检查入口

- Agent hook：可在工具支持并完成安装、授权后检查改动的 UI 文件。本参考不要求或启用 hook；尤其不要把未安装工具接入项目 hook。
- CLI：`npx impeccable detect src/` 可扫描源码目录；扫描本地开发服务器 URL 可检查依赖渲染结果的规则。`--list-rules` 查看规则，退出码 `2` 表示发现问题。
- Chrome 扩展：可在浏览器页面叠加检查结果；它与 CLI/源码扫描的检查范围不同。

检测结果是线索，不替代对实际页面层级、品牌一致性、可访问性、交互状态和目标尺寸的检查。

来源：官方 [README](https://github.com/pbakaus/impeccable/blob/main/README.md) 与 [Apache-2.0 LICENSE](https://github.com/pbakaus/impeccable/blob/main/LICENSE)。
