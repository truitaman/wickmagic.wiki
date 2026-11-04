# 📘 Wick\_Magic – Sniper Trading Strategy  
**Laser-focused entries. Dynamic exits. Logic, not luck.**
_Trade like a sniper. No noise, just clean logic._

**Current version: v2.9.v33** · This page covers the **Classic TA branch** (`Enable Orderflow Mode` = false). The OrderFlow branch has its own documentation.
---
## 🔹 1. Introduction
**Wick\_Magic** is a powerful, precision-driven trading strategy custom-built for Gunbot. It avoids noisy indicators and unreliable signals by focusing on real market structure and volatility logic.
Wick\_Magic combines:
- 🎯 **Smart entries** based on candle color, RSI, ADX, breakouts, volume, own trend algo and more
- 💰 **Partial exit logic** for safer recovery from drawdowns, smart algo with configurable minimal profit to exit
- 🔁 **Dynamic DCA** with risk filters and smart capital usage
- 📉 **Volatility-based trailing stops** using own algo  
- 📊 **Visual chart annotations and maniac level logging for debug**  
It's ideal for traders who want fewer but higher-conviction trades, smoother DCA scaling, and safe, logic-driven exits.
## What's New Since v2.9.5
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
Enhanced capital management with:
- **Enable Hard Stop**
- **Usage Threshold (%)**
- **Hard Reduction (%)**
🟦 **Enable Console Logging**
Switch on detailed console logs for advanced troubleshooting.
🟨 **Heal a bag from another strategy / Heal Time out - Set value in Hours**
Experimental: Use **Heal a bag from another strategy** and **Heal Time out - Set value in Hours** to recover stuck bags from external sources.
---
### What's new in RC 2.9.3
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
### What's New in RC 2.9.4
⚡ **Breakout RSI Level & Buffer**
Fine-tune your breakout entries with the new **RSI Breakout Level** and **Breakout Buffer** options. Control exactly when breakout buys trigger, filtering out noise and chasing only the strongest momentum moves.
🛡️ **Self-Healing Bag State**
Never get stuck after a restart or migration—Wick\_Magic now auto-recovers internal bag state and DCA info for seamless hands-off trading.
🔄 **Dynamic Trailing Reset**
Trailing stops are now even smarter: if price dumps fast, the trailing base is reset to keep your protection close to price action, locking in more profits during wild swings.
---
### What's New in RC 2.9.6
📈 **Base ROC (Annualized) — Apples-to-apples performance**
A new sidebar metric that displays your **annualized return on capital employed**, computed as **CAGR** from realized P&L and the actual capital put to work.
**Why it matters:** fair comparison across pairs and setups, independent of position size.
**How it works (brief):**
`CAGR = ((1 + Net P&L / Normalized Capital)^(365 / Days) - 1) × 100`
*Notes:* formatted with 2–4 decimals; values can be volatile on short samples (<30 days).
All these features are available and configurable from the GUI as of this release.
---
### What's New in RC 2.9.7
- **Use Bollinger Breakout** — optional OR trigger using the previous candle's Upper Bollinger Band scaled by your **Breakout Buffer (%)**.
- **BB Breakout: Close Confirm** — when enabled, the previous candle must **close ≥ UpperBB_prev × (1 + Breakout Buffer %)**; when disabled, an intrabar touch is enough.
- **Breakout Cooldown (candles)** — minimum number of candles to wait after any breakout buy before allowing another breakout.
---
### What's New in RC 2.9.8
- **SuperTrend-based trend guard** — new long-TF trend Algo filter using SuperTrend Period and SuperTrend Multiplier, plus Trend Debug Logs.
- **Configurator Engine (v4)** — on first run, it auto-injects missing overrides in case they're missing, and stamps and cross-checks your config validity.
- **Revamped the code for entries** - Now they're faster than ever.
---
### What's New in RC 2.9.9 — Patch E
- **Capital usage guard for breakout** — breakout pathways now respect the same capital cap logic used for DCA.
- **Manual pair selection** — a Pair name field allows operation when the exchange cannot provide pair lists.
- **Quick trailing for fast markets** — a tighter fallback trail engages when normal trailing loses the move.
---
### What's New in RC 2.9.9 — Patch F
- **Refined breakout re-entry** — time-based cooldown derived from PERIOD, same-candle guard, near break-even guard, and a minimum-range requirement to avoid tight-range chops.
- **Capital control mirrored on breakout re-entry** — checks match DCA capital check before placing an order.
- **Re-entry honors global guards** — consistently respects Buy Enabled and Fear & Greed Index conditions.
- **Configurator Engine v4 rollout** — broader default coverage with silent no-op when already up to date.
---
### What's New in RC 2.9.9 – Patch N
- FGI Mimix Profile (scales TL, does not block entry on Bear market)
- FGI-aware exits
- Inverse Mode: Accumulate ShizCoin
---
### What's New in RC 2.9.9 – Patch O
- Same Quote Ratio for Sells
- Capital tracking engine overhaul
- Love This ShizCoin allowed above Unit Cost
- Cleaner position metrics everywhere
---
### What's New in 2.9.v4 – Stable
🎯 **Strategy Presets — One click, fully configured**
The biggest usability upgrade yet. Choose a trading personality and go. Six pre-tuned profiles covering every style from 1m scalping to 1h position building. All 96+ parameters are set for you. Just pick a preset, set your Capital and Trading Limit, and start trading.
Available presets: `default`, `wick_scalp`, `fast_momentum`, `trend_sniper`, `swing_hunter`, `position_flow`. There is also `customized` for full manual control, plus the OrderFlow presets `orderflow_scalp` and `orderflow_institutional` (OrderFlow branch).
See the [Strategy Presets](#-strategy-presets) section below for full details.
🧹 **Full parameter audit**
Dead code removed, defaults aligned across all strategy variables. Deprecated keys are auto-cleaned on startup.
📦 **New GUI sections**
- **Preset Configuration** — preset selector with Capital, Trading Limit and Min Volume to Sell grouped together
- **Limit Orders** — OL Spread, Orderbook Depth, Time To Live exposed in their own section
- **New configurable params** — Buy Cooldown, Pullback Down/Up Price, RSI Pullback Exit Level, Detailed Trailing, CMC Debug, Dump Log
⚙️ **Configurator Engine v18**
Ensuring preset changes propagate immediately without engine overwrites.
---
### What's New in v2.9v8
💰 **Compound Profits for Classic/TA Mode** 

The auto-compounding feature that was previously exclusive to the OrderFlow branch is now available for classic TA trading. After each completed full sell, the realized PnL is added to a running offset that adjusts your Trade Size — bigger entries after wins, smaller after losses. A 25% safety floor prevents runaway drawdown. All eight TA entry types (HA, Pullback Technical, Pullback No-Trend, Breakout, Aggressive, Ultra Aggressive, Rebuy Pullback, Rebuy Breakout) use the adjusted size. See the [Compound Profits](#-compound-profits) section below for full details.
---
### What's New since v2.9v8 (up to v2.9.v33) – Latest
🔪 **Kill Position — hard stop loss for the full bag**
A last-line-of-defence exit, independent of trailing, partials and DCA. Choose **USD** (close when the unrealized loss reaches a dollar amount) or **PERCENT** (close when price falls a % below your unit cost). Off by default. See [Kill Position](#-kill-position) below.

💰 **Compound Profits grows with your capital**
The compounded profit is no longer added in full to every order. Your Trade Size now grows in proportion to the profit made versus your **Total Capital**, the same on entries and DCA. Existing offsets keep working with the new rule. See [Compound Profits](#-5-compound-profits).

🎛️ **`customized` preset**
Full manual control: the configurator only fills missing settings and fixes value types, it never overwrites what you set.

🧭 **Fear & Greed in one tab**
Alternative.me, CoinMarketCap and FGI Mimix now live together in a single **Fear & Greed** tab. Cache and debug settings are handled automatically and no longer shown.

⚙️ **New defaults**
Trade Size 30, Target ROE 1.2%, DCA Zone Threshold 0.1%, DCA Freeze Threshold 0.2% and Minimal Trailing 0.2%. Presets still apply their own values, as before.
---
## 🔹 2. Installation Guide
1. Set your preferred settings via GUI or use a **Strategy Preset** (recommended for new users).
2. Run in Simulator or live mode.
> ⚠️ **Important**: This is a **spot-only** strategy. For futures use **Wick Magic Futures** or **Wick Magic Hedge**.
---
### 🎯 Strategy Presets
The fastest way to get started. Select a preset from the GUI and all 96+ parameters are configured for your trading style. You only need to set three things: your **Capital**, your **Trading Limit** and the **Min Volume to Sell** for your exchange.
#### Quick Start with Presets
1. Open the Gunbot GUI and navigate to your pair settings
2. In the **Preset Configuration** section, select a preset from the dropdown
3. Set your **Capital**, **Trading Limit** and **Min Volume to Sell**
4. Restart Gunbot once (engine-level params like PERIOD need a restart to take effect)
5. Done. You are trading.
> **Note:** Capital, Trading Limit, Min Volume to Sell, Keep Quote, Ignore Trades Before, CMC API Key and Compound Profits are never overwritten by a preset. They are always yours to control.
#### Available Presets
| Preset | Period | Style | Entry Modes | Trend Shield | Smart Capital | Limit Orders | GAIN |
|--------|--------|-------|-------------|:------------:|:-------------:|:------------:|-----:|
| **default** | 5m | Balanced all-round | HA, Breakout, Pullback, Aggressive | Off | Off | Off | 1% |
| **wick_scalp** | 1m | Ultra-fast scalping | HA, Breakout, Pullback, Aggressive, Ultra Aggressive | Off | Off | Off | 1.5% |
| **fast_momentum** | 5m | Momentum entries | HA, Breakout, Pullback, Aggressive, Ultra Aggressive | Off | Off | Off | 1.5% |
| **trend_sniper** | 15m | Confirmed trend-following | HA Two Greens, Pullback | On | Off | Off | 2% |
| **swing_hunter** | 15m | Swing trades + capital protection | HA Two Greens, Pullback | On | On (90%) | Off | 2.5% |
| **position_flow** | 1h | Set-and-forget position building | HA Two Greens, Pullback | On | On (85%) | On | 5% |
| **customized** | yours | Full manual control | yours | yours | yours | yours | yours |

> `orderflow_scalp` and `orderflow_institutional` switch the pair to the OrderFlow branch. They are documented in the OrderFlow wiki.
#### Preset Details
**default** — The balanced starting point. Works on 5m candles with moderate DCA (4 max trades per price zone, 0.5% drop), standard trailing and no trend filter. Ideal if you are not sure which style fits you.
**wick_scalp** — Ultra-fast 1m scalping for liquid pairs. Tight trailing (0.05% tight), aggressive and ultra-aggressive entries enabled, minimal freeze. Requires high-volume pairs with tight spreads (BTC, ETH, SOL). Capital set to 2000 by default to support rapid cycling.
**fast_momentum** — 5m momentum with teeth. Similar to default but with ultra-aggressive entries enabled, slightly tighter volume filters and higher profit targets. The workhorse preset.
**trend_sniper** — 15m trend-following with strict confirmations. Requires 2 green HA candles, SuperTrend filter active (10/3), breakout entries disabled. Waits for high-probability setups. Higher volume lookback (100 candles) for better filtering.
**swing_hunter** — 15m swing trades with capital protection. Same entry style as Trend Sniper but with Smart Capital enabled (90% threshold), same-ratio partial sells, wider DCA zones (1% drop, 0.75% threshold, 3 aggressive range) and deeper freeze (1%). SuperTrend uses period 14 for smoother signals.
**customized** — No profile at all. The configurator only fills settings that are missing and normalizes value types. It never overwrites anything you change. Use it once you have tuned a pair by hand and want to keep it exactly that way.

**position_flow** — 1h position building with limit orders. The most conservative preset. Only 1 DCA trade allowed per price zone, 1% drop trigger, 1.5% freeze, 5% GAIN target. Smart Capital active at 85% threshold. Limit orders enabled (OL Spread 0.5%, TTL 120s) for better fills. SuperTrend 20/4 for long-term trend filtering. Period Long set to 1440m (daily).
#### Switching Presets
You can switch between presets at any time. When you change the **Strategy Preset** selector in the GUI:
1. On the next strategy tick, the configurator detects the change
2. All preset values are applied to the pair overrides
3. Your Capital, Trading Limit, Min Volume to Sell and other protected keys are preserved
4. Restart Gunbot for engine-level changes (PERIOD, PERIOD_LONG, CANDLES_LENGTH) to take effect
After selecting a preset, you can freely adjust any parameter. The configurator will not overwrite your changes unless you switch to a different preset.
#### FGI Mimix Scaling in Presets
All presets come with FGI Mimix enabled by default. Each preset adjusts the multipliers to match its risk profile:
| Sentiment Zone | default | wick_scalp | fast_momentum | trend_sniper | swing_hunter | position_flow |
|----------------|:-------:|:----------:|:-------------:|:------------:|:------------:|:-------------:|
| Extreme Fear (0-24) | ×1.6 | ×1.6 | ×1.6 | ×1.4 | ×1.2 | ×1.1 |
| Fear (25-44) | ×1.2 | ×1.2 | ×1.2 | ×1.1 | ×1.0 | ×1.0 |
| Neutral (45-54) | ×1.0 | ×1.0 | ×1.0 | ×0.9 | ×0.6 | ×0.5 |
| Greed (55-74) | ×0.8 | ×0.8 | ×0.8 | ×0.7 | ×0.7 | ×0.7 |
| Extreme Greed (75-100) | ×0.5 | ×0.7 | ×0.5 | ×0.4 | ×0.4 | ×0.4 |
Conservative presets (Position Flow, Swing Hunter) reduce position sizes more aggressively during neutral and greedy markets to protect capital.
If you prefer CoinMarketCap FGI instead of Alternative.me, enable `USE_FGI_CMC` and provide your `CMC_API_KEY`. Both sources support Mimix scaling.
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
## 🔹 4. Strategy Settings
> 💡 **Tip:** If you are using a preset, all these parameters are pre-configured. You only need to review this section if you want to understand what each setting does or customize after selecting a preset.
### 📦 Preset Configuration
| Setting | Description | Default |
|---------|-------------|--------:|
| Strategy Preset | Choose a pre-tuned profile for your trading style | default |
| Total Capital | Total capital used to calculate exposure and DCA scaling (preserved across preset changes) | 1000 |
| Trade Size Per Entry | Amount used per individual trade (preserved across preset changes) | 30 |
| Min Position Value to Sell | Minimum amount the exchange allows to execute a sell (preserved across preset changes) | 5 |
| Compound Profits (Classic/TA) | Grows or shrinks the Trade Size in proportion to realized profit vs Total Capital, on entries and DCA. 25% safety floor. Preserved across preset changes. | false |
### Essential Parameters — It will only shown if the exchange can't return directly the pairs
| Setting    | Description                                                      | Default  |
|-----------|------------------------------------------------------------------|---------:|
| Pair name | Manual pair entry for exchanges that don't expose pair lists     | USDT-BTC |
---
### ⚙️ Essential Strategy Settings
| Setting | Description | Default |
|---------|-------------|--------:|
| Candle Period (min) | Candle period in minutes | 5 |
| Candle Period (long) | Long candle period for trend guard | 240 |
| Candle History Length | Number of candles to fetch | 400 |
| Ignore Trades Before | Ignore trades before this timestamp | "0" |
| Keep Quote of coin/token | Retain part of quote balance (e.g., for holding a token) | 0 |
| Buy Enabled | Allow placing buy orders | true |
| Sell Enabled | Allow placing sell orders | true |
| Stop trading shiZcoin | Block buying until set to false | false |
---
### 🧠 Entry Configuration
| Setting | Description | Default |
|---------|-------------|--------:|
| Enable Aggressive Entry | Early entry on green HA candle and early exit | false |
| Enable Ultra Aggressive Entry | High risk entries after some metrics validation | false |
| Use Heikin Ashi Entry | Trigger buys on HA changes, faster confirmation | true |
| Use Heikin Ashi Entry 2 Greens | Trigger buys on 2 greens if conditions meet | false |
| Enable Breakout Entry / Re-Entry | Allow buys on breakout of recent highs | true |
| Allow Breakout Without Trend | Enables breakouts even if trend is weak | false |
| Stacking Breakout After Partial | Permit additional breakout buys after partial-sell (aggressive) | false |
| Allow Pullback Technical / Re-Entry | Permit pullback entries, conditions must apply | true |
| Allow Pullback Without Trend | Permit pullback entries when no strong trend | false |
| Buy Cooldown (candles) | Minimum candles to wait between buy orders | 2 |
---
### 📊 TA & Trend Settings
| Setting | Description | Default |
|---------|-------------|--------:|
| RSI Length | Number of candles to compute RSI | 14 |
| RSI Buy Level | Minimum RSI to consider a long entry | 30 |
| RSI Sell Level | RSI level for exit confirmation | 70 |
| Ultra RSI Buy Level | RSI threshold for ultra-aggressive entries | 35 |
| Ultra RSI Sell Level | RSI threshold for ultra-aggressive breakouts | 75 |
| Low Volume Threshold | Min relative volume (vs avg) for entries | 0.2 |
| High Volume Threshold | Max relative volume to avoid overbought spikes | 2 |
| Volume Lookback Period | Candles used to average volume | 50 |
| Wick Ratio Index Threshold | Minimum WRI to confirm bullish pressure | 0.2 |
| Bollinger Bands STD | Standard deviation for custom Bollinger Bands | 1.25 |
| SMA Period | Period for SMA in BB and WRI calculations | 50 |
| Breakout Lookback Bars | Candles to consider for breakout high | 75 |
| Breakout RSI Level | RSI value needed for breakout confirmation | 80 |
| Breakout Buffer | Offset % added to previous high or upper BB | 0.5 |
| Use Bollinger Breakout | OR-trigger using previous candle Upper BB with buffer | true |
| BB Breakout: Close Confirm | Require close above BB threshold (off = intrabar touch) | true |
| Breakout Cooldown | Candles to wait after a breakout buy | 20 |
| Breakout Time Basis | Which timeframe for breakout: regular or long | regular |
| Enable Trend Shield Algo | Block buys/DCA when trend signals bears | false |
| Trend Engine | Trend calculator (supertrend) | supertrend |
| SuperTrend Period | ATR period used by SuperTrend | 10 |
| SuperTrend Multiplier | ATR multiplier used by SuperTrend | 3 |
| Trend Debug Logs | Extra debug output for the trend engine | false |
| Pullback Down Price (%) | Min % drop from recent high for pullback zone | 0.5 |
| Pullback Up Price (%) | Min % bounce from recent low for pullback reversal | 0.5 |
| RSI Pullback Exit Level | RSI level to confirm pullback entry | 31 |

> The **Protections** tab (ATR Strength Classifier, ROC Momentum Filter, Chop Guard) only filters **OrderFlow** entries. It has no effect on the Classic TA branch.
---
### 📉 Bag Management (DCA) Settings
| Setting | Description | Default |
|---------|-------------|--------:|
| Force DCA Mode | Soften DCA rules; DCA on any drop | false |
| DCA Trigger Drop (%) | Percent drop from last buy to trigger DCA | 1 |
| DCA Zone Threshold (%) | Percent drop between buys within same zone | 0.1 |
| Max DCA Trades per Zone | Max buys allowed in a single price zone | 2 |
| Aggressive DCA Range | Extra drop needed to scale DCA size on steep falls | 3 |
| DCA Freeze Threshold (%) | Freeze DCA until % down from last partial/DCA | 0.2 |
---
### 📈 Profit Taking Settings
| Setting | Description | Default |
|---------|-------------|--------:|
| Minimum Profit (%) | Min gain required to allow any sell | 0.7 |
| Target ROE (%) | ROE needed before taking profit | 1.2 |
| Require 1 Red HA Candle to Exit | Quick-sell when HA signals and all is aligned | false |
| Enable Partial Sell | Allow reducing position size before full exit | true |
| Use Legacy Fast Partial Sell | Use legacy fast partial sell mode | true |
| Same Quote Ratio for Sells | Partial sells keep the same ratio used on entries | false |
---
### 🔄 Trailing Settings
| Setting | Description | Default |
|---------|-------------|--------:|
| Trailing (%) | Own trailing algo to capture best achievable profit | 0.5 |
| Min Dynamic Trail (%) | Minimum trailing % | 0.3 |
| Max Dynamic Trail (%) | Maximum trailing % | 2 |
| Minimal Trailing Possible (%) | Tighter trailing for high-speed volatility | 0.2 |
| Enable Elastic Trailing | Recalculate trailing stop by volatility and volume | true |
| Detailed Trailing Logs | Print detailed trailing recalculation info for debugging | false |
---
### 🧭 Fear & Greed

Alternative.me, CoinMarketCap and FGI Mimix are now grouped in one **Fear & Greed** tab. The cache and CMC debug settings are handled automatically and are no longer shown in the editor.

#### Alternative.me
| Setting | Description | Default |
|---------|-------------|--------:|
| Enable Fear & Greed Index | Use FGI as a global shield and enable tight mode on sells | false |
| FGI Minimum Buy | Block entries when FGI is below this level | 40 |
| FGI Tight Sell | Use tighter trailing when FGI is at or above this level | 80 |
| FGI Strict Mode | Block all buys (including DCA) when FGI < minimum | false |
---
#### CoinMarketCap
| Setting | Description | Default |
|---------|-------------|--------:|
| Enable CMC Fear & Greed | Activate CMC FGI module (requires API key) | false |
| Use CoinMarketCap Scale Trading Limit | Scale TRADING\_LIMIT dynamically instead of blocking | false |
| CoinMarketCap API Key | Your API key from CoinMarketCap Developer Portal | (empty) |
| CMC Minimum Buy | Block entries when CMC FGI < this value (if Mimix is off) | 40 |
| CMC Strict Mode | Stricter blocking for DCA/Re-entry in fear (if Mimix is off) | false |
---
#### 🧠 FGI Mimix Scaling Profile
When **Use FGI Mimix Profile** is enabled, Wick Magic adjusts your trade amounts dynamically based on market sentiment:
| Setting | Description | Default |
|---------|-------------|--------:|
| Use FGI Mimix Profile | Scale TRADING\_LIMIT by sentiment instead of blocking buys | false |
| Multiplier: Extreme Fear (0-24) | Capital multiplier during extreme fear | 1.25 |
| Multiplier: Fear (25-44) | Capital multiplier during fear | 1.1 |
| Multiplier: Neutral (45-54) | Capital multiplier during neutral sentiment | 1.0 |
| Multiplier: Greed (55-74) | Capital multiplier during greed | 0.8 |
| Multiplier: Extreme Greed (75-100) | Capital multiplier during extreme greed | 0.6 |
This mode **does not block buys**. It only scales how much you invest per entry. Buy bigger when the market is fearful, buy smaller when the market is euphoric.

> The defaults above are the editor values. Every preset applies its own multipliers (see [FGI Mimix Scaling in Presets](#fgi-mimix-scaling-in-presets)).
---
### 🛡️ Smart Capital Management
| Setting | Description | Default |
|---------|-------------|--------:|
| Enable Hard Stop | Sell portion of position once threshold reached | false |
| Usage Threshold (%) | Percent of capital used to trigger reduction | 90 |
| Hard Reduction (%) | Portion of position to sell when triggered | 20 |

> ⚠️ Smart Capital **sells at a loss on purpose**: once the bag uses the threshold of your Total Capital, it sells part of it to free capital. If you prefer to hold the bag and wait for recovery, keep it off.
---
### 🔪 Kill Position
A hard stop loss for the full bag. It works on its own, independent of trailing, partial sells and DCA. Off by default: it is an extra safety net, not a replacement for the normal exit logic.

| Setting | Description | Default |
|---------|-------------|--------:|
| Enable Kill Position | Close the full bag when the loss limit below is reached | false |
| Stop Loss Mode | `USD`: by unrealized loss in dollars. `PERCENT`: by % below your unit cost | USD |
| Kill Position Loss ($) | Close the bag once the unrealized loss reaches this amount (USD mode) | 50 |
| Kill Position Loss (%) | Close the bag once price is this % below your unit cost (PERCENT mode) | 5 |

> Kill Position **closes at a loss by design**. Set the limit wide enough that normal volatility and DCA can still do their job.
---
### 💰 Compound Profits
| Setting | Description | Default |
|---------|-------------|--------:|
| Compound Profits (Classic/TA) | Auto-adjust Trade Size by cumulative realized PnL after each cycle. 25% safety floor. | false |
> **Note:** The offset value (`WM_COMPOUND_OFFSET`) is managed automatically by the strategy and persisted in your config overrides. You should not edit it manually unless you want to reset it to 0.
---
### 📋 Limit Orders
| Setting | Description | Default |
|---------|-------------|--------:|
| Enable Limit Orders | Place limit orders with smart orderbook placement | false |
| OL Max Price Drift (%) | Max price move before cancelling and re-placing | 0.2 |
| OL Orderbook Depth | Number of orderbook levels to consider | 10 |
| OL Time To Live (seconds) | Seconds before a limit order is cancelled and re-evaluated | 15 |
---
### ⚙️ Experimental & Logging
| Setting | Description | Default |
|---------|-------------|--------:|
| Enable Console Logging | Show detailed strategy logs in console | true |
| Dump Log to File | Write logs to gunbot\_logs/uri\_v2\_9.txt for offline analysis | false |
| Heal a Bag | Heal a stuck bag from another strategy | false |
| Heal Time out (Hours) | Hours before auto-healing the bag | 24 |
| Accumulate ShizCoin (Inverse) | Take profit with Quote instead of Base | false |
| Love this ShizCoin | Disable full-sell logic for long-term holding | false |
---
## 🔹 5. Compound Profits
Compound Profits automatically adjusts your Trade Size based on cumulative realized profit or loss across completed trading cycles. This feature works independently in the classic TA branch — if you also use the OrderFlow branch, each branch has its own compound offset and toggle.
### How It Works
Every time a full sell closes a position, the bot calculates the cycle's PnL (total sell revenue minus total buy cost) and adds it to a running offset. **Since v2.9.v33 the Trade Size grows in proportion to that offset versus your Total Capital**, instead of adding the full offset to every order:
- **After a winning cycle:** your next entries are slightly larger, because the offset is positive
- **After a losing cycle:** your next entries are slightly smaller, because the offset is negative
- **Safety floor:** your Trade Size can never drop below 25% of the base value, no matter how negative the offset becomes
The offset is saved to your config file and survives restarts. It applies the same way to **all classic TA entry types** (Heikin Ashi, Pullback Technical, Pullback No-Trend, Breakout Extended, Aggressive, Ultra Aggressive, Rebuy Pullback, Rebuy Breakout) **and to DCA buys**. Partial sell logic is not affected.

> **Why proportional?** Before v2.9.v33 the whole offset was added to every buy of the cycle, DCA included. A bag with several DCAs multiplied the compounded profit by the number of buys. Now the growth follows your real return on capital.
### Cycle PnL Calculation
When a full sell fires, the bot reconstructs the cycle's buy cost and sell revenue from `gb.data.orders` as the authoritative source. This means even if the bot was restarted mid-cycle, or if compound was enabled after buys were already placed, the calculation is based on real order data — not stale accumulators.
Two safety guards protect against edge cases:
- **Quantity guard:** if the sell quantity exceeds the total buy quantity for this cycle (carryover from a prior cycle), the excess revenue is excluded
- **PnL cap:** cycle PnL is capped at ±15% of the cost basis to prevent runaway offset from order-array truncation or dust mismatches
### Mid-Cycle Seeding
If you enable Compound Profits while a bag is already open (buys already placed), the bot automatically seeds the cycle cost and revenue trackers from your order history on the next tick. This prevents the first full sell from being calculated with missing data.
### Orphan Cleanup
If a bag disappears without a proper full sell (manual sell on exchange, dust cleanup, rounding), the cycle trackers are automatically reset on the next tick. This prevents stale data from contaminating the next cycle.
### Practical Example
> Your Total Capital is 1000 USDC and your Trade Size is 50 USDC. You enable Compound Profits and start trading.
>
> **Cycle 1:** Full sell at a profit, cycle PnL = +20. Offset becomes +20, that is +2% of your Total Capital. Next entries **and DCAs** use **51.00 USDC** (50 × 1.02).
>
> **Cycle 2:** Another winning cycle, PnL = +30. Offset becomes +50, +5% of capital. Next buys use **52.50 USDC**.
>
> **Cycle 3:** Market dumps, full sell at a loss, PnL = -40. Offset drops to +10, +1% of capital. Next buys use **50.50 USDC**.
>
> Over time, winning pairs compound their gains while losing pairs naturally scale down their exposure.
The offset rounds to 2 decimals for stablecoin pairs (USDT, USDC, BUSD, DAI, EUR, USD) and 8 decimals for BTC/ETH base pairs.
### What You See in the Sidebar
When Compound Profits is enabled, the `💰 Compound` tile appears in the sidebar showing: `+50.00 → 52.50` (offset → effective Trade Size), colored green when the offset is positive and red when negative. The tooltip shows the full breakdown: base Trade Size, offset, effective size, and 25% safety floor.
### Interaction with FGI Mimix
When both Compound Profits and FGI Mimix are enabled, the compound offset is applied **first** to get an adjusted Trade Size, and then FGI Mimix scales that adjusted value by the sentiment multiplier. This means compounding and sentiment scaling work together — your gains compound on top of the sentiment-adjusted size.
### Tips
- **Start conservative.** Use a moderate Trade Size and let the offset grow organically. Don't start with an aggressive Trade Size expecting compound to amplify it — losses compound too.
- **Best on stable pairs.** BTC and ETH with good liquidity produce consistent small wins that compound nicely over weeks and months.
- **Monitor the sidebar.** If the offset goes deeply negative (red), it means the pair is losing money consistently. Consider reviewing your settings or disabling compound on that pair and resetting the offset to 0.
- **Resetting the offset.** If you change your Trade Size significantly or want a fresh start, set `WM_COMPOUND_OFFSET` to `0` in your pair overrides. The next cycle will start fresh.
- **Set Total Capital.** The growth is measured against your Total Capital, so keep it at your real exposure limit for the pair.
- **Separate from OrderFlow compound.** If you switch between TA and OF mode on the same pair, each branch uses its own offset key (`WM_COMPOUND_OFFSET` vs `OF_COMPOUND_OFFSET`). They don't interfere with each other.
---
## 🔹 6. Visuals & Chart Annotations
- **Trailing Stop**: `🤣 trailing the f*ck out of it`  
- **Partial-Sell zones**: `⚙️ partial SELL` & `⚙️ Next Partial Sell`  
- **DCA Freeze**: `⛔ DCA Freeze` after partial sells  
- **Smart-Capital Alert**: `💸 Waiting for Heavy Reduction` when Hard-Stop is active  
- **Buy Notifications**: Ultra, Aggressive, HA-flip, Double-Green, Breakout, Pullback, Re-entries
---
## 🔹 7. Visuals & Notifications
The Overview panel shows live stats and context so you can quickly evaluate the market state, your position, and what the strategy is doing.
| Label                         | Description                                                                 |
|-------------------------------|-----------------------------------------------------------------------------|
| **Pair**                      | The current trading pair (e.g., USDT - BTC)                                 |
| **🎯 Wick Magic 2.9.v33**     | Strategy version currently running                                          |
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
| **💰 Compound**               | Cumulative PnL offset → effective Trade Size. Green when positive, red when negative. Only visible when Compound Profits (Classic/TA) is enabled. |
| **Realized P&L**              | Net profit from completed trades                                            |
| **Unrealized P&L**            | Floating P&L on current bag (not yet sold)                                  |
| **Total Volume**              | Total USDT volume involved in trades for this session                       |
| **Days Trading**              | Number of days since the first order in this trading session                |
| **Partial SELL Active**       | Shows if a partial sell is currently active or being monitored              |
| **ROC (annualized)**          | Annualized return on capital employed (CAGR-style, realized P&L only)       |
| **Smart Capital**             | Smart Capital status and context                                            |
It also logs each major decision (entry, sell, DCA) in the console and sends GUI notifications.
---
## 🔹 8. Example Behaviors
- **Enters** after HA turns green + RSI > 31 + volume confirms  
- **DCA** only if price drops hard and RSI or WRI validate  
- **Stacks** after partial sell if price action aligns (e.g., pullback + trend)
- **Sells** at profit if a red HA candle closes post-ROE  
- **Partial sells** trigger during drawdowns to reduce risk  
- **Trailing** adapts to volatility and locks profits when trends slow
---
## 🔹 9. Tips & Best Practices
- **New users**: start with a preset. `default` or `fast_momentum` are great first choices.
- **Scalpers on liquid pairs**: use `wick_scalp` on BTC, ETH or SOL with tight spreads.
- **Patient traders**: `trend_sniper` or `swing_hunter` trade less but with higher conviction.
- **Set-and-forget**: `position_flow` with limit orders and 1h candles, check once a day.
- **Compound Profits**: enable on pairs you trust for consistent long-term gains. Start conservative and let it grow. Reset the offset if you change Trade Size significantly.
- Trailing, DCA freeze zones, and partial sells are fully visualized
- After a partial sell, **the strategy re-evaluates the market for stacking re-entries**, allowing a controlled return into a trade at better prices
- Set `CAPITAL` to reflect your absolute exposure limit to avoid over-scaling
- Best used on trending assets with a clean volatility structure
---
## 🔎 10. Real Trade Example – Sniper Execution
This chart shows Wick\_Magic in action on the `USDT-BNB` pair using 5-minute candles at Binance Exchange:
<img width="1264" height="540" alt="Wick Magic USDT-BNB" src="https://github.com/user-attachments/assets/2878610a-6f22-41b1-be90-a67151e04ba0" />
### 🎯 Example Breakdown
- ✅ **Green arrows**: Buy triggered by Pullback, BreakOut or DCA.
- 🟠 **Orange arrow**: Sell triggered by Partial sell or Elastic trailing after profit is achieved.
> This demonstrates Wick\_Magic's ability to cut through Pump / Dumps and sideways action and enter only on clear signals — no random noise, no overtrading.
---
🧠 What You Learn From This Example
- Only one trade per signal candle (no duplicate entries)
- HA + RSI = precise sniper entries
- Trailing adapts to momentum — exit is dynamic, not fixed
- After a **partial sell**, strategy was ready to re-stack if signals reappeared
---
## 11. Real Advanced Trade Example – USDT-DOGE with Wick\_Magic
This example shows Wick\_Magic operating on the `USDT-DOGE` pair using 3-minute candles and the following settings:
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
 🧠 What You Learn from This Example
- Wick\_Magic can operate in volatile pairs like DOGE with grace  
- DCA spacing respects RSI, WRI, and price movement  
- Partial sells only happen when there's a lower-priced buy to protect profitability  
- Stacking logic works seamlessly after safe partial exits
> A great demonstration of Wick\_Magic's ability to handle aggressive moves and still maintain control, logic, and risk management.
---
## 12. Real Advanced Trade Example – USDT-BNB Trailing Sell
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
 🧠 What You Learn From This Example
* Elastic trailing helps secure gains without premature exits
* HA + RSI + trend confluence enables sniper entries with low noise
* After a strong move, the strategy protected profits without risking re-entry too early
* Confidence-based exits avoid scalping or emotional trades — logic leads
---
## 13. Real Advanced Trade Example – USDT-ETH Enforcing Always DCA if conditions met
A powerful display of Wick\_Magic with always DCA, effective Partial Sell & **elastic trailing** smart ROE-based exits on the `USDT-ETH` pair
<img width="1279" height="603" alt="Wick Magic USDT-ETH" src="https://github.com/user-attachments/assets/29c728f7-92c6-4e52-8882-dca51a619fc1" />
---
### 📊 Scenario Overview
* ✅ **Green arrows**: Entry points triggered by Heikin Ashi color shift + Algo confirmation
* 🟠 **Orange arrows**: Partial Sell targets met, recovering base for next DCA on real downtrends
---
 🧠 What You Learn From This Example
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
