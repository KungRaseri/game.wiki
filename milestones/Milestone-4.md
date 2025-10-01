# Fantasy Shop Keeper - Milestone 4: Shop Management & Customer System

## 🎯 Milestone Overview

**Status**: 📋 **READY FOR DEVELOPMENT**  
**Focus**: Complete shop operations, customer AI, and economic simulation  
**Build Upon**: Milestones 1-3 providing combat, inventory, and item systems  
**Prerequisites**: Milestone 3 crafting system completion required

### 🎮 Player Experience Goals
- **Shop Management**: Intuitive interface for displaying and selling crafted items
- **Customer Interaction**: Diverse customer personalities with realistic purchasing behavior
- **Economic Strategy**: Dynamic pricing, profit optimization, and market simulation
- **Business Growth**: Shop expansion, reputation systems, and customer loyalty
- **Revenue Generation**: Gold income to fund adventurer equipment and upgrades

### 🏗️ Core Systems Integration
This milestone transforms collected materials and crafted items into a thriving business, completing the core game loop: Adventure → Collect → Craft → **Sell** → Reinvest.

---

## 📋 Detailed System Specifications

### 🏪 Shop Management System

#### **Shop Display Architecture**
```
Shop Management Components:
├── ShopDisplay (main display area with configurable slots)
├── ShopItem (individual item with pricing and positioning)
├── ShopLayout (aesthetic customization and organization)
├── ShopInventory (bridge between crafted items and shop display)
└── ShopManager (central coordination and business logic)
```

**Core Shop Features:**
- **Display Slots**: Starting with 6 configurable display positions
- **Item Positioning**: Drag-and-drop interface for optimal item placement
- **Pricing Control**: Manual pricing with profit margin suggestions
- **Stock Management**: Automatic restocking from crafted item inventory
- **Shop Aesthetics**: Customizable layout, lighting, and decorations

**Shop Expansion System:**
- **Display Expansion**: Purchase additional display slots with gold
- **Storage Upgrade**: Increase shop inventory capacity
- **Aesthetic Improvements**: Enhance shop appearance to attract customers
- **Location Upgrades**: Move to better locations with higher customer traffic

#### **Shop Economics Engine**
```
Economic Components:
├── PricingEngine (dynamic pricing algorithms)
├── MarketSimulator (supply/demand simulation)
├── ReputationSystem (customer satisfaction tracking)
├── CompetitionModel (AI competitor shops)
└── SeasonalEffects (time-based demand fluctuations)
```

**Pricing Strategies:**
- **Cost-Plus Pricing**: Automatic markup based on material costs
- **Market-Based Pricing**: Dynamic pricing based on demand and competition
- **Premium Positioning**: Higher prices for rare/quality items
- **Volume Discounts**: Bulk purchase incentives for repeat customers
- **Clearance Sales**: Automated discounting for slow-moving inventory

### 👥 Customer System

#### **Customer AI Framework**
```
Customer Types:
├── NoviceAdventurer (low budget, basic equipment needs)
├── VeteranAdventurer (moderate budget, quality-focused)
├── NoblePatron (high budget, luxury item preference)
├── MerchantTrader (bulk purchases, resale focused)
└── CasualTownsperson (random purchases, price-sensitive)
```

**Customer Personality Traits:**
- **Budget Range**: Determines maximum spending capacity
- **Quality Preference**: Willingness to pay premium for higher quality
- **Item Type Focus**: Preferred categories (weapons, armor, consumables)
- **Negotiation Style**: Haggling behavior and price sensitivity
- **Loyalty Factor**: Repeat customer likelihood and reputation impact

#### **Purchase Decision AI**
```
Decision Process:
1. Enter Shop → Browse Available Items
2. Evaluate Interest → Check item type preferences
3. Price Assessment → Compare to budget and perceived value
4. Quality Analysis → Factor in quality tier vs. price
5. Negotiation Phase → Attempt price reduction (if applicable)
6. Purchase Decision → Buy, leave, or request different items
7. Satisfaction Update → Impact on shop reputation
```

**Customer Interaction Features:**
- **Visual Browsing**: Customers examine displayed items with animations
- **Speech Bubbles**: Thought processes and reactions to items/prices
- **Negotiation Dialogue**: Simple haggling system for certain customers
- **Purchase Confirmation**: Clear transaction feedback with gold exchange
- **Satisfaction Indicators**: Visual feedback on customer happiness

### 💰 Economic Simulation

