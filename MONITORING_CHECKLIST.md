# Ernest Rob MT5 Bot - Monitoring & Troubleshooting Checklist

## Daily Monitoring Checklist

Use this checklist every day to ensure your trading bot is functioning correctly.

---

## ✅ Morning Startup (Before Trading Session)

- [ ] **EA Status**
  - [ ] EA icon visible on chart (no red X)
  - [ ] No compilation errors
  - [ ] Journal shows "EA initialized"
  
- [ ] **API Connectivity**
  - [ ] Recent log entries in Journal (within last 15 min)
  - [ ] No connection timeout errors
  - [ ] API token still valid (check Elirox > Settings)

- [ ] **Account Status**
  - [ ] Connected to correct broker account
  - [ ] Account balance displays correctly
  - [ ] Sufficient funds for trading (> 1000 USD recommended)

- [ ] **Market Data**
  - [ ] All symbols show current quotes
  - [ ] No "symbol not available" errors
  - [ ] Spreads appear normal

---

## 📊 Hourly Monitoring (During Trading Hours)

Every hour, check:

```
Time: ________  Date: ________

[ ] EA Running?
    Status: [ ] Yes [ ] No [ ] Error
    Notes: ________

[ ] Orders Placed?
    Count: ____
    Recent Order: ________

[ ] P&L Status
    Balance: $________
    Equity: $________
    Margin Used: $________
    
[ ] Errors in Journal?
    [ ] None [ ] Minor [ ] Critical
    Error: ________

[ ] Open Positions
    Count: ____
    Largest Trade: ________
```

---

## 🚨 Error Troubleshooting Guide

### Problem 1: Red X on Chart (EA Not Running)

**Symptoms:**
- Chart shows red X instead of EA name
- No trades placed
- Journal shows initialization errors

**Solutions:**

1. **Check Compilation**
   ```
   Tools > MetaEditor > File > Compile
   Look for error messages
   ```
   ✓ Fix syntax errors and recompile
   ✓ Ensure all brackets { } are closed
   ✓ Check variable declarations

2. **Check Permissions**
   ```
   Tools > Options > Expert Advisors
   [ ] Enable Expert Advisors
   [ ] Enable "Allow WebRequest for listed URLs"
   Add to whitelist:
   - https://api.elirox.com
   [ ] Apply > OK
   ```

3. **Restart MT5**
   - Close MT5 completely
   - Reopen and re-attach EA
   - Check if it initializes

---

### Problem 2: "API_CALL_QUEUED" - No Actual Trades

**Symptoms:**
- Journal shows orders being placed
- No trades appear in MT5 terminal
- No trades appear in Elirox

**Solutions:**

1. **Verify API Token**
   ```
   Check in EA Settings:
   ApiToken = "______"
   
   Go to Elirox > Settings > API
   - [ ] Token is current (not expired)
   - [ ] Copy exact token (including underscores)
   - [ ] Paste into EA settings
   - [ ] Detach EA and reattach
   ```

2. **Check WebRequest Permissions**
   ```
   Tools > Options > Expert Advisors > WebRequest
   - [ ] Add https://api.elirox.com
   - [ ] Click "Add"
   - [ ] Apply changes
   - [ ] Restart MT5
   ```

3. **Test API Connectivity**
   ```
   In Journal, you should see:
   "API Call: POST https://api.elirox.com/api/v1/trading/orders"
   
   If not appearing:
   - Check internet connection
   - Check firewall blocking
   - Try disabling antivirus temporarily
   ```

---

### Problem 3: "AutoTradeMode: FALSE" - No Automatic Trades

**Expected Behavior:**
- Journal shows signals
- No actual orders placed
- Just monitoring mode

**To Enable Automatic Trading:**
1. Verify it worked manually first
2. In EA Settings: AutoTradeMode = **TRUE**
3. Detach EA from chart
4. Reattach EA to chart
5. Confirm dialog shows AutoTradeMode = TRUE

---

### Problem 4: No Trading Signals Generated

**Symptoms:**
- No BUY or SELL signals in Journal
- Only sees "NONE" action
- EA running but market analysis shows no signals

