# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T21:05:05.000127+00:00 · 84501 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.44 (-23.57%)

Closed trades 294, win rate 37.4%, fees £7.71, max drawdown -26.28%.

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

Today: 42207 decisions in 3363 calls, $0.5211 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T21:05 | 1 / 4 / 0 | XRP-USD 16% |  |
| Breezy | 2026-12-04T21:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-04T21:05 | 3 / 2 / 0 | XRP-USD 56% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 24.34 | 3.62 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.34 | 17.34 | 0 | — | 15.11 | 5.02 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.17 | 3.17 | 0 | — | 2.81 | 0.85 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 7.37 | 2.38 | -4.07 | 207 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.08 | 0.07 | 0 | — | 1.62 | 0.48 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Copy: Insider buying | copy | 99.46 | -0.54 | 72 | 47.2 | 5.31 | 1.06 | -16.12 | 64 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 11 | Hold SPY | benchmark | 96.50 | -3.50 | 0 | — | -5.78 | -1.42 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.39 | -4.61 | 291 | 35.1 | 1.58 | 0.56 | -4.98 | 205 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -3.16 | -2.80 | -4.55 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.47 | -7.53 | 0 | — | -10.32 | -2.12 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.30 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.84 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 22 | Daily: Bullish score | daily | 83.13 | -16.87 | 24 | 20.8 | -18.23 | -4.36 | -19.08 | 17 |
| 23 | Squeeze breakout · 1h | breakout | 81.24 | -18.76 | 89 | 19.1 | -15.42 | -5.79 | -15.85 | 62 |
| 24 | VWAP reversion · 1h | reversion | 80.98 | -19.02 | 200 | 40.0 | -18.58 | -3.71 | -20.11 | 153 |
| 25 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.34 | -19.41 | 692 |
| 26 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -12.95 | -3.16 | -16.94 | 96 |
| 27 | Max aggression: 5-day momentum ⏸ | meta | 78.03 | -21.97 | 30 | 40.0 | -48.88 | -1.90 | -67.33 | 21 |
| 28 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -23.77 | -5.07 | -26.29 | 221 |
| 29 | Parabolic SAR · 1h | trend | 75.54 | -24.46 | 252 | 30.6 | -27.04 | -5.84 | -27.20 | 185 |
| 30 | Connors RSI(2) · 1h | reversion | 74.27 | -25.73 | 269 | 39.4 | -15.83 | -7.14 | -16.17 | 73 |
| 31 | Max aggression: 1-day momentum ⏸ | meta | 74.24 | -25.76 | 38 | 28.9 | -52.09 | -2.97 | -63.62 | 36 |
| 32 | Volume breakout · 1h | breakout | 74.10 | -25.90 | 225 | 34.2 | -18.23 | -7.98 | -20.33 | 62 |
| 33 | Keltner breakout · 1h | breakout | 73.98 | -26.02 | 163 | 25.2 | -25.03 | -5.68 | -25.36 | 138 |
| 34 | Ichimoku · 1h | trend | 73.46 | -26.54 | 129 | 15.5 | -25.57 | -6.31 | -26.29 | 94 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.07 | -26.93 | 3 | 0.0 | -21.44 | -2.44 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 72.54 | -27.46 | 107 | 13.1 | -30.55 | -7.77 | -30.74 | 78 |
| 37 | Daily: Momentum burst | daily | 72.08 | -27.92 | 32 | 18.8 | -30.67 | -4.05 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.52 | -28.48 | 301 | 21.3 | -39.46 | -7.08 | -40.40 | 294 |
| 39 | Supertrend · 1h | trend | 67.10 | -32.90 | 246 | 21.1 | -38.30 | -6.81 | -38.61 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.33 | -34.67 | 236 | 24.6 | -34.44 | -8.87 | -34.83 | 191 |
| 41 | RSI momentum · 1h | momentum | 63.89 | -36.11 | 224 | 17.0 | -41.21 | -8.45 | -41.27 | 184 |
| 42 | OBV trend · 1h ⏸ | momentum | 63.30 | -36.70 | 374 | 19.3 | -37.80 | -8.96 | -37.91 | 193 |
| 43 | EMA 20/50 cross · 1h | trend | 62.60 | -37.40 | 150 | 9.3 | -36.23 | -9.77 | -36.49 | 113 |
| 44 | MACD zero-line · 1h | trend | 62.30 | -37.70 | 223 | 20.6 | -35.26 | -8.63 | -35.28 | 187 |
| 45 | Donchian 20/10 · 1h | breakout | 61.93 | -38.07 | 210 | 18.6 | -39.78 | -8.22 | -40.16 | 187 |
| 46 | Triple EMA stack · 1h | trend | 61.50 | -38.50 | 197 | 14.7 | -35.75 | -8.17 | -36.04 | 139 |
| 47 | ROC + volume · 1h ⏸ | momentum | 60.73 | -39.27 | 517 | 27.9 | -35.49 | -6.32 | -36.05 | 308 |
| 48 | Stochastic reversion · 1h ⏸ | reversion | 60.06 | -39.94 | 486 | 36.8 | -41.91 | -4.56 | -42.88 | 450 |
| 49 | Heikin-Ashi · 1h | trend | 59.75 | -40.25 | 634 | 23.8 | -44.77 | -8.14 | -45.41 | 603 |
| 50 | EMA 9/21 cross · 1h | trend | 59.20 | -40.80 | 345 | 13.3 | -41.06 | -8.64 | -41.95 | 297 |
| 51 | Hold BTC ⏸ | benchmark | 58.73 | -41.27 | 5 | 0.0 | -42.94 | -6.62 | -45.19 | 1 |
| 52 | MACD cross · 1h | trend | 54.22 | -45.78 | 553 | 22.1 | -54.81 | -9.80 | -55.01 | 489 |
| 53 | MFI reversion · 1h ⏸ | reversion | 53.95 | -46.05 | 620 | 31.8 | -43.36 | -6.04 | -43.95 | 201 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.12 | -9.43 | -57.60 | 708 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.49 | -9.86 | -59.94 | 604 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -40.26 | -98.94 | 5356 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.67 | -30.91 | -82.86 | 1356 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.97 | -41.27 | -92.98 | 2320 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.20 | -28.61 | -90.24 | 1865 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.43 | -29.89 | -89.43 | 2195 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.67 | -24.39 | -85.72 | 1815 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -43.68 | -97.88 | 3350 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.97 | -42.71 | -95.97 | 3245 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.99 | -33.06 | -92.01 | 2124 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.15 | -27.79 | -78.15 | 1490 |
| 66 | CCI reversion · 1h ⏸ | reversion | 50.30 | -49.70 | 523 | 38.6 | -51.74 | -8.16 | -52.27 | 509 |
| 67 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -58.49 | -99.74 | 6301 |
| 68 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.31 | -31.73 | -92.31 | 2464 |
| 69 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.23 | -33.33 | -93.29 | 3001 |
| 70 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.94 | -99.79 | 5996 |
| 71 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.34 | -37.12 | -92.34 | 2170 |
| 72 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.56 | -18.38 | -49.56 | 656 |
| 73 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.24 | -21.20 | -78.24 | 1621 |
| 74 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.59 | -11.86 | -61.20 | 1156 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.97 | -47.99 | -96.97 | 3139 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -26.31 | -3.52 | -27.03 | 252 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -59.80 | -99.19 | 5113 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.14 | -21.30 | -69.14 | 1189 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.92 | -38.63 | -93.92 | 2659 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.03 | -5.15 | -43.64 | 453 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -45.71 | -5.83 | -49.03 | 287 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.52 | -27.95 | -81.52 | 1600 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -67.68 | -99.76 | 6449 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.80 | -31.23 | -92.86 | 2537 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.08 | -20.65 | -86.17 | 2069 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.58 | -32.53 | -92.65 | 2160 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -49.07 | -98.40 | 4080 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.12 | -42.31 | -90.12 | 2217 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.02 | -27.51 | -66.02 | 754 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.37 | -22.50 | -69.37 | 1127 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.77 | -20.14 | -86.90 | 1866 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.29 | -51.12 | -98.30 | 4420 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.54 | -99.92 | 8139 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -48.57 | -6.78 | -53.79 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T21:05 | Supertrend · 1h | buy | DOGE-USD | 3.96 | — | rebalance up |
| 2026-12-04T21:05 | Supertrend · 1h | sell | ETH-USD | 9.46 | -0.33 | target is flat |
| 2026-12-04T21:00 | VWAP reversion · 1h | buy | XRP-USD | 20.28 | — | entry signal |
| 2026-12-04T21:00 | VWAP reversion · 1h | buy | SOL-USD | 20.28 | — | entry signal |
| 2026-12-04T21:00 | VWAP reversion · 1h | buy | BTC-USD | 20.28 | — | entry signal |
| 2026-12-04T20:55 | Agent (rotation) | sell | SQQQ | 8.01 | 0.03 | selected signal exited |
| 2026-12-04T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | SQQQ | 120.68 | -0.29 | target is flat |
| 2026-12-04T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | SQQQ | 88.47 | -0.77 | target is flat |
| 2026-12-04T20:55 | Opening range 30m | sell | SQQQ | 22.49 | 0.07 | end-of-day flatten |
| 2026-12-04T20:55 | Opening range 15m | sell | SQQQ | 20.18 | 0.12 | end-of-day flatten |
| 2026-12-04T20:40 | Agent | sell | IWM | 15.29 | 0.02 | selected signal exited |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 21:05:05.000127+00:00 -> 2026-12-04 21:15:05.000127+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 21:05:05.000127+00:00 -> 2026-12-04 21:15:05.000127+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
