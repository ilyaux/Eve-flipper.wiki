# Configuration

EVE Flipper stores all settings in a local SQLite database. This page explains all configuration options and how to customize them.

## Default Settings

On first run, EVE Flipper creates default configuration (`internal/config/config.go`):

| Setting | Default | Description |
|---------|---------|-------------|
| **System Name** | *(empty)* | Home system |
| **Cargo Capacity** | 5,000 m³ | Ship cargo |
| **Buy Radius** | 5 jumps | Range to buy |
| **Sell Radius** | 10 jumps | Range to sell |
| **Min Margin** | 5% | Minimum profit % |
| **Sales Tax** | 8% | Your sales tax rate |
| **Broker Fee** | 0% | Global default for non-station scans |
| **Split Trade Fees** | Off | Use separate buy/sell fees |
| **Buy Sales Tax** | 0% | Used when split-fees mode is on |
| **Sell Sales Tax** | 8% | Used when split-fees mode is on |
| **Desktop Alerts** | On | At least one alert channel is always kept enabled |

## Changing Settings

### Via UI

1. Navigate to any scan tab
2. Adjust parameters in the form
3. Click **"Scan"** — settings are saved automatically

### Via API

```bash
# Get current config
curl http://127.0.0.1:13370/api/config

# Update config (partial update supported)
curl -X POST http://127.0.0.1:13370/api/config \
  -H "Content-Type: application/json" \
  -d '{"min_margin": 10, "cargo_capacity": 10000}'
```

## Host and port

By default the server binds to **127.0.0.1** (localhost only). To allow access from other devices — e.g. same LAN, Proxmox VM, or port forwarding — use the **`--host`** and **`--port`** flags:

```bash
# Listen on all interfaces (LAN, VM, remote access)
./eve-flipper-linux-amd64 --host 0.0.0.0 --port 13370
```

| Flag | Default | Description |
|------|---------|-------------|
| `--host` | `127.0.0.1` | Bind address. Use `0.0.0.0` to accept connections from any interface. |
| `--port` | `13370` | HTTP server port. |

**Examples:**
- Same machine only: `./eve-flipper` (default)
- Access from LAN: `./eve-flipper --host 0.0.0.0` then open `http://<your-PC-IP>:13370`
- Custom port: `./eve-flipper --port 8080`

**Security:** If you expose the app (e.g. with port forwarding), ensure only trusted users can reach it. The default `127.0.0.1` is for local use only.

## Fee Configuration

### Sales Tax

Your effective sales tax rate after skills:

| Skill Level | Tax Rate |
|-------------|----------|
| Accounting 0 | 8.0% |
| Accounting 1 | 7.6% |
| Accounting 2 | 7.2% |
| Accounting 3 | 6.8% |
| Accounting 4 | 6.4% |
| Accounting 5 | 6.0% |

**With Advanced Industry:**
Additional -10% to -50% depending on level.

### Broker Fee

Your effective broker fee after skills and standings:

| Base Fee | With Skills | With Standings |
|----------|-------------|----------------|
| 3.0% | 2.5% (Broker Relations V) | 1.5% - 2.0% |

**Note:** Radius/Region/Route use global config fee values by default.
Station Trading has its own UI defaults and supports split-fee mode per side.

## Station Trading Filters

Station Trading Pro has additional configuration options:

### Profit Filters (Default: Expanded)

| Setting | Default | Description |
|---------|---------|-------------|
| **Min Item Profit** | 0 | Minimum ISK per unit |
| **Min Order Margin** | 5% | Minimum margin % |
| **Min Demand/Day** | 1 | Daily buy volume |
| **Min BfS/Day** | 0 | Daily buy-from-sell flow floor |
| **Min Daily Volume** | 5 | Liquidity floor |

### Risk Profile (Default: Collapsed)

| Setting | Default | Description |
|---------|---------|-------------|
| **Avg Price Period** | 90 days | Historical analysis window |
| **Min Period ROI** | 0% | Historical profitability |
| **B v S Ratio Min** | 0 | Minimum buy/sell ratio |
| **B v S Ratio Max** | 0 | Maximum buy/sell ratio |
| **Max PVI** | 0 (off) | Maximum volatility |
| **Max SDS** | 50 | Maximum scam score |

### Price Limits (Default: Collapsed)

| Setting | Default | Description |
|---------|---------|-------------|
| **Limit Buy to P.Low** | Off | Don't buy above historical low +10% |
| **Flag Extreme Prices** | On | Mark unusual prices |

## Theme System

EVE Flipper supports full theme customization. See [[Theme System]] for details.

- **Modes:** Dark, Light, Auto (follows OS preference)
- **Palettes:** Multiple built-in palettes + custom palette editor
- **Font Size:** XS, S, M, L, XL
- **Persistence:** Theme preferences saved in localStorage

Access via the palette icon in the top navigation bar.

## Player Structures

