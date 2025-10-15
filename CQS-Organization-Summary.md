# CQS Organization Summary

## Overview
Reorganized the Game.UI project's CQS architecture into logical subfolders for better maintainability and discoverability. The Commands, Queries, and Handlers are now organized by feature domain.

## New Structure

### Commands Organization
```
Game.UI/Commands/
├── Loading/          # Loading screen and resource queue operations
│   ├── CompleteLoadingCommand.cs
│   ├── StartLoadingCommand.cs
│   ├── UpdateLoadingProgressCommand.cs
│   └── QueueResourceCommand.cs
├── Scenes/           # Scene transitions and fade effects
│   ├── FadeTransitionCommand.cs
│   └── TransitionToSceneCommand.cs
├── Settings/         # Settings management (audio, display, persistence)
│   ├── ApplyAudioSettingsCommand.cs
│   ├── ApplyDisplaySettingsCommand.cs
│   ├── ApplySettingsCommand.cs
│   ├── LoadSettingsCommand.cs
│   └── SaveSettingsCommand.cs
└── Toasts/           # Toast notification system
    ├── ShowToastCommand.cs
    ├── ShowSimpleToastCommand.cs
    ├── ShowTitledToastCommand.cs
    ├── ShowMaterialToastCommand.cs
    ├── ShowSuccessToastCommand.cs
    ├── ShowWarningToastCommand.cs
    ├── ShowErrorToastCommand.cs
    ├── ShowInfoToastCommand.cs
    ├── ClearAllToastsCommand.cs
    └── DismissToastCommand.cs
```

### Queries Organization
```
Game.UI/Queries/
├── Loading/          # Loading system state queries
│   ├── GetLoadingConfigurationQuery.cs
│   ├── GetLoadingPhaseQuery.cs
│   ├── GetLoadingProgressQuery.cs
│   └── GetQueuedResourcesQuery.cs
├── SaveGames/        # Save file management queries
│   ├── GetAllSavesQuery.cs
│   ├── GetMostRecentSaveQuery.cs
│   └── HasSaveFilesQuery.cs
├── Scenes/           # Scene state queries
│   └── GetSceneStateQuery.cs
├── Settings/         # Settings retrieval queries
│   ├── GetAllSettingsQuery.cs
│   ├── GetAudioSettingsQuery.cs
│   └── GetDisplaySettingsQuery.cs
└── Toasts/           # Toast system queries
    ├── GetActiveToastsQuery.cs
    ├── GetActiveToastCountQuery.cs
    ├── GetToastByIdQuery.cs
    ├── GetToastsByAnchorQuery.cs
    └── IsToastLimitReachedQuery.cs
```

### Handlers Organization
```
Game.UI/Handlers/
├── Loading/          # Handlers for loading commands and queries
├── SaveGames/        # Handlers for save game queries
├── Scenes/           # Handlers for scene transition commands/queries
├── Settings/         # Handlers for settings commands and queries
└── Toasts/           # Handlers for toast commands and queries
```

## Namespace Changes

All moved files have been updated with their new namespaces:

- **Commands**: `Game.UI.Commands.{Category}`
  - Example: `Game.UI.Commands.Settings`, `Game.UI.Commands.Toasts`

- **Queries**: `Game.UI.Queries.{Category}`
  - Example: `Game.UI.Queries.Loading`, `Game.UI.Queries.SaveGames`

- **Handlers**: `Game.UI.Handlers.{Category}`
  - Example: `Game.UI.Handlers.Scenes`, `Game.UI.Handlers.Toasts`

## Updated Files

### Service Registration
- **UIServiceCollectionExtensions.cs**: Updated all using statements to reference the new namespaces

### System Files
- **IFadeTransitionService.cs**: Updated to use `Game.UI.Commands.Scenes`
- **NoOpFadeTransitionService.cs**: Updated to use `Game.UI.Commands.Scenes`
- **SceneManagerSystem.cs**: Updated to use `Game.UI.Queries.Scenes` with alias for SceneState

### Controller Files (Scripts/UI/Scenes/)
- **LoadingScreenController.cs**: Uses `Game.UI.Commands.Settings` and `Game.UI.Commands.Scenes`
- **MainMenuController.cs**: Uses `Game.UI.Queries.SaveGames` and `Game.UI.Commands.Scenes`
- **SettingsMenuController.cs**: Uses `Game.UI.Commands.Settings`, `Game.UI.Commands.Scenes`, and `Game.UI.Queries.Settings`
- **SplashScreenController.cs**: Uses `Game.UI.Commands.Scenes`
- **CreditsScreenController.cs**: Uses `Game.UI.Commands.Scenes`

### Other Files
- **MainGameScene.cs**: Uses `Game.UI.Commands.Toasts`
- **FadeTransition.cs**: Uses `Game.UI.Commands.Scenes`

## Benefits

1. **Improved Discoverability**: Related commands/queries/handlers are grouped together
2. **Better Maintainability**: Easier to find and update related functionality
3. **Clearer Separation of Concerns**: Each subfolder represents a distinct feature domain
4. **Scalability**: Easy to add new features by creating new subfolders
5. **Reduced Namespace Pollution**: More specific using statements in consuming code

## Build Status

✅ Main game project (Game.csproj) builds successfully
✅ All Game.UI library code compiles
✅ Test project (Game.UI.Tests) builds successfully
✅ All 147 UI tests pass

## Migration Notes

- All fully qualified namespace references (`Game.UI.Commands.TransitionToSceneCommand`) have been updated to use simple names with appropriate using statements
- No breaking changes to public APIs - only internal organization
- DI container registrations remain unchanged in functionality
