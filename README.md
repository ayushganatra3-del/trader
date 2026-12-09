# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T19:00:05.000129+00:00 · 90531 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.20 (-24.80%)

Closed trades 311, win rate 37.6%, fees £8.01, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.02 | -0.03 |
| SQQQ | 15.02 | -0.03 |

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

Today: 32208 decisions in 2970 calls, $0.4019 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T19:00 | 4 / 15 / 11 | cash |  |
| Breezy | 2026-12-09T19:00 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-09T19:00 | 8 / 18 / 4 | MSTR 74% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 118.03 | 18.03 | 32 | 59.4 | 18.53 | 2.82 | -9.19 | 28 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 114.97 | 14.97 | 0 | — | 11.82 | 3.88 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.48 | 4.48 | 0 | — | 2.92 | 0.95 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.79 | 2.85 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.63 | -1.37 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Copy: Insider buying | copy | 96.43 | -3.58 | 77 | 48.1 | 4.18 | 0.85 | -13.09 | 71 |
| 11 | Hold SPY | benchmark | 95.50 | -4.50 | 0 | — | -6.89 | -1.73 | -11.46 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.33 | -4.67 | 201 | 33.3 | -3.43 | -3.16 | -5.57 | 41 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.42 | -4.28 | -6.05 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.72 | -5.28 | 51 | 25.5 | -5.79 | -0.67 | -20.99 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.54 | -8.46 | 0 | — | -10.85 | -2.23 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 91.54 | -8.46 | 322 | 33.2 | -2.06 | -0.47 | -7.99 | 236 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.57 | -12.44 | 129 | 22.5 | -4.26 | -3.36 | -6.72 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.65 | -4.28 | -17.31 | 1 |
| 20 | Opening range 30m | breakout | 87.07 | -12.93 | 574 | 35.2 | -1.80 | -0.46 | -10.11 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.62 | -18.38 | 95 | 21.1 | -13.76 | -4.99 | -14.79 | 59 |
| 23 | Daily: Bullish score | daily | 80.35 | -19.65 | 25 | 20.0 | -14.88 | -3.81 | -17.94 | 19 |
| 24 | Agent (aggressive) | meta | 79.20 | -20.80 | 143 | 38.5 | -7.73 | -2.04 | -12.34 | 92 |
| 25 | Opening range 15m | breakout | 77.92 | -22.08 | 748 | 33.0 | -12.78 | -3.36 | -17.29 | 670 |
| 26 | VWAP reversion · 1h | reversion | 76.46 | -23.54 | 210 | 40.0 | -22.62 | -4.05 | -25.67 | 147 |
| 27 | Max aggression: 5-day momentum | meta | 76.33 | -23.67 | 31 | 38.7 | -52.46 | -2.18 | -67.33 | 22 |
| 28 | Agent | meta | 75.20 | -24.80 | 311 | 37.6 | -21.83 | -4.65 | -23.60 | 213 |
| 29 | Parabolic SAR · 1h | trend | 74.00 | -26.00 | 265 | 29.4 | -27.41 | -5.70 | -30.01 | 196 |
| 30 | Volume breakout · 1h | breakout | 73.52 | -26.48 | 231 | 34.2 | -18.65 | -8.38 | -20.16 | 58 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 72.93 | -27.07 | 3 | 0.0 | -17.76 | -1.96 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.79 | -27.21 | 276 | 39.5 | -16.82 | -6.82 | -18.01 | 72 |
| 33 | Max aggression: 1-day momentum | meta | 72.68 | -27.32 | 40 | 27.5 | -55.09 | -3.26 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 71.85 | -28.15 | 319 | 21.6 | -37.16 | -6.32 | -39.03 | 303 |
| 35 | Ichimoku · 1h | trend | 70.91 | -29.09 | 136 | 15.4 | -26.10 | -6.47 | -26.63 | 103 |
| 36 | Keltner breakout · 1h | breakout | 70.36 | -29.64 | 175 | 25.1 | -28.75 | -6.59 | -29.50 | 145 |
| 37 | Donchian 55/20 · 1h | breakout | 70.28 | -29.72 | 113 | 13.3 | -32.19 | -7.83 | -32.85 | 82 |
| 38 | Daily: Momentum burst | daily | 67.62 | -32.38 | 36 | 16.7 | -33.46 | -4.47 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.83 | -33.17 | 255 | 21.6 | -36.10 | -6.08 | -37.81 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 65.27 | -34.73 | 251 | 25.1 | -31.78 | -7.77 | -33.42 | 196 |
| 41 | Hold BTC | benchmark | 64.45 | -35.55 | 6 | 0.0 | -37.91 | -4.09 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.72 | -37.28 | 231 | 22.1 | -31.54 | -7.23 | -33.16 | 191 |
| 43 | RSI momentum · 1h | momentum | 62.41 | -37.59 | 233 | 17.6 | -39.34 | -7.84 | -39.75 | 192 |
| 44 | Donchian 20/10 · 1h | breakout | 61.94 | -38.06 | 219 | 19.6 | -35.18 | -6.78 | -36.31 | 183 |
| 45 | Stochastic reversion · 1h | reversion | 61.77 | -38.23 | 507 | 37.7 | -38.90 | -3.97 | -42.56 | 432 |
| 46 | EMA 20/50 cross · 1h | trend | 61.70 | -38.30 | 161 | 8.7 | -33.08 | -7.92 | -34.50 | 119 |
| 47 | Heikin-Ashi · 1h | trend | 61.32 | -38.68 | 676 | 25.0 | -41.37 | -6.86 | -44.85 | 611 |
| 48 | OBV trend · 1h | momentum | 60.72 | -39.28 | 398 | 19.3 | -38.42 | -8.76 | -39.66 | 208 |
| 49 | ROC + volume · 1h | momentum | 59.60 | -40.41 | 537 | 27.7 | -34.75 | -6.07 | -35.58 | 313 |
| 50 | Triple EMA stack · 1h | trend | 59.57 | -40.43 | 208 | 14.4 | -38.34 | -9.08 | -39.38 | 154 |
| 51 | EMA 9/21 cross · 1h | trend | 57.67 | -42.33 | 358 | 14.0 | -39.13 | -7.84 | -40.16 | 290 |
| 52 | MACD cross · 1h | trend | 55.72 | -44.28 | 574 | 22.3 | -51.25 | -8.12 | -56.31 | 504 |
| 53 | MFI reversion · 1h | reversion | 54.58 | -45.42 | 650 | 32.8 | -39.90 | -5.67 | -44.43 | 182 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.82 | -8.92 | -57.33 | 673 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.39 | -8.91 | -58.67 | 587 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.96 | -36.92 | -98.98 | 5371 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.78 | -28.62 | -83.26 | 1368 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.10 | -39.38 | -93.25 | 2347 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.53 | -25.62 | -90.86 | 1848 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.67 | -29.70 | -89.79 | 2190 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.85 | -24.72 | -85.93 | 1823 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.84 | -42.15 | -97.88 | 3334 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.98 | -41.94 | -95.99 | 3247 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.34 | -32.63 | -92.37 | 2162 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.91 | -28.24 | -79.09 | 1507 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -54.82 | -99.73 | 6182 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.63 | -32.16 | -92.64 | 2460 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.64 | -34.90 | -93.68 | 3004 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.16 | -99.78 | 5893 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.25 | -37.36 | -92.27 | 2135 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.02 | -18.39 | -50.13 | 658 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.14 | -22.76 | -81.22 | 1734 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.77 | -10.99 | -60.38 | 1149 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.72 | -47.53 | -96.75 | 3073 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -20.60 | -2.39 | -34.38 | 202 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.83 | -6.81 | -50.26 | 493 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -53.86 | -99.19 | 5065 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.79 | -21.10 | -70.10 | 1205 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.85 | -37.94 | -93.86 | 2636 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.01 | -4.17 | -47.98 | 260 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.92 | -4.52 | -43.06 | 439 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.60 | -28.74 | -82.62 | 1595 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -59.68 | -99.75 | 6363 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.61 | -28.94 | -92.62 | 2473 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.27 | -20.75 | -85.34 | 1990 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.70 | -28.95 | -91.74 | 2105 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -47.44 | -98.32 | 3972 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.27 | -41.60 | -90.27 | 2193 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.57 | -27.48 | -66.59 | 767 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.64 | -19.28 | -68.11 | 1098 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.59 | -16.22 | -86.37 | 1782 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.20 | -47.30 | -98.20 | 4351 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -89.12 | -99.91 | 8017 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -36.06 | -4.42 | -44.32 | 281 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T18:55 | Agent | buy | AMZN | 15.04 | — | following Stochastic reversion |
| 2026-12-09T18:40 | Agent (aggressive) | buy | SQQQ | 39.64 | — | following Bollinger reversion |
| 2026-12-09T18:40 | Agent | buy | SQQQ | 15.05 | — | following Bollinger reversion |
| 2026-12-09T18:40 | Volume breakout · 1h | buy | ETH-USD | 3.67 | — | rebalance up |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 19:00:05.000129+00:00 -> 2026-12-09 19:10:05.000129+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
