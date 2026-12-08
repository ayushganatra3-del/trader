# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T16:29:05.000129+00:00 · 89151 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.13 (-24.87%)

Closed trades 302, win rate 37.4%, fees £7.86, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| TSLA | 29.78 | -0.43 |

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

Today: 7392 decisions in 246 calls, $0.0865 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-08T16:29 | 5 / 15 / 10 | cash |  |
| Breezy | 2026-12-08T16:29 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-08T16:29 | 4 / 24 / 2 | MSTR 64% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.18 | 16.18 | 0 | — | 13.80 | 4.52 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 1.18 | 0.37 | -9.11 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.35 | 4.35 | 0 | — | 4.44 | 1.15 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.38 | 2.43 | -4.07 | 203 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.19 | -2.81 | 0 | — | -1.26 | -0.13 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.60 | -1.13 | -5.48 | 23 |
| 10 | Copy: Insider buying | copy | 96.15 | -3.85 | 75 | 49.3 | 3.75 | 0.78 | -13.09 | 69 |
| 11 | Hold SPY | benchmark | 95.32 | -4.68 | 0 | — | -7.38 | -1.84 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.66 | -4.94 | -6.77 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.82 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -6.21 | -7.55 | -6.38 | 44 |
| 15 | Agent (rotation) | meta | 92.05 | -7.95 | 309 | 34.6 | -1.30 | -0.26 | -7.23 | 221 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.70 | -8.30 | 0 | — | -11.06 | -2.28 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.91 | -11.09 | 560 | 36.1 | -0.98 | -0.21 | -10.11 | 507 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.14 | -8.01 | -11.96 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.98 | -4.94 | -19.35 | 1 |
| 20 | Trend pullback · 1h | trend | 87.23 | -12.77 | 128 | 22.7 | -4.13 | -3.26 | -6.72 | 19 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.56 | -17.44 | 92 | 21.7 | -12.93 | -4.58 | -14.95 | 56 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.93 | -4.37 | -17.96 | 17 |
| 24 | Agent (aggressive) | meta | 78.73 | -21.27 | 137 | 38.0 | -9.48 | -2.46 | -13.17 | 92 |
| 25 | Opening range 15m | breakout | 78.64 | -21.36 | 734 | 33.5 | -13.63 | -3.61 | -18.20 | 671 |
| 26 | Max aggression: 5-day momentum | meta | 77.86 | -22.14 | 30 | 40.0 | -51.18 | -2.07 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.42 | -24.58 | 208 | 39.4 | -23.85 | -4.34 | -25.68 | 148 |
| 28 | Agent | meta | 75.13 | -24.87 | 302 | 37.4 | -22.09 | -4.95 | -23.61 | 207 |
| 29 | Volume breakout · 1h | breakout | 74.39 | -25.61 | 228 | 34.2 | -18.29 | -8.04 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 73.49 | -26.51 | 259 | 29.7 | -27.43 | -5.88 | -28.02 | 191 |
| 31 | Connors RSI(2) · 1h | reversion | 72.48 | -27.52 | 274 | 39.4 | -17.17 | -7.14 | -17.83 | 71 |
| 32 | ADX DI cross · 1h | trend | 71.26 | -28.74 | 312 | 21.8 | -36.87 | -6.34 | -37.87 | 287 |
| 33 | Ichimoku · 1h | trend | 71.14 | -28.86 | 133 | 15.8 | -26.65 | -6.59 | -26.99 | 102 |
| 34 | Copy: Cathie Wood (ARKK) | copy | 70.97 | -29.03 | 3 | 0.0 | -21.09 | -2.41 | -30.17 | 1 |
| 35 | Keltner breakout · 1h | breakout | 70.95 | -29.05 | 170 | 25.3 | -28.59 | -6.53 | -28.62 | 141 |
| 36 | Max aggression: 1-day momentum ⏸ | meta | 69.78 | -30.22 | 40 | 27.5 | -56.84 | -3.44 | -63.62 | 35 |
| 37 | Donchian 55/20 · 1h | breakout | 69.77 | -30.23 | 112 | 13.4 | -32.73 | -7.99 | -32.80 | 81 |
| 38 | Daily: Momentum burst | daily | 67.91 | -32.09 | 35 | 17.1 | -34.14 | -4.56 | -35.02 | 28 |
| 39 | Bollinger breakout · 1h | breakout | 65.61 | -34.39 | 245 | 25.7 | -32.23 | -7.93 | -33.48 | 187 |
| 40 | Supertrend · 1h | trend | 65.53 | -34.47 | 253 | 21.7 | -37.43 | -6.57 | -37.93 | 214 |
| 41 | MACD zero-line · 1h | trend | 63.30 | -36.70 | 229 | 21.8 | -33.01 | -7.86 | -34.37 | 187 |
| 42 | RSI momentum · 1h | momentum | 62.93 | -37.07 | 232 | 17.7 | -39.80 | -8.07 | -39.89 | 184 |
| 43 | Donchian 20/10 · 1h | breakout | 62.77 | -37.23 | 216 | 19.9 | -35.85 | -6.97 | -37.25 | 179 |
| 44 | OBV trend · 1h | momentum | 60.95 | -39.05 | 389 | 19.3 | -40.84 | -9.52 | -40.90 | 199 |
| 45 | EMA 20/50 cross · 1h | trend | 60.88 | -39.12 | 159 | 8.8 | -37.69 | -9.90 | -37.78 | 121 |
| 46 | Heikin-Ashi · 1h | trend | 59.99 | -40.01 | 658 | 24.5 | -42.65 | -7.31 | -44.46 | 601 |
| 47 | ROC + volume · 1h | momentum | 59.79 | -40.21 | 528 | 27.8 | -35.75 | -6.33 | -36.12 | 303 |
| 48 | Triple EMA stack · 1h | trend | 59.59 | -40.41 | 205 | 14.1 | -39.85 | -9.52 | -39.89 | 148 |
| 49 | Stochastic reversion · 1h | reversion | 58.84 | -41.16 | 497 | 36.6 | -43.91 | -4.86 | -44.96 | 435 |
| 50 | Hold BTC | benchmark | 58.82 | -41.18 | 6 | 0.0 | -44.43 | -5.47 | -51.56 | 1 |
| 51 | EMA 9/21 cross · 1h | trend | 57.83 | -42.17 | 355 | 14.1 | -40.67 | -8.27 | -41.45 | 287 |
| 52 | MACD cross · 1h | trend | 53.12 | -46.88 | 568 | 22.2 | -52.38 | -8.46 | -55.82 | 484 |
| 53 | MFI reversion · 1h | reversion | 52.07 | -47.93 | 635 | 31.8 | -41.79 | -6.08 | -44.67 | 189 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.69 | -9.68 | -59.95 | 688 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.41 | -9.98 | -59.63 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.98 | -37.49 | -98.98 | 5380 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.87 | -29.34 | -82.87 | 1358 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.21 | -41.24 | -93.21 | 2311 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.95 | -26.83 | -90.99 | 1854 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.41 | -29.52 | -89.41 | 2163 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.00 | -24.64 | -86.02 | 1815 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.86 | -42.30 | -97.86 | 3320 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.94 | -42.25 | -95.94 | 3202 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.85 | -34.68 | -92.87 | 2171 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.07 | -28.70 | -79.07 | 1489 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -56.03 | -99.74 | 6250 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.48 | -31.81 | -92.50 | 2425 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.65 | -33.71 | -93.68 | 3004 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.32 | -99.78 | 5905 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.40 | -37.18 | -92.40 | 2134 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.43 | -18.82 | -50.57 | 655 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.53 | -21.46 | -80.78 | 1713 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.34 | -11.73 | -61.04 | 1130 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.76 | -47.69 | -96.76 | 3060 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.15 | -4.48 | -34.83 | 219 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -51.25 | -8.20 | -51.36 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -55.23 | -99.23 | 5089 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.23 | -21.44 | -70.23 | 1184 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.82 | -37.93 | -93.82 | 2602 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.67 | -4.77 | -46.75 | 267 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -45.34 | -5.47 | -45.47 | 451 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.08 | -28.03 | -82.08 | 1576 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -61.64 | -99.76 | 6421 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.02 | -29.54 | -93.04 | 2511 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.29 | -21.16 | -86.33 | 2058 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.19 | -28.33 | -92.25 | 2139 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -48.27 | -98.39 | 4018 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.27 | -41.71 | -90.27 | 2185 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.85 | -26.82 | -65.85 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.99 | -19.50 | -68.03 | 1090 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.43 | -17.28 | -86.97 | 1842 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -47.92 | -98.25 | 4400 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.02 | -99.92 | 8015 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.03 | -5.70 | -46.88 | 291 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T16:20 | VWAP reversion · 1h | sell | UPRO | 18.87 | 0.02 | target is flat |
| 2026-12-08T16:10 | MFI reversion · 1h | buy | TSLA | 2.62 | — | rebalance up |
| 2026-12-08T16:10 | MFI reversion · 1h | sell | TQQQ | 2.62 | -0.02 | rebalance down |
| 2026-12-08T16:05 | Agent | sell | QQQ | 14.99 | -0.05 | selected signal exited |
| 2026-12-08T16:05 | MFI reversion · 1h | buy | TSLA | 2.76 | — | entry |
| 2026-12-08T16:05 | MFI reversion · 1h | buy | QQQ | 10.37 | — | entry |
| 2026-12-08T16:05 | MFI reversion · 1h | sell | PLTR | 12.90 | -0.29 | target is flat |
| 2026-12-08T16:05 | Volume breakout · 1h | buy | META | 18.59 | — | entry |
| 2026-12-08T16:05 | OBV trend · 1h | buy | META | 15.24 | — | entry |
| 2026-12-08T16:05 | ROC + volume · 1h | sell | SQQQ | 3.00 | 0.00 | rebalance down |
| 2026-12-08T16:00 | Agent | buy | QQQ | 15.04 | — | following MFI reversion |
| 2026-12-08T16:00 | Donchian 20/10 · 1h | sell | XRP-USD | 15.77 | -0.07 | exit signal |
| 2026-12-08T16:00 | OBV trend · 1h | sell | XRP-USD | 15.16 | -0.17 | exit signal |
| 2026-12-08T16:00 | RSI momentum · 1h | buy | PLTR | 6.28 | — | rebalance up |
| 2026-12-08T16:00 | RSI momentum · 1h | buy | META | 3.22 | — | rebalance up |
| 2026-12-08T16:00 | RSI momentum · 1h | buy | AAPL | 3.21 | — | rebalance up |
| 2026-12-08T16:00 | RSI momentum · 1h | sell | XRP-USD | 12.59 | -0.02 | exit signal |
| 2026-12-08T16:00 | ADX DI cross · 1h | sell | XRP-USD | 11.88 | -0.16 | exit signal |
| 2026-12-08T16:00 | Parabolic SAR · 1h | buy | PLTR | 13.23 | — | rebalance up |
| 2026-12-08T16:00 | Parabolic SAR · 1h | buy | AMZN | 4.21 | — | rebalance up |
| 2026-12-08T16:00 | Parabolic SAR · 1h | sell | XRP-USD | 12.17 | -0.19 | exit signal |
| 2026-12-08T16:00 | Parabolic SAR · 1h | sell | BTC-USD | 12.08 | -0.37 | stop-loss |
| 2026-12-08T16:00 | MACD cross · 1h | sell | SOL-USD | 6.66 | -0.12 | exit signal |
| 2026-12-08T16:00 | Triple EMA stack · 1h | buy | PLTR | 9.20 | — | rebalance up |
| 2026-12-08T16:00 | Triple EMA stack · 1h | sell | BTC-USD | 14.79 | -0.42 | exit signal |
| 2026-12-08T16:00 | EMA 20/50 cross · 1h | buy | PLTR | 3.47 | — | rebalance up |
| 2026-12-08T16:00 | EMA 20/50 cross · 1h | buy | META | 4.88 | — | rebalance up |
| 2026-12-08T16:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 3.54 | — | rebalance up |
| 2026-12-08T16:00 | EMA 20/50 cross · 1h | sell | DOGE-USD | 10.11 | -0.20 | exit signal |
| 2026-12-08T16:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 2.93 | — | rebalance up |
| 2026-12-08T16:00 | EMA 9/21 cross · 1h | buy | AAPL | 3.10 | — | rebalance up |
| 2026-12-08T16:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 11.49 | -0.28 | exit signal |
| 2026-12-08T15:55 | OBV trend · 1h | sell | META | 15.21 | 0.13 | target is flat |
| 2026-12-08T15:55 | EMA 9/21 cross · 1h | buy | AAPL | 2.90 | — | rebalance up |
| 2026-12-08T15:55 | EMA 9/21 cross · 1h | sell | XRP-USD | 2.90 | -0.00 | rebalance down |
| 2026-12-08T15:50 | MFI reversion · 1h | buy | BITX | 10.23 | — | rebalance up |
| 2026-12-08T15:50 | MFI reversion · 1h | sell | QQQ | 10.46 | -0.02 | target is flat |
| 2026-12-08T15:45 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 94.29 | -1.08 | target is flat |
| 2026-12-08T15:45 | MFI reversion · 1h | buy | BITX | 2.87 | — | entry |
| 2026-12-08T15:45 | MFI reversion · 1h | sell | QQQ | 2.62 | -0.01 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 16:29:05.000129+00:00 -> 2026-12-08 16:39:05.000129+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
