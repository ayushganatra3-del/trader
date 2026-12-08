# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T20:30:05.000143+00:00 · 89353 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.10 (-24.90%)

Closed trades 306, win rate 37.6%, fees £7.92, max drawdown -26.28%.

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

Today: 25503 decisions in 852 calls, $0.2977 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-08T20:30 | 5 / 14 / 11 | cash |  |
| Breezy | 2026-12-08T20:30 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-08T20:30 | 5 / 21 / 4 | BITX 61% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 19.45 | 2.95 | -8.32 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.39 | 16.39 | 0 | — | 14.01 | 4.61 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.05 | 0.52 | -9.11 | 24 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.20 | 5.21 | 0 | — | 4.87 | 1.37 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.62 | 2.51 | -4.07 | 202 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.20 | -2.81 | 0 | — | -1.26 | -0.13 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.73 | -3.27 | 75 | 49.3 | 4.40 | 0.88 | -13.09 | 69 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.60 | -1.13 | -5.48 | 23 |
| 11 | Hold SPY | benchmark | 95.93 | -4.07 | 0 | — | -6.66 | -1.65 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.45 | -4.84 | -6.66 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.82 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -4.74 | -5.13 | -5.09 | 44 |
| 15 | Agent (rotation) | meta | 92.23 | -7.77 | 309 | 34.6 | -1.64 | -0.36 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.87 | -8.13 | 0 | — | -10.88 | -2.25 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.56 | -11.44 | 561 | 36.0 | -0.61 | -0.10 | -10.11 | 499 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 19 | Trend pullback · 1h | trend | 87.40 | -12.60 | 128 | 22.7 | -3.95 | -3.11 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.41 | -4.84 | -19.05 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.44 | -17.56 | 92 | 21.7 | -13.98 | -4.99 | -15.85 | 57 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.83 | -4.34 | -17.79 | 17 |
| 24 | Agent (aggressive) | meta | 78.65 | -21.35 | 142 | 38.0 | -9.01 | -2.33 | -12.95 | 92 |
| 25 | Opening range 15m | breakout | 78.14 | -21.86 | 737 | 33.4 | -13.41 | -3.54 | -17.29 | 667 |
| 26 | Max aggression: 5-day momentum | meta | 76.03 | -23.97 | 30 | 40.0 | -52.33 | -2.16 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.50 | -24.50 | 209 | 39.7 | -24.25 | -4.42 | -25.44 | 150 |
| 28 | Agent | meta | 75.10 | -24.90 | 306 | 37.6 | -22.01 | -4.70 | -23.50 | 214 |
| 29 | Volume breakout · 1h | breakout | 74.36 | -25.64 | 229 | 34.5 | -18.18 | -7.99 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 73.11 | -26.89 | 261 | 29.9 | -26.74 | -5.56 | -27.59 | 196 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 72.12 | -27.88 | 3 | 0.0 | -19.63 | -2.21 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.06 | -27.94 | 274 | 39.4 | -17.69 | -7.40 | -17.95 | 71 |
| 33 | ADX DI cross · 1h | trend | 71.45 | -28.55 | 312 | 21.8 | -36.95 | -6.32 | -38.16 | 290 |
| 34 | Ichimoku · 1h | trend | 71.42 | -28.58 | 133 | 15.8 | -26.33 | -6.52 | -26.96 | 104 |
| 35 | Keltner breakout · 1h | breakout | 71.28 | -28.72 | 170 | 25.3 | -27.94 | -6.30 | -28.30 | 139 |
| 36 | Donchian 55/20 · 1h | breakout | 70.03 | -29.97 | 112 | 13.4 | -32.48 | -7.91 | -32.80 | 81 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 69.78 | -30.22 | 40 | 27.5 | -55.82 | -3.36 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.13 | -32.87 | 35 | 17.1 | -34.13 | -4.57 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.01 | -33.99 | 254 | 21.7 | -37.79 | -6.48 | -38.81 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 65.48 | -34.52 | 245 | 25.7 | -32.46 | -8.00 | -33.58 | 190 |
| 41 | MACD zero-line · 1h | trend | 63.15 | -36.85 | 230 | 22.2 | -32.55 | -7.68 | -33.77 | 190 |
| 42 | RSI momentum · 1h | momentum | 63.04 | -36.96 | 232 | 17.7 | -39.34 | -7.88 | -39.53 | 186 |
| 43 | Donchian 20/10 · 1h | breakout | 62.40 | -37.60 | 216 | 19.9 | -36.09 | -7.04 | -37.12 | 181 |
| 44 | EMA 20/50 cross · 1h | trend | 61.24 | -38.76 | 159 | 8.8 | -36.48 | -10.25 | -36.89 | 122 |
| 45 | OBV trend · 1h | momentum | 60.54 | -39.46 | 392 | 19.6 | -40.49 | -9.34 | -40.51 | 200 |
| 46 | Hold BTC | benchmark | 60.53 | -39.47 | 6 | 0.0 | -42.88 | -5.19 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 60.49 | -39.51 | 659 | 24.6 | -43.23 | -7.47 | -45.40 | 607 |
| 48 | Stochastic reversion · 1h | reversion | 60.23 | -39.77 | 499 | 36.7 | -40.33 | -4.30 | -42.98 | 439 |
| 49 | ROC + volume · 1h | momentum | 59.84 | -40.16 | 529 | 27.8 | -36.42 | -6.50 | -36.78 | 305 |
| 50 | Triple EMA stack · 1h | trend | 59.24 | -40.76 | 206 | 14.6 | -39.39 | -9.40 | -39.57 | 145 |
| 51 | EMA 9/21 cross · 1h | trend | 57.79 | -42.21 | 356 | 14.0 | -40.31 | -8.17 | -41.07 | 290 |
| 52 | MACD cross · 1h | trend | 54.09 | -45.91 | 569 | 22.3 | -52.09 | -8.41 | -56.11 | 494 |
| 53 | MFI reversion · 1h | reversion | 53.31 | -46.69 | 639 | 31.9 | -40.16 | -5.56 | -45.33 | 190 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.48 | -9.11 | -58.97 | 690 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.27 | -9.59 | -59.35 | 592 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -37.40 | -98.96 | 5323 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.76 | -29.25 | -82.85 | 1372 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.10 | -41.05 | -93.15 | 2323 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.91 | -26.87 | -91.02 | 1858 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.25 | -29.53 | -89.33 | 2178 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.70 | -24.85 | -85.72 | 1802 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -42.00 | -97.83 | 3323 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.80 | -42.08 | -95.83 | 3209 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.83 | -34.68 | -92.83 | 2189 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.05 | -28.70 | -79.13 | 1496 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.73 | -99.74 | 6235 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.33 | -31.65 | -92.39 | 2440 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.62 | -33.86 | -93.64 | 2978 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.32 | -99.78 | 5904 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.28 | -37.03 | -92.34 | 2147 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.22 | -18.69 | -50.67 | 657 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.91 | -21.63 | -80.32 | 1713 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.27 | -11.74 | -60.88 | 1143 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.71 | -47.86 | -96.71 | 3079 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.73 | -4.17 | -42.61 | 228 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.54 | -7.68 | -51.60 | 499 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.21 | -55.11 | -99.22 | 5072 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.56 | -21.05 | -69.65 | 1197 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.74 | -37.86 | -93.79 | 2622 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.91 | -4.79 | -47.73 | 262 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.91 | -4.95 | -44.72 | 449 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.92 | -27.85 | -82.07 | 1585 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -61.66 | -99.76 | 6402 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.90 | -29.15 | -93.03 | 2482 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.13 | -21.05 | -86.30 | 2049 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.95 | -27.80 | -92.16 | 2120 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -48.18 | -98.37 | 3991 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.15 | -41.18 | -90.27 | 2197 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.21 | -27.06 | -66.23 | 760 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.97 | -19.57 | -68.16 | 1094 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.10 | -16.99 | -86.90 | 1833 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -47.97 | -98.25 | 4381 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.63 | -99.92 | 8037 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.16 | -5.55 | -48.18 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T20:30 | OBV trend · 1h | buy | XRP-USD | 5.13 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | buy | PLTR | 4.95 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | buy | BTC-USD | 5.04 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | buy | AMZN | 5.02 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | sell | SQQQ | 10.04 | -0.30 | exit signal |
| 2026-12-08T20:30 | ROC + volume · 1h | sell | SQQQ | 8.50 | -0.23 | exit signal |
| 2026-12-08T20:30 | Heikin-Ashi · 1h | buy | BTC-USD | 2.31 | — | entry |
| 2026-12-08T20:30 | Heikin-Ashi · 1h | buy | BITX | 3.18 | — | entry signal |
| 2026-12-08T20:30 | Heikin-Ashi · 1h | sell | META | 5.50 | 0.02 | exit signal |
| 2026-12-08T20:30 | ADX DI cross · 1h | buy | COIN | 11.88 | — | entry signal |
| 2026-12-08T20:05 | MFI reversion · 1h | buy | TSLA | 8.82 | — | entry |
| 2026-12-08T20:05 | MFI reversion · 1h | sell | AMD | 8.82 | -0.07 | target is flat |
| 2026-12-08T20:00 | MACD cross · 1h | buy | SPY | 3.18 | — | entry |
| 2026-12-08T20:00 | MACD cross · 1h | buy | DOGE-USD | 3.18 | — | entry signal |
| 2026-12-08T20:00 | MACD cross · 1h | sell | PLTR | 2.76 | 0.02 | rebalance down |
| 2026-12-08T20:00 | MACD cross · 1h | sell | AMZN | 2.81 | 0.02 | rebalance down |
| 2026-12-08T19:35 | Agent (aggressive) | sell | SQQQ | 39.50 | 0.20 | selected signal exited |
| 2026-12-08T19:35 | Agent (aggressive) | sell | QQQ | 39.10 | -0.15 | selected signal exited |
| 2026-12-08T19:35 | Agent | sell | SQQQ | 15.09 | 0.08 | selected signal exited |
| 2026-12-08T19:35 | Agent | sell | QQQ | 14.95 | -0.06 | selected signal exited |
| 2026-12-08T19:35 | MFI reversion · 1h | buy | LABU | 8.84 | — | entry |
| 2026-12-08T19:35 | MFI reversion · 1h | sell | TSLA | 8.85 | -0.02 | target is flat |
| 2026-12-08T19:35 | Opening range 15m | sell | AMZN | 19.46 | -0.11 | stop-loss |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 20:30:05.000143+00:00 -> 2026-12-08 20:40:05.000143+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
