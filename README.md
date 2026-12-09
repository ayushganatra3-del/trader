# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T15:00:05.000128+00:00 · 90327 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.10 (-24.90%)

Closed trades 306, win rate 37.6%, fees £7.92, max drawdown -26.28%.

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

Today: 13920 decisions in 2358 calls, $0.1884 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T15:00 | 5 / 15 / 10 | cash |  |
| Breezy | 2026-12-09T15:00 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-09T15:00 | 6 / 22 / 2 | COIN 61% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 118.73 | 18.73 | 32 | 59.4 | 20.25 | 3.05 | -8.36 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.94 | 15.94 | 0 | — | 13.79 | 4.26 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.36 | 7.36 | 45 | 42.2 | 2.00 | 0.51 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.84 | 4.84 | 0 | — | 4.42 | 1.06 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.24 | 1.24 | 261 | 31.8 | 9.79 | 3.07 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 97.13 | -2.87 | 75 | 49.3 | 5.05 | 0.98 | -13.09 | 71 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 96.89 | -3.11 | 0 | — | -2.81 | -0.46 | -12.24 | 1 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 11 | Hold SPY | benchmark | 95.90 | -4.10 | 0 | — | -6.15 | -1.49 | -11.46 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.28 | -4.72 | 51 | 25.5 | -5.15 | -0.57 | -20.57 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.45 | -4.28 | -6.40 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.88 | -5.12 | 199 | 32.7 | -3.70 | -3.69 | -5.57 | 41 |
| 15 | Agent (rotation) | meta | 92.32 | -7.68 | 309 | 34.6 | -1.07 | -0.20 | -7.23 | 223 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.29 | -8.71 | 0 | — | -11.00 | -2.27 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.46 | -11.54 | 562 | 35.9 | 0.03 | 0.10 | -10.11 | 490 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 19 | Trend pullback · 1h | trend | 87.78 | -12.22 | 128 | 22.7 | -3.45 | -2.65 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.41 | -4.28 | -18.37 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.83 | -17.17 | 93 | 21.5 | -13.44 | -4.72 | -15.85 | 60 |
| 23 | Daily: Bullish score | daily | 80.68 | -19.32 | 25 | 20.0 | -17.13 | -3.69 | -17.73 | 19 |
| 24 | Agent (aggressive) | meta | 78.65 | -21.35 | 142 | 38.0 | -9.24 | -2.39 | -13.17 | 93 |
| 25 | Opening range 15m | breakout | 78.17 | -21.83 | 739 | 33.4 | -12.56 | -3.29 | -17.29 | 667 |
| 26 | Max aggression: 5-day momentum | meta | 77.38 | -22.62 | 31 | 38.7 | -51.76 | -2.12 | -67.33 | 22 |
| 27 | VWAP reversion · 1h | reversion | 76.30 | -23.70 | 209 | 39.7 | -22.46 | -4.02 | -25.38 | 147 |
| 28 | Agent | meta | 75.10 | -24.90 | 306 | 37.6 | -22.13 | -4.74 | -23.60 | 209 |
| 29 | Parabolic SAR · 1h | trend | 74.64 | -25.36 | 264 | 29.5 | -24.85 | -4.89 | -28.55 | 198 |
| 30 | Volume breakout · 1h | breakout | 74.05 | -25.95 | 230 | 34.3 | -19.16 | -8.75 | -19.74 | 59 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 73.09 | -26.91 | 3 | 0.0 | -17.54 | -1.92 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.55 | -27.45 | 274 | 39.4 | -17.00 | -6.97 | -17.95 | 71 |
| 33 | ADX DI cross · 1h | trend | 72.27 | -27.73 | 312 | 21.8 | -36.57 | -6.11 | -38.66 | 287 |
| 34 | Ichimoku · 1h | trend | 71.86 | -28.14 | 134 | 15.7 | -25.00 | -6.07 | -26.43 | 103 |
| 35 | Max aggression: 1-day momentum | meta | 71.64 | -28.36 | 40 | 27.5 | -55.70 | -3.35 | -63.11 | 35 |
| 36 | Keltner breakout · 1h | breakout | 71.47 | -28.53 | 171 | 25.1 | -27.90 | -6.29 | -28.78 | 147 |
| 37 | Donchian 55/20 · 1h | breakout | 70.91 | -29.09 | 112 | 13.4 | -31.53 | -7.50 | -32.80 | 83 |
| 38 | Daily: Momentum burst | daily | 67.49 | -32.51 | 36 | 16.7 | -33.65 | -4.49 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 67.30 | -32.70 | 254 | 21.7 | -36.27 | -6.01 | -38.31 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 65.80 | -34.20 | 247 | 25.5 | -31.66 | -7.64 | -33.57 | 195 |
| 41 | Hold BTC | benchmark | 63.96 | -36.04 | 6 | 0.0 | -37.77 | -4.20 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 63.50 | -36.50 | 231 | 22.1 | -30.63 | -6.97 | -33.25 | 191 |
| 43 | RSI momentum · 1h | momentum | 62.97 | -37.03 | 232 | 17.7 | -38.83 | -7.70 | -39.60 | 190 |
| 44 | Donchian 20/10 · 1h | breakout | 62.44 | -37.56 | 218 | 19.7 | -35.79 | -6.92 | -37.38 | 186 |
| 45 | EMA 20/50 cross · 1h | trend | 62.20 | -37.80 | 161 | 8.7 | -34.22 | -8.91 | -36.34 | 121 |
| 46 | Stochastic reversion · 1h | reversion | 61.83 | -38.17 | 502 | 37.1 | -39.71 | -4.16 | -43.35 | 431 |
| 47 | Heikin-Ashi · 1h | trend | 61.81 | -38.19 | 661 | 24.7 | -41.36 | -6.79 | -45.23 | 610 |
| 48 | OBV trend · 1h | momentum | 61.24 | -38.76 | 396 | 19.4 | -38.65 | -8.60 | -40.56 | 207 |
| 49 | ROC + volume · 1h | momentum | 60.11 | -39.89 | 532 | 27.8 | -34.98 | -6.08 | -36.45 | 308 |
| 50 | Triple EMA stack · 1h | trend | 60.04 | -39.96 | 208 | 14.4 | -36.87 | -8.38 | -38.55 | 151 |
| 51 | EMA 9/21 cross · 1h | trend | 58.01 | -41.98 | 357 | 14.0 | -39.26 | -7.76 | -41.05 | 295 |
| 52 | MACD cross · 1h | trend | 55.86 | -44.14 | 572 | 22.2 | -50.49 | -7.84 | -56.02 | 500 |
| 53 | MFI reversion · 1h | reversion | 54.71 | -45.29 | 647 | 32.5 | -39.32 | -5.53 | -44.67 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.50 | -9.08 | -58.99 | 687 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.30 | -8.87 | -58.85 | 585 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -36.45 | -98.98 | 5381 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.49 | -27.79 | -83.17 | 1377 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.96 | -38.25 | -93.18 | 2328 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.30 | -24.73 | -90.86 | 1851 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.10 | -28.57 | -89.50 | 2191 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.76 | -24.19 | -86.06 | 1823 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.79 | -41.46 | -97.87 | 3329 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -41.07 | -96.00 | 3247 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.15 | -31.88 | -92.42 | 2157 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.43 | -27.21 | -79.00 | 1499 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -53.50 | -99.73 | 6183 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.27 | -31.46 | -92.54 | 2463 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.69 | -35.04 | -93.71 | 2977 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -56.88 | -99.77 | 5887 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.36 | -37.43 | -92.38 | 2140 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.48 | -18.01 | -50.17 | 661 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.23 | -22.42 | -80.87 | 1743 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.88 | -10.92 | -60.67 | 1151 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.69 | -46.80 | -96.75 | 3094 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.54 | -4.09 | -45.14 | 198 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.79 | -6.81 | -51.19 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -52.13 | -99.19 | 5056 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.46 | -20.72 | -70.07 | 1206 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.65 | -37.49 | -93.86 | 2632 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.97 | -3.99 | -47.33 | 261 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.11 | -4.64 | -43.93 | 444 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.96 | -28.35 | -82.41 | 1604 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -58.13 | -99.75 | 6397 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.53 | -28.72 | -92.55 | 2465 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.45 | -20.56 | -85.56 | 2012 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.65 | -28.17 | -91.74 | 2112 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.31 | -46.64 | -98.31 | 3975 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.87 | -39.21 | -90.15 | 2178 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.96 | -27.04 | -66.57 | 771 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.76 | -18.01 | -67.83 | 1110 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.78 | -16.28 | -86.44 | 1807 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.18 | -46.33 | -98.19 | 4352 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -85.93 | -99.91 | 8044 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.18 | -4.88 | -47.58 | 294 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T15:00 | Agent (rotation) | buy | TQQQ | 30.78 | — | entry |
| 2026-12-09T15:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | TQQQ | 107.41 | — | entry |
| 2026-12-09T15:00 | MFI reversion · 1h | sell | LABU | 13.62 | 0.05 | target is flat |
| 2026-12-09T15:00 | Volume breakout · 1h | buy | XRP-USD | 18.55 | — | entry signal |
| 2026-12-09T15:00 | Volume breakout · 1h | buy | ETH-USD | 18.55 | — | entry signal |
| 2026-12-09T15:00 | Volume breakout · 1h | buy | BTC-USD | 18.55 | — | entry signal |
| 2026-12-09T15:00 | Squeeze breakout · 1h | buy | DOGE-USD | 20.44 | — | entry signal |
| 2026-12-09T15:00 | Keltner breakout · 1h | buy | XRP-USD | 6.66 | — | entry signal |
| 2026-12-09T15:00 | Keltner breakout · 1h | buy | DOGE-USD | 11.92 | — | entry signal |
| 2026-12-09T15:00 | Keltner breakout · 1h | sell | SOL-USD | 5.95 | 0.05 | rebalance down |
| 2026-12-09T15:00 | Keltner breakout · 1h | sell | META | 6.04 | 0.02 | rebalance down |
| 2026-12-09T15:00 | Donchian 55/20 · 1h | buy | ETH-USD | 16.95 | — | entry signal |
| 2026-12-09T14:55 | ROC + volume · 1h | buy | XRP-USD | 5.97 | — | rebalance up |
| 2026-12-09T14:55 | ROC + volume · 1h | sell | AMZN | 8.53 | 0.02 | target is flat |
| 2026-12-09T14:55 | Gap and go | buy | MSTR | 5.10 | — | rebalance up |
| 2026-12-09T14:55 | Gap and go | sell | BITX | 5.10 | 0.12 | rebalance down |
| 2026-12-09T14:50 | Day trade: Stocks in Play ORB | buy | MSTR | 23.64 | — | entry |
| 2026-12-09T14:50 | Opening range 15m | buy | UPRO | 7.80 | — | entry signal |
| 2026-12-09T14:50 | Opening range 15m | buy | TNA | 7.80 | — | entry signal |
| 2026-12-09T14:50 | Opening range 15m | buy | SPY | 7.80 | — | entry signal |
| 2026-12-09T14:50 | Opening range 15m | buy | PLTR | 7.80 | — | entry signal |
| 2026-12-09T14:50 | Opening range 15m | buy | MSTR | 7.80 | — | entry signal |
| 2026-12-09T14:50 | Opening range 15m | buy | LABU | 7.80 | — | entry signal |
| 2026-12-09T14:50 | Opening range 15m | buy | IWM | 7.80 | — | entry signal |
| 2026-12-09T14:50 | Opening range 15m | buy | ETHU | 7.80 | — | entry signal |
| 2026-12-09T14:50 | Opening range 15m | buy | COIN | 7.80 | — | entry signal |
| 2026-12-09T14:50 | Opening range 15m | buy | BITX | 7.80 | — | entry signal |
| 2026-12-09T14:50 | Gap and go | buy | MSTR | 10.50 | — | entry signal |
| 2026-12-09T14:50 | Gap and go | sell | ETHU | 5.41 | 0.17 | rebalance down |
| 2026-12-09T14:50 | Gap and go | sell | COIN | 5.09 | 0.06 | rebalance down |
| 2026-12-09T14:46 | Agent (rotation) | buy | BHVN | 4.39 | — | entry |
| 2026-12-09T14:45 | Volume breakout · 1h | sell | META | 18.41 | -0.20 | target is flat |
| 2026-12-09T14:45 | Gap and go | buy | LABU | 24.65 | — | entry signal |
| 2026-12-09T14:45 | Gap and go | buy | COIN | 25.02 | — | entry signal |
| 2026-12-09T14:40 | Day trade: Stocks in Play ORB | buy | ETHU | 23.36 | — | entry |
| 2026-12-09T14:40 | Day trade: Stocks in Play ORB | buy | BITX | 23.36 | — | entry |
| 2026-12-09T14:40 | Day trade: Open breakout · TQQQ/SQQQ | buy | TQQQ | 117.94 | — | entry |
| 2026-12-09T14:40 | Donchian 20/10 · 1h | sell | MSFT | 6.54 | -0.17 | stop-loss |
| 2026-12-09T14:40 | ROC + volume · 1h | buy | XRP-USD | 1.53 | — | entry |
| 2026-12-09T14:40 | ROC + volume · 1h | buy | ETH-USD | 3.46 | — | rebalance up |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 15:00:05.000128+00:00 -> 2026-12-09 15:10:05.000128+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
