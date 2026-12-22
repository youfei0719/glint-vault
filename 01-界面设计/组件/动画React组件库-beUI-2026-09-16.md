---
标题: "动画 React 组件库：beUI"
类型: "开源组件库"
分类: "01-界面设计/组件"
来源: "beUI 官网：https://beui.dev/；GitHub：https://github.com/starc007/ui-components；作者：Saurabh（X：@saurra3h）"
创建时间: "2026-09-16"
标签: ["界面设计", "UI组件", "React组件", "动效", "Motion", "Tailwind CSS", "shadcn/ui", "AI Agent界面", "图表", "开源项目", "MIT", "可复用"]
状态: "收集"
价值评分: 5
可用于: ["React / Next.js 产品界面", "微交互与状态反馈", "AI Agent 对话界面", "Dashboard 与金融数据组件", "落地页与区块", "前端动效规范"]
相关项目: []
---

# 动画 React 组件库：beUI

## 直观预览

![](../../_附件/收藏预览/beUI动画React组件库-首屏-2026-09-16.png)

> beUI 官网首屏：定位是「Animated components for React and Next.js」，标注 120 components · Tailwind 4 + React 19，安装方式为 shadcn 命令。另存组件列表页与 Button 组件详情页截图。

> 2026-12-22 更新：用户再次发来 beui.dev 要求收藏，查重命中本卡，按规矩更新旧卡不重复建。组件 120 → 245 个 React + 100 个 React Native，新增 MCP server 与 Agent Skill，Pro 库 534 件；仓库 1.5k → 2,258 星。

## 一句话价值

245 个 React + 100 个 React Native 动画组件的 MIT 开源库，覆盖组件、AI Agent 界面、Blocks、图表、微交互与音效，全部经 shadcn registry 把源码复制进项目；另有 MCP server 与 Agent Skill 让 coding agent 自己找组件、拉安装命令。

## AI 选用指南

| 项目 | 选用说明 |
| --- | --- |
| 优先选用条件 | React 项目需要可修改源码的产品组件，尤其是 Agent 消息、工具审批、结果、引用或金融数据展示。 |
| 不适合或暂缓条件 | 非 React 项目不能直接安装；只需一种等待态时先比较专用 Loader。 |
| 复用方式 | shadcn CLI 装源码（npx shadcn@latest add @beui/<slug>）；MCP server 让 Agent 搜库拉命令；Agent Skill（npx skills add starc007/ui-components --skill beui）教 Agent 动效规则 |
| 输入与产出 | 业务状态、主题与目标组件 → registry 提供的源码及本地改造。 |
| 首次读取入口 | [本卡](./动画React组件库-beUI-2026-09-16.md) →「原始内容 / 链接」；随后读取[本地历史资料](../../_附件/网页快照/beUI-2026-09-16/llms.txt) |
| 同类选择依据 | beUI 可从 registry 获取组件与依赖；基础控件基座优先看 shadcn/ui，beUI 优先用于 Agent 工具审批、结果展示和金融图表；Great UI 更突出页面过渡、文字／图片实验效果、社交卡片与设备模型；Beautiful UI 用于交互模式；Amicro 偏卡片编排；RareUI 可比较球体与特色侧边栏。 对照：[开放代码组件基座：shadcn/ui](./开放代码组件基座-shadcn-ui-2026-09-27.md)、[动画 React 组件源码库：Great UI](./动画React组件源码库-Great-UI-2026-09-22.md)、[AI 原生界面组件参考库：Beautiful UI](./AI原生界面组件参考库-Beautiful-UI-2026-08-17.md)、[React 微交互与过渡组件库：Amicro](../动效/React微交互与过渡组件库-Amicro-2026-08-23.md)、[独特交互动效组件库：RareUI](./独特交互动效组件库-RareUI-2026-09-20.md)。 |
| 接入前提与待核实项 | React 19、Tailwind 4、Motion（RN 版用 Reanimated + Gesture Handler + Uniwind）；MIT 核心免费，Pro 为付费层（534 件、终身 $179，2026-12-22 圣诞 8 折中）。源码归项目维护，不代表没有升级和兼容成本。收藏不表示 Skill/MCP 已安装。 |
| 检索词 | beUI registry llms.txt MCP Agent Skill React Native Approval Card Tool Result Streaming Response Heat Calendar Agent组件 Saurabh saurra3h |

> 核查记录：2026-09-16 首次收录（120 个组件、约 1.5k 星）；2026-12-22 复查官网、Pro 站与仓库（245 React + 100 React Native、2,258 星 / 127 fork、MIT，当天仍在推送）。收藏不证明已安装、已购买或已获授权。

## 内容摘要

beUI（GitHub 仓库 `starc007/ui-components`，作者 Saurabh）定位为「Animated components for React, Next.js and React Native」，主张 copy the source, own the code：组件不锁在 npm 包里，而是通过 shadcn registry 以 `bunx --bun shadcn add @beui/<slug>` 或 `npx shadcn@latest add @beui/<slug>` 把 TypeScript 源码写入项目目录，再自行调整样式、弹簧参数和业务状态。

技术栈为 React 19、Tailwind CSS 4、Motion（Framer Motion）与 TypeScript；官网当前标注 245 个 React 组件 + 100 个 React Native 组件，分类为 Components、AI Agents、Blocks、Charts、Micro Interactions、Sounds 六类（另有 Icons、Resources）。Motion 方向包含 Button（Metallic / Magnetic / Stateful）、Tilt Card、Morphing Modal、Animated Toast Stack、Dynamic Island、Command Palette、Bottom Sheet、Expandable Tabs、Select / Combobox / Multi-Select、Otp Input、Bloom Menu、Theme Toggle、Swipeable List、File Tree、Preview Rail、Text / Number Animation 等；每个组件都提供 live preview、usage 示例、源码和安装命令。

