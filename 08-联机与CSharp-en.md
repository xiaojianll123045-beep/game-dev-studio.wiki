# Multiplayer sync and C# extensions

[Back to contents](Mod-en)

## Multiplayer rooms (multiplayer.gd)

Place `multiplayer.gd` in the root of a script mod, next to `mod.json`. Channels match on mod ID, manifest version, channel name and schema number, so only connections with the same mod installed receive the data.

| Callback | When it runs |
| --- | --- |
| `OnMultiplayerLoad(api)` | When a room is created or joined; call `register_channel(name, schema)` here (required) |
| `OnMultiplayerConnected()` | The initial room state arrives |
| `OnMultiplayerRoomChanged()` | The room state changes |
| `OnMultiplayerState(channel, json)` | New channel state arrives |
| `OnMultiplayerRequest(peer_id, channel, json)` | The host receives a guest request; validate it before publishing |
| `OnMultiplayerClosed()` | The local player leaves or the connection drops |

`api` also offers `is_host()`, `local_peer_id()`, `host_peer_id()`, `get_room_info()`, `get_state(channel)`, `set_state(channel, json)` and `send_request(channel, json)`. Each room supports up to 12 channels and each mod up to 4. Messages are UTF-8 JSON objects of at most 1,024 bytes, with at least 125 ms between two writes on the same channel.

## C# assembly mods

Put the DLL in `assemblies/`. The entry class implements `IModEntry` (`Id`, `Name`, `Version`, `OnLoad(GameManager)`, `OnUnload()`, `OnSave(BinaryWriter)`, `OnLoadSave(BinaryReader)`) and is marked with `ModEntryAttribute`.

The static `ModAPI` class gives access to money, inspiration, employees, fans, projects, technologies, offices, servers, debt, brands, IPs, loans and more, and follows the same Step 6 write rules as GDScript.

The `ModAPI.GameHook` enum lists C# event names; register with `RegisterActionHook`, `RegisterActionHookEx`, `RegisterCancelHook` and `RegisterCancelHookEx`. `ModAPI.RegisterSaveHandler(modId, serializer, deserializer)` saves JSON. `ModEventBus` is the managed event bus and `ModMethodOverride` is a separate named-method override system.
