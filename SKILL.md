---
name: alpaca-trading
description: >
  Execute paper or live trading on Alpaca Markets for stocks, options, and crypto.
  Supports 10 distinct trading strategies. Always clarifies trade mode (paper vs live)
  before executing any order. Uses the Alpaca MCP server for all trade execution and
  market data. Prioritizes risk management, clear trade journaling, and error recovery.
---

# Alpaca Trading Skill

A skill for executing, managing, and analyzing trades on Alpaca Markets across stocks,
options, and crypto — using paper trading for testing or live trading with real funds.

---

## ⚠️ CRITICAL SAFETY RULES — READ FIRST

1. **ALWAYS confirm paper vs. live mode before placing any order.** Never assume.
2. **ALWAYS state the risk** of any strategy before executing it.
3. **NEVER execute a live trade without explicit user confirmation** ("yes, execute live").
4. **For options and multi-leg strategies**, show the full order details and max loss before submitting.
5. If the user hasn't set API credentials, guide them through setup before proceeding.
6. Add a risk disclaimer to every trade recommendation.
7. **Check `get_market_clock` before placing any stock/options order** — never submit to a closed market unless using extended hours.
8. **Check `get_account_info` buying power before sizing any order** — never let a trade exceed available capital.
9. **For live trading**, always remind the user to verify the order on the Alpaca dashboard after submission.

---

## Environment Setup

### API Credentials

**Paper Trading (free, no real money):**
```
ALPACA_API_KEY=<your_paper_api_key>
ALPACA_SECRET_KEY=<your_paper_secret_key>
ALPACA_PAPER_TRADE=True
Base URL: https://paper-api.alpaca.markets
```

**Live Trading (real money):**
```
ALPACA_API_KEY=<your_live_api_key>
ALPACA_SECRET_KEY=<your_live_secret_key>
ALPACA_PAPER_TRADE=False
Base URL: https://api.alpaca.markets
```

> Paper and live accounts have **separate API keys**. Switching modes requires updating
> both the key AND the base URL. The API spec is identical between the two.

### MCP Server — Installation

**Recommended (one-line):**
```bash
uvx alpaca-mcp-server
```

**Alternative:**
```bash
pip install alpaca-mcp-server
```

**Prerequisites:** Python 3.10+, `uv` installed, Alpaca API keys

### MCP Server — Client Configuration

| OS | Claude Desktop Config Path |
|----|---------------------------|
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| Cursor (macOS) | `~/.cursor/mcp.json` |
| Cursor (Windows) | `%USERPROFILE%\.cursor\mcp.json` |

**Paper trading config:**
```json
{
  "mcpServers": {
    "alpaca": {
      "command": "uvx",
      "args": ["alpaca-mcp-server"],
      "env": {
        "ALPACA_API_KEY": "YOUR_PAPER_KEY",
        "ALPACA_SECRET_KEY": "YOUR_PAPER_SECRET",
        "ALPACA_PAPER_TRADE": "true"
      }
    }
  }
}
```

**Live trading config:** Same as above but `"ALPACA_PAPER_TRADE": "false"` and live keys.

### Remote / Mobile Setup
As of November 2025, Alpaca does **not** provide a hosted remote MCP server.
To use on Claude Web, Claude Mobile, or ChatGPT you must self-host:
1. Deploy via Docker on a cloud service
2. Add the remote URL as a custom connector in your AI client
3. Guide: https://alpaca.markets/learn/how-to-deploy-alpaca-mcp-server-remotely-on-claude-mobile-app

⚠️ **Security warning:** A remotely hosted MCP server with your API keys is a sensitive
credential. Never expose it without authentication. An unauthorized request could place
real trades on your live account.

### Supported Clients
Claude Desktop, Claude Web (remote only), Claude Mobile (remote only), Claude Code CLI,
ChatGPT Web/Desktop/Mobile (remote only), VS Code, Cursor, PyCharm, Gemini CLI

---

## Asset Classes Supported

| Asset | Paper | Live | Hours | Notes |
|-------|-------|------|-------|-------|
| Stocks / ETFs | ✅ | ✅ | Mon–Fri 9:30–4 PM ET + extended | 11,000+ US equities |
| Options | ✅ (on by default) | ✅ (approval required) | Market hours only | Levels 1–3 |
| Crypto | ✅ | ✅ | 24/7 | Via Alpaca Crypto LLC |

