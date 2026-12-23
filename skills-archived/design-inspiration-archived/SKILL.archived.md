---
name: design-inspiration
description: 设计灵感站索引 skill，2026-12-19 用户拍板把设计灵感站都做成 skill、skill 里链接源站即可。做新空间/落地页/宣传页需要真实产品风格参照、区块结构灵感、导航或 CTA 设计参考时使用：Refero Styles 免费抄 DESIGN.md 借气质，Landingfolio 落地页区块灵感，navbar.gallery 导航栏灵感，cta.gallery CTA 区块灵感，Scrolltide 滚动动效灵感（已有独立 skill 互链），ThinkUI 付费参考库备忘。与 liquid-glass（长相）、apple-design（HIG 规矩）、scrolltide（动效灵感）、animation-toolkit（动画实现）、interface-polish（交付体检）配套，本 skill 只管去哪查灵感，不替代设计语言。
---

# 设计灵感站索引（design-inspiration）

来源：用户 2026-12-19 给的 X 帖子「6 个设计网站」逐个核查后，用户拍板「都可以弄成 skill，skill 链接源码/源站就可以了」。本 skill 是索引：每个站写清干什么、何时查、链接、免费/付费，用时去源站查，不把站内内容整包复制进 skill。

## 分工（设计五件套 + 本索引）
- liquid-glass 管长相（玻璃材料、透镜、膨胀）
- apple-design 管规矩（HIG 合规、平台规范）
- scrolltide 管动效灵感（物理隐喻、电影级滚动组件概念）
- animation-toolkit 管动画实现选型（UI Moments 用户重点标注、微交互优先；React Bits 备用现成组件库）
- interface-polish 管交付前体检（状态、布局、触控、性能逐条审查）
- **本 skill 管灵感去哪查**：真实产品气质、落地页区块、导航、CTA 的参考源索引
- 用户硬约束永远优先：苹果中性底跟随系统深浅色（浅灰白/深纯黑，不用蓝紫橙光晕/AI 三原色）、玻璃只小表面、长列表零 backdrop-filter 防 iPad 闪退、选中内嵌圆角胶囊柔和浅蓝、做减法无重复统计、分类分级折叠、正式命名、删除确认大按钮且删后立即消失、打开先显快照后台刷新、手机/iPad/桌面三端自查、iPad/iPhone 手指触控优先（大点击区、无 hover 依赖）、宣传物料高级克制极简留白反感堆元素 AI 味。灵感站借来的任何东西先过这套过滤，冲突时硬约束赢。

## 通用规矩
- **借结构不抄品牌文案**：只借配色角色、间距阶梯、区块结构、布局模式；不照抄品牌视觉识别、文案、Logo、截图素材上线。照抄易撞品牌识别，只能当起点不能 1:1 复刻。
- 工具型空间（仪表盘/数据墙这类 App 式界面）以五件套为准，灵感站主要服务新空间定气质、落地页、宣传页；场景不对口时不要硬套营销页区块。
- 查灵感时先说清要解决什么（定气质/排区块/做导航/做 CTA），按下面「何时查」选站，不要六个站全逛一遍。
- 免费层够用就不付费、不注册、不接 MCP；真要付费先报用户拍板。

## 1. Refero Styles（styles.refero.design）——真实产品风格参照，免费抄 DESIGN.md
- 干什么：真实产品网站的设计系统参考库（Beta，站方称 2,000+ 条：Linear、Vercel、Apple、Figma、Raycast 等），每条拆成配色角色、字体/字阶、间距、圆角、阴影、组件、Do/Don't，并生成一份给 AI agent 读的 DESIGN.md。本质是把某品牌视觉语言翻译成文本规则，不是组件库、不是规范、没有动效层。
- 链接：https://styles.refero.design/
- 免费/付费：**Styles 本体免费**，无账号可浏览、复制任意 DESIGN.md（另有 Tailwind v4 / CSS 变量 / design tokens 形式，格式源自 Google Stitch 开放 DESIGN.md 规范，不被锁定）。收费的是 Refero 主站截图/流程库（Pro 约 $10/月起），与 Styles 免费浏览是两回事，别混、别为它付费。
- 何时查：做新空间/落地页/宣传页想要某种具体气质、需要现成配色字体间距起点时。用法：按品牌或感觉（极简、深色、编辑风）搜一条，复制 DESIGN.md，明确「当规则用、保留我的内容结构、只借配色字体间距组件模式」，再过用户硬约束改。
- 注意：数值是归一化测量+人工解读，非品牌官方 token，保真不保证；有重复条目；字体常为商业字体只给免费替代；文件无许可证声明。借气质不抄品牌，整份套会与苹果中性底硬约束冲突，挑着借。动效仍走 scrolltide/UI Moments。

