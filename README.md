# 残骸防线 · Scrapline

![《残骸防线》高清主菜单实机画面](docs/showcase/cover.webp)

**每一块残骸，都是下一次反击。**

《残骸防线》是一款五线路机械塔防。击倒敌机只是开始。你要决定残骸留在哪、哪一排值得用火焰点燃、该不该为了回收废料放弃一次连爆。

**试玩候选 `v0.9.0-rc.1`** · [网页试玩](https://jiamwei624.github.io/Scrapline/game/) · [Windows 下载](https://github.com/JiamWei624/Scrapline/releases/download/v0.9.0-rc.1/Scrapline_v0.9.0_RC_Windows.zip) · [预发布](https://github.com/JiamWei624/Scrapline/releases/tag/v0.9.0-rc.1) · [更新记录](CHANGELOG.md)

## 核心玩法

- **残骸连爆**。爆弹敌机落下危险品罐。点击已布置的火焰炮台点火，传播到附近炸弹。
- **跨线碎片**。金属既能堵住敌机，也会挡住己方钉弹。炸碎金属，斜飞的碎片可命中爆区之外。
- **磁力搬运与废料回收**。机械臂改变残骸位置，回收机把战场残骸转成新的防御预算。
- **首领反制**。吞铁巨兽吞下炸弹后短暂过载，此时点火可引发内爆。

三个主题章节、十二个主线工段、六种设备、八种机械敌人及首领。十二关均可挑战同局三星。另有六项机械挑战与可以存档重播的自由工坊。

| 主线：危险品运输区 | 首领：失控机械工厂 |
| --- | --- |
| ![第二章真实战斗](docs/showcase/chapter-2.webp) | ![第三章真实首领关](docs/showcase/chapter-3.webp) |

## 实机视频

以下两段录像为 Godot 实机采集。

- [五连爆与三星 · 55 秒](https://jiamwei624.github.io/Scrapline/media/scrapline-campaign.mp4)
- [跨线碎片、磁力搬运与首领反制 · 25 秒](https://jiamwei624.github.io/Scrapline/media/scrapline-mechanics.mp4)

## 操作

| 输入 | 动作 |
| --- | --- |
| 左键 | 选设备卡，点击空位安装，或操作已建主动设备 |
| 右键 | 取消选取 |
| W | 选扳手，确认后无退款拆除 |
| Esc | 暂停或继续 |
| 设置页全屏 | 切换全屏显示 |

Windows 解压后运行 `Scrapline.exe`。Web 包解压后用 HTTP 或 HTTPS 打开 `index.html`。首次游玩建议先进入操作训练，再试「隔山打铁」和「磁力大师」。

## 开发与验证

Godot 4.7.2 Stable、GDScript、Compatibility。Windows 和 Web 共用战斗逻辑，游戏本身离线运行。

制作过程中，Codex 辅助实现与审阅、构造回放、读取性能数据和整理发行。挑战目标依据有效伤害与实际残骸行为判定。依据点火时机难读的问题迭代了挑战准备页和真实落点提示。双平台同输入回放核对 4,483 个结果字段，覆盖十二关三星和自然失败、六项挑战成败、工坊双路碎片。真人体验与听感尚待单独验收。

[已知限制](KNOWN_ISSUES.md) · [后续方向](ROADMAP.md) · [优化清单](OPTIMIZATION_BACKLOG.md)

## 素材与许可

游戏包含项目原创美术及原创合成音频。Godot 引擎及其第三方组件、Noto CJK、Fusion Pixel 及其上游字体的许可与来源随试玩包分发。本仓库提供公开试玩与作品说明。第三方组件许可见[作品页](https://jiamwei624.github.io/Scrapline/licenses/)。
