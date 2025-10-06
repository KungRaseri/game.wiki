# UI Component Patterns

This document provides examples of UI component patterns used in the Fantasy Shop Keeper game.

## Dynamic UI Creation

### Toast Notification System

```csharp
// Scripts/UI/ToastUI.cs
public partial class ToastUI : Control
{
    [Export] public PackedScene? ToastItemScene { get; set; }
    [Export] public float ToastSpacing { get; set; } = 10.0f;
    [Export] public float DefaultDuration { get; set; } = 3.0f;
    
    private VBoxContainer? _toastContainer;
    private readonly List<ToastInstance> _activeToasts = new();
    
    public override void _Ready()
    {
        // Cache container reference
        if (HasNode("ToastContainer"))
        {
            _toastContainer = GetNode<VBoxContainer>("ToastContainer");
        }
        else
        {
            // Create container if it doesn't exist
            _toastContainer = new VBoxContainer();
            AddChild(_toastContainer);
        }
    }
    
    public async Task ShowToastAsync(string message, string type = "info", float duration = 0)
    {
        if (ToastItemScene == null || _toastContainer == null)
        {
            GameLogger.Warning("ToastUI not properly configured");
            return;
        }
        
        var actualDuration = duration > 0 ? duration : DefaultDuration;
        
        try
        {
            // Create toast instance
            var toastNode = ToastItemScene.Instantiate<Control>();
            var toastInstance = new ToastInstance(toastNode, type, actualDuration);
            
            // Configure the toast
            ConfigureToast(toastInstance, message, type);
            
            // Add to container and track
            _toastContainer.AddChild(toastNode);
            _activeToasts.Add(toastInstance);
            
            // Animate in
            await AnimateToastIn(toastNode);
            
            // Schedule removal
            _ = Task.Run(async () =>
            {
                await Task.Delay(TimeSpan.FromSeconds(actualDuration));
                await RemoveToast(toastInstance);
            });
        }
        catch (Exception ex)
        {
            GameLogger.Error(ex, $"Failed to show toast: {message}");
        }
    }
    
    private void ConfigureToast(ToastInstance toast, string message, string type)
    {
        var messageLabel = toast.Node.GetNode<Label>("MessageLabel");
        var backgroundPanel = toast.Node.GetNode<Panel>("Background");
        var closeButton = toast.Node.GetNodeOrNull<Button>("CloseButton");
        
        // Set message
        messageLabel.Text = message;
        
        // Set appearance based on type
        ApplyToastStyle(backgroundPanel, type);
        
        // Connect close button if present
        if (closeButton != null)
        {
            closeButton.Pressed += () => _ = RemoveToast(toast);
        }
    }
    
    private void ApplyToastStyle(Panel background, string type)
    {
        // Create or modify stylebox for appearance
        var stylebox = new StyleBoxFlat();
        
        stylebox.BgColor = type switch
        {
            "success" => new Color(0.2f, 0.8f, 0.2f, 0.9f),
            "warning" => new Color(1.0f, 0.8f, 0.2f, 0.9f),
            "error" => new Color(0.8f, 0.2f, 0.2f, 0.9f),
            _ => new Color(0.2f, 0.2f, 0.8f, 0.9f) // info
        };
        
        stylebox.CornerRadiusTopLeft = 5;
        stylebox.CornerRadiusTopRight = 5;
        stylebox.CornerRadiusBottomLeft = 5;
        stylebox.CornerRadiusBottomRight = 5;
        
        background.AddThemeStyleboxOverride("panel", stylebox);
    }
    
    private async Task AnimateToastIn(Control toast)
    {
        // Start invisible and animate to visible
        toast.Modulate = new Color(1, 1, 1, 0);
        toast.Scale = new Vector2(0.8f, 0.8f);
        
        var tween = CreateTween();
        tween.SetParallel(true);
        
        tween.TweenProperty(toast, "modulate:a", 1.0f, 0.3f)
            .SetTrans(Tween.TransitionType.Cubic)
            .SetEase(Tween.EaseType.Out);
            
        tween.TweenProperty(toast, "scale", Vector2.One, 0.3f)
            .SetTrans(Tween.TransitionType.Back)
            .SetEase(Tween.EaseType.Out);
        
        await ToTask(tween.Finished);
    }
    
    private async Task AnimateToastOut(Control toast)
    {
        var tween = CreateTween();
        tween.SetParallel(true);
        
        tween.TweenProperty(toast, "modulate:a", 0.0f, 0.2f)
            .SetTrans(Tween.TransitionType.Cubic)
            .SetEase(Tween.EaseType.In);
            
        tween.TweenProperty(toast, "scale", new Vector2(0.8f, 0.8f), 0.2f)
            .SetTrans(Tween.TransitionType.Back)
            .SetEase(Tween.EaseType.In);
        
        await ToTask(tween.Finished);
    }
    
    private async Task RemoveToast(ToastInstance toast)
    {
        if (!_activeToasts.Contains(toast)) return;
        
        try
        {
            // Animate out
            await AnimateToastOut(toast.Node);
            
            // Remove from tracking and scene
            _activeToasts.Remove(toast);
            toast.Node.QueueFree();
        }
        catch (Exception ex)
        {
            GameLogger.Error(ex, "Failed to remove toast");
        }
    }
    
    public void ClearAllToasts()
    {
        foreach (var toast in _activeToasts.ToList())
        {
            _ = RemoveToast(toast);
        }
    }
}

// Helper class for tracking toast instances
public class ToastInstance
{
    public Control Node { get; }
    public string Type { get; }
    public float Duration { get; }
    public DateTime CreatedAt { get; }
    
    public ToastInstance(Control node, string type, float duration)
    {
        Node = node ?? throw new ArgumentNullException(nameof(node));
        Type = type;
        Duration = duration;
        CreatedAt = DateTime.UtcNow;
    }
}
```

