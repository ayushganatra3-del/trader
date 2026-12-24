# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T16:45:05.000140+00:00 · 111768 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.79 (-23.21%)

Closed trades 371, win rate 40.4%, fees £9.14, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, PRLD 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-23)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 21.07 · VIX 15.68 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.2, PLTR 5.9, QQQ 5.6, META 5.2, AMD 4.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 24981 decisions in 2979 calls, $0.3201 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T16:45 | 3 / 7 / 20 | cash |  |
| Breezy | 2026-12-24T16:45 | 0 / 29 / 1 | cash |  |
| Boozy | 2026-12-24T16:45 | 3 / 22 / 5 | MSTR 66% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.82 | +18.38% | 14 |
| CCI reversion | AMZN | 2.71 | +2.19% | 10 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.33 | 20.33 | 0 | — | 8.18 | 2.65 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 2.74 | 0.58 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.03 | 4.03 | 315 | 36.5 | 13.90 | 3.92 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.57 | 3.57 | 91 | 45.1 | 18.35 | 2.47 | -13.58 | 70 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.97 | -0.40 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.23 | 2.23 | 0 | — | 0.89 | 0.32 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.37 | 0.37 | 39 | 28.2 | 4.69 | 1.21 | -3.67 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.50 | -0.50 | 0 | — | -2.88 | -0.50 | -10.89 | 1 |
| 12 | Agent (rotation) | meta | 97.11 | -2.89 | 401 | 36.4 | -0.48 | -0.02 | -9.40 | 251 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 96.97 | -3.03 | 249 | 35.7 | -4.51 | -3.67 | -7.14 | 39 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.51 | -4.49 | 62 | 27.4 | -8.37 | -0.98 | -27.00 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.49 | -4.51 | 0 | — | -5.05 | -0.86 | -14.03 | 1 |
| 16 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 17 | Squeeze breakout · 1h | breakout | 87.80 | -12.20 | 110 | 24.5 | -2.89 | -0.67 | -12.68 | 64 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 20 | Opening range 30m | breakout | 84.73 | -15.27 | 680 | 36.5 | -6.25 | -1.72 | -10.29 | 503 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -3.34 | -0.96 | -9.33 | 88 |
| 23 | Trend pullback · 1h | trend | 80.75 | -19.25 | 158 | 22.2 | -11.48 | -4.20 | -14.07 | 43 |
| 24 | Daily: Bullish score | daily | 80.59 | -19.41 | 28 | 21.4 | -9.78 | -2.47 | -15.17 | 18 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 80.24 | -19.76 | 3 | 0.0 | -5.23 | -0.34 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 76.89 | -23.11 | 305 | 29.5 | -25.11 | -4.10 | -33.13 | 205 |
| 27 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -15.78 | -3.28 | -20.89 | 201 |
| 28 | Opening range 15m | breakout | 73.99 | -26.01 | 881 | 34.3 | -15.30 | -4.06 | -18.78 | 653 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -21.54 | -3.80 | -22.82 | 124 |
| 30 | Keltner breakout · 1h | breakout | 71.98 | -28.02 | 212 | 28.8 | -25.45 | -5.58 | -29.96 | 163 |
| 31 | Volume breakout · 1h | breakout | 71.88 | -28.12 | 279 | 35.1 | -16.27 | -6.35 | -16.72 | 70 |
| 32 | ADX DI cross · 1h | trend | 70.80 | -29.20 | 372 | 21.8 | -29.63 | -4.50 | -36.04 | 303 |
| 33 | Bollinger breakout · 1h | breakout | 70.22 | -29.78 | 296 | 29.1 | -22.21 | -4.18 | -32.17 | 205 |
| 34 | Ichimoku · 1h | trend | 70.13 | -29.86 | 150 | 16.0 | -20.50 | -4.64 | -23.96 | 102 |
| 35 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.21 | -6.77 | -15.43 | 95 |
| 36 | Daily: Momentum burst | daily | 69.32 | -30.68 | 51 | 31.4 | -30.15 | -3.62 | -37.58 | 34 |
| 37 | Donchian 55/20 · 1h | breakout | 68.26 | -31.74 | 133 | 13.5 | -25.28 | -6.09 | -27.56 | 95 |
| 38 | Max aggression: 1-day momentum | meta | 67.24 | -32.76 | 49 | 30.6 | -18.25 | -0.21 | -55.29 | 35 |
| 39 | Supertrend · 1h | trend | 67.24 | -32.76 | 298 | 24.8 | -27.88 | -4.36 | -33.83 | 210 |
| 40 | RSI momentum · 1h | momentum | 66.35 | -33.65 | 270 | 18.9 | -27.10 | -4.76 | -34.58 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.56 | -34.44 | 259 | 23.6 | -25.03 | -4.61 | -32.33 | 186 |
| 42 | MACD zero-line · 1h | trend | 65.15 | -34.85 | 276 | 27.2 | -24.00 | -4.71 | -28.36 | 173 |
| 43 | Max aggression: 5-day momentum | meta | 64.17 | -35.83 | 38 | 34.2 | -51.71 | -1.71 | -67.08 | 24 |
| 44 | Hold BTC | benchmark | 63.81 | -36.19 | 7 | 14.3 | -39.23 | -3.79 | -49.76 | 1 |
| 45 | Stochastic reversion · 1h | reversion | 63.03 | -36.97 | 633 | 39.7 | -33.98 | -3.26 | -40.67 | 435 |
| 46 | EMA 20/50 cross · 1h | trend | 62.00 | -38.00 | 185 | 10.8 | -24.20 | -4.97 | -28.55 | 117 |
| 47 | Heikin-Ashi · 1h | trend | 61.54 | -38.46 | 793 | 26.0 | -34.65 | -5.10 | -39.65 | 612 |
| 48 | ROC + volume · 1h | momentum | 61.39 | -38.61 | 645 | 29.8 | -30.68 | -4.52 | -40.27 | 337 |
| 49 | Triple EMA stack · 1h | trend | 58.71 | -41.29 | 251 | 15.1 | -27.73 | -5.23 | -32.16 | 165 |
| 50 | EMA 9/21 cross · 1h | trend | 57.84 | -42.16 | 407 | 15.2 | -26.87 | -4.53 | -34.15 | 276 |
| 51 | OBV trend · 1h | momentum | 56.09 | -43.91 | 481 | 20.6 | -38.31 | -7.74 | -40.77 | 228 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.58 | -7.75 | -59.85 | 637 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.03 | -8.41 | -57.29 | 590 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -33.53 | -98.90 | 5413 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.83 | -24.04 | -83.43 | 1341 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -91.76 | -35.84 | -91.85 | 2242 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.75 | -23.16 | -89.03 | 1804 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.31 | -26.88 | -88.39 | 2147 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.73 | -22.62 | -82.80 | 1757 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.25 | -36.48 | -97.29 | 3228 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.51 | -38.51 | -95.51 | 3237 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.86 | -31.87 | -91.94 | 2258 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.00 | -26.90 | -77.05 | 1482 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -49.01 | -99.71 | 6010 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -45.49 | -5.93 | -52.97 | 487 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.42 | -26.49 | -90.49 | 2387 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.42 | -33.46 | -93.42 | 2962 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.73 | -53.44 | -99.73 | 5722 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.61 | -32.73 | -91.61 | 2088 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.98 | -23.41 | -53.98 | 667 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.83 | -24.13 | -84.09 | 1927 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.44 | -9.33 | -60.56 | 1135 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.95 | -43.35 | -95.95 | 3083 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -39.50 | -4.50 | -42.49 | 232 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.52 | -5.37 | -48.50 | 477 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.11 | -99.15 | 4884 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.55 | -18.63 | -67.75 | 1241 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.18 | -33.88 | -93.18 | 2643 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.98 | -3.67 | -40.87 | 414 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.64 | -3.80 | -42.55 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.21 | -26.65 | -81.47 | 1599 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -54.31 | -99.72 | 6157 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.42 | -27.81 | -92.45 | 2388 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.34 | -22.19 | -86.38 | 1909 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.53 | -27.75 | -91.60 | 2084 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -44.82 | -98.35 | 3895 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.69 | -39.30 | -90.74 | 2234 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.59 | -23.08 | -65.28 | 836 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.65 | -15.34 | -63.17 | 1098 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.67 | -16.46 | -86.77 | 1805 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -43.23 | -98.23 | 4241 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -99.36 | -99.90 | 7824 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.09 | -4.03 | -41.91 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.48 | -4.73 | -43.96 | 251 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-24T16:30 | Agent (rotation) | buy | GOOGL | 5.39 | — | entry |
| 2026-12-24T16:30 | Three white soldiers · 1h | buy | NVDA | 25.14 | — | entry signal |
| 2026-12-24T16:30 | Squeeze breakout · 1h | buy | GOOGL | 14.17 | — | entry signal |
| 2026-12-24T16:30 | Squeeze breakout · 1h | sell | SOL-USD | 7.07 | 0.10 | rebalance down |
| 2026-12-24T16:30 | Squeeze breakout · 1h | sell | ETH-USD | 7.09 | 0.10 | rebalance down |
| 2026-12-24T16:30 | Heikin-Ashi · 1h | buy | AMD | 1.58 | — | entry |
| 2026-12-24T16:30 | Heikin-Ashi · 1h | buy | AAPL | 2.68 | — | entry signal |
| 2026-12-24T16:30 | Heikin-Ashi · 1h | sell | TSLA | 4.26 | -0.01 | exit signal |
| 2026-12-24T16:20 | Day trade: Stocks in Play ORB | sell | SOXL | 24.27 | 0.10 | target is flat |
| 2026-12-24T16:20 | ROC + volume · 1h | buy | AAPL | 2.46 | — | entry |
| 2026-12-24T16:20 | ROC + volume · 1h | sell | MSFT | 2.56 | -0.00 | target is flat |
| 2026-12-24T15:30 | Agent (rotation) | buy | MSTR | 6.47 | — | entry |
| 2026-12-24T15:30 | Stochastic reversion · 1h | sell | MSFT | 15.69 | -0.01 | exit signal |
| 2026-12-24T15:30 | Stochastic reversion · 1h | sell | LABU | 15.98 | 0.30 | exit signal |
| 2026-12-24T15:30 | Volume breakout · 1h | buy | TQQQ | 10.21 | — | entry signal |
| 2026-12-24T15:30 | Volume breakout · 1h | buy | MSTR | 10.26 | — | entry signal |
| 2026-12-24T15:30 | Volume breakout · 1h | buy | ETHU | 10.26 | — | entry signal |
| 2026-12-24T15:30 | Volume breakout · 1h | buy | COIN | 10.26 | — | entry signal |
| 2026-12-24T15:30 | Volume breakout · 1h | buy | BITX | 10.26 | — | entry signal |
| 2026-12-24T15:30 | Volume breakout · 1h | sell | XRP-USD | 7.75 | 0.04 | rebalance down |
| 2026-12-24T15:30 | Volume breakout · 1h | sell | BTC-USD | 7.72 | 0.02 | rebalance down |
| 2026-12-24T15:30 | Squeeze breakout · 1h | buy | MSTR | 9.06 | — | entry signal |
| 2026-12-24T15:30 | Squeeze breakout · 1h | sell | XRP-USD | 4.62 | 0.17 | rebalance down |
| 2026-12-24T15:30 | Squeeze breakout · 1h | sell | BTC-USD | 4.45 | 0.12 | rebalance down |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | TQQQ | 4.17 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | TNA | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | SOL-USD | 4.24 | — | entry |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | QQQ | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | NVDA | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | MSTR | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | IWM | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | ETHU | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | COIN | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | BITX | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | sell | XRP-USD | 6.26 | 0.18 | rebalance down |
| 2026-12-24T15:30 | Keltner breakout · 1h | sell | MSFT | 5.93 | 0.08 | rebalance down |
| 2026-12-24T15:30 | Keltner breakout · 1h | sell | META | 5.97 | 0.12 | rebalance down |
| 2026-12-24T15:30 | Keltner breakout · 1h | sell | ETH-USD | 6.10 | 0.07 | rebalance down |
| 2026-12-24T15:30 | Keltner breakout · 1h | sell | BTC-USD | 6.18 | 0.12 | rebalance down |
| 2026-12-24T15:30 | Keltner breakout · 1h | sell | AMZN | 5.91 | 0.13 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
