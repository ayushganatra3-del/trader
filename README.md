# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T14:35:05.000128+00:00 · 87898 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.44 (-23.57%)

Closed trades 294, win rate 37.4%, fees £7.71, max drawdown -26.28%.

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.53 | 17.53 | 0 | — | 15.27 | 5.02 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 1.66 | 0.45 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.82 | 4.82 | 0 | — | 5.27 | 1.46 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 7.99 | 2.61 | -4.07 | 199 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.58 | -0.42 | 73 | 47.9 | 5.16 | 1.03 | -13.91 | 68 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.54 | -1.46 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.19 | -5.59 | 24 |
| 11 | Hold SPY | benchmark | 96.02 | -3.98 | 0 | — | -7.34 | -1.84 | -11.75 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.62 | -4.38 | 49 | 26.5 | -6.22 | -0.73 | -20.12 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -7.15 | -5.16 | -7.38 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -5.22 | -4.95 | -6.08 | 43 |
| 15 | Agent (rotation) | meta | 94.07 | -5.92 | 295 | 34.9 | 0.16 | 0.14 | -5.39 | 213 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.69 | -7.31 | 0 | — | -10.12 | -2.09 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -0.05 | 0.08 | -10.11 | 507 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.19 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -20.29 | -5.16 | -20.94 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.35 | -16.65 | 91 | 20.9 | -12.26 | -4.32 | -14.98 | 55 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 80.62 | -19.38 | 24 | 20.8 | -20.93 | -4.91 | -21.41 | 17 |
| 24 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -11.91 | -3.12 | -18.20 | 665 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -8.20 | -2.12 | -13.35 | 91 |
| 26 | Max aggression: 5-day momentum | meta | 77.99 | -22.01 | 30 | 40.0 | -51.46 | -2.07 | -67.33 | 22 |
| 27 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -22.23 | -4.69 | -24.91 | 208 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.11 | -4.35 | -25.93 | 154 |
| 29 | Parabolic SAR · 1h | trend | 75.22 | -24.78 | 253 | 30.4 | -26.14 | -5.55 | -26.43 | 183 |
| 30 | Volume breakout · 1h | breakout | 74.55 | -25.45 | 226 | 34.1 | -18.36 | -8.04 | -20.11 | 57 |
| 31 | Max aggression: 1-day momentum | meta | 74.21 | -25.79 | 38 | 28.9 | -53.34 | -3.06 | -63.62 | 35 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 73.27 | -26.73 | 3 | 0.0 | -21.24 | -2.59 | -33.66 | 1 |
| 33 | Connors RSI(2) · 1h | reversion | 72.88 | -27.12 | 270 | 39.3 | -16.95 | -7.35 | -16.95 | 71 |
| 34 | Ichimoku · 1h | trend | 72.51 | -27.49 | 129 | 15.5 | -24.12 | -6.01 | -24.12 | 92 |
| 35 | ADX DI cross · 1h | trend | 72.40 | -27.60 | 303 | 21.5 | -38.91 | -6.68 | -40.90 | 288 |
| 36 | Keltner breakout · 1h | breakout | 71.26 | -28.74 | 169 | 25.4 | -26.43 | -5.78 | -27.35 | 140 |
| 37 | Donchian 55/20 · 1h | breakout | 70.60 | -29.40 | 109 | 12.8 | -32.59 | -8.02 | -32.59 | 81 |
| 38 | Daily: Momentum burst | daily | 69.00 | -31.00 | 35 | 17.1 | -34.54 | -4.62 | -35.29 | 28 |
| 39 | Supertrend · 1h | trend | 66.60 | -33.40 | 247 | 21.1 | -36.67 | -6.35 | -37.21 | 213 |
| 40 | Bollinger breakout · 1h | breakout | 66.35 | -33.65 | 243 | 25.5 | -30.59 | -7.35 | -33.43 | 188 |
| 41 | MACD zero-line · 1h | trend | 63.73 | -36.27 | 228 | 21.9 | -32.13 | -7.58 | -34.05 | 185 |
| 42 | RSI momentum · 1h | momentum | 63.49 | -36.51 | 224 | 17.0 | -40.29 | -8.11 | -40.68 | 184 |
| 43 | Donchian 20/10 · 1h | breakout | 63.01 | -36.99 | 214 | 19.6 | -36.24 | -7.05 | -37.77 | 181 |
| 44 | OBV trend · 1h | momentum | 62.29 | -37.71 | 378 | 19.3 | -37.91 | -8.77 | -38.02 | 186 |
| 45 | EMA 20/50 cross · 1h | trend | 61.74 | -38.26 | 152 | 9.2 | -36.87 | -9.57 | -37.17 | 115 |
| 46 | Heikin-Ashi · 1h | trend | 61.37 | -38.63 | 651 | 24.6 | -41.77 | -7.07 | -44.72 | 599 |
| 47 | Triple EMA stack · 1h | trend | 60.45 | -39.55 | 198 | 14.6 | -36.66 | -8.24 | -37.12 | 135 |
| 48 | Stochastic reversion · 1h | reversion | 59.93 | -40.07 | 489 | 36.8 | -43.04 | -4.68 | -43.39 | 432 |
| 49 | ROC + volume · 1h | momentum | 59.73 | -40.27 | 524 | 27.7 | -34.70 | -5.98 | -35.40 | 309 |
| 50 | EMA 9/21 cross · 1h | trend | 58.92 | -41.08 | 346 | 13.6 | -40.26 | -7.99 | -42.15 | 294 |
| 51 | Hold BTC | benchmark | 58.74 | -41.26 | 6 | 0.0 | -46.54 | -5.86 | -52.47 | 1 |
| 52 | MACD cross · 1h | trend | 54.10 | -45.90 | 564 | 22.3 | -52.17 | -8.26 | -56.46 | 487 |
| 53 | MFI reversion · 1h | reversion | 52.95 | -47.05 | 625 | 31.8 | -45.63 | -6.11 | -48.39 | 203 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.37 | -9.92 | -60.37 | 706 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -60.22 | -9.91 | -60.22 | 595 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -35.90 | -98.93 | 5261 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.43 | -27.96 | -82.79 | 1349 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.81 | -38.53 | -92.85 | 2284 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.46 | -25.75 | -90.60 | 1856 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.81 | -28.13 | -88.89 | 2153 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.85 | -22.88 | -84.88 | 1788 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.75 | -39.68 | -97.77 | 3309 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.66 | -40.03 | -95.66 | 3169 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.36 | -32.78 | -92.36 | 2140 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.11 | -27.35 | -78.11 | 1467 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -54.96 | -99.76 | 6263 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.05 | -30.87 | -92.06 | 2414 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.47 | -31.67 | -93.47 | 3007 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.90 | -99.78 | 5915 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.19 | -35.95 | -92.19 | 2138 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.34 | -18.04 | -49.39 | 640 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.11 | -21.34 | -79.11 | 1672 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.55 | -10.60 | -60.57 | 1133 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.64 | -44.23 | -96.64 | 3059 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.58 | -4.28 | -40.02 | 216 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -53.95 | -8.54 | -53.95 | 495 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.27 | -54.64 | -99.27 | 5097 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.83 | -20.91 | -68.83 | 1165 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.52 | -36.61 | -93.53 | 2599 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -4.97 | -49.31 | 277 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -45.51 | -5.43 | -45.59 | 439 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.24 | -27.09 | -81.24 | 1558 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -60.10 | -99.77 | 6415 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.36 | -29.13 | -93.36 | 2522 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.94 | -21.29 | -86.95 | 2066 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.60 | -28.45 | -92.83 | 2160 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.51 | -48.41 | -98.51 | 4056 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.07 | -40.22 | -90.07 | 2199 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.70 | -26.21 | -65.71 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.12 | -19.04 | -68.15 | 1077 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.07 | -17.35 | -88.01 | 1858 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.37 | -47.42 | -98.37 | 4408 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -84.20 | -99.91 | 7987 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.56 | -5.91 | -49.44 | 310 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T14:35 | Max aggression: 5-day momentum | buy | SQQQ | 78.03 | — | entry |
| 2026-12-07T14:35 | Max aggression: 1-day momentum | buy | SQQQ | 74.24 | — | entry |
| 2026-12-07T14:35 | Agent (rotation) | buy | SQQQ | 7.84 | — | entry |
| 2026-12-07T14:35 | Agent (rotation) | sell | TECL | 7.28 | -0.90 | selected signal exited |
| 2026-12-07T14:35 | Agent (rotation) | sell | PLTR | 7.21 | 0.14 | selected signal exited |
| 2026-12-07T14:35 | Agent (rotation) | sell | GOOGL | 8.05 | -0.13 | selected signal exited |
| 2026-12-07T14:35 | Agent (rotation) | sell | AMD | 7.60 | -0.58 | selected signal exited |
| 2026-12-07T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | SQQQ | 95.67 | — | entry |
| 2026-12-07T14:35 | Daily: Momentum burst | buy | SQQQ | 17.26 | — | entry |
| 2026-12-07T14:35 | Daily: Momentum burst | sell | TECL | 16.36 | -2.03 | target is flat |
| 2026-12-07T14:35 | Daily: Momentum burst | sell | GOOGL | 17.72 | -0.35 | target is flat |
| 2026-12-07T14:35 | Daily: Momentum burst | sell | AMD | 16.94 | -1.37 | target is flat |
| 2026-12-07T14:35 | Copy: Insider buying | sell | PLTR | 12.67 | 1.25 | target is flat |
| 2026-12-07T14:35 | MFI reversion · 1h | buy | SQQQ | 13.24 | — | entry |
| 2026-12-07T14:35 | Stochastic reversion · 1h | buy | SPY | 8.57 | — | entry |
| 2026-12-07T14:35 | Stochastic reversion · 1h | buy | MSTR | 8.57 | — | entry |
| 2026-12-07T14:35 | Stochastic reversion · 1h | buy | MSFT | 8.57 | — | entry |
| 2026-12-07T14:35 | Stochastic reversion · 1h | buy | META | 8.57 | — | entry |
| 2026-12-07T14:35 | Stochastic reversion · 1h | buy | COIN | 8.57 | — | entry |
| 2026-12-07T14:35 | Stochastic reversion · 1h | buy | AMZN | 8.57 | — | entry |
| 2026-12-07T14:35 | Stochastic reversion · 1h | buy | AAPL | 8.57 | — | entry |
| 2026-12-07T14:35 | Connors RSI(2) · 1h | sell | TSLA | 16.31 | -2.21 | stop-loss |
| 2026-12-07T14:35 | Keltner breakout · 1h | sell | LABU | 17.36 | 0.35 | stop-loss |
| 2026-12-07T14:35 | Bollinger breakout · 1h | sell | LABU | 12.93 | -0.33 | target is flat |
| 2026-12-07T14:35 | Donchian 55/20 · 1h | buy | LABU | 2.96 | — | rebalance up |
| 2026-12-07T14:35 | OBV trend · 1h | buy | QQQ | 15.57 | — | entry |
| 2026-12-07T14:35 | RSI momentum · 1h | buy | XRP-USD | 7.05 | — | entry |
| 2026-12-07T14:35 | RSI momentum · 1h | buy | SOL-USD | 7.07 | — | entry |
| 2026-12-07T14:35 | RSI momentum · 1h | buy | ETH-USD | 7.07 | — | entry |
| 2026-12-07T14:35 | RSI momentum · 1h | buy | DOGE-USD | 7.07 | — | entry |
| 2026-12-07T14:35 | RSI momentum · 1h | buy | BTC-USD | 7.07 | — | entry |
| 2026-12-07T14:35 | RSI momentum · 1h | sell | TNA | 8.74 | 0.04 | rebalance down |
| 2026-12-07T14:35 | RSI momentum · 1h | sell | SQQQ | 9.44 | 0.33 | rebalance down |
| 2026-12-07T14:35 | RSI momentum · 1h | sell | LABU | 8.23 | 0.20 | rebalance down |
| 2026-12-07T14:35 | RSI momentum · 1h | sell | IWM | 8.91 | 0.03 | rebalance down |
| 2026-12-07T14:35 | ROC + volume · 1h | buy | SQQQ | 14.95 | — | entry |
| 2026-12-07T14:35 | ROC + volume · 1h | sell | XRP-USD | 14.66 | -0.60 | stop-loss |
| 2026-12-07T14:35 | Parabolic SAR · 1h | sell | LABU | 17.87 | -0.89 | stop-loss |
| 2026-12-07T14:35 | Supertrend · 1h | buy | ETH-USD | 3.72 | — | rebalance up |
| 2026-12-07T14:35 | Supertrend · 1h | sell | IWM | 3.72 | 0.10 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 14:35:05.000128+00:00 -> 2026-12-07 14:45:05.000128+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
