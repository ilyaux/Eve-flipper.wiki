# Getting Started

This guide will help you download, run, and make your first profitable trade scan.

## Download

1. Go to the [Releases page](https://github.com/ilyaux/Eve-flipper/releases)
2. Download the binary for your platform:

| Platform | File |
|----------|------|
| Windows (x64) | `eve-flipper-windows-amd64.exe` |
| Linux (x64) | `eve-flipper-linux-amd64` |
| Linux (ARM64) | `eve-flipper-linux-arm64` |
| macOS (Intel) | `eve-flipper-darwin-amd64` |
| macOS (Apple Silicon) | `eve-flipper-darwin-arm64` |

## Run

### Windows
Double-click `eve-flipper-windows-amd64.exe` or run from command prompt:
```cmd
eve-flipper-windows-amd64.exe
```

### Linux / macOS
```bash
chmod +x eve-flipper-*
./eve-flipper-linux-amd64
```

## First Launch

On first launch, EVE Flipper will:
1. Download the Static Data Export (SDE) — ~80 MB, takes 1-2 minutes
2. Create `flipper.db` SQLite database
3. Start the web server on `http://127.0.0.1:13370`

Open your browser and navigate to **http://127.0.0.1:13370**

## Your First Scan

### Quick Radius Scan

1. **Enter a system name** — e.g., "Jita" or "Amarr"
2. **Set cargo capacity** — your ship's cargo in m³
3. **Set buy/sell radius** — jump range (0 = same station)
4. **Click "Scan"**

The scanner will find items where you can:
- **Buy** at a low price within your buy radius
- **Sell** at a higher price within your sell radius
- **Profit** after accounting for taxes and fees

### Understanding Results

| Column | Meaning |
|--------|---------|
| **Profit** | Total profit for buying max units |
| **Margin %** | Percentage profit after fees |
| **Jumps** | Total jumps (buy + sell) |
| **Daily Volume** | How many units trade per day |

> **Tip:** Sort by "Profit/Jump" for the best ISK efficiency!

## Next Steps

- [[Station Trading]] — Learn same-station trading
- [[Metrics Reference]] — Understand all the numbers
- [[Scam Detection]] — Avoid risky trades
- [[EVE SSO Login]] — Connect your character for P&L, orders, and undercut monitoring
- [[War Tracker]] — Find opportunities in conflict zones
- [[Watchlist]] — Track your favorite items with alerts

## Troubleshooting

### "SDE: loading..."
Wait for the first-time download to complete (1-2 minutes).

### Port already in use
Change the port: `eve-flipper --port 8080`

### ESI errors
The EVE API may be temporarily unavailable. Check [ESI status](https://esi.evetech.net/status.json).
