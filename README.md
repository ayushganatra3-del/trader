# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T22:09:05.000195+00:00 · 93559 ticks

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

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 30.94 · VIX 23.58 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 2.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 48591 decisions in 3942 calls, $0.5993 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T22:09 | 1 / 2 / 2 | cash |  |
| Breezy | 2026-12-11T22:09 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-11T22:09 | 0 / 5 / 0 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.01 | 14.02 | 0 | — | 8.46 | 2.80 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.03 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.67 | 3.62 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.64 | 1.64 | 0 | — | -1.01 | -0.13 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.37 | -2.63 | 0 | — | -3.10 | -0.48 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.06 | -5.94 | 0 | — | -9.37 | -2.31 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.34 | -7.66 | 80 | 46.2 | -0.61 | 0.09 | -13.58 | 74 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -7.26 | -8.28 | -7.67 | 48 |
| 14 | Agent (rotation) | meta | 90.42 | -9.58 | 329 | 32.8 | -2.85 | -0.69 | -9.18 | 235 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.93 | -10.07 | 0 | — | -13.32 | -2.72 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.98 | -0.47 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.11 | -13.89 | 131 | 22.1 | -7.43 | -6.19 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -14.92 | -4.84 | -15.80 | 58 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -6.05 | -1.63 | -11.99 | 96 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.45 | -3.54 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.34 | -24.66 | 224 | 40.2 | -23.99 | -4.20 | -26.00 | 159 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -21.23 | -4.52 | -23.45 | 222 |
| 28 | Connors RSI(2) · 1h | reversion | 73.25 | -26.75 | 282 | 40.1 | -16.62 | -6.69 | -18.07 | 75 |
| 29 | Parabolic SAR · 1h | trend | 72.71 | -27.29 | 274 | 29.9 | -26.04 | -5.45 | -27.33 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.81 | -28.18 | 235 | 33.6 | -21.04 | -8.75 | -21.52 | 55 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.96 | -29.04 | 3 | 0.0 | -21.83 | -2.49 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.34 | -30.66 | 32 | 37.5 | -60.64 | -2.97 | -67.33 | 23 |
| 33 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 34 | Keltner breakout · 1h | breakout | 68.68 | -31.32 | 179 | 24.6 | -29.83 | -6.85 | -30.09 | 138 |
| 35 | Donchian 55/20 · 1h | breakout | 68.65 | -31.35 | 116 | 13.8 | -31.28 | -7.79 | -31.86 | 77 |
| 36 | ADX DI cross · 1h | trend | 67.82 | -32.18 | 333 | 21.0 | -41.25 | -7.06 | -41.67 | 303 |
| 37 | Daily: Momentum burst | daily | 64.81 | -35.19 | 39 | 15.4 | -37.10 | -5.06 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.93 | -36.07 | 266 | 21.8 | -39.40 | -6.64 | -40.12 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 63.36 | -36.64 | 41 | 26.8 | -63.36 | -4.13 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.88 | -38.12 | 259 | 24.7 | -35.99 | -8.88 | -36.27 | 190 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.37 | -32.03 | 186 |
| 42 | RSI momentum · 1h | momentum | 61.27 | -38.73 | 243 | 16.9 | -39.72 | -7.98 | -40.13 | 182 |
| 43 | Donchian 20/10 · 1h | breakout | 60.56 | -39.44 | 227 | 19.4 | -37.65 | -7.32 | -38.33 | 177 |
| 44 | Stochastic reversion · 1h | reversion | 60.23 | -39.77 | 531 | 36.7 | -38.83 | -3.97 | -40.32 | 454 |
| 45 | EMA 20/50 cross · 1h | trend | 60.03 | -39.97 | 168 | 9.5 | -37.00 | -9.20 | -37.99 | 116 |
| 46 | Hold BTC | benchmark | 59.31 | -40.69 | 7 | 14.3 | -43.98 | -4.97 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 57.72 | -42.28 | 703 | 24.6 | -43.61 | -7.47 | -43.72 | 613 |
| 48 | OBV trend · 1h | momentum | 57.36 | -42.64 | 414 | 19.6 | -41.70 | -9.27 | -41.84 | 200 |
| 49 | Triple EMA stack · 1h | trend | 56.94 | -43.06 | 217 | 14.3 | -39.12 | -8.92 | -39.48 | 146 |
| 50 | ROC + volume · 1h | momentum | 56.89 | -43.11 | 559 | 27.2 | -39.68 | -7.03 | -40.10 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 55.76 | -44.24 | 368 | 13.9 | -39.60 | -7.96 | -40.00 | 284 |
| 52 | MFI reversion · 1h | reversion | 51.62 | -48.38 | 673 | 32.5 | -40.92 | -5.76 | -43.41 | 194 |
| 53 | MACD cross · 1h | trend | 51.51 | -48.49 | 602 | 22.1 | -54.60 | -8.54 | -55.01 | 507 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.50 | -9.95 | -61.69 | 688 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.72 | -9.39 | -57.98 | 597 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.05 | -37.67 | -99.05 | 5414 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.95 | -29.79 | -84.06 | 1397 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.20 | -41.53 | -93.20 | 2307 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.82 | -26.49 | -90.83 | 1871 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.75 | -30.06 | -89.76 | 2177 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.00 | -25.14 | -85.01 | 1746 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -42.81 | -97.89 | 3356 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.89 | -42.55 | -95.89 | 3205 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.43 | -32.73 | -92.43 | 2158 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.45 | -28.80 | -78.61 | 1485 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.90 | -99.75 | 6339 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.71 | -32.13 | -92.74 | 2443 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.40 | -34.30 | -93.40 | 2953 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.30 | -99.78 | 5928 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.52 | -37.16 | -92.54 | 2161 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.27 | -18.58 | -50.27 | 649 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.74 | -22.96 | -81.98 | 1763 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.73 | -11.13 | -59.77 | 1140 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.65 | -47.34 | -96.65 | 3040 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -23.23 | -2.84 | -27.81 | 183 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.46 | -7.62 | -51.16 | 512 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -55.30 | -99.24 | 5158 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.56 | -21.08 | -69.98 | 1197 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.15 | -37.67 | -94.16 | 2636 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.91 | -4.83 | -43.62 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.33 | -4.87 | -47.98 | 271 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.51 | -28.80 | -82.53 | 1568 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.95 | -99.76 | 6486 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.15 | -29.48 | -93.25 | 2562 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.47 | -21.48 | -86.60 | 2067 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.99 | -29.47 | -92.02 | 2150 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.44 | -48.21 | -98.44 | 4084 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.95 | -43.05 | -90.97 | 2242 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.68 | -26.57 | -65.99 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.01 | -20.06 | -68.18 | 1090 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.11 | -16.88 | -87.27 | 1882 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.36 | -46.79 | -98.36 | 4474 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -92.09 | -99.92 | 7982 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.10 | -5.39 | -44.92 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-11T22:00 | MACD cross · 1h | buy | SOL-USD | 1.99 | — | entry signal |
| 2026-12-11T21:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 14.39 | -0.07 | exit signal |
| 2026-12-11T21:00 | MACD cross · 1h | buy | XRP-USD | 3.68 | — | entry signal |
| 2026-12-11T21:00 | MACD cross · 1h | sell | SOL-USD | 5.66 | -0.09 | exit signal |
| 2026-12-11T20:55 | Day trade: Stocks in Play ORB | sell | UPRO | 22.96 | -0.11 | target is flat |
| 2026-12-11T20:55 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | TQQQ | 110.97 | 1.41 | target is flat |
| 2026-12-11T20:55 | Opening range 30m | sell | UPRO | 7.19 | -0.03 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | TQQQ | 7.30 | 0.08 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | TECL | 7.36 | 0.11 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | SPY | 7.24 | -0.01 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | SOXL | 7.49 | 0.24 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | QQQ | 7.26 | 0.03 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | PLTR | 3.89 | -0.03 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | NVDA | 6.65 | -0.05 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | MSFT | 5.82 | -0.02 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | META | 7.30 | 0.06 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | ETHU | 6.66 | -0.06 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | BITX | 5.41 | -0.08 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | AMD | 7.31 | 0.06 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | UPRO | 6.37 | -0.03 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | TQQQ | 6.46 | 0.07 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | TECL | 6.52 | 0.10 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | SPY | 6.41 | -0.01 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | SOXL | 6.64 | 0.27 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | QQQ | 6.44 | 0.02 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | PLTR | 3.46 | -0.02 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | NVDA | 5.92 | -0.04 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | MSFT | 5.16 | -0.02 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | META | 6.47 | 0.05 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | ETHU | 5.91 | -0.06 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | BITX | 4.79 | -0.07 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 15m | sell | AMD | 6.48 | 0.14 | end-of-day flatten |
| 2026-12-11T20:50 | MFI reversion · 1h | buy | UPRO | 3.04 | — | rebalance up |
| 2026-12-11T20:50 | MFI reversion · 1h | sell | TQQQ | 5.73 | -0.02 | target is flat |
| 2026-12-11T20:45 | MFI reversion · 1h | buy | TQQQ | 5.74 | — | entry |
| 2026-12-11T20:45 | MFI reversion · 1h | sell | GOOGL | 5.15 | 0.01 | target is flat |
| 2026-12-11T20:45 | MFI reversion · 1h | sell | AAPL | 5.79 | -0.02 | target is flat |
| 2026-12-11T20:35 | MFI reversion · 1h | buy | LABU | 5.17 | — | entry |
| 2026-12-11T20:30 | Connors RSI(2) · 1h | sell | SQQQ | 18.60 | 0.40 | exit signal |
| 2026-12-11T20:30 | Heikin-Ashi · 1h | buy | TSLA | 14.40 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 22:09:05.000195+00:00 -> 2026-12-11 22:19:05.000195+00:00); yahoo: Yahoo NTZ: GET https://query2.finance.yahoo.com/v8/finance/chart/NTZ: HTTP 429 Too Many Requests

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
