# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T07:55:05.000107+00:00 · 109824 ticks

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

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 7095 decisions in 1419 calls, $0.0994 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T07:55 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-23T07:55 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-23T07:55 | 4 / 1 / 0 | SOL-USD 59% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.16 | +16.17% | 12 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| CCI reversion | AMZN | 2.38 | +1.99% | 9 |
| MFI reversion | BITX | 2.31 | +11.90% | 7 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.15 | 20.15 | 0 | — | 7.12 | 2.22 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.85 | 4.85 | 39 | 53.8 | 0.65 | 0.29 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.69 | -0.44 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.27 | 3.51 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.54 | 2.54 | 90 | 45.6 | 16.42 | 2.25 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.76 | 0.76 | 0 | — | 0.77 | 0.30 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.31 | -1.69 | 0 | — | -4.49 | -0.97 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.70 | -3.30 | 237 | 35.0 | -3.20 | -2.09 | -6.78 | 39 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.89 | -0.39 | -9.40 | 248 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.38 | -5.62 | 0 | — | -6.04 | -1.08 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.67 | -8.33 | 61 | 26.2 | -12.70 | -1.62 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.20 | -1.38 | -13.36 | 63 |
| 20 | Opening range 30m | breakout | 83.75 | -16.25 | 669 | 36.0 | -9.06 | -2.43 | -10.11 | 495 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.30 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.32 | -18.68 | 172 | 41.9 | 1.40 | 0.53 | -7.24 | 81 |
| 23 | Daily: Bullish score | daily | 80.40 | -19.60 | 28 | 21.4 | -12.80 | -2.82 | -15.36 | 19 |
| 24 | Trend pullback · 1h | trend | 80.26 | -19.74 | 151 | 20.5 | -13.98 | -5.41 | -14.35 | 37 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.42 | -21.58 | 3 | 0.0 | -8.91 | -0.62 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 368 | 40.2 | -16.44 | -3.43 | -21.10 | 195 |
| 27 | Parabolic SAR · 1h | trend | 74.71 | -25.29 | 302 | 29.1 | -29.51 | -5.00 | -34.93 | 193 |
| 28 | Opening range 15m | breakout | 74.16 | -25.84 | 863 | 34.1 | -17.24 | -4.22 | -17.78 | 644 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -22.31 | -3.97 | -22.82 | 123 |
| 30 | Volume breakout · 1h | breakout | 71.73 | -28.27 | 277 | 35.0 | -15.33 | -6.19 | -16.01 | 64 |
| 31 | Keltner breakout · 1h | breakout | 71.00 | -29.00 | 212 | 28.8 | -24.66 | -4.96 | -30.41 | 152 |
| 32 | ADX DI cross · 1h | trend | 69.67 | -30.33 | 371 | 21.6 | -31.96 | -5.00 | -36.54 | 295 |
| 33 | Connors RSI(2) · 1h | reversion | 69.54 | -30.46 | 325 | 39.7 | -14.53 | -6.95 | -15.61 | 94 |
| 34 | Ichimoku · 1h | trend | 68.50 | -31.50 | 150 | 16.0 | -22.49 | -5.41 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.65 | -32.35 | 295 | 28.8 | -27.13 | -5.15 | -34.64 | 201 |
| 36 | Donchian 55/20 · 1h | breakout | 67.03 | -32.97 | 133 | 13.5 | -28.02 | -6.85 | -28.26 | 91 |
| 37 | Daily: Momentum burst | daily | 66.62 | -33.38 | 41 | 14.6 | -33.96 | -4.26 | -37.58 | 36 |
| 38 | Supertrend · 1h | trend | 66.09 | -33.91 | 294 | 24.8 | -29.60 | -4.65 | -34.02 | 199 |
| 39 | MACD zero-line · 1h | trend | 65.29 | -34.71 | 275 | 26.9 | -25.95 | -5.11 | -30.31 | 176 |
| 40 | RSI momentum · 1h | momentum | 64.62 | -35.38 | 268 | 19.0 | -30.63 | -5.72 | -35.75 | 184 |
| 41 | Donchian 20/10 · 1h | breakout | 64.12 | -35.88 | 257 | 23.0 | -29.80 | -5.23 | -35.29 | 185 |
| 42 | Stochastic reversion · 1h | reversion | 61.79 | -38.21 | 618 | 38.5 | -36.78 | -3.65 | -41.95 | 432 |
| 43 | Max aggression: 1-day momentum | meta | 61.55 | -38.45 | 47 | 29.8 | -26.88 | -0.70 | -55.29 | 34 |
| 44 | EMA 20/50 cross · 1h | trend | 60.98 | -39.02 | 184 | 10.9 | -26.66 | -5.71 | -29.58 | 114 |
| 45 | Hold BTC | benchmark | 60.88 | -39.12 | 7 | 14.3 | -42.32 | -4.38 | -49.92 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 60.23 | -39.77 | 786 | 26.1 | -34.89 | -5.06 | -39.22 | 599 |
| 47 | ROC + volume · 1h | momentum | 58.34 | -41.66 | 637 | 29.4 | -34.36 | -5.34 | -40.07 | 320 |
| 48 | Triple EMA stack · 1h | trend | 57.37 | -42.63 | 247 | 15.4 | -30.53 | -6.18 | -33.33 | 155 |
| 49 | EMA 9/21 cross · 1h | trend | 56.33 | -43.67 | 404 | 14.9 | -32.37 | -5.44 | -37.29 | 278 |
| 50 | Max aggression: 5-day momentum | meta | 55.95 | -44.05 | 38 | 34.2 | -58.61 | -2.30 | -67.77 | 24 |
| 51 | OBV trend · 1h | momentum | 55.42 | -44.58 | 473 | 20.1 | -40.82 | -8.67 | -41.71 | 212 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.51 | -8.51 | -61.33 | 642 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.72 | -8.82 | -58.23 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -33.78 | -98.95 | 5394 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.36 | -25.80 | -83.78 | 1354 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.15 | -35.19 | -92.46 | 2244 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.15 | -23.77 | -89.51 | 1810 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.62 | -27.12 | -88.94 | 2140 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.47 | -22.11 | -82.48 | 1748 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.43 | -37.05 | -97.48 | 3283 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.50 | -37.34 | -95.67 | 3206 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.62 | -30.51 | -91.79 | 2175 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.01 | -25.81 | -77.59 | 1471 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -50.44 | -99.71 | 6100 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.25 | -6.29 | -52.76 | 486 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.75 | -26.30 | -91.12 | 2372 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.42 | -33.35 | -93.42 | 2984 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -50.74 | -99.76 | 5778 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.91 | -32.37 | -92.30 | 2118 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.32 | -22.58 | -53.33 | 660 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.01 | -23.81 | -84.85 | 1876 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.64 | -9.42 | -59.45 | 1142 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.04 | -41.39 | -96.18 | 3045 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.39 | -3.55 | -38.06 | 235 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.50 | -5.72 | -49.28 | 482 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -50.68 | -99.16 | 4957 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.03 | -18.57 | -68.85 | 1215 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.40 | -33.28 | -93.69 | 2618 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.48 | -4.38 | -42.35 | 422 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.01 | -4.09 | -45.50 | 266 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.63 | -25.93 | -82.77 | 1559 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -55.30 | -99.73 | 6219 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.38 | -27.29 | -92.43 | 2440 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.23 | -22.14 | -86.30 | 1927 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.51 | -27.57 | -91.54 | 2092 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -44.86 | -98.36 | 3939 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.56 | -39.92 | -90.85 | 2241 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.31 | -23.19 | -66.93 | 813 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.08 | -15.85 | -65.61 | 1079 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.61 | -16.45 | -86.72 | 1821 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -44.52 | -98.23 | 4278 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -91.26 | -99.90 | 7813 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.26 | -4.17 | -42.06 | 187 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.42 | -4.87 | -45.70 | 270 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-23T07:00 | Connors RSI(2) · 1h | sell | XRP-USD | 17.33 | 0.01 | exit signal |
| 2026-12-23T07:00 | Supertrend · 1h | sell | DOGE-USD | 3.22 | -0.08 | exit signal |
| 2026-12-23T06:00 | MACD zero-line · 1h | sell | DOGE-USD | 16.25 | -0.35 | exit signal |
| 2026-12-23T05:00 | Triple EMA stack · 1h | buy | XRP-USD | 3.98 | — | entry signal |
| 2026-12-23T04:00 | Connors RSI(2) · 1h | buy | XRP-USD | 17.33 | — | entry signal |
| 2026-12-23T04:00 | Connors RSI(2) · 1h | buy | SOL-USD | 17.33 | — | entry signal |
| 2026-12-23T04:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 17.33 | — | entry signal |
| 2026-12-23T04:00 | Volume breakout · 1h | sell | XRP-USD | 17.87 | -0.19 | exit signal |
| 2026-12-23T04:00 | Volume breakout · 1h | sell | BTC-USD | 14.37 | -0.05 | exit signal |
| 2026-12-23T04:00 | Trend pullback · 1h | sell | SOL-USD | 19.85 | -0.29 | exit signal |
| 2026-12-23T04:00 | Supertrend · 1h | sell | SOL-USD | 3.21 | -0.10 | exit signal |
| 2026-12-23T03:15 | Volume breakout · 1h | buy | XRP-USD | 3.60 | — | rebalance up |
| 2026-12-23T03:00 | Volume breakout · 1h | sell | DOGE-USD | 14.36 | -0.18 | exit signal |
| 2026-12-23T03:00 | Trend pullback · 1h | buy | SOL-USD | 20.14 | — | entry signal |
| 2026-12-23T03:00 | Trend pullback · 1h | buy | ETH-USD | 20.14 | — | entry signal |
| 2026-12-23T02:10 | Volume breakout · 1h | buy | XRP-USD | 3.73 | — | rebalance up |
| 2026-12-23T02:10 | Volume breakout · 1h | buy | DOGE-USD | 4.24 | — | rebalance up |
| 2026-12-23T02:10 | Volume breakout · 1h | buy | BTC-USD | 4.20 | — | rebalance up |
| 2026-12-23T02:10 | Volume breakout · 1h | sell | ETH-USD | 10.11 | -0.39 | stop-loss |
| 2026-12-23T02:10 | Donchian 55/20 · 1h | sell | BTC-USD | 5.93 | -0.18 | stop-loss |
| 2026-12-23T02:10 | OBV trend · 1h | buy | ETH-USD | 2.86 | — | entry |
| 2026-12-23T02:10 | OBV trend · 1h | sell | BTC-USD | 2.86 | -0.09 | stop-loss |
| 2026-12-23T02:10 | MACD zero-line · 1h | sell | ETH-USD | 13.09 | -0.42 | stop-loss |
| 2026-12-23T02:10 | Triple EMA stack · 1h | sell | BTC-USD | 3.98 | -0.12 | stop-loss |
| 2026-12-23T02:10 | EMA 20/50 cross · 1h | sell | BTC-USD | 4.57 | -0.14 | stop-loss |
| 2026-12-23T02:05 | RSI momentum · 1h | sell | SOL-USD | 3.30 | -0.10 | stop-loss |
| 2026-12-23T02:05 | MACD zero-line · 1h | sell | SOL-USD | 16.24 | -0.44 | stop-loss |
| 2026-12-23T02:05 | EMA 9/21 cross · 1h | sell | SOL-USD | 2.73 | -0.08 | stop-loss |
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

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
