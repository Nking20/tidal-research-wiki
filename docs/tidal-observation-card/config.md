---
title: 配置
---

# 潮汐观测卡配置

服务端配置位于 `config/trs/`。玩家进入服务器后会同步等级、奖励池、界面和轮转规则。

## 配置文件

| 文件 | 用途 |
| --- | --- |
| `trsset.json` | 界面、页数、观测模式、刷新、被动观测、保留、记录和反馈 |
| `tidal_levels.json` | 五个等级的货币和观测费用 |
| `tidal_pools.json` | 观测奖励池、放弃补偿池、奖励数量和兑换价格 |
| `tidal_spin.json` | 潮汐值、三档轮转、潮汐点、操作消耗和月相修正 |

新安装生成上述标准 JSON 文件。同名旧 `.json5` 文件存在时优先读取它；局内编辑会写回正在使用的文件。保存表单会将 JSON5 内容转换为标准 JSON 格式，保留扩展名，移除注释。

## trsset.json

### 观测与保留

| 字段 | 说明 |
| --- | --- |
| `ui.visible_level_slots` | 可选择的等级，默认 [1,2,3,4,5] |
| `cards.page_count` | 1～9 页，每页 12 张 |
| `cards.observe_mode` | `manual`、`random_single` 或 `blind_level` |
| `cards.random_single.weights` | 单等级随机模式下 I～V 级的相对权重 |
| `cards.blind_level.cost_level` | 隐藏等级模式计算观测费用的等级，默认 3 |
| `cards.blind_level.weights` | 隐藏等级模式下 I～V 级的实际等级权重 |
| `cards.preserve.limit_per_refresh` | 每周期保留次数，默认 2 |
| `cards.preserve.cost_by_level` | I～V 级保留成本，默认 [20,35,60,100,160] |
| `misc.creative_free_observe` / `misc.creative_free_redeem` | 创造模式观测、兑换免费 |
| `misc.grant_starter_card_on_first_join` | 首次进入世界是否给予观测卡 |
| `history.limit` | 最近记录数量，默认 30，范围 0～100 |

### 被动观测

以下字段位于 `cards.passive_observe`。

| 字段 | 默认值 | 说明 |
| --- | ---: | --- |
| `enabled` | true | 被动观测开关 |
| `interval_minutes` | 60 | 累计在线时间（分钟） |
| `count_min` / `count_max` | 1 / 2 | 每次免费揭晓的数量范围 |
| `max_level` | 2 | 被动观测最高等级 |
| `higher_level_chance_percent` | 20 | 出现高于 I 级的概率（%） |
| `limit_per_refresh` | 4 | 每周期被动观测数量上限 |

### 刷新策略

| 模式 | 说明 |
| --- | --- |
| `world_daily` | 按 Minecraft 世界时间刷新，世界关闭期间不计时 |
| `fixed_daily` | 兼容名称，行为与 world_daily 一致 |
| `real_daily` | 按服务器本地现实时间每天固定刷新 |
| `interval` | 按现实时间间隔刷新 |
| `manual_only` | 仅管理员主动刷新 |

`refresh.hour` 和 `refresh.minute` 用于每日刷新模式；`refresh.interval_minutes` 用于间隔模式。

默认配置片段如下。

```json
"refresh": {
  "mode": "world_daily",
  "hour": 7,
  "minute": 0,
  "interval_minutes": 2880
}
```

每 48 小时刷新一次，将 mode 改为 interval。每天服务器本地时间 6:00 刷新，可使用以下配置。

```json
"refresh": {
  "mode": "real_daily",
  "hour": 6,
  "minute": 0
}
```

`broadcast.enable_daily_refresh_message`、`broadcast.enable_forced_refresh_message` 分别控制自动和管理员刷新提示；`broadcast.broadcast_without_card` 控制未携带观测卡的玩家能否接收刷新通知。

### 界面与反馈

