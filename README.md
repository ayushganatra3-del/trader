# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-28T14:45:05.000172+00:00 · 117363 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.57 (-23.43%)

Closed trades 373, win rate 40.5%, fees £9.18, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSTR | 15.31 | -0.01 |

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

Today: 13230 decisions in 2646 calls, $0.1851 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-28T14:45 | 2 / 3 / 0 | cash |  |
| Breezy | 2026-12-28T14:45 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-28T14:45 | 3 / 2 / 0 | ETH-USD 59% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.09 | 21.09 | 0 | — | 7.93 | 2.60 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.05 | 2.37 | -4.61 | 20 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.64 | 6.64 | 40 | 55.0 | 0.01 | 0.20 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.68 | 3.68 | 91 | 45.1 | 18.84 | 2.78 | -12.34 | 72 |
| 5 | Gap and go | momentum | 103.24 | 3.24 | 316 | 36.4 | 11.30 | 3.19 | -3.77 | 198 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.78 | -0.30 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.26 | 2.26 | 0 | — | 0.74 | 0.29 | -11.91 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.07 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.09 | -0.91 | 0 | — | -4.64 | -0.95 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.42 | -3.58 | 252 | 35.3 | -6.17 | -5.89 | -6.50 | 33 |
| 13 | Agent (rotation) | meta | 95.87 | -4.13 | 409 | 36.7 | 1.49 | 0.50 | -8.90 | 232 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.55 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.97 | -5.03 | 0 | — | -7.17 | -1.28 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.16 | -5.84 | 63 | 27.0 | -8.75 | -1.02 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -6.85 | -6.24 | -6.94 | 15 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.51 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.17 | -14.83 | 117 | 26.5 | -5.12 | -1.30 | -11.85 | 60 |
| 20 | Opening range 30m | breakout | 83.24 | -16.76 | 694 | 35.9 | -9.40 | -2.64 | -10.29 | 463 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.87 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.21 | -18.79 | 176 | 42.0 | -1.18 | -0.28 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 79.18 | -20.82 | 28 | 21.4 | -12.94 | -3.26 | -15.17 | 16 |
| 24 | Trend pullback · 1h | trend | 79.11 | -20.89 | 159 | 22.0 | -14.17 | -4.87 | -14.40 | 54 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.12 | -21.88 | 3 | 0.0 | -10.49 | -0.98 | -27.46 | 1 |
| 26 | Agent | meta | 76.57 | -23.43 | 373 | 40.5 | -17.04 | -3.53 | -20.24 | 199 |
| 27 | Parabolic SAR · 1h | trend | 74.37 | -25.63 | 327 | 28.7 | -19.88 | -3.21 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.69 | -27.31 | 251 | 40.6 | -22.14 | -3.86 | -22.82 | 128 |
| 29 | Opening range 15m | breakout | 71.78 | -28.22 | 898 | 33.7 | -19.03 | -5.08 | -19.03 | 613 |
| 30 | Keltner breakout · 1h | breakout | 70.02 | -29.98 | 228 | 28.5 | -25.31 | -5.45 | -27.50 | 160 |
| 31 | ADX DI cross · 1h | trend | 69.70 | -30.30 | 373 | 21.7 | -30.21 | -4.39 | -35.23 | 297 |
| 32 | Volume breakout · 1h | breakout | 69.64 | -30.36 | 287 | 34.1 | -19.09 | -6.60 | -20.80 | 65 |
| 33 | Ichimoku · 1h | trend | 68.50 | -31.50 | 159 | 15.7 | -15.60 | -3.79 | -19.26 | 87 |
| 34 | Bollinger breakout · 1h | breakout | 68.26 | -31.74 | 317 | 28.7 | -22.46 | -4.19 | -29.97 | 199 |
| 35 | Daily: Momentum burst | daily | 68.15 | -31.85 | 52 | 30.8 | -30.44 | -3.67 | -37.58 | 34 |
| 36 | Donchian 55/20 · 1h | breakout | 66.38 | -33.62 | 139 | 12.9 | -24.77 | -5.78 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.26 | -34.74 | 308 | 24.7 | -30.82 | -4.80 | -34.27 | 205 |
| 38 | Connors RSI(2) · 1h | reversion | 64.97 | -35.03 | 359 | 38.2 | -18.02 | -8.17 | -18.26 | 116 |
| 39 | RSI momentum · 1h | momentum | 64.89 | -35.11 | 274 | 19.3 | -27.30 | -4.96 | -31.68 | 169 |
| 40 | Max aggression: 1-day momentum | meta | 64.78 | -35.22 | 50 | 30.0 | -27.54 | -0.77 | -55.29 | 35 |
| 41 | MACD zero-line · 1h | trend | 64.04 | -35.96 | 281 | 26.7 | -24.52 | -4.77 | -27.51 | 172 |
| 42 | Donchian 20/10 · 1h | breakout | 63.62 | -36.38 | 273 | 23.1 | -24.55 | -4.47 | -29.36 | 181 |
| 43 | Hold BTC | benchmark | 62.39 | -37.61 | 7 | 14.3 | -39.96 | -3.94 | -49.74 | 1 |
| 44 | Stochastic reversion · 1h | reversion | 61.33 | -38.66 | 647 | 39.4 | -33.59 | -3.15 | -39.59 | 440 |
| 45 | Max aggression: 5-day momentum | meta | 61.08 | -38.92 | 38 | 34.2 | -40.70 | -1.17 | -60.88 | 22 |
| 46 | EMA 20/50 cross · 1h | trend | 60.58 | -39.42 | 188 | 11.2 | -23.50 | -5.05 | -25.01 | 110 |
| 47 | ROC + volume · 1h | momentum | 59.75 | -40.25 | 673 | 29.7 | -31.56 | -4.77 | -38.20 | 315 |
| 48 | Heikin-Ashi · 1h | trend | 59.68 | -40.32 | 809 | 26.1 | -37.64 | -5.60 | -39.26 | 611 |
| 49 | Triple EMA stack · 1h | trend | 57.10 | -42.90 | 262 | 15.3 | -25.69 | -5.11 | -28.04 | 152 |
| 50 | EMA 9/21 cross · 1h | trend | 56.50 | -43.50 | 416 | 15.6 | -26.60 | -4.34 | -31.84 | 262 |
| 51 | OBV trend · 1h | momentum | 54.85 | -45.15 | 497 | 20.9 | -35.03 | -7.69 | -35.51 | 222 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.40 | -7.97 | -59.31 | 622 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.62 | -7.86 | -55.91 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.61 | -30.49 | -98.61 | 5310 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.52 | -24.75 | -83.55 | 1328 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.26 | -35.63 | -92.26 | 2241 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -87.99 | -21.87 | -88.09 | 1745 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.96 | -25.68 | -87.96 | 2135 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.36 | -21.28 | -81.37 | 1715 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.17 | -34.70 | -97.18 | 3179 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.32 | -35.36 | -95.32 | 3218 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.03 | -29.29 | -91.03 | 2228 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.45 | -26.55 | -78.45 | 1474 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -42.46 | -99.66 | 5967 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -43.50 | -5.72 | -49.97 | 473 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.07 | -25.57 | -90.07 | 2337 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.13 | -32.41 | -93.14 | 2903 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -45.77 | -99.68 | 5637 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.03 | -30.46 | -91.06 | 2055 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.26 | -22.99 | -54.29 | 651 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.96 | -23.39 | -84.10 | 1901 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.92 | -9.24 | -57.23 | 1114 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.53 | -39.14 | -95.53 | 3007 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -42.20 | -4.32 | -45.70 | 195 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.49 | -5.46 | -48.28 | 476 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -42.54 | -99.00 | 4801 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.39 | -18.29 | -67.39 | 1230 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.76 | -32.16 | -92.77 | 2606 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -35.20 | -3.59 | -41.82 | 246 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.58 | -3.84 | -40.98 | 416 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.79 | -25.65 | -80.90 | 1557 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -43.06 | -99.64 | 6048 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.33 | -26.64 | -92.34 | 2356 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.70 | -22.45 | -86.71 | 1896 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.59 | -26.87 | -91.60 | 2046 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -38.28 | -98.11 | 3825 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.15 | -36.95 | -90.18 | 2212 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.29 | -21.57 | -64.29 | 827 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.73 | -15.26 | -61.73 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.61 | -15.58 | -85.64 | 1740 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.09 | -38.91 | -98.10 | 4179 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -75.49 | -99.89 | 7690 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.02 | -4.47 | -42.06 | 181 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.93 | -4.75 | -43.89 | 244 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-28T14:45 | Day trade: Open breakout · TQQQ/SQQQ | buy | SQQQ | 106.70 | — | entry |
| 2026-12-28T14:45 | Agent (aggressive) | buy | MSTR | 40.61 | — | following Williams %R, OBV trend |
| 2026-12-28T14:45 | Agent | buy | MSTR | 15.32 | — | following Williams %R, OBV trend |
| 2026-12-28T14:45 | Donchian 20/10 · 1h | sell | UPRO | 4.23 | -0.03 | stop-loss |
| 2026-12-28T14:45 | ROC + volume · 1h | buy | TNA | 3.42 | — | rebalance up |
| 2026-12-28T14:45 | ROC + volume · 1h | buy | SPY | 3.43 | — | rebalance up |
| 2026-12-28T14:45 | ROC + volume · 1h | buy | MSTR | 3.29 | — | rebalance up |
| 2026-12-28T14:45 | ROC + volume · 1h | buy | LABU | 3.41 | — | rebalance up |
| 2026-12-28T14:45 | ROC + volume · 1h | buy | AMZN | 3.44 | — | rebalance up |
| 2026-12-28T14:45 | ROC + volume · 1h | sell | UPRO | 8.50 | -0.06 | stop-loss |
| 2026-12-28T14:45 | ROC + volume · 1h | sell | PLTR | 8.50 | -0.07 | stop-loss |
| 2026-12-28T14:45 | Ichimoku · 1h | buy | TNA | 5.64 | — | rebalance up |
| 2026-12-28T14:45 | Ichimoku · 1h | buy | META | 5.68 | — | rebalance up |
| 2026-12-28T14:45 | Ichimoku · 1h | buy | IWM | 5.60 | — | rebalance up |
| 2026-12-28T14:45 | Ichimoku · 1h | buy | GOOGL | 5.68 | — | rebalance up |
| 2026-12-28T14:45 | Ichimoku · 1h | buy | ETHU | 5.89 | — | rebalance up |
| 2026-12-28T14:45 | Ichimoku · 1h | buy | AMZN | 5.59 | — | rebalance up |
| 2026-12-28T14:45 | Ichimoku · 1h | sell | TSLA | 7.52 | -0.13 | stop-loss |
| 2026-12-28T14:45 | Ichimoku · 1h | sell | PLTR | 5.72 | -0.12 | stop-loss |
| 2026-12-28T14:45 | Parabolic SAR · 1h | sell | TSLA | 4.58 | -0.18 | stop-loss |
| 2026-12-28T14:45 | Parabolic SAR · 1h | sell | GOOGL | 4.95 | -0.04 | stop-loss |
| 2026-12-28T14:40 | Agent (rotation) | buy | SQQQ | 7.99 | — | entry |
| 2026-12-28T14:40 | Agent (rotation) | sell | MSTR | 6.25 | -0.22 | selected signal exited |
| 2026-12-28T14:40 | Volume breakout · 1h | sell | COIN | 17.30 | -0.37 | stop-loss |
| 2026-12-28T14:40 | Squeeze breakout · 1h | sell | MSTR | 20.86 | -0.89 | stop-loss |
| 2026-12-28T14:40 | Keltner breakout · 1h | sell | MSTR | 11.55 | -0.27 | stop-loss |
| 2026-12-28T14:40 | Bollinger breakout · 1h | buy | TNA | 5.10 | — | rebalance up |
| 2026-12-28T14:40 | Bollinger breakout · 1h | buy | MSFT | 5.12 | — | rebalance up |
| 2026-12-28T14:40 | Bollinger breakout · 1h | buy | IWM | 5.11 | — | rebalance up |
| 2026-12-28T14:40 | Bollinger breakout · 1h | buy | AMZN | 5.11 | — | rebalance up |
| 2026-12-28T14:40 | Bollinger breakout · 1h | buy | AAPL | 5.11 | — | rebalance up |
| 2026-12-28T14:40 | Bollinger breakout · 1h | sell | UPRO | 8.53 | -0.09 | stop-loss |
| 2026-12-28T14:40 | Bollinger breakout · 1h | sell | SPY | 8.57 | -0.03 | stop-loss |
| 2026-12-28T14:40 | Bollinger breakout · 1h | sell | MSTR | 8.45 | -0.21 | stop-loss |
| 2026-12-28T14:40 | Donchian 55/20 · 1h | buy | TNA | 4.10 | — | entry |
| 2026-12-28T14:40 | Donchian 55/20 · 1h | sell | COIN | 4.10 | -0.17 | stop-loss |
| 2026-12-28T14:40 | Donchian 20/10 · 1h | sell | QQQ | 3.09 | -0.03 | stop-loss |
| 2026-12-28T14:40 | ROC + volume · 1h | buy | UPRO | 3.56 | — | rebalance up |
| 2026-12-28T14:40 | ROC + volume · 1h | buy | TNA | 5.99 | — | rebalance up |
| 2026-12-28T14:40 | ROC + volume · 1h | buy | SPY | 5.98 | — | rebalance up |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
