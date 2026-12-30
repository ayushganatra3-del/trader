# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T18:00:05.000120+00:00 · 120403 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.86 (-24.14%)

Closed trades 389, win rate 40.4%, fees £9.44, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, PRLD 12%, TEAM 12%, DMRA 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-29)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.71 · VIX 15.55 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, PLTR 6.1, AMZN 6.0, TSLA 5.4, SPY 5.3, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 31716 decisions in 3216 calls, $0.4001 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T18:00 | 2 / 8 / 20 | cash |  |
| Breezy | 2026-12-30T18:00 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-30T18:00 | 4 / 23 / 3 | COIN 55% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| CCI reversion | AMZN | 2.12 | +0.77% | 9 |
| Connors RSI(2) · 1h | AMD | 1.93 | +1.23% | 4 |
| Bollinger reversion | PLTR | 1.83 | +1.58% | 7 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.16 | 22.16 | 0 | — | 8.70 | 3.02 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.84 | 5.84 | 41 | 53.7 | 0.76 | 0.31 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.74 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.56 | 3.33 | -3.77 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.63 | 1.63 | 0 | — | 1.23 | 0.39 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Copy: Insider buying | copy | 99.96 | -0.04 | 96 | 45.8 | 13.64 | 2.14 | -12.34 | 75 |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 11 | Hold SPY | benchmark | 98.94 | -1.06 | 0 | — | -4.96 | -1.09 | -10.53 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.81 | -5.41 | -6.43 | 39 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.05 | -4.95 | 0 | — | -5.46 | -0.98 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.41 | 1.51 | -7.47 | 212 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 83.58 | -16.41 | 719 | 35.9 | -7.40 | -2.10 | -11.06 | 468 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.06 | -2.11 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 79.90 | -20.10 | 28 | 21.4 | -12.14 | -3.28 | -14.53 | 16 |
| 24 | Trend pullback · 1h | trend | 78.74 | -21.27 | 165 | 21.2 | -12.39 | -4.40 | -12.77 | 56 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.53 | -22.47 | 3 | 0.0 | -12.95 | -1.37 | -26.90 | 1 |
| 26 | Agent | meta | 75.86 | -24.14 | 389 | 40.4 | -16.72 | -3.49 | -19.82 | 198 |
| 27 | Parabolic SAR · 1h | trend | 73.69 | -26.32 | 341 | 29.6 | -19.43 | -3.21 | -26.56 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.70 | -27.30 | 260 | 40.8 | -20.68 | -3.65 | -22.09 | 128 |
| 29 | Opening range 15m | breakout | 71.41 | -28.59 | 929 | 33.7 | -16.91 | -4.63 | -17.42 | 616 |
| 30 | Volume breakout · 1h | breakout | 68.65 | -31.35 | 290 | 33.8 | -20.10 | -6.92 | -21.37 | 63 |
| 31 | ADX DI cross · 1h | trend | 68.61 | -31.39 | 392 | 23.0 | -24.04 | -4.05 | -28.47 | 279 |
| 32 | Keltner breakout · 1h | breakout | 68.52 | -31.48 | 236 | 28.8 | -25.67 | -5.67 | -27.42 | 161 |
| 33 | Daily: Momentum burst | daily | 68.16 | -31.84 | 53 | 32.1 | -30.97 | -4.01 | -36.09 | 31 |
| 34 | Ichimoku · 1h | trend | 67.28 | -32.72 | 170 | 17.1 | -14.16 | -3.57 | -19.68 | 91 |
| 35 | Bollinger breakout · 1h | breakout | 66.33 | -33.67 | 332 | 28.0 | -24.46 | -4.70 | -29.01 | 207 |
| 36 | Donchian 55/20 · 1h | breakout | 65.73 | -34.27 | 152 | 15.1 | -25.48 | -6.09 | -26.39 | 95 |
| 37 | Supertrend · 1h | trend | 64.73 | -35.27 | 322 | 26.4 | -25.49 | -4.26 | -29.12 | 188 |
| 38 | Connors RSI(2) · 1h | reversion | 64.38 | -35.62 | 378 | 38.6 | -17.49 | -9.69 | -17.56 | 129 |
| 39 | RSI momentum · 1h | momentum | 64.28 | -35.72 | 290 | 21.7 | -26.74 | -4.96 | -30.50 | 171 |
| 40 | Hold BTC | benchmark | 62.52 | -37.48 | 7 | 14.3 | -40.28 | -3.74 | -49.25 | 1 |
| 41 | Donchian 20/10 · 1h | breakout | 62.49 | -37.51 | 291 | 23.4 | -25.35 | -4.72 | -28.47 | 187 |
| 42 | MACD zero-line · 1h | trend | 62.24 | -37.76 | 287 | 26.1 | -22.24 | -4.81 | -23.64 | 163 |
| 43 | Stochastic reversion · 1h | reversion | 60.32 | -39.68 | 664 | 39.6 | -30.50 | -3.00 | -37.10 | 425 |
| 44 | EMA 20/50 cross · 1h | trend | 60.16 | -39.84 | 191 | 11.0 | -24.56 | -5.47 | -25.54 | 111 |
| 45 | Max aggression: 5-day momentum | meta | 59.28 | -40.73 | 40 | 35.0 | -42.24 | -1.29 | -60.88 | 23 |
| 46 | Max aggression: 1-day momentum | meta | 58.98 | -41.02 | 52 | 28.8 | -33.18 | -1.14 | -55.29 | 35 |
| 47 | Heikin-Ashi · 1h | trend | 58.16 | -41.84 | 839 | 26.5 | -35.90 | -5.37 | -37.59 | 599 |
| 48 | ROC + volume · 1h | momentum | 57.97 | -42.03 | 702 | 29.3 | -30.54 | -4.78 | -34.84 | 313 |
| 49 | Triple EMA stack · 1h | trend | 56.91 | -43.09 | 276 | 17.0 | -26.33 | -5.44 | -28.14 | 158 |
| 50 | EMA 9/21 cross · 1h | trend | 56.05 | -43.95 | 435 | 17.2 | -25.54 | -4.05 | -29.97 | 259 |
| 51 | OBV trend · 1h | momentum | 54.01 | -45.99 | 541 | 21.4 | -35.21 | -7.87 | -36.40 | 234 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.35 | -8.40 | -57.95 | 614 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.19 | -8.01 | -53.57 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.60 | -31.91 | -98.61 | 5282 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.68 | -26.26 | -83.81 | 1345 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.55 | -37.36 | -92.61 | 2235 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.76 | -23.21 | -88.93 | 1764 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.50 | -26.51 | -88.74 | 2129 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.40 | -22.39 | -82.41 | 1770 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.33 | -37.17 | -97.38 | 3182 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.56 | -37.56 | -95.60 | 3196 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.48 | -30.82 | -91.49 | 2252 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.48 | -28.36 | -79.58 | 1478 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -46.20 | -99.66 | 6006 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.88 | -5.02 | -45.59 | 462 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.32 | -26.50 | -90.55 | 2321 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.17 | -34.83 | -93.17 | 2976 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.63 | -99.69 | 5653 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.46 | -33.22 | -91.60 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.88 | -23.45 | -54.16 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.87 | -24.31 | -83.92 | 1891 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.13 | -9.10 | -54.34 | 1118 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.60 | -42.53 | -95.61 | 2992 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.53 | -3.14 | -35.15 | 213 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -40.56 | -5.27 | -45.65 | 457 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -47.46 | -99.04 | 4833 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.66 | -18.77 | -68.16 | 1212 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.83 | -33.58 | -92.97 | 2578 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.23 | -3.69 | -39.68 | 384 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.51 | -4.90 | -46.29 | 228 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.58 | -26.38 | -80.82 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.92 | -99.65 | 6064 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.43 | -28.12 | -92.43 | 2387 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.11 | -23.14 | -87.13 | 1929 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.57 | -28.10 | -91.59 | 2069 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.13 | -41.61 | -98.13 | 3856 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.02 | -38.03 | -90.12 | 2196 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.45 | -22.01 | -63.45 | 803 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.34 | -15.22 | -61.59 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.40 | -16.10 | -86.40 | 1808 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.07 | -42.68 | -98.07 | 4204 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -99.87 | -99.89 | 7663 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.99 | -5.39 | -41.97 | 188 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.52 | -4.65 | -43.49 | 236 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T18:00 | Agent (rotation) | sell | PLTR | 5.21 | -0.08 | selected signal exited |
| 2026-12-30T18:00 | Stochastic reversion · 1h | buy | TNA | 5.37 | — | rebalance up |
| 2026-12-30T18:00 | Stochastic reversion · 1h | sell | TQQQ | 5.46 | -0.17 | stop-loss |
| 2026-12-30T18:00 | Stochastic reversion · 1h | sell | QQQ | 5.49 | -0.05 | stop-loss |
| 2026-12-30T18:00 | Connors RSI(2) · 1h | buy | ETH-USD | 6.58 | — | entry signal |
| 2026-12-30T18:00 | Connors RSI(2) · 1h | sell | SPY | 3.24 | -0.00 | rebalance down |
| 2026-12-30T18:00 | Connors RSI(2) · 1h | sell | GOOGL | 3.22 | -0.02 | rebalance down |
| 2026-12-30T18:00 | Squeeze breakout · 1h | sell | PLTR | 20.53 | -0.31 | stop-loss |
| 2026-12-30T18:00 | Keltner breakout · 1h | sell | PLTR | 17.15 | -0.26 | stop-loss |
| 2026-12-30T18:00 | Bollinger breakout · 1h | sell | PLTR | 16.47 | -0.25 | stop-loss |
| 2026-12-30T18:00 | Donchian 20/10 · 1h | buy | SQQQ | 7.11 | — | rebalance up |
| 2026-12-30T18:00 | Donchian 20/10 · 1h | buy | PLTR | 6.71 | — | rebalance up |
| 2026-12-30T18:00 | Donchian 20/10 · 1h | buy | AMZN | 6.68 | — | rebalance up |
| 2026-12-30T18:00 | Donchian 20/10 · 1h | sell | ETH-USD | 8.87 | -0.13 | exit signal |
| 2026-12-30T18:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 9.40 | -0.22 | stop-loss |
| 2026-12-30T18:00 | Donchian 20/10 · 1h | sell | BTC-USD | 8.88 | -0.14 | exit signal |
| 2026-12-30T18:00 | OBV trend · 1h | buy | QQQ | 4.47 | — | rebalance up |
| 2026-12-30T18:00 | OBV trend · 1h | buy | PLTR | 4.50 | — | rebalance up |
| 2026-12-30T18:00 | OBV trend · 1h | buy | BITX | 4.53 | — | rebalance up |
| 2026-12-30T18:00 | OBV trend · 1h | buy | AMZN | 4.48 | — | rebalance up |
| 2026-12-30T18:00 | OBV trend · 1h | sell | ETH-USD | 8.98 | -0.17 | exit signal |
| 2026-12-30T18:00 | OBV trend · 1h | sell | BTC-USD | 8.99 | -0.12 | exit signal |
| 2026-12-30T18:00 | ROC + volume · 1h | buy | TSLA | 2.91 | — | rebalance up |
| 2026-12-30T18:00 | ROC + volume · 1h | buy | BITX | 2.90 | — | rebalance up |
| 2026-12-30T18:00 | ROC + volume · 1h | sell | BTC-USD | 11.57 | -0.11 | exit signal |
| 2026-12-30T18:00 | Ichimoku · 1h | sell | ETH-USD | 16.83 | -0.25 | exit signal |
| 2026-12-30T18:00 | ADX DI cross · 1h | buy | SQQQ | 5.51 | — | rebalance up |
| 2026-12-30T18:00 | ADX DI cross · 1h | buy | PLTR | 3.51 | — | rebalance up |
| 2026-12-30T18:00 | ADX DI cross · 1h | buy | MSFT | 3.46 | — | rebalance up |
| 2026-12-30T18:00 | ADX DI cross · 1h | buy | BTC-USD | 3.46 | — | rebalance up |
| 2026-12-30T18:00 | ADX DI cross · 1h | sell | DOGE-USD | 13.69 | -0.25 | exit signal |
| 2026-12-30T18:00 | Parabolic SAR · 1h | buy | PLTR | 4.17 | — | rebalance up |
| 2026-12-30T18:00 | Parabolic SAR · 1h | buy | MSTR | 4.22 | — | rebalance up |
| 2026-12-30T18:00 | Parabolic SAR · 1h | buy | MSFT | 4.16 | — | rebalance up |
| 2026-12-30T18:00 | Parabolic SAR · 1h | buy | ETHU | 4.36 | — | rebalance up |
| 2026-12-30T18:00 | Parabolic SAR · 1h | buy | AMD | 4.25 | — | rebalance up |
| 2026-12-30T18:00 | Parabolic SAR · 1h | sell | BTC-USD | 10.57 | -0.10 | exit signal |
| 2026-12-30T18:00 | Supertrend · 1h | sell | SOL-USD | 3.56 | -0.09 | exit signal |
| 2026-12-30T18:00 | MACD zero-line · 1h | sell | ETH-USD | 15.60 | -0.19 | exit signal |
| 2026-12-30T18:00 | MACD zero-line · 1h | sell | DOGE-USD | 15.40 | -0.35 | exit signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