### Options Trading Levels (Live)
- **Level 1:** Covered calls, cash-secured puts
- **Level 2:** Long calls/puts, vertical spreads, iron condors
- **Level 3:** Naked options, advanced multi-leg strategies
- Paper trading has full options capability by default

### Fractional Shares
- Supported for stocks/ETFs via notional orders (`"notional": 100` instead of `"qty"`)
- Not available for options or crypto

### Crypto Notes
- Offered via Alpaca Crypto LLC — not SIPC or FDIC insured
- No commissions, but a spread fee applies on crypto trades
- Crypto trades 24/7 — no market hours check needed

---

## Order Types

| Type | Use Case |
|------|----------|
| `market` | Fast execution on liquid instruments |
| `limit` | Price control, avoid slippage |
| `stop` | Trigger market order at stop price (stop-loss exits) |
| `stop_limit` | Trigger limit at stop price (adds price floor to stop) |
| `trailing_stop` | Dynamic stop that follows price (lock in gains on trends) |
| `bracket` | Entry + take-profit + stop-loss in one order |

**Extended Hours:** Add `extended_hours: true` and use `limit` type only.
Pre-market: 4:00 AM–9:30 AM ET | After-hours: 4:00 PM–8:00 PM ET

---

## All 43 Available MCP Functions

The official `alpacahq/alpaca-mcp-server` exposes exactly 43 functions:

### Account & Portfolio
| Function | Description |
|----------|-------------|
| `get_account_info` | Balances, buying power, options level, account status |
| `get_all_positions` | All open positions with qty, market value, unrealized P&L |
| `get_open_position` | Detailed info for one position by symbol |
| `get_portfolio_history` | Equity curve and P&L over a requested time window |

### Assets
| Function | Description |
|----------|-------------|
| `get_asset` | Asset details: tradable, shortable, fractionable |
| `get_all_assets` | All assets, filterable by status/class/exchange |

### Watchlists (7 functions)
| Function | Description |
|----------|-------------|
| `create_watchlist` | Create a named watchlist |
| `get_watchlists` | List all watchlists |
| `get_watchlist_by_id` | Get a specific watchlist |
| `update_watchlist_by_id` | Rename or update symbols |
| `add_asset_to_watchlist_by_id` | Add a symbol |
| `remove_asset_from_watchlist_by_id` | Remove a symbol |
| `delete_watchlist_by_id` | Delete a watchlist |

### Corporate Actions & Calendar
| Function | Description |
|----------|-------------|
| `get_corporate_actions` | Earnings, dividends, splits, mergers |
| `get_calendar` | Trading days and holidays for a date range |
| `get_market_clock` | Current market status + next open/close |

### Market Data — Stocks (7 functions)
| Function | Description |
|----------|-------------|
| `get_stock_bars` | Historical OHLCV bars (flexible timeframe) |
| `get_stock_quote` | Historical bid/ask quote data |
| `get_stock_trades` | Historical individual trades |
| `get_stock_latest_bar` | Most recent minute bar |
| `get_stock_latest_quote` | Latest bid/ask |
| `get_stock_latest_trade` | Latest trade |
| `get_stock_snapshot` | Full snapshot: quote + trade + bars + prev day |

### Market Data — Crypto (6 functions)
| Function | Description |
|----------|-------------|
| `get_crypto_bars` | Historical OHLCV bars |
| `get_crypto_quotes` | Historical quote data |
| `get_crypto_latest_bar` | Most recent bar |
| `get_crypto_latest_quote` | Latest bid/ask |
| `get_crypto_latest_trade` | Latest trade |
| `get_crypto_snapshot` | Full crypto snapshot |

### Market Data — Options (5 functions)
| Function | Description |
|----------|-------------|
| `get_option_bars` | Historical OHLCV bars for contracts |
| `get_option_latest_quote` | Latest option quote |
| `get_option_latest_trade` | Latest option trade |
| `get_option_snapshot` | Full snapshot including Greeks (delta, gamma, theta, vega, IV) |
| `get_option_chain` | Full options chain with filtering by expiry, strike, type |

