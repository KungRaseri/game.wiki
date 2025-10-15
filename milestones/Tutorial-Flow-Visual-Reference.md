# Tutorial Flow - Visual Reference

## Tutorial Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         🎮 GAME START                                    │
│                              ↓                                           │
│                    ┌─────────────────────┐                              │
│                    │  First Launch?      │                              │
│                    └─────────────────────┘                              │
│                       ↙Yes          No↘                                 │
│              ┌──────────┐              ┌──────────────┐                 │
│              │ Tutorial │              │ Main Game    │                 │
│              │ Begins   │              │ (Free Play)  │                 │
│              └──────────┘              └──────────────┘                 │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                      📚 TUTORIAL SEQUENCE                                │
└─────────────────────────────────────────────────────────────────────────┘

Step 1: Welcome & Introduction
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
         
Step 7: Tutorial Complete - Show Goals
┌────────────────────────────────────────┐
│ 🎓 Tutorial Complete!                  │
│ ┌────────────────────────────────────┐ │
│ │ You've learned the basics!         │ │
│ │                                    │ │
│ │ 🎯 NEXT GOAL:                      │ │
│ │ Unlock Adventurer Management       │ │
│ │                                    │ │
│ │ Progress:                          │ │
│ │ ✅ Gather 3 material types (3/3)  │ │
│ │ ⏳ Craft 5 items (1/5)             │ │
│ │ ⏳ Make 3 sales (1/3)              │ │
│ │ ⏳ Earn 100 gold (5/100)           │ │
│ │                                    │ │
│ │ [Continue]                         │ │
│ └────────────────────────────────────┘ │
└────────────────────────────────────────┘
         ↓ (Player clicks Continue)
         
┌─────────────────────────────────────────────────────────────────────────┐
│                    🎮 FREE PLAY - PHASE 1                                │
│                                                                          │
│  Player now has full control of all systems:                            │
│  • Manual gathering (unlimited)                                         │
│  • Crafting (3 starter recipes + more unlock later)                    │
│  • Shop management (6 display slots)                                    │
│  • Customer AI (automatic visits)                                       │
│                                                                          │
│  Progression Tracker visible:                                           │
│  ┌────────────────────────────────────────┐                            │
│  │ 🎯 Ready for Adventure                 │                            │
│  │ ✅ Gather 3 material types (3/3)       │                            │
│  │ ⏳ Craft 5 items (1/5)                 │                            │
│  │ ⏳ Make 3 sales (1/3)                  │                            │
│  │ ⏳ Earn 100 gold (5/100)               │                            │
│  └────────────────────────────────────────┘                            │
└─────────────────────────────────────────────────────────────────────────┘
         ↓ (Player continues playing)
         ↓ (All requirements met)
         
┌─────────────────────────────────────────────────────────────────────────┐
│                  🎊 PHASE 2 UNLOCKED! 🎊                                 │
│                                                                          │
│ ┌───────────────────────────────────────────────────────────────────┐   │
│ │ ✨ CONGRATULATIONS! ✨                                            │   │
│ │                                                                   │   │
│ │ You've unlocked ADVENTURER MANAGEMENT!                           │   │
│ │                                                                   │   │
│ │ Hire adventurers to explore dangerous dungeons                   │   │
│ │ and collect rare materials!                                      │   │
│ │                                                                   │   │
│ │ New features:                                                    │   │
│ │ • Hire Adventurers                                               │   │
│ │ • Send on Expeditions                                            │   │
│ │ • Collect Dungeon Loot                                           │   │
│ │ • Unlock Advanced Recipes                                        │   │
│ │                                                                   │   │
│ │ [Visit Adventurer Tab]                                           │   │
│ └───────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
         ↓ (Player clicks)
         
┌─────────────────────────────────────────────────────────────────────────┐
│               🗡️ ADVENTURER TUTORIAL (PHASE 2)                          │
│                                                                          │
│  Optional tutorial for adventure system:                                │
│  1. Hire first adventurer (50 gold)                                     │
│  2. Send to Goblin Cave                                                 │
│  3. Monitor expedition progress                                         │
│  4. Collect loot on return                                              │
│  5. Unlock new recipes with rare materials                              │
│                                                                          │
│  (Can skip if player prefers to explore on their own)                   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## UI State Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        UI ELEMENT STATES                                 │
└─────────────────────────────────────────────────────────────────────────┘

