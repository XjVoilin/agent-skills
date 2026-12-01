---
name: july-ui-window
description: >-
  在基于 July Framework 的 Unity 项目中新建或改造 UI 窗口、设计 WindowData、接入 UIView 生命周期、配置窗口打开选项或编写 GM 界面预览时使用。
---

# July UI 窗口开发作业流

在基于 July Framework 新增或修改业务 UI 窗口时，按本流程执行；涉及具体组件或 Shader 细节（如 `UIDisabledVisual`、`UIArtNumber`、`UITextReveal`、URP 相机堆叠）时，先查阅当前工程 `Library/PackageCache/com.july.ui*/README.md`，以实际安装包版本为准。

## 1. 先判定是否需要 `WindowData`

- **有业务展示状态、动态列表、或需要 GM/测试切换样例的窗口**：必须配套 `XxxWindowData`。
- **无参数的静态说明窗口**（如纯文本协议、静态 Waiting 窗）：可直接打开，不强行建 `WindowData`。

## 2. 严格遵守 `WindowData` 职责边界

| 归属 | 职责 |
| :--- | :--- |
| **业务 Store / System / Procedure** | 判断业务事实，处理购买、发奖、已读标记与持久化写入 |
| **`XxxWindowData`** | 接收可独立构造的展示输入，推导窗口专属的排序、分组、计数与可见性 |
| **`UIView`（窗口脚本）** | 绑定控件、加载展示资源、订阅/解绑事件、把用户交互转发给 System 或 Procedure |

核心约束：
1. **无副作用**：构造与读取 `WindowData` 不得产生业务写入、网络请求或持久化副作用。
2. **共享构建路径**：提供能直接接收原始展示数据的构造函数或工厂（供 GM 预览和测试注入样例状态）；正式流程通过无参构造或工厂从业务模块读取数据，并复用同一套派生规则（排序、分组、计数）。
3. **相同输入同首屏**：相同展示输入在相同语言和主题下必须渲染出完全一致的初始画面。

## 3. 编写 `UIView` 窗口类

1. 继承 `July.UI.UIView` 并声明为 `sealed`；需要在窗口内触发 `Procedure` 时显式实现 `ICanRunProcedure`。
2. 遵循四段生命周期钩子（`UIView` 关闭时自动清理 `this.Subscribe` 订阅，但按钮 `onClick` 与手动创建的材质/资源需自行释放）：
   - `OnBeforeOpen()`：取 `GetData<XxxWindowData>()`（必填数据时缺失直接 `throw InvalidOperationException`）、绑定按钮监听、订阅事件、完成首屏刷新。
   - `OnOpen()`：打开动画结束、面板可交互后的补充逻辑。
   - `OnClose()`：解绑 `onClick` 监听、执行必要的业务收尾（如标记已读、通知上级系统返回；注意防 `ArchContext.Current == null`）。
   - `OnAfterClose()`：关闭动画结束、即将销毁前清理动态创建的 `Material` 或临时句柄。
3. **实时刷新方式**：窗口内收到业务事件后，**先更新或重建 `_data`，再刷新受影响的控件**；不要绕过 `WindowData` 在 View 里另算一套业务状态。
4. **按钮与置灰**：优先使用 `UISmartButton` 与 `UIDisabledVisual`；同一套属性只由一个所有者驱动，不混用旧的 `UIGrayGroup` / `UISmartButtonGray` 与 `UIDisabledVisual`。
5. **图片与文本**：
   - 动态图片通过项目 `IResourceSystem`（或 `ResourceExtensions`）绑定到 `GameObject` 生命周期，禁止 `Resources.Load`。
   - 文案走 `ILocalizationSystem`，避免硬编码展示文案。
6. **输入阻断**：弹窗需要阻断玩法输入时走窗口配置的 `BlockGameplayInput`；临时流程遮挡走 `IInputGate.Block(...)`，禁止自写全局透明遮罩计数。

## 4. 窗口元数据与接入清单

新增一个窗口时，核对以下 4 处是否齐备：
1. **窗口 ID**：在项目的 `UIWindowID`（或对应常量表）登记唯一整数 ID。
2. **配表元数据**：在 Luban 窗口表（如 `TbUIWindow`）配置窗口名、层级 `UiLayer`、队列模式 `QueueMode`、开关动画、背景遮罩、点击空白关闭与安全区设置（由项目 `IUIWindowProvider` 读取）。
3. **Prefab 与资源收集**：确保窗口 Prefab 已纳入对应 YooAsset 收集组/Tag（启动必需进启动 Tag，玩法内按需下载）。
4. **GM 预览入口（推荐）**：在 `#if JULYGF_DEBUG` 下新增 `[GMCategory]` / `[GMCommand]`，直接构造关键边界状态（空态、单条、满态、锁定态）的 `WindowData` 打开窗口，验证首屏一致性。

## 参考模板

从零创建带 `WindowData` 和 GM 预览的新窗口时，按需查阅精简范本：[window-template.md](./references/window-template.md)。
