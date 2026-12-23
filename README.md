# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T18:50:05.000119+00:00 · 110471 ticks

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

Today: 35712 decisions in 3360 calls, $0.4469 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T18:50 | 3 / 10 / 17 | cash |  |
| Breezy | 2026-12-23T18:50 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-23T18:50 | 5 / 18 / 7 | COIN 61% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.16 | +16.17% | 12 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| CCI reversion | AMZN | 2.38 | +1.99% | 9 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.87 | 20.87 | 0 | — | 7.22 | 2.38 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.74 | 5.74 | 39 | 53.8 | 1.39 | 0.40 | -20.87 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.80 | -0.44 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.08 | 3.46 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.95 | 2.95 | 91 | 45.1 | 16.92 | 2.31 | -13.58 | 69 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.13 | 1.13 | 0 | — | 0.81 | 0.31 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.98 | -1.02 | 0 | — | -4.07 | -0.83 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.83 | -3.17 | 244 | 35.2 | -5.37 | -4.58 | -7.14 | 35 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.95 | -0.41 | -9.40 | 248 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.86 | -5.14 | 0 | — | -5.57 | -0.97 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.27 | -5.73 | 61 | 26.2 | -9.72 | -1.20 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.45 | -1.48 | -12.40 | 57 |
| 20 | Opening range 30m | breakout | 83.91 | -16.09 | 671 | 35.9 | -8.19 | -2.34 | -10.29 | 508 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -5.00 | -1.30 | -10.94 | 87 |
| 23 | Daily: Bullish score | daily | 80.59 | -19.41 | 28 | 21.4 | -10.91 | -2.78 | -15.17 | 18 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.36 | -20.64 | 3 | 0.0 | -6.26 | -0.50 | -27.46 | 1 |
| 25 | Trend pullback · 1h | trend | 79.30 | -20.70 | 154 | 20.1 | -13.85 | -5.35 | -14.50 | 42 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -18.15 | -3.78 | -22.80 | 200 |
| 27 | Parabolic SAR · 1h | trend | 74.39 | -25.61 | 305 | 29.5 | -30.05 | -5.26 | -34.95 | 199 |
| 28 | Opening range 15m | breakout | 73.19 | -26.81 | 870 | 33.8 | -16.68 | -4.47 | -18.78 | 657 |
| 29 | VWAP reversion · 1h | reversion | 72.72 | -27.28 | 244 | 39.8 | -22.03 | -3.91 | -22.82 | 126 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.54 | -6.46 | -16.60 | 60 |
| 31 | Keltner breakout · 1h | breakout | 71.08 | -28.92 | 212 | 28.8 | -25.36 | -5.64 | -28.91 | 149 |
| 32 | ADX DI cross · 1h | trend | 70.06 | -29.94 | 372 | 21.8 | -32.23 | -4.95 | -36.94 | 299 |
| 33 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.81 | -7.12 | -16.02 | 97 |
| 34 | Ichimoku · 1h | trend | 68.11 | -31.89 | 150 | 16.0 | -22.65 | -5.47 | -23.65 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.78 | -32.22 | 296 | 29.1 | -26.95 | -5.20 | -34.02 | 191 |
| 36 | Donchian 55/20 · 1h | breakout | 67.66 | -32.34 | 133 | 13.5 | -27.31 | -6.63 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 67.17 | -32.83 | 41 | 14.6 | -32.03 | -4.17 | -37.58 | 34 |
| 38 | Supertrend · 1h | trend | 65.76 | -34.24 | 298 | 24.8 | -29.84 | -4.82 | -33.90 | 202 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.85 | -4.67 | -28.25 | 174 |
| 40 | RSI momentum · 1h | momentum | 64.65 | -35.35 | 270 | 18.9 | -29.36 | -5.35 | -34.56 | 184 |
| 41 | Donchian 20/10 · 1h | breakout | 64.39 | -35.61 | 259 | 23.6 | -29.19 | -5.42 | -33.85 | 178 |
| 42 | Stochastic reversion · 1h | reversion | 62.42 | -37.58 | 620 | 38.5 | -35.48 | -3.46 | -41.31 | 437 |
| 43 | Max aggression: 1-day momentum | meta | 62.38 | -37.62 | 48 | 29.2 | -24.37 | -0.55 | -55.29 | 34 |
| 44 | EMA 20/50 cross · 1h | trend | 61.29 | -38.71 | 185 | 10.8 | -26.67 | -5.49 | -29.29 | 117 |
| 45 | Hold BTC | benchmark | 60.41 | -39.59 | 7 | 14.3 | -42.58 | -4.44 | -49.83 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 59.73 | -40.27 | 790 | 25.9 | -36.27 | -5.38 | -39.43 | 602 |
| 47 | ROC + volume · 1h | momentum | 58.47 | -41.53 | 638 | 29.3 | -34.08 | -5.34 | -40.61 | 317 |
| 48 | Triple EMA stack · 1h | trend | 57.43 | -42.57 | 251 | 15.1 | -30.94 | -6.31 | -33.35 | 162 |
| 49 | Max aggression: 5-day momentum | meta | 57.38 | -42.62 | 38 | 34.2 | -58.53 | -2.29 | -67.77 | 24 |
| 50 | EMA 9/21 cross · 1h | trend | 56.34 | -43.66 | 407 | 15.2 | -31.89 | -5.21 | -36.91 | 276 |
| 51 | OBV trend · 1h | momentum | 55.23 | -44.77 | 478 | 20.1 | -41.20 | -8.37 | -42.15 | 224 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.98 | -8.16 | -60.22 | 641 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.85 | -8.91 | -58.30 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -34.34 | -98.94 | 5417 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.51 | -25.96 | -83.71 | 1355 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.27 | -36.40 | -92.37 | 2271 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.22 | -24.17 | -89.42 | 1818 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.41 | -27.45 | -88.56 | 2143 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.41 | -22.59 | -82.66 | 1739 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.43 | -37.64 | -97.45 | 3274 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.55 | -38.64 | -95.60 | 3233 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.48 | -30.32 | -91.55 | 2177 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.72 | -26.05 | -77.20 | 1482 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -51.48 | -99.71 | 6042 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.37 | -6.61 | -54.04 | 478 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.59 | -26.88 | -90.72 | 2382 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.21 | -33.05 | -93.23 | 2938 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -52.54 | -99.74 | 5739 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.84 | -33.04 | -92.05 | 2106 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.92 | -23.23 | -54.06 | 670 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.95 | -24.07 | -84.54 | 1899 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.09 | -9.93 | -60.14 | 1140 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.05 | -42.65 | -96.10 | 3066 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.22 | -3.16 | -36.36 | 206 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.89 | -5.81 | -49.87 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -51.97 | -99.18 | 4917 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.95 | -18.88 | -68.46 | 1223 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.29 | -34.00 | -93.44 | 2626 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.80 | -4.26 | -42.21 | 421 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.87 | -3.94 | -45.33 | 254 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.59 | -26.57 | -82.46 | 1583 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -56.16 | -99.73 | 6184 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.48 | -28.29 | -92.51 | 2422 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.19 | -22.33 | -86.29 | 1915 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.51 | -28.42 | -91.65 | 2075 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -46.05 | -98.35 | 3912 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.48 | -40.64 | -90.55 | 2225 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.56 | -22.01 | -66.27 | 823 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.29 | -16.18 | -64.45 | 1085 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.65 | -16.76 | -86.79 | 1799 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -44.91 | -98.25 | 4254 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -97.66 | -99.90 | 7819 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.61 | -4.44 | -42.06 | 188 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.86 | -5.06 | -45.74 | 254 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-23T18:30 | EMA 9/21 cross · 1h | buy | TNA | 2.96 | — | entry signal |
| 2026-12-23T18:30 | EMA 9/21 cross · 1h | buy | NVDA | 2.96 | — | entry signal |
| 2026-12-23T18:00 | Connors RSI(2) · 1h | sell | SOL-USD | 17.35 | 0.06 | exit signal |
| 2026-12-23T18:00 | Connors RSI(2) · 1h | sell | ETH-USD | 13.91 | 0.08 | exit signal |
| 2026-12-23T18:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 17.27 | -0.10 | exit signal |
| 2026-12-23T18:00 | Connors RSI(2) · 1h | sell | BTC-USD | 17.30 | -0.07 | exit signal |
| 2026-12-23T18:00 | OBV trend · 1h | buy | TSLA | 2.55 | — | entry |
| 2026-12-23T18:00 | OBV trend · 1h | buy | ETH-USD | 3.68 | — | entry signal |
| 2026-12-23T18:00 | OBV trend · 1h | buy | BTC-USD | 3.68 | — | entry signal |
| 2026-12-23T18:00 | OBV trend · 1h | sell | UPRO | 3.33 | 0.06 | rebalance down |
| 2026-12-23T18:00 | OBV trend · 1h | sell | SPY | 3.27 | 0.03 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
