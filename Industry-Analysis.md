# Industry Analysis

Industry Analysis is the **analysis** workspace inside the Industry tab.

It calculates:
- buy-ready market cost,
- full build cost tree,
- optimal buy-vs-build path,
- sell-side profitability after fees.

If you need planning/execution (tasks, jobs, ledger), see:
- [[Industry Jobs]]

If you need a practical workflow for jobs, see:
- [[Industry Jobs Guide]]

---

## How It Works (Backend)

### 1) Entry Endpoint

- `POST /api/industry/analyze`
- streamed NDJSON response:
  - `progress`
  - `result`
  - `error`

Request fields are validated/clamped:
- `runs`: `1..10000`
- `me`: `0..10`
- `te`: `0..20`
- `max_depth`: `1..20`
- fee/tax fields: `0..100`
- `station_id < 0` becomes `0`
- `blueprint_cost < 0` becomes `0`

### 2) Data Inputs

Analysis combines:
- SDE industry graph:
  - blueprint -> materials/products/time
  - product -> blueprint lookup
- ESI market prices:
  - min sell prices per type
- ESI adjusted prices:
  - for EIV/job cost calculations
- ESI industry system indices:
  - manufacturing cost index

### 3) Market Scope Resolution

Market pricing region is resolved as:
1. selected manufacturing system region,
2. selected NPC station region (fallback),
3. The Forge fallback.

If `station_id` is set:
- station/structure scoped prices are fetched,
- per-item fallback to region prices is applied if station liquidity is missing.

### 4) Recursive Tree Build

For target type:
- `total_quantity = runs * product_quantity_per_blueprint_run`
- tree depth is capped by `max_depth`

For each buildable node:
- runs needed:
  - `runs_needed = ceil(required_qty / blueprint_product_qty)`
- materials with ME + structure bonus are computed in one pass:
  - `final_qty = max(runs_needed, ceil(base_qty * runs_needed * (1 - ME/100) * (1 - structure_bonus/100)))`

### 5) Cost Model

For each node:
- `buy_price` = min sell order price * required qty
- children are evaluated first (bottom-up)

Build cost:
- `material_cost` = sum(child optimal acquisition costs)
- `job_cost = EIV * system_cost_index * (1 + facility_tax/100)`
- `build_cost = material_cost + job_cost`

Decision:
- if `buy_price > 0 && buy_price < build_cost`, choose buy
- otherwise choose build

Important:
- `EIV` uses **base blueprint material quantities** (before ME reductions), matching EVE behavior.

### 6) Final Economics

Top-level metrics:
- `market_buy_price = target_min_sell * total_quantity`
- `optimal_build_cost` from tree decision
- optional blueprint cost inclusion:
  - BPO mode: `blueprint_cost / runs` (amortized)
  - BPC mode: full one-time add

Sell-side:
- `sell_revenue = market_buy_price * (1 - sales_tax_percent/100) * (1 - broker_fee/100)`
- `profit = sell_revenue - optimal_build_cost`
- `profit_percent = profit / optimal_build_cost * 100`
- `isk_per_hour = profit / (manufacturing_time_seconds / 3600)`

Additional:
- `total_job_cost` is summed across all built nodes
- `savings = market_buy_price - optimal_build_cost`

### 7) Output Shape

Main output includes:
- summary economics,
- `material_tree`,
- `flat_materials` shopping list,
- `region_id`/`region_name` used for pricing,
- blueprint-cost inclusion amount.

### 8) Search Endpoint

- `GET /api/industry/search?q=&limit=`

Returns matching items with `has_blueprint`.
Sort priority:
1. items with blueprint first,
2. relevance (exact > prefix > contains),
3. alphabetical.

---

## Frontend Behavior (Analysis Workspace)

Industry tab has two internal workspaces:
- `Analysis`
- `Jobs`

This page documents `Analysis`.

### 1) Settings Panel

Main controls:
- item search (`type_id`)
- `runs`
- `ME` / `TE`
- `system_name`
- optional `station_id`
- `facility_tax`
- `structure_bonus`
- `broker_fee`
- `sales_tax_percent`
- blueprint ownership block:
  - `own_blueprint`
  - optional `blueprint_cost`
  - `BPO/BPC` mode

SSO-aware station behavior:
- loads NPC stations by system
- optional structure inclusion and selection when logged in

### 2) Analyze Execution

`Analyze` sends `POST /api/industry/analyze` and consumes stream progress.

On success:
- `result` is stored,
- analysis cards and tree/list views are rendered.

### 3) Result Views

Two result modes:
- `Tree`:
  - recursive material graph with build/buy decisions
- `Shopping`:
  - flat materials list
  - clipboard and CSV export
  - direct handoff to [[Execution Plan]]

Summary cards show:
- market price
- optimal build cost
- savings
- profit
- ISK/hour
- manufacturing time
- sell revenue
- total job cost with SCI context

---

## Known Limits

- Analysis is cost/economics focused; scheduling/execution is in [[Industry Jobs]].
- Market quality depends on currently visible ESI liquidity.
- Structure-scoped pricing falls back to regional prices per item when station depth is missing.
- Items without usable blueprint path become buy-side leaf nodes.

---

## Related Pages

- [[Industry Chain Optimizer]]
- [[Industry Jobs]]
- [[Industry Jobs Guide]]
- [[Execution Plan]]
