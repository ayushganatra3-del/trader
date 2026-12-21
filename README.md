# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-21T20:05:05.000150+00:00 · 107699 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.20 (-23.80%)

Closed trades 359, win rate 40.1%, fees £8.97, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| BITX | 15.18 | -0.10 |
| NVDA | 15.26 | +0.01 |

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

Today: 41328 decisions in 3579 calls, $0.5128 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-21T20:05 | 4 / 12 / 14 | AAPL 16%, AMZN 16% |  |
| Breezy | 2026-12-21T20:05 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-21T20:05 | 3 / 23 / 4 | COIN 80% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.45 | 18.45 | 0 | — | 6.33 | 2.09 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.43 | 2.05 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 3.32 | 0.66 | -20.87 | 26 |
| 4 | Gap and go | momentum | 103.51 | 3.51 | 306 | 35.9 | 12.67 | 3.69 | -4.07 | 213 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | 0.25 | 0.19 | -10.18 | 0 |
| 6 | Copy: Insider buying | copy | 102.59 | 2.59 | 88 | 45.5 | 10.85 | 1.76 | -13.58 | 67 |
| 7 | Three white soldiers · 1h | momentum | 102.45 | 2.45 | 36 | 27.8 | 6.74 | 1.69 | -3.43 | 20 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 101.46 | 1.46 | 0 | — | 2.35 | 0.60 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.45 | -1.54 | 0 | — | -5.12 | -1.08 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -2.11 | -1.10 | -6.78 | 42 |
| 13 | Agent (rotation) | meta | 95.79 | -4.21 | 388 | 35.8 | 0.82 | 0.32 | -9.40 | 232 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.65 | -5.35 | 0 | — | -7.43 | -1.34 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.64 | -8.36 | 60 | 25.0 | -12.75 | -1.69 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.27 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.32 | -14.68 | 657 | 36.2 | -5.72 | -1.61 | -10.11 | 499 |
| 20 | Squeeze breakout · 1h | breakout | 84.27 | -15.73 | 106 | 21.7 | -8.52 | -2.44 | -13.94 | 57 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.36 | -1.17 | -26.65 | 3 |
| 22 | Trend pullback · 1h | trend | 80.59 | -19.41 | 150 | 20.7 | -12.50 | -4.90 | -12.73 | 32 |
| 23 | Agent (aggressive) | meta | 80.15 | -19.85 | 165 | 41.2 | -5.87 | -1.56 | -11.73 | 85 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 80.09 | -19.91 | 3 | 0.0 | -8.98 | -0.78 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.98 | -20.02 | 28 | 21.4 | -12.54 | -3.11 | -15.90 | 19 |
| 26 | Agent | meta | 76.20 | -23.80 | 359 | 40.1 | -18.19 | -3.77 | -23.19 | 203 |
| 27 | Opening range 15m | breakout | 75.61 | -24.39 | 848 | 34.3 | -14.97 | -3.94 | -18.32 | 652 |
| 28 | Parabolic SAR · 1h | trend | 74.79 | -25.21 | 301 | 29.2 | -29.48 | -4.95 | -34.86 | 193 |
| 29 | VWAP reversion · 1h | reversion | 73.73 | -26.27 | 240 | 40.4 | -22.92 | -4.08 | -24.13 | 129 |
| 30 | Volume breakout · 1h | breakout | 73.67 | -26.33 | 261 | 36.0 | -12.47 | -5.06 | -15.93 | 62 |
| 31 | Keltner breakout · 1h | breakout | 72.10 | -27.90 | 198 | 25.8 | -23.15 | -4.67 | -30.37 | 148 |
| 32 | ADX DI cross · 1h | trend | 70.29 | -29.71 | 364 | 21.4 | -34.42 | -5.38 | -39.67 | 300 |
| 33 | Connors RSI(2) · 1h | reversion | 69.55 | -30.45 | 316 | 39.2 | -14.19 | -6.79 | -14.71 | 85 |
| 34 | Ichimoku · 1h | trend | 69.42 | -30.58 | 147 | 15.0 | -20.85 | -5.10 | -23.01 | 94 |
| 35 | Donchian 55/20 · 1h | breakout | 69.21 | -30.79 | 128 | 14.1 | -26.50 | -6.63 | -29.01 | 88 |
| 36 | Bollinger breakout · 1h | breakout | 68.03 | -31.97 | 280 | 26.8 | -26.76 | -5.06 | -34.54 | 195 |
| 37 | Daily: Momentum burst | daily | 67.82 | -32.18 | 41 | 14.6 | -32.97 | -4.22 | -38.38 | 38 |
| 38 | MACD zero-line · 1h | trend | 67.56 | -32.44 | 259 | 24.7 | -20.42 | -3.81 | -27.84 | 172 |
| 39 | Supertrend · 1h | trend | 66.75 | -33.25 | 284 | 23.2 | -29.58 | -4.77 | -34.41 | 196 |
| 40 | RSI momentum · 1h | momentum | 65.76 | -34.24 | 262 | 17.9 | -29.69 | -5.51 | -35.64 | 179 |
| 41 | Donchian 20/10 · 1h | breakout | 65.15 | -34.85 | 247 | 19.8 | -28.53 | -4.91 | -35.27 | 179 |
| 42 | Max aggression: 1-day momentum | meta | 63.06 | -36.94 | 46 | 30.4 | -29.26 | -0.84 | -55.29 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 62.65 | -37.35 | 179 | 11.2 | -26.29 | -5.34 | -31.12 | 113 |
| 44 | Heikin-Ashi · 1h | trend | 60.41 | -39.59 | 777 | 26.3 | -33.46 | -4.79 | -39.93 | 592 |
| 45 | Stochastic reversion · 1h | reversion | 60.17 | -39.83 | 606 | 38.0 | -38.85 | -3.93 | -42.23 | 437 |
| 46 | Max aggression: 5-day momentum | meta | 59.99 | -40.01 | 37 | 35.1 | -57.62 | -2.24 | -67.77 | 24 |
| 47 | ROC + volume · 1h | momentum | 59.44 | -40.56 | 617 | 28.5 | -33.64 | -5.13 | -40.92 | 318 |
| 48 | Triple EMA stack · 1h | trend | 58.94 | -41.06 | 240 | 15.4 | -29.65 | -5.96 | -34.16 | 150 |
| 49 | Hold BTC | benchmark | 57.45 | -42.55 | 7 | 14.3 | -46.20 | -5.21 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.16 | -42.84 | 398 | 14.3 | -32.34 | -5.50 | -38.22 | 284 |
| 51 | OBV trend · 1h | momentum | 56.50 | -43.50 | 466 | 19.7 | -38.43 | -8.21 | -41.13 | 209 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.68 | -8.79 | -61.90 | 649 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.79 | -8.35 | -55.96 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -34.25 | -98.91 | 5345 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.08 | -25.54 | -83.11 | 1324 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.43 | -36.94 | -92.43 | 2241 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.56 | -24.87 | -89.56 | 1793 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.00 | -28.62 | -89.00 | 2114 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.24 | -21.96 | -82.36 | 1747 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.55 | -39.27 | -97.55 | 3255 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.84 | -40.22 | -95.84 | 3196 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.87 | -31.25 | -91.87 | 2155 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.95 | -27.11 | -77.95 | 1480 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -49.70 | -99.73 | 6127 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.58 | -6.65 | -53.38 | 475 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.46 | -28.75 | -91.46 | 2369 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.02 | -32.10 | -93.02 | 2969 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -59.21 | -99.77 | 5796 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.40 | -37.17 | -92.40 | 2084 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.55 | -22.48 | -52.76 | 641 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.55 | -25.95 | -84.55 | 1854 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.74 | -8.90 | -58.65 | 1121 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.28 | -44.75 | -96.28 | 3051 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.54 | -3.95 | -39.53 | 203 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.27 | -6.37 | -50.26 | 474 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -51.38 | -99.17 | 4963 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.76 | -20.74 | -69.76 | 1220 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.96 | -37.67 | -93.96 | 2608 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.44 | -4.02 | -45.17 | 273 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.09 | -4.64 | -44.07 | 417 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.93 | -29.88 | -82.93 | 1545 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.59 | -99.74 | 6226 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.71 | -28.54 | -92.76 | 2469 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.55 | -21.96 | -86.90 | 1932 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.49 | -27.84 | -91.49 | 2087 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -46.46 | -98.38 | 3950 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.78 | -42.11 | -90.79 | 2207 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.56 | -29.88 | -68.56 | 801 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.61 | -16.67 | -64.72 | 1066 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.33 | -16.80 | -87.41 | 1803 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -44.74 | -98.25 | 4280 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -100.07 | -99.90 | 7806 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.68 | -4.43 | -42.06 | 194 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.56 | -5.02 | -44.46 | 257 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-21T20:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 17.40 | — | entry signal |
| 2026-12-21T19:45 | Agent | buy | NVDA | 15.25 | — | following Z-score reversion |
| 2026-12-21T19:30 | Agent (rotation) | sell | AMD | 7.86 | -0.17 | selected signal exited |
| 2026-12-21T19:30 | Connors RSI(2) · 1h | sell | AMD | 17.39 | 0.04 | exit signal |
| 2026-12-21T19:30 | Squeeze breakout · 1h | sell | AMD | 22.57 | 2.54 | exit signal |
| 2026-12-21T19:30 | Bollinger breakout · 1h | sell | AMD | 3.55 | 0.40 | exit signal |
| 2026-12-21T19:30 | ROC + volume · 1h | sell | MSTR | 3.27 | -0.04 | exit signal |
| 2026-12-21T19:30 | MACD zero-line · 1h | buy | UPRO | 3.65 | — | rebalance up |
| 2026-12-21T19:30 | MACD zero-line · 1h | sell | TQQQ | 4.14 | 0.24 | exit signal |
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

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
