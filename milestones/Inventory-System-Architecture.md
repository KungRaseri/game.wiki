# Inventory System Architecture - Technical Overview

**Document Version**: 1.0  
**Last Updated**: October 17, 2025  
**Status**: 📋 Design Complete - Ready for Implementation

---

## 🎯 Overview

The Fantasy Shop Keeper game features **four distinct inventory systems**, each serving a specific purpose in the game loop. This document clarifies the architectural distinctions and data flow between these inventory types.

---

## 📦 The Four Inventory Types

### Summary Table

| Inventory Type | Owner | Capacity | UI Pattern | Primary Purpose |
|---------------|-------|----------|------------|----------------|
| **Shopkeeper Inventory** | Player | 50 item types (stacks) | **List/Table** with search & filter | Central storage hub for all materials and crafted items |
| **Shop Display Inventory** | Shop | 6 slots | **Visual Grid** (shelf display) | Public-facing items for customer purchase |
| **Party Inventory** | Adventurer Party | 30 item types (stacks) | **List/Table** with live updates | Temporary loot storage during expeditions |
| **Adventurer Equipment** | Individual Adventurer | 4 slots | **Character Sheet** (visual slots) | Equipped items providing stat bonuses |

### UI Design Philosophy

**List-Based Inventories** (Shopkeeper, Party):
- ✅ **Searchable and filterable** for large collections
- ✅ **Sortable** by multiple criteria (name, quantity, value, recent)
- ✅ **Infinite scroll** - no pagination needed
- ✅ **Hover tooltips** for detailed item information
- ✅ **Stack-based** - items auto-merge (no manual stack management)
- ✅ **Compact** - shows hundreds of item types efficiently

**Visual/Grid Inventories** (Shop Display, Equipment):
- ✅ **Visual representation** - customers see shelf display
- ✅ **Intentional placement** - slot position matters
- ✅ **Limited capacity** - encourages strategic choices
- ✅ **Click/drag interaction** - intuitive item placement
- ✅ **Character progression** - equipment visual on character sheet

### Why List-Based for Most Inventories?

**Traditional Grid Problems:**
- ❌ Manual stack splitting/merging is tedious
- ❌ Inventory tetris becomes frustrating
- ❌ Difficult to find items in large inventories
- ❌ Wasted space with different item sizes
- ❌ Annoying when you can't pick up loot (inventory full but actually have space)

**List-Based Solutions:**
- ✅ Auto-stacking eliminates micromanagement
- ✅ Search/filter finds items instantly
- ✅ Scales to hundreds of item types
- ✅ Consistent item representation
- ✅ Clear capacity: "25/50 item types" vs "125/200 slots???"

**Example Comparison:**
```
GRID-BASED (Traditional RPG):          LIST-BASED (Our Approach):
┌──┬──┬──┬──┬──┬──┬──┬──┐            ┌─────────────────────────────┐
│🪵│🪵│  │🪨│🪨│  │  │  │            │ Search: [____] Filter: All ▼│
├──┼──┼──┼──┼──┼──┼──┼──┤            ├──────────┬────┬─────┬───────┤
│🪵│  │🌿│  │⚔️│⚔️│  │  │            │ Wood     │ x5 │  2g │ [...] │
├──┼──┼──┼──┼──┼──┼──┼──┤            │ Stone    │ x3 │  3g │ [...] │
│💚│💚│💚│  │  │  │🛡️│🛡️│            │ Herbs    │ x2 │  5g │ [...] │
└──┴──┴──┴──┴──┴──┴──┴──┘            │ Sword    │ x2 │ 50g │ [...] │
                                      │ Shield   │ x2 │ 30g │ [...] │
Problem: Where's my iron ore?         │ Potion   │ x3 │  5g │ [...] │
Need to scan entire grid!             └──────────┴────┴─────┴───────┘
                                      Solution: Type "iron" → instant!
```

---

## 🔄 Complete Data Flow

