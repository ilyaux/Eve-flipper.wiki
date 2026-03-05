# Station Trading Guide

This page is a practical "how to use it" guide for the **Station Trading** tab.

For implementation details, formulas, and API behavior, see:
- [[Station Trading]]
- [[Station AI Chat]] (alpha)

---

## What Station Trading Is For

Station Trading is for same-location maker trading:
1. Place buy orders at the bid side.
2. Wait for fills.
3. Relist at the ask side.

Use this mode when you want:
- less hauling,
- more order management,
- stable hub liquidity.

If you want cross-system hauling flips, use [[Radius Scan]].
If you want destination-constrained day-trade flow, use [[Regional Trade]].

---

## Before Your First Scan

Checklist:
1. Log in with ESI if you want structure support and fee auto-fill.
2. Set realistic fees (tax/broker or split fees).
3. Pick scan scope (single station, all stations in region, or radius).
4. Start with broad filters first, then tighten.

---

## 2-Minute First Setup

Use this baseline to get first useful rows quickly:

1. Open **Station Trading** tab.
2. Set:
   - `system_name = Jita`
   - `selected station = All stations`
   - `radius = 0`
   - `min_margin = 5`
   - `min_daily_volume = 5`
   - `min_item_profit = 0`
   - `cts_profile = balanced`
   - `avg_price_period = 90`
   - `max_sds = 50`
3. Keep structures off for first run (`include_structures = false`).
4. Click **Scan**.
5. Sort by `CTS`, then manually review `DailyProfit`, `SDS`, `PeriodROI`.

---

## Choosing Scope Mode

Station Trading has 3 practical modes:

1. Single station:
   - `radius = 0`
   - pick exact station/structure
   - best when you actively trade one location

2. All stations in one region:
   - `radius = 0`
   - select `All stations`
   - best for finding overlooked stations in same region

3. Radius mode:
   - `radius > 0`
   - scans systems within N jumps from selected system
   - best for local hub clusters and structure mixes

---

## Core Controls That Matter Most

## Profit and flow gates

- `min_margin`: hard margin gate
- `min_item_profit`: minimum ISK per unit
- `min_daily_volume`: removes dead markets
- `min_s2b_per_day`: minimum demand-side flow
- `min_bfs_per_day`: minimum supply-side flow

## Risk profile

- `avg_price_period`: history window for `PeriodROI`
- `min_period_roi`: spread quality floor
- `max_pvi`: volatility cap
- `max_sds`: manipulation risk cap
- `bvs_ratio_min/max`: flow-balance guard

## Price guard

- `limit_buy_to_price_low`:
  - rejects rows where buy price is above historical low buffer

---

## How To Read Results

Most important fields:

1. `CTS`: overall quality score.
2. `DailyProfit`: conservative daily realizable estimate.
3. `SDS`: scam/manipulation risk score (lower is safer).
4. `PVI`: volatility (lower is steadier).
5. `PeriodROI`: historical intraday spread quality.
6. `S2BPerDay`, `BfSPerDay`, `S2BBfSRatio`: directional liquidity.
7. `CanFill`, `FilledQty`, `ExpectedBuyPrice`, `ExpectedSellPrice`: execution realism.

Important:
- `TotalProfit` is full-book notional, not a daily expectation.
- for operations planning, trust `DailyProfit` and execution fields first.

---

## Example Configs

## Example A: Safe hub mode

Goal: stable, lower-risk rows.

Settings:
- `cts_profile = defensive`
- `min_margin = 10`
- `min_daily_volume = 10`
- `min_period_roi = 5`
- `max_pvi = 30`
- `max_sds = 30`

## Example B: Balanced scanner

Goal: enough volume, broader ideas.

Settings:
- `cts_profile = balanced`
- `min_margin = 5`
- `min_daily_volume = 5`
- `min_s2b_per_day = 1`
- `max_sds = 50`

## Example C: Aggressive search

Goal: more candidates, manual vetting.

Settings:
- `cts_profile = aggressive`
- `min_margin = 2`
- `min_daily_volume = 0`
- `max_sds = 100`
- review rows manually before placing orders

---

## Structures in Station Trading

How it works:
1. Enable `Include Structures` (requires login).
2. Scan in radius/all-station scope for broader structure coverage.
3. If structure access is private, unresolved rows may be skipped.

If structure list looks empty:
- verify ESI login is active,
- verify your character has visibility/access,
- test with NPC-only first (`include_structures = false`) to confirm baseline.

---

## Common Issues and Fixes

## "No rows returned"

Check:
1. filters are not too strict (`min_margin`, `max_sds`, `min_period_roi`).
2. scope is not too narrow (single station can be sparse).
3. fee settings are realistic.

## "Rows look great but don't execute well"

Use execution fields:
- check `CanFill`, `FilledQty`, `Expected*Price`, slippage.
- prioritize rows where `RealMarginPercent` stays healthy.

## "Cache stale message appears"

This is normal when ESI cache window expires.

Use:
- Auto-refresh toggle, or
- `Reboot cache` then rescan.

## "Too much noise"

Tighten in this order:
1. `min_daily_volume`
2. `max_sds`
3. `min_period_roi`
4. `max_pvi`

---

## Recommended Workflow

1. Run broad balanced scan.
2. Hide obvious bad rows (`ignored`/`done`).
3. Sort by `CTS` then review execution fields.
4. Save preset for your playstyle.
5. Use auto-refresh when actively trading.

---

## Related Pages

- [[Station Trading]]
- [[Station AI Chat]]
- [[Radius Scan]]
- [[Execution Plan]]
- [[Scam Detection]]
