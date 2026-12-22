# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T20:00:05.000130+00:00 · 109115 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.58 (-23.42%)

Closed trades 368, win rate 40.2%, fees £9.09, max drawdown -26.28%.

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

Today: 42291 decisions in 3561 calls, $0.5238 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T20:00 | 5 / 6 / 20 | DOGE-USD 14% |  |
| Breezy | 2026-12-22T20:00 | 0 / 28 / 3 | cash |  |
| Boozy | 2026-12-22T20:00 | 7 / 16 / 8 | ETHU 72% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 2.66 | +12.17% | 10 |
| MFI reversion | BITX | 2.58 | +12.65% | 5 |
| Z-score reversion | NVDA | 2.31 | +2.99% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.55 | 19.55 | 0 | — | 6.86 | 2.26 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.34 | 5.34 | 38 | 55.3 | 3.41 | 0.67 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.14 | -0.14 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.07 | 3.45 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.38 | 2.38 | 90 | 45.6 | 16.54 | 2.27 | -13.58 | 68 |
| 7 | Three white soldiers · 1h | momentum | 101.52 | 1.52 | 37 | 29.7 | 5.87 | 1.49 | -3.43 | 20 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.23 | 0.23 | 0 | — | 0.48 | 0.24 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.88 | -2.12 | 0 | — | -4.68 | -0.98 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.43 | -4.57 | 236 | 34.7 | -4.47 | -3.09 | -6.78 | 39 |
| 13 | Agent (rotation) | meta | 95.31 | -4.69 | 395 | 35.4 | -3.07 | -0.71 | -9.40 | 247 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.00 | -6.00 | 0 | — | -6.19 | -1.09 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.10 | -7.90 | 60 | 25.0 | -12.30 | -1.62 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.27 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.07 | -15.93 | 107 | 22.4 | -7.06 | -2.01 | -12.40 | 55 |
| 20 | Opening range 30m | breakout | 83.76 | -16.24 | 666 | 35.9 | -8.88 | -2.55 | -10.11 | 495 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.28 | -1.27 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.32 | -18.68 | 172 | 41.9 | 2.12 | 0.76 | -7.24 | 80 |
| 23 | Trend pullback · 1h | trend | 80.40 | -19.60 | 150 | 20.7 | -12.72 | -5.00 | -13.00 | 33 |
| 24 | Daily: Bullish score | daily | 80.01 | -19.99 | 28 | 21.4 | -13.53 | -3.43 | -15.82 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.16 | -21.84 | 3 | 0.0 | -9.54 | -0.86 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 368 | 40.2 | -16.20 | -3.37 | -21.10 | 195 |
| 27 | Opening range 15m | breakout | 74.17 | -25.83 | 860 | 34.0 | -17.22 | -4.60 | -17.78 | 644 |
| 28 | Parabolic SAR · 1h | trend | 72.97 | -27.03 | 302 | 29.1 | -29.68 | -5.10 | -33.98 | 188 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -24.10 | -4.32 | -24.54 | 134 |
| 30 | Volume breakout · 1h | breakout | 72.34 | -27.66 | 272 | 35.3 | -14.19 | -5.73 | -15.97 | 58 |
| 31 | Keltner breakout · 1h | breakout | 70.69 | -29.31 | 210 | 28.6 | -22.58 | -4.57 | -29.23 | 150 |
| 32 | Connors RSI(2) · 1h | reversion | 69.31 | -30.69 | 324 | 39.5 | -14.76 | -7.10 | -15.61 | 91 |
| 33 | ADX DI cross · 1h | trend | 69.28 | -30.72 | 371 | 21.6 | -35.84 | -5.53 | -39.63 | 303 |
| 34 | Ichimoku · 1h | trend | 67.80 | -32.20 | 148 | 14.9 | -22.74 | -5.40 | -23.36 | 94 |
| 35 | Donchian 55/20 · 1h | breakout | 66.95 | -33.05 | 131 | 13.7 | -28.27 | -6.97 | -29.01 | 88 |
| 36 | Bollinger breakout · 1h | breakout | 66.75 | -33.25 | 292 | 28.4 | -26.30 | -4.98 | -32.89 | 196 |
| 37 | MACD zero-line · 1h | trend | 66.64 | -33.36 | 270 | 27.4 | -21.70 | -4.09 | -27.93 | 172 |
| 38 | Daily: Momentum burst | daily | 65.69 | -34.31 | 41 | 14.6 | -35.43 | -4.60 | -37.84 | 36 |
| 39 | Supertrend · 1h | trend | 65.53 | -34.47 | 292 | 25.0 | -32.82 | -5.05 | -36.19 | 199 |
| 40 | RSI momentum · 1h | momentum | 64.20 | -35.80 | 267 | 19.1 | -32.16 | -6.01 | -36.77 | 176 |
| 41 | Donchian 20/10 · 1h | breakout | 63.57 | -36.43 | 257 | 23.0 | -30.70 | -5.30 | -35.53 | 180 |
| 42 | Max aggression: 1-day momentum | meta | 61.95 | -38.05 | 47 | 29.8 | -27.53 | -0.74 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 61.07 | -38.93 | 615 | 38.4 | -37.45 | -3.76 | -41.98 | 439 |
| 44 | EMA 20/50 cross · 1h | trend | 60.99 | -39.01 | 181 | 11.0 | -26.12 | -5.54 | -29.54 | 111 |
| 45 | Heikin-Ashi · 1h | trend | 59.52 | -40.48 | 785 | 26.1 | -35.19 | -5.09 | -39.22 | 590 |
| 46 | Hold BTC | benchmark | 58.28 | -41.72 | 7 | 14.3 | -46.51 | -5.20 | -51.58 | 1 |
| 47 | ROC + volume · 1h | momentum | 57.91 | -42.09 | 630 | 28.9 | -34.44 | -5.31 | -39.87 | 316 |
| 48 | Triple EMA stack · 1h | trend | 57.19 | -42.81 | 245 | 15.5 | -31.43 | -6.36 | -34.24 | 149 |
| 49 | Max aggression: 5-day momentum ⏸ | meta | 55.95 | -44.05 | 38 | 34.2 | -58.85 | -2.32 | -67.77 | 24 |
| 50 | EMA 9/21 cross · 1h | trend | 55.73 | -44.27 | 401 | 14.7 | -34.28 | -6.01 | -38.58 | 280 |
| 51 | OBV trend · 1h | momentum | 55.05 | -44.95 | 472 | 20.1 | -39.76 | -8.35 | -41.30 | 207 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.26 | -8.82 | -62.59 | 660 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.98 | -9.20 | -58.75 | 603 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -34.59 | -98.93 | 5352 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.99 | -26.10 | -84.05 | 1349 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.41 | -36.97 | -92.44 | 2231 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.55 | -24.86 | -89.62 | 1808 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.95 | -28.62 | -88.95 | 2127 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.04 | -21.92 | -82.05 | 1731 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.49 | -39.00 | -97.50 | 3269 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.62 | -38.90 | -95.63 | 3163 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.02 | -31.56 | -92.02 | 2189 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.40 | -27.11 | -77.55 | 1467 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -49.94 | -99.73 | 6141 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.61 | -6.65 | -52.69 | 481 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.21 | -28.57 | -91.23 | 2368 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -32.15 | -93.09 | 2953 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -57.10 | -99.77 | 5781 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.31 | -36.82 | -92.32 | 2112 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.14 | -23.08 | -53.25 | 660 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.73 | -26.17 | -84.74 | 1868 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.55 | -9.55 | -59.51 | 1134 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.16 | -44.68 | -96.16 | 3026 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.19 | -3.32 | -35.36 | 224 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -44.82 | -6.06 | -49.76 | 486 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -51.34 | -99.18 | 4958 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.71 | -20.10 | -68.83 | 1208 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.68 | -37.43 | -93.70 | 2606 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.96 | -4.45 | -42.55 | 422 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.24 | -4.24 | -45.99 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.76 | -30.03 | -82.76 | 1557 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.72 | -99.74 | 6228 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.63 | -28.33 | -92.68 | 2455 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.94 | -22.46 | -87.10 | 1959 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.72 | -27.92 | -91.80 | 2089 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.42 | -46.86 | -98.42 | 3945 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.95 | -42.47 | -91.02 | 2232 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.81 | -29.69 | -66.81 | 808 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -65.53 | -16.99 | -65.53 | 1074 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.54 | -16.78 | -87.83 | 1855 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.29 | -44.95 | -98.30 | 4282 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -100.09 | -99.90 | 7796 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.80 | -4.62 | -42.06 | 195 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.71 | -5.62 | -49.47 | 284 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T20:00 | Agent (rotation) | buy | DOGE-USD | 7.94 | — | entry |
| 2026-12-22T20:00 | Stochastic reversion · 1h | buy | COIN | 5.09 | — | entry |
| 2026-12-22T20:00 | Stochastic reversion · 1h | sell | ETH-USD | 5.12 | 0.06 | exit signal |
| 2026-12-22T20:00 | Squeeze breakout · 1h | buy | DOGE-USD | 21.03 | — | entry signal |
| 2026-12-22T20:00 | Bollinger breakout · 1h | buy | DOGE-USD | 16.70 | — | entry signal |
| 2026-12-22T20:00 | Donchian 20/10 · 1h | buy | DOGE-USD | 2.72 | — | entry signal |
| 2026-12-22T20:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 3.10 | — | entry signal |
| 2026-12-22T19:55 | Day trade: Stocks in Play ORB | buy | ETHU | 23.89 | — | entry |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | TQQQ | 11.59 | -0.10 | exit signal |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | SPY | 11.50 | 0.00 | exit signal |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | QQQ | 11.53 | -0.03 | exit signal |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | PLTR | 11.54 | -0.05 | exit signal |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | GOOGL | 11.54 | 0.01 | exit signal |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | AMD | 11.60 | 0.06 | exit signal |
| 2026-12-22T19:30 | Heikin-Ashi · 1h | sell | SQQQ | 14.83 | -0.13 | exit signal |
| 2026-12-22T19:30 | ADX DI cross · 1h | buy | TECL | 3.27 | — | entry signal |
| 2026-12-22T19:30 | MACD zero-line · 1h | sell | AMZN | 13.44 | 0.16 | exit signal |
| 2026-12-22T19:30 | Triple EMA stack · 1h | sell | NVDA | 3.38 | -0.03 | exit signal |
| 2026-12-22T18:45 | Opening range 30m | sell | SQQQ | 20.77 | -0.26 | exit signal |
| 2026-12-22T18:45 | Opening range 15m | sell | SQQQ | 18.39 | -0.20 | exit signal |
| 2026-12-22T18:40 | Agent (aggressive) | sell | BITX | 40.62 | -0.08 | selected signal exited |
| 2026-12-22T18:40 | Agent | sell | NVDA | 15.33 | 0.01 | selected signal exited |
| 2026-12-22T18:40 | Agent | sell | BITX | 15.29 | -0.03 | selected signal exited |
| 2026-12-22T18:35 | Agent (rotation) | sell | META | 7.97 | 0.00 | selected signal exited |
| 2026-12-22T18:35 | Agent (aggressive) | buy | BITX | 40.70 | — | following MFI reversion, RSI(14) reversion |
| 2026-12-22T18:35 | Agent | buy | NVDA | 15.32 | — | following Z-score reversion |
| 2026-12-22T18:35 | Agent | buy | BITX | 15.32 | — | following MFI reversion, RSI(14) reversion |
| 2026-12-22T18:35 | Gap and go | sell | META | 25.81 | 0.01 | stop-loss |
| 2026-12-22T18:30 | Agent | sell | AMZN | 15.32 | 0.02 | selected signal exited |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | TQQQ | 5.02 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | TNA | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | TECL | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | SOXL | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | QQQ | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | NVDA | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | IWM | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | ETHU | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | AMD | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | sell | XRP-USD | 9.86 | -0.12 | rebalance down |
| 2026-12-22T18:30 | Stochastic reversion · 1h | sell | LABU | 9.97 | -0.14 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