| 字段 | 默认值 | 说明 |
| --- | --- | --- |
| `feedback.sound_volume` | 1.0 | TRS 界面音量倍率，0～1 |
| `feedback.micro_animations` | true | 悬停、按钮、卡面和玉环微动画 |
| `feedback.spin_duration_ms` | 1050 | 轮转动画时长，0～4000 毫秒 |
| `feedback.draw_result_hold_ms` | 2200 | 开奖结果停留时长，0～5000 毫秒 |
| `ui.enable_flip_animation` | true | 翻卡动画开关 |
| `ui.flip_animation_duration_ms` | 420 | 翻卡时长（毫秒） |
| `observe_draw.enabled` | true | 开奖动画开关 |
| `observe_draw.skip_key_enabled` | true | 允许按键跳过开奖 |
| `observe_draw.duration_ms_by_level` | 各级 3200 | 各等级开奖时长（毫秒） |
| `ui.level_color_mode` | preset | 预设（preset）、自定义（custom）、关闭（off） |
| `ui.level_color_preset` | classic | classic、ocean、warm、mono |
| `ui.custom_level_colors` | 各级独立 | I～V 级自定义 HEX 颜色 |
| `ui.apply_level_colors_to` | 按位置配置 | 等级按钮、角标、确认与菜单标题、卡面光效及文字 |

## tidal_levels.json

| 字段 | 说明 |
| --- | --- |
| `levels.<等级>.observe_currency` | 对应等级的观测货币 |
| `levels.<等级>.observe_cost` | 对应等级的观测成本 |
| `levels.<等级>.redeem_currency` | 对应等级的兑换货币 |
| `currencies` | 货币别名，详见[虚拟货币与兼容 API](./currency-api.md) |

```json
{
  "levels": {
    "1": {
      "observe_currency": "minecraft:gold_ingot",
      "observe_cost": 2,
      "redeem_currency": "minecraft:gold_ingot"
    }
  }
}
```

每日刷新时间由 `trsset.json` 中的 `refresh` 设置；旧等级配置中的刷新时间字段仅供兼容。

## tidal_pools.json

正常奖励池对应 `pool1` 至 `pool5`，放弃补偿池对应 `abandon1` 至 `abandon5`。

| 字段 | 说明 |
| --- | --- |
| `item.id` | 指定单个物品 |
| `item.tag` | 指定物品标签 |
| `weight` | 正整数权重 |
| `count_min` / `count_max` | 奖励数量范围 |
| `price_min` / `price_max` | 正常奖励的兑换价格范围 |
| `item.components` | 附魔、药水等物品组件 |
| `item.custom_data` | 自定义数据 |

抽取概率为条目权重除以同池所有有效条目的权重总和。

### 奖励类型

正常奖励条目可通过 `type` 指定类型，省略时默认为 `item`。各类型共用权重、数量范围和价格范围。

| type | 用途 | 专用字段或数量含义 |
| --- | --- | --- |
| `item` | 物品 | `item.id` 或 `item.tag`；数量为物品个数 |
| `experience` | 经验 | 数量为经验点 |
| `effect` | 状态效果 | `effect` 为效果 ID，`amplifier` 为等级减 1，数量为持续秒数 |
| `currency` | 外部账户货币 | `provider`、`currency`；数量为金额 |
| `tide` | 潮汐值 | 数量为潮汐值 |
| `modifier` | 规则奖励 | `modifier` 为规则 ID；数量为使用次数或额外揭晓张数 |

规则 ID 有 `free_observe`（单张免费）、`observe_discount`（单张折扣，`value` 为减免百分比）、`extra_reveal`（额外揭晓）和 `preserve_charge`（额外保留次数）。

放弃补偿池配置物品或物品标签、权重与数量范围。相关示例见[样例](./examples.md)。

## tidal_spin.json

