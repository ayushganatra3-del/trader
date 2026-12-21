# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-21T01:10:05.000152+00:00 · 106576 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.69 (-24.31%)

Closed trades 356, win rate 39.9%, fees £8.89, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-18 | FLG 12%, RBCAA 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, JUSH 12%, NMM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-18)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.53 · VIX 17.39 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.1, META 5.8, AMD 5.2, LABU 4.0, TECL 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 1050 decisions in 210 calls, $0.0148 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-21T01:10 | 2 / 3 / 0 | cash |  |
| Breezy | 2026-12-21T01:10 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-21T01:10 | 2 / 3 / 0 | ETH-USD 59% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 3.17 | +15.69% | 7 |
| Donchian 20/10 | AMD | 2.38 | +7.82% | 6 |
| Z-score reversion | NVDA | 2.35 | +3.26% | 6 |
| RSI(14) reversion | ETHU | 2.27 | +6.98% | 4 |
| RSI(14) reversion | BITX | 2.24 | +8.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.62 | 18.62 | 0 | — | 8.32 | 2.64 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.89 | 2.06 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 0.97 | 0.33 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.85 | 3.97 | -4.07 | 224 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.65 | 2.65 | 0 | — | -1.70 | -0.22 | -10.18 | 1 |
| 6 | Three white soldiers · 1h | momentum | 102.60 | 2.60 | 36 | 27.8 | 7.13 | 1.77 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.34 | 2.34 | 86 | 45.3 | 7.88 | 1.33 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.95 | 0.95 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -5.27 | -1.07 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.24 | -3.76 | 383 | 36.0 | 2.95 | 0.80 | -9.49 | 232 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.63 | -0.23 | -7.45 | 54 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.40 | -5.60 | 0 | — | -7.07 | -1.24 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.63 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.67 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.48 | -10.11 | 517 |
| 20 | Squeeze breakout · 1h | breakout | 84.80 | -15.20 | 104 | 20.2 | -6.54 | -1.79 | -12.89 | 61 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.03 | -26.65 | 5 |
| 22 | Trend pullback · 1h | trend | 80.81 | -19.19 | 149 | 20.8 | -13.98 | -5.37 | -14.28 | 35 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -5.76 | -1.52 | -11.73 | 84 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.49 | -20.52 | 3 | 0.0 | -7.13 | -0.51 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.35 | -20.65 | 28 | 21.4 | -13.45 | -3.46 | -15.90 | 22 |
| 26 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.18 | -18.79 | 675 |
| 27 | Parabolic SAR · 1h | trend | 76.02 | -23.98 | 300 | 29.0 | -25.51 | -4.19 | -32.64 | 196 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.30 | -4.03 | -23.53 | 207 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.18 | -3.89 | -24.16 | 130 |
| 30 | Volume breakout · 1h | breakout | 73.31 | -26.69 | 256 | 35.5 | -13.03 | -5.28 | -16.91 | 63 |
| 31 | Keltner breakout · 1h | breakout | 72.12 | -27.88 | 195 | 25.1 | -22.69 | -4.63 | -29.36 | 151 |
| 32 | ADX DI cross · 1h | trend | 70.08 | -29.92 | 364 | 21.4 | -35.48 | -5.57 | -40.34 | 310 |
| 33 | Donchian 55/20 · 1h | breakout | 70.05 | -29.95 | 127 | 14.2 | -26.66 | -6.55 | -29.60 | 88 |
| 34 | Ichimoku · 1h | trend | 69.80 | -30.20 | 147 | 15.0 | -20.69 | -5.18 | -23.10 | 93 |
| 35 | Connors RSI(2) · 1h | reversion | 69.80 | -30.20 | 306 | 39.5 | -15.90 | -7.59 | -16.09 | 87 |
| 36 | Daily: Momentum burst | daily | 68.40 | -31.60 | 41 | 14.6 | -32.49 | -3.87 | -38.38 | 41 |
| 37 | Bollinger breakout · 1h | breakout | 67.81 | -32.19 | 277 | 26.0 | -27.27 | -5.13 | -35.27 | 200 |
| 38 | MACD zero-line · 1h | trend | 67.75 | -32.25 | 254 | 23.2 | -20.71 | -3.75 | -29.06 | 183 |
| 39 | Supertrend · 1h | trend | 66.90 | -33.10 | 284 | 23.2 | -31.28 | -4.88 | -36.37 | 210 |
| 40 | RSI momentum · 1h | momentum | 65.85 | -34.15 | 262 | 17.9 | -34.55 | -6.05 | -40.15 | 183 |
| 41 | Donchian 20/10 · 1h | breakout | 65.23 | -34.77 | 247 | 19.8 | -29.82 | -5.14 | -36.33 | 184 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -37.78 | -1.30 | -55.55 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 63.13 | -36.87 | 175 | 10.3 | -26.51 | -6.04 | -31.57 | 113 |
| 44 | Stochastic reversion · 1h | reversion | 61.97 | -38.03 | 601 | 38.3 | -34.98 | -3.41 | -40.59 | 438 |
| 45 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.04 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 60.88 | -39.12 | 759 | 25.4 | -36.07 | -5.18 | -42.08 | 615 |
| 47 | ROC + volume · 1h | momentum | 59.48 | -40.52 | 612 | 28.3 | -33.76 | -5.11 | -41.78 | 322 |
| 48 | Triple EMA stack · 1h | trend | 59.41 | -40.59 | 239 | 15.5 | -31.74 | -6.55 | -36.35 | 160 |
| 49 | Hold BTC | benchmark | 59.05 | -40.95 | 7 | 14.3 | -43.89 | -4.82 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.26 | -42.74 | 398 | 14.3 | -31.62 | -5.46 | -37.91 | 282 |
| 51 | OBV trend · 1h | momentum | 56.96 | -43.04 | 465 | 19.6 | -42.38 | -8.29 | -45.06 | 220 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.65 | -8.11 | -60.74 | 652 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.40 | -8.30 | -57.13 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -33.11 | -98.92 | 5428 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.55 | -24.13 | -82.99 | 1358 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.43 | -35.45 | -92.51 | 2280 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.20 | -23.79 | -89.37 | 1815 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.84 | -27.42 | -88.98 | 2152 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.13 | -21.77 | -83.21 | 1787 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.43 | -37.49 | -97.45 | 3294 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.86 | -39.07 | -95.86 | 3257 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.06 | -30.35 | -92.06 | 2176 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.17 | -26.78 | -78.36 | 1527 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -46.77 | -99.72 | 6147 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.54 | -6.69 | -54.44 | 493 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.51 | -28.03 | -91.55 | 2427 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.28 | -31.41 | -93.28 | 3001 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.14 | -99.77 | 5829 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.18 | -35.19 | -92.24 | 2107 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.70 | -20.66 | -52.83 | 647 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.41 | -24.75 | -84.47 | 1897 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.37 | -8.89 | -60.09 | 1140 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.41 | -43.66 | -96.41 | 3108 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.68 | -3.54 | -38.60 | 216 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.58 | -5.43 | -48.15 | 485 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.14 | -48.48 | -99.15 | 5000 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.92 | -20.34 | -69.95 | 1236 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.06 | -36.50 | -94.06 | 2660 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.30 | -3.91 | -41.29 | 428 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.25 | -3.71 | -45.17 | 265 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.55 | -28.75 | -82.94 | 1576 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -51.46 | -99.73 | 6279 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.44 | -27.39 | -92.48 | 2481 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.42 | -21.57 | -86.53 | 1958 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.89 | -25.85 | -91.02 | 2090 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -43.49 | -98.35 | 3990 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.61 | -39.28 | -90.61 | 2248 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.22 | -28.12 | -68.82 | 817 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.16 | -16.20 | -65.27 | 1102 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.70 | -16.27 | -86.84 | 1792 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.22 | -42.44 | -98.22 | 4320 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -83.32 | -99.91 | 7945 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.66 | -4.61 | -42.24 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.99 | -5.03 | -44.98 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-21T01:05 | OBV trend · 1h | sell | ETH-USD | 3.47 | -0.10 | stop-loss |
| 2026-12-20T23:00 | Trend pullback · 1h | sell | ETH-USD | 20.17 | -0.41 | exit signal |
| 2026-12-20T23:00 | Supertrend · 1h | sell | SOL-USD | 1.25 | 0.03 | exit signal |
| 2026-12-20T22:50 | Stochastic reversion · 1h | sell | XRP-USD | 15.24 | -0.33 | stop-loss |
| 2026-12-20T22:35 | Trend pullback · 1h | sell | SOL-USD | 16.20 | -0.38 | stop-loss |
| 2026-12-20T22:35 | Triple EMA stack · 1h | sell | SOL-USD | 3.64 | -0.10 | stop-loss |
| 2026-12-20T22:35 | EMA 9/21 cross · 1h | sell | SOL-USD | 2.80 | -0.07 | stop-loss |
| 2026-12-20T22:00 | Connors RSI(2) · 1h | buy | XRP-USD | 10.66 | — | entry signal |
| 2026-12-20T22:00 | Connors RSI(2) · 1h | buy | SOL-USD | 14.13 | — | entry signal |
| 2026-12-20T22:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 14.13 | — | entry signal |
| 2026-12-20T22:00 | Connors RSI(2) · 1h | buy | BTC-USD | 14.13 | — | entry signal |
| 2026-12-20T22:00 | OBV trend · 1h | sell | XRP-USD | 3.52 | -0.05 | exit signal |
| 2026-12-20T22:00 | OBV trend · 1h | sell | SOL-USD | 3.80 | -0.04 | exit signal |
| 2026-12-20T22:00 | OBV trend · 1h | sell | BTC-USD | 4.03 | -0.06 | exit signal |
| 2026-12-20T22:00 | RSI momentum · 1h | sell | SOL-USD | 3.03 | -0.02 | exit signal |
| 2026-12-20T22:00 | ROC + volume · 1h | sell | SOL-USD | 2.93 | -0.04 | exit signal |
| 2026-12-20T22:00 | Trend pullback · 1h | sell | DOGE-USD | 20.25 | -0.35 | exit signal |
| 2026-12-20T22:00 | Trend pullback · 1h | sell | BTC-USD | 20.34 | -0.28 | exit signal |
| 2026-12-20T22:00 | ADX DI cross · 1h | sell | SOL-USD | 4.64 | -0.06 | exit signal |
| 2026-12-20T22:00 | ADX DI cross · 1h | sell | BTC-USD | 4.62 | -0.06 | exit signal |
| 2026-12-20T22:00 | Parabolic SAR · 1h | sell | SOL-USD | 9.36 | -0.14 | exit signal |
| 2026-12-20T22:00 | MACD zero-line · 1h | sell | BTC-USD | 3.71 | -0.06 | exit signal |
| 2026-12-20T22:00 | Triple EMA stack · 1h | sell | BTC-USD | 3.45 | -0.06 | exit signal |
| 2026-12-20T22:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 2.82 | -0.05 | exit signal |
| 2026-12-20T21:00 | OBV trend · 1h | sell | DOGE-USD | 1.68 | -0.03 | exit signal |
| 2026-12-20T21:00 | Trend pullback · 1h | buy | ETH-USD | 4.11 | — | rebalance up |
| 2026-12-20T21:00 | Trend pullback · 1h | buy | DOGE-USD | 12.46 | — | rebalance up |
| 2026-12-20T21:00 | Trend pullback · 1h | sell | XRP-USD | 20.42 | -0.19 | exit signal |
| 2026-12-20T21:00 | Heikin-Ashi · 1h | sell | BTC-USD | 5.02 | -0.06 | exit signal |
| 2026-12-20T21:00 | Triple EMA stack · 1h | sell | XRP-USD | 3.47 | -0.04 | exit signal |
| 2026-12-20T20:00 | Trend pullback · 1h | buy | DOGE-USD | 4.12 | — | rebalance up |
| 2026-12-20T20:00 | Trend pullback · 1h | sell | ETH-USD | 4.12 | -0.01 | rebalance down |
| 2026-12-20T20:00 | MACD zero-line · 1h | buy | BTC-USD | 3.77 | — | entry signal |
| 2026-12-20T20:00 | Triple EMA stack · 1h | buy | XRP-USD | 3.51 | — | entry signal |
| 2026-12-20T20:00 | Triple EMA stack · 1h | buy | BTC-USD | 3.51 | — | entry signal |
| 2026-12-20T20:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 2.87 | — | entry signal |
| 2026-12-20T19:00 | OBV trend · 1h | buy | DOGE-USD | 1.70 | — | entry signal |
| 2026-12-20T19:00 | Trend pullback · 1h | buy | DOGE-USD | 4.02 | — | entry signal |
| 2026-12-20T19:00 | Heikin-Ashi · 1h | buy | BTC-USD | 5.08 | — | entry signal |
| 2026-12-20T18:00 | OBV trend · 1h | buy | XRP-USD | 3.58 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-23 01:10:05.000152+00:00 -> 2026-12-21 01:20:05.000152+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
