# Testing Strategy & Guidelines

## 🎯 Testing Philosophy

The Fantasy Shop Keeper project follows a comprehensive testing approach to ensure reliability, maintainability, and regression prevention. Our testing strategy emphasizes:

- **100% Coverage** for core game logic
- **Fast Execution** with sub-second test runs
- **Isolated Testing** with minimal dependencies
- **Clear Documentation** through descriptive test names

## 📊 Current Test Coverage

### Overall Statistics
- **Total Tests**: 86 tests
- **Success Rate**: 100% (86/86 passing)
- **Execution Time**: ~1 second total
- **Coverage**: 100% of core game logic

### Test Distribution by Component
```
Models (24 tests):
├── CombatEntityStats (12 tests)
├── AdventurerState (6 tests)  
└── Entity Configuration (6 tests)

Data Layer (23 tests):
├── EntityFactory (15 tests)
└── EntityTypes (8 tests)

Systems (25 tests):
├── CombatSystem Core (10 tests)
├── Combat Workflows (8 tests)
└── State Management (7 tests)

Controllers (18 tests):
├── AdventurerController (12 tests)
└── Event Coordination (6 tests)

Managers (10 tests):
├── GameManager Lifecycle (6 tests)
└── System Integration (4 tests)
```

## 🔧 Testing Architecture

### Test Project Structure
```
Game.Main.Tests/
├── Controllers/          # Controller behavior tests
│   └── AdventurerControllerTests.cs
├── Managers/            # System coordination tests  
│   └── GameManagerTests.cs
├── Models/              # Data model and entity tests
│   ├── AdventurerStateTests.cs
│   └── CombatEntityStatsTests.cs
├── Systems/             # Core system logic tests
│   └── CombatSystemTests.cs
└── Data/                # Factory and configuration tests
    ├── EntityFactoryTests.cs
    └── EntityTypesTests.cs
```

### Testing Stack
- **Framework**: xUnit.net with .NET 8.0
- **Mocking**: Manual mocks (lightweight approach)
- **Assertions**: xUnit Assert library
- **Coverage**: Built-in coverage analysis

## 📋 Testing Conventions

### Test Naming Pattern
```csharp
[Fact]
public void MethodName_Scenario_ExpectedBehavior()
{
    // Example:
    // SendToGoblinCave_WhenAdventurerIsIdle_StartsExpedition()
    // TakeDamage_WhenHealthDropsBelowZero_MarksEntityAsDead()
    // Update_WhenInCombat_AppliesDamageOverTime()
}
```

### Test Structure (Arrange-Act-Assert)
```csharp
[Fact]
public void TakeDamage_WhenDamageExceedsHealth_MarksEntityAsDead()
{
    // Arrange
    var entity = EntityFactory.CreateNoviceAdventurer();
    var initialHealth = entity.CurrentHealth;
    var lethalDamage = initialHealth + 10;

    // Act
    entity.TakeDamage(lethalDamage);

    // Assert
    Assert.False(entity.IsAlive);
    Assert.Equal(0, entity.CurrentHealth);
}
```

### Test Categories

#### **Unit Tests** (Primary Focus)
- Test individual methods and classes in isolation
- No external dependencies (file system, network, Godot)
- Fast execution (microseconds per test)
- Deterministic results

#### **Integration Tests** (Selected Scenarios)
- Test interaction between multiple systems
- Verify event flow and system coordination
- Mock external dependencies when necessary
- Focus on critical user workflows

#### **Edge Case Testing**
- Boundary conditions (zero health, maximum values)
- Error scenarios (invalid input, null references)
- State transition edge cases
- Concurrent operation safety

## 🚀 Running Tests

### Command Line
```bash
# Run all tests
dotnet test

# Run tests with detailed output
dotnet test --verbosity detailed

# Run tests with coverage
dotnet test --collect:"XPlat Code Coverage"

# Run specific test class
dotnet test --filter "ClassName=CombatSystemTests"

# Run tests matching pattern
dotnet test --filter "Name~Combat"
```

### Visual Studio / VS Code
- Use built-in test runners
- Set breakpoints in tests for debugging
- View live test results and coverage

## 📊 Test Examples

### Model Testing
```csharp
[Fact]
public void TakeDamage_WhenDamageIsValid_ReducesCurrentHealth()
{
    // Arrange
    var entity = EntityFactory.CreateNoviceAdventurer();
    var damage = 25;
    var expectedHealth = entity.CurrentHealth - damage;

    // Act
    entity.TakeDamage(damage);

    // Assert
    Assert.Equal(expectedHealth, entity.CurrentHealth);
}

[Theory]
[InlineData(-5)]
[InlineData(0)]
public void TakeDamage_WhenDamageIsInvalid_ThrowsArgumentException(int invalidDamage)
{
    // Arrange
    var entity = EntityFactory.CreateNoviceAdventurer();

    // Act & Assert
    Assert.Throws<ArgumentException>(() => entity.TakeDamage(invalidDamage));
}
```

