# Station Trading

Station Trading scans same-location maker opportunities:
- place buy orders at the bid side,
- resell at the ask side,
- rank by spread quality, liquidity, volatility, and manipulation risk.

It is not regional hauling. It is station/structure order-book trading.

If you need a practical setup walkthrough with examples, see:
- [[Station Trading Guide]]
- [[Station AI Chat]] (alpha assistant docs)

---

## How It Works (Backend)

### 1) Entry Endpoint

- `POST /api/scan/station`
- streamed response (NDJSON): progress events + final result payload

Core request supports:
- scope: `system_name + radius`, or `station_id`, or `station_id=0 + region_id` (all stations in region)
- fees: unified or split buy/sell fees
- station filters and risk filters
- optional `include_structures` + `structure_ids`
- optional `ignored_system_ids`

### 2) Scope Resolution

The server builds scan scope in three modes:

- radius mode:
  - if `radius > 0` and `system_name` is set
  - collects all systems within radius
  - collects all NPC stations in those systems
  - can include structures in allowed systems when structure scan is enabled
- single station mode:
  - `radius = 0` and `station_id > 0`
  - scans only that location
- all-stations mode:
  - `radius = 0` and `station_id = 0`
  - scans full region station universe

`ignored_system_ids` are applied before station set building.

### 3) Order Collection and Grouping

Engine fetches full regional orderbook (`order_type=all`) and groups orders by:
- `locationID`
- `typeID`

Each group must have both:
- buy orders
- sell orders

Rows with market-disabled types are removed early.

### 4) Base Maker Economics

For each `(station, type)` group:

- `BuyPrice` = highest buy order (best bid)
- `SellPrice` = lowest sell order (best ask)
- `Spread` = `SellPrice - BuyPrice`

Fee model uses normalized multipliers:

```text
buyCostMult = 1 + (buyBroker + buyTax)/100
sellRevenueMult = 1 - (sellBroker + sellTax)/100
```

Legacy unified mode maps to:
- buy side: broker only
- sell side: broker + sales tax

Split mode uses explicit buy/sell broker and tax fields.

Per-unit economics:

```text
effectiveBuy  = BuyPrice  * buyCostMult
effectiveSell = SellPrice * sellRevenueMult
ProfitPerUnit = effectiveSell - effectiveBuy
MarginPercent = ProfitPerUnit / effectiveBuy * 100
```

Early hard checks:
- positive profit
- `min_margin`
- `min_item_profit` (pre-history pass)
- sanity guard for absurd books (`bestBid < 1% of bestAsk`)

### 5) Liquidity and Baseline Metrics

Base row includes:
- order counts and order volumes on both sides
- `CapitalRequired` (cycle capital)
- `OBDS`, `CI`
- initial `NowROI` fallback from margin

Important:
- `TotalProfit` is later computed as full-book notional (`ProfitPerUnit * min(buyDepth, sellDepth)`), not daily expected PnL.

### 6) Working-Set Caps

Before history enrichment:
- rows are proxy-ranked by a legitimacy-aware score:
  - capped margin contribution
  - min side depth
  - order-count bonus
- enrichment working set is capped to `5000` (`MaxUnlimitedResults`)

After all filters and scoring:
- final output is capped to top `1500` rows (`maxStationReturnedResults`)

### 7) History Enrichment and Advanced Math

History is fetched per unique `typeID` (deduplicated) in target region.

If history is missing:
- history-dependent fields are zeroed
- row may still survive only if no history-dependent filters are active

When history exists, pipeline computes:

#### 7.1 Region-to-Station Flow Scaling

Region flow baseline:
- `regionFlowPerDay = avgDailyVolume(last 7 days)`

Then scaled to station share:

```text
stationShare = (buyDepth + sellDepth) / fullRegionDepthByType
flowPerDay   = regionFlowPerDay * clamp(stationShare, 0..1)
DailyVolume  = round(flowPerDay)
```

This avoids inflating non-hub stations with raw region totals.

#### 7.2 Side-Flow Split (S2B/BfS)

Engine estimates directional daily flow with mass-balance:
- output always satisfies `S2B + BfS = totalFlow`
- neutral fallback when directional signal is weak
- one-sided book guards keep both sides non-zero

Then computes:
- `S2BPerDay`
- `BfSPerDay`
- `S2BBfSRatio`

And legacy aliases:
- `BuyUnitsPerDay`
- `SellUnitsPerDay`
- `BvSRatio`

#### 7.3 Daily Share and Realizable Daily Profit

Side flows are converted to conservative per-player daily share using harmonic queue model:
- deeper queue positions get less fill share than top-of-book

Baseline:

```text
dailyShare = min(harmonicShare(S2B), harmonicShare(BfS))
TheoreticalDailyProfit = ProfitPerUnit * dailyShare
```

Execution-aware pass then attempts safe profitable quantity from live depth.

