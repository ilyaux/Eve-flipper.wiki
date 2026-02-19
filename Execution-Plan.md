# Execution Plan

Execution Plan simulates order-book execution for a chosen quantity and shows real fill economics (expected price, slippage, depth, can-fill).

## Core Fields

| Field | Meaning |
|------|---------|
| **Best price** | Top of book (best ask for buy simulation, best bid for sell simulation) |
| **Expected price** | VWAP of actually consumed depth levels |
| **Slippage %** | Deviation from best price |
| **Total ISK** | Cost/revenue for fillable quantity |
| **Can fill** | Whether book depth covers requested quantity |
| **Book depth** | Total available volume in selected scope |
| **Volume at best** | Volume on first level only |

If `Can fill = false`, totals are computed on partial fill.

## Where It Is Used

- **Radius / Region results**: execution popup with buy and sell side plans (can use different regions/locations per row).
- **Route Trading**: execution popup from route-hop detail.
- **Industry**: from shopping list row.
- **Station Trading**: specialized station execution calculator.

## Fee Handling

Profit preview in popup respects configured fees:
- legacy mode: shared broker fee + sell tax
- split mode: separate buy/sell broker + buy/sell tax

## Station Trading Calculator

Station Trading uses a dedicated calculator view:
- BUY-at-bid / SELL-at-ask station logic
- fill curve visualization
- slicing suggestion (`optimal_slices`, gap minutes)
- optional impact model from history: Amihud, sigma, recommended impact, TWAP slices

## Why 0% Slippage Can Be Correct

When requested quantity is fully covered by first price level, expected price equals best price, so slippage is 0%.

## See Also

- [[Station Trading]]
- [[Route Trading]]
- [[Industry-Chain-Optimizer]]
