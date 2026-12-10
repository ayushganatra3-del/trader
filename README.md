# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T05:25:05.000153+00:00 · 91151 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.95 (-25.05%)

Closed trades 317, win rate 37.5%, fees £8.09, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-10 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, TEAM 12%, HOOD 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-09)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 28.87 · VIX 20.73 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.7, LABU 5.2, AAPL 4.4, SQQQ 4.2, META 4.1, AMZN 3.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 4845 decisions in 969 calls, $0.0679 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T05:25 | 2 / 3 / 0 | XRP-USD 14% |  |
| Breezy | 2026-12-10T05:25 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-10T05:25 | 5 / 0 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.33 | +5.13% | 14 |
| Stochastic reversion | AMZN | 2.27 | +1.11% | 13 |
| Stochastic reversion | LABU | 2.24 | +11.27% | 13 |
| Z-score reversion | PLTR | 2.24 | +2.24% | 5 |
| Stochastic reversion | PLTR | 2.10 | +3.94% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.03 | 15.03 | 0 | — | 10.92 | 3.61 | -4.89 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 114.94 | 14.94 | 33 | 57.6 | 16.29 | 2.50 | -10.74 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.81 | 4.81 | 0 | — | 5.98 | 1.33 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.48 | 2.75 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.45 | -1.55 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.71 | -3.29 | 77 | 48.1 | 4.54 | 0.90 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 11 | Hold SPY | benchmark | 95.70 | -4.30 | 0 | — | -6.71 | -1.73 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.10 | -4.73 | -6.05 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.93 | -7.07 | 205 | 32.7 | -5.65 | -7.34 | -6.06 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 52 | 25.0 | -8.10 | -1.06 | -22.19 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.64 | -8.36 | 0 | — | -10.84 | -2.26 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 91.21 | -8.79 | 325 | 32.9 | -1.88 | -0.42 | -8.52 | 232 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.35 | -4.68 | -17.31 | 1 |
| 19 | Trend pullback · 1h | trend | 86.79 | -13.21 | 129 | 22.5 | -5.14 | -4.03 | -7.16 | 22 |
| 20 | Opening range 30m | breakout | 85.57 | -14.43 | 577 | 35.0 | -3.51 | -1.05 | -10.11 | 501 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.49 | -5.20 | -16.03 | 61 |
| 23 | Daily: Bullish score | daily | 80.43 | -19.57 | 25 | 20.0 | -17.00 | -4.35 | -18.05 | 19 |
| 24 | Agent (aggressive) | meta | 79.10 | -20.90 | 145 | 38.6 | -5.74 | -1.57 | -11.99 | 94 |
| 25 | VWAP reversion · 1h | reversion | 77.06 | -22.95 | 210 | 40.0 | -21.65 | -3.81 | -25.26 | 149 |
| 26 | Opening range 15m | breakout | 75.91 | -24.09 | 754 | 32.9 | -15.60 | -4.20 | -17.40 | 666 |
| 27 | Max aggression: 5-day momentum | meta | 75.76 | -24.24 | 31 | 38.7 | -52.82 | -2.22 | -67.33 | 22 |
| 28 | Agent | meta | 74.95 | -25.05 | 317 | 37.5 | -20.98 | -4.47 | -23.45 | 216 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 73.04 | -26.96 | 3 | 0.0 | -19.84 | -2.23 | -30.16 | 1 |
| 30 | Connors RSI(2) · 1h | reversion | 72.87 | -27.13 | 276 | 39.5 | -16.76 | -6.78 | -18.01 | 72 |
| 31 | Volume breakout · 1h | breakout | 72.43 | -27.57 | 233 | 33.9 | -20.18 | -8.52 | -21.49 | 59 |
| 32 | Parabolic SAR · 1h | trend | 72.42 | -27.59 | 271 | 30.3 | -28.82 | -6.19 | -29.88 | 196 |
| 33 | Max aggression: 1-day momentum | meta | 70.75 | -29.25 | 40 | 27.5 | -56.30 | -3.44 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 70.40 | -29.60 | 324 | 21.3 | -38.18 | -6.65 | -38.65 | 306 |
| 35 | Ichimoku · 1h | trend | 70.08 | -29.92 | 138 | 15.2 | -27.57 | -6.78 | -27.91 | 99 |
| 36 | Keltner breakout · 1h | breakout | 69.47 | -30.53 | 177 | 24.9 | -29.12 | -6.58 | -29.42 | 143 |
| 37 | Donchian 55/20 · 1h | breakout | 69.12 | -30.88 | 114 | 13.2 | -33.33 | -8.23 | -33.64 | 82 |
| 38 | Daily: Momentum burst | daily | 67.48 | -32.52 | 36 | 16.7 | -34.18 | -4.57 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.19 | -33.81 | 257 | 21.8 | -37.03 | -6.31 | -37.77 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 64.75 | -35.25 | 255 | 25.1 | -32.68 | -8.08 | -34.19 | 196 |
| 41 | Stochastic reversion · 1h | reversion | 62.06 | -37.94 | 508 | 37.6 | -37.13 | -3.78 | -40.97 | 428 |
| 42 | MACD zero-line · 1h | trend | 61.85 | -38.15 | 237 | 21.9 | -32.29 | -7.47 | -32.82 | 191 |
| 43 | Hold BTC | benchmark | 61.78 | -38.22 | 6 | 0.0 | -40.97 | -4.64 | -51.56 | 1 |
| 44 | RSI momentum · 1h | momentum | 61.51 | -38.49 | 238 | 17.2 | -40.18 | -8.11 | -40.52 | 191 |
| 45 | Donchian 20/10 · 1h | breakout | 60.95 | -39.05 | 222 | 19.4 | -36.23 | -7.07 | -36.48 | 183 |
| 46 | EMA 20/50 cross · 1h | trend | 60.89 | -39.11 | 163 | 8.6 | -36.00 | -8.93 | -36.45 | 120 |
| 47 | Heikin-Ashi · 1h | trend | 59.13 | -40.87 | 687 | 25.2 | -43.65 | -7.55 | -44.94 | 608 |
| 48 | OBV trend · 1h | momentum | 59.03 | -40.97 | 405 | 19.5 | -40.38 | -9.47 | -40.66 | 205 |
| 49 | Triple EMA stack · 1h | trend | 58.57 | -41.43 | 213 | 14.6 | -39.00 | -9.54 | -39.43 | 150 |
| 50 | ROC + volume · 1h | momentum | 57.97 | -42.03 | 551 | 27.4 | -36.22 | -6.45 | -36.32 | 316 |
| 51 | EMA 9/21 cross · 1h | trend | 56.96 | -43.04 | 360 | 13.9 | -39.63 | -8.03 | -39.97 | 291 |
| 52 | MACD cross · 1h | trend | 55.38 | -44.62 | 583 | 22.5 | -50.51 | -7.96 | -55.55 | 496 |
| 53 | MFI reversion · 1h | reversion | 53.83 | -46.17 | 652 | 32.7 | -39.72 | -5.53 | -45.16 | 185 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.90 | -8.76 | -57.78 | 673 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.31 | -8.77 | -58.67 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.03 | -36.51 | -99.03 | 5401 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.56 | -29.84 | -83.60 | 1380 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.22 | -40.01 | -93.23 | 2331 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.77 | -25.85 | -90.82 | 1853 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.74 | -29.27 | -89.77 | 2181 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.09 | -25.22 | -86.13 | 1812 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.92 | -41.22 | -97.92 | 3347 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -40.84 | -95.93 | 3224 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.60 | -32.76 | -92.62 | 2170 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.83 | -27.82 | -78.83 | 1494 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -53.18 | -99.73 | 6241 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.71 | -31.27 | -92.74 | 2448 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.80 | -34.67 | -93.80 | 3021 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -54.98 | -99.78 | 5893 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.49 | -35.79 | -92.49 | 2141 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.05 | -18.32 | -50.05 | 653 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.30 | -22.01 | -81.32 | 1736 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.56 | -11.48 | -59.75 | 1144 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.73 | -45.77 | -96.74 | 3059 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.36 | -3.35 | -39.97 | 201 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.14 | -6.64 | -49.86 | 488 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -51.90 | -99.19 | 5088 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.01 | -21.06 | -70.04 | 1202 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.96 | -36.99 | -93.97 | 2631 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.13 | -4.20 | -47.98 | 260 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.83 | -4.51 | -42.79 | 438 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.65 | -27.95 | -82.68 | 1572 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -56.20 | -99.75 | 6386 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.70 | -28.87 | -92.71 | 2501 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.59 | -21.13 | -85.64 | 2029 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.75 | -28.53 | -91.79 | 2116 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -45.93 | -98.32 | 4006 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.57 | -40.93 | -90.57 | 2200 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.08 | -26.55 | -66.17 | 760 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.90 | -19.37 | -67.92 | 1095 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.01 | -16.47 | -86.38 | 1808 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -47.00 | -98.26 | 4383 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -81.78 | -99.91 | 7982 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.84 | -5.18 | -48.47 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T05:00 | OBV trend · 1h | buy | XRP-USD | 14.76 | — | entry signal |
| 2026-12-10T05:00 | Ichimoku · 1h | buy | XRP-USD | 17.52 | — | entry signal |
| 2026-12-10T05:00 | Triple EMA stack · 1h | buy | XRP-USD | 4.74 | — | rebalance up |
| 2026-12-10T05:00 | Triple EMA stack · 1h | buy | ETH-USD | 4.92 | — | rebalance up |
| 2026-12-10T05:00 | Triple EMA stack · 1h | sell | SOL-USD | 11.72 | -0.17 | exit signal |
| 2026-12-10T05:00 | Triple EMA stack · 1h | sell | BTC-USD | 11.61 | 0.17 | exit signal |
| 2026-12-10T03:00 | Stochastic reversion · 1h | buy | DOGE-USD | 1.26 | — | entry signal |
| 2026-12-10T02:00 | Donchian 20/10 · 1h | buy | XRP-USD | 3.34 | — | rebalance up |
| 2026-12-10T02:00 | Donchian 20/10 · 1h | buy | ETH-USD | 3.33 | — | rebalance up |
| 2026-12-10T02:00 | Donchian 20/10 · 1h | buy | BTC-USD | 3.31 | — | rebalance up |
| 2026-12-10T02:00 | Donchian 20/10 · 1h | sell | SOL-USD | 6.66 | -0.23 | exit signal |
| 2026-12-10T02:00 | OBV trend · 1h | sell | ETH-USD | 11.52 | -0.20 | exit signal |
| 2026-12-10T02:00 | OBV trend · 1h | sell | DOGE-USD | 11.76 | -0.18 | exit signal |
| 2026-12-10T02:00 | OBV trend · 1h | sell | BTC-USD | 11.70 | -0.03 | exit signal |
| 2026-12-10T02:00 | RSI momentum · 1h | sell | SOL-USD | 8.67 | -0.24 | exit signal |
| 2026-12-10T02:00 | ROC + volume · 1h | sell | ETH-USD | 8.16 | -0.17 | exit signal |
| 2026-12-10T02:00 | Supertrend · 1h | buy | SOL-USD | 6.01 | — | entry |
| 2026-12-10T02:00 | Supertrend · 1h | sell | DOGE-USD | 4.91 | -0.25 | exit signal |
| 2026-12-10T02:00 | Supertrend · 1h | sell | BTC-USD | 4.94 | 0.02 | exit signal |
| 2026-12-10T02:00 | MACD zero-line · 1h | sell | ETH-USD | 15.32 | -0.19 | exit signal |
| 2026-12-10T02:00 | MACD cross · 1h | sell | ETH-USD | 2.45 | 0.04 | exit signal |
| 2026-12-10T02:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 5.04 | -0.19 | exit signal |
| 2026-12-10T01:50 | Triple EMA stack · 1h | buy | SOL-USD | 4.47 | — | rebalance up |
| 2026-12-10T01:50 | Triple EMA stack · 1h | buy | BTC-USD | 3.30 | — | rebalance up |
| 2026-12-10T01:50 | Triple EMA stack · 1h | sell | DOGE-USD | 9.70 | -0.29 | stop-loss |
| 2026-12-10T01:50 | EMA 20/50 cross · 1h | sell | DOGE-USD | 6.58 | -0.23 | stop-loss |
| 2026-12-10T01:35 | ROC + volume · 1h | sell | BTC-USD | 8.22 | -0.10 | stop-loss |
| 2026-12-10T01:00 | OBV trend · 1h | buy | ETH-USD | 3.15 | — | rebalance up |
| 2026-12-10T01:00 | OBV trend · 1h | buy | DOGE-USD | 11.94 | — | entry |
| 2026-12-10T01:00 | OBV trend · 1h | buy | BTC-USD | 3.42 | — | rebalance up |
| 2026-12-10T01:00 | OBV trend · 1h | sell | XRP-USD | 8.56 | 0.01 | exit signal |
| 2026-12-10T01:00 | OBV trend · 1h | sell | SOL-USD | 9.96 | -0.10 | exit signal |
| 2026-12-10T01:00 | ROC + volume · 1h | buy | ETH-USD | 3.81 | — | rebalance up |
| 2026-12-10T01:00 | ROC + volume · 1h | buy | BTC-USD | 5.05 | — | rebalance up |
| 2026-12-10T01:00 | ROC + volume · 1h | sell | XRP-USD | 4.50 | -0.02 | exit signal |
| 2026-12-10T01:00 | ROC + volume · 1h | sell | SOL-USD | 4.47 | -0.05 | exit signal |
| 2026-12-10T01:00 | ROC + volume · 1h | sell | DOGE-USD | 3.65 | -0.05 | exit signal |
| 2026-12-10T01:00 | Heikin-Ashi · 1h | sell | ETH-USD | 14.68 | -0.24 | exit signal |
| 2026-12-10T01:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 14.61 | -0.31 | exit signal |
| 2026-12-10T01:00 | ADX DI cross · 1h | sell | XRP-USD | 9.92 | -0.14 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 05:25:05.000153+00:00 -> 2026-12-10 05:35:05.000153+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
