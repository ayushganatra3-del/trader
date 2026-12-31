# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T16:55:05.000135+00:00 · 121762 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.31 (-24.69%)

Closed trades 396, win rate 40.2%, fees £9.55, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, KYMR 12%, PRLD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 23.05 · VIX 16.82 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 25800 decisions in 3015 calls, $0.3313 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T16:55 | 1 / 11 / 18 | cash |  |
| Breezy | 2026-12-31T16:55 | 0 / 20 / 10 | cash |  |
| Boozy | 2026-12-31T16:55 | 5 / 18 / 7 | COIN 65% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| Stochastic reversion · 1h | MSFT | 2.08 | +2.67% | 3 |
| Bollinger reversion | ETHU | 1.98 | +2.81% | 10 |
| RSI(14) reversion | ETHU | 1.94 | +3.33% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.13 | 21.13 | 0 | — | 7.32 | 2.61 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 115.86 | 15.86 | 54 | 42.6 | 18.10 | 3.78 | -4.02 | 16 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.46 | 6.46 | 42 | 54.8 | 4.83 | 0.86 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.04 | -0.21 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 11.47 | 3.30 | -3.77 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.39 | 0.39 | 0 | — | -0.32 | 0.09 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 10 | Copy: Insider buying | copy | 98.84 | -1.16 | 97 | 45.4 | 13.74 | 2.16 | -12.34 | 76 |
| 11 | Hold SPY | benchmark | 97.76 | -2.24 | 0 | — | -4.44 | -0.97 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Agent (rotation) | meta | 95.33 | -4.67 | 420 | 35.7 | 6.67 | 1.82 | -7.47 | 214 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.75 | -6.25 | 66 | 25.8 | -5.75 | -0.59 | -27.00 | 42 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.69 | -6.31 | 0 | — | -5.58 | -0.99 | -12.89 | 1 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.73 | -5.61 | -6.06 | 13 |
| 19 | Opening range 30m | breakout | 83.86 | -16.14 | 720 | 36.0 | -5.82 | -1.64 | -11.06 | 458 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.06 | -2.11 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 79.19 | -20.81 | 28 | 21.4 | -11.55 | -3.04 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 78.89 | -21.11 | 170 | 21.2 | -13.13 | -4.83 | -14.06 | 59 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 76.50 | -23.50 | 3 | 0.0 | -8.28 | -0.89 | -23.39 | 1 |
| 26 | Agent | meta | 75.31 | -24.69 | 396 | 40.2 | -17.15 | -3.59 | -19.37 | 202 |
| 27 | Parabolic SAR · 1h | trend | 73.85 | -26.15 | 348 | 29.9 | -19.86 | -3.30 | -26.56 | 199 |
| 28 | VWAP reversion · 1h | reversion | 72.61 | -27.39 | 267 | 40.4 | -22.07 | -3.98 | -22.60 | 131 |
| 29 | Opening range 15m | breakout | 71.64 | -28.36 | 930 | 33.8 | -15.16 | -4.14 | -16.40 | 603 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -18.08 | -2.86 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.81 | -31.18 | 396 | 23.2 | -26.45 | -4.46 | -30.96 | 279 |
| 32 | Volume breakout · 1h | breakout | 68.44 | -31.56 | 293 | 33.8 | -17.36 | -6.08 | -18.74 | 61 |
| 33 | Keltner breakout · 1h | breakout | 68.16 | -31.84 | 243 | 28.8 | -26.81 | -6.03 | -27.98 | 163 |
| 34 | RSI momentum · 1h | momentum | 65.86 | -34.14 | 297 | 21.9 | -26.68 | -4.96 | -30.09 | 176 |
| 35 | Supertrend · 1h | trend | 65.07 | -34.93 | 328 | 26.8 | -21.92 | -3.82 | -26.05 | 188 |
| 36 | Bollinger breakout · 1h | breakout | 64.55 | -35.45 | 339 | 28.0 | -26.24 | -5.08 | -28.67 | 207 |
| 37 | Ichimoku · 1h | trend | 63.72 | -36.28 | 176 | 17.0 | -18.17 | -4.24 | -23.95 | 94 |
| 38 | Hold BTC | benchmark | 63.38 | -36.62 | 7 | 14.3 | -36.58 | -3.50 | -49.18 | 1 |
| 39 | Donchian 55/20 · 1h | breakout | 63.20 | -36.80 | 158 | 15.8 | -28.12 | -6.53 | -29.26 | 100 |
| 40 | Connors RSI(2) · 1h | reversion | 62.98 | -37.02 | 391 | 37.9 | -19.07 | -10.39 | -19.14 | 137 |
| 41 | MACD zero-line · 1h | trend | 61.81 | -38.19 | 291 | 25.8 | -22.26 | -4.78 | -24.08 | 160 |
| 42 | Max aggression: 1-day momentum | meta | 60.91 | -39.09 | 53 | 30.2 | -30.97 | -0.99 | -55.29 | 36 |
| 43 | Donchian 20/10 · 1h | breakout | 60.86 | -39.14 | 298 | 23.5 | -25.74 | -4.82 | -26.61 | 185 |
| 44 | Stochastic reversion · 1h | reversion | 59.81 | -40.19 | 670 | 39.3 | -33.13 | -3.44 | -36.42 | 434 |
| 45 | EMA 20/50 cross · 1h | trend | 58.98 | -41.02 | 199 | 12.1 | -27.90 | -6.40 | -28.17 | 117 |
| 46 | Heikin-Ashi · 1h | trend | 58.60 | -41.40 | 848 | 26.8 | -36.13 | -5.50 | -37.87 | 595 |
| 47 | EMA 9/21 cross · 1h | trend | 56.71 | -43.29 | 441 | 17.5 | -23.68 | -4.36 | -28.34 | 243 |
| 48 | ROC + volume · 1h | momentum | 56.50 | -43.50 | 713 | 29.3 | -31.03 | -4.92 | -33.95 | 307 |
| 49 | Triple EMA stack · 1h | trend | 56.39 | -43.61 | 280 | 17.1 | -33.76 | -7.83 | -34.24 | 164 |
| 50 | Max aggression: 5-day momentum | meta | 56.04 | -43.96 | 41 | 36.6 | -47.95 | -1.73 | -58.72 | 24 |
| 51 | OBV trend · 1h | momentum | 54.70 | -45.30 | 554 | 21.5 | -35.90 | -7.93 | -36.73 | 245 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.27 | -8.02 | -56.43 | 616 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.87 | -8.40 | -52.95 | 584 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.60 | -31.96 | -98.61 | 5274 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.76 | -25.36 | -82.92 | 1326 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.47 | -37.62 | -92.53 | 2249 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.13 | -22.92 | -88.46 | 1767 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.09 | -26.23 | -88.33 | 2132 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.81 | -23.18 | -82.81 | 1774 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.25 | -36.97 | -97.30 | 3196 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.65 | -37.29 | -95.65 | 3210 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.49 | -30.70 | -91.52 | 2260 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.21 | -28.10 | -79.41 | 1486 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.63 | -46.43 | -99.63 | 5953 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -39.23 | -5.39 | -44.55 | 471 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.89 | -25.84 | -90.13 | 2321 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.61 | -35.51 | -93.61 | 2984 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.78 | -99.68 | 5644 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.38 | -33.08 | -91.45 | 2077 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.03 | -23.41 | -54.03 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.35 | -23.79 | -83.59 | 1890 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.63 | -8.97 | -53.76 | 1112 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.53 | -42.29 | -95.53 | 2997 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.33 | -4.45 | -39.40 | 211 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.57 | -5.45 | -45.54 | 461 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.99 | -47.47 | -99.00 | 4851 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.23 | -19.43 | -68.49 | 1219 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.71 | -33.22 | -92.79 | 2587 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.22 | -4.03 | -39.68 | 398 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.03 | -4.73 | -44.10 | 229 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.65 | -25.06 | -80.33 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -47.63 | -99.63 | 6065 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.59 | -28.50 | -92.59 | 2407 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.28 | -23.04 | -86.35 | 1918 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.12 | -27.91 | -91.19 | 2073 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.99 | -41.45 | -97.99 | 3848 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.57 | -35.42 | -89.91 | 2195 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.39 | -21.63 | -63.39 | 809 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.37 | -14.33 | -60.31 | 1055 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.03 | -16.17 | -86.03 | 1857 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.98 | -42.61 | -97.98 | 4233 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.18 | -99.89 | 7684 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.25 | -5.50 | -39.51 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.41 | -4.67 | -41.58 | 242 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T16:55 | Agent | sell | MSFT | 14.99 | -0.17 | selected signal exited |
| 2026-12-31T16:55 | Stochastic reversion · 1h | sell | MSFT | 4.01 | -0.04 | stop-loss |
| 2026-12-31T16:45 | Agent | sell | ETHU | 14.81 | -0.33 | selected signal exited |
| 2026-12-31T16:45 | Keltner breakout · 1h | sell | BITX | 16.75 | -0.84 | stop-loss |
| 2026-12-31T16:45 | Bollinger breakout · 1h | sell | BITX | 15.97 | -0.80 | stop-loss |
| 2026-12-31T16:45 | Donchian 55/20 · 1h | sell | BITX | 12.65 | -0.54 | stop-loss |
| 2026-12-31T16:45 | Donchian 20/10 · 1h | sell | BITX | 15.20 | -0.51 | stop-loss |
| 2026-12-31T16:45 | ROC + volume · 1h | sell | BITX | 14.11 | -0.62 | stop-loss |
| 2026-12-31T16:45 | Parabolic SAR · 1h | sell | BITX | 18.43 | -0.82 | stop-loss |
| 2026-12-31T16:40 | Donchian 20/10 · 1h | buy | MSTR | 3.04 | — | rebalance up |
| 2026-12-31T16:35 | ROC + volume · 1h | buy | MSTR | 2.84 | — | rebalance up |
| 2026-12-31T16:30 | Connors RSI(2) · 1h | buy | QQQ | 15.75 | — | entry signal |
| 2026-12-31T16:30 | Connors RSI(2) · 1h | buy | AMZN | 15.75 | — | entry signal |
| 2026-12-31T16:30 | Bollinger breakout · 1h | sell | ETHU | 15.90 | -0.86 | stop-loss |
| 2026-12-31T16:30 | Donchian 55/20 · 1h | buy | MSTR | 3.25 | — | rebalance up |
| 2026-12-31T16:30 | Donchian 55/20 · 1h | sell | ETHU | 12.62 | -0.58 | stop-loss |
| 2026-12-31T16:30 | Donchian 20/10 · 1h | buy | SQQQ | 4.39 | — | rebalance up |
| 2026-12-31T16:30 | Donchian 20/10 · 1h | buy | PLTR | 4.96 | — | rebalance up |
| 2026-12-31T16:30 | Donchian 20/10 · 1h | buy | BITX | 3.10 | — | rebalance up |
| 2026-12-31T16:30 | Donchian 20/10 · 1h | sell | ETHU | 12.00 | -0.56 | stop-loss |
| 2026-12-31T16:30 | OBV trend · 1h | buy | PLTR | 4.54 | — | rebalance up |
| 2026-12-31T16:30 | OBV trend · 1h | buy | MSTR | 4.55 | — | rebalance up |
| 2026-12-31T16:30 | OBV trend · 1h | buy | BITX | 4.60 | — | rebalance up |
| 2026-12-31T16:30 | OBV trend · 1h | buy | AMZN | 4.53 | — | rebalance up |
| 2026-12-31T16:30 | OBV trend · 1h | sell | TSLA | 9.20 | -0.10 | exit signal |
| 2026-12-31T16:30 | OBV trend · 1h | sell | ETHU | 9.02 | -0.43 | stop-loss |
| 2026-12-31T16:30 | ROC + volume · 1h | buy | BITX | 3.11 | — | rebalance up |
| 2026-12-31T16:30 | ROC + volume · 1h | sell | ETHU | 10.99 | -0.64 | stop-loss |
| 2026-12-31T16:30 | Trend pullback · 1h | sell | TSLA | 19.54 | -0.11 | exit signal |
| 2026-12-31T16:30 | Heikin-Ashi · 1h | buy | MSTR | 14.68 | — | entry signal |
| 2026-12-31T16:30 | Ichimoku · 1h | sell | ETHU | 15.65 | -0.91 | stop-loss |
| 2026-12-31T16:30 | Ichimoku · 1h | sell | BITX | 15.77 | -0.80 | exit signal |
| 2026-12-31T16:30 | ADX DI cross · 1h | sell | MSFT | 17.16 | -0.10 | exit signal |
| 2026-12-31T16:30 | Parabolic SAR · 1h | buy | ETHU | 4.04 | — | rebalance up |
| 2026-12-31T16:30 | Parabolic SAR · 1h | buy | BITX | 3.94 | — | rebalance up |
| 2026-12-31T16:30 | Parabolic SAR · 1h | sell | PLTR | 15.05 | -0.17 | exit signal |
| 2026-12-31T16:30 | Supertrend · 1h | buy | SQQQ | 3.98 | — | rebalance up |
| 2026-12-31T16:30 | Supertrend · 1h | buy | PLTR | 4.47 | — | rebalance up |
| 2026-12-31T16:30 | Supertrend · 1h | buy | MSTR | 4.18 | — | rebalance up |
| 2026-12-31T16:30 | Supertrend · 1h | buy | ETHU | 4.25 | — | rebalance up |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
