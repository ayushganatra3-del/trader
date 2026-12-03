# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T17:03:05.000102+00:00 · 83023 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.93 (-23.07%)

Closed trades 279, win rate 37.3%, fees £7.42, max drawdown -26.28%.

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
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-02)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.38 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, PLTR 6.4, AMZN 6.2, LABU 5.3, IWM 4.0, META 3.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 22425 decisions in 2595 calls, $0.2875 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T17:03 | 4 / 18 / 8 | LABU 14% |  |
| Breezy | 2026-12-03T17:03 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-03T17:03 | 6 / 21 / 3 | ETHU 55% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 122.57 | 22.57 | 29 | 62.1 | 27.92 | 4.04 | -7.40 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.65 | 15.65 | 0 | — | 13.76 | 4.58 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.36 | 7.36 | 43 | 41.9 | 2.82 | 0.66 | -9.11 | 29 |
| 4 | Copy: Insider buying | copy | 105.13 | 5.13 | 70 | 45.7 | 12.21 | 1.86 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.11 | 3.11 | 0 | — | 3.45 | 0.98 | -6.60 | 0 |
| 6 | Gap and go | momentum | 100.88 | 0.88 | 254 | 31.9 | 6.25 | 2.02 | -4.78 | 210 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.37 | 0.37 | 0 | — | 1.65 | 0.48 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 99.39 | -0.61 | 269 | 33.8 | 6.05 | 1.98 | -4.98 | 202 |
| 11 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 98.24 | -1.76 | 47 | 25.5 | -3.24 | -0.27 | -20.12 | 43 |
| 12 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -3.96 | -0.94 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 96.72 | -3.29 | 29 | 27.6 | -1.56 | -1.08 | -6.05 | 24 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 95.60 | -4.40 | 189 | 32.8 | -1.55 | -1.60 | -4.79 | 51 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.79 | -3.95 | -7.38 | 1 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.23 | -5.77 | 0 | — | -8.55 | -1.73 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 93.26 | -6.74 | 29 | 41.4 | -35.22 | -1.06 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 91.41 | -8.59 | 528 | 36.4 | -0.21 | 0.03 | -10.44 | 543 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.79 | -10.91 | 21 |
| 20 | Trend pullback · 1h | trend | 88.77 | -11.23 | 126 | 23.0 | -4.37 | -3.41 | -5.93 | 21 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.81 | -3.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 84.43 | -15.57 | 22 | 18.2 | -15.59 | -3.35 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.65 | -1.03 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.22 | -3.40 | -20.11 | 147 |
| 25 | Opening range 15m | breakout | 81.35 | -18.65 | 696 | 33.2 | -11.93 | -3.08 | -19.39 | 701 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.75 | -5.95 | -16.81 | 61 |
| 27 | Parabolic SAR · 1h | trend | 80.77 | -19.23 | 242 | 31.4 | -23.77 | -5.47 | -27.72 | 184 |
| 28 | Max aggression: 1-day momentum | meta | 79.84 | -20.16 | 37 | 29.7 | -46.83 | -2.52 | -63.62 | 36 |
| 29 | Agent (aggressive) | meta | 79.08 | -20.93 | 128 | 36.7 | -8.27 | -2.09 | -12.71 | 90 |
| 30 | Volume breakout · 1h | breakout | 78.17 | -21.83 | 210 | 33.8 | -19.03 | -8.45 | -20.40 | 66 |
| 31 | Agent | meta | 76.93 | -23.07 | 279 | 37.3 | -22.71 | -4.83 | -25.63 | 210 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 76.82 | -23.18 | 3 | 0.0 | -15.86 | -1.70 | -33.66 | 1 |
| 33 | Keltner breakout · 1h | breakout | 76.70 | -23.30 | 158 | 24.1 | -21.16 | -5.18 | -24.19 | 147 |
| 34 | ADX DI cross · 1h | trend | 75.24 | -24.76 | 287 | 21.6 | -35.92 | -6.37 | -39.94 | 283 |
| 35 | Donchian 55/20 · 1h | breakout | 74.88 | -25.12 | 101 | 11.9 | -25.43 | -6.54 | -27.02 | 77 |
| 36 | Connors RSI(2) · 1h | reversion | 74.72 | -25.27 | 264 | 39.0 | -15.22 | -6.80 | -15.69 | 68 |
| 37 | Daily: Momentum burst | daily | 74.64 | -25.36 | 32 | 18.8 | -27.90 | -3.64 | -35.32 | 27 |
| 38 | Ichimoku · 1h | trend | 73.89 | -26.11 | 127 | 15.0 | -25.40 | -6.27 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 70.15 | -29.85 | 235 | 19.1 | -35.27 | -6.39 | -38.90 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 67.93 | -32.07 | 232 | 24.1 | -31.55 | -8.33 | -33.17 | 196 |
| 41 | OBV trend · 1h | momentum | 67.64 | -32.36 | 355 | 19.2 | -35.67 | -8.64 | -38.10 | 210 |
| 42 | RSI momentum · 1h | momentum | 66.83 | -33.17 | 214 | 15.4 | -37.62 | -7.85 | -39.82 | 189 |
| 43 | ROC + volume · 1h | momentum | 65.26 | -34.74 | 510 | 27.8 | -32.40 | -5.82 | -36.75 | 317 |
| 44 | Triple EMA stack · 1h | trend | 65.02 | -34.98 | 187 | 14.4 | -36.12 | -8.61 | -37.87 | 154 |
| 45 | Donchian 20/10 · 1h | breakout | 64.98 | -35.02 | 201 | 17.4 | -34.54 | -7.23 | -39.79 | 189 |
| 46 | Stochastic reversion · 1h | reversion | 64.86 | -35.13 | 452 | 38.9 | -36.58 | -3.92 | -42.38 | 429 |
| 47 | EMA 20/50 cross · 1h | trend | 64.85 | -35.15 | 145 | 9.7 | -33.82 | -9.21 | -35.06 | 116 |
| 48 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -36.57 | -6.08 | -41.40 | 1 |
| 49 | MACD zero-line · 1h ⏸ | trend | 62.82 | -37.18 | 222 | 20.7 | -34.07 | -8.34 | -35.63 | 188 |
| 50 | Heikin-Ashi · 1h | trend | 61.98 | -38.02 | 622 | 24.3 | -43.02 | -7.94 | -44.66 | 601 |
| 51 | EMA 9/21 cross · 1h | trend | 61.93 | -38.08 | 331 | 12.4 | -40.52 | -8.43 | -45.23 | 297 |
| 52 | MFI reversion · 1h | reversion | 58.91 | -41.09 | 584 | 32.4 | -38.45 | -5.49 | -39.04 | 197 |
| 53 | MACD cross · 1h | trend | 57.08 | -42.92 | 535 | 22.4 | -52.31 | -9.61 | -54.30 | 491 |
| 54 | CCI reversion · 1h | reversion | 54.24 | -45.76 | 503 | 39.2 | -47.79 | -7.53 | -52.26 | 496 |
| 55 | Agent (ML meta-label) | meta | 54.09 | -45.91 | 2154 | 25.8 | -27.25 | -3.39 | -29.22 | 249 |
| 56 | VWAP momentum · 1h | momentum | 52.33 | -47.67 | 1211 | 22.7 | -57.91 | -11.62 | -59.28 | 1154 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.16 | -9.01 | -57.81 | 691 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.73 | -9.26 | -57.48 | 584 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -39.81 | -98.92 | 5368 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.99 | -29.72 | -82.32 | 1366 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.06 | -38.97 | -93.22 | 2341 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.29 | -27.44 | -89.75 | 1866 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.72 | -28.80 | -89.13 | 2189 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.99 | -23.58 | -86.13 | 1835 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.80 | -42.07 | -97.89 | 3333 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -41.44 | -96.00 | 3270 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.05 | -32.29 | -92.14 | 2127 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.35 | -27.19 | -78.96 | 1514 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -58.40 | -99.72 | 6156 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.70 | -30.66 | -92.05 | 2444 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.55 | -33.63 | -93.55 | 3022 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.19 | -99.79 | 5928 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.33 | -38.11 | -92.54 | 2170 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.02 | -18.26 | -49.16 | 658 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.18 | -19.64 | -76.15 | 1593 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.97 | -45.88 | -96.99 | 3157 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.11 | -60.52 | -99.13 | 5033 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.34 | -21.36 | -67.64 | 1182 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.62 | -37.97 | -93.84 | 2635 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.34 | -4.74 | -43.96 | 439 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.29 | -5.14 | -49.04 | 280 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.63 | -26.86 | -81.10 | 1606 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -70.16 | -99.74 | 6332 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.92 | -32.13 | -92.08 | 2475 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -84.89 | -20.27 | -85.18 | 2007 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.92 | -33.80 | -92.22 | 2119 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.20 | -49.56 | -98.27 | 3975 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.12 | -41.36 | -89.44 | 2161 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.38 | -26.49 | -65.41 | 762 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.68 | -21.14 | -69.80 | 1136 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.71 | -19.64 | -86.29 | 1808 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.11 | -51.68 | -98.17 | 4321 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -91.24 | -99.92 | 8119 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.39 | -5.79 | -51.31 | 306 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T17:00 | Agent (ML meta-label) | buy | MSTR | 4.55 | — | rebalance up |
| 2026-12-03T17:00 | Agent (ML meta-label) | buy | BTC-USD | 4.49 | — | rebalance up |
| 2026-12-03T17:00 | Agent (ML meta-label) | buy | BITX | 5.82 | — | rebalance up |
| 2026-12-03T17:00 | Agent (ML meta-label) | sell | XRP-USD | 7.14 | -0.10 | selected signal exited |
| 2026-12-03T17:00 | Agent (ML meta-label) | sell | SOL-USD | 9.04 | -0.08 | selected signal exited |
| 2026-12-03T17:00 | Agent (ML meta-label) | sell | ETH-USD | 3.12 | -0.02 | selected signal exited |
| 2026-12-03T17:00 | Agent (ML meta-label) | sell | DOGE-USD | 9.02 | -0.11 | selected signal exited |
| 2026-12-03T17:00 | OBV trend · 1h | sell | GOOGL | 5.13 | -0.01 | target is flat |
| 2026-12-03T16:51 | Agent (ML meta-label) | buy | ETH-USD | 3.14 | — | entry |
| 2026-12-03T16:51 | Agent (ML meta-label) | sell | BITX | 3.14 | -0.03 | rebalance down |
| 2026-12-03T16:51 | CCI reversion · 1h | buy | BTC-USD | 7.77 | — | entry |
| 2026-12-03T16:51 | CCI reversion · 1h | sell | SQQQ | 8.76 | -0.48 | stop-loss |
| 2026-12-03T16:51 | Bollinger breakout · 1h | sell | TSLA | 3.46 | 0.12 | rebalance down |
| 2026-12-03T16:45 | Agent (ML meta-label) | buy | XRP-USD | 7.24 | — | entry |
| 2026-12-03T16:45 | Agent (ML meta-label) | buy | SOL-USD | 9.12 | — | entry |
| 2026-12-03T16:45 | Agent (ML meta-label) | buy | DOGE-USD | 9.12 | — | entry |
| 2026-12-03T16:45 | Agent (ML meta-label) | sell | MSTR | 4.63 | 0.02 | rebalance down |
| 2026-12-03T16:45 | Agent (ML meta-label) | sell | BTC-USD | 4.56 | -0.04 | rebalance down |
| 2026-12-03T16:45 | Bollinger breakout · 1h | buy | TECL | 3.40 | — | rebalance up |
| 2026-12-03T16:45 | Bollinger breakout · 1h | sell | PLTR | 3.40 | 0.14 | rebalance down |
| 2026-12-03T16:40 | Agent (ML meta-label) | buy | MSTR | 13.70 | — | entry |
| 2026-12-03T16:40 | Agent (ML meta-label) | buy | BTC-USD | 4.53 | — | rebalance up |
| 2026-12-03T16:40 | Agent (ML meta-label) | sell | XRP-USD | 10.88 | -0.08 | selected signal exited |
| 2026-12-03T16:40 | Agent (ML meta-label) | sell | SOL-USD | 10.91 | -0.05 | selected signal exited |
| 2026-12-03T16:40 | Agent (ML meta-label) | sell | ETH-USD | 10.92 | -0.04 | selected signal exited |
| 2026-12-03T16:40 | Agent | sell | LABU | 15.18 | -0.23 | selected signal exited |
| 2026-12-03T16:35 | Agent (ML meta-label) | buy | XRP-USD | 10.96 | — | entry |
| 2026-12-03T16:35 | Agent (ML meta-label) | buy | SOL-USD | 10.96 | — | entry |
| 2026-12-03T16:35 | Agent (ML meta-label) | buy | ETH-USD | 10.96 | — | entry |
| 2026-12-03T16:35 | Agent (ML meta-label) | sell | TECL | 10.98 | -0.02 | selected signal exited |
| 2026-12-03T16:35 | Agent (ML meta-label) | sell | SOXL | 11.03 | 0.02 | selected signal exited |
| 2026-12-03T16:35 | Agent (ML meta-label) | sell | MSTR | 10.95 | -0.06 | selected signal exited |
| 2026-12-03T16:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | TQQQ | 107.13 | — | entry |
| 2026-12-03T16:30 | Agent (ML meta-label) | buy | TECL | 11.01 | — | entry |
| 2026-12-03T16:30 | Agent (ML meta-label) | buy | SOXL | 11.01 | — | entry |
| 2026-12-03T16:30 | Agent (ML meta-label) | buy | MSTR | 11.01 | — | entry |
| 2026-12-03T16:30 | Agent (ML meta-label) | buy | BITX | 11.01 | — | entry |
| 2026-12-03T16:30 | Agent (ML meta-label) | sell | XRP-USD | 9.14 | -0.10 | selected signal exited |
| 2026-12-03T16:30 | Agent (ML meta-label) | sell | SOL-USD | 11.07 | 0.12 | selected signal exited |
| 2026-12-03T16:30 | Agent (ML meta-label) | sell | ETH-USD | 9.16 | -0.04 | selected signal exited |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 17:03:05.000102+00:00 -> 2026-12-03 17:13:05.000102+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
