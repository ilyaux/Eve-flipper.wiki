# Metrics Reference

This page documents how major metrics are computed in the current engine.

Last reviewed: **March 4, 2026**

## Scope

Metrics are not identical across all modules.

- **Flipper (Radius) / Regional Trade**: execution-aware flip metrics, flow metrics, history trend.
- **Station Trading**: full risk/liquidity/score stack (CTS, SDS, VWAP, DRVI/PVI, OBDS, DOS, flow split).
- **Character Risk tab**: portfolio VaR/ES/risk-score analytics.

## 1) Fee and Profit Base (Shared)

The engine uses two fee modes.

### Legacy mode (`split_trade_fees = false`)

- buy-side fees: broker only
- sell-side fees: broker + tax

### Split mode (`split_trade_fees = true`)

- buy-side fees: `buy_broker + buy_tax`
- sell-side fees: `sell_broker + sell_tax`

### Multipliers

```text
buyCostMult      = 1 + (buyBroker + buyTax) / 100
sellRevenueMult  = 1 - (sellBroker + sellTax) / 100
```

Then:

```text
ProfitPerUnit = (SellPrice * sellRevenueMult) - (BuyPrice * buyCostMult)
MarginPercent = ProfitPerUnit / (BuyPrice * buyCostMult) * 100
```

## 2) Execution / Slippage Metrics

Execution simulation walks the order book by price levels.

- **ExpectedBuyPrice**: volume-weighted fill on asks (buy simulation)
- **ExpectedSellPrice**: volume-weighted fill on bids (sell simulation)
- **FilledQty**: largest executable profitable quantity for the tested target
- **CanFill**: true if requested quantity is fully fillable
- **RealProfit**: net expected ISK for executable quantity (after fees)
- **ExpectedProfit**: per-unit expected net profit
- **SlippageBuyPct / SlippageSellPct**:

```text
slippage% = (expected_price - best_price) / best_price * 100
```

(sell side sign is inverted so worse sell fills are positive slippage impact in UI logic)

## 3) Flow Split Metrics (S2B / BfS)

The model enforces:

```text
S2BPerDay + BfSPerDay = totalPerDay
```

Where:

- **S2BPerDay**: estimated daily sells into buy orders
- **BfSPerDay**: estimated daily buys from sell orders
- **S2BBfSRatio**: `S2BPerDay / BfSPerDay`

Split model:

1. Prior = neutral `0.5 / 0.5`
2. Signal from depth imbalance with sqrt damping:

```text
signalShare = sqrt(buyDepth) / (sqrt(buyDepth) + sqrt(sellDepth))
```

3. Confidence from depth coverage vs daily flow
4. Blend prior + signal by confidence
5. Clamp tails (3% minimum on each side) to avoid brittle 0/100 splits

Special cases:

- no depth both sides -> 50/50
- one side missing -> 3/97 split toward available side

## 4) History Metrics (Used in Multiple Tabs)

- **DailyVolume**: average daily volume over 7-day window
- **Velocity**: `DailyVolume / totalListedQuantity`
- **PriceTrend**: Theil-Sen robust slope over 7-day average prices, converted to percent

## 5) Station Trading Metrics

## VWAP

30-day volume-weighted average:

```text
VWAP = Σ(avg_price_day * volume_day) / Σ(volume_day)
```

## DRVI (JSON field `PVI`)

Daily Range Volatility Index:

```text
DRVI = stddev( (High - Low) / Average * 100 )
```

Notes:

- UI/API field name remains `PVI` for backward compatibility.
- Semantically it is DRVI (volatility of daily range), not classic Positive Volume Index.

## Period ROI (`PeriodROI`)

Current implementation is spread-style period ROI:

```text
dailySpread% = (High - Low) / Low * 100
PeriodROI    = median(dailySpread%) over selected period
```

This replaced trend-inflated percentile variants.

## OBDS (Order Book Depth Score)

Liquidity inside ±5% near best prices:

```text
buyDepthISK  = ISK depth within 5% below best bid
sellDepthISK = ISK depth within 5% above best ask
OBDS         = min(buyDepthISK, sellDepthISK) / CapitalRequired
```

## CI (Competition Index)

```text
CI = number_of_orders + 2 * tightSpreadPairs
```

`tightSpreadPairs` uses relative threshold `max(price*0.0001, 0.01 ISK)`.

## SDS (Scam Detection Score, 0-100)

