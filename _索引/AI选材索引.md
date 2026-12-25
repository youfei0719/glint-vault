# AI 选材索引

更新：2026-10-24。当前覆盖 134 张收藏；按主要任务分组，每张只列一次。这里用于初筛，最终选择必须读取原卡的「AI 选用指南」。跨分类搜索可用英文名称、别名和原卡的检索词。

先读[AI 使用入口](../AI使用入口.md)；逐卡证据与缺口见[核查报告](./AI选材核查报告.md)。工作日志单独使用[工作索引](./工作索引.md)。

## 快速分流

| 当前问题 | 先比较 | 不要混选 |
| --- | --- | --- |
| 不清楚用户任务或页面结构 | JTBD → Vibe 视觉词典 → NameThatUI / Component Gallery | 命名、模式与源码是不同层次 |
| 基础表单与表格 | shadcn/ui：可编辑源码；HeroUI：另一套基础体系；已有基座优先复用 | 不用装饰动效库替换基础组件体系 |
| Agent 审批、工具执行和证据 | Beautiful UI、beUI | 仅需流式文字/图片等待时看 Generative Loaders |
| 作品集卡片编排或互动 | Amicro、FeralUI；Great UI 的转场、文字／图片效果和设备模型；球体与导航可比较 RareUI | 不要求所有项目都有物理动效 |
| 纯 JavaScript 页面动画 | Motion 的 JavaScript 入口、CSS 过渡 | 不能直接安装 React-only 配方 |
| 声音反馈 | Cuelume：实时合成；UISFX：语义目录与风格资产 | 静态音频、运行时合成与整个声音系统不同 |
| 汇报交付 | DashiAI PPT：HTML 演示；open-kimi-ppt：PPTD/PPTX；Lieflat Charts：HTML 图表 | 图表非完整演示；非商业许可影响候选资格 |
| 文字与人格 | Writing DNA：语料风格；rnskill：单篇精修；Soul Skill：人格知识 | 文风、人格、语音链路不互相替代 |
| 网关与数据 | TokHub：模型请求；OpenConnector：应用动作；Openpanel：产品事件 | 不按“AI平台”三个字泛配 |
| 视频工作 | Yoinks：获取；Recordly：录制；ChatCut：剪辑；live-panel：生成 | 下载、录屏、生成和剪辑是不同工序 |

## 需求澄清与设计选型

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [Vibe Coding 视觉词典：布局、结构、导航与组件](../01-界面设计/交互细节/Vibe-Coding视觉词典-布局结构导航组件-2026-08-05.md) | 页面需求→结构、布局、导航、组件四层 Brief；用于编码前澄清。 | 套用方法 | 方法，非组件源码 |
| [UI 设计真实产品灵感库：UI Notes](../01-界面设计/灵感库/UI设计真实产品灵感库-UI-Notes-2026-07-27.md) | 中文真实 App 截图与流程，研究移动端竞品。 | 视觉参考 | 不是组件工程 |
| [Dashboard 设计系统：BoardUI](../01-界面设计/组件/Dashboard设计系统-BoardUI-2026-07-09.md) | 后台 KPI、筛选、表格的信息密度与设计拆解。 | 视觉参考；套用方法 | 快照非原组件库 |
| [安卓相框家庭看板改造：photo-frame-dashboard](../04-工具网站/开源项目/安卓相框家庭看板改造-photo-frame-dashboard-2026-10-14.md) | 家庭常驻屏看板：一眼总览不滚动、按人分日程泳道、下一件事英雄卡、60 秒回首页/120 秒照片 Ambient/夜间暗红模式、断网自愈与老 WebView 106 兼容清单；含安卓相框改机全链路。 | 视觉参考；套用方法；架构参考 | 仓库未见 LICENSE，代码许可待核实；改机须逐台核对主控并先做校验备份；Dashboard 为 mock 数据范本 |

| [React 组件与 Dashboard 区块库：Watermelon UI](../01-界面设计/组件/React组件与Dashboard区块库-Watermelon-UI-2026-08-22.md) | React Dashboard 与完整区块构图，先看结构。 | 视觉参考；复制代码（取得对应访问权限后） | Premium 权益未逐项确认 |
| [UI 元素命名视觉词典：NameThatUI](../01-界面设计/组件/UI元素命名视觉词典-NameThatUI-2026-07-18.md) | 把模糊界面描述转成准确组件名与平台术语。 | 套用方法；视觉参考 | 名称词典，非实现库 |
| [动效命名词表：让 AI 精准动起来的 9 个动效名](../01-界面设计/动效/动效命名词表-9个常用网页动效-2026-11-02.md) | 9 个常用网页动效的口语→术语对照（Count Up/Marquee/Stagger 等）与点名句式，给 AI 下动效指令前先换词。 | 套用方法；查词表 | 命名层，非实现；仅 9 个入门词 |
| [用 Gemini 4 Neon 做苹果风 UI 动效：三步提示词工作流](03-Codex能力/工作流/用Gemini-4-Neon做苹果风UI动效-三步提示词工作流-2026-12-09.md) | 让 AI 做苹果风 UI 动效/液态玻璃演示；第一版“技术都对、看着不对”时。 | 按三段提示词顺序跑：给参考 → 写成数字 → 生成视频 | 模型名与截图自查为作者实测，未复现 |
| [弹簧物理 UI 与确定性动效 Skill：d3motion-pro](03-Codex能力/Skills/弹簧物理UI与确定性动效Skill-d3motion-pro-2026-12-14.md) | 让 Agent 做微交互/Bento 动效/产品演示；HTML 动效导出 MP4 掉帧漂移时。 | 装 Skill 选模式：交互用弹簧预设，导出用确定性时间函数+renderAt 钩子 | references 与 core.js 未随附需补齐；商用导出需购授权 |
| [动效命名与样本库：Motion Prompt](../01-界面设计/动效/动效命名与样本库-Motion-Prompt-2026-11-11.md) | 192 个带编号的动效/镜头/UI/落地页/照片光影名字词库：动态样本+含义+点单示例（五语含简中），Skill 勾选后 Agent 按编号取规格与代码复刻。 | 安装 Skill；查名单套用 | 需 Node 18+；未本地实测 |
| [界面组件设计案例库：Component Gallery](../01-界面设计/组件/界面组件设计案例库-Component-Gallery-2026-07-16.md) | 比较组件模式和真实案例，判断该用何种控件。 | 视觉参考；套用方法 | 非统一源码库 |
| [JTBD 用户任务理论](../09-研究资料/JTBD用户任务理论-2026-07-29.md) | 把模糊需求转成情境、进展、替代方案与 Job Story。 | 套用方法 | 假设不等于用户事实 |
| [Apple 官网排版细节鉴赏](../01-界面设计/交互细节/Apple官网排版细节鉴赏-2026-10-06.md) | Apple.cn 中文排版细节拆解：定制字体栈、标点宽度、nowrap 换行保护、标题视觉校正、中西文空距；有源码证据、可直接复现。 | 套用方法；视觉参考 | SF Pro SC 不可直接使用；BY-NC 4.0 |

