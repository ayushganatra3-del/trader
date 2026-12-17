# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T18:10:05.000131+00:00 · 101891 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.76 (-25.24%)

Closed trades 352, win rate 39.5%, fees £8.82, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-17 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-16)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 23.77 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 6.8, PLTR 6.2, META 6.0, AMD 2.4, LABU 1.3, TQQQ 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 32643 decisions in 3240 calls, $0.4094 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T18:10 | 0 / 12 / 19 | cash |  |
| Breezy | 2026-12-17T18:10 | 0 / 29 / 2 | cash |  |
| Boozy | 2026-12-17T18:10 | 5 / 23 / 3 | BITX 70% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| MFI reversion | BITX | 2.02 | +9.23% | 8 |
| VWAP reversion | BITX | 1.88 | +2.86% | 5 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.63 | 15.63 | 0 | — | 6.17 | 1.95 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.83 | 12.83 | 51 | 41.2 | 8.19 | 1.77 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.98 | 4.98 | 36 | 52.8 | -1.77 | -0.05 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.98 | 3.98 | 285 | 33.3 | 13.90 | 3.96 | -4.07 | 229 |
| 5 | Three white soldiers · 1h | momentum | 103.43 | 3.43 | 35 | 25.7 | 7.78 | 2.16 | -4.14 | 22 |
| 6 | Copy: Insider buying | copy | 100.97 | 0.97 | 86 | 45.3 | 2.36 | 0.54 | -13.58 | 68 |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 100.06 | 0.06 | 0 | — | -3.91 | -0.89 | -10.18 | 0 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 98.91 | -1.09 | 0 | — | -0.05 | 0.14 | -11.91 | 1 |
| 11 | Hold SPY | benchmark | 96.63 | -3.37 | 0 | — | -6.08 | -1.33 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 95.75 | -4.25 | 355 | 33.0 | -1.69 | -0.27 | -9.58 | 232 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -1.91 | -1.81 | -3.80 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.39 | -6.61 | 57 | 24.6 | -12.51 | -1.67 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 93.03 | -6.97 | 225 | 32.4 | -3.31 | -1.83 | -7.39 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.73 | -7.28 | 0 | — | -8.70 | -1.63 | -14.21 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.35 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -5.61 | -1.75 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.99 | -14.01 | 619 | 35.2 | -4.09 | -1.14 | -10.11 | 504 |
| 20 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -9.41 | -6.19 | -10.56 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 83.57 | -16.43 | 101 | 19.8 | -10.54 | -3.15 | -14.85 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.42 | -0.83 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -7.68 | -2.18 | -11.73 | 89 |
| 24 | Daily: Bullish score | daily | 78.12 | -21.88 | 27 | 22.2 | -14.01 | -3.61 | -15.75 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.00 | -23.00 | 3 | 0.0 | -8.30 | -0.79 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 76.15 | -23.85 | 288 | 28.8 | -23.58 | -3.87 | -33.23 | 201 |
| 27 | Opening range 15m | breakout | 75.57 | -24.43 | 810 | 32.7 | -14.57 | -3.86 | -18.79 | 661 |
| 28 | Agent | meta | 74.76 | -25.24 | 352 | 39.5 | -19.34 | -4.09 | -23.45 | 217 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 73.99 | -26.01 | 240 | 34.2 | -16.81 | -7.29 | -18.47 | 66 |
| 31 | Connors RSI(2) · 1h | reversion | 71.86 | -28.14 | 294 | 39.5 | -14.08 | -6.95 | -14.08 | 70 |
| 32 | Keltner breakout · 1h | breakout | 71.30 | -28.70 | 183 | 24.6 | -26.27 | -5.50 | -30.37 | 156 |
| 33 | ADX DI cross · 1h | trend | 69.32 | -30.68 | 345 | 20.3 | -37.86 | -6.07 | -42.23 | 305 |
| 34 | Donchian 55/20 · 1h | breakout | 69.16 | -30.84 | 121 | 13.2 | -30.17 | -7.65 | -32.39 | 87 |
| 35 | Ichimoku · 1h | trend | 68.12 | -31.88 | 145 | 14.5 | -25.38 | -6.87 | -26.13 | 92 |
| 36 | Bollinger breakout · 1h | breakout | 66.66 | -33.34 | 266 | 24.8 | -30.79 | -6.05 | -36.69 | 203 |
| 37 | Max aggression: 1-day momentum | meta | 66.59 | -33.41 | 45 | 28.9 | -47.09 | -2.06 | -61.17 | 35 |
| 38 | MACD zero-line · 1h | trend | 66.50 | -33.50 | 246 | 21.5 | -24.50 | -4.63 | -30.18 | 182 |
| 39 | Daily: Momentum burst | daily | 66.04 | -33.96 | 41 | 14.6 | -33.68 | -4.38 | -38.38 | 31 |
| 40 | Supertrend · 1h | trend | 65.99 | -34.01 | 275 | 21.5 | -32.42 | -5.13 | -38.52 | 214 |
| 41 | RSI momentum · 1h | momentum | 64.81 | -35.19 | 252 | 16.7 | -36.47 | -6.65 | -41.19 | 189 |
| 42 | Donchian 20/10 · 1h | breakout | 64.49 | -35.51 | 237 | 19.4 | -32.05 | -5.51 | -37.87 | 187 |
| 43 | Max aggression: 5-day momentum | meta | 63.69 | -36.31 | 36 | 33.3 | -58.04 | -2.36 | -70.02 | 24 |
| 44 | EMA 20/50 cross · 1h | trend | 62.30 | -37.70 | 172 | 9.9 | -32.65 | -6.94 | -36.69 | 112 |
| 45 | Stochastic reversion · 1h | reversion | 62.15 | -37.85 | 594 | 37.7 | -35.47 | -3.48 | -41.70 | 446 |
| 46 | Heikin-Ashi · 1h | trend | 60.20 | -39.80 | 736 | 24.6 | -39.68 | -5.96 | -44.59 | 612 |
| 47 | Hold BTC | benchmark | 59.47 | -40.52 | 7 | 14.3 | -43.27 | -4.72 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 58.71 | -41.29 | 226 | 13.7 | -35.52 | -7.34 | -38.58 | 157 |
| 49 | ROC + volume · 1h | momentum | 58.44 | -41.56 | 586 | 27.1 | -37.12 | -5.40 | -43.30 | 326 |
| 50 | OBV trend · 1h | momentum | 57.03 | -42.97 | 439 | 18.9 | -44.31 | -8.61 | -46.92 | 216 |
| 51 | EMA 9/21 cross · 1h | trend | 56.41 | -43.59 | 384 | 13.5 | -36.59 | -6.26 | -41.52 | 286 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.20 | -8.10 | -60.74 | 658 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.87 | -8.22 | -58.05 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -35.11 | -99.07 | 5452 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.55 | -24.50 | -83.87 | 1347 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.62 | -36.29 | -92.97 | 2262 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.24 | -23.79 | -89.92 | 1809 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.17 | -28.48 | -89.64 | 2125 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.41 | -22.56 | -84.17 | 1719 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.56 | -38.89 | -97.67 | 3281 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.88 | -39.09 | -95.97 | 3185 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.26 | -31.01 | -92.37 | 2136 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.50 | -27.32 | -79.34 | 1485 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -50.15 | -99.73 | 6099 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -49.79 | -6.95 | -54.34 | 508 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.63 | -28.09 | -92.10 | 2400 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.03 | -32.49 | -93.05 | 2904 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.33 | -99.77 | 5786 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.11 | -35.80 | -92.15 | 2098 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.88 | -20.89 | -52.17 | 645 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.12 | -22.82 | -82.59 | 1816 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.53 | -9.70 | -62.17 | 1157 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.60 | -45.96 | -96.62 | 3058 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.27 | -3.10 | -39.54 | 224 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.84 | -5.48 | -48.15 | 492 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.49 | -99.15 | 4953 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.40 | -20.46 | -69.86 | 1224 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.15 | -37.19 | -94.19 | 2630 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.97 | -3.87 | -42.10 | 434 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.07 | -3.58 | -45.17 | 267 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.33 | -28.61 | -82.55 | 1565 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.92 | -99.74 | 6232 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.52 | -28.13 | -92.64 | 2484 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.22 | -21.64 | -86.42 | 1936 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.46 | -28.28 | -91.65 | 2090 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -45.99 | -98.34 | 3940 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.31 | -38.61 | -90.60 | 2198 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.83 | -26.78 | -66.83 | 806 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.55 | -16.33 | -66.69 | 1079 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.30 | -16.26 | -86.68 | 1802 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -43.77 | -98.24 | 4292 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.55 | -99.92 | 7904 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.73 | -4.22 | -42.06 | 199 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -36.94 | -4.35 | -44.88 | 273 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T18:08 | Copy: Insider buying | buy | RBCAA | 10.78 | — | entry |
| 2026-12-17T18:07 | Agent (rotation) | sell | CBIO | 4.91 | 0.51 | selected signal exited |
| 2026-12-17T18:07 | Copy: Insider buying | sell | CBIO | 10.78 | 1.13 | target is flat |
| 2026-12-17T17:50 | Ichimoku · 1h | buy | AMZN | 3.46 | — | rebalance up |
| 2026-12-17T17:50 | Ichimoku · 1h | sell | SOXL | 3.46 | 0.03 | rebalance down |
| 2026-12-17T17:45 | Agent (rotation) | buy | BITX | 1.98 | — | following VWAP reversion, MFI reversion |
| 2026-12-17T17:45 | Agent (rotation) | sell | MSFT | 1.86 | 0.01 | selected signal exited |
| 2026-12-17T17:45 | Gap and go | buy | NVDA | 2.34 | — | entry |
| 2026-12-17T17:45 | Gap and go | buy | BITX | 6.48 | — | entry |
| 2026-12-17T17:45 | Gap and go | sell | MSFT | 7.94 | 0.05 | target is flat |
| 2026-12-17T17:30 | Stochastic reversion · 1h | buy | SQQQ | 15.56 | — | entry signal |
| 2026-12-17T17:30 | Ichimoku · 1h | buy | AMZN | 3.51 | — | entry signal |
| 2026-12-17T17:30 | Ichimoku · 1h | sell | META | 3.51 | 0.03 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | UPRO | 1.84 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | TQQQ | 3.90 | — | entry |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | TECL | 3.90 | — | entry |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | SPY | 3.90 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | QQQ | 3.90 | — | entry |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | NVDA | 3.90 | — | entry |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | GOOGL | 3.90 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | AMZN | 3.90 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | XRP-USD | 4.32 | 0.08 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | SOL-USD | 4.33 | 0.08 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | PLTR | 4.26 | 0.17 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | ETH-USD | 4.43 | 0.14 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | DOGE-USD | 3.64 | 0.18 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | BTC-USD | 3.85 | 0.07 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | AMD | 4.34 | 0.45 | rebalance down |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | TNA | 2.45 | — | entry signal |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | TECL | 2.45 | — | entry |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | SPY | 2.45 | — | entry |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | QQQ | 2.45 | — | entry |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | MSFT | 2.45 | — | entry signal |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | IWM | 2.45 | — | entry signal |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | GOOGL | 2.45 | — | entry |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | ETHU | 2.45 | — | entry signal |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | AMZN | 2.45 | — | entry |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | sell | TSLA | 3.06 | 0.13 | rebalance down |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | sell | SOL-USD | 3.16 | 0.06 | rebalance down |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | sell | META | 3.18 | 0.15 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 18:10:05.000131+00:00 -> 2026-12-17 18:20:05.000131+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
