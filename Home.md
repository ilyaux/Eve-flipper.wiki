# EVE Flipper Wiki

Welcome to the EVE Flipper documentation!

EVE Flipper is a real-time market arbitrage scanner for EVE Online. It finds profitable trading opportunities by analyzing live market data from the EVE Swagger Interface (ESI).

## What's New (Latest)

- **Contract Scanner**: Added non-instant mode with horizon-based expected profit (`hold days`, `target confidence`, liquidation probability, carry cost).
- **Contract Scanner**: Added instant-liquidity mode for strict "buy now -> sell now" checks.
- **Station Trading**: Better realized-profit prioritization in history KPIs and table sorting.
- **Station Trading**: Multi-region consistency fixes (`RegionID`/`SystemID` in rows), corrected station-share scaling against full-region depth, and stronger scan cancel propagation.
- **Execution Plan**: Total ISK now reflects actually fillable quantity when full fill is not possible.
- **Route Trading**: Route builder supports cross-region opportunities (not locked to start region only).
- **PLEX Dashboard**: Backend fetch flow hardened (request deduplication + stale-cache fallback during ESI instability).
- **Safety filters**: Market-disabled item types are now filtered across scan outputs, watchlist APIs, and history loads.

## Quick Start

**New user?** Start here:
1. [[Getting Started]] — Download, install, and run your first scan
2. [[Configuration]] — Set up fees, taxes, and preferences
3. [[Radius Scan]] — Learn the basics of trading
4. [[Station Trading]] — Advanced same-station trading

## Trading Tools

| Tool | Description | Best For |
|------|-------------|----------|
| [[Radius Scan]] | Find flips within jump radius | Haulers, beginners |
| [[Radius Scan Guide]] | Step-by-step setup, examples, and troubleshooting for Radius Scan | Flipper users |
| [[Station Trading]] | Same-station buy/sell orders | Station traders |
| [[Station Trading Guide]] | Step-by-step setup, examples, and troubleshooting for Station Trading | Station traders |
| [[Regional Trade]] | Cross-region day-trader flow with target marketplace and demand-based sizing | Long-haul traders |
| [[Regional Trade Guide]] | Step-by-step setup, examples, and troubleshooting for Regional Trade | Regional traders |
| [[Contract Scanner]] | Evaluate public contracts | Contract flippers |
| [[Route Trading]] | Multi-hop trade routes | Efficient haulers |
| [[PLEX Dashboard]] | PLEX market analysis, SP farming, technical indicators | PLEX traders |
| [[Industry Chain Optimizer]] | Industry hub page (analysis + jobs) | Manufacturers |
| [[Industry Analysis]] | Buy-vs-build economics, tree, shopping list | Industrial analysts |
| [[Industry Jobs]] | Projects, scheduler, blueprint gate, and operations ledger | Production planners |
| [[Industry Jobs Guide]] | Step-by-step workflow for Jobs workspace | Builders & producers |
| [[War Tracker]] | Hot zones, demand, region opportunities | War/conflict traders |
| [[Execution Plan]] | Slippage, fill price, order book simulation | All traders |
| [[Watchlist]] | Track items with alerts, search, import/export | All traders |

## Features

### Market Analysis
- Real-time price data from ESI
- Profit calculations after taxes and fees
- Volume and liquidity metrics (CTS, SDS, DRVI, OBDS, CI)
- Historical price analysis (VWAP, Period ROI, SpreadROI)
- Full sell x buy crossjoin with location dedup optimization

### PLEX+ Dashboard
- **[[PLEX Dashboard]]** — Dedicated PLEX market analysis
- Arbitrage path detection (NES sell, NES process, market, spread)
- SP Farming calculator with ROI, payback, and injection tiers
- Technical indicators: SMA, Bollinger Bands, RSI, CCP Sale Signal
- Cross-hub arbitrage and market depth
- Browser notifications for price alerts

### Risk Management
- **[[Scam Detection]]** — VWAP-based risk scoring, bait order detection
- **[[Metrics Reference]]** — CTS, VWAP, DRVI, OBDS, CI explained
- Price deviation alerts
- Competition indicators

