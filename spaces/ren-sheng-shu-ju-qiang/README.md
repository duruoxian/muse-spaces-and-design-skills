# 人生数据墙（重建规格）

Apple 风格的个人日常记录空间：小事、心情、完成的事、突发奇想，按天聚合，热力图点亮日子。适配 iPhone / iPad / Windows，触控优先。

## 数据模型

一条记录：`id, day (YYYY-MM-DD), occurred_at, type (moment|mood|done|idea), content, mood (1-5, 可空), tags[], image (可空), source (chat|manual), timezone`

导出数据见 `entries.json`（24 条，2026-12-14 至 2026-12-23；2 条原有照片，照片未随仓库分发）。

## Actions（原空间发布）

- `add_entry` 记一条：type、content、mood 可选、image_base64 可选、occurred_at 可选
- `list_entries` 列记录，最新在前，可按 type / search / from_day / to_day 筛
- `update_entry` 改一条
- `delete_entry` 删一条（删前须用户确认）
- `set_entry_image` 给记录挂照片
- `stats` 总览：今日/本周条数、连续天数、今年点亮天数、近30天平均心情、各类型条数
- `sync_entries` 增量同步（version）

## 交互规格（验收过的版本）

- 手机首屏做减法：大标题、年份、最近两个月热力图、日子列表；无图例/提示/重复计数堆叠
- 月份左右滑，默认停最新月；慢滑液态玻璃透镜跟手形变，快扫翻月
- 手势意图仲裁：竖滑下滑水滴不冒；按住约 180ms 水滴长出并锁页；轻点直达；横扫翻月；禁长按系统菜单
- 水滴单层液态玻璃，不要圆圈套圆圈
- 日子列表 1:1 跟手加惯性：慢滑慢动、快滑快动，无强制吸附
- iOS 原生搜索；分类胶囊 Q 弹弹簧；「记一笔」原生上滑 sheet；无重复记一笔按钮
- 点按不显方形焦点框；键盘焦点环跟随圆角，圆按钮圆环、胶囊胶囊环
- 打开先显快照/骨架，后台刷新；细圆角半透明滚动条
- 有照片的日子直接显示照片，点开放大看文字和图片

## 使用规矩（原作者）

用户随口讲的小事主动记入，不必等点名；每天都要有记录，没讲时每晚回顾补记；只记值得留下的，一天 1-4 条，宁缺毋滥，不编造。

## 重建步骤（给 Muse）

1. 用 artifact.create_web_fullstack 建空间「人生数据墙」，按上面数据模型与 actions 实现
2. UI 按交互规格做，先读 `skills/design` 与 `skills/animation-toolkit`，交付前过 `skills/interface-polish`
3. 问用户是否导入 `entries.json` 示例记录，还是空墙开始
4. 三端自查：手机 / iPad / 桌面，手势与焦点框重点验
