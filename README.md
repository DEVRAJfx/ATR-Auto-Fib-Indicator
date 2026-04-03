# Omni-Fib Market Structure Automator
**Developer:** INDRTH

A high-performance TradingView (Pine Script v6) indicator designed for intraday and swing traders of Metals (Gold/Silver) and the Indian Stock Market (Nifty/Sensex). This tool eliminates manual drawing by identifying high-probability Fibonacci anchors using a combination of volatility and market structure.

## 🚀 The 100% Solution Logic
Unlike standard Fibonacci indicators that plot on every swing, this script uses a triple-filter system:
1. **ATR Outlier Detection:** Filters for "Impulsive" candles that move significantly more than the 5-day average.
2. **Market Structure Break (BOS):** Only anchors a Fib if the price breaks a 10-bar high or low.
3. **Volume Confirmation:** Ensures the move is backed by institutional activity (1.5x average volume).

## 🛠️ Key Features
- **Auto-Golden Pocket:** Automatically shades the 0.5 - 0.618 retracement zone.
- **Historical Persistence:** Keeps the last 10 significant Fib zones on your chart for visual backtesting.
- **Dynamic Labeling:** Real-time price badges for every level (0, 0.382, 0.5, 0.618, 1, 1.618).
- **Fully Customizable:** Adjust ATR sensitivity, Volume thresholds, and extension lengths.

## 📈 Suggested Settings
- **Gold (XAUUSD):** ATR Multiplier: 2.5 | Volume Multiplier: 1.5
- **Nifty 50 / Stocks:** ATR Multiplier: 1.5 | Volume Multiplier: 1.2

## 📝 How to Use
1. Copy the `.pinescript` code.
2. Open TradingView > Pine Editor.
3. Paste and click **Add to Chart**.
4. Use the shaded **Golden Pocket** for entry confluence during retracements.
