---
标题: "会动的开源图标库：Kubai Icons"
类型: "开源项目"
分类: "01-界面设计/组件"
来源: "https://icons.kubai.design/"
创建时间: "2026-12-06 21:04"
标签: ["图标", "SVG", "动画图标", "开源", "Agent Skill"]
状态: "收集"
价值评分: 4
可用于: ["图标", "动效图标", "React 图标", "Agent 画图标", "UI 图标"]
相关项目: ["Tabler Icons", "Keyline Icons", "Glisse"]
---

# 会动的开源图标库：Kubai Icons

## 直观预览

![](../../_附件/收藏预览/Kubai-Icons-官网预览-2026-12-06.png)

> 官网 OG 图（1200×630，2026-12-06）："Every icon knows its move — 5,300+ animated icons in 3 styles"。右侧是彩色图标墙。动效本身是悬停触发的，静态图看不到，见官网 hover 演示。

## 一句话价值

5,345 个会动的图标：文件夹会打开、铃铛会响、锁会弹开——每个图标都知道自己"该怎么动"。更特别的是它倒过来卖：本体是一个教 Agent 画图标的 Skill（给 Claude Code/Codex 一个产品，它按同一套规则画出全套图标），图标库是这套 Skill 的产出物。

## AI 选用指南

| 项目 | 选用说明 |
| --- | --- |
| 优先选用条件 | 界面图标想要"悬停有动作"时（文件夹开、信封拆封、日历翻页、锁弹开）；要给产品从零画一整套风格统一的图标时——直接装 Skill 让 Agent 按规则画；要 React/Vue/Svelte/Solid/SwiftUI/静态 SVG 全覆盖时。 |
| 不适合或暂缓条件 | 只要静态图标、不要动效时，用 [Tabler Icons](开源SVG图标库-Tablericons-2026-07-16.md) 更轻；图标要极简单色线条且不想要彩色渐变时，Kubai 的默认分层风格偏"活泼"，先看官网再定；要离线 1x 屏绝对锐利时注意 16px 下分层图标细节会丢（见「内容摘要」）。 |
| 复用方式 | `npm i kubai-icons-react`（另有 vue/svelte/solid/core/static/swift 包）；`<Folder />` 默认 24px 跟随文字色；`trigger="parent"` 可让父元素悬停时播放；无构建步骤时一个 script 标签 + `<kubai-icon name="folder-plus">` 即用。 |
| 输入与产出 | 输入：图标名 + 尺寸/颜色/变体（`variant="soft"`、`badgeColor="semantic"`）；产出：带悬停动效的图标。装 Skill 后输入变成一句话需求（"给导出画个图标"），产出是一整套新图标。 |
| 首次读取入口 | 官网 https://icons.kubai.design/icons/（按名/形状/含义搜，可改色、复制代码或 Agent 提示词、下载 SVG/PNG、整组存 ZIP）；仓库 https://github.com/kubai087/kubai-icons。 |
| 同类选择依据 | 与 [Tabler Icons](开源SVG图标库-Tablericons-2026-07-16.md)（静态开源图标）、[Keyline Icons](多风格开源SVG图标库-Keyline-Icons-2026-09-21.md)（多风格静态图标）：两者都是"选现成的"，Kubai 多了两样——动效（每个图标有 rest/hover 两帧）与"画图标的 Skill"（缺的图标让 Agent 现画）；要动效或要定制画时优先 Kubai，要轻量静态时用 Tabler。另与 [Glisse](iOS26液态玻璃React组件库-Glisse-2026-12-05.md) 同为"带 Agent Skill 的组件/图标库"，Skill 写法可对照。 |
| 接入前提与待核实项 | 图标本体 MIT（`icons/`、`badges/` 与各图标包），可商用、可改、可再分发；Skill 本身是源码可见的 Kubai Icons License（可免费原样分享，不可改写/翻译规则后换名再发、不可卖 Skill）；网站源码保留所有权利。站内有 PRO 标识，但无独立定价页，免费/付费分界未核实。仓库 2026-11-03 建、2026-12-05 仍推送，1,776 星 / 77 fork（2026-12-06）。 |
| 检索词 | Kubai Icons、kubai-icons、animated icons、动效图标、图标库、SVG、React 图标、Agent Skill、画图标、hover animation、duotone、line icons、SF Symbols |

> 核查记录：2026-12-06 读官网 HTML、仓库 README 全文（352 行）与许可表；图标数 5,345 为官网首页实值（README 写 5,300+）；星数/许可/时间均为仓库实查。收藏不证明已安装、已运行或已获授权。

## 内容摘要

### 三种风格

- **分层 Layered（默认）**：前后两片 + 白色内容层，像文件夹夹着一张纸；外描边、阴影、悬停动效。1,500+ 个对象图标，另有带徽标（加号/勾/星星）与带斜杠的"关闭"版。
- **双色实心 Two-tone solid**：16 格网格，浅色主体 + 品牌色点缀；502 个示例（README 配图数），另可独立装成 `kubai-duotone` Skill。
- **线条 Line**：24 格网格，圆角描边，粗细跟文字字重走（0.5–3）；一个画法出四个变体（线条、线条双色、实心、实心淡色）；1,438 个示例，另可独立装成 `kubai-line` Skill；CATALOG.md 还列了与 SF Symbols 的对应名。
- 线条与双色图标也在 Iconify 上（`kubai-line`、`kubai-duotone`，含 Figma 插件），但那是静态版，动效要走官方包。

### 每个图标怎么动的

