# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T16:04:05.000115+00:00 · 82974 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.67 (-23.33%)

Closed trades 276, win rate 37.0%, fees £7.39, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.25 | +0.04 |
| LABU | 15.13 | -0.28 |
| TNA | 30.73 | +0.23 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-03 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, ET 12%, BH 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-02)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.38 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, PLTR 6.4, AMZN 6.2, LABU 5.3, IWM 4.0, META 3.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 18006 decisions in 2448 calls, $0.2359 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T16:04 | 8 / 20 / 3 | AMD 19%, SOXL 15%, COIN 14%, TECL 14% |  |
| Breezy | 2026-12-03T16:04 | 0 / 28 / 3 | cash |  |
| Boozy | 2026-12-03T16:04 | 10 / 20 / 1 | COIN 82% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.76 | +1.70% | 11 |
| CCI reversion | TNA | 3.50 | +7.76% | 12 |
| Stochastic reversion | LABU | 3.33 | +13.59% | 8 |
| Triple EMA stack | LABU | 3.27 | +11.89% | 9 |
| Williams %R | TNA | 3.13 | +6.80% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 121.36 | 21.36 | 29 | 62.1 | 26.63 | 3.91 | -7.40 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.09 | 15.09 | 0 | — | 13.34 | 4.35 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.61 | 0.79 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 105.07 | 5.07 | 70 | 45.7 | 11.87 | 1.82 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.95 | 2.95 | 0 | — | 3.58 | 0.94 | -6.60 | 0 |
| 6 | Gap and go | momentum | 100.48 | 0.48 | 254 | 31.9 | 5.83 | 1.91 | -4.78 | 210 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.30 | 0.30 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 99.04 | -0.96 | 269 | 33.8 | 6.05 | 1.99 | -4.98 | 199 |
| 11 | Hold SPY | benchmark | 97.78 | -2.22 | 0 | — | -4.33 | -1.02 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.27 | -2.73 | 47 | 25.5 | -4.21 | -0.43 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.72 | -3.29 | 29 | 27.6 | -1.56 | -1.08 | -6.05 | 24 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 95.21 | -4.79 | 189 | 32.8 | -1.94 | -2.01 | -4.79 | 51 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.88 | -3.95 | -7.38 | 1 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.04 | -5.96 | 0 | — | -8.55 | -1.78 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.85 | -8.15 | 29 | 41.4 | -36.21 | -1.14 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 91.03 | -8.97 | 528 | 36.4 | -0.59 | -0.08 | -10.44 | 539 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.79 | -10.91 | 21 |
| 20 | Trend pullback · 1h | trend | 88.59 | -11.41 | 126 | 23.0 | -4.57 | -3.58 | -5.93 | 21 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.03 | -3.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 84.00 | -16.00 | 22 | 18.2 | -16.19 | -3.47 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.73 | -1.03 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.22 | -3.40 | -20.11 | 147 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.16 | -6.16 | -17.13 | 62 |
| 26 | Opening range 15m | breakout | 80.95 | -19.05 | 696 | 33.2 | -12.24 | -3.19 | -19.39 | 698 |
| 27 | Parabolic SAR · 1h | trend | 80.06 | -19.94 | 242 | 31.4 | -24.58 | -5.73 | -27.97 | 182 |
| 28 | Max aggression: 1-day momentum | meta | 78.99 | -21.01 | 37 | 29.7 | -47.41 | -2.58 | -63.62 | 36 |
| 29 | Agent (aggressive) | meta | 78.75 | -21.25 | 126 | 35.7 | -7.58 | -1.85 | -12.04 | 91 |
| 30 | Volume breakout · 1h | breakout | 77.76 | -22.24 | 210 | 33.8 | -19.49 | -8.65 | -20.42 | 62 |
| 31 | Agent | meta | 76.67 | -23.33 | 276 | 37.0 | -23.05 | -4.94 | -25.81 | 207 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 76.62 | -23.38 | 3 | 0.0 | -16.19 | -1.73 | -33.66 | 1 |
| 33 | Keltner breakout · 1h | breakout | 76.11 | -23.89 | 158 | 24.1 | -22.21 | -5.50 | -24.58 | 146 |
| 34 | Connors RSI(2) · 1h | reversion | 74.69 | -25.31 | 264 | 39.0 | -15.27 | -6.83 | -15.69 | 67 |
| 35 | ADX DI cross · 1h | trend | 74.66 | -25.34 | 287 | 21.6 | -34.43 | -6.11 | -38.06 | 280 |
| 36 | Donchian 55/20 · 1h | breakout | 74.59 | -25.41 | 101 | 11.9 | -25.95 | -6.69 | -27.20 | 75 |
| 37 | Daily: Momentum burst | daily | 74.35 | -25.65 | 32 | 18.8 | -28.26 | -3.70 | -35.32 | 27 |
| 38 | Ichimoku · 1h | trend | 73.75 | -26.25 | 127 | 15.0 | -25.55 | -6.32 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 69.81 | -30.19 | 235 | 19.1 | -33.68 | -6.10 | -37.05 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 67.49 | -32.51 | 232 | 24.1 | -32.01 | -8.41 | -33.18 | 194 |
| 41 | OBV trend · 1h | momentum | 67.15 | -32.85 | 354 | 19.2 | -36.52 | -9.07 | -38.24 | 211 |
| 42 | RSI momentum · 1h | momentum | 66.41 | -33.59 | 214 | 15.4 | -39.13 | -8.28 | -40.84 | 188 |
| 43 | Stochastic reversion · 1h | reversion | 65.23 | -34.77 | 452 | 38.9 | -36.43 | -3.92 | -42.64 | 428 |
| 44 | Donchian 20/10 · 1h | breakout | 64.65 | -35.35 | 201 | 17.4 | -34.74 | -7.30 | -39.41 | 188 |
| 45 | Triple EMA stack · 1h | trend | 64.64 | -35.36 | 187 | 14.4 | -36.46 | -8.75 | -38.15 | 153 |
| 46 | ROC + volume · 1h | momentum | 64.57 | -35.43 | 510 | 27.8 | -33.10 | -6.01 | -36.75 | 316 |
| 47 | EMA 20/50 cross · 1h | trend | 64.51 | -35.49 | 145 | 9.7 | -34.70 | -9.64 | -35.76 | 117 |
| 48 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -36.08 | -6.08 | -41.40 | 1 |
| 49 | MACD zero-line · 1h ⏸ | trend | 62.82 | -37.18 | 222 | 20.7 | -34.51 | -8.38 | -36.19 | 190 |
| 50 | Heikin-Ashi · 1h | trend | 62.02 | -37.98 | 622 | 24.3 | -43.22 | -7.98 | -44.88 | 607 |
| 51 | EMA 9/21 cross · 1h | trend | 61.55 | -38.45 | 331 | 12.4 | -40.87 | -8.47 | -45.43 | 298 |
| 52 | MFI reversion · 1h | reversion | 59.25 | -40.75 | 584 | 32.4 | -38.15 | -5.48 | -39.09 | 194 |
| 53 | MACD cross · 1h | trend | 57.07 | -42.93 | 535 | 22.4 | -51.89 | -9.42 | -53.82 | 492 |
| 54 | Agent (ML meta-label) | meta | 55.10 | -44.90 | 2139 | 25.9 | -25.96 | -3.08 | -30.17 | 253 |
| 55 | CCI reversion · 1h | reversion | 54.57 | -45.42 | 502 | 39.2 | -48.34 | -7.55 | -53.01 | 496 |
| 56 | VWAP momentum · 1h | momentum | 52.03 | -47.98 | 1210 | 22.6 | -57.98 | -11.60 | -59.20 | 1165 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.29 | -8.99 | -56.91 | 697 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.69 | -9.26 | -57.73 | 581 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -39.86 | -98.91 | 5361 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.06 | -29.78 | -82.38 | 1375 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.03 | -39.04 | -93.19 | 2344 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.30 | -27.53 | -89.74 | 1863 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.65 | -28.92 | -89.05 | 2185 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.08 | -23.76 | -86.17 | 1834 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.80 | -42.08 | -97.89 | 3323 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.96 | -41.79 | -96.01 | 3270 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.30 | -32.80 | -92.35 | 2138 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.64 | -28.11 | -79.03 | 1520 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -58.48 | -99.72 | 6165 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.73 | -30.84 | -92.06 | 2442 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.56 | -33.60 | -93.56 | 3024 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.19 | -99.79 | 5939 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.39 | -38.81 | -92.56 | 2168 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.87 | -18.16 | -48.87 | 657 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.51 | -19.99 | -76.30 | 1594 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.93 | -45.72 | -96.96 | 3162 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.11 | -60.51 | -99.13 | 5049 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.39 | -21.43 | -67.64 | 1180 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.66 | -38.33 | -93.84 | 2627 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.81 | -4.66 | -43.88 | 440 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.94 | -5.08 | -49.06 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.74 | -27.28 | -81.09 | 1602 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -70.11 | -99.74 | 6350 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.81 | -31.98 | -92.02 | 2482 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -84.81 | -20.44 | -85.21 | 2004 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.09 | -33.76 | -92.35 | 2127 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.22 | -49.58 | -98.29 | 3983 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.05 | -40.63 | -89.43 | 2152 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.54 | -26.64 | -65.54 | 754 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.72 | -21.31 | -69.77 | 1139 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.92 | -19.66 | -86.51 | 1814 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.12 | -51.64 | -98.18 | 4326 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -90.27 | -99.92 | 8109 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.00 | -5.85 | -52.13 | 299 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T16:00 | Agent (rotation) | buy | MSTR | 2.20 | — | entry |
| 2026-12-03T16:00 | Agent (rotation) | buy | COIN | 2.20 | — | entry |
| 2026-12-03T16:00 | Agent (ML meta-label) | buy | DOGE-USD | 2.76 | — | rebalance up |
| 2026-12-03T16:00 | Agent (ML meta-label) | buy | BTC-USD | 13.80 | — | entry |
| 2026-12-03T16:00 | Agent (ML meta-label) | sell | ETH-USD | 13.76 | -0.03 | selected signal exited |
| 2026-12-03T16:00 | Heikin-Ashi · 1h | buy | SOL-USD | 15.54 | — | entry signal |
| 2026-12-03T16:00 | Heikin-Ashi · 1h | buy | ETH-USD | 15.54 | — | entry signal |
| 2026-12-03T16:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 15.54 | — | entry signal |
| 2026-12-03T16:00 | Supertrend · 1h | buy | ETH-USD | 3.49 | — | entry signal |
| 2026-12-03T16:00 | Supertrend · 1h | buy | DOGE-USD | 4.36 | — | entry signal |
| 2026-12-03T16:00 | MACD cross · 1h | buy | ETH-USD | 9.03 | — | entry signal |
| 2026-12-03T16:00 | MACD cross · 1h | buy | DOGE-USD | 11.43 | — | entry signal |
| 2026-12-03T16:00 | MACD cross · 1h | sell | LABU | 3.06 | 0.05 | rebalance down |
| 2026-12-03T16:00 | MACD cross · 1h | sell | AMD | 3.13 | 0.22 | rebalance down |
| 2026-12-03T16:00 | Opening range 15m | buy | COIN | 1.18 | — | entry signal |
| 2026-12-03T15:55 | Agent (rotation) | buy | NVDA | 2.53 | — | entry |
| 2026-12-03T15:55 | Agent (rotation) | buy | AMD | 2.53 | — | entry |
| 2026-12-03T15:55 | Agent (ML meta-label) | buy | SOL-USD | 2.76 | — | rebalance up |
| 2026-12-03T15:55 | Agent (ML meta-label) | buy | ETH-USD | 2.80 | — | rebalance up |
| 2026-12-03T15:55 | Agent (ML meta-label) | sell | SOXL | 8.36 | 0.10 | selected signal exited |
| 2026-12-03T15:55 | Opening range 15m | buy | TECL | 5.77 | — | entry |
| 2026-12-03T15:55 | Opening range 15m | buy | NVDA | 5.77 | — | entry signal |
| 2026-12-03T15:55 | Opening range 15m | buy | LABU | 5.77 | — | entry |
| 2026-12-03T15:55 | Opening range 15m | buy | ETHU | 5.77 | — | entry |
| 2026-12-03T15:55 | Opening range 15m | buy | BITX | 5.77 | — | entry |
| 2026-12-03T15:55 | Opening range 15m | sell | UPRO | 4.27 | 0.01 | rebalance down |
| 2026-12-03T15:55 | Opening range 15m | sell | TSLA | 4.30 | 0.02 | rebalance down |
| 2026-12-03T15:55 | Opening range 15m | sell | TQQQ | 4.36 | 0.04 | rebalance down |
| 2026-12-03T15:55 | Opening range 15m | sell | TNA | 4.28 | 0.02 | rebalance down |
| 2026-12-03T15:55 | Opening range 15m | sell | SPY | 4.26 | -0.00 | rebalance down |
| 2026-12-03T15:55 | Opening range 15m | sell | QQQ | 4.29 | 0.01 | rebalance down |
| 2026-12-03T15:55 | Opening range 15m | sell | IWM | 4.26 | 0.00 | rebalance down |
| 2026-12-03T15:50 | Agent (ML meta-label) | buy | SOXL | 8.27 | — | entry |
| 2026-12-03T15:50 | Agent (ML meta-label) | buy | ETH-USD | 10.99 | — | entry |
| 2026-12-03T15:50 | Agent (ML meta-label) | sell | SOL-USD | 2.77 | -0.02 | rebalance down |
| 2026-12-03T15:50 | Agent (ML meta-label) | sell | DOGE-USD | 2.74 | -0.02 | rebalance down |
| 2026-12-03T15:45 | Agent (ML meta-label) | sell | ETH-USD | 13.68 | -0.05 | selected signal exited |
| 2026-12-03T15:45 | Opening range 15m | buy | AMD | 4.04 | — | entry |
| 2026-12-03T15:45 | Opening range 15m | sell | SOXL | 4.04 | 0.08 | rebalance down |
| 2026-12-03T15:40 | Agent (ML meta-label) | buy | ETH-USD | 13.73 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 16:04:05.000115+00:00 -> 2026-12-03 16:14:05.000115+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
