# Tutorial System - Implementation Checklist

**Status**: 📋 Planning Complete - Ready for Implementation  
**Priority**: ⚡ HIGH - Core gameplay feature  
**Dependencies**: Game.Gathering (needs starter content), Game.Progression (complete ✅)

---

## Quick Reference

### What We're Building

**Tutorial Flow**:
1. Welcome → Gather materials (3x)
2. View inventory → Select recipe
3. Craft first item → Gather more during craft
4. Stock shop display
5. Make first sale
6. Show progression goals
7. Free play begins

**Progression Goal**:
- Earn 100 gold
- Craft 5 items
- Make 3 sales
- Gather 3 material types
- **Unlocks**: Adventurer Management (Phase 2)

---

## Implementation Tasks

### 🏗️ Module 1: Tutorial System Framework

**Location**: `Game.Tutorial/` (new module)

#### Core Models
- [ ] **TutorialStep** - Step definition (ID, requirements, dialogue)
  - Properties: StepId, Title, Description, Requirements, NextStep
  - Methods: IsComplete(), CanActivate()
  
- [ ] **TutorialState** - Current progress tracking
  - Properties: CurrentStepId, CompletedSteps, IsActive, StartedAt
  - Methods: CompleteStep(), Reset(), Save/Load
  
- [ ] **TutorialRequirement** - Abstract base for step requirements
  - Implementations: GatherRequirement, CraftRequirement, SaleRequirement, UIOpenRequirement

#### Systems
- [ ] **TutorialManager** - Main coordinator
  - Track current step
  - Validate step requirements
  - Fire step completion events
  - Handle tutorial state persistence
  
#### CQS Commands
- [ ] `StartTutorialCommand` - Begin tutorial sequence
- [ ] `CompleteTutorialStepCommand` - Mark step complete
- [ ] `SkipTutorialCommand` - Skip tutorial (after first completion)
- [ ] `RecordTutorialActionCommand` - Track actions for requirements

#### CQS Queries
- [ ] `GetCurrentTutorialStepQuery` - Get active step
- [ ] `IsTutorialActiveQuery` - Check if tutorial running
- [ ] `GetTutorialProgressQuery` - Get completion percentage
- [ ] `IsTutorialCompleteQuery` - Check first-time completion

#### Handlers
- [ ] `StartTutorialCommandHandler`
- [ ] `CompleteTutorialStepCommandHandler`
- [ ] `SkipTutorialCommandHandler`
- [ ] `RecordTutorialActionCommandHandler`
- [ ] `GetCurrentTutorialStepQueryHandler`
- [ ] `IsTutorialActiveQueryHandler`
- [ ] `GetTutorialProgressQueryHandler`
- [ ] `IsTutorialCompleteQueryHandler`

#### Tests
- [ ] TutorialStep validation tests
- [ ] TutorialManager step progression tests
- [ ] Requirement fulfillment tests
- [ ] State persistence tests
- [ ] Edge case tests (skip, restart, etc.)

---

### 🏗️ Module 2: Tutorial-Specific Gathering

**Location**: `Game.Gathering/` (extend existing)

#### Commands
- [ ] **TutorialGatherCommand** - Fixed drops for tutorial reliability
  - Property: GatherAttempt (1, 2, 3)
  - Guarantees specific materials per attempt
  
#### Handlers
- [ ] **TutorialGatherCommandHandler**
  - Returns predetermined drops
  - Triggers tutorial progression
  - Integrates with TutorialManager

#### Data Configuration
- [ ] **starter-materials.json**
  ```json
  {
    "materials": [
      { "id": "wood", "name": "Wood", "rarity": "Common", "description": "..." },
      { "id": "stone", "name": "Stone", "rarity": "Common", "description": "..." },
      { "id": "simple_herbs", "name": "Simple Herbs", "rarity": "Common", "description": "..." },
      { "id": "water", "name": "Fresh Water", "rarity": "Common", "description": "..." },
      { "id": "leather_scraps", "name": "Leather Scraps", "rarity": "Common", "description": "..." }
    ]
  }
  ```

