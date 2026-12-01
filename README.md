# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T16:19:05.000141+00:00 · 80514 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.85 (-24.15%)

Closed trades 266, win rate 35.7%, fees £7.15, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.21 | +0.42 |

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

### Market regime (QQQ, 2026-11-30)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.46 · VIX 21.96 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, AAPL 6.1, LABU 5.3, SQQQ 4.3, META 3.8, AMZN 3.2

### AI bees (Jev: typesafe/jev-1.13)

Today: 18747 decisions in 2481 calls, $0.2441 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T16:19 | 4 / 8 / 19 | cash |  |
| Breezy | 2026-12-01T16:19 | 0 / 29 / 2 | cash |  |
| Boozy | 2026-12-01T16:19 | 4 / 25 / 2 | cash |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 22.44 | 3.35 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.96 | 15.96 | 0 | — | 14.94 | 5.21 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.32 | 4.32 | 0 | — | 4.09 | 1.49 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 101.56 | 1.56 | 67 | 43.3 | 8.41 | 1.38 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.63 | -1.37 | 0 | — | -0.84 | -0.04 | -12.24 | 1 |
| 9 | Gap and go | momentum | 98.63 | -1.37 | 241 | 31.1 | 1.29 | 0.50 | -6.92 | 230 |
| 10 | Hold SPY | benchmark | 97.55 | -2.45 | 0 | — | -3.72 | -0.71 | -11.71 | 1 |
| 11 | Agent (rotation) | meta | 97.14 | -2.86 | 247 | 30.0 | 4.14 | 1.39 | -4.98 | 176 |
| 12 | Three white soldiers · 1h | momentum | 96.90 | -3.10 | 26 | 19.2 | -1.89 | -1.32 | -6.39 | 25 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.18 | -2.90 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.42 | -5.58 | 180 | 32.8 | -2.13 | -2.30 | -4.00 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.10 | -6.90 | 0 | — | -8.13 | -1.64 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.57 | -9.43 | 120 | 24.2 | -3.41 | -2.87 | -6.01 | 20 |
| 18 | Opening range 30m | breakout | 89.82 | -10.18 | 515 | 35.1 | -2.89 | -0.78 | -12.40 | 543 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 20 | Max aggression: 5-day momentum | meta | 88.66 | -11.35 | 28 | 39.3 | -45.02 | -1.88 | -67.33 | 22 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.27 | -2.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.47 | -16.53 | 21 | 19.0 | -16.14 | -3.34 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.88 | -0.72 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.74 | -20.49 | 150 |
| 25 | Squeeze breakout · 1h | breakout | 81.29 | -18.71 | 88 | 18.2 | -16.37 | -6.15 | -17.42 | 66 |
| 26 | Opening range 15m | breakout | 81.18 | -18.82 | 651 | 32.7 | -13.49 | -3.60 | -21.36 | 679 |
| 27 | Volume breakout · 1h | breakout | 78.96 | -21.04 | 190 | 32.1 | -17.99 | -7.62 | -20.24 | 62 |
| 28 | Parabolic SAR · 1h | trend | 78.64 | -21.36 | 230 | 28.7 | -25.04 | -5.88 | -28.39 | 177 |
| 29 | Agent (aggressive) | meta | 77.75 | -22.25 | 122 | 34.4 | -10.91 | -2.87 | -13.76 | 85 |
| 30 | Max aggression: 1-day momentum | meta | 76.08 | -23.92 | 36 | 30.6 | -50.11 | -2.87 | -63.62 | 36 |
| 31 | Agent | meta | 75.85 | -24.15 | 266 | 35.7 | -24.84 | -5.46 | -26.59 | 193 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 75.65 | -24.35 | 3 | 0.0 | -17.02 | -1.70 | -33.66 | 1 |
| 33 | Connors RSI(2) · 1h | reversion | 75.39 | -24.61 | 256 | 39.5 | -14.66 | -6.54 | -14.91 | 64 |
| 34 | Keltner breakout · 1h | breakout | 75.32 | -24.68 | 147 | 23.8 | -24.40 | -6.15 | -27.17 | 152 |
| 35 | Donchian 55/20 · 1h | breakout | 74.47 | -25.53 | 98 | 12.2 | -26.45 | -6.85 | -28.12 | 77 |
| 36 | ADX DI cross · 1h | trend | 74.28 | -25.72 | 276 | 19.6 | -35.33 | -6.29 | -40.88 | 287 |
| 37 | Ichimoku · 1h | trend | 74.03 | -25.97 | 121 | 14.9 | -25.19 | -6.11 | -27.23 | 99 |
| 38 | Daily: Momentum burst | daily | 72.77 | -27.23 | 31 | 16.1 | -30.61 | -4.12 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 70.80 | -29.20 | 225 | 18.7 | -35.46 | -6.33 | -40.94 | 220 |
| 40 | Hold BTC | benchmark | 70.77 | -29.23 | 3 | 0.0 | -27.87 | -4.68 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.23 | -30.77 | 223 | 23.3 | -30.63 | -8.05 | -33.20 | 207 |
| 42 | Stochastic reversion · 1h | reversion | 67.22 | -32.78 | 435 | 40.5 | -31.37 | -3.21 | -42.36 | 416 |
| 43 | MACD zero-line · 1h | trend | 67.10 | -32.90 | 206 | 16.5 | -29.61 | -7.39 | -33.60 | 194 |
| 44 | OBV trend · 1h | momentum | 66.81 | -33.19 | 342 | 19.3 | -34.95 | -8.57 | -37.04 | 205 |
| 45 | RSI momentum · 1h | momentum | 65.77 | -34.23 | 209 | 15.3 | -36.35 | -7.49 | -39.18 | 193 |
| 46 | Donchian 20/10 · 1h | breakout | 64.90 | -35.10 | 189 | 16.9 | -34.85 | -7.28 | -40.07 | 203 |
| 47 | EMA 20/50 cross · 1h | trend | 64.53 | -35.47 | 138 | 9.4 | -33.37 | -9.24 | -35.17 | 118 |
| 48 | Triple EMA stack · 1h | trend | 64.41 | -35.59 | 182 | 14.8 | -36.92 | -9.05 | -38.74 | 152 |
| 49 | ROC + volume · 1h | momentum | 63.92 | -36.08 | 482 | 26.6 | -34.95 | -6.48 | -38.47 | 337 |
| 50 | MFI reversion · 1h | reversion | 63.62 | -36.38 | 574 | 32.6 | -33.24 | -4.63 | -39.07 | 189 |
| 51 | Heikin-Ashi · 1h | trend | 63.24 | -36.76 | 595 | 23.5 | -41.84 | -7.72 | -45.69 | 615 |
| 52 | EMA 9/21 cross · 1h | trend | 61.29 | -38.71 | 323 | 12.7 | -39.11 | -7.97 | -45.11 | 305 |
| 53 | MACD cross · 1h | trend | 60.74 | -39.26 | 510 | 21.2 | -48.40 | -8.53 | -53.98 | 492 |
| 54 | Agent (ML meta-label) | meta | 56.01 | -43.99 | 2100 | 25.8 | -32.68 | -4.88 | -34.12 | 319 |
| 55 | CCI reversion · 1h | reversion | 55.52 | -44.48 | 491 | 39.9 | -45.78 | -7.01 | -52.53 | 489 |
| 56 | VWAP momentum · 1h | momentum | 53.43 | -46.57 | 1160 | 22.8 | -55.69 | -11.21 | -57.30 | 1155 |
| 57 | Bollinger reversion · 1h | reversion | 52.92 | -47.08 | 422 | 36.7 | -39.01 | -4.68 | -45.09 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.83 | -9.27 | -57.99 | 693 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.29 | -8.46 | -58.67 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -40.11 | -98.90 | 5296 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.63 | -28.76 | -82.29 | 1367 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.05 | -39.67 | -93.17 | 2341 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.18 | -28.32 | -89.27 | 1842 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.12 | -30.48 | -89.47 | 2178 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.85 | -24.89 | -87.19 | 1873 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -44.20 | -97.92 | 3318 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.18 | -43.64 | -96.24 | 3295 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.70 | -34.20 | -92.71 | 2107 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.83 | -29.91 | -80.62 | 1529 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -55.85 | -99.67 | 6145 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.89 | -32.67 | -92.00 | 2436 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.06 | -35.59 | -94.11 | 3097 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.62 | -99.78 | 5971 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.54 | -39.84 | -92.62 | 2174 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.26 | -17.87 | -49.49 | 645 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.01 | -21.34 | -76.44 | 1603 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.13 | -47.95 | -97.15 | 3176 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.05 | -58.91 | -99.05 | 5006 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.29 | -21.35 | -68.04 | 1194 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.90 | -39.79 | -93.91 | 2619 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.77 | -5.29 | -51.42 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.20 | -28.78 | -82.47 | 1636 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -67.86 | -99.71 | 6356 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.51 | -31.40 | -91.55 | 2452 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.78 | -20.75 | -83.80 | 1974 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.69 | -33.22 | -91.70 | 2132 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.06 | -47.66 | -98.08 | 3949 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.32 | -43.13 | -89.33 | 2149 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.62 | -28.22 | -66.68 | 773 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.51 | -23.00 | -69.92 | 1153 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.48 | -19.21 | -84.60 | 1820 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.93 | -49.33 | -97.96 | 4297 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -98.33 | -99.93 | 8146 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.21 | -5.86 | -53.18 | 303 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T16:10 | Agent (rotation) | buy | SPY | 2.49 | — | entry |
| 2026-12-01T16:06 | Agent (rotation) | buy | TSLA | 2.69 | — | entry |
| 2026-12-01T16:06 | Agent (rotation) | buy | SOXL | 2.69 | — | entry |
| 2026-12-01T16:06 | Agent (rotation) | sell | TNA | 5.38 | 0.01 | rebalance down |
| 2026-12-01T16:06 | Agent (rotation) | sell | META | 5.35 | 0.01 | rebalance down |
| 2026-12-01T16:00 | Agent (rotation) | buy | UPRO | 3.23 | — | entry |
| 2026-12-01T16:00 | Agent (rotation) | buy | TQQQ | 3.23 | — | entry |
| 2026-12-01T16:00 | Agent (rotation) | buy | TECL | 3.23 | — | entry |
| 2026-12-01T16:00 | Agent (rotation) | buy | QQQ | 3.23 | — | entry |
| 2026-12-01T16:00 | Agent (rotation) | sell | PLTR | 4.91 | 0.14 | rebalance down |
| 2026-12-01T16:00 | Agent (rotation) | sell | AMD | 4.93 | 0.08 | rebalance down |
| 2026-12-01T16:00 | Agent (ML meta-label) | sell | UPRO | 14.02 | 0.02 | selected signal exited |
| 2026-12-01T16:00 | ROC + volume · 1h | buy | SPY | 2.91 | — | entry |
| 2026-12-01T16:00 | ROC + volume · 1h | sell | ETH-USD | 3.38 | -0.02 | exit signal |
| 2026-12-01T16:00 | VWAP momentum · 1h | buy | XRP-USD | 3.26 | — | entry signal |
| 2026-12-01T16:00 | Trend pullback · 1h | buy | XRP-USD | 22.69 | — | entry signal |
| 2026-12-01T16:00 | MACD cross · 1h | buy | BITX | 2.89 | — | entry |
| 2026-12-01T16:00 | MACD cross · 1h | sell | SOL-USD | 3.14 | -0.01 | exit signal |
| 2026-12-01T16:00 | Opening range 30m | buy | UPRO | 8.96 | — | entry signal |
| 2026-12-01T16:00 | Opening range 30m | buy | TQQQ | 8.98 | — | entry signal |
| 2026-12-01T16:00 | Opening range 30m | buy | TECL | 8.98 | — | entry signal |
| 2026-12-01T16:00 | Opening range 30m | buy | QQQ | 8.98 | — | entry signal |
| 2026-12-01T16:00 | Opening range 30m | sell | TNA | 5.93 | 0.01 | rebalance down |
| 2026-12-01T16:00 | Opening range 30m | sell | PLTR | 6.04 | 0.05 | rebalance down |
| 2026-12-01T16:00 | Opening range 30m | sell | META | 5.97 | 0.01 | rebalance down |
| 2026-12-01T16:00 | Opening range 30m | sell | IWM | 5.91 | -0.01 | rebalance down |
| 2026-12-01T16:00 | Opening range 30m | sell | AMZN | 5.92 | -0.01 | rebalance down |
| 2026-12-01T16:00 | Opening range 30m | sell | AMD | 6.15 | 0.10 | rebalance down |
| 2026-12-01T15:55 | Agent (ML meta-label) | buy | UPRO | 14.00 | — | entry |
| 2026-12-01T15:55 | Agent (aggressive) | sell | LABU | 39.26 | 1.46 | selected signal exited |
| 2026-12-01T15:55 | Agent | sell | LABU | 15.35 | 0.37 | rebalance down |
| 2026-12-01T15:55 | Volume breakout · 1h | buy | TSLA | 6.61 | — | rebalance up |
| 2026-12-01T15:55 | Volume breakout · 1h | buy | SOXL | 19.65 | — | entry |
| 2026-12-01T15:55 | Volume breakout · 1h | buy | PLTR | 6.50 | — | rebalance up |
| 2026-12-01T15:55 | Volume breakout · 1h | buy | COIN | 6.73 | — | rebalance up |
| 2026-12-01T15:55 | Volume breakout · 1h | sell | TQQQ | 13.20 | 0.21 | target is flat |
| 2026-12-01T15:55 | Volume breakout · 1h | sell | NVDA | 13.05 | 0.05 | target is flat |
| 2026-12-01T15:55 | Volume breakout · 1h | sell | AMD | 13.24 | 0.25 | target is flat |
| 2026-12-01T15:55 | Gap and go | buy | NVDA | 2.92 | — | entry |
| 2026-12-01T15:55 | Gap and go | buy | AMD | 10.89 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 16:19:05.000141+00:00 -> 2026-12-01 16:29:05.000141+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
