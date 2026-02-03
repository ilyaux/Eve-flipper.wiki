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

## System Search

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

### GET /api/stations

List stations in a system.

**Query Parameters:**
- `system` — System name

**Response:**
```json
[
  {
    "id": 60003760,
    "name": "Jita IV - Moon 4 - Caldari Navy Assembly Plant",
    "region_id": 10000002
  }
]
```

---

## Scanning

### POST /api/scan

Radius-based flip scan.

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
  "max_results": 100
}
```

**Response:** NDJSON stream with `FlipResult[]`

### POST /api/scan/multi-region

Cross-region arbitrage scan.

**Request:** Same as `/api/scan`

**Response:** NDJSON stream

### POST /api/scan/contracts

Contract arbitrage scan.

**Request:** Same as `/api/scan`

**Response:** NDJSON stream with `ContractResult[]`

### POST /api/scan/station

Station trading scan with advanced metrics.

**Request:**
```json
{
  "station_id": 60003760,
  "region_id": 10000002,
  "min_margin": 5,
  "sales_tax_percent": 8,
  "broker_fee": 3,
  "min_daily_volume": 5,
  "max_results": 100,
  "min_item_profit": 100000,
  "min_demand_per_day": 1,
  "avg_price_period": 90,
  "min_period_roi": 15,
  "bvs_ratio_min": 0.5,
  "bvs_ratio_max": 2.0,
  "max_pvi": 25,
  "max_sds": 50,
  "flag_extreme_prices": true
}
```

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
  "max_results": 50
}
```

**Response:** NDJSON stream with `RouteResult[]`

---

## Watchlist

### GET /api/watchlist

Get all watchlist items.

**Response:**
```json
[
  {
    "type_id": 34,
    "type_name": "Tritanium",
    "alert_min_margin": 10,
    "added_at": "2024-01-15T10:30:00Z"
  }
]
```

### POST /api/watchlist

Add item to watchlist.

**Request:**
```json
{
  "type_id": 34,
  "type_name": "Tritanium",
  "alert_min_margin": 10
}
```

### PUT /api/watchlist/{typeID}

Update alert threshold.

**Request:**
```json
{
  "alert_min_margin": 15
}
```

### DELETE /api/watchlist/{typeID}

Remove item from watchlist.

---

## History

### GET /api/scan/history

Get recent scan history.

**Response:**
```json
[
  {
    "id": 1,
    "scan_type": "radius",
    "system_name": "Jita",
    "results_count": 150,
    "top_profit": 50000000,
    "created_at": "2024-01-15T10:30:00Z"
  }
]
```

---

## Authentication (EVE SSO)

### GET /api/auth/login

Redirect to EVE SSO login page.

### GET /api/auth/callback

OAuth2 callback handler (internal use).

### GET /api/auth/status

Get current login status.

**Response (logged in):**
```json
{
  "logged_in": true,
  "character_id": 123456789,
  "character_name": "Your Character"
}
```

**Response (not logged in):**
```json
{
  "logged_in": false
}
```

### POST /api/auth/logout

Log out and clear session.

### GET /api/auth/character

Get character info (requires login).

**Response:**
```json
{
  "character_id": 123456789,
  "character_name": "Your Character",
  "wallet_balance": 1500000000,
  "orders": [...],
  "skills": {...}
}
```

---

## Data Types

### FlipResult
```typescript
{
  TypeID: number
  TypeName: string
  BuyPrice: number
  BuyStation: string
  SellPrice: number
  SellStation: string
  Profit: number
  MarginPercent: number
  UnitsToBuy: number
  BuyJumps: number
  SellJumps: number
  TotalJumps: number
  DailyVolume: number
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
  CTS: number           // Composite Trading Score
  PeriodROI: number     // Historical ROI
  BvSRatio: number      // Buy vs Sell ratio
  DOS: number           // Days of Supply
  SDS: number           // Scam Detection Score
  VWAP: number          // Volume-Weighted Avg Price
  PVI: number           // Price Volatility Index
  OBDS: number          // Order Book Depth Score
  IsHighRiskFlag: boolean
  IsExtremePriceFlag: boolean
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
- `503` — SDE not loaded yet (wait and retry)
- `500` — Internal error
