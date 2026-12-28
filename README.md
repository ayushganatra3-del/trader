# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-28T21:45:05.000132+00:00 · 117776 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.08 (-23.92%)

Closed trades 379, win rate 40.4%, fees £9.26, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-28 | NNI 12%, KOD 12%, KNOP 12%, PRLD 12%, DMRA 12%, CMCT 12%, TEAM 12%, CRH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-28)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.36 · VIX 15.53 · last follow-through day 2026-11-11

Best bullish scores: META 6.6, AMZN 6.1, PLTR 6.0, SPY 5.8, TSLA 5.4, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 47067 decisions in 3885 calls, $0.5808 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-28T21:45 | 0 / 2 / 3 | cash |  |
| Breezy | 2026-12-28T21:45 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-28T21:45 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | MSTR | 2.36 | +2.43% | 9 |
| CCI reversion | AMZN | 2.30 | +0.60% | 5 |
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| OBV trend | MSTR | 2.23 | +5.17% | 8 |
| MFI reversion | TECL | 2.05 | +4.14% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.12 | 21.12 | 0 | — | 8.30 | 2.76 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.57 | 2.51 | -4.61 | 18 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.74 | -0.30 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 11.34 | 3.24 | -3.77 | 197 |
| 6 | Copy: Insider buying | copy | 102.77 | 2.77 | 95 | 46.3 | 18.72 | 2.81 | -12.34 | 72 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.73 | 1.73 | 0 | — | 2.83 | 0.70 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.08 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.59 | -0.41 | 0 | — | -4.16 | -0.85 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 97.01 | -2.99 | 256 | 35.2 | -5.58 | -5.19 | -6.81 | 37 |
| 13 | Agent (rotation) | meta | 95.79 | -4.21 | 410 | 36.6 | 1.27 | 0.45 | -8.90 | 231 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.39 | -4.62 | 0 | — | -6.80 | -1.23 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 64 | 26.6 | -10.44 | -1.30 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.17 | -14.83 | 117 | 26.5 | -5.12 | -1.32 | -11.85 | 60 |
| 20 | Opening range 30m | breakout | 83.40 | -16.60 | 714 | 36.0 | -8.91 | -2.55 | -11.06 | 484 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.60 | -19.40 | 180 | 42.2 | -2.04 | -0.57 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.02 | -19.98 | 28 | 21.4 | -12.15 | -3.15 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.80 | -20.20 | 160 | 21.9 | -13.82 | -4.93 | -15.01 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.69 | -21.31 | 3 | 0.0 | -10.89 | -1.06 | -27.46 | 1 |
| 26 | Agent | meta | 76.08 | -23.92 | 379 | 40.4 | -16.85 | -3.52 | -19.74 | 197 |
| 27 | Parabolic SAR · 1h | trend | 74.95 | -25.05 | 332 | 29.2 | -19.09 | -3.13 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.71 | -27.29 | 252 | 40.9 | -21.92 | -3.89 | -22.63 | 128 |
| 29 | Opening range 15m | breakout | 71.96 | -28.04 | 919 | 33.9 | -18.69 | -5.09 | -19.65 | 631 |
| 30 | ADX DI cross · 1h | trend | 70.08 | -29.92 | 377 | 22.3 | -27.85 | -4.43 | -33.57 | 285 |
| 31 | Keltner breakout · 1h | breakout | 69.99 | -30.01 | 230 | 28.3 | -25.54 | -5.59 | -27.71 | 159 |
| 32 | Ichimoku · 1h | trend | 68.91 | -31.09 | 163 | 16.6 | -14.96 | -3.71 | -19.26 | 92 |
| 33 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.92 | -6.64 | -21.20 | 65 |
| 34 | Daily: Momentum burst | daily | 68.22 | -31.78 | 52 | 30.8 | -31.17 | -3.87 | -37.58 | 34 |
| 35 | Bollinger breakout · 1h | breakout | 68.21 | -31.79 | 319 | 28.5 | -22.65 | -4.30 | -29.73 | 198 |
| 36 | Donchian 55/20 · 1h | breakout | 66.86 | -33.14 | 141 | 12.8 | -24.25 | -5.78 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.68 | -34.31 | 310 | 24.8 | -31.29 | -4.87 | -35.30 | 204 |
| 38 | RSI momentum · 1h | momentum | 65.40 | -34.60 | 275 | 19.6 | -24.63 | -4.49 | -30.26 | 166 |
| 39 | Connors RSI(2) · 1h | reversion | 65.22 | -34.78 | 367 | 39.0 | -18.46 | -9.01 | -19.30 | 123 |
| 40 | MACD zero-line · 1h | trend | 64.04 | -35.96 | 281 | 26.7 | -26.29 | -5.34 | -29.25 | 170 |
| 41 | Donchian 20/10 · 1h | breakout | 63.81 | -36.19 | 274 | 23.0 | -24.77 | -4.61 | -29.39 | 181 |
| 42 | Max aggression: 1-day momentum | meta | 63.13 | -36.87 | 50 | 30.0 | -29.38 | -0.89 | -55.29 | 35 |
| 43 | Hold BTC | benchmark | 62.64 | -37.36 | 7 | 14.3 | -39.86 | -3.97 | -49.74 | 1 |
| 44 | Max aggression: 5-day momentum | meta | 61.45 | -38.55 | 38 | 34.2 | -40.34 | -1.17 | -60.88 | 22 |
| 45 | Stochastic reversion · 1h | reversion | 61.23 | -38.77 | 649 | 39.6 | -34.20 | -3.30 | -40.18 | 439 |
| 46 | EMA 20/50 cross · 1h | trend | 61.23 | -38.77 | 189 | 11.1 | -21.68 | -4.81 | -24.43 | 107 |
| 47 | ROC + volume · 1h | momentum | 60.02 | -39.98 | 677 | 29.7 | -31.14 | -4.80 | -38.18 | 327 |
| 48 | Heikin-Ashi · 1h | trend | 59.84 | -40.16 | 822 | 26.8 | -36.50 | -5.50 | -38.35 | 609 |
| 49 | Triple EMA stack · 1h | trend | 57.86 | -42.14 | 263 | 15.6 | -28.30 | -6.35 | -31.31 | 154 |
| 50 | EMA 9/21 cross · 1h | trend | 56.94 | -43.06 | 417 | 15.8 | -26.16 | -4.13 | -32.00 | 261 |
| 51 | OBV trend · 1h | momentum | 55.32 | -44.68 | 509 | 21.4 | -33.52 | -7.43 | -35.42 | 222 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.51 | -8.34 | -59.98 | 620 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.93 | -8.05 | -56.26 | 588 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.58 | -31.62 | -98.59 | 5316 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.67 | -26.04 | -83.75 | 1351 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.22 | -37.80 | -92.25 | 2233 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.10 | -22.87 | -88.14 | 1749 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.88 | -26.36 | -87.89 | 2125 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.06 | -21.84 | -81.07 | 1717 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.16 | -36.68 | -97.17 | 3204 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.36 | -37.81 | -95.37 | 3206 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.16 | -31.02 | -91.16 | 2257 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.52 | -27.74 | -78.52 | 1465 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -46.35 | -99.66 | 5987 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -41.19 | -5.59 | -47.90 | 469 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.91 | -26.22 | -89.93 | 2338 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.95 | -34.38 | -92.95 | 2924 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.74 | -99.68 | 5646 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.10 | -32.35 | -91.11 | 2080 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.14 | -23.70 | -54.15 | 648 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.83 | -24.10 | -83.95 | 1903 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.76 | -9.37 | -56.91 | 1129 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.50 | -42.42 | -95.50 | 2996 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -29.81 | -3.15 | -36.58 | 198 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.51 | -5.72 | -49.40 | 475 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -47.18 | -99.02 | 4807 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.09 | -18.69 | -67.09 | 1235 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.70 | -33.57 | -92.70 | 2611 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.37 | -3.93 | -40.44 | 399 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.47 | -4.81 | -46.35 | 238 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.36 | -26.28 | -80.36 | 1549 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.64 | -99.65 | 6057 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.34 | -27.89 | -92.35 | 2362 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.69 | -23.31 | -86.79 | 1914 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.54 | -28.02 | -91.59 | 2066 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -41.52 | -98.10 | 3838 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.13 | -39.13 | -90.18 | 2206 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.89 | -21.76 | -63.89 | 819 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.84 | -15.25 | -60.90 | 1072 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.63 | -16.01 | -85.70 | 1742 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.09 | -42.46 | -98.10 | 4193 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -99.25 | -99.89 | 7719 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.25 | -4.55 | -42.24 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.56 | -4.96 | -43.92 | 256 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-28T21:01 | Stochastic reversion · 1h | sell | ETH-USD | 12.28 | 0.12 | exit signal |
| 2026-12-28T21:01 | ROC + volume · 1h | buy | SOL-USD | 4.00 | — | entry signal |
| 2026-12-28T20:55 | Day trade: Stocks in Play ORB | sell | SOXL | 24.94 | 0.83 | target is flat |
| 2026-12-28T20:55 | Agent (aggressive) | sell | AMZN | 40.27 | -0.07 | selected signal exited |
| 2026-12-28T20:55 | Agent | sell | MSTR | 15.12 | -0.12 | selected signal exited |
| 2026-12-28T20:55 | Agent | sell | AMZN | 15.21 | -0.03 | selected signal exited |
| 2026-12-28T20:55 | Opening range 30m | sell | UPRO | 7.54 | 0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | TQQQ | 7.59 | 0.03 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | TECL | 7.62 | 0.09 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | SPY | 7.55 | -0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | SOXL | 7.76 | 0.30 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | QQQ | 7.56 | 0.01 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | PLTR | 7.56 | -0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | NVDA | 7.60 | 0.09 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | GOOGL | 6.91 | -0.03 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | ETHU | 7.59 | 0.07 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | AMZN | 7.56 | 0.01 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | UPRO | 6.50 | 0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | TQQQ | 6.55 | 0.03 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | TECL | 6.58 | 0.08 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | SPY | 6.52 | -0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | SOXL | 6.70 | 0.28 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | QQQ | 6.53 | 0.01 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | PLTR | 6.52 | 0.01 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | NVDA | 6.56 | 0.08 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | GOOGL | 5.96 | -0.02 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | ETHU | 6.55 | 0.06 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 15m | sell | AMZN | 6.53 | 0.01 | end-of-day flatten |
| 2026-12-28T20:50 | OBV trend · 1h | buy | META | 1.03 | — | entry |
| 2026-12-28T20:50 | OBV trend · 1h | buy | AMD | 3.95 | — | entry |
| 2026-12-28T20:50 | OBV trend · 1h | sell | QQQ | 4.24 | -0.01 | target is flat |
| 2026-12-28T20:50 | ROC + volume · 1h | sell | GOOGL | 3.98 | -0.01 | target is flat |
| 2026-12-28T20:30 | VWAP reversion · 1h | buy | SQQQ | 18.18 | — | entry signal |
| 2026-12-28T20:30 | Trend pullback · 1h | buy | AMD | 12.47 | — | entry signal |
| 2026-12-28T20:30 | Trend pullback · 1h | sell | QQQ | 4.21 | 0.01 | rebalance down |
| 2026-12-28T20:30 | Trend pullback · 1h | sell | PLTR | 4.25 | 0.01 | rebalance down |
| 2026-12-28T20:30 | Trend pullback · 1h | sell | GOOGL | 4.00 | 0.01 | rebalance down |
| 2026-12-28T20:30 | Heikin-Ashi · 1h | buy | UPRO | 6.63 | — | entry signal |
| 2026-12-28T20:30 | Heikin-Ashi · 1h | buy | TQQQ | 6.63 | — | entry signal |
| 2026-12-28T20:30 | Heikin-Ashi · 1h | buy | TECL | 6.63 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