## 基础组件与设计系统

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [开放代码组件基座：shadcn/ui](../01-界面设计/组件/开放代码组件基座-shadcn-ui-2026-09-27.md) | 开放代码的基础控件与 registry 分发；不是 Agent 流程或装饰动效库。 | 安装／复制源码；读取文档 | 按目标框架和项目配置接入，第三方 registry 单独核查 |
| [Meta 开源设计系统：Astryx](../01-界面设计/组件/Meta开源设计系统-Astryx-2026-11-09.md) | Meta 开源的完整设计系统：150+ 组件、7 主题、页面模式与 Agent 原生 CLI（manifest 自描述/版本对齐文档/JSON 信封）。 | 安装依赖后套用 | Beta；仅 React 19+；图表包仅 canary |

## 局部交互与动画实现

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [React 发光边框动效组件：Border Beam](../01-界面设计/动效/React发光边框动效组件-Border-Beam-2026-07-07.md) | 现有 CTA 或卡片的环绕发光边框；只做局部强调。 | 视觉参考 | 源码入口待确认 |
| [React 微交互与过渡组件库：Amicro](../01-界面设计/动效/React微交互与过渡组件库-Amicro-2026-08-23.md) | React 过渡原语和 ARC、CoverFlow 卡片编排。 | 复制源码；视觉参考 | React 与 Motion |
| [Web 过渡动效参考库：Transitions.dev](01-界面设计/动效/Web过渡动效参考库-Transitions-dev-2026-07-07.md) | 组件进退场过渡配方；给 Codex 装动效 Skill；项目动效打分体检。 | 复制 CSS/React 或装免费 Skill；npx transitions-agent 扫描修复 | 51 免费/15 Pro，Pro $12/月；仓库许可未明示 |
| [灵感 Header 动效：Dynamic Island](../01-界面设计/动效/灵感Header动效-Dynamic-Island-2026-07-06.md) | 胶囊 Header 形变的视频参考，供提取交互规格。 | 视觉参考 | 不是现成源码 |
| [网页动画库：Motion](../01-界面设计/动效/网页动画库-Motion-2026-08-22.md) | 底层布局、拖拽和滚动动画引擎，区分 JS、React、Vue。 | 安装依赖 | 按目标框架选 API |
| [CSS 动画按钮库：Animated Buttons](../01-界面设计/按钮/CSS动画按钮库-Animated-Buttons-2026-07-16.md) | 单个 CTA 的 hover、按下等 CSS 按钮效果。 | 视觉参考；复制代码 | 业务状态需连接 |
| [收藏按钮流光高亮效果](../01-界面设计/收藏按钮流光高亮效果-2026-07-02.md) | 已有流光收藏按钮片段；改造图标与成功反馈。 | 复制代码；视觉参考 | 不含收藏持久化 |
| [shadcn 动画 React 组件库：SmoothUI](../01-界面设计/组件/Shadcn动画React组件库-SmoothUI-2026-08-22.md) | shadcn 动画配方，如 Number Flow、Hero 与媒体反馈。 | 复制源码；视觉参考 | React；Free/Pro 分层 |
| [shadcn 动画组件库：Cult UI](../01-界面设计/组件/Shadcn动画组件库-Cult-UI-2026-11-15.md) | shadcn 动画扩容货架：150+ 全免费组件/区块/模板，registry 命名空间按名安装、源码自持，文档带 llms.txt 与 MCP server。 | 安装依赖后套用 | 需 shadcn+Tailwind v4；未本地验证 |
| [Cal.com 官方设计系统：coss ui](../01-界面设计/组件/Cal.com官方设计系统-coss-ui-2026-11-23.md) | Cal.com 官方设计系统（前身 Origin UI）：53 个基础组件，Base UI 底座、shadcn 同语 token；Chat UI（Composer）与 Agent Skills 一键装。 | 复制源码；按迁移指南切底座 | 需 React + Tailwind v4；未本地验证 |
| [iOS 26 液态玻璃 React 组件库：Glisse](01-界面设计/组件/iOS26液态玻璃React组件库-Glisse-2026-12-05.md) | iOS 26 Liquid Glass 风格的 React 界面；TabBar/Toolbar/Sheet 等苹果原生控件直接拿。 | npm install glisse；用 items 数组与 --lg-* 主题变量 | 玻璃下须有内容可折；非 Chromium 暂无折弯 |
| [独特交互动效组件库：RareUI](../01-界面设计/组件/独特交互动效组件库-RareUI-2026-09-20.md) | 按 Display、AI kit、Navigation、Inputs、Feedback 选单组件；适合流体球体、Grid Reveal、特色侧边栏、时长输入、任务列表与通知反馈。 | 复制源码；视觉参考；按单组件页读取依赖、Props 与安装入口 | React + shadcn CLI；通常 MIT + Commons Clause + 署名，个别组件许可需逐页核对 |
| [动画 React 组件源码库：Great UI](../01-界面设计/组件/动画React组件源码库-Great-UI-2026-09-22.md) | 页面／主题过渡、文字与图片实验效果、社交卡片、浮动菜单和设备模型；以复制源码为主。 | 复制源码；视觉参考；安装目标组件依赖 | React；Tailwind；Motion；根 LICENSE 与 README 的 MIT 声明冲突，禁止再包装分发 |
| [React 着色器组件库：shadercn](../01-界面设计/动效/React着色器组件库-shadercn-2026-10-07.md) | WebGPU/WGSL 着色器 React 组件，走 shadcn registry 接入。 | 安装依赖；视觉参考 | MIT；需 WebGPU 环境；未安装验证 |
| [智能骨架屏组件库：Skullet](../01-界面设计/动效/智能骨架屏组件库-Skullet-2026-11-03.md) | 量真内容画骨架的智能骨架屏库（React/Vue/Svelte/原生）：骨架与内容同尺寸零布局偏移，形状记忆与智能显现编排齐全。 | 安装依赖后套用 | 新库（约444星）未本地验证；图片须预设尺寸 |
| [WGSL 计算着色器沙盒：compute.toys](../04-工具网站/在线工具/WGSL计算着色器沙盒-compute-toys-2026-10-07.md) | 在线编写 WGSL 计算着色器的沙盒与 44 页社区画廊。 | 使用工具；视觉参考 | 需 WebGPU 浏览器；作品许可另查 |
| [等距线框插画生成 Skill：hairline](../01-界面设计/动效/等距线框插画生成Skill-hairline-2026-10-07.md) | 27 个会回应指针的等距线框 SVG 插画；hairline-create Skill 按想法生成单文件 HTML。 | 安装依赖；读取 Skill；视觉参考 | MIT；未安装验证 |

