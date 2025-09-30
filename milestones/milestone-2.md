# Fantasy Shop Keeper - Milestone 2: Material Collection & Loot System

## 🎯 Milestone Overview

**Status**: 📋 In Planning  
**Focus**: Transform combat victories into meaningful rewards through comprehensive loot and inventory systems  
**Build Upon**: Milestone 1's combat system and UI foundation  

### 🎮 Player Experience Goals
- **Meaningful Rewards**: Every monster defeated provides valuable materials
- **Collection Satisfaction**: Visual feedback and progression for material gathering
- **Inventory Management**: Intuitive organization and categorization of growing material collection
- **Strategic Decisions**: Different materials enable different crafting paths
- **Discovery Element**: Rare materials create excitement and long-term goals

### 🏗️ Core Systems Integration
This milestone extends the existing combat system by adding consequence and reward to victories, creating the foundation for the crafting economy that will drive player engagement.

---

## 📋 Detailed System Specifications

### 🎁 Loot System Architecture

#### **LootTable System**
```
Core Components:
├── LootTable (configuration-based drop tables)
├── LootEntry (individual drop with weight/probability)
├── LootDrop (actual generated materials)
└── LootGenerator (probability calculation engine)
```

**LootTable Configuration:**
- **Weighted Probability System**: Each material has configurable drop rates
- **Conditional Drops**: Different monsters drop different material types
- **Guaranteed vs Random**: Some materials always drop, others are chance-based
- **Quality Variation**: Same material can drop in different quality levels

**Example Loot Tables:**
```
Goblin Loot Table:
├── Iron Ore (Common): 80% chance, 1-3 quantity
├── Crude Leather (Common): 60% chance, 1-2 quantity  
├── Herbs (Common): 40% chance, 1 quantity
├── Iron Ore (Uncommon): 15% chance, 1 quantity
└── Rare Gem Shard (Rare): 2% chance, 1 quantity

Orc Loot Table:
├── Iron Ore (Common): 90% chance, 2-4 quantity
├── Thick Leather (Uncommon): 70% chance, 1-2 quantity
├── Coal (Common): 50% chance, 1-2 quantity
├── Silver Ore (Uncommon): 25% chance, 1 quantity
└── Enchanted Stone (Epic): 5% chance, 1 quantity
```

#### **Material Rarity System**
- **Common (Gray)**: 60-80% drop rates, basic crafting materials
- **Uncommon (Green)**: 15-30% drop rates, improved item quality
- **Rare (Blue)**: 5-15% drop rates, special recipes and bonuses
- **Epic (Purple)**: 1-5% drop rates, high-tier crafting components
- **Legendary (Gold)**: 0.1-1% drop rates, unique and powerful materials

#### **Material Categories**
```
Material Types:
├── Metals (Iron Ore, Silver Ore, Gold Ore, Mithril)
├── Organic (Herbs, Leather, Bone, Wood)
├── Gems (Sapphire, Ruby, Diamond, Enchanted Crystals)
├── Magical (Essence, Dust, Shards, Cores)
└── Specialty (Rare components for unique recipes)
```

### 📦 Inventory Management System

#### **Inventory Architecture**
```
Inventory Components:
├── Inventory (main container with capacity limits)
├── InventorySlot (individual storage unit)
├── ItemStack (materials of same type/quality)
├── InventoryCategory (organization system)
└── InventorySearch (filtering and finding)
```

**Core Features:**
- **Stackable Materials**: Same materials combine automatically up to stack limits
- **Category Organization**: Materials auto-organize by type (Metals, Organic, etc.)
- **Quality Separation**: Different quality levels stack separately
- **Capacity Management**: Limited slots that can be expanded through upgrades
- **Smart Sorting**: Multiple sorting algorithms (name, quantity, rarity, recent)

#### **Storage Expansion System**
- **Starting Capacity**: 20 inventory slots for materials
- **Expansion Options**: Purchase additional storage with gold
- **Category Containers**: Specialized storage for different material types
- **Overflow Handling**: Smart notifications when inventory approaches capacity

