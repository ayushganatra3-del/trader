# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T20:05:05.000131+00:00 · 83174 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.47 (-23.53%)

Closed trades 282, win rate 36.9%, fees £7.49, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.34 | -0.03 |
| LABU | 15.25 | -0.05 |
| TNA | 30.62 | -0.12 |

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

Today: 35979 decisions in 3048 calls, $0.4460 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T20:05 | 2 / 19 / 8 | AMD 19% |  |
| Breezy | 2026-12-03T20:05 | 0 / 25 / 4 | cash |  |
| Boozy | 2026-12-03T20:05 | 3 / 20 / 6 | cash |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 121.37 | 21.37 | 29 | 62.1 | 25.07 | 3.71 | -7.40 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.05 | 16.05 | 0 | — | 13.73 | 4.61 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.55 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.59 | 4.59 | 71 | 46.5 | 11.90 | 1.82 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.47 | 3.47 | 0 | — | 2.94 | 0.88 | -6.60 | 0 |
| 6 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 7.11 | 2.34 | -4.07 | 206 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.42 | 0.42 | 0 | — | 1.65 | 0.48 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 98.24 | -1.76 | 275 | 33.5 | 5.80 | 1.92 | -4.98 | 200 |
| 11 | Hold SPY | benchmark | 97.97 | -2.03 | 0 | — | -4.50 | -1.09 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.28 | -2.72 | 47 | 25.5 | -4.23 | -0.43 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.23 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.98 | -5.02 | 189 | 32.8 | -2.20 | -2.24 | -4.79 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.31 | -5.69 | 0 | — | -8.72 | -1.78 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.02 | -8.98 | 29 | 41.4 | -38.90 | -1.34 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.15 | -9.85 | 534 | 36.1 | -0.84 | -0.16 | -10.32 | 534 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.38 | -10.76 | 20 |
| 20 | Trend pullback · 1h | trend | 88.36 | -11.64 | 126 | 23.0 | -4.40 | -3.46 | -6.20 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.92 | -16.08 | 22 | 18.2 | -17.55 | -4.17 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.70 | -3.51 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.12 | -5.63 | -16.12 | 66 |
| 26 | Opening range 15m | breakout | 80.23 | -19.77 | 699 | 33.0 | -12.85 | -3.40 | -19.41 | 691 |
| 27 | Parabolic SAR · 1h | trend | 79.77 | -20.23 | 242 | 31.4 | -24.78 | -5.82 | -27.81 | 187 |
| 28 | Max aggression: 1-day momentum | meta | 79.37 | -20.63 | 37 | 29.7 | -47.52 | -2.59 | -63.62 | 35 |
| 29 | Agent (aggressive) | meta | 78.84 | -21.16 | 128 | 36.7 | -13.20 | -3.25 | -17.16 | 95 |
| 30 | Volume breakout · 1h | breakout | 77.48 | -22.52 | 219 | 34.7 | -18.74 | -8.29 | -20.33 | 63 |
| 31 | Agent | meta | 76.47 | -23.53 | 282 | 36.9 | -24.16 | -5.17 | -26.65 | 216 |
| 32 | Keltner breakout · 1h | breakout | 76.16 | -23.84 | 158 | 24.1 | -21.14 | -5.23 | -23.35 | 140 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.02 | -23.98 | 3 | 0.0 | -18.61 | -2.09 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 74.89 | -25.11 | 288 | 21.5 | -36.46 | -6.50 | -40.48 | 286 |
| 35 | Connors RSI(2) · 1h | reversion | 74.70 | -25.30 | 265 | 39.2 | -15.43 | -6.92 | -15.84 | 67 |
| 36 | Daily: Momentum burst | daily | 74.49 | -25.51 | 32 | 18.8 | -28.53 | -3.74 | -35.32 | 27 |
| 37 | Donchian 55/20 · 1h | breakout | 74.43 | -25.57 | 101 | 11.9 | -27.60 | -7.36 | -28.58 | 78 |
| 38 | Ichimoku · 1h | trend | 73.80 | -26.20 | 127 | 15.0 | -25.51 | -6.30 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 69.63 | -30.37 | 235 | 19.1 | -35.41 | -6.38 | -38.37 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 67.36 | -32.64 | 232 | 24.1 | -31.57 | -8.23 | -32.53 | 194 |
| 41 | OBV trend · 1h | momentum | 67.18 | -32.82 | 356 | 19.1 | -36.67 | -9.03 | -38.34 | 204 |
| 42 | RSI momentum · 1h | momentum | 66.47 | -33.53 | 214 | 15.4 | -39.67 | -8.44 | -40.97 | 189 |
| 43 | Donchian 20/10 · 1h | breakout | 64.65 | -35.35 | 201 | 17.4 | -35.67 | -7.58 | -40.28 | 188 |
| 44 | Triple EMA stack · 1h | trend | 64.61 | -35.39 | 188 | 14.4 | -34.66 | -8.30 | -35.99 | 150 |
| 45 | EMA 20/50 cross · 1h | trend | 64.56 | -35.44 | 145 | 9.7 | -33.55 | -9.29 | -34.42 | 112 |
| 46 | ROC + volume · 1h | momentum | 64.53 | -35.47 | 510 | 27.8 | -31.63 | -5.67 | -35.35 | 312 |
| 47 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -39.54 | -5.87 | -41.40 | 1 |
| 48 | Stochastic reversion · 1h | reversion | 62.95 | -37.05 | 454 | 38.8 | -39.15 | -4.19 | -42.88 | 427 |
| 49 | MACD zero-line · 1h ⏸ | trend | 62.82 | -37.18 | 222 | 20.7 | -33.72 | -8.21 | -34.29 | 186 |
| 50 | EMA 9/21 cross · 1h | trend | 61.56 | -38.44 | 332 | 12.7 | -38.39 | -8.20 | -41.95 | 293 |
| 51 | Heikin-Ashi · 1h | trend | 60.61 | -39.39 | 630 | 24.0 | -44.14 | -8.11 | -44.38 | 603 |
| 52 | MFI reversion · 1h ⏸ | reversion | 57.55 | -42.45 | 595 | 32.4 | -41.48 | -5.68 | -41.51 | 198 |
| 53 | MACD cross · 1h ⏸ | trend | 56.37 | -43.63 | 543 | 22.5 | -51.61 | -9.33 | -53.05 | 486 |
| 54 | CCI reversion · 1h | reversion | 52.73 | -47.27 | 505 | 39.0 | -49.26 | -7.76 | -52.27 | 497 |
| 55 | Agent (ML meta-label) ⏸ | meta | 52.55 | -47.45 | 2173 | 25.6 | -25.51 | -3.17 | -26.95 | 276 |
| 56 | VWAP momentum · 1h | momentum | 51.34 | -48.66 | 1219 | 22.9 | -58.21 | -11.71 | -58.93 | 1143 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.50 | -8.93 | -57.10 | 686 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.46 | -9.39 | -57.95 | 583 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -40.21 | -98.91 | 5317 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.27 | -30.69 | -82.28 | 1358 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.22 | -40.11 | -93.26 | 2341 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.68 | -28.62 | -89.88 | 1854 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.97 | -29.59 | -89.19 | 2188 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.25 | -24.17 | -86.26 | 1847 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.84 | -43.37 | -97.90 | 3321 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.02 | -42.86 | -96.03 | 3229 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.23 | -33.45 | -92.24 | 2141 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.65 | -27.93 | -78.98 | 1501 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -56.66 | -99.72 | 6191 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.80 | -31.32 | -92.06 | 2435 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.64 | -34.39 | -93.64 | 3031 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.22 | -99.79 | 5942 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.40 | -38.71 | -92.58 | 2162 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.84 | -18.14 | -48.84 | 652 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.37 | -20.31 | -75.95 | 1565 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.04 | -47.46 | -97.04 | 3153 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.13 | -59.99 | -99.13 | 5048 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.47 | -21.56 | -67.66 | 1176 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.67 | -38.48 | -93.86 | 2630 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.52 | -4.74 | -42.10 | 436 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.31 | -5.41 | -49.03 | 281 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.77 | -27.42 | -81.08 | 1592 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -68.30 | -99.74 | 6351 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.23 | -31.29 | -92.24 | 2481 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.64 | -19.24 | -85.64 | 2007 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.08 | -33.14 | -92.15 | 2123 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.28 | -48.15 | -98.28 | 3993 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.22 | -42.42 | -89.35 | 2160 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.17 | -26.67 | -65.22 | 750 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.32 | -22.26 | -69.84 | 1131 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.70 | -19.70 | -86.28 | 1800 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.17 | -50.45 | -98.18 | 4331 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -95.03 | -99.92 | 8092 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.79 | -6.50 | -53.79 | 299 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T20:01 | Agent (rotation) | sell | TSLA | 2.04 | -0.02 | selected signal exited |
| 2026-12-03T20:01 | Opening range 30m | sell | TSLA | 5.36 | -0.04 | stop-loss |
| 2026-12-03T19:51 | Agent | buy | LABU | 15.30 | — | following Stochastic reversion, Triple EMA stack |
| 2026-12-03T19:45 | Agent | sell | LABU | 15.21 | -0.15 | selected signal exited |
| 2026-12-03T19:41 | Volume breakout · 1h | buy | QQQ | 8.27 | — | rebalance up |
| 2026-12-03T19:41 | Volume breakout · 1h | buy | PLTR | 8.28 | — | rebalance up |
| 2026-12-03T19:41 | Volume breakout · 1h | buy | LABU | 8.34 | — | rebalance up |
| 2026-12-03T19:41 | Volume breakout · 1h | buy | AMD | 8.27 | — | rebalance up |
| 2026-12-03T19:41 | Volume breakout · 1h | sell | TQQQ | 11.05 | -0.02 | target is flat |
| 2026-12-03T19:41 | Volume breakout · 1h | sell | SOXL | 11.09 | 0.00 | target is flat |
| 2026-12-03T19:41 | VWAP momentum · 1h | buy | TQQQ | 5.69 | — | entry |
| 2026-12-03T19:41 | VWAP momentum · 1h | buy | TECL | 5.71 | — | entry |
| 2026-12-03T19:41 | VWAP momentum · 1h | buy | PLTR | 5.71 | — | entry |
| 2026-12-03T19:41 | VWAP momentum · 1h | sell | UPRO | 2.85 | -0.00 | rebalance down |
| 2026-12-03T19:41 | VWAP momentum · 1h | sell | TNA | 2.87 | 0.02 | rebalance down |
| 2026-12-03T19:41 | VWAP momentum · 1h | sell | SOXL | 2.90 | -0.03 | rebalance down |
| 2026-12-03T19:41 | VWAP momentum · 1h | sell | SOL-USD | 2.81 | -0.04 | rebalance down |
| 2026-12-03T19:41 | VWAP momentum · 1h | sell | LABU | 2.81 | -0.01 | rebalance down |
| 2026-12-03T19:41 | VWAP momentum · 1h | sell | ETH-USD | 2.86 | -0.03 | rebalance down |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 20:05:05.000131+00:00 -> 2026-12-03 20:15:05.000131+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
