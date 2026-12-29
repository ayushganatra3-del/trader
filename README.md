# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-29T17:08:05.000125+00:00 · 118929 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.94 (-24.06%)

Closed trades 381, win rate 40.2%, fees £9.31, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.19 | -0.03 |
| PLTR | 15.14 | -0.06 |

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

Today: 27111 decisions in 3060 calls, $0.3466 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-29T17:08 | 3 / 13 / 13 | cash |  |
| Breezy | 2026-12-29T17:08 | 0 / 24 / 5 | cash |  |
| Boozy | 2026-12-29T17:08 | 3 / 20 / 6 | ETHU 59% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.95 | 20.95 | 0 | — | 8.27 | 2.90 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.63 | 3.20 | -4.02 | 16 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.60 | -0.13 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 12.21 | 3.50 | -3.77 | 197 |
| 6 | Copy: Insider buying | copy | 101.23 | 1.23 | 95 | 46.3 | 16.34 | 2.52 | -12.34 | 74 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.09 | 1.09 | 0 | — | 1.29 | 0.40 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.11 | 1.08 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.21 | -0.79 | 0 | — | -4.51 | -0.98 | -10.85 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 259 | 34.7 | -5.48 | -5.11 | -6.43 | 36 |
| 13 | Agent (rotation) | meta | 95.46 | -4.54 | 412 | 36.4 | 7.07 | 1.92 | -7.47 | 205 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.02 | -4.98 | 0 | — | -6.39 | -1.14 | -13.58 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.76 | -8.24 | 64 | 26.6 | -10.79 | -1.35 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.31 | -15.69 | 119 | 26.1 | -6.04 | -1.58 | -11.85 | 62 |
| 20 | Opening range 30m | breakout | 83.24 | -16.76 | 715 | 35.9 | -8.95 | -2.56 | -11.06 | 482 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.50 | -19.50 | 181 | 42.0 | -2.32 | -0.66 | -7.24 | 86 |
| 23 | Daily: Bullish score | daily | 79.94 | -20.06 | 28 | 21.4 | -11.31 | -3.05 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.20 | -20.80 | 161 | 21.7 | -13.44 | -4.69 | -13.98 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.92 | -21.08 | 3 | 0.0 | -10.86 | -1.15 | -27.46 | 1 |
| 26 | Agent | meta | 75.94 | -24.06 | 381 | 40.2 | -16.04 | -3.34 | -19.41 | 189 |
| 27 | Parabolic SAR · 1h | trend | 74.21 | -25.79 | 337 | 29.7 | -19.93 | -3.29 | -26.62 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.73 | -27.27 | 254 | 40.9 | -22.11 | -3.92 | -22.82 | 129 |
| 29 | Opening range 15m | breakout | 71.82 | -28.18 | 920 | 33.9 | -18.02 | -4.90 | -18.79 | 628 |
| 30 | Keltner breakout · 1h | breakout | 69.75 | -30.25 | 231 | 28.6 | -25.08 | -5.49 | -27.65 | 159 |
| 31 | ADX DI cross · 1h | trend | 69.46 | -30.54 | 380 | 22.4 | -26.38 | -4.09 | -33.02 | 284 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.89 | -6.79 | -21.16 | 62 |
| 33 | Ichimoku · 1h | trend | 68.39 | -31.61 | 165 | 16.4 | -15.24 | -3.78 | -19.26 | 91 |
| 34 | Daily: Momentum burst | daily | 67.46 | -32.54 | 52 | 30.8 | -32.66 | -4.36 | -37.58 | 31 |
| 35 | Bollinger breakout · 1h | breakout | 67.37 | -32.63 | 323 | 28.2 | -23.38 | -4.47 | -29.26 | 202 |
| 36 | Donchian 55/20 · 1h | breakout | 66.41 | -33.59 | 145 | 12.4 | -24.89 | -5.96 | -25.81 | 95 |
| 37 | Supertrend · 1h | trend | 65.13 | -34.87 | 312 | 25.0 | -26.41 | -4.32 | -30.16 | 200 |
| 38 | RSI momentum · 1h | momentum | 64.75 | -35.25 | 278 | 19.8 | -25.48 | -4.68 | -30.32 | 169 |
| 39 | Connors RSI(2) · 1h | reversion | 64.63 | -35.37 | 370 | 38.6 | -16.54 | -9.20 | -16.73 | 121 |
| 40 | MACD zero-line · 1h | trend | 63.19 | -36.81 | 284 | 26.4 | -24.56 | -5.07 | -26.69 | 166 |
| 41 | Donchian 20/10 · 1h | breakout | 63.03 | -36.97 | 282 | 23.0 | -25.11 | -4.69 | -28.75 | 183 |
| 42 | Hold BTC | benchmark | 61.86 | -38.14 | 7 | 14.3 | -40.53 | -4.12 | -49.74 | 1 |
| 43 | Max aggression: 1-day momentum | meta | 61.21 | -38.79 | 51 | 29.4 | -30.55 | -0.97 | -55.29 | 35 |
| 44 | Stochastic reversion · 1h | reversion | 61.06 | -38.94 | 651 | 39.6 | -36.20 | -3.49 | -41.10 | 436 |
| 45 | EMA 20/50 cross · 1h | trend | 60.79 | -39.21 | 190 | 11.1 | -22.28 | -4.98 | -24.46 | 107 |
| 46 | Heikin-Ashi · 1h | trend | 59.27 | -40.73 | 831 | 26.6 | -36.85 | -5.56 | -38.15 | 609 |
| 47 | ROC + volume · 1h | momentum | 59.25 | -40.75 | 694 | 29.7 | -31.29 | -4.86 | -37.25 | 310 |
| 48 | Max aggression: 5-day momentum | meta | 58.28 | -41.72 | 39 | 35.9 | -45.63 | -1.53 | -60.88 | 23 |
| 49 | Triple EMA stack · 1h | trend | 57.37 | -42.63 | 264 | 15.9 | -28.77 | -6.48 | -31.17 | 154 |
| 50 | EMA 9/21 cross · 1h | trend | 56.35 | -43.65 | 421 | 15.9 | -24.53 | -4.10 | -29.83 | 258 |
| 51 | OBV trend · 1h | momentum | 54.77 | -45.23 | 517 | 21.1 | -34.31 | -7.67 | -35.50 | 223 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.56 | -8.50 | -59.27 | 611 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.00 | -8.18 | -55.86 | 590 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.63 | -31.93 | -98.63 | 5315 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.53 | -25.92 | -83.70 | 1333 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.26 | -37.67 | -92.26 | 2219 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.36 | -23.09 | -88.42 | 1753 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.13 | -26.58 | -88.14 | 2111 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.40 | -21.97 | -81.44 | 1740 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.22 | -36.76 | -97.22 | 3168 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.44 | -37.59 | -95.44 | 3194 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.38 | -31.31 | -91.38 | 2256 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.61 | -27.59 | -78.71 | 1463 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -46.57 | -99.66 | 6013 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -39.76 | -5.37 | -45.71 | 460 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.12 | -26.33 | -90.13 | 2318 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -34.80 | -93.11 | 2957 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.71 | -99.69 | 5638 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.19 | -32.65 | -91.21 | 2060 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.59 | -23.20 | -53.61 | 642 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.72 | -24.02 | -83.75 | 1902 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.29 | -9.37 | -56.28 | 1127 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.47 | -42.10 | -95.48 | 2975 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.91 | -3.94 | -38.20 | 202 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.02 | -5.49 | -47.86 | 463 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -47.56 | -99.03 | 4822 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -66.65 | -18.54 | -66.71 | 1208 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.75 | -33.55 | -92.75 | 2582 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.83 | -3.99 | -39.97 | 396 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -5.09 | -47.81 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.47 | -26.37 | -80.47 | 1541 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.82 | -99.65 | 6059 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.58 | -28.45 | -92.58 | 2384 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.93 | -23.48 | -86.99 | 1929 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.62 | -28.19 | -91.64 | 2053 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.13 | -41.93 | -98.13 | 3856 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.28 | -39.37 | -90.35 | 2203 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.28 | -21.81 | -63.28 | 805 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.27 | -15.09 | -60.51 | 1059 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.84 | -16.12 | -85.92 | 1767 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.09 | -42.43 | -98.09 | 4192 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.88 | -98.32 | -99.88 | 7691 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.31 | -4.94 | -42.52 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.86 | -4.68 | -43.76 | 248 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-29T17:00 | Supertrend · 1h | sell | ETH-USD | 3.76 | -0.10 | exit signal |
| 2026-12-29T16:40 | Agent | buy | PLTR | 15.20 | — | following CCI reversion, Stochastic reversion, Williams %R |
| 2026-12-29T16:30 | VWAP reversion · 1h | sell | SQQQ | 18.22 | 0.04 | exit signal |
| 2026-12-29T16:30 | Connors RSI(2) · 1h | buy | UPRO | 16.18 | — | entry signal |
| 2026-12-29T16:30 | Connors RSI(2) · 1h | buy | SPY | 16.18 | — | entry signal |
| 2026-12-29T16:30 | Connors RSI(2) · 1h | buy | META | 16.18 | — | entry signal |
| 2026-12-29T16:30 | Donchian 20/10 · 1h | buy | SOL-USD | 4.81 | — | rebalance up |
| 2026-12-29T16:30 | Donchian 20/10 · 1h | buy | BITX | 4.05 | — | rebalance up |
| 2026-12-29T16:30 | Donchian 20/10 · 1h | sell | GOOGL | 6.28 | 0.02 | exit signal |
| 2026-12-29T16:30 | Donchian 20/10 · 1h | sell | COIN | 5.39 | 0.07 | exit signal |
| 2026-12-29T16:30 | OBV trend · 1h | sell | COIN | 4.21 | -0.03 | exit signal |
| 2026-12-29T16:30 | RSI momentum · 1h | sell | GOOGL | 3.30 | 0.10 | exit signal |
| 2026-12-29T16:30 | ROC + volume · 1h | buy | PLTR | 7.44 | — | rebalance up |
| 2026-12-29T16:30 | ROC + volume · 1h | sell | UPRO | 7.42 | -0.03 | exit signal |
| 2026-12-29T16:30 | ROC + volume · 1h | sell | TQQQ | 7.45 | 0.01 | exit signal |
| 2026-12-29T16:30 | ROC + volume · 1h | sell | TECL | 7.45 | 0.02 | exit signal |
| 2026-12-29T16:30 | ROC + volume · 1h | sell | NVDA | 7.40 | -0.06 | exit signal |
| 2026-12-29T16:30 | ROC + volume · 1h | sell | MSTR | 7.36 | -0.11 | exit signal |
| 2026-12-29T16:30 | ROC + volume · 1h | sell | ETHU | 7.43 | -0.05 | exit signal |
| 2026-12-29T16:30 | ROC + volume · 1h | sell | BITX | 7.39 | -0.16 | exit signal |
| 2026-12-29T16:30 | Trend pullback · 1h | buy | AMZN | 5.81 | — | entry signal |
| 2026-12-29T16:30 | Heikin-Ashi · 1h | sell | TECL | 14.81 | -0.06 | exit signal |
| 2026-12-29T16:30 | Heikin-Ashi · 1h | sell | NVDA | 14.74 | -0.11 | exit signal |
| 2026-12-29T16:30 | Supertrend · 1h | sell | GOOGL | 2.59 | 0.08 | exit signal |
| 2026-12-29T16:30 | Triple EMA stack · 1h | buy | IWM | 3.10 | — | rebalance up |
| 2026-12-29T16:30 | Triple EMA stack · 1h | sell | GOOGL | 3.51 | 0.04 | exit signal |
| 2026-12-29T16:30 | EMA 9/21 cross · 1h | sell | GOOGL | 2.52 | 0.07 | exit signal |
| 2026-12-29T16:15 | Agent | sell | TECL | 15.16 | -0.05 | selected signal exited |
| 2026-12-29T16:15 | Donchian 55/20 · 1h | sell | MSTR | 5.93 | -0.15 | stop-loss |
| 2026-12-29T16:15 | Donchian 20/10 · 1h | sell | MSTR | 6.24 | -0.20 | stop-loss |
| 2026-12-29T16:15 | OBV trend · 1h | sell | MSTR | 3.29 | -0.08 | stop-loss |
| 2026-12-29T16:15 | EMA 20/50 cross · 1h | sell | MSTR | 5.01 | -0.13 | stop-loss |
| 2026-12-29T16:15 | Opening range 30m | sell | META | 20.77 | -0.08 | exit signal |
| 2026-12-29T16:15 | Opening range 15m | sell | META | 17.92 | -0.07 | exit signal |
| 2026-12-29T16:05 | Trend pullback · 1h | buy | TQQQ | 9.83 | — | rebalance up |
| 2026-12-29T16:05 | Trend pullback · 1h | sell | GOOGL | 15.64 | -0.27 | stop-loss |
| 2026-12-29T16:00 | Agent | buy | TECL | 15.21 | — | following MFI reversion |
| 2026-12-29T15:45 | Agent (aggressive) | buy | AMZN | 40.29 | — | following CCI reversion |
| 2026-12-29T15:45 | Agent | buy | AMZN | 15.22 | — | following CCI reversion |
| 2026-12-29T15:35 | OBV trend · 1h | buy | COIN | 4.23 | — | entry |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
