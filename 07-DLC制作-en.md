# DLC authoring and licensing

[Back to contents](Mod-en)

## Folders and manifests

DLC packages live in `DLC/<package ID>/dlc.json` beside the game executable. Before loading any entry script, scene or cosmetic catalog the game validates `min_game_version`, `api_version` (currently `1`) and `required_interfaces`; a package that fails is listed with the reason and stays disabled.

```gdscript
{
  "type": "script", "version": "1.0.0", "min_game_version": "1.0.0beta1",
  "api_version": 1, "required_interfaces": ["dlc_api_version", "studio_register_panel"],
  "entry": "example.gd"
}
```

The entry script is `scripts/<entry>.gd` and receives `OnLoad(game, bridge)`; `game` is `null` during menu registration. `dlc_<language code>.json` files supply the name and description. Cosmetic catalogs name a package-relative file in `catalog`.

## Cosmetic-only DLC (visual_only)

```gdscript
{
  "id": "developer_supporter_basic", "name": "Developer Supporter Pack", "description": "...",
  "version": "1.0.0", "min_game_version": "1.0.0beta1", "api_version": 1,
  "required_interfaces": ["visual_cosmetics_v1"], "entry_script": "scripts/entry.gd",
  "visual_only": true, "cosmetic_sku": "developer_supporter_basic"
}
```

Rules: the folder name, `id` and `cosmetic_sku` must be identical, the SKU must be registered in the trusted product table `scripts/dlc_products.json`, and `entry_script` must be a `.gd` file under `scripts/`. Script bytes are loaded only after the license check passes, and the entry receives `game = null` and the narrow bridge.

Licensing comes from Steam only: ownership of the AppID registered in the product table is checked with `BIsDlcInstalled`; a deluxe product's `grants` lists the lower tiers it includes. Ownership is re-checked at low frequency while the game runs and when returning to the main menu; losing it unloads the content and restores defaults. Inside the editor, launch with `--dlc-preview=<SKU>` to preview; release builds never accept command lines, local files or settings in place of a license.

## Official supporter packs (example)

| Package | SKU | Steam AppID | Contents |
| --- | --- | --- | --- |
| Developer Supporter Pack | `developer_supporter_basic` | 5797520 | Three 3D keepsakes, two founder outfits, a company honor plaque, a Founding Supporter badge and thank-you notes |
| Developer Supporter Pack — Deluxe | `developer_supporter_deluxe` (includes the basic pack) | 5797540 | Everything in the basic pack, plus the studio cat (three coats), two vehicle styles and a giant golden controller statue |

Both packages keep their entry scripts and all 3D models inside their own `DLC/` folders and register through the interfaces in chapter 06, so they serve as complete examples of cosmetic-only packages.
