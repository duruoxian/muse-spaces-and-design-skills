---
name: design
description: 设计 skill：空间/页面/落地页/宣传页视觉设计，长相规矩灵感一站——苹果中性底、Liquid Glass 液态玻璃材料透镜膨胀、HIG 要点、Scrolltide 物理隐喻滚动动效、Refero/Landingfolio/navbar/cta/ThinkUI 灵感站索引。
---

# 设计（design）

2026-12-19 整合去臃肿：原 liquid-glass（长相）、scrolltide（动效灵感）、design-inspiration（灵感站索引）合并为本 skill；apple-design 只保留与空间相关的 HIG 要点并入（见「HIG 要点」），原 apple-design 整仓为上游参考、已归档在 `~/workspace/custom-skills/apple-design-archived/`，需要查 HIG 原文页时去那里读 `references/hig/<page>.md`，日常不加载。旧目录 liquid-glass-archived / scrolltide-archived / design-inspiration-archived 同样保留备查，不再作为现行 skill。

## 三件套分工
- **design（本 skill）**：长相 + 规矩 + 灵感——苹果中性底、液态玻璃、HIG 要点、六个灵感站、Scrolltide 物理隐喻
- **animation-toolkit**：动画实现选型——Motion/Anime.js/Remotion/Lottie/Ola；⭐ UI Moments 用户重点标注（2026-12-19 原话「我挺喜欢的，给我把这个skill重点标注」），微交互优先参考，优先级高于 Scrolltide 找灵感；React Bits 备用现成组件库（MIT + Commons Clause，不能转售或再分发组件本身含移植版，只单点取用）
- **interface-polish**：交付前体检——状态完整性、布局不抖、同心圆角、触控、性能逐条审查，不改设计语言

## 用户硬约束（优先于一切来源默认，冲突时硬约束赢）
- 苹果中性底跟随系统深浅色（浅色灰白、深色纯黑），不用蓝紫橙彩色光晕底、不用 AI 三原色/蓝紫渐变
- 玻璃只在小表面（页签栏、工具栏、卡片、按钮、浮层），长列表零 backdrop-filter，防 iPad 闪退；玻璃摞玻璃、平坦纯色底贴玻璃、长文本/表单/大面积列表用玻璃底都禁止
- 选中高亮为内嵌圆角胶囊、柔和浅蓝（深色对应深蓝灰）；不许直角方块、不许纯黑胶囊
- 做减法：无重复统计、宽屏占满、分类分级折叠少划拉、命名用正式说法不照抄口语
- 简洁不等于全灰：保留柔和类别色、状态色克制；不要红色大框/红徽标/多余箭头；构成横排横滑、小占比合并成连贯圆角条，忌粗糙转动箭头与孤立细小色段
- 打开先显上次快照、后台刷新；文件预览真显示内容、顶部只留必要信息
- 删除用确认弹窗大按钮，删后条目立即消失（仪表盘删除必须先经用户确认）
- 手机、iPad、桌面三端一起自查；指出某端问题时自查三端不只修截图那处
- iPad/iPhone 手指触控优先：大点击区（≥44px）、手指滑动、无 hover/滚轮依赖、窗口缩放不卡
- 动效丝滑：弹簧曲线、原生帧率、reduced-motion 时静止；重动效只用展示型页面/单点控件，不进长列表与工具型空间
- 宣传物料高级克制极简留白，反感堆元素 AI 味、夸张微商风
- 交付文件 iPad/手机能直开（PNG/JPG/PDF/MP4，不给裸 SVG）

