# July 流程级单元测试范本（真实 ArchContext + 仅替外部边界）

在测试业务 System、Store 与 `ProcedureBase` 时，优先装配真实 `ArchContext` 与真实业务模块，只用轻量 Fake 替换外部边界（时钟、输入门禁、HTTP、UI、资源、场景、平台 SDK）。

## 1. 隔离测试世界（`World : IDisposable`）

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using Cysharp.Threading.Tasks;
using July.Arch;
using July.Config;
using July.Input;
using NUnit.Framework;
using UnityEngine.TestTools;

namespace ProjectNamespace.Tests
{
    public sealed class ExampleFlowTests
    {
        private World _world;

        [SetUp]
        public void SetUp() => _world = new World();

        [TearDown]
        public void TearDown() => _world?.Dispose();

        // 同步规则 / 纯计算测试
        [TestCase(0, false)]
        [TestCase(1, true)]
        public void RuleChecksBoundary(int input, bool expected)
        {
            Assert.That(_world.System.CanExecute(input), Is.EqualTo(expected));
        }

        // 异步 Procedure / 取消 / 输入门禁测试
        [UnityTest]
        public System.Collections.IEnumerator FlowReleasesInputGateOnCompletion()
            => UniTask.ToCoroutine(async () =>
            {
                await _world.Context.RunProcedure(new ExampleFlowProcedure());

                Assert.That(_world.Gate.Depth, Is.Zero, "流程结束或等待玩家操作时不能残留输入阻断。");
                Assert.That(_world.System.State, Is.EqualTo(ExampleState.Ready));
            });

        private sealed class World : IDisposable
        {
            internal readonly ArchContext Context = new();
            internal readonly FakeInputGate Gate = new();
            internal readonly ExampleSystem System = new();

            internal World()
            {
                // 1. 装载真实配置表（支持按测试覆写关键字段）
                // var config = new ConfigSystem();
                // config.SetMainProvider(new DictionaryConfigProvider(tables));

                // 2. 注册真实 Store 与业务 System，仅替掉外部 I/O 边界
                Context.RegisterStore(new ExampleStore());
                Context.RegisterSystem(Gate);
                Context.RegisterSystem(System);

                Context.InitializeAsync().GetAwaiter().GetResult();
            }

            public void Dispose()
            {
                Context.Shutdown();
            }
        }
    }
}
```

## 2. 推荐重点断言项

1. **状态归属**：确认单局运行态在结束后已清理，长期进度正确写入 Store 并触发 `DirtyMarked` / 事件。
2. **输入门禁**：确认阻塞期 `Gate.Depth > 0`，正常结束、业务拒绝、异常或取消后 `Gate.Depth == 0`。
3. **跨轮次隔离**：模拟旧 `GameRun` / 旧任务发出事件或延迟回调，断言不会污染新一轮运行态或提前提交引导/结算。
4. **测试友好性**：在业务程序集 `AssemblyInfo.cs` 中通过 `[assembly: InternalsVisibleTo("Game.Gameplay.Tests")]` 暴露 `internal` 构造与查询入口，避免为了测试把内部成员全改成 `public`。
