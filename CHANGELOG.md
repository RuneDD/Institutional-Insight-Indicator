# Changelog

## 2.1 (December 2026)

These fixes change which zones are shown, and can change scores and signals.

- Fixed new zones not appearing once the maximum number was reached. The oldest zone
  now makes room for the newest.
- Fixed the score using the strength of the oldest zone. It now uses the zone that
  contains the closing price, or the strongest one if zones overlap.
- Break-of-structure lines are now horizontal, at the level that was broken.
- Improved the contrast of the dashboard.
- Rewrote the documentation, including how the score is calculated and the known
  limitations.
- Corrected the license notice in the script and README to Apache 2.0, matching the
  `LICENSE` file.

## 2.0 (December 2026)

- Added confluence scores for buying and selling, with a confidence threshold.
- Added a dashboard, market structure, liquidity sweeps, RSI momentum, and optional
  Fibonacci levels.
- Supply and demand zones scale with volatility, are updated in place, and expire.
- Limited all numeric settings to sensible ranges.

## Earlier versions

- January 2025: added supply and demand boxes and simplified the script.
- August 2023: first version.
