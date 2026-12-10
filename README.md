# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T09:25:05.000144+00:00 · 91389 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.95 (-25.05%)

Closed trades 317, win rate 37.5%, fees £8.09, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-10 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, TEAM 12%, HOOD 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-09)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 28.87 · VIX 20.73 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.7, LABU 5.2, AAPL 4.4, SQQQ 4.2, META 4.1, AMZN 3.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 8415 decisions in 1683 calls, $0.1179 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T09:25 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-10T09:25 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-10T09:25 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.33 | +5.13% | 14 |
| Stochastic reversion | AMZN | 2.27 | +1.11% | 13 |
| Stochastic reversion | LABU | 2.24 | +11.27% | 13 |
| Z-score reversion | PLTR | 2.24 | +2.24% | 5 |
| Stochastic reversion | PLTR | 2.10 | +3.94% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.13 | 15.13 | 0 | — | 10.92 | 3.61 | -4.89 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 114.94 | 14.94 | 33 | 57.6 | 16.29 | 2.50 | -10.74 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.90 | 4.90 | 0 | — | 5.98 | 1.33 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.48 | 2.75 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.54 | -1.46 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.79 | -3.21 | 77 | 48.1 | 4.54 | 0.90 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 11 | Hold SPY | benchmark | 95.78 | -4.22 | 0 | — | -6.71 | -1.73 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.10 | -4.73 | -6.05 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.93 | -7.07 | 205 | 32.7 | -5.65 | -7.34 | -6.06 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 52 | 25.0 | -8.10 | -1.06 | -22.19 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.72 | -8.28 | 0 | — | -10.84 | -2.26 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 91.24 | -8.76 | 325 | 32.9 | -1.88 | -0.42 | -8.52 | 232 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.35 | -4.68 | -17.31 | 1 |
| 19 | Trend pullback · 1h | trend | 86.83 | -13.17 | 129 | 22.5 | -5.14 | -4.03 | -7.16 | 22 |
| 20 | Opening range 30m | breakout | 85.57 | -14.43 | 577 | 35.0 | -3.51 | -1.05 | -10.11 | 501 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.14 | -5.07 | -15.74 | 59 |
| 23 | Daily: Bullish score | daily | 80.47 | -19.53 | 25 | 20.0 | -17.00 | -4.35 | -18.05 | 19 |
| 24 | Agent (aggressive) | meta | 79.10 | -20.90 | 145 | 38.6 | -5.74 | -1.57 | -11.99 | 94 |
| 25 | VWAP reversion · 1h | reversion | 76.49 | -23.51 | 211 | 39.8 | -22.30 | -3.94 | -25.26 | 150 |
| 26 | Opening range 15m | breakout | 75.91 | -24.09 | 754 | 32.9 | -15.60 | -4.20 | -17.40 | 666 |
| 27 | Max aggression: 5-day momentum | meta | 75.83 | -24.17 | 31 | 38.7 | -52.82 | -2.22 | -67.33 | 22 |
| 28 | Agent | meta | 74.95 | -25.05 | 317 | 37.5 | -20.98 | -4.47 | -23.45 | 216 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 73.10 | -26.90 | 3 | 0.0 | -19.84 | -2.23 | -30.16 | 1 |
| 30 | Connors RSI(2) · 1h | reversion | 72.90 | -27.09 | 276 | 39.5 | -16.76 | -6.78 | -18.01 | 72 |
| 31 | Volume breakout · 1h | breakout | 72.46 | -27.54 | 233 | 33.9 | -20.18 | -8.52 | -21.49 | 59 |
| 32 | Parabolic SAR · 1h | trend | 72.45 | -27.55 | 271 | 30.3 | -28.79 | -6.18 | -29.71 | 195 |
| 33 | Max aggression: 1-day momentum | meta | 70.81 | -29.19 | 40 | 27.5 | -56.30 | -3.44 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 70.45 | -29.55 | 324 | 21.3 | -38.00 | -6.60 | -38.46 | 304 |
| 35 | Keltner breakout · 1h | breakout | 69.48 | -30.52 | 177 | 24.9 | -29.11 | -6.58 | -29.41 | 143 |
| 36 | Ichimoku · 1h | trend | 69.33 | -30.67 | 140 | 15.0 | -28.40 | -6.99 | -28.42 | 99 |
| 37 | Donchian 55/20 · 1h | breakout | 68.55 | -31.45 | 115 | 13.0 | -33.71 | -8.33 | -33.76 | 81 |
| 38 | Daily: Momentum burst | daily | 67.50 | -32.50 | 36 | 16.7 | -34.18 | -4.57 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 65.90 | -34.10 | 259 | 21.6 | -37.41 | -6.39 | -37.77 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 64.79 | -35.21 | 255 | 25.1 | -32.56 | -8.04 | -34.19 | 195 |
| 41 | Stochastic reversion · 1h | reversion | 62.10 | -37.90 | 508 | 37.6 | -37.64 | -3.85 | -40.97 | 430 |
| 42 | MACD zero-line · 1h | trend | 61.87 | -38.13 | 237 | 21.9 | -32.10 | -7.41 | -32.63 | 190 |
| 43 | RSI momentum · 1h | momentum | 60.94 | -39.06 | 241 | 17.0 | -40.82 | -8.26 | -40.82 | 191 |
| 44 | Hold BTC | benchmark | 60.51 | -39.49 | 6 | 0.0 | -42.36 | -4.78 | -51.56 | 1 |
| 45 | Donchian 20/10 · 1h | breakout | 60.42 | -39.58 | 225 | 19.6 | -36.68 | -7.16 | -36.68 | 182 |
| 46 | EMA 20/50 cross · 1h | trend | 60.32 | -39.68 | 164 | 8.5 | -36.69 | -9.07 | -36.82 | 120 |
| 47 | Heikin-Ashi · 1h | trend | 59.13 | -40.87 | 687 | 25.2 | -43.65 | -7.55 | -44.94 | 608 |
| 48 | OBV trend · 1h | momentum | 58.34 | -41.66 | 407 | 19.4 | -41.07 | -9.55 | -41.40 | 206 |
| 49 | Triple EMA stack · 1h | trend | 57.99 | -42.01 | 214 | 14.5 | -39.76 | -9.67 | -39.81 | 149 |
| 50 | ROC + volume · 1h | momentum | 57.99 | -42.01 | 551 | 27.4 | -36.22 | -6.45 | -36.32 | 316 |
| 51 | EMA 9/21 cross · 1h | trend | 56.61 | -43.39 | 363 | 14.0 | -40.05 | -8.13 | -40.21 | 291 |
| 52 | MACD cross · 1h | trend | 55.42 | -44.58 | 583 | 22.5 | -50.64 | -8.00 | -55.55 | 497 |
| 53 | MFI reversion · 1h | reversion | 53.85 | -46.16 | 652 | 32.7 | -39.72 | -5.53 | -45.16 | 185 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.05 | -8.81 | -57.78 | 676 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.73 | -8.91 | -58.59 | 584 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -36.79 | -99.01 | 5395 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.64 | -30.21 | -83.64 | 1379 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.21 | -40.66 | -93.21 | 2329 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.87 | -26.10 | -90.88 | 1854 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.69 | -29.61 | -89.69 | 2177 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.13 | -25.44 | -86.13 | 1809 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.92 | -41.94 | -97.92 | 3344 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.90 | -41.45 | -95.90 | 3221 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.66 | -33.16 | -92.68 | 2175 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.77 | -28.06 | -78.77 | 1492 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -54.15 | -99.73 | 6248 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.76 | -31.76 | -92.76 | 2448 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.80 | -34.69 | -93.80 | 3020 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.98 | -99.78 | 5887 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.42 | -36.13 | -92.42 | 2137 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.15 | -18.43 | -50.15 | 654 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.45 | -22.24 | -81.45 | 1739 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.15 | -11.62 | -60.17 | 1143 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.76 | -46.35 | -96.77 | 3063 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.83 | -3.59 | -37.94 | 194 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.47 | -6.71 | -49.86 | 489 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -52.95 | -99.19 | 5090 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.02 | -21.22 | -70.02 | 1201 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.97 | -37.41 | -93.97 | 2630 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.13 | -4.20 | -47.98 | 260 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.83 | -4.51 | -42.79 | 438 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.71 | -28.15 | -82.71 | 1573 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -58.76 | -99.75 | 6390 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.76 | -29.19 | -92.77 | 2503 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.78 | -21.32 | -85.78 | 2037 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.84 | -28.81 | -91.87 | 2121 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -47.21 | -98.35 | 4009 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.58 | -41.23 | -90.60 | 2200 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.02 | -26.55 | -66.11 | 759 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.01 | -19.68 | -68.08 | 1094 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.19 | -16.63 | -86.34 | 1813 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -47.79 | -98.28 | 4391 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -84.35 | -99.91 | 7979 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.86 | -5.18 | -48.47 | 293 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T09:10 | VWAP reversion · 1h | sell | BTC-USD | 18.50 | -0.61 | stop-loss |
| 2026-12-10T09:00 | Donchian 20/10 · 1h | sell | XRP-USD | 10.06 | -0.17 | exit signal |
| 2026-12-10T09:00 | Donchian 20/10 · 1h | sell | ETH-USD | 9.97 | -0.24 | exit signal |
| 2026-12-10T09:00 | OBV trend · 1h | sell | XRP-USD | 14.40 | -0.36 | exit signal |
| 2026-12-10T09:00 | OBV trend · 1h | sell | DOGE-USD | 14.40 | -0.36 | exit signal |
| 2026-12-10T09:00 | RSI momentum · 1h | sell | XRP-USD | 12.04 | -0.20 | exit signal |
| 2026-12-10T09:00 | RSI momentum · 1h | sell | ETH-USD | 12.05 | -0.29 | exit signal |
| 2026-12-10T09:00 | Ichimoku · 1h | sell | XRP-USD | 17.09 | -0.43 | exit signal |
| 2026-12-10T09:00 | Ichimoku · 1h | sell | ETH-USD | 17.02 | -0.49 | exit signal |
| 2026-12-10T09:00 | Supertrend · 1h | sell | SOL-USD | 5.90 | -0.11 | exit signal |
| 2026-12-10T09:00 | Supertrend · 1h | sell | ETH-USD | 4.90 | -0.26 | exit signal |
| 2026-12-10T09:00 | Triple EMA stack · 1h | sell | ETH-USD | 14.36 | -0.37 | exit signal |
| 2026-12-10T09:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 7.97 | -0.21 | exit signal |
| 2026-12-10T08:15 | EMA 20/50 cross · 1h | buy | XRP-USD | 3.27 | — | rebalance up |
| 2026-12-10T08:15 | EMA 20/50 cross · 1h | buy | ETH-USD | 3.36 | — | rebalance up |
| 2026-12-10T08:15 | EMA 20/50 cross · 1h | sell | SOL-USD | 7.41 | -0.27 | stop-loss |
| 2026-12-10T08:10 | Donchian 55/20 · 1h | sell | BTC-USD | 17.03 | -0.54 | stop-loss |
| 2026-12-10T08:00 | Donchian 20/10 · 1h | sell | BTC-USD | 10.01 | -0.07 | exit signal |
| 2026-12-10T07:00 | VWAP reversion · 1h | buy | BTC-USD | 19.11 | — | entry signal |
| 2026-12-10T07:00 | OBV trend · 1h | buy | DOGE-USD | 14.77 | — | entry signal |
| 2026-12-10T06:00 | RSI momentum · 1h | buy | XRP-USD | 3.33 | — | rebalance up |
| 2026-12-10T06:00 | RSI momentum · 1h | buy | ETH-USD | 3.47 | — | rebalance up |
| 2026-12-10T06:00 | RSI momentum · 1h | sell | BTC-USD | 8.61 | -0.23 | exit signal |
| 2026-12-10T06:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 3.28 | — | rebalance up |
| 2026-12-10T06:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 2.95 | — | rebalance up |
| 2026-12-10T06:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 5.09 | -0.14 | exit signal |
| 2026-12-10T06:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 5.46 | 0.11 | exit signal |
| 2026-12-10T05:00 | OBV trend · 1h | buy | XRP-USD | 14.76 | — | entry signal |
| 2026-12-10T05:00 | Ichimoku · 1h | buy | XRP-USD | 17.52 | — | entry signal |
| 2026-12-10T05:00 | Triple EMA stack · 1h | buy | XRP-USD | 4.74 | — | rebalance up |
| 2026-12-10T05:00 | Triple EMA stack · 1h | buy | ETH-USD | 4.92 | — | rebalance up |
| 2026-12-10T05:00 | Triple EMA stack · 1h | sell | SOL-USD | 11.72 | -0.17 | exit signal |
| 2026-12-10T05:00 | Triple EMA stack · 1h | sell | BTC-USD | 11.61 | 0.17 | exit signal |
| 2026-12-10T03:00 | Stochastic reversion · 1h | buy | DOGE-USD | 1.26 | — | entry signal |
| 2026-12-10T02:00 | Donchian 20/10 · 1h | buy | XRP-USD | 3.34 | — | rebalance up |
| 2026-12-10T02:00 | Donchian 20/10 · 1h | buy | ETH-USD | 3.33 | — | rebalance up |
| 2026-12-10T02:00 | Donchian 20/10 · 1h | buy | BTC-USD | 3.31 | — | rebalance up |
| 2026-12-10T02:00 | Donchian 20/10 · 1h | sell | SOL-USD | 6.66 | -0.23 | exit signal |
| 2026-12-10T02:00 | OBV trend · 1h | sell | ETH-USD | 11.52 | -0.20 | exit signal |
| 2026-12-10T02:00 | OBV trend · 1h | sell | DOGE-USD | 11.76 | -0.18 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 09:25:05.000144+00:00 -> 2026-12-10 09:35:05.000144+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
