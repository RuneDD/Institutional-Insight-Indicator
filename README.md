# Institutional Insight Indicator

[![TradingView: Pine Script v6](https://img.shields.io/badge/TradingView-Pine%20Script%20v6-2962FF.svg)](script.pine)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

An open-source TradingView indicator that brings trend, volume, momentum, market
structure, and supply and demand zones together in one chart overlay, with a
score that shows how strongly they agree.

> For information and education only. This is not financial advice, and a high
> score does not mean that a trade will be profitable. See the
> [disclaimer](#disclaimer).

![The indicator on a 1-hour S&P 500 chart in TradingView, with trend lines, supply and demand zones, and the dashboard](docs/chart.webp)

## Contents

- [Installation](#installation)
- [Reading the chart](#reading-the-chart)
- [How the score works](#how-the-score-works)
- [Alerts](#alerts)
- [Settings](#settings)
- [Limitations](#limitations)

## Installation

1. Open a chart on [TradingView](https://www.tradingview.com/chart/) and open the
   **Pine Editor**.
2. Replace the contents of the editor with those of [`script.pine`](script.pine).
3. Save the script and select **Add to chart**.

To update, repeat these steps with the latest version of the file. Alerts keep using
the version they were created with, so create them again after an update.

## Reading the chart

| On the chart | Meaning |
| --- | --- |
| Blue, orange, and red lines | 20, 50, and 200-bar exponential moving averages (EMAs) |
| Red boxes | Supply zones, around recent swing highs |
| Green boxes | Demand zones, around recent swing lows |
| Darker boxes | Zones that price has returned to |
| Bright green or purple candles | Large candles that close near their high or low |
| Faint green or red candles | Uptrend or downtrend |
| Blue background | Volume above the threshold |
| Horizontal green or red line | Break of structure: a close beyond the last swing high (green) or low (red), in the direction of the trend. The line runs from that swing to the bar that broke it. |

The dashboard in the top-right corner shows:

| Row | Value |
| --- | --- |
| Trend | `UP`, `DOWN`, or `FLAT` |
| Score | The higher of the buy and sell scores |
| Volume | `LOW`, `NORMAL`, `HIGH`, or `SPIKE`, relative to the average |
| Structure | `UP` for higher highs and lows, `DOWN` for lower highs and lows, otherwise `MIXED` |
| Zones | Number of active supply (`Sell`) and demand (`Buy`) zones |
| Volatility | 14-bar average true range (ATR) as a percentage of the price |

The trend is up when the three EMAs are stacked upwards and price closes above
the fastest one. It is down in the opposite case, and flat otherwise.

## How the score works

Each bar gets a buy score and a sell score. The sell score mirrors the buy score.

| Component | Points |
| --- | ---: |
| Trend in the same direction (10 if only the swing structure agrees) | 20 |
| Close inside a demand zone (buy) or supply zone (sell), depending on the strength of that zone | up to 20 |
| Break of structure | 20 |
| Volume above the threshold (8 if only above 1.2 times the average) | 15 |
| Liquidity sweep: price passes the last swing level but closes back inside | 15 |
| Large candle closing near its high (buy) or low (sell) | 10 |
| RSI leaves oversold (buy) or overbought (sell) territory (5 if momentum only points the same way) | 10 |

The total is multiplied by 0.7 if the candle body is smaller than the candle size
threshold, and is shown as 100% at most.

A **buy signal** needs a buy score at or above the confidence threshold (65 by
default) *and* an uptrend. A **sell signal** needs the same for the sell score and
a downtrend. The percentage is a weighted count of agreeing conditions, not a probability.

## Alerts

Select **Create alert** in TradingView, choose this indicator, and pick a condition:

- Buy or sell signal
- Break of structure, up or down
- Liquidity sweep, buy or sell setup
- **Any alert() function call**, for buy and sell signals with the score, trend,
  and relative volume in the message, sent when the bar closes

For the first three, choose **Once per bar close**. A condition can still change
while a bar is forming.

## Settings

| Setting | Default | Range |
| --- | ---: | ---: |
| Volume sensitivity | 1.8 | 0.5–5 |
| Volume lookback | 20 bars | 10–100 |
| Candle size threshold | 0.7 × ATR | 0.3–2 |
| Short, medium, and long-term trend | 20 / 50 / 200 bars | 2–100 / 5–250 / 20–500 |
| Swing sensitivity | 5 bars | 2–20 |
| Maximum number of zones | 8 per side | 2–20 |
| Zone strength level | 2 touches | 1–5 |
| Zone age limit | 500 bars | 100–2000 |
| Momentum (RSI) period | 14 bars | 2–100 |
| Overbought / oversold level | 70 / 30 | 50–95 / 5–50 |
| Signal confidence threshold | 65% | 40–95 |
| Show Fibonacci levels (38.2%, 50%, 61.8%) | Off | |
| Show detailed scores on chart | Off | |
| Show supply and demand zones | On | |

The volume threshold is `average volume × (1 + ATR as a fraction of price ×
sensitivity)`. If the ATR is 2% of the price, the default setting marks any volume
more than 3.6% above average.

## Limitations

- The indicator only sees price and volume. "Institutional" refers to candle and
  volume patterns that are often associated with large orders. The script cannot
  tell who is trading.
- Swing highs and lows are confirmed only after the swing sensitivity has passed (5
  bars by default). Zones are drawn back to the swing, but were not visible then.
- Only the most recent zones are kept. Once the maximum number on a side is reached,
  each new zone replaces the oldest one.
- Results depend on the volume data that TradingView provides for the symbol.
- This repository contains no backtest and makes no claims about performance.

## Contributing

Bug reports and improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).
Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Disclaimer

This indicator is provided free of charge, as is, and without warranty of any
kind. It is not financial, investment, or trading advice, and not a recommendation
to buy or sell anything. Trading involves risk, and you can lose money. You are
solely responsible for your own decisions.

To the maximum extent permitted by applicable law, the author and contributors are
not liable for any loss or damage arising from its use. Sections 7 and 8 of the
[license](LICENSE) set out the full terms; this summary does not replace them.

This project is not affiliated with or endorsed by TradingView.

## License

Copyright 2023 RuneDD. Licensed under the [Apache License 2.0](LICENSE).
