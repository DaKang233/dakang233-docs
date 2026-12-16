# 安装与版本

## 前置版本

| 组件 | ACE 0.2.3 | ACE 0.2.4 |
|---|---|---|
| Minecraft | 1.21.1 | 1.21.1 |
| NeoForge | 21.1.251 或更高（21.1.x） | 21.1.251 或更高（21.1.x） |
| Applied Energistics 2 | 19.2.x | 19.2.x |
| Create | 6.0.10.x | 6.0.10.x |
| Create: Crafted Beginning | 0.1.1–0.1.2 | 0.2.x（已验证 0.2.0） |
| MEGA Cells | 4.11.x，**可选**；仅 1M–256M 元件默认配方需要 | 4.11.x，**可选**；仅 1M–256M 元件默认配方需要 |

**按整合包中已安装的 CCB 版本选择 ACE：**仍使用 CCB 0.1.1 或 0.1.2 时，请保留 ACE 0.2.3；CCB 0.2.x 使用 ACE 0.2.4。ACE 0.2.4 的构建与服务端测试针对 CCB 0.2.0，其他 0.2.x 版本尚需按整合包实际组合回归。

以上范围也写进模组的 `neoforge.mods.toml`，版本不符时 NeoForge 会提示依赖不兼容。MEGA Cells 是可选的配方前置：不安装时基础 1k–256k 元件和其他功能照常工作。

## 安装

1. 安装 **Minecraft 1.21.1** 与 **NeoForge 21.1.251 或更高的 21.1.x 版本**；
2. 按上表放入匹配版本的 AE2、Create、CCB 和 ACE；
3. 如需默认的 1M–256M 配方，再加入 `megacells-4.11.x.jar`；不安装 MEGA Cells 也可启动和使用基础元件；
4. 启动游戏。

> 在前置模组已兼容现有存档的情况下，只安装 ACE 不要求新建世界，也不需要额外资源包。若同时升级 CCB，请先看下方的存档兼容性警告。服务端需安装与客户端匹配的模组。

## 下载与校验

- [ACE v0.2.4 发布页](https://github.com/DaKang233/AppliedCraftedEnergistics/releases/tag/v0.2.4) · [直接下载 JAR](https://github.com/DaKang233/AppliedCraftedEnergistics/releases/download/v0.2.4/appliedcraftedenergistics-0.2.4.jar)
- 文件名：`appliedcraftedenergistics-0.2.4.jar`
- 文件大小：301,082 字节
- SHA-256：`5930c3aa45f39948ec9a2e1e970a0828b5165a7be5277f71f2b6d79c374e373a`

可在下载后使用 `sha256sum appliedcraftedenergistics-0.2.4.jar`（Linux/macOS）或 `Get-FileHash .\appliedcraftedenergistics-0.2.4.jar -Algorithm SHA256`（PowerShell）核对。ACE 0.2.3 及更早版本的文件请从对应 [GitHub Releases](https://github.com/DaKang233/AppliedCraftedEnergistics/releases) 页面获取。

## 从 0.2.3 升级到 0.2.4

::: warning CCB 0.1.x 存档不能直接用 CCB 0.2.0 打开
[CCB 0.2.0 发布说明](https://www.curseforge.com/minecraft/mc-mods/create-crafted-beginning/files/10279473)明确指出旧世界不兼容。从 CCB 0.1.x 升到 0.2.0 时，请保留原整合包和存档，另建世界测试，不要用新版打开旧存档。要继续玩原有的 CCB 0.1.1 或 0.1.2 存档，请保留对应的 CCB 版本与 ACE 0.2.3。
:::

1. 确认目标整合包使用 **CCB 0.2.x**，且当前存档与该 CCB 版本兼容。继续使用 CCB 0.1.1 或 0.1.2 时不要换用 ACE 0.2.4，应保留 ACE 0.2.3；
2. 完全退出游戏和启动器，再替换 `mods/` 里的 ACE JAR；
3. 同时更新客户端和服务端的 ACE 版本，然后启动游戏并检查 `logs/latest.log`。

0.2.4 主要适配 CCB 0.2 管网的端口身份和休眠唤醒机制，并修复接口、P2P 及总线的若干传输边界问题。该版本的服务端 GameTest 使用 CCB 0.2.0；升级其他 CCB 0.2.x 小版本后，建议在目标整合包中回归测试气体网络。发布包不会替换 CCB 自带的旧滤网配方；CCB 0.2.0 的两条旧配方可能仍会在日志中报告解析错误。

## 从 0.1.x 升级到 0.2.x

- 旧 ME 气体接口 8 kL 缓冲罐中的气体会自动转入新接口的第一个空槽；九槽都满时会在日志记录并丢弃未能迁移的气体；
- 旧的单设备模式和供给压力设置不再使用，改为逐槽设置；
- 0.2.4 必须与 CCB 0.2.x 配套。若整合包仍固定 CCB 0.1.1/0.1.2，请先留在 ACE 0.2.3。

## 升级注意

- **先完全退出游戏，再替换 `mods/` 里的 JAR。** 在运行中覆盖 JAR 会使 JVM 已打开的文件与磁盘内容错位，之后懒加载可能出现 `NoClassDefFoundError`；
- 升级前备份整合包和存档，替换后重启游戏。仅更换 ACE 且前置模组仍与存档兼容时，可继续使用现有存档；备份不能让 CCB 0.1.x 的存档兼容 CCB 0.2.0。

## 验证安装是否成功

进入游戏后，如果模组加载正常：

- 创造模式物品栏里能看到“气体存储元件”等物品；
- 任意物品栏界面按 `G` 能打开 GuideME 教程；
- `logs/latest.log` 里会出现以 `Applied Crafted Energistics:` 开头的初始化日志。