### Inventory Grid UI

```csharp
// Scripts/UI/InventoryGridUI.cs
public partial class InventoryGridUI : Control
{
    [Export] public PackedScene? ItemSlotScene { get; set; }
    [Export] public int GridWidth { get; set; } = 8;
    [Export] public int GridHeight { get; set; } = 6;
    [Export] public Vector2 SlotSize { get; set; } = new(64, 64);
    [Export] public float SlotSpacing { get; set; } = 4.0f;
    
    [Signal]
    public delegate void ItemClickedEventHandler(string itemId, int slotIndex);
    
    [Signal]
    public delegate void ItemDraggedEventHandler(string itemId, int fromSlot, int toSlot);
    
    private GridContainer? _gridContainer;
    private readonly Dictionary<int, ItemSlotUI> _slots = new();
    private IQueryDispatcher? _queryDispatcher;
    
    public override void _Ready()
    {
        _queryDispatcher = ServiceLocator.GetService<IQueryDispatcher>();
        
        SetupGrid();
        LoadInventoryData();
    }
    
    private void SetupGrid()
    {
        if (ItemSlotScene == null)
        {
            GameLogger.Error("ItemSlotScene not configured for InventoryGridUI");
            return;
        }
        
        // Create grid container
        _gridContainer = new GridContainer
        {
            Columns = GridWidth
        };
        AddChild(_gridContainer);
        
        // Create item slots
        var totalSlots = GridWidth * GridHeight;
        for (var i = 0; i < totalSlots; i++)
        {
            CreateItemSlot(i);
        }
    }
    
    private void CreateItemSlot(int slotIndex)
    {
        var slotNode = ItemSlotScene!.Instantiate<ItemSlotUI>();
        slotNode.SlotIndex = slotIndex;
        slotNode.CustomMinimumSize = SlotSize;
        
        // Connect slot events
        slotNode.ItemClicked += (itemId) => EmitSignal(SignalName.ItemClicked, itemId, slotIndex);
        slotNode.ItemDragStarted += OnItemDragStarted;
        slotNode.ItemDropped += OnItemDropped;
        
        _gridContainer!.AddChild(slotNode);
        _slots[slotIndex] = slotNode;
    }
    
    public async void LoadInventoryData()
    {
        if (_queryDispatcher == null) return;
        
        try
        {
            var query = new GetInventoryContentsQuery { InventoryId = "player_inventory" };
            var inventory = await _queryDispatcher.DispatchAsync(query);
            
            UpdateSlots(inventory);
        }
        catch (Exception ex)
        {
            GameLogger.Error(ex, "Failed to load inventory data");
        }
    }
    
    private void UpdateSlots(InventoryContentsDto inventory)
    {
        // Clear all slots first
        foreach (var slot in _slots.Values)
        {
            slot.ClearSlot();
        }
        
        // Fill slots with items
        foreach (var item in inventory.Items)
        {
            if (item.SlotIndex >= 0 && _slots.TryGetValue(item.SlotIndex, out var slot))
            {
                slot.SetItem(item);
            }
        }
    }
    
    private void OnItemDragStarted(string itemId, int fromSlot)
    {
        // Visual feedback for drag operation
        HighlightValidDropSlots(itemId);
    }
    
    private void OnItemDropped(string itemId, int fromSlot, int toSlot)
    {
        ClearSlotHighlights();
        EmitSignal(SignalName.ItemDragged, itemId, fromSlot, toSlot);
    }
    
    private void HighlightValidDropSlots(string itemId)
    {
        // Highlight empty slots or compatible slots
        foreach (var (slotIndex, slot) in _slots)
        {
            if (slot.IsEmpty || CanStackItems(itemId, slot.ItemId))
            {
                slot.SetHighlight(true);
            }
        }
    }
    
    private void ClearSlotHighlights()
    {
        foreach (var slot in _slots.Values)
        {
            slot.SetHighlight(false);
        }
    }
    
    private bool CanStackItems(string itemId1, string itemId2)
    {
        // Logic to determine if items can stack
        return itemId1 == itemId2; // Simple example
    }
}
```

