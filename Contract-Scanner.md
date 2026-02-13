# Contract Scanner

The Contract Scanner analyzes **public item exchange contracts** and compares them to current market prices. It finds contracts priced below market value — opportunities to buy cheap and resell on the market.

It supports two profitability modes:
- **Instant Liquidity**: assumes immediate sell into current buy orders ("realizable now")
- **Horizon Mode**: estimates expected profit over a holding period with fill probability and carry cost

## How It Works

1. Fetches all public **item exchange contracts** from ESI
2. Calculates the **market value** of items in each contract
3. Compares contract price vs market value
4. Computes either instant profit or horizon-based expected profit
5. Flags contracts where you can profit by buying and reselling

## Types of Contract Opportunities

### Underpriced Contracts
Someone selling items below market value:
- Quick-sell liquidations
- Mispriced bundles
- Ignorance of true value

### Firesales
Players quitting or moving, selling everything cheap:
- Often include valuable items
- Check all items in the contract

### Blueprint Contracts
BPOs and BPCs often mispriced:
- Research levels matter
- Check ME/TE efficiency

## Using Contract Scanner

### Step 1: Select Region

Choose which region to scan for contracts. Contracts are region-specific.

**Best regions:**
- The Forge (Jita area) — Most contracts
- Domain (Amarr area) — Second most
- Sinq Laison (Dodixie) — Gallente hub

### Step 2: Configure Filters

| Filter | Description | Recommended |
|--------|-------------|-------------|
| **Min Profit** | Minimum ISK profit | 1,000,000+ |
| **Min Margin %** | Minimum profit percentage | 10% |
| **Max Contract Price** | Budget limit | Your ISK |
| **Instant Liquidity** | Require immediate liquidation into current buy orders | ON for low-risk flips |
| **Hold Days** | Holding horizon for non-instant mode | 7-14 |
| **Target Confidence %** | Required probability to liquidate within horizon | 70-90 |
| **Require History** | Skip items with no market history | ON for safer estimates |

### Step 3: Run Scan

Click **"Scan Contracts"** to analyze. This may take time as it:
1. Fetches all public contracts
2. Looks up market prices for each item
3. Calculates total value vs contract price
4. Applies scam detection

## Understanding Results

### Columns

| Column | Description |
|--------|-------------|
| **Contract** | Contract title/description |
| **Location** | Station where contract is |
| **Price** | Contract asking price |
| **Market Value** | Sum of all items at market price |
| **Profit** | Market Value - Price |
| **Margin %** | Profit as percentage |
| **Items** | Number of item types |
| **Issuer** | Who created the contract |
| **Expected Profit** | Horizon-adjusted expected profit (non-instant mode) |
| **Sell Confidence** | Estimated probability of full liquidation within horizon |
| **Est. Liquidation Days** | Bottleneck time estimate for full liquidation |

### Risk Indicators

| Icon | Meaning |
|------|---------|
| 🚨 | High risk — possible scam |
| ⚠️ | Unusual pricing pattern |
| ✅ | Looks legitimate |

## Scam Detection

The Contract Scanner includes built-in scam detection for common tricks:

### 1. Similar Name Scam
- Contract says "PLEX" but contains "Plastic Wrap"
- Items named similarly to expensive items
- **Detection:** Name similarity check

### 2. Overpriced Junk
- One valuable item + mountains of junk
- Total looks cheap, valuable item is the contract price
- **Detection:** Value distribution analysis

### 3. Blueprint Scam
- BPC sold as if it were BPO
- Unresearched BPO at researched prices
- **Detection:** Blueprint type flagging

### 4. Faction Item Scam
- Meta module sold as faction
- Similar names, vastly different values
- **Detection:** Item category matching

## Profit Calculation

```
Instant mode:
Market Value = Σ (Item Price × Quantity) for all items
Profit = Market Value - Contract Price - Broker Fees - Sales Tax
Margin = (Profit / Contract Price) × 100

Non-instant mode:
Expected Profit = (Conservative liquidation value × Sell confidence) - Contract price - Carry cost
Expected Margin = Expected Profit / Contract price
```

**Notes:**
- Instant mode uses **buy-order liquidation** assumptions (realizable now).
- Non-instant mode models liquidation speed from history and applies a conservative haircut + carry cost.

## Tips for Contract Flipping

### Do's ✅

- **Verify in-game** — Always check contract details before accepting
- **Check all items** — Scammers hide bad items in good bundles
- **Know your items** — Specialize in categories you understand
- **Act fast** — Good deals go quickly

### Don'ts ❌

- **Don't trust titles** — "PLEX 10% OFF!" is usually a scam
- **Don't skip verification** — 2 minutes of checking saves millions
- **Don't buy BPCs blindly** — Always check runs and research
- **Don't ignore location** — Items in null-sec may be hard to retrieve

## Contract Types Supported

| Type | Supported | Notes |
|------|-----------|-------|
| Item Exchange | ✅ | Main focus |
| Auction | ❌ | Too variable |
| Courier | ❌ | Different mechanics |

## Example Workflow

1. **Scan** contracts in The Forge
2. **Find** contract: "Ship Bundle" for 50M ISK
3. **Check** market value: 75M ISK
4. **Verify** in-game:
   - All items present as expected
   - No similar-name tricks
   - Location is accessible
5. **Accept** contract
6. **Sell** items on market
7. **Profit** ~25M ISK (minus fees)

## Common Profitable Categories

| Category | Why Profitable |
|----------|---------------|
| **Deadspace modules** | Often mispriced |
| **Faction items** | Complex pricing |
| **Blueprints** | Research value ignored |
| **Implants** | Price varies widely |
| **SKINs** | Hard to price correctly |
| **Abyssal modules** | Unique stats |

## See Also

- [[Scam Detection]] — How scams are detected
- [[Radius Scan]] — Market order trading
- [[Region Arbitrage]] — Cross-region trading
