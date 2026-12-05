---
标题: "iOS 26 液态玻璃 React 组件库：Glisse"
类型: "开源项目"
分类: "01-界面设计/组件"
来源: "https://glisse.kelvinzhang.com/"
创建时间: "2026-12-05 17:15"
标签: ["React", "组件库", "液态玻璃", "iOS 26", "Liquid Glass", "开源", "Agent Skill"]
状态: "收集"
价值评分: 4
可用于: ["液态玻璃 UI", "React 组件", "iOS 26 风格界面", "玻璃质感设计"]
相关项目: ["Astryx", "Cult UI", "coss ui"]
---

# iOS 26 液态玻璃 React 组件库：Glisse

## 直观预览

![](../../_附件/收藏预览/Glisse-官网预览-2026-12-05.png)

> 官网 OG 图（1200×630，2026-12-05）："Glisse" 字标本身就是液态玻璃质感——黑底上玻璃字母带折射亮边。不是组件实物图，组件实物见官网各组件页（带滑杆可调玻璃参数）。

## 一句话价值

把苹果 iOS 26 的 Liquid Glass 原样搬到网页的 React 组件库：玻璃会折射、磨砂、打亮身后的内容，不只是半透明加模糊；23 个组件全是同一块"玻璃"做的，另附一个教 AI 怎么用的 Agent Skill（`npx skills add 0kzh/glisse`）。

## AI 选用指南

| 项目 | 选用说明 |
| --- | --- |
| 优先选用条件 | React 项目要做 iOS 26 / macOS Tahoe 风格的玻璃界面时；TabBar、Toolbar、Sheet、SegmentedControl 这类苹果原生控件想直接拿现成时；想让 Codex/Claude 这类 Agent 直接按规范写玻璃 UI 时（仓库自带 Skill）。 |
| 不适合或暂缓条件 | 非 React 项目（无 Vue/Svelte 版）；玻璃下是纯色平底时——液态玻璃要折射身后的东西，平底上只剩一圈淡淡轮廓，效果出不来；要覆盖所有浏览器"折射"时——非 Chromium 浏览器目前只显示磨砂 + 亮边，没有折弯（见「内容摘要」）。 |
| 复用方式 | `npm install glisse`，样式随组件自带，不用再引 CSS、不用 provider、不用 Tailwind 插件；React 18+，SSR 可直接在 Next.js Server Component 里用（bundle 标了 "use client"，首屏样式另引一次 `glisse/styles.css`）。 |
| 输入与产出 | 输入：`<Button variant="filled">` 这类组件 + `items` 数组（TabBar、Menu、Select 等多数组件用 items 数组，不用逐个写子组件）；产出：一整套玻璃质感控件。主题用 `--lg-*` CSS 变量调，不用覆盖组件 CSS。 |
| 首次读取入口 | 官网 https://glisse.kelvinzhang.com/（每个组件 `/docs/components/<slug>`，带可调参数的实时示例）；仓库 https://github.com/0kzh/glisse。 |
| 同类选择依据 | 与 [Astryx](../01-界面设计/组件/Meta开源设计系统-Astryx-2026-11-09.md)（Meta 的设计系统）、[Cult UI](../01-界面设计/组件/Shadcn动画组件库-Cult-UI-2026-11-15.md)（shadcn 动画组件）、[coss ui](../01-界面设计/组件/Cal.com官方设计系统-coss-ui-2026-11-23.md)（Cal.com 设计系统）：三者都是"组件库"，但 Glisse 卖的不是组件数量，而是"液态玻璃"这一种材质本身——23 个组件共用同一块 Glass，视觉统一性是它的卖点；要做苹果风玻璃界面时优先它，要做常规产品界面时用 Astryx/coss。 |
| 接入前提与待核实项 | MIT 许可，npm 包 `glisse` 已发布；仓库 2026-10-23 建、2026-12-01 仍推送，2,067 星 / 120 fork（2026-12-05）。背景图/视频须同源或 CORS 开启（库要读像素做折射），否则折弯失效；未实测生产项目性能与无障碍细节，用前先跑官网示例验证。 |
| 检索词 | Glisse、Liquid Glass、液态玻璃、iOS 26、macOS Tahoe、glass UI、React、0kzh、Kelvin Zhang、glassmorphism、tab bar、segmented control |

> 核查记录：2026-12-05 读官网 HTML、仓库 README 全文、skills/glisse/SKILL.md 与 components.md；星数/许可/时间均为仓库实查。收藏不证明已安装、已运行或已获授权。

## 内容摘要

### 它是什么

- 作者 Kelvin Zhang（0kzh），仓库 `0kzh/glisse`，MIT。官网一句话："Glisse is Apple's Liquid Glass for the web: React components whose glass bends, frosts and lights what's behind it, in Chrome and Safari."
- 2026-10-23 建库，6 周涨到 2,067 星，2026-12-01 仍在推送——很新的库，热度正高。
- 官网首页就能调玻璃：Size、Depth、Bend、Dispersion、Zoom、Frost 六个参数实时可调，调完直接看折射变化——等于把"玻璃物理"做成了可玩的演示。

