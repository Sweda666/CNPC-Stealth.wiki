# 快速开始

## 安装

| Minecraft | Forge | CustomNPCs | Java | 模组下载 |
| --- | --- | --- | --- | --- |
| 1.12.2 | 14.23.5.2860 | CustomNPCs 1.12.2（05Jul20） | 8 | [Forge 1.12.2](https://github.com/Sweda666/CNPC-Stealth/releases/tag/forge-1.12.2-v1.0.2) |
| 1.20.1 | 47.4.20 或更高的 1.20.1 版本 | CustomNPCs GBPort Unofficial 1.20.1 | 17 | [Forge 1.20.1](https://github.com/Sweda666/CNPC-Stealth/releases/tag/forge-1.20.1-v1.0.2) |

将对应的 CustomNPCs 与 CNPC Stealth JAR 放入实例的 `mods` 目录。联机时给服务端和客户端安装相同版本的 CNPC Stealth。每个实例只选择与 Minecraft 版本对应的一个 CNPC Stealth JAR。

## 设置第一个守卫

1. 用 NPC 魔杖编辑 NPC，打开 **AI → 潜行警觉 → AI行为**。
2. 打开 **启用潜行 AI**，先保留默认的 **16 格**距离、**90°**视角和 **25 点/秒**基础警觉速度，点击右下角 **确认**。
3. 用生存模式玩家从 NPC 正前方靠近。选择会正常感知该玩家的阵营关系，先在无遮挡处观察眼睛图标和阶段变化，再躲到实墙后比较。
4. 需要循声调查时再开启 **声音警觉**。需要对同伴尸体作出反应时再开启 **尸体警觉**。两项各有独立开关。

没有出现预期行为时，重开编辑页确认保存成功，并检查距离、朝向、遮挡、玩家游戏模式及友好/中立过滤。需要确认战斗反应时，用敌对阵营测试。

[查看界面设置](https://github.com/Sweda666/CNPC-Stealth/wiki/Interface) · [了解视觉警觉](https://github.com/Sweda666/CNPC-Stealth/wiki/Vision)
