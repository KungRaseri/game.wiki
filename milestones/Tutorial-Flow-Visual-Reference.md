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

**Player Experience:**

```mermaid
flowchart TD
    Welcome["<b>👋 Welcome Dialog</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>Welcome to your shop!<br/><br/>Click 'Gather Materials' to begin<br/>━━━━━━━━━━━━━━━━━━━━"]
    GatherBtn[["<b>🌲 Gather Materials</b><br/>(Highlighted & Pulsing)"]]
    OtherUI["Other UI Elements<br/>(Dimmed)"]
    
    Welcome --> GatherBtn
    Welcome -.dimmed.-> OtherUI
    
    style Welcome fill:#3498db,stroke:#2c3e50,color:#fff,stroke-width:3px
    style GatherBtn fill:#2ecc71,stroke:#27ae60,color:#fff,stroke-width:4px
    style OtherUI fill:#95a5a6,stroke:#7f8c8d,color:#fff,stroke-dasharray: 5 5
```

**Flow:**
- System displays welcome overlay with greeting
- Gather Materials button is highlighted with animation
- All other UI elements are dimmed (low opacity)
- Player clicks highlighted button to proceed to Step 2

---

### Step 2: Manual Gathering

**Player Experience:**

```mermaid
flowchart TD
    Click["Player clicks<br/><b>Gather Materials</b>"]
    Progress["<b>🌲 Gathering in Progress</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>Progress Bar:<br/>[█████████░░░░░░] 60%<br/>Gathering..."]
    Complete["<b>✅ Gathering Complete!</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>You found: Wood x2<br/><br/>Toast Notification"]
    Counter["<b>📊 Tutorial Progress</b><br/>Gather 2 more times<br/>Progress: 1/3"]
    Repeat{{"Repeat<br/>2 more times"}}
    Done["<b>✅ Goal Complete</b><br/>Total: 3 gathers<br/>(Progress: 3/3)"]
    
    Click --> Progress
    Progress --> Complete
    Complete --> Counter
    Counter --> Repeat
    Repeat --> Progress
    Repeat --> Done
    
    style Click fill:#3498db,stroke:#2c3e50,color:#fff
    style Progress fill:#f39c12,stroke:#e67e22,color:#fff,stroke-width:3px
    style Complete fill:#2ecc71,stroke:#27ae60,color:#fff
    style Counter fill:#9b59b6,stroke:#8e44ad,color:#fff
    style Repeat fill:#34495e,stroke:#2c3e50,color:#fff
    style Done fill:#27ae60,stroke:#229954,color:#fff,stroke-width:4px
```

**Flow:**
- Player clicks Gather Materials button
- Animated progress bar shows gathering in progress (2-3 seconds)
- Toast notification appears with materials found
- Tutorial requires 3 successful gathers total
- Progress counter updates after each gather (1/3 → 2/3 → 3/3)
- Player can continue gathering to stockpile materials

---

### Step 3: View Inventory & Recipe Book

**Player Experience:**

```mermaid
flowchart TD
    Prompt1["<b>💬 Tutorial Prompt</b><br/>Open your Inventory"]
    InvTab[["<b>📦 Inventory Tab</b><br/>(Highlighted)"]]
    InvPanel["<b>📦 Inventory Panel</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>🪵 Wood x2<br/>🪨 Stone x1<br/>🌿 Simple Herbs x1<br/>━━━━━━━━━━━━━━━━━━━━"]
    Prompt2["<b>💬 Tutorial Prompt</b><br/>Now open Recipe Book"]
    RecipeTab[["<b>📖 Recipe Book Tab</b><br/>(Highlighted)"]]
    RecipePanel["<b>📖 Recipe Book Panel</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>✅ Simple Health Potion ⭐<br/>✅ Wooden Training Sword<br/>✅ Stone Amulet<br/>━━━━━━━━━━━━━━━━━━━━"]
    Select["<b>👆 Player Selects</b><br/>Simple Health Potion"]
    
    Prompt1 --> InvTab
    InvTab --> InvPanel
    InvPanel --> Prompt2
    Prompt2 --> RecipeTab
    RecipeTab --> RecipePanel
    RecipePanel --> Select
    
    style Prompt1 fill:#3498db,stroke:#2c3e50,color:#fff
    style InvTab fill:#2ecc71,stroke:#27ae60,color:#fff,stroke-width:4px
    style InvPanel fill:#ecf0f1,stroke:#95a5a6,color:#2c3e50,stroke-width:2px
    style Prompt2 fill:#3498db,stroke:#2c3e50,color:#fff
    style RecipeTab fill:#2ecc71,stroke:#27ae60,color:#fff,stroke-width:4px
    style RecipePanel fill:#ecf0f1,stroke:#95a5a6,color:#2c3e50,stroke-width:2px
    style Select fill:#e74c3c,stroke:#c0392b,color:#fff,stroke-width:3px
```

**Flow:**
- Tutorial highlights Inventory tab with pulsing animation
- Player clicks tab to open inventory panel
- Inventory displays all gathered materials with icons and quantities
- Tutorial prompt appears: "Now open Recipe Book"
- Recipe Book tab becomes highlighted
- Player opens recipe book panel
- Three starter recipes shown (all unlocked by default)
- Tutorial guides player to select Simple Health Potion recipe

