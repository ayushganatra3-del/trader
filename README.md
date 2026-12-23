# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T19:50:05.000161+00:00 · 110531 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.79 (-23.21%)

Closed trades 371, win rate 40.4%, fees £9.14, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 41091 decisions in 3540 calls, $0.5095 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T19:50 | 4 / 12 / 15 | NANC 19% |  |
| Breezy | 2026-12-23T19:50 | 0 / 26 / 5 | cash |  |
| Boozy | 2026-12-23T19:50 | 6 / 21 / 4 | BITX 58% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.16 | +16.17% | 12 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| CCI reversion | AMZN | 2.38 | +1.99% | 9 |
| MFI reversion | BITX | 2.28 | +13.95% | 7 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.78 | 20.77 | 0 | — | 7.36 | 2.41 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.71 | 5.71 | 39 | 53.8 | 1.35 | 0.39 | -20.87 | 28 |
| 4 | Copy: Insider buying | copy | 103.22 | 3.22 | 91 | 45.1 | 17.21 | 2.34 | -13.58 | 69 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.20 | -0.44 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.17 | 3.48 | -4.07 | 217 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.14 | 1.14 | 0 | — | 0.81 | 0.31 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.96 | -1.04 | 0 | — | -3.55 | -0.71 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.62 | -3.38 | 246 | 35.4 | -5.54 | -4.73 | -7.14 | 36 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.95 | -0.41 | -9.40 | 248 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.96 | -5.04 | 0 | — | -5.48 | -0.95 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.25 | -5.75 | 61 | 26.2 | -9.75 | -1.20 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.45 | -1.48 | -12.40 | 57 |
| 20 | Opening range 30m | breakout | 83.97 | -16.03 | 671 | 35.9 | -7.76 | -2.21 | -10.29 | 508 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -6.17 | -1.60 | -12.03 | 88 |
| 23 | Daily: Bullish score | daily | 80.51 | -19.49 | 28 | 21.4 | -10.95 | -2.80 | -15.17 | 18 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.39 | -20.61 | 3 | 0.0 | -5.75 | -0.40 | -27.46 | 1 |
| 25 | Trend pullback · 1h | trend | 79.27 | -20.73 | 154 | 20.1 | -13.93 | -5.36 | -14.50 | 43 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -16.83 | -3.46 | -22.17 | 198 |
| 27 | Parabolic SAR · 1h | trend | 74.43 | -25.57 | 305 | 29.5 | -30.11 | -5.27 | -35.03 | 199 |
| 28 | Opening range 15m | breakout | 73.29 | -26.71 | 870 | 33.8 | -16.52 | -4.43 | -18.78 | 651 |
| 29 | VWAP reversion · 1h | reversion | 72.85 | -27.15 | 244 | 39.8 | -21.90 | -3.88 | -22.82 | 126 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.54 | -6.46 | -16.60 | 60 |
| 31 | Keltner breakout · 1h | breakout | 71.08 | -28.92 | 212 | 28.8 | -24.32 | -5.41 | -28.12 | 147 |
| 32 | ADX DI cross · 1h | trend | 70.05 | -29.95 | 372 | 21.8 | -32.04 | -4.93 | -36.76 | 301 |
| 33 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.81 | -7.12 | -16.02 | 97 |
| 34 | Ichimoku · 1h | trend | 68.18 | -31.82 | 150 | 16.0 | -22.64 | -5.46 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.88 | -32.12 | 296 | 29.1 | -27.00 | -5.20 | -34.16 | 191 |
| 36 | Donchian 55/20 · 1h | breakout | 67.63 | -32.37 | 133 | 13.5 | -27.36 | -6.64 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 67.23 | -32.77 | 41 | 14.6 | -32.17 | -4.16 | -37.58 | 34 |
| 38 | Supertrend · 1h | trend | 65.79 | -34.21 | 298 | 24.8 | -29.50 | -4.75 | -33.62 | 201 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.92 | -4.68 | -28.33 | 174 |
| 40 | RSI momentum · 1h | momentum | 64.68 | -35.32 | 270 | 18.9 | -31.02 | -5.87 | -36.12 | 184 |
| 41 | Donchian 20/10 · 1h | breakout | 64.42 | -35.58 | 259 | 23.6 | -29.34 | -5.44 | -34.06 | 178 |
| 42 | Max aggression: 1-day momentum | meta | 62.78 | -37.22 | 48 | 29.2 | -23.90 | -0.53 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 62.50 | -37.50 | 622 | 38.7 | -35.60 | -3.47 | -41.49 | 436 |
| 44 | EMA 20/50 cross · 1h | trend | 61.27 | -38.73 | 185 | 10.8 | -28.23 | -5.87 | -30.76 | 116 |
| 45 | Hold BTC | benchmark | 60.60 | -39.40 | 7 | 14.3 | -42.18 | -4.42 | -49.83 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 59.78 | -40.23 | 790 | 25.9 | -36.26 | -5.38 | -39.43 | 606 |
| 47 | ROC + volume · 1h | momentum | 58.59 | -41.41 | 638 | 29.3 | -33.84 | -5.27 | -40.69 | 317 |
| 48 | Max aggression: 5-day momentum | meta | 57.75 | -42.25 | 38 | 34.2 | -58.27 | -2.27 | -67.77 | 24 |
| 49 | Triple EMA stack · 1h | trend | 57.41 | -42.59 | 251 | 15.1 | -31.18 | -6.36 | -33.44 | 163 |
| 50 | EMA 9/21 cross · 1h | trend | 56.36 | -43.64 | 407 | 15.2 | -31.70 | -5.16 | -36.74 | 276 |
| 51 | OBV trend · 1h | momentum | 55.23 | -44.77 | 478 | 20.1 | -41.58 | -8.61 | -42.51 | 225 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.70 | -8.07 | -60.05 | 641 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.92 | -8.92 | -58.41 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -34.39 | -98.94 | 5393 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.58 | -26.00 | -83.72 | 1356 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.23 | -36.48 | -92.35 | 2258 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.18 | -24.15 | -89.43 | 1803 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.34 | -27.36 | -88.49 | 2139 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.43 | -22.60 | -82.68 | 1740 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.41 | -37.55 | -97.44 | 3260 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.53 | -38.75 | -95.58 | 3220 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.63 | -30.67 | -91.66 | 2197 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.65 | -26.06 | -77.14 | 1480 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -51.52 | -99.71 | 6009 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.40 | -6.61 | -54.20 | 479 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.53 | -26.92 | -90.67 | 2371 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.19 | -32.94 | -93.19 | 2935 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -52.84 | -99.74 | 5744 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.87 | -33.06 | -92.06 | 2100 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.91 | -23.15 | -53.96 | 670 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.75 | -23.78 | -84.32 | 1885 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.20 | -9.94 | -60.17 | 1139 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.02 | -42.83 | -96.07 | 3073 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.64 | -3.22 | -32.83 | 216 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.82 | -5.80 | -49.90 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -51.78 | -99.17 | 4903 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.09 | -18.96 | -68.48 | 1226 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.24 | -34.06 | -93.38 | 2624 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.53 | -4.22 | -42.22 | 421 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.87 | -3.94 | -45.33 | 254 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.34 | -26.58 | -82.21 | 1572 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -56.14 | -99.73 | 6172 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.48 | -28.29 | -92.51 | 2422 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.23 | -22.43 | -86.30 | 1901 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.47 | -28.34 | -91.59 | 2081 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -46.25 | -98.35 | 3905 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.48 | -40.64 | -90.53 | 2215 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.90 | -23.36 | -66.05 | 818 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.19 | -16.20 | -64.31 | 1088 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.62 | -16.74 | -86.77 | 1798 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -44.85 | -98.24 | 4244 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -98.83 | -99.90 | 7829 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.49 | -4.42 | -42.06 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.65 | -5.24 | -45.34 | 271 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-23T19:30 | EMA 9/21 cross · 1h | buy | TECL | 1.82 | — | entry signal |
| 2026-12-23T19:25 | Day trade: Stocks in Play ORB | buy | QQQ | 24.22 | — | entry |
| 2026-12-23T19:25 | Day trade: Stocks in Play ORB | sell | TECL | 24.18 | -0.03 | target is flat |
| 2026-12-23T19:10 | Day trade: Stocks in Play ORB | buy | LABU | 24.21 | — | entry |
| 2026-12-23T19:00 | Stochastic reversion · 1h | buy | MSFT | 5.68 | — | entry |
| 2026-12-23T19:00 | Stochastic reversion · 1h | sell | XRP-USD | 5.19 | 0.08 | exit signal |
| 2026-12-23T19:00 | Stochastic reversion · 1h | sell | SOL-USD | 6.20 | 0.02 | exit signal |
| 2026-12-23T19:00 | OBV trend · 1h | buy | DOGE-USD | 2.76 | — | entry signal |
| 2026-12-23T19:00 | OBV trend · 1h | sell | TQQQ | 2.79 | 0.03 | rebalance down |
| 2026-12-23T18:55 | Day trade: Stocks in Play ORB | buy | TECL | 24.21 | — | entry |
| 2026-12-23T18:55 | Day trade: Stocks in Play ORB | sell | QQQ | 24.24 | 0.04 | target is flat |
| 2026-12-23T18:32 | Copy: Insider buying | buy | KOD | 5.68 | — | rebalance up |
| 2026-12-23T18:32 | Copy: Insider buying | sell | JUSH | 11.14 | -1.64 | target is flat |
| 2026-12-23T18:30 | Stochastic reversion · 1h | buy | LABU | 4.80 | — | entry |
| 2026-12-23T18:30 | Stochastic reversion · 1h | sell | COIN | 5.31 | 0.22 | exit signal |
| 2026-12-23T18:30 | RSI momentum · 1h | buy | COIN | 3.59 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | XRP-USD | 4.25 | — | entry |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | UPRO | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | TSLA | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | TECL | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | SOXL | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | NVDA | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | MSFT | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | ETHU | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | TQQQ | 5.73 | 0.04 | rebalance down |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | SPY | 5.67 | 0.01 | rebalance down |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | QQQ | 5.68 | 0.01 | rebalance down |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | PLTR | 5.67 | 0.00 | rebalance down |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | COIN | 5.73 | 0.08 | rebalance down |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | BITX | 5.64 | 0.11 | rebalance down |
| 2026-12-23T18:30 | Parabolic SAR · 1h | buy | TQQQ | 9.29 | — | entry signal |
| 2026-12-23T18:30 | Parabolic SAR · 1h | buy | QQQ | 9.29 | — | entry signal |
| 2026-12-23T18:30 | Parabolic SAR · 1h | buy | NVDA | 9.29 | — | entry signal |
| 2026-12-23T18:30 | Parabolic SAR · 1h | sell | UPRO | 8.33 | 0.10 | rebalance down |
| 2026-12-23T18:30 | Parabolic SAR · 1h | sell | SPY | 9.03 | 0.02 | rebalance down |
| 2026-12-23T18:30 | Parabolic SAR · 1h | sell | ETHU | 5.61 | 0.31 | rebalance down |
| 2026-12-23T18:30 | Parabolic SAR · 1h | sell | BITX | 5.51 | 0.10 | rebalance down |
| 2026-12-23T18:30 | Supertrend · 1h | buy | COIN | 4.38 | — | entry signal |
| 2026-12-23T18:30 | Supertrend · 1h | sell | SQQQ | 3.83 | -0.25 | exit signal |
| 2026-12-23T18:30 | Triple EMA stack · 1h | buy | IWM | 1.33 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
