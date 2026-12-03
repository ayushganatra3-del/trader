# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T09:35:05.000135+00:00 · 82650 ticks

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
| Copy: Insider buying | 2026-12-03 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, ET 12%, BH 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-02)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.38 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, PLTR 6.4, AMZN 6.2, LABU 5.3, IWM 4.0, META 3.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 7380 decisions in 1476 calls, $0.1032 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T09:35 | 0 / 2 / 3 | cash |  |
| Breezy | 2026-12-03T09:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-03T09:35 | 0 / 5 / 0 | cash |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.69 | 16.69 | 0 | — | 14.76 | 4.92 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.79 | 0.82 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.97 | 4.97 | 0 | — | 5.55 | 1.56 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 104.26 | 4.26 | 70 | 45.7 | 11.27 | 1.73 | -16.77 | 63 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.35 | 0.35 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 4.33 | 1.46 | -4.78 | 208 |
| 10 | Agent (rotation) | meta | 98.65 | -1.35 | 267 | 34.1 | 6.78 | 2.21 | -4.98 | 183 |
| 11 | Hold SPY | benchmark | 98.10 | -1.90 | 0 | — | -4.35 | -1.03 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.41 | -2.58 | 26 | 19.2 | -1.49 | -1.02 | -6.05 | 24 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.21 | -4.79 | 185 | 33.5 | -1.34 | -1.38 | -4.17 | 50 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.00 | -4.06 | -7.38 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.86 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.90 | -6.10 | 0 | — | -8.56 | -1.73 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.14 | -9.86 | 528 | 36.4 | -2.66 | -0.71 | -11.39 | 532 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.71 | -10.91 | 21 |
| 19 | Trend pullback · 1h | trend | 88.61 | -11.39 | 126 | 23.0 | -4.31 | -3.36 | -5.90 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.37 | -4.09 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum | meta | 85.58 | -14.42 | 29 | 41.4 | -43.99 | -1.73 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.74 | -16.26 | 22 | 18.2 | -19.15 | -4.19 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.33 | -1.10 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.22 | -17.78 | 196 | 40.3 | -17.17 | -3.36 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.01 | -5.93 | -17.17 | 64 |
| 26 | Opening range 15m | breakout | 80.21 | -19.79 | 696 | 33.2 | -15.41 | -4.02 | -21.01 | 692 |
| 27 | Parabolic SAR · 1h | trend | 78.84 | -21.16 | 235 | 29.4 | -25.50 | -5.92 | -28.40 | 183 |
| 28 | Volume breakout · 1h | breakout | 78.53 | -21.47 | 208 | 33.7 | -18.08 | -7.83 | -20.33 | 62 |
| 29 | Agent (aggressive) | meta | 78.22 | -21.78 | 126 | 35.7 | -10.43 | -2.70 | -13.75 | 90 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 76.31 | -23.69 | 3 | 0.0 | -17.71 | -1.91 | -33.66 | 1 |
| 31 | Agent | meta | 76.18 | -23.82 | 275 | 36.7 | -24.16 | -5.21 | -26.39 | 206 |
| 32 | Keltner breakout · 1h | breakout | 75.80 | -24.20 | 154 | 22.7 | -21.64 | -5.30 | -23.80 | 139 |
| 33 | Donchian 55/20 · 1h | breakout | 75.07 | -24.93 | 101 | 11.9 | -25.29 | -6.42 | -27.05 | 75 |
| 34 | Max aggression: 1-day momentum | meta | 74.62 | -25.38 | 37 | 29.7 | -50.35 | -2.88 | -63.62 | 36 |
| 35 | Connors RSI(2) · 1h | reversion | 74.51 | -25.49 | 264 | 39.0 | -15.09 | -6.66 | -15.31 | 66 |
| 36 | ADX DI cross · 1h | trend | 74.28 | -25.72 | 281 | 19.9 | -34.14 | -5.93 | -38.42 | 283 |
| 37 | Ichimoku · 1h | trend | 73.74 | -26.26 | 127 | 15.0 | -25.60 | -6.28 | -26.48 | 95 |
| 38 | Daily: Momentum burst | daily | 72.97 | -27.04 | 32 | 18.8 | -30.64 | -4.09 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.95 | -29.05 | 230 | 18.3 | -34.28 | -6.10 | -38.98 | 208 |
| 40 | Bollinger breakout · 1h | breakout | 69.05 | -30.95 | 228 | 23.2 | -29.51 | -7.62 | -31.28 | 193 |
| 41 | MACD zero-line · 1h | trend | 67.27 | -32.73 | 218 | 20.6 | -31.86 | -7.85 | -35.12 | 193 |
| 42 | OBV trend · 1h | momentum | 66.70 | -33.30 | 352 | 19.0 | -37.58 | -9.50 | -38.53 | 210 |
| 43 | RSI momentum · 1h | momentum | 66.50 | -33.50 | 212 | 15.6 | -39.62 | -8.32 | -41.75 | 191 |
| 44 | Stochastic reversion · 1h | reversion | 64.90 | -35.10 | 444 | 39.6 | -36.10 | -3.83 | -42.29 | 418 |
| 45 | Donchian 20/10 · 1h | breakout | 64.80 | -35.20 | 196 | 16.3 | -34.56 | -7.17 | -39.38 | 187 |
| 46 | Hold BTC | benchmark | 64.48 | -35.52 | 3 | 0.0 | -36.35 | -6.35 | -36.68 | 1 |
| 47 | EMA 20/50 cross · 1h | trend | 64.26 | -35.74 | 145 | 9.7 | -35.42 | -9.90 | -36.28 | 119 |
| 48 | Triple EMA stack · 1h | trend | 64.25 | -35.75 | 187 | 14.4 | -37.55 | -9.04 | -38.41 | 157 |
| 49 | ROC + volume · 1h | momentum | 63.54 | -36.46 | 501 | 26.7 | -32.05 | -5.72 | -35.56 | 310 |
| 50 | MFI reversion · 1h | reversion | 61.88 | -38.12 | 580 | 32.6 | -35.60 | -5.12 | -39.42 | 191 |
| 51 | Heikin-Ashi · 1h | trend | 61.81 | -38.19 | 614 | 24.1 | -43.02 | -7.87 | -44.93 | 609 |
| 52 | EMA 9/21 cross · 1h | trend | 61.49 | -38.51 | 328 | 12.5 | -36.84 | -7.54 | -42.00 | 298 |
| 53 | MACD cross · 1h | trend | 60.32 | -39.68 | 531 | 22.6 | -48.61 | -8.83 | -52.35 | 492 |
| 54 | Agent (ML meta-label) | meta | 56.04 | -43.96 | 2109 | 25.8 | -22.33 | -2.72 | -26.31 | 250 |
| 55 | CCI reversion · 1h | reversion | 54.38 | -45.62 | 501 | 39.3 | -48.29 | -7.48 | -52.97 | 491 |
| 56 | VWAP momentum · 1h | momentum | 52.43 | -47.57 | 1198 | 22.6 | -57.07 | -11.34 | -57.23 | 1163 |
| 57 | Bollinger reversion · 1h | reversion | 51.18 | -48.82 | 430 | 36.3 | -39.30 | -4.67 | -42.95 | 435 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.34 | -9.07 | -55.95 | 704 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.28 | -9.29 | -58.50 | 577 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -39.99 | -98.93 | 5312 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.12 | -29.48 | -82.14 | 1370 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.22 | -39.30 | -93.22 | 2333 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.73 | -28.52 | -89.74 | 1847 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.13 | -29.86 | -89.13 | 2179 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.79 | -23.33 | -85.83 | 1825 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.94 | -44.12 | -97.94 | 3327 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.00 | -40.78 | -96.00 | 3262 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.28 | -31.75 | -92.28 | 2128 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.09 | -28.52 | -79.09 | 1511 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -58.46 | -99.71 | 6208 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.17 | -32.37 | -92.17 | 2437 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.63 | -32.68 | -93.63 | 3059 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -60.68 | -99.78 | 5936 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.60 | -39.39 | -92.60 | 2166 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.66 | -17.80 | -48.66 | 655 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.49 | -21.16 | -76.49 | 1584 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.94 | -43.85 | -96.94 | 3151 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.11 | -59.07 | -99.11 | 5041 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.87 | -21.56 | -67.87 | 1186 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.95 | -39.48 | -93.95 | 2623 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.59 | -5.36 | -50.76 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.41 | -28.16 | -81.41 | 1597 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -70.01 | -99.74 | 6363 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.86 | -31.90 | -91.86 | 2470 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -84.28 | -20.96 | -84.29 | 1992 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.01 | -33.72 | -92.01 | 2129 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.23 | -49.61 | -98.23 | 3992 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.61 | -42.80 | -89.61 | 2147 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.58 | -26.38 | -65.58 | 752 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.31 | -22.13 | -69.47 | 1131 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.75 | -20.21 | -85.75 | 1820 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.13 | -51.68 | -98.13 | 4339 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -89.57 | -99.92 | 8113 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.28 | -5.93 | -51.65 | 307 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T09:20 | Stochastic reversion · 1h | sell | BTC-USD | 7.09 | -0.22 | stop-loss |
| 2026-12-03T09:00 | Bollinger reversion · 1h | buy | XRP-USD | 12.88 | — | entry signal |
| 2026-12-03T09:00 | Bollinger reversion · 1h | buy | DOGE-USD | 12.88 | — | entry signal |
| 2026-12-03T07:00 | Stochastic reversion · 1h | buy | XRP-USD | 7.30 | — | entry signal |
| 2026-12-03T07:00 | Stochastic reversion · 1h | buy | SOL-USD | 7.30 | — | entry signal |
| 2026-12-03T07:00 | Stochastic reversion · 1h | buy | ETH-USD | 7.30 | — | entry signal |
| 2026-12-03T07:00 | Stochastic reversion · 1h | buy | DOGE-USD | 7.30 | — | entry signal |
| 2026-12-03T07:00 | Stochastic reversion · 1h | buy | BTC-USD | 7.30 | — | entry signal |
| 2026-12-03T05:25 | Stochastic reversion · 1h | sell | SOL-USD | 8.09 | -0.20 | stop-loss |
| 2026-12-03T05:25 | Stochastic reversion · 1h | sell | ETH-USD | 10.83 | -0.27 | stop-loss |
| 2026-12-03T05:25 | Stochastic reversion · 1h | sell | DOGE-USD | 8.11 | -0.17 | stop-loss |
| 2026-12-03T05:25 | Bollinger reversion · 1h | sell | XRP-USD | 12.84 | -0.23 | stop-loss |
| 2026-12-03T05:25 | Bollinger reversion · 1h | sell | ETH-USD | 12.81 | -0.24 | stop-loss |
| 2026-12-03T05:20 | CCI reversion · 1h | sell | SOL-USD | 13.51 | -0.25 | stop-loss |
| 2026-12-03T05:20 | Bollinger reversion · 1h | buy | XRP-USD | 4.33 | — | rebalance up |
| 2026-12-03T05:20 | Bollinger reversion · 1h | buy | ETH-USD | 4.33 | — | rebalance up |
| 2026-12-03T05:20 | Bollinger reversion · 1h | sell | SOL-USD | 10.26 | -0.21 | stop-loss |
| 2026-12-03T05:20 | Bollinger reversion · 1h | sell | DOGE-USD | 8.57 | -0.19 | stop-loss |
| 2026-12-03T05:05 | MFI reversion · 1h | sell | ETH-USD | 12.12 | -0.29 | stop-loss |
| 2026-12-03T05:05 | CCI reversion · 1h | buy | SOL-USD | 4.59 | — | rebalance up |
| 2026-12-03T05:05 | CCI reversion · 1h | sell | ETH-USD | 7.73 | -0.11 | stop-loss |
| 2026-12-03T05:05 | CCI reversion · 1h | sell | BTC-USD | 8.77 | -0.17 | stop-loss |
| 2026-12-03T05:00 | VWAP momentum · 1h | sell | BTC-USD | 2.78 | -0.05 | exit signal |
| 2026-12-03T04:45 | CCI reversion · 1h | buy | SOL-USD | 2.82 | — | rebalance up |
| 2026-12-03T04:45 | CCI reversion · 1h | sell | XRP-USD | 7.79 | -0.08 | stop-loss |
| 2026-12-03T04:45 | Stochastic reversion · 1h | sell | BTC-USD | 9.40 | -0.16 | stop-loss |
| 2026-12-03T04:45 | Bollinger reversion · 1h | buy | SOL-USD | 6.27 | — | rebalance up |
| 2026-12-03T04:45 | Bollinger reversion · 1h | sell | BTC-USD | 8.66 | -0.18 | stop-loss |
| 2026-12-03T04:00 | CCI reversion · 1h | buy | SOL-USD | 6.35 | — | entry signal |
| 2026-12-03T04:00 | CCI reversion · 1h | sell | XRP-USD | 3.13 | -0.02 | rebalance down |
| 2026-12-03T04:00 | CCI reversion · 1h | sell | ETH-USD | 3.22 | -0.01 | rebalance down |
| 2026-12-03T04:00 | VWAP momentum · 1h | buy | BTC-USD | 2.82 | — | entry signal |
| 2026-12-03T03:01 | VWAP momentum · 1h | sell | BTC-USD | 2.82 | -0.03 | exit signal |
| 2026-12-03T02:00 | CCI reversion · 1h | buy | BTC-USD | 8.94 | — | entry signal |
| 2026-12-03T02:00 | Bollinger reversion · 1h | buy | SOL-USD | 4.20 | — | entry signal |
| 2026-12-03T02:00 | Bollinger reversion · 1h | buy | DOGE-USD | 8.76 | — | entry signal |
| 2026-12-03T02:00 | Bollinger reversion · 1h | sell | XRP-USD | 4.21 | -0.01 | rebalance down |
| 2026-12-03T02:00 | Bollinger reversion · 1h | sell | ETH-USD | 4.40 | 0.00 | rebalance down |
| 2026-12-03T02:00 | Bollinger reversion · 1h | sell | BTC-USD | 4.35 | -0.05 | rebalance down |
| 2026-12-03T02:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 18.55 | -0.11 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 09:35:05.000135+00:00 -> 2026-12-03 09:45:05.000135+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
