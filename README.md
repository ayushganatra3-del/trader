# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-25T05:15:05.000126+00:00 · 112506 ticks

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
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, PRLD 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-24)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 20.14 · VIX 14.82 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.3, PLTR 6.0, SPY 5.8, QQQ 5.6, META 5.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 4665 decisions in 933 calls, $0.0650 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-25T05:15 | 2 / 2 / 1 | BTC-USD 14% |  |
| Breezy | 2026-12-25T05:15 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-25T05:15 | 2 / 3 / 0 | ETH-USD 66% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | AMZN | 3.19 | +1.37% | 9 |
| CCI reversion | SOXL | 2.81 | +16.14% | 14 |
| Stochastic reversion | SOXL | 2.56 | +14.21% | 10 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| EMA 9/21 cross | ETHU | 2.40 | +17.10% | 7 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.89 | 20.89 | 0 | — | 8.61 | 2.74 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.89 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 1.19 | 0.36 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.97 | 3.97 | 315 | 36.5 | 13.76 | 3.86 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.70 | 3.70 | 91 | 45.1 | 21.02 | 2.78 | -12.34 | 69 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.85 | -0.39 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.18 | 2.18 | 0 | — | 0.74 | 0.29 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.32 | 0.32 | 39 | 28.2 | 4.60 | 1.18 | -3.82 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.71 | -0.29 | 0 | — | -2.75 | -0.48 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.90 | -3.10 | 250 | 35.6 | -5.12 | -4.16 | -7.14 | 40 |
| 13 | Agent (rotation) | meta | 96.60 | -3.40 | 405 | 37.0 | -1.19 | -0.21 | -8.90 | 244 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.53 | -4.47 | 0 | — | -5.67 | -0.98 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.13 | -4.87 | 62 | 27.4 | -8.83 | -1.04 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.83 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.78 | -13.22 | 114 | 27.2 | -3.83 | -0.97 | -12.40 | 63 |
| 20 | Opening range 30m | breakout | 84.58 | -15.42 | 683 | 36.3 | -6.57 | -1.81 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.23 | -18.77 | 176 | 42.0 | -3.06 | -0.86 | -8.49 | 86 |
| 23 | Daily: Bullish score | daily | 80.71 | -19.29 | 28 | 21.4 | -9.66 | -2.44 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 80.51 | -19.49 | 158 | 22.2 | -11.39 | -4.14 | -14.18 | 48 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.84 | -20.16 | 3 | 0.0 | -5.71 | -0.40 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 373 | 40.5 | -17.18 | -3.55 | -21.58 | 206 |
| 27 | Parabolic SAR · 1h | trend | 76.26 | -23.74 | 310 | 30.0 | -26.48 | -4.37 | -33.51 | 212 |
| 28 | Opening range 15m | breakout | 73.63 | -26.37 | 887 | 34.0 | -15.72 | -4.16 | -18.78 | 655 |
| 29 | VWAP reversion · 1h | reversion | 73.08 | -26.92 | 248 | 40.7 | -21.35 | -3.73 | -22.82 | 125 |
| 30 | Keltner breakout · 1h | breakout | 71.68 | -28.32 | 216 | 29.6 | -27.15 | -5.77 | -31.43 | 167 |
| 31 | Volume breakout · 1h | breakout | 71.01 | -28.99 | 284 | 34.5 | -17.50 | -6.76 | -17.50 | 68 |
| 32 | ADX DI cross · 1h | trend | 70.90 | -29.10 | 372 | 21.8 | -30.19 | -4.61 | -36.41 | 298 |
| 33 | Bollinger breakout · 1h | breakout | 69.96 | -30.04 | 301 | 29.9 | -22.36 | -4.22 | -32.17 | 204 |
| 34 | Ichimoku · 1h | trend | 69.71 | -30.29 | 152 | 15.8 | -20.98 | -4.80 | -23.96 | 105 |
| 35 | Connors RSI(2) · 1h | reversion | 69.60 | -30.40 | 338 | 40.5 | -14.17 | -6.69 | -15.43 | 100 |
| 36 | Daily: Momentum burst | daily | 69.22 | -30.78 | 51 | 31.4 | -30.09 | -3.61 | -37.58 | 34 |
| 37 | Donchian 55/20 · 1h | breakout | 68.05 | -31.95 | 134 | 13.4 | -25.55 | -6.14 | -27.56 | 95 |
| 38 | Supertrend · 1h | trend | 66.97 | -33.03 | 300 | 24.7 | -26.85 | -4.16 | -33.24 | 207 |
| 39 | Max aggression: 1-day momentum | meta | 66.67 | -33.33 | 49 | 30.6 | -19.03 | -0.25 | -55.29 | 35 |
| 40 | RSI momentum · 1h | momentum | 66.35 | -33.65 | 270 | 18.9 | -27.28 | -4.77 | -34.57 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.25 | -34.75 | 262 | 23.3 | -25.27 | -4.66 | -32.18 | 186 |
| 42 | MACD zero-line · 1h | trend | 64.98 | -35.02 | 276 | 27.2 | -24.68 | -4.83 | -28.69 | 175 |
| 43 | Max aggression: 5-day momentum | meta | 63.91 | -36.09 | 38 | 34.2 | -51.96 | -1.72 | -67.08 | 24 |
| 44 | Hold BTC | benchmark | 63.65 | -36.35 | 7 | 14.3 | -38.79 | -3.81 | -49.74 | 1 |
| 45 | Stochastic reversion · 1h | reversion | 63.31 | -36.69 | 633 | 39.7 | -31.77 | -2.94 | -39.24 | 431 |
| 46 | EMA 20/50 cross · 1h | trend | 61.99 | -38.01 | 185 | 10.8 | -24.07 | -4.87 | -28.35 | 118 |
| 47 | Heikin-Ashi · 1h | trend | 61.27 | -38.73 | 796 | 26.1 | -35.69 | -5.29 | -40.18 | 609 |
| 48 | ROC + volume · 1h | momentum | 61.03 | -38.97 | 652 | 30.2 | -30.58 | -4.57 | -39.73 | 334 |
| 49 | Triple EMA stack · 1h | trend | 58.70 | -41.30 | 251 | 15.1 | -27.66 | -5.38 | -31.43 | 168 |
| 50 | EMA 9/21 cross · 1h | trend | 57.84 | -42.16 | 407 | 15.2 | -27.16 | -4.51 | -34.15 | 276 |
| 51 | OBV trend · 1h | momentum | 56.06 | -43.94 | 482 | 20.5 | -38.62 | -7.87 | -40.70 | 228 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.86 | -7.94 | -60.59 | 632 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.28 | -7.90 | -56.25 | 587 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.82 | -32.64 | -98.83 | 5394 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.32 | -24.73 | -83.52 | 1342 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.00 | -35.51 | -92.00 | 2257 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.51 | -22.70 | -88.67 | 1801 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.14 | -26.01 | -88.15 | 2145 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.01 | -22.45 | -83.02 | 1787 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.18 | -35.54 | -97.18 | 3219 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.66 | -37.46 | -95.66 | 3282 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.68 | -30.22 | -91.68 | 2262 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.52 | -26.57 | -77.52 | 1491 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.70 | -46.99 | -99.70 | 5992 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.62 | -6.13 | -53.40 | 494 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.35 | -26.00 | -90.36 | 2390 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.60 | -33.12 | -93.60 | 3002 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.72 | -49.87 | -99.72 | 5730 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.39 | -31.70 | -91.39 | 2077 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.56 | -23.35 | -54.56 | 674 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.10 | -24.03 | -84.10 | 1933 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.77 | -9.39 | -60.45 | 1138 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.98 | -41.55 | -95.99 | 3103 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.93 | -3.40 | -38.09 | 210 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.62 | -5.35 | -48.24 | 474 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.13 | -47.87 | -99.13 | 4880 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.81 | -18.61 | -67.81 | 1250 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.15 | -33.08 | -93.15 | 2653 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.00 | -3.65 | -40.87 | 409 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.67 | -3.78 | -42.55 | 246 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.51 | -26.28 | -81.53 | 1608 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -51.30 | -99.71 | 6152 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.17 | -26.61 | -92.21 | 2374 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.30 | -21.98 | -86.33 | 1905 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.33 | -27.19 | -91.35 | 2069 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -43.62 | -98.33 | 3892 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.43 | -38.40 | -90.43 | 2246 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.93 | -22.95 | -65.20 | 829 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.66 | -15.58 | -63.75 | 1096 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.47 | -16.26 | -86.61 | 1796 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.19 | -41.96 | -98.19 | 4231 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -86.87 | -99.90 | 7839 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -30.08 | -3.82 | -41.91 | 179 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.42 | -5.13 | -46.59 | 247 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-25T04:00 | ROC + volume · 1h | sell | XRP-USD | 2.78 | 0.01 | exit signal |
| 2026-12-25T04:00 | ROC + volume · 1h | sell | BTC-USD | 2.79 | 0.03 | exit signal |
| 2026-12-25T04:00 | Heikin-Ashi · 1h | buy | SOL-USD | 2.61 | — | entry |
| 2026-12-25T04:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 2.61 | -0.02 | exit signal |
| 2026-12-25T03:00 | Parabolic SAR · 1h | buy | ETH-USD | 4.01 | — | entry signal |
| 2026-12-25T02:00 | VWAP reversion · 1h | sell | DOGE-USD | 18.42 | 0.20 | exit signal |
| 2026-12-25T02:00 | Parabolic SAR · 1h | buy | XRP-USD | 4.24 | — | entry signal |
| 2026-12-25T02:00 | Parabolic SAR · 1h | buy | SOL-USD | 4.24 | — | entry signal |
| 2026-12-25T02:00 | Parabolic SAR · 1h | buy | BTC-USD | 4.24 | — | entry signal |
| 2026-12-25T00:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 2.62 | — | entry signal |
| 2026-12-24T23:00 | Connors RSI(2) · 1h | sell | XRP-USD | 17.50 | 0.15 | exit signal |
| 2026-12-24T23:00 | Connors RSI(2) · 1h | sell | ETH-USD | 17.32 | -0.01 | exit signal |
| 2026-12-24T23:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 17.33 | -0.04 | exit signal |
| 2026-12-24T23:00 | Connors RSI(2) · 1h | sell | BTC-USD | 17.45 | 0.13 | exit signal |
| 2026-12-24T22:30 | Connors RSI(2) · 1h | buy | ETH-USD | 3.44 | — | rebalance up |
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

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
