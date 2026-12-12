# 联机同步与 C# 扩展

[返回目录](Mod)

## 联机房间 multiplayer.gd

在脚本 Mod 根目录（与 `mod.json` 同级）放置 `multiplayer.gd`。频道按 Mod ID、清单版本、频道名和协议号匹配，只有安装了相同 Mod 的连接才会收到数据。

| 回调 | 时机 |
| --- | --- |
| `OnMultiplayerLoad(api)` | 创建或加入房间时，在此调用 `register_channel(name, schema)`（必需） |
| `OnMultiplayerConnected()` | 首次收到房间状态 |
| `OnMultiplayerRoomChanged()` | 房间状态更新 |
| `OnMultiplayerState(channel, json)` | 频道新状态到达 |
| `OnMultiplayerRequest(peer_id, channel, json)` | 房主收到客机请求，先校验再发布 |
| `OnMultiplayerClosed()` | 离开房间或连接中断 |

`api` 另提供 `is_host()`、`local_peer_id()`、`host_peer_id()`、`get_room_info()`、`get_state(channel)`、`set_state(channel, json)`、`send_request(channel, json)`。每个房间最多 12 个频道、每个 Mod 4 个；消息为不超过 1,024 字节的 UTF-8 JSON 对象，同一频道两次写入间隔至少 125 毫秒。

## C# 程序集 Mod

DLL 放在 `assemblies/`，入口类实现 `IModEntry`（`Id`、`Name`、`Version`、`OnLoad(GameManager)`、`OnUnload()`、`OnSave(BinaryWriter)`、`OnLoadSave(BinaryReader)`），并标记 `ModEntryAttribute`。

`ModAPI` 静态类提供资金、灵感、员工、粉丝、项目、科技、办公室、服务器、债务、品牌、IP、贷款等访问，并遵循与 GDScript 相同的 Step 6 写入规则。

`ModAPI.GameHook` 枚举提供 C# 事件名，用 `RegisterActionHook`、`RegisterActionHookEx`、`RegisterCancelHook`、`RegisterCancelHookEx` 注册。`ModAPI.RegisterSaveHandler(modId, serializer, deserializer)` 保存 JSON。`ModEventBus` 为托管事件总线，`ModMethodOverride` 为另一套命名方法覆盖。
