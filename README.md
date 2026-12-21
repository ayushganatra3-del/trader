# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-21T17:05:05.000131+00:00 · 107521 ticks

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

Today: 25467 decisions in 3045 calls, $0.3275 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-21T17:05 | 5 / 13 / 12 | cash |  |
| Breezy | 2026-12-21T17:05 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-21T17:05 | 2 / 25 / 3 | COIN 72% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.29 | 18.29 | 0 | — | 6.87 | 2.23 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 10.46 | 2.23 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 3.83 | 0.73 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.51 | 3.51 | 306 | 35.9 | 13.73 | 3.93 | -4.07 | 226 |
| 5 | Copy: Insider buying | copy | 103.22 | 3.22 | 88 | 45.5 | 11.65 | 1.85 | -13.58 | 67 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -0.09 | 0.11 | -10.18 | 0 |
| 7 | Three white soldiers · 1h | momentum | 102.70 | 2.70 | 36 | 27.8 | 6.98 | 1.73 | -3.43 | 20 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.89 | 0.89 | 0 | — | 2.04 | 0.54 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.33 | -1.67 | 0 | — | -5.24 | -1.10 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -2.17 | -1.12 | -6.84 | 42 |
| 13 | Agent (rotation) | meta | 95.77 | -4.23 | 387 | 35.9 | 2.50 | 0.70 | -9.40 | 231 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.64 | -5.36 | 0 | — | -7.77 | -1.40 | -14.25 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.64 | -8.36 | 60 | 25.0 | -12.75 | -1.68 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.67 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.47 | -13.53 | 652 | 36.5 | -3.81 | -1.04 | -10.11 | 500 |
| 20 | Squeeze breakout · 1h | breakout | 84.22 | -15.78 | 105 | 21.0 | -7.52 | -2.13 | -12.78 | 58 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.42 | -1.06 | -26.65 | 3 |
| 22 | Trend pullback · 1h | trend | 80.73 | -19.27 | 149 | 20.8 | -12.25 | -4.76 | -12.49 | 32 |
| 23 | Agent (aggressive) | meta | 80.62 | -19.38 | 164 | 41.5 | -5.37 | -1.40 | -11.73 | 86 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 80.19 | -19.81 | 3 | 0.0 | -7.83 | -0.63 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.98 | -20.02 | 28 | 21.4 | -13.01 | -3.22 | -15.90 | 19 |
| 26 | Opening range 15m | breakout | 76.48 | -23.52 | 844 | 34.5 | -14.53 | -3.85 | -18.39 | 658 |
| 27 | Agent | meta | 76.37 | -23.63 | 358 | 40.2 | -18.59 | -3.84 | -23.15 | 200 |
| 28 | Parabolic SAR · 1h | trend | 75.16 | -24.84 | 301 | 29.2 | -28.40 | -4.83 | -34.20 | 192 |
| 29 | VWAP reversion · 1h | reversion | 73.90 | -26.10 | 240 | 40.4 | -22.77 | -4.02 | -24.16 | 132 |
| 30 | Volume breakout · 1h | breakout | 73.65 | -26.35 | 260 | 36.2 | -12.86 | -5.19 | -16.91 | 65 |
| 31 | Keltner breakout · 1h | breakout | 72.11 | -27.89 | 198 | 25.8 | -21.62 | -4.23 | -29.46 | 154 |
| 32 | ADX DI cross · 1h | trend | 70.32 | -29.68 | 364 | 21.4 | -35.82 | -5.44 | -41.65 | 299 |
| 33 | Connors RSI(2) · 1h | reversion | 69.60 | -30.40 | 315 | 39.0 | -15.09 | -7.13 | -15.60 | 86 |
| 34 | Ichimoku · 1h | trend | 69.48 | -30.52 | 147 | 15.0 | -21.02 | -5.25 | -23.26 | 95 |
| 35 | Donchian 55/20 · 1h | breakout | 69.30 | -30.70 | 127 | 14.2 | -26.55 | -6.56 | -29.12 | 88 |
| 36 | Bollinger breakout · 1h | breakout | 68.01 | -31.99 | 279 | 26.5 | -25.34 | -4.76 | -33.44 | 199 |
| 37 | Daily: Momentum burst | daily | 67.96 | -32.04 | 41 | 14.6 | -33.12 | -4.21 | -38.38 | 38 |
| 38 | MACD zero-line · 1h | trend | 67.57 | -32.43 | 256 | 23.8 | -20.90 | -3.88 | -28.79 | 177 |
| 39 | Supertrend · 1h | trend | 66.91 | -33.09 | 284 | 23.2 | -30.11 | -4.77 | -35.32 | 212 |
| 40 | RSI momentum · 1h | momentum | 65.83 | -34.17 | 262 | 17.9 | -30.22 | -5.62 | -36.19 | 179 |
| 41 | Donchian 20/10 · 1h | breakout | 65.14 | -34.86 | 247 | 19.8 | -29.96 | -5.17 | -36.13 | 184 |
| 42 | Max aggression: 1-day momentum | meta | 62.97 | -37.03 | 46 | 30.4 | -29.36 | -0.84 | -55.29 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 62.62 | -37.38 | 179 | 11.2 | -26.96 | -5.98 | -31.72 | 114 |
| 44 | Heikin-Ashi · 1h | trend | 60.65 | -39.35 | 770 | 25.8 | -33.23 | -4.71 | -39.88 | 592 |
| 45 | Stochastic reversion · 1h | reversion | 60.55 | -39.45 | 606 | 38.0 | -37.30 | -3.70 | -41.17 | 447 |
| 46 | Max aggression: 5-day momentum | meta | 59.89 | -40.11 | 37 | 35.1 | -57.70 | -2.22 | -67.77 | 24 |
| 47 | ROC + volume · 1h | momentum | 59.50 | -40.50 | 616 | 28.6 | -32.80 | -4.92 | -40.82 | 319 |
| 48 | Triple EMA stack · 1h | trend | 58.98 | -41.02 | 240 | 15.4 | -30.48 | -6.47 | -34.95 | 155 |
| 49 | Hold BTC | benchmark | 57.99 | -42.01 | 7 | 14.3 | -45.57 | -5.09 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.20 | -42.80 | 398 | 14.3 | -31.38 | -5.42 | -37.35 | 281 |
| 51 | OBV trend · 1h | momentum | 56.55 | -43.45 | 465 | 19.6 | -42.47 | -8.54 | -45.05 | 218 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.11 | -9.06 | -63.57 | 659 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.62 | -8.54 | -57.13 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -33.44 | -98.91 | 5374 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.86 | -24.68 | -83.05 | 1322 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.39 | -35.87 | -92.41 | 2231 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.50 | -24.46 | -89.51 | 1797 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.00 | -28.06 | -89.01 | 2125 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.24 | -21.41 | -82.44 | 1736 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.55 | -38.39 | -97.55 | 3245 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.84 | -39.20 | -95.84 | 3194 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.08 | -30.91 | -92.10 | 2167 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.87 | -26.03 | -77.88 | 1483 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -47.27 | -99.73 | 6096 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.37 | -6.75 | -54.23 | 480 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.39 | -28.27 | -91.39 | 2374 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.03 | -31.02 | -93.03 | 2941 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.19 | -99.77 | 5759 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.23 | -35.53 | -92.23 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.64 | -22.21 | -52.76 | 638 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.37 | -25.27 | -84.37 | 1871 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.21 | -8.66 | -59.30 | 1120 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.28 | -42.87 | -96.28 | 3062 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.77 | -4.41 | -43.02 | 200 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.92 | -5.87 | -48.64 | 478 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -49.14 | -99.17 | 4960 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.17 | -20.44 | -70.20 | 1222 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.92 | -36.88 | -93.92 | 2613 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.85 | -3.92 | -45.17 | 273 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.95 | -4.59 | -44.14 | 417 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.74 | -29.50 | -82.76 | 1561 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -52.59 | -99.74 | 6224 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.73 | -27.86 | -92.78 | 2466 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.76 | -21.93 | -86.91 | 1939 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.37 | -27.25 | -91.40 | 2086 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -44.22 | -98.39 | 3954 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.76 | -40.90 | -90.77 | 2215 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.59 | -29.43 | -68.59 | 807 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.70 | -16.56 | -64.75 | 1082 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.33 | -16.65 | -87.42 | 1814 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -43.16 | -98.27 | 4282 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -89.50 | -99.91 | 7819 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.56 | -4.38 | -42.06 | 195 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.34 | -4.95 | -45.58 | 283 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-21T16:55 | Opening range 30m | sell | ETHU | 14.13 | -0.20 | stop-loss |
| 2026-12-21T16:55 | Opening range 15m | buy | LABU | 13.62 | — | rebalance up |
| 2026-12-21T16:55 | Opening range 15m | sell | MSFT | 12.70 | -0.07 | exit signal |
| 2026-12-21T16:55 | Opening range 15m | sell | ETHU | 10.85 | -0.15 | stop-loss |
| 2026-12-21T16:50 | Agent | sell | ETHU | 15.36 | 0.22 | selected signal exited |
| 2026-12-21T16:50 | Agent | sell | BITX | 15.39 | 0.32 | selected signal exited |
| 2026-12-21T16:50 | Opening range 30m | buy | ETHU | 14.34 | — | entry signal |
| 2026-12-21T16:50 | Opening range 30m | sell | META | 14.34 | -0.10 | exit signal |
| 2026-12-21T16:50 | Opening range 15m | buy | LABU | 1.68 | — | entry |
| 2026-12-21T16:50 | Opening range 15m | buy | ETHU | 11.01 | — | entry signal |
| 2026-12-21T16:50 | Opening range 15m | sell | META | 12.69 | -0.09 | exit signal |
| 2026-12-21T16:45 | Agent (rotation) | sell | PLTR | 7.88 | -0.16 | selected signal exited |
| 2026-12-21T16:45 | Agent (rotation) | sell | MSFT | 7.99 | -0.02 | selected signal exited |
| 2026-12-21T16:45 | Squeeze breakout · 1h | sell | PLTR | 22.51 | 2.36 | stop-loss |
| 2026-12-21T16:45 | Keltner breakout · 1h | sell | PLTR | 4.01 | 0.30 | stop-loss |
| 2026-12-21T16:45 | Keltner breakout · 1h | sell | GOOGL | 3.89 | 0.19 | stop-loss |
| 2026-12-21T16:45 | Bollinger breakout · 1h | sell | PLTR | 3.75 | 0.39 | stop-loss |
| 2026-12-21T16:45 | Bollinger breakout · 1h | sell | GOOGL | 3.64 | 0.17 | stop-loss |
| 2026-12-21T16:45 | Gap and go | sell | MSFT | 25.89 | -0.05 | exit signal |
| 2026-12-21T16:40 | OBV trend · 1h | buy | ETHU | 2.62 | — | entry |
| 2026-12-21T16:30 | Connors RSI(2) · 1h | sell | LABU | 17.55 | 0.17 | exit signal |
| 2026-12-21T16:30 | OBV trend · 1h | buy | LABU | 4.35 | — | entry signal |
| 2026-12-21T16:30 | ROC + volume · 1h | sell | AMD | 2.38 | 0.01 | exit signal |
| 2026-12-21T16:30 | Trend pullback · 1h | buy | LABU | 20.20 | — | entry signal |
| 2026-12-21T16:30 | Heikin-Ashi · 1h | buy | PLTR | 3.52 | — | rebalance up |
| 2026-12-21T16:30 | Heikin-Ashi · 1h | buy | NVDA | 3.48 | — | rebalance up |
| 2026-12-21T16:30 | Heikin-Ashi · 1h | buy | META | 6.75 | — | entry signal |
| 2026-12-21T16:30 | Heikin-Ashi · 1h | buy | GOOGL | 3.44 | — | rebalance up |
| 2026-12-21T16:30 | Heikin-Ashi · 1h | buy | AMZN | 6.75 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
