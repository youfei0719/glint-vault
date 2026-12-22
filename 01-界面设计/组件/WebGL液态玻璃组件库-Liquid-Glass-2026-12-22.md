---
标题: "WebGL 液态玻璃组件库：Liquid Glass"
类型: "开源组件库"
分类: "01-界面设计/组件"
来源: "GitHub：https://github.com/bilalgursen/liquid-glass；文档：https://liquidglass.onemorethink.dev；作者：Bilal Gürşen（bilalgursen）"
创建时间: "2026-12-22"
标签: ["界面设计", "UI组件", "React组件", "液态玻璃", "WebGL", "动效", "shadcn/ui", "MIT", "开源项目", "可复用"]
状态: "收集"
价值评分: 4
可用于: ["React 产品界面", "玻璃质感控件", "微交互与状态反馈", "落地页质感"]
相关项目: []
---

# WebGL 液态玻璃组件库：Liquid Glass

## 直观预览

![](../../_附件/收藏预览/WebGL液态玻璃组件库-Liquid-Glass-2026-12-22.png)

> GitHub 仓库分享图。组件实物在文档站逐个可玩：每个控件都是 WebGL2 绘制的折射透镜，带弹簧物理。

## 一句话价值

21 个 WebGL2 液态玻璃 React 控件（按钮、开关、滑杆、菜单、对话框、Toast、日期轮等），每个以一个动词命名、互不重叠，折射透镜加弹簧物理；MIT 开源，shadcn registry 一条命令装源码，附 llms.txt 与 Agent Skill。

## AI 选用指南

| 项目 | 选用说明 |
| --- | --- |
| 优先选用条件 | React 项目想要 iOS 26 式液态玻璃质感控件（按钮膨胀、菜单熔出、滑杆透镜）且能接受 WebGL 渲染时；让 Agent 装组件时先装其 Skill 保证逐字复制不重写玻璃。 |
| 不适合或暂缓条件 | 需要整套基础控件基座时不选它（只有 21 个玻璃控件）；低端设备或大量同屏玻璃控件时 WebGL 成本要实测；非 React 暂不支持（Vue/Svelte/Solid/Angular 宣称在路上）。 |
| 复用方式 | npx shadcn add registry 一条命令，或复制 src/components/liquid-glass/ 目录进项目；Agent 先读 llms.txt 或装 Skill（npx skills add bilalgursen/liquid-glass）。 |
| 输入与产出 | 输入：目标控件与材质（clear/tinted） → 产出：项目内源码组件；部分组件依赖 @ui-sdk/core 与 @ui-sdk/react。 |
| 首次读取入口 | 仓库 https://github.com/bilalgursen/liquid-glass ；文档 https://liquidglass.onemorethink.dev ；llms.txt https://liquidglass.onemorethink.dev/llms.txt 。 |
| 同类选择依据 | 本库强在 WebGL 真折射与弹簧手感、动词命名选型快；Glisse 强在同一块 Glass 材质读背景像素折弯、23 组件共用材质；beUI/Bencho 是通用动画/交互组件不是玻璃专精。对照：[iOS 26 液态玻璃 React 组件库：Glisse](./iOS26液态玻璃React组件库-Glisse-2026-12-05.md)、[动画 React 组件库：beUI](./动画React组件库-beUI-2026-09-16.md)、[交互 React 组件库：Bencho](./交互React组件库-Bencho-2026-12-22.md)。 |
| 接入前提与待核实项 | React 19 + Tailwind CSS v4 + @/ 别名；标注 Needs 的组件另需 @ui-sdk/core、@ui-sdk/react，其余零 npm 依赖。MIT 许可。收藏不表示已安装。 |
| 检索词 | Liquid Glass、bilalgursen、WebGL玻璃、液态玻璃、GlassButton、GlassTabs、折射透镜、onemorethink |

> 核查记录：2026-12-22 实查 GitHub 仓库与 README（7,660 星 / 437 fork，2026-10-29 建仓，12-15 推送，MIT）及文档站首页。收藏不证明已安装或已实测性能。

## 内容摘要

### 是什么

