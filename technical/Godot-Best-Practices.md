# Godot C# Best Practices

This document outlines the coding standards and best practices for C# development in Godot 4.5, based on official Godot documentation and .NET 8.0 guidelines.

## 📋 Formatting Standards

### Code Formatting
- **Bracing Style**: Allman style (opening brace on new line)
- **Indentation**: 4 spaces (no tabs)
- **Line Endings**: LF (Unix-style)
- **Line Length**: Prefer under 100 characters when possible
- **Blank Lines**: Insert after `using` statements and between methods

### Example Formatting
```csharp
#nullable enable

using Godot;
using Game.Main.Controllers;
using System;

namespace Game.Main.Scripts;

/// <summary>
/// Example class following Godot C# best practices.
/// </summary>
public partial class ExampleNode : Control
{
    [Export] public float Speed { get; set; } = 300.0f;
    [Export] public PackedScene BulletScene { get; set; } = null!;
    
    [Signal]
    public delegate void HealthChangedEventHandler(int currentHealth, int maxHealth);
    
    private Timer? _timer;
    
    public override void _Ready()
    {
        // Cache node references for performance
        _timer = GetNode<Timer>("Timer");
        _timer.Timeout += OnTimerTimeout;
    }
    
    public override void _ExitTree()
    {
        // Clean up event subscriptions
        if (_timer != null)
        {
            _timer.Timeout -= OnTimerTimeout;
        }
    }
    
    private void OnTimerTimeout()
    {
        EmitSignal(SignalName.HealthChanged, 100, 100);
    }
}
```

## 🏷️ Naming Conventions

### C# Naming Standards
- **PascalCase**: Classes, methods, properties, public fields, namespaces
- **camelCase**: Local variables, method parameters, private fields (with underscore prefix)
- **_camelCase**: Private fields (underscore prefix)
- **PascalCase**: Exported properties for Godot inspector
- **Interfaces**: Prefix with `I` (e.g., `ILoggerBackend`)

### Godot-Specific Naming
- **Signals**: Use descriptive names ending with `EventHandler`
- **Scene Files**: Use PascalCase matching the class name exactly
- **Node Names**: Use PascalCase in scene files
- **File Names**: Must match class names exactly (case-sensitive)

### Examples
```csharp
// Class and file name must match exactly
public partial class AdventurerStatusUI : Control

// Properties and public members
[Export] public float MovementSpeed { get; set; } = 100.0f;
public int CurrentHealth { get; private set; }

// Private fields with underscore prefix
private Timer? _healthTimer;
private Label? _statusLabel;

// Signal naming
[Signal]
public delegate void StatusChangedEventHandler(string newStatus);

// Method naming
public void UpdateHealthDisplay(int current, int max)
private void OnHealthChanged(int health)
```

## 🔧 Godot-Specific Patterns

### Class Declaration
```csharp
// Always use partial for Godot nodes
public partial class PlayerController : CharacterBody2D
{
    // Export properties for inspector
    [Export] public float Speed { get; set; } = 300.0f;
    [Export] public PackedScene ProjectileScene { get; set; } = null!;
}
```

### Signal Declaration and Usage
```csharp
// Declare signals with delegate
[Signal]
public delegate void HealthChangedEventHandler(int currentHealth, int maxHealth);

// Emit signals using SignalName enumeration
private void UpdateHealth(int newHealth)
{
    EmitSignal(SignalName.HealthChanged, newHealth, MaxHealth);
}

// Connect to signals in code
public override void _Ready()
{
    SomeNode.SomeSignal += OnSomeSignalReceived;
}
```

### Node Reference Management
```csharp
public partial class GameUI : Control
{
    // Cache references for performance
    private Button? _startButton;
    private Label? _scoreLabel;
    private ProgressBar? _healthBar;
    
    public override void _Ready()
    {
        // Cache all node references in _Ready()
        _startButton = GetNode<Button>("StartButton");
        _scoreLabel = GetNode<Label>("ScoreLabel");
        _healthBar = GetNode<ProgressBar>("HealthBar");
        
        // Connect signals
        if (_startButton != null)
        {
            _startButton.Pressed += OnStartButtonPressed;
        }
    }
    
    public override void _ExitTree()
    {
        // Clean up event subscriptions
        if (_startButton != null)
        {
            _startButton.Pressed -= OnStartButtonPressed;
        }
    }
}
```

