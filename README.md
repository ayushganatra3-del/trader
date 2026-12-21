# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-21T17:35:05.000112+00:00 · 107550 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.37 (-23.63%)

Closed trades 358, win rate 40.2%, fees £8.94, max drawdown -26.28%.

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

Today: 28062 decisions in 3132 calls, $0.3578 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-21T17:35 | 3 / 17 / 10 | AMD 17%, TECL 14% |  |
| Breezy | 2026-12-21T17:35 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-21T17:35 | 3 / 23 / 4 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.28 | 18.28 | 0 | — | 6.96 | 2.26 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 10.00 | 2.14 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 3.83 | 0.73 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.51 | 3.51 | 306 | 35.9 | 13.68 | 3.91 | -4.07 | 226 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -0.27 | 0.07 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 102.65 | 2.65 | 36 | 27.8 | 6.92 | 1.72 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.39 | 2.39 | 88 | 45.5 | 10.64 | 1.72 | -13.58 | 67 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.90 | 0.90 | 0 | — | 2.04 | 0.54 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.33 | -1.67 | 0 | — | -5.13 | -1.07 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -2.17 | -1.12 | -6.84 | 42 |
| 13 | Agent (rotation) | meta | 95.77 | -4.23 | 387 | 35.9 | 2.88 | 0.79 | -9.40 | 232 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.65 | -5.35 | 0 | — | -7.77 | -1.40 | -14.25 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.64 | -8.36 | 60 | 25.0 | -12.75 | -1.68 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.67 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.74 | -14.26 | 654 | 36.4 | -4.64 | -1.28 | -10.11 | 501 |
| 20 | Squeeze breakout · 1h | breakout | 84.22 | -15.79 | 105 | 21.0 | -7.87 | -2.24 | -13.11 | 57 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.73 | -1.09 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.62 | -19.38 | 164 | 41.5 | -5.37 | -1.40 | -11.73 | 86 |
| 23 | Trend pullback · 1h | trend | 80.59 | -19.41 | 150 | 20.7 | -12.50 | -4.86 | -12.73 | 32 |
| 24 | Daily: Bullish score | daily | 80.09 | -19.91 | 28 | 21.4 | -13.09 | -3.24 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 80.00 | -20.00 | 3 | 0.0 | -7.96 | -0.65 | -27.46 | 1 |
| 26 | Agent | meta | 76.37 | -23.63 | 358 | 40.2 | -18.89 | -3.91 | -23.26 | 204 |
| 27 | Opening range 15m | breakout | 75.97 | -24.03 | 846 | 34.4 | -15.12 | -4.00 | -18.39 | 658 |
| 28 | Parabolic SAR · 1h | trend | 74.89 | -25.11 | 301 | 29.2 | -28.67 | -4.87 | -34.20 | 192 |
| 29 | VWAP reversion · 1h | reversion | 73.83 | -26.17 | 240 | 40.4 | -22.85 | -4.03 | -24.16 | 132 |
| 30 | Volume breakout · 1h | breakout | 73.64 | -26.36 | 261 | 36.0 | -12.86 | -5.20 | -16.91 | 65 |
| 31 | Keltner breakout · 1h | breakout | 72.08 | -27.92 | 198 | 25.8 | -21.53 | -4.21 | -29.34 | 155 |
| 32 | ADX DI cross · 1h | trend | 70.31 | -29.69 | 364 | 21.4 | -35.75 | -5.44 | -40.98 | 295 |
| 33 | Connors RSI(2) · 1h | reversion | 69.59 | -30.41 | 315 | 39.0 | -15.10 | -7.14 | -15.60 | 86 |
| 34 | Ichimoku · 1h | trend | 69.36 | -30.64 | 147 | 15.0 | -21.17 | -5.30 | -23.26 | 95 |
| 35 | Donchian 55/20 · 1h | breakout | 69.24 | -30.76 | 128 | 14.1 | -27.21 | -6.77 | -29.71 | 89 |
| 36 | Bollinger breakout · 1h | breakout | 68.00 | -32.00 | 279 | 26.5 | -27.06 | -5.09 | -34.95 | 199 |
| 37 | Daily: Momentum burst | daily | 67.89 | -32.10 | 41 | 14.6 | -33.12 | -4.21 | -38.38 | 38 |
| 38 | MACD zero-line · 1h | trend | 67.53 | -32.47 | 257 | 24.1 | -21.08 | -4.03 | -28.39 | 173 |
| 39 | Supertrend · 1h | trend | 66.82 | -33.18 | 284 | 23.2 | -30.26 | -4.81 | -35.32 | 212 |
| 40 | RSI momentum · 1h | momentum | 65.78 | -34.22 | 262 | 17.9 | -30.29 | -5.63 | -36.19 | 179 |
| 41 | Donchian 20/10 · 1h | breakout | 65.12 | -34.88 | 247 | 19.8 | -29.98 | -5.18 | -36.12 | 184 |
| 42 | Max aggression: 1-day momentum | meta | 63.00 | -37.00 | 46 | 30.4 | -29.33 | -0.84 | -55.29 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 62.61 | -37.40 | 179 | 11.2 | -27.10 | -6.02 | -31.83 | 114 |
| 44 | Heikin-Ashi · 1h | trend | 60.52 | -39.48 | 774 | 26.2 | -33.39 | -4.74 | -39.88 | 593 |
| 45 | Stochastic reversion · 1h | reversion | 60.35 | -39.66 | 606 | 38.0 | -37.57 | -3.73 | -41.19 | 441 |
| 46 | Max aggression: 5-day momentum | meta | 59.91 | -40.09 | 37 | 35.1 | -57.68 | -2.22 | -67.77 | 24 |
| 47 | ROC + volume · 1h | momentum | 59.47 | -40.53 | 616 | 28.6 | -32.83 | -4.93 | -40.82 | 319 |
| 48 | Triple EMA stack · 1h | trend | 58.97 | -41.03 | 240 | 15.4 | -30.88 | -6.24 | -35.29 | 156 |
| 49 | Hold BTC | benchmark | 57.77 | -42.23 | 7 | 14.3 | -45.67 | -5.10 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.16 | -42.84 | 398 | 14.3 | -31.47 | -5.44 | -37.37 | 282 |
| 51 | OBV trend · 1h | momentum | 56.50 | -43.50 | 466 | 19.7 | -41.13 | -8.70 | -43.70 | 216 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.80 | -9.00 | -63.15 | 659 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.80 | -8.56 | -57.11 | 596 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -33.57 | -98.91 | 5368 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.97 | -24.78 | -83.16 | 1323 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.44 | -36.15 | -92.45 | 2232 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.52 | -24.38 | -89.56 | 1796 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.02 | -28.12 | -89.04 | 2123 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.18 | -21.49 | -82.36 | 1737 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.55 | -38.15 | -97.56 | 3244 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.84 | -39.21 | -95.85 | 3194 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.08 | -30.90 | -92.11 | 2165 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.93 | -26.12 | -77.93 | 1479 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -47.03 | -99.73 | 6101 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.16 | -6.75 | -53.96 | 479 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.39 | -28.23 | -91.40 | 2372 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.02 | -31.01 | -93.02 | 2946 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.16 | -99.77 | 5759 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.29 | -35.69 | -92.29 | 2074 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.64 | -22.21 | -52.76 | 638 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.35 | -25.23 | -84.35 | 1869 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.41 | -8.72 | -59.30 | 1121 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.27 | -42.87 | -96.28 | 3058 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -45.70 | -5.50 | -47.87 | 189 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -44.79 | -6.03 | -49.17 | 476 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -48.97 | -99.17 | 4946 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.15 | -20.42 | -70.22 | 1222 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.89 | -36.69 | -93.90 | 2611 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.18 | -3.96 | -45.17 | 273 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.09 | -4.60 | -44.13 | 417 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.74 | -29.49 | -82.75 | 1563 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -52.53 | -99.74 | 6231 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.75 | -27.86 | -92.78 | 2466 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.75 | -21.88 | -86.88 | 1932 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.43 | -27.24 | -91.45 | 2089 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -44.03 | -98.39 | 3947 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.84 | -41.18 | -90.84 | 2222 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.59 | -29.43 | -68.59 | 807 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.87 | -16.63 | -64.87 | 1081 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.36 | -16.62 | -87.41 | 1815 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -43.13 | -98.26 | 4282 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -89.05 | -99.91 | 7822 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.76 | -4.42 | -42.06 | 194 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.75 | -5.10 | -46.80 | 283 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-21T17:15 | Opening range 15m | buy | ETHU | 5.40 | — | rebalance up |
| 2026-12-21T17:15 | Opening range 15m | sell | LABU | 15.07 | -0.23 | exit signal |
| 2026-12-21T17:10 | OBV trend · 1h | sell | ETHU | 2.63 | 0.01 | target is flat |
| 2026-12-21T17:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 17.31 | -0.12 | exit signal |
| 2026-12-21T17:00 | Opening range 30m | buy | ETHU | 8.81 | — | entry signal |
| 2026-12-21T17:00 | Opening range 30m | sell | COIN | 4.35 | 0.08 | rebalance down |
| 2026-12-21T17:00 | Opening range 30m | sell | BITX | 4.46 | 0.03 | rebalance down |
| 2026-12-21T17:00 | Opening range 15m | buy | ETHU | 9.93 | — | entry signal |
| 2026-12-21T16:55 | ROC + volume · 1h | sell | GOOGL | 2.74 | 0.09 | stop-loss |
| 2026-12-21T16:55 | Opening range 30m | buy | MSTR | 7.23 | — | rebalance up |
| 2026-12-21T16:55 | Opening range 30m | buy | LABU | 7.10 | — | rebalance up |
| 2026-12-21T16:55 | Opening range 30m | buy | COIN | 6.93 | — | rebalance up |
| 2026-12-21T16:55 | Opening range 30m | buy | BITX | 7.22 | — | rebalance up |
| 2026-12-21T16:55 | Opening range 30m | sell | MSFT | 14.34 | -0.08 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