#### **Market Dynamics**
```
Market Factors:
├── Supply Tracking (item availability across all shops)
├── Demand Simulation (customer need patterns)
├── Competition Analysis (AI shop pricing and inventory)
├── Seasonal Events (holiday demand spikes)
└── Economic Cycles (boom/bust periods affecting budgets)
```

**Dynamic Pricing Factors:**
- **Item Rarity**: Rare materials/items command premium prices
- **Quality Tier**: Higher quality multiplies base value
- **Market Saturation**: Oversupply reduces optimal pricing
- **Customer Demographics**: Wealthy areas support higher prices
- **Shop Reputation**: Better reputation enables premium pricing

#### **Revenue Optimization Tools**
```
Business Analytics:
├── Sales Dashboard (real-time revenue tracking)
├── Profit Analysis (margin tracking by item type)
├── Customer Analytics (purchasing pattern analysis)
├── Inventory Turnover (stock movement efficiency)
└── Market Opportunity (gap analysis for high-demand items)
```

**Performance Metrics:**
- **Daily Revenue**: Gold earned from sales
- **Profit Margin**: Percentage markup achieved
- **Customer Satisfaction**: Average happiness rating
- **Inventory Turnover**: Days to sell average item
- **Market Share**: Percentage of area customer traffic

---

## 🎨 User Interface Design

### 📱 UI Components Specification

#### **Shop Layout Manager (`ShopLayout.tscn`)**
**Purpose**: Main shop management interface with drag-and-drop functionality

**Layout Design:**
```
ShopLayoutManager:
├── Shop View (3D/isometric shop visualization)
│   ├── Display Cases (6 configurable item slots)
│   ├── Customer Areas (waiting and browsing zones)
│   ├── Decoration Slots (aesthetic customization)
│   └── Lighting Controls (ambiance adjustment)
├── Control Panel
│   ├── Item Inventory (crafted items available for sale)
│   ├── Pricing Tools (cost analysis and margin calculation)
│   ├── Shop Stats (real-time performance metrics)
│   └── Customer Queue (waiting customer information)
└── Action Bar
    ├── Stock Items Button (add items to display)
    ├── Price All Button (batch pricing tools)
    ├── Shop Settings (hours, policies, automation)
    └── Business Reports (detailed analytics)
```

**Interaction Features:**
- **Drag-and-Drop Stocking**: Intuitive item placement on display cases
- **Real-Time Preview**: Immediate visual feedback for layout changes
- **Price Adjustment**: Quick pricing controls with profit margin display
- **Customer Observation**: Watch customers browse and make decisions

#### **Customer Interaction Panel (`CustomerInteraction.tscn`)**
**Purpose**: Interface for direct customer communication and transaction management

**Interaction Elements:**
```
CustomerInteractionPanel:
├── Customer Avatar (visual representation with status indicators)
├── Dialogue System
│   ├── Customer Thoughts/Reactions (speech bubbles)
│   ├── Price Negotiation (haggling interface)
│   ├── Item Questions (customer inquiries about products)
│   └── Satisfaction Feedback (post-purchase reactions)
├── Transaction Window
│   ├── Item Selection (what customer is considering)
│   ├── Price Display (current asking price vs. customer offer)
│   ├── Payment Processing (gold exchange visualization)
│   └── Receipt Generation (transaction confirmation)
└── Customer Profile
    ├── Customer Type (adventurer, noble, etc.)
    ├── Budget Range (spending capacity indicator)
    ├── Preferences (item type and quality preferences)
    └── Loyalty Level (repeat customer status)
```

#### **Sales Dashboard (`SalesDashboard.tscn`)**
**Purpose**: Comprehensive business analytics and performance tracking

**Analytics Display:**
```
SalesDashboard:
├── Revenue Tracking
│   ├── Daily Sales Chart (hour-by-hour breakdown)
│   ├── Weekly Trends (7-day performance comparison)
│   ├── Monthly Summary (long-term growth tracking)
│   └── Profit Margin Analysis (markup efficiency by item)
├── Customer Analytics
│   ├── Customer Type Distribution (demographics pie chart)
│   ├── Satisfaction Ratings (happiness trend over time)
│   ├── Repeat Customer Rate (loyalty metrics)
│   └── Average Transaction Value (spending patterns)
├── Inventory Performance
│   ├── Top Selling Items (best performers by revenue)
│   ├── Slow Movers (items needing price adjustment)
│   ├── Stock Turnover (inventory efficiency metrics)
│   └── Restock Recommendations (optimal inventory planning)
└── Market Intelligence
    ├── Competition Analysis (comparative performance)
    ├── Market Demand Trends (customer need patterns)
    ├── Pricing Optimization (suggested price adjustments)
    └── Growth Opportunities (expansion recommendations)
```

