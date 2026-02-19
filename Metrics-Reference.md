# Metrics Reference

EVE Flipper calculates advanced metrics for Station Trading to help you make informed decisions. This page explains each metric in detail.

## Core Metrics

### CTS — Composite Trading Score

**Range:** 0-100 (higher is better)

The CTS is a weighted score that combines multiple factors into a single "quality" rating.

**Formula:**
```
CTS = weighted normalized mix of:
      SpreadROI, OBDS, DRVI, CI, SDS, Volume
```

Balanced profile default weights:
- SpreadROI `0.25`
- OBDS `0.15`
- DRVI `0.15`
- CI `0.10`
- SDS `0.20`
- Volume `0.15`

Aggressive/Defensive profiles use different weights.

**Color coding:**
- 🟢 **Green (70+)** — Excellent opportunity
- 🟡 **Yellow (40-69)** — Moderate, needs research
- 🔴 **Red (<40)** — High risk or low profitability

---

### Profit Metrics

#### Profit Per Unit
Net profit for a single item after all fees.

```
Profit = (Sell Price × 0.92 × 0.97) - (Buy Price × 1.03)
```
*Assuming 8% sales tax and 3% broker fee*

#### Margin %
Profit as a percentage of your investment.

```
Margin % = (Profit Per Unit / Effective Buy Price) × 100
```

#### Daily Profit
Estimated daily profit based on historical volume.

```
Theoretical Daily Profit = Profit Per Unit × DailyShare
```

Where `DailyShare` is bounded by both S2B and BfS side-flow estimates and harmonic competition share.

`DailyProfit` in results is the **realizable** daily estimate:
- execution-aware when profitable fill exists
- conservative fallback when direct execution evidence is unavailable
- capped not to exceed theoretical spread-only baseline

#### SpreadROI (Period ROI)
Realistic spread profitability over a configurable period (default 90 days).

```
SpreadROI = median over period of:
            (Daily High − Daily Low) / Daily Low × 100
```

This measures typical intraday spread, avoiding trend inflation from cross-day percentiles.

---

## Volume & Liquidity Metrics

### Buy Units/Day (Buy/Day)
Average number of units traded per day, calculated from the last 7 days of market history.

**Interpretation:**
- **> 100/day** — High liquidity, quick turnover
- **10-100/day** — Moderate, may take time to sell
- **< 10/day** — Low liquidity, capital may be locked

### B v S Ratio (Buy vs Sell)
Balance between demand and supply.

```
B v S Ratio = Buy Units per Day / Sell Units per Day
```

**Interpretation:**
| Ratio | Meaning |
|-------|---------|
| **> 1.5** | Strong demand — good for sellers |
| **1.0 - 1.5** | Balanced market |
| **0.5 - 1.0** | More supply than demand |
| **< 0.5** | Oversupply — hard to sell |

### D.O.S. — Days of Supply
How many days it would take to sell all current stock at the current demand rate.

```
D.O.S. = Current Sell Volume / Buy Units per Day
```

**Interpretation:**
- **< 3 days** — Fast turnover, low risk
- **3-10 days** — Moderate
- **> 10 days** — Slow market, capital locked

---

## Price Metrics

### VWAP — Volume-Weighted Average Price
The average price weighted by trading volume over the last 30 days.

```
VWAP = Σ(Price × Volume) / Σ(Volume)
```

VWAP is more reliable than a simple average because it accounts for how much actually traded at each price.

### Price High / Price Low
Maximum and minimum prices over the analysis period (default 90 days).

Used for:
- Detecting extreme current prices
- Setting price limit filters

### DRVI — Daily Range Volatility Index
Measures intraday price volatility. Lower is better for station trading.

```
DRVI = StdDev of ((Daily High − Daily Low) / Daily Average)
```

> **Note:** Previously called "PVI". Renamed to avoid confusion with the classic Positive Volume Index (Norman Fosback, 1976).

**Interpretation:**
- **< 10%** — Stable prices, safe to trade
- **10-25%** — Moderate volatility
- **> 25%** — High volatility, risky

---

## Order Book Metrics

### OBDS — Order Book Depth Score
Measures how much ISK is available within ±5% of the best price.

```
OBDS = min(Buy Depth, Sell Depth) / Capital Required
```

**Interpretation:**
- **> 1.0** — Deep order book, can execute large orders
- **0.5-1.0** — Moderate depth
- **< 0.5** — Thin order book, large orders may slip

### CI — Competition Index
Number of competing orders, with extra weight for "0.01 ISK wars."

