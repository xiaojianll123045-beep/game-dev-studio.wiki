# Visual cosmetics interfaces (cosmetic-only mods and DLC)

[Back to contents](Mod-en)

## When to use them

Use these for purely cosmetic content such as commemorative props, animated pets, founder 3D outfits, badges and thank-you notes. Everything goes through mod interfaces: regular script mods call the methods below directly on `ModBridge`; a `visual_only` DLC receives `game = null` and a narrow bridge with display capabilities only. Both expose exactly the same method signatures.

Registration is idempotent by stable ID. Content never touches the game save; appearance preferences live in global settings only, and disabling or removing content falls back to the default look automatically.

## The ten interfaces

| Method | Description |
| --- | --- |
| `dlc_entitlement_state(sku)` | Returns `owned`, `content_ready`, `preview` and `tier` |
| `visual_text(key)` | Reads the package's `locales/<language>.json`, falling back to `en`, `zh`, then base-game text |
| `visual_register_preference(id, schema)` | Registers a setting. `schema`: `group_key`, `label_key`, `note_key`, `kind` (`bool` or `enum`), `default`, `options` (`[{"id", "label_key"}]`), `order` |
| `visual_preference(id)` | Reads the current preference |
| `visual_register_static(id, anchor_tags, bounds, factory)` | Registers a static 3D object. `factory(ctx) -> Node3D`; return `null` to hide it this time |
| `visual_register_actor(id, anchor_tags, bounds, factory, tick)` | Registers an animated character. `tick(node, delta, ctx)` runs every frame |
| `visual_walk_region(anchor_tag, clearance)` | Returns `valid`, `bounds`, `obstacles`, `cells` (safe points on a 0.5 m grid), `cell_size`, `floor_y`, `revision` |
| `visual_register_avatar_skin(id, target, label_key, descriptor)` | `target` is currently `founder` |
| `visual_register_presentation(id, surfaces, descriptor)` | Registers badges, plaques, thank-you notes and other UI presentations |
| `visual_refresh()` | Triggers a refresh after registration |

The `ctx` dictionary holds `anchor_tag`, `scene_kind` (`garage` or `campus`) and `pref` (a snapshot of all preferences). `bounds` is a `Vector3` (width, height, depth in metres); an object larger than its anchor capacity is not mounted.

## Anchors (13)

| Anchor tag | Capacity (width × height × depth, m) |
| --- | --- |
| `garage_keepsake_a` / `campus_keepsake_a` | 0.66 × 0.82 × 0.60 |
| `garage_keepsake_b` / `campus_keepsake_b` | 0.90 × 0.85 × 0.62 |
| `garage_keepsake_c` / `campus_keepsake_c` | 0.65 × 1.00 × 0.58 |
| `garage_plaque` / `campus_plaque` | 0.81 × 0.93 × 0.40 |
| `garage_driveway` / `campus_driveway` | 2.16 × 2.15 × 4.80 |
| `campus_plaza_landmark` | 4.05 × 4.80 × 2.80 |
| `garage_pet_floor` / `campus_pet_floor` | 0.65 × 0.72 × 1.00 |

Props sit on display shelves along the open front edge of the interior. They are available in the original garage, a renovated garage and campus floors; anchors are not offered while a floor is under construction.

## Founder outfit descriptor

```gdscript
{
  "shirt_color": Color("ff4437"), "shirt_pattern": "plaid", "shirt_accent": Color("112e60"),
  "pants_color": Color("213653"), "jacket_color": Color("213653"), "has_jacket": false,
  "tie_color": Color.TRANSPARENT, "sunglasses": false,
  "sunglasses_tint": Color("182129"), "frame_color": Color("302620"), "metallic_frame": false
}
```

`shirt_pattern` is `solid` or `plaid`; the remaining colour fields are `Color` values and the switches are booleans.

## UI presentations

`surfaces` may contain `menu_corner`, `company_profile`, `company_card`, `menu_thanks` and `credits_thanks`. The descriptor has `kind` (`badge`, `plaque`, `thanks`), `label_key`, `sublabel_key`, `pref_toggle_id` (empty means always shown), `accent_color` and `order`. The host renders them in a uniform plain-text style; mods cannot supply controls or markup.