#### **Search and Filtering**
- **Text Search**: Find materials by name or partial text
- **Category Filters**: Show only specific material types
- **Rarity Filters**: Filter by quality level (Common, Uncommon, etc.)
- **Quantity Sorting**: Sort by amount owned, useful for crafting planning
- **Recent Acquisitions**: Highlight recently obtained materials

### 🎊 Material Collection Experience

#### **Loot Generation Workflow**
```
Monster Defeated Event Flow:
1. Monster dies → CombatSystem.OnMonsterDied()
2. Generate loot → LootGenerator.GenerateDrops(monsterType)
3. Create LootDrop → MaterialDrop(type, quality, quantity)
4. Add to pending collection → PendingLoot.Add(drops)
5. Display collection UI → MaterialCollectionUI.Show()
6. Player confirms → Inventory.AddMaterials(drops)
7. Update UI displays → InventoryUI.Refresh()
```

#### **Visual Feedback System**
- **Drop Animations**: Materials appear with visual effects when monsters die
- **Rarity Indicators**: Color-coded effects based on material quality
- **Collection Popups**: Toast notifications showing what was gained
- **Progress Celebrations**: Special effects for rare material discoveries
- **Inventory Badges**: Visual indicators for new materials in inventory

---

## 🎨 User Interface Design

### 📱 UI Components Specification

#### **Material Collection UI (`MaterialCollection.tscn`)**
**Purpose**: Immediate feedback and excitement for loot acquisition

**Layout Design:**
```
MaterialCollectionUI:
├── Background (semi-transparent overlay)
├── Collection Window
│   ├── Title ("Materials Collected!")
│   ├── Material List (scrollable)
│   │   ├── Material Icon + Rarity Border
│   │   ├── Material Name + Quality
│   │   ├── Quantity Gained (+X)
│   │   └── Animation Effects
│   ├── Summary Stats
│   │   ├── Total Materials Gained
│   │   ├── New Materials Discovered
│   │   └── Rarest Item Found
│   └── Buttons
│       ├── "Collect All" (primary action)
│       ├── "View in Inventory"
│       └── "Continue Adventure"
```

**Interaction Features:**
- **Tap to Collect**: Individual materials can be collected with satisfying animations
- **Batch Collection**: "Collect All" button for quick material gathering
- **Preview Details**: Tap material for detailed information popup
- **Rarity Celebrations**: Special animations and sounds for rare materials

#### **Inventory Panel (`InventoryPanel.tscn`)**
**Purpose**: Comprehensive material management and organization

**Layout Design:**
```
InventoryPanel:
├── Header Bar
│   ├── Search Box (icon + text input)
│   ├── Category Tabs (All, Metals, Organic, Gems, etc.)
│   └── Sort Options (dropdown menu)
├── Capacity Indicator
│   ├── Slots Used/Total (visual bar)
│   ├── Expansion Button
│   └── Warning Icons (when near full)
├── Material Grid/List
│   ├── Material Cards (icon, name, quantity, quality)
│   ├── Empty Slots (expandable grid)
│   ├── Hover Details (tooltips)
│   └── Selection Indicators
└── Action Bar
    ├── Selected Count
    ├── Bulk Actions (sell, store, etc.)
    └── Material Inspector Button
```

**Responsive Design:**
- **Grid View**: Visual cards for easy browsing
- **List View**: Compact list for large inventories
- **Adaptive Layout**: Adjusts to different screen sizes
- **Touch-Friendly**: Large touch targets for mobile compatibility

#### **Loot Summary Screen (`LootSummary.tscn`)**
**Purpose**: Post-expedition summary and statistics

**Information Display:**
- **Expedition Summary**: Monsters defeated, time taken, success rate
- **Material Breakdown**: Detailed list of all materials gained
- **Value Assessment**: Estimated gold value of materials collected
- **Rarity Analysis**: Statistics on rare materials found
- **Progress Tracking**: How collection contributes to long-term goals