## 长相：Liquid Glass 材料与动效词汇
来源：https://liquidglass.onemorethink.dev/docs（用户指定）。一句话：玻璃不是半透明贴纸，是一块会折射背景的液体——边缘弯折、按压膨胀、相邻融化、动效全走弹簧物理。
- **折射是签名**：边缘（rim）把背后内容弯折/放大，越靠边越明显；backdrop-blur 只是保底，本体是 WebGL2 实时折射。背景必须有色彩/图片/动态可弯，否则撤掉玻璃改普通卡。一个画面一两块玻璃就够，玻璃是点缀不是底色。静止免费：只有弹簧在动时渲染，reduced-motion 时静止。
- 材料参数（原项目实测）：磨砂 blur 3px（可 0 清透）；着色浅色页白 85%、深色 rgb(40,40,40) 62%；透过玻璃饱和度 ×1.5；浅色玻璃无描边只靠阴影分离，深色白色描边约 1px、45% 不透明加极淡深色外线；边缘弯折带窄、贴边走（bezel 式）；按钮高度 32/40/48/64px，按钮 tint 默认 0.6。
- 动效词汇：按下**膨胀**（swell）松开回弹带过冲；**pull** 被指针拉动拉伸松手弹回；相邻玻璃靠近**融化**成一体（按钮组间距 10px 可互熔）；箭头/清除键**液滴**形收起熔回本体；Tabs 选中态是移动**透镜**、路过放大背景；Select 展开**拉颈断裂**；菜单/Popover 从按钮**生长**，Toast 浮出时页面微微倾斜。时长文字/状态切换约 400ms，quick 档 250ms。反馈靠形变（膨胀、拉伸、融化），不用变色代替。
- CSS 近似（无 WebGL）：`backdrop-filter: blur(3px) saturate(1.5)`（清透款可 blur 12–20px 换可见度）；浅色 `rgba(255,255,255,.85)` 级白 tint、控件可 .25–.4，深色 `rgba(40,40,40,.62)`；边缘高光 `box-shadow: inset 0 1px 0 rgba(255,255,255,.5), inset 0 -1px 0 rgba(255,255,255,.15)`，深色加 `border:1px solid rgba(255,255,255,.45)`；圆角偏大（3xl 起）；弹簧感曲线 `cubic-bezier(.34,1.56,.64,1)`，hover/active 用 scale 1.03–1.06 膨胀。
- 用原版组件：无 npm 包，`npx shadcn@latest add https://liquidglass.onemorethink.dev/r/<component>.json`；引擎文件逐字复制、只通过 props/class 定制；无 WebGL2 自动回落普通 CSS 不留空盒子。

## 规矩：HIG 要点（apple-design 并入部分）
上游参考：原 apple-design skill（dickwu/apple-design-skill，用户 2026-12-12 批准安装）整仓归档于 `~/workspace/custom-skills/apple-design-archived/`，含 123 页 HIG 原文 `references/hig/`、tokens、web-build、code-audit 等。以下只留与空间（Web App 式界面）相关的要点；要引 HIG 原文或做原生 App 审查时去归档目录读对应页，不凭记忆引用。
- 八原则作第一过滤：Purpose 有意义、Agency 用户自己做主可恢复、Responsibility 权限数据透明、Familiarity 符合平台惯例、Flexibility 适配尺寸输入能力、Simplicity 每元素挣得位置、Craft 细节完成、Delight 有人味但装饰不等于 delight。
- 无障碍：文字随系统缩放、大字号层级不塌；移动默认 17pt、最小 11pt，桌面默认 13pt、最小 10pt，小字不用细字重；对比度 ≤17pt 需 4.5:1、≥18pt 或粗体 3:1，按实际色值算不估；触控目标移动默认 44×44pt、最小 28×28pt，间距与尺寸同等重要；不只靠颜色传信息，图标按钮有文字标签，桌面键盘可达；动效可关、reduced-motion/降低透明度/增强对比都有答案。
- 导航与结构：顶层导航用页签栏（平板可转侧边栏），页签只导航不执行动作、不隐藏不禁用、标签尽量单词；当前视图动作放工具栏，关键动作突出、工具栏轻着色单色；重要搜索给主位置；Sheet 一次一个、可拖拽关闭、有 Done 之外的出口；内容尊重安全区与单手可达，重要控件中下部，支持滑动返回与行内滑动操作。
- 视觉：一个颜色一个含义，深浅色与增强对比都成立，不硬编码系统色值；字体少、字阶清、字重字号承载层级；对齐分组缩进显示层级，渐进披露优于密度，布局随可用空间而非设备名；图标同一视觉语言、与邻近文字字重匹配、矢量且有标签；玻璃/模糊只在悬浮功能层，永不进内容层。深浅色跟随系统、不做 App 内外观开关，用语义色。
- 交互反馈：加载立刻有东西出现、能继续操作、进度尽量确定；反馈在界面内不在弹窗，弹窗稀少、不启动就弹、不用在可撤销的常见动作；破坏性不可逆动作警告加取消，其余靠撤销；模态有明显出口、只做一个短任务；数据录入借系统能力、给选项少打字、动态校验、永不预填密码。
- 文案：标签说清会发生什么（「保存更改」不是「提交」），动作全程同名；大小写跟平台且一致。
- 品味自查：这个设计靠什么被记住？是不是模板（奶油底衬线陶土色、近黑酸绿、报纸式细线大标题等无理由默认）？结构是否编码信息（编号只给真序列）？大胆只花在一处、其余安静，品牌色留给主操作与状态？删掉一个配件——删不掉说明已够瘦。熟悉组件承载导航控件，身份活在颜色字体图像语气与少数定义性时刻。

