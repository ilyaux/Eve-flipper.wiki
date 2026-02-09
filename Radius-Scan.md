# Radius Scan

Radius Scan is the core trading tool in EVE Flipper. It finds profitable **buy-low, sell-high** opportunities within a configurable jump radius from your current location.

## How It Works

1. You specify a **home system** (e.g., Jita)
2. The scanner fetches all market orders within your **buy radius** and **sell radius**
3. It finds items where:
   - You can **buy** at a low price in one station
   - You can **sell** at a higher price in another station
   - The **profit** exceeds your minimum margin after taxes

## Using Radius Scan

### Step 1: Enter Your Location

Type your current system name in the search box. The autocomplete will help you find the correct system.

**Popular trade hubs:**
- Jita (The Forge) — Largest market
- Amarr (Domain) — Second largest
- Dodixie (Sinq Laison) — Gallente hub
- Rens (Heimatar) — Minmatar hub
- Hek (Metropolis) — Secondary Minmatar

### Step 2: Set Your Ship Capacity

Enter your ship's cargo capacity in m³. This determines how many units of each item you can transport.

**Common cargo ships:**
| Ship | Cargo (m³) |
|------|------------|
| Venture | 50 |
| Sunesis | 400 |
| Nereus | 2,700 |
| Epithal | 4,000 |
| Iteron Mark V | 5,800 |
| Bestower | 6,000 |
| Mammoth | 5,500 |
| Tayra | 5,000 |
| Badger | 3,500 |

**With cargo expanders:**
| Ship | Expanded Cargo |
|------|----------------|
| Iteron Mark V | ~24,000 |
| Tayra | ~22,000 |
| Bestower | ~21,000 |

### Step 3: Configure Jump Radius

| Parameter | Description | Recommended |
|-----------|-------------|-------------|
| **Buy Radius** | How far to travel to buy items | 2-5 jumps |
| **Sell Radius** | How far to travel to sell items | 2-5 jumps |

**Tips:**
- **Radius 0** = Same station only (station trading)
- **Small radius (1-3)** = Faster trips, less competition
- **Large radius (5-10)** = More opportunities, longer trips

### Step 4: Set Profit Filters

| Filter | Description | Recommended |
|--------|-------------|-------------|
| **Min Margin %** | Minimum profit percentage | 5-10% |
| **Sales Tax %** | Your sales tax rate | 8% (default) |
| **Min Daily Volume** | Filter illiquid items | 10+ |

### Step 5: Scan!

Click **"Scan"** and wait for results. The scanner will:
1. Fetch market orders from ESI for all regions in your radius
2. Perform a **full sell x buy crossjoin** with **location dedup** — collapsing orders to best price per location for maximum speed
3. Calculate routes between stations using BFS pathfinding
4. Enrich results with market history (daily volume, price trends, competitors)
5. Compute profits after taxes and sort by profitability

All matching results are returned (up to a safety cap of 5,000).

## Understanding Results

### Columns Explained

| Column | Description |
|--------|-------------|
| **Item** | Item name (click to view on market) |
| **Buy Price** | Price to buy at source station |
| **Sell Price** | Price to sell at destination |
| **Profit** | Total profit for max units |
| **Margin %** | Profit percentage after fees |
| **Units** | How many fit in your cargo |
| **Buy → Sell** | Station names |
| **Jumps** | Total jumps (buy + sell legs) |
| **Volume** | Daily market volume |
| **Daily Profit** | Estimated daily profit accounting for competitors (harmonic share model) |
| **Velocity** | How quickly the item sells (turnover indicator) |
| **Competitors** | Number of buy/sell competitors at each station |

### Sorting Options

- **Profit** — Total ISK profit (default)
- **Margin %** — Best percentage return
- **Profit/Jump** — ISK efficiency per jump
- **Volume** — Most traded items

> **Pro Tip:** Sort by **Profit/Jump** for the best ISK per time spent!

## Profit Calculation

EVE Flipper calculates net profit after all fees:

```
Buy Cost = Buy Price × Units × (1 + Broker Fee)
Sell Revenue = Sell Price × Units × (1 - Sales Tax) × (1 - Broker Fee)
Profit = Sell Revenue - Buy Cost
Margin % = (Profit / Buy Cost) × 100
```

**Default fees:**
- Broker Fee: 3% (on buy and sell orders)
- Sales Tax: 8% (on sell only)

## Tips for Success

### Do's ✅

- **Check daily volume** — Items that don't trade won't sell
- **Verify prices in-game** — Market can change between scan and purchase
- **Start small** — Test with cheap items first
- **Use Profit/Jump** — Time is ISK

### Don'ts ❌

- **Don't ignore volume** — High profit on 0.1 volume/day = stuck inventory
- **Don't overload** — Leave cargo space for emergencies
- **Don't trust outliers** — 500% margin often means bad data or scam

## Example Workflow

1. **Dock in Jita 4-4**
2. **Scan** with Buy Radius: 0, Sell Radius: 5
3. **Find** Tritanium: Buy 1M @ 5.50, Sell in Perimeter @ 5.75
4. **Calculate**: 1M × 0.25 ISK = 250,000 ISK profit (minus fees)
5. **Execute**: Buy in Jita, haul to Perimeter, sell
6. **Repeat**

## See Also

- [[Station Trading]] — Same-station trading (no hauling)
- [[Region Arbitrage]] — Cross-region opportunities
- [[Route Trading]] — Multi-hop routes
- [[Metrics Reference]] — Understanding the numbers
