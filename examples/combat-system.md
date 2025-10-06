# Combat System Implementation Examples

This document provides examples of implementing the combat system in the Fantasy Shop Keeper game.

## Core Combat Classes

### CombatEntityStats

```csharp
// Game.Adventure/Models/CombatEntityStats.cs
public class CombatEntityStats
{
    public string Name { get; set; } = string.Empty;
    public int MaxHealth { get; set; }
    public int CurrentHealth { get; set; }
    public int AttackPower { get; set; }
    public int Defense { get; set; }
    public float AttackSpeed { get; set; } = 1.0f; // attacks per second
    
    // Calculated properties
    public bool IsAlive => CurrentHealth > 0;
    public float HealthPercentage => MaxHealth > 0 ? (float)CurrentHealth / MaxHealth : 0f;
    
    // Combat timing
    private float _damageAccumulator = 0f;
    private DateTime _lastAttackTime = DateTime.MinValue;
    
    public bool CanAttack()
    {
        var timeSinceLastAttack = DateTime.UtcNow - _lastAttackTime;
        var requiredInterval = TimeSpan.FromSeconds(1.0 / AttackSpeed);
        return timeSinceLastAttack >= requiredInterval;
    }
    
    public void RegisterAttack()
    {
        _lastAttackTime = DateTime.UtcNow;
    }
    
    public void AccumulateDamage(float damage)
    {
        _damageAccumulator += damage;
        
        // Apply whole number damage
        var wholeDamage = (int)_damageAccumulator;
        if (wholeDamage > 0)
        {
            TakeDamage(wholeDamage);
            _damageAccumulator -= wholeDamage;
        }
    }
    
    public void TakeDamage(int damage)
    {
        var actualDamage = Math.Max(1, damage - Defense); // Minimum 1 damage
        CurrentHealth = Math.Max(0, CurrentHealth - actualDamage);
    }
    
    public void Heal(int amount)
    {
        CurrentHealth = Math.Min(MaxHealth, CurrentHealth + amount);
    }
    
    public void RestoreToFull()
    {
        CurrentHealth = MaxHealth;
        _damageAccumulator = 0f;
    }
}
```

### Combat State Management

```csharp
// Game.Adventure/Models/CombatState.cs
public class CombatState
{
    public CombatEntityStats Adventurer { get; }
    public CombatEntityStats Monster { get; }
    public CombatPhase Phase { get; private set; }
    public DateTime CombatStartTime { get; }
    public TimeSpan? Duration { get; private set; }
    
    public CombatState(CombatEntityStats adventurer, CombatEntityStats monster)
    {
        Adventurer = adventurer ?? throw new ArgumentNullException(nameof(adventurer));
        Monster = monster ?? throw new ArgumentNullException(nameof(monster));
        Phase = CombatPhase.InProgress;
        CombatStartTime = DateTime.UtcNow;
    }
    
    public bool IsComplete => Phase != CombatPhase.InProgress;
    public TimeSpan ElapsedTime => DateTime.UtcNow - CombatStartTime;
    
    public void EndCombat(CombatResult result)
    {
        Phase = result switch
        {
            CombatResult.Victory => CombatPhase.Victory,
            CombatResult.Defeat => CombatPhase.Defeat,
            CombatResult.Retreat => CombatPhase.Retreat,
            _ => throw new ArgumentException($"Invalid combat result: {result}")
        };
        
        Duration = ElapsedTime;
    }
}

public enum CombatPhase
{
    InProgress,
    Victory,
    Defeat,
    Retreat
}

public enum CombatResult
{
    Victory,
    Defeat,
    Retreat
}
```

## Combat System Implementation

### Main Combat System

