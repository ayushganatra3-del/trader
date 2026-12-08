# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T20:00:05.000129+00:00 · 89324 ticks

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
| Copy: Insider buying | 2026-12-08 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-07)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 32.44 · VIX 23.26 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.7, META 5.3, LABU 4.9, PLTR 4.2, AAPL 3.5, TSLA 2.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 22908 decisions in 765 calls, $0.2675 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-08T20:00 | 4 / 15 / 11 | cash |  |
| Breezy | 2026-12-08T20:00 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-08T20:00 | 4 / 20 / 6 | COIN 62% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.37 | +1.83% | 10 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Z-score reversion | TSLA | 2.32 | +2.38% | 6 |
| MFI reversion | QQQ | 2.28 | +0.87% | 4 |
| Bollinger reversion | TSLA | 2.22 | +2.46% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 18.37 | 2.80 | -8.32 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.45 | 16.45 | 0 | — | 14.01 | 4.61 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.05 | 0.52 | -9.11 | 24 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.15 | 5.15 | 0 | — | 4.75 | 1.35 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.62 | 2.51 | -4.07 | 202 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.19 | -2.81 | 0 | — | -1.26 | -0.13 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.61 | -3.39 | 75 | 49.3 | 4.28 | 0.86 | -13.09 | 69 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.60 | -1.13 | -5.48 | 23 |
| 11 | Hold SPY | benchmark | 95.89 | -4.11 | 0 | — | -6.73 | -1.68 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.81 | -4.94 | -6.76 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.82 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -6.21 | -7.55 | -6.38 | 44 |
| 15 | Agent (rotation) | meta | 92.19 | -7.81 | 309 | 34.6 | -1.68 | -0.37 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.86 | -8.14 | 0 | — | -10.88 | -2.25 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.51 | -11.49 | 561 | 36.0 | -0.66 | -0.11 | -10.11 | 499 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.14 | -8.01 | -11.96 | 21 |
| 19 | Trend pullback · 1h | trend | 87.39 | -12.61 | 128 | 22.7 | -3.96 | -3.11 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -19.39 | -4.94 | -19.35 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.42 | -17.57 | 92 | 21.7 | -12.99 | -4.71 | -14.86 | 56 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -18.00 | -4.37 | -17.96 | 17 |
| 24 | Agent (aggressive) | meta | 78.65 | -21.35 | 142 | 38.0 | -9.01 | -2.33 | -12.95 | 92 |
| 25 | Opening range 15m | breakout | 78.11 | -21.89 | 737 | 33.4 | -13.45 | -3.55 | -17.29 | 667 |
| 26 | Max aggression: 5-day momentum | meta | 76.29 | -23.71 | 30 | 40.0 | -52.17 | -2.15 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.50 | -24.50 | 209 | 39.7 | -23.59 | -4.28 | -25.68 | 149 |
| 28 | Agent | meta | 75.10 | -24.90 | 306 | 37.6 | -22.00 | -4.70 | -23.50 | 212 |
| 29 | Volume breakout · 1h | breakout | 74.40 | -25.60 | 229 | 34.5 | -18.13 | -7.97 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 73.17 | -26.83 | 261 | 29.9 | -27.73 | -5.93 | -28.48 | 195 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 71.97 | -28.03 | 3 | 0.0 | -19.78 | -2.24 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 71.94 | -28.06 | 274 | 39.4 | -17.82 | -7.46 | -17.87 | 71 |
| 33 | ADX DI cross · 1h | trend | 71.52 | -28.48 | 312 | 21.8 | -36.43 | -6.26 | -37.73 | 288 |
| 34 | Ichimoku · 1h | trend | 71.48 | -28.52 | 133 | 15.8 | -26.27 | -6.51 | -26.96 | 104 |
| 35 | Keltner breakout · 1h | breakout | 71.33 | -28.67 | 170 | 25.3 | -28.78 | -6.60 | -29.18 | 142 |
| 36 | Donchian 55/20 · 1h | breakout | 70.11 | -29.89 | 112 | 13.4 | -32.41 | -7.88 | -32.80 | 81 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 69.78 | -30.22 | 40 | 27.5 | -56.20 | -3.39 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.02 | -32.98 | 35 | 17.1 | -34.87 | -4.69 | -34.88 | 28 |
| 39 | Supertrend · 1h | trend | 66.05 | -33.95 | 254 | 21.7 | -37.82 | -6.48 | -38.93 | 213 |
| 40 | Bollinger breakout · 1h | breakout | 65.52 | -34.48 | 245 | 25.7 | -32.30 | -7.94 | -33.48 | 190 |
| 41 | MACD zero-line · 1h | trend | 63.17 | -36.83 | 230 | 22.2 | -33.08 | -7.87 | -34.31 | 190 |
| 42 | RSI momentum · 1h | momentum | 63.11 | -36.89 | 232 | 17.7 | -39.62 | -7.97 | -39.81 | 187 |
| 43 | Donchian 20/10 · 1h | breakout | 62.47 | -37.53 | 216 | 19.9 | -36.14 | -7.04 | -37.25 | 181 |
| 44 | EMA 20/50 cross · 1h | trend | 61.31 | -38.69 | 159 | 8.8 | -37.58 | -9.81 | -38.07 | 122 |
| 45 | OBV trend · 1h | momentum | 60.64 | -39.37 | 391 | 19.7 | -41.39 | -9.77 | -41.50 | 201 |
| 46 | Hold BTC | benchmark | 60.47 | -39.53 | 6 | 0.0 | -42.99 | -5.19 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 60.45 | -39.55 | 658 | 24.5 | -43.26 | -7.49 | -45.41 | 603 |
| 48 | Stochastic reversion · 1h | reversion | 60.02 | -39.98 | 499 | 36.7 | -42.66 | -4.66 | -45.05 | 440 |
| 49 | ROC + volume · 1h | momentum | 59.90 | -40.10 | 528 | 27.8 | -36.19 | -6.43 | -36.62 | 305 |
| 50 | Triple EMA stack · 1h | trend | 59.35 | -40.65 | 206 | 14.6 | -40.18 | -9.58 | -40.30 | 148 |
| 51 | EMA 9/21 cross · 1h | trend | 57.86 | -42.14 | 356 | 14.0 | -40.69 | -8.28 | -41.52 | 292 |
| 52 | MACD cross · 1h | trend | 54.04 | -45.96 | 569 | 22.3 | -52.36 | -8.45 | -56.30 | 495 |
| 53 | MFI reversion · 1h | reversion | 53.05 | -46.95 | 638 | 32.0 | -40.54 | -5.82 | -44.67 | 190 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.80 | -9.23 | -59.19 | 692 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.44 | -9.66 | -59.45 | 592 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -37.43 | -98.96 | 5327 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.77 | -29.25 | -82.81 | 1370 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.15 | -41.27 | -93.19 | 2322 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.98 | -26.93 | -91.05 | 1860 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.39 | -29.73 | -89.46 | 2181 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.67 | -24.83 | -85.69 | 1800 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.82 | -42.09 | -97.84 | 3326 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.81 | -42.07 | -95.83 | 3203 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.94 | -34.66 | -92.95 | 2197 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.02 | -28.67 | -79.13 | 1491 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.56 | -99.74 | 6231 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.34 | -31.66 | -92.39 | 2438 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.63 | -33.85 | -93.64 | 2981 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.31 | -99.78 | 5896 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.26 | -37.06 | -92.29 | 2143 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.92 | -18.48 | -50.49 | 657 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.09 | -21.73 | -80.42 | 1716 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.30 | -11.75 | -60.85 | 1143 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.72 | -47.86 | -96.72 | 3069 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -26.70 | -3.26 | -35.97 | 222 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.23 | -7.70 | -51.17 | 500 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -55.12 | -99.22 | 5073 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.96 | -21.39 | -70.08 | 1192 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.75 | -37.88 | -93.79 | 2620 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.06 | -4.62 | -46.77 | 269 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.90 | -5.00 | -44.54 | 449 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.99 | -27.98 | -82.09 | 1587 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -61.76 | -99.76 | 6400 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.92 | -29.16 | -93.05 | 2481 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.03 | -21.08 | -86.20 | 2029 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.08 | -28.28 | -92.16 | 2119 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -48.28 | -98.38 | 3997 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.09 | -40.84 | -90.21 | 2187 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.01 | -26.98 | -66.05 | 759 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.00 | -19.57 | -68.16 | 1090 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.16 | -17.09 | -86.89 | 1832 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -48.01 | -98.26 | 4385 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.59 | -99.92 | 8028 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.98 | -5.56 | -48.11 | 296 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T20:00 | MACD cross · 1h | buy | SPY | 3.18 | — | entry |
| 2026-12-08T20:00 | MACD cross · 1h | buy | DOGE-USD | 3.18 | — | entry signal |
| 2026-12-08T20:00 | MACD cross · 1h | sell | PLTR | 2.76 | 0.02 | rebalance down |
| 2026-12-08T20:00 | MACD cross · 1h | sell | AMZN | 2.81 | 0.02 | rebalance down |
| 2026-12-08T19:35 | Agent (aggressive) | sell | SQQQ | 39.50 | 0.20 | selected signal exited |
| 2026-12-08T19:35 | Agent (aggressive) | sell | QQQ | 39.10 | -0.15 | selected signal exited |
| 2026-12-08T19:35 | Agent | sell | SQQQ | 15.09 | 0.08 | selected signal exited |
| 2026-12-08T19:35 | Agent | sell | QQQ | 14.95 | -0.06 | selected signal exited |
| 2026-12-08T19:35 | MFI reversion · 1h | buy | LABU | 8.84 | — | entry |
| 2026-12-08T19:35 | MFI reversion · 1h | sell | TSLA | 8.85 | -0.02 | target is flat |
| 2026-12-08T19:35 | Opening range 15m | sell | AMZN | 19.46 | -0.11 | stop-loss |
| 2026-12-08T19:30 | Connors RSI(2) · 1h | buy | LABU | 18.03 | — | entry signal |
| 2026-12-08T19:30 | Bollinger breakout · 1h | buy | MSFT | 10.34 | — | entry signal |
| 2026-12-08T19:30 | Bollinger breakout · 1h | sell | META | 3.68 | 0.03 | rebalance down |
| 2026-12-08T19:30 | Bollinger breakout · 1h | sell | AMZN | 3.31 | -0.01 | rebalance down |
| 2026-12-08T19:30 | Bollinger breakout · 1h | sell | AAPL | 3.34 | 0.00 | rebalance down |
| 2026-12-08T19:30 | Donchian 20/10 · 1h | buy | MSFT | 6.71 | — | entry signal |
| 2026-12-08T19:30 | Donchian 20/10 · 1h | sell | SQQQ | 3.41 | 0.08 | rebalance down |
| 2026-12-08T19:30 | Donchian 20/10 · 1h | sell | AAPL | 3.23 | -0.01 | rebalance down |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | buy | UPRO | 5.47 | — | entry signal |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | buy | TQQQ | 5.49 | — | entry signal |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | buy | TECL | 5.49 | — | entry signal |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | buy | SPY | 5.49 | — | entry signal |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | buy | QQQ | 5.49 | — | entry signal |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | buy | COIN | 5.49 | — | entry signal |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | sell | PLTR | 6.57 | 0.03 | rebalance down |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | sell | MSFT | 6.69 | 0.08 | rebalance down |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | sell | META | 6.52 | 0.01 | rebalance down |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | sell | AMZN | 6.56 | 0.02 | rebalance down |
| 2026-12-08T19:30 | Heikin-Ashi · 1h | sell | AAPL | 6.58 | 0.06 | rebalance down |
| 2026-12-08T19:30 | Parabolic SAR · 1h | sell | SQQQ | 10.45 | 0.11 | exit signal |
| 2026-12-08T19:30 | MACD zero-line · 1h | buy | MSFT | 15.77 | — | entry signal |
| 2026-12-08T19:30 | MACD zero-line · 1h | sell | SQQQ | 15.82 | 0.22 | exit signal |
| 2026-12-08T19:30 | MACD cross · 1h | buy | QQQ | 3.38 | — | entry signal |
| 2026-12-08T19:30 | MACD cross · 1h | buy | ETHU | 3.38 | — | entry signal |
| 2026-12-08T19:30 | MACD cross · 1h | sell | SQQQ | 4.89 | 0.28 | exit signal |
| 2026-12-08T19:30 | MACD cross · 1h | sell | BITX | 2.72 | -0.03 | rebalance down |
| 2026-12-08T19:20 | Agent (aggressive) | buy | QQQ | 39.25 | — | following MFI reversion |
| 2026-12-08T19:20 | Agent | buy | QQQ | 15.01 | — | following MFI reversion |
| 2026-12-08T19:20 | OBV trend · 1h | sell | META | 10.10 | 0.00 | target is flat |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 20:00:05.000129+00:00 -> 2026-12-08 20:10:05.000129+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
