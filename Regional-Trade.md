# Regional Trade

Regional Trade is the current cross-region day-trader scanner (the old "Region Arbitrage" flow was replaced).

This mode is focused on:
- finding source markets to buy from,
- selecting one destination marketplace system/station,
- sizing purchase volume by demand, cargo, and capital,
- ranking opportunities by period profit, ROI, and liquidity quality.

If you need a step-by-step practical walkthrough with examples, see:
- [[Regional Trade Guide]]

---

## How It Works (Backend)

### 1) Entry Endpoint

- `POST /api/scan/regional-day`
- request is parsed via `parseScanParams`
- required field: `target_market_system` (request is rejected without it)

If `include_structures=true` and the user has valid SSO token, backend also enables authenticated structure market fetch.

### 2) Scope Resolution

The server resolves region scopes before scanning:

- **Source side (buy regions)**:
  - from `source_regions` if provided,
  - otherwise from `buy_radius` around `system_name`.
- **Target side (sell regions)**:
  - forced to target marketplace system region when `target_market_system` is set.

So Regional Trade is still system-anchored, but with explicit source-region control and explicit destination marketplace.

`min_route_security` is applied when radius-based system envelopes are resolved.

### 3) Raw Market Scan Stage

Regional Trade reuses `ScanMultiRegion(...)` as raw data stage:

- source-side sell orders,
- target-side buy orders,
- target-side sell orders (for demand/supply split and sell-order mode),
- optional source-side private structure sell orders via authenticated structure endpoint.

Then rows are filtered for:
- market-disabled item types,
- structure inclusion toggle.

### 4) Inventory/Orders Snapshot Stage (Optional)

If user is logged in, backend loads:
- character assets in target scope,
- active sell orders in target scope.

These quantities are used as coverage offsets so Regional Trade does not over-buy items the user already has/listed.

### 5) Regional Day Trader Math (`BuildRegionalDayTrader`)

#### Period and DoD defaults

- `periodDays = avg_price_period`, fallback `14`
- `purchase_demand_days`:
  - uses request value when `> 0`
  - fallback `0.5` in `sell_order_mode`
  - fallback `1.0` in instant mode

#### Price model

For each raw flip row:

- source buy reference (`sourceAvgPrice`) is stabilized from:
  - expected buy price,
  - fallback buy price,
  - source history,
  - robust outlier guards.

- target "now" price (`targetNowPrice`):
  - **Instant mode**: expected sell / best executable bid context.
  - **Sell Order mode**: `target_lowest_sell` (lowest ask), fallback to target historical average.

- target period price (`targetPeriodPrice`) is built from robust target history and softly anchored to live market context.

#### Demand model

`targetDemandPerDay` is blended from:
- live side-flow (`S2BPerDay`),
- target historical demand/day,
- daily volume fallback.

Blend is stabilized with divergence checks and capped against observed history so extreme flow spikes do not dominate.

#### Purchase sizing pipeline

Base:
- `purchaseUnits = UnitsToBuy`
- in `sell_order_mode`, base becomes `SellOrderRemain` (source liquidity)

Then sequential caps:
1. **DoD cap**: `ceil(targetDemandPerDay * purchase_demand_days)`
2. **Cargo cap**: `floor(cargo_capacity / item_volume)` (applies in all modes)
3. **Max investment cap**: by effective unit cost
4. **Inventory coverage offset**: subtract assets + active sells already in scope

If result `<= 0`, row is dropped.

#### Profit and ROI

Shipping:
- `shippingCost = shipping_cost_per_m3_jump * volume * purchaseUnits * jumps`

Unit profits:
- `unitNowProfit = targetNowPrice * sellRevenueMult - sourceAvgPrice * buyCostMult`
- `unitPeriodProfit = targetPeriodPrice * sellRevenueMult - sourceAvgPrice * buyCostMult`

Position profits:
- `nowProfit = unitNowProfit * purchaseUnits - shippingCost`
- `periodProfit = unitPeriodProfit * purchaseUnits - shippingCost`

Capital:
- `capitalRequired = sourceAvgPrice * buyCostMult * purchaseUnits`

Margins:
- `marginNow = unitNowProfit / effectiveUnitCost * 100`
- `marginPeriod = unitPeriodProfit / effectiveUnitCost * 100`

ROI denominator uses deployed capital plus shipping, with minimum floors:
- `200,000 ISK` floor in instant mode
- `1,000,000 ISK` floor in sell-order mode

ROI is clamped to `[-10000%, +10000%]`.

#### Filter semantics (important)

- `min_margin` checks **now margin** (not period margin)
- `min_period_roi` checks period ROI
- `min_demand_per_day` checks blended demand
- `max_dos`:
  - `0` means disabled
  - `>0` filters high DOS rows