```csharp
// Game.Adventure/Systems/CombatSystem.cs
public class CombatSystem : ICombatSystem
{
    private readonly IEventBus _eventBus;
    private readonly ILogger _logger;
    private readonly Timer _combatTimer;
    private readonly Dictionary<string, CombatState> _activeCombats = new();
    
    // Events
    public event Action<string, int, int>? AdventurerHealthChanged;
    public event Action<string, CombatResult>? CombatCompleted;
    
    public CombatSystem(IEventBus eventBus, ILogger logger)
    {
        _eventBus = eventBus ?? throw new ArgumentNullException(nameof(eventBus));
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
        
        // Set up combat update timer (60 FPS)
        _combatTimer = new Timer(16.67); // ~60 FPS
        _combatTimer.Elapsed += OnCombatUpdate;
        _combatTimer.Start();
    }
    
    public async Task StartCombatAsync(string adventurerName, CombatEntityStats adventurer, CombatEntityStats monster)
    {
        if (_activeCombats.ContainsKey(adventurerName))
        {
            throw new InvalidOperationException($"Adventurer {adventurerName} is already in combat");
        }
        
        var combat = new CombatState(adventurer, monster);
        _activeCombats[adventurerName] = combat;
        
        _logger.Info($"Combat started: {adventurerName} vs {monster.Name}");
        
        // Publish combat started event
        await _eventBus.PublishAsync(new CombatStartedEvent(adventurerName, monster.Name));
    }
    
    public async Task<CombatResult> EndCombatAsync(string adventurerName, CombatResult result)
    {
        if (!_activeCombats.TryGetValue(adventurerName, out var combat))
        {
            throw new InvalidOperationException($"No active combat found for {adventurerName}");
        }
        
        combat.EndCombat(result);
        _activeCombats.Remove(adventurerName);
        
        _logger.Info($"Combat ended: {adventurerName} - {result} (Duration: {combat.Duration})");
        
        // Fire events
        CombatCompleted?.Invoke(adventurerName, result);
        await _eventBus.PublishAsync(new CombatCompletedEvent(adventurerName, result, combat.Duration));
        
        return result;
    }
    
    public CombatState? GetCombatState(string adventurerName)
    {
        return _activeCombats.TryGetValue(adventurerName, out var combat) ? combat : null;
    }
    
    public bool IsInCombat(string adventurerName)
    {
        return _activeCombats.ContainsKey(adventurerName);
    }
    
    private void OnCombatUpdate(object? sender, ElapsedEventArgs e)
    {
        var combatsToRemove = new List<string>();
        
        foreach (var (adventurerName, combat) in _activeCombats.ToList())
        {
            try
            {
                ProcessCombatRound(adventurerName, combat);
                
                // Check for combat end conditions
                if (combat.Adventurer.CurrentHealth <= 0)
                {
                    combatsToRemove.Add(adventurerName);
                    _ = Task.Run(() => EndCombatAsync(adventurerName, CombatResult.Defeat));
                }
                else if (combat.Monster.CurrentHealth <= 0)
                {
                    combatsToRemove.Add(adventurerName);
                    _ = Task.Run(() => EndCombatAsync(adventurerName, CombatResult.Victory));
                }
            }
            catch (Exception ex)
            {
                _logger.Error(ex, $"Error processing combat for {adventurerName}");
                combatsToRemove.Add(adventurerName);
            }
        }
        
        // Remove completed combats
        foreach (var adventurerName in combatsToRemove)
        {
            _activeCombats.Remove(adventurerName);
        }
    }
    
    private void ProcessCombatRound(string adventurerName, CombatState combat)
    {
        var adventurer = combat.Adventurer;
        var monster = combat.Monster;
        var deltaTime = 0.0167f; // ~60 FPS
        
        // Adventurer attacks monster
        if (adventurer.CanAttack() && adventurer.IsAlive)
        {
            var damage = CalculateDamage(adventurer.AttackPower, monster.Defense);
            monster.AccumulateDamage(damage * deltaTime);
            adventurer.RegisterAttack();
        }
        
        // Monster attacks adventurer
        if (monster.CanAttack() && monster.IsAlive)
        {
            var damage = CalculateDamage(monster.AttackPower, adventurer.Defense);
            adventurer.AccumulateDamage(damage * deltaTime);
            monster.RegisterAttack();
            
            // Fire health changed event
            AdventurerHealthChanged?.Invoke(adventurerName, adventurer.CurrentHealth, adventurer.MaxHealth);
        }
    }
    
    private float CalculateDamage(int attackPower, int defense)
    {
        return Math.Max(1.0f, attackPower - (defense * 0.5f));
    }
    
    public void Dispose()
    {
        _combatTimer?.Stop();
        _combatTimer?.Dispose();
        _activeCombats.Clear();
    }
}
```

