# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-26T18:05:05.000115+00:00 · 114701 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.58 (-23.42%)

Closed trades 373, win rate 40.5%, fees £9.17, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, PRLD 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-24)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 20.14 · VIX 14.82 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.3, PLTR 6.0, SPY 5.8, QQQ 5.6, META 5.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 16155 decisions in 3240 calls, $0.2258 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-26T18:05 | 2 / 3 / 0 | ETH-USD 16% |  |
| Breezy | 2026-12-26T18:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-26T18:05 | 3 / 2 / 0 | ETH-USD 72% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | AMZN | 2.98 | +0.96% | 7 |
| MFI reversion | META | 2.54 | +3.16% | 5 |
| Williams %R | MSTR | 2.44 | +4.81% | 12 |
| Z-score reversion | ETHU | 2.38 | +3.51% | 5 |
| Opening range 30m | UPRO | 2.37 | +8.51% | 5 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.75 | 20.75 | 0 | — | 8.61 | 2.74 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.89 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 1.19 | 0.36 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.94 | 3.94 | 315 | 36.5 | 13.76 | 3.86 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.58 | 3.58 | 91 | 45.1 | 14.82 | 2.36 | -12.34 | 72 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.85 | -0.39 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.06 | 2.06 | 0 | — | 0.74 | 0.29 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.29 | 0.29 | 39 | 28.2 | 4.60 | 1.18 | -3.82 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.59 | -0.41 | 0 | — | -2.75 | -0.48 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.84 | -3.16 | 250 | 35.6 | -5.12 | -4.16 | -7.14 | 40 |
| 13 | Agent (rotation) | meta | 96.57 | -3.43 | 405 | 37.0 | -0.21 | 0.05 | -8.90 | 222 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.42 | -4.58 | 0 | — | -5.67 | -0.98 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.02 | -4.99 | 62 | 27.4 | -8.83 | -1.04 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.83 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.73 | -13.27 | 114 | 27.2 | -4.22 | -1.07 | -12.42 | 64 |
| 20 | Opening range 30m | breakout | 84.48 | -15.52 | 683 | 36.3 | -6.57 | -1.81 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.23 | -18.77 | 176 | 42.0 | 0.63 | 0.29 | -7.24 | 82 |
| 23 | Daily: Bullish score | daily | 80.62 | -19.38 | 28 | 21.4 | -9.66 | -2.44 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 80.41 | -19.59 | 158 | 22.2 | -12.34 | -4.45 | -14.07 | 52 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.75 | -20.25 | 3 | 0.0 | -5.71 | -0.40 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 373 | 40.5 | -15.83 | -3.26 | -20.19 | 198 |
| 27 | Parabolic SAR · 1h | trend | 76.02 | -23.98 | 316 | 29.7 | -25.71 | -4.22 | -32.78 | 207 |
| 28 | Opening range 15m | breakout | 73.54 | -26.46 | 887 | 34.0 | -15.72 | -4.16 | -18.78 | 655 |
| 29 | VWAP reversion · 1h | reversion | 73.08 | -26.92 | 248 | 40.7 | -21.17 | -3.69 | -22.80 | 123 |
| 30 | Keltner breakout · 1h | breakout | 71.33 | -28.67 | 219 | 29.2 | -27.83 | -5.96 | -31.78 | 171 |
| 31 | Volume breakout · 1h | breakout | 70.97 | -29.03 | 284 | 34.5 | -18.14 | -6.79 | -18.14 | 67 |
| 32 | ADX DI cross · 1h | trend | 70.81 | -29.19 | 372 | 21.8 | -30.33 | -4.61 | -36.86 | 300 |
| 33 | Bollinger breakout · 1h | breakout | 69.76 | -30.24 | 303 | 29.7 | -22.56 | -4.26 | -32.17 | 206 |
| 34 | Ichimoku · 1h | trend | 69.46 | -30.54 | 155 | 16.1 | -19.95 | -4.54 | -22.76 | 101 |
| 35 | Daily: Momentum burst | daily | 69.17 | -30.82 | 51 | 31.4 | -30.11 | -3.62 | -37.58 | 35 |
| 36 | Connors RSI(2) · 1h | reversion | 67.82 | -32.18 | 348 | 39.4 | -16.44 | -7.59 | -16.89 | 110 |
| 37 | Donchian 55/20 · 1h | breakout | 67.76 | -32.24 | 137 | 13.1 | -26.16 | -6.30 | -27.57 | 99 |
| 38 | Max aggression: 1-day momentum | meta | 66.59 | -33.41 | 49 | 30.6 | -21.04 | -0.36 | -55.29 | 35 |
| 39 | Supertrend · 1h | trend | 66.56 | -33.45 | 305 | 24.9 | -26.09 | -4.12 | -31.75 | 204 |
| 40 | RSI momentum · 1h | momentum | 66.18 | -33.82 | 272 | 19.5 | -28.22 | -4.99 | -34.64 | 189 |
| 41 | MACD zero-line · 1h | trend | 64.95 | -35.05 | 276 | 27.2 | -23.49 | -4.55 | -28.36 | 171 |
| 42 | Donchian 20/10 · 1h | breakout | 64.91 | -35.09 | 266 | 23.7 | -25.69 | -4.77 | -32.18 | 188 |
| 43 | Max aggression: 5-day momentum | meta | 63.84 | -36.16 | 38 | 34.2 | -37.90 | -1.02 | -60.88 | 22 |
| 44 | Hold BTC | benchmark | 63.47 | -36.53 | 7 | 14.3 | -38.74 | -3.80 | -49.74 | 1 |
| 45 | Stochastic reversion · 1h | reversion | 62.32 | -37.68 | 638 | 39.5 | -32.36 | -3.01 | -39.24 | 435 |
| 46 | EMA 20/50 cross · 1h | trend | 61.87 | -38.13 | 185 | 10.8 | -23.29 | -4.82 | -27.16 | 113 |
| 47 | Heikin-Ashi · 1h | trend | 61.15 | -38.85 | 799 | 26.0 | -35.54 | -5.26 | -39.35 | 612 |
| 48 | ROC + volume · 1h | momentum | 60.92 | -39.08 | 653 | 30.2 | -30.38 | -4.54 | -39.73 | 335 |
| 49 | Triple EMA stack · 1h | trend | 58.47 | -41.53 | 254 | 15.7 | -27.73 | -5.40 | -31.43 | 166 |
| 50 | EMA 9/21 cross · 1h | trend | 57.61 | -42.40 | 411 | 15.8 | -24.69 | -4.04 | -32.89 | 267 |
| 51 | OBV trend · 1h | momentum | 55.76 | -44.24 | 488 | 20.7 | -38.56 | -7.78 | -40.88 | 231 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.11 | -8.00 | -60.10 | 638 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.54 | -7.94 | -55.70 | 588 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.74 | -32.31 | -98.74 | 5389 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.68 | -25.31 | -83.70 | 1345 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.22 | -36.33 | -92.23 | 2274 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.60 | -23.10 | -88.62 | 1804 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.11 | -25.97 | -88.11 | 2160 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.68 | -22.23 | -82.68 | 1797 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.18 | -35.82 | -97.18 | 3219 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.55 | -36.69 | -95.55 | 3288 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.84 | -30.78 | -91.84 | 2309 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.04 | -26.96 | -78.07 | 1505 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -46.45 | -99.68 | 6021 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -44.38 | -5.69 | -52.36 | 488 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.37 | -26.21 | -90.37 | 2398 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -33.07 | -93.38 | 2990 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.71 | -49.43 | -99.71 | 5727 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.45 | -31.96 | -91.46 | 2086 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.21 | -22.91 | -54.28 | 672 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.14 | -23.95 | -84.22 | 1948 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.24 | -9.25 | -58.80 | 1135 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.80 | -40.18 | -95.80 | 3098 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -43.66 | -4.39 | -45.28 | 203 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.62 | -5.34 | -48.24 | 476 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.07 | -47.03 | -99.07 | 4877 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.71 | -18.58 | -67.71 | 1252 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.91 | -32.70 | -92.91 | 2645 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.06 | -3.66 | -40.87 | 409 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.67 | -3.78 | -42.55 | 244 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.17 | -26.51 | -81.17 | 1602 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.68 | -48.75 | -99.68 | 6155 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.13 | -27.00 | -92.14 | 2365 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.07 | -21.97 | -86.09 | 1894 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.31 | -27.21 | -91.32 | 2067 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.22 | -41.96 | -98.22 | 3893 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.29 | -38.07 | -90.29 | 2239 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.78 | -22.84 | -64.81 | 832 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.45 | -15.46 | -62.91 | 1103 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.56 | -15.75 | -85.65 | 1771 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.12 | -41.07 | -98.13 | 4234 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -82.61 | -99.89 | 7829 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -29.82 | -3.77 | -41.91 | 180 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.45 | -5.14 | -46.59 | 248 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-26T18:00 | Stochastic reversion · 1h | buy | XRP-USD | 2.96 | — | rebalance up |
| 2026-12-26T18:00 | Stochastic reversion · 1h | buy | SOL-USD | 5.20 | — | rebalance up |
| 2026-12-26T18:00 | Stochastic reversion · 1h | buy | DOGE-USD | 5.25 | — | rebalance up |
| 2026-12-26T18:00 | Stochastic reversion · 1h | sell | BTC-USD | 10.42 | -0.07 | exit signal |
| 2026-12-26T17:00 | Stochastic reversion · 1h | buy | XRP-USD | 7.47 | — | rebalance up |
| 2026-12-26T17:00 | Stochastic reversion · 1h | sell | ETH-USD | 10.46 | -0.06 | exit signal |
| 2026-12-26T17:00 | Heikin-Ashi · 1h | sell | ETH-USD | 2.55 | -0.01 | exit signal |
| 2026-12-26T17:00 | MACD zero-line · 1h | buy | ETH-USD | 16.24 | — | entry signal |
| 2026-12-26T17:00 | Triple EMA stack · 1h | buy | ETH-USD | 2.92 | — | entry signal |
| 2026-12-26T17:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 3.03 | — | entry signal |
| 2026-12-26T15:00 | OBV trend · 1h | sell | XRP-USD | 2.91 | -0.03 | exit signal |
| 2026-12-26T14:00 | OBV trend · 1h | buy | XRP-USD | 2.94 | — | entry signal |
| 2026-12-26T14:00 | OBV trend · 1h | buy | ETH-USD | 2.94 | — | entry signal |
| 2026-12-26T14:00 | Parabolic SAR · 1h | buy | XRP-USD | 4.47 | — | entry signal |
| 2026-12-26T13:00 | Heikin-Ashi · 1h | buy | ETH-USD | 2.56 | — | entry signal |
| 2026-12-26T12:00 | Parabolic SAR · 1h | buy | ETH-USD | 4.75 | — | entry signal |
| 2026-12-26T08:00 | Connors RSI(2) · 1h | sell | XRP-USD | 13.57 | -0.17 | exit signal |
| 2026-12-26T08:00 | Connors RSI(2) · 1h | sell | SOL-USD | 16.90 | -0.29 | exit signal |
| 2026-12-26T08:00 | Connors RSI(2) · 1h | sell | ETH-USD | 13.60 | -0.12 | exit signal |
| 2026-12-26T08:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 13.55 | -0.19 | exit signal |
| 2026-12-26T08:00 | Connors RSI(2) · 1h | sell | BTC-USD | 10.20 | -0.02 | exit signal |
| 2026-12-26T05:00 | Stochastic reversion · 1h | buy | XRP-USD | 5.02 | — | entry signal |
| 2026-12-26T05:00 | Stochastic reversion · 1h | buy | SOL-USD | 10.39 | — | entry signal |
| 2026-12-26T05:00 | Stochastic reversion · 1h | buy | DOGE-USD | 10.39 | — | entry signal |
| 2026-12-26T05:00 | Stochastic reversion · 1h | sell | ETH-USD | 5.04 | -0.08 | rebalance down |
| 2026-12-26T05:00 | Stochastic reversion · 1h | sell | BTC-USD | 5.23 | -0.07 | rebalance down |
| 2026-12-26T05:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 3.15 | 0.22 | exit signal |
| 2026-12-26T04:15 | Stochastic reversion · 1h | sell | DOGE-USD | 15.52 | -0.35 | stop-loss |
| 2026-12-26T04:05 | Stochastic reversion · 1h | buy | ETH-USD | 6.00 | — | rebalance up |
| 2026-12-26T04:05 | Stochastic reversion · 1h | buy | DOGE-USD | 3.20 | — | rebalance up |
| 2026-12-26T04:05 | Stochastic reversion · 1h | buy | BTC-USD | 3.15 | — | rebalance up |
| 2026-12-26T04:05 | Stochastic reversion · 1h | sell | SOL-USD | 12.34 | -0.33 | stop-loss |
| 2026-12-26T04:01 | Connors RSI(2) · 1h | buy | BTC-USD | 3.40 | — | rebalance up |
| 2026-12-26T04:01 | Connors RSI(2) · 1h | sell | XRP-USD | 3.40 | -0.05 | rebalance down |
| 2026-12-26T04:00 | Connors RSI(2) · 1h | buy | BTC-USD | 6.82 | — | entry signal |
| 2026-12-26T04:00 | Connors RSI(2) · 1h | sell | ETH-USD | 3.43 | -0.04 | rebalance down |
| 2026-12-26T04:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 3.39 | -0.05 | rebalance down |
| 2026-12-26T04:00 | Donchian 20/10 · 1h | sell | XRP-USD | 2.76 | 0.07 | exit signal |
| 2026-12-26T04:00 | Donchian 20/10 · 1h | sell | BTC-USD | 3.64 | 0.03 | exit signal |
| 2026-12-26T04:00 | OBV trend · 1h | sell | SOL-USD | 3.06 | -0.04 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
