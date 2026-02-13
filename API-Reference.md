# API Reference

EVE Flipper exposes a REST API for all functionality. The frontend communicates exclusively through this API, so you can build your own tools or integrations.

**Base URL:** `http://127.0.0.1:13370/api`

## Response Format

Most endpoints return JSON. Scan endpoints use NDJSON (newline-delimited JSON) for streaming progress updates.

### NDJSON Format

Scan endpoints stream multiple JSON objects, one per line:

```json
{"type": "progress", "message": "Fetching orders..."}
{"type": "progress", "message": "Analyzing 5000 items..."}
{"type": "result", "data": [...]}
```

Message types:
- `progress` — Status update (display to user)
- `result` — Final results array
- `error` — Error occurred

---

## Status & Configuration

### GET /api/status

Check if the backend is ready.

**Response:**
```json
{
  "ready": true,
  "sde_loaded": true,
  "systems_count": 8035,
  "types_count": 47000
}
```

### GET /api/config

Get current configuration.

**Response:**
```json
{
  "system_name": "Jita",
  "cargo_capacity": 5000,
  "buy_radius": 2,
  "sell_radius": 5,
  "min_margin": 5,
  "sales_tax_percent": 8
}
```

### POST /api/config

Update configuration (partial update supported).

**Request:**
```json
{
  "min_margin": 10
}
```

---

## System & Region Search

### GET /api/systems/autocomplete

Autocomplete system names.

**Query Parameters:**
- `q` — Search query (min 2 characters)

**Response:**
```json
{
  "systems": ["Jita", "Jita Perimeter", "Jitalian"]
}
```

### GET /api/regions/autocomplete

Autocomplete region names. Also matches system names and returns the containing region.

**Query Parameters:**
- `q` — Search query

### GET /api/stations

List stations in a system.

**Query Parameters:**
- `system` — System name

**Response:**
```json
{
  "stations": [
    {
      "id": 60003760,
      "name": "Jita IV - Moon 4 - Caldari Navy Assembly Plant",
      "region_id": 10000002
    }
  ],
  "region_id": 10000002,
  "system_id": 30000142
}
```

> **Note:** Response is a `StationsResponse` object (not a raw array). Always destructure `resp.stations`.

---

## Scanning

### POST /api/scan

Radius-based flip scan. Performs full sell x buy crossjoin with location dedup optimization.

**Request:**
```json
{
  "system_name": "Jita",
  "cargo_capacity": 5000,
  "buy_radius": 2,
  "sell_radius": 5,
  "min_margin": 5,
  "sales_tax_percent": 8,
  "min_daily_volume": 10,
  "min_route_security": 0.45
}
```

**Response:** NDJSON stream with `FlipResult[]`

### POST /api/scan/multi-region

Cross-region arbitrage scan.

**Request:**
```json
{
  "system_name": "Jita",
  "cargo_capacity": 5000,
  "min_margin": 5,
  "sales_tax_percent": 8,
  "min_daily_volume": 5,
  "target_region_id": 10000043
}
```

`target_region_id` is optional — set to focus scan on a specific destination region.

**Response:** NDJSON stream

### POST /api/scan/contracts

Contract arbitrage scan.

**Request:** Same as `/api/scan` with additional contract-specific filters:
- `min_contract_price` — Minimum contract price in ISK (default: 10M)
- `max_contract_margin` — Maximum margin % to filter scams (default: 100%)
- `min_priced_ratio` — Minimum fraction of items with market price (default: 0.8)
- `require_history` — If true, skip items without market history
- `contract_instant_liquidation` — If true, enforce immediate liquidation assumptions
- `contract_hold_days` — Holding horizon in days for non-instant mode (default: 7)
- `contract_target_confidence` — Required liquidation confidence in % for non-instant mode (default: 80)

**Response:** NDJSON stream with `ContractResult[]`

### POST /api/scan/station

Station trading scan with advanced metrics.

**Request:**
```json
{
  "station_id": 60003760,
  "region_id": 10000002,
  "system_name": "Jita",
  "radius": 0,
  "min_margin": 5,
  "sales_tax_percent": 8,
  "broker_fee": 3,
  "min_daily_volume": 5,
  "min_item_profit": 100000,
  "min_demand_per_day": 1,
  "avg_price_period": 90,
  "min_period_roi": 15,
  "bvs_ratio_min": 0.5,
  "bvs_ratio_max": 2.0,
  "max_pvi": 25,
  "max_sds": 50,
  "flag_extreme_prices": true,
  "include_structures": false,
  "structure_ids": []
}
```

Scan modes:
- **Single station**: Set `station_id` + `region_id`
- **All stations in region**: Set only `region_id`
- **Radius-based**: Set `system_name` + `radius`
- **With structures**: Set `include_structures: true` + `structure_ids` (requires auth)

