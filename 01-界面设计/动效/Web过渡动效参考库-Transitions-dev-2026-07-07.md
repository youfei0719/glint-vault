---
标题: "Web 过渡动效参考库：Transitions.dev"
类型: "界面动效"
分类: "01-界面设计/动效"
来源: "Transitions.dev：https://transitions.dev/"
创建时间: "2026-07-07 02:49"
标签: ["界面设计", "动效", "页面过渡", "CSS动画", "React组件", "Codex能力", "技能", "AI代理", "前端界面", "可复用"]
状态: "收集"
价值评分: 5
可用于: ["页面过渡", "组件动效", "前端界面质感", "AI辅助前端", "Codex Skill", "设计验收"]
相关项目: ["glint.red"]
---

# Web 过渡动效参考库：Transitions.dev

## 直观预览

![](../../_附件/收藏预览/Transitions-dev-2026-07-16.png)

> Transitions.dev 首屏截图，直观看它是页面过渡和动效参考库。

> 2026-12-21 更新：用户再次发来 skill 页要求收藏，查重命中本卡，按规矩更新旧卡不重复建。站点已从"动效参考库 + 一个 skill"长成"给 coding agent 的 UI 动效全家桶"：66 个动效（51 免费）、5 个 Skills、AI Builder、Motion Agent 代码扫描、MCP。仓库 1.9k 星 → 7,058 星。

## 一句话价值

给 coding agent 用的 UI 动效全家桶：66 个打磨过的过渡动效（51 个免费）可复制 CSS/React 或经 Skill 让 Agent 直接套用；5 个 Skills 教 Agent 产品动效与令牌规范；Builder 用 AI 生成组件；Motion Agent 扫描代码库给动效打分并以 PR 修复。免费层够个人用，Pro $12/月。

## AI 选用指南

| 项目 | 选用说明 |
| --- | --- |
| 优先选用条件 | 菜单展开、弹窗、Toast、Tabs、内容切换等组件进退场需要现成过渡配方时；让 Codex/Claude Code 写前端动效前装 Skill 定规范时；想给现有项目动效体检打分时（Motion Agent）。 |
| 不适合或暂缓条件 | 需要拖拽物理系统、复杂时间线或整套基础控件时不应仅靠过渡示例；需要弹簧物理微交互时看 d3motion-pro；Pro 动效与 Pro Skill 需付费（$12/月起）。 |
| 复用方式 | 官网浏览复制 CSS/React 代码；装免费 Skill（Transitions Library 51 个 / Polish / 设计系统 / 生成式效果）给 Agent；npx transitions-dev 查库；npx transitions-agent 扫描项目动效打分修复。 |
| 输入与产出 | 输入：组件与状态变化需求 → 产出：过渡配方代码（CSS/React）或 Agent 按令牌规范写出的动效；输入：代码库 → 产出：0–100 动效分 + 逐条修复 diff/PR。 |
| 首次读取入口 | 官网 https://transitions.dev/ ；Skill 页 https://transitions.dev/skill.html ；定价 https://transitions.dev/pro.html ；仓库 https://github.com/Jakubantalik/transitions.dev 。 |
| 同类选择依据 | Transitions.dev 优先解决过渡节奏与 Agent 套用；Motion 负责运行时动画能力；Emil Skills 用于评审既有动画；d3motion-pro 负责弹簧物理与动效导出视频。对照：[网页动画库：Motion](./网页动画库-Motion-2026-08-22.md)、[设计工程 AI 技能库：emilkowalski Skills](../../03-Codex能力/Skills/设计工程AI技能库-emilkowalski-Skills-2026-07-02.md)、[弹簧物理 UI 与确定性动效 Skill：d3motion-pro](../../03-Codex能力/Skills/弹簧物理UI与确定性动效Skill-d3motion-pro-2026-12-14.md)。 |
| 接入前提与待核实项 | 免费层：51 个动效 + 免费 Skill + Builder 100 额度/月 + Motion Agent 无限扫描与 10 次托管修复/月（官网口径，2026-12-21 实查）；Pro $12/月含全部 66 个 + Pro Skill + MCP + 商用授权；Business $59/月。仓库许可未明示（NOASSERTION），代码复用以官网授权口径为准。收藏不表示 Skill 已安装。 |
| 检索词 | Transitions.dev、CSS transition、easing、enter exit、页面切换、过渡、Motion Agent、transitions-agent、动效打分、Jakub Antalik；别名：Skill |

> 核查记录：2026-07-07 首次收录（仓库约 1.9k 星）；2026-12-21 复查官网、Skill 页、Pro 定价页与仓库（7,058 星 / 343 fork，2026-04-21 建仓，12-20 仍在推送）。收藏不证明已安装、已运行或已获授权。

## 内容摘要

### 是什么（2026-12-21 现状）

- 作者 Jakub Antalik 的"UI motion for coding agents"：动效库 + Skills + AI Builder + Motion Agent + MCP，五件套。
- 动效库 66 个打磨过的过渡（51 免费、15 Pro），分类：设计系统 / 必备 / AI Agents / 效果 / 文本 / Pro。例：卡片缩放、数字 3D 鼓轮、通知徽章、文本模糊切换、菜单/弹窗/面板开关、Tabs 滑块、Toast、骨架屏、流光文本、拖拽物理、磁吸滑块、表格 FLIP 重排等。每个可复制代码或 Remix。
- 动效令牌化：duration-fast 250ms、ease-smooth-out、scale-medium 0.97、blur-small 2px、distance-base 8px——时长、缓动、缩放、模糊、距离都有命名刻度，Agent 照刻度写而不是随手填 0.3s。