## 灵感：Scrolltide 物理隐喻
来源：https://scrolltide.co/components（用户 2026-12-18 指定）。付费动画组件 prompt 库（162 个 React 组件各一条 prompt，Lifetime 标价 $299 站方自述），不是 npm 库。**只借鉴设计语言与组件概念自己实现，不复制付费 prompt 原文**；需要原版让用户决定是否购买。
- 强物理隐喻：普通控件做成有实物感的东西——气动管道上传、汽车收音机式单选、卷尺式滑杆、纸灯笼消息框、天气玻璃卡、纸张撕裂/揉皱、像素画开关。
- 动效词汇：指针跟随、拖拽、悬停形变、滚动驱动、弹簧/液体/粒子、玻璃折射、3D 旋转视差、raymarched 玻璃、dither 抖动。整体电影感/实验性展示站，不是企业级设计系统；站点外壳近黑底、薄荷绿小标题、胶囊筛选器、16–20px 大圆角预览卡。
- 分类代表：Button 20（Slide to Confirm、Taffy、Liquid Glass Button）、3D 33（Photo Globe、Image Tunnel、DNA Carousel）、Navigation 7（Glass Tabs、Morph Navbar）、Card 67（Holo Card、Wallet Stack、Tear Ticket）、Text 5、Input 14（Tube Upload、Tape Slider）、Loader 6、Background 10（Mesh Flow、Fluted Glass）。
- 平衡：重动效只进展示型页面/单点控件；微交互灵感优先级 UI Moments 高于 Scrolltide。站内：首页 https://www.scrolltide.co/ ｜ Components https://www.scrolltide.co/components ｜ Templates https://www.scrolltide.co/templates ｜ MCP https://www.scrolltide.co/mcp ｜ Pricing https://www.scrolltide.co/pricing

## 灵感：六站索引（用时去源站查，不整包复制）
通用规矩：**借结构不抄品牌文案**——只借配色角色、间距阶梯、区块结构、布局模式，不照抄品牌视觉识别、文案、Logo、截图上线，只能当起点不能 1:1 复刻。工具型空间以硬约束与三件套为准，灵感站主要服务新空间定气质、落地页、宣传页，场景不对口不硬套营销区块。先说清要解决什么再选站，不六站全逛。免费层够用就不付费、不注册、不接 MCP，真付费先报用户拍板。