- [ ] **gathering-locations.json**
  ```json
  {
    "locations": [
      {
        "id": "surrounding_area",
        "name": "Surrounding Area",
        "description": "The forest and fields around your shop",
        "gatherTime": 3,
        "drops": [...]
      }
    ]
  }
  ```

#### Integration
- [ ] Hook gathering events to tutorial system
- [ ] Add material type tracking to progression
- [ ] UI button for manual gathering

#### Tests
- [ ] Tutorial gather drops are deterministic
- [ ] Regular gathering still random
- [ ] Location configuration loading
- [ ] Material type tracking

---

### 🏗️ Module 3: Starter Content Data

**Location**: JSON files across modules

#### Recipe Data
- [ ] **Game.Crafting/Data/json/starter-recipes.json**
  ```json
  [
    {
      "recipeId": "recipe_simple_health_potion",
      "displayName": "Simple Health Potion",
      "category": "Consumables",
      "requirements": [
        { "materialId": "simple_herbs", "quantity": 1 },
        { "materialId": "water", "quantity": 1 }
      ],
      "craftTime": 30,
      "baseValue": 5,
      "unlocked": true
    }
    // + Wooden Training Sword
    // + Stone Amulet
  ]
  ```

#### Customer Data
- [ ] **Game.Shop/Data/json/tutorial-customers.json**
  ```json
  {
    "tutorialCustomer": {
      "customerId": "tutorial_customer_1",
      "name": "Eager Adventurer",
      "type": "NoviceAdventurer",
      "budget": 50,
      "purchaseRate": 1.0,
      "targetItem": "recipe_simple_health_potion"
    }
  }
  ```

#### Item Configurations
- [ ] Update `Game.Items/Data/json/materials.json` with starter materials
- [ ] Update `Game.Items/Data/json/consumables.json` with starter items
- [ ] Update `Game.Items/Data/json/weapons.json` with training weapons
- [ ] Update `Game.Items/Data/json/accessories.json` with starter accessories

#### Tests
- [ ] All JSON files validate against schemas
- [ ] Recipes are craftable with starter materials
- [ ] Items have correct values and properties
- [ ] Tutorial customer buys appropriate items

---

### 🏗️ Module 4: Tutorial UI Components

**Location**: `Scripts/UI/Tutorial/`

#### Core UI Scripts
- [ ] **TutorialOverlayUI.cs** - Modal dialog system
  - Display step title and description
  - Show character portrait (optional)
  - Handle dismiss/continue actions
  - Support for multiple dialogue pages
  
- [ ] **TutorialHighlightUI.cs** - Element highlighting
  - Create pulsing outline around target elements
  - Dim non-tutorial UI elements
  - Pointer/arrow indicators
  - Spotlight effect
  
- [ ] **TutorialTooltipUI.cs** - Contextual tooltips
  - Follow mouse/highlighted element
  - Show helpful hints
  - Auto-hide on action completion
  
- [ ] **TutorialDialogUI.cs** - NPC guide dialogue
  - Character portrait display
  - Typewriter text effect (optional)
  - Multiple dialogue choices support
  - Skip dialogue option

#### Godot Scenes
- [ ] `TutorialOverlay.tscn` - Main tutorial modal
- [ ] `TutorialHighlight.tscn` - Highlight component (reusable)
- [ ] `TutorialTooltip.tscn` - Tooltip popup
- [ ] `TutorialDialog.tscn` - NPC dialogue box

#### Integration Points
- [ ] Subscribe to TutorialManager events
- [ ] Highlight specific UI elements by name/path
- [ ] Block interaction with non-tutorial elements
- [ ] Show/hide based on tutorial state

#### Tests
- [ ] Manual testing checklist (UI components)
- [ ] Scene loading tests
- [ ] Event subscription tests
- [ ] Highlight positioning tests

---

