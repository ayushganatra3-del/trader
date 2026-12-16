# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T19:50:05.000118+00:00 · 100562 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.30 (-24.70%)

Closed trades 347, win rate 39.2%, fees £8.74, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 30.13 | -0.02 |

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

Today: 41328 decisions in 3534 calls, $0.5123 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T19:50 | 9 / 20 / 1 | BITX 14% |  |
| Breezy | 2026-12-16T19:50 | 0 / 30 / 0 | cash |  |
| Boozy | 2026-12-16T19:50 | 9 / 21 / 0 | BITX 79% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.50 | 14.50 | 0 | — | 4.50 | 1.57 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 11.26 | 2.18 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 102.44 | 2.44 | 36 | 52.8 | 1.98 | 0.48 | -20.83 | 26 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 10.85 | 3.31 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.59 | -0.41 | 0 | — | -4.60 | -0.96 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.69 | -3.31 | 0 | — | -3.00 | -0.47 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 96.23 | -3.77 | 85 | 44.7 | -2.20 | -0.17 | -13.58 | 67 |
| 10 | Three white soldiers · 1h | momentum | 96.12 | -3.88 | 34 | 23.5 | 0.00 | 0.04 | -4.14 | 21 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -3.09 | -2.75 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 94.12 | -5.88 | 0 | — | -9.71 | -2.36 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.85 | -9.15 | 348 | 31.9 | -4.87 | -1.52 | -9.60 | 211 |
| 14 | Copy: Congress Democrats (NANC) | copy | 90.28 | -9.72 | 0 | — | -11.27 | -2.26 | -14.21 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 89.97 | -10.03 | 220 | 31.4 | -7.77 | -6.72 | -8.09 | 45 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -9.09 | -2.71 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.19 | -14.81 | 611 | 34.7 | -5.20 | -1.52 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 84.83 | -15.17 | 135 | 22.2 | -9.88 | -7.58 | -9.97 | 22 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -18.11 | -1.28 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 80.57 | -19.43 | 101 | 19.8 | -13.92 | -4.94 | -14.81 | 60 |
| 23 | Agent (aggressive) | meta | 80.15 | -19.85 | 159 | 40.9 | -4.48 | -1.20 | -11.73 | 92 |
| 24 | Daily: Bullish score | daily | 79.27 | -20.73 | 27 | 22.2 | -14.76 | -3.75 | -15.43 | 18 |
| 25 | Agent | meta | 75.30 | -24.70 | 347 | 39.2 | -19.02 | -4.00 | -23.45 | 214 |
| 26 | VWAP reversion · 1h | reversion | 74.52 | -25.48 | 235 | 39.6 | -22.16 | -3.91 | -24.36 | 138 |
| 27 | Opening range 15m | breakout | 74.40 | -25.60 | 800 | 32.4 | -16.39 | -4.54 | -18.79 | 640 |
| 28 | Copy: Cathie Wood (ARKK) | copy | 73.50 | -26.50 | 3 | 0.0 | -15.90 | -1.72 | -27.46 | 1 |
| 29 | Connors RSI(2) · 1h | reversion | 73.06 | -26.94 | 293 | 39.6 | -12.68 | -6.45 | -13.91 | 70 |
| 30 | Volume breakout · 1h | breakout | 72.13 | -27.87 | 238 | 34.0 | -19.38 | -8.51 | -19.43 | 53 |
| 31 | Parabolic SAR · 1h | trend | 69.59 | -30.41 | 288 | 28.8 | -30.68 | -6.52 | -33.65 | 194 |
| 32 | Keltner breakout · 1h | breakout | 68.26 | -31.74 | 182 | 24.7 | -29.75 | -6.78 | -30.84 | 137 |
| 33 | Donchian 55/20 · 1h | breakout | 68.02 | -31.98 | 120 | 13.3 | -32.11 | -8.33 | -32.86 | 80 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.71 | -7.11 | -26.86 | 92 |
| 35 | ADX DI cross · 1h | trend | 65.51 | -34.49 | 345 | 20.3 | -41.95 | -7.42 | -43.33 | 282 |
| 36 | Daily: Momentum burst | daily | 64.75 | -35.25 | 40 | 15.0 | -36.71 | -4.98 | -37.69 | 31 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -57.02 | -3.35 | -61.17 | 35 |
| 38 | Supertrend · 1h | trend | 62.08 | -37.91 | 274 | 21.5 | -36.09 | -6.31 | -38.40 | 191 |
| 39 | Bollinger breakout · 1h | breakout | 61.57 | -38.43 | 266 | 24.8 | -35.75 | -8.80 | -37.39 | 188 |
| 40 | MACD zero-line · 1h | trend | 60.70 | -39.30 | 246 | 21.5 | -29.50 | -6.89 | -30.22 | 170 |
| 41 | RSI momentum · 1h | momentum | 59.67 | -40.33 | 252 | 16.7 | -39.75 | -8.05 | -40.26 | 175 |
| 42 | Max aggression: 5-day momentum ⏸ | meta | 59.60 | -40.40 | 36 | 33.3 | -66.91 | -3.56 | -70.70 | 24 |
| 43 | Stochastic reversion · 1h | reversion | 59.26 | -40.74 | 576 | 35.9 | -39.73 | -4.24 | -41.87 | 449 |
| 44 | Donchian 20/10 · 1h | breakout | 59.26 | -40.74 | 237 | 19.4 | -36.84 | -7.20 | -38.71 | 174 |
| 45 | EMA 20/50 cross · 1h | trend | 59.26 | -40.74 | 172 | 9.9 | -38.57 | -8.07 | -39.02 | 112 |
| 46 | Hold BTC | benchmark | 56.35 | -43.65 | 7 | 14.3 | -46.82 | -5.44 | -51.56 | 1 |
| 47 | Triple EMA stack · 1h | trend | 55.69 | -44.31 | 226 | 13.7 | -39.59 | -8.18 | -39.89 | 147 |
| 48 | Heikin-Ashi · 1h | trend | 55.61 | -44.39 | 734 | 24.4 | -45.08 | -7.91 | -45.65 | 612 |
| 49 | OBV trend · 1h | momentum | 54.24 | -45.76 | 438 | 18.9 | -47.01 | -9.78 | -47.09 | 205 |
| 50 | ROC + volume · 1h | momentum | 53.78 | -46.22 | 579 | 26.8 | -42.99 | -7.86 | -44.27 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 53.23 | -46.77 | 383 | 13.3 | -42.46 | -8.36 | -43.38 | 281 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.51 | -10.15 | -62.45 | 675 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.85 | -9.61 | -58.18 | 600 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.11 | -39.41 | -99.13 | 5411 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.20 | -30.20 | -84.48 | 1384 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.96 | -40.14 | -93.12 | 2262 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.39 | -26.82 | -90.56 | 1833 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.82 | -31.09 | -90.00 | 2136 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.04 | -23.60 | -84.50 | 1705 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.80 | -42.86 | -97.85 | 3303 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.07 | -42.24 | -96.15 | 3167 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.85 | -30.96 | -91.94 | 2066 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.06 | -28.72 | -79.69 | 1463 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -53.99 | -99.75 | 6243 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.61 | -8.42 | -54.81 | 498 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.33 | -31.61 | -92.45 | 2384 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.01 | -32.54 | -93.06 | 2905 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.37 | -99.78 | 5811 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.37 | -37.00 | -92.47 | 2122 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.08 | -21.30 | -52.34 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.76 | -24.09 | -83.13 | 1783 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -62.24 | -12.22 | -63.12 | 1159 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.66 | -46.22 | -96.71 | 3006 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.56 | -3.52 | -36.07 | 219 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.51 | -6.99 | -48.21 | 487 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -53.38 | -99.22 | 5056 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.79 | -20.68 | -70.41 | 1191 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.29 | -37.47 | -94.41 | 2603 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.96 | -4.86 | -42.74 | 441 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.84 | -4.98 | -45.17 | 270 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.56 | -29.18 | -82.79 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.61 | -99.76 | 6337 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.93 | -29.34 | -93.05 | 2522 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.20 | -22.49 | -87.39 | 2034 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.96 | -29.41 | -92.19 | 2133 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.40 | -47.80 | -98.42 | 4011 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.90 | -42.88 | -91.10 | 2210 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.73 | -27.78 | -66.92 | 769 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.70 | -20.30 | -67.87 | 1068 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.11 | -16.82 | -87.45 | 1887 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.33 | -45.43 | -98.36 | 4384 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.78 | -99.92 | 7844 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.46 | -5.61 | -42.21 | 197 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.13 | -5.77 | -45.73 | 299 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T19:50 | Day trade: Stocks in Play ORB | buy | BITX | 22.50 | — | entry |
| 2026-12-16T19:30 | Agent (rotation) | buy | NVDA | 7.57 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | buy | XRP-USD | 3.12 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | buy | SOL-USD | 3.12 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | buy | ETHU | 3.12 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | buy | COIN | 3.12 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | buy | BITX | 3.12 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | sell | TQQQ | 3.80 | 0.14 | exit signal |
| 2026-12-16T19:30 | Stochastic reversion · 1h | sell | TECL | 3.65 | 0.13 | exit signal |
| 2026-12-16T19:30 | Stochastic reversion · 1h | sell | SOXL | 3.93 | 0.47 | exit signal |
| 2026-12-16T19:30 | Stochastic reversion · 1h | sell | QQQ | 3.51 | 0.05 | exit signal |
| 2026-12-16T19:30 | Stochastic reversion · 1h | sell | PLTR | 3.53 | 0.15 | exit signal |
| 2026-12-16T19:30 | Connors RSI(2) · 1h | buy | SQQQ | 18.25 | — | entry signal |
| 2026-12-16T19:30 | Three white soldiers · 1h | buy | NVDA | 24.02 | — | entry signal |
| 2026-12-16T19:30 | Volume breakout · 1h | buy | AMD | 18.04 | — | entry signal |
| 2026-12-16T19:30 | Squeeze breakout · 1h | buy | PLTR | 20.16 | — | entry signal |
| 2026-12-16T19:30 | Bollinger breakout · 1h | buy | PLTR | 15.40 | — | entry signal |
| 2026-12-16T19:30 | Donchian 20/10 · 1h | buy | PLTR | 14.83 | — | entry signal |
| 2026-12-16T19:30 | RSI momentum · 1h | sell | SQQQ | 14.44 | -0.45 | exit signal |
| 2026-12-16T19:30 | ROC + volume · 1h | buy | TSLA | 4.97 | — | entry signal |
| 2026-12-16T19:30 | ROC + volume · 1h | buy | TQQQ | 8.98 | — | entry signal |
| 2026-12-16T19:30 | ROC + volume · 1h | sell | PLTR | 4.55 | 0.05 | rebalance down |
| 2026-12-16T19:30 | ROC + volume · 1h | sell | META | 4.54 | 0.03 | rebalance down |
| 2026-12-16T19:30 | Trend pullback · 1h | sell | SQQQ | 20.90 | -0.36 | exit signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | UPRO | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | TQQQ | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | TNA | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | TECL | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | SPY | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | SOXL | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | QQQ | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | MSFT | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | LABU | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | IWM | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | GOOGL | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | sell | AMD | 9.73 | 0.40 | rebalance down |
| 2026-12-16T19:30 | Parabolic SAR · 1h | sell | SQQQ | 17.11 | -0.12 | exit signal |
| 2026-12-16T19:30 | Supertrend · 1h | buy | SOXL | 14.24 | — | entry signal |
| 2026-12-16T19:30 | MACD zero-line · 1h | buy | SOXL | 15.19 | — | entry signal |
| 2026-12-16T19:30 | Triple EMA stack · 1h | buy | PLTR | 13.93 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 19:50:05.000118+00:00 -> 2026-12-16 20:00:05.000118+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
