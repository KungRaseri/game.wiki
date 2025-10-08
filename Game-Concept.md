# Game
Idle Dungeon Crawler & Shop Keeper Game

## Concept
Fantasy Shop Keeper

## Core Game Loop

### Early Game (ShopKeeper Phase)
1. **Gather Materials** → Player manually clicks to gather basic crafting materials
2. **Craft Items** → Use basic recipes to create sellable items from gathered materials
3. **Stock Shop** → Drag crafted items from inventory to shop display
4. **Sell Items** → Customers buy items automatically
5. **Earn Gold** → Use profits to progress and unlock adventurer hiring

### Mid-Late Game (Adventurer Management Phase)
1. **Send Adventurers** → Hire and send adventurers to dungeons automatically over time
2. **Collect Loot** → Adventurers return with materials and items after expedition timers
3. **Craft & Process** → Combine materials into more advanced sellable items
4. **Stock Shop** → Manage inventory and shop display with expanded item variety
5. **Sell Items** → Customers buy items automatically with dynamic pricing
6. **Earn Gold** → Use profits to upgrade adventurers, unlock dungeons, and expand operations

## Simple Game Mechanics

### Progression System
- **ShopKeeper Phase**: Player starts as the sole gatherer and crafter
- **Transition Phase**: Earn enough gold and progress to unlock adventurer hiring
- **Adventurer Management**: Evolve into managing multiple adventurers and complex operations
- **Progression Gates**: Specific milestones must be reached to unlock new phases and features

### Material Gathering (Early Game)
- **Manual Gathering**: Player clicks "Gather Materials" button to collect basic resources
- **Basic Materials**: Wood, Stone, Simple Herbs - common materials for starter recipes
- **Gathering Time**: Each gather action takes time and yields random amounts of materials
- **Limited Efficiency**: Manual gathering is slower than adventurer expeditions, encouraging progression

### Adventurer System (Unlocked Later)
- **Hire Adventurers**: Start with 1, unlock more with gold
- **Combat System**: Adventurers automatically fight monsters with health-based battles
  - **Adventurer Health**: Each adventurer has max HP (starts at 100, upgradeable)
  - **Monster Health**: Each dungeon floor has monsters with varying HP (10-50 for early dungeons)
  - **Auto-Combat**: Adventurers deal damage over time until monster dies or adventurer retreats
  - **Damage Per Second**: Adventurers have attack power that determines fight duration
  - **Health Recovery**: Adventurers slowly regenerate health between fights (1 HP per second)
  - **Armor**: Adventurers can wear armor to reduce damage.
- **Expedition Progress**: Adventurers fight through multiple monster encounters per dungeon run
- **Retreat Mechanics**: Adventurers automatically retreat when health drops below 25%
- **Success Rates**: Higher level adventurers have more health and damage, survive deeper

### Material & Crafting System
- **Starter Recipes**: Player begins with a small set of basic recipes (to be determined)
- **Manual Crafting**: Player clicks to combine materials into finished items
- **Recipe Progression**: New recipes unlock through game progression and adventurer discoveries
- **Early Game Focus**: Simple, quick-to-craft items that teach the core crafting mechanics
- **Advanced Crafting**: Complex items and rare materials become available with adventurer expeditions

### Dungeon Progression
- **Linear Dungeons**: Goblin Cave → Dark Forest → Ancient Ruins → Dragon's Lair
- **Unlock Requirements**: Complete X runs or spend gold to unlock next dungeon
- **Difficulty Scaling**: Later dungeons take longer but give better materials

### Loot System
- **Material Rarity**: Common (gray) → Uncommon (green) → Rare (blue) → Epic (purple) → Legendary (gold)
- **Item Quality**: Items can have different levels of quality
- **Item Durability**: Items can have differenet levels of durability
- **Item Statistics**: Items can have different beneficial and detrimental statistics
- **Mixed Drops**: Each expedition returns materials + occasional finished items
- **Auto-Collect**: Materials go to storage, player decides what to craft

### Shop Operations
- **Manual Stocking**: Player drags items from inventory to shop shelves
- **Item Positioning**: Better shelf placement = higher sale priority
- **Auto-Selling**: Customers buy displayed items without player interaction
- **Dynamic Pricing**: Player can adjust prices, affecting sale speed vs profit
- **Shop Capacity**: Limited display slots, upgrade to show more items

### Interactive Elements
- **Click to Craft**: Select recipe, click "Craft" button, wait for completion
- **Inventory Management**: Sort and organize materials in storage chests
- **Shop Layout**: Arrange items on different shelf types for optimal sales
- **Expedite Actions**: Click to speed up crafting or adventurer returns (limited uses)

### Progression & Upgrades
- **Adventurer Levels**: Spend gold to level up adventurers (faster runs, better materials)
- **Crafting Upgrades**: Better workbenches craft faster and unlock new recipes
- **Shop Upgrades**: More display slots, faster customer visits, premium shelf types
- **New Dungeons**: Unlock with gold or by completing previous dungeons

### Idle Mechanics
- **Offline Progress**: Adventurers continue expeditions when closed (up to 8 hours)
- **Crafting Queue**: Set up multiple items to craft in sequence while away
- **Auto-Sell Only**: Shop continues selling existing stock, but no new items are stocked
- **Notification System**: Alerts when storage is full or major milestones reached

## Starting Simple - MVP Features

### Phase 1: ShopKeeper Basics
1. Player character with manual "Gather Materials" button
2. Basic gathering yields: Wood, Stone, Simple Herbs
3. Starter recipes: [To be determined - 2-3 simple crafting recipes]
4. Manual crafting with basic timers
5. Shop with 3 display slots requiring manual drag-and-drop stocking
6. Basic customer AI that purchases displayed items
7. Gold accumulation and basic progression tracking

### Phase 2: Adventurer Transition (Unlocked Later)
1. Unlock adventurer hiring at specific progression milestone
2. First adventurer with 100 HP, 10 DPS attack power
3. First dungeon (Goblin Cave) with basic monster encounters
4. Health-based combat system with retreat mechanics
5. Adventurer-gathered materials supplement manual gathering
6. Expanded recipes requiring dungeon-specific materials

### CQS Architecture Integration
- **Commands**: GatherMaterialsCommand, CraftItemCommand, StockShopCommand, HireAdventurerCommand
- **Queries**: GetInventoryQuery, GetShopStatusQuery, GetProgressionQuery, GetAdventurerStatusQuery
- **Events**: MaterialsGathered, ItemCrafted, ItemSold, ProgressionUnlocked
- **Full utilization** of the tested CQS command/query separation pattern from game start

## Progression Design (To Be Detailed)

### Key Questions to Resolve:
1. **Adventurer Unlock Criteria**: What specific milestones unlock adventurer hiring?
   - Gold threshold? Items sold? Time played? Crafting mastery?
2. **Starter Recipe Selection**: Which 2-3 basic recipes should players begin with?
   - Materials should be gatherable without adventurers
   - Items should be appealing to early customers
   - Recipes should teach core crafting mechanics
3. **Progression Gates**: How does the player advance through different phases?
   - Shop upgrade requirements
   - New recipe unlock conditions
   - Dungeon accessibility criteria
4. **Balancing**: How to make manual gathering feel meaningful but encourage progression?
   - Gathering efficiency vs adventurer efficiency
   - Early game pacing and satisfaction
   - Tutorial and learning curve considerations

### Next Steps:
- Design specific progression milestones and requirements
- Define starter recipe set and required materials
- Balance early game economy and player engagement
- Map out tutorial flow and progression feedback systems

