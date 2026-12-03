# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T20:36:05.000249+00:00 · 83204 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.72 (-23.28%)

Closed trades 282, win rate 36.9%, fees £7.50, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.36 | -0.01 |
| LABU | 15.38 | +0.08 |
| TNA | 15.35 | -0.00 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-03 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, ET 12%, BH 12%, HOOD 12%, TEAM 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: timed out |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-02)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.38 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, PLTR 6.4, AMZN 6.2, LABU 5.3, IWM 4.0, META 3.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 38691 decisions in 3138 calls, $0.4776 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T20:36 | 1 / 18 / 11 | cash |  |
| Breezy | 2026-12-03T20:36 | 0 / 29 / 1 | cash |  |
| Boozy | 2026-12-03T20:36 | 4 / 25 / 1 | ETHU 59% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 121.79 | 21.79 | 29 | 62.1 | 25.53 | 3.77 | -7.40 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.96 | 15.96 | 0 | — | 13.59 | 4.56 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.55 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.75 | 4.75 | 71 | 46.5 | 12.11 | 1.85 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.39 | 3.39 | 0 | — | 2.88 | 0.87 | -6.60 | 0 |
| 6 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 7.11 | 2.34 | -4.07 | 206 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.39 | 0.40 | 0 | — | 1.65 | 0.48 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 98.50 | -1.50 | 275 | 33.5 | 6.02 | 1.98 | -4.98 | 200 |
| 11 | Hold SPY | benchmark | 98.02 | -1.98 | 0 | — | -4.43 | -1.07 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.61 | -2.39 | 47 | 25.5 | -3.88 | -0.37 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.23 | -6.05 | 26 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 95.25 | -4.75 | 189 | 32.8 | -1.93 | -1.99 | -4.79 | 51 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.34 | -5.66 | 0 | — | -8.64 | -1.76 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 92.00 | -8.00 | 29 | 41.4 | -38.23 | -1.28 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.42 | -9.58 | 534 | 36.1 | -0.44 | -0.04 | -10.32 | 534 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.38 | -10.76 | 20 |
| 20 | Trend pullback · 1h | trend | 88.48 | -11.53 | 126 | 23.0 | -4.27 | -3.36 | -6.20 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 84.05 | -15.95 | 22 | 18.2 | -17.41 | -4.13 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.70 | -3.51 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.34 | -5.72 | -16.12 | 67 |
| 26 | Opening range 15m | breakout | 80.54 | -19.46 | 699 | 33.0 | -12.49 | -3.28 | -19.41 | 691 |
| 27 | Parabolic SAR · 1h | trend | 80.09 | -19.91 | 242 | 31.4 | -24.46 | -5.71 | -27.81 | 187 |
| 28 | Max aggression: 1-day momentum | meta | 79.99 | -20.01 | 37 | 29.7 | -47.10 | -2.54 | -63.62 | 35 |
| 29 | Agent (aggressive) | meta | 79.03 | -20.96 | 128 | 36.7 | -12.97 | -3.17 | -17.16 | 95 |
| 30 | Volume breakout · 1h | breakout | 77.84 | -22.16 | 220 | 35.0 | -18.52 | -8.15 | -20.33 | 65 |
| 31 | Agent | meta | 76.72 | -23.28 | 282 | 36.9 | -24.01 | -5.13 | -26.65 | 216 |
| 32 | Keltner breakout · 1h | breakout | 76.48 | -23.52 | 158 | 24.1 | -20.60 | -5.04 | -23.35 | 140 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.20 | -23.80 | 3 | 0.0 | -18.19 | -2.02 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 75.12 | -24.88 | 289 | 21.5 | -36.24 | -6.44 | -40.48 | 286 |
| 35 | Daily: Momentum burst | daily | 74.79 | -25.21 | 32 | 18.8 | -28.24 | -3.68 | -35.32 | 27 |
| 36 | Connors RSI(2) · 1h | reversion | 74.72 | -25.28 | 266 | 39.5 | -15.39 | -6.89 | -15.84 | 68 |
| 37 | Donchian 55/20 · 1h | breakout | 74.67 | -25.33 | 101 | 11.9 | -27.33 | -7.28 | -28.58 | 78 |
| 38 | Ichimoku · 1h | trend | 73.96 | -26.04 | 128 | 15.6 | -25.34 | -6.25 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 69.89 | -30.11 | 235 | 19.1 | -35.06 | -6.32 | -38.37 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 67.72 | -32.28 | 232 | 24.1 | -31.19 | -8.18 | -32.53 | 194 |
| 41 | OBV trend · 1h | momentum | 67.39 | -32.61 | 356 | 19.1 | -36.45 | -8.91 | -38.34 | 204 |
| 42 | RSI momentum · 1h | momentum | 66.68 | -33.32 | 214 | 15.4 | -39.44 | -8.36 | -40.97 | 189 |
| 43 | ROC + volume · 1h | momentum | 64.90 | -35.10 | 510 | 27.8 | -31.26 | -5.58 | -35.35 | 312 |
| 44 | Triple EMA stack · 1h | trend | 64.83 | -35.17 | 188 | 14.4 | -34.43 | -8.20 | -35.99 | 150 |
| 45 | Donchian 20/10 · 1h | breakout | 64.83 | -35.17 | 201 | 17.4 | -35.35 | -7.47 | -40.28 | 188 |
| 46 | EMA 20/50 cross · 1h | trend | 64.70 | -35.30 | 145 | 9.7 | -33.37 | -9.20 | -34.42 | 112 |
| 47 | Stochastic reversion · 1h | reversion | 63.47 | -36.53 | 454 | 38.8 | -38.71 | -4.15 | -42.88 | 429 |
| 48 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -38.63 | -5.95 | -41.40 | 1 |
| 49 | MACD zero-line · 1h ⏸ | trend | 62.82 | -37.18 | 222 | 20.7 | -33.59 | -8.21 | -34.29 | 186 |
| 50 | EMA 9/21 cross · 1h | trend | 61.75 | -38.25 | 332 | 12.7 | -38.16 | -8.13 | -41.95 | 293 |
| 51 | Heikin-Ashi · 1h | trend | 60.61 | -39.39 | 630 | 24.0 | -44.14 | -8.11 | -44.38 | 603 |
| 52 | MFI reversion · 1h ⏸ | reversion | 57.55 | -42.45 | 595 | 32.4 | -40.57 | -5.65 | -41.03 | 198 |
| 53 | MACD cross · 1h ⏸ | trend | 56.37 | -43.63 | 543 | 22.5 | -51.19 | -9.33 | -53.05 | 486 |
| 54 | CCI reversion · 1h | reversion | 53.07 | -46.93 | 505 | 39.0 | -48.94 | -7.73 | -52.27 | 497 |
| 55 | Agent (ML meta-label) ⏸ | meta | 52.55 | -47.45 | 2173 | 25.6 | -24.55 | -3.07 | -25.36 | 267 |
| 56 | VWAP momentum · 1h | momentum | 51.72 | -48.27 | 1222 | 23.0 | -57.24 | -11.54 | -58.34 | 1144 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.59 | -8.97 | -57.10 | 689 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.15 | -9.38 | -57.95 | 584 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -40.24 | -98.91 | 5334 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.37 | -30.84 | -82.37 | 1362 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.23 | -40.30 | -93.26 | 2347 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.82 | -29.12 | -89.88 | 1864 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.23 | -30.29 | -89.24 | 2200 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.15 | -24.02 | -86.24 | 1848 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.86 | -44.17 | -97.90 | 3341 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.01 | -42.68 | -96.01 | 3234 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.26 | -33.53 | -92.27 | 2149 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.64 | -27.87 | -78.98 | 1502 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -58.06 | -99.72 | 6197 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.94 | -32.11 | -92.07 | 2447 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.62 | -34.34 | -93.63 | 3030 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -64.02 | -99.79 | 5953 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.43 | -39.08 | -92.58 | 2169 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.09 | -18.30 | -49.15 | 655 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.51 | -20.64 | -75.89 | 1574 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.04 | -47.84 | -97.04 | 3165 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.12 | -60.54 | -99.13 | 5051 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.86 | -21.89 | -67.86 | 1180 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.76 | -39.20 | -93.86 | 2643 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.79 | -4.65 | -42.10 | 437 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.71 | -5.34 | -49.03 | 283 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.17 | -28.43 | -81.20 | 1602 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -69.42 | -99.74 | 6351 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.03 | -31.97 | -92.24 | 2481 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.16 | -20.07 | -85.66 | 2008 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.08 | -33.01 | -92.19 | 2120 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.25 | -49.10 | -98.28 | 3994 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.40 | -43.14 | -89.41 | 2174 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.87 | -27.40 | -65.87 | 755 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.28 | -22.24 | -69.79 | 1130 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.56 | -19.80 | -86.28 | 1799 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.14 | -51.35 | -98.18 | 4330 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -94.37 | -99.92 | 8106 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.33 | -6.41 | -53.79 | 300 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T20:30 | Connors RSI(2) · 1h | buy | PLTR | 18.68 | — | entry signal |
| 2026-12-03T20:30 | Connors RSI(2) · 1h | sell | IWM | 18.69 | 0.01 | exit signal |
| 2026-12-03T20:30 | Volume breakout · 1h | sell | PLTR | 12.93 | -0.03 | exit signal |
| 2026-12-03T20:30 | VWAP momentum · 1h | buy | IWM | 4.67 | — | entry |
| 2026-12-03T20:30 | VWAP momentum · 1h | buy | GOOGL | 4.70 | — | entry signal |
| 2026-12-03T20:30 | VWAP momentum · 1h | buy | AMZN | 4.70 | — | entry signal |
| 2026-12-03T20:30 | VWAP momentum · 1h | buy | AMD | 4.70 | — | entry signal |
| 2026-12-03T20:30 | VWAP momentum · 1h | buy | AAPL | 4.70 | — | entry signal |
| 2026-12-03T20:30 | VWAP momentum · 1h | sell | UPRO | 3.88 | 0.00 | rebalance down |
| 2026-12-03T20:30 | VWAP momentum · 1h | sell | TNA | 3.89 | 0.02 | rebalance down |
| 2026-12-03T20:30 | VWAP momentum · 1h | sell | SOXL | 3.90 | 0.01 | rebalance down |
| 2026-12-03T20:30 | VWAP momentum · 1h | sell | SOL-USD | 3.95 | 0.01 | rebalance down |
| 2026-12-03T20:30 | VWAP momentum · 1h | sell | LABU | 3.87 | -0.01 | rebalance down |
| 2026-12-03T20:30 | VWAP momentum · 1h | sell | ETH-USD | 3.99 | 0.04 | rebalance down |
| 2026-12-03T20:30 | Ichimoku · 1h | sell | GOOGL | 18.05 | 0.05 | exit signal |
| 2026-12-03T20:30 | ADX DI cross · 1h | sell | IWM | 9.36 | -0.00 | exit signal |
| 2026-12-03T20:15 | Agent | sell | TNA | 15.38 | -0.01 | rebalance down |
| 2026-12-03T20:10 | Volume breakout · 1h | buy | TQQQ | 12.94 | — | entry |
| 2026-12-03T20:10 | Volume breakout · 1h | buy | SOXL | 12.96 | — | entry |
| 2026-12-03T20:10 | Volume breakout · 1h | sell | QQQ | 6.42 | -0.01 | rebalance down |
| 2026-12-03T20:10 | Volume breakout · 1h | sell | PLTR | 6.40 | -0.01 | rebalance down |
| 2026-12-03T20:10 | Volume breakout · 1h | sell | LABU | 6.46 | -0.02 | rebalance down |
| 2026-12-03T20:10 | Volume breakout · 1h | sell | AMD | 6.62 | 0.07 | rebalance down |
| 2026-12-03T20:10 | VWAP momentum · 1h | buy | UPRO | 2.87 | — | rebalance up |
| 2026-12-03T20:10 | VWAP momentum · 1h | buy | TNA | 2.87 | — | rebalance up |
| 2026-12-03T20:10 | VWAP momentum · 1h | buy | SOXL | 2.82 | — | rebalance up |
| 2026-12-03T20:10 | VWAP momentum · 1h | buy | SOL-USD | 2.86 | — | rebalance up |
| 2026-12-03T20:10 | VWAP momentum · 1h | buy | LABU | 2.86 | — | rebalance up |
| 2026-12-03T20:10 | VWAP momentum · 1h | buy | ETH-USD | 2.86 | — | rebalance up |
| 2026-12-03T20:10 | VWAP momentum · 1h | sell | TQQQ | 5.70 | 0.02 | target is flat |
| 2026-12-03T20:10 | VWAP momentum · 1h | sell | TECL | 5.73 | 0.02 | target is flat |
| 2026-12-03T20:10 | VWAP momentum · 1h | sell | PLTR | 5.70 | -0.01 | target is flat |
| 2026-12-03T20:01 | Agent (rotation) | sell | TSLA | 2.04 | -0.02 | selected signal exited |
| 2026-12-03T20:01 | Opening range 30m | sell | TSLA | 5.36 | -0.04 | stop-loss |
| 2026-12-03T19:51 | Agent | buy | LABU | 15.30 | — | following Stochastic reversion, Triple EMA stack |
| 2026-12-03T19:45 | Agent | sell | LABU | 15.21 | -0.15 | selected signal exited |
| 2026-12-03T19:41 | Volume breakout · 1h | buy | QQQ | 8.27 | — | rebalance up |
| 2026-12-03T19:41 | Volume breakout · 1h | buy | PLTR | 8.28 | — | rebalance up |
| 2026-12-03T19:41 | Volume breakout · 1h | buy | LABU | 8.34 | — | rebalance up |
| 2026-12-03T19:41 | Volume breakout · 1h | buy | AMD | 8.27 | — | rebalance up |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 20:36:05.000249+00:00 -> 2026-12-03 20:46:05.000249+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
