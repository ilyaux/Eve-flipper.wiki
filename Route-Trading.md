# Route Trading

Route Trading (Route Builder) finds **multi-hop trade routes** — sequences of buy/sell opportunities along a path. Instead of single trades, you chain multiple trades together for maximum efficiency.

Latest behavior: route search is **not limited to the starting system's region**. Cross-region route opportunities are included when profitable and reachable.

## How It Works

1. You specify a **starting system**
2. The scanner uses **beam search** to explore possible routes
3. For each hop, it finds the best items to trade
4. It optimizes for **total profit** or **profit per jump**

## Why Multi-Hop Routes?

Single trades:
```
Jita → Buy Item A → Amarr → Sell Item A = 10M profit
```

Multi-hop route:
```
Jita → Buy Item A → Perimeter → Sell A, Buy B → Urlen → Sell B, Buy C → Amarr → Sell C = 35M profit
```

**Same distance, 3.5× more profit!**

## Using Route Builder

### Step 1: Select Start System

Enter your starting location. The route will begin here.

### Step 2: Configure Route Parameters

| Parameter | Description | Recommended |
|-----------|-------------|-------------|
| **Min Hops** | Minimum route length | 2 |
| **Max Hops** | Maximum route length | 5-7 |
| **Cargo Capacity** | Your ship's cargo | Ship dependent |
| **Min Margin %** | Per-trade minimum margin | 5% |
| **Min Route Security** | Minimum security rating for route (0.45 = highsec only) | 0.45 |

### Step 3: Run Route Search

Click **"Find Routes"** to start. The algorithm will:
1. Explore outward from your starting system
2. At each station, find profitable trades
3. Build route chains using beam search
4. Return the most profitable routes found

## Understanding Results

### Route View

Each route shows:
```
Route #1: Jita → Perimeter → Urlen → Amarr
Total Profit: 45,000,000 ISK
Total Jumps: 47
Profit/Jump: 957,447 ISK
```

### Hop Details

| Column | Description |
|--------|-------------|
| **From → To** | Station pair (full station names resolved) |
| **Item** | What to trade |
| **Buy/Sell** | Prices (broker fees included) |
| **Profit** | This leg's profit after all fees |
| **Jumps** | Distance between stations |

### Sorting Routes

- **Total Profit** — Maximum ISK per complete run
- **Profit/Jump** — Best ISK efficiency
- **Hops** — Shortest routes first

## Route Algorithm

EVE Flipper uses **beam search** for route optimization:

1. **Start** at home system
2. **Expand** to neighboring stations with trades
3. **Keep** top N most promising routes (beam width)
4. **Repeat** until max hops reached
5. **Return** best complete routes

This balances computation time with route quality.

## Example Route

```
Route: Jita → Perimeter → Urlen → Amarr
═══════════════════════════════════════

Hop 1: Jita 4-4 → Perimeter TTT
  Item: Tritanium
  Buy: 5.50 ISK × 1,000,000 = 5.5M
  Sell: 5.75 ISK × 1,000,000 = 5.75M
  Profit: 250K ISK (1 jump)

Hop 2: Perimeter TTT → Urlen Station
  Item: Pyerite
  Buy: 8.00 ISK × 500,000 = 4M
  Sell: 8.80 ISK × 500,000 = 4.4M
  Profit: 400K ISK (3 jumps)

Hop 3: Urlen Station → Amarr VIII
  Item: Mexallon
  Buy: 65.00 ISK × 50,000 = 3.25M
  Sell: 75.00 ISK × 50,000 = 3.75M
  Profit: 500K ISK (43 jumps)

═══════════════════════════════════════
Total Profit: 1,150,000 ISK
Total Jumps: 47
Profit/Jump: 24,468 ISK
```

## Cargo Management

### Single-Item Routes
Each hop trades one item. Simpler but may underutilize cargo.

### Mixed Cargo (Advanced)
Manually combine opportunities from multiple routes:
1. Run route finder
2. Note items at each stop
3. Plan cargo to maximize each leg

## Ship Selection

| Route Type | Ship | Reason |
|------------|------|--------|
| **Short (2-3 hops)** | Industrial | Quick trips |
| **Medium (4-5 hops)** | Deep Space Transport | Balance |
| **Long (6+ hops)** | Blockade Runner | Speed matters |
| **High-value** | Blockade Runner | Safety |

## Tips for Route Trading

### Do's ✅

- **Start with shorter routes** — Test the system
- **Verify first hop** — Confirm prices before committing
- **Plan return trips** — Don't fly empty
- **Time your runs** — Market changes throughout the day

### Don'ts ❌

- **Don't over-optimize** — Perfect is enemy of good
- **Don't ignore travel time** — 10 hops takes real time
- **Don't forget fuel** — For jump-capable ships
- **Don't assume static prices** — Markets move

## Advanced: Circular Routes

The most efficient haulers create **circular routes**:

```
Jita → Trade A → Amarr → Trade B → Dodixie → Trade C → Jita
```

Benefits:
- Never fly empty
- Predictable schedule
- Learn the route market patterns

## Profit Considerations

### Per-Run Profit
```
Total Profit = Σ (Each Hop Profit) - Travel Costs
```

### Hourly Profit
```
ISK/Hour = Total Profit / (Travel Time + Trading Time)
```

**Example:**
- Route profit: 50M ISK
- 50 jumps × 30 sec = 25 minutes travel
- Trading time: 10 minutes
- ISK/Hour: 50M / 0.58 hours = ~86M ISK/hour

## History

Route results are automatically saved to [[Scan History]]. You can reload past routes from the history panel — both the route parameters and the full waypoint data are restored.

## Execution Plan

Click the **📊** button on any hop to open the Execution Plan for that leg. See [[Execution Plan]] for details on fill price simulation, slippage, and volume depth.

## See Also

- [[Radius Scan]] — Single-hop trading
- [[Region Arbitrage]] — Long-distance trading
- [[Station Trading]] — No-travel trading
- [[Execution Plan]] — Fill price and slippage analysis