**Response:** NDJSON stream with `StationTrade[]`

### POST /api/route/find

Multi-hop trade route search.

**Request:**
```json
{
  "system_name": "Jita",
  "cargo_capacity": 5000,
  "min_margin": 5,
  "sales_tax_percent": 8,
  "min_hops": 2,
  "max_hops": 5,
  "min_route_security": 0.45
}
```

**Response:** NDJSON stream with `RouteResult[]`

---

## Watchlist

### GET /api/watchlist

Get all watchlist items.

### POST /api/watchlist

Add item to watchlist.

### PUT /api/watchlist/{typeID}

Update alert threshold.

### DELETE /api/watchlist/{typeID}

Remove item from watchlist.

---

## History

### GET /api/scan/history

Get recent scan history.

**Query Parameters:**
- `limit` — Number of entries (default: 50)

### GET /api/scan/history/{id}

Get a specific history entry by ID.

### GET /api/scan/history/{id}/results

Get stored results for a history entry (station/route results).

### DELETE /api/scan/history/{id}

Delete a single history entry.

### POST /api/scan/history/clear

Clear old history entries.

---

## Execution Plan

### POST /api/execution/plan

Simulate order book fill for a given item and quantity.

**Request:**
```json
{
  "type_id": 34,
  "region_id": 10000002,
  "location_id": 0,
  "quantity": 1000000,
  "is_buy": true,
  "impact_days": 30
}
```

- `location_id` — Optional. Set to 0 for whole region, or a specific station/structure ID.
- `impact_days` — Days for market impact calibration (Amihud lambda, TWAP slices).

**Response:** Best price, expected price, slippage %, total ISK, can fill, book depth, plus optional `impact` object with calibrated market impact parameters.

If `can_fill=false`, `total_isk` is computed from fillable depth (partial-fill quantity), not the originally requested quantity.

---

## Authentication (EVE SSO)

### GET /api/auth/login

Redirect to EVE SSO login page.

### GET /api/auth/callback

OAuth2 callback handler (internal use).

### GET /api/auth/status

Get current login status.

### POST /api/auth/logout

Log out and clear session.

### GET /api/auth/character

Get character info — all data fetched in parallel (requires login).

**Response:** Wallet, orders, order history, transactions, skills.

### GET /api/auth/location

Get current character location (solar system).

### GET /api/auth/undercuts

Get undercut analysis for active orders.

### GET /api/auth/structures

Get player structures accessible to the character within a system/region.

**Query Parameters:**
- `system_id` — Solar system ID
- `region_id` — Region ID

**Response:** List of structures discovered via region market order location IDs.

### GET /api/auth/roles

Get character's corporation roles (for corp dashboard access).

---

## Portfolio

### GET /api/auth/portfolio

Get portfolio P&L analysis (requires login).

**Query Parameters:**
- `period` — Time window: `7d`, `30d`, `90d`, `180d` (default: `30d`)

**Response:** Portfolio summary with daily P&L, cumulative totals, drawdown, top items, top stations, advanced metrics (Sharpe, Sortino, Calmar, Profit Factor). Cached for 2 minutes.

### GET /api/auth/portfolio/risk

Get portfolio risk assessment.

**Response:** Risk score, risk level, worst day loss, VaR 99% (Cornish-Fisher), Expected Shortfall 99%, capacity multiplier.

### GET /api/auth/portfolio/optimize

Get portfolio optimization analysis (Markowitz mean-variance).

**Query Parameters:**
- `days` — Lookback window in days (default: 90, max: 365)

**Response:** Current vs optimal vs min-variance portfolios, efficient frontier points, correlation matrix, per-asset breakdown, allocation suggestions. Returns diagnostic info if insufficient data.

---

## PLEX Dashboard

### GET /api/plex/dashboard

Get PLEX market analysis dashboard data.

**Query Parameters:**
- `sales_tax` — Sales tax rate (default: 3.6)
- `broker_fee` — Broker fee rate (default: 1.0)
- `nes_extractor` — NES extractor PLEX cost (default: 293)
- `nes_mptc` — NES MPTC PLEX cost (default: 485)
- `nes_omega` — NES Omega PLEX cost (default: 500)
- `omega_usd` — Omega USD price (default: 14.99)

**Response:** PLEX prices, SP farming calculations, technical indicators (SMA, Bollinger Bands, RSI), arbitrage paths, cross-hub arbitrage, market depth, signal assessment.

The endpoint uses 5-minute cache and in-flight request deduplication. During temporary ESI failures, recent stale cache may be returned.

---

## Corp Dashboard

> **Note:** Corp Dashboard is currently in development and available only in DEV builds.

### GET /api/corp/dashboard

Get corporation overview with summary stats, wallet totals, P&L.

**Query Parameters:**
- `mode` — `demo` (default) or `live` (requires ESI auth with director roles)

### GET /api/corp/members

