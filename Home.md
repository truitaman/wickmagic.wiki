# 📘 Wick_Magic – Sniper Trading Strategy  
**Laser-focused entries. Dynamic exits. Logic, not luck.**
_Trade like a sniper. No noise, just clean logic._

---

## 🔹 1. Introduction

**Wick_Magic** is a powerful, precision-driven trading strategy custom-built for Gunbot. It avoids noisy indicators and unreliable signals by focusing on real market structure and volatility logic.

Wick_Magic combines:
- 🎯 **Smart entries** based on candle color, RSI, ADX, breakouts, volume, own trend algo and more
- 💰 **Partial exit logic** for safer recovery from drawdowns, smart algo with configurable minimal profit to exit
- 🔁 **Dynamic DCA** with risk filters and smart capital usage
- 📉 **Volatility-based trailing stops** using own algo  
- 📊 **Visual chart annotations and maniac level logging for debug**  

It’s ideal for traders who want fewer but higher-conviction trades, smoother DCA scaling, and safe, logic-driven exits.

## What’s New Since v2.9.5

🧊 **DCA Freeze Threshold (%)**  
After a partial sell, DCA is frozen until price retraces by the configured **DCA Freeze Threshold (%)** from the last partial sell price.

🔄 **DCA Trigger Drop (%) Base Reset**  
If price falls sharply from the last DCA, the DCA base resets using the latest low, controlled by **DCA Trigger Drop (%)**.

🏋️ **Candle Period (long)**  
Now you can use the **Candle Period (long)** setting to apply a long-timeframe trend filter that blocks buys and DCA in clear downtrends.

📐 **Min Dynamic Trail (%) / Max Dynamic Trail (%)**  
The trailing stop uses both **Min Dynamic Trail (%)** and **Max Dynamic Trail (%)** to set a volatility-based range.  
Includes **Minimal trailing possible** for high-speed volatility markets.

💸 **Enable Partial Sell** & **Use Legacy Fast Partial Sell**  
Improved partial-sell engine:  
- **Enable Partial Sell** for grouped partials  
- **Use Legacy Fast Partial Sell** for fast legacy partials  
Both are user-selectable and provide enhanced drawdown protection.

---

🟢 **Allow Breakout After Partial / Really aggressive**  
After a partial sell, you can allow stacking breakouts using the **Allow Breakout After Partial / Really aggressive** option.

🟧 **Enable Aggressive Entry** & **Enable Ultra Aggressive Entry**  
Choose **Enable Aggressive Entry** or **Enable Ultra Aggressive Entry** for more responsive entry signals, based on stricter or softer market criteria.

🟩 **Buy Enabled** & **Sell Enabled**  
New in the GUI: turn on/off all buy and sell orders at any time using **Buy Enabled** and **Sell Enabled**.

🔄 **Use Heikin Ashi Entry 2 Greens**  
Option to require two consecutive green Heikin Ashi candles for entries, via **Use Heikin Ashi Entry 2 Greens**.

🟠 **Enable Elastic Trailing**  
Enable **Enable Elastic Trailing** to make trailing stops dynamic and volatility-reactive.

🧰 **Enable Hard Stop / Usage Threshold (%) / Hard Reduction (%)**  
Enhanced capital management with  
- **Enable Hard Stop**  
- **Usage Threshold (%)**  
- **Hard Reduction (%)**

🟦 **Enable Console Logging**  
Switch on detailed console logs for advanced troubleshooting.

🟨 **Heal a bag from another strategy / Heal Time out - Set value in Hours**  
Experimental: Use **Heal a bag from another strategy** and **Heal Time out - Set value in Hours** to recover stuck bags from external sources.

---

### What’s new in RC 2.9.3

- **Keep Quote of coin/token**  
  Retain a portion of your quote balance (e.g., BTC or any other shitcoin) with **Keep Quote of coin/token**.

- **Ignore Trades Before**  
  Avoid other old trades interfering with your new Gunbot trading cycle via **Ignore Trades Before**.

- **Buy Enabled & Sell Enabled**  
  Instantly enable or disable all buys and sells from the GUI.

