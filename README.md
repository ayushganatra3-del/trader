# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T18:35:05.000158+00:00 · 88087 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.63 (-24.37%)

Closed trades 297, win rate 37.4%, fees £7.78, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| TNA | 15.10 | +0.02 |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.81 | 16.81 | 0 | — | 14.30 | 4.69 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.21 | 0.55 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.82 | 3.82 | 0 | — | 4.28 | 1.22 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.00 | 0.00 | 257 | 31.9 | 7.88 | 2.57 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.50 | -1.50 | 0 | — | -0.28 | 0.08 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.55 | -3.45 | 75 | 49.3 | 1.23 | 0.38 | -13.91 | 68 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.19 | -5.59 | 24 |
| 11 | Hold SPY | benchmark | 95.55 | -4.45 | 0 | — | -7.53 | -1.89 | -11.55 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.37 | -4.63 | 50 | 26.0 | -6.47 | -0.77 | -20.12 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -7.16 | -5.16 | -7.16 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.08 | -5.92 | 195 | 33.3 | -5.92 | -5.47 | -6.38 | 47 |
| 15 | Agent (rotation) | meta | 92.86 | -7.14 | 301 | 34.6 | -1.35 | -0.28 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.03 | -8.97 | 0 | — | -11.76 | -2.43 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 89.54 | -10.46 | 553 | 36.2 | -0.32 | -0.01 | -10.11 | 517 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.19 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -20.29 | -5.16 | -20.38 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.41 | -16.59 | 91 | 20.9 | -12.08 | -4.24 | -14.95 | 55 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 80.87 | -19.13 | 24 | 20.8 | -20.12 | -4.73 | -20.50 | 17 |
| 24 | Opening range 15m | breakout | 80.47 | -19.53 | 719 | 33.8 | -12.00 | -3.14 | -18.20 | 676 |
| 25 | Max aggression: 5-day momentum | meta | 78.23 | -21.77 | 30 | 40.0 | -51.17 | -2.05 | -67.33 | 22 |
| 26 | Agent (aggressive) | meta | 78.17 | -21.83 | 135 | 37.0 | -10.07 | -2.60 | -13.13 | 90 |
| 27 | Agent | meta | 75.63 | -24.37 | 297 | 37.4 | -21.75 | -4.76 | -24.39 | 209 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -23.91 | -4.31 | -25.78 | 154 |
| 29 | Parabolic SAR · 1h | trend | 75.15 | -24.85 | 255 | 30.2 | -26.25 | -5.56 | -27.03 | 186 |
| 30 | Volume breakout · 1h | breakout | 74.61 | -25.39 | 226 | 34.1 | -17.91 | -7.78 | -19.74 | 56 |
| 31 | Max aggression: 1-day momentum | meta | 74.44 | -25.56 | 38 | 28.9 | -53.05 | -3.03 | -63.62 | 35 |
| 32 | Ichimoku · 1h | trend | 72.37 | -27.63 | 130 | 16.2 | -24.92 | -6.09 | -25.09 | 94 |
| 33 | Connors RSI(2) · 1h | reversion | 72.11 | -27.89 | 272 | 39.3 | -17.41 | -7.16 | -17.83 | 70 |
| 34 | ADX DI cross · 1h | trend | 72.01 | -27.99 | 308 | 22.1 | -38.04 | -6.54 | -39.78 | 293 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 71.46 | -28.54 | 3 | 0.0 | -22.50 | -2.60 | -30.69 | 1 |
| 36 | Keltner breakout · 1h | breakout | 71.43 | -28.57 | 169 | 25.4 | -26.64 | -5.89 | -27.34 | 142 |
| 37 | Donchian 55/20 · 1h | breakout | 70.21 | -29.79 | 112 | 13.4 | -33.00 | -8.05 | -33.29 | 81 |
| 38 | Daily: Momentum burst | daily | 68.60 | -31.40 | 35 | 17.1 | -34.61 | -4.60 | -34.92 | 28 |
| 39 | Supertrend · 1h | trend | 66.87 | -33.13 | 251 | 21.5 | -36.07 | -6.17 | -37.11 | 217 |
| 40 | Bollinger breakout · 1h | breakout | 66.40 | -33.60 | 243 | 25.5 | -30.76 | -7.38 | -33.42 | 186 |
| 41 | RSI momentum · 1h | momentum | 64.14 | -35.86 | 228 | 18.0 | -39.67 | -7.87 | -40.67 | 185 |
| 42 | MACD zero-line · 1h | trend | 63.78 | -36.22 | 228 | 21.9 | -32.10 | -7.55 | -34.08 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 63.41 | -36.59 | 215 | 20.0 | -34.53 | -6.61 | -36.53 | 179 |
| 44 | OBV trend · 1h | momentum | 62.40 | -37.60 | 381 | 19.2 | -37.71 | -8.71 | -37.87 | 189 |
| 45 | EMA 20/50 cross · 1h | trend | 61.98 | -38.02 | 154 | 9.1 | -36.77 | -9.63 | -37.46 | 117 |
| 46 | Heikin-Ashi · 1h | trend | 61.72 | -38.28 | 652 | 24.5 | -40.55 | -6.70 | -44.38 | 600 |
| 47 | Hold BTC | benchmark | 61.01 | -38.99 | 6 | 0.0 | -44.01 | -5.31 | -52.09 | 1 |
| 48 | Triple EMA stack · 1h | trend | 60.89 | -39.10 | 201 | 14.4 | -37.05 | -8.60 | -38.14 | 139 |
| 49 | Stochastic reversion · 1h | reversion | 60.23 | -39.77 | 492 | 36.8 | -44.70 | -4.91 | -45.23 | 439 |
| 50 | ROC + volume · 1h | momentum | 59.77 | -40.23 | 525 | 27.6 | -35.61 | -6.16 | -36.22 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 59.27 | -40.73 | 350 | 14.3 | -39.91 | -7.87 | -42.06 | 290 |
| 52 | MACD cross · 1h | trend | 54.25 | -45.75 | 564 | 22.3 | -52.04 | -8.26 | -56.17 | 490 |
| 53 | MFI reversion · 1h | reversion | 53.66 | -46.34 | 626 | 31.8 | -43.91 | -6.00 | -47.32 | 201 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.93 | -9.95 | -61.34 | 703 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.38 | -9.36 | -58.66 | 587 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -36.00 | -98.92 | 5303 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.39 | -27.85 | -82.71 | 1355 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.85 | -38.61 | -92.87 | 2290 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.49 | -25.75 | -90.57 | 1859 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.84 | -28.13 | -88.89 | 2164 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.18 | -23.25 | -85.23 | 1792 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.74 | -39.47 | -97.75 | 3315 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.68 | -39.98 | -95.69 | 3174 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.35 | -32.61 | -92.35 | 2132 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.11 | -27.25 | -78.11 | 1479 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -53.64 | -99.76 | 6270 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.09 | -30.71 | -92.09 | 2420 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.48 | -31.69 | -93.50 | 3004 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.44 | -99.78 | 5907 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.13 | -35.47 | -92.13 | 2138 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.88 | -18.33 | -49.88 | 645 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.46 | -21.40 | -79.58 | 1690 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.09 | -10.41 | -60.14 | 1135 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.63 | -43.97 | -96.66 | 3061 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -39.48 | -5.41 | -45.49 | 212 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -53.38 | -8.45 | -54.30 | 498 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.25 | -53.12 | -99.26 | 5091 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.13 | -21.09 | -69.23 | 1176 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.53 | -36.49 | -93.56 | 2610 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.89 | -4.63 | -47.82 | 268 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -45.34 | -5.40 | -45.94 | 451 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.53 | -27.21 | -81.53 | 1571 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -58.02 | -99.77 | 6403 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.30 | -29.00 | -93.37 | 2520 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.77 | -21.08 | -86.91 | 2080 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.48 | -28.01 | -92.71 | 2165 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.47 | -46.97 | -98.49 | 4052 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.13 | -39.83 | -90.14 | 2203 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.61 | -26.10 | -65.63 | 747 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.95 | -18.92 | -67.97 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.90 | -17.22 | -87.74 | 1852 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -45.88 | -98.33 | 4397 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -84.26 | -99.91 | 8013 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.15 | -6.20 | -51.15 | 300 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-07T17:35 | Opening range 30m | sell | AMD | 4.52 | -0.02 | rebalance down |
| 2026-12-07T17:35 | Opening range 15m | buy | SQQQ | 11.92 | — | entry signal |
| 2026-12-07T17:35 | Opening range 15m | sell | COIN | 4.06 | 0.08 | rebalance down |
| 2026-12-07T17:35 | Opening range 15m | sell | BITX | 3.98 | -0.01 | rebalance down |
| 2026-12-07T17:30 | Stochastic reversion · 1h | buy | TNA | 3.48 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 18:35:05.000158+00:00 -> 2026-12-07 18:45:05.000158+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
