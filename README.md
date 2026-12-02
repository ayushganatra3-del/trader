# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T23:05:05.000225+00:00 · 82106 ticks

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
| Copy: Insider buying | 2026-12-02 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-02)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 27.26 · VIX 18.36 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, PLTR 6.4, AMZN 6.2, LABU 5.3, IWM 4.0, META 3.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 41937 decisions in 3549 calls, $0.5191 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T23:05 | 0 / 0 / 5 | cash |  |
| Breezy | 2026-12-02T23:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-02T23:05 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.07 | +1.46% | 10 |
| Stochastic reversion | LABU | 2.98 | +12.75% | 7 |
| CCI reversion | TNA | 2.86 | +6.36% | 10 |
| Triple EMA stack | LABU | 2.79 | +10.65% | 8 |
| Stochastic reversion | TNA | 2.74 | +9.57% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.67 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.29 | 16.29 | 0 | — | 14.76 | 4.96 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.79 | 0.82 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.61 | 4.61 | 0 | — | 5.55 | 1.57 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 103.91 | 3.91 | 70 | 45.7 | 11.27 | 1.74 | -16.77 | 63 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.01 | 0.01 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 4.08 | 1.40 | -4.78 | 207 |
| 10 | Agent (rotation) | meta | 98.43 | -1.57 | 267 | 34.1 | 6.78 | 2.22 | -4.98 | 183 |
| 11 | Hold SPY | benchmark | 97.77 | -2.23 | 0 | — | -4.35 | -1.04 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.18 | -2.82 | 26 | 19.2 | -1.49 | -1.03 | -6.05 | 24 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.21 | -4.79 | 185 | 33.5 | -1.52 | -1.61 | -4.17 | 50 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.00 | -4.10 | -7.38 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.87 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.58 | -6.42 | 0 | — | -8.56 | -1.74 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.14 | -9.86 | 528 | 36.4 | -2.66 | -0.71 | -11.39 | 532 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.79 | -10.91 | 21 |
| 19 | Trend pullback · 1h | trend | 88.61 | -11.39 | 126 | 23.0 | -4.31 | -3.39 | -5.90 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.37 | -4.12 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum ⏸ | meta | 85.58 | -14.42 | 29 | 41.4 | -43.99 | -1.74 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.66 | -16.34 | 22 | 18.2 | -19.15 | -4.22 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.33 | -1.11 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 195 | 40.5 | -16.93 | -3.34 | -20.11 | 150 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.21 | -6.07 | -17.17 | 65 |
| 26 | Opening range 15m | breakout | 80.21 | -19.79 | 696 | 33.2 | -15.41 | -4.05 | -21.01 | 692 |
| 27 | Parabolic SAR · 1h | trend | 78.65 | -21.35 | 235 | 29.4 | -25.36 | -5.92 | -28.40 | 182 |
| 28 | Volume breakout · 1h | breakout | 78.39 | -21.61 | 208 | 33.7 | -18.72 | -8.37 | -20.33 | 59 |
| 29 | Agent (aggressive) | meta | 78.22 | -21.78 | 126 | 35.7 | -10.43 | -2.72 | -13.75 | 90 |
| 30 | Agent | meta | 76.18 | -23.82 | 275 | 36.7 | -24.26 | -5.30 | -26.41 | 204 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 76.05 | -23.95 | 3 | 0.0 | -17.71 | -1.93 | -33.66 | 1 |
| 32 | Keltner breakout · 1h | breakout | 75.56 | -24.44 | 154 | 22.7 | -21.64 | -5.35 | -23.80 | 139 |
| 33 | Donchian 55/20 · 1h | breakout | 74.92 | -25.08 | 100 | 12.0 | -25.22 | -6.45 | -27.06 | 75 |
| 34 | Connors RSI(2) · 1h | reversion | 74.50 | -25.50 | 263 | 39.2 | -15.09 | -6.73 | -15.31 | 66 |
| 35 | Max aggression: 1-day momentum | meta | 74.37 | -25.64 | 37 | 29.7 | -50.35 | -2.91 | -63.62 | 36 |
| 36 | ADX DI cross · 1h | trend | 74.05 | -25.95 | 281 | 19.9 | -34.07 | -6.02 | -37.83 | 279 |
| 37 | Ichimoku · 1h | trend | 73.55 | -26.45 | 127 | 15.0 | -25.49 | -6.25 | -27.28 | 97 |
| 38 | Daily: Momentum burst | daily | 72.84 | -27.16 | 32 | 18.8 | -30.64 | -4.13 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.72 | -29.29 | 230 | 18.3 | -34.97 | -6.29 | -40.31 | 213 |
| 40 | Bollinger breakout · 1h | breakout | 68.85 | -31.15 | 228 | 23.2 | -29.48 | -7.69 | -31.28 | 193 |
| 41 | Hold BTC | benchmark | 68.78 | -31.22 | 3 | 0.0 | -30.57 | -5.54 | -36.10 | 1 |
| 42 | MACD zero-line · 1h | trend | 67.07 | -32.93 | 218 | 20.6 | -31.74 | -7.86 | -35.12 | 193 |
| 43 | OBV trend · 1h | momentum | 66.47 | -33.53 | 352 | 19.0 | -37.67 | -9.53 | -38.84 | 211 |
| 44 | RSI momentum · 1h | momentum | 66.27 | -33.73 | 212 | 15.6 | -39.54 | -8.36 | -41.75 | 191 |
| 45 | Stochastic reversion · 1h | reversion | 66.23 | -33.77 | 438 | 40.2 | -34.26 | -3.60 | -42.29 | 416 |
| 46 | Donchian 20/10 · 1h | breakout | 64.64 | -35.36 | 195 | 16.4 | -34.52 | -7.23 | -39.38 | 187 |
| 47 | EMA 20/50 cross · 1h | trend | 64.09 | -35.91 | 145 | 9.7 | -35.33 | -9.91 | -36.49 | 119 |
| 48 | Triple EMA stack · 1h | trend | 64.04 | -35.96 | 187 | 14.4 | -37.08 | -8.90 | -38.36 | 158 |
| 49 | ROC + volume · 1h | momentum | 63.39 | -36.61 | 501 | 26.7 | -32.15 | -5.79 | -35.57 | 310 |
| 50 | MFI reversion · 1h | reversion | 61.80 | -38.20 | 579 | 32.6 | -35.85 | -5.19 | -39.37 | 193 |
| 51 | Heikin-Ashi · 1h | trend | 61.60 | -38.40 | 614 | 24.1 | -42.86 | -7.89 | -44.93 | 608 |
| 52 | EMA 9/21 cross · 1h | trend | 61.28 | -38.72 | 328 | 12.5 | -36.88 | -7.61 | -41.99 | 299 |
| 53 | MACD cross · 1h | trend | 60.15 | -39.85 | 531 | 22.6 | -48.63 | -8.92 | -52.37 | 492 |
| 54 | Agent (ML meta-label) | meta | 56.04 | -43.96 | 2109 | 25.8 | -16.27 | -1.97 | -20.84 | 248 |
| 55 | CCI reversion · 1h | reversion | 54.87 | -45.13 | 496 | 39.7 | -47.64 | -7.40 | -53.10 | 494 |
| 56 | Bollinger reversion · 1h | reversion | 52.35 | -47.65 | 424 | 36.8 | -37.51 | -4.43 | -43.02 | 433 |
| 57 | VWAP momentum · 1h | momentum | 52.33 | -47.67 | 1196 | 22.7 | -57.14 | -11.48 | -57.50 | 1157 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.34 | -9.16 | -56.01 | 705 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.13 | -9.06 | -58.50 | 574 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -40.13 | -98.88 | 5278 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.02 | -30.01 | -82.04 | 1368 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.25 | -40.96 | -93.35 | 2344 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.56 | -28.68 | -89.73 | 1850 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.16 | -30.57 | -89.33 | 2186 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.03 | -23.92 | -86.06 | 1835 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -45.06 | -97.92 | 3327 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.07 | -43.20 | -96.13 | 3253 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.69 | -33.32 | -92.70 | 2141 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.69 | -30.03 | -79.69 | 1525 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -58.79 | -99.69 | 6176 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.02 | -32.64 | -92.18 | 2439 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.62 | -33.76 | -93.62 | 3059 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.87 | -99.78 | 5939 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.53 | -40.44 | -92.62 | 2169 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.88 | -18.23 | -48.98 | 658 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.81 | -21.59 | -76.83 | 1573 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.03 | -47.65 | -97.05 | 3171 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.07 | -59.89 | -99.07 | 5030 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.95 | -21.93 | -68.03 | 1190 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.97 | -40.43 | -93.97 | 2631 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.42 | -5.20 | -50.76 | 274 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.71 | -28.85 | -81.72 | 1613 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -70.61 | -99.72 | 6352 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.56 | -31.64 | -91.62 | 2459 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.33 | -20.54 | -83.41 | 1974 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.62 | -33.48 | -91.62 | 2124 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.12 | -49.39 | -98.12 | 3975 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.33 | -42.95 | -89.50 | 2146 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.01 | -27.40 | -66.03 | 764 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.57 | -22.90 | -70.02 | 1139 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.54 | -19.64 | -84.57 | 1791 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.02 | -51.67 | -98.02 | 4326 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.50 | -99.92 | 8132 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.89 | -5.90 | -51.67 | 307 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T23:05 | Stochastic reversion · 1h | sell | SOL-USD | 9.34 | -0.18 | stop-loss |
| 2026-12-02T23:00 | VWAP reversion · 1h | buy | BTC-USD | 20.58 | — | entry signal |
| 2026-12-02T23:00 | Bollinger reversion · 1h | buy | ETH-USD | 13.12 | — | entry signal |
| 2026-12-02T23:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 18.65 | — | entry signal |
| 2026-12-02T23:00 | Supertrend · 1h | sell | DOGE-USD | 1.00 | -0.02 | exit signal |
| 2026-12-02T22:00 | VWAP momentum · 1h | sell | ETH-USD | 2.85 | -0.04 | exit signal |
| 2026-12-02T22:00 | MACD cross · 1h | sell | ETH-USD | 7.35 | -0.13 | exit signal |
| 2026-12-02T22:00 | EMA 20/50 cross · 1h | sell | SOL-USD | 4.79 | -0.13 | exit signal |
| 2026-12-02T21:55 | CCI reversion · 1h | sell | SOL-USD | 9.05 | -0.19 | stop-loss |
| 2026-12-02T21:55 | Trend pullback · 1h | sell | SOL-USD | 21.76 | -0.52 | stop-loss |
| 2026-12-02T21:35 | CCI reversion · 1h | buy | XRP-USD | 6.38 | — | rebalance up |
| 2026-12-02T21:35 | CCI reversion · 1h | sell | BTC-USD | 6.83 | -0.13 | stop-loss |
| 2026-12-02T21:01 | VWAP momentum · 1h | buy | ETH-USD | 2.89 | — | entry |
| 2026-12-02T21:01 | VWAP momentum · 1h | sell | BTC-USD | 2.49 | -0.02 | exit signal |
| 2026-12-02T20:55 | Agent (rotation) | sell | TSLA | 8.26 | 0.07 | selected signal exited |
| 2026-12-02T20:55 | Day trade: Stocks in Play ORB | sell | LABU | 24.03 | 0.25 | target is flat |
| 2026-12-02T20:55 | Agent | sell | LABU | 15.46 | 0.30 | selected signal exited |
| 2026-12-02T20:55 | MFI reversion · 1h | buy | AAPL | 5.10 | — | entry |
| 2026-12-02T20:55 | MFI reversion · 1h | sell | MSFT | 5.10 | -0.02 | rebalance down |
| 2026-12-02T20:55 | Opening range 30m | sell | TSLA | 22.83 | 0.20 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | UPRO | 6.66 | 0.00 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | TSLA | 6.74 | 0.05 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | TQQQ | 3.88 | -0.02 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | TNA | 6.69 | 0.08 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | TECL | 4.73 | 0.01 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | SPY | 10.02 | 0.00 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | SOXL | 6.58 | -0.03 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | QQQ | 6.68 | -0.02 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | LABU | 8.18 | 0.23 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | IWM | 6.70 | 0.03 | end-of-day flatten |
| 2026-12-02T20:55 | Opening range 15m | sell | AMD | 6.70 | 0.00 | end-of-day flatten |
| 2026-12-02T20:45 | MFI reversion · 1h | buy | AMZN | 9.20 | — | entry |
| 2026-12-02T20:45 | MFI reversion · 1h | sell | SQQQ | 3.15 | -0.05 | rebalance down |
| 2026-12-02T20:45 | MFI reversion · 1h | sell | ETH-USD | 3.10 | -0.02 | rebalance down |
| 2026-12-02T20:30 | MFI reversion · 1h | buy | MSFT | 15.48 | — | entry signal |
| 2026-12-02T20:30 | MFI reversion · 1h | sell | MSTR | 12.42 | -0.17 | exit signal |
| 2026-12-02T20:30 | Volume breakout · 1h | buy | IWM | 19.67 | — | entry signal |
| 2026-12-02T20:30 | ROC + volume · 1h | sell | META | 2.88 | 0.09 | exit signal |
| 2026-12-02T20:30 | ROC + volume · 1h | sell | ETHU | 2.81 | -0.07 | exit signal |
| 2026-12-02T20:30 | ROC + volume · 1h | sell | COIN | 3.93 | -0.03 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 23:05:05.000225+00:00 -> 2026-12-02 23:15:05.000225+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
