# 影境转生红莲大人，开局遇见理智孽奇拔

《影之刃零》（PBZ）红莲角色Mod、星刃外观适配，以及迅驰模式。

## 下载

**红莲主包：[V14.0.0 测试版](https://github.com/DeaAnchora/pbz-scarlet-mod-releases/releases/tag/v14.0.0)** · [下载完整ZIP](https://github.com/DeaAnchora/pbz-scarlet-mod-releases/releases/download/v14.0.0/PBZ-Scarlet-v14.0.0-full.zip) · [版本说明](docs/V14.0.0.md)

主包包含旗袍、毛衣、优雅裙装及近期星刃适配。优雅裙装改进了织物光泽、袖子与背部飘带的纱质层次，以及双腿和裙摆的动态避让。默认旗袍，按N依次切换外观。

请下载Release的**附件ZIP**。GitHub自动生成的`Source code (zip)`和`Source code (tar.gz)`只包含仓库文档，不能用于安装Mod。

## 安装

1. 完全退出游戏。
2. 解压完整ZIP，保持全部目录结构。
3. 将解压后的完整Mod文件夹放入PBZ游戏根目录，与`platform`、`ProjectPBZ`文件夹同级，再运行Mod文件夹内的`安装.cmd`。
4. 安装完成后再启动游戏。快捷键可在`快捷键设置.lua`中调整。

```text
影境转生红莲大人，开局遇见理智孽奇拔/
├─ 安装.cmd
├─ 卸载.cmd
├─ 快捷键设置.lua
├─ 说明.txt
└─ Mod文件/
```

包内包含UE4SS运行文件及完整的`Mod文件/UE4SS-FirstInstall/`，无需从旧包补文件。本包支持首次安装，也支持从受管理文件与发布基线一致的 V13.0.0 直接升级。正在使用 V12.1.1 或更早版本，以及其他非基线版本的玩家，请保留备份及个人快捷键配置，先用对应版本的卸载入口卸载，再安装 V14.0.0。安装器会检查已有文件、保留配置并创建备份；遇到冲突提示请保留信息并反馈，不要强制覆盖。

安装与独立回退支持游戏根目录及上级的本地目录联接、符号链接和系统卷挂载入口。游戏内部受管路径单独重定向仍会拒绝；Windows PowerShell 5.1过长路径会在写入前提示。

## 本版更新与已知问题

- 修复蹲伏动作下的头部姿态异常（`ScarletCrouchHeadV136_31_P`），同步更新 `PBZScarletGripPublisher` 与外观、动作脚本。
- 新增实机面部表现与 CG 实时口型同步，优化过场及预览交互；保留 **F8** 触发 9 秒面部预览。
- 新增前后发独立切换与三档发丝物理精简（`ScarletHairTrimV143_30_P`）：支持 **Alt+0** 切换短发 / 完整长发、**Alt+5** 独立切换前侧发显隐，自动匹配三档发丝物理并记忆状态。
- 优化角色肤质与眼部材质参数，并集成红莲柔光补光灯模块 **ScarletSoftLight v2.0.1**（**Alt+6** 开关、**Alt+7 / Alt+8** 调档、**Alt+9** 切换色调）。

部分复杂动作中，袖口与裙料仍可能偶发穿插。星刃光泽、肤质、花纹及柔光补光的实际表现可能受游戏版本、场景曝光与画质设置影响。

[V14.0.0 版本说明](docs/V14.0.0.md) · [V13.0.0 版本说明](docs/V13.0.0.md)

## 迅驰模式（可选）

**[迅驰模式V9.0.9测试版](https://github.com/DeaAnchora/pbz-scarlet-mod-releases/releases/tag/swift-v9.0.9)** · [下载完整ZIP](https://github.com/DeaAnchora/pbz-scarlet-mod-releases/releases/download/swift-v9.0.9/PBZ-Swift-Mode-v9.0.9-full.zip) · [安装与快捷键说明](docs/Swift-Mode-V9.0.9.md)

迅驰是红莲角色的独立附加模块，需要先安装红莲主包。目前支持白旗袍和毛衣外观，默认关闭；按**F10**或同时点按**LB+RB**切换。它单独下载、安装，不会随主包默认启用。

如需显式指定游戏目录，或使用PowerShell 7处理较长路径，请在包含`安装.cmd`的完整包文件夹中打开终端，执行下面的命令。示例路径请替换为自己的PBZ游戏根目录：

```powershell
pwsh -NoProfile -ExecutionPolicy Bypass -File ".\Mod文件\安装管理.ps1" -Action Install -GameRoot "D:\Games\PBZ"
```

## 卸载与回退

退出游戏后运行`卸载.cmd`，或使用本次备份目录中的`回退到安装前.cmd`。V14.0.0 备份位于游戏根目录`ModBackups/ScarletV14000/`。

回退会恢复安装前文件，并移除本次新增的 Mod 专属文件；共用框架和快捷键设置会保留。请保留完整备份目录；移走安装包后仍可使用备份内的独立入口。文件被手动修改或备份损坏时会停止，避免覆盖改动。

## 校验与反馈

V14.0.0 完整包 `PBZ-Scarlet-v14.0.0-full.zip` 的 SHA-256：

```text
7035ceadc69fa2a5314297dd8f78b00a1c6462e45ccd4bc3b3f03fde2bc5e390
```

Release附件另有`SHA256SUMS.txt`。遇到问题请通过[Issues](https://github.com/DeaAnchora/pbz-scarlet-mod-releases/issues)反馈版本、外观、武器、操作步骤、截图或对应时间的日志。UE4SS原始许可证随包保留。
