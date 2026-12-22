# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T15:00:05.000111+00:00 · 108819 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.06 (-23.94%)

Closed trades 361, win rate 39.9%, fees £8.99, max drawdown -26.28%.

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

Today: 15648 decisions in 2673 calls, $0.2125 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T15:00 | 4 / 18 / 8 | cash |  |
| Breezy | 2026-12-22T15:00 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-22T15:00 | 5 / 20 / 5 | MSTR 73% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 2.66 | +12.17% | 10 |
| MFI reversion | BITX | 2.58 | +12.64% | 7 |
| RSI(14) reversion | BITX | 2.25 | +7.91% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |
| CCI reversion | AMZN | 2.10 | +1.81% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.52 | 19.52 | 0 | — | 7.31 | 2.51 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.43 | 2.05 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 4.20 | 0.78 | -20.87 | 26 |
| 4 | Gap and go | momentum | 103.47 | 3.46 | 306 | 35.9 | 13.00 | 3.72 | -4.07 | 214 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -0.76 | -0.14 | -10.18 | 0 |
| 6 | Copy: Insider buying | copy | 102.43 | 2.43 | 88 | 45.5 | 16.63 | 2.28 | -13.58 | 68 |
| 7 | Three white soldiers · 1h | momentum | 101.59 | 1.59 | 36 | 27.8 | 5.96 | 1.51 | -3.43 | 20 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 101.51 | 1.51 | 0 | — | 2.59 | 0.65 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.81 | -2.19 | 0 | — | -5.92 | -1.28 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.82 | -4.18 | 234 | 34.6 | -4.42 | -3.07 | -6.78 | 38 |
| 13 | Agent (rotation) | meta | 95.72 | -4.28 | 389 | 35.7 | -2.59 | -0.58 | -9.40 | 241 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.10 | -5.90 | 0 | — | -6.68 | -1.19 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.92 | -8.09 | 60 | 25.0 | -12.42 | -1.64 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.27 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.12 | -14.88 | 658 | 36.3 | -6.79 | -1.94 | -10.11 | 485 |
| 20 | Squeeze breakout · 1h | breakout | 84.13 | -15.87 | 107 | 22.4 | -7.28 | -2.08 | -12.68 | 55 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.66 | -1.27 | -26.65 | 3 |
| 22 | Trend pullback · 1h | trend | 80.59 | -19.41 | 150 | 20.7 | -12.50 | -4.90 | -12.73 | 32 |
| 23 | Agent (aggressive) | meta | 79.88 | -20.11 | 166 | 41.0 | -5.87 | -1.56 | -10.59 | 82 |
| 24 | Daily: Bullish score | daily | 79.77 | -20.23 | 28 | 21.4 | -13.25 | -3.49 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.42 | -21.59 | 3 | 0.0 | -11.72 | -1.05 | -27.46 | 1 |
| 26 | Agent | meta | 76.06 | -23.94 | 361 | 39.9 | -18.94 | -3.97 | -23.03 | 194 |
| 27 | Opening range 15m | breakout | 75.29 | -24.71 | 850 | 34.4 | -16.10 | -4.29 | -18.25 | 639 |
| 28 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 243 | 39.9 | -24.08 | -4.32 | -24.26 | 132 |
| 29 | Parabolic SAR · 1h | trend | 72.52 | -27.48 | 302 | 29.1 | -30.62 | -5.24 | -34.45 | 190 |
| 30 | Volume breakout · 1h | breakout | 72.50 | -27.50 | 264 | 36.0 | -14.09 | -5.71 | -15.97 | 58 |
| 31 | Keltner breakout · 1h | breakout | 70.68 | -29.32 | 206 | 28.2 | -22.81 | -4.58 | -29.48 | 146 |
| 32 | Connors RSI(2) · 1h | reversion | 69.59 | -30.41 | 317 | 39.1 | -14.16 | -6.79 | -14.71 | 85 |
| 33 | ADX DI cross · 1h | trend | 69.29 | -30.71 | 368 | 21.2 | -36.57 | -5.74 | -40.53 | 303 |
| 34 | Ichimoku · 1h | trend | 67.57 | -32.43 | 148 | 14.9 | -22.98 | -5.42 | -23.11 | 94 |
| 35 | MACD zero-line · 1h | trend | 67.15 | -32.85 | 262 | 25.6 | -21.13 | -3.98 | -27.93 | 172 |
| 36 | Donchian 55/20 · 1h | breakout | 66.86 | -33.14 | 129 | 14.0 | -28.28 | -6.98 | -29.01 | 88 |
| 37 | Bollinger breakout · 1h | breakout | 66.78 | -33.22 | 288 | 28.1 | -26.15 | -4.93 | -32.89 | 196 |
| 38 | Supertrend · 1h | trend | 65.58 | -34.42 | 284 | 23.2 | -32.66 | -5.03 | -36.19 | 198 |
| 39 | Daily: Momentum burst | daily | 65.49 | -34.52 | 41 | 14.6 | -35.98 | -4.63 | -38.38 | 36 |
| 40 | RSI momentum · 1h | momentum | 64.23 | -35.77 | 262 | 17.9 | -30.89 | -5.73 | -35.60 | 177 |
| 41 | Donchian 20/10 · 1h | breakout | 63.48 | -36.52 | 247 | 19.8 | -30.09 | -5.19 | -35.20 | 179 |
| 42 | Max aggression: 1-day momentum | meta | 61.82 | -38.18 | 47 | 29.8 | -27.63 | -0.75 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 61.20 | -38.80 | 613 | 38.2 | -36.09 | -3.56 | -40.96 | 437 |
| 44 | EMA 20/50 cross · 1h | trend | 60.86 | -39.14 | 181 | 11.0 | -27.68 | -5.58 | -30.90 | 112 |
| 45 | Heikin-Ashi · 1h | trend | 59.88 | -40.12 | 779 | 26.2 | -35.55 | -5.17 | -39.32 | 595 |
| 46 | Hold BTC | benchmark | 58.31 | -41.70 | 7 | 14.3 | -46.38 | -5.19 | -51.56 | 1 |
| 47 | ROC + volume · 1h | momentum | 58.21 | -41.80 | 623 | 28.7 | -33.61 | -5.12 | -39.90 | 314 |
| 48 | Triple EMA stack · 1h | trend | 57.17 | -42.83 | 242 | 15.3 | -30.79 | -6.11 | -33.59 | 149 |
| 49 | Max aggression: 5-day momentum ⏸ | meta | 55.95 | -44.05 | 38 | 34.2 | -58.87 | -2.32 | -67.77 | 24 |
| 50 | EMA 9/21 cross · 1h | trend | 55.78 | -44.22 | 399 | 14.3 | -34.31 | -5.78 | -38.65 | 284 |
| 51 | OBV trend · 1h | momentum | 54.97 | -45.03 | 469 | 19.6 | -39.91 | -8.34 | -41.33 | 207 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.69 | -8.63 | -61.10 | 656 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.69 | -8.63 | -56.85 | 597 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -34.26 | -98.93 | 5380 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.82 | -26.23 | -83.85 | 1338 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.33 | -36.78 | -92.35 | 2215 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.61 | -24.85 | -89.63 | 1801 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.83 | -28.42 | -88.87 | 2105 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.78 | -21.70 | -81.79 | 1725 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.53 | -38.39 | -97.53 | 3252 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.60 | -38.97 | -95.60 | 3177 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.00 | -31.58 | -92.00 | 2169 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.43 | -27.09 | -77.47 | 1463 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -49.03 | -99.74 | 6150 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.56 | -6.64 | -52.69 | 479 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.30 | -28.28 | -91.30 | 2364 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.94 | -31.90 | -92.95 | 2954 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -55.94 | -99.77 | 5774 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.35 | -36.10 | -92.36 | 2090 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.30 | -23.07 | -53.30 | 651 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.82 | -25.89 | -84.82 | 1863 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.17 | -9.22 | -58.53 | 1134 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.12 | -44.26 | -96.13 | 3019 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -43.46 | -4.95 | -44.10 | 211 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.12 | -6.32 | -50.55 | 481 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -50.93 | -99.19 | 4971 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.98 | -20.10 | -69.07 | 1210 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.76 | -37.14 | -93.77 | 2600 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.33 | -4.02 | -45.17 | 272 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.08 | -4.47 | -42.86 | 418 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.86 | -29.96 | -82.86 | 1551 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -54.87 | -99.74 | 6234 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.81 | -28.10 | -92.83 | 2480 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.00 | -22.34 | -87.02 | 1958 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.70 | -27.79 | -91.75 | 2096 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -46.52 | -98.44 | 3981 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.88 | -41.92 | -90.90 | 2216 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.95 | -29.52 | -66.95 | 805 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.96 | -16.80 | -64.96 | 1064 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.77 | -16.98 | -87.91 | 1836 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -44.69 | -98.32 | 4301 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -96.21 | -99.90 | 7782 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.48 | -4.33 | -42.06 | 195 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.76 | -4.81 | -44.58 | 266 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T15:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 2.94 | — | entry signal |
| 2026-12-22T15:00 | Opening range 15m | buy | NVDA | 18.83 | — | entry signal |
| 2026-12-22T14:55 | Day trade: Stocks in Play ORB | buy | BITX | 23.93 | — | entry |
| 2026-12-22T14:55 | Day trade: Stocks in Play ORB | sell | LABU | 23.85 | -0.10 | target is flat |
| 2026-12-22T14:55 | Keltner breakout · 1h | sell | COIN | 8.74 | -0.14 | stop-loss |
| 2026-12-22T14:55 | Opening range 15m | buy | SQQQ | 18.85 | — | entry signal |
| 2026-12-22T14:50 | Agent (rotation) | buy | SQQQ | 7.98 | — | entry |
| 2026-12-22T14:50 | Day trade: Stocks in Play ORB | buy | LABU | 23.95 | — | entry |
| 2026-12-22T14:50 | Gap and go | buy | SQQQ | 25.88 | — | entry signal |
| 2026-12-22T14:44 | Copy: Insider buying | buy | KNOP | 3.79 | — | entry |
| 2026-12-22T14:40 | Volume breakout · 1h | sell | META | 5.30 | 0.06 | target is flat |
| 2026-12-22T14:35 | Max aggression: 5-day momentum | sell | TECL | 55.95 | -5.48 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-22T14:35 | Max aggression: 1-day momentum | buy | SQQQ | 61.64 | — | entry |
| 2026-12-22T14:35 | Max aggression: 1-day momentum | sell | TSLA | 61.64 | -2.59 | target is flat |
| 2026-12-22T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | SQQQ | 91.64 | — | entry |
| 2026-12-22T14:35 | VWAP reversion · 1h | sell | NVDA | 17.57 | -0.85 | stop-loss |
| 2026-12-22T14:35 | VWAP reversion · 1h | sell | GOOGL | 18.20 | -0.21 | target is flat |
| 2026-12-22T14:35 | Volume breakout · 1h | buy | QQQ | 3.79 | — | rebalance up |
| 2026-12-22T14:35 | Volume breakout · 1h | sell | TSLA | 5.17 | -0.05 | target is flat |
| 2026-12-22T14:35 | Volume breakout · 1h | sell | TQQQ | 5.04 | -0.18 | target is flat |
| 2026-12-22T14:35 | Keltner breakout · 1h | buy | UPRO | 5.05 | — | rebalance up |
| 2026-12-22T14:35 | Keltner breakout · 1h | buy | TNA | 4.64 | — | rebalance up |
| 2026-12-22T14:35 | Keltner breakout · 1h | buy | SPY | 5.11 | — | rebalance up |
| 2026-12-22T14:35 | Keltner breakout · 1h | buy | META | 5.05 | — | rebalance up |
| 2026-12-22T14:35 | Keltner breakout · 1h | buy | IWM | 4.70 | — | rebalance up |
| 2026-12-22T14:35 | Keltner breakout · 1h | buy | COIN | 4.64 | — | rebalance up |
| 2026-12-22T14:35 | Keltner breakout · 1h | buy | AMZN | 5.01 | — | rebalance up |
| 2026-12-22T14:35 | Keltner breakout · 1h | buy | AAPL | 4.60 | — | rebalance up |
| 2026-12-22T14:35 | Keltner breakout · 1h | sell | TQQQ | 3.85 | 0.14 | stop-loss |
| 2026-12-22T14:35 | Keltner breakout · 1h | sell | TECL | 3.78 | 0.07 | stop-loss |
| 2026-12-22T14:35 | Keltner breakout · 1h | sell | QQQ | 3.74 | 0.03 | stop-loss |
| 2026-12-22T14:35 | Keltner breakout · 1h | sell | NVDA | 3.74 | 0.04 | stop-loss |
| 2026-12-22T14:35 | Keltner breakout · 1h | sell | MSFT | 4.27 | 0.12 | stop-loss |
| 2026-12-22T14:35 | Keltner breakout · 1h | sell | AMD | 3.54 | 0.18 | stop-loss |
| 2026-12-22T14:35 | Bollinger breakout · 1h | buy | UPRO | 3.99 | — | rebalance up |
| 2026-12-22T14:35 | Bollinger breakout · 1h | buy | TNA | 5.99 | — | rebalance up |
| 2026-12-22T14:35 | Bollinger breakout · 1h | buy | SPY | 6.05 | — | rebalance up |
| 2026-12-22T14:35 | Bollinger breakout · 1h | buy | META | 5.99 | — | rebalance up |
| 2026-12-22T14:35 | Bollinger breakout · 1h | buy | IWM | 5.65 | — | rebalance up |
| 2026-12-22T14:35 | Bollinger breakout · 1h | buy | AMZN | 5.95 | — | rebalance up |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
