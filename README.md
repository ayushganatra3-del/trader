# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-20T16:40:05.000139+00:00 · 106070 ticks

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

Today: 14880 decisions in 2976 calls, $0.2078 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-20T16:40 | 1 / 4 / 0 | ETH-USD 14% |  |
| Breezy | 2026-12-20T16:40 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-20T16:40 | 2 / 3 / 0 | ETH-USD 69% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| RSI(14) reversion | ETHU | 2.73 | +9.64% | 5 |
| MFI reversion | BITX | 2.58 | +12.92% | 7 |
| RSI(14) reversion | BITX | 2.20 | +8.00% | 5 |
| EMA 9/21 cross | AMD | 1.99 | +8.96% | 4 |
| Opening range 15m | GOOGL | 1.93 | +3.26% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.62 | 18.62 | 0 | — | 8.32 | 2.66 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.89 | 2.07 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 0.97 | 0.34 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.85 | 4.00 | -4.07 | 224 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.65 | 2.65 | 0 | — | -1.70 | -0.22 | -10.18 | 1 |
| 6 | Three white soldiers · 1h | momentum | 102.60 | 2.60 | 36 | 27.8 | 7.13 | 1.78 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.34 | 2.34 | 86 | 45.3 | 7.88 | 1.34 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.95 | 0.95 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -5.27 | -1.08 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.24 | -3.76 | 383 | 36.0 | 2.95 | 0.81 | -9.49 | 232 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.63 | -0.23 | -7.45 | 54 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.40 | -5.60 | 0 | — | -7.07 | -1.25 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.64 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.48 | -10.11 | 517 |
| 20 | Squeeze breakout · 1h | breakout | 84.80 | -15.20 | 104 | 20.2 | -6.84 | -1.90 | -12.53 | 60 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.04 | -26.65 | 5 |
| 22 | Trend pullback · 1h | trend | 82.44 | -17.56 | 144 | 21.5 | -12.50 | -6.33 | -12.59 | 32 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -5.76 | -1.53 | -11.73 | 84 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.49 | -20.52 | 3 | 0.0 | -7.13 | -0.51 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.35 | -20.65 | 28 | 21.4 | -13.45 | -3.49 | -15.90 | 22 |
| 26 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.21 | -18.79 | 675 |
| 27 | Parabolic SAR · 1h | trend | 76.12 | -23.88 | 299 | 29.1 | -25.38 | -4.20 | -32.64 | 196 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.83 | -4.20 | -23.53 | 207 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.18 | -3.93 | -24.16 | 130 |
| 30 | Volume breakout · 1h | breakout | 73.31 | -26.69 | 256 | 35.5 | -15.12 | -6.01 | -18.16 | 67 |
| 31 | Keltner breakout · 1h | breakout | 72.12 | -27.88 | 195 | 25.1 | -23.20 | -4.77 | -29.36 | 157 |
| 32 | Connors RSI(2) · 1h | reversion | 70.63 | -29.37 | 306 | 39.5 | -14.71 | -7.17 | -14.92 | 82 |
| 33 | ADX DI cross · 1h | trend | 70.19 | -29.81 | 362 | 21.5 | -35.37 | -5.59 | -40.34 | 309 |
| 34 | Donchian 55/20 · 1h | breakout | 70.05 | -29.95 | 127 | 14.2 | -26.66 | -6.61 | -29.60 | 88 |
| 35 | Ichimoku · 1h | trend | 69.80 | -30.20 | 147 | 15.0 | -20.69 | -5.23 | -23.10 | 93 |
| 36 | Daily: Momentum burst | daily | 68.40 | -31.60 | 41 | 14.6 | -32.49 | -3.91 | -38.38 | 41 |
| 37 | Bollinger breakout · 1h | breakout | 67.81 | -32.19 | 277 | 26.0 | -27.59 | -5.24 | -35.19 | 205 |
| 38 | MACD zero-line · 1h | trend | 67.81 | -32.19 | 253 | 23.3 | -20.63 | -3.77 | -29.06 | 182 |
| 39 | Supertrend · 1h | trend | 66.93 | -33.08 | 283 | 23.0 | -31.21 | -4.91 | -36.37 | 210 |
| 40 | RSI momentum · 1h | momentum | 65.88 | -34.12 | 261 | 18.0 | -34.51 | -6.09 | -40.15 | 183 |
| 41 | Donchian 20/10 · 1h | breakout | 65.23 | -34.77 | 247 | 19.8 | -31.40 | -5.50 | -36.87 | 189 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -37.78 | -1.31 | -55.55 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 63.35 | -36.65 | 175 | 10.3 | -26.19 | -6.00 | -31.57 | 113 |
| 44 | Stochastic reversion · 1h | reversion | 62.26 | -37.74 | 600 | 38.3 | -34.86 | -3.42 | -40.75 | 439 |
| 45 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.06 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 60.94 | -39.06 | 758 | 25.5 | -36.00 | -5.21 | -42.08 | 614 |
| 47 | Hold BTC | benchmark | 59.85 | -40.15 | 7 | 14.3 | -43.34 | -4.74 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 59.60 | -40.40 | 236 | 15.7 | -33.05 | -6.95 | -36.71 | 163 |
| 49 | ROC + volume · 1h | momentum | 59.51 | -40.49 | 611 | 28.3 | -34.85 | -5.37 | -42.14 | 332 |
| 50 | EMA 9/21 cross · 1h | trend | 57.38 | -42.62 | 396 | 14.4 | -32.16 | -5.64 | -38.65 | 286 |
| 51 | OBV trend · 1h | momentum | 57.24 | -42.76 | 460 | 19.8 | -43.39 | -8.63 | -45.70 | 221 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.76 | -7.95 | -60.74 | 651 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.26 | -8.10 | -57.13 | 590 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -34.37 | -98.92 | 5444 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.52 | -25.17 | -82.98 | 1358 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.43 | -37.04 | -92.44 | 2283 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.02 | -24.08 | -89.23 | 1813 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.93 | -28.41 | -88.95 | 2156 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.01 | -22.04 | -83.19 | 1786 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.44 | -38.79 | -97.46 | 3303 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.91 | -40.83 | -95.91 | 3264 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.21 | -32.40 | -92.21 | 2185 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.09 | -27.27 | -78.29 | 1526 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -48.72 | -99.71 | 6141 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.40 | -6.72 | -54.68 | 493 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.48 | -28.68 | -91.53 | 2428 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.24 | -32.05 | -93.25 | 3000 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.35 | -99.77 | 5835 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.17 | -36.23 | -92.18 | 2113 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.56 | -20.88 | -52.41 | 646 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.39 | -25.29 | -84.40 | 1890 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.69 | -8.77 | -60.09 | 1137 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.40 | -45.92 | -96.40 | 3108 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.04 | -4.03 | -40.88 | 212 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -40.12 | -5.20 | -48.15 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.12 | -50.17 | -99.12 | 4999 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.01 | -20.69 | -70.04 | 1239 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.05 | -37.74 | -94.06 | 2662 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.43 | -3.81 | -41.29 | 423 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.70 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.76 | -29.61 | -82.94 | 1582 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -53.91 | -99.72 | 6281 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.21 | -27.51 | -92.26 | 2473 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.10 | -21.56 | -86.25 | 1951 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.74 | -26.34 | -90.76 | 2083 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.30 | -45.49 | -98.30 | 3980 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.58 | -40.96 | -90.58 | 2246 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.27 | -28.81 | -68.71 | 817 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.72 | -16.65 | -65.27 | 1109 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.55 | -16.27 | -86.75 | 1790 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.20 | -43.55 | -98.20 | 4319 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -97.80 | -99.91 | 7954 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.95 | -4.47 | -42.21 | 191 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.35 | -4.95 | -44.98 | 272 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-20T16:00 | Triple EMA stack · 1h | sell | DOGE-USD | 3.61 | 0.14 | exit signal |
| 2026-12-20T16:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 1.98 | 0.08 | exit signal |
| 2026-12-20T15:00 | Donchian 55/20 · 1h | sell | ETH-USD | 5.28 | 0.33 | exit signal |
| 2026-12-20T15:00 | OBV trend · 1h | sell | DOGE-USD | 4.33 | -0.10 | exit signal |
| 2026-12-20T15:00 | RSI momentum · 1h | sell | ETH-USD | 1.71 | 0.02 | exit signal |
| 2026-12-20T15:00 | RSI momentum · 1h | sell | DOGE-USD | 3.39 | 0.13 | exit signal |
| 2026-12-20T15:00 | ROC + volume · 1h | buy | SOL-USD | 2.98 | — | entry signal |
| 2026-12-20T15:00 | Trend pullback · 1h | sell | ETH-USD | 16.52 | -0.37 | exit signal |
| 2026-12-20T15:00 | Trend pullback · 1h | sell | DOGE-USD | 20.43 | -0.44 | exit signal |
| 2026-12-20T15:00 | Supertrend · 1h | sell | ETH-USD | 2.91 | 0.04 | exit signal |
| 2026-12-20T15:00 | Supertrend · 1h | sell | DOGE-USD | 2.65 | 0.09 | exit signal |
| 2026-12-20T15:00 | Supertrend · 1h | sell | BTC-USD | 2.58 | 0.03 | exit signal |
| 2026-12-20T14:55 | Ichimoku · 1h | sell | DOGE-USD | 7.58 | -0.18 | stop-loss |
| 2026-12-20T14:55 | ADX DI cross · 1h | sell | DOGE-USD | 4.91 | -0.13 | stop-loss |
| 2026-12-20T14:55 | Parabolic SAR · 1h | sell | DOGE-USD | 7.42 | -0.19 | stop-loss |
| 2026-12-20T14:35 | Agent (rotation) | sell | DOGE-USD | 7.81 | -0.23 | selected signal exited |
| 2026-12-20T14:35 | Squeeze breakout · 1h | sell | DOGE-USD | 19.22 | -0.56 | stop-loss |
| 2026-12-20T14:35 | Keltner breakout · 1h | sell | SOL-USD | 3.91 | -0.10 | stop-loss |
| 2026-12-20T14:35 | Bollinger breakout · 1h | sell | SOL-USD | 3.68 | -0.10 | stop-loss |
| 2026-12-20T14:35 | Bollinger breakout · 1h | sell | DOGE-USD | 3.67 | -0.11 | stop-loss |
| 2026-12-20T14:35 | Donchian 55/20 · 1h | sell | DOGE-USD | 3.54 | -0.10 | stop-loss |
| 2026-12-20T14:35 | Donchian 20/10 · 1h | sell | DOGE-USD | 3.34 | -0.10 | stop-loss |
| 2026-12-20T14:35 | OBV trend · 1h | sell | XRP-USD | 1.55 | -0.04 | stop-loss |
| 2026-12-20T14:35 | OBV trend · 1h | sell | ETH-USD | 3.75 | -0.08 | stop-loss |
| 2026-12-20T14:35 | OBV trend · 1h | sell | BTC-USD | 3.31 | -0.08 | stop-loss |
| 2026-12-20T14:35 | ROC + volume · 1h | sell | XRP-USD | 2.65 | -0.06 | stop-loss |
| 2026-12-20T14:35 | ROC + volume · 1h | sell | SOL-USD | 2.65 | -0.07 | stop-loss |
| 2026-12-20T14:35 | ROC + volume · 1h | sell | DOGE-USD | 2.64 | -0.08 | stop-loss |
| 2026-12-20T14:35 | Trend pullback · 1h | buy | DOGE-USD | 4.16 | — | rebalance up |
| 2026-12-20T14:35 | Trend pullback · 1h | sell | XRP-USD | 16.52 | -0.39 | stop-loss |
| 2026-12-20T14:35 | Trend pullback · 1h | sell | BTC-USD | 16.55 | -0.42 | stop-loss |
| 2026-12-20T14:35 | Heikin-Ashi · 1h | sell | SOL-USD | 4.96 | -0.13 | stop-loss |
| 2026-12-20T14:35 | ADX DI cross · 1h | sell | XRP-USD | 4.06 | -0.10 | stop-loss |
| 2026-12-20T14:35 | ADX DI cross · 1h | sell | BTC-USD | 4.06 | -0.10 | stop-loss |
| 2026-12-20T14:35 | Parabolic SAR · 1h | sell | ETH-USD | 9.35 | -0.22 | stop-loss |
| 2026-12-20T14:35 | Parabolic SAR · 1h | sell | BTC-USD | 5.07 | -0.13 | stop-loss |
| 2026-12-20T14:35 | Triple EMA stack · 1h | sell | ETH-USD | 3.43 | -0.08 | stop-loss |
| 2026-12-20T14:35 | EMA 9/21 cross · 1h | sell | ETH-USD | 1.22 | -0.03 | stop-loss |
| 2026-12-20T14:00 | Agent (rotation) | buy | DOGE-USD | 8.04 | — | entry |
| 2026-12-20T14:00 | Squeeze breakout · 1h | buy | DOGE-USD | 19.78 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-22 16:40:05.000139+00:00 -> 2026-12-20 16:50:05.000139+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
