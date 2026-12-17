# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T19:10:05.000138+00:00 · 101951 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.76 (-25.24%)

Closed trades 352, win rate 39.5%, fees £8.82, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-17 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-16)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 23.77 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 6.8, PLTR 6.2, META 6.0, AMD 2.4, LABU 1.3, TQQQ 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 38049 decisions in 3420 calls, $0.4724 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T19:10 | 4 / 13 / 13 | cash |  |
| Breezy | 2026-12-17T19:10 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-17T19:10 | 5 / 21 / 4 | COIN 74% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| VWAP reversion | BITX | 1.88 | +2.86% | 5 |
| Three white soldiers | BITX | 1.85 | +6.06% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.84 | 15.84 | 0 | — | 5.86 | 2.00 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.62 | 12.62 | 51 | 41.2 | 7.80 | 1.70 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.80 | 4.79 | 36 | 52.8 | -1.97 | -0.08 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.03 | 4.03 | 292 | 34.6 | 13.74 | 3.94 | -4.07 | 229 |
| 5 | Three white soldiers · 1h | momentum | 103.58 | 3.58 | 35 | 25.7 | 7.92 | 2.17 | -4.14 | 22 |
| 6 | Copy: Insider buying | copy | 101.19 | 1.19 | 86 | 45.3 | 2.60 | 0.58 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.29 | 0.29 | 0 | — | 1.32 | 0.40 | -11.91 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Daily: SMA 20/50 cross · AAPL | daily | 99.68 | -0.32 | 0 | — | -3.93 | -0.99 | -10.18 | 0 |
| 11 | Hold SPY | benchmark | 96.58 | -3.42 | 0 | — | -6.63 | -1.48 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 95.88 | -4.12 | 362 | 34.0 | -3.54 | -0.61 | -9.58 | 227 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -1.67 | -1.81 | -3.80 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.22 | -6.78 | 57 | 24.6 | -12.69 | -1.71 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 92.99 | -7.01 | 225 | 32.4 | -3.38 | -1.89 | -7.39 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.83 | -7.17 | 0 | — | -8.78 | -1.64 | -14.21 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.35 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -4.88 | -1.75 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.02 | -13.98 | 619 | 35.2 | -4.12 | -1.15 | -10.11 | 504 |
| 20 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -9.41 | -6.19 | -10.56 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 83.56 | -16.44 | 101 | 19.8 | -11.23 | -3.37 | -15.45 | 63 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.35 | -0.83 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -7.68 | -2.18 | -11.73 | 89 |
| 24 | Daily: Bullish score | daily | 78.23 | -21.77 | 27 | 22.2 | -13.49 | -3.58 | -15.75 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.15 | -22.85 | 3 | 0.0 | -9.64 | -0.87 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 76.08 | -23.91 | 288 | 28.8 | -24.20 | -3.89 | -33.70 | 200 |
| 27 | Opening range 15m | breakout | 75.57 | -24.43 | 810 | 32.7 | -14.59 | -3.87 | -18.79 | 661 |
| 28 | Agent | meta | 74.76 | -25.24 | 352 | 39.5 | -19.79 | -4.20 | -23.45 | 216 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 74.02 | -25.98 | 240 | 34.2 | -16.32 | -7.02 | -18.08 | 64 |
| 31 | Connors RSI(2) · 1h | reversion | 71.86 | -28.14 | 294 | 39.5 | -13.61 | -6.87 | -13.61 | 69 |
| 32 | Keltner breakout · 1h | breakout | 71.28 | -28.72 | 183 | 24.6 | -25.10 | -5.30 | -29.36 | 151 |
| 33 | ADX DI cross · 1h | trend | 69.32 | -30.68 | 345 | 20.3 | -37.37 | -5.98 | -41.96 | 304 |
| 34 | Donchian 55/20 · 1h | breakout | 69.07 | -30.93 | 121 | 13.2 | -30.19 | -7.66 | -32.39 | 88 |
| 35 | Ichimoku · 1h | trend | 68.09 | -31.91 | 145 | 14.5 | -25.44 | -6.89 | -26.13 | 93 |
| 36 | Bollinger breakout · 1h | breakout | 66.64 | -33.36 | 266 | 24.8 | -29.30 | -5.78 | -35.41 | 198 |
| 37 | MACD zero-line · 1h | trend | 66.50 | -33.51 | 246 | 21.5 | -24.50 | -4.62 | -30.17 | 185 |
| 38 | Max aggression: 1-day momentum | meta | 66.49 | -33.51 | 45 | 28.9 | -47.18 | -2.07 | -61.17 | 35 |
| 39 | Daily: Momentum burst | daily | 66.08 | -33.92 | 41 | 14.6 | -33.09 | -4.38 | -38.38 | 31 |
| 40 | Supertrend · 1h | trend | 65.98 | -34.02 | 275 | 21.5 | -31.20 | -4.94 | -37.59 | 212 |
| 41 | RSI momentum · 1h | momentum | 64.78 | -35.22 | 252 | 16.7 | -32.60 | -6.28 | -37.67 | 186 |
| 42 | Donchian 20/10 · 1h | breakout | 64.48 | -35.52 | 237 | 19.4 | -30.50 | -5.29 | -36.52 | 180 |
| 43 | Max aggression: 5-day momentum | meta | 63.59 | -36.41 | 36 | 33.3 | -58.11 | -2.37 | -70.02 | 24 |
| 44 | EMA 20/50 cross · 1h | trend | 62.25 | -37.75 | 172 | 9.9 | -29.87 | -6.75 | -33.41 | 116 |
| 45 | Stochastic reversion · 1h | reversion | 62.18 | -37.82 | 595 | 37.8 | -35.48 | -3.48 | -41.73 | 446 |
| 46 | Heikin-Ashi · 1h | trend | 60.17 | -39.83 | 736 | 24.6 | -39.78 | -6.00 | -44.63 | 614 |
| 47 | Hold BTC | benchmark | 59.37 | -40.63 | 7 | 14.3 | -43.50 | -4.74 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 58.68 | -41.32 | 226 | 13.7 | -35.58 | -7.42 | -38.53 | 157 |
| 49 | ROC + volume · 1h | momentum | 58.41 | -41.59 | 586 | 27.1 | -38.11 | -5.94 | -43.14 | 325 |
| 50 | OBV trend · 1h | momentum | 57.00 | -43.00 | 439 | 18.9 | -44.83 | -8.67 | -47.28 | 217 |
| 51 | EMA 9/21 cross · 1h | trend | 56.39 | -43.61 | 384 | 13.5 | -36.43 | -6.23 | -41.35 | 285 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.38 | -8.17 | -60.54 | 660 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.86 | -8.23 | -58.03 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -35.15 | -99.07 | 5420 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.62 | -24.79 | -83.89 | 1347 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.63 | -36.63 | -92.95 | 2250 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.29 | -24.02 | -89.93 | 1809 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.23 | -28.75 | -89.66 | 2130 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.59 | -22.65 | -84.28 | 1730 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.56 | -39.07 | -97.66 | 3277 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.86 | -39.40 | -95.95 | 3179 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.24 | -30.96 | -92.34 | 2134 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.60 | -27.63 | -79.34 | 1486 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -50.44 | -99.73 | 6084 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -49.61 | -6.91 | -54.15 | 509 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.67 | -28.21 | -92.11 | 2399 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.06 | -32.44 | -93.06 | 2917 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.50 | -99.77 | 5774 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.12 | -35.85 | -92.15 | 2094 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.86 | -20.87 | -52.17 | 646 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.76 | -23.59 | -83.00 | 1812 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.57 | -9.78 | -62.08 | 1144 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.60 | -46.35 | -96.61 | 3062 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -43.24 | -4.61 | -45.85 | 228 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.47 | -5.42 | -48.15 | 491 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.59 | -99.15 | 4961 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.71 | -20.58 | -70.09 | 1217 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.19 | -37.18 | -94.21 | 2628 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -35.98 | -3.55 | -45.17 | 267 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.00 | -3.87 | -42.12 | 434 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.56 | -28.60 | -82.70 | 1569 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.47 | -99.75 | 6245 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.52 | -28.13 | -92.64 | 2484 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.13 | -21.49 | -86.34 | 1930 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.34 | -27.91 | -91.63 | 2088 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -46.08 | -98.34 | 3942 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.36 | -39.10 | -90.61 | 2199 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.75 | -28.06 | -67.75 | 795 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.44 | -16.44 | -66.50 | 1078 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.31 | -16.27 | -86.68 | 1802 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -43.86 | -98.24 | 4297 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -98.72 | -99.91 | 7892 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.88 | -4.28 | -42.06 | 198 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.48 | -4.30 | -45.12 | 275 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T19:10 | Agent (rotation) | sell | LABU | 1.84 | -0.01 | selected signal exited |
| 2026-12-17T19:10 | Gap and go | sell | LABU | 6.02 | -0.03 | stop-loss |
| 2026-12-17T19:05 | Agent (rotation) | sell | UPRO | 3.99 | 0.13 | selected signal exited |
| 2026-12-17T19:05 | Agent (rotation) | sell | TNA | 2.27 | 0.06 | selected signal exited |
| 2026-12-17T19:05 | Agent (rotation) | sell | SPY | 3.90 | 0.04 | selected signal exited |
| 2026-12-17T19:05 | Gap and go | buy | NVDA | 7.09 | — | rebalance up |
| 2026-12-17T19:05 | Gap and go | sell | UPRO | 7.48 | 0.24 | stop-loss |
| 2026-12-17T19:05 | Gap and go | sell | TNA | 7.46 | 0.20 | stop-loss |
| 2026-12-17T19:05 | Gap and go | sell | SPY | 7.33 | 0.07 | stop-loss |
| 2026-12-17T19:00 | Agent (rotation) | sell | MSTR | 2.12 | 0.03 | selected signal exited |
| 2026-12-17T19:00 | Gap and go | sell | MSTR | 6.93 | 0.10 | stop-loss |
| 2026-12-17T18:30 | Stochastic reversion · 1h | sell | AAPL | 15.45 | 0.07 | exit signal |
| 2026-12-17T18:30 | Ichimoku · 1h | buy | GOOGL | 6.83 | — | entry signal |
| 2026-12-17T18:30 | Ichimoku · 1h | buy | AMZN | 4.44 | — | rebalance up |
| 2026-12-17T18:30 | Ichimoku · 1h | sell | TQQQ | 5.68 | 0.06 | rebalance down |
| 2026-12-17T18:30 | Ichimoku · 1h | sell | QQQ | 5.59 | 0.01 | rebalance down |
| 2026-12-17T18:30 | EMA 20/50 cross · 1h | buy | QQQ | 3.47 | — | entry signal |
| 2026-12-17T18:30 | EMA 20/50 cross · 1h | sell | DOGE-USD | 3.47 | 0.09 | rebalance down |
| 2026-12-17T18:25 | Agent (rotation) | sell | AMZN | 2.23 | 0.02 | selected signal exited |
| 2026-12-17T18:25 | Gap and go | buy | PLTR | 6.95 | — | entry |
| 2026-12-17T18:25 | Gap and go | sell | AMZN | 7.33 | 0.07 | stop-loss |
| 2026-12-17T18:15 | Agent (rotation) | buy | MSFT | 2.00 | — | entry |
| 2026-12-17T18:15 | Agent (rotation) | sell | BITX | 2.00 | 0.02 | selected signal exited |
| 2026-12-17T18:15 | Gap and go | buy | MSFT | 6.51 | — | entry |
| 2026-12-17T18:15 | Gap and go | sell | BITX | 6.56 | 0.07 | target is flat |
| 2026-12-17T18:08 | Copy: Insider buying | buy | RBCAA | 10.78 | — | entry |
| 2026-12-17T18:07 | Agent (rotation) | sell | CBIO | 4.91 | 0.51 | selected signal exited |
| 2026-12-17T18:07 | Copy: Insider buying | sell | CBIO | 10.78 | 1.13 | target is flat |
| 2026-12-17T17:50 | Ichimoku · 1h | buy | AMZN | 3.46 | — | rebalance up |
| 2026-12-17T17:50 | Ichimoku · 1h | sell | SOXL | 3.46 | 0.03 | rebalance down |
| 2026-12-17T17:45 | Agent (rotation) | buy | BITX | 1.98 | — | following VWAP reversion, MFI reversion |
| 2026-12-17T17:45 | Agent (rotation) | sell | MSFT | 1.86 | 0.01 | selected signal exited |
| 2026-12-17T17:45 | Gap and go | buy | NVDA | 2.34 | — | entry |
| 2026-12-17T17:45 | Gap and go | buy | BITX | 6.48 | — | entry |
| 2026-12-17T17:45 | Gap and go | sell | MSFT | 7.94 | 0.05 | target is flat |
| 2026-12-17T17:30 | Stochastic reversion · 1h | buy | SQQQ | 15.56 | — | entry signal |
| 2026-12-17T17:30 | Ichimoku · 1h | buy | AMZN | 3.51 | — | entry signal |
| 2026-12-17T17:30 | Ichimoku · 1h | sell | META | 3.51 | 0.03 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | UPRO | 1.84 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | TQQQ | 3.90 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 19:10:05.000138+00:00 -> 2026-12-17 19:20:05.000138+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
