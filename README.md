# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T16:20:05.000130+00:00 · 100355 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.41 (-24.59%)

Closed trades 345, win rate 39.1%, fees £8.69, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| ETHU | 15.06 | -0.00 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-16 | FLG 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-15)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 32.04 · VIX 25.40 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.3, META 5.4, PLTR 4.6, LABU 0.5, ETHU 0.5, MSTR 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 22695 decisions in 2913 calls, $0.2950 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T16:20 | 6 / 19 / 5 | cash |  |
| Breezy | 2026-12-16T16:20 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-16T16:20 | 6 / 23 / 1 | COIN 58% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| CCI reversion | SQQQ | 2.44 | +9.20% | 12 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| RSI(14) reversion | ETHU | 1.93 | +7.47% | 7 |
| Z-score reversion | ETHU | 1.93 | +8.36% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.49 | 14.49 | 0 | — | 5.41 | 1.99 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 9.63 | 1.89 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.92 | 4.92 | 35 | 54.3 | 2.80 | 0.59 | -18.68 | 26 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 10.90 | 3.33 | -4.07 | 205 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 98.61 | -1.39 | 0 | — | -5.48 | -1.14 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.41 | -3.59 | 0 | — | -3.08 | -0.48 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.74 | -2.75 | -3.80 | 1 |
| 11 | Copy: Insider buying | copy | 94.99 | -5.01 | 82 | 45.1 | -2.61 | -0.24 | -13.58 | 67 |
| 12 | Hold SPY | benchmark | 93.00 | -7.00 | 0 | — | -10.51 | -2.63 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.50 | -9.50 | 345 | 31.9 | -4.36 | -1.35 | -9.39 | 209 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 89.85 | -10.15 | 220 | 31.4 | -7.82 | -6.76 | -7.82 | 42 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 88.94 | -11.06 | 0 | — | -13.45 | -2.73 | -14.34 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.08 | -2.71 | -11.12 | 1 |
| 19 | Trend pullback · 1h | trend | 85.47 | -14.53 | 134 | 22.4 | -10.29 | -7.13 | -10.74 | 25 |
| 20 | Opening range 30m | breakout | 84.70 | -15.30 | 609 | 34.8 | -6.16 | -1.81 | -10.11 | 482 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.74 | -1.28 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.36 | -18.64 | 158 | 41.1 | -3.00 | -0.74 | -11.73 | 90 |
| 23 | Squeeze breakout · 1h | breakout | 79.82 | -20.18 | 101 | 19.8 | -14.87 | -5.34 | -14.95 | 60 |
| 24 | Daily: Bullish score | daily | 79.80 | -20.20 | 27 | 22.2 | -14.00 | -3.58 | -15.43 | 18 |
| 25 | Agent | meta | 75.41 | -24.59 | 345 | 39.1 | -18.97 | -3.99 | -23.45 | 216 |
| 26 | Opening range 15m | breakout | 74.24 | -25.76 | 798 | 32.5 | -16.55 | -4.58 | -18.30 | 634 |
| 27 | VWAP reversion · 1h | reversion | 73.29 | -26.71 | 235 | 39.6 | -23.42 | -4.21 | -24.36 | 135 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.17 | -27.83 | 238 | 34.0 | -19.33 | -8.48 | -19.42 | 52 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.51 | -28.49 | 3 | 0.0 | -18.56 | -2.18 | -27.46 | 1 |
| 31 | Donchian 55/20 · 1h | breakout | 68.49 | -31.51 | 120 | 13.3 | -31.54 | -7.95 | -32.81 | 80 |
| 32 | Parabolic SAR · 1h | trend | 68.26 | -31.73 | 287 | 28.9 | -31.92 | -6.82 | -33.37 | 194 |
| 33 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.35 | -6.92 | -27.51 | 95 |
| 34 | Keltner breakout · 1h | breakout | 67.61 | -32.39 | 182 | 24.7 | -30.67 | -7.05 | -31.05 | 139 |
| 35 | Daily: Momentum burst | daily | 65.50 | -34.50 | 40 | 15.0 | -36.37 | -4.86 | -37.69 | 31 |
| 36 | ADX DI cross · 1h | trend | 64.62 | -35.38 | 345 | 20.3 | -42.90 | -7.65 | -43.71 | 285 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -59.85 | -3.61 | -60.60 | 35 |
| 38 | Supertrend · 1h | trend | 61.93 | -38.07 | 274 | 21.5 | -36.80 | -6.43 | -38.87 | 192 |
| 39 | Bollinger breakout · 1h | breakout | 61.00 | -39.00 | 266 | 24.8 | -36.38 | -9.04 | -37.35 | 188 |
| 40 | Max aggression: 5-day momentum | meta | 60.48 | -39.52 | 35 | 34.3 | -69.10 | -3.82 | -70.27 | 24 |
| 41 | MACD zero-line · 1h | trend | 60.14 | -39.86 | 246 | 21.5 | -30.11 | -7.02 | -30.19 | 169 |
| 42 | RSI momentum · 1h | momentum | 59.52 | -40.48 | 251 | 16.7 | -39.15 | -8.04 | -39.49 | 177 |
| 43 | EMA 20/50 cross · 1h | trend | 59.02 | -40.98 | 172 | 9.9 | -38.16 | -8.22 | -38.42 | 110 |
| 44 | Donchian 20/10 · 1h | breakout | 58.51 | -41.49 | 236 | 19.5 | -37.36 | -7.38 | -38.52 | 174 |
| 45 | Stochastic reversion · 1h | reversion | 57.63 | -42.37 | 571 | 35.4 | -39.19 | -4.12 | -40.96 | 445 |
| 46 | Triple EMA stack · 1h | trend | 55.50 | -44.50 | 226 | 13.7 | -39.80 | -8.06 | -39.87 | 148 |
| 47 | Heikin-Ashi · 1h | trend | 55.09 | -44.91 | 734 | 24.4 | -44.42 | -7.76 | -44.42 | 614 |
| 48 | Hold BTC | benchmark | 55.02 | -44.98 | 7 | 14.3 | -48.19 | -5.62 | -51.56 | 1 |
| 49 | OBV trend · 1h | momentum | 54.60 | -45.40 | 438 | 18.9 | -44.84 | -9.57 | -45.33 | 203 |
| 50 | ROC + volume · 1h | momentum | 52.65 | -47.35 | 578 | 26.8 | -43.60 | -7.95 | -43.66 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 52.62 | -47.38 | 383 | 13.3 | -41.97 | -8.11 | -42.06 | 278 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.82 | -10.10 | -61.02 | 657 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.49 | -9.80 | -57.77 | 588 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.14 | -39.58 | -99.14 | 5431 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.27 | -30.10 | -84.27 | 1365 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.17 | -40.48 | -93.17 | 2260 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.56 | -27.05 | -90.63 | 1826 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.95 | -31.12 | -89.95 | 2122 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.34 | -24.65 | -84.34 | 1726 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -43.01 | -97.82 | 3296 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.17 | -42.54 | -96.17 | 3164 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.88 | -31.52 | -91.88 | 2038 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.58 | -29.47 | -79.59 | 1461 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -54.13 | -99.76 | 6258 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -55.56 | -8.85 | -55.61 | 491 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.51 | -32.12 | -92.55 | 2379 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.19 | -33.43 | -93.20 | 2923 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -58.87 | -99.79 | 5812 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.42 | -37.12 | -92.47 | 2105 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.99 | -21.39 | -52.30 | 636 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.20 | -24.42 | -83.31 | 1789 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -63.17 | -12.35 | -63.26 | 1147 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.75 | -46.89 | -96.75 | 2999 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -42.61 | -4.27 | -45.16 | 232 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.87 | -7.33 | -48.04 | 480 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -53.75 | -99.23 | 5067 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.52 | -21.54 | -70.57 | 1177 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.37 | -38.05 | -94.40 | 2594 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.11 | -5.03 | -42.57 | 433 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -45.76 | -5.37 | -46.39 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.90 | -29.62 | -83.01 | 1531 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.70 | -99.77 | 6364 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.18 | -29.34 | -93.19 | 2559 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.34 | -22.51 | -87.40 | 2029 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.13 | -29.84 | -92.16 | 2139 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -48.02 | -98.44 | 4025 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -91.03 | -43.00 | -91.07 | 2205 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.13 | -28.12 | -67.13 | 766 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.74 | -20.39 | -67.74 | 1052 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.32 | -16.90 | -87.37 | 1882 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.36 | -45.49 | -98.37 | 4413 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.72 | -99.92 | 7835 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -39.76 | -5.86 | -42.46 | 191 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.37 | -5.81 | -44.34 | 256 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T16:10 | Day trade: Open breakout · TQQQ/SQQQ | buy | SQQQ | 105.81 | — | entry |
| 2026-12-16T16:05 | Agent (aggressive) | sell | SQQQ | 40.85 | 0.86 | selected signal exited |
| 2026-12-16T16:05 | Agent | sell | SQQQ | 15.18 | 0.32 | selected signal exited |
| 2026-12-16T16:05 | Stochastic reversion · 1h | sell | GOOGL | 2.91 | -0.03 | stop-loss |
| 2026-12-16T16:05 | Opening range 30m | buy | SQQQ | 21.22 | — | entry signal |
| 2026-12-16T15:45 | Agent (aggressive) | sell | SQQQ | 40.51 | 0.51 | rebalance down |
| 2026-12-16T15:45 | Agent | buy | ETHU | 15.06 | — | following RSI(14) reversion, Z-score reversion |
| 2026-12-16T15:45 | Agent | sell | SQQQ | 15.41 | 0.19 | rebalance down |
| 2026-12-16T15:45 | Stochastic reversion · 1h | sell | COIN | 2.77 | -0.15 | stop-loss |
| 2026-12-16T15:45 | Opening range 30m | sell | PLTR | 21.13 | -0.30 | stop-loss |
| 2026-12-16T15:45 | Opening range 15m | sell | PLTR | 18.44 | -0.26 | stop-loss |
| 2026-12-16T15:40 | Stochastic reversion · 1h | sell | XRP-USD | 3.18 | -0.05 | stop-loss |
| 2026-12-16T15:40 | Stochastic reversion · 1h | sell | SOL-USD | 2.85 | -0.05 | stop-loss |
| 2026-12-16T15:40 | Opening range 30m | sell | META | 21.08 | -0.35 | stop-loss |
| 2026-12-16T15:40 | Opening range 15m | sell | META | 18.31 | -0.30 | stop-loss |
| 2026-12-16T15:35 | Opening range 30m | sell | AAPL | 21.28 | -0.16 | stop-loss |
| 2026-12-16T15:35 | Opening range 15m | buy | SQQQ | 18.57 | — | entry signal |
| 2026-12-16T15:35 | Opening range 15m | sell | AAPL | 18.57 | -0.14 | stop-loss |
| 2026-12-16T15:30 | Agent (rotation) | sell | META | 7.55 | -0.01 | selected signal exited |
| 2026-12-16T15:30 | Stochastic reversion · 1h | buy | TNA | 2.49 | — | entry signal |
| 2026-12-16T15:30 | Stochastic reversion · 1h | buy | IWM | 3.06 | — | entry signal |
| 2026-12-16T15:30 | Stochastic reversion · 1h | buy | AAPL | 3.06 | — | entry signal |
| 2026-12-16T15:30 | Volume breakout · 1h | sell | TSLA | 17.98 | -0.08 | exit signal |
| 2026-12-16T15:30 | Squeeze breakout · 1h | buy | AMD | 20.04 | — | entry signal |
| 2026-12-16T15:30 | Keltner breakout · 1h | buy | AMD | 16.97 | — | entry signal |
| 2026-12-16T15:30 | Bollinger breakout · 1h | buy | AMD | 15.31 | — | entry signal |
| 2026-12-16T15:30 | Donchian 20/10 · 1h | buy | AMD | 14.74 | — | entry signal |
| 2026-12-16T15:30 | OBV trend · 1h | buy | META | 13.63 | — | entry signal |
| 2026-12-16T15:30 | RSI momentum · 1h | buy | AMD | 14.91 | — | entry signal |
| 2026-12-16T15:30 | ROC + volume · 1h | buy | SOXL | 10.64 | — | entry signal |
| 2026-12-16T15:30 | ROC + volume · 1h | buy | PLTR | 10.64 | — | entry signal |
| 2026-12-16T15:30 | ROC + volume · 1h | buy | META | 10.64 | — | entry signal |
| 2026-12-16T15:30 | ROC + volume · 1h | buy | AMD | 10.64 | — | entry signal |
| 2026-12-16T15:30 | ROC + volume · 1h | sell | SQQQ | 2.74 | -0.00 | rebalance down |
| 2026-12-16T15:30 | Trend pullback · 1h | buy | META | 21.34 | — | entry signal |
| 2026-12-16T15:30 | ADX DI cross · 1h | buy | PLTR | 16.25 | — | entry signal |
| 2026-12-16T15:30 | Parabolic SAR · 1h | buy | SOXL | 16.83 | — | entry signal |
| 2026-12-16T15:30 | Parabolic SAR · 1h | buy | META | 17.24 | — | entry signal |
| 2026-12-16T15:30 | Parabolic SAR · 1h | buy | AMD | 17.24 | — | entry signal |
| 2026-12-16T15:30 | Supertrend · 1h | buy | AMD | 15.51 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 16:20:05.000130+00:00 -> 2026-12-16 16:30:05.000130+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
