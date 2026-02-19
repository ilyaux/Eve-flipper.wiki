# Contract Scanner

Contract Scanner analyzes **public item-exchange contracts** and compares contract price vs market liquidation value.

It supports two modes:
- **Instant liquidation**: evaluates what can be sold immediately into buy-book depth inside sell scope
- **Horizon mode**: estimates conservative liquidation over hold period with confidence and carry cost

## Scope and Data Flow

Contract scan is **system + radius based** (not manual region picker):

1. Resolve home system from input.
2. Build buy scope from **Buy Radius** (and optional security constraint).
3. Fetch contracts from regions intersecting buy scope.
4. In instant mode, build sell scope from **Sell Radius** and fetch buy-book depth there.
5. Evaluate only reachable contracts (pickup system must be inside buy scope).

## Parameters

Global scan params (shared with other tabs) still apply:
- System
- Buy Radius
- Sell Radius (important for instant mode)
- Min Margin
- Fee model (legacy or split buy/sell fees)
- Min route security

Contract-specific filters:

| Filter | Meaning |
|------|---------|
| **Min Contract Price** | Ignore very cheap bait contracts (default 10M) |
| **Max Contract Margin** | Cap unrealistic margins (default 100%) |
| **Min Priced Ratio** | Minimum share of included item types with valid pricing |
| **Require History** | Require market history for valuation quality |
| **Instant Liquidation** | Require immediate executable liquidation in sell scope |
| **Exclude Rigs With Ship** | Conservative rig valuation in ship-containing contracts |
| **Hold Days** | Horizon length for non-instant modeling |
| **Target Confidence** | Minimum full-liquidation probability for horizon mode |

## Profit Model

### Instant liquidation
- Uses order-book execution depth (not top-line price only)
- Applies sell-side taxes/fees
- Requires full pricing coverage for included items in chosen liquidation system

### Horizon mode
- Uses conservative price/historical fill assumptions
- Computes:
  - `SellConfidence`
  - `EstLiquidationDays`
  - `ConservativeValue`
  - `CarryCost`
  - `ExpectedProfit`

Results are ranked by expected profit KPI and capped to safe working set limits.

## Built-in Safety Heuristics

The scanner drops contracts when:
- Contract type is not `item_exchange`
- Contract is expired
- Location is unreachable in configured scope
- Pricing coverage is too low (`MinPricedRatio`)
- Additional required items cannot be priced
- Suspicious history/price-deviation patterns exceed thresholds
- Margin exceeds `Max Contract Margin`

## Result Columns

| Column | Meaning |
|------|---------|
| `Title` | Contract title or auto-generated item summary |
| `Price` | Contract ISK price |
| `MarketValue` | Estimated gross market value of included items |
| `Profit` | Immediate profit estimate |
| `ExpectedProfit` | Horizon-aware conservative profit |
| `SellConfidence` | Probability of full liquidation in horizon |
| `EstLiquidationDays` | Estimated days to liquidate bottleneck |
| `Margin` | Margin percentage |
| `Volume` | Contract volume (m3) |
| `Station/System/Region` | Pickup location |
| `LiquidationSystem/Region` | Chosen sell system (instant mode) |
| `Jumps` / `ProfitPerJump` | Route efficiency |
| `ItemCount` | Total included quantity count |

## Notes

- Supported contract type: **Item Exchange** only.
- Contract details popup can open full contract contents and in-game contract window (when logged in).
- `Exclude Rigs With Ship` is recommended for safer valuation of fitted hull bundles.

## See Also

- [[Scam Detection]]
- [[Execution Plan]]
- [[Region Arbitrage]]
