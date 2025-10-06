# Dependency Injection Setup and Usage

This document explains how to set up and use dependency injection in the Fantasy Shop Keeper game.

## DI Container Setup

### Service Registration

```csharp
// Game.Main/DI/ServiceRegistration.cs
public static class ServiceRegistration
{
    public static IServiceContainer RegisterServices(this IServiceContainer container)
    {
        // Register core services
        container.RegisterSingleton<ILogger, GameLogger>();
        container.RegisterSingleton<IEventBus, EventBus>();
        
        // Register CQS infrastructure
        container.RegisterSingleton<ICommandDispatcher, CommandDispatcher>();
        container.RegisterSingleton<IQueryDispatcher, QueryDispatcher>();
        
        // Register game systems
        container.RegisterSingleton<ICombatSystem, CombatSystem>();
        container.RegisterSingleton<IAdventureSystem, AdventureSystem>();
        container.RegisterSingleton<IInventorySystem, InventorySystem>();
        
        // Register handlers automatically
        container.RegisterHandlers(typeof(ServiceRegistration).Assembly);
        
        return container;
    }
    
    private static void RegisterHandlers(this IServiceContainer container, Assembly assembly)
    {
        // Find all command handlers
        var commandHandlerTypes = assembly.GetTypes()
            .Where(t => t.GetInterfaces()
                .Any(i => i.IsGenericType && 
                         i.GetGenericTypeDefinition() == typeof(ICommandHandler<>)))
            .ToList();
            
        foreach (var handlerType in commandHandlerTypes)
        {
            var interfaceType = handlerType.GetInterfaces()
                .First(i => i.IsGenericType && 
                           i.GetGenericTypeDefinition() == typeof(ICommandHandler<>));
            container.RegisterTransient(interfaceType, handlerType);
        }
        
        // Find all query handlers
        var queryHandlerTypes = assembly.GetTypes()
            .Where(t => t.GetInterfaces()
                .Any(i => i.IsGenericType && 
                         i.GetGenericTypeDefinition() == typeof(IQueryHandler<,>)))
            .ToList();
            
        foreach (var handlerType in queryHandlerTypes)
        {
            var interfaceType = handlerType.GetInterfaces()
                .First(i => i.IsGenericType && 
                           i.GetGenericTypeDefinition() == typeof(IQueryHandler<,>));
            container.RegisterTransient(interfaceType, handlerType);
        }
    }
}
```

### Godot Integration

```csharp
// Scripts/DI/ServiceLocator.cs
public static class ServiceLocator
{
    private static IServiceContainer? _container;
    private static readonly object _lock = new();
    
    public static void Initialize(IServiceContainer container)
    {
        lock (_lock)
        {
            _container = container ?? throw new ArgumentNullException(nameof(container));
        }
    }
    
    public static T GetService<T>() where T : class
    {
        lock (_lock)
        {
            if (_container == null)
                throw new InvalidOperationException("ServiceLocator not initialized");
                
            return _container.Resolve<T>();
        }
    }
    
    public static object GetService(Type serviceType)
    {
        lock (_lock)
        {
            if (_container == null)
                throw new InvalidOperationException("ServiceLocator not initialized");
                
            return _container.Resolve(serviceType);
        }
    }
    
    public static void Shutdown()
    {
        lock (_lock)
        {
            _container?.Dispose();
            _container = null;
        }
    }
}
```

### Game Manager Setup

