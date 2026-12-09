# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T16:01:05.000139+00:00 · 90374 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.31 (-24.69%)

Closed trades 308, win rate 37.7%, fees £7.95, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-09 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-08)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 21.83 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.4, META 6.1, SQQQ 5.5, LABU 4.8, AAPL 4.6, AMZN 4.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 18162 decisions in 2499 calls, $0.2379 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T16:01 | 6 / 17 / 7 | cash |  |
| Breezy | 2026-12-09T16:01 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-09T16:01 | 6 / 22 / 2 | MSTR 68% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.54 | +2.90% | 12 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Stochastic reversion | AMZN | 2.10 | +1.05% | 11 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |
| Stochastic reversion | LABU | 2.04 | +10.53% | 12 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 118.76 | 18.76 | 32 | 59.4 | 20.21 | 3.05 | -8.71 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.20 | 15.20 | 0 | — | 12.31 | 3.98 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.54 | 4.54 | 0 | — | 3.97 | 0.97 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.34 | 1.34 | 262 | 32.1 | 9.74 | 3.06 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.61 | -1.39 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 97.03 | -2.97 | 75 | 49.3 | 4.99 | 0.97 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 11 | Hold SPY | benchmark | 95.69 | -4.31 | 0 | — | -6.15 | -1.56 | -11.46 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.31 | -4.69 | 51 | 25.5 | -5.18 | -0.58 | -20.57 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.21 | -4.28 | -6.34 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 95.17 | -4.83 | 200 | 33.0 | -3.89 | -4.09 | -5.58 | 41 |
| 15 | Agent (rotation) | meta | 91.89 | -8.11 | 315 | 34.0 | -1.77 | -0.40 | -7.23 | 235 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.79 | -8.21 | 0 | — | -10.44 | -2.14 | -16.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.59 | -12.41 | 128 | 22.7 | -4.16 | -3.26 | -6.72 | 21 |
| 19 | Opening range 30m | breakout | 87.58 | -12.42 | 569 | 35.5 | -1.11 | -0.25 | -10.11 | 504 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.77 | -4.28 | -18.21 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.47 | -17.53 | 93 | 21.5 | -11.96 | -4.10 | -13.99 | 61 |
| 23 | Daily: Bullish score | daily | 80.35 | -19.65 | 25 | 20.0 | -14.82 | -3.80 | -17.73 | 19 |
| 24 | Agent (aggressive) | meta | 79.29 | -20.71 | 143 | 38.5 | -8.51 | -2.17 | -13.17 | 94 |
| 25 | Opening range 15m | breakout | 78.08 | -21.92 | 741 | 33.3 | -12.55 | -3.29 | -17.29 | 670 |
| 26 | Max aggression: 5-day momentum | meta | 76.56 | -23.44 | 31 | 38.7 | -52.30 | -2.17 | -67.33 | 22 |
| 27 | VWAP reversion · 1h | reversion | 76.46 | -23.54 | 210 | 40.0 | -22.32 | -3.98 | -25.38 | 147 |
| 28 | Agent | meta | 75.31 | -24.69 | 308 | 37.7 | -22.67 | -4.81 | -24.37 | 207 |
| 29 | Parabolic SAR · 1h | trend | 74.37 | -25.63 | 264 | 29.5 | -26.02 | -5.24 | -29.15 | 197 |
| 30 | Volume breakout · 1h | breakout | 73.79 | -26.21 | 230 | 34.3 | -18.40 | -8.28 | -18.98 | 58 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 73.45 | -26.55 | 3 | 0.0 | -16.88 | -1.87 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.71 | -27.29 | 275 | 39.6 | -16.83 | -6.85 | -17.95 | 71 |
| 33 | ADX DI cross · 1h | trend | 71.89 | -28.11 | 313 | 22.0 | -37.45 | -6.34 | -39.43 | 303 |
| 34 | Max aggression: 1-day momentum | meta | 71.68 | -28.32 | 40 | 27.5 | -55.70 | -3.35 | -63.11 | 35 |
| 35 | Ichimoku · 1h | trend | 71.52 | -28.48 | 134 | 15.7 | -25.40 | -6.23 | -26.43 | 103 |
| 36 | Keltner breakout · 1h | breakout | 71.09 | -28.91 | 171 | 25.1 | -27.87 | -6.29 | -28.29 | 145 |
| 37 | Donchian 55/20 · 1h | breakout | 70.70 | -29.30 | 112 | 13.4 | -31.77 | -7.65 | -32.80 | 82 |
| 38 | Daily: Momentum burst | daily | 67.50 | -32.50 | 36 | 16.7 | -33.60 | -4.49 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.91 | -33.09 | 255 | 21.6 | -36.21 | -6.07 | -37.92 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 65.59 | -34.41 | 247 | 25.5 | -31.34 | -7.55 | -33.42 | 196 |
| 41 | Hold BTC | benchmark | 63.99 | -36.01 | 6 | 0.0 | -37.55 | -4.20 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 63.21 | -36.79 | 231 | 22.1 | -30.75 | -7.07 | -32.90 | 190 |
| 43 | RSI momentum · 1h | momentum | 62.63 | -37.37 | 233 | 17.6 | -39.89 | -7.95 | -40.42 | 191 |
| 44 | Donchian 20/10 · 1h | breakout | 62.19 | -37.81 | 218 | 19.7 | -35.57 | -6.87 | -36.86 | 185 |
| 45 | Stochastic reversion · 1h | reversion | 62.00 | -38.00 | 507 | 37.7 | -39.51 | -4.12 | -43.30 | 431 |
| 46 | EMA 20/50 cross · 1h | trend | 62.00 | -38.01 | 161 | 8.7 | -33.45 | -8.76 | -35.24 | 118 |
| 47 | Heikin-Ashi · 1h | trend | 61.56 | -38.44 | 665 | 24.7 | -41.66 | -6.89 | -45.31 | 610 |
| 48 | OBV trend · 1h | momentum | 61.03 | -38.97 | 397 | 19.4 | -38.55 | -8.63 | -40.38 | 207 |
| 49 | Triple EMA stack · 1h | trend | 59.85 | -40.15 | 208 | 14.4 | -37.72 | -8.95 | -39.12 | 155 |
| 50 | ROC + volume · 1h | momentum | 59.84 | -40.16 | 534 | 27.9 | -34.95 | -6.10 | -36.06 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 57.79 | -42.22 | 358 | 14.0 | -39.09 | -7.79 | -40.31 | 290 |
| 52 | MACD cross · 1h | trend | 55.80 | -44.20 | 572 | 22.2 | -50.51 | -7.90 | -55.83 | 503 |
| 53 | MFI reversion · 1h | reversion | 54.67 | -45.33 | 648 | 32.6 | -39.92 | -5.65 | -44.82 | 183 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.29 | -9.07 | -58.75 | 683 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.41 | -8.92 | -58.87 | 587 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -36.64 | -98.98 | 5381 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.22 | -27.05 | -82.98 | 1367 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.90 | -38.00 | -93.13 | 2334 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.39 | -24.98 | -90.88 | 1850 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.12 | -28.72 | -89.49 | 2185 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.75 | -24.36 | -86.02 | 1826 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.80 | -41.65 | -97.87 | 3332 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.87 | -41.53 | -95.93 | 3239 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.10 | -31.76 | -92.32 | 2152 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.54 | -27.57 | -79.00 | 1508 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -53.83 | -99.72 | 6172 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.36 | -31.49 | -92.54 | 2463 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.69 | -35.09 | -93.70 | 2986 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -57.71 | -99.77 | 5876 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.32 | -37.43 | -92.33 | 2130 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.33 | -18.64 | -50.40 | 662 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.51 | -22.45 | -80.82 | 1747 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.43 | -10.83 | -60.24 | 1149 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.71 | -47.10 | -96.74 | 3086 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -27.84 | -2.92 | -38.81 | 216 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.42 | -6.66 | -51.14 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -52.75 | -99.18 | 5054 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.38 | -20.85 | -70.11 | 1207 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.75 | -37.68 | -93.86 | 2630 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.97 | -3.99 | -47.33 | 261 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.84 | -4.72 | -44.97 | 444 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.28 | -28.52 | -82.41 | 1606 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -58.52 | -99.74 | 6373 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.59 | -28.90 | -92.59 | 2470 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.30 | -20.68 | -85.31 | 2006 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.66 | -28.55 | -91.72 | 2101 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.29 | -46.88 | -98.30 | 3954 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.93 | -39.84 | -90.17 | 2184 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.03 | -26.82 | -66.22 | 771 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.33 | -18.43 | -68.36 | 1111 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.59 | -16.23 | -86.37 | 1786 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.15 | -46.64 | -98.17 | 4338 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -88.76 | -99.91 | 8039 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.10 | -5.00 | -47.20 | 280 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T16:00 | Agent (rotation) | sell | IWM | 2.79 | -0.01 | selected signal exited |
| 2026-12-09T16:00 | Agent | sell | SPY | 15.04 | -0.03 | selected signal exited |
| 2026-12-09T16:00 | Opening range 30m | sell | IWM | 10.97 | -0.03 | stop-loss |
| 2026-12-09T15:55 | Gap and go | buy | BITX | 5.13 | — | rebalance up |
| 2026-12-09T15:50 | Agent (rotation) | buy | TQQQ | 3.83 | — | entry |
| 2026-12-09T15:50 | Agent (rotation) | buy | TECL | 3.83 | — | entry |
| 2026-12-09T15:50 | Agent (rotation) | buy | QQQ | 3.83 | — | entry |
| 2026-12-09T15:50 | Agent | buy | SPY | 15.07 | — | following MFI reversion |
| 2026-12-09T15:50 | Opening range 30m | buy | TQQQ | 10.97 | — | entry signal |
| 2026-12-09T15:50 | Opening range 30m | buy | TECL | 10.99 | — | entry signal |
| 2026-12-09T15:50 | Opening range 30m | buy | QQQ | 10.99 | — | entry signal |
| 2026-12-09T15:50 | Opening range 30m | sell | SOXL | 6.67 | 0.04 | rebalance down |
| 2026-12-09T15:50 | Opening range 30m | sell | MSTR | 6.63 | -0.00 | rebalance down |
| 2026-12-09T15:50 | Opening range 30m | sell | IWM | 6.57 | -0.01 | rebalance down |
| 2026-12-09T15:50 | Opening range 30m | sell | ETHU | 6.44 | -0.03 | rebalance down |
| 2026-12-09T15:50 | Opening range 30m | sell | AMD | 6.63 | 0.04 | rebalance down |
| 2026-12-09T15:45 | Agent (rotation) | sell | COIN | 2.74 | -0.07 | selected signal exited |
| 2026-12-09T15:45 | MFI reversion · 1h | sell | TNA | 13.72 | 0.17 | target is flat |
| 2026-12-09T15:45 | OBV trend · 1h | sell | LABU | 3.18 | -0.01 | target is flat |
| 2026-12-09T15:45 | Opening range 30m | buy | SOXL | 4.85 | — | rebalance up |
| 2026-12-09T15:45 | Opening range 30m | buy | MSTR | 5.01 | — | rebalance up |
| 2026-12-09T15:45 | Opening range 30m | buy | IWM | 5.06 | — | rebalance up |
| 2026-12-09T15:45 | Opening range 30m | buy | ETHU | 5.02 | — | rebalance up |
| 2026-12-09T15:45 | Opening range 30m | buy | AMD | 4.94 | — | rebalance up |
| 2026-12-09T15:45 | Opening range 30m | sell | COIN | 12.39 | -0.24 | stop-loss |
| 2026-12-09T15:45 | Gap and go | buy | MSTR | 9.75 | — | rebalance up |
| 2026-12-09T15:45 | Gap and go | sell | COIN | 20.19 | 0.20 | stop-loss |
| 2026-12-09T15:40 | Agent (rotation) | sell | TNA | 1.45 | -0.01 | selected signal exited |
| 2026-12-09T15:40 | Opening range 30m | sell | TNA | 12.49 | -0.09 | stop-loss |
| 2026-12-09T15:35 | Agent (rotation) | sell | TECL | 2.75 | -0.06 | selected signal exited |
| 2026-12-09T15:35 | Day trade: Stocks in Play ORB | buy | NVDA | 23.82 | — | entry |
| 2026-12-09T15:35 | Day trade: Stocks in Play ORB | sell | MSTR | 23.72 | 0.07 | target is flat |
| 2026-12-09T15:35 | Agent (aggressive) | sell | SQQQ | 39.96 | 0.63 | selected signal exited |
| 2026-12-09T15:35 | Agent | sell | SQQQ | 15.26 | 0.24 | selected signal exited |
| 2026-12-09T15:35 | ROC + volume · 1h | sell | QQQ | 3.32 | -0.01 | target is flat |
| 2026-12-09T15:35 | Heikin-Ashi · 1h | buy | XRP-USD | 2.19 | — | entry |
| 2026-12-09T15:35 | Heikin-Ashi · 1h | buy | TNA | 4.10 | — | entry |
| 2026-12-09T15:35 | Heikin-Ashi · 1h | sell | SPY | 5.47 | -0.02 | target is flat |
| 2026-12-09T15:35 | Opening range 30m | buy | TNA | 4.53 | — | rebalance up |
| 2026-12-09T15:35 | Opening range 30m | buy | SOXL | 4.65 | — | rebalance up |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 16:01:05.000139+00:00 -> 2026-12-09 16:11:05.000139+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
