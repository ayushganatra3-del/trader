# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T21:30:05.000137+00:00 · 90679 ticks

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
| Copy: Insider buying | 2026-12-09 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-09)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 21.19 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.7, LABU 5.2, AAPL 4.4, SQQQ 4.2, META 4.1, AMZN 3.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 43215 decisions in 3413 calls, $0.5315 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T21:30 | 3 / 2 / 0 | cash |  |
| Breezy | 2026-12-09T21:30 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-09T21:30 | 5 / 0 / 0 | ETH-USD 62% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 114.94 | 14.94 | 33 | 57.6 | 16.29 | 2.50 | -10.74 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 114.92 | 14.92 | 0 | — | 10.97 | 3.66 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.67 | 4.67 | 0 | — | 5.98 | 1.65 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.48 | 2.75 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.94 | -2.06 | 0 | — | -1.54 | -0.18 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.65 | -3.35 | 77 | 48.1 | 4.59 | 0.91 | -13.09 | 71 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 11 | Hold SPY | benchmark | 95.57 | -4.43 | 0 | — | -6.71 | -1.67 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.10 | -4.82 | -6.05 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.93 | -7.07 | 205 | 32.7 | -6.26 | -7.24 | -6.66 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 52 | 25.0 | -8.10 | -1.02 | -22.19 | 43 |
| 15 | Agent (rotation) | meta | 91.19 | -8.81 | 325 | 32.9 | -2.27 | -0.53 | -8.52 | 233 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.57 | -9.43 | 0 | — | -11.77 | -2.44 | -16.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.35 | -4.77 | -17.31 | 1 |
| 19 | Trend pullback · 1h | trend | 86.73 | -13.27 | 129 | 22.5 | -5.14 | -4.03 | -7.16 | 22 |
| 20 | Opening range 30m | breakout | 85.57 | -14.43 | 577 | 35.0 | -3.51 | -0.91 | -10.11 | 501 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.64 | -5.26 | -16.25 | 62 |
| 23 | Daily: Bullish score | daily | 80.38 | -19.62 | 25 | 20.0 | -17.00 | -4.32 | -18.05 | 19 |
| 24 | Agent (aggressive) | meta | 79.10 | -20.90 | 145 | 38.6 | -5.74 | -1.57 | -11.99 | 94 |
| 25 | VWAP reversion · 1h | reversion | 76.98 | -23.02 | 210 | 40.0 | -21.65 | -3.81 | -25.26 | 149 |
| 26 | Opening range 15m | breakout | 75.91 | -24.09 | 754 | 32.9 | -15.60 | -4.05 | -17.40 | 666 |
| 27 | Max aggression: 5-day momentum | meta | 75.66 | -24.34 | 31 | 38.7 | -52.82 | -2.22 | -67.33 | 22 |
| 28 | Agent | meta | 74.95 | -25.05 | 317 | 37.5 | -20.98 | -4.47 | -23.45 | 216 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.93 | -27.07 | 3 | 0.0 | -19.85 | -2.26 | -30.16 | 1 |
| 30 | Connors RSI(2) · 1h | reversion | 72.82 | -27.18 | 276 | 39.5 | -16.76 | -6.78 | -18.01 | 72 |
| 31 | Volume breakout · 1h | breakout | 72.38 | -27.62 | 233 | 33.9 | -19.96 | -8.51 | -21.28 | 58 |
| 32 | Parabolic SAR · 1h | trend | 72.37 | -27.63 | 271 | 30.3 | -28.82 | -6.19 | -29.88 | 196 |
| 33 | Max aggression: 1-day momentum | meta | 70.57 | -29.43 | 40 | 27.5 | -56.36 | -3.44 | -63.11 | 35 |
| 34 | ADX DI cross · 1h | trend | 70.43 | -29.57 | 323 | 21.4 | -38.01 | -6.60 | -38.58 | 306 |
| 35 | Ichimoku · 1h | trend | 70.35 | -29.66 | 138 | 15.2 | -27.25 | -6.68 | -27.91 | 98 |
| 36 | Donchian 55/20 · 1h | breakout | 69.50 | -30.50 | 114 | 13.2 | -32.92 | -8.10 | -33.48 | 82 |
| 37 | Keltner breakout · 1h | breakout | 69.45 | -30.55 | 177 | 24.9 | -29.12 | -6.58 | -29.42 | 143 |
| 38 | Daily: Momentum burst | daily | 67.46 | -32.54 | 36 | 16.7 | -34.18 | -4.58 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.39 | -33.61 | 255 | 21.6 | -36.66 | -6.23 | -37.77 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 64.66 | -35.34 | 255 | 25.1 | -32.70 | -8.09 | -34.19 | 196 |
| 41 | Hold BTC | benchmark | 63.38 | -36.62 | 6 | 0.0 | -38.92 | -4.33 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.55 | -37.45 | 234 | 21.8 | -31.48 | -7.25 | -32.82 | 191 |
| 43 | RSI momentum · 1h | momentum | 62.04 | -37.96 | 237 | 17.3 | -39.59 | -7.95 | -40.21 | 191 |
| 44 | Stochastic reversion · 1h | reversion | 61.96 | -38.03 | 508 | 37.6 | -37.20 | -3.79 | -41.10 | 430 |
| 45 | EMA 20/50 cross · 1h | trend | 61.43 | -38.57 | 162 | 8.6 | -34.71 | -8.56 | -35.81 | 118 |
| 46 | Donchian 20/10 · 1h | breakout | 61.32 | -38.68 | 221 | 19.5 | -35.54 | -6.89 | -36.38 | 183 |
| 47 | OBV trend · 1h | momentum | 59.98 | -40.02 | 400 | 19.2 | -39.30 | -9.26 | -40.26 | 206 |
| 48 | Heikin-Ashi · 1h | trend | 59.68 | -40.32 | 685 | 25.3 | -43.20 | -7.45 | -44.94 | 606 |
| 49 | Triple EMA stack · 1h | trend | 59.28 | -40.72 | 210 | 14.3 | -38.14 | -9.34 | -39.13 | 151 |
| 50 | ROC + volume · 1h | momentum | 58.38 | -41.62 | 546 | 27.7 | -35.67 | -6.33 | -36.39 | 315 |
| 51 | EMA 9/21 cross · 1h | trend | 57.31 | -42.69 | 359 | 13.9 | -39.21 | -7.91 | -40.29 | 292 |
| 52 | MACD cross · 1h | trend | 55.47 | -44.53 | 579 | 22.1 | -50.48 | -7.96 | -55.55 | 498 |
| 53 | MFI reversion · 1h | reversion | 53.82 | -46.18 | 652 | 32.7 | -41.33 | -5.90 | -45.16 | 185 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.93 | -8.77 | -57.78 | 675 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.22 | -8.77 | -58.69 | 585 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.02 | -37.68 | -99.03 | 5379 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.39 | -30.09 | -83.40 | 1376 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.27 | -41.38 | -93.27 | 2337 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.74 | -26.32 | -90.90 | 1855 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.84 | -30.08 | -89.85 | 2187 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.12 | -25.12 | -86.13 | 1812 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -42.81 | -97.91 | 3348 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.07 | -42.59 | -96.07 | 3220 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.53 | -33.12 | -92.53 | 2161 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.21 | -28.78 | -79.21 | 1504 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -54.67 | -99.73 | 6231 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.77 | -32.36 | -92.77 | 2454 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.66 | -34.15 | -93.68 | 3014 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.62 | -99.78 | 5903 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.48 | -37.35 | -92.49 | 2142 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.33 | -18.66 | -50.33 | 657 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.38 | -22.53 | -81.38 | 1726 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.96 | -11.61 | -60.21 | 1146 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.80 | -48.03 | -96.80 | 3070 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.74 | -3.66 | -43.25 | 203 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.10 | -6.63 | -49.86 | 489 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -54.19 | -99.20 | 5090 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.04 | -21.43 | -70.05 | 1203 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.99 | -38.36 | -93.99 | 2635 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.15 | -4.21 | -47.98 | 260 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.84 | -4.51 | -42.83 | 439 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.92 | -28.98 | -82.92 | 1579 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -59.93 | -99.75 | 6389 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.64 | -28.99 | -92.71 | 2495 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.50 | -21.02 | -85.61 | 2025 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.73 | -29.03 | -91.83 | 2111 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.30 | -47.01 | -98.32 | 4000 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.58 | -42.31 | -90.58 | 2204 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.39 | -27.43 | -66.41 | 770 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.95 | -19.69 | -68.07 | 1097 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.65 | -16.29 | -86.30 | 1792 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.20 | -47.45 | -98.22 | 4374 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -92.43 | -99.91 | 8000 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.86 | -5.18 | -48.47 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T21:00 | MACD cross · 1h | sell | DOGE-USD | 2.37 | -0.05 | exit signal |
| 2026-12-09T20:55 | Agent | sell | AMZN | 15.09 | 0.07 | selected signal exited |
| 2026-12-09T20:55 | Opening range 15m | sell | PLTR | 19.10 | 0.13 | end-of-day flatten |
| 2026-12-09T20:35 | Agent | sell | LABU | 14.92 | -0.07 | selected signal exited |
| 2026-12-09T20:30 | VWAP reversion · 1h | buy | MSFT | 19.11 | — | entry signal |
| 2026-12-09T20:30 | VWAP reversion · 1h | buy | META | 19.11 | — | entry signal |
| 2026-12-09T20:30 | VWAP reversion · 1h | buy | AAPL | 19.11 | — | entry signal |
| 2026-12-09T20:30 | OBV trend · 1h | buy | SQQQ | 7.07 | — | entry signal |
| 2026-12-09T20:30 | OBV trend · 1h | buy | COIN | 8.52 | — | entry signal |
| 2026-12-09T20:30 | OBV trend · 1h | sell | XRP-USD | 3.44 | -0.02 | rebalance down |
| 2026-12-09T20:30 | OBV trend · 1h | sell | PLTR | 3.34 | -0.01 | rebalance down |
| 2026-12-09T20:30 | OBV trend · 1h | sell | ETH-USD | 3.41 | -0.03 | rebalance down |
| 2026-12-09T20:30 | OBV trend · 1h | sell | BTC-USD | 3.43 | 0.08 | rebalance down |
| 2026-12-09T20:30 | ROC + volume · 1h | buy | SQQQ | 5.28 | — | entry signal |
| 2026-12-09T20:30 | ROC + volume · 1h | sell | TQQQ | 3.14 | -0.13 | exit signal |
| 2026-12-09T20:30 | ROC + volume · 1h | sell | TECL | 3.18 | -0.15 | exit signal |
| 2026-12-09T20:30 | ROC + volume · 1h | sell | QQQ | 3.26 | -0.06 | exit signal |
| 2026-12-09T20:30 | Heikin-Ashi · 1h | sell | PLTR | 14.83 | -0.02 | exit signal |
| 2026-12-09T20:30 | Parabolic SAR · 1h | sell | AMZN | 18.07 | -0.26 | exit signal |
| 2026-12-09T20:30 | Triple EMA stack · 1h | buy | XRP-USD | 4.22 | — | rebalance up |
| 2026-12-09T20:30 | Triple EMA stack · 1h | buy | PLTR | 3.11 | — | rebalance up |
| 2026-12-09T20:30 | Triple EMA stack · 1h | buy | ETH-USD | 3.21 | — | rebalance up |
| 2026-12-09T20:30 | Triple EMA stack · 1h | buy | DOGE-USD | 3.38 | — | rebalance up |
| 2026-12-09T20:30 | Triple EMA stack · 1h | sell | META | 6.44 | -0.09 | exit signal |
| 2026-12-09T20:30 | EMA 20/50 cross · 1h | buy | COIN | 7.59 | — | entry signal |
| 2026-12-09T20:30 | EMA 9/21 cross · 1h | sell | AMZN | 5.11 | -0.11 | exit signal |
| 2026-12-09T20:25 | RSI momentum · 1h | buy | PLTR | 2.89 | — | rebalance up |
| 2026-12-09T20:20 | Agent (aggressive) | sell | NVDA | 39.33 | -0.44 | selected signal exited |
| 2026-12-09T20:20 | Agent | buy | LABU | 14.99 | — | following Connors RSI(2), Stochastic reversion |
| 2026-12-09T20:20 | Agent | sell | NVDA | 14.86 | -0.17 | selected signal exited |
| 2026-12-09T20:00 | Volume breakout · 1h | sell | BTC-USD | 14.56 | -0.26 | exit signal |
| 2026-12-09T20:00 | OBV trend · 1h | buy | XRP-USD | 4.51 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | buy | PLTR | 4.30 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | buy | ETH-USD | 4.47 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | buy | BTC-USD | 4.45 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | sell | DOGE-USD | 7.41 | -0.12 | exit signal |
| 2026-12-09T20:00 | ROC + volume · 1h | buy | XRP-USD | 4.52 | — | entry signal |
| 2026-12-09T20:00 | ROC + volume · 1h | buy | SOL-USD | 4.52 | — | entry signal |
| 2026-12-09T20:00 | ROC + volume · 1h | buy | ETH-USD | 4.52 | — | entry signal |
| 2026-12-09T20:00 | Heikin-Ashi · 1h | sell | BTC-USD | 14.99 | 0.01 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 21:30:05.000137+00:00 -> 2026-12-09 21:40:05.000137+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