### 五个 Skills（skill.html）

- **Transitions Library Pro**（Pro）：全部 66 个动效的 Skill。
- **Transitions Library**（免费）：51 个免费动效的 Skill。
- **Transitions Polish**（免费）：把现有动效调到令牌刻度上。
- **Design system motion**（免费）：设计系统动效规范。
- **Generative effects**（免费）：生成式 UI 效果。
- 兼容 Claude Code、Cursor、GitHub Copilot、Codex、Gemini CLI；教 Agent 全部动效配方及套用/打磨命令。

### Builder 与 MCP

- Builder：描述组件（可附图、挂 Skill 与库）→ AI 生成 HTML/CSS 或 React 组件，可 Remix 社区组件。
- MCP：把 Builder 的 Agent 接进自己的 coding agent（Pro 含）。

### Motion Agent（npx transitions-agent）

- 扫描代码库给动效打 0–100 分，每条问题映射到修复它的配方（如"弹窗无过渡→modal 配方""transition: all 动布局→点名属性""硬编码 0.3s 无令牌→--duration-quick""缺 prefers-reduced-motion 守卫"）。
- 本地确定性运行：不用 AI、不需账号；修复以 diff 呈现、确认后提 PR；GitHub Action 可给每个 PR 打分并拦截动效质量下降的合并。
- 免费层：无限扫描 + 每月 10 次托管 polish 修复；Business 含 revamp 全量重写与每月 200 次修复。

### 定价（官网口径，2026-12-21 实查）

- **Free $0**：免费库（51）+ 免费 Skill + Builder 100 额度/月（约 5 个组件）+ Motion Agent 无限扫描与 10 次托管修复/月，个人用。
- **Pro $12/月**：全部 66 个 + Pro Skill（React/Next.js/TypeScript）+ Builder 600 额度/月 + MCP + 商用授权、项目不限；年付免 2 个月，另有终身档。
- **Business $59/月**：5 席位起，完整 Motion Agent（200 次修复/月、polish+revamp、CI 提 PR）。

### 首次收录时的样子（2026-07-07）

- 当时定位"收集 Web UI 过渡动效的参考库"：浏览效果、复制 CSS、agent skill 与 refine 工具；仓库约 1.9k 星、62 fork，主张 "Smooth transitions in seconds"。

## 为什么值得收藏

1. 页面过渡和组件动效是前端质感的关键，但很容易做得生硬；这个库可以作为动效节奏参考。
2. 它同时服务设计师、开发者和 AI agent，适合放进自己的 AI 前端工作流。
3. 可复制 CSS 使它不只是灵感站，而是能快速迁移到项目里的素材库。
4. agent skill 的存在适合后续整理成 Codex / Cursor / Claude Code 的前端动效规则。
5. 对 glint.red 这类需要更高界面完成度的项目，可以作为页面切换、卡片入场、菜单展开和局部状态变化参考。
6. （2026-12-21 补）Motion Agent 把"动效好不好"变成可打分、可拦截的工程指标，令牌刻度 + 配方映射的思路可借到自己的产品验收里。

## 未来可以怎么用

- 做 landing page 或产品页时，用它挑选页面入场、卡片出现、菜单展开、内容切换等过渡效果。
- 写前端 prompt 时，把它作为“动效参考来源”，要求 agent 遵循其中的节奏、时长和 easing。
- 把其中好用的 transition 模式拆成自己的组件规范：进入、退出、展开、收起、hover、focus、route change。
- 和 Border Beam、Dynamic Island Header、收藏按钮流光效果一起，整理成“小面积动效 + 页面过渡”的 UI 动效库。
- 给 Codex 装免费 Transitions Library Skill，做 UI 时让它按配方与令牌写动效。
- 对 stockmon / youfei.me 跑一次 npx transitions-agent，看动效分和问题清单。

## 原始内容 / 链接

- 官网：https://transitions.dev/
- Skill 页：https://transitions.dev/skill.html
- 定价：https://transitions.dev/pro.html
- GitHub：https://github.com/Jakubantalik/transitions.dev（2026-12-21 实查 7,058 星 / 343 fork；2026-07-07 首次收录时约 1.9k 星 / 62 fork）

## 相关联想

- 可与 `React 发光边框动效组件：Border Beam` 组成“局部强调动效”素材组。
- 可与 `灵感 Header 动效：Dynamic Island` 组成“导航与状态过渡”素材组。
- 如果后续继续收集动效库，可按“页面过渡、微交互、CTA 高亮、导航形变、AI agent skill”拆索引。
- 与 d3motion-pro 互补：本卡管过渡配方与令牌，d3motion 管弹簧物理与导出。

## 适合反向调用的场景

- 有没有适合网页页面切换和组件入场的动效参考？
- AI 写前端页面时，如何让 transition 更自然？
- glint.red 的界面过渡可以参考什么？
- 我收藏过哪些可复制 CSS 的动效库？
- 有哪些适合做 Codex 前端动效 Skill 的素材？
- 想给项目动效打分体检时，调本卡看 Motion Agent。
