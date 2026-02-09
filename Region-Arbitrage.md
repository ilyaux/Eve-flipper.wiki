# Region Arbitrage

Region Arbitrage (Multi-Region Scan) finds profitable opportunities across **entire regions**. Unlike Radius Scan which works within jump range, this mode compares prices between major trade hubs in different regions.

## How It Works

1. The scanner fetches market data from **all major regions**
2. It compares prices for the same item across regions
3. It finds items where:
   - Region A has low buy prices
   - Region B has high sell prices
   - The margin exceeds minimum after fees and travel

## When to Use Region Arbitrage

| Use Case | Example |
|----------|---------|
| **Long-haul trading** | Buy in Jita, sell in Amarr |
| **Regional price differences** | Faction items cheap in one region |
| **Large cargo ships** | Freighter or Jump Freighter runs |
| **Patient traders** | Don't mind long travel times |

## Using Region Arbitrage

### Step 1: Select Home Region

Choose your starting region. This is where you'll buy items.

### Target Region (Optional)

Set a **Target Region** to focus the scan on a specific destination. When set, the scanner only compares your home region against the target, significantly reducing scan time.

**Region search** supports:
- Typing a **region name** (e.g. "Domain", "The Forge")
- Typing a **system name** (e.g. "Jita", "Amarr") — the autocomplete will show the region that contains that system

**Major trade hubs by region:**
| Region | Hub | Station |
|--------|-----|---------|
| The Forge | Jita | Jita IV - Moon 4 - Caldari Navy Assembly Plant |
| Domain | Amarr | Amarr VIII (Oris) - Emperor Family Academy |
| Sinq Laison | Dodixie | Dodixie IX - Moon 20 - Federation Navy Assembly Plant |
| Heimatar | Rens | Rens VI - Moon 8 - Brutor Tribe Treasury |
| Metropolis | Hek | Hek VIII - Moon 12 - Boundless Creation Factory |

### Step 2: Configure Filters

| Filter | Description | Recommended |
|--------|-------------|-------------|
| **Min Margin %** | Minimum profit after fees | 10-15% |
| **Sales Tax %** | Your sales tax rate | 8% |
| **Min Daily Volume** | Filter illiquid items | 5+ |

### Step 3: Run Scan

Click **"Scan Multi-Region"** to start. The scanner will:
1. Fetch orders from all regions (takes longer than radius scan)
2. Match items across regions
3. Calculate profits including estimated travel

## Understanding Results

### Columns

| Column | Description |
|--------|-------------|
| **Item** | Item name |
| **Buy Region** | Where to buy (and price) |
| **Sell Region** | Where to sell (and price) |
| **Profit** | Total profit per trip |
| **Margin %** | Percentage profit |
| **Volume** | Daily trading volume |
| **Jumps** | Approximate distance |

### Interpreting Results

- **High margin + low volume** = Risky, might not sell
- **Low margin + high volume** = Safe but competitive
- **High margin + high volume** = Ideal (rare)

## Travel Considerations

### High-Sec Routes

| Route | Jumps | Notes |
|-------|-------|-------|
| Jita → Amarr | ~45 | Through high-sec only |
| Jita → Dodixie | ~15 | Short route |
| Jita → Rens | ~25 | Through Minmatar space |
| Amarr → Dodixie | ~35 | Long but safe |

### Ship Recommendations

| Ship Type | Cargo | Best For |
|-----------|-------|----------|
| **Blockade Runner** | 4-10K m³ | Low-volume, high-value |
| **Deep Space Transport** | 50-60K m³ | Medium cargo, some tank |
| **Freighter** | 400-1000K m³ | Bulk goods |
| **Jump Freighter** | 300-350K m³ | Any route, fast |

## Profit Formula

Same as Radius Scan, but with longer travel factored in:

```
Net Profit = Sell Revenue - Buy Cost - Fees
ISK/Hour = Net Profit / Travel Time (hours)
```

**Example:**
- Buy Datacores in Jita: 500,000 ISK × 100 = 50M ISK
- Sell in Amarr: 600,000 ISK × 100 = 60M ISK
- Profit: 10M ISK (minus ~2M fees) = 8M ISK
- Travel: 45 jumps × 30 sec = 22.5 minutes
- ISK/Hour: ~21M ISK/hour

## Tips for Region Arbitrage

### Do's ✅

- **Use cargo scanners** — Know your competition
- **Check both regions** — Prices change during travel
- **Time your trades** — Weekends often have different prices
- **Use bookmarks** — Instant undock for safety

### Don'ts ❌

- **Don't AFK autopilot** — Gankers love slow freighters
- **Don't overcommit** — Test routes before going all-in
- **Don't ignore collateral** — Factor in potential loss
- **Don't forget skills** — Train Broker Relations & Accounting

## Low-Sec and Null-Sec

Region Arbitrage can find opportunities in:
- **Low-sec hubs** — Higher risk, potentially higher margins
- **Null-sec markets** — Significant price differences

**Warning:** Travel through dangerous space at your own risk. EVE Flipper shows market data but cannot account for player activity.

## See Also

- [[Radius Scan]] — Local area trading
- [[Route Trading]] — Multi-hop optimization
- [[Contract Scanner]] — Contract-based arbitrage
