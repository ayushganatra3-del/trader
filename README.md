# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T13:05:05.000157+00:00 · 87829 ticks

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
| Copy: Insider buying | 2026-12-07 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-04)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.33 · VIX 21.67 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.3, LABU 5.0, PLTR 4.6, SQQQ 4.4, IWM 4.2, AAPL 2.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 4020 decisions in 804 calls, $0.0561 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-07T04:56 | 1 / 3 / 1 | cash | HTTP 402: Insufficient credits. Add more using https://openrouter.ai/settings/credits |
| Breezy | 2026-12-07T04:56 | 0 / 5 / 0 | cash | HTTP 402: Insufficient credits. Add more using https://openrouter.ai/settings/credits |
| Boozy | 2026-12-07T04:56 | 2 / 3 / 0 | ETH-USD 69% | HTTP 402: Insufficient credits. Add more using https://openrouter.ai/settings/credits |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Stochastic reversion | LABU | 3.13 | +14.04% | 9 |
| Connors RSI(2) | LABU | 2.50 | +8.31% | 17 |
| Bollinger reversion | LABU | 2.50 | +7.84% | 8 |
| CCI reversion | TNA | 2.33 | +5.63% | 10 |
| Opening range 30m | TECL | 2.26 | +7.25% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 24.34 | 3.59 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.46 | 17.45 | 0 | — | 15.27 | 5.02 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.52 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.13 | 3.13 | 0 | — | 2.81 | 1.08 | -6.60 | 1 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 6.80 | 2.22 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.51 | -0.49 | 72 | 47.2 | 5.25 | 1.05 | -13.91 | 65 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.48 | -1.52 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.32 | -6.05 | 25 |
| 11 | Hold SPY | benchmark | 96.46 | -3.54 | 0 | — | -5.77 | -1.48 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.86 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.35 | -4.65 | 291 | 35.1 | 1.60 | 0.57 | -4.98 | 209 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.68 | -7.38 | 2 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -4.44 | -4.05 | -5.80 | 53 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.63 | -7.37 | 0 | — | -10.12 | -2.09 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.38 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.04 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.69 | -20.94 | 2 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Daily: Bullish score | daily | 83.12 | -16.88 | 24 | 20.8 | -18.23 | -4.18 | -19.08 | 21 |
| 23 | Squeeze breakout · 1h | breakout | 82.42 | -17.58 | 91 | 20.9 | -12.81 | -4.64 | -15.17 | 60 |
| 24 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.39 | -19.41 | 692 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -15.08 | -3.61 | -18.91 | 94 |
| 26 | Max aggression: 5-day momentum | meta | 78.03 | -21.97 | 30 | 40.0 | -49.12 | -1.89 | -67.33 | 21 |
| 27 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -22.78 | -4.84 | -25.44 | 209 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.40 | -4.42 | -26.27 | 155 |
| 29 | Parabolic SAR · 1h | trend | 75.40 | -24.60 | 252 | 30.6 | -25.72 | -5.45 | -26.04 | 183 |
| 30 | Max aggression: 1-day momentum | meta | 74.24 | -25.76 | 38 | 28.9 | -51.89 | -2.92 | -63.62 | 35 |
| 31 | Connors RSI(2) · 1h | reversion | 74.24 | -25.76 | 269 | 39.4 | -15.83 | -7.08 | -16.17 | 73 |
| 32 | Volume breakout · 1h | breakout | 73.71 | -26.29 | 226 | 34.1 | -18.61 | -8.28 | -19.91 | 59 |
| 33 | Ichimoku · 1h | trend | 73.36 | -26.64 | 129 | 15.5 | -24.11 | -5.86 | -24.75 | 89 |
| 34 | Copy: Cathie Wood (ARKK) | copy | 73.22 | -26.78 | 3 | 0.0 | -21.24 | -2.59 | -33.66 | 1 |
| 35 | ADX DI cross · 1h | trend | 72.95 | -27.05 | 302 | 21.2 | -36.48 | -6.20 | -39.16 | 292 |
| 36 | Keltner breakout · 1h | breakout | 72.08 | -27.92 | 168 | 25.0 | -26.32 | -5.89 | -26.60 | 139 |
| 37 | Daily: Momentum burst | daily | 71.96 | -28.04 | 32 | 18.8 | -30.75 | -4.15 | -35.32 | 29 |
| 38 | Donchian 55/20 · 1h | breakout | 71.95 | -28.05 | 107 | 13.1 | -31.52 | -7.97 | -31.56 | 82 |
| 39 | Supertrend · 1h | trend | 67.11 | -32.89 | 247 | 21.1 | -36.11 | -6.17 | -37.52 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 66.22 | -33.78 | 242 | 25.6 | -32.01 | -7.88 | -33.43 | 190 |
| 41 | RSI momentum · 1h | momentum | 63.78 | -36.22 | 224 | 17.0 | -39.98 | -7.98 | -40.96 | 185 |
| 42 | Donchian 20/10 · 1h | breakout | 63.49 | -36.52 | 210 | 18.6 | -35.92 | -6.95 | -38.10 | 184 |
| 43 | MACD zero-line · 1h | trend | 63.03 | -36.97 | 228 | 21.9 | -33.30 | -7.89 | -34.45 | 186 |
| 44 | OBV trend · 1h | momentum | 62.89 | -37.11 | 376 | 19.4 | -36.03 | -8.34 | -36.25 | 187 |
| 45 | EMA 20/50 cross · 1h | trend | 62.50 | -37.50 | 150 | 9.3 | -35.60 | -9.42 | -36.01 | 115 |
| 46 | Triple EMA stack · 1h | trend | 61.13 | -38.87 | 197 | 14.7 | -34.98 | -7.88 | -35.53 | 139 |
| 47 | Heikin-Ashi · 1h | trend | 60.69 | -39.31 | 651 | 24.6 | -42.65 | -7.33 | -44.94 | 608 |
| 48 | ROC + volume · 1h | momentum | 60.26 | -39.74 | 521 | 27.8 | -34.54 | -5.88 | -35.19 | 308 |
| 49 | Stochastic reversion · 1h | reversion | 59.96 | -40.04 | 489 | 36.8 | -41.04 | -4.39 | -41.69 | 443 |
| 50 | Hold BTC | benchmark | 59.51 | -40.49 | 6 | 0.0 | -45.80 | -5.71 | -52.55 | 1 |
| 51 | EMA 9/21 cross · 1h | trend | 59.11 | -40.89 | 345 | 13.3 | -37.46 | -7.43 | -40.56 | 292 |
| 52 | MACD cross · 1h | trend | 53.70 | -46.30 | 563 | 22.4 | -52.41 | -8.38 | -55.95 | 487 |
| 53 | MFI reversion · 1h | reversion | 52.96 | -47.04 | 625 | 31.8 | -46.21 | -6.33 | -48.21 | 202 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.36 | -8.90 | -57.53 | 702 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.24 | -9.57 | -59.88 | 600 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -35.92 | -98.93 | 5352 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.46 | -28.11 | -82.89 | 1361 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.89 | -39.06 | -92.95 | 2323 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.47 | -25.80 | -90.71 | 1869 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.94 | -28.47 | -89.13 | 2187 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.91 | -23.01 | -84.93 | 1805 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.76 | -40.00 | -97.80 | 3341 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.70 | -40.52 | -95.72 | 3228 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.49 | -33.02 | -92.49 | 2166 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.29 | -27.62 | -78.29 | 1488 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -55.04 | -99.76 | 6312 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.13 | -31.20 | -92.19 | 2458 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.49 | -31.82 | -93.49 | 3034 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.57 | -99.78 | 5972 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.19 | -35.99 | -92.25 | 2159 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.39 | -18.11 | -49.88 | 656 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.18 | -21.47 | -79.31 | 1699 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.02 | -10.80 | -60.58 | 1152 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.72 | -45.23 | -96.72 | 3109 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.00 | -3.84 | -33.87 | 247 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.58 | -7.80 | -51.90 | 506 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.24 | -52.76 | -99.25 | 5118 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.80 | -20.84 | -68.89 | 1185 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.55 | -36.87 | -93.61 | 2643 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.35 | -4.91 | -43.86 | 448 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.93 | -4.86 | -48.94 | 286 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.34 | -27.30 | -81.46 | 1587 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -57.66 | -99.76 | 6456 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.27 | -29.02 | -93.41 | 2532 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.38 | -20.63 | -86.80 | 2071 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.35 | -28.15 | -92.77 | 2181 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.47 | -47.13 | -98.50 | 4083 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.12 | -40.57 | -90.18 | 2220 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.93 | -26.54 | -65.97 | 756 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.71 | -19.38 | -68.74 | 1111 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.84 | -16.96 | -88.08 | 1873 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -45.88 | -98.32 | 4431 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -84.76 | -99.91 | 8112 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.77 | -6.23 | -52.41 | 303 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T13:00 | Keltner breakout · 1h | sell | DOGE-USD | 17.99 | -0.02 | exit signal |
| 2026-12-07T13:00 | Bollinger breakout · 1h | sell | SOL-USD | 16.47 | -0.18 | exit signal |
| 2026-12-07T13:00 | Bollinger breakout · 1h | sell | DOGE-USD | 16.51 | -0.00 | exit signal |
| 2026-12-07T13:00 | OBV trend · 1h | buy | XRP-USD | 5.11 | — | rebalance up |
| 2026-12-07T13:00 | OBV trend · 1h | buy | SOL-USD | 5.23 | — | rebalance up |
| 2026-12-07T13:00 | OBV trend · 1h | buy | ETH-USD | 5.30 | — | rebalance up |
| 2026-12-07T13:00 | OBV trend · 1h | sell | DOGE-USD | 10.44 | -0.02 | exit signal |
| 2026-12-07T13:00 | OBV trend · 1h | sell | BTC-USD | 10.36 | -0.22 | exit signal |
| 2026-12-07T13:00 | MACD zero-line · 1h | sell | BTC-USD | 15.84 | 0.06 | exit signal |
| 2026-12-07T13:00 | MACD cross · 1h | sell | ETH-USD | 13.39 | -0.16 | exit signal |
| 2026-12-07T13:00 | MACD cross · 1h | sell | BTC-USD | 11.00 | 0.83 | exit signal |
| 2026-12-07T12:50 | Squeeze breakout · 1h | sell | XRP-USD | 20.79 | 0.36 | stop-loss |
| 2026-12-07T12:50 | Keltner breakout · 1h | sell | XRP-USD | 17.88 | -0.43 | stop-loss |
| 2026-12-07T12:50 | Bollinger breakout · 1h | sell | XRP-USD | 3.12 | 0.08 | stop-loss |
| 2026-12-07T12:35 | Squeeze breakout · 1h | sell | BTC-USD | 21.14 | 0.83 | stop-loss |
| 2026-12-07T12:35 | Keltner breakout · 1h | sell | BTC-USD | 18.04 | -0.58 | stop-loss |
| 2026-12-07T12:35 | Bollinger breakout · 1h | buy | SOL-USD | 9.66 | — | rebalance up |
| 2026-12-07T12:35 | Bollinger breakout · 1h | buy | DOGE-USD | 3.37 | — | rebalance up |
| 2026-12-07T12:35 | Bollinger breakout · 1h | sell | BTC-USD | 13.27 | 0.46 | stop-loss |
| 2026-12-07T12:30 | Keltner breakout · 1h | buy | XRP-USD | 6.88 | — | rebalance up |
| 2026-12-07T12:30 | Keltner breakout · 1h | buy | DOGE-USD | 3.65 | — | rebalance up |
| 2026-12-07T12:30 | Keltner breakout · 1h | buy | BTC-USD | 3.81 | — | rebalance up |
| 2026-12-07T12:30 | Keltner breakout · 1h | sell | ETH-USD | 14.35 | -0.47 | stop-loss |
| 2026-12-07T12:30 | Bollinger breakout · 1h | buy | SOL-USD | 6.99 | — | entry |
| 2026-12-07T12:30 | Bollinger breakout · 1h | sell | ETH-USD | 6.99 | -0.07 | stop-loss |
| 2026-12-07T12:00 | Heikin-Ashi · 1h | sell | XRP-USD | 12.25 | 0.25 | exit signal |
| 2026-12-07T12:00 | MACD zero-line · 1h | sell | DOGE-USD | 15.91 | 0.20 | exit signal |
| 2026-12-07T12:00 | MACD cross · 1h | buy | XRP-USD | 4.07 | — | rebalance up |
| 2026-12-07T12:00 | MACD cross · 1h | buy | ETH-USD | 2.75 | — | rebalance up |
| 2026-12-07T12:00 | MACD cross · 1h | sell | DOGE-USD | 11.30 | 1.13 | exit signal |
| 2026-12-07T11:00 | ROC + volume · 1h | buy | XRP-USD | 15.26 | — | entry signal |
| 2026-12-07T11:00 | Heikin-Ashi · 1h | sell | ETH-USD | 12.10 | 0.04 | exit signal |
| 2026-12-07T11:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 9.19 | -0.04 | exit signal |
| 2026-12-07T11:00 | Heikin-Ashi · 1h | sell | BTC-USD | 12.02 | 0.02 | exit signal |
| 2026-12-07T09:00 | Keltner breakout · 1h | buy | XRP-USD | 11.43 | — | entry signal |
| 2026-12-07T09:00 | Keltner breakout · 1h | buy | ETH-USD | 14.81 | — | entry signal |
| 2026-12-07T09:00 | Keltner breakout · 1h | buy | BTC-USD | 14.81 | — | entry signal |
| 2026-12-07T09:00 | Keltner breakout · 1h | sell | DOGE-USD | 4.25 | 0.12 | rebalance down |
| 2026-12-07T09:00 | Donchian 55/20 · 1h | buy | DOGE-USD | 4.19 | — | entry signal |
| 2026-12-07T09:00 | Donchian 55/20 · 1h | sell | BTC-USD | 4.19 | 0.01 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 13:05:05.000157+00:00 -> 2026-12-07 13:15:05.000157+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