Tutorial Active: Step N
├─ Active Elements (Highlighted, Interactable)
│  └─ Current step target (button, panel, etc.)
│
├─ Locked Elements (Dimmed, Non-interactable)
│  ├─ All tabs except current focus
│  ├─ Settings
│  ├─ Skip tutorial button (first playthrough only)
│  └─ Advanced features
│
└─ Tutorial Overlay (Modal)
   ├─ Step title
   ├─ Instructions text
   ├─ Character portrait (optional)
   ├─ Progress indicator (Step N/7)
   └─ "Continue" button (appears when step complete)

Tutorial Complete: Free Play (Phase 1)
├─ All UI Elements (Unlocked)
│  ├─ Gather Materials button
│  ├─ Inventory tab
│  ├─ Recipe Book tab
│  ├─ Shop tab
│  ├─ Crafting panel
│  └─ Settings
│
├─ Locked Elements (Until Phase 2)
│  └─ Adventurers tab (grayed out with lock icon)
│
└─ Persistent UI
   ├─ Progression Tracker (top-right)
   ├─ Gold Counter (top-left)
   └─ Toast Notifications (bottom-right)

Phase 2 Unlocked: Free Play (Phase 2)
├─ All UI Elements (Unlocked)
│  ├─ Everything from Phase 1
│  └─ Adventurers tab ✨ (newly unlocked, pulsing)
│
└─ Optional Adventure Tutorial Overlay
   └─ Same structure as Phase 1 tutorial
```

---

## User Interaction Flow

```
Player Actions                      System Response
─────────────────                   ───────────────

[Game Launches]
      │
      ├─ Check: First Launch?
      │         │
      │         ├─ Yes → Start Tutorial
      │         │
      │         └─ No  → Load Main Game
      │
      ↓
[Tutorial Begins]
      │
      ├─ Show Welcome Dialog ─────→ Display overlay
      │                             Highlight [Gather]
      ↓
[Click Gather Button]
      │
      ├─ Start Gather (3s) ───────→ Show progress bar
      │                             Play gathering animation
      ↓
[Gather Completes]
      │
      ├─ Receive Materials ───────→ Toast: "Found: Wood x2"
      │                             Add to inventory
      │                             Track progress (1/3)
      ↓
[Repeat 2x More]
      │
      ├─ 3rd Gather Complete ─────→ Tutorial Step 2 Complete
      │                             Show next instructions
      ↓
[Open Inventory]
      │
      ├─ View Materials ──────────→ Display inventory list
      │                             Highlight Recipe Book
      ↓
[Open Recipe Book]
      │
      ├─ View Recipes ────────────→ Show 3 starter recipes
      │                             Highlight Health Potion
      ↓
[Select Recipe]
      │
      ├─ View Requirements ───────→ Check vs inventory
      │                             Highlight [Craft] button
      ↓
[Click Craft]
      │
      ├─ Start Crafting (10s) ────→ Progress bar
      │                             Can still gather
      ↓
[Crafting Completes]
      │
      ├─ Item Crafted ────────────→ Toast: "Crafted: Health Potion"
      │                             Add to inventory
      │                             Track milestone (1/5)
      ↓
[Open Shop]
      │
      ├─ View Empty Display ──────→ Show 6 empty slots
      │                             Highlight inventory item
      ↓
[Drag Item to Slot]
      │
      ├─ Item Placed ─────────────→ Item visible on display
      │                             Set price (5g)
      ↓
[Tutorial Spawns Customer]
      │
      ├─ Customer Arrives ────────→ Walk animation
      │                             Browse display
      │                             Think animation (2s)
      ↓
[Customer Buys Item]
      │
      ├─ Sale Complete ───────────→ Item removed from display
      │                             +5 gold animation
      │                             Track milestone (1/3, 5/100)
      │                             Celebration toast
      ↓
[Show Progression Goals]
      │
      ├─ Tutorial Complete ───────→ Show milestone requirements
      │                             Unlock free play
      │                             Show progression tracker
      ↓