AI Agent 方向是这套库比较少见的部分，覆盖 Message Bubble、Prompt Input、Todo List、Code Block、Approval Card、File Diff、Tool Result、Streaming Response、Image Generation、Tool Approval、Citations、Agent Activity、AI Sidebar、Chat App 等 17 个条目，适合直接组装 Agent 工作台界面。Charts 方向包含 Heat Calendar、Returns Calendar、Price Target Fan、Market Cards 等偏金融与数据密集场景的组件。另提供主题切换的 View Transition API 实现、reduced-motion 回退和键盘可访问的交互细节。

项目同时面向 AI 代理做了适配：`llms.txt` 索引、`/r` registry JSON、组件 Markdown 文档、Agent Guide、OpenUI 集成，2026-12-22 复查新增 MCP server（Claude Code/Codex/Cursor 搜库并拉安装命令）与 Agent Skill（教 Agent 动效令牌、弹簧与 reduced-motion 规则）。React Native 版 100 个组件用 Reanimated + Gesture Handler + Uniwind 为触摸重做，`bunx beui-native add` 安装。仓库 MIT 许可，2,258 星，2026-12-22 当天仍在推送。Pro 层（pro.beui.dev）534 件：300 blocks、55 pages、13 templates、37 components、40 illustrations、89 React Native，终身 $179（圣诞 8 折中），免费层仍含全部核心组件源码。官网称 200k+ builders 在用（站方口径）。

## 为什么值得收藏

1. 组件量在同类型库中偏大（245 React + 100 React Native），且 MIT 开源、源码可复制进项目，不存在包升级或供应商锁定问题。
2. AI Agent 界面组件集是稀缺资源：Approval Card、Tool Result、Streaming Response、Citations、Agent Activity 等可以直接组合出 Agent 工作台。
3. 动效质量偏克制，提供 reduced-motion 回退和键盘操作支持，适合产品界面而不只是演示页面。
4. 对 AI 代理友好：llms.txt + registry JSON + 组件 Markdown，让 Codex 可以自己读组件规格并落地实现。
5. 维护活跃（最近推送到昨天），GitHub star 数可作为社区验证的参考信号。

## 未来可以怎么用

- 给 React 19 + Tailwind 4 + shadcn 项目按需挑 1-2 个组件补充关键交互（如 Command Palette、Tilt Card、Number Animation），避免全站堆动效。
- 搭 AI 产品原型时，直接用 Agent 组件组合出聊天、任务列表、工具审批和结果展示的界面骨架，再按自己的设计语言调整。
- 参考其 spring 参数、触发方式与 reduced-motion 实现，沉淀一份自己项目的动效规范。
- 借 `llms.txt` 与 registry 端点让 Codex 自动拉取组件源码，减少手写重复组件的时间。
- 做金融或数据看板时，参考 Heat Calendar、Returns Calendar、Market Cards 的信息密度与动画处理方式。

## 原始内容 / 链接

- 官网：[https://beui.dev/](https://beui.dev/)
- 组件总览：[https://beui.dev/components/motion](https://beui.dev/components/motion)
- GitHub：[https://github.com/starc007/ui-components](https://github.com/starc007/ui-components)（MIT，2026-12-22 实查 2,258 星 / 127 fork）
- Pro：https://pro.beui.dev/（534 件，终身 $179）
- llms.txt：[https://beui.dev/llms.txt](https://beui.dev/llms.txt)
- registry：[https://beui.dev/registry.json](https://beui.dev/registry.json)
- 典型安装：`bunx --bun shadcn add @beui/button-stateful`
- 本地预览：`_附件/收藏预览/beUI动画React组件库-首屏-2026-09-16.png`、`_附件/收藏预览/beUI动画React组件库-组件列表-2026-09-16.png`、`_附件/收藏预览/beUI动画React组件库-按钮组件详情-2026-09-16.png`
- 本地快照：`_附件/网页快照/beUI-2026-09-16/`（index.html、registry.json、llms.txt、README.md、LICENSE、源码 zip）

## 相关联想

- 与 [shadcn 动画 React 组件库：SmoothUI](../组件/Shadcn动画React组件库-SmoothUI-2026-08-22.md) 属于同类：都是 shadcn registry 分发的动画组件；beUI 的差异在 AI Agent 组件集与金融图表。
- 与 [React 微交互与过渡组件库：Amicro](../动效/React微交互与过渡组件库-Amicro-2026-08-23.md) 组合时，Amicro 偏动效原语与卡片编排，beUI 偏完整产品组件。
- 与 [网页动画库：Motion](../动效/网页动画库-Motion-2026-08-22.md) 是上下游关系：Motion 提供动画引擎，beUI 提供已调好的组件配方。
- 与 [AI 原生界面组件参考库：Beautiful UI](../组件/AI原生界面组件参考库-Beautiful-UI-2026-08-17.md) 互补：Beautiful UI 偏组件模式与视觉参考，beUI 直接给可安装源码。

## 适合反向调用的场景

- 我要给 React / Next.js 项目加一套动画交互组件，想直接改源码而不是引包。
- 我在搭 AI Agent 对话界面，需要消息、工具调用、审批、流式回答等现成组件。
- 我想参考金融数据看板的热力图日历、收益日历或市场卡片实现。
- 我想让 Codex 通过 llms.txt / registry / MCP 自己拉取并落地指定组件。
- 我要 React Native 的同款动效组件（Reanimated 版）。
- 我需要找 shadcn 生态里除 SmoothUI、Amicro 之外的又一个高质量动效组件来源。