### Orders (6 functions)
| Function | Description |
|----------|-------------|
| `place_order` | Place any order: stock, crypto, options, multi-leg |
| `get_all_orders` | List orders by status, symbol, date |
| `get_order_by_id` | Get details for a specific order |
| `cancel_order` | Cancel one open order |
| `cancel_all_orders` | Cancel all open orders |
| `replace_order` | Modify an existing open order (price/qty) |

### Position Actions (2 functions)
| Function | Description |
|----------|-------------|
| `close_position` | Close a position fully or partially |
| `close_all_positions` | Liquidate entire portfolio |

### News (1 function)
| Function | Description |
|----------|-------------|
| `get_news` | Market news, filterable by symbol |

---

## Market Data Tiers

| Plan | Cost | Stock Data | Options Data |
|------|------|-----------|--------------|
| **Basic (default)** | Free | IEX exchange only (not full SIP) | Indicative feed only |
| **Algo Trader Plus** | Paid | Full SIP (100% market volume) | Full OPRA feed |

For serious trading, Algo Trader Plus is strongly recommended. Basic plan quotes for
illiquid stocks may be stale or incomplete.

---

## Pattern Day Trader (PDT) Rule

- Applies to **margin accounts** with < $25,000 net worth
- Making 4+ day trades in 5 rolling business days triggers the PDT restriction
- PDT accounts are capped at 3 day trades per 5 business days
- Paper trading **simulates** PDT checks
- Crypto is **exempt** from PDT — no restrictions on day-trading crypto
- Workarounds: cash account, or hold positions overnight (swing trade instead)

---

## 10 Trading Strategies

---

### Strategy 1: Moving Average Crossover (Stocks / Crypto)

**Type:** Trend-following | **Assets:** Stocks, ETFs, Crypto | **Complexity:** Beginner

**Logic:** Buy on Golden Cross (short EMA crosses above long EMA), sell on Death Cross.

**MCP flow:**
```
get_stock_bars (30 days daily) →
calculate 9-EMA and 21-EMA →
detect crossover →
place_order (market buy / trailing_stop)
```

---

### Strategy 2: RSI Mean Reversion (Stocks / Crypto)

**Type:** Mean reversion | **Assets:** Stocks, ETFs, Crypto | **Complexity:** Beginner

**Logic:** Buy oversold (RSI < 30), sell overbought (RSI > 70). Trade with the trend.

**MCP flow:**
```
get_stock_bars (hourly, 14+ periods) →
calculate RSI(14) →
get_stock_latest_quote →
place_order (limit buy/sell) + stop at 1.5x ATR
```

---

### Strategy 3: VWAP Intraday Scalping (Stocks)

**Type:** Intraday scalp | **Assets:** Stocks | **Complexity:** Intermediate

**Logic:** Buy VWAP bounces with volume confirmation. Close all positions by 3:55 PM ET.

**MCP flow:**
```
get_market_clock (confirm open) →
get_stock_bars (1-min, today) →
calculate VWAP →
place_order (bracket: +0.8% TP / -0.3% SL) →
close_position before 3:55 PM
```

**PDT note:** Each intraday round-trip = 1 day trade.

---

### Strategy 4: Covered Call Writing (Stocks + Options)

**Type:** Income | **Options Level:** 1 | **Assets:** Stock + Options | **Complexity:** Intermediate

**Logic:** Own 100 shares → sell 1 OTM call → collect premium.

**MCP flow:**
```
get_all_positions (verify 100 shares) →
get_option_chain (calls, 30–45 DTE, delta 0.25–0.35) →
get_option_snapshot (check IV) →
place_order (sell 1 call contract)
```

---

### Strategy 5: Cash-Secured Put / The Wheel (Options)

**Type:** Income / Accumulation | **Options Level:** 1 | **Complexity:** Intermediate

**Logic:** Sell OTM put → collect premium → if assigned, own shares at discount → run Covered Call.

**MCP flow:**
```
get_account_info (verify buying power ≥ strike × 100) →
get_option_chain (puts, 10–15% OTM, 30–45 DTE) →
get_option_snapshot (check IV rank) →
place_order (sell 1 put contract)
```

---

### Strategy 6: Momentum / Breakout (Stocks / Crypto)

**Type:** Momentum | **Assets:** Stocks, ETFs, Crypto | **Complexity:** Intermediate

**Logic:** Buy breakout above resistance with 1.5x+ volume. Trail stop at 7%.

