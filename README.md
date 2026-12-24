# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T16:15:05.000129+00:00 · 111738 ticks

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

Today: 22275 decisions in 2889 calls, $0.2886 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T16:15 | 8 / 18 / 4 | MSTR 15%, GOOGL 14% |  |
| Breezy | 2026-12-24T16:15 | 0 / 29 / 1 | cash |  |
| Boozy | 2026-12-24T16:15 | 6 / 23 / 1 | MSTR 79% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.31 | 20.31 | 0 | — | 8.21 | 2.68 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 2.74 | 0.58 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.06 | 4.06 | 315 | 36.5 | 13.95 | 3.93 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.26 | 3.25 | 91 | 45.1 | 17.97 | 2.43 | -13.58 | 70 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.05 | -0.40 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.34 | 1.34 | 0 | — | 0.60 | 0.27 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.51 | -0.49 | 0 | — | -2.77 | -0.48 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 97.18 | -2.82 | 248 | 35.5 | -4.15 | -3.30 | -7.14 | 40 |
| 13 | Agent (rotation) | meta | 97.10 | -2.90 | 401 | 36.4 | -0.42 | -0.00 | -9.40 | 250 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 96.00 | -4.00 | 62 | 27.4 | -7.81 | -0.89 | -27.00 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.36 | -4.64 | 0 | — | -5.09 | -0.87 | -14.03 | 1 |
| 16 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 17 | Squeeze breakout · 1h | breakout | 87.90 | -12.10 | 110 | 24.5 | -2.79 | -0.64 | -12.44 | 63 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 20 | Opening range 30m | breakout | 84.77 | -15.23 | 680 | 36.5 | -6.12 | -1.68 | -10.29 | 503 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -2.71 | -0.77 | -8.74 | 89 |
| 23 | Trend pullback · 1h | trend | 80.85 | -19.15 | 158 | 22.2 | -11.73 | -4.25 | -14.50 | 44 |
| 24 | Daily: Bullish score | daily | 80.63 | -19.37 | 28 | 21.4 | -9.63 | -2.43 | -15.17 | 18 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.84 | -20.16 | 3 | 0.0 | -5.68 | -0.38 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 77.00 | -23.00 | 305 | 29.5 | -25.20 | -4.10 | -33.35 | 206 |
| 27 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -16.14 | -3.36 | -20.82 | 198 |
| 28 | Opening range 15m | breakout | 74.15 | -25.85 | 881 | 34.3 | -15.08 | -3.99 | -18.78 | 653 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -21.54 | -3.80 | -22.82 | 124 |
| 30 | Keltner breakout · 1h | breakout | 72.01 | -27.98 | 212 | 28.8 | -25.77 | -5.56 | -30.58 | 164 |
| 31 | Volume breakout · 1h | breakout | 71.86 | -28.14 | 279 | 35.1 | -16.14 | -6.28 | -16.74 | 69 |
| 32 | ADX DI cross · 1h | trend | 70.82 | -29.18 | 372 | 21.8 | -29.10 | -4.60 | -35.69 | 299 |
| 33 | Ichimoku · 1h | trend | 70.27 | -29.73 | 150 | 16.0 | -20.25 | -4.54 | -23.96 | 102 |
| 34 | Bollinger breakout · 1h | breakout | 70.23 | -29.77 | 296 | 29.1 | -21.62 | -4.05 | -31.72 | 206 |
| 35 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.21 | -6.77 | -15.43 | 95 |
| 36 | Daily: Momentum burst | daily | 69.29 | -30.71 | 51 | 31.4 | -29.82 | -3.61 | -37.58 | 34 |
| 37 | Donchian 55/20 · 1h | breakout | 68.34 | -31.66 | 133 | 13.5 | -25.17 | -6.05 | -27.56 | 95 |
| 38 | Max aggression: 1-day momentum | meta | 67.40 | -32.60 | 49 | 30.6 | -17.99 | -0.19 | -55.29 | 35 |
| 39 | Supertrend · 1h | trend | 67.27 | -32.73 | 298 | 24.8 | -27.40 | -4.27 | -33.49 | 209 |
| 40 | RSI momentum · 1h | momentum | 66.40 | -33.60 | 270 | 18.9 | -26.95 | -4.71 | -34.57 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.57 | -34.43 | 259 | 23.6 | -24.38 | -4.46 | -31.85 | 186 |
| 42 | MACD zero-line · 1h | trend | 65.25 | -34.76 | 276 | 27.2 | -23.40 | -4.56 | -27.91 | 174 |
| 43 | Max aggression: 5-day momentum | meta | 64.09 | -35.91 | 38 | 34.2 | -51.73 | -1.71 | -67.08 | 24 |
| 44 | Hold BTC | benchmark | 63.76 | -36.24 | 7 | 14.3 | -39.35 | -3.79 | -49.87 | 1 |
| 45 | Stochastic reversion · 1h | reversion | 62.91 | -37.09 | 633 | 39.7 | -33.59 | -3.19 | -40.22 | 435 |
| 46 | EMA 20/50 cross · 1h | trend | 62.05 | -37.95 | 185 | 10.8 | -24.10 | -4.89 | -28.56 | 118 |
| 47 | Heikin-Ashi · 1h | trend | 61.65 | -38.35 | 792 | 26.0 | -34.30 | -4.94 | -39.48 | 616 |
| 48 | ROC + volume · 1h | momentum | 61.49 | -38.51 | 644 | 29.8 | -30.75 | -4.51 | -40.47 | 337 |
| 49 | Triple EMA stack · 1h | trend | 58.79 | -41.21 | 251 | 15.1 | -26.51 | -4.99 | -31.18 | 162 |
| 50 | EMA 9/21 cross · 1h | trend | 57.85 | -42.15 | 407 | 15.2 | -27.11 | -4.50 | -34.47 | 276 |
| 51 | OBV trend · 1h | momentum | 56.15 | -43.85 | 481 | 20.6 | -38.07 | -7.65 | -40.65 | 228 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.94 | -7.77 | -60.30 | 634 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.67 | -8.34 | -56.95 | 588 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -33.41 | -98.90 | 5413 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.61 | -23.90 | -83.25 | 1344 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -91.72 | -35.71 | -91.84 | 2243 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.72 | -23.09 | -89.03 | 1804 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.18 | -26.68 | -88.32 | 2152 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.61 | -22.59 | -82.76 | 1755 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.25 | -36.33 | -97.29 | 3232 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.44 | -38.15 | -95.47 | 3235 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.78 | -31.68 | -91.89 | 2246 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.37 | -26.21 | -76.50 | 1487 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -49.05 | -99.71 | 6010 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -45.28 | -5.87 | -52.88 | 487 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.39 | -26.42 | -90.49 | 2387 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.41 | -33.38 | -93.42 | 2952 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.73 | -53.39 | -99.73 | 5726 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.60 | -32.74 | -91.60 | 2090 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.03 | -23.40 | -54.06 | 667 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.67 | -23.91 | -84.07 | 1929 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.31 | -9.28 | -60.51 | 1135 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.94 | -43.26 | -95.95 | 3081 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.40 | -3.70 | -36.22 | 213 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.24 | -5.32 | -48.45 | 478 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.18 | -99.15 | 4888 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.51 | -18.59 | -67.77 | 1241 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.15 | -33.79 | -93.19 | 2642 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.05 | -3.68 | -40.87 | 413 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.58 | -3.79 | -42.49 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.13 | -26.57 | -81.46 | 1598 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -54.26 | -99.72 | 6160 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.34 | -27.71 | -92.36 | 2397 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.32 | -22.27 | -86.35 | 1909 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.52 | -27.70 | -91.61 | 2073 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -44.86 | -98.35 | 3893 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.67 | -39.31 | -90.72 | 2235 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.52 | -23.01 | -65.28 | 834 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.64 | -15.27 | -63.25 | 1102 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.56 | -16.47 | -86.69 | 1804 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.22 | -43.26 | -98.23 | 4248 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -98.38 | -99.90 | 7810 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.06 | -4.02 | -41.91 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.19 | -5.07 | -45.40 | 251 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-24T15:30 | Keltner breakout · 1h | sell | AAPL | 5.99 | 0.04 | rebalance down |
| 2026-12-24T15:30 | Bollinger breakout · 1h | buy | UPRO | 3.82 | — | entry signal |
| 2026-12-24T15:30 | Bollinger breakout · 1h | buy | TNA | 3.91 | — | entry signal |
| 2026-12-24T15:30 | Bollinger breakout · 1h | buy | SPY | 3.91 | — | entry signal |
| 2026-12-24T15:30 | Bollinger breakout · 1h | buy | QQQ | 3.91 | — | entry signal |
| 2026-12-24T15:30 | Bollinger breakout · 1h | buy | MSTR | 3.91 | — | entry signal |
| 2026-12-24T15:30 | Bollinger breakout · 1h | buy | MSFT | 3.91 | — | entry signal |
| 2026-12-24T15:30 | Bollinger breakout · 1h | buy | META | 3.91 | — | entry signal |
| 2026-12-24T15:30 | Bollinger breakout · 1h | buy | IWM | 3.91 | — | entry signal |
| 2026-12-24T15:30 | Bollinger breakout · 1h | buy | GOOGL | 3.91 | — | entry signal |
| 2026-12-24T15:30 | Bollinger breakout · 1h | buy | ETHU | 3.91 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
