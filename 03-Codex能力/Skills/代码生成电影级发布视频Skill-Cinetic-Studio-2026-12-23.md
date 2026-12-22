---
标题: "代码生成电影级发布视频 Skill：Cinetic Studio"
类型: "Agent Skill"
分类: "03-Codex能力/Skills"
来源: "GitHub：https://github.com/Leonxlnx/cinetic；作者：Leon Lin（Leonxlnx）"
创建时间: "2026-12-23"
标签: ["Codex", "Agent Skill", "动效", "视频生成", "发布视频", "Remotion", "MIT", "开源项目", "可复用"]
状态: "收集"
价值评分: 4
可用于: ["产品发布视频", "功能演示视频", "抖音视频素材", "动效设计"]
相关项目: []
---

# 代码生成电影级发布视频 Skill：Cinetic Studio

## 直观预览

![](../../_附件/收藏预览/代码生成电影级发布视频Skill-Cinetic-Studio-2026-12-23.png)

> GitHub 仓库分享图。仓库首页有一支 60 秒 1080p60 展示片（带声音与字幕），就是用 Studio 本身做的。

## 一句话价值

给 coding agent 的动效设计 Skill：丢一句简报，它写脚本、做动画、按音乐剪辑、检查导出，交付成片加可改的源码；MIT，Codex 与 Claude Code 都有插件。

## AI 选用指南

| 项目 | 选用说明 |
| --- | --- |
| 优先选用条件 | 要做产品发布片、功能演示、更新说明或讲解视频，且希望成片可逐帧改代码时；给 Agent 一句简报即可开工。 |
| 不适合或暂缓条件 | 真人实拍、口播剪辑类视频不适合（它是代码动画）；只做单个 UI 动效导出时用 d3motion-pro 更轻。 |
| 复用方式 | 独立 Skill：npx skills add Leonxlnx/cinetic --skill cinetic-studio；或 Codex 插件 codex plugin marketplace add Leonxlnx/cinetic 后 codex plugin add cinetic@cinetic（插件含 Studio 与 Cinetic 2 Remotion 套件）。 |
| 输入与产出 | 输入：一句简报（讲什么、多长、给谁看） → 产出：成片（音乐、音效、字幕、鸣谢）+ 可编辑源码，改一个词改一行代码重渲单帧核对。 |
| 首次读取入口 | 仓库 https://github.com/Leonxlnx/cinetic ；Skill 本体 skills/cinetic-studio/SKILL.md；现场指南 docs/studio.md。 |
| 同类选择依据 | 本库强在整片叙事与剪辑（脚本→动画→配乐→导出检查）；d3motion-pro 强在单个 UI 动效的弹簧物理与确定性导出；Remotion 是底层渲染框架。整片选 Cinetic，单动效选 d3motion。对照：[弹簧物理 UI 与确定性动效 Skill：d3motion-pro](./弹簧物理UI与确定性动效Skill-d3motion-pro-2026-12-14.md)。 |
| 接入前提与待核实项 | 本地渲染需 Python 3.10+ 与带 libx264 的 FFmpeg，完整工具集另装 numpy/scipy/skia-python/uharfbuzz/opencv；也可用自有渲染器。MIT。收藏不表示已安装。 |
| 检索词 | Cinetic、Cinetic Studio、Leonxlnx、发布视频、launch film、代码做视频、动效设计Skill |

> 核查记录：2026-12-23 实查 GitHub 仓库与 README（10,112 星 / 626 fork，2026-09-28 建仓，12-19 推送，MIT，v3）。来源为小红书「开源日报」GitHub 热榜拆解（榜一连庄）。收藏不证明已安装或已实测出片。

## 内容摘要

### 是什么

- Cinetic v3，定位 motion design skill for coding agents：给 Agent 一份发布、功能演示、产品更新或讲解的简报，Studio 帮它写脚本、动画化画面、按音乐剪辑、检查导出。
- 交付物是成片加源码：示例里改一个变量（ink = "Cobalt" 改 "Coral"）重渲单帧即可核对配色，词会跳起来把墨洒满页面。
- 仓库带三个示例：Jump（改词演示）、Launch（剪辑地图，逐帧看交接）、Loop（四秒无缝循环）。

### 安装

- 独立 Skill 一条命令；或复制 skills/cinetic-studio 进 Agent 的 skills 目录；v3 发布包含 ZIP 与 .skill 文件。
- Codex 与 Claude Code 插件同时含 Studio 和 Cinetic 2 Remotion 套件；新片用 Studio，老项目可继续用 cinetic。
- 方向指南与渲染器解耦：自带本地工具用 Python + FFmpeg，也可接自己的渲染器。

### 简报长什么样

- 官方示例简报是完整一句话：做什么片、多长、展示什么变化、交付要含音乐音效鸣谢与可编辑源码。
- 强调视觉叙事：一句德语邀请从正式变亲昵，画面静止大半、只变该变的部分。

## 为什么值得收藏

1. 把发布视频从剪辑软件活变成代码活，改文案改配色不用重剪，适合高频出片。
2. 与 d3motion-pro 互补：一个整片叙事，一个单动效物理，合起来是完整的代码动效链。
3. Codex 插件一等支持，跟现有工作流直接接。
4. MIT 且源码交付，无锁定。

## 未来可以怎么用

- 新产品或新功能上线时用它出 20–60 秒发布片，抖音和官网同源复用。
- 把简报写法借到自己的视频需求模板：时长、受众、要展示的变化、交付清单。
- 与 VoiceStudio 串联：Cinetic 出画面，VoiceStudio 出本地配音。

## 原始内容 / 链接

- GitHub：https://github.com/Leonxlnx/cinetic（2026-12-23 实查 10,112 星 / 626 fork，MIT）
- 安装：`npx skills add Leonxlnx/cinetic --skill cinetic-studio`
- Codex 插件：`codex plugin marketplace add Leonxlnx/cinetic` 后 `codex plugin add cinetic@cinetic`

## 相关联想

- 与 d3motion-pro 同属代码动效：整片对单件。
- 与 MengTo Skills 的 procedural filmmaking 类技能同题材，可对照。
- Remotion 套件提示其底层渲染路线，商用前核 Remotion 许可（公司超 3 人需 Company License，见开源动作工作室工具链卡）。

## 适合反向调用的场景

- 有没有让 Agent 用代码做发布视频的 Skill？
- 产品演示视频想可编辑、改字不用重剪时调本卡。
- Codex 有什么现成的动效/视频插件？
