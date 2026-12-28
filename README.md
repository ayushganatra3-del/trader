# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-28T20:15:05.000125+00:00 · 117687 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.19 (-23.81%)

Closed trades 377, win rate 40.6%, fees £9.25, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.23 | -0.01 |
| MSTR | 15.21 | -0.04 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-28 | NNI 12%, KOD 12%, KNOP 12%, PRLD 12%, DMRA 12%, CMCT 12%, TEAM 12%, CRH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-24)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 20.14 · VIX 14.82 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.3, PLTR 6.0, SPY 5.8, QQQ 5.6, META 5.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 42360 decisions in 3618 calls, $0.5244 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-28T20:15 | 4 / 18 / 8 | AMD 19%, SOXL 15% |  |
| Breezy | 2026-12-28T20:15 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-28T20:15 | 8 / 21 / 1 | MSTR 76% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.30 | 21.30 | 0 | — | 8.47 | 2.82 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.57 | 2.51 | -4.61 | 18 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.74 | -0.30 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 11.34 | 3.24 | -3.77 | 197 |
| 6 | Copy: Insider buying | copy | 102.59 | 2.59 | 95 | 46.3 | 18.45 | 2.78 | -12.34 | 72 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.98 | 1.98 | 0 | — | 3.02 | 0.74 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.08 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.66 | -0.34 | 0 | — | -4.15 | -0.85 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 97.03 | -2.96 | 255 | 34.9 | -5.57 | -5.19 | -6.81 | 37 |
| 13 | Agent (rotation) | meta | 95.79 | -4.21 | 410 | 36.6 | 1.27 | 0.45 | -8.90 | 231 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.37 | -4.63 | 0 | — | -6.86 | -1.24 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 64 | 26.6 | -10.44 | -1.30 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.17 | -14.83 | 117 | 26.5 | -5.12 | -1.32 | -11.85 | 60 |
| 20 | Opening range 30m | breakout | 83.68 | -16.32 | 703 | 35.4 | -8.66 | -2.48 | -11.06 | 484 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.65 | -19.36 | 179 | 42.5 | -2.02 | -0.57 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.06 | -19.94 | 28 | 21.4 | -12.16 | -3.15 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.81 | -20.19 | 160 | 21.9 | -13.88 | -4.95 | -15.01 | 56 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.42 | -21.58 | 3 | 0.0 | -11.24 | -1.10 | -27.46 | 1 |
| 26 | Agent | meta | 76.19 | -23.81 | 377 | 40.6 | -16.76 | -3.51 | -19.74 | 197 |
| 27 | Parabolic SAR · 1h | trend | 75.05 | -24.95 | 332 | 29.2 | -19.02 | -3.12 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.73 | -27.27 | 252 | 40.9 | -21.90 | -3.88 | -22.63 | 127 |
| 29 | Opening range 15m | breakout | 72.21 | -27.79 | 908 | 33.4 | -18.47 | -5.05 | -19.65 | 631 |
| 30 | ADX DI cross · 1h | trend | 70.18 | -29.82 | 377 | 22.3 | -27.78 | -4.41 | -33.57 | 283 |
| 31 | Keltner breakout · 1h | breakout | 70.08 | -29.92 | 230 | 28.3 | -25.47 | -5.58 | -27.71 | 159 |
| 32 | Ichimoku · 1h | trend | 68.99 | -31.02 | 163 | 16.6 | -14.90 | -3.69 | -19.26 | 92 |
| 33 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.92 | -6.64 | -21.20 | 65 |
| 34 | Bollinger breakout · 1h | breakout | 68.29 | -31.71 | 319 | 28.5 | -22.58 | -4.29 | -29.73 | 198 |
| 35 | Daily: Momentum burst | daily | 68.27 | -31.73 | 52 | 30.8 | -31.14 | -3.87 | -37.58 | 34 |
| 36 | Donchian 55/20 · 1h | breakout | 66.92 | -33.08 | 141 | 12.8 | -24.21 | -5.77 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.71 | -34.29 | 310 | 24.8 | -30.68 | -4.81 | -34.74 | 203 |
| 38 | RSI momentum · 1h | momentum | 65.46 | -34.55 | 275 | 19.6 | -24.59 | -4.49 | -30.26 | 166 |
| 39 | Connors RSI(2) · 1h | reversion | 65.22 | -34.78 | 367 | 39.0 | -18.46 | -9.01 | -19.30 | 123 |
| 40 | MACD zero-line · 1h | trend | 64.04 | -35.96 | 281 | 26.7 | -26.23 | -5.33 | -29.14 | 170 |
| 41 | Donchian 20/10 · 1h | breakout | 63.88 | -36.12 | 274 | 23.0 | -24.69 | -4.59 | -29.39 | 181 |
| 42 | Max aggression: 1-day momentum | meta | 63.26 | -36.74 | 50 | 30.0 | -29.27 | -0.88 | -55.29 | 35 |
| 43 | Hold BTC | benchmark | 62.59 | -37.41 | 7 | 14.3 | -39.84 | -3.98 | -49.74 | 1 |
| 44 | Max aggression: 5-day momentum | meta | 61.48 | -38.52 | 38 | 34.2 | -40.34 | -1.17 | -60.88 | 22 |
| 45 | EMA 20/50 cross · 1h | trend | 61.23 | -38.77 | 189 | 11.1 | -21.72 | -4.82 | -24.43 | 107 |
| 46 | Stochastic reversion · 1h | reversion | 61.21 | -38.79 | 648 | 39.5 | -34.32 | -3.31 | -40.18 | 439 |
| 47 | ROC + volume · 1h | momentum | 60.06 | -39.94 | 676 | 29.7 | -31.12 | -4.80 | -38.18 | 326 |
| 48 | Heikin-Ashi · 1h | trend | 59.73 | -40.27 | 822 | 26.8 | -36.92 | -5.57 | -38.66 | 603 |
| 49 | Triple EMA stack · 1h | trend | 57.89 | -42.11 | 263 | 15.6 | -28.30 | -6.35 | -31.31 | 154 |
| 50 | EMA 9/21 cross · 1h | trend | 56.99 | -43.01 | 417 | 15.8 | -26.16 | -4.12 | -32.14 | 261 |
| 51 | OBV trend · 1h | momentum | 55.37 | -44.63 | 508 | 21.5 | -33.52 | -7.43 | -35.42 | 221 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.60 | -8.36 | -59.98 | 620 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.96 | -8.06 | -56.26 | 587 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.60 | -31.61 | -98.61 | 5320 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.65 | -26.03 | -83.74 | 1349 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.19 | -37.77 | -92.21 | 2233 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.07 | -22.85 | -88.15 | 1749 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.79 | -26.30 | -87.87 | 2122 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -80.99 | -21.78 | -81.00 | 1716 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.17 | -36.65 | -97.18 | 3203 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.35 | -37.79 | -95.36 | 3204 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.21 | -31.31 | -91.21 | 2259 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.44 | -27.71 | -78.49 | 1465 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -46.45 | -99.66 | 5992 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -41.38 | -5.62 | -47.90 | 468 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.88 | -26.18 | -89.93 | 2336 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.94 | -34.32 | -92.94 | 2921 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.38 | -99.68 | 5640 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.04 | -32.20 | -91.11 | 2079 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.14 | -23.70 | -54.15 | 648 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.80 | -24.04 | -83.95 | 1903 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.80 | -9.37 | -56.91 | 1124 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.49 | -42.25 | -95.50 | 2996 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -27.58 | -2.81 | -35.54 | 206 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.64 | -5.75 | -49.40 | 474 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -47.14 | -99.01 | 4805 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -66.71 | -18.55 | -66.87 | 1229 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.64 | -33.40 | -92.67 | 2606 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.35 | -3.92 | -40.44 | 400 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.54 | -4.82 | -46.35 | 238 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.23 | -26.06 | -80.32 | 1547 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.56 | -99.65 | 6058 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.33 | -27.88 | -92.35 | 2361 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.75 | -23.32 | -86.84 | 1918 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.53 | -28.02 | -91.61 | 2067 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -41.52 | -98.10 | 3838 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.13 | -39.13 | -90.18 | 2207 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.89 | -21.76 | -63.89 | 819 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.66 | -15.20 | -60.73 | 1068 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.63 | -16.02 | -85.69 | 1741 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.08 | -42.41 | -98.10 | 4192 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -98.08 | -99.89 | 7711 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.29 | -4.56 | -42.24 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.93 | -4.87 | -43.92 | 255 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-28T20:13 | Copy: Insider buying | buy | PRLD | 7.49 | — | rebalance up |
| 2026-12-28T20:13 | Copy: Insider buying | buy | DMRA | 12.84 | — | entry |
| 2026-12-28T20:13 | Copy: Insider buying | buy | CRH | 12.84 | — | entry |
| 2026-12-28T20:13 | Copy: Insider buying | buy | CMCT | 12.84 | — | entry |
| 2026-12-28T20:13 | Copy: Insider buying | sell | RBCAA | 10.54 | -0.25 | target is flat |
| 2026-12-28T20:13 | Copy: Insider buying | sell | PROK | 9.69 | 1.10 | target is flat |
| 2026-12-28T20:13 | Copy: Insider buying | sell | HOOD | 13.83 | 1.86 | target is flat |
| 2026-12-28T20:13 | Copy: Insider buying | sell | FLG | 12.35 | 0.36 | target is flat |
| 2026-12-28T20:10 | Agent (aggressive) | buy | AMZN | 40.33 | — | following CCI reversion |
| 2026-12-28T20:10 | Agent | buy | AMZN | 15.24 | — | following CCI reversion |
| 2026-12-28T20:05 | Agent | buy | MSTR | 15.25 | — | following Williams %R, OBV trend |
| 2026-12-28T19:50 | OBV trend · 1h | buy | QQQ | 4.25 | — | entry |
| 2026-12-28T19:50 | OBV trend · 1h | sell | META | 4.99 | -0.03 | target is flat |
| 2026-12-28T19:50 | ROC + volume · 1h | buy | GOOGL | 4.00 | — | entry |
| 2026-12-28T19:30 | Connors RSI(2) · 1h | sell | TQQQ | 16.32 | 0.10 | exit signal |
| 2026-12-28T19:30 | Connors RSI(2) · 1h | sell | QQQ | 16.25 | 0.02 | exit signal |
| 2026-12-28T19:30 | Connors RSI(2) · 1h | sell | AMD | 16.39 | 0.12 | exit signal |
| 2026-12-28T19:30 | OBV trend · 1h | buy | COIN | 1.52 | — | entry signal |
| 2026-12-28T19:30 | Heikin-Ashi · 1h | buy | GOOGL | 14.94 | — | entry signal |
| 2026-12-28T19:30 | Heikin-Ashi · 1h | sell | SQQQ | 14.78 | -0.21 | exit signal |
| 2026-12-28T18:55 | Opening range 30m | buy | GOOGL | 6.93 | — | entry |
| 2026-12-28T18:55 | Opening range 30m | sell | BITX | 7.49 | -0.07 | exit signal |
| 2026-12-28T18:55 | Opening range 15m | buy | GOOGL | 5.98 | — | entry |
| 2026-12-28T18:55 | Opening range 15m | sell | BITX | 6.46 | -0.06 | exit signal |
| 2026-12-28T18:50 | OBV trend · 1h | buy | META | 5.02 | — | entry |
| 2026-12-28T18:50 | OBV trend · 1h | sell | TQQQ | 5.54 | 0.04 | target is flat |
| 2026-12-28T18:50 | ROC + volume · 1h | sell | GOOGL | 3.99 | 0.00 | target is flat |
| 2026-12-28T18:45 | Connors RSI(2) · 1h | sell | UPRO | 16.26 | 0.09 | target is flat |
| 2026-12-28T18:30 | Stochastic reversion · 1h | buy | AMD | 4.28 | — | entry signal |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | buy | UPRO | 8.12 | — | rebalance up |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | buy | TQQQ | 8.09 | — | rebalance up |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | buy | QQQ | 8.13 | — | rebalance up |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | buy | AMD | 8.12 | — | rebalance up |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | sell | SPY | 8.09 | 0.02 | exit signal |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | sell | PLTR | 8.11 | 0.00 | exit signal |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | sell | META | 8.14 | 0.07 | exit signal |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | sell | GOOGL | 8.12 | 0.06 | exit signal |
| 2026-12-28T18:30 | OBV trend · 1h | buy | GOOGL | 5.01 | — | entry signal |
| 2026-12-28T18:30 | ROC + volume · 1h | buy | GOOGL | 3.99 | — | entry signal |
| 2026-12-28T18:30 | Trend pullback · 1h | buy | META | 19.53 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
