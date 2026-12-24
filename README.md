# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T00:20:05.000147+00:00 · 110796 ticks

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
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-23)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.07 · VIX 15.68 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, PLTR 6.4, TSLA 6.2, META 5.9, QQQ 5.6, AMD 3.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 315 decisions in 63 calls, $0.0044 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T00:20 | 3 / 2 / 0 | ETH-USD 14% |  |
| Breezy | 2026-12-24T00:20 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-24T00:20 | 3 / 2 / 0 | ETH-USD 69% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.46 | 20.46 | 0 | — | 7.37 | 2.40 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.89 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 2.46 | 0.54 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.70 | 3.70 | 91 | 45.1 | 18.00 | 2.41 | -13.58 | 69 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -3.07 | -0.61 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.53 | 3.56 | -4.07 | 217 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.73 | 1.74 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.24 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.14 | -0.86 | 0 | — | -3.46 | -0.68 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 248 | 35.5 | -5.50 | -4.65 | -7.14 | 36 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.93 | -0.40 | -9.40 | 249 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.15 | -4.85 | 0 | — | -5.23 | -0.89 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.13 | -4.87 | 62 | 27.4 | -8.91 | -1.05 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.83 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.95 | -1.61 | -12.87 | 58 |
| 20 | Opening range 30m | breakout | 84.31 | -15.69 | 680 | 36.5 | -7.54 | -2.09 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -8.93 | -2.09 | -14.62 | 89 |
| 23 | Daily: Bullish score | daily | 80.61 | -19.39 | 28 | 21.4 | -10.00 | -2.49 | -15.17 | 18 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.55 | -20.45 | 3 | 0.0 | -5.96 | -0.43 | -27.46 | 1 |
| 25 | Trend pullback · 1h | trend | 79.41 | -20.59 | 154 | 20.1 | -13.54 | -5.23 | -14.50 | 44 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -17.75 | -3.66 | -22.73 | 199 |
| 27 | Parabolic SAR · 1h | trend | 74.92 | -25.08 | 305 | 29.5 | -29.07 | -5.01 | -34.56 | 202 |
| 28 | Opening range 15m | breakout | 73.74 | -26.26 | 880 | 34.3 | -16.39 | -4.35 | -18.78 | 647 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -21.87 | -3.84 | -22.82 | 126 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.63 | -6.44 | -16.69 | 60 |
| 31 | Keltner breakout · 1h | breakout | 71.12 | -28.88 | 212 | 28.8 | -24.09 | -5.30 | -28.77 | 147 |
| 32 | ADX DI cross · 1h | trend | 70.19 | -29.81 | 372 | 21.8 | -31.09 | -4.75 | -36.22 | 302 |
| 33 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.15 | -6.67 | -15.37 | 96 |
| 34 | Ichimoku · 1h | trend | 68.42 | -31.58 | 150 | 16.0 | -22.02 | -5.24 | -23.43 | 95 |
| 35 | Bollinger breakout · 1h | breakout | 67.99 | -32.01 | 296 | 29.1 | -28.60 | -5.45 | -35.74 | 191 |
| 36 | Donchian 55/20 · 1h | breakout | 67.90 | -32.10 | 133 | 13.5 | -27.00 | -6.45 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 67.90 | -32.10 | 41 | 14.6 | -31.06 | -3.85 | -37.58 | 34 |
| 38 | Supertrend · 1h | trend | 65.92 | -34.08 | 298 | 24.8 | -29.37 | -4.66 | -33.75 | 201 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.90 | -4.63 | -28.31 | 174 |
| 40 | RSI momentum · 1h | momentum | 64.89 | -35.11 | 270 | 18.9 | -29.89 | -5.50 | -35.58 | 185 |
| 41 | Donchian 20/10 · 1h | breakout | 64.52 | -35.48 | 259 | 23.6 | -32.08 | -5.48 | -37.29 | 176 |
| 42 | Max aggression: 1-day momentum | meta | 63.07 | -36.93 | 48 | 29.2 | -23.49 | -0.50 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 63.00 | -37.00 | 623 | 38.8 | -34.88 | -3.34 | -41.31 | 436 |
| 44 | EMA 20/50 cross · 1h | trend | 61.48 | -38.52 | 185 | 10.8 | -24.56 | -5.02 | -27.76 | 116 |
| 45 | Hold BTC | benchmark | 60.50 | -39.50 | 7 | 14.3 | -42.38 | -4.42 | -49.83 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 60.25 | -39.75 | 790 | 25.9 | -35.94 | -5.28 | -39.48 | 613 |
| 47 | ROC + volume · 1h | momentum | 58.99 | -41.01 | 640 | 29.5 | -33.45 | -5.12 | -40.62 | 319 |
| 48 | Max aggression: 5-day momentum | meta | 58.02 | -41.98 | 38 | 34.2 | -58.04 | -2.23 | -67.77 | 24 |
| 49 | Triple EMA stack · 1h | trend | 57.60 | -42.40 | 251 | 15.1 | -27.53 | -5.35 | -30.71 | 161 |
| 50 | EMA 9/21 cross · 1h | trend | 56.55 | -43.45 | 407 | 15.2 | -29.28 | -4.98 | -34.78 | 277 |
| 51 | OBV trend · 1h | momentum | 55.42 | -44.59 | 479 | 20.3 | -39.86 | -8.18 | -41.05 | 226 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.29 | -7.67 | -59.56 | 629 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.20 | -8.61 | -58.07 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -33.70 | -98.94 | 5422 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.57 | -25.38 | -83.69 | 1353 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.32 | -35.63 | -92.33 | 2261 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.28 | -23.90 | -89.33 | 1805 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.52 | -26.83 | -88.52 | 2141 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.08 | -21.77 | -82.17 | 1735 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.47 | -36.34 | -97.47 | 3263 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.55 | -37.32 | -95.55 | 3233 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.80 | -30.19 | -91.80 | 2217 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.68 | -25.73 | -77.01 | 1481 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -48.25 | -99.71 | 6042 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.66 | -6.66 | -54.06 | 486 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.66 | -26.42 | -90.68 | 2370 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.16 | -31.22 | -93.16 | 2934 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -50.72 | -99.74 | 5750 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.88 | -32.43 | -91.96 | 2099 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.68 | -22.63 | -53.77 | 667 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.88 | -23.69 | -84.33 | 1902 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.52 | -9.67 | -60.26 | 1147 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.03 | -41.58 | -96.03 | 3079 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.46 | -4.29 | -37.04 | 210 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.48 | -5.67 | -49.93 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -48.58 | -99.17 | 4908 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.98 | -18.63 | -68.41 | 1231 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.19 | -32.97 | -93.25 | 2625 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.58 | -3.76 | -42.49 | 247 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.57 | -4.01 | -42.19 | 420 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.13 | -25.96 | -81.88 | 1571 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -52.24 | -99.72 | 6173 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.47 | -27.56 | -92.51 | 2422 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.40 | -22.21 | -86.43 | 1911 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.65 | -27.85 | -91.75 | 2082 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -43.97 | -98.36 | 3908 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.68 | -38.44 | -90.68 | 2234 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.51 | -22.65 | -65.79 | 816 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.66 | -15.85 | -63.68 | 1086 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.56 | -16.41 | -86.67 | 1790 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -42.68 | -98.24 | 4247 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -83.49 | -99.90 | 7840 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.20 | -4.15 | -42.06 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.25 | -4.85 | -44.18 | 249 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-23T20:30 | RSI momentum · 1h | buy | NVDA | 2.54 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
