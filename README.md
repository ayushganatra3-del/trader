# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-25T21:40:05.000131+00:00 · 113483 ticks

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

### Market regime (QQQ, 2026-12-24)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 20.14 · VIX 14.82 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.3, PLTR 6.0, SPY 5.8, QQQ 5.6, META 5.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 19293 decisions in 3861 calls, $0.2690 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-25T21:40 | 3 / 2 / 0 | ETH-USD 18%, BTC-USD 18% |  |
| Breezy | 2026-12-25T21:40 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-25T21:40 | 3 / 2 / 0 | ETH-USD 77% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | AMZN | 3.19 | +1.37% | 9 |
| CCI reversion | SOXL | 2.81 | +16.14% | 14 |
| Stochastic reversion | SOXL | 2.56 | +14.20% | 10 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| EMA 9/21 cross | ETHU | 2.40 | +17.10% | 7 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.79 | 20.79 | 0 | — | 8.61 | 2.74 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.89 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 1.19 | 0.36 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.95 | 3.95 | 315 | 36.5 | 13.76 | 3.86 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.62 | 3.62 | 91 | 45.1 | 21.02 | 2.78 | -12.34 | 69 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.85 | -0.39 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.10 | 2.10 | 0 | — | 0.74 | 0.29 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.30 | 0.30 | 39 | 28.2 | 4.60 | 1.18 | -3.82 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.63 | -0.37 | 0 | — | -2.75 | -0.48 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.86 | -3.14 | 250 | 35.6 | -5.12 | -4.16 | -7.14 | 40 |
| 13 | Agent (rotation) | meta | 96.58 | -3.42 | 405 | 37.0 | -1.19 | -0.21 | -8.90 | 244 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.45 | -4.55 | 0 | — | -5.67 | -0.98 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.05 | -4.95 | 62 | 27.4 | -8.83 | -1.04 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.83 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.75 | -13.25 | 114 | 27.2 | -3.83 | -0.97 | -12.40 | 63 |
| 20 | Opening range 30m | breakout | 84.51 | -15.48 | 683 | 36.3 | -6.57 | -1.81 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.23 | -18.77 | 176 | 42.0 | -2.89 | -0.80 | -8.49 | 85 |
| 23 | Daily: Bullish score | daily | 80.65 | -19.35 | 28 | 21.4 | -9.66 | -2.44 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 80.44 | -19.55 | 158 | 22.2 | -11.15 | -4.03 | -14.07 | 48 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.78 | -20.23 | 3 | 0.0 | -5.71 | -0.40 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 373 | 40.5 | -17.57 | -3.65 | -21.88 | 205 |
| 27 | Parabolic SAR · 1h | trend | 76.18 | -23.82 | 315 | 29.8 | -25.63 | -4.20 | -33.35 | 210 |
| 28 | Opening range 15m | breakout | 73.57 | -26.43 | 887 | 34.0 | -15.72 | -4.16 | -18.78 | 655 |
| 29 | VWAP reversion · 1h | reversion | 73.08 | -26.92 | 248 | 40.7 | -21.37 | -3.73 | -22.82 | 124 |
| 30 | Keltner breakout · 1h | breakout | 71.35 | -28.65 | 219 | 29.2 | -27.83 | -5.96 | -31.78 | 171 |
| 31 | Volume breakout · 1h | breakout | 70.98 | -29.02 | 284 | 34.5 | -17.42 | -6.75 | -17.42 | 69 |
| 32 | ADX DI cross · 1h | trend | 70.84 | -29.16 | 372 | 21.8 | -29.41 | -4.46 | -36.41 | 295 |
| 33 | Bollinger breakout · 1h | breakout | 69.78 | -30.22 | 303 | 29.7 | -22.51 | -4.25 | -32.17 | 206 |
| 34 | Ichimoku · 1h | trend | 69.48 | -30.52 | 155 | 16.1 | -20.23 | -4.61 | -23.81 | 104 |
| 35 | Daily: Momentum burst | daily | 69.19 | -30.81 | 51 | 31.4 | -30.11 | -3.62 | -37.58 | 35 |
| 36 | Connors RSI(2) · 1h | reversion | 68.74 | -31.26 | 343 | 39.9 | -15.30 | -7.14 | -15.58 | 105 |
| 37 | Donchian 55/20 · 1h | breakout | 67.78 | -32.22 | 137 | 13.1 | -26.01 | -6.28 | -27.56 | 99 |
| 38 | Supertrend · 1h | trend | 66.87 | -33.13 | 301 | 24.6 | -26.57 | -4.16 | -32.94 | 207 |
| 39 | Max aggression: 1-day momentum | meta | 66.62 | -33.38 | 49 | 30.6 | -19.11 | -0.25 | -55.29 | 36 |
| 40 | RSI momentum · 1h | momentum | 66.34 | -33.66 | 270 | 18.9 | -27.27 | -4.77 | -34.57 | 189 |
| 41 | Donchian 20/10 · 1h | breakout | 65.08 | -34.92 | 264 | 23.1 | -25.50 | -4.73 | -32.18 | 188 |
| 42 | MACD zero-line · 1h | trend | 64.96 | -35.04 | 276 | 27.2 | -24.14 | -4.70 | -28.36 | 173 |
| 43 | Hold BTC | benchmark | 64.13 | -35.87 | 7 | 14.3 | -38.12 | -3.71 | -49.74 | 1 |
| 44 | Max aggression: 5-day momentum | meta | 63.86 | -36.14 | 38 | 34.2 | -40.62 | -1.17 | -60.88 | 23 |
| 45 | Stochastic reversion · 1h | reversion | 63.48 | -36.52 | 634 | 39.7 | -31.06 | -2.85 | -39.24 | 432 |
| 46 | EMA 20/50 cross · 1h | trend | 61.98 | -38.02 | 185 | 10.8 | -23.74 | -4.84 | -28.01 | 115 |
| 47 | Heikin-Ashi · 1h | trend | 61.22 | -38.78 | 797 | 26.1 | -35.61 | -5.28 | -39.52 | 607 |
| 48 | ROC + volume · 1h | momentum | 60.94 | -39.06 | 653 | 30.2 | -30.65 | -4.58 | -39.73 | 336 |
| 49 | Triple EMA stack · 1h | trend | 58.66 | -41.34 | 252 | 15.5 | -27.11 | -5.24 | -31.43 | 166 |
| 50 | EMA 9/21 cross · 1h | trend | 57.82 | -42.18 | 408 | 15.4 | -25.71 | -4.25 | -32.89 | 271 |
| 51 | OBV trend · 1h | momentum | 56.04 | -43.96 | 484 | 20.9 | -38.14 | -7.71 | -40.70 | 226 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.52 | -7.86 | -60.18 | 627 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.16 | -7.87 | -56.25 | 592 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.80 | -32.17 | -98.80 | 5381 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.32 | -24.86 | -83.37 | 1339 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.12 | -36.02 | -92.13 | 2263 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.63 | -22.92 | -88.66 | 1805 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.29 | -26.22 | -88.30 | 2158 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.91 | -22.42 | -82.91 | 1793 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.18 | -35.40 | -97.19 | 3219 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.67 | -37.35 | -95.68 | 3287 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.75 | -30.48 | -91.76 | 2281 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.47 | -26.35 | -77.57 | 1497 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -45.49 | -99.68 | 5987 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -45.69 | -5.96 | -52.50 | 493 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.43 | -26.18 | -90.45 | 2399 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.40 | -33.14 | -93.40 | 2991 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.72 | -49.51 | -99.72 | 5736 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.32 | -31.39 | -91.34 | 2076 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.68 | -23.44 | -54.68 | 679 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.25 | -24.21 | -84.29 | 1945 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.42 | -9.34 | -59.72 | 1133 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.95 | -41.18 | -95.96 | 3108 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.12 | -3.02 | -34.01 | 199 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.46 | -5.31 | -48.24 | 476 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.10 | -46.35 | -99.10 | 4874 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.74 | -18.52 | -67.83 | 1253 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.12 | -32.84 | -93.13 | 2655 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.00 | -3.65 | -40.87 | 409 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.54 | -3.76 | -42.55 | 244 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.56 | -26.41 | -81.59 | 1616 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.70 | -49.08 | -99.70 | 6149 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.32 | -27.02 | -92.33 | 2375 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.10 | -21.80 | -86.12 | 1894 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.31 | -27.13 | -91.34 | 2068 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.26 | -42.07 | -98.26 | 3890 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.40 | -38.09 | -90.41 | 2240 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.94 | -22.94 | -65.05 | 838 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.86 | -15.65 | -63.62 | 1107 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.63 | -15.73 | -85.81 | 1767 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.15 | -41.04 | -98.15 | 4227 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -83.18 | -99.90 | 7839 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -29.66 | -3.74 | -41.91 | 180 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.42 | -5.13 | -46.59 | 247 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-25T21:35 | Stochastic reversion · 1h | buy | ETH-USD | 3.16 | — | rebalance up |
| 2026-12-25T21:35 | Stochastic reversion · 1h | sell | SOL-USD | 3.16 | -0.01 | rebalance down |
| 2026-12-25T21:30 | Stochastic reversion · 1h | buy | ETH-USD | 3.32 | — | entry |
| 2026-12-25T21:30 | Stochastic reversion · 1h | sell | BTC-USD | 3.17 | -0.00 | rebalance down |
| 2026-12-25T21:00 | Supertrend · 1h | sell | DOGE-USD | 2.83 | -0.09 | exit signal |
| 2026-12-25T20:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 17.13 | -0.27 | exit signal |
| 2026-12-25T20:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 2.75 | — | entry |
| 2026-12-25T20:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 3.38 | 0.08 | exit signal |
| 2026-12-25T19:00 | Stochastic reversion · 1h | buy | BTC-USD | 15.81 | — | entry signal |
| 2026-12-25T19:00 | Connors RSI(2) · 1h | sell | XRP-USD | 6.99 | -0.02 | exit signal |
| 2026-12-25T19:00 | Connors RSI(2) · 1h | sell | SOL-USD | 17.13 | -0.27 | exit signal |
| 2026-12-25T19:00 | Connors RSI(2) · 1h | sell | ETH-USD | 13.73 | -0.08 | exit signal |
| 2026-12-25T19:00 | Connors RSI(2) · 1h | sell | BTC-USD | 13.76 | -0.16 | exit signal |
| 2026-12-25T19:00 | Triple EMA stack · 1h | buy | ETH-USD | 2.79 | — | entry |
| 2026-12-25T19:00 | Triple EMA stack · 1h | sell | SOL-USD | 4.52 | 0.11 | exit signal |
| 2026-12-25T18:00 | OBV trend · 1h | sell | DOGE-USD | 2.77 | 0.01 | exit signal |
| 2026-12-25T17:00 | Stochastic reversion · 1h | buy | SOL-USD | 15.85 | — | entry signal |
| 2026-12-25T17:00 | Stochastic reversion · 1h | buy | DOGE-USD | 15.85 | — | entry signal |
| 2026-12-25T16:00 | OBV trend · 1h | buy | XRP-USD | 2.80 | — | entry |
| 2026-12-25T16:00 | OBV trend · 1h | sell | ETH-USD | 3.79 | 0.11 | exit signal |
| 2026-12-25T16:00 | Ichimoku · 1h | sell | XRP-USD | 5.81 | 0.09 | exit signal |
| 2026-12-25T16:00 | Ichimoku · 1h | sell | ETH-USD | 5.54 | -0.05 | exit signal |
| 2026-12-25T16:00 | Parabolic SAR · 1h | sell | DOGE-USD | 2.87 | -0.04 | exit signal |
| 2026-12-25T15:45 | Donchian 55/20 · 1h | sell | XRP-USD | 2.31 | -0.03 | stop-loss |
| 2026-12-25T15:10 | Connors RSI(2) · 1h | buy | XRP-USD | 3.43 | — | rebalance up |
| 2026-12-25T15:10 | Connors RSI(2) · 1h | sell | BTC-USD | 3.43 | -0.05 | rebalance down |
| 2026-12-25T15:10 | Donchian 55/20 · 1h | sell | BTC-USD | 4.13 | -0.12 | stop-loss |
| 2026-12-25T15:00 | Connors RSI(2) · 1h | buy | XRP-USD | 3.59 | — | entry signal |
| 2026-12-25T15:00 | Connors RSI(2) · 1h | buy | ETH-USD | 13.81 | — | entry signal |
| 2026-12-25T15:00 | Ichimoku · 1h | sell | DOGE-USD | 5.72 | -0.09 | exit signal |
| 2026-12-25T15:00 | Parabolic SAR · 1h | sell | ETH-USD | 4.02 | 0.01 | exit signal |
| 2026-12-25T14:50 | Donchian 55/20 · 1h | buy | XRP-USD | 2.34 | — | entry |
| 2026-12-25T14:50 | Donchian 55/20 · 1h | sell | ETH-USD | 2.34 | -0.06 | stop-loss |
| 2026-12-25T14:50 | Donchian 20/10 · 1h | sell | SOL-USD | 3.18 | -0.08 | stop-loss |
| 2026-12-25T14:50 | Donchian 20/10 · 1h | sell | ETH-USD | 3.18 | -0.09 | stop-loss |
| 2026-12-25T14:50 | ROC + volume · 1h | sell | BTC-USD | 3.34 | -0.05 | stop-loss |
| 2026-12-25T14:40 | Keltner breakout · 1h | sell | ETH-USD | 4.36 | -0.11 | stop-loss |
| 2026-12-25T14:00 | Connors RSI(2) · 1h | buy | SOL-USD | 17.40 | — | entry signal |
| 2026-12-25T14:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 17.40 | — | entry signal |
| 2026-12-25T14:00 | Connors RSI(2) · 1h | buy | BTC-USD | 17.40 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
