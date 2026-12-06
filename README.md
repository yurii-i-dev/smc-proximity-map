# SMC Structure — Non-Repainting (Pine Script v6)

A TradingView indicator that maps Smart Money Concepts market structure **without repainting**: everything is decided on closed bars, so what you see in history is exactly what you would have seen live.

![XAUUSD 15m](screenshot.png)

## Features

| Element | Rule |
|---|---|
| **BOS / CHoCH** | Candle **closes** beyond the last confirmed swing high/low. CHoCH = break against the previous structure, BOS = break with it. |
| **Liquidity sweeps** (✕ BSL / ✕ SSL) | Wick takes the swing level, candle closes back inside. Marked once per level. |
| **Order blocks** | Body of the last opposite-colour candle before the break. Removed when price **closes** through it. |
| **Fair value gaps** | Three-candle imbalance, minimum size in ATR. Removed when price **closes** beyond the far edge (wicks do not count). |
| **Alerts** | 10 alert conditions: BOS, CHoCH, sweeps, new OB, new FVG. All fire once, on bar close. |

## Why non-repainting matters

Many SMC indicators draw structure on the live bar or with look-ahead, then quietly move or delete it. Backtests on them look great and fail live. Here:

- swings use `ta.pivothigh/low`, confirmed `swingLen` bars late by design;
- every signal is gated by `barstate.isconfirmed`;
- no `request.security` with look-ahead.

## Settings

| Input | Default | Meaning |
|---|---|---|
| Swing length | 5 | Bars on each side of a swing |
| Max active OBs / FVGs per side | 3 / 3 | Keeps the chart readable |
| OB search window | 50 | How far back to look for the OB candle |
| Min FVG size | 0.3 × ATR(14) | Filters noise gaps |

## Install

TradingView → Pine Editor → New → Indicator → paste `smc_structure_nr.pine` → Save → Add to chart.

## License

Mozilla Public License 2.0.

---

Need a custom indicator, strategy, alerts or a backtest? Contact me via my Upwork or Freelancehunt profile.
