# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T15:30:05.000175+00:00 · 120255 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.88 (-24.12%)

Closed trades 387, win rate 40.3%, fees £9.41, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, PRLD 12%, TEAM 12%, DMRA 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-29)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.71 · VIX 15.55 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, PLTR 6.1, AMZN 6.0, TSLA 5.4, SPY 5.3, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 18321 decisions in 2772 calls, $0.2433 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T15:30 | 0 / 9 / 21 | cash |  |
| Breezy | 2026-12-30T15:30 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-30T15:30 | 4 / 22 / 4 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| CCI reversion | AMZN | 2.12 | +0.77% | 9 |
| Connors RSI(2) · 1h | AMD | 1.93 | +1.23% | 4 |
| Bollinger reversion | PLTR | 1.83 | +1.58% | 7 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.20 | 22.20 | 0 | — | 8.71 | 3.06 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.52 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.56 | 3.33 | -3.77 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.53 | 1.53 | 0 | — | 1.23 | 0.39 | -11.14 | 1 |
| 7 | Copy: Insider buying | copy | 100.54 | 0.54 | 96 | 45.8 | 14.88 | 2.32 | -12.34 | 75 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 11 | Hold SPY | benchmark | 99.55 | -0.45 | 0 | — | -4.41 | -0.93 | -10.53 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.72 | -3.28 | 260 | 34.6 | -5.37 | -5.01 | -6.43 | 38 |
| 13 | Copy: Congress Democrats (NANC) | copy | 95.77 | -4.23 | 0 | — | -4.44 | -0.77 | -12.89 | 1 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Agent (rotation) | meta | 95.19 | -4.81 | 413 | 36.3 | 5.92 | 1.65 | -7.47 | 212 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 83.83 | -16.17 | 119 | 26.1 | -6.67 | -1.76 | -11.85 | 68 |
| 20 | Opening range 30m | breakout | 83.30 | -16.70 | 717 | 36.0 | -7.70 | -2.20 | -11.06 | 467 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Daily: Bullish score | daily | 80.74 | -19.26 | 28 | 21.4 | -11.29 | -2.99 | -14.53 | 16 |
| 23 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 24 | Trend pullback · 1h | trend | 79.66 | -20.34 | 163 | 21.5 | -12.41 | -4.30 | -13.39 | 58 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.63 | -21.37 | 3 | 0.0 | -12.51 | -1.20 | -27.37 | 1 |
| 26 | Agent | meta | 75.88 | -24.12 | 387 | 40.3 | -16.15 | -3.36 | -19.41 | 194 |
| 27 | Parabolic SAR · 1h | trend | 74.80 | -25.20 | 339 | 29.8 | -17.63 | -2.87 | -26.56 | 194 |
| 28 | VWAP reversion · 1h | reversion | 73.31 | -26.69 | 259 | 40.9 | -19.39 | -3.39 | -21.71 | 129 |
| 29 | Opening range 15m | breakout | 71.59 | -28.41 | 923 | 33.9 | -16.67 | -4.57 | -17.40 | 614 |
| 30 | Keltner breakout · 1h | breakout | 69.62 | -30.38 | 233 | 29.2 | -24.92 | -5.51 | -27.91 | 163 |
| 31 | ADX DI cross · 1h | trend | 69.36 | -30.64 | 388 | 22.7 | -27.75 | -4.47 | -32.53 | 286 |
| 32 | Volume breakout · 1h | breakout | 68.88 | -31.11 | 290 | 33.8 | -19.80 | -6.79 | -21.08 | 63 |
| 33 | Ichimoku · 1h | trend | 68.54 | -31.46 | 168 | 17.3 | -15.00 | -3.74 | -19.26 | 94 |
| 34 | Daily: Momentum burst | daily | 68.38 | -31.62 | 53 | 32.1 | -32.22 | -3.97 | -37.17 | 31 |
| 35 | Bollinger breakout · 1h | breakout | 67.27 | -32.73 | 326 | 28.5 | -23.21 | -4.45 | -28.89 | 207 |
| 36 | Donchian 55/20 · 1h | breakout | 66.58 | -33.42 | 147 | 12.9 | -24.45 | -5.82 | -25.67 | 95 |
| 37 | Supertrend · 1h | trend | 65.47 | -34.53 | 317 | 25.9 | -24.39 | -4.03 | -29.05 | 188 |
| 38 | RSI momentum · 1h | momentum | 65.14 | -34.86 | 286 | 21.0 | -26.48 | -4.86 | -31.18 | 173 |
| 39 | Connors RSI(2) · 1h | reversion | 64.80 | -35.20 | 378 | 38.6 | -16.80 | -9.29 | -17.12 | 126 |
| 40 | Donchian 20/10 · 1h | breakout | 63.30 | -36.70 | 287 | 23.7 | -24.24 | -4.49 | -28.36 | 186 |
| 41 | MACD zero-line · 1h | trend | 63.14 | -36.86 | 284 | 26.4 | -20.75 | -4.47 | -23.64 | 162 |
| 42 | Hold BTC | benchmark | 63.09 | -36.91 | 7 | 14.3 | -39.98 | -3.64 | -49.51 | 1 |
| 43 | Stochastic reversion · 1h | reversion | 61.16 | -38.84 | 660 | 39.8 | -30.12 | -2.82 | -38.96 | 425 |
| 44 | EMA 20/50 cross · 1h | trend | 60.96 | -39.04 | 190 | 11.1 | -23.53 | -5.25 | -25.31 | 111 |
| 45 | Max aggression: 1-day momentum | meta | 60.71 | -39.29 | 52 | 28.8 | -31.16 | -1.01 | -55.29 | 35 |
| 46 | ROC + volume · 1h | momentum | 59.10 | -40.90 | 695 | 29.6 | -28.43 | -4.39 | -34.38 | 315 |
| 47 | Heikin-Ashi · 1h | trend | 58.76 | -41.24 | 838 | 26.5 | -36.56 | -5.51 | -37.29 | 612 |
| 48 | Triple EMA stack · 1h | trend | 58.03 | -41.97 | 272 | 17.3 | -24.82 | -5.20 | -28.14 | 148 |
| 49 | Max aggression: 5-day momentum | meta | 57.62 | -42.38 | 40 | 35.0 | -43.80 | -1.40 | -60.88 | 23 |
| 50 | EMA 9/21 cross · 1h | trend | 56.71 | -43.29 | 428 | 16.8 | -23.82 | -3.96 | -29.13 | 257 |
| 51 | OBV trend · 1h | momentum | 55.02 | -44.98 | 534 | 21.7 | -33.60 | -7.45 | -34.94 | 232 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.44 | -8.39 | -57.87 | 625 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.34 | -7.82 | -53.47 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.56 | -31.79 | -98.56 | 5259 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.51 | -26.06 | -83.63 | 1343 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.54 | -37.68 | -92.60 | 2232 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.77 | -23.21 | -88.89 | 1767 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.42 | -26.61 | -88.63 | 2129 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.15 | -22.46 | -82.16 | 1764 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.33 | -37.20 | -97.38 | 3182 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.51 | -37.58 | -95.54 | 3195 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.39 | -30.60 | -91.39 | 2254 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.40 | -28.04 | -79.44 | 1478 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -45.25 | -99.65 | 5986 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -36.92 | -4.83 | -45.69 | 459 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.31 | -26.51 | -90.51 | 2325 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.07 | -34.86 | -93.08 | 2963 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.49 | -99.69 | 5668 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.49 | -33.25 | -91.59 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.07 | -23.47 | -54.16 | 647 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.84 | -24.25 | -83.89 | 1894 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.57 | -9.15 | -54.71 | 1133 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.64 | -42.83 | -95.65 | 2989 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.91 | -4.22 | -35.91 | 216 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.66 | -5.43 | -47.84 | 464 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -46.72 | -99.03 | 4845 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.71 | -18.77 | -68.16 | 1213 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.82 | -33.59 | -92.95 | 2582 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.57 | -3.67 | -39.68 | 386 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -5.09 | -47.81 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.57 | -26.39 | -80.73 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.36 | -99.65 | 6077 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.59 | -27.88 | -92.59 | 2399 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.92 | -22.81 | -86.92 | 1912 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.64 | -27.61 | -91.66 | 2076 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.11 | -40.96 | -98.12 | 3880 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.19 | -38.37 | -90.19 | 2202 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.46 | -22.02 | -63.50 | 803 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.11 | -15.30 | -61.35 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.47 | -15.91 | -86.48 | 1828 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.06 | -42.20 | -98.06 | 4207 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -99.51 | -99.89 | 7689 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.60 | -5.02 | -42.38 | 189 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.56 | -4.56 | -42.61 | 248 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T15:30 | Agent (rotation) | buy | PLTR | 5.29 | — | following Bollinger reversion |
| 2026-12-30T15:30 | Agent | sell | AMD | 15.15 | -0.04 | selected signal exited |
| 2026-12-30T15:30 | Stochastic reversion · 1h | buy | TSLA | 3.54 | — | rebalance up |
| 2026-12-30T15:30 | Stochastic reversion · 1h | buy | BITX | 3.40 | — | rebalance up |
| 2026-12-30T15:30 | Stochastic reversion · 1h | sell | MSFT | 6.18 | 0.07 | exit signal |
| 2026-12-30T15:30 | Stochastic reversion · 1h | sell | ETHU | 5.10 | -0.03 | exit signal |
| 2026-12-30T15:30 | Connors RSI(2) · 1h | buy | META | 16.21 | — | entry signal |
| 2026-12-30T15:30 | Connors RSI(2) · 1h | buy | GOOGL | 16.21 | — | entry signal |
| 2026-12-30T15:30 | Connors RSI(2) · 1h | sell | TSLA | 13.03 | 0.09 | exit signal |
| 2026-12-30T15:30 | Connors RSI(2) · 1h | sell | TQQQ | 16.21 | -0.03 | exit signal |
| 2026-12-30T15:30 | Connors RSI(2) · 1h | sell | QQQ | 16.22 | -0.00 | exit signal |
| 2026-12-30T15:30 | Connors RSI(2) · 1h | sell | AMD | 13.07 | 0.13 | exit signal |
| 2026-12-30T15:30 | Volume breakout · 1h | buy | PLTR | 17.22 | — | entry signal |
| 2026-12-30T15:30 | Keltner breakout · 1h | buy | PLTR | 17.41 | — | entry signal |
| 2026-12-30T15:30 | Keltner breakout · 1h | buy | ETHU | 17.41 | — | entry signal |
| 2026-12-30T15:30 | OBV trend · 1h | buy | TSLA | 6.07 | — | entry signal |
| 2026-12-30T15:30 | OBV trend · 1h | buy | TECL | 6.12 | — | entry signal |
| 2026-12-30T15:30 | OBV trend · 1h | buy | PLTR | 6.12 | — | entry signal |
| 2026-12-30T15:30 | OBV trend · 1h | buy | MSFT | 6.12 | — | entry signal |
| 2026-12-30T15:30 | OBV trend · 1h | buy | BITX | 6.12 | — | entry signal |
| 2026-12-30T15:30 | OBV trend · 1h | buy | AMD | 6.12 | — | entry signal |
| 2026-12-30T15:30 | OBV trend · 1h | sell | SOL-USD | 7.56 | -0.09 | rebalance down |
| 2026-12-30T15:30 | OBV trend · 1h | sell | NVDA | 13.46 | -0.16 | exit signal |
| 2026-12-30T15:30 | OBV trend · 1h | sell | ETH-USD | 7.61 | -0.06 | rebalance down |
| 2026-12-30T15:30 | OBV trend · 1h | sell | AMZN | 7.57 | 0.04 | rebalance down |
| 2026-12-30T15:30 | RSI momentum · 1h | sell | NVDA | 6.38 | -0.07 | exit signal |
| 2026-12-30T15:30 | RSI momentum · 1h | sell | AAPL | 3.80 | 0.01 | exit signal |
| 2026-12-30T15:30 | ROC + volume · 1h | buy | TSLA | 5.29 | — | entry signal |
| 2026-12-30T15:30 | ROC + volume · 1h | buy | TECL | 5.38 | — | entry signal |
| 2026-12-30T15:30 | ROC + volume · 1h | buy | PLTR | 5.38 | — | entry signal |
| 2026-12-30T15:30 | ROC + volume · 1h | buy | ETHU | 5.38 | — | entry signal |
| 2026-12-30T15:30 | ROC + volume · 1h | buy | BITX | 5.38 | — | entry signal |
| 2026-12-30T15:30 | ROC + volume · 1h | buy | AMD | 5.38 | — | entry signal |
| 2026-12-30T15:30 | ROC + volume · 1h | sell | XRP-USD | 3.51 | -0.03 | rebalance down |
| 2026-12-30T15:30 | ROC + volume · 1h | sell | SOL-USD | 6.42 | -0.03 | rebalance down |
| 2026-12-30T15:30 | ROC + volume · 1h | sell | ETH-USD | 6.47 | -0.00 | rebalance down |
| 2026-12-30T15:30 | ROC + volume · 1h | sell | DOGE-USD | 9.36 | -0.06 | rebalance down |
| 2026-12-30T15:30 | ROC + volume · 1h | sell | BTC-USD | 6.44 | -0.00 | rebalance down |
| 2026-12-30T15:30 | Heikin-Ashi · 1h | sell | SQQQ | 14.70 | -0.12 | exit signal |
| 2026-12-30T15:30 | Ichimoku · 1h | buy | ETHU | 16.78 | — | entry signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
