# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T16:40:05.000146+00:00 · 81789 ticks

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
| Copy: Insider buying | 2026-12-02 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: timed out |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-01)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 27.26 · VIX 19.26 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, LABU 5.2, AAPL 3.9, META 3.9, SQQQ 3.8, PLTR 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 20565 decisions in 2598 calls, $0.2665 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T16:40 | 4 / 17 / 8 | cash |  |
| Breezy | 2026-12-02T16:40 | 0 / 28 / 1 | cash |  |
| Boozy | 2026-12-02T16:40 | 5 / 23 / 1 | COIN 65% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.07 | +1.46% | 10 |
| Stochastic reversion | LABU | 2.98 | +12.75% | 7 |
| CCI reversion | TNA | 2.86 | +6.36% | 10 |
| Triple EMA stack | LABU | 2.79 | +10.65% | 8 |
| OBV trend | QQQ | 2.77 | +1.91% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.67 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.73 | 15.73 | 0 | — | 14.95 | 4.91 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 2.23 | 0.55 | -9.11 | 30 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.69 | 4.69 | 0 | — | 7.10 | 1.76 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 103.68 | 3.68 | 70 | 45.7 | 10.93 | 1.70 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 2.67 | 0.93 | -5.59 | 226 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.87 | -1.13 | 0 | — | 1.05 | 0.36 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 98.19 | -1.81 | 266 | 33.8 | 5.89 | 1.94 | -4.98 | 186 |
| 11 | Hold SPY | benchmark | 97.65 | -2.35 | 0 | — | -3.48 | -0.76 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.06 | -2.94 | 26 | 19.2 | -1.53 | -1.06 | -6.05 | 24 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.39 | -3.12 | -7.38 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.87 | -20.08 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.79 | -5.21 | 184 | 33.2 | -1.77 | -1.88 | -4.17 | 50 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.88 | -7.12 | 0 | — | -9.61 | -1.99 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.16 | -9.84 | 526 | 36.3 | -3.09 | -0.84 | -11.85 | 538 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.46 | -11.18 | 22 |
| 19 | Trend pullback · 1h | trend | 89.12 | -10.88 | 125 | 23.2 | -3.99 | -3.28 | -5.44 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.15 | -3.18 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum ⏸ | meta | 85.58 | -14.42 | 29 | 41.4 | -44.30 | -1.76 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.55 | -16.45 | 22 | 18.2 | -15.66 | -3.75 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.11 | -0.82 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.33 | -17.67 | 195 | 40.5 | -16.05 | -3.14 | -20.11 | 147 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.45 | -5.80 | -16.55 | 61 |
| 26 | Opening range 15m | breakout | 80.11 | -19.89 | 680 | 32.8 | -15.16 | -4.00 | -21.32 | 693 |
| 27 | Parabolic SAR · 1h | trend | 78.32 | -21.68 | 234 | 29.1 | -25.61 | -5.99 | -28.41 | 182 |
| 28 | Volume breakout · 1h | breakout | 78.09 | -21.91 | 208 | 33.7 | -19.16 | -8.61 | -20.42 | 59 |
| 29 | Agent (aggressive) | meta | 77.85 | -22.15 | 125 | 35.2 | -10.80 | -2.84 | -13.76 | 88 |
| 30 | Agent | meta | 75.84 | -24.16 | 271 | 36.5 | -24.71 | -5.43 | -26.47 | 202 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 75.31 | -24.68 | 3 | 0.0 | -16.88 | -1.73 | -33.66 | 1 |
| 32 | Keltner breakout · 1h | breakout | 75.27 | -24.73 | 152 | 23.0 | -23.22 | -5.84 | -24.83 | 145 |
| 33 | Donchian 55/20 · 1h | breakout | 74.61 | -25.39 | 100 | 12.0 | -25.48 | -6.55 | -27.06 | 75 |
| 34 | Connors RSI(2) · 1h | reversion | 74.53 | -25.47 | 262 | 38.9 | -15.76 | -7.11 | -16.05 | 65 |
| 35 | Max aggression: 1-day momentum | meta | 74.11 | -25.89 | 37 | 29.7 | -50.48 | -2.92 | -63.62 | 36 |
| 36 | ADX DI cross · 1h | trend | 73.96 | -26.04 | 280 | 20.0 | -34.53 | -6.11 | -38.39 | 289 |
| 37 | Ichimoku · 1h | trend | 73.20 | -26.80 | 127 | 15.0 | -25.79 | -6.33 | -27.28 | 97 |
| 38 | Daily: Momentum burst | daily | 72.82 | -27.18 | 32 | 18.8 | -30.63 | -4.13 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.49 | -29.51 | 228 | 18.4 | -35.26 | -6.34 | -40.42 | 215 |
| 40 | Hold BTC | benchmark | 69.26 | -30.74 | 3 | 0.0 | -30.25 | -5.39 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.64 | -31.36 | 227 | 23.3 | -30.40 | -7.99 | -31.92 | 193 |
| 42 | MACD zero-line · 1h | trend | 66.58 | -33.42 | 210 | 18.1 | -30.23 | -7.48 | -33.27 | 192 |
| 43 | Stochastic reversion · 1h | reversion | 66.44 | -33.56 | 437 | 40.3 | -34.67 | -3.66 | -42.75 | 417 |
| 44 | OBV trend · 1h | momentum | 66.15 | -33.85 | 352 | 19.0 | -36.97 | -9.21 | -38.10 | 213 |
| 45 | RSI momentum · 1h | momentum | 65.97 | -34.03 | 212 | 15.6 | -37.44 | -7.72 | -39.69 | 190 |
| 46 | Donchian 20/10 · 1h | breakout | 64.39 | -35.61 | 195 | 16.4 | -34.81 | -7.30 | -39.44 | 187 |
| 47 | EMA 20/50 cross · 1h | trend | 63.96 | -36.04 | 143 | 9.1 | -35.79 | -9.84 | -37.02 | 120 |
| 48 | Triple EMA stack · 1h | trend | 63.94 | -36.06 | 186 | 14.5 | -37.13 | -9.14 | -38.56 | 154 |
| 49 | ROC + volume · 1h | momentum | 63.14 | -36.86 | 495 | 26.9 | -35.02 | -6.41 | -37.73 | 315 |
| 50 | Heikin-Ashi · 1h | trend | 61.81 | -38.19 | 612 | 24.0 | -42.66 | -7.88 | -44.98 | 612 |
| 51 | MFI reversion · 1h | reversion | 61.72 | -38.28 | 575 | 32.7 | -35.17 | -5.09 | -39.13 | 190 |
| 52 | EMA 9/21 cross · 1h | trend | 60.97 | -39.03 | 326 | 12.6 | -40.32 | -8.38 | -44.99 | 297 |
| 53 | MACD cross · 1h | trend | 59.75 | -40.25 | 521 | 21.5 | -49.52 | -8.83 | -54.05 | 496 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -30.92 | -4.49 | -34.10 | 255 |
| 55 | CCI reversion · 1h | reversion | 55.23 | -44.77 | 494 | 39.9 | -46.50 | -7.22 | -52.53 | 492 |
| 56 | VWAP momentum · 1h | momentum | 52.71 | -47.29 | 1189 | 22.8 | -56.54 | -11.37 | -57.33 | 1153 |
| 57 | Bollinger reversion · 1h | reversion | 52.26 | -47.74 | 423 | 36.9 | -38.73 | -4.64 | -44.09 | 433 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.83 | -9.26 | -58.05 | 682 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.57 | -9.04 | -58.22 | 572 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -40.12 | -98.90 | 5303 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.54 | -29.90 | -81.95 | 1351 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.35 | -41.31 | -93.45 | 2353 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.42 | -28.96 | -89.60 | 1833 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.30 | -30.73 | -89.43 | 2174 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.80 | -24.75 | -86.87 | 1865 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -45.15 | -97.92 | 3302 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.15 | -43.18 | -96.20 | 3298 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.65 | -33.29 | -92.65 | 2110 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.53 | -29.93 | -79.84 | 1514 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -58.46 | -99.69 | 6136 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.08 | -33.06 | -92.09 | 2425 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.71 | -34.32 | -93.76 | 3090 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.94 | -99.78 | 5931 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.53 | -41.09 | -92.53 | 2150 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.65 | -18.22 | -48.66 | 652 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.81 | -21.71 | -76.81 | 1587 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.05 | -47.69 | -97.05 | 3179 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.08 | -59.35 | -99.08 | 5023 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.25 | -22.03 | -68.26 | 1187 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.97 | -40.31 | -93.98 | 2606 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.04 | -5.51 | -51.97 | 276 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.70 | -28.66 | -81.70 | 1611 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -69.81 | -99.72 | 6335 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.58 | -31.69 | -91.61 | 2461 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.52 | -20.59 | -83.64 | 1959 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.69 | -33.48 | -91.74 | 2118 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -48.77 | -98.10 | 3964 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.54 | -43.20 | -89.55 | 2158 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.36 | -27.14 | -66.44 | 769 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.75 | -23.01 | -70.27 | 1138 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.62 | -19.69 | -84.66 | 1786 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.03 | -51.29 | -98.05 | 4318 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -94.51 | -99.93 | 8121 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.87 | -6.26 | -52.91 | 297 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T16:32 | OBV trend · 1h | buy | SOXL | 3.90 | — | entry signal |
| 2026-12-02T16:32 | ROC + volume · 1h | buy | SOXL | 4.21 | — | entry signal |
| 2026-12-02T16:32 | VWAP momentum · 1h | buy | TNA | 8.61 | — | entry signal |
| 2026-12-02T16:32 | VWAP momentum · 1h | buy | IWM | 8.78 | — | entry signal |
| 2026-12-02T16:32 | VWAP momentum · 1h | sell | SQQQ | 4.26 | -0.04 | rebalance down |
| 2026-12-02T16:32 | VWAP momentum · 1h | sell | PLTR | 13.13 | 0.09 | exit signal |
| 2026-12-02T16:32 | MACD zero-line · 1h | sell | GOOGL | 5.97 | 0.03 | exit signal |
| 2026-12-02T16:32 | MACD cross · 1h | buy | SQQQ | 3.99 | — | entry signal |
| 2026-12-02T16:32 | MACD cross · 1h | sell | NVDA | 3.28 | -0.02 | exit signal |
| 2026-12-02T16:32 | MACD cross · 1h | sell | GOOGL | 3.30 | 0.01 | exit signal |
| 2026-12-02T16:20 | Volume breakout · 1h | sell | TSLA | 19.74 | 0.40 | target is flat |
| 2026-12-02T16:20 | VWAP momentum · 1h | buy | TSLA | 5.43 | — | entry |
| 2026-12-02T16:20 | VWAP momentum · 1h | sell | LABU | 2.77 | 0.02 | rebalance down |
| 2026-12-02T16:20 | VWAP momentum · 1h | sell | AAPL | 2.65 | -0.00 | rebalance down |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 16:40:05.000146+00:00 -> 2026-12-02 16:50:05.000146+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