- 作者 Bilal Gürşen 一人维护，定位 "glass controls for React: every button, switch and slider is a refracting WebGL lens with spring physics"。
- 21 个组件，每个以一个动词命名、功能互不重叠，选型不用纠结：Press GlassButton（指针下膨胀）、Merge GlassActionButton（箭头液滴熔进本体，异步状态 Deploying→Deployed）、Travel GlassTabs（选中态以透镜旅行）、Flow GlassBadge、Drag GlassSlideToConfirm、Hold GlassCard、Share GlassButtonGroup、Open GlassDropdownMenu、Unfold GlassPopover、Grow GlassMenu、Rise GlassDialog、Part GlassAccordion、Arrive GlassToaster、Spin GlassDateReel、Turn sweepPage（整页色彩波浪转场，函数非组件）、Slide RangeSlider、Flip Switch、Tick Checkbox、Find GlassSearch、Type GlassInput、Stretch GlassSelect。
- WebGL2 绘制，行为层来自 UI SDK；每个组件有独立文档页：活示例、演示源码原文、"use it for / not for"、props、安装命令。
- 文档站英文加土耳其文，Cloudflare Pages 部署，构建时预渲染并生成 llms.txt、Markdown 与 registry。

### 安装与依赖

- `npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/liquid-glass.json`，或整目录复制源码。
- 要求 React 19、Tailwind CSS v4、@/ 路径别名；多数组件需 @ui-sdk/core 与 @ui-sdk/react，少数（Badge、SlideToConfirm、Card、ActionButton、sweepPage）零依赖。
- Agent 支持：llms.txt 加 Skill（skills/liquid-glass/），明确要求 Agent 逐字复制组件文件、不许自己重实现玻璃效果。

### 状态

- 2026-10-29 建仓，不到两个月 7,660 星、437 fork；MIT；靠 GitHub Sponsors 维持（已有 Gold 赞助商）。
- Vue、Svelte、Solid、Angular 版本宣称 coming soon，未核实进度。

## 为什么值得收藏

1. 液态玻璃赛道里星数最高的独立实现之一，WebGL 真折射加弹簧，比 CSS 磨砂更接近 iOS 26 原生手感。
2. 动词命名法（Press/Merge/Travel/Flow…）选型极快，这套命名思路本身可借到自己的组件规范。
3. Skill 明确禁止 Agent 重写玻璃、要求逐字复制，是对 AI 协作很务实的设计。
4. 与 Glisse 形成对照组：一个 WebGL 透镜控件集，一个读背景像素的共用材质，选型时可按场景比。
5. MIT 且源码自持，无供应商锁定。

## 未来可以怎么用

- 落地页或产品关键控件（主按钮、Tabs、开关）想要玻璃质感时，从这里挑 1–2 个装，不要全站铺。
- 与 Glisse 同屏对比实测：折射真实感、性能、非 Chromium 表现，再定玻璃路线。
- 借动词命名法整理自己的组件清单。
- 让 Codex 装组件前先装其 Skill，避免它把玻璃效果改写走样。

## 原始内容 / 链接

- GitHub：https://github.com/bilalgursen/liquid-glass（2026-12-22 实查 7,660 星 / 437 fork，MIT）
- 文档：https://liquidglass.onemorethink.dev
- llms.txt：https://liquidglass.onemorethink.dev/llms.txt
- 安装：`npx shadcn@4.24.1 add https://liquidglass.onemorethink.dev/r/liquid-glass.json`

## 相关联想

- 与 Glisse 同为液态玻璃：本库 WebGL 透镜控件，Glisse 共用材质读背景折弯。
- 与 Bencho 的 Dynamic island、Slide to confirm 同题材，可对照手感实现。
- 动词命名与 Transitions.dev 的配方命名、动效命名词表互为参照。

## 适合反向调用的场景

- 有没有 WebGL 真折射的液态玻璃 React 控件库？
- iOS 26 玻璃质感搬到网页，除了 Glisse 还有什么选择？
- 玻璃按钮/开关/滑杆要弹簧手感时调本卡。
- 哪些组件库给 Agent 准备了 Skill 和 llms.txt？
