# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T06:30:05.000126+00:00 · 89884 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.10 (-24.90%)

Closed trades 306, win rate 37.6%, fees £7.92, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-08 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, CBIO 12%, LRN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-08)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 21.83 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.4, META 6.1, SQQQ 5.5, LABU 4.8, AAPL 4.6, AMZN 4.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 5145 decisions in 1029 calls, $0.0719 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T06:30 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-09T06:30 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-09T06:30 | 2 / 2 / 1 | BTC-USD 58% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.54 | +2.90% | 12 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Stochastic reversion | AMZN | 2.10 | +1.05% | 11 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |
| Stochastic reversion | LABU | 2.04 | +10.53% | 12 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 19.45 | 2.95 | -8.32 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.48 | 16.48 | 0 | — | 14.10 | 4.31 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.05 | 0.52 | -9.11 | 24 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.52 | 5.52 | 0 | — | 5.18 | 1.14 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.63 | 2.51 | -4.07 | 202 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.22 | -2.79 | 0 | — | -2.81 | -0.46 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.81 | -3.19 | 75 | 49.3 | 4.47 | 0.89 | -13.09 | 69 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 11 | Hold SPY | benchmark | 95.87 | -4.13 | 0 | — | -6.72 | -1.59 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.45 | -4.28 | -6.66 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.72 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -4.78 | -5.15 | -5.28 | 44 |
| 15 | Agent (rotation) | meta | 92.25 | -7.75 | 309 | 34.6 | -1.48 | -0.31 | -7.23 | 220 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.06 | -7.94 | 0 | — | -10.50 | -2.15 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.46 | -11.54 | 562 | 35.9 | -0.72 | 0.10 | -10.11 | 499 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 19 | Trend pullback · 1h | trend | 87.35 | -12.65 | 128 | 22.7 | -4.01 | -3.16 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.41 | -4.28 | -19.05 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.33 | -17.67 | 93 | 21.5 | -14.09 | -5.02 | -15.85 | 57 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.83 | -3.84 | -17.79 | 17 |
| 24 | Agent (aggressive) | meta | 78.65 | -21.35 | 142 | 38.0 | -9.01 | -2.33 | -12.95 | 92 |
| 25 | Opening range 15m | breakout | 78.03 | -21.97 | 739 | 33.4 | -13.54 | -3.33 | -17.29 | 667 |
| 26 | Max aggression: 5-day momentum | meta | 76.15 | -23.85 | 30 | 40.0 | -52.25 | -2.15 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 209 | 39.7 | -23.44 | -4.26 | -25.38 | 147 |
| 28 | Agent | meta | 75.10 | -24.90 | 306 | 37.6 | -22.03 | -4.70 | -23.50 | 213 |
| 29 | Volume breakout · 1h | breakout | 74.31 | -25.69 | 229 | 34.5 | -18.23 | -8.02 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 72.48 | -27.52 | 264 | 29.5 | -27.39 | -5.69 | -28.39 | 195 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 72.11 | -27.89 | 3 | 0.0 | -19.65 | -2.12 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.05 | -27.95 | 274 | 39.4 | -17.70 | -7.40 | -17.95 | 71 |
| 33 | ADX DI cross · 1h | trend | 71.39 | -28.61 | 312 | 21.8 | -36.68 | -6.26 | -37.94 | 288 |
| 34 | Keltner breakout · 1h | breakout | 71.23 | -28.77 | 170 | 25.3 | -27.99 | -6.32 | -28.30 | 139 |
| 35 | Ichimoku · 1h | trend | 70.99 | -29.01 | 134 | 15.7 | -26.63 | -6.62 | -26.67 | 103 |
| 36 | Donchian 55/20 · 1h | breakout | 69.82 | -30.18 | 112 | 13.4 | -32.68 | -7.98 | -32.80 | 81 |
| 37 | Max aggression: 1-day momentum | meta | 69.78 | -30.22 | 40 | 27.5 | -55.93 | -3.36 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.13 | -32.87 | 35 | 17.1 | -34.14 | -4.58 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 65.89 | -34.11 | 254 | 21.7 | -37.34 | -6.41 | -37.80 | 207 |
| 40 | Bollinger breakout · 1h | breakout | 65.32 | -34.69 | 246 | 25.6 | -32.61 | -8.03 | -33.58 | 190 |
| 41 | MACD zero-line · 1h | trend | 63.15 | -36.85 | 230 | 22.2 | -31.85 | -7.46 | -33.35 | 188 |
| 42 | RSI momentum · 1h | momentum | 63.02 | -36.98 | 232 | 17.7 | -39.17 | -7.83 | -39.53 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 62.11 | -37.89 | 217 | 19.8 | -36.33 | -7.11 | -37.14 | 181 |
| 44 | EMA 20/50 cross · 1h | trend | 60.98 | -39.02 | 160 | 8.8 | -35.91 | -10.09 | -36.15 | 119 |
| 45 | Hold BTC | benchmark | 60.40 | -39.60 | 6 | 0.0 | -42.87 | -5.02 | -51.56 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 60.38 | -39.62 | 660 | 24.5 | -43.47 | -7.43 | -45.40 | 608 |
| 47 | Stochastic reversion · 1h | reversion | 60.00 | -40.00 | 499 | 36.7 | -41.47 | -4.49 | -42.82 | 431 |
| 48 | OBV trend · 1h | momentum | 59.81 | -40.19 | 396 | 19.4 | -41.03 | -9.51 | -41.26 | 205 |
| 49 | ROC + volume · 1h | momentum | 59.76 | -40.24 | 530 | 27.7 | -35.99 | -6.39 | -36.52 | 305 |
| 50 | Triple EMA stack · 1h | trend | 59.12 | -40.88 | 207 | 14.5 | -39.68 | -9.45 | -39.95 | 147 |
| 51 | EMA 9/21 cross · 1h | trend | 57.73 | -42.27 | 357 | 14.0 | -40.77 | -8.30 | -41.21 | 294 |
| 52 | MACD cross · 1h | trend | 53.82 | -46.18 | 572 | 22.2 | -52.42 | -8.50 | -56.11 | 498 |
| 53 | MFI reversion · 1h | reversion | 53.13 | -46.87 | 640 | 32.0 | -40.63 | -5.68 | -45.33 | 187 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.88 | -9.24 | -58.60 | 686 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.98 | -9.53 | -58.89 | 584 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -37.02 | -99.01 | 5350 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.84 | -28.81 | -82.95 | 1371 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.06 | -39.65 | -93.07 | 2318 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.85 | -26.43 | -90.87 | 1853 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.27 | -29.23 | -89.29 | 2176 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.90 | -24.95 | -85.93 | 1809 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.85 | -42.08 | -97.85 | 3329 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.84 | -40.62 | -95.87 | 3225 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.26 | -32.55 | -92.26 | 2143 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.72 | -27.71 | -78.75 | 1487 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -53.66 | -99.74 | 6230 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.35 | -31.26 | -92.35 | 2438 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.66 | -34.07 | -93.66 | 2982 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.98 | -99.78 | 5901 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.33 | -37.04 | -92.33 | 2147 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.59 | -18.02 | -50.20 | 653 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.92 | -22.05 | -80.43 | 1716 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.49 | -11.65 | -60.89 | 1152 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.67 | -46.16 | -96.67 | 3071 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.01 | -3.54 | -38.73 | 208 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.99 | -7.80 | -51.60 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.21 | -52.74 | -99.21 | 5074 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.49 | -20.73 | -69.55 | 1195 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.70 | -36.82 | -93.70 | 2616 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.22 | -4.85 | -47.73 | 262 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.73 | -5.10 | -44.60 | 444 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.68 | -27.59 | -81.98 | 1577 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -58.38 | -99.75 | 6395 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.87 | -28.71 | -92.90 | 2486 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.95 | -20.56 | -86.04 | 2042 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.00 | -27.53 | -92.04 | 2128 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -46.54 | -98.37 | 3994 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.23 | -41.12 | -90.23 | 2197 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.71 | -26.50 | -65.88 | 752 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.66 | -19.08 | -67.72 | 1089 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.85 | -16.60 | -86.51 | 1826 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -46.41 | -98.27 | 4384 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -85.83 | -99.91 | 8024 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.88 | -5.71 | -48.15 | 289 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T06:00 | Heikin-Ashi · 1h | buy | BTC-USD | 2.29 | — | entry signal |
| 2026-12-09T05:00 | MACD cross · 1h | buy | BTC-USD | 3.36 | — | entry signal |
| 2026-12-09T03:30 | OBV trend · 1h | buy | BTC-USD | 3.06 | — | rebalance up |
| 2026-12-09T03:30 | OBV trend · 1h | sell | DOGE-USD | 11.78 | -0.35 | stop-loss |
| 2026-12-09T03:00 | Donchian 20/10 · 1h | sell | SOL-USD | 15.16 | -0.52 | stop-loss |
| 2026-12-09T03:00 | OBV trend · 1h | sell | XRP-USD | 5.75 | -0.07 | exit signal |
| 2026-12-09T03:00 | Ichimoku · 1h | sell | XRP-USD | 17.52 | -0.29 | exit signal |
| 2026-12-09T03:00 | Parabolic SAR · 1h | buy | BTC-USD | 7.85 | — | rebalance up |
| 2026-12-09T03:00 | Parabolic SAR · 1h | sell | XRP-USD | 10.21 | -0.26 | exit signal |
| 2026-12-09T03:00 | Parabolic SAR · 1h | sell | SOL-USD | 10.14 | -0.35 | stop-loss |
| 2026-12-09T03:00 | Parabolic SAR · 1h | sell | DOGE-USD | 10.23 | -0.26 | exit signal |
| 2026-12-09T03:00 | MACD cross · 1h | sell | SOL-USD | 2.62 | -0.08 | exit signal |
| 2026-12-09T03:00 | MACD cross · 1h | sell | BTC-USD | 2.95 | -0.04 | exit signal |
| 2026-12-09T02:00 | Ichimoku · 1h | buy | XRP-USD | 17.81 | — | entry signal |
| 2026-12-09T02:00 | Parabolic SAR · 1h | buy | BTC-USD | 10.42 | — | entry signal |
| 2026-12-09T01:25 | OBV trend · 1h | buy | XRP-USD | 5.81 | — | entry |
| 2026-12-09T01:01 | OBV trend · 1h | sell | DOGE-USD | 3.00 | -0.04 | rebalance down |
| 2026-12-09T01:00 | OBV trend · 1h | buy | BTC-USD | 12.01 | — | entry signal |
| 2026-12-09T01:00 | MACD cross · 1h | buy | BTC-USD | 3.00 | — | entry |
| 2026-12-09T01:00 | MACD cross · 1h | sell | DOGE-USD | 3.13 | -0.05 | exit signal |
| 2026-12-09T00:00 | Squeeze breakout · 1h | sell | SOL-USD | 20.21 | -0.46 | exit signal |
| 2026-12-09T00:00 | Bollinger breakout · 1h | sell | SOL-USD | 15.65 | -0.36 | exit signal |
| 2026-12-09T00:00 | OBV trend · 1h | buy | DOGE-USD | 3.10 | — | rebalance up |
| 2026-12-09T00:00 | OBV trend · 1h | sell | BTC-USD | 11.96 | -0.16 | exit signal |
| 2026-12-09T00:00 | Triple EMA stack · 1h | buy | BTC-USD | 11.71 | — | entry |
| 2026-12-09T00:00 | Triple EMA stack · 1h | sell | XRP-USD | 11.71 | -0.16 | exit signal |
| 2026-12-09T00:00 | EMA 20/50 cross · 1h | sell | DOGE-USD | 3.68 | -0.06 | exit signal |
| 2026-12-09T00:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 5.35 | — | entry |
| 2026-12-09T00:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 5.35 | -0.07 | exit signal |
| 2026-12-08T23:00 | Heikin-Ashi · 1h | sell | BTC-USD | 2.29 | -0.03 | exit signal |
| 2026-12-08T21:20 | OBV trend · 1h | sell | BTC-USD | 3.01 | -0.03 | rebalance down |
| 2026-12-08T21:00 | OBV trend · 1h | buy | DOGE-USD | 12.07 | — | entry signal |
| 2026-12-08T21:00 | OBV trend · 1h | sell | XRP-USD | 15.03 | -0.20 | exit signal |
| 2026-12-08T21:00 | ROC + volume · 1h | sell | SOL-USD | 7.85 | -0.15 | exit signal |
| 2026-12-08T21:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 3.73 | — | entry signal |
| 2026-12-08T21:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 3.73 | 0.06 | rebalance down |
| 2026-12-08T20:55 | OBV trend · 1h | buy | META | 6.08 | — | entry |
| 2026-12-08T20:55 | OBV trend · 1h | sell | PLTR | 3.03 | -0.00 | rebalance down |
| 2026-12-08T20:55 | OBV trend · 1h | sell | AMZN | 3.05 | -0.01 | rebalance down |
| 2026-12-08T20:55 | Opening range 30m | sell | COIN | 22.06 | -0.08 | end-of-day flatten |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 06:30:05.000126+00:00 -> 2026-12-09 06:40:05.000126+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
