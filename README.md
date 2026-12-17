# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T14:40:05.000128+00:00 · 101683 ticks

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
| Copy: Insider buying | 2026-12-17 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-16)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 23.77 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 6.8, PLTR 6.2, META 6.0, AMD 2.4, LABU 1.3, TQQQ 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 13830 decisions in 2616 calls, $0.1907 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T14:40 | 7 / 19 / 4 | cash |  |
| Breezy | 2026-12-17T14:40 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-17T14:40 | 6 / 22 / 2 | MSTR 68% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| MFI reversion | BITX | 2.02 | +9.11% | 8 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.82 | 14.82 | 0 | — | 4.84 | 1.66 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 5.70 | 1.31 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 102.44 | 2.44 | 36 | 52.8 | -2.94 | -0.23 | -20.83 | 25 |
| 4 | Gap and go | momentum | 101.45 | 1.45 | 280 | 32.5 | 10.97 | 3.32 | -4.07 | 212 |
| 5 | Three white soldiers · 1h | momentum | 101.04 | 1.04 | 35 | 25.7 | 5.08 | 1.87 | -4.14 | 22 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Daily: SMA 20/50 cross · AAPL | daily | 99.19 | -0.81 | 0 | — | -5.39 | -1.22 | -10.18 | 0 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.18 | -1.82 | 0 | — | -1.44 | -0.14 | -11.91 | 1 |
| 10 | Copy: Insider buying | copy | 97.30 | -2.70 | 85 | 44.7 | -0.99 | 0.03 | -13.58 | 68 |
| 11 | Hold SPY | benchmark | 95.54 | -4.46 | 0 | — | -8.00 | -1.86 | -11.08 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.68 | -2.55 | -3.80 | 1 |
| 13 | Agent (rotation) | meta | 92.74 | -7.26 | 349 | 32.1 | -9.83 | -1.75 | -12.80 | 223 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.82 | -9.18 | 223 | 31.8 | -6.12 | -4.74 | -7.39 | 49 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.10 | -9.90 | 0 | — | -11.36 | -2.27 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.55 | -10.45 | 57 | 24.6 | -16.26 | -2.40 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.29 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.88 | -2.50 | -11.12 | 1 |
| 19 | Trend pullback · 1h | trend | 85.56 | -14.44 | 135 | 22.2 | -9.69 | -6.90 | -10.55 | 23 |
| 20 | Opening range 30m | breakout | 85.07 | -14.93 | 619 | 35.2 | -5.39 | -1.56 | -10.11 | 484 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.96 | -1.19 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 82.41 | -17.59 | 101 | 19.8 | -14.48 | -4.05 | -17.42 | 66 |
| 23 | Agent (aggressive) | meta | 79.26 | -20.74 | 160 | 40.6 | -5.52 | -1.50 | -11.73 | 92 |
| 24 | Daily: Bullish score | daily | 78.47 | -21.53 | 27 | 22.2 | -15.03 | -3.85 | -15.36 | 19 |
| 25 | Agent | meta | 74.97 | -25.03 | 348 | 39.1 | -19.28 | -4.04 | -23.45 | 215 |
| 26 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.77 | -24.36 | 136 |
| 27 | Opening range 15m | breakout | 74.28 | -25.72 | 808 | 32.8 | -16.12 | -4.41 | -18.78 | 636 |
| 28 | Parabolic SAR · 1h | trend | 73.97 | -26.03 | 288 | 28.8 | -26.55 | -4.78 | -33.86 | 195 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 73.62 | -26.38 | 3 | 0.0 | -15.71 | -1.67 | -27.46 | 1 |
| 30 | Volume breakout · 1h | breakout | 73.12 | -26.88 | 240 | 34.2 | -19.33 | -8.40 | -19.42 | 52 |
| 31 | Connors RSI(2) · 1h | reversion | 71.86 | -28.14 | 294 | 39.5 | -14.08 | -6.88 | -14.08 | 70 |
| 32 | Keltner breakout · 1h | breakout | 69.52 | -30.48 | 183 | 24.6 | -29.58 | -6.68 | -31.74 | 135 |
| 33 | ADX DI cross · 1h | trend | 67.81 | -32.19 | 345 | 20.3 | -39.28 | -6.63 | -42.20 | 295 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.00 | -7.06 | -26.09 | 87 |
| 35 | Donchian 55/20 · 1h | breakout | 67.60 | -32.40 | 121 | 13.2 | -32.46 | -8.43 | -33.01 | 82 |
| 36 | Bollinger breakout · 1h | breakout | 65.05 | -34.95 | 266 | 24.8 | -32.88 | -7.03 | -37.53 | 192 |
| 37 | MACD zero-line · 1h | trend | 64.47 | -35.53 | 246 | 21.5 | -26.53 | -5.60 | -30.04 | 175 |
| 38 | Supertrend · 1h | trend | 64.44 | -35.56 | 274 | 21.5 | -33.33 | -5.49 | -37.87 | 193 |
| 39 | Daily: Momentum burst | daily | 63.62 | -36.38 | 41 | 14.6 | -37.78 | -5.11 | -38.38 | 31 |
| 40 | RSI momentum · 1h | momentum | 63.10 | -36.90 | 252 | 16.7 | -37.00 | -7.36 | -39.98 | 180 |
| 41 | Donchian 20/10 · 1h | breakout | 62.81 | -37.19 | 237 | 19.4 | -34.87 | -6.35 | -38.87 | 180 |
| 42 | Max aggression: 1-day momentum | meta | 62.67 | -37.33 | 45 | 28.9 | -50.29 | -2.48 | -61.17 | 35 |
| 43 | Stochastic reversion · 1h | reversion | 61.12 | -38.88 | 582 | 36.4 | -36.81 | -3.71 | -41.72 | 445 |
| 44 | EMA 20/50 cross · 1h | trend | 60.77 | -39.23 | 172 | 9.9 | -34.33 | -8.42 | -35.50 | 115 |
| 45 | Max aggression: 5-day momentum | meta | 59.94 | -40.06 | 36 | 33.3 | -60.58 | -2.71 | -70.02 | 24 |
| 46 | Heikin-Ashi · 1h | trend | 58.35 | -41.65 | 735 | 24.5 | -41.86 | -6.74 | -45.00 | 616 |
| 47 | Hold BTC | benchmark | 58.26 | -41.74 | 7 | 14.3 | -44.71 | -5.00 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 57.22 | -42.78 | 226 | 13.7 | -39.86 | -8.43 | -41.03 | 143 |
| 49 | ROC + volume · 1h | momentum | 57.16 | -42.84 | 583 | 26.8 | -40.06 | -6.63 | -44.51 | 312 |
| 50 | OBV trend · 1h | momentum | 55.63 | -44.37 | 439 | 18.9 | -45.60 | -9.69 | -46.57 | 210 |
| 51 | EMA 9/21 cross · 1h | trend | 54.99 | -45.01 | 384 | 13.5 | -38.97 | -7.41 | -42.26 | 278 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.14 | -9.03 | -62.13 | 673 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.37 | -8.58 | -57.55 | 592 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.05 | -35.71 | -99.08 | 5432 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.32 | -26.21 | -84.26 | 1375 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.57 | -35.62 | -92.89 | 2259 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.55 | -24.22 | -90.12 | 1815 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.15 | -28.17 | -89.57 | 2126 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.69 | -22.67 | -84.29 | 1716 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.59 | -37.98 | -97.68 | 3278 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.89 | -38.67 | -95.95 | 3177 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.27 | -31.52 | -92.27 | 2103 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.58 | -27.06 | -79.30 | 1473 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -50.03 | -99.74 | 6188 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -51.57 | -7.56 | -54.87 | 500 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.85 | -28.95 | -92.14 | 2382 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -31.99 | -93.09 | 2921 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.90 | -99.77 | 5823 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.02 | -34.21 | -92.15 | 2103 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.17 | -20.82 | -52.37 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.64 | -23.26 | -82.78 | 1800 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.02 | -10.69 | -62.57 | 1161 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.63 | -44.06 | -96.63 | 3029 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.91 | -3.15 | -41.17 | 203 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.55 | -6.09 | -48.15 | 493 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -49.98 | -99.18 | 5015 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.01 | -20.73 | -70.01 | 1213 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.11 | -35.96 | -94.14 | 2603 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.26 | -4.06 | -42.62 | 436 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.41 | -4.06 | -45.17 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.22 | -27.74 | -82.47 | 1540 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -54.37 | -99.75 | 6300 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.59 | -27.71 | -92.72 | 2491 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.74 | -21.99 | -86.90 | 1993 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.71 | -28.70 | -91.93 | 2118 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -44.62 | -98.36 | 3980 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.56 | -38.79 | -90.83 | 2208 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.94 | -27.54 | -66.94 | 785 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -65.49 | -17.82 | -66.77 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.90 | -16.47 | -87.25 | 1863 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -42.59 | -98.27 | 4353 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -94.11 | -99.92 | 7879 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.61 | -4.60 | -42.17 | 201 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.99 | -5.35 | -46.27 | 284 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T14:40 | Agent (rotation) | buy | UPRO | 3.86 | — | entry |
| 2026-12-17T14:40 | Agent (rotation) | buy | TQQQ | 3.86 | — | entry |
| 2026-12-17T14:40 | Agent (rotation) | buy | TECL | 3.86 | — | entry |
| 2026-12-17T14:40 | Agent (rotation) | buy | SPY | 3.86 | — | entry |
| 2026-12-17T14:40 | Agent (rotation) | buy | QQQ | 3.86 | — | entry |
| 2026-12-17T14:40 | Agent (rotation) | buy | META | 3.86 | — | entry |
| 2026-12-17T14:40 | Day trade: Stocks in Play ORB | buy | TNA | 22.72 | — | entry |
| 2026-12-17T14:40 | Day trade: Stocks in Play ORB | buy | TECL | 22.72 | — | entry |
| 2026-12-17T14:40 | Day trade: Stocks in Play ORB | buy | SPY | 22.72 | — | entry |
| 2026-12-17T14:40 | Day trade: Stocks in Play ORB | buy | IWM | 22.72 | — | entry |
| 2026-12-17T14:40 | Gap and go | buy | UPRO | 12.69 | — | entry signal |
| 2026-12-17T14:40 | Gap and go | buy | TQQQ | 12.69 | — | entry signal |
| 2026-12-17T14:40 | Gap and go | buy | TECL | 12.69 | — | entry signal |
| 2026-12-17T14:40 | Gap and go | buy | SPY | 12.69 | — | entry signal |
| 2026-12-17T14:40 | Gap and go | buy | SOXL | 12.69 | — | entry signal |
| 2026-12-17T14:40 | Gap and go | buy | QQQ | 12.69 | — | entry signal |
| 2026-12-17T14:40 | Gap and go | buy | NVDA | 12.69 | — | entry signal |
| 2026-12-17T14:40 | Gap and go | buy | META | 12.69 | — | entry signal |
| 2026-12-17T14:35 | Max aggression: 5-day momentum | buy | SOXL | 59.60 | — | entry |
| 2026-12-17T14:35 | Max aggression: 1-day momentum | buy | SOXL | 62.32 | — | entry |
| 2026-12-17T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | TQQQ | 89.09 | — | entry |
| 2026-12-17T14:35 | Daily: Bullish score | buy | PLTR | 19.59 | — | entry |
| 2026-12-17T14:35 | Daily: Momentum burst | buy | TECL | 15.90 | — | entry |
| 2026-12-17T14:35 | Daily: Momentum burst | buy | SOXL | 15.90 | — | entry |
| 2026-12-17T14:35 | Daily: Momentum burst | buy | AMD | 15.90 | — | entry |
| 2026-12-17T14:35 | Daily: Momentum burst | sell | SQQQ | 16.74 | -0.52 | target is flat |
| 2026-12-17T14:35 | Stochastic reversion · 1h | buy | MSFT | 3.18 | — | rebalance up |
| 2026-12-17T14:35 | Connors RSI(2) · 1h | sell | SQQQ | 17.11 | -1.15 | stop-loss |
| 2026-12-17T14:35 | Volume breakout · 1h | sell | AMD | 19.04 | 1.01 | target is flat |
| 2026-12-17T14:35 | Keltner breakout · 1h | buy | ETH-USD | 2.73 | — | rebalance up |
| 2026-12-17T14:35 | Keltner breakout · 1h | buy | DOGE-USD | 3.67 | — | rebalance up |
| 2026-12-17T14:35 | Bollinger breakout · 1h | buy | DOGE-USD | 8.00 | — | rebalance up |
| 2026-12-17T14:35 | Bollinger breakout · 1h | sell | SOXL | 4.32 | 0.47 | rebalance down |
| 2026-12-17T14:35 | Bollinger breakout · 1h | sell | AMD | 3.68 | 0.30 | rebalance down |
| 2026-12-17T14:35 | Donchian 55/20 · 1h | buy | XRP-USD | 10.80 | — | rebalance up |
| 2026-12-17T14:35 | Donchian 55/20 · 1h | sell | SQQQ | 16.20 | -0.94 | stop-loss |
| 2026-12-17T14:35 | Donchian 20/10 · 1h | buy | XRP-USD | 6.96 | — | entry |
| 2026-12-17T14:35 | Donchian 20/10 · 1h | buy | SOL-USD | 6.97 | — | entry |
| 2026-12-17T14:35 | Donchian 20/10 · 1h | buy | ETH-USD | 6.97 | — | entry |
| 2026-12-17T14:35 | Donchian 20/10 · 1h | buy | DOGE-USD | 6.97 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 14:40:05.000128+00:00 -> 2026-12-17 14:50:05.000128+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
