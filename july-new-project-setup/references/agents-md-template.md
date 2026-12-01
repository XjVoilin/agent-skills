# AGENTS.md（项目规则）

本工程基于 **July Framework (`com.july.*`)** + **UniTask + YooAsset + HybridCLR + Luban** 构建。所有代码修改与新增必须遵守以下约束。

---

## 一、July.Arch 核心架构铁律

框架通过 `ArchContext.Current` 与 4 个角色 + 普通类组织模块，核心原则是**职责清晰、高度克制、反对机械分层**：

- **System（`SystemBase` / `IUpdatableSystem`）**：模块业务入口、规则判断、跨模块协调，以及**运行态数据的生命周期管理**（如单局 `GameRun` 由 GameplaySystem 持有，不机械塞进 Store）。
- **Store（`StoreBase<TData>`）**：独立维护的业务数据（默认用于长期玩家数据，无论来自本地还是服务器）及其关联索引/缓存。**继承 `StoreBase` 不会自动存档**；需要本地持久化时由组合根显式 `_saveSystem.Persist(store, SaveKeys.Xxx, importance)` 声明，且仍需 `RegisterStore`。
- **Procedure（`ProcedureBase`）**：编排包含异步、等待、动画、过场、网络或广告的**有明确先后顺序**的一次性业务流程（每次 `new`，透传 `CancellationToken`）。
- **View（`UIView` 与 `GameView` 平级）**：只管展示、控件绑定与输入转发，不写核心业务规则。
  - `UIView`：由 `UISystem` 驱动 `OnBeforeOpen` → `OnOpen` → `OnClose` → `OnAfterClose`。
  - `GameView`：场景对象/子组件基类，**框架独占 Unity 的 `Awake/OnDestroy/OnEnable/OnDisable`**，子类只能覆写 `OnViewAwake/OnViewDestroy/OnViewEnable/OnViewDisable`；场景唯一主视图实现 `ISingletonView`。
- **普通类**：仅在能隐藏独立复杂度时用于拆分模块内部实现；**禁止为了形式上的“分层”机械堆叠 DTO、全量只读接口、逐字段转发或无意义快照转换层**。

## 二、硬禁忌清单

- 禁用 `Resources.Load`、`GameObject.Find`、`StartCoroutine` → 统一走 `IResourceSystem`、`ArchContext` / 序列化引用、`UniTask` + `CancellationToken`。
- 禁用自写全屏输入遮罩计数 → 跨步屏蔽输入统一走 `IInputGate.Block(...)`（或项目封装的 `InteractionHelper.Block()`）并配合 `using` 释放。
- 禁止在 `Store` 外部绕过一致性方法直接修改带派生索引/缓存的数据；不要依赖事件订阅顺序来完成同一次数据修改。
- 禁止在业务热更程序集外按模块随意新建 asmdef 或按子目录层层嵌套命名空间。
- 禁止在 `HotUpdateRegistrar.Register()` 里执行异步或初始化逻辑（纯注册，初始化交由 Pipeline 统一驱动）。
- 禁止在 `catch` 中静默吞掉异常或把 `OperationCanceledException` 当作普通业务失败处理。

## 三、C# / Unity 编码偏好

- **类型声明**：类默认 `sealed`（除非显式作为基类）；事件与轻量值对象统一用 `readonly struct`。
- **命名与可见性**：私有字段 `_camelCase`、常量 `PascalCase`；跨模块稳定契约用 `public`，模块内部协作与供测试访问的成员优先用 `internal`（配合 `InternalsVisibleTo`）。
- **Inspector**：序列化字段统一 `[SerializeField] private`，面向策划/美术的调参字段可附简洁中文 `[InspectorName]` / `[Tooltip]`。
- **验证与失败策略**：用户输入、配置、存档、网络与外部数据在边界严格校验；内部代码信任已建立契约，不逐层重复判空兜底。正常业务拒绝返回明确状态/bool，内部违约直接 `throw InvalidOperationException` 快速暴露。
- **日志与注释**：统一使用 `JLogger`；中文注释简洁克制，只说明“为什么/时机约束/职责边界”，不复述代码。

## 四、一手框架文档导航（单一事实来源）

`com.july.*` 包持续演进，涉及具体子系统 API 或边界行为时，**优先直接读取当前工程实际安装的包文档或源码，不凭记忆猜签名**：

- 架构与数据归属：`Library/PackageCache/com.july.arch*/README.md`
- 启动管线、热更清单与资源标签：`Library/PackageCache/com.july.bootstrap*/README.md`
- UI 相机堆叠、输入门禁、`UIDisabledVisual` / `UIArtNumber` / Shader：`Library/PackageCache/com.july.ui*/README.md`
- 功能开关规则：`Library/PackageCache/com.july.features*/README.md`
- 持久化 / 资源 / 网络 / 红点 / 引导等：直接查阅 `Library/PackageCache/com.july.<name>*/Runtime/` 对应基类。

## 五、协作 Skills

- 新增/改造 UI 窗口、`WindowData` 或 GM 预览 → 使用 `july-ui-window`
- 交付业务模块、异步流程、协议/红点/引导扩展或流程测试 → 使用 `july-feature-checklist`

---

## 六、本项目专属信息（新建项目时填写）

- **项目名称与定位**：`<填写游戏名称与核心玩法一句话定位>`
- **核心命名空间**：热更业务 `<ProjectNamespace>` / AOT `<ProjectNamespace>.Aot` / 测试 `<ProjectNamespace>.Tests`
- **关键目录**：
  - 热更入口：`Assets/Game/Scripts/Runtime/HotUpdateRegistrar.cs`
  - 业务模块：`Assets/Game/Scripts/Runtime/Modules/`
  - UI 窗口：`Assets/Game/Scripts/Runtime/Windows/`
  - 协议与网络：`Assets/Game/Scripts/Runtime/Net/`
  - 自动化测试：`Assets/Game/Tests/Editor/`
- **本项目特例 / 历史包袱（如有）**：`<列出不希望新代码效仿的旧写法或特殊约束>`