**Solutions:**

1. **Check RSI Values**
   ```
   Journal shows:
   "RSI: 50.00"
   
   This is neutral! Needs:
   RSI < 30 for BUY
   RSI > 70 for SELL
   
   Fix: Wait for more extreme RSI or:
   Reduce RSIOverbought = 60
   Increase RSIOversold = 40
   ```

2. **Disable MACD Filter (Test)**
   ```
   If MACD is blocking signals:
   Set UseMACD = FALSE
   
   This removes confirmation requirement.
   Monitor if signals become more frequent.
   ```

3. **Check Symbol Activity**
   ```
   Ensure symbols are active:
   - EURUSD should be open during EU/US hours
   - GOLD during US session
   - GBPUSD during London hours
   
   Add more symbols to symbol list
   ```

---

### Problem 5: Consistent Losses

**Symptoms:**
- Trades placed correctly
- But mostly losing trades
- Account equity declining

**Analysis Checklist:**

```
[ ] Win Rate: ____% 
    If < 35%: Strategy needs adjustment

[ ] Average Win vs Loss
    Win: $____  Loss: $____
    If Loss > Win: Reduce TP or increase SL

[ ] Drawdown
    Peak Equity: $____
    Current Equity: $____
    Drawdown: ____%
    If > 10%: Reduce lot size

[ ] Profit Factor
    Gross Profit / Gross Loss = ____
    If < 1.5: Strategy underperforming
```

**Fixes:**
- Increase `StopLossPips` (wider stops)
- Decrease `TakeProfitPips` (take profits quicker)
- Reduce `LotSize` 
- Add more filters/confirmation
- Test different timeframes

---

### Problem 6: Account Margin Call Risk

**Symptoms:**
- Margin Level < 100%
- Cannot place new trades
- Warning messages in Terminal

**Journal Entry:**
```
"Margin Level: 75% - WARNING"
```

**Immediate Actions:**
1. Stop EA immediately
2. Close losing positions first
3. Add deposit to account OR
4. Reduce lot size significantly

**Prevention:**
- Set `MaxOpenPositions = 3` (lower)
- Use `LotSize = 0.01` (micro lot)
- Higher `StopLossPips = 75-100`
- Monitor margin daily

---

## 📈 Performance Metrics

### Weekly Performance Report

Date: _________ to _________

```
Total Orders Placed: ____
Winning Orders: ____ (____%)
Losing Orders: ____ (____%)

Gross Profit: $________
Gross Loss: $________
Net Profit/Loss: $________

Largest Win: $________
Largest Loss: $________

Starting Equity: $________
Ending Equity: $________
Return: ____%

Drawdown: ____%
Profit Factor: ____

Average Trade Profit: $________
Average Trade Duration: ____ min

Best Performing Symbol: ________
Worst Performing Symbol: ________

Issues Encountered:
[ ] Slippage
[ ] API Delays
[ ] Margin Concerns
[ ] Signal Quality

Notes:
________________________________
________________________________
```

---

## 🔧 Adjustment Guide

### If Win Rate Too Low (< 40%)

Try These Changes:

**Option A: Tighter Filters**
```
Increase:
- RSIOverbought = 75 (was 70)
- RSIOversold = 25 (was 30)

This generates fewer but higher-quality signals
```

**Option B: Better Confirmation**
```
Set UseMACD = TRUE (if currently FALSE)
Adds second confirmation layer
```

**Option C: Wider Stops**
```
StopLossPips = 75 (was 50)
LotSize = 0.05 (was 0.1)

Allows more room for price movement
```

### If Take Profits Too Tight (Constant Slippage)

```
Increase TakeProfitPips:
From: 100
To: 150 or 200

But monitor for reduced win rate
```

### If Trades Getting Caught in Noise

```
Change AnalysisTimeframe:
From: PERIOD_M15
To: PERIOD_H1 (1-hour)

Higher timeframes = less noise
```

---

## 📋 Maintenance Schedule

### Daily (5 minutes)
- [ ] Check EA running status
- [ ] Verify no critical errors
- [ ] Count open positions

