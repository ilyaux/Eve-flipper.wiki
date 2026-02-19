# Watchlist

The Watchlist lets you **track specific items** and configure alert rules. Alerts can be based on margin, total profit, profit per unit, or daily volume.

## How It Works

1. **Add items** you want to track from scan/station/route/contract result tables
2. **Set alert metric + threshold** for each item
3. **View real-time status** on the Watchlist tab
4. **Get alerts** when the selected metric crosses your threshold

## Using the Watchlist

### Adding Items

**From scan results:**
1. Run any scan (Radius, Station, Region, etc.)
2. Right-click an item or click the **"+"** button
3. The item is added to your watchlist with a default threshold

Watchlist entries are added from result tables (Radius/Region/Station/Route/Contracts).  
Adding unknown or market-disabled `type_id` values via API is rejected.

### Search & Sort

The watchlist includes a **search input** to filter items by name. You can also sort by:
- Name
- Threshold
- Current margin/profit prices from latest results
- Added date

### Setting Alert Thresholds

Each item has configurable alert settings:

| Metric | Meaning |
|--------|---------|
| `margin_percent` | Trigger by margin % |
| `total_profit` | Trigger by total estimated profit |
| `profit_per_unit` | Trigger by per-unit profit |
| `daily_volume` | Trigger by estimated daily volume |

Threshold must be `>= 0`.

### Viewing Your Watchlist

The Watchlist shows:

| Column | Description |
|--------|-------------|
| **Item** | Item name |
| **Alert Metric** | Metric used for alert condition |
| **Alert Threshold** | Configured trigger value |
| **Current Value** | Latest value from scan results |
| **Buy Price** | Current best buy |
| **Sell Price** | Current best sell |
| **Daily Volume** | Trading activity |

### Removing Items

1. Click remove action for the row
2. A **confirmation dialog** asks you to confirm before deleting

### Import & Export

**Export:**
- Click **Export** to copy watchlist JSON to clipboard
- Includes item IDs, names, and alert settings

**Import:**
- Click **Import** to load JSON from clipboard
- Items are merged with your current watchlist (duplicates are skipped)

## Toast Notifications

All actions show brief feedback:
- "Added to watchlist"
- "Removed from watchlist"
- "Watchlist copied to clipboard"
- "Imported: N"
- Error messages if something goes wrong

## Use Cases

### Station Traders
Track your regular trading items:
- Set alerts for when margins improve
- Monitor competition
- Know when to update orders

### Haulers
Track items you frequently haul:
- See regional price differences
- Plan your next route
- Spot temporary opportunities

### Market Watchers
Monitor items without active trading:
- Learn price patterns
- Wait for the right moment
- Understand market cycles

## Example Setup

**Station trader in Jita:**

| Item | Threshold | Why |
|------|-----------|-----|
| PLEX | 3% | High volume, tight margins |
| Skill Injectors | 5% | Medium competition |
| Faction Modules | 15% | Low volume, need bigger margin |
| Blueprints | 20% | Slow movers |

## Watchlist Strategies

### The "Top 10" Strategy
1. Run Station Trading scan
2. Add the top 10 by CTS score
3. Set thresholds based on their historical margins
4. Trade when alerts trigger

### The "Niche Market" Strategy
1. Find low-competition items
2. Add all of them to watchlist
3. Set high thresholds (20%+)
4. Trade only the best opportunities

### The "Competition Monitor" Strategy
1. Add items you're actively trading
2. Set low thresholds (2-3%)
3. Use as early warning for price wars
4. Know when to exit a market

## Data Refresh

Current metric values are computed from the latest loaded scan results in UI.
Alert-history panel has its own refresh action.

## Storage

Your watchlist is stored locally in the SQLite database (`flipper.db`). It persists between sessions and includes:
- Item type IDs
- Alert metric/threshold settings
- Date added

## API Access

Developers can access the watchlist via REST API:

```
GET    /api/watchlist           — Get all items
POST   /api/watchlist           — Add item
PUT    /api/watchlist/{typeID}  — Update threshold
DELETE /api/watchlist/{typeID}  — Remove item
GET    /api/alerts/history      — Alert history log
```

See [[API Reference]] for details.

## Tips

### Do's
- **Start small** — 10-20 items max
- **Review regularly** — Remove items you no longer trade
- **Adjust thresholds** — Based on market conditions
- **Use import/export** — Back up and share your watchlist
- **Use search** — Quickly find items in a long list

### Don'ts
- **Don't add everything** — Focus on actionable items
- **Don't ignore low-margin alerts** — They indicate competition
- **Don't forget to check** — Alerts only work if you look

## See Also

- [[Station Trading]] — Where watchlist helps most
- [[Metrics Reference]] — Understanding the numbers
- [[API Reference]] — Programmatic access
