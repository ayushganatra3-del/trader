# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T19:35:05.000160+00:00 · 83157 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.54 (-23.46%)

Closed trades 281, win rate 37.0%, fees £7.48, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.34 | -0.03 |
| LABU | 15.27 | -0.08 |
| TNA | 30.59 | -0.15 |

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

Today: 34455 decisions in 2997 calls, $0.4282 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T19:35 | 4 / 15 / 11 | cash |  |
| Breezy | 2026-12-03T19:35 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-03T19:35 | 4 / 25 / 1 | cash |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 121.05 | 21.05 | 29 | 62.1 | 26.28 | 3.86 | -7.40 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.14 | 16.14 | 0 | — | 13.94 | 4.68 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.55 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.63 | 4.63 | 71 | 46.5 | 11.95 | 1.83 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.52 | 3.52 | 0 | — | 3.69 | 1.08 | -6.60 | 0 |
| 6 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 5.56 | 1.82 | -4.56 | 209 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.42 | 0.42 | 0 | — | 1.65 | 0.48 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 98.19 | -1.81 | 274 | 33.6 | 5.78 | 1.91 | -4.98 | 200 |
| 11 | Hold SPY | benchmark | 97.94 | -2.06 | 0 | — | -4.46 | -1.07 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.02 | -2.98 | 47 | 25.5 | -4.48 | -0.47 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.23 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.78 | -3.95 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.81 | -5.19 | 189 | 32.8 | -2.33 | -2.33 | -4.79 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.53 | -5.47 | 0 | — | -8.59 | -1.75 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 90.37 | -9.63 | 29 | 41.4 | -37.26 | -1.22 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.07 | -9.93 | 533 | 36.2 | -2.00 | -0.51 | -10.51 | 543 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.79 | -10.91 | 21 |
| 20 | Trend pullback · 1h | trend | 88.41 | -11.59 | 126 | 23.0 | -4.35 | -3.42 | -6.11 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.78 | -3.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 84.03 | -15.96 | 22 | 18.2 | -15.04 | -3.47 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.70 | -1.03 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.70 | -3.51 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.08 | -6.11 | -16.86 | 62 |
| 26 | Opening range 15m | breakout | 80.14 | -19.86 | 699 | 33.0 | -13.50 | -3.60 | -19.39 | 698 |
| 27 | Parabolic SAR · 1h | trend | 79.61 | -20.39 | 242 | 31.4 | -24.92 | -5.87 | -27.81 | 187 |
| 28 | Agent (aggressive) | meta | 78.79 | -21.20 | 128 | 36.7 | -6.65 | -1.60 | -12.08 | 91 |
| 29 | Max aggression: 1-day momentum | meta | 78.74 | -21.26 | 37 | 29.7 | -47.59 | -2.60 | -63.62 | 36 |
| 30 | Volume breakout · 1h | breakout | 77.44 | -22.56 | 217 | 34.6 | -19.44 | -8.63 | -20.40 | 66 |
| 31 | Agent | meta | 76.54 | -23.46 | 281 | 37.0 | -21.75 | -4.51 | -24.93 | 211 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 76.16 | -23.84 | 3 | 0.0 | -18.16 | -2.02 | -33.66 | 1 |
| 33 | Keltner breakout · 1h | breakout | 76.14 | -23.86 | 158 | 24.1 | -21.65 | -5.39 | -23.98 | 146 |
| 34 | ADX DI cross · 1h | trend | 74.85 | -25.14 | 288 | 21.5 | -36.30 | -6.48 | -39.96 | 285 |
| 35 | Connors RSI(2) · 1h | reversion | 74.65 | -25.35 | 265 | 39.2 | -15.48 | -6.95 | -15.84 | 67 |
| 36 | Donchian 55/20 · 1h | breakout | 74.43 | -25.57 | 101 | 11.9 | -27.66 | -7.37 | -28.58 | 78 |
| 37 | Daily: Momentum burst | daily | 74.43 | -25.57 | 32 | 18.8 | -27.90 | -3.68 | -35.32 | 27 |
| 38 | Ichimoku · 1h | trend | 73.88 | -26.12 | 127 | 15.0 | -25.44 | -6.28 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 69.62 | -30.38 | 235 | 19.1 | -36.20 | -6.56 | -39.09 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 67.35 | -32.65 | 232 | 24.1 | -32.09 | -8.40 | -33.03 | 195 |
| 41 | OBV trend · 1h | momentum | 67.08 | -32.92 | 356 | 19.1 | -36.94 | -9.39 | -38.58 | 204 |
| 42 | RSI momentum · 1h | momentum | 66.44 | -33.56 | 214 | 15.4 | -38.56 | -8.13 | -39.92 | 190 |
| 43 | Donchian 20/10 · 1h | breakout | 64.61 | -35.39 | 201 | 17.4 | -34.99 | -7.40 | -39.57 | 188 |
| 44 | Triple EMA stack · 1h | trend | 64.51 | -35.48 | 188 | 14.4 | -35.38 | -8.50 | -36.62 | 148 |
| 45 | EMA 20/50 cross · 1h | trend | 64.50 | -35.50 | 145 | 9.7 | -33.80 | -9.27 | -34.58 | 114 |
| 46 | ROC + volume · 1h | momentum | 64.42 | -35.58 | 510 | 27.8 | -32.84 | -5.96 | -36.39 | 315 |
| 47 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -39.35 | -5.88 | -41.40 | 1 |
| 48 | Stochastic reversion · 1h | reversion | 62.95 | -37.05 | 454 | 38.8 | -39.92 | -4.32 | -43.61 | 430 |
| 49 | MACD zero-line · 1h ⏸ | trend | 62.82 | -37.18 | 222 | 20.7 | -34.76 | -8.53 | -35.20 | 187 |
| 50 | EMA 9/21 cross · 1h | trend | 61.51 | -38.49 | 332 | 12.7 | -40.70 | -8.58 | -44.63 | 294 |
| 51 | Heikin-Ashi · 1h | trend | 60.61 | -39.39 | 630 | 24.0 | -44.21 | -8.13 | -44.45 | 603 |
| 52 | MFI reversion · 1h ⏸ | reversion | 57.55 | -42.45 | 595 | 32.4 | -40.33 | -5.65 | -40.33 | 197 |
| 53 | MACD cross · 1h ⏸ | trend | 56.37 | -43.63 | 543 | 22.5 | -52.87 | -9.64 | -54.16 | 490 |
| 54 | CCI reversion · 1h | reversion | 52.77 | -47.23 | 505 | 39.0 | -49.25 | -7.76 | -52.30 | 497 |
| 55 | Agent (ML meta-label) ⏸ | meta | 52.55 | -47.45 | 2173 | 25.6 | -14.87 | -1.75 | -21.20 | 230 |
| 56 | VWAP momentum · 1h | momentum | 51.34 | -48.66 | 1219 | 22.9 | -57.77 | -11.56 | -58.43 | 1146 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.19 | -9.30 | -57.78 | 671 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.18 | -9.37 | -57.66 | 585 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -40.34 | -98.90 | 5328 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.26 | -30.67 | -82.26 | 1355 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.17 | -40.04 | -93.23 | 2341 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.56 | -28.46 | -89.78 | 1857 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.97 | -29.55 | -89.19 | 2192 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.33 | -24.19 | -86.33 | 1851 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.83 | -43.17 | -97.90 | 3325 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.99 | -42.62 | -95.99 | 3243 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.16 | -33.37 | -92.16 | 2128 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.64 | -27.91 | -78.96 | 1503 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -57.02 | -99.72 | 6182 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.81 | -31.29 | -92.08 | 2437 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.64 | -34.36 | -93.64 | 3030 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.19 | -99.79 | 5934 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.36 | -38.50 | -92.54 | 2164 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.12 | -18.34 | -49.24 | 654 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.16 | -19.70 | -76.05 | 1575 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.02 | -47.23 | -97.02 | 3157 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.13 | -59.91 | -99.13 | 5047 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.51 | -21.57 | -67.72 | 1175 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.67 | -38.42 | -93.87 | 2630 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.10 | -4.85 | -42.63 | 436 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.31 | -5.41 | -49.04 | 281 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.76 | -27.45 | -81.07 | 1601 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -68.25 | -99.74 | 6347 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.23 | -31.29 | -92.23 | 2480 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.72 | -19.33 | -85.72 | 2001 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.16 | -32.83 | -92.17 | 2124 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.28 | -48.13 | -98.28 | 3994 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.28 | -42.38 | -89.40 | 2165 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.11 | -26.62 | -65.11 | 756 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.39 | -22.29 | -69.91 | 1134 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.66 | -19.65 | -86.24 | 1801 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.17 | -50.36 | -98.17 | 4331 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -92.79 | -99.92 | 8099 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.03 | -5.84 | -50.54 | 281 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T19:30 | CCI reversion · 1h | buy | SQQQ | 6.40 | — | entry signal |
| 2026-12-03T19:30 | Volume breakout · 1h | sell | TSLA | 11.02 | -0.04 | exit signal |
| 2026-12-03T19:30 | OBV trend · 1h | buy | GOOGL | 5.16 | — | entry |
| 2026-12-03T19:30 | OBV trend · 1h | sell | META | 5.17 | -0.01 | target is flat |
| 2026-12-03T19:30 | VWAP momentum · 1h | buy | UPRO | 8.56 | — | entry signal |
| 2026-12-03T19:30 | VWAP momentum · 1h | buy | TNA | 2.77 | — | rebalance up |
| 2026-12-03T19:30 | VWAP momentum · 1h | buy | SOXL | 4.81 | — | rebalance up |
| 2026-12-03T19:30 | VWAP momentum · 1h | buy | SOL-USD | 3.47 | — | rebalance up |
| 2026-12-03T19:30 | VWAP momentum · 1h | buy | LABU | 2.81 | — | rebalance up |
| 2026-12-03T19:30 | VWAP momentum · 1h | buy | ETH-USD | 3.94 | — | rebalance up |
| 2026-12-03T19:30 | VWAP momentum · 1h | sell | TSLA | 5.72 | 0.02 | exit signal |
| 2026-12-03T19:30 | VWAP momentum · 1h | sell | TQQQ | 5.81 | 0.09 | exit signal |
| 2026-12-03T19:30 | VWAP momentum · 1h | sell | TECL | 5.89 | 0.19 | exit signal |
| 2026-12-03T19:30 | VWAP momentum · 1h | sell | AMD | 4.37 | 0.04 | exit signal |
| 2026-12-03T19:30 | Heikin-Ashi · 1h | sell | TQQQ | 12.07 | -0.13 | exit signal |
| 2026-12-03T19:30 | Heikin-Ashi · 1h | sell | TECL | 12.11 | -0.19 | exit signal |
| 2026-12-03T19:30 | Heikin-Ashi · 1h | sell | SOXL | 12.15 | -0.22 | exit signal |
| 2026-12-03T19:30 | Heikin-Ashi · 1h | sell | QQQ | 12.12 | -0.06 | exit signal |
| 2026-12-03T19:30 | Heikin-Ashi · 1h | sell | AMD | 12.16 | -0.10 | exit signal |
| 2026-12-03T19:30 | ADX DI cross · 1h | buy | IWM | 9.36 | — | entry |
| 2026-12-03T19:30 | ADX DI cross · 1h | sell | GOOGL | 9.38 | -0.01 | exit signal |
| 2026-12-03T19:30 | EMA 9/21 cross · 1h | sell | META | 3.73 | 0.17 | exit signal |
| 2026-12-03T19:25 | OBV trend · 1h | buy | META | 5.18 | — | entry |
| 2026-12-03T19:10 | Agent | buy | LABU | 15.36 | — | following Stochastic reversion, Triple EMA stack |
| 2026-12-03T19:00 | VWAP momentum · 1h | buy | LABU | 3.10 | — | rebalance up |
| 2026-12-03T19:00 | VWAP momentum · 1h | sell | DOGE-USD | 4.60 | -0.09 | exit signal |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | buy | TQQQ | 4.56 | — | rebalance up |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | buy | TECL | 4.59 | — | rebalance up |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | buy | SOXL | 4.66 | — | rebalance up |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | buy | QQQ | 4.47 | — | rebalance up |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | buy | AMD | 4.53 | — | rebalance up |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | sell | SOL-USD | 7.58 | -0.16 | exit signal |
| 2026-12-03T19:00 | Heikin-Ashi · 1h | sell | ETH-USD | 7.56 | -0.20 | exit signal |
| 2026-12-03T18:55 | Agent | sell | LABU | 15.33 | -0.04 | selected signal exited |
| 2026-12-03T18:40 | Volume breakout · 1h | buy | TQQQ | 11.07 | — | entry |
| 2026-12-03T18:40 | Volume breakout · 1h | buy | SOXL | 11.09 | — | entry |
| 2026-12-03T18:40 | Volume breakout · 1h | buy | AMD | 11.09 | — | entry |
| 2026-12-03T18:40 | Volume breakout · 1h | sell | TSLA | 8.29 | 0.02 | rebalance down |
| 2026-12-03T18:40 | Volume breakout · 1h | sell | QQQ | 8.27 | -0.03 | rebalance down |
| 2026-12-03T18:40 | Volume breakout · 1h | sell | PLTR | 8.34 | -0.00 | rebalance down |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 19:35:05.000160+00:00 -> 2026-12-03 19:45:05.000160+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
