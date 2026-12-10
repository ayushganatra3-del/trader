# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T15:20:05.000123+00:00 · 91736 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.23 (-24.77%)

Closed trades 318, win rate 37.7%, fees £8.11, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 14.92 | -0.07 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-10 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, TEAM 12%, HOOD 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-09)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 28.87 · VIX 20.73 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.7, LABU 5.2, AAPL 4.4, SQQQ 4.2, META 4.1, AMZN 3.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 17370 decisions in 2724 calls, $0.2327 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T15:20 | 1 / 9 / 21 | cash |  |
| Breezy | 2026-12-10T15:20 | 0 / 26 / 5 | cash |  |
| Boozy | 2026-12-10T15:20 | 3 / 24 / 4 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.33 | +5.13% | 14 |
| Stochastic reversion | AMZN | 2.27 | +1.11% | 13 |
| Stochastic reversion | LABU | 2.24 | +11.27% | 13 |
| Z-score reversion | PLTR | 2.24 | +2.24% | 5 |
| Stochastic reversion | PLTR | 2.10 | +3.94% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.86 | 14.86 | 0 | — | 10.39 | 3.46 | -4.89 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.56 | 1.81 | -14.37 | 28 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.10 | 4.10 | 0 | — | 4.22 | 1.07 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.30 | 0.30 | 266 | 32.3 | 8.44 | 2.74 | -4.07 | 201 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.16 | -1.84 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Copy: Insider buying | copy | 95.61 | -4.39 | 77 | 48.1 | 2.96 | 0.65 | -13.09 | 71 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.86 | -4.73 | -6.01 | 1 |
| 12 | Hold SPY | benchmark | 94.84 | -5.16 | 0 | — | -7.98 | -2.02 | -11.46 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -6.77 | -7.83 | -7.17 | 44 |
| 14 | Copy: Congress Democrats (NANC) | copy | 91.23 | -8.77 | 0 | — | -11.38 | -2.35 | -16.12 | 1 |
| 15 | Agent (rotation) | meta | 90.85 | -9.15 | 325 | 32.9 | -2.39 | -0.56 | -8.53 | 234 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.41 | -24.11 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.71 | -4.68 | -17.19 | 1 |
| 19 | Trend pullback · 1h | trend | 87.06 | -12.94 | 130 | 22.3 | -5.10 | -3.99 | -7.26 | 21 |
| 20 | Opening range 30m | breakout | 85.56 | -14.44 | 577 | 35.0 | -3.99 | -1.06 | -10.11 | 490 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -13.88 | -5.00 | -14.50 | 57 |
| 23 | Daily: Bullish score | daily | 80.73 | -19.27 | 26 | 23.1 | -16.79 | -4.29 | -18.05 | 18 |
| 24 | Agent (aggressive) | meta | 80.03 | -19.97 | 146 | 39.0 | -4.68 | -1.23 | -11.99 | 95 |
| 25 | VWAP reversion · 1h | reversion | 76.15 | -23.85 | 213 | 40.4 | -22.48 | -3.98 | -25.13 | 153 |
| 26 | Opening range 15m | breakout | 75.76 | -24.24 | 754 | 32.9 | -16.23 | -4.26 | -17.19 | 655 |
| 27 | Agent | meta | 75.23 | -24.77 | 318 | 37.7 | -21.43 | -4.56 | -23.45 | 220 |
| 28 | Connors RSI(2) · 1h | reversion | 73.06 | -26.94 | 278 | 39.6 | -16.76 | -6.78 | -18.01 | 72 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.54 | -27.46 | 3 | 0.0 | -20.45 | -2.33 | -30.16 | 1 |
| 30 | Max aggression: 5-day momentum | meta | 72.39 | -27.61 | 31 | 38.7 | -58.50 | -2.72 | -67.33 | 22 |
| 31 | Parabolic SAR · 1h | trend | 72.34 | -27.66 | 272 | 30.1 | -28.19 | -6.00 | -28.43 | 190 |
| 32 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -19.85 | -8.56 | -20.26 | 57 |
| 33 | Ichimoku · 1h | trend | 69.29 | -30.71 | 140 | 15.0 | -27.20 | -6.65 | -27.20 | 95 |
| 34 | Keltner breakout · 1h | breakout | 69.03 | -30.97 | 178 | 24.7 | -29.73 | -6.78 | -29.73 | 146 |
| 35 | ADX DI cross · 1h | trend | 68.58 | -31.42 | 325 | 21.2 | -40.35 | -7.07 | -40.35 | 307 |
| 36 | Donchian 55/20 · 1h | breakout | 68.57 | -31.43 | 115 | 13.0 | -33.11 | -8.13 | -33.15 | 79 |
| 37 | Daily: Momentum burst | daily | 66.83 | -33.17 | 36 | 16.7 | -34.81 | -4.69 | -34.95 | 31 |
| 38 | Supertrend · 1h | trend | 65.11 | -34.89 | 259 | 21.6 | -38.20 | -6.53 | -38.21 | 216 |
| 39 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -60.38 | -3.84 | -63.11 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 62.20 | -37.80 | 258 | 24.8 | -35.24 | -8.50 | -35.75 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.57 | -7.50 | -32.58 | 189 |
| 42 | RSI momentum · 1h | momentum | 60.97 | -39.03 | 242 | 16.9 | -40.86 | -8.23 | -41.48 | 186 |
| 43 | Stochastic reversion · 1h | reversion | 60.93 | -39.07 | 513 | 37.4 | -38.96 | -4.01 | -41.57 | 431 |
| 44 | Hold BTC | benchmark | 60.61 | -39.39 | 6 | 0.0 | -42.44 | -4.78 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 60.07 | -39.93 | 164 | 8.5 | -36.07 | -8.72 | -36.11 | 117 |
| 46 | Donchian 20/10 · 1h | breakout | 60.06 | -39.94 | 226 | 19.5 | -37.38 | -7.23 | -37.76 | 181 |
| 47 | Heikin-Ashi · 1h | trend | 59.13 | -40.87 | 687 | 25.2 | -43.22 | -7.48 | -44.33 | 604 |
| 48 | Triple EMA stack · 1h | trend | 57.88 | -42.12 | 215 | 14.4 | -38.98 | -9.23 | -39.74 | 146 |
| 49 | OBV trend · 1h | momentum | 57.61 | -42.39 | 408 | 19.4 | -43.33 | -9.99 | -43.33 | 210 |
| 50 | ROC + volume · 1h | momentum | 56.82 | -43.19 | 556 | 27.2 | -38.41 | -6.74 | -38.41 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 56.47 | -43.53 | 364 | 14.0 | -39.94 | -8.10 | -40.09 | 289 |
| 52 | MACD cross · 1h | trend | 53.53 | -46.47 | 584 | 22.4 | -53.06 | -8.37 | -55.55 | 495 |
| 53 | MFI reversion · 1h | reversion | 53.01 | -46.98 | 653 | 32.6 | -39.93 | -5.57 | -44.26 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.89 | -9.11 | -57.31 | 672 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.00 | -9.14 | -58.40 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.03 | -37.45 | -99.03 | 5399 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.05 | -29.89 | -84.07 | 1384 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.48 | -41.34 | -93.49 | 2323 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.76 | -26.28 | -90.80 | 1851 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.89 | -30.07 | -89.89 | 2168 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.91 | -25.73 | -85.91 | 1797 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -42.59 | -97.89 | 3328 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.00 | -42.52 | -96.00 | 3224 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.73 | -33.17 | -92.75 | 2166 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.32 | -28.77 | -79.32 | 1492 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -54.81 | -99.73 | 6234 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.92 | -32.40 | -92.92 | 2451 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.76 | -35.40 | -93.76 | 3003 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.46 | -99.78 | 5874 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.51 | -37.18 | -92.52 | 2141 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.99 | -18.43 | -50.01 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.95 | -22.68 | -81.96 | 1745 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.07 | -11.59 | -60.07 | 1141 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.80 | -47.72 | -96.80 | 3055 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -20.50 | -2.29 | -29.65 | 167 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.49 | -6.90 | -49.75 | 493 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -53.86 | -99.20 | 5087 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.57 | -21.65 | -70.58 | 1204 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.19 | -38.37 | -94.19 | 2636 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.65 | -4.65 | -43.16 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.68 | -4.66 | -47.98 | 260 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.95 | -28.90 | -82.95 | 1581 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.09 | -99.75 | 6387 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.81 | -29.45 | -92.82 | 2508 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.08 | -21.48 | -86.08 | 2032 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.80 | -28.92 | -91.83 | 2124 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.82 | -98.37 | 4017 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.52 | -42.13 | -90.52 | 2199 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.17 | -27.28 | -66.19 | 760 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.93 | -19.93 | -69.03 | 1093 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.26 | -16.69 | -86.35 | 1809 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.29 | -47.89 | -98.29 | 4390 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -91.38 | -99.91 | 7963 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.82 | -5.51 | -47.88 | 283 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T15:20 | Agent (rotation) | buy | SQQQ | 7.57 | — | following Bollinger reversion |
| 2026-12-10T15:20 | Day trade: Open breakout · TQQQ/SQQQ | sell | TQQQ | 110.27 | -4.67 | target is flat |
| 2026-12-10T15:20 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 90.14 | -2.27 | target is flat |
| 2026-12-10T15:20 | Opening range 30m | buy | SQQQ | 21.39 | — | entry signal |
| 2026-12-10T15:20 | Opening range 15m | buy | SQQQ | 18.94 | — | entry signal |
| 2026-12-10T15:20 | Gap and go | buy | SQQQ | 25.08 | — | entry signal |
| 2026-12-10T15:15 | Agent (aggressive) | sell | SQQQ | 40.48 | 0.93 | selected signal exited |
| 2026-12-10T15:15 | Agent | sell | SQQQ | 15.34 | 0.35 | selected signal exited |
| 2026-12-10T15:15 | ROC + volume · 1h | sell | MSTR | 14.19 | -0.30 | target is flat |
| 2026-12-10T15:10 | MACD cross · 1h | buy | COIN | 2.70 | — | rebalance up |
| 2026-12-10T15:05 | Day trade: Stocks in Play ORB | sell | TECL | 22.56 | -0.67 | target is flat |
| 2026-12-10T15:05 | Keltner breakout · 1h | sell | COIN | 17.11 | -0.66 | stop-loss |
| 2026-12-10T15:05 | Bollinger breakout · 1h | sell | MSTR | 15.55 | -0.63 | stop-loss |
| 2026-12-10T15:05 | Bollinger breakout · 1h | sell | COIN | 15.79 | -0.42 | stop-loss |
| 2026-12-10T15:05 | Donchian 20/10 · 1h | sell | COIN | 14.86 | -0.44 | stop-loss |
| 2026-12-10T15:05 | RSI momentum · 1h | sell | COIN | 15.06 | -0.42 | stop-loss |
| 2026-12-10T15:05 | ROC + volume · 1h | sell | COIN | 14.20 | -0.32 | stop-loss |
| 2026-12-10T15:05 | MACD zero-line · 1h | sell | COIN | 15.20 | -0.56 | stop-loss |
| 2026-12-10T15:00 | Keltner breakout · 1h | buy | COIN | 3.46 | — | rebalance up |
| 2026-12-10T15:00 | ROC + volume · 1h | sell | ETHU | 14.21 | -0.40 | stop-loss |
| 2026-12-10T14:55 | Day trade: Stocks in Play ORB | sell | SOXL | 23.29 | 0.11 | target is flat |
| 2026-12-10T14:50 | Day trade: Stocks in Play ORB | buy | SOXL | 23.18 | — | entry |
| 2026-12-10T14:50 | Day trade: Stocks in Play ORB | sell | UPRO | 23.11 | -0.12 | target is flat |
| 2026-12-10T14:50 | Day trade: Stocks in Play ORB | sell | SPY | 23.17 | -0.06 | target is flat |
| 2026-12-10T14:50 | Agent (aggressive) | buy | SQQQ | 39.55 | — | following Bollinger reversion |
| 2026-12-10T14:50 | Agent | buy | SQQQ | 14.99 | — | following Bollinger reversion |
| 2026-12-10T14:50 | Agent | buy | LABU | 14.99 | — | following Stochastic reversion |
| 2026-12-10T14:50 | Volume breakout · 1h | sell | COIN | 18.01 | -0.65 | target is flat |
| 2026-12-10T14:50 | Opening range 15m | buy | TSLA | 18.98 | — | entry signal |
| 2026-12-10T14:40 | Day trade: Stocks in Play ORB | buy | UPRO | 23.23 | — | entry |
| 2026-12-10T14:40 | Day trade: Stocks in Play ORB | buy | TECL | 23.23 | — | entry |
| 2026-12-10T14:40 | Day trade: Stocks in Play ORB | buy | SPY | 23.23 | — | entry |
| 2026-12-10T14:40 | Day trade: Open breakout · TQQQ/SQQQ | buy | TQQQ | 114.94 | — | entry |
| 2026-12-10T14:40 | MFI reversion · 1h | sell | SQQQ | 13.13 | -0.43 | stop-loss |
| 2026-12-10T14:40 | Volume breakout · 1h | sell | MSTR | 17.64 | -0.65 | target is flat |
| 2026-12-10T14:40 | ADX DI cross · 1h | buy | PLTR | 4.87 | — | rebalance up |
| 2026-12-10T14:40 | ADX DI cross · 1h | buy | MSTR | 5.27 | — | rebalance up |
| 2026-12-10T14:40 | ADX DI cross · 1h | buy | COIN | 5.12 | — | rebalance up |
| 2026-12-10T14:40 | ADX DI cross · 1h | buy | AAPL | 4.99 | — | rebalance up |
| 2026-12-10T14:40 | ADX DI cross · 1h | sell | SQQQ | 11.23 | -0.45 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 15:20:05.000123+00:00 -> 2026-12-10 15:30:05.000123+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
