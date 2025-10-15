# Loading Screen Implementation Plan - Godot Background Loading

**Document Version:** 1.0  
**Created:** October 14, 2025  
**Status:** Technical Specification  
**Reference:** [Godot Background Loading Documentation](https://docs.godotengine.org/en/latest/tutorials/io/background_loading.html)

## 📋 Overview

This document provides a detailed technical plan for implementing the Loading Screen using Godot's native background loading capabilities. The implementation will leverage `ResourceLoader.load_threaded_request()`, `load_threaded_get_status()`, and `load_threaded_get()` to provide real progress feedback during asset loading.

## 🎯 Technical Objectives

### Core Requirements
- **Non-blocking Loading**: Use background threads to prevent UI freezing
- **Real Progress Tracking**: Display accurate loading progress percentages
- **Multiple Asset Loading**: Queue and track multiple resources simultaneously
- **Error Handling**: Graceful handling of loading failures
- **Integration with CQS**: Follow project's command/query architecture

### Performance Goals
- **Responsive UI**: Maintain 60 FPS during loading operations
- **Memory Efficiency**: Load assets without excessive memory usage
- **Loading Speed**: Optimize for fastest possible loading times
- **Progress Accuracy**: Provide meaningful progress feedback to users

## 🏗️ Architecture Design

### Godot Background Loading Integration

```csharp
// Core Godot API Usage Pattern
ResourceLoader.load_threaded_request(path);                    // Queue resource for loading
var status = ResourceLoader.load_threaded_get_status(path);    // Check loading status
var progress = new float[1];                                   // Progress tracking array
var status = ResourceLoader.load_threaded_get_status(path, progress); // Get progress
var resource = ResourceLoader.load_threaded_get(path);         // Retrieve loaded resource
```

### Loading System Components

```
LoadingSystem (Core)
├── ResourceQueueManager     # Manages loading queue and priorities
├── ProgressTracker         # Aggregates progress from multiple resources
├── LoadingPhaseManager     # Manages different loading phases
└── AssetRegistry          # Catalogs available assets for loading

LoadingScreen (UI)
├── LoadingScreenController # Scene controller and UI coordination
├── ProgressDisplay        # Visual progress bar and percentage
├── StatusDisplay          # Loading phase messages and tips
└── BackgroundAnimation    # Optional loading animations
```

## 📁 File Structure

```
# Core Loading System
Game.UI/
├── Systems/
│   ├── LoadingSystem.cs                 # Main loading coordination system
│   ├── ResourceQueueManager.cs          # Queue management for resources
│   ├── ProgressTracker.cs               # Progress aggregation and reporting
│   ├── LoadingPhaseManager.cs           # Loading phase state management
│   └── AssetRegistry.cs                 # Asset catalog and metadata
├── Commands/
│   ├── StartLoadingCommand.cs           # Begin loading process
│   ├── QueueResourceCommand.cs          # Add resource to loading queue
│   ├── UpdateLoadingProgressCommand.cs  # Progress update notifications
│   └── CompleteLoadingCommand.cs        # Loading completion handling
├── Queries/
│   ├── GetLoadingProgressQuery.cs       # Current progress information
│   ├── GetLoadingStatusQuery.cs         # Overall loading status
│   ├── GetQueuedResourcesQuery.cs       # List of queued resources
│   └── GetLoadingPhaseQuery.cs          # Current loading phase info
├── Handlers/
│   ├── StartLoadingCommandHandler.cs    # Loading initiation logic
│   ├── QueueResourceCommandHandler.cs   # Resource queuing logic
│   └── [Additional handlers...]
└── Models/
    ├── LoadingProgress.cs               # Progress data model
    ├── ResourceLoadInfo.cs             # Individual resource information
    ├── LoadingPhase.cs                 # Loading phase definition
    └── LoadingConfiguration.cs         # Loading system settings

# UI Components
Scripts/
├── Scenes/
│   └── LoadingScreen.cs                # Main loading screen controller
├── UI/
│   ├── Components/
│   │   ├── LoadingProgressBar.cs       # Visual progress display
│   │   ├── LoadingStatusText.cs        # Status message display
│   │   ├── LoadingTips.cs              # Loading tips rotation
│   │   └── LoadingAnimation.cs         # Background animations
│   └── Managers/
│       └── LoadingUIManager.cs         # UI state coordination

# Scene Files
Scenes/
├── UI/
│   └── LoadingScreen.tscn              # Loading screen scene layout

# Configuration
Data/
└── LoadingConfiguration.json           # Asset lists and loading settings
```

## 🛠️ Implementation Details

### Phase 1: Core Loading System

#### ResourceQueueManager.cs
```csharp
public class ResourceQueueManager : IDisposable
{
    private readonly Queue<ResourceLoadInfo> _loadQueue = new();
    private readonly Dictionary<string, ResourceLoadInfo> _loadingResources = new();
    private readonly HashSet<string> _completedResources = new();
    
    public void QueueResource(string path, int priority = 0, string category = "default")
    {
        var loadInfo = new ResourceLoadInfo(path, priority, category);
        _loadQueue.Enqueue(loadInfo);
    }
    
    public async Task StartLoadingAsync()
    {
        while (_loadQueue.Count > 0)
        {
            var resource = _loadQueue.Dequeue();
            
            // Use Godot's background loading
            ResourceLoader.LoadThreadedRequest(resource.Path);
            _loadingResources[resource.Path] = resource;
            
            // Process in batches to avoid overwhelming the system
            if (_loadingResources.Count >= MaxConcurrentLoads)
            {
                await WaitForSomeToComplete();
            }
        }
    }
    
    public LoadingProgress GetProgress()
    {
        float totalProgress = 0f;
        int completedCount = 0;
        
        foreach (var kvp in _loadingResources)
        {
            var progress = new float[1];
            var status = ResourceLoader.LoadThreadedGetStatus(kvp.Key, progress);
            
            switch (status)
            {
                case ResourceLoader.ThreadLoadStatus.Loaded:
                    totalProgress += 1.0f;
                    completedCount++;
                    break;
                case ResourceLoader.ThreadLoadStatus.InProgress:
                    totalProgress += progress[0];
                    break;
                case ResourceLoader.ThreadLoadStatus.Failed:
                    // Handle error
                    GameLogger.Error($"Failed to load resource: {kvp.Key}");
                    completedCount++;
                    break;
            }
        }
        
        var overallProgress = totalProgress / Math.Max(1, _loadingResources.Count + _completedResources.Count);
        return new LoadingProgress(overallProgress, completedCount, GetCurrentPhase());
    }
}
```

#### LoadingSystem.cs
```csharp
public class LoadingSystem : ILoadingSystem, IDisposable
{
    private readonly ResourceQueueManager _queueManager;
    private readonly ProgressTracker _progressTracker;
    private readonly LoadingPhaseManager _phaseManager;
    private readonly IDispatcher _dispatcher;
    
    private bool _isLoading = false;
    private CancellationTokenSource? _loadingCancellation;
    
    public async Task StartLoadingAsync(LoadingConfiguration config)
    {
        if (_isLoading)
        {
            GameLogger.Warning("Loading already in progress");
            return;
        }
        
        _isLoading = true;
        _loadingCancellation = new CancellationTokenSource();
        
        try
        {
            // Phase 1: Initialize Core Systems
            await _phaseManager.StartPhase(LoadingPhase.InitializingSystems);
            await LoadCoreSystemAssets(config.CoreAssets);
            
            // Phase 2: Load Game Assets
            await _phaseManager.StartPhase(LoadingPhase.LoadingAssets);
            await LoadGameAssets(config.GameAssets);
            
            // Phase 3: Initialize Game State
            await _phaseManager.StartPhase(LoadingPhase.InitializingGame);
            await InitializeGameSystems();
            
            // Phase 4: Ready to Play
            await _phaseManager.StartPhase(LoadingPhase.Ready);
            
            // Notify completion
            await _dispatcher.DispatchCommandAsync(new CompleteLoadingCommand());
        }
        catch (Exception ex)
        {
            GameLogger.Error(ex, "Loading failed");
            // Handle loading failure
        }
        finally
        {
            _isLoading = false;
            _loadingCancellation?.Dispose();
        }
    }
    
    private async Task LoadCoreSystemAssets(List<string> assets)
    {
        foreach (var asset in assets)
        {
            _queueManager.QueueResource(asset, priority: 10, category: "core");
        }
        
        await _queueManager.StartLoadingAsync();
        await WaitForCategoryCompletion("core");
    }
    
    private async Task LoadGameAssets(List<string> assets)
    {
        // Queue assets by priority
        var priorityGroups = assets.GroupBy(GetAssetPriority);
        
        foreach (var group in priorityGroups.OrderByDescending(g => g.Key))
        {
            foreach (var asset in group)
            {
                _queueManager.QueueResource(asset, priority: group.Key, category: "game");
            }
        }
        
        await _queueManager.StartLoadingAsync();
        await WaitForCategoryCompletion("game");
    }
    
    public async Task<LoadingProgress> GetProgressAsync()
    {
        return _progressTracker.GetCurrentProgress();
    }
}
```

### Phase 2: Loading Screen UI

#### LoadingScreen.cs
```csharp
#nullable enable

using Game.Core.CQS;
using Game.Core.Utils;
using Game.UI.Commands;
using Game.UI.Queries;
using Game.UI.Models;
using Godot;

public partial class LoadingScreen : Control
{
    [Export] public PackedScene? NextScene { get; set; }
    [Export] public float UpdateInterval { get; set; } = 0.1f;
    
    private IDispatcher? _dispatcher;
    private LoadingProgressBar? _progressBar;
    private Label? _statusLabel;
    private Label? _percentageLabel;
    private LoadingTips? _tipsDisplay;
    private Timer? _updateTimer;
    
    private bool _loadingComplete = false;
    
    public override void _Ready()
    {
        GameLogger.SetBackend(new GodotLoggerBackend());
        GameLogger.Info("LoadingScreen initializing...");
        
        InitializeUI();
        InitializeServices();
        StartLoading();
    }
    
    private void InitializeUI()
    {
        // Cache UI components
        _progressBar = GetNode<LoadingProgressBar>("Container/ProgressSection/ProgressBar");
        _statusLabel = GetNode<Label>("Container/StatusSection/StatusLabel");
        _percentageLabel = GetNode<Label>("Container/ProgressSection/PercentageLabel");
        _tipsDisplay = GetNodeOrNull<LoadingTips>("Container/TipsSection/TipsDisplay");
        
        // Set up update timer
        _updateTimer = new Timer();
        _updateTimer.WaitTime = UpdateInterval;
        _updateTimer.Autostart = true;
        _updateTimer.Timeout += UpdateProgress;
        AddChild(_updateTimer);
        
        GameLogger.Info("Loading screen UI initialized");
    }
    
    private void InitializeServices()
    {
        _dispatcher = DependencyInjectionNode.GetService<IDispatcher>();
        GameLogger.Info("Loading screen services initialized");
    }
    
    private async void StartLoading()
    {
        if (_dispatcher == null)
        {
            GameLogger.Error("Dispatcher not available for loading");
            return;
        }
        
        try
        {
            // Start the loading process
            var loadingConfig = CreateLoadingConfiguration();
            await _dispatcher.DispatchCommandAsync(new StartLoadingCommand(loadingConfig));
            
            GameLogger.Info("Loading process started");
        }
        catch (Exception ex)
        {
            GameLogger.Error(ex, "Failed to start loading process");
            HandleLoadingError(ex);
        }
    }
    
    private async void UpdateProgress()
    {
        if (_dispatcher == null || _loadingComplete) return;
        
        try
        {
            // Query current progress
            var progressQuery = new GetLoadingProgressQuery();
            var progress = await _dispatcher.DispatchQueryAsync(progressQuery);
            
            // Update UI components
            UpdateProgressDisplay(progress);
            
            // Check if loading is complete
            if (progress.IsComplete)
            {
                _loadingComplete = true;
                await HandleLoadingComplete();
            }
        }
        catch (Exception ex)
        {
            GameLogger.Error(ex, "Error updating loading progress");
        }
    }
    
    private void UpdateProgressDisplay(LoadingProgress progress)
    {
        // Update progress bar
        if (_progressBar != null)
        {
            _progressBar.SetProgress(progress.Percentage);
        }
        
        // Update percentage label
        if (_percentageLabel != null)
        {
            _percentageLabel.Text = $"{progress.Percentage:F1}%";
        }
        
        // Update status message
        if (_statusLabel != null)
        {
            _statusLabel.Text = progress.CurrentPhase.StatusMessage;
        }
        
        // Update tips if available
        _tipsDisplay?.UpdateTips(progress.CurrentPhase.Phase);
    }
    
    private async Task HandleLoadingComplete()
    {
        GameLogger.Info("Loading completed, transitioning to next scene");
        
        // Brief delay to show 100% completion
        await Task.Delay(500);
        
        // Transition to next scene
        if (NextScene != null && _dispatcher != null)
        {
            var transitionCommand = new TransitionToSceneCommand(NextScene.ResourcePath);
            await _dispatcher.DispatchCommandAsync(transitionCommand);
        }
        else
        {
            GameLogger.Warning("No next scene configured for loading screen");
        }
    }
    
    private LoadingConfiguration CreateLoadingConfiguration()
    {
        return new LoadingConfiguration
        {
            CoreAssets = new List<string>
            {
                "res://Scenes/UI/Toast.tscn",
                "res://Scenes/MainGameScene.tscn",
                // Add other core assets
            },
            GameAssets = new List<string>
            {
                "res://Scenes/UI/AdventurerStatus.tscn",
                "res://Scenes/UI/CraftingWorkshop.tscn",
                "res://Scenes/UI/ShopManagement.tscn",
                // Add other game assets
            },
            LoadingTips = new List<string>
            {
                "Gather herbs to craft powerful potions!",
                "Keep your adventurers well-equipped for dangerous expeditions.",
                "Happy customers bring more gold to your shop!",
                "Crafting higher quality items increases your reputation.",
            }
        };
    }
    
    private void HandleLoadingError(Exception ex)
    {
        GameLogger.Error(ex, "Loading failed, showing error state");
        
        if (_statusLabel != null)
        {
            _statusLabel.Text = "Loading failed. Please restart the game.";
        }
        
        // Could show retry button or error recovery options
    }
    
    public override void _ExitTree()
    {
        _updateTimer?.QueueFree();
        GameLogger.Info("LoadingScreen exiting");
    }
}
```

#### LoadingProgressBar.cs
```csharp
#nullable enable

using Godot;

public partial class LoadingProgressBar : Control
{
    [Export] public Color ProgressColor { get; set; } = Colors.Green;
    [Export] public Color BackgroundColor { get; set; } = Colors.DarkGray;
    [Export] public bool ShowPercentage { get; set; } = true;
    [Export] public bool AnimateProgress { get; set; } = true;
    [Export] public float AnimationSpeed { get; set; } = 2.0f;
    
    private ProgressBar? _progressBar;
    private Label? _percentageLabel;
    private float _targetProgress = 0.0f;
    private float _currentProgress = 0.0f;
    
    public override void _Ready()
    {
        SetupProgressBar();
        SetupPercentageLabel();
    }
    
    private void SetupProgressBar()
    {
        _progressBar = GetNode<ProgressBar>("ProgressBar");
        if (_progressBar != null)
        {
            _progressBar.Value = 0;
            _progressBar.Step = 0.1;
            
            // Style the progress bar
            var theme = new Theme();
            var styleBox = new StyleBoxFlat();
            styleBox.BgColor = ProgressColor;
            theme.SetStylebox("fill", "ProgressBar", styleBox);
            _progressBar.Theme = theme;
        }
    }
    
    private void SetupPercentageLabel()
    {
        if (ShowPercentage)
        {
            _percentageLabel = GetNodeOrNull<Label>("PercentageLabel");
            if (_percentageLabel != null)
            {
                _percentageLabel.Text = "0%";
                _percentageLabel.HorizontalAlignment = HorizontalAlignment.Center;
            }
        }
    }
    
    public void SetProgress(float progress)
    {
        _targetProgress = Mathf.Clamp(progress, 0.0f, 100.0f);
        
        if (!AnimateProgress)
        {
            _currentProgress = _targetProgress;
            UpdateDisplay();
        }
    }
    
    public override void _Process(double delta)
    {
        if (AnimateProgress && !Mathf.IsEqualApprox(_currentProgress, _targetProgress))
        {
            _currentProgress = Mathf.MoveToward(_currentProgress, _targetProgress, 
                AnimationSpeed * (float)delta * 100.0f);
            UpdateDisplay();
        }
    }
    
    private void UpdateDisplay()
    {
        if (_progressBar != null)
        {
            _progressBar.Value = _currentProgress;
        }
        
        if (_percentageLabel != null)
        {
            _percentageLabel.Text = $"{_currentProgress:F1}%";
        }
    }
    
    public float GetProgress() => _currentProgress;
    public bool IsComplete() => Mathf.IsEqualApprox(_currentProgress, 100.0f);
}
```

## 📊 Asset Loading Strategy

### Loading Phases and Priorities

```csharp
public enum LoadingPhase
{
    InitializingSystems,    // Core engine and DI setup
    LoadingAssets,         // Game assets and resources
    InitializingGame,      // Game systems startup
    Ready                  // Transition to game
}

public static class AssetPriority
{
    public const int Critical = 10;    // Essential for basic functionality
    public const int High = 8;         // Core game features
    public const int Medium = 5;       // Standard game assets
    public const int Low = 2;          // Optional/secondary content
    public const int Background = 1;   // Can be loaded later
}
```

### Resource Categories

```csharp
// Core System Assets (Priority: Critical)
- UI Component Scenes
- Essential Game Scenes
- Core Audio Assets
- System Configuration Data

// Game Feature Assets (Priority: High)
- Adventure System Scenes
- Crafting Workshop UI
- Shop Management UI
- Character/Item Graphics

// Content Assets (Priority: Medium)
- Item Icons and Graphics
- Sound Effects
- Background Music
- Optional UI Components

// Enhancement Assets (Priority: Low)
- Additional Graphics
- Extra Sound Effects
- Optional Animations
- Secondary UI Elements
```

## 🧪 Testing Strategy

### Unit Tests
- **ResourceQueueManager**: Test queuing, prioritization, and completion tracking
- **ProgressTracker**: Verify accurate progress calculation and reporting
- **LoadingPhaseManager**: Test phase transitions and state management
- **LoadingSystem**: Test complete loading workflows

### Integration Tests
- **Godot Integration**: Test ResourceLoader API usage and error handling
- **UI Updates**: Verify progress display updates correctly
- **Scene Transitions**: Test smooth transition to loaded scenes
- **Error Recovery**: Test behavior with failed asset loads

### Performance Tests
- **Loading Speed**: Measure loading times for different asset sets
- **Memory Usage**: Monitor memory consumption during loading
- **UI Responsiveness**: Ensure 60 FPS during loading operations
- **Concurrent Loading**: Test multiple simultaneous resource loads

## 🚀 Implementation Roadmap

### Step 1: Core Infrastructure
1. Implement `ResourceQueueManager` with Godot background loading
2. Create `ProgressTracker` for accurate progress reporting
3. Build `LoadingSystem` with phase management
4. Add CQS commands/queries for loading operations

### Step 2: UI Components
1. Create `LoadingProgressBar` with smooth animations
2. Implement `LoadingScreen` controller with real-time updates
3. Add loading tips and status message display
4. Create loading screen scene layout

### Step 3: Asset Configuration
1. Define asset loading categories and priorities
2. Create configuration system for asset lists
3. Implement error handling for missing assets
4. Add logging and debugging tools

### Step 4: Integration & Testing
1. Integrate with existing scene transition system
2. Test complete loading flow with real assets
3. Performance optimization and memory management
4. User experience testing and polish

## 💡 Advanced Features (Future)

### Parallel Loading Optimization
- Load multiple asset categories simultaneously
- Implement dependency-aware loading order
- Use thread pools for optimal performance

### Smart Caching
- Cache frequently used assets in memory
- Implement asset streaming for large worlds
- Add asset version checking for updates

### User Experience Enhancements
- Configurable loading screen themes
- Interactive loading elements
- Preemptive asset loading based on user behavior

---

This implementation plan provides a solid foundation for creating a professional loading screen that leverages Godot's background loading capabilities while maintaining the project's CQS architecture and performance standards.
