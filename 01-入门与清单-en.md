# Getting started and mod.json

[Back to contents](Mod-en)

## Install locations and discovery order

Put a folder containing `mod.json` into `mods/` beside the game executable, or into `res://mods/` when running from source. Steam Workshop subscriptions are installed by Steam; their IDs are `.workshop-<item ID>`. The loader scans `mods/` beside the executable first, then the direct children of `res://mods/`. For a duplicate path or ID only the first find is kept.

| Manifest `type` | Purpose | Application order inside one mod (left to right) |
| --- | --- | --- |
| `language` | Add or override translations | `assets/` overrides, then `locale/` translations |
| `data` (default) | Add components, traits or rebalance | The above, then merge the conventionally named JSON files in `data/` |
| `script` | Register gameplay hooks, build UI or replace the new-game scene | All of the above, then load the direct `.gd` files in `scripts/` |

## mod.json fields

```gdscript
{
  "version": "2.1.0", "author": "ModMaster", "type": "data", "icon": "icon.png",
  "dependencies": ["core_lib"], "min_game_version": "1.0.0beta1"
}
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `version` | String | `"1.0"` | Mod version |
| `author` | String | empty | Author |
| `type` | String | `"data"` | `data`, `script` or `language` |
| `min_game_version` | String | `"0.1"` | Minimum compatible game version. The current game version is `1.0.0beta1` |
| `icon` | String | empty | Icon path |
| `dependencies` | Array | empty | Required mod IDs |
| `optional_dependencies` | Array | empty | Optional dependencies |
| `conflicts` | Array | empty | Conflicting mod IDs |
| `employee_portraits` | Object | empty | Two slots, `default` and `founder`, mapped to PNG files inside the package (at most 512×512 px, 2 MiB) |

Fields currently ignored by the loader: `entry_point`, `hooks`, `tags`, `screenshots`, `license`, `repository`, `compatibility`.

Mods whose hard dependencies form a cycle are skipped with a logged error; a cycle among optional dependencies only does not block loading.

## Localized name and description

Place `mod_<language code>.json` next to `mod.json` with `{"name": "...", "description": "..."}`. Each of the two falls back separately: current language, then `mod_en.json`, then `mod.json`, then the folder name (description stays empty).

## Language codes (35)

`zh`, `en`, `ru`, `zh_TW`, `es_ES`, `es_419`, `pt_PT`, `pt_BR`, `ko`, `tr`, `ja`, `de`, `fr`, `pl`, `it`, `uk`, `nl`, `cs`, `el`, `hu`, `ro`, `ar`, `lzh` (Classical Chinese), `meow`, `da`, `bg`, `id`, `nb`, `th`, `sv`, `fi`, `vi`, `ms`, `meow_zh`, `meow_ja`.

`lzh`, `meow`, `meow_zh` and `meow_ja` are in-game options that report their own codes to mods; the engine lays them out as `zh_TW`, `en`, `zh_CN` and `ja` respectively.
