# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T15:36:05.000144+00:00 · 87946 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.25 (-23.75%)

Closed trades 294, win rate 37.4%, fees £7.73, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 30.53 | -0.12 |
| TNA | 15.23 | -0.07 |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 24.34 | 3.59 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.22 | 17.22 | 0 | — | 14.40 | 4.73 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.24 | 0.55 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.02 | 4.02 | 0 | — | 4.64 | 1.31 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.00 | 0.00 | 257 | 31.9 | 7.88 | 2.57 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.52 | -1.48 | 0 | — | -0.28 | 0.08 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 97.26 | -2.74 | 75 | 49.3 | 2.02 | 0.51 | -13.91 | 68 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.19 | -5.59 | 24 |
| 11 | Hold SPY | benchmark | 95.87 | -4.13 | 0 | — | -7.32 | -1.83 | -11.63 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.37 | -4.63 | 50 | 26.0 | -6.47 | -0.77 | -20.12 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -7.34 | -5.29 | -7.31 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.77 | -5.23 | 194 | 33.5 | -5.23 | -4.96 | -6.08 | 46 |
| 15 | Agent (rotation) | meta | 93.28 | -6.72 | 297 | 35.0 | -0.90 | -0.16 | -6.67 | 219 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.84 | -8.16 | 0 | — | -10.90 | -2.25 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 89.77 | -10.23 | 549 | 36.4 | 0.05 | 0.11 | -10.11 | 513 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.19 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -20.79 | -5.30 | -20.76 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.20 | -16.80 | 91 | 20.9 | -12.41 | -4.41 | -14.98 | 55 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 80.88 | -19.12 | 24 | 20.8 | -21.07 | -4.97 | -21.42 | 17 |
| 24 | Opening range 15m | breakout | 80.68 | -19.32 | 714 | 34.0 | -11.57 | -3.01 | -18.20 | 673 |
| 25 | Agent (aggressive) | meta | 78.78 | -21.22 | 133 | 36.8 | -10.28 | -2.70 | -14.40 | 94 |
| 26 | Max aggression: 5-day momentum | meta | 77.45 | -22.55 | 30 | 40.0 | -51.67 | -2.09 | -67.33 | 22 |
| 27 | Agent | meta | 76.25 | -23.75 | 294 | 37.4 | -22.74 | -4.83 | -25.24 | 210 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.11 | -4.35 | -25.93 | 154 |
| 29 | Parabolic SAR · 1h | trend | 74.75 | -25.25 | 255 | 30.2 | -26.89 | -5.70 | -27.30 | 185 |
| 30 | Volume breakout · 1h | breakout | 74.42 | -25.58 | 226 | 34.1 | -18.12 | -7.96 | -19.74 | 56 |
| 31 | Max aggression: 1-day momentum | meta | 73.69 | -26.31 | 38 | 28.9 | -53.53 | -3.07 | -63.62 | 35 |
| 32 | Connors RSI(2) · 1h | reversion | 72.73 | -27.27 | 271 | 39.5 | -17.09 | -7.35 | -17.35 | 72 |
| 33 | Ichimoku · 1h | trend | 72.37 | -27.63 | 130 | 16.2 | -24.26 | -6.04 | -24.44 | 92 |
| 34 | ADX DI cross · 1h | trend | 72.23 | -27.77 | 306 | 22.2 | -38.21 | -6.58 | -40.10 | 290 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 71.74 | -28.25 | 3 | 0.0 | -22.47 | -2.60 | -31.10 | 1 |
| 36 | Keltner breakout · 1h | breakout | 71.26 | -28.74 | 169 | 25.4 | -26.85 | -5.95 | -27.31 | 142 |
| 37 | Donchian 55/20 · 1h | breakout | 70.59 | -29.41 | 110 | 13.6 | -32.58 | -8.02 | -33.07 | 81 |
| 38 | Daily: Momentum burst | daily | 68.79 | -31.20 | 35 | 17.1 | -34.79 | -4.65 | -35.16 | 28 |
| 39 | Supertrend · 1h | trend | 66.97 | -33.03 | 249 | 21.3 | -36.02 | -6.19 | -37.09 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 66.24 | -33.77 | 243 | 25.5 | -30.91 | -7.46 | -33.43 | 186 |
| 41 | RSI momentum · 1h | momentum | 64.00 | -36.00 | 227 | 18.1 | -39.80 | -7.94 | -40.73 | 185 |
| 42 | MACD zero-line · 1h | trend | 63.62 | -36.38 | 228 | 21.9 | -32.71 | -7.71 | -34.50 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 63.20 | -36.80 | 215 | 20.0 | -35.33 | -6.80 | -37.23 | 180 |
| 44 | OBV trend · 1h | momentum | 62.41 | -37.59 | 380 | 19.2 | -38.39 | -8.94 | -38.55 | 190 |
| 45 | EMA 20/50 cross · 1h | trend | 62.18 | -37.83 | 153 | 9.2 | -36.41 | -9.72 | -37.07 | 116 |
| 46 | Heikin-Ashi · 1h | trend | 61.26 | -38.74 | 651 | 24.6 | -41.82 | -7.09 | -44.67 | 599 |
| 47 | Triple EMA stack · 1h | trend | 61.05 | -38.95 | 200 | 14.5 | -35.45 | -8.08 | -36.75 | 139 |
| 48 | Stochastic reversion · 1h | reversion | 60.31 | -39.69 | 490 | 36.7 | -43.46 | -4.76 | -44.09 | 432 |
| 49 | Hold BTC | benchmark | 60.23 | -39.77 | 6 | 0.0 | -44.79 | -5.50 | -52.14 | 1 |
| 50 | ROC + volume · 1h | momentum | 59.65 | -40.35 | 524 | 27.7 | -35.14 | -6.05 | -36.11 | 309 |
| 51 | EMA 9/21 cross · 1h | trend | 59.39 | -40.60 | 348 | 14.1 | -39.24 | -7.69 | -41.69 | 291 |
| 52 | MACD cross · 1h | trend | 54.00 | -46.00 | 564 | 22.3 | -52.37 | -8.32 | -56.43 | 488 |
| 53 | MFI reversion · 1h | reversion | 53.25 | -46.75 | 626 | 31.8 | -44.41 | -5.96 | -47.76 | 204 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.09 | -9.95 | -61.15 | 699 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -60.28 | -9.92 | -60.57 | 600 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -35.62 | -98.93 | 5290 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.44 | -27.98 | -82.84 | 1355 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.76 | -38.09 | -92.80 | 2280 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.39 | -25.57 | -90.52 | 1854 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.75 | -27.93 | -88.89 | 2156 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.86 | -22.90 | -84.87 | 1786 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.73 | -39.25 | -97.76 | 3313 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.63 | -39.71 | -95.65 | 3163 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.38 | -32.90 | -92.38 | 2143 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.09 | -27.32 | -78.18 | 1473 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -54.85 | -99.76 | 6283 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.03 | -30.83 | -92.09 | 2422 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.46 | -31.66 | -93.47 | 3007 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.66 | -99.78 | 5915 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.02 | -34.89 | -92.09 | 2134 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.34 | -18.04 | -49.39 | 640 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.26 | -21.43 | -79.34 | 1682 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.52 | -10.60 | -60.56 | 1137 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.62 | -43.87 | -96.62 | 3053 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.47 | -3.43 | -37.41 | 199 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -53.68 | -8.51 | -54.50 | 496 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.26 | -53.85 | -99.26 | 5105 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.90 | -20.98 | -68.98 | 1168 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.49 | -36.38 | -93.55 | 2607 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.12 | -4.93 | -49.85 | 276 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -45.43 | -5.42 | -45.51 | 439 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.18 | -26.99 | -81.27 | 1564 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -59.49 | -99.77 | 6422 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.28 | -28.91 | -93.36 | 2536 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.90 | -21.28 | -86.98 | 2093 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.50 | -28.15 | -92.81 | 2163 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.49 | -47.83 | -98.50 | 4065 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.08 | -40.45 | -90.16 | 2208 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.70 | -26.21 | -65.71 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.00 | -18.92 | -68.15 | 1080 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.06 | -17.34 | -88.00 | 1877 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.34 | -46.85 | -98.36 | 4409 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -85.37 | -99.91 | 7998 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.02 | -6.15 | -50.84 | 312 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T15:30 | MFI reversion · 1h | buy | MSFT | 13.21 | — | entry signal |
| 2026-12-07T15:30 | MFI reversion · 1h | buy | ETHU | 13.21 | — | entry signal |
| 2026-12-07T15:30 | MFI reversion · 1h | buy | BITX | 13.21 | — | entry signal |
| 2026-12-07T15:30 | MFI reversion · 1h | sell | SQQQ | 13.13 | -0.11 | exit signal |
| 2026-12-07T15:30 | Stochastic reversion · 1h | buy | TECL | 1.02 | — | entry signal |
| 2026-12-07T15:30 | Stochastic reversion · 1h | buy | SOXL | 7.52 | — | entry signal |
| 2026-12-07T15:30 | Connors RSI(2) · 1h | buy | LABU | 18.17 | — | entry signal |
| 2026-12-07T15:30 | Connors RSI(2) · 1h | sell | META | 19.24 | 0.72 | exit signal |
| 2026-12-07T15:30 | Keltner breakout · 1h | buy | SQQQ | 17.82 | — | entry signal |
| 2026-12-07T15:30 | Donchian 55/20 · 1h | sell | LABU | 16.70 | 0.25 | exit signal |
| 2026-12-07T15:30 | Donchian 20/10 · 1h | sell | LABU | 14.68 | -0.10 | exit signal |
| 2026-12-07T15:30 | OBV trend · 1h | buy | META | 15.59 | — | entry signal |
| 2026-12-07T15:30 | OBV trend · 1h | buy | GOOGL | 15.59 | — | entry signal |
| 2026-12-07T15:30 | RSI momentum · 1h | buy | META | 9.10 | — | entry signal |
| 2026-12-07T15:30 | RSI momentum · 1h | sell | TNA | 6.96 | -0.07 | exit signal |
| 2026-12-07T15:30 | RSI momentum · 1h | sell | LABU | 7.01 | 0.12 | exit signal |
| 2026-12-07T15:30 | RSI momentum · 1h | sell | IWM | 7.03 | -0.01 | exit signal |
| 2026-12-07T15:30 | ROC + volume · 1h | buy | META | 14.91 | — | entry signal |
| 2026-12-07T15:30 | ROC + volume · 1h | buy | AAPL | 14.91 | — | entry signal |
| 2026-12-07T15:30 | Ichimoku · 1h | sell | LABU | 18.23 | 1.36 | exit signal |
| 2026-12-07T15:30 | ADX DI cross · 1h | buy | META | 17.49 | — | entry signal |
| 2026-12-07T15:30 | ADX DI cross · 1h | buy | GOOGL | 18.05 | — | entry signal |
| 2026-12-07T15:30 | ADX DI cross · 1h | buy | AAPL | 18.05 | — | entry signal |
| 2026-12-07T15:30 | ADX DI cross · 1h | sell | LABU | 16.94 | -0.45 | exit signal |
| 2026-12-07T15:30 | Parabolic SAR · 1h | buy | META | 18.68 | — | entry signal |
| 2026-12-07T15:30 | Parabolic SAR · 1h | buy | GOOGL | 18.68 | — | entry signal |
| 2026-12-07T15:30 | Supertrend · 1h | buy | XRP-USD | 8.33 | — | entry |
| 2026-12-07T15:30 | Supertrend · 1h | buy | META | 8.33 | — | entry signal |
| 2026-12-07T15:30 | Supertrend · 1h | sell | TNA | 9.38 | 0.14 | exit signal |
| 2026-12-07T15:30 | Supertrend · 1h | sell | LABU | 9.13 | -0.43 | exit signal |
| 2026-12-07T15:30 | MACD cross · 1h | buy | AAPL | 13.50 | — | entry signal |
| 2026-12-07T15:30 | Triple EMA stack · 1h | buy | SOL-USD | 3.43 | — | rebalance up |
| 2026-12-07T15:30 | Triple EMA stack · 1h | buy | META | 12.14 | — | entry signal |
| 2026-12-07T15:30 | Triple EMA stack · 1h | buy | DOGE-USD | 3.49 | — | rebalance up |
| 2026-12-07T15:30 | Triple EMA stack · 1h | sell | TNA | 9.94 | -0.17 | exit signal |
| 2026-12-07T15:30 | Triple EMA stack · 1h | sell | IWM | 10.03 | -0.05 | exit signal |
| 2026-12-07T15:30 | EMA 9/21 cross · 1h | sell | TNA | 6.46 | -0.04 | exit signal |
| 2026-12-07T15:30 | EMA 9/21 cross · 1h | sell | IWM | 6.52 | -0.00 | exit signal |
| 2026-12-07T15:25 | Agent | buy | TNA | 15.30 | — | following CCI reversion |
| 2026-12-07T15:20 | Agent (rotation) | buy | NVDA | 5.18 | — | entry |

## Data problems on the last tick

- GURU: yfinance: $GURU: possibly delisted; no price data found  (5m 2026-12-06 15:36:05.000144+00:00 -> 2026-12-07 15:46:05.000144+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 15:36:05.000144+00:00 -> 2026-12-07 15:46:05.000144+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