#### **Shop Customization Studio (`ShopCustomization.tscn`)**
**Purpose**: Aesthetic and functional shop improvement interface

**Customization Options:**
```
ShopCustomizationStudio:
├── Layout Designer
│   ├── Floor Plan Editor (shop size and room arrangement)
│   ├── Display Case Options (different styles and sizes)
│   ├── Customer Flow Optimization (entrance and browsing paths)
│   └── Accessibility Features (clear navigation for all customers)
├── Aesthetic Controls
│   ├── Color Schemes (wall, floor, and accent colors)
│   ├── Lighting Options (warm/cool, bright/dim, accent lighting)
│   ├── Decoration Placement (art, plants, furniture)
│   └── Signage Design (shop name, promotional displays)
├── Functional Upgrades
│   ├── Security Systems (theft prevention, item protection)
│   ├── Comfort Features (seating, temperature control)
│   ├── Storage Solutions (additional inventory space)
│   └── Customer Services (information desk, special orders)
└── Preview System
    ├── 3D Visualization (real-time customization preview)
    ├── Cost Calculator (upgrade pricing and return on investment)
    ├── Customer Impact Prediction (expected satisfaction improvement)
    └── Undo/Redo System (easy experimentation with changes)
```

---

## 🔧 Technical Implementation Plan

### 📊 Data Models

#### **Shop Management Models**
```csharp
public record ShopDisplaySlot(
    int SlotId,
    Vector2 Position,
    ShopItem? CurrentItem,
    bool IsOccupied,
    DisplayCase CaseType
);

public class ShopManager
{
    public ShopLayout CurrentLayout { get; private set; }
    public List<ShopDisplaySlot> DisplaySlots { get; }
    public ShopInventory StockInventory { get; }
    public ReputationSystem Reputation { get; }
    public EconomicEngine Economics { get; }
    
    // Core shop operations
    public bool StockItem(Item item, int slotId, decimal price);
    public bool RemoveItem(int slotId);
    public decimal CalculateSuggestedPrice(Item item);
    public ShopPerformanceMetrics GetPerformanceReport();
    
    // Events
    public event Action<SaleTransaction>? ItemSold;
    public event Action<Customer>? CustomerEntered;
    public event Action<Customer, CustomerSatisfaction>? CustomerLeft;
}

public record SaleTransaction(
    Item ItemSold,
    decimal SalePrice,
    decimal ProfitMargin,
    Customer Buyer,
    DateTime TransactionTime,
    CustomerSatisfaction BuyerSatisfaction
);
```

#### **Customer AI Models**
```csharp
public class Customer
{
    public string CustomerId { get; }
    public CustomerType Type { get; }
    public CustomerPersonality Personality { get; }
    public Budget BudgetRange { get; }
    public ItemPreferences Preferences { get; }
    public ReputationLevel ShopLoyalty { get; }
    
    // AI decision making
    public CustomerInterest EvaluateItem(ShopItem item);
    public NegotiationOffer AttemptNegotiation(ShopItem item);
    public PurchaseDecision MakePurchaseDecision(ShopItem item);
    public CustomerSatisfaction RateTransaction(SaleTransaction transaction);
}

public enum CustomerType
{
    NoviceAdventurer,    // Low budget, basic needs
    VeteranAdventurer,   // Moderate budget, quality focused
    NoblePatron,         // High budget, luxury preference
    MerchantTrader,      // Bulk purchases, resale focused
    CasualTownsperson    // Random purchases, price sensitive
}

public record CustomerPersonality(
    float Pricesensitivity,        // 0.0 to 1.0 (higher = more price conscious)
    float QualityFocus,            // 0.0 to 1.0 (higher = prefers quality over price)
    float NegotiationTendency,     // 0.0 to 1.0 (higher = more likely to haggle)
    float LoyaltyPotential,        // 0.0 to 1.0 (higher = more likely to return)
    float ImpulsePurchasing        // 0.0 to 1.0 (higher = buys without much thought)
);

public record Budget(
    int MinSpendingPower,
    int MaxSpendingPower,
    int TypicalPurchaseRange
);
```

