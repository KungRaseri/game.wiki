# Tutorial Flow - Visual Reference

## Game Start Flow

```mermaid
flowchart TD
    Start([🎮 GAME START]) --> Check{First Launch?}
    Check -->|Yes| Tutorial[📚 Tutorial Begins]
    Check -->|No| MainGame[🎮 Main Game<br/>Free Play]
    
    style Start fill:#3498db,stroke:#2c3e50,color:#fff
    style Tutorial fill:#27ae60,stroke:#2c3e50,color:#fff
    style MainGame fill:#f39c12,stroke:#2c3e50,color:#fff
```

## Tutorial Sequence Flow

```mermaid
flowchart TD
    Start([📚 TUTORIAL START]) --> Step1[Step 1: Welcome & Introduction]
    Step1 --> Step2[Step 2: Manual Gathering<br/>Complete 3 gathers]
    Step2 --> Step3[Step 3: View Inventory & Recipe Book]
    Step3 --> Step4[Step 4: Craft First Item<br/>Simple Health Potion]
    Step4 --> Step5[Step 5: Stock Your Shop]
    Step5 --> Step6[Step 6: First Sale]
    Step6 --> Step7[Step 7: Show Progression Goals]
    Step7 --> FreePlay([🎮 FREE PLAY - PHASE 1])
    FreePlay --> Complete{All Milestones<br/>Complete?}
    Complete -->|Yes| Phase2([🎊 PHASE 2 UNLOCKED])
    Complete -->|No| FreePlay
    
    style Start fill:#3498db,stroke:#2c3e50,color:#fff
    style Step1 fill:#9b59b6,stroke:#2c3e50,color:#fff
    style Step2 fill:#9b59b6,stroke:#2c3e50,color:#fff
    style Step3 fill:#9b59b6,stroke:#2c3e50,color:#fff
    style Step4 fill:#9b59b6,stroke:#2c3e50,color:#fff
    style Step5 fill:#9b59b6,stroke:#2c3e50,color:#fff
    style Step6 fill:#9b59b6,stroke:#2c3e50,color:#fff
    style Step7 fill:#9b59b6,stroke:#2c3e50,color:#fff
    style FreePlay fill:#27ae60,stroke:#2c3e50,color:#fff
    style Phase2 fill:#e74c3c,stroke:#2c3e50,color:#fff
```

## Detailed Tutorial Steps

### Step 1: Welcome & Introduction
┌────────────────────────────────────────┐
│ 👋 Welcome Dialog                      │
│ ┌────────────────────────────────────┐ │
│ │ "Welcome to your shop!"            │ │
│ │                                    │ │
│ │ Click "Gather Materials" to begin  │ │
│ └────────────────────────────────────┘ │
│            ↓                           │
│     [Gather Materials]  ← Highlighted  │
└────────────────────────────────────────┘
         ↓ (Player clicks)
         
Step 2: Manual Gathering
┌────────────────────────────────────────┐
│ 🌲 Gathering in Progress               │
│ ┌────────────────────────────────────┐ │
│ │ [=====>    ] Gathering...          │ │
│ └────────────────────────────────────┘ │
│         ↓ (Complete)                   │
│ ┌────────────────────────────────────┐ │
│ │ ✅ You found: Wood x2              │ │
│ └────────────────────────────────────┘ │
│ "Gather 2 more times" (Progress: 1/3) │
└────────────────────────────────────────┘
         ↓ (Repeat 2 more times)
         ↓ (Total: 3 gathers)
         
Step 3: View Inventory & Recipe Book
┌────────────────────────────────────────┐
│ "Open your Inventory"                  │
│ [Inventory] ← Highlighted              │
└────────────────────────────────────────┘
         ↓ (Player opens)
┌────────────────────────────────────────┐
│ 📦 Inventory                           │
│ ┌────────────────────────────────────┐ │
│ │ Wood x2                            │ │
│ │ Stone x1                           │ │
│ │ Simple Herbs x1                    │ │
│ └────────────────────────────────────┘ │
│ "Now open Recipe Book"                 │
│ [Recipe Book] ← Highlighted            │
└────────────────────────────────────────┘
         ↓ (Player opens)
