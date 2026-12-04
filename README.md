# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T20:36:05.000126+00:00 · 84472 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.42 (-23.57%)

Closed trades 293, win rate 37.2%, fees £7.70, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.28 | +0.01 |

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

Today: 40050 decisions in 3276 calls, $0.4957 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T20:36 | 10 / 12 / 9 | BITX 14% |  |
| Breezy | 2026-12-04T20:36 | 0 / 29 / 2 | cash |  |
| Boozy | 2026-12-04T20:36 | 8 / 20 / 3 | COIN 67% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 121.09 | 21.09 | 30 | 63.3 | 24.77 | 3.68 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.10 | 17.10 | 0 | — | 14.87 | 4.96 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 102.86 | 2.86 | 0 | — | 2.50 | 0.77 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 7.37 | 2.38 | -4.07 | 207 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.08 | 0.07 | 0 | — | 1.62 | 0.48 | -12.24 | 1 |
| 7 | Copy: Insider buying | copy | 100.07 | 0.07 | 72 | 47.2 | 6.05 | 1.19 | -16.12 | 64 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 11 | Hold SPY | benchmark | 96.38 | -3.62 | 0 | — | -5.89 | -1.45 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.61 | -4.39 | 290 | 34.8 | 1.83 | 0.64 | -4.98 | 205 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -3.16 | -2.80 | -4.55 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.49 | -7.50 | 0 | — | -10.29 | -2.12 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.83 | -10.17 | 548 | 36.3 | -1.20 | -0.27 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.78 | -11.22 | 30 | 16.7 | -10.61 | -7.71 | -11.22 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 22 | Daily: Bullish score | daily | 83.10 | -16.90 | 24 | 20.8 | -18.26 | -4.36 | -19.08 | 17 |
| 23 | Squeeze breakout · 1h | breakout | 81.29 | -18.71 | 89 | 19.1 | -15.12 | -5.66 | -15.61 | 61 |
| 24 | VWAP reversion · 1h | reversion | 81.13 | -18.87 | 200 | 40.0 | -18.43 | -3.68 | -20.11 | 150 |
| 25 | Opening range 15m | breakout | 80.43 | -19.57 | 713 | 33.9 | -12.59 | -3.32 | -19.41 | 692 |
| 26 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -12.95 | -3.16 | -16.94 | 96 |
| 27 | Max aggression: 5-day momentum ⏸ | meta | 78.03 | -21.97 | 30 | 40.0 | -48.65 | -1.89 | -67.33 | 21 |
| 28 | Agent | meta | 76.42 | -23.57 | 293 | 37.2 | -23.84 | -5.09 | -26.29 | 221 |
| 29 | Parabolic SAR · 1h | trend | 75.64 | -24.36 | 252 | 30.6 | -27.21 | -5.91 | -27.47 | 186 |
| 30 | Max aggression: 1-day momentum ⏸ | meta | 74.24 | -25.76 | 38 | 28.9 | -51.87 | -2.95 | -63.62 | 36 |
| 31 | Connors RSI(2) · 1h | reversion | 74.20 | -25.80 | 269 | 39.4 | -15.91 | -7.18 | -16.17 | 73 |
| 32 | Volume breakout · 1h | breakout | 74.14 | -25.86 | 225 | 34.2 | -18.18 | -7.95 | -20.33 | 62 |
| 33 | Keltner breakout · 1h | breakout | 74.06 | -25.94 | 163 | 25.2 | -24.66 | -5.61 | -25.07 | 137 |
| 34 | Ichimoku · 1h | trend | 73.55 | -26.45 | 129 | 15.5 | -25.49 | -6.29 | -26.29 | 94 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 72.91 | -27.09 | 3 | 0.0 | -21.62 | -2.46 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 72.57 | -27.43 | 107 | 13.1 | -30.49 | -7.77 | -30.72 | 78 |
| 37 | Daily: Momentum burst | daily | 72.06 | -27.94 | 32 | 18.8 | -30.69 | -4.05 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.65 | -28.35 | 301 | 21.3 | -39.24 | -7.04 | -40.29 | 293 |
| 39 | Supertrend · 1h | trend | 67.20 | -32.80 | 245 | 21.2 | -38.24 | -6.81 | -38.61 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.43 | -34.57 | 236 | 24.6 | -34.33 | -8.87 | -34.83 | 191 |
| 41 | RSI momentum · 1h | momentum | 63.98 | -36.02 | 224 | 17.0 | -41.17 | -8.46 | -41.28 | 184 |
| 42 | OBV trend · 1h ⏸ | momentum | 63.30 | -36.70 | 374 | 19.3 | -37.98 | -8.83 | -38.12 | 193 |
| 43 | EMA 20/50 cross · 1h | trend | 62.53 | -37.47 | 150 | 9.3 | -36.32 | -9.77 | -36.58 | 113 |
| 44 | MACD zero-line · 1h | trend | 62.33 | -37.67 | 223 | 20.6 | -35.03 | -8.57 | -35.14 | 186 |
| 45 | Donchian 20/10 · 1h | breakout | 62.04 | -37.96 | 210 | 18.6 | -39.66 | -8.22 | -40.14 | 187 |
| 46 | Triple EMA stack · 1h | trend | 61.48 | -38.52 | 197 | 14.7 | -35.82 | -8.19 | -36.06 | 139 |
| 47 | ROC + volume · 1h ⏸ | momentum | 60.73 | -39.27 | 517 | 27.9 | -35.25 | -6.26 | -36.00 | 308 |
| 48 | Stochastic reversion · 1h ⏸ | reversion | 60.06 | -39.94 | 486 | 36.8 | -42.00 | -4.57 | -42.88 | 449 |
| 49 | Heikin-Ashi · 1h | trend | 59.79 | -40.21 | 634 | 23.8 | -44.73 | -8.13 | -45.41 | 603 |
| 50 | EMA 9/21 cross · 1h | trend | 59.24 | -40.77 | 345 | 13.3 | -40.99 | -8.63 | -41.94 | 297 |
| 51 | Hold BTC ⏸ | benchmark | 58.73 | -41.27 | 5 | 0.0 | -42.95 | -6.62 | -45.19 | 1 |
| 52 | MACD cross · 1h | trend | 54.25 | -45.75 | 553 | 22.1 | -54.87 | -9.84 | -55.06 | 490 |
| 53 | MFI reversion · 1h ⏸ | reversion | 53.95 | -46.05 | 620 | 31.8 | -43.57 | -6.06 | -43.90 | 203 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.08 | -9.42 | -57.60 | 703 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.48 | -9.86 | -59.94 | 601 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -40.27 | -98.94 | 5355 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.67 | -30.91 | -82.86 | 1358 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.98 | -41.27 | -92.99 | 2321 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.21 | -28.70 | -90.23 | 1865 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.44 | -29.96 | -89.44 | 2196 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.67 | -24.39 | -85.73 | 1816 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -43.70 | -97.89 | 3353 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.93 | -42.47 | -95.94 | 3243 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.98 | -32.99 | -92.01 | 2123 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.13 | -27.78 | -78.13 | 1490 |
| 66 | CCI reversion · 1h ⏸ | reversion | 50.30 | -49.70 | 523 | 38.6 | -51.67 | -8.16 | -52.27 | 509 |
| 67 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -57.92 | -99.74 | 6297 |
| 68 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.31 | -31.75 | -92.32 | 2465 |
| 69 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.22 | -33.32 | -93.28 | 3001 |
| 70 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -62.89 | -99.79 | 5998 |
| 71 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.38 | -37.18 | -92.39 | 2173 |
| 72 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.56 | -18.38 | -49.56 | 656 |
| 73 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.23 | -21.22 | -78.25 | 1620 |
| 74 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.57 | -11.87 | -61.18 | 1156 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.97 | -48.01 | -96.97 | 3139 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -15.60 | -1.74 | -23.41 | 242 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -59.69 | -99.19 | 5109 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.16 | -21.33 | -69.16 | 1190 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.94 | -38.65 | -93.94 | 2661 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.16 | -5.16 | -43.64 | 452 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -45.63 | -5.82 | -49.03 | 286 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.57 | -27.94 | -81.57 | 1602 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -67.52 | -99.76 | 6452 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.83 | -31.06 | -92.86 | 2537 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.07 | -20.64 | -86.11 | 2067 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.62 | -32.40 | -92.63 | 2160 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -48.99 | -98.40 | 4080 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.18 | -42.50 | -90.18 | 2220 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.00 | -27.50 | -66.00 | 754 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.34 | -22.48 | -69.34 | 1127 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.88 | -20.09 | -86.94 | 1867 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.29 | -51.01 | -98.30 | 4419 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.58 | -99.92 | 8135 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -48.63 | -6.79 | -53.77 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T20:35 | Agent | sell | LABU | 15.29 | -0.02 | selected signal exited |
| 2026-12-04T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | SQQQ | 89.24 | — | entry |
| 2026-12-04T20:30 | Agent | buy | IWM | 15.27 | — | following CCI reversion, Williams %R |
| 2026-12-04T20:30 | Connors RSI(2) · 1h | buy | PLTR | 18.53 | — | entry signal |
| 2026-12-04T20:30 | Connors RSI(2) · 1h | buy | META | 18.53 | — | entry signal |
| 2026-12-04T20:30 | Connors RSI(2) · 1h | buy | IWM | 18.53 | — | entry signal |
| 2026-12-04T20:30 | Donchian 55/20 · 1h | buy | TNA | 3.68 | — | rebalance up |
| 2026-12-04T20:30 | Donchian 55/20 · 1h | buy | IWM | 5.98 | — | rebalance up |
| 2026-12-04T20:30 | Donchian 55/20 · 1h | sell | PLTR | 12.10 | 0.39 | exit signal |
| 2026-12-04T20:30 | Donchian 55/20 · 1h | sell | META | 14.44 | -0.11 | exit signal |
| 2026-12-04T20:30 | Donchian 20/10 · 1h | sell | TNA | 15.36 | 0.10 | exit signal |
| 2026-12-04T20:30 | Donchian 20/10 · 1h | sell | IWM | 15.47 | 0.05 | exit signal |
| 2026-12-04T20:30 | RSI momentum · 1h | buy | SQQQ | 15.93 | — | entry signal |
| 2026-12-04T20:30 | RSI momentum · 1h | sell | PLTR | 15.93 | 0.32 | exit signal |
| 2026-12-04T20:30 | ADX DI cross · 1h | sell | META | 17.75 | -0.15 | exit signal |
| 2026-12-04T20:30 | Supertrend · 1h | buy | IWM | 4.86 | — | rebalance up |
| 2026-12-04T20:30 | Supertrend · 1h | sell | PLTR | 9.58 | 0.46 | exit signal |
| 2026-12-04T20:30 | MACD zero-line · 1h | buy | SQQQ | 15.60 | — | entry signal |
| 2026-12-04T20:30 | Triple EMA stack · 1h | sell | PLTR | 15.29 | 0.15 | exit signal |
| 2026-12-04T20:30 | EMA 20/50 cross · 1h | buy | SPY | 3.87 | — | rebalance up |
| 2026-12-04T20:30 | EMA 20/50 cross · 1h | sell | AMZN | 6.92 | -0.10 | exit signal |
| 2026-12-04T20:25 | MFI reversion · 1h | sell | UPRO | 5.97 | -0.08 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | MFI reversion · 1h | sell | TSLA | 6.03 | -0.06 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | MFI reversion · 1h | sell | SQQQ | 6.18 | 0.18 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | MFI reversion · 1h | sell | QQQ | 6.03 | -0.04 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | MFI reversion · 1h | sell | NVDA | 6.00 | -0.07 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | MFI reversion · 1h | sell | GOOGL | 6.01 | -0.06 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | MFI reversion · 1h | sell | ETHU | 5.82 | -0.25 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | MFI reversion · 1h | sell | DOGE-USD | 5.90 | -0.26 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | MFI reversion · 1h | sell | AMZN | 6.01 | -0.06 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | Stochastic reversion · 1h | sell | XRP-USD | 1.57 | -0.04 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | Stochastic reversion · 1h | sell | UPRO | 3.55 | -0.03 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | Stochastic reversion · 1h | sell | TSLA | 3.11 | -0.01 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | Stochastic reversion · 1h | sell | TQQQ | 1.11 | -0.01 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | Stochastic reversion · 1h | sell | TECL | 3.35 | -0.04 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | Stochastic reversion · 1h | sell | SPY | 2.56 | -0.01 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | Stochastic reversion · 1h | sell | SOXL | 3.35 | -0.05 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | Stochastic reversion · 1h | sell | QQQ | 3.21 | -0.03 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | Stochastic reversion · 1h | sell | NVDA | 3.21 | -0.03 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T20:25 | Stochastic reversion · 1h | sell | MSTR | 2.42 | -0.04 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 20:36:05.000126+00:00 -> 2026-12-04 20:46:05.000126+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 20:36:05.000126+00:00 -> 2026-12-04 20:46:05.000126+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
