# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T15:23:05.000102+00:00 · 110269 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.53 (-23.47%)

Closed trades 369, win rate 40.1%, fees £9.11, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 17619 decisions in 2754 calls, $0.2360 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T15:23 | 1 / 8 / 21 | cash |  |
| Breezy | 2026-12-23T15:23 | 0 / 22 / 8 | cash |  |
| Boozy | 2026-12-23T15:23 | 1 / 23 / 6 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.16 | +16.17% | 12 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| CCI reversion | AMZN | 2.38 | +1.99% | 9 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.98 | 20.98 | 0 | — | 6.91 | 2.39 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 103.68 | 3.68 | 39 | 53.8 | -1.68 | -0.04 | -20.87 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.36 | -0.44 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.24 | 3.51 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.27 | 2.27 | 90 | 45.6 | 15.95 | 2.20 | -13.58 | 69 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.91 | 0.91 | 0 | — | 0.77 | 0.30 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.45 | -1.55 | 0 | — | -4.87 | -0.97 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.55 | -3.45 | 241 | 35.3 | -5.54 | -4.73 | -7.14 | 35 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.90 | -0.40 | -9.40 | 248 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.53 | -5.47 | 0 | — | -6.09 | -1.08 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.44 | -7.56 | 61 | 26.2 | -11.52 | -1.50 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.74 | -1.56 | -12.68 | 58 |
| 20 | Opening range 30m | breakout | 83.44 | -16.56 | 670 | 36.0 | -8.82 | -2.53 | -10.11 | 496 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.19 | -18.81 | 173 | 41.6 | 0.26 | 0.17 | -7.24 | 82 |
| 23 | Daily: Bullish score | daily | 80.19 | -19.81 | 28 | 21.4 | -12.53 | -2.91 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 78.97 | -21.03 | 154 | 20.1 | -15.47 | -5.79 | -15.69 | 39 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.79 | -21.21 | 3 | 0.0 | -8.20 | -0.58 | -27.46 | 1 |
| 26 | Agent | meta | 76.53 | -23.47 | 369 | 40.1 | -16.66 | -3.50 | -21.03 | 193 |
| 27 | Parabolic SAR · 1h | trend | 72.81 | -27.19 | 303 | 29.0 | -30.62 | -5.31 | -34.15 | 188 |
| 28 | Opening range 15m | breakout | 72.73 | -27.27 | 869 | 33.8 | -17.30 | -4.61 | -18.56 | 645 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -22.31 | -3.97 | -22.82 | 123 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 278 | 35.3 | -16.53 | -6.46 | -16.60 | 60 |
| 31 | Keltner breakout · 1h | breakout | 70.75 | -29.25 | 212 | 28.8 | -25.49 | -5.26 | -31.19 | 159 |
| 32 | ADX DI cross · 1h | trend | 69.38 | -30.62 | 371 | 21.6 | -33.56 | -5.22 | -37.35 | 292 |
| 33 | Connors RSI(2) · 1h | reversion | 68.58 | -31.42 | 327 | 40.1 | -15.76 | -7.53 | -15.82 | 98 |
| 34 | Ichimoku · 1h | trend | 67.33 | -32.66 | 150 | 16.0 | -23.64 | -5.68 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.16 | -32.84 | 295 | 28.8 | -25.65 | -4.88 | -32.90 | 200 |
| 36 | Donchian 55/20 · 1h | breakout | 66.94 | -33.06 | 133 | 13.5 | -28.27 | -6.92 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 66.00 | -34.00 | 41 | 14.6 | -34.32 | -4.38 | -37.58 | 34 |
| 38 | Supertrend · 1h | trend | 65.33 | -34.67 | 297 | 24.9 | -32.58 | -5.00 | -35.70 | 202 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -26.03 | -5.12 | -30.31 | 176 |
| 40 | RSI momentum · 1h | momentum | 63.88 | -36.12 | 270 | 18.9 | -30.98 | -5.77 | -35.15 | 182 |
| 41 | Donchian 20/10 · 1h | breakout | 63.68 | -36.32 | 258 | 23.3 | -30.84 | -5.36 | -35.53 | 184 |
| 42 | Stochastic reversion · 1h | reversion | 61.24 | -38.76 | 619 | 38.4 | -37.02 | -3.67 | -41.62 | 437 |
| 43 | EMA 20/50 cross · 1h | trend | 60.72 | -39.28 | 185 | 10.8 | -27.49 | -5.93 | -29.56 | 115 |
| 44 | Max aggression: 1-day momentum | meta | 60.39 | -39.60 | 48 | 29.2 | -26.81 | -0.70 | -55.29 | 34 |
| 45 | Hold BTC | benchmark | 59.53 | -40.47 | 7 | 14.3 | -43.53 | -4.55 | -49.83 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 58.85 | -41.16 | 786 | 26.1 | -36.71 | -5.35 | -39.22 | 600 |
| 47 | ROC + volume · 1h | momentum | 57.58 | -42.42 | 638 | 29.3 | -34.21 | -5.31 | -39.94 | 320 |
| 48 | Triple EMA stack · 1h | trend | 56.83 | -43.17 | 248 | 15.3 | -30.10 | -6.04 | -32.15 | 153 |
| 49 | EMA 9/21 cross · 1h | trend | 55.67 | -44.34 | 405 | 14.8 | -32.88 | -5.41 | -36.97 | 275 |
| 50 | Max aggression: 5-day momentum | meta | 55.56 | -44.44 | 38 | 34.2 | -59.86 | -2.41 | -67.77 | 24 |
| 51 | OBV trend · 1h | momentum | 54.84 | -45.16 | 476 | 20.0 | -41.06 | -8.78 | -41.78 | 214 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.50 | -8.30 | -60.37 | 638 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.31 | -9.02 | -58.09 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.98 | -34.55 | -98.98 | 5437 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.91 | -26.00 | -83.91 | 1366 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.29 | -36.91 | -92.29 | 2252 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.33 | -24.30 | -89.39 | 1814 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.70 | -27.51 | -88.71 | 2144 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.85 | -22.72 | -82.85 | 1755 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.43 | -37.87 | -97.43 | 3270 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.63 | -38.77 | -95.63 | 3222 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.79 | -30.71 | -91.81 | 2187 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.81 | -26.27 | -77.18 | 1479 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -51.30 | -99.72 | 6069 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.86 | -6.52 | -52.82 | 485 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.77 | -26.94 | -90.87 | 2370 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.40 | -33.54 | -93.40 | 2969 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -53.17 | -99.74 | 5758 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.87 | -33.06 | -92.11 | 2114 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.83 | -23.20 | -53.83 | 666 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.00 | -23.97 | -84.58 | 1888 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.29 | -9.59 | -59.08 | 1142 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.12 | -42.91 | -96.12 | 3059 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.08 | -3.62 | -36.29 | 224 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.92 | -5.81 | -49.28 | 482 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -51.67 | -99.17 | 4959 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.08 | -18.88 | -68.50 | 1218 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.36 | -34.01 | -93.50 | 2613 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.72 | -3.90 | -45.08 | 260 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.50 | -4.54 | -42.55 | 422 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.74 | -26.56 | -82.61 | 1567 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -56.19 | -99.73 | 6213 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.41 | -28.05 | -92.41 | 2427 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.23 | -22.40 | -86.28 | 1914 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.74 | -28.58 | -91.74 | 2087 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -46.22 | -98.38 | 3946 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.59 | -40.63 | -90.65 | 2230 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.62 | -22.97 | -66.16 | 812 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.42 | -16.22 | -65.28 | 1086 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.70 | -16.73 | -86.71 | 1812 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -44.97 | -98.26 | 4277 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -97.08 | -99.90 | 7794 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.44 | -4.41 | -42.06 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.45 | -5.01 | -45.46 | 262 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-23T15:20 | Stochastic reversion · 1h | buy | XRP-USD | 5.11 | — | entry |
| 2026-12-23T15:20 | Stochastic reversion · 1h | sell | DOGE-USD | 5.46 | -0.16 | stop-loss |
| 2026-12-23T15:20 | EMA 9/21 cross · 1h | sell | ETH-USD | 2.74 | -0.08 | stop-loss |
| 2026-12-23T15:20 | Opening range 30m | sell | QQQ | 20.83 | -0.11 | stop-loss |
| 2026-12-23T15:20 | Opening range 15m | sell | SOXL | 17.97 | -0.57 | stop-loss |
| 2026-12-23T15:20 | Opening range 15m | sell | QQQ | 18.30 | -0.10 | stop-loss |
| 2026-12-23T15:20 | Opening range 15m | sell | PLTR | 18.23 | -0.21 | stop-loss |
| 2026-12-23T15:15 | Opening range 30m | buy | QQQ | 20.94 | — | entry signal |
| 2026-12-23T15:15 | Opening range 30m | buy | AMD | 20.94 | — | entry signal |
| 2026-12-23T15:15 | Opening range 15m | buy | QQQ | 18.40 | — | entry signal |
| 2026-12-23T15:15 | Opening range 15m | buy | AMD | 18.41 | — | entry signal |
| 2026-12-23T15:05 | Day trade: Stocks in Play ORB | buy | TECL | 24.26 | — | entry |
| 2026-12-23T15:05 | Day trade: Stocks in Play ORB | sell | TNA | 24.05 | -0.12 | target is flat |
| 2026-12-23T15:05 | Day trade: Stocks in Play ORB | sell | IWM | 24.12 | -0.05 | target is flat |
| 2026-12-23T15:05 | Agent (aggressive) | sell | SOXL | 40.54 | -0.12 | selected signal exited |
| 2026-12-23T15:05 | Agent | sell | SOXL | 15.27 | -0.05 | selected signal exited |
| 2026-12-23T15:05 | Opening range 15m | sell | TNA | 18.34 | -0.20 | stop-loss |
| 2026-12-23T15:05 | Opening range 15m | sell | IWM | 18.46 | -0.08 | stop-loss |
| 2026-12-23T15:00 | Stochastic reversion · 1h | buy | ETH-USD | 3.77 | — | entry signal |
| 2026-12-23T15:00 | Connors RSI(2) · 1h | buy | SOL-USD | 17.29 | — | entry signal |
| 2026-12-23T15:00 | Connors RSI(2) · 1h | buy | ETH-USD | 17.29 | — | entry signal |
| 2026-12-23T15:00 | OBV trend · 1h | buy | QQQ | 2.81 | — | rebalance up |
| 2026-12-23T15:00 | OBV trend · 1h | sell | SOL-USD | 2.81 | -0.02 | exit signal |
| 2026-12-23T15:00 | RSI momentum · 1h | sell | ETH-USD | 3.32 | -0.07 | exit signal |
| 2026-12-23T15:00 | Trend pullback · 1h | sell | ETH-USD | 19.66 | -0.48 | exit signal |
| 2026-12-23T15:00 | Trend pullback · 1h | sell | DOGE-USD | 19.55 | -0.52 | exit signal |
| 2026-12-23T15:00 | Supertrend · 1h | sell | XRP-USD | 3.25 | -0.06 | exit signal |
| 2026-12-23T15:00 | Supertrend · 1h | sell | ETH-USD | 3.23 | -0.07 | exit signal |
| 2026-12-23T15:00 | Supertrend · 1h | sell | BTC-USD | 2.95 | 0.03 | exit signal |
| 2026-12-23T15:00 | Opening range 15m | buy | PLTR | 18.44 | — | entry signal |
| 2026-12-23T15:00 | Opening range 15m | sell | TECL | 18.44 | -0.10 | target is flat |
| 2026-12-23T14:55 | Day trade: Stocks in Play ORB | sell | QQQ | 24.26 | 0.08 | target is flat |
| 2026-12-23T14:50 | Day trade: Stocks in Play ORB | sell | TQQQ | 24.57 | 0.40 | target is flat |
| 2026-12-23T14:50 | Opening range 15m | buy | TNA | 18.54 | — | entry signal |
| 2026-12-23T14:50 | Opening range 15m | buy | TECL | 18.54 | — | entry signal |
| 2026-12-23T14:50 | Opening range 15m | buy | SOXL | 18.54 | — | entry signal |
| 2026-12-23T14:50 | Opening range 15m | buy | IWM | 18.54 | — | entry signal |
| 2026-12-23T14:45 | Day trade: Open breakout · TQQQ/SQQQ | buy | TQQQ | 104.85 | — | entry |
| 2026-12-23T14:45 | Agent (aggressive) | buy | SOXL | 40.66 | — | following CCI reversion |
| 2026-12-23T14:45 | Agent | buy | SOXL | 15.32 | — | following CCI reversion |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
