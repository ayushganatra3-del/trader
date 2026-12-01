# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T23:15:05.000111+00:00 · 80884 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.66 (-24.34%)

Closed trades 269, win rate 36.1%, fees £7.23, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-01 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-01)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 30.46 · VIX 19.31 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, LABU 5.2, AAPL 3.9, META 3.9, SQQQ 3.8, PLTR 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 42795 decisions in 3591 calls, $0.5288 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T23:15 | 2 / 3 / 0 | cash |  |
| Breezy | 2026-12-01T23:15 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-01T23:15 | 3 / 2 / 0 | ETH-USD 54% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| OBV trend | QQQ | 2.37 | +1.70% | 7 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.67 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.82 | 15.82 | 0 | — | 15.22 | 5.10 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.63 | 4.63 | 0 | — | 6.07 | 1.69 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.12 | 2.12 | 70 | 45.7 | 9.31 | 1.49 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.70 | -0.30 | 251 | 32.3 | 3.59 | 1.23 | -5.59 | 224 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.93 | -1.07 | 0 | — | -0.71 | -0.01 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 97.79 | -2.21 | 265 | 34.0 | 4.59 | 1.53 | -4.98 | 178 |
| 11 | Hold SPY | benchmark | 97.78 | -2.22 | 0 | — | -3.05 | -0.69 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.09 | -2.91 | 26 | 19.2 | -1.65 | -1.14 | -6.24 | 24 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.94 | -3.19 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 181 | 33.1 | -1.74 | -1.90 | -4.00 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.21 | -6.79 | 0 | — | -8.26 | -1.67 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.52 | -8.48 | 28 | 39.3 | -43.34 | -1.71 | -67.33 | 22 |
| 18 | Opening range 30m | breakout | 90.51 | -9.49 | 525 | 36.4 | -2.30 | -0.59 | -12.40 | 545 |
| 19 | Trend pullback · 1h | trend | 89.78 | -10.21 | 122 | 23.8 | -5.19 | -3.97 | -6.82 | 18 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.46 | -11.18 | 22 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.62 | -3.25 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.71 | -16.29 | 21 | 19.0 | -15.36 | -3.48 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.54 | -0.74 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -16.05 | -3.14 | -20.11 | 147 |
| 25 | Opening range 15m | breakout | 81.70 | -18.30 | 668 | 33.4 | -12.56 | -3.30 | -21.36 | 677 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.76 | -5.85 | -16.13 | 65 |
| 27 | Parabolic SAR · 1h | trend | 79.08 | -20.92 | 231 | 28.6 | -24.82 | -5.78 | -28.40 | 180 |
| 28 | Volume breakout · 1h | breakout | 79.08 | -20.92 | 200 | 34.0 | -16.30 | -6.10 | -20.24 | 64 |
| 29 | Agent (aggressive) | meta | 77.76 | -22.24 | 124 | 34.7 | -10.92 | -2.87 | -13.76 | 87 |
| 30 | Agent | meta | 75.66 | -24.34 | 269 | 36.1 | -24.80 | -5.45 | -26.47 | 201 |
| 31 | Max aggression: 1-day momentum | meta | 75.47 | -24.53 | 36 | 30.6 | -50.59 | -2.93 | -63.62 | 36 |
| 32 | Keltner breakout · 1h | breakout | 75.43 | -24.57 | 149 | 23.5 | -23.27 | -5.81 | -26.05 | 151 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 74.95 | -25.05 | 3 | 0.0 | -17.58 | -1.91 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 74.86 | -25.14 | 277 | 19.9 | -33.77 | -5.95 | -38.27 | 285 |
| 35 | Connors RSI(2) · 1h | reversion | 74.78 | -25.22 | 257 | 39.7 | -16.01 | -7.21 | -16.11 | 66 |
| 36 | Donchian 55/20 · 1h | breakout | 74.40 | -25.60 | 99 | 12.1 | -26.77 | -6.99 | -28.12 | 78 |
| 37 | Ichimoku · 1h | trend | 73.58 | -26.42 | 123 | 14.6 | -24.96 | -6.14 | -26.39 | 95 |
| 38 | Daily: Momentum burst | daily | 72.87 | -27.13 | 31 | 16.1 | -30.56 | -4.11 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 70.95 | -29.05 | 227 | 18.5 | -34.62 | -6.18 | -40.49 | 214 |
| 40 | Hold BTC | benchmark | 69.54 | -30.46 | 3 | 0.0 | -28.63 | -5.07 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.16 | -30.84 | 225 | 23.1 | -29.91 | -7.86 | -32.15 | 206 |
| 42 | MACD zero-line · 1h | trend | 67.75 | -32.25 | 206 | 16.5 | -28.89 | -7.13 | -33.32 | 192 |
| 43 | OBV trend · 1h | momentum | 66.89 | -33.11 | 345 | 19.1 | -36.04 | -8.93 | -38.07 | 210 |
| 44 | Stochastic reversion · 1h | reversion | 66.43 | -33.57 | 437 | 40.3 | -33.68 | -3.52 | -42.28 | 415 |
| 45 | RSI momentum · 1h | momentum | 66.02 | -33.98 | 211 | 15.6 | -36.78 | -7.59 | -39.55 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 65.02 | -34.98 | 192 | 16.7 | -35.45 | -7.46 | -40.44 | 201 |
| 47 | EMA 20/50 cross · 1h | trend | 64.57 | -35.43 | 139 | 9.4 | -33.28 | -9.29 | -34.86 | 121 |
| 48 | Triple EMA stack · 1h | trend | 64.32 | -35.68 | 183 | 14.8 | -35.78 | -8.83 | -37.62 | 154 |
| 49 | ROC + volume · 1h | momentum | 64.07 | -35.93 | 486 | 26.3 | -34.55 | -6.38 | -38.14 | 336 |
| 50 | Heikin-Ashi · 1h | trend | 63.30 | -36.70 | 599 | 23.5 | -40.76 | -7.45 | -45.52 | 618 |
| 51 | MFI reversion · 1h | reversion | 63.18 | -36.82 | 575 | 32.7 | -34.01 | -4.86 | -39.25 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 61.63 | -38.37 | 323 | 12.7 | -39.14 | -7.97 | -44.28 | 300 |
| 53 | MACD cross · 1h | trend | 60.95 | -39.05 | 514 | 21.0 | -48.42 | -8.54 | -54.03 | 491 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -30.12 | -4.30 | -33.58 | 263 |
| 55 | CCI reversion · 1h | reversion | 55.34 | -44.66 | 492 | 39.8 | -46.13 | -7.10 | -52.67 | 488 |
| 56 | VWAP momentum · 1h | momentum | 53.53 | -46.47 | 1172 | 22.8 | -54.99 | -10.94 | -57.18 | 1162 |
| 57 | Bollinger reversion · 1h | reversion | 52.92 | -47.08 | 422 | 36.7 | -38.78 | -4.64 | -44.87 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.20 | -8.79 | -57.28 | 682 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.29 | -8.66 | -58.95 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -39.97 | -98.87 | 5261 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.70 | -30.12 | -82.16 | 1353 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.21 | -41.23 | -93.23 | 2349 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.24 | -28.80 | -89.25 | 1820 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.08 | -30.62 | -89.44 | 2179 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.07 | -25.25 | -87.24 | 1893 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -45.25 | -97.92 | 3312 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.23 | -44.33 | -96.25 | 3318 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.47 | -33.25 | -92.47 | 2101 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.70 | -29.90 | -80.57 | 1527 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -58.13 | -99.68 | 6106 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.69 | -32.45 | -91.78 | 2431 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.97 | -35.04 | -93.98 | 3096 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.39 | -99.79 | 5942 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.48 | -41.01 | -92.54 | 2165 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.18 | -18.09 | -49.05 | 649 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.80 | -21.18 | -76.05 | 1602 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.10 | -48.09 | -97.10 | 3191 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.05 | -59.20 | -99.05 | 5002 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.53 | -21.74 | -68.04 | 1198 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.79 | -39.56 | -93.79 | 2617 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.22 | -5.38 | -51.40 | 277 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.94 | -28.52 | -82.18 | 1625 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -69.90 | -99.71 | 6330 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.54 | -31.64 | -91.54 | 2441 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.45 | -20.60 | -83.53 | 1954 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.66 | -33.66 | -91.67 | 2118 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.03 | -47.53 | -98.04 | 3942 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.19 | -43.03 | -89.19 | 2146 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.42 | -27.42 | -66.44 | 771 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.53 | -23.07 | -70.06 | 1149 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.29 | -19.26 | -84.47 | 1800 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.95 | -50.31 | -97.95 | 4295 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -101.84 | -99.93 | 8152 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.69 | -6.04 | -52.48 | 294 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T23:01 | Stochastic reversion · 1h | buy | ETH-USD | 16.62 | — | entry signal |
| 2026-12-01T23:01 | Connors RSI(2) · 1h | buy | XRP-USD | 7.77 | — | entry signal |
| 2026-12-01T23:01 | Connors RSI(2) · 1h | buy | SOL-USD | 14.97 | — | entry signal |
| 2026-12-01T23:01 | Connors RSI(2) · 1h | buy | DOGE-USD | 14.97 | — | entry signal |
| 2026-12-01T23:01 | Donchian 20/10 · 1h | sell | SOL-USD | 3.51 | -0.05 | exit signal |
| 2026-12-01T23:01 | Donchian 20/10 · 1h | sell | BTC-USD | 3.50 | -0.06 | exit signal |
| 2026-12-01T23:01 | OBV trend · 1h | sell | SOL-USD | 3.89 | -0.02 | exit signal |
| 2026-12-01T23:01 | RSI momentum · 1h | buy | XRP-USD | 3.67 | — | entry |
| 2026-12-01T23:01 | RSI momentum · 1h | sell | DOGE-USD | 5.41 | 0.07 | exit signal |
| 2026-12-01T23:01 | RSI momentum · 1h | sell | BTC-USD | 1.61 | -0.03 | exit signal |
| 2026-12-01T23:01 | ROC + volume · 1h | sell | XRP-USD | 3.00 | -0.04 | exit signal |
| 2026-12-01T23:01 | VWAP momentum · 1h | sell | XRP-USD | 1.04 | -0.02 | exit signal |
| 2026-12-01T23:01 | Trend pullback · 1h | sell | DOGE-USD | 22.40 | -0.32 | exit signal |
| 2026-12-01T23:01 | Ichimoku · 1h | sell | BTC-USD | 10.36 | -0.15 | exit signal |
| 2026-12-01T23:01 | Supertrend · 1h | buy | XRP-USD | 2.63 | — | entry |
| 2026-12-01T23:01 | Supertrend · 1h | buy | SOL-USD | 3.23 | — | entry |
| 2026-12-01T23:01 | Supertrend · 1h | sell | ETH-USD | 2.87 | -0.07 | exit signal |
| 2026-12-01T23:01 | Supertrend · 1h | sell | BTC-USD | 2.98 | -0.08 | exit signal |
| 2026-12-01T22:45 | Stochastic reversion · 1h | sell | ETH-USD | 16.29 | -0.47 | stop-loss |
| 2026-12-01T22:45 | Trend pullback · 1h | sell | SOL-USD | 22.18 | -0.54 | stop-loss |
| 2026-12-01T22:45 | Parabolic SAR · 1h | sell | XRP-USD | 2.70 | -0.07 | stop-loss |
| 2026-12-01T22:40 | Keltner breakout · 1h | sell | SOL-USD | 7.33 | -0.10 | stop-loss |
| 2026-12-01T22:40 | Donchian 55/20 · 1h | sell | ETH-USD | 7.99 | -0.23 | stop-loss |
| 2026-12-01T22:40 | Ichimoku · 1h | sell | ETH-USD | 10.23 | -0.29 | stop-loss |
| 2026-12-01T22:40 | Triple EMA stack · 1h | sell | ETH-USD | 5.64 | -0.16 | stop-loss |
| 2026-12-01T22:40 | EMA 20/50 cross · 1h | buy | XRP-USD | 3.59 | — | entry |
| 2026-12-01T22:40 | EMA 20/50 cross · 1h | sell | ETH-USD | 4.78 | -0.14 | stop-loss |
| 2026-12-01T22:00 | ROC + volume · 1h | sell | SOL-USD | 2.89 | -0.03 | exit signal |
| 2026-12-01T22:00 | VWAP momentum · 1h | sell | SOL-USD | 1.70 | -0.02 | exit signal |
| 2026-12-01T21:00 | Parabolic SAR · 1h | buy | XRP-USD | 2.77 | — | entry signal |
| 2026-12-01T20:55 | Agent (rotation) | sell | UPRO | 3.24 | 0.01 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | TSLA | 2.70 | 0.01 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | TQQQ | 3.28 | 0.05 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | TNA | 2.70 | 0.02 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | TECL | 3.28 | 0.05 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | SPY | 2.49 | 0.00 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | SOXL | 2.79 | 0.09 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | QQQ | 3.25 | 0.02 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | META | 2.70 | 0.01 | selected signal exited |
| 2026-12-01T20:55 | Agent (rotation) | sell | LABU | 2.18 | 0.00 | selected signal exited |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 23:15:05.000111+00:00 -> 2026-12-01 23:25:05.000111+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