```
CI = Order Count + (Tight Spread Orders × 2)
```

**Interpretation:**
| CI Range | Meaning |
|----------|---------|
| **< 5** | Low competition — relaxed, fewer updates needed |
| **5-15** | Moderate — expect occasional undercutting |
| **> 15** | High — aggressive market, frequent relisting needed |

High CI means you'll need to update your orders frequently.

### Harmonic Daily Share

Estimates a trader's expected daily volume share in a competitive market using a harmonic distribution model.

In real markets, top-of-book orders fill disproportionately faster than deeper positions. The harmonic model assigns fill share proportional to `1/position`:

```
H(n) = 1 + 1/2 + 1/3 + ... + 1/n    (n-th harmonic number)
Share at position k = DailyVolume × (1/k) / H(n)
```

A new player entering the market is conservatively placed at the **median position** `ceil(n/2)`, where `n = competitors + 1`. This gives a more realistic (and usually more conservative) estimate than the naive uniform model `DailyVolume / (competitors + 1)`.

**Example:**
- Daily volume: 100 units, 4 existing sellers (competitors)
- Total participants: 5 → H(5) = 1 + 0.5 + 0.33 + 0.25 + 0.2 = 2.28
- Your position: ceil(5/2) = 3
- Your share: 100 × (1/3) / 2.28 ≈ 14.6 units/day

Implementation notes:
- Median-position model is used (`position = ceil((competitors+1)/2)`).
- Result is rounded and clamped to `[0, dailyVolume]`.
- On very thin markets, harmonic share can be `0` (no artificial floor to `1` unit).

Used for daily throughput/profit estimation (not full-book total-profit notional).

### Execution-Plan Derived Metrics

When available, scan results include fill price estimates from the order book:

| Metric | Description |
|--------|-------------|
| **Expected Buy Price** | Volume-weighted fill price for buying the desired quantity |
| **Expected Sell Price** | Volume-weighted fill price for selling |
| **Expected Profit** | Profit after accounting for slippage |
| **Slippage Buy %** | How much worse the buy fill is vs best ask |
| **Slippage Sell %** | How much worse the sell fill is vs best bid |

---

## Risk Metrics

### SDS — Scam Detection Score

**Range:** 0-100 (lower is better)

Composite risk score based on multiple red flags:

| Factor | Points | Trigger |
|--------|--------|---------|
| Price Deviation | +30 | Best buy < 50% of VWAP |
| Volume Mismatch | +25 | Order volume > 10× daily volume |
| Single Order Dominance | +25 | One order > 90% of total volume |
| No Recent Trades | +20 | Zero trades in last 7 days |

**Thresholds:**
- **SDS < 30** — Safe
- **SDS 30-49** — Caution, verify manually
- **SDS ≥ 50** — High risk, likely scam 🚨

### Extreme Price Flag
Triggered when current price deviates more than 50% from historical VWAP.

Shown as ⚠️ in the results table.

---

## Capital Metrics

### Capital Required
Cycle ISK needed for tradable quantity (min buy/sell depth) at effective buy price.

```
Capital Required ≈ EffectiveBuyPrice × TradableUnits
```

### Now ROI
Execution-aware return signal for current book conditions.

```
NowROI uses execution-derived expected profit per unit when available,
otherwise it falls back to baseline margin%.
```

---

## Portfolio & Risk Metrics

These metrics are available on the [[Character Popup]] **Risk** tab when logged in via [[EVE SSO Login]].

### Risk Score

**Range:** 0-100 (lower is better)

A composite measure of your overall portfolio risk based on loss volatility and worst-day outcomes.

| Range | Level | Color |
|-------|-------|-------|
| 0-30 | Safe | Green |
| 31-60 | Balanced | Amber |
| 61-100 | High | Red |

### VaR 99% — Value at Risk

The maximum daily loss you would expect 99% of the time. In other words, on 99 out of 100 trading days, your loss should stay within this amount.

### ES 99% — Expected Shortfall

The average loss on the **worst 1% of days**. This captures "tail risk" — how bad things get when they go really bad.

### Worst Day Loss

Your single largest daily loss (in ISK) within the analysis period.

### Capacity Multiplier

How much more capital you could deploy while keeping the same risk level.

> **Low sample warning:** When fewer than 20 trading days are available, VaR and ES are flagged as rough estimates.

---

## See Also

- [[Station Trading]] — How to use these metrics
- [[Scam Detection]] — Detailed SDS explanation
- [[Character Popup]] — P&L and Risk dashboards
