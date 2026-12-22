# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T00:05:05.000158+00:00 · 107934 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.06 (-23.94%)

Closed trades 361, win rate 39.9%, fees £8.99, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-21 | FLG 12%, RBCAA 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, JUSH 12%, NMM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.90 · VIX 16.99 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 90 decisions in 18 calls, $0.0013 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T00:05 | 1 / 2 / 2 | cash |  |
| Breezy | 2026-12-22T00:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-22T00:05 | 2 / 3 / 0 | SOL-USD 56% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 2.66 | +12.17% | 10 |
| MFI reversion | BITX | 2.31 | +11.90% | 7 |
| Z-score reversion | NVDA | 2.31 | +2.99% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.76 | 18.76 | 0 | — | 6.47 | 2.11 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.43 | 2.03 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 3.32 | 0.66 | -20.87 | 26 |
| 4 | Gap and go | momentum | 103.51 | 3.51 | 306 | 35.9 | 12.64 | 3.65 | -4.07 | 213 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | 0.25 | 0.19 | -10.18 | 0 |
| 6 | Copy: Insider buying | copy | 102.71 | 2.71 | 88 | 45.5 | 11.08 | 1.78 | -13.58 | 67 |
| 7 | Three white soldiers · 1h | momentum | 102.64 | 2.64 | 36 | 27.8 | 6.92 | 1.72 | -3.43 | 20 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 101.73 | 1.73 | 0 | — | 2.58 | 0.64 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.61 | -1.39 | 0 | — | -4.99 | -1.04 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -2.11 | -1.09 | -6.78 | 42 |
| 13 | Agent (rotation) | meta | 95.74 | -4.26 | 389 | 35.7 | 0.75 | 0.30 | -9.40 | 232 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.90 | -5.10 | 0 | — | -7.21 | -1.28 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.64 | -8.36 | 60 | 25.0 | -12.75 | -1.68 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.20 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.12 | -14.88 | 658 | 36.3 | -5.98 | -1.66 | -10.11 | 499 |
| 20 | Squeeze breakout · 1h | breakout | 84.13 | -15.87 | 107 | 22.4 | -8.68 | -2.46 | -13.94 | 57 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.36 | -1.16 | -26.65 | 3 |
| 22 | Trend pullback · 1h | trend | 80.59 | -19.41 | 150 | 20.7 | -12.50 | -4.86 | -12.73 | 32 |
| 23 | Copy: Cathie Wood (ARKK) | copy | 80.26 | -19.74 | 3 | 0.0 | -8.84 | -0.76 | -27.46 | 1 |
| 24 | Daily: Bullish score | daily | 79.94 | -20.06 | 28 | 21.4 | -12.60 | -3.10 | -15.90 | 19 |
| 25 | Agent (aggressive) | meta | 79.88 | -20.11 | 166 | 41.0 | -6.18 | -1.63 | -11.73 | 85 |
| 26 | Agent | meta | 76.06 | -23.94 | 361 | 39.9 | -18.21 | -3.74 | -23.19 | 203 |
| 27 | Parabolic SAR · 1h | trend | 75.68 | -24.32 | 301 | 29.2 | -28.36 | -4.70 | -34.86 | 192 |
| 28 | Opening range 15m | breakout | 75.39 | -24.61 | 850 | 34.4 | -15.21 | -3.96 | -18.32 | 652 |
| 29 | Volume breakout · 1h | breakout | 73.83 | -26.17 | 261 | 36.0 | -12.24 | -4.89 | -15.93 | 61 |
| 30 | VWAP reversion · 1h | reversion | 73.82 | -26.18 | 240 | 40.4 | -22.77 | -4.02 | -24.13 | 130 |
| 31 | Keltner breakout · 1h | breakout | 72.28 | -27.73 | 199 | 26.1 | -22.96 | -4.58 | -30.37 | 148 |
| 32 | ADX DI cross · 1h | trend | 70.32 | -29.68 | 365 | 21.4 | -34.72 | -5.39 | -39.96 | 301 |
| 33 | Ichimoku · 1h | trend | 70.08 | -29.92 | 147 | 15.0 | -20.01 | -4.80 | -23.01 | 94 |
| 34 | Donchian 55/20 · 1h | breakout | 69.85 | -30.15 | 128 | 14.1 | -26.04 | -6.43 | -29.01 | 88 |
| 35 | Connors RSI(2) · 1h | reversion | 69.59 | -30.41 | 317 | 39.1 | -14.16 | -6.73 | -14.71 | 85 |
| 36 | Daily: Momentum burst | daily | 68.39 | -31.61 | 41 | 14.6 | -32.50 | -4.10 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 68.17 | -31.83 | 281 | 27.0 | -26.23 | -4.89 | -34.54 | 194 |
| 38 | MACD zero-line · 1h | trend | 67.60 | -32.40 | 261 | 25.3 | -20.40 | -3.78 | -27.84 | 172 |
| 39 | Supertrend · 1h | trend | 66.95 | -33.05 | 284 | 23.2 | -29.35 | -4.68 | -34.41 | 196 |
| 40 | RSI momentum · 1h | momentum | 66.04 | -33.96 | 262 | 17.9 | -29.37 | -5.39 | -35.64 | 179 |
| 41 | Donchian 20/10 · 1h | breakout | 65.53 | -34.47 | 247 | 19.8 | -28.19 | -4.79 | -35.27 | 179 |
| 42 | EMA 20/50 cross · 1h | trend | 63.11 | -36.89 | 179 | 11.2 | -25.76 | -5.17 | -31.12 | 114 |
| 43 | Max aggression: 1-day momentum | meta | 62.60 | -37.40 | 46 | 30.4 | -28.24 | -0.77 | -55.29 | 34 |
| 44 | Max aggression: 5-day momentum | meta | 60.87 | -39.13 | 37 | 35.1 | -57.02 | -2.17 | -67.77 | 24 |
| 45 | Heikin-Ashi · 1h | trend | 60.36 | -39.64 | 777 | 26.3 | -34.64 | -4.98 | -39.93 | 596 |
| 46 | Stochastic reversion · 1h | reversion | 60.18 | -39.82 | 609 | 37.8 | -38.92 | -3.91 | -42.23 | 439 |
| 47 | ROC + volume · 1h | momentum | 59.65 | -40.35 | 617 | 28.5 | -32.12 | -4.80 | -39.87 | 313 |
| 48 | Triple EMA stack · 1h | trend | 59.36 | -40.64 | 240 | 15.4 | -29.24 | -5.80 | -34.16 | 150 |
| 49 | Hold BTC | benchmark | 57.81 | -42.19 | 7 | 14.3 | -45.83 | -5.13 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.45 | -42.55 | 398 | 14.3 | -32.01 | -5.37 | -38.22 | 284 |
| 51 | OBV trend · 1h | momentum | 56.86 | -43.14 | 466 | 19.7 | -38.04 | -8.01 | -41.13 | 210 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.66 | -8.70 | -61.84 | 652 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.66 | -8.26 | -55.96 | 592 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -33.16 | -98.90 | 5345 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.11 | -24.95 | -83.21 | 1328 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.29 | -35.44 | -92.31 | 2238 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.45 | -24.19 | -89.53 | 1798 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.79 | -27.71 | -88.83 | 2115 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.11 | -21.53 | -82.18 | 1735 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.51 | -37.45 | -97.52 | 3260 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.78 | -38.94 | -95.78 | 3188 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.96 | -30.56 | -91.96 | 2168 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.60 | -26.60 | -77.62 | 1476 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -46.57 | -99.73 | 6127 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.76 | -6.63 | -53.38 | 480 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.36 | -28.02 | -91.37 | 2372 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.01 | -31.14 | -93.01 | 2965 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -54.29 | -99.77 | 5803 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.39 | -35.55 | -92.39 | 2088 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.61 | -22.05 | -52.82 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.76 | -25.45 | -84.76 | 1863 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.56 | -8.78 | -58.65 | 1125 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.24 | -43.00 | -96.24 | 3054 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -43.79 | -4.99 | -47.02 | 220 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.23 | -6.31 | -50.26 | 475 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -48.04 | -99.17 | 4963 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.54 | -20.38 | -69.55 | 1218 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.92 | -36.52 | -93.92 | 2610 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.07 | -3.95 | -45.17 | 273 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.39 | -4.63 | -44.07 | 418 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.85 | -29.24 | -82.87 | 1545 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -51.83 | -99.74 | 6231 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.69 | -27.67 | -92.71 | 2467 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.54 | -21.56 | -86.90 | 1934 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.51 | -27.03 | -91.51 | 2091 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -44.07 | -98.39 | 3955 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.75 | -39.89 | -90.78 | 2209 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.60 | -29.35 | -68.60 | 802 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.81 | -16.48 | -64.96 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.28 | -16.55 | -87.46 | 1807 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -42.60 | -98.25 | 4275 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -83.92 | -99.91 | 7820 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.96 | -4.25 | -42.06 | 194 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.34 | -4.93 | -44.44 | 257 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-21T23:00 | Stochastic reversion · 1h | buy | DOGE-USD | 3.12 | — | rebalance up |
| 2026-12-21T23:00 | Stochastic reversion · 1h | buy | BTC-USD | 3.01 | — | rebalance up |
| 2026-12-21T23:00 | Stochastic reversion · 1h | sell | SOL-USD | 12.15 | 0.07 | exit signal |
| 2026-12-21T22:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 17.37 | -0.03 | exit signal |
| 2026-12-21T21:00 | Stochastic reversion · 1h | buy | DOGE-USD | 11.85 | — | entry signal |
| 2026-12-21T21:00 | Stochastic reversion · 1h | buy | BTC-USD | 11.97 | — | entry signal |
| 2026-12-21T21:00 | Stochastic reversion · 1h | sell | XRP-USD | 3.01 | -0.02 | rebalance down |
| 2026-12-21T21:00 | Stochastic reversion · 1h | sell | SOL-USD | 3.02 | -0.04 | rebalance down |
| 2026-12-21T20:55 | Agent | sell | NVDA | 15.23 | -0.02 | selected signal exited |
| 2026-12-21T20:55 | Opening range 30m | sell | COIN | 21.26 | -0.00 | end-of-day flatten |
| 2026-12-21T20:55 | Opening range 15m | sell | SQQQ | 18.88 | -0.10 | end-of-day flatten |
| 2026-12-21T20:55 | Opening range 15m | sell | COIN | 18.73 | -0.00 | end-of-day flatten |
| 2026-12-21T20:50 | Agent (rotation) | sell | TSLA | 7.83 | -0.20 | selected signal exited |
| 2026-12-21T20:50 | Squeeze breakout · 1h | sell | TSLA | 19.83 | 0.58 | stop-loss |
| 2026-12-21T20:50 | Keltner breakout · 1h | sell | TSLA | 3.82 | 0.11 | stop-loss |
| 2026-12-21T20:50 | Bollinger breakout · 1h | buy | UPRO | 3.53 | — | rebalance up |
| 2026-12-21T20:50 | Bollinger breakout · 1h | sell | TSLA | 3.57 | 0.10 | stop-loss |
| 2026-12-21T20:50 | Opening range 30m | buy | COIN | 4.27 | — | rebalance up |
| 2026-12-21T20:40 | VWAP reversion · 1h | buy | TSLA | 18.41 | — | entry |
| 2026-12-21T20:40 | VWAP reversion · 1h | buy | GOOGL | 18.41 | — | entry |
| 2026-12-21T20:40 | ROC + volume · 1h | buy | SOXL | 3.71 | — | entry |
| 2026-12-21T20:30 | Agent (aggressive) | sell | BITX | 39.78 | -0.53 | selected signal exited |
| 2026-12-21T20:30 | Agent | sell | BITX | 15.07 | -0.20 | selected signal exited |
| 2026-12-21T20:30 | Stochastic reversion · 1h | buy | XRP-USD | 4.91 | — | rebalance up |
| 2026-12-21T20:30 | Stochastic reversion · 1h | buy | SOL-USD | 5.04 | — | rebalance up |
| 2026-12-21T20:30 | Stochastic reversion · 1h | sell | ETH-USD | 9.95 | -0.31 | stop-loss |
| 2026-12-21T20:30 | Stochastic reversion · 1h | sell | DOGE-USD | 12.00 | -0.30 | stop-loss |
| 2026-12-21T20:30 | VWAP reversion · 1h | buy | NVDA | 18.42 | — | entry signal |
| 2026-12-21T20:30 | OBV trend · 1h | buy | AAPL | 2.63 | — | entry signal |
| 2026-12-21T20:30 | Heikin-Ashi · 1h | buy | UPRO | 10.07 | — | entry signal |
| 2026-12-21T20:30 | Heikin-Ashi · 1h | buy | SPY | 10.08 | — | entry signal |
| 2026-12-21T20:30 | Heikin-Ashi · 1h | buy | AAPL | 10.08 | — | entry signal |
| 2026-12-21T20:30 | Heikin-Ashi · 1h | sell | PLTR | 5.05 | 0.05 | rebalance down |
| 2026-12-21T20:30 | Heikin-Ashi · 1h | sell | COIN | 5.00 | -0.03 | rebalance down |
| 2026-12-21T20:30 | Heikin-Ashi · 1h | sell | AMZN | 5.08 | 0.02 | rebalance down |
| 2026-12-21T20:30 | ADX DI cross · 1h | sell | ETHU | 3.40 | -0.01 | exit signal |
| 2026-12-21T20:30 | MACD zero-line · 1h | buy | AAPL | 4.25 | — | rebalance up |
| 2026-12-21T20:30 | MACD zero-line · 1h | sell | TECL | 4.20 | 0.29 | exit signal |
| 2026-12-21T20:30 | MACD zero-line · 1h | sell | NVDA | 4.06 | 0.15 | exit signal |
| 2026-12-21T20:30 | EMA 20/50 cross · 1h | buy | AAPL | 4.83 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
