# UI Flow Implementation Plan: Splash Screen, Loading Screen & Main Menu

**Document Version:** 1.0  
**Created:** October 14, 2025  
**Status:** Planning Phase  
**Priority:** High  

## 📋 Executive Summary

This document outlines the implementation plan for the game's initial user experience flow, including Splash Screen, Loading Screen, and Main Menu. The implementation follows the project's established CQS (Command Query Separation) architecture and Godot 4.5 best practices.

## 🎯 Objectives

### Primary Goals
- **Professional Entry Experience**: Create a polished first impression with branded splash screen
- **Smooth Asset Loading**: Implement proper asset preloading with user feedback
- **Intuitive Navigation**: Provide clear navigation options for game features
- **Consistent Architecture**: Follow established CQS patterns and DI structure

### Success Criteria
- [ ] Splash screen displays for 2-3 seconds with smooth transitions
- [ ] Loading screen shows real progress of asset loading operations
- [ ] Main menu provides access to all core game features
- [ ] Complete flow from launch to game is under 10 seconds on target hardware
- [ ] All transitions are smooth and responsive
- [ ] Code follows project's C# and Godot conventions

## 🏗️ Technical Architecture

### Design Patterns
- **CQS Implementation**: Commands for state changes, queries for data retrieval
- **Scene Management**: Centralized scene transition system
- **Dependency Injection**: Proper service registration and resolution
- **Observer Pattern**: Event-driven UI updates
- **State Machine**: Menu and loading state management

### Technology Stack
- **Godot 4.5**: Scene management and UI framework
- **C# .NET 8.0**: Business logic and systems
- **CQS Architecture**: Command/Query separation for operations
- **Dependency Injection**: Service container for loose coupling

## 📁 File Structure Plan

```
# New Scene Files
Scenes/
├── UI/
│   ├── SplashScreen.tscn          # Brand logo/title display scene
│   ├── LoadingScreen.tscn         # Asset loading progress scene
│   └── MainMenu.tscn              # Main navigation menu scene

# New Script Files
Scripts/
├── Scenes/
│   ├── SplashScreen.cs            # Splash screen controller
│   ├── LoadingScreen.cs           # Loading screen controller
│   └── MainMenu.cs                # Main menu controller
├── UI/
│   ├── Components/
│   │   ├── LoadingProgressBar.cs  # Reusable progress bar component
│   │   ├── FadeTransition.cs      # Fade in/out transition component
│   │   └── MenuButton.cs          # Standardized menu button component
│   └── Managers/
│       └── SceneTransitionManager.cs # Scene transition coordination

# New CQS System Files
Game.UI/
├── Commands/
│   ├── LoadSceneCommand.cs                 # Scene loading command
│   ├── ShowSplashScreenCommand.cs          # Splash screen display command
│   ├── UpdateLoadingProgressCommand.cs     # Loading progress update command
│   ├── TransitionToSceneCommand.cs         # Scene transition command
│   └── FadeTransitionCommand.cs            # Fade effect command
├── Queries/
│   ├── GetLoadingProgressQuery.cs          # Loading progress data query
│   ├── GetSceneStateQuery.cs               # Current scene state query
│   ├── GetAvailableSavesQuery.cs           # Save game data query
│   └── GetMenuStateQuery.cs                # Menu configuration query
├── Handlers/
│   ├── LoadSceneCommandHandler.cs          # Scene loading handler
│   ├── ShowSplashScreenCommandHandler.cs   # Splash screen handler
│   ├── UpdateLoadingProgressCommandHandler.cs # Progress update handler
│   ├── TransitionToSceneCommandHandler.cs  # Scene transition handler
│   └── FadeTransitionCommandHandler.cs     # Fade effect handler
├── Systems/
│   ├── SceneManagerSystem.cs               # Core scene management
│   ├── LoadingSystem.cs                    # Asset loading coordination
│   ├── MenuStateSystem.cs                  # Menu state management
│   └── TransitionSystem.cs                 # Transition effects system
└── Models/
    ├── SceneTransitionInfo.cs              # Scene transition data
    ├── LoadingProgress.cs                   # Loading progress data
    ├── MenuConfiguration.cs                # Menu options configuration
    └── SplashScreenConfig.cs               # Splash screen settings
```

## 🎬 User Experience Flow

### Complete User Journey
```
[Game Launch] → [Splash Screen] → [Loading Screen] → [Main Menu] → [Game Scene]
     ↓              ↓                  ↓               ↓              ↓
   Auto-start    Brand display    Asset loading    User choice    Gameplay
   (0-1 sec)     (2-3 sec)       (3-8 sec)        (User input)   (Ongoing)
```

