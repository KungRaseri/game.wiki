# JSON Data Migration Plan
## Fantasy Shop Keeper Game - Data Configuration Strategy

### Current State Analysis

The game currently has hardcoded data in several domain projects:

#### 🗂️ Game.Items Domain
- **Materials**: `Game.Items.Data.LootConfiguration.GetMaterials()` - 15+ material definitions
- **Item Types**: `Game.Items.Data.ItemTypes` - Static properties for weapons, armor, materials
- **Loot Tables**: `Game.Items.Tests.LootGeneratorTests` - Hardcoded loot generation rules

#### ⚔️ Game.Adventure Domain  
- **Entity Types**: `Game.Adventure.Data.EntityTypes` - Adventurer and monster configurations
- **Combat Stats**: Hardcoded health, damage, retreat thresholds

#### 🔨 Game.Crafting Domain
- **Recipes**: Multiple static classes (`StarterRecipes`, `Phase1Recipes`) with hardcoded crafting formulas
- **Material Requirements**: Hardcoded ingredient lists and quantities

#### 🏪 Game.Economy Domain
- **Market Data**: Trading ratios, pricing formulas (needs investigation)

#### 🎒 Game.Inventories Domain
- **Container Configs**: Default inventory sizes, stack limits (needs investigation)

---

## 🎯 Migration Strategy - Domain-Driven Data Organization

### Phase 1: Core JSON Infrastructure 
**Target**: Create shared JSON infrastructure in Game.Core

1. **Extend `Game.Core` with Data Services**
   - Add JSON data loading interfaces and services to existing Game.Core
   - Reusable data loading infrastructure for all domains
   - Validation and error handling patterns
   - Hot-reload capabilities for development

2. **Domain-Specific Data Organization**
   - Each domain project owns its data in `/Data/json/` folders
   - Domain-specific data loading services
   - Clear boundaries - no cross-domain data dependencies

3. **Shared Infrastructure Components**
   - `IDataLoader<T>` interface in Game.Core.CQS
   - Base JSON loading services and utilities
   - Common validation and caching patterns

### Phase 2: Items & Materials Migration
**Target**: Move Game.Items from hardcoded to JSON within domain

```
Game.Items/
├── Data/
│   ├── json/
│   │   ├── materials.json          # Material definitions
│   │   ├── weapons.json           # Weapon configurations  
│   │   ├── armor.json             # Armor configurations
│   │   ├── consumables.json       # Potions, consumables
│   │   └── loot-tables.json       # Loot generation rules
│   ├── ItemFactory.cs             # Updated to load from JSON
│   ├── LootConfiguration.cs       # JSON-driven configuration
│   └── Services/
│       └── ItemDataService.cs     # Domain-specific data loading
```

**Benefits**:
- Items domain fully self-contained
- No external dependencies for item data
- Easy A/B testing of item balance within domain

### Phase 3: Adventure & Combat Migration
**Target**: Move Game.Adventure entity data to JSON within domain

```
Game.Adventure/
├── Data/
│   ├── json/
│   │   ├── adventurers.json       # Player character types
│   │   ├── monsters.json          # Enemy configurations
│   │   └── combat-balance.json    # Combat formulas, retreat rules
│   ├── EntityFactory.cs           # Updated to load from JSON
│   ├── EntityTypes.cs             # JSON-driven configurations
│   └── Services/
│       └── EntityDataService.cs   # Domain-specific entity loading
```

**Benefits**:
- Adventure domain owns all combat-related data
- Easy combat balancing without affecting other systems
- Clear separation of adventure vs other game mechanics

### Phase 4: Crafting & Economy Migration
**Target**: Move domain-specific data to JSON within each domain

```
Game.Crafting/
├── Data/
│   ├── json/
│   │   ├── starter-recipes.json   # Basic crafting formulas
│   │   ├── advanced-recipes.json  # Higher-tier crafting
│   │   └── recipe-progression.json # Unlock requirements
│   └── Services/
│       └── RecipeDataService.cs   # Crafting data loading

Game.Economy/
├── Data/
│   ├── json/
│   │   ├── market-prices.json     # Base item values
│   │   ├── trading-ratios.json    # Exchange rates
│   │   └── shop-configs.json      # NPC shop inventories
│   └── Services/
│       └── EconomyDataService.cs  # Economy data loading

Game.Shop/
├── Data/
│   ├── json/
│   │   ├── shop-types.json        # Different shop configurations
│   │   └── customer-behavior.json # AI behavior patterns
│   └── Services/
│       └── ShopDataService.cs     # Shop-specific data loading
```

**Benefits**:
- Each domain is completely autonomous
- No cross-domain data coupling
- Domain experts can modify their data independently

---

## 🏗️ Technical Implementation

