# 怎么运行

## 环境

| 项目 | 要求 |
| --- | --- |
| 系统 | Windows 10 / 11，64 位 |
| 显卡 | 支持 DirectX 11 |
| 运行时 | 不需要安装 Unity，也不需要 .NET（自带 Mono） |
| 磁盘 | 约 80 MB |

## 免安装包

1. 从 [Release](https://github.com/1053278842/Unity_Game_JunpFox/releases) 下载 `JumpFox-1.0.0.exe`
2. 双击，选一个空文件夹解压
3. 运行 `JumpFox.exe`

解压后目录里要有：

```
JumpFox.exe
UnityPlayer.dll
UnityCrashHandler64.exe
JumpFox_Data/
MonoBleedingEdge/
```

只把 `JumpFox.exe` 单独拷走是跑不起来的。

## 启动配置窗口

第一次运行会先弹 `JumpFox Configuration`：

- `Screen`：分辨率，默认 `1280 x 720`
- `Windowed`：勾选为窗口模式，取消为全屏
- `Graphics`：画质，默认 `Ultra`
- `Play!`：进游戏；`Quit`：退出

选择会记在注册表里，下次启动不再询问。想重新选，删除注册表项 `HKCU\Software\Dargon\JumpFox` 再启动。

## 从仓库运行

```powershell
.\JumpFox.exe
```

同样要求整个目录完整。

## 关卡

- `Level0` → `Level1` → `Level2`，通关自动切下一关。
- 掉进深坑会从当前关重来。