# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-21T19:05:05.000136+00:00 · 107639 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.20 (-23.80%)

Closed trades 359, win rate 40.1%, fees £8.96, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| BITX | 15.19 | -0.08 |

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

Today: 35961 decisions in 3399 calls, $0.4501 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-21T19:05 | 7 / 9 / 14 | cash |  |
| Breezy | 2026-12-21T19:05 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-21T19:05 | 6 / 20 / 4 | COIN 69% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.46 | 18.46 | 0 | — | 6.51 | 2.13 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 8.37 | 1.82 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 3.83 | 0.73 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.51 | 3.51 | 306 | 35.9 | 13.68 | 3.91 | -4.07 | 226 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | 0.11 | 0.16 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 102.57 | 2.57 | 36 | 27.8 | 6.85 | 1.70 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.51 | 2.51 | 88 | 45.5 | 10.78 | 1.73 | -13.58 | 67 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 101.72 | 1.72 | 0 | — | 2.61 | 0.65 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.40 | -1.60 | 0 | — | -5.34 | -1.13 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -2.17 | -1.12 | -6.84 | 42 |
| 13 | Agent (rotation) | meta | 95.77 | -4.23 | 387 | 35.9 | 0.76 | 0.30 | -9.93 | 242 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.82 | -5.18 | 0 | — | -7.43 | -1.33 | -14.10 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.64 | -8.36 | 60 | 25.0 | -12.75 | -1.68 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.67 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.26 | -14.74 | 657 | 36.2 | -5.23 | -1.43 | -10.11 | 501 |
| 20 | Squeeze breakout · 1h | breakout | 84.21 | -15.79 | 105 | 21.0 | -8.03 | -2.28 | -13.17 | 57 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.46 | -1.07 | -26.65 | 3 |
| 22 | Trend pullback · 1h | trend | 80.59 | -19.41 | 150 | 20.7 | -12.50 | -4.86 | -12.73 | 32 |
| 23 | Agent (aggressive) | meta | 80.19 | -19.81 | 165 | 41.2 | -5.87 | -1.55 | -11.73 | 88 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 80.04 | -19.96 | 3 | 0.0 | -7.45 | -0.58 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 80.02 | -19.98 | 28 | 21.4 | -12.88 | -3.19 | -15.90 | 19 |
| 26 | Agent | meta | 76.20 | -23.80 | 359 | 40.1 | -18.21 | -3.74 | -23.19 | 209 |
| 27 | Opening range 15m | breakout | 75.57 | -24.43 | 848 | 34.3 | -15.58 | -4.11 | -18.39 | 658 |
| 28 | Parabolic SAR · 1h | trend | 74.85 | -25.15 | 301 | 29.2 | -28.73 | -4.88 | -34.20 | 192 |
| 29 | VWAP reversion · 1h | reversion | 73.73 | -26.27 | 240 | 40.4 | -22.94 | -4.05 | -24.16 | 132 |
| 30 | Volume breakout · 1h | breakout | 73.67 | -26.33 | 261 | 36.0 | -12.81 | -5.17 | -16.26 | 63 |
| 31 | Keltner breakout · 1h | breakout | 72.08 | -27.92 | 198 | 25.8 | -20.75 | -4.07 | -29.25 | 151 |
| 32 | ADX DI cross · 1h | trend | 70.30 | -29.70 | 364 | 21.4 | -35.87 | -5.46 | -41.03 | 297 |
| 33 | Connors RSI(2) · 1h | reversion | 69.60 | -30.40 | 315 | 39.0 | -14.13 | -6.72 | -14.71 | 84 |
| 34 | Ichimoku · 1h | trend | 69.41 | -30.59 | 147 | 15.0 | -21.12 | -5.28 | -23.26 | 95 |
| 35 | Donchian 55/20 · 1h | breakout | 69.27 | -30.73 | 128 | 14.1 | -27.20 | -6.78 | -29.72 | 89 |
| 36 | Bollinger breakout · 1h | breakout | 68.02 | -31.98 | 279 | 26.5 | -24.95 | -4.68 | -32.89 | 195 |
| 37 | Daily: Momentum burst | daily | 67.91 | -32.09 | 41 | 14.6 | -32.81 | -4.15 | -38.38 | 38 |
| 38 | MACD zero-line · 1h | trend | 67.55 | -32.45 | 258 | 24.4 | -22.75 | -4.41 | -29.93 | 171 |
| 39 | Supertrend · 1h | trend | 66.78 | -33.22 | 284 | 23.2 | -30.65 | -4.96 | -35.44 | 202 |
| 40 | RSI momentum · 1h | momentum | 65.77 | -34.23 | 262 | 17.9 | -30.29 | -5.63 | -36.19 | 179 |
| 41 | Donchian 20/10 · 1h | breakout | 65.16 | -34.84 | 247 | 19.8 | -29.66 | -5.11 | -35.41 | 182 |
| 42 | Max aggression: 1-day momentum | meta | 62.94 | -37.06 | 46 | 30.4 | -29.39 | -0.84 | -55.29 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 62.66 | -37.34 | 179 | 11.2 | -26.91 | -5.97 | -31.72 | 114 |
| 44 | Heikin-Ashi · 1h | trend | 60.36 | -39.64 | 777 | 26.3 | -33.62 | -4.78 | -39.93 | 593 |
| 45 | Stochastic reversion · 1h | reversion | 60.28 | -39.72 | 606 | 38.0 | -37.72 | -3.75 | -41.28 | 441 |
| 46 | Max aggression: 5-day momentum | meta | 60.09 | -39.91 | 37 | 35.1 | -57.55 | -2.21 | -67.77 | 24 |
| 47 | ROC + volume · 1h | momentum | 59.44 | -40.56 | 616 | 28.6 | -33.64 | -5.08 | -40.86 | 319 |
| 48 | Triple EMA stack · 1h | trend | 58.98 | -41.02 | 240 | 15.4 | -30.11 | -5.94 | -34.63 | 154 |
| 49 | Hold BTC | benchmark | 57.47 | -42.53 | 7 | 14.3 | -46.01 | -5.14 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.19 | -42.81 | 398 | 14.3 | -31.75 | -5.30 | -37.71 | 284 |
| 51 | OBV trend · 1h | momentum | 56.52 | -43.48 | 466 | 19.7 | -40.82 | -8.58 | -43.43 | 216 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.89 | -8.78 | -62.15 | 653 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.93 | -8.58 | -57.15 | 596 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -33.40 | -98.91 | 5379 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.94 | -24.61 | -83.20 | 1323 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.44 | -35.80 | -92.44 | 2238 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.57 | -24.35 | -89.57 | 1799 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.04 | -27.90 | -89.04 | 2128 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.21 | -21.58 | -82.32 | 1746 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.55 | -37.81 | -97.55 | 3252 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.85 | -38.81 | -95.85 | 3201 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.88 | -30.25 | -91.88 | 2155 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.98 | -26.42 | -77.98 | 1483 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -47.03 | -99.73 | 6118 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.15 | -6.74 | -53.92 | 480 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.40 | -28.35 | -91.40 | 2371 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.00 | -31.04 | -93.00 | 2962 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.63 | -99.78 | 5775 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.34 | -35.67 | -92.34 | 2083 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.76 | -22.25 | -52.84 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.32 | -25.14 | -84.34 | 1860 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.73 | -8.80 | -58.63 | 1121 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.26 | -42.57 | -96.26 | 3058 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -41.94 | -4.59 | -44.37 | 208 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.43 | -6.16 | -49.58 | 475 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -48.38 | -99.16 | 4945 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.73 | -20.47 | -69.78 | 1215 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.92 | -36.77 | -93.92 | 2606 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.34 | -3.98 | -45.17 | 273 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.11 | -4.60 | -44.12 | 417 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.77 | -29.57 | -82.77 | 1560 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -52.19 | -99.74 | 6214 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.71 | -27.82 | -92.76 | 2467 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.68 | -21.82 | -86.88 | 1929 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.42 | -27.08 | -91.44 | 2087 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -43.93 | -98.38 | 3940 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.81 | -40.41 | -90.81 | 2212 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.69 | -29.42 | -68.69 | 804 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.83 | -16.54 | -64.86 | 1070 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.31 | -16.55 | -87.41 | 1801 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -42.81 | -98.25 | 4276 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -86.99 | -99.91 | 7825 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.83 | -4.43 | -42.06 | 194 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -33.50 | -3.79 | -44.18 | 268 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-21T19:05 | Agent (aggressive) | sell | AMD | 40.05 | -0.21 | selected signal exited |
| 2026-12-21T19:05 | Agent | sell | AMD | 15.19 | -0.08 | selected signal exited |
| 2026-12-21T19:00 | Opening range 30m | sell | ETHU | 17.09 | -0.19 | stop-loss |
| 2026-12-21T19:00 | Opening range 15m | sell | ETHU | 15.15 | -0.18 | stop-loss |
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

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
