# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T15:06:05.000125+00:00 · 84189 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.65 (-23.35%)

Closed trades 285, win rate 36.8%, fees £7.53, max drawdown -26.28%.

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

Today: 14628 decisions in 2427 calls, $0.1980 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T15:06 | 2 / 5 / 23 | cash |  |
| Breezy | 2026-12-04T15:06 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-04T15:06 | 2 / 21 / 7 | cash |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.97 | 20.97 | 30 | 63.3 | 24.68 | 3.67 | -7.40 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.16 | 17.16 | 0 | — | 14.87 | 4.96 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.55 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.12 | 4.12 | 0 | — | 3.70 | 1.08 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 101.59 | 1.59 | 71 | 46.5 | 8.54 | 1.67 | -16.12 | 64 |
| 6 | Gap and go | momentum | 100.41 | 0.41 | 255 | 32.2 | 7.66 | 2.47 | -4.07 | 207 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.13 | 0.13 | 0 | — | 1.62 | 0.48 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Hold SPY | benchmark | 96.98 | -3.02 | 0 | — | -5.35 | -1.31 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.23 | -6.05 | 26 |
| 12 | Agent (rotation) | meta | 96.38 | -3.62 | 288 | 34.7 | 2.85 | 0.98 | -4.98 | 203 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -3.16 | -2.80 | -4.55 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.57 | -6.43 | 0 | — | -9.30 | -1.91 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.16 | -9.84 | 547 | 36.4 | -0.81 | -0.15 | -10.32 | 534 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.38 | -10.76 | 20 |
| 19 | Trend pullback · 1h | trend | 87.42 | -12.58 | 127 | 22.8 | -5.37 | -4.04 | -7.12 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 22 | Daily: Bullish score | daily | 83.13 | -16.87 | 24 | 20.8 | -18.24 | -4.36 | -19.02 | 17 |
| 23 | VWAP reversion · 1h | reversion | 81.94 | -18.06 | 199 | 40.2 | -17.63 | -3.50 | -20.11 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.34 | -5.76 | -15.96 | 62 |
| 25 | Opening range 15m | breakout | 80.22 | -19.78 | 713 | 33.9 | -12.85 | -3.40 | -19.41 | 692 |
| 26 | Agent (aggressive) | meta | 79.13 | -20.87 | 130 | 36.9 | -12.58 | -3.06 | -16.94 | 93 |
| 27 | Max aggression: 5-day momentum ⏸ | meta | 78.03 | -21.97 | 30 | 40.0 | -48.54 | -1.88 | -67.33 | 21 |
| 28 | Agent | meta | 76.65 | -23.35 | 285 | 36.8 | -23.77 | -5.07 | -26.29 | 213 |
| 29 | Parabolic SAR · 1h | trend | 75.55 | -24.45 | 251 | 30.7 | -27.27 | -5.90 | -27.27 | 181 |
| 30 | Connors RSI(2) · 1h | reversion | 74.45 | -25.55 | 266 | 39.5 | -15.65 | -7.05 | -15.84 | 68 |
| 31 | Max aggression: 1-day momentum ⏸ | meta | 74.24 | -25.76 | 38 | 28.9 | -51.77 | -2.94 | -63.62 | 36 |
| 32 | Volume breakout · 1h | breakout | 74.22 | -25.78 | 224 | 34.4 | -17.79 | -7.73 | -20.33 | 61 |
| 33 | Keltner breakout · 1h | breakout | 74.11 | -25.89 | 163 | 25.2 | -24.79 | -5.66 | -25.07 | 139 |
| 34 | Copy: Cathie Wood (ARKK) | copy | 73.75 | -26.25 | 3 | 0.0 | -20.75 | -2.36 | -33.66 | 1 |
| 35 | Ichimoku · 1h | trend | 73.67 | -26.33 | 128 | 15.6 | -25.41 | -6.27 | -26.29 | 94 |
| 36 | Donchian 55/20 · 1h | breakout | 73.15 | -26.85 | 104 | 11.5 | -29.92 | -7.78 | -29.92 | 78 |
| 37 | Daily: Momentum burst | daily | 72.34 | -27.66 | 32 | 18.8 | -30.47 | -4.02 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 72.13 | -27.87 | 296 | 20.9 | -38.88 | -7.00 | -40.29 | 291 |
| 39 | Supertrend · 1h | trend | 67.97 | -32.03 | 235 | 19.1 | -37.54 | -6.76 | -38.37 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 65.40 | -34.60 | 236 | 24.6 | -34.28 | -8.84 | -34.62 | 191 |
| 41 | RSI momentum · 1h | momentum | 64.59 | -35.41 | 214 | 15.4 | -40.53 | -8.44 | -40.54 | 183 |
| 42 | OBV trend · 1h | momentum | 64.51 | -35.49 | 359 | 19.2 | -37.15 | -8.99 | -37.21 | 192 |
| 43 | EMA 20/50 cross · 1h | trend | 63.02 | -36.98 | 147 | 9.5 | -35.94 | -9.86 | -35.94 | 114 |
| 44 | Donchian 20/10 · 1h | breakout | 62.49 | -37.52 | 202 | 17.3 | -39.01 | -8.16 | -40.14 | 186 |
| 45 | MACD zero-line · 1h | trend | 62.48 | -37.52 | 222 | 20.7 | -34.89 | -8.55 | -35.09 | 185 |
| 46 | Stochastic reversion · 1h | reversion | 62.24 | -37.76 | 461 | 38.8 | -40.22 | -4.38 | -42.88 | 434 |
| 47 | Triple EMA stack · 1h | trend | 61.99 | -38.01 | 190 | 14.2 | -36.19 | -8.40 | -36.19 | 144 |
| 48 | ROC + volume · 1h | momentum | 61.11 | -38.89 | 515 | 27.8 | -35.18 | -6.21 | -35.90 | 310 |
| 49 | Hold BTC | benchmark | 60.92 | -39.08 | 4 | 0.0 | -39.78 | -6.40 | -42.40 | 1 |
| 50 | Heikin-Ashi · 1h | trend | 59.51 | -40.49 | 634 | 23.8 | -44.94 | -8.19 | -45.37 | 604 |
| 51 | EMA 9/21 cross · 1h | trend | 59.28 | -40.72 | 335 | 12.5 | -41.09 | -8.63 | -41.94 | 296 |
| 52 | MFI reversion · 1h | reversion | 56.12 | -43.88 | 601 | 32.1 | -44.10 | -6.02 | -44.10 | 196 |
| 53 | MACD cross · 1h | trend | 54.74 | -45.26 | 548 | 22.3 | -54.40 | -9.84 | -54.47 | 488 |
| 54 | CCI reversion · 1h | reversion | 52.49 | -47.51 | 511 | 39.1 | -49.30 | -7.86 | -52.27 | 502 |
| 55 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.85 | -9.28 | -57.10 | 696 |
| 56 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.42 | -9.75 | -58.73 | 590 |
| 57 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -40.43 | -98.94 | 5345 |
| 58 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.73 | -31.10 | -82.82 | 1362 |
| 59 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.02 | -41.15 | -93.02 | 2319 |
| 60 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.12 | -29.07 | -90.13 | 1864 |
| 61 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.25 | -30.38 | -89.25 | 2192 |
| 62 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.72 | -24.16 | -85.72 | 1816 |
| 63 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.86 | -43.81 | -97.86 | 3328 |
| 64 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -42.11 | -95.92 | 3259 |
| 65 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.01 | -33.13 | -92.04 | 2129 |
| 66 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.13 | -27.28 | -78.27 | 1489 |
| 67 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -58.37 | -99.73 | 6216 |
| 68 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.17 | -32.32 | -92.19 | 2444 |
| 69 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.44 | -33.97 | -93.44 | 3007 |
| 70 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.41 | -99.78 | 5939 |
| 71 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.34 | -37.13 | -92.34 | 2164 |
| 72 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.14 | -18.31 | -49.14 | 651 |
| 73 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.94 | -21.77 | -77.99 | 1626 |
| 74 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.75 | -11.94 | -59.36 | 1145 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.99 | -47.78 | -96.99 | 3141 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -20.64 | -2.57 | -23.23 | 252 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -60.55 | -99.17 | 5060 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.92 | -21.74 | -68.92 | 1186 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.83 | -38.94 | -93.83 | 2642 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.00 | -4.97 | -42.10 | 438 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.91 | -5.69 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.52 | -28.10 | -81.52 | 1601 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -68.48 | -99.75 | 6377 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.51 | -32.44 | -92.51 | 2496 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.36 | -20.28 | -85.60 | 2020 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.37 | -32.36 | -92.40 | 2150 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.29 | -49.03 | -98.29 | 4018 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.87 | -43.68 | -89.87 | 2187 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.89 | -27.44 | -65.89 | 756 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.11 | -22.27 | -69.19 | 1125 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.97 | -20.47 | -85.97 | 1819 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -51.42 | -98.23 | 4362 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.17 | -99.92 | 8089 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -47.30 | -6.61 | -53.79 | 303 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T15:05 | MFI reversion · 1h | sell | MSTR | 13.85 | -0.37 | stop-loss |
| 2026-12-04T15:05 | Stochastic reversion · 1h | sell | MSTR | 4.14 | -0.13 | stop-loss |
| 2026-12-04T15:00 | Heikin-Ashi · 1h | sell | ETH-USD | 14.68 | -0.26 | exit signal |
| 2026-12-04T15:00 | ADX DI cross · 1h | buy | TQQQ | 5.69 | — | rebalance up |
| 2026-12-04T15:00 | ADX DI cross · 1h | buy | PLTR | 5.30 | — | rebalance up |
| 2026-12-04T15:00 | ADX DI cross · 1h | buy | LABU | 4.96 | — | rebalance up |
| 2026-12-04T15:00 | ADX DI cross · 1h | buy | AMZN | 5.24 | — | rebalance up |
| 2026-12-04T15:00 | ADX DI cross · 1h | buy | AMD | 5.87 | — | rebalance up |
| 2026-12-04T15:00 | ADX DI cross · 1h | sell | ETH-USD | 8.73 | -0.16 | exit signal |
| 2026-12-04T14:55 | MFI reversion · 1h | buy | MSTR | 2.85 | — | rebalance up |
| 2026-12-04T14:55 | MFI reversion · 1h | buy | BITX | 2.89 | — | rebalance up |
| 2026-12-04T14:55 | MFI reversion · 1h | sell | COIN | 11.08 | -0.29 | target is flat |
| 2026-12-04T14:50 | Keltner breakout · 1h | sell | PLTR | 18.38 | 0.23 | stop-loss |
| 2026-12-04T14:50 | Donchian 55/20 · 1h | buy | TSLA | 4.02 | — | rebalance up |
| 2026-12-04T14:50 | Donchian 55/20 · 1h | buy | PLTR | 3.72 | — | rebalance up |
| 2026-12-04T14:50 | Donchian 55/20 · 1h | buy | IWM | 3.87 | — | rebalance up |
| 2026-12-04T14:50 | Donchian 55/20 · 1h | sell | GOOGL | 7.72 | -0.23 | stop-loss |
| 2026-12-04T14:50 | OBV trend · 1h | sell | AMD | 5.18 | -0.39 | stop-loss |
| 2026-12-04T14:50 | VWAP momentum · 1h | sell | UPRO | 4.55 | -0.15 | Kill switch: down 50% from peak |
| 2026-12-04T14:50 | VWAP momentum · 1h | sell | TNA | 4.73 | 0.05 | Kill switch: down 50% from peak |
| 2026-12-04T14:50 | VWAP momentum · 1h | sell | SPY | 4.21 | -0.03 | Kill switch: down 50% from peak |
| 2026-12-04T14:50 | VWAP momentum · 1h | sell | QQQ | 5.02 | -0.03 | Kill switch: down 50% from peak |
| 2026-12-04T14:50 | VWAP momentum · 1h | sell | LABU | 4.76 | 0.05 | Kill switch: down 50% from peak |
| 2026-12-04T14:50 | VWAP momentum · 1h | sell | IWM | 4.67 | 0.00 | Kill switch: down 50% from peak |
| 2026-12-04T14:50 | VWAP momentum · 1h | sell | GOOGL | 4.65 | -0.06 | Kill switch: down 50% from peak |
| 2026-12-04T14:50 | VWAP momentum · 1h | sell | ETH-USD | 4.99 | -0.09 | Kill switch: down 50% from peak |
| 2026-12-04T14:50 | VWAP momentum · 1h | sell | BTC-USD | 3.62 | -0.10 | Kill switch: down 50% from peak |
| 2026-12-04T14:50 | VWAP momentum · 1h | sell | AMZN | 4.63 | -0.07 | Kill switch: down 50% from peak |
| 2026-12-04T14:50 | VWAP momentum · 1h | sell | AAPL | 4.29 | -0.03 | Kill switch: down 50% from peak |
| 2026-12-04T14:50 | Trend pullback · 1h | sell | TSLA | 21.47 | -0.68 | stop-loss |
| 2026-12-04T14:50 | ADX DI cross · 1h | sell | UPRO | 9.05 | -0.32 | stop-loss |
| 2026-12-04T14:50 | ADX DI cross · 1h | sell | SPY | 9.28 | -0.11 | stop-loss |
| 2026-12-04T14:50 | Parabolic SAR · 1h | sell | UPRO | 18.72 | -0.52 | stop-loss |
| 2026-12-04T14:50 | Parabolic SAR · 1h | sell | TSLA | 18.78 | -0.53 | stop-loss |
| 2026-12-04T14:50 | Parabolic SAR · 1h | sell | SPY | 19.00 | -0.19 | stop-loss |
| 2026-12-04T14:50 | Triple EMA stack · 1h | sell | AMD | 5.28 | -0.50 | stop-loss |
| 2026-12-04T14:50 | EMA 20/50 cross · 1h | buy | TQQQ | 3.34 | — | rebalance up |
| 2026-12-04T14:50 | EMA 20/50 cross · 1h | sell | AMD | 4.11 | -0.18 | stop-loss |
| 2026-12-04T14:50 | Opening range 15m | buy | SQQQ | 20.06 | — | entry signal |
| 2026-12-04T14:50 | Gap and go | buy | SQQQ | 25.11 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 15:06:05.000125+00:00 -> 2026-12-04 15:16:05.000125+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 15:06:05.000125+00:00 -> 2026-12-04 15:16:05.000125+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
