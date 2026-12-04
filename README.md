# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T14:35:05.000124+00:00 · 84160 ticks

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

Today: 12000 decisions in 2340 calls, $0.1672 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T14:35 | 6 / 9 / 15 | META 19%, AAPL 17% |  |
| Breezy | 2026-12-04T14:35 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-04T14:35 | 4 / 22 / 4 | COIN 65% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.19 | 16.19 | 0 | — | 13.92 | 4.64 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.54 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.48 | 4.48 | 0 | — | 4.06 | 1.16 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 104.44 | 4.44 | 71 | 46.5 | 11.45 | 2.18 | -16.12 | 64 |
| 6 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 7.11 | 2.32 | -4.07 | 206 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.13 | 0.13 | 0 | — | 1.47 | 0.44 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 98.15 | -1.85 | 288 | 34.7 | 5.48 | 1.80 | -4.98 | 204 |
| 11 | Hold SPY | benchmark | 97.56 | -2.44 | 0 | — | -4.79 | -1.16 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 96.91 | -3.10 | 48 | 27.1 | -4.58 | -0.48 | -20.12 | 44 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.22 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.20 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 190 | 33.2 | -3.17 | -2.79 | -4.55 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.31 | -5.69 | 0 | — | -8.58 | -1.74 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.16 | -9.84 | 547 | 36.4 | -0.81 | -0.15 | -10.32 | 534 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.31 | -10.76 | 20 |
| 19 | Trend pullback · 1h | trend | 88.21 | -11.79 | 126 | 23.0 | -4.51 | -3.52 | -6.27 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.22 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.66 | -16.34 | 24 | 20.8 | -17.73 | -4.19 | -19.02 | 17 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -0.99 | -26.65 | 5 |
| 23 | VWAP reversion · 1h | reversion | 82.20 | -17.80 | 199 | 40.2 | -17.36 | -3.40 | -20.11 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.30 | -5.68 | -15.91 | 63 |
| 25 | Opening range 15m | breakout | 80.24 | -19.76 | 713 | 33.9 | -12.82 | -3.36 | -19.41 | 691 |
| 26 | Agent (aggressive) | meta | 79.13 | -20.87 | 130 | 36.9 | -12.86 | -3.11 | -17.16 | 95 |
| 27 | Max aggression: 5-day momentum ⏸ | meta | 78.03 | -21.97 | 30 | 40.0 | -47.60 | -1.82 | -67.33 | 21 |
| 28 | Agent | meta | 76.65 | -23.35 | 285 | 36.8 | -24.19 | -5.14 | -26.65 | 219 |
| 29 | Parabolic SAR · 1h | trend | 76.54 | -23.46 | 247 | 31.2 | -26.33 | -5.86 | -26.33 | 181 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 75.97 | -24.03 | 3 | 0.0 | -18.37 | -2.03 | -33.66 | 1 |
| 31 | Connors RSI(2) · 1h | reversion | 75.22 | -24.78 | 266 | 39.5 | -14.78 | -6.42 | -15.84 | 68 |
| 32 | Keltner breakout · 1h | breakout | 74.96 | -25.04 | 161 | 24.2 | -24.19 | -5.65 | -24.42 | 139 |
| 33 | Volume breakout · 1h | breakout | 74.56 | -25.44 | 224 | 34.4 | -17.42 | -7.41 | -20.33 | 61 |
| 34 | Max aggression: 1-day momentum ⏸ | meta | 74.24 | -25.76 | 38 | 28.9 | -50.89 | -2.85 | -63.62 | 36 |
| 35 | Ichimoku · 1h | trend | 74.22 | -25.78 | 128 | 15.6 | -24.88 | -6.04 | -26.29 | 94 |
| 36 | Donchian 55/20 · 1h | breakout | 74.20 | -25.80 | 102 | 11.8 | -28.74 | -7.59 | -28.74 | 78 |
| 37 | Daily: Momentum burst | daily | 74.02 | -25.98 | 32 | 18.8 | -28.87 | -3.76 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 73.59 | -26.41 | 293 | 21.2 | -37.72 | -6.75 | -40.29 | 291 |
| 39 | Supertrend · 1h | trend | 69.10 | -30.90 | 235 | 19.1 | -36.34 | -6.55 | -38.37 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 65.75 | -34.25 | 235 | 24.3 | -33.85 | -8.75 | -34.16 | 191 |
| 41 | RSI momentum · 1h | momentum | 65.71 | -34.28 | 214 | 15.4 | -39.39 | -8.25 | -39.50 | 183 |
| 42 | OBV trend · 1h | momentum | 65.58 | -34.42 | 357 | 19.3 | -35.83 | -8.90 | -35.88 | 192 |
| 43 | EMA 20/50 cross · 1h | trend | 63.95 | -36.05 | 145 | 9.7 | -34.67 | -9.57 | -34.83 | 114 |
| 44 | Donchian 20/10 · 1h | breakout | 63.56 | -36.44 | 201 | 17.4 | -37.73 | -8.04 | -40.16 | 186 |
| 45 | Stochastic reversion · 1h | reversion | 63.38 | -36.62 | 460 | 38.9 | -39.09 | -4.19 | -42.88 | 434 |
| 46 | Triple EMA stack · 1h | trend | 63.13 | -36.87 | 188 | 14.4 | -34.90 | -8.24 | -34.90 | 144 |
| 47 | MACD zero-line · 1h | trend | 62.81 | -37.19 | 222 | 20.7 | -34.55 | -8.41 | -34.66 | 185 |
| 48 | ROC + volume · 1h | momentum | 61.72 | -38.28 | 514 | 27.6 | -34.34 | -6.04 | -35.36 | 312 |
| 49 | Hold BTC | benchmark | 61.50 | -38.50 | 4 | 0.0 | -39.20 | -6.30 | -42.40 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 60.18 | -39.82 | 335 | 12.5 | -39.96 | -8.48 | -41.95 | 296 |
| 51 | Heikin-Ashi · 1h | trend | 59.74 | -40.26 | 633 | 23.9 | -44.72 | -8.05 | -45.23 | 604 |
| 52 | MFI reversion · 1h | reversion | 56.84 | -43.16 | 599 | 32.2 | -43.45 | -5.88 | -43.45 | 197 |
| 53 | MACD cross · 1h | trend | 55.08 | -44.92 | 548 | 22.3 | -54.28 | -9.82 | -54.28 | 490 |
| 54 | CCI reversion · 1h | reversion | 52.68 | -47.32 | 511 | 39.1 | -49.04 | -7.73 | -52.27 | 502 |
| 55 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.29 | -9.07 | -57.10 | 696 |
| 56 | VWAP momentum · 1h | momentum | 50.88 | -49.12 | 1229 | 23.0 | -58.37 | -11.77 | -58.92 | 1147 |
| 57 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.53 | -9.45 | -57.95 | 590 |
| 58 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -39.81 | -98.91 | 5330 |
| 59 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.47 | -30.28 | -82.55 | 1361 |
| 60 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.95 | -39.79 | -92.96 | 2319 |
| 61 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.98 | -28.49 | -90.13 | 1864 |
| 62 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.13 | -29.81 | -89.19 | 2190 |
| 63 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.68 | -23.60 | -85.68 | 1813 |
| 64 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.85 | -42.90 | -97.86 | 3330 |
| 65 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.96 | -41.18 | -95.96 | 3265 |
| 66 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.00 | -32.11 | -92.01 | 2132 |
| 67 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.00 | -26.76 | -78.27 | 1488 |
| 68 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -55.71 | -99.73 | 6215 |
| 69 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.10 | -32.06 | -92.12 | 2443 |
| 70 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.46 | -32.88 | -93.46 | 3009 |
| 71 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -60.81 | -99.78 | 5939 |
| 72 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.34 | -36.42 | -92.34 | 2164 |
| 73 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.89 | -18.06 | -48.89 | 649 |
| 74 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.65 | -21.48 | -77.65 | 1616 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.96 | -46.02 | -96.96 | 3140 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -19.01 | -2.26 | -21.56 | 252 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -57.69 | -99.16 | 5058 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.57 | -21.76 | -68.57 | 1182 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.85 | -38.54 | -93.85 | 2644 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.65 | -4.76 | -42.10 | 438 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.59 | -5.47 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.62 | -27.94 | -81.62 | 1604 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -64.53 | -99.75 | 6365 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.38 | -31.76 | -92.40 | 2491 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.28 | -19.89 | -85.65 | 2015 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.28 | -32.00 | -92.37 | 2141 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.28 | -46.87 | -98.29 | 4001 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.82 | -42.15 | -89.82 | 2187 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.98 | -27.03 | -65.98 | 757 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.03 | -21.77 | -69.15 | 1124 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.92 | -20.10 | -86.06 | 1814 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.20 | -48.72 | -98.22 | 4345 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -89.81 | -99.92 | 8088 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.74 | -6.44 | -53.84 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T14:35 | Max aggression: 5-day momentum | sell | SOXL | 78.03 | -7.55 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T14:35 | Max aggression: 1-day momentum | sell | AMD | 74.24 | -0.38 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T14:35 | Agent (rotation) | buy | TECL | 8.18 | — | entry |
| 2026-12-04T14:35 | Agent (rotation) | buy | LABU | 8.18 | — | following Stochastic reversion |
| 2026-12-04T14:35 | Agent (rotation) | buy | GOOGL | 8.18 | — | entry |
| 2026-12-04T14:35 | Agent (rotation) | buy | AMD | 8.18 | — | entry |
| 2026-12-04T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | TQQQ | 96.95 | — | entry |
| 2026-12-04T14:35 | Daily: Bullish score | sell | PLTR | 20.87 | -0.03 | target is flat |
| 2026-12-04T14:35 | Daily: Bullish score | sell | AMZN | 21.07 | 0.17 | target is flat |
| 2026-12-04T14:35 | Daily: Momentum burst | buy | TECL | 18.38 | — | entry |
| 2026-12-04T14:35 | MFI reversion · 1h | buy | SQQQ | 11.32 | — | entry |
| 2026-12-04T14:35 | MFI reversion · 1h | buy | MSTR | 11.37 | — | entry |
| 2026-12-04T14:35 | MFI reversion · 1h | buy | COIN | 11.37 | — | entry |
| 2026-12-04T14:35 | MFI reversion · 1h | buy | BITX | 11.37 | — | entry |
| 2026-12-04T14:35 | CCI reversion · 1h | buy | XRP-USD | 10.55 | — | entry |
| 2026-12-04T14:35 | CCI reversion · 1h | buy | SQQQ | 3.96 | — | rebalance up |
| 2026-12-04T14:35 | CCI reversion · 1h | sell | NVDA | 9.92 | -0.71 | stop-loss |
| 2026-12-04T14:35 | CCI reversion · 1h | sell | MSFT | 8.76 | -0.29 | stop-loss |
| 2026-12-04T14:35 | Stochastic reversion · 1h | buy | MSTR | 3.22 | — | rebalance up |
| 2026-12-04T14:35 | Stochastic reversion · 1h | buy | COIN | 5.76 | — | entry |
| 2026-12-04T14:35 | Stochastic reversion · 1h | buy | BITX | 5.76 | — | entry |
| 2026-12-04T14:35 | Stochastic reversion · 1h | sell | NVDA | 5.02 | -0.26 | stop-loss |
| 2026-12-04T14:35 | Volume breakout · 1h | buy | LABU | 5.33 | — | rebalance up |
| 2026-12-04T14:35 | Volume breakout · 1h | sell | TQQQ | 12.42 | -0.52 | target is flat |
| 2026-12-04T14:35 | Volume breakout · 1h | sell | SOXL | 11.04 | -1.91 | target is flat |
| 2026-12-04T14:35 | Volume breakout · 1h | sell | QQQ | 12.78 | -0.20 | target is flat |
| 2026-12-04T14:35 | Volume breakout · 1h | sell | AMD | 12.07 | -0.74 | target is flat |
| 2026-12-04T14:35 | Keltner breakout · 1h | buy | TSLA | 6.31 | — | rebalance up |
| 2026-12-04T14:35 | Keltner breakout · 1h | buy | PLTR | 6.25 | — | rebalance up |
| 2026-12-04T14:35 | Keltner breakout · 1h | buy | LABU | 5.53 | — | rebalance up |
| 2026-12-04T14:35 | Keltner breakout · 1h | sell | TQQQ | 12.34 | -0.16 | stop-loss |
| 2026-12-04T14:35 | Keltner breakout · 1h | sell | QQQ | 12.44 | 0.03 | stop-loss |
| 2026-12-04T14:35 | Keltner breakout · 1h | sell | AMD | 12.04 | -0.30 | stop-loss |
| 2026-12-04T14:35 | Bollinger breakout · 1h | sell | TECL | 12.43 | -1.16 | stop-loss |
| 2026-12-04T14:35 | Bollinger breakout · 1h | sell | PLTR | 13.37 | 0.38 | target is flat |
| 2026-12-04T14:35 | Bollinger breakout · 1h | sell | AMD | 12.61 | -0.92 | stop-loss |
| 2026-12-04T14:35 | Donchian 55/20 · 1h | sell | SOXL | 5.42 | -1.03 | stop-loss |
| 2026-12-04T14:35 | Donchian 20/10 · 1h | buy | AMD | 3.22 | — | rebalance up |
| 2026-12-04T14:35 | OBV trend · 1h | sell | GOOGL | 5.20 | 0.04 | target is flat |
| 2026-12-04T14:35 | ROC + volume · 1h | buy | TSLA | 6.39 | — | rebalance up |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 14:35:05.000124+00:00 -> 2026-12-04 14:45:05.000124+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 14:35:05.000124+00:00 -> 2026-12-04 14:45:05.000124+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
