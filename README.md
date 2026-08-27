# Shell++ II Installer

本仓库保存 Xiaomi Band 10 Pro 的 Lua 安装器及其打包资源。多固件运行逻辑位于 `_Lua/main.lua`，目标 bin 由相邻构建器同步到 `_Lua` 和 `resources/_lua/_Lua`。

完整技术文档统一位于 [`../Shellpp-ii/docs/README.md`](../Shellpp-ii/docs/README.md)。安装器资源模型、版本选择和 Supervisor 协议见中央文档中的安装器协议与状态/控制 ABI。

构建器管理两个 Lua 资源目录中的 `shellpp_ii-*.bin`，并从 packaged 目录重建 `resource.bin` 和 `hashCode`。它要求两处 `main.lua` 与图标逐字节一致，但不改写这些共享资源，也不改写 manifest、`uidmap.map` 或编辑器配置。
