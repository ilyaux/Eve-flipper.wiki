# Industry Chain Optimizer

Industry tab compares **buy ready** vs **build** across full production tree and returns the cheapest path per node.

## What It Uses

- Blueprints/material trees from SDE
- Market prices from selected market scope
- ESI cost index for manufacturing job cost

## Market Scope

Pricing region is resolved from selected system/station:
1. selected manufacturing system region (preferred),
2. selected station region (fallback),
3. The Forge default fallback.

If station/structure is selected, station-level prices are used when available, with region fallback per item.

## Inputs

| Input | Meaning |
|------|---------|
| **Item** | Target product |
| **Runs** | Blueprint runs |
| **ME / TE** | Blueprint efficiencies |
| **System** | Manufacturing system |
| **Station/Structure (optional)** | Price lookup scope |
| **Facility Tax** | Installation tax component |
| **Structure Bonus** | Material reduction bonus |
| **Broker Fee / Sales Tax** | Used in sell-side profitability summary |
| **Own Blueprint** | If disabled, blueprint cost is added |
| **Blueprint Cost / BPO flag** | BPO amortized, BPC one-time |

## Output

### Summary
- Market buy cost
- Total build cost
- Optimal build cost
- Savings and savings %
- Sell revenue, profit, profit %
- ISK/hour
- Total job cost

### Material Tree
Each node shows:
- quantity
- buy price
- build cost
- build-vs-buy decision

### Shopping List
Flattened acquisition list for materials to buy.

From each row you can open [[Execution Plan]] for slippage/depth check.

## Job Cost Formula

`JobCost = EIV * SystemCostIndex * (1 + FacilityTax)`

EIV is based on adjusted prices and blueprint base material quantities.

## Known Limits

- No full invention/reaction planner parity for every chain.
- Market availability depends on current ESI liquidity.
- Items without usable blueprint path end up as buy-only nodes.

## API

| Endpoint | Purpose |
|---------|---------|
| `POST /api/industry/analyze` | Run chain analysis (NDJSON progress + result) |
| `GET /api/industry/search?q=` | Search items |
| `GET /api/industry/systems` | Systems with activity indices |
| `GET /api/industry/status` | Blueprint/status diagnostics |

## See Also

- [[Execution Plan]]
- [[Route Trading]]