- **Use Heikin Ashi Entry 2 Greens**  
  Require two green HA candles for safer confirmation before entry.

- **Expanded Sidebar and Logging**  
  More real-time stats and visual chart notifications for every buy, sell, partial, DCA, trailing and hard stop event.

---

## What’s New in RC 2.9.4

⚡ **Breakout RSI Level & Buffer**  
Fine-tune your breakout entries with the new **RSI Breakout Level** and **Breakout Buffer** options. Control exactly when breakout buys trigger, filtering out noise and chasing only the strongest momentum moves.

🛡️ **Self-Healing Bag State**  
Never get stuck after a restart or migration—Wick_Magic now auto-recovers internal bag state and DCA info for seamless hands-off trading.

🔄 **Dynamic Trailing Reset**  
Trailing stops are now even smarter: if price dumps fast, the trailing base is reset to keep your protection close to price action, locking in more profits during wild swings.

---

**All these features are available and configurable from the GUI as of this release.**

---

## 🔹 2. Installation Guide

1. Set your preferred settings via GUI.
2. Run in Simulator or live mode.
3. In progress.

> ⚠️ **Important**: This is a **spot-only** strategy. It does not support futures (soon).

---

## 🔹 3. Strategy Logic Overview

### ✅ Entry Conditions
- **Heikin Ashi flip (Red → Green)**  
- **RSI recovery**  
- **Volume confirmation**  
- **trend direction algo**  
- **Breakout entry** on new highs with RSI threshold configurable
- **Pullback entry** during dips in confirmed uptrends

### 🔁 DCA Conditions

- Only triggers if price drops more than `DCA_PERCENT_DROP` (default: 2%)
- Confirms oversold, green Heikin Ashi candle, or bullish WRI before buying
- **Partial-sell stacking is enabled**:  
  After a partial sell, the strategy **re-opens entry conditions**, allowing DCA or breakout buys if the trend resumes
- Prevents DCA spam by locking out double buys in the same candle
- Enforces cooldown and distance logic to avoid overexposure

### 💰 Sell Conditions
- **Direct sell** if ROE ≥ target and candle closes red  
- **Trailing stop** activated above break-even, based on dynamic logic  
- **Heikin Ashi red candle** confirmation needed to exit on trail  
- **Partial sells**:
  - Trigger when price is **below unit cost**
  - Only allowed if there is a **lower-priced buy in the order stack**
  - Ensures the subset being sold has a **minimum profit margin**
  - Helps reduce risk exposure without locking in a net loss


### 🛡️ Risk Protections
- No duplicate buys within the same candle
- Cooldown enforcement after buys
- Trailing is cancelled if the market reverses
- Visual chart annotations guide trader activity

---

## 🔹 4. Strategy Settings (Custom GUI)

### 📦 Essential Parameters

| Setting                | Description                                                | Default |
|------------------------|------------------------------------------------------------|--------:|
| `CAPITAL`              | Total capital used to calculate exposure and DCA scaling   |   1000  |
| `TRADING_LIMIT`        | Amount used per individual trade                           |     20  |
| `PERIOD`               | Candle period in minutes                                   |      5  |
| `PERIOD_LONG`          | Long candle period for trend guard                         |    240  |
| `CANDLES_LENGTH`       | Candle history length                                      |    400  |
| `MIN_VOLUME_TO_SELL`   | Min position value allowed to sell                         |      5  |
| `IGNORE_TRADES_BEFORE` | Ignore trades before this timestamp                        |    "0"  |
| `KEEP_QUOTE`           | Retain part of quote balance (e.g., for holding a token)   |      0  |
| `BUY_ENABLED`          | Allow placing buy orders                                   |   true  |
| `SELL_ENABLED`         | Allow placing sell orders                                  |   true  |

---

### 🧠 Entry Configuration

