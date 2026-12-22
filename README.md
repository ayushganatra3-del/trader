# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T15:30:05.000259+00:00 · 108849 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.54 (-23.46%)

Closed trades 361, win rate 39.9%, fees £9.00, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| NVDA | 15.30 | +0.03 |
| SOXL | 15.66 | +0.45 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-22 | NNI 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12%, JUSH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 18348 decisions in 2763 calls, $0.2440 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T15:30 | 5 / 22 / 3 | cash |  |
| Breezy | 2026-12-22T15:30 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-22T15:30 | 4 / 25 / 1 | MSTR 71% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 2.66 | +12.17% | 10 |
| Z-score reversion | NVDA | 2.31 | +2.99% | 6 |
| MFI reversion | BITX | 2.26 | +11.77% | 7 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.38 | 19.38 | 0 | — | 7.14 | 2.47 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.43 | 2.05 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 4.20 | 0.78 | -20.87 | 26 |
| 4 | Gap and go | momentum | 103.18 | 3.18 | 308 | 35.7 | 12.60 | 3.60 | -4.07 | 216 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.31 | -0.14 | -10.18 | 0 |
| 6 | Copy: Insider buying | copy | 102.63 | 2.62 | 88 | 45.5 | 16.69 | 2.29 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.54 | 1.54 | 0 | — | 2.59 | 0.65 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 101.52 | 1.52 | 37 | 29.7 | 5.87 | 1.49 | -3.43 | 20 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.04 | -1.97 | 0 | — | -5.70 | -1.23 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.84 | -4.16 | 235 | 34.9 | -4.30 | -2.98 | -6.78 | 38 |
| 13 | Agent (rotation) | meta | 95.64 | -4.37 | 391 | 35.5 | -2.71 | -0.61 | -9.40 | 243 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.13 | -5.87 | 0 | — | -6.68 | -1.19 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.29 | -8.71 | 60 | 25.0 | -13.04 | -1.74 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.27 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.03 | -14.97 | 659 | 36.3 | -6.90 | -1.98 | -10.11 | 492 |
| 20 | Squeeze breakout · 1h | breakout | 84.13 | -15.87 | 107 | 22.4 | -6.99 | -1.99 | -12.40 | 54 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.12 | -1.27 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.10 | -18.90 | 166 | 41.0 | -4.83 | -1.23 | -10.59 | 84 |
| 23 | Trend pullback · 1h | trend | 80.58 | -19.42 | 150 | 20.7 | -12.51 | -4.91 | -12.74 | 33 |
| 24 | Daily: Bullish score | daily | 80.21 | -19.79 | 28 | 21.4 | -13.00 | -3.36 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.70 | -21.30 | 3 | 0.0 | -11.14 | -1.01 | -27.46 | 1 |
| 26 | Agent | meta | 76.54 | -23.46 | 361 | 39.9 | -18.47 | -3.85 | -23.03 | 196 |
| 27 | Opening range 15m | breakout | 75.13 | -24.87 | 852 | 34.3 | -16.25 | -4.34 | -18.25 | 646 |
| 28 | Volume breakout · 1h | breakout | 72.71 | -27.29 | 270 | 35.6 | -13.73 | -5.64 | -15.97 | 58 |
| 29 | Parabolic SAR · 1h | trend | 72.61 | -27.39 | 302 | 29.1 | -30.33 | -5.20 | -34.28 | 189 |
| 30 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -23.57 | -4.22 | -24.01 | 130 |
| 31 | Keltner breakout · 1h | breakout | 70.93 | -29.07 | 208 | 28.4 | -21.49 | -4.21 | -29.24 | 150 |
| 32 | Connors RSI(2) · 1h | reversion | 69.55 | -30.45 | 317 | 39.1 | -14.20 | -6.81 | -14.71 | 89 |
| 33 | ADX DI cross · 1h | trend | 69.52 | -30.48 | 368 | 21.2 | -36.30 | -5.69 | -40.57 | 303 |
| 34 | Ichimoku · 1h | trend | 67.97 | -32.03 | 148 | 14.9 | -22.49 | -5.37 | -23.19 | 94 |
| 35 | MACD zero-line · 1h | trend | 67.35 | -32.65 | 266 | 26.7 | -20.86 | -3.92 | -27.94 | 172 |
| 36 | Donchian 55/20 · 1h | breakout | 67.18 | -32.82 | 130 | 13.8 | -27.96 | -6.94 | -29.01 | 88 |
| 37 | Bollinger breakout · 1h | breakout | 67.01 | -32.99 | 290 | 28.3 | -25.93 | -4.90 | -32.90 | 196 |
| 38 | Supertrend · 1h | trend | 65.85 | -34.15 | 289 | 24.2 | -31.36 | -5.02 | -35.23 | 200 |
| 39 | Daily: Momentum burst | daily | 65.78 | -34.22 | 41 | 14.6 | -35.85 | -4.60 | -38.38 | 36 |
| 40 | RSI momentum · 1h | momentum | 64.50 | -35.50 | 264 | 18.6 | -30.59 | -5.69 | -35.60 | 177 |
| 41 | Donchian 20/10 · 1h | breakout | 63.83 | -36.17 | 253 | 21.7 | -29.77 | -5.14 | -35.20 | 179 |
| 42 | Max aggression: 1-day momentum | meta | 61.40 | -38.60 | 47 | 29.8 | -28.14 | -0.78 | -55.29 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 61.15 | -38.85 | 181 | 11.0 | -27.28 | -5.53 | -30.90 | 112 |
| 44 | Stochastic reversion · 1h | reversion | 61.00 | -39.01 | 613 | 38.2 | -35.93 | -3.55 | -40.59 | 439 |
| 45 | Heikin-Ashi · 1h | trend | 60.13 | -39.87 | 781 | 26.1 | -35.29 | -5.13 | -39.32 | 595 |
| 46 | ROC + volume · 1h | momentum | 58.45 | -41.55 | 625 | 28.8 | -33.28 | -5.06 | -39.88 | 315 |
| 47 | Hold BTC | benchmark | 58.26 | -41.74 | 7 | 14.3 | -46.48 | -5.20 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 57.47 | -42.53 | 242 | 15.3 | -30.44 | -6.06 | -33.59 | 149 |
| 49 | EMA 9/21 cross · 1h | trend | 56.10 | -43.90 | 399 | 14.3 | -33.89 | -5.71 | -38.62 | 284 |
| 50 | Max aggression: 5-day momentum ⏸ | meta | 55.95 | -44.05 | 38 | 34.2 | -58.66 | -2.31 | -67.77 | 24 |
| 51 | OBV trend · 1h | momentum | 55.22 | -44.78 | 470 | 19.8 | -39.58 | -8.30 | -41.33 | 207 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.46 | -8.80 | -61.66 | 659 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.65 | -8.61 | -56.68 | 596 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -34.30 | -98.94 | 5394 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.82 | -26.19 | -83.85 | 1338 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.35 | -36.85 | -92.36 | 2215 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.63 | -24.89 | -89.64 | 1802 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.88 | -28.45 | -88.90 | 2109 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.75 | -21.68 | -81.76 | 1723 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.52 | -38.57 | -97.52 | 3252 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.60 | -39.01 | -95.61 | 3172 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.00 | -31.88 | -92.00 | 2184 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.57 | -27.17 | -77.59 | 1466 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -49.03 | -99.74 | 6150 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.48 | -6.63 | -52.69 | 479 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.30 | -28.34 | -91.31 | 2355 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.95 | -31.94 | -92.95 | 2955 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -56.51 | -99.77 | 5780 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.36 | -36.26 | -92.37 | 2093 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.19 | -23.03 | -53.19 | 650 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.85 | -26.02 | -84.86 | 1860 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.44 | -9.24 | -58.57 | 1140 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.12 | -44.27 | -96.13 | 3012 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -43.96 | -5.43 | -44.93 | 222 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.87 | -6.28 | -50.19 | 481 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -50.68 | -99.19 | 4984 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.03 | -20.18 | -69.09 | 1209 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.74 | -37.14 | -93.76 | 2591 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.38 | -4.02 | -45.17 | 272 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.17 | -4.49 | -42.85 | 418 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.68 | -29.79 | -82.75 | 1541 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -54.81 | -99.74 | 6243 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.72 | -28.02 | -92.76 | 2481 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.85 | -22.26 | -86.95 | 1960 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.70 | -27.73 | -91.78 | 2102 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.42 | -46.32 | -98.44 | 3980 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.99 | -42.20 | -91.00 | 2223 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.02 | -29.68 | -67.04 | 804 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.98 | -16.81 | -65.01 | 1067 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.64 | -16.89 | -87.87 | 1850 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.30 | -44.62 | -98.32 | 4303 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -96.54 | -99.90 | 7798 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.42 | -4.32 | -42.06 | 198 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.16 | -5.14 | -45.66 | 271 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T15:30 | Agent (rotation) | buy | META | 7.97 | — | entry |
| 2026-12-22T15:30 | Day trade: Stocks in Play ORB | sell | PLTR | 23.98 | 0.06 | target is flat |
| 2026-12-22T15:30 | Stochastic reversion · 1h | buy | LABU | 15.25 | — | entry signal |
| 2026-12-22T15:30 | Connors RSI(2) · 1h | buy | TQQQ | 17.40 | — | entry signal |
| 2026-12-22T15:30 | Connors RSI(2) · 1h | buy | QQQ | 17.40 | — | entry signal |
| 2026-12-22T15:30 | Connors RSI(2) · 1h | buy | PLTR | 17.40 | — | entry signal |
| 2026-12-22T15:30 | Connors RSI(2) · 1h | buy | AMD | 17.40 | — | entry signal |
| 2026-12-22T15:30 | Three white soldiers · 1h | sell | NVDA | 26.33 | 2.30 | exit signal |
| 2026-12-22T15:30 | Volume breakout · 1h | buy | MSFT | 12.87 | — | rebalance up |
| 2026-12-22T15:30 | Volume breakout · 1h | buy | AMZN | 12.83 | — | rebalance up |
| 2026-12-22T15:30 | Volume breakout · 1h | buy | AAPL | 12.86 | — | rebalance up |
| 2026-12-22T15:30 | Volume breakout · 1h | sell | UPRO | 5.24 | 0.02 | exit signal |
| 2026-12-22T15:30 | Volume breakout · 1h | sell | TNA | 5.63 | -0.08 | exit signal |
| 2026-12-22T15:30 | Volume breakout · 1h | sell | TECL | 5.29 | -0.33 | exit signal |
| 2026-12-22T15:30 | Volume breakout · 1h | sell | QQQ | 7.26 | -0.04 | exit signal |
| 2026-12-22T15:30 | Volume breakout · 1h | sell | PLTR | 5.28 | 0.00 | exit signal |
| 2026-12-22T15:30 | Volume breakout · 1h | sell | NVDA | 5.05 | -0.16 | exit signal |
| 2026-12-22T15:30 | Donchian 55/20 · 1h | sell | AMD | 8.20 | -0.32 | exit signal |
| 2026-12-22T15:30 | Donchian 20/10 · 1h | buy | COIN | 5.32 | — | entry |
| 2026-12-22T15:30 | Donchian 20/10 · 1h | sell | TQQQ | 3.89 | 0.16 | exit signal |
| 2026-12-22T15:30 | Donchian 20/10 · 1h | sell | TECL | 3.84 | 0.11 | exit signal |
| 2026-12-22T15:30 | Donchian 20/10 · 1h | sell | SOXL | 3.25 | 0.03 | exit signal |
| 2026-12-22T15:30 | Donchian 20/10 · 1h | sell | QQQ | 3.78 | 0.04 | exit signal |
| 2026-12-22T15:30 | Donchian 20/10 · 1h | sell | NVDA | 3.80 | 0.06 | exit signal |
| 2026-12-22T15:30 | Donchian 20/10 · 1h | sell | AMD | 3.60 | 0.21 | exit signal |
| 2026-12-22T15:30 | OBV trend · 1h | buy | AAPL | 2.87 | — | rebalance up |
| 2026-12-22T15:30 | OBV trend · 1h | sell | AMD | 3.79 | 0.09 | exit signal |
| 2026-12-22T15:30 | RSI momentum · 1h | sell | SOXL | 2.78 | 0.02 | exit signal |
| 2026-12-22T15:30 | RSI momentum · 1h | sell | AMD | 3.08 | 0.18 | exit signal |
| 2026-12-22T15:30 | ROC + volume · 1h | buy | MSTR | 5.85 | — | entry signal |
| 2026-12-22T15:30 | ROC + volume · 1h | buy | GOOGL | 5.85 | — | entry signal |
| 2026-12-22T15:30 | ROC + volume · 1h | sell | TNA | 5.82 | 0.06 | exit signal |
| 2026-12-22T15:30 | ROC + volume · 1h | sell | IWM | 5.83 | -0.01 | exit signal |
| 2026-12-22T15:30 | Trend pullback · 1h | buy | PLTR | 20.15 | — | entry signal |
| 2026-12-22T15:30 | Heikin-Ashi · 1h | sell | UPRO | 15.04 | -0.12 | exit signal |
| 2026-12-22T15:30 | Heikin-Ashi · 1h | sell | SPY | 15.01 | -0.05 | exit signal |
| 2026-12-22T15:30 | Supertrend · 1h | sell | TECL | 2.58 | 0.07 | exit signal |
| 2026-12-22T15:30 | Supertrend · 1h | sell | SOXL | 2.17 | 0.06 | exit signal |
| 2026-12-22T15:30 | Supertrend · 1h | sell | NVDA | 2.55 | 0.04 | exit signal |
| 2026-12-22T15:30 | Supertrend · 1h | sell | LABU | 2.33 | -0.18 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
