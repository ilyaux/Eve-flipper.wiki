# Region Arbitrage

Region Arbitrage (multi-region scan) finds cross-region price gaps using a **system-centered** scope.

## Scope Model

Input starts from **home system**, not manual home region.

Two modes:

1. **Target Region set**
- Buy side: regions derived from Buy Radius around home system
- Sell side: only selected target region

2. **Target Region empty**
- Buy side: regions from Buy Radius
- Sell side: regions from Sell Radius

So scan coverage is dynamic and depends on current system/radii/security filter.

## Inputs

- System
- Buy/Sell radius (when target region is empty)
- Target region (optional, by region name)
- Cargo, margin, fee model
- Advanced filters (volume/investment/flow/security)

## What It Computes

For each item pair:
- best buy-side location in buy scope
- best sell-side location in sell scope
- fee-adjusted profit and margin
- route jumps and profit per jump
- execution-aware profitability (depth/slippage)
- history/flow metrics where available

## Output Notes

- Results are sorted by real profit KPI and can be re-sorted in UI.
- As with other scans, heavy internal result sets are capped for stability.

## Practical Use

- Use empty target region for exploration.
- Set target region for focused logistics routes.
- Combine with min-route-security and max-investment filters for risk control.

## See Also

- [[Radius Scan]]
- [[Route Trading]]
- [[Execution Plan]]
