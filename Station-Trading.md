# Station Trading

Station Trading is a strategy where you place **buy orders** and **sell orders** on the same station. You profit from the spread between the best buy price and the best sell price, minus broker fees and taxes.

EVE Flipper's Station Trading Pro module provides EVE Guru-style analytics to help you find the most profitable opportunities while avoiding scams.

## How It Works

1. You **place a buy order** at the highest current buy price + 0.01 ISK
2. Someone sells to your order — you now own the item
3. You **place a sell order** at the lowest current sell price - 0.01 ISK
4. Someone buys from your order — you collect the profit

**Your profit** = Sell price - Buy price - Broker fees - Sales tax

## Presets

Station Trading supports **presets** — saved configurations that you can quickly switch between.

| Preset | Description |
|--------|-------------|
| **Normal** | Balanced filters for everyday use |
| **Aggressive** | Lower thresholds — more results, higher risk |
| **Custom** | Create your own with any combination of filters |

### Managing Presets
- Click the **preset dropdown** above the parameters panel
- **Create** — Set your filters, then "Save as preset"
- **Apply** — Select a preset to instantly load its parameters
- **Delete** — Remove presets you no longer need
- **Import / Export** — Share presets as JSON files

Presets are **tab-aware** — Station Trading presets don't interfere with Radius or Region presets. Your active preset is remembered across page reloads.

## Using Station Trading Pro

### 1. Select a Station

- Choose a specific station from the dropdown, or
- Select "All stations" to scan the entire region, or
- Set a **radius** to scan stations within N jumps

**Tip:** Major trade hubs like Jita 4-4, Amarr VIII, Dodixie, Rens have the most volume.

### 2. Configure Filters

#### Profit Filters (expanded by default)
| Filter | Description | Recommended |
|--------|-------------|-------------|
| **Min Profit/Unit** | Minimum ISK profit per item | 100,000+ for low effort |
| **Min Daily Volume** | Filter out illiquid items | 5+ |
| **Min Demand/Day** | Historical sales per day | 1+ |

#### Risk Profile (collapsed)
| Filter | Description | Recommended |
|--------|-------------|-------------|
| **Period (days)** | Historical analysis window | 90 |
| **Min Period ROI** | Minimum historical profitability | 15%+ |
| **Max DRVI** | Maximum daily range volatility | 25% |
| **Max SDS** | Maximum scam score | 50 |

#### B v S & Limits (collapsed)
| Filter | Description | Recommended |
|--------|-------------|-------------|
| **B v S Min** | Minimum buy/sell ratio | 0.5 |
| **B v S Max** | Maximum buy/sell ratio | 2.0 |
| **Limit Buy to P.Low** | Don't buy above historical low +10% | Optional |
| **Flag Extreme Prices** | Mark unusual prices | Enabled |

### 3. Understanding Results

Results are sorted by **CTS (Composite Trading Score)** by default — a weighted score combining profitability, liquidity, and risk.

#### Key Columns

| Column | Description |
|--------|-------------|
| **CTS** | Overall quality score (0-100). Green = good, Red = risky |
| **Profit/Unit** | ISK profit per single item after fees |
| **Expected Profit/Unit** | Slippage-aware estimate from current book depth |
| **Margin %** | Profit as percentage of investment |
| **P.ROI %** | SpreadROI — realistic spread profitability (90 days) |
| **Buy/Day** | Average daily volume (demand) |
| **B v S** | Buy vs Sell ratio (>1 = more buyers) |
| **D.O.S.** | Days of Supply (lower = faster turnover) |
| **SDS** | Scam Detection Score (lower = safer) |

> **Note:** Station scan has two backend caps for performance:
> 1) enrichment working set cap (`5000`) and
> 2) final returned rows cap (`1500`, top by CTS).

#### Risk Indicators

- 🚨 **Red flag** — High risk (SDS ≥ 50). The order may be a scam.
- ⚠️ **Yellow flag** — Extreme price deviation from historical average.

## Fee Calculation

EVE Flipper supports two fee modes:

1) **Unified fees** (`broker_fee` + `sales_tax_percent`)  
2) **Split fees per side** (`buy_*` / `sell_*`) for more realistic maker modeling

Unified default example:

| Fee | Default | Description |
|-----|---------|-------------|
| **Broker Fee** | 3% | Charged when placing orders (both buy and sell) |
| **Sales Tax** | 8% | Charged when your sell order fills |

**Net Profit Formula:**
```
Sell Revenue = Sell Price × (1 - Sales Tax) × (1 - Broker Fee)
Buy Cost = Buy Price × (1 + Broker Fee)
Profit = Sell Revenue - Buy Cost
```

When execution simulation is enabled, EVE Flipper also computes a slippage-aware expected path:

```
Expected Profit = (Expected Sell Price after tax) - (Expected Buy Price with fees)
```

This helps distinguish theoretical spread from realistically executable spread.

## Tips for Success

### Do's
- ✅ Focus on items with high **B v S Ratio** (>1.0 = more buyers than sellers)
- ✅ Check **Daily Volume** — you want items that actually trade
- ✅ Start with low **D.O.S.** items — your capital won't be locked for long
- ✅ Use the **CTS score** to prioritize your research

### Don'ts
- ❌ Don't trust items with **SDS ≥ 50** without manual verification
- ❌ Avoid items with **PVI > 30%** — prices are too volatile
- ❌ Skip items with **B v S < 0.3** — more sellers than buyers means competition

## Player Structures

Station Trading supports **player-owned structures** (Citadels, Engineering Complexes, etc.) in addition to NPC stations:

- Toggle **"Include Structures"** to scan player structures alongside NPC stations
- Requires [[EVE SSO Login]] — structures are discovered via your character's market orders in the region
- Structure names are resolved via ESI with auth token
- In radius/all-stations modes, structure scope is expanded to systems in scan scope (not only preloaded IDs)
- When disabled, structure rows are excluded backend-side even if a structure station ID was selected earlier

> **Tip:** Major trade hubs like the Tranquility Trading Tower (TTT) in Perimeter are player structures. Enable this toggle to include them.

## Execution Plan Integration

Click the **📊** button on any result row to open the **Station Execution Calculator**:

- Limit order fill simulation at current bid/ask
- Broker fee and sales tax applied to profit calculation
- When history is available: Kyle's λ (linear impact), η (sqrt impact), n* (TWAP slices)
- Execution request uses the row's own region/system identifiers in multi-region radius scans

See [[Execution Plan]] for details.

## Undercut Monitor

If you're logged in ([[EVE SSO Login]]), your **active orders** are compared to station results. Click an order on the [[Character Popup]] to see:
- Your position (#1, #2, etc.)
- Competitors at each price level
- Suggested penny-undercut price

## See Also

- [[Metrics Reference]] — Detailed explanation of all metrics
- [[Scam Detection]] — How SDS identifies risky orders
- [[Character Popup]] — Undercut Monitor and P&L
