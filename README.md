# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T02:30:05.000136+00:00 · 89661 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.10 (-24.90%)

Closed trades 306, win rate 37.6%, fees £7.92, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-08 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, CBIO 12%, LRN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-08)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 32.44 · VIX 21.83 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.4, META 6.1, SQQQ 5.5, LABU 4.8, AAPL 4.6, AMZN 4.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 1800 decisions in 360 calls, $0.0251 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T02:30 | 1 / 0 / 4 | cash |  |
| Breezy | 2026-12-09T02:30 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-09T02:30 | 0 / 5 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.54 | +2.90% | 12 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| MFI reversion | TSLA | 2.27 | +3.31% | 5 |
| Stochastic reversion | AMZN | 2.10 | +1.05% | 11 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 19.45 | 2.95 | -8.32 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.39 | 16.39 | 0 | — | 14.10 | 4.31 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.05 | 0.52 | -9.11 | 24 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.44 | 5.44 | 0 | — | 5.18 | 1.14 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.63 | 2.51 | -4.07 | 202 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.14 | -2.86 | 0 | — | -2.81 | -0.46 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.74 | -3.26 | 75 | 49.3 | 4.47 | 0.89 | -13.09 | 69 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.60 | -0.97 | -5.48 | 23 |
| 11 | Hold SPY | benchmark | 95.80 | -4.21 | 0 | — | -6.72 | -1.59 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.45 | -4.28 | -6.66 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.72 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -4.78 | -5.15 | -5.28 | 44 |
| 15 | Agent (rotation) | meta | 92.23 | -7.77 | 309 | 34.6 | -1.48 | -0.31 | -7.23 | 220 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.99 | -8.01 | 0 | — | -10.50 | -2.15 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.46 | -11.54 | 562 | 35.9 | -0.72 | 0.10 | -10.11 | 499 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 19 | Trend pullback · 1h | trend | 87.33 | -12.67 | 128 | 22.7 | -4.01 | -3.16 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.41 | -4.28 | -19.05 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.31 | -17.68 | 93 | 21.5 | -14.09 | -5.02 | -15.85 | 57 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.83 | -3.84 | -17.79 | 17 |
| 24 | Agent (aggressive) | meta | 78.65 | -21.35 | 142 | 38.0 | -9.01 | -2.33 | -12.95 | 92 |
| 25 | Opening range 15m | breakout | 78.03 | -21.97 | 739 | 33.4 | -13.54 | -3.33 | -17.29 | 667 |
| 26 | Max aggression: 5-day momentum | meta | 76.10 | -23.90 | 30 | 40.0 | -52.25 | -2.15 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.40 | -24.60 | 209 | 39.7 | -23.05 | -4.26 | -25.44 | 148 |
| 28 | Agent | meta | 75.10 | -24.90 | 306 | 37.6 | -22.03 | -4.70 | -23.50 | 213 |
| 29 | Volume breakout · 1h | breakout | 74.30 | -25.70 | 229 | 34.5 | -18.23 | -8.02 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 72.60 | -27.41 | 261 | 29.9 | -27.06 | -5.61 | -27.93 | 195 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 72.05 | -27.95 | 3 | 0.0 | -19.65 | -2.12 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.02 | -27.98 | 274 | 39.4 | -17.70 | -7.40 | -17.95 | 71 |
| 33 | ADX DI cross · 1h | trend | 71.34 | -28.66 | 312 | 21.8 | -37.17 | -6.37 | -38.33 | 291 |
| 34 | Keltner breakout · 1h | breakout | 71.20 | -28.80 | 170 | 25.3 | -28.26 | -6.40 | -28.56 | 140 |
| 35 | Ichimoku · 1h | trend | 71.11 | -28.89 | 133 | 15.8 | -26.47 | -6.56 | -26.54 | 103 |
| 36 | Donchian 55/20 · 1h | breakout | 69.85 | -30.15 | 112 | 13.4 | -32.63 | -7.96 | -32.80 | 81 |
| 37 | Max aggression: 1-day momentum | meta | 69.78 | -30.22 | 40 | 27.5 | -55.93 | -3.36 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.10 | -32.90 | 35 | 17.1 | -34.14 | -4.58 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 65.87 | -34.13 | 254 | 21.7 | -37.86 | -6.50 | -38.81 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 65.28 | -34.72 | 246 | 25.6 | -32.61 | -8.03 | -33.58 | 190 |
| 41 | MACD zero-line · 1h | trend | 63.12 | -36.88 | 230 | 22.2 | -31.98 | -7.50 | -33.34 | 188 |
| 42 | RSI momentum · 1h | momentum | 62.97 | -37.03 | 232 | 17.7 | -39.46 | -7.91 | -39.53 | 186 |
| 43 | Donchian 20/10 · 1h | breakout | 62.25 | -37.75 | 216 | 19.9 | -36.16 | -7.06 | -37.12 | 181 |
| 44 | EMA 20/50 cross · 1h | trend | 60.91 | -39.09 | 160 | 8.8 | -36.27 | -10.24 | -36.31 | 120 |
| 45 | Heikin-Ashi · 1h | trend | 60.34 | -39.66 | 660 | 24.5 | -43.46 | -7.43 | -45.40 | 607 |
| 46 | Stochastic reversion · 1h | reversion | 59.97 | -40.03 | 499 | 36.7 | -41.46 | -4.48 | -42.82 | 431 |
| 47 | Hold BTC | benchmark | 59.93 | -40.07 | 6 | 0.0 | -43.09 | -5.10 | -51.56 | 1 |
| 48 | OBV trend · 1h | momentum | 59.88 | -40.12 | 394 | 19.5 | -40.64 | -9.39 | -40.64 | 203 |
| 49 | ROC + volume · 1h | momentum | 59.72 | -40.28 | 530 | 27.7 | -35.99 | -6.39 | -36.52 | 305 |
| 50 | Triple EMA stack · 1h | trend | 58.99 | -41.01 | 207 | 14.5 | -39.66 | -9.45 | -39.82 | 146 |
| 51 | EMA 9/21 cross · 1h | trend | 57.65 | -42.35 | 357 | 14.0 | -40.67 | -8.27 | -41.07 | 293 |
| 52 | MACD cross · 1h | trend | 53.84 | -46.16 | 570 | 22.3 | -51.84 | -8.34 | -55.90 | 496 |
| 53 | MFI reversion · 1h | reversion | 53.08 | -46.92 | 640 | 32.0 | -40.07 | -5.63 | -45.33 | 189 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.05 | -9.27 | -58.91 | 689 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.41 | -9.45 | -58.94 | 588 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -36.59 | -99.01 | 5347 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.02 | -28.76 | -83.02 | 1373 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.12 | -39.56 | -93.12 | 2320 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -91.00 | -26.32 | -91.00 | 1856 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.33 | -29.12 | -89.33 | 2177 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.89 | -24.92 | -85.91 | 1807 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -41.55 | -97.87 | 3330 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.85 | -40.33 | -95.85 | 3221 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.67 | -33.72 | -92.67 | 2177 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.02 | -27.71 | -79.05 | 1494 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -52.63 | -99.74 | 6236 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.36 | -31.05 | -92.36 | 2438 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.66 | -33.98 | -93.66 | 2982 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.26 | -99.78 | 5901 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.39 | -36.52 | -92.39 | 2150 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.69 | -17.92 | -50.41 | 654 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.05 | -21.99 | -80.45 | 1719 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.11 | -11.61 | -60.76 | 1148 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.71 | -45.66 | -96.71 | 3076 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.84 | -4.07 | -46.22 | 219 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.97 | -7.80 | -51.60 | 496 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -51.88 | -99.22 | 5075 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.60 | -20.73 | -69.60 | 1196 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.75 | -36.63 | -93.75 | 2619 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.20 | -4.84 | -47.73 | 262 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.73 | -5.10 | -44.60 | 444 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.68 | -27.59 | -81.98 | 1577 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -57.00 | -99.76 | 6397 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.80 | -28.31 | -92.89 | 2478 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.13 | -20.42 | -86.31 | 2044 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.12 | -27.48 | -92.16 | 2134 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -45.70 | -98.37 | 3995 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.19 | -40.13 | -90.19 | 2193 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.62 | -26.39 | -65.93 | 754 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.83 | -19.08 | -67.86 | 1091 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.83 | -16.45 | -86.64 | 1824 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -45.30 | -98.25 | 4386 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -82.05 | -99.92 | 8029 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.28 | -5.52 | -48.15 | 294 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T02:00 | Ichimoku · 1h | buy | XRP-USD | 17.81 | — | entry signal |
| 2026-12-09T02:00 | Parabolic SAR · 1h | buy | BTC-USD | 10.42 | — | entry signal |
| 2026-12-09T01:25 | OBV trend · 1h | buy | XRP-USD | 5.81 | — | entry |
| 2026-12-09T01:01 | OBV trend · 1h | sell | DOGE-USD | 3.00 | -0.04 | rebalance down |
| 2026-12-09T01:00 | OBV trend · 1h | buy | BTC-USD | 12.01 | — | entry signal |
| 2026-12-09T01:00 | MACD cross · 1h | buy | BTC-USD | 3.00 | — | entry |
| 2026-12-09T01:00 | MACD cross · 1h | sell | DOGE-USD | 3.13 | -0.05 | exit signal |
| 2026-12-09T00:00 | Squeeze breakout · 1h | sell | SOL-USD | 20.21 | -0.46 | exit signal |
| 2026-12-09T00:00 | Bollinger breakout · 1h | sell | SOL-USD | 15.65 | -0.36 | exit signal |
| 2026-12-09T00:00 | OBV trend · 1h | buy | DOGE-USD | 3.10 | — | rebalance up |
| 2026-12-09T00:00 | OBV trend · 1h | sell | BTC-USD | 11.96 | -0.16 | exit signal |
| 2026-12-09T00:00 | Triple EMA stack · 1h | buy | BTC-USD | 11.71 | — | entry |
| 2026-12-09T00:00 | Triple EMA stack · 1h | sell | XRP-USD | 11.71 | -0.16 | exit signal |
| 2026-12-09T00:00 | EMA 20/50 cross · 1h | sell | DOGE-USD | 3.68 | -0.06 | exit signal |
| 2026-12-09T00:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 5.35 | — | entry |
| 2026-12-09T00:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 5.35 | -0.07 | exit signal |
| 2026-12-08T23:00 | Heikin-Ashi · 1h | sell | BTC-USD | 2.29 | -0.03 | exit signal |
| 2026-12-08T21:20 | OBV trend · 1h | sell | BTC-USD | 3.01 | -0.03 | rebalance down |
| 2026-12-08T21:00 | OBV trend · 1h | buy | DOGE-USD | 12.07 | — | entry signal |
| 2026-12-08T21:00 | OBV trend · 1h | sell | XRP-USD | 15.03 | -0.20 | exit signal |
| 2026-12-08T21:00 | ROC + volume · 1h | sell | SOL-USD | 7.85 | -0.15 | exit signal |
| 2026-12-08T21:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 3.73 | — | entry signal |
| 2026-12-08T21:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 3.73 | 0.06 | rebalance down |
| 2026-12-08T20:55 | OBV trend · 1h | buy | META | 6.08 | — | entry |
| 2026-12-08T20:55 | OBV trend · 1h | sell | PLTR | 3.03 | -0.00 | rebalance down |
| 2026-12-08T20:55 | OBV trend · 1h | sell | AMZN | 3.05 | -0.01 | rebalance down |
| 2026-12-08T20:55 | Opening range 30m | sell | COIN | 22.06 | -0.08 | end-of-day flatten |
| 2026-12-08T20:55 | Opening range 15m | sell | MSFT | 19.59 | 0.09 | end-of-day flatten |
| 2026-12-08T20:55 | Opening range 15m | sell | COIN | 19.50 | -0.07 | end-of-day flatten |
| 2026-12-08T20:50 | MFI reversion · 1h | buy | TNA | 5.90 | — | entry |
| 2026-12-08T20:50 | MFI reversion · 1h | buy | QQQ | 5.92 | — | entry |
| 2026-12-08T20:50 | MFI reversion · 1h | buy | IWM | 5.92 | — | entry |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | TSLA | 2.94 | 0.01 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | TQQQ | 2.99 | 0.05 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | SOL-USD | 2.90 | -0.02 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | MSTR | 2.94 | -0.03 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | BITX | 2.97 | 0.12 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | AMD | 2.97 | 0.00 | rebalance down |
| 2026-12-08T20:50 | VWAP reversion · 1h | buy | LABU | 18.87 | — | entry |
| 2026-12-08T20:35 | MFI reversion · 1h | buy | AMD | 8.88 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 02:30:05.000136+00:00 -> 2026-12-09 02:40:05.000136+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
