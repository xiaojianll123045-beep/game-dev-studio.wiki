# 已知架构限制

[返回目录](Mod)

## 注意事项

脚本 Mod 不是真正的热加载；离开本体场景即卸载，程序集更新需重启游戏。

风险扫描（`ModSecurityScanner`）和沙箱接口只用于提示与管理访问，不能保证第三方代码安全，只启用信任来源的脚本与程序集。

`ModUIPatch` 的 JSON 界面只支持固定的一组控件与锚点属性，固定坐标面板需在目标分辨率下检查布局。

Mod 间通信完全动态，跨 GDScript 与 C# 调用时注意类型转换。

Godot 4 没有 `Input.is_key_just_pressed()`，请在 `_process` 中用 `is_key_pressed` 配合防抖标志。

C# 静态类无法从 GDScript 直接访问，请使用 `OnLoad` 收到的 `bridge`。
