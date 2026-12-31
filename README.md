# SgrMystiaAssistant

给[《东方夜雀食堂》](https://store.steampowered.com/app/1584090/)的稀客加上口味提示。营业时按 **H**，就能在稀客头顶查看喜欢和讨厌的料理标签，在订单里查看本次要求和酒水偏好。

**[下载 SgrMystiaAssistant-v1.0.1-rc.2.dll](https://github.com/ShigureYuki/SgrMystiaAssistant/releases/download/v1.0.1-rc.2/SgrMystiaAssistant-v1.0.1-rc.2.dll) · [更新说明](https://github.com/ShigureYuki/SgrMystiaAssistant/releases/tag/v1.0.1-rc.2)**

## 安装

当前为预发布版，适配 Windows x64 版《东方夜雀食堂》RELEASE 4.4.0e 和 BepInEx Unity IL2CPP 6.0.0-be.788。

1. 已安装对应版本的 BepInEx 可直接跳到下一步。首次安装请在 [BepInEx 构建页](https://builds.bepinex.dev/projects/bepinex_be) 选择 **Unity IL2CPP / Windows x64**，解压到游戏根目录。启动一次游戏，等主菜单出现后退出。
2. 关闭游戏，将 `SgrMystiaAssistant-v1.0.1-rc.2.dll` 放入游戏目录下的 `BepInEx/plugins`。升级时把旧版 DLL 移出插件目录及其子目录。
3. 启动游戏，进入夜间营业，按 **H**。看到「小助手已启用！」后，就可以查看稀客提示。

## 怎么看提示

| 位置 | 显示内容 |
| --- | --- |
| 稀客头顶 | 第一行是喜欢的料理标签，第二行是讨厌的料理标签 |
| 料理订单 | 在原版点单文字后补充本次要求的标签，以及稀客喜欢和讨厌的料理标签 |
| 酒水订单 | 在原版点单文字后补充稀客喜欢的酒水标签 |

**每次启动游戏时默认关闭。** 营业中随时可以按 H 切换。已经入座的稀客也会在启用时补上头顶提示，再按一次 H 会清除浮动提示。

如果已显示启用通知，但桌上没有提示，先确认在座的是稀客。普通客人不显示这组口味标签。若按 H 没有通知，可在 `BepInEx/LogOutput.log` 中搜索 `SgrMystiaAssistant`，确认插件是否加载。

## 单机与联机

小助手可以单独使用。联机时，每位玩家在自己的游戏里按 H 控制提示，不需要房主统一开启。独立服务端无需安装小助手。

- [SgrMystia v2.0.0-rc.2](https://github.com/ShigureYuki/SgrMystia/releases/tag/v2.0.0-rc.2) 提供多人联机。小助手会等游戏实际执行顾客离桌逻辑后再移除提示。
- [MystiaExpansion v1.1.0-rc.2](https://github.com/ShigureYuki/MystiaExpansion/releases/tag/v1.1.0-rc.2) 用于加载自定义稀客、料理与剧情等资源。

开发时可从[快捷键与开关](PluginManager.cs)和[订单文字与离桌处理](Patches.cs)查看实现。

## 从源码构建

使用 .NET 10 SDK，目标框架为 .NET 6。先启动一次装有 BepInEx 的游戏，生成 `BepInEx/interop`。在仓库根目录执行以下命令，将 `GamePath` 换成自己的游戏目录。

```powershell
dotnet build SgrMystiaAssistant.csproj -c Release -p:DeployToGame=false -p:GamePath="D:\SteamLibrary\steamapps\common\Touhou Mystia Izakaya"
```

构建产物为 `bin/Release/SgrMystiaAssistant-v1.0.1-rc.2.dll`。省略 `-p:DeployToGame=false` 时，项目会直接输出到游戏的插件目录。

## 鸣谢

- 第一原作：**ZUN@上海アリス幻樂団**
- 第二原作：**[东方夜雀食堂 / Touhou Mystia’s Izakaya](https://store.steampowered.com/app/1584090/)**
- [meta大人](https://github.com/MetaMikuAI)和[棒棒糖大人](https://github.com/AnYiEE)
