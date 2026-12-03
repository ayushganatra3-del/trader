# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T00:34:05.000162+00:00 · 82191 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.18 (-23.82%)

Closed trades 275, win rate 36.7%, fees £7.34, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-02 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, ET 12%, BH 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-02)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 27.26 · VIX 18.38 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, PLTR 6.4, AMZN 6.2, LABU 5.3, IWM 4.0, META 3.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 495 decisions in 99 calls, $0.0069 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T00:34 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-03T00:34 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-03T00:34 | 3 / 2 / 0 | ETH-USD 75% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.76 | +1.70% | 11 |
| CCI reversion | TNA | 3.50 | +7.76% | 12 |
| Stochastic reversion | LABU | 3.33 | +13.59% | 8 |
| Triple EMA stack | LABU | 3.27 | +11.89% | 9 |
| Williams %R | TNA | 3.13 | +6.80% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.64 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.27 | 16.27 | 0 | — | 14.76 | 4.92 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.79 | 0.82 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.59 | 4.59 | 0 | — | 5.55 | 1.56 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 103.88 | 3.88 | 70 | 45.7 | 11.27 | 1.73 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 99.99 | -0.01 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 4.37 | 1.48 | -4.78 | 208 |
| 10 | Agent (rotation) | meta | 98.42 | -1.58 | 267 | 34.1 | 6.78 | 2.21 | -4.98 | 183 |
| 11 | Hold SPY | benchmark | 97.75 | -2.25 | 0 | — | -4.35 | -1.03 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.16 | -2.83 | 26 | 19.2 | -1.49 | -1.02 | -6.05 | 24 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.21 | -4.79 | 185 | 33.5 | -1.52 | -1.59 | -4.17 | 50 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.00 | -4.06 | -7.38 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.86 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.56 | -6.44 | 0 | — | -8.56 | -1.73 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.14 | -9.86 | 528 | 36.4 | -2.66 | -0.71 | -11.39 | 532 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.71 | -10.91 | 21 |
| 19 | Trend pullback · 1h | trend | 88.61 | -11.39 | 126 | 23.0 | -4.31 | -3.36 | -5.90 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.37 | -4.09 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum | meta | 85.58 | -14.42 | 29 | 41.4 | -43.99 | -1.73 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.66 | -16.34 | 22 | 18.2 | -19.15 | -4.19 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.33 | -1.10 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.26 | -17.74 | 195 | 40.5 | -16.95 | -3.31 | -20.11 | 149 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.90 | -5.90 | -17.01 | 63 |
| 26 | Opening range 15m | breakout | 80.21 | -19.79 | 696 | 33.2 | -15.41 | -4.02 | -21.01 | 692 |
| 27 | Parabolic SAR · 1h | trend | 78.64 | -21.36 | 235 | 29.4 | -25.50 | -5.92 | -28.40 | 183 |
| 28 | Volume breakout · 1h | breakout | 78.39 | -21.61 | 208 | 33.7 | -18.08 | -7.83 | -20.33 | 62 |
| 29 | Agent (aggressive) | meta | 78.22 | -21.78 | 126 | 35.7 | -10.43 | -2.70 | -13.75 | 90 |
| 30 | Agent | meta | 76.18 | -23.82 | 275 | 36.7 | -24.16 | -5.21 | -26.39 | 206 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 76.04 | -23.96 | 3 | 0.0 | -17.71 | -1.91 | -33.66 | 1 |
| 32 | Keltner breakout · 1h | breakout | 75.54 | -24.46 | 154 | 22.7 | -21.64 | -5.30 | -23.80 | 139 |
| 33 | Donchian 55/20 · 1h | breakout | 74.84 | -25.16 | 101 | 11.9 | -25.30 | -6.42 | -27.06 | 75 |
| 34 | Connors RSI(2) · 1h | reversion | 74.46 | -25.54 | 263 | 39.2 | -15.13 | -6.69 | -15.31 | 66 |
| 35 | Max aggression: 1-day momentum | meta | 74.35 | -25.65 | 37 | 29.7 | -50.35 | -2.88 | -63.62 | 36 |
| 36 | ADX DI cross · 1h | trend | 74.03 | -25.97 | 281 | 19.9 | -34.26 | -6.02 | -37.86 | 279 |
| 37 | Ichimoku · 1h | trend | 73.54 | -26.46 | 127 | 15.0 | -25.49 | -6.20 | -27.28 | 97 |
| 38 | Daily: Momentum burst | daily | 72.83 | -27.16 | 32 | 18.8 | -30.64 | -4.09 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.70 | -29.30 | 230 | 18.3 | -34.97 | -6.23 | -40.31 | 213 |
| 40 | Hold BTC | benchmark | 68.89 | -31.11 | 3 | 0.0 | -30.30 | -5.42 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.83 | -31.17 | 228 | 23.2 | -29.48 | -7.62 | -31.28 | 193 |
| 42 | MACD zero-line · 1h | trend | 67.06 | -32.95 | 218 | 20.6 | -31.77 | -7.79 | -35.12 | 193 |
| 43 | OBV trend · 1h | momentum | 66.46 | -33.55 | 352 | 19.0 | -37.43 | -9.35 | -38.74 | 211 |
| 44 | RSI momentum · 1h | momentum | 66.26 | -33.74 | 212 | 15.6 | -39.47 | -8.26 | -41.75 | 191 |
| 45 | Stochastic reversion · 1h | reversion | 66.22 | -33.78 | 439 | 40.1 | -34.27 | -3.57 | -42.29 | 416 |
| 46 | Donchian 20/10 · 1h | breakout | 64.60 | -35.40 | 196 | 16.3 | -34.56 | -7.17 | -39.38 | 187 |
| 47 | EMA 20/50 cross · 1h | trend | 64.08 | -35.92 | 145 | 9.7 | -35.30 | -9.75 | -36.62 | 119 |
| 48 | Triple EMA stack · 1h | trend | 64.02 | -35.98 | 187 | 14.4 | -37.26 | -8.87 | -38.52 | 158 |
| 49 | ROC + volume · 1h | momentum | 63.38 | -36.62 | 501 | 26.7 | -32.09 | -5.72 | -35.57 | 311 |
| 50 | MFI reversion · 1h | reversion | 61.80 | -38.20 | 579 | 32.6 | -35.40 | -5.08 | -39.37 | 191 |
| 51 | Heikin-Ashi · 1h | trend | 61.59 | -38.41 | 614 | 24.1 | -42.86 | -7.82 | -44.93 | 608 |
| 52 | EMA 9/21 cross · 1h | trend | 61.27 | -38.73 | 328 | 12.5 | -36.87 | -7.53 | -41.99 | 299 |
| 53 | MACD cross · 1h | trend | 60.13 | -39.87 | 531 | 22.6 | -48.63 | -8.83 | -52.37 | 492 |
| 54 | Agent (ML meta-label) | meta | 56.04 | -43.96 | 2109 | 25.8 | -21.62 | -2.58 | -27.59 | 262 |
| 55 | CCI reversion · 1h | reversion | 54.82 | -45.18 | 497 | 39.6 | -47.70 | -7.34 | -53.10 | 494 |
| 56 | Bollinger reversion · 1h | reversion | 52.33 | -47.67 | 425 | 36.7 | -37.51 | -4.39 | -42.98 | 432 |
| 57 | VWAP momentum · 1h | momentum | 52.32 | -47.68 | 1196 | 22.7 | -56.86 | -11.25 | -57.23 | 1158 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.06 | -8.98 | -55.91 | 699 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.18 | -8.98 | -58.50 | 574 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -38.56 | -98.90 | 5297 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.02 | -29.20 | -82.04 | 1368 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.38 | -39.56 | -93.38 | 2344 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.62 | -28.13 | -89.71 | 1848 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.16 | -29.73 | -89.21 | 2182 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.95 | -23.40 | -85.99 | 1832 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -42.94 | -97.91 | 3324 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.13 | -41.22 | -96.14 | 3275 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.51 | -32.10 | -92.52 | 2141 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.71 | -29.33 | -79.71 | 1525 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -53.80 | -99.69 | 6177 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.12 | -31.81 | -92.16 | 2442 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.62 | -32.69 | -93.62 | 3059 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.81 | -99.78 | 5938 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.58 | -39.13 | -92.58 | 2165 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.83 | -17.91 | -48.93 | 657 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.70 | -21.24 | -76.75 | 1594 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.04 | -45.21 | -97.04 | 3168 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.07 | -54.88 | -99.07 | 5030 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.89 | -21.50 | -68.03 | 1189 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.89 | -38.59 | -93.95 | 2626 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.42 | -5.16 | -50.76 | 274 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.58 | -28.10 | -81.72 | 1608 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -63.21 | -99.72 | 6351 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.60 | -30.71 | -91.64 | 2463 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.44 | -20.29 | -83.47 | 1981 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.61 | -32.34 | -91.69 | 2127 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.14 | -46.58 | -98.14 | 3977 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.43 | -41.22 | -89.50 | 2141 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.78 | -26.57 | -65.87 | 761 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.77 | -22.64 | -69.88 | 1136 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.76 | -19.54 | -84.76 | 1796 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.03 | -48.33 | -98.04 | 4327 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -81.96 | -99.92 | 8131 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.10 | -5.90 | -51.61 | 305 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T00:00 | Donchian 55/20 · 1h | sell | DOGE-USD | 8.03 | -0.19 | exit signal |
| 2026-12-03T00:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 3.47 | -0.08 | exit signal |
| 2026-12-02T23:25 | CCI reversion · 1h | buy | XRP-USD | 3.15 | — | rebalance up |
| 2026-12-02T23:25 | CCI reversion · 1h | buy | ETH-USD | 4.16 | — | rebalance up |
| 2026-12-02T23:25 | CCI reversion · 1h | sell | DOGE-USD | 6.75 | -0.18 | stop-loss |
| 2026-12-02T23:15 | Stochastic reversion · 1h | sell | XRP-USD | 7.81 | -0.12 | stop-loss |
| 2026-12-02T23:15 | Bollinger reversion · 1h | sell | XRP-USD | 12.93 | -0.32 | stop-loss |
| 2026-12-02T23:05 | Stochastic reversion · 1h | sell | SOL-USD | 9.34 | -0.18 | stop-loss |
| 2026-12-02T23:00 | VWAP reversion · 1h | buy | BTC-USD | 20.58 | — | entry signal |
| 2026-12-02T23:00 | Bollinger reversion · 1h | buy | ETH-USD | 13.12 | — | entry signal |
| 2026-12-02T23:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 18.65 | — | entry signal |
| 2026-12-02T23:00 | Supertrend · 1h | sell | DOGE-USD | 1.00 | -0.02 | exit signal |
| 2026-12-02T22:00 | VWAP momentum · 1h | sell | ETH-USD | 2.85 | -0.04 | exit signal |
| 2026-12-02T22:00 | MACD cross · 1h | sell | ETH-USD | 7.35 | -0.13 | exit signal |
| 2026-12-02T22:00 | EMA 20/50 cross · 1h | sell | SOL-USD | 4.79 | -0.13 | exit signal |
| 2026-12-02T21:55 | CCI reversion · 1h | sell | SOL-USD | 9.05 | -0.19 | stop-loss |
| 2026-12-02T21:55 | Trend pullback · 1h | sell | SOL-USD | 21.76 | -0.52 | stop-loss |
| 2026-12-02T21:35 | CCI reversion · 1h | buy | XRP-USD | 6.38 | — | rebalance up |
| 2026-12-02T21:35 | CCI reversion · 1h | sell | BTC-USD | 6.83 | -0.13 | stop-loss |
| 2026-12-02T21:01 | VWAP momentum · 1h | buy | ETH-USD | 2.89 | — | entry |
| 2026-12-02T21:01 | VWAP momentum · 1h | sell | BTC-USD | 2.49 | -0.02 | exit signal |
| 2026-12-02T20:55 | Agent (rotation) | sell | TSLA | 8.26 | 0.07 | selected signal exited |
| 2026-12-02T20:55 | Day trade: Stocks in Play ORB | sell | LABU | 24.03 | 0.25 | target is flat |
| 2026-12-02T20:55 | Agent | sell | LABU | 15.46 | 0.30 | selected signal exited |
| 2026-12-02T20:55 | MFI reversion · 1h | buy | AAPL | 5.10 | — | entry |
| 2026-12-02T20:55 | MFI reversion · 1h | sell | MSFT | 5.10 | -0.02 | rebalance down |
| 2026-12-02T20:55 | Opening range 30m | sell | TSLA | 22.83 | 0.20 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | UPRO | 6.66 | 0.00 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | TSLA | 6.74 | 0.05 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | TQQQ | 3.88 | -0.02 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | TNA | 6.69 | 0.08 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | TECL | 4.73 | 0.01 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | SPY | 10.02 | 0.00 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | SOXL | 6.58 | -0.03 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | QQQ | 6.68 | -0.02 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | LABU | 8.18 | 0.23 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | IWM | 6.70 | 0.03 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | AMD | 6.70 | 0.00 | end-of-day flatten |
| 2026-12-02T20:45 | MFI reversion · 1h | buy | AMZN | 9.20 | — | entry |
| 2026-12-02T20:45 | MFI reversion · 1h | sell | SQQQ | 3.15 | -0.05 | rebalance down |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 00:34:05.000162+00:00 -> 2026-12-03 00:44:05.000162+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
