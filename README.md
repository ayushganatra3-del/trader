# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T17:00:05.000097+00:00 · 90431 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.14 (-24.86%)

Closed trades 310, win rate 37.4%, fees £7.98, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-09 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-08)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 21.83 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.4, META 6.1, SQQQ 5.5, LABU 4.8, AAPL 4.6, AMZN 4.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 23274 decisions in 2670 calls, $0.2977 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T17:00 | 1 / 4 / 26 | cash |  |
| Breezy | 2026-12-09T17:00 | 0 / 24 / 7 | cash |  |
| Boozy | 2026-12-09T17:00 | 4 / 19 / 8 | BITX 62% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.54 | +2.90% | 12 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Stochastic reversion | AMZN | 2.10 | +1.05% | 11 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |
| Stochastic reversion | LABU | 2.04 | +10.53% | 12 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.01 | 17.01 | 32 | 59.4 | 17.58 | 2.69 | -9.06 | 28 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.36 | 15.36 | 0 | — | 11.90 | 4.05 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.33 | 4.33 | 0 | — | 3.44 | 0.92 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.70 | 0.70 | 264 | 32.2 | 9.15 | 2.93 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.57 | -1.43 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.98 | -3.02 | 75 | 49.3 | 4.98 | 0.97 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 11 | Hold SPY | benchmark | 95.35 | -4.66 | 0 | — | -6.43 | -1.65 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.63 | -4.28 | -6.05 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 94.52 | -5.47 | 201 | 33.3 | -4.20 | -4.81 | -5.57 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.90 | -6.10 | 51 | 25.5 | -6.55 | -0.79 | -20.88 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.72 | -8.28 | 0 | — | -10.47 | -2.15 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 91.54 | -8.46 | 320 | 33.4 | -2.04 | -0.47 | -7.63 | 236 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.37 | -12.63 | 129 | 22.5 | -4.45 | -3.53 | -6.72 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.22 | -4.28 | -17.31 | 1 |
| 20 | Opening range 30m | breakout | 86.39 | -13.61 | 574 | 35.2 | -2.53 | -0.66 | -10.11 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.50 | -18.50 | 94 | 21.3 | -15.10 | -5.10 | -16.10 | 61 |
| 23 | Daily: Bullish score | daily | 80.04 | -19.96 | 25 | 20.0 | -14.46 | -3.89 | -17.88 | 19 |
| 24 | Agent (aggressive) | meta | 79.29 | -20.71 | 143 | 38.5 | -8.51 | -2.17 | -13.17 | 94 |
| 25 | Opening range 15m | breakout | 77.15 | -22.84 | 745 | 33.2 | -13.62 | -3.59 | -17.29 | 670 |
| 26 | VWAP reversion · 1h | reversion | 76.46 | -23.54 | 210 | 40.0 | -22.37 | -3.99 | -25.43 | 147 |
| 27 | Max aggression: 5-day momentum | meta | 75.61 | -24.39 | 31 | 38.7 | -52.87 | -2.22 | -67.33 | 22 |
| 28 | Agent | meta | 75.14 | -24.86 | 310 | 37.4 | -22.67 | -4.81 | -24.37 | 207 |
| 29 | Parabolic SAR · 1h | trend | 73.78 | -26.22 | 264 | 29.5 | -27.62 | -5.78 | -30.01 | 196 |
| 30 | Volume breakout · 1h | breakout | 73.05 | -26.95 | 230 | 34.3 | -19.16 | -8.50 | -19.47 | 58 |
| 31 | Connors RSI(2) · 1h | reversion | 72.80 | -27.20 | 275 | 39.6 | -16.78 | -6.80 | -18.01 | 71 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 72.78 | -27.22 | 3 | 0.0 | -17.45 | -1.98 | -30.17 | 1 |
| 33 | Max aggression: 1-day momentum | meta | 71.88 | -28.12 | 40 | 27.5 | -55.56 | -3.33 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 71.30 | -28.70 | 314 | 22.0 | -38.06 | -6.52 | -39.44 | 304 |
| 35 | Ichimoku · 1h | trend | 70.78 | -29.22 | 134 | 15.7 | -26.12 | -6.48 | -26.40 | 103 |
| 36 | Keltner breakout · 1h | breakout | 70.36 | -29.64 | 172 | 25.0 | -28.95 | -6.66 | -28.95 | 145 |
| 37 | Donchian 55/20 · 1h | breakout | 70.01 | -29.99 | 112 | 13.4 | -32.40 | -7.91 | -32.80 | 82 |
| 38 | Daily: Momentum burst | daily | 67.74 | -32.26 | 36 | 16.7 | -33.32 | -4.44 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.58 | -33.42 | 255 | 21.6 | -36.68 | -6.21 | -37.92 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 65.00 | -35.00 | 250 | 25.2 | -32.23 | -7.94 | -33.42 | 196 |
| 41 | Hold BTC | benchmark | 64.12 | -35.88 | 6 | 0.0 | -37.27 | -4.16 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.54 | -37.46 | 231 | 22.1 | -31.10 | -7.09 | -32.49 | 190 |
| 43 | RSI momentum · 1h | momentum | 62.21 | -37.78 | 233 | 17.6 | -39.17 | -7.80 | -39.45 | 191 |
| 44 | Donchian 20/10 · 1h | breakout | 61.74 | -38.26 | 218 | 19.7 | -35.39 | -6.84 | -36.33 | 183 |
| 45 | Stochastic reversion · 1h | reversion | 61.55 | -38.45 | 507 | 37.7 | -40.71 | -4.32 | -43.98 | 433 |
| 46 | EMA 20/50 cross · 1h | trend | 61.48 | -38.52 | 161 | 8.7 | -32.83 | -7.87 | -34.05 | 118 |
| 47 | Heikin-Ashi · 1h | trend | 60.95 | -39.05 | 667 | 24.6 | -42.03 | -7.05 | -45.13 | 608 |
| 48 | OBV trend · 1h | momentum | 60.56 | -39.44 | 398 | 19.3 | -38.42 | -8.76 | -39.71 | 208 |
| 49 | Triple EMA stack · 1h | trend | 59.36 | -40.64 | 208 | 14.4 | -38.82 | -9.21 | -39.66 | 156 |
| 50 | ROC + volume · 1h | momentum | 59.25 | -40.75 | 535 | 27.9 | -35.21 | -6.20 | -35.68 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 57.47 | -42.53 | 358 | 14.0 | -39.75 | -7.91 | -40.60 | 289 |
| 52 | MACD cross · 1h | trend | 55.44 | -44.56 | 573 | 22.2 | -52.07 | -8.31 | -56.73 | 503 |
| 53 | MFI reversion · 1h | reversion | 54.58 | -45.42 | 650 | 32.8 | -39.89 | -5.63 | -44.73 | 182 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.93 | -8.89 | -57.48 | 664 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.68 | -8.95 | -58.78 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -36.85 | -98.98 | 5385 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.76 | -28.60 | -83.25 | 1362 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.03 | -39.23 | -93.17 | 2333 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.50 | -25.51 | -90.84 | 1841 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.52 | -29.51 | -89.71 | 2186 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.03 | -24.78 | -86.11 | 1828 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -41.99 | -97.86 | 3318 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.01 | -41.87 | -96.01 | 3251 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.31 | -32.52 | -92.40 | 2159 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.00 | -28.23 | -79.19 | 1504 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -54.21 | -99.72 | 6167 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.47 | -31.84 | -92.54 | 2462 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.77 | -35.30 | -93.77 | 3007 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -57.99 | -99.77 | 5881 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.27 | -37.39 | -92.27 | 2126 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.01 | -18.39 | -50.17 | 661 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.68 | -22.57 | -80.81 | 1746 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.07 | -11.17 | -60.35 | 1148 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.74 | -47.39 | -96.77 | 3080 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.29 | -4.92 | -46.88 | 195 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.21 | -6.98 | -51.28 | 496 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -53.27 | -99.18 | 5041 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.75 | -21.00 | -70.07 | 1209 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.84 | -37.88 | -93.87 | 2625 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.46 | -4.10 | -47.33 | 261 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.21 | -4.78 | -45.03 | 444 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.47 | -28.65 | -82.52 | 1602 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -59.22 | -99.74 | 6349 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.62 | -28.98 | -92.62 | 2469 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.28 | -20.74 | -85.33 | 2002 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.66 | -28.84 | -91.68 | 2106 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.31 | -47.35 | -98.31 | 3954 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.06 | -40.82 | -90.14 | 2169 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.20 | -26.91 | -66.22 | 780 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.76 | -19.11 | -68.33 | 1106 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.61 | -16.28 | -86.37 | 1782 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.19 | -47.23 | -98.19 | 4334 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -88.36 | -99.91 | 8026 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.35 | -4.71 | -45.36 | 271 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T17:00 | Agent (rotation) | buy | MSTR | 4.87 | — | rebalance up |
| 2026-12-09T17:00 | Agent (rotation) | buy | AMD | 4.83 | — | rebalance up |
| 2026-12-09T17:00 | Agent (rotation) | sell | TQQQ | 3.76 | -0.08 | selected signal exited |
| 2026-12-09T17:00 | Agent (rotation) | sell | TECL | 3.75 | -0.09 | selected signal exited |
| 2026-12-09T17:00 | Agent (rotation) | sell | SOXL | 2.71 | -0.10 | selected signal exited |
| 2026-12-09T17:00 | Agent (rotation) | sell | QQQ | 3.80 | -0.03 | selected signal exited |
| 2026-12-09T17:00 | Agent | sell | LABU | 14.91 | -0.15 | selected signal exited |
| 2026-12-09T17:00 | Heikin-Ashi · 1h | buy | SPY | 1.84 | — | entry |
| 2026-12-09T17:00 | Heikin-Ashi · 1h | buy | LABU | 4.06 | — | entry |
| 2026-12-09T17:00 | Heikin-Ashi · 1h | sell | XRP-USD | 2.14 | -0.05 | exit signal |
| 2026-12-09T17:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 3.77 | -0.08 | exit signal |
| 2026-12-09T17:00 | Opening range 30m | buy | MSTR | 10.74 | — | rebalance up |
| 2026-12-09T17:00 | Opening range 30m | buy | BITX | 10.73 | — | rebalance up |
| 2026-12-09T17:00 | Opening range 30m | buy | AMD | 10.70 | — | rebalance up |
| 2026-12-09T17:00 | Opening range 30m | sell | TQQQ | 10.75 | -0.22 | stop-loss |
| 2026-12-09T17:00 | Opening range 30m | sell | TECL | 10.74 | -0.24 | stop-loss |
| 2026-12-09T17:00 | Opening range 30m | sell | SOXL | 10.62 | -0.30 | stop-loss |
| 2026-12-09T17:00 | Opening range 30m | sell | QQQ | 10.90 | -0.08 | stop-loss |
| 2026-12-09T17:00 | Opening range 15m | buy | SOXL | 5.17 | — | rebalance up |
| 2026-12-09T17:00 | Opening range 15m | sell | TQQQ | 6.99 | -0.11 | stop-loss |
| 2026-12-09T17:00 | Opening range 15m | sell | QQQ | 5.99 | -0.03 | stop-loss |
| 2026-12-09T16:55 | Agent (rotation) | sell | ETHU | 2.73 | -0.07 | selected signal exited |
| 2026-12-09T16:55 | Squeeze breakout · 1h | sell | XRP-USD | 20.51 | -0.07 | stop-loss |
| 2026-12-09T16:55 | Bollinger breakout · 1h | buy | MSTR | 4.97 | — | rebalance up |
| 2026-12-09T16:55 | Bollinger breakout · 1h | sell | XRP-USD | 8.11 | -0.03 | stop-loss |
| 2026-12-09T16:55 | Opening range 30m | sell | ETHU | 10.71 | -0.32 | stop-loss |
| 2026-12-09T16:50 | Trend pullback · 1h | sell | LABU | 21.68 | -0.20 | target is flat |
| 2026-12-09T16:45 | Bollinger breakout · 1h | buy | MSTR | 3.19 | — | entry |
| 2026-12-09T16:45 | Bollinger breakout · 1h | buy | COIN | 4.07 | — | rebalance up |
| 2026-12-09T16:45 | Bollinger breakout · 1h | sell | DOGE-USD | 7.26 | -0.01 | stop-loss |
| 2026-12-09T16:40 | Agent | buy | LABU | 15.06 | — | following Connors RSI(2), Stochastic reversion |
| 2026-12-09T16:35 | Gap and go | sell | LABU | 24.55 | -0.10 | stop-loss |
| 2026-12-09T16:30 | MFI reversion · 1h | sell | TQQQ | 13.64 | 0.19 | exit signal |
| 2026-12-09T16:30 | MFI reversion · 1h | sell | QQQ | 13.60 | 0.01 | exit signal |
| 2026-12-09T16:30 | Stochastic reversion · 1h | buy | GOOGL | 6.19 | — | entry signal |
| 2026-12-09T16:30 | Connors RSI(2) · 1h | buy | META | 18.19 | — | entry signal |
| 2026-12-09T16:30 | OBV trend · 1h | sell | META | 5.97 | -0.11 | exit signal |
| 2026-12-09T16:30 | ROC + volume · 1h | sell | META | 3.30 | -0.07 | exit signal |
| 2026-12-09T16:30 | ADX DI cross · 1h | sell | MSFT | 5.12 | -0.14 | exit signal |
| 2026-12-09T16:30 | MACD cross · 1h | buy | IWM | 2.42 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 17:00:05.000097+00:00 -> 2026-12-09 17:10:05.000097+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
