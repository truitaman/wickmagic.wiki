# 📘 Wick_Magic – Trading Sniper  
**Precision Strategy for Gunbot**  
_Trade like a sniper. No noise, just clean logic._

---

## 🔹 1. Introduction

**Wick_Magic** is a powerful, precision-driven trading strategy custom-built for Gunbot. It avoids noisy indicators and unreliable signals by focusing on real market structure and volatility logic.

Wick_Magic combines:
- 🎯 **Smart entries** based on candle color, RSI, ADX, and breakouts  
- 💰 **Partial exit logic** for safer recovery from drawdowns  
- 🔁 **Dynamic DCA** with risk filters and smart capital usage  
- 📉 **Volatility-based trailing stops** using ATR  
- 📊 **Visual chart annotations and full logging**  

It’s ideal for traders who want fewer but higher-conviction trades, smoother DCA scaling, and safe, logic-driven exits.

---

## 🔹 2. Installation Guide

1. Add the strategy file (`wick-magic.js`) to your Gunbot `customStrategies/` folder.
2. In Gunbot GUI, assign the strategy to your trading pair.
3. Load the configuration from `customStratEditor.json` (GUI compatible).
4. Set your preferred settings via GUI.
5. Run in paper or live mode.

> ⚠️ **Important**: This is a **spot-only** strategy. It does not support futures.

---

## 🔹 3. Strategy Logic Overview

### ✅ Entry Conditions
- **Heikin Ashi flip (Red → Green)**  
- **RSI recovery from oversold**  
- **Volume confirmation** (relative to average)  
- **ADX trend direction (DI+ > DI-)**  
- **Breakout entry** on new highs with RSI ≥ threshold  
- **Pullback entry** during dips in confirmed uptrends  

### 🔁 DCA Conditions

- Only triggers if price drops more than `DCA_PERCENT_DROP` (default: 2%)
- Confirms RSI oversold, green Heikin Ashi candle, or bullish WRI before buying
- **Partial-sell stacking is enabled**:  
  After a partial sell, the strategy **re-opens entry conditions**, allowing DCA or breakout buys if the trend resumes
- Prevents DCA spam by locking out double buys in the same candle
- Enforces cooldown and distance logic to avoid overexposure

### 💰 Sell Conditions
- **Direct sell** if ROE ≥ target and candle closes red  
- **Trailing stop** activated above break-even, based on dynamic ATR logic  
- **Heikin Ashi red candle** confirmation needed to exit on trail  
- **Partial sells**:
  - Trigger when price is **below unit cost**
  - Only allowed if there is a **lower-priced buy in the order stack**
  - Ensures the subset being sold has a **minimum profit margin**
  - Helps reduce risk exposure without locking in a net loss


### 🛡️ Risk Protections
- No duplicate buys within same candle
- Cooldown enforcement after buys
- Trailing is cancelled if market reverses below break-even
- Visual chart annotations guide trader activity

---

## 🔹 4. Strategy Settings (Custom GUI)

### 📦 Essential Controls

| Setting | Description | Example |
|--------|-------------|---------|
| `TRADING_LIMIT` | Amount used per trade | 50 |
| `CAPITAL` | Total capital tracked for risk % | 1000 |
| `PERIOD` | Candle timeframe (minutes) | 5 |
| `CANDLES_LENGTH` | Lookback for historical calc | 400 |

---

### 🧠 Entry Configuration

| Setting | Purpose |
|--------|---------|
| `USE_HA_ENTRY` | Enable Heikin Ashi-based entries |
| `AGGRESSIVE_MODE` | RSI ≥ 31 + green HA |
| `ULTRA_AGGRESSIVE_MODE` | RSI ≥ 33 + green HA |
| `USE_BREAKOUT_ENTRY` | Breakout buys on new highs |
| `RSI_BUY_LEVEL` | Entry RSI threshold (default: 31) |
| `RSI_SELL_LEVEL` | RSI needed for breakout confirmation |

---

### 📊 Volume & Trend Filters

| Setting | Purpose |
|--------|---------|
| `VOLUME_THRESHOLD_LOW` | Min relative volume |
| `VOLUME_THRESHOLD_HIGH` | Max volume allowed |
| `VOLUME_LOOKBACK` | Candles used to average volume |
| `WRI_THRESHOLD` | Wick Ratio Index (volatility entry filter) |

---

### 💸 DCA Scaling Logic

| Setting | Description |
|--------|-------------|
| `DCA_PERCENT_DROP` | Drop required to DCA (default 2%) |
| `DCA_AGGRESSIVE_RANGE` | Extra scaling during hard falls |
| `FORCE_DCA_ALWAYS_ON` | Ignores logic and always DCA on drop (not recommended) |

---

### 📈 Profit & Trailing Controls

| Setting | Description |
|--------|-------------|
| `GAIN` | ROE % required to enable trailing |
| `TRAILING_PERCENT` | Static fallback trailing %
| `MIN_PROFIT` | Min profit needed to allow a sell |
| `MIN_TRAIL_PERCENT` / `MAX_TRAIL_PERCENT` | Dynamic trail bounds via ATR |
| `USE_ELASTIC_TRAILING` | Uses volatility (ATR) to flex trailing stop distance |

---

### ⚙️ Technical Behavior

| Setting | Description |
|--------|-------------|
| `ENABLE_LOGGING` | Enable console logs |
| `STDV` | BB standard deviation for WRI |
| `SMAPERIOD` | Period for BB/WRI calculations |

---

## 🔹 5. Visuals & Notifications

Wick_Magic shows live visual feedback on your Gunbot chart:
- 🔁 **Trailing Stop line**
- 💸 **Partial Sell zones**
- 🟥 **DCA freeze levels**
- ✅ **Buy marks**

It also logs each major decision (entry, sell, DCA) in the console and sends GUI notifications.

---

## 🔹 6. Example Behaviors

- **Enters** after HA turns green + RSI > 31 + volume confirms  
- **DCA** only if price drops hard and RSI or WRI validate  
- **Stacks** after partial sell if price action aligns (e.g., pullback + trend)
- **Sells** at profit if a red HA candle closes post-ROE  
- **Partial sells** trigger during drawdowns to reduce risk  
- **Trailing** adapts to volatility and locks profits when trends slow

---

## 🔹 7. Tips & Best Practices

- Trailing, DCA freeze zones, and partial sells are fully visualized
- After a partial sell, **the strategy re-evaluates the market for stacking re-entries**, allowing a controlled return into a trade at better prices
- Set `CAPITAL` to reflect your real exposure limit to avoid over-scaling
- Best used on trending assets with clean volatility structure

---

## 🔹 8. Requirements

> 🛠️ _To run this strategy, you need a valid Gunbot license._  
> Grab Gunbot at [gunbot.com](https://gunbot.com) or [gunbot.com/es](https://gunbot.com/es)
