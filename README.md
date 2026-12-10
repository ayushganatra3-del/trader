# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T18:50:05.000151+00:00 · 91941 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.70 (-25.30%)

Closed trades 321, win rate 37.7%, fees £8.19, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 14.97 | +0.02 |
| LABU | 14.85 | -0.12 |
| PLTR | 29.89 | -0.27 |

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

Today: 35895 decisions in 3339 calls, $0.4497 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T18:50 | 6 / 17 / 7 | NVDA 17% |  |
| Breezy | 2026-12-10T18:50 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-10T18:50 | 5 / 23 / 2 | COIN 59% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.51 | 14.51 | 0 | — | 9.46 | 3.12 | -5.59 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.56 | 1.81 | -14.37 | 28 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 108.71 | 8.71 | 47 | 40.4 | 3.06 | 0.70 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 102.80 | 2.79 | 0 | — | 1.63 | 0.58 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.67 | 1.67 | 266 | 32.3 | 9.75 | 3.11 | -4.07 | 201 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.69 | -1.31 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.03 | -4.73 | -6.01 | 1 |
| 11 | Copy: Insider buying | copy | 94.81 | -5.18 | 77 | 48.1 | 1.48 | 0.42 | -13.09 | 71 |
| 12 | Hold SPY | benchmark | 94.01 | -5.99 | 0 | — | -9.34 | -2.32 | -11.46 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -7.80 | -7.03 | -8.19 | 45 |
| 14 | Agent (rotation) | meta | 91.00 | -9.00 | 325 | 32.9 | -1.57 | -0.35 | -8.69 | 235 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.41 | -24.11 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.67 | -10.33 | 0 | — | -13.41 | -2.75 | -16.07 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.60 | -12.40 | 130 | 22.3 | -3.03 | -2.15 | -7.44 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.18 | -4.68 | -17.19 | 1 |
| 20 | Opening range 30m | breakout | 86.73 | -13.27 | 577 | 35.0 | -3.04 | -0.76 | -10.11 | 490 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -13.88 | -5.00 | -14.50 | 57 |
| 23 | Daily: Bullish score | daily | 80.34 | -19.66 | 26 | 23.1 | -17.48 | -4.44 | -18.05 | 18 |
| 24 | Agent (aggressive) | meta | 79.70 | -20.30 | 147 | 38.8 | -5.14 | -1.38 | -11.99 | 97 |
| 25 | Opening range 15m | breakout | 76.76 | -23.24 | 755 | 32.8 | -15.33 | -3.96 | -17.19 | 655 |
| 26 | VWAP reversion · 1h | reversion | 75.77 | -24.23 | 214 | 40.2 | -23.67 | -4.23 | -25.16 | 151 |
| 27 | Agent | meta | 74.70 | -25.30 | 321 | 37.7 | -22.01 | -4.72 | -23.45 | 225 |
| 28 | Connors RSI(2) · 1h | reversion | 73.06 | -26.94 | 278 | 39.6 | -16.82 | -6.81 | -18.07 | 71 |
| 29 | Parabolic SAR · 1h | trend | 72.19 | -27.81 | 272 | 30.1 | -28.48 | -6.08 | -28.78 | 192 |
| 30 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -20.49 | -9.00 | -20.60 | 56 |
| 31 | Max aggression: 5-day momentum ⏸ | meta | 71.16 | -28.84 | 32 | 37.5 | -59.72 | -2.82 | -67.33 | 22 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 70.63 | -29.37 | 3 | 0.0 | -23.08 | -2.65 | -30.09 | 1 |
| 33 | Keltner breakout · 1h | breakout | 69.01 | -30.99 | 178 | 24.7 | -31.11 | -7.24 | -31.11 | 144 |
| 34 | Donchian 55/20 · 1h | breakout | 68.96 | -31.04 | 115 | 13.0 | -31.89 | -7.96 | -32.26 | 79 |
| 35 | Ichimoku · 1h | trend | 68.95 | -31.05 | 140 | 15.0 | -27.64 | -6.73 | -27.65 | 95 |
| 36 | ADX DI cross · 1h | trend | 67.60 | -32.40 | 330 | 21.2 | -41.94 | -7.26 | -41.99 | 307 |
| 37 | Daily: Momentum burst | daily | 65.98 | -34.02 | 36 | 16.7 | -36.04 | -4.88 | -36.22 | 31 |
| 38 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -61.34 | -3.92 | -63.11 | 36 |
| 39 | Supertrend · 1h | trend | 64.80 | -35.20 | 263 | 21.7 | -38.69 | -6.56 | -38.75 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 62.18 | -37.82 | 258 | 24.8 | -36.65 | -9.02 | -36.65 | 196 |
| 41 | RSI momentum · 1h | momentum | 61.54 | -38.47 | 242 | 16.9 | -40.41 | -8.10 | -41.47 | 186 |
| 42 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -33.00 | -7.78 | -33.00 | 188 |
| 43 | Donchian 20/10 · 1h | breakout | 60.67 | -39.33 | 227 | 19.4 | -38.64 | -7.55 | -39.43 | 182 |
| 44 | Stochastic reversion · 1h | reversion | 60.57 | -39.43 | 516 | 37.2 | -38.92 | -3.98 | -40.74 | 434 |
| 45 | Hold BTC | benchmark | 60.51 | -39.49 | 6 | 0.0 | -42.57 | -4.82 | -51.56 | 1 |
| 46 | EMA 20/50 cross · 1h | trend | 59.53 | -40.47 | 166 | 9.0 | -35.67 | -8.42 | -35.83 | 115 |
| 47 | Heikin-Ashi · 1h | trend | 59.42 | -40.58 | 687 | 25.2 | -42.44 | -7.29 | -43.82 | 600 |
| 48 | OBV trend · 1h | momentum | 57.63 | -42.37 | 412 | 19.2 | -41.66 | -9.53 | -42.07 | 205 |
| 49 | Triple EMA stack · 1h | trend | 57.28 | -42.72 | 216 | 14.4 | -39.72 | -9.16 | -40.14 | 151 |
| 50 | ROC + volume · 1h | momentum | 57.18 | -42.82 | 557 | 27.1 | -39.32 | -7.07 | -39.73 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 56.39 | -43.61 | 367 | 13.9 | -40.16 | -8.13 | -40.42 | 288 |
| 52 | MACD cross · 1h | trend | 52.97 | -47.03 | 590 | 22.5 | -53.42 | -8.27 | -55.11 | 493 |
| 53 | MFI reversion · 1h | reversion | 52.68 | -47.31 | 655 | 32.5 | -40.07 | -5.67 | -43.46 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.88 | -9.24 | -58.11 | 679 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.67 | -9.50 | -58.71 | 581 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -37.45 | -99.01 | 5358 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.81 | -29.68 | -83.93 | 1377 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.40 | -41.51 | -93.44 | 2315 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.76 | -26.14 | -90.85 | 1847 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.58 | -30.16 | -89.67 | 2153 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.58 | -25.81 | -85.58 | 1777 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -42.73 | -97.88 | 3320 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.97 | -42.66 | -95.97 | 3199 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.55 | -32.60 | -92.69 | 2158 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.63 | -29.11 | -78.89 | 1486 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.24 | -99.74 | 6274 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.96 | -32.42 | -92.96 | 2436 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.69 | -35.44 | -93.71 | 2983 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.19 | -99.78 | 5877 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.48 | -37.18 | -92.48 | 2131 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.00 | -18.43 | -50.00 | 650 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.57 | -22.73 | -81.69 | 1731 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.17 | -11.36 | -59.66 | 1129 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.72 | -47.22 | -96.73 | 3044 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -25.25 | -2.89 | -35.06 | 180 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.84 | -7.11 | -50.58 | 492 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -55.05 | -99.20 | 5102 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.44 | -21.59 | -70.52 | 1193 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.26 | -38.27 | -94.26 | 2624 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.09 | -4.76 | -43.27 | 437 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.97 | -4.69 | -47.98 | 260 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.76 | -28.77 | -82.91 | 1569 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.54 | -99.76 | 6411 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.99 | -29.65 | -92.99 | 2508 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.23 | -21.65 | -86.25 | 2040 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.94 | -28.37 | -91.95 | 2137 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -48.19 | -98.37 | 4020 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.67 | -42.55 | -90.67 | 2206 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.27 | -27.37 | -66.27 | 754 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.29 | -20.13 | -68.66 | 1086 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.47 | -16.78 | -86.49 | 1831 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -47.07 | -98.32 | 4415 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.32 | -99.92 | 7926 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.34 | -5.22 | -46.02 | 291 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T18:45 | Agent | buy | PLTR | 15.08 | — | rebalance up |
| 2026-12-10T18:45 | OBV trend · 1h | buy | META | 14.41 | — | entry |
| 2026-12-10T18:35 | Agent (aggressive) | buy | AMZN | 39.83 | — | following Stochastic reversion |
| 2026-12-10T18:35 | Agent | buy | AMZN | 14.95 | — | following Stochastic reversion |
| 2026-12-10T18:30 | Stochastic reversion · 1h | buy | LABU | 3.06 | — | entry signal |
| 2026-12-10T18:30 | Stochastic reversion · 1h | sell | NVDA | 3.06 | -0.08 | rebalance down |
| 2026-12-10T18:30 | Keltner breakout · 1h | buy | SQQQ | 17.26 | — | entry signal |
| 2026-12-10T18:30 | Bollinger breakout · 1h | buy | SQQQ | 15.55 | — | entry signal |
| 2026-12-10T18:30 | OBV trend · 1h | sell | PLTR | 14.19 | -0.21 | exit signal |
| 2026-12-10T18:30 | Supertrend · 1h | buy | SQQQ | 4.27 | — | rebalance up |
| 2026-12-10T18:30 | Supertrend · 1h | buy | PLTR | 4.75 | — | rebalance up |
| 2026-12-10T18:30 | Supertrend · 1h | buy | META | 4.93 | — | rebalance up |
| 2026-12-10T18:30 | Supertrend · 1h | sell | MSTR | 10.63 | -0.45 | exit signal |
| 2026-12-10T18:30 | Triple EMA stack · 1h | sell | META | 14.14 | -0.33 | exit signal |
| 2026-12-10T18:30 | EMA 9/21 cross · 1h | sell | META | 13.88 | -0.24 | exit signal |
| 2026-12-10T18:05 | Agent | buy | LABU | 14.96 | — | following Stochastic reversion |
| 2026-12-10T18:05 | ROC + volume · 1h | sell | PLTR | 13.95 | -0.37 | stop-loss |
| 2026-12-10T18:05 | MACD cross · 1h | buy | TSLA | 2.94 | — | rebalance up |
| 2026-12-10T18:05 | MACD cross · 1h | buy | SQQQ | 3.36 | — | rebalance up |
| 2026-12-10T18:05 | MACD cross · 1h | sell | AMD | 5.26 | -0.11 | stop-loss |
| 2026-12-10T18:00 | VWAP reversion · 1h | sell | MSFT | 18.80 | -0.31 | stop-loss |
| 2026-12-10T17:55 | OBV trend · 1h | sell | META | 14.25 | -0.12 | target is flat |
| 2026-12-10T17:30 | Agent | sell | PLTR | 14.98 | -0.08 | rebalance down |
| 2026-12-10T17:30 | Stochastic reversion · 1h | buy | XRP-USD | 3.41 | — | rebalance up |
| 2026-12-10T17:30 | Stochastic reversion · 1h | buy | TNA | 6.77 | — | entry signal |
| 2026-12-10T17:30 | Stochastic reversion · 1h | buy | IWM | 6.77 | — | entry signal |
| 2026-12-10T17:30 | Stochastic reversion · 1h | sell | SOL-USD | 3.38 | -0.04 | rebalance down |
| 2026-12-10T17:30 | Stochastic reversion · 1h | sell | META | 3.23 | 0.00 | rebalance down |
| 2026-12-10T17:30 | Stochastic reversion · 1h | sell | ETH-USD | 3.51 | 0.01 | rebalance down |
| 2026-12-10T17:30 | Stochastic reversion · 1h | sell | DOGE-USD | 3.42 | -0.02 | rebalance down |
| 2026-12-10T17:30 | Stochastic reversion · 1h | sell | BTC-USD | 3.40 | -0.03 | rebalance down |
| 2026-12-10T17:30 | Donchian 55/20 · 1h | buy | SQQQ | 17.14 | — | entry signal |
| 2026-12-10T17:30 | Heikin-Ashi · 1h | buy | SQQQ | 14.78 | — | entry signal |
| 2026-12-10T17:30 | MACD cross · 1h | buy | NVDA | 3.21 | — | rebalance up |
| 2026-12-10T17:30 | MACD cross · 1h | buy | MSTR | 3.06 | — | rebalance up |
| 2026-12-10T17:30 | MACD cross · 1h | buy | ETHU | 4.07 | — | rebalance up |
| 2026-12-10T17:30 | MACD cross · 1h | buy | BITX | 4.23 | — | rebalance up |
| 2026-12-10T17:30 | MACD cross · 1h | sell | PLTR | 5.93 | 0.06 | exit signal |
| 2026-12-10T17:30 | MACD cross · 1h | sell | COIN | 4.75 | -0.02 | exit signal |
| 2026-12-10T17:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | SQQQ | 106.30 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 18:50:05.000151+00:00 -> 2026-12-10 19:00:05.000151+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
