# Wisp

移动光源 + 副手槽。手持或副手拿着发光物品，光跟着玩家走；副手槽用 GUI 管理，空手右键自动使用。

原版的火把插在地上就不会动。Wisp 按固定间隔在玩家周围铺一圈隐形光源方块（ID 470）：玩家走动后旧的收掉、新的补上，只填空气格，不覆盖任何已有方块。光源位置按「玩家 → 世界 → 坐标」记账，跨维度、换世界先清旧世界，区块卸载、死亡、退出、关服同样走清理，不会在存档里留下幽灵光。

副手是另一块独立功能。`/wisp gui` 打开副手界面，物品放进去后空手右键即可使用：方块直接放置，食物直接吃掉。副手放着火把、灯笼、荧石这类发光物品时，移动光源自动点亮。

## English

**Wisp — dynamic light source and offhand slot for Nukkit-MOT.**

Light blocks are placed in an air-only box around each player and recycled as they move. Lights are tracked per player and per world, so dimension changes, chunk unloads, deaths and quits leave nothing behind. The offhand GUI stores one item that is used on empty-hand right click; glowing offhand items turn the light on automatically.

[![Release](https://img.shields.io/github/v/release/Caesar1486/Wisp)](https://github.com/Caesar1486/Wisp/releases)
![Nukkit-MOT](https://img.shields.io/badge/Nukkit--MOT-2026--12--25%20snapshot-blue)
![Java](https://img.shields.io/badge/Java-17%2B-orange)

## 安装

1. 把 `Wisp-1.1.2.jar` 放进服务端 `plugins/`
2. 重启服务端，日志出现 `Enabling Wisp v1.1.2`
3. 按需改 `plugins/Wisp/config.yml`，改完重启

Linux 服务端一条命令：

```bash
cd /path/to/server && curl -fL -o /tmp/Wisp.zip https://github.com/Caesar1486/Wisp/releases/latest/download/Wisp-1.1.2.zip && unzip -o /tmp/Wisp.zip '*.jar' -d plugins/ && rm /tmp/Wisp.zip
```

## 环境要求

| 项 | 要求 |
| --- | --- |
| 服务端 | Nukkit-MOT（2026-12-25 快照实测，git 9f7f41f） |
| plugin api | 1.0.0 / 1.0.9 / 1.0.13 / 1.0.14 / 1.0.15 |
| Java | 17+ |
| 前置 | 无 |

## 命令

| 命令 | 说明 |
| --- | --- |
| `/wisp on` / `off` / `toggle` | 开关移动光源 |
| `/wisp gui` | 打开副手设置界面 |
| `/wisp clear` | 清空副手 |
| `/wisp status` | 查看光源与副手状态 |

别名 `/light`、`/sidearm`，权限 `wisp.admin`（默认 OP）。

## 配置

文件在 `plugins/Wisp/config.yml`。

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `default-enabled` | `false` | 玩家上线时是否默认开灯 |
| `light-level` | `15` | 光源亮度，0–15 |
| `radius` | `3` | 光源水平半径，1–6；覆盖 (2r+1)² × 3 格，只填空气 |
| `tick-interval` | `10` | 刷新间隔（tick），最小 2 |
| `worlds` | `[]` | 生效世界，留空为全部 |

副手数据在 `plugins/Wisp/sidearm.yml`，插件自动维护，不用手改。

## 更新记录

### 1.1.2
1. 适配 Nukkit-MOT 2026-12-25 快照（git 9f7f41f），重新编译并实测启动

### 1.1.1
1. 光源按「世界 + 坐标」记录，换维度、换世界先清旧世界
2. 区块卸载、死亡、退出后不再残留光源

## 已知限制

- 依赖服务端方块更新，在线人数多时区块更新量随之上升
- 只做光源方块的放置与回收，不改变客户端的光照渲染
- 光源只放在空气格里，实体方块位置不会被替换

## 许可

闭源发布。下载的压缩包可自由用于自己的服务器，不要二次分发或转卖。