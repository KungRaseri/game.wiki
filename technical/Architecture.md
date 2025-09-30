# System Architecture Overview

## 🏗️ Project Structure

The Fantasy Shop Keeper game follows a clean architecture pattern with clear separation between game logic and UI presentation.

```
Game Solution Structure:
├── Game.Main/              # Core game logic (C# Class Library)
├── Game.Main.Tests/        # Unit tests for core logic
├── Godot Project Root/     # Godot scenes and UI scripts
└── docs/                   # Documentation (git submodule)
```

## 🔧 Core Systems Architecture

### Game.Main (Core Logic)
```
Game.Main/
├── Controllers/            # High-level game controllers
│   └── AdventurerController.cs
├── Managers/              # System coordination and lifecycle
│   └── GameManager.cs
├── Models/                # Data models and entities
│   ├── AdventurerState.cs
│   └── CombatEntityStats.cs
├── Systems/               # Core game systems
│   └── CombatSystem.cs
├── Data/                  # Static data and factories
│   ├── EntityFactory.cs
│   └── EntityTypes.cs
└── Utils/                 # Utilities and logging
    ├── GameLogger.cs
    └── GodotLoggerBackend.cs
```

### Godot Project (UI and Presentation)
```
Godot Project/
├── Scenes/                # Game scenes (.tscn files)
│   ├── MainGameScene.tscn
│   └── UI/
│       ├── AdventurerStatus.tscn
│       ├── CombatLog.tscn
│       └── ExpeditionPanel.tscn
├── Scripts/               # Godot C# UI scripts
│   ├── Scenes/
│   │   └── MainGameScene.cs
│   └── UI/
│       ├── AdventurerStatusUI.cs
│       ├── CombatLogUI.cs
│       └── ExpeditionPanelUI.cs
└── project.godot
```

## 🔄 Event-Driven Architecture

### Communication Patterns

**C# Events (Logic → UI)**
- Used for game logic to notify UI components
- Type-safe, strongly-typed event handling
- Automatic cleanup via proper disposal patterns

**Godot Signals (UI → Logic)**
- Used for UI interactions to trigger game actions
- Connected via Godot editor or code
- Integrated with C# event system

### Example Event Flow
```
User clicks "Send to Dungeon" button
    ↓ (Godot Signal)
MainGameScene receives button click
    ↓ (C# Method Call)
AdventurerController.SendToGoblinCave()
    ↓ (C# Event)
StatusUpdated event fired
    ↓ (Event Handler)
AdventurerStatusUI updates display
```

## 🎯 Design Principles

### Separation of Concerns
- **Game Logic**: Pure C# with no Godot dependencies
- **UI Logic**: Godot-specific presentation and interaction
- **Data Models**: Plain C# classes/records for game state

### Dependency Direction
```
UI Layer (Godot Scripts)
    ↓ (depends on)
Controller Layer (C# Controllers)
    ↓ (depends on)
System Layer (C# Core Systems)
    ↓ (depends on)
Model Layer (C# Data Models)
```

### Testing Strategy
- **Unit Tests**: Core logic tested independently of Godot
- **Integration Tests**: UI event flow and system coordination
- **Mock Objects**: Godot dependencies mocked for isolated testing

## 🚀 Performance Considerations

### Event Management
- Cached node references in `_Ready()` for efficiency
- Proper event subscription/unsubscription to prevent memory leaks
- Batched UI updates to minimize frame drops

### Memory Management
- `IDisposable` pattern for resource cleanup
- Weak references where appropriate
- Careful event handler lifecycle management

### Update Patterns
- Timer-based updates (0.1s intervals) for smooth gameplay
- Deferred calls for thread-safe UI updates
- Minimal allocations in frequently called methods

## 🔧 Key Components

### GameManager
**Purpose**: Central coordinator for all game systems
**Responsibilities**:
- System initialization and lifecycle management
- Update loop coordination
- Cross-system communication facilitation

### AdventurerController
**Purpose**: High-level adventurer management
**Responsibilities**:
- Expedition coordination
- UI event handling
- Status reporting and event propagation

### CombatSystem
**Purpose**: Core combat mechanics and state management
**Responsibilities**:
- Health-based auto-combat calculations
- State machine management
- Combat event generation

### UI Components
**Purpose**: User interface and interaction
**Responsibilities**:
- Visual representation of game state
- User input handling
- Real-time display updates

## 📋 Extension Points

### Adding New Systems
1. Create core logic in `Game.Main/Systems/`
2. Add integration point in `GameManager`
3. Create UI components in Godot project
4. Connect via event-driven architecture
5. Add comprehensive unit tests

### Adding New UI Components
1. Create scene file (`.tscn`) in appropriate folder
2. Create C# script with proper event handling
3. Integrate with existing event system
4. Follow established naming conventions

## 🔍 Quality Assurance

### Code Standards
- Comprehensive XML documentation on public APIs
- Consistent naming conventions (PascalCase/camelCase)
- Proper nullable reference type handling
- Clean disposal patterns

### Testing Requirements
- 100% unit test coverage for core logic
- Integration tests for UI event flow
- Performance benchmarks for real-time systems
- Memory leak detection and prevention

---

*This architecture supports the current Milestone 1 implementation and provides a solid foundation for future milestone expansion.*