┌────────────────────────────────────────┐
│ 📖 Recipe Book                         │
│ ┌────────────────────────────────────┐ │
│ │ ✅ Simple Health Potion ← Select   │ │
│ │ ✅ Wooden Training Sword           │ │
│ │ ✅ Stone Amulet                    │ │
│ └────────────────────────────────────┘ │
│ "Select Simple Health Potion"          │
└────────────────────────────────────────┘
         ↓ (Player selects)
         
Step 4: Craft First Item
┌────────────────────────────────────────┐
│ 🛠️ Simple Health Potion               │
│ Requirements:                          │
│ • Simple Herbs x1  ✅                  │
│ • Water x1         ✅                  │
│                                        │
│ [Craft] ← Highlighted                  │
└────────────────────────────────────────┘
         ↓ (Player clicks Craft)
┌────────────────────────────────────────┐
│ ⏱️ Crafting: Simple Health Potion     │
│ [========>  ] Crafting...              │
│                                        │
│ "Gather more materials while waiting" │
│ [Gather Materials] ← Can still click   │
└────────────────────────────────────────┘
         ↓ (Wait for completion)
┌────────────────────────────────────────┐
│ ✅ Crafting Complete!                  │
│ Simple Health Potion x1 → Inventory    │
└────────────────────────────────────────┘
         
Step 5: Stock Your Shop
┌────────────────────────────────────────┐
│ "Open Shop panel"                      │
│ [Shop] ← Highlighted                   │
└────────────────────────────────────────┘
         ↓ (Player opens)
┌────────────────────────────────────────┐
│ 🏪 Shop Display (6 slots)              │
│ ┌──┬──┬──┬──┬──┬──┐                   │
│ │  │  │  │  │  │  │ ← Empty slots      │
│ └──┴──┴──┴──┴──┴──┘                   │
│                                        │
│ Inventory:                             │
│ [💚 Health Potion] ← Drag this         │
└────────────────────────────────────────┘
         ↓ (Player drags)
┌────────────────────────────────────────┐
│ 🏪 Shop Display                        │
│ ┌──┬──┬──┬──┬──┬──┐                   │
│ │💚│  │  │  │  │  │                   │
│ │5g│  │  │  │  │  │                   │
│ └──┴──┴──┴──┴──┴──┘                   │
│ ✅ Item displayed!                     │
└────────────────────────────────────────┘
         
Step 6: First Sale
┌────────────────────────────────────────┐
│ 🚶 Customer Approaching...             │
│ [Customer sprite walks to shop]        │
└────────────────────────────────────────┘
         ↓ (Customer arrives)
┌────────────────────────────────────────┐
│ 🤔 Customer browsing...                │
│ 💭 "I need a health potion!"           │
│                                        │
│ [Thinking animation]                   │
└────────────────────────────────────────┘
         ↓ (Decision made)
┌────────────────────────────────────────┐
│ 💰 Sale Complete!                      │
│ Simple Health Potion → Customer        │
│ 5 Gold → Your Treasury                 │
│                                        │
│ ┌────────────────────────────────────┐ │
│ │ 🎉 First Sale! +5 Gold             │ │
│ └────────────────────────────────────┘ │
└────────────────────────────────────────┘
         
### Step 7: Tutorial Complete - Show Goals

```
🎓 Tutorial Complete!
┌────────────────────────────────────┐
│ You've learned the basics!         │
│                                    │
│ 🎯 NEXT GOAL:                      │
│ Unlock Adventurer Management       │
│                                    │
│ Progress:                          │
│ ✅ Gather 3 material types (3/3)  │
│ ⏳ Craft 5 items (1/5)             │
│ ⏳ Make 3 sales (1/3)              │
│ ⏳ Earn 100 gold (5/100)           │
│                                    │
│ [Continue]                         │
└────────────────────────────────────┘
```

### Free Play - Phase 1

**Player now has full control of all systems:**
- Manual gathering (unlimited)
- Crafting (3 starter recipes + more unlock later)
- Shop management (6 display slots)
- Customer AI (automatic visits)

