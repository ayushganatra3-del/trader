# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T13:50:05.000102+00:00 · 80393 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.57 (-25.43%)

Closed trades 264, win rate 35.2%, fees £7.08, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-01 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-30)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.46 · VIX 21.96 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, AAPL 6.1, LABU 5.3, SQQQ 4.3, META 3.8, AMZN 3.2

### AI bees (Jev: typesafe/jev-1.13)

Today: 10587 decisions in 2118 calls, $0.1478 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T13:50 | 0 / 5 / 0 | cash |  |
| Breezy | 2026-12-01T13:50 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-01T13:50 | 2 / 3 / 0 | ETH-USD 57% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| OBV trend | QQQ | 2.37 | +1.70% | 7 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 25.72 | 3.80 | -5.42 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.37 | 15.37 | 0 | — | 14.64 | 4.85 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.56 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.61 | 4.61 | 0 | — | 6.11 | 1.68 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.54 | -0.46 | 232 | 32.3 | 1.91 | 0.68 | -6.92 | 212 |
| 8 | Copy: Insider buying | copy | 98.48 | -1.52 | 67 | 43.3 | 5.05 | 0.92 | -16.77 | 60 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.66 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.19 | -2.81 | 0 | — | -2.10 | -0.31 | -12.24 | 1 |
| 11 | Agent (rotation) | meta | 96.59 | -3.42 | 242 | 29.8 | 4.01 | 1.32 | -4.98 | 162 |
| 12 | Hold SPY | benchmark | 96.50 | -3.50 | 0 | — | -4.69 | -1.13 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 95.87 | -4.13 | 26 | 19.2 | -2.76 | -2.07 | -6.24 | 24 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.80 | -3.05 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.60 | -2.85 | -3.52 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.37 | -7.63 | 0 | — | -9.18 | -1.87 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.99 | -9.01 | 119 | 24.4 | -3.07 | -2.53 | -6.01 | 17 |
| 18 | Opening range 30m | breakout | 89.62 | -10.38 | 514 | 35.2 | -4.11 | -1.14 | -12.92 | 539 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.35 | -11.13 | 21 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.27 | -3.11 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.24 | -16.76 | 20 | 20.0 | -17.02 | -3.78 | -19.62 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.72 | -20.49 | 150 |
| 24 | Opening range 15m | breakout | 81.30 | -18.70 | 642 | 33.2 | -13.99 | -3.70 | -22.07 | 660 |
| 25 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 88 | 18.2 | -16.20 | -6.09 | -17.62 | 70 |
| 26 | Max aggression: 5-day momentum | meta | 79.06 | -20.93 | 28 | 39.3 | -50.87 | -2.45 | -67.33 | 22 |
| 27 | Volume breakout · 1h | breakout | 77.20 | -22.80 | 185 | 30.8 | -18.72 | -8.07 | -20.16 | 61 |
| 28 | Parabolic SAR · 1h | trend | 77.05 | -22.95 | 225 | 27.6 | -27.56 | -6.64 | -29.57 | 183 |
| 29 | Agent (aggressive) | meta | 75.61 | -24.39 | 120 | 33.3 | -13.52 | -3.82 | -14.14 | 84 |
| 30 | Connors RSI(2) · 1h | reversion | 75.31 | -24.69 | 256 | 39.5 | -14.72 | -6.51 | -14.91 | 62 |
| 31 | Agent | meta | 74.57 | -25.43 | 264 | 35.2 | -26.01 | -5.80 | -26.59 | 194 |
| 32 | Keltner breakout · 1h | breakout | 73.84 | -26.16 | 147 | 23.8 | -23.36 | -5.78 | -25.07 | 145 |
| 33 | Ichimoku · 1h | trend | 73.58 | -26.42 | 121 | 14.9 | -25.56 | -6.19 | -27.23 | 98 |
| 34 | Donchian 55/20 · 1h | breakout | 73.44 | -26.56 | 93 | 12.9 | -27.27 | -7.13 | -28.02 | 76 |
| 35 | Daily: Momentum burst | daily | 72.44 | -27.57 | 31 | 16.1 | -30.89 | -4.14 | -35.32 | 25 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 72.35 | -27.65 | 3 | 0.0 | -20.26 | -2.30 | -33.66 | 1 |
| 37 | ADX DI cross · 1h | trend | 71.59 | -28.41 | 276 | 19.6 | -36.91 | -6.80 | -40.78 | 285 |
| 38 | Max aggression: 1-day momentum | meta | 71.40 | -28.60 | 35 | 28.6 | -53.08 | -3.20 | -63.62 | 35 |
| 39 | Hold BTC | benchmark | 70.40 | -29.60 | 3 | 0.0 | -27.86 | -4.80 | -36.10 | 1 |
| 40 | Supertrend · 1h | trend | 68.44 | -31.55 | 225 | 18.7 | -35.18 | -6.58 | -39.14 | 216 |
| 41 | Stochastic reversion · 1h | reversion | 68.08 | -31.92 | 435 | 40.5 | -29.88 | -2.98 | -41.91 | 414 |
| 42 | Bollinger breakout · 1h | breakout | 67.92 | -32.08 | 222 | 23.4 | -30.64 | -8.11 | -32.33 | 205 |
| 43 | OBV trend · 1h | momentum | 65.66 | -34.34 | 342 | 19.3 | -35.41 | -8.73 | -36.81 | 201 |
| 44 | MACD zero-line · 1h | trend | 65.14 | -34.86 | 206 | 16.5 | -31.43 | -8.12 | -34.14 | 192 |
| 45 | RSI momentum · 1h | momentum | 64.41 | -35.59 | 208 | 15.4 | -38.12 | -8.06 | -39.67 | 192 |
| 46 | Donchian 20/10 · 1h | breakout | 63.53 | -36.47 | 188 | 17.0 | -35.83 | -7.65 | -39.80 | 200 |
| 47 | EMA 20/50 cross · 1h | trend | 63.39 | -36.61 | 138 | 9.4 | -34.28 | -9.61 | -35.30 | 116 |
| 48 | Triple EMA stack · 1h | trend | 63.27 | -36.73 | 181 | 14.9 | -36.76 | -9.05 | -37.81 | 151 |
| 49 | Heikin-Ashi · 1h | trend | 62.36 | -37.64 | 592 | 23.3 | -42.82 | -7.98 | -45.70 | 616 |
| 50 | ROC + volume · 1h | momentum | 62.30 | -37.70 | 479 | 26.7 | -35.23 | -6.61 | -37.20 | 334 |
| 51 | MFI reversion · 1h | reversion | 59.60 | -40.40 | 574 | 32.6 | -37.40 | -5.79 | -39.22 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 59.34 | -40.66 | 323 | 12.7 | -40.34 | -8.60 | -44.77 | 304 |
| 53 | MACD cross · 1h | trend | 58.71 | -41.29 | 507 | 21.1 | -48.67 | -9.00 | -52.73 | 491 |
| 54 | Agent (ML meta-label) | meta | 54.85 | -45.15 | 2090 | 25.6 | -27.47 | -3.79 | -32.38 | 330 |
| 55 | CCI reversion · 1h | reversion | 54.47 | -45.53 | 489 | 39.7 | -49.37 | -7.69 | -54.35 | 492 |
| 56 | VWAP momentum · 1h | momentum | 52.73 | -47.27 | 1149 | 22.2 | -56.54 | -11.32 | -57.99 | 1155 |
| 57 | Bollinger reversion · 1h | reversion | 51.81 | -48.19 | 421 | 36.6 | -39.93 | -4.83 | -44.76 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.37 | -8.71 | -57.74 | 689 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.43 | -8.72 | -58.80 | 575 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.86 | -38.79 | -98.87 | 5271 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.02 | -29.48 | -82.46 | 1368 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.40 | -40.04 | -93.41 | 2347 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.09 | -27.88 | -89.25 | 1830 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.24 | -30.19 | -89.57 | 2166 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.21 | -24.77 | -87.21 | 1891 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.93 | -43.93 | -97.94 | 3323 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.30 | -43.46 | -96.30 | 3319 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.60 | -32.75 | -92.60 | 2098 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.32 | -30.80 | -80.73 | 1519 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -54.66 | -99.68 | 6145 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.97 | -32.75 | -91.98 | 2430 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.15 | -34.68 | -94.15 | 3102 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.24 | -99.78 | 5975 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.69 | -40.24 | -92.73 | 2181 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.34 | -17.90 | -49.49 | 644 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.35 | -21.30 | -76.50 | 1588 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.14 | -46.42 | -97.14 | 3179 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -56.67 | -99.04 | 5007 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.18 | -22.12 | -68.30 | 1193 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.87 | -39.26 | -93.87 | 2612 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.44 | -5.61 | -51.47 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.15 | -28.18 | -82.35 | 1611 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -63.62 | -99.71 | 6356 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.55 | -30.53 | -91.55 | 2445 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.60 | -20.43 | -83.70 | 1963 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.54 | -32.41 | -91.57 | 2114 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -46.92 | -98.09 | 3961 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.14 | -42.17 | -89.15 | 2156 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.39 | -27.18 | -66.39 | 771 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.52 | -22.58 | -70.20 | 1138 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.20 | -18.85 | -84.48 | 1804 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.91 | -47.47 | -97.92 | 4300 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -93.95 | -99.93 | 8145 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.05 | -5.90 | -53.25 | 289 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T09:00 | Parabolic SAR · 1h | buy | ETH-USD | 6.41 | — | entry |
| 2026-12-01T09:00 | Parabolic SAR · 1h | sell | DOGE-USD | 6.41 | 0.03 | exit signal |
| 2026-12-01T09:00 | MACD cross · 1h | buy | BTC-USD | 3.09 | — | entry |
| 2026-12-01T09:00 | MACD cross · 1h | sell | DOGE-USD | 3.25 | -0.02 | exit signal |
| 2026-12-01T07:00 | Heikin-Ashi · 1h | buy | ETH-USD | 6.24 | — | entry |
| 2026-12-01T07:00 | Heikin-Ashi · 1h | sell | SOL-USD | 6.99 | 0.06 | exit signal |
| 2026-12-01T06:25 | Squeeze breakout · 1h | sell | DOGE-USD | 20.15 | -0.13 | stop-loss |
| 2026-12-01T06:25 | Bollinger breakout · 1h | buy | ETH-USD | 6.05 | — | entry |
| 2026-12-01T06:25 | Bollinger breakout · 1h | sell | DOGE-USD | 6.05 | -0.01 | stop-loss |
| 2026-12-01T06:00 | Ichimoku · 1h | buy | BTC-USD | 6.80 | — | entry signal |
| 2026-12-01T06:00 | Ichimoku · 1h | sell | SOL-USD | 6.80 | 0.09 | rebalance down |
| 2026-12-01T05:55 | MFI reversion · 1h | sell | BTC-USD | 13.40 | -0.11 | target is flat |
| 2026-12-01T05:45 | MFI reversion · 1h | buy | BTC-USD | 13.50 | — | entry |
| 2026-12-01T05:40 | MFI reversion · 1h | sell | BTC-USD | 13.50 | -0.09 | target is flat |
| 2026-12-01T05:35 | MFI reversion · 1h | buy | BTC-USD | 13.60 | — | entry |
| 2026-12-01T05:30 | MFI reversion · 1h | sell | BTC-USD | 13.60 | -0.12 | target is flat |
| 2026-12-01T05:20 | MFI reversion · 1h | buy | BTC-USD | 13.72 | — | entry |
| 2026-12-01T05:15 | MFI reversion · 1h | sell | BTC-USD | 13.72 | -0.07 | target is flat |
| 2026-12-01T05:10 | MFI reversion · 1h | buy | BTC-USD | 13.79 | — | entry |
| 2026-12-01T04:55 | MFI reversion · 1h | sell | BTC-USD | 13.79 | -0.07 | target is flat |
| 2026-12-01T04:50 | MFI reversion · 1h | buy | BTC-USD | 13.86 | — | entry |
| 2026-12-01T04:45 | MFI reversion · 1h | sell | BTC-USD | 13.86 | -0.09 | target is flat |
| 2026-12-01T04:40 | MFI reversion · 1h | buy | BTC-USD | 13.95 | — | entry |
| 2026-12-01T04:25 | MFI reversion · 1h | sell | BTC-USD | 13.95 | -0.10 | target is flat |
| 2026-12-01T04:20 | MFI reversion · 1h | buy | BTC-USD | 14.05 | — | entry |
| 2026-12-01T04:15 | MFI reversion · 1h | sell | BTC-USD | 14.05 | -0.09 | target is flat |
| 2026-12-01T04:10 | MFI reversion · 1h | buy | BTC-USD | 14.14 | — | entry |
| 2026-12-01T04:00 | MFI reversion · 1h | sell | BTC-USD | 14.14 | -0.08 | target is flat |
| 2026-12-01T04:00 | Bollinger breakout · 1h | buy | BTC-USD | 3.57 | — | entry signal |
| 2026-12-01T04:00 | Bollinger breakout · 1h | sell | DOGE-USD | 3.57 | 0.06 | rebalance down |
| 2026-12-01T03:45 | MFI reversion · 1h | buy | BTC-USD | 14.22 | — | entry |
| 2026-12-01T03:40 | MFI reversion · 1h | sell | BTC-USD | 14.22 | -0.07 | target is flat |
| 2026-12-01T03:35 | MFI reversion · 1h | buy | BTC-USD | 14.30 | — | entry |
| 2026-12-01T03:25 | MFI reversion · 1h | sell | BTC-USD | 14.30 | -0.09 | target is flat |
| 2026-12-01T03:15 | MFI reversion · 1h | buy | BTC-USD | 14.38 | — | entry |
| 2026-12-01T03:11 | MFI reversion · 1h | sell | BTC-USD | 14.38 | -0.07 | target is flat |
| 2026-12-01T03:05 | MFI reversion · 1h | buy | BTC-USD | 14.46 | — | entry |
| 2026-12-01T03:00 | MFI reversion · 1h | sell | BTC-USD | 14.46 | -0.09 | target is flat |
| 2026-12-01T03:00 | CCI reversion · 1h | sell | XRP-USD | 7.80 | 0.03 | exit signal |
| 2026-12-01T03:00 | CCI reversion · 1h | sell | ETH-USD | 9.23 | 0.17 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 13:50:05.000102+00:00 -> 2026-12-01 14:00:05.000102+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
