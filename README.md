# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T19:15:05.000183+00:00 · 111915 ticks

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
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, PRLD 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-23)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 21.07 · VIX 15.68 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.2, PLTR 5.9, QQQ 5.6, META 5.2, AMD 4.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 32829 decisions in 3420 calls, $0.4142 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T19:15 | 0 / 2 / 3 | cash |  |
| Breezy | 2026-12-24T19:15 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-24T19:15 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.82 | +18.38% | 14 |
| CCI reversion | AMZN | 2.71 | +2.19% | 10 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.69 | 20.69 | 0 | — | 8.61 | 2.77 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 1.19 | 0.37 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.92 | 3.92 | 315 | 36.5 | 13.76 | 3.89 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.53 | 3.53 | 91 | 45.1 | 18.21 | 2.46 | -13.58 | 70 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.85 | -0.40 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.01 | 2.01 | 0 | — | 0.74 | 0.29 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.28 | 0.28 | 39 | 28.2 | 4.60 | 1.19 | -3.82 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.54 | -0.46 | 0 | — | -2.75 | -0.48 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.82 | -3.18 | 250 | 35.6 | -4.53 | -3.69 | -7.14 | 39 |
| 13 | Agent (rotation) | meta | 96.56 | -3.44 | 405 | 37.0 | -1.73 | -0.35 | -9.40 | 251 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.37 | -4.63 | 0 | — | -5.67 | -0.98 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.97 | -5.03 | 62 | 27.4 | -8.83 | -1.05 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.71 | -13.29 | 114 | 27.2 | -4.15 | -1.06 | -12.44 | 64 |
| 20 | Opening range 30m | breakout | 84.45 | -15.55 | 683 | 36.3 | -6.57 | -1.82 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.23 | -18.77 | 176 | 42.0 | -3.06 | -0.87 | -8.49 | 86 |
| 23 | Daily: Bullish score | daily | 80.58 | -19.42 | 28 | 21.4 | -9.66 | -2.46 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 80.37 | -19.62 | 158 | 22.2 | -11.83 | -4.42 | -14.07 | 43 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.71 | -20.29 | 3 | 0.0 | -5.71 | -0.41 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 373 | 40.5 | -17.18 | -3.58 | -21.58 | 205 |
| 27 | Parabolic SAR · 1h | trend | 76.21 | -23.79 | 310 | 30.0 | -25.89 | -4.28 | -33.35 | 206 |
| 28 | Opening range 15m | breakout | 73.51 | -26.49 | 887 | 34.0 | -15.72 | -4.19 | -18.78 | 655 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -21.54 | -3.80 | -22.82 | 124 |
| 30 | Keltner breakout · 1h | breakout | 71.58 | -28.42 | 216 | 29.6 | -27.47 | -5.90 | -31.54 | 168 |
| 31 | Volume breakout · 1h | breakout | 70.95 | -29.05 | 284 | 34.5 | -17.22 | -6.74 | -17.22 | 71 |
| 32 | ADX DI cross · 1h | trend | 70.78 | -29.22 | 372 | 21.8 | -30.87 | -4.78 | -37.00 | 300 |
| 33 | Bollinger breakout · 1h | breakout | 69.87 | -30.13 | 301 | 29.9 | -22.61 | -4.31 | -32.17 | 205 |
| 34 | Ichimoku · 1h | trend | 69.51 | -30.49 | 152 | 15.8 | -21.12 | -4.89 | -23.96 | 105 |
| 35 | Daily: Momentum burst | daily | 69.16 | -30.84 | 51 | 31.4 | -30.09 | -3.64 | -37.58 | 34 |
| 36 | Connors RSI(2) · 1h | reversion | 69.08 | -30.92 | 333 | 40.5 | -14.69 | -7.02 | -15.43 | 98 |
| 37 | Donchian 55/20 · 1h | breakout | 68.00 | -32.00 | 133 | 13.5 | -25.52 | -6.18 | -27.56 | 95 |
| 38 | Supertrend · 1h | trend | 66.68 | -33.32 | 298 | 24.8 | -28.34 | -4.48 | -33.83 | 210 |
| 39 | Max aggression: 1-day momentum | meta | 66.56 | -33.44 | 49 | 30.6 | -19.03 | -0.25 | -55.29 | 35 |
| 40 | RSI momentum · 1h | momentum | 66.11 | -33.89 | 270 | 18.9 | -27.48 | -4.87 | -34.57 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.03 | -34.97 | 261 | 23.4 | -25.39 | -4.73 | -32.18 | 186 |
| 42 | MACD zero-line · 1h | trend | 64.95 | -35.05 | 276 | 27.2 | -24.78 | -4.89 | -28.78 | 175 |
| 43 | Max aggression: 5-day momentum | meta | 63.81 | -36.20 | 38 | 34.2 | -51.96 | -1.73 | -67.08 | 24 |
| 44 | Stochastic reversion · 1h | reversion | 63.10 | -36.90 | 633 | 39.7 | -32.33 | -3.03 | -39.24 | 431 |
| 45 | Hold BTC | benchmark | 62.10 | -37.90 | 7 | 14.3 | -40.59 | -4.10 | -49.74 | 1 |
| 46 | EMA 20/50 cross · 1h | trend | 61.81 | -38.19 | 185 | 10.8 | -24.30 | -4.98 | -28.43 | 118 |
| 47 | Heikin-Ashi · 1h | trend | 61.19 | -38.81 | 795 | 26.2 | -35.61 | -5.31 | -40.18 | 604 |
| 48 | ROC + volume · 1h | momentum | 60.86 | -39.14 | 650 | 30.0 | -30.60 | -4.61 | -39.73 | 338 |
| 49 | Triple EMA stack · 1h | trend | 58.41 | -41.59 | 251 | 15.1 | -27.59 | -5.42 | -31.48 | 165 |
| 50 | EMA 9/21 cross · 1h | trend | 57.53 | -42.47 | 407 | 15.2 | -27.88 | -4.68 | -34.69 | 277 |
| 51 | OBV trend · 1h | momentum | 55.69 | -44.31 | 482 | 20.5 | -38.67 | -7.98 | -40.70 | 227 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.55 | -7.92 | -60.66 | 636 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.59 | -8.33 | -56.87 | 588 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -33.81 | -98.88 | 5382 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.19 | -25.00 | -83.46 | 1338 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -91.94 | -36.54 | -91.94 | 2247 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.77 | -23.56 | -88.92 | 1803 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.38 | -27.12 | -88.39 | 2148 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.88 | -22.66 | -82.90 | 1771 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.23 | -36.94 | -97.23 | 3218 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.62 | -38.74 | -95.62 | 3248 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.79 | -31.81 | -91.79 | 2268 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.41 | -26.93 | -77.41 | 1489 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -49.84 | -99.71 | 6007 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.32 | -6.13 | -53.24 | 491 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.46 | -26.71 | -90.46 | 2387 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.52 | -33.72 | -93.52 | 2989 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.73 | -53.49 | -99.73 | 5720 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.46 | -32.81 | -91.46 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.05 | -23.46 | -54.05 | 670 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.90 | -24.22 | -84.07 | 1913 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.67 | -9.44 | -60.45 | 1134 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.98 | -43.38 | -95.98 | 3089 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.55 | -2.99 | -37.30 | 197 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.59 | -5.38 | -48.49 | 476 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.86 | -99.15 | 4885 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.76 | -18.75 | -67.94 | 1245 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.14 | -33.91 | -93.15 | 2642 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.91 | -3.66 | -40.87 | 413 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.64 | -3.80 | -42.55 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.36 | -26.73 | -81.47 | 1601 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -55.23 | -99.72 | 6165 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.35 | -27.75 | -92.38 | 2382 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.33 | -22.21 | -86.34 | 1905 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.52 | -28.17 | -91.52 | 2080 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -46.00 | -98.36 | 3903 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.46 | -39.68 | -90.46 | 2239 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.56 | -23.06 | -65.28 | 835 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.48 | -15.66 | -63.75 | 1091 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.40 | -16.50 | -86.48 | 1795 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -44.31 | -98.23 | 4241 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -100.09 | -99.90 | 7832 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.22 | -4.05 | -41.91 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.86 | -5.08 | -46.10 | 247 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-24T19:00 | Connors RSI(2) · 1h | buy | SOL-USD | 17.37 | — | entry signal |
| 2026-12-24T19:00 | Connors RSI(2) · 1h | buy | ETH-USD | 17.37 | — | entry signal |
| 2026-12-24T19:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 17.37 | — | entry signal |
| 2026-12-24T19:00 | Volume breakout · 1h | sell | XRP-USD | 6.42 | -0.11 | exit signal |
| 2026-12-24T19:00 | Volume breakout · 1h | sell | BTC-USD | 6.36 | -0.09 | exit signal |
| 2026-12-24T19:00 | Donchian 20/10 · 1h | sell | ETH-USD | 3.01 | -0.11 | exit signal |
| 2026-12-24T19:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 3.01 | -0.11 | exit signal |
| 2026-12-24T19:00 | ROC + volume · 1h | buy | XRP-USD | 2.77 | — | entry signal |
| 2026-12-24T19:00 | ROC + volume · 1h | buy | BTC-USD | 2.77 | — | entry signal |
| 2026-12-24T19:00 | Heikin-Ashi · 1h | sell | BTC-USD | 2.62 | 0.00 | exit signal |
| 2026-12-24T19:00 | Ichimoku · 1h | sell | ETH-USD | 5.69 | -0.10 | exit signal |
| 2026-12-24T19:00 | Ichimoku · 1h | sell | DOGE-USD | 5.71 | -0.08 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | XRP-USD | 4.76 | 0.03 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | SOL-USD | 4.71 | -0.04 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | DOGE-USD | 4.69 | -0.07 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | BTC-USD | 4.76 | 0.01 | exit signal |
| 2026-12-24T18:55 | Volume breakout · 1h | sell | SOL-USD | 6.35 | -0.18 | stop-loss |
| 2026-12-24T18:45 | ROC + volume · 1h | sell | XRP-USD | 2.50 | 0.01 | stop-loss |
| 2026-12-24T18:45 | ROC + volume · 1h | sell | ETH-USD | 2.49 | -0.05 | stop-loss |
| 2026-12-24T18:40 | Agent (rotation) | sell | XRP-USD | 8.12 | 0.13 | selected signal exited |
| 2026-12-24T18:40 | Squeeze breakout · 1h | sell | XRP-USD | 21.59 | 0.22 | stop-loss |
| 2026-12-24T18:40 | Keltner breakout · 1h | sell | XRP-USD | 4.14 | 0.04 | stop-loss |
| 2026-12-24T18:40 | Bollinger breakout · 1h | sell | XRP-USD | 3.82 | 0.03 | stop-loss |
| 2026-12-24T18:40 | ROC + volume · 1h | sell | BTC-USD | 2.51 | 0.00 | stop-loss |
| 2026-12-24T18:35 | Volume breakout · 1h | sell | DOGE-USD | 6.39 | -0.14 | stop-loss |
| 2026-12-24T18:25 | Bollinger breakout · 1h | sell | DOGE-USD | 4.06 | -0.05 | stop-loss |
| 2026-12-24T18:20 | Agent (rotation) | sell | BTC-USD | 8.12 | 0.13 | selected signal exited |
| 2026-12-24T18:20 | Squeeze breakout · 1h | sell | BTC-USD | 17.36 | 0.27 | stop-loss |
| 2026-12-24T18:20 | Keltner breakout · 1h | sell | BTC-USD | 4.18 | 0.03 | stop-loss |
| 2026-12-24T18:20 | Bollinger breakout · 1h | sell | BTC-USD | 3.85 | 0.07 | stop-loss |
| 2026-12-24T18:20 | ROC + volume · 1h | sell | SOL-USD | 3.84 | -0.05 | stop-loss |
| 2026-12-24T18:16 | Volume breakout · 1h | sell | QQQ | 6.50 | -0.02 | target is flat |
| 2026-12-24T18:00 | Day trade: Stocks in Play ORB | sell | TECL | 24.05 | -0.12 | target is flat |
| 2026-12-24T18:00 | Heikin-Ashi · 1h | buy | GOOGL | 1.66 | — | entry |
| 2026-12-24T18:00 | Heikin-Ashi · 1h | sell | SOL-USD | 1.66 | 0.01 | exit signal |
| 2026-12-24T18:00 | Parabolic SAR · 1h | buy | AAPL | 4.03 | — | entry |
| 2026-12-24T18:00 | Parabolic SAR · 1h | sell | ETH-USD | 4.76 | 0.00 | exit signal |
| 2026-12-24T18:00 | Opening range 30m | buy | MSFT | 7.68 | — | entry signal |
| 2026-12-24T18:00 | Opening range 15m | buy | MSFT | 2.80 | — | entry signal |
| 2026-12-24T17:55 | Agent (rotation) | sell | SOL-USD | 8.04 | 0.03 | selected signal exited |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