| Setting                    | Purpose                                                         | Default |
|----------------------------|-----------------------------------------------------------------|--------:|
| `USE_HA_ENTRY`             | Enable Heikin Ashi-based entries                                |   true  |
| `AGGRESSIVE_MODE`          | Enable aggressive entries (early on green HA + RSI)             |  false  |
| `ULTRA_AGGRESSIVE_MODE`    | Enable ultra aggressive (softer RSI oversold + green HA)        |  false  |
| `USE_HA_TWO_ENTRY`         | Use Heikin Ashi Entry with two green candles                      |  false  |
| `USE_BREAKOUT_ENTRY`       | Breakout buys on new highs                                      |   true  |
| `BREAKOUT_NO_TREND`        | Allow breakout even with no strong trend                        |  false  |
| `ALLOW_STACKING_BREAKOUTS` | Allow stacking breakouts after partial sells                    |  false  |
| `PULLBACK_TEC`             | Allow pullback technical entries                                |   true  |
| `PULLBACK_NO_TREND`        | Allow pullback without strong trend                             |  false  |
| `RSI_BUY_LEVEL`            | Entry RSI threshold                                             |     30  |
| `RSI_SELL_LEVEL`           | RSI needed for breakout confirmation                            |     70  |
| `RSI_BUY_LEVEL_ULTRA`      | Ultra-aggressive entry RSI threshold                            |     31  |
| `RSI_SELL_LEVEL_ULTRA`     | Breakout/extended entry RSI threshold                           |     71  |

---

### 📊 Volume & Trend Filters

| Setting                 | Purpose                                   | Default |
|-------------------------|-------------------------------------------|--------:|
| `VOLUME_THRESHOLD_LOW`  | Min relative volume                       |    0.2  |
| `VOLUME_THRESHOLD_HIGH` | Max relative volume                       |      2  |
| `VOLUME_LOOKBACK`       | Candles used to average volume            |     50  |
| `WRI_THRESHOLD`         | Wick Ratio Index (volatility entry filter)|    0.2  |
| `STDV`                  | BB standard deviation for WRI             |   1.25  |
| `SMAPERIOD`             | SMA period for BB/WRI calculations        |     50  |
| `BREAKOUT_BARS`         | Lookback bars for breakout highs          |     50  |
| `USE_TREND`             | Enable trend Algo (Can take time to enter)|  false  |

---

### 💸 DCA Scaling Logic

| Setting                 | Description                                                  | Default |
|-------------------------|--------------------------------------------------------------|--------:|
| `FORCE_DCA_ALWAYS_ON`   | Ignore conditions and force DCA on every drop                |  false  |
| `DCA_PERCENT_DROP`      | Drop (%) required to DCA from last buy                       |      1  |
| `DCA_ZONE_THRESHOLD`    | % spacing between DCA buys in same zone                      |    0.5  |
| `MAX_DCA_TRADES`        | Max DCA buys per zone                                       |      2  |
| `DCA_AGGRESSIVE_RANGE`  | Extra scaling for aggressive DCA (% drop)                    |      3  |
| `FREEZE_BUYDOWN`        | Freeze DCA until price falls this % from last partial sell   |    0.5  |

---

### 📈 Profit & Trailing Controls

| Setting                  | Description                                             | Default |
|--------------------------|---------------------------------------------------------|--------:|
| `MIN_PROFIT`             | Minimum profit (%) to allow a sell                      |   0.7   |
| `GAIN`                   | Target ROE (%) to enable trailing or sell               |   1.5   |
| `AGGRESSIVE_EXIT`        | Require one red HA candle to exit                       |  false  |
| `PARTIALS`               | Enable partial sell before full exit                    |   true  |
| `PARTIAL_SELL_LEGACY`    | Use legacy fast partial sell mode                       |   true  |
| `TRAILING_PERCENT`       | Static fallback trailing %                              |   0.5   |
| `MIN_TRAIL_PERCENT`      | Minimum dynamic trail %                                 |   0.3   |
| `MAX_TRAIL_PERCENT`      | Maximum dynamic trail %                                 |     2   |
| `TRAILING_TIGHT_PERCENT` | Minimal trailing % for high-volatility market           |   0.1   |
| `USE_ELASTIC_TRAILING`   | Use volatility to flex trailing stop distance           |   true  |

---

### 🛡️ Risk & Protections

