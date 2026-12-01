# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T00:50:05.000113+00:00 · 79737 ticks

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
| Copy: Insider buying | 2026-11-30 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, HOOD 12%, BH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-30)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 21.96 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, AAPL 6.1, LABU 5.3, SQQQ 4.3, META 3.8, AMZN 3.2

### AI bees (Jev: typesafe/jev-1.13)

Today: 750 decisions in 150 calls, $0.0106 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T00:50 | 2 / 1 / 2 | cash |  |
| Breezy | 2026-12-01T00:50 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-01T00:50 | 0 / 5 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |
| CCI reversion | TNA | 2.36 | +5.31% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 25.72 | 3.80 | -5.42 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.54 | 15.54 | 0 | — | 14.64 | 4.85 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.56 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.76 | 4.76 | 0 | — | 6.11 | 1.68 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.54 | -0.46 | 232 | 32.3 | 1.91 | 0.68 | -6.92 | 212 |
| 8 | Copy: Insider buying | copy | 98.62 | -1.38 | 67 | 43.3 | 6.30 | 1.29 | -14.79 | 64 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.66 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.34 | -2.66 | 0 | — | -2.10 | -0.31 | -12.24 | 1 |
| 11 | Agent (rotation) | meta | 96.67 | -3.33 | 242 | 29.8 | 4.01 | 1.32 | -4.98 | 162 |
| 12 | Hold SPY | benchmark | 96.64 | -3.36 | 0 | — | -4.69 | -1.13 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 95.97 | -4.03 | 26 | 19.2 | -2.76 | -2.07 | -6.24 | 24 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.80 | -3.05 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.60 | -2.85 | -3.52 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.50 | -7.50 | 0 | — | -9.18 | -1.87 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.68 | -9.32 | 118 | 23.7 | -3.41 | -2.84 | -6.01 | 17 |
| 18 | Opening range 30m | breakout | 89.62 | -10.38 | 514 | 35.2 | -4.11 | -1.14 | -12.92 | 539 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.35 | -11.13 | 21 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.27 | -3.11 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.33 | -16.67 | 20 | 20.0 | -17.02 | -3.78 | -19.62 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.72 | -20.49 | 150 |
| 24 | Opening range 15m | breakout | 81.30 | -18.70 | 642 | 33.2 | -13.99 | -3.70 | -22.07 | 660 |
| 25 | Squeeze breakout · 1h | breakout | 81.08 | -18.92 | 87 | 18.4 | -16.42 | -6.20 | -17.44 | 69 |
| 26 | Max aggression: 5-day momentum | meta | 79.18 | -20.82 | 28 | 39.3 | -49.57 | -2.33 | -67.33 | 22 |
| 27 | Volume breakout · 1h | breakout | 77.29 | -22.71 | 185 | 30.8 | -19.57 | -8.82 | -20.16 | 63 |
| 28 | Parabolic SAR · 1h | trend | 77.20 | -22.80 | 224 | 27.2 | -28.69 | -6.97 | -30.61 | 186 |
| 29 | Agent (aggressive) | meta | 75.61 | -24.39 | 120 | 33.3 | -13.52 | -3.82 | -14.14 | 84 |
| 30 | Connors RSI(2) · 1h | reversion | 75.31 | -24.69 | 256 | 39.5 | -14.69 | -6.49 | -14.88 | 61 |
| 31 | Agent | meta | 74.57 | -25.43 | 264 | 35.2 | -25.99 | -5.79 | -26.57 | 192 |
| 32 | Keltner breakout · 1h | breakout | 73.95 | -26.05 | 147 | 23.8 | -23.32 | -5.77 | -25.08 | 142 |
| 33 | Donchian 55/20 · 1h | breakout | 73.55 | -26.45 | 93 | 12.9 | -27.57 | -7.23 | -28.48 | 74 |
| 34 | Ichimoku · 1h | trend | 73.40 | -26.60 | 121 | 14.9 | -26.18 | -6.39 | -27.70 | 96 |
| 35 | Daily: Momentum burst | daily | 72.46 | -27.54 | 31 | 16.1 | -30.89 | -4.14 | -35.32 | 25 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 72.46 | -27.54 | 3 | 0.0 | -20.26 | -2.30 | -33.66 | 1 |
| 37 | ADX DI cross · 1h | trend | 71.56 | -28.44 | 276 | 19.6 | -37.68 | -7.02 | -40.05 | 292 |
| 38 | Max aggression: 1-day momentum | meta | 71.51 | -28.49 | 35 | 28.6 | -51.69 | -3.04 | -63.62 | 36 |
| 39 | Hold BTC | benchmark | 69.02 | -30.98 | 3 | 0.0 | -29.04 | -5.11 | -36.10 | 1 |
| 40 | Supertrend · 1h | trend | 68.55 | -31.45 | 225 | 18.7 | -36.26 | -6.82 | -40.09 | 214 |
| 41 | Stochastic reversion · 1h | reversion | 68.11 | -31.89 | 435 | 40.5 | -29.88 | -2.98 | -41.91 | 416 |
| 42 | Bollinger breakout · 1h | breakout | 67.94 | -32.06 | 221 | 23.1 | -30.47 | -8.06 | -32.00 | 201 |
| 43 | OBV trend · 1h | momentum | 65.69 | -34.31 | 342 | 19.3 | -36.15 | -8.99 | -37.93 | 205 |
| 44 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 206 | 16.5 | -31.22 | -8.06 | -33.66 | 188 |
| 45 | RSI momentum · 1h | momentum | 64.50 | -35.49 | 208 | 15.4 | -39.32 | -8.39 | -40.94 | 193 |
| 46 | Donchian 20/10 · 1h | breakout | 63.62 | -36.38 | 188 | 17.0 | -35.95 | -7.69 | -39.81 | 197 |
| 47 | EMA 20/50 cross · 1h | trend | 63.49 | -36.51 | 138 | 9.4 | -35.30 | -9.96 | -36.46 | 115 |
| 48 | Triple EMA stack · 1h | trend | 63.36 | -36.64 | 181 | 14.9 | -38.19 | -9.44 | -39.18 | 153 |
| 49 | ROC + volume · 1h | momentum | 62.39 | -37.61 | 479 | 26.7 | -35.35 | -6.63 | -37.39 | 332 |
| 50 | Heikin-Ashi · 1h | trend | 62.28 | -37.72 | 591 | 23.2 | -43.02 | -8.04 | -45.75 | 613 |
| 51 | MFI reversion · 1h | reversion | 61.27 | -38.73 | 554 | 33.6 | -37.73 | -5.85 | -39.22 | 188 |
| 52 | EMA 9/21 cross · 1h | trend | 59.41 | -40.59 | 323 | 12.7 | -40.84 | -8.78 | -44.77 | 302 |
| 53 | MACD cross · 1h | trend | 58.83 | -41.17 | 506 | 21.1 | -48.69 | -9.00 | -52.91 | 495 |
| 54 | Agent (ML meta-label) | meta | 54.87 | -45.13 | 2090 | 25.6 | -26.08 | -3.43 | -31.72 | 293 |
| 55 | CCI reversion · 1h | reversion | 54.18 | -45.82 | 486 | 39.3 | -49.64 | -7.76 | -54.35 | 492 |
| 56 | VWAP momentum · 1h | momentum | 52.81 | -47.19 | 1149 | 22.2 | -56.44 | -11.27 | -57.99 | 1152 |
| 57 | Bollinger reversion · 1h | reversion | 51.83 | -48.17 | 421 | 36.6 | -39.88 | -4.82 | -44.76 | 429 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.80 | -8.86 | -57.57 | 680 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.70 | -8.80 | -58.80 | 578 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -39.04 | -98.89 | 5287 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.81 | -30.86 | -83.14 | 1381 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.43 | -39.94 | -93.53 | 2345 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.22 | -28.24 | -89.47 | 1834 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.40 | -30.66 | -89.77 | 2170 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.15 | -24.48 | -87.15 | 1884 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.95 | -43.70 | -97.98 | 3325 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.33 | -42.88 | -96.36 | 3294 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.67 | -32.18 | -92.67 | 2090 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.54 | -30.82 | -81.12 | 1519 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -54.35 | -99.69 | 6159 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.87 | -32.21 | -92.10 | 2424 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.93 | -34.07 | -93.94 | 3071 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -58.84 | -99.79 | 5984 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.83 | -40.26 | -92.90 | 2188 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.52 | -17.99 | -49.82 | 645 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.50 | -21.18 | -77.07 | 1592 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.13 | -45.61 | -97.15 | 3170 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -55.08 | -99.02 | 5011 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.45 | -22.24 | -68.79 | 1189 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.89 | -38.71 | -94.03 | 2610 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.44 | -5.61 | -51.47 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.10 | -28.18 | -82.71 | 1607 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -63.59 | -99.71 | 6367 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.61 | -30.73 | -91.65 | 2450 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.40 | -20.24 | -83.55 | 1960 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.56 | -32.35 | -91.59 | 2122 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.07 | -45.92 | -98.07 | 3962 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.26 | -41.17 | -89.35 | 2161 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.57 | -26.99 | -66.76 | 769 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.62 | -22.80 | -70.76 | 1136 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.33 | -18.98 | -84.53 | 1808 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.89 | -46.69 | -97.90 | 4300 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -86.83 | -99.93 | 8144 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.74 | -6.08 | -53.24 | 282 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T00:40 | MFI reversion · 1h | sell | BTC-USD | 12.22 | -0.05 | target is flat |
| 2026-12-01T00:30 | MFI reversion · 1h | buy | BTC-USD | 12.26 | — | entry |
| 2026-12-01T00:10 | MFI reversion · 1h | sell | BTC-USD | 12.22 | -0.06 | target is flat |
| 2026-12-01T00:05 | MFI reversion · 1h | buy | BTC-USD | 12.28 | — | entry |
| 2026-12-01T00:00 | CCI reversion · 1h | buy | XRP-USD | 7.76 | — | entry |
| 2026-12-01T00:00 | CCI reversion · 1h | sell | SOL-USD | 9.23 | 0.14 | exit signal |
| 2026-12-01T00:00 | Stochastic reversion · 1h | sell | XRP-USD | 13.76 | 0.09 | exit signal |
| 2026-12-01T00:00 | Stochastic reversion · 1h | sell | BTC-USD | 13.71 | 0.06 | exit signal |
| 2026-12-01T00:00 | Squeeze breakout · 1h | buy | SOL-USD | 20.32 | — | entry signal |
| 2026-12-01T00:00 | OBV trend · 1h | buy | SOL-USD | 3.90 | — | entry signal |
| 2026-12-01T00:00 | OBV trend · 1h | sell | DOGE-USD | 3.90 | 0.11 | rebalance down |
| 2026-12-01T00:00 | Heikin-Ashi · 1h | buy | BTC-USD | 4.39 | — | entry signal |
| 2026-12-01T00:00 | ADX DI cross · 1h | buy | BTC-USD | 6.51 | — | entry signal |
| 2026-12-01T00:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 1.10 | — | entry signal |
| 2026-11-30T23:55 | Stochastic reversion · 1h | sell | ETH-USD | 13.57 | -0.10 | target is flat |
| 2026-11-30T23:50 | MFI reversion · 1h | sell | BTC-USD | 15.11 | -0.05 | target is flat |
| 2026-11-30T23:50 | Stochastic reversion · 1h | buy | ETH-USD | 13.67 | — | entry |
| 2026-11-30T23:30 | MFI reversion · 1h | buy | BTC-USD | 15.16 | — | entry |
| 2026-11-30T23:30 | Stochastic reversion · 1h | sell | ETH-USD | 13.59 | -0.09 | target is flat |
| 2026-11-30T23:25 | Stochastic reversion · 1h | buy | ETH-USD | 13.68 | — | entry |
| 2026-11-30T23:20 | MFI reversion · 1h | sell | BTC-USD | 12.30 | 0.01 | target is flat |
| 2026-11-30T23:20 | Stochastic reversion · 1h | sell | ETH-USD | 13.62 | -0.08 | target is flat |
| 2026-11-30T23:15 | Stochastic reversion · 1h | buy | ETH-USD | 13.70 | — | entry |
| 2026-11-30T23:00 | MFI reversion · 1h | buy | BTC-USD | 12.29 | — | entry |
| 2026-11-30T23:00 | Stochastic reversion · 1h | sell | ETH-USD | 10.44 | 0.09 | exit signal |
| 2026-11-30T23:00 | VWAP reversion · 1h | sell | BTC-USD | 20.79 | 0.24 | exit signal |
| 2026-11-30T23:00 | Bollinger reversion · 1h | sell | XRP-USD | 13.00 | 0.07 | exit signal |
| 2026-11-30T23:00 | Bollinger reversion · 1h | sell | BTC-USD | 13.03 | 0.15 | exit signal |
| 2026-11-30T23:00 | Bollinger breakout · 1h | buy | DOGE-USD | 9.58 | — | entry signal |
| 2026-11-30T23:00 | Heikin-Ashi · 1h | buy | SOL-USD | 6.92 | — | entry signal |
| 2026-11-30T23:00 | Ichimoku · 1h | buy | SOL-USD | 17.06 | — | entry signal |
| 2026-11-30T23:00 | MACD cross · 1h | buy | DOGE-USD | 3.27 | — | entry signal |
| 2026-11-30T22:55 | MFI reversion · 1h | sell | BTC-USD | 12.25 | -0.04 | target is flat |
| 2026-11-30T22:50 | MFI reversion · 1h | buy | BTC-USD | 12.30 | — | entry |
| 2026-11-30T22:45 | MFI reversion · 1h | sell | BTC-USD | 12.25 | -0.06 | target is flat |
| 2026-11-30T22:40 | MFI reversion · 1h | buy | BTC-USD | 12.31 | — | entry |
| 2026-11-30T22:30 | MFI reversion · 1h | sell | BTC-USD | 12.23 | -0.09 | target is flat |
| 2026-11-30T22:25 | MFI reversion · 1h | buy | BTC-USD | 12.33 | — | entry |
| 2026-11-30T22:15 | MFI reversion · 1h | sell | BTC-USD | 12.31 | -0.02 | target is flat |
| 2026-11-30T21:55 | MFI reversion · 1h | buy | BTC-USD | 12.33 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 00:50:05.000113+00:00 -> 2026-12-01 01:00:05.000113+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