#### **Economic System Models**
```csharp
public class EconomicEngine
{
    public MarketSimulator MarketSim { get; }
    public PricingEngine PricingEngine { get; }
    public CompetitionTracker Competition { get; }
    
    // Market analysis
    public MarketDemand GetCurrentDemand(ItemType itemType);
    public decimal GetOptimalPrice(Item item, CustomerType targetCustomer);
    public MarketTrends AnalyzeTrends(TimeSpan period);
    
    // Competition simulation
    public List<CompetitorAction> SimulateCompetitorActions();
    public MarketPosition GetMarketPosition();
}

public record MarketDemand(
    ItemType ItemType,
    float DemandLevel,           // 0.0 to 2.0 (1.0 = normal demand)
    float PriceElasticity,       // Customer price sensitivity for this item
    int EstimatedDailyVolume,    // Projected sales volume
    QualityTier PreferredQuality // Most desired quality level
);

public record CompetitorAction(
    string CompetitorId,
    ActionType Action,           // PriceChange, NewStock, Promotion, etc.
    ItemType AffectedItemType,
    decimal ImpactOnMarket
);
```

### 🎮 Integration with Existing Systems

#### **Inventory System Integration**
```csharp
// Extend existing InventoryManager for shop functionality
public class ShopInventoryManager : InventoryManager
{
    private readonly Dictionary<string, ShopDisplaySlot> _displayedItems;
    
    public bool TransferToShop(Item item, int quantity, int displaySlot)
    {
        // Move crafted items from general inventory to shop display
        if (RemoveMaterials(item.ItemId, item.Quality, quantity) > 0)
        {
            return StockItemInSlot(item, displaySlot);
        }
        return false;
    }
    
    public void ProcessSale(SaleTransaction transaction)
    {
        // Remove sold item from display
        RemoveFromDisplay(transaction.ItemSold);
        
        // Add gold to shop treasury
        AddGold(transaction.SalePrice);
        
        // Update shop metrics
        UpdateShopMetrics(transaction);
    }
}
```

#### **Crafting System Integration** (Prerequisites)
```csharp
// Bridge between crafting output and shop input
public class CraftingToShopBridge
{
    public void OnItemCrafted(CraftingResult result)
    {
        if (result.Success && result.CreatedItem != null)
        {
            // Add crafted item to shop inventory
            ShopManager.AddToShopInventory(result.CreatedItem);
            
            // Calculate suggested retail price
            var suggestedPrice = CalculateRetailPrice(result.CreatedItem);
            PricingEngine.SetSuggestedPrice(result.CreatedItem.ItemId, suggestedPrice);
        }
    }
    
    private decimal CalculateRetailPrice(Item item)
    {
        // Calculate based on material costs + labor + profit margin
        var materialCost = CostCalculator.GetMaterialCost(item);
        var laborCost = CostCalculator.GetCraftingCost(item);
        var targetMargin = ShopManager.Economics.GetTargetMargin(item.ItemType);
        
        return (materialCost + laborCost) * (1 + targetMargin);
    }
}
```

#### **Event Flow Architecture**
```
Shop Operation Event Chain:

1. Item Crafted (CraftingSystem)
   ↓
2. Added to Shop Inventory (ShopInventoryManager)
   ↓
3. Player Stocks Item in Display (ShopManager)
   ↓
4. Customer Enters Shop (CustomerAI)
   ↓
5. Customer Evaluates Items (AI Decision Process)
   ↓
6. Purchase Transaction (SaleTransaction)
   ↓
7. Gold Added to Treasury (EconomicSystem)
   ↓
8. Shop Metrics Updated (AnalyticsSystem)
   ↓
9. UI Updates Across System (Event Propagation)
```

### 💾 Save System Integration

#### **Persistent Shop Data**
```csharp
public record ShopSaveData(
    // Shop layout and customization
    ShopLayoutSaveData Layout,
    List<ShopDisplaySlotSaveData> DisplaySlots,
    ShopCustomizationSaveData Aesthetics,
    
    // Business data
    decimal TreasuryGold,
    ShopReputationSaveData Reputation,
    List<SaleTransactionSaveData> TransactionHistory,
    ShopMetricsSaveData Metrics,
    
    // Customer relationships
    List<CustomerRelationshipSaveData> CustomerHistory,
    CustomerLoyaltyData LoyaltyProgram,
    
    // Economic state
    MarketConditionsSaveData MarketState,
    CompetitionDataSaveData CompetitorInfo,
    
    DateTime LastPlayed
);

public record CustomerRelationshipSaveData(
    string CustomerId,
    CustomerType Type,
    int VisitCount,
    decimal TotalSpent,
    CustomerSatisfaction AverageSatisfaction,
    DateTime LastVisit,
    List<string> PurchasedItems
);
```