1. **Refero Styles** https://styles.refero.design/ ——真实产品风格参照，免费抄 DESIGN.md。2,000+ 条（Linear/Vercel/Apple/Figma/Raycast 等）拆配色角色、字体字阶、间距、圆角、阴影、组件、Do/Don't 并生成 DESIGN.md。Styles 本体免费、无账号可浏览复制（另有 Tailwind v4/CSS 变量/tokens，格式源自 Google Stitch 开放规范）；收费的是 Refero 主站截图库（Pro 约 $10/月起），别混别付费。何时查：新空间/落地页想要具体气质、需要配色字体间距起点——搜一条复制 DESIGN.md，明说「当规则用、保留我的内容结构、只借配色字体间距组件模式」，再过硬约束。注意数值是归一化测量+人工解读非官方 token、有重复条目、商业字体只给免费替代、无动效层；整份套与苹果中性底冲突，挑着借。
2. **Landingfolio** https://www.landingfolio.com/ ——落地页区块灵感。约 961 站点、4,652 区块截图按区块分类。画廊免费（每类最新约 40 个），All Access $49/年或 $59 一次性不付费；其 Tailwind 组件库多为 2021–2022 旧货只看不用。何时查：真做落地页/宣传页查区块结构排版节奏；空间 UI 用不上。
3. **navbar.gallery** https://navbar.gallery ——导航栏灵感。534 个真实导航、桌面+移动展开双截图、8 类 118 风格标签、每条简评、有 llms.txt，只有截图无代码，免费无付费墙。何时查：网站顶栏选型；空间悬浮玻璃页签栏日常不用查。
4. **cta.gallery** https://cta.gallery ——CTA 区块灵感。注册/订阅/购买按钮表单弹窗定价等类型可按行业筛；浏览免费，收费的是投稿方、赞助位有标注要分清。2024-12 新站、策展浅，增量最低。何时查：落地页转化/定价区布局；话术按克制高级偏好重写不用微商风。
5. **Scrolltide** https://www.scrolltide.co/ ——滚动动效灵感，见上节。源站付费，日常用本节提炼即可不回源站不再付费；微交互仍 UI Moments 优先；与 React Bits 同为强动效灵感，React Bits 给免费源码。
6. **ThinkUI** https://thinkui.xyz/ ——付费 MCP 参考库，仅备忘。真实产品截图/流程/决策、组件、动画图标、36 个 UI 动画；12 次免费调用或 3 天试用，基础版 $7.99/月、Pro $15.99/月、终身 $152。**不作默认依赖、不付费**，同类 Refero 免费优先。仅当需要真实产品流程证据（付费墙/定价页/设置页/空状态/数据表）且 Refero 查不到时考虑免费调用，先验证再决定，付费须用户拍板；截图多数只能研究不能照搬上线。

## 选站速记
- 定气质、借配色字体间距 → Refero Styles 免费抄 DESIGN.md
- 落地页/宣传页区块排版 → Landingfolio 免费层
- 网站导航栏选型 → navbar.gallery
- 注册/订阅/购买 CTA → cta.gallery
- 滚动动效/物理隐喻 → 本 skill Scrolltide 节；微交互 → animation-toolkit 的 UI Moments 优先
- 现成动效组件源码 → animation-toolkit 的 React Bits 单点挑（守 Commons Clause 红线）
- 真实产品流程证据且免费源查不到 → ThinkUI 12 次免费调用备忘
- 做完交付前 → interface-polish 体检

## 查漏补回（2026-12-19 逐个对比归档原文后补入，不得再删）
归档原文仍在 `~/workspace/custom-skills/{apple-design,liquid-glass,scrolltide,design-inspiration}-archived/SKILL.archived.md`，本节把整合时未搬入的实质细节补回现行 skill；与上文重复处以本节数值为准补充。

### Liquid Glass 补回
- 来源沿革：2026-12-08 用户指定收进设计库，2026-12-18 转为 skill；原始记录 `~/workspace/design-library/liquid-glass.md`。
- tint 浅色白 85% 是为保证可读（早期 60%）；CSS 浅色款不描边、只用柔和外阴影，玻璃感靠角部高光而非边框。
- 原版组件例：`npx shadcn@latest add https://liquidglass.onemorethink.dev/r/card.json`（或 button）；引擎文件逐字复制、不改引擎常量，只通过 props/class 定制。