```csharp
// Scripts/Managers/GameManager.cs
public partial class GameManager : Node
{
    private static GameManager? _instance;
    public static GameManager? Instance => _instance;
    
    private IServiceContainer? _container;
    private ICommandDispatcher? _commandDispatcher;
    private IQueryDispatcher? _queryDispatcher;
    private IEventBus? _eventBus;
    
    public override void _Ready()
    {
        if (_instance != null)
        {
            QueueFree();
            return;
        }
        
        _instance = this;
        
        // Set up logging
        GameLogger.SetBackend(new GodotLoggerBackend());
        
        // Initialize DI container
        InitializeDependencyInjection();
        
        // Start game systems
        InitializeGameSystems();
        
        GameLogger.Info("GameManager initialized successfully");
    }
    
    public override void _ExitTree()
    {
        ServiceLocator.Shutdown();
        _instance = null;
        
        GameLogger.Info("GameManager shut down");
    }
    
    private void InitializeDependencyInjection()
    {
        _container = new SimpleServiceContainer();
        
        // Register all services
        _container.RegisterServices();
        
        // Initialize service locator
        ServiceLocator.Initialize(_container);
        
        // Cache frequently used services
        _commandDispatcher = _container.Resolve<ICommandDispatcher>();
        _queryDispatcher = _container.Resolve<IQueryDispatcher>();
        _eventBus = _container.Resolve<IEventBus>();
    }
    
    private void InitializeGameSystems()
    {
        // Initialize systems that need early setup
        var adventureSystem = _container!.Resolve<IAdventureSystem>();
        var inventorySystem = _container.Resolve<IInventorySystem>();
        
        // Set up cross-system event subscriptions
        SetupEventSubscriptions();
    }
    
    private void SetupEventSubscriptions()
    {
        // Example: Connect adventure events to UI updates
        _eventBus!.Subscribe<AdventurerHealthChangedEvent>(OnAdventurerHealthChanged);
        _eventBus.Subscribe<AdventureCompletedEvent>(OnAdventureCompleted);
    }
    
    // Public methods for external access
    public async Task<TResult> QueryAsync<TResult>(IQuery<TResult> query)
    {
        if (_queryDispatcher == null)
            throw new InvalidOperationException("GameManager not initialized");
            
        return await _queryDispatcher.DispatchAsync(query);
    }
    
    public async Task ExecuteAsync(ICommand command)
    {
        if (_commandDispatcher == null)
            throw new InvalidOperationException("GameManager not initialized");
            
        await _commandDispatcher.DispatchAsync(command);
    }
}
```

## Service Usage Patterns

### In Godot Scene Scripts

```csharp
public partial class AdventureUI : Control
{
    // Option 1: Direct service resolution
    private ICommandDispatcher? _commandDispatcher;
    private IQueryDispatcher? _queryDispatcher;
    
    public override void _Ready()
    {
        _commandDispatcher = ServiceLocator.GetService<ICommandDispatcher>();
        _queryDispatcher = ServiceLocator.GetService<IQueryDispatcher>();
    }
    
    public async void OnStartAdventurePressed()
    {
        var command = new StartAdventureCommand 
        { 
            AdventurerName = "Hero", 
            DungeonLevel = 1 
        };
        
        await _commandDispatcher!.DispatchAsync(command);
    }
    
    // Option 2: Via GameManager (if preferred)
    public async void OnStartAdventurePressed_Alternative()
    {
        var command = new StartAdventureCommand 
        { 
            AdventurerName = "Hero", 
            DungeonLevel = 1 
        };
        
        await GameManager.Instance!.ExecuteAsync(command);
    }
}
```

### In Command/Query Handlers

```csharp
// Handlers automatically get dependencies injected
public class StartAdventureCommandHandler : ICommandHandler<StartAdventureCommand>
{
    private readonly IAdventureSystem _adventureSystem;
    private readonly IInventorySystem _inventorySystem;
    private readonly IEventBus _eventBus;
    private readonly ILogger _logger;
    
    public StartAdventureCommandHandler(
        IAdventureSystem adventureSystem,
        IInventorySystem inventorySystem,
        IEventBus eventBus,
        ILogger logger)
    {
        _adventureSystem = adventureSystem ?? throw new ArgumentNullException(nameof(adventureSystem));
        _inventorySystem = inventorySystem ?? throw new ArgumentNullException(nameof(inventorySystem));
        _eventBus = eventBus ?? throw new ArgumentNullException(nameof(eventBus));
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }
    
    public async Task HandleAsync(StartAdventureCommand command, CancellationToken cancellationToken = default)
    {
        _logger.Info($"Starting adventure for {command.AdventurerName}");
        
        // Use injected services
        var adventurer = await _adventureSystem.GetAdventurerAsync(command.AdventurerName);
        if (adventurer.State != AdventurerState.Idle)
        {
            throw new InvalidOperationException("Adventurer is already busy");
        }
        
        await _adventureSystem.StartAdventureAsync(command.AdventurerName, command.DungeonLevel);
        
        // Publish event
        await _eventBus.PublishAsync(new AdventureStartedEvent(command.AdventurerName, command.DungeonLevel));
    }
}
```