| 字段 | 说明 |
| --- | --- |
| `enabled` | 是否启用潮汐轮转 |
| `entry.creative_free` | 创造模式免入场潮汐值 |
| `progress.stage1_max` | I～II 级操作的潮汐值上限 |
| `progress.stage2_max` | III～IV 级操作的潮汐值上限 |
| `progress.stage3_max` | V 级操作的上限 |
| `progress.observe_gain_by_level` | I～V 级主动观测获得的潮汐值 |
| `progress.redeem_gain_by_level` | I～V 级兑换获得的潮汐值 |
| `progress.abandon_gain_by_level` | I～V 级放弃获得的潮汐值 |
| `modes.shallow_cost` | 浅潮消耗 |
| `modes.returning_cost` | 回潮消耗 |
| `modes.deep_cost` | 深潮消耗 |
| `modes.symbol_count_by_mode` | 三种模式的符号数量 |
| `modes.starting_points_by_mode` | 三种模式的初始潮汐点 |
| `modes.reward_levels_by_mode` | 三种模式按牌型对应的奖励等级 |
| `points.base` | 缺少模式初始点数时使用的兼容默认值 |
| `points.full_moon_bonus` | 满月额外潮汐点 |
| `costs.creative_free` | 创造模式轮转操作免费 |
| `costs.orb_cost_enabled` | 玉环操作成本开关 |
| `costs.lock` | 连续锁定位置的成本序列 |
| `costs.full_refresh` | 全刷新成本 |
| `costs.double` | 双刷基础成本 |
| `costs.triple` | 三刷基础成本 |
| `costs.drift` | 偏流基础成本 |
| `orb_range_hint.chance_percent` | 微调范围提示概率 |
| `moon_modifiers.enabled` | 是否启用月相修正 |

成本序列可以设置为 `[1, 2, 4, 8]`，序列用完后继续使用最后一个值。

默认潮汐值与轮转示例如下。

```json
"progress": {
  "stage1_max": 300,
  "stage2_max": 1200,
  "stage3_max": 3600,
  "observe_gain_by_level": [20, 28, 55, 85, 140],
  "redeem_gain_by_level": [35, 50, 95, 150, 250],
  "abandon_gain_by_level": [12, 18, 35, 55, 90]
},
"modes": {
  "shallow_cost": 100,
  "returning_cost": 400,
  "deep_cost": 1000,
  "symbol_count_by_mode": [5, 6, 7],
  "starting_points_by_mode": [36, 42, 50]
}
```

回潮还要求当前潮汐值超过第一段上限，深潮要求超过第二段上限。调整模式消耗时，应同时考虑三段上限。

## 游戏内可视化配置

拥有权限等级 2 的玩家执行 `/trs config`，默认打开正常奖励池。可搜索条目、切换奖励类型、调整数量和价格、新增、复制或删除条目，也可通过主手或背包导入物品，保留其高级组件和自定义数据。

点击「其他配置」进入表单，顶部可以切换以下分类。

| 分类 | 可调整内容 |
| --- | --- |
| 奖励池 | 五个观测等级的正常奖励条目 |
| 通用 | 页数、观测模式、权重、刷新、通知、被动观测、保留、最近记录、动画、音效和配色 |
| 等级费用 | 各等级观测费用、观测与兑换货币，以及已有的货币别名 |
| 轮转规则 | 三档费用、符号数量、初始点数、潮汐值分段与获取、操作消耗、月相开关及牌型奖励 |
| 放弃补偿 | 各等级补偿条目、物品或标签、权重和数量范围 |

长表单、奖励池列表和物品选择器支持鼠标滚轮、拖动滚动条及点击轨道定位。编辑完成后点击「保存并应用」或「保存并重载」，校验成功后生效。「重新读取」可以重新读取磁盘中的配置。表单保留未编辑的字段，高级轮转参数和复杂物品组件可在文件中维护。

## 管理员指令

| 指令 | 用途 |
| --- | --- |
| `/trs config` | 打开可视化配置编辑器 |
| `/trs reload` | 重载配置并同步 |
| `/trs doctor` | 检查配置问题 |
| `/trs mode get` | 查看当前观测模式 |
| `/trs mode set manual` | 切换到手动等级 |
| `/trs mode set random_single` | 切换到单等级随机 |
| `/trs mode set blind_level` | 切换到隐藏等级 |
| `/trs refresh self` | 主动刷新自己的卡牌 |
| `/trs refresh player <玩家>` | 主动刷新指定玩家的卡牌 |
| `/trs stats player <玩家>` | 查看指定玩家统计 |
| `/trs stats export` | 导出观测记录 |

统计文件位于 `config/trs/analytics/player_stats.csv` 和 `config/trs/analytics/observations.csv`。

配置重载失败时保留已有有效配置，修正错误后可再次执行 `/trs reload`。
