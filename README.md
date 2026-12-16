# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T23:20:05.000111+00:00 · 100771 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.97 (-25.03%)

Closed trades 348, win rate 39.1%, fees £8.76, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-16 | FLG 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-16)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 30.42 · VIX 23.45 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 6.8, PLTR 6.2, META 6.0, AMD 2.4, LABU 1.3, TQQQ 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 49674 decisions in 4161 calls, $0.6144 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T23:20 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-16T23:20 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-16T23:20 | 3 / 2 / 0 | ETH-USD 60% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| CCI reversion | SQQQ | 2.44 | +9.20% | 12 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| RSI(14) reversion | ETHU | 1.93 | +7.47% | 7 |
| Z-score reversion | ETHU | 1.93 | +8.36% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.79 | 14.79 | 0 | — | 4.84 | 1.67 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 11.26 | 2.18 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 102.44 | 2.44 | 36 | 52.8 | -2.94 | -0.23 | -20.83 | 25 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 11.02 | 3.36 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.25 | -0.75 | 0 | — | -5.46 | -1.25 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.15 | -1.85 | 0 | — | -1.44 | -0.14 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 95.64 | -4.36 | 85 | 44.7 | -2.64 | -0.24 | -13.58 | 67 |
| 10 | Three white soldiers · 1h | momentum | 95.53 | -4.47 | 35 | 25.7 | -0.41 | -0.27 | -4.14 | 22 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.77 | -2.62 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.96 | -6.04 | 0 | — | -9.89 | -2.41 | -11.08 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 90.87 | -9.13 | 223 | 31.8 | -6.76 | -5.42 | -8.01 | 45 |
| 14 | Agent (rotation) | meta | 90.46 | -9.54 | 349 | 32.1 | -12.65 | -2.55 | -12.94 | 212 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.08 | -9.92 | 0 | — | -11.36 | -2.29 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.35 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.13 | -2.57 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.07 | -14.93 | 619 | 35.2 | -5.36 | -1.57 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 84.87 | -15.12 | 135 | 22.2 | -10.99 | -7.93 | -11.14 | 24 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.21 | -1.22 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 80.62 | -19.38 | 101 | 19.8 | -15.21 | -4.90 | -16.19 | 65 |
| 23 | Daily: Bullish score | daily | 79.32 | -20.68 | 27 | 22.2 | -14.97 | -3.80 | -15.43 | 18 |
| 24 | Agent (aggressive) | meta | 79.26 | -20.74 | 160 | 40.6 | -5.52 | -1.52 | -11.73 | 92 |
| 25 | Agent | meta | 74.97 | -25.03 | 348 | 39.1 | -19.37 | -4.10 | -23.45 | 214 |
| 26 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.16 | -3.91 | -24.36 | 138 |
| 27 | Opening range 15m | breakout | 74.28 | -25.72 | 808 | 32.8 | -16.15 | -4.46 | -18.79 | 639 |
| 28 | Copy: Cathie Wood (ARKK) | copy | 73.61 | -26.39 | 3 | 0.0 | -15.71 | -1.69 | -27.46 | 1 |
| 29 | Connors RSI(2) · 1h | reversion | 73.08 | -26.93 | 293 | 39.6 | -12.63 | -6.42 | -13.91 | 70 |
| 30 | Volume breakout · 1h | breakout | 71.99 | -28.01 | 239 | 33.9 | -19.29 | -8.46 | -19.43 | 53 |
| 31 | Parabolic SAR · 1h | trend | 69.75 | -30.25 | 288 | 28.8 | -30.46 | -6.46 | -33.64 | 194 |
| 32 | Keltner breakout · 1h | breakout | 68.32 | -31.68 | 182 | 24.7 | -31.43 | -7.14 | -32.57 | 133 |
| 33 | Donchian 55/20 · 1h | breakout | 68.07 | -31.93 | 120 | 13.3 | -32.00 | -8.35 | -32.84 | 79 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.38 | -7.15 | -27.53 | 91 |
| 35 | ADX DI cross · 1h | trend | 65.27 | -34.73 | 345 | 20.3 | -41.78 | -7.37 | -42.98 | 286 |
| 36 | Daily: Momentum burst | daily | 64.77 | -35.23 | 40 | 15.0 | -37.01 | -5.01 | -37.69 | 31 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -56.82 | -3.33 | -61.17 | 35 |
| 38 | Supertrend · 1h | trend | 62.04 | -37.96 | 274 | 21.5 | -35.29 | -6.09 | -37.87 | 189 |
| 39 | Bollinger breakout · 1h | breakout | 61.31 | -38.70 | 266 | 24.8 | -36.13 | -8.90 | -37.53 | 189 |
| 40 | MACD zero-line · 1h | trend | 60.71 | -39.29 | 246 | 21.5 | -29.26 | -6.78 | -30.05 | 170 |
| 41 | Max aggression: 5-day momentum ⏸ | meta | 59.60 | -40.40 | 36 | 33.3 | -66.76 | -3.54 | -70.70 | 24 |
| 42 | Stochastic reversion · 1h | reversion | 59.32 | -40.68 | 578 | 36.0 | -39.69 | -4.24 | -41.91 | 447 |
| 43 | RSI momentum · 1h | momentum | 59.18 | -40.82 | 252 | 16.7 | -39.54 | -7.94 | -39.82 | 178 |
| 44 | EMA 20/50 cross · 1h | trend | 59.06 | -40.94 | 172 | 9.9 | -37.87 | -8.90 | -38.16 | 113 |
| 45 | Donchian 20/10 · 1h | breakout | 59.05 | -40.95 | 237 | 19.4 | -37.19 | -7.27 | -38.87 | 175 |
| 46 | Hold BTC | benchmark | 56.60 | -43.40 | 7 | 14.3 | -46.66 | -5.43 | -51.56 | 1 |
| 47 | Triple EMA stack · 1h | trend | 55.57 | -44.42 | 226 | 13.7 | -40.87 | -8.37 | -41.04 | 150 |
| 48 | Heikin-Ashi · 1h | trend | 55.51 | -44.49 | 734 | 24.4 | -44.87 | -7.86 | -45.39 | 617 |
| 49 | OBV trend · 1h | momentum | 54.07 | -45.93 | 439 | 18.9 | -46.05 | -9.84 | -46.05 | 207 |
| 50 | ROC + volume · 1h | momentum | 53.75 | -46.25 | 582 | 26.6 | -43.15 | -7.92 | -44.43 | 313 |
| 51 | EMA 9/21 cross · 1h | trend | 53.20 | -46.80 | 383 | 13.3 | -41.83 | -8.43 | -42.80 | 278 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.17 | -10.05 | -62.22 | 673 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.86 | -9.31 | -57.25 | 599 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.12 | -39.49 | -99.13 | 5459 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.03 | -30.06 | -84.39 | 1384 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.92 | -39.95 | -93.12 | 2264 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.26 | -26.72 | -90.47 | 1829 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.72 | -30.98 | -89.93 | 2135 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.82 | -23.31 | -84.31 | 1705 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.75 | -42.67 | -97.80 | 3293 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.08 | -42.23 | -96.14 | 3185 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.90 | -30.94 | -91.94 | 2079 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.02 | -28.58 | -79.82 | 1469 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -53.88 | -99.75 | 6223 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.13 | -8.53 | -55.28 | 503 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.29 | -31.61 | -92.42 | 2384 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.94 | -32.13 | -93.00 | 2901 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.03 | -99.78 | 5826 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.33 | -37.00 | -92.42 | 2119 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.14 | -21.35 | -52.24 | 642 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.95 | -24.12 | -83.29 | 1791 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -62.02 | -12.08 | -62.77 | 1163 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.64 | -46.17 | -96.70 | 3017 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.03 | -3.59 | -36.58 | 214 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.65 | -7.02 | -48.38 | 494 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -53.57 | -99.21 | 5052 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.96 | -20.92 | -70.46 | 1199 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.27 | -37.52 | -94.37 | 2604 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.31 | -4.75 | -42.39 | 439 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.06 | -4.85 | -45.17 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.67 | -29.34 | -82.86 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.73 | -99.76 | 6319 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.96 | -29.36 | -93.06 | 2517 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.95 | -22.50 | -87.12 | 2004 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.77 | -29.46 | -92.01 | 2127 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.40 | -47.69 | -98.41 | 4006 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.87 | -42.88 | -91.07 | 2210 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.67 | -27.75 | -66.88 | 774 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.59 | -20.24 | -67.83 | 1072 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.01 | -16.79 | -87.34 | 1870 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -45.41 | -98.34 | 4371 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.45 | -99.92 | 7862 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.20 | -5.56 | -42.40 | 201 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.08 | -5.40 | -45.78 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T23:00 | Stochastic reversion · 1h | sell | DOGE-USD | 2.81 | 0.05 | exit signal |
| 2026-12-16T23:00 | VWAP reversion · 1h | sell | XRP-USD | 18.47 | 0.14 | exit signal |
| 2026-12-16T23:00 | VWAP reversion · 1h | sell | DOGE-USD | 18.48 | 0.09 | exit signal |
| 2026-12-16T21:00 | VWAP reversion · 1h | sell | ETH-USD | 18.64 | 0.42 | exit signal |
| 2026-12-16T20:55 | Day trade: Stocks in Play ORB | sell | TECL | 22.78 | 0.32 | target is flat |
| 2026-12-16T20:55 | Day trade: Stocks in Play ORB | sell | SOXL | 23.16 | 0.70 | target is flat |
| 2026-12-16T20:55 | Day trade: Stocks in Play ORB | sell | BITX | 22.49 | -0.01 | target is flat |
| 2026-12-16T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | TQQQ | 88.23 | -0.20 | target is flat |
| 2026-12-16T20:55 | Agent (aggressive) | sell | SQQQ | 79.26 | -0.85 | selected signal exited |
| 2026-12-16T20:55 | Agent | sell | SQQQ | 29.80 | -0.35 | selected signal exited |
| 2026-12-16T20:55 | Opening range 30m | sell | UPRO | 12.28 | 0.23 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | TNA | 11.57 | 0.11 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | SPY | 12.15 | 0.07 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | MSFT | 12.16 | -0.02 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | LABU | 12.29 | 0.21 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | IWM | 12.12 | 0.03 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | GOOGL | 12.20 | 0.10 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | UPRO | 8.36 | 0.16 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | TNA | 10.58 | 0.04 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | SPY | 8.27 | 0.05 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | MSFT | 8.18 | -0.05 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | LABU | 8.28 | 0.16 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | IWM | 10.60 | 0.04 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | GOOGL | 8.32 | 0.07 | end-of-day flatten |
| 2026-12-16T20:35 | Opening range 30m | buy | MSFT | 10.21 | — | rebalance up |
| 2026-12-16T20:35 | Opening range 30m | sell | AAPL | 10.51 | -0.04 | stop-loss |
| 2026-12-16T20:35 | Opening range 15m | buy | TNA | 4.66 | — | rebalance up |
| 2026-12-16T20:35 | Opening range 15m | sell | AAPL | 8.18 | -0.05 | stop-loss |
| 2026-12-16T20:30 | Agent (rotation) | buy | SOXL | 7.57 | — | entry |
| 2026-12-16T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | TQQQ | 88.43 | — | entry |
| 2026-12-16T20:30 | Stochastic reversion · 1h | sell | LABU | 3.56 | 0.03 | exit signal |
| 2026-12-16T20:30 | Three white soldiers · 1h | buy | SOXL | 24.04 | — | entry signal |
| 2026-12-16T20:30 | Bollinger breakout · 1h | buy | SOXL | 15.46 | — | entry signal |
| 2026-12-16T20:30 | Donchian 20/10 · 1h | buy | SOXL | 14.02 | — | entry signal |
| 2026-12-16T20:30 | OBV trend · 1h | buy | PLTR | 13.58 | — | entry signal |
| 2026-12-16T20:30 | OBV trend · 1h | buy | AMD | 13.58 | — | entry signal |
| 2026-12-16T20:30 | RSI momentum · 1h | buy | SOXL | 14.56 | — | entry signal |
| 2026-12-16T20:30 | RSI momentum · 1h | buy | PLTR | 14.97 | — | entry signal |
| 2026-12-16T20:30 | ROC + volume · 1h | sell | TSLA | 4.79 | -0.01 | exit signal |
| 2026-12-16T20:30 | ADX DI cross · 1h | buy | NVDA | 15.24 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 23:20:05.000111+00:00 -> 2026-12-16 23:30:05.000111+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
