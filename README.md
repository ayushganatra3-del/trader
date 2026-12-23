# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T17:50:05.000121+00:00 · 110412 ticks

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
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 30408 decisions in 3183 calls, $0.3851 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T17:50 | 4 / 19 / 7 | cash |  |
| Breezy | 2026-12-23T17:50 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-23T17:50 | 8 / 19 / 3 | COIN 80% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.01 | 21.01 | 0 | — | 6.93 | 2.41 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 7.58 | 1.67 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.47 | 5.47 | 39 | 53.8 | 1.03 | 0.34 | -20.87 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.61 | -0.44 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.08 | 3.46 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.62 | 2.62 | 90 | 45.6 | 16.31 | 2.24 | -13.58 | 69 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.90 | 0.90 | 0 | — | 0.78 | 0.30 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.86 | -1.14 | 0 | — | -4.01 | -0.87 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.81 | -3.19 | 244 | 35.2 | -5.40 | -4.60 | -7.14 | 35 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -2.78 | -0.61 | -9.93 | 248 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.74 | -5.26 | 0 | — | -5.96 | -1.05 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.03 | -5.97 | 61 | 26.2 | -9.98 | -1.24 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.74 | -1.56 | -12.68 | 58 |
| 20 | Opening range 30m | breakout | 83.88 | -16.12 | 671 | 35.9 | -8.32 | -2.38 | -10.29 | 507 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -4.67 | -1.21 | -10.59 | 86 |
| 23 | Daily: Bullish score | daily | 80.56 | -19.44 | 28 | 21.4 | -11.48 | -2.80 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 79.32 | -20.68 | 154 | 20.1 | -13.86 | -5.35 | -14.50 | 39 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.12 | -20.88 | 3 | 0.0 | -6.28 | -0.53 | -27.46 | 1 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -18.33 | -3.82 | -23.01 | 201 |
| 27 | Parabolic SAR · 1h | trend | 74.44 | -25.56 | 305 | 29.5 | -30.12 | -5.27 | -35.03 | 196 |
| 28 | Opening range 15m | breakout | 73.13 | -26.87 | 870 | 33.8 | -16.85 | -4.51 | -18.78 | 657 |
| 29 | VWAP reversion · 1h | reversion | 72.80 | -27.20 | 244 | 39.8 | -21.96 | -3.89 | -22.82 | 126 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.54 | -6.46 | -16.60 | 60 |
| 31 | Keltner breakout · 1h | breakout | 71.05 | -28.95 | 212 | 28.8 | -26.75 | -5.83 | -30.57 | 150 |
| 32 | ADX DI cross · 1h | trend | 70.01 | -29.99 | 372 | 21.8 | -34.02 | -5.39 | -38.48 | 298 |
| 33 | Connors RSI(2) · 1h | reversion | 69.79 | -30.21 | 329 | 40.4 | -14.40 | -6.83 | -16.02 | 97 |
| 34 | Ichimoku · 1h | trend | 68.21 | -31.79 | 150 | 16.0 | -22.62 | -5.45 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.81 | -32.19 | 296 | 29.1 | -27.02 | -5.21 | -34.10 | 191 |
| 36 | Donchian 55/20 · 1h | breakout | 67.55 | -32.45 | 133 | 13.5 | -27.47 | -6.68 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 67.01 | -32.99 | 41 | 14.6 | -32.43 | -4.20 | -37.58 | 34 |
| 38 | Supertrend · 1h | trend | 65.77 | -34.23 | 297 | 24.9 | -29.86 | -4.83 | -33.90 | 201 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.92 | -4.68 | -28.33 | 174 |
| 40 | RSI momentum · 1h | momentum | 64.63 | -35.37 | 270 | 18.9 | -29.48 | -5.37 | -34.62 | 183 |
| 41 | Donchian 20/10 · 1h | breakout | 64.41 | -35.59 | 259 | 23.6 | -29.65 | -5.51 | -34.05 | 179 |
| 42 | Max aggression: 1-day momentum | meta | 62.67 | -37.33 | 48 | 29.2 | -24.03 | -0.53 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 62.19 | -37.81 | 619 | 38.4 | -35.93 | -3.52 | -41.46 | 437 |
| 44 | EMA 20/50 cross · 1h | trend | 61.19 | -38.80 | 185 | 10.8 | -28.21 | -5.89 | -30.76 | 116 |
| 45 | Hold BTC | benchmark | 60.60 | -39.40 | 7 | 14.3 | -42.29 | -4.42 | -49.83 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 59.74 | -40.26 | 790 | 25.9 | -35.66 | -5.23 | -39.22 | 595 |
| 47 | ROC + volume · 1h | momentum | 58.57 | -41.43 | 638 | 29.3 | -35.43 | -5.60 | -41.91 | 320 |
| 48 | Max aggression: 5-day momentum | meta | 57.66 | -42.34 | 38 | 34.2 | -58.34 | -2.28 | -67.77 | 24 |
| 49 | Triple EMA stack · 1h | trend | 57.38 | -42.62 | 251 | 15.1 | -31.30 | -6.37 | -33.62 | 159 |
| 50 | EMA 9/21 cross · 1h | trend | 56.28 | -43.72 | 407 | 15.2 | -31.96 | -5.20 | -36.90 | 274 |
| 51 | OBV trend · 1h | momentum | 55.21 | -44.79 | 478 | 20.1 | -41.66 | -8.66 | -42.54 | 218 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.20 | -8.23 | -60.35 | 638 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.13 | -8.98 | -58.41 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -34.39 | -98.95 | 5447 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.75 | -26.04 | -83.88 | 1366 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.33 | -36.47 | -92.41 | 2279 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.13 | -24.14 | -89.31 | 1820 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.52 | -27.50 | -88.64 | 2153 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.41 | -22.59 | -82.66 | 1736 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.40 | -37.84 | -97.42 | 3284 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.60 | -38.64 | -95.65 | 3241 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.51 | -30.38 | -91.57 | 2172 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.77 | -26.05 | -77.24 | 1482 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -51.41 | -99.71 | 6053 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.29 | -6.59 | -54.05 | 478 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.73 | -26.92 | -90.84 | 2389 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.26 | -33.26 | -93.28 | 2941 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -52.94 | -99.74 | 5750 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.91 | -33.10 | -92.11 | 2117 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.06 | -23.16 | -54.08 | 670 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.82 | -23.39 | -84.57 | 1898 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.10 | -9.90 | -60.21 | 1139 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.06 | -42.61 | -96.11 | 3065 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.99 | -3.77 | -34.42 | 208 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -44.07 | -5.85 | -49.90 | 481 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -51.65 | -99.17 | 4927 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.91 | -18.88 | -68.35 | 1222 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.32 | -34.02 | -93.46 | 2626 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.87 | -3.94 | -45.33 | 254 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.15 | -4.33 | -42.12 | 422 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.75 | -26.55 | -82.60 | 1581 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -56.17 | -99.73 | 6196 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.48 | -28.29 | -92.51 | 2422 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.24 | -22.45 | -86.37 | 1919 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.55 | -28.49 | -91.69 | 2086 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -46.31 | -98.36 | 3924 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.54 | -40.74 | -90.61 | 2237 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.57 | -22.61 | -66.07 | 827 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.32 | -16.23 | -64.39 | 1082 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.53 | -16.68 | -86.73 | 1801 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -44.94 | -98.26 | 4258 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -97.56 | -99.90 | 7827 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.05 | -4.52 | -42.06 | 185 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.14 | -4.79 | -44.18 | 252 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-23T17:45 | Opening range 30m | buy | TQQQ | 2.73 | — | rebalance up |
| 2026-12-23T17:45 | Opening range 30m | buy | SPY | 8.39 | — | entry signal |
| 2026-12-23T17:45 | Opening range 30m | sell | ETHU | 5.74 | 0.09 | rebalance down |
| 2026-12-23T17:45 | Opening range 30m | sell | COIN | 5.37 | -0.01 | rebalance down |
| 2026-12-23T17:45 | Opening range 15m | buy | TQQQ | 3.22 | — | rebalance up |
| 2026-12-23T17:45 | Opening range 15m | buy | SPY | 6.65 | — | entry signal |
| 2026-12-23T17:45 | Opening range 15m | buy | SOXL | 6.65 | — | entry signal |
| 2026-12-23T17:45 | Opening range 15m | sell | PLTR | 5.43 | -0.01 | rebalance down |
| 2026-12-23T17:45 | Opening range 15m | sell | ETHU | 5.67 | 0.09 | rebalance down |
| 2026-12-23T17:45 | Opening range 15m | sell | COIN | 5.41 | -0.01 | rebalance down |
| 2026-12-23T17:40 | Agent (aggressive) | sell | SOXL | 41.19 | 0.60 | selected signal exited |
| 2026-12-23T17:40 | Agent | sell | SOXL | 15.53 | 0.23 | selected signal exited |
| 2026-12-23T17:40 | Opening range 30m | buy | TQQQ | 3.60 | — | entry signal |
| 2026-12-23T17:40 | Opening range 30m | buy | QQQ | 10.45 | — | entry signal |
| 2026-12-23T17:40 | Opening range 30m | buy | NVDA | 4.75 | — | rebalance up |
| 2026-12-23T17:40 | Opening range 30m | sell | TSLA | 6.28 | 0.00 | rebalance down |
| 2026-12-23T17:40 | Opening range 30m | sell | PLTR | 6.17 | -0.02 | rebalance down |
| 2026-12-23T17:40 | Opening range 30m | sell | BITX | 6.35 | 0.05 | rebalance down |
| 2026-12-23T17:40 | Opening range 15m | buy | TQQQ | 1.90 | — | entry signal |
| 2026-12-23T17:40 | Opening range 15m | buy | QQQ | 9.11 | — | entry signal |
| 2026-12-23T17:40 | Opening range 15m | sell | TSLA | 5.48 | 0.00 | rebalance down |
| 2026-12-23T17:40 | Opening range 15m | sell | BITX | 5.54 | 0.05 | rebalance down |
| 2026-12-23T17:30 | Connors RSI(2) · 1h | sell | META | 3.64 | 0.02 | exit signal |
| 2026-12-23T17:30 | OBV trend · 1h | buy | NVDA | 1.37 | — | entry signal |
| 2026-12-23T17:30 | RSI momentum · 1h | buy | AAPL | 3.79 | — | entry signal |
| 2026-12-23T17:30 | Heikin-Ashi · 1h | buy | TQQQ | 9.92 | — | entry signal |
| 2026-12-23T17:30 | Heikin-Ashi · 1h | buy | SPY | 9.92 | — | entry signal |
| 2026-12-23T17:30 | Heikin-Ashi · 1h | buy | QQQ | 9.92 | — | entry signal |
| 2026-12-23T17:30 | Heikin-Ashi · 1h | buy | PLTR | 9.92 | — | entry signal |
| 2026-12-23T17:30 | Heikin-Ashi · 1h | sell | COIN | 4.95 | 0.03 | rebalance down |
| 2026-12-23T17:30 | Heikin-Ashi · 1h | sell | BITX | 5.24 | 0.10 | rebalance down |
| 2026-12-23T17:30 | Parabolic SAR · 1h | buy | PLTR | 8.67 | — | entry signal |
| 2026-12-23T17:30 | Parabolic SAR · 1h | sell | ETHU | 4.74 | 0.23 | rebalance down |
| 2026-12-23T17:30 | Parabolic SAR · 1h | sell | BITX | 3.93 | 0.07 | rebalance down |
| 2026-12-23T17:30 | Opening range 30m | buy | NVDA | 5.68 | — | entry signal |
| 2026-12-23T17:30 | Opening range 15m | buy | NVDA | 7.32 | — | entry signal |
| 2026-12-23T17:25 | Day trade: Stocks in Play ORB | buy | QQQ | 24.20 | — | entry |
| 2026-12-23T17:25 | Day trade: Stocks in Play ORB | sell | TECL | 24.25 | 0.07 | target is flat |
| 2026-12-23T17:25 | OBV trend · 1h | sell | ETHU | 1.37 | 0.01 | target is flat |
| 2026-12-23T17:20 | Opening range 30m | buy | TSLA | 8.21 | — | rebalance up |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
