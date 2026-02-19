# PLEX+ Dashboard

**PLEX+** is a dedicated dashboard for PLEX market analysis, SP farming calculations, and arbitrage path detection. It combines real-time market data with technical indicators to help you make informed decisions about PLEX trading and skill point farming.

## Sub-Tabs

### Market

The Market sub-tab shows live PLEX market data and arbitrage opportunities.

#### Arbitrage Paths

| Path | Description |
|------|-------------|
| **NES Sell** | Buy PLEX on market, sell Neural Extractor Splicer (NES) items |
| **NES Process** | Buy PLEX, convert to NES, process and sell results |
| **Market Process** | Buy PLEX, process through market operations |
| **Spread** | Buy/sell PLEX spread between hubs |

> Paths that rely on market-disabled items are suppressed by backend filters.

Each path shows:
- ISK/hour potential
- ROI percentage
- Viability score (profit/time/risk weighted)
- Instant sell vs buy-and-hold comparison

#### Market Depth

Shows PLEX order book liquidity at the **top 5 price levels** for both buy and sell sides. Helps gauge how much PLEX you can move without significant slippage.

#### Cross-Hub Arbitrage

Price comparisons across major market hubs (Jita, Amarr, Dodixie, Rens). Highlights profitable inter-hub transfers.

### SP Farm

The SP Farm calculator models skill point farming profitability.

#### Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| **Omega Cost** | Monthly subscription cost (ISK via PLEX) | Auto-calculated |
| **Extractor Cost** | Skill extractor price | Live from market |
| **Injector Revenue** | Skill injector sell price | Live from market |
| **Sales Tax** | Transaction tax | 8% |
| **Broker Fee** | Order placement fee | 3% |

#### Results

- **Monthly ROI** — profit from SP extraction after Omega costs
- **Startup Cost** — initial investment (Omega + extractors + implants)
- **Payback Days** — time to break even on startup investment
- **ISK/Hour** — normalized hourly income

#### Injection Tiers

Comparison of SP injection efficiency across character SP levels:
- **Low tier** (< 5M SP) — 500k SP per injector
- **Medium tier** (5-50M SP) — 400k SP per injector
- **High tier** (50-80M SP) — 300k SP per injector

### Analytics

Technical analysis indicators for PLEX price movements.

#### Indicators

| Indicator | Description |
|-----------|-------------|
| **SMA 7** | 7-day simple moving average |
| **SMA 30** | 30-day simple moving average |
| **Bollinger Bands** | 20-day SMA ± 2 standard deviations |
| **RSI** | 14-day Relative Strength Index (overbought/oversold) |
| **CCP Sale Signal** | Detects unusual volume patterns suggesting CCP PLEX sales |

#### Signal Analysis

Volume-weighted signal analysis combines multiple indicators:
- **Buy Signal** — Price below lower Bollinger Band + RSI oversold
- **Sell Signal** — Price above upper Bollinger Band + RSI overbought
- **CCP Sale** — Sudden volume spike with price drop pattern

## Alerts & Notifications

PLEX+ supports **browser notifications** for price events:

| Alert Type | Trigger |
|------------|---------|
| **Price Above** | PLEX price exceeds your threshold |
| **Price Below** | PLEX price drops below your threshold |
| **CCP Sale** | Detected CCP PLEX sale event |
| **Signal Change** | Technical indicator signal changes |

**Setup:** Click the bell icon in the PLEX+ tab to configure alert thresholds. Browser notification permission is required.

## Auto-Refresh

PLEX+ supports configurable auto-refresh intervals with a countdown timer. Set the refresh interval to keep data current without manual refreshes.

## Reliability During ESI Instability

The backend uses request deduplication and cache fallback for `/api/plex/dashboard`:

- Concurrent identical requests are merged into one in-flight build.
- Fresh cache is returned when available.
- If ESI is unstable, a recent stale cache may be served instead of failing hard.

This reduces API storms and keeps the PLEX tab responsive during transient ESI 504/timeout periods.

## API

```
GET /api/plex/dashboard — Full PLEX analysis (arbitrage, SP farm, indicators)
```

## See Also

- [[Station Trading]] — For general market making
- [[Metrics Reference]] — Understanding market metrics
- [[Configuration]] — Setting up fees and taxes

---

[← Back to Home](Home)
