# Character Popup

The Character Popup is your personal trading dashboard (wallet, orders, transactions, P&L, risk, optimizer).

Requires [[EVE SSO Login]].

## Scope Selector

At the top of the popup you can switch scope:
- **All characters** (aggregated)
- **Single character**
- Add/remove linked characters

## Tabs

### Overview

Main account snapshot:
- Wallet, escrow, sell-order value, net worth
- Buy/sell order counts and values
- Recent buy/sell turnover
- Trading profit estimate from recent transactions

For single-character scope, Overview also shows **Corp Dashboard access status** (director check) and a shortcut to corp dashboard pages.

### Orders

Orders has 2 sub-tabs:
- **Active Orders**
- **Order History**

Active Orders features:
- Filter: All / Buy / Sell
- **Undercut monitor** (expand by position badge): queue position, best price, suggested price, top-of-book depth
- **Order Desk** panel: recommendation (`hold/reprice/cancel`), ETA, queue-ahead, expiry warnings, suggested reprice

Order History features:
- Filter: All / Fulfilled / Cancelled / Expired
- Search by item name
- Incremental "load more"

### Transactions

Wallet transaction table with:
- Filter: All / Buy / Sell
- Search
- Incremental "load more"

### P&L

Portfolio analytics from wallet transactions:
- Periods: 7d / 30d / 90d / 180d
- Daily, cumulative, and drawdown charts
- Summary KPIs (ROI, win rate, best/worst day, etc.)
- Top items and top stations
- Advanced metrics (Sharpe, Sortino, Calmar, Profit Factor, expectancy)

### Risk

Risk summary (based on recent trading history):
- Risk score and risk level
- VaR/ES metrics
- Worst day loss
- Capacity multiplier
- Low-sample reliability warning

### Optimizer

Markowitz-style portfolio optimization:
- Current vs optimal vs minimum-variance portfolios
- Efficient frontier and correlation matrix
- Diversification metrics (HHI, diversification ratio)
- Per-item allocation suggestions

## Refresh

`↻` refreshes current scope data without closing the popup.

## Data Fetching

For each selected character, the backend fetches in parallel:
- wallet
- active orders
- order history
- wallet transactions
- skills

In "All characters" scope, data is aggregated across linked characters.

## See Also

- [[EVE SSO Login]]
- [[Metrics Reference]]
- [[Station Trading]]
