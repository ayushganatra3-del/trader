# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T06:35:05.000138+00:00 · 82505 ticks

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

Today: 5205 decisions in 1041 calls, $0.0728 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T06:35 | 0 / 5 / 0 | cash |  |
| Breezy | 2026-12-03T06:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-03T06:35 | 2 / 3 / 0 | ETH-USD 61% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.72 | 16.72 | 0 | — | 14.76 | 4.92 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.79 | 0.82 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.99 | 4.99 | 0 | — | 5.55 | 1.56 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 104.28 | 4.28 | 70 | 45.7 | 11.27 | 1.73 | -16.77 | 63 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.37 | 0.37 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 4.32 | 1.46 | -4.78 | 208 |
| 10 | Agent (rotation) | meta | 98.66 | -1.34 | 267 | 34.1 | 6.78 | 2.21 | -4.98 | 183 |
| 11 | Hold SPY | benchmark | 98.13 | -1.88 | 0 | — | -4.35 | -1.03 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.43 | -2.57 | 26 | 19.2 | -1.49 | -1.02 | -6.05 | 24 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.21 | -4.79 | 185 | 33.5 | -1.11 | -1.10 | -4.17 | 49 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.00 | -4.06 | -7.38 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.86 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.92 | -6.08 | 0 | — | -8.56 | -1.73 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.14 | -9.86 | 528 | 36.4 | -2.66 | -0.71 | -11.39 | 532 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.71 | -10.91 | 21 |
| 19 | Trend pullback · 1h | trend | 88.61 | -11.39 | 126 | 23.0 | -4.31 | -3.36 | -5.90 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.37 | -4.09 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum | meta | 85.58 | -14.42 | 29 | 41.4 | -43.99 | -1.73 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.74 | -16.26 | 22 | 18.2 | -19.15 | -4.19 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.33 | -1.10 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.22 | -17.78 | 196 | 40.3 | -16.77 | -3.27 | -20.11 | 152 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.01 | -5.93 | -17.17 | 64 |
| 26 | Opening range 15m | breakout | 80.21 | -19.79 | 696 | 33.2 | -15.41 | -4.02 | -21.01 | 692 |
| 27 | Parabolic SAR · 1h | trend | 78.86 | -21.14 | 235 | 29.4 | -25.50 | -5.92 | -28.40 | 183 |
| 28 | Volume breakout · 1h | breakout | 78.54 | -21.46 | 208 | 33.7 | -18.02 | -7.79 | -20.33 | 61 |
| 29 | Agent (aggressive) | meta | 78.22 | -21.78 | 126 | 35.7 | -10.43 | -2.70 | -13.75 | 90 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 76.33 | -23.67 | 3 | 0.0 | -17.71 | -1.91 | -33.66 | 1 |
| 31 | Agent | meta | 76.18 | -23.82 | 275 | 36.7 | -24.29 | -5.26 | -26.41 | 209 |
| 32 | Keltner breakout · 1h | breakout | 75.81 | -24.19 | 154 | 22.7 | -21.64 | -5.30 | -23.80 | 139 |
| 33 | Donchian 55/20 · 1h | breakout | 75.08 | -24.92 | 101 | 11.9 | -25.29 | -6.42 | -27.05 | 75 |
| 34 | Max aggression: 1-day momentum | meta | 74.64 | -25.36 | 37 | 29.7 | -50.35 | -2.88 | -63.62 | 36 |
| 35 | Connors RSI(2) · 1h | reversion | 74.51 | -25.49 | 264 | 39.0 | -15.09 | -6.66 | -15.31 | 66 |
| 36 | ADX DI cross · 1h | trend | 74.30 | -25.70 | 281 | 19.9 | -33.96 | -5.89 | -38.42 | 281 |
| 37 | Ichimoku · 1h | trend | 73.76 | -26.24 | 127 | 15.0 | -25.60 | -6.28 | -26.48 | 95 |
| 38 | Daily: Momentum burst | daily | 72.97 | -27.03 | 32 | 18.8 | -30.64 | -4.09 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.97 | -29.03 | 230 | 18.3 | -34.43 | -6.13 | -39.72 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 69.06 | -30.94 | 228 | 23.2 | -29.51 | -7.62 | -31.28 | 193 |
| 41 | MACD zero-line · 1h | trend | 67.29 | -32.71 | 218 | 20.6 | -31.84 | -7.84 | -35.12 | 193 |
| 42 | Hold BTC | benchmark | 67.10 | -32.90 | 3 | 0.0 | -33.31 | -6.05 | -36.10 | 1 |
| 43 | OBV trend · 1h | momentum | 66.71 | -33.29 | 352 | 19.0 | -37.32 | -9.40 | -38.43 | 210 |
| 44 | RSI momentum · 1h | momentum | 66.51 | -33.49 | 212 | 15.6 | -39.77 | -8.36 | -41.83 | 191 |
| 45 | Stochastic reversion · 1h | reversion | 65.73 | -34.27 | 443 | 39.7 | -35.35 | -3.73 | -42.29 | 414 |
| 46 | Donchian 20/10 · 1h | breakout | 64.81 | -35.19 | 196 | 16.3 | -34.56 | -7.17 | -39.38 | 187 |
| 47 | EMA 20/50 cross · 1h | trend | 64.27 | -35.73 | 145 | 9.7 | -35.49 | -9.85 | -36.67 | 119 |
| 48 | Triple EMA stack · 1h | trend | 64.27 | -35.73 | 187 | 14.4 | -37.34 | -8.93 | -38.46 | 157 |
| 49 | ROC + volume · 1h | momentum | 63.55 | -36.45 | 501 | 26.7 | -32.05 | -5.71 | -35.56 | 310 |
| 50 | MFI reversion · 1h | reversion | 61.89 | -38.11 | 580 | 32.6 | -35.52 | -5.10 | -39.37 | 191 |
| 51 | Heikin-Ashi · 1h | trend | 61.83 | -38.17 | 614 | 24.1 | -43.02 | -7.87 | -44.93 | 609 |
| 52 | EMA 9/21 cross · 1h | trend | 61.51 | -38.49 | 328 | 12.5 | -36.83 | -7.54 | -41.99 | 298 |
| 53 | MACD cross · 1h | trend | 60.34 | -39.66 | 531 | 22.6 | -48.59 | -8.82 | -52.34 | 492 |
| 54 | Agent (ML meta-label) | meta | 56.04 | -43.96 | 2109 | 25.8 | -17.07 | -2.10 | -21.92 | 255 |
| 55 | CCI reversion · 1h | reversion | 54.39 | -45.61 | 501 | 39.3 | -48.29 | -7.48 | -52.97 | 491 |
| 56 | VWAP momentum · 1h | momentum | 52.44 | -47.56 | 1198 | 22.6 | -57.04 | -11.33 | -57.23 | 1162 |
| 57 | Bollinger reversion · 1h | reversion | 51.52 | -48.48 | 430 | 36.3 | -38.87 | -4.61 | -42.95 | 433 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.24 | -9.04 | -55.91 | 698 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.83 | -9.17 | -58.50 | 576 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -39.91 | -98.93 | 5307 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.28 | -29.94 | -82.33 | 1373 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.32 | -39.96 | -93.32 | 2340 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.73 | -28.52 | -89.75 | 1849 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.26 | -30.24 | -89.26 | 2184 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.82 | -23.36 | -85.86 | 1826 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.93 | -44.00 | -97.93 | 3327 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.08 | -41.78 | -96.08 | 3283 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.35 | -31.81 | -92.35 | 2131 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.42 | -29.15 | -79.42 | 1519 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.70 | -56.79 | -99.71 | 6195 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.30 | -32.82 | -92.30 | 2444 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.62 | -32.69 | -93.62 | 3059 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.09 | -99.78 | 5940 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.62 | -39.61 | -92.62 | 2168 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.71 | -17.82 | -48.78 | 656 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.69 | -21.29 | -76.69 | 1587 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.99 | -44.98 | -96.99 | 3159 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.08 | -56.67 | -99.08 | 5039 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.96 | -21.64 | -67.96 | 1187 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.02 | -39.84 | -94.02 | 2628 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.59 | -5.36 | -50.76 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.61 | -28.37 | -81.61 | 1601 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -67.78 | -99.73 | 6362 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.68 | -31.17 | -91.70 | 2471 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.67 | -20.62 | -83.72 | 1988 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.83 | -33.46 | -91.85 | 2124 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.21 | -49.28 | -98.22 | 3990 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.62 | -42.98 | -89.62 | 2154 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.65 | -26.48 | -65.65 | 752 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.50 | -22.38 | -69.62 | 1133 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.16 | -19.96 | -85.33 | 1815 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.08 | -50.70 | -98.11 | 4337 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -86.98 | -99.92 | 8124 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.17 | -5.91 | -51.61 | 305 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-03T02:00 | VWAP momentum · 1h | buy | BTC-USD | 2.85 | — | entry signal |
| 2026-12-03T01:00 | Stochastic reversion · 1h | buy | SOL-USD | 8.28 | — | entry signal |
| 2026-12-03T01:00 | Stochastic reversion · 1h | buy | DOGE-USD | 8.28 | — | entry signal |
| 2026-12-03T01:00 | VWAP reversion · 1h | sell | BTC-USD | 20.48 | -0.11 | exit signal |
| 2026-12-03T01:00 | Bollinger reversion · 1h | buy | XRP-USD | 12.97 | — | entry signal |
| 2026-12-03T00:00 | Donchian 55/20 · 1h | sell | DOGE-USD | 8.03 | -0.19 | exit signal |
| 2026-12-03T00:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 3.47 | -0.08 | exit signal |
| 2026-12-02T23:25 | CCI reversion · 1h | buy | XRP-USD | 3.15 | — | rebalance up |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 06:35:05.000138+00:00 -> 2026-12-03 06:45:05.000138+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
