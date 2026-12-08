# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T17:00:05.000172+00:00 · 89181 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.06 (-24.95%)

Closed trades 303, win rate 37.3%, fees £7.88, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| QQQ | 15.06 | +0.03 |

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

Today: 10083 decisions in 336 calls, $0.1180 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-08T17:00 | 2 / 13 / 15 | cash |  |
| Breezy | 2026-12-08T17:00 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-08T17:00 | 2 / 21 / 7 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.37 | +1.83% | 10 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Z-score reversion | TSLA | 2.32 | +2.38% | 6 |
| MFI reversion | QQQ | 2.28 | +0.87% | 4 |
| Bollinger reversion | TSLA | 2.22 | +2.46% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 18.37 | 2.80 | -8.32 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.01 | 16.01 | 0 | — | 13.61 | 4.47 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 1.52 | 0.43 | -9.11 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.81 | 4.81 | 0 | — | 4.66 | 1.26 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.38 | 2.43 | -4.07 | 203 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.19 | -2.81 | 0 | — | -1.26 | -0.13 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.60 | -1.13 | -5.48 | 23 |
| 10 | Copy: Insider buying | copy | 96.31 | -3.69 | 75 | 49.3 | 3.92 | 0.81 | -13.09 | 69 |
| 11 | Hold SPY | benchmark | 95.52 | -4.48 | 0 | — | -7.20 | -1.79 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.61 | -4.94 | -6.77 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.82 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -6.17 | -7.54 | -6.19 | 44 |
| 15 | Agent (rotation) | meta | 92.10 | -7.90 | 309 | 34.6 | -1.80 | -0.40 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.63 | -8.37 | 0 | — | -10.26 | -2.10 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.75 | -11.25 | 560 | 36.1 | -1.16 | -0.26 | -10.11 | 507 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.14 | -8.01 | -11.96 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.03 | -3.18 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.86 | -4.94 | -19.35 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.65 | -17.35 | 92 | 21.7 | -12.84 | -4.55 | -14.95 | 56 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.77 | -4.37 | -17.96 | 17 |
| 24 | Agent (aggressive) | meta | 78.58 | -21.42 | 139 | 37.4 | -9.48 | -2.46 | -13.17 | 92 |
| 25 | Opening range 15m | breakout | 78.50 | -21.50 | 734 | 33.5 | -13.79 | -3.64 | -18.20 | 671 |
| 26 | Max aggression: 5-day momentum | meta | 77.30 | -22.70 | 30 | 40.0 | -51.53 | -2.10 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.42 | -24.58 | 208 | 39.4 | -23.85 | -4.34 | -25.68 | 148 |
| 28 | Agent | meta | 75.06 | -24.95 | 303 | 37.3 | -22.84 | -4.91 | -24.24 | 209 |
| 29 | Volume breakout · 1h | breakout | 74.37 | -25.63 | 229 | 34.5 | -18.16 | -7.98 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 73.57 | -26.43 | 260 | 29.6 | -27.34 | -5.86 | -28.02 | 191 |
| 31 | Connors RSI(2) · 1h | reversion | 72.35 | -27.65 | 274 | 39.4 | -17.35 | -7.24 | -17.86 | 70 |
| 32 | ADX DI cross · 1h | trend | 71.40 | -28.60 | 312 | 21.8 | -36.73 | -6.31 | -37.88 | 288 |
| 33 | Ichimoku · 1h | trend | 71.31 | -28.69 | 133 | 15.8 | -26.47 | -6.55 | -26.99 | 103 |
| 34 | Keltner breakout · 1h | breakout | 71.07 | -28.93 | 170 | 25.3 | -28.99 | -6.67 | -29.12 | 141 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 71.01 | -28.99 | 3 | 0.0 | -20.94 | -2.40 | -30.17 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 69.82 | -30.18 | 112 | 13.4 | -32.68 | -7.98 | -32.80 | 81 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 69.78 | -30.22 | 40 | 27.5 | -56.30 | -3.40 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.59 | -32.41 | 35 | 17.1 | -34.37 | -4.61 | -35.00 | 28 |
| 39 | Bollinger breakout · 1h | breakout | 65.71 | -34.29 | 245 | 25.7 | -32.21 | -7.93 | -33.57 | 186 |
| 40 | Supertrend · 1h | trend | 65.55 | -34.45 | 254 | 21.7 | -37.46 | -6.58 | -37.99 | 214 |
| 41 | MACD zero-line · 1h | trend | 63.23 | -36.77 | 229 | 21.8 | -33.11 | -7.88 | -34.40 | 188 |
| 42 | RSI momentum · 1h | momentum | 63.08 | -36.92 | 232 | 17.7 | -39.68 | -8.00 | -39.89 | 184 |
| 43 | Donchian 20/10 · 1h | breakout | 62.82 | -37.18 | 216 | 19.9 | -35.79 | -6.95 | -37.25 | 179 |
| 44 | OBV trend · 1h | momentum | 60.91 | -39.09 | 390 | 19.5 | -40.79 | -9.57 | -40.87 | 197 |
| 45 | EMA 20/50 cross · 1h | trend | 60.87 | -39.13 | 159 | 8.8 | -37.53 | -9.88 | -37.58 | 120 |
| 46 | Heikin-Ashi · 1h | trend | 60.23 | -39.77 | 658 | 24.5 | -43.92 | -7.62 | -45.90 | 598 |
| 47 | ROC + volume · 1h | momentum | 59.91 | -40.09 | 528 | 27.8 | -35.45 | -6.25 | -35.93 | 304 |
| 48 | Triple EMA stack · 1h | trend | 59.54 | -40.46 | 206 | 14.6 | -39.64 | -9.47 | -39.64 | 148 |
| 49 | Stochastic reversion · 1h | reversion | 58.98 | -41.02 | 497 | 36.6 | -42.92 | -4.71 | -44.34 | 438 |
| 50 | Hold BTC | benchmark | 58.68 | -41.32 | 6 | 0.0 | -44.68 | -5.49 | -51.56 | 1 |
| 51 | EMA 9/21 cross · 1h | trend | 57.83 | -42.17 | 356 | 14.0 | -40.58 | -8.23 | -41.36 | 289 |
| 52 | MACD cross · 1h | trend | 53.15 | -46.84 | 568 | 22.2 | -52.63 | -8.49 | -56.08 | 486 |
| 53 | MFI reversion · 1h | reversion | 52.02 | -47.98 | 636 | 31.9 | -41.55 | -6.02 | -44.73 | 188 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.59 | -9.75 | -59.88 | 686 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.04 | -9.87 | -59.40 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.98 | -37.51 | -98.98 | 5370 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.82 | -29.26 | -82.85 | 1357 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.17 | -41.13 | -93.18 | 2311 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.91 | -26.84 | -90.94 | 1850 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.38 | -29.58 | -89.40 | 2164 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.79 | -24.72 | -85.87 | 1812 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -42.37 | -97.87 | 3324 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.88 | -42.10 | -95.90 | 3200 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.83 | -34.61 | -92.85 | 2169 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.99 | -28.66 | -78.99 | 1487 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -56.15 | -99.74 | 6241 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.43 | -31.79 | -92.47 | 2421 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.65 | -33.70 | -93.69 | 3003 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.39 | -99.78 | 5916 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.38 | -37.32 | -92.38 | 2131 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.57 | -18.88 | -50.73 | 657 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.26 | -21.66 | -80.49 | 1710 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.24 | -11.73 | -60.87 | 1130 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.73 | -47.79 | -96.73 | 3062 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -27.98 | -3.80 | -32.31 | 213 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -51.18 | -8.18 | -51.36 | 498 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -55.20 | -99.23 | 5085 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.24 | -21.44 | -70.25 | 1185 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.82 | -37.94 | -93.82 | 2603 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.80 | -4.78 | -46.75 | 267 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -44.44 | -5.25 | -44.73 | 450 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.04 | -28.03 | -82.06 | 1573 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -61.67 | -99.76 | 6418 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.00 | -29.60 | -93.01 | 2499 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.36 | -21.20 | -86.36 | 2048 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.21 | -28.43 | -92.23 | 2138 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -48.22 | -98.39 | 4017 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.25 | -41.80 | -90.25 | 2180 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.08 | -27.01 | -66.08 | 751 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.95 | -19.52 | -68.05 | 1090 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.32 | -17.26 | -86.95 | 1835 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -47.90 | -98.25 | 4395 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.20 | -99.92 | 8020 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -45.05 | -6.07 | -48.75 | 290 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T17:00 | Agent (aggressive) | sell | QQQ | 39.25 | -0.08 | selected signal exited |
| 2026-12-08T17:00 | Stochastic reversion · 1h | buy | ETH-USD | 3.42 | — | entry signal |
| 2026-12-08T17:00 | Stochastic reversion · 1h | buy | DOGE-USD | 3.69 | — | entry signal |
| 2026-12-08T17:00 | Supertrend · 1h | sell | BTC-USD | 8.12 | -0.12 | exit signal |
| 2026-12-08T17:00 | Triple EMA stack · 1h | sell | XRP-USD | 14.80 | -0.04 | exit signal |
| 2026-12-08T17:00 | EMA 9/21 cross · 1h | buy | PLTR | 3.16 | — | rebalance up |
| 2026-12-08T17:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 11.50 | -0.09 | exit signal |
| 2026-12-08T16:55 | Agent (aggressive) | buy | QQQ | 39.33 | — | following MFI reversion |
| 2026-12-08T16:55 | Volume breakout · 1h | buy | META | 18.60 | — | entry |
| 2026-12-08T16:55 | RSI momentum · 1h | buy | SQQQ | 3.04 | — | rebalance up |
| 2026-12-08T16:45 | Agent | sell | TSLA | 29.68 | -0.53 | selected signal exited |
| 2026-12-08T16:45 | EMA 9/21 cross · 1h | buy | PLTR | 2.90 | — | rebalance up |
| 2026-12-08T16:45 | EMA 9/21 cross · 1h | sell | AAPL | 2.90 | -0.01 | rebalance down |
| 2026-12-08T16:40 | Triple EMA stack · 1h | buy | SQQQ | 2.99 | — | rebalance up |
| 2026-12-08T16:35 | Agent (aggressive) | sell | QQQ | 39.29 | -0.07 | selected signal exited |
| 2026-12-08T16:35 | Heikin-Ashi · 1h | buy | PLTR | 3.00 | — | rebalance up |
| 2026-12-08T16:35 | Heikin-Ashi · 1h | sell | MSFT | 3.01 | -0.01 | rebalance down |
| 2026-12-08T16:31 | Agent (aggressive) | buy | QQQ | 39.37 | — | following MFI reversion |
| 2026-12-08T16:31 | Agent | buy | QQQ | 15.03 | — | following MFI reversion |
| 2026-12-08T16:31 | MFI reversion · 1h | buy | TSLA | 7.64 | — | rebalance up |
| 2026-12-08T16:31 | MFI reversion · 1h | buy | TQQQ | 2.63 | — | rebalance up |
| 2026-12-08T16:31 | MFI reversion · 1h | sell | QQQ | 10.37 | 0.00 | target is flat |
| 2026-12-08T16:31 | Volume breakout · 1h | sell | META | 18.63 | 0.03 | target is flat |
| 2026-12-08T16:31 | OBV trend · 1h | sell | META | 15.26 | 0.03 | target is flat |
| 2026-12-08T16:31 | ROC + volume · 1h | buy | AAPL | 3.00 | — | entry |
| 2026-12-08T16:31 | Heikin-Ashi · 1h | buy | PLTR | 9.01 | — | entry signal |
| 2026-12-08T16:31 | Heikin-Ashi · 1h | buy | META | 12.00 | — | entry signal |
| 2026-12-08T16:31 | Heikin-Ashi · 1h | buy | AMZN | 12.00 | — | entry signal |
| 2026-12-08T16:31 | Heikin-Ashi · 1h | sell | AAPL | 3.44 | 0.01 | rebalance down |
| 2026-12-08T16:31 | Ichimoku · 1h | buy | AMZN | 17.79 | — | entry signal |
| 2026-12-08T16:31 | Parabolic SAR · 1h | buy | SQQQ | 5.84 | — | rebalance up |
| 2026-12-08T16:31 | Parabolic SAR · 1h | buy | PLTR | 3.71 | — | rebalance up |
| 2026-12-08T16:31 | Parabolic SAR · 1h | buy | META | 5.92 | — | rebalance up |
| 2026-12-08T16:31 | Parabolic SAR · 1h | sell | GOOGL | 12.26 | -0.25 | exit signal |
| 2026-12-08T16:31 | MACD zero-line · 1h | buy | AAPL | 15.82 | — | entry signal |
| 2026-12-08T16:31 | MACD cross · 1h | buy | PLTR | 5.90 | — | entry signal |
| 2026-12-08T16:31 | EMA 9/21 cross · 1h | buy | PLTR | 8.38 | — | entry signal |
| 2026-12-08T16:31 | EMA 9/21 cross · 1h | sell | XRP-USD | 2.91 | -0.01 | rebalance down |
| 2026-12-08T16:20 | VWAP reversion · 1h | sell | UPRO | 18.87 | 0.02 | target is flat |
| 2026-12-08T16:10 | MFI reversion · 1h | buy | TSLA | 2.62 | — | rebalance up |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 17:00:05.000172+00:00 -> 2026-12-08 17:10:05.000172+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
