# 仪表盘（重建规格）

Muse 云电脑总览空间：概览、文件、清理、任务与服务四页。扫描工作区与记忆，给出存储构成、可清理项、定时任务和已连接服务状态。

脱敏汇总见 `dashboard-summary.json`（分类计数、存储汇总、服务名与状态；无路径、无账号、无文件标题、无记忆内容）。

## 功能规格

- 概览：存储构成横排横滑（小占比合并连贯圆角条）、分类计数不重复统计
- 文件：分类分级、长列表折叠、文件夹归类、新建文件夹（真实建在 ~/workspace/your_files/）、文件预览真显示内容（docx/pptx/xlsx 可预览）、顶部只留必要信息
- 清理：可清理项清单，删除前必须用户确认，删后条目立即消失；回收站可恢复
- 任务与服务：定时任务列表（启用/停用/立即运行须确认）、已连接服务状态
- 打开先显上次快照，后台刷新扫描；缩略图缓存；扫描分片增量更新不卡顿
- 删除确认大按钮；不要红色大框/红徽标/多余箭头；柔和彩色图标，简洁不等于全灰
- 点按不显方形焦点框；键盘焦点环跟随圆角；弹窗遮罩退出 Tab 顺序
- 手机 / iPad / 桌面三端适配，触控区至少 44px

## Actions（原空间发布，节选）

- `getdashboard` 最新扫描快照
- `requestrefresh` 刷新扫描（light/full）
- `getpreview` / `requestmedia` 文件预览
- `createfolder` / `assignfile` / `batchassign` 文件归类
- `creatediskfolder` 真实建文件夹
- `requestdelete` / `batchdelete` / `requestcleanup` / `requestrestore` / `undodelete` 删除与恢复（均须用户确认）
- `requestenabletask` / `requestdisabletask` / `requestruntask` 定时任务控制（须确认）
- `togglefavorite` 快速定位置顶
- `recordsearch` 搜索历史

## 重建步骤（给 Muse）

1. 用 artifact.create_web_fullstack 建空间「仪表盘」，实现扫描快照 + 四页
2. UI 先读 `skills/design`，交付前过 `skills/interface-polish`
3. 删除类动作一律先确认再执行，这是硬规矩
4. 三端自查后交付
