# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T21:05:05.000178+00:00 · 83225 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.65 (-23.35%)

Closed trades 285, win rate 36.8%, fees £7.53, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-03 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, ET 12%, BH 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-02)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.38 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, PLTR 6.4, AMZN 6.2, LABU 5.3, IWM 4.0, META 3.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 40287 decisions in 3201 calls, $0.4963 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T21:05 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-03T21:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-03T21:05 | 1 / 4 / 0 | ETH-USD 61% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.76 | +1.70% | 11 |
| CCI reversion | TNA | 3.50 | +7.76% | 12 |
| Stochastic reversion | LABU | 3.33 | +13.59% | 8 |
| Triple EMA stack | LABU | 3.27 | +11.89% | 9 |
| Williams %R | TNA | 3.13 | +6.80% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.97 | 20.97 | 30 | 63.3 | 24.68 | 3.67 | -7.40 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.28 | 16.28 | 0 | — | 13.90 | 4.68 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.55 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.49 | 4.49 | 71 | 46.5 | 11.88 | 1.82 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.64 | 3.64 | 0 | — | 3.13 | 0.94 | -6.60 | 0 |
| 6 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 7.11 | 2.34 | -4.07 | 206 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.39 | 0.40 | 0 | — | 1.65 | 0.48 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 98.19 | -1.81 | 288 | 34.7 | 5.81 | 1.92 | -4.98 | 200 |
| 11 | Hold SPY | benchmark | 98.08 | -1.92 | 0 | — | -4.37 | -1.05 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 96.95 | -3.05 | 48 | 27.1 | -4.53 | -0.48 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.23 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 190 | 33.2 | -2.21 | -2.25 | -4.79 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.53 | -5.47 | 0 | — | -8.45 | -1.72 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 93.15 | -6.85 | 29 | 41.4 | -37.45 | -1.22 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.16 | -9.84 | 547 | 36.4 | -0.81 | -0.15 | -10.32 | 534 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.38 | -10.76 | 20 |
| 20 | Trend pullback · 1h | trend | 88.43 | -11.57 | 126 | 23.0 | -4.32 | -3.39 | -6.20 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.89 | -16.11 | 22 | 18.2 | -17.57 | -4.18 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.70 | -3.51 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.14 | -5.65 | -16.02 | 65 |
| 26 | Opening range 15m | breakout | 80.24 | -19.76 | 713 | 33.9 | -12.82 | -3.39 | -19.41 | 691 |
| 27 | Parabolic SAR · 1h | trend | 80.14 | -19.86 | 242 | 31.4 | -24.25 | -5.68 | -27.54 | 186 |
| 28 | Max aggression: 1-day momentum | meta | 79.87 | -20.13 | 37 | 29.7 | -47.18 | -2.55 | -63.62 | 35 |
| 29 | Agent (aggressive) | meta | 79.13 | -20.87 | 130 | 36.9 | -12.86 | -3.14 | -17.16 | 95 |
| 30 | Volume breakout · 1h | breakout | 77.98 | -22.02 | 220 | 35.0 | -18.34 | -8.04 | -20.33 | 65 |
| 31 | Agent | meta | 76.65 | -23.35 | 285 | 36.8 | -24.09 | -5.15 | -26.65 | 216 |
| 32 | Keltner breakout · 1h | breakout | 76.35 | -23.65 | 158 | 24.1 | -20.83 | -5.11 | -23.35 | 141 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.06 | -23.94 | 3 | 0.0 | -18.34 | -2.05 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 75.07 | -24.93 | 289 | 21.5 | -36.44 | -6.51 | -40.29 | 286 |
| 35 | Daily: Momentum burst | daily | 74.76 | -25.24 | 32 | 18.8 | -28.26 | -3.69 | -35.32 | 27 |
| 36 | Donchian 55/20 · 1h | breakout | 74.67 | -25.33 | 101 | 11.9 | -27.30 | -7.27 | -28.58 | 78 |
| 37 | Connors RSI(2) · 1h | reversion | 74.54 | -25.46 | 266 | 39.5 | -15.60 | -7.02 | -15.84 | 68 |
| 38 | Ichimoku · 1h | trend | 73.93 | -26.07 | 128 | 15.6 | -25.37 | -6.26 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 69.95 | -30.05 | 235 | 19.1 | -34.89 | -6.29 | -38.37 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 67.55 | -32.45 | 232 | 24.1 | -31.34 | -8.19 | -32.53 | 194 |
| 41 | OBV trend · 1h | momentum | 67.43 | -32.57 | 356 | 19.1 | -36.64 | -9.03 | -38.23 | 204 |
| 42 | RSI momentum · 1h | momentum | 66.70 | -33.30 | 214 | 15.4 | -39.40 | -8.34 | -40.97 | 189 |
| 43 | ROC + volume · 1h | momentum | 64.92 | -35.08 | 510 | 27.8 | -31.26 | -5.57 | -35.36 | 312 |
| 44 | Triple EMA stack · 1h | trend | 64.90 | -35.10 | 188 | 14.4 | -34.32 | -8.16 | -36.17 | 150 |
| 45 | Donchian 20/10 · 1h | breakout | 64.85 | -35.15 | 201 | 17.4 | -35.30 | -7.46 | -40.28 | 188 |
| 46 | EMA 20/50 cross · 1h | trend | 64.67 | -35.33 | 145 | 9.7 | -33.40 | -9.21 | -34.42 | 112 |
| 47 | Stochastic reversion · 1h | reversion | 63.82 | -36.18 | 456 | 39.0 | -38.39 | -4.12 | -42.88 | 429 |
| 48 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -38.31 | -5.97 | -41.40 | 1 |
| 49 | MACD zero-line · 1h ⏸ | trend | 62.82 | -37.18 | 222 | 20.7 | -33.61 | -8.21 | -34.29 | 186 |
| 50 | EMA 9/21 cross · 1h | trend | 61.77 | -38.23 | 332 | 12.7 | -38.03 | -8.07 | -42.39 | 294 |
| 51 | Heikin-Ashi · 1h | trend | 60.61 | -39.39 | 630 | 24.0 | -44.14 | -8.11 | -44.38 | 603 |
| 52 | MFI reversion · 1h ⏸ | reversion | 57.55 | -42.45 | 595 | 32.4 | -40.21 | -5.63 | -41.03 | 198 |
| 53 | MACD cross · 1h ⏸ | trend | 56.37 | -43.63 | 543 | 22.5 | -50.96 | -9.36 | -52.68 | 484 |
| 54 | CCI reversion · 1h | reversion | 53.42 | -46.58 | 505 | 39.0 | -48.67 | -7.69 | -52.27 | 498 |
| 55 | Agent (ML meta-label) ⏸ | meta | 52.55 | -47.45 | 2173 | 25.6 | -25.56 | -3.40 | -27.44 | 273 |
| 56 | VWAP momentum · 1h | momentum | 51.91 | -48.09 | 1222 | 23.0 | -57.01 | -11.47 | -58.26 | 1144 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.64 | -8.99 | -57.10 | 692 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.98 | -9.36 | -57.95 | 585 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -40.29 | -98.91 | 5336 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.30 | -30.76 | -82.33 | 1362 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.28 | -40.53 | -93.28 | 2348 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.80 | -29.05 | -89.88 | 1864 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.19 | -30.35 | -89.20 | 2199 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.17 | -24.17 | -86.17 | 1844 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -44.28 | -97.90 | 3341 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.04 | -42.92 | -96.04 | 3237 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.22 | -33.40 | -92.22 | 2143 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.67 | -28.09 | -78.96 | 1502 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -58.06 | -99.72 | 6194 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.93 | -32.16 | -92.06 | 2446 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.61 | -34.29 | -93.61 | 3028 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -64.07 | -99.79 | 5953 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.44 | -39.24 | -92.58 | 2173 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.10 | -18.36 | -49.10 | 654 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.42 | -20.51 | -75.89 | 1576 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.05 | -47.92 | -97.05 | 3165 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.12 | -60.49 | -99.13 | 5051 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.90 | -21.92 | -67.98 | 1180 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.77 | -39.26 | -93.87 | 2643 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.36 | -4.59 | -42.10 | 437 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.34 | -5.29 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.13 | -28.31 | -81.23 | 1602 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -69.43 | -99.74 | 6351 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.04 | -31.94 | -92.24 | 2481 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.18 | -20.05 | -85.67 | 2009 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.05 | -33.14 | -92.15 | 2124 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.25 | -49.16 | -98.29 | 3994 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.38 | -43.16 | -89.46 | 2175 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.68 | -27.35 | -65.99 | 756 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.14 | -22.16 | -69.66 | 1128 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.53 | -19.82 | -86.28 | 1799 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.14 | -51.36 | -98.18 | 4330 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -94.36 | -99.92 | 8105 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.25 | -6.40 | -53.79 | 302 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T21:00 | Stochastic reversion · 1h | sell | SOL-USD | 8.50 | 0.57 | exit signal |
| 2026-12-03T21:00 | Stochastic reversion · 1h | sell | ETH-USD | 8.46 | 0.44 | exit signal |
| 2026-12-03T20:55 | Agent (rotation) | sell | UPRO | 2.34 | -0.00 | selected signal exited |
| 2026-12-03T20:55 | Agent (rotation) | sell | TQQQ | 3.66 | 0.02 | selected signal exited |
| 2026-12-03T20:55 | Agent (rotation) | sell | TNA | 5.48 | 0.02 | selected signal exited |
| 2026-12-03T20:55 | Agent (rotation) | sell | TECL | 5.54 | 0.08 | selected signal exited |
| 2026-12-03T20:55 | Agent (rotation) | sell | SPY | 2.34 | -0.00 | selected signal exited |
| 2026-12-03T20:55 | Agent (rotation) | sell | SOXL | 5.57 | 0.11 | selected signal exited |
| 2026-12-03T20:55 | Agent (rotation) | sell | QQQ | 3.65 | 0.00 | selected signal exited |
| 2026-12-03T20:55 | Agent (rotation) | sell | NVDA | 2.53 | 0.00 | selected signal exited |
| 2026-12-03T20:55 | Agent (rotation) | sell | LABU | 2.96 | -0.03 | selected signal exited |
| 2026-12-03T20:55 | Agent (rotation) | sell | IWM | 3.64 | 0.01 | selected signal exited |
| 2026-12-03T20:55 | Agent (rotation) | sell | GOOGL | 1.37 | -0.00 | selected signal exited |
| 2026-12-03T20:55 | Agent (rotation) | sell | AMZN | 1.82 | -0.01 | selected signal exited |
| 2026-12-03T20:55 | Agent (rotation) | sell | AMD | 2.55 | 0.02 | selected signal exited |
| 2026-12-03T20:55 | Day trade: Stocks in Play ORB | sell | SOXL | 24.90 | 1.54 | target is flat |
| 2026-12-03T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | TQQQ | 120.97 | 1.06 | target is flat |
| 2026-12-03T20:55 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 96.95 | 2.10 | target is flat |
| 2026-12-03T20:55 | Agent | sell | LABU | 15.27 | -0.03 | selected signal exited |
| 2026-12-03T20:55 | Opening range 30m | sell | UPRO | 5.65 | -0.04 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 30m | sell | TQQQ | 5.33 | 0.03 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 30m | sell | TNA | 5.41 | 0.02 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 30m | sell | TECL | 5.33 | 0.07 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 30m | sell | SPY | 5.40 | -0.01 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 30m | sell | SOXL | 5.22 | 0.11 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 30m | sell | QQQ | 5.38 | 0.01 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 30m | sell | NVDA | 5.34 | -0.06 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 30m | sell | LABU | 5.08 | -0.05 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 30m | sell | IWM | 5.41 | 0.00 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 30m | sell | GOOGL | 5.40 | -0.01 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 30m | sell | AMZN | 5.07 | -0.03 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 30m | sell | AMD | 5.38 | -0.02 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 15m | sell | UPRO | 5.81 | 0.06 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 15m | sell | TSLA | 5.74 | 0.00 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 15m | sell | TQQQ | 5.77 | 0.05 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 15m | sell | TNA | 5.81 | 0.06 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 15m | sell | TECL | 5.81 | 0.05 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 15m | sell | SPY | 5.78 | 0.01 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 15m | sell | SOXL | 6.31 | 0.25 | end-of-day flatten |
| 2026-12-03T20:55 | Opening range 15m | sell | QQQ | 5.77 | 0.01 | end-of-day flatten |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 21:05:05.000178+00:00 -> 2026-12-03 21:15:05.000178+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
