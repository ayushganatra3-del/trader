# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T17:21:05.000148+00:00 · 79343 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.32 (-25.68%)

Closed trades 258, win rate 34.9%, fees £7.00, max drawdown -26.09%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| TNA | 14.91 | +0.06 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-11-30 | SHMD 12%, PLTR 12%, COHR 12%, KNOP 12%, BORR 12%, BH 12%, PAM 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-27)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 23.81 · last follow-through day 2026-11-11

Best bullish scores: AAPL 6.6, TSLA 6.2, SQQQ 6.0, LABU 3.9, META 3.7, PLTR 2.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 23307 decisions in 2676 calls, $0.2978 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T17:21 | 2 / 14 / 14 | cash |  |
| Breezy | 2026-11-30T17:21 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-11-30T17:21 | 4 / 24 / 2 | ETHU 72% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 24.21 | 3.62 | -5.42 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.12 | 16.12 | 0 | — | 14.82 | 4.93 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.57 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.13 | 5.13 | 0 | — | 6.54 | 1.94 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Copy: Insider buying | copy | 99.49 | -0.51 | 67 | 43.3 | 7.01 | 1.41 | -14.79 | 64 |
| 8 | Gap and go | momentum | 99.40 | -0.60 | 231 | 32.0 | 1.85 | 0.67 | -7.46 | 215 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.67 | -17.64 | 43 |
| 10 | Agent (rotation) | meta | 97.02 | -2.98 | 242 | 29.8 | 4.29 | 1.41 | -4.98 | 162 |
| 11 | Copy: Hedge-fund gurus (GURU) | copy | 97.02 | -2.98 | 0 | — | -2.56 | -0.42 | -12.24 | 1 |
| 12 | Hold SPY | benchmark | 96.87 | -3.13 | 0 | — | -4.12 | -0.98 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 96.15 | -3.85 | 26 | 19.2 | -2.82 | -2.13 | -6.39 | 25 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.07 | -2.74 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.52 | -2.75 | -3.53 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.04 | -7.96 | 0 | — | -10.03 | -2.10 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.69 | -9.31 | 118 | 23.7 | -4.19 | -3.45 | -6.75 | 16 |
| 18 | Opening range 30m | breakout | 89.67 | -10.33 | 507 | 34.9 | -4.52 | -1.27 | -12.94 | 540 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.47 | -11.13 | 22 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.31 | -2.81 | -20.94 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 22 | Daily: Bullish score | daily | 83.11 | -16.89 | 20 | 20.0 | -15.09 | -3.50 | -19.62 | 16 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.73 | -20.49 | 151 |
| 24 | Max aggression: 5-day momentum | meta | 81.77 | -18.23 | 28 | 39.3 | -48.00 | -2.19 | -67.33 | 22 |
| 25 | Opening range 15m | breakout | 81.31 | -18.70 | 636 | 32.7 | -14.06 | -3.77 | -22.04 | 664 |
| 26 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.95 | -6.41 | -17.91 | 66 |
| 27 | Parabolic SAR · 1h | trend | 77.31 | -22.69 | 223 | 26.9 | -29.22 | -7.23 | -30.67 | 184 |
| 28 | Volume breakout · 1h | breakout | 76.99 | -23.01 | 183 | 30.1 | -19.20 | -8.60 | -20.17 | 61 |
| 29 | Agent (aggressive) | meta | 75.49 | -24.51 | 117 | 32.5 | -13.72 | -3.91 | -14.14 | 82 |
| 30 | Connors RSI(2) · 1h | reversion | 75.29 | -24.71 | 253 | 39.1 | -15.42 | -6.93 | -15.43 | 59 |
| 31 | Agent | meta | 74.32 | -25.68 | 258 | 34.9 | -26.55 | -6.01 | -26.79 | 186 |
| 32 | Max aggression: 1-day momentum | meta | 73.84 | -26.16 | 35 | 28.6 | -50.17 | -2.85 | -63.62 | 36 |
| 33 | Keltner breakout · 1h | breakout | 73.62 | -26.39 | 147 | 23.8 | -24.66 | -6.29 | -26.32 | 150 |
| 34 | Donchian 55/20 · 1h | breakout | 73.27 | -26.73 | 93 | 12.9 | -28.75 | -7.65 | -29.22 | 77 |
| 35 | Ichimoku · 1h | trend | 72.60 | -27.40 | 121 | 14.9 | -27.22 | -6.87 | -28.66 | 97 |
| 36 | ADX DI cross · 1h | trend | 71.87 | -28.13 | 276 | 19.6 | -36.22 | -6.72 | -38.85 | 284 |
| 37 | Daily: Momentum burst | daily | 71.76 | -28.24 | 31 | 16.1 | -31.53 | -4.30 | -35.32 | 25 |
| 38 | Copy: Cathie Wood (ARKK) | copy | 71.71 | -28.29 | 3 | 0.0 | -20.84 | -2.45 | -33.66 | 1 |
| 39 | Supertrend · 1h | trend | 68.93 | -31.07 | 225 | 18.7 | -34.59 | -6.46 | -39.19 | 220 |
| 40 | Hold BTC | benchmark | 68.85 | -31.15 | 3 | 0.0 | -29.35 | -5.20 | -36.10 | 1 |
| 41 | Stochastic reversion · 1h | reversion | 68.37 | -31.63 | 428 | 40.2 | -31.81 | -3.28 | -43.08 | 418 |
| 42 | Bollinger breakout · 1h | breakout | 67.96 | -32.04 | 221 | 23.1 | -31.01 | -8.37 | -32.54 | 200 |
| 43 | OBV trend · 1h | momentum | 65.63 | -34.37 | 342 | 19.3 | -35.95 | -8.92 | -37.42 | 205 |
| 44 | MACD zero-line · 1h | trend | 65.55 | -34.45 | 206 | 16.5 | -31.02 | -8.08 | -33.47 | 186 |
| 45 | RSI momentum · 1h | momentum | 64.38 | -35.62 | 208 | 15.4 | -39.15 | -8.43 | -40.90 | 189 |
| 46 | EMA 20/50 cross · 1h | trend | 63.54 | -36.46 | 137 | 8.8 | -35.44 | -10.15 | -36.42 | 110 |
| 47 | Donchian 20/10 · 1h | breakout | 63.51 | -36.49 | 188 | 17.0 | -35.90 | -7.74 | -39.80 | 194 |
| 48 | Triple EMA stack · 1h | trend | 63.35 | -36.65 | 181 | 14.9 | -37.59 | -9.36 | -39.35 | 150 |
| 49 | MFI reversion · 1h | reversion | 63.33 | -36.67 | 536 | 34.1 | -36.40 | -5.67 | -39.07 | 188 |
| 50 | ROC + volume · 1h | momentum | 62.72 | -37.28 | 477 | 26.8 | -37.18 | -7.08 | -39.24 | 334 |
| 51 | Heikin-Ashi · 1h | trend | 62.53 | -37.47 | 587 | 22.8 | -43.40 | -8.10 | -47.23 | 621 |
| 52 | EMA 9/21 cross · 1h | trend | 59.65 | -40.35 | 322 | 12.7 | -41.58 | -9.14 | -44.90 | 298 |
| 53 | MACD cross · 1h | trend | 59.39 | -40.61 | 503 | 20.9 | -49.28 | -9.22 | -52.85 | 497 |
| 54 | Agent (ML meta-label) | meta | 55.18 | -44.82 | 2082 | 25.5 | -24.64 | -3.41 | -28.26 | 329 |
| 55 | CCI reversion · 1h | reversion | 54.67 | -45.33 | 485 | 39.2 | -49.61 | -7.78 | -54.73 | 489 |
| 56 | VWAP momentum · 1h | momentum | 53.17 | -46.83 | 1144 | 22.0 | -56.06 | -11.25 | -58.50 | 1157 |
| 57 | Bollinger reversion · 1h | reversion | 51.95 | -48.05 | 419 | 36.3 | -39.42 | -4.77 | -45.02 | 429 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.65 | -9.22 | -57.71 | 678 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.36 | -8.77 | -59.40 | 582 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -40.35 | -98.93 | 5297 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.82 | -31.69 | -82.83 | 1375 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.50 | -42.20 | -93.53 | 2359 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.35 | -28.95 | -89.42 | 1834 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.75 | -32.27 | -90.04 | 2180 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.27 | -24.78 | -87.39 | 1888 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.01 | -46.10 | -98.01 | 3325 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.47 | -45.13 | -96.51 | 3327 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.61 | -32.32 | -92.66 | 2064 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.66 | -31.63 | -81.30 | 1522 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -57.42 | -99.67 | 6145 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.95 | -33.02 | -92.15 | 2423 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.17 | -35.84 | -94.19 | 3098 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.10 | -99.79 | 5983 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.83 | -41.99 | -92.86 | 2191 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.77 | -18.50 | -49.82 | 647 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.73 | -21.84 | -77.32 | 1601 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.20 | -48.04 | -97.24 | 3177 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -58.95 | -99.03 | 4998 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.76 | -22.82 | -69.09 | 1188 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.98 | -40.57 | -94.11 | 2606 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -5.56 | -51.66 | 282 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.36 | -29.14 | -82.95 | 1614 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -67.99 | -99.71 | 6352 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.51 | -31.57 | -91.56 | 2443 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.37 | -20.40 | -83.54 | 1950 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.69 | -33.84 | -91.74 | 2123 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.07 | -48.35 | -98.09 | 3956 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.42 | -43.26 | -89.47 | 2156 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.66 | -27.78 | -66.88 | 767 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -70.29 | -23.69 | -71.19 | 1138 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.29 | -19.28 | -84.45 | 1801 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.87 | -48.81 | -97.89 | 4282 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -104.67 | -99.93 | 8154 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.49 | -6.00 | -52.18 | 286 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T17:15 | Opening range 30m | buy | TQQQ | 11.93 | — | entry signal |
| 2026-11-30T17:15 | Opening range 30m | buy | QQQ | 14.95 | — | entry signal |
| 2026-11-30T17:15 | Opening range 30m | sell | TECL | 7.47 | 0.03 | rebalance down |
| 2026-11-30T17:15 | Opening range 30m | sell | SOXL | 7.64 | 0.09 | rebalance down |
| 2026-11-30T17:15 | Opening range 30m | sell | NVDA | 7.40 | 0.05 | rebalance down |
| 2026-11-30T17:15 | Opening range 15m | buy | TQQQ | 13.55 | — | entry signal |
| 2026-11-30T17:15 | Opening range 15m | buy | QQQ | 13.56 | — | entry signal |
| 2026-11-30T17:15 | Opening range 15m | sell | TECL | 6.83 | 0.05 | rebalance down |
| 2026-11-30T17:15 | Opening range 15m | sell | SOXL | 7.05 | 0.12 | rebalance down |
| 2026-11-30T17:15 | Opening range 15m | sell | NVDA | 6.59 | 0.04 | rebalance down |
| 2026-11-30T17:15 | Opening range 15m | sell | GOOGL | 6.64 | 0.12 | rebalance down |
| 2026-11-30T17:10 | MFI reversion · 1h | buy | BTC-USD | 6.51 | — | entry |
| 2026-11-30T17:10 | MFI reversion · 1h | sell | MSTR | 3.17 | 0.03 | rebalance down |
| 2026-11-30T17:05 | MFI reversion · 1h | buy | MSTR | 3.20 | — | rebalance up |
| 2026-11-30T17:05 | MFI reversion · 1h | sell | BTC-USD | 6.53 | -0.04 | target is flat |
| 2026-11-30T17:00 | Agent (ML meta-label) | sell | SOXL | 13.84 | 0.06 | selected signal exited |
| 2026-11-30T17:00 | MFI reversion · 1h | buy | BTC-USD | 6.57 | — | entry signal |
| 2026-11-30T17:00 | MFI reversion · 1h | sell | MSTR | 3.31 | 0.04 | rebalance down |
| 2026-11-30T17:00 | MFI reversion · 1h | sell | AMZN | 3.26 | 0.08 | rebalance down |
| 2026-11-30T17:00 | CCI reversion · 1h | buy | SOL-USD | 13.52 | — | entry signal |
| 2026-11-30T17:00 | Stochastic reversion · 1h | buy | XRP-USD | 5.53 | — | entry signal |
| 2026-11-30T17:00 | Stochastic reversion · 1h | sell | SQQQ | 5.53 | -0.06 | rebalance down |
| 2026-11-30T17:00 | Bollinger reversion · 1h | buy | XRP-USD | 12.93 | — | entry signal |
| 2026-11-30T16:55 | Agent (ML meta-label) | buy | SOXL | 13.78 | — | entry |
| 2026-11-30T16:55 | Agent (aggressive) | buy | TNA | 37.67 | — | following Triple EMA stack |
| 2026-11-30T16:55 | Agent | buy | TNA | 14.85 | — | following Triple EMA stack |
| 2026-11-30T16:55 | ROC + volume · 1h | buy | AAPL | 3.25 | — | entry |
| 2026-11-30T16:55 | ROC + volume · 1h | sell | SOXL | 3.25 | 0.53 | rebalance down |
| 2026-11-30T16:55 | Opening range 30m | buy | NVDA | 22.20 | — | entry signal |
| 2026-11-30T16:55 | Opening range 15m | buy | NVDA | 20.02 | — | entry signal |
| 2026-11-30T16:45 | Bollinger breakout · 1h | sell | AAPL | 9.58 | -0.11 | stop-loss |
| 2026-11-30T16:40 | Agent (aggressive) | sell | TNA | 37.51 | -0.32 | selected signal exited |
| 2026-11-30T16:40 | Agent | sell | TNA | 14.75 | -0.13 | selected signal exited |
| 2026-11-30T16:40 | Opening range 30m | sell | TQQQ | 22.08 | -0.17 | exit signal |
| 2026-11-30T16:40 | Opening range 15m | sell | TQQQ | 20.02 | -0.21 | exit signal |
| 2026-11-30T16:40 | Gap and go | sell | TQQQ | 24.66 | -0.23 | exit signal |
| 2026-11-30T16:40 | Gap and go | sell | TECL | 24.58 | -0.31 | exit signal |
| 2026-11-30T16:35 | Agent (ML meta-label) | sell | SOXL | 13.79 | 0.01 | selected signal exited |
| 2026-11-30T16:30 | Agent (ML meta-label) | buy | SOXL | 13.78 | — | entry |
| 2026-11-30T16:30 | Bollinger reversion · 1h | buy | ETHU | 12.92 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 17:21:05.000148+00:00 -> 2026-11-30 17:31:05.000148+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
