# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T20:06:05.000111+00:00 · 84443 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.35 (-23.65%)

Closed trades 291, win rate 37.5%, fees £7.67, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.22 | -0.10 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-04 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-03)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.46 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, LABU 5.5, PLTR 5.0, AMZN 4.5, IWM 4.0, AMD 3.6

### AI bees (Jev: typesafe/jev-1.13)

Today: 37428 decisions in 3189 calls, $0.4649 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T20:06 | 1 / 2 / 27 | SQQQ 16% |  |
| Breezy | 2026-12-04T20:06 | 0 / 21 / 9 | cash |  |
| Boozy | 2026-12-04T20:06 | 1 / 16 / 13 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | TNA | 3.62 | +9.11% | 13 |
| CCI reversion | IWM | 3.57 | +2.06% | 12 |
| Stochastic reversion | LABU | 3.50 | +15.73% | 8 |
| Stochastic reversion | TNA | 3.49 | +11.81% | 12 |
| Williams %R | IWM | 3.33 | +1.90% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.95 | 20.95 | 30 | 63.3 | 24.63 | 3.66 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.15 | 17.15 | 0 | — | 14.93 | 4.97 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.02 | 3.02 | 0 | — | 2.67 | 0.82 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 100.47 | 0.47 | 72 | 47.2 | 6.53 | 1.28 | -16.12 | 64 |
| 6 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 7.37 | 2.38 | -4.07 | 207 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.07 | 0.07 | 0 | — | 1.62 | 0.48 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 11 | Hold SPY | benchmark | 96.40 | -3.60 | 0 | — | -5.86 | -1.44 | -11.71 | 1 |
| 12 | Agent (rotation) | meta | 95.71 | -4.29 | 290 | 34.8 | 1.95 | 0.68 | -4.98 | 205 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -3.16 | -2.80 | -4.55 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.55 | -7.45 | 0 | — | -10.24 | -2.11 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.80 | -10.20 | 548 | 36.3 | -1.23 | -0.28 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.38 | -10.76 | 20 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 22 | Daily: Bullish score | daily | 83.08 | -16.92 | 24 | 20.8 | -18.28 | -4.37 | -19.03 | 17 |
| 23 | Squeeze breakout · 1h | breakout | 81.27 | -18.73 | 89 | 19.1 | -15.39 | -5.78 | -15.85 | 62 |
| 24 | VWAP reversion · 1h | reversion | 81.13 | -18.87 | 200 | 40.0 | -18.43 | -3.68 | -20.11 | 150 |
| 25 | Opening range 15m | breakout | 80.41 | -19.59 | 713 | 33.9 | -12.62 | -3.33 | -19.41 | 692 |
| 26 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -12.95 | -3.16 | -16.94 | 96 |
| 27 | Max aggression: 5-day momentum ⏸ | meta | 78.03 | -21.97 | 30 | 40.0 | -48.93 | -1.90 | -67.33 | 21 |
| 28 | Agent | meta | 76.35 | -23.65 | 291 | 37.5 | -23.92 | -5.11 | -26.29 | 220 |
| 29 | Parabolic SAR · 1h | trend | 75.44 | -24.56 | 252 | 30.6 | -27.39 | -5.90 | -27.47 | 186 |
| 30 | Max aggression: 1-day momentum ⏸ | meta | 74.24 | -25.76 | 38 | 28.9 | -52.13 | -2.97 | -63.62 | 36 |
| 31 | Connors RSI(2) · 1h | reversion | 74.13 | -25.87 | 269 | 39.4 | -15.99 | -7.22 | -16.17 | 70 |
| 32 | Volume breakout · 1h | breakout | 74.12 | -25.88 | 225 | 34.2 | -18.20 | -7.97 | -20.33 | 62 |
| 33 | Keltner breakout · 1h | breakout | 73.96 | -26.04 | 163 | 25.2 | -24.76 | -5.61 | -25.07 | 137 |
| 34 | Ichimoku · 1h | trend | 73.44 | -26.56 | 129 | 15.5 | -25.59 | -6.32 | -26.29 | 94 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.22 | -26.78 | 3 | 0.0 | -21.28 | -2.43 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 72.50 | -27.50 | 105 | 12.4 | -30.57 | -7.77 | -30.57 | 78 |
| 37 | Daily: Momentum burst | daily | 71.99 | -28.00 | 32 | 18.8 | -30.75 | -4.06 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.54 | -28.46 | 300 | 21.3 | -39.32 | -7.05 | -40.29 | 293 |
| 39 | Supertrend · 1h | trend | 67.13 | -32.87 | 244 | 20.9 | -38.34 | -6.81 | -38.37 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.34 | -34.66 | 236 | 24.6 | -34.44 | -8.87 | -34.83 | 191 |
| 41 | RSI momentum · 1h | momentum | 63.98 | -36.02 | 223 | 16.6 | -41.16 | -8.46 | -41.16 | 183 |
| 42 | OBV trend · 1h | momentum | 63.41 | -36.59 | 371 | 19.4 | -38.04 | -8.82 | -38.04 | 193 |
| 43 | EMA 20/50 cross · 1h | trend | 62.54 | -37.46 | 149 | 9.4 | -36.32 | -9.77 | -36.42 | 113 |
| 44 | MACD zero-line · 1h | trend | 62.41 | -37.59 | 223 | 20.6 | -34.94 | -8.56 | -35.09 | 185 |
| 45 | Donchian 20/10 · 1h | breakout | 61.96 | -38.04 | 208 | 17.8 | -39.74 | -8.22 | -40.14 | 187 |
| 46 | Triple EMA stack · 1h | trend | 61.49 | -38.51 | 196 | 14.3 | -35.81 | -8.19 | -35.98 | 139 |
| 47 | ROC + volume · 1h ⏸ | momentum | 60.73 | -39.27 | 517 | 27.9 | -35.29 | -6.27 | -36.03 | 308 |
| 48 | Stochastic reversion · 1h | reversion | 60.50 | -39.50 | 467 | 38.3 | -41.90 | -4.56 | -42.88 | 449 |
| 49 | Heikin-Ashi · 1h | trend | 59.77 | -40.23 | 634 | 23.8 | -44.75 | -8.13 | -45.41 | 603 |
| 50 | EMA 9/21 cross · 1h | trend | 59.13 | -40.87 | 345 | 13.3 | -41.09 | -8.63 | -41.94 | 297 |
| 51 | Hold BTC ⏸ | benchmark | 58.73 | -41.27 | 5 | 0.0 | -42.83 | -6.62 | -44.20 | 1 |
| 52 | MACD cross · 1h | trend | 54.23 | -45.77 | 553 | 22.1 | -54.89 | -9.84 | -55.06 | 490 |
| 53 | MFI reversion · 1h | reversion | 54.22 | -45.78 | 611 | 32.1 | -44.27 | -6.14 | -44.27 | 203 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.97 | -9.42 | -57.21 | 703 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.40 | -9.86 | -59.70 | 601 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -40.27 | -98.93 | 5353 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.68 | -30.96 | -82.86 | 1360 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.98 | -41.28 | -92.99 | 2321 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.21 | -28.81 | -90.21 | 1866 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.46 | -30.07 | -89.46 | 2198 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.68 | -24.39 | -85.73 | 1816 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -43.72 | -97.88 | 3352 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.95 | -42.61 | -95.96 | 3244 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.00 | -33.03 | -92.02 | 2124 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.25 | -27.61 | -78.25 | 1493 |
| 66 | CCI reversion · 1h ⏸ | reversion | 50.30 | -49.70 | 523 | 38.6 | -51.42 | -8.14 | -52.27 | 509 |
| 67 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -58.31 | -99.74 | 6279 |
| 68 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.32 | -31.74 | -92.32 | 2465 |
| 69 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.29 | -33.53 | -93.34 | 3005 |
| 70 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -62.97 | -99.79 | 5997 |
| 71 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.37 | -37.18 | -92.37 | 2172 |
| 72 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.56 | -18.38 | -49.56 | 656 |
| 73 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.35 | -21.29 | -78.35 | 1628 |
| 74 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.34 | -11.91 | -60.96 | 1156 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.98 | -47.83 | -96.98 | 3142 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -13.89 | -1.31 | -23.78 | 252 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -59.67 | -99.19 | 5108 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.13 | -21.37 | -69.13 | 1189 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.94 | -38.64 | -93.94 | 2661 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.08 | -5.15 | -43.30 | 452 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -45.58 | -5.82 | -49.03 | 286 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.52 | -27.98 | -81.52 | 1600 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -67.94 | -99.76 | 6431 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.75 | -31.50 | -92.75 | 2520 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.91 | -20.61 | -85.91 | 2050 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.61 | -32.46 | -92.61 | 2154 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -49.29 | -98.38 | 4054 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.17 | -42.49 | -90.17 | 2220 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.97 | -27.47 | -65.97 | 754 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.30 | -22.44 | -69.30 | 1126 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.72 | -20.22 | -86.72 | 1846 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.28 | -51.27 | -98.28 | 4412 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.58 | -99.92 | 8137 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -48.61 | -6.79 | -53.79 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T20:06 | Agent (aggressive) | sell | IWM | 39.48 | -0.19 | selected signal exited |
| 2026-12-04T20:06 | Agent | sell | TNA | 15.25 | -0.18 | selected signal exited |
| 2026-12-04T20:06 | Agent | sell | IWM | 30.59 | -0.13 | selected signal exited |
| 2026-12-04T20:06 | CCI reversion · 1h | sell | SOXL | 5.49 | -0.18 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:06 | CCI reversion · 1h | sell | MSTR | 5.65 | -0.04 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:06 | CCI reversion · 1h | sell | META | 5.65 | -0.04 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:06 | CCI reversion · 1h | sell | ETHU | 5.54 | -0.15 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:06 | CCI reversion · 1h | sell | ETH-USD | 5.61 | -0.18 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:06 | CCI reversion · 1h | sell | DOGE-USD | 5.59 | -0.23 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:06 | CCI reversion · 1h | sell | COIN | 5.65 | -0.04 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:06 | CCI reversion · 1h | sell | BITX | 5.47 | -0.53 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:06 | CCI reversion · 1h | sell | AMD | 5.66 | 0.02 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:06 | EMA 20/50 cross · 1h | buy | QQQ | 3.22 | — | rebalance up |
| 2026-12-04T20:06 | EMA 20/50 cross · 1h | buy | META | 3.28 | — | rebalance up |
| 2026-12-04T20:06 | EMA 20/50 cross · 1h | buy | IWM | 3.14 | — | rebalance up |
| 2026-12-04T20:06 | EMA 20/50 cross · 1h | buy | AMZN | 3.21 | — | rebalance up |
| 2026-12-04T20:06 | EMA 20/50 cross · 1h | sell | GOOGL | 4.12 | -0.11 | stop-loss |
| 2026-12-04T20:00 | Stochastic reversion · 1h | buy | TSLA | 3.12 | — | entry |
| 2026-12-04T20:00 | Stochastic reversion · 1h | sell | BTC-USD | 3.12 | -0.19 | stop-loss |
| 2026-12-04T19:50 | Agent (aggressive) | sell | TNA | 39.31 | -0.36 | selected signal exited |
| 2026-12-04T19:50 | Agent | buy | LABU | 15.32 | — | following Stochastic reversion |
| 2026-12-04T19:50 | Agent | sell | TNA | 15.10 | -0.12 | rebalance down |
| 2026-12-04T19:50 | Parabolic SAR · 1h | buy | IWM | 3.78 | — | rebalance up |
| 2026-12-04T19:45 | Parabolic SAR · 1h | buy | TNA | 3.78 | — | rebalance up |
| 2026-12-04T19:35 | Agent | buy | IWM | 15.34 | — | rebalance up |
| 2026-12-04T19:30 | Agent | sell | IWM | 15.34 | -0.05 | rebalance down |
| 2026-12-04T19:30 | MFI reversion · 1h | buy | UPRO | 6.05 | — | entry signal |
| 2026-12-04T19:30 | MFI reversion · 1h | buy | GOOGL | 6.07 | — | entry signal |
| 2026-12-04T19:30 | MFI reversion · 1h | buy | ETHU | 6.07 | — | entry signal |
| 2026-12-04T19:30 | MFI reversion · 1h | buy | AMZN | 6.07 | — | entry signal |
| 2026-12-04T19:30 | MFI reversion · 1h | sell | TSLA | 4.82 | -0.02 | rebalance down |
| 2026-12-04T19:30 | MFI reversion · 1h | sell | SQQQ | 4.82 | 0.06 | rebalance down |
| 2026-12-04T19:30 | MFI reversion · 1h | sell | QQQ | 4.88 | -0.00 | rebalance down |
| 2026-12-04T19:30 | MFI reversion · 1h | sell | NVDA | 4.86 | 0.00 | rebalance down |
| 2026-12-04T19:30 | MFI reversion · 1h | sell | DOGE-USD | 4.87 | -0.09 | rebalance down |
| 2026-12-04T19:30 | CCI reversion · 1h | buy | SOXL | 5.67 | — | entry signal |
| 2026-12-04T19:30 | CCI reversion · 1h | buy | MSTR | 5.69 | — | entry signal |
| 2026-12-04T19:30 | CCI reversion · 1h | buy | ETHU | 5.69 | — | entry signal |
| 2026-12-04T19:30 | CCI reversion · 1h | buy | COIN | 5.69 | — | entry signal |
| 2026-12-04T19:30 | CCI reversion · 1h | sell | META | 4.49 | -0.01 | rebalance down |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 20:06:05.000111+00:00 -> 2026-12-04 20:16:05.000111+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 20:06:05.000111+00:00 -> 2026-12-04 20:16:05.000111+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