If safe execution evidence exists:
- updates expected buy/sell prices
- computes `ExpectedProfit`, `RealProfit`, `RealMarginPercent`
- `NowROI` becomes execution-aware
- `DailyProfit` uses realizable execution result

If no execution evidence:
- fallback realizability factor uses confidence + competition penalty
- `DailyProfit` stays conservative and never exceeds theoretical maker baseline

#### 7.4 Risk and Quality Metrics

- `VWAP` (30d volume-weighted price)
- `PVI` field stores DRVI (daily range volatility index, 30d)
- `PeriodROI` = median daily intraday spread ROI over selected period
- `SDS` (scam detection score)
- `CTS` (composite score, 0..100)
- confidence score/label (`low|medium|high`)
- risk flags (`IsHighRiskFlag`, `IsExtremePriceFlag`)

### 8) Post-History Filters

After enrichment, engine applies final filters:

- history-required guard when any history-dependent filter is active
- `min_margin` (execution-aware margin if available)
- `min_item_profit` (execution-aware when available)
- `min_daily_volume`
- `min_s2b_per_day` (or legacy alias `min_demand_per_day`)
- `min_bfs_per_day`
- `min_period_roi`
- ratio bounds (`bvs_ratio_min`, `bvs_ratio_max`) against `S2BBfSRatio`
- `max_pvi`
- `max_sds`
- `limit_buy_to_price_low`:
  - drop if `BuyPrice > PriceLow * 1.1`

Final sort is by `CTS` descending.

---

## Frontend Behavior (Station Trading Tab)

### Scan Scope UI

The tab supports:
- system selection
- station selection (`All stations` or exact location)
- station radius (`0..50`)
- optional system blacklist button (`ignored_system_ids`)

Scope behavior:
- `radius > 0`: radius scan
- `radius = 0` + specific station: single-station scan
- `radius = 0` + `All stations`: region-wide station scan

### Structures Toggle

If logged in, user can enable `Include Structures`.

Frontend behavior:
- loads structure list for selected system/region
- in single-station mode, scan remains strict to selected row
- in radius/all-scopes, structures can be included via `structure_ids` and server-side allowed-system expansion

Private or inaccessible structures are skipped if names cannot be resolved.

### Filters and Profiles

Main filters:
- `min_margin`
- `min_daily_volume`
- `min_item_profit`

Advanced filters:
- `min_s2b_per_day`
- `min_bfs_per_day`
- `avg_price_period`
- `min_period_roi`
- `bvs_ratio_min/max`
- `max_pvi`
- `max_sds`
- `limit_buy_to_price_low`
- `flag_extreme_prices`
- `cts_profile` (`balanced|aggressive|defensive`)

Fee modes:
- unified fees
- split buy/sell fees

### Presets

Built-in station presets:
- conservative
- normal
- aggressive

Custom presets are tab-scoped (`station`) and saved in local storage through the shared preset system.

### Auto-Refresh and Cache

Station tab has:
- auto-refresh toggle
- cache badge (fresh/stale countdown)
- cache reboot action

Auto-refresh logic:
- checks every 15 seconds
- rescans only when cache expiry is reached
- has per-snapshot cooldown (90 seconds) to avoid loop spam

Server returns `cache_meta` with:
- revision
- last refresh time
- next expiry time
- ttl bounds
- stale flag

### Results UX

Table behavior:
- default ranking by `CTS`
- manual column sort
- pagination (100 rows/page)
- hidden-row states (`done` / `ignored`) persisted via station trade state API
- watchlist actions
- quick in-game actions (open market / set waypoint)
- execution calculator drawer per row

Dev-only operator panel exists in development builds and is not part of regular user flow.

---

## Practical Usage Flow

1. Set system and scope mode (single station, all stations, or radius).
2. Start with `normal` preset.
3. Enable structures only when needed and logged in.
4. Tighten risk filters (`max_sds`, `max_pvi`, `min_period_roi`) if you get noisy results.
5. Prioritize rows with:
   - strong `CTS`
   - healthy `S2B/BfS`
   - low `SDS`
   - realistic `DailyProfit`
6. Validate row in execution calculator before committing large capital.

---

## API Request Example

```json
{
  "system_name": "Jita",
  "radius": 5,
  "min_margin": 5,
  "sales_tax_percent": 8,
  "broker_fee": 3,
  "split_trade_fees": false,
  "min_daily_volume": 5,
  "min_item_profit": 0,
  "min_s2b_per_day": 1,
  "min_bfs_per_day": 0,
  "avg_price_period": 90,
  "min_period_roi": 0,
  "bvs_ratio_min": 0,
  "bvs_ratio_max": 0,
  "max_pvi": 0,
  "max_sds": 50,
  "limit_buy_to_price_low": false,
  "flag_extreme_prices": true,
  "include_structures": false
}
```

Response stream:
- progress lines during scan
- final `result` with rows + `cache_meta`

---

## Related

- [[Execution-Plan]]
- [[Metrics-Reference]]
- [[Scam-Detection]]
- [[EVE-SSO-Login]]
- [[API-Reference]]
