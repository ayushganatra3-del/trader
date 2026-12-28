# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-28T16:15:05.000154+00:00 · 117451 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.20 (-23.80%)

Closed trades 375, win rate 40.5%, fees £9.21, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSTR | 15.02 | -0.30 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, PRLD 12%, DMRA 12%, CMCT 12%, TEAM 12%, CRH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-24)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 20.14 · VIX 14.82 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.3, PLTR 6.0, SPY 5.8, QQQ 5.6, META 5.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 21141 decisions in 2910 calls, $0.2769 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-28T16:15 | 4 / 10 / 16 | NVDA 15% |  |
| Breezy | 2026-12-28T16:15 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-28T16:15 | 2 / 24 / 4 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | MSTR | 2.36 | +2.43% | 9 |
| CCI reversion | AMZN | 2.30 | +0.60% | 5 |
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| OBV trend | MSTR | 2.23 | +5.17% | 8 |
| MFI reversion | TECL | 2.05 | +4.14% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.34 | 21.34 | 0 | — | 8.30 | 2.72 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.05 | 2.37 | -4.61 | 20 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -1.84 | -0.06 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.81 | 3.81 | 91 | 45.1 | 18.98 | 2.80 | -12.34 | 72 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.73 | -0.29 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 10.99 | 3.10 | -3.77 | 198 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.80 | 1.80 | 0 | — | 2.52 | 0.63 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.07 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.25 | -0.75 | 0 | — | -4.37 | -0.89 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.90 | -4.10 | 255 | 34.9 | -6.66 | -6.30 | -6.81 | 37 |
| 13 | Agent (rotation) | meta | 95.79 | -4.21 | 410 | 36.6 | 1.40 | 0.48 | -8.90 | 232 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.55 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.18 | -4.82 | 0 | — | -6.75 | -1.20 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 64 | 26.6 | -10.44 | -1.28 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -6.85 | -6.24 | -6.94 | 15 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.51 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.17 | -14.83 | 117 | 26.5 | -5.12 | -1.30 | -11.85 | 60 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.87 | -26.65 | 3 |
| 21 | Opening range 30m | breakout | 82.64 | -17.36 | 700 | 35.6 | -10.07 | -2.79 | -10.88 | 476 |
| 22 | Agent (aggressive) | meta | 80.59 | -19.41 | 177 | 42.4 | -2.14 | -0.58 | -7.24 | 89 |
| 23 | Trend pullback · 1h | trend | 79.53 | -20.46 | 160 | 21.9 | -13.94 | -4.77 | -14.63 | 54 |
| 24 | Daily: Bullish score | daily | 79.52 | -20.48 | 28 | 21.4 | -13.15 | -3.36 | -15.12 | 16 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.03 | -21.97 | 3 | 0.0 | -10.99 | -1.04 | -27.46 | 1 |
| 26 | Agent | meta | 76.20 | -23.80 | 375 | 40.5 | -17.39 | -3.60 | -20.19 | 205 |
| 27 | Parabolic SAR · 1h | trend | 74.51 | -25.49 | 332 | 29.2 | -19.55 | -3.16 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.54 | -27.46 | 251 | 40.6 | -22.30 | -3.89 | -22.82 | 128 |
| 29 | Opening range 15m | breakout | 71.31 | -28.70 | 905 | 33.5 | -19.61 | -5.16 | -19.62 | 627 |
| 30 | Keltner breakout · 1h | breakout | 69.98 | -30.02 | 228 | 28.5 | -25.20 | -5.41 | -27.36 | 162 |
| 31 | ADX DI cross · 1h | trend | 69.74 | -30.26 | 376 | 22.3 | -30.29 | -4.62 | -35.29 | 295 |
| 32 | Volume breakout · 1h | breakout | 69.14 | -30.86 | 287 | 34.1 | -19.65 | -6.56 | -20.93 | 65 |
| 33 | Ichimoku · 1h | trend | 68.44 | -31.56 | 161 | 16.8 | -15.66 | -3.81 | -19.26 | 89 |
| 34 | Bollinger breakout · 1h | breakout | 68.23 | -31.77 | 317 | 28.7 | -22.31 | -4.18 | -29.44 | 198 |
| 35 | Daily: Momentum burst | daily | 67.77 | -32.23 | 52 | 30.8 | -31.41 | -3.82 | -37.58 | 34 |
| 36 | Donchian 55/20 · 1h | breakout | 66.51 | -33.49 | 140 | 12.9 | -24.72 | -5.78 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.29 | -34.71 | 309 | 24.9 | -30.80 | -4.80 | -34.27 | 205 |
| 38 | RSI momentum · 1h | momentum | 64.99 | -35.01 | 275 | 19.6 | -25.20 | -4.52 | -30.29 | 166 |
| 39 | Connors RSI(2) · 1h | reversion | 64.56 | -35.44 | 359 | 38.2 | -18.30 | -7.92 | -18.41 | 120 |
| 40 | Max aggression: 1-day momentum | meta | 64.27 | -35.73 | 50 | 30.0 | -28.10 | -0.80 | -55.29 | 35 |
| 41 | MACD zero-line · 1h | trend | 64.04 | -35.96 | 281 | 26.7 | -24.29 | -4.73 | -27.28 | 171 |
| 42 | Donchian 20/10 · 1h | breakout | 63.58 | -36.42 | 274 | 23.0 | -24.91 | -4.55 | -29.52 | 181 |
| 43 | Hold BTC | benchmark | 62.27 | -37.73 | 7 | 14.3 | -40.03 | -3.95 | -49.74 | 1 |
| 44 | Stochastic reversion · 1h | reversion | 61.03 | -38.97 | 647 | 39.4 | -34.88 | -3.23 | -40.49 | 441 |
| 45 | Max aggression: 5-day momentum | meta | 60.88 | -39.12 | 38 | 34.2 | -40.89 | -1.18 | -60.88 | 22 |
| 46 | EMA 20/50 cross · 1h | trend | 60.71 | -39.29 | 188 | 11.2 | -22.96 | -4.95 | -25.00 | 108 |
| 47 | Heikin-Ashi · 1h | trend | 59.96 | -40.05 | 819 | 26.7 | -36.99 | -5.49 | -39.00 | 609 |
| 48 | ROC + volume · 1h | momentum | 59.57 | -40.43 | 674 | 29.7 | -32.15 | -4.88 | -38.58 | 326 |
| 49 | Triple EMA stack · 1h | trend | 57.29 | -42.71 | 262 | 15.3 | -29.19 | -6.43 | -31.50 | 156 |
| 50 | EMA 9/21 cross · 1h | trend | 56.57 | -43.43 | 416 | 15.6 | -26.44 | -4.32 | -31.80 | 262 |
| 51 | OBV trend · 1h | momentum | 54.96 | -45.04 | 500 | 21.2 | -35.07 | -7.72 | -35.88 | 220 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.67 | -8.02 | -59.24 | 629 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.45 | -7.84 | -55.74 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.65 | -30.84 | -98.65 | 5345 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.78 | -25.11 | -83.78 | 1336 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.31 | -35.76 | -92.32 | 2237 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.19 | -22.17 | -88.20 | 1750 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.84 | -25.40 | -87.84 | 2117 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.40 | -21.26 | -81.40 | 1715 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.20 | -34.89 | -97.20 | 3185 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.35 | -35.30 | -95.35 | 3198 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.01 | -29.01 | -91.03 | 2227 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.52 | -26.62 | -78.52 | 1467 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -41.97 | -99.65 | 5982 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -42.89 | -5.60 | -49.28 | 472 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.06 | -25.57 | -90.06 | 2335 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.13 | -32.43 | -93.13 | 2911 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -46.31 | -99.69 | 5649 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.14 | -30.84 | -91.14 | 2062 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.30 | -23.02 | -54.33 | 652 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.01 | -23.50 | -84.08 | 1899 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.97 | -9.26 | -57.12 | 1113 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.53 | -39.11 | -95.53 | 2998 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -42.12 | -4.27 | -44.47 | 184 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.53 | -5.47 | -48.15 | 476 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -42.86 | -99.01 | 4822 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.53 | -18.33 | -67.53 | 1230 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.79 | -32.29 | -92.79 | 2606 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -35.35 | -3.61 | -41.82 | 246 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.79 | -3.86 | -40.91 | 416 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.73 | -25.62 | -80.81 | 1554 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -43.28 | -99.64 | 6057 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.38 | -26.71 | -92.38 | 2370 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.79 | -22.50 | -86.80 | 1915 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.65 | -26.94 | -91.65 | 2061 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.11 | -38.33 | -98.11 | 3849 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.21 | -37.02 | -90.21 | 2202 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.20 | -21.52 | -64.20 | 826 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.66 | -15.26 | -61.66 | 1067 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.62 | -15.56 | -85.67 | 1747 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.10 | -39.09 | -98.10 | 4190 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -74.69 | -99.89 | 7682 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.96 | -4.48 | -41.91 | 182 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.28 | -5.01 | -44.79 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-28T16:10 | Opening range 30m | buy | SOXL | 6.42 | — | rebalance up |
| 2026-12-28T16:10 | Opening range 30m | buy | PLTR | 6.23 | — | rebalance up |
| 2026-12-28T16:10 | Opening range 30m | buy | NVDA | 6.20 | — | rebalance up |
| 2026-12-28T16:10 | Opening range 30m | buy | ETHU | 6.28 | — | rebalance up |
| 2026-12-28T16:10 | Opening range 30m | buy | BITX | 6.21 | — | rebalance up |
| 2026-12-28T16:10 | Opening range 30m | buy | AMZN | 6.23 | — | rebalance up |
| 2026-12-28T16:10 | Opening range 30m | sell | TQQQ | 7.49 | -0.10 | stop-loss |
| 2026-12-28T16:10 | Opening range 30m | sell | QQQ | 7.55 | -0.04 | stop-loss |
| 2026-12-28T16:10 | Opening range 15m | buy | SOXL | 6.07 | — | rebalance up |
| 2026-12-28T16:10 | Opening range 15m | buy | PLTR | 5.92 | — | rebalance up |
| 2026-12-28T16:10 | Opening range 15m | buy | NVDA | 4.50 | — | rebalance up |
| 2026-12-28T16:10 | Opening range 15m | buy | ETHU | 5.96 | — | rebalance up |
| 2026-12-28T16:10 | Opening range 15m | buy | BITX | 5.91 | — | rebalance up |
| 2026-12-28T16:10 | Opening range 15m | buy | AMZN | 5.92 | — | rebalance up |
| 2026-12-28T16:10 | Opening range 15m | sell | TQQQ | 5.92 | -0.08 | stop-loss |
| 2026-12-28T16:10 | Opening range 15m | sell | QQQ | 5.97 | -0.03 | stop-loss |
| 2026-12-28T16:05 | ROC + volume · 1h | sell | LABU | 3.65 | -0.08 | stop-loss |
| 2026-12-28T16:05 | Opening range 30m | sell | SPY | 7.57 | -0.03 | stop-loss |
| 2026-12-28T16:05 | Opening range 15m | sell | SPY | 5.98 | -0.02 | stop-loss |
| 2026-12-28T16:05 | Opening range 15m | sell | META | 5.97 | -0.05 | stop-loss |
| 2026-12-28T16:00 | ADX DI cross · 1h | buy | BTC-USD | 6.80 | — | entry signal |
| 2026-12-28T16:00 | Opening range 30m | sell | UPRO | 6.63 | -0.05 | stop-loss |
| 2026-12-28T16:00 | Opening range 30m | sell | TECL | 8.31 | -0.09 | exit signal |
| 2026-12-28T16:00 | Opening range 15m | sell | UPRO | 4.56 | -0.04 | stop-loss |
| 2026-12-28T16:00 | Opening range 15m | sell | TECL | 5.88 | -0.07 | exit signal |
| 2026-12-28T15:55 | Agent | sell | TECL | 15.18 | -0.13 | selected signal exited |
| 2026-12-28T15:55 | Opening range 30m | buy | ETHU | 7.54 | — | entry |
| 2026-12-28T15:55 | Opening range 30m | sell | TNA | 7.54 | -0.05 | exit signal |
| 2026-12-28T15:55 | Opening range 15m | buy | ETHU | 5.96 | — | entry |
| 2026-12-28T15:55 | Opening range 15m | sell | TNA | 5.96 | -0.04 | exit signal |
| 2026-12-28T15:50 | Day trade: Stocks in Play ORB | sell | TNA | 23.76 | -0.11 | target is flat |
| 2026-12-28T15:50 | Day trade: Stocks in Play ORB | sell | IWM | 24.17 | -0.06 | target is flat |
| 2026-12-28T15:45 | Day trade: Stocks in Play ORB | sell | SPY | 24.15 | -0.07 | target is flat |
| 2026-12-28T15:30 | Connors RSI(2) · 1h | buy | TQQQ | 16.24 | — | entry signal |
| 2026-12-28T15:30 | Connors RSI(2) · 1h | buy | QQQ | 16.24 | — | entry signal |
| 2026-12-28T15:30 | Connors RSI(2) · 1h | buy | PLTR | 16.24 | — | entry signal |
| 2026-12-28T15:30 | Connors RSI(2) · 1h | buy | AMD | 16.24 | — | entry signal |
| 2026-12-28T15:30 | Donchian 55/20 · 1h | sell | TSLA | 5.05 | -0.17 | exit signal |
| 2026-12-28T15:30 | Donchian 20/10 · 1h | sell | TSLA | 3.02 | -0.10 | exit signal |
| 2026-12-28T15:30 | OBV trend · 1h | buy | TNA | 3.95 | — | entry |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
