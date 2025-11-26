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

🧰 **Smart Capital Management / Usage Threshold (%) / Hard Reduction (%)**  
Enhanced capital management with  
- **Enable Hard Stop **  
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

### What’s New in RC 2.9.4

⚡ **Breakout RSI Level & Buffer**  
Fine-tune your breakout entries with the new **RSI Breakout Level** and **Breakout Buffer** options. Control exactly when breakout buys trigger, filtering out noise and chasing only the strongest momentum moves.

🛡️ **Self-Healing Bag State**  
Never get stuck after a restart or migration—Wick_Magic now auto-recovers internal bag state and DCA info for seamless hands-off trading.

🔄 **Dynamic Trailing Reset**  
Trailing stops are now even smarter: if price dumps fast, the trailing base is reset to keep your protection close to price action, locking in more profits during wild swings.

---

### What’s New in RC 2.9.6

📈 **Base ROC (Annualized) — Apples-to-apples performance**  
A new sidebar metric that displays your **annualized return on capital employed**, computed as **CAGR** from realized P&L and the actual capital put to work.  

**Why it matters:** fair comparison across pairs and setups, independent of position size.  

**How it works (brief):**  
`CAGR = ((1 + Net P&L / Normalized Capital)^(365 / Days) - 1) × 100`  

*Notes:* formatted with 2–4 decimals; values can be volatile on short samples (<30 days).

**All these features are available and configurable from the GUI as of this release.**

---

### What’s New in RC 2.9.7

- **Use Bollinger Breakout** — optional OR trigger using the previous candle’s Upper Bollinger Band scaled by your **Breakout Buffer (%)**.
- **BB Breakout: Close Confirm** — when enabled, the previous candle must **close ≥ UpperBB_prev × (1 + Breakout Buffer %)**; when disabled, an intrabar touch is enough.
- **Breakout Cooldown (candles)** — minimum number of candles to wait after any breakout buy before allowing another breakout.

---

### What’s New in RC 2.9.8

- **SuperTrend-based trend guard** — new long-TF trend Algo filter using SuperTrend Period and SuperTrend Multiplier, plus Trend Debug Logs.

- **Configurator Engine (v4)** — on first run, it auto-injects missing overrides in case they're missing, and stamps and cross-checks your config validity.

- **Revamped the code for entries** - Now they're faster than ever.

---

### What’s New in RC 2.9.9 — Patch E

- **Capital usage guard for breakout** — breakout pathways now respect the same capital cap logic used for DCA.

- **Manual pair selection** — a Pair name field allows operation when the exchange cannot provide pair lists.

- **Quick trailing for fast markets** — a tighter fallback trail engages when normal trailing loses the move.

---

### What’s New in RC 2.9.9 — Patch F

- **Refined breakout re-entry** — time-based cooldown derived from PERIOD, same-candle guard, near break-even guard, and a minimum-range requirement to avoid tight-range chops.

- **Capital control mirrored on breakout re-entry** — checks match DCA capital check before placing an order.

- **Re-entry honors global guards** — consistently respects Buy Enabled and Fear & Greed Index conditions.

- **Configurator Engine v4 rollout** — broader default coverage with silent no-op when already up to date.

---

### What’s New in RC 2.9.9 – Patch N

- FGI Mimix Profile (scales TL, does not block entry on Bear market)
- FGI-aware exits
- Inverse Mode: Accumulate ShizCoin

---

### What’s New in RC 2.9.9 – Patch O

- Same Quote Ratio for Sells
- Capital tracking engine overhaul
- Love This ShizCoin allowed above Unit Cost
- Cleaner position metrics everywhere

---

## 🔹 2. Installation Guide

1. Set your preferred settings via GUI.
2. Run in Simulator or live mode.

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

### Essential Parameters — It will only shown if the exchange can´t return directly the pairs

| Setting    | Description                                                      | Default  |
|-----------|------------------------------------------------------------------|---------:|
| Pair name | Manual pair entry for exchanges that don’t expose pair lists     | USDT-BTC |

---

| Setting                     | Description                                                | Default |
|-----------------------------|------------------------------------------------------------|--------:|
| Total Capital               | Total capital used to calculate exposure and DCA scaling   |   1000  |
| Trade Size Per Entry        | Amount used per individual trade                           |     20  |
| Candle Period (min)         | Candle period in minutes                                   |      5  |
| Candle Period (long)        | Long candle period for trend guard                         |    240  |
| Candle History Length       | Candle history length                                      |    400  |
| Min Position Value to Sell  | Min position value allowed to sell                         |      5  |
| Ignore Trades Before        | Ignore trades before this timestamp                        |    "0"  |
| Keep Quote of coin/token    | Retain part of quote balance (e.g., for holding a token)   |      0  |
| Buy Enabled                 | Allow placing buy orders                                   |   true  |
| Sell Enabled                | Allow placing sell orders                                  |   true  |

