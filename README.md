# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T13:50:05.000146+00:00 · 91648 ticks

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

Today: 12300 decisions in 2460 calls, $0.1722 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T13:50 | 0 / 1 / 4 | cash |  |
| Breezy | 2026-12-10T13:50 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-10T13:50 | 0 / 5 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | QQQ | 2.40 | +0.90% | 5 |
| Bollinger reversion | SQQQ | 2.33 | +5.13% | 14 |
| Stochastic reversion | AMZN | 2.27 | +1.11% | 13 |
| Stochastic reversion | LABU | 2.24 | +11.27% | 13 |
| Z-score reversion | PLTR | 2.24 | +2.24% | 5 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.26 | 15.26 | 0 | — | 10.92 | 3.61 | -4.89 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 114.94 | 14.94 | 33 | 57.6 | 16.29 | 2.50 | -10.74 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.02 | 5.02 | 0 | — | 5.98 | 1.33 | -6.60 | 1 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.48 | 2.75 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.65 | -1.35 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.89 | -3.11 | 77 | 48.1 | 4.55 | 0.91 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 11 | Hold SPY | benchmark | 95.89 | -4.11 | 0 | — | -6.71 | -1.73 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.10 | -4.73 | -6.05 | 2 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.93 | -7.07 | 205 | 32.7 | -5.55 | -7.28 | -5.97 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 52 | 25.0 | -8.10 | -1.06 | -22.19 | 43 |
| 15 | Copy: Congress Democrats (NANC) | copy | 91.83 | -8.17 | 0 | — | -10.84 | -2.26 | -16.29 | 1 |
| 16 | Agent (rotation) | meta | 91.27 | -8.73 | 325 | 32.9 | -1.88 | -0.42 | -8.52 | 232 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.35 | -4.68 | -17.31 | 2 |
| 19 | Trend pullback · 1h | trend | 86.88 | -13.12 | 129 | 22.5 | -5.14 | -4.03 | -7.16 | 22 |
| 20 | Opening range 30m | breakout | 85.57 | -14.43 | 577 | 35.0 | -3.51 | -1.05 | -10.11 | 501 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.14 | -5.07 | -15.74 | 59 |
| 23 | Daily: Bullish score | daily | 80.52 | -19.48 | 25 | 20.0 | -16.98 | -4.35 | -18.05 | 22 |
| 24 | Agent (aggressive) | meta | 79.10 | -20.90 | 145 | 38.6 | -5.74 | -1.57 | -11.99 | 94 |
| 25 | VWAP reversion · 1h | reversion | 76.61 | -23.39 | 211 | 39.8 | -22.18 | -3.92 | -25.26 | 153 |
| 26 | Max aggression: 5-day momentum | meta | 75.91 | -24.09 | 31 | 38.7 | -56.45 | -2.54 | -67.33 | 22 |
| 27 | Opening range 15m | breakout | 75.91 | -24.09 | 754 | 32.9 | -15.81 | -4.26 | -17.40 | 667 |
| 28 | Agent | meta | 74.95 | -25.05 | 317 | 37.5 | -21.07 | -4.49 | -23.45 | 215 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 73.19 | -26.81 | 3 | 0.0 | -19.84 | -2.23 | -30.16 | 1 |
| 30 | Connors RSI(2) · 1h | reversion | 72.95 | -27.05 | 276 | 39.5 | -16.76 | -6.78 | -18.01 | 72 |
| 31 | Volume breakout · 1h | breakout | 72.50 | -27.50 | 233 | 33.9 | -19.96 | -8.51 | -21.28 | 58 |
| 32 | Parabolic SAR · 1h | trend | 72.49 | -27.51 | 271 | 30.3 | -28.85 | -6.17 | -29.44 | 194 |
| 33 | Max aggression: 1-day momentum | meta | 70.89 | -29.11 | 40 | 27.5 | -56.30 | -3.44 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 70.52 | -29.48 | 324 | 21.3 | -38.57 | -6.73 | -39.04 | 308 |
| 35 | Keltner breakout · 1h | breakout | 69.50 | -30.50 | 177 | 24.9 | -29.05 | -6.55 | -29.35 | 143 |
| 36 | Ichimoku · 1h | trend | 69.35 | -30.65 | 140 | 15.0 | -27.30 | -6.68 | -27.45 | 96 |
| 37 | Donchian 55/20 · 1h | breakout | 68.64 | -31.36 | 115 | 13.0 | -33.03 | -8.12 | -33.15 | 79 |
| 38 | Daily: Momentum burst | daily | 67.52 | -32.48 | 36 | 16.7 | -34.16 | -4.57 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 65.97 | -34.02 | 259 | 21.6 | -37.39 | -6.38 | -37.77 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 64.85 | -35.15 | 255 | 25.1 | -32.56 | -8.04 | -34.19 | 195 |
| 41 | Stochastic reversion · 1h | reversion | 62.18 | -37.83 | 508 | 37.6 | -37.56 | -3.84 | -40.97 | 432 |
| 42 | MACD zero-line · 1h | trend | 61.88 | -38.12 | 237 | 21.9 | -32.10 | -7.41 | -32.63 | 190 |
| 43 | RSI momentum · 1h | momentum | 60.97 | -39.03 | 241 | 17.0 | -40.79 | -8.24 | -40.91 | 191 |
| 44 | Hold BTC | benchmark | 60.90 | -39.10 | 6 | 0.0 | -42.31 | -4.75 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 60.51 | -39.49 | 164 | 8.5 | -35.91 | -8.84 | -36.26 | 118 |
| 46 | Donchian 20/10 · 1h | breakout | 60.44 | -39.56 | 225 | 19.6 | -36.44 | -7.10 | -36.47 | 181 |
| 47 | Heikin-Ashi · 1h | trend | 59.13 | -40.87 | 687 | 25.2 | -43.73 | -7.58 | -44.79 | 606 |
| 48 | OBV trend · 1h | momentum | 58.37 | -41.63 | 407 | 19.4 | -40.94 | -9.51 | -41.33 | 206 |
| 49 | ROC + volume · 1h | momentum | 58.01 | -41.99 | 551 | 27.4 | -36.22 | -6.45 | -36.33 | 316 |
| 50 | Triple EMA stack · 1h | trend | 57.97 | -42.03 | 215 | 14.4 | -39.68 | -9.63 | -40.19 | 149 |
| 51 | EMA 9/21 cross · 1h | trend | 56.62 | -43.38 | 364 | 14.0 | -39.62 | -8.03 | -39.81 | 287 |
| 52 | MACD cross · 1h | trend | 55.46 | -44.54 | 583 | 22.5 | -50.52 | -7.96 | -55.55 | 496 |
| 53 | MFI reversion · 1h | reversion | 53.86 | -46.14 | 652 | 32.7 | -39.66 | -5.51 | -45.16 | 185 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.48 | -8.97 | -57.73 | 674 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.67 | -8.90 | -58.59 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.99 | -37.06 | -98.99 | 5379 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.64 | -30.30 | -83.67 | 1381 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.20 | -41.01 | -93.21 | 2330 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.71 | -26.20 | -90.74 | 1849 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.63 | -29.80 | -89.63 | 2177 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.06 | -25.52 | -86.06 | 1806 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -42.24 | -97.89 | 3339 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -41.96 | -95.92 | 3220 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.69 | -33.21 | -92.73 | 2169 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.72 | -28.06 | -78.72 | 1491 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -54.51 | -99.73 | 6241 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.71 | -31.98 | -92.73 | 2447 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.71 | -34.92 | -93.71 | 3011 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.29 | -99.78 | 5892 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.41 | -36.67 | -92.42 | 2137 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.37 | -18.74 | -50.38 | 653 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.54 | -22.60 | -81.57 | 1741 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.04 | -11.59 | -60.04 | 1140 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -47.12 | -96.78 | 3065 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.44 | -3.76 | -41.02 | 197 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.55 | -6.73 | -49.86 | 493 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -52.99 | -99.19 | 5082 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.51 | -21.61 | -70.51 | 1207 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.04 | -38.16 | -94.04 | 2635 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.13 | -4.20 | -47.98 | 260 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.73 | -4.49 | -42.79 | 441 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.57 | -28.38 | -82.59 | 1568 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -59.01 | -99.75 | 6380 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.73 | -29.11 | -92.77 | 2501 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.71 | -21.27 | -85.78 | 2030 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.71 | -28.63 | -91.76 | 2117 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -47.36 | -98.34 | 4007 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.35 | -41.46 | -90.35 | 2189 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.05 | -27.18 | -66.09 | 762 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.27 | -19.84 | -68.33 | 1096 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.11 | -16.61 | -86.31 | 1809 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -47.82 | -98.26 | 4382 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -89.59 | -99.91 | 7985 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.84 | -5.18 | -48.47 | 287 |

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

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 13:50:05.000146+00:00 -> 2026-12-10 14:00:05.000146+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
