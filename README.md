# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T17:30:05.000139+00:00 · 90448 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.15 (-24.85%)

Closed trades 310, win rate 37.4%, fees £7.99, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.04 | +0.01 |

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

Today: 24801 decisions in 2721 calls, $0.3155 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T17:30 | 0 / 10 / 20 | cash |  |
| Breezy | 2026-12-09T17:30 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-09T17:30 | 3 / 21 / 6 | cash |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.41 | 17.41 | 32 | 59.4 | 17.91 | 2.74 | -9.06 | 28 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.36 | 15.37 | 0 | — | 11.84 | 4.03 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.57 | 4.57 | 0 | — | 4.00 | 0.97 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.75 | 0.75 | 264 | 32.2 | 9.17 | 2.94 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.63 | -1.37 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.80 | -3.20 | 75 | 49.3 | 4.59 | 0.91 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 11 | Hold SPY | benchmark | 95.47 | -4.53 | 0 | — | -6.48 | -1.63 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.14 | -4.28 | -6.05 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 94.35 | -5.65 | 201 | 33.3 | -4.42 | -5.34 | -5.57 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.22 | -5.78 | 51 | 25.5 | -6.29 | -0.75 | -20.88 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.50 | -8.50 | 0 | — | -10.76 | -2.21 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 91.47 | -8.53 | 320 | 33.4 | -2.35 | -0.56 | -7.73 | 236 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.38 | -12.62 | 129 | 22.5 | -4.25 | -3.35 | -6.72 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.83 | -4.28 | -17.31 | 1 |
| 20 | Opening range 30m | breakout | 86.47 | -13.53 | 574 | 35.2 | -2.49 | -0.65 | -10.11 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.39 | -18.61 | 95 | 21.1 | -14.10 | -5.11 | -14.89 | 59 |
| 23 | Daily: Bullish score | daily | 80.07 | -19.93 | 25 | 20.0 | -14.14 | -3.89 | -17.94 | 19 |
| 24 | Agent (aggressive) | meta | 79.29 | -20.71 | 143 | 38.5 | -8.51 | -2.17 | -13.17 | 94 |
| 25 | Opening range 15m | breakout | 77.19 | -22.81 | 747 | 33.1 | -13.65 | -3.60 | -17.29 | 670 |
| 26 | VWAP reversion · 1h | reversion | 76.46 | -23.54 | 210 | 40.0 | -22.32 | -3.98 | -25.38 | 147 |
| 27 | Max aggression: 5-day momentum | meta | 75.54 | -24.46 | 31 | 38.7 | -52.94 | -2.23 | -67.33 | 22 |
| 28 | Agent | meta | 75.15 | -24.85 | 310 | 37.4 | -22.66 | -4.81 | -24.37 | 208 |
| 29 | Parabolic SAR · 1h | trend | 73.64 | -26.36 | 264 | 29.5 | -27.82 | -5.85 | -30.01 | 196 |
| 30 | Volume breakout · 1h | breakout | 72.83 | -27.17 | 231 | 34.2 | -19.45 | -8.53 | -19.76 | 58 |
| 31 | Connors RSI(2) · 1h | reversion | 72.77 | -27.23 | 276 | 39.5 | -16.84 | -6.84 | -18.01 | 71 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 72.62 | -27.38 | 3 | 0.0 | -17.92 | -2.01 | -30.17 | 1 |
| 33 | Max aggression: 1-day momentum | meta | 72.00 | -28.00 | 40 | 27.5 | -55.51 | -3.32 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 71.26 | -28.75 | 319 | 21.6 | -38.51 | -6.63 | -39.81 | 307 |
| 35 | Ichimoku · 1h | trend | 70.58 | -29.42 | 135 | 15.6 | -26.46 | -6.57 | -26.47 | 103 |
| 36 | Keltner breakout · 1h | breakout | 70.03 | -29.98 | 174 | 24.7 | -28.84 | -6.59 | -28.84 | 146 |
| 37 | Donchian 55/20 · 1h | breakout | 69.82 | -30.18 | 113 | 13.3 | -32.63 | -8.00 | -32.80 | 82 |
| 38 | Daily: Momentum burst | daily | 67.70 | -32.30 | 36 | 16.7 | -33.27 | -4.45 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.47 | -33.53 | 255 | 21.6 | -35.67 | -6.08 | -36.76 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 64.97 | -35.03 | 250 | 25.2 | -32.30 | -7.96 | -33.42 | 196 |
| 41 | Hold BTC | benchmark | 64.15 | -35.85 | 6 | 0.0 | -37.95 | -4.17 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.37 | -37.63 | 231 | 22.1 | -31.33 | -7.16 | -32.49 | 190 |
| 43 | RSI momentum · 1h | momentum | 62.11 | -37.89 | 233 | 17.6 | -39.97 | -8.01 | -39.97 | 193 |
| 44 | Stochastic reversion · 1h | reversion | 61.63 | -38.37 | 507 | 37.7 | -41.44 | -4.43 | -44.71 | 433 |
| 45 | Donchian 20/10 · 1h | breakout | 61.54 | -38.46 | 219 | 19.6 | -35.61 | -6.90 | -36.33 | 183 |
| 46 | EMA 20/50 cross · 1h | trend | 61.36 | -38.64 | 161 | 8.7 | -32.99 | -7.94 | -33.97 | 118 |
| 47 | Heikin-Ashi · 1h | trend | 60.93 | -39.07 | 670 | 24.6 | -41.86 | -7.04 | -44.88 | 611 |
| 48 | OBV trend · 1h | momentum | 60.42 | -39.58 | 398 | 19.3 | -38.72 | -8.89 | -39.76 | 209 |
| 49 | Triple EMA stack · 1h | trend | 59.25 | -40.75 | 208 | 14.4 | -38.91 | -9.26 | -39.58 | 156 |
| 50 | ROC + volume · 1h | momentum | 59.24 | -40.76 | 537 | 27.7 | -34.66 | -6.12 | -35.15 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 57.38 | -42.62 | 358 | 14.0 | -39.70 | -7.95 | -40.40 | 290 |
| 52 | MACD cross · 1h | trend | 55.44 | -44.56 | 573 | 22.2 | -52.14 | -8.33 | -56.75 | 503 |
| 53 | MFI reversion · 1h | reversion | 54.58 | -45.42 | 650 | 32.8 | -39.61 | -5.60 | -44.43 | 182 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.87 | -8.94 | -57.15 | 660 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.52 | -8.98 | -58.64 | 587 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -36.89 | -98.98 | 5383 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.83 | -28.83 | -83.27 | 1363 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.07 | -39.28 | -93.21 | 2333 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.51 | -25.57 | -90.84 | 1841 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.54 | -29.59 | -89.71 | 2184 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.08 | -24.98 | -86.08 | 1828 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -41.97 | -97.85 | 3316 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.01 | -42.09 | -96.01 | 3249 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.43 | -32.67 | -92.48 | 2158 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.03 | -28.28 | -79.19 | 1504 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -54.47 | -99.72 | 6152 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.48 | -31.85 | -92.54 | 2461 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.74 | -35.20 | -93.74 | 3005 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.12 | -99.77 | 5881 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.25 | -37.36 | -92.25 | 2124 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.03 | -18.39 | -50.15 | 659 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.90 | -22.68 | -80.99 | 1744 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.05 | -11.18 | -60.27 | 1147 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.72 | -47.54 | -96.74 | 3077 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -21.26 | -2.57 | -32.00 | 197 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.78 | -6.93 | -50.91 | 496 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -53.75 | -99.19 | 5060 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.63 | -21.04 | -69.95 | 1207 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.86 | -37.96 | -93.86 | 2624 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.57 | -4.12 | -47.33 | 261 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.61 | -4.73 | -44.42 | 444 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.51 | -28.64 | -82.52 | 1595 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -59.62 | -99.75 | 6358 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.62 | -28.97 | -92.62 | 2473 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.30 | -20.79 | -85.32 | 1987 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.70 | -28.96 | -91.70 | 2094 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -47.48 | -98.32 | 3966 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.09 | -40.92 | -90.14 | 2168 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.41 | -27.36 | -66.43 | 786 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.69 | -19.20 | -68.22 | 1104 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.63 | -16.27 | -86.37 | 1781 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.19 | -47.33 | -98.20 | 4348 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -88.98 | -99.91 | 8010 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.90 | -4.82 | -45.75 | 268 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T17:30 | Connors RSI(2) · 1h | sell | SQQQ | 17.67 | -0.42 | exit signal |
| 2026-12-09T17:30 | Heikin-Ashi · 1h | buy | SOXL | 1.59 | — | entry signal |
| 2026-12-09T17:30 | Heikin-Ashi · 1h | buy | NVDA | 4.06 | — | entry signal |
| 2026-12-09T17:30 | Heikin-Ashi · 1h | buy | AMD | 4.06 | — | entry signal |
| 2026-12-09T17:30 | Heikin-Ashi · 1h | sell | TNA | 4.05 | -0.05 | exit signal |
| 2026-12-09T17:30 | Heikin-Ashi · 1h | sell | SPY | 1.84 | 0.00 | exit signal |
| 2026-12-09T17:30 | Heikin-Ashi · 1h | sell | IWM | 3.83 | -0.02 | exit signal |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | QQQ | 3.77 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | PLTR | 3.75 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | MSTR | 3.80 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | META | 3.84 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | ETHU | 3.93 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | COIN | 3.91 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | BITX | 3.77 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | AAPL | 3.77 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | sell | TQQQ | 5.08 | -0.04 | exit signal |
| 2026-12-09T17:30 | ADX DI cross · 1h | sell | TNA | 5.06 | -0.08 | exit signal |
| 2026-12-09T17:30 | ADX DI cross · 1h | sell | SPY | 5.13 | -0.02 | exit signal |
| 2026-12-09T17:30 | ADX DI cross · 1h | sell | LABU | 5.03 | -0.12 | exit signal |
| 2026-12-09T17:30 | ADX DI cross · 1h | sell | IWM | 5.11 | -0.03 | exit signal |
| 2026-12-09T17:30 | EMA 9/21 cross · 1h | buy | MSTR | 5.16 | — | entry signal |
| 2026-12-09T17:30 | Opening range 15m | buy | TECL | 4.62 | — | rebalance up |
| 2026-12-09T17:30 | Opening range 15m | buy | AMD | 5.01 | — | rebalance up |
| 2026-12-09T17:30 | Opening range 15m | sell | ETHU | 7.60 | -0.20 | stop-loss |
| 2026-12-09T17:25 | Volume breakout · 1h | buy | MSTR | 7.12 | — | rebalance up |
| 2026-12-09T17:25 | Volume breakout · 1h | buy | COIN | 3.85 | — | rebalance up |
| 2026-12-09T17:25 | Volume breakout · 1h | sell | XRP-USD | 17.99 | -0.56 | stop-loss |
| 2026-12-09T17:25 | Keltner breakout · 1h | buy | SOL-USD | 5.82 | — | rebalance up |
| 2026-12-09T17:25 | Keltner breakout · 1h | buy | ETH-USD | 3.54 | — | rebalance up |
| 2026-12-09T17:25 | Keltner breakout · 1h | sell | XRP-USD | 11.61 | -0.30 | stop-loss |
| 2026-12-09T17:25 | ROC + volume · 1h | sell | XRP-USD | 3.25 | -0.09 | stop-loss |
| 2026-12-09T17:21 | Agent | buy | LABU | 15.03 | — | following Connors RSI(2), Stochastic reversion |
| 2026-12-09T17:11 | Squeeze breakout · 1h | sell | DOGE-USD | 19.86 | -0.58 | stop-loss |
| 2026-12-09T17:11 | Keltner breakout · 1h | buy | ETH-USD | 4.00 | — | rebalance up |
| 2026-12-09T17:11 | Keltner breakout · 1h | buy | COIN | 5.56 | — | rebalance up |
| 2026-12-09T17:11 | Keltner breakout · 1h | buy | BTC-USD | 3.87 | — | rebalance up |
| 2026-12-09T17:11 | Keltner breakout · 1h | sell | DOGE-USD | 11.58 | -0.34 | stop-loss |
| 2026-12-09T17:11 | Donchian 55/20 · 1h | sell | META | 16.94 | -0.54 | stop-loss |
| 2026-12-09T17:11 | Donchian 20/10 · 1h | buy | MSTR | 6.86 | — | entry |
| 2026-12-09T17:11 | Donchian 20/10 · 1h | sell | META | 6.74 | -0.21 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 17:30:05.000139+00:00 -> 2026-12-09 17:40:05.000139+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