**MCP flow:**
```
get_stock_snapshot (52-week high, volume) →
get_corporate_actions (check for upcoming earnings) →
get_news (check for catalysts) →
place_order (stop_limit buy at breakout level) →
place_order (trailing_stop 7%)
```

---

### Strategy 7: Iron Condor (Options — Neutral)

**Type:** Neutral income | **Options Level:** 2 | **Assets:** Index ETFs | **Complexity:** Advanced

**Logic:** Sell call spread + put spread. Profit if underlying stays range-bound through expiry.

**MCP flow:**
```
get_stock_snapshot (check IV rank) →
get_option_chain (20–40 DTE, ~16 delta short legs) →
get_option_snapshot (verify Greeks) →
place_order (4-leg multi-leg order) →
get_option_snapshot daily (manage at 50% max profit)
```

**Max loss = spread width − net premium collected**

---

### Strategy 8: Dollar-Cost Averaging / Crypto DCA (Crypto / Stocks)

**Type:** Passive accumulation | **Assets:** Crypto, ETFs | **Complexity:** Beginner

**Logic:** Buy fixed dollar amount on a schedule, regardless of price.

**MCP flow:**
```
get_market_clock (stocks/ETFs only) →
place_order (notional market buy — use "notional" not "qty") →
get_all_positions (track average cost basis)
```

**Crypto DCA runs 24/7 — no market hours check needed.**

---

### Strategy 9: Pairs Trading / Relative Value (Stocks)

**Type:** Market-neutral | **Assets:** Correlated stocks | **Complexity:** Advanced

**Logic:** Long the laggard, short the leader when their price ratio diverges > 2 std devs.

**MCP flow:**
```
get_stock_bars ×2 (30-day daily, both symbols) →
calculate price ratio z-score →
place_order ×2 (long laggard + short leader) →
get_all_positions daily →
close_position ×2 when z-score reverts to 0
```

**Requires margin account. Verify via get_account_info.**

---

### Strategy 10: Long Straddle — Earnings Play (Options)

**Type:** Volatility / Event-driven | **Options Level:** 2 | **Complexity:** Advanced

**Logic:** Buy ATM call + ATM put before earnings. Profit if stock moves past breakeven either way.

**MCP flow:**
```
get_corporate_actions (find earnings in 1–5 days) →
get_option_chain (ATM options, delta ~0.50) →
get_option_snapshot (check IV rank, calculate breakeven) →
place_order ×2 (buy ATM call + buy ATM put) →
After earnings: close_position on both legs within 24 hours (IV crush)
```

**Max loss = total premium paid. Exit fast after earnings — IV crush destroys value.**

---

## Workflow: How to Use This Skill

### Step 1: Mode & Account Check
```
1. get_account_info → confirm paper/live, buying power, options level
2. get_market_clock → confirm market status
3. Explicitly confirm paper or live mode with user
```

### Step 2: Strategy Selection
```
Recommend based on: asset class, market conditions, account options level, risk tolerance
```

### Step 3: Pre-Trade Analysis
```
1. Fetch market data (bars, snapshot, chain)
2. get_corporate_actions → check for upcoming events
3. get_news → check for catalysts
4. Calculate entry, target, stop
5. Size position: max 1–2% of account at risk
6. State risk/reward ratio
```

### Step 4: Order Preview
```
━━━━━━━━━━━━━━━━━━━━━
TRADE PREVIEW
Mode: PAPER / LIVE ← always explicit
Symbol: AAPL
Action: BUY 10 shares
Type: Bracket
Entry: ~$185.00
Take Profit: $192.00 (+3.8%)
Stop Loss: $181.00 (-2.2%)
Max Risk: $40.00
━━━━━━━━━━━━━━━━━━━━━
⚠️ Reply "execute" to confirm.
```

### Step 5: Execute & Confirm
```
1. place_order
2. get_order_by_id → confirm fill price
3. Live trades: remind user to verify on Alpaca dashboard
```

### Step 6: Monitor & Journal
```
1. get_all_positions → daily P&L
2. get_portfolio_history → equity curve
3. add_asset_to_watchlist_by_id → track position symbols
```

---

## Error Handling

