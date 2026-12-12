# 视觉装饰接口（纯外观 Mod 与 DLC）

[返回目录](Mod)

## 适用场景

用于摆放纪念摆件、动态小动物、创始人 3D 外观、徽章与感谢语等纯外观内容。所有内容走 Mod 接口：普通脚本 Mod 在 `ModBridge` 上直接调用下列方法；`visual_only` 的 DLC 收到 `game = null` 与一个只含展示能力的窄桥，两者方法签名完全一致。

注册按稳定 ID 幂等；内容不写游戏存档，外观偏好只保存在全局设置，停用或卸载内容后自动回退默认外观。

## 十个接口

| 方法 | 说明 |
| --- | --- |
| `dlc_entitlement_state(sku)` | 返回 `owned`、`content_ready`、`preview`、`tier` |
| `visual_text(key)` | 读取包内 `locales/<语言>.json`，回退 `en`、`zh`、本体词条 |
| `visual_register_preference(id, schema)` | 注册设置项。`schema`：`group_key`、`label_key`、`note_key`、`kind`（`bool` 或 `enum`）、`default`、`options`（`[{"id", "label_key"}]`）、`order` |
| `visual_preference(id)` | 读取当前偏好 |
| `visual_register_static(id, anchor_tags, bounds, factory)` | 注册静态 3D 物件。`factory(ctx) -> Node3D`，返回 `null` 表示本次不显示 |
| `visual_register_actor(id, anchor_tags, bounds, factory, tick)` | 注册动态角色。`tick(node, delta, ctx)` 每帧驱动 |
| `visual_walk_region(anchor_tag, clearance)` | 返回 `valid`、`bounds`、`obstacles`、`cells`（0.5 米安全网格点）、`cell_size`、`floor_y`、`revision` |
| `visual_register_avatar_skin(id, target, label_key, descriptor)` | `target` 目前为 `founder` |
| `visual_register_presentation(id, surfaces, descriptor)` | 注册徽章、铭牌、感谢语等界面展示 |
| `visual_refresh()` | 注册完成后触发刷新 |

`ctx` 字典含 `anchor_tag`、`scene_kind`（`garage` 或 `campus`）与 `pref`（全部偏好快照）。`bounds` 为 `Vector3`（宽、高、深，单位米），超过挂点容量时不会挂载。

## 挂点（13 个）

| 挂点标签 | 容量（宽 × 高 × 深，米） |
| --- | --- |
| `garage_keepsake_a` / `campus_keepsake_a` | 0.66 × 0.82 × 0.60 |
| `garage_keepsake_b` / `campus_keepsake_b` | 0.90 × 0.85 × 0.62 |
| `garage_keepsake_c` / `campus_keepsake_c` | 0.65 × 1.00 × 0.58 |
| `garage_plaque` / `campus_plaque` | 0.81 × 0.93 × 0.40 |
| `garage_driveway` / `campus_driveway` | 2.16 × 2.15 × 4.80 |
| `campus_plaza_landmark` | 4.05 × 4.80 × 2.80 |
| `garage_pet_floor` / `campus_pet_floor` | 0.65 × 0.72 × 1.00 |

摆件沿室内开放前缘的展示架布置，原版车库、翻修车库和园区楼层均可用；楼层施工中不提供挂点。

## 创始人外观描述符

```gdscript
{
  "shirt_color": Color("ff4437"), "shirt_pattern": "plaid", "shirt_accent": Color("112e60"),
  "pants_color": Color("213653"), "jacket_color": Color("213653"), "has_jacket": false,
  "tie_color": Color.TRANSPARENT, "sunglasses": false,
  "sunglasses_tint": Color("182129"), "frame_color": Color("302620"), "metallic_frame": false
}
```

`shirt_pattern` 取 `solid` 或 `plaid`；其余颜色字段为 `Color`，开关为布尔值。

## 界面展示

`surfaces` 可选 `menu_corner`、`company_profile`、`company_card`、`menu_thanks`、`credits_thanks`。描述符含 `kind`（`badge`、`plaque`、`thanks`）、`label_key`、`sublabel_key`、`pref_toggle_id`（为空则始终显示）、`accent_color`、`order`。宿主用统一的纯文本样式渲染，Mod 不能传入控件或标记。