## 交互音效

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [UI 音效设计与开源音效库：UISFX](../01-界面设计/动效/UI音效设计与开源音效库-UISFX-2026-08-21.md) | 按语义事件组织 cue、风格包和音频资产，构建声音系统。 | 安装依赖；使用音频资产 | 浏览器播放与循环清理 |
| [Web 交互音效库：Cuelume](../01-界面设计/动效/Web交互音效库-Cuelume-2026-07-17.md) | 少量 Web Audio 实时合成提示音，不需音频文件。 | 安装依赖 | 现代浏览器与 ESM |
| [免费专业音效库：Sonniss GDC Bundle](../04-工具网站/在线工具/免费专业音效库-Sonniss-GDC-Bundle-2026-12-25.md) | 影视游戏级 WAV 音效库，免版税可商用。 | 官网下包按文件名检索 | UI 小音效改用 UISFX/Cuelume；禁 AI 训练 |

## 人工智能产品界面

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [生成式 UI 加载动效 React 组件库：Generative Loaders](../01-界面设计/动效/生成式UI加载动效React组件库-Generative-Loaders-2026-08-10.md) | TextLoader 流式文字、InlineLoader 等待、ImageLoader 图片占位。 | 安装依赖；视觉参考 | React；需导入样式 |
| [AI 原生界面组件参考库：Beautiful UI](../01-界面设计/组件/AI原生界面组件参考库-Beautiful-UI-2026-08-17.md) | Agent 任务、工具、审批、来源和 Diff 的模式及示例。 | 视觉参考；复制代码 | 不包含 Agent 后端 |
| [动画 React 组件库：beUI](../01-界面设计/组件/动画React组件库-beUI-2026-09-16.md) | registry 源码，突出 Agent 工具审批、结果与金融数据组件；245 React+100 React Native。 | shadcn CLI 装源码；MCP/Agent Skill 让 Agent 自己拉 | MIT 核心免费；Pro 534 件 $179 终身 |
| [交互 React 组件库：Bencho](../01-界面设计/组件/交互React组件库-Bencho-2026-12-22.md) | 有手感的微交互块（按手势分类）、UI 音效、交互灵感墙。 | 官网把玩调参后复制源码；Pro 经 MCP 拉组件 | 免费块 MIT（41 块开源）；Pro €99/年，Forever 价待核实 |
| [20个开源React组件合集：别手搓](../01-界面设计/组件/20个开源React组件合集-别手搓-2026-12-25.md) | React 单点组件选型表，全 MIT。 | 按需求查表装包 | 需整套设计系统时改查 coss ui/Astryx |
| [WebGL 液态玻璃组件库：Liquid Glass](../01-界面设计/组件/WebGL液态玻璃组件库-Liquid-Glass-2026-12-22.md) | iOS 26 式玻璃质感控件，WebGL 真折射加弹簧手感。 | shadcn registry 装源码；Agent 先装其 Skill | React 19+Tailwind v4；部分组件需 @ui-sdk 包；MIT |
| [代码生成电影级发布视频 Skill：Cinetic Studio](../03-Codex能力/Skills/代码生成电影级发布视频Skill-Cinetic-Studio-2026-12-23.md) | 整片叙事与剪辑，脚本→动画→配乐→导出 | npx skills add 装 Skill 或 Codex 插件 | 本地渲染需 Python+FFmpeg；MIT |
| [全本地语音工作室：VoiceStudio](../04-工具网站/开源项目/全本地语音工作室-VoiceStudio-2026-12-23.md) | 本地配音与克隆，素材不出机器 | 下载安装包，模型按需下；可接 MCP | 默认模型权重非商用，客户项目核许可 |
| [Agent 工程系统：ECC](../03-Codex能力/Skills/Agent工程系统-ECC-2026-12-23.md) | 规划→验证→自审→记忆的工程循环 | 只从官方渠道装，挑单件借鉴 | 体量大勿全量覆盖既有规范 |
| [设计师 Agent 技能集：MengTo Skills](../03-Codex能力/Skills/设计师Agent技能集-MengTo-Skills-2026-12-23.md) | 设计师验证过的页面与场景技法 | 挑单个 SKILL.md 喂 Codex | 按项目挑 1–3 个，勿整库装 |
| [给智能体的设计灵感库：UI Library](../01-界面设计/灵感库/给智能体的设计灵感库-UI-Library-2026-12-23.md) | 真实网站设计参照带实测数据，Agent 可搜可用。 | 人浏览或 Agent 连 MCP 找参照实现 | MCP 要 Pro（$90/年或 $199 终身）；临摹语言勿整站照搬 |
| [10 组呼吸感柔雾渐变：Air Bloom](../01-界面设计/灵感库/10组呼吸感柔雾渐变-Air-Bloom-2026-12-24.md) | 呼吸感氛围背景的现成色组。 | 按气质挑组复制色值，radial-gradient 加 blur | 深色模式需压暗验证 |
| [华夏传统纹样拓印合集：七象](../01-界面设计/灵感库/华夏传统纹样拓印合集-七象-2026-12-25.md) | 传统纹样分类框架与拓印风格参照。 | 按七象定位纹样，回原帖看图 | 商用须作者授权，勿直接描摹 |
| [瑞兽彩拓纹样：觀囍](../01-界面设计/灵感库/瑞兽彩拓纹样-觀囍-2026-12-25.md) | 瑞兽动物图腾彩拓参照，原图已存档。 | 按类目挑原图 | 商用须作者授权 |

