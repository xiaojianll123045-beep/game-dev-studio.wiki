# Known architectural limits

[Back to contents](Mod-en)

## Notes

Script mods are not truly hot-reloaded: they unload when the base-game scene is left, and replacing an assembly requires restarting the game.

The risk scanner (`ModSecurityScanner`) and the sandbox interfaces only inform and manage access; they cannot guarantee third-party code is safe. Enable only scripts and assemblies you trust.

The JSON UI of `ModUIPatch` supports a fixed set of controls and anchor properties; check fixed-position panels at the target resolution.

Inter-mod messaging is fully dynamic; take care with type conversions between GDScript and C#.

Godot 4 has no `Input.is_key_just_pressed()`; use `is_key_pressed` in `_process` with an edge-detect flag.

C# static classes cannot be reached from GDScript directly; use the `bridge` passed to `OnLoad`.
