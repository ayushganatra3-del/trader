# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T17:01:05.000100+00:00 · 108939 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.45 (-23.55%)

Closed trades 363, win rate 39.9%, fees £9.02, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-22 | NNI 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12%, JUSH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 26433 decisions in 3033 calls, $0.3386 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T17:01 | 1 / 5 / 24 | cash |  |
| Breezy | 2026-12-22T17:01 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-22T17:01 | 3 / 21 / 6 | COIN 57% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 2.66 | +12.17% | 10 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |
| CCI reversion | AMZN | 2.10 | +1.81% | 8 |
| Z-score reversion | BITX | 2.05 | +7.64% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.46 | 19.46 | 0 | — | 7.32 | 2.47 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.43 | 2.05 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.84 | 5.84 | 38 | 55.3 | 3.90 | 0.74 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.14 | -0.14 | -10.18 | 0 |
| 5 | Gap and go | momentum | 103.00 | 3.00 | 310 | 35.5 | 12.31 | 3.52 | -4.07 | 219 |
| 6 | Copy: Insider buying | copy | 102.25 | 2.25 | 88 | 45.5 | 16.42 | 2.25 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.58 | 1.58 | 0 | — | 2.59 | 0.65 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 101.52 | 1.52 | 37 | 29.7 | 5.87 | 1.49 | -3.43 | 20 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.82 | -2.19 | 0 | — | -6.13 | -1.29 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.74 | -4.26 | 235 | 34.9 | -4.42 | -3.06 | -6.78 | 38 |
| 13 | Agent (rotation) | meta | 95.58 | -4.42 | 393 | 35.4 | -2.79 | -0.63 | -9.40 | 246 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.17 | -5.83 | 0 | — | -6.68 | -1.19 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.54 | -7.46 | 60 | 25.0 | -11.89 | -1.55 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.27 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.13 | -15.87 | 107 | 22.4 | -7.28 | -2.08 | -12.68 | 55 |
| 20 | Opening range 30m | breakout | 84.07 | -15.93 | 663 | 36.0 | -8.00 | -2.30 | -10.11 | 494 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.85 | -1.27 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.88 | -19.12 | 169 | 41.4 | -5.31 | -1.37 | -10.59 | 82 |
| 23 | Trend pullback · 1h | trend | 80.45 | -19.55 | 150 | 20.7 | -12.66 | -4.98 | -12.96 | 33 |
| 24 | Daily: Bullish score | daily | 80.04 | -19.96 | 28 | 21.4 | -13.41 | -3.42 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.90 | -22.10 | 3 | 0.0 | -12.14 | -1.12 | -27.46 | 1 |
| 26 | Agent | meta | 76.45 | -23.55 | 363 | 39.9 | -18.75 | -3.92 | -23.03 | 195 |
| 27 | Opening range 15m | breakout | 74.41 | -25.59 | 856 | 34.1 | -17.07 | -4.56 | -18.24 | 649 |
| 28 | Parabolic SAR · 1h | trend | 72.58 | -27.42 | 302 | 29.1 | -30.35 | -5.21 | -34.25 | 189 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -23.05 | -4.10 | -24.34 | 131 |
| 30 | Volume breakout · 1h | breakout | 72.36 | -27.64 | 271 | 35.4 | -14.16 | -5.72 | -15.97 | 58 |
| 31 | Keltner breakout · 1h | breakout | 70.71 | -29.29 | 209 | 28.2 | -23.35 | -4.79 | -29.56 | 151 |
| 32 | ADX DI cross · 1h | trend | 69.24 | -30.76 | 368 | 21.2 | -36.23 | -5.59 | -40.10 | 300 |
| 33 | Connors RSI(2) · 1h | reversion | 69.05 | -30.95 | 317 | 39.1 | -15.05 | -7.22 | -15.38 | 90 |
| 34 | Ichimoku · 1h | trend | 67.67 | -32.33 | 148 | 14.9 | -22.93 | -5.41 | -23.19 | 94 |
| 35 | Donchian 55/20 · 1h | breakout | 66.85 | -33.15 | 130 | 13.8 | -28.39 | -6.99 | -29.01 | 88 |
| 36 | Bollinger breakout · 1h | breakout | 66.82 | -33.18 | 291 | 28.2 | -26.21 | -4.97 | -32.89 | 195 |
| 37 | MACD zero-line · 1h | trend | 66.76 | -33.24 | 268 | 27.2 | -21.57 | -4.07 | -27.93 | 172 |
| 38 | Supertrend · 1h | trend | 65.49 | -34.51 | 291 | 24.7 | -31.92 | -5.12 | -35.23 | 200 |
| 39 | Daily: Momentum burst | daily | 65.39 | -34.61 | 41 | 14.6 | -36.18 | -4.64 | -38.38 | 36 |
| 40 | RSI momentum · 1h | momentum | 64.11 | -35.89 | 265 | 18.9 | -31.30 | -5.80 | -35.77 | 178 |
| 41 | Donchian 20/10 · 1h | breakout | 63.49 | -36.51 | 254 | 22.0 | -30.73 | -5.30 | -35.53 | 179 |
| 42 | Max aggression: 1-day momentum | meta | 62.24 | -37.76 | 47 | 29.8 | -27.19 | -0.72 | -55.29 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 60.91 | -39.09 | 181 | 11.0 | -26.76 | -5.38 | -30.03 | 111 |
| 44 | Stochastic reversion · 1h | reversion | 60.74 | -39.26 | 614 | 38.3 | -37.92 | -3.83 | -42.19 | 431 |
| 45 | Heikin-Ashi · 1h | trend | 59.94 | -40.06 | 782 | 26.1 | -35.53 | -5.17 | -39.35 | 597 |
| 46 | Hold BTC | benchmark | 58.20 | -41.80 | 7 | 14.3 | -46.63 | -5.22 | -51.62 | 1 |
| 47 | ROC + volume · 1h | momentum | 57.95 | -42.05 | 627 | 28.9 | -34.38 | -5.30 | -39.92 | 315 |
| 48 | Triple EMA stack · 1h | trend | 57.16 | -42.84 | 242 | 15.3 | -31.34 | -6.58 | -34.05 | 150 |
| 49 | Max aggression: 5-day momentum ⏸ | meta | 55.95 | -44.05 | 38 | 34.2 | -58.96 | -2.33 | -67.77 | 24 |
| 50 | EMA 9/21 cross · 1h | trend | 55.68 | -44.31 | 400 | 14.5 | -34.89 | -6.03 | -39.06 | 282 |
| 51 | OBV trend · 1h | momentum | 54.99 | -45.01 | 472 | 20.1 | -40.54 | -8.53 | -41.97 | 207 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.52 | -8.80 | -61.75 | 653 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.09 | -9.24 | -58.94 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -34.56 | -98.95 | 5397 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.91 | -26.15 | -83.94 | 1338 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.37 | -36.80 | -92.37 | 2219 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.65 | -24.93 | -89.68 | 1801 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.94 | -28.59 | -88.94 | 2110 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.81 | -21.75 | -81.82 | 1725 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.56 | -39.03 | -97.56 | 3256 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.64 | -39.21 | -95.64 | 3180 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.92 | -31.59 | -91.92 | 2167 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.56 | -27.19 | -77.59 | 1465 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -49.32 | -99.74 | 6172 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.77 | -6.69 | -52.69 | 481 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.26 | -28.54 | -91.29 | 2348 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.03 | -32.07 | -93.04 | 2963 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -57.32 | -99.77 | 5796 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.46 | -36.88 | -92.46 | 2094 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.43 | -23.16 | -53.43 | 652 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.71 | -26.05 | -84.71 | 1860 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.15 | -9.26 | -58.43 | 1130 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.15 | -44.68 | -96.15 | 3015 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -41.69 | -4.73 | -42.78 | 209 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.71 | -6.24 | -50.09 | 482 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -51.17 | -99.19 | 4991 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.85 | -20.16 | -68.94 | 1207 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.76 | -37.56 | -93.77 | 2584 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.91 | -4.45 | -42.58 | 417 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.63 | -4.21 | -45.36 | 271 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.76 | -30.08 | -82.81 | 1541 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.26 | -99.74 | 6251 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.85 | -28.28 | -92.87 | 2477 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.23 | -22.43 | -87.26 | 1985 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.79 | -27.90 | -91.82 | 2108 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -46.66 | -98.44 | 3983 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -91.07 | -42.39 | -91.08 | 2224 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.53 | -29.20 | -66.61 | 800 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -65.15 | -16.87 | -65.18 | 1068 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.67 | -16.90 | -87.87 | 1864 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -44.78 | -98.32 | 4306 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -99.33 | -99.91 | 7782 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -35.08 | -4.67 | -42.06 | 195 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.98 | -4.84 | -45.83 | 272 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T16:55 | Agent (aggressive) | sell | SOXL | 41.10 | 1.15 | selected signal exited |
| 2026-12-22T16:55 | Agent | sell | SOXL | 15.65 | 0.44 | selected signal exited |
| 2026-12-22T16:45 | ROC + volume · 1h | sell | COIN | 5.69 | -0.06 | stop-loss |
| 2026-12-22T16:35 | Agent | sell | NVDA | 15.21 | -0.06 | selected signal exited |
| 2026-12-22T16:30 | Agent (aggressive) | sell | NVDA | 39.78 | 0.03 | selected signal exited |
| 2026-12-22T16:30 | Stochastic reversion · 1h | sell | SQQQ | 12.65 | 0.51 | exit signal |
| 2026-12-22T16:30 | Connors RSI(2) · 1h | buy | TSLA | 11.49 | — | entry signal |
| 2026-12-22T16:30 | Connors RSI(2) · 1h | buy | SPY | 11.50 | — | entry signal |
| 2026-12-22T16:30 | Connors RSI(2) · 1h | sell | TQQQ | 5.62 | -0.09 | rebalance down |
| 2026-12-22T16:30 | Connors RSI(2) · 1h | sell | QQQ | 5.80 | -0.03 | rebalance down |
| 2026-12-22T16:30 | Connors RSI(2) · 1h | sell | PLTR | 5.75 | -0.05 | rebalance down |
| 2026-12-22T16:30 | Connors RSI(2) · 1h | sell | AMD | 5.83 | -0.02 | rebalance down |
| 2026-12-22T16:30 | Volume breakout · 1h | sell | MSFT | 18.00 | -0.05 | exit signal |
| 2026-12-22T16:30 | Donchian 20/10 · 1h | sell | IWM | 3.98 | 0.01 | exit signal |
| 2026-12-22T16:30 | OBV trend · 1h | buy | UPRO | 2.83 | — | rebalance up |
| 2026-12-22T16:30 | OBV trend · 1h | buy | TSLA | 2.84 | — | rebalance up |
| 2026-12-22T16:30 | OBV trend · 1h | buy | SPY | 2.81 | — | rebalance up |
| 2026-12-22T16:30 | OBV trend · 1h | buy | PLTR | 2.84 | — | rebalance up |
| 2026-12-22T16:30 | OBV trend · 1h | sell | TQQQ | 3.41 | 0.02 | exit signal |
| 2026-12-22T16:30 | OBV trend · 1h | sell | QQQ | 4.00 | 0.00 | exit signal |
| 2026-12-22T16:30 | RSI momentum · 1h | sell | TECL | 3.23 | 0.04 | exit signal |
| 2026-12-22T16:30 | ROC + volume · 1h | sell | UPRO | 5.81 | 0.09 | exit signal |
| 2026-12-22T16:30 | Heikin-Ashi · 1h | buy | SQQQ | 14.96 | — | entry signal |
| 2026-12-22T16:30 | Heikin-Ashi · 1h | buy | META | 14.99 | — | entry signal |
| 2026-12-22T16:30 | Heikin-Ashi · 1h | buy | BITX | 14.99 | — | entry signal |
| 2026-12-22T16:30 | Heikin-Ashi · 1h | sell | AAPL | 14.89 | -0.06 | exit signal |
| 2026-12-22T16:30 | Supertrend · 1h | sell | TQQQ | 2.57 | 0.06 | exit signal |
| 2026-12-22T16:30 | Supertrend · 1h | sell | QQQ | 2.52 | 0.01 | exit signal |
| 2026-12-22T16:30 | MACD zero-line · 1h | buy | COIN | 3.38 | — | rebalance up |
| 2026-12-22T16:30 | MACD zero-line · 1h | buy | AAPL | 3.36 | — | rebalance up |
| 2026-12-22T16:30 | MACD zero-line · 1h | sell | MSFT | 13.33 | 0.03 | exit signal |
| 2026-12-22T16:30 | MACD zero-line · 1h | sell | GOOGL | 13.40 | 0.12 | exit signal |
| 2026-12-22T16:30 | EMA 9/21 cross · 1h | sell | SOXL | 3.18 | 0.19 | exit signal |
| 2026-12-22T16:25 | Agent (aggressive) | buy | NVDA | 39.75 | — | following Z-score reversion |
| 2026-12-22T16:25 | Keltner breakout · 1h | buy | MSFT | 14.10 | — | entry |
| 2026-12-22T16:25 | Keltner breakout · 1h | sell | IWM | 14.10 | -0.03 | stop-loss |
| 2026-12-22T16:25 | Bollinger breakout · 1h | buy | SPY | 3.35 | — | rebalance up |
| 2026-12-22T16:25 | Bollinger breakout · 1h | buy | AAPL | 3.39 | — | rebalance up |
| 2026-12-22T16:25 | Bollinger breakout · 1h | sell | IWM | 13.32 | -0.03 | stop-loss |
| 2026-12-22T16:20 | Day trade: Open breakout · TQQQ/SQQQ | buy | SQQQ | 106.15 | — | entry |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
