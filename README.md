# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T15:05:05.000105+00:00 · 87918 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.41 (-23.59%)

Closed trades 294, win rate 37.4%, fees £7.72, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.26 | -0.02 |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.80 | 17.80 | 0 | — | 14.81 | 4.86 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 1.43 | 0.41 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.39 | 4.39 | 0 | — | 4.95 | 1.39 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.00 | 0.00 | 257 | 31.9 | 7.88 | 2.57 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.54 | -1.46 | 0 | — | -0.28 | 0.08 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 97.89 | -2.11 | 75 | 49.3 | 2.73 | 0.63 | -13.91 | 68 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.19 | -5.59 | 24 |
| 11 | Hold SPY | benchmark | 95.87 | -4.12 | 0 | — | -7.41 | -1.86 | -11.68 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.37 | -4.63 | 50 | 26.0 | -6.47 | -0.77 | -20.12 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -7.36 | -5.31 | -7.38 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.74 | -5.26 | 194 | 33.5 | -5.46 | -5.18 | -6.08 | 46 |
| 15 | Agent (rotation) | meta | 93.45 | -6.55 | 297 | 35.0 | -0.66 | -0.09 | -6.18 | 217 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.70 | -8.30 | 0 | — | -11.15 | -2.30 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 89.71 | -10.29 | 549 | 36.4 | -0.10 | 0.06 | -10.11 | 511 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.19 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -20.83 | -5.31 | -20.94 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.26 | -16.74 | 91 | 20.9 | -12.35 | -4.38 | -14.98 | 55 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 80.67 | -19.33 | 24 | 20.8 | -21.28 | -5.00 | -21.52 | 17 |
| 24 | Opening range 15m | breakout | 80.66 | -19.34 | 714 | 34.0 | -11.59 | -3.02 | -18.20 | 670 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -11.50 | -2.92 | -15.49 | 95 |
| 26 | Max aggression: 5-day momentum | meta | 77.66 | -22.34 | 30 | 40.0 | -51.55 | -2.08 | -67.33 | 22 |
| 27 | Agent | meta | 76.41 | -23.59 | 294 | 37.4 | -22.76 | -4.83 | -25.38 | 208 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.11 | -4.35 | -25.93 | 154 |
| 29 | Parabolic SAR · 1h | trend | 74.87 | -25.13 | 253 | 30.4 | -26.79 | -5.68 | -27.08 | 183 |
| 30 | Volume breakout · 1h | breakout | 74.47 | -25.53 | 226 | 34.1 | -18.45 | -8.11 | -20.11 | 57 |
| 31 | Max aggression: 1-day momentum | meta | 73.89 | -26.11 | 38 | 28.9 | -53.42 | -3.06 | -63.62 | 35 |
| 32 | Connors RSI(2) · 1h | reversion | 72.82 | -27.18 | 270 | 39.3 | -17.01 | -7.35 | -17.35 | 71 |
| 33 | Ichimoku · 1h | trend | 72.53 | -27.46 | 129 | 15.5 | -24.09 | -6.00 | -24.44 | 92 |
| 34 | ADX DI cross · 1h | trend | 72.42 | -27.58 | 305 | 22.0 | -38.81 | -6.66 | -40.84 | 288 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 71.55 | -28.45 | 3 | 0.0 | -23.03 | -2.67 | -31.21 | 1 |
| 36 | Keltner breakout · 1h | breakout | 71.26 | -28.74 | 169 | 25.4 | -26.33 | -5.79 | -27.28 | 142 |
| 37 | Donchian 55/20 · 1h | breakout | 70.71 | -29.29 | 109 | 12.8 | -32.48 | -8.01 | -33.07 | 81 |
| 38 | Daily: Momentum burst | daily | 68.95 | -31.05 | 35 | 17.1 | -34.74 | -4.65 | -35.24 | 28 |
| 39 | Supertrend · 1h | trend | 67.02 | -32.98 | 247 | 21.1 | -36.29 | -6.25 | -37.34 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 66.28 | -33.72 | 243 | 25.5 | -30.66 | -7.38 | -33.42 | 188 |
| 41 | RSI momentum · 1h | momentum | 64.03 | -35.97 | 224 | 17.0 | -39.81 | -7.95 | -40.69 | 184 |
| 42 | MACD zero-line · 1h | trend | 63.66 | -36.34 | 228 | 21.9 | -32.15 | -7.60 | -33.99 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 63.27 | -36.73 | 214 | 19.6 | -35.56 | -6.87 | -37.37 | 181 |
| 44 | OBV trend · 1h | momentum | 62.37 | -37.63 | 380 | 19.2 | -38.26 | -8.89 | -38.38 | 188 |
| 45 | EMA 20/50 cross · 1h | trend | 62.14 | -37.86 | 153 | 9.2 | -36.62 | -9.54 | -37.24 | 116 |
| 46 | Heikin-Ashi · 1h | trend | 61.31 | -38.69 | 651 | 24.6 | -41.78 | -7.08 | -44.67 | 599 |
| 47 | Triple EMA stack · 1h | trend | 60.98 | -39.02 | 198 | 14.6 | -36.08 | -8.12 | -37.26 | 135 |
| 48 | Stochastic reversion · 1h | reversion | 60.13 | -39.87 | 490 | 36.7 | -42.95 | -4.69 | -43.67 | 432 |
| 49 | Hold BTC | benchmark | 59.99 | -40.01 | 6 | 0.0 | -45.10 | -5.56 | -52.20 | 1 |
| 50 | ROC + volume · 1h | momentum | 59.67 | -40.33 | 524 | 27.7 | -34.71 | -5.97 | -35.34 | 309 |
| 51 | EMA 9/21 cross · 1h | trend | 59.42 | -40.59 | 346 | 13.6 | -39.43 | -7.75 | -41.83 | 294 |
| 52 | MACD cross · 1h | trend | 54.05 | -45.95 | 564 | 22.3 | -52.08 | -8.28 | -56.20 | 488 |
| 53 | MFI reversion · 1h | reversion | 52.89 | -47.10 | 625 | 31.8 | -45.06 | -6.12 | -47.89 | 202 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.12 | -9.82 | -60.12 | 704 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -60.35 | -9.93 | -60.60 | 598 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -35.73 | -98.93 | 5277 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.51 | -28.18 | -82.83 | 1355 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.79 | -38.30 | -92.79 | 2279 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.45 | -25.74 | -90.59 | 1861 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.80 | -28.08 | -88.92 | 2158 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.86 | -22.90 | -84.87 | 1787 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.73 | -39.31 | -97.76 | 3307 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.66 | -40.04 | -95.66 | 3169 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.36 | -32.88 | -92.36 | 2138 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.16 | -27.42 | -78.16 | 1472 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -55.15 | -99.76 | 6278 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.05 | -30.87 | -92.07 | 2422 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.47 | -31.65 | -93.47 | 3006 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.55 | -99.78 | 5900 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.10 | -35.33 | -92.17 | 2135 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.34 | -18.04 | -49.39 | 640 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.27 | -21.43 | -79.27 | 1682 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.57 | -10.62 | -60.55 | 1133 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.62 | -43.92 | -96.62 | 3055 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.11 | -4.74 | -38.91 | 212 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -53.30 | -8.45 | -53.95 | 494 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.26 | -54.47 | -99.27 | 5109 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.77 | -20.86 | -68.85 | 1166 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.49 | -36.43 | -93.55 | 2606 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.71 | -4.89 | -49.30 | 277 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -45.32 | -5.41 | -45.49 | 439 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.22 | -27.10 | -81.27 | 1564 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -59.85 | -99.77 | 6426 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.29 | -28.97 | -93.38 | 2527 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.93 | -21.30 | -87.02 | 2085 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.56 | -28.32 | -92.83 | 2167 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.50 | -48.12 | -98.51 | 4068 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.10 | -40.57 | -90.10 | 2208 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.70 | -26.21 | -65.71 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.03 | -18.95 | -68.15 | 1080 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.07 | -17.34 | -88.01 | 1876 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.35 | -46.96 | -98.36 | 4417 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -85.15 | -99.91 | 7989 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.17 | -5.89 | -49.09 | 310 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T15:05 | Agent (rotation) | buy | PLTR | 7.79 | — | entry |
| 2026-12-07T15:05 | Agent (rotation) | buy | ETHU | 7.79 | — | entry |
| 2026-12-07T15:05 | Agent (rotation) | buy | COIN | 7.79 | — | entry |
| 2026-12-07T15:05 | Agent (rotation) | buy | BITX | 7.79 | — | entry |
| 2026-12-07T15:05 | Opening range 30m | buy | PLTR | 22.44 | — | entry signal |
| 2026-12-07T15:05 | Opening range 30m | buy | ETHU | 22.44 | — | entry signal |
| 2026-12-07T15:05 | Opening range 30m | buy | COIN | 22.44 | — | entry signal |
| 2026-12-07T15:05 | Opening range 30m | buy | BITX | 22.44 | — | entry signal |
| 2026-12-07T15:05 | Opening range 15m | buy | PLTR | 16.14 | — | entry signal |
| 2026-12-07T15:05 | Opening range 15m | buy | MSTR | 16.14 | — | entry signal |
| 2026-12-07T15:05 | Opening range 15m | buy | ETHU | 16.14 | — | entry signal |
| 2026-12-07T15:05 | Opening range 15m | buy | BITX | 16.14 | — | entry signal |
| 2026-12-07T15:05 | Opening range 15m | sell | COIN | 4.28 | 0.07 | rebalance down |
| 2026-12-07T15:00 | OBV trend · 1h | sell | SOL-USD | 15.53 | -0.33 | exit signal |
| 2026-12-07T15:00 | ADX DI cross · 1h | sell | ETH-USD | 18.06 | 0.38 | exit signal |
| 2026-12-07T15:00 | ADX DI cross · 1h | sell | DOGE-USD | 18.09 | 0.59 | exit signal |
| 2026-12-07T14:55 | Day trade: Stocks in Play ORB | sell | TQQQ | 23.72 | 0.04 | target is flat |
| 2026-12-07T14:55 | Opening range 15m | buy | COIN | 20.09 | — | entry signal |
| 2026-12-07T14:50 | Day trade: Stocks in Play ORB | buy | TQQQ | 23.68 | — | entry |
| 2026-12-07T14:50 | Day trade: Stocks in Play ORB | sell | AAPL | 23.67 | -0.07 | target is flat |
| 2026-12-07T14:50 | Day trade: ORB 5m · TQQQ/SQQQ | sell | SQQQ | 95.37 | -0.30 | target is flat |
| 2026-12-07T14:50 | Gap and go | sell | MSFT | 24.92 | -0.11 | exit signal |
| 2026-12-07T14:45 | Agent (rotation) | sell | SHMD | 3.93 | -0.01 | selected signal exited |
| 2026-12-07T14:45 | Agent (rotation) | sell | COHR | 4.33 | 0.38 | selected signal exited |
| 2026-12-07T14:45 | Day trade: Stocks in Play ORB | sell | META | 23.53 | -0.21 | target is flat |
| 2026-12-07T14:45 | Agent | buy | LABU | 15.29 | — | following Stochastic reversion, Connors RSI(2), Bollinger reversion |
| 2026-12-07T14:45 | Copy: Insider buying | buy | LRN | 14.00 | — | entry |
| 2026-12-07T14:45 | Copy: Insider buying | sell | SHMD | 11.91 | 0.58 | target is flat |
| 2026-12-07T14:45 | Copy: Insider buying | sell | COHR | 11.75 | 0.53 | target is flat |
| 2026-12-07T14:40 | Agent (rotation) | buy | LRN | 4.48 | — | entry |
| 2026-12-07T14:40 | Agent (rotation) | buy | LOMA | 4.48 | — | entry |
| 2026-12-07T14:40 | Agent (rotation) | buy | JBS | 4.48 | — | entry |
| 2026-12-07T14:40 | Day trade: Stocks in Play ORB | buy | META | 23.74 | — | entry |
| 2026-12-07T14:40 | Day trade: Stocks in Play ORB | buy | AAPL | 23.74 | — | entry |
| 2026-12-07T14:40 | Copy: Insider buying | buy | LOMA | 12.29 | — | entry |
| 2026-12-07T14:40 | Copy: Insider buying | buy | JBS | 14.23 | — | entry |
| 2026-12-07T14:40 | Stochastic reversion · 1h | sell | SPY | 8.54 | -0.03 | stop-loss |
| 2026-12-07T14:40 | OBV trend · 1h | sell | QQQ | 15.54 | -0.04 | stop-loss |
| 2026-12-07T14:40 | EMA 20/50 cross · 1h | buy | XRP-USD | 6.16 | — | entry |
| 2026-12-07T14:40 | EMA 20/50 cross · 1h | sell | QQQ | 6.84 | -0.12 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 15:05:05.000105+00:00 -> 2026-12-07 15:15:05.000105+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
