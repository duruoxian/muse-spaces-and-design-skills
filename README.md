# Muse Spaces and Design Skills

人生数据墙、仪表盘两个 Muse 空间的数据与重建说明，加上 design / animation-toolkit / interface-polish 设计技能三件套（及归档原文）。别的 Muse 拿到这个仓库链接就能照着装。

## 一键安装（给你的 Muse）

把下面这段连同仓库链接一起发给你的 Muse：

```text
请从这个 GitHub 仓库安装：https://github.com/duruoxian/muse-spaces-and-design-skills
1. 克隆仓库到 ~/workspace/muse-spaces-and-design-skills
2. 把 skills/design、skills/animation-toolkit、skills/interface-polish 复制到 ~/workspace/custom-skills/ 下（同名已存在先备份，不要覆盖丢失）
3. 按 spaces/ren-sheng-shu-ju-qiang/README.md 重建「人生数据墙」空间，可选择导入 entries.json 里的示例记录或从空墙开始
4. 按 spaces/yi-biao-pan/README.md 重建「仪表盘」空间
5. 装完验证：三个 skill 能被 skill_search 搜到，两个空间能打开，汇报结果
不要把仓库里的个人记录当成我的记录，除非我明确说导入。
```

## 手动安装

前置：Muse（能建空间、能用自定义技能），Git。

```bash
git clone https://github.com/duruoxian/muse-spaces-and-design-skills.git ~/workspace/muse-spaces-and-design-skills
mkdir -p ~/workspace/custom-skills
cp -R ~/workspace/muse-spaces-and-design-skills/skills/design ~/workspace/custom-skills/
cp -R ~/workspace/muse-spaces-and-design-skills/skills/animation-toolkit ~/workspace/custom-skills/
cp -R ~/workspace/muse-spaces-and-design-skills/skills/interface-polish ~/workspace/custom-skills/
```

归档原文在 `skills-archived/`（apple-design、liquid-glass、scrolltide、design-inspiration），是整合前的整份原文，默认不用装，需要时再看。

## 空间重建

空间是 Muse 全栈空间，源码不在本仓库（Muse 空间源码不对外导出）。本仓库给的是：导出数据、功能与交互规格、数据模型和 actions 清单。你的 Muse 照规格用 artifact 工具重建即可：

- 人生数据墙：见 `spaces/ren-sheng-shu-ju-qiang/README.md`，数据 `entries.json`
- 仪表盘：见 `spaces/yi-biao-pan/README.md`，脱敏汇总 `dashboard-summary.json`

## 内容清单

| 路径 | 内容 |
|---|---|
| `skills/design/` | 设计技能：苹果中性底、液态玻璃、动效灵感、HIG 要点 |
| `skills/animation-toolkit/` | 动画工具箱，UI Moments 微交互星标重点 |
| `skills/interface-polish/` | 交付前界面体检 |
| `skills-archived/` | 整合前四份原文归档 |
| `spaces/ren-sheng-shu-ju-qiang/` | 人生数据墙规格 + 24 条导出记录（照片未含） |
| `spaces/yi-biao-pan/` | 仪表盘规格 + 脱敏汇总 |

## 隐私说明

公开仓库。已去除：全部密钥、token、密码、账号邮箱、绝对路径、文件标题、记忆内容。保留的个人数据：人生数据墙 24 条记录文字（作者本人选择公开），仪表盘的分类计数与存储汇总。照片未包含。