### 1. Shared Infrastructure in Game.Core
```
Game.Core/
├── Data/                          # New folder for data infrastructure
│   ├── Interfaces/
│   │   ├── IDataLoader.cs         # Generic data loading contract
│   │   ├── IDataCache.cs          # Caching strategy interface  
│   │   └── IDataValidator.cs      # JSON validation interface
│   ├── Services/
│   │   ├── JsonDataLoader.cs      # JSON file loading implementation
│   │   ├── DataCacheService.cs    # Memory/disk caching
│   │   └── DataValidationService.cs # Schema validation
│   ├── Models/
│   │   ├── DataLoadResult.cs      # Success/error result wrapper
│   │   └── DataPath.cs            # File path resolution
│   └── Extensions/
│       └── DataServiceRegistration.cs # DI container setup
```

### 2. Domain-Specific Implementation Pattern

Each domain follows this consistent structure:

```
Game.{Domain}/
├── Data/
│   ├── json/                      # Domain-specific JSON files
│   │   ├── {domain}-config.json   # Main configuration
│   │   └── ...                    # Additional JSON files as needed
│   ├── Services/
│   │   └── {Domain}DataService.cs # Domain data loading service
│   ├── {Legacy}Factory.cs         # Updated to use JSON data
│   └── {Legacy}Configuration.cs   # Replaced with JSON loading
├── Models/                        # Domain models (unchanged)
├── Systems/                       # Domain systems (unchanged)
└── Extensions/
    └── ServiceRegistration.cs     # Updated DI registration
```

### 3. Example: Game.Items Domain Implementation

#### Game.Items/Data/Services/ItemDataService.cs
```csharp
public class ItemDataService
{
    private readonly IDataLoader<MaterialDataSet> _materialLoader;
    private readonly IDataLoader<WeaponDataSet> _weaponLoader;
    private readonly ILogger<ItemDataService> _logger;
    
    public ItemDataService(IDataLoader<MaterialDataSet> materialLoader, 
                          IDataLoader<WeaponDataSet> weaponLoader,
                          ILogger<ItemDataService> logger)
    {
        _materialLoader = materialLoader;
        _weaponLoader = weaponLoader;
        _logger = logger;
    }
    
    public async Task<MaterialConfig> GetMaterialConfigAsync(string materialId)
    {
        var dataPath = Path.Combine("Data", "json", "materials.json");
        var result = await _materialLoader.LoadAsync(dataPath);
        
        if (!result.IsSuccess)
        {
            _logger.LogError("Failed to load materials: {Error}", result.Error);
            return GetDefaultMaterialConfig(materialId);
        }
        
        var material = result.Data.Materials.FirstOrDefault(m => m.Id == materialId);
        return material?.ToMaterialConfig() ?? throw new InvalidOperationException($"Material '{materialId}' not found");
    }
    
    private MaterialConfig GetDefaultMaterialConfig(string materialId)
    {
        // Fallback to hardcoded defaults for critical materials
        return materialId switch
        {
            "ore_iron" => ItemTypes.IronOre,
            "oak_wood" => ItemTypes.OakWood,
            _ => throw new InvalidOperationException($"No fallback for material '{materialId}'")
        };
    }
}
```

#### Game.Items/Data/json/materials.json
```json
{
  "version": "1.0",
  "lastModified": "2025-10-10T00:00:00Z",
  "materials": [
    {
      "id": "ore_iron",
      "name": "Iron Ore", 
      "description": "Common metal ore used in basic weapon and armor crafting.",
      "baseValue": 2,
      "category": "Metal",
      "qualityTier": "Common",
      "stackable": true,
      "maxStackSize": 999,
      "properties": {
        "meltingPoint": 1500,
        "hardness": 4
      }
    },
    {
      "id": "oak_wood",
      "name": "Oak Wood",
      "description": "Strong oak wood for weapon handles and shields.", 
      "baseValue": 3,
      "category": "Wood",
      "qualityTier": "Common",
      "stackable": true,
      "maxStackSize": 99
    }
  ]
}
```

### 4. Integration Pattern - Before & After

#### Before (Hardcoded in Domain):
```csharp
// Game.Items.Data.ItemTypes
public static MaterialConfig IronOre { get; } = new(
    ItemId: "material_ore_iron",
    Name: "Iron Ore", 
    Description: "Raw iron ore, can be smelted into ingots.",
    BaseValue: 5,
    Category: Category.Metal,
    Stackable: true,
    MaxStackSize: 99
);

// Game.Adventure.Data.EntityTypes  
public static EntityTypeConfig Goblin { get; } = new(
    Name: "Goblin",
    BaseHealth: 20,
    BaseDamage: 5,
    RetreatThreshold: 0f
);
```