**Progression Tracker visible:**
- 🎯 Ready for Adventure
- ✅ Gather 3 material types (3/3)
- ⏳ Craft 5 items (1/5)
- ⏳ Make 3 sales (1/3)
- ⏳ Earn 100 gold (5/100)

### Phase 2 Unlocked

```
🎊 PHASE 2 UNLOCKED! 🎊

✨ CONGRATULATIONS! ✨

You've unlocked ADVENTURER MANAGEMENT!

Hire adventurers to explore dangerous dungeons
and collect rare materials!

New features:
• Hire Adventurers
• Send on Expeditions
• Collect Dungeon Loot
• Unlock Advanced Recipes

[Visit Adventurer Tab]
```

### Adventurer Tutorial (Phase 2 - Optional)

1. Hire first adventurer (50 gold)
2. Send to Goblin Cave
3. Monitor expedition progress
4. Collect loot on return
5. Unlock new recipes with rare materials

*(Can skip if player prefers to explore on their own)*

---

## UI State Diagram

```mermaid
stateDiagram-v2
    [*] --> TutorialActive
    
    TutorialActive --> TutorialComplete: Complete All 7 Steps
    TutorialComplete --> FreePlayPhase1: Player Clicks Continue
    FreePlayPhase1 --> Phase2Unlocked: Milestones Complete
    Phase2Unlocked --> [*]
    
    state TutorialActive {
        [*] --> HighlightedElement
        HighlightedElement --> LockedElements
        LockedElements --> TutorialOverlay
        
        note right of HighlightedElement
            Current step target
            (button, panel, etc.)
        end note
        
        note right of LockedElements
            - All tabs except current focus
            - Settings
            - Skip tutorial button
            - Advanced features
        end note
        
        note right of TutorialOverlay
            - Step title
            - Instructions text
            - Character portrait
            - Progress indicator (Step N/7)
            - Continue button
        end note
    }
    
    state FreePlayPhase1 {
        [*] --> UnlockedElements
        UnlockedElements --> LockedPhase2
        LockedPhase2 --> PersistentUI
        
        note right of UnlockedElements
            - Gather Materials button
            - Inventory tab
            - Recipe Book tab
            - Shop tab
            - Crafting panel
            - Settings
        end note
        
        note right of LockedPhase2
            Adventurers tab
            (grayed out with lock icon)
        end note
        
        note right of PersistentUI
            - Progression Tracker (top-right)
            - Gold Counter (top-left)
            - Toast Notifications (bottom-right)
        end note
    }
    
    state Phase2Unlocked {
        [*] --> AllFeatures
        AllFeatures --> OptionalTutorial
        
        note right of AllFeatures
            Everything from Phase 1 +
            Adventurers tab ✨
            (newly unlocked, pulsing)
        end note
    }
```

---

## User Interaction Flow