### Detailed Flow Specifications

#### 1. Game Launch
- **Duration**: Instant
- **Actions**: Initialize DI container, start splash screen
- **User Input**: None required
- **Technical**: Load minimal systems, prepare splash

#### 2. Splash Screen  
- **Duration**: 2-3 seconds (or until user input)
- **Content**: Game logo, studio name, "Fantasy Shop Keeper" title
- **Effects**: Fade in (0.5s), display (2s), fade out (0.5s)
- **User Input**: Any key/click skips to loading
- **Technical**: Preload splash assets, initialize core systems

#### 3. Loading Screen
- **Duration**: 3-8 seconds (asset-dependent)
- **Content**: Progress bar, loading messages, background art
- **Effects**: Smooth progress updates, rotating loading indicator
- **User Input**: None (no skip option during critical loading)
- **Technical**: Load game assets, initialize game systems

#### 4. Main Menu
- **Duration**: Until user selection
- **Content**: Navigation options, game title, settings access
- **Effects**: Hover animations, selection feedback
- **User Input**: Navigate and select options
- **Technical**: Ready for game launch, save/load management

## 🛠️ Implementation Phases

### Phase 1: Core Infrastructure
**Objective**: Establish foundational systems for scene management and transitions

#### Deliverables:
- [ ] **Scene Management System**
  - `SceneManagerSystem.cs` - Core scene loading and management
  - `SceneTransitionInfo.cs` - Data model for scene transitions
  - Scene loading commands and handlers
  
- [ ] **Loading System** 
  - `LoadingSystem.cs` - Async asset loading coordination
  - `LoadingProgress.cs` - Progress tracking model
  - Progress update commands and handlers

- [ ] **Base UI Components**
  - `FadeTransition.cs` - Reusable fade in/out effects
  - `LoadingProgressBar.cs` - Progress display component
  - Transition commands and handlers

#### Technical Requirements:
- Async/await patterns for non-blocking operations
- Progress reporting with percentage and status messages
- Godot resource preloading integration
- Error handling for failed asset loads

#### Testing Criteria:
- Scene transitions work without errors
- Loading progress updates smoothly
- Fade effects render correctly
- Memory usage remains stable during transitions

### Phase 2: Splash Screen
**Objective**: Create branded entry point with professional presentation

#### Deliverables:
- [ ] **Splash Screen Scene**
  - `SplashScreen.tscn` - Logo and title layout
  - Background color/gradient matching game theme
  - Proper anchoring for different screen resolutions
  
- [ ] **Splash Screen Controller**
  - `SplashScreen.cs` - Auto-advance and user input handling
  - Integration with fade transition system
  - Connection to loading screen transition

- [ ] **Splash Screen Commands**
  - `ShowSplashScreenCommand.cs` - Splash display command
  - Handler implementation with proper async patterns

#### Content Specifications:
- **Logo**: Game title "Fantasy Shop Keeper" (prominent display)
- **Studio**: Development attribution (optional)
- **Background**: Dark theme consistent with main game
- **Typography**: Professional fonts matching UI theme

#### Interaction Specifications:
- **Auto-advance**: 2.5 seconds default timing
- **Skip Input**: Any keyboard key or mouse click
- **Fade Timing**: 0.5s fade in, 0.5s fade out
- **No Loading**: Splash assets pre-loaded in main scene

#### Testing Criteria:
- Splash displays correctly on all target resolutions
- Auto-advance works consistently
- Skip input responds immediately
- Transition to loading screen is smooth

### Phase 3: Loading Screen
**Objective**: Provide feedback during asset loading with engaging presentation

#### Deliverables:
- [ ] **Loading Screen Scene**
  - `LoadingScreen.tscn` - Progress bar and status layout
  - Background artwork or simple animated pattern
  - Loading tips or flavor text (optional)
  
- [ ] **Loading Screen Controller**
  - `LoadingScreen.cs` - Progress monitoring and display updates
  - Integration with asset loading system
  - Connection to main menu transition

- [ ] **Progress Components**
  - `LoadingProgressBar.cs` - Visual progress indicator
  - Status text updates with loading phases
  - Smooth animation and percentage display

#### Loading Phases:
1. **Initializing** (0-10%): Core systems startup
2. **Loading Assets** (10-70%): Textures, sounds, scenes
3. **Preparing Game** (70-90%): Game systems initialization  
4. **Ready** (90-100%): Final preparations, transition ready