### Weekly (15 minutes)
- [ ] Complete performance report
- [ ] Review trade metrics
- [ ] Check for pattern issues
- [ ] Verify API token valid

### Monthly (30 minutes)
- [ ] Full analysis with adjustments
- [ ] Compare to previous months
- [ ] Update parameters if needed
- [ ] Backup settings/journal logs

### Quarterly (1 hour)
- [ ] Evaluate overall strategy
- [ ] Review all metrics
- [ ] Compare to benchmarks
- [ ] Decide on scaling

---

## 🛡️ Risk Management Checklist

Daily Risk Check:

```
Current Status:
[ ] Margin Level: ___% (must be > 200%)
[ ] Open Positions: ____ (max should be 5)
[ ] Largest Single Trade: $____ 
    (should be < 5% of account)
[ ] Total Exposure: $____ 
    (should be < 20% of equity)

Risk Calculations:
Total Risk = (LotSize × StopLossPips × 10)
Risk per Trade = Total Risk / Number of Positions

Example:
LotSize = 0.1, StopLoss = 50 pips
Risk per Trade = 50 USD

Account Exposure = Risk × OpenPositions
If 5 positions = 250 USD risk
Safe if Account = 5000+ USD
```

---

## 🚨 Critical Alerts

Stop Trading Immediately If:

- [ ] Margin Level drops below 100%
- [ ] API shows persistent 401 (unauthorized) errors
- [ ] More than 3 consecutive losing trades
- [ ] Unexpected equity drop > 5% in one day
- [ ] Broker connection lost
- [ ] Unusual spread widening (> 10 pips)

**Action:**
1. Stop EA immediately
2. Document what happened
3. Close problematic positions
4. Investigate root cause
5. Only resume after fixing issue

---

## 📞 Getting Help

### Check These Resources First:

1. **EA Journal Tab**
   - Most detailed information
   - Copy error messages
   - Check timestamps

2. **Elirox API Status**
   - https://status.elirox.com
   - Check for outages

3. **Elirox Support Docs**
   - https://docs.elirox.com
   - API reference guide

4. **MT5 Documentation**
   - https://www.metatrader5.com/en/user-guide
   - MQL5 reference

### When to Contact Support:

**Elirox Support:**
- API errors (401, 500)
- Order placement failures
- Account connectivity issues
- Email: support@elirox.com

**Broker Support:**
- Account restrictions
- Margin call issues
- Connection problems
- Unusual behavior

**MT5 Support:**
- EA compilation errors
- WebRequest issues
- Indicator problems
- Metatrader5.com forum

---

## Template: Daily Monitoring Log

```
=== DAILY LOG ===
Date: ________

Morning Status:
- EA Status: [ ] Running [ ] Error [ ] Stopped
- API: [ ] Connected [ ] Error [ ] Timeout
- Account: [ ] Normal [ ] Warning [ ] Critical
- Balance: $________

Trading Activity:
- New Orders: ____
- Orders Closed: ____
- Net P&L: $________

Issues:
[ ] None
[ ] Minor: ________________
[ ] Major: ________________

Actions Taken:
________________________________
________________________________

Notes:
________________________________
________________________________

Signature: _________________ Date: _________
```

---

## Statistics Tracking Template

Month: __________

| Date | Open Pos | Profit | Margin | Status | Notes |
|------|----------|--------|--------|--------|-------|
| 1    | __       | $__    | ___%   | ✓/✗   | __    |
| 2    | __       | $__    | ___%   | ✓/✗   | __    |
| 3    | __       | $__    | ___%   | ✓/✗   | __    |
| ...  | ..       | ...    | ...    | ...    | ...   |

**Monthly Summary:**
```
Total Trading Days: ___
Profitable Days: ____ (___%)
Total P&L: $________
Largest Win Day: $________
Largest Loss Day: $________
Average Daily Return: ____%
```

---

**Remember:**
- Consistent monitoring = Better results
- Early problem detection = Less losses
- Proper documentation = Faster improvements

Stay alert, stay profitable! 📈

