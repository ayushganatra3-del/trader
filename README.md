# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-29T01:15:05.000144+00:00 · 117985 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.08 (-23.92%)

Closed trades 379, win rate 40.4%, fees £9.26, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-28 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, PRLD 12%, DMRA 12%, TEAM 12%, CMCT 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-28)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.02 · VIX 15.43 · last follow-through day 2026-11-11

Best bullish scores: META 6.6, AMZN 6.1, PLTR 6.0, SPY 5.8, TSLA 5.4, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 1140 decisions in 228 calls, $0.0160 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-29T01:15 | 1 / 4 / 0 | ETH-USD 15% |  |
| Breezy | 2026-12-29T01:15 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-29T01:15 | 1 / 4 / 0 | ETH-USD 72% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | AMZN | 2.46 | +0.84% | 6 |
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| CCI reversion | PLTR | 2.03 | +0.68% | 7 |
| Stochastic reversion | PLTR | 2.00 | +1.46% | 7 |
| Williams %R | PLTR | 1.97 | +0.77% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.10 | 21.10 | 0 | — | 8.30 | 2.74 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.57 | 2.49 | -4.61 | 18 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.74 | -0.29 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 11.34 | 3.22 | -3.77 | 197 |
| 6 | Copy: Insider buying | copy | 102.76 | 2.76 | 95 | 46.3 | 18.72 | 2.79 | -12.34 | 72 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.87 | 1.87 | 0 | — | 2.98 | 0.72 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.07 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.57 | -0.43 | 0 | — | -4.16 | -0.85 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 97.01 | -2.99 | 256 | 35.2 | -5.58 | -5.14 | -6.81 | 37 |
| 13 | Agent (rotation) | meta | 95.74 | -4.26 | 410 | 36.6 | 1.23 | 0.44 | -8.90 | 232 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.37 | -4.63 | 0 | — | -6.80 | -1.22 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 64 | 26.6 | -10.44 | -1.29 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -4.98 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.06 | -14.94 | 117 | 26.5 | -5.23 | -1.34 | -11.85 | 61 |
| 20 | Opening range 30m | breakout | 83.40 | -16.60 | 714 | 36.0 | -8.91 | -2.53 | -11.06 | 484 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.60 | -19.40 | 180 | 42.2 | -2.04 | -0.57 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.01 | -19.99 | 28 | 21.4 | -12.15 | -3.12 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.79 | -20.21 | 160 | 21.9 | -13.82 | -4.89 | -15.01 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.68 | -21.32 | 3 | 0.0 | -10.89 | -1.05 | -27.46 | 1 |
| 26 | Agent | meta | 76.08 | -23.92 | 379 | 40.4 | -16.85 | -3.50 | -19.74 | 197 |
| 27 | Parabolic SAR · 1h | trend | 74.94 | -25.06 | 332 | 29.2 | -19.09 | -3.11 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.80 | -27.20 | 253 | 40.7 | -21.75 | -3.82 | -22.63 | 128 |
| 29 | Opening range 15m | breakout | 71.96 | -28.04 | 919 | 33.9 | -18.69 | -5.05 | -19.65 | 631 |
| 30 | ADX DI cross · 1h | trend | 70.07 | -29.93 | 377 | 22.3 | -26.39 | -4.14 | -33.10 | 284 |
| 31 | Keltner breakout · 1h | breakout | 69.98 | -30.02 | 230 | 28.3 | -25.54 | -5.54 | -27.71 | 159 |
| 32 | Ichimoku · 1h | trend | 68.90 | -31.10 | 163 | 16.6 | -14.96 | -3.68 | -19.26 | 92 |
| 33 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.92 | -6.58 | -21.20 | 65 |
| 34 | Daily: Momentum burst | daily | 68.22 | -31.78 | 52 | 30.8 | -31.17 | -3.84 | -37.58 | 34 |
| 35 | Bollinger breakout · 1h | breakout | 68.18 | -31.82 | 319 | 28.5 | -22.73 | -4.28 | -29.73 | 201 |
| 36 | Donchian 55/20 · 1h | breakout | 66.85 | -33.15 | 141 | 12.8 | -24.25 | -5.73 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.67 | -34.33 | 310 | 24.8 | -30.24 | -4.73 | -34.32 | 203 |
| 38 | RSI momentum · 1h | momentum | 65.37 | -34.63 | 275 | 19.6 | -24.65 | -4.46 | -30.26 | 168 |
| 39 | Connors RSI(2) · 1h | reversion | 65.22 | -34.78 | 367 | 39.0 | -18.40 | -8.95 | -19.18 | 120 |
| 40 | MACD zero-line · 1h | trend | 64.04 | -35.96 | 281 | 26.7 | -26.31 | -5.30 | -29.27 | 170 |
| 41 | Donchian 20/10 · 1h | breakout | 63.77 | -36.23 | 274 | 23.0 | -24.80 | -4.57 | -29.39 | 184 |
| 42 | Max aggression: 1-day momentum | meta | 63.12 | -36.88 | 50 | 30.0 | -29.38 | -0.88 | -55.29 | 35 |
| 43 | Hold BTC | benchmark | 63.10 | -36.90 | 7 | 14.3 | -39.55 | -3.92 | -49.74 | 1 |
| 44 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 38 | 34.2 | -40.34 | -1.16 | -60.88 | 22 |
| 45 | Stochastic reversion · 1h | reversion | 61.28 | -38.72 | 651 | 39.6 | -34.22 | -3.28 | -40.12 | 435 |
| 46 | EMA 20/50 cross · 1h | trend | 61.22 | -38.78 | 189 | 11.1 | -21.68 | -4.77 | -24.43 | 107 |
| 47 | ROC + volume · 1h | momentum | 60.05 | -39.95 | 677 | 29.7 | -30.81 | -4.69 | -38.23 | 325 |
| 48 | Heikin-Ashi · 1h | trend | 59.83 | -40.17 | 822 | 26.8 | -36.39 | -5.43 | -38.37 | 613 |
| 49 | Triple EMA stack · 1h | trend | 57.85 | -42.15 | 263 | 15.6 | -28.30 | -6.30 | -31.31 | 154 |
| 50 | EMA 9/21 cross · 1h | trend | 56.92 | -43.08 | 417 | 15.8 | -24.79 | -3.87 | -30.86 | 260 |
| 51 | OBV trend · 1h | momentum | 55.31 | -44.69 | 509 | 21.4 | -33.52 | -7.36 | -35.42 | 222 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.48 | -8.26 | -59.98 | 620 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.93 | -7.98 | -56.26 | 588 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.55 | -30.82 | -98.55 | 5308 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.53 | -25.32 | -83.72 | 1351 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.17 | -36.54 | -92.21 | 2233 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.06 | -22.42 | -88.17 | 1750 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.84 | -25.79 | -87.93 | 2124 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.12 | -21.50 | -81.17 | 1725 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.14 | -35.34 | -97.16 | 3200 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.38 | -36.94 | -95.38 | 3212 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.22 | -30.24 | -91.22 | 2267 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.39 | -27.03 | -78.44 | 1466 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -43.98 | -99.66 | 5989 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -40.89 | -5.49 | -48.14 | 469 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.90 | -25.78 | -89.90 | 2337 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.06 | -33.79 | -93.06 | 2938 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -48.04 | -99.68 | 5640 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.08 | -31.36 | -91.11 | 2079 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.07 | -23.20 | -54.07 | 647 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.80 | -23.84 | -83.80 | 1903 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.80 | -9.29 | -56.91 | 1131 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.49 | -40.98 | -95.50 | 3002 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -27.21 | -2.69 | -35.37 | 202 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.03 | -5.59 | -49.37 | 472 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -44.78 | -99.01 | 4807 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -66.73 | -18.41 | -66.73 | 1230 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.66 | -32.74 | -92.66 | 2609 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.40 | -3.90 | -40.44 | 399 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.14 | -4.71 | -46.35 | 238 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.36 | -26.07 | -80.36 | 1549 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -45.15 | -99.64 | 6056 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.34 | -27.21 | -92.35 | 2362 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.69 | -22.85 | -86.79 | 1914 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.52 | -27.30 | -91.58 | 2065 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -39.68 | -98.09 | 3837 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.10 | -37.54 | -90.16 | 2210 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.95 | -21.87 | -63.95 | 820 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.82 | -15.08 | -60.97 | 1073 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.63 | -15.81 | -85.71 | 1741 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.08 | -40.48 | -98.09 | 4194 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -83.34 | -99.89 | 7718 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.03 | -4.48 | -42.24 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.23 | -5.02 | -44.46 | 260 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-29T01:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 2.99 | — | entry signal |
| 2026-12-29T00:00 | Agent (rotation) | buy | SOL-USD | 7.98 | — | entry |
| 2026-12-29T00:00 | Stochastic reversion · 1h | sell | DOGE-USD | 15.36 | 0.03 | exit signal |
| 2026-12-29T00:00 | VWAP reversion · 1h | sell | XRP-USD | 18.17 | -0.02 | exit signal |
| 2026-12-29T00:00 | Squeeze breakout · 1h | buy | SOL-USD | 21.29 | — | entry signal |
| 2026-12-29T00:00 | Bollinger breakout · 1h | buy | ETH-USD | 11.37 | — | entry signal |
| 2026-12-29T00:00 | Bollinger breakout · 1h | buy | BTC-USD | 11.37 | — | entry signal |
| 2026-12-29T00:00 | Donchian 20/10 · 1h | buy | SOL-USD | 4.26 | — | entry signal |
| 2026-12-29T00:00 | Donchian 20/10 · 1h | buy | ETH-USD | 4.26 | — | entry signal |
| 2026-12-29T00:00 | Donchian 20/10 · 1h | buy | BTC-USD | 4.26 | — | entry signal |
| 2026-12-29T00:00 | RSI momentum · 1h | buy | SOL-USD | 3.63 | — | entry signal |
| 2026-12-29T00:00 | RSI momentum · 1h | buy | ETH-USD | 3.63 | — | entry signal |
| 2026-12-29T00:00 | Supertrend · 1h | buy | ETH-USD | 3.86 | — | entry signal |
| 2026-12-29T00:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 3.16 | — | entry signal |
| 2026-12-29T00:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 3.16 | — | entry signal |
| 2026-12-28T23:00 | Stochastic reversion · 1h | buy | DOGE-USD | 5.38 | — | rebalance up |
| 2026-12-28T23:00 | Stochastic reversion · 1h | sell | XRP-USD | 10.27 | -0.05 | exit signal |
| 2026-12-28T21:01 | Stochastic reversion · 1h | sell | ETH-USD | 12.28 | 0.12 | exit signal |
| 2026-12-28T21:01 | ROC + volume · 1h | buy | SOL-USD | 4.00 | — | entry signal |
| 2026-12-28T20:55 | Day trade: Stocks in Play ORB | sell | SOXL | 24.94 | 0.83 | target is flat |
| 2026-12-28T20:55 | Agent (aggressive) | sell | AMZN | 40.27 | -0.07 | selected signal exited |
| 2026-12-28T20:55 | Agent | sell | MSTR | 15.12 | -0.12 | selected signal exited |
| 2026-12-28T20:55 | Agent | sell | AMZN | 15.21 | -0.03 | selected signal exited |
| 2026-12-28T20:55 | Opening range 30m | sell | UPRO | 7.54 | 0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | TQQQ | 7.59 | 0.03 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | TECL | 7.62 | 0.09 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | SPY | 7.55 | -0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | SOXL | 7.76 | 0.30 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | QQQ | 7.56 | 0.01 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | PLTR | 7.56 | -0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | NVDA | 7.60 | 0.09 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | GOOGL | 6.91 | -0.03 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | ETHU | 7.59 | 0.07 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | AMZN | 7.56 | 0.01 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | UPRO | 6.50 | 0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | TQQQ | 6.55 | 0.03 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | TECL | 6.58 | 0.08 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | SPY | 6.52 | -0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | SOXL | 6.70 | 0.28 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | QQQ | 6.53 | 0.01 | end-of-day flatten |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