## Modal Dialog System

### Generic Dialog Manager

```csharp
// Scripts/UI/DialogManager.cs
public partial class DialogManager : Control
{
    [Export] public PackedScene? ConfirmDialogScene { get; set; }
    [Export] public PackedScene? InputDialogScene { get; set; }
    [Export] public PackedScene? InfoDialogScene { get; set; }
    
    private static DialogManager? _instance;
    public static DialogManager? Instance => _instance;
    
    private Control? _dialogContainer;
    private readonly Stack<Control> _dialogStack = new();
    
    public override void _Ready()
    {
        if (_instance != null)
        {
            QueueFree();
            return;
        }
        
        _instance = this;
        
        // Create dialog container
        _dialogContainer = new Control
        {
            Name = "DialogContainer"
        };
        AddChild(_dialogContainer);
        
        // Make container fill the screen
        _dialogContainer.SetAnchorsAndOffsetsPreset(Control.PresetMode.FullRect);
    }
    
    public async Task<bool> ShowConfirmDialogAsync(string title, string message)
    {
        if (ConfirmDialogScene == null) return false;
        
        var dialog = ConfirmDialogScene.Instantiate<ConfirmDialogUI>();
        dialog.Initialize(title, message);
        
        var result = await ShowDialogAsync(dialog, () => dialog.WaitForResult());
        return result;
    }
    
    public async Task<string?> ShowInputDialogAsync(string title, string message, string defaultValue = "")
    {
        if (InputDialogScene == null) return null;
        
        var dialog = InputDialogScene.Instantiate<InputDialogUI>();
        dialog.Initialize(title, message, defaultValue);
        
        var result = await ShowDialogAsync(dialog, () => dialog.WaitForResult());
        return result;
    }
    
    public async Task ShowInfoDialogAsync(string title, string message)
    {
        if (InfoDialogScene == null) return;
        
        var dialog = InfoDialogScene.Instantiate<InfoDialogUI>();
        dialog.Initialize(title, message);
        
        await ShowDialogAsync(dialog, () => dialog.WaitForClose());
    }
    
    private async Task<T> ShowDialogAsync<T>(Control dialog, Func<Task<T>> waitFunc)
    {
        if (_dialogContainer == null)
            throw new InvalidOperationException("DialogManager not properly initialized");
        
        try
        {
            // Add modal background
            var modalBackground = CreateModalBackground();
            _dialogContainer.AddChild(modalBackground);
            
            // Add dialog
            _dialogContainer.AddChild(dialog);
            _dialogStack.Push(dialog);
            
            // Center dialog
            CenterDialog(dialog);
            
            // Animate in
            await AnimateDialogIn(dialog);
            
            // Wait for result
            var result = await waitFunc();
            
            // Animate out
            await AnimateDialogOut(dialog);
            
            return result;
        }
        finally
        {
            // Clean up
            _dialogStack.TryPop(out _);
            dialog.QueueFree();
            
            // Remove modal background
            if (_dialogContainer.GetChildCount() > 0)
            {
                var background = _dialogContainer.GetChild(0);
                background.QueueFree();
            }
        }
    }
    
    private Control CreateModalBackground()
    {
        var background = new ColorRect
        {
            Color = new Color(0, 0, 0, 0.5f)
        };
        background.SetAnchorsAndOffsetsPreset(Control.PresetMode.FullRect);
        
        // Make background consume input
        background.MouseFilter = Control.MouseFilterEnum.Stop;
        
        return background;
    }
    
    private void CenterDialog(Control dialog)
    {
        dialog.SetAnchorsAndOffsetsPreset(Control.PresetMode.Center);
    }
    
    private async Task AnimateDialogIn(Control dialog)
    {
        dialog.Scale = new Vector2(0.8f, 0.8f);
        dialog.Modulate = new Color(1, 1, 1, 0);
        
        var tween = CreateTween();
        tween.SetParallel(true);
        
        tween.TweenProperty(dialog, "scale", Vector2.One, 0.3f)
            .SetTrans(Tween.TransitionType.Back)
            .SetEase(Tween.EaseType.Out);
            
        tween.TweenProperty(dialog, "modulate:a", 1.0f, 0.3f)
            .SetTrans(Tween.TransitionType.Cubic)
            .SetEase(Tween.EaseType.Out);
        
        await ToTask(tween.Finished);
    }
    
    private async Task AnimateDialogOut(Control dialog)
    {
        var tween = CreateTween();
        tween.SetParallel(true);
        
        tween.TweenProperty(dialog, "scale", new Vector2(0.8f, 0.8f), 0.2f)
            .SetTrans(Tween.TransitionType.Back)
            .SetEase(Tween.EaseType.In);
            
        tween.TweenProperty(dialog, "modulate:a", 0.0f, 0.2f)
            .SetTrans(Tween.TransitionType.Cubic)
            .SetEase(Tween.EaseType.In);
        
        await ToTask(tween.Finished);
    }
    
    public void CloseTopDialog()
    {
        if (_dialogStack.Count > 0)
        {
            var topDialog = _dialogStack.Peek();
            if (topDialog is BaseDialogUI baseDialog)
            {
                baseDialog.Close();
            }
        }
    }
    
    public override void _Input(InputEvent @event)
    {
        // Handle ESC key to close dialogs
        if (@event is InputEventKey keyEvent && keyEvent.Pressed && keyEvent.Keycode == Key.Escape)
        {
            if (_dialogStack.Count > 0)
            {
                CloseTopDialog();
                GetViewport().SetInputAsHandled();
            }
        }
    }
}
```

