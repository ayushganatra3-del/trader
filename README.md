# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-29T15:40:05.000119+00:00 · 118842 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.08 (-23.93%)

Closed trades 380, win rate 40.3%, fees £9.28, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-29 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, PRLD 12%, DMRA 12%, TEAM 12%, CMCT 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-28)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.02 · VIX 15.43 · last follow-through day 2026-11-11

Best bullish scores: META 6.6, AMZN 6.1, PLTR 6.0, SPY 5.8, TSLA 5.4, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 19302 decisions in 2799 calls, $0.2552 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-29T15:40 | 8 / 21 / 2 | cash |  |
| Breezy | 2026-12-29T15:40 | 0 / 29 / 2 | cash |  |
| Boozy | 2026-12-29T15:40 | 8 / 21 / 2 | COIN 72% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | AMZN | 2.46 | +0.84% | 6 |
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| CCI reversion | PLTR | 2.03 | +0.68% | 7 |
| Stochastic reversion | PLTR | 2.00 | +1.46% | 7 |
| Williams %R | PLTR | 1.97 | +0.77% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.72 | 20.72 | 0 | — | 7.94 | 2.85 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.49 | 2.49 | -4.30 | 18 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.52 | -0.13 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 12.21 | 3.50 | -3.77 | 197 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.83 | 1.83 | 0 | — | 2.08 | 0.55 | -11.14 | 1 |
| 7 | Copy: Insider buying | copy | 101.83 | 1.83 | 95 | 46.3 | 17.10 | 2.63 | -12.34 | 74 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.08 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.34 | -0.66 | 0 | — | -4.44 | -0.94 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 259 | 34.7 | -5.42 | -5.07 | -6.43 | 36 |
| 13 | Agent (rotation) | meta | 95.46 | -4.54 | 412 | 36.4 | 2.63 | 0.83 | -8.90 | 219 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.09 | -4.91 | 0 | — | -6.23 | -1.11 | -13.58 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.70 | -7.30 | 64 | 26.6 | -9.84 | -1.21 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.31 | -15.69 | 119 | 26.1 | -6.04 | -1.58 | -11.85 | 62 |
| 20 | Opening range 30m | breakout | 83.43 | -16.57 | 714 | 36.0 | -8.72 | -2.49 | -11.06 | 482 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.58 | -19.42 | 181 | 42.0 | -2.21 | -0.63 | -7.24 | 85 |
| 23 | Daily: Bullish score | daily | 80.21 | -19.79 | 28 | 21.4 | -11.05 | -2.94 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.75 | -20.25 | 160 | 21.9 | -12.77 | -4.45 | -13.98 | 56 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.13 | -20.87 | 3 | 0.0 | -10.59 | -1.11 | -27.46 | 1 |
| 26 | Agent | meta | 76.08 | -23.93 | 380 | 40.3 | -15.93 | -3.31 | -19.41 | 187 |
| 27 | Parabolic SAR · 1h | trend | 74.54 | -25.46 | 337 | 29.7 | -19.54 | -3.22 | -26.62 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.66 | -27.34 | 253 | 40.7 | -22.16 | -3.93 | -22.82 | 129 |
| 29 | Opening range 15m | breakout | 71.99 | -28.01 | 919 | 33.9 | -17.84 | -4.84 | -18.81 | 628 |
| 30 | Keltner breakout · 1h | breakout | 69.79 | -30.21 | 231 | 28.6 | -24.30 | -5.26 | -26.46 | 160 |
| 31 | ADX DI cross · 1h | trend | 69.73 | -30.27 | 380 | 22.4 | -26.04 | -3.82 | -33.88 | 284 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.89 | -6.79 | -21.16 | 62 |
| 33 | Ichimoku · 1h | trend | 68.82 | -31.18 | 165 | 16.4 | -14.68 | -3.63 | -19.26 | 91 |
| 34 | Daily: Momentum burst | daily | 67.83 | -32.17 | 52 | 30.8 | -32.04 | -4.30 | -37.58 | 31 |
| 35 | Bollinger breakout · 1h | breakout | 67.50 | -32.50 | 323 | 28.2 | -23.07 | -4.41 | -29.13 | 202 |
| 36 | Donchian 55/20 · 1h | breakout | 66.74 | -33.26 | 144 | 12.5 | -24.36 | -5.82 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.40 | -34.60 | 310 | 24.8 | -29.35 | -4.77 | -33.45 | 204 |
| 38 | RSI momentum · 1h | momentum | 65.02 | -34.98 | 277 | 19.5 | -25.07 | -4.59 | -30.29 | 169 |
| 39 | Connors RSI(2) · 1h | reversion | 64.79 | -35.21 | 370 | 38.6 | -16.35 | -9.13 | -16.75 | 119 |
| 40 | Donchian 20/10 · 1h | breakout | 63.38 | -36.62 | 279 | 22.6 | -24.54 | -4.57 | -28.69 | 183 |
| 41 | MACD zero-line · 1h | trend | 63.19 | -36.81 | 284 | 26.4 | -25.29 | -5.15 | -27.41 | 169 |
| 42 | Max aggression: 1-day momentum | meta | 62.57 | -37.43 | 51 | 29.4 | -28.98 | -0.87 | -55.29 | 35 |
| 43 | Hold BTC | benchmark | 62.10 | -37.90 | 7 | 14.3 | -40.02 | -4.09 | -49.74 | 1 |
| 44 | Stochastic reversion · 1h | reversion | 61.14 | -38.86 | 651 | 39.6 | -35.54 | -3.40 | -41.11 | 439 |
| 45 | EMA 20/50 cross · 1h | trend | 61.11 | -38.89 | 189 | 11.1 | -21.80 | -4.85 | -24.45 | 107 |
| 46 | ROC + volume · 1h | momentum | 59.80 | -40.20 | 687 | 29.7 | -31.10 | -4.83 | -37.61 | 311 |
| 47 | Heikin-Ashi · 1h | trend | 59.46 | -40.55 | 829 | 26.7 | -36.34 | -5.47 | -37.87 | 610 |
| 48 | Max aggression: 5-day momentum | meta | 59.04 | -40.95 | 39 | 35.9 | -44.89 | -1.48 | -60.88 | 23 |
| 49 | Triple EMA stack · 1h | trend | 57.71 | -42.29 | 263 | 15.6 | -28.26 | -6.35 | -31.12 | 154 |
| 50 | EMA 9/21 cross · 1h | trend | 56.60 | -43.40 | 420 | 15.7 | -23.95 | -3.99 | -29.70 | 258 |
| 51 | OBV trend · 1h | momentum | 55.19 | -44.81 | 515 | 21.2 | -33.75 | -7.49 | -35.41 | 225 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.15 | -8.41 | -59.34 | 614 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.76 | -8.12 | -55.61 | 590 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.59 | -31.88 | -98.60 | 5343 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.65 | -26.10 | -83.68 | 1335 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.36 | -37.58 | -92.38 | 2226 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.38 | -23.09 | -88.42 | 1755 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.22 | -26.67 | -88.24 | 2114 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.29 | -21.99 | -81.38 | 1736 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.20 | -36.67 | -97.24 | 3189 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.43 | -37.61 | -95.45 | 3194 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.46 | -31.73 | -91.47 | 2261 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.72 | -27.90 | -78.79 | 1469 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -46.37 | -99.66 | 6008 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -39.55 | -5.34 | -45.71 | 460 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.03 | -26.33 | -90.09 | 2328 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.08 | -34.75 | -93.10 | 2949 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.51 | -99.68 | 5631 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.20 | -32.64 | -91.25 | 2069 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.60 | -23.17 | -53.60 | 642 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.71 | -24.09 | -83.79 | 1904 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.26 | -9.36 | -56.15 | 1130 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.49 | -42.25 | -95.50 | 2977 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.25 | -3.72 | -42.08 | 197 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.70 | -5.44 | -47.86 | 463 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -47.40 | -99.03 | 4826 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -66.88 | -18.60 | -67.12 | 1222 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.69 | -33.53 | -92.74 | 2594 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.12 | -4.04 | -40.20 | 397 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.04 | -5.07 | -47.81 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.37 | -26.36 | -80.45 | 1548 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.71 | -99.65 | 6067 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.52 | -28.37 | -92.56 | 2380 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.89 | -23.47 | -86.92 | 1923 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.58 | -28.08 | -91.64 | 2061 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.11 | -41.71 | -98.12 | 3860 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.33 | -39.34 | -90.36 | 2217 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.52 | -21.81 | -63.52 | 809 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.60 | -15.20 | -60.63 | 1062 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.64 | -16.07 | -85.84 | 1760 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.07 | -42.23 | -98.08 | 4195 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.88 | -96.62 | -99.89 | 7699 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.30 | -4.94 | -42.52 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.56 | -5.64 | -47.42 | 255 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-29T15:35 | OBV trend · 1h | buy | COIN | 4.23 | — | entry |
| 2026-12-29T15:30 | Connors RSI(2) · 1h | buy | GOOGL | 16.20 | — | entry signal |
| 2026-12-29T15:30 | Bollinger breakout · 1h | buy | PLTR | 16.87 | — | entry signal |
| 2026-12-29T15:30 | OBV trend · 1h | buy | TQQQ | 4.59 | — | entry |
| 2026-12-29T15:30 | OBV trend · 1h | buy | TECL | 4.59 | — | entry |
| 2026-12-29T15:30 | OBV trend · 1h | sell | SOXL | 3.06 | -0.00 | exit signal |
| 2026-12-29T15:30 | OBV trend · 1h | sell | IWM | 4.99 | -0.01 | exit signal |
| 2026-12-29T15:30 | OBV trend · 1h | sell | GOOGL | 4.95 | -0.06 | exit signal |
| 2026-12-29T15:30 | OBV trend · 1h | sell | COIN | 1.51 | -0.01 | exit signal |
| 2026-12-29T15:30 | ROC + volume · 1h | buy | PLTR | 7.40 | — | entry signal |
| 2026-12-29T15:30 | ROC + volume · 1h | buy | NVDA | 7.46 | — | entry signal |
| 2026-12-29T15:30 | ROC + volume · 1h | buy | MSTR | 7.46 | — | entry signal |
| 2026-12-29T15:30 | ROC + volume · 1h | sell | COIN | 7.45 | -0.05 | exit signal |
| 2026-12-29T15:30 | ROC + volume · 1h | sell | AMZN | 7.45 | 0.00 | exit signal |
| 2026-12-29T15:30 | Trend pullback · 1h | buy | TQQQ | 6.09 | — | entry signal |
| 2026-12-29T15:30 | Trend pullback · 1h | sell | META | 6.09 | -0.05 | rebalance down |
| 2026-12-29T15:30 | Heikin-Ashi · 1h | buy | TECL | 8.24 | — | rebalance up |
| 2026-12-29T15:30 | Heikin-Ashi · 1h | buy | NVDA | 8.22 | — | rebalance up |
| 2026-12-29T15:30 | Heikin-Ashi · 1h | sell | UPRO | 6.59 | -0.04 | exit signal |
| 2026-12-29T15:30 | Heikin-Ashi · 1h | sell | TQQQ | 6.64 | 0.00 | exit signal |
| 2026-12-29T15:30 | Heikin-Ashi · 1h | sell | SPY | 6.61 | -0.02 | exit signal |
| 2026-12-29T15:30 | Heikin-Ashi · 1h | sell | SOXL | 6.51 | -0.12 | exit signal |
| 2026-12-29T15:30 | Heikin-Ashi · 1h | sell | QQQ | 6.63 | -0.01 | exit signal |
| 2026-12-29T15:30 | ADX DI cross · 1h | buy | TSLA | 7.74 | — | entry signal |
| 2026-12-29T15:30 | ADX DI cross · 1h | buy | PLTR | 7.74 | — | entry signal |
| 2026-12-29T15:30 | ADX DI cross · 1h | sell | TNA | 7.65 | -0.14 | exit signal |
| 2026-12-29T15:30 | ADX DI cross · 1h | sell | META | 7.63 | 0.35 | exit signal |
| 2026-12-29T15:30 | ADX DI cross · 1h | sell | GOOGL | 6.71 | -0.06 | exit signal |
| 2026-12-29T15:30 | Parabolic SAR · 1h | buy | PLTR | 18.65 | — | entry signal |
| 2026-12-29T15:30 | Parabolic SAR · 1h | buy | NVDA | 7.78 | — | rebalance up |
| 2026-12-29T15:30 | Parabolic SAR · 1h | buy | MSFT | 8.02 | — | rebalance up |
| 2026-12-29T15:30 | Parabolic SAR · 1h | sell | UPRO | 10.68 | 0.13 | exit signal |
| 2026-12-29T15:30 | Parabolic SAR · 1h | sell | SPY | 10.68 | 0.02 | exit signal |
| 2026-12-29T15:30 | Parabolic SAR · 1h | sell | BITX | 10.41 | 0.15 | exit signal |
| 2026-12-29T15:30 | Parabolic SAR · 1h | sell | AMZN | 10.62 | -0.08 | exit signal |
| 2026-12-29T15:30 | Opening range 30m | buy | PLTR | 20.85 | — | entry signal |
| 2026-12-29T15:30 | Opening range 15m | buy | PLTR | 17.99 | — | entry signal |
| 2026-12-29T15:25 | Donchian 55/20 · 1h | sell | IWM | 6.04 | -0.03 | stop-loss |
| 2026-12-29T15:25 | Donchian 20/10 · 1h | buy | SPY | 3.20 | — | rebalance up |
| 2026-12-29T15:25 | Donchian 20/10 · 1h | buy | PLTR | 3.17 | — | rebalance up |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
