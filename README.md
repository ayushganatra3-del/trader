# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T14:45:05.000158+00:00 · 111650 ticks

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

Today: 14268 decisions in 2625 calls, $0.1954 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T14:45 | 6 / 14 / 10 | cash |  |
| Breezy | 2026-12-24T14:45 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-24T14:45 | 4 / 22 / 4 | COIN 72% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.68 | 20.68 | 0 | — | 7.73 | 2.72 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 2.74 | 0.58 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.67 | 3.67 | 91 | 45.1 | 18.50 | 2.49 | -13.58 | 70 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.98 | -0.40 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.96 | 2.96 | 312 | 35.9 | 12.50 | 3.58 | -4.07 | 219 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.51 | 1.51 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.48 | -0.52 | 0 | — | -3.20 | -0.53 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.77 | -3.23 | 248 | 35.5 | -4.66 | -3.81 | -7.14 | 39 |
| 13 | Agent (rotation) | meta | 96.07 | -3.93 | 398 | 35.9 | -1.61 | -0.33 | -9.40 | 247 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.48 | -4.52 | 62 | 27.4 | -8.46 | -0.99 | -27.00 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.32 | -4.68 | 0 | — | -4.87 | -0.80 | -14.03 | 1 |
| 16 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.13 | -13.87 | 110 | 24.5 | -4.68 | -1.24 | -12.40 | 61 |
| 20 | Opening range 30m | breakout | 84.31 | -15.69 | 680 | 36.5 | -6.69 | -1.86 | -10.29 | 491 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -6.12 | -1.58 | -11.99 | 87 |
| 23 | Daily: Bullish score | daily | 80.96 | -19.04 | 28 | 21.4 | -9.42 | -2.37 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 80.39 | -19.61 | 154 | 20.1 | -12.52 | -4.74 | -14.50 | 44 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.73 | -20.27 | 3 | 0.0 | -5.72 | -0.42 | -27.46 | 1 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -18.23 | -3.80 | -22.87 | 195 |
| 27 | Parabolic SAR · 1h | trend | 76.13 | -23.87 | 305 | 29.5 | -26.49 | -4.43 | -33.35 | 203 |
| 28 | Opening range 15m | breakout | 73.74 | -26.26 | 880 | 34.3 | -15.63 | -4.17 | -18.78 | 637 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -21.54 | -3.80 | -22.82 | 124 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.54 | -6.46 | -16.60 | 60 |
| 31 | Keltner breakout · 1h | breakout | 71.50 | -28.50 | 212 | 28.8 | -24.80 | -5.45 | -28.79 | 151 |
| 32 | ADX DI cross · 1h | trend | 70.73 | -29.27 | 372 | 21.8 | -29.76 | -4.58 | -35.80 | 301 |
| 33 | Ichimoku · 1h | trend | 69.60 | -30.40 | 150 | 16.0 | -21.37 | -4.94 | -24.10 | 100 |
| 34 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.15 | -6.73 | -15.37 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 69.01 | -30.99 | 296 | 29.1 | -25.70 | -4.87 | -34.05 | 195 |
| 36 | Daily: Momentum burst | daily | 68.43 | -31.57 | 51 | 31.4 | -30.27 | -3.80 | -37.58 | 34 |
| 37 | Donchian 55/20 · 1h | breakout | 68.34 | -31.66 | 133 | 13.5 | -26.32 | -6.27 | -28.55 | 91 |
| 38 | Supertrend · 1h | trend | 66.61 | -33.40 | 298 | 24.8 | -28.23 | -4.47 | -33.49 | 206 |
| 39 | RSI momentum · 1h | momentum | 65.89 | -34.11 | 270 | 18.9 | -27.66 | -4.91 | -34.56 | 187 |
| 40 | Max aggression: 1-day momentum | meta | 65.87 | -34.13 | 49 | 30.6 | -19.91 | -0.30 | -55.29 | 35 |
| 41 | Donchian 20/10 · 1h | breakout | 65.33 | -34.67 | 259 | 23.6 | -28.56 | -5.03 | -34.83 | 181 |
| 42 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.74 | -4.64 | -28.19 | 174 |
| 43 | Stochastic reversion · 1h | reversion | 63.32 | -36.68 | 631 | 39.6 | -34.07 | -3.26 | -40.94 | 435 |
| 44 | Hold BTC | benchmark | 62.22 | -37.78 | 7 | 14.3 | -40.77 | -4.10 | -49.74 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 61.89 | -38.11 | 185 | 10.8 | -24.38 | -5.03 | -28.22 | 116 |
| 46 | Heikin-Ashi · 1h | trend | 61.10 | -38.90 | 792 | 26.0 | -34.86 | -5.08 | -39.48 | 615 |
| 47 | Max aggression: 5-day momentum | meta | 61.02 | -38.98 | 38 | 34.2 | -54.12 | -1.93 | -67.08 | 24 |
| 48 | ROC + volume · 1h | momentum | 60.09 | -39.91 | 644 | 29.8 | -32.53 | -4.96 | -40.56 | 321 |
| 49 | Triple EMA stack · 1h | trend | 58.45 | -41.55 | 251 | 15.1 | -27.11 | -5.16 | -31.32 | 158 |
| 50 | EMA 9/21 cross · 1h | trend | 57.38 | -42.62 | 407 | 15.2 | -27.90 | -4.71 | -34.59 | 276 |
| 51 | OBV trend · 1h | momentum | 55.92 | -44.08 | 481 | 20.6 | -39.23 | -8.04 | -41.21 | 225 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.00 | -7.81 | -60.04 | 642 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.71 | -8.32 | -57.16 | 589 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -33.80 | -98.90 | 5402 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.00 | -24.95 | -83.29 | 1349 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -91.90 | -36.41 | -91.92 | 2239 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.92 | -23.63 | -89.04 | 1802 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.30 | -27.00 | -88.33 | 2142 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.73 | -22.64 | -82.75 | 1758 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.33 | -36.90 | -97.33 | 3238 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.47 | -38.41 | -95.48 | 3228 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.86 | -31.93 | -91.87 | 2234 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.33 | -26.16 | -76.35 | 1477 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -49.01 | -99.71 | 6023 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.34 | -6.17 | -52.94 | 479 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.48 | -26.59 | -90.54 | 2380 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.42 | -33.41 | -93.43 | 2950 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.73 | -53.35 | -99.73 | 5738 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.64 | -32.71 | -91.64 | 2091 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.66 | -22.99 | -53.69 | 665 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.73 | -23.92 | -84.14 | 1907 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.90 | -9.24 | -59.38 | 1148 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.95 | -43.26 | -95.96 | 3074 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.27 | -4.49 | -41.56 | 220 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.98 | -5.46 | -49.03 | 481 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.16 | -99.15 | 4905 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.72 | -18.71 | -67.82 | 1238 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.19 | -33.81 | -93.22 | 2636 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.06 | -3.68 | -40.87 | 413 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.58 | -3.79 | -42.49 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.09 | -26.46 | -81.54 | 1578 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -54.37 | -99.72 | 6170 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.39 | -27.63 | -92.43 | 2409 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.38 | -22.15 | -86.42 | 1905 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.49 | -27.64 | -91.62 | 2081 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -45.00 | -98.36 | 3906 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.58 | -39.67 | -90.58 | 2235 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.51 | -23.10 | -65.28 | 819 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.80 | -15.48 | -63.15 | 1097 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.64 | -16.47 | -86.72 | 1802 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.22 | -43.27 | -98.23 | 4251 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -98.70 | -99.90 | 7819 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -30.49 | -3.89 | -42.06 | 184 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.26 | -5.22 | -45.87 | 259 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-24T14:45 | Agent (rotation) | buy | MSTR | 8.01 | — | entry |
| 2026-12-24T14:45 | Agent (rotation) | buy | BITX | 8.01 | — | following RSI(14) reversion |
| 2026-12-24T14:45 | Copy: Insider buying | buy | PRLD | 5.46 | — | entry |
| 2026-12-24T14:45 | Gap and go | buy | MSTR | 25.75 | — | entry signal |
| 2026-12-24T14:45 | Gap and go | buy | BITX | 25.75 | — | entry signal |
| 2026-12-24T14:40 | Day trade: Stocks in Play ORB | buy | UPRO | 24.17 | — | entry |
| 2026-12-24T14:40 | Day trade: Stocks in Play ORB | buy | TECL | 24.17 | — | entry |
| 2026-12-24T14:40 | Day trade: Stocks in Play ORB | buy | SPY | 24.17 | — | entry |
| 2026-12-24T14:35 | Max aggression: 1-day momentum | buy | ETHU | 65.63 | — | entry |
| 2026-12-24T14:35 | Max aggression: 1-day momentum | sell | BITX | 65.63 | 4.81 | target is flat |
| 2026-12-24T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | TQQQ | 95.13 | — | entry |
| 2026-12-24T14:35 | Daily: Bullish score | buy | TSLA | 17.41 | — | entry |
| 2026-12-24T14:35 | Daily: Momentum burst | buy | TSLA | 17.09 | — | entry |
| 2026-12-24T14:35 | Daily: Momentum burst | buy | BITX | 17.09 | — | entry |
| 2026-12-24T14:35 | Daily: Momentum burst | sell | UPRO | 7.09 | 0.55 | target is flat |
| 2026-12-24T14:35 | Daily: Momentum burst | sell | TECL | 6.88 | 0.66 | target is flat |
| 2026-12-24T14:35 | Daily: Momentum burst | sell | SOXL | 6.09 | -0.26 | target is flat |
| 2026-12-24T14:35 | Daily: Momentum burst | sell | QQQ | 6.71 | 0.16 | target is flat |
| 2026-12-24T14:35 | Daily: Momentum burst | sell | PLTR | 6.95 | 0.40 | target is flat |
| 2026-12-24T14:35 | Daily: Momentum burst | sell | NVDA | 6.84 | 0.29 | target is flat |
| 2026-12-24T14:35 | Daily: Momentum burst | sell | MSFT | 6.86 | 0.31 | target is flat |
| 2026-12-24T14:35 | Daily: Momentum burst | sell | GOOGL | 6.92 | 0.36 | target is flat |
| 2026-12-24T14:35 | Daily: Momentum burst | sell | ETHU | 7.67 | 1.11 | target is flat |
| 2026-12-24T14:35 | Daily: Momentum burst | sell | AMD | 6.33 | 0.02 | target is flat |
| 2026-12-24T14:35 | Stochastic reversion · 1h | buy | SQQQ | 10.65 | — | rebalance up |
| 2026-12-24T14:35 | Stochastic reversion · 1h | buy | MSFT | 10.01 | — | rebalance up |
| 2026-12-24T14:35 | Stochastic reversion · 1h | buy | LABU | 10.88 | — | rebalance up |
| 2026-12-24T14:35 | Stochastic reversion · 1h | sell | TQQQ | 5.30 | 0.29 | target is flat |
| 2026-12-24T14:35 | Stochastic reversion · 1h | sell | TNA | 5.17 | 0.08 | target is flat |
| 2026-12-24T14:35 | Stochastic reversion · 1h | sell | TECL | 5.37 | 0.29 | target is flat |
| 2026-12-24T14:35 | Stochastic reversion · 1h | sell | SOXL | 5.39 | 0.31 | target is flat |
| 2026-12-24T14:35 | Stochastic reversion · 1h | sell | QQQ | 5.18 | 0.10 | target is flat |
| 2026-12-24T14:35 | Stochastic reversion · 1h | sell | NVDA | 5.34 | 0.25 | target is flat |
| 2026-12-24T14:35 | Stochastic reversion · 1h | sell | IWM | 5.11 | 0.03 | target is flat |
| 2026-12-24T14:35 | Stochastic reversion · 1h | sell | AMD | 5.24 | 0.16 | target is flat |
| 2026-12-24T14:35 | Keltner breakout · 1h | buy | XRP-USD | 6.77 | — | rebalance up |
| 2026-12-24T14:35 | Keltner breakout · 1h | buy | ETH-USD | 10.20 | — | entry |
| 2026-12-24T14:35 | Keltner breakout · 1h | buy | BTC-USD | 10.20 | — | entry |
| 2026-12-24T14:35 | Keltner breakout · 1h | sell | MSFT | 7.79 | 0.13 | rebalance down |
| 2026-12-24T14:35 | Keltner breakout · 1h | sell | META | 7.71 | 0.16 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