#### **Material Inspector (`MaterialInspector.tscn`)**
**Purpose**: Detailed material information and usage guidance

**Detail Panels:**
```
Material Inspector:
├── Material Display
│   ├── Large Icon with Quality Border
│   ├── Name + Quality Level
│   └── Rarity Classification
├── Properties Panel
│   ├── Description Text
│   ├── Usage Suggestions
│   ├── Crafting Compatibility
│   └── Market Value Range
├── Statistics Panel
│   ├── Quantity Owned
│   ├── Total Collected (lifetime)
│   ├── First Discovered Date
│   └── Source Information (which monsters drop it)
└── Action Buttons
    ├── "Find in Inventory"
    ├── "Show Recipes"
    └── "Market Analysis"
```

---

## 🔧 Technical Implementation Plan

### 📊 Data Models

#### **Material Definition System**
```csharp
public record MaterialType(
    string Id,
    string Name,
    string Description,
    MaterialCategory Category,
    MaterialRarity Rarity,
    int StackLimit = 999,
    int BaseValue = 1
);

public enum MaterialCategory
{
    Metals,      // Iron Ore, Silver Ore, etc.
    Organic,     // Herbs, Leather, Wood, etc.
    Gems,        // Sapphire, Ruby, Diamond, etc.
    Magical,     // Essence, Dust, Enchanted items
    Specialty    // Unique crafting components
}

public enum MaterialRarity
{
    Common,      // Gray - 60-80% drop rate
    Uncommon,    // Green - 15-30% drop rate  
    Rare,        // Blue - 5-15% drop rate
    Epic,        // Purple - 1-5% drop rate
    Legendary    // Gold - 0.1-1% drop rate
}
```

#### **Loot System Models**
```csharp
public record LootEntry(
    MaterialType Material,
    float DropChance,        // 0.0 to 1.0 probability
    int MinQuantity,
    int MaxQuantity,
    MaterialRarity? ForceRarity = null
);

public record LootTable(
    string MonsterTypeId,
    List<LootEntry> PossibleDrops,
    int GuaranteedDropCount = 1,
    int MaximumDropCount = 5
);

public record MaterialDrop(
    MaterialType Material,
    MaterialRarity ActualRarity,
    int Quantity,
    DateTime AcquiredAt
);
```

#### **Inventory System Models**
```csharp
public class Inventory
{
    public int Capacity { get; private set; }
    public Dictionary<string, MaterialStack> Materials { get; }
    public event Action<MaterialDrop>? MaterialAdded;
    public event Action<string, int>? MaterialRemoved;
    public event Action? InventoryChanged;
    
    // Core operations
    public bool CanAddMaterial(MaterialDrop drop);
    public void AddMaterial(MaterialDrop drop);
    public bool RemoveMaterial(string materialId, int quantity);
    public List<MaterialStack> GetMaterialsByCategory(MaterialCategory category);
    public List<MaterialStack> SearchMaterials(string searchTerm);
}

public record MaterialStack(
    MaterialType Material,
    MaterialRarity Rarity,
    int Quantity,
    DateTime LastUpdated
);
```

### 🎮 Integration with Existing Systems

#### **Combat System Extensions**
```csharp
// Extend existing CombatSystem
public class CombatSystem
{
    // New events for Milestone 2
    public event Action<List<MaterialDrop>>? LootGenerated;
    public event Action<CombatEntityStats, List<MaterialDrop>>? MonsterLootDropped;
    
    // Enhanced monster defeat handling
    private void OnMonsterDied(CombatEntityStats monster)
    {
        LogMessage($"{monster.Name} defeated!");
        
        // Generate loot drops (NEW)
        var lootDrops = LootGenerator.GenerateDrops(monster.EntityType);
        LootGenerated?.Invoke(lootDrops);
        MonsterLootDropped?.Invoke(monster, lootDrops);
        
        // Existing functionality
        MonsterDefeated?.Invoke(monster);
        
        if (monster == _currentMonster)
        {
            _currentMonster.Died -= OnMonsterDied;
            _currentMonster = null;
            StartNextFight();
        }
    }
}
```

