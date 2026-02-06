# Metrics Reference

EVE Flipper calculates advanced metrics for Station Trading to help you make informed decisions. This page explains each metric in detail.

## Core Metrics

### CTS — Composite Trading Score

**Range:** 0-100 (higher is better)

The CTS is a weighted score that combines multiple factors into a single "quality" rating.

**Formula:**
```
CTS = (Period ROI × 0.25) + (OBDS × 0.15) + (1/PVI × 0.15) +
      (1/CI × 0.10) + (1/SDS × 0.20) + (Volume Score × 0.15)
```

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

#### Daily Profit (Total Profit)
Estimated daily profit based on historical volume.

```
Daily Profit = Profit Per Unit × Daily Volume
```

#### Period ROI
Historical profitability over a configurable period (default 90 days).

```
Period ROI = (Avg Sell Price - Avg Buy Price) / Avg Buy Price × 100
```

This uses VWAP for average prices, making it resistant to outliers.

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

### PVI — Price Volatility Index
Measures price stability. Lower is better for station trading.

```
PVI = Standard Deviation of (Daily High - Daily Low) / Daily Average
```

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

High CI means you'll need to update your orders frequently (paying relist fees).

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
Total ISK needed to buy all units from current buy orders.

```
Capital Required = Σ(Order Price × Order Volume)
```

### Now ROI
Instant return if you could execute all orders immediately.

```
Now ROI = Total Profit / Capital Required × 100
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