#### Technical Implementation:
- **Async Loading**: Non-blocking asset loading with progress callbacks
- **Resource Management**: Proper disposal of unused assets
- **Error Handling**: Graceful failure with user feedback
- **Performance**: Loading optimization for target hardware

#### Testing Criteria:
- Progress bar updates smoothly without stuttering
- Loading completes successfully on target hardware
- Error states display appropriate messages
- Memory usage remains within acceptable limits

### Phase 4: Main Menu
**Objective**: Create intuitive navigation hub for game features

#### Deliverables:
- [ ] **Main Menu Scene**
  - `MainMenu.tscn` - Button layout and navigation structure
  - Background design consistent with game theme
  - Responsive layout for different screen sizes
  
- [ ] **Main Menu Controller**
  - `MainMenu.cs` - Navigation logic and button handling
  - Integration with game scene transitions
  - Save/load game management integration

- [ ] **Menu Components**
  - `MenuButton.cs` - Standardized button component
  - Hover effects and selection feedback
  - Consistent styling across all menu options

#### Menu Options:
- **Start New Game**: Launch fresh game session
- **Continue Game**: Resume from saved progress (if available)
- **Settings**: Access game configuration options
- **Quit Game**: Exit application gracefully

#### Advanced Features (Optional):
- **Save Game Preview**: Show save file details for continue option
- **Achievement Display**: Recent accomplishments showcase
- **Version Information**: Game version and build information
- **Social Links**: Community or developer links

#### Interaction Specifications:
- **Keyboard Navigation**: Arrow keys and Enter for accessibility
- **Mouse Support**: Click and hover interactions
- **Controller Support**: Gamepad navigation (future consideration)
- **Visual Feedback**: Clear indication of selected/hovered options

#### Testing Criteria:
- All menu options function correctly
- Navigation is intuitive and responsive
- Visual feedback is clear and immediate
- Save/load integration works properly

### Phase 5: Integration & Polish
**Objective**: Complete the flow integration and ensure production quality

#### Deliverables:
- [ ] **Project Configuration**
  - Update `project.godot` to set splash screen as main scene
  - Configure autoload systems for new managers
  - Set proper scene loading priorities

- [ ] **Dependency Injection Updates**
  - Register new systems in DI container
  - Configure service lifetimes appropriately
  - Ensure proper disposal patterns

- [ ] **Testing & Validation**
  - Complete flow testing from launch to game
  - Performance profiling and optimization
  - Memory leak detection and prevention

#### Integration Points:
- **Existing Game Scene**: Smooth transition from main menu
- **Save System**: Proper integration with continue functionality
- **Settings System**: Connection to game configuration
- **Error Handling**: Graceful degradation for system failures

#### Performance Targets:
- **Total Flow Time**: Under 10 seconds on target hardware
- **Memory Usage**: No more than 50MB increase during loading
- **Asset Loading**: Parallel loading where possible
- **Transition Smoothness**: 60 FPS during all transitions

#### Quality Assurance:
- [ ] Cross-resolution testing (1280x720, 1920x1080, 2560x1440)
- [ ] Performance testing on minimum hardware specifications
- [ ] User experience testing with multiple testers
- [ ] Accessibility considerations (keyboard navigation, color contrast)

## 🎨 Visual Design Specifications

### Color Palette
Following the existing game theme:
- **Primary Background**: `Color(0.1, 0.1, 0.15, 1)` (Dark blue-gray)
- **UI Elements**: Consistent with existing toast and button styling
- **Accent Colors**: Highlight colors for interactive elements
- **Text Colors**: High contrast for readability

### Typography
- **Headers**: Large, bold fonts for titles and section headers
- **Body Text**: Clear, readable fonts for descriptions and status
- **UI Text**: Consistent with existing button and label styling
- **Sizing**: Responsive text scaling for different resolutions

### Layout Principles
- **Consistency**: Align with existing UI component spacing and layout
- **Hierarchy**: Clear visual hierarchy for navigation and information
- **Responsiveness**: Adaptive layouts for different screen sizes
- **Accessibility**: Adequate contrast ratios and interactive element sizing

## 📊 Testing Strategy

### Unit Testing
- **Scene Controllers**: Test state management and transition logic
- **Command Handlers**: Verify proper command execution and error handling
- **Loading System**: Test progress tracking and async operations
- **UI Components**: Validate component behavior and state updates

