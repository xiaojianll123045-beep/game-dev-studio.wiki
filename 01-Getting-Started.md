# 入门与 mod.json 清单

[返回目录](Mod)

## 安装位置与发现顺序

把含 `mod.json` 的文件夹放到游戏程序旁的 `mods/`，或源码运行的 `res://mods/`。Steam 创意工坊订阅由 Steam 安装，工坊 Mod 的 ID 为 `.workshop-<条目ID>`。加载器先扫描程序旁 `mods/`，再扫描 `res://mods/` 的直属目录；同路径或同 ID 只保留首次发现者。

| 清单类型 `type` | 用途 | 同一 Mod 内的应用顺序（从左到右） |
| --- | --- | --- |
| `language` | 增加或覆盖译文 | `assets/` 素材覆盖，然后 `locale/` 译文 |
| `data`（默认） | 添加组件、特质或调整平衡 | 上述内容，然后合并 `data/` 中约定名称的 JSON |
| `script` | 注册玩法回调、制作界面或替换新游戏场景 | 上述全部，然后加载 `scripts/` 直属的 `.gd` |

## mod.json 字段

```gdscript
{
  "version": "2.1.0", "author": "ModMaster", "type": "data", "icon": "icon.png",
  "dependencies": ["core_lib"], "min_game_version": "1.0.0beta1"
}
```

| 字段 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `version` | String | `"1.0"` | Mod 版本 |
| `author` | String | 空 | 作者 |
| `type` | String | `"data"` | `data`、`script` 或 `language` |
| `min_game_version` | String | `"0.1"` | 兼容的最低游戏版本。当前游戏版本为 `1.0.0beta1` |
| `icon` | String | 空 | 图标路径 |
| `dependencies` | Array | 空 | 硬依赖的 Mod ID |
| `optional_dependencies` | Array | 空 | 可选依赖 |
| `conflicts` | Array | 空 | 冲突的 Mod ID |
| `employee_portraits` | Object | 空 | `default` 与 `founder` 两个槽位，映射到包内 PNG（不超过 512×512 像素、2 MiB） |

当前被加载器忽略的字段：`entry_point`、`hooks`、`tags`、`screenshots`、`license`、`repository`、`compatibility`。

硬依赖形成循环的 Mod 会被跳过并记录错误；只有可选依赖循环时仍会继续加载。

## 多语言名称与说明

在 `mod.json` 同级放置 `mod_<语言代码>.json`，内容为 `{"name": "...", "description": "..."}`。名称与描述分别回退：当前语言，然后 `mod_en.json`，然后 `mod.json`，最后是文件夹名（描述留空）。

## 语言代码（35 种）

`zh`、`en`、`ru`、`zh_TW`、`es_ES`、`es_419`、`pt_PT`、`pt_BR`、`ko`、`tr`、`ja`、`de`、`fr`、`pl`、`it`、`uk`、`nl`、`cs`、`el`、`hu`、`ro`、`ar`、`lzh`、`meow`、`da`、`bg`、`id`、`nb`、`th`、`sv`、`fi`、`vi`、`ms`、`meow_zh`、`meow_ja`。

`lzh`、`meow`、`meow_zh`、`meow_ja` 是游戏内选项，对 Mod 返回独立代码；引擎排版分别沿用 `zh_TW`、`en`、`zh_CN`、`ja`。
