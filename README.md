# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T16:25:05.000130+00:00 · 121732 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.55 (-24.45%)

Closed trades 394, win rate 40.4%, fees £9.53, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| ETHU | 15.00 | -0.14 |
| MSFT | 15.05 | -0.12 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, KYMR 12%, PRLD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 23.05 · VIX 16.82 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 23076 decisions in 2925 calls, $0.2994 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T16:25 | 1 / 9 / 20 | cash |  |
| Breezy | 2026-12-31T16:25 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-31T16:25 | 3 / 23 / 4 | MSTR 59% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| Stochastic reversion · 1h | MSFT | 2.08 | +2.67% | 3 |
| Bollinger reversion | ETHU | 1.98 | +2.81% | 10 |
| RSI(14) reversion | ETHU | 1.94 | +3.33% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.15 | 21.15 | 0 | — | 7.23 | 2.62 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 115.27 | 15.27 | 54 | 42.6 | 17.42 | 3.68 | -4.02 | 16 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.92 | 5.92 | 42 | 54.8 | 3.82 | 0.73 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.06 | -0.21 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 11.47 | 3.30 | -3.76 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.38 | 0.38 | 0 | — | -0.32 | 0.09 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 10 | Copy: Insider buying | copy | 98.84 | -1.16 | 97 | 45.4 | 13.82 | 2.17 | -12.34 | 76 |
| 11 | Hold SPY | benchmark | 97.87 | -2.13 | 0 | — | -4.52 | -0.94 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Agent (rotation) | meta | 95.17 | -4.83 | 420 | 35.7 | 6.49 | 1.78 | -7.47 | 214 |
| 15 | Copy: Congress Democrats (NANC) | copy | 93.90 | -6.10 | 0 | — | -4.77 | -0.95 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.27 | -6.73 | 66 | 25.8 | -6.22 | -0.66 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.73 | -5.61 | -6.06 | 13 |
| 19 | Opening range 30m | breakout | 83.75 | -16.25 | 720 | 36.0 | -5.94 | -1.67 | -11.06 | 458 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.06 | -2.11 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 79.24 | -20.76 | 28 | 21.4 | -11.55 | -3.03 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 78.98 | -21.02 | 169 | 21.3 | -13.01 | -4.79 | -14.06 | 59 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 76.57 | -23.43 | 3 | 0.0 | -8.44 | -0.88 | -23.39 | 1 |
| 26 | Agent | meta | 75.55 | -24.45 | 394 | 40.4 | -16.91 | -3.54 | -19.40 | 202 |
| 27 | Parabolic SAR · 1h | trend | 74.52 | -25.48 | 346 | 29.8 | -19.26 | -3.19 | -26.56 | 200 |
| 28 | VWAP reversion · 1h | reversion | 73.15 | -26.85 | 267 | 40.4 | -21.48 | -3.85 | -22.60 | 131 |
| 29 | Opening range 15m | breakout | 71.55 | -28.45 | 930 | 33.8 | -15.26 | -4.17 | -16.40 | 603 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -19.06 | -2.86 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.83 | -31.17 | 395 | 23.0 | -27.38 | -4.70 | -31.84 | 279 |
| 32 | Volume breakout · 1h | breakout | 68.64 | -31.36 | 293 | 33.8 | -17.11 | -5.98 | -18.60 | 61 |
| 33 | Keltner breakout · 1h | breakout | 68.55 | -31.45 | 242 | 28.9 | -27.31 | -6.10 | -28.42 | 164 |
| 34 | RSI momentum · 1h | momentum | 66.26 | -33.74 | 297 | 21.9 | -26.01 | -4.81 | -29.98 | 176 |
| 35 | Supertrend · 1h | trend | 65.47 | -34.53 | 327 | 26.6 | -21.65 | -3.76 | -26.05 | 188 |
| 36 | Bollinger breakout · 1h | breakout | 65.09 | -34.91 | 337 | 28.2 | -25.62 | -4.98 | -28.67 | 207 |
| 37 | Ichimoku · 1h | trend | 64.26 | -35.74 | 174 | 17.2 | -17.47 | -4.18 | -23.27 | 94 |
| 38 | Donchian 55/20 · 1h | breakout | 63.86 | -36.14 | 156 | 16.0 | -27.32 | -6.46 | -28.46 | 100 |
| 39 | Hold BTC | benchmark | 63.85 | -36.15 | 7 | 14.3 | -36.24 | -3.44 | -49.18 | 1 |
| 40 | Connors RSI(2) · 1h | reversion | 63.10 | -36.90 | 391 | 37.9 | -18.47 | -9.99 | -18.54 | 136 |
| 41 | MACD zero-line · 1h | trend | 61.73 | -38.27 | 291 | 25.8 | -22.17 | -4.74 | -24.17 | 159 |
| 42 | Max aggression: 1-day momentum | meta | 61.66 | -38.34 | 53 | 30.2 | -30.11 | -0.93 | -55.29 | 36 |
| 43 | Donchian 20/10 · 1h | breakout | 61.35 | -38.65 | 296 | 23.6 | -25.14 | -4.74 | -26.55 | 185 |
| 44 | Stochastic reversion · 1h | reversion | 60.00 | -40.00 | 669 | 39.3 | -32.86 | -3.40 | -36.39 | 434 |
| 45 | EMA 20/50 cross · 1h | trend | 59.08 | -40.92 | 198 | 11.6 | -27.66 | -6.45 | -27.94 | 115 |
| 46 | Heikin-Ashi · 1h | trend | 58.72 | -41.28 | 848 | 26.8 | -35.21 | -5.21 | -37.87 | 600 |
| 47 | EMA 9/21 cross · 1h | trend | 57.06 | -42.94 | 441 | 17.5 | -24.41 | -4.39 | -29.53 | 247 |
| 48 | ROC + volume · 1h | momentum | 56.96 | -43.04 | 711 | 29.4 | -31.20 | -4.91 | -34.16 | 314 |
| 49 | Triple EMA stack · 1h | trend | 56.71 | -43.29 | 280 | 17.1 | -30.15 | -6.45 | -30.67 | 163 |
| 50 | Max aggression: 5-day momentum | meta | 56.63 | -43.37 | 41 | 36.6 | -47.40 | -1.70 | -58.72 | 24 |
| 51 | OBV trend · 1h | momentum | 55.23 | -44.77 | 552 | 21.6 | -35.56 | -7.95 | -36.39 | 245 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.14 | -8.30 | -57.17 | 615 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.39 | -8.28 | -52.46 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.62 | -31.98 | -98.62 | 5276 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.84 | -25.40 | -83.03 | 1327 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.49 | -37.65 | -92.55 | 2249 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.14 | -22.91 | -88.46 | 1768 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.17 | -26.22 | -88.43 | 2135 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.73 | -23.17 | -82.73 | 1774 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.26 | -37.00 | -97.30 | 3194 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.54 | -37.44 | -95.54 | 3207 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.56 | -30.81 | -91.59 | 2262 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.35 | -28.16 | -79.52 | 1488 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.63 | -46.35 | -99.63 | 5951 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -38.70 | -5.29 | -44.47 | 472 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.87 | -25.88 | -90.13 | 2321 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.62 | -35.58 | -93.62 | 2983 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.50 | -99.68 | 5643 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.38 | -33.10 | -91.46 | 2081 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.03 | -23.41 | -54.03 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.34 | -23.83 | -83.59 | 1891 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.82 | -9.03 | -53.91 | 1119 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.59 | -42.34 | -95.59 | 3002 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.14 | -4.69 | -37.41 | 206 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.64 | -5.47 | -45.54 | 461 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.99 | -47.39 | -98.99 | 4841 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.29 | -19.43 | -68.49 | 1220 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.71 | -33.18 | -92.79 | 2586 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.70 | -3.90 | -39.51 | 399 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.29 | -5.02 | -46.29 | 231 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.84 | -24.99 | -80.51 | 1540 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -47.53 | -99.63 | 6078 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.56 | -28.43 | -92.56 | 2397 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.27 | -22.96 | -86.29 | 1915 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.08 | -27.79 | -91.13 | 2065 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.99 | -41.28 | -97.99 | 3851 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.61 | -35.42 | -89.93 | 2197 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.39 | -21.63 | -63.39 | 808 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.15 | -14.57 | -61.02 | 1065 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.10 | -16.15 | -86.10 | 1854 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.97 | -42.48 | -97.97 | 4230 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.15 | -99.89 | 7683 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.11 | -5.47 | -39.49 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.69 | -5.04 | -44.00 | 242 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T16:25 | VWAP reversion · 1h | sell | META | 18.50 | -0.12 | target is flat |
| 2026-12-31T16:20 | Donchian 55/20 · 1h | buy | PLTR | 3.55 | — | rebalance up |
| 2026-12-31T16:20 | Donchian 55/20 · 1h | buy | MSTR | 3.59 | — | rebalance up |
| 2026-12-31T16:20 | Donchian 55/20 · 1h | buy | ETHU | 3.82 | — | rebalance up |
| 2026-12-31T16:20 | Donchian 55/20 · 1h | buy | BTC-USD | 3.63 | — | rebalance up |
| 2026-12-31T16:20 | Donchian 55/20 · 1h | buy | BITX | 3.82 | — | rebalance up |
| 2026-12-31T16:20 | Donchian 55/20 · 1h | sell | ETH-USD | 9.17 | -0.27 | stop-loss |
| 2026-12-31T16:15 | Agent | buy | ETHU | 15.14 | — | following Bollinger reversion, RSI(14) reversion |
| 2026-12-31T16:05 | Stochastic reversion · 1h | sell | SOXL | 5.18 | -0.33 | stop-loss |
| 2026-12-31T16:05 | EMA 20/50 cross · 1h | buy | QQQ | 3.12 | — | rebalance up |
| 2026-12-31T16:05 | EMA 20/50 cross · 1h | sell | AAPL | 4.79 | -0.04 | stop-loss |
| 2026-12-31T16:00 | Connors RSI(2) · 1h | buy | ETH-USD | 15.84 | — | entry signal |
| 2026-12-31T16:00 | Connors RSI(2) · 1h | sell | BTC-USD | 15.55 | -0.44 | stop-loss |
| 2026-12-31T16:00 | Keltner breakout · 1h | sell | ETHU | 16.93 | 0.19 | stop-loss |
| 2026-12-31T16:00 | Donchian 20/10 · 1h | buy | MSTR | 3.56 | — | rebalance up |
| 2026-12-31T16:00 | Donchian 20/10 · 1h | buy | ETHU | 4.78 | — | rebalance up |
| 2026-12-31T16:00 | Donchian 20/10 · 1h | buy | BITX | 4.78 | — | rebalance up |
| 2026-12-31T16:00 | Donchian 20/10 · 1h | sell | ETH-USD | 7.71 | -0.17 | exit signal |
| 2026-12-31T16:00 | Donchian 20/10 · 1h | sell | BTC-USD | 7.68 | -0.10 | exit signal |
| 2026-12-31T16:00 | OBV trend · 1h | buy | TSLA | 3.58 | — | rebalance up |
| 2026-12-31T16:00 | OBV trend · 1h | buy | PLTR | 3.64 | — | rebalance up |
| 2026-12-31T16:00 | OBV trend · 1h | buy | MSTR | 3.10 | — | rebalance up |
| 2026-12-31T16:00 | OBV trend · 1h | buy | ETHU | 3.18 | — | rebalance up |
| 2026-12-31T16:00 | OBV trend · 1h | buy | BITX | 3.85 | — | rebalance up |
| 2026-12-31T16:00 | OBV trend · 1h | buy | AMZN | 3.56 | — | rebalance up |
| 2026-12-31T16:00 | OBV trend · 1h | sell | ETH-USD | 6.66 | 0.13 | exit signal |
| 2026-12-31T16:00 | OBV trend · 1h | sell | BTC-USD | 6.63 | -0.15 | exit signal |
| 2026-12-31T16:00 | RSI momentum · 1h | buy | MSTR | 3.68 | — | rebalance up |
| 2026-12-31T16:00 | RSI momentum · 1h | sell | BTC-USD | 7.87 | -0.18 | exit signal |
| 2026-12-31T16:00 | Ichimoku · 1h | sell | SOL-USD | 16.23 | -0.51 | stop-loss |
| 2026-12-31T16:00 | ADX DI cross · 1h | buy | SQQQ | 5.35 | — | rebalance up |
| 2026-12-31T16:00 | ADX DI cross · 1h | buy | PLTR | 5.74 | — | rebalance up |
| 2026-12-31T16:00 | ADX DI cross · 1h | buy | MSFT | 5.63 | — | rebalance up |
| 2026-12-31T16:00 | ADX DI cross · 1h | sell | SOL-USD | 11.10 | -0.36 | exit signal |
| 2026-12-31T16:00 | ADX DI cross · 1h | sell | BTC-USD | 13.97 | 0.18 | exit signal |
| 2026-12-31T16:00 | Supertrend · 1h | buy | ETH-USD | 3.42 | — | rebalance up |
| 2026-12-31T16:00 | Supertrend · 1h | buy | BITX | 5.48 | — | rebalance up |
| 2026-12-31T16:00 | Supertrend · 1h | sell | SOL-USD | 7.15 | -0.10 | exit signal |
| 2026-12-31T16:00 | Supertrend · 1h | sell | DOGE-USD | 7.14 | -0.11 | exit signal |
| 2026-12-31T16:00 | Supertrend · 1h | sell | BTC-USD | 8.27 | 0.09 | exit signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
