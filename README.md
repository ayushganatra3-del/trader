# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T16:01:05.000137+00:00 · 89123 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.20 (-24.80%)

Closed trades 301, win rate 37.5%, fees £7.85, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| QQQ | 15.03 | -0.01 |
| TSLA | 29.81 | -0.40 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-08 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-07)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 32.44 · VIX 23.26 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.7, META 5.3, LABU 4.9, PLTR 4.2, AAPL 3.5, TSLA 2.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 4860 decisions in 162 calls, $0.0569 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-08T16:01 | 1 / 4 / 24 | cash |  |
| Breezy | 2026-12-08T16:01 | 0 / 20 / 9 | cash |  |
| Boozy | 2026-12-08T16:01 | 2 / 22 / 5 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.37 | +1.83% | 10 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Z-score reversion | TSLA | 2.32 | +2.38% | 6 |
| MFI reversion | QQQ | 2.28 | +0.87% | 4 |
| Bollinger reversion | TSLA | 2.22 | +2.46% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 18.37 | 2.80 | -8.32 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.01 | 16.01 | 0 | — | 13.55 | 4.41 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 1.23 | 0.38 | -9.11 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.64 | 4.64 | 0 | — | 4.64 | 1.19 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.38 | 2.43 | -4.07 | 203 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.33 | -2.67 | 0 | — | -1.26 | -0.13 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.60 | -1.13 | -5.48 | 23 |
| 10 | Copy: Insider buying | copy | 96.21 | -3.79 | 75 | 49.3 | 3.66 | 0.77 | -13.09 | 69 |
| 11 | Hold SPY | benchmark | 95.42 | -4.58 | 0 | — | -7.34 | -1.85 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.64 | -4.94 | -6.77 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.82 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -6.17 | -7.54 | -6.19 | 44 |
| 15 | Agent (rotation) | meta | 92.06 | -7.94 | 309 | 34.6 | -1.33 | -0.27 | -7.23 | 221 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.55 | -8.45 | 0 | — | -11.42 | -2.36 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.95 | -11.05 | 560 | 36.1 | -0.97 | -0.20 | -10.11 | 507 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.14 | -8.01 | -11.96 | 21 |
| 19 | Trend pullback · 1h | trend | 87.30 | -12.70 | 128 | 22.7 | -4.09 | -3.22 | -6.66 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.94 | -4.94 | -19.35 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.62 | -17.38 | 92 | 21.7 | -12.90 | -4.57 | -14.95 | 56 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.78 | -4.37 | -18.00 | 17 |
| 24 | Agent (aggressive) | meta | 78.73 | -21.27 | 137 | 38.0 | -9.48 | -2.46 | -13.17 | 92 |
| 25 | Opening range 15m | breakout | 78.68 | -21.32 | 734 | 33.5 | -13.62 | -3.60 | -18.20 | 671 |
| 26 | Max aggression: 5-day momentum | meta | 78.02 | -21.98 | 30 | 40.0 | -51.15 | -2.07 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.43 | -24.57 | 207 | 39.1 | -23.83 | -4.33 | -25.68 | 149 |
| 28 | Agent | meta | 75.20 | -24.80 | 301 | 37.5 | -22.15 | -4.97 | -23.61 | 208 |
| 29 | Volume breakout · 1h | breakout | 74.38 | -25.62 | 228 | 34.2 | -18.16 | -7.98 | -19.74 | 56 |
| 30 | Parabolic SAR · 1h | trend | 73.51 | -26.49 | 259 | 29.7 | -27.51 | -5.89 | -28.01 | 191 |
| 31 | Connors RSI(2) · 1h | reversion | 72.52 | -27.48 | 274 | 39.4 | -17.16 | -7.13 | -17.83 | 71 |
| 32 | ADX DI cross · 1h | trend | 71.39 | -28.61 | 312 | 21.8 | -36.59 | -6.28 | -37.84 | 285 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 71.35 | -28.65 | 3 | 0.0 | -20.85 | -2.36 | -30.17 | 1 |
| 34 | Ichimoku · 1h | trend | 71.16 | -28.84 | 133 | 15.8 | -26.62 | -6.59 | -26.96 | 102 |
| 35 | Keltner breakout · 1h | breakout | 70.98 | -29.02 | 170 | 25.3 | -28.86 | -6.62 | -28.88 | 140 |
| 36 | Donchian 55/20 · 1h | breakout | 69.79 | -30.21 | 112 | 13.4 | -32.76 | -8.00 | -32.77 | 81 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 69.78 | -30.22 | 40 | 27.5 | -56.66 | -3.43 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.81 | -32.19 | 35 | 17.1 | -34.33 | -4.59 | -35.06 | 28 |
| 39 | Supertrend · 1h | trend | 65.65 | -34.35 | 253 | 21.7 | -37.44 | -6.57 | -37.89 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 65.63 | -34.37 | 245 | 25.7 | -32.23 | -7.93 | -33.48 | 187 |
| 41 | MACD zero-line · 1h | trend | 63.33 | -36.67 | 229 | 21.8 | -33.05 | -7.87 | -34.42 | 187 |
| 42 | RSI momentum · 1h | momentum | 63.07 | -36.93 | 232 | 17.7 | -39.96 | -8.11 | -39.99 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 62.87 | -37.13 | 216 | 19.9 | -35.82 | -6.96 | -37.25 | 179 |
| 44 | OBV trend · 1h | momentum | 61.02 | -38.98 | 389 | 19.3 | -40.70 | -9.50 | -40.87 | 198 |
| 45 | EMA 20/50 cross · 1h | trend | 60.97 | -39.03 | 159 | 8.8 | -37.65 | -9.89 | -37.65 | 121 |
| 46 | Heikin-Ashi · 1h | trend | 60.06 | -39.95 | 658 | 24.5 | -42.73 | -7.33 | -44.55 | 601 |
| 47 | ROC + volume · 1h | momentum | 59.82 | -40.18 | 528 | 27.8 | -35.51 | -6.27 | -35.86 | 303 |
| 48 | Triple EMA stack · 1h | trend | 59.68 | -40.32 | 205 | 14.1 | -39.65 | -9.45 | -39.82 | 147 |
| 49 | Stochastic reversion · 1h | reversion | 58.93 | -41.07 | 497 | 36.6 | -43.77 | -4.82 | -44.88 | 435 |
| 50 | Hold BTC | benchmark | 58.88 | -41.12 | 6 | 0.0 | -44.67 | -5.47 | -51.56 | 1 |
| 51 | EMA 9/21 cross · 1h | trend | 57.90 | -42.09 | 355 | 14.1 | -40.71 | -8.28 | -41.45 | 287 |
| 52 | MACD cross · 1h | trend | 53.16 | -46.84 | 568 | 22.2 | -52.40 | -8.46 | -55.82 | 484 |
| 53 | MFI reversion · 1h | reversion | 52.12 | -47.88 | 634 | 31.9 | -41.58 | -6.03 | -44.72 | 187 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.65 | -9.67 | -59.75 | 688 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.99 | -9.87 | -59.07 | 585 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.96 | -37.45 | -98.97 | 5375 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.94 | -29.37 | -82.94 | 1360 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.23 | -41.29 | -93.23 | 2312 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.95 | -26.82 | -90.99 | 1855 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.46 | -29.60 | -89.46 | 2164 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.99 | -24.64 | -86.01 | 1812 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -42.30 | -97.87 | 3319 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.93 | -42.21 | -95.93 | 3198 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.90 | -34.69 | -92.91 | 2173 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.09 | -28.71 | -79.09 | 1491 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -56.00 | -99.74 | 6237 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.47 | -31.80 | -92.48 | 2425 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.65 | -33.73 | -93.68 | 3004 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.23 | -99.78 | 5899 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.40 | -37.19 | -92.40 | 2134 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.54 | -18.86 | -50.68 | 656 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.33 | -21.57 | -80.59 | 1713 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.26 | -11.71 | -60.98 | 1130 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.77 | -47.69 | -96.77 | 3062 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.16 | -4.14 | -34.66 | 219 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -51.14 | -8.17 | -51.14 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -55.16 | -99.23 | 5082 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.20 | -21.42 | -70.20 | 1184 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.82 | -37.93 | -93.82 | 2602 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.68 | -4.77 | -46.75 | 267 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -45.17 | -5.44 | -45.23 | 451 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.02 | -28.03 | -82.06 | 1574 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -61.60 | -99.76 | 6414 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.03 | -29.53 | -93.03 | 2510 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.29 | -21.13 | -86.29 | 2050 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.21 | -28.35 | -92.26 | 2141 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -48.18 | -98.38 | 4023 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.29 | -41.67 | -90.29 | 2191 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.99 | -26.95 | -65.99 | 750 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.98 | -19.50 | -68.01 | 1090 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.52 | -17.26 | -87.08 | 1839 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -47.90 | -98.25 | 4398 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.10 | -99.92 | 8028 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.33 | -5.89 | -48.09 | 294 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T16:00 | Agent | buy | QQQ | 15.04 | — | following MFI reversion |
| 2026-12-08T16:00 | Donchian 20/10 · 1h | sell | XRP-USD | 15.77 | -0.07 | exit signal |
| 2026-12-08T16:00 | OBV trend · 1h | sell | XRP-USD | 15.16 | -0.17 | exit signal |
| 2026-12-08T16:00 | RSI momentum · 1h | buy | PLTR | 6.28 | — | rebalance up |
| 2026-12-08T16:00 | RSI momentum · 1h | buy | META | 3.22 | — | rebalance up |
| 2026-12-08T16:00 | RSI momentum · 1h | buy | AAPL | 3.21 | — | rebalance up |
| 2026-12-08T16:00 | RSI momentum · 1h | sell | XRP-USD | 12.59 | -0.02 | exit signal |
| 2026-12-08T16:00 | ADX DI cross · 1h | sell | XRP-USD | 11.88 | -0.16 | exit signal |
| 2026-12-08T16:00 | Parabolic SAR · 1h | buy | PLTR | 13.23 | — | rebalance up |
| 2026-12-08T16:00 | Parabolic SAR · 1h | buy | AMZN | 4.21 | — | rebalance up |
| 2026-12-08T16:00 | Parabolic SAR · 1h | sell | XRP-USD | 12.17 | -0.19 | exit signal |
| 2026-12-08T16:00 | Parabolic SAR · 1h | sell | BTC-USD | 12.08 | -0.37 | stop-loss |
| 2026-12-08T16:00 | MACD cross · 1h | sell | SOL-USD | 6.66 | -0.12 | exit signal |
| 2026-12-08T16:00 | Triple EMA stack · 1h | buy | PLTR | 9.20 | — | rebalance up |
| 2026-12-08T16:00 | Triple EMA stack · 1h | sell | BTC-USD | 14.79 | -0.42 | exit signal |
| 2026-12-08T16:00 | EMA 20/50 cross · 1h | buy | PLTR | 3.47 | — | rebalance up |
| 2026-12-08T16:00 | EMA 20/50 cross · 1h | buy | META | 4.88 | — | rebalance up |
| 2026-12-08T16:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 3.54 | — | rebalance up |
| 2026-12-08T16:00 | EMA 20/50 cross · 1h | sell | DOGE-USD | 10.11 | -0.20 | exit signal |
| 2026-12-08T16:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 2.93 | — | rebalance up |
| 2026-12-08T16:00 | EMA 9/21 cross · 1h | buy | AAPL | 3.10 | — | rebalance up |
| 2026-12-08T16:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 11.49 | -0.28 | exit signal |
| 2026-12-08T15:55 | OBV trend · 1h | sell | META | 15.21 | 0.13 | target is flat |
| 2026-12-08T15:55 | EMA 9/21 cross · 1h | buy | AAPL | 2.90 | — | rebalance up |
| 2026-12-08T15:55 | EMA 9/21 cross · 1h | sell | XRP-USD | 2.90 | -0.00 | rebalance down |
| 2026-12-08T15:50 | MFI reversion · 1h | buy | BITX | 10.23 | — | rebalance up |
| 2026-12-08T15:50 | MFI reversion · 1h | sell | QQQ | 10.46 | -0.02 | target is flat |
| 2026-12-08T15:45 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 94.29 | -1.08 | target is flat |
| 2026-12-08T15:45 | MFI reversion · 1h | buy | BITX | 2.87 | — | entry |
| 2026-12-08T15:45 | MFI reversion · 1h | sell | QQQ | 2.62 | -0.01 | rebalance down |
| 2026-12-08T15:45 | Stochastic reversion · 1h | buy | TSLA | 3.20 | — | rebalance up |
| 2026-12-08T15:45 | Stochastic reversion · 1h | sell | TNA | 3.37 | -0.11 | stop-loss |
| 2026-12-08T15:45 | Stochastic reversion · 1h | sell | IWM | 5.37 | -0.06 | stop-loss |
| 2026-12-08T15:45 | Triple EMA stack · 1h | buy | PLTR | 3.00 | — | rebalance up |
| 2026-12-08T15:45 | Triple EMA stack · 1h | sell | SQQQ | 3.00 | -0.03 | rebalance down |
| 2026-12-08T15:45 | EMA 20/50 cross · 1h | buy | XRP-USD | 3.97 | — | rebalance up |
| 2026-12-08T15:45 | EMA 20/50 cross · 1h | buy | SQQQ | 3.42 | — | rebalance up |
| 2026-12-08T15:45 | EMA 20/50 cross · 1h | buy | DOGE-USD | 4.07 | — | rebalance up |
| 2026-12-08T15:45 | EMA 20/50 cross · 1h | sell | IWM | 6.78 | -0.14 | stop-loss |
| 2026-12-08T15:45 | Opening range 30m | buy | SQQQ | 22.23 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 16:01:05.000137+00:00 -> 2026-12-08 16:11:05.000137+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
