---
标题: "弹簧物理 UI 与确定性动效 Skill：d3motion-pro"
类型: "Skill"
分类: "03-Codex能力/Skills"
来源: "https://d3motion.pro/"
创建时间: "2026-12-14 14:27"
标签: ["Skill", "动效", "提示词", "弹簧物理", "HTML转视频", "微交互"]
状态: "收集"
价值评分: 4
可用于: ["AI 做 UI 动效", "HTML 动效转 MP4", "微交互组件", "产品演示视频"]
相关项目: ["Motion Prompt", "Gemini 4 Neon 苹果风动效", "Glisse"]
---

# 弹簧物理 UI 与确定性动效 Skill：d3motion-pro

## 直观预览

![](../../_附件/收藏预览/弹簧物理UI与确定性动效Skill-d3motion-pro-2026-12-14.png)

> d3motion.pro 官网 OG 图（2026-12-14 实查）：左侧主张"Turn Your HTML Animations Into Production-Ready Videos"，右侧是引擎里的 Bento 动效演示（存储卡、按住发布、专注模式开关、果冻滑块）与导出条（1,440 帧 @ 60.00 fps、0 掉帧）。图为官网宣传图，非本站实测截图。

## 一句话价值

一个教 Agent 做"有物理感的 UI + 能逐帧导出成视频的动效"的 Skill：弹簧预设、同心圆角、零杂色令牌、确定性时间函数、window.d3Motion 导出钩子——背后是 d3motion.pro 这个本地 HTML 转 MP4 引擎（内嵌 Chromium 逐帧步进 + FFmpeg 编码，最高 4K 60FPS，$29 终身）。Skill 负责"写得对"，引擎负责"导得准"，是一套闭环。

## AI 选用指南

| 项目 | 选用说明 |
| --- | --- |
| 优先选用条件 | 让 Agent 做交互 UI/微交互（磁吸按钮、形变岛、果冻滑块、粘性菜单、命令面板、里程表计数器）时；做 Bento 动效网格、产品演示、HTML 转 MP4 时；动效导出出现掉帧、漂移、首帧抖动时。 |
| 不适合或暂缓条件 | 只要静态页面/普通业务 UI 时（杀鸡用牛刀）；不用 d3motion.pro 导出时（确定性时间函数与导出钩子的收益减半，但弹簧预设与令牌仍可借）；需要商用导出视频但未购授权时（商用权只给订阅/终身用户）。 |
| 复用方式 | 把 SKILL.md 装给 Agent（Codex/Muse），按三模式选：交互 UI 用弹簧+同心圆角+令牌；动效视频用纯时间函数 + window.d3Motion 钩子；运行时套件内联 d3motion-core.js。导出走 d3motion.pro 桌面端拖入 HTML/ZIP 渲染。 |
| 输入与产出 | 输入：一句 UI/动效需求 → 产出：弹簧物理驱动的交互组件，或确定性动效 HTML（renderAt(t) 任意顺序调用结果一致）→ 经引擎导出 4K 60FPS MP4。 |
| 首次读取入口 | Skill 本体：用户 2026-12-14 上传的 SKILL.md（d3motion-pro）；产品：https://d3motion.pro/（桌面端）与 https://d3motion.pro/web（免费在线版）。 |
| 同类选择依据 | 与 [用 Gemini 4 Neon 做苹果风 UI 动效：三步提示词工作流](../工作流/用Gemini-4-Neon做苹果风UI动效-三步提示词工作流-2026-12-09.md)：那张是"让视频模型生成动效"，本卡是"写代码实现动效再逐帧导出"，一个生成、一个实现；与 [动效命名词表](../../01-界面设计/动效/动效命名词表-9个常用网页动效-2026-11-02.md)：词表给动作起名，本卡给动作参数与导出规范；与 [iOS 26 液态玻璃 React 组件库：Glisse](../../01-界面设计/组件/iOS26液态玻璃React组件库-Glisse-2026-12-05.md)：Glisse 是现成组件，本卡是让 Agent 现场造组件的方法。 |
| 接入前提与待核实项 | 手上只有 SKILL.md 本体，Skill 引用的 4 个 references（design-tokens / motion-engine / interactions 27 配方 / ui-patterns）与 scripts/d3motion-core.js 未随附，装给 Agent 前需补齐或只用本体。引擎价格与功能为官网口径（$9/月含 3 天试用、$29 终身，2026-12-14 实查），未实测导出质量；120 FPS 为 Skill 主张，官网桌面端标 24/30/60 FPS，120 未核实。 |
| 检索词 | d3motion、d3motion-pro、D3 Motion、HTML to MP4、弹簧物理、spring physics、确定性动效、deterministic motion、微交互、micro-interaction、果冻滑块、jelly slider、磁吸按钮、magnetic button、window.d3Motion、renderAt |

