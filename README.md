# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T17:40:05.000109+00:00 · 101861 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.76 (-25.24%)

Closed trades 352, win rate 39.5%, fees £8.82, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-17 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-16)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 23.77 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 6.8, PLTR 6.2, META 6.0, AMD 2.4, LABU 1.3, TQQQ 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 29943 decisions in 3150 calls, $0.3780 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T17:40 | 3 / 18 / 9 | cash |  |
| Breezy | 2026-12-17T17:40 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-17T17:40 | 7 / 21 / 2 | COIN 59% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| VWAP reversion | BITX | 2.14 | +2.02% | 5 |
| MFI reversion | BITX | 1.95 | +10.37% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.55 | 15.55 | 0 | — | 6.25 | 1.93 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.42 | 12.42 | 51 | 41.2 | 8.29 | 1.80 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.60 | 4.60 | 36 | 52.8 | -2.47 | -0.15 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.74 | 3.74 | 284 | 33.1 | 13.53 | 3.91 | -4.07 | 229 |
| 5 | Three white soldiers · 1h | momentum | 102.96 | 2.96 | 35 | 25.7 | 7.33 | 2.14 | -4.14 | 22 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.94 | -0.06 | 85 | 44.7 | 1.77 | 0.46 | -13.58 | 68 |
| 9 | Daily: SMA 20/50 cross · AAPL | daily | 99.90 | -0.10 | 0 | — | -3.95 | -0.93 | -10.18 | 0 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 98.91 | -1.09 | 0 | — | -0.05 | 0.14 | -11.91 | 1 |
| 11 | Hold SPY | benchmark | 96.50 | -3.50 | 0 | — | -6.13 | -1.37 | -11.08 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -1.98 | -1.81 | -3.80 | 1 |
| 13 | Agent (rotation) | meta | 95.07 | -4.93 | 353 | 32.6 | -7.99 | -1.34 | -12.37 | 234 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.05 | -6.95 | 57 | 24.6 | -12.83 | -1.74 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 92.84 | -7.16 | 225 | 32.4 | -3.50 | -2.01 | -7.39 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.55 | -7.45 | 0 | — | -8.05 | -1.48 | -14.21 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.35 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -5.84 | -1.75 | -11.12 | 1 |
| 19 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -9.41 | -6.19 | -10.56 | 24 |
| 20 | Opening range 30m | breakout | 85.79 | -14.21 | 619 | 35.2 | -4.20 | -1.18 | -10.11 | 504 |
| 21 | Squeeze breakout · 1h | breakout | 83.47 | -16.53 | 101 | 19.8 | -11.03 | -3.32 | -15.22 | 64 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.80 | -0.83 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -7.68 | -2.18 | -11.73 | 89 |
| 24 | Daily: Bullish score | daily | 78.16 | -21.84 | 27 | 22.2 | -13.89 | -3.60 | -15.75 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 76.85 | -23.15 | 3 | 0.0 | -9.10 | -0.81 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 76.08 | -23.93 | 288 | 28.8 | -23.68 | -3.91 | -33.23 | 201 |
| 27 | Opening range 15m | breakout | 75.47 | -24.53 | 810 | 32.7 | -14.66 | -3.90 | -18.79 | 661 |
| 28 | Agent | meta | 74.76 | -25.24 | 352 | 39.5 | -19.81 | -4.21 | -23.45 | 214 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 73.80 | -26.20 | 240 | 34.2 | -16.96 | -7.42 | -18.47 | 65 |
| 31 | Connors RSI(2) · 1h | reversion | 71.86 | -28.14 | 294 | 39.5 | -14.08 | -6.95 | -14.08 | 70 |
| 32 | Keltner breakout · 1h | breakout | 71.19 | -28.81 | 183 | 24.6 | -25.81 | -5.44 | -29.84 | 152 |
| 33 | ADX DI cross · 1h | trend | 69.26 | -30.74 | 345 | 20.3 | -37.64 | -6.03 | -42.30 | 303 |
| 34 | Donchian 55/20 · 1h | breakout | 69.05 | -30.95 | 121 | 13.2 | -30.32 | -7.72 | -32.46 | 87 |
| 35 | Ichimoku · 1h | trend | 67.90 | -32.10 | 145 | 14.5 | -25.61 | -6.96 | -26.13 | 92 |
| 36 | Bollinger breakout · 1h | breakout | 66.53 | -33.47 | 266 | 24.8 | -31.02 | -6.16 | -36.78 | 203 |
| 37 | MACD zero-line · 1h | trend | 66.35 | -33.65 | 246 | 21.5 | -24.67 | -4.72 | -30.18 | 182 |
| 38 | Max aggression: 1-day momentum | meta | 65.95 | -34.05 | 45 | 28.9 | -47.60 | -2.13 | -61.17 | 35 |
| 39 | Supertrend · 1h | trend | 65.91 | -34.09 | 275 | 21.5 | -31.69 | -4.98 | -37.87 | 211 |
| 40 | Daily: Momentum burst | daily | 65.69 | -34.31 | 41 | 14.6 | -34.05 | -4.46 | -38.38 | 31 |
| 41 | RSI momentum · 1h | momentum | 64.70 | -35.30 | 252 | 16.7 | -36.60 | -6.72 | -41.19 | 189 |
| 42 | Donchian 20/10 · 1h | breakout | 64.35 | -35.65 | 237 | 19.4 | -32.20 | -5.57 | -37.90 | 187 |
| 43 | Max aggression: 5-day momentum | meta | 63.07 | -36.93 | 36 | 33.3 | -58.45 | -2.42 | -70.02 | 24 |
| 44 | EMA 20/50 cross · 1h | trend | 62.22 | -37.78 | 172 | 9.9 | -33.24 | -7.11 | -36.69 | 114 |
| 45 | Stochastic reversion · 1h | reversion | 62.19 | -37.81 | 594 | 37.7 | -35.45 | -3.47 | -41.72 | 446 |
| 46 | Heikin-Ashi · 1h | trend | 60.05 | -39.95 | 736 | 24.6 | -39.94 | -6.04 | -44.74 | 613 |
| 47 | Hold BTC | benchmark | 59.33 | -40.67 | 7 | 14.3 | -43.18 | -4.75 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 58.66 | -41.34 | 226 | 13.7 | -35.83 | -7.45 | -38.73 | 157 |
| 49 | ROC + volume · 1h | momentum | 58.35 | -41.65 | 586 | 27.1 | -37.21 | -5.45 | -43.30 | 326 |
| 50 | OBV trend · 1h | momentum | 56.98 | -43.02 | 439 | 18.9 | -44.44 | -8.66 | -46.89 | 216 |
| 51 | EMA 9/21 cross · 1h | trend | 56.32 | -43.68 | 384 | 13.5 | -36.67 | -6.30 | -41.51 | 286 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.78 | -8.53 | -61.76 | 667 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.67 | -8.17 | -57.84 | 592 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.02 | -35.18 | -99.08 | 5454 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.58 | -24.51 | -83.90 | 1349 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.64 | -36.25 | -92.98 | 2263 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.25 | -23.81 | -89.94 | 1810 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.22 | -28.54 | -89.68 | 2129 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.54 | -22.59 | -84.28 | 1721 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.57 | -38.86 | -97.68 | 3286 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.87 | -39.35 | -95.95 | 3185 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.34 | -31.50 | -92.42 | 2134 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.51 | -27.36 | -79.34 | 1485 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -50.02 | -99.73 | 6101 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -50.14 | -7.03 | -54.60 | 509 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.68 | -28.13 | -92.13 | 2403 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.02 | -32.44 | -93.05 | 2900 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.22 | -99.77 | 5787 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.14 | -35.83 | -92.18 | 2101 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.81 | -20.79 | -52.17 | 646 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.20 | -22.88 | -82.67 | 1820 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.65 | -9.75 | -62.23 | 1157 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.60 | -46.01 | -96.63 | 3050 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.98 | -3.78 | -43.37 | 222 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.59 | -5.44 | -48.15 | 491 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.40 | -99.15 | 4956 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.85 | -20.52 | -70.27 | 1225 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.19 | -37.21 | -94.22 | 2631 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.05 | -3.57 | -45.17 | 267 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.41 | -3.93 | -42.36 | 435 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.30 | -28.63 | -82.53 | 1558 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.84 | -99.74 | 6257 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.52 | -28.13 | -92.64 | 2484 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.20 | -21.68 | -86.48 | 1937 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.35 | -27.95 | -91.64 | 2085 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -45.85 | -98.34 | 3939 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.42 | -38.51 | -90.71 | 2206 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.88 | -26.72 | -66.88 | 806 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.65 | -16.44 | -66.76 | 1080 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.30 | -16.25 | -86.70 | 1817 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -43.72 | -98.24 | 4306 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.61 | -99.92 | 7901 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.72 | -4.52 | -42.06 | 199 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.00 | -4.68 | -44.88 | 281 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T17:30 | Stochastic reversion · 1h | buy | SQQQ | 15.56 | — | entry signal |
| 2026-12-17T17:30 | Ichimoku · 1h | buy | AMZN | 3.51 | — | entry signal |
| 2026-12-17T17:30 | Ichimoku · 1h | sell | META | 3.51 | 0.03 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | UPRO | 1.84 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | TQQQ | 3.90 | — | entry |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | TECL | 3.90 | — | entry |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | SPY | 3.90 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | QQQ | 3.90 | — | entry |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | NVDA | 3.90 | — | entry |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | GOOGL | 3.90 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | AMZN | 3.90 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | XRP-USD | 4.32 | 0.08 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | SOL-USD | 4.33 | 0.08 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | PLTR | 4.26 | 0.17 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | ETH-USD | 4.43 | 0.14 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | DOGE-USD | 3.64 | 0.18 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | BTC-USD | 3.85 | 0.07 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | AMD | 4.34 | 0.45 | rebalance down |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | TNA | 2.45 | — | entry signal |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | TECL | 2.45 | — | entry |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | SPY | 2.45 | — | entry |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | QQQ | 2.45 | — | entry |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | MSFT | 2.45 | — | entry signal |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | IWM | 2.45 | — | entry signal |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | GOOGL | 2.45 | — | entry |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | ETHU | 2.45 | — | entry signal |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | buy | AMZN | 2.45 | — | entry |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | sell | TSLA | 3.06 | 0.13 | rebalance down |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | sell | SOL-USD | 3.16 | 0.06 | rebalance down |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | sell | META | 3.18 | 0.15 | rebalance down |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | sell | ETH-USD | 3.23 | 0.10 | rebalance down |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | sell | DOGE-USD | 3.24 | 0.11 | rebalance down |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | sell | BTC-USD | 3.14 | 0.05 | rebalance down |
| 2026-12-17T17:30 | EMA 9/21 cross · 1h | sell | AMD | 3.17 | 0.33 | rebalance down |
| 2026-12-17T17:05 | Agent | sell | BITX | 15.05 | 0.12 | selected signal exited |
| 2026-12-17T17:00 | Agent | buy | BITX | 14.93 | — | following VWAP reversion, MFI reversion |
| 2026-12-17T17:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 1.51 | — | entry |
| 2026-12-17T17:00 | Heikin-Ashi · 1h | sell | BTC-USD | 1.51 | 0.01 | exit signal |
| 2026-12-17T16:55 | Agent | sell | BITX | 14.94 | 0.01 | selected signal exited |
| 2026-12-17T16:50 | Agent | buy | BITX | 14.92 | — | following VWAP reversion, MFI reversion |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 17:40:05.000109+00:00 -> 2026-12-17 17:50:05.000109+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
