# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T02:00:05.000151+00:00 · 109471 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.58 (-23.42%)

Closed trades 368, win rate 40.2%, fees £9.09, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-22)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.35 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, PLTR 6.4, TSLA 6.2, META 5.9, QQQ 4.5, AMD 3.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 1800 decisions in 360 calls, $0.0253 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T02:00 | 0 / 4 / 1 | cash |  |
| Breezy | 2026-12-23T02:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-23T02:00 | 1 / 4 / 0 | ETH-USD 55% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.16 | +16.17% | 12 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| CCI reversion | AMZN | 2.38 | +1.99% | 9 |
| MFI reversion | BITX | 2.31 | +11.90% | 7 |
| RSI(14) reversion | BITX | 2.25 | +7.91% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.91 | 19.91 | 0 | — | 7.12 | 2.22 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.85 | 4.85 | 39 | 53.8 | 0.65 | 0.29 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.69 | -0.44 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.27 | 3.51 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.35 | 2.35 | 90 | 45.6 | 16.42 | 2.25 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.56 | 0.56 | 0 | — | 0.77 | 0.30 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.12 | -1.88 | 0 | — | -4.49 | -0.97 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.70 | -3.30 | 237 | 35.0 | -3.20 | -2.09 | -6.78 | 39 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.89 | -0.39 | -9.40 | 248 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.19 | -5.81 | 0 | — | -6.04 | -1.08 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.67 | -8.33 | 61 | 26.2 | -12.70 | -1.62 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.20 | -1.38 | -13.36 | 63 |
| 20 | Opening range 30m | breakout | 83.75 | -16.25 | 669 | 36.0 | -9.06 | -2.43 | -10.11 | 495 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.30 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.32 | -18.68 | 172 | 41.9 | 1.40 | 0.53 | -7.24 | 81 |
| 23 | Trend pullback · 1h | trend | 80.56 | -19.44 | 150 | 20.7 | -13.55 | -5.23 | -13.99 | 35 |
| 24 | Daily: Bullish score | daily | 80.27 | -19.73 | 28 | 21.4 | -12.80 | -2.82 | -15.36 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.27 | -21.73 | 3 | 0.0 | -8.91 | -0.62 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 368 | 40.2 | -16.47 | -3.44 | -21.10 | 195 |
| 27 | Parabolic SAR · 1h | trend | 74.54 | -25.46 | 302 | 29.1 | -29.56 | -5.01 | -34.93 | 193 |
| 28 | Opening range 15m | breakout | 74.16 | -25.84 | 863 | 34.1 | -17.24 | -4.22 | -17.78 | 644 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -22.54 | -3.98 | -22.87 | 128 |
| 30 | Volume breakout · 1h | breakout | 72.09 | -27.91 | 273 | 35.2 | -14.72 | -6.10 | -16.01 | 65 |
| 31 | Keltner breakout · 1h | breakout | 70.87 | -29.13 | 212 | 28.8 | -24.23 | -4.86 | -30.41 | 151 |
| 32 | ADX DI cross · 1h | trend | 69.53 | -30.47 | 371 | 21.6 | -32.50 | -5.10 | -37.08 | 299 |
| 33 | Connors RSI(2) · 1h | reversion | 69.31 | -30.69 | 324 | 39.5 | -14.76 | -7.10 | -15.61 | 91 |
| 34 | Ichimoku · 1h | trend | 68.37 | -31.64 | 150 | 16.0 | -22.49 | -5.41 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.54 | -32.46 | 295 | 28.8 | -27.13 | -5.15 | -34.64 | 201 |
| 36 | Donchian 55/20 · 1h | breakout | 66.97 | -33.03 | 132 | 13.6 | -27.94 | -6.83 | -28.24 | 91 |
| 37 | Daily: Momentum burst | daily | 66.49 | -33.51 | 41 | 14.6 | -33.96 | -4.26 | -37.58 | 36 |
| 38 | Supertrend · 1h | trend | 66.04 | -33.96 | 292 | 25.0 | -29.53 | -4.63 | -34.02 | 199 |
| 39 | MACD zero-line · 1h | trend | 65.77 | -34.23 | 272 | 27.2 | -25.63 | -5.09 | -30.59 | 177 |
| 40 | RSI momentum · 1h | momentum | 64.53 | -35.47 | 267 | 19.1 | -30.61 | -5.72 | -35.75 | 184 |
| 41 | Donchian 20/10 · 1h | breakout | 64.01 | -35.98 | 257 | 23.0 | -29.78 | -5.22 | -35.29 | 185 |
| 42 | Stochastic reversion · 1h | reversion | 61.70 | -38.30 | 618 | 38.5 | -36.41 | -3.60 | -42.05 | 435 |
| 43 | Max aggression: 1-day momentum | meta | 61.43 | -38.57 | 47 | 29.8 | -28.17 | -0.78 | -55.29 | 34 |
| 44 | EMA 20/50 cross · 1h | trend | 60.89 | -39.12 | 183 | 10.9 | -26.71 | -5.73 | -29.58 | 114 |
| 45 | Hold BTC | benchmark | 60.58 | -39.42 | 7 | 14.3 | -43.23 | -4.40 | -50.54 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 60.11 | -39.89 | 786 | 26.1 | -34.89 | -5.06 | -39.22 | 599 |
| 47 | ROC + volume · 1h | momentum | 58.25 | -41.75 | 637 | 29.4 | -33.97 | -5.27 | -40.07 | 321 |
| 48 | Triple EMA stack · 1h | trend | 57.27 | -42.73 | 246 | 15.4 | -30.59 | -6.20 | -33.33 | 154 |
| 49 | EMA 9/21 cross · 1h | trend | 56.24 | -43.76 | 403 | 14.9 | -32.35 | -5.44 | -37.33 | 277 |
| 50 | Max aggression: 5-day momentum | meta | 55.95 | -44.05 | 38 | 34.2 | -58.61 | -2.30 | -67.77 | 24 |
| 51 | OBV trend · 1h | momentum | 55.32 | -44.68 | 472 | 20.1 | -40.71 | -8.66 | -41.68 | 213 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.65 | -8.49 | -61.53 | 648 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.65 | -8.76 | -58.11 | 597 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -33.29 | -98.94 | 5376 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.52 | -25.80 | -83.93 | 1354 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.15 | -35.12 | -92.47 | 2240 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.14 | -23.60 | -89.57 | 1807 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.53 | -26.84 | -88.96 | 2133 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.28 | -22.15 | -82.28 | 1739 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.40 | -36.15 | -97.50 | 3274 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.50 | -37.12 | -95.69 | 3204 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.64 | -30.57 | -91.85 | 2175 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.91 | -25.70 | -77.55 | 1468 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -49.64 | -99.73 | 6117 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.19 | -6.28 | -52.76 | 486 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.75 | -26.11 | -91.17 | 2368 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.34 | -33.04 | -93.34 | 2974 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.75 | -49.98 | -99.76 | 5780 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.99 | -31.99 | -92.44 | 2119 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.23 | -22.44 | -53.24 | 659 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.90 | -23.72 | -84.76 | 1873 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.57 | -9.40 | -59.45 | 1142 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.01 | -40.54 | -96.19 | 3039 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.99 | -4.18 | -37.96 | 226 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.66 | -5.73 | -49.73 | 485 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -50.01 | -99.18 | 4969 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.92 | -18.49 | -68.81 | 1211 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.33 | -32.76 | -93.69 | 2610 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.51 | -4.38 | -42.38 | 422 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.01 | -4.09 | -45.50 | 266 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.63 | -25.98 | -82.77 | 1557 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -54.12 | -99.73 | 6225 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.54 | -27.29 | -92.59 | 2450 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.66 | -21.97 | -86.74 | 1938 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.67 | -27.52 | -91.68 | 2101 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -44.76 | -98.39 | 3946 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.44 | -39.08 | -90.86 | 2236 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.14 | -22.75 | -66.83 | 809 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.06 | -15.83 | -65.61 | 1077 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.10 | -16.39 | -87.30 | 1835 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -43.98 | -98.27 | 4288 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -82.60 | -99.90 | 7798 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.86 | -4.10 | -42.06 | 188 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.72 | -4.76 | -45.23 | 268 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-23T02:00 | EMA 20/50 cross · 1h | buy | XRP-USD | 4.35 | — | entry signal |
| 2026-12-23T01:35 | MACD zero-line · 1h | buy | SOL-USD | 3.42 | — | rebalance up |
| 2026-12-23T01:35 | MACD zero-line · 1h | buy | DOGE-USD | 3.34 | — | rebalance up |
| 2026-12-23T01:35 | MACD zero-line · 1h | sell | XRP-USD | 13.11 | -0.37 | stop-loss |
| 2026-12-23T01:10 | Donchian 55/20 · 1h | sell | DOGE-USD | 3.34 | -0.11 | stop-loss |
| 2026-12-23T01:10 | Triple EMA stack · 1h | buy | ETH-USD | 3.36 | — | entry |
| 2026-12-23T01:10 | Triple EMA stack · 1h | sell | DOGE-USD | 3.36 | -0.11 | stop-loss |
| 2026-12-23T01:10 | EMA 20/50 cross · 1h | sell | DOGE-USD | 4.56 | -0.15 | stop-loss |
| 2026-12-23T01:00 | Three white soldiers · 1h | sell | SOL-USD | 25.02 | -0.36 | exit signal |
| 2026-12-23T01:00 | Volume breakout · 1h | sell | SOL-USD | 10.18 | -0.14 | exit signal |
| 2026-12-23T00:35 | Three white soldiers · 1h | sell | XRP-USD | 24.88 | -0.62 | stop-loss |
| 2026-12-23T00:35 | ROC + volume · 1h | sell | ETH-USD | 14.41 | -0.17 | stop-loss |
| 2026-12-23T00:25 | ROC + volume · 1h | buy | ETH-USD | 11.64 | — | rebalance up |
| 2026-12-23T00:25 | ROC + volume · 1h | sell | DOGE-USD | 11.64 | -0.10 | stop-loss |
| 2026-12-23T00:25 | EMA 20/50 cross · 1h | buy | ETH-USD | 1.75 | — | entry |
| 2026-12-23T00:25 | EMA 20/50 cross · 1h | sell | SOL-USD | 1.75 | -0.06 | stop-loss |
| 2026-12-23T00:20 | ROC + volume · 1h | buy | ETH-USD | 2.94 | — | entry |
| 2026-12-23T00:20 | ROC + volume · 1h | buy | DOGE-USD | 4.35 | — | rebalance up |
| 2026-12-23T00:20 | ROC + volume · 1h | sell | SOL-USD | 7.30 | 0.08 | stop-loss |
| 2026-12-23T00:10 | Keltner breakout · 1h | sell | ETH-USD | 6.97 | -0.07 | stop-loss |
| 2026-12-23T00:10 | Bollinger breakout · 1h | sell | ETH-USD | 13.41 | -0.15 | stop-loss |
| 2026-12-23T00:10 | ROC + volume · 1h | buy | DOGE-USD | 7.38 | — | entry |
| 2026-12-23T00:10 | ROC + volume · 1h | sell | BTC-USD | 7.36 | 0.07 | stop-loss |
| 2026-12-22T23:40 | Agent (rotation) | sell | SOL-USD | 8.01 | 0.04 | selected signal exited |
| 2026-12-22T23:40 | Agent (rotation) | sell | BTC-USD | 8.08 | 0.12 | selected signal exited |
| 2026-12-22T23:40 | Squeeze breakout · 1h | sell | SOL-USD | 21.33 | 0.10 | stop-loss |
| 2026-12-22T23:40 | Squeeze breakout · 1h | sell | BTC-USD | 21.53 | 0.31 | stop-loss |
| 2026-12-22T23:40 | Keltner breakout · 1h | buy | ETH-USD | 7.04 | — | entry |
| 2026-12-22T23:40 | Keltner breakout · 1h | sell | BTC-USD | 7.04 | 0.10 | stop-loss |
| 2026-12-22T23:40 | Bollinger breakout · 1h | buy | ETH-USD | 9.43 | — | rebalance up |
| 2026-12-22T23:40 | Bollinger breakout · 1h | sell | BTC-USD | 9.60 | 0.05 | stop-loss |
| 2026-12-22T23:30 | Agent (rotation) | sell | DOGE-USD | 8.32 | 0.38 | selected signal exited |
| 2026-12-22T23:30 | Squeeze breakout · 1h | sell | DOGE-USD | 22.04 | 1.01 | stop-loss |
| 2026-12-22T23:30 | Bollinger breakout · 1h | buy | ETH-USD | 4.13 | — | entry |
| 2026-12-22T23:30 | Bollinger breakout · 1h | buy | BTC-USD | 3.45 | — | rebalance up |
| 2026-12-22T23:30 | Bollinger breakout · 1h | sell | DOGE-USD | 7.58 | 0.35 | stop-loss |
| 2026-12-22T23:15 | Volume breakout · 1h | buy | ETH-USD | 10.50 | — | entry |
| 2026-12-22T23:15 | Volume breakout · 1h | sell | SOL-USD | 4.22 | 0.06 | rebalance down |
| 2026-12-22T23:15 | Volume breakout · 1h | sell | DOGE-USD | 4.24 | 0.07 | rebalance down |
| 2026-12-22T23:15 | Volume breakout · 1h | sell | BTC-USD | 4.37 | 0.11 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
