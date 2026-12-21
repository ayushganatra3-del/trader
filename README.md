# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-21T08:40:05.000216+00:00 · 107023 ticks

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

Today: 7755 decisions in 1551 calls, $0.1086 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-21T08:40 | 0 / 5 / 0 | cash |  |
| Breezy | 2026-12-21T08:40 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-21T08:40 | 3 / 2 / 0 | ETH-USD 52% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.69 | 18.69 | 0 | — | 8.32 | 2.64 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.89 | 2.06 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 0.97 | 0.33 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 14.01 | 4.01 | -4.07 | 224 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.71 | 2.71 | 0 | — | -1.70 | -0.22 | -10.18 | 1 |
| 6 | Three white soldiers · 1h | momentum | 102.62 | 2.62 | 36 | 27.8 | 6.86 | 1.70 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.40 | 2.40 | 86 | 45.3 | 10.51 | 1.70 | -13.58 | 65 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 101.01 | 1.01 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.13 | -1.87 | 0 | — | -5.27 | -1.07 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.24 | -3.76 | 383 | 36.0 | 1.94 | 0.57 | -9.46 | 240 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.63 | -0.23 | -7.45 | 54 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.45 | -5.54 | 0 | — | -7.07 | -1.24 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.63 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.67 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.48 | -10.11 | 517 |
| 20 | Squeeze breakout · 1h | breakout | 84.84 | -15.16 | 104 | 20.2 | -6.22 | -1.70 | -12.40 | 59 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.03 | -26.65 | 5 |
| 22 | Trend pullback · 1h | trend | 80.81 | -19.19 | 149 | 20.8 | -13.98 | -5.37 | -14.28 | 35 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -5.76 | -1.52 | -11.73 | 84 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.53 | -20.47 | 3 | 0.0 | -7.13 | -0.51 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.37 | -20.63 | 28 | 21.4 | -13.45 | -3.46 | -15.90 | 22 |
| 26 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.18 | -18.78 | 675 |
| 27 | Parabolic SAR · 1h | trend | 76.05 | -23.95 | 300 | 29.0 | -25.51 | -4.19 | -32.64 | 196 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.30 | -4.03 | -23.53 | 207 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.18 | -3.89 | -24.16 | 130 |
| 30 | Volume breakout · 1h | breakout | 73.35 | -26.65 | 256 | 35.5 | -13.04 | -5.28 | -16.91 | 64 |
| 31 | Keltner breakout · 1h | breakout | 72.16 | -27.84 | 195 | 25.1 | -22.30 | -4.55 | -29.36 | 152 |
| 32 | ADX DI cross · 1h | trend | 70.11 | -29.89 | 364 | 21.4 | -35.48 | -5.57 | -40.34 | 310 |
| 33 | Donchian 55/20 · 1h | breakout | 70.09 | -29.91 | 127 | 14.2 | -26.66 | -6.55 | -29.60 | 88 |
| 34 | Ichimoku · 1h | trend | 69.84 | -30.16 | 147 | 15.0 | -20.69 | -5.18 | -23.10 | 93 |
| 35 | Connors RSI(2) · 1h | reversion | 69.70 | -30.30 | 311 | 39.2 | -15.69 | -7.44 | -15.82 | 86 |
| 36 | Daily: Momentum burst | daily | 68.44 | -31.56 | 41 | 14.6 | -32.49 | -3.87 | -38.38 | 41 |
| 37 | Bollinger breakout · 1h | breakout | 67.84 | -32.16 | 277 | 26.0 | -27.16 | -5.10 | -35.18 | 200 |
| 38 | MACD zero-line · 1h | trend | 67.78 | -32.22 | 254 | 23.2 | -20.71 | -3.75 | -29.06 | 183 |
| 39 | Supertrend · 1h | trend | 66.93 | -33.07 | 284 | 23.2 | -31.28 | -4.88 | -36.37 | 210 |
| 40 | RSI momentum · 1h | momentum | 65.88 | -34.12 | 262 | 17.9 | -34.55 | -6.05 | -40.14 | 183 |
| 41 | Donchian 20/10 · 1h | breakout | 65.27 | -34.73 | 247 | 19.8 | -29.81 | -5.14 | -36.33 | 184 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -37.78 | -1.30 | -55.55 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 63.06 | -36.94 | 177 | 11.3 | -26.61 | -6.07 | -31.57 | 113 |
| 44 | Stochastic reversion · 1h | reversion | 61.78 | -38.22 | 601 | 38.3 | -35.51 | -3.48 | -40.75 | 444 |
| 45 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.04 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 60.81 | -39.19 | 759 | 25.4 | -36.00 | -5.17 | -42.08 | 616 |
| 47 | ROC + volume · 1h | momentum | 59.51 | -40.49 | 612 | 28.3 | -33.67 | -5.10 | -41.71 | 322 |
| 48 | Triple EMA stack · 1h | trend | 59.44 | -40.56 | 239 | 15.5 | -31.74 | -6.55 | -36.35 | 160 |
| 49 | Hold BTC | benchmark | 58.72 | -41.28 | 7 | 14.3 | -44.05 | -4.83 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.29 | -42.71 | 398 | 14.3 | -31.62 | -5.46 | -37.91 | 282 |
| 51 | OBV trend · 1h | momentum | 56.99 | -43.02 | 465 | 19.6 | -42.38 | -8.29 | -45.06 | 220 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.07 | -8.20 | -60.74 | 655 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.74 | -8.37 | -57.13 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -33.99 | -98.95 | 5445 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.79 | -24.52 | -83.22 | 1359 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.49 | -36.01 | -92.62 | 2286 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.28 | -23.88 | -89.48 | 1815 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.01 | -27.95 | -89.13 | 2158 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.83 | -21.52 | -82.91 | 1773 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.50 | -38.39 | -97.53 | 3307 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.93 | -39.99 | -95.93 | 3267 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.11 | -30.67 | -92.11 | 2174 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.21 | -26.88 | -78.40 | 1528 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -46.64 | -99.72 | 6154 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.35 | -6.64 | -54.19 | 490 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.53 | -28.26 | -91.58 | 2428 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.03 | -30.54 | -93.03 | 2977 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.46 | -99.77 | 5830 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.19 | -35.25 | -92.32 | 2110 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.04 | -20.92 | -53.17 | 652 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.53 | -25.07 | -84.63 | 1898 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.24 | -8.84 | -60.09 | 1141 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.35 | -43.65 | -96.40 | 3101 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -24.98 | -2.44 | -34.38 | 221 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.08 | -5.52 | -48.15 | 490 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.13 | -47.55 | -99.13 | 4995 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.15 | -20.60 | -70.18 | 1241 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.10 | -37.10 | -94.11 | 2665 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.79 | -3.97 | -41.29 | 430 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.67 | -3.77 | -45.17 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.67 | -29.10 | -83.06 | 1580 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -50.62 | -99.73 | 6279 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.42 | -27.04 | -92.57 | 2476 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.39 | -21.36 | -86.54 | 1958 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.00 | -26.03 | -91.17 | 2093 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -42.21 | -98.35 | 3980 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.59 | -39.28 | -90.66 | 2248 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.40 | -28.53 | -69.00 | 820 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.25 | -16.26 | -65.27 | 1102 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.81 | -16.35 | -86.97 | 1797 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.20 | -41.26 | -98.22 | 4314 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -89.14 | -99.91 | 7953 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.36 | -4.52 | -42.24 | 191 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.98 | -5.03 | -44.98 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-20T22:00 | OBV trend · 1h | sell | SOL-USD | 3.80 | -0.04 | exit signal |
| 2026-12-20T22:00 | OBV trend · 1h | sell | BTC-USD | 4.03 | -0.06 | exit signal |
| 2026-12-20T22:00 | RSI momentum · 1h | sell | SOL-USD | 3.03 | -0.02 | exit signal |
| 2026-12-20T22:00 | ROC + volume · 1h | sell | SOL-USD | 2.93 | -0.04 | exit signal |
| 2026-12-20T22:00 | Trend pullback · 1h | sell | DOGE-USD | 20.25 | -0.35 | exit signal |
| 2026-12-20T22:00 | Trend pullback · 1h | sell | BTC-USD | 20.34 | -0.28 | exit signal |
| 2026-12-20T22:00 | ADX DI cross · 1h | sell | SOL-USD | 4.64 | -0.06 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-23 08:40:05.000216+00:00 -> 2026-12-21 08:50:05.000216+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
