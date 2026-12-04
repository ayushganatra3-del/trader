# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T18:04:05.000132+00:00 · 84335 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.73 (-23.27%)

Closed trades 288, win rate 37.5%, fees £7.58, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.32 | -0.03 |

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

Today: 27780 decisions in 2865 calls, $0.3519 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T18:04 | 1 / 1 / 28 | cash |  |
| Breezy | 2026-12-04T18:04 | 0 / 20 / 10 | cash |  |
| Boozy | 2026-12-04T18:04 | 3 / 20 / 7 | cash |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.32 | 20.32 | 30 | 63.3 | 24.10 | 3.59 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.34 | 17.34 | 0 | — | 15.22 | 5.04 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.41 | 3.41 | 0 | — | 3.16 | 0.94 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 100.18 | 0.18 | 71 | 46.5 | 7.07 | 1.39 | -16.12 | 64 |
| 6 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 7.37 | 2.38 | -4.07 | 207 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 99.97 | -0.03 | 0 | — | 1.62 | 0.48 | -12.24 | 1 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 11 | Hold SPY | benchmark | 96.49 | -3.51 | 0 | — | -5.69 | -1.40 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.63 | -4.37 | 289 | 34.6 | 2.16 | 0.75 | -4.98 | 205 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -3.16 | -2.80 | -4.55 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.61 | -7.39 | 0 | — | -10.09 | -2.08 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.69 | -10.31 | 548 | 36.3 | -1.33 | -0.31 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.38 | -10.76 | 20 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 22 | Daily: Bullish score | daily | 83.11 | -16.89 | 24 | 20.8 | -18.23 | -4.36 | -19.03 | 17 |
| 23 | Squeeze breakout · 1h | breakout | 81.16 | -18.84 | 89 | 19.1 | -15.14 | -5.73 | -15.51 | 61 |
| 24 | VWAP reversion · 1h | reversion | 81.13 | -18.87 | 200 | 40.0 | -18.43 | -3.68 | -20.11 | 150 |
| 25 | Opening range 15m | breakout | 80.30 | -19.70 | 713 | 33.9 | -12.71 | -3.36 | -19.41 | 692 |
| 26 | Agent (aggressive) | meta | 79.34 | -20.66 | 131 | 37.4 | -12.34 | -2.99 | -16.94 | 94 |
| 27 | Max aggression: 5-day momentum ⏸ | meta | 78.03 | -21.97 | 30 | 40.0 | -48.70 | -1.89 | -67.33 | 21 |
| 28 | Agent | meta | 76.73 | -23.27 | 288 | 37.5 | -23.55 | -5.01 | -26.29 | 217 |
| 29 | Parabolic SAR · 1h | trend | 75.65 | -24.34 | 251 | 30.7 | -27.11 | -5.91 | -27.31 | 186 |
| 30 | Max aggression: 1-day momentum ⏸ | meta | 74.24 | -25.76 | 38 | 28.9 | -51.91 | -2.95 | -63.62 | 36 |
| 31 | Volume breakout · 1h | breakout | 74.10 | -25.90 | 224 | 34.4 | -17.87 | -7.77 | -20.33 | 62 |
| 32 | Keltner breakout · 1h | breakout | 74.03 | -25.97 | 163 | 25.2 | -24.74 | -5.63 | -25.22 | 139 |
| 33 | Connors RSI(2) · 1h | reversion | 74.00 | -26.00 | 268 | 39.2 | -16.10 | -7.27 | -16.17 | 70 |
| 34 | Ichimoku · 1h | trend | 73.51 | -26.49 | 129 | 15.5 | -25.51 | -6.30 | -26.29 | 94 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.26 | -26.74 | 3 | 0.0 | -21.16 | -2.41 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 72.89 | -27.11 | 105 | 12.4 | -30.12 | -7.78 | -30.36 | 78 |
| 37 | Daily: Momentum burst | daily | 72.10 | -27.90 | 32 | 18.8 | -30.59 | -4.04 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.68 | -28.32 | 300 | 21.3 | -38.99 | -7.00 | -40.11 | 292 |
| 39 | Supertrend · 1h | trend | 67.48 | -32.52 | 244 | 20.9 | -37.95 | -6.79 | -38.37 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.30 | -34.70 | 236 | 24.6 | -34.31 | -8.82 | -34.82 | 192 |
| 41 | RSI momentum · 1h | momentum | 64.28 | -35.72 | 223 | 16.6 | -40.83 | -8.46 | -41.06 | 183 |
| 42 | OBV trend · 1h | momentum | 63.80 | -36.20 | 368 | 19.6 | -37.61 | -8.85 | -37.66 | 193 |
| 43 | EMA 20/50 cross · 1h | trend | 62.70 | -37.30 | 148 | 9.5 | -36.09 | -9.80 | -36.20 | 113 |
| 44 | MACD zero-line · 1h | trend | 62.41 | -37.59 | 223 | 20.6 | -34.94 | -8.56 | -35.09 | 185 |
| 45 | Donchian 20/10 · 1h | breakout | 62.15 | -37.85 | 208 | 17.8 | -39.23 | -8.14 | -40.11 | 187 |
| 46 | Triple EMA stack · 1h | trend | 61.72 | -38.28 | 196 | 14.3 | -36.17 | -8.34 | -36.36 | 143 |
| 47 | Stochastic reversion · 1h | reversion | 61.15 | -38.85 | 463 | 38.7 | -41.33 | -4.50 | -42.88 | 445 |
| 48 | ROC + volume · 1h ⏸ | momentum | 60.73 | -39.27 | 517 | 27.9 | -35.27 | -6.27 | -35.97 | 309 |
| 49 | Heikin-Ashi · 1h | trend | 59.69 | -40.31 | 634 | 23.8 | -44.76 | -8.14 | -45.41 | 605 |
| 50 | Hold BTC | benchmark | 59.45 | -40.55 | 4 | 0.0 | -41.16 | -6.55 | -42.40 | 1 |
| 51 | EMA 9/21 cross · 1h | trend | 59.06 | -40.94 | 344 | 13.1 | -41.06 | -8.63 | -41.94 | 296 |
| 52 | MFI reversion · 1h | reversion | 54.93 | -45.07 | 603 | 32.2 | -44.21 | -6.12 | -44.21 | 201 |
| 53 | MACD cross · 1h | trend | 54.31 | -45.69 | 551 | 22.1 | -54.88 | -9.88 | -55.03 | 491 |
| 54 | CCI reversion · 1h | reversion | 51.53 | -48.47 | 513 | 39.2 | -50.28 | -8.03 | -52.27 | 505 |
| 55 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.51 | -9.41 | -57.19 | 697 |
| 56 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.07 | -9.83 | -59.37 | 600 |
| 57 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -40.32 | -98.94 | 5351 |
| 58 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.71 | -31.06 | -82.85 | 1361 |
| 59 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.97 | -41.20 | -92.97 | 2320 |
| 60 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.10 | -29.02 | -90.10 | 1863 |
| 61 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.25 | -30.38 | -89.26 | 2192 |
| 62 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.88 | -24.48 | -85.88 | 1823 |
| 63 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -43.83 | -97.87 | 3341 |
| 64 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -42.39 | -95.93 | 3251 |
| 65 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.97 | -32.90 | -92.01 | 2132 |
| 66 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.21 | -27.58 | -78.23 | 1494 |
| 67 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -58.50 | -99.74 | 6259 |
| 68 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.22 | -32.17 | -92.22 | 2453 |
| 69 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.36 | -33.75 | -93.40 | 3007 |
| 70 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.35 | -99.78 | 5969 |
| 71 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.30 | -37.13 | -92.30 | 2162 |
| 72 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.07 | -18.35 | -49.07 | 651 |
| 73 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.13 | -21.30 | -78.13 | 1624 |
| 74 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.84 | -11.95 | -60.50 | 1150 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.98 | -47.77 | -96.99 | 3143 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -23.90 | -2.68 | -26.46 | 233 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -60.33 | -99.18 | 5087 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.78 | -21.73 | -68.78 | 1184 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.87 | -38.93 | -93.88 | 2652 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.44 | -5.11 | -42.66 | 445 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.78 | -5.77 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.50 | -28.00 | -81.50 | 1599 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -68.56 | -99.75 | 6415 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.58 | -32.22 | -92.58 | 2511 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.63 | -20.47 | -85.65 | 2041 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.52 | -32.82 | -92.52 | 2162 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -49.62 | -98.34 | 4041 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.02 | -43.19 | -90.02 | 2208 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.83 | -27.47 | -65.83 | 756 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.20 | -22.36 | -69.21 | 1125 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.51 | -20.39 | -86.51 | 1838 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -51.51 | -98.27 | 4399 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.44 | -99.92 | 8113 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -48.26 | -6.75 | -53.77 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T17:45 | Agent | buy | IWM | 15.35 | — | following CCI reversion, Williams %R |
| 2026-12-04T17:40 | Agent (rotation) | buy | SQQQ | 7.98 | — | entry |
| 2026-12-04T17:40 | CCI reversion · 1h | buy | BITX | 3.51 | — | rebalance up |
| 2026-12-04T17:40 | CCI reversion · 1h | buy | AMD | 2.84 | — | rebalance up |
| 2026-12-04T17:40 | CCI reversion · 1h | sell | XRP-USD | 7.29 | -0.42 | stop-loss |
| 2026-12-04T17:40 | Stochastic reversion · 1h | buy | SPY | 2.57 | — | entry |
| 2026-12-04T17:40 | Stochastic reversion · 1h | buy | SOXL | 3.40 | — | entry |
| 2026-12-04T17:40 | Stochastic reversion · 1h | sell | XRP-USD | 5.00 | -0.28 | stop-loss |
| 2026-12-04T17:40 | VWAP reversion · 1h | sell | XRP-USD | 19.48 | -1.05 | stop-loss |
| 2026-12-04T17:40 | Opening range 30m | buy | SQQQ | 22.42 | — | entry signal |
| 2026-12-04T17:30 | MFI reversion · 1h | buy | TSLA | 4.34 | — | entry signal |
| 2026-12-04T17:30 | MFI reversion · 1h | buy | TQQQ | 6.14 | — | entry signal |
| 2026-12-04T17:30 | MFI reversion · 1h | buy | QQQ | 6.14 | — | entry signal |
| 2026-12-04T17:30 | MFI reversion · 1h | buy | NVDA | 6.14 | — | entry signal |
| 2026-12-04T17:30 | MFI reversion · 1h | sell | SQQQ | 5.43 | 0.11 | rebalance down |
| 2026-12-04T17:30 | MFI reversion · 1h | sell | DOGE-USD | 4.99 | -0.10 | rebalance down |
| 2026-12-04T17:30 | MFI reversion · 1h | sell | COIN | 4.90 | -0.02 | rebalance down |
| 2026-12-04T17:30 | MFI reversion · 1h | sell | BITX | 7.43 | -0.38 | rebalance down |
| 2026-12-04T17:30 | CCI reversion · 1h | buy | AMD | 5.81 | — | entry signal |
| 2026-12-04T17:30 | CCI reversion · 1h | sell | XRP-USD | 2.72 | -0.11 | rebalance down |
| 2026-12-04T17:30 | CCI reversion · 1h | sell | META | 3.09 | 0.02 | rebalance down |
| 2026-12-04T17:30 | Stochastic reversion · 1h | buy | QQQ | 3.24 | — | entry signal |
| 2026-12-04T17:30 | Stochastic reversion · 1h | buy | NVDA | 3.24 | — | entry signal |
| 2026-12-04T17:30 | Stochastic reversion · 1h | buy | ETHU | 3.24 | — | entry signal |
| 2026-12-04T17:30 | Stochastic reversion · 1h | buy | AMD | 3.24 | — | entry signal |
| 2026-12-04T17:30 | Stochastic reversion · 1h | sell | META | 3.08 | 0.00 | rebalance down |
| 2026-12-04T17:30 | Stochastic reversion · 1h | sell | ETH-USD | 3.76 | -0.04 | rebalance down |
| 2026-12-04T17:30 | Stochastic reversion · 1h | sell | BTC-USD | 3.66 | -0.09 | rebalance down |
| 2026-12-04T17:30 | MACD cross · 1h | buy | AAPL | 13.56 | — | entry signal |
| 2026-12-04T17:30 | Triple EMA stack · 1h | buy | PLTR | 5.15 | — | rebalance up |
| 2026-12-04T17:30 | Triple EMA stack · 1h | buy | IWM | 5.18 | — | rebalance up |
| 2026-12-04T17:30 | Triple EMA stack · 1h | sell | TSLA | 12.32 | 0.16 | exit signal |
| 2026-12-04T17:30 | Triple EMA stack · 1h | sell | QQQ | 12.38 | -0.02 | exit signal |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | buy | TNA | 8.01 | — | rebalance up |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | buy | PLTR | 7.98 | — | rebalance up |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | buy | LABU | 7.64 | — | rebalance up |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | buy | IWM | 8.33 | — | rebalance up |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | buy | AMD | 8.01 | — | rebalance up |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | sell | TSLA | 3.50 | 0.19 | exit signal |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | sell | TQQQ | 5.92 | -0.04 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 18:04:05.000132+00:00 -> 2026-12-04 18:14:05.000132+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 18:04:05.000132+00:00 -> 2026-12-04 18:14:05.000132+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
