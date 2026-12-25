# Wisp

移动光源 + 副手槽。手持或副手拿着发光物品，光就跟着人走；服务端只给该玩家发假方块包，不动服务器里的世界。

2.0 换了做法：不再往世界里放光源方块。调度器每 5 tick 扫一遍在线玩家手里的东西，发现是 `light-items` 表里的发光物品，就按表里对应的亮度，向这个玩家的客户端发一个 `UpdateBlockPacket`——坐标是脚边最近的一格空气，方块 470（光方块），data 就是亮度。客户端那一格亮起来，服务端世界里还是空气：不写存档、不触发方块更新、关服重启也不会有幽灵光。

玩家走开一格时，先给旧坐标补一包空气，再把新位置的光方块包发过去；换维度、重生直接丢掉旧记录（客户端会整片重建）；区块重发（传送、重载）会把假光覆盖掉，所以监听 `DataPacketSendEvent` 里的 `LevelChunkPacket`，命中光所在的那一格就下一 tick 补发。假光只发给本人，别的玩家看不到，也不影响服务端光照和刷怪判定。

副手还是原来那套：`/wisp gui` 把背包里的物品放进副手，空手右键自动使用——方块放出去，食物吃掉。副手拿的是 `light-items` 表里的物品时，同样触发发光。

## English

**Wisp — dynamic light source and offhand slot for Nukkit-MOT, rendered with fake block packets.**

No block is ever written to the world. Every few ticks the plugin reads the item in the player's hand (and offhand), looks its light level up in `light-items`, and sends a single `UpdateBlockPacket` — light block 470, data = brightness — at the nearest air block by the player's feet. Moving sends one air packet at the old spot; dimension changes drop the state; chunk resends are caught via `DataPacketSendEvent` and the light is re-sent. The offhand GUI stores one item that is used on empty-hand right click.

[![Release](https://img.shields.io/github/v/release/Caesar1486/Wisp)](https://github.com/Caesar1486/Wisp/releases)
![Nukkit-MOT](https://img.shields.io/badge/Nukkit--MOT-2026--12--25%20snapshot-blue)
![Java](https://img.shields.io/badge/Java-17%2B-orange)

## 安装

1. 把 `Wisp-2.0.0.jar` 放进服务端 `plugins/`
2. 重启服务端，日志出现 `Enabling Wisp v2.0.0`
3. 按需改 `plugins/Wisp/config.yml`（`light-items` 亮度表、`tick-interval`、世界），改完重启

Linux 服务端一条命令：

```bash
cd /path/to/server && curl -fL -o /tmp/Wisp.zip https://github.com/Caesar1486/Wisp/releases/latest/download/Wisp-2.0.0.zip && unzip -o /tmp/Wisp.zip '*.jar' -d plugins/ && rm /tmp/Wisp.zip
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
| `/wisp on` / `off` / `toggle` | 自动发光总开关，默认开 |
| `/wisp gui` | 打开副手设置界面 |
| `/wisp clear` | 清空副手 |
| `/wisp status` | 查看开关、手持亮度、副手物品 |

别名 `/light`、`/sidearm`，权限 `wisp.admin`（默认 OP）。

## 配置

文件在 `plugins/Wisp/config.yml`。

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `light-items` | 火把 14、荧石 15、南瓜灯 15、信标 15、海晶灯 15、末地烛 14、光方块 15 | 物品 ID → 光照强度（1–15）。YAML 里数字键要加引号，如 `"50": 14` |
| `offhand-light` | `true` | 副手拿着发光物品时是否也发光 |
| `tick-interval` | `5` | 检测间隔（tick），最小 1 |
| `worlds` | `[]` | 生效世界，留空为全部 |

副手数据在 `plugins/Wisp/sidearm.yml`，插件自动维护，不用手改。

## 更新记录

### 2.0.0
1. 光源改为发假数据包（`UpdateBlockPacket`），不再 `setBlock` 写服务端世界
2. 手持发光物品即发光，亮度取 `light-items` 表里该物品对应的值，副手同样生效
3. 光方块的运行时 ID 按玩家客户端版本取（`GlobalBlockPalette.getOrCreateRuntimeId(player.getGameVersion(), …)`）
4. 区块重发后自动补发假光；换维度、死亡、退出清理旧记录
5. `/wisp on|off|toggle` 改为自动发光总开关，默认开

### 1.1.2
1. 适配 Nukkit-MOT 2026-12-25 快照（git 9f7f41f）

### 1.1.1
1. 光源按「世界 + 坐标」记录，换维度、换世界先清旧世界
2. 区块卸载、死亡、退出后不再残留光源

## 已知限制

- 假光只发给本人，别的玩家看不到
- 不改变服务端光照，刷怪等判定仍按原版（光方块只存在于客户端）
- 光方块只落在空气格：按脚、头、头顶、脚下一格依次找，全被占就不亮
- 很老协议的客户端（1.1.0 等 7 个版本）调色板里没有方块 470，会静默跳过

## 许可

闭源发布。下载的压缩包可自由用于自己的服务器，不要二次分发或转卖。