```mermaid
flowchart TD
    subgraph Sources["Item Sources"]
        ManualGather["🌲 Manual Gathering"]
        Expedition["⚔️ Party Expedition"]
        Crafting["🛠️ Crafting System"]
    end
    
    subgraph Central["Central Hub"]
        ShopkeeperInv["🎒 Shopkeeper Inventory<br/>(50+ slots)"]
    end
    
    subgraph Destinations["Item Destinations"]
        ShopDisplay["🏪 Shop Display<br/>(6 slots)"]
        Equipment["⚔️ Adventurer Equipment<br/>(4 slots per adventurer)"]
    end
    
    subgraph Temporary["Temporary Storage"]
        PartyInv["📦 Party Inventory<br/>(30 slots shared)"]
    end
    
    subgraph Outcomes["Final Outcomes"]
        Customer["🚶 Customer Purchase"]
        Gold["💰 Gold Treasury"]
    end
    
    ManualGather -->|Materials| ShopkeeperInv
    Expedition -->|Combat loot| PartyInv
    PartyInv -->|Auto-transfer on return| ShopkeeperInv
    ShopkeeperInv -->|Select recipe| Crafting
    Crafting -->|Crafted items| ShopkeeperInv
    ShopkeeperInv -->|Drag item| ShopDisplay
    ShopkeeperInv -->|Equip item| Equipment
    ShopDisplay -->|Purchase| Customer
    Customer -->|Payment| Gold
    Equipment -.Stat bonuses.-> Expedition
    
    style ShopkeeperInv fill:#3498db,stroke:#2c3e50,color:#fff,stroke-width:4px
    style PartyInv fill:#9b59b6,stroke:#8e44ad,color:#fff,stroke-width:3px
    style ShopDisplay fill:#2ecc71,stroke:#27ae60,color:#fff,stroke-width:3px
    style Equipment fill:#e74c3c,stroke:#c0392b,color:#fff,stroke-width:3px
```

---

## 🎒 1. Shopkeeper Inventory (Central Hub)

### Purpose
The **central storage system** for the player. All materials and crafted items flow through this inventory before being distributed to their final destinations.

### Key Characteristics
- **Owner**: The player's shopkeeper character
- **Starting Capacity**: 50 item types (stacks, not individual slots)
- **Upgradeable**: Yes (via shop upgrades)
- **Persistent**: Yes (saved between sessions)
- **UI Type**: **List/Table view** with search, filter, and sort capabilities

### UI Design Pattern
```
┌─────────────────────────────────────────────────────────┐
│ 🎒 Shopkeeper Inventory                    (25/50 types)│
├─────────────────────────────────────────────────────────┤
│ Search: [________]  Filter: [All ▼]  Sort: [Name ▼]    │
├──────────────┬──────────┬─────────┬─────────┬──────────┤
│ Item         │ Category │ Qty     │ Value   │ Actions  │
├──────────────┼──────────┼─────────┼─────────┼──────────┤
│ 🪵 Wood      │ Material │ x23     │ 2g ea   │ [▼]      │
│ 🪨 Stone     │ Material │ x15     │ 3g ea   │ [▼]      │
│ 🌿 Herbs     │ Material │ x8      │ 5g ea   │ [▼]      │
│ ⚔️ Iron Sword│ Weapon   │ x2      │ 50g ea  │ [▼]      │
│ 💚 Potion    │ Consumable│ x12    │ 5g ea   │ [▼]      │
└──────────────┴──────────┴─────────┴─────────┴──────────┘
       Hover for details → Shows full description,
       recipe usage, and quick actions
```

**List Features:**
- **Searchable**: Type to find items quickly
- **Filterable**: By category (Materials, Weapons, Armor, Consumables)
- **Sortable**: By name, quantity, value, recent
- **Hoverable**: Tooltip shows full item details
- **Expandable rows**: Click [▼] for quick actions (Craft, Display, Equip, Sell)
- **Infinite scroll**: No pagination needed for smooth browsing

### Contains
- Raw materials (stacked by type, not individual slots)
- Crafted items (each type shown once with quantity)
- Items removed from shop display
- Quest items and special rewards

### Interactions
```
INPUTS:
• Manual gathering → Shopkeeper Inventory (increments stack count)
• Party Inventory (on expedition return) → Shopkeeper Inventory (merges stacks)
• Crafting system output → Shopkeeper Inventory (adds to stack)

OUTPUTS:
• Shopkeeper Inventory → Shop Display (select from list)
• Shopkeeper Inventory → Adventurer Equipment (select from filtered list)
• Shopkeeper Inventory → Crafting (consume from stacks)
```

