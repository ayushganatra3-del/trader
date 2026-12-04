# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T19:35:05.000137+00:00 · 84414 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.70 (-23.30%)

Closed trades 289, win rate 37.7%, fees £7.63, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 30.68 | -0.04 |
| TNA | 30.52 | -0.13 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-04 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-03)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.46 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, LABU 5.5, PLTR 5.0, AMZN 4.5, IWM 4.0, AMD 3.6

### AI bees (Jev: typesafe/jev-1.13)

Today: 34839 decisions in 3102 calls, $0.4346 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T19:35 | 3 / 11 / 16 | TECL 14% |  |
| Breezy | 2026-12-04T19:35 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-04T19:35 | 2 / 21 / 7 | COIN 61% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | TNA | 3.62 | +9.11% | 13 |
| CCI reversion | IWM | 3.57 | +2.06% | 12 |
| Stochastic reversion | LABU | 3.50 | +15.73% | 8 |
| Stochastic reversion | TNA | 3.49 | +11.81% | 12 |
| Williams %R | IWM | 3.33 | +1.90% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.37 | 19.37 | 30 | 63.3 | 23.01 | 3.43 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.05 | 17.05 | 0 | — | 14.83 | 4.95 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.26 | 3.26 | 0 | — | 2.91 | 0.88 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 100.93 | 0.93 | 72 | 47.2 | 7.09 | 1.39 | -16.12 | 64 |
| 6 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 7.37 | 2.38 | -4.07 | 207 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.07 | 0.07 | 0 | — | 1.62 | 0.48 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Hold SPY | benchmark | 96.68 | -3.31 | 0 | — | -5.59 | -1.37 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 12 | Agent (rotation) | meta | 96.09 | -3.91 | 290 | 34.8 | 2.33 | 0.81 | -4.98 | 205 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -3.16 | -2.80 | -4.55 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.55 | -7.45 | 0 | — | -10.24 | -2.11 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.51 | -10.49 | 548 | 36.3 | -1.55 | -0.38 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.38 | -10.76 | 20 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.18 | -16.82 | 24 | 20.8 | -18.19 | -4.35 | -19.03 | 17 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 23 | VWAP reversion · 1h | reversion | 81.13 | -18.87 | 200 | 40.0 | -18.43 | -3.68 | -20.11 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 81.00 | -19.00 | 89 | 19.1 | -15.67 | -5.90 | -15.85 | 62 |
| 25 | Opening range 15m | breakout | 80.14 | -19.86 | 713 | 33.9 | -12.91 | -3.41 | -19.41 | 692 |
| 26 | Agent (aggressive) | meta | 79.03 | -20.97 | 131 | 37.4 | -12.68 | -3.09 | -16.94 | 96 |
| 27 | Max aggression: 5-day momentum ⏸ | meta | 78.03 | -21.97 | 30 | 40.0 | -48.74 | -1.89 | -67.33 | 21 |
| 28 | Agent | meta | 76.70 | -23.30 | 289 | 37.7 | -23.63 | -5.03 | -26.29 | 219 |
| 29 | Parabolic SAR · 1h | trend | 75.41 | -24.59 | 252 | 30.6 | -27.40 | -5.90 | -27.46 | 186 |
| 30 | Max aggression: 1-day momentum ⏸ | meta | 74.24 | -25.76 | 38 | 28.9 | -51.95 | -2.96 | -63.62 | 36 |
| 31 | Connors RSI(2) · 1h | reversion | 74.21 | -25.79 | 269 | 39.4 | -15.89 | -7.18 | -16.17 | 70 |
| 32 | Keltner breakout · 1h | breakout | 74.03 | -25.97 | 163 | 25.2 | -24.69 | -5.61 | -25.07 | 137 |
| 33 | Volume breakout · 1h | breakout | 73.88 | -26.12 | 225 | 34.2 | -18.47 | -8.12 | -20.33 | 62 |
| 34 | Ichimoku · 1h | trend | 73.52 | -26.48 | 129 | 15.5 | -25.52 | -6.30 | -26.29 | 94 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.39 | -26.61 | 3 | 0.0 | -21.10 | -2.40 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 72.87 | -27.13 | 105 | 12.4 | -30.19 | -7.78 | -30.36 | 78 |
| 37 | Daily: Momentum burst | daily | 72.67 | -27.33 | 32 | 18.8 | -30.09 | -3.97 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.47 | -28.53 | 300 | 21.3 | -39.39 | -7.06 | -40.29 | 293 |
| 39 | Supertrend · 1h | trend | 67.45 | -32.55 | 244 | 20.9 | -38.04 | -6.80 | -38.37 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.18 | -34.82 | 236 | 24.6 | -34.59 | -8.87 | -34.82 | 191 |
| 41 | RSI momentum · 1h | momentum | 64.35 | -35.65 | 223 | 16.6 | -40.80 | -8.46 | -41.03 | 183 |
| 42 | OBV trend · 1h | momentum | 63.59 | -36.41 | 371 | 19.4 | -38.05 | -8.88 | -38.12 | 194 |
| 43 | EMA 20/50 cross · 1h | trend | 62.81 | -37.19 | 148 | 9.5 | -36.05 | -9.83 | -36.26 | 114 |
| 44 | MACD zero-line · 1h | trend | 62.41 | -37.59 | 223 | 20.6 | -34.94 | -8.56 | -35.09 | 185 |
| 45 | Donchian 20/10 · 1h | breakout | 61.96 | -38.04 | 208 | 17.8 | -39.54 | -8.15 | -40.14 | 187 |
| 46 | Triple EMA stack · 1h | trend | 61.78 | -38.22 | 196 | 14.3 | -35.80 | -8.26 | -36.01 | 141 |
| 47 | Stochastic reversion · 1h | reversion | 61.18 | -38.82 | 466 | 38.4 | -41.24 | -4.49 | -42.88 | 449 |
| 48 | ROC + volume · 1h ⏸ | momentum | 60.73 | -39.27 | 517 | 27.9 | -35.33 | -6.25 | -35.97 | 308 |
| 49 | Heikin-Ashi · 1h | trend | 59.57 | -40.43 | 634 | 23.8 | -44.73 | -8.12 | -45.41 | 603 |
| 50 | EMA 9/21 cross · 1h | trend | 59.25 | -40.75 | 345 | 13.3 | -40.98 | -8.63 | -41.94 | 297 |
| 51 | Hold BTC ⏸ | benchmark | 58.73 | -41.27 | 5 | 0.0 | -42.03 | -6.60 | -43.73 | 1 |
| 52 | MFI reversion · 1h | reversion | 54.60 | -45.40 | 611 | 32.1 | -44.82 | -6.18 | -44.82 | 203 |
| 53 | MACD cross · 1h | trend | 54.08 | -45.92 | 553 | 22.1 | -55.04 | -9.82 | -55.05 | 490 |
| 54 | CCI reversion · 1h | reversion | 51.16 | -48.84 | 514 | 39.1 | -50.63 | -8.08 | -52.27 | 509 |
| 55 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.40 | -9.36 | -57.10 | 703 |
| 56 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.93 | -9.82 | -59.54 | 601 |
| 57 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -40.33 | -98.92 | 5353 |
| 58 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.72 | -31.14 | -82.86 | 1360 |
| 59 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.00 | -41.33 | -93.00 | 2321 |
| 60 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.05 | -28.94 | -90.07 | 1866 |
| 61 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.29 | -30.33 | -89.30 | 2195 |
| 62 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.85 | -24.50 | -85.86 | 1821 |
| 63 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.85 | -43.82 | -97.86 | 3347 |
| 64 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.99 | -42.84 | -95.99 | 3246 |
| 65 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.03 | -33.22 | -92.04 | 2125 |
| 66 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.28 | -27.58 | -78.28 | 1494 |
| 67 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -58.46 | -99.74 | 6276 |
| 68 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.20 | -32.09 | -92.21 | 2458 |
| 69 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.29 | -33.54 | -93.34 | 3004 |
| 70 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.24 | -99.78 | 5995 |
| 71 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.30 | -37.15 | -92.32 | 2172 |
| 72 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.46 | -18.39 | -49.52 | 656 |
| 73 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.91 | -21.30 | -78.05 | 1628 |
| 74 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.93 | -11.96 | -60.61 | 1156 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.99 | -47.72 | -96.99 | 3143 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -19.96 | -1.98 | -28.14 | 250 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -60.14 | -99.18 | 5109 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.88 | -21.61 | -68.92 | 1189 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.88 | -38.86 | -93.88 | 2660 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.38 | -5.10 | -42.95 | 450 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -45.48 | -5.82 | -49.03 | 286 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.49 | -28.01 | -81.51 | 1600 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -68.41 | -99.76 | 6429 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.63 | -32.04 | -92.64 | 2520 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.64 | -20.52 | -85.69 | 2048 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.56 | -32.54 | -92.60 | 2157 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -49.60 | -98.36 | 4054 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.14 | -42.61 | -90.14 | 2220 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.76 | -27.46 | -65.76 | 762 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.20 | -22.36 | -69.21 | 1125 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.54 | -20.32 | -86.59 | 1845 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -51.45 | -98.28 | 4408 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.59 | -99.92 | 8136 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -48.48 | -6.77 | -53.77 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T19:35 | Agent | buy | IWM | 15.34 | — | rebalance up |
| 2026-12-04T19:30 | Agent | sell | IWM | 15.34 | -0.05 | rebalance down |
| 2026-12-04T19:30 | MFI reversion · 1h | buy | UPRO | 6.05 | — | entry signal |
| 2026-12-04T19:30 | MFI reversion · 1h | buy | GOOGL | 6.07 | — | entry signal |
| 2026-12-04T19:30 | MFI reversion · 1h | buy | ETHU | 6.07 | — | entry signal |
| 2026-12-04T19:30 | MFI reversion · 1h | buy | AMZN | 6.07 | — | entry signal |
| 2026-12-04T19:30 | MFI reversion · 1h | sell | TSLA | 4.82 | -0.02 | rebalance down |
| 2026-12-04T19:30 | MFI reversion · 1h | sell | SQQQ | 4.82 | 0.06 | rebalance down |
| 2026-12-04T19:30 | MFI reversion · 1h | sell | QQQ | 4.88 | -0.00 | rebalance down |
| 2026-12-04T19:30 | MFI reversion · 1h | sell | NVDA | 4.86 | 0.00 | rebalance down |
| 2026-12-04T19:30 | MFI reversion · 1h | sell | DOGE-USD | 4.87 | -0.09 | rebalance down |
| 2026-12-04T19:30 | CCI reversion · 1h | buy | SOXL | 5.67 | — | entry signal |
| 2026-12-04T19:30 | CCI reversion · 1h | buy | MSTR | 5.69 | — | entry signal |
| 2026-12-04T19:30 | CCI reversion · 1h | buy | ETHU | 5.69 | — | entry signal |
| 2026-12-04T19:30 | CCI reversion · 1h | buy | COIN | 5.69 | — | entry signal |
| 2026-12-04T19:30 | CCI reversion · 1h | sell | META | 4.49 | -0.01 | rebalance down |
| 2026-12-04T19:30 | CCI reversion · 1h | sell | ETH-USD | 3.04 | -0.06 | rebalance down |
| 2026-12-04T19:30 | CCI reversion · 1h | sell | DOGE-USD | 2.98 | -0.08 | rebalance down |
| 2026-12-04T19:30 | CCI reversion · 1h | sell | BITX | 2.63 | -0.14 | rebalance down |
| 2026-12-04T19:30 | CCI reversion · 1h | sell | AMD | 3.04 | 0.03 | rebalance down |
| 2026-12-04T19:30 | Stochastic reversion · 1h | buy | MSTR | 2.46 | — | entry signal |
| 2026-12-04T19:30 | Stochastic reversion · 1h | buy | MSFT | 3.06 | — | entry signal |
| 2026-12-04T19:30 | Stochastic reversion · 1h | buy | COIN | 3.06 | — | entry signal |
| 2026-12-04T19:30 | Stochastic reversion · 1h | sell | AMZN | 3.14 | 0.00 | rebalance down |
| 2026-12-04T19:30 | Connors RSI(2) · 1h | sell | PLTR | 18.62 | 0.11 | exit signal |
| 2026-12-04T19:30 | Volume breakout · 1h | sell | LABU | 18.14 | -0.16 | exit signal |
| 2026-12-04T19:30 | OBV trend · 1h | sell | TNA | 15.99 | -0.01 | exit signal |
| 2026-12-04T19:30 | Parabolic SAR · 1h | buy | SQQQ | 3.87 | — | rebalance up |
| 2026-12-04T19:30 | Parabolic SAR · 1h | sell | META | 15.08 | -0.03 | exit signal |
| 2026-12-04T19:30 | EMA 9/21 cross · 1h | buy | SQQQ | 11.85 | — | entry |
| 2026-12-04T19:30 | EMA 9/21 cross · 1h | sell | AMD | 11.98 | 0.24 | exit signal |
| 2026-12-04T19:15 | Agent | sell | LABU | 15.51 | 0.16 | selected signal exited |
| 2026-12-04T19:06 | MFI reversion · 1h | buy | TSLA | 10.93 | — | entry |
| 2026-12-04T19:06 | MFI reversion · 1h | buy | SQQQ | 4.75 | — | rebalance up |
| 2026-12-04T19:06 | MFI reversion · 1h | buy | QQQ | 4.82 | — | rebalance up |
| 2026-12-04T19:06 | MFI reversion · 1h | buy | NVDA | 4.79 | — | rebalance up |
| 2026-12-04T19:06 | MFI reversion · 1h | buy | DOGE-USD | 4.87 | — | rebalance up |
| 2026-12-04T19:06 | MFI reversion · 1h | sell | SPY | 6.84 | -0.00 | target is flat |
| 2026-12-04T19:06 | MFI reversion · 1h | sell | GOOGL | 7.80 | 0.00 | target is flat |
| 2026-12-04T19:06 | MFI reversion · 1h | sell | AMZN | 6.88 | 0.03 | target is flat |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 19:35:05.000137+00:00 -> 2026-12-04 19:45:05.000137+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 19:35:05.000137+00:00 -> 2026-12-04 19:45:05.000137+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
