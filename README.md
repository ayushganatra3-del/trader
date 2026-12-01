# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T23:45:05.000128+00:00 · 80912 ticks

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

Today: 43215 decisions in 3675 calls, $0.5347 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T23:45 | 2 / 2 / 1 | cash |  |
| Breezy | 2026-12-01T23:45 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-01T23:45 | 1 / 4 / 0 | ETH-USD 50% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |
| CCI reversion | TNA | 2.36 | +5.31% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.67 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.81 | 15.81 | 0 | — | 15.22 | 5.10 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.62 | 4.62 | 0 | — | 6.07 | 1.69 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.11 | 2.11 | 70 | 45.7 | 9.31 | 1.49 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.70 | -0.30 | 251 | 32.3 | 3.10 | 1.07 | -5.59 | 224 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.92 | -1.08 | 0 | — | -0.71 | -0.01 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 97.78 | -2.22 | 265 | 34.0 | 4.59 | 1.53 | -4.98 | 178 |
| 11 | Hold SPY | benchmark | 97.77 | -2.23 | 0 | — | -3.05 | -0.69 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.08 | -2.92 | 26 | 19.2 | -1.75 | -1.20 | -6.65 | 25 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.94 | -3.19 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 181 | 33.1 | -2.12 | -2.35 | -4.38 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.20 | -6.80 | 0 | — | -8.26 | -1.67 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.51 | -8.48 | 28 | 39.3 | -43.34 | -1.70 | -67.33 | 22 |
| 18 | Opening range 30m | breakout | 90.51 | -9.49 | 525 | 36.4 | -2.30 | -0.59 | -12.40 | 545 |
| 19 | Trend pullback · 1h | trend | 89.76 | -10.24 | 122 | 23.8 | -5.22 | -3.98 | -6.82 | 18 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.46 | -11.18 | 22 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.62 | -3.25 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.71 | -16.29 | 21 | 19.0 | -15.36 | -3.48 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.54 | -0.74 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -16.05 | -3.14 | -20.11 | 147 |
| 25 | Opening range 15m | breakout | 81.70 | -18.30 | 668 | 33.4 | -12.56 | -3.30 | -21.36 | 677 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.58 | -5.79 | -16.13 | 64 |
| 27 | Parabolic SAR · 1h | trend | 79.07 | -20.93 | 231 | 28.6 | -24.82 | -5.78 | -28.40 | 180 |
| 28 | Volume breakout · 1h | breakout | 79.07 | -20.93 | 200 | 34.0 | -16.89 | -6.67 | -20.24 | 66 |
| 29 | Agent (aggressive) | meta | 77.76 | -22.24 | 124 | 34.7 | -10.92 | -2.87 | -13.76 | 87 |
| 30 | Agent | meta | 75.66 | -24.34 | 269 | 36.1 | -24.88 | -5.47 | -26.59 | 197 |
| 31 | Max aggression: 1-day momentum | meta | 75.47 | -24.53 | 36 | 30.6 | -50.59 | -2.93 | -63.62 | 36 |
| 32 | Keltner breakout · 1h | breakout | 75.42 | -24.58 | 149 | 23.5 | -23.39 | -5.83 | -26.52 | 152 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 74.94 | -25.05 | 3 | 0.0 | -17.58 | -1.91 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 74.86 | -25.14 | 277 | 19.9 | -33.77 | -5.95 | -38.27 | 285 |
| 35 | Connors RSI(2) · 1h | reversion | 74.57 | -25.43 | 258 | 39.5 | -16.22 | -7.27 | -16.23 | 66 |
| 36 | Donchian 55/20 · 1h | breakout | 74.38 | -25.61 | 99 | 12.1 | -26.78 | -6.99 | -28.12 | 78 |
| 37 | Ichimoku · 1h | trend | 73.55 | -26.45 | 123 | 14.6 | -24.99 | -6.15 | -26.39 | 95 |
| 38 | Daily: Momentum burst | daily | 72.87 | -27.13 | 31 | 16.1 | -30.56 | -4.11 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 70.94 | -29.06 | 227 | 18.5 | -34.63 | -6.18 | -40.49 | 214 |
| 40 | Hold BTC | benchmark | 69.33 | -30.67 | 3 | 0.0 | -28.92 | -5.14 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.15 | -30.85 | 225 | 23.1 | -29.91 | -7.86 | -32.15 | 206 |
| 42 | MACD zero-line · 1h | trend | 67.74 | -32.26 | 206 | 16.5 | -28.89 | -7.13 | -33.32 | 192 |
| 43 | OBV trend · 1h | momentum | 66.88 | -33.12 | 345 | 19.1 | -36.12 | -8.96 | -38.09 | 210 |
| 44 | Stochastic reversion · 1h | reversion | 66.40 | -33.60 | 437 | 40.3 | -33.70 | -3.53 | -42.28 | 415 |
| 45 | RSI momentum · 1h | momentum | 66.01 | -33.99 | 211 | 15.6 | -36.78 | -7.59 | -39.55 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 65.01 | -34.99 | 192 | 16.7 | -35.45 | -7.46 | -40.44 | 201 |
| 47 | EMA 20/50 cross · 1h | trend | 64.54 | -35.46 | 139 | 9.4 | -33.30 | -9.30 | -34.86 | 121 |
| 48 | Triple EMA stack · 1h | trend | 64.29 | -35.71 | 183 | 14.8 | -35.81 | -8.84 | -37.62 | 154 |
| 49 | ROC + volume · 1h | momentum | 64.07 | -35.94 | 486 | 26.3 | -34.45 | -6.35 | -38.13 | 336 |
| 50 | Heikin-Ashi · 1h | trend | 63.29 | -36.71 | 599 | 23.5 | -40.76 | -7.45 | -45.52 | 618 |
| 51 | MFI reversion · 1h | reversion | 63.18 | -36.82 | 575 | 32.7 | -34.01 | -4.86 | -39.25 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 61.62 | -38.38 | 323 | 12.7 | -39.16 | -7.98 | -44.28 | 300 |
| 53 | MACD cross · 1h | trend | 60.94 | -39.06 | 514 | 21.0 | -48.42 | -8.54 | -54.03 | 491 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -28.65 | -4.09 | -32.39 | 270 |
| 55 | CCI reversion · 1h | reversion | 55.34 | -44.66 | 492 | 39.8 | -46.13 | -7.10 | -52.67 | 488 |
| 56 | VWAP momentum · 1h | momentum | 53.53 | -46.47 | 1172 | 22.8 | -54.98 | -10.93 | -57.18 | 1162 |
| 57 | Bollinger reversion · 1h | reversion | 52.92 | -47.08 | 422 | 36.7 | -38.78 | -4.64 | -44.87 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.67 | -8.95 | -57.28 | 681 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.29 | -8.66 | -58.95 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -40.15 | -98.87 | 5267 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.61 | -30.10 | -82.00 | 1351 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.21 | -41.24 | -93.22 | 2349 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.24 | -28.81 | -89.27 | 1821 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.10 | -30.69 | -89.44 | 2179 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.08 | -25.25 | -87.24 | 1893 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -45.23 | -97.91 | 3309 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.20 | -44.00 | -96.22 | 3312 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.49 | -33.42 | -92.49 | 2105 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.73 | -30.03 | -80.48 | 1524 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -58.54 | -99.69 | 6112 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.71 | -32.48 | -91.79 | 2431 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.97 | -35.03 | -93.99 | 3096 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.40 | -99.79 | 5943 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.48 | -41.00 | -92.53 | 2165 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.13 | -18.04 | -49.05 | 648 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.08 | -21.51 | -76.40 | 1605 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.10 | -48.18 | -97.10 | 3187 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.06 | -59.13 | -99.06 | 5003 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.35 | -21.55 | -68.02 | 1195 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.78 | -39.43 | -93.78 | 2615 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.22 | -5.38 | -51.40 | 277 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.94 | -28.52 | -82.18 | 1625 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -69.74 | -99.71 | 6326 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.57 | -31.70 | -91.57 | 2442 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.53 | -20.68 | -83.56 | 1956 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.79 | -33.81 | -91.80 | 2119 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.04 | -47.61 | -98.04 | 3942 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.16 | -43.07 | -89.16 | 2141 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.87 | -27.97 | -66.87 | 772 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.63 | -23.12 | -70.08 | 1149 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.35 | -19.33 | -84.48 | 1800 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.95 | -50.33 | -97.95 | 4296 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -102.72 | -99.93 | 8149 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.69 | -6.04 | -52.48 | 294 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T23:25 | Connors RSI(2) · 1h | buy | XRP-USD | 10.92 | — | rebalance up |
| 2026-12-01T23:25 | Connors RSI(2) · 1h | sell | BTC-USD | 18.45 | -0.37 | stop-loss |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 23:45:05.000128+00:00 -> 2026-12-01 23:55:05.000128+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
