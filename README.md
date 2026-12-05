# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-05T02:05:05.000133+00:00 · 84759 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.44 (-23.57%)

Closed trades 294, win rate 37.4%, fees £7.71, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | — | — | No insider purchases returned |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-04)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 21.67 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.3, LABU 5.0, PLTR 4.6, SQQQ 4.4, IWM 4.2, AAPL 2.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 1605 decisions in 321 calls, $0.0226 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-05T02:05 | 0 / 5 / 0 | cash |  |
| Breezy | 2026-12-05T02:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-05T02:05 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Stochastic reversion | LABU | 3.83 | +17.20% | 10 |
| Connors RSI(2) | LABU | 2.98 | +9.56% | 19 |
| CCI reversion | TNA | 2.77 | +6.51% | 11 |
| Bollinger reversion | LABU | 2.50 | +7.83% | 9 |
| Bollinger reversion | TNA | 2.50 | +6.22% | 7 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 24.34 | 3.62 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.55 | 17.55 | 0 | — | 15.27 | 5.05 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.21 | 3.21 | 0 | — | 2.81 | 0.85 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 6.80 | 2.24 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.57 | -1.43 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 9 | Hold SPY | benchmark | 96.54 | -3.46 | 0 | — | -5.77 | -1.42 | -11.71 | 1 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 11 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 12 | Agent (rotation) | meta | 95.40 | -4.60 | 291 | 35.1 | -1.58 | -0.42 | -6.96 | 191 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -3.40 | -3.09 | -4.78 | 53 |
| 15 | Copy: Congress Democrats (NANC) | copy | 92.71 | -7.29 | 0 | — | -10.12 | -2.09 | -17.03 | 1 |
| 16 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.30 | -10.32 | 536 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.84 | -11.53 | 21 |
| 18 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 20 | Daily: Bullish score | daily | 83.14 | -16.86 | 24 | 20.8 | -18.23 | -4.36 | -19.08 | 17 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.25 | -18.75 | 89 | 19.1 | -15.42 | -5.75 | -15.85 | 62 |
| 23 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.34 | -19.41 | 692 |
| 24 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -12.79 | -3.12 | -16.83 | 95 |
| 25 | Max aggression: 5-day momentum | meta | 78.03 | -21.97 | 30 | 40.0 | -49.12 | -1.91 | -67.33 | 21 |
| 26 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -23.34 | -4.95 | -26.01 | 216 |
| 27 | Parabolic SAR · 1h | trend | 75.46 | -24.54 | 252 | 30.6 | -26.43 | -5.68 | -26.76 | 183 |
| 28 | Connors RSI(2) · 1h | reversion | 74.30 | -25.70 | 269 | 39.4 | -15.83 | -7.14 | -16.17 | 73 |
| 29 | Max aggression: 1-day momentum | meta | 74.24 | -25.76 | 38 | 28.9 | -52.31 | -2.98 | -63.62 | 36 |
| 30 | Volume breakout · 1h | breakout | 74.11 | -25.89 | 225 | 34.2 | -18.31 | -7.98 | -19.93 | 62 |
| 31 | VWAP reversion · 1h | reversion | 73.91 | -26.09 | 203 | 39.4 | -25.76 | -4.69 | -26.27 | 156 |
| 32 | Keltner breakout · 1h | breakout | 73.90 | -26.10 | 163 | 25.2 | -24.83 | -5.58 | -24.88 | 136 |
| 33 | Ichimoku · 1h | trend | 73.38 | -26.62 | 129 | 15.5 | -25.66 | -6.34 | -26.29 | 94 |
| 34 | Copy: Cathie Wood (ARKK) | copy | 73.28 | -26.72 | 3 | 0.0 | -21.24 | -2.42 | -33.66 | 1 |
| 35 | Donchian 55/20 · 1h | breakout | 72.48 | -27.52 | 107 | 13.1 | -30.64 | -7.77 | -30.74 | 78 |
| 36 | Daily: Momentum burst | daily | 72.02 | -27.98 | 32 | 18.8 | -30.75 | -4.06 | -35.32 | 28 |
| 37 | ADX DI cross · 1h | trend | 71.45 | -28.55 | 301 | 21.3 | -39.54 | -7.09 | -40.42 | 294 |
| 38 | Supertrend · 1h | trend | 66.74 | -33.26 | 247 | 21.1 | -38.67 | -6.82 | -38.67 | 211 |
| 39 | Bollinger breakout · 1h | breakout | 65.28 | -34.72 | 236 | 24.6 | -34.53 | -8.83 | -34.67 | 190 |
| 40 | RSI momentum · 1h | momentum | 63.83 | -36.17 | 224 | 17.0 | -41.29 | -8.45 | -41.30 | 184 |
| 41 | OBV trend · 1h | momentum | 63.30 | -36.70 | 374 | 19.3 | -37.22 | -8.69 | -37.44 | 189 |
| 42 | EMA 20/50 cross · 1h | trend | 62.61 | -37.39 | 150 | 9.3 | -36.26 | -9.78 | -36.61 | 113 |
| 43 | MACD zero-line · 1h | trend | 62.30 | -37.70 | 223 | 20.6 | -35.08 | -8.58 | -35.21 | 186 |
| 44 | Donchian 20/10 · 1h | breakout | 61.87 | -38.13 | 210 | 18.6 | -39.61 | -8.12 | -39.66 | 186 |
| 45 | Triple EMA stack · 1h | trend | 61.51 | -38.49 | 197 | 14.7 | -35.83 | -8.19 | -36.11 | 139 |
| 46 | ROC + volume · 1h | momentum | 60.73 | -39.27 | 517 | 27.9 | -36.01 | -6.25 | -36.26 | 310 |
| 47 | Stochastic reversion · 1h | reversion | 59.90 | -40.10 | 486 | 36.8 | -42.68 | -4.64 | -43.19 | 451 |
| 48 | Heikin-Ashi · 1h | trend | 59.76 | -40.24 | 634 | 23.8 | -44.77 | -8.18 | -45.41 | 603 |
| 49 | EMA 9/21 cross · 1h | trend | 59.16 | -40.84 | 345 | 13.3 | -41.07 | -8.62 | -41.90 | 297 |
| 50 | Hold BTC | benchmark | 55.97 | -44.03 | 5 | 0.0 | -48.93 | -7.10 | -50.67 | 1 |
| 51 | MACD cross · 1h | trend | 54.22 | -45.78 | 553 | 22.1 | -54.81 | -9.80 | -55.01 | 489 |
| 52 | MFI reversion · 1h | reversion | 53.72 | -46.28 | 620 | 31.8 | -45.37 | -6.26 | -45.39 | 200 |
| 53 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.51 | -9.58 | -58.95 | 712 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -60.63 | -10.03 | -60.97 | 609 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -39.80 | -98.94 | 5376 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.83 | -31.34 | -82.83 | 1357 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.93 | -39.16 | -92.94 | 2316 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.32 | -28.46 | -90.32 | 1863 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.43 | -29.08 | -89.43 | 2193 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.41 | -23.66 | -85.45 | 1802 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.86 | -41.52 | -97.86 | 3343 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.84 | -39.69 | -95.85 | 3245 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.01 | -32.76 | -92.03 | 2129 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.88 | -26.99 | -77.88 | 1481 |
| 65 | CCI reversion · 1h | reversion | 50.30 | -49.70 | 523 | 38.6 | -51.87 | -8.16 | -52.27 | 509 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -58.37 | -99.76 | 6317 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.24 | -30.47 | -92.24 | 2458 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -32.18 | -93.15 | 2986 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.80 | -59.01 | -99.80 | 5987 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.32 | -35.68 | -92.32 | 2169 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.34 | -17.89 | -49.34 | 653 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.29 | -20.97 | -78.29 | 1633 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.92 | -12.16 | -61.11 | 1155 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.90 | -45.50 | -96.90 | 3125 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -27.33 | -3.44 | -30.83 | 239 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.24 | -56.75 | -99.25 | 5113 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.87 | -20.62 | -68.87 | 1184 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.83 | -36.81 | -93.83 | 2650 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.93 | -5.20 | -44.15 | 453 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -47.26 | -5.88 | -49.03 | 287 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.39 | -27.01 | -81.39 | 1596 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.78 | -62.86 | -99.78 | 6463 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.31 | -30.79 | -93.34 | 2542 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.67 | -21.24 | -86.71 | 2074 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.97 | -29.58 | -93.08 | 2182 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.46 | -49.67 | -98.47 | 4087 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.19 | -40.93 | -90.19 | 2212 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.73 | -26.56 | -65.73 | 754 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.37 | -21.99 | -69.37 | 1126 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -88.20 | -18.49 | -88.35 | 1889 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.39 | -48.95 | -98.39 | 4424 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -81.23 | -99.92 | 8128 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -48.57 | -6.78 | -53.79 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-05T01:00 | MFI reversion · 1h | buy | XRP-USD | 13.49 | — | entry signal |
| 2026-12-05T00:00 | Hold BTC | buy | BTC-USD | 58.73 | — | entry |
| 2026-12-05T00:00 | Stochastic reversion · 1h | buy | SOL-USD | 3.53 | — | entry |
| 2026-12-05T00:00 | VWAP reversion · 1h | buy | XRP-USD | 19.03 | — | entry signal |
| 2026-12-05T00:00 | VWAP reversion · 1h | buy | SOL-USD | 19.03 | — | entry signal |
| 2026-12-05T00:00 | VWAP reversion · 1h | buy | ETH-USD | 19.03 | — | entry signal |
| 2026-12-04T22:50 | VWAP reversion · 1h | sell | XRP-USD | 18.90 | -1.39 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T22:50 | VWAP reversion · 1h | sell | SOL-USD | 17.95 | -2.34 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T22:50 | VWAP reversion · 1h | sell | BTC-USD | 19.01 | -1.28 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T22:00 | Supertrend · 1h | sell | DOGE-USD | 13.09 | -0.69 | exit signal |
| 2026-12-04T21:05 | Supertrend · 1h | buy | DOGE-USD | 3.96 | — | rebalance up |
| 2026-12-04T21:05 | Supertrend · 1h | sell | ETH-USD | 9.46 | -0.33 | target is flat |
| 2026-12-04T21:00 | VWAP reversion · 1h | buy | XRP-USD | 20.28 | — | entry signal |
| 2026-12-04T21:00 | VWAP reversion · 1h | buy | SOL-USD | 20.28 | — | entry signal |
| 2026-12-04T21:00 | VWAP reversion · 1h | buy | BTC-USD | 20.28 | — | entry signal |
| 2026-12-04T20:55 | Agent (rotation) | sell | SQQQ | 8.01 | 0.03 | selected signal exited |
| 2026-12-04T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | SQQQ | 120.68 | -0.29 | target is flat |
| 2026-12-04T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | SQQQ | 88.47 | -0.77 | target is flat |
| 2026-12-04T20:55 | Opening range 30m | sell | SQQQ | 22.49 | 0.07 | end-of-day flatten |
| 2026-12-04T20:55 | Opening range 15m | sell | SQQQ | 20.18 | 0.12 | end-of-day flatten |
| 2026-12-04T20:40 | Agent | sell | IWM | 15.29 | 0.02 | selected signal exited |
| 2026-12-04T20:35 | Agent | sell | LABU | 15.29 | -0.02 | selected signal exited |
| 2026-12-04T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | SQQQ | 89.24 | — | entry |
| 2026-12-04T20:30 | Agent | buy | IWM | 15.27 | — | following CCI reversion, Williams %R |
| 2026-12-04T20:30 | Connors RSI(2) · 1h | buy | PLTR | 18.53 | — | entry signal |
| 2026-12-04T20:30 | Connors RSI(2) · 1h | buy | META | 18.53 | — | entry signal |
| 2026-12-04T20:30 | Connors RSI(2) · 1h | buy | IWM | 18.53 | — | entry signal |
| 2026-12-04T20:30 | Donchian 55/20 · 1h | buy | TNA | 3.68 | — | rebalance up |
| 2026-12-04T20:30 | Donchian 55/20 · 1h | buy | IWM | 5.98 | — | rebalance up |
| 2026-12-04T20:30 | Donchian 55/20 · 1h | sell | PLTR | 12.10 | 0.39 | exit signal |
| 2026-12-04T20:30 | Donchian 55/20 · 1h | sell | META | 14.44 | -0.11 | exit signal |
| 2026-12-04T20:30 | Donchian 20/10 · 1h | sell | TNA | 15.36 | 0.10 | exit signal |
| 2026-12-04T20:30 | Donchian 20/10 · 1h | sell | IWM | 15.47 | 0.05 | exit signal |
| 2026-12-04T20:30 | RSI momentum · 1h | buy | SQQQ | 15.93 | — | entry signal |
| 2026-12-04T20:30 | RSI momentum · 1h | sell | PLTR | 15.93 | 0.32 | exit signal |
| 2026-12-04T20:30 | ADX DI cross · 1h | sell | META | 17.75 | -0.15 | exit signal |
| 2026-12-04T20:30 | Supertrend · 1h | buy | IWM | 4.86 | — | rebalance up |
| 2026-12-04T20:30 | Supertrend · 1h | sell | PLTR | 9.58 | 0.46 | exit signal |
| 2026-12-04T20:30 | MACD zero-line · 1h | buy | SQQQ | 15.60 | — | entry signal |
| 2026-12-04T20:30 | Triple EMA stack · 1h | sell | PLTR | 15.29 | 0.15 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
