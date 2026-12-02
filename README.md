# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T14:40:05.000135+00:00 · 81698 ticks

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
| Copy: Insider buying | 2026-12-02 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-01)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 27.26 · VIX 19.26 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, LABU 5.2, AAPL 3.9, META 3.9, SQQQ 3.8, PLTR 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 12375 decisions in 2325 calls, $0.1709 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T14:40 | 0 / 8 / 22 | cash |  |
| Breezy | 2026-12-02T14:40 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-02T14:40 | 3 / 22 / 5 | COIN 56% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.07 | +1.46% | 10 |
| Stochastic reversion | LABU | 2.98 | +12.75% | 7 |
| CCI reversion | TNA | 2.86 | +6.36% | 10 |
| Triple EMA stack | LABU | 2.79 | +10.65% | 8 |
| Stochastic reversion | TNA | 2.74 | +9.57% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.64 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.84 | 15.84 | 0 | — | 15.22 | 5.05 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.45 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.54 | 4.54 | 0 | — | 6.01 | 1.67 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.20 | 2.20 | 70 | 45.7 | 9.39 | 1.49 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.69 | -0.31 | 251 | 32.3 | 3.58 | 1.22 | -5.59 | 226 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.95 | -1.05 | 0 | — | -0.71 | -0.01 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 97.77 | -2.23 | 265 | 34.0 | 4.29 | 1.42 | -4.98 | 185 |
| 11 | Hold SPY | benchmark | 97.53 | -2.47 | 0 | — | -3.01 | -0.67 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 96.83 | -3.17 | 26 | 19.2 | -1.84 | -1.27 | -6.05 | 24 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.67 | -2.98 | -7.38 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 181 | 33.1 | -1.72 | -1.83 | -4.17 | 47 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.86 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.23 | -6.77 | 0 | — | -8.26 | -1.66 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.51 | -9.49 | 525 | 36.4 | -2.70 | -0.71 | -11.85 | 536 |
| 18 | Trend pullback · 1h | trend | 89.24 | -10.76 | 124 | 23.4 | -3.89 | -3.18 | -5.29 | 19 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.39 | -11.18 | 22 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.89 | -3.03 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum ⏸ | meta | 85.58 | -14.42 | 29 | 41.4 | -43.14 | -1.68 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.25 | -16.75 | 22 | 18.2 | -16.42 | -3.75 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -11.25 | -0.61 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.33 | -17.67 | 195 | 40.5 | -16.88 | -3.30 | -20.11 | 148 |
| 25 | Opening range 15m | breakout | 81.70 | -18.30 | 668 | 33.4 | -13.26 | -3.50 | -21.32 | 669 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.77 | -5.89 | -16.86 | 62 |
| 27 | Parabolic SAR · 1h | trend | 78.28 | -21.72 | 231 | 28.6 | -25.81 | -5.99 | -28.41 | 183 |
| 28 | Volume breakout · 1h | breakout | 77.79 | -22.21 | 206 | 33.5 | -19.59 | -8.69 | -20.42 | 59 |
| 29 | Agent (aggressive) | meta | 77.76 | -22.24 | 124 | 34.7 | -10.92 | -2.85 | -13.76 | 87 |
| 30 | Agent | meta | 75.66 | -24.34 | 269 | 36.1 | -24.90 | -5.44 | -26.47 | 201 |
| 31 | Keltner breakout · 1h | breakout | 75.02 | -24.98 | 149 | 23.5 | -24.07 | -6.01 | -25.45 | 152 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 74.97 | -25.04 | 3 | 0.0 | -17.58 | -1.90 | -33.66 | 1 |
| 33 | Max aggression: 1-day momentum | meta | 74.51 | -25.49 | 37 | 29.7 | -50.24 | -2.87 | -63.62 | 36 |
| 34 | Connors RSI(2) · 1h | reversion | 74.42 | -25.58 | 262 | 38.9 | -15.88 | -7.11 | -16.05 | 64 |
| 35 | Donchian 55/20 · 1h | breakout | 74.17 | -25.83 | 100 | 12.0 | -27.08 | -7.03 | -28.12 | 78 |
| 36 | ADX DI cross · 1h | trend | 73.97 | -26.03 | 277 | 19.9 | -34.41 | -6.01 | -38.12 | 288 |
| 37 | Daily: Momentum burst | daily | 73.06 | -26.94 | 32 | 18.8 | -30.44 | -4.06 | -35.32 | 27 |
| 38 | Ichimoku · 1h | trend | 72.96 | -27.04 | 126 | 15.1 | -26.09 | -6.35 | -27.28 | 97 |
| 39 | Supertrend · 1h | trend | 70.32 | -29.68 | 227 | 18.5 | -33.98 | -6.14 | -39.14 | 216 |
| 40 | Hold BTC | benchmark | 69.12 | -30.88 | 3 | 0.0 | -29.47 | -5.23 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.46 | -31.54 | 226 | 23.0 | -31.38 | -8.25 | -32.54 | 201 |
| 42 | MACD zero-line · 1h | trend | 66.74 | -33.26 | 207 | 16.9 | -30.32 | -7.46 | -33.36 | 192 |
| 43 | Stochastic reversion · 1h | reversion | 66.45 | -33.55 | 437 | 40.3 | -34.36 | -3.60 | -42.38 | 418 |
| 44 | OBV trend · 1h | momentum | 66.26 | -33.74 | 348 | 19.0 | -36.91 | -9.10 | -38.01 | 212 |
| 45 | RSI momentum · 1h | momentum | 65.59 | -34.41 | 212 | 15.6 | -38.10 | -7.89 | -39.91 | 190 |
| 46 | Donchian 20/10 · 1h | breakout | 64.30 | -35.70 | 193 | 16.6 | -35.39 | -7.39 | -39.79 | 196 |
| 47 | EMA 20/50 cross · 1h | trend | 63.95 | -36.05 | 142 | 9.2 | -34.71 | -9.57 | -35.57 | 123 |
| 48 | Triple EMA stack · 1h | trend | 63.80 | -36.20 | 186 | 14.5 | -36.46 | -8.92 | -37.68 | 145 |
| 49 | ROC + volume · 1h | momentum | 63.11 | -36.89 | 487 | 26.3 | -35.65 | -6.50 | -38.28 | 331 |
| 50 | Heikin-Ashi · 1h | trend | 62.32 | -37.68 | 604 | 23.5 | -41.90 | -7.66 | -45.36 | 618 |
| 51 | MFI reversion · 1h | reversion | 61.72 | -38.28 | 575 | 32.7 | -35.28 | -5.07 | -39.22 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 60.83 | -39.17 | 326 | 12.6 | -40.46 | -8.33 | -44.96 | 297 |
| 53 | MACD cross · 1h | trend | 59.86 | -40.14 | 516 | 21.1 | -49.52 | -8.74 | -54.06 | 495 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -26.13 | -3.85 | -29.33 | 271 |
| 55 | CCI reversion · 1h | reversion | 55.32 | -44.68 | 493 | 40.0 | -46.55 | -7.14 | -52.61 | 492 |
| 56 | VWAP momentum · 1h | momentum | 53.06 | -46.94 | 1174 | 22.8 | -55.95 | -11.14 | -57.11 | 1161 |
| 57 | Bollinger reversion · 1h | reversion | 52.22 | -47.78 | 423 | 36.9 | -40.04 | -4.81 | -45.20 | 434 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.85 | -9.07 | -58.34 | 688 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.94 | -8.72 | -57.78 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -39.70 | -98.88 | 5287 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.54 | -29.18 | -81.91 | 1347 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.25 | -40.16 | -93.25 | 2349 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.23 | -28.23 | -89.36 | 1822 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.23 | -30.24 | -89.27 | 2175 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.66 | -24.05 | -86.85 | 1862 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.86 | -43.09 | -97.88 | 3299 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.14 | -42.06 | -96.14 | 3312 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.52 | -32.25 | -92.52 | 2104 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.60 | -28.94 | -80.01 | 1523 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -55.59 | -99.69 | 6135 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.83 | -31.92 | -91.95 | 2437 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.84 | -33.68 | -93.84 | 3084 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.55 | -99.78 | 5923 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.46 | -39.54 | -92.47 | 2151 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.21 | -17.90 | -48.82 | 650 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.33 | -21.17 | -76.61 | 1605 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.00 | -45.08 | -97.01 | 3162 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.07 | -56.84 | -99.07 | 5001 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.83 | -21.62 | -68.07 | 1196 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.93 | -39.07 | -93.97 | 2625 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.43 | -5.37 | -51.40 | 277 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.00 | -28.02 | -82.10 | 1632 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -65.07 | -99.72 | 6325 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.49 | -30.56 | -91.49 | 2432 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.19 | -19.97 | -83.32 | 1952 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.65 | -32.70 | -91.65 | 2111 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.06 | -45.44 | -98.07 | 3939 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.22 | -41.78 | -89.27 | 2154 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.59 | -27.37 | -66.61 | 772 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.70 | -22.77 | -70.12 | 1146 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.54 | -19.22 | -84.63 | 1789 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.01 | -49.30 | -98.02 | 4302 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -83.98 | -99.92 | 8114 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.39 | -5.92 | -52.00 | 291 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T14:40 | Max aggression: 5-day momentum | sell | SOXL | 85.58 | 5.99 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-02T14:40 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 94.85 | -0.92 | target is flat |
| 2026-12-02T14:40 | VWAP reversion · 1h | sell | NVDA | 20.48 | -0.13 | stop-loss |
| 2026-12-02T14:40 | Volume breakout · 1h | sell | PLTR | 19.42 | 0.10 | target is flat |
| 2026-12-02T14:40 | Bollinger breakout · 1h | sell | NVDA | 5.53 | -0.22 | stop-loss |
| 2026-12-02T14:40 | OBV trend · 1h | buy | SOXL | 1.31 | — | entry |
| 2026-12-02T14:40 | OBV trend · 1h | sell | NVDA | 1.31 | -0.01 | stop-loss |
| 2026-12-02T14:40 | ROC + volume · 1h | sell | NVDA | 2.77 | -0.11 | stop-loss |
| 2026-12-02T14:40 | VWAP momentum · 1h | buy | DOGE-USD | 3.12 | — | entry |
| 2026-12-02T14:40 | VWAP momentum · 1h | sell | LABU | 3.15 | 0.01 | target is flat |
| 2026-12-02T14:40 | EMA 20/50 cross · 1h | sell | NVDA | 3.99 | -0.03 | stop-loss |
| 2026-12-02T14:40 | Gap and go | buy | SQQQ | 24.92 | — | entry signal |
| 2026-12-02T14:35 | Max aggression: 1-day momentum | buy | AMD | 74.62 | — | entry |
| 2026-12-02T14:35 | Max aggression: 1-day momentum | sell | MSTR | 74.62 | -1.10 | target is flat |
| 2026-12-02T14:35 | Agent (rotation) | buy | UPRO | 8.15 | — | entry |
| 2026-12-02T14:35 | Agent (rotation) | buy | SPY | 8.15 | — | entry |
| 2026-12-02T14:35 | Agent (rotation) | buy | IWM | 8.15 | — | following CCI reversion |
| 2026-12-02T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | TQQQ | 95.77 | — | entry |
| 2026-12-02T14:35 | Daily: Bullish score | sell | AAPL | 20.51 | -0.41 | target is flat |
| 2026-12-02T14:35 | Daily: Momentum burst | buy | AMD | 18.30 | — | entry |
| 2026-12-02T14:35 | Daily: Momentum burst | sell | LABU | 20.62 | 3.12 | target is flat |
| 2026-12-02T14:35 | CCI reversion · 1h | buy | XRP-USD | 6.25 | — | rebalance up |
| 2026-12-02T14:35 | CCI reversion · 1h | sell | SQQQ | 4.42 | -0.11 | rebalance down |
| 2026-12-02T14:35 | CCI reversion · 1h | sell | AAPL | 4.67 | 0.00 | rebalance down |
| 2026-12-02T14:35 | Stochastic reversion · 1h | buy | XRP-USD | 7.92 | — | entry |
| 2026-12-02T14:35 | Stochastic reversion · 1h | buy | SOL-USD | 9.52 | — | entry |
| 2026-12-02T14:35 | Stochastic reversion · 1h | buy | BTC-USD | 4.02 | — | rebalance up |
| 2026-12-02T14:35 | Stochastic reversion · 1h | sell | SQQQ | 7.07 | -0.29 | rebalance down |
| 2026-12-02T14:35 | Stochastic reversion · 1h | sell | MSFT | 7.10 | -0.08 | rebalance down |
| 2026-12-02T14:35 | Stochastic reversion · 1h | sell | AAPL | 7.29 | 0.00 | rebalance down |
| 2026-12-02T14:35 | VWAP reversion · 1h | buy | NVDA | 20.62 | — | entry |
| 2026-12-02T14:35 | Volume breakout · 1h | buy | TSLA | 9.79 | — | rebalance up |
| 2026-12-02T14:35 | Volume breakout · 1h | buy | PLTR | 9.50 | — | rebalance up |
| 2026-12-02T14:35 | Volume breakout · 1h | buy | GOOGL | 19.53 | — | entry |
| 2026-12-02T14:35 | Volume breakout · 1h | sell | SOXL | 9.52 | -0.40 | target is flat |
| 2026-12-02T14:35 | Volume breakout · 1h | sell | QQQ | 9.85 | -0.02 | target is flat |
| 2026-12-02T14:35 | Volume breakout · 1h | sell | MSTR | 11.09 | -0.24 | target is flat |
| 2026-12-02T14:35 | Volume breakout · 1h | sell | IWM | 8.74 | -0.04 | target is flat |
| 2026-12-02T14:35 | Volume breakout · 1h | sell | COIN | 9.54 | -0.33 | target is flat |
| 2026-12-02T14:35 | Keltner breakout · 1h | buy | SOXL | 2.30 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 14:40:05.000135+00:00 -> 2026-12-02 14:50:05.000135+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
