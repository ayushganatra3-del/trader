# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T17:10:05.000133+00:00 · 81818 ticks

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

Today: 23151 decisions in 2685 calls, $0.2967 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T17:10 | 3 / 14 / 13 | LABU 15%, TECL 14% |  |
| Breezy | 2026-12-02T17:10 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-02T17:10 | 3 / 24 / 3 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.07 | +1.46% | 10 |
| Stochastic reversion | LABU | 2.98 | +12.75% | 7 |
| OBV trend | QQQ | 2.91 | +2.15% | 8 |
| CCI reversion | TNA | 2.86 | +6.36% | 10 |
| Triple EMA stack | LABU | 2.79 | +10.65% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 22.99 | 3.43 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.57 | 15.57 | 0 | — | 14.90 | 4.86 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 2.07 | 0.52 | -9.11 | 30 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.46 | 4.46 | 0 | — | 6.83 | 1.70 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 103.86 | 3.86 | 70 | 45.7 | 11.20 | 1.73 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 99.54 | -0.46 | 0 | — | 1.17 | 0.38 | -12.24 | 1 |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 2.60 | 0.91 | -5.61 | 226 |
| 10 | Agent (rotation) | meta | 98.31 | -1.69 | 266 | 33.8 | 6.02 | 1.98 | -4.98 | 186 |
| 11 | Hold SPY | benchmark | 97.72 | -2.28 | 0 | — | -3.22 | -0.74 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.16 | -2.84 | 26 | 19.2 | -1.42 | -0.97 | -6.05 | 24 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.44 | -3.12 | -7.38 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 184 | 33.2 | -1.58 | -1.67 | -4.17 | 50 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.87 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.02 | -6.98 | 0 | — | -9.66 | -2.00 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.16 | -9.84 | 526 | 36.3 | -3.09 | -0.83 | -11.85 | 538 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.46 | -11.18 | 22 |
| 19 | Trend pullback · 1h | trend | 89.12 | -10.88 | 125 | 23.2 | -3.99 | -3.28 | -5.44 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.25 | -3.18 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum ⏸ | meta | 85.58 | -14.42 | 29 | 41.4 | -43.29 | -1.70 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.56 | -16.44 | 22 | 18.2 | -15.84 | -3.75 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.82 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.33 | -17.67 | 195 | 40.5 | -16.05 | -3.14 | -20.11 | 147 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.45 | -5.80 | -16.55 | 61 |
| 26 | Opening range 15m | breakout | 80.16 | -19.84 | 682 | 32.7 | -15.12 | -4.00 | -21.32 | 694 |
| 27 | Parabolic SAR · 1h | trend | 78.52 | -21.48 | 234 | 29.1 | -25.51 | -5.97 | -28.41 | 183 |
| 28 | Volume breakout · 1h | breakout | 78.24 | -21.76 | 208 | 33.7 | -19.00 | -8.52 | -20.42 | 59 |
| 29 | Agent (aggressive) | meta | 77.85 | -22.15 | 125 | 35.2 | -10.80 | -2.84 | -13.76 | 88 |
| 30 | Agent | meta | 75.84 | -24.16 | 271 | 36.5 | -24.67 | -5.42 | -26.47 | 202 |
| 31 | Keltner breakout · 1h | breakout | 75.51 | -24.49 | 152 | 23.0 | -22.40 | -5.58 | -24.60 | 145 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 75.39 | -24.61 | 3 | 0.0 | -16.24 | -1.72 | -33.66 | 1 |
| 33 | Donchian 55/20 · 1h | breakout | 74.80 | -25.20 | 100 | 12.0 | -25.27 | -6.47 | -27.06 | 75 |
| 34 | Connors RSI(2) · 1h | reversion | 74.58 | -25.42 | 262 | 38.9 | -15.71 | -7.08 | -16.05 | 65 |
| 35 | Max aggression: 1-day momentum | meta | 74.55 | -25.45 | 37 | 29.7 | -50.18 | -2.89 | -63.62 | 36 |
| 36 | ADX DI cross · 1h | trend | 74.21 | -25.79 | 280 | 20.0 | -34.29 | -6.06 | -38.39 | 289 |
| 37 | Ichimoku · 1h | trend | 73.39 | -26.61 | 127 | 15.0 | -25.60 | -6.28 | -27.28 | 97 |
| 38 | Daily: Momentum burst | daily | 72.94 | -27.06 | 32 | 18.8 | -30.52 | -4.11 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.64 | -29.36 | 228 | 18.4 | -33.49 | -6.09 | -38.96 | 217 |
| 40 | Hold BTC | benchmark | 69.21 | -30.79 | 3 | 0.0 | -30.14 | -5.40 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.75 | -31.25 | 227 | 23.3 | -30.27 | -7.95 | -31.92 | 193 |
| 42 | MACD zero-line · 1h | trend | 66.82 | -33.18 | 210 | 18.1 | -29.94 | -7.43 | -33.27 | 192 |
| 43 | Stochastic reversion · 1h | reversion | 66.44 | -33.56 | 437 | 40.3 | -34.61 | -3.66 | -42.70 | 417 |
| 44 | OBV trend · 1h | momentum | 66.40 | -33.60 | 352 | 19.0 | -37.01 | -9.25 | -38.27 | 213 |
| 45 | RSI momentum · 1h | momentum | 66.16 | -33.84 | 212 | 15.6 | -37.36 | -7.77 | -39.64 | 190 |
| 46 | Donchian 20/10 · 1h | breakout | 64.64 | -35.36 | 195 | 16.4 | -34.47 | -7.21 | -39.38 | 187 |
| 47 | Triple EMA stack · 1h | trend | 64.10 | -35.91 | 187 | 14.4 | -37.00 | -9.10 | -38.56 | 154 |
| 48 | EMA 20/50 cross · 1h | trend | 64.08 | -35.92 | 143 | 9.1 | -35.36 | -9.79 | -36.60 | 119 |
| 49 | ROC + volume · 1h | momentum | 63.35 | -36.65 | 495 | 26.9 | -33.83 | -6.19 | -36.70 | 313 |
| 50 | Heikin-Ashi · 1h | trend | 61.91 | -38.09 | 612 | 24.0 | -42.57 | -7.87 | -44.98 | 612 |
| 51 | MFI reversion · 1h | reversion | 61.69 | -38.31 | 575 | 32.7 | -35.25 | -5.10 | -39.17 | 190 |
| 52 | EMA 9/21 cross · 1h | trend | 61.21 | -38.79 | 327 | 12.5 | -40.05 | -8.31 | -44.94 | 297 |
| 53 | MACD cross · 1h | trend | 59.91 | -40.09 | 521 | 21.5 | -49.34 | -8.78 | -54.05 | 495 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -30.05 | -4.21 | -33.52 | 272 |
| 55 | CCI reversion · 1h | reversion | 55.18 | -44.82 | 494 | 39.9 | -46.66 | -7.23 | -52.61 | 492 |
| 56 | VWAP momentum · 1h | momentum | 52.70 | -47.30 | 1189 | 22.8 | -56.47 | -11.35 | -57.32 | 1153 |
| 57 | Bollinger reversion · 1h | reversion | 52.36 | -47.64 | 423 | 36.9 | -38.70 | -4.63 | -44.16 | 433 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.28 | -9.42 | -58.27 | 694 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.26 | -8.90 | -57.93 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -40.09 | -98.91 | 5330 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.55 | -29.83 | -81.99 | 1353 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.25 | -41.17 | -93.37 | 2352 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.50 | -28.96 | -89.62 | 1839 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.21 | -30.80 | -89.32 | 2176 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.74 | -24.68 | -86.83 | 1862 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.92 | -45.23 | -97.92 | 3311 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.15 | -43.18 | -96.22 | 3296 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.72 | -33.66 | -92.74 | 2132 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.51 | -30.01 | -79.77 | 1514 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -58.34 | -99.69 | 6135 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.07 | -33.03 | -92.15 | 2431 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.70 | -34.24 | -93.75 | 3088 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.80 | -99.78 | 5935 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.61 | -41.14 | -92.61 | 2159 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.65 | -18.22 | -48.66 | 652 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.77 | -21.65 | -76.77 | 1588 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.04 | -47.68 | -97.05 | 3180 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.07 | -59.12 | -99.08 | 5025 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.05 | -22.01 | -68.05 | 1182 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.03 | -40.41 | -94.03 | 2614 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.99 | -5.51 | -51.97 | 276 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.90 | -28.48 | -81.91 | 1614 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -69.70 | -99.72 | 6337 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.59 | -31.66 | -91.65 | 2460 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.30 | -20.44 | -83.49 | 1956 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.64 | -33.33 | -91.70 | 2129 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -48.79 | -98.11 | 3964 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.46 | -43.07 | -89.46 | 2154 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.23 | -27.35 | -66.23 | 765 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.43 | -22.72 | -70.02 | 1135 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.64 | -19.67 | -84.71 | 1788 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.02 | -51.12 | -98.04 | 4316 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -95.74 | -99.93 | 8132 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.36 | -6.15 | -52.77 | 300 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T17:10 | ROC + volume · 1h | buy | COIN | 3.96 | — | entry |
| 2026-12-02T17:10 | Opening range 15m | buy | UPRO | 5.58 | — | entry |
| 2026-12-02T17:10 | Opening range 15m | buy | SPY | 10.02 | — | entry |
| 2026-12-02T17:10 | Opening range 15m | sell | ETHU | 4.20 | -0.06 | stop-loss |
| 2026-12-02T17:10 | Opening range 15m | sell | BITX | 11.40 | -0.08 | exit signal |
| 2026-12-02T17:00 | VWAP momentum · 1h | buy | SOL-USD | 6.08 | — | entry signal |
| 2026-12-02T17:00 | VWAP momentum · 1h | sell | LABU | 3.10 | 0.06 | rebalance down |
| 2026-12-02T17:00 | VWAP momentum · 1h | sell | AAPL | 2.98 | -0.00 | rebalance down |
| 2026-12-02T17:00 | Triple EMA stack · 1h | sell | DOGE-USD | 5.77 | -0.07 | exit signal |
| 2026-12-02T17:00 | EMA 9/21 cross · 1h | buy | COIN | 2.90 | — | entry |
| 2026-12-02T17:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 2.90 | -0.03 | exit signal |
| 2026-12-02T16:50 | Opening range 15m | buy | ETHU | 4.25 | — | entry signal |
| 2026-12-02T16:50 | Opening range 15m | sell | LABU | 4.25 | 0.04 | rebalance down |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 17:10:05.000133+00:00 -> 2026-12-02 17:20:05.000133+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
