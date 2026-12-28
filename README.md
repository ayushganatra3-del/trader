# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-28T01:20:05.000205+00:00 · 116562 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.58 (-23.42%)

Closed trades 373, win rate 40.5%, fees £9.17, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, PRLD 12%, DMRA 12%, CMCT 12%, TEAM 12%, CRH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-24)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 20.14 · VIX 14.82 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.3, PLTR 6.0, SPY 5.8, QQQ 5.6, META 5.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 1215 decisions in 243 calls, $0.0170 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-28T01:20 | 0 / 1 / 4 | cash |  |
| Breezy | 2026-12-28T01:20 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-28T01:20 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | MSTR | 2.36 | +2.43% | 9 |
| CCI reversion | AMZN | 2.30 | +0.60% | 5 |
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| OBV trend | MSTR | 2.23 | +5.17% | 8 |
| MFI reversion | TECL | 2.05 | +4.14% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.75 | 20.75 | 0 | — | 8.61 | 2.72 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.88 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 1.19 | 0.36 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.94 | 3.94 | 315 | 36.5 | 13.76 | 3.82 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.58 | 3.58 | 91 | 45.1 | 16.56 | 2.61 | -12.34 | 68 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.85 | -0.39 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.06 | 2.06 | 0 | — | 0.74 | 0.29 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.29 | 0.29 | 39 | 28.2 | 4.60 | 1.17 | -3.82 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.59 | -0.41 | 0 | — | -2.75 | -0.47 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.84 | -3.16 | 250 | 35.6 | -6.40 | -5.59 | -7.19 | 41 |
| 13 | Agent (rotation) | meta | 96.44 | -3.56 | 406 | 36.9 | 0.60 | 0.26 | -8.90 | 232 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.42 | -4.58 | 0 | — | -5.67 | -0.97 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.55 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.02 | -4.99 | 62 | 27.4 | -8.83 | -1.03 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.77 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.51 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.38 | -13.62 | 115 | 27.0 | -3.69 | -0.92 | -11.85 | 60 |
| 20 | Opening range 30m | breakout | 84.48 | -15.52 | 683 | 36.3 | -6.57 | -1.79 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.87 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.23 | -18.77 | 176 | 42.0 | 0.66 | 0.30 | -7.24 | 83 |
| 23 | Daily: Bullish score | daily | 80.62 | -19.38 | 28 | 21.4 | -9.66 | -2.42 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 80.41 | -19.59 | 158 | 22.2 | -13.03 | -4.65 | -14.07 | 55 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.75 | -20.25 | 3 | 0.0 | -5.71 | -0.40 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 373 | 40.5 | -15.41 | -3.14 | -20.03 | 197 |
| 27 | Parabolic SAR · 1h | trend | 75.68 | -24.32 | 324 | 29.0 | -24.16 | -3.97 | -31.52 | 208 |
| 28 | Opening range 15m | breakout | 73.54 | -26.46 | 887 | 34.0 | -15.72 | -4.13 | -18.78 | 655 |
| 29 | VWAP reversion · 1h | reversion | 72.89 | -27.11 | 249 | 40.6 | -21.58 | -3.75 | -22.82 | 125 |
| 30 | Keltner breakout · 1h | breakout | 71.33 | -28.67 | 219 | 29.2 | -27.93 | -5.93 | -31.95 | 172 |
| 31 | Volume breakout · 1h | breakout | 70.97 | -29.03 | 284 | 34.5 | -17.76 | -6.56 | -17.87 | 65 |
| 32 | ADX DI cross · 1h | trend | 70.81 | -29.19 | 372 | 21.8 | -30.32 | -4.52 | -36.64 | 296 |
| 33 | Ichimoku · 1h | trend | 69.46 | -30.54 | 155 | 16.1 | -19.12 | -4.33 | -22.72 | 98 |
| 34 | Bollinger breakout · 1h | breakout | 69.44 | -30.56 | 308 | 29.2 | -23.14 | -4.36 | -31.74 | 207 |
| 35 | Daily: Momentum burst | daily | 69.17 | -30.82 | 51 | 31.4 | -30.11 | -3.59 | -37.58 | 35 |
| 36 | Donchian 55/20 · 1h | breakout | 67.76 | -32.24 | 137 | 13.1 | -24.65 | -5.84 | -26.89 | 95 |
| 37 | Max aggression: 1-day momentum | meta | 66.59 | -33.41 | 49 | 30.6 | -27.86 | -0.77 | -55.29 | 35 |
| 38 | Connors RSI(2) · 1h | reversion | 66.43 | -33.57 | 353 | 38.8 | -18.15 | -8.10 | -18.40 | 119 |
| 39 | Supertrend · 1h | trend | 66.34 | -33.66 | 307 | 24.8 | -26.07 | -4.08 | -31.36 | 206 |
| 40 | RSI momentum · 1h | momentum | 66.08 | -33.92 | 274 | 19.3 | -25.90 | -4.55 | -32.09 | 183 |
| 41 | Donchian 20/10 · 1h | breakout | 64.71 | -35.29 | 269 | 23.4 | -26.37 | -4.88 | -32.20 | 190 |
| 42 | MACD zero-line · 1h | trend | 64.39 | -35.61 | 280 | 26.8 | -23.89 | -4.61 | -27.33 | 171 |
| 43 | Max aggression: 5-day momentum | meta | 63.84 | -36.16 | 38 | 34.2 | -37.90 | -1.01 | -60.88 | 22 |
| 44 | Hold BTC | benchmark | 63.06 | -36.94 | 7 | 14.3 | -38.73 | -3.77 | -49.74 | 1 |
| 45 | Stochastic reversion · 1h | reversion | 62.13 | -37.87 | 642 | 39.7 | -32.54 | -3.00 | -39.24 | 435 |
| 46 | EMA 20/50 cross · 1h | trend | 61.70 | -38.30 | 188 | 11.2 | -23.17 | -4.77 | -27.16 | 115 |
| 47 | Heikin-Ashi · 1h | trend | 61.08 | -38.92 | 803 | 25.9 | -34.82 | -5.09 | -38.30 | 616 |
| 48 | ROC + volume · 1h | momentum | 60.77 | -39.23 | 658 | 29.9 | -30.91 | -4.62 | -39.69 | 336 |
| 49 | Triple EMA stack · 1h | trend | 58.27 | -41.73 | 259 | 15.4 | -25.46 | -4.94 | -28.75 | 162 |
| 50 | EMA 9/21 cross · 1h | trend | 57.44 | -42.56 | 415 | 15.7 | -24.79 | -4.07 | -31.80 | 267 |
| 51 | OBV trend · 1h | momentum | 55.54 | -44.46 | 497 | 20.9 | -36.79 | -7.41 | -38.60 | 229 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.63 | -7.81 | -59.75 | 633 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.48 | -7.85 | -55.70 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.61 | -30.39 | -98.62 | 5370 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.38 | -24.48 | -83.40 | 1339 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.17 | -34.89 | -92.20 | 2279 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.28 | -22.32 | -88.38 | 1787 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.67 | -25.10 | -87.75 | 2158 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.12 | -21.69 | -82.12 | 1799 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.17 | -34.63 | -97.18 | 3227 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.34 | -35.25 | -95.34 | 3285 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -90.69 | -28.41 | -90.69 | 2256 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.36 | -26.44 | -78.42 | 1509 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -41.58 | -99.65 | 6004 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -44.91 | -5.77 | -51.46 | 489 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.24 | -25.66 | -90.30 | 2400 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.32 | -31.90 | -93.32 | 2997 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -46.13 | -99.69 | 5721 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.34 | -31.23 | -91.36 | 2080 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.66 | -23.12 | -54.73 | 675 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.18 | -23.54 | -84.43 | 1948 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.77 | -9.05 | -58.05 | 1134 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.68 | -39.87 | -95.68 | 3098 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -29.83 | -3.03 | -36.86 | 198 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.91 | -5.35 | -48.24 | 473 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.99 | -41.80 | -99.01 | 4863 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.96 | -18.40 | -68.04 | 1259 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.94 | -32.03 | -93.01 | 2656 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.40 | -3.67 | -40.87 | 413 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.31 | -3.84 | -42.55 | 245 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.10 | -25.85 | -81.35 | 1606 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -43.14 | -99.65 | 6129 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.18 | -26.29 | -92.22 | 2359 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.34 | -21.63 | -86.68 | 1912 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.32 | -26.38 | -91.38 | 2074 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.04 | -37.06 | -98.08 | 3856 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.26 | -36.89 | -90.41 | 2242 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.87 | -20.96 | -65.19 | 845 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.59 | -15.16 | -61.61 | 1103 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.40 | -15.46 | -85.42 | 1752 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.08 | -38.76 | -98.09 | 4233 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -76.22 | -99.89 | 7851 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -30.88 | -3.92 | -41.91 | 179 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.87 | -5.16 | -46.74 | 249 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-28T01:00 | Supertrend · 1h | sell | BTC-USD | 3.25 | -0.07 | exit signal |
| 2026-12-28T01:00 | Triple EMA stack · 1h | sell | ETH-USD | 2.90 | -0.02 | exit signal |
| 2026-12-28T01:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 3.01 | -0.02 | exit signal |
| 2026-12-28T00:00 | Connors RSI(2) · 1h | buy | XRP-USD | 16.50 | — | entry signal |
| 2026-12-28T00:00 | Connors RSI(2) · 1h | buy | BTC-USD | 16.66 | — | entry signal |
| 2026-12-28T00:00 | Supertrend · 1h | sell | SOL-USD | 3.09 | -0.08 | exit signal |
| 2026-12-27T23:35 | Connors RSI(2) · 1h | sell | XRP-USD | 16.54 | -0.35 | stop-loss |
| 2026-12-27T23:35 | Connors RSI(2) · 1h | sell | BTC-USD | 16.56 | -0.36 | stop-loss |
| 2026-12-27T23:35 | Triple EMA stack · 1h | sell | BTC-USD | 2.73 | -0.05 | stop-loss |
| 2026-12-27T23:35 | EMA 9/21 cross · 1h | sell | BTC-USD | 2.83 | -0.05 | stop-loss |
| 2026-12-27T23:30 | EMA 9/21 cross · 1h | sell | SOL-USD | 2.69 | -0.05 | stop-loss |
| 2026-12-27T23:25 | Donchian 20/10 · 1h | sell | ETH-USD | 3.75 | -0.07 | stop-loss |
| 2026-12-27T23:25 | Donchian 20/10 · 1h | sell | BTC-USD | 3.35 | -0.06 | stop-loss |
| 2026-12-27T23:25 | RSI momentum · 1h | sell | ETH-USD | 3.61 | -0.07 | stop-loss |
| 2026-12-27T23:25 | RSI momentum · 1h | sell | BTC-USD | 2.00 | -0.04 | stop-loss |
| 2026-12-27T23:20 | Donchian 20/10 · 1h | sell | SOL-USD | 3.35 | -0.07 | stop-loss |
| 2026-12-27T23:00 | Parabolic SAR · 1h | sell | ETH-USD | 4.17 | -0.04 | exit signal |
| 2026-12-27T23:00 | MACD zero-line · 1h | sell | SOL-USD | 16.02 | -0.21 | exit signal |
| 2026-12-27T22:45 | Parabolic SAR · 1h | sell | XRP-USD | 3.92 | -0.08 | stop-loss |
| 2026-12-27T22:35 | Triple EMA stack · 1h | sell | SOL-USD | 2.60 | -0.06 | stop-loss |
| 2026-12-27T22:35 | EMA 20/50 cross · 1h | sell | SOL-USD | 4.32 | -0.10 | stop-loss |
| 2026-12-27T22:00 | Connors RSI(2) · 1h | buy | XRP-USD | 16.89 | — | entry signal |
| 2026-12-27T22:00 | Connors RSI(2) · 1h | buy | SOL-USD | 16.89 | — | entry signal |
| 2026-12-27T22:00 | Connors RSI(2) · 1h | buy | ETH-USD | 16.89 | — | entry signal |
| 2026-12-27T22:00 | OBV trend · 1h | sell | SOL-USD | 2.61 | -0.05 | exit signal |
| 2026-12-27T22:00 | Parabolic SAR · 1h | sell | SOL-USD | 4.18 | -0.04 | exit signal |
| 2026-12-27T22:00 | Parabolic SAR · 1h | sell | BTC-USD | 4.20 | -0.02 | exit signal |
| 2026-12-27T22:00 | MACD zero-line · 1h | sell | ETH-USD | 16.23 | -0.01 | exit signal |
| 2026-12-27T22:00 | MACD zero-line · 1h | sell | BTC-USD | 16.10 | -0.13 | exit signal |
| 2026-12-27T21:25 | Agent (rotation) | sell | BTC-USD | 7.92 | -0.13 | selected signal exited |
| 2026-12-27T21:25 | Squeeze breakout · 1h | sell | BTC-USD | 21.33 | -0.36 | stop-loss |
| 2026-12-27T21:25 | Bollinger breakout · 1h | sell | SOL-USD | 4.02 | -0.08 | stop-loss |
| 2026-12-27T21:00 | Connors RSI(2) · 1h | buy | BTC-USD | 16.91 | — | entry signal |
| 2026-12-27T21:00 | Bollinger breakout · 1h | sell | ETH-USD | 4.02 | -0.07 | exit signal |
| 2026-12-27T21:00 | Bollinger breakout · 1h | sell | DOGE-USD | 4.03 | -0.07 | exit signal |
| 2026-12-27T21:00 | OBV trend · 1h | sell | XRP-USD | 2.50 | -0.04 | exit signal |
| 2026-12-27T21:00 | OBV trend · 1h | sell | ETH-USD | 3.09 | 0.00 | exit signal |
| 2026-12-27T21:00 | OBV trend · 1h | sell | BTC-USD | 2.94 | 0.01 | exit signal |
| 2026-12-27T21:00 | ROC + volume · 1h | sell | SOL-USD | 3.03 | -0.02 | exit signal |
| 2026-12-27T21:00 | ROC + volume · 1h | sell | ETH-USD | 3.02 | -0.03 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
