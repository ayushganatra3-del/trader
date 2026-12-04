# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T15:35:05.000140+00:00 · 84210 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.57 (-23.43%)

Closed trades 285, win rate 36.8%, fees £7.54, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.30 | -0.03 |
| TNA | 15.27 | -0.06 |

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

Today: 16536 decisions in 2490 calls, $0.2204 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T15:35 | 2 / 8 / 20 | cash |  |
| Breezy | 2026-12-04T15:35 | 0 / 22 / 8 | cash |  |
| Boozy | 2026-12-04T15:35 | 4 / 24 / 2 | COIN 52% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.67 | 20.67 | 30 | 63.3 | 24.37 | 3.63 | -7.40 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 118.09 | 18.09 | 0 | — | 15.88 | 5.17 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.61 | 7.61 | 44 | 43.2 | 2.28 | 0.56 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.68 | 3.68 | 0 | — | 3.35 | 0.99 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.59 | 0.59 | 255 | 32.2 | 7.87 | 2.53 | -4.07 | 207 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.04 | 0.04 | 0 | — | 1.62 | 0.48 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Copy: Insider buying | copy | 99.74 | -0.26 | 71 | 46.5 | 6.43 | 1.27 | -16.12 | 64 |
| 10 | Hold SPY | benchmark | 96.68 | -3.32 | 0 | — | -5.57 | -1.37 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.23 | -6.05 | 26 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.46 | -4.54 | 288 | 34.7 | 1.91 | 0.67 | -4.98 | 204 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -3.16 | -2.80 | -4.55 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.92 | -7.08 | 0 | — | -9.85 | -2.03 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.11 | -9.89 | 547 | 36.4 | -0.88 | -0.17 | -10.32 | 535 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.38 | -10.76 | 20 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 22 | Daily: Bullish score | daily | 83.10 | -16.90 | 24 | 20.8 | -18.26 | -4.36 | -19.03 | 17 |
| 23 | VWAP reversion · 1h | reversion | 81.72 | -18.28 | 199 | 40.2 | -17.84 | -3.55 | -20.11 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 81.22 | -18.78 | 89 | 19.1 | -15.44 | -5.80 | -15.70 | 62 |
| 25 | Opening range 15m | breakout | 80.36 | -19.64 | 713 | 33.9 | -12.67 | -3.34 | -19.41 | 692 |
| 26 | Agent (aggressive) | meta | 78.99 | -21.01 | 130 | 36.9 | -12.73 | -3.10 | -16.94 | 94 |
| 27 | Max aggression: 5-day momentum ⏸ | meta | 78.03 | -21.97 | 30 | 40.0 | -49.17 | -1.91 | -67.33 | 21 |
| 28 | Agent | meta | 76.57 | -23.43 | 285 | 36.8 | -23.85 | -5.09 | -26.29 | 215 |
| 29 | Parabolic SAR · 1h | trend | 75.51 | -24.49 | 251 | 30.7 | -27.31 | -5.90 | -27.31 | 186 |
| 30 | Max aggression: 1-day momentum ⏸ | meta | 74.24 | -25.76 | 38 | 28.9 | -52.35 | -2.99 | -63.62 | 36 |
| 31 | Volume breakout · 1h | breakout | 74.00 | -26.00 | 224 | 34.4 | -18.02 | -7.86 | -20.33 | 62 |
| 32 | Connors RSI(2) · 1h | reversion | 73.96 | -26.04 | 268 | 39.2 | -16.17 | -7.30 | -16.17 | 70 |
| 33 | Keltner breakout · 1h | breakout | 73.87 | -26.13 | 163 | 25.2 | -24.97 | -5.65 | -25.28 | 139 |
| 34 | Ichimoku · 1h | trend | 73.35 | -26.65 | 129 | 15.5 | -25.68 | -6.34 | -26.29 | 94 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 72.76 | -27.24 | 3 | 0.0 | -21.75 | -2.48 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 72.69 | -27.31 | 105 | 12.4 | -30.36 | -7.78 | -30.36 | 78 |
| 37 | Daily: Momentum burst | daily | 71.74 | -28.25 | 32 | 18.8 | -30.98 | -4.08 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.51 | -28.49 | 300 | 21.3 | -39.35 | -7.05 | -40.29 | 293 |
| 39 | Supertrend · 1h | trend | 67.49 | -32.51 | 244 | 20.9 | -38.00 | -6.79 | -38.37 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.23 | -34.77 | 236 | 24.6 | -34.46 | -8.83 | -34.80 | 192 |
| 41 | RSI momentum · 1h | momentum | 64.12 | -35.88 | 223 | 16.6 | -40.97 | -8.45 | -41.01 | 183 |
| 42 | OBV trend · 1h | momentum | 64.12 | -35.88 | 366 | 19.4 | -37.58 | -8.94 | -37.70 | 192 |
| 43 | EMA 20/50 cross · 1h | trend | 62.71 | -37.29 | 148 | 9.5 | -36.27 | -9.86 | -36.31 | 114 |
| 44 | MACD zero-line · 1h | trend | 62.41 | -37.59 | 223 | 20.6 | -34.94 | -8.56 | -35.09 | 185 |
| 45 | Donchian 20/10 · 1h | breakout | 62.06 | -37.94 | 208 | 17.8 | -39.41 | -8.14 | -40.14 | 187 |
| 46 | Stochastic reversion · 1h | reversion | 61.74 | -38.26 | 462 | 38.7 | -40.70 | -4.43 | -42.88 | 434 |
| 47 | Triple EMA stack · 1h | trend | 61.68 | -38.31 | 193 | 14.0 | -36.50 | -8.39 | -36.58 | 144 |
| 48 | ROC + volume · 1h ⏸ | momentum | 60.73 | -39.27 | 517 | 27.9 | -34.95 | -6.22 | -35.62 | 310 |
| 49 | Hold BTC | benchmark | 60.44 | -39.56 | 4 | 0.0 | -40.21 | -6.45 | -42.40 | 1 |
| 50 | Heikin-Ashi · 1h | trend | 59.51 | -40.49 | 634 | 23.8 | -44.94 | -8.19 | -45.37 | 604 |
| 51 | EMA 9/21 cross · 1h | trend | 58.92 | -41.08 | 337 | 12.5 | -41.50 | -8.63 | -41.94 | 296 |
| 52 | MFI reversion · 1h | reversion | 55.84 | -44.16 | 601 | 32.1 | -44.69 | -6.09 | -44.78 | 197 |
| 53 | MACD cross · 1h | trend | 54.46 | -45.54 | 549 | 22.2 | -54.60 | -9.82 | -54.64 | 488 |
| 54 | CCI reversion · 1h | reversion | 52.20 | -47.80 | 512 | 39.3 | -49.57 | -7.91 | -52.27 | 503 |
| 55 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.15 | -9.33 | -57.10 | 696 |
| 56 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.72 | -9.79 | -59.02 | 590 |
| 57 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -40.42 | -98.94 | 5341 |
| 58 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.78 | -31.23 | -82.83 | 1363 |
| 59 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.01 | -41.13 | -93.01 | 2318 |
| 60 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.12 | -29.07 | -90.13 | 1864 |
| 61 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.26 | -30.37 | -89.26 | 2191 |
| 62 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.86 | -24.38 | -85.86 | 1817 |
| 63 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.86 | -43.81 | -97.86 | 3327 |
| 64 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.96 | -42.48 | -95.96 | 3260 |
| 65 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.00 | -33.17 | -92.03 | 2129 |
| 66 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.16 | -27.34 | -78.27 | 1490 |
| 67 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -58.48 | -99.73 | 6229 |
| 68 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.16 | -32.33 | -92.19 | 2444 |
| 69 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.42 | -33.83 | -93.44 | 3008 |
| 70 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.41 | -99.78 | 5938 |
| 71 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.34 | -37.13 | -92.34 | 2164 |
| 72 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.80 | -18.10 | -48.80 | 648 |
| 73 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.94 | -21.57 | -77.95 | 1634 |
| 74 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.00 | -11.97 | -59.67 | 1146 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.99 | -47.78 | -96.99 | 3141 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -17.37 | -2.03 | -22.55 | 245 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -60.48 | -99.17 | 5073 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.81 | -21.74 | -68.81 | 1184 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.84 | -38.94 | -93.84 | 2643 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.71 | -5.05 | -42.10 | 438 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.41 | -5.74 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.62 | -28.08 | -81.62 | 1604 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -68.63 | -99.75 | 6382 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.60 | -32.21 | -92.60 | 2501 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.61 | -20.46 | -85.64 | 2031 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.51 | -32.37 | -92.53 | 2147 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.31 | -49.41 | -98.32 | 4026 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.88 | -43.62 | -89.89 | 2189 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.92 | -27.45 | -65.92 | 756 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.05 | -22.20 | -69.19 | 1125 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.19 | -20.40 | -86.20 | 1833 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -51.57 | -98.25 | 4378 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.07 | -99.92 | 8088 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -47.61 | -6.66 | -53.79 | 303 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T15:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | SQQQ | 107.52 | — | entry |
| 2026-12-04T15:30 | MFI reversion · 1h | buy | COIN | 13.94 | — | entry |
| 2026-12-04T15:30 | CCI reversion · 1h | buy | META | 10.45 | — | entry signal |
| 2026-12-04T15:30 | CCI reversion · 1h | sell | SQQQ | 10.91 | 0.55 | exit signal |
| 2026-12-04T15:30 | Connors RSI(2) · 1h | buy | TSLA | 18.52 | — | entry signal |
| 2026-12-04T15:30 | Connors RSI(2) · 1h | buy | PLTR | 18.52 | — | entry signal |
| 2026-12-04T15:30 | Connors RSI(2) · 1h | sell | META | 18.59 | -0.04 | exit signal |
| 2026-12-04T15:30 | Volume breakout · 1h | buy | SQQQ | 18.51 | — | entry signal |
| 2026-12-04T15:30 | Squeeze breakout · 1h | buy | SQQQ | 20.30 | — | entry signal |
| 2026-12-04T15:30 | Bollinger breakout · 1h | buy | SQQQ | 16.32 | — | entry signal |
| 2026-12-04T15:30 | Donchian 55/20 · 1h | buy | TNA | 5.14 | — | rebalance up |
| 2026-12-04T15:30 | Donchian 55/20 · 1h | buy | META | 4.85 | — | rebalance up |
| 2026-12-04T15:30 | Donchian 55/20 · 1h | buy | LABU | 5.56 | — | rebalance up |
| 2026-12-04T15:30 | Donchian 55/20 · 1h | sell | TSLA | 12.10 | 0.28 | exit signal |
| 2026-12-04T15:30 | Donchian 20/10 · 1h | buy | TNA | 8.57 | — | rebalance up |
| 2026-12-04T15:30 | Donchian 20/10 · 1h | buy | SQQQ | 15.52 | — | entry signal |
| 2026-12-04T15:30 | Donchian 20/10 · 1h | buy | LABU | 11.63 | — | rebalance up |
| 2026-12-04T15:30 | Donchian 20/10 · 1h | buy | IWM | 8.53 | — | rebalance up |
| 2026-12-04T15:30 | Donchian 20/10 · 1h | sell | TSLA | 6.83 | 0.03 | exit signal |
| 2026-12-04T15:30 | Donchian 20/10 · 1h | sell | TQQQ | 6.84 | -0.19 | exit signal |
| 2026-12-04T15:30 | Donchian 20/10 · 1h | sell | SOXL | 6.76 | -0.51 | exit signal |
| 2026-12-04T15:30 | Donchian 20/10 · 1h | sell | QQQ | 6.96 | -0.05 | exit signal |
| 2026-12-04T15:30 | Donchian 20/10 · 1h | sell | PLTR | 6.86 | 0.21 | exit signal |
| 2026-12-04T15:30 | Donchian 20/10 · 1h | sell | AMD | 6.19 | -0.08 | exit signal |
| 2026-12-04T15:30 | OBV trend · 1h | buy | TNA | 10.86 | — | rebalance up |
| 2026-12-04T15:30 | OBV trend · 1h | buy | QQQ | 10.54 | — | rebalance up |
| 2026-12-04T15:30 | OBV trend · 1h | buy | IWM | 10.45 | — | rebalance up |
| 2026-12-04T15:30 | OBV trend · 1h | sell | UPRO | 7.98 | -0.17 | exit signal |
| 2026-12-04T15:30 | OBV trend · 1h | sell | TSLA | 5.45 | 0.21 | exit signal |
| 2026-12-04T15:30 | OBV trend · 1h | sell | SPY | 5.49 | -0.02 | exit signal |
| 2026-12-04T15:30 | OBV trend · 1h | sell | PLTR | 5.69 | 0.46 | exit signal |
| 2026-12-04T15:30 | OBV trend · 1h | sell | AMZN | 7.10 | -0.10 | exit signal |
| 2026-12-04T15:30 | RSI momentum · 1h | buy | TNA | 10.47 | — | rebalance up |
| 2026-12-04T15:30 | RSI momentum · 1h | buy | PLTR | 10.51 | — | rebalance up |
| 2026-12-04T15:30 | RSI momentum · 1h | buy | LABU | 10.12 | — | rebalance up |
| 2026-12-04T15:30 | RSI momentum · 1h | buy | IWM | 10.63 | — | rebalance up |
| 2026-12-04T15:30 | RSI momentum · 1h | sell | UPRO | 5.32 | -0.01 | exit signal |
| 2026-12-04T15:30 | RSI momentum · 1h | sell | TSLA | 5.39 | 0.21 | exit signal |
| 2026-12-04T15:30 | RSI momentum · 1h | sell | TQQQ | 5.32 | -0.03 | exit signal |
| 2026-12-04T15:30 | RSI momentum · 1h | sell | SPY | 5.34 | 0.00 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 15:35:05.000140+00:00 -> 2026-12-04 15:45:05.000140+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 15:35:05.000140+00:00 -> 2026-12-04 15:45:05.000140+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