---

### 🧠 Entry Configuration

| Setting                                | Purpose                                                         | Default |
|-----------------------------------------|-----------------------------------------------------------------|--------:|
| Enable Heikin Ashi Entries              | Enable Heikin Ashi-based entries                                |   true  |
| Enable Aggressive Entry                 | Enable aggressive entries (early on green HA + RSI)             |  false  |
| Enable Ultra Aggressive Entry           | Enable ultra aggressive (softer RSI oversold + green HA)        |  false  |
| Use Heikin Ashi Entry 2 Greens          | Use Heikin Ashi Entry with two green candles                    |  false  |
| Enable BreakOut Entry                   | Breakout buys on new highs                                      |   true  |
| Allow Breakout Without Trend            | Allow breakout even with no strong trend                        |  false  |
| Allow Stacking BreakOuts After Partial  | Allow stacking breakouts after partial sells                    |  false  |
| Allow Pullback Entry (Technical)        | Allow pullback technical entries                                |   true  |
| Allow Pullback Without Trend            | Allow pullback without strong trend                             |  false  |
| Entry RSI Level                         | Entry RSI threshold                                             |     30  |
| BreakOut Entry RSI Level                | RSI needed for breakout confirmation                            |     70  |
| Ultra Aggressive Entry RSI Level        | Ultra-aggressive entry RSI threshold                            |     31  |
| Ultra BreakOut Entry RSI Level          | Breakout/extended entry RSI threshold                           |     71  |


---

### 📊 Volume & Trend Filters

| Setting                      | Purpose                                                                  | Default |
|------------------------------|--------------------------------------------------------------------------|--------:|
| Low Volume Threshold         | Min relative volume                                                       |    0.2  |
| High Volume Threshold        | Max relative volume                                                       |      2  |
| Volume Lookback Period       | Candles used to average volume                                            |     50  |
| Wick Ratio Index Threshold   | Wick Ratio Index (volatility entry filter)                                |    0.2  |
| Bollinger Bands STD          | BB standard deviation for WRI                                             |   1.25  |
| SMA Period                   | SMA period for BB/WRI calculations                                        |     50  |
| Breakout Lookback Bars       | Lookback bars for breakout highs                                          |     75  |
| Breakout RSI Level           | Allows to configure the BreakOut Entry Value of RSI                       |     80  |
| Breakout buffer              | Allows to configure the BreakOut buffer entry Value                       |    0.5  |
| Enable Trend Guard Shield    | Enable trend Algo (Can take time to enter)                                |  false  |
| **Use Bollinger Breakout**   | Optional OR-trigger using HIGH Bollinger Band + BreakOut Buffer. Rest of confirmations must be true |   true  |
| **BB Breakout: Close Confirm** | If ON, requires the **previous close** above the BB threshold; OFF allows intrabar touch |  false  |
| **Breakout Cooldown**        | Candles to wait after a breakout buy before another breakout can trigger  |     15  |
| Trend Engine                 | Trend calculator (e.g., `supertrend`)                                     | supertrend |
| SuperTrend Period            | ATR period used by the SuperTrend engine                                  |     10  |
| SuperTrend Multiplier        | ATR multiplier used by the SuperTrend engine                               |      3  |
| Trend Debug Logs             | Extra debug output for the trend engine                                   |  false  |
| Breakout Min Range (%)       | Requires at least this high–low range before allowing a breakout re-entry |    0.0  |


### Fear & Greed Index

| Setting                  | Description                                                            | Default |
|--------------------------|------------------------------------------------------------------------|--------:|
| Enable Fear & Greed Index| Use the famous Fear & Greed indicator as a global shield and enable tighter sell behavior when high | false |
| FGI Minimum Buy          | Block new **entries** when FGI is below this level                     | 40     |
| FGI Tight Sell           | Use tighter trailing/exits when FGI is at or above this level          | 80     |
| FGI Cache (minutes)      | Cache the last FGI value to reduce lookups                             | 1359   |
| FGI Strict Mode          | If enabled, block **all** buys (including DCA) when FGI < minimum      | false  |
| FGI Mimix Profile        | Uses the Fear & Greed Index to dynamically scale Trade amounts         | false  |

---

### 📈 Profit & Trailing Controls

