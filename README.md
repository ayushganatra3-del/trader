# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T15:20:05.000106+00:00 · 100297 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.73 (-25.27%)

Closed trades 344, win rate 39.0%, fees £8.67, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 29.91 | -0.17 |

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

Today: 17400 decisions in 2739 calls, $0.2330 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T15:20 | 1 / 15 / 14 | cash |  |
| Breezy | 2026-12-16T15:20 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-16T15:20 | 3 / 26 / 1 | MSTR 58% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.54 | 13.54 | 0 | — | 4.45 | 1.69 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 9.62 | 1.88 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 3.67 | 0.72 | -17.99 | 25 |
| 4 | Gap and go | momentum | 101.66 | 1.66 | 279 | 32.6 | 11.06 | 3.38 | -4.07 | 205 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.22 | -0.78 | 0 | — | -4.99 | -1.01 | -10.02 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.45 | -3.55 | 0 | — | -3.08 | -0.48 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.67 | -4.33 | 82 | 45.1 | -1.92 | -0.13 | -13.58 | 67 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.85 | -2.75 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.32 | -6.68 | 0 | — | -10.09 | -2.55 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.79 | -9.21 | 344 | 32.0 | -4.08 | -1.26 | -9.40 | 209 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 89.85 | -10.15 | 220 | 31.4 | -7.82 | -6.76 | -7.82 | 42 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 88.96 | -11.04 | 0 | — | -13.21 | -2.74 | -14.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.40 | -2.71 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.73 | -14.28 | 606 | 35.0 | -5.07 | -1.48 | -10.11 | 481 |
| 20 | Trend pullback · 1h | trend | 85.17 | -14.83 | 134 | 22.4 | -9.50 | -7.12 | -10.67 | 22 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.27 | -1.28 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -15.56 | -5.53 | -15.56 | 59 |
| 23 | Daily: Bullish score | daily | 79.62 | -20.38 | 27 | 22.2 | -14.13 | -3.63 | -15.43 | 18 |
| 24 | Agent (aggressive) | meta | 79.55 | -20.45 | 157 | 40.8 | -4.47 | -1.20 | -11.99 | 90 |
| 25 | Opening range 15m | breakout | 74.86 | -25.14 | 795 | 32.6 | -15.90 | -4.40 | -17.90 | 633 |
| 26 | Agent | meta | 74.73 | -25.27 | 344 | 39.0 | -18.63 | -3.88 | -23.45 | 213 |
| 27 | VWAP reversion · 1h | reversion | 73.32 | -26.68 | 235 | 39.6 | -23.17 | -4.15 | -24.36 | 135 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.82 | -27.18 | 3 | 0.0 | -16.72 | -1.97 | -27.46 | 1 |
| 30 | Volume breakout · 1h | breakout | 72.27 | -27.73 | 237 | 34.2 | -19.24 | -8.43 | -19.42 | 52 |
| 31 | Parabolic SAR · 1h | trend | 68.81 | -31.19 | 287 | 28.9 | -31.36 | -6.70 | -32.85 | 191 |
| 32 | Donchian 55/20 · 1h | breakout | 68.33 | -31.67 | 120 | 13.3 | -31.59 | -7.96 | -32.69 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -28.50 | -6.45 | -29.45 | 138 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.51 | -6.99 | -27.66 | 95 |
| 35 | ADX DI cross · 1h | trend | 65.17 | -34.83 | 345 | 20.3 | -42.11 | -7.47 | -42.90 | 284 |
| 36 | Daily: Momentum burst | daily | 65.09 | -34.91 | 40 | 15.0 | -36.63 | -4.92 | -37.69 | 31 |
| 37 | Max aggression: 5-day momentum | meta | 62.78 | -37.22 | 35 | 34.3 | -67.94 | -3.69 | -69.97 | 24 |
| 38 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -58.34 | -3.48 | -60.11 | 35 |
| 39 | Supertrend · 1h | trend | 61.98 | -38.02 | 274 | 21.5 | -36.67 | -6.40 | -38.84 | 191 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -35.90 | -8.89 | -37.01 | 192 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -29.82 | -6.93 | -29.84 | 168 |
| 42 | RSI momentum · 1h | momentum | 59.58 | -40.42 | 251 | 16.7 | -39.48 | -7.97 | -39.85 | 176 |
| 43 | EMA 20/50 cross · 1h | trend | 59.24 | -40.76 | 172 | 9.9 | -39.67 | -7.91 | -40.12 | 111 |
| 44 | Donchian 20/10 · 1h | breakout | 59.11 | -40.89 | 236 | 19.5 | -36.73 | -7.11 | -38.68 | 175 |
| 45 | Stochastic reversion · 1h | reversion | 58.44 | -41.56 | 567 | 35.6 | -38.01 | -3.95 | -40.46 | 442 |
| 46 | Triple EMA stack · 1h | trend | 55.61 | -44.39 | 226 | 13.7 | -39.88 | -8.19 | -39.92 | 142 |
| 47 | Hold BTC | benchmark | 55.44 | -44.56 | 7 | 14.3 | -47.70 | -5.57 | -51.56 | 1 |
| 48 | Heikin-Ashi · 1h | trend | 55.09 | -44.91 | 734 | 24.4 | -44.41 | -7.76 | -44.41 | 614 |
| 49 | OBV trend · 1h | momentum | 54.41 | -45.59 | 438 | 18.9 | -46.68 | -9.68 | -46.83 | 204 |
| 50 | ROC + volume · 1h | momentum | 53.08 | -46.92 | 578 | 26.8 | -42.35 | -7.63 | -42.40 | 315 |
| 51 | EMA 9/21 cross · 1h | trend | 52.81 | -47.19 | 383 | 13.3 | -41.59 | -8.43 | -41.67 | 280 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.52 | -9.84 | -61.29 | 673 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.57 | -9.46 | -57.26 | 587 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.14 | -39.39 | -99.14 | 5472 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.12 | -30.02 | -84.12 | 1367 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.08 | -39.88 | -93.08 | 2256 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.54 | -27.01 | -90.60 | 1827 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.66 | -30.62 | -89.69 | 2119 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.42 | -24.64 | -84.42 | 1729 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -42.77 | -97.82 | 3316 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.12 | -41.84 | -96.12 | 3182 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.85 | -31.12 | -91.85 | 2052 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.10 | -28.62 | -79.10 | 1459 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.03 | -99.75 | 6239 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -55.03 | -8.74 | -55.34 | 489 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.48 | -31.81 | -92.48 | 2392 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.19 | -33.43 | -93.19 | 2921 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -58.50 | -99.79 | 5822 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.31 | -36.58 | -92.39 | 2113 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.88 | -21.33 | -52.19 | 633 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.23 | -24.17 | -83.33 | 1794 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -62.12 | -12.11 | -62.37 | 1158 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.74 | -46.49 | -96.75 | 2999 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -45.72 | -4.81 | -47.25 | 244 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.46 | -6.99 | -47.63 | 479 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -53.45 | -99.23 | 5064 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.46 | -21.41 | -70.67 | 1188 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.33 | -37.62 | -94.35 | 2610 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.42 | -4.93 | -41.89 | 433 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -45.21 | -5.31 | -45.59 | 260 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.59 | -28.85 | -82.69 | 1537 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.44 | -99.76 | 6363 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.13 | -29.32 | -93.14 | 2551 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.13 | -22.44 | -87.20 | 2029 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.05 | -29.65 | -92.12 | 2132 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.41 | -47.83 | -98.41 | 4019 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.96 | -43.00 | -90.99 | 2208 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.01 | -28.02 | -67.01 | 765 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.42 | -20.21 | -67.42 | 1053 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.92 | -16.79 | -87.04 | 1875 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.34 | -45.44 | -98.35 | 4396 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -95.90 | -99.92 | 7848 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.63 | -5.65 | -41.50 | 187 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.82 | -5.99 | -45.14 | 272 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T15:20 | Day trade: Stocks in Play ORB | sell | QQQ | 22.44 | -0.03 | target is flat |
| 2026-12-16T15:20 | Opening range 30m | buy | META | 21.43 | — | entry signal |
| 2026-12-16T15:20 | Opening range 30m | buy | LABU | 21.44 | — | entry signal |
| 2026-12-16T15:20 | Opening range 15m | buy | META | 18.61 | — | entry signal |
| 2026-12-16T15:15 | Day trade: Stocks in Play ORB | buy | QQQ | 22.47 | — | entry |
| 2026-12-16T15:15 | Agent (aggressive) | buy | SQQQ | 40.15 | — | rebalance up |
| 2026-12-16T15:15 | Agent | buy | SQQQ | 15.19 | — | rebalance up |
| 2026-12-16T15:10 | Agent (rotation) | buy | META | 7.56 | — | entry |
| 2026-12-16T15:10 | Opening range 30m | buy | PLTR | 21.43 | — | entry signal |
| 2026-12-16T15:10 | Opening range 30m | buy | AAPL | 21.43 | — | entry signal |
| 2026-12-16T15:10 | Opening range 15m | buy | PLTR | 18.71 | — | entry signal |
| 2026-12-16T15:10 | Opening range 15m | buy | AAPL | 18.71 | — | entry signal |
| 2026-12-16T15:10 | Opening range 15m | sell | SQQQ | 18.44 | -0.35 | exit signal |
| 2026-12-16T15:10 | Gap and go | buy | META | 25.38 | — | entry signal |
| 2026-12-16T15:00 | Opening range 15m | buy | LABU | 18.81 | — | entry signal |
| 2026-12-16T14:55 | Agent (aggressive) | sell | SQQQ | 40.15 | 0.30 | rebalance down |
| 2026-12-16T14:55 | Agent | sell | SQQQ | 15.08 | 0.11 | rebalance down |
| 2026-12-16T14:55 | Stochastic reversion · 1h | sell | TNA | 3.34 | -0.12 | stop-loss |
| 2026-12-16T14:55 | Stochastic reversion · 1h | sell | IWM | 3.43 | -0.03 | stop-loss |
| 2026-12-16T14:50 | Agent (rotation) | sell | META | 7.51 | -0.08 | selected signal exited |
| 2026-12-16T14:50 | Day trade: Stocks in Play ORB | sell | NVDA | 22.36 | -0.15 | target is flat |
| 2026-12-16T14:50 | Agent (aggressive) | buy | SQQQ | 39.85 | — | rebalance up |
| 2026-12-16T14:50 | Agent | buy | SQQQ | 14.89 | — | rebalance up |
| 2026-12-16T14:50 | Stochastic reversion · 1h | buy | XRP-USD | 3.23 | — | entry |
| 2026-12-16T14:50 | Stochastic reversion · 1h | sell | MSTR | 5.07 | -0.27 | stop-loss |
| 2026-12-16T14:50 | Opening range 15m | buy | SQQQ | 18.80 | — | entry signal |
| 2026-12-16T14:50 | Gap and go | sell | META | 25.19 | -0.26 | stop-loss |
| 2026-12-16T14:48 | Agent (rotation) | buy | PROK | 3.79 | — | entry |
| 2026-12-16T14:48 | Agent (rotation) | buy | HOOD | 3.79 | — | entry |
| 2026-12-16T14:48 | Agent (rotation) | buy | FLG | 3.79 | — | entry |
| 2026-12-16T14:45 | Max aggression: 1-day momentum | sell | SOXL | 62.32 | -1.91 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-16T14:45 | Day trade: Stocks in Play ORB | buy | NVDA | 22.51 | — | entry |
| 2026-12-16T14:45 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 89.09 | -0.98 | target is flat |
| 2026-12-16T14:45 | Agent (aggressive) | buy | SQQQ | 39.85 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-16T14:45 | Agent | buy | SQQQ | 14.96 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-16T14:45 | Stochastic reversion · 1h | buy | SOL-USD | 2.90 | — | entry |
| 2026-12-16T14:45 | Stochastic reversion · 1h | sell | ETHU | 2.90 | -0.04 | stop-loss |
| 2026-12-16T14:40 | Agent (rotation) | buy | META | 7.59 | — | entry |
| 2026-12-16T14:40 | Gap and go | buy | META | 25.44 | — | entry signal |
| 2026-12-16T14:35 | Max aggression: 5-day momentum | buy | SOXL | 63.73 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 15:20:05.000106+00:00 -> 2026-12-16 15:30:05.000106+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
