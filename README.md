# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-21T13:05:05.000146+00:00 · 107286 ticks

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

Today: 11700 decisions in 2340 calls, $0.1638 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-21T13:05 | 2 / 3 / 0 | DOGE-USD 15% |  |
| Breezy | 2026-12-21T13:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-21T13:05 | 2 / 3 / 0 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.45 | 18.45 | 0 | — | 8.32 | 2.64 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.89 | 2.06 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 0.97 | 0.33 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 14.01 | 4.01 | -4.07 | 224 |
| 5 | Three white soldiers · 1h | momentum | 102.57 | 2.57 | 36 | 27.8 | 6.86 | 1.70 | -3.43 | 20 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 102.51 | 2.51 | 0 | — | -1.70 | -0.22 | -10.18 | 1 |
| 7 | Copy: Insider buying | copy | 102.20 | 2.20 | 86 | 45.3 | 10.51 | 1.70 | -13.58 | 65 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.81 | 0.81 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.94 | -2.06 | 0 | — | -5.27 | -1.07 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.23 | -3.77 | 383 | 36.0 | 1.94 | 0.57 | -9.46 | 240 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.63 | -0.23 | -7.45 | 54 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.27 | -5.73 | 0 | — | -7.07 | -1.24 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.63 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.67 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.48 | -10.11 | 517 |
| 20 | Squeeze breakout · 1h | breakout | 84.71 | -15.29 | 104 | 20.2 | -6.75 | -1.85 | -12.95 | 61 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.03 | -26.65 | 5 |
| 22 | Trend pullback · 1h | trend | 80.81 | -19.19 | 149 | 20.8 | -12.94 | -5.06 | -13.41 | 33 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -5.76 | -1.52 | -11.73 | 84 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.38 | -20.62 | 3 | 0.0 | -7.13 | -0.51 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.29 | -20.71 | 28 | 21.4 | -13.45 | -3.46 | -15.90 | 22 |
| 26 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.18 | -18.78 | 675 |
| 27 | Parabolic SAR · 1h | trend | 75.96 | -24.04 | 300 | 29.0 | -25.51 | -4.19 | -32.64 | 196 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.30 | -4.03 | -23.53 | 207 |
| 29 | VWAP reversion · 1h | reversion | 74.20 | -25.80 | 239 | 40.6 | -22.46 | -3.95 | -24.16 | 132 |
| 30 | Volume breakout · 1h | breakout | 73.21 | -26.79 | 256 | 35.5 | -13.04 | -5.28 | -16.91 | 64 |
| 31 | Keltner breakout · 1h | breakout | 72.03 | -27.97 | 195 | 25.1 | -22.52 | -4.60 | -29.36 | 150 |
| 32 | ADX DI cross · 1h | trend | 70.01 | -29.99 | 364 | 21.4 | -35.48 | -5.57 | -40.34 | 310 |
| 33 | Donchian 55/20 · 1h | breakout | 69.97 | -30.03 | 127 | 14.2 | -26.66 | -6.55 | -29.60 | 88 |
| 34 | Ichimoku · 1h | trend | 69.72 | -30.28 | 147 | 15.0 | -20.69 | -5.18 | -23.10 | 93 |
| 35 | Connors RSI(2) · 1h | reversion | 69.45 | -30.55 | 311 | 39.2 | -15.86 | -7.48 | -15.97 | 88 |
| 36 | Daily: Momentum burst | daily | 68.30 | -31.70 | 41 | 14.6 | -32.49 | -3.87 | -38.38 | 41 |
| 37 | Bollinger breakout · 1h | breakout | 67.73 | -32.27 | 277 | 26.0 | -27.32 | -5.14 | -35.32 | 200 |
| 38 | MACD zero-line · 1h | trend | 67.66 | -32.34 | 254 | 23.2 | -20.71 | -3.75 | -29.06 | 183 |
| 39 | Supertrend · 1h | trend | 66.82 | -33.18 | 284 | 23.2 | -31.28 | -4.88 | -36.37 | 210 |
| 40 | RSI momentum · 1h | momentum | 65.77 | -34.23 | 262 | 17.9 | -34.55 | -6.05 | -40.14 | 183 |
| 41 | Donchian 20/10 · 1h | breakout | 65.14 | -34.86 | 247 | 19.8 | -29.98 | -5.17 | -36.35 | 184 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -37.78 | -1.30 | -55.55 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 62.92 | -37.08 | 178 | 11.2 | -26.70 | -6.08 | -31.63 | 113 |
| 44 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.04 | -67.77 | 23 |
| 45 | Stochastic reversion · 1h | reversion | 61.06 | -38.94 | 602 | 38.2 | -36.34 | -3.59 | -40.72 | 444 |
| 46 | Heikin-Ashi · 1h | trend | 60.59 | -39.41 | 762 | 25.3 | -35.59 | -5.09 | -42.08 | 611 |
| 47 | ROC + volume · 1h | momentum | 59.42 | -40.58 | 612 | 28.3 | -33.94 | -5.14 | -41.83 | 322 |
| 48 | Triple EMA stack · 1h | trend | 59.35 | -40.65 | 239 | 15.5 | -31.79 | -6.56 | -36.35 | 160 |
| 49 | Hold BTC | benchmark | 57.96 | -42.04 | 7 | 14.3 | -45.73 | -5.12 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.19 | -42.81 | 398 | 14.3 | -31.62 | -5.46 | -37.91 | 282 |
| 51 | OBV trend · 1h | momentum | 56.91 | -43.09 | 465 | 19.6 | -42.36 | -8.28 | -45.06 | 220 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.79 | -8.16 | -59.95 | 650 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.21 | -8.45 | -57.13 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -33.19 | -98.93 | 5428 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.81 | -24.57 | -83.22 | 1358 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.45 | -35.74 | -92.59 | 2277 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.32 | -23.93 | -89.52 | 1816 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.94 | -27.72 | -89.12 | 2153 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.50 | -21.59 | -82.58 | 1763 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.48 | -37.87 | -97.54 | 3298 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.89 | -39.77 | -95.93 | 3256 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.97 | -30.21 | -91.97 | 2166 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.26 | -26.92 | -78.29 | 1519 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -46.91 | -99.73 | 6165 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.33 | -6.64 | -54.17 | 490 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.41 | -27.92 | -91.57 | 2420 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.93 | -30.59 | -92.93 | 2967 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.16 | -99.77 | 5830 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.12 | -34.71 | -92.33 | 2105 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.00 | -20.73 | -53.20 | 651 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.44 | -24.89 | -84.61 | 1895 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.16 | -8.81 | -60.09 | 1139 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.32 | -43.27 | -96.38 | 3091 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -27.25 | -2.78 | -34.58 | 207 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.54 | -5.60 | -48.15 | 490 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -48.10 | -99.17 | 5006 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.84 | -20.39 | -69.87 | 1232 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.94 | -36.10 | -94.02 | 2651 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.59 | -4.07 | -41.21 | 431 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.41 | -3.86 | -45.17 | 270 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.48 | -28.58 | -83.04 | 1573 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -51.20 | -99.74 | 6283 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.56 | -27.22 | -92.71 | 2483 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.80 | -21.53 | -86.96 | 1965 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.17 | -26.21 | -91.36 | 2100 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -43.01 | -98.39 | 3989 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.67 | -39.91 | -90.75 | 2251 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.92 | -26.98 | -68.92 | 813 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.94 | -15.97 | -65.14 | 1097 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.12 | -16.51 | -87.26 | 1806 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -41.62 | -98.26 | 4319 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -85.37 | -99.91 | 7940 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.36 | -4.52 | -42.24 | 191 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.77 | -4.66 | -44.18 | 258 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-21T12:00 | Stochastic reversion · 1h | buy | SOL-USD | 6.15 | — | entry signal |
| 2026-12-21T12:00 | Stochastic reversion · 1h | sell | DOGE-USD | 3.07 | -0.03 | rebalance down |
| 2026-12-21T12:00 | Stochastic reversion · 1h | sell | BTC-USD | 3.08 | -0.05 | rebalance down |
| 2026-12-21T12:00 | VWAP reversion · 1h | buy | XRP-USD | 18.58 | — | entry signal |
| 2026-12-21T11:35 | Stochastic reversion · 1h | buy | XRP-USD | 3.01 | — | entry |
| 2026-12-21T11:35 | Stochastic reversion · 1h | buy | DOGE-USD | 5.90 | — | rebalance up |
| 2026-12-21T11:35 | Stochastic reversion · 1h | buy | BTC-USD | 3.11 | — | rebalance up |
| 2026-12-21T11:35 | Stochastic reversion · 1h | sell | SOL-USD | 12.01 | -0.36 | stop-loss |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-23 13:05:05.000146+00:00 -> 2026-12-21 13:15:05.000146+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
