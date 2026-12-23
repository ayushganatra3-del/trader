# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T17:21:05.000125+00:00 · 110384 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.64 (-23.36%)

Closed trades 370, win rate 40.3%, fees £9.13, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SOXL | 15.38 | +0.07 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 27918 decisions in 3099 calls, $0.3561 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T17:21 | 6 / 14 / 9 | cash |  |
| Breezy | 2026-12-23T17:21 | 0 / 27 / 2 | cash |  |
| Boozy | 2026-12-23T17:21 | 8 / 19 / 2 | BITX 70% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.16 | +16.17% | 12 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| CCI reversion | AMZN | 2.38 | +1.99% | 9 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.27 | 21.27 | 0 | — | 7.00 | 2.45 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 7.39 | 1.64 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.57 | 4.57 | 39 | 53.8 | 0.09 | 0.21 | -20.87 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.77 | -0.44 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.08 | 3.46 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.73 | 2.73 | 90 | 45.6 | 16.40 | 2.25 | -13.58 | 69 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.97 | 0.97 | 0 | — | 0.78 | 0.30 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.71 | -1.29 | 0 | — | -4.40 | -0.92 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.73 | -3.27 | 243 | 35.0 | -5.33 | -4.53 | -7.14 | 35 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -2.78 | -0.61 | -9.93 | 248 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.72 | -5.28 | 0 | — | -6.06 | -1.07 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.23 | -6.77 | 61 | 26.2 | -10.81 | -1.38 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.45 | -1.48 | -12.40 | 57 |
| 20 | Opening range 30m | breakout | 83.37 | -16.63 | 671 | 35.9 | -8.93 | -2.57 | -10.29 | 501 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.39 | -18.61 | 173 | 41.6 | -5.18 | -1.37 | -10.59 | 86 |
| 23 | Daily: Bullish score | daily | 80.48 | -19.52 | 28 | 21.4 | -11.67 | -2.83 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 79.18 | -20.82 | 154 | 20.1 | -14.62 | -5.59 | -15.05 | 40 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.85 | -21.15 | 3 | 0.0 | -6.67 | -0.58 | -27.46 | 1 |
| 26 | Agent | meta | 76.64 | -23.36 | 370 | 40.3 | -18.24 | -3.79 | -22.76 | 202 |
| 27 | Parabolic SAR · 1h | trend | 74.04 | -25.96 | 305 | 29.5 | -30.58 | -5.34 | -35.08 | 194 |
| 28 | Opening range 15m | breakout | 72.71 | -27.30 | 870 | 33.8 | -17.38 | -4.63 | -18.78 | 650 |
| 29 | VWAP reversion · 1h | reversion | 72.49 | -27.51 | 244 | 39.8 | -22.35 | -3.98 | -22.82 | 126 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.46 | -6.44 | -16.52 | 60 |
| 31 | Keltner breakout · 1h | breakout | 70.96 | -29.04 | 212 | 28.8 | -28.45 | -6.18 | -31.72 | 155 |
| 32 | ADX DI cross · 1h | trend | 69.83 | -30.17 | 372 | 21.8 | -31.56 | -4.89 | -35.89 | 293 |
| 33 | Connors RSI(2) · 1h | reversion | 69.41 | -30.59 | 328 | 40.2 | -14.91 | -7.19 | -16.02 | 97 |
| 34 | Ichimoku · 1h | trend | 67.91 | -32.09 | 150 | 16.0 | -22.96 | -5.55 | -23.65 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.67 | -32.33 | 296 | 29.1 | -27.59 | -5.36 | -34.09 | 192 |
| 36 | Donchian 55/20 · 1h | breakout | 67.29 | -32.71 | 133 | 13.5 | -27.86 | -6.80 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 66.54 | -33.46 | 41 | 14.6 | -33.03 | -4.29 | -37.58 | 34 |
| 38 | Supertrend · 1h | trend | 65.66 | -34.34 | 297 | 24.9 | -31.94 | -4.98 | -35.61 | 203 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -25.85 | -5.10 | -30.15 | 175 |
| 40 | RSI momentum · 1h | momentum | 64.40 | -35.60 | 270 | 18.9 | -31.57 | -5.93 | -36.26 | 182 |
| 41 | Donchian 20/10 · 1h | breakout | 64.23 | -35.77 | 259 | 23.6 | -31.63 | -5.58 | -35.85 | 184 |
| 42 | Max aggression: 1-day momentum | meta | 62.27 | -37.73 | 48 | 29.2 | -24.57 | -0.57 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 61.73 | -38.27 | 619 | 38.4 | -36.37 | -3.59 | -41.43 | 439 |
| 44 | EMA 20/50 cross · 1h | trend | 61.02 | -38.98 | 185 | 10.8 | -27.91 | -5.97 | -30.20 | 116 |
| 45 | Hold BTC | benchmark | 60.38 | -39.62 | 7 | 14.3 | -42.45 | -4.46 | -49.83 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 59.52 | -40.48 | 790 | 25.9 | -35.99 | -5.30 | -39.22 | 593 |
| 47 | ROC + volume · 1h | momentum | 58.28 | -41.72 | 638 | 29.3 | -35.14 | -5.56 | -41.32 | 321 |
| 48 | Max aggression: 5-day momentum | meta | 57.29 | -42.71 | 38 | 34.2 | -58.64 | -2.30 | -67.77 | 24 |
| 49 | Triple EMA stack · 1h | trend | 57.18 | -42.82 | 251 | 15.1 | -31.57 | -6.45 | -33.55 | 159 |
| 50 | EMA 9/21 cross · 1h | trend | 56.12 | -43.88 | 407 | 15.2 | -32.25 | -5.26 | -36.89 | 274 |
| 51 | OBV trend · 1h | momentum | 55.05 | -44.95 | 477 | 19.9 | -40.84 | -8.68 | -41.52 | 216 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.22 | -8.45 | -60.97 | 645 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.96 | -8.95 | -58.01 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -34.43 | -98.95 | 5444 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.85 | -25.97 | -83.93 | 1358 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.33 | -36.80 | -92.34 | 2269 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.18 | -24.24 | -89.30 | 1812 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.58 | -27.53 | -88.65 | 2137 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.49 | -22.66 | -82.63 | 1743 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.41 | -37.90 | -97.42 | 3287 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.64 | -38.77 | -95.67 | 3233 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.60 | -30.61 | -91.62 | 2173 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.14 | -26.23 | -77.44 | 1489 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -51.27 | -99.71 | 6072 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.57 | -6.63 | -54.09 | 479 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.77 | -26.98 | -90.84 | 2377 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.25 | -33.25 | -93.27 | 2941 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -53.18 | -99.74 | 5751 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.85 | -33.22 | -92.04 | 2115 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.03 | -23.17 | -54.05 | 669 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.99 | -23.63 | -84.71 | 1895 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.43 | -9.98 | -60.21 | 1136 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.09 | -42.68 | -96.12 | 3056 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.49 | -4.31 | -37.88 | 201 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -44.12 | -5.88 | -49.66 | 479 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -51.66 | -99.17 | 4939 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.08 | -18.89 | -68.50 | 1219 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.37 | -34.05 | -93.49 | 2617 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.87 | -3.94 | -45.33 | 254 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.14 | -4.48 | -42.52 | 422 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.64 | -26.61 | -82.49 | 1566 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -56.17 | -99.73 | 6199 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.46 | -28.26 | -92.50 | 2423 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.20 | -22.34 | -86.31 | 1924 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.55 | -28.48 | -91.65 | 2088 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -46.21 | -98.36 | 3927 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.61 | -40.65 | -90.61 | 2233 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.67 | -23.20 | -66.21 | 816 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.49 | -16.30 | -64.39 | 1076 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.55 | -16.67 | -86.72 | 1802 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -44.93 | -98.25 | 4266 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -98.01 | -99.90 | 7807 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.44 | -4.44 | -41.91 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.20 | -5.17 | -48.06 | 258 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-23T17:20 | Opening range 30m | buy | TSLA | 8.21 | — | rebalance up |
| 2026-12-23T17:20 | Opening range 30m | sell | AMD | 13.89 | -0.16 | stop-loss |
| 2026-12-23T17:20 | Opening range 15m | buy | TSLA | 7.19 | — | rebalance up |
| 2026-12-23T17:20 | Opening range 15m | sell | AMD | 14.51 | -0.17 | stop-loss |
| 2026-12-23T17:10 | Agent | sell | AMZN | 15.36 | 0.03 | selected signal exited |
| 2026-12-23T16:55 | Day trade: Stocks in Play ORB | buy | TECL | 24.18 | — | entry |
| 2026-12-23T16:55 | Day trade: Stocks in Play ORB | sell | QQQ | 24.16 | -0.03 | target is flat |
| 2026-12-23T16:55 | OBV trend · 1h | buy | ETHU | 1.36 | — | entry |
| 2026-12-23T16:40 | Opening range 30m | buy | COIN | 13.79 | — | entry signal |
| 2026-12-23T16:40 | Opening range 30m | sell | ETHU | 6.97 | 0.00 | rebalance down |
| 2026-12-23T16:40 | Opening range 30m | sell | AMD | 6.82 | -0.07 | rebalance down |
| 2026-12-23T16:40 | Opening range 15m | buy | COIN | 12.08 | — | entry signal |
| 2026-12-23T16:40 | Opening range 15m | sell | PLTR | 6.01 | 0.02 | rebalance down |
| 2026-12-23T16:40 | Opening range 15m | sell | ETHU | 6.07 | 0.00 | rebalance down |
| 2026-12-23T16:35 | Opening range 30m | buy | TSLA | 8.51 | — | entry signal |
| 2026-12-23T16:35 | Opening range 30m | sell | PLTR | 4.19 | 0.00 | rebalance down |
| 2026-12-23T16:35 | Opening range 30m | sell | BITX | 4.24 | 0.01 | rebalance down |
| 2026-12-23T16:35 | Opening range 15m | buy | TSLA | 7.38 | — | entry signal |
| 2026-12-23T16:35 | Opening range 15m | sell | BITX | 3.69 | 0.01 | rebalance down |
| 2026-12-23T16:35 | Opening range 15m | sell | AMD | 3.70 | -0.03 | rebalance down |
| 2026-12-23T16:30 | Connors RSI(2) · 1h | buy | META | 3.62 | — | entry signal |
| 2026-12-23T16:30 | Connors RSI(2) · 1h | sell | TSLA | 3.62 | 0.02 | exit signal |
| 2026-12-23T16:30 | Bollinger breakout · 1h | sell | META | 16.71 | 0.10 | exit signal |
| 2026-12-23T16:30 | Trend pullback · 1h | buy | TSLA | 19.81 | — | entry signal |
| 2026-12-23T16:30 | Triple EMA stack · 1h | buy | COIN | 5.19 | — | entry signal |
| 2026-12-23T16:30 | Triple EMA stack · 1h | sell | IWM | 4.08 | -0.01 | exit signal |
| 2026-12-23T16:30 | EMA 9/21 cross · 1h | sell | TNA | 2.48 | 0.03 | exit signal |
| 2026-12-23T16:30 | Opening range 30m | buy | PLTR | 20.87 | — | entry signal |
| 2026-12-23T16:25 | Opening range 15m | buy | PLTR | 18.10 | — | entry signal |
| 2026-12-23T16:20 | OBV trend · 1h | buy | TQQQ | 5.49 | — | entry |
| 2026-12-23T16:10 | Agent | buy | AMZN | 15.33 | — | following CCI reversion |
| 2026-12-23T16:10 | Keltner breakout · 1h | buy | META | 3.55 | — | rebalance up |
| 2026-12-23T16:05 | Opening range 30m | buy | ETHU | 20.88 | — | entry signal |
| 2026-12-23T16:05 | Opening range 30m | buy | BITX | 20.88 | — | entry signal |
| 2026-12-23T16:05 | Opening range 15m | buy | ETHU | 18.20 | — | entry signal |
| 2026-12-23T16:05 | Opening range 15m | buy | BITX | 18.20 | — | entry signal |
| 2026-12-23T16:00 | VWAP reversion · 1h | buy | ETH-USD | 18.13 | — | entry signal |
| 2026-12-23T16:00 | VWAP reversion · 1h | buy | DOGE-USD | 18.13 | — | entry signal |
| 2026-12-23T16:00 | VWAP reversion · 1h | buy | BTC-USD | 18.13 | — | entry signal |
| 2026-12-23T16:00 | Triple EMA stack · 1h | sell | XRP-USD | 3.95 | -0.04 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
