# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-29T19:35:05.000139+00:00 · 119073 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.86 (-24.14%)

Closed trades 385, win rate 40.3%, fees £9.37, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-29 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, PRLD 12%, DMRA 12%, TEAM 12%, CMCT 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-28)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.02 · VIX 15.43 · last follow-through day 2026-11-11

Best bullish scores: META 6.6, AMZN 6.1, PLTR 6.0, SPY 5.8, TSLA 5.4, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 39996 decisions in 3492 calls, $0.4975 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-29T19:35 | 1 / 10 / 18 | cash |  |
| Breezy | 2026-12-29T19:35 | 0 / 23 / 6 | cash |  |
| Boozy | 2026-12-29T19:35 | 3 / 21 / 5 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | AMZN | 2.46 | +0.84% | 6 |
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| CCI reversion | PLTR | 2.03 | +0.68% | 7 |
| Stochastic reversion | PLTR | 2.00 | +1.46% | 7 |
| Williams %R | PLTR | 1.97 | +0.77% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.69 | 21.69 | 0 | — | 8.19 | 2.72 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.29 | -0.13 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 11.88 | 3.42 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.44 | 1.44 | 0 | — | 1.29 | 0.40 | -11.14 | 1 |
| 7 | Copy: Insider buying | copy | 100.62 | 0.62 | 96 | 45.8 | 15.35 | 2.38 | -12.34 | 74 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.08 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.41 | -0.59 | 0 | — | -4.44 | -0.92 | -10.64 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 259 | 34.7 | -5.48 | -5.11 | -6.43 | 36 |
| 13 | Agent (rotation) | meta | 95.46 | -4.54 | 412 | 36.4 | 6.57 | 1.81 | -7.47 | 207 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.11 | -4.89 | 0 | — | -6.92 | -1.25 | -13.58 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.68 | -8.32 | 65 | 26.2 | -11.10 | -1.40 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.31 | -15.69 | 119 | 26.1 | -6.04 | -1.58 | -11.85 | 62 |
| 20 | Opening range 30m | breakout | 83.46 | -16.54 | 716 | 35.9 | -8.64 | -2.47 | -11.06 | 483 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 79.90 | -20.10 | 28 | 21.4 | -11.76 | -3.14 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 78.93 | -21.07 | 162 | 21.6 | -14.04 | -4.68 | -14.42 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.29 | -21.71 | 3 | 0.0 | -12.39 | -1.25 | -27.46 | 1 |
| 26 | Agent | meta | 75.86 | -24.14 | 385 | 40.3 | -16.25 | -3.39 | -19.41 | 192 |
| 27 | Parabolic SAR · 1h | trend | 74.15 | -25.85 | 339 | 29.8 | -19.36 | -3.28 | -25.88 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.54 | -27.46 | 254 | 40.9 | -22.38 | -3.98 | -22.82 | 130 |
| 29 | Opening range 15m | breakout | 72.01 | -27.99 | 921 | 33.9 | -18.05 | -4.89 | -19.04 | 626 |
| 30 | Keltner breakout · 1h | breakout | 69.81 | -30.18 | 233 | 29.2 | -24.13 | -5.26 | -26.72 | 155 |
| 31 | ADX DI cross · 1h | trend | 69.32 | -30.68 | 384 | 22.9 | -26.92 | -4.28 | -32.74 | 289 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.89 | -6.79 | -21.16 | 62 |
| 33 | Ichimoku · 1h | trend | 68.11 | -31.89 | 167 | 17.4 | -15.48 | -3.86 | -19.26 | 91 |
| 34 | Bollinger breakout · 1h | breakout | 67.36 | -32.64 | 326 | 28.5 | -23.69 | -4.52 | -29.38 | 202 |
| 35 | Daily: Momentum burst | daily | 67.09 | -32.91 | 52 | 30.8 | -33.57 | -4.43 | -37.58 | 31 |
| 36 | Donchian 55/20 · 1h | breakout | 66.26 | -33.74 | 147 | 12.9 | -25.29 | -6.06 | -26.20 | 95 |
| 37 | Supertrend · 1h | trend | 64.91 | -35.09 | 316 | 25.6 | -24.15 | -4.22 | -27.42 | 185 |
| 38 | RSI momentum · 1h | momentum | 64.52 | -35.48 | 284 | 20.8 | -25.43 | -4.67 | -29.71 | 168 |
| 39 | Connors RSI(2) · 1h | reversion | 64.51 | -35.49 | 370 | 38.6 | -17.04 | -9.35 | -17.12 | 124 |
| 40 | MACD zero-line · 1h | trend | 63.19 | -36.81 | 284 | 26.4 | -22.52 | -4.80 | -24.70 | 159 |
| 41 | Donchian 20/10 · 1h | breakout | 62.77 | -37.23 | 287 | 23.7 | -25.69 | -4.79 | -28.75 | 183 |
| 42 | Hold BTC | benchmark | 61.63 | -38.37 | 7 | 14.3 | -41.24 | -4.18 | -49.74 | 1 |
| 43 | Stochastic reversion · 1h | reversion | 60.92 | -39.08 | 652 | 39.7 | -32.05 | -3.05 | -38.32 | 428 |
| 44 | EMA 20/50 cross · 1h | trend | 60.74 | -39.26 | 190 | 11.1 | -23.83 | -5.31 | -25.60 | 108 |
| 45 | Max aggression: 1-day momentum | meta | 60.26 | -39.74 | 51 | 29.4 | -31.86 | -1.04 | -55.29 | 35 |
| 46 | Heikin-Ashi · 1h | trend | 59.26 | -40.74 | 831 | 26.6 | -36.85 | -5.56 | -38.15 | 610 |
| 47 | ROC + volume · 1h | momentum | 59.25 | -40.75 | 695 | 29.6 | -31.29 | -4.86 | -36.79 | 309 |
| 48 | Max aggression: 5-day momentum ⏸ | meta | 57.63 | -42.37 | 40 | 35.0 | -46.39 | -1.58 | -60.88 | 23 |
| 49 | Triple EMA stack · 1h | trend | 57.22 | -42.78 | 268 | 16.4 | -29.63 | -6.85 | -31.49 | 151 |
| 50 | EMA 9/21 cross · 1h | trend | 56.19 | -43.81 | 425 | 16.5 | -25.73 | -4.30 | -30.30 | 257 |
| 51 | OBV trend · 1h | momentum | 54.48 | -45.52 | 531 | 21.5 | -32.41 | -7.18 | -33.67 | 217 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.76 | -8.39 | -58.63 | 621 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.08 | -8.37 | -56.20 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.60 | -31.92 | -98.60 | 5258 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.55 | -25.93 | -83.74 | 1335 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.10 | -37.46 | -92.13 | 2198 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.22 | -22.85 | -88.27 | 1744 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.99 | -26.49 | -88.04 | 2102 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.33 | -22.00 | -81.36 | 1739 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.26 | -36.74 | -97.26 | 3177 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.38 | -37.41 | -95.39 | 3159 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.16 | -30.80 | -91.17 | 2239 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.54 | -27.46 | -78.64 | 1457 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -46.51 | -99.68 | 6043 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -38.35 | -5.12 | -45.55 | 460 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.93 | -26.28 | -89.98 | 2311 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.04 | -34.78 | -93.06 | 2951 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.81 | -99.69 | 5648 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.27 | -32.79 | -91.27 | 2062 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.61 | -23.23 | -53.61 | 642 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.60 | -24.07 | -83.65 | 1878 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.18 | -9.35 | -56.28 | 1128 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.43 | -41.91 | -95.43 | 2967 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -24.99 | -2.83 | -32.67 | 194 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.35 | -5.55 | -47.86 | 463 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.05 | -47.65 | -99.05 | 4832 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -66.80 | -18.59 | -66.85 | 1205 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.62 | -33.58 | -92.66 | 2570 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.56 | -4.11 | -40.21 | 395 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -5.09 | -47.81 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.17 | -26.35 | -80.24 | 1528 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.66 | -47.84 | -99.66 | 6069 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.67 | -28.51 | -92.67 | 2405 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.13 | -23.50 | -87.13 | 1917 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.64 | -28.22 | -91.64 | 2076 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.16 | -42.01 | -98.16 | 3871 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.28 | -39.30 | -90.31 | 2190 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.04 | -21.92 | -63.06 | 803 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.95 | -14.94 | -60.51 | 1055 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.11 | -16.16 | -86.11 | 1786 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.14 | -42.14 | -98.14 | 4209 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.09 | -99.89 | 7686 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.42 | -4.95 | -42.52 | 187 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.56 | -4.86 | -44.00 | 255 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-29T19:35 | Max aggression: 5-day momentum | sell | MSTR | 57.63 | -3.29 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-29T19:30 | Agent | sell | PLTR | 30.24 | -0.16 | selected signal exited |
| 2026-12-29T19:30 | Stochastic reversion · 1h | buy | MSFT | 2.88 | — | entry signal |
| 2026-12-29T19:30 | Stochastic reversion · 1h | buy | META | 6.10 | — | entry signal |
| 2026-12-29T19:30 | Stochastic reversion · 1h | sell | SQQQ | 8.98 | 0.25 | exit signal |
| 2026-12-29T19:30 | Bollinger breakout · 1h | sell | PLTR | 16.73 | -0.13 | exit signal |
| 2026-12-29T19:30 | Donchian 55/20 · 1h | buy | PLTR | 4.08 | — | rebalance up |
| 2026-12-29T19:30 | Donchian 55/20 · 1h | buy | NVDA | 4.24 | — | rebalance up |
| 2026-12-29T19:30 | Donchian 55/20 · 1h | sell | META | 5.27 | 0.41 | exit signal |
| 2026-12-29T19:30 | Donchian 20/10 · 1h | sell | SPY | 15.69 | -0.02 | exit signal |
| 2026-12-29T19:30 | Donchian 20/10 · 1h | sell | META | 15.69 | 0.06 | exit signal |
| 2026-12-29T19:30 | OBV trend · 1h | sell | PLTR | 13.58 | 0.21 | exit signal |
| 2026-12-29T19:30 | OBV trend · 1h | sell | NVDA | 13.62 | -0.01 | exit signal |
| 2026-12-29T19:30 | OBV trend · 1h | sell | AAPL | 13.63 | -0.01 | exit signal |
| 2026-12-29T19:30 | RSI momentum · 1h | buy | NVDA | 3.92 | — | rebalance up |
| 2026-12-29T19:30 | RSI momentum · 1h | sell | TQQQ | 3.39 | 0.19 | exit signal |
| 2026-12-29T19:30 | RSI momentum · 1h | sell | IWM | 3.57 | 0.03 | exit signal |
| 2026-12-29T19:30 | Trend pullback · 1h | buy | AMZN | 9.96 | — | rebalance up |
| 2026-12-29T19:30 | Trend pullback · 1h | sell | AMD | 12.39 | -0.08 | exit signal |
| 2026-12-29T19:30 | Heikin-Ashi · 1h | buy | SQQQ | 14.82 | — | entry signal |
| 2026-12-29T19:30 | ADX DI cross · 1h | buy | SQQQ | 11.56 | — | entry signal |
| 2026-12-29T19:30 | ADX DI cross · 1h | buy | SPY | 3.75 | — | rebalance up |
| 2026-12-29T19:30 | ADX DI cross · 1h | buy | PLTR | 3.87 | — | rebalance up |
| 2026-12-29T19:30 | ADX DI cross · 1h | buy | NVDA | 3.76 | — | rebalance up |
| 2026-12-29T19:30 | ADX DI cross · 1h | buy | MSFT | 3.78 | — | rebalance up |
| 2026-12-29T19:30 | ADX DI cross · 1h | sell | UPRO | 8.66 | 0.26 | exit signal |
| 2026-12-29T19:30 | ADX DI cross · 1h | sell | TSLA | 7.70 | -0.04 | exit signal |
| 2026-12-29T19:30 | ADX DI cross · 1h | sell | IWM | 7.73 | 0.07 | exit signal |
| 2026-12-29T19:30 | Supertrend · 1h | sell | TQQQ | 3.61 | -0.03 | exit signal |
| 2026-12-29T19:30 | Supertrend · 1h | sell | TNA | 2.57 | 0.06 | exit signal |
| 2026-12-29T19:30 | Supertrend · 1h | sell | META | 2.58 | 0.08 | exit signal |
| 2026-12-29T19:30 | Supertrend · 1h | sell | BITX | 2.76 | 0.25 | exit signal |
| 2026-12-29T19:05 | Agent (aggressive) | sell | AMZN | 40.38 | 0.04 | selected signal exited |
| 2026-12-29T19:05 | Agent | sell | AMZN | 15.22 | 0.01 | selected signal exited |
| 2026-12-29T19:00 | VWAP reversion · 1h | buy | ETH-USD | 18.18 | — | entry signal |
| 2026-12-29T18:55 | Agent (aggressive) | buy | AMZN | 40.34 | — | following CCI reversion |
| 2026-12-29T18:55 | Agent | buy | AMZN | 15.21 | — | following CCI reversion |
| 2026-12-29T18:40 | OBV trend · 1h | buy | AAPL | 13.63 | — | entry |
| 2026-12-29T18:40 | OBV trend · 1h | sell | BITX | 13.65 | -0.07 | target is flat |
| 2026-12-29T18:30 | Keltner breakout · 1h | sell | AMZN | 17.52 | 0.10 | exit signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
