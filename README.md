# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-21T10:36:05.000168+00:00 · 107138 ticks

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

Today: 9480 decisions in 1896 calls, $0.1327 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-21T10:36 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-21T10:36 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-21T10:36 | 1 / 4 / 0 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.55 | 18.55 | 0 | — | 8.32 | 2.64 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.89 | 2.06 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 0.97 | 0.33 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.85 | 3.97 | -4.07 | 224 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.60 | 2.60 | 0 | — | -1.70 | -0.22 | -10.18 | 1 |
| 6 | Three white soldiers · 1h | momentum | 102.59 | 2.59 | 36 | 27.8 | 7.13 | 1.77 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.29 | 2.29 | 86 | 45.3 | 10.51 | 1.70 | -13.58 | 65 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.90 | 0.90 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.02 | -1.98 | 0 | — | -5.27 | -1.07 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.23 | -3.77 | 383 | 36.0 | 1.98 | 0.58 | -9.49 | 240 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.63 | -0.23 | -7.45 | 54 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.35 | -5.65 | 0 | — | -7.07 | -1.24 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.63 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.67 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.48 | -10.11 | 517 |
| 20 | Squeeze breakout · 1h | breakout | 84.77 | -15.23 | 104 | 20.2 | -5.58 | -1.52 | -12.40 | 58 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.03 | -26.65 | 5 |
| 22 | Trend pullback · 1h | trend | 80.81 | -19.19 | 149 | 20.8 | -13.98 | -5.37 | -14.28 | 35 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -5.76 | -1.52 | -11.73 | 84 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.44 | -20.56 | 3 | 0.0 | -7.13 | -0.51 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.33 | -20.68 | 28 | 21.4 | -13.45 | -3.46 | -15.90 | 22 |
| 26 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.18 | -18.79 | 675 |
| 27 | Parabolic SAR · 1h | trend | 76.00 | -24.00 | 300 | 29.0 | -25.51 | -4.19 | -32.64 | 196 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.30 | -4.03 | -23.53 | 207 |
| 29 | VWAP reversion · 1h | reversion | 74.36 | -25.64 | 239 | 40.6 | -22.30 | -3.92 | -24.16 | 131 |
| 30 | Volume breakout · 1h | breakout | 73.27 | -26.73 | 256 | 35.5 | -13.03 | -5.28 | -16.91 | 63 |
| 31 | Keltner breakout · 1h | breakout | 72.08 | -27.91 | 195 | 25.1 | -22.13 | -4.51 | -29.36 | 152 |
| 32 | ADX DI cross · 1h | trend | 70.05 | -29.95 | 364 | 21.4 | -35.48 | -5.57 | -40.34 | 310 |
| 33 | Donchian 55/20 · 1h | breakout | 70.02 | -29.98 | 127 | 14.2 | -26.66 | -6.55 | -29.60 | 88 |
| 34 | Ichimoku · 1h | trend | 69.77 | -30.23 | 147 | 15.0 | -20.69 | -5.18 | -23.10 | 93 |
| 35 | Connors RSI(2) · 1h | reversion | 69.52 | -30.48 | 311 | 39.2 | -15.84 | -7.47 | -15.84 | 88 |
| 36 | Daily: Momentum burst | daily | 68.36 | -31.64 | 41 | 14.6 | -32.49 | -3.87 | -38.38 | 41 |
| 37 | Bollinger breakout · 1h | breakout | 67.78 | -32.22 | 277 | 26.0 | -27.13 | -5.10 | -35.15 | 200 |
| 38 | MACD zero-line · 1h | trend | 67.71 | -32.29 | 254 | 23.2 | -20.71 | -3.75 | -29.06 | 183 |
| 39 | Supertrend · 1h | trend | 66.87 | -33.13 | 284 | 23.2 | -31.28 | -4.88 | -36.37 | 210 |
| 40 | RSI momentum · 1h | momentum | 65.82 | -34.18 | 262 | 17.9 | -34.55 | -6.05 | -40.15 | 183 |
| 41 | Donchian 20/10 · 1h | breakout | 65.20 | -34.80 | 247 | 19.8 | -29.82 | -5.14 | -36.33 | 184 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -37.78 | -1.30 | -55.55 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 62.96 | -37.04 | 178 | 11.2 | -26.66 | -6.08 | -31.57 | 113 |
| 44 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.04 | -67.77 | 23 |
| 45 | Stochastic reversion · 1h | reversion | 61.26 | -38.74 | 601 | 38.3 | -36.13 | -3.56 | -40.75 | 444 |
| 46 | Heikin-Ashi · 1h | trend | 60.64 | -39.36 | 762 | 25.3 | -35.59 | -5.09 | -42.08 | 611 |
| 47 | ROC + volume · 1h | momentum | 59.46 | -40.54 | 612 | 28.3 | -33.67 | -5.09 | -41.70 | 322 |
| 48 | Triple EMA stack · 1h | trend | 59.39 | -40.61 | 239 | 15.5 | -31.74 | -6.55 | -36.35 | 160 |
| 49 | Hold BTC | benchmark | 58.05 | -41.95 | 7 | 14.3 | -44.76 | -4.94 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.24 | -42.76 | 398 | 14.3 | -31.62 | -5.46 | -37.91 | 282 |
| 51 | OBV trend · 1h | momentum | 56.94 | -43.06 | 465 | 19.6 | -42.38 | -8.29 | -45.06 | 220 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.37 | -8.26 | -60.84 | 656 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.22 | -8.46 | -57.13 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -33.92 | -98.95 | 5449 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.84 | -24.65 | -83.25 | 1359 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.48 | -35.92 | -92.62 | 2284 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.28 | -23.88 | -89.48 | 1815 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.94 | -27.72 | -89.12 | 2153 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.50 | -21.59 | -82.58 | 1763 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.47 | -37.91 | -97.53 | 3298 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.88 | -39.63 | -95.91 | 3259 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.12 | -30.73 | -92.12 | 2178 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.31 | -26.94 | -78.34 | 1521 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -46.81 | -99.72 | 6161 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.35 | -6.64 | -54.19 | 490 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.54 | -28.25 | -91.58 | 2428 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.97 | -30.59 | -92.97 | 2971 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.21 | -99.77 | 5830 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.13 | -34.78 | -92.32 | 2106 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.00 | -20.93 | -53.12 | 651 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.53 | -25.01 | -84.67 | 1900 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.16 | -8.82 | -60.09 | 1139 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.33 | -43.45 | -96.39 | 3096 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.73 | -3.71 | -41.36 | 222 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.42 | -5.58 | -48.15 | 490 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -48.17 | -99.15 | 5003 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.85 | -20.39 | -70.18 | 1236 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.05 | -36.89 | -94.05 | 2661 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.52 | -4.07 | -41.29 | 431 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.17 | -3.83 | -45.17 | 269 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.66 | -29.09 | -83.06 | 1580 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -51.35 | -99.73 | 6281 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.51 | -27.18 | -92.66 | 2481 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.63 | -21.50 | -86.79 | 1962 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.07 | -26.04 | -91.25 | 2097 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -42.94 | -98.38 | 3985 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.59 | -39.23 | -90.69 | 2250 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.34 | -28.39 | -68.93 | 820 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.93 | -15.96 | -65.14 | 1097 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.94 | -16.43 | -87.07 | 1803 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.22 | -41.69 | -98.25 | 4319 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -87.17 | -99.91 | 7945 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.66 | -4.61 | -42.24 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.45 | -4.94 | -44.49 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-21T10:00 | VWAP reversion · 1h | buy | BTC-USD | 18.62 | — | entry signal |
| 2026-12-21T10:00 | EMA 20/50 cross · 1h | sell | SOL-USD | 4.10 | -0.11 | exit signal |
| 2026-12-21T09:00 | Connors RSI(2) · 1h | buy | SOL-USD | 17.43 | — | entry signal |
| 2026-12-21T09:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 17.43 | — | entry signal |
| 2026-12-21T09:00 | Heikin-Ashi · 1h | sell | XRP-USD | 1.17 | -0.02 | exit signal |
| 2026-12-21T09:00 | Heikin-Ashi · 1h | sell | ETH-USD | 4.23 | -0.12 | stop-loss |
| 2026-12-21T09:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 4.27 | -0.08 | exit signal |
| 2026-12-21T08:00 | Heikin-Ashi · 1h | buy | XRP-USD | 1.19 | — | entry signal |
| 2026-12-21T08:00 | Heikin-Ashi · 1h | buy | ETH-USD | 4.34 | — | entry signal |
| 2026-12-21T08:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 4.34 | — | entry signal |
| 2026-12-21T06:00 | Connors RSI(2) · 1h | sell | ETH-USD | 17.46 | 0.08 | exit signal |
| 2026-12-21T06:00 | EMA 20/50 cross · 1h | sell | ETH-USD | 5.62 | 0.27 | exit signal |
| 2026-12-21T05:01 | Stochastic reversion · 1h | buy | DOGE-USD | 3.10 | — | rebalance up |
| 2026-12-21T05:01 | Stochastic reversion · 1h | sell | ETH-USD | 3.10 | -0.01 | rebalance down |
| 2026-12-21T05:00 | Stochastic reversion · 1h | buy | DOGE-USD | 6.41 | — | entry signal |
| 2026-12-21T05:00 | Stochastic reversion · 1h | buy | BTC-USD | 12.40 | — | entry signal |
| 2026-12-21T05:00 | Stochastic reversion · 1h | sell | SOL-USD | 3.11 | -0.00 | rebalance down |
| 2026-12-21T05:00 | Connors RSI(2) · 1h | sell | SOL-USD | 13.98 | -0.15 | exit signal |
| 2026-12-21T05:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 17.41 | -0.27 | exit signal |
| 2026-12-21T05:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 4.21 | — | entry |
| 2026-12-21T05:00 | EMA 20/50 cross · 1h | sell | DOGE-USD | 5.26 | 0.22 | exit signal |
| 2026-12-21T04:00 | Stochastic reversion · 1h | buy | SOL-USD | 15.49 | — | entry signal |
| 2026-12-21T04:00 | Stochastic reversion · 1h | buy | ETH-USD | 15.49 | — | entry signal |
| 2026-12-21T03:50 | Connors RSI(2) · 1h | buy | ETH-USD | 3.59 | — | rebalance up |
| 2026-12-21T03:50 | Connors RSI(2) · 1h | buy | DOGE-USD | 3.56 | — | rebalance up |
| 2026-12-21T03:50 | Connors RSI(2) · 1h | sell | XRP-USD | 10.41 | -0.26 | stop-loss |
| 2026-12-21T03:00 | Connors RSI(2) · 1h | buy | ETH-USD | 13.79 | — | entry signal |
| 2026-12-21T03:00 | Connors RSI(2) · 1h | sell | BTC-USD | 13.79 | -0.33 | stop-loss |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-23 10:36:05.000168+00:00 -> 2026-12-21 10:46:05.000168+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
