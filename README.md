# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-28T05:15:05.000129+00:00 · 116794 ticks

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

Today: 4695 decisions in 939 calls, $0.0658 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-28T05:15 | 0 / 2 / 3 | cash |  |
| Breezy | 2026-12-28T05:15 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-28T05:15 | 1 / 4 / 0 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.05 | 21.05 | 0 | — | 8.61 | 2.72 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.88 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 1.19 | 0.36 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.00 | 4.00 | 315 | 36.5 | 13.76 | 3.82 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.84 | 3.84 | 91 | 45.1 | 16.56 | 2.61 | -12.34 | 68 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.85 | -0.39 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.32 | 2.32 | 0 | — | 0.74 | 0.29 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.35 | 0.35 | 39 | 28.2 | 4.60 | 1.17 | -3.82 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.84 | -0.15 | 0 | — | -2.75 | -0.47 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.96 | -3.04 | 250 | 35.6 | -6.40 | -5.59 | -7.19 | 41 |
| 13 | Agent (rotation) | meta | 96.49 | -3.51 | 406 | 36.9 | 0.60 | 0.26 | -8.90 | 232 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.66 | -4.34 | 0 | — | -5.67 | -0.97 | -14.03 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.25 | -4.75 | 62 | 27.4 | -8.83 | -1.03 | -27.00 | 43 |
| 16 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.55 | -3.80 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.77 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.51 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.49 | -13.52 | 115 | 27.0 | -3.69 | -0.92 | -11.85 | 60 |
| 20 | Opening range 30m | breakout | 84.69 | -15.31 | 683 | 36.3 | -6.57 | -1.79 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.87 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.23 | -18.77 | 176 | 42.0 | 0.66 | 0.30 | -7.24 | 83 |
| 23 | Daily: Bullish score | daily | 80.82 | -19.18 | 28 | 21.4 | -9.66 | -2.42 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 80.62 | -19.38 | 158 | 22.2 | -13.03 | -4.65 | -14.07 | 55 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.95 | -20.05 | 3 | 0.0 | -5.71 | -0.40 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 373 | 40.5 | -15.34 | -3.13 | -19.96 | 197 |
| 27 | Parabolic SAR · 1h | trend | 75.83 | -24.17 | 324 | 29.0 | -24.16 | -3.97 | -31.52 | 208 |
| 28 | Opening range 15m | breakout | 73.73 | -26.27 | 887 | 34.0 | -15.72 | -4.13 | -18.78 | 655 |
| 29 | VWAP reversion · 1h | reversion | 72.89 | -27.11 | 249 | 40.6 | -21.58 | -3.75 | -22.82 | 125 |
| 30 | Keltner breakout · 1h | breakout | 71.48 | -28.52 | 219 | 29.2 | -28.02 | -5.95 | -31.95 | 172 |
| 31 | Volume breakout · 1h | breakout | 71.06 | -28.93 | 284 | 34.5 | -17.76 | -6.56 | -17.87 | 65 |
| 32 | ADX DI cross · 1h | trend | 70.99 | -29.01 | 372 | 21.8 | -30.32 | -4.52 | -36.64 | 296 |
| 33 | Ichimoku · 1h | trend | 69.60 | -30.40 | 155 | 16.1 | -19.12 | -4.33 | -22.72 | 98 |
| 34 | Bollinger breakout · 1h | breakout | 69.58 | -30.42 | 308 | 29.2 | -23.14 | -4.36 | -31.74 | 207 |
| 35 | Daily: Momentum burst | daily | 69.26 | -30.74 | 51 | 31.4 | -30.11 | -3.59 | -37.58 | 35 |
| 36 | Donchian 55/20 · 1h | breakout | 67.92 | -32.08 | 137 | 13.1 | -24.65 | -5.84 | -26.89 | 95 |
| 37 | Max aggression: 1-day momentum | meta | 66.76 | -33.24 | 49 | 30.6 | -27.86 | -0.77 | -55.29 | 35 |
| 38 | Supertrend · 1h | trend | 66.43 | -33.57 | 308 | 24.7 | -26.11 | -4.09 | -31.36 | 206 |
| 39 | RSI momentum · 1h | momentum | 66.23 | -33.77 | 274 | 19.3 | -25.90 | -4.55 | -32.09 | 183 |
| 40 | Connors RSI(2) · 1h | reversion | 65.53 | -34.47 | 356 | 38.5 | -19.45 | -8.49 | -19.54 | 121 |
| 41 | Donchian 20/10 · 1h | breakout | 64.84 | -35.16 | 269 | 23.4 | -26.70 | -4.94 | -32.25 | 190 |
| 42 | MACD zero-line · 1h | trend | 64.43 | -35.57 | 280 | 26.8 | -23.89 | -4.61 | -27.33 | 171 |
| 43 | Max aggression: 5-day momentum | meta | 64.00 | -36.00 | 38 | 34.2 | -37.90 | -1.01 | -60.88 | 22 |
| 44 | Hold BTC | benchmark | 62.13 | -37.88 | 7 | 14.3 | -39.59 | -3.88 | -49.74 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 61.84 | -38.16 | 188 | 11.2 | -23.73 | -4.88 | -27.16 | 117 |
| 46 | Stochastic reversion · 1h | reversion | 61.82 | -38.18 | 642 | 39.7 | -32.95 | -3.06 | -39.24 | 440 |
| 47 | Heikin-Ashi · 1h | trend | 61.23 | -38.77 | 803 | 25.9 | -34.54 | -5.03 | -38.19 | 612 |
| 48 | ROC + volume · 1h | momentum | 60.90 | -39.10 | 658 | 29.9 | -30.94 | -4.62 | -39.24 | 334 |
| 49 | Triple EMA stack · 1h | trend | 58.40 | -41.60 | 259 | 15.4 | -26.33 | -5.11 | -29.36 | 164 |
| 50 | EMA 9/21 cross · 1h | trend | 57.56 | -42.44 | 415 | 15.7 | -24.64 | -4.04 | -31.78 | 267 |
| 51 | OBV trend · 1h | momentum | 55.65 | -44.35 | 497 | 20.9 | -37.32 | -7.53 | -39.24 | 231 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.16 | -7.94 | -59.90 | 634 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.48 | -7.85 | -55.70 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.55 | -29.86 | -98.56 | 5347 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.27 | -24.24 | -83.40 | 1336 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.16 | -34.86 | -92.19 | 2278 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.22 | -22.24 | -88.32 | 1785 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.55 | -24.93 | -87.63 | 2154 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.70 | -21.36 | -81.70 | 1785 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.15 | -34.51 | -97.16 | 3222 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.33 | -35.16 | -95.33 | 3284 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -90.76 | -28.58 | -90.76 | 2260 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.32 | -26.35 | -78.42 | 1508 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.64 | -41.42 | -99.65 | 6009 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -44.84 | -5.76 | -51.40 | 489 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.19 | -25.72 | -90.25 | 2397 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.23 | -31.40 | -93.23 | 2984 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -46.62 | -99.69 | 5722 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.25 | -31.12 | -91.26 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.58 | -23.12 | -54.66 | 674 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.18 | -23.54 | -84.43 | 1948 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.84 | -9.08 | -58.05 | 1134 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.64 | -39.81 | -95.65 | 3094 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.29 | -3.62 | -40.74 | 209 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.91 | -5.35 | -48.24 | 473 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.98 | -41.82 | -99.00 | 4863 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.79 | -18.38 | -67.87 | 1257 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.91 | -32.16 | -92.98 | 2653 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.92 | -3.75 | -40.87 | 416 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.37 | -3.85 | -42.57 | 246 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.03 | -25.85 | -81.29 | 1605 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -43.14 | -99.64 | 6133 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.26 | -26.57 | -92.28 | 2360 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.20 | -21.46 | -86.53 | 1905 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.40 | -26.64 | -91.46 | 2075 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.05 | -37.16 | -98.08 | 3860 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.15 | -36.99 | -90.31 | 2236 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.87 | -20.96 | -65.19 | 845 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.59 | -15.16 | -61.61 | 1103 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.32 | -15.40 | -85.35 | 1748 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.08 | -38.90 | -98.09 | 4236 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -76.75 | -99.89 | 7846 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -30.88 | -3.92 | -41.91 | 179 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.11 | -5.20 | -46.74 | 251 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-28T04:00 | Stochastic reversion · 1h | buy | XRP-USD | 4.96 | — | entry signal |
| 2026-12-28T04:00 | Stochastic reversion · 1h | buy | SOL-USD | 10.36 | — | entry signal |
| 2026-12-28T04:00 | Stochastic reversion · 1h | buy | ETH-USD | 10.36 | — | entry signal |
| 2026-12-28T04:00 | Stochastic reversion · 1h | buy | DOGE-USD | 10.36 | — | entry signal |
| 2026-12-28T04:00 | Stochastic reversion · 1h | buy | BTC-USD | 10.36 | — | entry signal |
| 2026-12-28T03:00 | Connors RSI(2) · 1h | buy | ETH-USD | 16.43 | — | entry signal |
| 2026-12-28T03:00 | Connors RSI(2) · 1h | buy | BTC-USD | 16.43 | — | entry signal |
| 2026-12-28T02:50 | Connors RSI(2) · 1h | sell | BTC-USD | 16.32 | -0.34 | stop-loss |
| 2026-12-28T02:45 | Connors RSI(2) · 1h | sell | SOL-USD | 16.55 | -0.34 | stop-loss |
| 2026-12-28T02:35 | Connors RSI(2) · 1h | sell | ETH-USD | 16.57 | -0.32 | stop-loss |
| 2026-12-28T02:00 | Supertrend · 1h | sell | ETH-USD | 3.41 | -0.09 | exit signal |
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

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
