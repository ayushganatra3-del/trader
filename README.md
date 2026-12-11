# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T20:40:05.000121+00:00 · 93471 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.65 (-25.35%)

Closed trades 336, win rate 38.4%, fees £8.44, max drawdown -26.28%.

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

Today: 45846 decisions in 3678 calls, $0.5649 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T20:40 | 5 / 19 / 6 | cash |  |
| Breezy | 2026-12-11T20:40 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-11T20:40 | 7 / 20 / 3 | ETHU 61% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.63 | +7.37% | 13 |
| MFI reversion | TSLA | 1.95 | +2.95% | 3 |
| MACD zero-line | UPRO | 1.80 | +1.29% | 3 |
| Z-score reversion | SOXL | 1.77 | +11.00% | 6 |
| Squeeze breakout | AMD | 1.74 | +9.44% | 6 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.11 | 14.11 | 0 | — | 8.57 | 2.84 | -5.82 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 111.59 | 11.59 | 48 | 41.7 | 5.58 | 1.12 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.67 | 3.62 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.06 | 2.06 | 0 | — | -0.59 | -0.02 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.35 | -2.65 | 0 | — | -3.10 | -0.48 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.26 | -5.74 | 0 | — | -9.16 | -2.25 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.41 | -7.59 | 80 | 46.2 | -0.59 | 0.09 | -13.56 | 74 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.87 | -8.13 | 212 | 32.1 | -7.13 | -8.21 | -7.67 | 48 |
| 14 | Agent (rotation) | meta | 90.42 | -9.58 | 329 | 32.8 | -2.84 | -0.69 | -9.17 | 235 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.97 | -10.03 | 0 | — | -13.26 | -2.71 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 19 | Opening range 30m | breakout | 87.16 | -12.84 | 582 | 34.9 | -1.64 | -0.37 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.05 | -13.95 | 131 | 22.1 | -7.49 | -6.17 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -14.92 | -4.84 | -15.80 | 58 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -6.05 | -1.63 | -11.99 | 96 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.27 | -22.73 | 761 | 32.7 | -13.15 | -3.45 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.05 | -24.95 | 224 | 40.2 | -24.26 | -4.26 | -25.97 | 159 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -21.23 | -4.52 | -23.45 | 222 |
| 28 | Connors RSI(2) · 1h | reversion | 73.25 | -26.75 | 282 | 40.1 | -16.62 | -6.69 | -18.07 | 75 |
| 29 | Parabolic SAR · 1h | trend | 72.58 | -27.43 | 274 | 29.9 | -26.17 | -5.49 | -27.33 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.69 | -28.31 | 235 | 33.6 | -21.45 | -8.98 | -21.67 | 56 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.39 | -29.61 | 3 | 0.0 | -22.45 | -2.58 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.16 | -30.84 | 32 | 37.5 | -60.73 | -2.98 | -67.33 | 23 |
| 33 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 34 | Keltner breakout · 1h | breakout | 68.56 | -31.44 | 179 | 24.6 | -29.96 | -6.89 | -30.09 | 139 |
| 35 | Donchian 55/20 · 1h | breakout | 68.49 | -31.51 | 116 | 13.8 | -31.44 | -7.83 | -31.86 | 77 |
| 36 | ADX DI cross · 1h | trend | 67.70 | -32.30 | 333 | 21.0 | -41.35 | -7.09 | -41.67 | 303 |
| 37 | Daily: Momentum burst | daily | 64.76 | -35.23 | 39 | 15.4 | -37.13 | -5.06 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.79 | -36.21 | 266 | 21.8 | -39.54 | -6.67 | -40.12 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 63.20 | -36.80 | 41 | 26.8 | -63.45 | -4.14 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.77 | -38.23 | 259 | 24.7 | -36.10 | -8.91 | -36.27 | 190 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.37 | -32.03 | 186 |
| 42 | RSI momentum · 1h | momentum | 61.12 | -38.88 | 243 | 16.9 | -39.86 | -8.02 | -40.13 | 182 |
| 43 | Donchian 20/10 · 1h | breakout | 60.41 | -39.59 | 227 | 19.4 | -38.53 | -7.55 | -39.06 | 180 |
| 44 | Stochastic reversion · 1h | reversion | 60.36 | -39.64 | 531 | 36.7 | -38.70 | -3.95 | -40.32 | 454 |
| 45 | EMA 20/50 cross · 1h | trend | 59.98 | -40.02 | 168 | 9.5 | -37.04 | -9.22 | -37.99 | 116 |
| 46 | Hold BTC | benchmark | 59.17 | -40.83 | 7 | 14.3 | -44.11 | -4.99 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 57.71 | -42.29 | 702 | 24.6 | -43.63 | -7.47 | -43.74 | 613 |
| 48 | OBV trend · 1h | momentum | 57.26 | -42.74 | 414 | 19.6 | -41.80 | -9.30 | -41.84 | 200 |
| 49 | Triple EMA stack · 1h | trend | 56.83 | -43.17 | 217 | 14.3 | -39.27 | -8.98 | -39.48 | 146 |
| 50 | ROC + volume · 1h | momentum | 56.79 | -43.21 | 559 | 27.2 | -40.72 | -7.27 | -40.85 | 317 |
| 51 | EMA 9/21 cross · 1h | trend | 55.63 | -44.37 | 368 | 13.9 | -39.74 | -8.00 | -40.00 | 284 |
| 52 | MFI reversion · 1h | reversion | 51.70 | -48.30 | 670 | 32.5 | -40.81 | -5.74 | -43.41 | 194 |
| 53 | MACD cross · 1h | trend | 51.49 | -48.51 | 601 | 22.1 | -54.46 | -8.52 | -54.87 | 505 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.35 | -9.92 | -61.69 | 686 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.51 | -9.32 | -57.98 | 600 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.04 | -37.70 | -99.05 | 5410 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.95 | -29.88 | -84.05 | 1395 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.17 | -41.38 | -93.17 | 2302 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.83 | -26.52 | -90.85 | 1870 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.74 | -30.14 | -89.75 | 2174 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.05 | -25.20 | -85.06 | 1748 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -42.81 | -97.89 | 3355 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.89 | -42.59 | -95.89 | 3201 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.44 | -32.87 | -92.44 | 2157 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.51 | -29.00 | -78.60 | 1485 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.82 | -99.75 | 6337 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.72 | -32.13 | -92.75 | 2442 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.39 | -34.31 | -93.39 | 2953 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.26 | -99.78 | 5925 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.51 | -37.15 | -92.52 | 2157 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.53 | -18.64 | -50.53 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.73 | -22.95 | -81.98 | 1758 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.76 | -11.13 | -59.77 | 1140 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.65 | -47.40 | -96.65 | 3039 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -25.69 | -3.01 | -31.78 | 213 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.45 | -7.62 | -51.16 | 512 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.24 | -55.22 | -99.24 | 5162 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.51 | -20.95 | -69.98 | 1193 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.15 | -37.64 | -94.17 | 2633 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.81 | -4.81 | -43.60 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.30 | -4.86 | -47.98 | 271 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.48 | -28.73 | -82.48 | 1566 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.84 | -99.77 | 6493 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.18 | -29.56 | -93.29 | 2567 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.44 | -21.42 | -86.60 | 2067 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.00 | -29.46 | -92.02 | 2151 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.44 | -48.16 | -98.45 | 4090 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.96 | -43.03 | -90.96 | 2241 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.68 | -26.57 | -65.99 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.97 | -20.05 | -68.14 | 1089 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.26 | -16.95 | -87.37 | 1887 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.36 | -46.73 | -98.36 | 4478 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -91.71 | -99.92 | 7981 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.64 | -5.32 | -44.92 | 294 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-11T20:35 | MFI reversion · 1h | buy | LABU | 5.17 | — | entry |
| 2026-12-11T20:30 | Connors RSI(2) · 1h | sell | SQQQ | 18.60 | 0.40 | exit signal |
| 2026-12-11T20:30 | Heikin-Ashi · 1h | buy | TSLA | 14.40 | — | entry signal |
| 2026-12-11T20:30 | Heikin-Ashi · 1h | buy | NVDA | 8.64 | — | rebalance up |
| 2026-12-11T20:30 | Heikin-Ashi · 1h | buy | META | 9.13 | — | rebalance up |
| 2026-12-11T20:30 | Heikin-Ashi · 1h | buy | DOGE-USD | 8.64 | — | rebalance up |
| 2026-12-11T20:30 | Heikin-Ashi · 1h | sell | UPRO | 5.23 | -0.08 | exit signal |
| 2026-12-11T20:30 | Heikin-Ashi · 1h | sell | TQQQ | 5.23 | -0.08 | exit signal |
| 2026-12-11T20:30 | Heikin-Ashi · 1h | sell | TECL | 5.14 | -0.12 | exit signal |
| 2026-12-11T20:30 | Heikin-Ashi · 1h | sell | SPY | 5.28 | -0.03 | exit signal |
| 2026-12-11T20:30 | Heikin-Ashi · 1h | sell | SOXL | 5.22 | -0.09 | exit signal |
| 2026-12-11T20:30 | Heikin-Ashi · 1h | sell | QQQ | 5.28 | -0.03 | exit signal |
| 2026-12-11T20:30 | MACD cross · 1h | buy | UPRO | 3.42 | — | entry |
| 2026-12-11T20:30 | MACD cross · 1h | sell | LABU | 3.42 | -0.16 | exit signal |
| 2026-12-11T20:25 | MFI reversion · 1h | sell | LABU | 5.56 | -0.36 | target is flat |
| 2026-12-11T20:15 | MFI reversion · 1h | buy | GOOGL | 5.13 | — | entry |
| 2026-12-11T20:15 | MFI reversion · 1h | sell | TQQQ | 5.13 | -0.07 | target is flat |
| 2026-12-11T20:10 | Opening range 30m | buy | PLTR | 3.91 | — | entry |
| 2026-12-11T20:10 | Opening range 30m | buy | NVDA | 5.43 | — | rebalance up |
| 2026-12-11T20:10 | Opening range 30m | buy | ETHU | 5.02 | — | rebalance up |
| 2026-12-11T20:10 | Opening range 30m | sell | TNA | 7.15 | -0.10 | stop-loss |
| 2026-12-11T20:10 | Opening range 30m | sell | IWM | 7.21 | -0.04 | stop-loss |
| 2026-12-11T20:05 | Gap and go | sell | SOXL | 26.59 | 1.12 | stop-loss |
| 2026-12-11T20:00 | Heikin-Ashi · 1h | sell | BTC-USD | 5.26 | -0.06 | exit signal |
| 2026-12-11T19:55 | Day trade: Stocks in Play ORB | sell | TNA | 22.93 | -0.12 | target is flat |
| 2026-12-11T19:55 | Opening range 15m | buy | PLTR | 3.48 | — | entry |
| 2026-12-11T19:55 | Opening range 15m | buy | NVDA | 4.81 | — | rebalance up |
| 2026-12-11T19:55 | Opening range 15m | buy | ETHU | 4.46 | — | rebalance up |
| 2026-12-11T19:55 | Opening range 15m | sell | TNA | 6.35 | -0.07 | exit signal |
| 2026-12-11T19:55 | Opening range 15m | sell | IWM | 6.40 | -0.02 | exit signal |
| 2026-12-11T19:50 | MFI reversion · 1h | buy | UPRO | 3.44 | — | entry |
| 2026-12-11T19:50 | MFI reversion · 1h | buy | TQQQ | 3.07 | — | rebalance up |
| 2026-12-11T19:50 | MFI reversion · 1h | sell | SPY | 6.50 | -0.01 | target is flat |
| 2026-12-11T19:45 | MFI reversion · 1h | buy | TQQQ | 2.13 | — | entry |
| 2026-12-11T19:45 | MFI reversion · 1h | sell | GOOGL | 2.13 | -0.00 | target is flat |
| 2026-12-11T19:30 | ROC + volume · 1h | sell | SOXL | 14.30 | 0.12 | exit signal |
| 2026-12-11T19:30 | Heikin-Ashi · 1h | buy | NVDA | 5.82 | — | entry signal |
| 2026-12-11T19:30 | Heikin-Ashi · 1h | buy | DOGE-USD | 5.82 | — | entry |
| 2026-12-11T19:30 | Heikin-Ashi · 1h | sell | TNA | 5.24 | -0.07 | exit signal |
| 2026-12-11T19:30 | Heikin-Ashi · 1h | sell | IWM | 5.29 | -0.03 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 20:40:05.000121+00:00 -> 2026-12-11 20:50:05.000121+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
