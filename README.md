# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T15:30:05.000130+00:00 · 89093 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.31 (-24.69%)

Closed trades 300, win rate 37.3%, fees £7.84, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 15.08 | +0.05 |
| TSLA | 29.95 | -0.26 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-08 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-07)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 32.44 · VIX 23.26 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.7, META 5.3, LABU 4.9, PLTR 4.2, AAPL 3.5, TSLA 2.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 2160 decisions in 72 calls, $0.0253 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-08T15:30 | 0 / 16 / 14 | cash |  |
| Breezy | 2026-12-08T15:30 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-08T15:30 | 2 / 23 / 5 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.37 | +1.83% | 10 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Z-score reversion | TSLA | 2.32 | +2.38% | 6 |
| Bollinger reversion | TSLA | 2.22 | +2.46% | 9 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 118.36 | 18.36 | 31 | 61.3 | 18.66 | 2.85 | -8.10 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.53 | 16.53 | 0 | — | 13.99 | 4.58 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 1.97 | 0.51 | -9.11 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.16 | 5.16 | 0 | — | 5.00 | 1.31 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.38 | 2.43 | -4.07 | 203 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.33 | -2.67 | 0 | — | -1.26 | -0.13 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.20 | -5.59 | 24 |
| 10 | Copy: Insider buying | copy | 96.20 | -3.80 | 75 | 49.3 | 3.69 | 0.77 | -13.09 | 69 |
| 11 | Hold SPY | benchmark | 95.74 | -4.26 | 0 | — | -7.04 | -1.76 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.46 | -4.94 | -6.77 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.07 | -4.93 | 50 | 26.0 | -5.99 | -0.70 | -20.12 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -6.21 | -7.55 | -6.38 | 44 |
| 15 | Copy: Congress Democrats (NANC) | copy | 92.23 | -7.78 | 0 | — | -10.77 | -2.19 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 92.06 | -7.93 | 309 | 34.6 | -1.87 | -0.42 | -7.23 | 222 |
| 17 | Opening range 30m | breakout | 88.93 | -11.07 | 560 | 36.1 | -1.00 | -0.21 | -10.11 | 506 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.14 | -8.01 | -11.96 | 21 |
| 19 | Trend pullback · 1h | trend | 87.31 | -12.69 | 128 | 22.7 | -4.09 | -3.22 | -6.62 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.46 | -4.94 | -19.35 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.72 | -17.28 | 92 | 21.7 | -12.81 | -4.66 | -14.89 | 55 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.24 | -4.37 | -18.00 | 17 |
| 24 | Opening range 15m | breakout | 78.66 | -21.34 | 734 | 33.5 | -13.64 | -3.61 | -18.20 | 670 |
| 25 | Agent (aggressive) | meta | 78.64 | -21.36 | 136 | 37.5 | -9.58 | -2.50 | -13.17 | 92 |
| 26 | Max aggression: 5-day momentum | meta | 77.32 | -22.68 | 30 | 40.0 | -51.59 | -2.10 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.62 | -24.38 | 207 | 39.1 | -23.63 | -4.29 | -25.68 | 149 |
| 28 | Agent | meta | 75.31 | -24.69 | 300 | 37.3 | -22.69 | -5.06 | -24.24 | 208 |
| 29 | Volume breakout · 1h | breakout | 74.37 | -25.63 | 227 | 34.4 | -17.61 | -7.75 | -19.19 | 57 |
| 30 | Parabolic SAR · 1h | trend | 73.74 | -26.26 | 257 | 30.0 | -27.74 | -5.95 | -28.24 | 192 |
| 31 | Connors RSI(2) · 1h | reversion | 72.36 | -27.64 | 274 | 39.4 | -17.35 | -7.23 | -17.83 | 71 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 71.56 | -28.44 | 3 | 0.0 | -20.71 | -2.33 | -30.17 | 1 |
| 33 | ADX DI cross · 1h | trend | 71.47 | -28.53 | 311 | 21.9 | -36.69 | -6.30 | -37.84 | 288 |
| 34 | Ichimoku · 1h | trend | 71.27 | -28.73 | 133 | 15.8 | -26.54 | -6.56 | -26.86 | 102 |
| 35 | Keltner breakout · 1h | breakout | 71.09 | -28.91 | 170 | 25.3 | -28.54 | -6.52 | -28.61 | 144 |
| 36 | Donchian 55/20 · 1h | breakout | 69.90 | -30.09 | 112 | 13.4 | -32.65 | -7.97 | -32.69 | 81 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 69.78 | -30.22 | 40 | 27.5 | -55.94 | -3.37 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.70 | -32.30 | 35 | 17.1 | -34.27 | -4.60 | -35.06 | 28 |
| 39 | Supertrend · 1h | trend | 65.82 | -34.18 | 253 | 21.7 | -37.31 | -6.54 | -37.73 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 65.73 | -34.27 | 245 | 25.7 | -32.18 | -7.92 | -33.53 | 188 |
| 41 | MACD zero-line · 1h | trend | 63.19 | -36.81 | 229 | 21.8 | -33.15 | -7.89 | -34.37 | 187 |
| 42 | RSI momentum · 1h | momentum | 63.14 | -36.87 | 231 | 17.7 | -39.89 | -8.05 | -39.98 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 62.95 | -37.05 | 215 | 20.0 | -35.54 | -6.90 | -37.06 | 179 |
| 44 | EMA 20/50 cross · 1h | trend | 61.12 | -38.88 | 157 | 8.9 | -37.39 | -9.75 | -37.44 | 120 |
| 45 | OBV trend · 1h | momentum | 61.01 | -38.99 | 387 | 19.1 | -40.22 | -9.39 | -40.33 | 198 |
| 46 | Heikin-Ashi · 1h | trend | 60.15 | -39.84 | 658 | 24.5 | -42.64 | -7.33 | -44.55 | 602 |
| 47 | ROC + volume · 1h | momentum | 59.80 | -40.20 | 528 | 27.8 | -36.35 | -6.46 | -36.67 | 314 |
| 48 | Triple EMA stack · 1h | trend | 59.79 | -40.21 | 204 | 14.2 | -39.17 | -9.24 | -39.36 | 145 |
| 49 | Stochastic reversion · 1h | reversion | 59.42 | -40.59 | 495 | 36.8 | -45.04 | -4.98 | -45.90 | 438 |
| 50 | Hold BTC | benchmark | 59.30 | -40.70 | 6 | 0.0 | -44.32 | -5.41 | -51.56 | 1 |
| 51 | EMA 9/21 cross · 1h | trend | 58.05 | -41.95 | 354 | 14.1 | -40.47 | -8.22 | -41.38 | 289 |
| 52 | MACD cross · 1h | trend | 53.43 | -46.57 | 567 | 22.2 | -51.82 | -8.33 | -55.50 | 486 |
| 53 | MFI reversion · 1h | reversion | 52.43 | -47.57 | 632 | 32.0 | -40.47 | -5.80 | -44.67 | 188 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.07 | -9.68 | -59.17 | 681 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.09 | -9.91 | -59.18 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.97 | -37.52 | -98.97 | 5377 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.78 | -29.26 | -82.83 | 1358 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.16 | -41.06 | -93.17 | 2310 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.97 | -26.85 | -90.98 | 1855 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.41 | -29.53 | -89.41 | 2165 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.99 | -24.64 | -86.01 | 1816 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.86 | -42.30 | -97.86 | 3321 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.90 | -42.14 | -95.90 | 3200 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.78 | -34.75 | -92.79 | 2166 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.05 | -28.68 | -79.07 | 1491 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.64 | -99.74 | 6220 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.50 | -31.80 | -92.51 | 2433 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.67 | -33.72 | -93.70 | 3008 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.07 | -99.78 | 5909 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.40 | -37.19 | -92.40 | 2133 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.54 | -18.86 | -50.68 | 655 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.30 | -21.68 | -80.51 | 1712 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.17 | -11.38 | -59.95 | 1138 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -47.62 | -96.78 | 3063 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.01 | -4.83 | -40.28 | 224 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.76 | -8.09 | -50.94 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.82 | -99.23 | 5076 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.12 | -21.42 | -70.19 | 1187 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.82 | -37.93 | -93.82 | 2611 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.47 | -4.92 | -47.83 | 268 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -44.94 | -5.41 | -44.96 | 451 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.11 | -28.02 | -82.11 | 1584 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -61.24 | -99.76 | 6408 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.99 | -29.37 | -92.99 | 2501 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.12 | -21.02 | -86.15 | 2045 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.18 | -28.22 | -92.26 | 2140 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.86 | -98.37 | 4024 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.31 | -41.48 | -90.31 | 2195 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.87 | -26.82 | -65.87 | 749 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.04 | -19.53 | -68.08 | 1091 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.30 | -17.10 | -87.03 | 1828 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -47.64 | -98.25 | 4389 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -92.97 | -99.92 | 8030 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.67 | -5.82 | -47.87 | 288 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T15:30 | MFI reversion · 1h | buy | TQQQ | 5.54 | — | entry signal |
| 2026-12-08T15:30 | MFI reversion · 1h | buy | QQQ | 10.49 | — | entry signal |
| 2026-12-08T15:30 | MFI reversion · 1h | buy | BITX | 10.49 | — | entry signal |
| 2026-12-08T15:30 | Stochastic reversion · 1h | buy | UPRO | 3.96 | — | entry |
| 2026-12-08T15:30 | Stochastic reversion · 1h | sell | AAPL | 5.53 | 0.01 | exit signal |
| 2026-12-08T15:30 | Connors RSI(2) · 1h | buy | SQQQ | 18.09 | — | entry signal |
| 2026-12-08T15:30 | Volume breakout · 1h | buy | META | 18.60 | — | entry signal |
| 2026-12-08T15:30 | Volume breakout · 1h | sell | SQQQ | 19.20 | 0.70 | exit signal |
| 2026-12-08T15:30 | Squeeze breakout · 1h | buy | AAPL | 20.68 | — | entry signal |
| 2026-12-08T15:30 | Donchian 55/20 · 1h | buy | META | 17.48 | — | entry signal |
| 2026-12-08T15:30 | Donchian 20/10 · 1h | buy | META | 15.29 | — | entry signal |
| 2026-12-08T15:30 | Donchian 20/10 · 1h | buy | AAPL | 15.74 | — | entry signal |
| 2026-12-08T15:30 | OBV trend · 1h | buy | PLTR | 15.20 | — | entry signal |
| 2026-12-08T15:30 | RSI momentum · 1h | buy | PLTR | 9.50 | — | entry signal |
| 2026-12-08T15:30 | RSI momentum · 1h | buy | AAPL | 12.63 | — | entry signal |
| 2026-12-08T15:30 | RSI momentum · 1h | sell | XRP-USD | 3.17 | -0.00 | rebalance down |
| 2026-12-08T15:30 | RSI momentum · 1h | sell | META | 3.41 | 0.05 | rebalance down |
| 2026-12-08T15:30 | ROC + volume · 1h | buy | PLTR | 9.15 | — | entry signal |
| 2026-12-08T15:30 | ROC + volume · 1h | buy | MSFT | 11.96 | — | entry signal |
| 2026-12-08T15:30 | ROC + volume · 1h | buy | META | 11.96 | — | entry signal |
| 2026-12-08T15:30 | ROC + volume · 1h | buy | AMZN | 11.96 | — | entry signal |
| 2026-12-08T15:30 | Trend pullback · 1h | buy | PLTR | 21.83 | — | entry signal |
| 2026-12-08T15:30 | Heikin-Ashi · 1h | buy | MSFT | 15.04 | — | entry signal |
| 2026-12-08T15:30 | Heikin-Ashi · 1h | sell | MSTR | 14.04 | -0.59 | exit signal |
| 2026-12-08T15:30 | Heikin-Ashi · 1h | sell | COIN | 15.30 | -0.05 | exit signal |
| 2026-12-08T15:30 | Ichimoku · 1h | buy | META | 17.82 | — | entry signal |
| 2026-12-08T15:30 | ADX DI cross · 1h | buy | PLTR | 11.89 | — | entry signal |
| 2026-12-08T15:30 | ADX DI cross · 1h | buy | MSFT | 11.92 | — | entry signal |
| 2026-12-08T15:30 | ADX DI cross · 1h | sell | XRP-USD | 5.88 | -0.08 | rebalance down |
| 2026-12-08T15:30 | ADX DI cross · 1h | sell | SQQQ | 5.76 | 0.10 | rebalance down |
| 2026-12-08T15:30 | ADX DI cross · 1h | sell | META | 6.15 | 0.08 | rebalance down |
| 2026-12-08T15:30 | ADX DI cross · 1h | sell | AAPL | 6.02 | 0.03 | rebalance down |
| 2026-12-08T15:30 | Parabolic SAR · 1h | buy | PLTR | 1.49 | — | entry signal |
| 2026-12-08T15:30 | Parabolic SAR · 1h | buy | AMZN | 10.54 | — | entry signal |
| 2026-12-08T15:30 | Supertrend · 1h | buy | PLTR | 8.20 | — | entry signal |
| 2026-12-08T15:30 | Supertrend · 1h | buy | MSFT | 8.23 | — | entry signal |
| 2026-12-08T15:30 | Supertrend · 1h | buy | AAPL | 8.23 | — | entry signal |
| 2026-12-08T15:30 | Supertrend · 1h | sell | XRP-USD | 4.97 | -0.04 | rebalance down |
| 2026-12-08T15:30 | Supertrend · 1h | sell | SQQQ | 4.81 | 0.15 | rebalance down |
| 2026-12-08T15:30 | Supertrend · 1h | sell | META | 5.16 | 0.08 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 15:30:05.000130+00:00 -> 2026-12-08 15:40:05.000130+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
