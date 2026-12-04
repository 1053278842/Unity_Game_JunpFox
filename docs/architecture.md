# 打包结构

## 引擎与场景

| 项 | 值 |
| --- | --- |
| Unity 版本 | 2019.1.0f2 |
| 产品名 | JumpFox |
| 公司名 | Dargon |
| 场景 | `Assets/Scenes/Level0.unity`、`Level1`、`Level2` |
| 分辨率 | 默认 1280×720，窗口化 |

版本号是从 `JumpFox_Data/globalgamemanagers` 里读出来的；场景名也来自同一个文件。

## 目录

```
JumpFox/
├── JumpFox.exe                 # 启动器
├── UnityPlayer.dll             # Unity 运行时
├── UnityCrashHandler64.exe     # 崩溃上报
├── JumpFox_Data/
│   ├── Managed/                # Assembly-CSharp.dll 等托管程序集
│   ├── Resources/              # Resources.Load 用到的资源
│   ├── level0 / level1 / level2# 三个场景的序列化数据
│   ├── sharedassets*.assets    # 共享贴图、材质、音频
│   ├── resources.assets        # 内置资源
│   ├── globalgamemanagers      # 全局配置、场景列表、版本号
│   └── app.info                # 产品名 / 公司名
├── MonoBleedingEdge/           # Mono 运行时（lib 等）
└── README.md
```

## 为什么没有源码

仓库是**构建产物**，不是 Unity 工程：

- 没有 `Assets/` 目录，也就没有场景、脚本、预制体的源文件；
- 没有 `ProjectSettings/`，无法直接用 Unity 打开；
- 游戏逻辑在 `JumpFox_Data/Managed/Assembly-CSharp.dll` 里，是编译后的 IL，没有对应 C# 源码。

整理时在 E 盘按 `Level0.unity`、`JumpFox` 目录名做过搜索，没有找到工程目录，所以只能保留可运行的包。

## 想改游戏怎么办

- **只改分辨率/画质**：删除 `HKCU\Software\Dargon\JumpFox`，重启 exe 会重新弹配置窗口。
- **改数值/关卡**：需要原 Unity 工程；没有源码时只能反编译 `Assembly-CSharp.dll`（不推荐，也不在本仓库范围内）。
- **换图标/文案**：`JumpFox_Data` 里的资源是序列化的，直接替换容易损坏，不建议手改。