### 🏗️ Module 5: Progression UI Enhancements

**Location**: `Scripts/UI/Progression/`

#### UI Components
- [ ] **ProgressionTrackerUI.cs** - Persistent milestone display
  - Show current milestone
  - Display requirement progress (checkmarks/progress bars)
  - Update in real-time via events
  - Collapsible/expandable panel
  
- [ ] **MilestoneNotificationUI.cs** - Celebration dialogs
  - Unlock celebration animation
  - Phase transition announcement
  - Confetti/sparkle effects
  - "New Features Unlocked" dialog

#### Godot Scenes
- [ ] `ProgressionTracker.tscn` - Always-visible panel
- [ ] `MilestoneUnlock.tscn` - Celebration overlay
- [ ] `PhaseTransition.tscn` - Phase change animation

#### Integration
- [ ] Subscribe to `ProgressionManager.MilestoneCompleted` event
- [ ] Subscribe to `ProgressionManager.PhaseAdvanced` event
- [ ] Subscribe to `ProgressionManager.ProgressUpdated` event
- [ ] Query current progress via CQS
- [ ] Animate progress bar changes

#### Tests
- [ ] UI updates on progress changes
- [ ] Milestone unlock celebration triggers
- [ ] Phase transition UI sequence
- [ ] Collapsible panel state persistence

---

### 🏗️ Module 6: Main Game Integration

**Location**: `Scripts/Scenes/MainGameScene.cs` and related

#### Integration Tasks
- [ ] **Add gathering button to main UI**
  - Position: Bottom-right corner
  - Keyboard shortcut: G key
  - Show cooldown timer
  - Pulse when available
  
- [ ] **Add tutorial initialization on first launch**
  ```csharp
  public override void _Ready()
  {
      // ...existing initialization...
      
      // Check if tutorial needed
      var isTutorialComplete = await _dispatcher.DispatchQueryAsync<IsTutorialCompleteQuery, bool>(new IsTutorialCompleteQuery());
      
      if (!isTutorialComplete)
      {
          await _dispatcher.DispatchAsync(new StartTutorialCommand());
      }
  }
  ```
  
- [ ] **Hook tutorial events to game actions**
  - Gathering → TutorialManager.RecordGatherAction()
  - Crafting → TutorialManager.RecordCraftAction()
  - Shop stocking → TutorialManager.RecordStockAction()
  - Sale completed → TutorialManager.RecordSaleAction()
  
- [ ] **Add progression tracker to main UI**
  - Position: Top-right or bottom-left
  - Persistent after tutorial
  - Collapsible option
  
- [ ] **Implement Phase 2 unlock sequence**
  - Show celebration overlay
  - Unlock adventurer tab
  - Show adventure tutorial (optional)

#### Tests
- [ ] Integration test: Complete tutorial end-to-end
- [ ] Integration test: Reach Phase 2 unlock
- [ ] UI element positioning and responsiveness
- [ ] Event hookup verification

---

## Testing & Validation

### Automated Tests

#### Unit Tests (Required)
- [ ] All TutorialManager methods
- [ ] Step requirement validation
- [ ] Progression tracking accuracy
- [ ] State persistence/loading
- [ ] CQS handler behavior

#### Integration Tests (Required)
- [ ] Tutorial → Gathering integration
- [ ] Tutorial → Crafting integration
- [ ] Tutorial → Shop integration
- [ ] Tutorial → Progression integration
- [ ] Full tutorial flow (mock UI)

#### Target Coverage: 90%+ for Game.Tutorial module

---

### Manual Testing

#### First-Time Player Experience
- [ ] Start new game → Tutorial begins automatically
- [ ] Complete all 7 tutorial steps in order
- [ ] Verify each step only completes when requirements met
- [ ] Check all dialogue text is clear and helpful
- [ ] Ensure UI highlights appear correctly
- [ ] Verify tooltips and help text are accurate