#### **Event Flow Architecture**
```
Material Collection Event Chain:

1. Monster Dies (CombatSystem)
   ↓
2. Loot Generated (LootGenerator)
   ↓  
3. MaterialCollectionUI Shows (UI Layer)
   ↓
4. Player Collects Materials (User Action)
   ↓
5. Materials Added to Inventory (InventoryManager)
   ↓
6. UI Updates Across System (Event Propagation)
   ↓
7. Save System Persistence (AutoSave)
```

### 💾 Save System Integration

#### **Persistent Data Structure**
```csharp
public record GameSaveData(
    // Existing Milestone 1 data
    AdventurerSaveData Adventurer,
    CombatSaveData Combat,
    
    // New Milestone 2 data
    InventorySaveData Inventory,
    MaterialCollectionStats Statistics,
    List<MaterialDiscovery> DiscoveredMaterials,
    DateTime LastPlayed
);

public record InventorySaveData(
    int Capacity,
    Dictionary<string, MaterialStackSaveData> Materials,
    List<MaterialDrop> RecentlyCollected
);

public record MaterialCollectionStats(
    int TotalMaterialsCollected,
    int UniqueMaterialsDiscovered,
    Dictionary<MaterialRarity, int> MaterialsByRarity,
    MaterialDrop? RarestMaterialFound
);
```

---

## 🧪 Testing Strategy

### 📊 Test Coverage Requirements

#### **Loot System Testing**
```csharp
// Probability Testing
[Theory]
[InlineData(0.5f, 1000)] // 50% drop rate over 1000 trials
[InlineData(0.1f, 10000)] // 10% drop rate over 10000 trials
public void LootGenerator_DropRates_MatchExpectedProbability(float expectedRate, int trials)

// Edge Case Testing
[Fact]
public void LootTable_EmptyDropList_HandlesGracefully()

[Fact] 
public void LootGenerator_InvalidMonsterType_ThrowsException()

// Rarity Distribution Testing
[Fact]
public void LootGenerator_RarityDistribution_FollowsConfiguredWeights()
```

#### **Inventory System Testing**
```csharp
// Capacity Management
[Fact]
public void Inventory_AddMaterial_WhenFull_ReturnsFalse()

[Fact]
public void Inventory_AddMaterial_AutoStacks_SameMaterials()

// Search and Filtering
[Theory]
[InlineData("iron", 2)] // Should find "Iron Ore" and "Iron Ingot"
[InlineData("rare", 1)] // Should find materials with "rare" in name
public void Inventory_SearchMaterials_FindsExpectedCount(string term, int expected)

// Event Testing
[Fact]
public void Inventory_MaterialAdded_FiresEvent()
```

#### **UI Integration Testing**
```csharp
// Material Collection UI
[Fact]
public void MaterialCollectionUI_ShowLoot_DisplaysAllMaterials()

[Fact]
public void MaterialCollectionUI_RarityEffects_MatchMaterialRarity()

// Inventory UI
[Fact]
public void InventoryUI_CategoryFilter_ShowsOnlyRelevantMaterials()

[Fact]
public void InventoryUI_SortByQuantity_OrdersCorrectly()
```

### 🎯 Quality Assurance Benchmarks

#### **Performance Requirements**
- **Loot Generation**: < 1ms per monster defeat
- **Inventory Operations**: < 10ms for add/remove/search
- **UI Responsiveness**: < 100ms for all user interactions
- **Save/Load**: < 500ms for complete inventory persistence

#### **User Experience Standards**
- **Visual Feedback**: All material gains show immediate visual confirmation
- **Intuitive Navigation**: Material organization feels natural and discoverable
- **Satisfying Progression**: Rare material discoveries create excitement
- **Information Clarity**: All material details accessible within 2 clicks

---

## 📈 Success Metrics

### 🏆 Milestone Completion Criteria

