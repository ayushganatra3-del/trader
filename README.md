# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T15:30:05.000132+00:00 · 90345 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.26 (-24.73%)

Closed trades 306, win rate 37.6%, fees £7.93, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 15.19 | +0.17 |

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

Today: 15558 decisions in 2412 calls, $0.2075 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T15:30 | 1 / 12 / 17 | cash |  |
| Breezy | 2026-12-09T15:30 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-09T15:30 | 3 / 24 / 3 | COIN 54% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.54 | +2.90% | 12 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Stochastic reversion | AMZN | 2.10 | +1.05% | 11 |
| MFI reversion | TSLA | 2.09 | +3.09% | 6 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 118.16 | 18.16 | 32 | 59.4 | 19.60 | 2.97 | -8.36 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.76 | 15.77 | 0 | — | 13.37 | 4.18 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.57 | 4.57 | 0 | — | 4.07 | 0.98 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.74 | 1.74 | 261 | 31.8 | 10.22 | 3.15 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.61 | -1.39 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 97.11 | -2.89 | 75 | 49.3 | 5.04 | 0.98 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 11 | Hold SPY | benchmark | 95.66 | -4.34 | 0 | — | -6.58 | -1.57 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.35 | -4.28 | -6.34 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.12 | -4.88 | 199 | 32.7 | -3.51 | -3.30 | -5.57 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.82 | -5.18 | 51 | 25.5 | -5.67 | -0.65 | -20.57 | 43 |
| 15 | Agent (rotation) | meta | 91.99 | -8.01 | 311 | 34.4 | -1.65 | -0.36 | -7.23 | 232 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.94 | -8.06 | 0 | — | -10.29 | -2.10 | -16.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Opening range 30m | breakout | 87.77 | -12.23 | 565 | 35.8 | -0.78 | -0.15 | -10.11 | 501 |
| 19 | Trend pullback · 1h | trend | 87.50 | -12.50 | 128 | 22.7 | -4.25 | -3.35 | -6.72 | 21 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.16 | -4.28 | -18.21 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.48 | -17.52 | 93 | 21.5 | -12.82 | -4.61 | -14.81 | 58 |
| 23 | Daily: Bullish score | daily | 80.30 | -19.70 | 25 | 20.0 | -15.68 | -3.82 | -17.73 | 19 |
| 24 | Agent (aggressive) | meta | 79.09 | -20.91 | 142 | 38.0 | -8.73 | -2.24 | -13.17 | 94 |
| 25 | Opening range 15m | breakout | 78.16 | -21.84 | 741 | 33.3 | -12.68 | -3.31 | -17.29 | 670 |
| 26 | Max aggression: 5-day momentum | meta | 77.73 | -22.27 | 31 | 38.7 | -51.57 | -2.11 | -67.33 | 22 |
| 27 | VWAP reversion · 1h | reversion | 76.46 | -23.54 | 210 | 40.0 | -22.62 | -4.05 | -25.67 | 147 |
| 28 | Agent | meta | 75.26 | -24.73 | 306 | 37.6 | -22.06 | -4.71 | -23.70 | 208 |
| 29 | Parabolic SAR · 1h | trend | 74.37 | -25.63 | 264 | 29.5 | -25.20 | -5.02 | -28.55 | 198 |
| 30 | Volume breakout · 1h | breakout | 74.02 | -25.98 | 230 | 34.3 | -19.53 | -8.88 | -20.03 | 62 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 73.52 | -26.48 | 3 | 0.0 | -17.31 | -1.85 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.81 | -27.19 | 275 | 39.6 | -16.72 | -6.77 | -17.95 | 71 |
| 33 | ADX DI cross · 1h | trend | 71.96 | -28.04 | 313 | 22.0 | -37.47 | -6.33 | -39.67 | 304 |
| 34 | Max aggression: 1-day momentum | meta | 71.95 | -28.05 | 40 | 27.5 | -55.53 | -3.33 | -63.11 | 35 |
| 35 | Ichimoku · 1h | trend | 71.50 | -28.50 | 134 | 15.7 | -25.42 | -6.23 | -26.43 | 103 |
| 36 | Keltner breakout · 1h | breakout | 71.27 | -28.73 | 171 | 25.1 | -28.18 | -6.40 | -28.79 | 150 |
| 37 | Donchian 55/20 · 1h | breakout | 70.80 | -29.20 | 112 | 13.4 | -31.68 | -7.57 | -32.81 | 83 |
| 38 | Daily: Momentum burst | daily | 67.59 | -32.41 | 36 | 16.7 | -33.52 | -4.47 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 67.05 | -32.95 | 255 | 21.6 | -35.15 | -5.91 | -36.98 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 65.62 | -34.38 | 247 | 25.5 | -31.83 | -7.72 | -33.46 | 198 |
| 41 | Hold BTC | benchmark | 64.10 | -35.90 | 6 | 0.0 | -37.81 | -4.17 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 63.33 | -36.67 | 231 | 22.1 | -30.62 | -7.01 | -32.90 | 190 |
| 43 | RSI momentum · 1h | momentum | 62.73 | -37.27 | 233 | 17.6 | -39.07 | -7.78 | -39.70 | 191 |
| 44 | Donchian 20/10 · 1h | breakout | 62.35 | -37.65 | 218 | 19.7 | -36.29 | -7.05 | -37.70 | 189 |
| 45 | EMA 20/50 cross · 1h | trend | 61.97 | -38.02 | 161 | 8.7 | -33.64 | -8.82 | -35.40 | 118 |
| 46 | Stochastic reversion · 1h | reversion | 61.97 | -38.03 | 507 | 37.7 | -40.75 | -4.28 | -44.43 | 432 |
| 47 | Heikin-Ashi · 1h | trend | 61.57 | -38.43 | 664 | 24.7 | -41.63 | -6.88 | -45.30 | 610 |
| 48 | OBV trend · 1h | momentum | 61.01 | -38.99 | 396 | 19.4 | -38.61 | -8.67 | -40.40 | 208 |
| 49 | Triple EMA stack · 1h | trend | 59.82 | -40.18 | 208 | 14.4 | -37.38 | -8.59 | -38.76 | 152 |
| 50 | ROC + volume · 1h | momentum | 59.82 | -40.18 | 533 | 28.0 | -34.84 | -6.13 | -35.92 | 318 |
| 51 | EMA 9/21 cross · 1h | trend | 57.80 | -42.20 | 358 | 14.0 | -38.87 | -7.76 | -40.10 | 290 |
| 52 | MACD cross · 1h | trend | 55.77 | -44.23 | 572 | 22.2 | -50.84 | -7.95 | -56.10 | 504 |
| 53 | MFI reversion · 1h | reversion | 54.63 | -45.37 | 647 | 32.5 | -39.46 | -5.56 | -44.67 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.06 | -9.00 | -58.53 | 681 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.47 | -8.96 | -58.95 | 588 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -36.53 | -98.98 | 5362 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.32 | -27.30 | -83.01 | 1368 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.88 | -37.94 | -93.13 | 2321 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.37 | -24.91 | -90.88 | 1848 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.98 | -28.51 | -89.40 | 2179 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.81 | -24.38 | -86.08 | 1824 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.80 | -41.58 | -97.87 | 3330 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -41.22 | -95.99 | 3239 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.05 | -31.47 | -92.26 | 2141 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.58 | -27.70 | -78.99 | 1506 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -53.67 | -99.72 | 6182 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.34 | -31.48 | -92.54 | 2464 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.69 | -35.08 | -93.69 | 2981 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -57.23 | -99.77 | 5878 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.34 | -37.43 | -92.38 | 2140 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.56 | -18.09 | -50.17 | 661 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.41 | -22.43 | -80.89 | 1745 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.75 | -10.91 | -60.57 | 1154 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.70 | -47.03 | -96.74 | 3086 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -29.48 | -3.17 | -40.22 | 198 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.45 | -6.69 | -51.07 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -52.43 | -99.18 | 5058 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.24 | -20.77 | -70.03 | 1206 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.73 | -37.62 | -93.86 | 2632 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.83 | -3.96 | -47.33 | 261 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.32 | -4.66 | -44.43 | 444 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.26 | -28.49 | -82.44 | 1605 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -58.42 | -99.75 | 6376 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.57 | -28.83 | -92.57 | 2467 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.14 | -20.60 | -85.27 | 2011 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.63 | -28.35 | -91.66 | 2110 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.30 | -46.82 | -98.31 | 3974 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.04 | -39.92 | -90.25 | 2179 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.06 | -27.10 | -66.57 | 771 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.78 | -18.05 | -67.83 | 1111 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.65 | -16.25 | -86.37 | 1798 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.17 | -46.59 | -98.17 | 4351 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -87.04 | -99.91 | 8032 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.39 | -4.94 | -47.39 | 289 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T15:30 | Agent (rotation) | sell | TQQQ | 30.60 | -0.18 | selected signal exited |
| 2026-12-09T15:30 | Agent (rotation) | sell | QQQ | 2.79 | -0.02 | selected signal exited |
| 2026-12-09T15:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | TQQQ | 106.78 | -0.63 | target is flat |
| 2026-12-09T15:30 | Stochastic reversion · 1h | buy | TQQQ | 3.13 | — | rebalance up |
| 2026-12-09T15:30 | Stochastic reversion · 1h | buy | TNA | 4.84 | — | rebalance up |
| 2026-12-09T15:30 | Stochastic reversion · 1h | buy | SPY | 4.82 | — | rebalance up |
| 2026-12-09T15:30 | Stochastic reversion · 1h | buy | QQQ | 5.14 | — | rebalance up |
| 2026-12-09T15:30 | Stochastic reversion · 1h | buy | IWM | 3.34 | — | rebalance up |
| 2026-12-09T15:30 | Stochastic reversion · 1h | sell | SOXL | 3.94 | 0.16 | exit signal |
| 2026-12-09T15:30 | Stochastic reversion · 1h | sell | MSTR | 6.01 | 0.54 | exit signal |
| 2026-12-09T15:30 | Stochastic reversion · 1h | sell | ETHU | 4.00 | 0.24 | exit signal |
| 2026-12-09T15:30 | Stochastic reversion · 1h | sell | BITX | 4.03 | 0.46 | exit signal |
| 2026-12-09T15:30 | Stochastic reversion · 1h | sell | AMD | 3.78 | 0.02 | exit signal |
| 2026-12-09T15:30 | VWAP reversion · 1h | sell | LABU | 19.84 | 0.96 | exit signal |
| 2026-12-09T15:30 | Connors RSI(2) · 1h | sell | LABU | 19.00 | 0.97 | exit signal |
| 2026-12-09T15:30 | Volume breakout · 1h | buy | MSTR | 11.17 | — | entry signal |
| 2026-12-09T15:30 | Volume breakout · 1h | buy | COIN | 14.81 | — | entry signal |
| 2026-12-09T15:30 | Volume breakout · 1h | sell | ETH-USD | 3.71 | -0.02 | rebalance down |
| 2026-12-09T15:30 | Volume breakout · 1h | sell | BTC-USD | 3.72 | -0.01 | rebalance down |
| 2026-12-09T15:30 | Keltner breakout · 1h | buy | COIN | 8.75 | — | entry signal |
| 2026-12-09T15:30 | Keltner breakout · 1h | sell | ETH-USD | 4.48 | 0.12 | rebalance down |
| 2026-12-09T15:30 | Keltner breakout · 1h | sell | BTC-USD | 4.28 | 0.06 | rebalance down |
| 2026-12-09T15:30 | Bollinger breakout · 1h | buy | BITX | 1.70 | — | entry signal |
| 2026-12-09T15:30 | Donchian 20/10 · 1h | buy | COIN | 6.24 | — | entry signal |
| 2026-12-09T15:30 | OBV trend · 1h | buy | LABU | 3.19 | — | entry signal |
| 2026-12-09T15:30 | RSI momentum · 1h | buy | COIN | 5.70 | — | entry signal |
| 2026-12-09T15:30 | RSI momentum · 1h | sell | MSFT | 5.61 | -0.14 | stop-loss |
| 2026-12-09T15:30 | ROC + volume · 1h | buy | TQQQ | 3.27 | — | entry signal |
| 2026-12-09T15:30 | ROC + volume · 1h | buy | TECL | 3.33 | — | entry signal |
| 2026-12-09T15:30 | ROC + volume · 1h | buy | SOXL | 3.33 | — | entry signal |
| 2026-12-09T15:30 | ROC + volume · 1h | buy | QQQ | 3.33 | — | entry signal |
| 2026-12-09T15:30 | ROC + volume · 1h | buy | MSTR | 3.33 | — | entry signal |
| 2026-12-09T15:30 | ROC + volume · 1h | buy | ETHU | 3.33 | — | entry signal |
| 2026-12-09T15:30 | ROC + volume · 1h | buy | COIN | 3.33 | — | entry signal |
| 2026-12-09T15:30 | ROC + volume · 1h | buy | BITX | 3.33 | — | entry signal |
| 2026-12-09T15:30 | ROC + volume · 1h | buy | AMZN | 3.33 | — | entry signal |
| 2026-12-09T15:30 | ROC + volume · 1h | buy | AMD | 3.33 | — | entry signal |
| 2026-12-09T15:30 | ROC + volume · 1h | sell | XRP-USD | 4.12 | -0.03 | rebalance down |
| 2026-12-09T15:30 | ROC + volume · 1h | sell | SOL-USD | 3.39 | 0.09 | rebalance down |
| 2026-12-09T15:30 | ROC + volume · 1h | sell | PLTR | 4.12 | -0.03 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 15:30:05.000132+00:00 -> 2026-12-09 15:40:05.000132+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
