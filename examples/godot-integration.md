# Godot Integration Patterns

This document provides examples of integrating C# game logic with Godot 4.5 scenes and UI components.

## Scene Script Structure

### Basic Scene Script Template

```csharp
#nullable enable

using Godot;
using Game.Core.Utils;

/// <summary>
/// Template for Godot scene scripts following best practices.
/// Class name must match filename exactly (case-sensitive).
/// </summary>
public partial class ExampleUI : Control
{
    // Export properties for Godot inspector
    [Export] public PackedScene? ChildScene { get; set; }
    [Export] public float AnimationDuration { get; set; } = 0.5f;
    [Export] public NodePath ButtonPath { get; set; } = null!;
    
    // Signal declarations
    [Signal] 
    public delegate void ItemSelectedEventHandler(string itemName);
    
    [Signal]
    public delegate void DialogClosedEventHandler();
    
    // Cached node references
    private Button? _actionButton;
    private AnimationPlayer? _animationPlayer;
    private Label? _statusLabel;
    
    public override void _Ready()
    {
        // Set up logging backend for Godot
        GameLogger.SetBackend(new GodotLoggerBackend());
        GameLogger.Info($"{GetType().Name} initializing");
        
        // Cache node references
        CacheNodeReferences();
        
        // Connect signals
        ConnectSignals();
        
        // Initialize UI state
        InitializeUI();
    }
    
    public override void _ExitTree()
    {
        // Clean up event subscriptions
        DisconnectSignals();
        GameLogger.Info($"{GetType().Name} disposed");
    }
    
    private void CacheNodeReferences()
    {
        _actionButton = GetNode<Button>(ButtonPath);
        _animationPlayer = GetNode<AnimationPlayer>("AnimationPlayer");
        _statusLabel = GetNode<Label>("VBox/StatusLabel");
    }
    
    private void ConnectSignals()
    {
        if (_actionButton != null)
        {
            _actionButton.Pressed += OnActionButtonPressed;
        }
    }
    
    private void DisconnectSignals()
    {
        if (_actionButton != null)
        {
            _actionButton.Pressed -= OnActionButtonPressed;
        }
    }
    
    private void InitializeUI()
    {
        if (_statusLabel != null)
        {
            _statusLabel.Text = "Ready";
        }
    }
    
    private void OnActionButtonPressed()
    {
        GameLogger.Info("Action button pressed");
        EmitSignal(SignalName.ItemSelected, "example_item");
    }
}
```

## UI Manager Integration

### Bridging CQS to Godot UI

```csharp
public partial class AdventureStatusUI : Control
{
    private IQueryDispatcher? _queryDispatcher;
    private Timer? _updateTimer;
    
    // UI Components
    private ProgressBar? _healthBar;
    private Label? _stateLabel;
    private Label? _timeLabel;
    
    public override void _Ready()
    {
        GameLogger.SetBackend(new GodotLoggerBackend());
        
        // Get CQS dispatcher from DI container
        _queryDispatcher = ServiceLocator.GetService<IQueryDispatcher>();
        
        // Cache UI nodes
        _healthBar = GetNode<ProgressBar>("VBox/HealthBar");
        _stateLabel = GetNode<Label>("VBox/StateLabel");
        _timeLabel = GetNode<Label>("VBox/TimeLabel");
        
        // Set up periodic updates
        _updateTimer = GetNode<Timer>("UpdateTimer");
        _updateTimer.Timeout += OnUpdateTimer;
        _updateTimer.Start();
    }
    
    public override void _ExitTree()
    {
        if (_updateTimer != null)
        {
            _updateTimer.Timeout -= OnUpdateTimer;
        }
    }
    
    private async void OnUpdateTimer()
    {
        if (_queryDispatcher == null) return;
        
        try
        {
            var query = new GetAdventurerStatusQuery { AdventurerName = "Hero" };
            var status = await _queryDispatcher.DispatchAsync(query);
            
            UpdateUI(status);
        }
        catch (Exception ex)
        {
            GameLogger.Error(ex, "Failed to update adventurer status");
        }
    }
    
    private void UpdateUI(AdventurerStatusDto status)
    {
        // Update health bar
        if (_healthBar != null)
        {
            var healthPercent = (double)status.CurrentHealth / status.MaxHealth * 100;
            _healthBar.Value = healthPercent;
        }
        
        // Update state label
        if (_stateLabel != null)
        {
            _stateLabel.Text = status.State.ToString();
        }
        
        // Update time remaining
        if (_timeLabel != null && status.TimeRemaining.HasValue)
        {
            _timeLabel.Text = $"Time: {status.TimeRemaining.Value:mm\\:ss}";
        }
    }
}
```

## Dynamic Node Creation

### Toast Notification System

