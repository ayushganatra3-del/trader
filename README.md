# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T14:40:05.000136+00:00 · 93116 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.45 (-25.55%)

Closed trades 329, win rate 38.3%, fees £8.34, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, NTZ 12%, BHVN 12%, TEAM 12%, SKYD 12%, CBIO 12%, LRN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-10)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 34.14 · VIX 26.23 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.9, PLTR 4.9, META 4.5, LABU 4.0, COIN 0.8, QQQ 0.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 13833 decisions in 2613 calls, $0.1913 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T14:40 | 1 / 12 / 17 | cash |  |
| Breezy | 2026-12-11T14:40 | 0 / 22 / 8 | cash |  |
| Boozy | 2026-12-11T14:40 | 3 / 23 / 4 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.63 | +7.37% | 13 |
| MACD zero-line | UPRO | 1.80 | +1.29% | 3 |
| Z-score reversion | SOXL | 1.77 | +11.00% | 6 |
| Squeeze breakout | AMD | 1.74 | +9.44% | 6 |
| Connors RSI(2) | SQQQ | 1.64 | +2.04% | 11 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.27 | 14.27 | 0 | — | 8.99 | 2.96 | -5.59 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.81 | -14.37 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.56 | 9.56 | 48 | 41.7 | 3.72 | 0.80 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 102.19 | 2.19 | 0 | — | -0.21 | 0.07 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.87 | 1.87 | 267 | 32.6 | 10.23 | 3.22 | -4.07 | 199 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 95.83 | -4.17 | 0 | — | -4.46 | -0.76 | -12.24 | 1 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.39 | -5.73 | 1 |
| 11 | Copy: Insider buying | copy | 94.46 | -5.54 | 77 | 48.1 | 1.04 | 0.34 | -13.09 | 74 |
| 12 | Hold SPY | benchmark | 93.62 | -6.38 | 0 | — | -9.55 | -2.34 | -11.43 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -6.77 | -7.76 | -7.17 | 44 |
| 14 | Agent (rotation) | meta | 90.94 | -9.06 | 326 | 33.1 | -2.67 | -0.64 | -8.79 | 253 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.50 | -24.67 | 44 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.44 | -10.56 | 0 | — | -13.55 | -2.76 | -16.07 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.30 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.35 | -16.43 | 1 |
| 19 | Opening range 30m | breakout | 86.90 | -13.10 | 578 | 35.1 | -1.68 | -0.38 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 86.83 | -13.17 | 131 | 22.1 | -6.64 | -6.15 | -7.79 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.94 | -15.90 | 60 |
| 23 | Agent (aggressive) | meta | 79.92 | -20.08 | 150 | 40.0 | -5.17 | -1.38 | -11.99 | 96 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.59 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 76.92 | -23.08 | 756 | 32.9 | -13.31 | -3.47 | -17.13 | 648 |
| 26 | Agent | meta | 74.45 | -25.55 | 329 | 38.3 | -21.55 | -4.57 | -23.45 | 224 |
| 27 | VWAP reversion · 1h | reversion | 74.40 | -25.60 | 219 | 39.7 | -25.06 | -4.38 | -25.06 | 158 |
| 28 | Parabolic SAR · 1h | trend | 72.81 | -27.19 | 273 | 30.0 | -25.85 | -5.35 | -27.33 | 187 |
| 29 | Connors RSI(2) · 1h | reversion | 72.51 | -27.49 | 279 | 39.4 | -17.39 | -7.01 | -18.07 | 73 |
| 30 | Max aggression: 5-day momentum | meta | 71.59 | -28.41 | 32 | 37.5 | -59.25 | -2.81 | -67.33 | 23 |
| 31 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -22.73 | -9.34 | -22.73 | 58 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 70.38 | -29.62 | 3 | 0.0 | -22.26 | -2.53 | -29.13 | 1 |
| 33 | Keltner breakout · 1h | breakout | 69.14 | -30.86 | 178 | 24.7 | -30.63 | -6.97 | -30.90 | 143 |
| 34 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.59 | -27.51 | 94 |
| 35 | Donchian 55/20 · 1h | breakout | 68.89 | -31.11 | 116 | 13.8 | -31.00 | -7.62 | -31.48 | 76 |
| 36 | ADX DI cross · 1h | trend | 67.37 | -32.63 | 331 | 21.1 | -41.54 | -7.07 | -41.67 | 301 |
| 37 | Max aggression: 1-day momentum | meta | 65.42 | -34.58 | 41 | 26.8 | -62.07 | -3.95 | -62.70 | 36 |
| 38 | Daily: Momentum burst | daily | 65.38 | -34.62 | 39 | 15.4 | -36.56 | -4.92 | -36.78 | 31 |
| 39 | Supertrend · 1h | trend | 63.56 | -36.44 | 264 | 22.0 | -40.18 | -6.76 | -40.18 | 213 |
| 40 | Bollinger breakout · 1h | breakout | 62.30 | -37.70 | 258 | 24.8 | -36.37 | -8.90 | -36.62 | 194 |
| 41 | RSI momentum · 1h | momentum | 61.50 | -38.50 | 243 | 16.9 | -39.47 | -7.84 | -40.13 | 181 |
| 42 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.30 | -32.03 | 186 |
| 43 | Donchian 20/10 · 1h | breakout | 60.79 | -39.21 | 227 | 19.4 | -38.00 | -7.34 | -38.93 | 179 |
| 44 | Stochastic reversion · 1h | reversion | 59.55 | -40.45 | 526 | 36.9 | -39.59 | -4.06 | -40.32 | 448 |
| 45 | Heikin-Ashi · 1h | trend | 59.24 | -40.76 | 689 | 25.1 | -42.07 | -7.11 | -43.29 | 598 |
| 46 | EMA 20/50 cross · 1h | trend | 59.05 | -40.95 | 168 | 9.5 | -37.94 | -9.56 | -37.99 | 116 |
| 47 | Hold BTC | benchmark | 58.39 | -41.61 | 7 | 14.3 | -44.69 | -5.08 | -51.56 | 1 |
| 48 | OBV trend · 1h | momentum | 57.82 | -42.18 | 413 | 19.4 | -41.18 | -9.08 | -41.52 | 200 |
| 49 | ROC + volume · 1h | momentum | 57.29 | -42.71 | 557 | 27.1 | -40.04 | -7.04 | -40.58 | 315 |
| 50 | Triple EMA stack · 1h | trend | 56.67 | -43.33 | 217 | 14.3 | -39.44 | -8.96 | -39.48 | 145 |
| 51 | EMA 9/21 cross · 1h | trend | 55.89 | -44.12 | 368 | 13.9 | -40.49 | -8.13 | -40.61 | 287 |
| 52 | MFI reversion · 1h | reversion | 51.53 | -48.47 | 659 | 32.3 | -41.17 | -5.78 | -43.41 | 186 |
| 53 | MACD cross · 1h | trend | 51.50 | -48.50 | 594 | 22.4 | -54.63 | -8.50 | -54.73 | 492 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.40 | -9.81 | -61.53 | 674 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.69 | -9.27 | -57.97 | 582 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.06 | -37.61 | -99.06 | 5362 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.15 | -29.67 | -84.15 | 1380 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.25 | -40.54 | -93.25 | 2289 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.86 | -26.06 | -90.86 | 1847 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.71 | -29.68 | -89.71 | 2151 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.95 | -24.40 | -84.99 | 1748 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -41.76 | -97.90 | 3325 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.94 | -41.36 | -95.94 | 3182 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.46 | -32.02 | -92.46 | 2142 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.23 | -27.72 | -78.42 | 1472 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -53.64 | -99.76 | 6294 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.81 | -31.70 | -92.81 | 2422 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.35 | -32.79 | -93.38 | 2948 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.56 | -99.78 | 5883 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.60 | -36.54 | -92.60 | 2134 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.00 | -18.30 | -50.03 | 646 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.02 | -22.53 | -82.16 | 1744 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.23 | -11.12 | -59.62 | 1119 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.58 | -44.73 | -96.58 | 3013 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.73 | -4.14 | -38.41 | 202 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.18 | -7.43 | -50.84 | 496 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.24 | -53.37 | -99.24 | 5116 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.14 | -21.34 | -70.14 | 1190 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.20 | -36.85 | -94.20 | 2616 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.57 | -4.90 | -43.62 | 433 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.37 | -4.99 | -47.98 | 264 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.50 | -28.20 | -82.50 | 1552 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -57.94 | -99.77 | 6424 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.27 | -29.15 | -93.27 | 2537 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.67 | -21.42 | -86.67 | 2047 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.11 | -28.74 | -92.11 | 2145 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.44 | -46.62 | -98.44 | 4039 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.95 | -42.28 | -90.95 | 2224 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.83 | -26.24 | -65.85 | 744 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.92 | -19.75 | -67.94 | 1076 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.19 | -16.82 | -87.19 | 1865 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.35 | -45.14 | -98.35 | 4424 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -82.93 | -99.92 | 7914 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.15 | -5.35 | -44.92 | 285 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-11T14:40 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 89.47 | -0.66 | target is flat |
| 2026-12-11T14:40 | MFI reversion · 1h | sell | SOL-USD | 12.82 | -0.15 | stop-loss |
| 2026-12-11T14:40 | Stochastic reversion · 1h | buy | UPRO | 3.31 | — | entry |
| 2026-12-11T14:40 | Stochastic reversion · 1h | sell | XRP-USD | 2.64 | -0.08 | stop-loss |
| 2026-12-11T14:40 | Stochastic reversion · 1h | sell | SOL-USD | 2.51 | -0.10 | stop-loss |
| 2026-12-11T14:40 | Stochastic reversion · 1h | sell | GOOGL | 2.82 | -0.07 | stop-loss |
| 2026-12-11T14:40 | VWAP reversion · 1h | buy | SOXL | 5.16 | — | rebalance up |
| 2026-12-11T14:40 | VWAP reversion · 1h | buy | MSTR | 5.13 | — | rebalance up |
| 2026-12-11T14:40 | VWAP reversion · 1h | buy | LABU | 4.73 | — | rebalance up |
| 2026-12-11T14:40 | VWAP reversion · 1h | buy | BITX | 5.28 | — | rebalance up |
| 2026-12-11T14:40 | VWAP reversion · 1h | buy | AMD | 4.98 | — | rebalance up |
| 2026-12-11T14:40 | VWAP reversion · 1h | sell | COIN | 7.42 | -0.18 | target is flat |
| 2026-12-11T14:40 | MACD cross · 1h | buy | TSLA | 2.85 | — | rebalance up |
| 2026-12-11T14:40 | MACD cross · 1h | buy | SQQQ | 2.78 | — | rebalance up |
| 2026-12-11T14:40 | MACD cross · 1h | buy | SOL-USD | 2.87 | — | rebalance up |
| 2026-12-11T14:40 | MACD cross · 1h | buy | ETHU | 2.90 | — | rebalance up |
| 2026-12-11T14:40 | MACD cross · 1h | buy | BTC-USD | 5.07 | — | rebalance up |
| 2026-12-11T14:40 | MACD cross · 1h | buy | BITX | 2.90 | — | rebalance up |
| 2026-12-11T14:40 | MACD cross · 1h | sell | NVDA | 5.74 | -0.15 | stop-loss |
| 2026-12-11T14:40 | MACD cross · 1h | sell | ETH-USD | 5.70 | -0.07 | stop-loss |
| 2026-12-11T14:40 | MACD cross · 1h | sell | DOGE-USD | 5.71 | -0.06 | stop-loss |
| 2026-12-11T14:35 | Max aggression: 5-day momentum | buy | SQQQ | 71.16 | — | entry |
| 2026-12-11T14:35 | Max aggression: 1-day momentum | buy | SQQQ | 65.03 | — | entry |
| 2026-12-11T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | TQQQ | 90.14 | — | entry |
| 2026-12-11T14:35 | Daily: Bullish score | sell | PLTR | 19.23 | -0.82 | target is flat |
| 2026-12-11T14:35 | Daily: Momentum burst | sell | SOXL | 15.32 | -1.61 | target is flat |
| 2026-12-11T14:35 | Daily: Momentum burst | sell | MSTR | 15.73 | -1.20 | target is flat |
| 2026-12-11T14:35 | Daily: Momentum burst | sell | AMD | 15.96 | -0.98 | target is flat |
| 2026-12-11T14:35 | MFI reversion · 1h | buy | SOL-USD | 12.98 | — | entry |
| 2026-12-11T14:35 | MFI reversion · 1h | buy | ETH-USD | 12.98 | — | entry |
| 2026-12-11T14:35 | MFI reversion · 1h | buy | BTC-USD | 12.98 | — | entry |
| 2026-12-11T14:35 | MFI reversion · 1h | sell | NVDA | 13.03 | -0.13 | target is flat |
| 2026-12-11T14:35 | MFI reversion · 1h | sell | MSTR | 12.70 | -0.44 | target is flat |
| 2026-12-11T14:35 | MFI reversion · 1h | sell | AMD | 12.90 | -0.25 | target is flat |
| 2026-12-11T14:35 | Stochastic reversion · 1h | buy | TQQQ | 2.85 | — | entry |
| 2026-12-11T14:35 | Stochastic reversion · 1h | buy | MSTR | 2.85 | — | entry |
| 2026-12-11T14:35 | Stochastic reversion · 1h | buy | COIN | 2.85 | — | entry |
| 2026-12-11T14:35 | VWAP reversion · 1h | sell | META | 7.86 | 0.26 | target is flat |
| 2026-12-11T14:35 | Connors RSI(2) · 1h | sell | PLTR | 17.50 | -0.77 | stop-loss |
| 2026-12-11T14:35 | Trend pullback · 1h | sell | PLTR | 20.90 | -0.93 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 14:40:05.000136+00:00 -> 2026-12-11 14:50:05.000136+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
