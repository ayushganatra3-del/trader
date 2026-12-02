# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T19:07:05.000130+00:00 · 81922 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.78 (-24.22%)

Closed trades 273, win rate 36.3%, fees £7.32, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.18 | +0.02 |
| TNA | 30.30 | -0.02 |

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

Today: 32508 decisions in 2997 calls, $0.4059 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T19:07 | 10 / 14 / 6 | MSTR 16% |  |
| Breezy | 2026-12-02T19:07 | 0 / 29 / 1 | cash |  |
| Boozy | 2026-12-02T19:07 | 6 / 22 / 2 | MSTR 82% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 23.33 | 3.48 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.81 | 15.81 | 0 | — | 14.56 | 4.91 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.79 | 0.82 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.75 | 4.75 | 0 | — | 6.54 | 1.76 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 103.23 | 3.23 | 70 | 45.7 | 10.57 | 1.65 | -16.77 | 63 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.06 | 0.06 | 0 | — | 1.63 | 0.48 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 2.62 | 0.92 | -5.59 | 226 |
| 10 | Agent (rotation) | meta | 98.20 | -1.80 | 266 | 33.8 | 6.85 | 2.25 | -4.98 | 185 |
| 11 | Hold SPY | benchmark | 97.87 | -2.13 | 0 | — | -4.07 | -0.97 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.27 | -2.73 | 26 | 19.2 | -1.33 | -0.91 | -6.05 | 24 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.96 | -3.12 | -7.38 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.87 | -20.08 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.78 | -5.22 | 184 | 33.2 | -1.79 | -1.90 | -4.17 | 50 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.36 | -6.64 | 0 | — | -9.09 | -1.87 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.12 | -9.88 | 527 | 36.2 | -3.13 | -0.85 | -11.85 | 539 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.46 | -11.18 | 22 |
| 19 | Trend pullback · 1h | trend | 89.12 | -10.88 | 125 | 23.2 | -3.99 | -3.28 | -5.44 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.68 | -3.18 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum ⏸ | meta | 85.58 | -14.42 | 29 | 41.4 | -42.46 | -1.64 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.70 | -16.30 | 22 | 18.2 | -16.36 | -3.71 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.51 | -0.82 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.33 | -17.67 | 195 | 40.5 | -16.05 | -3.14 | -20.11 | 147 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.58 | -5.84 | -16.50 | 62 |
| 26 | Opening range 15m | breakout | 80.08 | -19.92 | 685 | 32.6 | -15.32 | -4.03 | -21.32 | 700 |
| 27 | Parabolic SAR · 1h | trend | 78.68 | -21.32 | 234 | 29.1 | -25.35 | -5.93 | -28.41 | 183 |
| 28 | Volume breakout · 1h | breakout | 78.08 | -21.92 | 208 | 33.7 | -19.15 | -8.61 | -20.40 | 59 |
| 29 | Agent (aggressive) | meta | 77.91 | -22.09 | 125 | 35.2 | -10.82 | -2.84 | -13.75 | 90 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 75.79 | -24.21 | 3 | 0.0 | -15.79 | -1.66 | -33.66 | 1 |
| 31 | Agent | meta | 75.78 | -24.22 | 273 | 36.3 | -24.69 | -5.43 | -26.40 | 204 |
| 32 | Keltner breakout · 1h | breakout | 75.43 | -24.57 | 154 | 22.7 | -22.60 | -5.64 | -24.70 | 145 |
| 33 | Max aggression: 1-day momentum | meta | 75.32 | -24.68 | 37 | 29.7 | -49.70 | -2.84 | -63.62 | 36 |
| 34 | Donchian 55/20 · 1h | breakout | 74.74 | -25.27 | 100 | 12.0 | -25.39 | -6.51 | -27.06 | 75 |
| 35 | Connors RSI(2) · 1h | reversion | 74.62 | -25.38 | 263 | 39.2 | -15.23 | -6.83 | -15.59 | 65 |
| 36 | ADX DI cross · 1h | trend | 74.12 | -25.88 | 281 | 19.9 | -34.43 | -6.09 | -38.42 | 285 |
| 37 | Ichimoku · 1h | trend | 73.28 | -26.72 | 127 | 15.0 | -25.74 | -6.32 | -27.28 | 97 |
| 38 | Daily: Momentum burst | daily | 73.11 | -26.89 | 32 | 18.8 | -30.38 | -4.08 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.71 | -29.29 | 229 | 18.3 | -32.94 | -5.95 | -38.49 | 218 |
| 40 | Hold BTC | benchmark | 69.26 | -30.74 | 3 | 0.0 | -30.07 | -5.40 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.66 | -31.34 | 228 | 23.2 | -30.33 | -7.95 | -31.83 | 194 |
| 42 | MACD zero-line · 1h | trend | 67.20 | -32.80 | 217 | 20.3 | -29.77 | -7.40 | -33.44 | 192 |
| 43 | OBV trend · 1h | momentum | 66.58 | -33.42 | 352 | 19.0 | -36.74 | -9.18 | -38.19 | 213 |
| 44 | Stochastic reversion · 1h | reversion | 66.50 | -33.50 | 437 | 40.3 | -34.10 | -3.58 | -42.40 | 418 |
| 45 | RSI momentum · 1h | momentum | 66.23 | -33.77 | 212 | 15.6 | -37.69 | -7.88 | -40.06 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 64.79 | -35.21 | 195 | 16.4 | -34.33 | -7.17 | -39.38 | 187 |
| 47 | EMA 20/50 cross · 1h | trend | 64.18 | -35.82 | 143 | 9.1 | -35.17 | -9.65 | -36.51 | 120 |
| 48 | Triple EMA stack · 1h | trend | 64.15 | -35.85 | 187 | 14.4 | -37.49 | -9.21 | -39.00 | 156 |
| 49 | ROC + volume · 1h | momentum | 63.45 | -36.55 | 496 | 26.8 | -32.95 | -5.98 | -36.53 | 311 |
| 50 | MFI reversion · 1h | reversion | 61.73 | -38.27 | 576 | 32.6 | -35.18 | -5.09 | -39.11 | 190 |
| 51 | Heikin-Ashi · 1h | trend | 61.67 | -38.33 | 613 | 24.0 | -42.91 | -7.93 | -45.06 | 608 |
| 52 | EMA 9/21 cross · 1h | trend | 61.36 | -38.64 | 328 | 12.5 | -39.93 | -8.28 | -44.91 | 297 |
| 53 | MACD cross · 1h | trend | 60.09 | -39.91 | 529 | 22.5 | -49.55 | -9.01 | -53.59 | 489 |
| 54 | Agent (ML meta-label) | meta | 56.04 | -43.96 | 2109 | 25.8 | -32.21 | -4.63 | -35.75 | 262 |
| 55 | CCI reversion · 1h | reversion | 55.18 | -44.82 | 494 | 39.9 | -46.65 | -7.24 | -52.55 | 493 |
| 56 | VWAP momentum · 1h | momentum | 52.52 | -47.48 | 1193 | 22.7 | -56.39 | -11.32 | -57.13 | 1154 |
| 57 | Bollinger reversion · 1h | reversion | 52.47 | -47.53 | 423 | 36.9 | -38.51 | -4.61 | -44.08 | 433 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.44 | -9.44 | -58.34 | 695 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.68 | -9.00 | -58.31 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -40.08 | -98.88 | 5298 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.54 | -29.54 | -82.08 | 1358 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.20 | -40.93 | -93.32 | 2340 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.52 | -28.92 | -89.70 | 1848 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.14 | -30.72 | -89.27 | 2183 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.45 | -24.53 | -86.49 | 1855 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -45.27 | -97.92 | 3318 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.07 | -43.16 | -96.14 | 3269 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.62 | -33.34 | -92.63 | 2127 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.53 | -30.06 | -79.73 | 1516 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -58.51 | -99.68 | 6150 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.11 | -33.04 | -92.24 | 2436 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.69 | -34.29 | -93.71 | 3079 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.80 | -99.78 | 5943 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.59 | -41.17 | -92.59 | 2164 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.61 | -18.20 | -48.64 | 651 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.73 | -21.67 | -76.76 | 1576 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.03 | -47.68 | -97.04 | 3175 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.07 | -59.60 | -99.07 | 5032 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.96 | -21.99 | -67.99 | 1183 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.00 | -40.44 | -94.01 | 2621 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.47 | -5.22 | -50.74 | 274 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.71 | -28.71 | -81.72 | 1607 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -70.12 | -99.72 | 6348 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.48 | -31.32 | -91.62 | 2456 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.07 | -20.22 | -83.35 | 1953 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.52 | -32.98 | -91.65 | 2137 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -48.84 | -98.10 | 3966 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.42 | -43.12 | -89.44 | 2152 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.91 | -27.29 | -65.91 | 770 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.54 | -22.71 | -70.02 | 1136 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.51 | -19.52 | -84.66 | 1791 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.01 | -51.34 | -98.02 | 4327 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -94.83 | -99.92 | 8140 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.80 | -6.04 | -52.25 | 301 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T19:05 | Agent | buy | TNA | 30.32 | — | following CCI reversion, Stochastic reversion |
| 2026-12-02T19:00 | Agent (aggressive) | buy | LABU | 38.93 | — | following Stochastic reversion, Triple EMA stack |
| 2026-12-02T19:00 | Agent | buy | LABU | 15.15 | — | following Stochastic reversion, Triple EMA stack |
| 2026-12-02T19:00 | Supertrend · 1h | buy | TECL | 3.19 | — | entry |
| 2026-12-02T19:00 | Supertrend · 1h | sell | SOL-USD | 3.19 | -0.04 | exit signal |
| 2026-12-02T18:50 | MACD zero-line · 1h | buy | UPRO | 6.72 | — | entry |
| 2026-12-02T18:50 | MACD zero-line · 1h | sell | MSTR | 3.37 | -0.00 | rebalance down |
| 2026-12-02T18:50 | MACD zero-line · 1h | sell | BITX | 3.35 | -0.01 | rebalance down |
| 2026-12-02T18:40 | Agent | sell | QQQ | 15.11 | -0.05 | selected signal exited |
| 2026-12-02T18:40 | ROC + volume · 1h | sell | TECL | 3.72 | -0.02 | target is flat |
| 2026-12-02T18:40 | VWAP momentum · 1h | buy | AMD | 7.50 | — | entry |
| 2026-12-02T18:40 | VWAP momentum · 1h | sell | AAPL | 7.53 | -0.01 | target is flat |
| 2026-12-02T18:30 | Keltner breakout · 1h | buy | UPRO | 6.31 | — | rebalance up |
| 2026-12-02T18:30 | Keltner breakout · 1h | sell | MSTR | 4.93 | -0.09 | exit signal |
| 2026-12-02T18:30 | Keltner breakout · 1h | sell | COIN | 6.24 | -0.08 | exit signal |
| 2026-12-02T18:30 | Bollinger breakout · 1h | sell | COIN | 9.71 | -0.33 | exit signal |
| 2026-12-02T18:30 | ROC + volume · 1h | buy | TECL | 3.73 | — | entry signal |
| 2026-12-02T18:30 | Heikin-Ashi · 1h | buy | TNA | 15.45 | — | entry signal |
| 2026-12-02T18:30 | Heikin-Ashi · 1h | buy | IWM | 15.45 | — | entry signal |
| 2026-12-02T18:30 | ADX DI cross · 1h | buy | SOXL | 7.42 | — | entry signal |
| 2026-12-02T18:30 | ADX DI cross · 1h | sell | MSTR | 7.30 | -0.06 | exit signal |
| 2026-12-02T18:30 | MACD zero-line · 1h | buy | MSTR | 11.26 | — | rebalance up |
| 2026-12-02T18:30 | MACD zero-line · 1h | buy | BITX | 12.31 | — | rebalance up |
| 2026-12-02T18:30 | MACD zero-line · 1h | buy | AMZN | 10.08 | — | rebalance up |
| 2026-12-02T18:30 | MACD zero-line · 1h | buy | AMD | 9.24 | — | rebalance up |
| 2026-12-02T18:30 | MACD zero-line · 1h | sell | UPRO | 6.76 | 0.38 | exit signal |
| 2026-12-02T18:30 | MACD zero-line · 1h | sell | TQQQ | 7.46 | 0.21 | exit signal |
| 2026-12-02T18:30 | MACD zero-line · 1h | sell | TECL | 7.45 | 0.09 | exit signal |
| 2026-12-02T18:30 | MACD zero-line · 1h | sell | SOXL | 6.32 | 0.36 | exit signal |
| 2026-12-02T18:30 | MACD zero-line · 1h | sell | COIN | 5.49 | -0.03 | exit signal |
| 2026-12-02T18:30 | MACD cross · 1h | buy | SQQQ | 3.56 | — | rebalance up |
| 2026-12-02T18:30 | MACD cross · 1h | buy | PLTR | 4.37 | — | rebalance up |
| 2026-12-02T18:30 | MACD cross · 1h | buy | MSTR | 4.64 | — | rebalance up |
| 2026-12-02T18:30 | MACD cross · 1h | buy | LABU | 3.23 | — | rebalance up |
| 2026-12-02T18:30 | MACD cross · 1h | buy | ETHU | 4.54 | — | rebalance up |
| 2026-12-02T18:30 | MACD cross · 1h | buy | BITX | 4.76 | — | rebalance up |
| 2026-12-02T18:30 | MACD cross · 1h | buy | AMZN | 4.48 | — | rebalance up |
| 2026-12-02T18:30 | MACD cross · 1h | buy | AMD | 3.83 | — | rebalance up |
| 2026-12-02T18:30 | MACD cross · 1h | sell | UPRO | 2.69 | 0.08 | exit signal |
| 2026-12-02T18:30 | MACD cross · 1h | sell | TQQQ | 3.01 | 0.38 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 19:07:05.000130+00:00 -> 2026-12-02 19:17:05.000130+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
