# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T12:35:05.000135+00:00 · 82799 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.18 (-23.82%)

Closed trades 275, win rate 36.7%, fees £7.34, max drawdown -26.28%.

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

Today: 9615 decisions in 1923 calls, $0.1346 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T12:35 | 0 / 0 / 5 | cash |  |
| Breezy | 2026-12-03T12:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-03T12:35 | 1 / 4 / 0 | cash |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.64 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.59 | 16.59 | 0 | — | 14.76 | 4.92 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.79 | 0.82 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.88 | 4.88 | 0 | — | 5.55 | 1.56 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 104.17 | 4.17 | 70 | 45.7 | 11.27 | 1.73 | -16.77 | 63 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.27 | 0.27 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 4.32 | 1.46 | -4.78 | 208 |
| 10 | Agent (rotation) | meta | 98.59 | -1.41 | 267 | 34.1 | 6.78 | 2.21 | -4.98 | 183 |
| 11 | Hold SPY | benchmark | 98.02 | -1.98 | 0 | — | -4.35 | -1.03 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.36 | -2.65 | 26 | 19.2 | -1.49 | -1.02 | -6.05 | 24 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.21 | -4.79 | 185 | 33.5 | -1.11 | -1.10 | -4.17 | 49 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.00 | -4.06 | -7.38 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.86 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.82 | -6.18 | 0 | — | -8.56 | -1.73 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.14 | -9.86 | 528 | 36.4 | -2.66 | -0.71 | -11.39 | 532 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.71 | -10.91 | 21 |
| 19 | Trend pullback · 1h | trend | 88.61 | -11.39 | 126 | 23.0 | -4.31 | -3.36 | -5.90 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.37 | -4.09 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum | meta | 85.58 | -14.42 | 29 | 41.4 | -43.99 | -1.73 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.72 | -16.28 | 22 | 18.2 | -19.15 | -4.19 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.33 | -1.10 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.22 | -17.78 | 196 | 40.3 | -17.17 | -3.36 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.94 | -5.92 | -17.01 | 63 |
| 26 | Opening range 15m | breakout | 80.21 | -19.79 | 696 | 33.2 | -15.41 | -4.02 | -21.01 | 692 |
| 27 | Parabolic SAR · 1h | trend | 78.79 | -21.21 | 235 | 29.4 | -25.24 | -5.85 | -28.31 | 182 |
| 28 | Volume breakout · 1h | breakout | 78.50 | -21.50 | 208 | 33.7 | -18.02 | -7.79 | -20.33 | 61 |
| 29 | Agent (aggressive) | meta | 78.22 | -21.78 | 126 | 35.7 | -10.43 | -2.70 | -13.75 | 90 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 76.25 | -23.75 | 3 | 0.0 | -17.71 | -1.91 | -33.66 | 1 |
| 31 | Agent | meta | 76.18 | -23.82 | 275 | 36.7 | -24.29 | -5.26 | -26.41 | 209 |
| 32 | Keltner breakout · 1h | breakout | 75.74 | -24.26 | 154 | 22.7 | -21.64 | -5.30 | -23.80 | 139 |
| 33 | Donchian 55/20 · 1h | breakout | 75.02 | -24.98 | 101 | 11.9 | -25.30 | -6.42 | -27.06 | 75 |
| 34 | Max aggression: 1-day momentum | meta | 74.56 | -25.45 | 37 | 29.7 | -50.35 | -2.88 | -63.62 | 36 |
| 35 | Connors RSI(2) · 1h | reversion | 74.51 | -25.49 | 264 | 39.0 | -15.09 | -6.66 | -15.31 | 66 |
| 36 | ADX DI cross · 1h | trend | 74.22 | -25.78 | 281 | 19.9 | -34.21 | -5.95 | -38.48 | 282 |
| 37 | Ichimoku · 1h | trend | 73.70 | -26.30 | 127 | 15.0 | -25.60 | -6.28 | -26.48 | 95 |
| 38 | Daily: Momentum burst | daily | 72.93 | -27.07 | 32 | 18.8 | -30.64 | -4.09 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.89 | -29.11 | 230 | 18.3 | -34.28 | -6.10 | -38.98 | 208 |
| 40 | Bollinger breakout · 1h | breakout | 69.00 | -31.00 | 228 | 23.2 | -29.48 | -7.62 | -31.28 | 193 |
| 41 | MACD zero-line · 1h | trend | 67.23 | -32.77 | 218 | 20.6 | -31.85 | -7.85 | -35.12 | 193 |
| 42 | OBV trend · 1h | momentum | 66.64 | -33.36 | 352 | 19.0 | -37.75 | -9.57 | -38.54 | 210 |
| 43 | RSI momentum · 1h | momentum | 66.44 | -33.56 | 212 | 15.6 | -39.72 | -8.37 | -41.70 | 191 |
| 44 | Donchian 20/10 · 1h | breakout | 64.75 | -35.25 | 196 | 16.3 | -34.56 | -7.17 | -39.38 | 187 |
| 45 | EMA 20/50 cross · 1h | trend | 64.22 | -35.78 | 145 | 9.7 | -35.43 | -9.92 | -36.10 | 119 |
| 46 | Triple EMA stack · 1h | trend | 64.20 | -35.80 | 187 | 14.4 | -37.55 | -9.06 | -38.36 | 157 |
| 47 | Stochastic reversion · 1h | reversion | 63.62 | -36.38 | 449 | 39.2 | -37.40 | -3.98 | -42.29 | 421 |
| 48 | ROC + volume · 1h | momentum | 63.50 | -36.50 | 501 | 26.7 | -32.05 | -5.71 | -35.57 | 310 |
| 49 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -40.62 | -6.24 | -41.37 | 1 |
| 50 | MFI reversion · 1h | reversion | 61.84 | -38.16 | 580 | 32.6 | -35.60 | -5.12 | -39.42 | 191 |
| 51 | Heikin-Ashi · 1h | trend | 61.76 | -38.24 | 614 | 24.1 | -42.71 | -7.78 | -44.78 | 606 |
| 52 | EMA 9/21 cross · 1h | trend | 61.44 | -38.56 | 328 | 12.5 | -36.88 | -7.56 | -42.00 | 298 |
| 53 | MACD cross · 1h | trend | 60.28 | -39.72 | 531 | 22.6 | -48.61 | -8.83 | -52.35 | 492 |
| 54 | Agent (ML meta-label) | meta | 55.02 | -44.98 | 2120 | 25.8 | -23.75 | -3.16 | -26.85 | 254 |
| 55 | CCI reversion · 1h | reversion | 54.36 | -45.64 | 501 | 39.3 | -48.29 | -7.48 | -52.97 | 491 |
| 56 | VWAP momentum · 1h | momentum | 52.39 | -47.61 | 1198 | 22.6 | -56.73 | -11.25 | -57.02 | 1157 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.47 | -9.11 | -56.08 | 706 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.30 | -9.28 | -58.50 | 575 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -38.67 | -98.88 | 5284 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.12 | -29.48 | -82.14 | 1370 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.17 | -38.83 | -93.17 | 2330 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.67 | -28.27 | -89.70 | 1845 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.05 | -29.57 | -89.05 | 2177 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.72 | -23.26 | -85.76 | 1822 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -43.31 | -97.90 | 3321 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.97 | -40.40 | -95.97 | 3271 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.22 | -31.75 | -92.22 | 2124 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.06 | -28.41 | -79.06 | 1511 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -57.66 | -99.73 | 6215 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.10 | -32.11 | -92.10 | 2434 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.62 | -32.69 | -93.62 | 3059 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -60.68 | -99.79 | 5937 |
| 73 | Bollinger reversion · 1h ⛔ | reversion | 50.15 | -49.85 | 434 | 35.9 | -40.07 | -4.77 | -42.95 | 437 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.54 | -38.87 | -92.55 | 2163 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.87 | -17.97 | -48.87 | 657 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.30 | -20.92 | -76.31 | 1580 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.93 | -43.57 | -96.93 | 3150 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -59.69 | -99.15 | 5048 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.47 | -21.11 | -67.52 | 1181 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.82 | -38.26 | -93.82 | 2614 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.59 | -5.36 | -50.76 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.12 | -27.61 | -81.12 | 1592 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -68.79 | -99.75 | 6364 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.00 | -31.07 | -92.02 | 2471 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.35 | -20.18 | -85.38 | 2004 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.32 | -33.15 | -92.33 | 2131 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -48.83 | -98.33 | 3999 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.48 | -42.31 | -89.49 | 2147 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.39 | -26.07 | -65.39 | 749 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.31 | -22.13 | -69.47 | 1131 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.63 | -19.43 | -86.64 | 1829 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.21 | -50.91 | -98.22 | 4344 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -88.61 | -99.92 | 8105 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.14 | -5.90 | -51.63 | 309 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T12:35 | Agent (ML meta-label) | sell | ETH-USD | 13.71 | -0.04 | selected signal exited |
| 2026-12-03T12:30 | Agent (ML meta-label) | buy | ETH-USD | 13.76 | — | entry |
| 2026-12-03T12:15 | Agent (ML meta-label) | sell | ETH-USD | 13.64 | -0.14 | selected signal exited |
| 2026-12-03T12:10 | Agent (ML meta-label) | buy | ETH-USD | 13.78 | — | entry |
| 2026-12-03T12:10 | Stochastic reversion · 1h | sell | SOL-USD | 8.79 | -0.41 | stop-loss |
| 2026-12-03T12:10 | Bollinger reversion · 1h | sell | ETH-USD | 12.39 | -0.28 | Kill switch: down 50% from peak |
| 2026-12-03T12:10 | Bollinger reversion · 1h | sell | DOGE-USD | 12.39 | -0.29 | Kill switch: down 50% from peak |
| 2026-12-03T12:06 | Agent (ML meta-label) | sell | SOL-USD | 13.77 | -0.08 | selected signal exited |
| 2026-12-03T12:05 | Agent (ML meta-label) | buy | SOL-USD | 13.85 | — | entry |
| 2026-12-03T12:00 | Bollinger reversion · 1h | buy | ETH-USD | 12.68 | — | entry signal |
| 2026-12-03T12:00 | Bollinger reversion · 1h | buy | DOGE-USD | 12.68 | — | entry signal |
| 2026-12-03T11:50 | Agent (ML meta-label) | buy | BTC-USD | 13.89 | — | entry |
| 2026-12-03T11:45 | Agent (ML meta-label) | sell | SOL-USD | 13.87 | -0.02 | selected signal exited |
| 2026-12-03T11:45 | Agent (ML meta-label) | sell | BTC-USD | 13.79 | -0.14 | selected signal exited |
| 2026-12-03T11:40 | Agent (ML meta-label) | buy | SOL-USD | 13.89 | — | entry |
| 2026-12-03T11:07 | Agent (ML meta-label) | buy | BTC-USD | 13.93 | — | entry |
| 2026-12-03T11:05 | Agent (ML meta-label) | sell | SOL-USD | 13.88 | -0.06 | selected signal exited |
| 2026-12-03T11:00 | Agent (ML meta-label) | buy | SOL-USD | 13.95 | — | entry |
| 2026-12-03T10:50 | Agent (ML meta-label) | sell | SOL-USD | 13.90 | -0.10 | selected signal exited |
| 2026-12-03T10:50 | Agent (ML meta-label) | sell | ETH-USD | 13.92 | -0.08 | selected signal exited |
| 2026-12-03T10:50 | Agent (ML meta-label) | sell | BTC-USD | 13.96 | -0.05 | selected signal exited |
| 2026-12-03T10:35 | Agent (ML meta-label) | buy | SOL-USD | 14.00 | — | entry |
| 2026-12-03T10:35 | Agent (ML meta-label) | buy | ETH-USD | 14.00 | — | entry |
| 2026-12-03T10:05 | Agent (ML meta-label) | sell | SOL-USD | 14.01 | 0.00 | selected signal exited |
| 2026-12-03T10:05 | Agent (ML meta-label) | sell | ETH-USD | 13.99 | -0.02 | selected signal exited |
| 2026-12-03T10:00 | Agent (ML meta-label) | buy | SOL-USD | 14.01 | — | entry |
| 2026-12-03T10:00 | Agent (ML meta-label) | buy | ETH-USD | 14.01 | — | entry |
| 2026-12-03T10:00 | Agent (ML meta-label) | buy | BTC-USD | 14.01 | — | entry |
| 2026-12-03T10:00 | Stochastic reversion · 1h | buy | SOL-USD | 9.20 | — | entry signal |
| 2026-12-03T10:00 | Stochastic reversion · 1h | buy | ETH-USD | 9.20 | — | entry signal |
| 2026-12-03T10:00 | Stochastic reversion · 1h | buy | BTC-USD | 9.20 | — | entry signal |
| 2026-12-03T09:40 | Hold BTC | sell | BTC-USD | 62.98 | -5.40 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-03T09:40 | Stochastic reversion · 1h | sell | XRP-USD | 7.07 | -0.23 | stop-loss |
| 2026-12-03T09:40 | Stochastic reversion · 1h | sell | SOL-USD | 7.01 | -0.29 | stop-loss |
| 2026-12-03T09:40 | Stochastic reversion · 1h | sell | ETH-USD | 7.00 | -0.30 | stop-loss |
| 2026-12-03T09:40 | Stochastic reversion · 1h | sell | DOGE-USD | 7.03 | -0.27 | stop-loss |
| 2026-12-03T09:40 | Bollinger reversion · 1h | sell | XRP-USD | 12.52 | -0.36 | stop-loss |
| 2026-12-03T09:40 | Bollinger reversion · 1h | sell | DOGE-USD | 12.45 | -0.43 | stop-loss |
| 2026-12-03T09:20 | Stochastic reversion · 1h | sell | BTC-USD | 7.09 | -0.22 | stop-loss |
| 2026-12-03T09:00 | Bollinger reversion · 1h | buy | XRP-USD | 12.88 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 12:35:05.000135+00:00 -> 2026-12-03 12:45:05.000135+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
