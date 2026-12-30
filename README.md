# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T16:00:05.000131+00:00 · 120285 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.88 (-24.12%)

Closed trades 387, win rate 40.3%, fees £9.41, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, PRLD 12%, TEAM 12%, DMRA 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-29)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.71 · VIX 15.55 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, PLTR 6.1, AMZN 6.0, TSLA 5.4, SPY 5.3, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 21060 decisions in 2862 calls, $0.2753 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T16:00 | 0 / 8 / 22 | cash |  |
| Breezy | 2026-12-30T16:00 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-30T16:00 | 4 / 22 / 4 | COIN 58% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| CCI reversion | AMZN | 2.12 | +0.77% | 9 |
| Connors RSI(2) · 1h | AMD | 1.93 | +1.23% | 4 |
| Bollinger reversion | PLTR | 1.83 | +1.58% | 7 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.12 | 22.12 | 0 | — | 8.36 | 3.04 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.61 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.56 | 3.33 | -3.77 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.53 | 1.53 | 0 | — | 1.23 | 0.39 | -11.14 | 1 |
| 7 | Copy: Insider buying | copy | 100.42 | 0.42 | 96 | 45.8 | 14.52 | 2.27 | -12.34 | 75 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 11 | Hold SPY | benchmark | 99.29 | -0.71 | 0 | — | -4.71 | -0.99 | -10.53 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.68 | -3.32 | 260 | 34.6 | -5.51 | -5.16 | -6.43 | 39 |
| 13 | Copy: Congress Democrats (NANC) | copy | 95.47 | -4.53 | 0 | — | -4.77 | -0.84 | -12.89 | 1 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Agent (rotation) | meta | 94.98 | -5.02 | 416 | 36.1 | 5.71 | 1.59 | -7.47 | 212 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 83.27 | -16.73 | 719 | 35.9 | -7.73 | -2.21 | -11.06 | 468 |
| 20 | Squeeze breakout · 1h | breakout | 83.25 | -16.75 | 122 | 25.4 | -7.26 | -1.92 | -11.85 | 68 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.44 | -19.56 | 28 | 21.4 | -11.68 | -3.09 | -14.53 | 16 |
| 24 | Trend pullback · 1h | trend | 79.25 | -20.75 | 163 | 21.5 | -13.06 | -4.68 | -13.61 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.17 | -21.83 | 3 | 0.0 | -13.01 | -1.27 | -27.32 | 1 |
| 26 | Agent | meta | 75.88 | -24.12 | 387 | 40.3 | -16.15 | -3.36 | -19.41 | 194 |
| 27 | Parabolic SAR · 1h | trend | 74.58 | -25.42 | 339 | 29.8 | -17.88 | -2.92 | -26.56 | 194 |
| 28 | VWAP reversion · 1h | reversion | 73.09 | -26.91 | 259 | 40.9 | -20.10 | -3.53 | -21.71 | 130 |
| 29 | Opening range 15m | breakout | 71.30 | -28.70 | 927 | 33.8 | -16.98 | -4.65 | -17.40 | 615 |
| 30 | Keltner breakout · 1h | breakout | 69.29 | -30.71 | 234 | 29.1 | -24.87 | -5.46 | -27.52 | 160 |
| 31 | ADX DI cross · 1h | trend | 69.13 | -30.87 | 388 | 22.7 | -27.19 | -4.38 | -31.79 | 288 |
| 32 | Volume breakout · 1h | breakout | 68.85 | -31.14 | 290 | 33.8 | -19.93 | -6.81 | -21.21 | 63 |
| 33 | Daily: Momentum burst | daily | 68.44 | -31.56 | 53 | 32.1 | -32.45 | -3.95 | -37.09 | 31 |
| 34 | Ichimoku · 1h | trend | 68.32 | -31.68 | 168 | 17.3 | -15.32 | -3.83 | -19.26 | 94 |
| 35 | Bollinger breakout · 1h | breakout | 66.80 | -33.20 | 329 | 28.3 | -23.85 | -4.58 | -29.06 | 207 |
| 36 | Donchian 55/20 · 1h | breakout | 66.26 | -33.74 | 147 | 12.9 | -24.83 | -5.93 | -25.79 | 95 |
| 37 | Supertrend · 1h | trend | 65.32 | -34.68 | 317 | 25.9 | -22.64 | -3.84 | -27.35 | 185 |
| 38 | RSI momentum · 1h | momentum | 64.99 | -35.01 | 286 | 21.0 | -27.17 | -5.02 | -31.61 | 173 |
| 39 | Connors RSI(2) · 1h | reversion | 64.62 | -35.38 | 378 | 38.6 | -17.03 | -9.45 | -17.12 | 126 |
| 40 | Donchian 20/10 · 1h | breakout | 63.12 | -36.88 | 287 | 23.7 | -24.65 | -4.56 | -28.56 | 186 |
| 41 | Hold BTC | benchmark | 63.07 | -36.93 | 7 | 14.3 | -39.98 | -3.64 | -49.50 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.99 | -37.02 | 284 | 26.4 | -20.95 | -4.52 | -23.64 | 162 |
| 43 | Stochastic reversion · 1h | reversion | 60.97 | -39.03 | 661 | 39.8 | -29.78 | -2.91 | -37.10 | 422 |
| 44 | EMA 20/50 cross · 1h | trend | 60.65 | -39.35 | 190 | 11.1 | -23.99 | -5.31 | -25.35 | 111 |
| 45 | Max aggression: 1-day momentum | meta | 60.39 | -39.61 | 52 | 28.8 | -31.53 | -1.03 | -55.29 | 35 |
| 46 | ROC + volume · 1h | momentum | 58.84 | -41.16 | 695 | 29.6 | -29.28 | -4.56 | -34.90 | 313 |
| 47 | Heikin-Ashi · 1h | trend | 58.67 | -41.33 | 839 | 26.5 | -36.51 | -5.50 | -37.29 | 611 |
| 48 | Max aggression: 5-day momentum | meta | 58.39 | -41.61 | 40 | 35.0 | -43.05 | -1.34 | -60.88 | 23 |
| 49 | Triple EMA stack · 1h | trend | 57.79 | -42.21 | 272 | 17.3 | -24.89 | -5.09 | -28.14 | 154 |
| 50 | EMA 9/21 cross · 1h | trend | 56.51 | -43.49 | 429 | 16.8 | -24.24 | -4.04 | -29.24 | 257 |
| 51 | OBV trend · 1h | momentum | 54.75 | -45.25 | 534 | 21.7 | -33.64 | -7.47 | -34.98 | 233 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.85 | -8.51 | -58.28 | 622 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.96 | -7.98 | -53.92 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.57 | -31.84 | -98.57 | 5259 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.57 | -26.13 | -83.74 | 1344 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.49 | -37.35 | -92.55 | 2234 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.78 | -23.22 | -88.92 | 1767 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.50 | -26.61 | -88.71 | 2132 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.32 | -22.39 | -82.35 | 1769 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.33 | -37.20 | -97.39 | 3183 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.56 | -37.68 | -95.60 | 3198 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.47 | -30.72 | -91.47 | 2257 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.42 | -28.03 | -79.49 | 1479 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -45.43 | -99.65 | 6025 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.13 | -4.87 | -45.68 | 458 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.36 | -26.50 | -90.55 | 2326 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.11 | -34.93 | -93.13 | 2969 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.45 | -99.69 | 5648 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.48 | -33.23 | -91.59 | 2076 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.07 | -23.45 | -54.16 | 646 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.96 | -24.35 | -83.97 | 1895 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.06 | -9.10 | -54.24 | 1118 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.64 | -42.83 | -95.65 | 2989 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.53 | -3.23 | -38.31 | 202 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.09 | -4.98 | -45.69 | 459 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -47.04 | -99.03 | 4842 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.72 | -18.77 | -68.16 | 1214 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.84 | -33.56 | -92.97 | 2583 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.87 | -3.72 | -39.68 | 385 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.51 | -4.90 | -46.29 | 228 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.66 | -26.36 | -80.80 | 1541 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.62 | -99.65 | 6082 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.65 | -28.07 | -92.65 | 2406 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.07 | -22.90 | -87.07 | 1944 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.64 | -27.75 | -91.64 | 2083 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.12 | -41.16 | -98.12 | 3882 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.22 | -38.46 | -90.22 | 2205 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.52 | -22.04 | -63.52 | 804 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.34 | -15.30 | -61.58 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.68 | -15.98 | -86.68 | 1832 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.06 | -42.41 | -98.06 | 4217 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -99.61 | -99.89 | 7686 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.85 | -5.06 | -42.38 | 189 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.81 | -4.84 | -43.81 | 251 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T16:00 | Agent (rotation) | sell | XRP-USD | 6.26 | -0.11 | selected signal exited |
| 2026-12-30T16:00 | Squeeze breakout · 1h | sell | XRP-USD | 20.77 | -0.31 | exit signal |
| 2026-12-30T16:00 | Bollinger breakout · 1h | sell | XRP-USD | 16.67 | -0.21 | exit signal |
| 2026-12-30T16:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 14.64 | -0.07 | exit signal |
| 2026-12-30T16:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 3.48 | -0.05 | exit signal |
| 2026-12-30T16:00 | Opening range 15m | sell | MSFT | 14.30 | -0.07 | stop-loss |
| 2026-12-30T15:45 | Agent (rotation) | sell | SOL-USD | 6.23 | -0.14 | selected signal exited |
| 2026-12-30T15:45 | Agent (rotation) | sell | DOGE-USD | 6.25 | -0.11 | selected signal exited |
| 2026-12-30T15:45 | Squeeze breakout · 1h | buy | XRP-USD | 4.23 | — | rebalance up |
| 2026-12-30T15:45 | Squeeze breakout · 1h | buy | PLTR | 20.83 | — | entry |
| 2026-12-30T15:45 | Squeeze breakout · 1h | sell | SOL-USD | 16.50 | -0.37 | stop-loss |
| 2026-12-30T15:45 | Squeeze breakout · 1h | sell | DOGE-USD | 16.57 | -0.29 | stop-loss |
| 2026-12-30T15:45 | Keltner breakout · 1h | sell | SOL-USD | 17.07 | -0.38 | stop-loss |
| 2026-12-30T15:45 | Bollinger breakout · 1h | buy | XRP-USD | 3.40 | — | rebalance up |
| 2026-12-30T15:45 | Bollinger breakout · 1h | buy | PLTR | 16.72 | — | entry |
| 2026-12-30T15:45 | Bollinger breakout · 1h | sell | SOL-USD | 13.32 | -0.16 | stop-loss |
| 2026-12-30T15:45 | Bollinger breakout · 1h | sell | DOGE-USD | 13.29 | -0.18 | stop-loss |
| 2026-12-30T15:45 | Opening range 30m | sell | MSFT | 20.72 | -0.13 | stop-loss |
| 2026-12-30T15:40 | Opening range 30m | sell | AMZN | 20.74 | -0.11 | stop-loss |
| 2026-12-30T15:40 | Opening range 15m | sell | AMZN | 17.81 | -0.06 | stop-loss |
| 2026-12-30T15:35 | Stochastic reversion · 1h | buy | TQQQ | 3.19 | — | rebalance up |
| 2026-12-30T15:35 | Stochastic reversion · 1h | buy | QQQ | 3.60 | — | rebalance up |
| 2026-12-30T15:35 | Stochastic reversion · 1h | buy | MSTR | 3.62 | — | rebalance up |
| 2026-12-30T15:35 | Stochastic reversion · 1h | sell | GOOGL | 6.70 | -0.08 | stop-loss |
| 2026-12-30T15:35 | VWAP reversion · 1h | buy | SOXL | 18.30 | — | entry |
| 2026-12-30T15:35 | Heikin-Ashi · 1h | buy | DOGE-USD | 2.94 | — | rebalance up |
| 2026-12-30T15:35 | Opening range 30m | buy | SQQQ | 20.81 | — | entry signal |
| 2026-12-30T15:35 | Opening range 15m | buy | SQQQ | 17.84 | — | entry signal |
| 2026-12-30T15:35 | Opening range 15m | buy | AMZN | 10.69 | — | rebalance up |
| 2026-12-30T15:35 | Opening range 15m | sell | TECL | 17.75 | -0.23 | stop-loss |
| 2026-12-30T15:35 | Opening range 15m | sell | BITX | 17.76 | -0.30 | stop-loss |
| 2026-12-30T15:30 | Agent (rotation) | buy | PLTR | 5.29 | — | following Bollinger reversion |
| 2026-12-30T15:30 | Agent | sell | AMD | 15.15 | -0.04 | selected signal exited |
| 2026-12-30T15:30 | Stochastic reversion · 1h | buy | TSLA | 3.54 | — | rebalance up |
| 2026-12-30T15:30 | Stochastic reversion · 1h | buy | BITX | 3.40 | — | rebalance up |
| 2026-12-30T15:30 | Stochastic reversion · 1h | sell | MSFT | 6.18 | 0.07 | exit signal |
| 2026-12-30T15:30 | Stochastic reversion · 1h | sell | ETHU | 5.10 | -0.03 | exit signal |
| 2026-12-30T15:30 | Connors RSI(2) · 1h | buy | META | 16.21 | — | entry signal |
| 2026-12-30T15:30 | Connors RSI(2) · 1h | buy | GOOGL | 16.21 | — | entry signal |
| 2026-12-30T15:30 | Connors RSI(2) · 1h | sell | TSLA | 13.03 | 0.09 | exit signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
