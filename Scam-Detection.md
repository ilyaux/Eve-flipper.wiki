# Scam Detection

EVE Online markets are full of scam orders — buy orders placed at absurdly low prices that will never execute, designed to confuse traders. EVE Flipper's Scam Detection Score (SDS) helps identify these risky situations.

## How Scams Work

### The Classic Margin Scam

1. Scammer lists an item for sale at 1,000,000 ISK
2. Scammer places a buy order for 100 ISK (looks like 100% margin!)
3. Naive trader buys at 1M, tries to sell at 100 ISK buy order
4. Buy order has minimum volume of 1000 units — trader can't sell
5. Trader is stuck with overpriced item

### Volume Mismatch Scam

1. Scammer places huge buy order (10,000 units) at a great price
2. Only 5 units trade per day in this market
3. Trader buys 100 units expecting to flip them
4. Buy order never fills because scammer cancels or minimum volume is too high

## SDS Calculation

The Scam Detection Score combines multiple red flags:

| Factor | Points | What It Detects |
|--------|--------|-----------------|
| **Price Deviation** | +30 | Best buy price is less than 50% of the 30-day VWAP |
| **Volume Mismatch** | +25 | Total order volume exceeds 10× the daily trading volume |
| **Single Order Dominance** | +25 | One order represents >90% of all buy volume |
| **No Recent Trades** | +20 | Zero trades in the last 7 days |

**Maximum SDS = 100**

## Interpreting SDS

| Score | Risk Level | Recommendation |
|-------|------------|----------------|
| **0-29** | 🟢 Safe | Trade with confidence |
| **30-49** | 🟡 Caution | Verify manually before trading |
| **50-100** | 🔴 High Risk | Likely a scam — avoid! |

## Visual Indicators

In the Station Trading results:

- 🚨 **Red alert** — SDS ≥ 50, high risk of scam
- ⚠️ **Yellow warning** — Price deviates >50% from historical average

## Manual Verification

When you see a suspicious item (SDS 30-49), check manually:

### 1. Check Buy Order Details
In-game, look at the buy order:
- **Minimum Volume** — If it's high (100+), the order may be unfillable
- **Order Age** — Old orders (>30 days) that haven't filled are suspicious
- **Location** — Buy orders in obscure stations may be traps

### 2. Check Market History
- Has anyone actually traded this item recently?
- Is the buy price in line with historical prices?
- Are there sudden price spikes (market manipulation)?

### 3. Check Contract Prices
Sometimes the "market" price is manipulated. Check contracts for the real value.

## Filter Settings

To automatically exclude high-risk items:

1. Open **Risk Profile** filter section
2. Set **Max SDS** to **50** (or lower for extra safety)
3. Items with SDS above this threshold won't appear in results

## Examples

### Safe Trade (SDS = 0)
- VWAP: 10M ISK
- Best Buy: 9.5M ISK (95% of VWAP) ✓
- Daily Volume: 50 units
- Order Volume: 100 units (2× daily) ✓
- Multiple orders from different traders ✓
- Recent trades in last 7 days ✓

### Obvious Scam (SDS = 80)
- VWAP: 10M ISK
- Best Buy: 100 ISK (0.001% of VWAP) ❌ +30
- Daily Volume: 2 units
- Order Volume: 50,000 units (25,000× daily) ❌ +25
- One order is 99% of volume ❌ +25
- No trades in 14 days (but SDS only checks 7) ✓

## Known Limitations

1. **ESI doesn't provide order age** — We can't detect stale orders directly
2. **Minimum volume not available** — Can't detect unfillable orders
3. **History doesn't separate buy/sell** — We use approximations

Despite these limitations, SDS catches most common scam patterns.

## See Also

- [[Metrics Reference]] — All metrics explained
- [[Station Trading]] — Using filters effectively
