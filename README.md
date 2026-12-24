# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T22:15:05.000112+00:00 · 112092 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.58 (-23.42%)

Closed trades 373, win rate 40.5%, fees £9.17, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, PRLD 12%, HOOD 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: <urlopen error timed out> |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-24)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 20.14 · VIX 14.82 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.3, PLTR 6.0, SPY 5.8, QQQ 5.6, META 5.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 35484 decisions in 3951 calls, $0.4512 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T22:15 | 2 / 3 / 0 | ETH-USD 17% |  |
| Breezy | 2026-12-24T22:15 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-24T22:15 | 4 / 1 / 0 | ETH-USD 77% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.82 | +18.38% | 14 |
| CCI reversion | AMZN | 2.71 | +2.19% | 10 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.80 | 20.80 | 0 | — | 8.61 | 2.77 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 1.19 | 0.37 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.95 | 3.95 | 315 | 36.5 | 13.76 | 3.89 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.62 | 3.62 | 91 | 45.1 | 19.81 | 2.68 | -12.34 | 70 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.85 | -0.40 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.10 | 2.10 | 0 | — | 0.74 | 0.29 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.30 | 0.30 | 39 | 28.2 | 4.60 | 1.19 | -3.82 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.63 | -0.36 | 0 | — | -2.75 | -0.48 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.86 | -3.14 | 250 | 35.6 | -4.53 | -3.69 | -7.14 | 39 |
| 13 | Agent (rotation) | meta | 96.58 | -3.42 | 405 | 37.0 | -1.19 | -0.21 | -8.90 | 244 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.46 | -4.54 | 0 | — | -5.67 | -0.98 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.05 | -4.95 | 62 | 27.4 | -8.83 | -1.05 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.75 | -13.25 | 114 | 27.2 | -3.98 | -1.01 | -12.40 | 63 |
| 20 | Opening range 30m | breakout | 84.52 | -15.48 | 683 | 36.3 | -6.57 | -1.82 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.23 | -18.77 | 176 | 42.0 | -3.06 | -0.87 | -8.49 | 86 |
| 23 | Daily: Bullish score | daily | 80.65 | -19.35 | 28 | 21.4 | -9.66 | -2.46 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 80.45 | -19.55 | 158 | 22.2 | -11.87 | -4.43 | -14.18 | 46 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.78 | -20.22 | 3 | 0.0 | -5.71 | -0.41 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 373 | 40.5 | -17.50 | -3.66 | -21.88 | 205 |
| 27 | Parabolic SAR · 1h | trend | 76.26 | -23.74 | 310 | 30.0 | -26.42 | -4.39 | -33.51 | 208 |
| 28 | Opening range 15m | breakout | 73.57 | -26.43 | 887 | 34.0 | -15.72 | -4.19 | -18.78 | 655 |
| 29 | VWAP reversion · 1h | reversion | 73.00 | -27.00 | 247 | 40.5 | -21.41 | -3.77 | -22.82 | 125 |
| 30 | Keltner breakout · 1h | breakout | 71.64 | -28.36 | 216 | 29.6 | -27.15 | -5.81 | -31.43 | 167 |
| 31 | Volume breakout · 1h | breakout | 70.98 | -29.02 | 284 | 34.5 | -17.40 | -6.80 | -17.40 | 69 |
| 32 | ADX DI cross · 1h | trend | 70.84 | -29.16 | 372 | 21.8 | -30.60 | -4.73 | -36.61 | 298 |
| 33 | Bollinger breakout · 1h | breakout | 69.92 | -30.08 | 301 | 29.9 | -22.71 | -4.33 | -32.17 | 205 |
| 34 | Connors RSI(2) · 1h | reversion | 69.63 | -30.37 | 334 | 40.4 | -14.17 | -6.75 | -15.43 | 100 |
| 35 | Ichimoku · 1h | trend | 69.57 | -30.43 | 152 | 15.8 | -21.11 | -4.89 | -23.96 | 105 |
| 36 | Daily: Momentum burst | daily | 69.19 | -30.81 | 51 | 31.4 | -30.09 | -3.64 | -37.58 | 34 |
| 37 | Donchian 55/20 · 1h | breakout | 68.01 | -32.00 | 134 | 13.4 | -25.55 | -6.20 | -27.56 | 95 |
| 38 | Supertrend · 1h | trend | 66.76 | -33.24 | 300 | 24.7 | -26.69 | -4.17 | -33.24 | 206 |
| 39 | Max aggression: 1-day momentum | meta | 66.62 | -33.38 | 49 | 30.6 | -19.03 | -0.25 | -55.29 | 35 |
| 40 | RSI momentum · 1h | momentum | 66.21 | -33.79 | 270 | 18.9 | -27.40 | -4.84 | -34.57 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.10 | -34.90 | 262 | 23.3 | -25.37 | -4.73 | -32.18 | 186 |
| 42 | MACD zero-line · 1h | trend | 64.96 | -35.04 | 276 | 27.2 | -24.59 | -4.85 | -28.61 | 175 |
| 43 | Max aggression: 5-day momentum | meta | 63.86 | -36.14 | 38 | 34.2 | -51.96 | -1.73 | -67.08 | 24 |
| 44 | Stochastic reversion · 1h | reversion | 63.22 | -36.78 | 633 | 39.7 | -31.50 | -2.93 | -39.24 | 432 |
| 45 | Hold BTC | benchmark | 62.66 | -37.34 | 7 | 14.3 | -39.77 | -4.01 | -49.74 | 1 |
| 46 | EMA 20/50 cross · 1h | trend | 61.87 | -38.13 | 185 | 10.8 | -24.18 | -4.94 | -28.41 | 118 |
| 47 | Heikin-Ashi · 1h | trend | 61.25 | -38.75 | 795 | 26.2 | -35.61 | -5.31 | -40.18 | 604 |
| 48 | ROC + volume · 1h | momentum | 60.94 | -39.06 | 650 | 30.0 | -30.58 | -4.61 | -39.73 | 336 |
| 49 | Triple EMA stack · 1h | trend | 58.52 | -41.48 | 251 | 15.1 | -27.65 | -5.43 | -31.43 | 166 |
| 50 | EMA 9/21 cross · 1h | trend | 57.66 | -42.34 | 407 | 15.2 | -27.97 | -4.69 | -34.85 | 278 |
| 51 | OBV trend · 1h | momentum | 55.88 | -44.12 | 482 | 20.5 | -38.76 | -8.00 | -40.70 | 228 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.62 | -7.96 | -60.24 | 626 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.20 | -8.23 | -56.62 | 589 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.85 | -33.84 | -98.86 | 5387 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.18 | -24.99 | -83.46 | 1338 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -91.94 | -36.55 | -91.94 | 2247 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.65 | -23.41 | -88.81 | 1803 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.39 | -27.12 | -88.40 | 2152 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.88 | -22.66 | -82.90 | 1771 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.22 | -36.99 | -97.23 | 3222 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.63 | -38.76 | -95.63 | 3261 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.67 | -31.16 | -91.67 | 2257 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.38 | -26.88 | -77.38 | 1488 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.70 | -50.13 | -99.70 | 6005 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.39 | -6.14 | -53.28 | 491 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.40 | -26.69 | -90.43 | 2390 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.54 | -33.72 | -93.54 | 2989 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.72 | -53.05 | -99.73 | 5720 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.45 | -32.79 | -91.48 | 2079 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.05 | -23.46 | -54.05 | 670 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.93 | -24.25 | -84.07 | 1931 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.74 | -9.47 | -60.45 | 1133 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.98 | -43.38 | -95.98 | 3090 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.50 | -3.50 | -38.59 | 226 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.44 | -5.35 | -48.34 | 474 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.14 | -50.98 | -99.14 | 4885 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.65 | -18.74 | -67.81 | 1246 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.13 | -33.91 | -93.15 | 2647 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.03 | -3.68 | -40.87 | 409 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.64 | -3.80 | -42.55 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.44 | -26.80 | -81.51 | 1606 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -55.35 | -99.72 | 6156 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.35 | -27.81 | -92.41 | 2385 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.17 | -22.28 | -86.19 | 1901 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.47 | -28.20 | -91.49 | 2076 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -46.05 | -98.34 | 3896 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.51 | -40.05 | -90.54 | 2248 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.81 | -23.27 | -65.28 | 831 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.48 | -15.66 | -63.75 | 1091 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.35 | -16.47 | -86.48 | 1793 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.22 | -44.49 | -98.22 | 4239 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -100.60 | -99.90 | 7833 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -30.06 | -3.85 | -41.91 | 182 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.04 | -5.11 | -46.10 | 246 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-24T22:00 | Connors RSI(2) · 1h | buy | XRP-USD | 6.90 | — | rebalance up |
| 2026-12-24T22:00 | Connors RSI(2) · 1h | buy | BTC-USD | 3.53 | — | rebalance up |
| 2026-12-24T22:00 | Connors RSI(2) · 1h | sell | SOL-USD | 13.86 | -0.03 | exit signal |
| 2026-12-24T21:00 | Stochastic reversion · 1h | buy | DOGE-USD | 15.78 | — | entry signal |
| 2026-12-24T21:00 | VWAP reversion · 1h | buy | DOGE-USD | 18.22 | — | entry signal |
| 2026-12-24T20:20 | Connors RSI(2) · 1h | buy | XRP-USD | 3.44 | — | rebalance up |
| 2026-12-24T20:20 | Connors RSI(2) · 1h | sell | ETH-USD | 3.44 | -0.04 | rebalance down |
| 2026-12-24T20:05 | Connors RSI(2) · 1h | buy | XRP-USD | 3.43 | — | rebalance up |
| 2026-12-24T20:05 | Connors RSI(2) · 1h | sell | SOL-USD | 3.43 | -0.04 | rebalance down |
| 2026-12-24T20:05 | Donchian 55/20 · 1h | sell | XRP-USD | 6.66 | -0.17 | stop-loss |
| 2026-12-24T20:00 | Connors RSI(2) · 1h | buy | XRP-USD | 3.58 | — | entry signal |
| 2026-12-24T20:00 | Connors RSI(2) · 1h | buy | BTC-USD | 13.79 | — | entry signal |
| 2026-12-24T20:00 | Donchian 20/10 · 1h | sell | SOL-USD | 3.00 | -0.12 | exit signal |
| 2026-12-24T20:00 | Supertrend · 1h | sell | ETH-USD | 3.80 | -0.08 | exit signal |
| 2026-12-24T20:00 | Supertrend · 1h | sell | DOGE-USD | 3.55 | -0.11 | exit signal |
| 2026-12-24T19:00 | Connors RSI(2) · 1h | buy | SOL-USD | 17.37 | — | entry signal |
| 2026-12-24T19:00 | Connors RSI(2) · 1h | buy | ETH-USD | 17.37 | — | entry signal |
| 2026-12-24T19:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 17.37 | — | entry signal |
| 2026-12-24T19:00 | Volume breakout · 1h | sell | XRP-USD | 6.42 | -0.11 | exit signal |
| 2026-12-24T19:00 | Volume breakout · 1h | sell | BTC-USD | 6.36 | -0.09 | exit signal |
| 2026-12-24T19:00 | Donchian 20/10 · 1h | sell | ETH-USD | 3.01 | -0.11 | exit signal |
| 2026-12-24T19:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 3.01 | -0.11 | exit signal |
| 2026-12-24T19:00 | ROC + volume · 1h | buy | XRP-USD | 2.77 | — | entry signal |
| 2026-12-24T19:00 | ROC + volume · 1h | buy | BTC-USD | 2.77 | — | entry signal |
| 2026-12-24T19:00 | Heikin-Ashi · 1h | sell | BTC-USD | 2.62 | 0.00 | exit signal |
| 2026-12-24T19:00 | Ichimoku · 1h | sell | ETH-USD | 5.69 | -0.10 | exit signal |
| 2026-12-24T19:00 | Ichimoku · 1h | sell | DOGE-USD | 5.71 | -0.08 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | XRP-USD | 4.76 | 0.03 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | SOL-USD | 4.71 | -0.04 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | DOGE-USD | 4.69 | -0.07 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | BTC-USD | 4.76 | 0.01 | exit signal |
| 2026-12-24T18:55 | Volume breakout · 1h | sell | SOL-USD | 6.35 | -0.18 | stop-loss |
| 2026-12-24T18:45 | ROC + volume · 1h | sell | XRP-USD | 2.50 | 0.01 | stop-loss |
| 2026-12-24T18:45 | ROC + volume · 1h | sell | ETH-USD | 2.49 | -0.05 | stop-loss |
| 2026-12-24T18:40 | Agent (rotation) | sell | XRP-USD | 8.12 | 0.13 | selected signal exited |
| 2026-12-24T18:40 | Squeeze breakout · 1h | sell | XRP-USD | 21.59 | 0.22 | stop-loss |
| 2026-12-24T18:40 | Keltner breakout · 1h | sell | XRP-USD | 4.14 | 0.04 | stop-loss |
| 2026-12-24T18:40 | Bollinger breakout · 1h | sell | XRP-USD | 3.82 | 0.03 | stop-loss |
| 2026-12-24T18:40 | ROC + volume · 1h | sell | BTC-USD | 2.51 | 0.00 | stop-loss |
| 2026-12-24T18:35 | Volume breakout · 1h | sell | DOGE-USD | 6.39 | -0.14 | stop-loss |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