### Scrolltide 补回
- 性质细节：162 条 prompt 粘贴到 Claude/Cursor/v0 生成自包含组件；Yearly/Lifetime 方案（Lifetime $299 站方自述）；不是 npm 库，本页无 Tailwind/shadcn 安装命令。
- 站点外壳细节：近黑底、白/灰文字、薄荷绿小标题、胶囊筛选器与 CTA、16–20px 大圆角预览卡、细深色描边、三列卡片网格（动态预览→名称→分类→说明）。
- 字体：现代无衬线，大标题粗重字距紧；组件内部混用衬线/像素/等宽/超大展示字体制造反差。
- 分类代表补全：Button 另 Match Strike、Glow Ring Button；3D 另 Particle Globe、Depth Carousel；Navigation 另 Hover Tabs、File Tree；Card 另 Toast Stack、Spotlight Carousel、Liquid Carousel；Text 另 Petal Dissolve、Grid Warp；Input 另 Turtle Password、Cookie Frog；Loader 另 Zoetrope、Intro Loader；Background 另 Noise Blobs、Image Trail。
- 链接补全：Library/Templates 同为 https://www.scrolltide.co/templates ；另有 Shaders、Sections、UI、eBook、FAQ（URL 未逐一核实，不凭猜测拼 URL）。

### 六站索引补回
- Refero Styles 是 Beta；本质是品牌视觉语言文本规则，不是组件库、不是规范、没有动效层；DESIGN.md 文件无许可证声明。
- Landingfolio 分类例 Hero/定价/FAQ；另有 MCP 接口，All Access 解锁全库下载、移动预览、MCP 更高额度；画廊质量不错且有更新，组件库过时只看不用。
- navbar.gallery 类型例 static/dropdown/mega menu/full screen；借类型和结构，导航文案与品牌元素不抄。
- cta.gallery 收费方为模板上架、Logo 赞助；规模未公布；interface-polish 与 Scrolltide 已覆盖大半，偶尔查一次即可。
- ThinkUI 用法：配置 MCP 客户端+账号 Key 后查截图/流程/决策、HTML/CSS 组件、动画 SVG 图标、字体图标集；组件图标不少来自公开素材库，付费买的是聚合检索与 MCP 接口便利；12 次免费调用无需绑卡；先验证 Muse 能否连接及其返回质量；其动画与 UI Moments、Scrolltide 重叠。