| Setting                   | Description                                    | Default |
|---------------------------|------------------------------------------------|--------:|
| `SMART_CAPITAL`           | Enable hard-stop capital management            |  false  |
| `SMART_CAPITAL_THRESHOLD` | Capital % usage to trigger hard-stop           |     90  |
| `HARD_REDUCTION`          | % of bag to sell when hard-stop triggers       |     20  |

---

### ⚙️ Technical Behavior

| Setting               | Description                                  | Default |
|-----------------------|----------------------------------------------|--------:|
| `ENABLE_LOGGING`      | Enable console logs                          |   true  |
| `DCA_HEAL_ENABLED`    | Heal a bag from another strategy             |  false  |
| `DCA_HEAL_TIMEOUT_HRS`| Hours before auto-healing the bag            |     24  |


## 🔹 4. Visuals & Chart Annotations

- **Trailing Stop**: `🤣 trailing the f*ck out of it`  
- **Partial-Sell zones**: `⚙️ partial SELL` & `⚙️ Next Partial Sell`  
- **DCA Freeze**: `⛔ DCA Freeze` after partial sells  
- **Smart-Capital Alert**: `💸 Waiting for Heavy Reduction` when Hard-Stop is active  
- **Buy Notifications**: Ultra, Aggressive, HA-flip, Double-Green, Breakout, Pullback, Re-entries

---

## 🔹 5. Visuals & Notifications

The sidebar shows live stats and context so you can quickly evaluate the market state, your position, and what the strategy is doing.

| Label                      | Description                                                                 |
|----------------------------|-----------------------------------------------------------------------------|
| **Pair**                   | The current trading pair (e.g., USDT - BTC)                                 |
| **ROE**                    | Current return on equity (% gain/loss over break-even)                      |
| **Unit cost**              | Your average entry price (break-even)                                       |
| **Bag value**              | Value of your current holdings (if any)                                     |
| **Wick Magic RC2.9.3**     | Strategy version running                                                    |
| **HA Entry Active**        | Indicates if Heikin Ashi entries are enabled                                |
| **Breakout Entry Active**  | Shows if breakout logic is allowed                                          |
| **WRI Threshold**          | Sensitivity threshold for Wick Ratio Index (used in volatility logic)       |
| **TotalCapital**           | Total capital set in strategy (used to calculate usage %)                   |
| **Used Capital**           | Sum of all active buy orders in USDT                                        |
| **Capital Used (%)**       | Capital usage as a percentage of Total Capital                              |
| **Drop Since Last Buy**    | Price drop percentage from the last buy                                     |
| **DCA Ready**              | If true, DCA is allowed right now based on DCA algo                         |
| **Heikin Color**           | Current Heikin Ashi candle color (`green` = bullish)                        |
| **Base available**         | Free quote balance available to spend                                       |
| **Quote in Wallet**        | Current asset holdings (in base currency)                                   |
| **Bullish WRI / Bearish WRI** | Wick Ratio Index readings for bullish or bearish setups                  |
| **Current Volume**         | Current candle volume                                                       |
| **Average Volume**         | Average volume over lookback period                                         |
| **WRI Rank**               | Relative Wick Ratio Index over price range                                  |
| **Dca in Range%**          | Count of buys that are within the defined DCA zone (e.g., 1 of 3 max DCA)   |
| **DCA Drop (%)**           | Real-time price drop from last buy                                          |
| **Aggressive DCA Range**   | Additional DCA trigger range under aggressive mode                          |
| **Buy Cooloff**            | Status of buy cooldown (prevents repeated buys in the same candle)          |
| **Last Buy Price**         | The price at which the last buy was executed                                |
| **Days Trading**           | Number of days since the first order in this trading session                |
| **Total Volume**           | Total USDT volume involved in trades for this session                       |
| **Realized P&L**           | Net profit from completed trades                                            |
| **Unrealized P&L**         | Floating P&L on current bag (not yet sold)                                  |
| **Target Exit**            | Calculated price to meet `GAIN` % above break-even                          |
| **Trailing Active**        | Shows if trailing stop is currently active                                  |
| **Trailing Stop**          | Current trailing stop price (if any)                                        |
| **% Dynamic Trailing**     | Trailing distance                                                           |
| **Mode**                   | Strategy state: BUY or SELL                                                 |
| **Elastic Trailing**       | If enabled, trailing adapts to the volatility of the market                     |
| **Trend Level**            | Market strength weak / moderate / strong                                    |
| **Partial SELL Active**    | Shows if a partial sell is currently active or being monitored              |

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

