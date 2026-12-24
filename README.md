# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T09:15:05.000127+00:00 · 111325 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.79 (-23.21%)

Closed trades 371, win rate 40.4%, fees £9.14, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, PRLD 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-23)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 21.07 · VIX 15.68 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.2, PLTR 5.9, QQQ 5.6, META 5.2, AMD 4.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 8250 decisions in 1650 calls, $0.1148 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T09:15 | 2 / 3 / 0 | SOL-USD 17% |  |
| Breezy | 2026-12-24T09:15 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-24T09:15 | 3 / 2 / 0 | ETH-USD 67% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.82 | +18.38% | 14 |
| CCI reversion | AMZN | 2.71 | +2.19% | 10 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.91% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.35 | 20.35 | 0 | — | 7.37 | 2.59 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 2.46 | 0.54 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.61 | 3.61 | 91 | 45.1 | 18.00 | 2.43 | -13.58 | 69 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -3.07 | -0.40 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.53 | 3.59 | -4.07 | 217 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.64 | 1.64 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.04 | -0.95 | 0 | — | -3.46 | -0.66 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 248 | 35.5 | -4.76 | -3.91 | -7.14 | 36 |
| 13 | Agent (rotation) | meta | 96.03 | -3.97 | 398 | 35.9 | -2.48 | -0.55 | -9.40 | 245 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.13 | -4.87 | 62 | 27.4 | -8.91 | -1.04 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 95.06 | -4.94 | 0 | — | -5.23 | -0.88 | -14.03 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.00 | -14.00 | 110 | 24.5 | -5.46 | -1.47 | -12.87 | 62 |
| 20 | Opening range 30m | breakout | 84.31 | -15.69 | 680 | 36.5 | -7.54 | -1.86 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -8.77 | -2.06 | -14.62 | 88 |
| 23 | Daily: Bullish score | daily | 80.55 | -19.45 | 28 | 21.4 | -9.67 | -2.55 | -15.17 | 19 |
| 24 | Trend pullback · 1h | trend | 80.26 | -19.74 | 154 | 20.1 | -12.61 | -4.79 | -14.50 | 44 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.48 | -20.52 | 3 | 0.0 | -5.96 | -0.47 | -27.46 | 1 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -17.81 | -3.71 | -22.73 | 198 |
| 27 | Parabolic SAR · 1h | trend | 74.85 | -25.15 | 305 | 29.5 | -28.42 | -4.91 | -34.32 | 204 |
| 28 | Opening range 15m | breakout | 73.74 | -26.26 | 880 | 34.3 | -16.39 | -4.17 | -18.78 | 647 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -21.70 | -3.82 | -22.82 | 125 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.55 | -6.48 | -16.61 | 61 |
| 31 | Keltner breakout · 1h | breakout | 71.05 | -28.95 | 212 | 28.8 | -24.14 | -5.36 | -28.77 | 149 |
| 32 | ADX DI cross · 1h | trend | 70.13 | -29.87 | 372 | 21.8 | -31.13 | -4.79 | -36.41 | 303 |
| 33 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.15 | -6.73 | -15.37 | 96 |
| 34 | Ichimoku · 1h | trend | 68.36 | -31.64 | 150 | 16.0 | -21.72 | -5.17 | -23.59 | 99 |
| 35 | Bollinger breakout · 1h | breakout | 68.07 | -31.93 | 296 | 29.1 | -28.36 | -5.44 | -35.74 | 195 |
| 36 | Donchian 55/20 · 1h | breakout | 67.84 | -32.16 | 133 | 13.5 | -27.00 | -6.51 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 67.83 | -32.17 | 41 | 14.6 | -31.48 | -4.00 | -37.58 | 35 |
| 38 | Supertrend · 1h | trend | 65.95 | -34.05 | 298 | 24.8 | -29.31 | -4.69 | -33.75 | 204 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.90 | -4.67 | -28.31 | 174 |
| 40 | RSI momentum · 1h | momentum | 64.96 | -35.04 | 270 | 18.9 | -29.64 | -5.48 | -35.58 | 188 |
| 41 | Donchian 20/10 · 1h | breakout | 64.50 | -35.50 | 259 | 23.6 | -31.92 | -5.48 | -37.29 | 181 |
| 42 | Max aggression: 1-day momentum | meta | 63.01 | -36.99 | 48 | 29.2 | -23.49 | -0.50 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 62.95 | -37.05 | 623 | 38.8 | -34.65 | -3.33 | -41.12 | 435 |
| 44 | Hold BTC | benchmark | 61.84 | -38.16 | 7 | 14.3 | -41.34 | -4.18 | -49.86 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 61.52 | -38.48 | 185 | 10.8 | -24.43 | -5.03 | -27.76 | 116 |
| 46 | Heikin-Ashi · 1h | trend | 60.29 | -39.71 | 790 | 25.9 | -35.74 | -5.29 | -39.48 | 615 |
| 47 | ROC + volume · 1h | momentum | 58.94 | -41.06 | 640 | 29.5 | -33.69 | -5.22 | -40.62 | 318 |
| 48 | Max aggression: 5-day momentum | meta | 57.97 | -42.03 | 38 | 34.2 | -58.04 | -2.25 | -67.77 | 24 |
| 49 | Triple EMA stack · 1h | trend | 57.73 | -42.27 | 251 | 15.1 | -27.07 | -5.28 | -30.71 | 160 |
| 50 | EMA 9/21 cross · 1h | trend | 56.70 | -43.30 | 407 | 15.2 | -28.93 | -4.94 | -34.78 | 277 |
| 51 | OBV trend · 1h | momentum | 55.59 | -44.41 | 479 | 20.3 | -39.34 | -8.08 | -41.05 | 224 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.07 | -7.69 | -59.56 | 628 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.59 | -8.49 | -57.49 | 590 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -33.60 | -98.93 | 5420 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.15 | -24.56 | -83.49 | 1352 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.03 | -35.41 | -92.16 | 2252 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.01 | -23.34 | -89.23 | 1803 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.30 | -26.55 | -88.48 | 2141 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.28 | -22.42 | -82.39 | 1751 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.40 | -36.09 | -97.44 | 3260 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.49 | -37.29 | -95.53 | 3241 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.86 | -31.39 | -91.92 | 2235 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.50 | -25.98 | -76.65 | 1483 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -48.51 | -99.71 | 6032 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.88 | -6.54 | -54.01 | 485 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.58 | -26.40 | -90.61 | 2374 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.28 | -32.90 | -93.28 | 2947 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -52.55 | -99.74 | 5752 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.80 | -32.44 | -91.83 | 2098 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.72 | -22.83 | -53.81 | 668 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.79 | -23.91 | -84.17 | 1906 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.59 | -9.49 | -59.49 | 1148 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.98 | -42.62 | -95.99 | 3079 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.63 | -4.60 | -42.98 | 212 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.52 | -5.56 | -49.11 | 481 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -49.27 | -99.15 | 4905 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.98 | -18.53 | -68.29 | 1230 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.24 | -33.52 | -93.26 | 2634 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.02 | -3.68 | -40.87 | 412 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.58 | -3.79 | -42.49 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.07 | -26.30 | -81.64 | 1574 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -53.27 | -99.72 | 6174 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.43 | -27.63 | -92.46 | 2416 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.36 | -22.17 | -86.42 | 1910 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.52 | -27.61 | -91.65 | 2080 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -44.43 | -98.35 | 3903 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.56 | -37.85 | -90.61 | 2231 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.55 | -22.92 | -65.52 | 817 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.78 | -15.35 | -63.28 | 1086 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.63 | -16.47 | -86.72 | 1796 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.22 | -42.98 | -98.22 | 4245 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -94.58 | -99.90 | 7833 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.31 | -4.20 | -42.06 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.36 | -4.74 | -44.18 | 246 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-24T09:00 | Agent (rotation) | buy | SOL-USD | 8.00 | — | entry |
| 2026-12-24T09:00 | Squeeze breakout · 1h | buy | SOL-USD | 21.36 | — | entry signal |
| 2026-12-24T09:00 | Supertrend · 1h | buy | DOGE-USD | 3.66 | — | entry signal |
| 2026-12-24T08:00 | Agent (rotation) | buy | BTC-USD | 7.99 | — | entry |
| 2026-12-24T08:00 | Squeeze breakout · 1h | buy | BTC-USD | 21.42 | — | entry signal |
| 2026-12-24T08:00 | Keltner breakout · 1h | buy | XRP-USD | 3.42 | — | entry signal |
| 2026-12-24T08:00 | Supertrend · 1h | buy | ETH-USD | 3.88 | — | entry signal |
| 2026-12-24T06:00 | Agent (rotation) | buy | XRP-USD | 7.99 | — | entry |
| 2026-12-24T06:00 | Agent (rotation) | buy | ETH-USD | 7.99 | — | entry |
| 2026-12-24T06:00 | Squeeze breakout · 1h | buy | XRP-USD | 21.39 | — | entry signal |
| 2026-12-24T06:00 | Squeeze breakout · 1h | buy | ETH-USD | 21.39 | — | entry signal |
| 2026-12-24T06:00 | Bollinger breakout · 1h | buy | ETH-USD | 5.50 | — | entry signal |
| 2026-12-24T06:00 | Bollinger breakout · 1h | buy | BTC-USD | 11.32 | — | entry signal |
| 2026-12-24T05:00 | Supertrend · 1h | buy | XRP-USD | 4.12 | — | entry signal |
| 2026-12-24T04:00 | Donchian 20/10 · 1h | buy | XRP-USD | 2.69 | — | entry signal |
| 2026-12-23T21:00 | Stochastic reversion · 1h | sell | ETH-USD | 3.81 | 0.04 | exit signal |
| 2026-12-23T21:00 | VWAP reversion · 1h | sell | ETH-USD | 18.27 | 0.14 | exit signal |
| 2026-12-23T21:00 | VWAP reversion · 1h | sell | DOGE-USD | 18.32 | 0.19 | exit signal |
| 2026-12-23T20:55 | Day trade: Stocks in Play ORB | sell | QQQ | 24.29 | 0.07 | target is flat |
| 2026-12-23T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | TQQQ | 106.70 | 1.84 | target is flat |
| 2026-12-23T20:55 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 95.13 | 3.46 | target is flat |
| 2026-12-23T20:55 | OBV trend · 1h | buy | COIN | 2.64 | — | entry |
| 2026-12-23T20:55 | OBV trend · 1h | sell | AMD | 2.54 | 0.02 | target is flat |
| 2026-12-23T20:55 | ROC + volume · 1h | buy | TSLA | 8.41 | — | entry |
| 2026-12-23T20:55 | ROC + volume · 1h | buy | SPY | 8.42 | — | entry |
| 2026-12-23T20:55 | ROC + volume · 1h | buy | MSTR | 8.42 | — | entry |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | NVDA | 9.01 | 0.05 | target is flat |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | ETHU | 3.38 | 0.13 | rebalance down |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | BITX | 3.27 | 0.10 | rebalance down |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | AMZN | 6.15 | 0.09 | rebalance down |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | AMD | 3.45 | 0.03 | rebalance down |
| 2026-12-23T20:55 | Opening range 30m | sell | TSLA | 10.48 | 0.05 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | TQQQ | 6.42 | 0.09 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | SPY | 8.41 | 0.02 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | QQQ | 10.50 | 0.05 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | PLTR | 10.46 | -0.03 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | NVDA | 10.71 | 0.28 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | ETHU | 8.43 | 0.17 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | COIN | 8.41 | 0.01 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | BITX | 10.49 | 0.14 | end-of-day flatten |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