### Industry Analysis
- **[[Industry Analysis]]** — Compare "buy ready" vs "produce yourself"
- Material tree with buy/build decisions per component
- Job cost calculations with system cost index
- Shopping list generation with Execution Plan integration
- **[[Industry Jobs]]** — Project planning, scheduler split, blueprint gate, and operations tracking
- **[[Industry Jobs Guide]]** — Practical workflow from analysis to active jobs

### Character Integration
- **[[EVE SSO Login]]** — View your orders, wallet, transactions, skills
- **Portfolio P&L Dashboard** — Daily/cumulative profit, ROI, Sharpe, Calmar, Profit Factor
- **Portfolio Risk Assessment** — VaR (Cornish-Fisher), Expected Shortfall, risk score
- **Portfolio Optimizer** — Efficient frontier, correlation matrix, allocation suggestions
- **Undercut Monitor** — See your position vs competitors, order book depth
- Skills-based fee calculations

### Corp Dashboard
- **[[Corp Dashboard]]** — Corporation-level analytics (development builds)
- Overview, wallets, members, industry, mining, market tabs
- Demo mode available without ESI access

### Appearance
- **[[Theme System]]** — Dark, Light, and Auto modes
- Multiple built-in color palettes
- Custom palette editor with live preview, import/export
- Adjustable font size (XS–XL)

### Presets & Workflow
- **Preset System** — Save, load, and manage parameter presets per tab
- **[[Scan History]]** — Save and restore previous scan results for all scan types
- **[[Watchlist]]** — Track items with alerts, search, sort, import/export
- **Tab Persistence** — Active tab and preset survive page reload
- Keyboard shortcuts (Ctrl+S, Alt+1-5, etc.)

## Reference

| Page | Contents |
|------|----------|
| [[Metrics Reference]] | All metrics explained (CTS, SDS, VWAP, DRVI, etc.) |
| [[War Tracker]] | Hot zones, demand data, region opportunities |
| [[Execution Plan]] | Slippage, volume at best price, where it appears |
| [[Scam Detection]] | How SDS identifies risky trades |
| [[Configuration]] | Settings, presets, and customization |
| [[Theme System]] | Dark/Light/Auto modes, custom palettes, font size |
| [[API Reference]] | REST API for developers |
| [[Building from Source]] | Compile from source code |

## Trade Hub Quick Reference

| Hub | Region | Traffic |
|-----|--------|---------|
| Jita 4-4 | The Forge | Highest |
| Amarr VIII | Domain | High |
| Dodixie IX | Sinq Laison | Medium |
| Rens VI | Heimatar | Medium |
| Hek VIII | Metropolis | Lower |

## Tips for Success

### Beginners
1. Start with **Radius Scan** in Jita
2. Focus on high-volume items
3. Use small cargo ships first
4. Learn one trading method before trying others

### Intermediate
1. Try **Station Trading** for passive income
2. Use **Watchlist** to track your favorites
3. Learn to read **CTS** and **SDS** scores
4. Experiment with **Route Trading**
5. Try the **PLEX+ Dashboard** for PLEX trading insights

### Advanced
1. Master **Regional Trade** for big profits
2. Use **Contract Scanner** for unique opportunities
3. Check **War Tracker** for conflict-zone trading
4. Use **Execution Plan** to optimize large orders
5. Monitor your **P&L Dashboard** and **Risk Profile**
6. Use **Portfolio Optimizer** for efficient capital allocation
7. Customize your UI with **[[Theme System]]**

## Support

- [GitHub Issues](https://github.com/ilyaux/Eve-flipper/issues) — Bug reports and feature requests
- [Releases](https://github.com/ilyaux/Eve-flipper/releases) — Download latest version
- [Source Code](https://github.com/ilyaux/Eve-flipper) — Contribute or build from source

---

*EVE Flipper is not affiliated with CCP Games. EVE Online is a trademark of CCP hf.*
