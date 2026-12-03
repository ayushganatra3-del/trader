# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T18:35:05.000134+00:00 · 83100 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.84 (-23.16%)

Closed trades 280, win rate 37.1%, fees £7.46, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.36 | -0.01 |
| LABU | 15.38 | +0.01 |
| TNA | 30.73 | -0.01 |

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

Today: 29343 decisions in 2826 calls, $0.3684 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T18:35 | 2 / 17 / 11 | cash |  |
| Breezy | 2026-12-03T18:35 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-03T18:35 | 4 / 25 / 1 | COIN 53% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 121.62 | 21.62 | 29 | 62.1 | 26.84 | 3.93 | -7.40 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.66 | 15.66 | 0 | — | 13.55 | 4.55 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 1.42 | 0.41 | -9.11 | 29 |
| 4 | Copy: Insider buying | copy | 104.46 | 4.46 | 71 | 46.5 | 11.72 | 1.80 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.32 | 3.32 | 0 | — | 3.57 | 1.02 | -6.60 | 0 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.44 | 0.44 | 0 | — | 1.65 | 0.48 | -12.24 | 1 |
| 7 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 5.79 | 1.90 | -4.78 | 210 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 98.32 | -1.68 | 274 | 33.6 | 5.81 | 1.92 | -4.98 | 200 |
| 11 | Hold SPY | benchmark | 98.05 | -1.95 | 0 | — | -4.12 | -0.96 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.48 | -2.52 | 47 | 25.5 | -4.06 | -0.40 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.23 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.68 | -3.95 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.01 | -4.99 | 189 | 32.8 | -2.14 | -2.18 | -4.79 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.38 | -5.62 | 0 | — | -8.76 | -1.79 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.11 | -8.89 | 29 | 41.4 | -36.76 | -1.18 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.32 | -9.68 | 533 | 36.2 | -1.54 | -0.37 | -10.44 | 543 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.79 | -10.91 | 21 |
| 20 | Trend pullback · 1h | trend | 88.62 | -11.38 | 126 | 23.0 | -4.31 | -3.39 | -5.93 | 21 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.54 | -3.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 84.26 | -15.74 | 22 | 18.2 | -15.26 | -3.41 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.51 | -1.03 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.70 | -3.51 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.23 | -6.20 | -17.01 | 61 |
| 26 | Opening range 15m | breakout | 80.42 | -19.58 | 699 | 33.0 | -13.01 | -3.45 | -19.39 | 701 |
| 27 | Parabolic SAR · 1h | trend | 79.92 | -20.07 | 242 | 31.4 | -24.53 | -5.75 | -27.72 | 187 |
| 28 | Agent (aggressive) | meta | 79.04 | -20.96 | 128 | 36.7 | -6.64 | -1.59 | -12.04 | 92 |
| 29 | Max aggression: 1-day momentum | meta | 79.00 | -21.00 | 37 | 29.7 | -47.43 | -2.59 | -63.62 | 36 |
| 30 | Volume breakout · 1h | breakout | 77.67 | -22.33 | 216 | 34.3 | -18.89 | -8.38 | -20.40 | 62 |
| 31 | Agent | meta | 76.84 | -23.16 | 280 | 37.1 | -22.62 | -4.81 | -25.47 | 214 |
| 32 | Keltner breakout · 1h | breakout | 76.41 | -23.59 | 158 | 24.1 | -21.09 | -5.24 | -23.56 | 144 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.24 | -23.76 | 3 | 0.0 | -16.61 | -1.79 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 75.03 | -24.97 | 287 | 21.6 | -36.18 | -6.44 | -39.99 | 285 |
| 35 | Connors RSI(2) · 1h | reversion | 74.72 | -25.28 | 265 | 39.2 | -15.41 | -6.90 | -15.84 | 67 |
| 36 | Donchian 55/20 · 1h | breakout | 74.66 | -25.34 | 101 | 11.9 | -27.42 | -7.30 | -28.58 | 78 |
| 37 | Daily: Momentum burst | daily | 74.52 | -25.48 | 32 | 18.8 | -27.74 | -3.67 | -35.32 | 27 |
| 38 | Ichimoku · 1h | trend | 73.94 | -26.06 | 127 | 15.0 | -25.39 | -6.26 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 69.79 | -30.21 | 235 | 19.1 | -35.82 | -6.49 | -38.90 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 67.62 | -32.38 | 232 | 24.1 | -31.68 | -8.30 | -33.06 | 195 |
| 41 | OBV trend · 1h | momentum | 67.31 | -32.69 | 355 | 19.2 | -36.07 | -8.86 | -38.10 | 210 |
| 42 | RSI momentum · 1h | momentum | 66.63 | -33.37 | 214 | 15.4 | -38.49 | -8.08 | -39.94 | 190 |
| 43 | Donchian 20/10 · 1h | breakout | 64.76 | -35.24 | 201 | 17.4 | -34.56 | -7.26 | -39.57 | 187 |
| 44 | Triple EMA stack · 1h | trend | 64.73 | -35.27 | 188 | 14.4 | -35.69 | -8.49 | -37.10 | 153 |
| 45 | ROC + volume · 1h | momentum | 64.73 | -35.27 | 510 | 27.8 | -32.65 | -5.90 | -36.47 | 315 |
| 46 | EMA 20/50 cross · 1h | trend | 64.66 | -35.34 | 145 | 9.7 | -33.62 | -9.19 | -34.58 | 114 |
| 47 | Stochastic reversion · 1h | reversion | 63.12 | -36.88 | 454 | 38.8 | -40.11 | -4.35 | -43.89 | 430 |
| 48 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -38.64 | -5.93 | -41.40 | 1 |
| 49 | MACD zero-line · 1h ⏸ | trend | 62.82 | -37.18 | 222 | 20.7 | -35.13 | -8.57 | -35.61 | 188 |
| 50 | EMA 9/21 cross · 1h | trend | 61.69 | -38.31 | 331 | 12.4 | -40.67 | -8.61 | -44.21 | 293 |
| 51 | Heikin-Ashi · 1h | trend | 60.91 | -39.09 | 623 | 24.2 | -43.92 | -8.10 | -44.44 | 603 |
| 52 | MFI reversion · 1h ⏸ | reversion | 57.55 | -42.45 | 595 | 32.4 | -40.80 | -5.66 | -40.90 | 197 |
| 53 | MACD cross · 1h ⏸ | trend | 56.37 | -43.63 | 543 | 22.5 | -51.81 | -9.38 | -53.25 | 487 |
| 54 | CCI reversion · 1h | reversion | 52.89 | -47.11 | 505 | 39.0 | -49.20 | -7.75 | -52.38 | 496 |
| 55 | Agent (ML meta-label) ⏸ | meta | 52.55 | -47.45 | 2173 | 25.6 | -25.06 | -3.30 | -28.44 | 243 |
| 56 | VWAP momentum · 1h | momentum | 51.65 | -48.35 | 1213 | 22.7 | -58.96 | -11.64 | -59.74 | 1153 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.65 | -9.29 | -58.13 | 685 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.06 | -9.37 | -57.65 | 585 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -40.18 | -98.89 | 5321 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.22 | -30.50 | -82.31 | 1361 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.13 | -39.92 | -93.22 | 2343 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.40 | -28.14 | -89.67 | 1863 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.86 | -29.38 | -89.12 | 2191 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.19 | -23.78 | -86.25 | 1844 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.80 | -42.72 | -97.87 | 3327 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.98 | -42.58 | -95.98 | 3252 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.07 | -32.87 | -92.07 | 2126 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.61 | -27.88 | -78.94 | 1508 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -57.19 | -99.72 | 6177 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.80 | -31.32 | -92.06 | 2447 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.64 | -34.33 | -93.65 | 3034 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.68 | -99.79 | 5926 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.35 | -38.48 | -92.55 | 2164 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.79 | -18.16 | -48.79 | 655 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.72 | -20.49 | -76.27 | 1583 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.00 | -46.78 | -97.00 | 3163 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.12 | -60.21 | -99.12 | 5029 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.57 | -21.61 | -67.68 | 1175 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.67 | -38.47 | -93.84 | 2634 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.12 | -4.87 | -42.99 | 436 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.22 | -5.40 | -49.06 | 281 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.81 | -27.45 | -81.10 | 1606 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -68.64 | -99.74 | 6340 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.15 | -31.61 | -92.15 | 2476 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.37 | -19.40 | -85.37 | 2004 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.00 | -33.26 | -92.12 | 2112 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.27 | -48.29 | -98.27 | 3996 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.16 | -42.03 | -89.31 | 2167 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.48 | -26.55 | -65.53 | 759 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.29 | -22.27 | -69.84 | 1135 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.64 | -19.66 | -86.24 | 1799 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.15 | -50.42 | -98.15 | 4330 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.20 | -99.92 | 8108 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.72 | -6.26 | -52.07 | 299 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T18:35 | Agent (aggressive) | buy | TNA | 39.53 | — | following CCI reversion, Williams %R |
| 2026-12-03T18:35 | Agent | buy | TNA | 15.37 | — | rebalance up |
| 2026-12-03T18:30 | Agent (rotation) | sell | UPRO | 8.09 | -0.01 | rebalance down |
| 2026-12-03T18:30 | Agent (rotation) | sell | SPY | 6.57 | -0.01 | rebalance down |
| 2026-12-03T18:30 | Agent (aggressive) | buy | IWM | 39.54 | — | following CCI reversion |
| 2026-12-03T18:30 | Agent | buy | TNA | 15.37 | — | following CCI reversion, Williams %R |
| 2026-12-03T18:30 | Agent | buy | LABU | 15.37 | — | following Stochastic reversion, Triple EMA stack |
| 2026-12-03T18:30 | Agent | buy | IWM | 15.37 | — | following CCI reversion |
| 2026-12-03T18:30 | Three white soldiers · 1h | sell | UPRO | 24.04 | -0.14 | exit signal |
| 2026-12-03T18:30 | Three white soldiers · 1h | sell | SPY | 24.12 | -0.06 | exit signal |
| 2026-12-03T18:30 | VWAP momentum · 1h | buy | LABU | 2.64 | — | entry signal |
| 2026-12-03T18:30 | VWAP momentum · 1h | sell | QQQ | 2.64 | -0.00 | exit signal |
| 2026-12-03T18:30 | Parabolic SAR · 1h | buy | UPRO | 8.87 | — | entry signal |
| 2026-12-03T18:30 | Parabolic SAR · 1h | buy | TSLA | 8.89 | — | entry |
| 2026-12-03T18:30 | Parabolic SAR · 1h | buy | SPY | 8.89 | — | entry signal |
| 2026-12-03T18:30 | Parabolic SAR · 1h | sell | TQQQ | 4.46 | -0.02 | rebalance down |
| 2026-12-03T18:30 | Parabolic SAR · 1h | sell | TECL | 4.43 | -0.03 | rebalance down |
| 2026-12-03T18:30 | Parabolic SAR · 1h | sell | SOXL | 4.31 | 0.10 | rebalance down |
| 2026-12-03T18:30 | Parabolic SAR · 1h | sell | QQQ | 4.51 | -0.01 | rebalance down |
| 2026-12-03T18:30 | Parabolic SAR · 1h | sell | PLTR | 4.50 | 0.09 | rebalance down |
| 2026-12-03T18:30 | Parabolic SAR · 1h | sell | AMD | 4.44 | 0.07 | rebalance down |
| 2026-12-03T18:30 | Triple EMA stack · 1h | buy | AMD | 5.78 | — | entry |
| 2026-12-03T18:30 | Triple EMA stack · 1h | sell | META | 5.78 | -0.04 | exit signal |
| 2026-12-03T18:25 | Agent | sell | LABU | 15.30 | -0.09 | selected signal exited |
| 2026-12-03T18:20 | Agent (rotation) | buy | UPRO | 5.27 | — | rebalance up |
| 2026-12-03T18:20 | Agent (rotation) | sell | ETHU | 5.27 | -0.19 | selected signal exited |
| 2026-12-03T18:20 | Stochastic reversion · 1h | buy | MSTR | 1.05 | — | entry |
| 2026-12-03T18:20 | Stochastic reversion · 1h | buy | META | 4.44 | — | rebalance up |
| 2026-12-03T18:20 | Stochastic reversion · 1h | sell | BITX | 5.50 | -0.40 | stop-loss |
| 2026-12-03T18:20 | Bollinger breakout · 1h | buy | TECL | 3.38 | — | rebalance up |
| 2026-12-03T18:20 | Opening range 30m | sell | ETHU | 5.10 | -0.19 | stop-loss |
| 2026-12-03T18:20 | Opening range 15m | buy | AMZN | 4.59 | — | rebalance up |
| 2026-12-03T18:20 | Opening range 15m | sell | ETHU | 5.52 | -0.24 | stop-loss |
| 2026-12-03T18:15 | MFI reversion · 1h | sell | XRP-USD | 5.17 | -0.25 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-03T18:15 | MFI reversion · 1h | sell | SQQQ | 8.17 | -0.29 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-03T18:15 | MFI reversion · 1h | sell | SOL-USD | 5.23 | 0.03 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-03T18:15 | MFI reversion · 1h | sell | MSTR | 5.76 | -0.08 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-03T18:15 | MFI reversion · 1h | sell | MSFT | 5.33 | -0.07 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-03T18:15 | MFI reversion · 1h | sell | ETH-USD | 5.24 | 0.02 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-03T18:15 | MFI reversion · 1h | sell | DOGE-USD | 5.24 | -0.04 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 18:35:05.000134+00:00 -> 2026-12-03 18:45:05.000134+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
