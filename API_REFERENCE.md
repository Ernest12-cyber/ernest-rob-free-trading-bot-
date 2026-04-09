# Ernest Rob API Reference for MetaTrader 5

Complete API documentation extracted from the Ernest Rob source code.

---

## Authentication

### API Token
- **Location:** Ernest Rob Dashboard > Settings > API
- **Header:** `Authorization: Bearer YOUR_API_TOKEN`
- **Content-Type:** `application/json`

### Rate Limits
- 100 requests per minute
- 10,000 requests per day
- Implement request throttling in EA

---

## Core Trading Endpoints

### 1. Get Active Orders
```
GET /api/v1/trading/orders/opened?accountID={accountID}

Response:
{
  "orders": [
    {
      "orderID": "ord_123456",
      "symbol": "EURUSD",
      "orderType": "ORDER_TYPE_BUY",
      "volume": 0.1,
      "openPrice": 1.1050,
      "openTime": "2024-04-10T10:30:00Z",
      "takeProfitPrice": 1.1150,
      "stopLossPrice": 1.1000,
      "profit": 100.50,
      "status": "OPENED"
    }
  ]
}
```

### 2. Get Pending Orders
```
GET /api/v1/trading/orders/pending?accountID={accountID}

Returns orders waiting to be placed
```

### 3. Get Closed Orders
```
GET /api/v1/trading/orders/closed?accountID={accountID}

Response includes closed positions and results
```

### 4. Create Order
```
POST /api/v1/trading/orders

Request Body:
{
  "symbol": "EURUSD",
  "orderType": "ORDER_TYPE_BUY",
  "volume": 0.1,
  "takeProfitPrice": 1.1150,
  "stopLossPrice": 1.1000,
  "accountID": 12345,
  "comment": "RSI oversold signal"
}

Response:
{
  "orderID": "ord_789012",
  "status": "CREATING",
  "timestamp": "2024-04-10T10:35:00Z"
}
```

### 5. Close Order
```
POST /api/v1/trading/orders/{orderID}

Request Body:
{
  "closePrice": 1.1090,
  "volume": 0.1
}

Response:
{
  "orderID": "ord_789012",
  "status": "CLOSED",
  "profit": 40.00,
  "timestamp": "2024-04-10T10:45:00Z"
}
```

### 6. Cancel Order
```
DELETE /api/v1/trading/orders/{orderID}

Response:
{
  "orderID": "ord_789012",
  "status": "CANCELED",
  "timestamp": "2024-04-10T10:50:00Z"
}
```

### 7. Modify Order
```
PUT /api/v1/trading/orders/{orderID}

Request Body (all fields optional):
{
  "takeProfitPrice": 1.1200,
  "stopLossPrice": 1.0950,
  "comment": "Updated SL due to volatility"
}

Response:
{
  "orderID": "ord_789012",
  "status": "MODIFIED",
  "timestamp": "2024-04-10T10:55:00Z"
}
```

---

## Quote/Price Data Endpoints

### 1. Get Last Price
```
GET /api/v1/quotes/{broker}?symbol=EURUSD

Response:
{
  "symbol": "EURUSD",
  "price": 1.1075,
  "timestamp": "2024-04-10T10:30:45Z"
}
```

### 2. Get Bid/Ask Price
```
GET /api/v1/quotes/bid-ask/{broker}?symbol=EURUSD

Response:
{
  "symbol": "EURUSD",
  "bid": 1.1073,
  "ask": 1.1077,
  "spread": 0.0004,
  "timestamp": "2024-04-10T10:30:45Z"
}
```

### 3. Get Candles/OHLC Data
```
GET /api/v1/quotes/candles

Query Parameters:
- symbol=EURUSD (required)
- broker=Exness (required)
- timeframe=15 (1,5,15,30,60,240,1440)
- from=1712700000 (unix timestamp)
- to=1712786400 (unix timestamp)
- limit=100

Response:
{
  "candles": [
    {
      "time": 1712700000,
      "open": 1.1050,
      "high": 1.1080,
      "low": 1.1040,
      "close": 1.1075,
      "volume": 1500000
    }
  ]
}
```

---

## Account Management Endpoints

### 1. Get All Accounts
```
GET /api/v1/accounts/all

Response:
{
  "accounts": [
    {
      "accountID": "acc_123456",
      "broker": "Exness",
      "accountType": "live",
      "balance": 10000.00,
      "equity": 10500.00,
      "margin": 2000.00,
      "marginLevel": 525.00,
      "status": "active"
    }
  ]
}
```

