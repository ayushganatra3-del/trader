# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-20T23:40:05.000103+00:00 · 106487 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.69 (-24.31%)

Closed trades 356, win rate 39.9%, fees £8.89, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-18 | FLG 12%, RBCAA 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, JUSH 12%, NMM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-18)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.53 · VIX 17.39 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.1, META 5.8, AMD 5.2, LABU 4.0, TECL 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 21135 decisions in 4227 calls, $0.2952 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-20T23:40 | 3 / 2 / 0 | cash |  |
| Breezy | 2026-12-20T23:40 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-20T23:40 | 3 / 2 / 0 | ETH-USD 66% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 3.15 | +15.63% | 8 |
| RSI(14) reversion | ETHU | 2.73 | +9.64% | 5 |
| RSI(14) reversion | BITX | 2.20 | +8.00% | 5 |
| EMA 9/21 cross | AMD | 1.99 | +8.96% | 4 |
| Opening range 15m | GOOGL | 1.93 | +3.26% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.62 | 18.62 | 0 | — | 8.32 | 2.66 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.89 | 2.07 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 0.97 | 0.34 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.85 | 4.00 | -4.07 | 224 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.65 | 2.65 | 0 | — | -1.70 | -0.22 | -10.18 | 1 |
| 6 | Three white soldiers · 1h | momentum | 102.60 | 2.60 | 36 | 27.8 | 7.13 | 1.78 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.34 | 2.34 | 86 | 45.3 | 7.88 | 1.34 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.95 | 0.95 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -5.27 | -1.08 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.24 | -3.76 | 383 | 36.0 | 2.95 | 0.81 | -9.49 | 232 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.63 | -0.23 | -7.45 | 54 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.40 | -5.60 | 0 | — | -7.07 | -1.25 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.64 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.48 | -10.11 | 517 |
| 20 | Squeeze breakout · 1h | breakout | 84.80 | -15.20 | 104 | 20.2 | -6.19 | -1.71 | -12.40 | 59 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.04 | -26.65 | 5 |
| 22 | Trend pullback · 1h | trend | 80.81 | -19.19 | 149 | 20.8 | -14.39 | -5.59 | -14.43 | 36 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -5.76 | -1.53 | -11.73 | 84 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.49 | -20.52 | 3 | 0.0 | -7.13 | -0.51 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.35 | -20.65 | 28 | 21.4 | -13.45 | -3.49 | -15.90 | 22 |
| 26 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.21 | -18.79 | 675 |
| 27 | Parabolic SAR · 1h | trend | 76.02 | -23.98 | 300 | 29.0 | -25.51 | -4.22 | -32.64 | 196 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.30 | -4.07 | -23.53 | 207 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.18 | -3.93 | -24.16 | 130 |
| 30 | Volume breakout · 1h | breakout | 73.31 | -26.69 | 256 | 35.5 | -13.03 | -5.32 | -16.91 | 63 |
| 31 | Keltner breakout · 1h | breakout | 72.12 | -27.88 | 195 | 25.1 | -21.73 | -4.45 | -29.36 | 152 |
| 32 | Connors RSI(2) · 1h | reversion | 70.30 | -29.70 | 306 | 39.5 | -15.19 | -7.30 | -15.76 | 87 |
| 33 | ADX DI cross · 1h | trend | 70.08 | -29.92 | 364 | 21.4 | -35.48 | -5.61 | -40.34 | 310 |
| 34 | Donchian 55/20 · 1h | breakout | 70.05 | -29.95 | 127 | 14.2 | -26.66 | -6.61 | -29.60 | 88 |
| 35 | Ichimoku · 1h | trend | 69.80 | -30.20 | 147 | 15.0 | -20.69 | -5.23 | -23.10 | 93 |
| 36 | Daily: Momentum burst | daily | 68.40 | -31.60 | 41 | 14.6 | -32.49 | -3.91 | -38.38 | 41 |
| 37 | Bollinger breakout · 1h | breakout | 67.81 | -32.19 | 277 | 26.0 | -27.16 | -5.15 | -35.17 | 200 |
| 38 | MACD zero-line · 1h | trend | 67.75 | -32.25 | 254 | 23.2 | -20.71 | -3.78 | -29.06 | 183 |
| 39 | Supertrend · 1h | trend | 66.90 | -33.10 | 284 | 23.2 | -31.28 | -4.92 | -36.37 | 210 |
| 40 | RSI momentum · 1h | momentum | 65.85 | -34.15 | 262 | 17.9 | -34.55 | -6.10 | -40.15 | 183 |
| 41 | Donchian 20/10 · 1h | breakout | 65.23 | -34.77 | 247 | 19.8 | -29.82 | -5.18 | -36.33 | 184 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -37.78 | -1.31 | -55.55 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 63.27 | -36.73 | 175 | 10.3 | -26.33 | -6.04 | -31.57 | 113 |
| 44 | Stochastic reversion · 1h | reversion | 61.97 | -38.03 | 601 | 38.3 | -35.16 | -3.46 | -40.75 | 439 |
| 45 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.06 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 60.88 | -39.12 | 759 | 25.4 | -36.07 | -5.23 | -42.08 | 615 |
| 47 | Hold BTC | benchmark | 59.52 | -40.48 | 7 | 14.3 | -43.46 | -4.79 | -51.56 | 1 |
| 48 | ROC + volume · 1h | momentum | 59.48 | -40.52 | 612 | 28.3 | -33.80 | -5.16 | -41.71 | 323 |
| 49 | Triple EMA stack · 1h | trend | 59.41 | -40.59 | 239 | 15.5 | -31.74 | -6.61 | -36.35 | 160 |
| 50 | EMA 9/21 cross · 1h | trend | 57.26 | -42.74 | 398 | 14.3 | -31.62 | -5.51 | -37.91 | 282 |
| 51 | OBV trend · 1h | momentum | 57.03 | -42.97 | 464 | 19.6 | -42.53 | -8.41 | -45.06 | 221 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.99 | -8.01 | -60.84 | 650 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.65 | -8.19 | -57.13 | 589 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -34.27 | -98.92 | 5431 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.57 | -24.69 | -82.98 | 1358 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.49 | -37.05 | -92.51 | 2285 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.12 | -24.16 | -89.23 | 1816 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.97 | -28.44 | -88.99 | 2157 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.07 | -22.09 | -83.18 | 1788 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.43 | -38.84 | -97.45 | 3297 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.90 | -40.95 | -95.90 | 3261 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.15 | -31.42 | -92.15 | 2180 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.17 | -27.44 | -78.36 | 1527 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -48.49 | -99.72 | 6142 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.50 | -6.74 | -54.55 | 494 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.51 | -28.76 | -91.55 | 2427 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.30 | -32.46 | -93.30 | 3004 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.69 | -99.77 | 5830 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.18 | -36.42 | -92.20 | 2110 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.70 | -21.06 | -52.74 | 648 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.41 | -25.30 | -84.47 | 1897 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.71 | -8.76 | -60.09 | 1141 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.39 | -45.94 | -96.39 | 3106 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.80 | -3.99 | -45.15 | 222 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.25 | -5.42 | -48.15 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.13 | -50.26 | -99.14 | 5005 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.92 | -20.70 | -69.95 | 1236 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.06 | -37.94 | -94.06 | 2660 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.26 | -3.79 | -41.29 | 423 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.70 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.58 | -29.61 | -82.94 | 1577 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -54.39 | -99.73 | 6278 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.31 | -27.53 | -92.38 | 2478 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.26 | -21.70 | -86.43 | 1959 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.84 | -26.28 | -91.02 | 2092 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -45.35 | -98.35 | 3989 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.61 | -41.09 | -90.62 | 2250 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.22 | -28.85 | -68.82 | 817 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.16 | -16.43 | -65.27 | 1102 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.46 | -16.27 | -86.72 | 1791 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.20 | -43.58 | -98.20 | 4316 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -99.47 | -99.91 | 7948 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.66 | -4.65 | -42.24 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.15 | -5.10 | -45.13 | 268 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-20T23:00 | Trend pullback · 1h | sell | ETH-USD | 20.17 | -0.41 | exit signal |
| 2026-12-20T23:00 | Supertrend · 1h | sell | SOL-USD | 1.25 | 0.03 | exit signal |
| 2026-12-20T22:50 | Stochastic reversion · 1h | sell | XRP-USD | 15.24 | -0.33 | stop-loss |
| 2026-12-20T22:35 | Trend pullback · 1h | sell | SOL-USD | 16.20 | -0.38 | stop-loss |
| 2026-12-20T22:35 | Triple EMA stack · 1h | sell | SOL-USD | 3.64 | -0.10 | stop-loss |
| 2026-12-20T22:35 | EMA 9/21 cross · 1h | sell | SOL-USD | 2.80 | -0.07 | stop-loss |
| 2026-12-20T22:00 | Connors RSI(2) · 1h | buy | XRP-USD | 10.66 | — | entry signal |
| 2026-12-20T22:00 | Connors RSI(2) · 1h | buy | SOL-USD | 14.13 | — | entry signal |
| 2026-12-20T22:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 14.13 | — | entry signal |
| 2026-12-20T22:00 | Connors RSI(2) · 1h | buy | BTC-USD | 14.13 | — | entry signal |
| 2026-12-20T22:00 | OBV trend · 1h | sell | XRP-USD | 3.52 | -0.05 | exit signal |
| 2026-12-20T22:00 | OBV trend · 1h | sell | SOL-USD | 3.80 | -0.04 | exit signal |
| 2026-12-20T22:00 | OBV trend · 1h | sell | BTC-USD | 4.03 | -0.06 | exit signal |
| 2026-12-20T22:00 | RSI momentum · 1h | sell | SOL-USD | 3.03 | -0.02 | exit signal |
| 2026-12-20T22:00 | ROC + volume · 1h | sell | SOL-USD | 2.93 | -0.04 | exit signal |
| 2026-12-20T22:00 | Trend pullback · 1h | sell | DOGE-USD | 20.25 | -0.35 | exit signal |
| 2026-12-20T22:00 | Trend pullback · 1h | sell | BTC-USD | 20.34 | -0.28 | exit signal |
| 2026-12-20T22:00 | ADX DI cross · 1h | sell | SOL-USD | 4.64 | -0.06 | exit signal |
| 2026-12-20T22:00 | ADX DI cross · 1h | sell | BTC-USD | 4.62 | -0.06 | exit signal |
| 2026-12-20T22:00 | Parabolic SAR · 1h | sell | SOL-USD | 9.36 | -0.14 | exit signal |
| 2026-12-20T22:00 | MACD zero-line · 1h | sell | BTC-USD | 3.71 | -0.06 | exit signal |
| 2026-12-20T22:00 | Triple EMA stack · 1h | sell | BTC-USD | 3.45 | -0.06 | exit signal |
| 2026-12-20T22:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 2.82 | -0.05 | exit signal |
| 2026-12-20T21:00 | OBV trend · 1h | sell | DOGE-USD | 1.68 | -0.03 | exit signal |
| 2026-12-20T21:00 | Trend pullback · 1h | buy | ETH-USD | 4.11 | — | rebalance up |
| 2026-12-20T21:00 | Trend pullback · 1h | buy | DOGE-USD | 12.46 | — | rebalance up |
| 2026-12-20T21:00 | Trend pullback · 1h | sell | XRP-USD | 20.42 | -0.19 | exit signal |
| 2026-12-20T21:00 | Heikin-Ashi · 1h | sell | BTC-USD | 5.02 | -0.06 | exit signal |
| 2026-12-20T21:00 | Triple EMA stack · 1h | sell | XRP-USD | 3.47 | -0.04 | exit signal |
| 2026-12-20T20:00 | Trend pullback · 1h | buy | DOGE-USD | 4.12 | — | rebalance up |
| 2026-12-20T20:00 | Trend pullback · 1h | sell | ETH-USD | 4.12 | -0.01 | rebalance down |
| 2026-12-20T20:00 | MACD zero-line · 1h | buy | BTC-USD | 3.77 | — | entry signal |
| 2026-12-20T20:00 | Triple EMA stack · 1h | buy | XRP-USD | 3.51 | — | entry signal |
| 2026-12-20T20:00 | Triple EMA stack · 1h | buy | BTC-USD | 3.51 | — | entry signal |
| 2026-12-20T20:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 2.87 | — | entry signal |
| 2026-12-20T19:00 | OBV trend · 1h | buy | DOGE-USD | 1.70 | — | entry signal |
| 2026-12-20T19:00 | Trend pullback · 1h | buy | DOGE-USD | 4.02 | — | entry signal |
| 2026-12-20T19:00 | Heikin-Ashi · 1h | buy | BTC-USD | 5.08 | — | entry signal |
| 2026-12-20T18:00 | OBV trend · 1h | buy | XRP-USD | 3.58 | — | entry signal |
| 2026-12-20T18:00 | OBV trend · 1h | buy | ETH-USD | 3.58 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-22 23:40:05.000103+00:00 -> 2026-12-20 23:50:05.000103+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
