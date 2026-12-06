# 脚本用法与示例

在 CustomNPCs 的 **NPC 脚本标签**中启用 ECMAScript，将示例粘贴到接收对应事件的脚本里。已有同名回调时，把操作合并进原函数。下面的示例使用两个 Forge v1.0.2 分支共有的入口。

| 对象 | 常用操作 |
| --- | --- |
| `event.npc.ai.getStealth()` | 取得当前 NPC 的潜行接口。可以配置感知、读取玩家警觉值、发出诱饵线索。 |
| `stealth.getSettings()` | 取出配置副本。批量修改后用 `stealth.setSettings(config)` 应用。 |
| `event.npc` | NPC 本体。通过 `isFakeAlive()` 和 `setFakeAlive(value)` 读写脚本尸体标记。 |
| 模组回调的 `event` | 读取该次变化的字段。视觉回调可读 `stage`、`entering`、`awareness` 和 `reason`。 |

[打开可搜索的脚本 API 文档](https://sweda666.github.io/CNPC-Stealth/api/) · [Forge 1.12.2 API 源码](https://github.com/Sweda666/CNPC-Stealth/tree/forge-1.12.2/src/main/java/cn/cnpcstealth/api) · [Forge 1.20.1 API 源码](https://github.com/Sweda666/CNPC-Stealth/tree/forge-1.20.1/src/main/java/cn/cnpcstealth/api)

API 站基于 Forge 1.12.2 开发快照。查找方法和回调可以使用页面顶部搜索。核对 v1.0.2 的签名时参考对应 Forge 分支源码。

## 初始化守卫的视觉配置

在 `init` 中一次应用距离、角度和总开关。示例会在每次 NPC 初始化时应用这些值。

```javascript
function init(event) {
    var stealth = event.npc.ai.getStealth();
    var config = stealth.getSettings();
    config.setEnabled(true);
    config.setDistance(18);
    config.setAngle(100);
    stealth.setSettings(config);
}
```

距离单位是格，角度单位是度。在有玩家的事件里，可用 `stealth.getAwareness(event.player)` 读取该玩家的警觉点数，用 `stealth.getStage(event.player)` 读取其阶段。`stealth.getNpcStage()` 读取包含尸体警惕下限的 NPC 整体阶段。

## 记录视觉阶段变化

```javascript
function stealthStageChanged(event) {
    var direction = event.entering ? "进入" : "退出";
    print(event.playerUUID + " " + direction + "阶段 " + event.stage
        + "，警觉点数=" + event.awareness + "，原因=" + event.reason);
}
```

跨过多个阶段时，每个边界各触发一次。`event.player` 在玩家离线等情况下可以是 `null`，需要玩家对象时先判空。

| 用途 | 回调名称 |
| --- | --- |
| 视觉阶段 | `stealthStageChanged`，也可用 `stealthStage0Enter` / `stealthStage0Exit` 等单阶段回调。 |
| 尸体警惕 | `stealthVigilanceChanged`、`stealthVigilanceEnter`、`stealthVigilanceExit`。 |
| 听到声音 | `stealthNoiseHeard`。可通过事件读取 `category`、`sourceId` 和 `intensity`。匿名声音的 `source` 可以是 `null`。 |
| 听觉阶段与调查 | `stealthHearingStageChanged`、`stealthHearingInvestigationStart`、`stealthHearingInvestigationEnd`、`stealthHearingTargetChanged`。 |

## 互动时发出诱饵声

将脚本放到用作触发器的 NPC 身上。互动时在这个 NPC 的位置产生一次匿名 `decoy` 线索。附近守卫需启用声音警觉并接收匿名声音，调查仍取决于距离、强度、隔音和筛选。

```javascript
function interact(event) {
    var npc = event.npc;
    var stealth = npc.ai.getStealth();
    stealth.emitNoise(npc.getX(), npc.getY(), npc.getZ(), "decoy", 2.0);
}
```

`emitNoise(x, y, z, category, volume)` 的坐标使用世界坐标，`volume` 是正数，控制线索强度。若玩家也需要听到音效，可以另外通过 CustomNPCs 的世界音效接口播放。

## 制作可恢复的脚本尸体

将这段互动脚本放到扮演尸体的 NPC 身上，附近安排一名开启尸体警觉的同阵营守卫。第一次互动标记为尸体线索，第二次互动恢复。

```javascript
function interact(event) {
    var npc = event.npc;
    var aliveForStealth = !npc.isFakeAlive();
    npc.setFakeAlive(aliveForStealth);
}
```

默认 `fakeAlive` 为 `true`，设为 `false` 后，存活 NPC 可作为尸体线索。该标记会保存。守卫已触发的警惕会按剩余时间继续，倒地动画、停步和恢复动作可按地图需要另行编排。
