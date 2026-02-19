# Radius Scan

Radius Scan is the core flip scanner: buy low in one location, sell high in another, inside configurable jump scope.

## How Scope Works

- **Buy Radius**: systems where purchase side is searched.
- **Sell Radius**: systems where liquidation side is searched.
- Optional **min route security** filters route feasibility.

The engine fetches orders by region sets derived from these system envelopes.

## Main Inputs

| Parameter | Purpose |
|----------|---------|
| System | Home anchor system |
| Cargo Capacity | Position sizing by item volume |
| Buy/Sell Radius | Reachable market envelope |
| Min Margin | Minimum acceptable margin |
| Fee model | Legacy or split buy/sell fees |

Advanced filters:
- Min daily volume
- Max investment
- S2B / BfS flow thresholds
- S2B:BfS ratio bounds
- Min route security

## Calculation Pipeline

1. Fetch sell orders in buy envelope and buy orders in sell envelope.
2. Build best location pairs per type.
3. Compute fee-adjusted profitability.
4. Validate route reachability/jumps.
5. Apply execution-plan depth check (expected prices, safe qty, real margin).
6. Enrich history metrics (volume, trend, velocity).
7. Compute flow metrics and daily-profit proxy.

## Results

Typical columns:
- item
- buy/sell prices
- units
- total profit
- margin
- jumps / profit per jump
- daily volume / daily profit
- competitors
- expected fill/slippage fields

## Limits

Internal working set is capped (`MaxUnlimitedResults = 5000`) before heavy enrichment to protect performance.

## Notes

- Same-station market making is better handled in [[Station Trading]].
- Structure names can be enriched when `Include Structures` is enabled and auth access allows it.

## See Also

- [[Station Trading]]
- [[Region Arbitrage]]
- [[Execution Plan]]
