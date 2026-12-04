# 相对原版的改动

原仓库只有 Unity 打包产物（`JumpFox.exe`、`JumpFox_Data`、`MonoBleedingEdge`、`UnityPlayer.dll`）和一份 4 行的 README，没有文档、截图和 Release。

## 新增

| 文件 | 说明 |
| --- | --- |
| `README.md` | 重写成落地页：定位、GIF、玩法、Quick Start、打包结构 |
| `docs/getting-started.md` | 运行方式、配置窗口、关卡 |
| `docs/usage.md` | 操作、规则、界面 |
| `docs/architecture.md` | Unity 版本、场景、目录结构、为什么没有源码 |
| `docs/troubleshooting.md` | 黑屏、缺 DLL、配置窗口、误报 |
| `docs/images/gameplay.gif` | 20 帧游戏 GIF |
| `docs/images/cover.png` | 游戏截图 |
| Release | `JumpFox-1.0.0.exe` 自解压免安装包 |

## 源码排查

整理时在 E 盘找过：

- 按 `Level0.unity` 全盘（深度 4）搜索：0 个结果；
- 按 `JumpFox` 目录名（深度 3）搜索：只命中 `E:\FoxGame\JumpFox_Data`（打包产物）；
- 逐一检查了 `E:\!UnityItem`、`E:\AngryBird`、`E:\tablescreen`、`E:\Tankgame` 等 Unity 工程：场景名都对不上。

结论：源码没有随包保留，仓库只能作为可运行的构建产物。

## 没有改的部分

- 游戏本体、关卡、资源、配置窗口全部保持原样。
- 没有改 `Assembly-CSharp.dll`，也没有替换任何素材。