| Setting                         | Description                                         | Default |
|----------------------------------|-----------------------------------------------------|--------:|
| Minimum Profit (%) to Sell       | Minimum profit (%) to allow a sell                  |   0.7   |
| Target ROE (%)                   | Target ROE (%) to enable trailing or sell           |   1.5   |
| Aggressive Exit                  | Require one red HA candle to exit                   |  false  |
| Enable Partial Sell              | Enable partial sell before full exit                |   true  |
| Use Legacy Fast Partial Sell     | Use legacy fast partial sell mode                   |   true  |
| Same Quote Ratio for Sells       | Partiall sells keep the same ratio used for entry   |  false  |
| Static Trailing %                | Static fallback trailing %                          |   0.5   |
| Min Dynamic Trail (%)            | Minimum dynamic trail %                             |   0.3   |
| Max Dynamic Trail (%)            | Maximum dynamic trail %                             |     2   |
| Minimal Trailing (%)             | Minimal trailing % for high-volatility market       |   0.1   |
| Enable Elastic Trailing          | Use volatility to flex trailing stop distance       |   true  |

---

### 🛡️ Risk & Protections

| Setting                        | Description                                     | Default |
|---------------------------------|-------------------------------------------------|--------:|
| Enable Hard-Stop Capital Guard  | Enable hard-stop capital management             |  false  |
| Usage Threshold (%)             | Capital % usage to trigger hard-stop            |     90  |
| Hard Reduction (%)              | % of bag to sell when hard-stop triggers        |     20  |

---

### ⚙️ Technical Behavior

| Setting                     | Description                                  | Default |
|-----------------------------|----------------------------------------------|--------:|
| Enable Console Logging      | Enable console logs                          |   true  |
| Heal a Bag from Another Strat| Heal a bag from another strategy             |  false  |
| Heal Timeout (Hours)        | Hours before auto-healing the bag            |     24  |
| Love this ShizCoin          | Disables full-sell logic and allows continuous trading |    false  | 
| Enable Limit Orders         | Limit orders with smart placement in the Orderbook |    false  |

---

## 🔹 4. Visuals & Chart Annotations

- **Trailing Stop**: `🤣 trailing the f*ck out of it`  
- **Partial-Sell zones**: `⚙️ partial SELL` & `⚙️ Next Partial Sell`  
- **DCA Freeze**: `⛔ DCA Freeze` after partial sells  
- **Smart-Capital Alert**: `💸 Waiting for Heavy Reduction` when Hard-Stop is active  
- **Buy Notifications**: Ultra, Aggressive, HA-flip, Double-Green, Breakout, Pullback, Re-entries

---

## 🔹 5. Visuals & Notifications

The Overview panel shows live stats and context so you can quickly evaluate the market state, your position, and what the strategy is doing.

