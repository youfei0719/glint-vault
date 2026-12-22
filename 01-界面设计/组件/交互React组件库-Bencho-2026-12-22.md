---
标题: "交互 React 组件库：Bencho"
类型: "组件库"
分类: "01-界面设计/组件"
来源: "Bencho 官网：https://bencho.dev/；GitHub：https://github.com/cabralorenzo/bencho；作者：Lorenzo Cabra（X：@cabralorenzo / @benchodev）"
创建时间: "2026-12-22"
标签: ["界面设计", "UI组件", "React组件", "微交互", "动效", "AI Agent界面", "MCP", "音效", "可复用"]
状态: "收集"
价值评分: 4
可用于: ["React 产品界面", "微交互与状态反馈", "AI Agent 界面", "UI 音效", "交互灵感"]
相关项目: []
---

# 交互 React 组件库：Bencho

## 直观预览

![](../../_附件/收藏预览/交互React组件库-Bencho-2026-12-22.png)

> Bencho 官网分享图：212 个交互块的墙面拼贴，每个块都是可直接上手玩的活组件。

## 一句话价值

212 个可现场把玩、调参、复制源码的交互 React 组件（Press/Hover/Drag 等按手势分类），外加 200 个合成 UI 音效、交互灵感墙 Finds、无限画布 Bench 和给 AI 助手用的 MCP；免费块 MIT 开源，Pro €99/年解锁全部源码。

## AI 选用指南

| 项目 | 选用说明 |
| --- | --- |
| 优先选用条件 | React 项目需要有手感的微交互组件（拖拽、按压、悬停、加载态）且想先上手玩再抄源码时；给界面配 UI 音效时；让 AI 助手经 MCP 直接把组件粘进项目时。 |
| 不适合或暂缓条件 | 需要整套基础控件或设计系统时不选它（它是交互块不是基座）；非 React 项目不能直接用；全部 212 块源码需 Pro（免费层只有一部分，仓库开源 41 块）。 |
| 复用方式 | 官网逐块把玩调参后复制源码；免费块从 GitHub 仓库取；Pro 用户经 MCP 让 Claude/Cursor 直接拉组件。 |
| 输入与产出 | 输入：目标交互与参数 → 产出：可粘贴的 React 组件源码；音效为可预览的合成音。 |
| 首次读取入口 | 官网 https://bencho.dev/ ；About https://bencho.dev/about ；定价 https://bencho.dev/pricing ；MCP https://bencho.dev/mcp ；仓库 https://github.com/cabralorenzo/bencho 。 |
| 同类选择依据 | Bencho 强在"手感"型交互块与音效、按手势分类；beUI 强在 shadcn registry 完整产品组件与 Agent 组件集；Transitions.dev 强在过渡配方与令牌；Cult UI 强在全免费 shadcn 动画组件。对照：[动画 React 组件库：beUI](./动画React组件库-beUI-2026-09-16.md)、[Web 过渡动效参考库：Transitions.dev](../动效/Web过渡动效参考库-Transitions-dev-2026-07-07.md)、[Shadcn 动画组件库：Cult UI](./Shadcn动画组件库-Cult-UI-2026-11-15.md)。 |
| 接入前提与待核实项 | 免费块 MIT（官网口径）；Pro €99/年含全部块与音效源码、MCP、无限 Bench；Forever 一次性买断价官网页未显示具体数字（2026-12-22 实查待核实）。仓库许可字段 NOASSERTION，以官网 MIT 口径为准。收藏不表示已购买或已安装 MCP。 |
| 检索词 | Bencho、Lorenzo Cabra、benchodev、交互组件、微交互、UI音效、Sounds、Finds、Bench、MCP组件 |

> 核查记录：2026-12-22 实查官网首页、Pricing、Docs、MCP、About、Sounds、Finds、Bench 页与 GitHub 仓库（257 星 / 18 fork，2026-10-18 建仓，12-19 仍在推送）。收藏不证明已安装、已购买或已获授权。

