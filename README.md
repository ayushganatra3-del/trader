# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T17:05:05.000111+00:00 · 84278 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.76 (-23.24%)

Closed trades 288, win rate 37.5%, fees £7.57, max drawdown -26.28%.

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

Today: 22653 decisions in 2694 calls, $0.2919 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T17:05 | 0 / 13 / 17 | cash |  |
| Breezy | 2026-12-04T17:05 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-04T17:05 | 1 / 23 / 6 | cash |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 118.46 | 18.46 | 30 | 63.3 | 22.12 | 3.30 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.32 | 17.32 | 0 | — | 15.15 | 5.02 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.00 | 4.00 | 0 | — | 3.68 | 1.08 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 100.83 | 0.83 | 71 | 46.5 | 7.79 | 1.52 | -16.12 | 64 |
| 6 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 7.37 | 2.38 | -4.07 | 207 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.03 | 0.03 | 0 | — | 1.62 | 0.48 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Hold SPY | benchmark | 96.95 | -3.05 | 0 | — | -5.29 | -1.30 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 12 | Agent (rotation) | meta | 96.32 | -3.68 | 289 | 34.6 | 2.85 | 0.97 | -4.98 | 204 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -3.16 | -2.80 | -4.55 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.95 | -7.05 | 0 | — | -9.81 | -2.02 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.68 | -10.32 | 548 | 36.3 | -1.34 | -0.31 | -10.32 | 535 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.38 | -10.76 | 20 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.33 | -16.67 | 24 | 20.8 | -18.03 | -4.31 | -19.03 | 17 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 23 | VWAP reversion · 1h | reversion | 81.63 | -18.37 | 199 | 40.2 | -17.92 | -3.57 | -20.11 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 80.85 | -19.15 | 89 | 19.1 | -15.83 | -5.97 | -15.85 | 62 |
| 25 | Opening range 15m | breakout | 79.99 | -20.01 | 713 | 33.9 | -13.07 | -3.46 | -19.41 | 692 |
| 26 | Agent (aggressive) | meta | 79.34 | -20.66 | 131 | 37.4 | -12.34 | -2.99 | -16.94 | 94 |
| 27 | Max aggression: 5-day momentum ⏸ | meta | 78.03 | -21.97 | 30 | 40.0 | -47.99 | -1.85 | -67.33 | 21 |
| 28 | Agent | meta | 76.76 | -23.24 | 288 | 37.5 | -23.52 | -5.00 | -26.29 | 216 |
| 29 | Parabolic SAR · 1h | trend | 75.91 | -24.09 | 251 | 30.7 | -26.93 | -5.91 | -27.33 | 186 |
| 30 | Connors RSI(2) · 1h | reversion | 74.34 | -25.66 | 268 | 39.2 | -15.73 | -7.09 | -16.17 | 70 |
| 31 | Keltner breakout · 1h | breakout | 74.29 | -25.71 | 163 | 25.2 | -24.64 | -5.66 | -25.40 | 139 |
| 32 | Max aggression: 1-day momentum ⏸ | meta | 74.24 | -25.76 | 38 | 28.9 | -51.25 | -2.90 | -63.62 | 36 |
| 33 | Volume breakout · 1h | breakout | 74.07 | -25.93 | 224 | 34.4 | -17.92 | -7.80 | -20.33 | 62 |
| 34 | Ichimoku · 1h | trend | 73.79 | -26.21 | 129 | 15.5 | -25.25 | -6.22 | -26.29 | 94 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.59 | -26.41 | 3 | 0.0 | -20.84 | -2.37 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 73.46 | -26.54 | 105 | 12.4 | -29.58 | -7.76 | -30.36 | 78 |
| 37 | Daily: Momentum burst | daily | 73.12 | -26.88 | 32 | 18.8 | -29.64 | -3.91 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.74 | -28.26 | 300 | 21.3 | -39.00 | -7.00 | -40.14 | 292 |
| 39 | Supertrend · 1h | trend | 67.75 | -32.25 | 244 | 20.9 | -37.73 | -6.77 | -38.37 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.25 | -34.75 | 236 | 24.6 | -34.39 | -8.83 | -34.86 | 192 |
| 41 | RSI momentum · 1h | momentum | 64.87 | -35.13 | 223 | 16.6 | -40.34 | -8.44 | -41.07 | 183 |
| 42 | OBV trend · 1h | momentum | 64.32 | -35.68 | 368 | 19.6 | -37.14 | -8.92 | -37.48 | 193 |
| 43 | EMA 20/50 cross · 1h | trend | 63.03 | -36.97 | 148 | 9.5 | -35.66 | -9.80 | -36.20 | 113 |
| 44 | MACD zero-line · 1h | trend | 62.41 | -37.59 | 223 | 20.6 | -34.96 | -8.57 | -35.10 | 185 |
| 45 | Donchian 20/10 · 1h | breakout | 62.34 | -37.66 | 208 | 17.8 | -39.13 | -8.16 | -40.16 | 187 |
| 46 | Triple EMA stack · 1h | trend | 62.15 | -37.85 | 194 | 13.9 | -35.73 | -8.35 | -36.36 | 143 |
| 47 | Stochastic reversion · 1h | reversion | 61.65 | -38.35 | 462 | 38.7 | -40.75 | -4.44 | -42.88 | 435 |
| 48 | ROC + volume · 1h ⏸ | momentum | 60.73 | -39.27 | 517 | 27.9 | -35.35 | -6.28 | -36.02 | 309 |
| 49 | Hold BTC | benchmark | 59.96 | -40.04 | 4 | 0.0 | -40.80 | -6.51 | -42.40 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 59.70 | -40.30 | 339 | 12.7 | -40.41 | -8.61 | -41.95 | 296 |
| 51 | Heikin-Ashi · 1h | trend | 59.46 | -40.54 | 634 | 23.8 | -44.98 | -8.20 | -45.41 | 605 |
| 52 | MFI reversion · 1h | reversion | 55.29 | -44.71 | 602 | 32.2 | -44.20 | -6.13 | -44.20 | 196 |
| 53 | MACD cross · 1h | trend | 54.19 | -45.81 | 551 | 22.1 | -55.03 | -9.86 | -55.03 | 490 |
| 54 | CCI reversion · 1h | reversion | 52.07 | -47.93 | 512 | 39.3 | -49.75 | -7.95 | -52.27 | 504 |
| 55 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.37 | -9.39 | -57.19 | 697 |
| 56 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.57 | -9.75 | -58.93 | 597 |
| 57 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -40.29 | -98.92 | 5349 |
| 58 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.68 | -31.09 | -82.83 | 1361 |
| 59 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.97 | -41.09 | -93.00 | 2322 |
| 60 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.12 | -29.07 | -90.13 | 1864 |
| 61 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.24 | -30.37 | -89.24 | 2191 |
| 62 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.80 | -24.41 | -85.83 | 1822 |
| 63 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.85 | -43.80 | -97.86 | 3339 |
| 64 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.91 | -42.16 | -95.94 | 3259 |
| 65 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.01 | -33.05 | -92.03 | 2137 |
| 66 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.07 | -27.38 | -78.16 | 1492 |
| 67 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -58.36 | -99.73 | 6241 |
| 68 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.11 | -32.32 | -92.13 | 2453 |
| 69 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.37 | -33.75 | -93.40 | 3005 |
| 70 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.41 | -99.78 | 5969 |
| 71 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.34 | -37.13 | -92.34 | 2165 |
| 72 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.07 | -18.35 | -49.07 | 651 |
| 73 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.02 | -21.58 | -78.07 | 1631 |
| 74 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.54 | -11.94 | -60.38 | 1148 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.97 | -47.78 | -96.98 | 3142 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -19.62 | -2.24 | -24.87 | 242 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -60.49 | -99.17 | 5081 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.71 | -21.74 | -68.71 | 1183 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.76 | -38.93 | -93.80 | 2652 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.62 | -5.04 | -42.11 | 443 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.47 | -5.74 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.53 | -28.00 | -81.53 | 1600 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -68.63 | -99.75 | 6402 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.52 | -32.42 | -92.60 | 2513 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.42 | -20.34 | -85.60 | 2037 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.47 | -32.84 | -92.47 | 2157 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -49.46 | -98.32 | 4031 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.95 | -43.54 | -89.98 | 2207 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.91 | -27.45 | -65.91 | 760 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.20 | -22.36 | -69.21 | 1125 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.38 | -20.41 | -86.38 | 1834 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -51.56 | -98.25 | 4382 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.07 | -99.92 | 8110 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -47.72 | -6.67 | -53.79 | 303 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T17:00 | MACD cross · 1h | sell | DOGE-USD | 13.61 | -0.26 | exit signal |
| 2026-12-04T16:56 | Agent (rotation) | sell | SQQQ | 7.79 | -0.17 | selected signal exited |
| 2026-12-04T16:56 | Opening range 30m | sell | SQQQ | 22.06 | -0.48 | stop-loss |
| 2026-12-04T16:56 | Gap and go | sell | SQQQ | 24.78 | -0.32 | stop-loss |
| 2026-12-04T16:50 | Agent (aggressive) | sell | TNA | 39.77 | 0.21 | selected signal exited |
| 2026-12-04T16:50 | Agent | sell | TNA | 15.41 | 0.08 | selected signal exited |
| 2026-12-04T16:50 | Agent | sell | IWM | 15.34 | 0.02 | selected signal exited |
| 2026-12-04T16:45 | OBV trend · 1h | buy | LABU | 16.06 | — | entry |
| 2026-12-04T16:41 | OBV trend · 1h | sell | QQQ | 16.09 | 0.05 | target is flat |
| 2026-12-04T16:35 | MFI reversion · 1h | buy | COIN | 5.31 | — | entry |
| 2026-12-04T16:35 | MFI reversion · 1h | sell | DOGE-USD | 2.77 | -0.07 | rebalance down |
| 2026-12-04T16:30 | CCI reversion · 1h | buy | BITX | 5.25 | — | entry signal |
| 2026-12-04T16:30 | Stochastic reversion · 1h | buy | AMZN | 6.19 | — | entry signal |
| 2026-12-04T16:30 | OBV trend · 1h | buy | META | 16.00 | — | entry signal |
| 2026-12-04T16:30 | Heikin-Ashi · 1h | buy | SQQQ | 14.88 | — | entry signal |
| 2026-12-04T16:30 | Triple EMA stack · 1h | buy | TSLA | 3.50 | — | rebalance up |
| 2026-12-04T16:30 | Triple EMA stack · 1h | buy | TNA | 5.07 | — | rebalance up |
| 2026-12-04T16:30 | Triple EMA stack · 1h | buy | QQQ | 3.55 | — | rebalance up |
| 2026-12-04T16:30 | Triple EMA stack · 1h | sell | UPRO | 8.87 | -0.08 | exit signal |
| 2026-12-04T16:30 | EMA 9/21 cross · 1h | buy | TQQQ | 3.22 | — | rebalance up |
| 2026-12-04T16:30 | EMA 9/21 cross · 1h | buy | SOXL | 3.07 | — | rebalance up |
| 2026-12-04T16:30 | EMA 9/21 cross · 1h | sell | UPRO | 3.68 | -0.03 | exit signal |
| 2026-12-04T16:30 | EMA 9/21 cross · 1h | sell | SPY | 3.00 | 0.04 | exit signal |
| 2026-12-04T16:25 | MFI reversion · 1h | buy | MSTR | 8.67 | — | rebalance up |
| 2026-12-04T16:25 | MFI reversion · 1h | sell | COIN | 11.20 | 0.11 | target is flat |
| 2026-12-04T16:20 | MFI reversion · 1h | buy | MSTR | 5.31 | — | entry |
| 2026-12-04T16:20 | MFI reversion · 1h | sell | COIN | 2.88 | 0.03 | rebalance down |
| 2026-12-04T16:10 | OBV trend · 1h | buy | QQQ | 16.04 | — | entry |
| 2026-12-04T16:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | SQQQ | 107.41 | -0.11 | target is flat |
| 2026-12-04T16:00 | Agent | sell | LABU | 15.37 | 0.02 | selected signal exited |
| 2026-12-04T16:00 | MACD cross · 1h | sell | XRP-USD | 13.55 | -0.40 | exit signal |
| 2026-12-04T15:55 | Agent | buy | LABU | 15.34 | — | following Stochastic reversion |
| 2026-12-04T15:40 | OBV trend · 1h | sell | QQQ | 16.03 | -0.03 | target is flat |
| 2026-12-04T15:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | SQQQ | 107.52 | — | entry |
| 2026-12-04T15:30 | MFI reversion · 1h | buy | COIN | 13.94 | — | entry |
| 2026-12-04T15:30 | CCI reversion · 1h | buy | META | 10.45 | — | entry signal |
| 2026-12-04T15:30 | CCI reversion · 1h | sell | SQQQ | 10.91 | 0.55 | exit signal |
| 2026-12-04T15:30 | Connors RSI(2) · 1h | buy | TSLA | 18.52 | — | entry signal |
| 2026-12-04T15:30 | Connors RSI(2) · 1h | buy | PLTR | 18.52 | — | entry signal |
| 2026-12-04T15:30 | Connors RSI(2) · 1h | sell | META | 18.59 | -0.04 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 17:05:05.000111+00:00 -> 2026-12-04 17:15:05.000111+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 17:05:05.000111+00:00 -> 2026-12-04 17:15:05.000111+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
