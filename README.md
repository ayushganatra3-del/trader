# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T14:50:05.000142+00:00 · 79214 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.14 (-24.86%)

Closed trades 253, win rate 35.6%, fees £6.94, max drawdown -25.38%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 14.87 | -0.19 |
| MSFT | 15.23 | -0.06 |
| UPRO | 15.08 | +0.02 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-11-27 | SHMD 12%, PLTR 12%, COHR 12%, KNOP 12%, BORR 12%, BH 12%, PAM 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-27)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 23.81 · last follow-through day 2026-11-11

Best bullish scores: AAPL 6.6, TSLA 6.2, SQQQ 6.0, LABU 3.9, META 3.7, PLTR 2.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 11730 decisions in 2289 calls, $0.1630 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T14:50 | 1 / 9 / 20 | cash |  |
| Breezy | 2026-11-30T14:50 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-11-30T14:50 | 2 / 23 / 5 | COIN 65% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.06 | 17.06 | 0 | — | 15.88 | 5.33 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 1.31 | 0.39 | -9.32 | 32 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 106.60 | 6.60 | 0 | — | 7.91 | 2.15 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.38 | -0.62 | 228 | 32.5 | 1.91 | 0.68 | -7.53 | 211 |
| 8 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 99.06 | -0.94 | 44 | 27.3 | -4.41 | -0.47 | -16.89 | 43 |
| 9 | Copy: Insider buying | copy | 97.34 | -2.66 | 64 | 42.2 | 5.15 | 1.10 | -14.79 | 64 |
| 10 | Three white soldiers · 1h | momentum | 96.81 | -3.19 | 25 | 16.0 | -1.92 | -1.41 | -6.24 | 24 |
| 11 | Hold SPY | benchmark | 96.73 | -3.27 | 0 | — | -4.07 | -0.96 | -11.71 | 1 |
| 12 | Copy: Hedge-fund gurus (GURU) | copy | 96.72 | -3.28 | 0 | — | -2.77 | -0.46 | -12.24 | 1 |
| 13 | Agent (rotation) | meta | 96.52 | -3.48 | 238 | 29.4 | 3.94 | 1.30 | -4.98 | 162 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 95.46 | -4.54 | 176 | 33.0 | -2.10 | -2.35 | -3.34 | 52 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.40 | -2.78 | -7.38 | 1 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.95 | -8.05 | 0 | — | -9.40 | -1.94 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.48 | -9.52 | 118 | 23.7 | -4.39 | -3.63 | -6.75 | 16 |
| 18 | Opening range 30m | breakout | 89.33 | -10.67 | 503 | 35.2 | -4.87 | -1.38 | -12.94 | 530 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.41 | -11.13 | 22 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.23 | -2.85 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.50 | -16.50 | 20 | 20.0 | -15.77 | -3.53 | -19.56 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.71 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -18.17 | -6.79 | -18.59 | 75 |
| 25 | Opening range 15m | breakout | 80.97 | -19.03 | 631 | 33.0 | -14.30 | -3.83 | -22.04 | 653 |
| 26 | Max aggression: 5-day momentum | meta | 79.57 | -20.43 | 28 | 39.3 | -49.36 | -2.31 | -67.33 | 22 |
| 27 | Parabolic SAR · 1h | trend | 77.40 | -22.60 | 221 | 27.1 | -28.91 | -7.08 | -30.95 | 183 |
| 28 | Volume breakout · 1h | breakout | 76.61 | -23.39 | 183 | 30.1 | -21.60 | -9.11 | -21.94 | 70 |
| 29 | Agent (aggressive) | meta | 75.66 | -24.34 | 116 | 32.8 | -13.79 | -3.90 | -14.24 | 83 |
| 30 | Connors RSI(2) · 1h | reversion | 75.45 | -24.55 | 253 | 39.1 | -15.22 | -6.80 | -15.22 | 59 |
| 31 | Agent | meta | 75.14 | -24.86 | 253 | 35.6 | -25.35 | -5.59 | -26.56 | 192 |
| 32 | Keltner breakout · 1h | breakout | 74.07 | -25.93 | 147 | 23.8 | -25.44 | -6.25 | -26.94 | 156 |
| 33 | Donchian 55/20 · 1h | breakout | 73.82 | -26.18 | 93 | 12.9 | -28.31 | -7.40 | -29.18 | 78 |
| 34 | Ichimoku · 1h | trend | 72.68 | -27.32 | 121 | 14.9 | -27.19 | -6.80 | -28.95 | 96 |
| 35 | ADX DI cross · 1h | trend | 72.28 | -27.72 | 274 | 19.7 | -35.59 | -6.49 | -38.63 | 281 |
| 36 | Daily: Momentum burst | daily | 72.23 | -27.77 | 31 | 16.1 | -31.11 | -4.18 | -35.32 | 25 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 71.99 | -28.01 | 3 | 0.0 | -20.63 | -2.37 | -33.66 | 1 |
| 38 | Max aggression: 1-day momentum | meta | 71.85 | -28.15 | 35 | 28.6 | -51.48 | -3.01 | -63.62 | 36 |
| 39 | Supertrend · 1h | trend | 69.16 | -30.84 | 225 | 18.7 | -34.66 | -6.44 | -38.69 | 212 |
| 40 | Hold BTC | benchmark | 68.77 | -31.23 | 3 | 0.0 | -28.95 | -5.08 | -36.10 | 1 |
| 41 | Stochastic reversion · 1h | reversion | 68.26 | -31.73 | 428 | 40.2 | -31.68 | -3.23 | -42.82 | 415 |
| 42 | Bollinger breakout · 1h | breakout | 68.21 | -31.79 | 220 | 23.2 | -31.91 | -8.53 | -33.26 | 214 |
| 43 | OBV trend · 1h | momentum | 65.73 | -34.27 | 341 | 19.1 | -36.39 | -9.01 | -37.74 | 205 |
| 44 | MACD zero-line · 1h | trend | 65.55 | -34.45 | 206 | 16.5 | -31.72 | -8.20 | -33.87 | 184 |
| 45 | RSI momentum · 1h | momentum | 64.50 | -35.50 | 208 | 15.4 | -39.23 | -8.37 | -40.93 | 187 |
| 46 | Donchian 20/10 · 1h | breakout | 63.83 | -36.17 | 188 | 17.0 | -37.52 | -8.10 | -40.87 | 200 |
| 47 | EMA 20/50 cross · 1h | trend | 63.72 | -36.28 | 137 | 8.8 | -35.78 | -9.94 | -36.78 | 114 |
| 48 | Triple EMA stack · 1h | trend | 63.57 | -36.43 | 181 | 14.9 | -37.78 | -9.26 | -38.78 | 145 |
| 49 | MFI reversion · 1h | reversion | 63.37 | -36.63 | 535 | 34.2 | -36.07 | -5.54 | -39.18 | 188 |
| 50 | ROC + volume · 1h | momentum | 62.85 | -37.15 | 477 | 26.8 | -37.44 | -6.93 | -40.05 | 341 |
| 51 | Heikin-Ashi · 1h | trend | 62.37 | -37.63 | 581 | 22.0 | -43.40 | -8.04 | -47.17 | 621 |
| 52 | EMA 9/21 cross · 1h | trend | 59.90 | -40.10 | 322 | 12.7 | -42.85 | -9.33 | -46.23 | 303 |
| 53 | MACD cross · 1h | trend | 59.51 | -40.49 | 502 | 20.9 | -48.32 | -8.88 | -52.39 | 499 |
| 54 | Agent (ML meta-label) | meta | 55.07 | -44.93 | 2077 | 25.4 | -25.68 | -3.21 | -30.01 | 329 |
| 55 | CCI reversion · 1h | reversion | 54.55 | -45.45 | 479 | 38.6 | -50.36 | -7.87 | -55.43 | 489 |
| 56 | VWAP momentum · 1h | momentum | 53.00 | -47.00 | 1129 | 21.3 | -55.94 | -11.10 | -58.11 | 1161 |
| 57 | Bollinger reversion · 1h | reversion | 51.80 | -48.20 | 418 | 36.4 | -40.64 | -4.93 | -45.50 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.63 | -9.15 | -57.83 | 685 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.37 | -8.70 | -59.26 | 582 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -39.07 | -98.91 | 5271 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.97 | -31.49 | -82.98 | 1380 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.48 | -41.10 | -93.53 | 2355 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.33 | -28.45 | -89.34 | 1838 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.76 | -31.99 | -90.02 | 2180 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.00 | -23.69 | -87.24 | 1879 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.99 | -44.93 | -98.02 | 3329 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.43 | -44.45 | -96.47 | 3318 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.87 | -32.12 | -92.97 | 2076 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.77 | -31.48 | -81.38 | 1521 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -54.48 | -99.68 | 6141 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.92 | -32.69 | -92.09 | 2437 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.17 | -34.35 | -94.18 | 3076 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -60.15 | -99.79 | 5967 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.91 | -41.50 | -92.91 | 2209 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.97 | -18.41 | -49.96 | 647 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.63 | -21.34 | -77.37 | 1600 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.18 | -46.56 | -97.22 | 3159 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -55.21 | -99.02 | 5006 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.76 | -22.47 | -69.16 | 1199 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.01 | -40.07 | -94.13 | 2621 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.47 | -5.41 | -50.84 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.33 | -28.71 | -82.96 | 1620 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -64.30 | -99.71 | 6364 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.46 | -30.61 | -91.46 | 2439 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.44 | -20.17 | -83.53 | 1952 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.68 | -33.26 | -91.72 | 2124 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -46.56 | -98.09 | 3962 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.20 | -41.80 | -89.27 | 2157 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.16 | -25.82 | -67.05 | 773 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.90 | -23.23 | -70.76 | 1142 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.35 | -19.07 | -84.43 | 1808 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.89 | -47.20 | -97.89 | 4292 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -96.09 | -99.93 | 8130 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.05 | -6.05 | -52.81 | 296 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T14:50 | Day trade: Stocks in Play ORB | sell | COIN | 23.80 | -0.13 | target is flat |
| 2026-11-30T14:50 | Opening range 30m | sell | META | 22.28 | -0.03 | exit signal |
| 2026-11-30T14:50 | Opening range 15m | sell | META | 20.20 | -0.03 | exit signal |
| 2026-11-30T14:45 | Agent (rotation) | buy | TEAM | 4.02 | — | entry |
| 2026-11-30T14:45 | Agent (rotation) | buy | PAM | 4.02 | — | entry |
| 2026-11-30T14:45 | Agent (rotation) | buy | BH | 4.02 | — | entry |
| 2026-11-30T14:45 | Day trade: Stocks in Play ORB | buy | MSTR | 23.93 | — | entry |
| 2026-11-30T14:45 | Day trade: Stocks in Play ORB | buy | COIN | 23.93 | — | entry |
| 2026-11-30T14:45 | Day trade: Stocks in Play ORB | sell | QQQ | 23.92 | -0.01 | target is flat |
| 2026-11-30T14:45 | Opening range 30m | sell | SOXL | 22.25 | 0.76 | exit signal |
| 2026-11-30T14:45 | Opening range 15m | sell | SOXL | 20.17 | 0.69 | exit signal |
| 2026-11-30T14:45 | Gap and go | buy | GOOGL | 24.86 | — | entry signal |
| 2026-11-30T14:40 | Day trade: Stocks in Play ORB | buy | QQQ | 23.93 | — | entry |
| 2026-11-30T14:40 | Opening range 30m | buy | SOXL | 13.53 | — | rebalance up |
| 2026-11-30T14:40 | Opening range 30m | buy | META | 9.56 | — | rebalance up |
| 2026-11-30T14:40 | Opening range 30m | sell | TQQQ | 12.83 | 0.36 | exit signal |
| 2026-11-30T14:40 | Opening range 30m | sell | TECL | 12.78 | -0.10 | exit signal |
| 2026-11-30T14:40 | Opening range 30m | sell | QQQ | 12.85 | 0.14 | exit signal |
| 2026-11-30T14:40 | Opening range 30m | sell | PLTR | 12.74 | 0.01 | exit signal |
| 2026-11-30T14:40 | Opening range 30m | sell | AMD | 12.79 | -0.08 | exit signal |
| 2026-11-30T14:40 | Opening range 15m | buy | SOXL | 12.27 | — | rebalance up |
| 2026-11-30T14:40 | Opening range 15m | buy | META | 8.67 | — | rebalance up |
| 2026-11-30T14:40 | Opening range 15m | sell | TQQQ | 11.63 | 0.32 | exit signal |
| 2026-11-30T14:40 | Opening range 15m | sell | TECL | 11.58 | -0.09 | exit signal |
| 2026-11-30T14:40 | Opening range 15m | sell | QQQ | 11.65 | 0.13 | exit signal |
| 2026-11-30T14:40 | Opening range 15m | sell | PLTR | 11.55 | 0.02 | exit signal |
| 2026-11-30T14:40 | Opening range 15m | sell | AMD | 11.59 | -0.07 | exit signal |
| 2026-11-30T14:40 | Gap and go | sell | PLTR | 24.71 | 0.11 | stop-loss |
| 2026-11-30T14:35 | Max aggression: 5-day momentum | buy | SOXL | 79.58 | — | entry |
| 2026-11-30T14:35 | Max aggression: 5-day momentum | sell | LABU | 79.58 | 9.83 | target is flat |
| 2026-11-30T14:35 | Agent (rotation) | buy | UPRO | 7.98 | — | following ROC + volume |
| 2026-11-30T14:35 | Agent (rotation) | buy | SPY | 7.98 | — | entry |
| 2026-11-30T14:35 | Agent (rotation) | buy | MSTR | 7.98 | — | entry |
| 2026-11-30T14:35 | Agent (rotation) | buy | IWM | 7.98 | — | entry |
| 2026-11-30T14:35 | Agent (rotation) | sell | TSLA | 8.21 | 0.32 | selected signal exited |
| 2026-11-30T14:35 | Agent (rotation) | sell | PLTR | 5.41 | 0.16 | rebalance down |
| 2026-11-30T14:35 | Agent (rotation) | sell | AMZN | 8.06 | 0.20 | selected signal exited |
| 2026-11-30T14:35 | Day trade: Stocks in Play ORB | sell | TNA | 24.32 | 0.62 | target is flat |
| 2026-11-30T14:35 | Day trade: Stocks in Play ORB | sell | IWM | 23.99 | 0.29 | target is flat |
| 2026-11-30T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | TQQQ | 98.92 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 14:50:05.000142+00:00 -> 2026-11-30 15:00:05.000142+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
