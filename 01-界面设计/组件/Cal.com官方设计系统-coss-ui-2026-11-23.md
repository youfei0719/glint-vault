---
标题: "Cal.com 官方设计系统：coss ui"
类型: "开源项目"
分类: "01-界面设计/组件"
来源: "https://coss.com/ui / GitHub cosscom/ui"
创建时间: "2026-11-23 12:37"
标签: ["设计系统", "开源项目", "MIT", "React", "Base UI"]
状态: "收集"
价值评分: 4
可用于: ["React 界面开发", "设计系统选型", "AI 界面原型", "shadcn 迁移"]
相关项目: ["xiegao2.0"]
---

# Cal.com 官方设计系统：coss ui

## 直观预览

![](../../_附件/收藏预览/coss-ui-官网预览-2026-11-23.png)

> 官网 OG 图（2026-11-23 取）：黑底白字只有 "coss.com ui" 字标，没有组件实物。组件实物在官网逐个有演示（53 个 primitives 各带文档页），本图仅作品牌辨认。未在本机安装实测。

## 一句话价值

Cal.com 正在用的官方设计系统开源版：53 个无障碍基础组件，底座从 Radix 换成 Base UI、样式 Tailwind v4，沿用 shadcn 的复制粘贴自持模式与同一套 CSS 变量；最值得记的是它把"让 AI 会用"做进了分发层——一键装 Agent Skills、llms.txt、每页复制 Markdown，外加专写给 shadcn/Radix 用户的迁移指南，等于是 shadcn 之后的一条现成升级路线。

## AI 选用指南

| 项目 | 选用说明 |
| --- | --- |
| 优先选用条件 | 新开 React 项目要一套完整基础组件（表单/弹窗/导航/反馈全齐）且希望 AI 编程助手能自己读文档、自己装组件时；已有 shadcn/Radix 项目想换底座（Base UI）但不想重写设计 token 时；要做聊天/AI 助手界面时（自带 Composer 与 Chat UI 专区）。 |
| 不适合或暂缓条件 | 只要"好看的动画件"别来这儿——它是基础组件库不是装饰库，动画与展示件去 [Cult UI](Shadcn动画组件库-Cult-UI-2026-11-15.md)；要完整主题/模式/治理与 CLI 的设计系统去 [Astryx](Meta开源设计系统-Astryx-2026-11-09.md)；非 React 项目用不上；只想要单个动效组件时按名挑，别整套引入。 |
| 复用方式 | 新项目：`npx shadcn@latest init @coss/style`（一次装齐全部组件、中性色彩系统、侧栏变量与基础样式，默认字体 Inter + Geist Mono）；已有项目：`npx shadcn@latest add @coss/ui`（只加基础组件），再 `add @coss/style` 补全主题；也可逐页复制源码手动装。 |
| 输入与产出 | 输入：React + Tailwind CSS v4 项目 → 产出：53 个 primitives（按钮/表单/弹窗/表格/日历/抽屉/OTP 等）+ particles/atoms + Cal.com 同款设计 token（CSS 变量）。 |
| 首次读取入口 | 官网文档 https://coss.com/ui/docs ；给 Agent 的入口：`npx skills add cosscom/ui`（装 Agent Skills，覆盖全部 53 个 primitives、样式约定、迁移模式与 particle 示例），或读 llms.txt、任意文档页后加 .md、每页的 Copy Markdown 按钮。 |
| 同类选择依据 | 与 [shadcn/ui](开放代码组件基座-shadcn-ui-2026-09-27.md)：同一套复制粘贴自持哲学与同一套 CSS 变量，区别只在底座——shadcn 用 Radix，coss 用 Base UI，且 coss 自带迁移指南与 Agent Skills；与 [Astryx](Meta开源设计系统-Astryx-2026-11-09.md)：Astryx 是带 CLI/主题/模式的完整系统，coss 是轻量基础组件集，选型看你要"系统"还是"组件"；与 [Cult UI](Shadcn动画组件库-Cult-UI-2026-11-15.md)：Cult 补动画展示件，coss 管基础件，两者不重叠、可叠加。 |
| 接入前提与待核实项 | MIT；仓库 2024-10-15 建、约 11,065 星（2026-11-23）、2026-11-19 仍在推送，未在本机安装验证。硬前提：React 项目 + Tailwind CSS v4；组件包底层依赖 @base-ui/react。注意它前身是 Origin UI（仓库里 apps/origin/ 是收购前的旧版），搜旧资料时别把两个名字当两个项目。 |
| 检索词 | coss ui、coss.com、Cal.com 设计系统、Origin UI、Base UI、shadcn 迁移、Radix 迁移、Composer、Chat UI、Agent Skills、llms.txt、@coss/style、@coss/ui |

> 核查记录：2026-11-23 读官网首页元信息、组件目录页（53 个组件逐条核对）、Get Started 文档全文与 llms.txt、仓库 README 全文（135 行）；星数、许可、时间为当日 GitHub API 值。收藏不证明已安装、已运行或已获授权。

## 内容摘要

### 出身：Cal.com 的设计系统，前身 Origin UI

coss ui 是 Cal.com（开源日程预约产品）的官方设计系统——也就是说它的组件每天都在一个真实跑量的生产产品里被验证，不是一套演示用的样板。它的前身是独立组件库 **Origin UI**，被 Cal.com 收购后改名 coss ui（coss = Cal.com Open Source Software），仓库里 apps/origin/ 还留着收购前的旧版。仓库是 Turborepo 单仓：apps/www（主站）、apps/ui（组件库与文档）、apps/origin（旧版）、packages/ui（共享组件包）。

### 货架：53 个基础组件，三层