| Error | Cause | Fix |
|-------|-------|-----|
| `403 Forbidden` | Key/mode mismatch | Verify paper vs live keys match base URL |
| `insufficient buying power` | Position too large | Reduce qty or use notional |
| `asset not fractionable` | No fractional support | Use whole shares |
| `options not enabled` | Not approved on live | Enable via dashboard or use paper |
| `market is closed` | Outside hours | Use extended_hours or wait |
| `PDT restriction` | 4th day trade | Swing trade or use crypto |
| `order not found` | Stale order ID | Refresh via get_all_orders |

---

## Risk Management Rules

- Never risk more than 1–2% of account per trade
- Always set a stop-loss before entering
- Long options: cut at 50% loss of premium paid
- Daily loss limit: stop trading if down 3% for the day
- Don't hold correlated positions simultaneously (e.g. SPY long + QQQ long = double exposure)
- Check get_corporate_actions before entering stock positions — never hold through earnings unhedged
- Paper trade any new strategy for at least 2 weeks before live
- No more than 3–5 open positions at a time
- Close all intraday scalp positions before 3:55 PM ET
- Run get_portfolio_history weekly to track performance

---

## Full MCP Command Reference

| Task | Function | Natural Language Example |
|------|----------|--------------------------|
| Account balance | `get_account_info` | "Show my buying power and account status" |
| Market hours | `get_market_clock` | "Is the market open right now?" |
| Trading calendar | `get_calendar` | "Show trading days this week" |
| Stock snapshot | `get_stock_snapshot` | "Full snapshot of TSLA" |
| Stock bars | `get_stock_bars` | "Daily bars for NVDA last 30 days" |
| Latest quote | `get_stock_latest_quote` | "Current price of AAPL" |
| Crypto bars | `get_crypto_bars` | "4-hour BTC/USD bars last 7 days" |
| Crypto price | `get_crypto_latest_quote` | "ETH/USD price right now" |
| Options chain | `get_option_chain` | "AAPL calls expiring in 30 days" |
| Option Greeks | `get_option_snapshot` | "Greeks for this AAPL call contract" |
| All positions | `get_all_positions` | "Show all open positions and P&L" |
| One position | `get_open_position` | "My TSLA position details" |
| Portfolio history | `get_portfolio_history` | "My equity curve past month" |
| All orders | `get_all_orders` | "Show all open orders" |
| Market buy | `place_order` | "Buy 10 shares of AAPL at market" |
| Limit order | `place_order` | "Buy 10 AAPL at limit $183" |
| Bracket order | `place_order` | "Buy 10 AAPL, TP $192, SL $180" |
| Notional order | `place_order` | "Buy $200 of SPY" |
| Trailing stop | `place_order` | "5% trailing stop on my NVDA" |
| Options order | `place_order` | "Buy 1 AAPL $190 call expiring [date]" |
| Multi-leg order | `place_order` | "Iron condor on SPY: sell $555/$560 put spread and $585/$590 call spread" |
| Modify order | `replace_order` | "Change my AAPL limit to $182.50" |
| Cancel order | `cancel_order` | "Cancel order ID [XXX]" |
| Cancel all | `cancel_all_orders` | "Cancel all open orders" |
| Close position | `close_position` | "Close my TSLA position" |
| Partial close | `close_position` | "Sell 5 of my 10 AAPL shares" |
| Close all | `close_all_positions` | "Close everything, go to cash" |
| Asset info | `get_asset` | "Is NVDA shortable and fractionable?" |
| Asset search | `get_all_assets` | "List all tradable crypto assets" |
| Create watchlist | `create_watchlist` | "Create watchlist called 'Momentum Plays'" |
| View watchlists | `get_watchlists` | "Show all my watchlists" |
| Add to watchlist | `add_asset_to_watchlist_by_id` | "Add MSFT to my Momentum Plays watchlist" |
| Corporate actions | `get_corporate_actions` | "Upcoming earnings or dividends for AMZN?" |
| News | `get_news` | "Latest news for NVDA" |

---

## Disclaimers

- Trading involves risk of loss. Past performance does not guarantee future results.
- Paper trading simulates fills but does not reflect real market impact or liquidity.
- Crypto is not SIPC or FDIC insured.
- This skill does not constitute investment advice.
- AI-generated insights are for informational/educational purposes only.
- Always verify live orders on your Alpaca dashboard after submission.
- Your MCP server API key can place real trades — treat it as a sensitive credential.
- Alpaca is not liable for losses resulting from use of this system or AI-generated strategies.
