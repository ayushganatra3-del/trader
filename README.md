# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T12:15:05.000129+00:00 · 111503 ticks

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

Today: 10920 decisions in 2184 calls, $0.1520 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T12:15 | 1 / 4 / 0 | cash |  |
| Breezy | 2026-12-24T12:15 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-24T12:15 | 2 / 3 / 0 | SOL-USD 50% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.27 | 20.27 | 0 | — | 7.37 | 2.59 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 2.46 | 0.54 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.55 | 3.55 | 91 | 45.1 | 18.00 | 2.43 | -13.58 | 69 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -3.07 | -0.40 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.53 | 3.59 | -4.07 | 217 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.58 | 1.58 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.98 | -1.02 | 0 | — | -3.46 | -0.66 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 248 | 35.5 | -4.76 | -3.91 | -7.14 | 36 |
| 13 | Agent (rotation) | meta | 96.03 | -3.96 | 398 | 35.9 | -2.46 | -0.55 | -9.40 | 245 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.13 | -4.87 | 62 | 27.4 | -8.91 | -1.04 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 95.00 | -5.00 | 0 | — | -5.23 | -0.88 | -14.03 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.01 | -13.99 | 110 | 24.5 | -5.39 | -1.44 | -12.87 | 62 |
| 20 | Opening range 30m | breakout | 84.31 | -15.69 | 680 | 36.5 | -7.54 | -1.86 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -8.93 | -2.11 | -14.62 | 89 |
| 23 | Daily: Bullish score | daily | 80.51 | -19.49 | 28 | 21.4 | -9.67 | -2.55 | -15.17 | 19 |
| 24 | Trend pullback · 1h | trend | 80.27 | -19.73 | 154 | 20.1 | -12.63 | -4.80 | -14.50 | 44 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.43 | -20.57 | 3 | 0.0 | -5.96 | -0.47 | -27.46 | 1 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -17.75 | -3.69 | -22.73 | 199 |
| 27 | Parabolic SAR · 1h | trend | 74.80 | -25.20 | 305 | 29.5 | -28.11 | -4.84 | -34.09 | 203 |
| 28 | Opening range 15m | breakout | 73.74 | -26.26 | 880 | 34.3 | -16.39 | -4.17 | -18.78 | 647 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -21.54 | -3.80 | -22.82 | 124 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.63 | -6.49 | -16.69 | 60 |
| 31 | Keltner breakout · 1h | breakout | 71.00 | -29.00 | 212 | 28.8 | -24.55 | -5.47 | -28.77 | 151 |
| 32 | ADX DI cross · 1h | trend | 70.08 | -29.91 | 372 | 21.8 | -31.16 | -4.80 | -36.41 | 303 |
| 33 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.15 | -6.73 | -15.37 | 96 |
| 34 | Ichimoku · 1h | trend | 68.31 | -31.69 | 150 | 16.0 | -21.85 | -5.21 | -23.59 | 99 |
| 35 | Bollinger breakout · 1h | breakout | 68.05 | -31.95 | 296 | 29.1 | -28.31 | -5.43 | -35.74 | 195 |
| 36 | Donchian 55/20 · 1h | breakout | 67.81 | -32.19 | 133 | 13.5 | -27.00 | -6.51 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 67.79 | -32.21 | 41 | 14.6 | -31.48 | -4.00 | -37.58 | 35 |
| 38 | Supertrend · 1h | trend | 65.86 | -34.14 | 298 | 24.8 | -29.36 | -4.70 | -33.75 | 205 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.86 | -4.66 | -28.27 | 174 |
| 40 | RSI momentum · 1h | momentum | 64.93 | -35.07 | 270 | 18.9 | -30.03 | -5.58 | -35.58 | 189 |
| 41 | Donchian 20/10 · 1h | breakout | 64.45 | -35.55 | 259 | 23.6 | -31.93 | -5.49 | -37.29 | 181 |
| 42 | Max aggression: 1-day momentum | meta | 62.97 | -37.03 | 48 | 29.2 | -23.49 | -0.50 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 62.91 | -37.09 | 623 | 38.8 | -34.47 | -3.31 | -41.03 | 434 |
| 44 | Hold BTC | benchmark | 62.02 | -37.98 | 7 | 14.3 | -41.02 | -4.14 | -49.83 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 61.48 | -38.52 | 185 | 10.8 | -24.51 | -5.05 | -27.76 | 116 |
| 46 | Heikin-Ashi · 1h | trend | 60.19 | -39.81 | 792 | 26.0 | -35.80 | -5.30 | -39.48 | 615 |
| 47 | ROC + volume · 1h | momentum | 58.90 | -41.10 | 640 | 29.5 | -33.82 | -5.25 | -40.62 | 319 |
| 48 | Max aggression: 5-day momentum | meta | 57.93 | -42.07 | 38 | 34.2 | -58.04 | -2.25 | -67.77 | 24 |
| 49 | Triple EMA stack · 1h | trend | 57.70 | -42.30 | 251 | 15.1 | -27.11 | -5.29 | -30.71 | 160 |
| 50 | EMA 9/21 cross · 1h | trend | 56.68 | -43.32 | 407 | 15.2 | -28.94 | -4.94 | -34.78 | 277 |
| 51 | OBV trend · 1h | momentum | 55.54 | -44.46 | 479 | 20.3 | -39.59 | -8.16 | -41.05 | 225 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.72 | -7.60 | -59.56 | 624 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.93 | -8.39 | -56.86 | 588 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -33.68 | -98.90 | 5408 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.05 | -24.78 | -83.32 | 1349 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -91.92 | -35.78 | -92.01 | 2247 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.87 | -23.51 | -89.04 | 1800 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.28 | -26.79 | -88.38 | 2140 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.45 | -22.57 | -82.49 | 1755 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.35 | -36.39 | -97.38 | 3252 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.49 | -37.94 | -95.49 | 3240 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.79 | -31.49 | -91.80 | 2229 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.49 | -26.14 | -76.50 | 1482 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -48.82 | -99.71 | 6032 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.46 | -6.47 | -53.37 | 482 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.49 | -26.50 | -90.51 | 2370 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.37 | -33.27 | -93.37 | 2957 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.73 | -53.01 | -99.73 | 5746 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.68 | -32.47 | -91.70 | 2092 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.68 | -22.84 | -53.77 | 667 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.87 | -24.03 | -84.17 | 1904 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.61 | -9.49 | -59.49 | 1149 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.94 | -43.10 | -95.95 | 3076 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.59 | -4.64 | -39.91 | 214 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.50 | -5.56 | -49.09 | 481 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -49.92 | -99.16 | 4906 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.66 | -18.60 | -67.95 | 1226 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.15 | -33.66 | -93.16 | 2628 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.02 | -3.68 | -40.87 | 412 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.58 | -3.79 | -42.49 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.98 | -26.36 | -81.49 | 1571 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -53.87 | -99.72 | 6172 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.39 | -27.63 | -92.43 | 2410 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.31 | -22.17 | -86.36 | 1905 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.52 | -27.66 | -91.64 | 2078 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -44.82 | -98.35 | 3906 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.72 | -38.99 | -90.73 | 2239 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.42 | -23.01 | -65.28 | 813 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.83 | -15.49 | -63.18 | 1085 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.53 | -16.46 | -86.64 | 1789 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.22 | -43.14 | -98.23 | 4245 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -96.82 | -99.90 | 7833 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.53 | -4.43 | -42.06 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -35.94 | -4.49 | -44.18 | 240 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-24T12:00 | Heikin-Ashi · 1h | buy | SOL-USD | 1.66 | — | entry |
| 2026-12-24T12:00 | Heikin-Ashi · 1h | sell | ETH-USD | 1.66 | -0.01 | exit signal |
| 2026-12-24T11:00 | Heikin-Ashi · 1h | buy | ETH-USD | 1.67 | — | entry |
| 2026-12-24T11:00 | Heikin-Ashi · 1h | buy | BTC-USD | 2.62 | — | entry |
| 2026-12-24T11:00 | Heikin-Ashi · 1h | sell | XRP-USD | 4.29 | 0.04 | exit signal |
| 2026-12-24T10:00 | Supertrend · 1h | buy | BTC-USD | 3.47 | — | entry signal |
| 2026-12-24T09:00 | Agent (rotation) | buy | SOL-USD | 8.00 | — | entry |
| 2026-12-24T09:00 | Squeeze breakout · 1h | buy | SOL-USD | 21.36 | — | entry signal |
| 2026-12-24T09:00 | Supertrend · 1h | buy | DOGE-USD | 3.66 | — | entry signal |
| 2026-12-24T08:00 | Agent (rotation) | buy | BTC-USD | 7.99 | — | entry |
| 2026-12-24T08:00 | Squeeze breakout · 1h | buy | BTC-USD | 21.42 | — | entry signal |
| 2026-12-24T08:00 | Keltner breakout · 1h | buy | XRP-USD | 3.42 | — | entry signal |
| 2026-12-24T08:00 | Supertrend · 1h | buy | ETH-USD | 3.88 | — | entry signal |
| 2026-12-24T06:00 | Agent (rotation) | buy | XRP-USD | 7.99 | — | entry |
| 2026-12-24T06:00 | Agent (rotation) | buy | ETH-USD | 7.99 | — | entry |
| 2026-12-24T06:00 | Squeeze breakout · 1h | buy | XRP-USD | 21.39 | — | entry signal |
| 2026-12-24T06:00 | Squeeze breakout · 1h | buy | ETH-USD | 21.39 | — | entry signal |
| 2026-12-24T06:00 | Bollinger breakout · 1h | buy | ETH-USD | 5.50 | — | entry signal |
| 2026-12-24T06:00 | Bollinger breakout · 1h | buy | BTC-USD | 11.32 | — | entry signal |
| 2026-12-24T05:00 | Supertrend · 1h | buy | XRP-USD | 4.12 | — | entry signal |
| 2026-12-24T04:00 | Donchian 20/10 · 1h | buy | XRP-USD | 2.69 | — | entry signal |
| 2026-12-23T21:00 | Stochastic reversion · 1h | sell | ETH-USD | 3.81 | 0.04 | exit signal |
| 2026-12-23T21:00 | VWAP reversion · 1h | sell | ETH-USD | 18.27 | 0.14 | exit signal |
| 2026-12-23T21:00 | VWAP reversion · 1h | sell | DOGE-USD | 18.32 | 0.19 | exit signal |
| 2026-12-23T20:55 | Day trade: Stocks in Play ORB | sell | QQQ | 24.29 | 0.07 | target is flat |
| 2026-12-23T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | TQQQ | 106.70 | 1.84 | target is flat |
| 2026-12-23T20:55 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 95.13 | 3.46 | target is flat |
| 2026-12-23T20:55 | OBV trend · 1h | buy | COIN | 2.64 | — | entry |
| 2026-12-23T20:55 | OBV trend · 1h | sell | AMD | 2.54 | 0.02 | target is flat |
| 2026-12-23T20:55 | ROC + volume · 1h | buy | TSLA | 8.41 | — | entry |
| 2026-12-23T20:55 | ROC + volume · 1h | buy | SPY | 8.42 | — | entry |
| 2026-12-23T20:55 | ROC + volume · 1h | buy | MSTR | 8.42 | — | entry |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | NVDA | 9.01 | 0.05 | target is flat |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | ETHU | 3.38 | 0.13 | rebalance down |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | BITX | 3.27 | 0.10 | rebalance down |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | AMZN | 6.15 | 0.09 | rebalance down |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | AMD | 3.45 | 0.03 | rebalance down |
| 2026-12-23T20:55 | Opening range 30m | sell | TSLA | 10.48 | 0.05 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | TQQQ | 6.42 | 0.09 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | SPY | 8.41 | 0.02 | end-of-day flatten |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