### Implementation Reference
```csharp
// Location: Game.Inventories/
public class ShopkeeperInventory : InventoryManager
{
    public int MaxItemTypes { get; private set; } = 50; // Not grid slots!
    public int BonusItemTypes { get; set; } = 0;
    public int TotalCapacity => MaxItemTypes + BonusItemTypes;
    
    // List-based storage (stacks)
    public Dictionary<ItemId, InventoryStack> Items { get; }
    
    public class InventoryStack
    {
        public ItemId ItemId { get; set; }
        public string ItemName { get; set; }
        public ItemCategory Category { get; set; }
        public int Quantity { get; set; } // Stack size
        public int BaseValue { get; set; }
        public DateTime LastModified { get; set; }
        public string Description { get; set; }
    }
    
    // List operations (not grid-based)
    public IEnumerable<InventoryStack> GetFilteredItems(ItemCategory? category = null);
    public IEnumerable<InventoryStack> SearchItems(string searchTerm);
    public IEnumerable<InventoryStack> SortItems(SortCriteria criteria);
    
    // Stack management
    public bool AddToStack(ItemId itemId, int quantity);
    public bool RemoveFromStack(ItemId itemId, int quantity);
    public int GetStackQuantity(ItemId itemId);
    
    // Quick checks
    public bool HasMaterialsForRecipe(RecipeId recipeId);
    public bool CanAddNewItemType(); // Check against MaxItemTypes
}
```

---

## 🏪 2. Shop Display Inventory

### Purpose
The **public-facing storefront** where customers can browse and purchase items. Only items in shop display slots are visible to customers.

### Key Characteristics
- **Owner**: The shop (visible to all customers)
- **Starting Capacity**: 6 display slots (distinct from list-based inventories)
- **Upgradeable**: Yes (via shop expansions → 8, 10, 12 slots)
- **UI Type**: **Visual grid/shelf display** (intentionally different from list inventories)
- **Sales Only**: Items here can only be purchased, not browsed like inventory

### UI Design Pattern
```
┌─────────────────────────────────────────────────────────┐
│ 🏪 Shop Display                           (4/6 slots)   │
├─────────────────────────────────────────────────────────┤
│  Visual Shelf Display (Grid for shop aesthetic)        │
│                                                         │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐               │
│  │ 💚      │  │ ⚔️      │  │ 🛡️      │  [  Empty  ] │
│  │ Potion  │  │ Sword   │  │ Shield  │               │
│  │ x5      │  │ x1      │  │ x2      │  [  Empty  ] │
│  │ 5g each │  │ 50g     │  │ 30g     │               │
│  └─────────┘  └─────────┘  └─────────┘  [  Empty  ] │
│       ↑            ↑            ↑                      │
│   Click to adjust price or remove item                │
└─────────────────────────────────────────────────────────┘
       Hover → Shows item details, sales stats,
       customer interest level
```

**Display Features:**
- **Visual grid slots**: Shows items as cards/shelf positions
- **Drag-from-list**: Drag item from Shopkeeper Inventory **list** to display **slot**
- **Price adjustment**: Click displayed item to adjust pricing
- **Customer preview**: See item from customer perspective
- **Empty slots visible**: Intentionally shows empty slots to encourage stocking
- **Sales stats**: Hover shows purchase history and customer interest

### Contains
- Crafted items actively for sale
- Each slot: 1 item type, quantity, and price
- Empty slots visible but inactive

### Interactions
```
INPUTS:
• Shopkeeper Inventory (list) → Shop Display (select item, choose slot)

OUTPUTS:
• Shop Display → Customer (purchase transaction)
• Shop Display → Shopkeeper Inventory (remove from display, returns to list)
```

### Business Rules
- **Only displayed items can be purchased** by customers
- Pricing is set automatically but manually adjustable
- Empty slots reduce shop attractiveness to customers
- Item placement affects customer browsing patterns (future: premium slots)
- Sales remove items from display and add gold to treasury

