# Watchlist

The Watchlist lets you **track specific items** and set up **margin alerts**. When an item's margin exceeds your threshold, you'll see it highlighted — perfect for monitoring your favorite trading items.

## How It Works

1. **Add items** you want to track (from scan results or manually)
2. **Set margin thresholds** for each item
3. **View real-time status** on the Watchlist tab
4. **Get alerts** when margins exceed your thresholds

## Using the Watchlist

### Adding Items

**From scan results:**
1. Run any scan (Radius, Station, Region, etc.)
2. Right-click an item or click the **"+"** button
3. The item is added to your watchlist with a default threshold

**Manually:**
1. Go to the **Watchlist** tab
2. Click **"Add Item"**
3. Search for the item by name
4. Set your alert threshold
5. Click **"Add"**

A toast notification confirms: "Item added to watchlist."

### Search & Sort

The watchlist includes a **search input** to filter items by name. You can also **sort** the list by:
- Name
- Current Margin
- Threshold
- Status (above/below threshold)

### Setting Alert Thresholds

Each item has a **minimum margin alert**:

| Threshold | Meaning |
|-----------|---------|
| 5% | Alert when margin >= 5% |
| 10% | Alert when margin >= 10% |
| 20% | Conservative — only big margins |

**Tip:** Set different thresholds based on item volatility and your risk tolerance.

### Viewing Your Watchlist

The Watchlist shows:

| Column | Description |
|--------|-------------|
| **Item** | Item name |
| **Current Margin** | Live margin percentage |
| **Alert Threshold** | Your set minimum |
| **Status** | Above threshold / Below threshold |
| **Buy Price** | Current best buy |
| **Sell Price** | Current best sell |
| **Daily Volume** | Trading activity |

### Removing Items

1. Click the **"x"** or **"Remove"** button
2. A **confirmation dialog** asks you to confirm before deleting

### Import & Export

**Export:**
- Click **"Export"** to download your watchlist as a JSON file
- Includes item IDs, names, thresholds, and dates added

**Import:**
- Click **"Import"** and select a previously exported JSON file
- Items are merged with your current watchlist (duplicates are skipped)

## Toast Notifications

All actions show brief feedback:
- "Item added to watchlist"
- "Item removed from watchlist"
- "Watchlist exported"
- "Watchlist imported (N items)"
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

The Watchlist refreshes:
- **Manually** — Click **"Refresh"** button
- **On scan** — Updates when you run any scan

## Storage

Your watchlist is stored locally in the SQLite database (`flipper.db`). It persists between sessions and includes:
- Item type IDs
- Custom alert thresholds
- Date added

## API Access

Developers can access the watchlist via REST API:

```
GET    /api/watchlist           — Get all items
POST   /api/watchlist           — Add item
PUT    /api/watchlist/{typeID}  — Update threshold
DELETE /api/watchlist/{typeID}  — Remove item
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
