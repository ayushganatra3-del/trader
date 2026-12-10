# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T14:50:05.000151+00:00 · 91707 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.93 (-25.07%)

Closed trades 317, win rate 37.5%, fees £8.10, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 14.98 | -0.01 |
| SQQQ | 14.98 | -0.01 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-10 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, TEAM 12%, HOOD 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-09)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 28.87 · VIX 20.73 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.7, LABU 5.2, AAPL 4.4, SQQQ 4.2, META 4.1, AMZN 3.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 14730 decisions in 2637 calls, $0.2019 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T14:50 | 0 / 17 / 13 | cash |  |
| Breezy | 2026-12-10T14:50 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-10T14:50 | 6 / 23 / 1 | COIN 53% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.33 | +5.13% | 14 |
| Stochastic reversion | AMZN | 2.27 | +1.11% | 13 |
| Stochastic reversion | LABU | 2.24 | +11.27% | 13 |
| Z-score reversion | PLTR | 2.24 | +2.24% | 5 |
| Stochastic reversion | PLTR | 2.10 | +3.94% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.38 | 15.38 | 0 | — | 10.78 | 3.62 | -4.89 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 114.65 | 14.65 | 33 | 57.6 | 15.99 | 2.46 | -10.97 | 28 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.70 | 4.70 | 0 | — | 5.19 | 1.22 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.62 | 2.79 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.16 | -1.84 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Copy: Insider buying | copy | 95.83 | -4.17 | 77 | 48.1 | 3.14 | 0.68 | -13.09 | 71 |
| 11 | Hold SPY | benchmark | 95.65 | -4.35 | 0 | — | -7.14 | -1.82 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.80 | -4.73 | -6.01 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.72 | -6.28 | 52 | 25.0 | -7.09 | -0.86 | -22.23 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 92.67 | -7.33 | 207 | 32.4 | -6.23 | -7.76 | -6.63 | 45 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.62 | -8.38 | 0 | — | -11.26 | -2.32 | -16.24 | 1 |
| 16 | Agent (rotation) | meta | 90.89 | -9.11 | 325 | 32.9 | -2.33 | -0.55 | -8.52 | 233 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.45 | -12.55 | 130 | 22.3 | -4.69 | -3.64 | -7.16 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.55 | -4.68 | -17.19 | 1 |
| 20 | Opening range 30m | breakout | 85.57 | -14.43 | 577 | 35.0 | -3.98 | -1.05 | -10.11 | 489 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -13.88 | -5.00 | -14.50 | 57 |
| 23 | Daily: Bullish score | daily | 81.08 | -18.92 | 26 | 23.1 | -16.26 | -4.17 | -18.05 | 18 |
| 24 | Agent (aggressive) | meta | 79.08 | -20.92 | 145 | 38.6 | -5.12 | -1.38 | -11.99 | 95 |
| 25 | VWAP reversion · 1h | reversion | 76.75 | -23.25 | 213 | 40.4 | -21.92 | -3.87 | -25.19 | 153 |
| 26 | Opening range 15m | breakout | 75.90 | -24.10 | 754 | 32.9 | -16.07 | -4.21 | -17.19 | 654 |
| 27 | Agent | meta | 74.93 | -25.07 | 317 | 37.5 | -23.46 | -4.99 | -25.00 | 228 |
| 28 | Max aggression: 5-day momentum | meta | 74.70 | -25.30 | 31 | 38.7 | -57.18 | -2.61 | -67.33 | 22 |
| 29 | Connors RSI(2) · 1h | reversion | 73.06 | -26.94 | 278 | 39.6 | -16.76 | -6.78 | -18.01 | 72 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 72.80 | -27.20 | 3 | 0.0 | -20.22 | -2.29 | -30.16 | 1 |
| 31 | Parabolic SAR · 1h | trend | 72.66 | -27.34 | 272 | 30.1 | -27.89 | -5.91 | -28.43 | 190 |
| 32 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -19.85 | -8.56 | -20.26 | 57 |
| 33 | ADX DI cross · 1h | trend | 69.60 | -30.40 | 325 | 21.2 | -39.05 | -6.83 | -39.09 | 306 |
| 34 | Ichimoku · 1h | trend | 69.59 | -30.41 | 140 | 15.0 | -27.07 | -6.63 | -27.45 | 96 |
| 35 | Keltner breakout · 1h | breakout | 69.27 | -30.73 | 177 | 24.9 | -29.46 | -6.68 | -29.51 | 144 |
| 36 | Donchian 55/20 · 1h | breakout | 68.74 | -31.26 | 115 | 13.0 | -32.96 | -8.10 | -33.15 | 79 |
| 37 | Daily: Momentum burst | daily | 68.43 | -31.57 | 36 | 16.7 | -33.28 | -4.40 | -34.95 | 31 |
| 38 | Supertrend · 1h | trend | 65.60 | -34.40 | 259 | 21.6 | -37.85 | -6.54 | -37.99 | 216 |
| 39 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -59.70 | -3.79 | -63.11 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 62.63 | -37.37 | 256 | 25.0 | -34.79 | -8.49 | -35.37 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.63 | -38.37 | 237 | 21.9 | -32.33 | -7.45 | -32.58 | 189 |
| 42 | Stochastic reversion · 1h | reversion | 61.57 | -38.43 | 513 | 37.4 | -37.26 | -3.80 | -40.67 | 431 |
| 43 | Hold BTC | benchmark | 61.11 | -38.89 | 6 | 0.0 | -42.04 | -4.73 | -51.56 | 1 |
| 44 | RSI momentum · 1h | momentum | 60.89 | -39.11 | 241 | 17.0 | -41.69 | -8.46 | -41.91 | 189 |
| 45 | EMA 20/50 cross · 1h | trend | 60.83 | -39.17 | 164 | 8.5 | -35.16 | -8.58 | -35.82 | 117 |
| 46 | Donchian 20/10 · 1h | breakout | 59.96 | -40.04 | 225 | 19.6 | -37.23 | -7.19 | -37.36 | 181 |
| 47 | Heikin-Ashi · 1h | trend | 59.13 | -40.87 | 687 | 25.2 | -43.30 | -7.49 | -44.41 | 604 |
| 48 | OBV trend · 1h | momentum | 58.44 | -41.56 | 408 | 19.4 | -42.14 | -9.91 | -42.31 | 209 |
| 49 | Triple EMA stack · 1h | trend | 58.13 | -41.87 | 215 | 14.4 | -39.07 | -9.32 | -39.74 | 146 |
| 50 | ROC + volume · 1h | momentum | 57.57 | -42.43 | 553 | 27.3 | -38.33 | -6.74 | -38.52 | 316 |
| 51 | EMA 9/21 cross · 1h | trend | 56.62 | -43.38 | 364 | 14.0 | -39.79 | -8.07 | -40.09 | 289 |
| 52 | MACD cross · 1h | trend | 54.22 | -45.78 | 584 | 22.4 | -52.19 | -8.30 | -55.54 | 497 |
| 53 | MFI reversion · 1h | reversion | 53.43 | -46.57 | 653 | 32.6 | -39.57 | -5.51 | -44.36 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.32 | -9.00 | -57.35 | 672 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.70 | -9.07 | -58.59 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -37.27 | -99.01 | 5393 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.59 | -30.28 | -83.63 | 1384 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.27 | -41.06 | -93.27 | 2336 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.67 | -26.13 | -90.74 | 1850 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.61 | -29.76 | -89.62 | 2172 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.89 | -25.64 | -85.89 | 1798 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -42.27 | -97.87 | 3328 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.99 | -42.20 | -95.99 | 3231 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.75 | -33.29 | -92.76 | 2168 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.74 | -28.25 | -78.74 | 1493 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -54.56 | -99.73 | 6215 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.72 | -31.96 | -92.74 | 2452 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.68 | -34.96 | -93.68 | 3002 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.55 | -99.78 | 5891 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.42 | -36.73 | -92.42 | 2142 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.99 | -18.43 | -50.01 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.56 | -22.53 | -81.62 | 1745 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.99 | -11.57 | -60.00 | 1141 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.79 | -47.28 | -96.79 | 3060 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -29.12 | -3.27 | -37.18 | 183 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.72 | -6.78 | -49.68 | 493 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -53.12 | -99.19 | 5084 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.54 | -21.63 | -70.55 | 1210 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.03 | -38.22 | -94.03 | 2636 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.06 | -4.55 | -43.11 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.93 | -4.58 | -47.98 | 260 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.65 | -28.44 | -82.67 | 1581 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -59.17 | -99.75 | 6379 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.71 | -29.10 | -92.75 | 2498 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.78 | -21.27 | -85.83 | 2020 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.74 | -28.76 | -91.77 | 2118 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -47.40 | -98.35 | 4008 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.43 | -41.80 | -90.43 | 2196 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.17 | -27.28 | -66.19 | 760 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.23 | -19.84 | -68.34 | 1094 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.18 | -16.57 | -86.39 | 1811 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -47.86 | -98.26 | 4382 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -90.53 | -99.91 | 7976 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.79 | -5.38 | -47.75 | 284 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T14:50 | Day trade: Stocks in Play ORB | buy | SOXL | 23.18 | — | entry |
| 2026-12-10T14:50 | Day trade: Stocks in Play ORB | sell | UPRO | 23.11 | -0.12 | target is flat |
| 2026-12-10T14:50 | Day trade: Stocks in Play ORB | sell | SPY | 23.17 | -0.06 | target is flat |
| 2026-12-10T14:50 | Agent (aggressive) | buy | SQQQ | 39.55 | — | following Bollinger reversion |
| 2026-12-10T14:50 | Agent | buy | SQQQ | 14.99 | — | following Bollinger reversion |
| 2026-12-10T14:50 | Agent | buy | LABU | 14.99 | — | following Stochastic reversion |
| 2026-12-10T14:50 | Volume breakout · 1h | sell | COIN | 18.01 | -0.65 | target is flat |
| 2026-12-10T14:50 | Opening range 15m | buy | TSLA | 18.98 | — | entry signal |
| 2026-12-10T14:40 | Day trade: Stocks in Play ORB | buy | UPRO | 23.23 | — | entry |
| 2026-12-10T14:40 | Day trade: Stocks in Play ORB | buy | TECL | 23.23 | — | entry |
| 2026-12-10T14:40 | Day trade: Stocks in Play ORB | buy | SPY | 23.23 | — | entry |
| 2026-12-10T14:40 | Day trade: Open breakout · TQQQ/SQQQ | buy | TQQQ | 114.94 | — | entry |
| 2026-12-10T14:40 | MFI reversion · 1h | sell | SQQQ | 13.13 | -0.43 | stop-loss |
| 2026-12-10T14:40 | Volume breakout · 1h | sell | MSTR | 17.64 | -0.65 | target is flat |
| 2026-12-10T14:40 | ADX DI cross · 1h | buy | PLTR | 4.87 | — | rebalance up |
| 2026-12-10T14:40 | ADX DI cross · 1h | buy | MSTR | 5.27 | — | rebalance up |
| 2026-12-10T14:40 | ADX DI cross · 1h | buy | COIN | 5.12 | — | rebalance up |
| 2026-12-10T14:40 | ADX DI cross · 1h | buy | AAPL | 4.99 | — | rebalance up |
| 2026-12-10T14:40 | ADX DI cross · 1h | sell | SQQQ | 11.23 | -0.45 | stop-loss |
| 2026-12-10T14:40 | Parabolic SAR · 1h | sell | SQQQ | 17.91 | -0.55 | stop-loss |
| 2026-12-10T14:35 | Max aggression: 1-day momentum | sell | BITX | 65.03 | -4.75 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-10T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | TQQQ | 92.41 | — | entry |
| 2026-12-10T14:35 | Daily: Bullish score | sell | META | 20.14 | 0.09 | target is flat |
| 2026-12-10T14:35 | Daily: Momentum burst | buy | SOXL | 16.93 | — | entry |
| 2026-12-10T14:35 | Daily: Momentum burst | buy | MSTR | 16.93 | — | entry |
| 2026-12-10T14:35 | Daily: Momentum burst | buy | AMD | 16.93 | — | entry |
| 2026-12-10T14:35 | MFI reversion · 1h | buy | TNA | 13.51 | — | entry |
| 2026-12-10T14:35 | MFI reversion · 1h | buy | QQQ | 13.51 | — | entry |
| 2026-12-10T14:35 | MFI reversion · 1h | buy | LABU | 13.51 | — | entry |
| 2026-12-10T14:35 | Stochastic reversion · 1h | buy | SOL-USD | 6.84 | — | entry |
| 2026-12-10T14:35 | Stochastic reversion · 1h | buy | ETH-USD | 6.84 | — | entry |
| 2026-12-10T14:35 | Stochastic reversion · 1h | buy | DOGE-USD | 5.59 | — | rebalance up |
| 2026-12-10T14:35 | Stochastic reversion · 1h | buy | BTC-USD | 6.84 | — | entry |
| 2026-12-10T14:35 | Stochastic reversion · 1h | sell | TQQQ | 6.87 | -0.02 | target is flat |
| 2026-12-10T14:35 | Stochastic reversion · 1h | sell | TNA | 6.66 | -0.18 | target is flat |
| 2026-12-10T14:35 | Stochastic reversion · 1h | sell | QQQ | 6.89 | 0.02 | target is flat |
| 2026-12-10T14:35 | Stochastic reversion · 1h | sell | LABU | 4.34 | -0.04 | target is flat |
| 2026-12-10T14:35 | Stochastic reversion · 1h | sell | IWM | 6.83 | -0.04 | target is flat |
| 2026-12-10T14:35 | VWAP reversion · 1h | buy | SOL-USD | 19.23 | — | entry |
| 2026-12-10T14:35 | VWAP reversion · 1h | buy | ETH-USD | 19.23 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 14:50:05.000151+00:00 -> 2026-12-10 15:00:05.000151+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