### Implementation Reference
```csharp
// Location: Game.Shop/
public class ShopDisplayInventory
{
    public int DisplaySlots { get; private set; } = 6; // Not stacks, actual visual slots
    
    public class DisplaySlot
    {
        public int SlotIndex { get; set; }
        public ItemId? ItemId { get; set; }
        public string ItemName { get; set; }
        public int Quantity { get; set; }
        public int PricePerUnit { get; set; }
        public bool IsEmpty => ItemId == null;
        public bool IsAffordable(int customerGold) => PricePerUnit <= customerGold;
        
        // UI positioning
        public Vector2 DisplayPosition { get; set; } // For shelf layout
        public bool IsPremiumSlot { get; set; } // Eye-level, entrance-visible, etc.
    }
    
    public IReadOnlyList<DisplaySlot> Slots { get; }
    
    // Shop operations (slot-based, not list-based)
    public void PlaceItemInSlot(int slotIndex, ItemId itemId, int quantity, int price);
    public void RemoveItemFromSlot(int slotIndex);
    public void AdjustPrice(int slotIndex, int newPrice);
    public bool PurchaseItem(int slotIndex, int quantity, out CraftedItem item);
    
    // Display analytics
    public Dictionary<int, int> GetSlotViewCount(); // Which slots get most attention
    public float GetSlotPremiumMultiplier(int slotIndex); // Premium positioning value
}
```

---

## 📦 3. Party Inventory (Shared Temporary Storage)

### Purpose
**Temporary storage** for materials collected during adventurer party expeditions. Acts as a shared backpack for the entire party.

### Key Characteristics
- **Owner**: The adventurer party (shared by all members)
- **Capacity**: 30 item types (stacks, not individual slots)
- **Temporary**: Contents transferred to Shopkeeper Inventory on return
- **Expedition Only**: Only active during active expeditions
- **UI Type**: **List/Table view** showing expedition loot in real-time

### UI Design Pattern
```
┌─────────────────────────────────────────────────────────┐
│ 📦 Party Inventory (During Expedition)    (8/30 types)  │
├─────────────────────────────────────────────────────────┤
│ Loot Collected This Expedition:                        │
├────────────────┬──────────┬──────────┬─────────────────┤
│ Item           │ Source   │ Quantity │ Time Found      │
├────────────────┼──────────┼──────────┼─────────────────┤
│ 🪨 Iron Ore    │ Goblin #1│ x2       │ 2 min ago       │
│ 🦷 Goblin Tooth│ Goblin #2│ x1       │ 1 min ago       │
│ 🪵 Wood        │ Chest    │ x5       │ 30 sec ago      │
│ 💎 Ruby        │ Goblin #3│ x1       │ Just now! ✨    │
└────────────────┴──────────┴──────────┴─────────────────┘
       ↓ Auto-transfers to Shopkeeper Inventory on return
       
   Capacity Warning: 28/30 types - Party will return
                     soon if inventory fills!
```

**List Features:**
- **Real-time updates**: New loot appears as collected
- **Source tracking**: Shows which monster/chest dropped item
- **Timestamp**: When item was collected during expedition
- **Capacity indicator**: Clear warning when nearing limit
- **Auto-scroll**: Latest items appear at top
- **Read-only**: Cannot manually manage during expedition

### Contains
- Materials dropped by defeated monsters (stacked by type)
- Treasure items from dungeon chests (stacked by type)
- Quest items found during exploration
- Temporary loot before return to town

### Interactions
```
DURING EXPEDITION:
• Monster loot → Party Inventory (auto-collect, merge stacks)
• Treasure chests → Party Inventory (auto-collect, merge stacks)

ON EXPEDITION COMPLETE:
• Party Inventory → Shopkeeper Inventory (auto-transfer ALL, merge with existing stacks)
• Party Inventory → Cleared (ready for next expedition)
```

### Business Rules
- **Shared pool** accessible by entire party
- Fills up as monsters are defeated (stacks merge automatically)
- **Full inventory triggers "return to town"** event (30 item types reached)
- Cannot be manually managed during expedition
- Auto-transfer prevents inventory management micromanagement