#### Tutorial State Persistence
- [ ] Save game during tutorial → Load → Resumes at correct step
- [ ] Complete tutorial → Close game → Relaunch → Tutorial doesn't repeat
- [ ] Skip tutorial (if enabled) → Close → Relaunch → Still skipped

#### Progression System
- [ ] Track all 4 milestone requirements correctly
- [ ] Progress bars update in real-time
- [ ] Milestone completion triggers celebration
- [ ] Phase 2 unlocks when requirements met
- [ ] Adventure tutorial begins after Phase 2 unlock

#### Edge Cases
- [ ] What if player closes game during tutorial step?
- [ ] What if player spams gather button?
- [ ] What if player has full inventory during craft?
- [ ] What if player tries to skip tutorial on first launch?

---

## Documentation

- [ ] **Tutorial step reference** (`docs/tutorial-steps.md`)
  - Complete dialogue scripts
  - Step-by-step requirements
  - Branching logic (if any)
  
- [ ] **Starter content reference** (`docs/starter-content.md`)
  - All starter recipes
  - All starter materials
  - Gathering location details
  
- [ ] **Tutorial API documentation** (XML comments)
  - TutorialManager public methods
  - CQS commands/queries
  - Tutorial event callbacks
  
- [ ] **Update main README** with tutorial system overview

---

## Acceptance Criteria

### Definition of Done

✅ Tutorial system is complete when:
- [ ] All 7 tutorial steps implemented and tested
- [ ] Tutorial begins automatically on first launch
- [ ] Tutorial state persists across saves/loads
- [ ] All UI components functional and polished
- [ ] Starter content (3 recipes, 5 materials, 1 location) configured
- [ ] Manual gathering system integrated
- [ ] Progression tracker UI visible and updating
- [ ] Phase 2 unlock celebration implemented
- [ ] 90%+ unit test coverage for Game.Tutorial
- [ ] All manual testing checklists passed
- [ ] Documentation complete

### Success Metrics (Post-Launch)

Target goals after release:
- 95%+ tutorial completion rate
- <5% skip rate on first playthrough
- 8-12 minute average tutorial time
- 30-60 minute average time to Phase 2
- >80% players reach Phase 2 in first session

---

## Implementation Sequence

### Phase 1: Core Systems
- Tutorial framework + tests
- Tutorial gathering implementation

### Phase 2: Content & UI
- Starter content data
- Tutorial UI components

### Phase 3: Integration & Polish
- Progression UI enhancements
- Main game integration
- Testing, bug fixes, polish

---

## Dependencies

### Required Before Starting
- ✅ Game.Progression module (complete)
- ✅ Game.Crafting module (complete)
- ✅ Game.Shop module (complete)
- ✅ Game.Gathering module (exists, needs content)

### Can Develop in Parallel
- Tutorial System (independent)
- Starter Content (data files)
- UI Components (mock data initially)

### Blocks Other Features
- Adventure system tutorial (needs Phase 2 unlock)
- Advanced tutorials (needs basic tutorial framework)
- Contextual help system (needs tutorial completion tracking)

---

## Risk Assessment

### High Risk
⚠️ **Tutorial UX**: Players might find tutorial too long or skip it
- **Mitigation**: Keep steps short (1-2 minutes each), test with focus group

### Medium Risk
⚠️ **State Persistence**: Tutorial state must save reliably
- **Mitigation**: Comprehensive save/load tests, auto-save after each step

### Low Risk
⚠️ **Content Balance**: Starter recipes might be too easy/hard
- **Mitigation**: Playtesting, easy to adjust JSON values post-launch

---

## Next Steps

1. **Review this plan** with team
2. **Create feature branch**: `feature/tutorial-system`
3. **Start with Module 1** (Tutorial Framework)
4. **Daily standups** to track progress
5. **Weekly playtests** to validate UX

---

**Document Version**: 1.1  
**Last Updated**: October 15, 2025  
**Author**: Development Team  
**Status**: 📋 Ready for Implementation  
**Note**: Time-independent implementation - complete each module thoroughly before moving forward
