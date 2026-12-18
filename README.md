# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-18T20:30:05.000119+00:00 · 103449 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.69 (-24.31%)

Closed trades 356, win rate 39.9%, fees £8.89, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-18 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, BHVN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-17)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 27.11 · VIX 20.38 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.5, META 6.3, AMD 4.3, LABU 4.2, QQQ 3.4, AMZN 3.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 44751 decisions in 3636 calls, $0.5512 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-18T20:30 | 4 / 15 / 11 | cash |  |
| Breezy | 2026-12-18T20:30 | 0 / 29 / 1 | cash |  |
| Boozy | 2026-12-18T20:30 | 6 / 22 / 2 | COIN 77% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| RSI(14) reversion | ETHU | 2.03 | +7.95% | 7 |
| MFI reversion | BITX | 2.00 | +9.64% | 8 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |
| Z-score reversion | ETHU | 1.92 | +8.30% | 8 |
| Squeeze breakout | ETHU | 1.90 | +10.00% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 117.76 | 17.76 | 0 | — | 7.68 | 2.49 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.04 | 14.04 | 52 | 42.3 | 9.59 | 2.02 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.87 | 5.87 | 37 | 54.1 | 0.70 | 0.30 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.64 | 3.90 | -4.07 | 221 |
| 5 | Three white soldiers · 1h | momentum | 102.35 | 2.35 | 36 | 27.8 | 6.85 | 1.71 | -4.14 | 22 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 102.24 | 2.24 | 0 | — | -1.97 | -0.34 | -10.18 | 0 |
| 7 | Copy: Insider buying | copy | 101.69 | 1.69 | 86 | 45.3 | 9.64 | 1.60 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.78 | 0.78 | 0 | — | 1.43 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.85 | -2.15 | 0 | — | -5.37 | -1.14 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.17 | -3.83 | 380 | 35.8 | 1.16 | 0.39 | -9.58 | 245 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 96.14 | -3.86 | 229 | 33.6 | -0.22 | -0.03 | -7.39 | 53 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.37 | -5.63 | 0 | — | -6.98 | -1.24 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.70 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.75 | -13.25 | 637 | 36.1 | -2.82 | -0.74 | -10.11 | 517 |
| 20 | Trend pullback · 1h | trend | 85.25 | -14.74 | 137 | 22.6 | -9.41 | -6.32 | -9.98 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 84.76 | -15.24 | 102 | 19.6 | -7.44 | -2.06 | -13.14 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -6.26 | -1.73 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 79.28 | -20.73 | 28 | 21.4 | -13.47 | -3.39 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.98 | -21.02 | 3 | 0.0 | -7.60 | -0.61 | -27.46 | 1 |
| 26 | Opening range 15m | breakout | 76.77 | -23.23 | 830 | 33.7 | -13.25 | -3.41 | -18.79 | 675 |
| 27 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.86 | -4.22 | -23.53 | 214 |
| 28 | Parabolic SAR · 1h | trend | 75.66 | -24.34 | 292 | 28.8 | -25.06 | -4.14 | -33.80 | 199 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.87 | -3.85 | -24.36 | 137 |
| 30 | Volume breakout · 1h | breakout | 73.07 | -26.93 | 256 | 35.5 | -17.02 | -7.55 | -18.17 | 63 |
| 31 | Keltner breakout · 1h | breakout | 71.92 | -28.08 | 190 | 25.3 | -24.10 | -5.01 | -29.39 | 156 |
| 32 | Connors RSI(2) · 1h | reversion | 71.02 | -28.98 | 295 | 39.3 | -14.13 | -6.91 | -14.24 | 71 |
| 33 | ADX DI cross · 1h | trend | 69.87 | -30.13 | 353 | 20.7 | -36.46 | -5.86 | -41.82 | 311 |
| 34 | Donchian 55/20 · 1h | breakout | 69.60 | -30.40 | 124 | 12.9 | -29.71 | -7.52 | -32.31 | 91 |
| 35 | Ichimoku · 1h | trend | 69.51 | -30.49 | 145 | 14.5 | -22.31 | -5.81 | -24.63 | 89 |
| 36 | Daily: Momentum burst | daily | 68.10 | -31.90 | 41 | 14.6 | -32.72 | -4.15 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 67.46 | -32.54 | 271 | 25.5 | -27.72 | -5.29 | -35.19 | 201 |
| 38 | MACD zero-line · 1h | trend | 67.46 | -32.54 | 252 | 23.0 | -22.07 | -4.09 | -29.22 | 186 |
| 39 | Supertrend · 1h | trend | 66.51 | -33.49 | 280 | 22.1 | -31.02 | -4.85 | -38.09 | 216 |
| 40 | RSI momentum · 1h | momentum | 65.47 | -34.53 | 258 | 17.1 | -36.38 | -6.50 | -41.62 | 189 |
| 41 | Donchian 20/10 · 1h | breakout | 64.99 | -35.01 | 244 | 19.7 | -29.74 | -5.16 | -36.38 | 183 |
| 42 | Max aggression: 1-day momentum ⏸ | meta | 64.23 | -35.77 | 46 | 30.4 | -40.41 | -1.49 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 62.76 | -37.24 | 175 | 10.3 | -28.17 | -6.39 | -33.87 | 118 |
| 44 | Stochastic reversion · 1h | reversion | 62.39 | -37.61 | 600 | 38.3 | -34.40 | -3.36 | -40.68 | 446 |
| 45 | Max aggression: 5-day momentum ⏸ | meta | 61.43 | -38.57 | 37 | 35.1 | -55.81 | -2.09 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 60.93 | -39.07 | 747 | 25.3 | -37.29 | -5.45 | -43.39 | 619 |
| 47 | ROC + volume · 1h | momentum | 59.19 | -40.81 | 603 | 28.0 | -35.56 | -5.47 | -42.08 | 326 |
| 48 | Triple EMA stack · 1h | trend | 59.08 | -40.91 | 231 | 14.7 | -34.22 | -7.20 | -37.39 | 164 |
| 49 | Hold BTC | benchmark | 58.63 | -41.37 | 7 | 14.3 | -43.79 | -4.91 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.01 | -42.99 | 391 | 13.8 | -34.27 | -6.11 | -40.07 | 291 |
| 51 | OBV trend · 1h | momentum | 56.96 | -43.03 | 449 | 19.2 | -43.30 | -8.60 | -46.83 | 219 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.98 | -8.01 | -60.76 | 660 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.74 | -7.96 | -57.27 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.97 | -35.72 | -98.99 | 5450 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.60 | -25.64 | -83.54 | 1359 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.34 | -36.63 | -92.50 | 2268 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.31 | -24.46 | -89.75 | 1825 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.86 | -28.11 | -89.29 | 2154 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.19 | -21.85 | -84.11 | 1773 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.52 | -39.39 | -97.59 | 3315 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.81 | -40.41 | -95.85 | 3216 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.38 | -31.37 | -92.47 | 2187 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.24 | -27.28 | -78.75 | 1515 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -49.50 | -99.73 | 6141 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -49.03 | -6.87 | -54.68 | 499 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.48 | -27.97 | -91.82 | 2433 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.20 | -31.82 | -93.21 | 2992 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -57.10 | -99.77 | 5828 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.10 | -35.85 | -92.20 | 2115 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.61 | -20.80 | -51.90 | 651 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.30 | -24.54 | -83.40 | 1842 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.12 | -9.47 | -61.18 | 1147 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.48 | -45.19 | -96.51 | 3100 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.38 | -3.51 | -41.65 | 239 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -38.34 | -4.84 | -48.15 | 485 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.14 | -51.32 | -99.16 | 5006 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.32 | -20.15 | -69.62 | 1227 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.04 | -36.42 | -94.10 | 2665 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.46 | -3.82 | -41.29 | 426 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.86 | -3.68 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.01 | -28.23 | -82.16 | 1578 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.69 | -99.74 | 6303 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.39 | -28.05 | -92.55 | 2491 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.39 | -22.04 | -86.76 | 1968 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.98 | -27.48 | -91.21 | 2074 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -46.59 | -98.34 | 3982 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.56 | -40.79 | -90.67 | 2263 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.43 | -27.21 | -67.81 | 807 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.59 | -16.03 | -65.96 | 1102 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.53 | -16.44 | -86.69 | 1786 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -44.79 | -98.28 | 4336 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -95.59 | -99.91 | 7985 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.45 | -3.86 | -42.25 | 201 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.68 | -5.02 | -45.36 | 272 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-18T20:30 | ROC + volume · 1h | buy | SPY | 2.57 | — | entry |
| 2026-12-18T20:30 | ROC + volume · 1h | sell | LABU | 2.40 | -0.07 | exit signal |
| 2026-12-18T20:10 | ROC + volume · 1h | buy | SOXL | 2.47 | — | entry |
| 2026-12-18T20:10 | ROC + volume · 1h | sell | NVDA | 2.96 | 0.11 | rebalance down |
| 2026-12-18T20:05 | Volume breakout · 1h | buy | TECL | 5.62 | — | entry |
| 2026-12-18T20:05 | Volume breakout · 1h | sell | GOOGL | 5.62 | -0.00 | target is flat |
| 2026-12-18T19:41 | Donchian 20/10 · 1h | buy | DOGE-USD | 3.42 | — | entry |
| 2026-12-18T19:41 | Donchian 20/10 · 1h | sell | LABU | 3.52 | -0.22 | stop-loss |
| 2026-12-18T19:41 | RSI momentum · 1h | buy | BTC-USD | 3.01 | — | entry |
| 2026-12-18T19:41 | RSI momentum · 1h | sell | LABU | 3.01 | -0.18 | stop-loss |
| 2026-12-18T19:41 | EMA 9/21 cross · 1h | buy | BTC-USD | 1.02 | — | entry |
| 2026-12-18T19:41 | EMA 9/21 cross · 1h | buy | AAPL | 2.48 | — | entry |
| 2026-12-18T19:41 | EMA 9/21 cross · 1h | sell | LABU | 3.50 | -0.21 | stop-loss |
| 2026-12-18T19:35 | Volume breakout · 1h | buy | QQQ | 3.51 | — | entry |
| 2026-12-18T19:35 | Volume breakout · 1h | buy | GOOGL | 5.62 | — | entry |
| 2026-12-18T19:35 | Volume breakout · 1h | sell | TNA | 9.11 | 0.16 | target is flat |
| 2026-12-18T19:30 | OBV trend · 1h | buy | BTC-USD | 3.57 | — | entry |
| 2026-12-18T19:30 | OBV trend · 1h | sell | LABU | 4.00 | -0.10 | exit signal |
| 2026-12-18T19:30 | Trend pullback · 1h | sell | LABU | 20.87 | -0.59 | exit signal |
| 2026-12-18T19:30 | Heikin-Ashi · 1h | buy | PLTR | 3.21 | — | entry |
| 2026-12-18T19:30 | Heikin-Ashi · 1h | buy | NVDA | 3.21 | — | entry |
| 2026-12-18T19:30 | Heikin-Ashi · 1h | buy | GOOGL | 3.21 | — | entry |
| 2026-12-18T19:30 | Heikin-Ashi · 1h | sell | TNA | 5.04 | 0.40 | exit signal |
| 2026-12-18T19:30 | Heikin-Ashi · 1h | sell | IWM | 4.76 | 0.12 | exit signal |
| 2026-12-18T19:30 | MACD zero-line · 1h | buy | BTC-USD | 3.75 | — | entry |
| 2026-12-18T19:30 | MACD zero-line · 1h | sell | LABU | 4.48 | -0.23 | exit signal |
| 2026-12-18T19:00 | Stochastic reversion · 1h | sell | XRP-USD | 15.73 | 0.13 | exit signal |
| 2026-12-18T18:30 | Heikin-Ashi · 1h | buy | ETH-USD | 1.81 | — | entry |
| 2026-12-18T18:30 | Heikin-Ashi · 1h | buy | AMD | 2.77 | — | entry signal |
| 2026-12-18T18:30 | Heikin-Ashi · 1h | buy | AAPL | 2.77 | — | entry |
| 2026-12-18T18:30 | Heikin-Ashi · 1h | sell | MSFT | 3.28 | -0.02 | rebalance down |
| 2026-12-18T18:30 | Heikin-Ashi · 1h | sell | META | 3.33 | 0.01 | rebalance down |
| 2026-12-18T18:15 | Agent | sell | BITX | 15.15 | 0.01 | selected signal exited |
| 2026-12-18T18:10 | Agent | buy | BITX | 15.14 | — | following VWAP reversion, MACD cross |
| 2026-12-18T18:00 | Bollinger breakout · 1h | buy | SOL-USD | 2.63 | — | entry signal |
| 2026-12-18T18:00 | OBV trend · 1h | buy | SOL-USD | 3.18 | — | entry signal |
| 2026-12-18T18:00 | Triple EMA stack · 1h | buy | SOL-USD | 2.51 | — | entry signal |
| 2026-12-18T18:00 | Triple EMA stack · 1h | buy | GOOGL | 3.47 | — | entry |
| 2026-12-18T18:00 | Triple EMA stack · 1h | buy | DOGE-USD | 3.47 | — | entry |
| 2026-12-18T18:00 | Triple EMA stack · 1h | sell | TSLA | 3.16 | 0.11 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-20 20:30:05.000119+00:00 -> 2026-12-18 20:40:05.000119+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
