# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T18:00:05.000154+00:00 · 90476 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.21 (-24.79%)

Closed trades 310, win rate 37.4%, fees £7.99, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.10 | +0.07 |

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

Today: 27279 decisions in 2805 calls, $0.3445 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T18:00 | 2 / 12 / 16 | cash |  |
| Breezy | 2026-12-09T18:00 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-09T18:00 | 5 / 20 / 5 | COIN 70% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 116.92 | 16.92 | 32 | 59.4 | 17.41 | 2.67 | -9.19 | 28 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.33 | 15.33 | 0 | — | 11.67 | 4.01 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.40 | 4.40 | 0 | — | 3.63 | 0.92 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.76 | 2.84 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.63 | -1.37 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.70 | -3.30 | 75 | 49.3 | 4.49 | 0.90 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 11 | Hold SPY | benchmark | 95.35 | -4.65 | 0 | — | -6.57 | -1.66 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.32 | -4.28 | -6.05 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 94.57 | -5.43 | 201 | 33.3 | -4.20 | -4.81 | -5.57 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.82 | -6.18 | 51 | 25.5 | -6.68 | -0.81 | -20.99 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.50 | -8.50 | 0 | — | -10.76 | -2.21 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 91.42 | -8.58 | 320 | 33.4 | -2.39 | -0.57 | -7.92 | 236 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.33 | -12.67 | 129 | 22.5 | -4.30 | -3.39 | -6.72 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.37 | -4.28 | -17.31 | 1 |
| 20 | Opening range 30m | breakout | 86.45 | -13.55 | 574 | 35.2 | -2.51 | -0.66 | -10.11 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.41 | -18.59 | 95 | 21.1 | -14.99 | -5.34 | -15.78 | 60 |
| 23 | Daily: Bullish score | daily | 80.04 | -19.96 | 25 | 20.0 | -14.00 | -3.90 | -17.94 | 19 |
| 24 | Agent (aggressive) | meta | 79.29 | -20.71 | 143 | 38.5 | -8.51 | -2.17 | -13.17 | 94 |
| 25 | Opening range 15m | breakout | 77.00 | -23.00 | 748 | 33.0 | -13.83 | -3.64 | -17.29 | 670 |
| 26 | VWAP reversion · 1h | reversion | 76.46 | -23.54 | 210 | 40.0 | -22.32 | -3.98 | -25.38 | 147 |
| 27 | Max aggression: 5-day momentum | meta | 75.38 | -24.62 | 31 | 38.7 | -53.05 | -2.23 | -67.33 | 22 |
| 28 | Agent | meta | 75.21 | -24.79 | 310 | 37.4 | -22.60 | -4.79 | -24.37 | 208 |
| 29 | Parabolic SAR · 1h | trend | 73.62 | -26.38 | 265 | 29.4 | -27.79 | -5.84 | -30.01 | 196 |
| 30 | Volume breakout · 1h | breakout | 72.81 | -27.19 | 231 | 34.2 | -19.45 | -8.53 | -20.16 | 58 |
| 31 | Connors RSI(2) · 1h | reversion | 72.78 | -27.22 | 276 | 39.5 | -16.83 | -6.84 | -18.01 | 71 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 72.64 | -27.36 | 3 | 0.0 | -17.81 | -2.01 | -30.17 | 1 |
| 33 | Max aggression: 1-day momentum | meta | 72.30 | -27.70 | 40 | 27.5 | -55.33 | -3.30 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 71.28 | -28.72 | 319 | 21.6 | -38.74 | -6.67 | -39.83 | 304 |
| 35 | Ichimoku · 1h | trend | 70.55 | -29.45 | 136 | 15.4 | -26.45 | -6.57 | -26.61 | 103 |
| 36 | Donchian 55/20 · 1h | breakout | 69.98 | -30.02 | 113 | 13.3 | -32.48 | -7.94 | -32.85 | 82 |
| 37 | Keltner breakout · 1h | breakout | 69.97 | -30.02 | 175 | 25.1 | -28.99 | -6.61 | -29.25 | 145 |
| 38 | Daily: Momentum burst | daily | 67.76 | -32.24 | 36 | 16.7 | -33.28 | -4.44 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.55 | -33.45 | 255 | 21.6 | -36.84 | -6.25 | -37.99 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 64.93 | -35.07 | 251 | 25.1 | -32.31 | -7.96 | -33.42 | 196 |
| 41 | Hold BTC | benchmark | 64.31 | -35.70 | 6 | 0.0 | -37.91 | -4.13 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.41 | -37.59 | 231 | 22.1 | -31.81 | -7.33 | -33.00 | 190 |
| 43 | RSI momentum · 1h | momentum | 62.15 | -37.84 | 233 | 17.6 | -40.04 | -8.03 | -40.20 | 193 |
| 44 | Donchian 20/10 · 1h | breakout | 61.59 | -38.41 | 219 | 19.6 | -35.56 | -6.88 | -36.32 | 183 |
| 45 | Stochastic reversion · 1h | reversion | 61.50 | -38.50 | 507 | 37.7 | -38.55 | -3.95 | -41.97 | 430 |
| 46 | EMA 20/50 cross · 1h | trend | 61.42 | -38.58 | 161 | 8.7 | -33.42 | -8.03 | -34.46 | 118 |
| 47 | Heikin-Ashi · 1h | trend | 60.83 | -39.17 | 672 | 24.7 | -41.92 | -7.06 | -44.89 | 611 |
| 48 | OBV trend · 1h | momentum | 60.48 | -39.52 | 398 | 19.3 | -38.83 | -8.90 | -39.94 | 209 |
| 49 | Triple EMA stack · 1h | trend | 59.31 | -40.69 | 208 | 14.4 | -39.05 | -9.29 | -39.78 | 156 |
| 50 | ROC + volume · 1h | momentum | 59.20 | -40.80 | 537 | 27.7 | -35.26 | -6.22 | -35.69 | 313 |
| 51 | EMA 9/21 cross · 1h | trend | 57.41 | -42.59 | 358 | 14.0 | -39.50 | -7.94 | -40.23 | 290 |
| 52 | MACD cross · 1h | trend | 55.43 | -44.57 | 573 | 22.2 | -52.01 | -8.33 | -56.60 | 505 |
| 53 | MFI reversion · 1h | reversion | 54.58 | -45.42 | 650 | 32.8 | -39.74 | -5.62 | -44.55 | 182 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.10 | -9.18 | -58.19 | 677 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.45 | -8.96 | -58.53 | 585 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.96 | -36.93 | -98.98 | 5381 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.79 | -28.73 | -83.25 | 1363 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.06 | -39.38 | -93.20 | 2332 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.50 | -25.51 | -90.84 | 1841 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.66 | -29.63 | -89.81 | 2185 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.05 | -24.93 | -86.06 | 1826 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -41.93 | -97.85 | 3312 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.99 | -42.12 | -95.99 | 3244 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.39 | -32.68 | -92.42 | 2161 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.03 | -28.28 | -79.19 | 1504 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -54.72 | -99.73 | 6167 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.51 | -31.92 | -92.54 | 2452 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.74 | -35.15 | -93.74 | 3010 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.22 | -99.78 | 5883 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.26 | -37.38 | -92.27 | 2123 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.93 | -18.29 | -50.18 | 658 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.92 | -22.67 | -80.97 | 1745 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.08 | -11.17 | -60.34 | 1148 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.74 | -47.78 | -96.74 | 3079 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -24.92 | -2.78 | -35.93 | 192 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.25 | -7.01 | -51.29 | 494 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -53.95 | -99.19 | 5066 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.54 | -20.96 | -69.87 | 1200 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.84 | -37.94 | -93.86 | 2623 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.45 | -4.10 | -47.33 | 261 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.10 | -4.56 | -43.03 | 438 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.46 | -28.50 | -82.46 | 1598 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -59.78 | -99.75 | 6367 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.62 | -28.98 | -92.62 | 2474 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.38 | -20.84 | -85.39 | 1993 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.74 | -29.06 | -91.74 | 2110 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -47.55 | -98.32 | 3972 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.14 | -41.16 | -90.15 | 2170 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.41 | -27.42 | -66.43 | 775 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.92 | -19.44 | -68.26 | 1104 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.61 | -16.24 | -86.37 | 1781 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.20 | -47.41 | -98.20 | 4351 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -89.15 | -99.91 | 8014 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.74 | -5.23 | -48.22 | 282 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T18:00 | ROC + volume · 1h | buy | DOGE-USD | 3.70 | — | entry signal |
| 2026-12-09T18:00 | Heikin-Ashi · 1h | buy | SOXL | 3.10 | — | rebalance up |
| 2026-12-09T18:00 | Heikin-Ashi · 1h | sell | SOL-USD | 3.78 | -0.07 | exit signal |
| 2026-12-09T18:00 | Heikin-Ashi · 1h | sell | ETH-USD | 3.41 | 0.02 | exit signal |
| 2026-12-09T18:00 | Ichimoku · 1h | buy | XRP-USD | 5.88 | — | rebalance up |
| 2026-12-09T18:00 | Ichimoku · 1h | buy | PLTR | 5.69 | — | rebalance up |
| 2026-12-09T18:00 | Ichimoku · 1h | buy | ETH-USD | 5.73 | — | rebalance up |
| 2026-12-09T18:00 | Ichimoku · 1h | buy | AMZN | 5.91 | — | rebalance up |
| 2026-12-09T18:00 | Ichimoku · 1h | sell | DOGE-USD | 11.64 | -0.18 | exit signal |
| 2026-12-09T18:00 | Parabolic SAR · 1h | buy | XRP-USD | 1.59 | — | rebalance up |
| 2026-12-09T18:00 | Parabolic SAR · 1h | buy | SOL-USD | 10.53 | — | entry |
| 2026-12-09T18:00 | Parabolic SAR · 1h | sell | DOGE-USD | 12.12 | -0.00 | exit signal |
| 2026-12-09T18:00 | Opening range 15m | buy | SOXL | 4.24 | — | rebalance up |
| 2026-12-09T18:00 | Opening range 15m | buy | PLTR | 5.04 | — | rebalance up |
| 2026-12-09T18:00 | Opening range 15m | buy | MSTR | 5.06 | — | rebalance up |
| 2026-12-09T18:00 | Opening range 15m | buy | COIN | 5.17 | — | rebalance up |
| 2026-12-09T18:00 | Opening range 15m | buy | BITX | 4.93 | — | rebalance up |
| 2026-12-09T18:00 | Opening range 15m | sell | TECL | 10.95 | -0.18 | stop-loss |
| 2026-12-09T17:35 | Keltner breakout · 1h | buy | BTC-USD | 3.49 | — | rebalance up |
| 2026-12-09T17:35 | Keltner breakout · 1h | sell | ETH-USD | 17.39 | -0.03 | stop-loss |
| 2026-12-09T17:35 | Bollinger breakout · 1h | sell | ETH-USD | 8.13 | -0.00 | stop-loss |
| 2026-12-09T17:35 | Gap and go | sell | MSTR | 25.06 | -0.29 | stop-loss |
| 2026-12-09T17:35 | Gap and go | sell | BITX | 25.23 | 0.25 | stop-loss |
| 2026-12-09T17:30 | Connors RSI(2) · 1h | sell | SQQQ | 17.67 | -0.42 | exit signal |
| 2026-12-09T17:30 | Heikin-Ashi · 1h | buy | SOXL | 1.59 | — | entry signal |
| 2026-12-09T17:30 | Heikin-Ashi · 1h | buy | NVDA | 4.06 | — | entry signal |
| 2026-12-09T17:30 | Heikin-Ashi · 1h | buy | AMD | 4.06 | — | entry signal |
| 2026-12-09T17:30 | Heikin-Ashi · 1h | sell | TNA | 4.05 | -0.05 | exit signal |
| 2026-12-09T17:30 | Heikin-Ashi · 1h | sell | SPY | 1.84 | 0.00 | exit signal |
| 2026-12-09T17:30 | Heikin-Ashi · 1h | sell | IWM | 3.83 | -0.02 | exit signal |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | QQQ | 3.77 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | PLTR | 3.75 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | MSTR | 3.80 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | META | 3.84 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | ETHU | 3.93 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | COIN | 3.91 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | BITX | 3.77 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | buy | AAPL | 3.77 | — | rebalance up |
| 2026-12-09T17:30 | ADX DI cross · 1h | sell | TQQQ | 5.08 | -0.04 | exit signal |
| 2026-12-09T17:30 | ADX DI cross · 1h | sell | TNA | 5.06 | -0.08 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 18:00:05.000154+00:00 -> 2026-12-09 18:10:05.000154+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