### apple-design 补回：模式与归档路由（原文整仓在 apple-design-archived/）
- 四模式：Review 审查→下述审查流程；Improvement 改进/去模板味→改进模式；Build 新建 Web 屏→读归档 `references/web-build.md`；Translation 框架转译→读 `references/cross-platform.md`。适用原生 Apple App，原则可译到 Flutter/React Native/Tauri/Electron；译词汇不稀释原则。Web/Android-only 只用原则与基础（无障碍/颜色/字体/布局/文案），不用 Apple 平台惯例，并说明哪些适用。
- 归档文件索引：`references/hig/liquid-glass.md` 策展玻璃指南+审查清单+Flutter/Tauri/Electron/RN 转译；`references/cross-platform.md` 框架术语与惯例；`references/code-audit.md` 代码搜查（手绘 Apple Pay、玻璃误用、iPhone Duo 适配阻碍，含引用与替换）；`references/heritage.md` 1980–2014 旧指南策展（解释为何存在，永不覆盖现行页）；`references/tokens.md` 全部数值及来源类别与核查日期（字阶/对比度下限/控件尺寸/样式表 token）；`references/web-build.md` 新建 HTML/CSS 步骤与交付；`references/pt-br-copy.md` 巴西葡语 UI 文案（与用户中文场景不相关，保留索引不加载）；`assets/apple-style.css`+`assets/exemplo.html` 深浅色 Web token/组件与示例屏；`references/hig/<page>.md` 123 页 HIG 原文（平台标题已按设备类重标，tvOS/visionOS/watchOS 专属节省略）；`references/hig-lookup.md` 页面一句话摘要/Apple 最后修改日期/未收页面及原因；`scripts/contrast.mjs` WCAG 对比度与 token 表检查（无依赖）；`scripts/check-refs.mjs` 路径与 `file.md › Heading` 引用校验；`scripts/pull-hig.mjs` 从 Apple 站重生成（审查不需要）；`evals/` 16 条葡语评测 prompt。
- 引用规矩：**先读后引**，不凭记忆审查（Apple 2026-06 改 15 页、09 重写 layout、10 更新 widgets/live-activities）；每审查加载约 8–12 文件、永不整目录；引用写 `buttons.md › Style` 式文件+标题，无参考覆盖就明说自有判断；引 Apple 原文每引 <15 词、其余转述，不整段粘贴。若 hig/ 页缺失：用已知指南+随附文件，仍按页名+标题标注、自有措辞，仅在手边有原文时引号，并声明引用未经页文核对，关键措辞/近期变更可提议查 Apple 现行页。
- 常加载：`accessibility.md`、`layout.md`、`typography.md`、`color.md` + 平台 `designing-for-ios.md`/`designing-for-macos.md`；非 SwiftUI/UIKit/AppKit 再加 `cross-platform.md`。
- 按屏加载：页签/侧边/分栏/返回→tab-bars/sidebars/split-views/toolbars；按钮/菜单→buttons/menus/context-menus/pop-up-buttons/pull-down-buttons；Sheet/弹窗→modality/sheets/alerts/action-sheets/popovers；表单→entering-data/text-fields/pickers/toggles/virtual-keyboards；列表/卡片→lists-and-tables/collections/labels/scroll-views；搜索→searching/search-fields；玻璃→liquid-glass/materials；深色→dark-mode；图标→icons/sf-symbols/app-icons；动效触感→motion/playing-haptics；加载错误空态→loading/feedback/progress-indicators/writing；首启登录权限→onboarding/launching/managing-accounts/privacy/sign-in-with-apple；设置→settings；桌面窗口键盘指针→windows/the-menu-bar/keyboards/pointing-devices/focus-and-selection；iPhone Duo→designing-for-iphone-duo/split-views/toolbars/tab-bars；通知小组件→notifications/managing-notifications/widgets/live-activities；图表→charting-data/charts；结账 Apple Pay→apple-pay/buttons；AI→generative-ai/machine-learning；品牌→branding/design-principles。（均在归档 references/hig/ 下，.md 后缀。）
- 全页分类索引：Getting started（design-principles/designing-for-ios/ipados/macos/games/iphone-duo）；Foundations（accessibility/app-icons/branding/color/dark-mode/icons/images/inclusion/layout/materials/motion/privacy/right-to-left/sf-symbols/typography/writing）；Patterns（charting-data/collaboration-and-sharing/drag-and-drop/entering-data/feedback/file-management/going-full-screen/launching/live-viewing-apps/loading/managing-accounts/managing-notifications/modality/multitasking/offering-help/onboarding/playing-audio/haptics/video/printing/ratings-and-reviews/searching/settings/undo-and-redo）；Components Content（charts/image-views/text-views/web-views）、Layout（boxes/collections/column-views/disclosure-controls/labels/lists-and-tables/outline-views/split-views/tab-views）、Menus（activity-views/buttons/context-menus/dock-menus/edit-menus/home-screen-quick-actions/menus/pop-up/pull-down-buttons/the-menu-bar/toolbars）、Navigation（path-controls/search-fields/sidebars/tab-bars/token-fields）、Presentation（action-sheets/alerts/page-controls/panels/popovers/scroll-views/sheets/windows）、Selection（color-wells/combo-boxes/image-wells/pickers/segmented-controls/sliders/steppers/text-fields/toggles/virtual-keyboards）、Status（gauges/progress-indicators/rating-indicators）、System（app-shortcuts/controls/live-activities/notifications/snippets/status-bars/widgets）；Inputs（apple-pencil-and-scribble/focus-and-selection/game-controls/gestures/gyro-and-accelerometer/keyboards/pointing-devices）；Technologies（airplay/app-clips/apple-in-app-purchase/apple-pay/augmented-reality/generative-ai/icloud/machine-learning/maps/nfc/sign-in-with-apple/siri/voiceover）；Curated（liquid-glass）。找含某词的页：`grep -ril "size class" references/hig`（在归档目录内）。
- 八原则提问：Purpose 这屏为何存在、设计是否服务它；Agency 能否探索/跳过/恢复；Responsibility 权限数据意图是否透明；Familiarity 是否合平台惯例且一致；Flexibility 尺寸输入字号能力是否适配；Simplicity 每元素是否挣得位置；Craft 间距对齐文案动画是否完成；Delight 是否有人味且对味（装饰≠delight）。八原则是 1987 年以来隐喻/直接操纵/一致性/用户控制/反馈/宽恕/感知稳定/审美完整/无模式的最新表述；无现行页能命名问题或两页冲突时读 heritage.md 旧表述（如四一致性问题、可接受模式清单），先引现行页并标注历史规则。

