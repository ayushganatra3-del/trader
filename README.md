# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-29T16:39:05.000118+00:00 · 118900 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.01 (-23.99%)

Closed trades 381, win rate 40.2%, fees £9.30, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.20 | -0.01 |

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

Today: 24537 decisions in 2973 calls, $0.3165 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-29T16:39 | 4 / 13 / 13 | cash |  |
| Breezy | 2026-12-29T16:39 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-29T16:39 | 2 / 23 / 5 | MSTR 61% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.02 | 21.02 | 0 | — | 8.21 | 2.92 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 13.22 | 2.90 | -4.02 | 17 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.61 | -0.13 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 12.21 | 3.50 | -3.77 | 197 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.88 | 1.88 | 0 | — | 2.08 | 0.55 | -11.14 | 1 |
| 7 | Copy: Insider buying | copy | 101.28 | 1.28 | 95 | 46.3 | 16.34 | 2.52 | -12.34 | 74 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.08 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.24 | -0.76 | 0 | — | -4.56 | -0.98 | -10.85 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 259 | 34.7 | -5.48 | -5.11 | -6.43 | 36 |
| 13 | Agent (rotation) | meta | 95.46 | -4.54 | 412 | 36.4 | 2.49 | 0.79 | -8.90 | 213 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.02 | -4.98 | 0 | — | -6.39 | -1.14 | -13.58 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.93 | -8.07 | 64 | 26.6 | -10.64 | -1.33 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.31 | -15.69 | 119 | 26.1 | -6.04 | -1.58 | -11.85 | 62 |
| 20 | Opening range 30m | breakout | 83.28 | -16.72 | 715 | 35.9 | -8.90 | -2.54 | -11.06 | 482 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.55 | -19.45 | 181 | 42.0 | -2.26 | -0.64 | -7.24 | 86 |
| 23 | Daily: Bullish score | daily | 80.03 | -19.96 | 28 | 21.4 | -11.19 | -3.02 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.35 | -20.65 | 161 | 21.7 | -13.28 | -4.64 | -13.98 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.74 | -21.25 | 3 | 0.0 | -10.98 | -1.17 | -27.46 | 1 |
| 26 | Agent | meta | 76.01 | -23.99 | 381 | 40.2 | -15.95 | -3.32 | -19.41 | 188 |
| 27 | Parabolic SAR · 1h | trend | 74.35 | -25.65 | 337 | 29.7 | -19.78 | -3.26 | -26.62 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.72 | -27.28 | 254 | 40.9 | -22.11 | -3.92 | -22.82 | 129 |
| 29 | Opening range 15m | breakout | 71.86 | -28.14 | 920 | 33.9 | -18.00 | -4.89 | -18.81 | 628 |
| 30 | Keltner breakout · 1h | breakout | 69.80 | -30.20 | 231 | 28.6 | -25.76 | -5.61 | -27.75 | 159 |
| 31 | ADX DI cross · 1h | trend | 69.52 | -30.48 | 380 | 22.4 | -26.31 | -4.08 | -33.02 | 284 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.89 | -6.79 | -21.16 | 62 |
| 33 | Ichimoku · 1h | trend | 68.52 | -31.48 | 165 | 16.4 | -15.08 | -3.74 | -19.26 | 91 |
| 34 | Bollinger breakout · 1h | breakout | 67.45 | -32.55 | 323 | 28.2 | -23.36 | -4.46 | -29.32 | 202 |
| 35 | Daily: Momentum burst | daily | 67.42 | -32.58 | 52 | 30.8 | -32.39 | -4.37 | -37.58 | 31 |
| 36 | Donchian 55/20 · 1h | breakout | 66.48 | -33.52 | 145 | 12.4 | -24.76 | -5.93 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.18 | -34.82 | 311 | 25.1 | -26.33 | -4.31 | -30.16 | 200 |
| 38 | RSI momentum · 1h | momentum | 64.79 | -35.21 | 278 | 19.8 | -25.42 | -4.66 | -30.32 | 169 |
| 39 | Connors RSI(2) · 1h | reversion | 64.67 | -35.33 | 370 | 38.6 | -16.49 | -9.18 | -16.73 | 121 |
| 40 | MACD zero-line · 1h | trend | 63.19 | -36.81 | 284 | 26.4 | -24.71 | -5.07 | -26.84 | 166 |
| 41 | Donchian 20/10 · 1h | breakout | 63.08 | -36.92 | 282 | 23.0 | -25.03 | -4.67 | -28.75 | 183 |
| 42 | Hold BTC | benchmark | 61.87 | -38.13 | 7 | 14.3 | -40.42 | -4.12 | -49.74 | 1 |
| 43 | Max aggression: 1-day momentum | meta | 61.31 | -38.69 | 51 | 29.4 | -30.43 | -0.96 | -55.29 | 35 |
| 44 | Stochastic reversion · 1h | reversion | 61.03 | -38.97 | 651 | 39.6 | -34.56 | -3.35 | -40.07 | 438 |
| 45 | EMA 20/50 cross · 1h | trend | 60.84 | -39.16 | 190 | 11.1 | -22.22 | -4.96 | -24.46 | 107 |
| 46 | ROC + volume · 1h | momentum | 59.28 | -40.72 | 694 | 29.7 | -31.46 | -4.88 | -37.43 | 311 |
| 47 | Heikin-Ashi · 1h | trend | 59.27 | -40.73 | 831 | 26.6 | -36.83 | -5.56 | -38.14 | 609 |
| 48 | Max aggression: 5-day momentum | meta | 58.15 | -41.85 | 39 | 35.9 | -45.75 | -1.54 | -60.88 | 23 |
| 49 | Triple EMA stack · 1h | trend | 57.42 | -42.58 | 264 | 15.9 | -28.69 | -6.46 | -31.17 | 154 |
| 50 | EMA 9/21 cross · 1h | trend | 56.39 | -43.61 | 421 | 15.9 | -24.55 | -4.09 | -29.92 | 258 |
| 51 | OBV trend · 1h | momentum | 54.86 | -45.14 | 517 | 21.1 | -34.14 | -7.63 | -35.42 | 222 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.66 | -8.53 | -59.26 | 610 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.01 | -8.18 | -55.86 | 590 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.61 | -31.94 | -98.62 | 5315 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.57 | -25.98 | -83.70 | 1334 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.32 | -37.74 | -92.32 | 2219 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.36 | -23.09 | -88.41 | 1753 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.18 | -26.63 | -88.18 | 2113 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.36 | -21.96 | -81.40 | 1738 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.20 | -36.74 | -97.22 | 3179 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.47 | -37.72 | -95.47 | 3196 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.42 | -31.48 | -91.42 | 2259 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.75 | -27.83 | -78.75 | 1467 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -46.54 | -99.66 | 6013 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -39.76 | -5.37 | -45.71 | 460 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.06 | -26.34 | -90.11 | 2325 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -34.80 | -93.11 | 2957 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.69 | -99.69 | 5630 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.18 | -32.63 | -91.20 | 2059 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.58 | -23.19 | -53.60 | 642 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.63 | -24.08 | -83.78 | 1907 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.61 | -9.43 | -56.28 | 1130 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.48 | -42.19 | -95.48 | 2976 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.44 | -3.54 | -39.96 | 204 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.99 | -5.49 | -47.86 | 463 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -47.54 | -99.03 | 4830 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -66.78 | -18.61 | -66.85 | 1216 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.68 | -33.55 | -92.74 | 2591 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.92 | -4.01 | -39.97 | 396 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -5.09 | -47.81 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.36 | -26.37 | -80.46 | 1546 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.80 | -99.65 | 6061 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.61 | -28.44 | -92.61 | 2383 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.90 | -23.48 | -86.96 | 1928 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.61 | -28.18 | -91.64 | 2055 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.12 | -41.87 | -98.12 | 3861 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.33 | -39.36 | -90.34 | 2202 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.22 | -21.84 | -63.32 | 807 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.38 | -15.13 | -60.49 | 1060 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.82 | -16.09 | -85.87 | 1765 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.08 | -42.40 | -98.09 | 4199 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -97.49 | -99.89 | 7699 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.39 | -4.95 | -42.52 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.29 | -4.77 | -43.68 | 248 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-29T15:30 | Connors RSI(2) · 1h | buy | GOOGL | 16.20 | — | entry signal |
| 2026-12-29T15:30 | Bollinger breakout · 1h | buy | PLTR | 16.87 | — | entry signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
