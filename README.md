# 代码动画 / AI 解说视频 · 成熟工作流全网调研

**调研日期：2026-12-30 ｜ 版本 v1**

起因：看到 B 站 UP 主粉猫FAster 的 37 分半 4K 解说片《2026年AI就已经觉醒了? 如果AI失控会有多恐怖?》——米白底等轴测微缩世界、成排的玻璃房与小隔间、深色终端卡片、仿网页界面、底部胶囊字幕，作者说初衷是试探 **Gemini 4 Neon** 的动画能力能到哪一步。由此去查：让编程 agent 做这类片子，网上已经有哪些成熟工作流？

本仓库是一份中文调研汇编：把 GitHub 上能跑的 Agent Skills、代码动画框架、第三方实测榜单和中文实操教程梳理了一遍，按「与这条片子的贴近程度」分层整理。每个方案给出仓库、Star、许可、安装命令、实际步骤与局限，能直接照着做。

> **证据口径**　**[原文]**＝读过 README 或 SKILL.md 原文；**[实测]**＝第三方做过端到端实跑（非本仓库复现）；**[目录]**＝只在第三方目录里被收录，未读原文；**[推断]**＝综合判断。
> Star 与更新日期为 2026-12-30 经 GitHub API 核实，会随时间变化。第三方榜单的结果只代表其测试条件。本报告只谈制作与技术。

## 目录

