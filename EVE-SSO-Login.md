# EVE SSO Login

EVE Flipper supports **EVE Single Sign-On (SSO)** to access your character data. This enables personalized features like viewing your active market orders, wallet balance, trading skills, P&L analytics, and risk assessment.

## What is EVE SSO?

EVE SSO is CCP's OAuth2 authentication system. It allows third-party applications to access your EVE character data **with your permission**, without ever seeing your password.

## What Data Can EVE Flipper Access?

When you log in, EVE Flipper requests market/wallet/skills/location scopes used by character analytics and in-game UI helpers.

Typical data accessed:
- Active market orders
- Wallet balance and wallet transactions
- Skills (for fee context)
- Current location
- Accessible structures for station scanning

**EVE Flipper CANNOT:**
- Access your password
- Make transactions on your behalf
- Modify your orders
- Send ISK or items
- Access mail or contracts
- See other characters on account

## How to Log In

### Step 1: Click Login

On the main page, click the **"Login with EVE"** button in the top-right corner.

### Step 2: Authorize on EVE

You'll be redirected to CCP's login page:
1. Enter your EVE credentials (on CCP's site, not EVE Flipper)
2. Select the character to authorize
3. Review the requested permissions
4. Click **"Authorize"**

### Step 3: Return to EVE Flipper

After authorization, you'll be redirected back to EVE Flipper. Your character portrait will appear in the top-right corner.

## Features Enabled by SSO

See [[Character Popup]] for full details on each tab.

### Character Popup

Click your character portrait to open the popup with these tabs:

| Tab | Description |
|-----|-------------|
| **Overview** | Wallet, escrow, net worth, recent activity |
| **Active Orders** | Buy/sell orders with Undercut Monitor |
| **Order History** | Completed and cancelled orders with search |
| **Transactions** | Buy/sell wallet transactions with search |
| **P&L** | Profit & Loss dashboard with charts (7d/30d/90d/180d) |
| **Risk** | Portfolio risk score, VaR 99%, Expected Shortfall |

### Undercut Monitor

Available on the Active Orders tab — click any order to see:
- Your position in the order book (#1, #2, etc.)
- Competitor prices vs your price
- Suggested "penny undercut" price
- Order book depth (top 5 levels)

### Portfolio P&L Dashboard

Built from your wallet transactions:
- Daily profit/loss bars (green/red)
- Cumulative P&L line
- Total ROI%, win rate, best/worst day
- Top profitable and losing items

### Portfolio Risk Assessment

Based on 180 days of trading history:
- Risk score (0-100 scale)
- Value-at-Risk (99% confidence)
- Expected Shortfall (tail risk)
- Low sample warning when < 20 trading days

### Skills Information

Your trading skills affect calculations:
- **Accounting** — Reduces sales tax
- **Broker Relations** — Reduces broker fees
- **Trade** — Maximum active orders
- **Margin Trading** — Escrow requirements

## Security

### OAuth2 Protocol

EVE Flipper uses industry-standard OAuth2:
1. You authenticate directly with CCP
2. CCP gives EVE Flipper a **token**
3. Token is used to fetch your data
4. Token can be revoked at any time

### Token Storage

Tokens are stored locally in your `flipper.db` database. They are:
- Never sent to third parties
- Only used to query ESI
- Automatically refreshed when needed

### Revoking Access

To revoke EVE Flipper's access:

**Option 1: In EVE Flipper**
- Click **"Logout"** in the character menu

**Option 2: On CCP's site**
1. Go to [EVE Account Management](https://community.eveonline.com/support/third-party-applications/)
2. Find "EVE Flipper" in authorized applications
3. Click **"Revoke"**

## Troubleshooting

### "Login failed"

1. Check your internet connection
2. Try a different browser
3. Clear browser cookies
4. Check [ESI status](https://esi.evetech.net/status.json)

### "Session expired"

Tokens expire after some time. Simply click **"Login"** again to refresh.

### "Character not showing"

1. Make sure you completed the authorization
2. Check that you didn't cancel at the permission screen
3. Try logging out and in again

### "Wrong character"

1. Logout in EVE Flipper
2. Login again
3. At CCP's site, select the correct character

## Multiple Characters

EVE Flipper supports **multiple saved characters**:
- Add more characters by logging in again
- Switch active character via selector (`POST /api/auth/character/select`)
- Remove a saved character (`DELETE /api/auth/characters/{characterID}`)

For several endpoints, you can query aggregated data with `scope=all` (or `character_id=all`).

## Privacy

EVE Flipper is a **local application**:
- All data stays on your computer
- No data is sent to external servers
- Character data is only fetched from ESI
- Transaction cache (2 min TTL) is stored locally

## API Endpoints

For developers:

| Endpoint | Description |
|----------|-------------|
| `GET /api/auth/login` | Redirect to EVE SSO |
| `GET /api/auth/callback` | OAuth callback (internal) |
| `GET /api/auth/status` | Check login status |
| `POST /api/auth/logout` | Clear session |
| `POST /api/auth/character/select` | Set active character |
| `DELETE /api/auth/characters/{id}` | Delete saved character |
| `GET /api/auth/character` | Get character data (all tabs) |
| `GET /api/auth/portfolio?days=30` | P&L (+ risk summary in response) |
| `GET /api/auth/orders/desk` | Order desk recommendations |
| `GET /api/auth/portfolio/optimize?days=90` | Portfolio optimization |
| `GET /api/auth/undercuts` | Undercut analysis |
| `GET /api/auth/location` | Current character location |

### Character Data Response

```json
{
  "character_id": 123456789,
  "character_name": "Your Character",
  "wallet": 1500000000,
  "orders": [...],
  "order_history": [...],
  "transactions": [...],
  "skills": {...},
  "risk": {...}
}
```

## See Also

- [[Character Popup]] — Full character dashboard documentation
- [[Configuration]] — Setting up fee rates
- [[Station Trading]] — Using orders data
- [[API Reference]] — Full API documentation
