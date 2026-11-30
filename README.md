# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T15:50:05.000125+00:00 · 79269 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.48 (-25.52%)

Closed trades 256, win rate 35.2%, fees £6.97, max drawdown -25.88%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 14.99 | +0.02 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-11-27 | SHMD 12%, PLTR 12%, COHR 12%, KNOP 12%, BORR 12%, BH 12%, PAM 12%, TEAM 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: <urlopen error timed out> |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-27)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 23.81 · last follow-through day 2026-11-11

Best bullish scores: AAPL 6.6, TSLA 6.2, SQQQ 6.0, LABU 3.9, META 3.7, PLTR 2.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 16677 decisions in 2454 calls, $0.2204 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T15:50 | 11 / 16 / 3 | AMD 14% |  |
| Breezy | 2026-11-30T15:50 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-11-30T15:50 | 7 / 22 / 1 | COIN 76% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | MSFT | 2.00 | +0.70% | 5 |
| Triple EMA stack | TNA | 1.94 | +3.37% | 4 |
| Parabolic SAR | MSFT | 1.93 | +0.89% | 3 |
| Triple EMA stack | LABU | 1.93 | +7.62% | 4 |
| ROC + volume | UPRO | 1.87 | +9.02% | 5 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 24.21 | 3.59 | -5.42 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.44 | 16.44 | 0 | — | 15.17 | 5.06 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 1.49 | 0.42 | -9.11 | 32 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 106.00 | 6.00 | 0 | — | 7.08 | 1.94 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.60 | -0.40 | 229 | 32.3 | 2.11 | 0.74 | -7.46 | 212 |
| 8 | Copy: Insider buying | copy | 98.59 | -1.42 | 67 | 43.3 | 6.05 | 1.25 | -14.79 | 64 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.66 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.12 | -2.88 | 0 | — | -2.49 | -0.40 | -12.24 | 1 |
| 11 | Hold SPY | benchmark | 96.78 | -3.22 | 0 | — | -4.14 | -0.98 | -11.71 | 1 |
| 12 | Agent (rotation) | meta | 96.67 | -3.33 | 242 | 29.8 | 3.90 | 1.29 | -4.98 | 162 |
| 13 | Three white soldiers · 1h | momentum | 96.01 | -3.99 | 26 | 19.2 | -3.01 | -2.24 | -6.39 | 25 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.25 | -2.68 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.51 | -2.72 | -3.52 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.25 | -7.75 | 0 | — | -9.28 | -1.91 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.33 | -9.67 | 118 | 23.7 | -4.58 | -3.81 | -6.75 | 16 |
| 18 | Opening range 30m | breakout | 89.35 | -10.65 | 504 | 35.1 | -4.92 | -1.40 | -12.94 | 533 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.41 | -11.13 | 22 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.84 | -2.75 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.45 | -16.55 | 20 | 20.0 | -15.17 | -3.38 | -19.56 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.71 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -18.37 | -6.76 | -18.73 | 72 |
| 25 | Opening range 15m | breakout | 80.95 | -19.05 | 632 | 32.9 | -14.38 | -3.86 | -22.04 | 657 |
| 26 | Max aggression: 5-day momentum | meta | 79.05 | -20.95 | 28 | 39.3 | -49.75 | -2.35 | -67.33 | 22 |
| 27 | Parabolic SAR · 1h | trend | 77.26 | -22.74 | 221 | 27.1 | -29.58 | -7.29 | -31.29 | 186 |
| 28 | Volume breakout · 1h | breakout | 76.72 | -23.28 | 183 | 30.1 | -20.25 | -9.12 | -20.69 | 63 |
| 29 | Agent (aggressive) | meta | 75.66 | -24.34 | 116 | 32.8 | -13.83 | -3.91 | -14.28 | 84 |
| 30 | Connors RSI(2) · 1h | reversion | 75.47 | -24.53 | 253 | 39.1 | -15.23 | -6.80 | -15.23 | 59 |
| 31 | Agent | meta | 74.48 | -25.52 | 256 | 35.2 | -26.06 | -5.80 | -26.69 | 190 |
| 32 | Keltner breakout · 1h | breakout | 73.64 | -26.36 | 147 | 23.8 | -26.80 | -6.77 | -27.78 | 156 |
| 33 | Donchian 55/20 · 1h | breakout | 73.52 | -26.48 | 93 | 12.9 | -28.49 | -7.48 | -28.97 | 77 |
| 34 | Ichimoku · 1h | trend | 72.35 | -27.65 | 121 | 14.9 | -27.50 | -6.91 | -28.66 | 97 |
| 35 | Daily: Momentum burst | daily | 71.80 | -28.20 | 31 | 16.1 | -31.51 | -4.26 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.56 | -28.44 | 276 | 19.6 | -36.15 | -6.66 | -38.38 | 281 |
| 37 | Max aggression: 1-day momentum | meta | 71.39 | -28.61 | 35 | 28.6 | -51.85 | -3.06 | -63.62 | 36 |
| 38 | Copy: Cathie Wood (ARKK) | copy | 71.37 | -28.63 | 3 | 0.0 | -21.28 | -2.47 | -33.66 | 1 |
| 39 | Supertrend · 1h | trend | 68.79 | -31.21 | 225 | 18.7 | -34.68 | -6.47 | -38.91 | 219 |
| 40 | Hold BTC | benchmark | 68.57 | -31.43 | 3 | 0.0 | -29.20 | -5.12 | -36.10 | 1 |
| 41 | Stochastic reversion · 1h | reversion | 68.25 | -31.75 | 428 | 40.2 | -31.97 | -3.28 | -43.11 | 416 |
| 42 | Bollinger breakout · 1h | breakout | 67.94 | -32.06 | 220 | 23.2 | -32.13 | -8.65 | -32.70 | 204 |
| 43 | OBV trend · 1h | momentum | 65.62 | -34.38 | 341 | 19.1 | -36.73 | -9.12 | -37.78 | 206 |
| 44 | MACD zero-line · 1h | trend | 65.35 | -34.65 | 206 | 16.5 | -31.31 | -8.08 | -33.78 | 183 |
| 45 | RSI momentum · 1h | momentum | 64.19 | -35.81 | 208 | 15.4 | -38.92 | -8.28 | -40.51 | 191 |
| 46 | EMA 20/50 cross · 1h | trend | 63.68 | -36.32 | 137 | 8.8 | -35.59 | -10.01 | -36.30 | 114 |
| 47 | Triple EMA stack · 1h | trend | 63.56 | -36.44 | 181 | 14.9 | -37.53 | -9.18 | -39.09 | 150 |
| 48 | Donchian 20/10 · 1h | breakout | 63.55 | -36.45 | 188 | 17.0 | -37.72 | -8.11 | -40.76 | 199 |
| 49 | MFI reversion · 1h | reversion | 62.92 | -37.08 | 535 | 34.2 | -36.87 | -5.70 | -39.13 | 187 |
| 50 | ROC + volume · 1h | momentum | 62.35 | -37.65 | 477 | 26.8 | -38.99 | -7.31 | -40.98 | 337 |
| 51 | Heikin-Ashi · 1h | trend | 62.24 | -37.76 | 582 | 22.2 | -43.65 | -8.13 | -47.20 | 621 |
| 52 | EMA 9/21 cross · 1h | trend | 59.54 | -40.46 | 322 | 12.7 | -40.78 | -8.78 | -43.74 | 301 |
| 53 | MACD cross · 1h | trend | 59.18 | -40.82 | 502 | 20.9 | -49.52 | -9.23 | -52.87 | 497 |
| 54 | Agent (ML meta-label) | meta | 55.07 | -44.93 | 2077 | 25.4 | -25.66 | -3.48 | -32.79 | 347 |
| 55 | CCI reversion · 1h | reversion | 54.50 | -45.50 | 485 | 39.2 | -49.78 | -7.76 | -54.73 | 488 |
| 56 | VWAP momentum · 1h | momentum | 52.83 | -47.17 | 1140 | 21.9 | -56.01 | -11.18 | -57.92 | 1157 |
| 57 | Bollinger reversion · 1h | reversion | 51.66 | -48.34 | 419 | 36.3 | -40.59 | -4.93 | -45.29 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.95 | -9.18 | -58.08 | 683 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.37 | -8.69 | -59.23 | 585 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -39.67 | -98.92 | 5301 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.82 | -30.89 | -82.86 | 1374 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.51 | -41.32 | -93.53 | 2355 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.44 | -28.45 | -89.47 | 1835 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.78 | -32.07 | -90.00 | 2176 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.36 | -24.23 | -87.43 | 1880 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.01 | -45.37 | -98.02 | 3330 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.43 | -44.58 | -96.46 | 3311 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.84 | -32.49 | -92.89 | 2070 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.90 | -32.14 | -81.38 | 1526 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -55.08 | -99.67 | 6159 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.97 | -32.98 | -92.10 | 2434 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.19 | -34.49 | -94.22 | 3083 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -60.93 | -99.79 | 5969 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.84 | -41.04 | -92.84 | 2190 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.95 | -18.38 | -49.88 | 648 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.10 | -22.11 | -77.39 | 1604 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.21 | -47.36 | -97.23 | 3164 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -55.48 | -99.03 | 5006 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.76 | -22.51 | -69.13 | 1202 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.03 | -40.32 | -94.13 | 2619 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.83 | -5.46 | -51.12 | 283 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.45 | -29.13 | -82.97 | 1617 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -64.96 | -99.72 | 6365 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.56 | -30.82 | -91.58 | 2447 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.48 | -20.21 | -83.59 | 1974 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.76 | -33.11 | -91.77 | 2122 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -46.36 | -98.09 | 3959 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.27 | -42.51 | -89.36 | 2172 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.68 | -27.27 | -67.04 | 771 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -70.04 | -23.54 | -70.76 | 1143 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.29 | -18.99 | -84.40 | 1807 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.89 | -47.26 | -97.90 | 4289 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -94.97 | -99.93 | 8137 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.41 | -6.06 | -53.02 | 291 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T15:50 | Agent (ML meta-label) | buy | SOXL | 13.77 | — | entry |
| 2026-11-30T15:45 | Agent | sell | LABU | 14.38 | -0.68 | selected signal exited |
| 2026-11-30T15:40 | Opening range 30m | buy | MSFT | 22.33 | — | entry signal |
| 2026-11-30T15:40 | Opening range 30m | sell | SQQQ | 22.08 | -0.25 | exit signal |
| 2026-11-30T15:40 | Opening range 15m | buy | MSFT | 20.24 | — | entry signal |
| 2026-11-30T15:40 | Opening range 15m | buy | AMZN | 20.24 | — | entry signal |
| 2026-11-30T15:40 | Opening range 15m | sell | SQQQ | 20.02 | -0.22 | exit signal |
| 2026-11-30T15:35 | Agent | sell | UPRO | 14.92 | -0.14 | selected signal exited |
| 2026-11-30T15:30 | Agent (rotation) | sell | MSTR | 7.84 | -0.14 | selected signal exited |
| 2026-11-30T15:30 | CCI reversion · 1h | buy | MSTR | 9.23 | — | rebalance up |
| 2026-11-30T15:30 | CCI reversion · 1h | buy | MSFT | 9.16 | — | rebalance up |
| 2026-11-30T15:30 | CCI reversion · 1h | buy | BITX | 9.44 | — | rebalance up |
| 2026-11-30T15:30 | CCI reversion · 1h | sell | TECL | 4.76 | 0.38 | exit signal |
| 2026-11-30T15:30 | CCI reversion · 1h | sell | SOXL | 5.12 | 0.74 | exit signal |
| 2026-11-30T15:30 | CCI reversion · 1h | sell | GOOGL | 4.59 | 0.21 | exit signal |
| 2026-11-30T15:30 | CCI reversion · 1h | sell | BTC-USD | 4.78 | -0.10 | stop-loss |
| 2026-11-30T15:30 | CCI reversion · 1h | sell | AMZN | 4.57 | 0.19 | exit signal |
| 2026-11-30T15:30 | CCI reversion · 1h | sell | AMD | 4.60 | 0.22 | exit signal |
| 2026-11-30T15:30 | Stochastic reversion · 1h | buy | SQQQ | 17.07 | — | entry signal |
| 2026-11-30T15:30 | Bollinger reversion · 1h | sell | BTC-USD | 12.72 | -0.26 | stop-loss |
| 2026-11-30T15:30 | Three white soldiers · 1h | sell | MSTR | 23.71 | 0.16 | exit signal |
| 2026-11-30T15:30 | Volume breakout · 1h | buy | GOOGL | 19.16 | — | entry signal |
| 2026-11-30T15:30 | Bollinger breakout · 1h | buy | TSLA | 9.68 | — | entry signal |
| 2026-11-30T15:30 | Bollinger breakout · 1h | buy | GOOGL | 9.69 | — | entry signal |
| 2026-11-30T15:30 | Bollinger breakout · 1h | sell | TNA | 3.94 | 0.06 | rebalance down |
| 2026-11-30T15:30 | Bollinger breakout · 1h | sell | PLTR | 4.03 | 0.09 | rebalance down |
| 2026-11-30T15:30 | Bollinger breakout · 1h | sell | META | 3.80 | 0.02 | rebalance down |
| 2026-11-30T15:30 | Bollinger breakout · 1h | sell | IWM | 3.86 | 0.04 | rebalance down |
| 2026-11-30T15:30 | Bollinger breakout · 1h | sell | AAPL | 3.73 | -0.00 | rebalance down |
| 2026-11-30T15:30 | RSI momentum · 1h | buy | UPRO | 5.33 | — | entry signal |
| 2026-11-30T15:30 | RSI momentum · 1h | buy | TQQQ | 5.34 | — | entry signal |
| 2026-11-30T15:30 | RSI momentum · 1h | buy | SPY | 5.34 | — | entry |
| 2026-11-30T15:30 | RSI momentum · 1h | buy | QQQ | 5.34 | — | entry signal |
| 2026-11-30T15:30 | RSI momentum · 1h | buy | GOOGL | 5.34 | — | entry signal |
| 2026-11-30T15:30 | RSI momentum · 1h | buy | DOGE-USD | 5.34 | — | entry |
| 2026-11-30T15:30 | RSI momentum · 1h | sell | TSLA | 5.42 | 0.16 | rebalance down |
| 2026-11-30T15:30 | RSI momentum · 1h | sell | TNA | 5.27 | 0.08 | rebalance down |
| 2026-11-30T15:30 | RSI momentum · 1h | sell | PLTR | 5.34 | 0.24 | rebalance down |
| 2026-11-30T15:30 | RSI momentum · 1h | sell | LABU | 5.70 | 0.58 | rebalance down |
| 2026-11-30T15:30 | RSI momentum · 1h | sell | IWM | 5.20 | 0.05 | rebalance down |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 15:50:05.000125+00:00 -> 2026-11-30 16:00:05.000125+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