When logged in via [[EVE SSO Login]], you can include player-owned structures (Citadels, etc.) in Station Trading scans:

- Toggle **"Include Structures"** in Station Trading
- Structures are discovered via market orders in the region
- Names resolved via ESI with `esi-universe.read_structures.v1` scope

## Presets

Presets let you save and load parameter configurations per tab. They are stored in your browser's `localStorage`.

### How Presets Work

- Each tab (Radius, Region, Station, Contracts, Route) has its own set of presets
- Active preset selection persists across page reloads
- Presets can be imported/exported as JSON files for sharing

### Built-in Presets (Station Trading)

| Preset | Description |
|--------|-------------|
| **Conservative** | Higher safety filters, lower risk |
| **Normal** | Balanced settings for everyday use |
| **Aggressive** | Lower thresholds, more results |

### Custom Presets

1. Adjust parameters to your liking
2. Click the preset dropdown, then **"Save as preset"**
3. Give it a name — done!

### Import / Export

- **Export** — Copy all presets for a tab as JSON to clipboard
- **Import** — Paste JSON from clipboard (merged with existing)

### Persistence

| What | Where | Persists |
|------|-------|----------|
| Active tab | `localStorage` | Page reload |
| Active preset per tab | `localStorage` | Page reload |
| Preset definitions | `localStorage` | Page reload |

## Database Location

All data is stored in `flipper.db` in the working directory:

```
Eve-flipper/
├── eve-flipper.exe
├── flipper.db          ← SQLite database
└── data/               ← SDE cache
```

### Database Contents

| Table | Purpose |
|-------|---------|
| `config` | Application settings |
| `watchlist` | Tracked items and alert thresholds |
| `alert_history` | Sent alert log |
| `scan_history` | Scan parameters, timestamps, and results |
| `flip_results` | Radius/Region result snapshots |
| `station_results` | Station trading result snapshots |
| `contract_results` | Contract scan snapshots |
| `route_results` | Detailed route waypoints and hop data |
| `station_cache` | Cached region orders |
| `market_history` | Cached market history |
| `auth_session` | Stored SSO sessions |
| `demand_*` | War Tracker demand caches |

### Backup

To backup your configuration:
```bash
cp flipper.db flipper.db.backup
```

### Reset

To reset to defaults:
```bash
rm flipper.db
# Restart EVE Flipper — new database will be created
```

## Command Line Options

### Port

Change the web server port:

```bash
eve-flipper --port 8080
```

Default: `13370`

### Help

Show all options:

```bash
eve-flipper --help
```

## Environment Variables

For development:

| Variable | Default | Description |
|----------|---------|-------------|
| `VITE_API_URL` | (same origin) | Backend URL for dev server |

## EVE SSO Configuration

SSO behavior depends on build:
- Official release builds include injected client credentials
- Local/source builds require `ESI_CLIENT_ID` and `ESI_CLIENT_SECRET` (and optionally `ESI_CALLBACK_URL`) via environment or `.env`

### What SSO Provides

When logged in, you get access to:
- **Character Orders** — Your active market orders
- **Wallet Balance** — Current ISK
- **Skills** — Trading-related skills
- **Transactions** — Buy/sell transaction history
- **Portfolio P&L** — Profit & Loss analytics, risk assessment, optimizer
- **Player Structures** — Access to Citadel/structure market data (`esi-universe.read_structures.v1` scope)
- **Corporation Data** — Corp dashboard (requires Director roles)

### Logging Out

Click **"Logout"** in the character menu or call:
```bash
curl -X POST http://127.0.0.1:13370/api/auth/logout
```

## Recommended Scan Parameter Profiles

These are practical scan parameter examples (not strict global config schema fields).

### New Trader

```json
{
  "cargo_capacity": 5000,
  "buy_radius": 2,
  "sell_radius": 3,
  "min_margin": 10,
  "sales_tax_percent": 8,
  "min_daily_volume": 20
}
```

### Experienced Hauler

```json
{
  "cargo_capacity": 60000,
  "buy_radius": 5,
  "sell_radius": 10,
  "min_margin": 5,
  "sales_tax_percent": 6,
  "min_daily_volume": 5
}
```

### Station Trader

```json
{
  "cargo_capacity": 1000,
  "buy_radius": 0,
  "sell_radius": 0,
  "min_margin": 3,
  "sales_tax_percent": 6,
  "broker_fee_percent": 2
}
```

## Troubleshooting

### Settings not saving

1. Check write permissions on directory
2. Ensure `flipper.db` is not locked by another process
3. Check disk space

### Database corruption

```bash
# Backup and recreate
mv flipper.db flipper.db.corrupted
# Restart EVE Flipper
```

### Reset specific settings

```bash
curl -X POST http://127.0.0.1:13370/api/config \
  -d '{"min_margin": 5}'  # Reset just this setting
```

## See Also

- [[Getting Started]] — Initial setup
- [[API Reference]] — Full API documentation
- [[Building from Source]] — Development setup
