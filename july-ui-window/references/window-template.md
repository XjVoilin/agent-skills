# July UI 窗口与 WindowData 精简范本

本范本展示 `WindowData` + `UIView` + `GM 预览` 共用同一渲染路径的最小结构，具体命名空间和配表类型按当前项目调整。

## 1. WindowData（无副作用，支持正式读取与样例注入）

```csharp
using System.Collections.Generic;
using System.Linq;
using July.Arch;

namespace ProjectNamespace
{
    public readonly struct ExampleEntry
    {
        public int Id { get; }
        public bool IsUnlocked { get; }

        public ExampleEntry(int id, bool isUnlocked)
        {
            Id = id;
            IsUnlocked = isUnlocked;
        }
    }

    public sealed class UIExampleWindowData
    {
        private readonly IEnumerable<ExampleEntry> _source;

        public IReadOnlyList<ExampleEntry> Items { get; private set; }
        public int UnlockedCount { get; private set; }

        // 正式流程默认入口：从业务模块读取数据，复用同一套派生规则
        public UIExampleWindowData() : this(ReadFromBusiness())
        {
        }

        // GM 预览与测试入口：直接注入展示样例，无业务副作用
        internal UIExampleWindowData(IEnumerable<ExampleEntry> source)
        {
            _source = source;
        }

        internal void Refresh()
        {
            Items = _source
                .OrderByDescending(item => item.IsUnlocked)
                .ThenBy(item => item.Id)
                .ToList();
            UnlockedCount = Items.Count(item => item.IsUnlocked);
        }

        private static IEnumerable<ExampleEntry> ReadFromBusiness()
        {
            var store = ArchContext.Current.GetStore<ExampleStore>();
            return store.GetDisplayEntries();
        }
    }
}
```

## 2. UIView（四段生命周期 + 先更新 WindowData 再刷新）

```csharp
using System;
using Cysharp.Threading.Tasks;
using July.Arch;
using July.Localization;
using July.UI;
using TMPro;
using UnityEngine;

namespace ProjectNamespace
{
    public sealed class UIExampleWindow : UIView, ICanRunProcedure
    {
        [SerializeField] private TMP_Text _countText;
        [SerializeField] private UISmartButton _confirmButton;

        private UIExampleWindowData _data;

        protected override void OnBeforeOpen()
        {
            _data = GetData<UIExampleWindowData>()
                    ?? throw new InvalidOperationException("UIExampleWindow 缺少打开数据。");

            _confirmButton.onClick.AddListener(OnConfirmClicked);
            // UIView 会在关闭时自动 UnsubscribeAll
            this.Subscribe<ExampleChangedEvent>(_ => RefreshView());

            RefreshView();
        }

        protected override void OnClose()
        {
            _confirmButton.onClick.RemoveListener(OnConfirmClicked);
        }

        private void RefreshView()
        {
            _data.Refresh();
            var loc = this.GetSystem<ILocalizationSystem>();
            _countText.text = loc.GetFormat("Example_Count", _data.UnlockedCount, _data.Items.Count);
        }

        private void OnConfirmClicked()
        {
            this.RunProcedure(new ExampleConfirmProcedure()).Forget();
        }
    }
}
```

## 3. GM 预览（复用同一窗口，零业务污染）

```csharp
#if JULYGF_DEBUG
using July.Arch;
using July.Diagnostics;
using July.UI;

namespace ProjectNamespace
{
    [GMCategory("示例窗口预览")]
    public static class ExampleWindowGM
    {
        [GMCommand("全部锁定", Order = 1)]
        public static void ShowAllLocked() => OpenPreview(new[]
        {
            new ExampleEntry(1, false),
            new ExampleEntry(2, false),
        });

        [GMCommand("部分解锁", Order = 2)]
        public static void ShowMixed() => OpenPreview(new[]
        {
            new ExampleEntry(1, true),
            new ExampleEntry(2, false),
        });

        private static void OpenPreview(ExampleEntry[] items)
        {
            ArchContext.Current.GetSystem<IUISystem>()
                .Open(UIWindowID.UIExampleWindow, new UIExampleWindowData(items));
        }
    }
}
#endif
```