---

## 🧪 Testing Strategy

### 📊 Test Coverage Requirements

#### **Customer AI Testing**
```csharp
// AI Behavior Testing
[Theory]
[InlineData(CustomerType.NoviceAdventurer, 50, true)]  // Low budget should accept reasonable prices
[InlineData(CustomerType.NoblePatron, 500, false)]    // High budget should buy expensive items
public void CustomerAI_PurchaseDecision_ReflectsCustomerType(CustomerType type, decimal itemPrice, bool shouldBuyBasicItem)

// Negotiation Testing
[Fact]
public void Customer_Negotiation_ReducesPriceWithinLimits()

// Market Response Testing
[Fact]
public void CustomerDemand_RespondsToMarketConditions()
```

#### **Economic System Testing**
```csharp
// Pricing Algorithm Testing
[Theory]
[InlineData(ItemType.Weapon, QualityTier.Common, 100)]
[InlineData(ItemType.Armor, QualityTier.Legendary, 1000)]
public void PricingEngine_CalculatesOptimalPrice_ForItemAndQuality(ItemType type, QualityTier quality, decimal expectedRange)

// Market Simulation Testing
[Fact]
public void MarketSimulator_SupplyAndDemand_AffectsPricing()

[Fact]
public void CompetitionModel_SimulatesRealisticMarketBehavior()
```

#### **Shop Management Testing**
```csharp
// Shop Operations Testing
[Fact]
public void ShopManager_StockItem_UpdatesDisplayCorrectly()

[Fact]
public void ShopManager_ProcessSale_UpdatesInventoryAndGold()

// Performance Metrics Testing
[Fact]
public void ShopMetrics_CalculateProfit_AccuratelyTracksMargins()

// Shop Customization Testing
[Fact]
public void ShopCustomization_ImprovesCustomerSatisfaction()
```

### 🎯 Quality Assurance Benchmarks

#### **Performance Requirements**
- **Customer AI**: < 50ms per customer decision cycle
- **Shop UI Updates**: < 16ms for 60fps responsiveness
- **Economic Calculations**: < 10ms for pricing updates
- **Save/Load Operations**: < 2s for complete shop state

#### **AI Behavior Standards**
- **Customer Realism**: Purchasing decisions feel natural and varied
- **Economic Balance**: No exploitative pricing strategies that break game balance
- **Market Simulation**: Believable supply/demand fluctuations
- **Customer Satisfaction**: Clear correlation between shop quality and customer happiness

---

## 📈 Success Metrics

### 🏆 Milestone Completion Criteria

#### **Core Functionality** (100% Required)
- [ ] **Shop Display System**: 6-slot display with drag-and-drop item management
- [ ] **Customer AI**: 5 customer types with distinct personalities and behaviors
- [ ] **Transaction Processing**: Complete buy/sell workflow with gold management
- [ ] **Economic Simulation**: Dynamic pricing based on supply/demand
- [ ] **Shop Customization**: Aesthetic and functional shop improvements

#### **Quality Standards** (100% Required)
- [ ] **Test Coverage**: 100% unit test coverage for all shop systems
- [ ] **AI Believability**: Customer behavior feels natural and varied
- [ ] **Economic Balance**: Sustainable game economy without exploitation
- [ ] **UI Polish**: Intuitive shop management interface
- [ ] **Performance**: All systems meet performance benchmarks

#### **User Experience Goals** (90% Target)
- [ ] **Strategic Depth**: Meaningful pricing and layout decisions
- [ ] **Customer Engagement**: Satisfying customer interaction and progression
- [ ] **Business Growth**: Clear shop improvement and expansion path
- [ ] **Economic Strategy**: Multiple viable approaches to profitability
- [ ] **Integration**: Seamless connection with crafting and inventory systems

### 📊 Validation Testing

#### **Business Simulation Scenarios**
1. **New Shop Setup**: Tutorial-like experience for first-time shop management
2. **Market Fluctuations**: Shop performance during economic changes
3. **Customer Relationship Building**: Long-term loyalty and reputation growth
4. **Competition Response**: Adaptation to AI competitor actions
5. **Expansion Planning**: Strategic growth and reinvestment decisions

#### **Economic Model Validation**
1. **Inflation Prevention**: Ensure economy doesn't break with extended play
2. **Profit Optimization**: Multiple paths to business success
3. **Market Equilibrium**: Supply/demand reaches stable states
4. **Price Discovery**: Customers respond appropriately to pricing changes
5. **Business Sustainability**: Long-term shop viability across all strategies

