# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T09:35:05.000130+00:00 · 108498 ticks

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
| Copy: Insider buying | 2026-12-21 | NNI 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12%, JUSH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 8550 decisions in 1710 calls, $0.1195 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T09:35 | 0 / 5 / 0 | cash |  |
| Breezy | 2026-12-22T09:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-22T09:35 | 1 / 4 / 0 | ETH-USD 52% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.74 | 18.74 | 0 | — | 6.47 | 2.24 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.43 | 2.05 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 3.32 | 0.66 | -20.87 | 26 |
| 4 | Gap and go | momentum | 103.51 | 3.51 | 306 | 35.9 | 12.64 | 3.68 | -4.07 | 213 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | 0.25 | -0.14 | -10.18 | 0 |
| 6 | Copy: Insider buying | copy | 102.70 | 2.70 | 88 | 45.5 | 16.60 | 2.27 | -13.58 | 66 |
| 7 | Three white soldiers · 1h | momentum | 102.64 | 2.64 | 36 | 27.8 | 6.92 | 1.73 | -3.43 | 20 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 101.71 | 1.72 | 0 | — | 2.58 | 0.65 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.60 | -1.40 | 0 | — | -4.99 | -1.14 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -2.11 | -1.10 | -6.78 | 42 |
| 13 | Agent (rotation) | meta | 95.74 | -4.26 | 389 | 35.7 | -2.70 | -0.62 | -9.40 | 240 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.89 | -5.11 | 0 | — | -7.21 | -1.29 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.64 | -8.36 | 60 | 25.0 | -12.75 | -1.68 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.27 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.12 | -14.88 | 658 | 36.3 | -5.98 | -1.94 | -10.11 | 499 |
| 20 | Squeeze breakout · 1h | breakout | 84.13 | -15.87 | 107 | 22.4 | -8.68 | -2.48 | -13.94 | 57 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.36 | -1.27 | -26.65 | 3 |
| 22 | Trend pullback · 1h | trend | 80.59 | -19.41 | 150 | 20.7 | -12.50 | -4.90 | -12.73 | 32 |
| 23 | Copy: Cathie Wood (ARKK) | copy | 80.25 | -19.75 | 3 | 0.0 | -8.84 | -0.82 | -27.46 | 1 |
| 24 | Daily: Bullish score | daily | 79.93 | -20.07 | 28 | 21.4 | -12.60 | -3.48 | -15.90 | 19 |
| 25 | Agent (aggressive) | meta | 79.88 | -20.11 | 166 | 41.0 | -6.22 | -1.66 | -10.59 | 82 |
| 26 | Agent | meta | 76.06 | -23.94 | 361 | 39.9 | -18.95 | -3.97 | -23.03 | 194 |
| 27 | Parabolic SAR · 1h | trend | 75.67 | -24.33 | 301 | 29.2 | -28.36 | -4.74 | -34.86 | 192 |
| 28 | Opening range 15m | breakout | 75.39 | -24.61 | 850 | 34.4 | -15.21 | -4.26 | -18.32 | 652 |
| 29 | Volume breakout · 1h | breakout | 73.83 | -26.18 | 261 | 36.0 | -12.24 | -4.94 | -15.93 | 61 |
| 30 | VWAP reversion · 1h | reversion | 73.79 | -26.21 | 241 | 40.2 | -22.92 | -4.08 | -24.09 | 131 |
| 31 | Keltner breakout · 1h | breakout | 72.27 | -27.73 | 199 | 26.1 | -22.61 | -4.54 | -30.37 | 147 |
| 32 | ADX DI cross · 1h | trend | 70.10 | -29.90 | 367 | 21.3 | -34.74 | -5.45 | -39.79 | 303 |
| 33 | Ichimoku · 1h | trend | 70.07 | -29.93 | 147 | 15.0 | -20.01 | -4.84 | -23.01 | 94 |
| 34 | Donchian 55/20 · 1h | breakout | 69.84 | -30.16 | 128 | 14.1 | -26.04 | -6.49 | -29.01 | 88 |
| 35 | Connors RSI(2) · 1h | reversion | 69.59 | -30.41 | 317 | 39.1 | -14.16 | -6.79 | -14.71 | 85 |
| 36 | Daily: Momentum burst | daily | 68.38 | -31.62 | 41 | 14.6 | -32.50 | -4.26 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 67.89 | -32.11 | 283 | 26.9 | -26.54 | -5.00 | -34.54 | 196 |
| 38 | MACD zero-line · 1h | trend | 67.60 | -32.40 | 261 | 25.3 | -20.40 | -3.81 | -27.84 | 172 |
| 39 | Supertrend · 1h | trend | 66.90 | -33.10 | 284 | 23.2 | -29.39 | -4.73 | -34.41 | 197 |
| 40 | RSI momentum · 1h | momentum | 66.03 | -33.97 | 262 | 17.9 | -28.96 | -5.34 | -35.64 | 178 |
| 41 | Donchian 20/10 · 1h | breakout | 65.52 | -34.48 | 247 | 19.8 | -28.19 | -4.83 | -35.27 | 179 |
| 42 | EMA 20/50 cross · 1h | trend | 63.10 | -36.90 | 179 | 11.2 | -25.76 | -5.21 | -31.12 | 114 |
| 43 | Max aggression: 1-day momentum | meta | 62.59 | -37.41 | 46 | 30.4 | -28.24 | -0.78 | -55.29 | 34 |
| 44 | Max aggression: 5-day momentum | meta | 60.86 | -39.14 | 37 | 35.1 | -57.02 | -2.19 | -67.77 | 24 |
| 45 | Stochastic reversion · 1h | reversion | 60.64 | -39.36 | 612 | 38.1 | -38.31 | -3.85 | -42.14 | 442 |
| 46 | Heikin-Ashi · 1h | trend | 60.35 | -39.65 | 777 | 26.3 | -35.08 | -5.10 | -39.32 | 594 |
| 47 | ROC + volume · 1h | momentum | 59.64 | -40.36 | 617 | 28.5 | -32.12 | -4.85 | -39.87 | 313 |
| 48 | Triple EMA stack · 1h | trend | 59.36 | -40.64 | 240 | 15.4 | -29.24 | -5.85 | -34.16 | 150 |
| 49 | Hold BTC | benchmark | 58.33 | -41.67 | 7 | 14.3 | -45.63 | -5.21 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.45 | -42.55 | 398 | 14.3 | -32.00 | -5.42 | -38.21 | 284 |
| 51 | OBV trend · 1h | momentum | 56.85 | -43.15 | 466 | 19.7 | -38.04 | -8.09 | -41.13 | 210 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.34 | -8.77 | -61.33 | 651 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.46 | -8.28 | -55.96 | 596 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -33.77 | -98.92 | 5348 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.57 | -26.13 | -83.69 | 1334 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.31 | -36.44 | -92.39 | 2236 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.47 | -24.63 | -89.62 | 1798 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.75 | -28.09 | -88.88 | 2113 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.82 | -21.62 | -81.82 | 1727 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.47 | -37.92 | -97.51 | 3254 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.72 | -39.54 | -95.73 | 3190 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.06 | -31.99 | -92.06 | 2179 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.45 | -26.78 | -77.68 | 1473 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -48.20 | -99.73 | 6136 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.00 | -6.74 | -53.38 | 483 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.29 | -28.08 | -91.32 | 2372 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.85 | -31.61 | -92.85 | 2946 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -54.66 | -99.77 | 5792 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.29 | -35.67 | -92.32 | 2088 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.08 | -23.00 | -53.28 | 652 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.64 | -25.64 | -84.67 | 1863 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.85 | -8.94 | -58.54 | 1129 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.14 | -43.60 | -96.19 | 3039 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -41.06 | -4.66 | -44.58 | 211 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.56 | -6.44 | -50.26 | 479 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -49.95 | -99.18 | 4962 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.44 | -20.13 | -69.45 | 1216 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.78 | -36.46 | -93.79 | 2604 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.94 | -4.10 | -45.17 | 273 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.94 | -4.60 | -43.73 | 421 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.79 | -29.51 | -82.79 | 1546 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -54.30 | -99.74 | 6225 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.76 | -27.98 | -92.80 | 2473 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.71 | -22.20 | -86.93 | 1948 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.63 | -27.64 | -91.69 | 2087 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.42 | -46.07 | -98.42 | 3961 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.71 | -40.44 | -90.80 | 2211 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.34 | -29.16 | -68.34 | 802 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.94 | -16.63 | -65.15 | 1068 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.39 | -16.97 | -87.59 | 1817 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.29 | -44.32 | -98.29 | 4277 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -92.58 | -99.90 | 7818 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.80 | -4.43 | -42.06 | 194 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.58 | -5.02 | -44.36 | 257 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T08:00 | Stochastic reversion · 1h | buy | XRP-USD | 15.11 | — | entry signal |
| 2026-12-22T08:00 | Stochastic reversion · 1h | buy | ETH-USD | 15.11 | — | entry signal |
| 2026-12-22T08:00 | Stochastic reversion · 1h | buy | DOGE-USD | 15.11 | — | entry signal |
| 2026-12-22T05:30 | Bollinger breakout · 1h | sell | ETH-USD | 4.72 | -0.16 | stop-loss |
| 2026-12-22T05:30 | Bollinger breakout · 1h | sell | BTC-USD | 4.75 | -0.12 | stop-loss |
| 2026-12-22T05:30 | ADX DI cross · 1h | sell | BTC-USD | 4.90 | -0.13 | stop-loss |
| 2026-12-22T05:00 | ADX DI cross · 1h | sell | ETH-USD | 4.94 | -0.09 | exit signal |
| 2026-12-22T04:00 | Stochastic reversion · 1h | sell | XRP-USD | 15.12 | 0.08 | exit signal |
| 2026-12-22T04:00 | Stochastic reversion · 1h | sell | DOGE-USD | 15.16 | 0.19 | exit signal |
| 2026-12-22T04:00 | Bollinger breakout · 1h | buy | ETH-USD | 4.87 | — | entry signal |
| 2026-12-22T04:00 | Bollinger breakout · 1h | buy | BTC-USD | 4.87 | — | entry signal |
| 2026-12-22T04:00 | ADX DI cross · 1h | buy | ETH-USD | 5.03 | — | entry signal |
| 2026-12-22T04:00 | ADX DI cross · 1h | buy | BTC-USD | 5.03 | — | entry signal |
| 2026-12-22T04:00 | Supertrend · 1h | buy | BTC-USD | 2.91 | — | entry signal |
| 2026-12-22T03:00 | Stochastic reversion · 1h | sell | BTC-USD | 15.15 | 0.17 | exit signal |
| 2026-12-22T02:55 | Stochastic reversion · 1h | buy | XRP-USD | 3.03 | — | rebalance up |
| 2026-12-22T02:00 | VWAP reversion · 1h | sell | BTC-USD | 18.40 | -0.22 | exit signal |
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

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
