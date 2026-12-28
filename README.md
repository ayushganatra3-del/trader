# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-28T20:45:05.000196+00:00 · 117717 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.15 (-23.85%)

Closed trades 377, win rate 40.6%, fees £9.25, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.23 | -0.01 |
| MSTR | 15.17 | -0.07 |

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

### Market regime (QQQ, 2026-12-24)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 20.14 · VIX 14.82 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.3, PLTR 6.0, SPY 5.8, QQQ 5.6, META 5.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 45102 decisions in 3708 calls, $0.5563 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-28T20:45 | 5 / 11 / 15 | cash |  |
| Breezy | 2026-12-28T20:45 | 0 / 29 / 2 | cash |  |
| Boozy | 2026-12-28T20:45 | 5 / 24 / 2 | MSTR 63% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.18 | 21.18 | 0 | — | 8.38 | 2.79 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.57 | 2.51 | -4.61 | 18 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.74 | -0.30 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 11.34 | 3.24 | -3.77 | 197 |
| 6 | Copy: Insider buying | copy | 102.58 | 2.58 | 95 | 46.3 | 18.52 | 2.79 | -12.34 | 72 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.91 | 1.91 | 0 | — | 3.02 | 0.74 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.08 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.52 | -0.48 | 0 | — | -4.21 | -0.87 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.91 | -3.09 | 255 | 34.9 | -5.67 | -5.33 | -6.81 | 37 |
| 13 | Agent (rotation) | meta | 95.79 | -4.21 | 410 | 36.6 | 1.27 | 0.45 | -8.90 | 231 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.36 | -4.64 | 0 | — | -6.80 | -1.23 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 64 | 26.6 | -10.44 | -1.30 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.17 | -14.83 | 117 | 26.5 | -5.12 | -1.32 | -11.85 | 60 |
| 20 | Opening range 30m | breakout | 83.49 | -16.51 | 703 | 35.4 | -8.80 | -2.52 | -11.06 | 484 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.65 | -19.35 | 179 | 42.5 | -1.98 | -0.55 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 79.95 | -20.05 | 28 | 21.4 | -12.21 | -3.17 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.65 | -20.35 | 160 | 21.9 | -14.00 | -4.98 | -15.01 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.46 | -21.54 | 3 | 0.0 | -11.13 | -1.09 | -27.46 | 1 |
| 26 | Agent | meta | 76.15 | -23.85 | 377 | 40.6 | -16.77 | -3.51 | -19.74 | 197 |
| 27 | Parabolic SAR · 1h | trend | 74.92 | -25.08 | 332 | 29.2 | -19.10 | -3.13 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.71 | -27.29 | 252 | 40.9 | -21.91 | -3.89 | -22.63 | 128 |
| 29 | Opening range 15m | breakout | 72.04 | -27.96 | 908 | 33.4 | -18.60 | -5.07 | -19.65 | 631 |
| 30 | Keltner breakout · 1h | breakout | 70.03 | -29.97 | 230 | 28.3 | -25.79 | -5.65 | -28.01 | 160 |
| 31 | ADX DI cross · 1h | trend | 70.00 | -30.00 | 377 | 22.3 | -27.90 | -4.43 | -33.57 | 283 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.92 | -6.64 | -21.20 | 65 |
| 33 | Ichimoku · 1h | trend | 68.86 | -31.14 | 163 | 16.6 | -14.98 | -3.71 | -19.26 | 92 |
| 34 | Bollinger breakout · 1h | breakout | 68.24 | -31.76 | 319 | 28.5 | -22.59 | -4.29 | -29.73 | 198 |
| 35 | Daily: Momentum burst | daily | 68.19 | -31.82 | 52 | 30.8 | -31.20 | -3.87 | -37.58 | 34 |
| 36 | Donchian 55/20 · 1h | breakout | 66.79 | -33.21 | 141 | 12.8 | -24.34 | -5.80 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.61 | -34.39 | 310 | 24.8 | -31.38 | -4.88 | -35.30 | 204 |
| 38 | RSI momentum · 1h | momentum | 65.33 | -34.67 | 275 | 19.6 | -24.69 | -4.51 | -30.26 | 166 |
| 39 | Connors RSI(2) · 1h | reversion | 65.22 | -34.78 | 367 | 39.0 | -18.46 | -9.01 | -19.30 | 123 |
| 40 | MACD zero-line · 1h | trend | 64.04 | -35.96 | 281 | 26.7 | -26.23 | -5.33 | -29.14 | 170 |
| 41 | Donchian 20/10 · 1h | breakout | 63.79 | -36.21 | 274 | 23.0 | -24.80 | -4.61 | -29.39 | 181 |
| 42 | Max aggression: 1-day momentum | meta | 63.39 | -36.61 | 50 | 30.0 | -29.07 | -0.87 | -55.29 | 35 |
| 43 | Hold BTC | benchmark | 62.47 | -37.53 | 7 | 14.3 | -40.16 | -3.99 | -49.74 | 1 |
| 44 | Max aggression: 5-day momentum | meta | 61.34 | -38.66 | 38 | 34.2 | -40.43 | -1.18 | -60.88 | 22 |
| 45 | Stochastic reversion · 1h | reversion | 61.18 | -38.82 | 648 | 39.5 | -34.31 | -3.31 | -40.18 | 439 |
| 46 | EMA 20/50 cross · 1h | trend | 61.14 | -38.86 | 189 | 11.1 | -21.79 | -4.83 | -24.43 | 107 |
| 47 | ROC + volume · 1h | momentum | 59.94 | -40.06 | 676 | 29.7 | -31.22 | -4.81 | -38.18 | 326 |
| 48 | Heikin-Ashi · 1h | trend | 59.60 | -40.40 | 822 | 26.8 | -37.05 | -5.59 | -38.66 | 611 |
| 49 | Triple EMA stack · 1h | trend | 57.76 | -42.24 | 263 | 15.6 | -28.42 | -6.38 | -31.31 | 154 |
| 50 | EMA 9/21 cross · 1h | trend | 56.88 | -43.12 | 417 | 15.8 | -26.25 | -4.13 | -32.11 | 261 |
| 51 | OBV trend · 1h | momentum | 55.27 | -44.73 | 508 | 21.5 | -33.60 | -7.45 | -35.42 | 222 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.69 | -8.37 | -59.98 | 620 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.99 | -8.07 | -56.26 | 588 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.59 | -31.62 | -98.59 | 5318 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.67 | -26.03 | -83.71 | 1351 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.17 | -37.72 | -92.20 | 2232 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.10 | -22.88 | -88.15 | 1750 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.81 | -26.30 | -87.87 | 2123 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.03 | -21.81 | -81.03 | 1716 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.16 | -36.64 | -97.17 | 3203 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.35 | -37.79 | -95.35 | 3205 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.23 | -31.33 | -91.23 | 2261 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.52 | -27.76 | -78.52 | 1466 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -46.37 | -99.66 | 5988 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -41.44 | -5.63 | -47.90 | 469 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.90 | -26.21 | -89.93 | 2338 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.95 | -34.35 | -92.95 | 2924 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.48 | -99.68 | 5645 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.06 | -32.25 | -91.09 | 2079 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.14 | -23.70 | -54.15 | 648 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.84 | -24.12 | -83.95 | 1903 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.89 | -9.39 | -56.91 | 1129 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.51 | -42.37 | -95.52 | 2998 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.34 | -3.38 | -39.71 | 203 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.74 | -5.77 | -49.40 | 475 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -47.15 | -99.01 | 4806 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -66.86 | -18.65 | -66.88 | 1231 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.68 | -33.52 | -92.68 | 2609 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.34 | -3.92 | -40.44 | 400 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.63 | -4.84 | -46.35 | 238 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.31 | -26.27 | -80.32 | 1548 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.61 | -99.65 | 6056 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.34 | -27.89 | -92.35 | 2361 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.69 | -23.31 | -86.79 | 1914 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.54 | -28.04 | -91.61 | 2067 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -41.54 | -98.10 | 3838 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.13 | -39.07 | -90.18 | 2207 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.89 | -21.76 | -63.89 | 819 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.83 | -15.24 | -60.83 | 1072 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.63 | -16.02 | -85.69 | 1741 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.08 | -42.44 | -98.10 | 4192 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -98.87 | -99.89 | 7714 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.38 | -4.57 | -42.24 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.97 | -4.88 | -43.92 | 255 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-28T20:30 | VWAP reversion · 1h | buy | SQQQ | 18.18 | — | entry signal |
| 2026-12-28T20:30 | Trend pullback · 1h | buy | AMD | 12.47 | — | entry signal |
| 2026-12-28T20:30 | Trend pullback · 1h | sell | QQQ | 4.21 | 0.01 | rebalance down |
| 2026-12-28T20:30 | Trend pullback · 1h | sell | PLTR | 4.25 | 0.01 | rebalance down |
| 2026-12-28T20:30 | Trend pullback · 1h | sell | GOOGL | 4.00 | 0.01 | rebalance down |
| 2026-12-28T20:30 | Heikin-Ashi · 1h | buy | UPRO | 6.63 | — | entry signal |
| 2026-12-28T20:30 | Heikin-Ashi · 1h | buy | TQQQ | 6.63 | — | entry signal |
| 2026-12-28T20:30 | Heikin-Ashi · 1h | buy | TECL | 6.63 | — | entry signal |
| 2026-12-28T20:30 | Heikin-Ashi · 1h | buy | SPY | 6.63 | — | entry signal |
| 2026-12-28T20:30 | Heikin-Ashi · 1h | buy | SOXL | 6.63 | — | entry signal |
| 2026-12-28T20:30 | Heikin-Ashi · 1h | buy | QQQ | 6.63 | — | entry signal |
| 2026-12-28T20:30 | Heikin-Ashi · 1h | buy | PLTR | 6.63 | — | entry signal |
| 2026-12-28T20:30 | Heikin-Ashi · 1h | buy | NVDA | 6.63 | — | entry signal |
| 2026-12-28T20:30 | Heikin-Ashi · 1h | sell | GOOGL | 8.27 | -0.02 | rebalance down |
| 2026-12-28T20:13 | Copy: Insider buying | buy | PRLD | 7.49 | — | rebalance up |
| 2026-12-28T20:13 | Copy: Insider buying | buy | DMRA | 12.84 | — | entry |
| 2026-12-28T20:13 | Copy: Insider buying | buy | CRH | 12.84 | — | entry |
| 2026-12-28T20:13 | Copy: Insider buying | buy | CMCT | 12.84 | — | entry |
| 2026-12-28T20:13 | Copy: Insider buying | sell | RBCAA | 10.54 | -0.25 | target is flat |
| 2026-12-28T20:13 | Copy: Insider buying | sell | PROK | 9.69 | 1.10 | target is flat |
| 2026-12-28T20:13 | Copy: Insider buying | sell | HOOD | 13.83 | 1.86 | target is flat |
| 2026-12-28T20:13 | Copy: Insider buying | sell | FLG | 12.35 | 0.36 | target is flat |
| 2026-12-28T20:10 | Agent (aggressive) | buy | AMZN | 40.33 | — | following CCI reversion |
| 2026-12-28T20:10 | Agent | buy | AMZN | 15.24 | — | following CCI reversion |
| 2026-12-28T20:05 | Agent | buy | MSTR | 15.25 | — | following Williams %R, OBV trend |
| 2026-12-28T19:50 | OBV trend · 1h | buy | QQQ | 4.25 | — | entry |
| 2026-12-28T19:50 | OBV trend · 1h | sell | META | 4.99 | -0.03 | target is flat |
| 2026-12-28T19:50 | ROC + volume · 1h | buy | GOOGL | 4.00 | — | entry |
| 2026-12-28T19:30 | Connors RSI(2) · 1h | sell | TQQQ | 16.32 | 0.10 | exit signal |
| 2026-12-28T19:30 | Connors RSI(2) · 1h | sell | QQQ | 16.25 | 0.02 | exit signal |
| 2026-12-28T19:30 | Connors RSI(2) · 1h | sell | AMD | 16.39 | 0.12 | exit signal |
| 2026-12-28T19:30 | OBV trend · 1h | buy | COIN | 1.52 | — | entry signal |
| 2026-12-28T19:30 | Heikin-Ashi · 1h | buy | GOOGL | 14.94 | — | entry signal |
| 2026-12-28T19:30 | Heikin-Ashi · 1h | sell | SQQQ | 14.78 | -0.21 | exit signal |
| 2026-12-28T18:55 | Opening range 30m | buy | GOOGL | 6.93 | — | entry |
| 2026-12-28T18:55 | Opening range 30m | sell | BITX | 7.49 | -0.07 | exit signal |
| 2026-12-28T18:55 | Opening range 15m | buy | GOOGL | 5.98 | — | entry |
| 2026-12-28T18:55 | Opening range 15m | sell | BITX | 6.46 | -0.06 | exit signal |
| 2026-12-28T18:50 | OBV trend · 1h | buy | META | 5.02 | — | entry |
| 2026-12-28T18:50 | OBV trend · 1h | sell | TQQQ | 5.54 | 0.04 | target is flat |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
