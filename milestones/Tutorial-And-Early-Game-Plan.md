# Tutorial and Early Game Progression Plan

## Overview

This document outlines the **first-time player experience** for Fantasy Shop Keeper, covering:
1. **Tutorial System** - Interactive onboarding for new players
2. **Early Game Progression** - ShopKeeper Phase (Phase 1)
3. **Adventure System Introduction** - Transition to Phase 2

**Current Status**: 
- ✅ Progression system exists (Game.Progression)
- ✅ Crafting system complete
- ✅ Shop and customer AI complete  
- ✅ Adventure/combat system complete
- 🎯 **Need**: Tutorial system, gathering system, and starter content

---

## Phase 1: ShopKeeper Phase

### Game Start State

**What the player has at game start:**
- **0 gold** in treasury
- **Empty Shopkeeper Inventory** (20 slot capacity - upgradeable later)
- **Empty Shop Display** (6 display slots - upgradeable later)
- **3 starter recipes** unlocked (details below)
- **Access to manual gathering** button
- **No adventurers** (locked until Phase 2 progression)
- **No adventurer party** (unlocked in Phase 2)

**Inventory System at Game Start:**
```
┌─────────────────────────────────────────┐
│ 🎒 Shopkeeper Inventory                 │
│ Capacity: 20 slots (expandable)         │
│ Status: Empty (ready for materials)     │
├─────────────────────────────────────────┤
│ 🏪 Shop Display Inventory               │
│ Display Slots: 6 (expandable)           │
│ Status: Empty (waiting for items)       │
├─────────────────────────────────────────┤
│ ⚔️ Adventurer Party (LOCKED)            │
│ Unlock: Complete Phase 1 milestones     │
│ • Craft 5 items                         │
│ • Make 3 sales                          │
│ • Earn 100 gold                         │
└─────────────────────────────────────────┘
```

### Tutorial Flow

#### Step 1: Welcome & Introduction
**Objective**: Orient player to the game concept

