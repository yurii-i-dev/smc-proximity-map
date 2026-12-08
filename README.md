# SMC Proximity Map — ICT Zones & Liquidity (Non-Repainting)

A TradingView indicator (Pine Script v6) that maps ICT / Smart Money Concepts zones and liquidity, shows only what matters near the current price, and never repaints a confirmed level.

![XAUUSD 4h](screenshot%20%281%29.png)

## Why another SMC indicator

Most SMC tools draw every order block and gap they have ever found, so the chart turns into a wall of boxes. SMC Proximity Map keeps every valid zone in memory but **shows it based on distance to price**:

- **Order blocks** stay visible until price closes through them.
- **Fair value gaps and liquidity levels** appear as price approaches them (within N × ATR) and hide again when price moves away.
- **The zone nearest to price on each side is bright**, the rest are dimmed, so you see at a glance which zone price is working with.

A zone is deleted only when it is invalidated (a candle closes beyond it) or when liquidity is taken.

## What it draws

| Element | Rule |
|---|---|
| BOS / CHoCH | Close beyond the last confirmed swing high/low. CHoCH = break against the current structure (dashed), BOS = continuation (solid) |
| Order block | ICT definition: the last opposite-colour candle at the origin of the impulse that broke structure. For a CHoCH the search starts at the reversal extreme. Optional displacement filter (the impulse must leave an FVG). Zone = candle body by default (full candle optional). Height capped at 1.5 × ATR: if the body is taller, the half of the body at the extreme side is used (mean threshold) |
| OB+FVG | An FVG that mostly overlaps an OB is merged into it and labelled `OB+FVG` |
| Fair value gap | Three-candle gap of at least 0.5 × ATR. Invalidated by a close beyond its far edge, not by a wick |
| Liquidity | BSL above swing highs, SSL below swing lows. Equal highs/lows (within 0.1 × ATR) become a single EQH/EQL level. Removed once price trades through |
| Sweep ✕ | Wick through a swing level with a close back inside. Fades after 20 bars |

## Display modes

- **Clean** (default): proximity filter, price tags on liquidity levels, last structure break only.
- **Full**: every valid object, including internal (minor-swing) liquidity.

## Repainting: what is and is not guaranteed

- Every object is created on a **confirmed (closed) bar**. Its price boundaries never change afterwards.
- Swing highs/lows are confirmed `swingLen` bars after they form (5 by default). Liquidity lines and structure breaks therefore start at a past bar, but they appear only once confirmed and are not moved later. This is a delay, not repainting.
- Clean mode only **shows or hides** already-confirmed objects depending on the distance to the current price, and dims or brightens them. It never moves or redraws them.
- Alerts fire once per bar, on bar close.

## Alerts

Bullish/Bearish BOS, Bullish/Bearish CHoCH, buy-side/sell-side sweep, new bullish/bearish OB, new bullish/bearish FVG.

## Installation

1. Open TradingView → Pine Editor.
2. Paste the contents of [`smc_proximity_map.pine`](smc_proximity_map.pine).
3. Save → Add to chart.

## Key settings

| Setting | Default | Effect |
|---|---|---|
| Display mode | Clean | Clean / Full |
| Reveal within, x ATR(14) | 3.0 | Lower = cleaner chart, higher = more history |
| Order blocks always visible | on | Off = OBs also follow the proximity filter |
| Swing length | 5 | Larger = fewer, more significant swings |
| Min FVG size, x ATR | 0.5 | Filters out micro-gaps |
| Max OB height, x ATR | 1.5 | 0 = no cap |

## Limitations

- Keeps up to 10 OBs, 10 FVGs and 10 liquidity levels per side (configurable up to 50) because of TradingView object limits.
- It is a mapping tool, not a trading system. It produces no entry signals and no performance claims.

## License

[Mozilla Public License 2.0](LICENSE) © yurii-i-dev

Custom Pine Script indicators, strategies and alerts on request.
