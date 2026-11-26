---
title: 世界条件
---

# 世界条件

配方可以按世界状态限定可用范围，判断依据包括世界名、游戏内时间、世界难度、天气、维度和月相。所有配方类型都支持，但因为实现方式的差异，部分配方类型的表现可能存在一些问题

## 基本语法

```yaml
type: <配方类型>
result: '<物品ID>'
# ... 其他配方字段

world_conditions: #不写这一段的情况下，配方在所有世界、所有状态下可用
  name:
    - world
    - world_nether
  time:
    min: 13000
    max: 23000
  difficulty: [hard, normal]
  weather: rain
  environment: normal
  moon_phase: [0, 1]
```

## 字段说明

| 字段 | 取值 | 说明 |
|---|---|---|
| `name` | 世界名，单值或列表 | 使用 Bukkit 的世界名，不是命名空间 ID |
| `time` | 数字或区间 | 游戏内时间，取值 0-23999，只取当日时间，不受累计天数影响 |
| `difficulty` | `peaceful` `easy` `normal` `hard`，单值或列表 | 世界难度 |
| `weather` | `clear` `rain` `thunder`，单值或列表 | 世界天气，打雷时只算 `thunder` |
| `environment` | `normal` `nether` `the_end` `custom`，单值或列表 | 世界维度 |
| `moon_phase` | 数字或区间 | 月相，取值 0-7，0 为满月 |

## 数字与区间

`time` 和 `moon_phase` 取数字，有两种写法：写一个数字表示等于该数字，写 `min` / `max` 表示范围，只写一侧即为单边限制

```yaml
world_conditions:
  time: 13000 # 等于 13000

  time:
    min: 13000 # 大于等于 13000
    max: 23000 # 小于等于 23000

  time:
    max: 1000 # 只限制上限
```

写成列表时可以混用数字与区间，命中任意一个即可，例如夜晚与清晨都可用：

```yaml
world_conditions:
  time:
    - min: 13000
      max: 23000
    - max: 1000
```

## 多个条件的关系

同一个字段写成列表时，列表内任意一项满足即可；不同字段之间需要同时满足

```yaml
world_conditions:
  name: [world, world_nether] # 在 world 或 world_nether
  time: # 并且是夜晚
    min: 13000
    max: 23000
  difficulty: hard # 并且难度为困难
```

## 旧版本升级

旧版本用 `enable_worlds` 限制世界，这个字段已经移除。插件启动时会自动把配方文件转换到新格式：

```yaml
# 转换前
enable_worlds:
  - world
  - world_nether

# 转换后
world_conditions:
  name:
    - world
    - world_nether
```

- 原文件备份在 `plugins/Craftorithm/legacy_backup/enable_worlds/`，转换会重写配方文件，文件里的注释不会保留
- 转换之后仍残留 `enable_worlds` 的配方会在加载时报错，并在所有世界都不可用

## 判断时机

世界条件在配方匹配时按世界当前状态判定，时间推移、难度或天气变化后立刻生效，不需要重载

但配方的注册状态不会变化：当前不满足条件的配方依然会出现在配方书中，只是无法合成

## 版本差异

### 对于工作台配方（有序、无序）和烧炼配方（熔炉、高炉、烟熏炉、营火）、锻造配方（转换、纹饰）、铁砧配方

配置世界条件后，不满足条件的配方相当于不存在，因此，它不会干扰相同合成方式的其他配方，可以做到相同的材料在不同的世界合成结果不同的功能

### 对于酿造配方

26.2以下的酿造配方即使在不启用的世界也会开始酿造，但是无法酿造出结果

26.3及以上版本的酿造配方则与工作台配方等配方类型相同

### 对于切石配方

切石配方作为一种特殊的配方类型，它就算设置了在某个世界不可用，依然可以在切石机中看见和选择，但无法实际合成
