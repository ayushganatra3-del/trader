# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T20:06:05.000135+00:00 · 81967 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.24 (-23.76%)

Closed trades 274, win rate 36.5%, fees £7.33, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.51 | +0.36 |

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

Today: 36555 decisions in 3132 calls, $0.4530 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T20:06 | 5 / 13 / 12 | cash |  |
| Breezy | 2026-12-02T20:06 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-02T20:06 | 7 / 21 / 2 | cash |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.67 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.42 | 16.42 | 0 | — | 14.86 | 4.99 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.79 | 0.82 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.92 | 4.92 | 0 | — | 5.84 | 1.64 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 103.36 | 3.36 | 70 | 45.7 | 10.66 | 1.67 | -16.77 | 63 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.10 | 0.10 | 0 | — | 1.63 | 0.48 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 4.08 | 1.40 | -4.78 | 207 |
| 10 | Agent (rotation) | meta | 98.36 | -1.64 | 266 | 33.8 | 6.73 | 2.21 | -4.98 | 183 |
| 11 | Hold SPY | benchmark | 98.01 | -1.99 | 0 | — | -4.14 | -0.98 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.42 | -2.58 | 26 | 19.2 | -1.21 | -0.82 | -6.05 | 24 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.30 | -4.70 | 184 | 33.2 | -1.45 | -1.52 | -4.17 | 50 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.00 | -4.10 | -7.38 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.87 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.56 | -6.44 | 0 | — | -8.61 | -1.76 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.24 | -9.76 | 527 | 36.2 | -2.56 | -0.68 | -11.39 | 532 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.79 | -10.91 | 21 |
| 19 | Trend pullback · 1h | trend | 89.02 | -10.98 | 125 | 23.2 | -3.87 | -3.17 | -5.46 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.37 | -4.12 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum ⏸ | meta | 85.58 | -14.42 | 29 | 41.4 | -41.62 | -1.59 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.82 | -16.18 | 22 | 18.2 | -19.01 | -4.18 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.33 | -1.11 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.33 | -17.67 | 195 | 40.5 | -16.05 | -3.14 | -20.11 | 147 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.10 | -6.04 | -17.01 | 64 |
| 26 | Opening range 15m | breakout | 80.60 | -19.40 | 685 | 32.6 | -14.96 | -3.96 | -21.01 | 692 |
| 27 | Parabolic SAR · 1h | trend | 78.95 | -21.05 | 235 | 29.4 | -24.91 | -5.80 | -28.40 | 182 |
| 28 | Volume breakout · 1h | breakout | 78.52 | -21.48 | 208 | 33.7 | -18.65 | -8.32 | -20.33 | 59 |
| 29 | Agent (aggressive) | meta | 78.22 | -21.78 | 126 | 35.7 | -10.43 | -2.72 | -13.75 | 90 |
| 30 | Agent | meta | 76.24 | -23.76 | 274 | 36.5 | -24.22 | -5.28 | -26.41 | 205 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 76.17 | -23.83 | 3 | 0.0 | -17.62 | -1.91 | -33.66 | 1 |
| 32 | Keltner breakout · 1h | breakout | 75.85 | -24.15 | 154 | 22.7 | -21.26 | -5.25 | -23.80 | 139 |
| 33 | Max aggression: 1-day momentum | meta | 75.64 | -24.36 | 37 | 29.7 | -49.50 | -2.82 | -63.62 | 36 |
| 34 | Donchian 55/20 · 1h | breakout | 75.14 | -24.86 | 100 | 12.0 | -24.99 | -6.36 | -27.06 | 75 |
| 35 | Connors RSI(2) · 1h | reversion | 74.62 | -25.38 | 263 | 39.2 | -14.95 | -6.66 | -15.31 | 65 |
| 36 | ADX DI cross · 1h | trend | 74.59 | -25.41 | 281 | 19.9 | -33.67 | -5.91 | -38.09 | 281 |
| 37 | Ichimoku · 1h | trend | 73.76 | -26.24 | 127 | 15.0 | -25.29 | -6.19 | -27.28 | 97 |
| 38 | Daily: Momentum burst | daily | 73.22 | -26.78 | 32 | 18.8 | -30.29 | -4.06 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 71.00 | -29.00 | 229 | 18.3 | -34.66 | -6.22 | -40.31 | 213 |
| 40 | Hold BTC | benchmark | 69.55 | -30.45 | 3 | 0.0 | -29.68 | -5.34 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.98 | -31.02 | 228 | 23.2 | -29.35 | -7.64 | -31.28 | 193 |
| 42 | MACD zero-line · 1h | trend | 67.42 | -32.58 | 218 | 20.6 | -31.37 | -7.76 | -35.12 | 193 |
| 43 | OBV trend · 1h | momentum | 66.88 | -33.12 | 352 | 19.0 | -37.12 | -9.35 | -38.84 | 211 |
| 44 | Stochastic reversion · 1h | reversion | 66.71 | -33.29 | 437 | 40.3 | -33.80 | -3.54 | -42.29 | 416 |
| 45 | RSI momentum · 1h | momentum | 66.56 | -33.44 | 212 | 15.6 | -39.23 | -8.28 | -41.75 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 65.11 | -34.89 | 195 | 16.4 | -34.00 | -7.09 | -39.38 | 187 |
| 47 | Triple EMA stack · 1h | trend | 64.44 | -35.56 | 187 | 14.4 | -36.63 | -8.74 | -38.37 | 157 |
| 48 | EMA 20/50 cross · 1h | trend | 64.42 | -35.58 | 143 | 9.1 | -34.93 | -9.79 | -36.49 | 119 |
| 49 | ROC + volume · 1h | momentum | 63.76 | -36.24 | 497 | 26.8 | -31.56 | -5.66 | -35.57 | 309 |
| 50 | Heikin-Ashi · 1h | trend | 62.15 | -37.85 | 614 | 24.1 | -42.81 | -7.94 | -45.37 | 609 |
| 51 | MFI reversion · 1h | reversion | 61.94 | -38.06 | 578 | 32.7 | -35.24 | -5.10 | -39.37 | 190 |
| 52 | EMA 9/21 cross · 1h | trend | 61.69 | -38.31 | 328 | 12.5 | -36.46 | -7.49 | -41.99 | 299 |
| 53 | MACD cross · 1h | trend | 60.41 | -39.59 | 530 | 22.6 | -48.21 | -8.79 | -52.57 | 491 |
| 54 | Agent (ML meta-label) | meta | 56.04 | -43.96 | 2109 | 25.8 | -15.74 | -1.69 | -22.81 | 259 |
| 55 | CCI reversion · 1h | reversion | 55.28 | -44.72 | 494 | 39.9 | -47.21 | -7.30 | -53.10 | 494 |
| 56 | VWAP momentum · 1h | momentum | 52.79 | -47.21 | 1193 | 22.7 | -57.07 | -11.51 | -57.97 | 1159 |
| 57 | Bollinger reversion · 1h | reversion | 52.68 | -47.32 | 424 | 36.8 | -37.12 | -4.37 | -43.02 | 432 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.21 | -9.13 | -56.28 | 710 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.75 | -8.97 | -58.50 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -40.26 | -98.89 | 5289 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.53 | -29.68 | -81.98 | 1370 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.15 | -40.77 | -93.30 | 2344 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.41 | -28.71 | -89.69 | 1851 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.08 | -30.71 | -89.25 | 2188 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.12 | -24.10 | -86.26 | 1840 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -45.05 | -97.91 | 3329 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.02 | -43.00 | -96.10 | 3252 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.65 | -33.50 | -92.69 | 2138 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.49 | -30.06 | -79.69 | 1525 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -58.48 | -99.69 | 6167 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.99 | -32.87 | -92.15 | 2439 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.67 | -34.13 | -93.68 | 3065 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -61.99 | -99.78 | 5933 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.59 | -41.05 | -92.59 | 2171 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.95 | -18.22 | -48.98 | 658 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.68 | -21.66 | -76.71 | 1573 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.99 | -47.34 | -97.02 | 3169 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.06 | -59.47 | -99.07 | 5029 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.09 | -22.01 | -68.09 | 1194 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.99 | -40.44 | -94.00 | 2635 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.44 | -5.21 | -50.76 | 274 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.61 | -28.79 | -81.65 | 1610 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -69.87 | -99.72 | 6347 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.47 | -31.28 | -91.62 | 2456 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.20 | -20.22 | -83.50 | 1972 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.53 | -32.95 | -91.68 | 2134 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.08 | -48.73 | -98.10 | 3968 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.41 | -43.05 | -89.50 | 2149 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.89 | -27.30 | -65.89 | 764 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.29 | -22.63 | -70.02 | 1139 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.53 | -19.49 | -84.68 | 1793 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.99 | -51.23 | -98.00 | 4320 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.24 | -99.92 | 8138 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.98 | -5.92 | -51.63 | 308 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T20:00 | Agent | sell | TNA | 15.23 | 0.07 | selected signal exited |
| 2026-12-02T20:00 | CCI reversion · 1h | buy | XRP-USD | 1.50 | — | entry signal |
| 2026-12-02T20:00 | CCI reversion · 1h | buy | DOGE-USD | 6.92 | — | entry signal |
| 2026-12-02T20:00 | CCI reversion · 1h | sell | ETH-USD | 4.24 | -0.00 | rebalance down |
| 2026-12-02T20:00 | CCI reversion · 1h | sell | BTC-USD | 4.19 | -0.03 | rebalance down |
| 2026-12-02T20:00 | Bollinger reversion · 1h | sell | SOL-USD | 13.16 | -0.07 | exit signal |
| 2026-12-02T20:00 | Trend pullback · 1h | buy | SOL-USD | 22.28 | — | entry signal |
| 2026-12-02T20:00 | MACD cross · 1h | buy | ETH-USD | 7.49 | — | entry signal |
| 2026-12-02T19:50 | MFI reversion · 1h | buy | SQQQ | 5.33 | — | rebalance up |
| 2026-12-02T19:50 | MFI reversion · 1h | buy | ETH-USD | 5.17 | — | rebalance up |
| 2026-12-02T19:50 | MFI reversion · 1h | sell | MSFT | 12.39 | -0.03 | target is flat |
| 2026-12-02T19:45 | MFI reversion · 1h | buy | MSFT | 8.45 | — | rebalance up |
| 2026-12-02T19:45 | MFI reversion · 1h | sell | ETHU | 12.55 | 0.23 | target is flat |
| 2026-12-02T19:40 | MFI reversion · 1h | buy | MSFT | 3.98 | — | entry |
| 2026-12-02T19:40 | ROC + volume · 1h | sell | TECL | 3.73 | -0.01 | target is flat |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | TSLA | 2.91 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | TQQQ | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | TECL | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | SOXL | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | QQQ | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | NVDA | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | MSTR | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | MSFT | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | ETHU | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | BITX | 2.93 | — | entry signal |
| 2026-12-02T19:31 | VWAP momentum · 1h | buy | AAPL | 2.93 | — | entry |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | UPRO | 4.01 | -0.02 | rebalance down |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | TNA | 5.73 | 0.03 | rebalance down |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | SPY | 3.66 | -0.00 | rebalance down |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | PLTR | 3.62 | -0.02 | rebalance down |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | LABU | 4.68 | 0.13 | rebalance down |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | IWM | 5.87 | 0.01 | rebalance down |
| 2026-12-02T19:31 | VWAP momentum · 1h | sell | AMD | 4.60 | 0.01 | rebalance down |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | buy | TQQQ | 8.84 | — | entry signal |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | buy | TECL | 8.85 | — | entry signal |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | buy | QQQ | 8.85 | — | entry signal |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | buy | AMD | 8.85 | — | entry signal |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | sell | TNA | 6.60 | -0.00 | rebalance down |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | sell | PLTR | 15.48 | 0.01 | exit signal |
| 2026-12-02T19:31 | Heikin-Ashi · 1h | sell | LABU | 6.72 | 0.03 | rebalance down |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 20:06:05.000135+00:00 -> 2026-12-02 20:16:05.000135+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
