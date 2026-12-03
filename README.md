# Institutional Insight Indicator [Enhanced] v2.0

An open-source Pine Script v6 overlay that combines trend structure, relative volume, momentum, supply and demand zones, and price-action confluence into one chart-based indicator.

The indicator is intended to help identify areas of interest and confirm market context. It does not predict price and should not be used as financial advice.

## Features

- **Trend context:** 20, 50, and 200-period EMAs identify bullish, bearish, and neutral conditions.
- **Volume and volatility:** Relative volume and ATR-based candle-size filters highlight potentially significant participation.
- **Supply and demand zones:** Pivot-derived zones use ATR-proportional height, persist as single chart objects, and age out automatically.
- **Market structure:** Identifies higher highs/lows, lower highs/lows, break of structure, and change-of-character conditions.
- **Momentum:** Uses RSI level and momentum checks as part of the confluence score.
- **Confluence scoring:** Combines trend, volume, zones, liquidity sweeps, institutional candles, structure, and RSI into separate buy and sell scores.
- **Optional Fibonacci levels:** 38.2%, 50%, and 61.8% levels based on the latest completed swing range. They are off by default to keep the price scale clear.
- **Compact display:** A six-row dashboard summarizes trend, score, volume, structure, active zones, and volatility. Zone boxes are updated in place rather than duplicated on every bar.
- **Alerts:** Includes buy, sell, break-of-structure, and liquidity-sweep alert conditions.

## Default settings

| Setting | Default |
| --- | ---: |
| Volume sensitivity | 1.8 |
| Volume lookback | 20 bars |
| Candle-size threshold | 0.7 ATR |
| Trend EMAs | 20 / 50 / 200 bars |
| Swing sensitivity | 5 bars |
| Maximum zones | 8 per side |
| Zone age limit | 500 bars |
| RSI period | 14 bars |
| Signal-confidence threshold | 65% |
| Fibonacci levels | Off |

## Installation

1. Open a TradingView chart and select **Pine Editor**.
2. Copy the contents of [`script.pine`](script.pine) into a new script.
3. Save the script and select **Add to chart**.
4. Adjust the inputs to suit the instrument and timeframe you trade.

To create runtime alerts, select **Create alert** in TradingView and choose the relevant condition from this indicator. For the detailed buy/sell messages emitted by the script, choose **Any alert() function call**.

## Usage notes

- Start with the defaults. The numeric inputs have bounded ranges so values remain sensible when adjusted.
- Supply zones are red and demand zones are green. Their height is based on current ATR when the pivot is confirmed.
- A higher confluence score is not a guarantee of a profitable trade. Confirm signals with your own analysis, risk controls, and market context.
- Turn on Fibonacci levels or detailed chart scores only when needed; both can add visual density to a chart.

## Repository

Source code and issue tracking: [github.com/RuneDD/Institutional-Insight-Indicator](https://github.com/RuneDD/Institutional-Insight-Indicator)

## License

This project is licensed under the [Mozilla Public License 2.0](LICENSE).