Additive rules (capped at 100):

- +30: best buy < 50% of VWAP
- +15: best sell > 200% of VWAP
- +25: buy-book volume > 10x 7-day daily volume
- +15: single buy order dominates >90%
- +10: single sell order dominates >90%
- +20: no trades in last 7 days
- hard case: no buy orders -> 100

Typical interpretation:

- `<30`: safer
- `30..49`: caution
- `>=50`: high risk

## DOS

Station DOS:

```text
DOS = SellVolume / BuyUnitsPerDay
```

## CTS (Composite Trading Score, 0-100)

Weighted normalized mix:

- `SpreadROI`
- `OBDS`
- `DRVI` (as `PVI`)
- `CI`
- `SDS`
- `Volume`

Default (**balanced**) weights:

- SpreadROI: `0.25`
- OBDS: `0.15`
- DRVI: `0.15`
- CI: `0.10`
- SDS: `0.20`
- Volume: `0.15`

Profiles:

- **aggressive**: `SpreadROI 0.50, OBDS 0.18, DRVI 0.05, CI 0.07, SDS 0.10, Volume 0.10`
- **defensive**: `SpreadROI 0.10, OBDS 0.25, DRVI 0.25, CI 0.10, SDS 0.25, Volume 0.05`

UI coloring:

- `CTS >= 70`: green
- `CTS >= 40`: yellow
- `< 40`: red

## Daily Profit in Station Trading

Internally:

1. Estimate side shares with harmonic queue model on both sides
2. Build baseline maker estimate (`TheoreticalDailyProfit`)
3. If execution evidence exists, use execution-aware realizable value
4. Otherwise apply conservative realization factor from confidence + competition
5. Clamp:
   - never above theoretical baseline
   - never below zero

Published field:

- **DailyProfit** = conservative realizable daily estimate

## 6) Regional Trade Metrics

Regional rows expose `Day*` metrics (EVE Guru-like profile).

## Core

- **DayTargetDemandPerDay**: blended demand estimate from live flow + history
- **DayTargetSupplyUnits**: target-side sell supply scope
- **DayTargetDOS**:

```text
DayTargetDOS = DayTargetSupplyUnits / DayTargetDemandPerDay
```

capped at `9999` for stability.

## Profit and ROI

Per position:

```text
shippingCost     = shipping_rate * volume * purchase_units * jumps
unitNowProfit    = targetNowPrice * sellRevenueMult - sourceAvgPrice * buyCostMult
unitPeriodProfit = targetPeriodPrice * sellRevenueMult - sourceAvgPrice * buyCostMult
DayNowProfit     = unitNowProfit * units - shippingCost
DayPeriodProfit  = unitPeriodProfit * units - shippingCost
```

Capital:

```text
DayCapitalRequired = sourceAvgPrice * buyCostMult * units
```

ROI denominator includes shipping and minimum floor to avoid micro-cap explosions:

- normal mode floor: `200,000 ISK`
- sell-order mode floor: `1,000,000 ISK`

Then:

```text
DayROINow    = DayNowProfit / roiDenominator * 100
DayROIPeriod = DayPeriodProfit / roiDenominator * 100
```

ROI is hard-clamped to ±`10,000%`.

## Trade Score (`DayTradeScore`, 0-100)

Composite regional ranking from:

- profitability (period ROI + period margin)
- liquidity quality (demand + DOS)
- confidence (history coverage, DRVI volatility, price dislocation, flow balance)

Includes explicit penalties for:

- no/low history coverage
- extreme DOS
- very high volatility
- weak demand
- suspicious dislocations

And small bonuses for strong stable setups.

## 7) Character Risk Metrics

Risk tab computes realized daily PnL via FIFO matching and reports:

- **RiskScore** (0-100), **RiskLevel** (`safe|balanced|high`)
- **VaR95 / VaR99**
- **ES95 / ES99**
- **WorstDayLoss**
- **CapacityMultiplier**

Model notes:

- VaR/ES:
  - empirical for larger samples
  - Cornish-Fisher adjusted for small samples
- `LowSample = true` when sample days `< 20`
- `Var99Reliable = true` only from `>= 30` days
- volatility input uses EWMA (`lambda = 0.94`)

## See Also

- [[Station Trading]]
- [[Regional Trade]]
- [[Execution Plan]]
- [[Scam Detection]]
- [[Character Popup]]
