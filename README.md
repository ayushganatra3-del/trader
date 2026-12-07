# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T09:35:05.000186+00:00 · 87647 ticks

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
| Copy: Insider buying | 2026-12-04 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.33 | 17.33 | 0 | — | 15.27 | 5.02 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.52 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.01 | 3.01 | 0 | — | 2.81 | 1.08 | -6.60 | 1 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 6.80 | 2.22 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.42 | -0.58 | 72 | 47.2 | 5.25 | 1.05 | -13.91 | 65 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.38 | -1.62 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.32 | -6.05 | 25 |
| 11 | Hold SPY | benchmark | 96.35 | -3.65 | 0 | — | -5.77 | -1.48 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.86 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.28 | -4.72 | 291 | 35.1 | 1.60 | 0.57 | -4.98 | 209 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.68 | -7.38 | 2 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -4.44 | -4.05 | -5.80 | 53 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.53 | -7.47 | 0 | — | -10.12 | -2.09 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.38 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.04 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.69 | -20.94 | 2 |
| 21 | Squeeze breakout · 1h | breakout | 83.66 | -16.34 | 89 | 19.1 | -11.37 | -3.85 | -15.17 | 60 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 83.09 | -16.91 | 24 | 20.8 | -18.23 | -4.18 | -19.08 | 21 |
| 24 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.39 | -19.41 | 692 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -15.08 | -3.61 | -18.91 | 94 |
| 26 | Max aggression: 5-day momentum | meta | 78.03 | -21.97 | 30 | 40.0 | -49.12 | -1.89 | -67.33 | 21 |
| 27 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -22.78 | -4.84 | -25.44 | 209 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.40 | -4.42 | -26.27 | 155 |
| 29 | Parabolic SAR · 1h | trend | 75.32 | -24.68 | 252 | 30.6 | -24.62 | -5.14 | -26.04 | 183 |
| 30 | Max aggression: 1-day momentum | meta | 74.24 | -25.76 | 38 | 28.9 | -51.89 | -2.92 | -63.62 | 35 |
| 31 | Connors RSI(2) · 1h | reversion | 74.16 | -25.84 | 269 | 39.4 | -15.83 | -7.08 | -16.17 | 73 |
| 32 | Keltner breakout · 1h | breakout | 73.85 | -26.15 | 164 | 25.0 | -24.35 | -5.43 | -25.65 | 139 |
| 33 | ADX DI cross · 1h | trend | 73.84 | -26.16 | 302 | 21.2 | -35.33 | -5.85 | -39.16 | 292 |
| 34 | Volume breakout · 1h | breakout | 73.69 | -26.31 | 226 | 34.1 | -18.35 | -8.12 | -19.91 | 58 |
| 35 | Ichimoku · 1h | trend | 73.34 | -26.66 | 129 | 15.5 | -24.11 | -5.86 | -24.75 | 89 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 73.14 | -26.86 | 3 | 0.0 | -21.24 | -2.59 | -33.66 | 1 |
| 37 | Donchian 55/20 · 1h | breakout | 72.50 | -27.50 | 107 | 13.1 | -30.36 | -7.59 | -30.88 | 82 |
| 38 | Daily: Momentum burst | daily | 71.88 | -28.12 | 32 | 18.8 | -30.75 | -4.15 | -35.32 | 29 |
| 39 | Supertrend · 1h | trend | 67.75 | -32.25 | 247 | 21.1 | -35.13 | -5.88 | -37.52 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 67.49 | -32.51 | 237 | 24.9 | -30.00 | -6.94 | -33.43 | 189 |
| 41 | OBV trend · 1h | momentum | 64.39 | -35.61 | 374 | 19.3 | -34.78 | -7.79 | -36.45 | 189 |
| 42 | Donchian 20/10 · 1h | breakout | 64.29 | -35.71 | 210 | 18.6 | -34.66 | -6.47 | -38.10 | 184 |
| 43 | MACD zero-line · 1h | trend | 63.80 | -36.20 | 226 | 21.2 | -32.50 | -7.54 | -34.51 | 186 |
| 44 | RSI momentum · 1h | momentum | 63.71 | -36.29 | 224 | 17.0 | -39.06 | -7.62 | -40.96 | 185 |
| 45 | EMA 20/50 cross · 1h | trend | 62.73 | -37.27 | 150 | 9.3 | -35.14 | -9.19 | -35.93 | 116 |
| 46 | Triple EMA stack · 1h | trend | 61.88 | -38.12 | 197 | 14.7 | -33.74 | -7.44 | -35.25 | 139 |
| 47 | Heikin-Ashi · 1h | trend | 61.44 | -38.56 | 647 | 24.3 | -41.81 | -7.05 | -44.94 | 608 |
| 48 | ROC + volume · 1h | momentum | 61.41 | -38.59 | 521 | 27.8 | -32.94 | -5.57 | -34.89 | 308 |
| 49 | Hold BTC | benchmark | 61.32 | -38.68 | 6 | 0.0 | -43.99 | -5.28 | -52.55 | 1 |
| 50 | Stochastic reversion · 1h | reversion | 59.96 | -40.04 | 489 | 36.8 | -41.48 | -4.45 | -42.27 | 444 |
| 51 | EMA 9/21 cross · 1h | trend | 59.04 | -40.96 | 345 | 13.3 | -36.50 | -7.06 | -40.56 | 292 |
| 52 | MACD cross · 1h | trend | 54.99 | -45.01 | 560 | 22.1 | -51.83 | -8.07 | -56.63 | 490 |
| 53 | MFI reversion · 1h | reversion | 52.96 | -47.04 | 625 | 31.8 | -47.09 | -6.36 | -49.06 | 203 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.31 | -9.17 | -58.46 | 707 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.73 | -9.66 | -60.45 | 603 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -35.23 | -98.96 | 5352 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.12 | -26.95 | -82.89 | 1361 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.87 | -38.70 | -93.03 | 2330 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.39 | -25.47 | -90.72 | 1871 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.93 | -28.21 | -89.19 | 2195 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.57 | -22.52 | -84.80 | 1801 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.76 | -39.59 | -97.83 | 3347 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.69 | -40.16 | -95.75 | 3244 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.21 | -32.32 | -92.32 | 2162 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.18 | -27.36 | -78.25 | 1493 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -52.40 | -99.75 | 6294 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.06 | -30.94 | -92.15 | 2461 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.28 | -31.30 | -93.28 | 3018 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.09 | -99.78 | 5979 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.24 | -36.16 | -92.29 | 2162 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.03 | -17.86 | -49.58 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.05 | -21.33 | -79.20 | 1699 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.16 | -10.42 | -60.76 | 1152 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.66 | -43.99 | -96.70 | 3108 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.09 | -3.73 | -31.36 | 240 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -51.41 | -7.97 | -52.71 | 509 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -50.49 | -99.24 | 5114 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.84 | -20.81 | -69.00 | 1187 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.52 | -36.61 | -93.60 | 2646 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.43 | -4.94 | -48.94 | 287 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.60 | -5.11 | -44.58 | 452 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.24 | -27.19 | -81.40 | 1588 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -55.28 | -99.76 | 6450 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.23 | -28.79 | -93.44 | 2532 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.15 | -20.28 | -86.78 | 2063 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.28 | -27.49 | -92.84 | 2171 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -45.69 | -98.46 | 4077 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.19 | -40.64 | -90.26 | 2228 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.99 | -26.54 | -66.14 | 758 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.36 | -18.85 | -68.87 | 1116 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.73 | -17.17 | -87.98 | 1874 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -43.49 | -98.30 | 4420 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -85.73 | -99.91 | 8121 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.88 | -6.25 | -52.48 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T09:00 | Keltner breakout · 1h | buy | XRP-USD | 11.43 | — | entry signal |
| 2026-12-07T09:00 | Keltner breakout · 1h | buy | ETH-USD | 14.81 | — | entry signal |
| 2026-12-07T09:00 | Keltner breakout · 1h | buy | BTC-USD | 14.81 | — | entry signal |
| 2026-12-07T09:00 | Keltner breakout · 1h | sell | DOGE-USD | 4.25 | 0.12 | rebalance down |
| 2026-12-07T09:00 | Donchian 55/20 · 1h | buy | DOGE-USD | 4.19 | — | entry signal |
| 2026-12-07T09:00 | Donchian 55/20 · 1h | sell | BTC-USD | 4.19 | 0.01 | rebalance down |
| 2026-12-07T08:00 | Triple EMA stack · 1h | buy | BTC-USD | 7.02 | — | entry signal |
| 2026-12-07T08:00 | Triple EMA stack · 1h | sell | SOL-USD | 3.49 | 0.01 | rebalance down |
| 2026-12-07T08:00 | Triple EMA stack · 1h | sell | DOGE-USD | 3.53 | -0.00 | rebalance down |
| 2026-12-07T07:00 | Donchian 55/20 · 1h | buy | XRP-USD | 7.13 | — | entry signal |
| 2026-12-07T07:00 | Donchian 55/20 · 1h | buy | BTC-USD | 14.50 | — | entry signal |
| 2026-12-07T07:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 9.24 | — | entry signal |
| 2026-12-07T07:00 | Heikin-Ashi · 1h | sell | XRP-USD | 3.07 | 0.04 | rebalance down |
| 2026-12-07T07:00 | Heikin-Ashi · 1h | sell | ETH-USD | 3.05 | 0.02 | rebalance down |
| 2026-12-07T07:00 | Heikin-Ashi · 1h | sell | BTC-USD | 3.12 | 0.04 | rebalance down |
| 2026-12-07T06:00 | ROC + volume · 1h | buy | ETH-USD | 15.25 | — | entry signal |
| 2026-12-07T05:00 | OBV trend · 1h | buy | XRP-USD | 10.58 | — | entry signal |
| 2026-12-07T05:00 | OBV trend · 1h | buy | BTC-USD | 10.58 | — | entry signal |
| 2026-12-07T05:00 | OBV trend · 1h | sell | SOL-USD | 5.15 | -0.04 | rebalance down |
| 2026-12-07T05:00 | OBV trend · 1h | sell | ETH-USD | 5.32 | 0.00 | rebalance down |
| 2026-12-07T05:00 | OBV trend · 1h | sell | DOGE-USD | 5.35 | 0.04 | rebalance down |
| 2026-12-07T05:00 | Triple EMA stack · 1h | buy | ETH-USD | 6.17 | — | entry signal |
| 2026-12-07T05:00 | Triple EMA stack · 1h | buy | DOGE-USD | 12.32 | — | entry signal |
| 2026-12-07T05:00 | Triple EMA stack · 1h | sell | SOL-USD | 3.15 | 0.01 | rebalance down |
| 2026-12-07T04:00 | Heikin-Ashi · 1h | buy | XRP-USD | 15.03 | — | entry signal |
| 2026-12-07T04:00 | Heikin-Ashi · 1h | buy | ETH-USD | 15.09 | — | entry signal |
| 2026-12-07T04:00 | Heikin-Ashi · 1h | buy | BTC-USD | 15.09 | — | entry signal |
| 2026-12-07T03:00 | Bollinger breakout · 1h | buy | ETH-USD | 7.06 | — | entry signal |
| 2026-12-07T03:00 | Bollinger breakout · 1h | sell | DOGE-USD | 3.47 | 0.05 | rebalance down |
| 2026-12-07T03:00 | Bollinger breakout · 1h | sell | BTC-USD | 3.59 | 0.14 | rebalance down |
| 2026-12-07T03:00 | OBV trend · 1h | buy | ETH-USD | 15.85 | — | entry signal |
| 2026-12-07T03:00 | MACD cross · 1h | buy | XRP-USD | 9.32 | — | entry signal |
| 2026-12-07T03:00 | MACD cross · 1h | buy | ETH-USD | 10.81 | — | entry signal |
| 2026-12-07T02:00 | OBV trend · 1h | buy | DOGE-USD | 15.76 | — | entry signal |
| 2026-12-07T02:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 6.25 | — | entry signal |
| 2026-12-07T01:05 | Keltner breakout · 1h | sell | SOL-USD | 18.04 | -0.43 | stop-loss |
| 2026-12-07T01:05 | Bollinger breakout · 1h | buy | XRP-USD | 3.04 | — | entry |
| 2026-12-07T01:05 | Bollinger breakout · 1h | buy | DOGE-USD | 6.62 | — | rebalance up |
| 2026-12-07T01:05 | Bollinger breakout · 1h | buy | BTC-USD | 3.36 | — | rebalance up |
| 2026-12-07T01:05 | Bollinger breakout · 1h | sell | SOL-USD | 13.02 | 0.25 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 09:35:05.000186+00:00 -> 2026-12-07 09:45:05.000186+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
