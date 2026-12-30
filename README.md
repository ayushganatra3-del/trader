# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T19:30:05.000168+00:00 · 120492 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.70 (-24.30%)

Closed trades 391, win rate 40.2%, fees £9.48, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMD | 15.14 | -0.01 |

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

Today: 39783 decisions in 3483 calls, $0.4946 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T19:30 | 1 / 8 / 21 | cash |  |
| Breezy | 2026-12-30T19:30 | 0 / 18 / 12 | cash |  |
| Boozy | 2026-12-30T19:30 | 2 / 17 / 11 | BITX 55% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.14 | 22.14 | 0 | — | 8.27 | 2.75 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 107.22 | 7.22 | 41 | 53.7 | 2.08 | 0.49 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.93 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.56 | 3.33 | -3.77 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.62 | 1.62 | 0 | — | 1.23 | 0.39 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 10 | Copy: Insider buying | copy | 99.75 | -0.25 | 96 | 45.8 | 13.41 | 2.10 | -12.34 | 75 |
| 11 | Hold SPY | benchmark | 98.58 | -1.42 | 0 | — | -4.39 | -0.92 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.81 | -5.41 | -6.43 | 39 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 94.86 | -5.14 | 0 | — | -5.10 | -0.91 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.41 | 1.51 | -7.47 | 212 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 83.86 | -16.14 | 719 | 35.9 | -7.10 | -2.01 | -11.06 | 468 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.06 | -2.11 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 79.33 | -20.67 | 28 | 21.4 | -12.87 | -3.43 | -14.53 | 16 |
| 24 | Trend pullback · 1h | trend | 78.38 | -21.62 | 168 | 20.8 | -12.83 | -4.53 | -13.21 | 56 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.44 | -22.56 | 3 | 0.0 | -9.06 | -0.87 | -23.59 | 1 |
| 26 | Agent | meta | 75.70 | -24.30 | 391 | 40.2 | -16.42 | -3.43 | -19.40 | 199 |
| 27 | Parabolic SAR · 1h | trend | 73.17 | -26.83 | 343 | 29.4 | -19.79 | -3.27 | -26.56 | 192 |
| 28 | VWAP reversion · 1h | reversion | 72.20 | -27.80 | 262 | 40.5 | -21.01 | -3.70 | -22.42 | 129 |
| 29 | Opening range 15m | breakout | 71.64 | -28.36 | 929 | 33.7 | -16.67 | -4.56 | -17.59 | 613 |
| 30 | Volume breakout · 1h | breakout | 68.54 | -31.46 | 291 | 33.7 | -20.23 | -6.96 | -21.50 | 63 |
| 31 | ADX DI cross · 1h | trend | 68.49 | -31.51 | 392 | 23.0 | -24.11 | -4.05 | -28.60 | 279 |
| 32 | Keltner breakout · 1h | breakout | 68.45 | -31.55 | 236 | 28.8 | -26.22 | -5.83 | -27.89 | 164 |
| 33 | Daily: Momentum burst | daily | 68.06 | -31.94 | 53 | 32.1 | -31.03 | -4.03 | -36.09 | 31 |
| 34 | Ichimoku · 1h | trend | 66.98 | -33.02 | 172 | 17.4 | -14.53 | -3.65 | -20.03 | 91 |
| 35 | Bollinger breakout · 1h | breakout | 66.54 | -33.46 | 332 | 28.0 | -24.05 | -4.63 | -28.84 | 208 |
| 36 | Donchian 55/20 · 1h | breakout | 65.44 | -34.56 | 154 | 16.2 | -25.80 | -6.16 | -26.71 | 95 |
| 37 | Supertrend · 1h | trend | 64.55 | -35.45 | 324 | 26.5 | -24.68 | -4.22 | -27.79 | 191 |
| 38 | Connors RSI(2) · 1h | reversion | 63.98 | -36.02 | 381 | 38.3 | -18.09 | -9.80 | -18.15 | 136 |
| 39 | RSI momentum · 1h | momentum | 63.86 | -36.14 | 293 | 22.2 | -26.78 | -4.98 | -30.27 | 169 |
| 40 | Donchian 20/10 · 1h | breakout | 62.43 | -37.57 | 292 | 23.6 | -25.28 | -4.72 | -28.34 | 187 |
| 41 | Hold BTC | benchmark | 62.36 | -37.64 | 7 | 14.3 | -39.80 | -3.76 | -49.18 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.16 | -37.84 | 288 | 26.0 | -22.33 | -4.83 | -23.64 | 164 |
| 43 | Max aggression: 5-day momentum | meta | 60.05 | -39.95 | 40 | 35.0 | -41.49 | -1.23 | -60.88 | 23 |
| 44 | Stochastic reversion · 1h | reversion | 60.01 | -39.99 | 664 | 39.6 | -30.88 | -3.05 | -37.07 | 434 |
| 45 | EMA 20/50 cross · 1h | trend | 59.77 | -40.23 | 193 | 10.9 | -25.40 | -5.62 | -26.03 | 112 |
| 46 | Max aggression: 1-day momentum | meta | 58.76 | -41.24 | 52 | 28.8 | -33.43 | -1.15 | -55.29 | 35 |
| 47 | Heikin-Ashi · 1h | trend | 58.36 | -41.64 | 842 | 26.4 | -35.67 | -5.33 | -37.85 | 599 |
| 48 | ROC + volume · 1h | momentum | 57.97 | -42.03 | 706 | 29.2 | -30.20 | -4.73 | -34.73 | 314 |
| 49 | Triple EMA stack · 1h | trend | 56.47 | -43.53 | 278 | 17.3 | -26.24 | -5.35 | -28.69 | 155 |
| 50 | EMA 9/21 cross · 1h | trend | 55.85 | -44.15 | 437 | 17.6 | -25.28 | -4.26 | -29.14 | 258 |
| 51 | OBV trend · 1h | momentum | 53.53 | -46.47 | 544 | 21.3 | -34.99 | -7.77 | -36.23 | 232 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.41 | -8.38 | -58.16 | 616 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.27 | -8.02 | -53.66 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.58 | -31.84 | -98.60 | 5237 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.64 | -26.24 | -83.82 | 1345 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.56 | -37.58 | -92.65 | 2235 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.67 | -23.11 | -88.86 | 1757 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.43 | -26.36 | -88.67 | 2129 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.38 | -22.40 | -82.39 | 1767 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.32 | -37.18 | -97.38 | 3183 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.57 | -37.61 | -95.62 | 3195 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.39 | -30.80 | -91.41 | 2250 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.42 | -28.37 | -79.58 | 1478 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -46.34 | -99.66 | 6005 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -38.16 | -5.07 | -45.59 | 464 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.17 | -26.24 | -90.43 | 2320 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.22 | -34.77 | -93.22 | 2971 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.84 | -99.69 | 5652 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.47 | -33.23 | -91.60 | 2073 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.00 | -23.51 | -54.27 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.71 | -24.12 | -83.80 | 1891 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.91 | -9.05 | -54.28 | 1118 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.63 | -42.75 | -95.64 | 2993 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.94 | -4.03 | -35.60 | 220 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.07 | -5.33 | -45.65 | 457 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.05 | -47.49 | -99.05 | 4840 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.56 | -18.76 | -68.16 | 1212 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.82 | -33.59 | -92.97 | 2579 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.34 | -3.71 | -39.68 | 385 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.51 | -4.90 | -46.29 | 228 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.46 | -26.29 | -80.76 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.97 | -99.65 | 6070 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.51 | -28.19 | -92.51 | 2393 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.84 | -23.31 | -86.94 | 1924 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.58 | -28.15 | -91.63 | 2071 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.08 | -41.90 | -98.08 | 3850 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.03 | -37.98 | -90.16 | 2198 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.18 | -21.75 | -63.18 | 804 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.36 | -15.28 | -61.73 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.06 | -16.10 | -86.11 | 1829 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.04 | -42.80 | -98.06 | 4212 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.88 | -100.22 | -99.88 | 7660 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.35 | -5.36 | -42.39 | 189 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -33.47 | -4.26 | -39.12 | 236 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T19:30 | Agent | buy | AMD | 15.14 | — | following Connors RSI(2) · 1h |
| 2026-12-30T19:30 | Agent | sell | AMZN | 15.10 | -0.06 | selected signal exited |
| 2026-12-30T19:30 | Stochastic reversion · 1h | buy | AAPL | 3.33 | — | entry signal |
| 2026-12-30T19:30 | Stochastic reversion · 1h | sell | TNA | 3.34 | -0.02 | rebalance down |
| 2026-12-30T19:30 | VWAP reversion · 1h | sell | SOXL | 17.91 | -0.21 | stop-loss |
| 2026-12-30T19:30 | Connors RSI(2) · 1h | buy | UPRO | 1.79 | — | entry signal |
| 2026-12-30T19:30 | Connors RSI(2) · 1h | buy | SPY | 7.11 | — | entry signal |
| 2026-12-30T19:30 | Connors RSI(2) · 1h | buy | AMD | 7.11 | — | entry signal |
| 2026-12-30T19:30 | Keltner breakout · 1h | buy | SQQQ | 17.11 | — | entry signal |
| 2026-12-30T19:30 | OBV trend · 1h | buy | PLTR | 4.49 | — | rebalance up |
| 2026-12-30T19:30 | OBV trend · 1h | buy | MSTR | 2.69 | — | rebalance up |
| 2026-12-30T19:30 | OBV trend · 1h | buy | ETHU | 4.47 | — | rebalance up |
| 2026-12-30T19:30 | OBV trend · 1h | sell | AMZN | 8.95 | -0.07 | exit signal |
| 2026-12-30T19:30 | RSI momentum · 1h | buy | PLTR | 3.27 | — | rebalance up |
| 2026-12-30T19:30 | RSI momentum · 1h | buy | ETHU | 3.19 | — | rebalance up |
| 2026-12-30T19:30 | RSI momentum · 1h | sell | MSFT | 12.79 | 0.09 | exit signal |
| 2026-12-30T19:30 | ROC + volume · 1h | sell | TSLA | 14.43 | -0.10 | exit signal |
| 2026-12-30T19:30 | ROC + volume · 1h | sell | ETHU | 14.43 | -0.21 | exit signal |
| 2026-12-30T19:30 | Trend pullback · 1h | sell | AMZN | 19.55 | -0.17 | stop-loss |
| 2026-12-30T19:30 | Ichimoku · 1h | sell | PLTR | 17.24 | 0.22 | exit signal |
| 2026-12-30T19:30 | Ichimoku · 1h | sell | ETHU | 16.22 | -0.55 | exit signal |
| 2026-12-30T19:30 | Parabolic SAR · 1h | sell | AMD | 18.27 | -0.32 | stop-loss |
| 2026-12-30T19:30 | Supertrend · 1h | buy | ETH-USD | 4.28 | — | rebalance up |
| 2026-12-30T19:30 | Supertrend · 1h | sell | AMZN | 6.46 | 0.09 | exit signal |
| 2026-12-30T19:30 | MACD zero-line · 1h | buy | SQQQ | 15.54 | — | entry signal |
| 2026-12-30T19:30 | Triple EMA stack · 1h | sell | AMZN | 14.25 | 0.06 | exit signal |
| 2026-12-30T19:30 | EMA 9/21 cross · 1h | buy | SQQQ | 4.51 | — | rebalance up |
| 2026-12-30T19:30 | EMA 9/21 cross · 1h | buy | MSTR | 3.11 | — | rebalance up |
| 2026-12-30T19:30 | EMA 9/21 cross · 1h | buy | ETH-USD | 5.03 | — | rebalance up |
| 2026-12-30T19:30 | EMA 9/21 cross · 1h | sell | MSFT | 5.57 | 0.08 | exit signal |
| 2026-12-30T19:30 | EMA 9/21 cross · 1h | sell | AMZN | 5.57 | 0.08 | exit signal |
| 2026-12-30T19:25 | Connors RSI(2) · 1h | sell | SPY | 8.02 | -0.04 | stop-loss |
| 2026-12-30T19:20 | Connors RSI(2) · 1h | sell | UPRO | 7.98 | -0.12 | stop-loss |
| 2026-12-30T19:05 | Agent | sell | PLTR | 15.08 | -0.10 | selected signal exited |
| 2026-12-30T19:05 | VWAP reversion · 1h | buy | SOXL | 18.12 | — | entry |
| 2026-12-30T19:05 | OBV trend · 1h | buy | MSTR | 3.64 | — | rebalance up |
| 2026-12-30T19:05 | OBV trend · 1h | sell | TSLA | 8.97 | -0.01 | target is flat |
| 2026-12-30T19:00 | RSI momentum · 1h | buy | PLTR | 4.78 | — | rebalance up |
| 2026-12-30T19:00 | RSI momentum · 1h | buy | MSFT | 4.76 | — | rebalance up |
| 2026-12-30T19:00 | RSI momentum · 1h | buy | ETHU | 4.89 | — | rebalance up |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
