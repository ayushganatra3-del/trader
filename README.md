# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-21T18:35:05.000115+00:00 · 107609 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.32 (-23.68%)

Closed trades 358, win rate 40.2%, fees £8.96, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMD | 15.24 | -0.03 |
| BITX | 15.25 | -0.02 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-21 | FLG 12%, RBCAA 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, JUSH 12%, NMM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-18)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.53 · VIX 17.39 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.1, META 5.8, AMD 5.2, LABU 4.0, TECL 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 33306 decisions in 3309 calls, $0.4190 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-21T18:35 | 6 / 17 / 6 | cash |  |
| Breezy | 2026-12-21T18:35 | 0 / 28 / 1 | cash |  |
| Boozy | 2026-12-21T18:35 | 8 / 21 / 0 | COIN 71% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 3.16 | +15.83% | 7 |
| Donchian 20/10 | AMD | 2.38 | +7.82% | 6 |
| Z-score reversion | NVDA | 2.35 | +3.26% | 6 |
| RSI(14) reversion | ETHU | 2.27 | +6.98% | 4 |
| RSI(14) reversion | BITX | 2.24 | +8.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.31 | 18.31 | 0 | — | 6.77 | 2.21 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.35 | 2.02 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 3.83 | 0.73 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.51 | 3.51 | 306 | 35.9 | 13.68 | 3.91 | -4.07 | 226 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | 0.07 | 0.15 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 102.71 | 2.71 | 36 | 27.8 | 6.98 | 1.73 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.46 | 2.46 | 88 | 45.5 | 10.68 | 1.72 | -13.58 | 67 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.90 | 0.90 | 0 | — | 2.04 | 0.54 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.40 | -1.60 | 0 | — | -4.98 | -1.04 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -2.17 | -1.12 | -6.84 | 42 |
| 13 | Agent (rotation) | meta | 95.80 | -4.20 | 387 | 35.9 | 1.65 | 0.50 | -9.40 | 242 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.82 | -5.18 | 0 | — | -7.43 | -1.33 | -14.10 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.64 | -8.36 | 60 | 25.0 | -12.75 | -1.68 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.67 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.48 | -14.52 | 656 | 36.3 | -4.91 | -1.35 | -10.11 | 501 |
| 20 | Squeeze breakout · 1h | breakout | 84.29 | -15.71 | 105 | 21.0 | -7.75 | -2.20 | -13.07 | 57 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.45 | -1.07 | -26.65 | 3 |
| 22 | Trend pullback · 1h | trend | 80.59 | -19.41 | 150 | 20.7 | -12.50 | -4.86 | -12.73 | 32 |
| 23 | Agent (aggressive) | meta | 80.49 | -19.51 | 164 | 41.5 | -5.52 | -1.45 | -11.73 | 88 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 80.14 | -19.86 | 3 | 0.0 | -7.39 | -0.58 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 80.00 | -20.00 | 28 | 21.4 | -12.86 | -3.18 | -15.90 | 19 |
| 26 | Agent | meta | 76.32 | -23.68 | 358 | 40.2 | -18.09 | -3.71 | -23.19 | 209 |
| 27 | Opening range 15m | breakout | 75.77 | -24.23 | 847 | 34.4 | -15.32 | -4.05 | -18.39 | 658 |
| 28 | Parabolic SAR · 1h | trend | 75.04 | -24.96 | 301 | 29.2 | -28.55 | -4.85 | -34.20 | 192 |
| 29 | VWAP reversion · 1h | reversion | 73.77 | -26.23 | 240 | 40.4 | -22.86 | -4.03 | -24.11 | 132 |
| 30 | Volume breakout · 1h | breakout | 73.73 | -26.27 | 261 | 36.0 | -13.29 | -5.33 | -16.91 | 65 |
| 31 | Keltner breakout · 1h | breakout | 72.16 | -27.84 | 198 | 25.8 | -21.07 | -4.11 | -29.45 | 152 |
| 32 | ADX DI cross · 1h | trend | 70.36 | -29.64 | 364 | 21.4 | -35.73 | -5.44 | -40.97 | 297 |
| 33 | Connors RSI(2) · 1h | reversion | 69.65 | -30.35 | 315 | 39.0 | -14.07 | -6.70 | -14.71 | 84 |
| 34 | Ichimoku · 1h | trend | 69.47 | -30.53 | 147 | 15.0 | -21.02 | -5.25 | -23.26 | 95 |
| 35 | Donchian 55/20 · 1h | breakout | 69.37 | -30.62 | 128 | 14.1 | -27.11 | -6.76 | -29.72 | 89 |
| 36 | Daily: Momentum burst | daily | 68.07 | -31.93 | 41 | 14.6 | -32.60 | -4.12 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 68.07 | -31.93 | 279 | 26.5 | -25.22 | -4.73 | -33.12 | 197 |
| 38 | MACD zero-line · 1h | trend | 67.61 | -32.39 | 258 | 24.4 | -20.85 | -3.99 | -28.29 | 172 |
| 39 | Supertrend · 1h | trend | 66.90 | -33.10 | 284 | 23.2 | -30.17 | -4.76 | -35.13 | 201 |
| 40 | RSI momentum · 1h | momentum | 65.87 | -34.13 | 262 | 17.9 | -30.17 | -5.60 | -36.19 | 179 |
| 41 | Donchian 20/10 · 1h | breakout | 65.25 | -34.75 | 247 | 19.8 | -29.99 | -5.17 | -35.87 | 184 |
| 42 | Max aggression: 1-day momentum | meta | 62.97 | -37.03 | 46 | 30.4 | -29.35 | -0.84 | -55.29 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 62.73 | -37.27 | 179 | 11.2 | -26.94 | -5.98 | -31.83 | 114 |
| 44 | Heikin-Ashi · 1h | trend | 60.42 | -39.58 | 777 | 26.3 | -33.55 | -4.77 | -39.93 | 593 |
| 45 | Stochastic reversion · 1h | reversion | 60.40 | -39.60 | 606 | 38.0 | -37.62 | -3.73 | -41.31 | 441 |
| 46 | Max aggression: 5-day momentum | meta | 60.30 | -39.70 | 37 | 35.1 | -57.41 | -2.20 | -67.77 | 24 |
| 47 | ROC + volume · 1h | momentum | 59.50 | -40.50 | 616 | 28.6 | -33.33 | -5.02 | -40.84 | 319 |
| 48 | Triple EMA stack · 1h | trend | 59.07 | -40.93 | 240 | 15.4 | -30.13 | -5.94 | -34.73 | 154 |
| 49 | Hold BTC | benchmark | 57.59 | -42.41 | 7 | 14.3 | -45.81 | -5.12 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.27 | -42.73 | 398 | 14.3 | -31.70 | -5.29 | -37.71 | 284 |
| 51 | OBV trend · 1h | momentum | 56.61 | -43.39 | 466 | 19.7 | -40.78 | -8.65 | -43.49 | 216 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.60 | -8.70 | -61.86 | 654 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.81 | -8.57 | -57.16 | 596 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -33.13 | -98.91 | 5373 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.90 | -24.58 | -83.17 | 1323 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.47 | -36.23 | -92.47 | 2243 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.54 | -24.34 | -89.55 | 1798 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.14 | -28.25 | -89.15 | 2130 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.20 | -21.53 | -82.33 | 1747 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.55 | -37.82 | -97.55 | 3253 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.86 | -39.35 | -95.86 | 3202 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.08 | -30.90 | -92.08 | 2167 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.99 | -26.32 | -77.99 | 1484 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -47.03 | -99.73 | 6111 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.09 | -6.73 | -53.92 | 480 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.40 | -28.26 | -91.41 | 2370 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.99 | -30.98 | -92.99 | 2948 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.62 | -99.78 | 5772 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.31 | -35.63 | -92.31 | 2083 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.72 | -22.23 | -52.80 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.36 | -25.24 | -84.37 | 1872 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.47 | -8.73 | -59.30 | 1125 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.24 | -42.39 | -96.24 | 3061 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.28 | -3.85 | -40.94 | 207 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -44.57 | -5.98 | -48.96 | 475 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -48.57 | -99.17 | 4945 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.69 | -20.46 | -69.75 | 1214 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.91 | -36.58 | -93.93 | 2612 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.16 | -3.96 | -45.17 | 273 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.00 | -4.59 | -44.10 | 417 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.80 | -29.46 | -82.80 | 1562 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -52.16 | -99.74 | 6209 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.70 | -27.82 | -92.76 | 2465 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.71 | -21.87 | -86.88 | 1930 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.40 | -27.09 | -91.43 | 2085 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -44.00 | -98.38 | 3940 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.80 | -40.43 | -90.80 | 2217 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.61 | -29.47 | -68.61 | 808 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.68 | -16.48 | -64.72 | 1077 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.28 | -16.55 | -87.41 | 1801 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -42.77 | -98.25 | 4274 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -87.86 | -99.91 | 7822 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.64 | -4.40 | -42.06 | 194 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -34.87 | -4.00 | -44.18 | 270 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-21T18:30 | Heikin-Ashi · 1h | buy | PLTR | 5.00 | — | rebalance up |
| 2026-12-21T18:30 | Heikin-Ashi · 1h | buy | COIN | 5.07 | — | rebalance up |
| 2026-12-21T18:30 | Heikin-Ashi · 1h | buy | AMZN | 5.00 | — | rebalance up |
| 2026-12-21T18:30 | Heikin-Ashi · 1h | sell | MSTR | 10.08 | 0.00 | exit signal |
| 2026-12-21T18:30 | Heikin-Ashi · 1h | sell | MSFT | 10.06 | 0.01 | exit signal |
| 2026-12-21T18:30 | Heikin-Ashi · 1h | sell | META | 10.03 | -0.10 | exit signal |
| 2026-12-21T18:30 | MACD zero-line · 1h | sell | QQQ | 3.97 | 0.07 | exit signal |
| 2026-12-21T18:20 | Agent (aggressive) | buy | AMD | 40.26 | — | following Donchian 20/10 |
| 2026-12-21T18:20 | Agent | buy | AMD | 15.27 | — | following Donchian 20/10 |
| 2026-12-21T18:20 | Opening range 30m | sell | BITX | 21.29 | -0.21 | exit signal |
| 2026-12-21T18:20 | Opening range 15m | sell | BITX | 18.85 | -0.21 | exit signal |
| 2026-12-21T18:05 | Agent (aggressive) | buy | BITX | 40.31 | — | following MFI reversion, RSI(14) reversion |
| 2026-12-21T18:05 | Agent | buy | BITX | 15.27 | — | following MFI reversion, RSI(14) reversion |
| 2026-12-21T17:40 | Opening range 30m | sell | SQQQ | 21.29 | -0.24 | stop-loss |
| 2026-12-21T17:35 | Trend pullback · 1h | sell | LABU | 19.98 | -0.22 | target is flat |
| 2026-12-21T17:35 | Opening range 30m | buy | BITX | 4.30 | — | rebalance up |
| 2026-12-21T17:30 | Volume breakout · 1h | sell | GOOGL | 5.56 | -0.11 | stop-loss |
| 2026-12-21T17:30 | Donchian 55/20 · 1h | buy | TSLA | 5.22 | — | entry |
| 2026-12-21T17:30 | Donchian 55/20 · 1h | sell | GOOGL | 5.22 | -0.11 | stop-loss |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | buy | PLTR | 3.25 | — | rebalance up |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | buy | MSTR | 4.50 | — | rebalance up |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | buy | MSFT | 4.06 | — | rebalance up |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | buy | META | 3.38 | — | rebalance up |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | buy | COIN | 10.10 | — | entry signal |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | buy | AMZN | 3.34 | — | rebalance up |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | sell | UPRO | 5.31 | 0.68 | exit signal |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | sell | SPY | 4.84 | 0.20 | exit signal |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | sell | NVDA | 6.74 | 0.05 | exit signal |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | sell | GOOGL | 6.68 | 0.03 | exit signal |
| 2026-12-21T17:30 | MACD zero-line · 1h | sell | ETHU | 4.31 | 0.22 | exit signal |
| 2026-12-21T17:25 | Opening range 30m | buy | SQQQ | 4.41 | — | rebalance up |
| 2026-12-21T17:25 | Opening range 30m | sell | MSTR | 17.16 | -0.23 | stop-loss |
| 2026-12-21T17:25 | Opening range 15m | buy | SQQQ | 6.19 | — | rebalance up |
| 2026-12-21T17:25 | Opening range 15m | buy | COIN | 6.04 | — | rebalance up |
| 2026-12-21T17:25 | Opening range 15m | buy | BITX | 6.30 | — | rebalance up |
| 2026-12-21T17:25 | Opening range 15m | sell | MSTR | 12.64 | -0.22 | stop-loss |
| 2026-12-21T17:15 | Opening range 30m | buy | SQQQ | 17.12 | — | entry signal |
| 2026-12-21T17:15 | Opening range 30m | buy | ETHU | 8.47 | — | rebalance up |
| 2026-12-21T17:15 | Opening range 30m | sell | MSTR | 4.31 | -0.05 | rebalance down |
| 2026-12-21T17:15 | Opening range 30m | sell | LABU | 21.28 | -0.14 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