### Implementation Reference
```csharp
// Location: Game.Adventure/ (NEW)
public class AdventurerPartyInventory
{
    public int MaxItemTypes { get; } = 30; // Not grid slots!
    public int CurrentItemTypes => LootStacks.Count;
    public bool IsFull => CurrentItemTypes >= MaxItemTypes;
    
    // List-based loot tracking (stacks)
    public Dictionary<ItemId, LootStack> LootStacks { get; }
    
    public class LootStack
    {
        public ItemId ItemId { get; set; }
        public string ItemName { get; set; }
        public int Quantity { get; set; }
        public string Source { get; set; } // "Goblin Warrior", "Iron Chest", etc.
        public DateTime CollectedAt { get; set; }
    }
    
    // Expedition loot operations
    public void AddLootFromCombat(ItemId itemId, int quantity, string source);
    public bool CanCarryMoreItemTypes();
    public IEnumerable<LootStack> GetAllLoot();
    public Dictionary<ItemId, int> TransferAllToShopkeeper(); // Returns item-to-quantity map
    public void ClearAfterExpedition();
    
    // Events
    public event EventHandler<InventoryFullEventArgs> InventoryFull;
    public event EventHandler<LootCollectedEventArgs> LootCollected; // For UI updates
}
```

---

## ⚔️ 4. Adventurer Equipment (Individual Gear)

### Purpose
**Personal equipment** slots for each adventurer providing stat bonuses. Better equipment = stronger adventurer = deeper dungeon progression.

### Key Characteristics
- **Owner**: Individual adventurer (each has own equipment)
- **Capacity**: 4 fixed slots (Main Hand, Off Hand, Armor, Accessory)
- **Equipment Only**: Only equippable items, not materials
- **Persistent**: Equipment remains until manually changed
- **UI Type**: **Character sheet with equipment slots** (visual, not list-based)

### UI Design Pattern
```
┌─────────────────────────────────────────────────────────┐
│ ⚔️ Thorgrim Ironbeard - Equipment                       │
├─────────────────────────────────────────────────────────┤
│                                                         │
│        [Portrait]           Base Stats:                 │
│        Level 5             HP:  120  →  150 (+30)      │
│        Warrior             ATK:  25  →   40 (+15)      │
│                            DEF:  15  →   28 (+13)      │
│                                                         │
│  ┌──────────────────┐  ┌──────────────────┐           │
│  │ 🗡️ Main Hand     │  │ 🛡️ Off Hand      │           │
│  │ Iron Sword       │  │ Wooden Shield    │           │
│  │ +15 ATK          │  │ +10 DEF          │           │
│  │ +5 STR           │  │ +3 CON           │           │
│  └──────────────────┘  └──────────────────┘           │
│  ┌──────────────────┐  ┌──────────────────┐           │
│  │ 👕 Armor         │  │ 💍 Accessory     │           │
│  │ Leather Tunic    │  │ Ring of Vitality │           │
│  │ +8 DEF           │  │ +30 Max HP       │           │
│  │ +2 AGI           │  │ +5 HP Regen      │           │
│  └──────────────────┘  └──────────────────┘           │
│                                                         │
│  Click slot to open equipment selection from           │
│  Shopkeeper Inventory (filtered to equippable items)   │
└─────────────────────────────────────────────────────────┘
```

**Equipment UI Features:**
- **Character sheet view**: Visual representation of adventurer
- **Stat comparison**: Before/after equipment bonuses clearly shown
- **Click-to-equip**: Click empty slot → Opens filtered list from Shopkeeper Inventory
- **Hover tooltips**: Detailed item stats and bonuses
- **Quick-swap**: Click equipped item → Options to unequip or replace
- **Filtered selection**: When choosing equipment, only compatible items shown

### Equipment Selection Flow
```
1. Click equipment slot on character sheet
   ↓
2. Opens modal with filtered Shopkeeper Inventory LIST
   (Shows only equippable items for that slot)
   ↓
3. Player selects item from list
   ↓
4. Item transferred: Shopkeeper Inventory → Equipment slot
   ↓
5. Stats recalculated and displayed
   ↓
6. Modal closes, character sheet shows equipped item
```

### Equipment Slots

```
┌─────────────────────────────────────────┐
│  🗡️  Main Hand (Weapon)                 │
│       → +Attack, +Strength bonuses      │
├─────────────────────────────────────────┤
│  🛡️  Off Hand (Shield/Secondary)        │
│       → +Defense, +Constitution bonuses │
├─────────────────────────────────────────┤
│  👕  Armor (Chest piece)                 │
│       → +Defense, +Health bonuses       │
├─────────────────────────────────────────┤
│  💍  Accessory (Ring/Amulet)             │
│       → +Special bonuses                │
└─────────────────────────────────────────┘
```