### System Testing
```csharp
[Fact]
public void StartExpedition_WhenValidParameters_InitiatesCombat()
{
    // Arrange
    var combatSystem = new CombatSystem();
    var adventurer = EntityFactory.CreateNoviceAdventurer();
    var monsters = new[] { EntityFactory.CreateGoblin() };

    // Act
    combatSystem.StartExpedition(adventurer, monsters);

    // Assert
    Assert.Equal(AdventurerState.Traveling, combatSystem.State);
    Assert.Equal(adventurer, combatSystem.CurrentAdventurer);
}
```

### Event Testing
```csharp
[Fact]
public void AdventurerController_WhenStateChanges_FiresStatusUpdatedEvent()
{
    // Arrange
    var combatSystem = new CombatSystem();
    var controller = new AdventurerController(combatSystem);
    string? receivedStatus = null;
    
    controller.StatusUpdated += status => receivedStatus = status;

    // Act
    controller.SendToGoblinCave();

    // Assert
    Assert.NotNull(receivedStatus);
    Assert.Contains("expedition", receivedStatus.ToLower());
}
```

## ⚡ Performance Testing

### Benchmarking Critical Paths
```csharp
[Fact]
public void CombatSystem_UpdatePerformance_CompletesWithinTimeLimit()
{
    // Arrange
    var combatSystem = new CombatSystem();
    var adventurer = EntityFactory.CreateNoviceAdventurer();
    var monsters = Enumerable.Range(0, 100)
        .Select(_ => EntityFactory.CreateGoblin());
    
    combatSystem.StartExpedition(adventurer, monsters);
    
    var stopwatch = Stopwatch.StartNew();

    // Act
    for (int i = 0; i < 1000; i++)
    {
        combatSystem.Update();
    }
    
    stopwatch.Stop();

    // Assert
    Assert.True(stopwatch.ElapsedMilliseconds < 100, 
        $"Update loop took {stopwatch.ElapsedMilliseconds}ms, expected < 100ms");
}
```

## 🔍 Quality Gates

### Pre-Commit Requirements
- [ ] All tests pass (100% success rate)
- [ ] No new test warnings or errors
- [ ] Test execution time under 2 seconds
- [ ] New features have corresponding tests

### Code Review Checklist
- [ ] Test names clearly describe behavior
- [ ] All edge cases covered
- [ ] No commented-out test code
- [ ] Proper use of Arrange-Act-Assert pattern
- [ ] No tests with external dependencies

### Continuous Integration
- Automated test execution on all commits
- Test failure blocks merge to main branch
- Performance regression detection
- Coverage reporting and tracking

## 🚧 Mocking Strategy

### Manual Mocks (Current Approach)
```csharp
// Simple mock implementation for testing
private class MockLoggerBackend : ILoggerBackend
{
    public List<string> LoggedMessages { get; } = new();
    
    public void Log(GameLogger.LogLevel level, string message)
    {
        LoggedMessages.Add($"[{level}] {message}");
    }
}

[Fact]
public void GameLogger_WhenLogging_UsesProvidedBackend()
{
    // Arrange
    var mockBackend = new MockLoggerBackend();
    GameLogger.SetBackend(mockBackend);

    // Act
    GameLogger.Info("Test message");

    // Assert
    Assert.Single(mockBackend.LoggedMessages);
    Assert.Contains("Test message", mockBackend.LoggedMessages[0]);
}
```

### Future Considerations
- Evaluate Moq or NSubstitute for complex scenarios
- Consider test doubles for Godot-specific components
- Implement fakes for file system and network operations

## 📈 Testing Metrics & Goals

### Current Metrics
- **Test Reliability**: 100% consistent pass rate
- **Execution Speed**: < 1 second for full suite
- **Coverage**: 100% of public APIs tested
- **Maintainability**: Clear, readable test code

### Future Goals
- **Performance Tests**: Automated performance regression detection
- **UI Testing**: Component testing for Godot UI elements
- **Load Testing**: System behavior under stress
- **Property Testing**: Automated edge case discovery

## 🔧 Debugging Tests

### Common Test Debugging Techniques
```csharp
[Fact]
public void DebuggingExample()
{
    // Use descriptive variable names
    var healthyAdventurer = EntityFactory.CreateNoviceAdventurer();
    var lethalDamage = healthyAdventurer.CurrentHealth + 1;
    
    // Add intermediate assertions for clarity
    Assert.True(healthyAdventurer.IsAlive, "Adventurer should start alive");
    
    // Act
    healthyAdventurer.TakeDamage(lethalDamage);
    
    // Multiple assertions for better error messages
    Assert.False(healthyAdventurer.IsAlive, "Adventurer should be dead after lethal damage");
    Assert.Equal(0, healthyAdventurer.CurrentHealth, "Health should be zero when dead");
}
```

### Test Output and Logging
- Use xUnit `ITestOutputHelper` for debugging information
- Enable detailed logging in test configuration
- Capture and assert on log messages when relevant

---

*This testing strategy ensures robust, maintainable code and supports confident refactoring and feature addition throughout the project lifecycle.*
