# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T11:00:05.000169+00:00 · 90110 ticks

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

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 21.83 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.4, META 6.1, SQQQ 5.5, LABU 4.8, AAPL 4.6, AMZN 4.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 8535 decisions in 1707 calls, $0.1192 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T11:00 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-09T11:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-09T11:00 | 2 / 3 / 0 | ETH-USD 69% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.54 | +2.90% | 12 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Stochastic reversion | AMZN | 2.10 | +1.05% | 11 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |
| Stochastic reversion | LABU | 2.04 | +10.53% | 12 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 19.45 | 2.95 | -8.32 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.35 | 16.35 | 0 | — | 14.10 | 4.31 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.05 | 0.52 | -9.11 | 24 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.41 | 5.41 | 0 | — | 5.18 | 1.14 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.63 | 2.51 | -4.07 | 202 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.11 | -2.89 | 0 | — | -2.81 | -0.46 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.71 | -3.29 | 75 | 49.3 | 4.47 | 0.89 | -13.09 | 69 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 11 | Hold SPY | benchmark | 95.76 | -4.24 | 0 | — | -6.72 | -1.59 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.45 | -4.28 | -6.66 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.72 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -4.78 | -5.15 | -5.28 | 44 |
| 15 | Agent (rotation) | meta | 92.22 | -7.78 | 309 | 34.6 | -1.48 | -0.31 | -7.23 | 220 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.95 | -8.05 | 0 | — | -10.50 | -2.15 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.46 | -11.54 | 562 | 35.9 | -0.72 | 0.10 | -10.11 | 499 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.01 | -3.16 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.41 | -4.28 | -19.05 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.31 | -17.69 | 93 | 21.5 | -14.09 | -5.02 | -15.85 | 57 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.83 | -3.84 | -17.79 | 17 |
| 24 | Agent (aggressive) | meta | 78.65 | -21.35 | 142 | 38.0 | -9.01 | -2.33 | -12.95 | 92 |
| 25 | Opening range 15m | breakout | 78.03 | -21.97 | 739 | 33.4 | -13.54 | -3.33 | -17.29 | 667 |
| 26 | Max aggression: 5-day momentum | meta | 76.07 | -23.93 | 30 | 40.0 | -52.25 | -2.15 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.39 | -24.61 | 209 | 39.7 | -23.44 | -4.26 | -25.38 | 147 |
| 28 | Agent | meta | 75.10 | -24.90 | 306 | 37.6 | -22.03 | -4.70 | -23.50 | 213 |
| 29 | Volume breakout · 1h | breakout | 74.29 | -25.71 | 229 | 34.5 | -18.23 | -8.02 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 72.76 | -27.24 | 264 | 29.5 | -27.45 | -5.71 | -28.39 | 200 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 72.03 | -27.97 | 3 | 0.0 | -19.65 | -2.12 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.01 | -27.99 | 274 | 39.4 | -17.70 | -7.40 | -17.95 | 71 |
| 33 | ADX DI cross · 1h | trend | 71.31 | -28.69 | 312 | 21.8 | -36.68 | -6.26 | -37.94 | 288 |
| 34 | Keltner breakout · 1h | breakout | 71.19 | -28.81 | 170 | 25.3 | -28.51 | -6.47 | -28.80 | 141 |
| 35 | Ichimoku · 1h | trend | 70.93 | -29.07 | 134 | 15.7 | -26.63 | -6.62 | -26.67 | 103 |
| 36 | Donchian 55/20 · 1h | breakout | 70.12 | -29.88 | 112 | 13.4 | -32.36 | -7.86 | -32.80 | 81 |
| 37 | Max aggression: 1-day momentum | meta | 69.78 | -30.22 | 40 | 27.5 | -55.93 | -3.36 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.09 | -32.91 | 35 | 17.1 | -34.14 | -4.58 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.00 | -34.00 | 254 | 21.7 | -37.16 | -6.36 | -37.80 | 208 |
| 40 | Bollinger breakout · 1h | breakout | 65.23 | -34.77 | 246 | 25.6 | -32.65 | -8.05 | -33.58 | 191 |
| 41 | MACD zero-line · 1h | trend | 63.06 | -36.94 | 230 | 22.2 | -31.91 | -7.48 | -33.34 | 190 |
| 42 | RSI momentum · 1h | momentum | 62.95 | -37.05 | 232 | 17.7 | -39.18 | -7.83 | -39.53 | 186 |
| 43 | Donchian 20/10 · 1h | breakout | 62.08 | -37.92 | 217 | 19.8 | -36.26 | -7.09 | -37.11 | 182 |
| 44 | Hold BTC | benchmark | 61.53 | -38.47 | 6 | 0.0 | -41.18 | -4.78 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 61.29 | -38.71 | 160 | 8.8 | -35.34 | -9.85 | -36.13 | 118 |
| 46 | Heikin-Ashi · 1h | trend | 60.36 | -39.64 | 660 | 24.5 | -43.72 | -7.57 | -45.47 | 608 |
| 47 | OBV trend · 1h | momentum | 60.03 | -39.97 | 396 | 19.4 | -40.67 | -9.39 | -41.24 | 206 |
| 48 | Stochastic reversion · 1h | reversion | 60.03 | -39.97 | 500 | 36.8 | -41.38 | -4.47 | -42.82 | 431 |
| 49 | ROC + volume · 1h | momentum | 59.68 | -40.32 | 530 | 27.7 | -36.02 | -6.40 | -36.52 | 306 |
| 50 | Triple EMA stack · 1h | trend | 59.29 | -40.71 | 207 | 14.5 | -39.56 | -9.40 | -39.96 | 150 |
| 51 | EMA 9/21 cross · 1h | trend | 57.77 | -42.23 | 357 | 14.0 | -40.76 | -8.28 | -41.16 | 297 |
| 52 | MACD cross · 1h | trend | 53.84 | -46.16 | 572 | 22.2 | -52.23 | -8.45 | -56.11 | 501 |
| 53 | MFI reversion · 1h | reversion | 53.16 | -46.84 | 640 | 32.0 | -40.50 | -5.66 | -45.33 | 187 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.08 | -9.28 | -58.87 | 690 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.84 | -9.48 | -58.89 | 584 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -37.14 | -99.02 | 5357 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.86 | -29.00 | -83.13 | 1375 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.10 | -40.25 | -93.15 | 2326 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.73 | -26.24 | -90.86 | 1855 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.33 | -29.62 | -89.45 | 2182 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.83 | -24.76 | -85.93 | 1812 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -42.46 | -97.88 | 3338 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.90 | -41.41 | -95.94 | 3236 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.48 | -33.49 | -92.48 | 2165 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.92 | -28.44 | -78.94 | 1495 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -53.49 | -99.73 | 6218 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.44 | -31.84 | -92.49 | 2444 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.72 | -34.63 | -93.72 | 2988 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.45 | -99.78 | 5902 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.37 | -37.33 | -92.37 | 2149 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.59 | -18.02 | -50.20 | 653 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.29 | -22.52 | -80.74 | 1725 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.09 | -11.64 | -60.68 | 1151 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.73 | -47.33 | -96.73 | 3080 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.11 | -4.43 | -45.57 | 220 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.81 | -7.75 | -51.60 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -52.14 | -99.20 | 5071 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.74 | -21.09 | -69.93 | 1198 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.80 | -37.80 | -93.82 | 2625 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.09 | -4.83 | -47.73 | 262 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.73 | -5.10 | -44.60 | 444 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.08 | -28.48 | -82.32 | 1587 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -57.98 | -99.75 | 6398 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.67 | -28.71 | -92.70 | 2477 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.81 | -20.56 | -85.90 | 2042 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.91 | -27.49 | -91.96 | 2125 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -46.67 | -98.34 | 3988 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.05 | -41.00 | -90.23 | 2189 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.38 | -27.42 | -66.54 | 761 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.80 | -19.21 | -67.94 | 1095 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.63 | -16.60 | -86.30 | 1821 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.21 | -46.24 | -98.22 | 4376 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -88.76 | -99.91 | 8032 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.21 | -5.77 | -48.48 | 291 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T10:00 | Parabolic SAR · 1h | buy | XRP-USD | 4.92 | — | entry signal |
| 2026-12-09T09:00 | Stochastic reversion · 1h | sell | ETH-USD | 3.49 | 0.06 | exit signal |
| 2026-12-09T09:00 | Bollinger breakout · 1h | buy | BTC-USD | 13.05 | — | entry signal |
| 2026-12-09T09:00 | ROC + volume · 1h | buy | SOL-USD | 9.95 | — | entry signal |
| 2026-12-09T09:00 | MACD zero-line · 1h | buy | XRP-USD | 2.95 | — | entry signal |
| 2026-12-09T09:00 | MACD zero-line · 1h | buy | SOL-USD | 12.62 | — | entry signal |
| 2026-12-09T08:00 | Donchian 20/10 · 1h | buy | BTC-USD | 12.43 | — | entry signal |
| 2026-12-09T08:00 | OBV trend · 1h | buy | XRP-USD | 12.01 | — | entry signal |
| 2026-12-09T08:00 | OBV trend · 1h | sell | BTC-USD | 3.33 | 0.05 | rebalance down |
| 2026-12-09T08:00 | Parabolic SAR · 1h | buy | ETH-USD | 12.12 | — | entry signal |
| 2026-12-09T08:00 | Parabolic SAR · 1h | buy | DOGE-USD | 12.12 | — | entry signal |
| 2026-12-09T08:00 | Parabolic SAR · 1h | sell | BTC-USD | 6.41 | 0.08 | rebalance down |
| 2026-12-09T08:00 | Supertrend · 1h | buy | BTC-USD | 8.12 | — | entry signal |
| 2026-12-09T08:00 | MACD cross · 1h | buy | ETH-USD | 2.41 | — | entry signal |
| 2026-12-09T06:00 | Heikin-Ashi · 1h | buy | BTC-USD | 2.29 | — | entry signal |
| 2026-12-09T05:00 | MACD cross · 1h | buy | BTC-USD | 3.36 | — | entry signal |
| 2026-12-09T03:30 | OBV trend · 1h | buy | BTC-USD | 3.06 | — | rebalance up |
| 2026-12-09T03:30 | OBV trend · 1h | sell | DOGE-USD | 11.78 | -0.35 | stop-loss |
| 2026-12-09T03:00 | Donchian 20/10 · 1h | sell | SOL-USD | 15.16 | -0.52 | stop-loss |
| 2026-12-09T03:00 | OBV trend · 1h | sell | XRP-USD | 5.75 | -0.07 | exit signal |
| 2026-12-09T03:00 | Ichimoku · 1h | sell | XRP-USD | 17.52 | -0.29 | exit signal |
| 2026-12-09T03:00 | Parabolic SAR · 1h | buy | BTC-USD | 7.85 | — | rebalance up |
| 2026-12-09T03:00 | Parabolic SAR · 1h | sell | XRP-USD | 10.21 | -0.26 | exit signal |
| 2026-12-09T03:00 | Parabolic SAR · 1h | sell | SOL-USD | 10.14 | -0.35 | stop-loss |
| 2026-12-09T03:00 | Parabolic SAR · 1h | sell | DOGE-USD | 10.23 | -0.26 | exit signal |
| 2026-12-09T03:00 | MACD cross · 1h | sell | SOL-USD | 2.62 | -0.08 | exit signal |
| 2026-12-09T03:00 | MACD cross · 1h | sell | BTC-USD | 2.95 | -0.04 | exit signal |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 11:00:05.000169+00:00 -> 2026-12-09 11:10:05.000169+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
