# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T14:05:05.000098+00:00 · 87876 ticks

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.60 | 17.60 | 0 | — | 15.27 | 5.02 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.52 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.25 | 3.25 | 0 | — | 2.81 | 1.08 | -6.60 | 1 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 6.80 | 2.22 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.61 | -0.39 | 72 | 47.2 | 5.25 | 1.05 | -13.91 | 65 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.60 | -1.40 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 10 | Hold SPY | benchmark | 96.57 | -3.43 | 0 | — | -5.77 | -1.48 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.32 | -6.05 | 25 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.86 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.42 | -4.58 | 291 | 35.1 | 1.60 | 0.57 | -4.98 | 209 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.68 | -7.38 | 2 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -4.44 | -4.05 | -5.80 | 53 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.74 | -7.26 | 0 | — | -10.12 | -2.09 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.38 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.04 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.69 | -20.94 | 2 |
| 21 | Daily: Bullish score | daily | 83.14 | -16.86 | 24 | 20.8 | -18.23 | -4.18 | -19.08 | 21 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Squeeze breakout · 1h | breakout | 82.45 | -17.55 | 91 | 20.9 | -12.81 | -4.64 | -15.17 | 60 |
| 24 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.39 | -19.41 | 692 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -15.08 | -3.61 | -18.91 | 94 |
| 26 | Max aggression: 5-day momentum | meta | 78.03 | -21.97 | 30 | 40.0 | -49.12 | -1.89 | -67.33 | 21 |
| 27 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -22.78 | -4.84 | -25.44 | 209 |
| 28 | Parabolic SAR · 1h | trend | 75.49 | -24.51 | 252 | 30.6 | -25.91 | -5.50 | -26.21 | 183 |
| 29 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.40 | -4.42 | -26.27 | 155 |
| 30 | Connors RSI(2) · 1h | reversion | 74.33 | -25.67 | 269 | 39.4 | -15.83 | -7.08 | -16.17 | 73 |
| 31 | Max aggression: 1-day momentum | meta | 74.24 | -25.76 | 38 | 28.9 | -51.09 | -2.84 | -63.62 | 34 |
| 32 | Volume breakout · 1h | breakout | 73.73 | -26.27 | 226 | 34.1 | -18.61 | -8.28 | -19.91 | 59 |
| 33 | Ichimoku · 1h | trend | 73.39 | -26.61 | 129 | 15.5 | -24.11 | -5.86 | -24.75 | 89 |
| 34 | Copy: Cathie Wood (ARKK) | copy | 73.31 | -26.69 | 3 | 0.0 | -21.24 | -2.59 | -33.66 | 1 |
| 35 | ADX DI cross · 1h | trend | 72.73 | -27.27 | 303 | 21.5 | -36.88 | -6.30 | -39.18 | 292 |
| 36 | Keltner breakout · 1h | breakout | 72.10 | -27.90 | 168 | 25.0 | -26.32 | -5.89 | -26.60 | 139 |
| 37 | Daily: Momentum burst | daily | 72.04 | -27.96 | 32 | 18.8 | -30.75 | -4.15 | -35.32 | 29 |
| 38 | Donchian 55/20 · 1h | breakout | 71.70 | -28.30 | 109 | 12.8 | -31.96 | -8.06 | -31.97 | 82 |
| 39 | Supertrend · 1h | trend | 67.04 | -32.96 | 247 | 21.1 | -36.31 | -6.22 | -37.52 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 66.26 | -33.74 | 242 | 25.6 | -32.01 | -7.88 | -33.43 | 190 |
| 41 | RSI momentum · 1h | momentum | 63.86 | -36.14 | 224 | 17.0 | -40.17 | -8.05 | -40.96 | 185 |
| 42 | Donchian 20/10 · 1h | breakout | 63.21 | -36.80 | 214 | 19.6 | -36.37 | -7.09 | -38.10 | 184 |
| 43 | MACD zero-line · 1h | trend | 63.05 | -36.95 | 228 | 21.9 | -33.41 | -7.93 | -34.57 | 186 |
| 44 | OBV trend · 1h | momentum | 62.50 | -37.50 | 378 | 19.3 | -36.50 | -8.48 | -36.63 | 187 |
| 45 | EMA 20/50 cross · 1h | trend | 62.49 | -37.51 | 150 | 9.3 | -35.72 | -9.47 | -36.08 | 115 |
| 46 | Triple EMA stack · 1h | trend | 61.03 | -38.97 | 197 | 14.7 | -35.30 | -7.97 | -35.86 | 139 |
| 47 | Heikin-Ashi · 1h | trend | 60.70 | -39.30 | 651 | 24.6 | -42.65 | -7.33 | -44.94 | 608 |
| 48 | Stochastic reversion · 1h | reversion | 59.96 | -40.04 | 489 | 36.8 | -40.60 | -4.33 | -41.56 | 441 |
| 49 | ROC + volume · 1h | momentum | 59.95 | -40.05 | 523 | 27.7 | -34.92 | -5.95 | -35.52 | 308 |
| 50 | Hold BTC | benchmark | 59.37 | -40.63 | 6 | 0.0 | -46.22 | -5.79 | -52.67 | 1 |
| 51 | EMA 9/21 cross · 1h | trend | 59.18 | -40.82 | 345 | 13.3 | -37.66 | -7.49 | -40.56 | 292 |
| 52 | MACD cross · 1h | trend | 53.59 | -46.41 | 564 | 22.3 | -52.16 | -8.31 | -55.95 | 485 |
| 53 | MFI reversion · 1h | reversion | 52.96 | -47.04 | 625 | 31.8 | -46.20 | -6.33 | -48.20 | 202 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.98 | -9.12 | -58.14 | 703 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.25 | -9.57 | -59.90 | 600 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -35.95 | -98.94 | 5349 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.45 | -28.08 | -82.88 | 1361 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.89 | -39.10 | -92.96 | 2323 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.47 | -25.80 | -90.71 | 1869 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.90 | -28.36 | -89.09 | 2185 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.91 | -23.01 | -84.93 | 1805 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.76 | -39.95 | -97.79 | 3340 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.69 | -40.44 | -95.71 | 3227 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.48 | -32.94 | -92.48 | 2166 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.34 | -27.69 | -78.34 | 1489 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -55.65 | -99.76 | 6315 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.11 | -31.13 | -92.17 | 2454 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.49 | -31.82 | -93.49 | 3034 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -56.23 | -99.78 | 5979 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.19 | -36.00 | -92.25 | 2159 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.32 | -18.04 | -49.88 | 655 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.12 | -21.40 | -79.26 | 1698 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.02 | -10.80 | -60.58 | 1152 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.70 | -45.06 | -96.71 | 3107 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.41 | -4.69 | -37.82 | 239 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.48 | -7.77 | -51.80 | 505 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.25 | -53.43 | -99.26 | 5123 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.87 | -20.91 | -68.96 | 1186 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.50 | -36.58 | -93.56 | 2638 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.35 | -4.91 | -43.86 | 448 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.93 | -4.86 | -48.94 | 286 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.31 | -27.24 | -81.43 | 1585 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -58.61 | -99.77 | 6460 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.35 | -29.23 | -93.44 | 2535 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.54 | -20.82 | -86.81 | 2075 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.39 | -28.28 | -92.77 | 2183 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.48 | -47.38 | -98.51 | 4085 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.13 | -40.65 | -90.19 | 2221 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.85 | -26.41 | -65.88 | 755 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.71 | -19.38 | -68.74 | 1111 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.86 | -16.99 | -88.10 | 1875 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.34 | -46.54 | -98.35 | 4435 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -84.20 | -99.91 | 8107 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.78 | -6.18 | -52.49 | 306 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T14:00 | Donchian 20/10 · 1h | buy | XRP-USD | 15.84 | — | entry |
| 2026-12-07T14:00 | Donchian 20/10 · 1h | sell | SOL-USD | 8.95 | 0.25 | exit signal |
| 2026-12-07T14:00 | Donchian 20/10 · 1h | sell | ETH-USD | 5.16 | 0.05 | exit signal |
| 2026-12-07T14:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 9.05 | 0.47 | exit signal |
| 2026-12-07T14:00 | Donchian 20/10 · 1h | sell | BTC-USD | 9.03 | -0.02 | exit signal |
| 2026-12-07T14:00 | OBV trend · 1h | sell | XRP-USD | 15.58 | -0.11 | exit signal |
| 2026-12-07T14:00 | OBV trend · 1h | sell | ETH-USD | 15.62 | -0.22 | exit signal |
| 2026-12-07T14:00 | ROC + volume · 1h | sell | DOGE-USD | 15.19 | -0.05 | exit signal |
| 2026-12-07T14:00 | ADX DI cross · 1h | buy | ETH-USD | 5.84 | — | rebalance up |
| 2026-12-07T14:00 | ADX DI cross · 1h | buy | DOGE-USD | 5.61 | — | rebalance up |
| 2026-12-07T14:00 | ADX DI cross · 1h | sell | SOL-USD | 11.97 | 0.26 | exit signal |
| 2026-12-07T14:00 | MACD cross · 1h | sell | XRP-USD | 13.27 | -0.12 | exit signal |
| 2026-12-07T13:40 | Donchian 55/20 · 1h | buy | XRP-USD | 10.91 | — | rebalance up |
| 2026-12-07T13:40 | Donchian 55/20 · 1h | sell | DOGE-USD | 13.87 | -0.24 | stop-loss |
| 2026-12-07T13:15 | Donchian 55/20 · 1h | buy | DOGE-USD | 9.92 | — | rebalance up |
| 2026-12-07T13:15 | Donchian 55/20 · 1h | sell | BTC-USD | 9.92 | -0.40 | stop-loss |
| 2026-12-07T13:15 | ROC + volume · 1h | sell | ETH-USD | 14.87 | -0.38 | stop-loss |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 14:05:05.000098+00:00 -> 2026-12-07 14:15:05.000098+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
