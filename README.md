# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-28T16:45:05.000264+00:00 · 117481 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.13 (-23.87%)

Closed trades 376, win rate 40.4%, fees £9.22, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSTR | 15.21 | -0.02 |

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

Today: 23838 decisions in 3000 calls, $0.3085 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-28T16:45 | 5 / 16 / 9 | cash |  |
| Breezy | 2026-12-28T16:45 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-28T16:45 | 6 / 21 / 3 | ETHU 70% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.33 | 21.33 | 0 | — | 8.18 | 2.68 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.05 | 2.37 | -4.61 | 20 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -1.84 | -0.06 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.75 | 3.75 | 91 | 45.1 | 18.59 | 2.75 | -12.34 | 72 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.74 | -0.29 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 10.99 | 3.10 | -3.77 | 198 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.76 | 1.76 | 0 | — | 2.52 | 0.63 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.07 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.28 | -0.72 | 0 | — | -4.35 | -0.88 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.08 | -3.92 | 255 | 34.9 | -6.47 | -6.17 | -6.81 | 37 |
| 13 | Agent (rotation) | meta | 95.79 | -4.21 | 410 | 36.6 | 1.40 | 0.48 | -8.90 | 232 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.55 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.00 | -5.00 | 0 | — | -6.89 | -1.22 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 64 | 26.6 | -10.44 | -1.28 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -6.85 | -6.24 | -6.94 | 15 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.51 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.17 | -14.83 | 117 | 26.5 | -5.51 | -1.41 | -11.93 | 61 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.87 | -26.65 | 3 |
| 21 | Opening range 30m | breakout | 82.72 | -17.28 | 702 | 35.5 | -9.88 | -2.75 | -11.06 | 476 |
| 22 | Agent (aggressive) | meta | 80.39 | -19.61 | 178 | 42.1 | -3.51 | -0.96 | -7.40 | 95 |
| 23 | Daily: Bullish score | daily | 79.56 | -20.44 | 28 | 21.4 | -12.84 | -3.27 | -15.12 | 16 |
| 24 | Trend pullback · 1h | trend | 79.54 | -20.46 | 160 | 21.9 | -13.92 | -4.76 | -14.63 | 54 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.90 | -22.10 | 3 | 0.0 | -11.28 | -1.08 | -27.46 | 1 |
| 26 | Agent | meta | 76.13 | -23.87 | 376 | 40.4 | -17.26 | -3.57 | -20.00 | 205 |
| 27 | Parabolic SAR · 1h | trend | 74.58 | -25.42 | 332 | 29.2 | -19.44 | -3.14 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 251 | 40.6 | -22.30 | -3.89 | -22.82 | 128 |
| 29 | Opening range 15m | breakout | 71.38 | -28.62 | 907 | 33.4 | -19.44 | -5.14 | -19.78 | 627 |
| 30 | Keltner breakout · 1h | breakout | 69.99 | -30.01 | 230 | 28.3 | -25.26 | -5.44 | -27.46 | 162 |
| 31 | ADX DI cross · 1h | trend | 69.75 | -30.25 | 376 | 22.3 | -28.80 | -4.40 | -33.78 | 289 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.92 | -6.53 | -21.20 | 65 |
| 33 | Ichimoku · 1h | trend | 68.42 | -31.58 | 163 | 16.6 | -15.56 | -3.77 | -19.26 | 91 |
| 34 | Bollinger breakout · 1h | breakout | 68.20 | -31.80 | 319 | 28.5 | -22.31 | -4.18 | -29.44 | 198 |
| 35 | Daily: Momentum burst | daily | 67.73 | -32.27 | 52 | 30.8 | -31.28 | -3.80 | -37.58 | 34 |
| 36 | Donchian 55/20 · 1h | breakout | 66.54 | -33.46 | 141 | 12.8 | -24.67 | -5.77 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.32 | -34.68 | 310 | 24.8 | -30.72 | -4.79 | -34.27 | 205 |
| 38 | RSI momentum · 1h | momentum | 65.01 | -34.99 | 275 | 19.6 | -25.13 | -4.51 | -30.29 | 166 |
| 39 | Connors RSI(2) · 1h | reversion | 64.57 | -35.43 | 359 | 38.2 | -18.25 | -7.93 | -18.42 | 124 |
| 40 | MACD zero-line · 1h | trend | 64.04 | -35.96 | 281 | 26.7 | -24.52 | -4.80 | -27.51 | 172 |
| 41 | Max aggression: 1-day momentum | meta | 64.01 | -35.99 | 50 | 30.0 | -28.36 | -0.82 | -55.29 | 35 |
| 42 | Donchian 20/10 · 1h | breakout | 63.57 | -36.43 | 274 | 23.0 | -24.89 | -4.55 | -29.52 | 181 |
| 43 | Hold BTC | benchmark | 62.17 | -37.83 | 7 | 14.3 | -40.13 | -3.96 | -49.74 | 1 |
| 44 | Stochastic reversion · 1h | reversion | 60.94 | -39.06 | 647 | 39.4 | -35.01 | -3.24 | -40.54 | 441 |
| 45 | EMA 20/50 cross · 1h | trend | 60.73 | -39.27 | 189 | 11.1 | -23.00 | -4.96 | -25.08 | 109 |
| 46 | Max aggression: 5-day momentum | meta | 60.65 | -39.35 | 38 | 34.2 | -41.09 | -1.20 | -60.88 | 22 |
| 47 | Heikin-Ashi · 1h | trend | 59.90 | -40.10 | 821 | 26.8 | -37.33 | -5.55 | -39.28 | 606 |
| 48 | ROC + volume · 1h | momentum | 59.60 | -40.40 | 675 | 29.6 | -32.09 | -4.87 | -38.58 | 326 |
| 49 | Triple EMA stack · 1h | trend | 57.35 | -42.65 | 263 | 15.6 | -26.51 | -5.41 | -29.00 | 156 |
| 50 | EMA 9/21 cross · 1h | trend | 56.60 | -43.40 | 417 | 15.8 | -26.34 | -4.30 | -31.80 | 262 |
| 51 | OBV trend · 1h | momentum | 54.96 | -45.04 | 504 | 21.2 | -34.44 | -7.58 | -35.30 | 220 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.80 | -8.04 | -59.23 | 628 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.85 | -7.93 | -56.07 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.64 | -30.80 | -98.64 | 5348 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.80 | -25.12 | -83.80 | 1336 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.31 | -35.78 | -92.32 | 2234 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.15 | -22.10 | -88.20 | 1746 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.92 | -25.56 | -87.92 | 2116 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.32 | -21.27 | -81.33 | 1715 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.21 | -34.89 | -97.21 | 3181 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.35 | -35.14 | -95.35 | 3198 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.01 | -29.14 | -91.02 | 2231 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.51 | -26.62 | -78.52 | 1465 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -42.50 | -99.66 | 5999 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -41.98 | -5.55 | -48.38 | 466 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.09 | -25.61 | -90.09 | 2336 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.07 | -32.27 | -93.10 | 2908 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -46.20 | -99.69 | 5649 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.10 | -30.69 | -91.10 | 2055 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.31 | -23.03 | -54.32 | 652 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.01 | -23.50 | -84.08 | 1899 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.96 | -9.27 | -56.98 | 1112 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.51 | -39.19 | -95.51 | 2996 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.81 | -4.34 | -38.70 | 191 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.79 | -5.51 | -48.39 | 475 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -42.50 | -99.01 | 4821 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.56 | -18.41 | -67.57 | 1231 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.79 | -32.28 | -92.79 | 2606 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -35.40 | -3.62 | -41.82 | 246 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.11 | -3.90 | -41.04 | 414 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.67 | -25.60 | -80.74 | 1549 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -43.24 | -99.64 | 6061 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.38 | -26.71 | -92.39 | 2371 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.86 | -22.62 | -86.89 | 1929 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.65 | -26.89 | -91.69 | 2058 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.11 | -38.39 | -98.11 | 3851 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.13 | -36.60 | -90.16 | 2197 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.20 | -21.52 | -64.20 | 826 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.82 | -15.29 | -61.82 | 1067 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.63 | -15.57 | -85.69 | 1747 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.10 | -39.11 | -98.11 | 4193 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -74.06 | -99.89 | 7682 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.11 | -4.51 | -41.91 | 182 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.63 | -4.86 | -45.15 | 269 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-28T16:40 | Keltner breakout · 1h | sell | IWM | 17.47 | -0.07 | stop-loss |
| 2026-12-28T16:40 | Bollinger breakout · 1h | buy | AAPL | 3.45 | — | rebalance up |
| 2026-12-28T16:40 | Bollinger breakout · 1h | sell | TNA | 13.53 | -0.19 | stop-loss |
| 2026-12-28T16:40 | Bollinger breakout · 1h | sell | IWM | 13.63 | -0.07 | stop-loss |
| 2026-12-28T16:40 | Ichimoku · 1h | sell | TNA | 11.30 | -0.18 | stop-loss |
| 2026-12-28T16:35 | Agent (aggressive) | buy | MSTR | 40.22 | — | following Williams %R, OBV trend |
| 2026-12-28T16:35 | Agent | buy | MSTR | 15.23 | — | following Williams %R, OBV trend |
| 2026-12-28T16:30 | Connors RSI(2) · 1h | buy | UPRO | 8.05 | — | entry signal |
| 2026-12-28T16:30 | Connors RSI(2) · 1h | buy | SPY | 8.07 | — | entry signal |
| 2026-12-28T16:30 | Connors RSI(2) · 1h | buy | META | 8.07 | — | entry signal |
| 2026-12-28T16:30 | Connors RSI(2) · 1h | buy | GOOGL | 8.07 | — | entry signal |
| 2026-12-28T16:30 | Connors RSI(2) · 1h | sell | TQQQ | 8.04 | -0.07 | rebalance down |
| 2026-12-28T16:30 | Connors RSI(2) · 1h | sell | QQQ | 8.12 | -0.03 | rebalance down |
| 2026-12-28T16:30 | Connors RSI(2) · 1h | sell | PLTR | 8.09 | -0.05 | rebalance down |
| 2026-12-28T16:30 | Connors RSI(2) · 1h | sell | AMD | 8.01 | -0.08 | rebalance down |
| 2026-12-28T16:30 | Volume breakout · 1h | sell | TNA | 17.29 | -0.23 | exit signal |
| 2026-12-28T16:30 | Volume breakout · 1h | sell | MSTR | 17.08 | -0.52 | exit signal |
| 2026-12-28T16:30 | Volume breakout · 1h | sell | BITX | 17.23 | -0.50 | stop-loss |
| 2026-12-28T16:30 | Keltner breakout · 1h | buy | MSFT | 5.76 | — | rebalance up |
| 2026-12-28T16:30 | Keltner breakout · 1h | buy | IWM | 5.80 | — | rebalance up |
| 2026-12-28T16:30 | Keltner breakout · 1h | buy | AMZN | 5.77 | — | rebalance up |
| 2026-12-28T16:30 | Keltner breakout · 1h | buy | AAPL | 5.83 | — | rebalance up |
| 2026-12-28T16:30 | Keltner breakout · 1h | sell | TNA | 11.60 | -0.15 | exit signal |
| 2026-12-28T16:30 | Donchian 55/20 · 1h | sell | BITX | 4.05 | -0.22 | stop-loss |
| 2026-12-28T16:30 | OBV trend · 1h | buy | NVDA | 4.09 | — | rebalance up |
| 2026-12-28T16:30 | OBV trend · 1h | buy | AAPL | 2.97 | — | rebalance up |
| 2026-12-28T16:30 | OBV trend · 1h | sell | TNA | 3.89 | -0.06 | exit signal |
| 2026-12-28T16:30 | OBV trend · 1h | sell | TECL | 2.72 | -0.08 | exit signal |
| 2026-12-28T16:30 | OBV trend · 1h | sell | QQQ | 3.82 | 0.00 | exit signal |
| 2026-12-28T16:30 | OBV trend · 1h | sell | BITX | 2.38 | -0.16 | stop-loss |
| 2026-12-28T16:30 | Heikin-Ashi · 1h | buy | SQQQ | 14.99 | — | entry signal |
| 2026-12-28T16:30 | Heikin-Ashi · 1h | sell | MSFT | 14.96 | 0.00 | exit signal |
| 2026-12-28T16:30 | Heikin-Ashi · 1h | sell | AAPL | 14.99 | -0.03 | exit signal |
| 2026-12-28T16:30 | Ichimoku · 1h | buy | PLTR | 11.33 | — | entry signal |
| 2026-12-28T16:30 | Ichimoku · 1h | sell | TECL | 11.33 | -0.16 | exit signal |
| 2026-12-28T16:30 | Supertrend · 1h | sell | COIN | 4.34 | -0.05 | exit signal |
| 2026-12-28T16:30 | Triple EMA stack · 1h | buy | TNA | 2.97 | — | rebalance up |
| 2026-12-28T16:30 | Triple EMA stack · 1h | sell | TSLA | 3.40 | 0.04 | exit signal |
| 2026-12-28T16:30 | EMA 20/50 cross · 1h | buy | MSTR | 3.09 | — | rebalance up |
| 2026-12-28T16:30 | EMA 20/50 cross · 1h | sell | BITX | 4.20 | -0.23 | stop-loss |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