### Stat Bonuses Provided
- **Attack Damage**: More damage to monsters
- **Defense**: Reduced damage taken
- **Max Health**: Increased survivability
- **Attack Speed**: Faster combat actions
- **Critical Chance**: Chance for bonus damage
- **Special Abilities**: Unique effects (lifesteal, elemental damage, etc.)

### Interactions
```
EQUIPPING (from Shopkeeper Inventory LIST):
• Player clicks equipment slot on character sheet
• Opens filtered Shopkeeper Inventory list (only compatible equipment)
• Player selects item from list
• Item removed from Shopkeeper Inventory
• Item equipped in slot
• Stat bonuses applied to adventurer

UNEQUIPPING:
• Player clicks equipped item
• Options: "Unequip" or "Replace with..."
• Unequip: Item returned to Shopkeeper Inventory list
• Replace: Opens selection list, swaps items
• Stat bonuses removed/recalculated

PASSIVE:
• Equipped items → Stat bonuses → Better expedition performance
```

### Implementation Reference
```csharp
// Location: Game.Adventure/ (NEW)
public class AdventurerEquipment
{
    // Equipment slots (visual UI, not list)
    public EquipmentSlot MainHand { get; set; }
    public EquipmentSlot OffHand { get; set; }
    public EquipmentSlot Armor { get; set; }
    public EquipmentSlot Accessory { get; set; }
    
    public class EquipmentSlot
    {
        public EquipmentSlotType SlotType { get; set; }
        public EquippableItem? EquippedItem { get; set; }
        public bool IsEmpty => EquippedItem == null;
        
        // UI presentation
        public string SlotIcon { get; set; } // 🗡️, 🛡️, 👕, 💍
        public string SlotName { get; set; }
    }
    
    // Aggregated bonuses
    public EquipmentBonuses TotalBonuses => CalculateTotalBonuses();
    
    // Equipment management
    public void EquipItem(EquipmentSlotType slotType, EquippableItem item);
    public EquippableItem? UnequipItem(EquipmentSlotType slotType);
    public EquippableItem? ReplaceItem(EquipmentSlotType slotType, EquippableItem newItem);
    public bool CanEquip(EquippableItem item); // Level/class restrictions
    public void CalculateTotalBonuses();
    
    // UI helpers
    public IEnumerable<EquipmentSlotType> GetEmptySlots();
    public Dictionary<EquipmentSlotType, EquippableItem> GetAllEquipped();
}

public class EquipmentBonuses
{
    public int AttackBonus { get; set; }
    public int DefenseBonus { get; set; }
    public int MaxHealthBonus { get; set; }
    public int StrengthBonus { get; set; }
    public int AgilityBonus { get; set; }
    public int ConstitutionBonus { get; set; }
    public float CritChanceBonus { get; set; }
    public float AttackSpeedBonus { get; set; }
    
    // Display helper
    public string GetBonusSummary() => 
        $"+{AttackBonus} ATK, +{DefenseBonus} DEF, +{MaxHealthBonus} HP";
}

// Adventurer with equipment
public class Adventurer
{
    public AdventurerEquipment Equipment { get; set; }
    
    // Base stats (from leveling)
    public int BaseHealth { get; set; }
    public int BaseAttack { get; set; }
    public int BaseDefense { get; set; }
    
    // Effective stats (base + equipment bonuses)
    public int EffectiveHealth => BaseHealth + Equipment.TotalBonuses.MaxHealthBonus;
    public int EffectiveAttack => BaseAttack + Equipment.TotalBonuses.AttackBonus;
    public int EffectiveDefense => BaseDefense + Equipment.TotalBonuses.DefenseBonus;
    
    // UI display
    public string GetStatComparison(string statName) =>
        statName switch
        {
            "Health" => $"{BaseHealth} → {EffectiveHealth} (+{Equipment.TotalBonuses.MaxHealthBonus})",
            "Attack" => $"{BaseAttack} → {EffectiveAttack} (+{Equipment.TotalBonuses.AttackBonus})",
            "Defense" => $"{BaseDefense} → {EffectiveDefense} (+{Equipment.TotalBonuses.DefenseBonus})",
            _ => ""
        };
}
```

---

