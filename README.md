# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T18:35:05.000107+00:00 · 84364 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.79 (-23.21%)

Closed trades 288, win rate 37.5%, fees £7.61, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 30.71 | -0.05 |
| LABU | 15.49 | +0.14 |
| TNA | 30.58 | -0.07 |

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

Today: 30384 decisions in 2952 calls, $0.3824 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T18:35 | 2 / 14 / 14 | AMD 19% |  |
| Breezy | 2026-12-04T18:35 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-04T18:35 | 3 / 25 / 2 | cash |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.08 | 20.09 | 30 | 63.3 | 23.74 | 3.54 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.22 | 17.21 | 0 | — | 14.99 | 4.99 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.32 | 3.32 | 0 | — | 2.96 | 0.89 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 100.37 | 0.37 | 71 | 46.5 | 7.17 | 1.41 | -16.12 | 64 |
| 6 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 7.37 | 2.38 | -4.07 | 207 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.07 | 0.07 | 0 | — | 1.62 | 0.48 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Hold SPY | benchmark | 96.56 | -3.44 | 0 | — | -5.71 | -1.40 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 12 | Agent (rotation) | meta | 95.90 | -4.10 | 289 | 34.6 | 2.35 | 0.81 | -4.98 | 205 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -3.16 | -2.80 | -4.55 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.70 | -7.30 | 0 | — | -10.09 | -2.08 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.64 | -10.36 | 548 | 36.3 | -1.40 | -0.33 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.38 | -10.76 | 20 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.19 | -16.81 | 24 | 20.8 | -18.17 | -4.34 | -19.03 | 17 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 23 | VWAP reversion · 1h | reversion | 81.13 | -18.87 | 200 | 40.0 | -18.43 | -3.68 | -20.11 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 81.12 | -18.88 | 89 | 19.1 | -15.55 | -5.85 | -15.85 | 62 |
| 25 | Opening range 15m | breakout | 80.26 | -19.74 | 713 | 33.9 | -12.78 | -3.38 | -19.41 | 692 |
| 26 | Agent (aggressive) | meta | 79.14 | -20.86 | 131 | 37.4 | -12.55 | -3.05 | -16.94 | 96 |
| 27 | Max aggression: 5-day momentum ⏸ | meta | 78.03 | -21.97 | 30 | 40.0 | -48.34 | -1.87 | -67.33 | 21 |
| 28 | Agent | meta | 76.79 | -23.21 | 288 | 37.5 | -23.51 | -5.00 | -26.29 | 219 |
| 29 | Parabolic SAR · 1h | trend | 75.69 | -24.31 | 251 | 30.7 | -27.14 | -5.91 | -27.31 | 186 |
| 30 | Max aggression: 1-day momentum ⏸ | meta | 74.24 | -25.76 | 38 | 28.9 | -51.58 | -2.93 | -63.62 | 36 |
| 31 | Volume breakout · 1h | breakout | 74.21 | -25.79 | 224 | 34.4 | -17.79 | -7.72 | -20.33 | 62 |
| 32 | Connors RSI(2) · 1h | reversion | 74.18 | -25.82 | 268 | 39.2 | -15.93 | -7.19 | -16.17 | 70 |
| 33 | Keltner breakout · 1h | breakout | 74.17 | -25.83 | 163 | 25.2 | -24.40 | -5.57 | -25.08 | 138 |
| 34 | Ichimoku · 1h | trend | 73.67 | -26.33 | 129 | 15.5 | -25.38 | -6.26 | -26.29 | 94 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.11 | -26.89 | 3 | 0.0 | -21.40 | -2.44 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 73.03 | -26.96 | 105 | 12.4 | -30.04 | -7.78 | -30.36 | 78 |
| 37 | Daily: Momentum burst | daily | 72.56 | -27.44 | 32 | 18.8 | -30.21 | -3.99 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.75 | -28.25 | 300 | 21.3 | -39.15 | -7.03 | -40.29 | 293 |
| 39 | Supertrend · 1h | trend | 67.57 | -32.43 | 244 | 20.9 | -37.93 | -6.79 | -38.37 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.38 | -34.62 | 236 | 24.6 | -34.25 | -8.82 | -34.82 | 192 |
| 41 | RSI momentum · 1h | momentum | 64.48 | -35.52 | 223 | 16.6 | -40.65 | -8.45 | -41.01 | 183 |
| 42 | OBV trend · 1h | momentum | 63.77 | -36.23 | 370 | 19.5 | -37.43 | -8.86 | -37.63 | 193 |
| 43 | EMA 20/50 cross · 1h | trend | 62.74 | -37.26 | 148 | 9.5 | -36.05 | -9.78 | -36.26 | 113 |
| 44 | MACD zero-line · 1h | trend | 62.41 | -37.59 | 223 | 20.6 | -34.94 | -8.56 | -35.09 | 185 |
| 45 | Donchian 20/10 · 1h | breakout | 62.21 | -37.78 | 208 | 17.8 | -39.26 | -8.15 | -40.14 | 187 |
| 46 | Triple EMA stack · 1h | trend | 61.79 | -38.21 | 196 | 14.3 | -36.34 | -8.35 | -36.56 | 144 |
| 47 | Stochastic reversion · 1h | reversion | 61.15 | -38.85 | 464 | 38.6 | -41.32 | -4.50 | -42.88 | 445 |
| 48 | ROC + volume · 1h ⏸ | momentum | 60.73 | -39.27 | 517 | 27.9 | -35.28 | -6.28 | -35.99 | 309 |
| 49 | Heikin-Ashi · 1h | trend | 59.66 | -40.34 | 634 | 23.8 | -44.73 | -8.12 | -45.41 | 604 |
| 50 | EMA 9/21 cross · 1h | trend | 59.34 | -40.66 | 344 | 13.1 | -40.86 | -8.63 | -41.94 | 297 |
| 51 | Hold BTC ⏸ | benchmark | 58.73 | -41.27 | 5 | 0.0 | -41.75 | -6.59 | -43.10 | 1 |
| 52 | MFI reversion · 1h | reversion | 54.83 | -45.17 | 606 | 32.0 | -44.60 | -6.16 | -44.68 | 201 |
| 53 | MACD cross · 1h | trend | 54.24 | -45.76 | 552 | 22.1 | -54.89 | -9.84 | -54.94 | 490 |
| 54 | CCI reversion · 1h | reversion | 51.34 | -48.66 | 513 | 39.2 | -50.51 | -8.06 | -52.27 | 505 |
| 55 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.52 | -9.38 | -57.10 | 702 |
| 56 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.04 | -9.83 | -59.54 | 600 |
| 57 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -40.34 | -98.94 | 5347 |
| 58 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.73 | -31.20 | -82.86 | 1362 |
| 59 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.98 | -41.24 | -92.98 | 2321 |
| 60 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.06 | -28.93 | -90.07 | 1861 |
| 61 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.26 | -30.38 | -89.26 | 2192 |
| 62 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.86 | -24.48 | -85.86 | 1823 |
| 63 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.86 | -43.83 | -97.86 | 3341 |
| 64 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.98 | -42.78 | -95.98 | 3245 |
| 65 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.01 | -33.03 | -92.04 | 2128 |
| 66 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.24 | -27.54 | -78.24 | 1494 |
| 67 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -58.57 | -99.74 | 6260 |
| 68 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.20 | -32.17 | -92.21 | 2453 |
| 69 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.32 | -33.65 | -93.36 | 3003 |
| 70 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.28 | -99.79 | 5981 |
| 71 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.29 | -37.13 | -92.29 | 2161 |
| 72 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.88 | -18.24 | -48.88 | 649 |
| 73 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.13 | -21.40 | -78.13 | 1629 |
| 74 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.80 | -11.97 | -60.51 | 1151 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.98 | -47.77 | -96.98 | 3142 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.43 | -3.46 | -31.25 | 246 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -60.23 | -99.18 | 5103 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.85 | -21.68 | -68.85 | 1185 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.88 | -38.92 | -93.88 | 2652 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.46 | -5.11 | -42.95 | 447 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -45.22 | -5.80 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.53 | -28.00 | -81.53 | 1600 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -68.52 | -99.76 | 6423 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.58 | -32.19 | -92.61 | 2514 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.62 | -20.49 | -85.67 | 2044 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.48 | -32.78 | -92.50 | 2160 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -49.63 | -98.35 | 4051 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.99 | -43.17 | -90.00 | 2208 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.97 | -27.48 | -65.97 | 758 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.20 | -22.36 | -69.21 | 1125 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.27 | -20.45 | -86.30 | 1842 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -51.49 | -98.27 | 4403 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.48 | -99.92 | 8123 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -48.44 | -6.77 | -53.79 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T18:30 | OBV trend · 1h | buy | LABU | 15.95 | — | entry |
| 2026-12-04T18:30 | MACD cross · 1h | sell | AAPL | 13.50 | -0.06 | exit signal |
| 2026-12-04T18:25 | Agent (aggressive) | buy | TNA | 39.67 | — | following CCI reversion, Stochastic reversion |
| 2026-12-04T18:25 | Agent (aggressive) | buy | IWM | 39.67 | — | following CCI reversion, Williams %R |
| 2026-12-04T18:25 | Agent | buy | TNA | 15.31 | — | rebalance up |
| 2026-12-04T18:25 | Agent | buy | IWM | 15.41 | — | rebalance up |
| 2026-12-04T18:20 | OBV trend · 1h | sell | LABU | 15.83 | -0.22 | target is flat |
| 2026-12-04T18:20 | Triple EMA stack · 1h | buy | TNA | 3.09 | — | rebalance up |
| 2026-12-04T18:15 | MFI reversion · 1h | buy | GOOGL | 4.55 | — | entry |
| 2026-12-04T18:15 | Stochastic reversion · 1h | buy | TQQQ | 1.13 | — | entry |
| 2026-12-04T18:15 | Stochastic reversion · 1h | buy | TECL | 3.39 | — | entry |
| 2026-12-04T18:15 | Stochastic reversion · 1h | sell | GOOGL | 4.51 | -0.11 | stop-loss |
| 2026-12-04T18:10 | Agent | buy | TNA | 15.35 | — | following CCI reversion, Stochastic reversion |
| 2026-12-04T18:10 | Agent | buy | LABU | 15.35 | — | following Stochastic reversion |
| 2026-12-04T18:06 | Hold BTC | sell | BTC-USD | 58.73 | -4.25 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T18:06 | MFI reversion · 1h | buy | SPY | 6.85 | — | entry |
| 2026-12-04T18:06 | MFI reversion · 1h | buy | AMZN | 6.85 | — | entry |
| 2026-12-04T18:06 | MFI reversion · 1h | sell | TSLA | 4.33 | -0.01 | target is flat |
| 2026-12-04T18:06 | MFI reversion · 1h | sell | TQQQ | 6.05 | -0.09 | target is flat |
| 2026-12-04T18:06 | MFI reversion · 1h | sell | GOOGL | 7.86 | -0.06 | target is flat |
| 2026-12-04T18:06 | OBV trend · 1h | sell | META | 15.83 | -0.17 | target is flat |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 18:35:05.000107+00:00 -> 2026-12-04 18:45:05.000107+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 18:35:05.000107+00:00 -> 2026-12-04 18:45:05.000107+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