```mermaid
sequenceDiagram
    participant Player
    participant UI
    participant Tutorial
    participant Systems
    
    Player->>UI: Game Launches
    UI->>Tutorial: Check First Launch?
    alt First Launch
        Tutorial->>UI: Start Tutorial
        UI->>Player: Show Welcome Dialog
    else Not First Launch
        Tutorial->>UI: Load Main Game
        UI->>Player: Show Free Play
    end
    
    Note over Player,Systems: Tutorial Step 1: Welcome
    Player->>UI: Click Gather Button
    UI->>Systems: Start Gathering
    Systems-->>UI: Show Progress Bar
    Systems-->>Player: Play Animation
    
    Note over Player,Systems: Gathering Complete
    Systems->>UI: Materials Gathered
    UI->>Player: Toast: "Found: Wood x2"
    Tutorial->>Tutorial: Track Progress (1/3)
    
    Note over Player,Systems: Tutorial Step 2: Inventory
    Player->>UI: Open Inventory
    UI->>Player: Display Materials
    UI->>Player: Highlight Recipe Book
    
    Note over Player,Systems: Tutorial Step 3: Crafting
    Player->>UI: Select Recipe
    UI->>Player: Show Requirements
    Player->>UI: Click Craft
    UI->>Systems: Start Crafting
    Systems-->>Player: Show Progress Bar
    
    Note over Player,Systems: Crafting Complete
    Systems->>UI: Item Crafted
    UI->>Player: Toast: "Crafted: Health Potion"
    Tutorial->>Tutorial: Track Milestone (1/5)
    
    Note over Player,Systems: Tutorial Step 4: Shop
    Player->>UI: Open Shop
    UI->>Player: Show Empty Display
    Player->>UI: Drag Item to Slot
    UI->>Player: Item Displayed (5g)
    
    Note over Player,Systems: Tutorial Step 5: First Sale
    Tutorial->>Systems: Spawn Customer
    Systems->>UI: Customer Arrives
    UI->>Player: Walk Animation
    Systems->>UI: Customer Purchases
    UI->>Player: +5 Gold Animation
    Tutorial->>Tutorial: Track Milestones
    
    Note over Player,Systems: Tutorial Complete
    Tutorial->>UI: Show Progression Goals
    UI->>Player: Display Milestone Tracker
    Player->>UI: Continue to Free Play
    
    Note over Player,Systems: Free Play Loop
    loop Until Milestones Complete
        Player->>Systems: Various Actions
        Systems->>Tutorial: Track Progress
        Tutorial->>UI: Update Tracker
        UI->>Player: Show Progress
    end
    
    Note over Player,Systems: Phase 2 Unlock
    Tutorial->>UI: All Milestones Met
    UI->>Player: Celebration Overlay
    UI->>Player: Unlock Adventurer Tab
```

---

## Progression Tracker States

```mermaid
gantt
    title Progression to Phase 2 Unlock
    dateFormat X
    axisFormat %s

    section Materials
    Gather 3 Types :done, m1, 0, 3
    
    section Crafting
    Craft 5 Items :active, c1, 0, 1
    Remaining Items :c2, 1, 5
    
    section Sales
    Make 3 Sales :active, s1, 0, 1
    Remaining Sales :s2, 1, 3
    
    section Gold
    Earn 100 Gold :active, g1, 0, 5
    Remaining Gold :g2, 5, 100
```

### Progression States (Text)

**Step 1: Tutorial Complete**
```
🎯 NEXT: Ready for Adventure
├─ ✅ Gather 3 types      (3/3) 100%
├─ 🔲 Craft 5 items       (1/5)  20%
├─ 🔲 Make 3 sales        (1/3)  33%
└─ 🔲 Earn 100 gold       (5/100) 5%
```

**Step 2: Midway Progress**
```
🎯 NEXT: Ready for Adventure
├─ ✅ Gather 3 types      (3/3) 100%
├─ ✅ Craft 5 items       (5/5) 100%
├─ 🟨 Make 3 sales        (2/3)  67%
└─ 🔲 Earn 100 gold      (47/100) 47%
```

**Step 3: All Complete!**
```
✅ Ready for Adventure - COMPLETE!
├─ ✅ Gather 3 types     (3/3) 100%
├─ ✅ Craft 5 items      (5/5) 100%
├─ ✅ Make 3 sales       (3/3) 100%
└─ ✅ Earn 100 gold    (100/100) 100%

🎊 PHASE 2 UNLOCKING... 🎊
```

---

## Event Flow Diagram

