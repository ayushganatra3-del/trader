# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T20:45:05.000122+00:00 · 112005 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.58 (-23.42%)

Closed trades 373, win rate 40.5%, fees £9.17, max drawdown -26.28%.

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

Best bullish scores: AMZN 6.5, TSLA 6.2, PLTR 5.9, QQQ 5.6, META 5.2, AMD 4.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 34179 decisions in 3690 calls, $0.4331 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T20:45 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-24T20:45 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-24T20:45 | 3 / 2 / 0 | ETH-USD 70% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.76 | 20.76 | 0 | — | 8.61 | 2.77 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 1.19 | 0.37 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.94 | 3.94 | 315 | 36.5 | 13.76 | 3.89 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.59 | 3.59 | 91 | 45.1 | 18.21 | 2.46 | -13.58 | 70 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.85 | -0.40 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.07 | 2.07 | 0 | — | 0.74 | 0.29 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.29 | 0.29 | 39 | 28.2 | 4.60 | 1.19 | -3.82 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.60 | -0.40 | 0 | — | -2.75 | -0.48 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.84 | -3.16 | 250 | 35.6 | -4.53 | -3.69 | -7.14 | 39 |
| 13 | Agent (rotation) | meta | 96.58 | -3.42 | 405 | 37.0 | -1.73 | -0.35 | -9.40 | 251 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.42 | -4.58 | 0 | — | -5.67 | -0.98 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.02 | -4.98 | 62 | 27.4 | -8.83 | -1.05 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.73 | -13.27 | 114 | 27.2 | -3.83 | -0.97 | -12.40 | 63 |
| 20 | Opening range 30m | breakout | 84.49 | -15.51 | 683 | 36.3 | -6.57 | -1.82 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.23 | -18.77 | 176 | 42.0 | -3.06 | -0.87 | -8.49 | 86 |
| 23 | Daily: Bullish score | daily | 80.62 | -19.38 | 28 | 21.4 | -9.66 | -2.46 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 80.42 | -19.58 | 158 | 22.2 | -11.83 | -4.42 | -14.07 | 43 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.75 | -20.25 | 3 | 0.0 | -5.71 | -0.41 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 373 | 40.5 | -17.18 | -3.58 | -21.58 | 205 |
| 27 | Parabolic SAR · 1h | trend | 76.24 | -23.76 | 310 | 30.0 | -26.17 | -4.34 | -33.35 | 207 |
| 28 | Opening range 15m | breakout | 73.55 | -26.45 | 887 | 34.0 | -15.72 | -4.19 | -18.78 | 655 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -21.54 | -3.80 | -22.82 | 124 |
| 30 | Keltner breakout · 1h | breakout | 71.62 | -28.38 | 216 | 29.6 | -27.46 | -5.90 | -31.52 | 168 |
| 31 | Volume breakout · 1h | breakout | 70.97 | -29.03 | 284 | 34.5 | -17.40 | -6.80 | -17.40 | 69 |
| 32 | ADX DI cross · 1h | trend | 70.82 | -29.18 | 372 | 21.8 | -30.90 | -4.78 | -36.98 | 300 |
| 33 | Bollinger breakout · 1h | breakout | 69.90 | -30.10 | 301 | 29.9 | -22.59 | -4.31 | -32.17 | 205 |
| 34 | Ichimoku · 1h | trend | 69.52 | -30.48 | 152 | 15.8 | -21.15 | -4.90 | -23.96 | 105 |
| 35 | Daily: Momentum burst | daily | 69.18 | -30.82 | 51 | 31.4 | -30.09 | -3.64 | -37.58 | 34 |
| 36 | Connors RSI(2) · 1h | reversion | 69.07 | -30.93 | 333 | 40.5 | -14.82 | -7.07 | -15.43 | 100 |
| 37 | Donchian 55/20 · 1h | breakout | 67.98 | -32.02 | 134 | 13.4 | -25.55 | -6.20 | -27.56 | 95 |
| 38 | Supertrend · 1h | trend | 66.66 | -33.34 | 300 | 24.7 | -28.31 | -4.48 | -33.76 | 210 |
| 39 | Max aggression: 1-day momentum | meta | 66.60 | -33.40 | 49 | 30.6 | -19.03 | -0.25 | -55.29 | 35 |
| 40 | RSI momentum · 1h | momentum | 66.14 | -33.86 | 270 | 18.9 | -27.60 | -4.90 | -34.57 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.04 | -34.96 | 262 | 23.3 | -25.43 | -4.74 | -32.18 | 186 |
| 42 | MACD zero-line · 1h | trend | 64.96 | -35.04 | 276 | 27.2 | -24.27 | -4.77 | -28.36 | 173 |
| 43 | Max aggression: 5-day momentum | meta | 63.84 | -36.16 | 38 | 34.2 | -51.96 | -1.73 | -67.08 | 24 |
| 44 | Stochastic reversion · 1h | reversion | 63.11 | -36.89 | 633 | 39.7 | -32.67 | -3.08 | -39.46 | 432 |
| 45 | Hold BTC | benchmark | 62.12 | -37.88 | 7 | 14.3 | -40.61 | -4.11 | -49.74 | 1 |
| 46 | EMA 20/50 cross · 1h | trend | 61.83 | -38.17 | 185 | 10.8 | -24.32 | -4.98 | -28.43 | 118 |
| 47 | Heikin-Ashi · 1h | trend | 61.23 | -38.77 | 795 | 26.2 | -35.61 | -5.31 | -40.18 | 604 |
| 48 | ROC + volume · 1h | momentum | 60.88 | -39.12 | 650 | 30.0 | -30.63 | -4.62 | -39.73 | 336 |
| 49 | Triple EMA stack · 1h | trend | 58.44 | -41.56 | 251 | 15.1 | -27.59 | -5.42 | -31.48 | 165 |
| 50 | EMA 9/21 cross · 1h | trend | 57.56 | -42.44 | 407 | 15.2 | -27.80 | -4.68 | -34.56 | 277 |
| 51 | OBV trend · 1h | momentum | 55.73 | -44.27 | 482 | 20.5 | -38.68 | -7.98 | -40.70 | 227 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.67 | -7.95 | -60.77 | 638 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.79 | -8.37 | -57.07 | 589 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.85 | -33.81 | -98.87 | 5384 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.18 | -24.99 | -83.46 | 1338 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -91.94 | -36.55 | -91.94 | 2247 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.77 | -23.56 | -88.92 | 1803 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.38 | -27.12 | -88.39 | 2148 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.88 | -22.66 | -82.90 | 1771 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.22 | -36.94 | -97.22 | 3216 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.63 | -38.76 | -95.63 | 3261 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.01 | -32.34 | -92.01 | 2281 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.45 | -26.98 | -77.45 | 1490 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -50.06 | -99.71 | 6009 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.33 | -6.13 | -53.23 | 491 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.41 | -26.71 | -90.41 | 2385 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.53 | -33.73 | -93.53 | 2989 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.73 | -53.32 | -99.73 | 5722 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.46 | -32.81 | -91.46 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.05 | -23.46 | -54.05 | 670 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.93 | -24.25 | -84.07 | 1928 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.74 | -9.47 | -60.45 | 1133 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.98 | -43.38 | -95.98 | 3089 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.54 | -3.71 | -36.58 | 191 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.59 | -5.38 | -48.49 | 476 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -51.03 | -99.15 | 4887 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.65 | -18.74 | -67.81 | 1244 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.14 | -33.92 | -93.14 | 2642 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.91 | -3.66 | -40.87 | 413 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.64 | -3.80 | -42.55 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.40 | -26.79 | -81.51 | 1602 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -55.31 | -99.72 | 6166 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.37 | -27.85 | -92.41 | 2385 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.28 | -22.35 | -86.31 | 1907 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.54 | -28.26 | -91.57 | 2080 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -46.04 | -98.36 | 3903 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.44 | -39.74 | -90.44 | 2238 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.76 | -23.25 | -65.28 | 827 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.48 | -15.66 | -63.75 | 1091 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.59 | -16.55 | -86.64 | 1800 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -44.44 | -98.23 | 4245 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -100.11 | -99.90 | 7828 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -30.70 | -3.96 | -41.91 | 184 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.37 | -5.35 | -46.89 | 256 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-24T20:20 | Connors RSI(2) · 1h | buy | XRP-USD | 3.44 | — | rebalance up |
| 2026-12-24T20:20 | Connors RSI(2) · 1h | sell | ETH-USD | 3.44 | -0.04 | rebalance down |
| 2026-12-24T20:05 | Connors RSI(2) · 1h | buy | XRP-USD | 3.43 | — | rebalance up |
| 2026-12-24T20:05 | Connors RSI(2) · 1h | sell | SOL-USD | 3.43 | -0.04 | rebalance down |
| 2026-12-24T20:05 | Donchian 55/20 · 1h | sell | XRP-USD | 6.66 | -0.17 | stop-loss |
| 2026-12-24T20:00 | Connors RSI(2) · 1h | buy | XRP-USD | 3.58 | — | entry signal |
| 2026-12-24T20:00 | Connors RSI(2) · 1h | buy | BTC-USD | 13.79 | — | entry signal |
| 2026-12-24T20:00 | Donchian 20/10 · 1h | sell | SOL-USD | 3.00 | -0.12 | exit signal |
| 2026-12-24T20:00 | Supertrend · 1h | sell | ETH-USD | 3.80 | -0.08 | exit signal |
| 2026-12-24T20:00 | Supertrend · 1h | sell | DOGE-USD | 3.55 | -0.11 | exit signal |
| 2026-12-24T19:00 | Connors RSI(2) · 1h | buy | SOL-USD | 17.37 | — | entry signal |
| 2026-12-24T19:00 | Connors RSI(2) · 1h | buy | ETH-USD | 17.37 | — | entry signal |
| 2026-12-24T19:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 17.37 | — | entry signal |
| 2026-12-24T19:00 | Volume breakout · 1h | sell | XRP-USD | 6.42 | -0.11 | exit signal |
| 2026-12-24T19:00 | Volume breakout · 1h | sell | BTC-USD | 6.36 | -0.09 | exit signal |
| 2026-12-24T19:00 | Donchian 20/10 · 1h | sell | ETH-USD | 3.01 | -0.11 | exit signal |
| 2026-12-24T19:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 3.01 | -0.11 | exit signal |
| 2026-12-24T19:00 | ROC + volume · 1h | buy | XRP-USD | 2.77 | — | entry signal |
| 2026-12-24T19:00 | ROC + volume · 1h | buy | BTC-USD | 2.77 | — | entry signal |
| 2026-12-24T19:00 | Heikin-Ashi · 1h | sell | BTC-USD | 2.62 | 0.00 | exit signal |
| 2026-12-24T19:00 | Ichimoku · 1h | sell | ETH-USD | 5.69 | -0.10 | exit signal |
| 2026-12-24T19:00 | Ichimoku · 1h | sell | DOGE-USD | 5.71 | -0.08 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | XRP-USD | 4.76 | 0.03 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | SOL-USD | 4.71 | -0.04 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | DOGE-USD | 4.69 | -0.07 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | BTC-USD | 4.76 | 0.01 | exit signal |
| 2026-12-24T18:55 | Volume breakout · 1h | sell | SOL-USD | 6.35 | -0.18 | stop-loss |
| 2026-12-24T18:45 | ROC + volume · 1h | sell | XRP-USD | 2.50 | 0.01 | stop-loss |
| 2026-12-24T18:45 | ROC + volume · 1h | sell | ETH-USD | 2.49 | -0.05 | stop-loss |
| 2026-12-24T18:40 | Agent (rotation) | sell | XRP-USD | 8.12 | 0.13 | selected signal exited |
| 2026-12-24T18:40 | Squeeze breakout · 1h | sell | XRP-USD | 21.59 | 0.22 | stop-loss |
| 2026-12-24T18:40 | Keltner breakout · 1h | sell | XRP-USD | 4.14 | 0.04 | stop-loss |
| 2026-12-24T18:40 | Bollinger breakout · 1h | sell | XRP-USD | 3.82 | 0.03 | stop-loss |
| 2026-12-24T18:40 | ROC + volume · 1h | sell | BTC-USD | 2.51 | 0.00 | stop-loss |
| 2026-12-24T18:35 | Volume breakout · 1h | sell | DOGE-USD | 6.39 | -0.14 | stop-loss |
| 2026-12-24T18:25 | Bollinger breakout · 1h | sell | DOGE-USD | 4.06 | -0.05 | stop-loss |
| 2026-12-24T18:20 | Agent (rotation) | sell | BTC-USD | 8.12 | 0.13 | selected signal exited |
| 2026-12-24T18:20 | Squeeze breakout · 1h | sell | BTC-USD | 17.36 | 0.27 | stop-loss |
| 2026-12-24T18:20 | Keltner breakout · 1h | sell | BTC-USD | 4.18 | 0.03 | stop-loss |
| 2026-12-24T18:20 | Bollinger breakout · 1h | sell | BTC-USD | 3.85 | 0.07 | stop-loss |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
