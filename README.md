# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T11:05:05.000140+00:00 · 82725 ticks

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

Today: 8505 decisions in 1701 calls, $0.1190 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T11:05 | 1 / 4 / 0 | cash |  |
| Breezy | 2026-12-03T11:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-03T11:05 | 2 / 3 / 0 | cash |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.65 | 16.65 | 0 | — | 14.76 | 4.92 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.79 | 0.82 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.94 | 4.94 | 0 | — | 5.55 | 1.56 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 104.23 | 4.23 | 70 | 45.7 | 11.27 | 1.73 | -16.77 | 63 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.32 | 0.32 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 4.33 | 1.46 | -4.78 | 208 |
| 10 | Agent (rotation) | meta | 98.63 | -1.37 | 267 | 34.1 | 6.78 | 2.21 | -4.98 | 183 |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -4.35 | -1.03 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.39 | -2.61 | 26 | 19.2 | -1.49 | -1.02 | -6.05 | 24 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.21 | -4.79 | 185 | 33.5 | -1.34 | -1.38 | -4.17 | 50 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.00 | -4.06 | -7.38 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.86 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.87 | -6.13 | 0 | — | -8.56 | -1.73 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.14 | -9.86 | 528 | 36.4 | -2.66 | -0.71 | -11.39 | 532 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.71 | -10.91 | 21 |
| 19 | Trend pullback · 1h | trend | 88.61 | -11.39 | 126 | 23.0 | -4.31 | -3.36 | -5.90 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.37 | -4.09 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum | meta | 85.58 | -14.42 | 29 | 41.4 | -43.99 | -1.73 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.73 | -16.27 | 22 | 18.2 | -19.15 | -4.19 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.33 | -1.10 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.22 | -17.78 | 196 | 40.3 | -17.17 | -3.36 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.89 | -5.89 | -17.01 | 63 |
| 26 | Opening range 15m | breakout | 80.21 | -19.79 | 696 | 33.2 | -15.41 | -4.02 | -21.01 | 692 |
| 27 | Parabolic SAR · 1h | trend | 78.82 | -21.18 | 235 | 29.4 | -25.24 | -5.85 | -28.31 | 182 |
| 28 | Volume breakout · 1h | breakout | 78.52 | -21.48 | 208 | 33.7 | -18.08 | -7.83 | -20.33 | 62 |
| 29 | Agent (aggressive) | meta | 78.22 | -21.78 | 126 | 35.7 | -10.43 | -2.70 | -13.75 | 90 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 76.29 | -23.71 | 3 | 0.0 | -17.71 | -1.91 | -33.66 | 1 |
| 31 | Agent | meta | 76.18 | -23.82 | 275 | 36.7 | -24.16 | -5.21 | -26.39 | 206 |
| 32 | Keltner breakout · 1h | breakout | 75.78 | -24.23 | 154 | 22.7 | -21.64 | -5.30 | -23.80 | 139 |
| 33 | Donchian 55/20 · 1h | breakout | 75.05 | -24.95 | 101 | 11.9 | -25.30 | -6.42 | -27.06 | 75 |
| 34 | Max aggression: 1-day momentum | meta | 74.59 | -25.41 | 37 | 29.7 | -50.35 | -2.88 | -63.62 | 36 |
| 35 | Connors RSI(2) · 1h | reversion | 74.51 | -25.49 | 264 | 39.0 | -15.09 | -6.66 | -15.31 | 66 |
| 36 | ADX DI cross · 1h | trend | 74.26 | -25.74 | 281 | 19.9 | -34.10 | -5.94 | -38.15 | 281 |
| 37 | Ichimoku · 1h | trend | 73.73 | -26.27 | 127 | 15.0 | -25.60 | -6.28 | -26.48 | 95 |
| 38 | Daily: Momentum burst | daily | 72.95 | -27.05 | 32 | 18.8 | -30.64 | -4.09 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.93 | -29.07 | 230 | 18.3 | -34.28 | -6.10 | -38.98 | 208 |
| 40 | Bollinger breakout · 1h | breakout | 69.03 | -30.97 | 228 | 23.2 | -29.48 | -7.62 | -31.28 | 193 |
| 41 | MACD zero-line · 1h | trend | 67.25 | -32.75 | 218 | 20.6 | -31.86 | -7.85 | -35.12 | 193 |
| 42 | OBV trend · 1h | momentum | 66.67 | -33.33 | 352 | 19.0 | -37.60 | -9.50 | -38.54 | 210 |
| 43 | RSI momentum · 1h | momentum | 66.47 | -33.52 | 212 | 15.6 | -39.90 | -8.42 | -41.80 | 191 |
| 44 | Donchian 20/10 · 1h | breakout | 64.78 | -35.22 | 196 | 16.3 | -34.56 | -7.17 | -39.38 | 187 |
| 45 | EMA 20/50 cross · 1h | trend | 64.25 | -35.76 | 145 | 9.7 | -35.42 | -9.88 | -36.28 | 119 |
| 46 | Triple EMA stack · 1h | trend | 64.23 | -35.77 | 187 | 14.4 | -37.49 | -9.00 | -38.52 | 157 |
| 47 | Stochastic reversion · 1h | reversion | 64.20 | -35.80 | 448 | 39.3 | -36.86 | -3.92 | -42.29 | 421 |
| 48 | ROC + volume · 1h | momentum | 63.52 | -36.48 | 501 | 26.7 | -32.06 | -5.72 | -35.57 | 310 |
| 49 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -38.85 | -6.29 | -39.53 | 1 |
| 50 | MFI reversion · 1h | reversion | 61.86 | -38.14 | 580 | 32.6 | -35.60 | -5.12 | -39.42 | 191 |
| 51 | Heikin-Ashi · 1h | trend | 61.79 | -38.21 | 614 | 24.1 | -43.02 | -7.87 | -44.93 | 609 |
| 52 | EMA 9/21 cross · 1h | trend | 61.47 | -38.53 | 328 | 12.5 | -36.84 | -7.54 | -42.00 | 298 |
| 53 | MACD cross · 1h | trend | 60.31 | -39.69 | 531 | 22.6 | -48.61 | -8.83 | -52.35 | 492 |
| 54 | Agent (ML meta-label) | meta | 55.72 | -44.28 | 2115 | 25.8 | -12.57 | -1.24 | -22.37 | 256 |
| 55 | CCI reversion · 1h | reversion | 54.37 | -45.63 | 501 | 39.3 | -48.29 | -7.48 | -52.97 | 491 |
| 56 | VWAP momentum · 1h | momentum | 52.41 | -47.59 | 1198 | 22.6 | -57.07 | -11.34 | -57.23 | 1163 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.05 | -8.98 | -55.91 | 695 |
| 58 | Bollinger reversion · 1h | reversion | 50.73 | -49.27 | 432 | 36.1 | -39.83 | -4.74 | -42.95 | 435 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.30 | -9.28 | -58.50 | 575 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -39.83 | -98.92 | 5307 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.12 | -29.48 | -82.14 | 1370 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.17 | -38.82 | -93.17 | 2330 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.67 | -28.27 | -89.70 | 1845 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.05 | -29.57 | -89.05 | 2177 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.79 | -23.33 | -85.83 | 1825 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -43.45 | -97.91 | 3322 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.95 | -40.15 | -95.95 | 3259 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.29 | -31.71 | -92.29 | 2130 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.09 | -28.52 | -79.09 | 1511 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -58.39 | -99.72 | 6208 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.12 | -32.14 | -92.12 | 2434 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.62 | -32.69 | -93.62 | 3059 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.79 | -99.78 | 5932 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.54 | -38.87 | -92.55 | 2163 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.82 | -17.93 | -48.82 | 656 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.43 | -21.09 | -76.43 | 1583 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.93 | -43.65 | -96.93 | 3150 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.12 | -59.73 | -99.12 | 5042 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.62 | -21.31 | -67.62 | 1183 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.89 | -39.03 | -93.89 | 2619 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.59 | -5.36 | -50.76 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.30 | -27.99 | -81.30 | 1595 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -70.31 | -99.74 | 6366 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.87 | -31.83 | -91.88 | 2472 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -84.65 | -20.83 | -84.68 | 1996 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.09 | -33.67 | -92.10 | 2134 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.27 | -49.73 | -98.27 | 3996 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.63 | -42.92 | -89.63 | 2147 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.40 | -26.08 | -65.40 | 750 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.31 | -22.13 | -69.47 | 1131 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.13 | -20.06 | -86.15 | 1824 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.17 | -51.70 | -98.17 | 4342 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -89.45 | -99.92 | 8106 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.22 | -5.92 | -51.58 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-03T09:00 | Bollinger reversion · 1h | buy | DOGE-USD | 12.88 | — | entry signal |
| 2026-12-03T07:00 | Stochastic reversion · 1h | buy | XRP-USD | 7.30 | — | entry signal |
| 2026-12-03T07:00 | Stochastic reversion · 1h | buy | SOL-USD | 7.30 | — | entry signal |
| 2026-12-03T07:00 | Stochastic reversion · 1h | buy | ETH-USD | 7.30 | — | entry signal |
| 2026-12-03T07:00 | Stochastic reversion · 1h | buy | DOGE-USD | 7.30 | — | entry signal |
| 2026-12-03T07:00 | Stochastic reversion · 1h | buy | BTC-USD | 7.30 | — | entry signal |
| 2026-12-03T05:25 | Stochastic reversion · 1h | sell | SOL-USD | 8.09 | -0.20 | stop-loss |
| 2026-12-03T05:25 | Stochastic reversion · 1h | sell | ETH-USD | 10.83 | -0.27 | stop-loss |
| 2026-12-03T05:25 | Stochastic reversion · 1h | sell | DOGE-USD | 8.11 | -0.17 | stop-loss |
| 2026-12-03T05:25 | Bollinger reversion · 1h | sell | XRP-USD | 12.84 | -0.23 | stop-loss |
| 2026-12-03T05:25 | Bollinger reversion · 1h | sell | ETH-USD | 12.81 | -0.24 | stop-loss |
| 2026-12-03T05:20 | CCI reversion · 1h | sell | SOL-USD | 13.51 | -0.25 | stop-loss |
| 2026-12-03T05:20 | Bollinger reversion · 1h | buy | XRP-USD | 4.33 | — | rebalance up |
| 2026-12-03T05:20 | Bollinger reversion · 1h | buy | ETH-USD | 4.33 | — | rebalance up |
| 2026-12-03T05:20 | Bollinger reversion · 1h | sell | SOL-USD | 10.26 | -0.21 | stop-loss |
| 2026-12-03T05:20 | Bollinger reversion · 1h | sell | DOGE-USD | 8.57 | -0.19 | stop-loss |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 11:05:05.000140+00:00 -> 2026-12-03 11:15:05.000140+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
