# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T19:05:05.000133+00:00 · 83128 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.77 (-23.23%)

Closed trades 281, win rate 37.0%, fees £7.47, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.36 | -0.01 |
| TNA | 30.71 | -0.03 |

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

Today: 31851 decisions in 2910 calls, $0.3977 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T19:05 | 3 / 21 / 6 | cash |  |
| Breezy | 2026-12-03T19:05 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-03T19:05 | 5 / 25 / 0 | MSTR 62% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 121.42 | 21.42 | 29 | 62.1 | 26.62 | 3.90 | -7.40 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.18 | 16.18 | 0 | — | 14.09 | 4.75 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.10 | 0.53 | -9.11 | 29 |
| 4 | Copy: Insider buying | copy | 104.57 | 4.57 | 71 | 46.5 | 11.83 | 1.81 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.45 | 3.45 | 0 | — | 3.68 | 1.06 | -6.60 | 0 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.44 | 0.44 | 0 | — | 1.65 | 0.48 | -12.24 | 1 |
| 7 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 5.79 | 1.90 | -4.78 | 210 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 98.26 | -1.74 | 274 | 33.6 | 5.80 | 1.92 | -4.98 | 200 |
| 11 | Hold SPY | benchmark | 98.05 | -1.95 | 0 | — | -4.22 | -1.01 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.31 | -2.69 | 47 | 25.5 | -4.22 | -0.43 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.23 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.71 | -3.95 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.78 | -5.22 | 189 | 32.8 | -2.37 | -2.36 | -4.79 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.38 | -5.62 | 0 | — | -8.76 | -1.79 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 90.26 | -9.74 | 29 | 41.4 | -37.35 | -1.23 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.21 | -9.79 | 533 | 36.2 | -1.68 | -0.42 | -10.44 | 543 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.79 | -10.91 | 21 |
| 20 | Trend pullback · 1h | trend | 88.58 | -11.42 | 126 | 23.0 | -4.36 | -3.43 | -5.99 | 21 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.61 | -3.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 84.17 | -15.83 | 22 | 18.2 | -15.04 | -3.43 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.65 | -1.03 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.70 | -3.51 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.56 | -5.87 | -16.67 | 60 |
| 26 | Opening range 15m | breakout | 80.30 | -19.70 | 699 | 33.0 | -13.14 | -3.49 | -19.39 | 701 |
| 27 | Parabolic SAR · 1h | trend | 79.73 | -20.27 | 242 | 31.4 | -24.83 | -5.84 | -27.81 | 187 |
| 28 | Agent (aggressive) | meta | 79.01 | -21.00 | 128 | 36.7 | -6.28 | -1.49 | -12.04 | 90 |
| 29 | Max aggression: 1-day momentum | meta | 78.56 | -21.44 | 37 | 29.7 | -47.72 | -2.62 | -63.62 | 36 |
| 30 | Volume breakout · 1h | breakout | 77.49 | -22.51 | 216 | 34.3 | -21.14 | -9.62 | -21.88 | 66 |
| 31 | Agent | meta | 76.77 | -23.23 | 281 | 37.0 | -21.69 | -4.49 | -24.93 | 213 |
| 32 | Keltner breakout · 1h | breakout | 76.23 | -23.77 | 158 | 24.1 | -21.02 | -5.21 | -23.55 | 145 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.18 | -23.82 | 3 | 0.0 | -16.81 | -1.80 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 74.94 | -25.06 | 287 | 21.6 | -36.25 | -6.46 | -39.99 | 285 |
| 35 | Connors RSI(2) · 1h | reversion | 74.75 | -25.25 | 265 | 39.2 | -15.37 | -6.88 | -15.84 | 67 |
| 36 | Donchian 55/20 · 1h | breakout | 74.57 | -25.43 | 101 | 11.9 | -27.53 | -7.34 | -28.58 | 78 |
| 37 | Daily: Momentum burst | daily | 74.40 | -25.60 | 32 | 18.8 | -27.90 | -3.69 | -35.32 | 27 |
| 38 | Ichimoku · 1h | trend | 73.92 | -26.08 | 127 | 15.0 | -25.41 | -6.27 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 69.79 | -30.21 | 235 | 19.1 | -35.81 | -6.49 | -38.90 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 67.44 | -32.56 | 232 | 24.1 | -31.95 | -8.33 | -33.12 | 195 |
| 41 | OBV trend · 1h | momentum | 67.19 | -32.81 | 355 | 19.2 | -36.24 | -8.99 | -37.99 | 210 |
| 42 | RSI momentum · 1h | momentum | 66.54 | -33.46 | 214 | 15.4 | -38.26 | -8.04 | -39.70 | 189 |
| 43 | Donchian 20/10 · 1h | breakout | 64.66 | -35.34 | 201 | 17.4 | -35.71 | -7.59 | -40.31 | 189 |
| 44 | EMA 20/50 cross · 1h | trend | 64.61 | -35.39 | 145 | 9.7 | -33.67 | -9.21 | -34.58 | 114 |
| 45 | Triple EMA stack · 1h | trend | 64.61 | -35.39 | 188 | 14.4 | -35.80 | -8.55 | -37.11 | 153 |
| 46 | ROC + volume · 1h | momentum | 64.50 | -35.50 | 510 | 27.8 | -33.26 | -6.04 | -36.85 | 316 |
| 47 | Stochastic reversion · 1h | reversion | 63.43 | -36.57 | 454 | 38.8 | -39.39 | -4.26 | -43.47 | 430 |
| 48 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -38.66 | -5.94 | -41.40 | 1 |
| 49 | MACD zero-line · 1h ⏸ | trend | 62.82 | -37.18 | 222 | 20.7 | -35.23 | -8.57 | -35.61 | 188 |
| 50 | EMA 9/21 cross · 1h | trend | 61.60 | -38.40 | 331 | 12.4 | -40.62 | -8.56 | -44.63 | 294 |
| 51 | Heikin-Ashi · 1h | trend | 60.79 | -39.21 | 625 | 24.2 | -44.04 | -8.11 | -44.43 | 603 |
| 52 | MFI reversion · 1h ⏸ | reversion | 57.55 | -42.45 | 595 | 32.4 | -39.94 | -5.64 | -40.27 | 197 |
| 53 | MACD cross · 1h ⏸ | trend | 56.37 | -43.63 | 543 | 22.5 | -51.68 | -9.35 | -53.16 | 487 |
| 54 | CCI reversion · 1h | reversion | 53.15 | -46.85 | 505 | 39.0 | -48.96 | -7.71 | -52.43 | 497 |
| 55 | Agent (ML meta-label) ⏸ | meta | 52.55 | -47.45 | 2173 | 25.6 | -18.15 | -2.12 | -25.71 | 231 |
| 56 | VWAP momentum · 1h | momentum | 51.61 | -48.39 | 1215 | 22.6 | -58.20 | -11.60 | -59.03 | 1152 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.52 | -9.26 | -58.07 | 686 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.09 | -9.41 | -57.84 | 586 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -40.26 | -98.91 | 5338 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.18 | -30.46 | -82.28 | 1357 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.15 | -40.02 | -93.22 | 2344 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.41 | -28.19 | -89.67 | 1863 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.92 | -29.51 | -89.16 | 2193 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.28 | -24.00 | -86.28 | 1849 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.82 | -43.11 | -97.89 | 3322 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.97 | -42.42 | -95.98 | 3249 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.16 | -33.18 | -92.17 | 2132 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.59 | -27.86 | -78.92 | 1507 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -57.24 | -99.72 | 6183 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.78 | -31.30 | -92.05 | 2440 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.63 | -34.35 | -93.64 | 3030 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.76 | -99.79 | 5930 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.36 | -38.50 | -92.54 | 2164 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.07 | -18.31 | -49.20 | 655 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.20 | -19.74 | -76.10 | 1576 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.00 | -46.86 | -97.01 | 3159 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.12 | -60.05 | -99.12 | 5046 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.55 | -21.60 | -67.68 | 1175 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.68 | -38.47 | -93.87 | 2630 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.99 | -4.85 | -42.99 | 436 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.80 | -5.35 | -49.03 | 281 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.77 | -27.45 | -81.08 | 1601 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -68.65 | -99.74 | 6347 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.14 | -31.64 | -92.16 | 2479 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.41 | -19.43 | -85.45 | 2007 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.08 | -33.10 | -92.14 | 2117 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.27 | -48.41 | -98.27 | 3993 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.08 | -41.95 | -89.26 | 2167 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.09 | -26.60 | -65.09 | 752 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.30 | -22.28 | -69.82 | 1134 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.61 | -19.69 | -86.25 | 1801 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.16 | -50.62 | -98.16 | 4331 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -92.13 | -99.92 | 8108 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.12 | -6.17 | -51.78 | 299 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T19:00 | VWAP momentum · 1h | buy | LABU | 3.10 | — | rebalance up |
| 2026-12-03T19:00 | VWAP momentum · 1h | sell | DOGE-USD | 4.60 | -0.09 | exit signal |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | buy | TQQQ | 4.56 | — | rebalance up |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | buy | TECL | 4.59 | — | rebalance up |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | buy | SOXL | 4.66 | — | rebalance up |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | buy | QQQ | 4.47 | — | rebalance up |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | buy | AMD | 4.53 | — | rebalance up |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | sell | SOL-USD | 7.58 | -0.16 | exit signal |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | sell | ETH-USD | 7.56 | -0.20 | exit signal |
| 2026-12-03T18:55 | Agent | sell | LABU | 15.33 | -0.04 | selected signal exited |
| 2026-12-03T18:40 | Volume breakout · 1h | buy | TQQQ | 11.07 | — | entry |
| 2026-12-03T18:40 | Volume breakout · 1h | buy | SOXL | 11.09 | — | entry |
| 2026-12-03T18:40 | Volume breakout · 1h | buy | AMD | 11.09 | — | entry |
| 2026-12-03T18:40 | Volume breakout · 1h | sell | TSLA | 8.29 | 0.02 | rebalance down |
| 2026-12-03T18:40 | Volume breakout · 1h | sell | QQQ | 8.27 | -0.03 | rebalance down |
| 2026-12-03T18:40 | Volume breakout · 1h | sell | PLTR | 8.34 | -0.00 | rebalance down |
| 2026-12-03T18:40 | Volume breakout · 1h | sell | LABU | 8.36 | -0.02 | rebalance down |
| 2026-12-03T18:40 | VWAP momentum · 1h | buy | SOL-USD | 2.64 | — | rebalance up |
| 2026-12-03T18:40 | VWAP momentum · 1h | sell | PLTR | 5.73 | 0.02 | target is flat |
| 2026-12-03T18:35 | Agent (aggressive) | buy | TNA | 39.53 | — | following CCI reversion, Williams %R |
| 2026-12-03T18:35 | Agent | buy | TNA | 15.37 | — | rebalance up |
| 2026-12-03T18:30 | Agent (rotation) | sell | UPRO | 8.09 | -0.01 | rebalance down |
| 2026-12-03T18:30 | Agent (rotation) | sell | SPY | 6.57 | -0.01 | rebalance down |
| 2026-12-03T18:30 | Agent (aggressive) | buy | IWM | 39.54 | — | following CCI reversion |
| 2026-12-03T18:30 | Agent | buy | TNA | 15.37 | — | following CCI reversion, Williams %R |
| 2026-12-03T18:30 | Agent | buy | LABU | 15.37 | — | following Stochastic reversion, Triple EMA stack |
| 2026-12-03T18:30 | Agent | buy | IWM | 15.37 | — | following CCI reversion |
| 2026-12-03T18:30 | Three white soldiers · 1h | sell | UPRO | 24.04 | -0.14 | exit signal |
| 2026-12-03T18:30 | Three white soldiers · 1h | sell | SPY | 24.12 | -0.06 | exit signal |
| 2026-12-03T18:30 | VWAP momentum · 1h | buy | LABU | 2.64 | — | entry signal |
| 2026-12-03T18:30 | VWAP momentum · 1h | sell | QQQ | 2.64 | -0.00 | exit signal |
| 2026-12-03T18:30 | Parabolic SAR · 1h | buy | UPRO | 8.87 | — | entry signal |
| 2026-12-03T18:30 | Parabolic SAR · 1h | buy | TSLA | 8.89 | — | entry |
| 2026-12-03T18:30 | Parabolic SAR · 1h | buy | SPY | 8.89 | — | entry signal |
| 2026-12-03T18:30 | Parabolic SAR · 1h | sell | TQQQ | 4.46 | -0.02 | rebalance down |
| 2026-12-03T18:30 | Parabolic SAR · 1h | sell | TECL | 4.43 | -0.03 | rebalance down |
| 2026-12-03T18:30 | Parabolic SAR · 1h | sell | SOXL | 4.31 | 0.10 | rebalance down |
| 2026-12-03T18:30 | Parabolic SAR · 1h | sell | QQQ | 4.51 | -0.01 | rebalance down |
| 2026-12-03T18:30 | Parabolic SAR · 1h | sell | PLTR | 4.50 | 0.09 | rebalance down |
| 2026-12-03T18:30 | Parabolic SAR · 1h | sell | AMD | 4.44 | 0.07 | rebalance down |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 19:05:05.000133+00:00 -> 2026-12-03 19:15:05.000133+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