## 品牌视觉与作品集

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [品牌设计上下文参考库：brands-design-md](../01-界面设计/灵感库/品牌设计上下文参考库-brands-design-md-2026-08-03.md) | 把品牌视觉转译成 DESIGN.md、配色和 design tokens。 | 套用方法；视觉参考 | 品牌资产许可另查 |
| [极简设计工程个人作品集：jakub.kr](../01-界面设计/灵感库/极简设计工程个人作品集-jakub-kr-2026-08-03.md) | 极简单栏作品集案例：身份、项目、写作与联系入口。 | 视觉参考 | 不适合复杂后台 |
| [物理感互动 React 组件库：FeralUI](../01-界面设计/组件/物理感互动React组件库-FeralUI-2026-07-18.md) | 拉绳、翻册、揉纸、镭射等局部物理隐喻。 | 视觉参考；复制代码（确认源码后） | 验证码演示非安全证明 |
| [免费动画组件库：Originkit](../04-工具网站/在线工具/免费动画组件库-Originkit-2026-07-06.md) | 文字、图库、粒子与鼠标效果，偏视觉原型。 | 视觉参考；复制代码（确认入口后） | Framer/MCP 接入待确认 |
| [免费设计库：Uiverse UI Kits](../04-工具网站/在线工具/免费设计库-Uiverse-UI-Kits-2026-07-02.md) | 整套 UI kit 风格比较，确定配色和组件气质。 | 视觉参考 | 各 kit 代码与许可另查 |
| [零依赖着色器效果库：Paper Shaders](../04-工具网站/在线工具/零依赖着色器效果库-Paper-Shaders-2026-07-03.md) | 图像滤镜、Logo 与背景 shader；React 或 GLSL。 | 安装依赖；视觉参考 | GPU 与移动端性能 |
| [开源字体 npm 自托管：Fontsource](../01-界面设计/字体与排版/开源字体npm自托管-Fontsource-2026-10-07.md) | 2100+ 开源字体走 npm 自托管，告别 Google Fonts 外链。 | 安装依赖 | MIT；单字体许可另查 |
| [流式响应排版计算器：Utopia](../01-界面设计/字体与排版/流式响应排版计算器-Utopia-2026-10-07.md) | 字号/间距随视口平滑缩放，生成 CSS clamp。 | 使用工具；套用方法 | 在线计算器 |
| [像素风终端等宽字体：Departure Mono](../01-界面设计/字体与排版/像素风终端等宽字体-Departure-Mono-2026-10-07.md) | 像素风等宽字体，lo-fi 技术味，OFL 开源。 | 下载字体文件 | OFL |
| [Ye 使用过的字体：Yeezy 标志体、Gosha 黑体、Vultures 与 Ye 专辑手写体](01-界面设计/字体与排版/Ye使用过的字体-Yeezy标志体-Gosha黑体-Vultures与Ye专辑手写体-2026-12-14.md) | 做 Ye/Yeezy 风格视觉找字体；按时期（标志/Gosha/Vultures/Ye 专辑）选。 | 标志体 @import mcansh CSS；黑体 DaFont 下载；手写体 Yenerator 生成 | 基本不可商用，只宜个人/粉丝/参考 |
| [开源等宽字体：Paper Mono](../01-界面设计/字体与排版/开源等宽字体-Paper-Mono-2026-10-09.md) | paper.design 出品的开源等宽字体，OFL，v1.0。 | 下载字体文件 | OFL |
| [字体排版笔记：Cuvii](../01-界面设计/字体与排版/字体排版笔记-Cuvii-2026-12-26.md) | 排版方法论与数值校准。 | 按规则表定字号行高字距 | 需字体文件时改查字体卡 |

