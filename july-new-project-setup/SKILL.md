---
name: july-new-project-setup
description: >-
  仅在基于 July Framework 创建全新 Unity 游戏工程、搭建 AOT 与热更启动骨架、配置 Bootstrap/HybridCLR/YooAsset/Luban 冷启动接线，或为新游戏项目生成根目录 AGENTS.md 时使用。日常业务功能开发不触发。
---

# July 新游戏工程起手接线指南

开新游戏 Project 时按以下 5 步搭建标准骨架；具体字段与最新行为以当前工程实际安装的 `Library/PackageCache/com.july.bootstrap*/README.md` 和 `com.july.ui*/README.md` 为准。

## 1. 目录与程序集分层

采用单一热更业务程序集 + 扁平命名空间，不按业务模块拆零散 asmdef：

```text
Assets/Game/
├── Art/                 # 原始美术资产（Shaders/Spines/Textures/Vfx）
├── Res/                 # 运行时可收集资源（Audios/Configs/Fonts/Prefabs/HotUpdateDlls/AOTMetaDlls）
├── ScriptsAot/Runtime/  # Aot.Runtime.asmdef（Namespace: <Project>.Aot）
│   ├── Config/          # GameConfig.cs
│   ├── Entry/           # GameEntry.cs, LaunchUIController.cs
│   └── HybridCLR/       # AOTGenericReferences.cs, link.xml
├── Scripts/
│   ├── Runtime/         # Game.Runtime.asmdef（Namespace: <Project>）
│   │   ├── AssemblyInfo.cs        # InternalsVisibleTo("Game.Editor") 与测试程序集
│   │   ├── HotUpdateRegistrar.cs  # 热更唯一组合根
│   │   ├── LaunchEntryProcedure.cs
│   │   ├── Modules/               # 按业务领域分目录（如 Account/Gameplay/Home/UI/RedDot）
│   │   ├── Windows/               # 各 UI 窗口（含 XxxWindowData）
│   │   ├── Net/                   # HttpHandler 与业务请求 Entity
│   │   ├── Shared/                # Const(SaveKeys/UIWindowID)、Extensions、Utils
│   │   └── GM/                    # #if JULYGF_DEBUG 调试指令
│   └── Editor/          # Game.Editor.asmdef
└── Tests/Editor/        # <Project>.Tests.asmdef（EditMode / 流程级测试）
```

## 2. AOT 极薄入口接线

1. **`GameConfig`**（ScriptableObject）：
   - 组合 `BootstrapConfig`、`UIConfig`、`AudioConfig`、`TipConfig`、`HttpConfig`、`RendererLifecycleConfig` 等配置块。
   - 实现 `IReleaseBootConfig`、`IReleaseResourceConfig`，**直接返回同一个 `Bootstrap.Resource` 与 `Bootstrap.HotUpdate` 实例**，不在构建侧复制配置。
2. **`LaunchUIController`**：实现 `IBootstrapView`（`SetStepInfo`、`ShowFailureAsync`、`PrepareForGame`、`Complete`），只负责展示与返回操作意图。
3. **`GameEntry`**：继承 `BootstrapGameEntry`，在 `ConfigurePipeline(LaunchPipeline pipeline)` 中：
   - 先调用 `ArchContext.Current.RegisterStore(new LaunchStore(_gameConfig));`
   - 非 `JULYGF_DEBUG` 下关闭 `Log` / `Warning` 堆栈；
   - 调用 `Bootstrap.Configure(pipeline, _gameConfig.Bootstrap, _launchUI, AOTGenericReferences.PatchedAOTAssemblyList);`。

## 3. Launch 场景、YooAsset 与 HybridCLR 隐性契约

开新工程最容易踩的 5 个坑，逐项核对：
- [ ] **Launch 场景不进 YooAsset**：`Launch` 保留在 Unity Build Settings 场景列表中随主包携带，不要收集到 YooAsset 包里。
- [ ] **EventSystem 唯一原生模块**：Launch 场景若放了 `EventSystem`，必须只挂载单个原生 `StandaloneInputModule`（`UISystem` 初始化时会接管它并替换为 `JulyStandaloneInputModule`）。
- [ ] **代码标签大小写**：热更 DLL 收集分组为 `HotFix`、标签为 `HotFix`；AOT 元数据收集分组为 `AOTMeta`、标签为 **`AotMeta`**（注意分组名与标签大小写不同）。
- [ ] **启动资源按需收敛**：`Bootstrap.Resource.StartupDownloadTags` 只填进首屏/大厅必需的资源标签；玩法内资源由玩法入口按需下载。
- [ ] **热更清单唯一来源**：热更程序集名单只在 HybridCLR Settings 维护，由 `July.Release` 构建生成 `hybridclr-manifest.json`，不要在 `GameConfig` 里另抄一份名单；`HotUpdate.RegistrarAssembly` / `RegistrarType` 指向项目 `HotUpdateRegistrar`。

## 4. 热更唯一组合根（`HotUpdateRegistrar`）

实现 `IHotUpdateRegistrar`，严格按三段职责编写：
1. `Register()`：**纯注册、不做初始化**。按依赖顺序 `RegisterSystem(...)`（如 `ISerializeSystem` 先于 `SaveSystem`、`UnityInputSystem` 先于 `UISystem`），再 `RegisterStore(...)` 并通过 `_saveSystem.Persist(store, SaveKeys.Xxx, importance)` 显式声明本地持久化 Store。
2. `PreInitializeAsync(ct)`：并发加载 Luban 配置表 JSON、装配 `IConfigSystem` / `ILocalizationSystem` / `IFeatureSystem`。
3. `OnGameLaunch(ct)`：配置 `IUISystem` 的 `IUIWindowProvider`（如 `LubanUIWindowProvider`）与 `IHttpSystem`（读取 `LaunchStore.Current.ServerUrl` 与 `HttpHandler`）、加载常驻主字体（`.MarkPermanent()`）、处理启动登录并 `RunProcedure` 进入首个场景或玩法；全程透传 `ct`。

## 5. 生成新项目根目录 `AGENTS.md`

复制模板 [agents-md-template.md](./references/agents-md-template.md) 到新工程根目录命名为 `AGENTS.md`，将底部“本项目专属信息”的占位符替换为新游戏的实际定位、命名空间、目录索引与测试命令。
