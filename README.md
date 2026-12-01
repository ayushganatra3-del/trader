# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T22:15:05.000101+00:00 · 80834 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.66 (-24.34%)

Closed trades 269, win rate 36.1%, fees £7.23, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-01 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-01)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 30.46 · VIX 19.31 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, LABU 5.2, AAPL 3.9, META 3.9, SQQQ 3.8, PLTR 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 42045 decisions in 3441 calls, $0.5183 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T22:15 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-01T22:15 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-01T22:15 | 1 / 3 / 1 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |
| VWAP momentum | LABU | 2.36 | +14.45% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.67 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.84 | 15.84 | 0 | — | 15.22 | 5.10 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.65 | 4.65 | 0 | — | 6.07 | 1.69 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.13 | 2.13 | 70 | 45.7 | 9.31 | 1.49 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.70 | -0.30 | 251 | 32.3 | 3.50 | 1.19 | -5.59 | 224 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.94 | -1.05 | 0 | — | -0.71 | -0.01 | -12.24 | 1 |
| 10 | Hold SPY | benchmark | 97.80 | -2.20 | 0 | — | -3.05 | -0.69 | -11.71 | 1 |
| 11 | Agent (rotation) | meta | 97.79 | -2.21 | 265 | 34.0 | 4.59 | 1.53 | -4.98 | 178 |
| 12 | Three white soldiers · 1h | momentum | 97.10 | -2.90 | 26 | 19.2 | -1.65 | -1.14 | -6.24 | 24 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.94 | -3.19 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 181 | 33.1 | -2.12 | -2.35 | -4.38 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.23 | -6.77 | 0 | — | -8.26 | -1.67 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.54 | -8.46 | 28 | 39.3 | -43.34 | -1.71 | -67.33 | 22 |
| 18 | Opening range 30m | breakout | 90.51 | -9.49 | 525 | 36.4 | -2.30 | -0.59 | -12.40 | 545 |
| 19 | Trend pullback · 1h | trend | 90.48 | -9.52 | 120 | 24.2 | -4.46 | -3.56 | -6.82 | 18 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.46 | -11.18 | 22 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.62 | -3.25 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.72 | -16.28 | 21 | 19.0 | -15.36 | -3.48 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.54 | -0.74 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -16.51 | -3.25 | -20.11 | 148 |
| 25 | Opening range 15m | breakout | 81.70 | -18.30 | 668 | 33.4 | -12.56 | -3.30 | -21.36 | 677 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.57 | -5.79 | -16.59 | 66 |
| 27 | Parabolic SAR · 1h | trend | 79.14 | -20.86 | 230 | 28.7 | -24.72 | -5.74 | -28.40 | 180 |
| 28 | Volume breakout · 1h | breakout | 79.09 | -20.91 | 200 | 34.0 | -17.82 | -7.45 | -20.24 | 68 |
| 29 | Agent (aggressive) | meta | 77.76 | -22.24 | 124 | 34.7 | -10.92 | -2.87 | -13.76 | 87 |
| 30 | Agent | meta | 75.66 | -24.34 | 269 | 36.1 | -25.19 | -5.59 | -26.51 | 195 |
| 31 | Keltner breakout · 1h | breakout | 75.52 | -24.48 | 148 | 23.6 | -23.32 | -5.81 | -26.16 | 151 |
| 32 | Max aggression: 1-day momentum | meta | 75.49 | -24.51 | 36 | 30.6 | -50.59 | -2.93 | -63.62 | 36 |
| 33 | Connors RSI(2) · 1h | reversion | 75.15 | -24.85 | 257 | 39.7 | -15.56 | -7.03 | -15.61 | 63 |
| 34 | Copy: Cathie Wood (ARKK) | copy | 74.96 | -25.04 | 3 | 0.0 | -17.58 | -1.91 | -33.66 | 1 |
| 35 | ADX DI cross · 1h | trend | 74.88 | -25.12 | 277 | 19.9 | -33.97 | -6.00 | -38.95 | 286 |
| 36 | Donchian 55/20 · 1h | breakout | 74.58 | -25.42 | 98 | 12.2 | -26.61 | -6.92 | -28.12 | 78 |
| 37 | Ichimoku · 1h | trend | 73.98 | -26.02 | 121 | 14.9 | -24.58 | -6.02 | -26.39 | 95 |
| 38 | Daily: Momentum burst | daily | 72.88 | -27.12 | 31 | 16.1 | -30.56 | -4.11 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 71.04 | -28.96 | 225 | 18.7 | -34.51 | -6.14 | -40.49 | 214 |
| 40 | Hold BTC | benchmark | 70.20 | -29.80 | 3 | 0.0 | -28.20 | -4.88 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.17 | -30.83 | 225 | 23.1 | -29.66 | -7.78 | -31.96 | 205 |
| 42 | MACD zero-line · 1h | trend | 67.76 | -32.24 | 206 | 16.5 | -28.89 | -7.13 | -33.32 | 192 |
| 43 | OBV trend · 1h | momentum | 66.99 | -33.02 | 344 | 19.2 | -36.17 | -8.99 | -38.09 | 211 |
| 44 | Stochastic reversion · 1h | reversion | 66.79 | -33.21 | 436 | 40.4 | -33.33 | -3.48 | -42.28 | 414 |
| 45 | RSI momentum · 1h | momentum | 66.10 | -33.90 | 209 | 15.3 | -36.62 | -7.52 | -39.55 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 65.14 | -34.86 | 190 | 16.8 | -35.37 | -7.42 | -40.45 | 201 |
| 47 | EMA 20/50 cross · 1h | trend | 64.73 | -35.27 | 138 | 9.4 | -33.15 | -9.21 | -34.86 | 121 |
| 48 | Triple EMA stack · 1h | trend | 64.53 | -35.47 | 182 | 14.8 | -35.61 | -8.73 | -37.62 | 154 |
| 49 | ROC + volume · 1h | momentum | 64.11 | -35.89 | 485 | 26.4 | -34.75 | -6.42 | -38.26 | 336 |
| 50 | Heikin-Ashi · 1h | trend | 63.31 | -36.69 | 599 | 23.5 | -40.76 | -7.45 | -45.52 | 618 |
| 51 | MFI reversion · 1h | reversion | 63.19 | -36.81 | 575 | 32.7 | -33.84 | -4.80 | -39.25 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 61.68 | -38.32 | 323 | 12.7 | -39.05 | -7.93 | -44.28 | 300 |
| 53 | MACD cross · 1h | trend | 60.96 | -39.04 | 514 | 21.0 | -48.42 | -8.54 | -54.03 | 491 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -25.07 | -3.08 | -29.33 | 265 |
| 55 | CCI reversion · 1h | reversion | 55.34 | -44.66 | 492 | 39.8 | -46.13 | -7.10 | -52.67 | 488 |
| 56 | VWAP momentum · 1h | momentum | 53.55 | -46.45 | 1171 | 22.8 | -54.83 | -10.77 | -57.18 | 1162 |
| 57 | Bollinger reversion · 1h | reversion | 52.92 | -47.08 | 422 | 36.7 | -38.78 | -4.64 | -44.87 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.10 | -9.10 | -57.28 | 682 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.12 | -8.61 | -58.95 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -39.80 | -98.88 | 5240 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.77 | -30.05 | -82.16 | 1355 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.19 | -41.14 | -93.23 | 2349 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.23 | -28.79 | -89.28 | 1821 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.08 | -30.65 | -89.44 | 2179 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.13 | -25.31 | -87.27 | 1895 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.92 | -45.25 | -97.92 | 3314 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.16 | -43.23 | -96.19 | 3272 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.52 | -33.53 | -92.52 | 2111 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.71 | -29.99 | -80.60 | 1528 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -57.78 | -99.67 | 6105 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.67 | -32.33 | -91.77 | 2430 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.98 | -35.07 | -93.99 | 3097 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.18 | -99.79 | 5941 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.52 | -41.09 | -92.53 | 2168 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.13 | -18.04 | -49.05 | 648 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.93 | -21.52 | -76.24 | 1597 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.12 | -48.19 | -97.12 | 3194 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -59.61 | -99.04 | 5001 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.39 | -21.60 | -68.02 | 1196 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.79 | -39.56 | -93.79 | 2617 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.22 | -5.38 | -51.40 | 277 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.94 | -28.52 | -82.18 | 1625 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -69.50 | -99.71 | 6324 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.43 | -31.36 | -91.43 | 2436 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.41 | -20.56 | -83.44 | 1950 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.53 | -33.53 | -91.53 | 2109 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.02 | -47.27 | -98.03 | 3942 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.25 | -43.20 | -89.25 | 2146 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.60 | -28.09 | -66.98 | 780 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.52 | -23.06 | -70.06 | 1149 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.18 | -19.15 | -84.34 | 1796 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.93 | -50.30 | -97.93 | 4299 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -101.52 | -99.93 | 8147 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.69 | -6.04 | -52.48 | 294 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T22:00 | ROC + volume · 1h | sell | SOL-USD | 2.89 | -0.03 | exit signal |
| 2026-12-01T22:00 | VWAP momentum · 1h | sell | SOL-USD | 1.70 | -0.02 | exit signal |
| 2026-12-01T21:00 | Parabolic SAR · 1h | buy | XRP-USD | 2.77 | — | entry signal |
| 2026-12-01T20:55 | Agent (rotation) | sell | UPRO | 3.24 | 0.01 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | TSLA | 2.70 | 0.01 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | TQQQ | 3.28 | 0.05 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | TNA | 2.70 | 0.02 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | TECL | 3.28 | 0.05 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | SPY | 2.49 | 0.00 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | SOXL | 2.79 | 0.09 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | QQQ | 3.25 | 0.02 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | META | 2.70 | 0.01 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | LABU | 2.18 | 0.00 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | IWM | 5.38 | 0.01 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | GOOGL | 2.16 | -0.01 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | AMZN | 5.48 | 0.11 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | AMD | 3.26 | 0.08 | selected signal exited |
| 2026-12-01T20:55 | Day trade: Stocks in Play ORB | sell | AMZN | 24.41 | 0.65 | target is flat |
| 2026-12-01T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | TQQQ | 89.24 | -0.05 | target is flat |
| 2026-12-01T20:55 | Agent | sell | LABU | 15.08 | -0.07 | selected signal exited |
| 2026-12-01T20:55 | MFI reversion · 1h | buy | MSTR | 15.80 | — | entry |
| 2026-12-01T20:55 | Opening range 30m | sell | UPRO | 8.99 | 0.03 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 30m | sell | TQQQ | 9.11 | 0.13 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 30m | sell | TNA | 9.02 | 0.06 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 30m | sell | TECL | 9.13 | 0.14 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 30m | sell | QQQ | 9.03 | 0.05 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 30m | sell | PLTR | 9.02 | 0.12 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 30m | sell | META | 8.99 | 0.03 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 30m | sell | IWM | 9.00 | 0.02 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 30m | sell | AMZN | 9.17 | 0.18 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 30m | sell | AMD | 9.05 | 0.22 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 15m | sell | TSLA | 6.80 | 0.09 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 15m | sell | TQQQ | 6.89 | 0.20 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 15m | sell | TNA | 1.10 | -0.01 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 15m | sell | TECL | 6.92 | 0.21 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 15m | sell | SPY | 1.51 | -0.00 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 15m | sell | SOXL | 7.11 | 0.40 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 15m | sell | QQQ | 6.78 | 0.07 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 15m | sell | PLTR | 6.83 | 0.18 | end-of-day flatten |
| 2026-12-01T20:55 | Opening range 15m | sell | META | 6.75 | 0.07 | end-of-day flatten |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 22:15:05.000101+00:00 -> 2026-12-01 22:25:05.000101+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