Get corporation member list with activity info.

### GET /api/corp/wallets

Get corporation wallet divisions.

### GET /api/corp/journal

Get corporation wallet journal entries.

**Query Parameters:**
- `division` — Wallet division (1-7, default: 1)
- `limit` — Number of entries

### GET /api/corp/orders

Get corporation market orders.

### GET /api/corp/industry

Get corporation industry jobs.

### GET /api/corp/mining

Get corporation mining ledger.

---

## Industry

### POST /api/industry/analyze

Analyze a production chain. Streams NDJSON progress and results.

**Request:**
```json
{
  "type_id": 24690,
  "runs": 1,
  "me": 10,
  "te": 20,
  "system_name": "Jita",
  "facility_tax": 0,
  "structure_bonus": 1,
  "broker_fee": 3,
  "sales_tax_percent": 8,
  "max_depth": 3,
  "own_blueprint": true,
  "blueprint_cost": 0,
  "blueprint_is_bpo": false
}
```

### GET /api/industry/search

Search for buildable items.

**Query Parameters:**
- `q` — Search query (item name)

### GET /api/industry/systems

Get all systems with manufacturing cost indices.

### GET /api/industry/status

Debug endpoint — returns loaded blueprint count and SDE status.

---

## War Tracker / Demand

### GET /api/demand/regions

Get available regions for demand analysis.

### GET /api/demand/hotzones

Get current hot zones ranked by kill activity (from zKillboard data).

### GET /api/demand/region/{regionID}

Get trade opportunities for a specific region (ships, modules, ammo in demand).

### GET /api/demand/opportunities/{regionID}

Get detailed trading opportunities based on regional demand data.

### GET /api/demand/fittings/{regionID}

Get popular ship fittings destroyed in the region (for supply trading).

### POST /api/demand/refresh

Refresh demand data from zKillboard. Streams NDJSON progress.

---

## Data Types

### FlipResult
```typescript
{
  TypeID: number
  TypeName: string
  BuyPrice: number
  BuyStation: string
  BuySystemName: string
  BuyRegionName: string
  BuyLocationID: number
  SellPrice: number
  SellStation: string
  SellSystemName: string
  SellRegionName: string
  SellLocationID: number
  ProfitPerUnit: number
  MarginPercent: number
  UnitsToBuy: number
  BuyOrderRemain: number
  SellOrderRemain: number
  TotalProfit: number
  ProfitPerJump: number
  BuyJumps: number
  SellJumps: number
  TotalJumps: number
  DailyVolume: number
  Velocity: number
  PriceTrend: number
  BuyCompetitors: number
  SellCompetitors: number
  DailyProfit: number
  // Execution-plan derived
  ExpectedBuyPrice?: number
  ExpectedSellPrice?: number
  ExpectedProfit?: number
  SlippageBuyPct?: number
  SlippageSellPct?: number
}
```

### StationTrade
```typescript
{
  TypeID: number
  TypeName: string
  BuyPrice: number
  SellPrice: number
  ProfitPerUnit: number
  MarginPercent: number
  TotalProfit: number
  DailyVolume: number
  StationName: string
  StationID: number
  CTS: number             // Composite Trading Score
  PeriodROI: number       // SpreadROI (realistic spread profitability)
  BvSRatio: number        // Buy vs Sell ratio
  DOS: number             // Days of Supply
  SDS: number             // Scam Detection Score
  VWAP: number            // Volume-Weighted Avg Price
  PVI: number             // DRVI (Daily Range Volatility Index)
  OBDS: number            // Order Book Depth Score
  CI: number              // Competition Index
  BuyUnitsPerDay: number
  SellUnitsPerDay: number
  IsHighRiskFlag: boolean
  IsExtremePriceFlag: boolean
  DailyProfit?: number
  // Execution-plan derived
  ExpectedBuyPrice?: number
  ExpectedSellPrice?: number
  ExpectedProfit?: number
  SlippageBuyPct?: number
  SlippageSellPct?: number
}
```

### ContractResult
```typescript
{
  ContractID: number
  Title: string
  Price: number
  MarketValue: number
  Profit: number
  MarginPercent: number
  ExpectedProfit?: number
  ExpectedMarginPercent?: number
  SellConfidence?: number
  EstLiquidationDays?: number
  ConservativeValue?: number
  CarryCost?: number
  Volume: number
  StationName: string
  SystemName: string
  RegionName: string
  ItemCount: number
  Jumps: number
  ProfitPerJump: number
}
```

---

## Error Handling

Errors return HTTP 4xx/5xx with JSON body:

```json
{
  "error": "system not found: Jitaa"
}
```

Common errors:
- `400` — Invalid request (bad JSON, missing parameters)
- `401` — Authentication required (SSO endpoints)
- `503` — SDE not loaded yet (wait and retry)
- `500` — Internal error
