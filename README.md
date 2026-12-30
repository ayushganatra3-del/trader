# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T20:30:05.000102+00:00 · 120552 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.91 (-24.09%)

Closed trades 393, win rate 40.5%, fees £9.51, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMD | 15.24 | +0.10 |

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

Today: 45222 decisions in 3663 calls, $0.5581 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T20:30 | 2 / 16 / 12 | cash |  |
| Breezy | 2026-12-30T20:30 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-30T20:30 | 6 / 23 / 1 | MSTR 64% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.31 | 22.31 | 0 | — | 8.61 | 2.86 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.11 | 6.11 | 41 | 53.7 | 2.79 | 0.59 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.64 | -0.28 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.86 | 3.41 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.68 | 1.68 | 0 | — | 1.23 | 0.39 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 10 | Hold SPY | benchmark | 98.87 | -1.13 | 0 | — | -4.04 | -0.83 | -10.45 | 1 |
| 11 | Copy: Insider buying | copy | 98.36 | -1.64 | 97 | 45.4 | 13.48 | 2.11 | -12.34 | 75 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.81 | -5.41 | -6.43 | 39 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.41 | 1.51 | -7.47 | 212 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.63 | -5.37 | 0 | — | -5.28 | -0.94 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.39 | -12.61 | 36 | 16.7 | -4.95 | -5.08 | -5.30 | 13 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 83.64 | -16.36 | 719 | 35.9 | -6.90 | -1.96 | -11.06 | 466 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -10.78 | -2.78 | -14.21 | 73 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -3.19 | -0.94 | -7.31 | 89 |
| 23 | Daily: Bullish score | daily | 80.00 | -20.00 | 28 | 21.4 | -10.14 | -2.62 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 78.62 | -21.38 | 168 | 20.8 | -13.37 | -4.89 | -14.06 | 58 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.41 | -22.59 | 3 | 0.0 | -8.69 | -0.83 | -23.39 | 1 |
| 26 | Agent | meta | 75.91 | -24.09 | 393 | 40.5 | -15.97 | -3.32 | -19.17 | 199 |
| 27 | Parabolic SAR · 1h | trend | 73.79 | -26.21 | 343 | 29.4 | -19.74 | -3.28 | -26.56 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.48 | -27.52 | 262 | 40.5 | -22.18 | -4.00 | -23.04 | 140 |
| 29 | Opening range 15m | breakout | 71.45 | -28.55 | 929 | 33.7 | -16.59 | -4.56 | -17.47 | 611 |
| 30 | ADX DI cross · 1h | trend | 68.68 | -31.32 | 392 | 23.0 | -24.87 | -4.17 | -29.37 | 276 |
| 31 | Volume breakout · 1h | breakout | 68.54 | -31.46 | 291 | 33.7 | -20.50 | -6.97 | -21.76 | 63 |
| 32 | Keltner breakout · 1h | breakout | 68.46 | -31.54 | 236 | 28.8 | -25.53 | -5.56 | -27.20 | 156 |
| 33 | Daily: Momentum burst | daily | 68.18 | -31.82 | 53 | 32.1 | -23.82 | -3.58 | -30.20 | 31 |
| 34 | Ichimoku · 1h | trend | 66.98 | -33.02 | 172 | 17.4 | -14.17 | -3.55 | -20.03 | 90 |
| 35 | Bollinger breakout · 1h | breakout | 66.36 | -33.64 | 332 | 28.0 | -24.84 | -4.75 | -29.39 | 208 |
| 36 | Donchian 55/20 · 1h | breakout | 65.69 | -34.31 | 154 | 16.2 | -25.53 | -6.11 | -26.71 | 95 |
| 37 | Supertrend · 1h | trend | 64.79 | -35.21 | 324 | 26.5 | -22.84 | -3.86 | -26.67 | 181 |
| 38 | RSI momentum · 1h | momentum | 64.42 | -35.58 | 293 | 22.2 | -26.71 | -4.97 | -30.18 | 172 |
| 39 | Connors RSI(2) · 1h | reversion | 64.35 | -35.65 | 382 | 38.2 | -17.12 | -9.22 | -17.68 | 134 |
| 40 | Hold BTC | benchmark | 62.51 | -37.49 | 7 | 14.3 | -39.31 | -3.74 | -49.18 | 1 |
| 41 | Donchian 20/10 · 1h | breakout | 62.51 | -37.49 | 292 | 23.6 | -26.02 | -4.80 | -29.11 | 187 |
| 42 | MACD zero-line · 1h | trend | 61.99 | -38.01 | 288 | 26.0 | -22.21 | -4.78 | -23.97 | 160 |
| 43 | Stochastic reversion · 1h | reversion | 60.32 | -39.69 | 664 | 39.6 | -31.87 | -3.26 | -36.36 | 435 |
| 44 | EMA 20/50 cross · 1h | trend | 60.12 | -39.88 | 194 | 11.3 | -27.45 | -6.25 | -28.31 | 113 |
| 45 | Max aggression: 1-day momentum | meta | 59.44 | -40.56 | 52 | 28.8 | -32.70 | -1.11 | -55.29 | 35 |
| 46 | Max aggression: 5-day momentum | meta | 59.42 | -40.58 | 40 | 35.0 | -42.13 | -1.28 | -60.88 | 23 |
| 47 | Heikin-Ashi · 1h | trend | 58.20 | -41.80 | 842 | 26.4 | -36.33 | -5.41 | -38.32 | 598 |
| 48 | ROC + volume · 1h | momentum | 57.82 | -42.18 | 706 | 29.2 | -30.86 | -4.80 | -35.27 | 314 |
| 49 | Triple EMA stack · 1h | trend | 56.85 | -43.15 | 278 | 17.3 | -28.88 | -6.04 | -29.77 | 162 |
| 50 | EMA 9/21 cross · 1h | trend | 56.03 | -43.97 | 437 | 17.6 | -26.42 | -4.56 | -30.51 | 254 |
| 51 | OBV trend · 1h | momentum | 54.04 | -45.96 | 545 | 21.5 | -37.13 | -8.30 | -37.58 | 242 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.27 | -8.34 | -57.66 | 602 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.18 | -8.01 | -54.23 | 592 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.59 | -31.86 | -98.59 | 5232 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.70 | -26.27 | -83.84 | 1346 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.61 | -37.52 | -92.68 | 2238 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.62 | -23.12 | -88.86 | 1771 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.49 | -26.43 | -88.68 | 2137 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.41 | -22.36 | -82.42 | 1773 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.29 | -36.71 | -97.34 | 3191 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.58 | -37.61 | -95.62 | 3199 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.51 | -30.70 | -91.51 | 2251 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.47 | -28.36 | -79.58 | 1478 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -46.42 | -99.66 | 5987 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -38.60 | -5.28 | -44.46 | 469 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.20 | -26.24 | -90.43 | 2325 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.22 | -34.74 | -93.23 | 2968 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.94 | -99.69 | 5672 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.47 | -33.21 | -91.58 | 2077 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.99 | -23.49 | -54.27 | 642 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.64 | -24.11 | -83.70 | 1887 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.59 | -9.18 | -54.82 | 1117 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.64 | -42.79 | -95.65 | 2992 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.51 | -4.08 | -36.35 | 240 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -40.23 | -5.21 | -45.54 | 456 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -47.60 | -99.03 | 4856 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.73 | -18.85 | -68.23 | 1214 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.89 | -33.82 | -93.02 | 2585 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.16 | -3.70 | -39.68 | 398 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.61 | -4.91 | -46.36 | 231 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.74 | -26.67 | -80.99 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.97 | -99.65 | 6071 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.48 | -28.17 | -92.53 | 2400 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.49 | -22.90 | -86.55 | 1920 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.45 | -28.15 | -91.49 | 2063 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.07 | -41.81 | -98.09 | 3863 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.05 | -38.19 | -90.13 | 2209 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.17 | -21.73 | -63.19 | 801 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.52 | -15.28 | -61.79 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.05 | -16.16 | -86.13 | 1836 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.03 | -42.78 | -98.05 | 4212 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.66 | -99.89 | 7695 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.96 | -5.42 | -42.78 | 192 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -32.57 | -4.27 | -38.11 | 226 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | SQQQ | 87.43 | — | entry |
| 2026-12-30T20:30 | VWAP reversion · 1h | buy | SOXL | 10.35 | — | entry signal |
| 2026-12-30T20:30 | VWAP reversion · 1h | buy | META | 10.36 | — | entry signal |
| 2026-12-30T20:30 | VWAP reversion · 1h | buy | IWM | 10.36 | — | entry signal |
| 2026-12-30T20:30 | VWAP reversion · 1h | buy | COIN | 10.36 | — | entry signal |
| 2026-12-30T20:30 | VWAP reversion · 1h | sell | TSLA | 7.82 | 0.06 | rebalance down |
| 2026-12-30T20:30 | VWAP reversion · 1h | sell | MSTR | 7.66 | -0.06 | rebalance down |
| 2026-12-30T20:30 | VWAP reversion · 1h | sell | ETHU | 7.78 | 0.02 | rebalance down |
| 2026-12-30T20:30 | Connors RSI(2) · 1h | buy | UPRO | 6.25 | — | rebalance up |
| 2026-12-30T20:30 | Connors RSI(2) · 1h | sell | GOOGL | 8.07 | -0.03 | exit signal |
| 2026-12-30T20:30 | OBV trend · 1h | buy | BITX | 2.70 | — | rebalance up |
| 2026-12-30T20:30 | Trend pullback · 1h | buy | TSLA | 19.66 | — | entry signal |
| 2026-12-30T20:30 | EMA 20/50 cross · 1h | sell | GOOGL | 4.49 | 0.02 | exit signal |
| 2026-12-30T20:25 | Agent | sell | AMZN | 15.19 | 0.03 | selected signal exited |
| 2026-12-30T20:22 | Copy: Insider buying | buy | BORR | 10.99 | — | entry |
| 2026-12-30T20:22 | Copy: Insider buying | sell | CMCT | 10.48 | -2.36 | target is flat |
| 2026-12-30T20:20 | OBV trend · 1h | sell | ETHU | 13.54 | 0.09 | target is flat |
| 2026-12-30T20:20 | RSI momentum · 1h | buy | BITX | 3.12 | — | rebalance up |
| 2026-12-30T20:05 | VWAP reversion · 1h | buy | ETHU | 18.10 | — | entry |
| 2026-12-30T19:50 | Agent | sell | PLTR | 15.21 | 0.07 | selected signal exited |
| 2026-12-30T19:50 | RSI momentum · 1h | buy | ETH-USD | 3.21 | — | rebalance up |
| 2026-12-30T19:45 | Agent | buy | AMZN | 15.16 | — | following CCI reversion |
| 2026-12-30T19:40 | VWAP reversion · 1h | buy | TSLA | 18.04 | — | entry |
| 2026-12-30T19:35 | Agent | buy | PLTR | 15.14 | — | following Bollinger reversion |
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

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
