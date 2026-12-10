# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T11:53:05.000149+00:00 · 91533 ticks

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

Today: 10575 decisions in 2115 calls, $0.1481 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T11:53 | 3 / 1 / 1 | DOGE-USD 15% |  |
| Breezy | 2026-12-10T11:53 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-10T11:53 | 4 / 1 / 0 | ETH-USD 65% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.09 | 15.09 | 0 | — | 10.92 | 3.61 | -4.89 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 114.94 | 14.94 | 33 | 57.6 | 16.29 | 2.50 | -10.74 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.87 | 4.87 | 0 | — | 5.98 | 1.33 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.48 | 2.75 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.51 | -1.49 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.77 | -3.23 | 77 | 48.1 | 4.55 | 0.91 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 11 | Hold SPY | benchmark | 95.75 | -4.25 | 0 | — | -6.71 | -1.73 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.10 | -4.73 | -6.05 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.93 | -7.07 | 205 | 32.7 | -5.65 | -7.34 | -6.06 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 52 | 25.0 | -8.10 | -1.06 | -22.19 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.70 | -8.30 | 0 | — | -10.84 | -2.26 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 91.23 | -8.77 | 325 | 32.9 | -1.88 | -0.42 | -8.52 | 232 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.35 | -4.68 | -17.31 | 1 |
| 19 | Trend pullback · 1h | trend | 86.81 | -13.19 | 129 | 22.5 | -5.14 | -4.03 | -7.16 | 22 |
| 20 | Opening range 30m | breakout | 85.57 | -14.43 | 577 | 35.0 | -3.51 | -1.05 | -10.11 | 501 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.33 | -5.15 | -15.88 | 60 |
| 23 | Daily: Bullish score | daily | 80.46 | -19.54 | 25 | 20.0 | -17.00 | -4.35 | -18.05 | 19 |
| 24 | Agent (aggressive) | meta | 79.10 | -20.90 | 145 | 38.6 | -5.74 | -1.57 | -11.99 | 94 |
| 25 | VWAP reversion · 1h | reversion | 76.56 | -23.44 | 211 | 39.8 | -22.10 | -3.90 | -25.26 | 153 |
| 26 | Opening range 15m | breakout | 75.91 | -24.09 | 754 | 32.9 | -15.60 | -4.20 | -17.40 | 666 |
| 27 | Max aggression: 5-day momentum | meta | 75.81 | -24.19 | 31 | 38.7 | -52.82 | -2.22 | -67.33 | 22 |
| 28 | Agent | meta | 74.95 | -25.05 | 317 | 37.5 | -20.98 | -4.47 | -23.45 | 216 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 73.08 | -26.92 | 3 | 0.0 | -19.84 | -2.23 | -30.16 | 1 |
| 30 | Connors RSI(2) · 1h | reversion | 72.89 | -27.11 | 276 | 39.5 | -16.76 | -6.78 | -18.01 | 72 |
| 31 | Volume breakout · 1h | breakout | 72.45 | -27.55 | 233 | 33.9 | -20.18 | -8.52 | -21.49 | 59 |
| 32 | Parabolic SAR · 1h | trend | 72.44 | -27.56 | 271 | 30.3 | -28.85 | -6.20 | -29.51 | 194 |
| 33 | Max aggression: 1-day momentum | meta | 70.79 | -29.21 | 40 | 27.5 | -56.30 | -3.44 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 70.43 | -29.57 | 324 | 21.3 | -38.71 | -6.77 | -39.17 | 310 |
| 35 | Keltner breakout · 1h | breakout | 69.48 | -30.52 | 177 | 24.9 | -28.70 | -6.46 | -29.28 | 141 |
| 36 | Ichimoku · 1h | trend | 69.33 | -30.68 | 140 | 15.0 | -28.40 | -6.99 | -28.42 | 99 |
| 37 | Donchian 55/20 · 1h | breakout | 68.61 | -31.39 | 115 | 13.0 | -33.04 | -8.12 | -33.15 | 79 |
| 38 | Daily: Momentum burst | daily | 67.49 | -32.51 | 36 | 16.7 | -34.18 | -4.57 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 65.90 | -34.10 | 259 | 21.6 | -37.39 | -6.38 | -37.77 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 64.78 | -35.22 | 255 | 25.1 | -32.56 | -8.04 | -34.19 | 195 |
| 41 | Stochastic reversion · 1h | reversion | 62.09 | -37.91 | 508 | 37.6 | -37.55 | -3.84 | -40.97 | 432 |
| 42 | MACD zero-line · 1h | trend | 61.86 | -38.14 | 237 | 21.9 | -32.10 | -7.41 | -32.63 | 190 |
| 43 | Hold BTC | benchmark | 61.01 | -38.99 | 6 | 0.0 | -42.07 | -4.73 | -51.56 | 1 |
| 44 | RSI momentum · 1h | momentum | 60.93 | -39.06 | 241 | 17.0 | -40.83 | -8.26 | -40.84 | 191 |
| 45 | EMA 20/50 cross · 1h | trend | 60.50 | -39.50 | 164 | 8.5 | -36.48 | -9.04 | -36.82 | 120 |
| 46 | Donchian 20/10 · 1h | breakout | 60.41 | -39.59 | 225 | 19.6 | -36.45 | -7.10 | -36.49 | 181 |
| 47 | Heikin-Ashi · 1h | trend | 59.13 | -40.87 | 687 | 25.2 | -43.70 | -7.58 | -44.85 | 607 |
| 48 | OBV trend · 1h | momentum | 58.33 | -41.67 | 407 | 19.4 | -41.39 | -9.64 | -41.56 | 207 |
| 49 | ROC + volume · 1h | momentum | 57.98 | -42.02 | 551 | 27.4 | -36.24 | -6.45 | -36.35 | 316 |
| 50 | Triple EMA stack · 1h | trend | 57.95 | -42.05 | 215 | 14.4 | -39.77 | -9.68 | -39.90 | 149 |
| 51 | EMA 9/21 cross · 1h | trend | 56.58 | -43.42 | 364 | 14.0 | -40.20 | -8.19 | -40.24 | 292 |
| 52 | MACD cross · 1h | trend | 55.40 | -44.60 | 583 | 22.5 | -50.21 | -7.88 | -55.38 | 498 |
| 53 | MFI reversion · 1h | reversion | 53.84 | -46.16 | 652 | 32.7 | -39.72 | -5.53 | -45.16 | 185 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.20 | -8.86 | -57.78 | 678 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.60 | -8.88 | -58.59 | 584 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.99 | -36.79 | -98.99 | 5381 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.60 | -30.20 | -83.60 | 1378 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.13 | -40.69 | -93.15 | 2325 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.71 | -26.15 | -90.71 | 1849 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.59 | -29.71 | -89.59 | 2175 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.01 | -25.56 | -86.01 | 1804 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -42.08 | -97.90 | 3342 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.89 | -41.45 | -95.89 | 3219 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.73 | -33.45 | -92.73 | 2180 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.84 | -28.06 | -78.84 | 1494 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.48 | -99.74 | 6249 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.73 | -31.88 | -92.73 | 2447 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.75 | -34.84 | -93.75 | 3015 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.98 | -99.78 | 5884 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.43 | -36.42 | -92.43 | 2140 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.99 | -18.43 | -50.01 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.39 | -22.34 | -81.42 | 1739 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.15 | -11.62 | -60.17 | 1143 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.75 | -46.43 | -96.75 | 3062 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.27 | -3.91 | -41.58 | 192 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.45 | -6.71 | -49.86 | 489 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -52.86 | -99.20 | 5086 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.19 | -21.30 | -70.19 | 1204 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.96 | -37.63 | -93.96 | 2631 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.13 | -4.20 | -47.98 | 260 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.67 | -4.48 | -42.79 | 441 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.52 | -28.26 | -82.54 | 1568 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -58.88 | -99.75 | 6381 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.74 | -29.10 | -92.77 | 2501 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.84 | -21.28 | -85.89 | 2037 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.81 | -28.75 | -91.86 | 2118 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -47.24 | -98.35 | 4010 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.58 | -41.42 | -90.58 | 2202 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.97 | -26.91 | -66.00 | 759 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.01 | -19.68 | -68.08 | 1094 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.25 | -16.59 | -86.45 | 1815 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -47.80 | -98.26 | 4384 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -87.44 | -99.91 | 7985 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.64 | -5.14 | -48.47 | 292 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T10:00 | VWAP reversion · 1h | buy | BTC-USD | 18.50 | — | entry signal |
| 2026-12-10T10:00 | Triple EMA stack · 1h | sell | XRP-USD | 14.34 | -0.25 | exit signal |
| 2026-12-10T10:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 7.97 | -0.16 | exit signal |
| 2026-12-10T09:10 | VWAP reversion · 1h | sell | BTC-USD | 18.50 | -0.61 | stop-loss |
| 2026-12-10T09:00 | Donchian 20/10 · 1h | sell | XRP-USD | 10.06 | -0.17 | exit signal |
| 2026-12-10T09:00 | Donchian 20/10 · 1h | sell | ETH-USD | 9.97 | -0.24 | exit signal |
| 2026-12-10T09:00 | OBV trend · 1h | sell | XRP-USD | 14.40 | -0.36 | exit signal |
| 2026-12-10T09:00 | OBV trend · 1h | sell | DOGE-USD | 14.40 | -0.36 | exit signal |
| 2026-12-10T09:00 | RSI momentum · 1h | sell | XRP-USD | 12.04 | -0.20 | exit signal |
| 2026-12-10T09:00 | RSI momentum · 1h | sell | ETH-USD | 12.05 | -0.29 | exit signal |
| 2026-12-10T09:00 | Ichimoku · 1h | sell | XRP-USD | 17.09 | -0.43 | exit signal |
| 2026-12-10T09:00 | Ichimoku · 1h | sell | ETH-USD | 17.02 | -0.49 | exit signal |
| 2026-12-10T09:00 | Supertrend · 1h | sell | SOL-USD | 5.90 | -0.11 | exit signal |
| 2026-12-10T09:00 | Supertrend · 1h | sell | ETH-USD | 4.90 | -0.26 | exit signal |
| 2026-12-10T09:00 | Triple EMA stack · 1h | sell | ETH-USD | 14.36 | -0.37 | exit signal |
| 2026-12-10T09:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 7.97 | -0.21 | exit signal |
| 2026-12-10T08:15 | EMA 20/50 cross · 1h | buy | XRP-USD | 3.27 | — | rebalance up |
| 2026-12-10T08:15 | EMA 20/50 cross · 1h | buy | ETH-USD | 3.36 | — | rebalance up |
| 2026-12-10T08:15 | EMA 20/50 cross · 1h | sell | SOL-USD | 7.41 | -0.27 | stop-loss |
| 2026-12-10T08:10 | Donchian 55/20 · 1h | sell | BTC-USD | 17.03 | -0.54 | stop-loss |
| 2026-12-10T08:00 | Donchian 20/10 · 1h | sell | BTC-USD | 10.01 | -0.07 | exit signal |
| 2026-12-10T07:00 | VWAP reversion · 1h | buy | BTC-USD | 19.11 | — | entry signal |
| 2026-12-10T07:00 | OBV trend · 1h | buy | DOGE-USD | 14.77 | — | entry signal |
| 2026-12-10T06:00 | RSI momentum · 1h | buy | XRP-USD | 3.33 | — | rebalance up |
| 2026-12-10T06:00 | RSI momentum · 1h | buy | ETH-USD | 3.47 | — | rebalance up |
| 2026-12-10T06:00 | RSI momentum · 1h | sell | BTC-USD | 8.61 | -0.23 | exit signal |
| 2026-12-10T06:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 3.28 | — | rebalance up |
| 2026-12-10T06:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 2.95 | — | rebalance up |
| 2026-12-10T06:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 5.09 | -0.14 | exit signal |
| 2026-12-10T06:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 5.46 | 0.11 | exit signal |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 11:53:05.000149+00:00 -> 2026-12-10 12:03:05.000149+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