## Service Lifetime Management

### Singleton Services

```csharp
// Services that should have only one instance
container.RegisterSingleton<ILogger, GameLogger>();
container.RegisterSingleton<IEventBus, EventBus>();
container.RegisterSingleton<ICombatSystem, CombatSystem>();
container.RegisterSingleton<IAdventureSystem, AdventureSystem>();
```

### Transient Services

```csharp
// Services that should be created fresh each time
container.RegisterTransient<ICommandHandler<StartAdventureCommand>, StartAdventureCommandHandler>();
container.RegisterTransient<IQueryHandler<GetAdventurerStatusQuery, AdventurerStatusDto>, GetAdventurerStatusQueryHandler>();
```

### Scoped Services (if needed)

```csharp
// Services that should live for a specific scope (less common in games)
container.RegisterScoped<ISessionManager, SessionManager>();
```

## Testing with DI

### Unit Test Setup

```csharp
[TestClass]
public class StartAdventureCommandHandlerTests
{
    private IServiceContainer? _container;
    private StartAdventureCommandHandler? _handler;
    private Mock<IAdventureSystem>? _mockAdventureSystem;
    
    [TestInitialize]
    public void Setup()
    {
        _container = new SimpleServiceContainer();
        
        // Register mocks
        _mockAdventureSystem = new Mock<IAdventureSystem>();
        _container.RegisterInstance<IAdventureSystem>(_mockAdventureSystem.Object);
        _container.RegisterInstance<IEventBus>(new Mock<IEventBus>().Object);
        _container.RegisterInstance<ILogger>(new Mock<ILogger>().Object);
        
        // Create handler with injected dependencies
        _handler = new StartAdventureCommandHandler(
            _container.Resolve<IAdventureSystem>(),
            _container.Resolve<IEventBus>(),
            _container.Resolve<ILogger>()
        );
    }
    
    [TestCleanup]
    public void Cleanup()
    {
        _container?.Dispose();
    }
    
    [TestMethod]
    public async Task HandleAsync_ValidCommand_StartsAdventure()
    {
        // Arrange
        var command = new StartAdventureCommand { AdventurerName = "TestHero" };
        var adventurer = new Adventurer("TestHero") { State = AdventurerState.Idle };
        
        _mockAdventureSystem!
            .Setup(x => x.GetAdventurerAsync("TestHero"))
            .ReturnsAsync(adventurer);
        
        // Act
        await _handler!.HandleAsync(command);
        
        // Assert
        _mockAdventureSystem.Verify(x => x.StartAdventureAsync("TestHero", 1), Times.Once);
    }
}
```

## Best Practices

### Registration
- Register interfaces, not concrete types where possible
- Use appropriate lifetimes (singleton for stateful services, transient for handlers)
- Register services in logical groups (core, game systems, handlers)
- Use assembly scanning for automatic handler registration

### Usage
- Always resolve services through interfaces
- Cache frequently used services in `_Ready()` methods
- Don't pass the container around - use dependency injection
- Handle null cases gracefully when service resolution fails

### Testing
- Use mocks for all dependencies in unit tests
- Create separate container instances for each test
- Verify that dependencies are called correctly
- Test both success and failure scenarios

### Error Handling
- Always validate that services are available before use
- Provide meaningful error messages when services are missing
- Log dependency resolution failures for debugging
- Have fallback behavior when optional services are unavailable
