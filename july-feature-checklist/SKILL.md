---
name: july-feature-checklist
description: >-
  在基于 July Framework 的 Unity 项目中实现、重构或交付业务模块、玩法流程、异步 Procedure、网络协议、红点、引导、功能开关或流程级单元测试时使用，用于核对组合根接线、异步取消边界与验收测试。
---

# July 功能交付与自查清单

本清单聚焦“写完业务模块或游戏流程后容易遗漏的工程边界”，不重复项目 `AGENTS.md` 中的基础架构原则与 C# 风格。涉及具体框架包 API 时，直接读取当前工程 `Library/PackageCache/com.july.*` 内的 `README.md` 或源码，以实际安装版本为准。

## 1. 组合根接线与依赖顺序

检查热更组合根（如 `HotUpdateRegistrar`）：
- [ ] **System 注册顺序正确**：被依赖的基础 System（如 `ISerializeSystem` → `SaveSystem`、`IInputGate` → `UISystem`、`HttpPendingQueueStore` → `HttpSystem`）必须先于依赖方注册；`Register()` 中**只注册不做初始化**。
- [ ] **Store 持久化显式声明**：需要本地存档的 Store 通过 `_saveSystem.Persist(store, SaveKeys.Xxx, importance)` 包装，**同时仍调用 `ctx.RegisterStore(...)`**；仅服务端权威或内存态 Store 不声明持久化。
- [ ] **SaveKey 唯一且归档**：新存档键统一登记在项目的 `SaveKeys` 常量类中，避免魔法字符串。
- [ ] **GM 注册隔离**：调试命令类放 `#if JULYGF_DEBUG` 下并在组合根注册，确保正式包零残留。

## 2. 数据一致性与事件边界

- [ ] **派生状态同处维护**：若 Store 维护了 `HashSet`/字典索引或缓存，修改必须走 Store 内部方法保证一致后再 `MarkDirty()` 与 `Publish(...)`；服务端全量覆盖走 `ReplaceData(...)` 并检查是否需覆写 `OnDataReplaced()`。
- [ ] **查询不缓存旧运行引用**：读取 `System.CurrentRun` 或 `Store.GetData()` 的代码在异步 `await` 恢复后重新查询当前实例，不把旧轮次操作作用到新一轮。
- [ ] **事件只广播事实**：不依赖事件订阅顺序来完成同一次数据修改；有明确先后顺序的异步步骤统一由 `ProcedureBase` 编排。

## 3. 异步流程、取消与输入门禁

- [ ] **取消令牌透传**：所有 `ProcedureBase` 和异步方法透传 `CancellationToken ct`；绑定单局/单关生命周期的流程使用 `CancellationTokenSource.CreateLinkedTokenSource(ct, run.Token)`（或 `levelToken`）。
- [ ] **先失效再取消**：释放运行对象（如 `ReleaseLevel`）时，先将公开引用置 `null`，再调用 `cts.Cancel()` / `Dispose()`，防止同步恢复的续体读到半销毁对象。
- [ ] **取消与业务失败分流**：`catch` 块中不把 `OperationCanceledException` 当成普通业务失败弹窗或回退大厅；不丢弃无取消能力的底层任务来伪装取消。
- [ ] **输入门禁必配对释放**：跨步阻塞输入统一使用 `using (InteractionHelper.Block())`（即 `IInputGate.Block(...)`），保证异常和取消路径也能归还阻断深度，等待玩家操作时门禁深度必须回到 0。
- [ ] **资源句柄可回收**：临时加载用 `using var handle = ...`，常驻资源显式 `.MarkPermanent()`，无悬空未释放句柄。

## 4. 关联子系统扩展核对（按需）

改动若涉及以下扩展点，先确认当前工程所用框架基类契约再接入：
- [ ] **HTTP 协议**：明确 `IsOptimistic`（乐观队列 vs 悲观阻塞）；回包 `OnResponse()` 中保持健壮与日志可定位，避免静默失败。
- [ ] **红点**：接入 `RedDotSystemBase`（静态键注册或动态 `IRedDotRegistrar`），确认触发刷新的事件已全部覆盖。
- [ ] **引导**：接入 `GuideSystemBase`（`GuidePlan` / `IGuideStartCondition` / 步骤 `ProcedureBase`），确认退出或切关时调用 `StopAsync()` 且不残留输入阻断。
- [ ] **功能开关**：自定义条件继承 `IFeatureRule` 并在项目 `FeatureSystemBase.CreateProjectRules()` 注册，确认规则 ID 与配表枚举一致且无重复。

## 5. 流程级验证与测试

- [ ] **优先写端到端流程测试**：涉及核心状态机、协议状态流转、异步取消、引导提交或输入门禁的功能，在 `Tests/Editor` 中补充基于真实 `ArchContext` 的测试，仅替换外部 SDK、网络、场景、UI 边界。
- [ ] **至少覆盖三类用例**：正常主路径、业务拒绝路径（前置条件不满足）、取消/异常中断路径（验证状态清理且 `IInputGate` 深度归零）。

编写流程级测试时，按需查阅范本：[flow-test-pattern.md](./references/flow-test-pattern.md)。