## Combat Commands and Queries

### Combat Commands

```csharp
// Game.Adventure/Commands/StartCombatCommand.cs
public record StartCombatCommand : ICommand
{
    public string AdventurerName { get; init; } = string.Empty;
    public string MonsterType { get; init; } = string.Empty;
    public int MonsterLevel { get; init; } = 1;
}

public class StartCombatCommandHandler : ICommandHandler<StartCombatCommand>
{
    private readonly ICombatSystem _combatSystem;
    private readonly IAdventureSystem _adventureSystem;
    private readonly IEntityFactory _entityFactory;
    
    public StartCombatCommandHandler(
        ICombatSystem combatSystem,
        IAdventureSystem adventureSystem,
        IEntityFactory entityFactory)
    {
        _combatSystem = combatSystem;
        _adventureSystem = adventureSystem;
        _entityFactory = entityFactory;
    }
    
    public async Task HandleAsync(StartCombatCommand command, CancellationToken cancellationToken = default)
    {
        // Get adventurer stats
        var adventurer = await _adventureSystem.GetAdventurerAsync(command.AdventurerName);
        var adventurerStats = new CombatEntityStats
        {
            Name = adventurer.Name,
            MaxHealth = adventurer.MaxHealth,
            CurrentHealth = adventurer.CurrentHealth,
            AttackPower = adventurer.AttackPower,
            Defense = adventurer.Defense,
            AttackSpeed = adventurer.AttackSpeed
        };
        
        // Create monster
        var monster = _entityFactory.CreateMonster(command.MonsterType, command.MonsterLevel);
        
        // Start combat
        await _combatSystem.StartCombatAsync(command.AdventurerName, adventurerStats, monster);
    }
}

// Game.Adventure/Commands/ForceCombatRetreatCommand.cs
public record ForceCombatRetreatCommand : ICommand
{
    public string AdventurerName { get; init; } = string.Empty;
}

public class ForceCombatRetreatCommandHandler : ICommandHandler<ForceCombatRetreatCommand>
{
    private readonly ICombatSystem _combatSystem;
    
    public ForceCombatRetreatCommandHandler(ICombatSystem combatSystem)
    {
        _combatSystem = combatSystem;
    }
    
    public async Task HandleAsync(ForceCombatRetreatCommand command, CancellationToken cancellationToken = default)
    {
        if (_combatSystem.IsInCombat(command.AdventurerName))
        {
            await _combatSystem.EndCombatAsync(command.AdventurerName, CombatResult.Retreat);
        }
    }
}
```

### Combat Queries

```csharp
// Game.Adventure/Queries/GetCombatStateQuery.cs
public record GetCombatStateQuery : IQuery<CombatStateDto?>
{
    public string AdventurerName { get; init; } = string.Empty;
}

public record CombatStateDto(
    string AdventurerName,
    string MonsterName,
    int AdventurerHealth,
    int AdventurerMaxHealth,
    int MonsterHealth,
    int MonsterMaxHealth,
    string Phase,
    TimeSpan ElapsedTime
);

public class GetCombatStateQueryHandler : IQueryHandler<GetCombatStateQuery, CombatStateDto?>
{
    private readonly ICombatSystem _combatSystem;
    
    public GetCombatStateQueryHandler(ICombatSystem combatSystem)
    {
        _combatSystem = combatSystem;
    }
    
    public Task<CombatStateDto?> HandleAsync(GetCombatStateQuery query, CancellationToken cancellationToken = default)
    {
        var combatState = _combatSystem.GetCombatState(query.AdventurerName);
        
        if (combatState == null)
            return Task.FromResult<CombatStateDto?>(null);
        
        var dto = new CombatStateDto(
            combatState.Adventurer.Name,
            combatState.Monster.Name,
            combatState.Adventurer.CurrentHealth,
            combatState.Adventurer.MaxHealth,
            combatState.Monster.CurrentHealth,
            combatState.Monster.MaxHealth,
            combatState.Phase.ToString(),
            combatState.ElapsedTime
        );
        
        return Task.FromResult<CombatStateDto?>(dto);
    }
}
```

