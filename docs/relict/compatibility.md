---
title: 版本与存档兼容
sidebar_position: 11
---

# 版本与存档兼容

## 安装与资源

本文对应 Relict **0.4.7** 的 v52 全资源内置构建，支持 Minecraft Java **1.21.1**，需要 NeoForge **21.1.219 或更高的 21.1.x 版本**及 Java **21**。服务器和客户端应使用同一构建。

把完整包 `relict-0.4.7-local.jar` 放进客户端和服务器各自的 `mods` 文件夹即可。黏土、石英、蘑菇和愚人节内容的历史外观及音效已打包在 JAR 里，游戏会一起加载。

如果你从源码开发，需要单独预览历史贴图和音效，可以在项目根目录用下列命令生成资源包，再放进客户端的 `resourcepacks` 文件夹启用。

```powershell
python tools/prepare_april_historical_pack.py --output build/prim-local/PRIM-Historical-Local.zip
```

## 已有存档

巨木树林、巨石柱、坐标墙、马铃薯晶洞、红宝石矿和遗迹的生成改动只对新区块生效。旧存档里的相册可用照片[重新配对](./getting-started.md#开门)。已经生成的五格高门框可以拆掉最上排三格圆石。放过的药水锅会变成原版空炼药锅。

## 常见命名差异

| 旧存档或脚本里的 ID | 当前对应项 |
| --- | --- |
| `relict:faded_spirit_dust` | `relict:temporal_dust` |
| `relict:monster` | `relict:old_zombie` |
| `relict:black_steve`、`relict:rana` | `relict:human_npc` |
| `relict:flowing_water_item` | `relict:stationary_water_item` |
| `relict:flowing_lava_item` | `relict:stationary_lava_item` |
| `relict:redstone_wire_item` | `minecraft:redstone` |
| `relict:tripwire_item` | `minecraft:string` |
| `relict:classic_jukebox` | `minecraft:jukebox` |
| `relict:potato_villager` | `minecraft:villager`，保留马铃薯外观标记 |

上表为模组提供的部分注册别名。编写新脚本和数据包时可直接使用当前项。曾以 `relict:human` 保存的过渡版居民会按存档数据识别。带有整数 `HumanProfile` 且没有 `ClassicHeading` 的实体会转为 `relict:human_npc`。当前的 `relict:human` 对应四肢乱晃史蒂夫，黑面史蒂夫的 ID 是 `relict:low_head_steve`。

## 自定义旧世界地形

旧世界的维度定义位于数据包路径 `data/relict/dimension/old_world.json`。自定义数据包可以复制原定义，修改 `generator` 内的字段。生成器类型为 `relict:old_terrain`，群系源为 `relict:old_biomes`。

| 字段 | 默认值 | 含义 |
| --- | ---: | --- |
| `coordinate_wall_radius` | 512 | 从原点向两端生成坐标墙的范围，单位为格。设为 0 可关闭。 |
| `far_lands_start` | 8192 | 以 X 或 Z 的绝对坐标计，控制边境之地开始出现的位置。设为 0 可关闭。 |
| `monoliths` | `true`（新建旧世界） | 控制巨石柱群生成。旧生成器配置缺少此字段时按 `false` 读取。 |

改动地形生成规则后，新生成区块可能与既有区块在边界处形成接缝。验证世界生成时，可在测试存档中分别检查近原点和目标距离的区块。

## 整合包常用资源

| 用途 | 路径或 ID |
| --- | --- |
| 指定旧世界 | `relict:old_world` |
| 查看旧界进度定义 | `data/relict/advancement/old_world/` |
| 查找遗迹及其候选位置 | `data/relict/worldgen/structure/`、`data/relict/worldgen/structure_set/` |
| 查找遗迹物资 | `data/relict/loot_table/chests/` |
| 引用旧界木板 | `#relict:wood_planks` |
