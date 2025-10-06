# CQS Pattern Examples

This document provides examples of implementing Command Query Separation (CQS) patterns in the Fantasy Shop Keeper game.

## Command Definition Example

```csharp
// Basic command structure
public record StartAdventureCommand : ICommand
{
    public string AdventurerName { get; init; } = string.Empty;
    public int DungeonLevel { get; init; } = 1;
    public int Duration { get; init; } = 60; // seconds
}

// UI command example
public record ShowToastCommand : ICommand
{
    public string Message { get; init; } = string.Empty;
    public string Type { get; init; } = "info"; // info, success, warning, error
    public float Duration { get; init; } = 3.0f;
}
```

## Query Definition Example

```csharp
// Query for adventure status
public record GetAdventurerStatusQuery : IQuery<AdventurerStatusDto>
{
    public string AdventurerName { get; init; } = string.Empty;
}

// Query result DTO
public record AdventurerStatusDto(
    string Name,
    AdventurerState State,
    int CurrentHealth,
    int MaxHealth,
    TimeSpan? TimeRemaining
);
```

## Handler Implementation Example

```csharp
// Command handler
public class StartAdventureCommandHandler : ICommandHandler<StartAdventureCommand>
{
    private readonly IAdventureSystem _adventureSystem;
    private readonly ILogger _logger;

    public StartAdventureCommandHandler(IAdventureSystem adventureSystem, ILogger logger)
    {
        _adventureSystem = adventureSystem ?? throw new ArgumentNullException(nameof(adventureSystem));
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }

    public async Task HandleAsync(StartAdventureCommand command, CancellationToken cancellationToken = default)
    {
        _logger.Info($"Starting adventure for {command.AdventurerName}");
        
        await _adventureSystem.StartAdventureAsync(
            command.AdventurerName, 
            command.DungeonLevel, 
            TimeSpan.FromSeconds(command.Duration)
        );
    }
}

// Query handler
public class GetAdventurerStatusQueryHandler : IQueryHandler<GetAdventurerStatusQuery, AdventurerStatusDto>
{
    private readonly IAdventureSystem _adventureSystem;

    public GetAdventurerStatusQueryHandler(IAdventureSystem adventureSystem)
    {
        _adventureSystem = adventureSystem ?? throw new ArgumentNullException(nameof(adventureSystem));
    }

    public async Task<AdventurerStatusDto> HandleAsync(GetAdventurerStatusQuery query, CancellationToken cancellationToken = default)
    {
        var adventurer = await _adventureSystem.GetAdventurerAsync(query.AdventurerName);
        
        return new AdventurerStatusDto(
            adventurer.Name,
            adventurer.State,
            adventurer.CurrentHealth,
            adventurer.MaxHealth,
            adventurer.GetTimeRemaining()
        );
    }
}
```

## Usage in Godot Scenes

```csharp
public partial class AdventureUI : Control
{
    private ICommandDispatcher? _commandDispatcher;
    private IQueryDispatcher? _queryDispatcher;

    public override void _Ready()
    {
        // Get dispatchers from DI container
        _commandDispatcher = ServiceLocator.GetService<ICommandDispatcher>();
        _queryDispatcher = ServiceLocator.GetService<IQueryDispatcher>();
    }

    public async void OnStartAdventureButtonPressed()
    {
        var command = new StartAdventureCommand
        {
            AdventurerName = "Hero",
            DungeonLevel = 1,
            Duration = 120
        };

        await _commandDispatcher!.DispatchAsync(command);
    }

    public async void UpdateAdventurerStatus()
    {
        var query = new GetAdventurerStatusQuery { AdventurerName = "Hero" };
        var status = await _queryDispatcher!.DispatchAsync(query);
        
        // Update UI with status information
        UpdateHealthBar(status.CurrentHealth, status.MaxHealth);
        UpdateStateLabel(status.State.ToString());
    }
}
```

## Best Practices

### Do
- Keep commands and queries immutable using `record` types
- Use meaningful names that describe the operation
- Validate input in handlers, not in commands/queries
- Keep handlers focused on single responsibility
- Use dependency injection for all handler dependencies

### Don't
- Put business logic in commands or queries
- Make commands or queries mutable
- Access external dependencies directly from commands/queries
- Create god handlers that do multiple things
- Forget to handle exceptions in handlers

## Error Handling

```csharp
public class StartAdventureCommandHandler : ICommandHandler<StartAdventureCommand>
{
    public async Task HandleAsync(StartAdventureCommand command, CancellationToken cancellationToken = default)
    {
        try
        {
            // Validate input
            if (string.IsNullOrEmpty(command.AdventurerName))
                throw new ArgumentException("Adventurer name is required");

            // Execute business logic
            await _adventureSystem.StartAdventureAsync(command.AdventurerName, command.DungeonLevel);
        }
        catch (AdventurerBusyException ex)
        {
            _logger.Warning($"Adventurer {command.AdventurerName} is already on an adventure");
            throw new BusinessLogicException("Adventurer is already busy", ex);
        }
        catch (Exception ex)
        {
            _logger.Error(ex, $"Failed to start adventure for {command.AdventurerName}");
            throw;
        }
    }
}
```