[Continue Free Play]
      │
      ├─ Player Actions... ───────→ System responses...
      │                             Track all progress
      │                             Update progression UI
      ↓
[All Milestones Met]
      │
      ├─ Phase 2 Unlock ──────────→ Celebration overlay
      │                             Unlock Adventurer tab
      │                             Optional: Adventure tutorial
      ↓
[New Features Available]
```

---

## Progression Tracker States

```
Step 1: Tutorial Complete
┌────────────────────────────────────┐
│ 🎯 NEXT: Ready for Adventure       │
├────────────────────────────────────┤
│ ✅ Gather 3 types      (3/3) 100%  │
│ 🔲 Craft 5 items       (1/5)  20%  │
│ 🔲 Make 3 sales        (1/3)  33%  │
│ 🔲 Earn 100 gold       (5/100) 5%  │
└────────────────────────────────────┘

Step 2: Midway Progress
┌────────────────────────────────────┐
│ 🎯 NEXT: Ready for Adventure       │
├────────────────────────────────────┤
│ ✅ Gather 3 types      (3/3) 100%  │
│ ✅ Craft 5 items       (5/5) 100%  │
│ 🟨 Make 3 sales        (2/3)  67%  │
│ 🔲 Earn 100 gold      (47/100) 47% │
└────────────────────────────────────┘

Step 3: All Complete!
┌────────────────────────────────────┐
│ ✅ Ready for Adventure - COMPLETE! │
├────────────────────────────────────┤
│ ✅ Gather 3 types     (3/3) 100%   │
│ ✅ Craft 5 items      (5/5) 100%   │
│ ✅ Make 3 sales       (3/3) 100%   │
│ ✅ Earn 100 gold    (100/100) 100% │
│                                    │
│ 🎊 PHASE 2 UNLOCKING... 🎊         │
└────────────────────────────────────┘
```

---

## Event Flow Diagram

```
Tutorial System Events
━━━━━━━━━━━━━━━━━━━━━━

TutorialManager
    │
    ├─→ TutorialStarted ─────────────→ UI: Show overlay
    │                                   GameManager: Pause background systems
    │
    ├─→ TutorialStepChanged ─────────→ UI: Update instructions
    │                                   UI: Highlight elements
    │
    ├─→ TutorialStepCompleted ───────→ UI: Show success animation
    │                                   ProgressionManager: Track milestone
    │
    └─→ TutorialCompleted ───────────→ UI: Hide overlay
                                        GameManager: Resume all systems
                                        SaveManager: Mark tutorial complete

Progression System Events
━━━━━━━━━━━━━━━━━━━━━━━━━

ProgressionManager
    │
    ├─→ ProgressUpdated ─────────────→ UI: Update tracker display
    │                                   SaveManager: Auto-save progress
    │
    ├─→ MilestoneCompleted ──────────→ UI: Show celebration toast
    │                                   AudioManager: Play success sound
    │
    └─→ PhaseAdvanced ───────────────→ UI: Show unlock overlay
                                        GameManager: Unlock new features
                                        TutorialManager: Start Phase 2 tutorial (optional)

Integration Events
━━━━━━━━━━━━━━━━━━

GatheringSystem
    │
    └─→ MaterialsGathered ───────────→ TutorialManager: RecordGatherAction()
                                        ProgressionManager: RecordMaterialsGathered()
                                        UI: Show toast notification

CraftingSystem
    │
    └─→ CraftingCompleted ───────────→ TutorialManager: RecordCraftAction()
                                        ProgressionManager: RecordItemCrafted()
                                        UI: Show completion toast

ShopSystem
    │
    ├─→ ItemStocked ─────────────────→ TutorialManager: RecordStockAction()
    │                                   UI: Update display
    │
    └─→ SaleCompleted ───────────────→ TutorialManager: RecordSaleAction()
                                        ProgressionManager: RecordSale(gold)
                                        UI: Show sale animation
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

**Document Version**: 1.1  
**Last Updated**: October 15, 2025  
**Author**: Development Team  
**Purpose**: Visual reference for tutorial implementation  
**Note**: Time-independent design - focus on player understanding and smooth flow
