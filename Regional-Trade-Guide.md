# Regional Trade Guide

This page is a practical "how to use it" guide for the **Regional Trade** tab.

For backend implementation details, formulas, and API fields, see:
- [[Regional Trade]]

---

## What Regional Trade Is For

Regional Trade is for cross-region day trading:
1. Buy in source markets.
2. Haul to one target marketplace system.
3. Sell fast (Instant mode) or place sell orders (Sell Order mode).

If you only trade inside one station, use [[Station Trading]].
If you want local radius flips, use [[Radius Scan]].

---

## Before Your First Scan

Checklist:
1. Set your character fee profile (tax/broker) correctly.
2. Set realistic `cargo_capacity`.
3. Choose destination market system in `target_market_system` (required).
4. Start with low-risk filters first, then tighten.

Important:
- Scan button stays disabled until `target_market_system` is set.

---

## 2-Minute First Setup

Use this baseline to get first valid results quickly:

1. Open **Regional Trade** tab.
2. Set:
   - `system_name = Jita`
   - `source_regions mode = Major Hubs`
   - `target_market_system = Jita`
   - `target_market_location_id = 0` (any station in target system)
   - `cargo_capacity = 350000`
   - `min_margin = 10`
   - `min_item_profit = 15000000`
   - `min_period_roi = 0`
   - `max_dos = 0`
   - `min_demand_per_day = 3`
   - `purchase_demand_days = 0.5`
   - `avg_price_period = 30`
   - `sell_order_mode = false` (Instant mode)
3. Click **Scan**.
4. Sort hub groups by `Period` or `Now`.

---

## Understanding Core Controls

## Source Regions Mode

`source_regions` has 3 modes:
- `Major Hubs`: predefined region set.
- `By Buy Radius`: regions are derived from `buy_radius` around your current system.
- `Single Region`: one explicit source region.

Common confusion:
- If mode is not `By Buy Radius`, the buy radius field is not shown because it is not the active source-scope model.

## Target Marketplace System and Location

- `target_market_system` defines where you plan to sell.
- `target_market_location_id`:
  - `0`: any station in that system.
  - specific ID: exact station/structure only.

Common confusion:
- "I only get Jita rows" usually means target marketplace is set to Jita, so destination is intentionally constrained there.

## Revenue Mode

- `Instant`:
  - evaluates executable now-side revenue.
  - more conservative, faster turnover.
- `Sell Order`:
  - uses lowest ask logic at destination.
  - often higher projected profit, higher execution risk.

`purchase_demand_days` is especially important in Sell Order mode.

## Key Filters

- `min_margin`: minimum now margin.
- `min_period_roi`: minimum period ROI.
- `max_dos`: maximum Days of Supply.
- `min_demand_per_day`: minimum blended demand/day.
- `min_item_profit`: minimum ISK profit gate.

Important behavior:
- `max_dos = 0` means DOS filter is disabled.

---

## Reading Regional Trade Results

Most useful columns for decision-making:

1. `DayPeriodProfit` and `DayNowProfit`
2. `DayROIPeriod`
3. `DayTargetDOS`
4. `DayTargetDemandPerDay`
5. `DayCapitalRequired`
6. `DayShippingCost`
7. `DayTradeScore`

Quick interpretation:
- High profit + acceptable DOS + solid demand/day is usually better than pure high margin with weak demand.

---

## Example Configs

## Example A: Safe High-Sec Regional Flow

Goal: stable volume, lower routing risk.

Settings:
- `source_regions mode = Major Hubs`
- `target_market_system = Jita`
- `min_route_security = 0.45`
- `sell_order_mode = false`
- `min_demand_per_day = 5`
- `max_dos = 45`

## Example B: Sell-Order Restock Style

Goal: list in constrained destination markets.

Settings:
- `sell_order_mode = true`
- `purchase_demand_days = 0.5`
- `min_demand_per_day = 3`
- `max_dos = 0` (disabled initially)
- review `DayTargetDOS` manually and tighten later

## Example C: Capital-Controlled Scan

Goal: avoid over-allocation into expensive rows.

Settings:
- `max_investment = 1_500_000_000`
- `cargo_capacity` aligned to ship/freight plan
- `min_item_profit` higher than your hauling threshold

## Example D: Category-Focused Scan

Goal: reduce noise and focus on known item families.

Settings:
- use `category_ids` chips in Advanced Filters
- keep only categories you actively trade

---

## Common Issues and Fixes

## "I selected by buy radius, but I cannot find radius"

Fix:
- In Regional Trade, radius input appears only when source mode is `By Buy Radius`.

## "No matter what I set, I only see Jita"

Possible reason:
- `target_market_system` is Jita, so destination is constrained to Jita.

Fix:
- change `target_market_system`, or keep Jita and treat this as intentional destination focus.

## "Scan gives no rows"

Check:
1. target marketplace system is set.
2. filters are not too strict.
3. cargo and max investment are not over-constraining quantity.
4. structure toggle matches your access/token state.

## "Rows disappear with cargo limit"

Reason:
- purchase units can drop to zero after sequential caps.

Fix:
- increase cargo or reduce strict filters, and inspect `DayCapitalRequired` plus volume-heavy items.

---

## Recommended Learning Path

1. Start in Instant mode with broad filters.
2. Learn how `DayTargetDOS` and demand/day behave.
3. Add `max_dos` and higher `min_demand_per_day`.
4. Move to Sell Order mode with `purchase_demand_days = 0.5`.
5. Add category focus and capital controls.

---

## Related Pages

- [[Regional Trade]]
- [[Radius Scan]]
- [[Station Trading]]
- [[Route Trading]]
- [[Execution Plan]]
