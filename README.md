# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T20:50:05.000123+00:00 · 100622 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.17 (-24.83%)

Closed trades 347, win rate 39.2%, fees £8.74, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 30.01 | -0.15 |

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

### Market regime (QQQ, 2026-12-15)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 32.04 · VIX 25.40 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.3, META 5.4, PLTR 4.6, LABU 0.5, ETHU 0.5, MSTR 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 46755 decisions in 3714 calls, $0.5755 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T20:50 | 2 / 14 / 14 | AMD 18% |  |
| Breezy | 2026-12-16T20:50 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-16T20:50 | 4 / 25 / 1 | COIN 58% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.65 | 14.65 | 0 | — | 4.63 | 1.61 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 11.26 | 2.18 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 102.44 | 2.44 | 36 | 52.8 | -2.94 | -0.23 | -20.83 | 25 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 10.85 | 3.31 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.01 | -0.99 | 0 | — | -5.76 | -1.33 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.67 | -3.33 | 0 | — | -3.00 | -0.47 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.04 | -3.96 | 35 | 25.7 | 0.08 | 0.10 | -4.14 | 22 |
| 10 | Copy: Insider buying | copy | 95.84 | -4.16 | 85 | 44.7 | -2.50 | -0.22 | -13.58 | 67 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.77 | -2.62 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 94.08 | -5.92 | 0 | — | -9.84 | -2.39 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.69 | -9.31 | 349 | 32.1 | -12.51 | -2.52 | -12.99 | 212 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.59 | -9.41 | 220 | 31.4 | -7.04 | -5.84 | -8.01 | 45 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.24 | -9.76 | 0 | — | -11.26 | -2.26 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.76 | -12.24 | 33 | 18.2 | -9.67 | -7.63 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.13 | -2.57 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.03 | -14.97 | 612 | 34.6 | -5.40 | -1.58 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 84.93 | -15.07 | 135 | 22.2 | -10.36 | -7.80 | -10.55 | 23 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.21 | -1.22 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 80.87 | -19.13 | 101 | 19.8 | -15.04 | -4.81 | -16.23 | 65 |
| 23 | Agent (aggressive) | meta | 79.81 | -20.19 | 159 | 40.9 | -4.86 | -1.32 | -11.73 | 92 |
| 24 | Daily: Bullish score | daily | 79.27 | -20.73 | 27 | 22.2 | -15.06 | -3.82 | -15.43 | 18 |
| 25 | Agent | meta | 75.17 | -24.83 | 347 | 39.2 | -19.15 | -4.04 | -23.45 | 214 |
| 26 | VWAP reversion · 1h | reversion | 74.42 | -25.58 | 236 | 39.8 | -22.25 | -3.94 | -24.36 | 138 |
| 27 | Opening range 15m | breakout | 74.25 | -25.75 | 801 | 32.3 | -16.19 | -4.47 | -18.79 | 639 |
| 28 | Copy: Cathie Wood (ARKK) | copy | 73.85 | -26.15 | 3 | 0.0 | -15.50 | -1.66 | -27.46 | 1 |
| 29 | Connors RSI(2) · 1h | reversion | 72.98 | -27.02 | 293 | 39.6 | -12.77 | -6.50 | -13.91 | 70 |
| 30 | Volume breakout · 1h | breakout | 72.19 | -27.81 | 239 | 33.9 | -19.08 | -8.33 | -19.43 | 53 |
| 31 | Parabolic SAR · 1h | trend | 70.31 | -29.69 | 288 | 28.8 | -29.95 | -6.29 | -33.64 | 194 |
| 32 | Keltner breakout · 1h | breakout | 68.52 | -31.48 | 182 | 24.7 | -31.30 | -7.08 | -32.57 | 133 |
| 33 | Donchian 55/20 · 1h | breakout | 68.02 | -31.98 | 120 | 13.3 | -32.07 | -8.37 | -32.84 | 79 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.38 | -7.15 | -27.53 | 91 |
| 35 | ADX DI cross · 1h | trend | 65.46 | -34.54 | 345 | 20.3 | -41.63 | -7.33 | -42.98 | 286 |
| 36 | Daily: Momentum burst | daily | 64.67 | -35.33 | 40 | 15.0 | -37.10 | -5.02 | -37.69 | 31 |
| 37 | Supertrend · 1h | trend | 62.47 | -37.53 | 274 | 21.5 | -34.88 | -6.01 | -37.87 | 189 |
| 38 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -56.06 | -3.25 | -61.17 | 35 |
| 39 | Bollinger breakout · 1h | breakout | 61.77 | -38.23 | 266 | 24.8 | -35.69 | -8.71 | -37.53 | 189 |
| 40 | MACD zero-line · 1h | trend | 61.17 | -38.83 | 246 | 21.5 | -28.77 | -6.59 | -30.05 | 170 |
| 41 | RSI momentum · 1h | momentum | 59.70 | -40.30 | 252 | 16.7 | -39.06 | -7.83 | -39.59 | 178 |
| 42 | Max aggression: 5-day momentum ⏸ | meta | 59.60 | -40.40 | 36 | 33.3 | -66.18 | -3.46 | -70.70 | 24 |
| 43 | Donchian 20/10 · 1h | breakout | 59.52 | -40.48 | 237 | 19.4 | -36.73 | -7.11 | -38.87 | 175 |
| 44 | Stochastic reversion · 1h | reversion | 59.29 | -40.71 | 577 | 35.9 | -39.76 | -4.25 | -41.91 | 447 |
| 45 | EMA 20/50 cross · 1h | trend | 59.27 | -40.73 | 172 | 9.9 | -37.70 | -8.83 | -38.17 | 113 |
| 46 | Hold BTC | benchmark | 56.35 | -43.65 | 7 | 14.3 | -47.00 | -5.44 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 55.78 | -44.22 | 734 | 24.4 | -44.69 | -7.81 | -45.39 | 613 |
| 48 | Triple EMA stack · 1h | trend | 55.78 | -44.22 | 226 | 13.7 | -40.46 | -8.28 | -40.81 | 149 |
| 49 | OBV trend · 1h | momentum | 54.26 | -45.74 | 439 | 18.9 | -45.57 | -9.72 | -45.61 | 205 |
| 50 | ROC + volume · 1h | momentum | 54.16 | -45.84 | 582 | 26.6 | -42.60 | -7.75 | -44.29 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 53.47 | -46.53 | 383 | 13.3 | -41.56 | -8.35 | -42.80 | 278 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.29 | -10.07 | -62.34 | 672 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.90 | -9.33 | -57.25 | 599 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.11 | -39.40 | -99.12 | 5414 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.25 | -30.26 | -84.52 | 1386 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.97 | -40.16 | -93.15 | 2263 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.37 | -26.82 | -90.54 | 1832 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.79 | -31.05 | -89.98 | 2136 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.83 | -23.28 | -84.34 | 1705 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.76 | -42.80 | -97.82 | 3294 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.10 | -42.47 | -96.19 | 3170 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.84 | -30.79 | -91.91 | 2072 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.94 | -28.39 | -79.69 | 1463 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.08 | -99.76 | 6236 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.00 | -8.50 | -55.27 | 500 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.28 | -31.56 | -92.42 | 2382 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.96 | -32.30 | -93.03 | 2902 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.66 | -99.78 | 5824 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.37 | -37.05 | -92.46 | 2121 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.06 | -21.32 | -52.24 | 641 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.63 | -24.04 | -83.02 | 1775 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -61.45 | -12.19 | -62.43 | 1159 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.66 | -46.39 | -96.71 | 3016 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.80 | -3.83 | -38.24 | 212 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.71 | -7.04 | -48.40 | 493 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -53.45 | -99.21 | 5052 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.77 | -20.59 | -70.46 | 1194 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.28 | -37.42 | -94.39 | 2602 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.52 | -4.78 | -42.39 | 439 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.82 | -4.98 | -45.17 | 270 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.57 | -29.20 | -82.82 | 1538 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.66 | -99.76 | 6320 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.95 | -29.35 | -93.06 | 2517 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.13 | -22.50 | -87.32 | 2011 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.76 | -29.42 | -92.01 | 2114 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.40 | -47.77 | -98.42 | 4009 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.83 | -42.89 | -91.03 | 2205 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.76 | -27.85 | -67.01 | 770 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.67 | -20.24 | -67.92 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.05 | -16.80 | -87.38 | 1873 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -45.40 | -98.35 | 4374 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.73 | -99.92 | 7861 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.28 | -5.58 | -42.07 | 200 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.57 | -5.29 | -45.78 | 285 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-16T20:30 | MACD zero-line · 1h | buy | PLTR | 15.31 | — | entry signal |
| 2026-12-16T20:30 | Triple EMA stack · 1h | buy | AMD | 13.95 | — | entry signal |
| 2026-12-16T20:30 | EMA 20/50 cross · 1h | buy | PLTR | 14.83 | — | entry signal |
| 2026-12-16T20:30 | EMA 20/50 cross · 1h | buy | AMD | 14.83 | — | entry signal |
| 2026-12-16T20:25 | Agent (rotation) | buy | NVDA | 7.57 | — | entry |
| 2026-12-16T20:25 | Three white soldiers · 1h | buy | NVDA | 24.03 | — | entry |
| 2026-12-16T20:25 | Volume breakout · 1h | buy | AMD | 18.03 | — | entry |
| 2026-12-16T20:25 | ROC + volume · 1h | buy | TSLA | 4.79 | — | entry |
| 2026-12-16T20:25 | ROC + volume · 1h | buy | TQQQ | 9.02 | — | entry |
| 2026-12-16T20:25 | ROC + volume · 1h | sell | PLTR | 4.43 | 0.04 | rebalance down |
| 2026-12-16T20:25 | ROC + volume · 1h | sell | META | 4.44 | 0.02 | rebalance down |
| 2026-12-16T20:00 | VWAP reversion · 1h | sell | BTC-USD | 18.59 | 0.27 | exit signal |
| 2026-12-16T19:55 | Agent (rotation) | sell | NVDA | 7.58 | 0.01 | selected signal exited |
| 2026-12-16T19:55 | Three white soldiers · 1h | sell | NVDA | 24.06 | 0.04 | target is flat |
| 2026-12-16T19:55 | Volume breakout · 1h | sell | AMD | 17.98 | -0.07 | target is flat |
| 2026-12-16T19:55 | OBV trend · 1h | sell | SQQQ | 13.39 | -0.20 | target is flat |
| 2026-12-16T19:55 | ROC + volume · 1h | buy | PLTR | 4.47 | — | rebalance up |
| 2026-12-16T19:55 | ROC + volume · 1h | buy | META | 4.47 | — | rebalance up |
| 2026-12-16T19:55 | ROC + volume · 1h | sell | TSLA | 4.95 | -0.02 | target is flat |
| 2026-12-16T19:55 | ROC + volume · 1h | sell | TQQQ | 8.94 | -0.04 | target is flat |
| 2026-12-16T19:50 | Day trade: Stocks in Play ORB | buy | BITX | 22.50 | — | entry |
| 2026-12-16T19:30 | Agent (rotation) | buy | NVDA | 7.57 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | buy | XRP-USD | 3.12 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | buy | SOL-USD | 3.12 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 20:50:05.000123+00:00 -> 2026-12-16 21:00:05.000123+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