## 内容摘要

### 是什么

- 作者 Lorenzo Cabra 的独立项目，定位 "Interactive UI Library for AI Agents"：每个块都是活的、不是录屏，可上手玩、用自带控件调参、复制源码进 React 项目。
- **Blocks 212 个**（官网 About 口径，首页实数一致），按手势标注：Press 75、Hover 56、Drag 48、Loading 13、Type 8、Select 6、Swipe 4、Slide 2。例：Budget donut、Week planner、Sankey diagram、Halftone globe、Vinyl player、Dynamic island、Slide to confirm、Magnetic letters、Genie effect、Flap board、AI chat input、Thinking orb 等，图表、AI 界面、媒体、表单、导航全覆盖。
- **Sounds 200 个**合成 UI 音效（Selection/Actions/Feedback/Notifications/System/Navigation 等分类），可预览后用于项目。
- **Finds**：手选的他人交互灵感墙，每条标注作者（如 Kubai 的 Streaming text）。
- **Bench**：无限画布，把块摆在一起并排调参，状态会保存。
- **MCP**：Pro 功能，让 AI 助手（Claude、Cursor 等）按需求把真实组件粘进项目。

### 免费与付费（官网口径，2026-12-22 实查）

- **Free**：一部分 Blocks 与 Sounds，全部可玩可调；免费块 MIT 开源，源码在 GitHub `cabralorenzo/bencho`（仓库说明：41 个免费块 + 24 个音效，"Copy a folder, ship it"）。
- **Pro €99/年**：全部块与音效、完整源码、MCP、无限 Bench、未来 Pro 内容。
- **Forever 一次性**：Pro 全部内容终身、含未来更新；具体价格官网页未显示，待核实。

### 技术与状态

- React 组件粘贴式复用（Docs 口径：每个块都是粘进自己项目的 React 组件）；站点为 Vite SPA。
- 仓库 2026-10-18 建仓、257 星，项目很新但更新勤（12-19 推送）；官网有 Sponsor 入口。

## 为什么值得收藏

1. 按手势分类（Press/Hover/Drag）找交互块的方式少见，选型时直接对着"用户怎么碰它"挑。
2. 每块可现场调参再复制，比看录屏或读文档更接近真实手感，适合做产品质感参考。
3. 200 个合成 UI 音效是同类库里少见的配套，做桌面活物、看板、工具类产品时能直接借。
4. MCP + "for AI Agents"定位与现有工作流对得上，Pro 的价值点明确。
5. Finds 灵感墙标注原作者，可顺藤摸瓜找交互设计师。

## 未来可以怎么用

- 做 stockmon / youfei.me 的交互细节时，先来 Bencho 按手势翻块找手感参照。
- 桌面活物或 Paper S3 看板需要反馈音时，从 Sounds 里挑合成音。
- 写 UI 提示词时引用具体块名（如 Dynamic island、Slide to confirm）当交互规格。
- 若决定买 Pro，先核 Forever 买断价再比 €99/年。

## 原始内容 / 链接

- 官网：https://bencho.dev/
- 定价：https://bencho.dev/pricing
- MCP：https://bencho.dev/mcp
- About：https://bencho.dev/about
- GitHub（免费块源码）：https://github.com/cabralorenzo/bencho（2026-12-22 实查 257 星 / 18 fork）

## 相关联想

- 与 beUI 同为"给 Agent 用的组件库"，Bencho 偏手感块与音效，beUI 偏 registry 产品组件与 Agent 界面集。
- Finds 里有 Kubai 的作品，与已收的 Kubai Icons 同源作者。
- Sounds 与 d3motion-pro 的动效导出互补：一个管声音反馈，一个管视觉动效。

## 适合反向调用的场景

- 有没有可上手玩、能调参再抄源码的交互组件库？
- 给界面配 UI 音效去哪找？
- 按手势（拖拽/按压/悬停）找微交互参照时调本卡。
- 有哪些组件库提供 MCP 让 AI 助手直接拉组件？
