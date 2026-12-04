# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T06:35:05.000139+00:00 · 83752 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.65 (-23.35%)

Closed trades 285, win rate 36.8%, fees £7.53, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-04 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-03)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.46 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, LABU 5.5, PLTR 5.0, AMZN 4.5, IWM 4.0, AMD 3.6

### AI bees (Jev: typesafe/jev-1.13)

Today: 5580 decisions in 1116 calls, $0.0782 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T06:35 | 3 / 2 / 0 | cash |  |
| Breezy | 2026-12-04T06:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-04T06:35 | 4 / 1 / 0 | BTC-USD 55% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | TNA | 3.62 | +9.11% | 13 |
| CCI reversion | IWM | 3.57 | +2.06% | 12 |
| Stochastic reversion | LABU | 3.50 | +15.73% | 8 |
| Stochastic reversion | TNA | 3.49 | +11.81% | 12 |
| Williams %R | IWM | 3.33 | +1.90% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.97 | 20.97 | 30 | 63.3 | 24.68 | 3.64 | -7.40 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.51 | 16.51 | 0 | — | 13.92 | 4.64 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.54 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.71 | 4.71 | 71 | 46.5 | 11.47 | 2.18 | -16.12 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.84 | 3.83 | 0 | — | 3.13 | 0.93 | -6.60 | 0 |
| 6 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 7.11 | 2.32 | -4.07 | 206 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.41 | 0.41 | 0 | — | 1.47 | 0.44 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 98.26 | -1.74 | 288 | 34.7 | 5.80 | 1.90 | -4.98 | 203 |
| 11 | Hold SPY | benchmark | 98.26 | -1.74 | 0 | — | -4.37 | -1.04 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 96.95 | -3.05 | 48 | 27.1 | -4.53 | -0.47 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.22 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.20 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 190 | 33.2 | -3.17 | -2.79 | -4.55 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.57 | -5.43 | 0 | — | -8.58 | -1.74 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 93.19 | -6.81 | 29 | 41.4 | -37.55 | -1.22 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.16 | -9.84 | 547 | 36.4 | -0.81 | -0.15 | -10.32 | 534 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.31 | -10.76 | 20 |
| 20 | Trend pullback · 1h | trend | 88.51 | -11.49 | 126 | 23.0 | -4.32 | -3.37 | -6.20 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.22 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 84.01 | -15.99 | 22 | 18.2 | -17.57 | -4.15 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -0.99 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.70 | -3.49 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.16 | -5.61 | -16.04 | 64 |
| 26 | Parabolic SAR · 1h | trend | 80.29 | -19.71 | 242 | 31.4 | -23.93 | -5.57 | -27.24 | 185 |
| 27 | Opening range 15m | breakout | 80.24 | -19.76 | 713 | 33.9 | -12.82 | -3.36 | -19.41 | 691 |
| 28 | Max aggression: 1-day momentum | meta | 80.02 | -19.98 | 37 | 29.7 | -47.18 | -2.53 | -63.62 | 35 |
| 29 | Agent (aggressive) | meta | 79.13 | -20.87 | 130 | 36.9 | -12.86 | -3.11 | -17.16 | 95 |
| 30 | Volume breakout · 1h | breakout | 78.11 | -21.89 | 220 | 35.0 | -17.97 | -7.76 | -20.33 | 61 |
| 31 | Agent | meta | 76.65 | -23.35 | 285 | 36.8 | -24.19 | -5.14 | -26.65 | 219 |
| 32 | Keltner breakout · 1h | breakout | 76.52 | -23.48 | 158 | 24.1 | -20.28 | -4.92 | -22.94 | 140 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.18 | -23.82 | 3 | 0.0 | -18.37 | -2.03 | -33.66 | 1 |
| 34 | Daily: Momentum burst | daily | 74.91 | -25.09 | 32 | 18.8 | -28.23 | -3.65 | -35.32 | 27 |
| 35 | Donchian 55/20 · 1h | breakout | 74.82 | -25.18 | 101 | 11.9 | -27.29 | -7.20 | -28.58 | 78 |
| 36 | ADX DI cross · 1h | trend | 74.72 | -25.29 | 293 | 21.2 | -36.80 | -6.55 | -40.14 | 289 |
| 37 | Connors RSI(2) · 1h | reversion | 74.61 | -25.39 | 266 | 39.5 | -15.60 | -6.96 | -15.84 | 68 |
| 38 | Ichimoku · 1h | trend | 74.04 | -25.96 | 128 | 15.6 | -25.33 | -6.19 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 70.00 | -30.00 | 235 | 19.1 | -35.02 | -6.28 | -38.37 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 67.72 | -32.28 | 232 | 24.1 | -31.21 | -8.11 | -32.53 | 193 |
| 41 | OBV trend · 1h | momentum | 67.55 | -32.45 | 356 | 19.1 | -35.45 | -8.80 | -37.09 | 199 |
| 42 | RSI momentum · 1h | momentum | 66.83 | -33.17 | 214 | 15.4 | -38.51 | -8.07 | -40.11 | 185 |
| 43 | ROC + volume · 1h | momentum | 65.05 | -34.95 | 510 | 27.8 | -31.37 | -5.56 | -35.35 | 313 |
| 44 | Triple EMA stack · 1h | trend | 65.01 | -34.99 | 188 | 14.4 | -33.93 | -8.02 | -35.86 | 148 |
| 45 | Donchian 20/10 · 1h | breakout | 64.92 | -35.08 | 201 | 17.4 | -35.48 | -7.48 | -40.44 | 187 |
| 46 | EMA 20/50 cross · 1h | trend | 64.77 | -35.23 | 145 | 9.7 | -33.64 | -9.22 | -34.66 | 113 |
| 47 | Stochastic reversion · 1h | reversion | 63.77 | -36.23 | 458 | 39.1 | -38.53 | -4.11 | -42.88 | 429 |
| 48 | MACD zero-line · 1h | trend | 62.82 | -37.18 | 222 | 20.7 | -33.59 | -8.13 | -34.27 | 186 |
| 49 | Hold BTC | benchmark | 62.04 | -37.96 | 4 | 0.0 | -38.70 | -6.20 | -41.40 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 61.56 | -38.44 | 335 | 12.5 | -38.39 | -8.11 | -42.39 | 297 |
| 51 | Heikin-Ashi · 1h | trend | 59.77 | -40.23 | 633 | 23.9 | -44.83 | -8.08 | -45.15 | 605 |
| 52 | MFI reversion · 1h | reversion | 57.00 | -43.00 | 595 | 32.4 | -41.42 | -5.71 | -42.04 | 197 |
| 53 | MACD cross · 1h | trend | 55.62 | -44.38 | 545 | 22.4 | -51.83 | -9.51 | -52.40 | 485 |
| 54 | CCI reversion · 1h | reversion | 53.59 | -46.41 | 508 | 39.4 | -48.56 | -7.61 | -52.27 | 498 |
| 55 | VWAP momentum · 1h | momentum | 51.95 | -48.05 | 1226 | 23.1 | -57.67 | -11.54 | -58.64 | 1148 |
| 56 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.69 | -8.91 | -57.10 | 693 |
| 57 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.00 | -9.30 | -57.95 | 585 |
| 58 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -39.73 | -98.94 | 5345 |
| 59 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.40 | -30.30 | -82.40 | 1359 |
| 60 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.16 | -40.80 | -93.16 | 2334 |
| 61 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.90 | -28.73 | -89.90 | 1863 |
| 62 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.16 | -30.02 | -89.16 | 2196 |
| 63 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.97 | -23.46 | -85.97 | 1828 |
| 64 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.86 | -43.00 | -97.86 | 3336 |
| 65 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.01 | -41.52 | -96.01 | 3275 |
| 66 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.12 | -32.47 | -92.12 | 2144 |
| 67 | Agent (ML meta-label) | meta | 50.30 | -49.70 | 2209 | 25.3 | -19.10 | -2.31 | -22.64 | 253 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.42 | -27.25 | -78.71 | 1497 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -55.56 | -99.73 | 6209 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.06 | -32.22 | -92.06 | 2446 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.54 | -32.85 | -93.54 | 3018 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -60.69 | -99.78 | 5944 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.23 | -36.02 | -92.48 | 2168 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.95 | -18.14 | -48.95 | 651 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.50 | -21.23 | -76.50 | 1600 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.91 | -45.63 | -96.92 | 3144 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.14 | -57.67 | -99.15 | 5059 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.85 | -21.63 | -67.85 | 1179 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.81 | -38.55 | -93.81 | 2645 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.40 | -4.56 | -42.10 | 437 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.50 | -5.29 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.94 | -27.58 | -81.00 | 1598 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -64.63 | -99.75 | 6363 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.21 | -31.68 | -92.25 | 2485 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.27 | -19.88 | -85.64 | 2012 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.13 | -32.47 | -92.20 | 2140 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.27 | -46.71 | -98.28 | 3997 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.65 | -43.02 | -89.65 | 2188 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.74 | -26.69 | -65.81 | 757 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.29 | -22.02 | -69.60 | 1130 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.55 | -19.96 | -86.28 | 1809 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.21 | -49.22 | -98.22 | 4345 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -87.16 | -99.92 | 8094 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.26 | -6.34 | -53.82 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T06:00 | Stochastic reversion · 1h | sell | XRP-USD | 7.68 | -0.25 | stop-loss |
| 2026-12-04T06:00 | MACD cross · 1h | sell | XRP-USD | 6.87 | -0.17 | exit signal |
| 2026-12-04T06:00 | MACD cross · 1h | sell | ETH-USD | 6.72 | -0.33 | stop-loss |
| 2026-12-04T05:50 | Agent (ML meta-label) | sell | XRP-USD | 12.55 | -0.08 | selected signal exited |
| 2026-12-04T05:45 | Agent (ML meta-label) | buy | XRP-USD | 4.18 | — | rebalance up |
| 2026-12-04T05:45 | Agent (ML meta-label) | sell | BTC-USD | 10.05 | -0.04 | selected signal exited |
| 2026-12-04T05:40 | Agent (ML meta-label) | buy | BTC-USD | 10.08 | — | entry |
| 2026-12-04T05:40 | Agent (ML meta-label) | sell | ETH-USD | 10.09 | -0.10 | selected signal exited |
| 2026-12-04T05:25 | Agent (ML meta-label) | buy | ETH-USD | 10.19 | — | entry |
| 2026-12-04T05:20 | Agent (ML meta-label) | buy | XRP-USD | 8.45 | — | entry |
| 2026-12-04T05:05 | Agent (ML meta-label) | sell | BTC-USD | 12.60 | -0.12 | selected signal exited |
| 2026-12-04T05:00 | Agent (ML meta-label) | sell | XRP-USD | 10.04 | -0.09 | selected signal exited |
| 2026-12-04T05:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 3.76 | -0.10 | exit signal |
| 2026-12-04T05:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 2.73 | -0.09 | exit signal |
| 2026-12-04T04:55 | Agent (ML meta-label) | buy | XRP-USD | 10.13 | — | entry |
| 2026-12-04T04:50 | Agent (ML meta-label) | buy | BTC-USD | 4.25 | — | rebalance up |
| 2026-12-04T04:50 | Agent (ML meta-label) | sell | XRP-USD | 8.42 | -0.05 | selected signal exited |
| 2026-12-04T04:50 | Agent (ML meta-label) | sell | ETH-USD | 8.40 | -0.07 | selected signal exited |
| 2026-12-04T04:45 | Agent (ML meta-label) | buy | XRP-USD | 8.48 | — | entry |
| 2026-12-04T04:45 | Agent (ML meta-label) | buy | ETH-USD | 8.48 | — | entry |
| 2026-12-04T04:45 | Agent (ML meta-label) | buy | BTC-USD | 8.48 | — | entry |
| 2026-12-04T04:05 | Agent (ML meta-label) | sell | XRP-USD | 10.12 | -0.09 | selected signal exited |
| 2026-12-04T04:05 | Agent (ML meta-label) | sell | BTC-USD | 10.13 | -0.08 | selected signal exited |
| 2026-12-04T04:00 | Agent (ML meta-label) | buy | XRP-USD | 10.20 | — | entry |
| 2026-12-04T04:00 | Agent (ML meta-label) | buy | BTC-USD | 10.20 | — | entry |
| 2026-12-04T04:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 3.99 | -0.13 | exit signal |
| 2026-12-04T03:56 | Agent (ML meta-label) | sell | BTC-USD | 12.68 | -0.11 | selected signal exited |
| 2026-12-04T03:50 | Agent (ML meta-label) | buy | BTC-USD | 12.78 | — | entry |
| 2026-12-04T03:45 | Agent (ML meta-label) | sell | XRP-USD | 8.49 | -0.06 | selected signal exited |
| 2026-12-04T03:45 | Agent (ML meta-label) | sell | DOGE-USD | 8.49 | -0.05 | selected signal exited |
| 2026-12-04T03:45 | Agent (ML meta-label) | sell | BTC-USD | 8.51 | -0.08 | selected signal exited |
| 2026-12-04T03:40 | Agent (ML meta-label) | buy | XRP-USD | 8.55 | — | entry |
| 2026-12-04T03:40 | Agent (ML meta-label) | buy | DOGE-USD | 8.55 | — | entry |
| 2026-12-04T03:40 | Agent (ML meta-label) | sell | BTC-USD | 4.21 | -0.03 | rebalance down |
| 2026-12-04T03:35 | Agent (ML meta-label) | buy | BTC-USD | 12.84 | — | entry |
| 2026-12-04T03:30 | Agent (ML meta-label) | sell | BTC-USD | 12.80 | -0.05 | selected signal exited |
| 2026-12-04T03:25 | Agent (ML meta-label) | buy | BTC-USD | 12.85 | — | entry |
| 2026-12-04T03:20 | Agent (ML meta-label) | sell | XRP-USD | 12.82 | -0.08 | selected signal exited |
| 2026-12-04T03:05 | Agent (ML meta-label) | buy | XRP-USD | 5.54 | — | rebalance up |
| 2026-12-04T03:05 | Agent (ML meta-label) | sell | ETH-USD | 6.41 | -0.02 | selected signal exited |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 06:35:05.000139+00:00 -> 2026-12-04 06:45:05.000139+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 06:35:05.000139+00:00 -> 2026-12-04 06:45:05.000139+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