### 2. Get Account Details
```
GET /api/v1/accounts/{accountID}

Response includes account balance, equity, margin info
```

### 3. Create Account
```
POST /api/v2/accounts

Request Body:
{
  "broker": "Exness",
  "accountType": "demo",
  "accountName": "My Demo Account"
}
```

### 4. Reset Demo Account
```
POST /api/v1/accounts/{accountID}/reset

Response:
{
  "status": "reset",
  "newBalance": 10000.00
}
```

---

## Automated Trading (Robots) Endpoints

### 1. Get Active Robots
```
GET /api/v1/robots/active?accountID={accountID}

Response:
{
  "robots": [
    {
      "robotID": "robot_123",
      "name": "RSI Bot v1",
      "symbol": "EURUSD",
      "status": "running",
      "openTrades": 3,
      "totalProfit": 1250.50,
      "startTime": "2024-04-10T08:00:00Z"
    }
  ]
}
```

### 2. Get Stopped Robots
```
GET /api/v1/robots/stopped?accountID={accountID}
```

### 3. Run Robot
```
POST /api/v2/robots

Request Body:
{
  "name": "RSI Bot v1",
  "symbol": "EURUSD",
  "accountID": 12345,
  "strategy": "rsi",
  "rsiPeriod": 14,
  "rsiBuy": 30,
  "rsiSell": 70,
  "lotSize": 0.1,
  "takeProfitPips": 100,
  "stopLossPips": 50
}
```

### 4. Stop Robot
```
POST /api/v1/robots/stop/{robotID}?stopMode=END_OF_TRADING_CYCLE

stopMode options:
- ASAP (close immediately)
- END_OF_TRADING_CYCLE (close on TP/SL)
```

### 5. Delete Robot
```
DELETE /api/v1/robots/{robotID}
```

### 6. Rename Robot
```
PUT /api/v1/robots/{robotID}/name

Request Body:
{
  "name": "New Robot Name"
}
```

---

## Order Status Constants

### Order Types
```
ORDER_TYPE_BUY = "ORDER_TYPE_BUY"
ORDER_TYPE_SELL = "ORDER_TYPE_SELL"
ORDER_TYPE_LIMIT_BUY = "ORDER_TYPE_LIMIT_BUY"
ORDER_TYPE_LIMIT_SELL = "ORDER_TYPE_LIMIT_SELL"
TAKE_PROFIT_MARKET = "TAKE_PROFIT_MARKET"
STOP_LOSS_MARKET = "STOP_LOSS_MARKET"
```

### Order Status
```
CREATING = "CREATING"
CREATED = "CREATED"
PLACED = "PLACED"
OPENED = "OPENED"
CLOSED = "CLOSED"
CANCELED = "CANCELED"
REJECTED = "REJECTED"
FAILED = "FAILED"
```

### Trade Return Codes
```
TRADE_RETCODE_REQUOTE = "TRADE_RETCODE_REQUOTE"
TRADE_RETCODE_REJECT = "TRADE_RETCODE_REJECT"
TRADE_RETCODE_CANCEL = "TRADE_RETCODE_CANCEL"
TRADE_RETCODE_PLACED = "TRADE_RETCODE_PLACED"
TRADE_RETCODE_DONE = "TRADE_RETCODE_DONE"
TRADE_RETCODE_DONE_PARTIAL = "TRADE_RETCODE_DONE_PARTIAL"
TRADE_RETCODE_ERROR = "TRADE_RETCODE_ERROR"
TRADE_RETCODE_TIMEOUT = "TRADE_RETCODE_TIMEOUT"
TRADE_RETCODE_INVALID_VOLUME = "TRADE_RETCODE_INVALID_VOLUME"
TRADE_RETCODE_INVALID_PRICE = "TRADE_RETCODE_INVALID_PRICE"
TRADE_RETCODE_INVALID_STOPS = "TRADE_RETCODE_INVALID_STOPS"
TRADE_RETCODE_TRADE_DISABLED = "TRADE_RETCODE_TRADE_DISABLED"
TRADE_RETCODE_MARKET_CLOSED = "TRADE_RETCODE_MARKET_CLOSED"
TRADE_RETCODE_NO_MONEY = "TRADE_RETCODE_NO_MONEY"
```

### Deal Reason
```
DEAL_REASON_CLIENT = "DEAL_REASON_CLIENT"
DEAL_REASON_EXPERT = "DEAL_REASON_EXPERT"
DEAL_REASON_TP = "DEAL_REASON_TP" (Take Profit)
DEAL_REASON_SL = "DEAL_REASON_SL" (Stop Loss)
DEAL_REASON_SO = "DEAL_REASON_SO" (Stop Out)
```