### apple-design 补回：审查流程与五镜头遗漏细节
- Step1 定上下文：平台+框架、App 类别+受众、工件（截图/稿/代码/描述）及能验/不能验什么（对比度按 hex 算不从 JPEG 估）、设计论点一句话（这屏唯一任务+最特征之处，无答案记 Craft、工件看不出记为限制不记发现）、用户目标（全审/具体担忧/改进方向）。能推断就推断，仅答案改变审查时才问。截图只支撑布局层级文案；对比度尺寸需真值，能采样才估并标注。
- 镜头1 补数值：桌面控件默认 28×28pt、最小 20×20pt（移动默认 44、最小 28 见上文）；动效可选且永不独载含义。
- 镜头2 移动补：页签少、避免溢出 More 页签、填充符号优先；工具栏溢出收 More 菜单；重要搜索可搜索页签或空间够时底部字段；Sheet 可调大小时有抓手、中档 detent 渐进披露；iPhone Duo 侧栏跟系统顺序。桌面补：每命令可达菜单栏（含每工具栏项）、尊重标准快捷键且自定义少；窗口流畅缩放、用系统窗口控件与外观、关键信息永不放底栏；侧栏至多两级、可隐藏、底部不放关键动作；设置在 App 菜单下固定工具栏设置窗、放通用低频项；一切可交互有指针反馈、hover 态、舒适命中区。
- 镜头3 补：动效有目的、短、可取消、高频交互少用。品味补：刻意安静的工具可以是对的、是则明说；模板三脸（奶油底高对比衬线陶土色／近黑酸绿或朱红／报纸细线零圆角密栏）及大数字压小标签渐变 hero、非序列内容 01/02/03 标记；字体是否载个性（系统字管导航控件，品牌活在展示字/内容/时刻）；品牌色留主操作与状态或移入内容层、Logo 不重复；改版组件保留熟悉尺寸位置行为。
- 镜头4 补：弹窗直接、不启动弹、不用在可撤销常见动作、除纯信息外永不默认 OK。
- 镜头5 补：动作全程同名（Publish→Published）；大小写 Apple 按钮菜单标题用 Title 式、Material 用句式，混用即发现；错误说清错什么怎么修、用界面语气不道歉；空屏邀请下一步；命名来自用户可控可认之物非系统构造；无术语无填充、一元素一任务。
- Step4 报告格式：`## Design review: <name>` → Summary（2–3 句+总评 Excellent/Good/Needs work/Critical issues+论点+被记住之物或缺失）→ Critical（What/Why 引页标题短引/Fix 具体改法）→ Improvements（同式+High/Medium/Low）→ Craft notes → What works（具体到能活过下轮）→ Platform notes。只含内容节，Summary 必有；无 Critical/High 则短审（Summary+What works+至多几条 Improvements）。严重度：Critical 无障碍失败/某些设备字号不可用/惯例破坏致困惑；High 真摩擦/对比可读差/平台异物感/无观点模板；Medium 次优模式/漏系统组件/小不一致；Low 打磨边缘。总评：有 Critical→Critical issues；多 High→Needs work；无 Critical 至多两 High→Good；无 Medium 以上且有观点→Excellent。引用式：`tab-bars.md › Best practices`: "Use a tab bar to support navigation, not to provide actions."

