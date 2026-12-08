# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T18:00:05.000160+00:00 · 89230 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.07 (-24.93%)

Closed trades 304, win rate 37.5%, fees £7.90, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 15.01 | -0.01 |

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

Today: 14481 decisions in 483 calls, $0.1692 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-08T18:00 | 4 / 20 / 6 | UPRO 15% |  |
| Breezy | 2026-12-08T18:00 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-08T18:00 | 6 / 22 / 2 | MSTR 72% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.89 | 15.89 | 0 | — | 13.52 | 4.42 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.15 | 0.54 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.01 | 5.01 | 0 | — | 4.56 | 1.31 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.38 | 2.43 | -4.07 | 203 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.21 | -2.79 | 0 | — | -1.26 | -0.13 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.60 | -1.13 | -5.48 | 23 |
| 10 | Copy: Insider buying | copy | 96.47 | -3.53 | 75 | 49.3 | 4.11 | 0.84 | -13.09 | 69 |
| 11 | Hold SPY | benchmark | 95.78 | -4.22 | 0 | — | -6.96 | -1.72 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.69 | -4.94 | -6.77 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.82 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -6.21 | -7.55 | -6.38 | 44 |
| 15 | Agent (rotation) | meta | 92.15 | -7.85 | 309 | 34.6 | -0.79 | -0.12 | -7.23 | 221 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.86 | -8.14 | 0 | — | -10.26 | -2.10 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.54 | -11.46 | 561 | 36.0 | -1.40 | -0.34 | -10.11 | 507 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.14 | -8.01 | -11.96 | 21 |
| 19 | Trend pullback · 1h | trend | 87.40 | -12.60 | 128 | 22.7 | -3.95 | -3.11 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -19.07 | -4.94 | -19.35 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.69 | -17.31 | 92 | 21.7 | -12.80 | -4.53 | -14.95 | 56 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.43 | -4.37 | -17.96 | 17 |
| 24 | Agent (aggressive) | meta | 78.58 | -21.42 | 140 | 37.9 | -9.50 | -2.47 | -13.17 | 93 |
| 25 | Opening range 15m | breakout | 78.35 | -21.65 | 735 | 33.5 | -13.96 | -3.68 | -18.20 | 671 |
| 26 | Max aggression: 5-day momentum | meta | 76.23 | -23.77 | 30 | 40.0 | -52.21 | -2.15 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.53 | -24.47 | 208 | 39.4 | -23.56 | -4.27 | -25.68 | 149 |
| 28 | Agent | meta | 75.07 | -24.93 | 304 | 37.5 | -22.09 | -4.72 | -23.50 | 211 |
| 29 | Volume breakout · 1h | breakout | 74.42 | -25.58 | 229 | 34.5 | -18.11 | -7.96 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 73.46 | -26.54 | 260 | 29.6 | -27.26 | -5.83 | -28.02 | 191 |
| 31 | Connors RSI(2) · 1h | reversion | 72.10 | -27.90 | 274 | 39.4 | -17.64 | -7.38 | -17.86 | 70 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 71.69 | -28.31 | 3 | 0.0 | -20.50 | -2.29 | -30.17 | 1 |
| 33 | Ichimoku · 1h | trend | 71.48 | -28.52 | 133 | 15.8 | -26.31 | -6.51 | -26.99 | 104 |
| 34 | ADX DI cross · 1h | trend | 71.40 | -28.60 | 312 | 21.8 | -36.50 | -6.25 | -37.84 | 287 |
| 35 | Keltner breakout · 1h | breakout | 71.18 | -28.82 | 170 | 25.3 | -28.67 | -6.57 | -28.91 | 142 |
| 36 | Donchian 55/20 · 1h | breakout | 70.13 | -29.87 | 112 | 13.4 | -32.40 | -7.87 | -32.80 | 81 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 69.78 | -30.22 | 40 | 27.5 | -55.52 | -3.33 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.16 | -32.84 | 35 | 17.1 | -34.72 | -4.68 | -34.93 | 28 |
| 39 | Supertrend · 1h | trend | 65.82 | -34.18 | 254 | 21.7 | -37.13 | -6.51 | -37.99 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 65.76 | -34.24 | 245 | 25.7 | -32.16 | -7.91 | -33.57 | 187 |
| 41 | MACD zero-line · 1h | trend | 63.08 | -36.92 | 229 | 21.8 | -33.29 | -7.93 | -34.41 | 189 |
| 42 | RSI momentum · 1h | momentum | 62.99 | -37.01 | 232 | 17.7 | -39.80 | -8.02 | -39.88 | 186 |
| 43 | Donchian 20/10 · 1h | breakout | 62.67 | -37.33 | 216 | 19.9 | -35.98 | -7.00 | -37.27 | 179 |
| 44 | EMA 20/50 cross · 1h | trend | 61.13 | -38.87 | 159 | 8.8 | -36.64 | -9.99 | -36.95 | 120 |
| 45 | OBV trend · 1h | momentum | 60.77 | -39.23 | 390 | 19.5 | -41.33 | -9.70 | -41.33 | 199 |
| 46 | Heikin-Ashi · 1h | trend | 60.42 | -39.58 | 658 | 24.5 | -43.50 | -7.52 | -45.65 | 596 |
| 47 | ROC + volume · 1h | momentum | 59.91 | -40.09 | 528 | 27.8 | -35.76 | -6.33 | -36.21 | 304 |
| 48 | Stochastic reversion · 1h | reversion | 59.85 | -40.15 | 497 | 36.6 | -42.89 | -4.69 | -45.06 | 440 |
| 49 | Hold BTC | benchmark | 59.50 | -40.50 | 6 | 0.0 | -43.92 | -5.36 | -51.56 | 1 |
| 50 | Triple EMA stack · 1h | trend | 59.38 | -40.62 | 206 | 14.6 | -40.08 | -9.62 | -40.08 | 150 |
| 51 | EMA 9/21 cross · 1h | trend | 57.76 | -42.24 | 356 | 14.0 | -41.13 | -8.36 | -41.84 | 293 |
| 52 | MACD cross · 1h | trend | 53.65 | -46.35 | 568 | 22.2 | -52.26 | -8.41 | -56.09 | 487 |
| 53 | MFI reversion · 1h | reversion | 52.97 | -47.03 | 636 | 31.9 | -40.42 | -5.79 | -44.67 | 188 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.88 | -9.42 | -58.70 | 692 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.62 | -9.74 | -59.40 | 591 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.98 | -37.47 | -98.98 | 5358 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.88 | -29.42 | -82.93 | 1363 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.11 | -41.01 | -93.16 | 2310 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.94 | -26.88 | -90.97 | 1869 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.25 | -29.38 | -89.29 | 2177 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.69 | -24.71 | -85.82 | 1809 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.84 | -42.28 | -97.85 | 3332 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.81 | -42.01 | -95.85 | 3194 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.83 | -34.63 | -92.83 | 2174 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.93 | -28.61 | -79.04 | 1494 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.78 | -99.74 | 6239 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.43 | -31.77 | -92.47 | 2439 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.62 | -33.79 | -93.64 | 2993 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.18 | -99.78 | 5914 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.36 | -37.24 | -92.38 | 2145 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.36 | -18.79 | -50.71 | 662 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.85 | -21.87 | -80.16 | 1718 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.17 | -11.72 | -60.79 | 1132 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.71 | -47.63 | -96.74 | 3062 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.02 | -4.02 | -39.79 | 225 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.36 | -7.97 | -51.31 | 499 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -55.11 | -99.23 | 5076 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.09 | -21.41 | -70.23 | 1189 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.77 | -37.89 | -93.81 | 2615 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.90 | -4.75 | -46.77 | 267 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.77 | -5.15 | -44.56 | 452 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.04 | -27.98 | -82.09 | 1578 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -61.68 | -99.76 | 6411 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.93 | -29.31 | -93.02 | 2492 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.13 | -21.10 | -86.28 | 2043 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.11 | -28.20 | -92.20 | 2128 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -48.12 | -98.39 | 4009 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.30 | -41.77 | -90.35 | 2201 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.28 | -27.06 | -66.34 | 755 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.88 | -19.53 | -68.05 | 1090 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.21 | -17.10 | -86.93 | 1836 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -47.93 | -98.25 | 4392 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -93.05 | -99.92 | 8014 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.36 | -5.48 | -46.96 | 291 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T18:00 | Agent (aggressive) | buy | SQQQ | 39.30 | — | following Bollinger reversion |
| 2026-12-08T18:00 | Agent | buy | SQQQ | 15.02 | — | following Bollinger reversion |
| 2026-12-08T18:00 | MACD cross · 1h | buy | SOL-USD | 1.48 | — | entry signal |
| 2026-12-08T18:00 | Triple EMA stack · 1h | buy | XRP-USD | 14.86 | — | entry signal |
| 2026-12-08T18:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 5.42 | — | entry signal |
| 2026-12-08T18:00 | EMA 9/21 cross · 1h | buy | MSFT | 4.73 | — | rebalance up |
| 2026-12-08T18:00 | EMA 9/21 cross · 1h | sell | SQQQ | 3.19 | 0.01 | rebalance down |
| 2026-12-08T18:00 | EMA 9/21 cross · 1h | sell | META | 3.59 | 0.04 | rebalance down |
| 2026-12-08T18:00 | EMA 9/21 cross · 1h | sell | AAPL | 3.37 | -0.00 | rebalance down |
| 2026-12-08T17:46 | Opening range 30m | sell | SQQQ | 21.84 | -0.39 | stop-loss |
| 2026-12-08T17:40 | Opening range 15m | sell | SQQQ | 19.35 | -0.31 | exit signal |
| 2026-12-08T17:36 | Agent (aggressive) | sell | QQQ | 39.31 | 0.02 | selected signal exited |
| 2026-12-08T17:36 | Agent | sell | QQQ | 15.08 | 0.05 | selected signal exited |
| 2026-12-08T17:36 | VWAP reversion · 1h | buy | UPRO | 18.86 | — | entry |
| 2026-12-08T17:36 | OBV trend · 1h | buy | META | 15.22 | — | entry |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 18:00:05.000160+00:00 -> 2026-12-08 18:10:05.000160+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