组件页列出 53 个 primitives：Accordion、Alert、Alert Dialog、Avatar、Badge、Breadcrumb、Button、Calendar、Card、Checkbox、Checkbox Group、Collapsible、Combobox、Composer、Command、Context Menu、Date Picker、Dialog、Drawer、Empty、Field、Fieldset、Form、Frame、Group、Input、Input Group、Kbd、Label、Menu、Meter、Number Field、Otp Field、Pagination、Popover、Preview Card、Progress、Radio Group、Scroll Area、Select、Segmented Control、Separator、Sheet、Skeleton、Slider、Spinner、Switch、Table、Tabs、Toast、Toggle、Toggle Group、Toolbar、Tooltip。除 primitives 外还有 particles（装饰性粒子）与 atoms 两层。口味是"克制的基础件"，不是花哨动效。

### 底座：Base UI + Tailwind v4，token 与 shadcn 同语

每个组件包一层 Base UI 的无障碍原语（headless），再套 Tailwind 样式；包组件的原语会再导出，需要自定义组合时可直接用原语。设计 token 直接沿用 shadcn/ui 的 CSS 变量名，只多加了几个更细的 token（destructive-foreground、info/success/warning 及其前景色）。这意味着从 shadcn 切过来不用重写主题变量；官方还专门写了 Radix/shadcn 迁移指南，态度很明确：就是来接 shadcn 用户的。

### 最值得记的两点：Chat UI 与 Agent Skills

- **Chat UI 是头等公民**：Composer 组件（聊天/AI 助手输入框，带自增高输入、常驻操作、可选 @提及与斜杠命令，标 New）+ 独立的 /ui/chat 展示页（交互对话与状态示例）+ 专门的 Chat UI 集成文档（安装、示例、源码映射、组合约定）。在"AI 界面"这件事上，它比只给几个球体组件的库走得更深。
- **Agent Skills 是分发层的一部分**：`npx skills add cosscom/ui` 一次把全部 53 个 primitives、样式约定、迁移模式、particle 示例的知识装进 AI 助手；再加 llms.txt 与每页 Copy Markdown 按钮。它的文档页本身就是按"让人和模型都能读"写的——与 Astryx 的 manifest、Cult UI 的 llms.txt 是同一条线上的三种做法。

### 字体与主题

`@coss/style` 默认装 Inter（正文/标题）与 Geist Mono（等宽）；Cal.com 自己用的是 Cal Sans 2.0（@coss/ui/fonts）。中性色彩系统与侧栏变量随主题一次装好。

## 为什么值得收藏

- 它是库里 shadcn 生态里最像"下一站"的一个：同一套自持哲学、同一套 token、现成的迁移指南，底座换成更新的 Base UI——以后任何"shadcn 还值不值得继续用"的讨论，都能拿它当对照。
- Chat UI（Composer + 展示页 + 集成文档）是全库目前最完整的"AI 对话界面"实现参考，比零散的球体/加载组件成体系。
- Agent Skills 一键装是目前见过最彻底的"让 AI 会用组件库"做法：不是只给 llms.txt，而是把知识直接装进助手。给自己的工具写文档时可照这个粒度抄。

## 未来可以怎么用

- xiegao2.0 若考虑从纯 CSS 转向组件库路线，把它与 shadcn/ui、Astryx 三方对照：要轻量基础件选 coss、要完整系统选 Astryx、要源码自由拼装选 shadcn；先拿一个真实页面（如设置页）试点再定。
- 做 AI 聊天/助手界面时，先看它的 Composer 与 Chat UI 集成文档，把"输入框+常驻操作+提及/命令"的组合约定抄过来，别让 Agent 从零设计。
- 让 Codex/Claude Code 用它干活时，先跑 `npx skills add cosscom/ui`，再喂具体组件的 .md 文档。

## 原始内容 / 链接

- 官网：https://coss.com/ui （组件目录、docs、chat 展示页、particles）
- 仓库：https://github.com/cosscom/ui （MIT，TypeScript，Turborepo 单仓）
- 安装：`npx shadcn@latest init @coss/style`（新项目）／`npx shadcn@latest add @coss/ui`（已有项目）；Agent Skills：`npx skills add cosscom/ui`
- 迁移指南：https://coss.com/ui/docs/radix-shadcn-migration.md ；llms.txt：https://coss.com/ui/llms.txt

## 相关联想

- [开放代码组件基座：shadcn/ui](开放代码组件基座-shadcn-ui-2026-09-27.md)：它的地基与分发哲学；coss ui 是同一条路线的 Base UI 继任者，token 同语、迁移指南现成。
- [Meta 开源设计系统：Astryx](Meta开源设计系统-Astryx-2026-11-09.md)：另一个极端——要完整系统（主题/模式/CLI）去 Astryx，要轻量基础件来 coss ui；两者都把"Agent 能自己读文档装组件"做进了分发层。
- [shadcn 动画组件库：Cult UI](Shadcn动画组件库-Cult-UI-2026-11-15.md)：互补关系——coss 管基础件，Cult 补动画展示件，可叠加。
- [独特交互动效组件库：RareUI](独特交互动效组件库-RareUI-2026-09-20.md)：同架上的单组件点缀库；基础件不够"有辨识度"时，从 RareUI 按名补单个。

## 适合反向调用的场景

- 我最近收藏了哪些相关内容？
- 这个项目可以借用什么素材？
- 有没有类似表达、结构、做法可以复用？
- 新开 React 项目选基础组件库，或 shadcn/Radix 项目想换底座时，调本卡的选型口诀与安装法。
- 做聊天/AI 助手界面时，先读本卡 Chat UI 一节再动手。
- 给自己的工具写 Agent 友好的文档时，对照本卡的 Agent Skills + llms.txt + Copy Markdown 三件套。
