# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T04:45:05.000141+00:00 · 111058 ticks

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

Best bullish scores: AMZN 6.5, TSLA 6.2, QQQ 5.6, AMD 4.5, TQQQ 4.0, SPY 3.0

### AI bees (Jev: typesafe/jev-1.13)

Today: 4245 decisions in 849 calls, $0.0592 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T04:45 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-24T04:45 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-24T04:45 | 1 / 4 / 0 | ETH-USD 64% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.82 | +18.38% | 14 |
| CCI reversion | AMZN | 2.71 | +2.19% | 10 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.31 | 20.31 | 0 | — | 7.37 | 2.59 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 2.46 | 0.54 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.58 | 3.58 | 91 | 45.1 | 18.00 | 2.43 | -13.58 | 69 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -3.07 | -0.40 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.53 | 3.59 | -4.07 | 217 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.61 | 1.61 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.01 | -0.99 | 0 | — | -3.46 | -0.66 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 248 | 35.5 | -4.76 | -3.91 | -7.14 | 36 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -2.66 | -0.60 | -9.40 | 241 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.13 | -4.87 | 62 | 27.4 | -8.91 | -1.04 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 95.03 | -4.97 | 0 | — | -5.23 | -0.88 | -14.03 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.95 | -1.62 | -12.87 | 58 |
| 20 | Opening range 30m | breakout | 84.31 | -15.69 | 680 | 36.5 | -7.54 | -1.86 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -8.93 | -2.11 | -14.62 | 89 |
| 23 | Daily: Bullish score | daily | 80.53 | -19.47 | 28 | 21.4 | -9.67 | -2.55 | -15.17 | 19 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.45 | -20.55 | 3 | 0.0 | -5.96 | -0.47 | -27.46 | 1 |
| 25 | Trend pullback · 1h | trend | 79.37 | -20.63 | 154 | 20.1 | -13.43 | -5.23 | -14.50 | 44 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -17.75 | -3.69 | -22.73 | 199 |
| 27 | Parabolic SAR · 1h | trend | 74.82 | -25.18 | 305 | 29.5 | -29.39 | -5.12 | -34.88 | 205 |
| 28 | Opening range 15m | breakout | 73.74 | -26.26 | 880 | 34.3 | -16.39 | -4.17 | -18.78 | 647 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -22.02 | -3.87 | -22.82 | 127 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.63 | -6.49 | -16.69 | 60 |
| 31 | Keltner breakout · 1h | breakout | 71.03 | -28.97 | 212 | 28.8 | -24.41 | -5.43 | -28.77 | 148 |
| 32 | ADX DI cross · 1h | trend | 70.11 | -29.89 | 372 | 21.8 | -31.04 | -4.78 | -36.22 | 302 |
| 33 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.15 | -6.73 | -15.37 | 96 |
| 34 | Ichimoku · 1h | trend | 68.33 | -31.67 | 150 | 16.0 | -22.03 | -5.29 | -23.43 | 98 |
| 35 | Bollinger breakout · 1h | breakout | 67.93 | -32.07 | 296 | 29.1 | -28.58 | -5.50 | -35.74 | 191 |
| 36 | Donchian 55/20 · 1h | breakout | 67.83 | -32.17 | 133 | 13.5 | -27.00 | -6.51 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 67.81 | -32.19 | 41 | 14.6 | -31.48 | -4.00 | -37.58 | 35 |
| 38 | Supertrend · 1h | trend | 65.87 | -34.13 | 298 | 24.8 | -29.37 | -4.70 | -33.75 | 201 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.90 | -4.67 | -28.31 | 174 |
| 40 | RSI momentum · 1h | momentum | 64.84 | -35.16 | 270 | 18.9 | -30.25 | -5.64 | -35.58 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 64.44 | -35.56 | 259 | 23.6 | -32.09 | -5.53 | -37.29 | 177 |
| 42 | Max aggression: 1-day momentum | meta | 62.99 | -37.01 | 48 | 29.2 | -23.49 | -0.50 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 62.93 | -37.07 | 623 | 38.8 | -34.98 | -3.34 | -41.40 | 436 |
| 44 | EMA 20/50 cross · 1h | trend | 61.44 | -38.56 | 185 | 10.8 | -24.48 | -5.05 | -27.76 | 116 |
| 45 | Hold BTC | benchmark | 60.61 | -39.39 | 7 | 14.3 | -42.50 | -4.37 | -49.87 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 60.20 | -39.80 | 790 | 25.9 | -35.90 | -5.32 | -39.48 | 613 |
| 47 | ROC + volume · 1h | momentum | 58.92 | -41.08 | 640 | 29.5 | -33.66 | -5.22 | -40.62 | 317 |
| 48 | Max aggression: 5-day momentum | meta | 57.95 | -42.05 | 38 | 34.2 | -58.04 | -2.25 | -67.77 | 24 |
| 49 | Triple EMA stack · 1h | trend | 57.55 | -42.45 | 251 | 15.1 | -27.29 | -5.33 | -30.71 | 160 |
| 50 | EMA 9/21 cross · 1h | trend | 56.51 | -43.49 | 407 | 15.2 | -29.23 | -5.01 | -34.78 | 277 |
| 51 | OBV trend · 1h | momentum | 55.38 | -44.62 | 479 | 20.3 | -39.61 | -8.18 | -41.05 | 224 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.73 | -7.60 | -59.56 | 624 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.52 | -8.54 | -58.38 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.96 | -34.04 | -98.96 | 5435 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.62 | -25.35 | -83.66 | 1355 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.31 | -36.30 | -92.31 | 2261 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.32 | -23.79 | -89.36 | 1807 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.55 | -27.05 | -88.55 | 2142 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.33 | -22.47 | -82.35 | 1743 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.48 | -36.80 | -97.48 | 3266 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.57 | -37.69 | -95.57 | 3240 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.78 | -31.29 | -91.78 | 2220 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.78 | -26.10 | -76.78 | 1484 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -48.54 | -99.72 | 6046 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.23 | -6.62 | -54.06 | 484 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.61 | -26.35 | -90.62 | 2368 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.22 | -32.55 | -93.22 | 2940 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -51.90 | -99.74 | 5758 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.91 | -32.57 | -91.91 | 2102 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.68 | -22.84 | -53.77 | 667 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.76 | -23.67 | -84.24 | 1898 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.74 | -9.54 | -59.49 | 1147 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.03 | -42.28 | -96.03 | 3079 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.48 | -4.23 | -40.88 | 209 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.41 | -5.71 | -49.86 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -49.27 | -99.16 | 4911 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.91 | -18.50 | -68.28 | 1230 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.18 | -33.21 | -93.19 | 2624 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.27 | -3.86 | -40.99 | 416 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.58 | -3.79 | -42.49 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.00 | -25.98 | -81.71 | 1567 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -53.03 | -99.72 | 6177 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.46 | -27.63 | -92.50 | 2422 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.38 | -22.17 | -86.42 | 1910 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.59 | -27.65 | -91.71 | 2081 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -44.45 | -98.36 | 3910 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.76 | -38.23 | -90.76 | 2239 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.44 | -22.64 | -65.60 | 813 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.57 | -15.79 | -63.53 | 1085 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.61 | -16.46 | -86.71 | 1797 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -43.03 | -98.23 | 4250 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -88.97 | -99.90 | 7832 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.47 | -4.42 | -42.06 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -35.73 | -4.45 | -44.18 | 241 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-23T20:55 | Opening range 15m | sell | TSLA | 9.14 | 0.04 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 15m | sell | TQQQ | 5.18 | 0.07 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 15m | sell | SPY | 6.67 | 0.02 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 15m | sell | SOXL | 6.92 | 0.27 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 15m | sell | QQQ | 9.16 | 0.04 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 15m | sell | PLTR | 6.65 | -0.01 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 15m | sell | NVDA | 7.52 | 0.21 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 15m | sell | ETHU | 6.68 | 0.14 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 15m | sell | COIN | 6.67 | 0.01 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 15m | sell | BITX | 9.15 | 0.12 | end-of-day flatten |
| 2026-12-23T20:40 | Day trade: Stocks in Play ORB | sell | LABU | 24.02 | -0.19 | target is flat |
| 2026-12-23T20:30 | Stochastic reversion · 1h | buy | SQQQ | 5.22 | — | entry signal |
| 2026-12-23T20:30 | OBV trend · 1h | buy | AMD | 2.51 | — | entry signal |
| 2026-12-23T20:30 | OBV trend · 1h | sell | AAPL | 3.00 | 0.00 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
