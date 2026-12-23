---
name: animation-toolkit
description: 动画工具箱：空间 UI 动效与微交互实现选型，Motion/Anime.js/Remotion/Lottie/Ola，UI Moments 用户重点标注微交互优先，React Bits 备用现成动效组件库。
---

# 动画工具箱（animation-toolkit）

来源：2026-12-18 X 帖子「Muse的15个UI动画神器仓库」15 个仓库逐个核查后提炼，只收值得的 6 个 + 备用 4 个。

## 分工
- design 管长相+规矩+灵感（玻璃材料、透镜、膨胀、HIG 要点、灵感站索引、Scrolltide 物理隐喻）
- **本 skill 管动画实现**：选哪个库、怎么引入、怎么写
- 用户硬约束永远优先：苹果中性底跟随系统、玻璃只小表面、长列表零 backdrop-filter 防 iPad 闪退、做减法、动效丝滑、reduced-motion 静止

## 首选六个

### 1. Motion（motiondivision/motion，约 36.9k star，MIT）
原 Framer Motion，现支持 React/JavaScript/Vue。弹簧物理、手势、布局过渡、滚动联动、时间线。
- 何时用：空间 UI 动效首选——透镜页签滑动、卡片展开/收起、拖拽、列表进出、滚动驱动。直接补强 design 的液态玻璃透镜/膨胀和 Scrolltide 物理隐喻。
- 引入：React 项目 `npm install motion` 后 `import { motion } from "motion/react"`；原生页面可用 CDN 的 motion 全局版或 WAAPI 封装。核心库免费，Motion+ 高级示例付费，不用买。
- 有官方 agent skill/MCP 可查文档，需要时再装。

### 2. Anime.js（juliangarnier/anime，约 76k star，MIT，v5）
轻量 JS 动画引擎，动画 CSS/SVG/HTML/Canvas/WebGL 对象，擅长 stagger 错峰和时间线。
- 何时用：无 React 的原生单文件空间/页面——SVG 描边、数字滚动、列表错峰入场、Canvas 小动效。
- 与 Motion 二选一：React 空间用 Motion，原生页面用 Anime.js，不同时引入两个。
- 引入：CDN 一行或 `npm install animejs`。

### 3. Remotion（remotion-dev/remotion，约 80k star，特殊许可证）
用 React 代码程序化生成、批量渲染视频：转场、字幕、音效、调色。
- 何时用：AI 视频后期组装、PPT 转视频、科普片尾、批量生成不同文案/尺寸短视频。把生成画面+字幕+配音做成可复用模板。
- 注意：**特殊许可证**，部分公司/商用场景需购买公司许可，商用前先核对。需要 Node/React 工程和渲染环境（几百 MB 依赖），只在真做视频项目时装进项目目录，不常驻。
- 引入：`npx create-video@latest` 起项目。

### 4. Lottie（airbnb/lottie-web，约 33k star，MIT）
播放 After Effects 导出的 JSON 矢量动画，网页原生渲染，比 GIF 小、可交互控制进度。
- 何时用：空间里精致的空状态/加载/成功小动画，素材型动效。自己不会 AE 不影响，lottiefiles 有免费素材。
- 引入：CDN 引入 lottie-web，`lottie.loadAnimation({ container, path: 'anim.json', loop: true })`。
- 与 design 的代码动效互补：这个是素材动效。

### 5. ⭐ UI Moments（guanmo-ai/ui-moments，约 716 star，MIT，新仓）【用户重点标注 2026-12-19】
用户原话「我挺喜欢的，给我把这个skill重点标注」——他看了帖子视频（黑底 6×6 共 36 个白色线条微交互同时循环：开关、点赞、Send→Sent、搜索展开、深色模式切换等）明确喜欢。做空间微交互时优先参考它这套风格：小控件、状态来回切换、错峰循环、线条克制。
免费交互 UI/微动效画廊，144 个精选 + 181 个示例，含独立 HTML 可离线打开、Copy prompt 复用。
- 何时用：给空间找微交互灵感（开关、滑杆、加载器、确认手势），与 Scrolltide（design 内）同类但免费且给源码；用户点名喜欢，优先级高于 Scrolltide 找灵感。
- 注意：2026-11-26 创建、维护历史短；部分示例基于第三方库，抄单个控件时查其 CREDITS 许可。
- 引入：不装库，逛画廊抄思路自己实现。