## Reusable UI Components

### Progress Bar with Animation

```csharp
// Scripts/UI/AnimatedProgressBar.cs
public partial class AnimatedProgressBar : Control
{
    [Export] public float AnimationDuration { get; set; } = 0.5f;
    [Export] public bool ShowPercentage { get; set; } = true;
    [Export] public string LabelFormat { get; set; } = "{0:F0}%";
    
    private ProgressBar? _progressBar;
    private Label? _label;
    private float _targetValue = 0f;
    
    public float Value
    {
        get => _progressBar?.Value ?? 0f;
        set => SetValueAnimated(value);
    }
    
    public float MaxValue
    {
        get => _progressBar?.MaxValue ?? 100f;
        set
        {
            if (_progressBar != null)
                _progressBar.MaxValue = value;
        }
    }
    
    public override void _Ready()
    {
        _progressBar = GetNode<ProgressBar>("ProgressBar");
        _label = GetNodeOrNull<Label>("Label");
        
        UpdateLabel();
    }
    
    public void SetValueAnimated(float newValue)
    {
        if (_progressBar == null) return;
        
        _targetValue = Math.Clamp(newValue, 0f, _progressBar.MaxValue);
        
        var tween = CreateTween();
        tween.TweenMethod(Callable.From<float>(UpdateValue), _progressBar.Value, _targetValue, AnimationDuration);
        tween.TweenCallback(Callable.From(UpdateLabel));
    }
    
    public void SetValueInstant(float newValue)
    {
        if (_progressBar == null) return;
        
        _targetValue = Math.Clamp(newValue, 0f, _progressBar.MaxValue);
        _progressBar.Value = _targetValue;
        UpdateLabel();
    }
    
    private void UpdateValue(float value)
    {
        if (_progressBar != null)
        {
            _progressBar.Value = value;
            UpdateLabel();
        }
    }
    
    private void UpdateLabel()
    {
        if (_label == null || !ShowPercentage || _progressBar == null) return;
        
        var percentage = (_progressBar.Value / _progressBar.MaxValue) * 100f;
        _label.Text = string.Format(LabelFormat, percentage);
    }
    
    public void SetColor(Color color)
    {
        if (_progressBar?.GetThemeStylebox("fill") is StyleBoxFlat fillStyle)
        {
            fillStyle.BgColor = color;
        }
    }
}
```