#### **Core Functionality** (100% Required)
- [ ] **Loot Generation System**: All monster types generate appropriate materials
- [ ] **Inventory Management**: Full material storage, organization, and search
- [ ] **Material Collection UI**: Satisfying feedback for all material gains
- [ ] **Persistence**: All materials and inventory state save/load correctly
- [ ] **Integration**: Seamless connection with existing combat system

#### **Quality Standards** (100% Required)  
- [ ] **Test Coverage**: 100% unit test coverage for all new systems
- [ ] **Performance**: All systems meet performance benchmarks
- [ ] **UI Polish**: All interactions feel responsive and satisfying
- [ ] **Documentation**: Complete technical and user documentation
- [ ] **Build Stability**: Zero critical bugs, minimal non-critical issues

#### **User Experience Goals** (90% Target)
- [ ] **Material Discovery**: Players excited about finding new materials
- [ ] **Inventory Management**: Intuitive organization without frustration
- [ ] **Collection Satisfaction**: Visual feedback creates positive emotional response
- [ ] **Strategic Depth**: Different materials create meaningful choices
- [ ] **Long-term Engagement**: Rare materials provide long-term goals

### 📊 Validation Testing

#### **Playtesting Scenarios**
1. **New Player Experience**: First-time material collection feels intuitive
2. **Inventory Growth**: System handles 100+ different materials gracefully  
3. **Rare Material Discovery**: Epic/Legendary drops create memorable moments
4. **Organization Efficiency**: Players can find specific materials quickly
5. **Collection Progression**: Material gathering feels rewarding over time

#### **Technical Validation**
1. **Load Testing**: 1000+ materials in inventory maintain performance
2. **Probability Verification**: Drop rates match configured percentages
3. **Save/Load Integrity**: No data loss across multiple save/load cycles
4. **Memory Management**: No memory leaks during extended play sessions
5. **Event System Stability**: All material events propagate correctly

---

## 🚀 Implementation Phases

### 📅 Development Timeline

#### **Phase 1: Core Systems (Week 1-2)**
- Implement LootTable and LootGenerator systems
- Create MaterialType and MaterialDrop data models
- Build basic Inventory system with add/remove functionality
- Integration testing with existing CombatSystem

#### **Phase 2: Material Collection (Week 2-3)**
- Develop MaterialCollectionUI with animations
- Implement loot generation triggers in combat
- Create material rarity system and visual effects
- Test probability distributions and drop rates

#### **Phase 3: Inventory Management (Week 3-4)**
- Build comprehensive InventoryPanel UI
- Implement search, filtering, and sorting features
- Create MaterialInspector for detailed material information
- Develop inventory capacity and expansion systems

#### **Phase 4: Polish & Integration (Week 4-5)**
- Create LootSummary for expedition conclusions
- Implement save/load persistence for all material data
- Comprehensive testing and performance optimization
- UI polish, animations, and user experience refinement

#### **Phase 5: Validation & Documentation (Week 5-6)**
- Complete test suite with 100% coverage
- Performance benchmarking and optimization
- User experience testing and feedback incorporation
- Technical documentation and milestone completion verification

---

## 🔗 Dependencies & Prerequisites

### ✅ Milestone 1 Foundation Required
- Combat system with monster defeat events
- Event-driven architecture for system communication
- UI framework with scene management
- Game state persistence foundation

### 🔧 New Technical Dependencies
- JSON serialization for complex inventory data structures
- Enhanced animation system for material collection effects
- Improved UI components for large data sets (inventory scrolling)
- Probability calculation utilities for loot generation

### 📚 Design Dependencies
- Material art assets and icons for different types/rarities
- UI design system for inventory management interfaces
- Animation designs for material collection and rarity effects
- Audio assets for material collection and rare discoveries

---

*This comprehensive plan ensures Milestone 2 delivers a complete, polished material collection and inventory system that seamlessly integrates with Milestone 1's combat foundation while establishing the economic base for future crafting systems.*
