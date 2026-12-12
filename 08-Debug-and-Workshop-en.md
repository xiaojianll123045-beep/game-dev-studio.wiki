# Debug console and Workshop publishing

[Back to contents](Mod-en)

## F10 console

Press F10 (F12 or the backtick also work). Only global commands are available in the main menu.

| Command | Description |
| --- | --- |
| `help [command]`, `find <text>`, `version`, `where` | Help, search, version, current scene |
| `modkit`, `modkit points`, `modkit schema <model>`, `modkit get/set <model> <row> <field> [value]` | Inspect and edit reflection models, hook points and balance tables |
| `list_mods`, `mod_log`, `save_log`, `reset_mods` | Mod list and logs |
| `status`, `projects`, `money`, `inspiration`, `add_fans`, `unlock_tech`, `god`, `set_speed` | Status and debug edits |
| `save <slot>`, `load <slot>`, `test`, `errors [level] [count]`, `pause`, `resume` | Saving and loading, self-test, error log |
| `bridge on` and `bridge off`, `sandbox_mode [mode]`, `sandbox_perms` | External console bridge and sandbox |

Mods can add their own commands with `ModConsole.RegisterCommand(name, desc, usage, handler)`. Once `bridge` is on, external tools running as the same Windows user can run game commands through a named pipe; the bundled helper script is `mod_docs/game-console.ps1`.

## Logs

`DlcManager.Log` writes `user://mod_log.txt`; script logs also appear in `C:\StudioOS\Logs\mod.log`, and errors go to `diagnostics.log`. Press F9 in game to view the loader log.

## Publishing to Steam Workshop

Use Mod Management → Upload to Workshop in the main menu, or launch with `--upload-mod` to open the same window. Choose the source folder that contains `mod.json`; the whole folder is uploaded. Leave the item ID empty for a new item; to update an existing one enter the decimal number after `id=` on its Workshop page. A `preview.png` or `preview.jpg` under 1 MiB may be placed in the root.

```gdscript
.\GameTycoon.exe -- --upload-mod
.\GameTycoon.exe --headless -- --upload-mod 'D:\My Mods\Studio Pack'
.\GameTycoon.exe --headless -- --upload-mod --mod-dir 'D:\My Mods\Studio Pack' --published-id 1234567890
```

Exit codes: `0` success, `1` validation or upload failure, `2` invalid arguments, `3` the Workshop agreement must be accepted. Upload records are kept in `user://workshop_uploads/`. Campus blueprints (`.campus_bp`) placed in a mod's `campus_blueprints/` folder are shared with the mod.
