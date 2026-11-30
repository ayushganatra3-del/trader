# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T16:50:05.000137+00:00 · 79314 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.26 (-25.74%)

Closed trades 258, win rate 34.9%, fees £6.99, max drawdown -26.08%.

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

Today: 20721 decisions in 2589 calls, $0.2677 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T16:50 | 2 / 10 / 18 | cash |  |
| Breezy | 2026-11-30T16:50 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-11-30T16:50 | 4 / 24 / 2 | MSTR 64% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.02 | 16.02 | 0 | — | 14.65 | 4.87 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.56 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.91 | 4.91 | 0 | — | 6.30 | 1.72 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.24 | -0.76 | 231 | 32.0 | 1.76 | 0.64 | -7.46 | 214 |
| 8 | Copy: Insider buying | copy | 98.81 | -1.19 | 67 | 43.3 | 6.31 | 1.29 | -14.79 | 64 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.66 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.08 | -2.92 | 0 | — | -2.49 | -0.40 | -12.24 | 1 |
| 11 | Agent (rotation) | meta | 96.69 | -3.31 | 242 | 29.8 | 3.94 | 1.30 | -4.98 | 162 |
| 12 | Hold SPY | benchmark | 96.58 | -3.42 | 0 | — | -4.26 | -1.01 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 95.85 | -4.15 | 26 | 19.2 | -3.15 | -2.33 | -6.39 | 25 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.11 | -2.58 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.51 | -2.72 | -3.52 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.27 | -7.73 | 0 | — | -9.81 | -2.03 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.32 | -9.68 | 118 | 23.7 | -4.58 | -3.81 | -6.75 | 16 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.41 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.58 | -11.42 | 507 | 34.9 | -5.68 | -1.65 | -12.94 | 537 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.42 | -2.65 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.25 | -16.75 | 20 | 20.0 | -14.92 | -3.30 | -19.56 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.71 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -17.77 | -6.62 | -17.81 | 69 |
| 25 | Opening range 15m | breakout | 80.31 | -19.70 | 636 | 32.7 | -15.12 | -4.12 | -22.04 | 661 |
| 26 | Max aggression: 5-day momentum | meta | 80.02 | -19.98 | 28 | 39.3 | -49.11 | -2.28 | -67.33 | 22 |
| 27 | Parabolic SAR · 1h | trend | 76.79 | -23.21 | 223 | 26.9 | -29.60 | -7.31 | -31.08 | 186 |
| 28 | Volume breakout · 1h | breakout | 76.76 | -23.24 | 183 | 30.1 | -21.31 | -9.18 | -21.83 | 65 |
| 29 | Connors RSI(2) · 1h | reversion | 75.57 | -24.43 | 253 | 39.1 | -15.10 | -6.75 | -15.40 | 59 |
| 30 | Agent (aggressive) | meta | 75.34 | -24.66 | 117 | 32.5 | -14.17 | -4.02 | -14.28 | 85 |
| 31 | Agent | meta | 74.26 | -25.74 | 258 | 34.9 | -26.94 | -6.07 | -26.94 | 190 |
| 32 | Keltner breakout · 1h | breakout | 73.10 | -26.90 | 147 | 23.8 | -26.79 | -6.80 | -27.43 | 154 |
| 33 | Donchian 55/20 · 1h | breakout | 72.83 | -27.16 | 93 | 12.9 | -29.18 | -7.72 | -29.20 | 77 |
| 34 | Max aggression: 1-day momentum | meta | 72.27 | -27.73 | 35 | 28.6 | -51.24 | -2.98 | -63.62 | 36 |
| 35 | Ichimoku · 1h | trend | 72.17 | -27.83 | 121 | 14.9 | -27.64 | -6.96 | -28.66 | 97 |
| 36 | Daily: Momentum burst | daily | 71.54 | -28.46 | 31 | 16.1 | -31.73 | -4.30 | -35.32 | 25 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 71.42 | -28.58 | 3 | 0.0 | -21.06 | -2.44 | -33.66 | 1 |
| 38 | ADX DI cross · 1h | trend | 71.29 | -28.71 | 276 | 19.6 | -36.68 | -6.81 | -38.59 | 284 |
| 39 | Supertrend · 1h | trend | 68.47 | -31.53 | 225 | 18.7 | -35.15 | -6.57 | -39.19 | 220 |
| 40 | Hold BTC | benchmark | 68.31 | -31.69 | 3 | 0.0 | -29.51 | -5.18 | -36.10 | 1 |
| 41 | Stochastic reversion · 1h | reversion | 68.15 | -31.85 | 428 | 40.2 | -32.05 | -3.29 | -43.10 | 417 |
| 42 | Bollinger breakout · 1h | breakout | 67.59 | -32.41 | 221 | 23.1 | -32.38 | -8.75 | -32.56 | 203 |
| 43 | OBV trend · 1h | momentum | 65.21 | -34.79 | 342 | 19.3 | -36.30 | -8.93 | -37.39 | 204 |
| 44 | MACD zero-line · 1h | trend | 65.12 | -34.88 | 206 | 16.5 | -31.53 | -8.21 | -33.47 | 186 |
| 45 | RSI momentum · 1h | momentum | 63.89 | -36.11 | 208 | 15.4 | -39.57 | -8.49 | -40.99 | 190 |
| 46 | EMA 20/50 cross · 1h | trend | 63.36 | -36.64 | 137 | 8.8 | -35.71 | -10.04 | -36.51 | 112 |
| 47 | Donchian 20/10 · 1h | breakout | 63.11 | -36.89 | 188 | 17.0 | -37.98 | -8.21 | -40.48 | 199 |
| 48 | Triple EMA stack · 1h | trend | 63.03 | -36.97 | 181 | 14.9 | -37.87 | -9.34 | -39.35 | 150 |
| 49 | MFI reversion · 1h | reversion | 62.59 | -37.41 | 535 | 34.2 | -37.17 | -5.75 | -39.13 | 187 |
| 50 | ROC + volume · 1h | momentum | 62.12 | -37.88 | 477 | 26.8 | -38.47 | -7.27 | -40.03 | 336 |
| 51 | Heikin-Ashi · 1h | trend | 62.06 | -37.94 | 587 | 22.8 | -43.90 | -8.22 | -47.23 | 621 |
| 52 | EMA 9/21 cross · 1h | trend | 59.21 | -40.79 | 322 | 12.7 | -42.10 | -9.28 | -44.90 | 298 |
| 53 | MACD cross · 1h | trend | 58.89 | -41.11 | 503 | 20.9 | -49.73 | -9.30 | -52.85 | 497 |
| 54 | Agent (ML meta-label) | meta | 55.12 | -44.88 | 2081 | 25.5 | -23.26 | -3.20 | -26.93 | 324 |
| 55 | CCI reversion · 1h | reversion | 54.28 | -45.72 | 485 | 39.2 | -49.97 | -7.82 | -54.73 | 488 |
| 56 | VWAP momentum · 1h | momentum | 52.53 | -47.47 | 1144 | 22.0 | -56.87 | -11.47 | -58.52 | 1159 |
| 57 | Bollinger reversion · 1h | reversion | 51.66 | -48.34 | 419 | 36.3 | -39.82 | -4.79 | -45.08 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.92 | -9.19 | -57.69 | 684 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.74 | -8.81 | -59.40 | 582 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -39.43 | -98.92 | 5283 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.77 | -30.80 | -82.78 | 1370 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.57 | -41.62 | -93.57 | 2357 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.41 | -28.33 | -89.41 | 1832 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.75 | -32.09 | -89.96 | 2173 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.39 | -24.38 | -87.45 | 1883 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.01 | -45.16 | -98.01 | 3314 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.50 | -45.15 | -96.51 | 3323 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.80 | -32.54 | -92.83 | 2068 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.78 | -31.77 | -81.28 | 1522 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -55.06 | -99.67 | 6148 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.00 | -33.14 | -92.11 | 2431 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.24 | -34.53 | -94.25 | 3099 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -60.85 | -99.79 | 5970 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.85 | -40.81 | -92.85 | 2186 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.82 | -18.26 | -49.82 | 646 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.17 | -22.20 | -77.43 | 1605 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.21 | -47.12 | -97.22 | 3168 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -55.80 | -99.03 | 4996 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.83 | -22.61 | -69.12 | 1194 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.04 | -40.45 | -94.14 | 2615 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.42 | -5.57 | -51.71 | 282 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.48 | -29.32 | -82.94 | 1618 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -64.70 | -99.71 | 6351 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.56 | -30.79 | -91.56 | 2445 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.47 | -20.23 | -83.54 | 1960 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.69 | -32.95 | -91.70 | 2116 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.08 | -46.18 | -98.09 | 3953 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.45 | -43.07 | -89.45 | 2155 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.78 | -27.46 | -67.05 | 766 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -70.45 | -23.82 | -71.12 | 1140 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.42 | -19.12 | -84.44 | 1799 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.88 | -46.85 | -97.89 | 4282 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -92.88 | -99.93 | 8135 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.30 | -5.90 | -52.23 | 288 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-11-30T16:30 | OBV trend · 1h | sell | AAPL | 10.88 | 0.02 | exit signal |
| 2026-11-30T16:30 | VWAP momentum · 1h | buy | TQQQ | 6.84 | — | entry signal |
| 2026-11-30T16:30 | VWAP momentum · 1h | buy | TECL | 8.76 | — | entry signal |
| 2026-11-30T16:30 | VWAP momentum · 1h | buy | SOXL | 8.76 | — | entry signal |
| 2026-11-30T16:30 | VWAP momentum · 1h | buy | QQQ | 8.76 | — | entry signal |
| 2026-11-30T16:30 | VWAP momentum · 1h | buy | NVDA | 8.76 | — | entry signal |
| 2026-11-30T16:30 | VWAP momentum · 1h | sell | PLTR | 13.10 | 0.16 | exit signal |
| 2026-11-30T16:30 | VWAP momentum · 1h | sell | MSFT | 13.13 | -0.08 | exit signal |
| 2026-11-30T16:30 | VWAP momentum · 1h | sell | AMZN | 13.11 | 0.09 | exit signal |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | buy | UPRO | 3.34 | — | rebalance up |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | buy | TSLA | 3.29 | — | rebalance up |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | buy | TQQQ | 3.23 | — | rebalance up |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | buy | TECL | 3.18 | — | rebalance up |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | buy | SPY | 3.40 | — | rebalance up |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | buy | QQQ | 3.36 | — | rebalance up |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | buy | GOOGL | 6.21 | — | entry signal |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | buy | AMD | 3.30 | — | rebalance up |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | sell | TNA | 2.80 | 0.04 | exit signal |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | sell | PLTR | 2.85 | 0.09 | exit signal |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | sell | META | 2.78 | 0.02 | exit signal |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | sell | LABU | 2.76 | 0.00 | exit signal |
| 2026-11-30T16:30 | Heikin-Ashi · 1h | sell | IWM | 2.79 | 0.03 | exit signal |
| 2026-11-30T16:30 | MACD zero-line · 1h | buy | GOOGL | 1.34 | — | entry signal |
| 2026-11-30T16:30 | MACD zero-line · 1h | buy | AMZN | 6.52 | — | entry signal |
| 2026-11-30T16:30 | MACD zero-line · 1h | sell | UPRO | 3.49 | 0.07 | rebalance down |
| 2026-11-30T16:30 | MACD zero-line · 1h | sell | IWM | 4.37 | 0.08 | rebalance down |
| 2026-11-30T16:30 | MACD cross · 1h | buy | AMZN | 2.95 | — | entry |
| 2026-11-30T16:30 | MACD cross · 1h | sell | ETHU | 3.84 | -0.12 | exit signal |
| 2026-11-30T16:30 | EMA 20/50 cross · 1h | buy | TNA | 8.34 | — | entry signal |
| 2026-11-30T16:30 | Opening range 30m | buy | TQQQ | 13.29 | — | rebalance up |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 16:50:05.000137+00:00 -> 2026-11-30 17:00:05.000137+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
