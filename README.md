# JumpFox

**跟着教程做的小狐狸平台跳跃：自动向前跑，跳过树桩和房子，吃金币。**

大二时跟着 B 站「麦口」的 Unity 教程做的 2D 平台游戏。仓库里是 Windows 打包产物（Unity 2019.1.0f2），源码没有保留。

![游戏画面](docs/images/gameplay.gif)

## 这是什么

一个 1280×720 的横版小游戏：狐狸自动向右跑，按空格跳过障碍和深坑，吃到金币加分，掉下去就重来。

启动时会先弹一个 Unity 配置窗口（分辨率、画质），点 `Play!` 进游戏。共 3 个关卡。

## 能干什么

- **直接玩**：Release 里是免安装包，解压后双击 `JumpFox.exe` 即可。
- **三关可选**：`Level0`、`Level1`、`Level2` 三个场景，通关自动进入下一关。
- **窗口化 / 分辨率**：启动配置窗口里可以选 1280×720、1600×900 等，默认窗口化。
- **暂停**：右上角 `PAUSE` 按钮。
- **移植参考**：`JumpFox_Data` 里有完整的场景、资源和托管程序集，可以看一个 Unity 2D 项目是怎么组织的。

## Quick Start

**直接玩（推荐）**

1. 从 [Release](https://github.com/1053278842/Unity_Game_JunpFox/releases) 下载 `JumpFox-1.0.0.exe`
2. 双击，选一个空文件夹解压
3. 运行解压出来的 `JumpFox.exe`，在配置窗口点 `Play!`

**从仓库运行**

```powershell
.\JumpFox.exe
```

需要整个目录（`JumpFox_Data`、`UnityPlayer.dll`、`MonoBleedingEdge`）在一起，不能只拿 exe。

## 怎么玩

| 操作 | 说明 |
| --- | --- |
| `空格` | 跳跃（可以连跳） |
| 右上角 `PAUSE` | 暂停 / 继续 |
| 掉进深坑 | 从当前关重来 |

- 狐狸自动向前跑，不需要按方向键。
- 金币碰到就加分，左上角显示 `Score`。
- 三个关卡切换时场景会重新加载。

## 怎么实现的

仓库是**打包产物**，不是 Unity 工程：

```mermaid
flowchart LR
    A["JumpFox.exe"] --> B["UnityPlayer.dll"]
    A --> C["JumpFox_Data"]
    C --> D["level0 / level1 / level2<br/>三个场景"]
    C --> E["Managed<br/>Assembly-CSharp.dll"]
    C --> F["Resources / sharedassets<br/>贴图、音频、预制体"]
    A --> G["MonoBleedingEdge<br/>Mono 运行时"]
```

- 引擎：Unity 2019.1.0f2（`globalgamemanagers` 里能读到版本号）。
- 场景：`Assets/Scenes/Level0.unity`、`Level1`、`Level2`。
- 逻辑在 `JumpFox_Data/Managed/Assembly-CSharp.dll` 里，没有对应的 C# 源码。
- 没有 `Assets/`、`ProjectSettings/`，所以不能直接用 Unity 打开修改。

## 文档

- [怎么运行](docs/getting-started.md)：配置窗口、分辨率、运行要求
- [玩法说明](docs/usage.md)：操作、关卡、计分
- [打包结构](docs/architecture.md)：Unity 构建目录、场景、程序集
- [常见问题](docs/troubleshooting.md)：黑屏、缺 DLL、配置窗口
- [相对原版的改动](docs/changes.md)：这次补了什么

## 说明

- 游戏是跟着 B 站教程做的，美术和关卡设计来自教程，仅作学习记录。
- 仓库只保留可运行的打包产物；源码在整理时没有找到（E 盘全盘搜过 `Level0.unity` 和 JumpFox 工程目录）。
- 没有做代码签名，Windows 可能提示未知发布者。

<details>
<summary>English</summary>

A 2D platformer made with Unity 2019.1.0f2 while following a Bilibili tutorial. The fox runs automatically; press Space to jump, collect coins, and clear three levels. This repository ships the Windows build (no Unity project sources); the release is a self-extracting portable package.

</details>