## 基础组件与图标

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [多风格开源 SVG 图标库：Keyline Icons](../01-界面设计/组件/多风格开源SVG图标库-Keyline-Icons-2026-09-21.md) | 需要多种样式／角处理，或让 AI 查询真实图标名；已有 Tabler 够用则沿用。 | 复制 SVG／组件；安装依赖；CLI／MCP 查询 | 核对版本与样式导出；MCP 未安装；纯 SVG 可无 React |
| [开源 SVG 图标库：Tabler Icons](../01-界面设计/组件/开源SVG图标库-Tablericons-2026-07-16.md) | 统一 SVG 图标语义和线宽；已有 Tabler 映射优先沿用，多风格与 AI 查询需求可比较 Keyline。 | 使用图标资产；安装依赖（按目标框架选包） | 优先兼容已有图标体系 |
| [会动的开源图标库：Kubai Icons](01-界面设计/组件/会动的开源图标库-Kubai-Icons-2026-12-06.md) | 界面图标要悬停动效，或缺的图标想让 Agent 按统一风格现画。 | npm i kubai-icons-react；或装 Skill 后一句话提需求 | 静态轻量需求用 Tabler；16px 下分层图标细节会丢 |
| [App 图标灵感馆：Icon Museum](01-界面设计/灵感库/App图标灵感馆-Icon-Museum-2026-12-13.md) | 设计 App 图标/logo 前找参考；按分类/颜色看同类好图标通行解法。 | 打开 icon.museum 按分类/颜色筛选，单枚看色板与出处 | 馆内是真实 App 图标，只作参考不可挪用；全 iOS 无 macOS |
| [现代 React 组件库：HeroUI](../01-界面设计/组件/现代React组件库-HeroUI-2026-07-23.md) | 基础表单、弹窗、表格和日期控件，可作 UI 基座。 | 安装依赖 | v2/v3 与目标包需区分 |
| [现代 UI 组件区块库：Bag UI](../01-界面设计/组件/现代UI组件区块库-BagUI-2026-07-16.md) | hero、navbar、pricing 等 shadcn 页面区块源码。 | 复制源码；视觉参考 | free/pro；命令先复核 |
| [旅行主题图标库：Nyatabi Icons](../01-界面设计/组件/旅行主题图标库-Nyatabi-Icons-2026-10-09.md) | 110 个日式圆润线条旅行主题图标；SVG 复制；iOS asset 导出。 | 复制 SVG／导出 asset | 许可未明确，商用前核实 |
| [终端 UI 组件库：termcn](../01-界面设计/组件/终端UI组件库-termcn-2026-10-09.md) | Ink + OpenTUI 的 React 终端 UI 组件（Table/图表/spinner），20+ 主题。 | 安装依赖（shadcn registry） | 终端/CLI 项目专用 |
| [富文本编辑器组件：editorcn](../01-界面设计/组件/富文本编辑器组件-editorcn-2026-10-09.md) | Tiptap 底座：工具栏编辑器 + Notion 风块编辑器（slash 命令/bubble menu）+ 扩展 + 静态渲染。 | 安装依赖（shadcn registry） | xiegao2.0 编辑器候选 |
| [PDF 组件库：pdfcn](../01-界面设计/组件/PDF组件库-pdfcn-2026-10-09.md) | Takumi + Forme 的 React PDF 组件/区块/主题；家族最火 2896★。 | 安装依赖（shadcn registry） | 报表/发票/导出 PDF |
| [OG 图组件库：ogimagecn](../01-界面设计/组件/OG图组件库-ogimagecn-2026-10-09.md) | Satori 底座的 OG 分享图组件，next/og 渲染。 | 安装依赖（shadcn registry） | 社交分享封面批量生成 |
| [MDX 图文组件：mdxcn](../01-界面设计/组件/MDX图文组件-mdxcn-2026-10-09.md) | callout/时间线/表格/文字图表；MDX 写标签、README 粘代码块；agent skill。 | 安装依赖；给 agent 配 skill | Agent 写文档标配 |
| [邮件组件库：emailcn](../01-界面设计/组件/邮件组件库-emailcn-2026-10-09.md) | React Email / MJML React / JSX Email 的邮件组件、区块、主题。 | 安装依赖（shadcn registry） | 通知/营销邮件模板 |
| [视频组件库：framecn](../01-界面设计/组件/视频组件库-framecn-2026-10-09.md) | Editframe 底座的视频组件与 UI 原语（state atoms/transition hooks）。 | 安装依赖（shadcn registry） | 与 live-panel 生成分工 |
| [MCP 应用 UI 组件：mcpcn](../01-界面设计/组件/MCP应用UI组件-mcpcn-2026-10-09.md) | Base UI 底座的 ChatGPT/Claude 风格聊天应用组件；53★ 早期。 | 安装依赖（shadcn registry） | 用前确认维护状态 |
| [流体功能主义组件库：Fluid Functionalism](../01-界面设计/动效/流体功能主义组件库-Fluid-Functionalism-2026-10-09.md) | 「动效是信息」：28 组件，三档 spring + fluid hover；Agent Skill 可审计动效。 | 安装依赖；给 agent 配 skill | xiegao2.0/看板动效规范 |
| [排版规则：Fluid Functionalism Typography](../01-界面设计/字体与排版/排版规则-Fluid-Functionalism-Typography-2026-10-09.md) | 5 字阶/3 字重/2 文字色/1 字体 + 5 条 no-gos；Copy prompt。 | 套用方法；验收清单 | 和 Apple 篇搭配用 |
| [可爱风 React 组件库：Animal Island UI](../01-界面设计/组件/可爱风React组件库-Animal-Island-UI-2026-10-09.md) | 中文 Kawaii 风 React 组件（TS + Vite）；4945★；库里第一套可爱风。 | 安装依赖 | 治愈系/可爱风项目专用 |
| [配色对比度检测工具：Colorable](../04-工具网站/在线工具/配色对比度检测工具-Colorable-2026-07-07.md) | 检查前景背景色对比度，校验文字与按钮可读性。 | 使用工具；套用检查方法 | 不是完整无障碍测试 |
| [中国传统色：色谱墙与配色板](../04-工具网站/在线工具/中国传统色-色谱墙与配色板-2026-12-04.md) | 526 个中国传统色：按色系筛、点块复制 HEX；16 组五色配色板带角色分工与书目出处。 | 直接取色；整组搬五色分工 | 需自行验对比度；整库再发布许可未声明 |

