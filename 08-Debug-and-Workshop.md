# 调试控制台与创意工坊发布

[返回目录](Mod)

## F10 控制台

按 F10 打开（F12 或反引号也可）。主菜单只允许全局命令。

| 命令 | 说明 |
| --- | --- |
| `help [命令]`、`find <文本>`、`version`、`where` | 帮助、搜索、版本、当前场景 |
| `modkit`、`modkit points`、`modkit schema <模型>`、`modkit get/set <模型> <行> <字段> [值]` | 查看与修改反射模型、拦截点与平衡表 |
| `list_mods`、`mod_log`、`save_log`、`reset_mods` | Mod 列表与日志 |
| `status`、`projects`、`money`、`inspiration`、`add_fans`、`unlock_tech`、`god`、`set_speed` | 状态与调试修改 |
| `save <槽位>`、`load <槽位>`、`test`、`errors [级别] [数量]`、`pause`、`resume` | 存读档、自检、错误日志 |
| `bridge on` 与 `bridge off`、`sandbox_mode [模式]`、`sandbox_perms` | 外部控制台接口与沙箱 |

Mod 可用 `ModConsole.RegisterCommand(name, desc, usage, handler)` 添加自定义命令。开启 `bridge` 后，同一 Windows 用户权限下的外部工具可通过命名管道运行游戏命令，随包脚本为 `mod_docs/game-console.ps1`。

## 日志

`DlcManager.Log` 写入 `user://mod_log.txt`；脚本日志同时出现在 `C:\StudioOS\Logs\mod.log`，错误进入 `diagnostics.log`。游戏内按 F9 可查看加载器日志。

## 发布到 Steam 创意工坊

主菜单「Mod 管理 → 上传到创意工坊」，或用 `--upload-mod` 启动打开同一窗口。选择含 `mod.json` 的源目录，整个目录都会上传。首次发布留空条目 ID；更新时填作品页 `id=` 后的数字。可在根目录放小于 1 MiB 的 `preview.png` 或 `preview.jpg`。

```gdscript
.\GameTycoon.exe -- --upload-mod
.\GameTycoon.exe --headless -- --upload-mod 'D:\My Mods\Studio Pack'
.\GameTycoon.exe --headless -- --upload-mod --mod-dir 'D:\My Mods\Studio Pack' --published-id 1234567890
```

退出码：`0` 成功，`1` 验证或上传失败，`2` 参数错误，`3` 需接受工坊协议。上传记录保存在 `user://workshop_uploads/`。园区蓝图 `.campus_bp` 放在 Mod 的 `campus_blueprints/` 目录即可随 Mod 分享。