**UI Elements:**
- Welcome dialog overlay (can't be dismissed)
- Character portrait (shop keeper NPC guide)
- Simple narrative text

**Script:**
```
"Welcome to your new fantasy shop! You've just inherited this 
humble establishment, and it's time to make your fortune!

But first, you'll need materials to craft items to sell. 
Let's start by gathering some basic resources from the 
surrounding area."
```

**Actions:**
- Show tutorial overlay
- Highlight "Gather Materials" button
- Wait for player to click

---

#### Step 2: Material Gathering
**Objective**: Teach manual gathering mechanic and Shopkeeper Inventory

**UI Elements:**
- Highlighted "Gather Materials" button
- Gathering progress indicator (3 seconds per gather)
- Material gained toast notifications
- Shopkeeper Inventory panel showing new materials

**Script:**
```
"Click the 'Gather Materials' button to search the surrounding 
area for crafting materials. Each gather takes a few seconds."

[After first gather completes]
"Great! You found some materials. These are now in your 
Shopkeeper Inventory - your personal storage for materials 
and crafted items.

Gather 2 more times to collect enough for your first craft."
```

**Tutorial Requirements:**
- Player must complete 3 manual gathers
- Materials gained (added to **Shopkeeper Inventory**): 
  - 2-3x Wood (Common)
  - 1-2x Stone (Common)
  - 1x Simple Herbs (Common)
- Show Shopkeeper Inventory updating in real-time

**Implementation Notes:**
```csharp
// Tutorial-specific gathering with guaranteed drops
public record TutorialGatherCommand : ICommand
{
    public int GatherAttempt { get; init; } // 1, 2, or 3
}

// Returns fixed drops for tutorial reliability
public class TutorialGatherCommandHandler : ICommandHandler<TutorialGatherCommand>
{
    private readonly IShopkeeperInventoryManager _shopkeeperInventory;
    
    public async Task HandleAsync(TutorialGatherCommand command, CancellationToken ct)
    {
        var drops = command.GatherAttempt switch
        {
            1 => new[] { new MaterialDrop("wood", Rarity.Common, 2) },
            2 => new[] { new MaterialDrop("stone", Rarity.Common, 1) },
            3 => new[] { new MaterialDrop("simple_herbs", Rarity.Common, 1) },
            _ => Array.Empty<MaterialDrop>()
        };
        
        // Add to SHOPKEEPER INVENTORY
        await _shopkeeperInventory.AddMaterialsAsync(drops);
        
        // Show toast: "Added to Shopkeeper Inventory: Wood x2"
        // Trigger next tutorial step if gather attempt == 3
    }
}
```

---

#### Step 3: Inventory & Recipe Book
**Objective**: Teach navigation between Shopkeeper Inventory and Recipe Book

**UI Elements:**
- Highlight "Shopkeeper Inventory" tab/button
- Highlight "Recipe Book" tab/button  
- Recipe details panel with requirements

**Script:**
```
"Let's see what you can craft with these materials.

First, open your Shopkeeper Inventory to see what materials 
you've gathered."

[After opening Shopkeeper Inventory]
"Perfect! You can see all your materials here. This is your 
personal storage - everything you gather or craft goes here 
first before you decide what to do with it.

Now open your Recipe Book to see available recipes. You have 
3 starter recipes unlocked."

[After opening recipe book]
"Select the 'Simple Health Potion' recipe. This is a popular 
item that sells well to adventurers passing through town."
```

**Tutorial Requirements:**
- Player opens **Shopkeeper Inventory** (to see materials with counts)
- Player opens Recipe Book
- Player selects "Simple Health Potion" recipe
- Shows material requirements vs **current Shopkeeper Inventory**
- Displays checkmarks for available materials

---

#### Step 4: Crafting Your First Item
**Objective**: Teach crafting mechanics and Shopkeeper Inventory flow

**UI Elements:**
- Crafting panel with "Craft" button highlighted
- Progress bar (10 second craft time for tutorial)
- Success notification
- Shopkeeper Inventory update on completion

**Script:**
```
"You have everything needed to craft this potion!

Click 'Craft' to begin. Crafting takes time, but you can 
continue doing other tasks while it works. The materials 
will be taken from your Shopkeeper Inventory."

[After crafting starts]
"While your item crafts, let's gather more materials. 
Successful shops always need more inventory!"

[After crafting completes]
"Excellent! Your first crafted item is ready and has been 
added to your Shopkeeper Inventory. Now let's put it on 
display in your shop."
```

**Tutorial Requirements:**
- Player clicks "Craft" button
- Materials deducted from **Shopkeeper Inventory**
- Crafting progress shown (10 seconds)
- Player encouraged to gather more materials during craft
- Crafted item added to **Shopkeeper Inventory**
- Completion toast notification: "Simple Health Potion added to Shopkeeper Inventory"

**Implementation Notes:**
```csharp
// Tutorial may speed up crafting time
public record TutorialCraftCommand : ICommand
{
    public string RecipeId { get; init; } = string.Empty;
    public bool IsTutorial { get; init; } = false; // Reduces time to 10s
}

// On completion, item goes to Shopkeeper Inventory
public class CraftingCompleteEventHandler
{
    private readonly IShopkeeperInventoryManager _shopkeeperInventory;
    
    public async Task OnCraftingComplete(CraftedItem item)
    {
        await _shopkeeperInventory.AddCraftedItemAsync(item);
        // Show toast notification
    }
}
```

---

#### Step 5: Stocking Your Shop
**Objective**: Teach Shop Display management and inventory transfer

**UI Elements:**
- Shop Display panel with 6 empty slots
- Shopkeeper Inventory panel (source)
- Drag-and-drop visual guides
- Slot highlighting and item preview

**Script:**
```
"Now let's put your potion on display where customers can buy it.

Open your Shop panel. You'll see 6 empty display slots - 
these are what customers can see and purchase from.

Drag your 'Simple Health Potion' from your Shopkeeper 
Inventory to one of the display slots."

[After item placed]
"Perfect! The item has been moved from your Shopkeeper 
Inventory to your Shop Display. Customers will now see 
this item when they visit.

Notice the price is automatically set, but you can adjust 
it later. The better items you display, the more customers 
you'll attract!"
```

**Tutorial Requirements:**
- Player opens Shop Display panel (shows 6 empty slots)
- Player has Shopkeeper Inventory visible (shows crafted potion)
- Player drags item from **Shopkeeper Inventory** → **Shop Display**
- Item transferred (removed from Shopkeeper Inventory, added to Display Slot 1)
- Item appears in Shop Display with auto-calculated price (5 gold)
- Confirmation toast: "Simple Health Potion added to Shop Display"

**Visual Representation:**
```
BEFORE:
┌─────────────────────┐    ┌─────────────────────┐
│ Shopkeeper Inventory│    │   Shop Display      │
│ • Health Potion x1  │    │ [ ] [ ] [ ] [ ] [ ] │
│ • Wood x1           │    │ [ ] (all empty)     │
└─────────────────────┘    └─────────────────────┘

AFTER (drag potion to first slot):
┌─────────────────────┐    ┌─────────────────────┐
│ Shopkeeper Inventory│    │   Shop Display      │
│ • Wood x1           │    │ [💚] [ ] [ ] [ ]    │
│ (potion moved out)  │    │ [5g]    (5 empty)   │
└─────────────────────┘    └─────────────────────┘
```

---

#### Step 6: Your First Sale
**Objective**: Complete the game loop and earn gold

**UI Elements:**
- Customer spawns and approaches shop
- Customer thought bubble (shows interest in potion)
- Purchase animation with gold exchange
- Gold counter updates

**Script:**
```
"Great! A customer is approaching your shop now.

[Customer appears and browses]

Customers will automatically browse your displayed items. 
If they like what they see and can afford it, they'll 
make a purchase."

[After sale]
"Congratulations! You just made your first sale and earned 
5 gold! This is the core loop of your shop - gather materials, 
craft items, stock your shop, and earn gold."
```

**Tutorial Requirements:**
- Tutorial spawns scripted customer (100% purchase rate)
- Customer buys the potion for 5 gold
- Gold counter animates from 0 → 5
- Celebration toast notification

---

#### Step 7: Tutorial Complete - The Path Forward
**Objective**: Explain progression goals and unlock systems

**Script:**
```
"You've learned the basics! Here's what you need to know:

PROGRESSION GOAL:
To unlock adventurer hiring, you must:
• Earn 100 gold
• Craft 5 items
• Make 3 successful sales
• Gather 3 different material types

Continue gathering, crafting, and selling to reach these 
milestones. Once unlocked, you can hire adventurers to 
gather rare materials from dangerous dungeons!

Good luck, shopkeeper!"
```

**UI Elements:**
- Progression tracker panel appears (persistent)
- Shows current progress: 0/100 gold, 1/5 crafted, 1/3 sales, 3/3 material types
- "Next Milestone" indicator

**Tutorial Requirements:**
- Tutorial completion recorded (don't show again)
- Progression UI becomes visible
- Player has full control

---

## Starter Content Design

### Starter Recipes (Phase 1)

Players begin with **3 unlocked recipes** that teach core mechanics:

#### Recipe 1: Simple Health Potion
```json
{
  "recipeId": "recipe_simple_health_potion",
  "displayName": "Simple Health Potion",
  "description": "A basic restorative potion popular with adventurers",
  "category": "Consumables",
  "requirements": [
    { "materialId": "simple_herbs", "quantity": 1 },
    { "materialId": "water", "quantity": 1 }
  ],
  "craftTime": 30,
  "baseValue": 5,
  "unlocked": true
}
```
**Why this recipe?**
- Simple (2 materials, easy to gather)
- Quick craft time for fast feedback
- Always in demand (adventurers buy healing items)
- Teaches basic crafting

---

#### Recipe 2: Wooden Training Sword
```json
{
  "recipeId": "recipe_wooden_training_sword",
  "displayName": "Wooden Training Sword",
  "description": "A practice weapon for novice fighters",
  "category": "Weapons",
  "requirements": [
    { "materialId": "wood", "quantity": 3 },
    { "materialId": "leather", "quantity": 1 }
  ],
  "craftTime": 60,
  "baseValue": 12,
  "unlocked": true
}
```
**Why this recipe?**
- Introduces equipment crafting
- Longer craft time (teaches queue management)
- Higher value item (rewards patience)
- Different customer type (fighters vs healers)

---

#### Recipe 3: Stone Amulet
```json
{
  "recipeId": "recipe_stone_amulet",
  "displayName": "Stone Amulet",
  "description": "A simple charm believed to bring good luck",
  "category": "Accessories",
  "requirements": [
    { "materialId": "stone", "quantity": 2 },
    { "materialId": "simple_herbs", "quantity": 1 }
  ],
  "craftTime": 45,
  "baseValue": 8,
  "unlocked": true
}
```
**Why this recipe?**
- Medium complexity
- Teaches material sharing (uses herbs like recipe 1)
- Moderate value
- Appeals to casual shoppers

---

### Gatherable Materials (Phase 1)

**Manual gathering locations:**
- "Surrounding Area" (default, always available)

**Gatherable materials from manual gathering:**

```json
{
  "locationId": "surrounding_area",
  "displayName": "Surrounding Area",
  "description": "The forest and fields around your shop",
  "gatherTime": 3,
  "possibleDrops": [
    {
      "materialId": "wood",
      "displayName": "Wood",
      "rarity": "Common",
      "dropChance": 0.8,
      "quantityRange": [1, 3]
    },
    {
      "materialId": "stone",
      "displayName": "Stone",
      "rarity": "Common",
      "dropChance": 0.6,
      "quantityRange": [1, 2]
    },
    {
      "materialId": "simple_herbs",
      "displayName": "Simple Herbs",
      "rarity": "Common",
      "dropChance": 0.5,
      "quantityRange": [1, 2]
    },
    {
      "materialId": "water",
      "displayName": "Fresh Water",
      "rarity": "Common",
      "dropChance": 0.7,
      "quantityRange": [1, 1]
    },
    {
      "materialId": "leather_scraps",
      "displayName": "Leather Scraps",
      "rarity": "Common",
      "dropChance": 0.3,
      "quantityRange": [1, 1]
    }
  ]
}
```

**Gathering balance:**
- Each gather takes 3 seconds
- ~70% chance to get something useful
- Average yield: 1-2 materials per gather
- Encourages repeated gathering for recipe requirements

---

## Progression Milestone: "Ready for Adventure"

**Current Implementation** (from Game.Progression):
```csharp
new ProgressionMilestone(
    milestoneId: "unlock_adventurer_management",
    name: "Ready for Adventure",
    description: "Earn 100 gold, craft 5 items, make 3 sales, and gather 3 material types to unlock adventurer hiring",
    unlocksPhase: GamePhase.AdventurerManagementPhase,
    requiredGold: 100m,
    requiredItemsCrafted: 5,
    requiredSales: 3,
    requiredMaterialTypesGathered: 3
);
```

### Progression Tracking UI

**Persistent panel** visible after tutorial completion:

```
┌─────────────────────────────────────────────┐
│ 🎯 NEXT MILESTONE: Ready for Adventure      │
├─────────────────────────────────────────────┤
│ ✅ Gather 3 material types (3/3)            │
│ ⏳ Craft 5 items (1/5)                      │
│ ⏳ Make 3 successful sales (1/3)            │
│ ⏳ Earn 100 gold (5/100)                    │
└─────────────────────────────────────────────┘
```

**Updates automatically** as player progresses through:
- Gathering new material types
- Completing crafts
- Making sales
- Earning gold

---

## Phase 2 Transition: Adventurer Management Unlocked

### Unlock Celebration

When all milestone requirements are met:

**UI Sequence:**
1. **Screen flash/sparkle effect**
2. **Large banner appears**: "🎊 NEW FEATURE UNLOCKED! 🎊"
3. **Celebration dialog**:
```
"Congratulations, Shopkeeper!

Your shop has grown successful enough to hire adventurers!

Adventurers can be organized into parties to explore dangerous 
dungeons and gather rare materials you can't find manually. 

Each adventurer can be equipped with weapons, armor, and 
accessories that boost their stats. Better equipment means 
they can explore deeper dungeons and survive tougher monsters!

Visit the new 'Adventurers' tab to hire your first explorer!"
```

4. **"Adventurers" tab pulses/glows**
5. **Tutorial markers appear** for adventurer system

---

### Adventure System Tutorial (Phase 2 Introduction)

#### **Step 1: Hire Your First Adventurer**
```
"Welcome to Adventurer Management!

Adventurers are brave souls who will explore dungeons on 
your behalf. Let's hire your first adventurer.

Cost: 50 gold (you'll earn this back quickly from rare 
materials they bring back!)"
```

**Tutorial Actions:**
- Open Adventurer Hiring panel
- Show available adventurers for hire (randomly generated)
- Player selects and hires one adventurer
- Adventurer added to available roster

---

#### **Step 2: Create Your First Party**
```
"Adventurers work together in parties for better survival!

Let's create your first party. You can have up to 4 adventurers 
in a party, but we'll start with just one for now.

Click 'Create Party' and add your newly hired adventurer."
```

**Tutorial Actions:**
- Player clicks "Create Party" button
- Names the party (e.g., "First Expedition Team")
- Adds hired adventurer to party roster
- Party created with **shared Party Inventory** (30 slot capacity)

**Visual Representation:**
```
┌─────────────────────────────────────────┐
│ 🎒 Party: "First Expedition Team"      │
├─────────────────────────────────────────┤
│ Members (1/4):                          │
│ • Thorgrim Ironbeard (Level 1 Warrior)  │
├─────────────────────────────────────────┤
│ 📦 Party Inventory (Shared)             │
│ Capacity: 0/30 slots used               │
│ Status: Empty (ready for loot!)         │
└─────────────────────────────────────────┘
```

---

#### **Step 3: Equip Your Adventurer (Optional)**
```
"Before sending your adventurer into danger, you can equip 
them with better gear from your Shopkeeper Inventory.

Equipped items provide stat bonuses:
• Weapons → +Attack damage
• Armor → +Defense and health
• Accessories → +Special bonuses

For now, the Wooden Training Sword you crafted earlier 
would be perfect! Want to equip it?"
```

**Tutorial Actions:**
- Player opens adventurer equipment panel
- Shows empty equipment slots (Main Hand, Off Hand, Armor, Accessory)
- Player can optionally equip Wooden Training Sword from **Shopkeeper Inventory**
- Equipment transferred from Shopkeeper Inventory → Adventurer Equipment
- Adventurer stats update to show bonuses

**Visual Representation:**
```
BEFORE Equipping:
┌─────────────────────────────────────────┐
│ ⚔️ Thorgrim Ironbeard - Equipment      │
├─────────────────────────────────────────┤
│ 🗡️  Main Hand: [Empty]                 │
│ 🛡️  Off Hand: [Empty]                  │
│ 👕  Armor: [Empty]                      │
│ 💍  Accessory: [Empty]                  │
├─────────────────────────────────────────┤
│ Stats: 50 HP | 10 ATK | 5 DEF           │
└─────────────────────────────────────────┘

AFTER Equipping Wooden Training Sword:
┌─────────────────────────────────────────┐
│ ⚔️ Thorgrim Ironbeard - Equipment      │
├─────────────────────────────────────────┤
│ 🗡️  Main Hand: Wooden Training Sword   │
│       +5 Attack, +2 Strength            │
│ 🛡️  Off Hand: [Empty]                  │
│ 👕  Armor: [Empty]                      │
│ 💍  Accessory: [Empty]                  │
├─────────────────────────────────────────┤
│ Stats: 50 HP | 15 ATK (+5) | 5 DEF      │
└─────────────────────────────────────────┘
```

---

#### **Step 4: Send Party on First Expedition**
```
"Great! Now send your party to 'Goblin Cave' - the easiest 
dungeon available.

Your party will fight monsters automatically and collect 
materials into their shared Party Inventory (30 slot capacity).

Expeditions take time (3-5 minutes). When they return, all 
materials in the Party Inventory will be transferred to 
your Shopkeeper Inventory automatically!"
```

**Tutorial Actions:**
- Player selects "Goblin Cave" dungeon
- Player clicks "Send Expedition" button
- Party status changes to "On Expedition"
- Expedition timer starts (5 minutes for tutorial)
- Party Inventory ready to collect loot

---

#### **Step 5: Monitor Progress**
```
"While your party explores, you can:
• Continue gathering materials manually
• Craft new items from your Shopkeeper Inventory
• Stock and sell items in your shop display

Check the Expedition Panel to see their combat progress 
and Party Inventory filling up with loot!"
```

**Tutorial Actions:**
- Shows expedition progress UI with real-time updates
- Displays combat log as party fights monsters
- Shows Party Inventory filling up with materials
- Player can do other activities while waiting

**Party Inventory During Expedition:**
```
┌─────────────────────────────────────────┐
│ 📦 Party Inventory (During Expedition)  │
│ Capacity: 8/30 slots used               │
├─────────────────────────────────────────┤
│ Loot Collected:                         │
│ • Iron Ore x2 (from Goblin #1)          │
│ • Goblin Tooth x1 (from Goblin #2)      │
│ • Leather Scraps x3 (from Goblin #3)    │
│ • Gold Coins +10 (treasure chest)       │
└─────────────────────────────────────────┘
```

---

#### **Step 6: Collect Expedition Loot**
```
"Your party has returned safely!

They defeated 3 goblins and collected valuable materials 
in their Party Inventory. All items are now being 
transferred to your Shopkeeper Inventory automatically!

Items transferred:
• Iron Ore x2 (Uncommon) → Shopkeeper Inventory
• Goblin Tooth x1 (Uncommon) → Shopkeeper Inventory  
• Leather Scraps x3 (Common) → Shopkeeper Inventory
• Gold Coins +10 → Treasury

These materials can't be gathered manually and unlock 
new recipes! Check your Recipe Book for new options."
```

**Tutorial Actions:**
- Expedition completes successfully
- All items in **Party Inventory** transferred to **Shopkeeper Inventory**
- Party Inventory cleared (ready for next expedition)
- Gold added to treasury
- Toast notifications for each material type
- New recipes unlocked popup

**Inventory Flow:**
```
Party Returns:
┌─────────────────────────┐       ┌─────────────────────────┐
│ Party Inventory         │  →→→  │ Shopkeeper Inventory    │
│ • Iron Ore x2           │       │ • Wood x5 (existing)    │
│ • Goblin Tooth x1       │       │ • Stone x2 (existing)   │
│ • Leather Scraps x3     │       │ • Iron Ore x2 (NEW!)    │
│ Capacity: 8/30          │       │ • Goblin Tooth x1 (NEW!)│
└─────────────────────────┘       │ • Leather Scraps x3     │
         ↓                         └─────────────────────────┘
Party Inventory Cleared:
┌─────────────────────────┐
│ Party Inventory         │
│ Capacity: 0/30          │
│ (Ready for next trip!)  │
└─────────────────────────┘
```

---

## Implementation Roadmap

### Phase 1 Implementation (Current Priority)

#### 1. Tutorial System Framework ⚡ HIGH PRIORITY
**Location**: `Game.Tutorial/` (new module)

**Components:**
- `TutorialStep` model (step ID, requirements, dialogue)
- `TutorialManager` system (step tracking, completion)
- `TutorialState` (current step, completed flags)
- CQS commands: `StartTutorialCommand`, `CompleteTutorialStepCommand`
- CQS queries: `GetCurrentTutorialStepQuery`, `IsTutorialCompleteQuery`

**Integration Points:**
- Hook into gathering, crafting, shop, and sales events
- Disable certain UI elements until tutorial steps complete
- Save tutorial state to prevent repeating

---

#### 2. Manual Gathering System ⚡ HIGH PRIORITY
**Location**: `Game.Gathering/` (already exists, needs starter content)

**Requirements:**
- Implement "Surrounding Area" location
- Configure starter material drop tables
- Add gathering UI button to main game screen
- 3-second gather action with progress indicator
- Toast notifications for materials gained

**Commands/Queries:**
```csharp
// Manual gathering (already implemented)
public record GatherMaterialsCommand : ICommand
{
    public string LocationId { get; init; } = "surrounding_area";
    public GatheringEffort Effort { get; init; } = GatheringEffort.Normal;
}

// Tutorial-specific gathering (new)
public record TutorialGatherCommand : ICommand
{
    public int GatherAttempt { get; init; }
}
```

---

#### 3. Starter Content Data ⚡ HIGH PRIORITY
**Location**: JSON config files in respective modules

**Required Files:**
- `Game.Items/Data/json/starter-materials.json` (5 basic materials)
- `Game.Crafting/Data/json/starter-recipes.json` (3 starter recipes)
- `Game.Gathering/Data/json/gathering-locations.json` (Surrounding Area)
- `Game.Shop/Data/json/starter-customers.json` (Tutorial customer profiles)

---

#### 4. Progression UI ⚡ MEDIUM PRIORITY
**Location**: `Scripts/UI/Progression/`

**Components:**
- `ProgressionTrackerUI.cs` - Persistent milestone display
- `MilestoneNotificationUI.cs` - Celebration dialogs
- Integration with existing `Game.Progression` module

**Features:**
- Real-time progress updates via events
- Visual progress bars and checkmarks
- Unlock celebration animations
- Phase transition dialogs

---

#### 5. Tutorial UI Overlays 📋 MEDIUM PRIORITY
**Location**: `Scripts/UI/Tutorial/`

**Components:**
- `TutorialOverlayUI.cs` - Modal dialog system
- `TutorialHighlightUI.cs` - Highlight/pulse specific UI elements
- `TutorialTooltipUI.cs` - Contextual help tooltips
- `TutorialDialogUI.cs` - NPC guide character dialogue

**Features:**
- Step-by-step guidance
- Element highlighting (arrows, pulses, outlines)
- Prevent interaction with non-tutorial elements
- Skip tutorial option (after first completion)

---

### Phase 2 Implementation (Adventure System Tutorial)

#### 6. Adventure Tutorial Extension 📋 LOW PRIORITY (After Phase 1)
**Location**: `Game.Tutorial/` (extend existing)

**New Tutorial Steps:**
- Adventurer hiring introduction
- First expedition walkthrough
- Combat system explanation
- Loot collection tutorial
- Advanced recipe unlocks

**Integration:**
- Triggered automatically when Phase 2 unlocks
- Optional for players who already understand combat
- Skip option if player used debug/cheat to unlock early

---

## Testing Strategy

### Tutorial Testing

**Manual Testing Checklist:**
- [ ] Tutorial starts on first game launch
- [ ] Each step completes only when requirements met
- [ ] Tutorial can't be skipped on first playthrough
- [ ] Tutorial state persists on save/load
- [ ] Tutorial doesn't repeat on subsequent launches
- [ ] All UI highlights appear correctly
- [ ] Dialogue text is clear and helpful

**Automated Testing:**
```csharp
[Fact]
public async Task TutorialStep_GatherMaterials_CompletesAfterThreeGathers()
{
    // Arrange
    var tutorialManager = new TutorialManager();
    var step = TutorialSteps.GatherMaterials;
    
    // Act
    await tutorialManager.StartTutorial();
    await tutorialManager.RecordGatherAction(); // 1
    await tutorialManager.RecordGatherAction(); // 2
    await tutorialManager.RecordGatherAction(); // 3
    
    // Assert
    Assert.True(tutorialManager.IsStepComplete(step));
    Assert.Equal(TutorialSteps.ViewRecipeBook, tutorialManager.CurrentStep);
}
```

---

### Progression Testing

**Automated Tests:**
```csharp
[Fact]
public void ProgressionMilestone_UnlocksPhase2_WhenAllRequirementsMet()
{
    // Arrange
    var progressionManager = new ProgressionManager();
    
    // Act
    progressionManager.RecordMaterialsGathered(new[] { "wood", "stone", "herbs" }, 10);
    progressionManager.RecordItemCrafted(); // x5
    progressionManager.RecordSale(100m); // 100 gold, 3 sales
    
    // Assert
    Assert.Equal(GamePhase.AdventurerManagementPhase, progressionManager.CurrentPhase);
}
```

---

## UI/UX Considerations

### Tutorial Best Practices

**✅ DO:**
- Keep each step short and actionable
- Provide immediate feedback on completion
- Allow players to experiment within tutorial bounds
- Use visual highlights (not just text)
- Save progress between steps (in case of crashes)

**❌ DON'T:**
- Force players to read long text blocks
- Lock all UI elements (only non-tutorial elements)
- Repeat information unnecessarily
- Make the tutorial skippable on first playthrough (prevents confusion)
- Punish mistakes (tutorial should be forgiving)

---

### Gathering UI Design

**Button Placement**: Bottom-right corner of main screen (accessible from all tabs)

**Visual Feedback:**
- Disabled state: Grayed out with timer if on cooldown
- Active state: Pulsing/glowing when available
- Progress state: Circular progress indicator during gather (3s)
- Completion: Brief flash + toast notification with materials

**Accessibility:**
- Keyboard shortcut (G key)
- Screen reader compatible
- Clear cooldown timer display
- Audio feedback on success

---

## Balancing Considerations

### Early Game Economy

**Goal**: Players should reach Phase 2 in **30-60 minutes** of active play.

**Gather Rate:**
- 3 seconds per gather
- ~1.5 materials per gather on average
- 20-30 gathers needed for milestone (60-90 seconds of pure gathering)

**Crafting Rate:**
- Starter recipes: 30-60 second craft times
- 5 items needed for milestone (2.5-5 minutes of pure crafting)

**Sales Rate:**
- Customer spawn: Every 2-3 minutes
- Tutorial customer: 100% purchase rate (first sale guaranteed)
- Normal customers: 50-70% purchase rate
- 3 sales needed: ~10-15 minutes with active shop management

**Gold Accumulation:**
- Tutorial sale: 5 gold
- Starter item values: 5-12 gold each
- Need: 100 gold total
- Estimated: 12-15 sales required
- Time: 30-45 minutes of active play

**Progression Pacing:**
- Tutorial completion: 8-10 minutes
- Milestone completion: 30-60 minutes total
- Phase 2 unlock: Feels rewarding but not grindy

---

## Success Metrics

### Tutorial Effectiveness

**Target Metrics:**
- **95%+ completion rate** for tutorial
- **<5% skip rate** on first playthrough
- **<10% restart rate** (confusion/mistakes)
- Players understand all core mechanics

### Progression Satisfaction

**Target Metrics:**
- **<5% frustration-based quits** before Phase 2
- **>80% players** reach Phase 2 unlock
- **>90% players** understand core loop after tutorial
- Progression feels natural and rewarding

---

## Future Enhancements

### Post-MVP Tutorial Improvements

**Contextual Help System:**
- Tooltips on hover (explain UI elements)
- Help button opens relevant tutorial section
- "Tips" panel with gameplay advice

**Advanced Tutorials:**
- Crafting queue management
- Shop layout optimization
- Price adjustment strategies
- Adventurer equipment loadouts

**Tutorial Replay:**
- "Replay Tutorial" option in settings
- Individual step replay (e.g., "Review Crafting")
- Practice mode (no progression, just learning)

---

## Conclusion

This tutorial and early game design provides:
✅ **Clear onboarding** for new players (8-10 minute tutorial)  
✅ **Engaging core loop** (gather → craft → sell)  
✅ **Meaningful progression** (30-60 minute Phase 1 → Phase 2 transition)  
✅ **Smooth introduction** to advanced systems (Adventure system tutorial)  
✅ **Testable implementation** (unit tests for all systems)  

**Next Steps:**
1. Implement Tutorial System framework
2. Create starter content (materials, recipes, locations)
3. Build Tutorial UI components
4. Integrate with existing Progression system
5. Test, balance, and polish

---

**Document Version**: 1.1  
**Last Updated**: October 15, 2025  
**Author**: Development Team  
**Status**: 📋 Planning Complete - Ready for Implementation  
**Note**: Time-independent design - focus on quality of experience over duration
