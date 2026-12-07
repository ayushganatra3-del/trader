# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T19:05:05.000124+00:00 · 88115 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.54 (-24.46%)

Closed trades 297, win rate 37.4%, fees £7.78, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| TNA | 15.01 | -0.07 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-07 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-04)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.33 · VIX 21.67 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.3, LABU 5.0, PLTR 4.6, SQQQ 4.4, IWM 4.2, AAPL 2.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 4020 decisions in 804 calls, $0.0561 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-07T04:56 | 1 / 3 / 1 | cash | HTTP 402: Insufficient credits. Add more using https://openrouter.ai/settings/credits |
| Breezy | 2026-12-07T04:56 | 0 / 5 / 0 | cash | HTTP 402: Insufficient credits. Add more using https://openrouter.ai/settings/credits |
| Boozy | 2026-12-07T04:56 | 2 / 3 / 0 | ETH-USD 69% | HTTP 402: Insufficient credits. Add more using https://openrouter.ai/settings/credits |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Stochastic reversion | LABU | 3.13 | +14.04% | 9 |
| Connors RSI(2) | LABU | 2.50 | +8.31% | 17 |
| Bollinger reversion | LABU | 2.50 | +7.84% | 8 |
| CCI reversion | TNA | 2.33 | +5.63% | 10 |
| Opening range 30m | TECL | 2.26 | +7.25% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 22.76 | 3.41 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.50 | 16.50 | 0 | — | 14.11 | 4.65 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.10 | 0.53 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.71 | 3.71 | 0 | — | 4.29 | 1.19 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.00 | 0.00 | 257 | 31.9 | 7.88 | 2.59 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.64 | -2.36 | 0 | — | -1.14 | -0.10 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.20 | -5.59 | 24 |
| 10 | Copy: Insider buying | copy | 96.48 | -3.52 | 75 | 49.3 | 1.13 | 0.36 | -13.91 | 68 |
| 11 | Hold SPY | benchmark | 95.43 | -4.57 | 0 | — | -7.05 | -1.76 | -11.46 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.37 | -4.63 | 50 | 26.0 | -6.47 | -0.78 | -20.12 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -7.21 | -5.11 | -7.16 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.03 | -5.97 | 196 | 33.2 | -5.97 | -5.54 | -6.43 | 47 |
| 15 | Agent (rotation) | meta | 92.45 | -7.55 | 301 | 34.6 | -1.66 | -0.36 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.33 | -8.67 | 0 | — | -11.63 | -2.43 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 88.79 | -11.21 | 553 | 36.2 | -1.18 | -0.27 | -10.11 | 517 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.84 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.21 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -20.42 | -5.12 | -20.38 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.51 | -16.49 | 91 | 20.9 | -12.08 | -4.25 | -14.98 | 55 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 80.89 | -19.11 | 24 | 20.8 | -20.00 | -4.73 | -20.50 | 17 |
| 24 | Opening range 15m | breakout | 79.79 | -20.21 | 719 | 33.8 | -12.76 | -3.38 | -18.20 | 676 |
| 25 | Max aggression: 5-day momentum | meta | 78.58 | -21.42 | 30 | 40.0 | -50.95 | -2.05 | -67.33 | 22 |
| 26 | Agent (aggressive) | meta | 78.17 | -21.83 | 135 | 37.0 | -10.11 | -2.64 | -13.17 | 90 |
| 27 | Agent | meta | 75.54 | -24.46 | 297 | 37.4 | -22.12 | -4.90 | -24.28 | 207 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -23.91 | -4.34 | -25.78 | 154 |
| 29 | Parabolic SAR · 1h | trend | 74.92 | -25.07 | 255 | 30.2 | -26.44 | -5.64 | -27.03 | 185 |
| 30 | Max aggression: 1-day momentum | meta | 74.77 | -25.23 | 38 | 28.9 | -52.84 | -3.04 | -63.62 | 35 |
| 31 | Volume breakout · 1h | breakout | 74.70 | -25.30 | 226 | 34.1 | -17.82 | -7.77 | -19.74 | 56 |
| 32 | Ichimoku · 1h | trend | 72.37 | -27.63 | 130 | 16.2 | -24.94 | -6.15 | -25.35 | 95 |
| 33 | Connors RSI(2) · 1h | reversion | 72.03 | -27.97 | 272 | 39.3 | -17.51 | -7.21 | -17.83 | 70 |
| 34 | ADX DI cross · 1h | trend | 71.70 | -28.30 | 308 | 22.1 | -38.38 | -6.68 | -39.78 | 293 |
| 35 | Keltner breakout · 1h | breakout | 71.46 | -28.54 | 169 | 25.4 | -27.20 | -6.14 | -27.51 | 143 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 71.16 | -28.84 | 3 | 0.0 | -21.12 | -2.42 | -30.17 | 1 |
| 37 | Donchian 55/20 · 1h | breakout | 70.01 | -29.99 | 112 | 13.4 | -33.18 | -8.13 | -33.29 | 81 |
| 38 | Daily: Momentum burst | daily | 68.61 | -31.39 | 35 | 17.1 | -34.56 | -4.66 | -34.92 | 28 |
| 39 | Bollinger breakout · 1h | breakout | 66.43 | -33.57 | 243 | 25.5 | -30.73 | -7.43 | -33.42 | 186 |
| 40 | Supertrend · 1h | trend | 66.40 | -33.60 | 252 | 21.8 | -36.56 | -6.35 | -37.09 | 217 |
| 41 | MACD zero-line · 1h | trend | 63.85 | -36.15 | 228 | 21.9 | -32.09 | -7.60 | -34.14 | 185 |
| 42 | RSI momentum · 1h | momentum | 63.75 | -36.25 | 228 | 18.0 | -40.05 | -8.07 | -40.67 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 63.31 | -36.69 | 215 | 20.0 | -34.63 | -6.70 | -36.53 | 179 |
| 44 | OBV trend · 1h | momentum | 62.28 | -37.72 | 381 | 19.2 | -38.22 | -8.93 | -38.26 | 191 |
| 45 | EMA 20/50 cross · 1h | trend | 61.61 | -38.39 | 154 | 9.1 | -37.19 | -9.84 | -37.30 | 117 |
| 46 | Heikin-Ashi · 1h | trend | 61.55 | -38.45 | 652 | 24.5 | -40.37 | -6.73 | -44.38 | 598 |
| 47 | Triple EMA stack · 1h | trend | 60.45 | -39.55 | 201 | 14.4 | -37.52 | -8.79 | -38.14 | 139 |
| 48 | Hold BTC | benchmark | 60.29 | -39.71 | 6 | 0.0 | -44.72 | -5.49 | -52.13 | 1 |
| 49 | Stochastic reversion · 1h | reversion | 59.97 | -40.03 | 492 | 36.8 | -45.00 | -4.99 | -45.25 | 441 |
| 50 | ROC + volume · 1h | momentum | 59.62 | -40.38 | 526 | 27.6 | -35.79 | -6.25 | -36.22 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 58.90 | -41.10 | 350 | 14.3 | -40.26 | -8.06 | -42.04 | 290 |
| 52 | MACD cross · 1h | trend | 54.14 | -45.86 | 564 | 22.3 | -52.45 | -8.44 | -56.43 | 491 |
| 53 | MFI reversion · 1h | reversion | 53.18 | -46.82 | 626 | 31.8 | -44.45 | -6.20 | -47.35 | 201 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.04 | -9.99 | -61.17 | 701 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.75 | -9.52 | -58.79 | 589 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -36.73 | -98.92 | 5305 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.53 | -28.92 | -82.71 | 1356 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.90 | -40.45 | -92.91 | 2292 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.61 | -26.44 | -90.61 | 1860 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.99 | -29.17 | -88.99 | 2163 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.22 | -23.76 | -85.25 | 1791 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.75 | -41.14 | -97.76 | 3317 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.70 | -41.68 | -95.70 | 3175 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.33 | -33.52 | -92.33 | 2128 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.45 | -28.13 | -78.46 | 1479 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -56.60 | -99.76 | 6269 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.17 | -31.36 | -92.17 | 2420 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.51 | -32.69 | -93.52 | 3006 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.10 | -99.78 | 5894 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.22 | -37.11 | -92.24 | 2138 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.05 | -18.53 | -50.05 | 645 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.79 | -21.67 | -79.87 | 1689 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.29 | -10.59 | -60.14 | 1137 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.66 | -46.43 | -96.66 | 3059 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -42.74 | -6.05 | -46.37 | 213 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -53.73 | -8.58 | -54.27 | 498 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.25 | -55.68 | -99.26 | 5080 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.53 | -21.30 | -69.55 | 1174 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.60 | -37.61 | -93.61 | 2608 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.39 | -4.77 | -47.83 | 268 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -45.55 | -5.47 | -45.91 | 451 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.66 | -27.56 | -81.66 | 1570 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -61.92 | -99.77 | 6410 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.31 | -29.74 | -93.37 | 2521 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.96 | -21.41 | -87.06 | 2084 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.51 | -28.64 | -92.70 | 2164 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.47 | -48.96 | -98.49 | 4033 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.24 | -41.74 | -90.24 | 2210 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.61 | -26.59 | -65.63 | 747 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.99 | -19.26 | -67.97 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.97 | -17.53 | -87.75 | 1852 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -47.83 | -98.33 | 4397 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -93.11 | -99.91 | 8014 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -47.05 | -6.40 | -51.59 | 302 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T19:00 | OBV trend · 1h | buy | XRP-USD | 15.58 | — | entry signal |
| 2026-12-07T19:00 | ROC + volume · 1h | sell | XRP-USD | 14.94 | -0.12 | exit signal |
| 2026-12-07T19:00 | Supertrend · 1h | sell | SOL-USD | 8.11 | -0.08 | exit signal |
| 2026-12-07T18:55 | ROC + volume · 1h | buy | META | 2.85 | — | rebalance up |
| 2026-12-07T18:40 | Day trade: Stocks in Play ORB | sell | SQQQ | 23.28 | -0.31 | target is flat |
| 2026-12-07T18:30 | MFI reversion · 1h | buy | PLTR | 5.94 | — | entry signal |
| 2026-12-07T18:30 | MFI reversion · 1h | sell | ETHU | 2.83 | 0.07 | rebalance down |
| 2026-12-07T18:30 | MFI reversion · 1h | sell | BITX | 3.11 | 0.14 | rebalance down |
| 2026-12-07T18:30 | Stochastic reversion · 1h | buy | QQQ | 1.73 | — | entry signal |
| 2026-12-07T18:30 | Stochastic reversion · 1h | buy | ETHU | 3.76 | — | entry signal |
| 2026-12-07T18:30 | Stochastic reversion · 1h | buy | AMD | 3.76 | — | entry signal |
| 2026-12-07T18:30 | Stochastic reversion · 1h | sell | SOXL | 3.70 | -0.03 | rebalance down |
| 2026-12-07T18:30 | Stochastic reversion · 1h | sell | COIN | 5.55 | 0.35 | exit signal |
| 2026-12-07T18:30 | ADX DI cross · 1h | sell | GOOGL | 8.03 | -0.03 | exit signal |
| 2026-12-07T18:30 | Supertrend · 1h | buy | COIN | 9.57 | — | entry signal |
| 2026-12-07T18:25 | Agent (rotation) | buy | MSTR | 4.43 | — | entry |
| 2026-12-07T18:25 | ROC + volume · 1h | buy | SQQQ | 3.00 | — | rebalance up |
| 2026-12-07T18:25 | Opening range 30m | buy | MSTR | 10.19 | — | entry signal |
| 2026-12-07T18:25 | Opening range 30m | buy | ETHU | 5.48 | — | rebalance up |
| 2026-12-07T18:25 | Opening range 30m | sell | COIN | 5.22 | 0.16 | rebalance down |
| 2026-12-07T18:25 | Opening range 30m | sell | BITX | 5.49 | 0.20 | rebalance down |
| 2026-12-07T18:25 | Opening range 30m | sell | AMD | 4.96 | -0.01 | rebalance down |
| 2026-12-07T18:16 | Opening range 15m | buy | MSTR | 9.16 | — | entry signal |
| 2026-12-07T18:16 | Opening range 15m | buy | ETHU | 4.91 | — | rebalance up |
| 2026-12-07T18:16 | Opening range 15m | sell | COIN | 4.64 | 0.14 | rebalance down |
| 2026-12-07T18:16 | Opening range 15m | sell | BITX | 4.83 | 0.10 | rebalance down |
| 2026-12-07T18:16 | Opening range 15m | sell | AMD | 4.60 | -0.01 | rebalance down |
| 2026-12-07T18:10 | Agent (rotation) | buy | ETHU | 5.14 | — | entry |
| 2026-12-07T18:10 | Opening range 30m | buy | ETHU | 7.19 | — | entry signal |
| 2026-12-07T18:10 | Opening range 30m | sell | NVDA | 7.19 | -0.05 | rebalance down |
| 2026-12-07T18:10 | Opening range 15m | buy | ETHU | 6.52 | — | entry signal |
| 2026-12-07T18:10 | Opening range 15m | sell | NVDA | 6.52 | -0.04 | rebalance down |
| 2026-12-07T17:45 | Opening range 30m | buy | SQQQ | 4.52 | — | rebalance up |
| 2026-12-07T17:45 | Opening range 30m | sell | BITX | 4.52 | 0.04 | rebalance down |
| 2026-12-07T17:35 | Agent (rotation) | buy | SQQQ | 5.91 | — | rebalance up |
| 2026-12-07T17:35 | Day trade: Stocks in Play ORB | buy | SQQQ | 23.58 | — | entry |
| 2026-12-07T17:35 | MACD cross · 1h | buy | MSFT | 2.71 | — | rebalance up |
| 2026-12-07T17:35 | MACD cross · 1h | sell | COIN | 2.71 | -0.00 | rebalance down |
| 2026-12-07T17:35 | Opening range 30m | buy | SQQQ | 9.01 | — | entry signal |
| 2026-12-07T17:35 | Opening range 30m | sell | COIN | 4.49 | 0.05 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 19:05:05.000124+00:00 -> 2026-12-07 19:15:05.000124+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
