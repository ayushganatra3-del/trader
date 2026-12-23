# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T18:20:05.000144+00:00 · 110442 ticks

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

Today: 33090 decisions in 3273 calls, $0.4164 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T18:20 | 9 / 12 / 9 | cash |  |
| Breezy | 2026-12-23T18:20 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-23T18:20 | 9 / 19 / 2 | COIN 72% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.82 | 20.82 | 0 | — | 6.91 | 2.36 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.46 | 5.46 | 39 | 53.8 | 1.10 | 0.36 | -20.87 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.92 | -0.44 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.08 | 3.46 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.50 | 2.50 | 90 | 45.6 | 16.17 | 2.22 | -13.58 | 69 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.90 | 0.90 | 0 | — | 0.78 | 0.30 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.86 | -1.14 | 0 | — | -4.09 | -0.87 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.82 | -3.19 | 244 | 35.2 | -5.40 | -4.60 | -7.14 | 35 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.95 | -0.41 | -9.40 | 248 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.86 | -5.14 | 0 | — | -5.65 | -0.98 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.03 | -5.97 | 61 | 26.2 | -9.98 | -1.24 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.45 | -1.48 | -12.40 | 57 |
| 20 | Opening range 30m | breakout | 83.82 | -16.18 | 671 | 35.9 | -8.39 | -2.40 | -10.29 | 507 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -5.64 | -1.47 | -11.53 | 89 |
| 23 | Daily: Bullish score | daily | 80.47 | -19.53 | 28 | 21.4 | -11.61 | -2.82 | -15.17 | 18 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.23 | -20.77 | 3 | 0.0 | -6.42 | -0.52 | -27.46 | 1 |
| 25 | Trend pullback · 1h | trend | 79.22 | -20.78 | 154 | 20.1 | -13.97 | -5.37 | -14.50 | 42 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -18.33 | -3.82 | -23.01 | 201 |
| 27 | Parabolic SAR · 1h | trend | 74.27 | -25.73 | 305 | 29.5 | -30.18 | -5.29 | -34.95 | 196 |
| 28 | Opening range 15m | breakout | 73.08 | -26.92 | 870 | 33.8 | -16.88 | -4.52 | -18.78 | 657 |
| 29 | VWAP reversion · 1h | reversion | 72.72 | -27.28 | 244 | 39.8 | -22.05 | -3.91 | -22.82 | 126 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.54 | -6.46 | -16.60 | 60 |
| 31 | Keltner breakout · 1h | breakout | 70.99 | -29.01 | 212 | 28.8 | -26.01 | -5.78 | -29.61 | 147 |
| 32 | ADX DI cross · 1h | trend | 69.96 | -30.04 | 372 | 21.8 | -32.71 | -5.13 | -37.24 | 294 |
| 33 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.81 | -7.12 | -16.02 | 97 |
| 34 | Ichimoku · 1h | trend | 68.04 | -31.96 | 150 | 16.0 | -22.75 | -5.50 | -23.65 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.68 | -32.31 | 296 | 29.1 | -27.02 | -5.23 | -33.98 | 191 |
| 36 | Donchian 55/20 · 1h | breakout | 67.55 | -32.45 | 133 | 13.5 | -27.47 | -6.68 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 67.03 | -32.97 | 41 | 14.6 | -32.43 | -4.19 | -37.58 | 34 |
| 38 | Supertrend · 1h | trend | 65.72 | -34.28 | 297 | 24.9 | -31.34 | -5.28 | -35.22 | 203 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.87 | -4.67 | -28.27 | 174 |
| 40 | RSI momentum · 1h | momentum | 64.56 | -35.44 | 270 | 18.9 | -29.50 | -5.38 | -34.57 | 183 |
| 41 | Donchian 20/10 · 1h | breakout | 64.31 | -35.69 | 259 | 23.6 | -29.30 | -5.44 | -33.85 | 178 |
| 42 | Max aggression: 1-day momentum | meta | 62.28 | -37.72 | 48 | 29.2 | -24.51 | -0.56 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 62.24 | -37.76 | 619 | 38.4 | -35.62 | -3.48 | -41.24 | 437 |
| 44 | EMA 20/50 cross · 1h | trend | 61.19 | -38.81 | 185 | 10.8 | -28.34 | -5.92 | -30.76 | 116 |
| 45 | Hold BTC | benchmark | 60.41 | -39.59 | 7 | 14.3 | -42.55 | -4.45 | -49.83 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 59.66 | -40.34 | 790 | 25.9 | -35.63 | -5.22 | -39.22 | 595 |
| 47 | ROC + volume · 1h | momentum | 58.39 | -41.61 | 638 | 29.3 | -34.55 | -5.44 | -40.95 | 317 |
| 48 | Triple EMA stack · 1h | trend | 57.32 | -42.68 | 251 | 15.1 | -31.33 | -6.39 | -33.57 | 161 |
| 49 | Max aggression: 5-day momentum | meta | 57.29 | -42.71 | 38 | 34.2 | -58.60 | -2.30 | -67.77 | 24 |
| 50 | EMA 9/21 cross · 1h | trend | 56.24 | -43.76 | 407 | 15.2 | -32.02 | -5.22 | -36.89 | 275 |
| 51 | OBV trend · 1h | momentum | 55.15 | -44.85 | 478 | 20.1 | -41.70 | -8.68 | -42.54 | 221 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.28 | -8.25 | -60.44 | 639 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.08 | -8.97 | -58.41 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -34.38 | -98.95 | 5430 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.72 | -26.03 | -83.81 | 1363 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.33 | -36.45 | -92.40 | 2279 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.23 | -24.21 | -89.41 | 1816 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.50 | -27.50 | -88.62 | 2150 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.43 | -22.60 | -82.66 | 1736 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.39 | -37.84 | -97.41 | 3281 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.62 | -38.62 | -95.66 | 3243 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.54 | -30.46 | -91.59 | 2180 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.79 | -26.09 | -77.24 | 1482 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -51.34 | -99.71 | 6053 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.41 | -6.61 | -54.04 | 478 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.64 | -26.93 | -90.75 | 2383 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.24 | -33.17 | -93.25 | 2939 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -52.88 | -99.74 | 5749 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.96 | -33.03 | -92.15 | 2115 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.89 | -23.17 | -53.97 | 668 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.94 | -23.76 | -84.53 | 1899 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.27 | -9.95 | -60.21 | 1139 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.07 | -42.60 | -96.12 | 3067 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.72 | -4.32 | -42.86 | 210 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -44.05 | -5.85 | -49.90 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -51.64 | -99.17 | 4924 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.95 | -18.87 | -68.39 | 1224 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.33 | -34.04 | -93.46 | 2626 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.87 | -3.94 | -45.33 | 254 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.05 | -4.31 | -42.21 | 422 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.72 | -26.56 | -82.55 | 1577 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -56.17 | -99.73 | 6184 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.48 | -28.29 | -92.51 | 2422 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.24 | -22.44 | -86.31 | 1912 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.53 | -28.46 | -91.67 | 2069 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -46.30 | -98.36 | 3924 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.52 | -40.63 | -90.57 | 2227 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.66 | -22.81 | -66.09 | 832 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.31 | -16.22 | -64.39 | 1084 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.64 | -16.77 | -86.80 | 1798 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -44.92 | -98.25 | 4251 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -97.97 | -99.90 | 7827 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.04 | -4.52 | -42.06 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.14 | -4.88 | -45.09 | 252 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-23T18:00 | Connors RSI(2) · 1h | sell | SOL-USD | 17.35 | 0.06 | exit signal |
| 2026-12-23T18:00 | Connors RSI(2) · 1h | sell | ETH-USD | 13.91 | 0.08 | exit signal |
| 2026-12-23T18:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 17.27 | -0.10 | exit signal |
| 2026-12-23T18:00 | Connors RSI(2) · 1h | sell | BTC-USD | 17.30 | -0.07 | exit signal |
| 2026-12-23T18:00 | OBV trend · 1h | buy | TSLA | 2.55 | — | entry |
| 2026-12-23T18:00 | OBV trend · 1h | buy | ETH-USD | 3.68 | — | entry signal |
| 2026-12-23T18:00 | OBV trend · 1h | buy | BTC-USD | 3.68 | — | entry signal |
| 2026-12-23T18:00 | OBV trend · 1h | sell | UPRO | 3.33 | 0.06 | rebalance down |
| 2026-12-23T18:00 | OBV trend · 1h | sell | SPY | 3.27 | 0.03 | rebalance down |
| 2026-12-23T18:00 | OBV trend · 1h | sell | PLTR | 3.31 | 0.24 | rebalance down |
| 2026-12-23T18:00 | Trend pullback · 1h | buy | SOL-USD | 13.21 | — | entry signal |
| 2026-12-23T18:00 | Trend pullback · 1h | buy | ETH-USD | 13.22 | — | entry signal |
| 2026-12-23T18:00 | Trend pullback · 1h | buy | BTC-USD | 13.22 | — | entry signal |
| 2026-12-23T18:00 | Trend pullback · 1h | sell | TSLA | 6.70 | 0.04 | rebalance down |
| 2026-12-23T18:00 | Trend pullback · 1h | sell | QQQ | 6.58 | 0.01 | rebalance down |
| 2026-12-23T18:00 | Trend pullback · 1h | sell | PLTR | 7.11 | 0.06 | rebalance down |
| 2026-12-23T18:00 | Triple EMA stack · 1h | buy | XRP-USD | 4.41 | — | entry signal |
| 2026-12-23T18:00 | Triple EMA stack · 1h | buy | SOL-USD | 4.41 | — | entry signal |
| 2026-12-23T18:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 3.31 | — | entry signal |
| 2026-12-23T17:45 | Opening range 30m | buy | TQQQ | 2.73 | — | rebalance up |
| 2026-12-23T17:45 | Opening range 30m | buy | SPY | 8.39 | — | entry signal |
| 2026-12-23T17:45 | Opening range 30m | sell | ETHU | 5.74 | 0.09 | rebalance down |
| 2026-12-23T17:45 | Opening range 30m | sell | COIN | 5.37 | -0.01 | rebalance down |
| 2026-12-23T17:45 | Opening range 15m | buy | TQQQ | 3.22 | — | rebalance up |
| 2026-12-23T17:45 | Opening range 15m | buy | SPY | 6.65 | — | entry signal |
| 2026-12-23T17:45 | Opening range 15m | buy | SOXL | 6.65 | — | entry signal |
| 2026-12-23T17:45 | Opening range 15m | sell | PLTR | 5.43 | -0.01 | rebalance down |
| 2026-12-23T17:45 | Opening range 15m | sell | ETHU | 5.67 | 0.09 | rebalance down |
| 2026-12-23T17:45 | Opening range 15m | sell | COIN | 5.41 | -0.01 | rebalance down |
| 2026-12-23T17:40 | Agent (aggressive) | sell | SOXL | 41.19 | 0.60 | selected signal exited |
| 2026-12-23T17:40 | Agent | sell | SOXL | 15.53 | 0.23 | selected signal exited |
| 2026-12-23T17:40 | Opening range 30m | buy | TQQQ | 3.60 | — | entry signal |
| 2026-12-23T17:40 | Opening range 30m | buy | QQQ | 10.45 | — | entry signal |
| 2026-12-23T17:40 | Opening range 30m | buy | NVDA | 4.75 | — | rebalance up |
| 2026-12-23T17:40 | Opening range 30m | sell | TSLA | 6.28 | 0.00 | rebalance down |
| 2026-12-23T17:40 | Opening range 30m | sell | PLTR | 6.17 | -0.02 | rebalance down |
| 2026-12-23T17:40 | Opening range 30m | sell | BITX | 6.35 | 0.05 | rebalance down |
| 2026-12-23T17:40 | Opening range 15m | buy | TQQQ | 1.90 | — | entry signal |
| 2026-12-23T17:40 | Opening range 15m | buy | QQQ | 9.11 | — | entry signal |
| 2026-12-23T17:40 | Opening range 15m | sell | TSLA | 5.48 | 0.00 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
