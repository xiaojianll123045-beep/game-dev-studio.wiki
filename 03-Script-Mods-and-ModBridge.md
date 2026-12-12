# 脚本 Mod 与 ModBridge

[返回目录](Mod)

## 入口与生命周期

```gdscript
extends Node

var b

func OnLoad(_game, bridge):
    b = bridge
    b.log("Mod loaded")
```

`scripts/` 直属的每个 `.gd` 都会各自挂到一个新 `Node` 上，加入 `GameManager` 后调用 `OnLoad(game, bridge)`。需要手动实例化的面板和辅助脚本放子目录。脚本 Mod 启用前需通过风险确认。

离开本体场景时，本场景的玩法钩子被撤销、改过的平衡表被恢复、脚本列表与合并数据被清除。程序集 Mod 由 `Assembly.LoadFrom` 载入，更新 DLL 后需重启游戏。

**产业 Step 6（竞品决策）期间**：`get_*_manager()` 返回 `null`，即时写入被拒绝；`set_money`、`add_money`、`add_inspiration`、`set_trust`、`add_fans`、`add_diehard_fans` 排队到下一次月结开盘执行。

## 语言、资金、灵感、时间

| 方法 | 说明 |
| --- | --- |
| `get_lang()`、`mod_text(key)` | 当前语言代码；按键读取译文 |
| `get_money()`、`set_money(v)`、`add_money(v)`、`spend_money(v, cat)` | 资金 |
| `get_inspiration()`、`get_max_inspiration()`、`add_inspiration(v)`、`spend_inspiration(v)` | 灵感 |
| `get_month()`、`get_year()`、`calendar_year_at(month)` | 游戏月份、年份、月份对应的日历年 |
| `set_speed(multiplier)`、`is_paused()`、`set_paused(v)` | 时间倍率与暂停 |
| `toast(title, msg)`、`popup(title, msg)` | 通知与弹窗 |

## 科技

| 方法 | 返回 |
| --- | --- |
| `world_tech_ids()` | `PackedStringArray`，内置与 Mod 世界科技 ID（含尚未可用的） |
| `world_tech_prerequisites(id)` | 直接前置 ID |
| `is_world_tech_available(id)` | 科技有效且有世界来源记录 |
| `world_tech_origin(id)` | `kind`（`Actual`、`Legacy`、`Snapshot`）、`source`，可选 `company_id`、`month`；不可用返回空字典 |
| `is_tech_researched(id)` | 玩家公司已持有 |
| `all_tech_ids()` | 工作室科技定义 ID |
| `unlock_tech(id)` | 前置均在世界中可用时授予玩家；Step 6 中无效 |

## 项目、员工、粉丝、经营

| 方法 | 说明 |
| --- | --- |
| `project_count()`、`clear_bugs()`、`max_scores()` | 项目数；清 Bug；六项评分置 100 |
| `employee_count()`、`zero_fatigue()`、`max_skills()` | 员工数；疲劳归零；技能升满 |
| `add_fans(v)`、`add_diehard_fans(v)` | 路人粉、死忠粉 |
| `get_trust()`、`set_trust(v)` | 玩家信任 0 到 100 |
| `get_setting(mod_id, key, fallback)`、`set_setting(mod_id, key, value)` | 跨存档字符串设置，写入 `user://mods/<mod_id>/settings.json` |
| `gameplay_slot_get(mod_id)`、`gameplay_slot_set(mod_id, json)` | 随本体存档保存的 JSON 字符串；空串删除，非法 JSON 返回 `false` |
| `get_game_manager()`、`get_resource_manager()`、`get_dev_manager()`、`get_employee_manager()`、`get_tech_manager()` | 原始管理器节点（Step 6 中为 `null`） |

## Mod 通信、界面与杂项

| 方法 | 说明 |
| --- | --- |
| `register_endpoint(mod_id, endpoint, Callable)`、`send_message(target, endpoint, args)`、`broadcast_message(endpoint, args)`、`has_endpoint`、`get_mods_with_endpoint`、`unregister_mod(mod_id)` | Mod 间消息，参数为数组，返回值动态类型 |
| `register_setting(id, label, Callable)`、`unregister_setting(id)` | 在音效设置下方添加自定义行，回调接收 `(VBoxContainer root, float rowH)` |
| `register_key(KEY_F1, Callable)`、`unregister_key(key)` | 全局按键回调，后注册覆盖先注册 |
| `register_minigame(name, Callable)`、`unregister_minigame(name)` | 小游戏菜单 |
| `unlock_achievement(id)`、`load_mp3(path)`、`node_name(mod_id, suffix)` | 成就、MP3 直读、带前缀节点名 |
| `log(msg)`、`log_err(msg)` | 写入 Godot 输出与游戏内 `C:\StudioOS\Logs\mod.log` |
| `sandbox_read`、`sandbox_write`、`sandbox_file_exists`、`sandbox_delete`、`sandbox_list_dir`、`sandbox_get_dir`、`request_permission`、`is_path_allowed` | 按 Mod 重定向的沙箱文件接口；沙箱模式 `Open`、`Strict`、`AbsoluteStrict` |

## 反射模型与平衡表

| 方法 | 说明 |
| --- | --- |
| `reflect_models()`、`reflect_schema(model)`、`reflect_count(model)` | 模型为 `employee`、`project`、`released`、`team`、`stock`、`furniture`、`software`、`software_release`；schema 给出类型、`writable` 与范围 |
| `reflect_get(model, row, member)`、`reflect_set(model, row, member, value)` | 行号从 0 开始；越界或不可写返回 `null` 或 `false` |
| `reflect_tables()`、`reflect_cell(table, row, col)`、`reflect_set_cell(table, row, col, value)` | 10 张 `software.<字段>` 平衡表；离开场景时恢复原值 |

可写字段包括 `Team.ProdSlider`、`SoftwareProject.Price`、`Employee.Salary`、`Satisfaction`、`Fatigue`、项目的 `SuggestedPrice`、`BugCount` 与六项评分。已发行作品只读。
