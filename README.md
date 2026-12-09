# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T18:30:05.000146+00:00 · 90505 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.26 (-24.74%)

Closed trades 311, win rate 37.6%, fees £8.00, max drawdown -26.28%.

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

Today: 29883 decisions in 2892 calls, $0.3748 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T18:30 | 8 / 19 / 2 | SOXL 14% |  |
| Breezy | 2026-12-09T18:30 | 0 / 27 / 2 | cash |  |
| Boozy | 2026-12-09T18:30 | 11 / 17 / 1 | COIN 79% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.69 | 17.69 | 32 | 59.4 | 18.18 | 2.78 | -9.19 | 28 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.08 | 15.08 | 0 | — | 11.44 | 3.92 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.41 | 4.41 | 0 | — | 3.33 | 0.93 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.76 | 2.84 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.63 | -1.37 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Copy: Insider buying | copy | 96.31 | -3.69 | 77 | 48.1 | 4.01 | 0.82 | -13.09 | 71 |
| 11 | Hold SPY | benchmark | 95.46 | -4.54 | 0 | — | -6.52 | -1.63 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.62 | -4.28 | -6.05 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 94.94 | -5.06 | 201 | 33.3 | -3.83 | -3.95 | -5.57 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.45 | -5.55 | 51 | 25.5 | -6.06 | -0.71 | -20.99 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.47 | -8.53 | 0 | — | -10.90 | -2.24 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 91.42 | -8.57 | 322 | 33.2 | -2.20 | -0.51 | -7.99 | 236 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.37 | -12.62 | 129 | 22.5 | -4.45 | -3.54 | -6.72 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.21 | -4.28 | -17.31 | 1 |
| 20 | Opening range 30m | breakout | 86.81 | -13.19 | 574 | 35.2 | -2.11 | -0.54 | -10.11 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.53 | -18.47 | 95 | 21.1 | -13.86 | -5.02 | -14.86 | 59 |
| 23 | Daily: Bullish score | daily | 80.14 | -19.86 | 25 | 20.0 | -14.97 | -3.87 | -17.94 | 19 |
| 24 | Agent (aggressive) | meta | 79.29 | -20.71 | 143 | 38.5 | -8.51 | -2.17 | -13.17 | 94 |
| 25 | Opening range 15m | breakout | 77.51 | -22.49 | 748 | 33.0 | -13.26 | -3.49 | -17.29 | 670 |
| 26 | VWAP reversion · 1h | reversion | 76.46 | -23.54 | 210 | 40.0 | -22.62 | -4.05 | -25.67 | 147 |
| 27 | Max aggression: 5-day momentum | meta | 75.96 | -24.04 | 31 | 38.7 | -52.69 | -2.20 | -67.33 | 22 |
| 28 | Agent | meta | 75.26 | -24.74 | 311 | 37.6 | -22.55 | -4.78 | -24.37 | 208 |
| 29 | Parabolic SAR · 1h | trend | 73.82 | -26.18 | 265 | 29.4 | -27.43 | -5.75 | -29.88 | 195 |
| 30 | Volume breakout · 1h | breakout | 73.18 | -26.82 | 231 | 34.2 | -19.03 | -8.48 | -20.16 | 58 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 72.84 | -27.16 | 3 | 0.0 | -17.62 | -1.97 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.83 | -27.17 | 276 | 39.5 | -16.78 | -6.80 | -18.01 | 72 |
| 33 | Max aggression: 1-day momentum | meta | 72.31 | -27.69 | 40 | 27.5 | -55.32 | -3.30 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 71.55 | -28.45 | 319 | 21.6 | -38.12 | -6.51 | -39.72 | 303 |
| 35 | Ichimoku · 1h | trend | 70.77 | -29.23 | 136 | 15.4 | -26.24 | -6.51 | -26.63 | 103 |
| 36 | Donchian 55/20 · 1h | breakout | 70.19 | -29.81 | 113 | 13.3 | -32.28 | -7.86 | -32.85 | 82 |
| 37 | Keltner breakout · 1h | breakout | 70.18 | -29.82 | 175 | 25.1 | -28.18 | -6.37 | -28.67 | 146 |
| 38 | Daily: Momentum burst | daily | 67.66 | -32.34 | 36 | 16.7 | -33.43 | -4.46 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.70 | -33.30 | 255 | 21.6 | -35.53 | -6.04 | -36.93 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 65.11 | -34.90 | 251 | 25.1 | -32.00 | -7.85 | -33.42 | 196 |
| 41 | Hold BTC | benchmark | 64.28 | -35.72 | 6 | 0.0 | -38.06 | -4.13 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.69 | -37.31 | 231 | 22.1 | -31.57 | -7.24 | -33.16 | 191 |
| 43 | RSI momentum · 1h | momentum | 62.32 | -37.68 | 233 | 17.6 | -39.48 | -7.89 | -39.82 | 192 |
| 44 | Donchian 20/10 · 1h | breakout | 61.83 | -38.17 | 219 | 19.6 | -35.29 | -6.81 | -36.31 | 183 |
| 45 | Stochastic reversion · 1h | reversion | 61.67 | -38.33 | 507 | 37.7 | -39.17 | -4.00 | -42.72 | 432 |
| 46 | EMA 20/50 cross · 1h | trend | 61.62 | -38.38 | 161 | 8.7 | -33.52 | -8.04 | -34.85 | 119 |
| 47 | Heikin-Ashi · 1h | trend | 61.12 | -38.88 | 676 | 25.0 | -41.58 | -6.94 | -44.84 | 611 |
| 48 | OBV trend · 1h | momentum | 60.66 | -39.34 | 398 | 19.3 | -38.56 | -8.79 | -39.86 | 209 |
| 49 | Triple EMA stack · 1h | trend | 59.49 | -40.51 | 208 | 14.4 | -38.61 | -9.11 | -39.56 | 155 |
| 50 | ROC + volume · 1h | momentum | 59.45 | -40.55 | 537 | 27.7 | -34.25 | -6.01 | -34.90 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 57.58 | -42.42 | 358 | 14.0 | -39.09 | -7.85 | -40.02 | 290 |
| 52 | MACD cross · 1h | trend | 55.59 | -44.41 | 574 | 22.3 | -51.65 | -8.21 | -56.57 | 505 |
| 53 | MFI reversion · 1h | reversion | 54.58 | -45.42 | 650 | 32.8 | -39.72 | -5.65 | -44.26 | 182 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.55 | -9.01 | -57.99 | 681 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.26 | -8.94 | -58.45 | 587 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -36.91 | -98.98 | 5362 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.72 | -28.55 | -83.20 | 1362 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.08 | -39.46 | -93.21 | 2338 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.53 | -25.63 | -90.84 | 1845 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.69 | -29.71 | -89.81 | 2184 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.94 | -24.86 | -85.97 | 1823 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.82 | -42.02 | -97.85 | 3321 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.99 | -42.05 | -95.99 | 3243 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.37 | -32.71 | -92.38 | 2166 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.96 | -28.29 | -79.12 | 1502 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -54.55 | -99.72 | 6182 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.57 | -32.05 | -92.57 | 2452 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.67 | -34.92 | -93.70 | 3008 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.20 | -99.78 | 5901 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.28 | -37.41 | -92.29 | 2128 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.02 | -18.39 | -50.13 | 658 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.03 | -22.71 | -81.07 | 1742 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.01 | -11.14 | -60.31 | 1152 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.74 | -47.67 | -96.75 | 3075 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -25.00 | -2.77 | -34.74 | 206 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.46 | -6.85 | -50.78 | 494 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -53.72 | -99.19 | 5067 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.54 | -20.95 | -69.86 | 1195 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.85 | -37.97 | -93.86 | 2624 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.37 | -4.08 | -47.33 | 261 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.13 | -4.57 | -43.12 | 439 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.74 | -28.84 | -82.74 | 1597 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -59.55 | -99.75 | 6361 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.61 | -28.94 | -92.62 | 2473 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.27 | -20.76 | -85.35 | 1991 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.66 | -28.85 | -91.71 | 2112 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -47.45 | -98.32 | 3973 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.16 | -41.34 | -90.17 | 2174 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.70 | -27.43 | -66.71 | 773 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.77 | -19.36 | -68.21 | 1100 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.59 | -16.23 | -86.37 | 1782 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.19 | -47.25 | -98.20 | 4351 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -88.95 | -99.91 | 8006 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.38 | -5.17 | -48.00 | 282 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T18:30 | Agent (rotation) | sell | JBS | 4.31 | -0.16 | selected signal exited |
| 2026-12-09T18:30 | Copy: Insider buying | sell | JBS | 13.71 | -0.52 | target is flat |
| 2026-12-09T18:30 | Stochastic reversion · 1h | buy | META | 2.95 | — | entry signal |
| 2026-12-09T18:30 | Connors RSI(2) · 1h | buy | AMZN | 18.21 | — | entry signal |
| 2026-12-09T18:30 | Heikin-Ashi · 1h | buy | ETHU | 4.64 | — | rebalance up |
| 2026-12-09T18:30 | Heikin-Ashi · 1h | buy | BTC-USD | 4.36 | — | rebalance up |
| 2026-12-09T18:30 | Heikin-Ashi · 1h | buy | BITX | 3.22 | — | rebalance up |
| 2026-12-09T18:30 | Heikin-Ashi · 1h | sell | TQQQ | 5.52 | 0.03 | exit signal |
| 2026-12-09T18:30 | Heikin-Ashi · 1h | sell | TECL | 5.53 | 0.04 | exit signal |
| 2026-12-09T18:30 | Heikin-Ashi · 1h | sell | QQQ | 5.49 | -0.00 | exit signal |
| 2026-12-09T18:30 | Heikin-Ashi · 1h | sell | LABU | 4.08 | 0.02 | exit signal |
| 2026-12-09T18:30 | MACD cross · 1h | buy | SOL-USD | 2.42 | — | entry |
| 2026-12-09T18:30 | MACD cross · 1h | buy | LABU | 2.42 | — | entry signal |
| 2026-12-09T18:30 | MACD cross · 1h | sell | MSFT | 4.35 | 0.06 | exit signal |
| 2026-12-09T18:13 | Agent (rotation) | sell | LRN | 4.43 | -0.04 | selected signal exited |
| 2026-12-09T18:13 | Copy: Insider buying | buy | BHVN | 13.79 | — | entry |
| 2026-12-09T18:13 | Copy: Insider buying | sell | LRN | 13.87 | -0.13 | target is flat |
| 2026-12-09T18:05 | Agent | sell | LABU | 15.14 | 0.11 | selected signal exited |
| 2026-12-09T18:00 | ROC + volume · 1h | buy | DOGE-USD | 3.70 | — | entry signal |
| 2026-12-09T18:00 | Heikin-Ashi · 1h | buy | SOXL | 3.10 | — | rebalance up |
| 2026-12-09T18:00 | Heikin-Ashi · 1h | sell | SOL-USD | 3.78 | -0.07 | exit signal |
| 2026-12-09T18:00 | Heikin-Ashi · 1h | sell | ETH-USD | 3.41 | 0.02 | exit signal |
| 2026-12-09T18:00 | Ichimoku · 1h | buy | XRP-USD | 5.88 | — | rebalance up |
| 2026-12-09T18:00 | Ichimoku · 1h | buy | PLTR | 5.69 | — | rebalance up |
| 2026-12-09T18:00 | Ichimoku · 1h | buy | ETH-USD | 5.73 | — | rebalance up |
| 2026-12-09T18:00 | Ichimoku · 1h | buy | AMZN | 5.91 | — | rebalance up |
| 2026-12-09T18:00 | Ichimoku · 1h | sell | DOGE-USD | 11.64 | -0.18 | exit signal |
| 2026-12-09T18:00 | Parabolic SAR · 1h | buy | XRP-USD | 1.59 | — | rebalance up |
| 2026-12-09T18:00 | Parabolic SAR · 1h | buy | SOL-USD | 10.53 | — | entry |
| 2026-12-09T18:00 | Parabolic SAR · 1h | sell | DOGE-USD | 12.12 | -0.00 | exit signal |
| 2026-12-09T18:00 | Opening range 15m | buy | SOXL | 4.24 | — | rebalance up |
| 2026-12-09T18:00 | Opening range 15m | buy | PLTR | 5.04 | — | rebalance up |
| 2026-12-09T18:00 | Opening range 15m | buy | MSTR | 5.06 | — | rebalance up |
| 2026-12-09T18:00 | Opening range 15m | buy | COIN | 5.17 | — | rebalance up |
| 2026-12-09T18:00 | Opening range 15m | buy | BITX | 4.93 | — | rebalance up |
| 2026-12-09T18:00 | Opening range 15m | sell | TECL | 10.95 | -0.18 | stop-loss |
| 2026-12-09T17:35 | Keltner breakout · 1h | buy | BTC-USD | 3.49 | — | rebalance up |
| 2026-12-09T17:35 | Keltner breakout · 1h | sell | ETH-USD | 17.39 | -0.03 | stop-loss |
| 2026-12-09T17:35 | Bollinger breakout · 1h | sell | ETH-USD | 8.13 | -0.00 | stop-loss |
| 2026-12-09T17:35 | Gap and go | sell | MSTR | 25.06 | -0.29 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 18:30:05.000146+00:00 -> 2026-12-09 18:40:05.000146+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
