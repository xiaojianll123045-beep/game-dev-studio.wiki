# 语言包与数据 Mod

[返回目录](Mod)

## 语言包 locale/<语言代码>.json

扁平的字符串字典，例如 `{"menu.new_game": "开始新游戏", "studio_helper.welcome": "欢迎来到工作室"}`。同名键后应用的值覆盖先前的值。翻译带参数的本体文本时保留 `{0}`、`{1}` 等占位符。新键请加 Mod 前缀避免冲突。

脚本中用 `bridge.mod_text(key)` 读取。当前语言缺键时依次回退英文、中文，仍缺失时返回键本身。

## data/ 支持的文件

| 文件 | 作用 |
| --- | --- |
| `components.json` | 自定义开发组件 |
| `techs.json` | 自定义工作室科技 |
| `names.json` | 名称表 |
| `balance.json` | 平衡数值覆盖 |
| `traits.json` | 员工特质 |
| `events.json` | 剧情事件 |
| `achievements.json` | 成就注册 |
| `crisis.json` | 危机树事件 |
| `blackswan.json` | 黑天鹅事件模板 |
| `industry_scenario.json` | 产业情景补丁（`schema: 1`） |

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

| 字段 | 规则 |
| --- | --- |
| `id`、`name` | 必填。相同 ID 的后加载定义替换先前的组件 |
| `category` | 必填：`Visual`、`Audio`、`Gameplay`、`Story`、`Stability`、`Online`（区分大小写） |
| `required_tech`、`description` | 可选。`required_tech` 指定解锁所需的世界可用科技 |
| `synergy_tags` | 可选字符串数组，用于协同计算 |
| `effects` | 可选数组，`attr` 取 `graphics`、`gameplay`、`audio`、`story`、`network`、`stability` |

## techs.json

```gdscript
[
  {"id": "studio_audio_basics", "name": "Studio Audio Basics", "branch": "Audio", "level": 1,
   "man_months": 4, "primary_skill": "Audio", "primary_skill_level": 1},
  {"id": "studio_audio_tools", "name": "Studio Audio Tools", "branch": "Audio", "level": 1,
   "man_months": 8, "primary_skill": "Audio", "primary_skill_level": 2, "prerequisite": "studio_audio_basics"}
]
```

`branch` 使用 TechBranch 枚举名：`ProgramBase`、`Render2D`、`Render3D`、`Audio`、`Network`、`AI`、`Platform`、`GenreUnlock`、`ThemeUnlock`。`primary_skill` 与可选的 `secondary_skill` 使用 SkillType 枚举名：`Program`、`Art`、`Audio`、`Network`、`AI`、`Planning`。可选字段还有 `secondary_skill_level`、`prerequisite`（多个 ID 用 `|` 分隔）、`description`、`effect`。

## names.json 与 balance.json

`names.json` 是「类别到名称数组」的对象，按类别追加并去重。员工生成时按「类别.语言代码」取名。

`balance.json` 是扁平的「键到数值」映射。下表是当前玩法代码实际读取的键：

| 键 | 默认值 | 作用 |
| --- | --- | --- |
| `project.init.graphics` | 30 | 新项目美术基础分 |
| `project.init.gameplay_base` | 25 | 玩法基础分 |
| `project.init.gameplay_compat` | 15 | 玩法与题材兼容加成 |
| `project.init.audio` | 20 或 25 | 音频基础分（不同入口默认值不同） |
| `project.init.network` | 10 或 0 | 网络基础分 |
| `project.init.story` | 15 或 20 | 剧情基础分 |
| `project.init.stability` | 30 | 稳定性基础分 |
| `score.weight.graphics`、`gameplay`、`audio`、`story`、`network`、`stability` | 0.20、0.30、0.10、0.15、0.10、0.15 | 最终评分权重 |
| `score.weight.scale_factor`、`scale_base` | 0.20、0.90 | 规模因子 |
| `sales.base_constant`、`sales.base_per_score` | 3000、350 | 销量基数 |
| `sales.multiplier.95` | 1.5 | 评分不低于 95 的销量倍率 |
| `hire.cost.level0` 至 `level4` | 5,000 / 20,000 / 80,000 / 300,000 / 800,000 | 分档招聘费用 |
| `fatigue.monthly_gain` | 3 | 每月疲劳增长 |
| `trait.<特质名小写>.efficiency`、`.fatigue`、`.satisfaction_decay` | 各自默认 | 内置特质修饰 |

## traits.json

```gdscript
[{"id": "sound_studio.field_recordist", "name": "Field Recordist", "name_key": "sound_studio.recordist",
  "description_key": "sound_studio.recordist_desc", "icon": "♫",
  "efficiency": 1.15, "fatigue": 0.85, "satisfaction_decay": 0.9}]
```

三个数值分别是工作效率倍数、疲劳增长倍数、每月满意度损耗倍数，省略取 1，范围 0 到 100。员工获得特质时，每个自定义特质与一个内置特质同权重抽选。停用 Mod 后员工保留特质 ID，专属加成暂停；恢复同 ID 后继续生效。

## events.json、achievements.json、blackswan.json

| 文件 | 记录字段 | 行为 |
| --- | --- | --- |
| `events.json` | `id`、`title`、`description` | 进入发售事件池，也可由内部剧情分支抽取；选择结果以 `id` 回传事件回调 |
| `achievements.json` | `id`、`name`、可选 `desc`、`category`（默认 `Mod`） | 只负责注册，条件达成后由脚本调用 `bridge.unlock_achievement(id)` |
| `blackswan.json` | `id`、`title`、`description`、`duration`（默认 6）、`choice_a_title`、`choice_a_desc`、`choice_b_title`、`choice_b_desc`、`modifiers` | 游戏月大于 3 且无活跃事件时，每月 3% 概率抽取；`modifiers` 例如 `{"all_sales": 0.9}` |

## crisis.json（危机树）

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `id`、`title`、`description` | 无 | 事件标识与文本 |
| `trigger_condition` | `"1 > 0"` | 触发条件表达式 |
| `trigger_probability` | 0.3 | 触发概率 |
| `delay_months` | 0 | 延迟月数 |
| `parent_event_id`、`chain_id`、`chain_step` | 空 / 1 | 事件树与链条 |
| `options` 数组 | 无 | 每项含 `label`、`result_desc`、`next_event`、`reputation`、`trust`、`effects`（名称到数值） |

## industry_scenario.json

`schema` 必填，目前为整数 1。`startYear`、`set`、`addProducts`、`openingTechnologies`、`addEconomicEvents` 可单独或组合使用，合计至少一项改动。`set` 的路径区分大小写，例如 `technology.Walls.address.Benchmark`。新增软件需同时提供 `prototype` 与 `workload`。完整可编辑字段见工作区 `mod_docs/03-数据Mod/产业情景.md` 及同目录的原版数据导出。
