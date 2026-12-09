# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T19:30:05.000128+00:00 · 90561 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.10 (-24.90%)

Closed trades 314, win rate 37.6%, fees £8.05, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.00 | -0.02 |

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

Today: 34926 decisions in 3060 calls, $0.4338 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T19:30 | 1 / 5 / 25 | cash |  |
| Breezy | 2026-12-09T19:30 | 0 / 24 / 7 | cash |  |
| Boozy | 2026-12-09T19:30 | 3 / 19 / 9 | cash |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 114.94 | 14.94 | 33 | 57.6 | 15.40 | 2.37 | -10.74 | 28 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 114.45 | 14.45 | 0 | — | 10.53 | 3.48 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.58 | 3.58 | 0 | — | 1.96 | 0.71 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.83 | 2.86 | -4.07 | 206 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.65 | -1.35 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Copy: Insider buying | copy | 95.68 | -4.32 | 77 | 48.1 | 3.23 | 0.70 | -13.09 | 71 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.43 | -4.28 | -6.05 | 1 |
| 12 | Hold SPY | benchmark | 94.72 | -5.28 | 0 | — | -7.56 | -1.90 | -11.46 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.93 | -7.07 | 205 | 32.7 | -6.26 | -7.24 | -6.66 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 52 | 25.0 | -8.10 | -1.02 | -22.19 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.35 | -8.65 | 0 | — | -10.97 | -2.26 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 90.84 | -9.16 | 325 | 32.9 | -2.91 | -0.70 | -8.45 | 236 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.41 | -12.59 | 129 | 22.5 | -4.43 | -3.52 | -6.72 | 22 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.65 | -4.28 | -17.31 | 1 |
| 20 | Opening range 30m | breakout | 85.57 | -14.43 | 577 | 35.0 | -3.51 | -0.91 | -10.11 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -14.40 | -5.19 | -15.02 | 60 |
| 23 | Daily: Bullish score | daily | 80.03 | -19.97 | 25 | 20.0 | -15.54 | -3.90 | -18.00 | 19 |
| 24 | Agent (aggressive) | meta | 79.54 | -20.46 | 144 | 38.9 | -7.30 | -1.91 | -12.30 | 92 |
| 25 | VWAP reversion · 1h | reversion | 76.46 | -23.54 | 210 | 40.0 | -22.62 | -4.05 | -25.67 | 147 |
| 26 | Opening range 15m | breakout | 75.83 | -24.17 | 753 | 32.8 | -15.28 | -3.93 | -17.29 | 669 |
| 27 | Agent | meta | 75.10 | -24.90 | 314 | 37.6 | -21.81 | -4.66 | -23.48 | 214 |
| 28 | Max aggression: 5-day momentum | meta | 74.48 | -25.52 | 31 | 38.7 | -53.61 | -2.28 | -67.33 | 22 |
| 29 | Parabolic SAR · 1h | trend | 72.66 | -27.34 | 266 | 29.7 | -28.71 | -6.13 | -30.01 | 197 |
| 30 | Connors RSI(2) · 1h | reversion | 72.46 | -27.54 | 276 | 39.5 | -17.21 | -7.10 | -18.01 | 72 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 72.40 | -27.60 | 3 | 0.0 | -19.77 | -2.25 | -30.17 | 1 |
| 32 | Volume breakout · 1h | breakout | 71.52 | -28.48 | 232 | 34.1 | -20.98 | -8.29 | -21.28 | 58 |
| 33 | ADX DI cross · 1h | trend | 70.06 | -29.94 | 323 | 21.4 | -38.81 | -6.71 | -39.08 | 308 |
| 34 | Ichimoku · 1h | trend | 69.77 | -30.23 | 137 | 15.3 | -27.30 | -6.77 | -27.32 | 103 |
| 35 | Keltner breakout · 1h | breakout | 69.23 | -30.77 | 177 | 24.9 | -29.55 | -6.69 | -29.55 | 146 |
| 36 | Max aggression: 1-day momentum | meta | 69.00 | -31.00 | 40 | 27.5 | -57.38 | -3.58 | -63.11 | 35 |
| 37 | Donchian 55/20 · 1h | breakout | 68.95 | -31.05 | 114 | 13.2 | -33.48 | -8.26 | -33.48 | 82 |
| 38 | Daily: Momentum burst | daily | 68.10 | -31.90 | 36 | 16.7 | -33.05 | -4.37 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 65.82 | -34.18 | 255 | 21.6 | -36.74 | -6.36 | -36.93 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 63.60 | -36.40 | 255 | 25.1 | -33.77 | -8.30 | -34.18 | 196 |
| 41 | Hold BTC | benchmark | 62.71 | -37.29 | 6 | 0.0 | -39.56 | -4.51 | -51.56 | 1 |
| 42 | RSI momentum · 1h | momentum | 61.54 | -38.46 | 237 | 17.3 | -40.44 | -8.15 | -40.44 | 193 |
| 43 | MACD zero-line · 1h | trend | 61.47 | -38.53 | 234 | 21.8 | -33.05 | -7.66 | -33.16 | 191 |
| 44 | Donchian 20/10 · 1h | breakout | 60.85 | -39.15 | 221 | 19.5 | -36.40 | -7.07 | -36.51 | 183 |
| 45 | Stochastic reversion · 1h | reversion | 60.77 | -39.23 | 508 | 37.6 | -40.17 | -4.17 | -42.79 | 432 |
| 46 | EMA 20/50 cross · 1h | trend | 60.64 | -39.35 | 162 | 8.6 | -34.31 | -8.46 | -34.50 | 119 |
| 47 | OBV trend · 1h | momentum | 59.73 | -40.27 | 399 | 19.3 | -39.47 | -9.20 | -39.66 | 207 |
| 48 | Heikin-Ashi · 1h | trend | 59.72 | -40.28 | 683 | 25.0 | -42.62 | -7.33 | -44.41 | 607 |
| 49 | Triple EMA stack · 1h | trend | 58.57 | -41.43 | 209 | 14.4 | -39.40 | -9.57 | -39.40 | 154 |
| 50 | ROC + volume · 1h | momentum | 58.21 | -41.79 | 543 | 27.8 | -35.91 | -6.40 | -35.91 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 56.84 | -43.16 | 358 | 14.0 | -39.97 | -8.12 | -40.32 | 293 |
| 52 | MACD cross · 1h | trend | 54.42 | -45.58 | 578 | 22.1 | -52.33 | -8.52 | -56.31 | 503 |
| 53 | MFI reversion · 1h | reversion | 54.15 | -45.85 | 651 | 32.7 | -40.52 | -5.82 | -44.31 | 182 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.34 | -9.11 | -57.10 | 674 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.12 | -9.26 | -58.55 | 587 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.99 | -37.37 | -99.00 | 5368 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.13 | -29.72 | -83.27 | 1370 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.16 | -40.70 | -93.17 | 2340 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.64 | -25.90 | -90.90 | 1844 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.80 | -29.98 | -89.84 | 2188 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.10 | -25.29 | -86.10 | 1817 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -42.57 | -97.88 | 3334 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.08 | -42.44 | -96.08 | 3239 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.52 | -33.10 | -92.52 | 2167 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.21 | -28.70 | -79.21 | 1504 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -55.01 | -99.73 | 6180 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.77 | -32.35 | -92.79 | 2457 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.79 | -34.73 | -93.79 | 3021 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.51 | -99.78 | 5888 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.39 | -37.45 | -92.39 | 2135 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.09 | -18.46 | -50.16 | 659 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.01 | -22.64 | -81.03 | 1726 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.11 | -11.68 | -60.37 | 1149 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.75 | -47.86 | -96.76 | 3074 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.30 | -4.14 | -41.81 | 204 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.25 | -7.36 | -50.27 | 493 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -54.44 | -99.20 | 5068 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.86 | -21.29 | -69.98 | 1203 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.97 | -38.28 | -93.99 | 2634 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.98 | -4.61 | -47.98 | 260 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.66 | -4.68 | -43.12 | 439 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.83 | -28.95 | -82.88 | 1593 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.74 | -99.75 | 6377 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.69 | -29.10 | -92.69 | 2475 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.56 | -21.00 | -85.57 | 1998 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.79 | -29.19 | -91.79 | 2104 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -47.73 | -98.33 | 3986 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.38 | -42.28 | -90.38 | 2181 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.33 | -27.42 | -66.57 | 769 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.59 | -19.35 | -68.03 | 1097 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.82 | -16.40 | -86.37 | 1791 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.21 | -47.74 | -98.21 | 4371 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -90.28 | -99.91 | 8006 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.47 | -4.71 | -44.10 | 283 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T19:30 | Donchian 20/10 · 1h | sell | AAPL | 6.81 | -0.11 | exit signal |
| 2026-12-09T19:30 | RSI momentum · 1h | buy | XRP-USD | 3.23 | — | rebalance up |
| 2026-12-09T19:30 | RSI momentum · 1h | buy | SOL-USD | 3.23 | — | rebalance up |
| 2026-12-09T19:30 | RSI momentum · 1h | buy | ETH-USD | 3.19 | — | rebalance up |
| 2026-12-09T19:30 | RSI momentum · 1h | buy | COIN | 3.34 | — | rebalance up |
| 2026-12-09T19:30 | RSI momentum · 1h | buy | BTC-USD | 3.16 | — | rebalance up |
| 2026-12-09T19:30 | RSI momentum · 1h | sell | META | 5.54 | -0.11 | exit signal |
| 2026-12-09T19:30 | RSI momentum · 1h | sell | AAPL | 5.62 | -0.09 | exit signal |
| 2026-12-09T19:30 | ROC + volume · 1h | sell | SOXL | 3.16 | -0.17 | exit signal |
| 2026-12-09T19:30 | ROC + volume · 1h | sell | AMZN | 3.28 | -0.05 | exit signal |
| 2026-12-09T19:30 | ROC + volume · 1h | sell | AMD | 3.27 | -0.06 | exit signal |
| 2026-12-09T19:30 | Trend pullback · 1h | buy | SQQQ | 21.86 | — | entry signal |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | buy | PLTR | 9.38 | — | rebalance up |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | buy | BTC-USD | 8.33 | — | rebalance up |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | sell | SOXL | 4.54 | -0.15 | exit signal |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | sell | NVDA | 3.99 | -0.07 | exit signal |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | sell | MSTR | 3.74 | -0.11 | exit signal |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | sell | ETHU | 6.47 | -0.26 | exit signal |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | sell | COIN | 5.87 | 0.38 | exit signal |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | sell | BITX | 6.48 | 0.08 | exit signal |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | sell | AMD | 3.99 | -0.08 | exit signal |
| 2026-12-09T19:30 | Ichimoku · 1h | sell | AMZN | 17.40 | -0.28 | exit signal |
| 2026-12-09T19:30 | ADX DI cross · 1h | buy | SQQQ | 11.68 | — | entry signal |
| 2026-12-09T19:30 | ADX DI cross · 1h | buy | LABU | 11.68 | — | entry signal |
| 2026-12-09T19:30 | ADX DI cross · 1h | sell | QQQ | 8.82 | -0.09 | exit signal |
| 2026-12-09T19:30 | ADX DI cross · 1h | sell | META | 8.86 | -0.12 | exit signal |
| 2026-12-09T19:30 | ADX DI cross · 1h | sell | ETHU | 8.61 | -0.47 | exit signal |
| 2026-12-09T19:30 | ADX DI cross · 1h | sell | BITX | 8.53 | -0.38 | exit signal |
| 2026-12-09T19:30 | Parabolic SAR · 1h | buy | SQQQ | 10.11 | — | entry signal |
| 2026-12-09T19:30 | Parabolic SAR · 1h | sell | META | 10.11 | -0.19 | exit signal |
| 2026-12-09T19:30 | MACD zero-line · 1h | buy | XRP-USD | 6.65 | — | rebalance up |
| 2026-12-09T19:30 | MACD zero-line · 1h | buy | SOL-USD | 6.46 | — | rebalance up |
| 2026-12-09T19:30 | MACD zero-line · 1h | buy | ETH-USD | 6.51 | — | rebalance up |
| 2026-12-09T19:30 | MACD zero-line · 1h | buy | COIN | 6.81 | — | rebalance up |
| 2026-12-09T19:30 | MACD zero-line · 1h | sell | AMZN | 8.81 | -0.17 | exit signal |
| 2026-12-09T19:30 | MACD zero-line · 1h | sell | AAPL | 8.90 | -0.08 | exit signal |
| 2026-12-09T19:30 | MACD cross · 1h | buy | XRP-USD | 3.20 | — | entry |
| 2026-12-09T19:30 | MACD cross · 1h | buy | TSLA | 3.20 | — | entry |
| 2026-12-09T19:30 | MACD cross · 1h | sell | AMZN | 3.11 | -0.05 | exit signal |
| 2026-12-09T19:30 | MACD cross · 1h | sell | AAPL | 4.88 | -0.03 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 19:30:05.000128+00:00 -> 2026-12-09 19:40:05.000128+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
