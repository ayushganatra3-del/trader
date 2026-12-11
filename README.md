# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T07:19:05.000112+00:00 · 92679 ticks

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

Today: 6510 decisions in 1302 calls, $0.0910 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T07:19 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-11T07:19 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-11T07:19 | 2 / 3 / 0 | ETH-USD 56% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.63 | +7.37% | 13 |
| MACD zero-line | UPRO | 1.80 | +1.29% | 3 |
| Z-score reversion | SOXL | 1.77 | +11.00% | 6 |
| Squeeze breakout | AMD | 1.74 | +9.44% | 6 |
| Connors RSI(2) | SQQQ | 1.64 | +2.04% | 11 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.60 | 14.61 | 0 | — | 8.99 | 2.96 | -5.59 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.81 | -14.37 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.56 | 9.56 | 48 | 41.7 | 3.72 | 0.80 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 102.55 | 2.55 | 0 | — | -0.15 | 0.09 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.87 | 1.87 | 267 | 32.6 | 10.23 | 3.22 | -4.07 | 199 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 96.11 | -3.89 | 0 | — | -4.46 | -0.76 | -12.24 | 1 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.39 | -5.73 | 1 |
| 11 | Copy: Insider buying | copy | 94.68 | -5.32 | 77 | 48.1 | 1.15 | 0.36 | -13.09 | 71 |
| 12 | Hold SPY | benchmark | 93.82 | -6.18 | 0 | — | -9.62 | -2.36 | -11.43 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -6.77 | -7.76 | -7.17 | 44 |
| 14 | Agent (rotation) | meta | 91.02 | -8.98 | 326 | 33.1 | -2.63 | -0.63 | -8.79 | 250 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.39 | -24.11 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.70 | -10.30 | 0 | — | -13.55 | -2.76 | -16.07 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.30 | -11.58 | 20 |
| 18 | Trend pullback · 1h | trend | 87.66 | -12.34 | 130 | 22.3 | -5.88 | -5.62 | -7.44 | 20 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.35 | -16.43 | 1 |
| 20 | Opening range 30m | breakout | 86.90 | -13.10 | 578 | 35.1 | -1.68 | -0.38 | -10.11 | 487 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.94 | -15.90 | 60 |
| 23 | Daily: Bullish score | daily | 80.13 | -19.87 | 26 | 23.1 | -17.47 | -4.42 | -18.08 | 18 |
| 24 | Agent (aggressive) | meta | 79.92 | -20.08 | 150 | 40.0 | -5.17 | -1.38 | -11.99 | 96 |
| 25 | Opening range 15m | breakout | 76.92 | -23.08 | 756 | 32.9 | -13.31 | -3.47 | -17.13 | 648 |
| 26 | VWAP reversion · 1h | reversion | 75.13 | -24.86 | 217 | 39.6 | -23.92 | -4.16 | -24.93 | 158 |
| 27 | Agent | meta | 74.45 | -25.55 | 329 | 38.3 | -21.55 | -4.57 | -23.45 | 224 |
| 28 | Connors RSI(2) · 1h | reversion | 72.97 | -27.03 | 278 | 39.6 | -16.98 | -6.82 | -18.07 | 73 |
| 29 | Parabolic SAR · 1h | trend | 72.53 | -27.47 | 273 | 30.0 | -26.27 | -5.47 | -27.33 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -22.60 | -9.33 | -22.60 | 58 |
| 31 | Max aggression: 5-day momentum | meta | 71.16 | -28.84 | 32 | 37.5 | -58.90 | -2.78 | -67.33 | 22 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 70.58 | -29.42 | 3 | 0.0 | -22.26 | -2.53 | -29.13 | 1 |
| 33 | Keltner breakout · 1h | breakout | 69.23 | -30.77 | 178 | 24.7 | -30.20 | -6.88 | -30.51 | 142 |
| 34 | Donchian 55/20 · 1h | breakout | 68.98 | -31.02 | 116 | 13.8 | -30.96 | -7.61 | -31.48 | 76 |
| 35 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.59 | -27.51 | 94 |
| 36 | ADX DI cross · 1h | trend | 67.56 | -32.44 | 330 | 21.2 | -41.75 | -7.12 | -42.07 | 305 |
| 37 | Daily: Momentum burst | daily | 65.77 | -34.23 | 36 | 16.7 | -36.40 | -4.89 | -36.52 | 31 |
| 38 | Max aggression: 1-day momentum | meta | 65.03 | -34.97 | 41 | 26.8 | -61.13 | -3.84 | -62.43 | 35 |
| 39 | Supertrend · 1h | trend | 64.95 | -35.05 | 264 | 22.0 | -40.11 | -6.74 | -40.39 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 62.38 | -37.62 | 258 | 24.8 | -36.34 | -8.89 | -36.62 | 194 |
| 41 | RSI momentum · 1h | momentum | 61.59 | -38.41 | 243 | 16.9 | -39.72 | -7.91 | -40.37 | 182 |
| 42 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.30 | -32.03 | 186 |
| 43 | Donchian 20/10 · 1h | breakout | 60.88 | -39.12 | 227 | 19.4 | -37.89 | -7.32 | -38.87 | 179 |
| 44 | Stochastic reversion · 1h | reversion | 59.89 | -40.11 | 520 | 36.9 | -39.31 | -4.01 | -40.32 | 447 |
| 45 | Heikin-Ashi · 1h | trend | 59.61 | -40.39 | 687 | 25.2 | -41.74 | -7.03 | -43.29 | 596 |
| 46 | Hold BTC | benchmark | 59.53 | -40.47 | 7 | 14.3 | -43.64 | -4.91 | -51.56 | 1 |
| 47 | EMA 20/50 cross · 1h | trend | 59.24 | -40.76 | 168 | 9.5 | -37.83 | -9.51 | -37.93 | 116 |
| 48 | OBV trend · 1h | momentum | 57.90 | -42.10 | 413 | 19.4 | -41.52 | -9.16 | -41.79 | 201 |
| 49 | ROC + volume · 1h | momentum | 57.36 | -42.64 | 557 | 27.1 | -39.81 | -6.99 | -40.39 | 314 |
| 50 | Triple EMA stack · 1h | trend | 57.13 | -42.87 | 216 | 14.4 | -39.60 | -9.02 | -39.60 | 146 |
| 51 | EMA 9/21 cross · 1h | trend | 56.40 | -43.60 | 367 | 13.9 | -40.15 | -8.04 | -40.46 | 287 |
| 52 | MACD cross · 1h | trend | 53.08 | -46.92 | 591 | 22.5 | -53.31 | -8.20 | -54.73 | 487 |
| 53 | MFI reversion · 1h | reversion | 52.36 | -47.64 | 655 | 32.5 | -40.52 | -5.65 | -43.41 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.66 | -9.66 | -60.74 | 672 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.48 | -9.24 | -57.78 | 582 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.03 | -37.32 | -99.03 | 5349 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.91 | -29.25 | -83.91 | 1376 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.21 | -40.09 | -93.21 | 2291 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.78 | -26.11 | -90.78 | 1847 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.73 | -30.02 | -89.73 | 2155 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.95 | -24.40 | -84.99 | 1747 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -42.23 | -97.91 | 3331 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -40.86 | -95.92 | 3183 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.37 | -31.52 | -92.44 | 2136 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.34 | -27.97 | -78.47 | 1476 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -52.78 | -99.75 | 6287 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.86 | -31.93 | -92.86 | 2429 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.41 | -32.87 | -93.45 | 2954 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.16 | -99.78 | 5886 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.59 | -36.80 | -92.59 | 2135 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.14 | -18.40 | -50.14 | 648 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.91 | -22.44 | -82.02 | 1739 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.44 | -11.03 | -58.63 | 1120 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.62 | -45.06 | -96.62 | 3022 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.69 | -4.32 | -40.28 | 205 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -48.84 | -7.17 | -50.83 | 494 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -52.24 | -99.23 | 5109 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.44 | -21.50 | -70.44 | 1196 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.24 | -37.22 | -94.24 | 2623 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.15 | -4.83 | -43.60 | 436 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.40 | -4.71 | -47.98 | 263 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.56 | -28.41 | -82.56 | 1556 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -57.14 | -99.76 | 6417 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.10 | -28.37 | -93.14 | 2523 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.55 | -21.21 | -86.59 | 2039 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.02 | -28.28 | -92.06 | 2136 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.41 | -45.71 | -98.41 | 4028 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.83 | -41.88 | -90.83 | 2218 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.11 | -26.72 | -66.11 | 749 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.91 | -19.74 | -68.14 | 1078 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.95 | -16.57 | -86.96 | 1854 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.33 | -44.49 | -98.33 | 4418 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -82.58 | -99.92 | 7918 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.61 | -5.11 | -44.92 | 284 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-11T05:00 | Stochastic reversion · 1h | buy | BTC-USD | 2.61 | — | entry signal |
| 2026-12-11T04:00 | Stochastic reversion · 1h | buy | XRP-USD | 2.72 | — | entry signal |
| 2026-12-11T03:05 | Stochastic reversion · 1h | sell | BTC-USD | 2.82 | -0.09 | stop-loss |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 07:19:05.000112+00:00 -> 2026-12-11 07:29:05.000112+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
