# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T10:35:05.000151+00:00 · 83956 ticks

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

Today: 8640 decisions in 1728 calls, $0.1210 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T10:35 | 0 / 4 / 1 | cash |  |
| Breezy | 2026-12-04T10:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-04T10:35 | 2 / 3 / 0 | ETH-USD 71% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.71 | 16.71 | 0 | — | 13.90 | 4.64 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.54 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.91 | 4.91 | 71 | 46.5 | 11.47 | 2.18 | -16.12 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 104.03 | 4.03 | 0 | — | 3.13 | 0.93 | -6.60 | 0 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.59 | 0.59 | 0 | — | 1.47 | 0.44 | -12.24 | 1 |
| 7 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 7.11 | 2.32 | -4.07 | 206 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Hold SPY | benchmark | 98.45 | -1.55 | 0 | — | -4.37 | -1.04 | -11.71 | 1 |
| 11 | Agent (rotation) | meta | 98.33 | -1.67 | 288 | 34.7 | 5.80 | 1.90 | -4.98 | 203 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 96.95 | -3.05 | 48 | 27.1 | -4.53 | -0.47 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.22 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.20 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 190 | 33.2 | -3.41 | -3.08 | -4.78 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.75 | -5.25 | 0 | — | -8.58 | -1.74 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 93.36 | -6.63 | 29 | 41.4 | -37.55 | -1.21 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.16 | -9.84 | 547 | 36.4 | -0.81 | -0.15 | -10.32 | 534 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.31 | -10.76 | 20 |
| 20 | Trend pullback · 1h | trend | 88.60 | -11.40 | 126 | 23.0 | -4.32 | -3.37 | -6.20 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.22 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 84.13 | -15.87 | 22 | 18.2 | -17.57 | -4.15 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -0.99 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.43 | -17.57 | 197 | 40.1 | -17.26 | -3.38 | -20.11 | 150 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.38 | -5.72 | -15.90 | 62 |
| 26 | Parabolic SAR · 1h | trend | 80.44 | -19.56 | 242 | 31.4 | -22.83 | -5.34 | -26.18 | 182 |
| 27 | Opening range 15m | breakout | 80.24 | -19.76 | 713 | 33.9 | -12.82 | -3.36 | -19.41 | 691 |
| 28 | Max aggression: 1-day momentum | meta | 80.17 | -19.83 | 37 | 29.7 | -47.18 | -2.53 | -63.62 | 35 |
| 29 | Agent (aggressive) | meta | 79.13 | -20.87 | 130 | 36.9 | -12.86 | -3.11 | -17.16 | 95 |
| 30 | Volume breakout · 1h | breakout | 78.23 | -21.77 | 220 | 35.0 | -18.23 | -7.91 | -20.33 | 62 |
| 31 | Keltner breakout · 1h | breakout | 76.66 | -23.34 | 158 | 24.1 | -20.41 | -4.96 | -22.94 | 141 |
| 32 | Agent | meta | 76.65 | -23.35 | 285 | 36.8 | -24.06 | -5.10 | -26.64 | 216 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.32 | -23.68 | 3 | 0.0 | -18.37 | -2.03 | -33.66 | 1 |
| 34 | Daily: Momentum burst | daily | 75.01 | -24.99 | 32 | 18.8 | -28.23 | -3.65 | -35.32 | 27 |
| 35 | Donchian 55/20 · 1h | breakout | 74.96 | -25.04 | 101 | 11.9 | -27.29 | -7.20 | -28.58 | 78 |
| 36 | ADX DI cross · 1h | trend | 74.84 | -25.16 | 293 | 21.2 | -36.85 | -6.56 | -40.14 | 289 |
| 37 | Connors RSI(2) · 1h | reversion | 74.68 | -25.32 | 266 | 39.5 | -15.60 | -6.96 | -15.84 | 68 |
| 38 | Ichimoku · 1h | trend | 74.11 | -25.89 | 128 | 15.6 | -25.33 | -6.19 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 70.15 | -29.85 | 235 | 19.1 | -34.97 | -6.26 | -38.37 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 67.84 | -32.16 | 232 | 24.1 | -31.51 | -8.24 | -32.53 | 193 |
| 41 | OBV trend · 1h | momentum | 67.68 | -32.32 | 356 | 19.1 | -35.34 | -8.83 | -36.90 | 198 |
| 42 | RSI momentum · 1h | momentum | 66.96 | -33.04 | 214 | 15.4 | -38.14 | -7.96 | -39.75 | 184 |
| 43 | ROC + volume · 1h | momentum | 65.17 | -34.83 | 510 | 27.8 | -31.76 | -5.65 | -35.33 | 315 |
| 44 | Triple EMA stack · 1h | trend | 65.13 | -34.87 | 188 | 14.4 | -33.11 | -7.82 | -34.77 | 144 |
| 45 | Donchian 20/10 · 1h | breakout | 64.99 | -35.01 | 201 | 17.4 | -35.22 | -7.41 | -40.35 | 186 |
| 46 | EMA 20/50 cross · 1h | trend | 64.88 | -35.12 | 145 | 9.7 | -33.67 | -9.23 | -34.69 | 113 |
| 47 | Stochastic reversion · 1h | reversion | 63.68 | -36.31 | 459 | 39.0 | -38.57 | -4.12 | -42.88 | 431 |
| 48 | MACD zero-line · 1h | trend | 62.82 | -37.18 | 222 | 20.7 | -33.58 | -8.12 | -34.26 | 186 |
| 49 | EMA 9/21 cross · 1h | trend | 61.65 | -38.35 | 335 | 12.5 | -38.37 | -8.10 | -42.38 | 297 |
| 50 | Hold BTC | benchmark | 61.63 | -38.37 | 4 | 0.0 | -39.23 | -6.30 | -42.40 | 1 |
| 51 | Heikin-Ashi · 1h | trend | 59.77 | -40.23 | 633 | 23.9 | -44.84 | -8.08 | -45.16 | 605 |
| 52 | MFI reversion · 1h | reversion | 56.80 | -43.20 | 599 | 32.2 | -40.40 | -5.72 | -40.52 | 196 |
| 53 | MACD cross · 1h | trend | 55.20 | -44.80 | 548 | 22.3 | -52.29 | -9.62 | -52.40 | 486 |
| 54 | CCI reversion · 1h | reversion | 53.42 | -46.58 | 509 | 39.3 | -48.74 | -7.66 | -52.27 | 499 |
| 55 | VWAP momentum · 1h | momentum | 52.03 | -47.97 | 1226 | 23.1 | -57.32 | -11.42 | -58.49 | 1146 |
| 56 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.64 | -8.88 | -57.10 | 692 |
| 57 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.34 | -9.40 | -58.06 | 588 |
| 58 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -39.76 | -98.91 | 5348 |
| 59 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.27 | -29.95 | -82.32 | 1356 |
| 60 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.05 | -40.46 | -93.05 | 2325 |
| 61 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.14 | -28.86 | -90.22 | 1871 |
| 62 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.25 | -30.32 | -89.25 | 2198 |
| 63 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.84 | -23.53 | -85.84 | 1822 |
| 64 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -43.55 | -97.88 | 3337 |
| 65 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.02 | -41.69 | -96.02 | 3258 |
| 66 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.10 | -32.50 | -92.10 | 2133 |
| 67 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.24 | -27.17 | -78.54 | 1491 |
| 68 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -56.34 | -99.73 | 6210 |
| 69 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.13 | -32.36 | -92.15 | 2448 |
| 70 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.52 | -32.88 | -93.52 | 3015 |
| 71 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -61.68 | -99.78 | 5942 |
| 72 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.29 | -36.55 | -92.38 | 2169 |
| 73 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.95 | -18.15 | -48.95 | 652 |
| 74 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.26 | -21.73 | -77.26 | 1619 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.94 | -46.21 | -96.95 | 3141 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -22.98 | -2.94 | -24.36 | 260 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -58.22 | -99.16 | 5063 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.87 | -21.69 | -67.91 | 1178 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.84 | -39.06 | -93.87 | 2647 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.73 | -4.62 | -42.10 | 437 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.67 | -5.32 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.53 | -28.61 | -81.53 | 1609 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -65.33 | -99.75 | 6364 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.36 | -31.76 | -92.36 | 2490 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.23 | -19.83 | -85.60 | 2012 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.21 | -32.18 | -92.31 | 2141 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.29 | -46.98 | -98.30 | 4004 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.14 | -43.03 | -90.14 | 2194 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.35 | -27.06 | -66.37 | 759 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.15 | -21.90 | -69.45 | 1128 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.07 | -20.06 | -86.30 | 1812 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.22 | -49.08 | -98.24 | 4348 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -90.53 | -99.92 | 8090 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.73 | -6.44 | -53.79 | 303 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T10:35 | MFI reversion · 1h | sell | SOL-USD | 7.08 | -0.11 | target is flat |
| 2026-12-04T10:35 | MFI reversion · 1h | sell | ETH-USD | 7.03 | -0.16 | target is flat |
| 2026-12-04T10:35 | MFI reversion · 1h | sell | DOGE-USD | 7.10 | -0.10 | target is flat |
| 2026-12-04T10:35 | VWAP reversion · 1h | buy | BTC-USD | 20.62 | — | entry |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 10:35:05.000151+00:00 -> 2026-12-04 10:45:05.000151+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 10:35:05.000151+00:00 -> 2026-12-04 10:45:05.000151+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
