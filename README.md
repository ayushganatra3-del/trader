# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T16:10:05.000142+00:00 · 81763 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.84 (-24.16%)

Closed trades 271, win rate 36.5%, fees £7.27, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-02 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-01)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 27.26 · VIX 19.26 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, LABU 5.2, AAPL 3.9, META 3.9, SQQQ 3.8, PLTR 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 18234 decisions in 2520 calls, $0.2393 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T16:10 | 8 / 19 / 3 | MSTR 15% |  |
| Breezy | 2026-12-02T16:10 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-02T16:10 | 6 / 22 / 2 | MSTR 81% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.07 | +1.46% | 10 |
| Stochastic reversion | LABU | 2.98 | +12.75% | 7 |
| CCI reversion | TNA | 2.86 | +6.36% | 10 |
| OBV trend | QQQ | 2.83 | +1.97% | 8 |
| Triple EMA stack | LABU | 2.79 | +10.65% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.67 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.61 | 15.61 | 0 | — | 14.88 | 4.88 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 2.23 | 0.55 | -9.11 | 30 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.54 | 4.54 | 0 | — | 6.98 | 1.73 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 103.66 | 3.66 | 70 | 45.7 | 10.94 | 1.70 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 2.67 | 0.93 | -5.59 | 226 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.85 | -1.15 | 0 | — | 1.05 | 0.36 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 98.23 | -1.77 | 266 | 33.8 | 5.94 | 1.96 | -4.98 | 186 |
| 11 | Hold SPY | benchmark | 97.75 | -2.25 | 0 | — | -3.00 | -0.73 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.15 | -2.85 | 26 | 19.2 | -1.63 | -1.13 | -6.59 | 26 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.38 | -3.12 | -7.38 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.87 | -20.08 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.49 | -5.51 | 184 | 33.2 | -2.07 | -2.18 | -4.17 | 50 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.11 | -6.89 | 0 | — | -9.41 | -1.95 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.16 | -9.84 | 526 | 36.3 | -3.08 | -0.83 | -11.85 | 538 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.46 | -11.18 | 22 |
| 19 | Trend pullback · 1h | trend | 89.12 | -10.88 | 125 | 23.2 | -3.99 | -3.28 | -5.44 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.11 | -3.18 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum ⏸ | meta | 85.58 | -14.42 | 29 | 41.4 | -43.55 | -1.72 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.56 | -16.44 | 22 | 18.2 | -15.66 | -3.75 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.39 | -0.82 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.33 | -17.67 | 195 | 40.5 | -16.05 | -3.14 | -20.11 | 147 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.45 | -5.80 | -16.55 | 61 |
| 26 | Opening range 15m | breakout | 80.28 | -19.72 | 680 | 32.8 | -14.95 | -3.96 | -21.32 | 693 |
| 27 | Parabolic SAR · 1h | trend | 78.44 | -21.56 | 234 | 29.1 | -25.46 | -5.95 | -28.41 | 182 |
| 28 | Agent (aggressive) | meta | 77.85 | -22.15 | 125 | 35.2 | -10.80 | -2.84 | -13.76 | 88 |
| 29 | Volume breakout · 1h | breakout | 77.85 | -22.15 | 207 | 33.3 | -19.49 | -8.74 | -20.42 | 60 |
| 30 | Agent | meta | 75.84 | -24.16 | 271 | 36.5 | -24.70 | -5.43 | -26.47 | 202 |
| 31 | Keltner breakout · 1h | breakout | 75.35 | -24.65 | 152 | 23.0 | -23.13 | -5.81 | -24.90 | 148 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 75.31 | -24.69 | 3 | 0.0 | -16.59 | -1.73 | -33.66 | 1 |
| 33 | Max aggression: 1-day momentum | meta | 74.63 | -25.37 | 37 | 29.7 | -50.12 | -2.88 | -63.62 | 36 |
| 34 | Donchian 55/20 · 1h | breakout | 74.51 | -25.49 | 100 | 12.0 | -25.56 | -6.58 | -27.06 | 75 |
| 35 | Connors RSI(2) · 1h | reversion | 74.46 | -25.54 | 262 | 38.9 | -15.83 | -7.15 | -16.05 | 65 |
| 36 | ADX DI cross · 1h | trend | 74.11 | -25.89 | 280 | 20.0 | -34.39 | -6.07 | -38.40 | 288 |
| 37 | Ichimoku · 1h | trend | 73.03 | -26.97 | 127 | 15.0 | -25.95 | -6.37 | -27.28 | 97 |
| 38 | Daily: Momentum burst | daily | 72.99 | -27.01 | 32 | 18.8 | -30.47 | -4.10 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.63 | -29.37 | 228 | 18.4 | -33.50 | -6.09 | -38.96 | 217 |
| 40 | Hold BTC | benchmark | 69.51 | -30.49 | 3 | 0.0 | -29.45 | -5.33 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.84 | -31.16 | 227 | 23.3 | -30.62 | -8.07 | -32.33 | 196 |
| 42 | MACD zero-line · 1h | trend | 66.95 | -33.05 | 209 | 17.7 | -29.75 | -7.39 | -33.24 | 192 |
| 43 | Stochastic reversion · 1h | reversion | 66.53 | -33.47 | 437 | 40.3 | -34.65 | -3.66 | -42.83 | 418 |
| 44 | OBV trend · 1h | momentum | 66.24 | -33.76 | 352 | 19.0 | -36.97 | -9.23 | -38.22 | 212 |
| 45 | RSI momentum · 1h | momentum | 66.03 | -33.97 | 212 | 15.6 | -36.84 | -7.49 | -39.31 | 190 |
| 46 | Donchian 20/10 · 1h | breakout | 64.55 | -35.45 | 195 | 16.4 | -35.13 | -7.41 | -39.92 | 193 |
| 47 | EMA 20/50 cross · 1h | trend | 64.03 | -35.97 | 143 | 9.1 | -34.41 | -9.57 | -35.78 | 122 |
| 48 | Triple EMA stack · 1h | trend | 64.02 | -35.98 | 186 | 14.5 | -36.82 | -9.14 | -38.36 | 154 |
| 49 | ROC + volume · 1h | momentum | 63.22 | -36.78 | 495 | 26.9 | -35.48 | -6.52 | -38.27 | 316 |
| 50 | MFI reversion · 1h | reversion | 62.09 | -37.91 | 575 | 32.7 | -34.75 | -5.03 | -39.11 | 190 |
| 51 | Heikin-Ashi · 1h | trend | 61.89 | -38.10 | 612 | 24.0 | -43.04 | -7.98 | -45.41 | 615 |
| 52 | EMA 9/21 cross · 1h | trend | 61.07 | -38.93 | 326 | 12.6 | -40.02 | -8.31 | -44.91 | 297 |
| 53 | MACD cross · 1h | trend | 60.01 | -39.99 | 519 | 21.4 | -49.26 | -8.77 | -54.07 | 495 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -27.06 | -3.79 | -30.84 | 267 |
| 55 | CCI reversion · 1h | reversion | 55.28 | -44.72 | 494 | 39.9 | -46.45 | -7.20 | -52.53 | 492 |
| 56 | VWAP momentum · 1h | momentum | 52.53 | -47.47 | 1188 | 22.7 | -56.65 | -11.44 | -57.21 | 1153 |
| 57 | Bollinger reversion · 1h | reversion | 52.43 | -47.56 | 423 | 36.9 | -39.51 | -4.77 | -45.00 | 434 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.19 | -9.13 | -56.57 | 673 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.14 | -8.88 | -57.92 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -40.17 | -98.90 | 5316 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.53 | -29.82 | -81.97 | 1351 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.32 | -41.26 | -93.40 | 2352 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.45 | -28.96 | -89.60 | 1835 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.26 | -30.79 | -89.34 | 2173 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.80 | -24.73 | -86.88 | 1865 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -45.06 | -97.90 | 3293 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.14 | -43.30 | -96.17 | 3304 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.58 | -33.11 | -92.58 | 2111 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.73 | -29.75 | -80.01 | 1530 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -58.29 | -99.69 | 6137 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.10 | -33.06 | -92.10 | 2426 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.77 | -34.51 | -93.81 | 3090 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.71 | -99.78 | 5936 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.53 | -40.97 | -92.53 | 2150 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.77 | -18.22 | -48.79 | 653 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.83 | -21.64 | -76.83 | 1599 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.03 | -47.56 | -97.03 | 3173 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.07 | -59.09 | -99.08 | 5023 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.11 | -22.02 | -68.11 | 1184 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.97 | -40.28 | -93.97 | 2604 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.94 | -5.50 | -51.92 | 276 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.95 | -28.48 | -81.95 | 1619 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -69.59 | -99.72 | 6335 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.54 | -31.57 | -91.61 | 2461 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.42 | -20.49 | -83.62 | 1958 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.58 | -33.20 | -91.68 | 2137 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.08 | -48.70 | -98.10 | 3965 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.40 | -43.39 | -89.45 | 2148 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.19 | -27.23 | -66.27 | 768 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -70.01 | -23.14 | -70.44 | 1146 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.59 | -19.67 | -84.70 | 1789 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.01 | -51.07 | -98.05 | 4317 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -92.68 | -99.92 | 8136 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.62 | -5.94 | -50.96 | 279 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T16:10 | Agent (rotation) | sell | SQQQ | 8.07 | -0.14 | selected signal exited |
| 2026-12-02T16:10 | Opening range 30m | sell | SQQQ | 22.26 | -0.38 | stop-loss |
| 2026-12-02T16:06 | Opening range 15m | buy | MSTR | 10.74 | — | entry signal |
| 2026-12-02T16:06 | Opening range 15m | buy | COIN | 11.45 | — | entry signal |
| 2026-12-02T16:06 | Opening range 15m | sell | TSLA | 4.56 | 0.00 | rebalance down |
| 2026-12-02T16:06 | Opening range 15m | sell | TNA | 4.65 | 0.02 | rebalance down |
| 2026-12-02T16:06 | Opening range 15m | sell | IWM | 4.62 | 0.00 | rebalance down |
| 2026-12-02T16:06 | Opening range 15m | sell | BITX | 4.53 | -0.01 | rebalance down |
| 2026-12-02T16:00 | OBV trend · 1h | sell | DOGE-USD | 3.90 | 0.09 | exit signal |
| 2026-12-02T16:00 | Trend pullback · 1h | sell | DOGE-USD | 22.12 | -0.30 | exit signal |
| 2026-12-02T16:00 | Parabolic SAR · 1h | sell | DOGE-USD | 7.81 | -0.05 | exit signal |
| 2026-12-02T16:00 | Supertrend · 1h | buy | LABU | 2.58 | — | entry |
| 2026-12-02T16:00 | Supertrend · 1h | sell | XRP-USD | 2.58 | -0.05 | exit signal |
| 2026-12-02T16:00 | Opening range 15m | buy | BITX | 16.03 | — | entry signal |
| 2026-12-02T16:00 | Opening range 15m | sell | SQQQ | 19.86 | -0.28 | exit signal |
| 2026-12-02T16:00 | Gap and go | sell | SQQQ | 24.66 | -0.13 | exit signal |
| 2026-12-02T15:53 | Opening range 15m | buy | LABU | 4.01 | — | rebalance up |
| 2026-12-02T15:53 | Opening range 15m | sell | IWM | 4.01 | -0.00 | rebalance down |
| 2026-12-02T15:51 | Opening range 15m | buy | LABU | 8.15 | — | entry signal |
| 2026-12-02T15:51 | Opening range 15m | sell | TSLA | 4.12 | 0.01 | rebalance down |
| 2026-12-02T15:51 | Opening range 15m | sell | TNA | 4.03 | 0.00 | rebalance down |
| 2026-12-02T15:45 | CCI reversion · 1h | buy | ETH-USD | 3.23 | — | rebalance up |
| 2026-12-02T15:45 | CCI reversion · 1h | buy | BTC-USD | 3.26 | — | rebalance up |
| 2026-12-02T15:45 | CCI reversion · 1h | sell | XRP-USD | 9.11 | -0.15 | stop-loss |
| 2026-12-02T15:35 | Opening range 15m | buy | TNA | 20.06 | — | entry signal |
| 2026-12-02T15:35 | Opening range 15m | buy | IWM | 20.07 | — | entry signal |
| 2026-12-02T15:30 | MFI reversion · 1h | buy | SQQQ | 10.44 | — | entry signal |
| 2026-12-02T15:30 | MFI reversion · 1h | sell | MSTR | 3.14 | -0.07 | rebalance down |
| 2026-12-02T15:30 | MFI reversion · 1h | sell | ETHU | 3.76 | 0.00 | rebalance down |
| 2026-12-02T15:30 | MFI reversion · 1h | sell | BITX | 3.54 | 0.02 | rebalance down |
| 2026-12-02T15:30 | Connors RSI(2) · 1h | buy | META | 18.61 | — | entry signal |
| 2026-12-02T15:30 | Volume breakout · 1h | buy | LABU | 19.46 | — | entry signal |
| 2026-12-02T15:30 | Volume breakout · 1h | sell | GOOGL | 19.12 | -0.41 | exit signal |
| 2026-12-02T15:30 | Donchian 20/10 · 1h | sell | GOOGL | 3.50 | -0.06 | exit signal |
| 2026-12-02T15:30 | ROC + volume · 1h | buy | QQQ | 4.50 | — | entry signal |
| 2026-12-02T15:30 | ROC + volume · 1h | buy | AMZN | 4.50 | — | entry signal |
| 2026-12-02T15:30 | ROC + volume · 1h | buy | AMD | 4.50 | — | entry signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | buy | SQQQ | 13.16 | — | entry signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | buy | PLTR | 7.71 | — | rebalance up |
| 2026-12-02T15:30 | VWAP momentum · 1h | buy | LABU | 13.18 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 16:10:05.000142+00:00 -> 2026-12-02 16:20:05.000142+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