## UI Integration

### Combat UI Component

```csharp
// Scripts/UI/CombatUI.cs
public partial class CombatUI : Control
{
    [Export] public NodePath AdventurerHealthBarPath { get; set; } = null!;
    [Export] public NodePath MonsterHealthBarPath { get; set; } = null!;
    [Export] public NodePath RetreatButtonPath { get; set; } = null!;
    
    private IQueryDispatcher? _queryDispatcher;
    private ICommandDispatcher? _commandDispatcher;
    private Timer? _updateTimer;
    
    private ProgressBar? _adventurerHealthBar;
    private ProgressBar? _monsterHealthBar;
    private Button? _retreatButton;
    private Label? _statusLabel;
    
    private string _currentAdventurerName = string.Empty;
    
    public override void _Ready()
    {
        // Get services
        _queryDispatcher = ServiceLocator.GetService<IQueryDispatcher>();
        _commandDispatcher = ServiceLocator.GetService<ICommandDispatcher>();
        
        // Cache UI nodes
        _adventurerHealthBar = GetNode<ProgressBar>(AdventurerHealthBarPath);
        _monsterHealthBar = GetNode<ProgressBar>(MonsterHealthBarPath);
        _retreatButton = GetNode<Button>(RetreatButtonPath);
        _statusLabel = GetNode<Label>("StatusLabel");
        
        // Connect signals
        _retreatButton.Pressed += OnRetreatButtonPressed;
        
        // Set up update timer
        _updateTimer = GetNode<Timer>("UpdateTimer");
        _updateTimer.Timeout += OnUpdateTimer;
        _updateTimer.WaitTime = 0.1; // Update every 100ms
        _updateTimer.Start();
        
        // Initially hidden
        Visible = false;
    }
    
    public override void _ExitTree()
    {
        if (_retreatButton != null)
            _retreatButton.Pressed -= OnRetreatButtonPressed;
            
        if (_updateTimer != null)
            _updateTimer.Timeout -= OnUpdateTimer;
    }
    
    public void ShowCombat(string adventurerName)
    {
        _currentAdventurerName = adventurerName;
        Visible = true;
        _retreatButton!.Disabled = false;
    }
    
    public void HideCombat()
    {
        Visible = false;
        _currentAdventurerName = string.Empty;
    }
    
    private async void OnUpdateTimer()
    {
        if (string.IsNullOrEmpty(_currentAdventurerName) || _queryDispatcher == null)
            return;
            
        try
        {
            var query = new GetCombatStateQuery { AdventurerName = _currentAdventurerName };
            var combatState = await _queryDispatcher.DispatchAsync(query);
            
            if (combatState == null)
            {
                HideCombat();
                return;
            }
            
            UpdateCombatDisplay(combatState);
        }
        catch (Exception ex)
        {
            GameLogger.Error(ex, "Failed to update combat UI");
        }
    }
    
    private void UpdateCombatDisplay(CombatStateDto combatState)
    {
        // Update health bars
        if (_adventurerHealthBar != null)
        {
            var healthPercent = (double)combatState.AdventurerHealth / combatState.AdventurerMaxHealth * 100;
            _adventurerHealthBar.Value = healthPercent;
        }
        
        if (_monsterHealthBar != null)
        {
            var healthPercent = (double)combatState.MonsterHealth / combatState.MonsterMaxHealth * 100;
            _monsterHealthBar.Value = healthPercent;
        }
        
        // Update status
        if (_statusLabel != null)
        {
            _statusLabel.Text = $"Fighting {combatState.MonsterName} - {combatState.ElapsedTime:mm\\:ss}";
        }
        
        // Handle combat completion
        if (combatState.Phase != "InProgress")
        {
            _retreatButton!.Disabled = true;
            
            if (_statusLabel != null)
            {
                _statusLabel.Text = combatState.Phase switch
                {
                    "Victory" => "Victory!",
                    "Defeat" => "Defeated...",
                    "Retreat" => "Retreated safely",
                    _ => "Combat ended"
                };
            }
            
            // Auto-hide after delay
            CallDeferred(nameof(DelayedHide));
        }
    }
    
    private async void OnRetreatButtonPressed()
    {
        if (_commandDispatcher == null || string.IsNullOrEmpty(_currentAdventurerName))
            return;
            
        try
        {
            var command = new ForceCombatRetreatCommand { AdventurerName = _currentAdventurerName };
            await _commandDispatcher.DispatchAsync(command);
        }
        catch (Exception ex)
        {
            GameLogger.Error(ex, "Failed to retreat from combat");
        }
    }
    
    private async void DelayedHide()
    {
        await Task.Delay(2000); // Wait 2 seconds
        HideCombat();
    }
}
```

