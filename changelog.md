---
title: 更新日志
---

# 更新日志

本页记录自 1.11.1.0 起的版本更新内容，更早版本请见 [GitHub Releases](https://github.com/YufiriaMazenta/Craftorithm/releases)。

## 1.16.7.0 <Badge type="info" text="2026-12-02" />

### 更新内容

1. 修复在 Folia 上重载插件或增删配方时服务端可能崩溃的问题
2. 同一 id 的配方被重复注册时，改为用后注册的覆盖先注册的，并在控制台输出提示
3. 移除 `max_reg_recipe_per_tick` 配置项，重载时配方一次性注册完成，不再分 tick 逐个注册

## 1.16.6.2 <Badge type="info" text="2026-11-29" />

### 更新内容

1. 修复玩家进服后已解锁的配方尚未恢复就退出时，解锁记录被清空的问题
2. 修复重载插件后，已取消解锁的配方被重新解锁的问题
3. 修复多人同时保存配方解锁进度时，记录可能重复或丢失的问题
4. 修复在 Folia 上通过命令给予物品、打开菜单、查看配方展示与打开配方书时可能会报错的问题
5. 修复在 Folia 上多个区域同时触发同一个全局冷却触发器时重复执行的问题
6. 修复在 Folia 上重载插件期间物品解析可能失败的问题
7. 修复 `/craftorithm discover` 与 `/craftorithm undiscover` 返回的操作数量不正确的问题
8. 修复删除或禁用配方后，结果处理器、世界条件、余量物品与自动解锁记录未被清理的问题
9. 修复插件关闭时统计上报线程未被释放的问题
10. 优化无序配方的材料匹配与铁砧配方的匹配顺序，材料较多时匹配更快

## 1.16.6.1 <Badge type="info" text="2026-11-28" />

### 更新内容

1. 修复在 Folia 上通过对话输入数值后返回菜单时报错的问题
2. 修复在 Folia 上执行 `close` 动作时报错的问题
3. 修复在 Folia 上由异步事件（如玩家聊天）触发的触发器执行脚本动作时报错的问题
4. 修复在 Folia 上新建或修改开启 `auto_discover` 的配方、以及玩家进服时，配方解锁失败的问题
5. 修复在 Folia 上新建、删除、禁用或启用配方后，其它玩家的配方书同步报错的问题
6. 修复多个管理员同时添加或移除自定义燃料、同时禁用或启用配方时，配置文件中的条目可能丢失的问题
7. 修复多个玩家同时新建或删除同一配方组中的配方时可能报错或配方组数据错乱的问题
8. 修复长期运行时实体与区域定时任务无法释放，导致内存缓慢增长的问题
9. 修复在 ShreddedPaper 服务端打开菜单的上级页面时报错的问题

## 1.16.6.0 <Badge type="info" text="2026-11-26" />

### 更新内容

1. 配方的世界限制升级为「世界条件」，新增 `world_conditions` 配置，除世界名外还可以按游戏内时间、世界难度、天气、维度和月相限制配方，所有配方类型通用
2. 新增 API `RecipeApi#canUseInWorld(NamespacedKey, World)`，用于查询配方在指定世界当前是否可用

## 1.16.5.0 <Badge type="info" text="2026-11-18" />

### 破坏性更新

1. API 事件 `RecipeLoadFromConfigEvent` 更名为 `RecipeRegisterEvent`，并新增 `reason()` 表示注册原因（`RELOAD`、`NEW_RECIPE`、`EDIT_RECIPE`），监听该事件的插件需要同步修改

### 更新内容

1. 配方新增 `auto_discover` 选项，开启后该配方会在玩家进服、插件重载完成以及配方被新建或修改时自动解锁到配方书
2. 配方创建页与编辑页新增「自动解锁配方书」开关，用于切换当前配方的 `auto_discover`
3. 新增 API 事件 `CraftorithmReloadDoneEvent`，在插件重载完成后异步触发

## 1.16.4.1 <Badge type="info" text="2026-11-13" />

### 破坏性更新

1. 最低支持版本由 1.20 提升至 1.20.1，不再支持 1.20

### 更新内容

1. 修复 1.20.3-1.21.1 版本下获取到的熔炉、高炉、烟熏炉与营火配方结果物品变成熔炉等图标物品的问题
2. 修复 1.21.6 版本的服务端因未匹配到正确的 NMS 实现导致所有配方都无法注册的问题
3. 修复 1.21.5-1.21.8 的 Paper 服务端注册锻造转换配方（`vanilla_smithing_transform`）时报 `NoSuchMethodError` 的问题
4. 修复 1.21.5 及以上版本锻造纹饰配方（`vanilla_smithing_trim`）的纹饰图案固定为 bolt 的问题
5. 修复 1.21.9-1.21.11 的 Paper 服务端重建配方数据时报 `NoSuchMethodError` 的问题
6. 修复 1.21.11 的 Spigot 服务端无法注册锻造转换配方（`vanilla_smithing_transform`）的问题

## 1.16.4.0 <Badge type="info" text="2026-11-12" />

### 更新内容

1. 插件的开源协议由 GPL-3.0 更改为 MIT
2. 结果处理器的取值现在支持脚本：数值、布尔与文本（`display_name`、`item_name`、`lore`、`skull_profile`）都可以写成用 `<>` 包裹的脚本，例如 `value: '<random_int(0, 100)>'`，脚本中可使用 `player`、`source_item`、`result_item` 变量，详见[结果处理器](/recipe/result-processor)
3. `skull_profile` 结果处理器新增 `add` 行为，可通过 `name` / `uuid` 给头颅写入玩家资料
4. 新增结果处理器扩展 API，第三方插件可通过 `CraftorithmApi#resultProcessor()` 注册新组件，或为已有组件追加行为
5. 新增 PlaceholderAPI 变量 `%craftorithm_discovered_craftorithm%`，返回玩家已解锁的 Craftorithm 配方数量
6. 修复通过自定义菜单与配方列表菜单打开编辑页面后，无法正确返回上一页的问题
7. 修复属性结果处理器在 1.20.5 以下版本无法使用的问题

## 1.16.3.2 <Badge type="info" text="2026-11-08" />

### 更新内容

1. 优化配方材料匹配性能
2. 优化基于 lore 的材料限制规则的性能
3. 优化在开启禁用全部原版配方的情况下的重载性能表现
4. 优化配方相关命令的补全性能

## 1.16.3.1 <Badge type="info" text="2026-11-07" />

### 更新内容

1. 新增配置项 `lazy_recipe_sync`，用于选择配方同步方式：`false`（默认）在配方变更后立即同步给所有在线玩家，`true` 则先标记，玩家打开工作台、熔炉、配方书等界面时再同步，避免配方变更时给全体玩家推送配方造成的瞬间带宽占用
2. 优化配方注册与注销时的发包，重载或注册单条配方时玩家不再收到多余的成就与标签全量包
3. 修复配置多个可用世界时，其中某个世界在配方加载时不存在会导致创建同名世界后仍无法在该世界使用对应配方的问题
4. 修复 26.1-26.1.2 与 26.2 早期版本下，熔炉正在燃烧但燃料槽为空时会循环报错的问题

## 1.16.2.0 <Badge type="info" text="2026-11-01" />

### 更新内容

1. 修复物品组中前向引用、多层嵌套引用与共享依赖引用无法解析的问题，并增加检测循环引用与无效引用
2. 进一步修复内置物品源在同一物品保存为多个 id 时 id 重复、不稳定的问题；覆盖物品定义时不会再误匹配到其它物品
3. 修复Spigot端下营火配方在一些情况下出现异常的问题
4. 修复酿造配方的模板与结果物品未隔离，导致结果处理器的修改在多个槽位、多个批次间互相污染的问题
5. 修复讲台取书触发器键名与实际事件不符的问题，键名由 `player_take_campfire` 修正为 `player_take_lectern_book`
6. 修复一定情况下 `player_death` `block_break` `block_place` 触发器的玩家对象不正确的问题
7. 修复合成、锻造与铁砧触发器在合成被其他插件取消后仍会执行动作的问题
8. 修复无法获取配方 key 的配方不经过材料限制规则的问题
9. 修复 Vault、VaultUnlocked 与 PlayerPoints 经济脚本函数未返回实际交易结果的问题
10. 修复 AdvancedEnchantments 的结果处理器实际没有注册的问题
11. 修复配方编辑器保存配方时，解析或注册失败可能导致原配方丢失或误报保存成功的问题
12. 结果处理器的单条组件出错不再影响同配方的其余组件；组件参数在加载期校验，非法参数会告警并跳过该条
13. 修复铁砧配方在 Ctrl+Q 丢弃、批量合成计数与等级花费显示上的若干问题
14. 修复 `/craftorithm disable` 命令传入非法配方 ID 时会报错、无参数时补全越界的问题
15. 修复重载期间可能误删玩家已解锁配方的问题
16. 修复数据库连接重建期间可能返回已关闭连接的问题
17. 修复 `log_level` 配置为非法值时会导致插件加载/重载失败的问题

## 1.16.1.0 <Badge type="info" text="2026-10-31" />

### 破坏性更新

1. 结果处理器的 `lore`（物品说明文本）组件，其 `add` 策略现在会追加到结果物品已有的说明文本之后，不再覆盖原有内容。需要整体替换说明文本的配方，请把 `type: add` 改为 `type: set`

### 更新内容

1. 结果处理器新增 `set` 策略，用于整体替换组件内容，适用于说明文本、附魔、属性、物品标志、持久数据这类可以容纳多项的组件，详见[结果处理器](/recipe/result-processor)
2. 结果处理器新增 `damage`、`max_damage`、`base_color`、`skull_profile`、`enchantment_glint_override`、`potion`、`glider`、`enchantable`、`tooltip_style`、`use_cooldown`、`damage_resistant` 类型，`trim` 新增 `add` 策略
3. 配方创建页与编辑页新增「保存结果物品全部组件」开关，开启后保存配方时结果物品的全部组件会被完整写入插件内置物品源
4. 修复自 1.15.0.0 起，材料限制规则无法作用于原版配方与其他插件注册的配方的问题；规则的 `recipes` 现在支持用 `*` 匹配所有配方，配方无法获取 key 时只有该写法能命中
5. 修复配置单个世界时，如果该世界不存在会让配方在任何世界都能合成的问题
6. 修复被限制材料的铁砧配方会阻断同材料其它铁砧配方合成的问题
7. 修复恢复配方失败时仍然将其从禁用列表移除，导致配方丢失的问题
8. 修复重载时会重复处理已经禁用的配方的问题
9. 修复打开熔炉界面时按住 Shift 点击背包内空格会报错的问题
10. 修复 1.21 以上版本的有序配方不能正确处理材料限制的问题
11. 修复切石机编辑界面读取结果物品错误的问题

## 1.16.0.0 <Badge type="info" text="2026-10-26" />

### 更新内容

1. 有序配方与无序配方新增 `remainders` 字段，用于控制每个输入槽在合成后留下的物品，支持 `damage`（扣除耐久）、`replace`（替换为指定物品）、`keep`（原样保留）三种动作，详见[合成剩余材料](/recipe/remainder)
2. （配置会自动迁移）材料相关配置项统一收至 `ingredient` 节点：`ingredient_restriction_rules` 迁移为 `ingredient.restriction_rules`，`ingredient_use_set_threshold` 迁移为 `ingredient.use_set_threshold`，`ingredient_match_mode` 迁移为 `ingredient.try_all_possible_item_id`（原 `all` 对应 `true`，原 `first` 对应 `false`）
3. 修复内置物品源在同一个物品被保存为不同ID时，解析出的物品ID不稳定导致物品可能不能正确用于合成的问题
4. 调整部分加载与重载提示信息的输出时间

## 1.15.3.0 <Badge type="info" text="2026-10-21" />

### 破坏性更新

1. 移除配置项 `use_experimental_recipe_ingredients`，新增配置项 `ingredient_match_mode`，用于选择配方材料的匹配方式：`first`（默认，使用第一个识别到的物品 id 匹配）或 `all`（收集物品所有可能的物品 id 后逐个尝试匹配，性能开销更高）

### 更新内容

1. `not_convert_listener_classes` 支持以 `*` 结尾的条目按类名前缀匹配
2. 连续发起的插件重载请求现在会进入队列依次执行，不再被直接丢弃
3. 优化插件启动加载流程
4. 优化26.3版本下禁用较多酿造配方时，重载过程占用较多网络带宽的问题
5. 其他插件监听器转换成功的日志级别由 `verbose` 调整为 `info`
6. 修复通过 `/craftorithm restore` 恢复的配方无法出现在命令补全列表中的问题
7. 修复 `ingredient_restriction_rules` 中的物品 id 无法解析时导致整份限制规则重载中断的问题
8. 修复迁移整型配置项时输出无意义警告的问题

## 1.15.2.1 <Badge type="info" text="2026-10-16" />

### 更新内容

1. 修复 #148

## 1.15.2.0 <Badge type="info" text="2026-10-14" />

### 破坏性更新

1. 开发者 API 入口 `CraftorithmAPI` 重构为 `CraftorithmApi`，并按领域拆分为 `ItemApi`、`RecipeApi`、`TriggerApi`、`MenuApi` 四个子 API。请通过总入口 `Craftorithm.api()`（或 `CraftorithmApi.INSTANCE`）的 `item()` / `recipe()` / `trigger()` / `menu()` 获取对应子 API，详见[开发者文档](/api/)；原有的物品、配方、触发器方法已迁移到对应子 API，`getPlugin()` 与 `isReloading()` 方法已移除
2. `debug` 配置项已被移除，改用 `log_level` 配置项，可选值为 `debug` / `verbose` / `info` / `warn` / `error` / `off`。插件启动时会自动将旧的 `debug: true` 迁移为 `log_level: debug`、`debug: false` 迁移为 `log_level: info`

### 更新内容

1. 新增界面 API（`MenuApi`），其他插件现在可以打开、注册或注销配方创建、编辑、展示三类界面，详见 [Menu API](/api/menus)
2. 配方编辑器基类 `RecipeEditorMenu` 重命名为 `RecipeEditor`
3. 优化日志输出，将其他插件监听器转换等大量日志降至 `verbose` 级别
4. 优化代码结构

## 1.15.1.0 <Badge type="info" text="2026-10-05" />

### 破坏性更新

1. 重构插件权限结构，命令与菜单现在复用同一套权限。配方相关的权限节点由 `craftorithm.command.<动作>`、`craftorithm.edit_recipe` 统一调整为 `craftorithm.recipe.<动作>`，物品相关权限调整为 `craftorithm.item`，具体请查看[权限节点](/guide/permissions)

### 更新内容

1. 配方编辑器菜单新增删除配方按钮，点击后会删除当前正在编辑的配方（需要 `craftorithm.recipe.remove` 权限）
2. 酿造配方的查看页面现在也兼容服务器本身的酿造配方（26.3以上版本的Paper端）
3. 新增`recipe_load`类型触发器，在Craftorithm加载配方时触发，上下文中包含`recipe_key`字段，表示本次加载的配方key
4. 新增脚本函数`discover_recipe_all`和`undiscover_recipe_all`，用于给在线的全体玩家解锁或取消解锁配方
5. 修复26.2及以上版本在禁用了原版工作台转换配方后，插件无法正常重载配方的问题
6. 内置UI的默认配置文件不再随插件jar打包，改为在运行时自动生成
7. 优化代码结构和性能

## 1.15.0.0 <Badge type="info" text="2026-09-28" />

### 更新内容

1. spigot 26.3服务端现在也支持创建酿造配方
2. 新增命令`/craftorithm item getgroupitem <tag>/<item_pack>`命令, 用于获取在配方相关菜单中使用的物品标签或物品包占位物品
3. 新增设置配方在指定世界才能生效的功能
4. `/craftorithm item`命令下的子命令不再需要单独权限
5. 修复酿造配方如果材料不能用于合成的情况下，不能正确拦截酿造的问题
6. 修复铁砧配方的材料数量在菜单里表现异常的问题
7. 优化代码结构和性能

## 1.14.2.0 <Badge type="info" text="2026-09-24" />

### 更新内容

1. 新增PostgreSQL支持
2. 脚本函数`discover_recipe`和`undiscover_recipe`现在可以也使用正则表达式匹配配方
3. 新增脚本函数`recipe_discovered`，返回玩家是否解锁了某个配方
4. 优化插件代码结构和性能

## 1.14.1.1 <Badge type="info" text="2026-09-17" />

### 更新内容

1. 优化插件在禁用时的资源释放策略

## 1.14.1.0 <Badge type="info" text="2026-09-17" />

### 破坏性更新

1. 插件提供的 `ItemProvider` 接口发生了改变，因此为旧版本编写的物品源插件需要额外适配才能兼容此版本
2. 物品组内不再能设置物品数量，所有数量都必须在配方文件中定义

### 常规更新

1. 兼容Minecraft 26.3
2. 铁砧配方材料使用物品组时现在支持指定数量，例如 `item_pack:物品组名 4`
3. 新增插件重载与服务器启动完成后从数据库恢复在线玩家已解锁配方的功能
4. 修复玩家在配方未注册完毕时加入服务器会导致已经解锁的配方被取消解锁的问题
5. 修复重载期间合成限制规则会短暂失效，导致本应被拦截的合成得以进行的问题
6. 修复 `item_packs.yml` 中使用 `tag:` 或嵌套引用其他物品组（`item_pack:组名`）的条目无法解析的问题
7. 修复 `/craftorithm item fuel add` 在手持多个物品时会向 `custom_fuels.yml` 写入带数量的无效配置键的问题，历史无效键需手动清理
8. 修复数据库连接池的连接数上限、心跳启动时机与空闲连接驱逐逻辑，以及 DAO 语句与结果集未关闭导致的资源泄漏
9. 修复特定情况下保存物品时出现并发修改异常的问题
10. 修复假结果预览功能在特定时序下可能报空指针的问题
11. 修复自定义菜单加载失败时打开回调会被执行两次的问题
12. 修复重载时触发器数据在异步线程与主线程之间存在的并发问题
13. 优化内部代码结构，清理无引用代码

## 1.14.0.0 <Badge type="info" text="2026-09-09" />

### 更新内容

1. 新增基于数据库的跨服配方解锁数据同步功能
2. 修复铁砧配方在没有铁砧类型触发器情况下无法合成的问题

## 1.13.7.3 <Badge type="info" text="2026-09-05" />

### 更新内容

1. 修复在插件重载时, 如果被禁用的配方数量非常多, 可能会导致服务器网络带宽被瞬间占满的问题

## 1.13.7.2 <Badge type="info" text="2026-09-05" />

### 更新内容

1. 修复`crafting`触发器无法作用于合成器的问题
2. 修复在`crafting`, `smithing`和`anvil`类型触发器的conditions里执行close动作关闭容器会吞掉物品的问题
3. 触发器的enabled配置键更名为enable(保留对旧版enabled的兼容)

## 1.13.7.1 <Badge type="info" text="2026-09-02" />

### 更新内容

1. 修复MMOItems物品无法在异步线程加载的问题
2. 优化配方创建和编辑页面配方加载流程

## 1.13.7.0 <Badge type="info" text="2026-09-01" />

### 更新内容

1. 优化插件重载代码，通过多线程并行加载的方式降低性能占用
2. 新增命令`/craftorithm restore <recipe_id>`，用于恢复被禁用的配方
3. 新增配置项`ingredient_use_set_threshold`，用于配置配方材料的匹配方式
4. 优化重载提示消息
5. 优化插件代码结构
6. 优化配方材料匹配性能
7. 优化无序配方性能表现
8. 优化触发器性能表现
9. 修复被禁用的配方在reload后无法恢复的问题

## 1.13.6.0 <Badge type="info" text="2026-08-26" />

**注意，从旧版本升级到此版本建议删除`menus/internal/display`文件夹让其重新生成**

**Note: If upgrading from a previous version, please delete the `menus/internal/display` folder to let it regenerate**

### 更新内容

1. 结果处理器现在允许第三方插件注册新的操作类型
2. Craftorithm物品源现在也可以在`item_plugin_hook_priority`配置项里配置优先级
3. 修复切石机配方在插件自带的查看页面材料显示错误的问题
4. 修复熔炉、烟熏炉、营火、锻造转化配方展示页面的错误文本

## 1.13.5.2 <Badge type="info" text="2026-08-20" />

### 更新内容

1. 修复1.13.5.1版本插件在Folia端无法启动的问题
2. 修复结果处理器对于`display_name`, `item_name`和`lore`的add操作不能解析颜色代码的问题
3. 现在`lore`、`display_name`和`item_name`类型的结果处理器支持在add时解析PlaceholderAPI变量

## 1.13.5.1 <Badge type="info" text="2026-08-19" />

**此版本没有任何新增特性，只是对插件的整体性能表现进行了大幅度优化**

**This version does not introduce any new features; it is solely focused on significantly optimizing the plugin's overall performance**

### 更新内容

1. 优化ItemManager匹配物品id的性能
2. 优化CraftorithmItemProvider匹配物品id的性能
3. 优化触发器冷却的内存消耗
4. 优化NamespacedItemId.toString性能开销
5. 优化配方加载性能
6. 优化UI创建、编辑配方性能开销
7. 修复一些可能导致内存泄漏的问题

## 1.13.5.0 <Badge type="info" text="2026-08-18" />

### 更新内容

1. `blocked_crafting_lore_rules`配置项由`ingredient_restriction_rules`替代，用于配置规则拦截物品用于合成
2. 修复[#142](https://github.com/YufiriaMazenta/Craftorithm/issues/142)

## 1.13.4.0 <Badge type="info" text="2026-08-17" />

**⚠️重要：不建议使用此版本，此版本因为删除了cannot_craft_items导致可能出现严重问题，请直接使用1.13.5.0**

**⚠️Important: It is not recommended to use this version. Due to the removal of the cannot_craft_items configuration, this version may cause serious issues. Please use version 1.13.5.0 instead.**

### 更新内容

1. 新增`blocked_crafting_lore_rules`配置项, 用于配置包含指定lore的物品不能用于合成
2. 删除`cannot_craft_items`配置项，功能由`blocked_crafting_lore_rules`替代
3. 新增PlaceholderAPI变量`%craftorithm_discovered_<recipe_key>%`和`%craftorithm_discovered%`, 返回玩家是否发现(配方书解锁)了该配方和玩家总共已发现配方的数量
4. 修复 #140

## 1.13.3.0 <Badge type="info" text="2026-08-13" />

### 更新内容

1. 新增`prepare_grindstone`和`trade_select`类型的触发器
2. 脚本系统新增函数`match_item_id`，用于识别物品的id
3. 脚本系统新增全局变量`server`、`recipe_manager`、`item_manager`，可在触发器、script命令、UI中使用
4. 现在script子命令返回使用的纳秒数而不是毫秒数
5. 新增CustomFishing物品源适配（[#138](https://github.com/YufiriaMazenta/Craftorithm/pull/138)）
6. 适配EmakiItem 2.7.0版本
7. 修复[#136](https://github.com/YufiriaMazenta/Craftorithm/issues/136)
8. 修复[#139](https://github.com/YufiriaMazenta/Craftorithm/issues/139)

## 1.13.2.0 <Badge type="info" text="2026-08-07" />

### 更新内容

1. 现在切石机配方也可以使用结果处理器（仅paper及其衍生端）
2. 结果处理器新增支持一个组件类型里定义多个处理器
3. 修复属性的结果处理器不支持1.20-1.20.4的问题
4. 修复服务器重载、启用、禁用数据包时会导致插件配方失效的问题（仅paper及其衍生端）
5. 修复create命令和配方创建菜单无法使用/符号作为配方名字的bug

## 1.13.1.0 <Badge type="info" text="2026-08-06" />

### 更新内容

1. 现在物品组可以导入tag或其他物品组的物品
2. 修复<https://github.com/YufiriaMazenta/Craftorithm/issues/135>
3. 将配方书UI的配置文件目录从`menus/internal/recipeBook`修改为`menus/internal/recipe_book`

## 1.13.0.0 <Badge type="info" text="2026-08-03" />

### 更新内容

1. 新增配方结果后处理器(result_processor)功能，用于合成时为配方结果增加额外效果
2. 所有类型的触发器的上下文中新增event对象，用于操作相关事件行为
3. 新增命令`/craftorithm discover <target> <recipe_key_pattern>`和`/craftorithm undiscover <target> <recipe_key_pattern>`，分别用于为玩家解锁、取消在配方书内解锁配方，其中`<recipe_key_pattern>`支持正则表达式
4. 修复触发器中`sound`函数在遇到无法解析的声音时会报错的问题
5. 修复`/craftorithm display`命令的补全内容中只含有插件自己的配方的问题
6. 修复1.21.3以上Minecraft版本环境下锻造台配方在一些情况下无法将材料放入对应位置的问题
7. 优化代码结构和性能

## 1.12.2.0 <Badge type="info" text="2026-07-31" />

### 更新内容

1. 脚本语法大幅度更改，现在不再支持形如 `tell "hello world"` 这样的简单写法，必须使用 `tell("hello world")` 这样的完整语法写法
2. 对调酿造配方创建/编辑UI里材料和输入的位置
3. 修复26.1版本酿造配方无法正确得到结果的bug
4. 修复酿造配方结果刷新在一些情况下无法刷新所有槽位和覆盖结果数量的问题

## 1.12.1.0 <Badge type="info" text="2026-07-28" />

### 更新内容

1. 更改set_inv_item函数行为，现在其会在容器对应位置已经存在物品时尝试将物品放在其他位置或丢出物品
2. 现在script默认不再允许裸参数语法，必须开启`enable_script_bare_args`配置项才能使用
3. 添加EmakiItem插件物品源适配
4. 修复铁砧配方在更改物品名字时，不能正确显示出结果的问题
5. 修复附魔复制规则未使用base更高附魔等级的问题
6. 修复铁砧配方中带数量的tag材料解析错误的问题
7. 修复1.21以下版本铁砧在配方不再匹配时NPE的问题
8. 修复配方展示图标编辑点击时自定义动作执行两次的问题
9. 修复因为未将1.21.11的配方注册器实现打包导致的1.21.11的spigot端无法注册配方的问题
10. 优化代码结构和性能表现


## 1.12.0.3 <Badge type="info" text="2026-07-24" />

### 更新内容

1. 修复1.20.1-1.20.2酿造配方创建报错的问题
2. 修复在1.21以上版本，特定摆放方式下，多个材料的无序配方可以绕过部分材料检测，使用非法物品进行合成的bug

## 1.12.0.2 <Badge type="info" text="2026-07-23" />

### 更新内容

1. 修复存在trim类型的锻造配方时,打开所有配方的recipe book页面会报错的问题
2. 修复酿造配方展示页面无法正确打开的问题
3. 修复folia环境下，command和console函数会报错的问题

## 1.12.0.1 <Badge type="info" text="2026-07-22" />

### 更新内容

1. 修复disable命令无法正确禁用特殊配方的问题
2. 优化插件内存占用

## 1.12.0.0 <Badge type="info" text="2026-07-21" />

### 更新内容

1. 现在除1.21.3以上的切石机配方外，所有配方的材料判断都通过ID进行判断，不会再出现加了个附魔、改了个名字就不能合成的情况
2. 修复SmithingTrimRecipe无法正确使用的问题，现在锻造纹饰配方在1.21.5以上必须设置trim_pattern
3. 新增配方注册、材料识别等相关api
4. 优化插件重载性能，修复插件重载时卡网络、卡客户端的问题
5. 修复无序配方创建页面会创建出null物品材料的问题
6. 优化UI文本显示
7. script命令现在可以在控制台执行
8. 兼容VaultUnlocked

## 1.11.4.1 <Badge type="info" text="2026-07-11" />

### 更新内容

1. 修复recipe_list菜单的排序按钮文本解析错误的问题
2. recipebook命令支持传入all类型以查看所有的配方
3. tag现在支持`tag:<命名空间>:<key>`的写法以支持读取数据包新增的tag

## 1.11.4.0 <Badge type="info" text="2026-07-11" />

### 更新内容

1. tag现在支持`tag:<命名空间>:<key>`的写法,以支持读取数据包中新增的物品tag
2. 触发器的conditions现在支持两种写法: 简单表达式和完整脚本
3. 脚本模块新增int函数和float函数,用于强制某数字类型变量为整形或浮点型
4. 修复https://github.com/YufiriaMazenta/Craftorithm/issues/124
5. 修复更新检测报错的问题

## 1.11.3.0 <Badge type="info" text="2026-07-08" />

### 更新内容

1. 修复 BackIcon 在无父级页面时使用异步关闭页面导致异常报错的问题
2. script 模块新增一些数学运算的函数
3. 优化更新检测的方式

## 1.11.2.0 <Badge type="info" text="2026-07-07" />

### 更新内容

1. 新增script函数`set_inv_item`, 用于设置玩家打开容器指定位置的物品
2. 现在合成事件相关触发器上下文中会包含合成材料的ID和数量本次事件一次性合成的次数
3. 如果配方的某个触发器正在冷却，那么本次合成以及所有相关触发器将被阻止
4. 优化recipebook命令的参数解析,现在的使用格式为`/craftorithm recipebook [--player <name>] [--type <type>]`
5. 修复RecipeDisplayIcon的lore会重复的问题

## 1.11.1.1 <Badge type="info" text="2026-07-05" />

### 更新内容

1. 修复ProtocolLib挂钩在某些情况下会抛出异常的问题

## 1.11.1.0 <Badge type="info" text="2026-07-04" />

### 兼容性提醒

- **最低Minecraft版本提升**: 最低支持版本从 1.19 提升至 **1.20**
- **配方文件格式变动**: 配方文件会自动转换, 但`random_cooking`类型的配方在新版本已经去除
- **脚本系统**: 旧版脚本系统已移除, `function.yml`文件已失去作用
- **packetevents / ProtocolLib**: 配方更新导致客户端卡顿的优化和虚拟配方预览功能需要安装其中之一才能生效

---

### 全新插件文档

https://yufiriamazenta.github.io/Craftorithm-Docs/

---

### 新增功能

#### 全新脚本引擎
- 新增完整的 DSL 脚本引擎: 词法分析 → AST → 编译器 → 栈式虚拟机
- 支持条件判断 (`if/elseif/else`)、算术运算 (`+` `-` `*` `/` `%`)、字符串拼接、取反运算 (`!`)
- 支持变量 (`set`/`get`)、延迟执行 (`delay`)、日志输出 (`log`)、播放音效 (`sound`)
- 内置条件函数: `game_mode`、`permission`、`item`、`compare` 等
- 内置动作函数: `tell`、`give`、`run_cmd`、`take_item`、`play_sound` 等
- 新增 `/craftorithm script` 子命令用于执行脚本

#### 全新触发器系统
- 新增 Trigger 模块, 支持数十种触发器类型, 可监听配方合成、物品使用等多种事件

#### UI优化
- 优化配方列表页面: 配方列表页面、配方类型选择菜单、支持按时间/名称排序, 通过`/craftorithm recipebook` 命令打开
- 配方创建器 UI 重写
- 配方编辑器 UI 重写
- 配方展示页面改为可自定义, 支持通过 YAML 配置文件自定义布局和图标
- 新增自定义菜单功能, 通过 YAML 配置文件创建自定义界面
- 菜单按钮支持按点击类型绑定脚本动作 (`actions` 配置)
- 菜单按钮支持 `item_model` 字段

#### 其他新功能
- 新增旧配方格式自动转换功能 (`LegacyRecipeMigrator`)
- 基于 packetevents 或 ProtocolLib 的虚拟配方预览功能
- 新增 `main_command_aliases` 配置项, 用于设置主命令别名
- 新增分 tick 加载功能, 将配方加载分散到多个 tick 以减少卡服
- 新增 `ItemPack` 物品包功能, 用于一个材料槽位允许多种物品, 类似原版tag
- 新增 SX-Item 挂钩
- 新增适用于铁砧配方和锻造台配方的物品组件复制系统 (`copy_components_rules`), 支持以下规则: `all`、`item_name`、`item_model`、`trim`、`unbreakable`、`tool`、`hide_tooltip`、`fire_resistance`、`custom_model_data_component`、`display_name`、`lore`、`enchantments`、`attributes`、`item_flag`、`max_stack_size`、`rarity`、`food`、`custom_model_data`、`custom_persistent_data`

#### API扩展
- 新增 `RecipeRegisterEvent` 事件
- 扩展 `CraftorithmAPI` 公开 API (新增物品管理、配方管理、触发器管理等方法)
---

### Bug 修复

- 修复服务器配方缓存和禁用配方可能出问题的 bug
- 修复 `disable_recipes.yml` 会重复记录的问题
---

### 优化

- 优化配方更新时客户端的卡顿问题
- 优化重载时其他插件监听器的恢复逻辑

---

