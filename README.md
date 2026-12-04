# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T08:05:05.000135+00:00 · 83832 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.65 (-23.35%)

Closed trades 285, win rate 36.8%, fees £7.53, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-04 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-03)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.46 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, LABU 5.5, PLTR 5.0, AMZN 4.5, IWM 4.0, AMD 3.6

### AI bees (Jev: typesafe/jev-1.13)

Today: 6780 decisions in 1356 calls, $0.0950 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T08:05 | 0 / 2 / 3 | cash |  |
| Breezy | 2026-12-04T08:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-04T08:05 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | TNA | 3.62 | +9.11% | 13 |
| CCI reversion | IWM | 3.57 | +2.06% | 12 |
| Stochastic reversion | LABU | 3.50 | +15.73% | 8 |
| Stochastic reversion | TNA | 3.49 | +11.81% | 12 |
| Williams %R | IWM | 3.33 | +1.90% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.97 | 20.97 | 30 | 63.3 | 24.68 | 3.64 | -7.40 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.58 | 16.58 | 0 | — | 13.92 | 4.64 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.54 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.78 | 4.78 | 71 | 46.5 | 11.47 | 2.18 | -16.12 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.90 | 3.90 | 0 | — | 3.13 | 0.93 | -6.60 | 0 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.47 | 0.47 | 0 | — | 1.47 | 0.44 | -12.24 | 1 |
| 7 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 7.11 | 2.32 | -4.07 | 206 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Hold SPY | benchmark | 98.32 | -1.68 | 0 | — | -4.37 | -1.04 | -11.71 | 1 |
| 11 | Agent (rotation) | meta | 98.29 | -1.71 | 288 | 34.7 | 5.80 | 1.90 | -4.98 | 203 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 96.95 | -3.05 | 48 | 27.1 | -4.53 | -0.47 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.22 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.20 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 190 | 33.2 | -3.17 | -2.79 | -4.55 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.63 | -5.37 | 0 | — | -8.58 | -1.74 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 93.25 | -6.75 | 29 | 41.4 | -37.55 | -1.22 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.16 | -9.84 | 547 | 36.4 | -0.81 | -0.15 | -10.32 | 534 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.31 | -10.76 | 20 |
| 20 | Trend pullback · 1h | trend | 88.54 | -11.46 | 126 | 23.0 | -4.32 | -3.37 | -6.20 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.22 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 84.05 | -15.96 | 22 | 18.2 | -17.57 | -4.15 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -0.99 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 81.97 | -18.03 | 197 | 40.1 | -17.91 | -3.53 | -20.11 | 149 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.16 | -5.61 | -15.90 | 63 |
| 26 | Parabolic SAR · 1h | trend | 80.34 | -19.66 | 242 | 31.4 | -22.85 | -5.34 | -26.21 | 182 |
| 27 | Opening range 15m | breakout | 80.24 | -19.76 | 713 | 33.9 | -12.82 | -3.36 | -19.41 | 691 |
| 28 | Max aggression: 1-day momentum | meta | 80.07 | -19.93 | 37 | 29.7 | -47.18 | -2.53 | -63.62 | 35 |
| 29 | Agent (aggressive) | meta | 79.13 | -20.87 | 130 | 36.9 | -12.86 | -3.11 | -17.16 | 95 |
| 30 | Volume breakout · 1h | breakout | 78.15 | -21.86 | 220 | 35.0 | -17.97 | -7.76 | -20.33 | 61 |
| 31 | Agent | meta | 76.65 | -23.35 | 285 | 36.8 | -24.19 | -5.14 | -26.65 | 219 |
| 32 | Keltner breakout · 1h | breakout | 76.57 | -23.43 | 158 | 24.1 | -20.32 | -4.93 | -22.94 | 140 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.23 | -23.77 | 3 | 0.0 | -18.37 | -2.03 | -33.66 | 1 |
| 34 | Daily: Momentum burst | daily | 74.94 | -25.06 | 32 | 18.8 | -28.23 | -3.65 | -35.32 | 27 |
| 35 | Donchian 55/20 · 1h | breakout | 74.87 | -25.13 | 101 | 11.9 | -27.29 | -7.20 | -28.58 | 78 |
| 36 | ADX DI cross · 1h | trend | 74.75 | -25.25 | 293 | 21.2 | -36.80 | -6.55 | -40.14 | 289 |
| 37 | Connors RSI(2) · 1h | reversion | 74.63 | -25.37 | 266 | 39.5 | -15.60 | -6.96 | -15.84 | 68 |
| 38 | Ichimoku · 1h | trend | 74.07 | -25.93 | 128 | 15.6 | -25.33 | -6.19 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 69.95 | -30.05 | 235 | 19.1 | -35.16 | -6.31 | -38.37 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 67.76 | -32.24 | 232 | 24.1 | -31.27 | -8.13 | -32.53 | 193 |
| 41 | OBV trend · 1h | momentum | 67.59 | -32.41 | 356 | 19.1 | -35.10 | -8.77 | -36.76 | 198 |
| 42 | RSI momentum · 1h | momentum | 66.87 | -33.13 | 214 | 15.4 | -38.14 | -7.96 | -39.75 | 184 |
| 43 | ROC + volume · 1h | momentum | 65.09 | -34.91 | 510 | 27.8 | -31.51 | -5.59 | -35.33 | 313 |
| 44 | Triple EMA stack · 1h | trend | 65.05 | -34.95 | 188 | 14.4 | -33.54 | -7.93 | -35.19 | 148 |
| 45 | Donchian 20/10 · 1h | breakout | 64.95 | -35.05 | 201 | 17.4 | -35.27 | -7.42 | -40.40 | 186 |
| 46 | EMA 20/50 cross · 1h | trend | 64.81 | -35.19 | 145 | 9.7 | -33.97 | -9.34 | -34.99 | 114 |
| 47 | Stochastic reversion · 1h | reversion | 63.42 | -36.58 | 459 | 39.0 | -38.89 | -4.16 | -42.88 | 430 |
| 48 | MACD zero-line · 1h | trend | 62.82 | -37.18 | 222 | 20.7 | -33.59 | -8.13 | -34.27 | 186 |
| 49 | EMA 9/21 cross · 1h | trend | 61.59 | -38.41 | 335 | 12.5 | -38.30 | -8.08 | -42.38 | 297 |
| 50 | Hold BTC | benchmark | 60.06 | -39.95 | 4 | 0.0 | -40.71 | -6.49 | -42.25 | 1 |
| 51 | Heikin-Ashi · 1h | trend | 59.77 | -40.23 | 633 | 23.9 | -44.83 | -8.08 | -45.15 | 605 |
| 52 | MFI reversion · 1h | reversion | 56.50 | -43.50 | 596 | 32.4 | -41.90 | -5.79 | -42.04 | 197 |
| 53 | MACD cross · 1h | trend | 55.19 | -44.81 | 547 | 22.3 | -52.29 | -9.62 | -52.40 | 486 |
| 54 | CCI reversion · 1h | reversion | 53.14 | -46.86 | 508 | 39.4 | -48.99 | -7.72 | -52.27 | 499 |
| 55 | VWAP momentum · 1h | momentum | 51.98 | -48.02 | 1226 | 23.1 | -57.49 | -11.47 | -58.64 | 1146 |
| 56 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.99 | -9.00 | -57.10 | 694 |
| 57 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.30 | -9.39 | -57.95 | 586 |
| 58 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -40.15 | -98.93 | 5337 |
| 59 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.29 | -29.98 | -82.33 | 1356 |
| 60 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.14 | -40.76 | -93.14 | 2333 |
| 61 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.12 | -28.95 | -90.12 | 1866 |
| 62 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.28 | -30.37 | -89.28 | 2196 |
| 63 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.95 | -23.45 | -85.95 | 1827 |
| 64 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -43.54 | -97.88 | 3336 |
| 65 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.99 | -41.41 | -95.99 | 3273 |
| 66 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.01 | -32.08 | -92.01 | 2137 |
| 67 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.25 | -27.12 | -78.55 | 1492 |
| 68 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -55.31 | -99.72 | 6204 |
| 69 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.14 | -32.42 | -92.14 | 2445 |
| 70 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.53 | -32.81 | -93.53 | 3017 |
| 71 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -61.54 | -99.78 | 5942 |
| 72 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.28 | -36.51 | -92.40 | 2166 |
| 73 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.87 | -18.09 | -48.87 | 650 |
| 74 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.00 | -21.62 | -77.00 | 1606 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.90 | -45.45 | -96.90 | 3141 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -21.75 | -2.73 | -23.08 | 243 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -58.12 | -99.15 | 5058 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.06 | -21.85 | -68.06 | 1180 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.85 | -38.81 | -93.85 | 2645 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.74 | -4.62 | -42.10 | 437 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.03 | -5.38 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.28 | -28.18 | -81.28 | 1602 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -65.47 | -99.75 | 6365 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.30 | -31.85 | -92.30 | 2489 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.21 | -19.79 | -85.60 | 2011 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.17 | -32.61 | -92.19 | 2141 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.28 | -46.86 | -98.28 | 4001 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.67 | -42.78 | -89.67 | 2184 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.68 | -26.63 | -65.75 | 756 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.11 | -21.86 | -69.43 | 1127 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.69 | -20.05 | -86.24 | 1813 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -49.64 | -98.23 | 4347 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -91.09 | -99.92 | 8094 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.80 | -6.45 | -53.79 | 302 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T08:00 | MACD cross · 1h | buy | SOL-USD | 4.19 | — | rebalance up |
| 2026-12-04T08:00 | MACD cross · 1h | sell | XRP-USD | 7.76 | -0.18 | exit signal |
| 2026-12-04T07:55 | MFI reversion · 1h | sell | BTC-USD | 6.82 | -0.37 | stop-loss |
| 2026-12-04T07:55 | Stochastic reversion · 1h | sell | BTC-USD | 7.68 | -0.34 | stop-loss |
| 2026-12-04T07:15 | MACD cross · 1h | sell | BTC-USD | 6.78 | -0.26 | stop-loss |
| 2026-12-04T07:00 | Agent (ML meta-label) | sell | BTC-USD | 12.48 | -0.24 | selected signal exited |
| 2026-12-04T07:00 | CCI reversion · 1h | buy | BTC-USD | 10.72 | — | entry signal |
| 2026-12-04T07:00 | Stochastic reversion · 1h | buy | ETH-USD | 7.07 | — | entry signal |
| 2026-12-04T07:00 | VWAP reversion · 1h | buy | ETH-USD | 20.54 | — | entry signal |
| 2026-12-04T07:00 | MACD cross · 1h | buy | XRP-USD | 7.94 | — | entry signal |
| 2026-12-04T06:55 | Agent (ML meta-label) | buy | BTC-USD | 4.34 | — | rebalance up |
| 2026-12-04T06:45 | Agent (ML meta-label) | buy | BTC-USD | 8.38 | — | entry |
| 2026-12-04T06:00 | Stochastic reversion · 1h | sell | XRP-USD | 7.68 | -0.25 | stop-loss |
| 2026-12-04T06:00 | MACD cross · 1h | sell | XRP-USD | 6.87 | -0.17 | exit signal |
| 2026-12-04T06:00 | MACD cross · 1h | sell | ETH-USD | 6.72 | -0.33 | stop-loss |
| 2026-12-04T05:50 | Agent (ML meta-label) | sell | XRP-USD | 12.55 | -0.08 | selected signal exited |
| 2026-12-04T05:45 | Agent (ML meta-label) | buy | XRP-USD | 4.18 | — | rebalance up |
| 2026-12-04T05:45 | Agent (ML meta-label) | sell | BTC-USD | 10.05 | -0.04 | selected signal exited |
| 2026-12-04T05:40 | Agent (ML meta-label) | buy | BTC-USD | 10.08 | — | entry |
| 2026-12-04T05:40 | Agent (ML meta-label) | sell | ETH-USD | 10.09 | -0.10 | selected signal exited |
| 2026-12-04T05:25 | Agent (ML meta-label) | buy | ETH-USD | 10.19 | — | entry |
| 2026-12-04T05:20 | Agent (ML meta-label) | buy | XRP-USD | 8.45 | — | entry |
| 2026-12-04T05:05 | Agent (ML meta-label) | sell | BTC-USD | 12.60 | -0.12 | selected signal exited |
| 2026-12-04T05:00 | Agent (ML meta-label) | sell | XRP-USD | 10.04 | -0.09 | selected signal exited |
| 2026-12-04T05:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 3.76 | -0.10 | exit signal |
| 2026-12-04T05:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 2.73 | -0.09 | exit signal |
| 2026-12-04T04:55 | Agent (ML meta-label) | buy | XRP-USD | 10.13 | — | entry |
| 2026-12-04T04:50 | Agent (ML meta-label) | buy | BTC-USD | 4.25 | — | rebalance up |
| 2026-12-04T04:50 | Agent (ML meta-label) | sell | XRP-USD | 8.42 | -0.05 | selected signal exited |
| 2026-12-04T04:50 | Agent (ML meta-label) | sell | ETH-USD | 8.40 | -0.07 | selected signal exited |
| 2026-12-04T04:45 | Agent (ML meta-label) | buy | XRP-USD | 8.48 | — | entry |
| 2026-12-04T04:45 | Agent (ML meta-label) | buy | ETH-USD | 8.48 | — | entry |
| 2026-12-04T04:45 | Agent (ML meta-label) | buy | BTC-USD | 8.48 | — | entry |
| 2026-12-04T04:05 | Agent (ML meta-label) | sell | XRP-USD | 10.12 | -0.09 | selected signal exited |
| 2026-12-04T04:05 | Agent (ML meta-label) | sell | BTC-USD | 10.13 | -0.08 | selected signal exited |
| 2026-12-04T04:00 | Agent (ML meta-label) | buy | XRP-USD | 10.20 | — | entry |
| 2026-12-04T04:00 | Agent (ML meta-label) | buy | BTC-USD | 10.20 | — | entry |
| 2026-12-04T04:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 3.99 | -0.13 | exit signal |
| 2026-12-04T03:56 | Agent (ML meta-label) | sell | BTC-USD | 12.68 | -0.11 | selected signal exited |
| 2026-12-04T03:50 | Agent (ML meta-label) | buy | BTC-USD | 12.78 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 08:05:05.000135+00:00 -> 2026-12-04 08:15:05.000135+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 08:05:05.000135+00:00 -> 2026-12-04 08:15:05.000135+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
