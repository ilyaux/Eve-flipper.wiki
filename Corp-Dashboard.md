# Corp Dashboard

> **Status: Development** — The Corp Dashboard is currently available in development builds only. It is not yet included in release builds.

The **Corp Dashboard** provides corporation-level analytics for directors and officers. It aggregates wallet, industry, mining, and market data across your entire corporation.

## Requirements

- **EVE SSO Login** — Must be logged in ([[EVE SSO Login]])
- **Director role** — Your character must have Director or CEO role in the corporation
- **Demo mode** — Available without login for testing with sample data

## Tabs

### Overview

Corporation summary at a glance:
- Corp name, ticker, member count
- Key financial KPIs
- Activity summary

### Wallets

Multi-division wallet management:
- **Division balances** — All 7 wallet divisions with current balances
- **Income sources** — Breakdown by ref type (bounties, market, industry, etc.)
- **Daily entries** — Cumulative income tracking

### Members

Corporation roster:
- Character names and IDs
- **Last login** — Activity tracking
- **Logoff date** — When character was last seen
- **Ship type** — Current ship
- **Activity segmentation** — Miners, traders, industrialists, PvPers

### Industry

Production tracking:
- **Active jobs** — Currently running manufacturing/research jobs
- **Completed jobs** (30 days) — Recent production history
- **Production value** — Estimated ISK value of manufactured goods
- **Top products** — Most produced items by value

### Mining

Corporation mining ledger:
- **Volume mined** (30 days) — Total m³ extracted
- **Estimated ISK** — Value of mined ores at current market prices
- **Active miners** — Members who mined recently
- **Top ores** — Most mined ore types

### Market

Corporation market activity:
- **Active buy/sell orders** — Current order count and value
- **Trade volume** — Total ISK moved through market
- **Unique traders** — Number of members trading

## Demo Mode

Click **"Demo"** to load sample corporation data. This lets you explore the dashboard layout and features without requiring ESI access or director roles.

## API Endpoints

```
GET /api/corp/dashboard  — Overview (demo or live)
GET /api/corp/members    — Member roster
GET /api/corp/wallets    — Multi-division wallets
GET /api/corp/journal    — Wallet transactions
GET /api/corp/orders     — Market orders
GET /api/corp/industry   — Manufacturing jobs
GET /api/corp/mining     — Mining ledger
```

## See Also

- [[EVE SSO Login]] — Required for live data
- [[Character Popup]] — Personal trading analytics

---

[← Back to Home](Home)