---

## Broker Support

Elirox supports 50+ brokers:

**Major Brokers:**
- Demo Account
- OctaFX
- Exness
- XM
- OANDA
- Pepperstone
- FBS
- AvaTrade
- FXCM
- Alpari
- Libertex
- Titan FX
- IC Markets
- CMC Markets
- HF Markets
- AXI
- Capex
- Eightcap
- InstaForex
- TickMill
- ThinkMarkets
- FxPro
- ATFX
- BDSwiss
- XTB
- Vantage
- ...and 20+ more

---

## Error Handling

### Common Error Responses

**401 Unauthorized**
```json
{
  "error": "Invalid or expired API token",
  "code": 401
}
```

**400 Bad Request**
```json
{
  "error": "Invalid request parameters",
  "details": {
    "volume": "Volume must be between 0.01 and 100"
  },
  "code": 400
}
```

**404 Not Found**
```json
{
  "error": "Order not found",
  "code": 404
}
```

**429 Too Many Requests**
```json
{
  "error": "Rate limit exceeded",
  "retryAfter": 60,
  "code": 429
}
```

**500 Server Error**
```json
{
  "error": "Internal server error",
  "code": 500
}
```

---

## MQL5 Implementation Examples

### Example 1: Create Order in MQL5
```mql5
string CreateOrderRequest(string symbol, string orderType, double volume,
                          double tp, double sl, int accountID) {
    string json = "{";
    json += "\"symbol\":\"" + symbol + "\",";
    json += "\"orderType\":\"" + orderType + "\",";
    json += "\"volume\":" + DoubleToString(volume, 2) + ",";
    json += "\"takeProfitPrice\":" + DoubleToString(tp, 5) + ",";
    json += "\"stopLossPrice\":" + DoubleToString(sl, 5) + ",";
    json += "\"accountID\":" + IntegerToString(accountID);
    json += "}";
    return json;
}
```

### Example 2: Modify Order in MQL5
```mql5
string ModifyOrderRequest(string orderID, double newSL, double newTP) {
    string json = "{";
    json += "\"stopLossPrice\":" + DoubleToString(newSL, 5) + ",";
    json += "\"takeProfitPrice\":" + DoubleToString(newTP, 5);
    json += "}";
    return json;
}
```

### Example 3: Get Active Orders in MQL5
```mql5
char result[];
string url = "https://api.elirox.com/api/v1/trading/orders/opened?accountID=12345";
string headers = "Content-Type: application/json\r\n";
headers += "Authorization: Bearer YOUR_API_TOKEN";

int res = WebRequest("GET", url, "", 5000, NULL, result, headers);
if (res >= 200 && res < 300) {
    Print("Success: ", CharArrayToString(result));
} else {
    Print("Error: ", res);
}
```

---

## Best Practices

1. **Always Include Stop Loss**
   - Protect against unexpected market moves
   - Never trade without SL

2. **Use Appropriate Lot Sizes**
   - Start with 0.01 (micro lot)
   - Don't risk more than 2% per trade
   - Scale up gradually

3. **Implement Error Handling**
   - Check HTTP response codes
   - Log all API errors
   - Implement retry logic

4. **Manage API Calls**
   - Don't exceed rate limits
   - Batch requests when possible
   - Cache frequently requested data

5. **Monitor Account Health**
   - Check margin levels regularly
   - Prevent stop-outs
   - Maintain adequate equity

6. **Test Thoroughly**
   - Start with demo account
   - Run for 1-2 weeks minimum
   - Test in different market conditions
   - Monitor all edge cases

---

## Rate Limit Handling

```mql5
if (res == 429) {
    int retryAfter = 60; // Default 60 seconds
    Sleep(retryAfter * 1000);
    // Retry request
}
```

---

## Webhook Events (Future Feature)

Subscribe to order events:
```
POST /api/v1/webhooks/subscribe
{
  "event": "order_created",
  "endpoint": "https://your-server.com/webhook"
}
```

---

## Additional Resources

- Elirox Documentation: https://docs.elirox.com
- MetaTrader 5 API: https://www.metatrader5.com/en/user-guide
- REST API Standard: https://restfulapi.net/

---

## Version History
- v1.0 - Initial API release (April 2024)
- v1.1 - Added robot management endpoints
- v1.2 - WebSocket support (in development)
- v2.0 - Advanced strategy builder (Q2 2024)

---

Last Updated: April 10, 2024