```mermaid
graph TB
    subgraph TutorialSystem["Tutorial System Events"]
        TM[TutorialManager]
        TM -->|TutorialStarted| TS1[UI: Show overlay]
        TM -->|TutorialStarted| TS2[GameManager: Pause background]
        TM -->|TutorialStepChanged| TC1[UI: Update instructions]
        TM -->|TutorialStepChanged| TC2[UI: Highlight elements]
        TM -->|TutorialStepCompleted| TSC1[UI: Success animation]
        TM -->|TutorialStepCompleted| TSC2[ProgressionManager: Track]
        TM -->|TutorialCompleted| TCO1[UI: Hide overlay]
        TM -->|TutorialCompleted| TCO2[GameManager: Resume systems]
        TM -->|TutorialCompleted| TCO3[SaveManager: Mark complete]
    end
    
    subgraph ProgressionSystem["Progression System Events"]
        PM[ProgressionManager]
        PM -->|ProgressUpdated| PU1[UI: Update tracker]
        PM -->|ProgressUpdated| PU2[SaveManager: Auto-save]
        PM -->|MilestoneCompleted| MC1[UI: Celebration toast]
        PM -->|MilestoneCompleted| MC2[AudioManager: Success sound]
        PM -->|PhaseAdvanced| PA1[UI: Unlock overlay]
        PM -->|PhaseAdvanced| PA2[GameManager: Unlock features]
        PM -->|PhaseAdvanced| PA3[TutorialManager: Start Phase 2]
    end
    
    subgraph GameSystems["Integration Events"]
        GS[GatheringSystem]
        CS[CraftingSystem]
        SS[ShopSystem]
        
        GS -->|MaterialsGathered| GE1[TutorialManager: RecordGather]
        GS -->|MaterialsGathered| GE2[ProgressionManager: RecordMaterials]
        GS -->|MaterialsGathered| GE3[UI: Toast notification]
        
        CS -->|CraftingCompleted| CE1[TutorialManager: RecordCraft]
        CS -->|CraftingCompleted| CE2[ProgressionManager: RecordItem]
        CS -->|CraftingCompleted| CE3[UI: Completion toast]
        
        SS -->|ItemStocked| SE1[TutorialManager: RecordStock]
        SS -->|ItemStocked| SE2[UI: Update display]
        SS -->|SaleCompleted| SE3[TutorialManager: RecordSale]
        SS -->|SaleCompleted| SE4[ProgressionManager: RecordSale]
        SS -->|SaleCompleted| SE5[UI: Sale animation]
    end
    
    style TM fill:#9b59b6,stroke:#2c3e50,color:#fff
    style PM fill:#27ae60,stroke:#2c3e50,color:#fff
    style GS fill:#3498db,stroke:#2c3e50,color:#fff
    style CS fill:#3498db,stroke:#2c3e50,color:#fff
    style SS fill:#3498db,stroke:#2c3e50,color:#fff
```

---

## Visual Style Guide

### Tutorial Overlay Colors

```
┌─────────────────────────────────────┐
│ Tutorial Overlay                    │ #2C3E50 (Dark Blue-Gray)
│ ┌─────────────────────────────────┐ │
│ │ Highlighted Element             │ │ #F39C12 (Orange - 80% opacity)
│ └─────────────────────────────────┘ │
│                                     │
│ [Continue Button]                   │ #27AE60 (Green)
└─────────────────────────────────────┘

Dimmed Background: #000000 (50% opacity)
Step Indicator: #3498DB (Light Blue)
Success Checkmark: #2ECC71 (Bright Green)
```

### Progression Tracker Colors

```
Tracker Background: #34495E (Dark Slate)
Complete: #2ECC71 ✅ (Green)
In Progress: #F39C12 🟨 (Orange)
Not Started: #7F8C8D 🔲 (Gray)
Progress Bar Fill: #3498DB (Blue)
```

---

## Change Log

### Version 1.2 (October 15, 2025)
- Converted ASCII diagrams to Mermaid diagrams
- Added sequence diagram for user interaction flow
- Added state diagram for UI states
- Added event flow diagram with subgraphs
- Added Gantt chart for progression tracking
- Improved visual hierarchy and readability

### Version 1.1 (October 15, 2025)
- Removed time-based constraints
- Focus on quality over duration
- Time-independent implementation approach

### Version 1.0 (October 15, 2025)
- Initial creation with ASCII art diagrams

---

**Document Version**: 1.2  
**Last Updated**: October 15, 2025  
**Author**: Development Team  
**Purpose**: Visual reference for tutorial implementation  
**Note**: Time-independent design - focus on player understanding and smooth flow

> 💡 **Tip**: These Mermaid diagrams can be rendered in most modern Markdown viewers including GitHub, VS Code with Markdown Preview Enhanced, and documentation sites like Docusaurus.
