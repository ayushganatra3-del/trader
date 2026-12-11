# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T02:20:05.000139+00:00 · 92385 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.45 (-25.55%)

Closed trades 329, win rate 38.3%, fees £8.34, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, NTZ 12%, BHVN 12%, TEAM 12%, SKYD 12%, CBIO 12%, LRN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-10)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 34.14 · VIX 26.23 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.9, PLTR 4.9, META 4.5, LABU 4.0, COIN 0.8, QQQ 0.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 2100 decisions in 420 calls, $0.0294 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T02:20 | 1 / 1 / 3 | cash |  |
| Breezy | 2026-12-11T02:20 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-11T02:20 | 2 / 3 / 0 | ETH-USD 57% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.63 | +7.37% | 13 |
| OBV trend | BITX | 1.93 | +2.95% | 4 |
| MACD zero-line | UPRO | 1.80 | +1.29% | 3 |
| Z-score reversion | SOXL | 1.76 | +11.00% | 6 |
| Squeeze breakout | AMD | 1.74 | +9.44% | 6 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.55 | 14.54 | 0 | — | 8.99 | 2.96 | -5.59 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.81 | -14.37 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.56 | 9.56 | 48 | 41.7 | 3.72 | 0.80 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 102.49 | 2.50 | 0 | — | -0.15 | 0.09 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.87 | 1.87 | 267 | 32.6 | 10.23 | 3.22 | -4.07 | 199 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 96.06 | -3.94 | 0 | — | -4.46 | -0.76 | -12.24 | 1 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.39 | -5.73 | 1 |
| 11 | Copy: Insider buying | copy | 94.64 | -5.36 | 77 | 48.1 | 1.15 | 0.36 | -13.09 | 71 |
| 12 | Hold SPY | benchmark | 93.77 | -6.22 | 0 | — | -9.62 | -2.36 | -11.43 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -6.67 | -7.70 | -7.06 | 44 |
| 14 | Agent (rotation) | meta | 91.01 | -8.99 | 326 | 33.1 | -2.63 | -0.63 | -8.79 | 250 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.39 | -24.11 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.66 | -10.34 | 0 | — | -13.55 | -2.76 | -16.07 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.30 | -11.58 | 20 |
| 18 | Trend pullback · 1h | trend | 87.64 | -12.36 | 130 | 22.3 | -5.88 | -5.62 | -7.44 | 20 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.35 | -16.43 | 1 |
| 20 | Opening range 30m | breakout | 86.90 | -13.10 | 578 | 35.1 | -1.68 | -0.38 | -10.11 | 487 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.94 | -15.90 | 60 |
| 23 | Daily: Bullish score | daily | 80.12 | -19.88 | 26 | 23.1 | -17.47 | -4.42 | -18.08 | 18 |
| 24 | Agent (aggressive) | meta | 79.92 | -20.08 | 150 | 40.0 | -5.62 | -1.52 | -11.99 | 95 |
| 25 | Opening range 15m | breakout | 76.92 | -23.08 | 756 | 32.9 | -13.53 | -3.53 | -17.13 | 649 |
| 26 | VWAP reversion · 1h | reversion | 75.11 | -24.89 | 217 | 39.6 | -23.92 | -4.16 | -24.93 | 158 |
| 27 | Agent | meta | 74.45 | -25.55 | 329 | 38.3 | -21.69 | -4.60 | -23.45 | 226 |
| 28 | Connors RSI(2) · 1h | reversion | 72.95 | -27.05 | 278 | 39.6 | -16.98 | -6.82 | -18.07 | 73 |
| 29 | Parabolic SAR · 1h | trend | 72.51 | -27.49 | 273 | 30.0 | -26.87 | -5.62 | -27.37 | 189 |
| 30 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -22.46 | -9.33 | -22.46 | 57 |
| 31 | Max aggression: 5-day momentum | meta | 71.16 | -28.84 | 32 | 37.5 | -58.90 | -2.78 | -67.33 | 22 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 70.54 | -29.46 | 3 | 0.0 | -22.27 | -2.54 | -29.13 | 1 |
| 33 | Keltner breakout · 1h | breakout | 69.22 | -30.78 | 178 | 24.7 | -30.42 | -6.92 | -30.72 | 143 |
| 34 | Donchian 55/20 · 1h | breakout | 68.97 | -31.03 | 116 | 13.8 | -30.96 | -7.61 | -31.48 | 76 |
| 35 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.59 | -27.51 | 94 |
| 36 | ADX DI cross · 1h | trend | 67.54 | -32.46 | 330 | 21.2 | -42.15 | -7.22 | -42.25 | 308 |
| 37 | Daily: Momentum burst | daily | 65.74 | -34.26 | 36 | 16.7 | -36.40 | -4.89 | -36.52 | 31 |
| 38 | Max aggression: 1-day momentum | meta | 65.03 | -34.97 | 41 | 26.8 | -61.13 | -3.84 | -62.43 | 35 |
| 39 | Supertrend · 1h | trend | 64.92 | -35.08 | 264 | 22.0 | -40.11 | -6.74 | -40.39 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 62.37 | -37.63 | 258 | 24.8 | -36.34 | -8.89 | -36.62 | 194 |
| 41 | RSI momentum · 1h | momentum | 61.58 | -38.42 | 243 | 16.9 | -40.52 | -8.10 | -41.16 | 185 |
| 42 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.81 | -7.53 | -32.81 | 189 |
| 43 | Donchian 20/10 · 1h | breakout | 60.87 | -39.13 | 227 | 19.4 | -37.96 | -7.33 | -38.93 | 179 |
| 44 | Stochastic reversion · 1h | reversion | 59.96 | -40.04 | 519 | 37.0 | -39.21 | -4.00 | -40.32 | 445 |
| 45 | Hold BTC | benchmark | 59.84 | -40.16 | 7 | 14.3 | -43.14 | -4.82 | -51.56 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 59.61 | -40.39 | 687 | 25.2 | -41.99 | -7.10 | -43.50 | 598 |
| 47 | EMA 20/50 cross · 1h | trend | 59.22 | -40.78 | 168 | 9.5 | -37.82 | -9.50 | -37.93 | 116 |
| 48 | OBV trend · 1h | momentum | 57.89 | -42.11 | 413 | 19.4 | -42.02 | -9.34 | -42.47 | 204 |
| 49 | ROC + volume · 1h | momentum | 57.36 | -42.64 | 557 | 27.1 | -39.94 | -7.02 | -40.51 | 315 |
| 50 | Triple EMA stack · 1h | trend | 57.12 | -42.88 | 216 | 14.4 | -40.67 | -9.30 | -40.67 | 150 |
| 51 | EMA 9/21 cross · 1h | trend | 56.39 | -43.61 | 367 | 13.9 | -40.31 | -8.08 | -40.52 | 288 |
| 52 | MACD cross · 1h | trend | 53.04 | -46.96 | 591 | 22.5 | -52.98 | -8.10 | -55.06 | 492 |
| 53 | MFI reversion · 1h | reversion | 52.33 | -47.67 | 655 | 32.5 | -40.08 | -5.58 | -43.41 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.32 | -9.58 | -60.58 | 674 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.35 | -9.19 | -57.79 | 582 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -36.72 | -99.01 | 5338 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.92 | -29.05 | -84.02 | 1378 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.29 | -39.91 | -93.33 | 2299 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.70 | -25.95 | -90.70 | 1845 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.72 | -29.89 | -89.72 | 2156 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.20 | -24.89 | -85.24 | 1757 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.92 | -41.68 | -97.92 | 3334 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.93 | -40.69 | -95.93 | 3182 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.43 | -31.68 | -92.57 | 2143 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.39 | -28.03 | -78.58 | 1477 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -51.44 | -99.75 | 6282 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.89 | -31.87 | -92.89 | 2432 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.52 | -33.63 | -93.56 | 2966 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -54.60 | -99.78 | 5886 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.58 | -36.52 | -92.58 | 2135 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.59 | -18.70 | -50.59 | 650 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.86 | -22.31 | -81.97 | 1739 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.23 | -10.95 | -58.69 | 1117 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.67 | -44.96 | -96.67 | 3032 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.10 | -3.90 | -37.99 | 195 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -48.87 | -7.19 | -50.83 | 494 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -51.42 | -99.22 | 5107 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.46 | -21.48 | -70.46 | 1196 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.26 | -36.90 | -94.26 | 2625 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.25 | -4.68 | -47.98 | 263 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.46 | -4.88 | -43.98 | 438 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.66 | -28.41 | -82.66 | 1560 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -55.98 | -99.76 | 6418 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.13 | -28.51 | -93.17 | 2520 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.53 | -21.18 | -86.57 | 2039 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.01 | -28.09 | -92.04 | 2139 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.40 | -45.22 | -98.40 | 4024 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.81 | -41.64 | -90.81 | 2216 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.86 | -26.49 | -65.86 | 749 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.87 | -19.66 | -68.20 | 1078 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.02 | -16.63 | -87.02 | 1858 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.33 | -44.12 | -98.33 | 4419 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -78.49 | -99.91 | 7918 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.83 | -5.15 | -45.09 | 290 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-11T02:00 | EMA 20/50 cross · 1h | sell | ETH-USD | 14.80 | -0.21 | exit signal |
| 2026-12-11T01:00 | VWAP reversion · 1h | sell | ETH-USD | 7.54 | -0.03 | exit signal |
| 2026-12-11T01:00 | VWAP reversion · 1h | sell | BTC-USD | 7.56 | -0.05 | exit signal |
| 2026-12-11T00:10 | Stochastic reversion · 1h | sell | XRP-USD | 4.74 | -0.12 | stop-loss |
| 2026-12-11T00:00 | Hold BTC | buy | BTC-USD | 59.84 | — | entry |
| 2026-12-11T00:00 | Stochastic reversion · 1h | buy | SOL-USD | 2.61 | — | entry signal |
| 2026-12-10T23:05 | VWAP reversion · 1h | sell | SOL-USD | 7.44 | -0.28 | stop-loss |
| 2026-12-10T23:00 | Hold BTC | sell | BTC-USD | 59.84 | 4.98 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-10T23:00 | Stochastic reversion · 1h | buy | DOGE-USD | 2.73 | — | entry signal |
| 2026-12-10T22:45 | Stochastic reversion · 1h | sell | SOL-USD | 2.83 | -0.08 | stop-loss |
| 2026-12-10T22:45 | Stochastic reversion · 1h | sell | DOGE-USD | 2.82 | -0.08 | stop-loss |
| 2026-12-10T22:00 | EMA 20/50 cross · 1h | sell | XRP-USD | 14.75 | -0.05 | exit signal |
| 2026-12-10T21:00 | Donchian 55/20 · 1h | sell | XRP-USD | 18.06 | 0.02 | exit signal |
| 2026-12-10T20:55 | Agent (rotation) | sell | SQQQ | 8.04 | 0.47 | selected signal exited |
| 2026-12-10T20:55 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | SQQQ | 109.56 | 3.26 | target is flat |
| 2026-12-10T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | SQQQ | 88.43 | 0.28 | target is flat |
| 2026-12-10T20:55 | Agent (aggressive) | sell | AMZN | 39.99 | 0.06 | selected signal exited |
| 2026-12-10T20:55 | Agent | sell | PLTR | 29.70 | -0.22 | selected signal exited |
| 2026-12-10T20:55 | Agent | sell | AMZN | 14.89 | 0.02 | selected signal exited |
| 2026-12-10T20:55 | MFI reversion · 1h | buy | MSTR | 13.14 | — | entry |
| 2026-12-10T20:55 | MFI reversion · 1h | buy | AMD | 13.14 | — | entry |
| 2026-12-10T20:55 | OBV trend · 1h | sell | META | 14.50 | 0.09 | target is flat |
| 2026-12-10T20:55 | Opening range 30m | sell | SQQQ | 22.72 | 1.33 | end-of-day flatten |
| 2026-12-10T20:55 | Opening range 15m | sell | SQQQ | 20.12 | 1.18 | end-of-day flatten |
| 2026-12-10T20:55 | Gap and go | sell | SQQQ | 26.64 | 1.56 | end-of-day flatten |
| 2026-12-10T20:35 | Agent | sell | LABU | 15.08 | 0.20 | selected signal exited |
| 2026-12-10T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | SQQQ | 88.15 | — | entry |
| 2026-12-10T20:30 | Agent (aggressive) | buy | AMZN | 39.93 | — | following Stochastic reversion |
| 2026-12-10T20:30 | Agent | buy | PLTR | 14.94 | — | rebalance up |
| 2026-12-10T20:30 | Agent | buy | AMZN | 14.87 | — | following Stochastic reversion |
| 2026-12-10T20:30 | MFI reversion · 1h | buy | NVDA | 13.15 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | SOXL | 7.49 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | MSTR | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | LABU | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | COIN | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | BITX | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | AMD | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | sell | SOL-USD | 11.32 | -0.21 | rebalance down |
| 2026-12-10T20:30 | VWAP reversion · 1h | sell | META | 11.41 | -0.01 | rebalance down |
| 2026-12-10T20:30 | VWAP reversion · 1h | sell | ETH-USD | 11.67 | 0.01 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 02:20:05.000139+00:00 -> 2026-12-11 02:30:05.000139+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