---

## 🚀 Implementation Phases

### 📅 Development Timeline

#### **Phase 1: Core Shop System (Week 1-2)**
- Implement ShopManager and ShopDisplaySlot systems
- Create basic shop layout with 6 configurable display slots
- Build drag-and-drop interface for item stocking
- Integration testing with existing inventory system

#### **Phase 2: Customer AI Foundation (Week 2-3)**
- Develop Customer class with 5 distinct customer types
- Implement basic AI decision-making for purchase evaluation
- Create CustomerPersonality and Budget systems
- Test AI behavior patterns and decision consistency

#### **Phase 3: Transaction System (Week 3-4)**
- Build complete buy/sell transaction workflow
- Implement gold management and treasury system
- Create transaction logging and receipt generation
- Develop customer satisfaction feedback system

#### **Phase 4: Economic Engine (Week 4-5)**
- Implement dynamic pricing based on supply/demand
- Create market simulation with competition modeling
- Build pricing optimization tools and suggestions
- Test economic balance and prevent exploitation

#### **Phase 5: Shop Customization (Week 5-6)**
- Develop shop layout customization tools
- Implement aesthetic improvement options
- Create customer traffic and satisfaction improvements
- Build expansion and upgrade systems

#### **Phase 6: Advanced Customer AI (Week 6-7)**
- Enhance customer AI with negotiation behaviors
- Implement customer loyalty and repeat visit systems
- Create seasonal and event-based demand fluctuations
- Test complex customer interaction scenarios

#### **Phase 7: Analytics & Business Intelligence (Week 7-8)**
- Build comprehensive sales dashboard
- Implement performance metrics and KPI tracking
- Create business optimization recommendations
- Develop competitive intelligence reporting

#### **Phase 8: UI Polish & Integration (Week 8-9)**
- Polish all shop management interfaces
- Implement visual feedback and animations
- Create tutorial and onboarding flow
- Comprehensive integration testing with all systems

#### **Phase 9: Testing & Balance (Week 9-10)**
- Complete test suite with 100% coverage
- Economic balance testing and tuning
- User experience testing and refinement
- Performance optimization and bug fixes

#### **Phase 10: Documentation & Completion (Week 10)**
- Complete technical documentation
- Create user guides and tooltips
- Final integration testing
- Milestone completion verification

---

## 🔗 Dependencies & Prerequisites

### ✅ Required Milestone Completions
- **Milestone 1**: Combat system provides adventurer equipment needs
- **Milestone 2**: Inventory system provides material and item storage
- **Milestone 3**: **MUST BE COMPLETE** - Crafting system provides items to sell

### 🔧 Technical Dependencies
- Enhanced UI framework for complex shop management interfaces
- AI pathfinding for customer movement in shop space
- Advanced animation system for customer behaviors and transactions
- Economic simulation engine for market modeling

### 📚 Design Dependencies
- Customer character art assets and animations
- Shop decoration and customization asset library
- UI design system for business management interfaces
- Audio assets for shop ambiance and transaction feedback

### ⚠️ Critical Blockers
- **Milestone 3 Completion**: Cannot implement shop without items to sell
- **Crafting Integration**: Shop economics depend on crafting cost calculations
- **Item System Stability**: All item types must be fully implemented and tested

---

## 📝 Implementation Notes

### 🎯 Design Philosophy
- **Accessibility**: Shop management should be intuitive for casual players
- **Depth**: Provide strategic complexity for players who want optimization
- **Progression**: Clear growth path from small shop to thriving business
- **Integration**: Seamless connection with all existing systems

### 🔄 Iteration Strategy
- **Rapid Prototyping**: Quick customer AI iterations to test behavior
- **Economic Modeling**: Extensive simulation testing before implementation
- **User Feedback**: Early testing of shop management interfaces
- **Balance Tuning**: Continuous adjustment of economic parameters

### 🚧 Risk Mitigation
- **AI Complexity**: Start with simple behaviors, add complexity gradually
- **Economic Balance**: Conservative initial parameters, tune based on data
- **Performance Scaling**: Plan for many simultaneous customers
- **Save System Impact**: Ensure shop data doesn't bloat save files

---

*This comprehensive plan ensures Milestone 4 delivers a complete, engaging shop management system that transforms the Fantasy Shop Keeper concept into a fully playable business simulation game, ready for final polish in Milestone 5.*
