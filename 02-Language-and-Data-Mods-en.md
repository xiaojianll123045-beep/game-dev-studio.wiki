# Language packs and data mods

[Back to contents](Mod-en)

## Language pack locale/<language code>.json

A flat string dictionary, for example `{"menu.new_game": "New Game", "studio_helper.welcome": "Welcome to the studio"}`. For duplicate keys the value applied later wins. Keep the `{0}`, `{1}` placeholders when translating base-game text that takes arguments. Prefix new keys with your mod name to avoid clashes.

Read entries with `bridge.mod_text(key)`. A missing key in the current language falls back to English, then Chinese, and finally the key itself.

## Files supported in data/

| File | Purpose |
| --- | --- |
| `components.json` | Custom development components |
| `techs.json` | Custom studio technologies |
| `names.json` | Name tables |
| `balance.json` | Balance value overrides |
| `traits.json` | Employee traits |
| `events.json` | Story events |
| `achievements.json` | Achievement registration |
| `crisis.json` | Crisis tree events |
| `blackswan.json` | Black swan event templates |
| `industry_scenario.json` | Industry scenario patch (`schema: 1`) |

## components.json

```gdscript
[
  {
    "id": "field_recording_kit",
    "name": "Field Recording Kit",
    "category": "Audio",
    "required_tech": "studio_audio_tools",
    "synergy_tags": ["sound"],
    "effects": [{"attr": "audio", "bonus": 14}]
  }
]
```

| Field | Rule |
| --- | --- |
| `id`, `name` | Required. A later definition with the same ID replaces the earlier component |
| `category` | Required: `Visual`, `Audio`, `Gameplay`, `Story`, `Stability` or `Online` (case-sensitive) |
| `required_tech`, `description` | Optional. `required_tech` names a world-available technology required to unlock the component |
| `synergy_tags` | Optional string array used for synergy calculations |
| `effects` | Optional array; `attr` is one of `graphics`, `gameplay`, `audio`, `story`, `network`, `stability` |

## techs.json

```gdscript
[
  {"id": "studio_audio_basics", "name": "Studio Audio Basics", "branch": "Audio", "level": 1,
   "man_months": 4, "primary_skill": "Audio", "primary_skill_level": 1},
  {"id": "studio_audio_tools", "name": "Studio Audio Tools", "branch": "Audio", "level": 1,
   "man_months": 8, "primary_skill": "Audio", "primary_skill_level": 2, "prerequisite": "studio_audio_basics"}
]
```

`branch` uses TechBranch enum names: `ProgramBase`, `Render2D`, `Render3D`, `Audio`, `Network`, `AI`, `Platform`, `GenreUnlock`, `ThemeUnlock`. `primary_skill` and the optional `secondary_skill` use SkillType enum names: `Program`, `Art`, `Audio`, `Network`, `AI`, `Planning`. Other optional fields are `secondary_skill_level`, `prerequisite` (several IDs joined with `|`), `description` and `effect`.

## names.json and balance.json

`names.json` is an object mapping a category to an array of names; entries are appended and de-duplicated per category. Employees are named from `category.language code` at generation time.

`balance.json` is a flat mapping from key to number. The table lists the keys the current gameplay code actually reads:

| Key | Default | Effect |
| --- | --- | --- |
| `project.init.graphics` | 30 | Base art score of a new project |
| `project.init.gameplay_base` | 25 | Base gameplay score |
| `project.init.gameplay_compat` | 15 | Gameplay × theme compatibility bonus |
| `project.init.audio` | 20 or 25 | Base audio score (the default differs between entry points) |
| `project.init.network` | 10 or 0 | Base network score |
| `project.init.story` | 15 or 20 | Base story score |
| `project.init.stability` | 30 | Base stability score |
| `score.weight.graphics`, `gameplay`, `audio`, `story`, `network`, `stability` | 0.20, 0.30, 0.10, 0.15, 0.10, 0.15 | Final review weights |
| `score.weight.scale_factor`, `scale_base` | 0.20, 0.90 | Scale factor |
| `sales.base_constant`, `sales.base_per_score` | 3000, 350 | Sales base |
| `sales.multiplier.95` | 1.5 | Sales multiplier for a score of 95 or higher |
| `hire.cost.level0` to `level4` | 5,000 / 20,000 / 80,000 / 300,000 / 800,000 | Hiring cost per tier |
| `fatigue.monthly_gain` | 3 | Monthly fatigue gain |
| `trait.<trait name in lower case>.efficiency`, `.fatigue`, `.satisfaction_decay` | Per-trait default | Built-in trait modifiers |

## traits.json

```gdscript
[{"id": "sound_studio.field_recordist", "name": "Field Recordist", "name_key": "sound_studio.recordist",
  "description_key": "sound_studio.recordist_desc", "icon": "♫",
  "efficiency": 1.15, "fatigue": 0.85, "satisfaction_decay": 0.9}]
```

The three numbers are multipliers for work efficiency, fatigue growth and monthly satisfaction decay. Omitted values default to 1; the range is 0 to 100. When an employee gains a trait, each custom trait has the same weight as one built-in trait. After the mod is disabled the employee keeps the trait ID and its bonus is suspended; re-enabling a trait with the same ID resumes it.

## events.json, achievements.json, blackswan.json

| File | Record fields | Behaviour |
| --- | --- | --- |
| `events.json` | `id`, `title`, `description` | Enters the release event pool and may also be drawn by internal story branches; the chosen `id` is passed back to event callbacks |
| `achievements.json` | `id`, `name`, optional `desc`, `category` (default `Mod`) | Registration only; call `bridge.unlock_achievement(id)` from a script when the condition is met |
| `blackswan.json` | `id`, `title`, `description`, `duration` (default 6), `choice_a_title`, `choice_a_desc`, `choice_b_title`, `choice_b_desc`, `modifiers` | Drawn with a 3% chance each month once the game month is above 3 and no event is active; `modifiers` such as `{"all_sales": 0.9}` |

## crisis.json (crisis tree)

| Field | Default | Description |
| --- | --- | --- |
| `id`, `title`, `description` | none | Event identity and text |
| `trigger_condition` | `"1 > 0"` | Trigger condition expression |
| `trigger_probability` | 0.3 | Trigger probability |
| `delay_months` | 0 | Delay in months |
| `parent_event_id`, `chain_id`, `chain_step` | empty / 1 | Event tree and chain |
| `options` array | none | Each option has `label`, `result_desc`, `next_event`, `reputation`, `trust` and `effects` (name to number) |

## industry_scenario.json

`schema` is required and is currently the integer 1. `startYear`, `set`, `addProducts`, `openingTechnologies` and `addEconomicEvents` can be used alone or together, with at least one change in total. Paths in `set` are case-sensitive, for example `technology.Walls.address.Benchmark`. A new software product needs both `prototype` and `workload`. The full list of editable fields is in `mod_docs/03-数据Mod/产业情景.md` in the workspace, next to the exported base-game data.
