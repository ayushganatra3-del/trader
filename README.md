# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T00:30:05.000150+00:00 · 109382 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.58 (-23.42%)

Closed trades 368, win rate 40.2%, fees £9.09, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-22 | NNI 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12%, JUSH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-22)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.35 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, PLTR 6.4, TSLA 6.2, META 5.9, QQQ 4.5, AMD 3.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 465 decisions in 93 calls, $0.0066 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T00:30 | 0 / 0 / 5 | cash |  |
| Breezy | 2026-12-23T00:30 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-23T00:30 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.16 | +16.17% | 12 |
| MFI reversion | BITX | 2.50 | +12.56% | 8 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| CCI reversion | AMZN | 2.38 | +1.99% | 9 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.85 | 19.85 | 0 | — | 7.12 | 2.31 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.86 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.85 | 4.85 | 39 | 53.8 | 0.65 | 0.29 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.69 | -0.27 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.27 | 3.48 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.30 | 2.30 | 90 | 45.6 | 16.42 | 2.24 | -13.58 | 68 |
| 7 | Three white soldiers · 1h | momentum | 100.96 | 0.96 | 37 | 29.7 | 5.30 | 1.34 | -3.43 | 22 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.51 | 0.51 | 0 | — | 0.77 | 0.30 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -4.49 | -0.93 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.70 | -3.30 | 237 | 35.0 | -3.20 | -2.07 | -6.78 | 39 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -2.45 | -0.54 | -9.40 | 249 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.14 | -5.86 | 0 | — | -6.04 | -1.05 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.67 | -8.33 | 61 | 26.2 | -12.70 | -1.67 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.31 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.20 | -1.36 | -13.36 | 63 |
| 20 | Opening range 30m | breakout | 83.75 | -16.25 | 669 | 36.0 | -9.06 | -2.59 | -10.11 | 495 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.30 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.32 | -18.68 | 172 | 41.9 | 1.73 | 0.63 | -7.24 | 82 |
| 23 | Trend pullback · 1h | trend | 80.55 | -19.45 | 150 | 20.7 | -13.55 | -5.19 | -13.99 | 35 |
| 24 | Daily: Bullish score | daily | 80.24 | -19.76 | 28 | 21.4 | -12.80 | -3.23 | -15.36 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.22 | -21.77 | 3 | 0.0 | -8.91 | -0.78 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 368 | 40.2 | -16.33 | -3.38 | -21.10 | 196 |
| 27 | Parabolic SAR · 1h | trend | 74.54 | -25.46 | 302 | 29.1 | -29.14 | -4.88 | -34.93 | 192 |
| 28 | Opening range 15m | breakout | 74.16 | -25.84 | 863 | 34.1 | -17.24 | -4.56 | -17.78 | 644 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -22.82 | -4.05 | -23.04 | 129 |
| 30 | Volume breakout · 1h | breakout | 72.52 | -27.48 | 272 | 35.3 | -14.08 | -5.84 | -16.01 | 64 |
| 31 | Keltner breakout · 1h | breakout | 70.84 | -29.16 | 212 | 28.8 | -24.23 | -4.82 | -30.41 | 151 |
| 32 | ADX DI cross · 1h | trend | 69.50 | -30.50 | 371 | 21.6 | -32.79 | -5.11 | -37.34 | 300 |
| 33 | Connors RSI(2) · 1h | reversion | 69.31 | -30.69 | 324 | 39.5 | -14.76 | -7.03 | -15.61 | 91 |
| 34 | Ichimoku · 1h | trend | 68.33 | -31.67 | 150 | 16.0 | -22.49 | -5.36 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.51 | -32.49 | 295 | 28.8 | -27.13 | -5.11 | -34.64 | 201 |
| 36 | Donchian 55/20 · 1h | breakout | 67.03 | -32.97 | 131 | 13.7 | -27.75 | -6.71 | -28.24 | 91 |
| 37 | Daily: Momentum burst | daily | 66.45 | -33.55 | 41 | 14.6 | -33.96 | -4.36 | -37.58 | 36 |
| 38 | MACD zero-line · 1h | trend | 66.45 | -33.55 | 271 | 27.3 | -24.66 | -4.85 | -30.48 | 177 |
| 39 | Supertrend · 1h | trend | 66.17 | -33.83 | 292 | 25.0 | -29.36 | -4.56 | -34.02 | 199 |
| 40 | RSI momentum · 1h | momentum | 64.65 | -35.35 | 267 | 19.1 | -30.43 | -5.62 | -35.75 | 184 |
| 41 | Donchian 20/10 · 1h | breakout | 64.01 | -35.99 | 257 | 23.0 | -29.55 | -5.13 | -35.29 | 185 |
| 42 | Stochastic reversion · 1h | reversion | 61.67 | -38.33 | 618 | 38.5 | -36.50 | -3.58 | -42.13 | 435 |
| 43 | Max aggression: 1-day momentum | meta | 61.39 | -38.61 | 47 | 29.8 | -26.88 | -0.70 | -55.29 | 34 |
| 44 | Hold BTC | benchmark | 61.03 | -38.97 | 7 | 14.3 | -43.58 | -4.58 | -51.23 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 60.97 | -39.03 | 182 | 11.0 | -26.55 | -5.62 | -29.64 | 113 |
| 46 | Heikin-Ashi · 1h | trend | 60.08 | -39.92 | 786 | 26.1 | -34.61 | -4.97 | -39.22 | 599 |
| 47 | ROC + volume · 1h | momentum | 58.31 | -41.69 | 636 | 29.4 | -33.88 | -5.20 | -40.07 | 321 |
| 48 | Triple EMA stack · 1h | trend | 57.32 | -42.68 | 245 | 15.5 | -30.48 | -6.12 | -33.33 | 154 |
| 49 | EMA 9/21 cross · 1h | trend | 56.35 | -43.65 | 403 | 14.9 | -32.13 | -5.35 | -37.26 | 277 |
| 50 | Max aggression: 5-day momentum | meta | 55.95 | -44.05 | 38 | 34.2 | -58.61 | -2.28 | -67.77 | 24 |
| 51 | OBV trend · 1h | momentum | 55.31 | -44.69 | 472 | 20.1 | -40.53 | -8.52 | -41.68 | 212 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.75 | -8.49 | -61.62 | 649 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.09 | -8.87 | -58.41 | 599 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -32.71 | -98.90 | 5360 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.32 | -25.66 | -83.92 | 1354 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.15 | -35.01 | -92.47 | 2240 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.14 | -23.75 | -89.57 | 1807 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.53 | -27.13 | -88.96 | 2133 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.29 | -21.74 | -82.29 | 1739 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.39 | -36.51 | -97.49 | 3272 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.52 | -37.20 | -95.69 | 3201 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.65 | -29.79 | -91.84 | 2177 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.91 | -25.70 | -77.55 | 1468 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -48.12 | -99.73 | 6120 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -45.75 | -6.14 | -52.76 | 486 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.75 | -26.43 | -91.17 | 2368 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.22 | -31.46 | -93.22 | 2966 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.75 | -50.38 | -99.76 | 5775 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.93 | -32.34 | -92.38 | 2115 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.23 | -22.69 | -53.24 | 659 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.05 | -23.93 | -84.90 | 1876 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.47 | -9.28 | -59.45 | 1141 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.99 | -40.28 | -96.18 | 3037 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -27.74 | -3.00 | -31.53 | 213 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.66 | -5.71 | -49.73 | 485 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -49.48 | -99.18 | 4965 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.92 | -18.59 | -68.81 | 1211 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.33 | -33.03 | -93.70 | 2610 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.59 | -4.36 | -42.45 | 422 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.01 | -4.06 | -45.50 | 266 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.61 | -26.06 | -82.76 | 1557 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -52.96 | -99.73 | 6226 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.52 | -27.55 | -92.57 | 2450 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.62 | -22.12 | -86.77 | 1936 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.66 | -27.38 | -91.66 | 2102 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -44.36 | -98.39 | 3947 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.52 | -39.46 | -90.93 | 2240 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.30 | -23.36 | -66.97 | 811 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.06 | -15.92 | -65.61 | 1077 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.20 | -16.51 | -87.54 | 1833 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -43.42 | -98.27 | 4286 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -82.37 | -99.90 | 7798 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.86 | -4.07 | -42.06 | 188 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.32 | -4.81 | -45.61 | 269 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-23T00:25 | ROC + volume · 1h | buy | ETH-USD | 11.64 | — | rebalance up |
| 2026-12-23T00:25 | ROC + volume · 1h | sell | DOGE-USD | 11.64 | -0.10 | stop-loss |
| 2026-12-23T00:25 | EMA 20/50 cross · 1h | buy | ETH-USD | 1.75 | — | entry |
| 2026-12-23T00:25 | EMA 20/50 cross · 1h | sell | SOL-USD | 1.75 | -0.06 | stop-loss |
| 2026-12-23T00:20 | ROC + volume · 1h | buy | ETH-USD | 2.94 | — | entry |
| 2026-12-23T00:20 | ROC + volume · 1h | buy | DOGE-USD | 4.35 | — | rebalance up |
| 2026-12-23T00:20 | ROC + volume · 1h | sell | SOL-USD | 7.30 | 0.08 | stop-loss |
| 2026-12-23T00:10 | Keltner breakout · 1h | sell | ETH-USD | 6.97 | -0.07 | stop-loss |
| 2026-12-23T00:10 | Bollinger breakout · 1h | sell | ETH-USD | 13.41 | -0.15 | stop-loss |
| 2026-12-23T00:10 | ROC + volume · 1h | buy | DOGE-USD | 7.38 | — | entry |
| 2026-12-23T00:10 | ROC + volume · 1h | sell | BTC-USD | 7.36 | 0.07 | stop-loss |
| 2026-12-22T23:40 | Agent (rotation) | sell | SOL-USD | 8.01 | 0.04 | selected signal exited |
| 2026-12-22T23:40 | Agent (rotation) | sell | BTC-USD | 8.08 | 0.12 | selected signal exited |
| 2026-12-22T23:40 | Squeeze breakout · 1h | sell | SOL-USD | 21.33 | 0.10 | stop-loss |
| 2026-12-22T23:40 | Squeeze breakout · 1h | sell | BTC-USD | 21.53 | 0.31 | stop-loss |
| 2026-12-22T23:40 | Keltner breakout · 1h | buy | ETH-USD | 7.04 | — | entry |
| 2026-12-22T23:40 | Keltner breakout · 1h | sell | BTC-USD | 7.04 | 0.10 | stop-loss |
| 2026-12-22T23:40 | Bollinger breakout · 1h | buy | ETH-USD | 9.43 | — | rebalance up |
| 2026-12-22T23:40 | Bollinger breakout · 1h | sell | BTC-USD | 9.60 | 0.05 | stop-loss |
| 2026-12-22T23:30 | Agent (rotation) | sell | DOGE-USD | 8.32 | 0.38 | selected signal exited |
| 2026-12-22T23:30 | Squeeze breakout · 1h | sell | DOGE-USD | 22.04 | 1.01 | stop-loss |
| 2026-12-22T23:30 | Bollinger breakout · 1h | buy | ETH-USD | 4.13 | — | entry |
| 2026-12-22T23:30 | Bollinger breakout · 1h | buy | BTC-USD | 3.45 | — | rebalance up |
| 2026-12-22T23:30 | Bollinger breakout · 1h | sell | DOGE-USD | 7.58 | 0.35 | stop-loss |
| 2026-12-22T23:15 | Volume breakout · 1h | buy | ETH-USD | 10.50 | — | entry |
| 2026-12-22T23:15 | Volume breakout · 1h | sell | SOL-USD | 4.22 | 0.06 | rebalance down |
| 2026-12-22T23:15 | Volume breakout · 1h | sell | DOGE-USD | 4.24 | 0.07 | rebalance down |
| 2026-12-22T23:15 | Volume breakout · 1h | sell | BTC-USD | 4.37 | 0.11 | rebalance down |
| 2026-12-22T23:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 1.81 | — | entry signal |
| 2026-12-22T22:00 | Three white soldiers · 1h | buy | XRP-USD | 25.49 | — | entry signal |
| 2026-12-22T22:00 | Donchian 55/20 · 1h | buy | DOGE-USD | 3.44 | — | entry signal |
| 2026-12-22T22:00 | Donchian 55/20 · 1h | buy | BTC-USD | 6.11 | — | entry signal |
| 2026-12-22T22:00 | OBV trend · 1h | buy | BTC-USD | 2.94 | — | entry signal |
| 2026-12-22T22:00 | MACD zero-line · 1h | buy | XRP-USD | 13.48 | — | entry signal |
| 2026-12-22T22:00 | MACD zero-line · 1h | buy | ETH-USD | 13.51 | — | entry signal |
| 2026-12-22T22:00 | MACD zero-line · 1h | sell | SOL-USD | 3.44 | 0.05 | rebalance down |
| 2026-12-22T22:00 | MACD zero-line · 1h | sell | DOGE-USD | 3.45 | 0.05 | rebalance down |
| 2026-12-22T22:00 | MACD zero-line · 1h | sell | BTC-USD | 3.44 | 0.05 | rebalance down |
| 2026-12-22T22:00 | Triple EMA stack · 1h | buy | DOGE-USD | 3.47 | — | entry signal |
| 2026-12-22T22:00 | Triple EMA stack · 1h | buy | BTC-USD | 4.10 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
