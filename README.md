# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T17:47:05.000134+00:00 · 80585 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.03 (-23.97%)

Closed trades 266, win rate 35.7%, fees £7.16, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 30.43 | +0.60 |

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

Today: 25140 decisions in 2694 calls, $0.3186 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T17:47 | 6 / 18 / 6 | TECL 14%, SOXL 14% |  |
| Breezy | 2026-12-01T17:47 | 0 / 29 / 1 | cash |  |
| Boozy | 2026-12-01T17:47 | 7 / 22 / 1 | COIN 64% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |
| VWAP momentum | LABU | 2.36 | +14.45% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 22.44 | 3.35 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.04 | 16.05 | 0 | — | 15.08 | 5.19 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.50 | 4.50 | 0 | — | 4.31 | 1.49 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 101.97 | 1.97 | 67 | 43.3 | 8.80 | 1.43 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 99.23 | -0.77 | 0 | — | -0.39 | 0.06 | -12.24 | 1 |
| 9 | Gap and go | momentum | 98.85 | -1.15 | 245 | 31.0 | 1.14 | 0.45 | -6.92 | 230 |
| 10 | Hold SPY | benchmark | 97.70 | -2.31 | 0 | — | -3.65 | -0.71 | -11.71 | 1 |
| 11 | Agent (rotation) | meta | 97.53 | -2.47 | 247 | 30.0 | 4.13 | 1.39 | -4.98 | 181 |
| 12 | Three white soldiers · 1h | momentum | 97.06 | -2.94 | 26 | 19.2 | -1.83 | -1.27 | -6.39 | 25 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.99 | -2.90 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.54 | -5.46 | 180 | 32.8 | -2.27 | -2.38 | -4.38 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.94 | -7.06 | 0 | — | -8.24 | -1.67 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.75 | -9.25 | 120 | 24.2 | -3.32 | -2.79 | -6.01 | 20 |
| 18 | Opening range 30m | breakout | 90.16 | -9.84 | 515 | 35.1 | -2.66 | -0.70 | -12.40 | 544 |
| 19 | Max aggression: 5-day momentum | meta | 89.95 | -10.05 | 28 | 39.3 | -44.30 | -1.81 | -67.33 | 22 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.78 | -2.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.61 | -16.39 | 21 | 19.0 | -15.54 | -3.32 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.56 | -0.72 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.74 | -20.49 | 150 |
| 25 | Opening range 15m | breakout | 81.49 | -18.52 | 651 | 32.7 | -13.38 | -3.56 | -21.36 | 680 |
| 26 | Squeeze breakout · 1h | breakout | 81.35 | -18.65 | 88 | 18.2 | -16.05 | -6.04 | -17.03 | 65 |
| 27 | Volume breakout · 1h | breakout | 79.06 | -20.94 | 194 | 33.0 | -17.68 | -7.31 | -20.24 | 67 |
| 28 | Parabolic SAR · 1h | trend | 78.88 | -21.12 | 230 | 28.7 | -24.91 | -5.82 | -28.39 | 179 |
| 29 | Agent (aggressive) | meta | 77.75 | -22.25 | 122 | 34.4 | -10.91 | -2.87 | -13.76 | 85 |
| 30 | Agent | meta | 76.03 | -23.97 | 266 | 35.7 | -24.91 | -5.48 | -26.60 | 194 |
| 31 | Max aggression: 1-day momentum | meta | 76.02 | -23.98 | 36 | 30.6 | -50.23 | -2.88 | -63.62 | 36 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 75.82 | -24.18 | 3 | 0.0 | -16.73 | -1.70 | -33.66 | 1 |
| 33 | Keltner breakout · 1h | breakout | 75.69 | -24.31 | 148 | 23.6 | -23.35 | -5.86 | -26.40 | 157 |
| 34 | Connors RSI(2) · 1h | reversion | 75.40 | -24.60 | 256 | 39.5 | -15.24 | -6.88 | -15.41 | 64 |
| 35 | Donchian 55/20 · 1h | breakout | 74.82 | -25.18 | 98 | 12.2 | -26.26 | -6.77 | -28.12 | 78 |
| 36 | ADX DI cross · 1h | trend | 74.72 | -25.28 | 276 | 19.6 | -35.09 | -6.22 | -40.81 | 289 |
| 37 | Ichimoku · 1h | trend | 74.28 | -25.72 | 121 | 14.9 | -24.97 | -6.04 | -27.08 | 98 |
| 38 | Daily: Momentum burst | daily | 73.14 | -26.86 | 31 | 16.1 | -30.33 | -4.07 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 70.99 | -29.01 | 225 | 18.7 | -36.93 | -6.59 | -42.77 | 223 |
| 40 | Hold BTC | benchmark | 70.65 | -29.35 | 3 | 0.0 | -27.83 | -4.74 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.42 | -30.58 | 224 | 23.2 | -30.19 | -7.89 | -32.87 | 207 |
| 42 | MACD zero-line · 1h | trend | 67.47 | -32.53 | 206 | 16.5 | -29.36 | -7.31 | -33.29 | 192 |
| 43 | Stochastic reversion · 1h | reversion | 67.07 | -32.93 | 436 | 40.4 | -33.11 | -3.46 | -42.35 | 415 |
| 44 | OBV trend · 1h | momentum | 67.00 | -33.00 | 342 | 19.3 | -34.86 | -8.53 | -37.05 | 205 |
| 45 | RSI momentum · 1h | momentum | 66.05 | -33.95 | 209 | 15.3 | -36.49 | -7.50 | -39.45 | 193 |
| 46 | Donchian 20/10 · 1h | breakout | 65.19 | -34.81 | 189 | 16.9 | -34.67 | -7.21 | -40.04 | 203 |
| 47 | EMA 20/50 cross · 1h | trend | 64.75 | -35.25 | 138 | 9.4 | -33.11 | -9.10 | -35.17 | 118 |
| 48 | Triple EMA stack · 1h | trend | 64.65 | -35.34 | 182 | 14.8 | -36.38 | -8.86 | -38.40 | 154 |
| 49 | ROC + volume · 1h | momentum | 64.15 | -35.85 | 483 | 26.5 | -34.97 | -6.46 | -38.65 | 335 |
| 50 | MFI reversion · 1h | reversion | 63.51 | -36.49 | 574 | 32.6 | -33.43 | -4.70 | -39.07 | 189 |
| 51 | Heikin-Ashi · 1h | trend | 63.49 | -36.51 | 595 | 23.5 | -40.65 | -7.41 | -45.50 | 615 |
| 52 | EMA 9/21 cross · 1h | trend | 61.54 | -38.46 | 323 | 12.7 | -40.11 | -8.22 | -45.91 | 301 |
| 53 | MACD cross · 1h | trend | 60.92 | -39.08 | 512 | 21.1 | -48.99 | -8.69 | -54.28 | 494 |
| 54 | Agent (ML meta-label) | meta | 56.10 | -43.90 | 2104 | 25.9 | -29.40 | -4.39 | -33.17 | 300 |
| 55 | CCI reversion · 1h | reversion | 55.47 | -44.53 | 492 | 39.8 | -45.86 | -7.04 | -52.53 | 490 |
| 56 | VWAP momentum · 1h | momentum | 53.47 | -46.53 | 1166 | 22.7 | -55.92 | -11.31 | -57.29 | 1168 |
| 57 | Bollinger reversion · 1h | reversion | 52.92 | -47.08 | 422 | 36.7 | -38.90 | -4.66 | -44.99 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.52 | -9.22 | -57.63 | 685 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.47 | -8.52 | -58.63 | 574 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -40.07 | -98.91 | 5300 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.52 | -29.15 | -82.14 | 1364 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.01 | -39.66 | -93.12 | 2338 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.10 | -28.37 | -89.19 | 1839 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.01 | -30.18 | -89.41 | 2177 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.02 | -25.04 | -87.33 | 1885 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -44.35 | -97.90 | 3311 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.15 | -43.13 | -96.21 | 3287 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.81 | -34.20 | -92.83 | 2115 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.74 | -29.44 | -80.62 | 1528 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -56.90 | -99.67 | 6105 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.83 | -32.64 | -91.95 | 2431 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.04 | -35.49 | -94.06 | 3102 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.22 | -99.78 | 5956 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.47 | -39.82 | -92.55 | 2167 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.21 | -17.88 | -49.43 | 644 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.58 | -22.12 | -76.86 | 1606 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.12 | -48.07 | -97.14 | 3190 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -59.20 | -99.04 | 5003 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.32 | -21.34 | -68.04 | 1193 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.86 | -39.85 | -93.87 | 2614 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.89 | -5.32 | -51.42 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.19 | -28.71 | -82.46 | 1634 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -68.09 | -99.71 | 6343 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.43 | -31.33 | -91.43 | 2434 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.76 | -20.83 | -83.79 | 1955 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.67 | -33.41 | -91.68 | 2112 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.06 | -47.66 | -98.09 | 3945 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.25 | -43.11 | -89.26 | 2146 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.01 | -28.27 | -67.01 | 784 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.34 | -22.85 | -69.87 | 1154 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.27 | -19.12 | -84.39 | 1802 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.92 | -49.58 | -97.94 | 4289 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -99.39 | -99.93 | 8141 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.80 | -5.99 | -53.46 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T17:30 | Agent (ML meta-label) | sell | UPRO | 14.01 | 0.02 | selected signal exited |
| 2026-12-01T17:30 | Agent (ML meta-label) | sell | TQQQ | 14.03 | 0.01 | selected signal exited |
| 2026-12-01T17:30 | Agent (ML meta-label) | sell | SOXL | 14.10 | 0.11 | selected signal exited |
| 2026-12-01T17:25 | Agent (ML meta-label) | buy | TQQQ | 14.01 | — | entry |
| 2026-12-01T17:21 | Agent | buy | LABU | 15.04 | — | rebalance up |
| 2026-12-01T17:21 | Volume breakout · 1h | buy | TQQQ | 9.84 | — | entry |
| 2026-12-01T17:21 | Volume breakout · 1h | buy | NVDA | 9.86 | — | entry |
| 2026-12-01T17:21 | Volume breakout · 1h | buy | AMD | 9.86 | — | entry |
| 2026-12-01T17:21 | Volume breakout · 1h | sell | TSLA | 5.91 | 0.19 | rebalance down |
| 2026-12-01T17:21 | Volume breakout · 1h | sell | SOXL | 5.84 | -0.04 | rebalance down |
| 2026-12-01T17:21 | Volume breakout · 1h | sell | QQQ | 5.92 | -0.01 | rebalance down |
| 2026-12-01T17:21 | Volume breakout · 1h | sell | PLTR | 5.94 | 0.02 | rebalance down |
| 2026-12-01T17:21 | Volume breakout · 1h | sell | COIN | 5.95 | -0.01 | rebalance down |
| 2026-12-01T17:15 | Agent (ML meta-label) | buy | UPRO | 13.99 | — | entry |
| 2026-12-01T17:15 | Agent (ML meta-label) | buy | SOXL | 13.99 | — | entry |
| 2026-12-01T17:05 | Agent (ML meta-label) | sell | UPRO | 13.94 | -0.06 | selected signal exited |
| 2026-12-01T17:00 | Connors RSI(2) · 1h | buy | ETH-USD | 18.84 | — | entry signal |
| 2026-12-01T17:00 | VWAP momentum · 1h | buy | TQQQ | 1.80 | — | entry |
| 2026-12-01T17:00 | VWAP momentum · 1h | buy | TNA | 3.34 | — | entry |
| 2026-12-01T17:00 | VWAP momentum · 1h | buy | META | 3.34 | — | entry |
| 2026-12-01T17:00 | VWAP momentum · 1h | sell | XRP-USD | 3.23 | -0.03 | exit signal |
| 2026-12-01T17:00 | VWAP momentum · 1h | sell | ETH-USD | 5.24 | -0.07 | exit signal |
| 2026-12-01T17:00 | MACD cross · 1h | buy | LABU | 1.61 | — | entry |
| 2026-12-01T17:00 | MACD cross · 1h | buy | ETHU | 3.04 | — | entry |
| 2026-12-01T17:00 | MACD cross · 1h | sell | XRP-USD | 1.29 | -0.00 | exit signal |
| 2026-12-01T17:00 | MACD cross · 1h | sell | ETH-USD | 3.11 | -0.04 | exit signal |
| 2026-12-01T16:55 | Agent (ML meta-label) | buy | UPRO | 14.00 | — | entry |
| 2026-12-01T16:51 | Volume breakout · 1h | buy | TSLA | 4.50 | — | rebalance up |
| 2026-12-01T16:51 | Volume breakout · 1h | buy | SOXL | 15.81 | — | entry |
| 2026-12-01T16:51 | Volume breakout · 1h | buy | QQQ | 4.52 | — | rebalance up |
| 2026-12-01T16:51 | Volume breakout · 1h | buy | PLTR | 4.55 | — | rebalance up |
| 2026-12-01T16:51 | Volume breakout · 1h | buy | COIN | 4.49 | — | rebalance up |
| 2026-12-01T16:51 | Volume breakout · 1h | sell | TQQQ | 11.31 | 0.06 | target is flat |
| 2026-12-01T16:51 | Volume breakout · 1h | sell | NVDA | 11.24 | -0.03 | target is flat |
| 2026-12-01T16:51 | Volume breakout · 1h | sell | AMD | 11.33 | 0.06 | target is flat |
| 2026-12-01T16:40 | Keltner breakout · 1h | buy | COIN | 2.32 | — | entry |
| 2026-12-01T16:40 | Keltner breakout · 1h | buy | AMD | 5.03 | — | entry |
| 2026-12-01T16:40 | Keltner breakout · 1h | sell | ETH-USD | 7.35 | -0.10 | stop-loss |
| 2026-12-01T16:40 | Bollinger breakout · 1h | sell | ETH-USD | 6.00 | -0.05 | stop-loss |
| 2026-12-01T16:35 | CCI reversion · 1h | sell | MSFT | 13.82 | -0.39 | stop-loss |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 17:47:05.000134+00:00 -> 2026-12-01 17:57:05.000134+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
