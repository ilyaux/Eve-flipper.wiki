# Character Popup

The **Character Popup** is your personal trading dashboard. Click your character portrait in the top-right corner to open it. It shows wallet, orders, transactions, P&L analytics, and risk assessment — all in one place.

Requires [[EVE SSO Login]].

## Tabs

### Overview

A snapshot of your current trading status:

| Card | Description |
|------|-------------|
| **Wallet** | Current ISK balance |
| **Escrow** | ISK locked in active buy orders |
| **Sell Orders** | Total value of your active sell orders |
| **Net Worth** | Wallet + Sell Orders (escrow is already subtracted from wallet) |
| **Buy/Sell Orders** | Count and total value |
| **Trading Profit** | Sell revenue – Buy cost from recent transactions (approximate) |
| **Recent Buys/Sales** | Volume and ISK from latest transactions |

### Active Orders

All your active buy and sell orders with:

- **Filter** — All / Buy / Sell
- **Undercut Monitor** — Click the position badge (#1, #2, etc.) on any order to expand:
  - Your position vs competitors
  - Best market price vs your price
  - Suggested price to beat #1 by 0.01 ISK
  - Order book depth (top 5 price levels)

### Order History

Completed, cancelled, and expired orders:

- **Filter** — All / Fulfilled / Cancelled / Expired
- **Search** — Filter by item name
- **Load more** — Click to load additional batches (no hardcoded 100-row limit)

> **Note:** ESI order history is now paginated — all pages are fetched automatically.

### Transactions

Your wallet buy/sell transactions:

- **Filter** — All / Buy / Sell
- **Search** — Filter by item name
- **Load more** — Incremental pagination

### P&L (Profit & Loss)

Portfolio analytics built from your wallet transactions:

- **Period selector** — 7d / 30d / 90d / 180d (cached — switching periods is instant)
- **Summary cards** — Total P&L, ROI%, Win Rate, Average Daily, Best/Worst Day, Total Bought/Sold
- **Daily P&L chart** — Bar chart with profit (green) and loss (red) per day, hover tooltips
- **Cumulative P&L chart** — Running total with proper above/below zero rendering
- **Drawdown chart** — Shows peak-to-trough decline as percentage over time
- **Top Items** — Toggle between "Top Profitable" and "Top Losing" items, showing P&L, margin%, bought/sold, and trade count
- **Top Stations** — P&L breakdown by trading station

#### Advanced Metrics

| Metric | Description |
|--------|-------------|
| **Sharpe Ratio** | Risk-adjusted return (higher = better return per unit of risk) |
| **Sortino Ratio** | Like Sharpe but penalizes only downside volatility |
| **Calmar Ratio** | Return divided by maximum drawdown |
| **Profit Factor** | Gross profit / Gross loss (>1 = profitable) |
| **Avg Win / Avg Loss** | Average ISK on winning vs losing days |
| **Expectancy** | Expected profit per trade |

### Risk

Portfolio risk assessment based on 180 days of trading history:

| Metric | Description |
|--------|-------------|
| **Risk Score** | 0-100 scale with color bar (green/amber/red) |
| **Risk Level** | Safe / Balanced / High |
| **Worst Day** | Largest single-day loss in ISK |
| **VaR 99%** | In 99% of days, losses stayed below this level |
| **ES 99%** | Average loss on the worst 1% of days |
| **Capacity Multiplier** | How much more ISK you could hold at similar risk |

> ⚠️ **Low sample warning** — When fewer than 20 trading days are available, a yellow banner indicates that VaR/ES estimates are rough approximations.

### Optimizer

Portfolio optimization using Markowitz mean-variance analysis:

- **Period selector** — 30d / 90d / 180d lookback window

#### Portfolio Comparison

| Card | Description |
|------|-------------|
| **Current Portfolio** | Your actual trading portfolio's Sharpe ratio |
| **Optimal Portfolio** | Maximum Sharpe ratio achievable with your items |
| **Min-Var Portfolio** | Lowest risk portfolio configuration |

#### Diversification Metrics

| Metric | Description |
|--------|-------------|
| **HHI** | Herfindahl-Hirschman Index — portfolio concentration (< 0.15 = diversified) |
| **Diversification Ratio** | How well portfolio volatility is reduced vs individual assets (> 1.2 = good) |

#### Efficient Frontier

Interactive scatter chart showing risk/return tradeoff:
- **Blue curve** — Efficient frontier (best possible risk/return combinations)
- **Orange dot** — Your current portfolio position
- **Blue dot** — Optimal portfolio (max Sharpe)
- **Green dot** — Minimum variance portfolio
- **Gray dots** — Individual traded items

#### Correlation Matrix

Heatmap showing correlations between your traded items:
- **Green** — Positive correlation (prices move together)
- **Red** — Negative correlation (prices move opposite — good for diversification)

#### Asset Table

Per-item breakdown with:
- Current allocation % vs Optimal allocation %
- Total P&L, Sharpe ratio, Volatility
- Trading days in period

#### Allocation Suggestions

Actionable recommendations:
- **Increase** — Items to allocate more capital (high Sharpe, diversification benefit)
- **Decrease** — Items to reduce (low Sharpe, high correlation with others)
- **Hold** — Items at optimal allocation

> **Note:** Optimizer requires at least 2 items with 3+ trading days each to compute.

## Refresh

Click the **↻** button in the tab bar to reload all data without closing the popup. A spinner animation indicates loading.

## Performance

All 5 ESI requests (wallet, orders, order history, transactions, skills) run **in parallel**, making the popup load 3-5x faster than sequential fetching.

## See Also

- [[EVE SSO Login]] — How to authenticate
- [[Metrics Reference]] — Understanding CTS, SDS, etc.
- [[Station Trading]] — Using the Undercut Monitor with active orders
