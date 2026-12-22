# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T19:30:05.000138+00:00 · 109086 ticks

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

Today: 39675 decisions in 3474 calls, $0.4933 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T19:30 | 4 / 17 / 9 | cash |  |
| Breezy | 2026-12-22T19:30 | 0 / 29 / 1 | cash |  |
| Boozy | 2026-12-22T19:30 | 6 / 23 / 1 | MSTR 71% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.45 | 19.45 | 0 | — | 6.64 | 2.20 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.13 | 5.13 | 38 | 55.3 | 3.21 | 0.65 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.17 | -0.14 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.76 | 3.63 | -4.07 | 219 |
| 6 | Copy: Insider buying | copy | 102.62 | 2.62 | 90 | 45.6 | 16.84 | 2.30 | -13.58 | 68 |
| 7 | Three white soldiers · 1h | momentum | 101.52 | 1.52 | 37 | 29.7 | 5.87 | 1.49 | -3.43 | 20 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.23 | 0.23 | 0 | — | 0.48 | 0.24 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.88 | -2.12 | 0 | — | -5.29 | -1.13 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.54 | -4.46 | 236 | 34.7 | -4.62 | -3.21 | -6.78 | 38 |
| 13 | Agent (rotation) | meta | 95.33 | -4.67 | 395 | 35.4 | -3.05 | -0.70 | -9.40 | 246 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.02 | -5.98 | 0 | — | -6.17 | -1.09 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.91 | -8.09 | 60 | 25.0 | -12.47 | -1.65 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.27 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.13 | -15.87 | 107 | 22.4 | -6.99 | -1.99 | -12.40 | 54 |
| 20 | Opening range 30m | breakout | 83.81 | -16.19 | 666 | 35.9 | -8.31 | -2.38 | -10.11 | 496 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.57 | -1.27 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.32 | -18.68 | 172 | 41.9 | -3.66 | -0.88 | -10.59 | 83 |
| 23 | Trend pullback · 1h | trend | 80.51 | -19.49 | 150 | 20.7 | -12.60 | -4.95 | -13.00 | 33 |
| 24 | Daily: Bullish score | daily | 80.11 | -19.89 | 28 | 21.4 | -13.38 | -3.40 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.17 | -21.83 | 3 | 0.0 | -9.57 | -0.87 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 368 | 40.2 | -17.79 | -3.68 | -22.60 | 192 |
| 27 | Opening range 15m | breakout | 74.21 | -25.79 | 860 | 34.0 | -16.44 | -4.41 | -17.52 | 645 |
| 28 | Parabolic SAR · 1h | trend | 72.74 | -27.26 | 302 | 29.1 | -30.19 | -5.19 | -34.25 | 189 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -23.17 | -4.13 | -24.27 | 131 |
| 30 | Volume breakout · 1h | breakout | 72.32 | -27.68 | 272 | 35.3 | -14.21 | -5.73 | -15.97 | 58 |
| 31 | Keltner breakout · 1h | breakout | 70.69 | -29.31 | 210 | 28.6 | -23.31 | -4.78 | -29.56 | 152 |
| 32 | ADX DI cross · 1h | trend | 69.36 | -30.64 | 371 | 21.6 | -35.94 | -5.43 | -39.84 | 298 |
| 33 | Connors RSI(2) · 1h | reversion | 69.31 | -30.69 | 324 | 39.5 | -14.76 | -7.10 | -15.61 | 91 |
| 34 | Ichimoku · 1h | trend | 67.84 | -32.16 | 148 | 14.9 | -22.69 | -5.39 | -23.36 | 94 |
| 35 | Donchian 55/20 · 1h | breakout | 67.01 | -32.99 | 131 | 13.7 | -28.19 | -6.97 | -29.01 | 88 |
| 36 | Bollinger breakout · 1h | breakout | 66.78 | -33.22 | 292 | 28.4 | -26.27 | -4.98 | -32.89 | 195 |
| 37 | MACD zero-line · 1h | trend | 66.64 | -33.36 | 270 | 27.4 | -21.71 | -4.09 | -27.93 | 172 |
| 38 | Daily: Momentum burst | daily | 65.78 | -34.22 | 41 | 14.6 | -35.61 | -4.59 | -38.09 | 36 |
| 39 | Supertrend · 1h | trend | 65.48 | -34.52 | 292 | 25.0 | -32.81 | -5.14 | -36.10 | 200 |
| 40 | RSI momentum · 1h | momentum | 64.21 | -35.79 | 267 | 19.1 | -30.86 | -5.72 | -35.56 | 177 |
| 41 | Donchian 20/10 · 1h | breakout | 63.63 | -36.37 | 257 | 23.0 | -30.60 | -5.28 | -35.53 | 179 |
| 42 | Max aggression: 1-day momentum | meta | 61.82 | -38.18 | 47 | 29.8 | -27.67 | -0.75 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 61.11 | -38.89 | 614 | 38.3 | -37.16 | -3.71 | -41.75 | 439 |
| 44 | EMA 20/50 cross · 1h | trend | 61.06 | -38.94 | 181 | 11.0 | -26.50 | -5.35 | -30.00 | 111 |
| 45 | Heikin-Ashi · 1h | trend | 59.52 | -40.48 | 785 | 26.1 | -35.18 | -5.09 | -39.22 | 590 |
| 46 | Hold BTC | benchmark | 58.07 | -41.93 | 7 | 14.3 | -46.66 | -5.24 | -51.53 | 1 |
| 47 | ROC + volume · 1h | momentum | 57.92 | -42.08 | 630 | 28.9 | -34.38 | -5.30 | -39.87 | 315 |
| 48 | Triple EMA stack · 1h | trend | 57.24 | -42.76 | 245 | 15.5 | -31.54 | -6.40 | -34.41 | 150 |
| 49 | Max aggression: 5-day momentum ⏸ | meta | 55.95 | -44.05 | 38 | 34.2 | -58.85 | -2.32 | -67.77 | 24 |
| 50 | EMA 9/21 cross · 1h | trend | 55.78 | -44.22 | 401 | 14.7 | -35.10 | -6.13 | -39.40 | 280 |
| 51 | OBV trend · 1h | momentum | 55.10 | -44.90 | 472 | 20.1 | -40.40 | -8.53 | -41.96 | 207 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.93 | -8.91 | -62.15 | 655 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.76 | -9.15 | -58.54 | 601 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -34.56 | -98.94 | 5354 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.06 | -26.05 | -84.06 | 1347 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.43 | -36.93 | -92.43 | 2227 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.59 | -24.89 | -89.64 | 1810 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.93 | -28.61 | -88.93 | 2128 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.82 | -21.78 | -81.83 | 1728 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.51 | -39.01 | -97.52 | 3270 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.65 | -39.10 | -95.65 | 3167 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.01 | -31.52 | -92.01 | 2177 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.40 | -27.05 | -77.46 | 1465 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -49.89 | -99.74 | 6147 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.91 | -6.71 | -52.69 | 481 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.23 | -28.57 | -91.25 | 2365 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -32.14 | -93.09 | 2961 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -57.06 | -99.77 | 5784 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.33 | -36.86 | -92.34 | 2113 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.14 | -23.08 | -53.25 | 658 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.72 | -26.17 | -84.73 | 1864 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.43 | -9.30 | -58.38 | 1136 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.15 | -44.65 | -96.15 | 3017 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.32 | -4.26 | -39.25 | 206 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -44.74 | -6.06 | -49.55 | 485 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -51.34 | -99.19 | 4967 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.87 | -20.20 | -68.90 | 1209 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.70 | -37.46 | -93.71 | 2607 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.75 | -4.42 | -42.55 | 422 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.38 | -4.26 | -45.99 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.75 | -30.03 | -82.75 | 1553 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.68 | -99.74 | 6222 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.70 | -28.33 | -92.75 | 2461 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.98 | -22.30 | -87.13 | 1960 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.75 | -27.93 | -91.83 | 2104 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.42 | -46.83 | -98.42 | 3950 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.96 | -42.48 | -91.01 | 2229 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.65 | -29.39 | -66.67 | 804 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -65.44 | -16.98 | -65.44 | 1070 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.59 | -16.85 | -87.83 | 1855 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -44.86 | -98.32 | 4295 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -99.78 | -99.90 | 7790 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.73 | -4.61 | -42.06 | 195 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.01 | -5.03 | -46.55 | 275 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | TQQQ | 11.59 | -0.10 | exit signal |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | SPY | 11.50 | 0.00 | exit signal |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | QQQ | 11.53 | -0.03 | exit signal |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | PLTR | 11.54 | -0.05 | exit signal |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | GOOGL | 11.54 | 0.01 | exit signal |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | AMD | 11.60 | 0.06 | exit signal |
| 2026-12-22T19:30 | Heikin-Ashi · 1h | sell | SQQQ | 14.83 | -0.13 | exit signal |
| 2026-12-22T19:30 | ADX DI cross · 1h | buy | TECL | 3.27 | — | entry signal |
| 2026-12-22T19:30 | MACD zero-line · 1h | sell | AMZN | 13.44 | 0.16 | exit signal |
| 2026-12-22T19:30 | Triple EMA stack · 1h | sell | NVDA | 3.38 | -0.03 | exit signal |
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

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
