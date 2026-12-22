# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T19:00:05.000142+00:00 · 109056 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.58 (-23.42%)

Closed trades 368, win rate 40.2%, fees £9.09, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-22 | NNI 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12%, JUSH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 36987 decisions in 3384 calls, $0.4619 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T19:00 | 10 / 12 / 8 | cash |  |
| Breezy | 2026-12-22T19:00 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-22T19:00 | 7 / 22 / 1 | ETHU 79% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 2.66 | +12.17% | 10 |
| MFI reversion | BITX | 2.58 | +12.65% | 5 |
| Z-score reversion | NVDA | 2.31 | +2.99% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.77 | 19.77 | 0 | — | 7.58 | 2.55 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.86 | 4.86 | 38 | 55.3 | 2.93 | 0.61 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.13 | -0.14 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.86 | 3.66 | -4.07 | 219 |
| 6 | Copy: Insider buying | copy | 102.79 | 2.79 | 90 | 45.6 | 17.05 | 2.33 | -13.58 | 68 |
| 7 | Three white soldiers · 1h | momentum | 101.52 | 1.52 | 37 | 29.7 | 5.87 | 1.49 | -3.43 | 20 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.24 | 0.24 | 0 | — | 0.48 | 0.24 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.03 | -1.97 | 0 | — | -5.14 | -1.09 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.54 | -4.46 | 236 | 34.7 | -4.62 | -3.21 | -6.78 | 38 |
| 13 | Agent (rotation) | meta | 95.33 | -4.67 | 395 | 35.4 | -3.05 | -0.70 | -9.40 | 246 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 93.77 | -6.23 | 0 | — | -6.88 | -1.23 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.68 | -8.32 | 60 | 25.0 | -12.71 | -1.69 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.27 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.13 | -15.87 | 107 | 22.4 | -7.28 | -2.08 | -12.68 | 55 |
| 20 | Opening range 30m | breakout | 83.89 | -16.11 | 666 | 35.9 | -8.22 | -2.36 | -10.11 | 496 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.02 | -1.27 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.32 | -18.68 | 172 | 41.9 | -3.66 | -0.88 | -10.59 | 83 |
| 23 | Trend pullback · 1h | trend | 80.54 | -19.46 | 150 | 20.7 | -12.57 | -4.93 | -13.00 | 33 |
| 24 | Daily: Bullish score | daily | 80.23 | -19.77 | 28 | 21.4 | -13.02 | -3.36 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.18 | -21.82 | 3 | 0.0 | -11.78 | -1.09 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 368 | 40.2 | -17.79 | -3.68 | -22.60 | 192 |
| 27 | Opening range 15m | breakout | 74.29 | -25.71 | 860 | 34.0 | -17.31 | -4.61 | -18.32 | 650 |
| 28 | Parabolic SAR · 1h | trend | 72.81 | -27.19 | 302 | 29.1 | -29.86 | -5.13 | -34.01 | 188 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -22.90 | -4.08 | -24.20 | 130 |
| 30 | Volume breakout · 1h | breakout | 72.33 | -27.67 | 272 | 35.3 | -14.20 | -5.73 | -15.97 | 58 |
| 31 | Keltner breakout · 1h | breakout | 70.80 | -29.20 | 210 | 28.6 | -24.06 | -4.79 | -30.43 | 149 |
| 32 | ADX DI cross · 1h | trend | 69.48 | -30.52 | 371 | 21.6 | -35.81 | -5.42 | -39.82 | 296 |
| 33 | Connors RSI(2) · 1h | reversion | 69.43 | -30.57 | 318 | 39.3 | -14.62 | -7.03 | -15.61 | 91 |
| 34 | Ichimoku · 1h | trend | 67.95 | -32.05 | 148 | 14.9 | -22.61 | -5.38 | -23.41 | 94 |
| 35 | Donchian 55/20 · 1h | breakout | 67.12 | -32.88 | 131 | 13.7 | -28.06 | -6.95 | -29.01 | 88 |
| 36 | Bollinger breakout · 1h | breakout | 66.86 | -33.14 | 292 | 28.4 | -26.34 | -5.00 | -32.98 | 195 |
| 37 | MACD zero-line · 1h | trend | 66.68 | -33.32 | 269 | 27.1 | -21.72 | -4.09 | -27.98 | 172 |
| 38 | Daily: Momentum burst | daily | 65.87 | -34.13 | 41 | 14.6 | -35.40 | -4.58 | -38.09 | 36 |
| 39 | Supertrend · 1h | trend | 65.52 | -34.48 | 292 | 25.0 | -32.74 | -5.13 | -36.10 | 200 |
| 40 | RSI momentum · 1h | momentum | 64.28 | -35.72 | 267 | 19.1 | -30.75 | -5.71 | -35.56 | 177 |
| 41 | Donchian 20/10 · 1h | breakout | 63.71 | -36.29 | 257 | 23.0 | -30.59 | -5.28 | -35.58 | 179 |
| 42 | Max aggression: 1-day momentum | meta | 61.67 | -38.34 | 47 | 29.8 | -27.87 | -0.76 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 61.22 | -38.78 | 614 | 38.3 | -37.40 | -3.74 | -42.07 | 437 |
| 44 | EMA 20/50 cross · 1h | trend | 61.14 | -38.86 | 181 | 11.0 | -26.39 | -5.33 | -30.00 | 111 |
| 45 | Heikin-Ashi · 1h | trend | 59.54 | -40.46 | 784 | 26.1 | -35.16 | -5.08 | -39.22 | 590 |
| 46 | Hold BTC | benchmark | 58.11 | -41.89 | 7 | 14.3 | -46.64 | -5.24 | -51.54 | 1 |
| 47 | ROC + volume · 1h | momentum | 58.01 | -41.99 | 630 | 28.9 | -34.41 | -5.30 | -39.99 | 315 |
| 48 | Triple EMA stack · 1h | trend | 57.32 | -42.68 | 244 | 15.6 | -31.42 | -6.38 | -34.40 | 150 |
| 49 | Max aggression: 5-day momentum ⏸ | meta | 55.95 | -44.05 | 38 | 34.2 | -58.69 | -2.31 | -67.77 | 24 |
| 50 | EMA 9/21 cross · 1h | trend | 55.85 | -44.15 | 401 | 14.7 | -35.04 | -6.13 | -39.43 | 280 |
| 51 | OBV trend · 1h | momentum | 55.18 | -44.82 | 472 | 20.1 | -40.33 | -8.52 | -41.99 | 207 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.43 | -8.78 | -61.67 | 652 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.76 | -9.15 | -58.64 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -34.57 | -98.95 | 5372 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.01 | -26.09 | -84.03 | 1342 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.42 | -37.02 | -92.42 | 2227 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.63 | -24.93 | -89.70 | 1812 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.89 | -28.58 | -88.90 | 2126 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.91 | -21.84 | -81.94 | 1730 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.50 | -38.99 | -97.52 | 3269 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.65 | -39.19 | -95.66 | 3168 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.99 | -31.50 | -92.01 | 2176 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.38 | -27.03 | -77.45 | 1466 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -49.49 | -99.74 | 6157 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.89 | -6.71 | -52.71 | 481 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.21 | -28.56 | -91.23 | 2366 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -32.16 | -93.09 | 2961 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -57.06 | -99.77 | 5783 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.33 | -36.80 | -92.35 | 2114 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.01 | -22.97 | -53.25 | 658 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.68 | -26.14 | -84.71 | 1861 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.30 | -9.27 | -58.31 | 1132 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.14 | -44.63 | -96.15 | 3018 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -42.07 | -4.97 | -42.62 | 230 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -44.66 | -6.04 | -49.54 | 480 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -51.21 | -99.20 | 4970 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.68 | -20.10 | -68.75 | 1209 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.69 | -37.41 | -93.71 | 2607 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.52 | -4.38 | -42.45 | 422 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.33 | -4.25 | -45.99 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.72 | -30.01 | -82.74 | 1553 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.38 | -99.74 | 6227 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.73 | -28.32 | -92.78 | 2463 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.13 | -22.37 | -87.29 | 1967 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.74 | -27.94 | -91.82 | 2108 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.42 | -46.83 | -98.42 | 3950 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.94 | -42.51 | -91.00 | 2233 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.60 | -29.27 | -66.65 | 801 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -65.29 | -16.91 | -65.30 | 1068 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.46 | -16.83 | -87.71 | 1851 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -44.86 | -98.31 | 4297 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -99.48 | -99.90 | 7792 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.95 | -4.65 | -42.06 | 195 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.19 | -4.97 | -45.79 | 275 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T18:45 | Opening range 30m | sell | SQQQ | 20.77 | -0.26 | exit signal |
| 2026-12-22T18:45 | Opening range 15m | sell | SQQQ | 18.39 | -0.20 | exit signal |
| 2026-12-22T18:40 | Agent (aggressive) | sell | BITX | 40.62 | -0.08 | selected signal exited |
| 2026-12-22T18:40 | Agent | sell | NVDA | 15.33 | 0.01 | selected signal exited |
| 2026-12-22T18:40 | Agent | sell | BITX | 15.29 | -0.03 | selected signal exited |
| 2026-12-22T18:35 | Agent (rotation) | sell | META | 7.97 | 0.00 | selected signal exited |
| 2026-12-22T18:35 | Agent (aggressive) | buy | BITX | 40.70 | — | following MFI reversion, RSI(14) reversion |
| 2026-12-22T18:35 | Agent | buy | NVDA | 15.32 | — | following Z-score reversion |
| 2026-12-22T18:35 | Agent | buy | BITX | 15.32 | — | following MFI reversion, RSI(14) reversion |
| 2026-12-22T18:35 | Gap and go | sell | META | 25.81 | 0.01 | stop-loss |
| 2026-12-22T18:30 | Agent | sell | AMZN | 15.32 | 0.02 | selected signal exited |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | TQQQ | 5.02 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | TNA | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | TECL | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | SOXL | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | QQQ | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | NVDA | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | IWM | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | ETHU | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | AMD | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | sell | XRP-USD | 9.86 | -0.12 | rebalance down |
| 2026-12-22T18:30 | Stochastic reversion · 1h | sell | LABU | 9.97 | -0.14 | rebalance down |
| 2026-12-22T18:30 | Stochastic reversion · 1h | sell | ETH-USD | 10.06 | 0.01 | rebalance down |
| 2026-12-22T18:30 | Connors RSI(2) · 1h | buy | GOOGL | 11.52 | — | entry |
| 2026-12-22T18:30 | Connors RSI(2) · 1h | sell | TSLA | 11.52 | 0.03 | exit signal |
| 2026-12-22T18:30 | Opening range 30m | buy | TSLA | 20.98 | — | entry signal |
| 2026-12-22T18:30 | Opening range 30m | buy | GOOGL | 20.98 | — | entry signal |
| 2026-12-22T18:27 | Copy: Insider buying | buy | NNI | 12.81 | — | entry |
| 2026-12-22T18:27 | Copy: Insider buying | buy | KNOP | 9.07 | — | rebalance up |
| 2026-12-22T18:27 | Copy: Insider buying | sell | SKYD | 16.28 | 2.89 | target is flat |
| 2026-12-22T18:27 | Copy: Insider buying | sell | NMM | 12.77 | -0.04 | target is flat |
| 2026-12-22T18:25 | Agent (aggressive) | sell | SOXL | 40.89 | 0.45 | selected signal exited |
| 2026-12-22T18:25 | Agent | sell | SOXL | 15.46 | 0.17 | selected signal exited |
| 2026-12-22T18:25 | Opening range 15m | buy | SQQQ | 3.73 | — | rebalance up |
| 2026-12-22T18:25 | Opening range 15m | buy | GOOGL | 18.58 | — | entry signal |
| 2026-12-22T18:10 | Agent | sell | BITX | 15.24 | -0.04 | selected signal exited |
| 2026-12-22T18:05 | Agent (rotation) | sell | SQQQ | 7.92 | -0.06 | selected signal exited |
| 2026-12-22T18:05 | Agent (aggressive) | sell | BITX | 40.49 | 0.07 | selected signal exited |
| 2026-12-22T18:05 | Gap and go | sell | SQQQ | 25.86 | 0.13 | stop-loss |
| 2026-12-22T18:00 | Agent (rotation) | sell | SQQQ | 31.61 | -0.14 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