---

### Step 4: Craft First Item

**Player Experience:**

```mermaid
flowchart TD
    RecipeDetails["<b>🛠️ Recipe: Simple Health Potion</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>Requirements:<br/>• 🌿 Simple Herbs x1 ✅<br/>• 💧 Water x1 ✅<br/>━━━━━━━━━━━━━━━━━━━━"]
    CraftBtn[["<b>🔨 Craft Button</b><br/>(Highlighted)"]]
    Crafting["<b>⏱️ Crafting in Progress</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>Simple Health Potion<br/>[██████████░░░░░░] 65%<br/>━━━━━━━━━━━━━━━━━━━━"]
    Hint["<b>💡 Tutorial Hint</b><br/>Gather more materials<br/>while waiting!"]
    Multitask["<b>🌲 Gather Materials</b><br/>(Still available)"]
    Complete["<b>✅ Crafting Complete!</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>Simple Health Potion x1<br/>→ Added to Inventory<br/>━━━━━━━━━━━━━━━━━━━━"]
    Progress["<b>📊 Milestone Updated</b><br/>Craft 5 items: 1/5 ✅"]
    
    RecipeDetails --> CraftBtn
    CraftBtn --> Crafting
    Crafting --> Hint
    Hint -.player can.-> Multitask
    Crafting --> Complete
    Complete --> Progress
    
    style RecipeDetails fill:#ecf0f1,stroke:#95a5a6,color:#2c3e50,stroke-width:2px
    style CraftBtn fill:#2ecc71,stroke:#27ae60,color:#fff,stroke-width:4px
    style Crafting fill:#f39c12,stroke:#e67e22,color:#fff,stroke-width:3px
    style Hint fill:#3498db,stroke:#2980b9,color:#fff
    style Multitask fill:#1abc9c,stroke:#16a085,color:#fff,stroke-dasharray: 5 5
    style Complete fill:#2ecc71,stroke:#27ae60,color:#fff,stroke-width:3px
    style Progress fill:#9b59b6,stroke:#8e44ad,color:#fff
```

**Flow:**
- Recipe panel displays requirements with validation checkmarks
- System confirms player has sufficient materials
- Tutorial highlights Craft button with pulsing animation
- Player clicks to queue crafting job
- Progress bar animates showing crafting in progress (5-10 seconds)
- Tutorial teaches multi-tasking: gathering while crafting
- Toast notification appears when crafting completes
- Item automatically added to inventory
- Milestone counter updates (1/5 items crafted)

---

### Step 5: Stock Your Shop

**Player Experience:**

```mermaid
flowchart TD
    Prompt["<b>💬 Tutorial Prompt</b><br/>Open Shop panel"]
    ShopTab[["<b>🏪 Shop Tab</b><br/>(Highlighted)"]]
    EmptyDisplay["<b>🏪 Shop Display</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>6 Empty Slots:<br/>[ ] [ ] [ ] [ ] [ ] [ ]<br/>━━━━━━━━━━━━━━━━━━━━"]
    InventoryItem["<b>� Inventory</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>�💚 Health Potion x1<br/>← Drag this!<br/>━━━━━━━━━━━━━━━━━━━━"]
    Drag["<b>👆 Player Drags</b><br/>Item to display slot"]
    StockedDisplay["<b>🏪 Shop Display</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>[💚<br/>5g] [ ] [ ] [ ] [ ] [ ]<br/>━━━━━━━━━━━━━━━━━━━━"]
    Success["<b>✅ Success!</b><br/>Item is now for sale<br/>Price: 5 gold (auto-calculated)"]
    
    Prompt --> ShopTab
    ShopTab --> EmptyDisplay
    EmptyDisplay --> InventoryItem
    InventoryItem --> Drag
    Drag --> StockedDisplay
    StockedDisplay --> Success
    
    style Prompt fill:#3498db,stroke:#2c3e50,color:#fff
    style ShopTab fill:#2ecc71,stroke:#27ae60,color:#fff,stroke-width:4px
    style EmptyDisplay fill:#ecf0f1,stroke:#95a5a6,color:#2c3e50,stroke-width:2px
    style InventoryItem fill:#f39c12,stroke:#e67e22,color:#fff,stroke-width:3px
    style Drag fill:#e74c3c,stroke:#c0392b,color:#fff
    style StockedDisplay fill:#ecf0f1,stroke:#95a5a6,color:#2c3e50,stroke-width:2px
    style Success fill:#2ecc71,stroke:#27ae60,color:#fff,stroke-width:3px
```

**Flow:**
- Tutorial highlights Shop tab with pulsing animation
- Player clicks to open shop management panel
- Display shows 6 empty slots in a grid layout
- Tutorial highlights the crafted Health Potion in inventory
- Player uses drag-and-drop to move item to display slot
- Item appears on display with icon and auto-calculated price (5g base value)
- Success toast confirms item is ready for sale
- Customers can now purchase this item

