# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T17:30:05.000155+00:00 · 89211 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.07 (-24.93%)

Closed trades 303, win rate 37.3%, fees £7.88, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| QQQ | 15.07 | +0.04 |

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

Today: 12777 decisions in 426 calls, $0.1494 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-08T17:30 | 10 / 12 / 7 | COIN 18%, AMD 17%, MSTR 16%, ARKK 15% |  |
| Breezy | 2026-12-08T17:30 | 0 / 28 / 1 | cash |  |
| Boozy | 2026-12-08T17:30 | 7 / 21 / 1 | BITX 82% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | QQQ | 2.45 | +0.92% | 5 |
| Bollinger reversion | SQQQ | 2.37 | +1.83% | 10 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Z-score reversion | TSLA | 2.32 | +2.38% | 6 |
| Bollinger reversion | TSLA | 2.22 | +2.46% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 18.37 | 2.80 | -8.32 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.10 | 16.10 | 0 | — | 13.68 | 4.49 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.15 | 0.54 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.90 | 4.90 | 0 | — | 4.75 | 1.28 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.38 | 2.43 | -4.07 | 203 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.21 | -2.79 | 0 | — | -1.26 | -0.13 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.60 | -1.13 | -5.48 | 23 |
| 10 | Copy: Insider buying | copy | 96.22 | -3.78 | 75 | 49.3 | 3.82 | 0.79 | -13.09 | 69 |
| 11 | Hold SPY | benchmark | 95.56 | -4.44 | 0 | — | -7.19 | -1.78 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.70 | -4.94 | -6.77 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.82 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -6.17 | -7.54 | -6.19 | 44 |
| 15 | Agent (rotation) | meta | 92.07 | -7.93 | 309 | 34.6 | -0.89 | -0.15 | -7.23 | 221 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.64 | -8.36 | 0 | — | -10.26 | -2.10 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.69 | -11.31 | 560 | 36.1 | -1.23 | -0.28 | -10.11 | 507 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.14 | -8.01 | -11.96 | 21 |
| 19 | Trend pullback · 1h | trend | 87.28 | -12.71 | 128 | 22.7 | -4.08 | -3.22 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -19.10 | -4.94 | -19.35 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.67 | -17.33 | 92 | 21.7 | -12.82 | -4.54 | -14.95 | 56 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.55 | -4.37 | -17.96 | 17 |
| 24 | Agent (aggressive) | meta | 78.59 | -21.41 | 139 | 37.4 | -9.45 | -2.46 | -13.17 | 93 |
| 25 | Opening range 15m | breakout | 78.45 | -21.55 | 734 | 33.5 | -13.84 | -3.65 | -18.20 | 671 |
| 26 | Max aggression: 5-day momentum | meta | 77.11 | -22.89 | 30 | 40.0 | -51.66 | -2.11 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.42 | -24.58 | 208 | 39.4 | -24.32 | -4.44 | -26.07 | 148 |
| 28 | Agent | meta | 75.07 | -24.93 | 303 | 37.3 | -22.82 | -4.90 | -24.24 | 210 |
| 29 | Volume breakout · 1h | breakout | 74.37 | -25.63 | 229 | 34.5 | -18.17 | -7.99 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 73.47 | -26.53 | 260 | 29.6 | -27.25 | -5.82 | -28.02 | 191 |
| 31 | Connors RSI(2) · 1h | reversion | 72.31 | -27.70 | 274 | 39.4 | -17.41 | -7.27 | -17.86 | 70 |
| 32 | ADX DI cross · 1h | trend | 71.37 | -28.63 | 312 | 21.8 | -36.57 | -6.27 | -37.84 | 287 |
| 33 | Ichimoku · 1h | trend | 71.28 | -28.72 | 133 | 15.8 | -26.51 | -6.56 | -26.99 | 104 |
| 34 | Copy: Cathie Wood (ARKK) | copy | 71.25 | -28.75 | 3 | 0.0 | -20.81 | -2.36 | -30.17 | 1 |
| 35 | Keltner breakout · 1h | breakout | 71.05 | -28.95 | 170 | 25.3 | -28.78 | -6.61 | -28.90 | 142 |
| 36 | Donchian 55/20 · 1h | breakout | 70.01 | -29.99 | 112 | 13.4 | -32.51 | -7.92 | -32.80 | 81 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 69.78 | -30.22 | 40 | 27.5 | -56.14 | -3.38 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.48 | -32.52 | 35 | 17.1 | -34.45 | -4.63 | -34.93 | 28 |
| 39 | Supertrend · 1h | trend | 65.76 | -34.24 | 254 | 21.7 | -37.20 | -6.52 | -37.93 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 65.70 | -34.30 | 245 | 25.7 | -32.14 | -7.90 | -33.48 | 187 |
| 41 | MACD zero-line · 1h | trend | 63.20 | -36.80 | 229 | 21.8 | -33.11 | -7.88 | -34.37 | 189 |
| 42 | RSI momentum · 1h | momentum | 63.01 | -36.99 | 232 | 17.7 | -39.96 | -8.08 | -40.02 | 186 |
| 43 | Donchian 20/10 · 1h | breakout | 62.79 | -37.21 | 216 | 19.9 | -35.83 | -6.96 | -37.25 | 179 |
| 44 | EMA 20/50 cross · 1h | trend | 61.09 | -38.91 | 159 | 8.8 | -37.14 | -9.75 | -37.42 | 119 |
| 45 | OBV trend · 1h | momentum | 60.85 | -39.15 | 390 | 19.5 | -41.05 | -9.65 | -41.06 | 198 |
| 46 | Heikin-Ashi · 1h | trend | 60.23 | -39.77 | 658 | 24.5 | -43.84 | -7.60 | -45.80 | 598 |
| 47 | ROC + volume · 1h | momentum | 59.87 | -40.13 | 528 | 27.8 | -35.49 | -6.26 | -35.92 | 304 |
| 48 | Triple EMA stack · 1h | trend | 59.47 | -40.53 | 206 | 14.6 | -39.85 | -9.53 | -39.85 | 149 |
| 49 | Hold BTC | benchmark | 59.44 | -40.56 | 6 | 0.0 | -43.92 | -5.37 | -51.56 | 1 |
| 50 | Stochastic reversion · 1h | reversion | 59.39 | -40.61 | 497 | 36.6 | -43.55 | -4.81 | -44.96 | 440 |
| 51 | EMA 9/21 cross · 1h | trend | 57.77 | -42.23 | 356 | 14.0 | -40.67 | -8.25 | -41.36 | 291 |
| 52 | MACD cross · 1h | trend | 53.52 | -46.48 | 568 | 22.2 | -52.34 | -8.43 | -56.09 | 486 |
| 53 | MFI reversion · 1h | reversion | 52.60 | -47.40 | 636 | 31.9 | -41.05 | -5.93 | -44.67 | 188 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.75 | -9.54 | -59.29 | 687 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.05 | -9.88 | -59.63 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.98 | -37.51 | -98.98 | 5363 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.85 | -29.29 | -82.85 | 1359 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.15 | -41.10 | -93.16 | 2310 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.93 | -26.86 | -90.94 | 1854 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.32 | -29.43 | -89.33 | 2167 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.71 | -24.76 | -85.79 | 1809 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.85 | -42.39 | -97.85 | 3321 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.85 | -42.15 | -95.87 | 3194 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.82 | -34.59 | -92.84 | 2168 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.89 | -28.53 | -78.90 | 1493 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.94 | -99.74 | 6241 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.46 | -31.81 | -92.47 | 2429 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.63 | -33.74 | -93.66 | 3000 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.30 | -99.78 | 5914 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.38 | -37.33 | -92.38 | 2134 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.60 | -18.89 | -50.76 | 659 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.79 | -21.87 | -80.03 | 1713 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.35 | -11.76 | -60.86 | 1135 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.73 | -47.77 | -96.74 | 3062 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.39 | -4.67 | -40.91 | 231 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.68 | -8.07 | -51.38 | 498 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -54.95 | -99.23 | 5084 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.20 | -21.44 | -70.20 | 1189 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.80 | -37.95 | -93.82 | 2610 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.12 | -4.69 | -46.75 | 268 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -44.40 | -5.26 | -44.81 | 450 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.01 | -28.03 | -82.02 | 1572 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -61.50 | -99.76 | 6413 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.94 | -29.42 | -93.01 | 2499 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.17 | -21.06 | -86.32 | 2049 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.09 | -28.14 | -92.20 | 2134 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -48.11 | -98.39 | 4016 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.29 | -41.87 | -90.31 | 2196 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.26 | -27.06 | -66.26 | 754 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.95 | -19.52 | -68.05 | 1090 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.17 | -17.12 | -86.92 | 1832 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -47.76 | -98.25 | 4395 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.18 | -99.92 | 8013 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.56 | -5.81 | -48.64 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T17:30 | Keltner breakout · 1h | buy | MSFT | 17.77 | — | entry signal |
| 2026-12-08T17:30 | Bollinger breakout · 1h | buy | AAPL | 16.43 | — | entry signal |
| 2026-12-08T17:30 | RSI momentum · 1h | buy | MSFT | 9.61 | — | entry signal |
| 2026-12-08T17:30 | RSI momentum · 1h | sell | PLTR | 3.16 | -0.01 | rebalance down |
| 2026-12-08T17:30 | RSI momentum · 1h | sell | META | 3.25 | 0.04 | rebalance down |
| 2026-12-08T17:30 | RSI momentum · 1h | sell | AAPL | 3.21 | -0.01 | rebalance down |
| 2026-12-08T17:30 | Ichimoku · 1h | buy | PLTR | 17.82 | — | entry signal |
| 2026-12-08T17:30 | MACD zero-line · 1h | buy | AMZN | 15.80 | — | entry signal |
| 2026-12-08T17:30 | EMA 9/21 cross · 1h | buy | MSFT | 3.51 | — | entry signal |
| 2026-12-08T17:30 | EMA 9/21 cross · 1h | buy | AMZN | 9.63 | — | entry signal |
| 2026-12-08T17:30 | EMA 9/21 cross · 1h | sell | PLTR | 4.81 | 0.00 | rebalance down |
| 2026-12-08T17:10 | Agent (aggressive) | buy | QQQ | 39.29 | — | following MFI reversion |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 17:30:05.000155+00:00 -> 2026-12-08 17:40:05.000155+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
