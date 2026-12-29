# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-29T13:40:05.000121+00:00 · 118723 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.08 (-23.92%)

Closed trades 379, win rate 40.4%, fees £9.26, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-29 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, PRLD 12%, DMRA 12%, TEAM 12%, CMCT 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-28)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.02 · VIX 15.43 · last follow-through day 2026-11-11

Best bullish scores: META 6.6, AMZN 6.1, PLTR 6.0, SPY 5.8, TSLA 5.4, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 12210 decisions in 2442 calls, $0.1707 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-29T13:40 | 0 / 0 / 5 | cash |  |
| Breezy | 2026-12-29T13:40 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-29T13:40 | 1 / 3 / 1 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | AMZN | 2.46 | +0.84% | 6 |
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| CCI reversion | PLTR | 2.03 | +0.68% | 7 |
| Stochastic reversion | PLTR | 2.00 | +1.46% | 7 |
| Williams %R | PLTR | 1.97 | +0.77% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.00 | 21.00 | 0 | — | 8.30 | 2.94 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.57 | 2.51 | -4.61 | 18 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.74 | -0.13 | -10.18 | 1 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 11.34 | 3.24 | -3.77 | 197 |
| 6 | Copy: Insider buying | copy | 102.67 | 2.67 | 95 | 46.3 | 17.84 | 2.73 | -12.34 | 73 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.78 | 1.78 | 0 | — | 2.98 | 0.73 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.08 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.49 | -0.51 | 0 | — | -4.16 | -0.90 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 97.01 | -2.99 | 256 | 35.2 | -5.57 | -5.19 | -6.81 | 37 |
| 13 | Agent (rotation) | meta | 95.46 | -4.54 | 412 | 36.4 | 2.36 | 0.75 | -8.90 | 219 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.29 | -4.71 | 0 | — | -6.80 | -1.24 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 64 | 26.6 | -10.44 | -1.24 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.31 | -15.69 | 119 | 26.1 | -6.04 | -1.58 | -11.85 | 62 |
| 20 | Opening range 30m | breakout | 83.40 | -16.60 | 714 | 36.0 | -8.91 | -2.50 | -11.06 | 484 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.60 | -19.40 | 180 | 42.2 | -2.18 | -0.62 | -7.24 | 84 |
| 23 | Daily: Bullish score | daily | 79.94 | -20.06 | 28 | 21.4 | -12.15 | -3.03 | -14.82 | 20 |
| 24 | Trend pullback · 1h | trend | 79.72 | -20.28 | 160 | 21.9 | -13.82 | -4.93 | -15.01 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.61 | -21.39 | 3 | 0.0 | -10.89 | -1.18 | -27.46 | 1 |
| 26 | Agent | meta | 76.08 | -23.92 | 379 | 40.4 | -16.05 | -3.34 | -19.41 | 187 |
| 27 | Parabolic SAR · 1h | trend | 74.87 | -25.13 | 332 | 29.2 | -19.09 | -3.13 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.64 | -27.36 | 253 | 40.7 | -21.98 | -3.90 | -22.63 | 128 |
| 29 | Opening range 15m | breakout | 71.96 | -28.04 | 919 | 33.9 | -18.70 | -4.85 | -19.65 | 631 |
| 30 | ADX DI cross · 1h | trend | 70.01 | -29.99 | 377 | 22.3 | -26.74 | -4.24 | -33.10 | 284 |
| 31 | Keltner breakout · 1h | breakout | 69.94 | -30.06 | 230 | 28.3 | -24.77 | -5.43 | -26.99 | 157 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.92 | -6.64 | -21.20 | 65 |
| 33 | Ichimoku · 1h | trend | 68.84 | -31.16 | 163 | 16.6 | -14.96 | -3.71 | -19.26 | 92 |
| 34 | Daily: Momentum burst | daily | 68.19 | -31.81 | 52 | 30.8 | -31.14 | -4.24 | -37.58 | 35 |
| 35 | Bollinger breakout · 1h | breakout | 67.59 | -32.41 | 322 | 28.3 | -23.61 | -4.51 | -29.75 | 202 |
| 36 | Donchian 55/20 · 1h | breakout | 66.80 | -33.20 | 141 | 12.8 | -24.25 | -5.78 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.49 | -34.51 | 310 | 24.8 | -27.62 | -4.50 | -31.73 | 201 |
| 38 | RSI momentum · 1h | momentum | 65.17 | -34.83 | 277 | 19.5 | -24.87 | -4.55 | -30.26 | 169 |
| 39 | Connors RSI(2) · 1h | reversion | 64.79 | -35.21 | 367 | 39.0 | -16.41 | -9.17 | -16.78 | 118 |
| 40 | Donchian 20/10 · 1h | breakout | 63.51 | -36.49 | 276 | 22.8 | -25.08 | -4.67 | -29.39 | 184 |
| 41 | MACD zero-line · 1h | trend | 63.19 | -36.81 | 284 | 26.4 | -25.52 | -5.20 | -27.62 | 169 |
| 42 | Max aggression: 1-day momentum | meta | 63.07 | -36.93 | 50 | 30.0 | -28.39 | -0.83 | -55.29 | 34 |
| 43 | Hold BTC | benchmark | 61.86 | -38.14 | 7 | 14.3 | -40.32 | -4.12 | -49.74 | 1 |
| 44 | Max aggression: 5-day momentum | meta | 61.38 | -38.62 | 38 | 34.2 | -40.34 | -1.17 | -60.88 | 22 |
| 45 | EMA 20/50 cross · 1h | trend | 61.17 | -38.83 | 189 | 11.1 | -21.70 | -4.81 | -24.43 | 107 |
| 46 | Stochastic reversion · 1h | reversion | 61.07 | -38.93 | 651 | 39.6 | -34.51 | -3.34 | -40.18 | 437 |
| 47 | ROC + volume · 1h | momentum | 59.96 | -40.05 | 678 | 29.6 | -30.60 | -4.71 | -38.02 | 323 |
| 48 | Heikin-Ashi · 1h | trend | 59.78 | -40.22 | 822 | 26.8 | -35.97 | -5.39 | -37.92 | 610 |
| 49 | Triple EMA stack · 1h | trend | 57.80 | -42.20 | 263 | 15.6 | -28.30 | -6.35 | -31.31 | 154 |
| 50 | EMA 9/21 cross · 1h | trend | 56.69 | -43.31 | 420 | 15.7 | -25.07 | -3.96 | -30.88 | 261 |
| 51 | OBV trend · 1h | momentum | 55.27 | -44.73 | 509 | 21.4 | -33.41 | -7.40 | -35.42 | 221 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.10 | -8.51 | -60.04 | 617 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.37 | -8.19 | -56.26 | 588 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.57 | -31.51 | -98.58 | 5313 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.58 | -25.85 | -83.71 | 1349 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.26 | -37.48 | -92.32 | 2232 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.19 | -22.96 | -88.22 | 1748 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.10 | -26.55 | -88.18 | 2128 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.21 | -21.94 | -81.25 | 1724 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.20 | -36.40 | -97.20 | 3206 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.40 | -37.62 | -95.42 | 3207 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.26 | -31.29 | -91.26 | 2261 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.73 | -27.86 | -78.78 | 1470 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -46.14 | -99.66 | 5996 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -40.25 | -5.44 | -45.71 | 464 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.94 | -26.13 | -89.95 | 2336 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -34.77 | -93.09 | 2940 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.03 | -99.68 | 5643 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.11 | -32.07 | -91.12 | 2079 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.47 | -23.00 | -53.48 | 641 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.58 | -23.64 | -83.58 | 1897 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.51 | -9.34 | -56.64 | 1130 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.47 | -42.03 | -95.50 | 2990 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.44 | -3.84 | -39.33 | 203 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.92 | -5.62 | -48.77 | 470 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -47.14 | -99.02 | 4812 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -66.66 | -18.40 | -66.67 | 1225 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.69 | -33.33 | -92.69 | 2605 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.15 | -4.04 | -40.16 | 396 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.01 | -4.73 | -45.92 | 233 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.17 | -26.15 | -80.20 | 1540 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -47.51 | -99.64 | 6054 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.47 | -28.27 | -92.49 | 2367 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.86 | -23.43 | -86.86 | 1919 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.52 | -28.03 | -91.56 | 2060 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -41.47 | -98.10 | 3843 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.18 | -39.12 | -90.18 | 2210 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.60 | -21.57 | -63.60 | 811 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.87 | -15.19 | -61.07 | 1070 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.94 | -16.21 | -85.98 | 1748 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.06 | -42.09 | -98.07 | 4189 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -94.09 | -99.89 | 7712 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.68 | -4.63 | -42.24 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.97 | -4.88 | -43.92 | 260 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-29T13:00 | Stochastic reversion · 1h | buy | ETH-USD | 10.20 | — | entry signal |
| 2026-12-29T13:00 | Stochastic reversion · 1h | buy | BTC-USD | 10.20 | — | entry signal |
| 2026-12-29T13:00 | Stochastic reversion · 1h | sell | DOGE-USD | 5.08 | -0.02 | rebalance down |
| 2026-12-29T12:01 | Stochastic reversion · 1h | buy | DOGE-USD | 15.31 | — | entry signal |
| 2026-12-29T12:00 | VWAP reversion · 1h | buy | XRP-USD | 18.19 | — | entry signal |
| 2026-12-29T11:10 | Donchian 20/10 · 1h | sell | BTC-USD | 4.16 | -0.10 | stop-loss |
| 2026-12-29T11:00 | Agent (rotation) | sell | SOL-USD | 7.83 | -0.15 | selected signal exited |
| 2026-12-29T11:00 | Squeeze breakout · 1h | sell | SOL-USD | 20.89 | -0.40 | exit signal |
| 2026-12-29T11:00 | Bollinger breakout · 1h | sell | SOL-USD | 16.79 | -0.18 | exit signal |
| 2026-12-29T11:00 | ROC + volume · 1h | sell | SOL-USD | 3.99 | -0.02 | exit signal |
| 2026-12-29T11:00 | MACD zero-line · 1h | sell | SOL-USD | 15.77 | -0.24 | exit signal |
| 2026-12-29T10:00 | MACD zero-line · 1h | sell | ETH-USD | 15.75 | -0.26 | exit signal |
| 2026-12-29T10:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 2.95 | -0.04 | exit signal |
| 2026-12-29T08:10 | Donchian 20/10 · 1h | sell | ETH-USD | 4.16 | -0.10 | stop-loss |
| 2026-12-29T08:10 | RSI momentum · 1h | sell | ETH-USD | 3.55 | -0.09 | stop-loss |
| 2026-12-29T08:10 | MACD zero-line · 1h | sell | BTC-USD | 15.69 | -0.35 | stop-loss |
| 2026-12-29T08:10 | EMA 9/21 cross · 1h | sell | ETH-USD | 3.09 | -0.07 | stop-loss |
| 2026-12-29T08:00 | Agent (rotation) | sell | DOGE-USD | 7.81 | -0.17 | selected signal exited |
| 2026-12-29T08:00 | Connors RSI(2) · 1h | buy | SOL-USD | 16.30 | — | entry signal |
| 2026-12-29T08:00 | Connors RSI(2) · 1h | buy | ETH-USD | 16.30 | — | entry signal |
| 2026-12-29T08:00 | Connors RSI(2) · 1h | buy | BTC-USD | 16.30 | — | entry signal |
| 2026-12-29T08:00 | Squeeze breakout · 1h | sell | DOGE-USD | 20.82 | -0.46 | stop-loss |
| 2026-12-29T08:00 | Bollinger breakout · 1h | buy | SOL-USD | 16.97 | — | entry |
| 2026-12-29T08:00 | Bollinger breakout · 1h | sell | ETH-USD | 11.16 | -0.21 | stop-loss |
| 2026-12-29T08:00 | Bollinger breakout · 1h | sell | BTC-USD | 11.18 | -0.19 | stop-loss |
| 2026-12-29T08:00 | RSI momentum · 1h | sell | BTC-USD | 1.52 | -0.03 | exit signal |
| 2026-12-29T08:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 2.15 | -0.05 | exit signal |
| 2026-12-29T05:00 | Agent (rotation) | buy | DOGE-USD | 7.98 | — | entry |
| 2026-12-29T05:00 | Squeeze breakout · 1h | buy | DOGE-USD | 21.28 | — | entry signal |
| 2026-12-29T05:00 | RSI momentum · 1h | buy | BTC-USD | 1.55 | — | entry signal |
| 2026-12-29T05:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 2.20 | — | entry signal |
| 2026-12-29T04:00 | Supertrend · 1h | buy | SOL-USD | 3.65 | — | entry signal |
| 2026-12-29T04:00 | MACD zero-line · 1h | buy | BTC-USD | 16.04 | — | entry signal |
| 2026-12-29T02:00 | MACD zero-line · 1h | buy | SOL-USD | 16.01 | — | entry signal |
| 2026-12-29T02:00 | MACD zero-line · 1h | buy | ETH-USD | 16.01 | — | entry signal |
| 2026-12-29T01:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 2.99 | — | entry signal |
| 2026-12-29T00:00 | Agent (rotation) | buy | SOL-USD | 7.98 | — | entry |
| 2026-12-29T00:00 | Stochastic reversion · 1h | sell | DOGE-USD | 15.36 | 0.03 | exit signal |
| 2026-12-29T00:00 | VWAP reversion · 1h | sell | XRP-USD | 18.17 | -0.02 | exit signal |
| 2026-12-29T00:00 | Squeeze breakout · 1h | buy | SOL-USD | 21.29 | — | entry signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
