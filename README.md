# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T13:35:05.000106+00:00 · 82850 ticks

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

Today: 10380 decisions in 2076 calls, $0.1453 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T13:35 | 2 / 1 / 2 | cash |  |
| Breezy | 2026-12-03T13:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-03T13:35 | 1 / 4 / 0 | ETH-USD 62% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.52 | 16.52 | 0 | — | 14.76 | 4.92 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.79 | 0.82 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.82 | 4.82 | 0 | — | 5.55 | 1.56 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 104.11 | 4.11 | 70 | 45.7 | 11.27 | 1.73 | -16.77 | 63 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.20 | 0.20 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 4.33 | 1.46 | -4.78 | 208 |
| 10 | Agent (rotation) | meta | 98.55 | -1.45 | 267 | 34.1 | 6.78 | 2.21 | -4.98 | 183 |
| 11 | Hold SPY | benchmark | 97.96 | -2.04 | 0 | — | -4.35 | -1.03 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.31 | -2.69 | 26 | 19.2 | -1.49 | -1.02 | -6.05 | 24 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.21 | -4.79 | 185 | 33.5 | -1.34 | -1.38 | -4.17 | 50 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.00 | -4.06 | -7.38 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.86 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.76 | -6.24 | 0 | — | -8.56 | -1.73 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.14 | -9.86 | 528 | 36.4 | -2.66 | -0.71 | -11.39 | 532 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.71 | -10.91 | 21 |
| 19 | Trend pullback · 1h | trend | 88.61 | -11.39 | 126 | 23.0 | -4.31 | -3.36 | -5.90 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.37 | -4.09 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum | meta | 85.58 | -14.42 | 29 | 41.4 | -43.99 | -1.73 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.71 | -16.30 | 22 | 18.2 | -19.15 | -4.19 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.33 | -1.10 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.22 | -17.78 | 196 | 40.3 | -17.17 | -3.36 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.97 | -5.94 | -17.06 | 63 |
| 26 | Opening range 15m | breakout | 80.21 | -19.79 | 696 | 33.2 | -15.41 | -4.02 | -21.01 | 692 |
| 27 | Parabolic SAR · 1h | trend | 78.76 | -21.24 | 235 | 29.4 | -25.36 | -5.87 | -28.40 | 182 |
| 28 | Volume breakout · 1h | breakout | 78.47 | -21.53 | 208 | 33.7 | -18.08 | -7.83 | -20.33 | 62 |
| 29 | Agent (aggressive) | meta | 78.22 | -21.78 | 126 | 35.7 | -10.43 | -2.70 | -13.75 | 90 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 76.20 | -23.80 | 3 | 0.0 | -17.71 | -1.91 | -33.66 | 1 |
| 31 | Agent | meta | 76.18 | -23.82 | 275 | 36.7 | -24.16 | -5.21 | -26.39 | 206 |
| 32 | Keltner breakout · 1h | breakout | 75.69 | -24.30 | 154 | 22.7 | -21.69 | -5.32 | -23.85 | 139 |
| 33 | Donchian 55/20 · 1h | breakout | 74.98 | -25.02 | 101 | 11.9 | -25.30 | -6.42 | -27.06 | 75 |
| 34 | Connors RSI(2) · 1h | reversion | 74.51 | -25.49 | 264 | 39.0 | -15.09 | -6.66 | -15.31 | 66 |
| 35 | Max aggression: 1-day momentum | meta | 74.51 | -25.49 | 37 | 29.7 | -50.35 | -2.88 | -63.62 | 36 |
| 36 | ADX DI cross · 1h | trend | 74.18 | -25.82 | 281 | 19.9 | -34.22 | -5.95 | -38.48 | 282 |
| 37 | Ichimoku · 1h | trend | 73.66 | -26.34 | 127 | 15.0 | -25.60 | -6.28 | -26.48 | 95 |
| 38 | Daily: Momentum burst | daily | 72.91 | -27.09 | 32 | 18.8 | -30.64 | -4.09 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.85 | -29.15 | 230 | 18.3 | -34.28 | -6.10 | -38.98 | 208 |
| 40 | Bollinger breakout · 1h | breakout | 68.96 | -31.04 | 228 | 23.2 | -29.53 | -7.64 | -31.32 | 193 |
| 41 | MACD zero-line · 1h | trend | 67.19 | -32.81 | 218 | 20.6 | -31.85 | -7.85 | -35.12 | 193 |
| 42 | OBV trend · 1h | momentum | 66.60 | -33.40 | 352 | 19.0 | -37.58 | -9.60 | -38.30 | 210 |
| 43 | RSI momentum · 1h | momentum | 66.40 | -33.60 | 212 | 15.6 | -40.10 | -8.49 | -41.86 | 191 |
| 44 | Donchian 20/10 · 1h | breakout | 64.72 | -35.28 | 196 | 16.3 | -34.56 | -7.17 | -39.38 | 187 |
| 45 | EMA 20/50 cross · 1h | trend | 64.19 | -35.81 | 145 | 9.7 | -35.43 | -9.90 | -36.29 | 119 |
| 46 | Triple EMA stack · 1h | trend | 64.16 | -35.84 | 187 | 14.4 | -37.43 | -8.98 | -38.50 | 157 |
| 47 | Stochastic reversion · 1h | reversion | 63.56 | -36.44 | 450 | 39.1 | -37.47 | -3.99 | -42.29 | 424 |
| 48 | ROC + volume · 1h | momentum | 63.47 | -36.53 | 501 | 26.7 | -32.06 | -5.72 | -35.57 | 310 |
| 49 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -39.91 | -6.12 | -41.40 | 1 |
| 50 | MFI reversion · 1h | reversion | 61.81 | -38.19 | 580 | 32.6 | -35.38 | -5.07 | -39.21 | 189 |
| 51 | Heikin-Ashi · 1h | trend | 61.72 | -38.28 | 614 | 24.1 | -42.71 | -7.78 | -44.78 | 606 |
| 52 | EMA 9/21 cross · 1h | trend | 61.40 | -38.60 | 328 | 12.5 | -36.84 | -7.54 | -42.00 | 298 |
| 53 | MACD cross · 1h | trend | 60.25 | -39.75 | 531 | 22.6 | -48.61 | -8.83 | -52.35 | 492 |
| 54 | Agent (ML meta-label) | meta | 54.72 | -45.28 | 2127 | 25.8 | -17.50 | -2.07 | -23.03 | 262 |
| 55 | CCI reversion · 1h | reversion | 54.35 | -45.65 | 501 | 39.3 | -48.29 | -7.48 | -52.97 | 491 |
| 56 | VWAP momentum · 1h | momentum | 52.36 | -47.64 | 1198 | 22.6 | -56.76 | -11.25 | -57.02 | 1158 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.45 | -9.10 | -56.18 | 707 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.30 | -9.28 | -58.50 | 575 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -38.73 | -98.88 | 5290 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.12 | -29.48 | -82.15 | 1370 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.17 | -38.75 | -93.17 | 2330 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.70 | -28.35 | -89.74 | 1847 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.05 | -29.57 | -89.05 | 2177 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.62 | -23.13 | -85.66 | 1818 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -43.34 | -97.91 | 3322 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.95 | -40.16 | -95.95 | 3259 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.35 | -31.76 | -92.35 | 2135 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.09 | -28.52 | -79.09 | 1511 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -56.35 | -99.73 | 6212 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.09 | -32.00 | -92.09 | 2433 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.63 | -32.68 | -93.63 | 3059 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.63 | -99.79 | 5935 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.55 | -38.90 | -92.56 | 2164 |
| 74 | Bollinger reversion · 1h ⛔ | reversion | 50.14 | -49.86 | 434 | 35.9 | -39.77 | -4.73 | -42.95 | 438 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.82 | -17.93 | -48.82 | 656 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.32 | -20.95 | -76.34 | 1582 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.93 | -43.65 | -96.93 | 3150 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.13 | -58.17 | -99.14 | 5043 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.47 | -21.11 | -67.52 | 1181 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.81 | -38.26 | -93.81 | 2614 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.59 | -5.36 | -50.76 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.12 | -27.61 | -81.12 | 1592 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -67.85 | -99.75 | 6362 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.97 | -31.13 | -92.05 | 2471 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.21 | -20.11 | -85.39 | 2002 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.18 | -32.89 | -92.25 | 2134 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.26 | -47.45 | -98.29 | 3992 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.56 | -42.50 | -89.57 | 2145 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.40 | -26.08 | -65.40 | 750 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.31 | -22.13 | -69.47 | 1131 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.64 | -19.46 | -86.79 | 1829 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.17 | -50.34 | -98.19 | 4339 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -89.40 | -99.92 | 8103 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.98 | -5.87 | -51.61 | 309 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T13:30 | Agent (ML meta-label) | sell | XRP-USD | 13.58 | -0.18 | selected signal exited |
| 2026-12-03T13:30 | Agent (ML meta-label) | sell | SOL-USD | 13.63 | -0.09 | selected signal exited |
| 2026-12-03T13:07 | Agent (ML meta-label) | buy | XRP-USD | 13.76 | — | entry |
| 2026-12-03T13:07 | Agent (ML meta-label) | buy | SOL-USD | 9.36 | — | rebalance up |
| 2026-12-03T13:05 | Agent (ML meta-label) | sell | XRP-USD | 13.73 | 0.06 | selected signal exited |
| 2026-12-03T13:05 | Agent (ML meta-label) | sell | SOL-USD | 9.36 | 0.06 | rebalance down |
| 2026-12-03T13:05 | Agent (ML meta-label) | sell | ETH-USD | 13.76 | 0.09 | selected signal exited |
| 2026-12-03T13:05 | Agent (ML meta-label) | sell | DOGE-USD | 13.77 | 0.10 | selected signal exited |
| 2026-12-03T13:00 | Agent (ML meta-label) | buy | XRP-USD | 13.67 | — | entry |
| 2026-12-03T13:00 | Agent (ML meta-label) | buy | SOL-USD | 13.67 | — | entry |
| 2026-12-03T13:00 | Agent (ML meta-label) | buy | ETH-USD | 13.67 | — | entry |
| 2026-12-03T13:00 | Agent (ML meta-label) | buy | DOGE-USD | 13.67 | — | entry |
| 2026-12-03T13:00 | Stochastic reversion · 1h | buy | XRP-USD | 7.93 | — | entry signal |
| 2026-12-03T13:00 | Stochastic reversion · 1h | buy | SOL-USD | 7.93 | — | entry signal |
| 2026-12-03T13:00 | Stochastic reversion · 1h | buy | DOGE-USD | 7.93 | — | entry signal |
| 2026-12-03T13:00 | Stochastic reversion · 1h | sell | ETH-USD | 4.78 | -0.07 | rebalance down |
| 2026-12-03T12:50 | Agent (ML meta-label) | sell | BTC-USD | 13.33 | -0.56 | selected signal exited |
| 2026-12-03T12:50 | Stochastic reversion · 1h | buy | ETH-USD | 3.68 | — | rebalance up |
| 2026-12-03T12:50 | Stochastic reversion · 1h | sell | BTC-USD | 8.80 | -0.40 | stop-loss |
| 2026-12-03T12:40 | Agent (ML meta-label) | sell | ETH-USD | 13.69 | -0.06 | selected signal exited |
| 2026-12-03T12:36 | Agent (ML meta-label) | buy | ETH-USD | 13.75 | — | entry |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 13:35:05.000106+00:00 -> 2026-12-03 13:45:05.000106+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