## 🎯 Adventurer Party Structure

### Party Composition
```
Adventurer Party = Group of 1-4 Adventurers + Shared Party Inventory
```

### Party Features
- **Shared Party Inventory**: All members contribute to and share expedition loot
- **Individual Equipment**: Each adventurer has unique gear and personal stats
- **Synergy Bonuses**: Party composition affects success rates and combat performance
- **Leadership System**: One adventurer designated as party leader

### Implementation Reference
```csharp
// Location: Game.Adventure/ (NEW)
public class AdventurerParty
{
    // Party identity
    public string PartyName { get; set; }
    public Guid PartyId { get; set; }
    
    // Members
    public List<Adventurer> Members { get; set; } = new();
    public Adventurer? Leader { get; set; }
    public int MaxPartySize { get; } = 4;
    public int CurrentPartySize => Members.Count;
    
    // Shared inventory
    public AdventurerPartyInventory SharedInventory { get; set; }
    
    // Aggregate party stats
    public int TotalPartyAttack => Members.Sum(a => a.EffectiveAttack);
    public int TotalPartyDefense => Members.Sum(a => a.EffectiveDefense);
    public int TotalPartyHealth => Members.Sum(a => a.EffectiveHealth);
    
    // Party management
    public void AddMember(Adventurer adventurer);
    public void RemoveMember(Adventurer adventurer);
    public void SetLeader(Adventurer adventurer);
    
    // Synergy calculations
    public float SynergyBonus => CalculateSynergyBonus();
    private float CalculateSynergyBonus()
    {
        // Example: Tank + Healer + DPS = +15% bonus
        // Implement based on class composition
    }
}
```

---

## 🎮 Tutorial Integration

### Phase 1: Shopkeeper Basics (No Parties Yet)
```
Game Start:
• Shopkeeper Inventory: Empty (20 slots)
• Shop Display: Empty (6 slots)
• Party System: LOCKED (unlocks after progression)

Tutorial teaches:
1. Manual gathering → Shopkeeper Inventory
2. Crafting from Shopkeeper Inventory
3. Transferring Shopkeeper Inventory → Shop Display
4. Customer purchases from Shop Display → Gold
```

### Phase 2: Adventurer Introduction (Party System Unlocked)
```
After earning 100 gold + other milestones:
• Hire first adventurer (50 gold cost)
• Create first party (add adventurer to party)
• (Optional) Equip adventurer from Shopkeeper Inventory
• Send party on expedition
• Party Inventory fills during expedition
• Auto-transfer Party Inventory → Shopkeeper Inventory on return

New gameplay loop:
Expedition → Party Inventory → Shopkeeper Inventory → Crafting → Shop Display → Sales → Gold → Better Equipment → Stronger Expeditions
```

---

## 🚧 Implementation Priority

### ✅ Already Implemented
1. **Shopkeeper Inventory** (`Game.Inventories/InventoryManager`)
2. **Shop Display** (`Game.Shop/ShopDisplayManager`)
3. **Crafting consumption** from inventories
4. **Customer purchase** mechanics

### 🔨 Needs Implementation (Milestone 5)
1. **Party Inventory System**
   - Create `AdventurerPartyInventory` class
   - Auto-collect loot during expeditions
   - Auto-transfer to Shopkeeper Inventory on return
   
2. **Adventurer Equipment System**
   - Create `AdventurerEquipment` class
   - Implement equip/unequip mechanics
   - Calculate stat bonuses from equipment
   - Update adventurer effective stats
   
3. **Party Management System**
   - Create `AdventurerParty` class
   - Party creation/disbanding
   - Member management (add/remove)
   - Synergy bonus calculations

4. **UI Integration**
   - Party Inventory display during expeditions
   - Equipment management UI for adventurers
   - Party roster and composition UI
   - Stat comparison (before/after equipment)

---

## 📚 Related Documentation

- **Milestone 5**: Full implementation plan with integration details
- **Tutorial Plan**: Phase 1 and Phase 2 tutorial flows
- **Tutorial Flow Visual**: Mermaid diagrams showing UI interactions
- **Development Milestones**: High-level project roadmap

---

**Next Steps**: Implement Party Inventory and Equipment systems in `Game.Adventure` module following CQS architecture patterns established in existing systems. ✅
