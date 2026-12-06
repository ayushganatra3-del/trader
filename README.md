# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-06T07:35:05.000158+00:00 · 86257 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.44 (-23.57%)

Closed trades 294, win rate 37.4%, fees £7.71, max drawdown -26.28%.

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

### Market regime (QQQ, 2026-12-04)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.33 · VIX 21.67 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.3, LABU 5.0, PLTR 4.6, SQQQ 4.4, IWM 4.2, AAPL 2.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 5715 decisions in 1143 calls, $0.0797 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-06T07:35 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-06T07:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-06T07:35 | 3 / 2 / 0 | ETH-USD 62% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Stochastic reversion | LABU | 3.13 | +14.04% | 9 |
| Connors RSI(2) | LABU | 2.50 | +8.31% | 17 |
| Bollinger reversion | LABU | 2.50 | +7.84% | 8 |
| CCI reversion | TNA | 2.33 | +5.63% | 10 |
| Opening range 30m | TECL | 2.26 | +7.25% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 24.34 | 3.62 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.55 | 17.55 | 0 | — | 15.27 | 5.06 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.21 | 3.21 | 0 | — | 2.81 | 1.09 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 6.80 | 2.24 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.58 | -0.42 | 72 | 47.2 | 6.16 | 1.21 | -14.79 | 64 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.57 | -1.43 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 10 | Hold SPY | benchmark | 96.54 | -3.46 | 0 | — | -5.77 | -1.49 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.86 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.40 | -4.60 | 291 | 35.1 | 1.61 | 0.57 | -4.98 | 205 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.72 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -4.44 | -4.09 | -5.80 | 53 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.71 | -7.29 | 0 | — | -10.12 | -2.11 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.38 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.84 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.73 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.14 | -16.86 | 24 | 20.8 | -18.23 | -4.21 | -19.08 | 17 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -0.99 | -26.65 | 5 |
| 23 | Squeeze breakout · 1h | breakout | 81.25 | -18.75 | 89 | 19.1 | -14.41 | -5.44 | -15.17 | 59 |
| 24 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.42 | -19.41 | 692 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -11.17 | -2.72 | -16.21 | 92 |
| 26 | Max aggression: 5-day momentum | meta | 78.03 | -21.97 | 30 | 40.0 | -49.12 | -1.91 | -67.33 | 21 |
| 27 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -21.77 | -4.59 | -25.30 | 205 |
| 28 | Parabolic SAR · 1h | trend | 75.46 | -24.54 | 252 | 30.6 | -25.37 | -5.40 | -25.74 | 179 |
| 29 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.40 | -4.45 | -26.27 | 155 |
| 30 | Connors RSI(2) · 1h | reversion | 74.30 | -25.70 | 269 | 39.4 | -15.83 | -7.14 | -16.17 | 73 |
| 31 | Max aggression: 1-day momentum | meta | 74.24 | -25.76 | 38 | 28.9 | -52.31 | -2.98 | -63.62 | 36 |
| 32 | Volume breakout · 1h | breakout | 74.11 | -25.89 | 225 | 34.2 | -18.50 | -8.34 | -20.20 | 60 |
| 33 | Keltner breakout · 1h | breakout | 73.90 | -26.10 | 163 | 25.2 | -24.44 | -5.50 | -24.76 | 134 |
| 34 | Ichimoku · 1h | trend | 73.38 | -26.62 | 129 | 15.5 | -24.11 | -5.91 | -24.75 | 89 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.28 | -26.72 | 3 | 0.0 | -21.24 | -2.61 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 72.48 | -27.52 | 107 | 13.1 | -30.64 | -7.77 | -30.74 | 78 |
| 37 | Daily: Momentum burst | daily | 72.02 | -27.98 | 32 | 18.8 | -30.75 | -4.18 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.22 | -28.78 | 302 | 21.2 | -38.56 | -6.85 | -39.40 | 289 |
| 39 | Supertrend · 1h | trend | 66.74 | -33.26 | 247 | 21.1 | -36.70 | -6.38 | -37.12 | 207 |
| 40 | Bollinger breakout · 1h | breakout | 65.23 | -34.77 | 236 | 24.6 | -34.25 | -8.76 | -34.38 | 189 |
| 41 | RSI momentum · 1h | momentum | 63.83 | -36.17 | 224 | 17.0 | -40.25 | -8.16 | -40.25 | 180 |
| 42 | OBV trend · 1h | momentum | 63.30 | -36.70 | 374 | 19.3 | -35.92 | -8.37 | -35.97 | 182 |
| 43 | EMA 20/50 cross · 1h | trend | 62.61 | -37.39 | 150 | 9.3 | -35.60 | -9.51 | -36.01 | 111 |
| 44 | MACD zero-line · 1h | trend | 62.30 | -37.70 | 223 | 20.6 | -34.46 | -8.40 | -34.51 | 182 |
| 45 | Donchian 20/10 · 1h | breakout | 61.83 | -38.17 | 210 | 18.6 | -38.97 | -7.97 | -39.10 | 184 |
| 46 | Triple EMA stack · 1h | trend | 61.51 | -38.49 | 197 | 14.7 | -34.57 | -7.82 | -35.10 | 134 |
| 47 | ROC + volume · 1h | momentum | 60.63 | -39.37 | 517 | 27.9 | -35.04 | -6.05 | -35.18 | 305 |
| 48 | Stochastic reversion · 1h | reversion | 59.91 | -40.09 | 488 | 36.7 | -42.75 | -4.65 | -43.33 | 448 |
| 49 | EMA 9/21 cross · 1h | trend | 59.16 | -40.84 | 345 | 13.3 | -40.25 | -8.42 | -41.03 | 294 |
| 50 | Heikin-Ashi · 1h | trend | 58.90 | -41.10 | 642 | 23.7 | -45.36 | -8.21 | -45.87 | 608 |
| 51 | Hold BTC | benchmark | 55.66 | -44.34 | 6 | 0.0 | -49.41 | -6.81 | -52.56 | 1 |
| 52 | MFI reversion · 1h | reversion | 52.96 | -47.04 | 625 | 31.8 | -46.14 | -6.38 | -48.15 | 202 |
| 53 | MACD cross · 1h | trend | 51.88 | -48.12 | 558 | 21.9 | -54.89 | -9.52 | -56.76 | 488 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.59 | -9.55 | -59.53 | 719 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.94 | -9.80 | -60.61 | 606 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.03 | -38.99 | -99.03 | 5391 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.12 | -30.22 | -83.33 | 1363 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.92 | -38.66 | -92.96 | 2309 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -91.01 | -26.52 | -91.22 | 1877 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.29 | -28.41 | -89.47 | 2187 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.80 | -23.44 | -84.86 | 1775 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -41.56 | -97.91 | 3346 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.72 | -40.36 | -95.73 | 3219 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.88 | -32.80 | -91.89 | 2115 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.91 | -27.19 | -77.97 | 1474 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -55.02 | -99.76 | 6325 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.08 | -29.93 | -92.22 | 2453 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.88 | -32.13 | -92.90 | 2967 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -56.66 | -99.79 | 5982 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.42 | -36.27 | -92.47 | 2175 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.58 | -17.43 | -49.32 | 649 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.71 | -21.16 | -78.92 | 1661 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -61.13 | -11.96 | -61.77 | 1155 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.83 | -46.75 | -96.84 | 3100 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -26.83 | -3.01 | -32.92 | 223 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -51.74 | -8.09 | -53.26 | 514 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.26 | -54.66 | -99.28 | 5127 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.81 | -20.87 | -68.87 | 1178 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.74 | -37.15 | -93.77 | 2639 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -44.04 | -5.22 | -45.04 | 454 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -46.68 | -5.70 | -49.73 | 292 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.14 | -26.71 | -81.21 | 1572 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -59.04 | -99.77 | 6458 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.51 | -29.68 | -93.70 | 2554 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.42 | -20.87 | -86.88 | 2076 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.62 | -29.15 | -92.97 | 2180 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.47 | -47.67 | -98.49 | 4089 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.44 | -41.63 | -90.44 | 2232 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.38 | -26.07 | -65.47 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.45 | -21.50 | -69.71 | 1116 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.37 | -17.37 | -88.24 | 1895 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.37 | -47.43 | -98.37 | 4429 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -84.03 | -99.91 | 8109 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -49.63 | -6.86 | -54.43 | 314 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-06T07:00 | Heikin-Ashi · 1h | sell | BTC-USD | 14.53 | -0.22 | exit signal |
| 2026-12-06T06:00 | Heikin-Ashi · 1h | buy | ETH-USD | 2.53 | — | rebalance up |
| 2026-12-06T06:00 | Heikin-Ashi · 1h | buy | BTC-USD | 11.51 | — | rebalance up |
| 2026-12-06T06:00 | Heikin-Ashi · 1h | sell | SOL-USD | 14.04 | -0.16 | exit signal |
| 2026-12-06T06:00 | ADX DI cross · 1h | sell | SOL-USD | 17.66 | -0.21 | exit signal |
| 2026-12-06T04:00 | MFI reversion · 1h | sell | SOL-USD | 14.11 | 0.74 | exit signal |
| 2026-12-06T04:00 | Heikin-Ashi · 1h | buy | BTC-USD | 3.24 | — | entry signal |
| 2026-12-06T04:00 | Heikin-Ashi · 1h | sell | ETH-USD | 3.24 | 0.07 | rebalance down |
| 2026-12-06T04:00 | ADX DI cross · 1h | buy | ETH-USD | 17.77 | — | entry signal |
| 2026-12-06T03:00 | MFI reversion · 1h | sell | XRP-USD | 13.38 | 0.40 | exit signal |
| 2026-12-06T03:00 | ROC + volume · 1h | buy | SOL-USD | 15.18 | — | entry signal |
| 2026-12-06T03:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.21 | — | entry signal |
| 2026-12-06T03:00 | ADX DI cross · 1h | buy | SOL-USD | 17.86 | — | entry signal |
| 2026-12-06T02:00 | Bollinger breakout · 1h | buy | SOL-USD | 16.32 | — | entry signal |
| 2026-12-06T02:00 | Donchian 20/10 · 1h | buy | SOL-USD | 15.47 | — | entry signal |
| 2026-12-06T02:00 | Heikin-Ashi · 1h | buy | ETH-USD | 14.67 | — | entry signal |
| 2026-12-06T02:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 14.67 | — | entry signal |
| 2026-12-06T01:00 | Stochastic reversion · 1h | sell | DOGE-USD | 3.07 | -0.08 | exit signal |
| 2026-12-06T00:00 | Hold BTC | buy | BTC-USD | 54.86 | — | entry |
| 2026-12-06T00:00 | Heikin-Ashi · 1h | sell | SOL-USD | 14.54 | -0.24 | exit signal |
| 2026-12-06T00:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 14.58 | -0.20 | exit signal |
| 2026-12-06T00:00 | MACD cross · 1h | buy | XRP-USD | 8.92 | — | entry |
| 2026-12-06T00:00 | MACD cross · 1h | buy | ETH-USD | 10.17 | — | entry |
| 2026-12-06T00:00 | MACD cross · 1h | buy | DOGE-USD | 10.17 | — | entry |
| 2026-12-06T00:00 | MACD cross · 1h | buy | BTC-USD | 10.17 | — | entry |
| 2026-12-05T22:00 | Stochastic reversion · 1h | sell | SOL-USD | 3.49 | -0.04 | exit signal |
| 2026-12-05T22:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.78 | — | entry signal |
| 2026-12-05T22:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 14.78 | — | entry signal |
| 2026-12-05T20:00 | Heikin-Ashi · 1h | sell | SOL-USD | 14.72 | -0.08 | exit signal |
| 2026-12-05T19:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.80 | — | entry signal |
| 2026-12-05T18:00 | VWAP reversion · 1h | sell | ETH-USD | 19.44 | 0.79 | exit signal |
| 2026-12-05T15:50 | MACD cross · 1h | sell | XRP-USD | 12.75 | -0.60 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-05T15:50 | MACD cross · 1h | sell | BTC-USD | 12.61 | -0.24 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-05T15:00 | MACD cross · 1h | buy | BTC-USD | 12.85 | — | entry signal |
| 2026-12-05T14:00 | VWAP reversion · 1h | buy | ETH-USD | 18.65 | — | entry signal |
| 2026-12-05T13:10 | MFI reversion · 1h | buy | XRP-USD | 4.10 | — | rebalance up |
| 2026-12-05T13:10 | MFI reversion · 1h | buy | SOL-USD | 4.34 | — | rebalance up |
| 2026-12-05T13:10 | MFI reversion · 1h | sell | DOGE-USD | 8.18 | -0.80 | stop-loss |
| 2026-12-05T13:10 | MFI reversion · 1h | sell | BTC-USD | 8.34 | -0.69 | stop-loss |
| 2026-12-05T13:00 | MACD cross · 1h | sell | SOL-USD | 12.59 | -0.98 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-08 07:35:05.000158+00:00 -> 2026-12-06 07:45:05.000158+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
