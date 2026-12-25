# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-25T00:15:05.000124+00:00 · 112211 ticks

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

Today: 240 decisions in 48 calls, $0.0034 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-25T00:15 | 0 / 1 / 4 | cash |  |
| Breezy | 2026-12-25T00:15 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-25T00:15 | 1 / 3 / 1 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.72 | 20.72 | 0 | — | 8.61 | 2.74 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.89 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 1.19 | 0.36 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.93 | 3.93 | 315 | 36.5 | 13.76 | 3.86 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.55 | 3.55 | 91 | 45.1 | 19.81 | 2.66 | -12.34 | 70 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.85 | -0.39 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.03 | 2.03 | 0 | — | 0.74 | 0.29 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.28 | 0.28 | 39 | 28.2 | 4.60 | 1.18 | -3.82 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.57 | -0.43 | 0 | — | -2.75 | -0.48 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.83 | -3.17 | 250 | 35.6 | -4.53 | -3.66 | -7.14 | 39 |
| 13 | Agent (rotation) | meta | 96.57 | -3.43 | 405 | 37.0 | -1.19 | -0.21 | -8.90 | 244 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.39 | -4.61 | 0 | — | -5.67 | -0.98 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.99 | -5.01 | 62 | 27.4 | -8.83 | -1.04 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.83 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.72 | -13.28 | 114 | 27.2 | -4.15 | -1.06 | -12.44 | 64 |
| 20 | Opening range 30m | breakout | 84.46 | -15.54 | 683 | 36.3 | -6.57 | -1.81 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.23 | -18.77 | 176 | 42.0 | -3.06 | -0.86 | -8.49 | 86 |
| 23 | Daily: Bullish score | daily | 80.60 | -19.40 | 28 | 21.4 | -9.66 | -2.44 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 80.39 | -19.61 | 158 | 22.2 | -11.74 | -4.29 | -14.18 | 48 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.72 | -20.28 | 3 | 0.0 | -5.71 | -0.40 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 373 | 40.5 | -17.51 | -3.64 | -21.88 | 206 |
| 27 | Parabolic SAR · 1h | trend | 76.22 | -23.78 | 310 | 30.0 | -26.42 | -4.35 | -33.51 | 208 |
| 28 | Opening range 15m | breakout | 73.52 | -26.48 | 887 | 34.0 | -15.72 | -4.16 | -18.78 | 655 |
| 29 | VWAP reversion · 1h | reversion | 72.99 | -27.02 | 247 | 40.5 | -21.42 | -3.74 | -22.82 | 125 |
| 30 | Keltner breakout · 1h | breakout | 71.60 | -28.40 | 216 | 29.6 | -27.47 | -5.85 | -31.54 | 168 |
| 31 | Volume breakout · 1h | breakout | 70.96 | -29.04 | 284 | 34.5 | -17.40 | -6.74 | -17.40 | 69 |
| 32 | ADX DI cross · 1h | trend | 70.79 | -29.21 | 372 | 21.8 | -30.46 | -4.66 | -36.50 | 299 |
| 33 | Bollinger breakout · 1h | breakout | 69.88 | -30.12 | 301 | 29.9 | -22.61 | -4.28 | -32.17 | 205 |
| 34 | Connors RSI(2) · 1h | reversion | 69.60 | -30.40 | 338 | 40.5 | -14.17 | -6.69 | -15.43 | 100 |
| 35 | Ichimoku · 1h | trend | 69.59 | -30.41 | 152 | 15.8 | -21.03 | -4.81 | -23.96 | 105 |
| 36 | Daily: Momentum burst | daily | 69.17 | -30.84 | 51 | 31.4 | -30.09 | -3.61 | -37.58 | 34 |
| 37 | Donchian 55/20 · 1h | breakout | 67.96 | -32.04 | 134 | 13.4 | -25.55 | -6.14 | -27.56 | 95 |
| 38 | Supertrend · 1h | trend | 66.80 | -33.20 | 300 | 24.7 | -27.81 | -4.34 | -33.46 | 209 |
| 39 | Max aggression: 1-day momentum | meta | 66.58 | -33.42 | 49 | 30.6 | -19.03 | -0.25 | -55.29 | 35 |
| 40 | RSI momentum · 1h | momentum | 66.20 | -33.80 | 270 | 18.9 | -27.37 | -4.79 | -34.57 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.11 | -34.88 | 262 | 23.3 | -25.30 | -4.67 | -32.18 | 186 |
| 42 | MACD zero-line · 1h | trend | 64.95 | -35.05 | 276 | 27.2 | -24.59 | -4.81 | -28.61 | 175 |
| 43 | Max aggression: 5-day momentum | meta | 63.82 | -36.18 | 38 | 34.2 | -51.96 | -1.72 | -67.08 | 24 |
| 44 | Stochastic reversion · 1h | reversion | 63.19 | -36.81 | 633 | 39.7 | -31.89 | -2.95 | -39.24 | 431 |
| 45 | Hold BTC | benchmark | 63.02 | -36.98 | 7 | 14.3 | -39.37 | -3.89 | -49.74 | 1 |
| 46 | EMA 20/50 cross · 1h | trend | 61.88 | -38.12 | 185 | 10.8 | -24.37 | -4.96 | -28.35 | 119 |
| 47 | Heikin-Ashi · 1h | trend | 61.19 | -38.81 | 795 | 26.2 | -35.64 | -5.28 | -40.18 | 605 |
| 48 | ROC + volume · 1h | momentum | 60.94 | -39.06 | 650 | 30.0 | -30.52 | -4.55 | -39.73 | 336 |
| 49 | Triple EMA stack · 1h | trend | 58.55 | -41.45 | 251 | 15.1 | -27.72 | -5.39 | -31.43 | 167 |
| 50 | EMA 9/21 cross · 1h | trend | 57.68 | -42.32 | 407 | 15.2 | -27.78 | -4.61 | -34.75 | 279 |
| 51 | OBV trend · 1h | momentum | 55.88 | -44.12 | 482 | 20.5 | -38.73 | -7.90 | -40.70 | 228 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.59 | -7.88 | -60.21 | 627 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.76 | -8.03 | -56.25 | 588 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.84 | -32.71 | -98.85 | 5381 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.34 | -24.78 | -83.52 | 1341 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -91.99 | -35.40 | -91.99 | 2251 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.62 | -22.89 | -88.79 | 1803 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.23 | -26.21 | -88.25 | 2147 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.89 | -22.24 | -82.90 | 1772 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.17 | -35.32 | -97.19 | 3214 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.66 | -37.41 | -95.66 | 3269 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.71 | -30.36 | -91.71 | 2262 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.39 | -26.29 | -77.39 | 1488 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.70 | -47.19 | -99.70 | 6003 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.54 | -6.11 | -53.40 | 491 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.39 | -26.07 | -90.43 | 2390 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.55 | -32.77 | -93.55 | 2994 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.72 | -49.58 | -99.72 | 5719 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.39 | -31.63 | -91.40 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.45 | -23.16 | -54.45 | 673 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.97 | -23.78 | -84.05 | 1932 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.78 | -9.39 | -60.45 | 1137 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.96 | -41.14 | -95.96 | 3091 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -27.59 | -2.58 | -32.08 | 221 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.71 | -5.36 | -48.24 | 474 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.14 | -47.91 | -99.14 | 4883 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.66 | -18.47 | -67.81 | 1247 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.14 | -32.87 | -93.15 | 2647 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.00 | -3.65 | -40.87 | 409 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.64 | -3.77 | -42.55 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.49 | -26.24 | -81.50 | 1607 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -51.49 | -99.72 | 6152 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.35 | -27.13 | -92.41 | 2385 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.26 | -21.95 | -86.29 | 1905 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.40 | -27.36 | -91.42 | 2073 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -43.69 | -98.34 | 3896 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.44 | -38.29 | -90.47 | 2245 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.88 | -22.83 | -65.28 | 831 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.53 | -15.50 | -63.75 | 1092 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.22 | -16.17 | -86.37 | 1788 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.21 | -42.29 | -98.21 | 4235 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -83.23 | -99.90 | 7835 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -30.06 | -3.81 | -41.91 | 182 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.04 | -5.07 | -46.10 | 246 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-24T19:00 | Ichimoku · 1h | sell | ETH-USD | 5.69 | -0.10 | exit signal |
| 2026-12-24T19:00 | Ichimoku · 1h | sell | DOGE-USD | 5.71 | -0.08 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | XRP-USD | 4.76 | 0.03 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | SOL-USD | 4.71 | -0.04 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | DOGE-USD | 4.69 | -0.07 | exit signal |
| 2026-12-24T19:00 | Parabolic SAR · 1h | sell | BTC-USD | 4.76 | 0.01 | exit signal |
| 2026-12-24T18:55 | Volume breakout · 1h | sell | SOL-USD | 6.35 | -0.18 | stop-loss |
| 2026-12-24T18:45 | ROC + volume · 1h | sell | XRP-USD | 2.50 | 0.01 | stop-loss |
| 2026-12-24T18:45 | ROC + volume · 1h | sell | ETH-USD | 2.49 | -0.05 | stop-loss |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
