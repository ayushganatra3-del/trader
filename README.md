# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T01:20:05.000144+00:00 · 110856 ticks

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

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.07 · VIX 15.68 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, PLTR 6.4, TSLA 6.2, META 5.9, QQQ 5.6, AMD 3.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 1215 decisions in 243 calls, $0.0170 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T01:20 | 0 / 4 / 1 | cash |  |
| Breezy | 2026-12-24T01:20 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-24T01:20 | 2 / 3 / 0 | ETH-USD 61% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.50 | 20.50 | 0 | — | 7.37 | 2.40 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.89 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 2.46 | 0.54 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.73 | 3.73 | 91 | 45.1 | 18.00 | 2.41 | -13.58 | 69 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -3.07 | -0.61 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.53 | 3.56 | -4.07 | 217 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.77 | 1.77 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.24 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.17 | -0.83 | 0 | — | -3.46 | -0.68 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 248 | 35.5 | -4.76 | -3.88 | -7.14 | 36 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.93 | -0.40 | -9.40 | 249 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.18 | -4.82 | 0 | — | -5.23 | -0.89 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.13 | -4.87 | 62 | 27.4 | -8.91 | -1.05 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.83 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -6.26 | -1.70 | -12.91 | 59 |
| 20 | Opening range 30m | breakout | 84.31 | -15.69 | 680 | 36.5 | -7.54 | -2.09 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -8.77 | -2.04 | -14.62 | 88 |
| 23 | Daily: Bullish score | daily | 80.63 | -19.37 | 28 | 21.4 | -10.00 | -2.49 | -15.17 | 18 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.58 | -20.42 | 3 | 0.0 | -5.96 | -0.43 | -27.46 | 1 |
| 25 | Trend pullback · 1h | trend | 79.47 | -20.53 | 154 | 20.1 | -13.51 | -5.22 | -14.50 | 44 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -17.81 | -3.68 | -22.73 | 198 |
| 27 | Parabolic SAR · 1h | trend | 74.94 | -25.06 | 305 | 29.5 | -29.41 | -5.08 | -34.88 | 203 |
| 28 | Opening range 15m | breakout | 73.74 | -26.26 | 880 | 34.3 | -16.39 | -4.35 | -18.78 | 647 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -21.87 | -3.84 | -22.82 | 126 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.55 | -6.43 | -16.61 | 61 |
| 31 | Keltner breakout · 1h | breakout | 71.14 | -28.86 | 212 | 28.8 | -24.09 | -5.30 | -28.77 | 147 |
| 32 | ADX DI cross · 1h | trend | 70.22 | -29.78 | 372 | 21.8 | -31.10 | -4.75 | -36.22 | 302 |
| 33 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.15 | -6.67 | -15.37 | 96 |
| 34 | Ichimoku · 1h | trend | 68.44 | -31.56 | 150 | 16.0 | -22.02 | -5.24 | -23.43 | 95 |
| 35 | Bollinger breakout · 1h | breakout | 68.01 | -31.99 | 296 | 29.1 | -28.60 | -5.45 | -35.74 | 191 |
| 36 | Donchian 55/20 · 1h | breakout | 67.92 | -32.08 | 133 | 13.5 | -27.00 | -6.45 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 67.92 | -32.08 | 41 | 14.6 | -31.06 | -3.85 | -37.58 | 34 |
| 38 | Supertrend · 1h | trend | 65.94 | -34.06 | 298 | 24.8 | -28.94 | -4.59 | -33.36 | 200 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.90 | -4.63 | -28.31 | 174 |
| 40 | RSI momentum · 1h | momentum | 64.93 | -35.07 | 270 | 18.9 | -30.26 | -5.59 | -35.58 | 186 |
| 41 | Donchian 20/10 · 1h | breakout | 64.54 | -35.46 | 259 | 23.6 | -32.08 | -5.48 | -37.29 | 176 |
| 42 | Max aggression: 1-day momentum | meta | 63.09 | -36.91 | 48 | 29.2 | -23.49 | -0.50 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 63.02 | -36.98 | 623 | 38.8 | -35.22 | -3.38 | -41.62 | 436 |
| 44 | EMA 20/50 cross · 1h | trend | 61.50 | -38.50 | 185 | 10.8 | -24.56 | -5.02 | -27.76 | 116 |
| 45 | Hold BTC | benchmark | 60.69 | -39.31 | 7 | 14.3 | -42.34 | -4.41 | -49.83 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 60.27 | -39.73 | 790 | 25.9 | -35.94 | -5.28 | -39.48 | 613 |
| 47 | ROC + volume · 1h | momentum | 59.01 | -40.99 | 640 | 29.5 | -33.65 | -5.17 | -40.62 | 321 |
| 48 | Max aggression: 5-day momentum | meta | 58.04 | -41.96 | 38 | 34.2 | -58.04 | -2.23 | -67.77 | 24 |
| 49 | Triple EMA stack · 1h | trend | 57.61 | -42.39 | 251 | 15.1 | -27.53 | -5.35 | -30.71 | 161 |
| 50 | EMA 9/21 cross · 1h | trend | 56.58 | -43.42 | 407 | 15.2 | -29.27 | -4.98 | -34.78 | 277 |
| 51 | OBV trend · 1h | momentum | 55.45 | -44.55 | 479 | 20.3 | -39.82 | -8.17 | -41.05 | 225 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.79 | -7.55 | -59.56 | 624 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.41 | -8.65 | -58.27 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -34.08 | -98.95 | 5429 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.57 | -25.43 | -83.64 | 1353 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.35 | -36.18 | -92.35 | 2261 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.35 | -24.05 | -89.37 | 1806 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.59 | -27.05 | -88.59 | 2142 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.24 | -21.99 | -82.24 | 1739 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.48 | -36.59 | -97.48 | 3265 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.57 | -37.59 | -95.57 | 3234 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.64 | -29.87 | -91.64 | 2211 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.80 | -26.06 | -76.96 | 1481 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -48.33 | -99.71 | 6043 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.65 | -6.66 | -54.06 | 486 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.66 | -26.57 | -90.66 | 2370 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.18 | -31.33 | -93.18 | 2936 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -51.17 | -99.74 | 5753 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.93 | -32.60 | -91.98 | 2102 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.72 | -22.62 | -53.81 | 668 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.70 | -23.49 | -84.20 | 1898 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.73 | -9.44 | -59.49 | 1142 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.03 | -42.06 | -96.03 | 3077 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -41.61 | -5.33 | -44.60 | 211 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.30 | -5.64 | -49.76 | 483 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -48.86 | -99.16 | 4912 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.87 | -18.58 | -68.31 | 1229 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.14 | -32.83 | -93.20 | 2620 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.58 | -3.76 | -42.49 | 247 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.81 | -3.90 | -41.48 | 417 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.97 | -25.78 | -81.73 | 1566 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -52.38 | -99.72 | 6177 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.48 | -27.56 | -92.52 | 2422 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.38 | -22.19 | -86.42 | 1910 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.59 | -27.81 | -91.74 | 2088 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -44.08 | -98.36 | 3910 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.72 | -38.53 | -90.72 | 2238 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.56 | -22.68 | -65.72 | 816 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.84 | -15.95 | -63.79 | 1087 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.58 | -16.43 | -86.68 | 1790 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -42.71 | -98.24 | 4250 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -85.45 | -99.90 | 7839 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.26 | -4.35 | -42.06 | 185 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -35.96 | -4.45 | -44.18 | 240 |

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