| Label                         | Description                                                                 |
|-------------------------------|-----------------------------------------------------------------------------|
| **Pair**                      | The current trading pair (e.g., USDT - BTC)                                 |
| **Wick Magic R.C.2.9.9**      | Strategy version currently running                                          |
| **Mode**                      | Strategy state: BUY or SELL                                                 |
| **Heikin Color**              | Current Heikin Ashi candle color (`green` = bullish)                        |
| **HA Entry Active**           | Indicates if Heikin Ashi entries are enabled                                |
| **Breakout Entry Active**     | Shows if breakout logic is allowed                                          |
| **Pullback Entry**            | Pullback entry flag and mode (Trend / No Trend / Off)                       |
| **Trend Guard**               | Trend shield status (ON/OFF)                                                |
| **Trend Status**              | Decision from trend guard: **ALLOW BUY** or **BLOCK BUY**                   |
| **Trend Mode**                | Trend engine in use (e.g., `supertrend`)                                    |
| **Trend Level**               | Market strength: weak / moderate / strong                                   |
| **ST Dir (long)**             | SuperTrend direction on the long window: **Up** or **Down**                 |
| **ST Line (long)**            | SuperTrend line value on the long window                                    |
| **SMA200 (long)**             | SMA200 value on the long window                                             |
| **Fear & Greed**              | Market sentiment with value, band, and trend arrow                          |
| **FGI Buy Guard**             | Whether new **entries** are allowed under the configured FGI threshold      |
| **FGI Entry Guard**           | Whether **re-entries** are allowed while a bag exists under FGI rules       |
| **FGI DCA Guard**             | Whether **DCA** is allowed under FGI rules                                  |
| **WRI Threshold**             | Sensitivity threshold for Wick Ratio Index (used in volatility logic)       |
| **Bullish WRI / Bearish WRI** | Wick Ratio Index readings for bullish or bearish setups                     |
| **Current Volume**            | Current candle volume                                                       |
| **Average Volume**            | Average volume over lookback period                                         |
| **WRI Rank**                  | Relative Wick Ratio Index over price range                                  |
| **TotalCapital**              | Total capital set in strategy (used to calculate usage %)                   |
| **Used Capital**              | Sum of all active buy orders in USDT                                        |
| **Capital Used (%)**          | Capital usage as a percentage of Total Capital                              |
| **Base available**            | Free quote balance available to spend                                       |
| **Quote in Wallet**           | Current asset holdings (in base currency)                                   |
| **Last Buy Price**            | The price at which the last buy was executed                                |
| **Drop Since Last Buy**       | Price drop percentage from the last buy                                     |
| **DCA Drop (%)**              | Real-time price drop from last buy                                          |
| **Dca in Range%**             | Count of buys within the defined DCA zone (e.g., 1 of 3 max DCA)            |
| **DCA Ready**                 | If true, DCA is allowed right now based on DCA algo                         |
| **Aggressive DCA Range**      | Additional DCA trigger range under aggressive mode                          |
| **Buy Cooloff**               | Status of buy cooldown (prevents repeated buys in the same candle)          |
| **Bag value**                 | Value of your current holdings (if any)                                     |
| **Unit cost**                 | Your average entry price (break-even)                                       |
| **ROE**                       | Current return on equity (% gain/loss over break-even)                      |
| **Target Exit**               | Calculated price to meet `GAIN` % above break-even                          |
| **Trailing Active**           | Shows if trailing stop is currently active                                  |
| **Trailing Stop**             | Current trailing stop price (if any)                                        |
| **% Dynamic Trailing**        | Trailing distance                                                           |
| **Elastic Trailing**          | If enabled, trailing adapts to market volatility                            |
| **Realized P&L**              | Net profit from completed trades                                            |
| **Unrealized P&L**            | Floating P&L on current bag (not yet sold)                                  |
| **Total Volume**              | Total USDT volume involved in trades for this session                       |
| **Days Trading**              | Number of days since the first order in this trading session                |
| **Partial SELL Active**       | Shows if a partial sell is currently active or being monitored              |
| **ROC (annualized)**          | Annualized return on capital employed (CAGR-style, realized P&L only)       |
| **Smart Capital**             | Smart Capital status and context                                            |

It also logs each major decision (entry, sell, DCA) in the console and sends GUI notifications.

---

### 🧠 FGI Mimix Logic (Summary)

- Does **not** block buys.  
- Automatically scales your position size.  
- Works with:  
  - Breakouts  
  - HA entries  
  - Pullbacks  
  - DCA  
  - Partial sells (when Same Quote Ratio is ON)  

Combines perfectly with **Same Quote Ratio for Sells** for continuous proportional exposure.

### 🟦 FGI Mimix Scaling Table

When **Use FGI Mimix Profile** is enabled, Wick Magic adjusts your  
**trades amounts dynamically** based on the Fear & Greed Index:

| FGI Band         | Description        | TL Multiplier | Behaviour |
|------------------|--------------------|--------------:|-----------|
| 0–24             | Extreme Fear       | **×1.60**     | Aggressive accumulation; largest position size |
| 25–44            | Fear               | **×1.20**     | Slightly increased accumulation |
| 45–55            | Neutral            | **×1.00**     | Normal trading limit |
| 56–74            | Greed              | **×0.80**     | Reduced position size to limit exposure |
| 75–100           | Extreme Greed      | **×0.50**     | Minimal position size; safest mode |

This mode **does not block buys**.  
It only **scales how much you invest per entry**.

The purpose:

- Buy **bigger** when the market is fearful  
- Buy **smaller** when the market is euphoric  
- Keep exposure aligned with sentiment cycles  
- Improve long-term cost basis during bear phases  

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
- Set `CAPITAL` to reflect your absolute exposure limit to avoid over-scaling
- Best used on trending assets with a clean volatility structure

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

The engine tracks trade stack activity and reopens positions only when **valid recovery conditions** are present. No random rebuys after partial sells — entries are logic-justified and clean.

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

📌 *These updates are in production.*


## 🛍️ Get the Strategy

> 🛒 [Purchase the strategy](https://www.gunbot.com/devcommunity/wickmagic)  
> 🛠 *To run this strategy, you need a valid Gunbot Defi license.*  
> Upgrade to Defi from Standard License – $190 → 🛒 [Purchase here](https://checkout.gunbot.com/crazymop/promoStandardToDefi)  
> Upgrade to Defi from Pro License – $100 → 🛒 [Purchase here](https://checkout.gunbot.com/crazymop/promoProToDefi)  
> 🔑 Grab Gunbot Defi at [gunbot.com](https://checkout.gunbot.com/crazymop/ultimate)

