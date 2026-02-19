# Route Trading

Route Trading (Route Builder) finds multi-hop trade chains with beam search.

Cross-region routes are supported.

## Inputs

| Parameter | Purpose |
|----------|---------|
| Start System | Route anchor |
| Min Hops / Max Hops | Route depth bounds |
| Cargo Capacity | Position sizing |
| Min Margin | Per-hop quality floor |
| Min Route Security | Route safety constraint |
| Fee model | Legacy or split buy/sell fees |

## Search Model

1. Build reachable system envelope from start system and hop budget.
2. Select nearest reachable regions (bounded by engine cap).
3. Fetch buy/sell books for those regions.
4. Build best per-system opportunities.
5. Expand candidates with beam search.
6. Deduplicate and rank by total profit.

Engine safeguards include internal caps (including route result cap) to keep scans responsive.

## Output

Each route includes:
- hop sequence
- total profit
- total jumps
- profit per jump
- hop count

Route details include per-hop buy/sell info, units, jumps, and actions:
- set waypoint (requires login)
- open execution plan popup for hop check

## Tips

- Start with smaller hop ranges, then expand.
- Use `Profit/Jump` when travel time is your bottleneck.
- Re-check execution depth on large-volume hops.

## See Also

- [[Radius Scan]]
- [[Region Arbitrage]]
- [[Execution Plan]]
