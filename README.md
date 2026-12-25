# Wisp 1.1.2

下载：[Wisp-1.1.2.zip](https://github.com/Caesar1486/Wisp/releases/latest)

适用核心：Nukkit-MOT 2026-12-25 快照（api 1.0.0 / 1.0.9 / 1.0.13 / 1.0.14 / 1.0.15）

## 功能
- 手持/副手携带发光物品时，产生跟随玩家移动的光源
- 副手槽 GUI 设置、空手右键自动使用、副手放火把自动照明

## 命令
| 命令 | 说明 |
|---|---|
| `/wisp on` / `off` / `toggle` | 开关移动光源 |
| `/wisp gui` | 打开副手/光源设置 GUI |
| `/wisp clear` | 清除当前光源 |
| `/wisp status` | 查看当前状态 |

别名：`/light`、`/sidearm`　权限：`wisp.admin`（默认 OP）

## 安装
1. 把 `Wisp-1.1.2.jar` 放进服务端 `plugins/`
2. 重启服务端，日志出现 `Enabling Wisp v1.1.2`
3. 按需修改 `plugins/Wisp/config.yml`（`default-enabled`、`light-level`、`radius`、`tick-interval`、`worlds`），改完重启

## 更新记录

### 1.1.2
1. 适配 Nukkit-MOT 2026-12-25 快照（git-9f7f41f），重新编译并通过服务端启动验证

### 1.1.1
1. 修复跨维度/换世界后旧世界残留幽灵光源
2. 修复区块卸载、玩家死亡、退出后的残留光源

## 已知限制
- 依赖服务端方块更新，大量玩家同时移动会增加区块更新压力
- 不改变客户端光照渲染逻辑，只做光源方块的放置与回收
