# War Tracker

War Tracker highlights regions with elevated PvP activity and estimates what to sell there.

Data source:
- kill activity from zKillboard
- market prices from ESI (Jita vs target region)

## What It Shows

### Hot regions
Regions are classified by hot score:
- `war`
- `conflict`
- `elevated`
- `normal`

Region cards show:
- kills/day proxy
- active players
- ISK destroyed
- top destroyed ship types

### Region opportunities
Inside region detail popup:
- ships/modules/ammo opportunities
- Jita price vs region price
- profit per unit, margin, estimated daily profit
- security class and jumps-from-Jita helper fields

`drone` demand is grouped into ammo/consumables view in frontend.

## Refresh and Cache

- Hot-zone cache freshness target: about 60 minutes.
- Full refresh endpoint streams progress (NDJSON).
- Refresh also precomputes fitting-demand profiles for hot regions.

## Profit Logic Notes

Opportunity profit uses fee-aware sell-side estimate (not raw region-minus-Jita only).
No-supply regions can be shown as "no competition" opportunities.

## Workflow

1. Open War Tracker tab.
2. Load or refresh data.
3. Open a region card for detailed opportunities.
4. Use "Find Arbitrage in Region" to jump into [[Region Arbitrage]] with `target_region` prefilled.

## See Also

- [[Region Arbitrage]]
- [[Route Trading]]
- [[Scam Detection]]