### 23 个组件，全是同一块玻璃

- 表面：`Glass`（材质本身，`variant="regular"` 磨砂 / `"clear"` 通透；形状由 `border-radius` 决定，圆角 50% 就是透镜）。
- 操作：Button、Menu、ContextMenu；选择：Switch、Checkbox、SegmentedControl、RadioGroup、Select、Combobox；数字：Slider、Stepper；文字：Input、SearchField；导航：TabBar、Sidebar、Toolbar、ScrollArea；浮层：Dialog、Modal、Sheet；状态：Progress、Spinner。
- 统一约定：多数组件用 `items` 数组传选项；没有 `onChange`，一律 `onValueChange` / `onCheckedChange` / `onOpenChange`，收的是新值不是事件；尺寸 sm/md/lg 对应 28/32/40 px；Modal 的 `size` 会统一管住里面所有控件的尺寸。

### 折射怎么做到的（关键机制）

- 玻璃身后的东西要标 `data-glisse-backdrop`（img、video、canvas 或容器），库会读它的像素做折弯；没标的，Chromium 里能直接折弯实时页面，其他浏览器只显示磨砂 + 亮边，没有折弯。
- 背景图/视频必须同源或 CORS 开启（`crossOrigin="anonymous"`），因为库要读像素。
- 不要自己包一层 `Glass` 再套控件——Button、Switch、TabBar 这些本身就是玻璃；不要用 `clip-path` 或 `overflow: hidden` 的包层造形状，形状只认 `border-radius`。
- 浮层自带层级：Dialog、Sheet、Modal 用原生 `<dialog>` 顶层打开，ContextMenu、Combobox 的列表自带 portal，不要自己再给 z-index 或 portal。

### Agent Skill 是亮点

- 仓库 `skills/glisse/` 自带 Skill：`npx skills add 0kzh/glisse` 装到项目里，教 Agent 选哪个组件、怎么组合、怎么主题化、哪些错不能犯（含 rules/glass.md、composition.md、theming.md 与 components.md）。
- 对 xiegao2.0 这类"让 Codex 写界面"的项目有直接参考价值：组件选型规则写成 Skill，比口头约定靠谱。

## 为什么值得收藏

- 库里第一个"液态玻璃"专库：之前收的 Astryx、Cult UI、coss ui 都是常规组件库，Glisse 补的是"苹果风玻璃材质"这一块，定位不重叠。
- 不只是"毛玻璃"：折射 + 色散 + 亮边 + 可调物理参数，是目前网页上最接近 iOS 26 原生 Liquid Glass 的实现，官网可调参数的演示本身就是最好的理解材料。
- 自带 Agent Skill：组件库 + 教 AI 用它的 Skill 一起给，对 Codex 工作流友好。

## 未来可以怎么用

- xiegao2.0 或新产品要做 iOS 26 风格界面时，直接 `npm install glisse` 起手，TabBar + Toolbar + Sheet 一套就是苹果味。
- 做产品演示页、 landing 页时，拿 Glass 做卡片、标题透镜，背景放图片或视频，玻璃才有东西可折。
- 借它的 Skill 写法：一个组件库配一份"教 Agent 用"的 Skill（选型规则 + 常见错误 + 主题变量），这套做法可以抄到自己的工具/组件上。

## 原始内容 / 链接

- 官网：https://glisse.kelvinzhang.com/（规范域名 glisse.kelvinzhang.ca）
- 仓库：https://github.com/0kzh/glisse（MIT，2,067 星 / 120 fork，2026-10-23 建、2026-12-01 推）
- npm：https://www.npmjs.com/package/glisse
- Agent Skill：仓库 `skills/glisse/`，`npx skills add 0kzh/glisse`
- 作者：Kelvin Zhang（0kzh）

## 相关联想

- [Meta开源设计系统：Astryx](../01-界面设计/组件/Meta开源设计系统-Astryx-2026-11-09.md)：另一家大厂的设计系统；Astryx 是"系统"，Glisse 是"一种材质"，定位不同。
- [Shadcn动画组件库：Cult UI](../01-界面设计/组件/Shadcn动画组件库-Cult-UI-2026-11-15.md)：同为 React 组件库，Cult UI 卖动画，Glisse 卖玻璃质感。
- [Cal.com官方设计系统：coss ui](../01-界面设计/组件/Cal.com官方设计系统-coss-ui-2026-11-23.md)：同为 React 组件库，也带 Agent Skills；两者 Skill 的写法可以对照看。

## 适合反向调用的场景

- 我最近收藏了哪些相关内容？
- 这个项目可以借用什么素材？
- 有没有类似表达、结构、做法可以复用？
- 要做 iOS 26 / Liquid Glass 风格的 React 界面时，先查本卡。
- 想学"组件库配 Agent Skill"的写法时，调本卡的 Skill 部分对照。
