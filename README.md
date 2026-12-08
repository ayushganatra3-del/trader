# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T15:00:05.000134+00:00 · 89073 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.14 (-24.86%)

Closed trades 300, win rate 37.3%, fees £7.84, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 15.02 | -0.01 |
| TSLA | 29.83 | -0.38 |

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

Today: 360 decisions in 12 calls, $0.0042 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-08T15:00 | 2 / 6 / 22 | cash |  |
| Breezy | 2026-12-08T15:00 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-08T15:00 | 3 / 19 / 8 | COIN 64% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.37 | +1.83% | 10 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Z-score reversion | TSLA | 2.32 | +2.38% | 6 |
| Bollinger reversion | TSLA | 2.22 | +2.46% | 9 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 118.70 | 18.70 | 31 | 61.3 | 18.56 | 2.84 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.48 | 16.48 | 0 | — | 14.10 | 4.57 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.69 | 0.64 | -9.11 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.96 | 4.96 | 0 | — | 5.13 | 1.27 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.41 | -0.59 | 260 | 31.5 | 7.47 | 2.46 | -4.07 | 203 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.31 | -2.69 | 0 | — | -1.26 | -0.13 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.20 | -5.59 | 24 |
| 10 | Copy: Insider buying | copy | 96.10 | -3.90 | 75 | 49.3 | 3.51 | 0.74 | -13.09 | 69 |
| 11 | Hold SPY | benchmark | 95.79 | -4.21 | 0 | — | -6.92 | -1.75 | -11.46 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.33 | -4.67 | 50 | 26.0 | -5.71 | -0.66 | -20.12 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.39 | -4.94 | -6.77 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.58 | -6.42 | 197 | 33.0 | -6.08 | -7.50 | -6.08 | 44 |
| 15 | Agent (rotation) | meta | 92.02 | -7.98 | 309 | 34.6 | -0.78 | -0.11 | -7.23 | 221 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.12 | -8.88 | 0 | — | -11.82 | -2.46 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 88.93 | -11.07 | 560 | 36.1 | -1.00 | -0.21 | -10.11 | 506 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.14 | -8.01 | -11.96 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.21 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.28 | -4.94 | -19.35 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.73 | -17.27 | 92 | 21.7 | -12.56 | -4.41 | -14.73 | 56 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.14 | -4.37 | -18.00 | 17 |
| 24 | Opening range 15m | breakout | 79.14 | -20.86 | 731 | 33.7 | -13.10 | -3.48 | -18.20 | 670 |
| 25 | Agent (aggressive) | meta | 78.50 | -21.50 | 136 | 37.5 | -9.74 | -2.54 | -13.17 | 92 |
| 26 | Max aggression: 5-day momentum | meta | 77.04 | -22.96 | 30 | 40.0 | -51.76 | -2.12 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.64 | -24.36 | 207 | 39.1 | -23.73 | -4.30 | -25.79 | 149 |
| 28 | Agent | meta | 75.14 | -24.86 | 300 | 37.3 | -22.84 | -5.10 | -24.24 | 208 |
| 29 | Volume breakout · 1h | breakout | 74.32 | -25.68 | 226 | 34.1 | -18.22 | -8.01 | -19.74 | 56 |
| 30 | Parabolic SAR · 1h | trend | 73.79 | -26.21 | 257 | 30.0 | -27.63 | -5.92 | -28.14 | 191 |
| 31 | Connors RSI(2) · 1h | reversion | 72.36 | -27.64 | 274 | 39.4 | -17.34 | -7.23 | -17.83 | 70 |
| 32 | ADX DI cross · 1h | trend | 71.43 | -28.57 | 311 | 21.9 | -36.68 | -6.30 | -37.84 | 285 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 71.42 | -28.58 | 3 | 0.0 | -21.02 | -2.35 | -30.17 | 1 |
| 34 | Ichimoku · 1h | trend | 71.28 | -28.72 | 133 | 15.8 | -26.50 | -6.56 | -26.82 | 101 |
| 35 | Keltner breakout · 1h | breakout | 71.05 | -28.95 | 170 | 25.3 | -27.67 | -6.25 | -27.67 | 141 |
| 36 | Donchian 55/20 · 1h | breakout | 69.97 | -30.03 | 112 | 13.4 | -32.59 | -7.94 | -32.69 | 80 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 69.78 | -30.22 | 40 | 27.5 | -55.76 | -3.35 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.47 | -32.53 | 35 | 17.1 | -34.61 | -4.64 | -35.04 | 28 |
| 39 | Supertrend · 1h | trend | 65.98 | -34.02 | 253 | 21.7 | -37.15 | -6.51 | -37.62 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.70 | -34.30 | 245 | 25.7 | -31.51 | -7.69 | -33.42 | 187 |
| 41 | MACD zero-line · 1h | trend | 63.13 | -36.87 | 229 | 21.8 | -33.26 | -7.92 | -34.41 | 187 |
| 42 | RSI momentum · 1h | momentum | 63.12 | -36.88 | 231 | 17.7 | -39.88 | -8.05 | -39.97 | 183 |
| 43 | Donchian 20/10 · 1h | breakout | 62.95 | -37.05 | 215 | 20.0 | -35.53 | -6.90 | -37.06 | 177 |
| 44 | EMA 20/50 cross · 1h | trend | 61.11 | -38.89 | 156 | 9.0 | -37.55 | -9.82 | -37.60 | 121 |
| 45 | OBV trend · 1h | momentum | 60.98 | -39.02 | 387 | 19.1 | -40.70 | -9.54 | -40.70 | 199 |
| 46 | Heikin-Ashi · 1h | trend | 60.51 | -39.49 | 656 | 24.5 | -42.31 | -7.27 | -44.57 | 601 |
| 47 | Triple EMA stack · 1h | trend | 59.76 | -40.24 | 204 | 14.2 | -39.34 | -9.30 | -39.35 | 145 |
| 48 | ROC + volume · 1h | momentum | 59.72 | -40.28 | 527 | 27.7 | -36.13 | -6.41 | -36.45 | 311 |
| 49 | Stochastic reversion · 1h | reversion | 59.55 | -40.45 | 494 | 36.8 | -44.18 | -4.85 | -45.28 | 438 |
| 50 | Hold BTC | benchmark | 59.29 | -40.71 | 6 | 0.0 | -44.26 | -5.41 | -51.56 | 1 |
| 51 | EMA 9/21 cross · 1h | trend | 58.03 | -41.97 | 354 | 14.1 | -40.44 | -8.21 | -41.38 | 288 |
| 52 | MACD cross · 1h | trend | 53.63 | -46.37 | 567 | 22.2 | -52.09 | -8.42 | -55.71 | 485 |
| 53 | MFI reversion · 1h | reversion | 52.53 | -47.47 | 632 | 32.0 | -40.20 | -5.73 | -44.73 | 185 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.83 | -9.34 | -58.16 | 673 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.61 | -9.75 | -58.64 | 581 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.96 | -37.46 | -98.96 | 5352 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.76 | -29.30 | -82.81 | 1360 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.14 | -41.01 | -93.16 | 2316 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.97 | -26.85 | -90.97 | 1855 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.36 | -29.52 | -89.36 | 2163 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.99 | -24.64 | -86.01 | 1815 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -42.30 | -97.87 | 3322 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.87 | -42.06 | -95.87 | 3205 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.86 | -34.66 | -92.86 | 2170 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.06 | -28.69 | -79.06 | 1491 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.15 | -99.74 | 6227 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.44 | -31.75 | -92.45 | 2433 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.66 | -33.73 | -93.69 | 3008 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.93 | -99.78 | 5905 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.40 | -37.19 | -92.40 | 2133 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.39 | -18.79 | -50.53 | 654 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.02 | -21.69 | -80.25 | 1705 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.97 | -11.32 | -59.94 | 1137 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -47.62 | -96.78 | 3063 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.23 | -3.62 | -39.62 | 219 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.53 | -8.03 | -50.92 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -54.55 | -99.22 | 5068 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.08 | -21.41 | -70.11 | 1183 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.82 | -37.93 | -93.82 | 2613 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.33 | -4.91 | -47.82 | 268 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -44.94 | -5.39 | -45.07 | 451 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.06 | -28.01 | -82.07 | 1581 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.90 | -99.76 | 6399 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.95 | -29.23 | -92.95 | 2496 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.26 | -20.93 | -86.27 | 2050 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.22 | -28.29 | -92.26 | 2134 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.67 | -98.38 | 4014 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.32 | -41.55 | -90.32 | 2191 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.81 | -26.74 | -65.83 | 750 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.88 | -19.55 | -67.88 | 1091 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.28 | -17.09 | -87.02 | 1820 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -47.52 | -98.24 | 4385 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -92.65 | -99.92 | 8035 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.99 | -5.36 | -46.88 | 281 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T15:00 | Max aggression: 1-day momentum | sell | SOXL | 69.78 | -3.53 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-08T15:00 | Agent (aggressive) | buy | SQQQ | 39.26 | — | following Bollinger reversion |
| 2026-12-08T15:00 | Agent | buy | SQQQ | 15.03 | — | following Bollinger reversion |
| 2026-12-08T15:00 | Bollinger breakout · 1h | sell | XRP-USD | 16.23 | -0.34 | exit signal |
| 2026-12-08T15:00 | OBV trend · 1h | buy | XRP-USD | 3.10 | — | rebalance up |
| 2026-12-08T15:00 | OBV trend · 1h | buy | SQQQ | 5.03 | — | rebalance up |
| 2026-12-08T15:00 | OBV trend · 1h | buy | META | 4.94 | — | rebalance up |
| 2026-12-08T15:00 | OBV trend · 1h | sell | DOGE-USD | 10.04 | -0.28 | exit signal |
| 2026-12-08T15:00 | OBV trend · 1h | sell | BTC-USD | 12.16 | -0.25 | exit signal |
| 2026-12-08T15:00 | RSI momentum · 1h | sell | BTC-USD | 15.56 | -0.17 | exit signal |
| 2026-12-08T15:00 | Heikin-Ashi · 1h | sell | XRP-USD | 15.03 | -0.34 | exit signal |
| 2026-12-08T15:00 | Ichimoku · 1h | sell | XRP-USD | 17.64 | -0.38 | exit signal |
| 2026-12-08T15:00 | Ichimoku · 1h | sell | BTC-USD | 17.51 | -0.53 | stop-loss |
| 2026-12-08T15:00 | Parabolic SAR · 1h | sell | ETH-USD | 12.02 | -0.33 | stop-loss |
| 2026-12-08T15:00 | MACD zero-line · 1h | sell | DOGE-USD | 15.54 | -0.41 | exit signal |
| 2026-12-08T15:00 | MACD cross · 1h | buy | SOL-USD | 2.95 | — | rebalance up |
| 2026-12-08T15:00 | MACD cross · 1h | sell | XRP-USD | 4.78 | -0.05 | exit signal |
| 2026-12-08T15:00 | MACD cross · 1h | sell | DOGE-USD | 4.83 | -0.12 | exit signal |
| 2026-12-08T15:00 | Triple EMA stack · 1h | buy | XRP-USD | 3.00 | — | rebalance up |
| 2026-12-08T15:00 | Triple EMA stack · 1h | buy | BTC-USD | 3.13 | — | rebalance up |
| 2026-12-08T15:00 | Triple EMA stack · 1h | sell | DOGE-USD | 8.86 | -0.22 | exit signal |
| 2026-12-08T15:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 2.93 | — | rebalance up |
| 2026-12-08T15:00 | EMA 9/21 cross · 1h | buy | SQQQ | 4.87 | — | rebalance up |
| 2026-12-08T15:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 3.04 | — | rebalance up |
| 2026-12-08T15:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 11.46 | -0.30 | exit signal |
| 2026-12-08T15:00 | Opening range 15m | buy | TECL | 9.95 | — | rebalance up |
| 2026-12-08T15:00 | Opening range 15m | buy | PLTR | 9.87 | — | rebalance up |
| 2026-12-08T15:00 | Opening range 15m | buy | MSFT | 9.85 | — | rebalance up |
| 2026-12-08T15:00 | Opening range 15m | sell | UPRO | 9.89 | -0.10 | stop-loss |
| 2026-12-08T15:00 | Opening range 15m | sell | TQQQ | 9.82 | -0.17 | stop-loss |
| 2026-12-08T15:00 | Opening range 15m | sell | SPY | 9.95 | -0.04 | stop-loss |
| 2026-12-08T15:00 | Opening range 15m | sell | QQQ | 9.93 | -0.06 | stop-loss |
| 2026-12-08T15:00 | Opening range 15m | sell | AMZN | 9.85 | -0.14 | stop-loss |
| 2026-12-08T15:00 | Gap and go | sell | TQQQ | 24.76 | -0.24 | stop-loss |
| 2026-12-08T15:00 | Gap and go | sell | TECL | 24.62 | -0.36 | exit signal |
| 2026-12-08T15:00 | Gap and go | sell | META | 24.77 | -0.23 | stop-loss |
| 2026-12-08T14:56 | MFI reversion · 1h | buy | PLTR | 13.19 | — | entry |
| 2026-12-08T14:56 | Stochastic reversion · 1h | buy | TSLA | 1.36 | — | entry |
| 2026-12-08T14:56 | Stochastic reversion · 1h | buy | TQQQ | 3.76 | — | entry |
| 2026-12-08T14:56 | Stochastic reversion · 1h | sell | LABU | 5.12 | -0.32 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 15:00:05.000134+00:00 -> 2026-12-08 15:10:05.000134+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
