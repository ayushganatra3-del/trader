# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T09:05:05.000134+00:00 · 83884 ticks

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

Today: 7560 decisions in 1512 calls, $0.1059 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T09:05 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-04T09:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-04T09:05 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | TNA | 3.62 | +9.11% | 13 |
| CCI reversion | IWM | 3.57 | +2.06% | 12 |
| Stochastic reversion | LABU | 3.50 | +15.73% | 8 |
| Stochastic reversion | TNA | 3.49 | +11.81% | 12 |
| Williams %R | IWM | 3.32 | +1.90% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.97 | 20.97 | 30 | 63.3 | 24.68 | 3.64 | -7.40 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.60 | 16.60 | 0 | — | 13.90 | 4.64 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.54 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.80 | 4.80 | 71 | 46.5 | 11.47 | 2.18 | -16.12 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.92 | 3.92 | 0 | — | 3.13 | 0.93 | -6.60 | 0 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.49 | 0.49 | 0 | — | 1.47 | 0.44 | -12.24 | 1 |
| 7 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 7.11 | 2.32 | -4.07 | 206 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Hold SPY | benchmark | 98.35 | -1.65 | 0 | — | -4.37 | -1.04 | -11.71 | 1 |
| 11 | Agent (rotation) | meta | 98.30 | -1.70 | 288 | 34.7 | 5.80 | 1.90 | -4.98 | 203 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 96.95 | -3.05 | 48 | 27.1 | -4.53 | -0.47 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.22 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.20 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 190 | 33.2 | -3.41 | -3.08 | -4.78 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.65 | -5.35 | 0 | — | -8.58 | -1.74 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 93.27 | -6.73 | 29 | 41.4 | -37.55 | -1.21 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.16 | -9.84 | 547 | 36.4 | -0.81 | -0.15 | -10.32 | 534 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.31 | -10.76 | 20 |
| 20 | Trend pullback · 1h | trend | 88.55 | -11.45 | 126 | 23.0 | -4.32 | -3.37 | -6.20 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.22 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 84.06 | -15.94 | 22 | 18.2 | -17.57 | -4.15 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -0.99 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.05 | -17.95 | 197 | 40.1 | -17.83 | -3.52 | -20.11 | 149 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.27 | -5.66 | -15.90 | 63 |
| 26 | Parabolic SAR · 1h | trend | 80.36 | -19.64 | 242 | 31.4 | -22.85 | -5.34 | -26.21 | 182 |
| 27 | Opening range 15m | breakout | 80.24 | -19.76 | 713 | 33.9 | -12.82 | -3.36 | -19.41 | 691 |
| 28 | Max aggression: 1-day momentum | meta | 80.09 | -19.91 | 37 | 29.7 | -47.18 | -2.53 | -63.62 | 35 |
| 29 | Agent (aggressive) | meta | 79.13 | -20.87 | 130 | 36.9 | -12.86 | -3.11 | -17.16 | 95 |
| 30 | Volume breakout · 1h | breakout | 78.16 | -21.84 | 220 | 35.0 | -18.23 | -7.91 | -20.33 | 62 |
| 31 | Agent | meta | 76.65 | -23.35 | 285 | 36.8 | -24.06 | -5.10 | -26.64 | 216 |
| 32 | Keltner breakout · 1h | breakout | 76.59 | -23.41 | 158 | 24.1 | -20.60 | -5.01 | -23.24 | 141 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.25 | -23.75 | 3 | 0.0 | -18.37 | -2.03 | -33.66 | 1 |
| 34 | Daily: Momentum burst | daily | 74.95 | -25.05 | 32 | 18.8 | -28.23 | -3.65 | -35.32 | 27 |
| 35 | Donchian 55/20 · 1h | breakout | 74.88 | -25.11 | 101 | 11.9 | -27.29 | -7.20 | -28.58 | 78 |
| 36 | ADX DI cross · 1h | trend | 74.77 | -25.23 | 293 | 21.2 | -36.80 | -6.55 | -40.14 | 289 |
| 37 | Connors RSI(2) · 1h | reversion | 74.64 | -25.36 | 266 | 39.5 | -15.60 | -6.96 | -15.84 | 68 |
| 38 | Ichimoku · 1h | trend | 74.08 | -25.92 | 128 | 15.6 | -25.33 | -6.19 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 69.96 | -30.05 | 235 | 19.1 | -35.15 | -6.31 | -38.37 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 67.78 | -32.22 | 232 | 24.1 | -31.27 | -8.13 | -32.53 | 193 |
| 41 | OBV trend · 1h | momentum | 67.61 | -32.39 | 356 | 19.1 | -35.27 | -8.82 | -36.84 | 198 |
| 42 | RSI momentum · 1h | momentum | 66.89 | -33.11 | 214 | 15.4 | -38.14 | -7.96 | -39.75 | 184 |
| 43 | ROC + volume · 1h | momentum | 65.11 | -34.89 | 510 | 27.8 | -31.53 | -5.60 | -35.33 | 312 |
| 44 | Triple EMA stack · 1h | trend | 65.06 | -34.94 | 188 | 14.4 | -32.94 | -7.76 | -34.61 | 144 |
| 45 | Donchian 20/10 · 1h | breakout | 64.95 | -35.05 | 201 | 17.4 | -35.27 | -7.42 | -40.40 | 186 |
| 46 | EMA 20/50 cross · 1h | trend | 64.82 | -35.18 | 145 | 9.7 | -33.80 | -9.28 | -34.82 | 114 |
| 47 | Stochastic reversion · 1h | reversion | 63.41 | -36.59 | 459 | 39.0 | -38.90 | -4.16 | -42.88 | 431 |
| 48 | MACD zero-line · 1h | trend | 62.82 | -37.18 | 222 | 20.7 | -33.58 | -8.12 | -34.26 | 186 |
| 49 | EMA 9/21 cross · 1h | trend | 61.60 | -38.40 | 335 | 12.5 | -38.37 | -8.10 | -42.38 | 297 |
| 50 | Hold BTC | benchmark | 60.77 | -39.23 | 4 | 0.0 | -39.97 | -6.41 | -42.40 | 1 |
| 51 | Heikin-Ashi · 1h | trend | 59.77 | -40.23 | 633 | 23.9 | -44.83 | -8.08 | -45.15 | 605 |
| 52 | MFI reversion · 1h | reversion | 56.51 | -43.49 | 596 | 32.4 | -42.00 | -5.81 | -42.21 | 196 |
| 53 | MACD cross · 1h | trend | 55.20 | -44.80 | 548 | 22.3 | -52.29 | -9.62 | -52.40 | 486 |
| 54 | CCI reversion · 1h | reversion | 53.20 | -46.80 | 509 | 39.3 | -48.92 | -7.70 | -52.27 | 499 |
| 55 | VWAP momentum · 1h | momentum | 51.99 | -48.01 | 1226 | 23.1 | -57.60 | -11.49 | -58.76 | 1147 |
| 56 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.00 | -9.00 | -57.10 | 694 |
| 57 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.35 | -9.40 | -57.95 | 587 |
| 58 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -40.23 | -98.93 | 5346 |
| 59 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.33 | -30.07 | -82.33 | 1357 |
| 60 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.11 | -40.68 | -93.11 | 2330 |
| 61 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.20 | -28.88 | -90.23 | 1868 |
| 62 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.21 | -30.24 | -89.21 | 2193 |
| 63 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.88 | -23.51 | -85.88 | 1824 |
| 64 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -43.42 | -97.87 | 3333 |
| 65 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.93 | -40.75 | -95.93 | 3257 |
| 66 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.05 | -32.24 | -92.05 | 2135 |
| 67 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.24 | -27.17 | -78.54 | 1491 |
| 68 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -55.71 | -99.73 | 6212 |
| 69 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.11 | -32.27 | -92.11 | 2443 |
| 70 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.52 | -32.83 | -93.52 | 3016 |
| 71 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -61.84 | -99.78 | 5943 |
| 72 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.29 | -36.55 | -92.41 | 2166 |
| 73 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.16 | -18.27 | -49.16 | 652 |
| 74 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.03 | -21.66 | -77.03 | 1609 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.93 | -46.22 | -96.93 | 3142 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -22.12 | -2.68 | -23.17 | 258 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -58.26 | -99.16 | 5062 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.97 | -21.78 | -67.97 | 1178 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.85 | -38.81 | -93.85 | 2645 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.74 | -4.62 | -42.10 | 437 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.01 | -5.38 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.28 | -28.18 | -81.28 | 1602 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -65.80 | -99.75 | 6367 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.40 | -31.90 | -92.42 | 2493 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.20 | -19.77 | -85.60 | 2012 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.22 | -32.85 | -92.24 | 2148 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.29 | -47.20 | -98.30 | 4003 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.86 | -43.15 | -89.87 | 2186 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.55 | -26.56 | -65.62 | 755 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.11 | -21.86 | -69.43 | 1127 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.77 | -20.10 | -86.27 | 1814 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -49.55 | -98.24 | 4347 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -90.27 | -99.92 | 8088 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.74 | -6.44 | -53.79 | 302 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T09:00 | Stochastic reversion · 1h | buy | BTC-USD | 7.05 | — | entry signal |
| 2026-12-04T09:00 | MACD cross · 1h | sell | SOL-USD | 11.01 | -0.23 | exit signal |
| 2026-12-04T08:20 | CCI reversion · 1h | buy | BTC-USD | 2.79 | — | rebalance up |
| 2026-12-04T08:20 | CCI reversion · 1h | sell | XRP-USD | 12.86 | -0.66 | stop-loss |
| 2026-12-04T08:00 | MACD cross · 1h | buy | SOL-USD | 4.19 | — | rebalance up |
| 2026-12-04T08:00 | MACD cross · 1h | sell | XRP-USD | 7.76 | -0.18 | exit signal |
| 2026-12-04T07:55 | MFI reversion · 1h | sell | BTC-USD | 6.82 | -0.37 | stop-loss |
| 2026-12-04T07:55 | Stochastic reversion · 1h | sell | BTC-USD | 7.68 | -0.34 | stop-loss |
| 2026-12-04T07:15 | MACD cross · 1h | sell | BTC-USD | 6.78 | -0.26 | stop-loss |
| 2026-12-04T07:00 | Agent (ML meta-label) | sell | BTC-USD | 12.48 | -0.24 | selected signal exited |
| 2026-12-04T07:00 | CCI reversion · 1h | buy | BTC-USD | 10.72 | — | entry signal |
| 2026-12-04T07:00 | Stochastic reversion · 1h | buy | ETH-USD | 7.07 | — | entry signal |
| 2026-12-04T07:00 | VWAP reversion · 1h | buy | ETH-USD | 20.54 | — | entry signal |
| 2026-12-04T07:00 | MACD cross · 1h | buy | XRP-USD | 7.94 | — | entry signal |
| 2026-12-04T06:55 | Agent (ML meta-label) | buy | BTC-USD | 4.34 | — | rebalance up |
| 2026-12-04T06:45 | Agent (ML meta-label) | buy | BTC-USD | 8.38 | — | entry |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 09:05:05.000134+00:00 -> 2026-12-04 09:15:05.000134+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 09:05:05.000134+00:00 -> 2026-12-04 09:15:05.000134+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