## Combat Events

```csharp
// Game.Adventure/Events/CombatEvents.cs
public record CombatStartedEvent(string AdventurerName, string MonsterName);
public record CombatCompletedEvent(string AdventurerName, CombatResult Result, TimeSpan? Duration);
public record AdventurerHealthChangedEvent(string AdventurerName, int CurrentHealth, int MaxHealth);
```

## Testing Combat System

```csharp
// Game.Adventure.Tests/CombatSystemTests.cs
[TestClass]
public class CombatSystemTests
{
    private CombatSystem? _combatSystem;
    private Mock<IEventBus>? _mockEventBus;
    private TestableLoggerBackend? _logger;
    
    [TestInitialize]
    public void Setup()
    {
        _mockEventBus = new Mock<IEventBus>();
        _logger = new TestableLoggerBackend();
        GameLogger.SetBackend(_logger);
        
        _combatSystem = new CombatSystem(_mockEventBus.Object, GameLogger.Instance);
    }
    
    [TestCleanup]
    public void Cleanup()
    {
        _combatSystem?.Dispose();
    }
    
    [TestMethod]
    public async Task StartCombatAsync_ValidEntities_StartsCombat()
    {
        // Arrange
        var adventurer = new CombatEntityStats
        {
            Name = "Hero",
            MaxHealth = 100,
            CurrentHealth = 100,
            AttackPower = 20,
            Defense = 5
        };
        
        var monster = new CombatEntityStats
        {
            Name = "Goblin",
            MaxHealth = 50,
            CurrentHealth = 50,
            AttackPower = 15,
            Defense = 2
        };
        
        // Act
        await _combatSystem!.StartCombatAsync("Hero", adventurer, monster);
        
        // Assert
        Assert.IsTrue(_combatSystem.IsInCombat("Hero"));
        var combatState = _combatSystem.GetCombatState("Hero");
        Assert.IsNotNull(combatState);
        Assert.AreEqual("Hero", combatState.Adventurer.Name);
        Assert.AreEqual("Goblin", combatState.Monster.Name);
    }
    
    [TestMethod]
    public async Task CombatSystem_AdventurerDies_EndsCombatWithDefeat()
    {
        // Arrange
        var weakAdventurer = new CombatEntityStats
        {
            Name = "WeakHero",
            MaxHealth = 1,
            CurrentHealth = 1,
            AttackPower = 1,
            Defense = 0
        };
        
        var strongMonster = new CombatEntityStats
        {
            Name = "Dragon",
            MaxHealth = 1000,
            CurrentHealth = 1000,
            AttackPower = 100,
            Defense = 0
        };
        
        await _combatSystem!.StartCombatAsync("WeakHero", weakAdventurer, strongMonster);
        
        // Act & Assert
        // Wait for combat to process (in real implementation, would use event or timeout)
        await Task.Delay(100);
        
        // Combat should end automatically when adventurer dies
        Assert.IsFalse(_combatSystem.IsInCombat("WeakHero"));
    }
}
```
