# EVE SSO Login

EVE Flipper supports **EVE Single Sign-On (SSO)** to access your character data. This enables personalized features like viewing your active market orders, wallet balance, and trading skills.

## What is EVE SSO?

EVE SSO is CCP's OAuth2 authentication system. It allows third-party applications to access your EVE character data **with your permission**, without ever seeing your password.

## What Data Can EVE Flipper Access?

When you log in, EVE Flipper requests these **scopes** (permissions):

| Scope | Data Access |
|-------|-------------|
| `esi-markets.read_character_orders.v1` | Your active market orders |
| `esi-wallet.read_character_wallet.v1` | Wallet balance |
| `esi-skills.read_skills.v1` | Skills (for fee calculations) |

**EVE Flipper CANNOT:**
- ❌ Access your password
- ❌ Make transactions on your behalf
- ❌ Modify your orders
- ❌ Send ISK or items
- ❌ Access mail or contracts
- ❌ See other characters on account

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

After authorization, you'll be redirected back to EVE Flipper. Your character name will appear in the top-right corner.

## Features Enabled by SSO

### Your Market Orders

View your active buy and sell orders:
- Order price and quantity
- Time remaining
- Station location
- Estimated profit

### Wallet Balance

See your current ISK balance to:
- Know your trading capital
- Plan purchases accordingly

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

Currently, EVE Flipper supports **one character at a time**. To switch:
1. Logout
2. Login with different character

## Privacy

EVE Flipper is a **local application**:
- All data stays on your computer
- No data is sent to external servers
- Character data is only fetched from ESI

## API Endpoints

For developers:

| Endpoint | Description |
|----------|-------------|
| `GET /api/auth/login` | Redirect to EVE SSO |
| `GET /api/auth/callback` | OAuth callback (internal) |
| `GET /api/auth/status` | Check login status |
| `POST /api/auth/logout` | Clear session |
| `GET /api/auth/character` | Get character data |

### Status Response

```json
{
  "logged_in": true,
  "character_id": 123456789,
  "character_name": "Your Character"
}
```

### Character Data Response

```json
{
  "character_id": 123456789,
  "character_name": "Your Character",
  "wallet_balance": 1500000000,
  "orders": [...],
  "skills": {
    "accounting": 5,
    "broker_relations": 4,
    "trade": 5
  }
}
```

## See Also

- [[Configuration]] — Setting up fee rates
- [[Station Trading]] — Using orders data
- [[API Reference]] — Full API documentation
