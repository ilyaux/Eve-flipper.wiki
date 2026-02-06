# Industry Chain Optimizer

Analyze complete production chains and compare "buy ready" vs "produce yourself" with current market prices.

## Overview

The Industry Chain Optimizer helps you decide whether to:
- **Buy** a finished item from the market
- **Build** it yourself from raw materials

It recursively analyzes the entire production chain (ore → minerals → components → final product) and calculates the optimal cost at each step.

## How to Use

1. **Select an item** - Type the item name in the search box
   - Items with blueprints show a green "BP" badge
   - Items without blueprints (faction ships, etc.) show "No BP"

2. **Configure parameters:**
   | Parameter | Description | Default |
   |-----------|-------------|---------|
   | Runs | Number of production runs | 1 |
   | ME (0-10) | Material Efficiency of your blueprint | 10 |
   | TE (0-20) | Time Efficiency of your blueprint | 20 |
   | System | Manufacturing system (affects job cost) | Jita |
   | Facility Tax | Structure tax percentage | 0% |
   | Structure Bonus | Material reduction bonus (Raitaru: 1%) | 1% |

3. **Click "Analyze"** - The system will:
   - Fetch current market prices from Jita
   - Get system cost index from ESI
   - Build the material tree recursively
   - Calculate buy vs build at each node

## Understanding Results

### Summary Cards

| Metric | Description |
|--------|-------------|
| **Market Price** | Cost to buy the finished item from market |
| **Build Cost** | Total cost to build (materials + job costs) |
| **Savings** | How much you save by choosing the optimal path |
| **Job Cost** | Total manufacturing installation costs |

### Material Tree View

The tree shows each material with:
- **Quantity** needed
- **Buy price** (from market)
- **Build cost** (if buildable)
- **Decision badge:**
  - 🟢 **BUILD** - Cheaper to manufacture
  - 🔵 **BUY** - Cheaper to purchase
  - ⚫ **BASE** - Raw material, must be purchased

### Shopping List

A flattened list of all materials you need to buy, sorted by total cost:
- Item name and quantity
- Unit price and total price
- Volume (for cargo planning)

## Job Cost Calculation

Manufacturing job cost is calculated as:

```
Job Cost = EIV × System Cost Index × (1 + Facility Tax)
```

Where:
- **EIV** (Estimated Item Value) = Sum of adjusted_price × quantity for all materials
- **System Cost Index** = Activity index from ESI (varies by system activity)
- **Facility Tax** = Structure tax (typically 0-10%)

## Tips

1. **Check ME/TE first** - Higher ME dramatically reduces material costs
2. **Low activity systems** - Have lower cost indices (0.1% vs 20%+ in trade hubs)
3. **Structure bonuses** - Engineering complexes give 1-4.2% material reduction
4. **Deep chains** - Capital ships have many intermediate components - each level compounds savings

## Execution Plan Integration

From the Shopping List, click the **📊** button on any material to open the Execution Plan:
- See actual fill price for the quantity you need
- Check if the order book has enough depth
- Estimate slippage for large material purchases

See [[Execution Plan]] for details.

## Limitations

- **Faction/Pirate ships** — Cannot be manufactured (no blueprint)
- **T2 items** — Invention not yet supported
- **Reactions** — Moon goo reactions partially supported
- **Price accuracy** — Uses Jita sell orders, actual prices may vary

## API Endpoints

| Endpoint | Description |
|----------|-------------|
| `POST /api/industry/analyze` | Analyze production chain (NDJSON streaming) |
| `GET /api/industry/search?q=` | Search buildable items |
| `GET /api/industry/systems` | Get all systems with cost indices |
| `GET /api/industry/status` | Debug: check loaded blueprints count |

## Example

Analyzing a **Drake** (Caldari Battlecruiser):

1. Drake requires: Tritanium, Pyerite, Mexallon, Isogen, Nocxium, Zydrine, Megacyte
2. With ME 10 blueprint in a low-index system:
   - Market price: ~85M ISK
   - Build cost: ~72M ISK
   - Savings: ~13M ISK (15%)

The tool automatically handles all calculations and shows you exactly which materials to buy.
