# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T19:30:05.000180+00:00 · 89296 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.06 (-24.94%)

Closed trades 304, win rate 37.5%, fees £7.91, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| QQQ | 14.99 | -0.02 |
| SQQQ | 15.02 | +0.00 |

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

Today: 20397 decisions in 681 calls, $0.2382 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-08T19:30 | 3 / 7 / 20 | cash |  |
| Breezy | 2026-12-08T19:30 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-08T19:30 | 4 / 21 / 5 | MSTR 57% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | QQQ | 2.54 | +0.94% | 5 |
| Bollinger reversion | SQQQ | 2.37 | +1.83% | 10 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Z-score reversion | TSLA | 2.32 | +2.38% | 6 |
| Bollinger reversion | TSLA | 2.22 | +2.46% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 18.37 | 2.80 | -8.32 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.32 | 16.32 | 0 | — | 13.06 | 4.34 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 1.80 | 0.48 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.01 | 5.01 | 0 | — | 4.60 | 1.31 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.62 | 2.51 | -4.07 | 202 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.19 | -2.81 | 0 | — | -1.26 | -0.13 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.81 | -3.19 | 75 | 49.3 | 4.52 | 0.90 | -13.09 | 69 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.60 | -1.13 | -5.48 | 23 |
| 11 | Hold SPY | benchmark | 95.86 | -4.14 | 0 | — | -6.65 | -1.65 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.70 | -4.94 | -6.77 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.82 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -6.17 | -7.54 | -6.19 | 44 |
| 15 | Agent (rotation) | meta | 92.26 | -7.75 | 309 | 34.6 | -1.61 | -0.35 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.10 | -7.90 | 0 | — | -10.04 | -2.04 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.41 | -11.59 | 561 | 36.0 | -1.54 | -0.38 | -10.11 | 508 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.14 | -8.01 | -11.96 | 21 |
| 19 | Trend pullback · 1h | trend | 87.34 | -12.65 | 128 | 22.7 | -4.01 | -3.16 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -19.09 | -4.94 | -19.35 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.47 | -17.53 | 92 | 21.7 | -12.94 | -4.70 | -14.86 | 56 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.84 | -4.37 | -17.96 | 17 |
| 24 | Agent (aggressive) | meta | 78.56 | -21.44 | 140 | 37.9 | -9.16 | -2.37 | -12.95 | 94 |
| 25 | Opening range 15m | breakout | 77.98 | -22.02 | 736 | 33.4 | -14.13 | -3.71 | -18.21 | 674 |
| 26 | Max aggression: 5-day momentum | meta | 76.29 | -23.71 | 30 | 40.0 | -52.17 | -2.15 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.50 | -24.50 | 209 | 39.7 | -23.86 | -4.34 | -25.95 | 149 |
| 28 | Agent | meta | 75.06 | -24.94 | 304 | 37.5 | -22.04 | -4.71 | -23.50 | 214 |
| 29 | Volume breakout · 1h | breakout | 74.32 | -25.68 | 229 | 34.5 | -18.22 | -8.01 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 73.08 | -26.92 | 261 | 29.9 | -27.83 | -5.95 | -28.34 | 195 |
| 31 | Connors RSI(2) · 1h | reversion | 72.11 | -27.89 | 274 | 39.4 | -17.64 | -7.38 | -17.86 | 71 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 72.00 | -28.00 | 3 | 0.0 | -19.44 | -2.19 | -30.17 | 1 |
| 33 | ADX DI cross · 1h | trend | 71.39 | -28.61 | 312 | 21.8 | -36.57 | -6.29 | -37.73 | 288 |
| 34 | Ichimoku · 1h | trend | 71.31 | -28.69 | 133 | 15.8 | -26.47 | -6.55 | -26.99 | 104 |
| 35 | Keltner breakout · 1h | breakout | 71.19 | -28.80 | 170 | 25.3 | -28.68 | -6.58 | -28.95 | 143 |
| 36 | Donchian 55/20 · 1h | breakout | 70.04 | -29.96 | 112 | 13.4 | -32.48 | -7.90 | -32.80 | 81 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 69.78 | -30.22 | 40 | 27.5 | -55.67 | -3.34 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.18 | -32.82 | 35 | 17.1 | -34.73 | -4.67 | -34.88 | 28 |
| 39 | Supertrend · 1h | trend | 65.93 | -34.07 | 254 | 21.7 | -37.98 | -6.51 | -38.93 | 213 |
| 40 | Bollinger breakout · 1h | breakout | 65.43 | -34.57 | 245 | 25.7 | -32.42 | -7.97 | -33.48 | 190 |
| 41 | MACD zero-line · 1h | trend | 63.06 | -36.94 | 230 | 22.2 | -33.21 | -7.91 | -34.33 | 190 |
| 42 | RSI momentum · 1h | momentum | 62.97 | -37.03 | 232 | 17.7 | -39.96 | -8.08 | -40.02 | 187 |
| 43 | Donchian 20/10 · 1h | breakout | 62.41 | -37.59 | 216 | 19.9 | -36.21 | -7.06 | -37.25 | 181 |
| 44 | EMA 20/50 cross · 1h | trend | 61.17 | -38.83 | 159 | 8.8 | -37.73 | -9.86 | -38.09 | 122 |
| 45 | OBV trend · 1h | momentum | 60.55 | -39.45 | 391 | 19.7 | -41.99 | -9.83 | -41.99 | 202 |
| 46 | Heikin-Ashi · 1h | trend | 60.36 | -39.64 | 658 | 24.5 | -43.51 | -7.53 | -45.61 | 602 |
| 47 | Hold BTC | benchmark | 60.22 | -39.78 | 6 | 0.0 | -43.24 | -5.24 | -51.56 | 1 |
| 48 | Stochastic reversion · 1h | reversion | 60.15 | -39.85 | 499 | 36.7 | -42.77 | -4.68 | -45.03 | 440 |
| 49 | ROC + volume · 1h | momentum | 59.81 | -40.19 | 528 | 27.8 | -36.28 | -6.45 | -36.62 | 305 |
| 50 | Triple EMA stack · 1h | trend | 59.25 | -40.75 | 206 | 14.6 | -40.15 | -9.59 | -40.15 | 149 |
| 51 | EMA 9/21 cross · 1h | trend | 57.74 | -42.26 | 356 | 14.0 | -40.76 | -8.30 | -41.47 | 292 |
| 52 | MACD cross · 1h | trend | 54.02 | -45.98 | 569 | 22.3 | -52.37 | -8.45 | -56.30 | 494 |
| 53 | MFI reversion · 1h | reversion | 53.19 | -46.81 | 637 | 32.0 | -40.65 | -5.84 | -44.67 | 190 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.78 | -9.29 | -59.23 | 689 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.62 | -9.74 | -59.61 | 592 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -37.38 | -98.96 | 5334 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.77 | -29.29 | -82.80 | 1374 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.15 | -41.23 | -93.19 | 2320 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.83 | -26.72 | -90.91 | 1862 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.35 | -29.64 | -89.42 | 2181 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.69 | -24.78 | -85.76 | 1802 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.83 | -42.16 | -97.85 | 3327 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.82 | -42.04 | -95.85 | 3200 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.90 | -34.83 | -92.90 | 2183 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.04 | -28.69 | -79.13 | 1490 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.55 | -99.74 | 6231 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.34 | -31.67 | -92.40 | 2438 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.62 | -33.86 | -93.62 | 2988 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.17 | -99.78 | 5903 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.27 | -37.08 | -92.30 | 2144 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.24 | -18.64 | -50.80 | 660 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.09 | -21.67 | -80.42 | 1717 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.00 | -11.67 | -60.68 | 1145 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.71 | -47.76 | -96.72 | 3066 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -25.23 | -2.90 | -34.86 | 225 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.16 | -7.68 | -51.15 | 500 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.21 | -54.92 | -99.22 | 5065 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.99 | -21.40 | -70.11 | 1190 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.74 | -37.86 | -93.79 | 2619 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.14 | -4.63 | -46.77 | 269 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.71 | -4.97 | -44.52 | 449 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.93 | -27.86 | -82.02 | 1586 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -61.66 | -99.76 | 6394 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.93 | -29.16 | -93.05 | 2488 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.12 | -21.04 | -86.30 | 2036 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.97 | -27.85 | -92.15 | 2130 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -48.10 | -98.38 | 3990 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.12 | -40.89 | -90.26 | 2186 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.07 | -27.02 | -66.07 | 761 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.10 | -19.57 | -68.20 | 1091 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.11 | -17.00 | -86.91 | 1834 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -47.96 | -98.26 | 4386 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -93.53 | -99.91 | 8033 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.39 | -5.44 | -47.58 | 290 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T19:30 | Connors RSI(2) · 1h | buy | LABU | 18.03 | — | entry signal |
| 2026-12-08T19:30 | Bollinger breakout · 1h | buy | MSFT | 10.34 | — | entry signal |
| 2026-12-08T19:30 | Bollinger breakout · 1h | sell | META | 3.68 | 0.03 | rebalance down |
| 2026-12-08T19:30 | Bollinger breakout · 1h | sell | AMZN | 3.31 | -0.01 | rebalance down |
| 2026-12-08T19:30 | Bollinger breakout · 1h | sell | AAPL | 3.34 | 0.00 | rebalance down |
| 2026-12-08T19:30 | Donchian 20/10 · 1h | buy | MSFT | 6.71 | — | entry signal |
| 2026-12-08T19:30 | Donchian 20/10 · 1h | sell | SQQQ | 3.41 | 0.08 | rebalance down |
| 2026-12-08T19:30 | Donchian 20/10 · 1h | sell | AAPL | 3.23 | -0.01 | rebalance down |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | buy | UPRO | 5.47 | — | entry signal |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | buy | TQQQ | 5.49 | — | entry signal |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | buy | TECL | 5.49 | — | entry signal |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | buy | SPY | 5.49 | — | entry signal |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | buy | QQQ | 5.49 | — | entry signal |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | buy | COIN | 5.49 | — | entry signal |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | sell | PLTR | 6.57 | 0.03 | rebalance down |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | sell | MSFT | 6.69 | 0.08 | rebalance down |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | sell | META | 6.52 | 0.01 | rebalance down |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | sell | AMZN | 6.56 | 0.02 | rebalance down |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | sell | AAPL | 6.58 | 0.06 | rebalance down |
| 2026-12-08T19:30 | Parabolic SAR · 1h | sell | SQQQ | 10.45 | 0.11 | exit signal |
| 2026-12-08T19:30 | MACD zero-line · 1h | buy | MSFT | 15.77 | — | entry signal |
| 2026-12-08T19:30 | MACD zero-line · 1h | sell | SQQQ | 15.82 | 0.22 | exit signal |
| 2026-12-08T19:30 | MACD cross · 1h | buy | QQQ | 3.38 | — | entry signal |
| 2026-12-08T19:30 | MACD cross · 1h | buy | ETHU | 3.38 | — | entry signal |
| 2026-12-08T19:30 | MACD cross · 1h | sell | SQQQ | 4.89 | 0.28 | exit signal |
| 2026-12-08T19:30 | MACD cross · 1h | sell | BITX | 2.72 | -0.03 | rebalance down |
| 2026-12-08T19:20 | Agent (aggressive) | buy | QQQ | 39.25 | — | following MFI reversion |
| 2026-12-08T19:20 | Agent | buy | QQQ | 15.01 | — | following MFI reversion |
| 2026-12-08T19:20 | OBV trend · 1h | sell | META | 10.10 | 0.00 | target is flat |
| 2026-12-08T19:15 | MFI reversion · 1h | buy | TSLA | 8.87 | — | entry |
| 2026-12-08T19:15 | MFI reversion · 1h | buy | AMD | 8.89 | — | entry |
| 2026-12-08T19:15 | MFI reversion · 1h | sell | TQQQ | 4.41 | 0.06 | rebalance down |
| 2026-12-08T19:15 | MFI reversion · 1h | sell | SOL-USD | 4.39 | 0.00 | rebalance down |
| 2026-12-08T19:15 | MFI reversion · 1h | sell | MSTR | 4.21 | -0.03 | rebalance down |
| 2026-12-08T19:15 | MFI reversion · 1h | sell | BITX | 4.75 | 0.19 | rebalance down |
| 2026-12-08T19:11 | MFI reversion · 1h | buy | MSTR | 13.18 | — | entry |
| 2026-12-08T19:00 | Stochastic reversion · 1h | buy | TNA | 2.00 | — | entry |
| 2026-12-08T19:00 | Stochastic reversion · 1h | sell | SOL-USD | 2.00 | -0.02 | exit signal |
| 2026-12-08T19:00 | Squeeze breakout · 1h | buy | SOL-USD | 20.68 | — | entry signal |
| 2026-12-08T19:00 | Bollinger breakout · 1h | buy | SOL-USD | 16.01 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 19:30:05.000180+00:00 -> 2026-12-08 19:40:05.000180+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