## 🔎 8. Real Trade Example – Sniper Execution

This chart shows Wick_Magic in action on the `USDT-BNB` pair using 5-minute candles at Binance Exchange:

<img width="1264" height="540" alt="Wick Magic USDT-BNB" src="https://github.com/user-attachments/assets/2878610a-6f22-41b1-be90-a67151e04ba0" />

### 🎯 Example Breakdown

- ✅ **Green arrows**: Buy triggered by Pullback, BreakOut or DCA.
- 🟠 **Orange arrow**: Sell triggered by Partial sell or Elastic trailing after profit is achieved.

> This demonstrates Wick_Magic’s ability to cut through Pump / Dumps and sideways action and enter only on clear signals — no random noise, no overtrading.

---

## 🧠 What You Learn From This Example

- Only one trade per signal candle (no duplicate entries)
- HA + RSI = precise sniper entries
- Trailing adapts to momentum — exit is dynamic, not fixed
- After a **partial sell**, strategy was ready to re-stack if signals reappeared

---

## 9. Real Advanced Trade Example – USDT-DOGE with Wick_Magic

This example shows Wick_Magic operating on the `USDT-DOGE` pair using 3-minute candles and the following settings:


> **Settings used:**
> - `TRADING_LIMIT`: 50  
> - `DCA_PERCENT_DROP`: 0.1  
> - `PARTIAL_PROFIT_MULTIPLIER`: 0.6  
> - `USE_HA_ENTRY`: true  
> - `USE_BREAKOUT_ENTRY`: true  
> - `FORCE_DCA_ALWAYS_ON`: true  
> - `ALLOW_STACKING_BREAKOUTS`: true  
> - `USE_ELASTIC_TRAILING`: true  
> - `DCA_AGGRESSIVE_RANGE`: 3.5

---

### 📊 Scenario Overview