## 代理规则与开发工作流

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [AI 专业角色 Agent 库：Agency Agents](../03-Codex能力/Agents规则/AI专业角色Agent库-Agency-Agents-2026-07-16.md) | 专业角色的职责、交付物、评审与交接模板。 | 套用方法；读取角色模板 | 不等于已安装 Agent |
| [AI Agent 脚手架：agentcn](../04-工具网站/开源项目/AI-agent脚手架-agentcn-2026-10-09.md) | 可安装 AI agent 的开源脚手架：CLI + registry + 可编辑源码进仓库，TS + Vercel AI SDK。 | 安装依赖；复制源码思路 | xiegao2.0 结构参考 |
| [AI 设计选型方法论：Design with AI（AmirMušić）](../03-Codex能力/Skills/AI设计选型方法论-Design-with-AI-2026-10-09.md) | OpenArt Arena 按创意任务盲测排名选模型；DESIGN_SKILL.md：规范型 skill 指挥多模型。 | 查榜选型；套用 skill 模式 | 榜单随模型迭代更新 |
| [AI 设计评审 Skill：Amir Design Judgment](../03-Codex能力/Skills/AI设计评审Skill-Amir-Design-Judgment-2026-10-09.md) | 设计师评审眼光的 SKILL.md：细节→感知→契合度→决策→动作；评审/选优/指导改稿。 | 安装 skill；套用评审链路 | v0.1，需 vision 助手 |
| [概念品牌手册：Luka brandbook](../01-界面设计/灵感库/概念品牌手册-Luka-brandbook-2026-10-09.md) | 虚构咖啡品牌全套手册 + luka-brand.json（agent 可读品牌包）+ 生图保真流程。 | 结构参考；brand JSON 模板 | CC BY 4.0 署名 |
| [个人网站设计：宙と木 Koimsurai](../01-界面设计/灵感库/个人网站设计-Koimsurai宙と木-2026-10-27.md) | 黑纸白墨 + 单点琥珀信号的设计系统（作者 colophon 自述）；About 页地层下潜叙事。 | 设计规则参考；个人站 | React SPA，抓取受限 |
| [文档解析开源模型：Unlimited-OCR（百度）](../04-工具网站/开源项目/文档解析开源模型-Unlimited-OCR-2026-10-12.md) | one-shot 长视野文档解析：图片/多页 PDF 转带版式标记的结构化文本；3B、MIT。 | 部署调用；PDF/截图转文本 | 需 GPU 部署 |
| [Cartoon Network 制作资产泄露事件（X 爆帖）](../01-界面设计/灵感库/Cartoon-Network制作资产泄露事件-2026-10-12.md) | 据称泄露的 CN 动画制作资产（FLA/PSD/字体），约30部作品；职业动画源文件结构参考。 | 视觉参考；分层学习 | 泄露来源不明，仅摘要 |
| [飞天小女警官方画风素材总表（Powerpuff Girls Core Style Guide）](../01-界面设计/灵感库/飞天小女警官方画风素材总表-2026-10-12.md) | PPG 三主角官方画风素材总表：头部特写+全身姿势三行排列；Q 版比例/表情参考。 | 视觉参考；AI 生图风格锚点 | 疑似泄露流出，仅学习 |
| [Agent 动态图表 Skill：SeeCode](../03-Codex能力/Skills/Agent动态图表Skill-SeeCode-2026-10-12.md) | 一句话生成可交互动画图表（45 种），导出 SVG/PNG/GIF/MP4；MIT、零依赖。 | 安装 skill；架构/流程/时序图 | v0.6.1，未实测 |
| [假产品界面演示 Skill：Stageshow](../03-Codex能力/Skills/假产品界面演示Skill-Stageshow-2026-11-02.md) | 给 agent 做营销演示假界面的 skill：gold 范例对标、文字预算、构图规矩、拍片式自检；产出静图/光标动画/bento。 | 安装 skill；套用评审清单 | 只做演示画面、不能冒充真实功能；未实测 |
| [可交互 UI 组件库与 Agent Skill：Lucian UX/UI Prompt](../03-Codex能力/Skills/UI组件库与Agent-Skill-Lucian-UXUI-Prompt-2026-10-13.md) | 200 个真实能跑的 UI 界面 + 严格移植指令 prompt；skill 让 agent 自行搜索取元素移植，双主题 token 对接。 | 安装 skill / 复制 prompt；页面构件 | 2026-10 刚发布，未实测 |
| [飞天小女警官方美术风格指南泄露（Style Guide thread）](../01-界面设计/灵感库/飞天小女警官方美术风格指南泄露-2026-10-12.md) | 华纳官方 PPG 风格指南全本：品牌保证/角色美术/季节变体/背景设定的目录结构；品牌手册框架参考。 | 结构参考；角色设定 | 泄露来源不明，仅学习 |
| [CN 泄露链接清单的 archive.org 存档](../01-界面设计/灵感库/CN泄露链接清单的archive-org存档-2026-10-12.md) | 泄露当天转存 archive.org 的链接清单冻结快照；比 Google 文档版多几个链接。 | 链接备份；事件存档 | 匿名上传，仅摘要 |
| [Agent Skill 全生命周期工程化框架：YAO Meta Skill](../03-Codex能力/Skills/Agent-Skill全生命周期工程化框架-YAO-Meta-Skill-2026-08-05.md) | 将重复流程封装为可评估、发布与维护的 Skill。 | 读取 Skill；套用方法 | 一次性任务无需重治理 |
| [微信小程序全生命周期 AI 开发 Skill：wechat-miniprogram-builder](../03-Codex能力/Skills/微信小程序全生命周期AI开发Skill-wechat-miniprogram-builder-2026-08-03.md) | 微信小程序按选题、开发、审核和推广阶段取资料。 | 读取 Skill；套用方法 | 平台规则执行时复核 |
| [网站复刻真源码优先方法论：web-clone](../03-Codex能力/Skills/网站复刻真源码优先方法论-web-clone-2026-07-09.md) | 网站复刻前做证据分级、侦察与路线判断。 | 读取 Skill；套用方法 | 不是现成项目工程 |
| [设计工程 AI 技能库：emilkowalski Skills](../03-Codex能力/Skills/设计工程AI技能库-emilkowalski-Skills-2026-07-02.md) | 按目标挑 UI 原型、动效审查、改进或组件选型 Skill。 | 读取 Skill；套用评审方法 | 不能整包盲目调用 |
| [AI 协作执行心得：Vibe 开发 5 条](../03-Codex能力/工作流/AI协作执行心得-Vibe开发-2026-07-03.md) | 组件化、独立调试和验收闭环的 AI 开发经验。 | 套用方法 | 方法，非自动修复工具 |
| [AI 网站反向重建模板：ai-website-cloner](../03-Codex能力/工作流/AI网站反向重建模板-ai-website-cloner-2026-07-09.md) | 把目标站重建成 Next.js 的项目骨架和验证流程。 | 使用项目模板；套用方法 | 现有栈迁移成本 |
| [FDE 实战案例：多模态数据清洗八步链路](../03-Codex能力/工作流/FDE数据清洗实战案例-2026-10-29.md) | 多模态社媒数据清洗八步链路：原文只增不改、A–E 证据分级、四种输出状态、回归样本集。 | pipeline 设计对照；核验分级 | 单项目复盘，无公开代码 |
| [Vibe Coding 工具目录：VibeIndex](../04-工具网站/在线工具/Vibe-Coding工具目录-VibeIndex-2026-08-22.md) | 发现 AI IDE、Agent、测试、MCP 等外部工具候选。 | 查询入口 | 目录不等于已验证工具 |

