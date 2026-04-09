# Ernest Rob MT5 Trading Bot - FREE VERSION Setup Guide

## Overview
This FREE VERSION Expert Advisor (EA) integrates your MetaTrader 5 trading account with Ernest Rob platform to automatically place trades based on technical analysis. This version allows unlimited simultaneous positions.

---

## PART 1: Prerequisites

### What You Need:
1. **MetaTrader 5** installed on your computer
2. **Active Ernest Rob account** with trading enabled (https://app.ernest-rob.com)
3. **Connected broker account** in Ernest Rob (OctaFX, Exness, XM, etc.)
4. **API Token** from Ernest Rob (generate in settings)
5. **Account ID** from Ernest Rob dashboard

---

## PART 2: Get Your Ernest Rob API Credentials

### Step 1: Generate API Token
1. Login to Ernest Rob: https://app.ernest-rob.com
2. Go to **Settings > API/Developer**
3. Click **Generate New Token**
4. Copy the API Token (you'll use this in MT5)
5. Save it securely - you'll only see it once

### Step 2: Find Your Account ID
1. In Ernest Rob, go to **Dashboard > Accounts**
2. Select your trading account
3. Copy the Account ID (usually shown in account details)

### Step 3: Verify API Access
1. Go to **Settings > API & Integrations**
2. Ensure your Account ID is whitelisted
3. Check that trading permissions are enabled

---

## PART 3: Install the MT5 EA

### Step 1: Copy EA File to MT5
1. Open MT5 Terminal
2. Go to **File > Open Data Folder**
3. Navigate to: `MQL5 > Experts`
4. Paste `ErnestRobMT5_TradingBot.mq5` there
5. Restart MT5

### Step 2: Attach EA to Chart
1. Open any chart (e.g., EURUSD M15)
2. Right-click > **Expert Advisors > EliroxMT5_TradingBot**
3. Or drag the EA from Navigator to the chart

### Step 3: Configure EA Settings
The EA will open with a parameters dialog. Configure:

**REQUIRED SETTINGS:**
- `ErnestRobApiUrl`: https://api.ernest-rob.com
- `ApiToken`: Paste your token here
- `AccountID`: Your Ernest Rob account ID

**TRADING SETTINGS:**
- `LotSize`: 0.1 (start small)
- `TakeProfitPips`: 100 (profit target)
- `StopLossPips`: 50 (loss limit)
- `MaxOpenPositions`: 5
- `AutoTradeMode`: FALSE (test manually first)

**INDICATOR SETTINGS:**
- `RSILevel`: 14
- `RSIOverbought`: 70
- `RSIOversold`: 30
- `UseMACD`: TRUE
- `AnalysisTimeframe`: PERIOD_M15

---

## PART 4: Testing (CRITICAL - Do This First!)

### Step 1: Manual Review Mode (NO REAL TRADES)
1. Keep `AutoTradeMode = FALSE`
2. Run the EA on a chart
3. Watch the Journal tab for analysis results
4. Look for signals like "BUY" or "SELL"
5. Check if signals make sense based on price action
6. **Run for 3-5 days minimum**

### Step 2: Check Indicator Signals
Every 15 minutes, you'll see logs like:
```
EURUSD | RSI: 25.50 | MACD: -0.0045 | Signal: -0.0030 | Action: BUY
GBPUSD | RSI: 72.10 | MACD: 0.0050 | Signal: 0.0035 | Action: SELL
```

Validate:
- RSI < 30 shows BUY signals (oversold)
- RSI > 70 shows SELL signals (overbought)
- MACD confirms the direction

### Step 3: Enable Demo Trading
1. In MT5, connect to your broker's DEMO account
2. Set `AutoTradeMode = TRUE`
3. Set `LotSize = 0.01` (micro lots)
4. Run for 1-2 weeks
5. Review results before using real account

---

## PART 5: Live Trading Setup

### ONLY After Successful Demo Testing:

1. **Switch to REAL Account** in MT5
2. **Adjust Settings:**
   ```
   LotSize = 0.1 (or your preferred size)
   MaxOpenPositions = 5
   TakeProfitPips = 100
   StopLossPips = 50
   ```
3. **Enable Risk Management:**
   - Start with small lot sizes
   - Set MaxOpenPositions to limit exposure
   - Use appropriate stop losses

4. **Set AutoTradeMode = TRUE**

5. **Monitor Daily:**
   - Check Journal for errors
   - Review opened orders
   - Monitor account balance
   - Verify EA is running (no errors)

---

## PART 6: Troubleshooting

### EA Won't Connect to API
**Error:** `API_CALL_QUEUED` with no response

**Solutions:**
1. Verify `ApiToken` is correct
2. Check Internet connection
3. Ensure your broker allows automated trading
4. In MT5: **Tools > Options > Expert Advisors**
   - Enable "Allow WebRequest for listed URLs"
   - Add `https://api.elirox.com` to whitelist

### No Trading Signals Generated
**Possible Causes:**
1. Indicator values are neutral (30 < RSI < 70)
2. MACD isn't confirming (if UseMACD = TRUE)
3. Symbol not available in MT5

**Fix:**
- Check Journal for indicator values
- Open multiple symbols
- Adjust RSI levels if needed

### Trades Not Placed Despite Signal
```
Check:
1. AutoTradeMode is TRUE
2. API Token is valid
3. Account has sufficient balance
4. Open positions < MaxOpenPositions
5. Check WebRequest permissions
```

### API Connection Fails
1. Verify MT5 has internet access
2. Check firewall settings
3. Ensure WebRequest is enabled in options
4. Test with simpler API call first

---

## PART 7: Trading Strategy Explanation

### Entry Signals
The EA uses **RSI + MACD confirmation**:

**BUY Signal:**
- RSI < 30 (oversold condition)
- MACD above signal line
- Entry at ASK price
- TP: ASK + 100 pips
- SL: ASK - 50 pips

**SELL Signal:**
- RSI > 70 (overbought condition)
- MACD below signal line
- Entry at BID price
- TP: BID - 100 pips
- SL: BID + 50 pips

### Risk Management
- **Trailing Stop:** Automatically moves stop loss as profit increases
- **Max Positions:** Limits correlated exposure
- **Lot Size:** Fixed, controls position size

### Symbols Analyzed
```
EURUSD, GBPUSD, USDJPY, USDCHF, AUDUSD, NZDUSD
```

---

## PART 8: Customization Guide

### Change Lot Size
```
Modify: LotSize = 0.1
(Usually: 0.01-0.5 for standard accounts)
```

### Change Profit Target
```
Modify: TakeProfitPips = 100
(Higher = more profit but fewer successful trades)
```

### Change Risk Per Trade
```
Modify: StopLossPips = 50
(Lower = tighter stop, less slippage tolerance)
```

### Add More Symbols
Edit in the EA code:
```
string symbolList[] = {"EURUSD", "GBPUSD", "USDJPY", ..., "YOUR_SYMBOL"};
```

### Change Analysis Timeframe
```
input int AnalysisTimeframe = PERIOD_H1;  // 1-Hour instead of 15-min
Options: PERIOD_M5, M15, M30, H1, H4, D1
```

### Adjust RSI Parameters
```
RSILevel = 14          // Period
RSIOverbought = 70     // Sell threshold
RSIOversold = 30       // Buy threshold
```

---

## PART 9: Monitoring & Maintenance

### Daily Checks
- [ ] EA is running (no red X on chart)
- [ ] No errors in Journal
- [ ] All trades visible in MT5 and Elirox
- [ ] Stop losses and Take Profits are correct

### Weekly Review
- [ ] Win rate >= 45%
- [ ] Average loss < Average profit
- [ ] No unexpected equity drawdowns
- [ ] API connectivity stable

### Monthly Actions
- [ ] Review performance statistics
- [ ] Adjust parameters if needed
- [ ] Test new symbol combinations
- [ ] Update stop loss/profit levels

---

## PART 10: Important Notes

⚠️ **DISCLAIMERS:**
1. **This is an automated trading system** - trades happen without your intervention
2. **Past performance ≠ Future results**
3. **Market conditions change** - strategy may need adjustments
4. **Always use stop losses** - protect your capital
5. **Start small** - test thoroughly before scaling
6. **Monitor regularly** - don't set and forget

---

## PART 11: Elirox API Reference

### Available Endpoints

**Get Active Orders**
```
GET /api/v1/trading/orders/opened?accountID={accountID}
```

**Create Order**
```
POST /api/v1/trading/orders
Body: {
  "symbol": "EURUSD",
  "orderType": "ORDER_TYPE_BUY",
  "volume": 0.1,
  "takeProfitPrice": 1.2050,
  "stopLossPrice": 1.2000,
  "accountID": 12345
}
```

**Close Order**
```
POST /api/v1/trading/orders/{orderId}
```

**Modify Order**
```
PUT /api/v1/trading/orders/{orderId}
Body: {
  "stopLossPrice": 1.1950,
  "takeProfitPrice": 1.2100
}
```

**Get Closed Orders**
```
GET /api/v1/trading/orders/closed?accountID={accountID}
```

---

## Support & Contact
- Elirox Support: https://support.elirox.com
- MT5 Documentation: https://www.metatrader5.com/en/user-guide
- API Docs: https://docs.elirox.com/api

---

## Next Steps
1. ✅ Generate API Token
2. ✅ Copy EA to MT5
3. ✅ Test in Demo (1-2 weeks)
4. ✅ Monitor signals (3-5 days)
5. ✅ Enable real trading (small)
6. ✅ Scale up carefully

**Good luck trading!** 🚀
