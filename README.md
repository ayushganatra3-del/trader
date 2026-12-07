# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T17:06:05.000140+00:00 · 88013 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.70 (-24.30%)

Closed trades 297, win rate 37.4%, fees £7.78, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| TNA | 15.17 | +0.09 |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 22.76 | 3.38 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.38 | 16.39 | 0 | — | 13.89 | 4.53 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 1.85 | 0.48 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.40 | 3.40 | 0 | — | 4.11 | 1.18 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.00 | 0.00 | 257 | 31.9 | 7.88 | 2.57 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.53 | -1.47 | 0 | — | -0.28 | 0.08 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.62 | -3.38 | 75 | 49.3 | 1.26 | 0.38 | -13.91 | 68 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.19 | -5.59 | 24 |
| 11 | Hold SPY | benchmark | 95.55 | -4.45 | 0 | — | -7.64 | -1.91 | -11.61 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.37 | -4.63 | 50 | 26.0 | -6.47 | -0.77 | -20.12 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -7.16 | -5.17 | -7.22 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.34 | -5.66 | 195 | 33.3 | -5.46 | -5.18 | -6.08 | 46 |
| 15 | Agent (rotation) | meta | 92.59 | -7.41 | 301 | 34.6 | -1.55 | -0.33 | -7.16 | 220 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.38 | -8.62 | 0 | — | -11.45 | -2.37 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 88.76 | -11.24 | 553 | 36.2 | -1.14 | -0.26 | -10.11 | 514 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.19 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -20.31 | -5.17 | -20.53 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.49 | -16.51 | 91 | 20.9 | -12.10 | -4.23 | -14.98 | 55 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 80.86 | -19.14 | 24 | 20.8 | -20.15 | -4.74 | -20.71 | 17 |
| 24 | Opening range 15m | breakout | 79.77 | -20.23 | 719 | 33.8 | -12.55 | -3.30 | -18.20 | 672 |
| 25 | Max aggression: 5-day momentum | meta | 78.52 | -21.48 | 30 | 40.0 | -51.00 | -2.04 | -67.33 | 22 |
| 26 | Agent (aggressive) | meta | 78.17 | -21.83 | 135 | 37.0 | -8.59 | -2.33 | -12.02 | 89 |
| 27 | Agent | meta | 75.70 | -24.30 | 297 | 37.4 | -22.00 | -4.64 | -24.56 | 210 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -23.91 | -4.31 | -25.78 | 154 |
| 29 | Parabolic SAR · 1h | trend | 74.87 | -25.13 | 255 | 30.2 | -26.53 | -5.61 | -27.03 | 185 |
| 30 | Max aggression: 1-day momentum | meta | 74.72 | -25.28 | 38 | 28.9 | -52.89 | -3.02 | -63.62 | 35 |
| 31 | Volume breakout · 1h | breakout | 74.69 | -25.31 | 226 | 34.1 | -17.84 | -7.72 | -19.74 | 56 |
| 32 | Ichimoku · 1h | trend | 72.37 | -27.63 | 130 | 16.2 | -24.92 | -6.09 | -25.09 | 94 |
| 33 | Connors RSI(2) · 1h | reversion | 72.22 | -27.77 | 272 | 39.3 | -17.49 | -7.26 | -18.03 | 71 |
| 34 | Copy: Cathie Wood (ARKK) | copy | 71.59 | -28.41 | 3 | 0.0 | -22.84 | -2.65 | -31.10 | 1 |
| 35 | ADX DI cross · 1h | trend | 71.55 | -28.45 | 307 | 22.1 | -38.48 | -6.65 | -39.77 | 294 |
| 36 | Keltner breakout · 1h | breakout | 71.46 | -28.54 | 169 | 25.4 | -27.05 | -5.98 | -27.34 | 144 |
| 37 | Donchian 55/20 · 1h | breakout | 69.92 | -30.08 | 112 | 13.4 | -33.22 | -8.02 | -33.23 | 81 |
| 38 | Daily: Momentum burst | daily | 68.77 | -31.23 | 35 | 17.1 | -34.53 | -4.60 | -34.96 | 28 |
| 39 | Supertrend · 1h | trend | 66.49 | -33.51 | 251 | 21.5 | -37.61 | -6.50 | -38.13 | 220 |
| 40 | Bollinger breakout · 1h | breakout | 66.43 | -33.57 | 243 | 25.5 | -30.79 | -7.40 | -33.42 | 187 |
| 41 | MACD zero-line · 1h | trend | 63.84 | -36.16 | 228 | 21.9 | -32.54 | -7.62 | -34.56 | 186 |
| 42 | RSI momentum · 1h | momentum | 63.59 | -36.41 | 228 | 18.0 | -40.23 | -8.06 | -40.68 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 63.21 | -36.79 | 215 | 20.0 | -35.35 | -6.81 | -37.17 | 180 |
| 44 | OBV trend · 1h | momentum | 62.37 | -37.63 | 380 | 19.2 | -38.42 | -8.93 | -38.55 | 191 |
| 45 | EMA 20/50 cross · 1h | trend | 61.63 | -38.37 | 154 | 9.1 | -37.52 | -9.95 | -37.53 | 118 |
| 46 | Heikin-Ashi · 1h | trend | 61.44 | -38.56 | 651 | 24.6 | -41.42 | -6.99 | -44.45 | 601 |
| 47 | Triple EMA stack · 1h | trend | 60.27 | -39.73 | 201 | 14.4 | -36.90 | -8.24 | -37.32 | 139 |
| 48 | Hold BTC | benchmark | 60.12 | -39.88 | 6 | 0.0 | -44.99 | -5.54 | -52.22 | 1 |
| 49 | Stochastic reversion · 1h | reversion | 59.98 | -40.02 | 491 | 36.7 | -45.01 | -4.95 | -45.18 | 430 |
| 50 | ROC + volume · 1h | momentum | 59.49 | -40.51 | 525 | 27.6 | -35.94 | -6.23 | -36.22 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 58.75 | -41.25 | 350 | 14.3 | -40.36 | -8.04 | -41.96 | 290 |
| 52 | MACD cross · 1h | trend | 54.09 | -45.91 | 564 | 22.3 | -52.02 | -8.27 | -56.20 | 488 |
| 53 | MFI reversion · 1h | reversion | 52.71 | -47.29 | 626 | 31.8 | -44.45 | -5.99 | -47.88 | 202 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.97 | -9.97 | -62.14 | 699 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.66 | -9.77 | -59.81 | 596 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -36.23 | -98.93 | 5302 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.51 | -28.18 | -82.72 | 1356 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.89 | -39.13 | -92.90 | 2291 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.58 | -25.97 | -90.58 | 1855 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.88 | -28.33 | -88.88 | 2162 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.89 | -22.90 | -84.91 | 1792 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.75 | -39.81 | -97.76 | 3306 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.68 | -40.19 | -95.68 | 3169 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.36 | -32.71 | -92.36 | 2137 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.02 | -27.18 | -78.12 | 1473 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -54.31 | -99.76 | 6271 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.08 | -30.77 | -92.08 | 2412 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.48 | -31.69 | -93.50 | 3011 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.50 | -99.78 | 5906 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.14 | -35.69 | -92.14 | 2136 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.52 | -18.16 | -49.52 | 641 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.55 | -21.43 | -79.58 | 1683 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.83 | -10.63 | -60.77 | 1138 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.64 | -44.19 | -96.65 | 3057 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.19 | -4.18 | -39.08 | 210 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -54.00 | -8.54 | -54.32 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.26 | -53.80 | -99.26 | 5091 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.09 | -21.02 | -69.13 | 1165 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.52 | -36.47 | -93.52 | 2601 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.51 | -4.75 | -48.19 | 270 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -45.68 | -5.44 | -45.75 | 442 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.37 | -27.16 | -81.39 | 1567 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -59.65 | -99.77 | 6412 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.35 | -29.07 | -93.35 | 2523 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.95 | -21.15 | -86.98 | 2083 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.50 | -28.10 | -92.73 | 2159 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.50 | -48.04 | -98.51 | 4053 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.13 | -40.39 | -90.13 | 2196 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.70 | -26.21 | -65.71 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.95 | -18.94 | -67.96 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.97 | -17.29 | -87.83 | 1856 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.35 | -46.87 | -98.36 | 4404 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -84.61 | -99.91 | 7996 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -45.69 | -6.12 | -50.59 | 306 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T17:06 | Opening range 15m | buy | NVDA | 4.01 | — | rebalance up |
| 2026-12-07T17:06 | Opening range 15m | buy | BITX | 4.03 | — | rebalance up |
| 2026-12-07T17:00 | Agent (rotation) | sell | ETHU | 7.57 | -0.21 | selected signal exited |
| 2026-12-07T17:00 | RSI momentum · 1h | buy | XRP-USD | 3.49 | — | rebalance up |
| 2026-12-07T17:00 | RSI momentum · 1h | buy | SQQQ | 3.52 | — | rebalance up |
| 2026-12-07T17:00 | RSI momentum · 1h | buy | ETH-USD | 3.55 | — | rebalance up |
| 2026-12-07T17:00 | RSI momentum · 1h | buy | DOGE-USD | 3.54 | — | rebalance up |
| 2026-12-07T17:00 | RSI momentum · 1h | buy | BTC-USD | 3.37 | — | rebalance up |
| 2026-12-07T17:00 | RSI momentum · 1h | sell | SOL-USD | 6.99 | -0.08 | exit signal |
| 2026-12-07T17:00 | ROC + volume · 1h | buy | XRP-USD | 6.00 | — | rebalance up |
| 2026-12-07T17:00 | ROC + volume · 1h | sell | BTC-USD | 11.85 | -0.11 | exit signal |
| 2026-12-07T17:00 | ADX DI cross · 1h | sell | SOL-USD | 7.81 | -0.23 | exit signal |
| 2026-12-07T17:00 | Parabolic SAR · 1h | buy | BTC-USD | 17.59 | — | entry signal |
| 2026-12-07T17:00 | Supertrend · 1h | sell | ETH-USD | 9.44 | -0.06 | exit signal |
| 2026-12-07T17:00 | Triple EMA stack · 1h | buy | XRP-USD | 4.91 | — | rebalance up |
| 2026-12-07T17:00 | Triple EMA stack · 1h | buy | ETH-USD | 5.00 | — | rebalance up |
| 2026-12-07T17:00 | Triple EMA stack · 1h | buy | DOGE-USD | 3.05 | — | rebalance up |
| 2026-12-07T17:00 | Triple EMA stack · 1h | sell | SOL-USD | 11.88 | -0.31 | exit signal |
| 2026-12-07T17:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 3.20 | — | rebalance up |
| 2026-12-07T17:00 | EMA 9/21 cross · 1h | buy | SQQQ | 3.22 | — | rebalance up |
| 2026-12-07T17:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 3.26 | — | rebalance up |
| 2026-12-07T17:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 3.24 | — | rebalance up |
| 2026-12-07T17:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 3.09 | — | rebalance up |
| 2026-12-07T17:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 6.49 | -0.07 | exit signal |
| 2026-12-07T17:00 | Opening range 30m | buy | NVDA | 7.32 | — | rebalance up |
| 2026-12-07T17:00 | Opening range 30m | buy | COIN | 7.14 | — | rebalance up |
| 2026-12-07T17:00 | Opening range 30m | buy | BITX | 7.20 | — | rebalance up |
| 2026-12-07T17:00 | Opening range 30m | buy | AMD | 7.44 | — | rebalance up |
| 2026-12-07T17:00 | Opening range 30m | sell | ETHU | 14.67 | -0.42 | exit signal |
| 2026-12-07T17:00 | Opening range 15m | sell | ETHU | 15.93 | -0.34 | exit signal |
| 2026-12-07T16:50 | Agent (aggressive) | sell | LABU | 39.34 | 0.50 | selected signal exited |
| 2026-12-07T16:50 | Agent | sell | LABU | 15.28 | 0.19 | selected signal exited |
| 2026-12-07T16:50 | Opening range 15m | buy | NVDA | 4.50 | — | rebalance up |
| 2026-12-07T16:50 | Opening range 15m | buy | ETHU | 4.65 | — | rebalance up |
| 2026-12-07T16:50 | Opening range 15m | buy | COIN | 4.37 | — | rebalance up |
| 2026-12-07T16:50 | Opening range 15m | buy | BITX | 4.41 | — | rebalance up |
| 2026-12-07T16:50 | Opening range 15m | buy | AMD | 4.59 | — | rebalance up |
| 2026-12-07T16:50 | Opening range 15m | sell | MSTR | 11.32 | -0.24 | exit signal |
| 2026-12-07T16:45 | Agent | buy | TNA | 15.08 | — | following CCI reversion |
| 2026-12-07T16:35 | Agent (rotation) | sell | MSTR | 4.34 | -0.12 | selected signal exited |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 17:06:05.000140+00:00 -> 2026-12-07 17:16:05.000140+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
