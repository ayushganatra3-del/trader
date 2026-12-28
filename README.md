# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-28T19:15:05.000161+00:00 · 117628 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.23 (-23.77%)

Closed trades 377, win rate 40.6%, fees £9.23, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-28 | NNI 12%, KOD 12%, KNOP 12%, PRLD 12%, DMRA 12%, CMCT 12%, TEAM 12%, CRH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-24)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 20.14 · VIX 14.82 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.3, PLTR 6.0, SPY 5.8, QQQ 5.6, META 5.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 37071 decisions in 3441 calls, $0.4627 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-28T19:15 | 8 / 17 / 4 | AMD 15%, SOXL 15% |  |
| Breezy | 2026-12-28T19:15 | 0 / 26 / 3 | cash |  |
| Boozy | 2026-12-28T19:15 | 9 / 18 / 2 | COIN 71% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.48 | 21.48 | 0 | — | 8.92 | 2.92 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.28 | 2.42 | -4.61 | 19 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.93 | 0.07 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.77 | 3.77 | 91 | 45.1 | 18.58 | 2.75 | -12.34 | 72 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.97 | -0.35 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 10.99 | 3.10 | -3.77 | 198 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.02 | 2.02 | 0 | — | 3.02 | 0.73 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.07 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.60 | -0.40 | 0 | — | -4.15 | -0.84 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.66 | -3.34 | 255 | 34.9 | -5.94 | -5.62 | -6.81 | 37 |
| 13 | Agent (rotation) | meta | 95.79 | -4.21 | 410 | 36.6 | 1.67 | 0.55 | -8.90 | 232 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.40 | -4.60 | 0 | — | -6.87 | -1.22 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.55 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 64 | 26.6 | -10.44 | -1.28 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -6.85 | -6.24 | -6.94 | 15 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.51 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.17 | -14.83 | 117 | 26.5 | -5.12 | -1.30 | -11.85 | 60 |
| 20 | Opening range 30m | breakout | 83.28 | -16.72 | 703 | 35.4 | -9.45 | -2.66 | -11.06 | 485 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.87 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.67 | -19.33 | 179 | 42.5 | -3.58 | -1.05 | -7.24 | 93 |
| 23 | Daily: Bullish score | daily | 80.09 | -19.91 | 28 | 21.4 | -12.56 | -3.21 | -15.12 | 16 |
| 24 | Trend pullback · 1h | trend | 79.81 | -20.19 | 160 | 21.9 | -13.13 | -4.49 | -14.22 | 55 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.44 | -21.56 | 3 | 0.0 | -10.89 | -1.04 | -27.46 | 1 |
| 26 | Agent | meta | 76.23 | -23.77 | 377 | 40.6 | -16.86 | -3.48 | -19.72 | 205 |
| 27 | Parabolic SAR · 1h | trend | 74.85 | -25.15 | 332 | 29.2 | -19.26 | -3.11 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.66 | -27.34 | 252 | 40.9 | -22.18 | -3.87 | -22.82 | 128 |
| 29 | Opening range 15m | breakout | 71.86 | -28.14 | 908 | 33.4 | -19.01 | -5.07 | -19.76 | 636 |
| 30 | Keltner breakout · 1h | breakout | 70.12 | -29.88 | 230 | 28.3 | -25.91 | -5.59 | -28.16 | 163 |
| 31 | ADX DI cross · 1h | trend | 70.05 | -29.95 | 377 | 22.3 | -27.36 | -4.27 | -33.07 | 283 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.92 | -6.53 | -21.20 | 65 |
| 33 | Ichimoku · 1h | trend | 68.72 | -31.28 | 163 | 16.6 | -15.26 | -3.71 | -19.26 | 92 |
| 34 | Bollinger breakout · 1h | breakout | 68.31 | -31.68 | 319 | 28.5 | -22.24 | -4.17 | -29.44 | 198 |
| 35 | Daily: Momentum burst | daily | 67.97 | -32.03 | 52 | 30.8 | -31.32 | -3.82 | -37.58 | 34 |
| 36 | Donchian 55/20 · 1h | breakout | 66.85 | -33.15 | 141 | 12.8 | -24.35 | -5.71 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.59 | -34.41 | 310 | 24.8 | -31.16 | -4.84 | -34.99 | 204 |
| 38 | RSI momentum · 1h | momentum | 65.31 | -34.69 | 275 | 19.6 | -24.83 | -4.46 | -30.29 | 166 |
| 39 | Connors RSI(2) · 1h | reversion | 65.16 | -34.84 | 364 | 38.7 | -17.66 | -8.06 | -18.42 | 124 |
| 40 | MACD zero-line · 1h | trend | 64.04 | -35.96 | 281 | 26.7 | -24.59 | -4.82 | -27.58 | 172 |
| 41 | Donchian 20/10 · 1h | breakout | 63.80 | -36.20 | 274 | 23.0 | -25.30 | -4.66 | -29.69 | 182 |
| 42 | Max aggression: 1-day momentum | meta | 63.55 | -36.45 | 50 | 30.0 | -28.97 | -0.85 | -55.29 | 35 |
| 43 | Hold BTC | benchmark | 62.34 | -37.66 | 7 | 14.3 | -40.13 | -3.96 | -49.74 | 1 |
| 44 | EMA 20/50 cross · 1h | trend | 61.12 | -38.88 | 189 | 11.1 | -22.55 | -4.88 | -25.07 | 108 |
| 45 | Stochastic reversion · 1h | reversion | 61.08 | -38.92 | 648 | 39.5 | -34.89 | -3.24 | -40.53 | 441 |
| 46 | Max aggression: 5-day momentum | meta | 60.93 | -39.07 | 38 | 34.2 | -40.89 | -1.18 | -60.88 | 22 |
| 47 | ROC + volume · 1h | momentum | 59.88 | -40.12 | 676 | 29.7 | -31.77 | -4.82 | -38.54 | 326 |
| 48 | Heikin-Ashi · 1h | trend | 59.79 | -40.21 | 821 | 26.8 | -37.38 | -5.56 | -39.20 | 605 |
| 49 | Triple EMA stack · 1h | trend | 57.72 | -42.28 | 263 | 15.6 | -28.81 | -6.37 | -31.58 | 155 |
| 50 | EMA 9/21 cross · 1h | trend | 56.88 | -43.12 | 417 | 15.8 | -25.81 | -4.22 | -31.52 | 260 |
| 51 | OBV trend · 1h | momentum | 55.18 | -44.82 | 507 | 21.5 | -33.86 | -7.37 | -35.48 | 219 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.43 | -7.97 | -59.22 | 625 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.63 | -7.88 | -55.82 | 589 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.62 | -30.63 | -98.63 | 5325 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.81 | -25.07 | -83.85 | 1348 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.33 | -35.51 | -92.34 | 2238 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.15 | -22.09 | -88.20 | 1760 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.94 | -25.34 | -87.99 | 2127 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.02 | -21.05 | -81.02 | 1712 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.19 | -34.61 | -97.19 | 3200 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.42 | -35.29 | -95.42 | 3207 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.05 | -29.24 | -91.05 | 2245 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.38 | -26.35 | -78.38 | 1464 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -42.44 | -99.66 | 6007 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -41.40 | -5.53 | -47.74 | 467 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.90 | -25.21 | -89.93 | 2331 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.03 | -32.43 | -93.03 | 2916 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -45.23 | -99.68 | 5643 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.06 | -30.40 | -91.09 | 2074 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.13 | -22.77 | -54.17 | 650 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.99 | -23.51 | -84.05 | 1901 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.05 | -9.26 | -56.95 | 1112 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.50 | -38.76 | -95.51 | 2992 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.37 | -4.10 | -39.01 | 189 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.55 | -5.47 | -48.36 | 476 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -42.84 | -99.01 | 4812 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.19 | -18.32 | -67.25 | 1230 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.74 | -32.02 | -92.75 | 2604 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.39 | -3.79 | -40.91 | 413 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.21 | -4.36 | -43.94 | 245 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.54 | -25.47 | -80.60 | 1551 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -43.00 | -99.64 | 6063 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.32 | -26.53 | -92.34 | 2362 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.77 | -22.49 | -86.84 | 1911 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.61 | -26.84 | -91.67 | 2061 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -38.22 | -98.11 | 3839 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.10 | -36.28 | -90.14 | 2194 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.22 | -21.35 | -64.22 | 822 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.93 | -14.93 | -60.93 | 1059 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.62 | -15.59 | -85.69 | 1743 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.08 | -38.82 | -98.10 | 4195 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -73.20 | -99.89 | 7683 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.17 | -4.52 | -41.91 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.27 | -5.13 | -45.40 | 261 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-28T18:55 | Opening range 30m | buy | GOOGL | 6.93 | — | entry |
| 2026-12-28T18:55 | Opening range 30m | sell | BITX | 7.49 | -0.07 | exit signal |
| 2026-12-28T18:55 | Opening range 15m | buy | GOOGL | 5.98 | — | entry |
| 2026-12-28T18:55 | Opening range 15m | sell | BITX | 6.46 | -0.06 | exit signal |
| 2026-12-28T18:50 | OBV trend · 1h | buy | META | 5.02 | — | entry |
| 2026-12-28T18:50 | OBV trend · 1h | sell | TQQQ | 5.54 | 0.04 | target is flat |
| 2026-12-28T18:50 | ROC + volume · 1h | sell | GOOGL | 3.99 | 0.00 | target is flat |
| 2026-12-28T18:45 | Connors RSI(2) · 1h | sell | UPRO | 16.26 | 0.09 | target is flat |
| 2026-12-28T18:30 | Stochastic reversion · 1h | buy | AMD | 4.28 | — | entry signal |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | buy | UPRO | 8.12 | — | rebalance up |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | buy | TQQQ | 8.09 | — | rebalance up |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | buy | QQQ | 8.13 | — | rebalance up |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | buy | AMD | 8.12 | — | rebalance up |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | sell | SPY | 8.09 | 0.02 | exit signal |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | sell | PLTR | 8.11 | 0.00 | exit signal |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | sell | META | 8.14 | 0.07 | exit signal |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | sell | GOOGL | 8.12 | 0.06 | exit signal |
| 2026-12-28T18:30 | OBV trend · 1h | buy | GOOGL | 5.01 | — | entry signal |
| 2026-12-28T18:30 | ROC + volume · 1h | buy | GOOGL | 3.99 | — | entry signal |
| 2026-12-28T18:30 | Trend pullback · 1h | buy | META | 19.53 | — | entry signal |
| 2026-12-28T18:20 | OBV trend · 1h | buy | TQQQ | 5.51 | — | entry |
| 2026-12-28T18:20 | OBV trend · 1h | sell | GOOGL | 5.52 | 0.00 | target is flat |
| 2026-12-28T18:00 | Stochastic reversion · 1h | buy | TSLA | 7.96 | — | rebalance up |
| 2026-12-28T18:00 | Stochastic reversion · 1h | sell | SOL-USD | 12.23 | 0.07 | exit signal |
| 2026-12-28T17:30 | Stochastic reversion · 1h | buy | TSLA | 4.27 | — | entry signal |
| 2026-12-28T17:30 | Stochastic reversion · 1h | sell | XRP-USD | 4.27 | -0.07 | rebalance down |
| 2026-12-28T17:30 | Trend pullback · 1h | buy | GOOGL | 19.91 | — | entry signal |
| 2026-12-28T17:30 | Ichimoku · 1h | buy | GOOGL | 11.30 | — | entry signal |
| 2026-12-28T17:30 | ADX DI cross · 1h | buy | GOOGL | 6.77 | — | entry signal |
| 2026-12-28T17:20 | OBV trend · 1h | buy | GOOGL | 5.51 | — | entry |
| 2026-12-28T17:15 | Agent (aggressive) | sell | MSTR | 40.45 | 0.24 | selected signal exited |
| 2026-12-28T17:15 | Agent | sell | MSTR | 15.32 | 0.09 | selected signal exited |
| 2026-12-28T17:00 | VWAP reversion · 1h | sell | ETH-USD | 18.22 | 0.03 | exit signal |
| 2026-12-28T17:00 | ADX DI cross · 1h | sell | BTC-USD | 6.77 | -0.03 | exit signal |
| 2026-12-28T17:00 | Opening range 30m | buy | UPRO | 7.54 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | buy | TQQQ | 7.56 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | buy | SPY | 7.56 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | buy | QQQ | 7.56 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | buy | BITX | 7.56 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | sell | TECL | 6.29 | 0.01 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