```csharp
public partial class ToastManager : Control
{
    [Export] public PackedScene? ToastScene { get; set; }
    [Export] public float ToastSpacing { get; set; } = 10.0f;
    
    private VBoxContainer? _toastContainer;
    private List<Control> _activeToasts = new();
    
    public override void _Ready()
    {
        _toastContainer = GetNode<VBoxContainer>("ToastContainer");
        
        // Subscribe to toast events from CQS system
        var eventBus = ServiceLocator.GetService<IEventBus>();
        eventBus.Subscribe<ToastRequestedEvent>(OnToastRequested);
    }
    
    public override void _ExitTree()
    {
        var eventBus = ServiceLocator.GetService<IEventBus>();
        eventBus.Unsubscribe<ToastRequestedEvent>(OnToastRequested);
    }
    
    private async void OnToastRequested(ToastRequestedEvent evt)
    {
        await ShowToastAsync(evt.Message, evt.Type, evt.Duration);
    }
    
    public async Task ShowToastAsync(string message, string type, float duration)
    {
        if (ToastScene == null || _toastContainer == null) return;
        
        // Create new toast instance
        var toastInstance = ToastScene.Instantiate<Control>();
        var messageLabel = toastInstance.GetNode<Label>("MessageLabel");
        var backgroundPanel = toastInstance.GetNode<Panel>("Background");
        
        // Configure toast appearance
        messageLabel.Text = message;
        SetToastStyle(backgroundPanel, type);
        
        // Add to container
        _toastContainer.AddChild(toastInstance);
        _activeToasts.Add(toastInstance);
        
        // Animate in
        await AnimateToastIn(toastInstance);
        
        // Wait for duration
        await ToTask(GetTree().CreateTimer(duration).Timeout);
        
        // Animate out and remove
        await AnimateToastOut(toastInstance);
        toastInstance.QueueFree();
        _activeToasts.Remove(toastInstance);
    }
    
    private void SetToastStyle(Panel background, string type)
    {
        var theme = background.GetTheme();
        var stylebox = theme?.GetStylebox("panel", "Panel") as StyleBoxFlat;
        
        if (stylebox != null)
        {
            stylebox.BgColor = type switch
            {
                "success" => Colors.Green,
                "warning" => Colors.Orange,
                "error" => Colors.Red,
                _ => Colors.Blue
            };
        }
    }
    
    private async Task AnimateToastIn(Control toast)
    {
        var tween = CreateTween();
        toast.Modulate = new Color(1, 1, 1, 0);
        tween.TweenProperty(toast, "modulate:a", 1.0f, 0.3f);
        await ToTask(tween.Finished);
    }
    
    private async Task AnimateToastOut(Control toast)
    {
        var tween = CreateTween();
        tween.TweenProperty(toast, "modulate:a", 0.0f, 0.3f);
        await ToTask(tween.Finished);
    }
}
```

## Event Handling Patterns

### Cross-System Communication

```csharp
// Game system events
public record AdventurerHealthChangedEvent(string AdventurerName, int CurrentHealth, int MaxHealth);
public record AdventureCompletedEvent(string AdventurerName, List<Item> LootItems);

// UI event handlers
public partial class GameUI : Control
{
    private IEventBus? _eventBus;
    
    public override void _Ready()
    {
        _eventBus = ServiceLocator.GetService<IEventBus>();
        
        // Subscribe to game events
        _eventBus.Subscribe<AdventurerHealthChangedEvent>(OnHealthChanged);
        _eventBus.Subscribe<AdventureCompletedEvent>(OnAdventureCompleted);
    }
    
    public override void _ExitTree()
    {
        if (_eventBus != null)
        {
            _eventBus.Unsubscribe<AdventurerHealthChangedEvent>(OnHealthChanged);
            _eventBus.Unsubscribe<AdventureCompletedEvent>(OnAdventureCompleted);
        }
    }
    
    private void OnHealthChanged(AdventurerHealthChangedEvent evt)
    {
        // Update health display on main thread
        CallDeferred(nameof(UpdateHealthDisplay), evt.CurrentHealth, evt.MaxHealth);
    }
    
    private async void OnAdventureCompleted(AdventureCompletedEvent evt)
    {
        // Show completion dialog with loot
        var dialog = GetNode<AcceptDialog>("CompletionDialog");
        var lootList = dialog.GetNode<ItemList>("LootList");
        
        lootList.Clear();
        foreach (var item in evt.LootItems)
        {
            lootList.AddItem($"{item.Name} (x{item.Quantity})");
        }
        
        dialog.PopupCentered();
    }
    
    private void UpdateHealthDisplay(int current, int max)
    {
        var healthBar = GetNode<ProgressBar>("UI/HealthBar");
        healthBar.Value = (double)current / max * 100;
    }
}
```

## Common Patterns

### Struct Property Modification

```csharp
// WRONG - Will cause CS1612 error
// Position.X = 100.0f;

// CORRECT - Full reassignment
var position = Position;
position.X = 100.0f;
Position = position;

// CORRECT - Using C# 10+ with expression
Position = Position with { X = 100.0f };

// CORRECT - For complex modifications
Position = new Vector2(100.0f, Position.Y);
```

### Async/Await with Godot

```csharp
public async Task PlayAnimationAsync(string animationName)
{
    var player = GetNode<AnimationPlayer>("AnimationPlayer");
    player.Play(animationName);
    
    // Wait for animation to complete
    await ToTask(player.AnimationFinished);
}

public async Task WaitForSecondsAsync(float seconds)
{
    var timer = GetTree().CreateTimer(seconds);
    await ToTask(timer.Timeout);
}

// Helper method for signal-to-task conversion
private static Task ToTask(SignalAwaiter awaiter)
{
    return awaiter.GetAwaiter().GetResult();
}
```

## Performance Tips

1. **Cache Node References**: Always cache `GetNode()` results in `_Ready()`
2. **Use Object Pooling**: For frequently created/destroyed UI elements
3. **Minimize Allocations**: Avoid creating objects in `_Process()` methods
4. **Use CallDeferred**: For operations that modify scene tree during processing
5. **Clean Up Events**: Always unsubscribe in `_ExitTree()` to prevent memory leaks