![Wick Magic DOGE Example](https://github.com/user-attachments/assets/54976c1a-7cb7-4776-a3b3-46964ef878d4)

- ✅ **Green arrows**: Entry triggered via Heikin Ashi flip + RSI + WRI confirmation  
- 🟠 **Orange arrows**: Trailing exits or partial sells when price hits target with trend weakness  
- 📈 The strategy correctly avoided bad entries during volatile spikes, waiting for calmer zones  
- 📉 Partial sells were triggered when older entries had lower unit cost, ensuring **profit-based exit logic**  
- 🔁 After partial sells, re-entries were evaluated based on trend and entry filters

---

### 🧠 What You Learn from This Example

- Wick_Magic can operate in volatile pairs like DOGE with grace  
- DCA spacing respects RSI, WRI, and price movement  
- Partial sells only happen when there's a lower-priced buy to protect profitability  
- Stacking logic works seamlessly after safe partial exits

> A great demonstration of Wick_Magic’s ability to handle aggressive moves and still maintain control, logic, and risk management.

---

## 10. Real Advanced Trade Example – USDT-BNB Trailing Sell

A powerful display of Wick\_Magic precision with **elastic trailing** and smart ROE-based exits on the `USDT-BNB` pair, no partial sell algo enabled.

![Wick Magic BNB Trailing Sell Example](https://github.com/user-attachments/assets/32dd1eb7-1f01-428c-a231-acf19569434f)

---

### 📊 Scenario Overview

* ✅ **Green arrows**: Entry points triggered by Heikin Ashi color shift + RSI confirmation
* 🟠 **Orange arrows**: Trailing exits after ROE thresholds were met and trend weakened
* 🧠 Smart logic avoided overtrading — only one clean trade executed during high-confidence zone
* 🔁 Elastic trailing adjusted dynamically via ATR, allowing more price room before locking profits
* 🟥 Red HA close above ROE confirmed the ideal exit point

---

### 🧠 What You Learn From This Example

* Elastic trailing helps secure gains without premature exits
* HA + RSI + trend confluence enables sniper entries with low noise
* After a strong move, the strategy protected profits without risking re-entry too early
* Confidence-based exits avoid scalping or emotional trades — logic leads

---

## 11. Real Advanced Trade Example – USDT-ETH Enforcing Always DCA if conditions met

A powerful display of Wick\_Magic with always DCA, effective Partial Sell & **elastic trailing** smart ROE-based exits on the `USDT-ETH` pair

<img width="1279" height="603" alt="Wick Magic USDT-ETH" src="https://github.com/user-attachments/assets/29c728f7-92c6-4e52-8882-dca51a619fc1" />

---

### 📊 Scenario Overview

* ✅ **Green arrows**: Entry points triggered by Heikin Ashi color shift + Algo confirmation
* 🟠 **Orange arrows**: Partial Sell targets met, recovering base for next DCA on real downtrends

---

### 🧠 What You Learn From This Example

* Elastic trailing helps secure gains without premature exits
* HA + RSI + trend confluence enables sniper entries with low noise
* After a strong move, the strategy protected profits without risking re-entry too early
* Confidence-based exits avoid scalping or emotional trades — logic leads

---

## 🔄 Wick\_Magic v2.9.0 – Internal Update Preview

> ⚙️ *Precision Upgrades. Smarter Logic. Greater Control.*

Wick\_Magic v2.9.0 introduces advanced refinements to sniper entries, risk-managed exits, and adaptive capital scaling. This internal preview highlights the **most important enhancements** shaping the next-gen execution layer — designed for precision traders.

---

### 🆕 What's Coming in 2.9.1

#### 🌫️ Cloud Re-Entry Zones

Re-entries are now smarter than ever. After a partial exit or cooldown, the strategy detects **high-confidence continuation zones** using dynamic market context, and engages only if trend conditions are met.

#### 🔁 Stack-Aware Rebuy Logic

The engine tracks trade stack activity and reopens positions only when **valid recovery conditions** are present. No more random rebuys after partial sells — entries are logic-justified and clean.

#### 🧊 Visual DCA Freeze Zones

New **freeze logic** protects against over-scaling by enforcing wait zones after partial exits. These zones are fully displayed on your chart, helping you understand **why and when DCA is paused**.

#### 📈 Adaptive Trailing Lock

Trailing profit logic now adjusts in real-time to market weakness. When signs of fading strength appear, the system **tightens its stops automatically** — protecting gains before reversals.

#### 🧠 Profit-Based Partial Exit Engine

Partial sells have been fully overhauled. The strategy now identifies **risk-heavy subsets of your stack** and reduces them based on group profitability — not fixed rules — keeping your break-even intact.

#### ⚡ Faster Entry Recognition

Entry filters have been enhanced for **faster trend confirmation** and better momentum timing. Great for scalping or fast-moving pairs where seconds matter.

#### 💰 Risk-Aware Scaling

DCA logic now adapts based on your **total capital exposure**, active trend health, and volatility — reducing over-buying in choppy zones and scaling more during clean drops.

#### 🧠 Signal Clean-Up Engine

Low-quality signals are now filtered out using historical context. You get **fewer, higher-quality trades** with improved noise rejection — especially in sideways markets.

#### 🛠️ Self-Healing Trailing

If a trailing stop is ever missed due to system conditions or market quirks, Wick\_Magic can now **repair its own trailing setup** and re-engage without human input.

#### 🧭 Expanded Market Awareness

Over **40 live metrics** are now visible in the sidebar, from capital usage and drop distance to re-entry readiness and trailing confidence — giving you full tactical visibility.

---

📌 *These updates are in production and will roll out in the next official release.*


## 🛍️ Get the Strategy

> 🛒 **[Purchase the strategy soon**  
> 🛠️ _To run this strategy, you need a valid Gunbot license._  
> 🔑 **Grab Gunbot at [gunbot.com](https://gunbot.com) or [gunbot.com/es](https://gunbot.com/es)**