## 汇报图表与复盘

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [Kimi Slides 兼容 PPT 生成 Skill：open-kimi-ppt](../03-Codex能力/Skills/Kimi-Slides兼容PPT生成Skill-open-kimi-ppt-2026-08-06.md) | 完整 PPTD 项目、本地编辑器与 PPTX 交付。 | 读取 Skill；使用本地生成器 | 执行环境与导出需试样 |
| [单色数据可视化 Skill：Lieflat Charts](../03-Codex能力/Skills/单色数据可视化Skill-Lieflat-Charts-2026-07-23.md) | 从 catalog 选型，生成单色叙事或快读 HTML 图表。 | 读取 Skill；套用模板 | 历史非商业许可 |
| [可编辑演示文稿生成 Skill：DashiAI PPT](../03-Codex能力/Skills/可编辑演示文稿生成Skill-DashiAI-PPT-2026-07-08.md) | 主题化可编辑 HTML 演示，再导出 PDF/PPTX。 | 读取 Skill；使用本地生成器 | 核实生成器与导出 |
| [纤体瓶复盘指导：校正原文稿](../11-可复用模板/纤体瓶复盘指导-校正原文稿-2026-09-01.md) | 复盘指导对话原文，核对结论与研究表达。 | 原始资料分析 | 音频在库外，正文可读 |
| [项目复盘方法：从流水账到可验证判断](../11-可复用模板/项目复盘方法-从流水账到可验证判断-2026-09-01.md) | 按现场/异步场景组织策略、结果、证据与改进动作。 | 套用方法；套用模板 | 必须填真实项目数据 |

## 写作与人格

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [人格思维风格蒸馏 Skill：soul.skill](../03-Codex能力/Skills/人格思维风格蒸馏Skill-Soul-Skill-2026-07-23.md) | persona、quotes、knowledge 与 sources 人格资料层。 | 读取 Skill；套用方法 | 不提供语音合成 |
| [写作风格蒸馏 Skill：Writing DNA](../03-Codex能力/Skills/写作风格蒸馏Skill-Writing-DNA-2026-07-23.md) | 从多篇文章蒸馏语言、结构与写作规则。 | 读取 Skill；套用方法 | 需代表性语料 |
| [雪踏乌云 AI Agent Skills 集合：rnskill](../03-Codex能力/Skills/雪踏乌云AI-Agent-Skills集合-rnskill-2026-07-07.md) | rn-renhua 精修文本；其他子 Skill 处理视频动效与质检。 | 读取 Skill；套用方法 | 历史 CC BY-NC |

## 域名与站点运维

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [域名命名与可用性查询 Skill：letsfinddomain](../03-Codex能力/Skills/域名命名与可用性查询Skill-letsfinddomain-2026-07-27.md) | 域名命名、批量可用性和注册/续费价格查询。 | 读取 Skill；查询服务 | 只读；结果需实时查 |
| [Cloudflare 仪表盘管理入口](../04-工具网站/服务平台/Cloudflare仪表盘管理入口-2026-07-08.md) | 回到个人 Cloudflare 账号的域名和站点管理入口。 | 查询入口 | 需登录；非公开资料 |
| [VOXI 英国卡保号教程汇总：注册、携号转网、WiFi Calling 与 180 天保号](../09-研究资料/VOXI英国卡保号教程汇总-2026-10-24.md) | 英国号码转入与长期保号的操作手册：注册、PAC 转入、国内无信号/登录 OTP 排障、WiFi Calling、充值填法与 180 天保号节奏；与域名、海外账号同属个人数字资产运维。 | 套用方法；查询入口 | 社区经验帖非官方文档，规则以 Vodafone 官方为准；帖内链接时效待核实 |