- [0. 结论先行](#s0)
- [1. 第一梯队：最贴近「长解说 + 等轴测世界 + 终端卡片 + 配音卡点」的工作流](#s1)
- [2. 第二梯队：纯代码画风库与风格复刻技能](#s2)
- [3. 生图 / 2.5D / 逆向复刻](#s3)
- [4. 第三方端到端横评：16 个技能同一命题实跑](#s4)
- [5. 中文实操教程里的具体做法](#s5)
- [6. 把成熟工作流拼成「粉猫同款」：综合推断](#s6)
- [7. 待核实 / 局限](#s7)
- [8. 一手来源与延伸阅读](#s8)

---


<a id="s0"></a>

## 0. 结论先行

1. **网上确实有成熟工作流，而且已经卷成了一条完整产业链**：第三方目录 `zhuyansen/awesome-claude-video-skills` 收录 782 个仓库，分 12 类，其中「解说/知识视频」132 个、「动效」49 个、「框架/工具包」142 个，并挑了 16 个做过同一命题的端到端实跑。
2. **和粉猫那条片子最贴的是这一条**：`iart-ai/explainer-video-skills`（含 `explainer-video`、`isometric-animation`、`diagram-animation`、`whiteboard-animation`）＋ `iart-ai/motion-skills`（56+ 技能、19 包）。它把「脚本→分镜→代码搭场景→旁白字幕同步→剪辑→打磨」和「等轴测 2.5D」都写成了现成技能。粉猫自己说挑战的是 **Gemini 4 Neon**——iArt 正是把 Neon 的「生图＋旁白＋写代码画图表并按人声卡点」做成产品的平台，iArt 官方文章里有 2026-12-04 的三个实跑样例。
3. **三条路线都已成熟，可组合**：
   - **代码动画引擎 + 编程智能体**：Remotion 官方 Skills（10.6k★）、HyperFrames（116k★，HTML→MP4）、OpenMontage（91.9k★，全流程制片系统）、explainroo（第三方实测 15 秒片最快，2.0 分钟）。
   - **纯代码画风库**：doorlessai/explainer-video（133 种 Three.js/WebGL/Canvas 模板，含等轴测剖切、工程爆炸图）、dashi-animationstyle（中文知识口播 7 种画风）、vibe-knowledge-film（夜曲/寓言两套 Canvas 引擎）、claude-animation-skills（16 个风格技能）、86-styles-in-motion（86 种风格）。
   - **生图/2.5D 混合 + 逆向拆片**：Gemini 4 Neon 原生（iArt 平台）、banana3-25d-parallax（一张平图拆 3–6 层做 60fps 视差）、GPT-code-video-skills（逐帧取证＋提示词反推＋纯代码复刻）、HyperFrames `/reverse-any-video`。
4. **没有找到粉猫本人发布的拉片教学**；他的做法只能从成片和公开资料反推。下面第 6 节是我把几条成熟工作流拼成的「粉猫同款」生产流水线，标明为推断。

---

<a id="s1"></a>

## 1. 第一梯队：最贴近「长解说 + 等轴测世界 + 终端卡片 + 配音卡点」的工作流

### 1.1 iArt Explainer Video Skills —— 和粉猫片子重合度最高 [原文]

- 仓库：`iart-ai/explainer-video-skills` ｜ 318★ ｜ MIT ｜ 创建 2026-06-22，最近推送 2026-12-08
- 母仓库：`iart-ai/motion-skills` ｜ 3,917★ ｜ MIT ｜ 10 个核心技能一行装，全系 56+ 技能 / 19 包
- 安装：
  ```bash
  npx skills add iart-ai/explainer-video-skills
  # 或 Claude Code 插件市场
  /plugin marketplace add iart-ai/explainer-video-skills
  /plugin install explainer-video-skills
  # 母仓库
  npx skills add iart-ai/motion-skills
  npx iart-motion        # 本地工作室：实时预览、版本、点击批注
  ```
- 适用 agent：Claude Code、Codex、Cursor 等 40+；平台端可选 Claude、GPT、Gemini 4 Neon/Argon、DeepSeek、MiniMax、GLM 等。

**包含 6 个技能**

| 技能 | 干什么 |
|---|---|
| `explainer-video` | 一句话/一条信息 → 30–90 秒有节奏、带旁白的解说：脚本→分镜→搭场景→旁白字幕同步→剪辑→打磨 |
| `isometric-animation` | 等轴测/2.5D：叠层、挤出块、爆炸图、等轴网格、错峰揭示、镜头缓漂 |
| `diagram-animation` | 图表/架构图逐步揭示：节点与连线渐进出现、连接线流动、柱状生长、数字滚动 |
| `whiteboard-animation` | 白板手绘：一笔一笔画出插画和手写字，跟旁白走 |
| `repo-launch-video` | 读代码仓库出 15–30 秒发布片，屏幕上每个事实可追溯到文件 |
| `wrapped-video` | 一套模板 × 一张数据表 → 批量生成年度总结类竖屏视频 |

**`explainer-video` 原文里的硬规则（可直接拿来用）**

- 先定叙事再动画面：一句话核心思想；**脚本优先**，旁白是脊椎，画面服务正在念的那句；先写词定时长再画，改一句词比改一个场景便宜。
- 故事弧：Problem（~20%）→ Solution（~15%）→ How（~45%，机制 1–3 步）→ Payoff/CTA（~20%）。
- 只用一个比喻贯穿全片；比喻需要额外解释就是错的。
- 旁白语速：~2.3 词/秒（≈140 wpm）；技术/数字密集句放慢到 ~2.0；`场景秒数 = 词数 / 语速 + 0.4` 秒呼吸；无旁白的纯视觉节拍 ≥1.0 秒。
- 反「AI 味」：不要默认深蓝黑底＋蓝紫霓虹光晕；底色和强调色从题材本身取；主体占画面约 80% 宽、60–70% 高；不要角标步骤号、进度条；每个节拍屏幕上只留约 6 个词；**全片一个舞台**，同一物件贯穿，镜头推进它内部而不是每一步换版式；动作要跨切点延续，不是淡入淡出新版式。
- 工程写法：一切是帧的函数 `useCurrentFrame()`，不用 CSS transition / 定时器 / `requestAnimationFrame`；把所有关键时刻写进一张 `EVENTS`（帧号）表，所有位移、时钟、音效都由它驱动，重定时只改一处。
- 字幕：≤2 行、每行 ≤42 字符、每条 ≥1.0 秒；与场景切点共用同一份时间数组，永不漂移。
- 交付前清单：单一主旨；旁白定时；分镜把每句旁白映射到一个视觉意图；字幕可读；字体/色彩/缓动全片一致；有明确收尾。

**`isometric-animation` 原文要点（正好对应粉猫的等轴测微缩世界）**

- 两种投影二选一、不混用：真等轴测（三轴 120°，地面两轴与水平 ±30°）或 2:1 像素等轴（约 26.57°）。
- DOM/CSS 最快真等轴平面：`.iso-plane { transform: rotateX(60deg) rotateZ(45deg); }`，父级 `transform-style: preserve-3d`，**关掉 perspective**（平行投影，远处不能变小）。
- 代码放格子：`screenX = (col - row) * TILE/2`；`screenY = (col + row) * TILE/4`。
- 挤出块 = 顶面＋左面＋右面，按固定光向着色：**顶最亮、左中、右最暗**——这是等轴测可信度的第一技巧。
- 叠层/爆炸图：每层同一平面沿 Z 抬升 `translateZ(var(--z))`；用一个共享 `--gap` 统一开合；逐层揭示用 `back.out(1.4)`、错峰 0.12 秒；爆炸/合拢 `power3.inOut` 0.7–1 秒；塔楼自下而上 `back.out(1.5)` 错峰 0.15 秒。
- 镜头缓漂必须小：`rotateZ`/位移几度/几像素、`sine.inOut`、6–12 秒循环；大幅运动会暴露是平面。
- 铁律：抬升用 Z 轴，**绝不用缩放伪造高度**；光向全片固定；按物理位置错峰而不是 DOM 顺序。
- 需要真实遮挡、阴影、3D 旋转时才上 Three.js `OrthographicCamera`（等距机位 `cam.position.set(10,10,10)`）；`PerspectiveCamera` 不是等轴测。
- 工具选择：少量块且块面上要清晰 DOM 文字 → CSS 3D；大量小块/网格/信息图 → 内联 SVG 多边形；真遮挡/阴影 → Three.js 正交相机。

**局限**：技能原文定位是 30–90 秒解说；要做 37 分钟长片，得自己按章节拆成很多段、维护统一风格系统。

### 1.2 Gemini 4 Neon 原生动画（iArt 平台实测记录）[原文·平台方自测]

- 来源：iArt 官方博客《Gemini 4 Animation: 11 Examples & Prompts》，测试日 2026-12-04。
- Neon 定位：Gemini 4 系列中档编码/智能体模型，2026-11-18 发布，100 万 token 上下文，主打长时程、多工具调用的软件工程。**不是文生视频模型**；官方演示是写 WebGL2 滑雪模拟器、Blender MCP 场景等。在 iArt 里 Gemini 4（Neon/Argon）负责写动画代码，iArt 负责预览、编辑、MP4 渲染。

**实测流程（三个 Neon 样例共同走法）**

1. iArt motion 工作区选 Gemini 4 Neon（2026-11-30 起默认），16:9。
2. 保持旁白开启（提示词链接默认 Brian 音色）。
3. 粘贴一份完整 brief：事实、语气、格式、时长——像跟同事描述视频，**不写分镜**。
4. Neon 先出一份计划（planning turn）；回一句「continue」才进入构建（build turn）。
5. 构建阶段：Neon 生成插画底图、录制旁白、写代码画图表/标签/弧线/仪表，并**按人声念到的词安排动画节奏**。
6. 带声音看预览 → 在同一对话里做聚焦修改 → 导出 MP4 → 核对下载文件；渲染失败就重试导出。
7. 页面给用户的通用四步：选模型与画幅 → 贴完整 brief → 检查并做一次聚焦编辑 → 导出并核验 MP4。

**三个样例的做法**

| 样例 | 时长 | 插画与代码的分工 | 卡点证据 |
|---|---|---|---|
| 集装箱历史（1956，人工散货装船→装进一个钢箱吊起，装货成本大幅下降） | 18 秒 | Neon 自拆三场，生成 6 张插画；标签、成本柱、贸易航线弧线用代码叠加 | 旁白念到成本大降的那句（约第 13 秒）时成本条同步下落；从绘画码头切到扁平图表让单个数字更易读 |
| 写字楼空置率预告（旧金山 34%、奥斯汀 28%、芝加哥 26%、纽约 21%、波士顿 19%） | 26 秒 | 只生成 1 张图，其余全代码：每城一座塔、窗户按空置率熄灭、划掉四座塔、插楼层平面图、结尾暗色塔楼照片上打标语 | 五座塔共用基线与比例尺，5–12 秒可直接比百分比 |
| 胶水承压测试（木工胶 1,180 磅、防水胶 1,340 磅、双组分环氧 1,610 磅） | 24 秒 | 生成车间场景；代码做压机逐项上压、载荷表计数、木块顺纹开裂标注、领奖台 | 每次计数落在旁白念出的数字上；「oak tore first」标注在旁白同句约第 11 秒出现 |

**六个提示词配方要素**（iArt 自己的解读，作者声明未做消融实验）：对象与部件；材料与配色；观看顺序（给摄影机移动的理由）；因果动作（可见运动与有意义起因相连）；声音设计；结尾（组装完成的主体与标题停留）。

**局限**：样例都是 18–26 秒短片，实际时长偏离 brief（20→18、18→26、20→24）；数据来自 brief 未经核实；开裂是插画不是物理模拟；移动标签可能错位，需要检查动画过程而不只看最终图。**这解释了为什么粉猫说「工作量远超想象」——单次生成只到几十秒，37 分钟要大量分段、人工编排与返工。**

### 1.3 Remotion 官方 Agent Skills —— 代码动画的「标准底座」[原文]

- 仓库：`remotion-dev/skills` ｜ 10,595★ ｜ 1,212 fork ｜ 最近推送 2026-12-28；主仓库 `remotion-dev/remotion` 82,375★。
- 定位：Remotion 官方维护的 Agent Skills，教 Claude Code、Codex、Grok Build、Kimi Code、OpenCode 等正确写/审 Remotion 视频代码。仓库由 monorepo `packages/skills` 生成。

**官方文档给的新手完整步骤**

```bash
npx create-video@latest --yes --blank my-video
cd my-video
npx remotion skills add        # 或 npx skills add remotion-dev/skills / gh skill install remotion-dev/skills
npm run dev                    # 打开 Studio，写片期间保持运行
# 第二个终端，同一目录
cd my-video && claude          # 或 codex / kimi / opencode
```
示例提示词：`Make a 10-second title animation for a coffee shop called Morning Press.`（加载 remotion-best-practices 后再描述）。

**14 个官方技能**

| 技能 | 用途 |
|---|---|
| `remotion-best-practices` | 总入口，不确定用哪个就选它 |
| `remotion-create` | 新建项目/合成，如宣传片 |
| `remotion-markup` | React 标记：合成、动画、布局、排版、媒体元素、特效、音频、字体、节奏 |
| `remotion-studio` | 启动 Studio 预览 |
| `remotion-render` | 渲染视频/静帧，导出可编辑 OpenTimelineIO 时间线 |
| `remotion-maps` | 地图动画：静态地图、路线、标记，Mapbox/MapLibre/MapTiler/GeoJSON/CesiumJS |
| `remotion-elements` | 查找、安装、使用 Elements 库可复用组件 |
| `remotion-captions` | 字幕与说明文字 |
| `remotion-saas` | 把视频接进应用/产品的架构建议 |
| `remotion-interactivity` | 让 Studio 元素可选中、可编辑 |
| `remotion-docs` | 抓最新文档为 Markdown |
| `remotion-license` | 许可 FAQ 与条款查询 |
| `remotion-upgrade` | 升级 Remotion 及兼容依赖 |
| `remotion-multimedia` | 基于 Mediabunny 的浏览器端音视频处理、读元数据 |

官方提醒：先装技能再让 agent 写，否则容易写出过时用法；Studio 要一直开着；文档地址后加 `.md` 可取 Markdown。

**社区增强**：`haidrrrry/claude-remotion-skill` ｜ 2,083★ ｜ MIT ｜ 更新 2026-12-24。把动效设计功夫写成 10 条硬规则（只用 spring/bezier 不用线性插值；入场同时动 2–3 个属性；全元素错峰；出场比入场快；五层叠加：渐变网格→素材→图形→调色→颗粒暗角；每张静图加 Ken Burns；静止元素正弦微动；时间由 fps 推导；颜色缓动统一放 `theme.ts`；**渲染→抽帧检查→修→重渲染，绝不交付未验证版本**），附 17 个可复制组件（揭示、调色、颗粒、Ken Burns、计数器、转场、字幕）和 4 个完整示例。

### 1.4 HyperFrames（HeyGen 开源）—— HTML 即视频，专为 agent 设计 [原文]

- 仓库：`heygen-com/hyperframes` ｜ 116,490★ ｜ 11,294 fork ｜ Apache-2.0 ｜ 最近推送 2026-12-30。
- 原理：把 HTML、CSS、JS、媒体和**可定位的动画**逐帧确定性渲染成 MP4，不需要 React。时间轴设 `paused`，渲染器直接跳到任意时间取帧，不是录屏。产出是可 `git diff` 的源码工程，改标题/切镜/字幕只动对应部分。
- 安装与运行：
  ```bash
  npx skills add heygen-com/hyperframes     # 选择 Core Skills
  npx hyperframes skills update
  npx hyperframes init my-video
  npx hyperframes preview                   # 浏览器实时预览
  npx hyperframes render                    # 渲染 MP4
  ```
  要求 Node.js 22.19+ 和 FFmpeg。也可 `claude plugin marketplace add heygen-com/hyperframes` 或 Codex 插件市场安装。
- 仓库内技能：`hyperframes`（主技能＋区块目录：图表、地图、动态字幕等）、`style-sampling`（五种成熟系列片风格）、**`reverse-any-video`（逆向拆解任意视频再重做）**、`media-use`、`hyperframes-cli`、`hyperframes-registry`、`slideshow`、`figma`、`remotion-to-hyperframes`（Remotion 工程迁移）。社区技能另有 `vox-explainer`（拼贴解说）、`camera-3d-captions` 等。
- 官方列出的能力：主题/脚本/旁白生成无露脸解说；文档转视频；数据可视化、图表竞赛、地图动画；PR 讲解、代码 diff 动画；产品发布片；重做喜欢的视频；把 Remotion 工程迁过来。
- 第三方实测（见第 4 节）：同一 15 秒 brief，HyperFrames 用时 23.5 分钟，是 16 个里最慢的，但拿到「有自己的一套视觉」评价。

### 1.5 OpenMontage —— 开源 agent 制片系统（全流程最重）[原文]

- 仓库：`OpenMontageInc/OpenMontage`（原 `calesthio/OpenMontage`）｜ 91,926★ ｜ 12,588 fork ｜ AGPL-3.0 ｜ 最近推送 2026-12-28。
- 定位：把编码助手变成完整视频制片厂：研究、写稿、资产生成、剪辑、最终合成。有桌面版 Studio，也可源码自装。
- 环境：Python 3.10+、FFmpeg、Node 22.x/24.x/26.x 的受支持补丁版、一个 AI 编码助手。
- 安装：
  ```bash
  git clone https://github.com/calesthio/OpenMontage.git
  cd OpenMontage && make setup
  ```
  然后在项目里直接说：「Make a 60-second animated explainer about how neural networks learn」。
- 11 条流水线：Animated Explainer、Animation（动效/动态字体）、Avatar Spokesperson、Cinematic、Clip Factory、Documentary Montage、Hybrid、Localization & Dub、Podcast Repurpose、Screen Demo、Talking Head。
- 每条都走同一结构：`research → proposal → script → scene_plan → assets → edit → compose`；每阶段一个导演技能（Markdown），agent 读技能、用工具、自审、存检查点、在创意分叉点请人拍板。
- 渲染器选择：**数据驱动解说默认 Remotion；动效/图形密集默认 HyperFrames**，在提案阶段锁定 `render_runtime`。
- 参考驱动：贴一条喜欢的参考视频，它提取节奏、钩子风格、结构、语气，转成新制作方案。
- 特点：约 700+ 技能与制作知识文件；网页研究是一等阶段（写稿前先搜 YouTube、Reddit、Hacker News、新闻、学术源）；Python 负责工具与持久化，创意决策/审稿标准/质量规范都在可读可改的 YAML＋Markdown 里。
- 第三方实测：15 秒 brief 用时 8.6 分钟，4/4 通过，有自己的一套视觉。

### 1.6 explainroo —— 第三方横评第一名，本地语音+逐词卡点 [原文][实测]

- 仓库：`vincentsch/explainroo` ｜ 1,767★ ｜ MIT ｜ 创建 2026-09-25，最近推送 2026-11-30；版本已到 0.6.2（2026-11-21）。
- 用法：对编码 agent 说「Make me a short explainer video about [主题]. Use explainroo for it: run `npx --yes explainroo docs` and follow what it prints.」
- 架构：agent 只写两个文件——`script.md`（旁白词）和 `scenes.js`（用 JS 画图，每幅画可绑定到旁白中的某个词出现）；其余 explainroo 包办：
  - **声音**：Kokoro 开源语音模型，54 个声音，支持英语、西语、法语、意语、巴西葡语、印地语、日语、**普通话**等，无需账号；也可接 ElevenLabs/Cartesia 或自己录音；一个项目可多语言。
  - **定时**：Whisper 听旁白，标出每个词何时说出（逐词时间戳）。
  - **画面**：后台 Chrome 画帧；Rough.js 手绘感线条、Lucide 1,800 个图标；可放图表、数学公式、逐步变化的代码、截图、录屏片段。
  - **镜头**：每场一台摄影机，旁白讲到哪就推向哪，结尾拉远展示全貌；镜头停留期间卡片标签不被切半；弹簧入场、运动模糊。
  - **声音**：为每条片生成背景音乐＋小音效，人声时音乐自动压低。
  - **成片**：ffmpeg 合成 MP4，附字幕、YouTube 章节、封面。
  - **自检**：agent 不能看视频，所以工具存静帧和全片小帧表；版式检查抓文字被裁/重叠；语音检查抓读错的词；`explainroo check videos/ --view-width 854` 抓小字。
- 第三方实测：2.0 分钟，16 个里最快，4/4 通过，有自己的一套视觉，带声音。

---

<a id="s2"></a>

## 2. 第二梯队：纯代码画风库与风格复刻技能（学「长相」和「表演」）

| 仓库 | Star（核实日） | 许可 | 一句话 | 安装/入口 |
|---|---:|---|---|---|
| `doorlessai/explainer-video` | 7,789 | MIT | 133 个确定性 Three.js/WebGL/Canvas 模板，100+ 复刻 YouTube 解说频道画风（Vox、Kurzgesagt、Fern、3Blue1Brown…），本地出 1080p MP4，自带重叠质检 | `npx skills add doorlessai/explainer-video` |
| `artemnovitckii/claude-animation-skills` | 4,516 | MIT | 16 个斜杠技能：/vox 纸拼贴解说、/kurzgesagt 扁平矢量太空、/zach-3d-films 3D 卡通解说（配旁白）、/stick-figure、/ps2、/sims、/roblox、/low-poly、/minecraft、/map-route、/breakdown、/graph 等 | `git clone … ~/claude-animation-skills && cd … && ./install.sh` |
| `bangtutorial/bang-motion` | 4,082 | MIT | 浏览器动效技能：片头、宣传、片花、动态字体，以及七种「像视频不像幻灯片」的解说风格 | 目录收录，未读原文 |
| `vibe-motion/skills` | 3,179 | 未标注 | Vibe Motion 的 agent 技能；第三方实测 4.4 分钟、带声音、有自己的一套视觉 | 目录收录 |
| `Tejashmakwana/motionmaxxing` | 2,561 | Apache-2.0 | 「动效界的 looksmaxxing」：把 AI 平庸片修成动效设计师作品；12 条实测缓动、G0–G5 关卡；早期版本 | 仓库 SKILL.md |
| `HeyChengC/vibe-knowledge-film` | 2,170 | 未标注（需自查） | 抖音 Vibe 知识大赏风格；两套世界：C 夜曲（深色空间、连续缩放摄影机、点阵图形演机制）、B 寓言（三层视差插画舞台、色块角色演实验）；Canvas+JS 逐帧画、浏览器截图、ffmpeg 压片、按画面事件自动配音效 | `git clone … ~/.claude/skills/vibe-knowledge-film`，需 Chrome、ffmpeg、`pip install -r requirements.txt`、`python -m playwright install` |
| `haidrrrry/claude-remotion-skill` | 2,083 | MIT | Remotion 动效技能：10 条强制规则、17 个组件、主题模板、4 个成品示例 | 克隆后复制到 `~/.claude/skills/` |
| `Barty-Bart/motion-graphics` | 2,014 | 未标注 | 动效技能；第三方实测 4.7 分钟、有自己的一套视觉 | 目录收录 |
| `zhenbai123/GPT-code-video-skills` | 1,964 | MIT | 视频逆向取证＋提示词反推＋纯代码动画导演（详见 §3.3） | 仓库 SKILL.md（主技能 `video-code-studio`） |
| `echris6/motion-video-kit` | 1,556 | MIT | 高端发布片方法论：建造者≠评审的「Gauntlet」批判循环、16 个动效机制、Three.js 模式、音频规则；最适合配 HyperFrames | 克隆后 `cp -r motion-video-kit/business-motion-film ~/.claude/skills/` |
| `adithya-s-k/manim_skill` | 1,482 | MIT | Manim CE 与 ManimGL（3Blue1Brown 原版）两套互不兼容的数学动画技能 | `npx skills add adithya-s-k/manim_skill` |
| `maobao-ai/banana3-25d-parallax` | 1,441 | MIT | 一张平图→原生 RGBA 拆层→原图像素回贴→60fps 2.5D 视差（详见 §3.2） | 仓库；走 Antigravity 的 Nano Banana 3 `image-generator` |
| `op7418/guizang-product-video-skill` | 1,052 | AGPL-3.0 | 归藏产品宣传片技能：读代码库与更新记录→提卖点→写文案→接原组件→做动画→写配乐配音效→出片与可改工程；第三方实测 8.6 分钟、带声音、有自己的一套视觉 | `npx skills add https://github.com/op7418/guizang-product-video-skill --skill guizang-product-video-skill` |
| `howseen-ai/claude-motion-design` | 990 | MIT | 动效设计技能；第三方实测 7.9 分钟、带声音、有自己的一套视觉 | 目录收录 |
| `chuspeeism/dashi-animationstyle` | 560 | 未标注（需自查） | 中文知识口播→7 种画风 HTML/Canvas 逐帧动画，不用生图模型（详见下） | `git clone … ~/.claude/skills/dashi-animationstyle` |
| `wshuyi/remotion-video-skill` | 503 | 未标注 | 用 Remotion 做程序化视频的 Claude Code 技能；第三方实测 3.4 分钟、4/4 通过、无声音、外观接近无技能基线 | 目录收录 |
| `GODGOD126/opus-5-5-86-styles-in-motion` | 136 | 未标注 | Codex 技能：86 种视觉风格＋口播类＋Vibe 知识讲解；先看 3 个推荐风格→选→出约 20 秒 HTML 样片→批准→全片 | `git clone … ~/.codex/skills/claude-opus-5-5-new` |

### 2.1 doorlessai/explainer-video 细节 [原文]

- 自述：一个提示词 → 从 100+ 爆款 YouTube 风格里选 → 带旁白、字幕、音效的 1080p MP4。133 个确定性模板，分 8 个系列；除了解说频道风，还有 33 个用于 SaaS 3D 发布、CLI 演示、短视频。
- 安装：
  ```bash
  npx skills add doorlessai/explainer-video
  # 或
  git clone https://github.com/doorlessai/explainer-video.git && cd explainer-video && npm install
  ln -s "$PWD/skills/explainer-video" ~/.claude/skills/explainer-video   # Codex 则链到 ~/.codex/skills/
  ```
- 示例提示词：`Using explainer-video, create a 25-second 16:9 film in the wealth-scale-skyscraper style comparing $1M vs $1B in physical height, with narration, captions, Foley, and -14 LUFS 1080p MP4 output.`
- 目录里与「等轴测微缩世界／工程图解」同类的风格名（我从 README 目录里搜到的）：`machine-cutaway-3d`（机器剖切）、`lesics-engineering-3d`（工程 3D 解说）、`exploded-3d` / `explodedworks`（爆炸图）、`tool-stack-blueprint`、`infographics-flat-motion`、`nautical-diagram-cutaway`、`industrial-flow-cutaway`、`engineering-force-diagram`、`civic-infra-exploded`、`token-senate-diagram`、`heritage-architecture-walk` 等；另有多处 cutaway/diagram/engineering/isometric 关键词。
- 自述卖点：文字和数据准确、可编程的清晰 1080p 3D/Canvas，带自动重叠 QA。局限：模板偏 15–30 秒短片，长片需分段。

### 2.2 dashi-animationstyle（大师的AI小灶）细节 [原文]

- 一段 15–60 秒中文知识口播 → 1920×1080、30fps、带口播和字幕的 MP4，可拖进剪映继续剪。画面全部由 Claude 用 HTML/Canvas 写代码画，无头 Chrome 逐帧截图合成，**不用生图模型**。
- 7 套自带风格：立体卡通（炭黑底、光面立体物件、杂志分栏，适合科学原理/实验）、黑底科技（近黑底、暖金细线、衬线字由虚到实）、超现实拼贴（米灰海报、特粗衬线大标题、一个大比喻）、复古剪纸、复古报刊（整版报纸下潜进深蓝插图区）、扁平流程图（奶油底、琥珀标题带、编号横向流程）、手绘笔记（米白纸、墨蓝钢笔线稿＋一种橙、逐笔描逐字写）。
- 三种用法：① 交一段口播说「做成手绘笔记风格」→ Claude 转写字幕、写分镜给你确认、画 3 张静帧确认、再出整段；② 给参考图/视频说「照这张图的画风做」，一般要出 2–4 轮静帧才像；③ 一句话描述新风格，Claude 问几个问题、查风格词典（27 种风格的配色字体动效）出 2–3 个方向静帧给你挑。
- 实测：20–30 秒口播套现成风格约 30 分钟（23 秒、9 镜头、手绘笔记），内容离例子越远越久，按 1 小时准备；中间停两次确认（分镜、3 张静帧）。做一套新风格 1–1.75 小时。**一次只适合 15–60 秒一段；整条 10 分钟的视频挑最需要画面的几段做**；配乐、音效、真人画面回剪映做。只在 macOS Apple 芯片、Claude Opus 5.5 上测过。
- 环境：Node 22+、ffmpeg、Google Chrome；whisper-cpp 可选（自动转写字幕，没有就给文字稿）。

### 2.3 vibe-knowledge-film 细节 [原文]

- 抖音常见的 Vibe 知识大赏短片，代码逐帧画。给选题或文案，先看 30 秒样片，确认再做全片。
- 工作步骤：① 按题目挑「夜曲 C」（底层难懂的知识：科学原理、机制；深色空间、连续缩放摄影机、点阵图形演抽象关系）或「寓言 B」（心理、行为逻辑；三层视差插画舞台、色块角色）；写字幕稿、排分镜表。② 建代码工程，先给约 30 秒样片＋关键帧拼图。③ 你确认画风节奏后再做全片。④ 音效按画面事件自动配，BGM 按需自己加。
- 样片题材：蛋白质折叠（夜曲）、斯金纳 1948 鸽子迷信实验（寓言）。
- 仓库还带 `examples/README.md`：样片代码、拼图、前后对照、复刻学习用对照工程。

### 2.4 86-styles-in-motion 细节 [原文]

- Codex 技能，默认中文、16:9；一句话描述主题 → 用原始参考图看 3 个推荐风格 → 选一个，agent 研究其视觉语言、源码和随时间变化的运动 → 看约 20 秒 HTML 样片 → 批准后才做完整动画。
- 风格库 86 种，另加口播类 #87 与 Vibe 知识讲解 #88（把 vibe-knowledge-film 的夜曲/寓言集成进来）；HTML 是默认交付物，只有要求时才导出 MP4。强调连续解说运动、文字可读、尽量用真实源材料。

### 2.5 motionmaxxing 细节 [原文]

- 早期版本。核心诊断：AI 片子「不破不丑，只是没决定」——角标、左边大标题右边卡片、每个节拍都淡入淡出。评级 Slop（会动的幻灯片）→ Mid（干净但没人做过决定）→ Maxxed（一个想法、有光有质感的世界、实测过的运动、在运动中切、关卡数字全过）。
- 提供 12 条实测缓动、G0–G5 关卡（例如 G5 专门判角标＋左标题＋卡片的套路）、前后对比案例（同一模型同一 brief，有技能 vs 无技能）。适合作为出片后的审美/动效强化层，不是从零搭片的引擎。

### 2.6 onetake 细节 [原文]

- 5,430★，PolyForm Noncommercial 1.0.0（商用需另取授权）。13 个案例。做「一镜到底、每个节拍从上一个画面长出来」的连贯动效片，不是场景轮流上台的 PPT。
- 2.0 新增：UI reel（产品自己的组件轮流做拿手动作，由一条线索串起）；`render.py --plate` 保持重建 UI 在镜头慢推时清晰；read gate 判「阅读窗口内画面还在动」为失败；`legible.py` 查每个字在该读的时候够不够大；`music_map.py` 读 BPM/小节/停顿/调性，画面在音乐空拍换气；`step_record.py` 按步进时钟录 WebGL/游戏带真实快门模糊；Move library 1.2 新增热成像/按压/括号切换/追逐等机制。

### 2.7 其他目录收录（只看了目录，未逐个读原文）[目录]

`hypit-ai/hypit` 33.8k★（用 agent 克隆爆款：换脸、换词、换 B-roll，一条命令出百个变体）；`latent-spaces/brag` 25.2k★（把刚做完的项目变成可分享的发布短片）；`nexu-io/openmotion` 21.4k★（参考视频→可编辑动效，带品牌套件）；`nexu-io/html-video` 5.1k★（HTML/CSS/数据→MP4，可插拔渲染引擎、21 模板、AI 配乐）；`digitalsamba/claude-code-video-toolkit` 2.2k★；`digitalsamba/agent-video-toolkit` 3.2k★；`NarratorAI-Studio/narrator-ai-cli-skill` 3.5k★；`voyager-so/vork` 2.9k★（Rust/Vulkan/Metal 的 3D、VFX、动效引擎）；`JDhruv14/line-art-animation` 1.8k★；`zhenbai123` 之外还有 `staryone/motlab` 834★、`Moessif/code-video-showcase` 660★、`zhaT3/china` 687★（爆款宣传片《China》用 Claude Code 制作的代码、提示词、工作记录全开源）、`0xS4N4TG/kinetograph` 596★、`FavioVazquez/showtime` 363★、`OrenFang/orencut` 126★（33 个可编辑静音 Remotion 组件）等。全量目录见 [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills)（782 个仓库）。

---

<a id="s3"></a>

## 3. 生图 / 2.5D / 逆向复刻：补粉猫片子里的「另一条腿」

### 3.1 粉猫片子里的两类画面，对应两类工具

- **等轴测微缩世界、玻璃房、成排小隔间、终端卡片、仿网页**：可用 iArt isometric/diagram 技能或 Remotion 组件直接代码画；也可生图出底图再用代码叠层。iArt 的 Neon 实测里，两种都出现了（集装箱＝6 张生成插画＋代码叠标签；写字楼＝1 张图＋其余全代码）。
- **红黑巨眼、黑洞星河、手办风角色、报告书页**：更像生成插画。要让它「动起来」有两条成熟路：① 放进代码场景里做缩放/模糊/暗角/转场；② 用 2.5D 拆层做真视差运镜。

### 3.2 banana3-25d-parallax [原文]

- 一张静态图 → Nano Banana 3 原生 RGBA 拆成 3–6 层（最多 3 路并发）→ `verify_layers.py` 对每层做遮罩 ECC 亚像素配准与全局色调锁 → 前景/主体未遮挡内部无损贴回原图像素（只保留模型软 Alpha 边缘和补全区）→ 输出 SSIM/PSNR/MAE 报告、4 倍差异热力图、1:1 局部对比图，agent 视觉复检，有问题只重拆单层。
- 实测数据：真实 5 层二次元场景，原始拆层回叠主体 SSIM 0.8100、MAE 12.58；对齐＋色调锁＋像素回贴后 SSIM 0.9685、MAE 1.76（误差降 7.1 倍）。1080×1920@60fps、8 秒 480 帧、5 层＋辉光粒子：单线程 168.82 秒 → 8 进程 uint8＋1/4 分辨率辉光 26.79 秒（6.3 倍）。
- 原理：多平面 RGBA 卡片＋3D 针孔相机透视投影（2.5D multi-plane homography），不是单目深度网格，避免插画边缘橡皮泥拉扯。
- 6 种运镜：`figure8_loop` 循环摆动、`aerial_roll` 航拍滚转追拍、`push_in` 缓推、`pull_out` 缓拉、`pan_drift` 横摇、`dolly_zoom` 希区柯克变焦；可按构图自动选运镜，支持飞行主体弧线、三档景深、防黑边、多进程。
- 适合：给已定稿插画/场景概念图加电影级缓慢推拉摇移和氛围粒子，做定场、转场、动态壁纸。**不适合**：人物开口说话、大幅肢体表演、复杂 360° 旋转（这些走 I2V/数字人）。

### 3.3 GPT-code-video-skills（video-code-studio）——逆向拆片专用 [原文]

- 1,964★ MIT 创建 2026-12-12。零第三方 Python 依赖，仅系统 `python3`＋`ffmpeg/ffprobe`。
- `scripts/video_analyzer.py`：封装/转码/AIGC 标识检测；智能切镜与 `@f` 精确帧号定位；逐段帧重复率/平坦度/主导 Hex 色板采样；带红色切点的音轨波形 `waveform.png`；节拍 BPM 与卡点对齐率估算；全片联系表 `contact_sheet.jpg`、单段首中尾三联帧。
- 产出：给 AI 逐级读的三级拆片档案 `DOSSIER.md`＋`analysis/*.md`，和给人看的离线交互报告 `viewer.html`（6 语切换、可导出 PDF）。
- 视觉来源矩阵：4 大谱系 11 种制作来源（实拍、影视剧、AI 生成、数字人、3D 渲染、2D 动画、定格、纯代码动效、屏幕实录、静图运镜、静帧）＋7 类后期标记；`merge-audit` 把看图结论与信号取证融合。
- 反推三类生产规格：AI 首帧定妆与运镜双语蓝图；直接交给编码模型还原的**纯代码动效规格**（精确 `@f` 帧号、Hex 色板、缓动层次）；基于 `swap_plan.yaml` 的换主体物理动作校验。
- `inspect-window`：高密帧网格＋0.25× 慢放解析片，专攻魔术/反转/特效/穿帮；`assemble`：本地重建静态/推拉镜头并把替换成片按原时间线音轨无损拼回预览。
- 案例：《三相》水/火/风 19.79 秒 475 帧逐帧重绘，11 个镜头拆解报告；武侠对决 18.02 秒 1080×1080。

### 3.4 HyperFrames `/reverse-any-video` 与 OpenMontage 参考驱动

- HyperFrames 自带 `reverse-any-video` 技能：拆解喜欢的视频再重做成自己的；`/remotion-to-hyperframes` 可迁移 Remotion 工程。
- OpenMontage：贴参考视频，保留其节奏、钩子风格、结构、语气，转成新制作计划。

---

<a id="s4"></a>

## 4. 第三方端到端横评：16 个技能同一命题实跑 [第三方实测]

- 来源：`zhuyansen/awesome-claude-video-skills` README「Tested end to end」，测试日 **2026-10-11**，Claude Code＋Claude Opus 5.5，一次性沙盒，**没有视频/图像/语音模型的 API key**。
- 同一命题：为一个虚构 app 做 15 秒宣传片，5 句固定屏幕文案，1920×1080、30fps。
- 四项检查只看：能播；时长与尺寸对；每句文案在每秒抽两帧的帧里可读；画面在动。**不评美观**。另有「无技能裸 Claude Code」基线。
- 结果：16 个全部 4/4 通过、5/5 文案可读，无一缺文案或多加文案；裸 Claude Code 也通过，用时 4.4 分钟。差异在耗时（2.0–23.5 分钟）、声音（9/16 带声）和长相（6 个接近基线，10 个有自己的一套视觉）。

| # | 技能（仓库） | 当时★ | 通过 | 文案 | 声音 | 外观（评审肉眼） | 用时 |
|---:|---|---:|---|---|---|---|---|
| 1 | [explainroo](https://github.com/vincentsch/explainroo) | 523 | 4/4 | 5/5 | 有 | 有自己的一套 | 2.0 分 |
| 2 | [remotion-video-skill](https://github.com/wshuyi/remotion-video-skill) | 394 | 4/4 | 5/5 | 无 | 接近基线 | 3.4 分 |
| 3 | [vibe-motion/skills](https://github.com/vibe-motion/skills) | 1,315 | 4/4 | 5/5 | 有 | 有自己的一套 | 4.4 分 |
| 4 | [remotion-dev/skills](https://github.com/remotion-dev/skills) | 5,005 | 4/4 | 5/5 | 无 | 接近基线 | 4.5 分 |
| 5 | [Barty-Bart/motion-graphics](https://github.com/Barty-Bart/motion-graphics) | 580 | 4/4 | 5/5 | 无 | 有自己的一套 | 4.7 分 |
| 6 | [claude-code-video-toolkit](https://github.com/digitalsamba/claude-code-video-toolkit) | 2,198 | 4/4 | 5/5 | 有 | 接近基线 | 5.5 分 |
| 7 | [diffusionstudio/lottie](https://github.com/diffusionstudio/lottie) | 5,493 | 4/4 | 5/5 | 无 | 接近基线 | 5.6 分 |
| 8 | [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | 20,799 | 4/4 | 5/5 | 有 | 接近基线 | 6.5 分 |
| 9 | [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills) | 610 | 4/4 | 5/5 | 有 | 有自己的一套 | 6.5 分 |
| 10 | [motion-graphics-skills](https://github.com/charlie947/motion-graphics-skills) | 174 | 4/4 | 5/5 | 有 | 接近基线 | 7.0 分 |
| 11 | [claude-motion-design](https://github.com/howseen-ai/claude-motion-design) | 408 | 4/4 | 5/5 | 有 | 有自己的一套 | 7.9 分 |
| 12 | [onetake](https://github.com/feitangyuan/onetake) | 2,080 | 4/4 | 5/5 | 有 | 有自己的一套 | 8.5 分 |
| 13 | [OpenMontage](https://github.com/calesthio/OpenMontage) | 64,239 | 4/4 | 5/5 | 无 | 有自己的一套 | 8.6 分 |
| 14 | [guizang-product-video-skill](https://github.com/op7418/guizang-product-video-skill) | 762 | 4/4 | 5/5 | 有 | 有自己的一套 | 8.6 分 |
| 15 | [motion-video-kit](https://github.com/echris6/motion-video-kit) | 1,080 | 4/4 | 5/5 | 无 | 有自己的一套 | 21.8 分 |
| 16 | [hyperframes](https://github.com/heygen-com/hyperframes) | 60,291 | 4/4 | 5/5 | 无 | 有自己的一套 | 23.5 分 |

**怎么读这张表**：① 它测的是 15 秒宣传片、只验「能播/规格对/字可读/画面在动」，不等于长解说质量；② 排名是按耗时排的，不是质量榜；③ 裸模型也全过，说明简单片不需要技能，技能的价值在「长相、工作流、处理已有素材」；④ 当时★与现在差别很大（如 HyperFrames 60k→116k），只能当历史快照。

---

<a id="s5"></a>

## 5. 中文实操教程里扒到的具体做法 [原文/搜索摘要]

- **codefather《让AI写代码做视频，HyperFrames 和 Remotion 怎么选？》**：作者用两者各做一遍 TCP 三次握手动画，同一 SVG 同一套样式表，导出几乎无差别。HyperFrames＝一个 HTML＋时间轴，GSAP 建 paused 时间轴（渲染器要能跳到任意秒取帧）；时间用秒。Remotion＝React 组件（`Packet` 复用三次），`useCurrentFrame()` 取帧号算位置；时间用帧。一次性讲解用 HyperFrames 顺手；系列化、组件复用、结构化信息选 Remotion。改需求时要求「把改前和改后第 4 秒各截一张」，因为只检查最后一帧会漏掉时序错误（错版最后箭头也在正确位置）。
- **菜鸟教程《Codex 视频制作：从 AI 生图到 HyperFrames 自动剪辑》**：20 秒二次元短片九步——装 HyperFrames 与环境检查 → `$imagegen` 出角色标准立绘 `whale-master.png` → 以它为唯一参考出 6 张表情姿态 → 出 4 张 16:9 背景（无人物无文字、留字幕位）→ HyperFrames 技能写 HTML Composition＋GSAP 动画 → `npx hyperframes preview` 逐镜看、只改对应 HTML/CSS/时间轴 → HTML 字幕、媒体轨道排音效 → `npx hyperframes render --output out/whale-girl-v01.mp4` → 六项验收。提示词结构：分阶段，一次只让 agent 完成一个可确认环节；角色设定、故事风格、规格、每阶段输出物与确认节点、工作规则（不改已确认设计、不覆盖旧版、保持一致性、每阶段展示结果）。作者明确提醒：HyperFrames 不是视频模型，只把已生成图片/字幕/动画按时间线组合；复杂连续动作仍需 AI 视频模型出片段再剪。
- **CSDN《用 AI 制作专业科普视频：remotion-video skill 八格实战手册》**：流水线＝分析内容→拆场景→写脚本→TTS 配音→ffprobe 量每句时长→写 React 场景组件→生成字幕→预览确认→渲染 MP4。脚本按场景切：时间区间、画面描述、旁白；每句 ≤25 字方便 TTS 断句；开场先抛核心事实。验收：MP4 可播有声、字幕与旁白误差 <0.5 秒、无超 2 秒黑白屏。五个高频坑：① MiniMax 域名国内/国际不同，key 报错先查 `scripts/generate_audio.py` 的 URL；② 渲染后图全黑＝用了 CSS `background-image` 或负 zIndex，改用 Remotion `<Img>`；③ 字幕不同步＝帧数手填，重跑 `python3 scripts/detect_durations.py` 用 ffprobe 回写 `src/audioConfig.ts`；④ 3D 空白加 `--gl=angle`；⑤ 渲染慢：图片压到 300KB 内、少开 WebGL 场景、`--concurrency=4`。作者经验：脚本占质量差距九成；先跑通再打磨；把好用的场景组件存成模板复用。注：文章说该 skill 来自其知识星球，未给公开 GitHub 地址，与 `wshuyi/remotion-video-skill` 是否同一份待核实。
- **其他中文教程（仅搜索摘要，未逐字读原文）**：知乎《Hyperframes vs Remotion：5 大"视频即代码"框架对比》（附中文快速上手与 GitHub 地址）；知乎《一天一个 Claude Code 玩法：Remotion，被"神话"的 AI 视频工具》（观点：把 Remotion 当可编程视频工具而非一键魔法，科普概念讲解、软件类内容最适合）；X 长文《普通人 2026 做自媒体：Codex＋HyperFrames＋Remotion 一站式方案》；B 站《Remotion 教程：从装 skill 到案例实操，完整拆解》BV1wvJB6aEp5；YouTube《零基础「AI 做动画」终极教程：从原理到 4K 成片》《【2026年 Remotion 新手教程】用 Claude…》。这些我没逐条核实正文，只作延伸入口。
- **Gemini 4 Neon 英文教程（仅标题/摘要）**：YouTube《Gemini 4 Neon Made an 8-Min Explainer (1 Workflow)》《How I Made VIRAL NEW Animations Using ONLY Gemini 4…》《How I Made VIRAL Stickman Animations Using ONLY Gemini 4…》；Medium Devenko AI《Gemini 4 Neon Motion Studio》（Full Playbook）《Why Most Gemini 4 Neon Videos Scream "AI" and the 4-Step Fix》；Reddit r/GeminiAI 有创作者说 30 个场景做了 27 个，自己写场景计划、上传旁白/素材/音效/总提示词。以上未读正文，只说明「Neon 动画」已有一批实践者。

---

<a id="s6"></a>

## 6. 把成熟工作流拼成「粉猫同款」：综合推断（不是任何一家的现成流程）

| 阶段 | 粉猫片子里的对应物 | 现成工具/技能怎么接 | 证据/置信度 |
|---|---|---|---|
| 0 拆片立标 | 37 分 34 秒、4K、章节化叙事 | `GPT-code-video-skills` 的 `video_analyzer.py` 切镜、@f 帧号、色板、BPM、联系表；或 HyperFrames `/reverse-any-video` | 工具已存在；他本人是否这么做未知 |
| 1 资料与稿 | 越狱事件全链条、大量日期/报告名/数字 | OpenMontage 的 research 阶段（网页研究一等公民）；自写解说稿，一句一个信息点 | 推断 |
| 2 声音先定轴 | 字幕每 1–3 秒切换、与旁白句读同步 | TTS（Kokoro/edge-tts/MiniMax 等，explainroo、iArt Neon 都内置）→ Whisper 逐词时间戳 → 得到每句起止帧 | 成熟；旁白是否合成音未核实 |
| 3 美术底图 | 米白网格底、等轴测玻璃房/笼子阵列；红黑巨眼/黑洞/手办 | 生图批量出等轴测插画；情绪镜头用生图或图生视频；需要运镜的用 banana3-25d-parallax 拆层 | 推断：iArt Neon 实测就是「生成插画＋代码叠层」 |
| 4 引擎与组件 | 阵列、连线、高亮框、终端打字卡、仿网页、字幕胶囊、推拉景深 | Remotion 官方 skills 或 HyperFrames 搭组件库；直接抄 iArt `isometric-animation` 的投影/着色/错峰规则与 `diagram-animation` 的节点-连线渐进揭示 | 技术路线吻合度高 |
| 5 逐句编排 | 每句字幕对应一次镜头推近/聚焦框移动/终端出新行 | 一张 `EVENTS` 帧号表驱动一切；每个节拍一个小场景或一次参数化镜头；先出 15–30 秒样片给导演确认再扩 | iArt/explainroo 原文都这么做 |
| 6 质检返工 | 作者说做到一半才发现工作量大 | 抽帧联系表、版式重叠检查、可读性检查（explainroo check、onetake legible/read gate）、builder≠judge 评审（motion-video-kit）、motionmaxxing 关卡 | 成熟做法；也是长片主要工作量所在 |
| 7 渲染合成 | 4K 成片、字幕烧录、配乐音效 | Remotion `npx remotion render` / HyperFrames `npx hyperframes render` / OpenMontage 编排；ffmpeg 拼接、响度统一 | 成熟 |

**综合判断**：粉猫那条片子的「配方」在网上不是秘密，每个环节都有现成技能；真正稀缺的是第 3–6 步——为每一句话设计一个专属画面并反复返工。成熟工作流能把引擎、组件、卡点、质检都替你搭好，但不会把 37 分钟的长片变成一键生成。

---

<a id="s7"></a>

## 7. 待核实 / 局限

1. 粉猫本人的拉片教学：搜索未找到已发布内容；他简介里只说「可能会更新」。
2. 他实际用的工具链（是否全程 iArt、还是 Antigravity/CLI 里的 Gemini 4 Neon、还是自写 Remotion）没有本人披露，第 6 节是推断。
3. 第三方实测榜单只测 15 秒宣传片、只做四项机械检查，不评长解说质量；标注「有自己的一套视觉」是评审肉眼判断。
4. 多个仓库许可为 NOASSERTION（vibe-knowledge-film、dashi-animationstyle、motion-skill、onetake 等为自定义或非商用许可），若要对外商用先看 LICENSE。
5. 本报告逐份读了 26 份 README 原文与 6 份 iArt 技能原文；目录里其余数百个仓库只有索引信息，标为 [目录]。

---

---

<a id="s8"></a>

## 8. 一手来源与延伸阅读

**原片与总目录**

- 粉猫FAster《2026年AI就已经觉醒了? 如果AI失控会有多恐怖?》：https://www.bilibili.com/video/BV1gMSgzHEcJ/
- zhuyansen/awesome-claude-video-skills（782 仓目录、16 个实测）：https://github.com/zhuyansen/awesome-claude-video-skills

**第一梯队**

- iart-ai/explainer-video-skills：https://github.com/iart-ai/explainer-video-skills
- iart-ai/motion-skills：https://github.com/iart-ai/motion-skills
- iArt《Gemini 4 Animation: 11 Examples & Prompts》：https://www.iart.ai/blog/gemini-4-animation-prompts
- Google《Introducing Gemini 4 Neon》：https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
- remotion-dev/skills：https://github.com/remotion-dev/skills ｜ Remotion 官方「Make videos with coding agents」：https://www.remotion.dev/docs/agents
- remotion-dev/remotion：https://github.com/remotion-dev/remotion
- haidrrrry/claude-remotion-skill：https://github.com/haidrrrry/claude-remotion-skill
- heygen-com/hyperframes：https://github.com/heygen-com/hyperframes
- OpenMontageInc/OpenMontage：https://github.com/OpenMontageInc/OpenMontage
- vincentsch/explainroo：https://github.com/vincentsch/explainroo

**第二梯队**

- doorlessai/explainer-video：https://github.com/doorlessai/explainer-video
- chuspeeism/dashi-animationstyle：https://github.com/chuspeeism/dashi-animationstyle
- HeyChengC/vibe-knowledge-film：https://github.com/HeyChengC/vibe-knowledge-film
- GODGOD126/opus-5-5-86-styles-in-motion：https://github.com/GODGOD126/opus-5-5-86-styles-in-motion
- artemnovitckii/claude-animation-skills：https://github.com/artemnovitckii/claude-animation-skills
- Tejashmakwana/motionmaxxing：https://github.com/Tejashmakwana/motionmaxxing
- feitangyuan/onetake：https://github.com/feitangyuan/onetake
- echris6/motion-video-kit：https://github.com/echris6/motion-video-kit
- adithya-s-k/manim_skill：https://github.com/adithya-s-k/manim_skill
- op7418/guizang-product-video-skill：https://github.com/op7418/guizang-product-video-skill
- wshuyi/remotion-video-skill：https://github.com/wshuyi/remotion-video-skill

**生图 / 2.5D / 逆向**

- maobao-ai/banana3-25d-parallax：https://github.com/maobao-ai/banana3-25d-parallax
- zhenbai123/GPT-code-video-skills：https://github.com/zhenbai123/GPT-code-video-skills

**中文实操教程**

- codefather《让 AI 写代码做视频，HyperFrames 和 Remotion 怎么选？》：https://www.codefather.cn/post/2133461709455699970
- 菜鸟教程《Codex 视频制作：从 AI 生图到 HyperFrames 自动剪辑》：https://m.runoob.com/ai-application/ai-codex-hyperframes-generation.html
- CSDN《用 AI 制作专业科普视频：remotion-video skill 八格实战手册》：https://blog.csdn.net/huanwangfly/article/details/158575003
- 知乎《Hyperframes vs Remotion：5 大"视频即代码"框架对比》：https://zhuanlan.zhihu.com/p/2043893606994466312
- 知乎《一天一个 Claude Code 玩法：Remotion，被"神话"的 AI 视频工具》：https://zhuanlan.zhihu.com/p/2001357893115584706

---

*勘误与补充：欢迎开 Issue 或 PR。所有第三方仓库与文章版权归原作者，本仓库仅做链接索引、摘要与对比。*