- `min_item_profit` currently uses soft AND:
  - row is dropped only if **both** now and period profit are below threshold

#### Supply / DOS

- `targetSupplyUnits` uses target sell supply if present,
  else fallback from `BfSPerDay` and lookahead window.
- `targetDOS = targetSupplyUnits / targetDemandPerDay` (capped at `9999`).

#### Trade score

`trade_score` (0..100) combines:
- profitability (`roi_period`, `margin_period`)
- liquidity (`demand/day`, `DOS`)
- confidence (history coverage, volatility DRVI, price dislocation, flow balance)
- penalties for unstable/thin setups and bonuses for stable liquid setups.

### 6) Output and Sorting

Backend returns flattened rows with Regional Day fields (`Day*`) for the unified table.

Sort order:
- primary: period profit descending
- fallback: now profit descending

Rows are grouped by source hub in UI (frontend behavior).

Server also:
- writes scan history (`type = "region"`),
- stores regional-day rows for history restore/details,
- runs watchlist alert checks on returned rows.

---

## Frontend Behavior (Regional Trade Tab)

Regional Trade uses dedicated parameter layout + dedicated table profile.

### Route Card

- `Source Regions` mode:
  - `Major Hubs` (predefined set: The Forge, Domain, Sinq Laison, Metropolis, Heimatar)
  - `By Buy Radius` (uses `buy_radius`)
  - `Single Region` (one explicit source region)
- `Target Marketplace System` (required to scan)
- `Target Marketplace Location`:
  - `Any station in system` or exact station/structure
- `Include Structures` toggle (inside system selector)
- `Ignored systems` button (system blacklist popup)
- `Security` filter (`min_route_security`)
- `Cargo` field

When target system changes, frontend reloads available stations/structures and clears invalid selected location IDs.

### Filters Card

- `Min Item Profit`
- `Min Period ROI`
- `Max DoS`
- `Min Demand/Day`
- `Purchase DoD`
- `Period (days)` (`avg_price_period`)
- `Min Order Margin`
- Revenue mode switch:
  - `Instant`
  - `Sell Order` (uses lowest ask logic)

On first Region tab init, UI currently forces `min_period_roi = 0` and applies region defaults (`min_demand_per_day`, `max_dos`, `purchase_demand_days`) when missing.

### Fees Card

- legacy single-fee mode, or
- split buy/sell fee mode
- `ESI Skills` button auto-fills tax/broker from character skills

### Advanced Filters

- `min_daily_volume`
- `max_investment`
- `shipping_cost_per_m3_jump`
- `min_s2b_per_day`
- `min_bfs_per_day`
- `min_s2b_bfs_ratio`
- `max_s2b_bfs_ratio`
- `category_ids` multi-select chips

### Scan, cache, and auto-refresh

- Scan button is disabled until `target_market_system` is set.
- Region tab has `Auto-refresh` toggle.
- Auto-refresh checks cache expiry and rescans when expired.
- Cooldown prevents refresh loops on unchanged stale snapshots.
- Table shows cache badge + stale state + reboot cache action.
- Last region scan rows are persisted to local storage and can be restored in the tab.

### Results Table (Region Profile)

Regional Trade uses `columnProfile="region_eveguru"` with region-specific columns including:

- security, item, buy/sell station
- purchase units, source units
- target demand/day, target supply units, target DOS
- assets, active orders
- source avg, target now, target period price
- now profit, period profit
- ROI now, ROI period
- capital required, shipping cost, ISK/(m3*jump), trade score

Extra UI behavior:
- grouped by source system (collapsible groups)
- group sorting mode: `Period`, `Now`, `Score`
- item filter popup: category/group/security
- hidden rows manager
- column show/hide and order customization
- CSV export and table copy

---

## API Request Example

```json
{
  "system_name": "Jita",
  "source_regions": ["The Forge", "Domain"],
  "target_market_system": "Jita",
  "target_market_location_id": 60003760,
  "buy_radius": 20,
  "cargo_capacity": 350000,
  "min_margin": 10,
  "min_item_profit": 15000000,
  "min_period_roi": 0,
  "max_dos": 0,
  "min_demand_per_day": 3,
  "purchase_demand_days": 0.5,
  "avg_price_period": 30,
  "sell_order_mode": true,
  "include_structures": true
}
```

Response is NDJSON:
- progress events,
- final `result` with flattened Regional Trade rows (`Day*` metrics included).

---

## Practical Notes

- If you want "best destination inside one market system", leave `target_market_location_id = 0`.
- If you want strict one-station destination, set exact `target_market_location_id`.
- `max_dos = 0` means no DOS filter.
- `purchase_demand_days` is the main volume throttle for sell-order mode parity testing.

---

## Related

- [[Radius Scan]]
- [[Route Trading]]
- [[Execution Plan]]
- [[API Reference]]
