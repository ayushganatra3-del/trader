# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T17:15:05.000150+00:00 · 111797 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.67 (-23.33%)

Closed trades 371, win rate 40.4%, fees £9.15, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.33 | -0.03 |
| SOXL | 15.27 | -0.09 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, PRLD 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-23)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 21.07 · VIX 15.68 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.2, PLTR 5.9, QQQ 5.6, META 5.2, AMD 4.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 27591 decisions in 3066 calls, $0.3505 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T17:15 | 3 / 14 / 13 | cash |  |
| Breezy | 2026-12-24T17:15 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-24T17:15 | 4 / 23 / 3 | BITX 69% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.82 | +18.38% | 14 |
| CCI reversion | AMZN | 2.71 | +2.19% | 10 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.45 | 20.45 | 0 | — | 8.33 | 2.69 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 1.19 | 0.37 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.02 | 4.02 | 315 | 36.5 | 13.88 | 3.91 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.35 | 3.35 | 91 | 45.1 | 17.93 | 2.42 | -13.58 | 70 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.78 | -0.40 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.23 | 2.23 | 0 | — | 0.89 | 0.32 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.39 | 0.39 | 39 | 28.2 | 4.70 | 1.21 | -3.67 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.55 | -0.45 | 0 | — | -2.84 | -0.49 | -10.89 | 1 |
| 12 | Agent (rotation) | meta | 97.04 | -2.96 | 401 | 36.4 | -1.33 | -0.24 | -9.40 | 251 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 96.99 | -3.01 | 249 | 35.7 | -4.49 | -3.65 | -7.14 | 39 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.47 | -4.53 | 62 | 27.4 | -8.40 | -0.98 | -27.00 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.42 | -4.58 | 0 | — | -5.12 | -0.87 | -14.03 | 1 |
| 16 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 17 | Squeeze breakout · 1h | breakout | 87.72 | -12.28 | 110 | 24.5 | -2.72 | -0.63 | -12.40 | 63 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 20 | Opening range 30m | breakout | 84.71 | -15.29 | 680 | 36.5 | -6.27 | -1.73 | -10.29 | 503 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.47 | -18.53 | 174 | 42.0 | -3.71 | -1.08 | -9.33 | 90 |
| 23 | Trend pullback · 1h | trend | 80.75 | -19.25 | 158 | 22.2 | -11.47 | -4.20 | -14.07 | 43 |
| 24 | Daily: Bullish score | daily | 80.60 | -19.40 | 28 | 21.4 | -9.62 | -2.46 | -15.17 | 18 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 80.17 | -19.83 | 3 | 0.0 | -5.43 | -0.35 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 76.88 | -23.12 | 305 | 29.5 | -25.12 | -4.10 | -33.13 | 205 |
| 27 | Agent | meta | 76.67 | -23.33 | 371 | 40.4 | -15.92 | -3.31 | -20.89 | 203 |
| 28 | Opening range 15m | breakout | 73.94 | -26.06 | 881 | 34.3 | -15.32 | -4.07 | -18.78 | 653 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -21.54 | -3.80 | -22.82 | 124 |
| 30 | Keltner breakout · 1h | breakout | 71.95 | -28.05 | 212 | 28.8 | -25.63 | -5.52 | -30.29 | 168 |
| 31 | Volume breakout · 1h | breakout | 71.84 | -28.16 | 279 | 35.1 | -16.34 | -6.38 | -16.67 | 70 |
| 32 | ADX DI cross · 1h | trend | 70.83 | -29.17 | 372 | 21.8 | -29.62 | -4.50 | -36.04 | 303 |
| 33 | Bollinger breakout · 1h | breakout | 70.20 | -29.80 | 296 | 29.1 | -22.25 | -4.19 | -32.17 | 205 |
| 34 | Ichimoku · 1h | trend | 70.11 | -29.89 | 150 | 16.0 | -20.52 | -4.65 | -23.96 | 102 |
| 35 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.21 | -6.77 | -15.43 | 95 |
| 36 | Daily: Momentum burst | daily | 69.39 | -30.61 | 51 | 31.4 | -30.02 | -3.60 | -37.58 | 34 |
| 37 | Donchian 55/20 · 1h | breakout | 68.29 | -31.71 | 133 | 13.5 | -25.28 | -6.09 | -27.56 | 95 |
| 38 | Max aggression: 1-day momentum | meta | 67.30 | -32.70 | 49 | 30.6 | -18.18 | -0.20 | -55.29 | 35 |
| 39 | Supertrend · 1h | trend | 67.21 | -32.79 | 298 | 24.8 | -27.87 | -4.37 | -33.90 | 210 |
| 40 | RSI momentum · 1h | momentum | 66.38 | -33.62 | 270 | 18.9 | -27.10 | -4.76 | -34.58 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.54 | -34.46 | 259 | 23.6 | -24.88 | -4.58 | -32.18 | 186 |
| 42 | MACD zero-line · 1h | trend | 65.14 | -34.87 | 276 | 27.2 | -24.06 | -4.72 | -28.36 | 173 |
| 43 | Max aggression: 5-day momentum | meta | 64.36 | -35.64 | 38 | 34.2 | -51.58 | -1.70 | -67.08 | 24 |
| 44 | Hold BTC | benchmark | 63.85 | -36.16 | 7 | 14.3 | -39.16 | -3.79 | -49.74 | 1 |
| 45 | Stochastic reversion · 1h | reversion | 63.04 | -36.96 | 633 | 39.7 | -33.56 | -3.19 | -40.30 | 435 |
| 46 | EMA 20/50 cross · 1h | trend | 62.01 | -37.99 | 185 | 10.8 | -24.21 | -4.97 | -28.55 | 117 |
| 47 | Heikin-Ashi · 1h | trend | 61.54 | -38.45 | 793 | 26.0 | -34.69 | -5.11 | -39.65 | 613 |
| 48 | ROC + volume · 1h | momentum | 61.34 | -38.66 | 645 | 29.8 | -30.77 | -4.54 | -40.31 | 337 |
| 49 | Triple EMA stack · 1h | trend | 58.71 | -41.29 | 251 | 15.1 | -27.71 | -5.23 | -32.16 | 165 |
| 50 | EMA 9/21 cross · 1h | trend | 57.82 | -42.18 | 407 | 15.2 | -26.86 | -4.53 | -34.11 | 276 |
| 51 | OBV trend · 1h | momentum | 56.08 | -43.92 | 481 | 20.6 | -38.48 | -7.82 | -40.77 | 227 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.79 | -7.80 | -60.20 | 636 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.85 | -8.37 | -57.12 | 589 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -33.58 | -98.89 | 5392 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.92 | -24.11 | -83.49 | 1340 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -91.83 | -35.99 | -91.89 | 2244 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.76 | -23.21 | -89.03 | 1804 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.32 | -26.95 | -88.39 | 2152 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.79 | -22.63 | -82.84 | 1768 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.24 | -36.58 | -97.27 | 3221 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.54 | -38.55 | -95.54 | 3244 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.90 | -31.99 | -91.96 | 2263 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.08 | -26.95 | -77.13 | 1482 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -49.01 | -99.71 | 5993 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -45.49 | -5.93 | -52.92 | 487 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.43 | -26.52 | -90.49 | 2388 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.41 | -33.54 | -93.42 | 2965 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.73 | -53.45 | -99.73 | 5720 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.64 | -32.70 | -91.64 | 2083 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.01 | -23.44 | -54.01 | 668 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.80 | -24.09 | -84.09 | 1923 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.49 | -9.35 | -60.58 | 1135 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.95 | -43.39 | -95.95 | 3085 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.58 | -2.89 | -31.01 | 200 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.24 | -5.31 | -48.49 | 476 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.24 | -99.15 | 4895 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.54 | -18.62 | -67.74 | 1239 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.18 | -33.91 | -93.18 | 2643 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.96 | -3.67 | -40.87 | 414 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.64 | -3.80 | -42.55 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.25 | -26.68 | -81.47 | 1599 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -54.47 | -99.72 | 6156 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.38 | -27.75 | -92.42 | 2387 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.18 | -22.13 | -86.23 | 1898 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.54 | -27.77 | -91.60 | 2071 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -44.89 | -98.34 | 3894 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.69 | -39.44 | -90.72 | 2239 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.59 | -23.07 | -65.28 | 844 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.01 | -15.45 | -63.48 | 1092 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.58 | -16.46 | -86.68 | 1801 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -43.36 | -98.23 | 4244 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -99.97 | -99.90 | 7831 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.17 | -4.04 | -41.91 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.41 | -4.90 | -43.96 | 252 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-24T17:05 | Agent (aggressive) | buy | SOXL | 40.89 | — | following CCI reversion |
| 2026-12-24T17:05 | Agent | buy | SOXL | 15.36 | — | following CCI reversion |
| 2026-12-24T16:55 | Agent (aggressive) | buy | AMZN | 40.90 | — | following CCI reversion |
| 2026-12-24T16:55 | Agent | buy | AMZN | 15.36 | — | following CCI reversion |
| 2026-12-24T16:30 | Agent (rotation) | buy | GOOGL | 5.39 | — | entry |
| 2026-12-24T16:30 | Three white soldiers · 1h | buy | NVDA | 25.14 | — | entry signal |
| 2026-12-24T16:30 | Squeeze breakout · 1h | buy | GOOGL | 14.17 | — | entry signal |
| 2026-12-24T16:30 | Squeeze breakout · 1h | sell | SOL-USD | 7.07 | 0.10 | rebalance down |
| 2026-12-24T16:30 | Squeeze breakout · 1h | sell | ETH-USD | 7.09 | 0.10 | rebalance down |
| 2026-12-24T16:30 | Heikin-Ashi · 1h | buy | AMD | 1.58 | — | entry |
| 2026-12-24T16:30 | Heikin-Ashi · 1h | buy | AAPL | 2.68 | — | entry signal |
| 2026-12-24T16:30 | Heikin-Ashi · 1h | sell | TSLA | 4.26 | -0.01 | exit signal |
| 2026-12-24T16:20 | Day trade: Stocks in Play ORB | sell | SOXL | 24.27 | 0.10 | target is flat |
| 2026-12-24T16:20 | ROC + volume · 1h | buy | AAPL | 2.46 | — | entry |
| 2026-12-24T16:20 | ROC + volume · 1h | sell | MSFT | 2.56 | -0.00 | target is flat |
| 2026-12-24T15:30 | Agent (rotation) | buy | MSTR | 6.47 | — | entry |
| 2026-12-24T15:30 | Stochastic reversion · 1h | sell | MSFT | 15.69 | -0.01 | exit signal |
| 2026-12-24T15:30 | Stochastic reversion · 1h | sell | LABU | 15.98 | 0.30 | exit signal |
| 2026-12-24T15:30 | Volume breakout · 1h | buy | TQQQ | 10.21 | — | entry signal |
| 2026-12-24T15:30 | Volume breakout · 1h | buy | MSTR | 10.26 | — | entry signal |
| 2026-12-24T15:30 | Volume breakout · 1h | buy | ETHU | 10.26 | — | entry signal |
| 2026-12-24T15:30 | Volume breakout · 1h | buy | COIN | 10.26 | — | entry signal |
| 2026-12-24T15:30 | Volume breakout · 1h | buy | BITX | 10.26 | — | entry signal |
| 2026-12-24T15:30 | Volume breakout · 1h | sell | XRP-USD | 7.75 | 0.04 | rebalance down |
| 2026-12-24T15:30 | Volume breakout · 1h | sell | BTC-USD | 7.72 | 0.02 | rebalance down |
| 2026-12-24T15:30 | Squeeze breakout · 1h | buy | MSTR | 9.06 | — | entry signal |
| 2026-12-24T15:30 | Squeeze breakout · 1h | sell | XRP-USD | 4.62 | 0.17 | rebalance down |
| 2026-12-24T15:30 | Squeeze breakout · 1h | sell | BTC-USD | 4.45 | 0.12 | rebalance down |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | TQQQ | 4.17 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | TNA | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | SOL-USD | 4.24 | — | entry |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | QQQ | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | NVDA | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | MSTR | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | IWM | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | ETHU | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | COIN | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | buy | BITX | 4.24 | — | entry signal |
| 2026-12-24T15:30 | Keltner breakout · 1h | sell | XRP-USD | 6.26 | 0.18 | rebalance down |
| 2026-12-24T15:30 | Keltner breakout · 1h | sell | MSFT | 5.93 | 0.08 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