### Integration Testing
- **Complete Flow**: Test entire user journey from launch to game
- **Scene Transitions**: Verify smooth transitions between all scenes
- **Asset Loading**: Test loading performance and error recovery
- **Save/Load Integration**: Validate save game detection and loading

### Performance Testing
- **Loading Times**: Measure asset loading performance on target hardware
- **Memory Usage**: Profile memory consumption during transitions
- **Frame Rate**: Ensure 60 FPS during transitions and animations
- **Resource Cleanup**: Verify proper disposal of assets and objects

### User Experience Testing
- **Usability Testing**: Test with multiple users for intuitive navigation
- **Accessibility Testing**: Keyboard navigation and screen reader compatibility
- **Cross-Platform Testing**: Verify consistent behavior across target platforms
- **Edge Case Testing**: Test behavior with missing saves, corrupted data, etc.

## 🚀 Deployment Considerations

### Project Configuration
- **Main Scene**: Update to point to SplashScreen.tscn
- **Autoload Services**: Register scene management and loading systems
- **Export Settings**: Ensure all new scenes and assets are included
- **Performance**: Configure loading optimization for target platforms

### Asset Organization
- **Scene Structure**: Maintain consistent folder organization
- **Resource Paths**: Use proper Godot resource paths for cross-platform compatibility
- **Asset Preloading**: Identify critical assets for immediate loading
- **Resource Cleanup**: Implement proper asset disposal to prevent memory leaks

### Quality Gates
- [ ] All automated tests pass
- [ ] Performance targets met on minimum hardware
- [ ] Cross-resolution compatibility verified
- [ ] User experience validation completed
- [ ] Code review and approval process completed

## 📈 Success Metrics

### Technical Metrics
- **Loading Time**: Complete flow under 10 seconds
- **Memory Usage**: Stable memory consumption without leaks
- **Frame Rate**: Consistent 60 FPS during transitions
- **Error Rate**: Zero critical errors during normal operation

### User Experience Metrics
- **User Satisfaction**: Positive feedback on entry experience
- **Navigation Efficiency**: Users can reach desired features quickly
- **Skip Rate**: Balanced use of skip functionality (not excessive)
- **Accessibility**: Full keyboard navigation functionality

### Maintenance Metrics
- **Code Quality**: Adherence to project coding standards
- **Test Coverage**: Comprehensive test coverage for all new systems
- **Documentation**: Complete documentation for future maintenance
- **Extensibility**: Easy addition of new menu options or loading phases

## 🔄 Future Enhancements

### Phase 2 Features (Future Considerations)
- **Animated Backgrounds**: Dynamic visual effects during loading and menu
- **Audio Integration**: Background music and sound effects
- **Save Game Previews**: Detailed information about save files
- **Achievement Showcase**: Recent accomplishments display
- **Customization Options**: User preference for splash screen timing
- **Localization Support**: Multi-language text and assets

### Performance Optimizations
- **Asset Streaming**: On-demand loading for faster startup
- **Texture Compression**: Optimized asset formats for faster loading
- **Parallel Processing**: Multi-threaded loading where applicable
- **Caching Systems**: Smart caching for frequently accessed assets

### Accessibility Improvements
- **Screen Reader Support**: ARIA labels and navigation assistance
- **Colorblind Support**: Alternative visual indicators
- **Motor Accessibility**: Configurable input timing and alternatives
- **Cognitive Accessibility**: Clear, simple navigation with optional guidance

---

## 📋 Implementation Checklist

### Pre-Implementation
- [ ] Review plan with development team
- [ ] Validate technical approach with architecture team
- [ ] Confirm UI/UX design direction
- [ ] Set up development branch for implementation

### Development Phase
- [ ] Complete Phase 1: Core Infrastructure
- [ ] Complete Phase 2: Splash Screen
- [ ] Complete Phase 3: Loading Screen  
- [ ] Complete Phase 4: Main Menu
- [ ] Complete Phase 5: Integration & Polish

### Quality Assurance
- [ ] Execute full testing strategy
- [ ] Performance validation on target hardware
- [ ] User experience validation with test users
- [ ] Code review and documentation review

### Deployment
- [ ] Update project configuration
- [ ] Asset organization and optimization
- [ ] Final integration testing
- [ ] Production deployment preparation

---

**Document Approval:**
- [ ] Technical Lead Review
- [ ] UI/UX Design Review  
- [ ] Project Manager Approval
- [ ] Implementation Ready

**Next Steps:**
1. Review this plan and provide feedback
2. Approve implementation approach
3. Begin Phase 1: Core Infrastructure development
4. Set up regular progress reviews and milestone checkpoints
