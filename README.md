# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-28T15:15:05.000149+00:00 · 117392 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.56 (-23.45%)

Closed trades 374, win rate 40.6%, fees £9.19, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSTR | 15.24 | -0.08 |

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

Today: 15837 decisions in 2733 calls, $0.2152 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-28T15:15 | 5 / 20 / 5 | TECL 16%, SOXL 16%, MSTR 14% |  |
| Breezy | 2026-12-28T15:15 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-28T15:15 | 7 / 22 / 1 | MSTR 77% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.16 | 21.16 | 0 | — | 8.14 | 2.67 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.05 | 2.37 | -4.61 | 20 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -1.84 | -0.06 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.95 | 3.95 | 91 | 45.1 | 19.25 | 2.84 | -12.34 | 72 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.15 | -0.39 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 10.99 | 3.10 | -3.77 | 198 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.81 | 1.81 | 0 | — | 2.52 | 0.63 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.07 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.44 | -0.56 | 0 | — | -4.30 | -0.87 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.86 | -3.14 | 252 | 35.3 | -5.74 | -5.35 | -6.53 | 37 |
| 13 | Agent (rotation) | meta | 95.79 | -4.21 | 410 | 36.6 | 1.40 | 0.48 | -8.90 | 232 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.55 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.95 | -5.05 | 0 | — | -7.19 | -1.29 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 64 | 26.6 | -10.44 | -1.28 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -6.85 | -6.24 | -6.94 | 15 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.51 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.17 | -14.83 | 117 | 26.5 | -5.56 | -1.42 | -11.98 | 61 |
| 20 | Opening range 30m | breakout | 83.49 | -16.51 | 694 | 35.9 | -9.15 | -2.58 | -10.61 | 474 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.87 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.17 | -18.83 | 177 | 42.4 | 0.34 | 0.20 | -7.24 | 88 |
| 23 | Daily: Bullish score | daily | 79.88 | -20.12 | 28 | 21.4 | -12.52 | -3.19 | -15.17 | 16 |
| 24 | Trend pullback · 1h | trend | 79.78 | -20.22 | 159 | 22.0 | -13.44 | -4.65 | -14.40 | 54 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.21 | -21.79 | 3 | 0.0 | -10.63 | -1.00 | -27.46 | 1 |
| 26 | Agent | meta | 76.56 | -23.45 | 374 | 40.6 | -16.16 | -3.32 | -19.65 | 200 |
| 27 | Parabolic SAR · 1h | trend | 74.83 | -25.17 | 327 | 28.7 | -19.22 | -3.10 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.66 | -27.34 | 251 | 40.6 | -22.18 | -3.87 | -22.82 | 128 |
| 29 | Opening range 15m | breakout | 71.99 | -28.01 | 898 | 33.7 | -18.80 | -5.04 | -19.28 | 625 |
| 30 | Keltner breakout · 1h | breakout | 70.27 | -29.73 | 228 | 28.5 | -25.22 | -5.46 | -27.73 | 162 |
| 31 | ADX DI cross · 1h | trend | 70.14 | -29.86 | 373 | 21.7 | -30.41 | -4.51 | -35.83 | 295 |
| 32 | Volume breakout · 1h | breakout | 69.71 | -30.29 | 287 | 34.1 | -19.01 | -6.60 | -20.82 | 65 |
| 33 | Ichimoku · 1h | trend | 68.86 | -31.14 | 159 | 15.7 | -15.15 | -3.70 | -19.26 | 87 |
| 34 | Bollinger breakout · 1h | breakout | 68.56 | -31.44 | 317 | 28.7 | -22.02 | -4.12 | -29.89 | 199 |
| 35 | Daily: Momentum burst | daily | 68.12 | -31.88 | 52 | 30.8 | -30.82 | -3.74 | -37.58 | 34 |
| 36 | Donchian 55/20 · 1h | breakout | 66.85 | -33.15 | 139 | 12.9 | -24.28 | -5.69 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.61 | -34.39 | 308 | 24.7 | -29.90 | -4.69 | -33.84 | 204 |
| 38 | RSI momentum · 1h | momentum | 65.27 | -34.73 | 274 | 19.3 | -26.03 | -4.71 | -31.39 | 167 |
| 39 | Connors RSI(2) · 1h | reversion | 64.97 | -35.03 | 359 | 38.2 | -18.02 | -8.17 | -18.26 | 116 |
| 40 | MACD zero-line · 1h | trend | 64.04 | -35.96 | 281 | 26.7 | -24.52 | -4.77 | -27.51 | 172 |
| 41 | Donchian 20/10 · 1h | breakout | 63.81 | -36.19 | 273 | 23.1 | -24.19 | -4.41 | -29.34 | 181 |
| 42 | Max aggression: 1-day momentum | meta | 63.61 | -36.39 | 50 | 30.0 | -28.84 | -0.85 | -55.29 | 35 |
| 43 | Hold BTC | benchmark | 62.44 | -37.56 | 7 | 14.3 | -39.84 | -3.92 | -49.74 | 1 |
| 44 | Max aggression: 5-day momentum | meta | 61.24 | -38.76 | 38 | 34.2 | -40.54 | -1.16 | -60.88 | 22 |
| 45 | Stochastic reversion · 1h | reversion | 61.08 | -38.92 | 647 | 39.4 | -34.96 | -3.23 | -40.56 | 441 |
| 46 | EMA 20/50 cross · 1h | trend | 61.01 | -38.99 | 188 | 11.2 | -23.13 | -4.99 | -25.01 | 110 |
| 47 | ROC + volume · 1h | momentum | 59.93 | -40.07 | 673 | 29.7 | -31.37 | -4.75 | -38.24 | 315 |
| 48 | Heikin-Ashi · 1h | trend | 59.92 | -40.08 | 809 | 26.1 | -37.30 | -5.54 | -39.24 | 610 |
| 49 | Triple EMA stack · 1h | trend | 57.59 | -42.41 | 262 | 15.3 | -25.06 | -5.00 | -28.04 | 152 |
| 50 | EMA 9/21 cross · 1h | trend | 56.85 | -43.15 | 416 | 15.6 | -26.21 | -4.27 | -31.99 | 262 |
| 51 | OBV trend · 1h | momentum | 55.30 | -44.70 | 497 | 20.9 | -34.71 | -7.64 | -35.51 | 222 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.58 | -8.02 | -59.31 | 625 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.69 | -7.88 | -55.98 | 587 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.63 | -30.68 | -98.63 | 5344 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.66 | -24.97 | -83.67 | 1336 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.27 | -35.91 | -92.27 | 2228 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.01 | -21.90 | -88.09 | 1748 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.84 | -25.46 | -87.85 | 2121 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.35 | -21.28 | -81.35 | 1716 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.19 | -34.83 | -97.20 | 3185 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.33 | -35.47 | -95.34 | 3213 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.02 | -29.12 | -91.03 | 2234 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.30 | -26.30 | -78.30 | 1464 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -41.95 | -99.65 | 5973 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -43.34 | -5.69 | -49.96 | 474 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.11 | -25.66 | -90.11 | 2337 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.11 | -32.30 | -93.14 | 2899 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -46.01 | -99.68 | 5642 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.09 | -30.70 | -91.10 | 2059 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.26 | -22.99 | -54.29 | 651 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.00 | -23.47 | -84.08 | 1899 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.78 | -9.20 | -57.21 | 1114 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.52 | -38.98 | -95.52 | 3001 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.99 | -4.00 | -41.32 | 186 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.15 | -5.40 | -48.21 | 476 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -42.42 | -99.00 | 4822 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.40 | -18.29 | -67.40 | 1230 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.78 | -32.25 | -92.78 | 2606 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -35.18 | -3.59 | -41.82 | 246 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.81 | -3.86 | -40.91 | 416 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.76 | -25.70 | -80.81 | 1552 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -42.98 | -99.64 | 6065 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.31 | -26.59 | -92.34 | 2369 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.66 | -22.38 | -86.76 | 1911 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.55 | -26.83 | -91.60 | 2055 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -38.22 | -98.11 | 3846 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.22 | -37.16 | -90.22 | 2203 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.29 | -21.57 | -64.29 | 827 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.87 | -15.30 | -61.87 | 1070 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.61 | -15.57 | -85.64 | 1743 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.09 | -38.88 | -98.10 | 4190 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -74.95 | -99.89 | 7681 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.79 | -4.46 | -41.91 | 181 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.53 | -4.85 | -43.89 | 245 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-28T15:15 | Day trade: Stocks in Play ORB | buy | TNA | 23.87 | — | entry |
| 2026-12-28T15:15 | Day trade: Stocks in Play ORB | buy | SPY | 24.22 | — | entry |
| 2026-12-28T15:15 | Day trade: Stocks in Play ORB | buy | IWM | 24.22 | — | entry |
| 2026-12-28T15:15 | Day trade: Open breakout · TQQQ/SQQQ | sell | SQQQ | 104.67 | -2.03 | target is flat |
| 2026-12-28T15:15 | Day trade: ORB 5m · TQQQ/SQQQ | sell | SQQQ | 92.41 | -0.58 | target is flat |
| 2026-12-28T15:15 | Agent (aggressive) | sell | AMZN | 40.53 | 0.15 | selected signal exited |
| 2026-12-28T15:15 | Agent | sell | AMZN | 15.34 | 0.06 | selected signal exited |
| 2026-12-28T15:15 | Opening range 30m | buy | UPRO | 6.68 | — | entry signal |
| 2026-12-28T15:15 | Opening range 30m | buy | TQQQ | 7.59 | — | entry signal |
| 2026-12-28T15:15 | Opening range 30m | buy | TNA | 7.59 | — | entry signal |
| 2026-12-28T15:15 | Opening range 30m | buy | SPY | 7.59 | — | entry signal |
| 2026-12-28T15:15 | Opening range 30m | buy | QQQ | 7.59 | — | entry signal |
| 2026-12-28T15:15 | Opening range 30m | buy | PLTR | 7.59 | — | entry signal |
| 2026-12-28T15:15 | Opening range 30m | sell | SOXL | 13.45 | 0.15 | rebalance down |
| 2026-12-28T15:15 | Opening range 30m | sell | NVDA | 9.05 | 0.01 | rebalance down |
| 2026-12-28T15:15 | Opening range 30m | sell | BITX | 13.15 | -0.05 | rebalance down |
| 2026-12-28T15:15 | Opening range 30m | sell | AMZN | 9.01 | 0.01 | rebalance down |
| 2026-12-28T15:15 | Opening range 15m | buy | UPRO | 4.59 | — | entry signal |
| 2026-12-28T15:15 | Opening range 15m | buy | TQQQ | 6.00 | — | entry signal |
| 2026-12-28T15:15 | Opening range 15m | buy | TNA | 6.00 | — | entry signal |
| 2026-12-28T15:15 | Opening range 15m | buy | SPY | 6.00 | — | entry signal |
| 2026-12-28T15:15 | Opening range 15m | buy | QQQ | 6.00 | — | entry signal |
| 2026-12-28T15:15 | Opening range 15m | sell | TECL | 4.32 | 0.04 | rebalance down |
| 2026-12-28T15:15 | Opening range 15m | sell | SOXL | 4.40 | 0.08 | rebalance down |
| 2026-12-28T15:15 | Opening range 15m | sell | PLTR | 4.25 | 0.01 | rebalance down |
| 2026-12-28T15:15 | Opening range 15m | sell | META | 4.24 | -0.02 | rebalance down |
| 2026-12-28T15:15 | Opening range 15m | sell | BITX | 4.29 | -0.02 | rebalance down |
| 2026-12-28T15:15 | Opening range 15m | sell | AMZN | 4.25 | 0.01 | rebalance down |
| 2026-12-28T15:10 | Opening range 30m | buy | TECL | 8.40 | — | entry signal |
| 2026-12-28T15:10 | Opening range 30m | buy | AMZN | 16.58 | — | entry signal |
| 2026-12-28T15:10 | Opening range 30m | sell | NVDA | 4.17 | -0.01 | rebalance down |
| 2026-12-28T15:10 | Opening range 15m | buy | TECL | 10.23 | — | entry signal |
| 2026-12-28T15:10 | Opening range 15m | buy | AMZN | 10.23 | — | entry signal |
| 2026-12-28T15:10 | Opening range 15m | sell | SOXL | 4.06 | 0.01 | rebalance down |
| 2026-12-28T15:10 | Opening range 15m | sell | PLTR | 7.66 | -0.00 | rebalance down |
| 2026-12-28T15:10 | Opening range 15m | sell | META | 7.58 | -0.04 | rebalance down |
| 2026-12-28T15:10 | Opening range 15m | sell | BITX | 4.01 | -0.04 | rebalance down |
| 2026-12-28T15:05 | Agent (rotation) | sell | SQQQ | 7.93 | -0.06 | selected signal exited |
| 2026-12-28T15:05 | Opening range 30m | buy | SOXL | 20.81 | — | entry signal |
| 2026-12-28T15:05 | Opening range 30m | buy | NVDA | 20.81 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
