# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T18:50:05.000164+00:00 · 100503 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.32 (-24.68%)

Closed trades 347, win rate 39.2%, fees £8.73, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | — | — | No insider purchases returned |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-15)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 32.04 · VIX 25.40 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.3, META 5.4, PLTR 4.6, LABU 0.5, ETHU 0.5, MSTR 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 36033 decisions in 3357 calls, $0.4506 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T18:50 | 10 / 18 / 2 | AMD 19%, TECL 17%, SOXL 16%, TNA 15% |  |
| Breezy | 2026-12-16T18:50 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-16T18:50 | 9 / 19 / 2 | BITX 77% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| CCI reversion | SQQQ | 2.44 | +9.20% | 12 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| RSI(14) reversion | ETHU | 1.93 | +7.47% | 7 |
| Z-score reversion | ETHU | 1.93 | +8.36% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.96 | 14.96 | 0 | — | 5.97 | 2.03 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 11.26 | 2.18 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 102.44 | 2.44 | 36 | 52.8 | 1.98 | 0.48 | -20.83 | 26 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 10.90 | 3.33 | -4.07 | 205 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.83 | -0.17 | 0 | — | -4.35 | -0.92 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.76 | -3.24 | 0 | — | -3.00 | -0.47 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.78 | -2.75 | -3.80 | 1 |
| 11 | Hold SPY | benchmark | 94.25 | -5.75 | 0 | — | -9.75 | -2.35 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 90.60 | -9.40 | 347 | 32.0 | -5.94 | -2.19 | -9.05 | 184 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 89.83 | -10.17 | 220 | 31.4 | -7.84 | -6.78 | -7.84 | 44 |
| 14 | Copy: Congress Democrats (NANC) | copy | 89.74 | -10.26 | 0 | — | -11.83 | -2.40 | -14.21 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.22 | -2.71 | -11.12 | 1 |
| 18 | Opening range 30m | breakout | 85.24 | -14.76 | 611 | 34.7 | -5.82 | -1.72 | -10.11 | 490 |
| 19 | Trend pullback · 1h | trend | 84.82 | -15.18 | 134 | 22.4 | -9.93 | -7.57 | -9.97 | 22 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.99 | -1.28 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 80.79 | -19.21 | 101 | 19.8 | -13.35 | -4.60 | -14.46 | 63 |
| 22 | Agent (aggressive) | meta | 80.10 | -19.89 | 159 | 40.9 | -4.53 | -1.22 | -11.73 | 91 |
| 23 | Daily: Bullish score | daily | 79.19 | -20.81 | 27 | 22.2 | -14.78 | -3.78 | -15.43 | 18 |
| 24 | Agent | meta | 75.32 | -24.68 | 347 | 39.2 | -19.13 | -4.03 | -23.45 | 217 |
| 25 | Opening range 15m | breakout | 74.44 | -25.56 | 800 | 32.4 | -16.39 | -4.54 | -18.78 | 642 |
| 26 | VWAP reversion · 1h | reversion | 73.96 | -26.04 | 235 | 39.6 | -22.80 | -4.07 | -24.36 | 138 |
| 27 | Copy: Cathie Wood (ARKK) | copy | 73.58 | -26.42 | 3 | 0.0 | -17.50 | -1.88 | -27.46 | 1 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.17 | -27.83 | 238 | 34.0 | -19.33 | -8.48 | -19.42 | 52 |
| 30 | Parabolic SAR · 1h | trend | 69.69 | -30.31 | 287 | 28.9 | -30.63 | -6.51 | -33.64 | 194 |
| 31 | Keltner breakout · 1h | breakout | 68.43 | -31.57 | 182 | 24.7 | -31.19 | -7.04 | -32.42 | 134 |
| 32 | Donchian 55/20 · 1h | breakout | 67.95 | -32.05 | 120 | 13.3 | -32.22 | -8.36 | -32.88 | 80 |
| 33 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.35 | -6.92 | -27.51 | 95 |
| 34 | ADX DI cross · 1h | trend | 65.34 | -34.66 | 345 | 20.3 | -43.05 | -7.70 | -44.24 | 284 |
| 35 | Daily: Momentum burst | daily | 64.76 | -35.24 | 40 | 15.0 | -37.00 | -4.98 | -37.69 | 31 |
| 36 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -57.21 | -3.37 | -61.17 | 35 |
| 37 | Supertrend · 1h | trend | 62.31 | -37.69 | 274 | 21.5 | -35.19 | -6.08 | -37.92 | 188 |
| 38 | Bollinger breakout · 1h | breakout | 61.74 | -38.26 | 266 | 24.8 | -35.59 | -8.73 | -37.40 | 187 |
| 39 | MACD zero-line · 1h | trend | 60.87 | -39.13 | 246 | 21.5 | -29.31 | -6.82 | -30.22 | 169 |
| 40 | RSI momentum · 1h | momentum | 59.92 | -40.08 | 251 | 16.7 | -38.72 | -7.73 | -39.44 | 176 |
| 41 | Max aggression: 5-day momentum ⏸ | meta | 59.60 | -40.40 | 36 | 33.3 | -67.06 | -3.58 | -70.70 | 24 |
| 42 | Donchian 20/10 · 1h | breakout | 59.35 | -40.65 | 237 | 19.4 | -36.81 | -7.19 | -38.75 | 173 |
| 43 | EMA 20/50 cross · 1h | trend | 59.18 | -40.82 | 172 | 9.9 | -38.65 | -8.10 | -39.02 | 112 |
| 44 | Stochastic reversion · 1h | reversion | 59.12 | -40.88 | 571 | 35.4 | -39.98 | -4.29 | -41.87 | 449 |
| 45 | Hold BTC | benchmark | 55.84 | -44.16 | 7 | 14.3 | -47.58 | -5.53 | -51.56 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 55.81 | -44.19 | 734 | 24.4 | -45.02 | -7.88 | -45.76 | 601 |
| 47 | Triple EMA stack · 1h | trend | 55.64 | -44.36 | 226 | 13.7 | -39.66 | -8.20 | -39.89 | 146 |
| 48 | OBV trend · 1h | momentum | 54.19 | -45.81 | 438 | 18.9 | -47.19 | -9.83 | -47.19 | 206 |
| 49 | ROC + volume · 1h | momentum | 53.72 | -46.28 | 579 | 26.8 | -43.15 | -7.89 | -44.34 | 310 |
| 50 | EMA 9/21 cross · 1h | trend | 53.29 | -46.71 | 383 | 13.3 | -41.78 | -8.52 | -42.72 | 280 |
| 51 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.43 | -9.97 | -61.34 | 667 |
| 52 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.65 | -9.23 | -57.06 | 594 |
| 53 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.13 | -39.44 | -99.14 | 5427 |
| 54 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.20 | -30.18 | -84.47 | 1373 |
| 55 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.94 | -40.07 | -93.10 | 2255 |
| 56 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.47 | -26.90 | -90.59 | 1835 |
| 57 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.78 | -31.07 | -89.93 | 2137 |
| 58 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.03 | -23.81 | -84.43 | 1720 |
| 59 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -42.97 | -97.85 | 3306 |
| 60 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.09 | -42.38 | -96.16 | 3162 |
| 61 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.81 | -30.76 | -91.92 | 2059 |
| 62 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.03 | -28.66 | -79.69 | 1458 |
| 63 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -54.08 | -99.76 | 6255 |
| 64 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.01 | -8.52 | -55.17 | 493 |
| 65 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.39 | -31.77 | -92.50 | 2384 |
| 66 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.10 | -33.04 | -93.15 | 2911 |
| 67 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.49 | -99.78 | 5827 |
| 68 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.43 | -37.12 | -92.49 | 2118 |
| 69 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.35 | -21.43 | -52.50 | 644 |
| 70 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.98 | -24.17 | -83.25 | 1779 |
| 71 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -62.65 | -12.32 | -63.38 | 1155 |
| 72 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.67 | -46.43 | -96.71 | 3006 |
| 73 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.17 | -3.98 | -41.99 | 220 |
| 74 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.84 | -7.07 | -48.41 | 485 |
| 75 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -53.35 | -99.23 | 5076 |
| 76 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 77 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.99 | -20.91 | -70.50 | 1192 |
| 78 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.32 | -37.61 | -94.41 | 2604 |
| 79 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.29 | -4.91 | -42.74 | 439 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.93 | -4.99 | -45.17 | 262 |
| 81 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.68 | -29.35 | -82.88 | 1538 |
| 82 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.60 | -99.77 | 6349 |
| 83 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.97 | -29.35 | -93.09 | 2532 |
| 84 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.27 | -22.44 | -87.46 | 2020 |
| 85 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.99 | -29.58 | -92.14 | 2138 |
| 86 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.41 | -47.92 | -98.44 | 4019 |
| 87 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -91.01 | -42.99 | -91.15 | 2215 |
| 88 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.69 | -27.65 | -67.04 | 770 |
| 89 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.59 | -20.28 | -67.78 | 1062 |
| 90 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.17 | -16.85 | -87.45 | 1887 |
| 91 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.35 | -45.43 | -98.37 | 4399 |
| 92 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.59 | -99.92 | 7842 |
| 93 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 94 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.53 | -5.62 | -42.26 | 193 |
| 95 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.39 | -5.61 | -44.83 | 277 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T18:50 | Day trade: Stocks in Play ORB | buy | TECL | 22.46 | — | entry |
| 2026-12-16T18:50 | Day trade: Stocks in Play ORB | buy | SOXL | 22.46 | — | entry |
| 2026-12-16T18:50 | Agent (aggressive) | sell | SQQQ | 39.42 | -1.26 | selected signal exited |
| 2026-12-16T18:50 | Agent | sell | SQQQ | 14.63 | -0.47 | selected signal exited |
| 2026-12-16T18:50 | ROC + volume · 1h | buy | PLTR | 2.73 | — | rebalance up |
| 2026-12-16T18:50 | ROC + volume · 1h | buy | META | 2.78 | — | rebalance up |
| 2026-12-16T18:50 | ROC + volume · 1h | sell | SQQQ | 10.36 | -0.29 | stop-loss |
| 2026-12-16T18:40 | Day trade: Open breakout · TQQQ/SQQQ | sell | SQQQ | 102.44 | -3.37 | target is flat |
| 2026-12-16T18:40 | Opening range 15m | sell | SQQQ | 8.17 | -0.12 | exit signal |
| 2026-12-16T18:35 | Agent | sell | ETHU | 30.57 | 0.37 | selected signal exited |
| 2026-12-16T18:30 | EMA 9/21 cross · 1h | buy | SOXL | 6.13 | — | entry signal |
| 2026-12-16T18:30 | EMA 9/21 cross · 1h | sell | TSLA | 2.80 | 0.03 | rebalance down |
| 2026-12-16T18:30 | EMA 9/21 cross · 1h | sell | AMD | 2.66 | 0.00 | rebalance down |
| 2026-12-16T18:20 | Opening range 30m | buy | MSFT | 1.97 | — | entry |
| 2026-12-16T18:20 | Opening range 30m | buy | AAPL | 10.55 | — | entry |
| 2026-12-16T18:20 | Opening range 30m | sell | PLTR | 12.52 | -0.16 | stop-loss |
| 2026-12-16T18:00 | Agent (rotation) | sell | MELI | 3.82 | 0.03 | selected signal exited |
| 2026-12-16T18:00 | Agent (rotation) | sell | BPRE | 3.81 | -0.00 | selected signal exited |
| 2026-12-16T18:00 | Copy: Insider buying | buy | HOOD | 11.96 | — | entry |
| 2026-12-16T18:00 | Copy: Insider buying | buy | FLG | 11.99 | — | entry |
| 2026-12-16T18:00 | Copy: Insider buying | sell | MELI | 11.97 | 0.05 | target is flat |
| 2026-12-16T18:00 | Copy: Insider buying | sell | BPRE | 11.99 | -0.03 | target is flat |
| 2026-12-16T18:00 | VWAP reversion · 1h | buy | ETH-USD | 18.22 | — | entry signal |
| 2026-12-16T17:55 | Opening range 15m | buy | TNA | 4.25 | — | rebalance up |
| 2026-12-16T17:55 | Opening range 15m | buy | MSFT | 8.23 | — | entry |
| 2026-12-16T17:55 | Opening range 15m | buy | AAPL | 8.23 | — | entry signal |
| 2026-12-16T17:55 | Opening range 15m | sell | UPRO | 4.21 | 0.01 | rebalance down |
| 2026-12-16T17:55 | Opening range 15m | sell | SQQQ | 4.03 | -0.03 | rebalance down |
| 2026-12-16T17:55 | Opening range 15m | sell | SPY | 4.14 | 0.00 | rebalance down |
| 2026-12-16T17:55 | Opening range 15m | sell | LABU | 4.24 | 0.05 | rebalance down |
| 2026-12-16T17:55 | Opening range 15m | sell | GOOGL | 4.10 | -0.01 | rebalance down |
| 2026-12-16T17:30 | Opening range 15m | buy | TNA | 1.63 | — | entry |
| 2026-12-16T17:30 | Opening range 15m | buy | IWM | 10.56 | — | entry |
| 2026-12-16T17:30 | Opening range 15m | sell | PLTR | 12.19 | -0.15 | exit signal |
| 2026-12-16T17:10 | Agent (aggressive) | buy | SQQQ | 40.68 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-16T17:10 | Agent | buy | SQQQ | 15.09 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-16T17:05 | Opening range 30m | buy | TNA | 11.47 | — | entry signal |
| 2026-12-16T17:05 | Opening range 30m | buy | IWM | 12.09 | — | entry signal |
| 2026-12-16T17:05 | Opening range 30m | sell | UPRO | 9.13 | 0.02 | rebalance down |
| 2026-12-16T17:05 | Opening range 30m | sell | SPY | 4.84 | -0.00 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
