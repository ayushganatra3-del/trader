# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-06T21:35:05.000223+00:00 · 86988 ticks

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

Today: 16680 decisions in 3336 calls, $0.2327 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-06T21:35 | 1 / 3 / 1 | SOL-USD 14% |  |
| Breezy | 2026-12-06T21:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-06T21:35 | 4 / 1 / 0 | BTC-USD 58% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 24.34 | 3.62 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.55 | 17.55 | 0 | — | 15.27 | 5.06 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.21 | 3.21 | 0 | — | 2.81 | 1.09 | -6.60 | 1 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 6.80 | 2.24 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.58 | -0.42 | 72 | 47.2 | 6.16 | 1.21 | -14.79 | 64 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.57 | -1.43 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 10 | Hold SPY | benchmark | 96.54 | -3.46 | 0 | — | -5.77 | -1.49 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.86 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.40 | -4.60 | 291 | 35.1 | 1.61 | 0.57 | -4.98 | 205 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.72 | -7.38 | 2 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -4.44 | -4.09 | -5.80 | 53 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.71 | -7.29 | 0 | — | -10.12 | -2.11 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.38 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.84 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.73 | -20.94 | 2 |
| 21 | Daily: Bullish score | daily | 83.14 | -16.86 | 24 | 20.8 | -18.23 | -4.21 | -19.08 | 21 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Squeeze breakout · 1h | breakout | 82.14 | -17.86 | 89 | 19.1 | -13.08 | -4.80 | -15.17 | 60 |
| 24 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.42 | -19.41 | 692 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -15.08 | -3.64 | -18.91 | 94 |
| 26 | Max aggression: 5-day momentum | meta | 78.03 | -21.97 | 30 | 40.0 | -49.12 | -1.91 | -67.33 | 21 |
| 27 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -22.78 | -4.88 | -25.44 | 209 |
| 28 | Parabolic SAR · 1h | trend | 75.46 | -24.54 | 252 | 30.6 | -25.37 | -5.40 | -25.74 | 179 |
| 29 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.40 | -4.45 | -26.27 | 155 |
| 30 | Connors RSI(2) · 1h | reversion | 74.30 | -25.70 | 269 | 39.4 | -15.83 | -7.14 | -16.17 | 73 |
| 31 | Max aggression: 1-day momentum | meta | 74.24 | -25.76 | 38 | 28.9 | -51.89 | -2.94 | -63.62 | 35 |
| 32 | Volume breakout · 1h | breakout | 74.15 | -25.85 | 225 | 34.2 | -17.88 | -7.95 | -19.91 | 58 |
| 33 | Keltner breakout · 1h | breakout | 74.14 | -25.86 | 163 | 25.2 | -24.18 | -5.43 | -25.65 | 136 |
| 34 | Ichimoku · 1h | trend | 73.38 | -26.62 | 129 | 15.5 | -24.11 | -5.91 | -24.75 | 89 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.28 | -26.72 | 3 | 0.0 | -21.24 | -2.61 | -33.66 | 1 |
| 36 | ADX DI cross · 1h | trend | 72.96 | -27.04 | 302 | 21.2 | -36.57 | -6.25 | -39.16 | 292 |
| 37 | Donchian 55/20 · 1h | breakout | 72.48 | -27.52 | 107 | 13.1 | -30.64 | -7.77 | -30.74 | 78 |
| 38 | Daily: Momentum burst | daily | 72.02 | -27.98 | 32 | 18.8 | -30.75 | -4.18 | -35.32 | 29 |
| 39 | Supertrend · 1h | trend | 67.20 | -32.80 | 247 | 21.1 | -36.24 | -6.25 | -37.52 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 66.69 | -33.31 | 236 | 24.6 | -31.54 | -7.71 | -33.43 | 188 |
| 41 | RSI momentum · 1h | momentum | 63.83 | -36.17 | 224 | 17.0 | -40.13 | -8.12 | -40.96 | 185 |
| 42 | Donchian 20/10 · 1h | breakout | 63.53 | -36.47 | 210 | 18.6 | -36.14 | -7.03 | -38.10 | 184 |
| 43 | MACD zero-line · 1h | trend | 63.31 | -36.69 | 223 | 20.6 | -33.03 | -7.82 | -34.51 | 186 |
| 44 | OBV trend · 1h | momentum | 63.25 | -36.75 | 374 | 19.3 | -36.05 | -8.45 | -36.09 | 185 |
| 45 | EMA 20/50 cross · 1h | trend | 62.59 | -37.41 | 150 | 9.3 | -35.65 | -9.54 | -35.87 | 112 |
| 46 | Triple EMA stack · 1h | trend | 61.51 | -38.49 | 197 | 14.7 | -34.57 | -7.82 | -35.10 | 134 |
| 47 | ROC + volume · 1h | momentum | 61.50 | -38.50 | 517 | 27.9 | -32.91 | -5.60 | -34.89 | 307 |
| 48 | Heikin-Ashi · 1h | trend | 60.58 | -39.42 | 645 | 24.0 | -43.15 | -7.50 | -45.37 | 606 |
| 49 | Stochastic reversion · 1h | reversion | 59.96 | -40.04 | 489 | 36.8 | -42.70 | -4.64 | -43.33 | 448 |
| 50 | Hold BTC | benchmark | 59.36 | -40.64 | 6 | 0.0 | -45.82 | -5.65 | -52.55 | 1 |
| 51 | EMA 9/21 cross · 1h | trend | 59.16 | -40.84 | 345 | 13.3 | -37.62 | -7.51 | -40.56 | 292 |
| 52 | MACD cross · 1h | trend | 54.10 | -45.90 | 558 | 21.9 | -52.94 | -8.43 | -56.79 | 488 |
| 53 | MFI reversion · 1h | reversion | 52.96 | -47.04 | 625 | 31.8 | -47.04 | -6.41 | -49.01 | 203 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.89 | -9.36 | -59.02 | 711 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.94 | -9.80 | -60.57 | 604 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -36.82 | -98.99 | 5355 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.53 | -28.37 | -83.15 | 1360 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.95 | -40.35 | -92.98 | 2324 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.61 | -25.85 | -90.98 | 1876 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.09 | -29.02 | -89.19 | 2191 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.69 | -23.29 | -84.75 | 1795 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -41.60 | -97.85 | 3350 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.72 | -41.60 | -95.75 | 3238 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.11 | -32.99 | -92.12 | 2143 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.15 | -27.89 | -78.18 | 1485 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -55.39 | -99.75 | 6309 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.14 | -31.39 | -92.20 | 2458 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.13 | -32.53 | -93.13 | 3002 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.04 | -99.78 | 5979 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.37 | -37.17 | -92.42 | 2170 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.88 | -17.98 | -49.36 | 649 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.83 | -21.45 | -78.96 | 1683 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.94 | -10.76 | -61.19 | 1149 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.75 | -47.33 | -96.76 | 3106 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.49 | -3.74 | -34.62 | 228 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -51.97 | -8.14 | -53.25 | 511 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.25 | -55.87 | -99.26 | 5124 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.92 | -21.18 | -69.01 | 1184 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.58 | -37.65 | -93.64 | 2641 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.43 | -4.98 | -48.94 | 287 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.97 | -5.21 | -44.96 | 454 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.25 | -27.57 | -81.37 | 1582 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -61.23 | -99.77 | 6458 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.32 | -29.57 | -93.53 | 2541 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.31 | -20.90 | -86.80 | 2071 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.36 | -28.34 | -92.88 | 2174 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.45 | -48.46 | -98.45 | 4081 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.14 | -41.10 | -90.32 | 2231 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.07 | -26.91 | -66.09 | 754 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.12 | -19.69 | -69.26 | 1113 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.89 | -17.59 | -87.93 | 1881 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.33 | -47.60 | -98.34 | 4424 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -91.28 | -99.91 | 8110 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -48.33 | -6.51 | -53.78 | 312 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-06T20:00 | OBV trend · 1h | buy | SOL-USD | 15.83 | — | entry signal |
| 2026-12-06T20:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 6.96 | — | entry signal |
| 2026-12-06T19:00 | Heikin-Ashi · 1h | buy | ETH-USD | 5.00 | — | rebalance up |
| 2026-12-06T19:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 4.76 | — | rebalance up |
| 2026-12-06T19:00 | Heikin-Ashi · 1h | sell | XRP-USD | 4.71 | 0.11 | exit signal |
| 2026-12-06T19:00 | Heikin-Ashi · 1h | sell | SOL-USD | 10.10 | 0.22 | exit signal |
| 2026-12-06T19:00 | Heikin-Ashi · 1h | sell | BTC-USD | 10.06 | 0.18 | exit signal |
| 2026-12-06T14:00 | Squeeze breakout · 1h | buy | XRP-USD | 20.42 | — | entry signal |
| 2026-12-06T13:00 | Volume breakout · 1h | buy | BTC-USD | 18.53 | — | entry signal |
| 2026-12-06T13:00 | Keltner breakout · 1h | buy | SOL-USD | 18.47 | — | entry signal |
| 2026-12-06T13:00 | Keltner breakout · 1h | buy | DOGE-USD | 18.47 | — | entry signal |
| 2026-12-06T13:00 | Bollinger breakout · 1h | buy | DOGE-USD | 9.94 | — | entry signal |
| 2026-12-06T13:00 | Bollinger breakout · 1h | sell | SOL-USD | 3.68 | 0.13 | rebalance down |
| 2026-12-06T13:00 | Bollinger breakout · 1h | sell | BTC-USD | 3.58 | 0.10 | rebalance down |
| 2026-12-06T13:00 | Donchian 20/10 · 1h | buy | ETH-USD | 5.11 | — | entry signal |
| 2026-12-06T13:00 | Donchian 20/10 · 1h | buy | BTC-USD | 9.05 | — | entry signal |
| 2026-12-06T13:00 | Donchian 20/10 · 1h | sell | SOL-USD | 7.03 | 0.25 | rebalance down |
| 2026-12-06T13:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 7.14 | 0.35 | rebalance down |
| 2026-12-06T13:00 | ROC + volume · 1h | buy | XRP-USD | 10.22 | — | entry signal |
| 2026-12-06T13:00 | ROC + volume · 1h | buy | ETH-USD | 10.22 | — | entry signal |
| 2026-12-06T13:00 | ROC + volume · 1h | buy | DOGE-USD | 10.22 | — | entry signal |
| 2026-12-06T13:00 | ROC + volume · 1h | buy | BTC-USD | 10.22 | — | entry signal |
| 2026-12-06T13:00 | ROC + volume · 1h | sell | SOL-USD | 5.52 | 0.18 | rebalance down |
| 2026-12-06T13:00 | Supertrend · 1h | buy | ETH-USD | 1.80 | — | entry signal |
| 2026-12-06T13:00 | Supertrend · 1h | buy | DOGE-USD | 8.38 | — | entry signal |
| 2026-12-06T13:00 | Supertrend · 1h | buy | BTC-USD | 8.38 | — | entry signal |
| 2026-12-06T13:00 | Supertrend · 1h | sell | SOL-USD | 5.26 | 0.11 | rebalance down |
| 2026-12-06T13:00 | MACD zero-line · 1h | buy | XRP-USD | 5.50 | — | entry signal |
| 2026-12-06T13:00 | MACD zero-line · 1h | buy | DOGE-USD | 10.51 | — | entry signal |
| 2026-12-06T13:00 | MACD zero-line · 1h | buy | BTC-USD | 10.51 | — | entry signal |
| 2026-12-06T13:00 | MACD zero-line · 1h | sell | SOL-USD | 5.57 | 0.17 | rebalance down |
| 2026-12-06T13:00 | MACD zero-line · 1h | sell | ETH-USD | 5.29 | 0.07 | rebalance down |
| 2026-12-06T12:00 | Heikin-Ashi · 1h | buy | XRP-USD | 4.60 | — | entry signal |
| 2026-12-06T12:00 | Heikin-Ashi · 1h | buy | SOL-USD | 9.88 | — | entry signal |
| 2026-12-06T12:00 | Heikin-Ashi · 1h | buy | BTC-USD | 9.88 | — | entry signal |
| 2026-12-06T12:00 | Heikin-Ashi · 1h | sell | ETH-USD | 4.58 | 0.13 | rebalance down |
| 2026-12-06T12:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 5.24 | 0.15 | rebalance down |
| 2026-12-06T11:00 | Squeeze breakout · 1h | buy | BTC-USD | 20.31 | — | entry signal |
| 2026-12-06T11:00 | Bollinger breakout · 1h | buy | BTC-USD | 16.38 | — | entry signal |
| 2026-12-06T11:00 | Supertrend · 1h | buy | SOL-USD | 13.35 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-08 21:35:05.000223+00:00 -> 2026-12-06 21:45:05.000223+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
