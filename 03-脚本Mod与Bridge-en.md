# Script mods and ModBridge

[Back to contents](Mod-en)

## Entry point and lifetime

```gdscript
extends Node

var b

func OnLoad(_game, bridge):
    b = bridge
    b.log("Mod loaded")
```

Every direct `.gd` file in `scripts/` is attached to its own new `Node`, added to `GameManager`, and then `OnLoad(game, bridge)` is called. Panels and helpers that need manual instantiation belong in subdirectories. Script mods require a risk confirmation before they run.

Leaving the base-game scene revokes this scene's gameplay hooks, restores modified balance tables, and clears the script list and merged data. Assembly mods are loaded with `Assembly.LoadFrom`; restart the game after replacing a DLL.

**During industry Step 6 (rival decisions)**: `get_*_manager()` returns `null` and immediate writes are rejected; `set_money`, `add_money`, `add_inspiration`, `set_trust`, `add_fans` and `add_diehard_fans` are queued and applied when the next month opens.

## Language, money, inspiration, time

| Method | Description |
| --- | --- |
| `get_lang()`, `mod_text(key)` | Current language code; look up a translation by key |
| `get_money()`, `set_money(v)`, `add_money(v)`, `spend_money(v, cat)` | Money |
| `get_inspiration()`, `get_max_inspiration()`, `add_inspiration(v)`, `spend_inspiration(v)` | Inspiration |
| `get_month()`, `get_year()`, `calendar_year_at(month)` | Game month, game year, and the calendar year of a month |
| `set_speed(multiplier)`, `is_paused()`, `set_paused(v)` | Time multiplier and pause |
| `toast(title, msg)`, `popup(title, msg)` | Notifications and popups |

## Technology

| Method | Returns |
| --- | --- |
| `world_tech_ids()` | `PackedStringArray` of built-in and mod world technology IDs (including unavailable ones) |
| `world_tech_prerequisites(id)` | Direct prerequisite IDs |
| `is_world_tech_available(id)` | The technology is valid and has a world origin record |
| `world_tech_origin(id)` | `kind` (`Actual`, `Legacy`, `Snapshot`), `source`, optional `company_id`, `month`; an empty dictionary when unavailable |
| `is_tech_researched(id)` | The player company holds the technology |
| `all_tech_ids()` | Studio technology definition IDs |
| `unlock_tech(id)` | Grants the technology to the player when all prerequisites are world-available; has no effect during Step 6 |

## Projects, employees, fans, management

| Method | Description |
| --- | --- |
| `project_count()`, `clear_bugs()`, `max_scores()` | Project count; clear bugs; set all six scores to 100 |
| `employee_count()`, `zero_fatigue()`, `max_skills()` | Employee count; zero fatigue; max out skills |
| `add_fans(v)`, `add_diehard_fans(v)` | Casual fans and die-hard fans |
| `get_trust()`, `set_trust(v)` | Player trust from 0 to 100 |
| `get_setting(mod_id, key, fallback)`, `set_setting(mod_id, key, value)` | String settings that persist across saves, written to `user://mods/<mod_id>/settings.json` |
| `gameplay_slot_get(mod_id)`, `gameplay_slot_set(mod_id, json)` | A JSON string saved with the base-game save; an empty string deletes it and invalid JSON returns `false` |
| `get_game_manager()`, `get_resource_manager()`, `get_dev_manager()`, `get_employee_manager()`, `get_tech_manager()` | Raw manager nodes (`null` during Step 6) |

## Mod messaging, UI and utilities

| Method | Description |
| --- | --- |
| `register_endpoint(mod_id, endpoint, Callable)`, `send_message(target, endpoint, args)`, `broadcast_message(endpoint, args)`, `has_endpoint`, `get_mods_with_endpoint`, `unregister_mod(mod_id)` | Messages between mods; arguments are an array and return values are dynamically typed |
| `register_setting(id, label, Callable)`, `unregister_setting(id)` | Adds a custom row below the audio settings; the callback receives `(VBoxContainer root, float rowH)` |
| `register_key(KEY_F1, Callable)`, `unregister_key(key)` | Global key callbacks; a later registration replaces an earlier one |
| `register_minigame(name, Callable)`, `unregister_minigame(name)` | Minigame menu |
| `unlock_achievement(id)`, `load_mp3(path)`, `node_name(mod_id, suffix)` | Achievements, direct MP3 loading, prefixed node names |
| `log(msg)`, `log_err(msg)` | Writes to the Godot output and to `C:\StudioOS\Logs\mod.log` in the game |
| `sandbox_read`, `sandbox_write`, `sandbox_file_exists`, `sandbox_delete`, `sandbox_list_dir`, `sandbox_get_dir`, `request_permission`, `is_path_allowed` | Per-mod redirected sandbox file access; sandbox modes `Open`, `Strict`, `AbsoluteStrict` |

## Reflection models and balance tables

| Method | Description |
| --- | --- |
| `reflect_models()`, `reflect_schema(model)`, `reflect_count(model)` | Models are `employee`, `project`, `released`, `team`, `stock`, `furniture`, `software`, `software_release`; the schema gives the type, `writable` flag and range |
| `reflect_get(model, row, member)`, `reflect_set(model, row, member, value)` | Row indices start at 0; out-of-range or read-only access returns `null` or `false` |
| `reflect_tables()`, `reflect_cell(table, row, col)`, `reflect_set_cell(table, row, col, value)` | Ten `software.<field>` balance tables; original values are restored when the scene is left |

Writable fields include `Team.ProdSlider`, `SoftwareProject.Price`, `Employee.Salary`, `Satisfaction`, `Fatigue`, a project's `SuggestedPrice`, `BugCount` and the six scores. Released titles are read-only.
