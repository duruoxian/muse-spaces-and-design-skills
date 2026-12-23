---
name: scrolltide
description: Scrolltide 动画组件设计参考 skill，源自用户 2026-12-18 指定的 https://scrolltide.co/components。做空间、落地页、展示站等需要强动效组件时使用：借鉴其物理隐喻、弹簧/液体/粒子/3D 滚动动效与组件分类思路；与 liquid-glass（长相）、apple-design（HIG 规矩）配套。本站是付费 prompt 库，只借鉴设计语言与组件概念，不复制其付费 prompt 原文。
---

# Scrolltide 动画组件设计参考

来源：https://scrolltide.co/components（2026-12-18 用户指定，助理只读阅读后整理）
性质：付费「动画组件提示词库」，162 个 React 组件各对应一条 prompt，粘贴到 Claude/Cursor/v0 生成自包含组件；Yearly/Lifetime 方案（Lifetime 标价 $299，站方自述）。不是 npm 组件库，本页无 Tailwind/shadcn 安装命令。

## 设计语言（可借鉴的核心）
- **强物理隐喻**：把普通控件做成有实物感的东西——气动管道上传、汽车收音机式单选、卷尺式滑杆、纸灯笼消息框、天气玻璃卡、纸张撕裂/揉皱、像素画开关
- **动效词汇**：指针跟随、拖拽、悬停形变、滚动驱动、弹簧/液体/粒子、玻璃折射、3D 旋转与视差、raymarched 玻璃、dither 抖动
- **站点外壳**：近黑背景、白/灰文字、薄荷绿小标题、胶囊形筛选器与 CTA、16–20px 大圆角预览卡、细深色描边、三列卡片网格（动态预览→名称→分类→说明）
- **字体**：现代无衬线，大标题粗重字距紧；组件内部混用衬线/像素/等宽/超大展示字体制造反差
- 整体偏电影感/实验性展示站，不是企业级设计系统

## 组件分类与代表（162 个）
- Button（20）：Slide to Confirm、Taffy、Match Strike、Glow Ring Button、Liquid Glass Button 等
- 3D（33）：Photo Globe、Particle Globe、Image Tunnel、DNA Carousel、Depth Carousel 等
- Navigation（7）：Glass Tabs、Morph Navbar、Hover Tabs、File Tree 等
- Card（67）：Holo Card、Wallet Stack、Toast Stack、Tear Ticket、Spotlight Carousel、Liquid Carousel 等
- Text（5）：Particle Text、Petal Dissolve、Grid Warp 等
- Input（14）：Tube Upload、Tape Slider、Turtle Password、Cookie Frog 等
- Loader（6）：Zoetrope、Intro Loader 等
- Background（10）：Mesh Flow、Fluted Glass、Noise Blobs、Image Trail 等

## 怎么用（与用户规矩的平衡）
- 借鉴概念与动效思路自己实现，不复制付费 prompt；需要原版组件让用户决定是否购买
- 用户的硬约束优先：苹果中性底跟随系统、玻璃只用小表面、长列表零 backdrop-filter 防 iPad 闪退、做减法不堆功能、三端自查。Scrolltide 式重动效只用在展示型页面/单点控件，不进长列表与工具型空间
- 动效须丝滑：弹簧曲线、原生帧率、reduced-motion 时静止

## 站内链接
首页 https://www.scrolltide.co/ ｜ Library https://www.scrolltide.co/templates ｜ Components https://www.scrolltide.co/components ｜ MCP https://www.scrolltide.co/mcp ｜ Pricing https://www.scrolltide.co/pricing
另有 Shaders、Sections、UI、eBook、FAQ（URL 未逐一核实）
