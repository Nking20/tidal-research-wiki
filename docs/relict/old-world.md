---
title: 旧世界探索
sidebar_position: 3
---

# 旧世界探索

旧世界 `relict:old_world` 的方块高度为 Y=0～255，海平面为 Y=63。维度有自己的地形、雾、光照和音乐。要找建筑、地下宝箱或刷怪点，请查[遗迹与战利品](./structures.md)。

## 群系

| 群系 | 注册 ID | 探索线索 |
| --- | --- | --- |
| 旧海洋 | `relict:old_ocean` | 横渡时可用经典船，单人乘坐。 |
| 旧平原 | `relict:old_plains` | 地势开阔，容易发现村庄和地表建筑。 |
| 远古平原 | `relict:ancient_plains` | 少见的小片缓坡，地表为六面绿色的远古草方块，下方是远古圆石。可见少量裸露基岩与浅坑。 |
| 旧沙漠 | `relict:old_desert` | 寻找沙漠神殿，进塔前准备挖掘工具。 |
| 旧山脉 | `relict:old_mountains` | 红龙可能出没，山地落差大。 |
| 旧森林 | `relict:old_forest` | 可采橡木，也可能遇到经典狼。 |
| 旧白桦林 | `relict:old_birch_forest` | 白桦原木用于林木收集进度，也有经典狼。 |
| 旧雪原 | `relict:old_snowy_plains` | 留意冰术师施法前的落冰预警。 |
| 旧河流 | `relict:old_river` | 可以沿河探索或当作返程地标。 |
| 雨林 | `relict:rainforest` | 保留旧式橡树生态，有独立到访进度。 |
| 经典丛林 | `relict:classic_jungle` | 可找丛林木、藤蔓、可可、西瓜和丛林神庙。 |
| 古老巨木树林 | `relict:indev_woods` | 旧森林中少见的大树群系。常见巨橡树的生成高度参数为 22～31 格，稀有古橡树为 32～72 格。古橡树有外伸根和高位树冠。 |

毒马铃薯田野等五个群系见[毒马铃薯地区](./poisonous-potato.md)。

雨林与经典丛林分别计入[旧世界进度](./progression.md)。要完成「同样潮湿，不同年代」，两处都要到访。

## 远古平原

远古平原取材于 2009 年早期 Minecraft 的草地世界。一片通常只有约 128～256 格宽，草地低起伏，浅坑露出下层远古圆石，偶尔可见裸露的基岩。在这片群系，植被只有稀疏的普通旧橡木树和蒲公英。远古草方块和远古圆石的原始贴图取自存档版本 `c0.0.11a` 的 `terrain.png`，两种方块均可采下作为建材。

远古平原会避开永夜之地、毒马铃薯地区、异常区块、边境之地和历史巨石柱群。既有区块保持原状，想寻找远古平原需要探索新生成的旧世界区域。

```mcfunction
/execute in relict:old_world run locate biome relict:ancient_plains
```

## 旧界地标地图

用八张原版或旧界纸围住一个指南针即可合成旧界地标地图（`relict:old_world_map`）。在旧世界第一次拿着空白地图右键，地图以当前位置为中心绑定，覆盖 **2048 × 2048 格**，每像素代表 16 格。首次展开会显示玩家周围已经加载的地形，手持地图继续走动能逐渐补全探索范围。中心在创建时固定。

地图会标记实际探索到的遗迹，每种地标使用专属像素图标。玩家位置与朝向也会显示，地图上没有地标名称或自定义基地标记。旧世界的相册门户可以自动留下相册图标。地图可用物品展示框展示，原有的共享复制机制仍可使用。

v91 之前制作的地图保留原来的 4096 × 4096 格范围、探索记录和地标坐标。新制地图采用 2048 格范围。

更多地标的具体 ID 见[遗迹与战利品](./structures.md#历史地标)。

## 坐标墙与边境之地

旧界复刻了沿 X、Z 轴延伸的旧黑曜石坐标墙。默认墙体的生成范围从原点向两侧延伸约 512 格。沿 X 或 Z 任一方向走到绝对坐标约 8192 格，可以见到边境之地地形。两项距离均可由[维度生成器设置](./compatibility.md#自定义旧世界地形)调整。

## 巨石柱群

巨石柱群（Monolith）是取材于早期 Infdev 和 Alpha 地形异常的罕见旧世界地貌。三到四根直壁巨石柱从周围低地升起，每根柱都有接近矩形的边缘、Y=127 的草顶和柱内水腔。生成会避开毒马铃薯区域、边境之地、坐标墙和主要遗迹。

有命令权限时，在旧世界用以下指令寻找最近的柱群。

```
/locate structure relict:monolith
```

在其他维度可执行以下指令。

```
/execute in relict:old_world run locate structure relict:monolith
```

它会在水平 8,192 格内搜索，坐标指向主柱顶部上方。点击聊天里的绿色坐标，聊天输入框会填入传送指令，按回车执行。带有「预测」提示的结果按种子和当前生成器设置计算，未加载的柱心尚未经实地确认。巨石柱只随新区块生成，已生成的地形会保留。

## 乘船

用五块旧界木板按船的形状合成经典船。它只载一人，高速撞上障碍或跌落超过 3 格时会损坏。允许实体掉落时，撞毁会留下三块旧橡木木板和两根木棍。经过浅滩、急弯或瀑布前可以提前下船。

## 用指令定位

有命令权限的玩家可以从任意维度执行以下命令。把最后的 ID 换成表中的其他群系，或换成[遗迹表](./structures.md#结构一览)中的结构。

```mcfunction
/execute in relict:old_world run locate biome relict:indev_woods
/execute in relict:old_world run locate biome relict:classic_jungle
/execute in relict:old_world run locate biome relict:ancient_plains
/execute in relict:old_world run locate structure relict:classic_jungle_temple
```
