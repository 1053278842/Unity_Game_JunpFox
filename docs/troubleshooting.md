# 常见问题

## 双击 exe 没反应 / 闪退

先确认整个目录完整：

- `JumpFox.exe`
- `UnityPlayer.dll`
- `UnityCrashHandler64.exe`
- `JumpFox_Data/`
- `MonoBleedingEdge/`

单独拷 exe 是跑不起来的。

## 提示找不到 UnityPlayer.dll

同上，exe 必须和 `UnityPlayer.dll` 在同一目录。

## 启动后黑屏

- 显卡驱动太旧，DirectX 11 不可用；更新驱动。
- 远程桌面/虚拟机里可能没有 3D 加速，换本机运行。
- 分辨率选得比屏幕大，删除 `HKCU\Software\Dargon\JumpFox` 后重选。

## 配置窗口不出现，直接进游戏

配置窗口只在第一次运行（或注册表项缺失时）出现。想重新选：

```powershell
reg delete "HKCU\Software\Dargon\JumpFox" /f
```

再启动 `JumpFox.exe`。

## 画面模糊 / 窗口很小

Unity 2019 的窗口是固定分辨率渲染再缩放。把配置窗口里的分辨率改成和屏幕一致，或者取消 `Windowed` 全屏。

## 杀毒软件报毒

`UnityCrashHandler64.exe` 是 Unity 自带的崩溃上报程序，容易被误报，加白名单即可。

## 能改按键吗

打包产物没有配置界面，按键写死在 `Assembly-CSharp.dll` 里，需要原工程才能改。