### apple-design 补回：专项模式、改进模式、新建与工作规矩
- 专项：App 图标（app-icons/icons，分层构图、边缘清、居中、填充重叠形、无字除非必需、不复制 UI、深色/染色版由浅版生）；无障碍审计（accessibility/voiceover/typography/color/motion，走完镜头1+读屏顺序标签、纯键盘、Switch Control、字幕、音频的触感/视觉替身）；深色（dark-mode/color/materials，语义色、柔和白、双外观测、图标图片查、无 App 内开关）；Liquid Glass（liquid-glass/materials/color+相关组件页，用策展清单，有代码加 code-audit；触发词 Liquid Glass/glassmorphism/frosted/blur/半透明栏）；Apple Pay（apple-pay/buttons/code-audit，非 Apple API 绘制按钮、非未改官方标记、用 Apple Logo 代替 Apple 字、文字选项与 Logo 并列均为 Critical，App Store 审核 4.9 拒，含 App 打开的 Web 结账）；代码审计（code-audit.md 搜查逐读、引 path:line，五镜头仍适用）；导航结构（tab-bars/sidebars/split-views/toolbars/searching/layout，画层级、数页签层级、每区可达、当前位置恒可见、Duo 宽度合理转换）；iPhone Duo（designing-for-iphone-duo/split-views/toolbars/tab-bars，外屏/内屏/半折/Split View 逐规走，先固定宽度冒充 size class、双屏功能差、栏偏离系统位、关键内容压折痕/摄像头；系统组件自动适配，自定义靠框架或代码；有代码跑 code-audit Duo 表）；首启权限（onboarding/launching/managing-accounts/privacy，秒启、以用代教、延迟登录、情境中请求权限且目的串诚实、永不启动打广告）；表单（entering-data/text-fields/pickers/toggles/virtual-keyboards/keyboards，对键盘类型、字段内提示、动态校验、合理 Tab 序、选项代打字）；生成式 AI（generative-ai/machine-learning，披露、预期、控制、精修回退、幻觉意识、不可逆前许可、功能关时优雅）；小组件/Live Activities（widgets/live-activities/notifications，一瞥可读非仅入口、每渲染模式外观全彩/强调/鲜艳/浅深清染色、StandBy 可移除背景、CarPlay/家庭视图、每 Live Activity 呈现、紧凑极简合 28pt 圆如横屏 Dynamic Island 受限）；复古（heritage/branding+常加载，触发 retro Mac/classic Mac OS/System 7/Platinum/Aqua/skeuomorphic/NeXTSTEP/old iOS look，年代是品牌层、导航控件无障碍底线保持现行，标出误抄的已 superseded 模式）；单组件（读其页按最佳实践与平台节审）。
- 改进模式六步：1 扎根主题（产品/受众/这屏唯一任务，视觉世界取自主题材料工件行话与已知品牌）；2 先规划紧凑 token（颜色 4–6 命名 hex 带角色 surface/content/accent/signal+深浅变体+对表面对比度；字体展示克制+正文+数据 utility，正文不低于平台最小并示字阶；布局一句话+紧凑/常规宽 ASCII 线框；签名元素及为何属此产品；动效一个编排时刻或无）；3 提案前自批（同简报换产品也会这样吗？是则默认、改并说改什么为何；已具体则明说保留；查平台导航控件仍系统组件惯例）；4 具体改法（确切颜色对比度、确切字式、替代自定义的系统组件名、要设属性，如正文 #999999→#595959 白底 7.0:1）；5 顺序无障碍→惯例→品味→打磨；6 再批（找一可删物、无则明说；质量底线最小宽响应、桌面可见键盘焦点、reduced motion/transparency、最大字号可活）。
- 新建 Web 屏：先读归档 web-build.md（步骤/每类屏加载参考/检查/交付），五镜头同样适用，Apple 决策引页、自有选择标建议，交付前跑 web-build.md › Verify 对比度检查并报结果。
- 语言：审查用用户语言写；Apple 组件名保持英文；葡语用户首次给葡语 gloss、葡语 UI 文案读 pt-br-copy.md 并标建议（指南为英文）。
- 工作规矩：数字不形容词（12px #AAAAAA 白底 2.3:1 低于 4.5:1 胜过难读，测不了说需要什么）；引或标判断、永不编指南；说框架语（Flutter 说 BottomNavigationBar 不说 UITabBarController）；指南撞业务需求时命名取舍再推荐；审流程不只审屏；不过度批评（强设计短审并说强在哪，不凑二十条）；不抹平个性（指南使可用非同质，改到与模板无别即过头）；短引（Apple 原文每引 <15 词）；重复 tokens.md 数值时声明来源类别（Apple 原文/计算/skill 建议/此处不可验）。