## 视频素材与演示

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [AI 提示词视频编辑器：ChatCut](../04-工具网站/在线工具/AI提示词视频编辑器-ChatCut-2026-07-12.md) | 提示词剪辑、字幕与生成的在线视频服务。 | 使用服务；产品流程参考 | 账号、费用与插件待核实 |
| [开源演示视频录屏编辑器：Recordly](../04-工具网站/开源项目/开源演示视频录屏编辑器-Recordly-2026-07-09.md) | 真实软件录屏、自动缩放、鼠标美化和演示编辑。 | 使用桌面应用；架构参考 | 平台权限与导出需试录 |
| [终端视频下载工具：Yoinks](../04-工具网站/开源项目/终端视频下载工具-Yoinks-2026-07-18.md) | 从视频链接获取本地媒体，作为剪辑输入。 | 安装 CLI；使用下载工具 | yt-dlp/ffmpeg 与站点变化 |
| [终端风动态架构图生成器：live-panel-skill](../04-工具网站/开源项目/终端风动态架构图生成器-live-panel-skill-2026-10-05.md) | 一个 JSON 配置生成终端风动态架构图 / 浅色信息图视频（mp4）或实时网页；附带 Claude Code Skill 固定工作流。 | 读取 Skill；运行脚本；视觉参考 | 需 Python 3.8+ 标准库、Chrome/Chromium、ffmpeg；复刻示例发布须署名原作者 |
| [开源动作工作室工具链：22 个库拼出代码化视频管线](../04-工具网站/开源项目/开源动作工作室工具链-22个库拼视频管线-2026-11-02.md) | 以 Remotion 为主干的整套代码化视频生产栈（动画/3D/物理/声音/后期五层），供 AI 编排批量生成成片。 | 安装依赖；套用管线 | Remotion 非 OSI 许可（营利组织 >3 人需付费）；物理层集成成本高；整栈未实测 |
| [开源 Loom 替代：Cap 录屏与分享](04-工具网站/开源项目/开源Loom替代-Cap录屏与分享-2026-12-15.md) | 录产品演示/教程/异步汇报并分享；找 Loom 替代或自托管录屏时。 | 下桌面端选 Instant/Studio 模式；或 Docker 自托管接自有 S3 | AGPLv3；免费层 25 链接/月，商用 $58 终身 |

## 服务端与数据基础设施

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [AI API 中转站监控与网关系统：TokHub](../04-工具网站/开源项目/AI-API中转站监控与网关系统-TokHub-2026-07-07.md) | 模型 API 网关、上游健康监控、配额审计。 | 使用项目源码；架构参考 | 非 SaaS 应用连接器 |
| [AI Agent 开源连接器网关：OpenConnector](../04-工具网站/开源项目/AI-Agent开源连接器网关-OpenConnector-2026-07-12.md) | 将第三方应用动作通过 MCP/SDK/OpenAPI 暴露给 Agent。 | 使用项目源码；架构参考 | 账号授权与 provider |
| [GEO 开源工作台：GEORank](../04-工具网站/开源项目/GEO开源工作台-GEORank-2026-07-18.md) | AI 搜索可见性诊断与内容规划工作台。 | 使用项目源码；套用方法 | 不保证排名或引用 |
| [SEO 学习地图：九大板块查漏清单](../09-研究资料/SEO学习地图-九大板块查漏清单-2026-11-03.md) | SEO 九大板块全景查漏清单：关键词/页面/内容/技术/外链/AI SEO/国际化/数据/工具，自有站点体检先用它定缺口。 | 套用清单 | 只有条目名、无做法与优先级；非官方文档 |
| [多平台自媒体数据采集工具：MediaCrawler](../04-工具网站/开源项目/多平台自媒体数据采集工具-MediaCrawler-2026-07-27.md) | 内容评论采集适配层、登录态与 WebUI 的研究样本。 | 架构参考；研究源码 | 历史非商业学习许可 |
| [开源产品分析平台：Openpanel](../04-工具网站/开源项目/开源产品分析平台-Openpanel-2026-08-22.md) | 产品事件、漏斗、留存与回放的分析平台。 | 使用服务；使用项目源码 | 历史 AGPL；需数据方案 |
| [浏览器与 Node 流式 Torrent 客户端：WebTorrent](../04-工具网站/开源项目/浏览器与Node流式Torrent客户端-WebTorrent-2026-07-08.md) | 浏览器/Node 的 Torrent 流式读取与 P2P 分发。 | 安装依赖；架构参考 | WebRTC peer 边界 |
| [X Premium礼品兑换平台：x_gift_bot](../04-工具网站/开源项目/X Premium礼品兑换平台-x_gift_bot-2026-10-04.md) | 虚拟商品兑换码分销 SaaS：兑换码生成→自助兑换→自动付款→管理后台；支付安全（AES-256-GCM、多卡轮换防拒付、幂等）。 | 复制源码；架构参考 | 需真实 X Cookie、银行卡、Stripe；仅读文档未审计 |
| [任何网站转RSS订阅源：RSSHub](../04-工具网站/开源项目/任何网站转RSS订阅源-RSSHub-2026-10-06.md) | 任何网站转标准 RSS 订阅源；全球 5000+ 实例，Docker 自部署。 | 使用服务；自部署；架构参考 | 公共实例限流仅供测试，生产用须自部署；AGPL-3.0 |
| [iOS 自定义推送工具：Bark](../04-工具网站/开源项目/iOS自定义推送工具-Bark-2026-10-06.md) | 请求一个 URL 即向 iPhone 发 APNs 推送；支持自建服务端与加密推送。 | 使用服务；自部署 | 需安装 Bark App；MIT |
| [那些「酷，但用不着」的 self-hosted 应用](../09-研究资料/自部署应用取舍经验-self-hosted-2026-10-06.md) | 22 个自部署应用的部署体验与"值不值得"判断；取舍标准：是否必须依赖服务器。 | 套用方法；查询入口 | 基于作者个人环境的判断 |

## 应用开发与发布

| 素材 | 用途与差异 | 复用方式 | 关键前提 |
| --- | --- | --- | --- |
| [App Store Connect 自动化 CLI：asc](../04-工具网站/开源项目/App-Store-Connect自动化CLI-asc-2026-07-18.md) | App Store Connect、TestFlight、元数据与发布自动化。 | 安装 CLI；读取相关 Skill | 账号权限；非编译器 |
| [原生桌面应用开发工具包：Native SDK](../04-工具网站/开源项目/原生桌面应用开发工具包-Native-SDK-2026-07-18.md) | TypeScript/Zig 原生桌面与 Agent 自动化接口参考。 | 使用 SDK；架构参考 | 目标平台成熟度需验证 |
| [实时语音人格音色克隆项目：Talk to 峰哥](../04-工具网站/开源项目/实时语音人格音色克隆项目-Talk-to-Fengge-2026-07-18.md) | LiveKit + STT/LLM/TTS 的实时语音链路参考。 | 架构参考；使用项目源码 | 服务凭据与授权材料 |