- 结构固定：后片 + 可选白色内容 + 前片；描边在填充外侧，形状不缩水；渐变、描边、阴影全由一个主色推导，改一个值整图标换色，跟 `currentColor` 走。
- 每部分恰好两个关键帧：静止与悬停。悬停、聚焦、点击、父元素、自己控制的状态都能触发。
- 官网 16 种语言；搜图标可按名、形状或含义；可改色、复制代码或"给 Agent 的提示词"、下载 SVG/PNG、整组存 ZIP。

### Skill 才是本体

- 装法：把仓库 clone 到 `~/.claude/skills/kubai-icons`（Codex 用 `~/.agents/skills`），重启 Agent 即用；或下 release 里的 zip。
- 流程：说人话提需求 → Agent 按规则写"一个日常物件 + 它悬停时做什么"（"文件夹打开"、"锁弹开"）→ 从最接近的现有图标起手画 → 用自检脚本（headless Chrome 截图 + `findings.md`）逐条过规则，不过就改，直到全过。
- 配套齐全：`PROMPT.md` 是硬性规则，`src/engine.js` 是已建好的颜色推导/描边/渐变/插值引擎，`src/icons.js` 有 66 个范例，`scripts/check.mjs` 做自检。作者说 Skill 是用 Claude Opus 5.5 开发并盲测的（README 原话，模型名未独立核实）。
- 画出来的图标归你：Skill 许可明确写了"用 Skill 做的图标属于你，商用也行，不用署名"。

### 七个包

- `kubai-icons-react`（React 18+、Next.js 含 SSR）、`kubai-icons-vue`（Vue 3、Nuxt）、`kubai-icons-svelte`（Svelte 5.20+）、`kubai-icons-solid`（Solid 1.9+）、`kubai-icons`（core：框架无关 API + `<kubai-icon>` web component）、`kubai-icons-static`（独立 SVG 文件，给 `<img>`、设计工具与 CDN）、`KubaiIcons`（Swift Package：SwiftUI 原生绘制与动效，iOS/macOS/visionOS/tvOS/watchOS）。
- 性能设计：每个图标一个无副作用 ES 模块、预渲染标记、服务端渲染，运行时只在图标动的时候才跑。

### 1x 屏的锐利度提醒

- 线条图标 24px 最锐（24 格对齐整像素）；16/20px 会偏软。分层图标 20px 起，16px 下细节（如虚线路径）会丢。别在图标或父元素上用分数位移（`translate(-50%)`、scale），会把图标推到半像素上——README 原话：24px 线条图标移半像素会丢约三分之一的实色像素。

## 为什么值得收藏

- 库里第一个"会动"的图标库：Tabler、Keyline 都是静态，Kubai 补的是"悬停动效"这一块；且 5,345 个的规模不小。
- 概念值得学：不是"卖图标"，是"卖画图标的方法"——Skill + 引擎 + 自检 + 范例，打包成一个能自我复制的系统；缺什么图标让 Agent 现画，比等人更新库快。
- 跨端全：React/Vue/Svelte/Solid/SwiftUI/静态 SVG 一次给全，换技术栈不用换图标。

## 未来可以怎么用

- xiegao2.0 或新产品要一套风格统一的图标时，先上官网挑现成的；缺的让 Agent 用 Skill 现画，不用再去图标站东拼西凑。
- 做演示页、landing 页时，用带悬停动效的图标代替静态图标，交互感立刻上来（文件夹开、锁弹开这类"演出来"的动作比静态图标更会讲故事）。
- 借它的 Skill 结构：规则（PROMPT.md）+ 引擎 + 范例 + 自检脚本，这套"让 Agent 按规则生产视觉资产"的写法可以抄到自己的工具上。

## 原始内容 / 链接

- 官网：https://icons.kubai.design/（图标页 /icons/，文档 /docs/，16 种语言）
- 仓库：https://github.com/kubai087/kubai-icons（图标 MIT；Skill 为 Kubai Icons License；网站保留所有权利；1,776 星 / 77 fork，2026-11-03 建、2026-12-05 推）
- npm：`kubai-icons-react`、`kubai-icons-vue`、`kubai-icons-svelte`、`kubai-icons-solid`、`kubai-icons`、`kubai-icons-static`
- Swift：`KubaiIcons`（Swift Package）
- Iconify：`kubai-line`、`kubai-duotone`（静态版，含 Figma 插件）
- 作者：kubai087（同作者还有 Lumno 浏览器扩展；图标结构源自 Lumno 的书签文件夹图标）

## 相关联想

- [开源 SVG 图标库：Tabler Icons](开源SVG图标库-Tablericons-2026-07-16.md)：静态图标首选；要轻量、不要动效时用它。
- [多风格开源 SVG 图标库：Keyline Icons](多风格开源SVG图标库-Keyline-Icons-2026-09-21.md)：多风格静态图标；与 Kubai 对照看"静态选现成"与"动态现画"两种路线。
- [iOS 26 液态玻璃 React 组件库：Glisse](iOS26液态玻璃React组件库-Glisse-2026-12-05.md)：同为"组件/图标库 + Agent Skill"的组合；Skill 写法可对照。

## 适合反向调用的场景

- 我最近收藏了哪些相关内容？
- 这个项目可以借用什么素材？
- 有没有类似表达、结构、做法可以复用？
- 要带悬停动效的图标，或想让 Agent 按统一风格现画一套图标时，先查本卡。
- 想学"Skill + 引擎 + 自检"的视觉资产生产写法时，调本卡对照。