## Utility Extensions

### Helper Methods for UI Tasks

```csharp
// Game.Core/Utils/UIExtensions.cs
public static class UIExtensions
{
    public static async Task ToTask(this SignalAwaiter awaiter)
    {
        await awaiter;
    }
    
    public static void SetAnchorsAndOffsetsPreset(this Control control, Control.PresetMode preset)
    {
        control.SetAnchorsPreset((int)preset);
        control.SetOffsetsPreset(preset);
    }
    
    public static T? GetNodeOrNull<T>(this Node node, NodePath path) where T : Node
    {
        return node.HasNode(path) ? node.GetNode<T>(path) : null;
    }
    
    public static void SafeConnect(this Signal signal, Callable callable)
    {
        if (!signal.IsConnected(callable))
        {
            signal.Connect(callable);
        }
    }
    
    public static void SafeDisconnect(this Signal signal, Callable callable)
    {
        if (signal.IsConnected(callable))
        {
            signal.Disconnect(callable);
        }
    }
    
    public static Vector2 GetCenterPosition(this Control control)
    {
        return control.GlobalPosition + (control.Size / 2);
    }
    
    public static void CenterOnScreen(this Control control)
    {
        var viewport = control.GetViewport();
        var screenSize = viewport.GetVisibleRect().Size;
        var controlSize = control.Size;
        
        control.GlobalPosition = (screenSize - controlSize) / 2;
    }
}
```

## Best Practices for UI Components

1. **Cache Node References**: Always cache `GetNode()` results in `_Ready()`
2. **Event Cleanup**: Disconnect all signals in `_ExitTree()`
3. **Error Handling**: Use try-catch blocks for UI operations that can fail
4. **Null Checks**: Always check if nodes exist before using them
5. **Animation Consistency**: Use consistent animation durations and easing
6. **Signal Safety**: Use `SafeConnect`/`SafeDisconnect` to avoid duplicate connections
7. **Performance**: Use object pooling for frequently created/destroyed UI elements
8. **Accessibility**: Provide keyboard navigation and screen reader support where possible
