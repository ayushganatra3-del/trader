# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T15:00:05.000138+00:00 · 120226 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.99 (-24.00%)

Closed trades 386, win rate 40.4%, fees £9.41, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMD | 15.26 | +0.08 |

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

Today: 15693 decisions in 2685 calls, $0.2126 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T15:00 | 2 / 15 / 13 | AMD 15% |  |
| Breezy | 2026-12-30T15:00 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-30T15:00 | 3 / 25 / 2 | MSTR 72% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.06 | 22.06 | 0 | — | 8.72 | 3.02 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.58 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.80 | 2.80 | 317 | 36.3 | 11.73 | 3.37 | -3.77 | 196 |
| 6 | Copy: Insider buying | copy | 101.61 | 1.61 | 96 | 45.8 | 16.03 | 2.48 | -12.34 | 75 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.54 | 1.54 | 0 | — | 1.23 | 0.39 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 11 | Hold SPY | benchmark | 99.69 | -0.30 | 0 | — | -4.41 | -0.90 | -10.59 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.78 | -3.23 | 260 | 34.6 | -5.32 | -4.95 | -6.43 | 38 |
| 13 | Copy: Congress Democrats (NANC) | copy | 95.56 | -4.44 | 0 | — | -4.69 | -0.82 | -12.89 | 1 |
| 14 | Agent (rotation) | meta | 95.38 | -4.62 | 412 | 36.4 | 6.14 | 1.70 | -7.47 | 211 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.18 | -15.82 | 119 | 26.1 | -6.27 | -1.65 | -11.85 | 67 |
| 20 | Opening range 30m | breakout | 83.40 | -16.60 | 717 | 36.0 | -7.59 | -2.16 | -11.06 | 465 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Daily: Bullish score | daily | 80.73 | -19.27 | 28 | 21.4 | -11.16 | -2.99 | -14.53 | 16 |
| 23 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 24 | Trend pullback · 1h | trend | 79.82 | -20.18 | 163 | 21.5 | -12.24 | -4.22 | -13.39 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.00 | -21.00 | 3 | 0.0 | -12.09 | -1.15 | -27.43 | 1 |
| 26 | Agent | meta | 75.99 | -24.00 | 386 | 40.4 | -16.03 | -3.33 | -19.41 | 194 |
| 27 | Parabolic SAR · 1h | trend | 74.99 | -25.01 | 339 | 29.8 | -17.60 | -2.86 | -26.56 | 190 |
| 28 | VWAP reversion · 1h | reversion | 73.33 | -26.67 | 259 | 40.9 | -19.37 | -3.38 | -21.71 | 129 |
| 29 | Opening range 15m | breakout | 71.83 | -28.17 | 922 | 33.9 | -16.40 | -4.48 | -17.40 | 613 |
| 30 | Keltner breakout · 1h | breakout | 69.79 | -30.21 | 233 | 29.2 | -23.47 | -5.10 | -26.69 | 155 |
| 31 | ADX DI cross · 1h | trend | 69.53 | -30.46 | 384 | 22.9 | -26.82 | -4.29 | -31.86 | 285 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.89 | -6.79 | -21.16 | 62 |
| 33 | Ichimoku · 1h | trend | 68.84 | -31.16 | 167 | 17.4 | -14.68 | -3.64 | -19.26 | 93 |
| 34 | Daily: Momentum burst | daily | 68.73 | -31.27 | 53 | 32.1 | -31.06 | -3.90 | -37.17 | 31 |
| 35 | Bollinger breakout · 1h | breakout | 67.55 | -32.45 | 326 | 28.5 | -23.16 | -4.41 | -29.17 | 206 |
| 36 | Donchian 55/20 · 1h | breakout | 66.81 | -33.19 | 147 | 12.9 | -24.22 | -5.75 | -25.67 | 95 |
| 37 | Supertrend · 1h | trend | 65.65 | -34.35 | 316 | 25.6 | -20.78 | -3.54 | -26.19 | 183 |
| 38 | RSI momentum · 1h | momentum | 65.33 | -34.66 | 284 | 20.8 | -25.95 | -4.74 | -31.18 | 172 |
| 39 | Connors RSI(2) · 1h | reversion | 65.11 | -34.89 | 374 | 38.5 | -16.37 | -8.90 | -17.12 | 124 |
| 40 | Donchian 20/10 · 1h | breakout | 63.46 | -36.55 | 287 | 23.7 | -24.24 | -4.46 | -28.55 | 186 |
| 41 | MACD zero-line · 1h | trend | 63.43 | -36.57 | 284 | 26.4 | -20.53 | -4.40 | -23.64 | 162 |
| 42 | Hold BTC | benchmark | 63.39 | -36.61 | 7 | 14.3 | -40.12 | -3.60 | -49.86 | 1 |
| 43 | Stochastic reversion · 1h | reversion | 61.64 | -38.35 | 657 | 39.9 | -29.53 | -2.74 | -38.96 | 425 |
| 44 | EMA 20/50 cross · 1h | trend | 61.12 | -38.88 | 190 | 11.1 | -23.07 | -5.13 | -25.31 | 110 |
| 45 | Max aggression: 1-day momentum | meta | 61.04 | -38.96 | 52 | 28.8 | -30.80 | -0.99 | -55.29 | 35 |
| 46 | ROC + volume · 1h | momentum | 59.48 | -40.52 | 695 | 29.6 | -28.47 | -4.38 | -34.70 | 310 |
| 47 | Heikin-Ashi · 1h | trend | 58.72 | -41.28 | 837 | 26.5 | -36.59 | -5.51 | -37.29 | 612 |
| 48 | Triple EMA stack · 1h | trend | 58.21 | -41.80 | 271 | 17.3 | -24.62 | -5.14 | -28.14 | 148 |
| 49 | Max aggression: 5-day momentum | meta | 57.22 | -42.78 | 40 | 35.0 | -44.20 | -1.42 | -60.88 | 23 |
| 50 | EMA 9/21 cross · 1h | trend | 56.96 | -43.03 | 426 | 16.7 | -23.77 | -3.93 | -29.40 | 258 |
| 51 | OBV trend · 1h | momentum | 55.25 | -44.76 | 533 | 21.8 | -33.35 | -7.39 | -34.87 | 226 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.85 | -7.96 | -57.70 | 613 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.43 | -7.84 | -53.94 | 585 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.56 | -31.66 | -98.57 | 5252 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.53 | -25.87 | -83.77 | 1343 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.51 | -37.86 | -92.60 | 2233 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.71 | -23.19 | -88.84 | 1767 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.41 | -26.65 | -88.60 | 2129 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.02 | -22.45 | -82.03 | 1760 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.31 | -37.19 | -97.35 | 3183 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.51 | -37.73 | -95.56 | 3197 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.11 | -29.82 | -91.11 | 2234 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.35 | -28.06 | -79.40 | 1475 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -44.94 | -99.65 | 5999 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -36.60 | -4.77 | -45.68 | 457 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.29 | -26.51 | -90.47 | 2325 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.07 | -34.85 | -93.08 | 2960 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.35 | -99.69 | 5663 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.41 | -33.04 | -91.54 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.85 | -23.39 | -54.04 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.77 | -24.13 | -83.92 | 1892 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.84 | -9.23 | -55.28 | 1132 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.64 | -42.83 | -95.64 | 2987 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.26 | -3.83 | -33.47 | 210 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -40.98 | -5.29 | -47.86 | 465 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -46.50 | -99.03 | 4848 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.61 | -18.76 | -68.15 | 1213 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.74 | -33.65 | -92.87 | 2582 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.60 | -3.68 | -39.68 | 386 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -5.09 | -47.81 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.43 | -26.40 | -80.63 | 1537 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.23 | -99.65 | 6072 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.58 | -27.82 | -92.58 | 2396 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.95 | -22.69 | -87.02 | 1914 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.62 | -27.58 | -91.64 | 2068 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -40.64 | -98.10 | 3873 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.22 | -38.30 | -90.23 | 2203 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.44 | -22.02 | -63.48 | 803 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.30 | -15.37 | -61.56 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.21 | -15.72 | -86.29 | 1805 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.03 | -41.65 | -98.03 | 4202 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -98.31 | -99.89 | 7691 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.30 | -4.94 | -42.52 | 189 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.13 | -4.55 | -43.60 | 243 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T15:00 | Stochastic reversion · 1h | buy | TQQQ | 5.60 | — | entry |
| 2026-12-30T15:00 | Stochastic reversion · 1h | sell | META | 6.02 | -0.08 | stop-loss |
| 2026-12-30T15:00 | Donchian 20/10 · 1h | buy | BTC-USD | 3.22 | — | entry signal |
| 2026-12-30T15:00 | ROC + volume · 1h | buy | XRP-USD | 5.98 | — | entry signal |
| 2026-12-30T15:00 | ROC + volume · 1h | sell | ETH-USD | 2.98 | 0.01 | rebalance down |
| 2026-12-30T15:00 | ROC + volume · 1h | sell | BTC-USD | 3.01 | 0.01 | rebalance down |
| 2026-12-30T15:00 | Supertrend · 1h | buy | BTC-USD | 4.69 | — | entry signal |
| 2026-12-30T15:00 | Opening range 15m | buy | MSFT | 7.15 | — | rebalance up |
| 2026-12-30T15:00 | Opening range 15m | sell | TECL | 3.62 | -0.00 | rebalance down |
| 2026-12-30T15:00 | Opening range 15m | sell | QQQ | 3.60 | -0.01 | rebalance down |
| 2026-12-30T14:55 | Agent (rotation) | buy | BITX | 7.96 | — | entry |
| 2026-12-30T14:55 | VWAP reversion · 1h | sell | MSTR | 18.52 | 0.58 | target is flat |
| 2026-12-30T14:55 | Opening range 15m | buy | MSFT | 7.22 | — | entry signal |
| 2026-12-30T14:55 | Opening range 15m | buy | BITX | 14.39 | — | entry signal |
| 2026-12-30T14:55 | Opening range 15m | sell | PLTR | 3.62 | 0.00 | rebalance down |
| 2026-12-30T14:55 | Gap and go | buy | BITX | 25.74 | — | entry signal |
| 2026-12-30T14:50 | Day trade: Stocks in Play ORB | sell | SQQQ | 23.94 | -0.23 | target is flat |
| 2026-12-30T14:50 | Day trade: ORB 5m · TQQQ/SQQQ | sell | SQQQ | 90.83 | -0.85 | target is flat |
| 2026-12-30T14:50 | Opening range 15m | buy | TECL | 17.99 | — | entry signal |
| 2026-12-30T14:50 | Opening range 15m | buy | QQQ | 17.99 | — | entry signal |
| 2026-12-30T14:50 | Opening range 15m | buy | PLTR | 17.99 | — | entry signal |
| 2026-12-30T14:40 | Day trade: Stocks in Play ORB | buy | SQQQ | 24.17 | — | entry |
| 2026-12-30T14:40 | Day trade: Stocks in Play ORB | buy | PLTR | 24.17 | — | entry |
| 2026-12-30T14:40 | Donchian 20/10 · 1h | sell | AMZN | 3.22 | 0.04 | rebalance down |
| 2026-12-30T14:35 | Max aggression: 5-day momentum | buy | SQQQ | 57.63 | — | entry |
| 2026-12-30T14:35 | Max aggression: 1-day momentum | buy | ETHU | 61.04 | — | entry |
| 2026-12-30T14:35 | Max aggression: 1-day momentum | sell | SOXL | 61.04 | -2.15 | target is flat |
| 2026-12-30T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | SQQQ | 91.68 | — | entry |
| 2026-12-30T14:35 | Agent | buy | AMD | 15.18 | — | following Connors RSI(2) · 1h |
| 2026-12-30T14:35 | Daily: Momentum burst | sell | BITX | 17.59 | 0.49 | target is flat |
| 2026-12-30T14:35 | Stochastic reversion · 1h | buy | QQQ | 5.13 | — | entry |
| 2026-12-30T14:35 | Stochastic reversion · 1h | buy | MSTR | 5.13 | — | entry |
| 2026-12-30T14:35 | Stochastic reversion · 1h | buy | LABU | 5.13 | — | entry |
| 2026-12-30T14:35 | Stochastic reversion · 1h | buy | ETHU | 5.13 | — | entry |
| 2026-12-30T14:35 | VWAP reversion · 1h | buy | TSLA | 6.07 | — | rebalance up |
| 2026-12-30T14:35 | VWAP reversion · 1h | buy | MSTR | 5.83 | — | rebalance up |
| 2026-12-30T14:35 | VWAP reversion · 1h | sell | SOXL | 12.18 | 0.07 | target is flat |
| 2026-12-30T14:35 | VWAP reversion · 1h | sell | NVDA | 12.02 | -0.09 | target is flat |
| 2026-12-30T14:35 | Connors RSI(2) · 1h | buy | TQQQ | 5.46 | — | rebalance up |
| 2026-12-30T14:35 | Connors RSI(2) · 1h | buy | QQQ | 5.43 | — | rebalance up |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
