# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T16:10:05.000119+00:00 · 101772 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.83 (-25.17%)

Closed trades 348, win rate 39.1%, fees £8.77, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 14.86 | -0.14 |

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

Today: 21915 decisions in 2883 calls, $0.2847 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T16:10 | 13 / 13 / 5 | NVDA 15% |  |
| Breezy | 2026-12-17T16:10 | 0 / 29 / 2 | cash |  |
| Boozy | 2026-12-17T16:10 | 13 / 15 / 3 | MSTR 75% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| MFI reversion | BITX | 1.99 | +9.74% | 8 |
| Three white soldiers | BITX | 1.85 | +6.06% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.36 | 15.36 | 0 | — | 5.82 | 1.76 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 111.21 | 11.21 | 51 | 41.2 | 7.51 | 1.67 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 103.48 | 3.48 | 36 | 52.8 | -2.13 | -0.11 | -20.87 | 26 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 284 | 33.1 | 12.45 | 3.72 | -4.07 | 229 |
| 5 | Three white soldiers · 1h | momentum | 102.33 | 2.33 | 35 | 25.7 | 6.52 | 2.09 | -4.14 | 22 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Daily: SMA 20/50 cross · AAPL | daily | 99.89 | -0.11 | 0 | — | -4.64 | -1.02 | -10.18 | 0 |
| 9 | Copy: Insider buying | copy | 99.73 | -0.27 | 85 | 44.7 | 1.30 | 0.39 | -13.58 | 68 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 99.27 | -0.73 | 0 | — | -0.05 | 0.14 | -11.91 | 1 |
| 11 | Hold SPY | benchmark | 96.46 | -3.54 | 0 | — | -6.70 | -1.48 | -11.08 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.23 | -1.81 | -3.80 | 1 |
| 13 | Agent (rotation) | meta | 94.63 | -5.37 | 353 | 32.6 | -9.40 | -1.62 | -13.08 | 234 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 92.35 | -7.65 | 225 | 32.4 | -4.35 | -2.87 | -7.39 | 49 |
| 15 | Copy: Congress Democrats (NANC) | copy | 92.32 | -7.67 | 0 | — | -8.48 | -1.62 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.05 | -7.95 | 57 | 24.6 | -14.07 | -1.99 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.35 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -6.55 | -1.75 | -11.12 | 1 |
| 19 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -10.46 | -6.76 | -11.59 | 25 |
| 20 | Opening range 30m | breakout | 85.47 | -14.53 | 619 | 35.2 | -5.01 | -1.45 | -10.11 | 499 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.93 | -0.83 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 82.80 | -17.20 | 101 | 19.8 | -11.66 | -3.78 | -14.85 | 62 |
| 23 | Agent (aggressive) | meta | 78.90 | -21.10 | 160 | 40.6 | -7.48 | -2.13 | -11.73 | 90 |
| 24 | Daily: Bullish score | daily | 78.23 | -21.77 | 27 | 22.2 | -14.20 | -3.62 | -15.74 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 76.65 | -23.35 | 3 | 0.0 | -10.25 | -0.89 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 75.17 | -24.83 | 288 | 28.8 | -24.94 | -4.42 | -33.30 | 201 |
| 27 | Opening range 15m | breakout | 75.00 | -25.00 | 810 | 32.7 | -15.53 | -4.24 | -18.79 | 660 |
| 28 | Agent | meta | 74.83 | -25.17 | 348 | 39.1 | -20.19 | -4.31 | -23.45 | 214 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 73.15 | -26.85 | 240 | 34.2 | -19.33 | -8.48 | -19.89 | 62 |
| 31 | Connors RSI(2) · 1h | reversion | 71.86 | -28.14 | 294 | 39.5 | -14.08 | -6.95 | -14.08 | 70 |
| 32 | Keltner breakout · 1h | breakout | 70.57 | -29.43 | 183 | 24.6 | -27.76 | -6.01 | -30.98 | 156 |
| 33 | ADX DI cross · 1h | trend | 68.77 | -31.23 | 345 | 20.3 | -38.71 | -6.40 | -42.68 | 307 |
| 34 | Donchian 55/20 · 1h | breakout | 68.37 | -31.63 | 121 | 13.2 | -31.02 | -8.13 | -32.34 | 85 |
| 35 | Ichimoku · 1h | trend | 67.71 | -32.29 | 145 | 14.5 | -25.97 | -7.11 | -26.13 | 88 |
| 36 | Bollinger breakout · 1h | breakout | 66.04 | -33.96 | 266 | 24.8 | -31.71 | -6.62 | -36.74 | 203 |
| 37 | MACD zero-line · 1h | trend | 65.63 | -34.37 | 246 | 21.5 | -25.48 | -5.13 | -30.08 | 178 |
| 38 | Supertrend · 1h | trend | 65.40 | -34.60 | 275 | 21.5 | -33.09 | -5.40 | -38.36 | 213 |
| 39 | Daily: Momentum burst | daily | 65.04 | -34.96 | 41 | 14.6 | -35.03 | -4.63 | -38.38 | 31 |
| 40 | Max aggression: 1-day momentum | meta | 64.83 | -35.16 | 45 | 28.9 | -48.67 | -2.27 | -61.17 | 35 |
| 41 | RSI momentum · 1h | momentum | 64.13 | -35.87 | 252 | 16.7 | -33.98 | -6.85 | -38.31 | 187 |
| 42 | Donchian 20/10 · 1h | breakout | 63.78 | -36.22 | 237 | 19.4 | -33.27 | -5.92 | -38.32 | 186 |
| 43 | Stochastic reversion · 1h | reversion | 62.38 | -37.62 | 591 | 37.4 | -35.30 | -3.45 | -41.65 | 445 |
| 44 | Max aggression: 5-day momentum | meta | 62.01 | -37.99 | 36 | 33.3 | -59.29 | -2.54 | -70.02 | 24 |
| 45 | EMA 20/50 cross · 1h | trend | 61.64 | -38.36 | 172 | 9.9 | -30.97 | -7.31 | -33.74 | 113 |
| 46 | Heikin-Ashi · 1h | trend | 59.61 | -40.39 | 735 | 24.5 | -40.68 | -6.33 | -44.86 | 616 |
| 47 | Hold BTC | benchmark | 58.77 | -41.23 | 7 | 14.3 | -43.97 | -4.92 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 58.12 | -41.88 | 226 | 13.7 | -38.44 | -7.87 | -40.44 | 158 |
| 49 | ROC + volume · 1h | momentum | 57.88 | -42.12 | 586 | 27.1 | -40.22 | -6.63 | -44.07 | 331 |
| 50 | OBV trend · 1h | momentum | 56.44 | -43.56 | 439 | 18.9 | -43.53 | -9.30 | -45.28 | 212 |
| 51 | EMA 9/21 cross · 1h | trend | 55.83 | -44.17 | 384 | 13.5 | -36.92 | -6.98 | -41.14 | 281 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.01 | -8.54 | -61.93 | 671 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.96 | -8.24 | -58.12 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.06 | -35.78 | -99.10 | 5473 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.12 | -25.99 | -84.23 | 1366 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.59 | -37.05 | -92.88 | 2262 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.58 | -24.46 | -90.12 | 1821 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.19 | -29.06 | -89.57 | 2130 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.76 | -23.09 | -84.35 | 1726 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.61 | -39.57 | -97.70 | 3286 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.90 | -39.95 | -95.95 | 3188 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.23 | -32.17 | -92.26 | 2116 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.62 | -27.91 | -79.25 | 1481 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -49.97 | -99.73 | 6125 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -51.15 | -7.35 | -55.12 | 511 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.77 | -28.86 | -92.14 | 2399 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.04 | -32.77 | -93.08 | 2907 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.23 | -99.77 | 5801 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.15 | -35.85 | -92.18 | 2107 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.06 | -21.22 | -52.28 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.40 | -23.16 | -82.70 | 1819 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.18 | -10.25 | -62.25 | 1151 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.65 | -46.06 | -96.65 | 3032 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.25 | -3.99 | -40.94 | 215 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.21 | -5.65 | -48.15 | 492 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.04 | -99.16 | 4988 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.67 | -20.64 | -70.01 | 1215 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.21 | -37.27 | -94.22 | 2612 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.57 | -3.94 | -42.50 | 436 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.92 | -3.75 | -45.17 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.49 | -29.03 | -82.59 | 1551 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.67 | -99.75 | 6282 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.52 | -28.08 | -92.67 | 2486 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.15 | -21.54 | -86.41 | 1938 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.57 | -28.46 | -91.73 | 2103 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -45.60 | -98.34 | 3953 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.51 | -39.78 | -90.71 | 2208 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.30 | -28.11 | -67.30 | 797 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -65.04 | -17.16 | -66.79 | 1088 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.39 | -16.23 | -86.81 | 1836 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -43.57 | -98.25 | 4317 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.01 | -99.92 | 7882 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.11 | -4.63 | -42.06 | 199 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.69 | -5.23 | -48.03 | 307 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T16:00 | Parabolic SAR · 1h | buy | XRP-USD | 6.68 | — | entry signal |
| 2026-12-17T16:00 | Parabolic SAR · 1h | buy | DOGE-USD | 9.38 | — | entry signal |
| 2026-12-17T16:00 | Parabolic SAR · 1h | buy | BTC-USD | 9.38 | — | entry signal |
| 2026-12-17T16:00 | Parabolic SAR · 1h | sell | SOXL | 5.63 | 1.09 | rebalance down |
| 2026-12-17T16:00 | Parabolic SAR · 1h | sell | META | 8.58 | 0.34 | rebalance down |
| 2026-12-17T16:00 | Parabolic SAR · 1h | sell | AMZN | 5.56 | -0.02 | rebalance down |
| 2026-12-17T16:00 | Parabolic SAR · 1h | sell | AMD | 5.68 | 0.55 | rebalance down |
| 2026-12-17T15:50 | Agent (rotation) | buy | PLTR | 1.97 | — | entry |
| 2026-12-17T15:50 | Agent (rotation) | sell | BITX | 1.96 | -0.00 | selected signal exited |
| 2026-12-17T15:45 | Agent (rotation) | buy | BITX | 1.96 | — | following MFI reversion, Three white soldiers |
| 2026-12-17T15:40 | Agent (rotation) | buy | MSTR | 2.09 | — | entry |
| 2026-12-17T15:40 | Gap and go | buy | MSTR | 6.83 | — | entry signal |
| 2026-12-17T15:35 | Agent (rotation) | sell | TSLA | 2.22 | 0.01 | selected signal exited |
| 2026-12-17T15:35 | Agent (rotation) | sell | ETHU | 1.76 | 0.04 | selected signal exited |
| 2026-12-17T15:35 | Gap and go | buy | MSFT | 5.52 | — | rebalance up |
| 2026-12-17T15:35 | Gap and go | sell | TSLA | 7.28 | 0.04 | exit signal |
| 2026-12-17T15:35 | Gap and go | sell | ETHU | 5.96 | -0.10 | stop-loss |
| 2026-12-17T15:30 | Stochastic reversion · 1h | buy | MSTR | 11.43 | — | rebalance up |
| 2026-12-17T15:30 | Stochastic reversion · 1h | buy | COIN | 12.12 | — | rebalance up |
| 2026-12-17T15:30 | Stochastic reversion · 1h | buy | BITX | 12.03 | — | rebalance up |
| 2026-12-17T15:30 | Stochastic reversion · 1h | buy | AAPL | 12.31 | — | rebalance up |
| 2026-12-17T15:30 | Stochastic reversion · 1h | sell | UPRO | 1.84 | 0.13 | exit signal |
| 2026-12-17T15:30 | Stochastic reversion · 1h | sell | TSLA | 3.58 | 0.19 | exit signal |
| 2026-12-17T15:30 | Stochastic reversion · 1h | sell | TNA | 2.69 | 0.20 | exit signal |
| 2026-12-17T15:30 | Stochastic reversion · 1h | sell | SPY | 3.03 | 0.09 | exit signal |
| 2026-12-17T15:30 | Stochastic reversion · 1h | sell | NVDA | 3.81 | 0.35 | exit signal |
| 2026-12-17T15:30 | Stochastic reversion · 1h | sell | MSFT | 4.72 | 0.07 | exit signal |
| 2026-12-17T15:30 | Stochastic reversion · 1h | sell | IWM | 3.15 | 0.09 | exit signal |
| 2026-12-17T15:30 | Stochastic reversion · 1h | sell | ETHU | 3.66 | 0.54 | exit signal |
| 2026-12-17T15:30 | Stochastic reversion · 1h | sell | AMZN | 3.53 | 0.09 | exit signal |
| 2026-12-17T15:30 | Volume breakout · 1h | buy | TQQQ | 9.08 | — | entry signal |
| 2026-12-17T15:30 | Volume breakout · 1h | buy | TECL | 9.11 | — | entry signal |
| 2026-12-17T15:30 | Volume breakout · 1h | buy | SOXL | 9.11 | — | entry signal |
| 2026-12-17T15:30 | Volume breakout · 1h | buy | NVDA | 9.11 | — | entry signal |
| 2026-12-17T15:30 | Volume breakout · 1h | buy | META | 9.11 | — | entry signal |
| 2026-12-17T15:30 | Volume breakout · 1h | buy | LABU | 9.11 | — | entry signal |
| 2026-12-17T15:30 | Volume breakout · 1h | buy | AMD | 9.11 | — | entry signal |
| 2026-12-17T15:30 | Volume breakout · 1h | sell | ETH-USD | 8.90 | -0.15 | rebalance down |
| 2026-12-17T15:30 | Squeeze breakout · 1h | buy | TSLA | 19.25 | — | entry signal |
| 2026-12-17T15:30 | Squeeze breakout · 1h | buy | LABU | 20.71 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 16:10:05.000119+00:00 -> 2026-12-17 16:20:05.000119+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