> 核查记录：2026-12-14 读用户上传的 SKILL.md 全文，并实查 d3motion.pro 官网（产品形态、功能、定价、模板库）与 /web 在线版。收藏不证明已安装、已运行或已获授权。

## 内容摘要

### 这是什么：一套 Skill + 一个引擎

- **Skill（d3motion-pro）**：教 Agent 用 D3 Motion 设计系统与动效引擎做三类活——交互 UI 与微交互、确定性动效与产品演示、可直接拷走的运行时套件。
- **引擎（d3motion.pro）**：本地桌面应用（Windows/macOS），把 HTML 动画转成 MP4。内嵌无头 Chromium 逐帧确定性步进（不掉帧）+ FFmpeg 编 H.264；支持 CSS keyframes、GSAP、Anime.js、Three.js、WebGL、SVG、Canvas、Lottie；最高 4K UHD @ 60 FPS（24/30/60 可选），9:16 / 1:1 / 4:3 / 16:9 预设，批量文件夹队列，按 CSS 选择器自动适配裁切，透明画布，自动检测循环时长，起始延迟，自动隐藏滚动条。100% 本地离线、零依赖（Chromium 与 FFmpeg 都打包好）。
- **定价（官网口径）**：$9/月（3 天免费试用）或 $29 终身；导出不限量；商用权（发布、广播、变现导出视频）只给有效订阅与终身用户。另有免费在线版 d3motion.pro/web 和 75+ 个免费动效 UI 模板（可下载/复制代码）。

### Skill 的核心规则（本体已核实）

**视觉地基（Zero-Slop Tokens）**
- 中性表面、卡片零蓝调：深色 --bg-app #09090B / --bg-window #0F0F12 / --bg-card #141417 / --bg-elevated #1C1C20；浅色 --bg-app #F7F7F5 / --bg-tray #EEEEEA / --bg-card #FFFFFF。
- 单一主强调色：皇家信号蓝 #2563EB / #3B82F6，或一个品牌色；禁止霓虹色乱撒。
- 字体：Plus Jakarta Sans 或 Inter；所有会动的数字开 tabular-nums；大标题负字距 -0.02em ~ -0.03em。
- 同心圆角：innerRadius = max(4, outerRadius - padding)（如卡片 28px、内边距 10px，内层块必须是 18px）。

**动效语言（弹簧预设，stiffness / damping）**
- 物理 UI 永不用 linear 或通用 ease。五组预设：follow (900, 50) 指针跟随无过冲无延迟；settle (280, 22) 拖拽释放落地一次微过冲；soft (260, 24) 大面板/抽屉/布局移位；lead (620, 36) + trail (190, 19) 拉伸橡皮筋药丸与 Dock；pop (520, 16) 图标/徽章选中弹出。
- 时间驱动导出：用 from-rest 阻尼弹簧 spring(p)（初速为零，120 FPS 下首帧不抖）；透明度/颜色交叉淡化用 soft(p)，大色块禁用 expo(p)（会闪）；状态切换用 xswap 双层交叉淡化，禁止 p > 0.5 硬切文本或图标填充。