---

### Step 6: First Sale

**Player Experience:**

```mermaid
flowchart TD
    Spawn["<b>🎬 Tutorial Event</b><br/>Scripted customer spawns<br/>(Guaranteed purchase)"]
    Walking["<b>🚶 Customer Approaching</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>Customer walks to shop<br/>(Walking animation)<br/>━━━━━━━━━━━━━━━━━━━━"]
    Browsing["<b>🤔 Customer Browsing</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>💭 'I need a health potion!'<br/>(Thought bubble)<br/>━━━━━━━━━━━━━━━━━━━━"]
    Decision["<b>✅ Customer Decides</b><br/>Selecting Health Potion<br/>(2-3 second delay)"]
    Purchase["<b>💰 Sale Complete!</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>💚 Health Potion → Customer<br/>💰 5 Gold → Treasury<br/>━━━━━━━━━━━━━━━━━━━━"]
    Celebration["<b>🎉 First Sale Toast!</b><br/>+5 Gold earned<br/>(Celebration animation)"]
    MilestoneUpdate["<b>📊 Milestones Updated</b><br/>• Make 3 sales: 1/3 ✅<br/>• Earn 100 gold: 5/100"]
    
    Spawn --> Walking
    Walking --> Browsing
    Browsing --> Decision
    Decision --> Purchase
    Purchase --> Celebration
    Celebration --> MilestoneUpdate
    
    style Spawn fill:#9b59b6,stroke:#8e44ad,color:#fff
    style Walking fill:#3498db,stroke:#2980b9,color:#fff
    style Browsing fill:#f39c12,stroke:#e67e22,color:#fff,stroke-width:2px
    style Decision fill:#1abc9c,stroke:#16a085,color:#fff
    style Purchase fill:#e74c3c,stroke:#c0392b,color:#fff,stroke-width:3px
    style Celebration fill:#f1c40f,stroke:#f39c12,color:#2c3e50,stroke-width:4px
    style MilestoneUpdate fill:#2ecc71,stroke:#27ae60,color:#fff
```

**Flow:**
- Tutorial spawns scripted customer (guaranteed purchase for first sale)
- Customer sprite walks from edge of screen to shop entrance
- Customer browses display with thinking animation
- Thought bubble appears: "I need a health potion!"
- Customer makes decision (2-3 second evaluation)
- Purchase animation plays (coin sound + visual effect)
- Item removed from shop display
- Gold counter animates increase (+5g)
- Celebration toast with confetti effect
- Milestone progress updates: 1/3 sales, 5/100 gold

---

### Step 7: Tutorial Complete - Show Goals

**Player Experience:**

```mermaid
flowchart TD
    Complete["<b>🎓 Tutorial Complete!</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>You've learned the basics!<br/>━━━━━━━━━━━━━━━━━━━━"]
    NextGoal["<b>🎯 NEXT GOAL</b><br/>Unlock Adventurer Management"]
    Progress["<b>📊 Progress to Phase 2</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>✅ Gather 3 material types (3/3)<br/>⏳ Craft 5 items (1/5)<br/>⏳ Make 3 sales (1/3)<br/>⏳ Earn 100 gold (5/100)<br/>━━━━━━━━━━━━━━━━━━━━"]
    ContinueBtn[["<b>Continue Button</b><br/>(Click to proceed)"]]
    FreePlay["<b>🎮 Free Play Mode</b><br/>━━━━━━━━━━━━━━━━━━━━<br/>All systems active<br/>Work toward Phase 2 unlock<br/>━━━━━━━━━━━━━━━━━━━━"]
    TutorialFlag["<b>⚙️ System Update</b><br/>Tutorial marked complete<br/>(Never shows again)"]
    
    Complete --> NextGoal
    NextGoal --> Progress
    Progress --> ContinueBtn
    ContinueBtn --> FreePlay
    ContinueBtn --> TutorialFlag
    
    style Complete fill:#f1c40f,stroke:#f39c12,color:#2c3e50,stroke-width:4px
    style NextGoal fill:#e74c3c,stroke:#c0392b,color:#fff,stroke-width:3px
    style Progress fill:#ecf0f1,stroke:#95a5a6,color:#2c3e50,stroke-width:2px
    style ContinueBtn fill:#2ecc71,stroke:#27ae60,color:#fff,stroke-width:4px
    style FreePlay fill:#3498db,stroke:#2980b9,color:#fff,stroke-width:3px
    style TutorialFlag fill:#95a5a6,stroke:#7f8c8d,color:#fff
```

**Flow:**
- After first sale completes, tutorial completion overlay appears
- Displays congratulations message with celebration animation
- Shows "NEXT GOAL" card: Unlock Adventurer Management (Phase 2)
- Lists all four unlock requirements with status indicators:
  - ✅ Completed requirements (green checkmark)
  - ⏳ In-progress requirements (progress bars)
- Player clicks Continue button to dismiss overlay
- Tutorial system sets completion flag (persistent save data)
- Player enters free play mode with all Phase 1 systems active
- Progress tracker remains visible in UI for continued guidance

---

## Free Play - Phase 1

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