## 2. Landingfolio（landingfolio.com）——落地页区块灵感
- 干什么：落地页灵感库，约 961 个真实站点、4,652 个区块截图，按区块分类（Hero、定价、FAQ 等）；另有 Tailwind 组件库和 MCP 接口。
- 链接：https://www.landingfolio.com/
- 免费/付费：画廊免费看（每类最新约 40 个）；All Access Pass $49/年或 $59 一次性解锁全库下载、移动预览、MCP 更高额度。免费层够用，不付费；其 Tailwind 组件库多为 2021–2022 年旧货，别为组件付费。
- 何时查：真要做落地页/宣传页时查区块结构和排版节奏，治页面布局千篇一律。空间 UI 用不上。
- 注意：借区块结构不抄文案品牌；画廊质量不错且有更新，组件库过时只看不用。

## 3. navbar.gallery——导航栏灵感
- 干什么：只收导航栏，534 个真实站点导航，桌面+移动展开态双截图，按类型（static/dropdown/mega menu/full screen 等 8 类）和 118 个风格标签分类，每条有简评，有 llms.txt 对 agent 友好。只有截图无代码。
- 链接：https://navbar.gallery
- 免费/付费：免费浏览，无付费墙。
- 何时查：做网站顶栏/导航选型时。空间用的是悬浮玻璃页签栏，apple-design 已管，日常不用查。
- 注意：借类型和结构，导航文案和品牌元素不抄。

## 4. cta.gallery——CTA 区块灵感
- 干什么：只收 CTA 区块（注册、订阅、购买按钮/表单/弹窗/定价等类型），可按行业筛。
- 链接：https://cta.gallery
- 免费/付费：浏览免费；收费的是投稿方（模板上架、Logo 赞助），赞助位有标注，看的时候分清策展和广告。
- 何时查：做落地页转化区块、定价/订阅区时查布局。增量最低，interface-polish 和 scrolltide 已覆盖大半，偶尔查一次即可。
- 注意：2024-12 才注册的新站，规模未公布、策展深度不如前两个；借布局不抄文案，转化话术按用户克制高级的宣传偏好重写，不用微商风。

## 5. Scrolltide（scrolltide.co）——滚动动效灵感，已有独立 skill
- 干什么：3D 网站、电影级滚动动画的现成提示词/模板库，付费动画组件 prompt 库。
- 链接：https://www.scrolltide.co/ ；本机 skill：~/workspace/custom-skills/scrolltide/SKILL.md（已提炼设计语言，只借鉴不复制付费 prompt）
- 免费/付费：源站付费；日常用本机 scrolltide skill 即可，不必回源站、不再付费。
- 何时查：要滚动叙事、物理隐喻、强动效组件概念时，先读本机 scrolltide skill；微交互灵感优先级仍是 UI Moments（animation-toolkit 内重点标注）高于 scrolltide。
- 注意：重动效不进长列表，iPad 性能硬约束优先；与 React Bits（animation-toolkit 备用组件库）同为强动效灵感，React Bits 给免费源码。

## 6. ThinkUI（thinkui.xyz）——付费参考库，仅备忘
- 干什么：托管的 MCP UI 参考库，配置 MCP 客户端+账号 Key 后可查真实产品界面截图/流程/设计决策、HTML/CSS 组件、动画 SVG 图标、字体图标集、36 个 UI 动画。核心价值是看别人怎么做，不是完整设计规范；组件图标不少来自公开素材库，付费买的是聚合检索和 MCP 接口便利。
- 链接：https://thinkui.xyz/
- 免费/付费：12 次免费调用无需绑卡，或 3 天试用；基础版 $7.99/月、Pro $15.99/月、终身 $152。**不作默认依赖、不单独建 skill、不付费**；同类真实产品参考 Refero Styles 免费可抄，优先用那个。
- 何时查：仅当需要真实产品流程证据（付费墙、定价页、设置页、空状态、数据表成熟产品怎么处理）且 Refero 查不到时，可考虑其 12 次免费调用，先验证 Muse 能否连接、返回质量，再决定，付费须用户拍板。
- 注意：截图多数只能研究参考不能照搬上线；动画与 UI Moments、Scrolltide 重叠。

## 选站速记
- 定新空间/页面气质、借配色字体间距 → Refero Styles 免费抄 DESIGN.md
- 落地页/宣传页区块排版 → Landingfolio（免费层）
- 网站导航栏选型 → navbar.gallery
- 注册/订阅/购买 CTA 区块 → cta.gallery
- 滚动动效/物理隐喻 → 本机 scrolltide skill；微交互 → UI Moments 优先
- 现成动效组件源码 → animation-toolkit 里的 React Bits
- 真实产品流程证据且免费源查不到 → ThinkUI 12 次免费调用备忘，先验证不付费
- 做完交付前 → interface-polish 体检
