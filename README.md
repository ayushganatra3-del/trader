# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T17:55:05.000160+00:00 · 121822 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.13 (-24.86%)

Closed trades 397, win rate 40.1%, fees £9.57, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.01 | -0.05 |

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

Today: 31176 decisions in 3195 calls, $0.3944 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T17:55 | 5 / 12 / 13 | cash |  |
| Breezy | 2026-12-31T17:55 | 0 / 22 / 8 | cash |  |
| Boozy | 2026-12-31T17:55 | 3 / 23 / 4 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.03 | 21.03 | 0 | — | 7.46 | 2.54 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 116.72 | 16.72 | 54 | 42.6 | 17.72 | 3.71 | -4.02 | 16 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 107.25 | 7.25 | 42 | 54.8 | 5.52 | 0.95 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.37 | -0.21 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 11.47 | 3.30 | -3.77 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.47 | 0.47 | 0 | — | -0.32 | 0.09 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 10 | Copy: Insider buying | copy | 98.60 | -1.40 | 97 | 45.4 | 13.32 | 2.10 | -12.34 | 76 |
| 11 | Hold SPY | benchmark | 97.60 | -2.40 | 0 | — | -4.43 | -1.02 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Agent (rotation) | meta | 95.57 | -4.43 | 420 | 35.7 | 6.90 | 1.87 | -7.47 | 214 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.44 | -5.56 | 66 | 25.8 | -5.13 | -0.50 | -27.00 | 42 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.83 | -6.17 | 0 | — | -5.52 | -0.98 | -12.89 | 1 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.73 | -5.61 | -6.06 | 13 |
| 19 | Opening range 30m | breakout | 84.01 | -15.99 | 720 | 36.0 | -5.67 | -1.59 | -11.06 | 458 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.23 | -2.16 | -11.85 | 69 |
| 22 | Agent (aggressive) | meta | 80.38 | -19.62 | 184 | 42.4 | -3.65 | -1.09 | -7.31 | 90 |
| 23 | Daily: Bullish score | daily | 79.11 | -20.89 | 28 | 21.4 | -11.57 | -3.08 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 78.71 | -21.29 | 170 | 21.2 | -13.57 | -4.99 | -14.27 | 61 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 76.35 | -23.65 | 3 | 0.0 | -8.13 | -0.92 | -23.39 | 1 |
| 26 | Agent | meta | 75.13 | -24.86 | 397 | 40.1 | -16.94 | -3.54 | -19.01 | 205 |
| 27 | Parabolic SAR · 1h | trend | 73.35 | -26.65 | 348 | 29.9 | -20.52 | -3.41 | -26.56 | 199 |
| 28 | VWAP reversion · 1h | reversion | 72.18 | -27.82 | 269 | 40.1 | -21.35 | -3.82 | -22.60 | 130 |
| 29 | Opening range 15m | breakout | 71.77 | -28.23 | 930 | 33.8 | -15.02 | -4.09 | -16.40 | 603 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -17.27 | -2.86 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.93 | -31.07 | 396 | 23.2 | -25.08 | -4.21 | -30.08 | 279 |
| 32 | Volume breakout · 1h | breakout | 68.40 | -31.60 | 293 | 33.8 | -17.47 | -6.12 | -18.81 | 61 |
| 33 | Keltner breakout · 1h | breakout | 68.09 | -31.91 | 243 | 28.8 | -26.10 | -5.81 | -27.06 | 161 |
| 34 | RSI momentum · 1h | momentum | 65.66 | -34.34 | 298 | 22.1 | -27.84 | -5.32 | -30.99 | 174 |
| 35 | Supertrend · 1h | trend | 64.88 | -35.12 | 329 | 27.1 | -22.25 | -3.88 | -26.05 | 188 |
| 36 | Bollinger breakout · 1h | breakout | 64.35 | -35.65 | 339 | 28.0 | -24.39 | -4.66 | -26.58 | 202 |
| 37 | Ichimoku · 1h | trend | 63.67 | -36.33 | 177 | 16.9 | -18.25 | -4.24 | -24.01 | 94 |
| 38 | Hold BTC | benchmark | 63.44 | -36.56 | 7 | 14.3 | -36.13 | -3.50 | -49.18 | 1 |
| 39 | Donchian 55/20 · 1h | breakout | 63.03 | -36.97 | 158 | 15.8 | -28.07 | -6.50 | -29.43 | 99 |
| 40 | Connors RSI(2) · 1h | reversion | 62.86 | -37.13 | 391 | 37.9 | -19.32 | -10.35 | -19.39 | 138 |
| 41 | MACD zero-line · 1h | trend | 61.93 | -38.07 | 291 | 25.8 | -22.01 | -4.72 | -24.08 | 160 |
| 42 | Max aggression: 1-day momentum | meta | 60.91 | -39.09 | 53 | 30.2 | -31.02 | -0.99 | -55.29 | 36 |
| 43 | Donchian 20/10 · 1h | breakout | 60.80 | -39.20 | 298 | 23.5 | -26.02 | -4.88 | -26.74 | 185 |
| 44 | Stochastic reversion · 1h | reversion | 59.53 | -40.47 | 672 | 39.1 | -33.37 | -3.46 | -36.33 | 440 |
| 45 | EMA 20/50 cross · 1h | trend | 58.90 | -41.10 | 201 | 11.9 | -33.40 | -7.56 | -33.98 | 118 |
| 46 | Heikin-Ashi · 1h | trend | 58.67 | -41.33 | 849 | 26.7 | -37.31 | -5.76 | -38.17 | 593 |
| 47 | EMA 9/21 cross · 1h | trend | 56.65 | -43.35 | 441 | 17.5 | -23.98 | -4.43 | -28.34 | 244 |
| 48 | ROC + volume · 1h | momentum | 56.26 | -43.74 | 714 | 29.3 | -30.96 | -4.89 | -33.95 | 307 |
| 49 | Triple EMA stack · 1h | trend | 56.13 | -43.87 | 280 | 17.1 | -33.73 | -7.78 | -34.04 | 165 |
| 50 | Max aggression: 5-day momentum ⏸ | meta | 55.47 | -44.53 | 42 | 35.7 | -48.50 | -1.77 | -58.72 | 24 |
| 51 | OBV trend · 1h | momentum | 54.51 | -45.49 | 554 | 21.5 | -36.29 | -7.79 | -37.09 | 246 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.97 | -8.56 | -58.00 | 611 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.05 | -8.06 | -52.11 | 582 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.58 | -31.96 | -98.60 | 5276 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.76 | -25.38 | -82.90 | 1326 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.37 | -37.52 | -92.47 | 2235 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.30 | -22.90 | -88.36 | 1750 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.07 | -26.22 | -88.33 | 2129 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.80 | -23.18 | -82.80 | 1775 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.27 | -36.94 | -97.30 | 3185 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.60 | -37.35 | -95.60 | 3193 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.70 | -31.10 | -91.70 | 2267 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.22 | -28.14 | -79.41 | 1487 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.63 | -46.56 | -99.63 | 5955 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -40.02 | -5.55 | -44.53 | 469 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.89 | -25.87 | -90.13 | 2316 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.59 | -35.55 | -93.59 | 2979 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.93 | -99.68 | 5665 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.33 | -33.13 | -91.39 | 2071 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.03 | -23.41 | -54.03 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.59 | -23.91 | -83.61 | 1885 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.09 | -9.15 | -54.19 | 1109 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.51 | -42.35 | -95.52 | 2995 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -44.19 | -5.56 | -46.27 | 192 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.93 | -5.49 | -45.54 | 461 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -47.54 | -99.00 | 4833 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.27 | -19.46 | -68.39 | 1216 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.72 | -33.25 | -92.79 | 2583 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -33.32 | -3.62 | -39.51 | 400 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.17 | -4.75 | -44.10 | 229 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.63 | -25.01 | -80.35 | 1537 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -47.82 | -99.63 | 6056 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.61 | -28.54 | -92.61 | 2405 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.43 | -23.17 | -86.47 | 1931 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.15 | -27.93 | -91.21 | 2060 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.01 | -41.62 | -98.01 | 3846 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.77 | -35.48 | -89.99 | 2181 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.49 | -21.60 | -63.49 | 809 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.37 | -14.27 | -60.31 | 1055 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.13 | -16.22 | -86.13 | 1848 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.98 | -42.72 | -97.98 | 4222 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.76 | -99.89 | 7688 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.26 | -5.50 | -39.53 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -31.30 | -4.10 | -37.89 | 231 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T17:55 | Max aggression: 5-day momentum | sell | ETHU | 55.47 | -4.64 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-31T17:50 | ROC + volume · 1h | buy | TSLA | 6.29 | — | rebalance up |
| 2026-12-31T17:50 | ROC + volume · 1h | buy | BITX | 2.83 | — | rebalance up |
| 2026-12-31T17:50 | ROC + volume · 1h | sell | PLTR | 11.37 | -0.26 | stop-loss |
| 2026-12-31T17:45 | Agent (aggressive) | sell | TSLA | 40.01 | -0.35 | selected signal exited |
| 2026-12-31T17:45 | Agent | sell | TSLA | 14.93 | -0.13 | selected signal exited |
| 2026-12-31T17:45 | Stochastic reversion · 1h | buy | UPRO | 3.31 | — | entry |
| 2026-12-31T17:45 | Stochastic reversion · 1h | sell | AAPL | 3.31 | -0.03 | stop-loss |
| 2026-12-31T17:45 | VWAP reversion · 1h | buy | COIN | 18.08 | — | entry |
| 2026-12-31T17:35 | Stochastic reversion · 1h | buy | TQQQ | 1.71 | — | entry |
| 2026-12-31T17:35 | Stochastic reversion · 1h | buy | TECL | 3.73 | — | entry |
| 2026-12-31T17:35 | Stochastic reversion · 1h | sell | GOOGL | 5.44 | -0.07 | stop-loss |
| 2026-12-31T17:30 | Agent | buy | MSFT | 15.06 | — | following Stochastic reversion · 1h |
| 2026-12-31T17:30 | Stochastic reversion · 1h | buy | SPY | 2.07 | — | entry signal |
| 2026-12-31T17:30 | Stochastic reversion · 1h | buy | QQQ | 3.52 | — | entry signal |
| 2026-12-31T17:30 | Stochastic reversion · 1h | buy | MSFT | 3.52 | — | entry signal |
| 2026-12-31T17:30 | Bollinger breakout · 1h | buy | TSLA | 16.13 | — | entry signal |
| 2026-12-31T17:30 | OBV trend · 1h | buy | TSLA | 8.33 | — | entry signal |
| 2026-12-31T17:30 | OBV trend · 1h | sell | PLTR | 2.78 | -0.02 | rebalance down |
| 2026-12-31T17:30 | OBV trend · 1h | sell | BITX | 2.76 | 0.01 | rebalance down |
| 2026-12-31T17:30 | OBV trend · 1h | sell | AMZN | 2.79 | -0.01 | rebalance down |
| 2026-12-31T17:30 | ROC + volume · 1h | buy | TSLA | 7.85 | — | entry signal |
| 2026-12-31T17:30 | ROC + volume · 1h | buy | BITX | 11.30 | — | entry signal |
| 2026-12-31T17:30 | Trend pullback · 1h | buy | TSLA | 19.74 | — | entry signal |
| 2026-12-31T17:30 | Heikin-Ashi · 1h | buy | SQQQ | 14.64 | — | entry signal |
| 2026-12-31T17:30 | Heikin-Ashi · 1h | sell | MSTR | 14.52 | -0.16 | exit signal |
| 2026-12-31T17:30 | Ichimoku · 1h | sell | MSTR | 16.00 | -0.57 | exit signal |
| 2026-12-31T17:30 | Triple EMA stack · 1h | buy | TSLA | 14.12 | — | entry signal |
| 2026-12-31T17:30 | EMA 20/50 cross · 1h | buy | QQQ | 3.28 | — | rebalance up |
| 2026-12-31T17:30 | EMA 20/50 cross · 1h | sell | TQQQ | 7.38 | -0.09 | exit signal |
| 2026-12-31T17:25 | Agent (aggressive) | buy | TSLA | 40.36 | — | following Ichimoku, Z-score reversion |
| 2026-12-31T17:25 | Agent | buy | TSLA | 15.06 | — | following Ichimoku, Z-score reversion |
| 2026-12-31T17:25 | VWAP reversion · 1h | sell | COIN | 18.02 | -0.08 | target is flat |
| 2026-12-31T17:20 | EMA 20/50 cross · 1h | buy | TSLA | 3.79 | — | rebalance up |
| 2026-12-31T17:20 | EMA 20/50 cross · 1h | buy | SPY | 3.97 | — | rebalance up |
| 2026-12-31T17:20 | EMA 20/50 cross · 1h | buy | PLTR | 3.63 | — | rebalance up |
| 2026-12-31T17:20 | EMA 20/50 cross · 1h | buy | BTC-USD | 3.02 | — | rebalance up |
| 2026-12-31T17:20 | EMA 20/50 cross · 1h | buy | AMZN | 3.80 | — | rebalance up |
| 2026-12-31T17:20 | EMA 20/50 cross · 1h | sell | UPRO | 5.00 | -0.19 | stop-loss |
| 2026-12-31T17:15 | VWAP reversion · 1h | sell | SOXL | 18.00 | -0.86 | stop-loss |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
