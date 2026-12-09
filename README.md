# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T16:30:05.000124+00:00 · 90403 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.29 (-24.71%)

Closed trades 309, win rate 37.5%, fees £7.97, max drawdown -26.28%.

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

Today: 20739 decisions in 2586 calls, $0.2680 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T16:30 | 0 / 13 / 17 | cash |  |
| Breezy | 2026-12-09T16:30 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-09T16:30 | 4 / 24 / 2 | COIN 60% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 118.27 | 18.27 | 32 | 59.4 | 19.75 | 2.99 | -8.71 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.34 | 15.34 | 0 | — | 12.19 | 4.04 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.60 | 4.60 | 0 | — | 3.92 | 0.99 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.06 | 1.06 | 263 | 32.3 | 9.41 | 2.99 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.57 | -1.43 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 97.06 | -2.94 | 75 | 49.3 | 5.06 | 0.99 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 11 | Hold SPY | benchmark | 95.57 | -4.43 | 0 | — | -6.21 | -1.59 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.36 | -4.28 | -6.31 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.91 | -5.09 | 51 | 25.5 | -5.54 | -0.63 | -20.57 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.85 | -5.15 | 201 | 33.3 | -3.87 | -4.05 | -5.57 | 41 |
| 15 | Agent (rotation) | meta | 91.79 | -8.21 | 315 | 34.0 | -1.91 | -0.43 | -7.30 | 236 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.76 | -8.24 | 0 | — | -10.44 | -2.14 | -16.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.50 | -12.50 | 128 | 22.7 | -4.23 | -3.34 | -6.72 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.17 | -4.28 | -18.14 | 1 |
| 20 | Opening range 30m | breakout | 87.17 | -12.83 | 569 | 35.5 | -1.58 | -0.39 | -10.11 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.94 | -18.06 | 93 | 21.5 | -13.62 | -4.94 | -15.03 | 59 |
| 23 | Daily: Bullish score | daily | 80.30 | -19.70 | 25 | 20.0 | -14.88 | -3.81 | -17.73 | 19 |
| 24 | Agent (aggressive) | meta | 79.29 | -20.71 | 143 | 38.5 | -8.51 | -2.17 | -13.17 | 94 |
| 25 | Opening range 15m | breakout | 77.76 | -22.23 | 743 | 33.2 | -12.85 | -3.38 | -17.29 | 670 |
| 26 | VWAP reversion · 1h | reversion | 76.46 | -23.54 | 210 | 40.0 | -22.62 | -4.05 | -25.67 | 147 |
| 27 | Max aggression: 5-day momentum | meta | 76.43 | -23.57 | 31 | 38.7 | -52.36 | -2.18 | -67.33 | 22 |
| 28 | Agent | meta | 75.29 | -24.71 | 309 | 37.5 | -22.67 | -4.81 | -24.37 | 207 |
| 29 | Parabolic SAR · 1h | trend | 74.07 | -25.93 | 264 | 29.5 | -26.35 | -5.36 | -29.15 | 197 |
| 30 | Volume breakout · 1h | breakout | 73.48 | -26.52 | 230 | 34.3 | -18.68 | -8.39 | -18.99 | 58 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 73.22 | -26.78 | 3 | 0.0 | -16.79 | -1.90 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.76 | -27.24 | 275 | 39.6 | -16.77 | -6.80 | -17.95 | 72 |
| 33 | Max aggression: 1-day momentum | meta | 71.91 | -28.09 | 40 | 27.5 | -55.54 | -3.33 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 71.66 | -28.34 | 314 | 22.0 | -37.79 | -6.41 | -39.50 | 302 |
| 35 | Ichimoku · 1h | trend | 71.14 | -28.86 | 134 | 15.7 | -25.77 | -6.36 | -26.43 | 103 |
| 36 | Keltner breakout · 1h | breakout | 70.69 | -29.31 | 172 | 25.0 | -27.41 | -6.17 | -27.42 | 146 |
| 37 | Donchian 55/20 · 1h | breakout | 70.35 | -29.65 | 112 | 13.4 | -32.08 | -7.78 | -32.80 | 82 |
| 38 | Daily: Momentum burst | daily | 67.56 | -32.44 | 36 | 16.7 | -33.59 | -4.48 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.77 | -33.23 | 255 | 21.6 | -35.54 | -6.05 | -37.05 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 65.30 | -34.70 | 248 | 25.4 | -31.48 | -7.61 | -33.42 | 196 |
| 41 | Hold BTC | benchmark | 64.10 | -35.90 | 6 | 0.0 | -37.46 | -4.17 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.86 | -37.14 | 231 | 22.1 | -31.01 | -7.19 | -32.74 | 189 |
| 43 | RSI momentum · 1h | momentum | 62.42 | -37.58 | 233 | 17.6 | -39.90 | -7.97 | -40.38 | 191 |
| 44 | Donchian 20/10 · 1h | breakout | 61.95 | -38.05 | 218 | 19.7 | -35.13 | -6.77 | -36.33 | 183 |
| 45 | Stochastic reversion · 1h | reversion | 61.86 | -38.14 | 507 | 37.7 | -40.93 | -4.31 | -44.50 | 432 |
| 46 | EMA 20/50 cross · 1h | trend | 61.72 | -38.28 | 161 | 8.7 | -33.41 | -8.83 | -34.90 | 117 |
| 47 | Heikin-Ashi · 1h | trend | 61.33 | -38.67 | 665 | 24.7 | -41.87 | -6.98 | -45.30 | 611 |
| 48 | OBV trend · 1h | momentum | 60.75 | -39.25 | 398 | 19.3 | -38.85 | -8.79 | -40.35 | 207 |
| 49 | ROC + volume · 1h | momentum | 59.60 | -40.40 | 535 | 27.9 | -34.25 | -6.00 | -35.15 | 312 |
| 50 | Triple EMA stack · 1h | trend | 59.59 | -40.41 | 208 | 14.4 | -38.06 | -9.12 | -39.17 | 155 |
| 51 | EMA 9/21 cross · 1h | trend | 57.61 | -42.39 | 358 | 14.0 | -39.07 | -7.84 | -40.10 | 290 |
| 52 | MACD cross · 1h | trend | 55.66 | -44.34 | 573 | 22.2 | -50.77 | -8.00 | -55.78 | 504 |
| 53 | MFI reversion · 1h | reversion | 54.58 | -45.42 | 650 | 32.8 | -39.79 | -5.65 | -44.59 | 183 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.68 | -8.93 | -58.55 | 683 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.20 | -8.86 | -58.57 | 587 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -36.71 | -98.98 | 5388 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.40 | -27.65 | -83.00 | 1365 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.02 | -38.90 | -93.20 | 2333 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.41 | -25.34 | -90.84 | 1842 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.18 | -28.89 | -89.50 | 2185 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.75 | -24.46 | -85.96 | 1825 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.82 | -42.04 | -97.87 | 3330 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.93 | -41.81 | -95.96 | 3246 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.21 | -32.10 | -92.35 | 2154 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.62 | -27.80 | -79.00 | 1508 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -54.09 | -99.72 | 6170 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.39 | -31.64 | -92.54 | 2461 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.73 | -35.22 | -93.73 | 2996 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -57.95 | -99.77 | 5885 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.34 | -37.43 | -92.34 | 2127 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.02 | -18.39 | -50.17 | 662 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.62 | -22.53 | -80.77 | 1750 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.71 | -10.97 | -60.29 | 1149 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.71 | -47.17 | -96.75 | 3087 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.64 | -3.59 | -40.14 | 211 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.61 | -6.76 | -51.08 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -52.80 | -99.18 | 5041 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.47 | -20.97 | -70.13 | 1208 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.77 | -37.83 | -93.86 | 2630 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.26 | -4.05 | -47.33 | 261 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.28 | -4.66 | -44.38 | 444 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.30 | -28.52 | -82.41 | 1603 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -58.65 | -99.74 | 6358 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.60 | -28.92 | -92.60 | 2470 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.20 | -20.75 | -85.29 | 2000 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.63 | -28.81 | -91.72 | 2100 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.30 | -46.87 | -98.30 | 3949 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.04 | -40.60 | -90.13 | 2173 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.13 | -26.76 | -66.15 | 775 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.88 | -18.84 | -68.75 | 1111 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.49 | -16.19 | -86.37 | 1787 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.17 | -46.91 | -98.18 | 4340 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -88.77 | -99.91 | 8036 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.96 | -5.00 | -46.94 | 283 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T16:30 | MFI reversion · 1h | sell | TQQQ | 13.64 | 0.19 | exit signal |
| 2026-12-09T16:30 | MFI reversion · 1h | sell | QQQ | 13.60 | 0.01 | exit signal |
| 2026-12-09T16:30 | Stochastic reversion · 1h | buy | GOOGL | 6.19 | — | entry signal |
| 2026-12-09T16:30 | Connors RSI(2) · 1h | buy | META | 18.19 | — | entry signal |
| 2026-12-09T16:30 | OBV trend · 1h | sell | META | 5.97 | -0.11 | exit signal |
| 2026-12-09T16:30 | ROC + volume · 1h | sell | META | 3.30 | -0.07 | exit signal |
| 2026-12-09T16:30 | ADX DI cross · 1h | sell | MSFT | 5.12 | -0.14 | exit signal |
| 2026-12-09T16:30 | MACD cross · 1h | buy | IWM | 2.42 | — | entry |
| 2026-12-09T16:30 | MACD cross · 1h | buy | DOGE-USD | 2.42 | — | entry |
| 2026-12-09T16:30 | MACD cross · 1h | sell | META | 4.89 | -0.05 | exit signal |
| 2026-12-09T16:25 | Agent (rotation) | buy | BITX | 3.83 | — | entry |
| 2026-12-09T16:25 | Supertrend · 1h | buy | ETHU | 3.58 | — | entry |
| 2026-12-09T16:25 | Supertrend · 1h | sell | BTC-USD | 3.34 | 0.14 | rebalance down |
| 2026-12-09T16:25 | Opening range 30m | buy | BITX | 10.93 | — | entry signal |
| 2026-12-09T16:25 | Opening range 15m | buy | TQQQ | 5.86 | — | rebalance up |
| 2026-12-09T16:25 | Opening range 15m | sell | IWM | 7.77 | -0.03 | stop-loss |
| 2026-12-09T16:25 | Gap and go | sell | ETHU | 20.15 | 0.56 | stop-loss |
| 2026-12-09T16:20 | Agent | sell | SPY | 15.04 | -0.02 | selected signal exited |
| 2026-12-09T16:15 | Opening range 15m | buy | TQQQ | 1.23 | — | entry |
| 2026-12-09T16:15 | Opening range 15m | buy | TECL | 6.51 | — | entry |
| 2026-12-09T16:15 | Opening range 15m | sell | TNA | 7.73 | -0.07 | stop-loss |
| 2026-12-09T16:10 | Agent | buy | SPY | 15.06 | — | following MFI reversion |
| 2026-12-09T16:10 | Keltner breakout · 1h | buy | XRP-USD | 5.25 | — | rebalance up |
| 2026-12-09T16:10 | Keltner breakout · 1h | sell | META | 11.78 | -0.09 | stop-loss |
| 2026-12-09T16:10 | Bollinger breakout · 1h | buy | COIN | 3.21 | — | entry |
| 2026-12-09T16:10 | Bollinger breakout · 1h | buy | BITX | 4.85 | — | rebalance up |
| 2026-12-09T16:10 | Bollinger breakout · 1h | sell | META | 8.06 | -0.06 | stop-loss |
| 2026-12-09T16:05 | Day trade: Stocks in Play ORB | buy | MSTR | 23.84 | — | entry |
| 2026-12-09T16:05 | Day trade: Stocks in Play ORB | sell | NVDA | 24.16 | 0.34 | target is flat |
| 2026-12-09T16:05 | ROC + volume · 1h | buy | QQQ | 3.32 | — | entry |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 16:30:05.000124+00:00 -> 2026-12-09 16:40:05.000124+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