### 6. Ola（franciscop/ola，约 2.2k star，MIT）
极小数值插值库：给目标值，读取时按时间平滑过渡，中途改目标不折角，懒计算性能好。
- 何时用：指针跟随、透镜移动、数字滚动等实时平滑场景，比手写弹簧省事。
- 引入：CDN 一行或 `npm install ola`，`const pos = Ola({x:0}); pos.x = 100` 后每帧读 `pos.x`。

## 备用（真需要时再引，不提前学）
- **gifenc**（mattdesl/gifenc，MIT，9KB）：纯 JS GIF 编码，把 Canvas 动画导出 GIF 分享/表情包时直接引。
- **Konva**（konvajs/konva，约 15k star，MIT）：Canvas 2D 场景图框架，做画布编辑器/白板/标注/在线图片编辑空间时的首选；DOM UI 用不上。
- **Motion Canvas**（约 21k star，MIT）：TypeScript 矢量动画+实时预览，代码讲解/旁白同步动画；与 Remotion 重叠，明确要讲解动画才用。
- **Lume**（lume/lume，MIT）：GPU 3D HTML 自定义标签，真要做 3D 展示空间再考虑，工具型 UI 不塞 3D 引擎。

## 备用组件库：React Bits（reactbits.dev，2026-12-19 用户拍板收录）
现成可抄源码的动画 React 组件库，skill 里只记索引和选型规则，用时去源站挑单点组件，不整库搬、不打包组件代码进 skill。
- 源站：https://reactbits.dev/ ；源码仓：https://github.com/DavidHDev/react-bits （约 54.4k star）
- 免费版 220+ 组件、真免费无需账号，五类：文字动画（约 33）、动画/光标特效（约 39）、组件如卡片/导航/轮播/画廊（约 48）、微交互（约 34）、背景（约 67）。每个有在线演示+参数调节，提供 JS/TS × CSS/Tailwind 四个版本，copy-paste 或 shadcn CLI 装源码进项目；另有免费 MCP 接入。Pro（终身 $129 起）没必要买，免费版够用。
- **许可证红线：MIT + Commons Clause，不是纯 MIT**——可用在个人/商用/客户项目里，但**不能转售或再分发组件本身（含移植版）**。所以只能单点取用进具体项目，不能把组件代码打包进 skill 或做成组件库再分发。
- 何时用：好玩/展示型空间、落地页需要单点成品组件时——Dock、轮播/画廊、文字入场、微交互小控件、展示型背景，省去从灵感自己实现。工具型空间（仪表盘/数据墙）基本用不上。
- **重依赖警告**：部分组件依赖 GSAP/Motion/Three.js/OGL，逐个引入会增包体积；仪表盘 JS 已约 1.77MB、打包器不分包，Three/OGL 背景会加重打开慢。取用时先看依赖，能剥离重依赖就剥离，剥不掉的先掂量体积再决定。
- 风格风险：偏落地页炫技（光标特效、流体背景、发光文字），与用户苹果中性底、做减法、iPad 性能硬约束冲突；光标/hover 类在触控端直接无用。挑组件先过用户硬约束过滤，交付前过 interface-polish 体检。
- **优先级：微交互仍以 UI Moments 为先**（用户重点标注、风格更克制合口味），React Bits 只作 UI Moments 找不到时的备用；与 Scrolltide（design 内）同为强动效灵感，但它给免费源码、Scrolltide 是付费 prompt，这点它赢。

## 不收（已核查，别再推荐）
- Manim：数学科普专用，Python/LaTeX 依赖重，确定做数学科普账号再说
- Two.js / Shifty / TweenJS：功能被 CSS 动画、WAAPI 和现有弹簧曲线覆盖，引入只增体积
- affinity（flohoeller/affinity）：仓库不存在（404），作者真项目叫affectui 且核心组件付费，帖子写错名，别按这个名字找

## 选型速记
- 空间 UI 动效 → Motion（React）或 Anime.js（原生）
- 数值平滑跟随 → Ola
- 现成小动画素材 → Lottie
- 找微交互灵感 → UI Moments 优先，找不到再查 React Bits 备用组件库
- 现成动效组件抄源码 → React Bits 单点挑（查依赖体积、守 Commons Clause）
- 代码做视频 → Remotion（先核许可证）
- 导出 GIF → gifenc；画布编辑器 → Konva