#### After (JSON-Driven within Domain):
```csharp
// Game.Items.Data.Services.ItemDataService  
public class ItemDataService
{
    public async Task<MaterialConfig> GetMaterialConfigAsync(string materialId)
    {
        // Load from Game.Items/Data/json/materials.json
        var dataPath = GetDomainDataPath("materials.json");
        var result = await _dataLoader.LoadAsync(dataPath);
        return ConvertToMaterialConfig(result.Data, materialId);
    }
    
    private string GetDomainDataPath(string fileName)
    {
        return Path.Combine(GetDomainRoot(), "Data", "json", fileName);
    }
}

// Game.Adventure.Data.Services.EntityDataService
public class EntityDataService  
{
    public async Task<EntityTypeConfig> GetEntityConfigAsync(string entityId)
    {
        // Load from Game.Adventure/Data/json/entities.json
        var dataPath = GetDomainDataPath("entities.json");
        var result = await _dataLoader.LoadAsync(dataPath);
        return ConvertToEntityConfig(result.Data, entityId);
    }
}
```

### 5. Domain Independence Benefits

#### Clear Separation of Concerns
```
Game.Items/Data/json/           → Only item-related data
Game.Adventure/Data/json/       → Only combat/entity data  
Game.Crafting/Data/json/        → Only recipe data
Game.Economy/Data/json/         → Only economy/pricing data
Game.Shop/Data/json/            → Only shop behavior data
```

#### No Cross-Domain Dependencies
- Each domain loads only its own data
- No shared data files to manage
- Domain teams work independently
- Clear ownership and responsibility

#### Simplified Deployment
- Domain updates are isolated
- No coordination needed between domains
- Easy to version domain data separately
- Rollback affects only one domain

### 5. Development Tools & Workflow

1. **JSON Schema Validation**
   - Generate JSON schemas from C# models
   - VS Code extensions for validation
   - Build-time validation checks

2. **Hot Reload Support**
   - FileSystemWatcher for development mode
   - Automatic data refresh without restart
   - Change validation and rollback

3. **Data Migration Tools**
   - PowerShell scripts to export current hardcoded data
   - JSON formatting and organization
   - Verification tools to ensure data integrity

---

## 🚀 Implementation Timeline

### Week 1: Foundation in Game.Core
- [ ] Add data infrastructure to Game.Core/Data/
- [ ] Implement IDataLoader<T> and JsonDataLoader services
- [ ] Set up JSON schema validation utilities
- [ ] Create base data service patterns

### Week 2: Game.Items Domain Migration  
- [ ] Create Game.Items/Data/json/ folder structure
- [ ] Export existing material data to materials.json
- [ ] Implement ItemDataService within Game.Items domain
- [ ] Update ItemFactory to use domain data service
- [ ] Migrate loot table configurations

### Week 3: Game.Adventure Domain Migration
- [ ] Create Game.Adventure/Data/json/ folder structure
- [ ] Export entity configurations to entities.json
- [ ] Implement EntityDataService within Game.Adventure domain  
- [ ] Update EntityFactory to use domain data service
- [ ] Test combat system with JSON data

### Week 4: Game.Crafting Domain Migration
- [ ] Create Game.Crafting/Data/json/ folder structure
- [ ] Export recipe data to JSON files within domain
- [ ] Implement RecipeDataService within Game.Crafting domain
- [ ] Update recipe loading systems
- [ ] Test crafting system integration

### Week 5: Remaining Domains & Polish
- [ ] Migrate Game.Economy domain data
- [ ] Migrate Game.Shop domain data  
- [ ] Performance optimization and caching
- [ ] Error handling and recovery within each domain
- [ ] Documentation and domain-specific examples

---

## 🎁 Additional Benefits

### 1. **Domain Autonomy**
- Each domain team owns their data completely
- No coordination needed for data changes
- Clear boundaries and responsibilities
- Independent deployment and versioning

### 2. **Modding Support Foundation**
- Domain-specific JSON override capabilities
- Community content creation per domain
- Easy expansion pack distribution by domain
- No cross-domain conflicts in mods

### 3. **Localization Ready**
- Domain-specific name/description separation
- Multi-language JSON file support per domain
- Regional content variations by domain
- No shared localization dependencies

### 4. **Analytics & Balancing**
- Domain-specific A/B testing configurations
- Isolated data collection and adjustment
- Domain-focused balancing without side effects
- Independent seasonal event content per domain

### 5. **Development Efficiency**
- Domain experts work independently
- Faster iteration cycles within domains
- Reduced build times for domain-specific changes
- Clear ownership reduces coordination overhead

---

## 🔧 Implementation Notes

### Domain Data Loading Strategy
- **Startup**: Each domain loads its critical data independently
- **Lazy Loading**: Domain-specific on-demand loading  
- **Caching**: Per-domain memory cache with TTL
- **Fallbacks**: Domain-specific embedded defaults

### Performance Considerations
- Domain-specific data pre-compilation
- Independent background loading per domain
- Domain-focused memory pooling
- No cross-domain data loading dependencies

### Error Handling  
- Domain-specific graceful degradation
- Independent logging and debugging per domain
- Domain validation errors in development
- Per-domain production failsafes

### Data Governance
- Each domain owns its data schema
- Independent versioning per domain
- Domain-specific migration strategies  
- Clear data ownership and responsibility

This domain-driven approach ensures that each domain remains autonomous while sharing common JSON infrastructure, making the system more maintainable and allowing teams to work independently on their respective domains.
