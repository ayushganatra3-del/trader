# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T23:40:05.000144+00:00 · 102218 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.69 (-25.31%)

Closed trades 353, win rate 39.4%, fees £8.83, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-17 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-17)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 27.38 · VIX 20.32 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.5, META 6.3, AMD 4.3, LABU 4.2, QQQ 3.4, AMZN 3.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 50184 decisions in 4221 calls, $0.6192 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T23:40 | 0 / 0 / 5 | cash |  |
| Breezy | 2026-12-17T23:40 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-17T23:40 | 4 / 1 / 0 | ETH-USD 74% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| MFI reversion | BITX | 2.00 | +9.64% | 8 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 116.54 | 16.54 | 0 | — | 6.48 | 2.15 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.97 | 12.97 | 52 | 42.3 | 8.49 | 1.82 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.12 | 5.12 | 37 | 54.1 | -0.08 | 0.19 | -20.87 | 26 |
| 4 | Three white soldiers · 1h | momentum | 104.58 | 4.58 | 35 | 25.7 | 8.87 | 2.20 | -4.14 | 22 |
| 5 | Gap and go | momentum | 103.91 | 3.91 | 302 | 36.1 | 13.48 | 3.87 | -4.07 | 223 |
| 6 | Copy: Insider buying | copy | 102.02 | 2.02 | 86 | 45.3 | 3.38 | 0.69 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.30 | 0.30 | 0 | — | 1.36 | 0.41 | -11.91 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Daily: SMA 20/50 cross · AAPL | daily | 99.77 | -0.23 | 0 | — | -4.41 | -0.98 | -10.18 | 0 |
| 11 | Hold SPY | benchmark | 96.91 | -3.09 | 0 | — | -6.34 | -1.39 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.33 | -3.67 | 370 | 35.1 | -7.54 | -1.17 | -12.88 | 246 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.51 | -6.49 | 58 | 25.9 | -12.27 | -1.62 | -27.00 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 92.86 | -7.14 | 0 | — | -8.53 | -1.59 | -14.21 | 1 |
| 16 | Day trade: Stocks in Play ORB | daytrade | 92.84 | -7.16 | 229 | 33.6 | -3.54 | -2.01 | -7.39 | 49 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.91 | -14.09 | 636 | 36.2 | -4.19 | -1.17 | -10.11 | 497 |
| 20 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -8.89 | -5.95 | -10.05 | 23 |
| 21 | Squeeze breakout · 1h | breakout | 83.81 | -16.19 | 101 | 19.8 | -8.66 | -2.46 | -13.28 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -7.54 | -2.14 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 77.91 | -22.09 | 27 | 22.2 | -15.01 | -3.92 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.54 | -22.46 | 3 | 0.0 | -9.35 | -0.83 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 75.59 | -24.41 | 289 | 28.7 | -24.77 | -4.09 | -33.80 | 195 |
| 27 | Opening range 15m | breakout | 75.45 | -24.55 | 829 | 33.8 | -14.71 | -3.91 | -18.79 | 653 |
| 28 | Agent | meta | 74.69 | -25.31 | 353 | 39.4 | -19.75 | -4.20 | -23.53 | 220 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 74.42 | -25.58 | 241 | 34.0 | -16.04 | -6.76 | -18.15 | 62 |
| 31 | Keltner breakout · 1h | breakout | 71.37 | -28.63 | 187 | 25.7 | -25.24 | -5.33 | -29.44 | 152 |
| 32 | Connors RSI(2) · 1h | reversion | 71.27 | -28.73 | 295 | 39.3 | -13.76 | -6.71 | -13.76 | 70 |
| 33 | ADX DI cross · 1h | trend | 68.86 | -31.14 | 345 | 20.3 | -37.57 | -6.15 | -41.89 | 306 |
| 34 | Max aggression: 1-day momentum | meta | 68.75 | -31.25 | 45 | 28.9 | -39.81 | -1.45 | -57.01 | 34 |
| 35 | Ichimoku · 1h | trend | 68.74 | -31.26 | 145 | 14.5 | -24.77 | -6.58 | -26.13 | 93 |
| 36 | Donchian 55/20 · 1h | breakout | 68.27 | -31.73 | 122 | 13.1 | -30.66 | -7.93 | -32.31 | 87 |
| 37 | Daily: Momentum burst | daily | 67.16 | -32.84 | 41 | 14.6 | -33.72 | -4.34 | -38.38 | 31 |
| 38 | Bollinger breakout · 1h | breakout | 66.72 | -33.28 | 269 | 25.3 | -28.86 | -5.61 | -35.19 | 197 |
| 39 | MACD zero-line · 1h | trend | 66.28 | -33.72 | 247 | 21.9 | -24.43 | -4.66 | -30.20 | 187 |
| 40 | Supertrend · 1h | trend | 65.79 | -34.21 | 275 | 21.5 | -32.19 | -5.12 | -38.09 | 212 |
| 41 | Max aggression: 5-day momentum | meta | 65.75 | -34.25 | 36 | 33.3 | -55.16 | -2.04 | -67.77 | 23 |
| 42 | RSI momentum · 1h | momentum | 64.52 | -35.48 | 252 | 16.7 | -36.57 | -6.65 | -41.62 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 64.17 | -35.84 | 237 | 19.4 | -30.59 | -5.38 | -36.38 | 179 |
| 44 | Stochastic reversion · 1h | reversion | 61.89 | -38.11 | 595 | 37.8 | -35.37 | -3.49 | -41.36 | 443 |
| 45 | EMA 20/50 cross · 1h | trend | 61.55 | -38.45 | 174 | 9.8 | -30.97 | -7.42 | -33.30 | 116 |
| 46 | Heikin-Ashi · 1h | trend | 60.61 | -39.39 | 740 | 24.6 | -39.41 | -5.88 | -44.44 | 613 |
| 47 | ROC + volume · 1h | momentum | 58.35 | -41.65 | 591 | 27.1 | -36.71 | -5.80 | -42.60 | 323 |
| 48 | Triple EMA stack · 1h | trend | 58.14 | -41.86 | 228 | 13.6 | -36.62 | -7.90 | -38.88 | 159 |
| 49 | Hold BTC | benchmark | 57.25 | -42.75 | 7 | 14.3 | -45.49 | -5.21 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 56.22 | -43.78 | 384 | 13.5 | -35.30 | -6.39 | -40.16 | 287 |
| 51 | OBV trend · 1h | momentum | 55.97 | -44.03 | 441 | 18.8 | -45.32 | -9.17 | -47.15 | 215 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.96 | -8.29 | -61.11 | 655 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.90 | -8.21 | -58.06 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.03 | -36.80 | -99.05 | 5424 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.79 | -25.92 | -83.84 | 1348 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.60 | -38.06 | -92.79 | 2244 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.47 | -24.77 | -89.95 | 1807 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.22 | -29.24 | -89.53 | 2135 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.76 | -22.94 | -84.29 | 1734 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.57 | -40.11 | -97.64 | 3284 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.87 | -40.68 | -95.87 | 3189 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.51 | -31.40 | -92.51 | 2144 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.66 | -28.07 | -79.17 | 1496 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -51.33 | -99.73 | 6122 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -50.22 | -7.18 | -55.11 | 499 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.74 | -28.75 | -92.10 | 2406 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.35 | -32.41 | -93.35 | 2942 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -59.06 | -99.77 | 5790 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.12 | -36.01 | -92.12 | 2098 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.72 | -20.94 | -51.97 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.91 | -23.94 | -83.03 | 1824 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.43 | -9.89 | -61.98 | 1143 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.57 | -46.62 | -96.57 | 3055 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.96 | -4.04 | -40.94 | 225 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -40.19 | -5.20 | -48.15 | 486 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -52.43 | -99.17 | 4976 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.93 | -20.87 | -70.03 | 1223 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.25 | -37.48 | -94.25 | 2640 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.29 | -3.80 | -41.30 | 430 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.66 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.45 | -29.10 | -82.51 | 1556 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -58.45 | -99.75 | 6262 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.61 | -28.60 | -92.61 | 2487 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.65 | -22.34 | -86.65 | 1953 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.28 | -28.21 | -91.55 | 2074 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -46.94 | -98.35 | 3950 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.48 | -40.69 | -90.57 | 2220 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.61 | -27.84 | -67.61 | 803 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.49 | -16.76 | -66.36 | 1081 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.59 | -16.48 | -86.85 | 1789 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.30 | -45.32 | -98.30 | 4314 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -100.31 | -99.91 | 7892 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.88 | -3.97 | -42.25 | 200 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.47 | -5.32 | -46.67 | 284 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T23:40 | Connors RSI(2) · 1h | sell | ETH-USD | 17.37 | -0.59 | stop-loss |
| 2026-12-17T23:40 | Donchian 55/20 · 1h | sell | DOGE-USD | 8.26 | -0.32 | stop-loss |
| 2026-12-17T23:40 | OBV trend · 1h | sell | SOL-USD | 6.80 | -0.15 | stop-loss |
| 2026-12-17T23:40 | OBV trend · 1h | sell | BTC-USD | 6.80 | -0.15 | stop-loss |
| 2026-12-17T23:40 | Parabolic SAR · 1h | buy | XRP-USD | 4.24 | — | rebalance up |
| 2026-12-17T23:40 | Parabolic SAR · 1h | sell | DOGE-USD | 9.05 | -0.33 | stop-loss |
| 2026-12-17T23:40 | Triple EMA stack · 1h | sell | SOL-USD | 4.70 | -0.12 | stop-loss |
| 2026-12-17T23:40 | EMA 20/50 cross · 1h | sell | SOL-USD | 4.27 | -0.10 | stop-loss |
| 2026-12-17T23:40 | EMA 20/50 cross · 1h | sell | BTC-USD | 4.30 | -0.09 | stop-loss |
| 2026-12-17T23:35 | ROC + volume · 1h | sell | ETH-USD | 2.26 | -0.08 | stop-loss |
| 2026-12-17T23:35 | ROC + volume · 1h | sell | BTC-USD | 2.27 | -0.07 | stop-loss |
| 2026-12-17T23:35 | Triple EMA stack · 1h | sell | BTC-USD | 2.93 | -0.07 | stop-loss |
| 2026-12-17T23:25 | Bollinger breakout · 1h | sell | BTC-USD | 3.44 | -0.00 | stop-loss |
| 2026-12-17T23:25 | ROC + volume · 1h | sell | XRP-USD | 2.30 | 0.01 | stop-loss |
| 2026-12-17T23:20 | Keltner breakout · 1h | sell | ETH-USD | 3.68 | 0.06 | stop-loss |
| 2026-12-17T23:20 | Bollinger breakout · 1h | sell | ETH-USD | 4.86 | -0.11 | stop-loss |
| 2026-12-17T23:20 | ROC + volume · 1h | sell | SOL-USD | 2.28 | -0.06 | stop-loss |
| 2026-12-17T23:20 | ROC + volume · 1h | sell | DOGE-USD | 2.28 | -0.04 | stop-loss |
| 2026-12-17T23:05 | Keltner breakout · 1h | sell | SOL-USD | 3.68 | -0.00 | stop-loss |
| 2026-12-17T23:00 | Connors RSI(2) · 1h | buy | ETH-USD | 17.97 | — | entry signal |
| 2026-12-17T23:00 | Volume breakout · 1h | sell | ETH-USD | 5.25 | -0.07 | exit signal |
| 2026-12-17T23:00 | Heikin-Ashi · 1h | sell | XRP-USD | 1.47 | -0.03 | exit signal |
| 2026-12-17T23:00 | Heikin-Ashi · 1h | sell | ETH-USD | 3.71 | -0.06 | exit signal |
| 2026-12-17T23:00 | MACD zero-line · 1h | sell | BTC-USD | 3.85 | 0.02 | exit signal |
| 2026-12-17T22:30 | Keltner breakout · 1h | sell | DOGE-USD | 3.69 | 0.06 | stop-loss |
| 2026-12-17T22:30 | Bollinger breakout · 1h | sell | DOGE-USD | 3.45 | 0.06 | stop-loss |
| 2026-12-17T22:25 | Keltner breakout · 1h | sell | XRP-USD | 3.70 | -0.03 | stop-loss |
| 2026-12-17T21:00 | Heikin-Ashi · 1h | buy | XRP-USD | 1.50 | — | entry |
| 2026-12-17T21:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 1.50 | -0.01 | exit signal |
| 2026-12-17T20:55 | Agent (rotation) | sell | PLTR | 7.98 | 0.02 | selected signal exited |
| 2026-12-17T20:55 | Agent (rotation) | sell | NVDA | 5.29 | 0.32 | rebalance down |
| 2026-12-17T20:55 | Day trade: Stocks in Play ORB | sell | TNA | 23.10 | 0.23 | target is flat |
| 2026-12-17T20:55 | Day trade: Stocks in Play ORB | sell | TECL | 23.87 | 1.16 | target is flat |
| 2026-12-17T20:55 | Day trade: Stocks in Play ORB | sell | SPY | 22.93 | 0.22 | target is flat |
| 2026-12-17T20:55 | Day trade: Stocks in Play ORB | sell | IWM | 22.93 | 0.01 | target is flat |
| 2026-12-17T20:55 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | TQQQ | 112.97 | 3.18 | target is flat |
| 2026-12-17T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | TQQQ | 105.12 | 2.68 | target is flat |
| 2026-12-17T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | TQQQ | 87.71 | -0.53 | target is flat |
| 2026-12-17T20:55 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 93.51 | 4.43 | target is flat |
| 2026-12-17T20:55 | Agent | sell | BITX | 14.88 | -0.07 | selected signal exited |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 23:40:05.000144+00:00 -> 2026-12-17 23:50:05.000144+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
