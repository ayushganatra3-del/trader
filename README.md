# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-29T05:41:05.000141+00:00 · 118249 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.08 (-23.92%)

Closed trades 379, win rate 40.4%, fees £9.26, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-29 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, PRLD 12%, DMRA 12%, TEAM 12%, CMCT 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-28)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.02 · VIX 15.43 · last follow-through day 2026-11-11

Best bullish scores: META 6.6, AMZN 6.1, PLTR 6.0, SPY 5.8, TSLA 5.4, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 5100 decisions in 1020 calls, $0.0712 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-29T05:41 | 2 / 2 / 1 | SOL-USD 17% |  |
| Breezy | 2026-12-29T05:41 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-29T05:41 | 3 / 1 / 1 | ETH-USD 74% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | AMZN | 2.46 | +0.84% | 6 |
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| CCI reversion | PLTR | 2.03 | +0.68% | 7 |
| Stochastic reversion | PLTR | 2.00 | +1.46% | 7 |
| Williams %R | PLTR | 1.97 | +0.77% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.02 | 21.02 | 0 | — | 8.30 | 2.94 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 11.57 | 2.51 | -4.61 | 18 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.74 | -0.13 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 11.34 | 3.24 | -3.77 | 197 |
| 6 | Copy: Insider buying | copy | 102.69 | 2.69 | 95 | 46.3 | 17.84 | 2.73 | -12.34 | 73 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.80 | 1.80 | 0 | — | 2.98 | 0.73 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.08 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.51 | -0.49 | 0 | — | -4.16 | -0.90 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 97.01 | -2.99 | 256 | 35.2 | -5.58 | -5.19 | -6.81 | 37 |
| 13 | Agent (rotation) | meta | 95.77 | -4.23 | 410 | 36.6 | 2.70 | 0.85 | -8.90 | 219 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.31 | -4.69 | 0 | — | -6.80 | -1.24 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 64 | 26.6 | -10.44 | -1.24 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.14 | -14.86 | 117 | 26.5 | -5.11 | -1.32 | -11.85 | 62 |
| 20 | Opening range 30m | breakout | 83.40 | -16.60 | 714 | 36.0 | -8.91 | -2.50 | -11.06 | 484 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.60 | -19.40 | 180 | 42.2 | -2.18 | -0.62 | -7.24 | 84 |
| 23 | Daily: Bullish score | daily | 79.96 | -20.04 | 28 | 21.4 | -12.15 | -3.03 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.74 | -20.26 | 160 | 21.9 | -13.82 | -4.93 | -15.01 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.63 | -21.37 | 3 | 0.0 | -10.89 | -1.18 | -27.46 | 1 |
| 26 | Agent | meta | 76.08 | -23.92 | 379 | 40.4 | -16.71 | -3.49 | -19.43 | 191 |
| 27 | Parabolic SAR · 1h | trend | 74.89 | -25.11 | 332 | 29.2 | -19.09 | -3.13 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.79 | -27.21 | 253 | 40.7 | -21.83 | -3.87 | -22.63 | 127 |
| 29 | Opening range 15m | breakout | 71.96 | -28.04 | 919 | 33.9 | -18.69 | -4.85 | -19.65 | 631 |
| 30 | ADX DI cross · 1h | trend | 70.03 | -29.97 | 377 | 22.3 | -26.33 | -4.16 | -33.10 | 284 |
| 31 | Keltner breakout · 1h | breakout | 69.95 | -30.05 | 230 | 28.3 | -25.52 | -5.59 | -27.69 | 159 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.92 | -6.64 | -21.20 | 65 |
| 33 | Ichimoku · 1h | trend | 68.85 | -31.15 | 163 | 16.6 | -14.96 | -3.71 | -19.26 | 92 |
| 34 | Bollinger breakout · 1h | breakout | 68.20 | -31.80 | 319 | 28.5 | -22.63 | -4.29 | -29.73 | 202 |
| 35 | Daily: Momentum burst | daily | 68.19 | -31.80 | 52 | 30.8 | -31.17 | -4.24 | -37.58 | 34 |
| 36 | Donchian 55/20 · 1h | breakout | 66.81 | -33.19 | 141 | 12.8 | -24.25 | -5.78 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.65 | -34.35 | 310 | 24.8 | -28.76 | -4.62 | -33.19 | 203 |
| 38 | RSI momentum · 1h | momentum | 65.36 | -34.65 | 275 | 19.6 | -24.62 | -4.49 | -30.26 | 169 |
| 39 | Connors RSI(2) · 1h | reversion | 65.22 | -34.78 | 367 | 39.0 | -18.40 | -9.04 | -19.18 | 120 |
| 40 | MACD zero-line · 1h | trend | 64.16 | -35.84 | 281 | 26.7 | -25.68 | -5.22 | -28.80 | 172 |
| 41 | Donchian 20/10 · 1h | breakout | 63.79 | -36.21 | 274 | 23.0 | -24.74 | -4.60 | -29.39 | 184 |
| 42 | Hold BTC | benchmark | 63.21 | -36.79 | 7 | 14.3 | -39.31 | -3.94 | -49.74 | 1 |
| 43 | Max aggression: 1-day momentum | meta | 63.08 | -36.92 | 50 | 30.0 | -29.38 | -0.89 | -55.29 | 35 |
| 44 | Max aggression: 5-day momentum | meta | 61.40 | -38.60 | 38 | 34.2 | -40.34 | -1.17 | -60.88 | 22 |
| 45 | Stochastic reversion · 1h | reversion | 61.26 | -38.74 | 651 | 39.6 | -34.29 | -3.31 | -40.18 | 435 |
| 46 | EMA 20/50 cross · 1h | trend | 61.18 | -38.82 | 189 | 11.1 | -21.68 | -4.81 | -24.43 | 107 |
| 47 | ROC + volume · 1h | momentum | 60.04 | -39.96 | 677 | 29.7 | -30.64 | -4.71 | -38.14 | 324 |
| 48 | Heikin-Ashi · 1h | trend | 59.79 | -40.21 | 822 | 26.8 | -36.40 | -5.34 | -38.34 | 614 |
| 49 | Triple EMA stack · 1h | trend | 57.81 | -42.19 | 263 | 15.6 | -28.30 | -6.35 | -31.31 | 154 |
| 50 | EMA 9/21 cross · 1h | trend | 56.92 | -43.08 | 417 | 15.8 | -24.62 | -3.87 | -30.59 | 261 |
| 51 | OBV trend · 1h | momentum | 55.28 | -44.72 | 509 | 21.4 | -33.51 | -7.43 | -35.42 | 220 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.53 | -8.35 | -59.98 | 621 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.98 | -8.09 | -56.26 | 584 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.59 | -31.23 | -98.59 | 5322 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.38 | -25.45 | -83.71 | 1348 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.31 | -37.30 | -92.34 | 2238 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.04 | -22.48 | -88.11 | 1749 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.12 | -26.43 | -88.12 | 2132 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.32 | -21.92 | -81.37 | 1731 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.18 | -36.00 | -97.19 | 3205 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.41 | -37.34 | -95.42 | 3212 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.29 | -31.50 | -91.29 | 2265 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.75 | -27.77 | -78.75 | 1471 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -44.04 | -99.65 | 5987 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -38.89 | -5.20 | -45.71 | 464 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.98 | -26.09 | -90.01 | 2341 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -34.48 | -93.09 | 2943 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -48.92 | -99.68 | 5641 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.13 | -31.97 | -91.13 | 2080 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.94 | -23.02 | -54.04 | 646 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.74 | -23.64 | -83.74 | 1902 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.47 | -9.31 | -56.58 | 1134 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.52 | -41.75 | -95.52 | 3000 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.56 | -3.51 | -37.77 | 196 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.05 | -5.64 | -49.36 | 472 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -45.47 | -99.01 | 4812 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -66.66 | -18.40 | -66.79 | 1228 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.73 | -33.23 | -92.75 | 2612 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.40 | -3.93 | -40.44 | 399 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.13 | -4.59 | -45.92 | 233 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.38 | -26.15 | -80.44 | 1548 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -45.56 | -99.64 | 6056 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.34 | -27.46 | -92.35 | 2362 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.74 | -22.73 | -86.84 | 1917 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.49 | -27.39 | -91.57 | 2056 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -40.22 | -98.10 | 3844 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.15 | -38.15 | -90.17 | 2211 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.84 | -21.57 | -63.85 | 817 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.76 | -15.16 | -61.04 | 1070 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.80 | -15.83 | -85.86 | 1746 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.06 | -40.34 | -98.07 | 4189 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -89.33 | -99.89 | 7720 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.10 | -4.53 | -42.24 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.65 | -4.97 | -44.29 | 260 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-29T05:00 | Agent (rotation) | buy | DOGE-USD | 7.98 | — | entry |
| 2026-12-29T05:00 | Squeeze breakout · 1h | buy | DOGE-USD | 21.28 | — | entry signal |
| 2026-12-29T05:00 | RSI momentum · 1h | buy | BTC-USD | 1.55 | — | entry signal |
| 2026-12-29T05:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 2.20 | — | entry signal |
| 2026-12-29T04:00 | Supertrend · 1h | buy | SOL-USD | 3.65 | — | entry signal |
| 2026-12-29T04:00 | MACD zero-line · 1h | buy | BTC-USD | 16.04 | — | entry signal |
| 2026-12-29T02:00 | MACD zero-line · 1h | buy | SOL-USD | 16.01 | — | entry signal |
| 2026-12-29T02:00 | MACD zero-line · 1h | buy | ETH-USD | 16.01 | — | entry signal |
| 2026-12-29T01:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 2.99 | — | entry signal |
| 2026-12-29T00:00 | Agent (rotation) | buy | SOL-USD | 7.98 | — | entry |
| 2026-12-29T00:00 | Stochastic reversion · 1h | sell | DOGE-USD | 15.36 | 0.03 | exit signal |
| 2026-12-29T00:00 | VWAP reversion · 1h | sell | XRP-USD | 18.17 | -0.02 | exit signal |
| 2026-12-29T00:00 | Squeeze breakout · 1h | buy | SOL-USD | 21.29 | — | entry signal |
| 2026-12-29T00:00 | Bollinger breakout · 1h | buy | ETH-USD | 11.37 | — | entry signal |
| 2026-12-29T00:00 | Bollinger breakout · 1h | buy | BTC-USD | 11.37 | — | entry signal |
| 2026-12-29T00:00 | Donchian 20/10 · 1h | buy | SOL-USD | 4.26 | — | entry signal |
| 2026-12-29T00:00 | Donchian 20/10 · 1h | buy | ETH-USD | 4.26 | — | entry signal |
| 2026-12-29T00:00 | Donchian 20/10 · 1h | buy | BTC-USD | 4.26 | — | entry signal |
| 2026-12-29T00:00 | RSI momentum · 1h | buy | SOL-USD | 3.63 | — | entry signal |
| 2026-12-29T00:00 | RSI momentum · 1h | buy | ETH-USD | 3.63 | — | entry signal |
| 2026-12-29T00:00 | Supertrend · 1h | buy | ETH-USD | 3.86 | — | entry signal |
| 2026-12-29T00:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 3.16 | — | entry signal |
| 2026-12-29T00:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 3.16 | — | entry signal |
| 2026-12-28T23:00 | Stochastic reversion · 1h | buy | DOGE-USD | 5.38 | — | rebalance up |
| 2026-12-28T23:00 | Stochastic reversion · 1h | sell | XRP-USD | 10.27 | -0.05 | exit signal |
| 2026-12-28T21:01 | Stochastic reversion · 1h | sell | ETH-USD | 12.28 | 0.12 | exit signal |
| 2026-12-28T21:01 | ROC + volume · 1h | buy | SOL-USD | 4.00 | — | entry signal |
| 2026-12-28T20:55 | Day trade: Stocks in Play ORB | sell | SOXL | 24.94 | 0.83 | target is flat |
| 2026-12-28T20:55 | Agent (aggressive) | sell | AMZN | 40.27 | -0.07 | selected signal exited |
| 2026-12-28T20:55 | Agent | sell | MSTR | 15.12 | -0.12 | selected signal exited |
| 2026-12-28T20:55 | Agent | sell | AMZN | 15.21 | -0.03 | selected signal exited |
| 2026-12-28T20:55 | Opening range 30m | sell | UPRO | 7.54 | 0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | TQQQ | 7.59 | 0.03 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | TECL | 7.62 | 0.09 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | SPY | 7.55 | -0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | SOXL | 7.76 | 0.30 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | QQQ | 7.56 | 0.01 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | PLTR | 7.56 | -0.00 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | NVDA | 7.60 | 0.09 | end-of-day flatten |
| 2026-12-28T20:55 | Opening range 30m | sell | GOOGL | 6.91 | -0.03 | end-of-day flatten |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