### Struct Property Handling
```csharp
// DON'T modify struct properties directly (causes CS1612 error)
Position.X = 100.0f; // ❌ Error

// DO use full reassignment with C# 10+ with expressions
Position = Position with { X = 100.0f }; // ✅ Preferred

// OR create temporary variable
var newPosition = Position;
newPosition.X = 100.0f;
Position = newPosition; // ✅ Alternative
```

## 🚀 Performance Best Practices

### Node Access Optimization
```csharp
// ❌ Don't repeatedly call GetNode()
private void UpdateUI()
{
    GetNode<Label>("Health").Text = health.ToString(); // Inefficient
    GetNode<Label>("Score").Text = score.ToString();   // Inefficient
}

// ✅ Cache references in _Ready()
private Label? _healthLabel;
private Label? _scoreLabel;

public override void _Ready()
{
    _healthLabel = GetNode<Label>("Health");
    _scoreLabel = GetNode<Label>("Score");
}

private void UpdateUI()
{
    if (_healthLabel != null) _healthLabel.Text = health.ToString();
    if (_scoreLabel != null) _scoreLabel.Text = score.ToString();
}
```

### Memory Management
```csharp
// Use CallDeferred for operations that modify scene tree
private void OnTimerTimeout()
{
    CallDeferred(nameof(RemoveEnemy), enemy);
}

// Implement proper disposal
public override void _ExitTree()
{
    // Unsubscribe from events
    timer?.Timeout -= OnTimerTimeout;
    
    // Free child nodes if created dynamically
    enemy?.QueueFree();
}
```

### String Operations
```csharp
// Use StringName for frequently accessed strings
private static readonly StringName PlayerName = "Player";

// Minimize allocations in _Process() and frequent loops
public override void _Process(double delta)
{
    // Avoid string concatenation in hot paths
    // Cache calculations outside the loop
}
```

## 🔍 Modern C# Features in Godot

### Record Types for Data
```csharp
// Use records for immutable data structures
public record EntityConfig(
    string Name,
    int BaseHealth,
    int BaseDamage,
    float RetreatThreshold = 0f
);
```

### Pattern Matching
```csharp
// Use switch expressions for cleaner code
public string GetStateDescription(AdventurerState state) => state switch
{
    AdventurerState.Idle => "Resting in town",
    AdventurerState.Fighting => "Engaged in combat",
    AdventurerState.Retreating => "Retreating from danger",
    _ => "Unknown state"
};
```

### Nullable Reference Types
```csharp
// Enable nullable reference types at file level
#nullable enable

// Use nullable types properly
public class GameManager : IDisposable
{
    private Timer? _gameTimer;
    private CombatSystem? _combatSystem;
    
    public void Initialize()
    {
        _gameTimer = new Timer();
        _combatSystem = new CombatSystem();
    }
}
```

### Init-Only Properties
```csharp
// Use init-only properties for immutable configuration
public class EntityStats
{
    [Export] public string Name { get; init; } = "";
    [Export] public int BaseHealth { get; init; } = 100;
    [Export] public int BaseDamage { get; init; } = 10;
}
```

## ⚠️ Common Pitfalls to Avoid

### DON'T
- **Use tabs for indentation** - Use 4 spaces
- **Access nodes in constructors** - Only access after `_Ready()`
- **Modify scene tree during physics processing** - Use `CallDeferred()`
- **Ignore event unsubscription** - Always clean up in `_ExitTree()`
- **Mix snake_case and PascalCase** - Follow C# conventions consistently
- **Create god objects** - Keep classes focused and single-responsibility
- **Skip null checks** - Use nullable reference types properly

### DO
- **Cache node references** - Store in `_Ready()` for performance
- **Use meaningful names** - Classes and methods should be self-documenting
- **Follow SOLID principles** - Especially single responsibility
- **Write unit tests** - For all core game logic
- **Use events for decoupling** - Prefer observer pattern over direct calls
- **Document public APIs** - Use XML comments for public methods
- **Handle resource cleanup** - Implement proper disposal patterns

## 📚 References

- [Official Godot C# Documentation](https://docs.godotengine.org/en/4.4/tutorials/scripting/c_sharp/c_sharp_basics.html)
- [.NET 8.0 Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- [Godot Best Practices](https://docs.godotengine.org/en/stable/tutorials/best_practices/index.html)

---

*These practices ensure consistent, maintainable, and performant C# code in Godot 4.5 projects.*