**确定性导出**
- 每个视觉属性都是时间 t 的纯函数：不用 Math.random()、不用 Date.now()、不用会漂移的 CSS @keyframes。
- 挂 Tier-1 钩子 window.d3Motion = { duration, fps, width, height, renderAt(t, canvas) }，renderAt 只按时间戳 t 更新 DOM/Canvas，直接画进 canvas 才返回 true；保证 0 掉帧导出。
- 独立 HTML 规则：输出单文件 .html 时把辅助函数内联进普通 script 标签，不用 type="module" 的本地 import（file:// 下会被 CORS 拦）。

**交付前验证**
- 交互 UI：hover、press、drag、键盘 focus-visible、prefers-reduced-motion；数字跳动零布局移位（tabular-nums + 固定宽/里程表）。
- 动效场景：查 t=0（入场前）、t=0.5（入场）、中段、t=duration（循环/定格）无裁切、无 NaN、无突然弹出；renderAt 乱序调用（如先 3.2 后 0.4）结果一致。

### Skill 的引用文件（未随附，待补）

- references/design-tokens.md：深浅色 CSS 变量全表、字体阶梯、同心圆角、阴影。
- references/motion-engine.md：交互 RK4/Euler 弹簧求解器、确定性 draw(t) 数学、window.d3Motion 规格。
- references/interactions.md：27 个微交互配方（磁吸、果冻、粘性、形变岛、OTP、按住等）。
- references/ui-patterns.md：Bento 动效网格、Design Cursor Refine、AI Live Activity 组件、反杂乱清单。
- scripts/d3motion-core.js：可拷走的 JS 运行时（createSpring + spring/soft/expo/roll/tw/kf 时间辅助）。

## 为什么值得收藏

- 它把"动效做得高级"拆成了可执行数字：五组弹簧预设、同心圆角公式、色值令牌、负字距区间——Agent 照着写就不会写出 AI 味动效，和 Gemini 那张卡"把感觉写成数字"是同一条原理的另一面。
- 确定性时间函数 + renderAt 钩子是 HTML 动效转视频的正确姿势：逐帧步进不掉帧、乱序调用结果一致，比录屏和云端转换都稳；引擎 $29 终身、本地离线，对做抖音/社媒视频素材是现成生产力。
- 免费模板库 75+ 件可直接下，Skill 本体不依赖引擎也能借弹簧预设与令牌。

## 未来可以怎么用

- 让 Codex 做微交互/Bento 动效时把 Skill 装上，先选模式再动手，交付前跑验证清单。
- 做抖音产品演示、bot 素材视频时：写确定性动效 HTML → d3motion.pro 导出 9:16 MP4（商用需先购授权，$29 终身）。
- 补齐 4 个 references + d3motion-core.js 后，把 27 个微交互配方当组件弹药库。
- 把弹簧预设与同心圆角公式写进自己的 UI 提示词模板，跨项目复用。

## 原始内容 / 链接

- Skill 本体：用户 2026-12-14 上传的 SKILL.md（d3motion-pro；references 与 scripts 未随附）
- 产品官网：https://d3motion.pro/（桌面端下载、定价、模板库）
- 免费在线版：https://d3motion.pro/web

## 相关联想

- [用 Gemini 4 Neon 做苹果风 UI 动效：三步提示词工作流](../工作流/用Gemini-4-Neon做苹果风UI动效-三步提示词工作流-2026-12-09.md)：让模型生成动效 vs 写代码实现动效；两张卡的共同原理都是"感觉写成数字"。
- [动效命名词表：让 AI 精准动起来的 9 个动效名](../../01-界面设计/动效/动效命名词表-9个常用网页动效-2026-11-02.md)：给动作起名；本卡给动作参数与导出规范。
- [iOS 26 液态玻璃 React 组件库：Glisse](../../01-界面设计/组件/iOS26液态玻璃React组件库-Glisse-2026-12-05.md)：现成液态玻璃组件；本卡是让 Agent 现场造物理感组件的方法。

## 适合反向调用的场景

- 我最近收藏了哪些相关内容？
- 这个项目可以借用什么素材？
- 有没有类似表达、结构、做法可以复用？
- 让 AI 做微交互、Bento 动效、产品演示视频时，先查本卡选模式与弹簧预设。
- HTML 动效导出 MP4 掉帧/漂移时，调本卡看确定性时间函数与 renderAt 钩子。
