# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T17:00:05.000170+00:00 · 120344 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.82 (-24.18%)

Closed trades 387, win rate 40.3%, fees £9.43, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.14 | -0.02 |
| PLTR | 15.14 | -0.04 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, PRLD 12%, TEAM 12%, DMRA 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-29)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.71 · VIX 15.55 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, PLTR 6.1, AMZN 6.0, TSLA 5.4, SPY 5.3, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 26409 decisions in 3039 calls, $0.3380 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T17:00 | 3 / 7 / 21 | cash |  |
| Breezy | 2026-12-30T17:00 | 0 / 24 / 7 | cash |  |
| Boozy | 2026-12-30T17:00 | 2 / 22 / 7 | COIN 70% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| CCI reversion | AMZN | 2.12 | +0.77% | 9 |
| Connors RSI(2) · 1h | AMD | 1.93 | +1.23% | 4 |
| Bollinger reversion | PLTR | 1.83 | +1.58% | 7 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.97 | 21.97 | 0 | — | 8.60 | 3.04 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.63 | 4.63 | 41 | 53.7 | -0.17 | 0.18 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.75 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.56 | 3.33 | -3.77 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.40 | 1.40 | 0 | — | 1.23 | 0.39 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 10 | Copy: Insider buying | copy | 99.45 | -0.55 | 96 | 45.8 | 13.21 | 2.07 | -12.34 | 75 |
| 11 | Hold SPY | benchmark | 98.94 | -1.06 | 0 | — | -4.66 | -1.04 | -10.53 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.47 | -3.52 | 260 | 34.6 | -5.68 | -5.30 | -6.43 | 39 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.03 | -4.97 | 0 | — | -5.08 | -0.90 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.86 | -5.14 | 416 | 36.1 | 5.58 | 1.56 | -7.47 | 212 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 83.34 | -16.66 | 719 | 35.9 | -7.62 | -2.17 | -11.06 | 468 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.89 | -17.11 | 122 | 25.4 | -7.62 | -2.01 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.07 | -19.93 | 28 | 21.4 | -11.81 | -3.17 | -14.53 | 16 |
| 24 | Trend pullback · 1h | trend | 78.84 | -21.16 | 165 | 21.2 | -13.34 | -4.78 | -13.75 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.65 | -22.35 | 3 | 0.0 | -12.78 | -1.33 | -26.90 | 1 |
| 26 | Agent | meta | 75.82 | -24.18 | 387 | 40.3 | -16.22 | -3.37 | -19.41 | 196 |
| 27 | Parabolic SAR · 1h | trend | 74.13 | -25.87 | 339 | 29.8 | -18.73 | -3.08 | -26.56 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.92 | -27.08 | 259 | 40.9 | -20.40 | -3.60 | -21.99 | 129 |
| 29 | Opening range 15m | breakout | 71.21 | -28.79 | 928 | 33.7 | -17.04 | -4.67 | -17.42 | 616 |
| 30 | Keltner breakout · 1h | breakout | 68.86 | -31.14 | 234 | 29.1 | -25.49 | -5.61 | -27.74 | 159 |
| 31 | ADX DI cross · 1h | trend | 68.81 | -31.18 | 390 | 23.1 | -23.75 | -4.00 | -28.47 | 280 |
| 32 | Volume breakout · 1h | breakout | 68.71 | -31.29 | 290 | 33.8 | -19.97 | -6.87 | -21.27 | 63 |
| 33 | Daily: Momentum burst | daily | 68.29 | -31.71 | 53 | 32.1 | -31.94 | -3.98 | -36.49 | 31 |
| 34 | Ichimoku · 1h | trend | 67.71 | -32.29 | 169 | 17.2 | -15.97 | -4.01 | -19.26 | 94 |
| 35 | Bollinger breakout · 1h | breakout | 66.51 | -33.49 | 329 | 28.3 | -24.06 | -4.62 | -28.98 | 207 |
| 36 | Donchian 55/20 · 1h | breakout | 65.82 | -34.18 | 152 | 15.1 | -25.25 | -6.04 | -26.19 | 95 |
| 37 | Supertrend · 1h | trend | 65.02 | -34.98 | 321 | 26.5 | -23.05 | -3.92 | -27.35 | 186 |
| 38 | RSI momentum · 1h | momentum | 64.62 | -35.38 | 290 | 21.7 | -27.38 | -5.07 | -31.64 | 172 |
| 39 | Connors RSI(2) · 1h | reversion | 64.48 | -35.52 | 378 | 38.6 | -17.15 | -9.53 | -17.23 | 128 |
| 40 | Hold BTC | benchmark | 62.73 | -37.27 | 7 | 14.3 | -39.94 | -3.68 | -49.25 | 1 |
| 41 | Donchian 20/10 · 1h | breakout | 62.65 | -37.35 | 288 | 23.6 | -24.89 | -4.63 | -28.38 | 187 |
| 42 | MACD zero-line · 1h | trend | 62.54 | -37.46 | 285 | 26.3 | -21.74 | -4.70 | -23.64 | 163 |
| 43 | Stochastic reversion · 1h | reversion | 60.62 | -39.38 | 661 | 39.8 | -29.99 | -2.93 | -37.10 | 420 |
| 44 | EMA 20/50 cross · 1h | trend | 60.33 | -39.67 | 191 | 11.0 | -24.45 | -5.43 | -25.75 | 112 |
| 45 | Max aggression: 1-day momentum | meta | 59.76 | -40.24 | 52 | 28.8 | -32.15 | -1.07 | -55.29 | 35 |
| 46 | Max aggression: 5-day momentum | meta | 58.60 | -41.40 | 40 | 35.0 | -42.77 | -1.32 | -60.88 | 23 |
| 47 | ROC + volume · 1h | momentum | 58.42 | -41.58 | 698 | 29.5 | -29.69 | -4.64 | -34.75 | 313 |
| 48 | Heikin-Ashi · 1h | trend | 58.40 | -41.60 | 839 | 26.5 | -36.04 | -5.41 | -37.29 | 602 |
| 49 | Triple EMA stack · 1h | trend | 57.25 | -42.75 | 276 | 17.0 | -25.15 | -5.18 | -28.14 | 155 |
| 50 | EMA 9/21 cross · 1h | trend | 56.23 | -43.77 | 431 | 17.2 | -24.51 | -4.12 | -29.15 | 258 |
| 51 | OBV trend · 1h | momentum | 54.39 | -45.61 | 537 | 21.6 | -34.24 | -7.61 | -35.54 | 234 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.95 | -8.17 | -57.39 | 623 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.99 | -7.98 | -53.75 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.59 | -31.91 | -98.59 | 5275 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.64 | -26.22 | -83.76 | 1344 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.54 | -37.20 | -92.58 | 2235 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.76 | -23.22 | -88.93 | 1766 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.55 | -26.60 | -88.75 | 2132 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.36 | -22.41 | -82.37 | 1768 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.33 | -37.20 | -97.39 | 3182 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.54 | -37.51 | -95.57 | 3195 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.49 | -30.74 | -91.49 | 2256 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.53 | -28.34 | -79.58 | 1478 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -45.91 | -99.65 | 6020 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.40 | -4.93 | -45.59 | 460 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.35 | -26.50 | -90.55 | 2324 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.14 | -34.97 | -93.15 | 2975 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.47 | -99.69 | 5640 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.46 | -33.21 | -91.59 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.97 | -23.45 | -54.16 | 645 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.98 | -24.36 | -84.03 | 1894 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.13 | -9.10 | -54.30 | 1118 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.61 | -42.58 | -95.61 | 2991 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.20 | -4.21 | -34.94 | 209 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.69 | -5.11 | -45.65 | 458 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -47.28 | -99.03 | 4850 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.69 | -18.77 | -68.16 | 1212 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.83 | -33.58 | -92.97 | 2580 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.45 | -3.81 | -39.68 | 384 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.51 | -4.90 | -46.29 | 228 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.63 | -26.36 | -80.82 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.79 | -99.65 | 6071 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.61 | -28.27 | -92.65 | 2397 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.05 | -23.09 | -87.07 | 1938 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.65 | -28.02 | -91.65 | 2093 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.11 | -41.45 | -98.12 | 3863 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.21 | -38.46 | -90.22 | 2204 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.43 | -21.99 | -63.43 | 803 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.27 | -15.23 | -61.52 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.62 | -16.07 | -86.62 | 1827 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.05 | -42.59 | -98.05 | 4212 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -99.81 | -99.89 | 7681 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.63 | -5.33 | -41.97 | 189 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.10 | -4.38 | -43.02 | 254 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T17:00 | Donchian 20/10 · 1h | sell | SOL-USD | 8.92 | -0.15 | exit signal |
| 2026-12-30T17:00 | RSI momentum · 1h | buy | ETH-USD | 3.88 | — | rebalance up |
| 2026-12-30T17:00 | RSI momentum · 1h | buy | BTC-USD | 4.29 | — | rebalance up |
| 2026-12-30T17:00 | RSI momentum · 1h | buy | BITX | 4.22 | — | rebalance up |
| 2026-12-30T17:00 | RSI momentum · 1h | sell | SOL-USD | 5.30 | -0.09 | exit signal |
| 2026-12-30T17:00 | ROC + volume · 1h | sell | XRP-USD | 5.31 | -0.10 | exit signal |
| 2026-12-30T17:00 | Ichimoku · 1h | sell | SOL-USD | 16.69 | -0.29 | exit signal |
| 2026-12-30T17:00 | MACD zero-line · 1h | sell | SOL-USD | 15.56 | -0.24 | exit signal |
| 2026-12-30T16:50 | ROC + volume · 1h | sell | SOL-USD | 5.30 | -0.09 | stop-loss |
| 2026-12-30T16:45 | Agent | buy | AMZN | 15.17 | — | following CCI reversion |
| 2026-12-30T16:30 | Connors RSI(2) · 1h | buy | UPRO | 16.14 | — | entry signal |
| 2026-12-30T16:30 | Connors RSI(2) · 1h | buy | SPY | 16.14 | — | entry signal |
| 2026-12-30T16:30 | Donchian 55/20 · 1h | buy | PLTR | 6.76 | — | rebalance up |
| 2026-12-30T16:30 | Donchian 55/20 · 1h | buy | NVDA | 7.17 | — | rebalance up |
| 2026-12-30T16:30 | Donchian 55/20 · 1h | buy | AMZN | 9.96 | — | rebalance up |
| 2026-12-30T16:30 | Donchian 55/20 · 1h | sell | UPRO | 8.17 | 0.01 | exit signal |
| 2026-12-30T16:30 | Donchian 55/20 · 1h | sell | TQQQ | 8.11 | 0.02 | exit signal |
| 2026-12-30T16:30 | Donchian 55/20 · 1h | sell | SPY | 6.14 | 0.04 | exit signal |
| 2026-12-30T16:30 | Donchian 55/20 · 1h | sell | QQQ | 8.25 | 0.04 | exit signal |
| 2026-12-30T16:30 | Donchian 20/10 · 1h | buy | SQQQ | 8.44 | — | entry signal |
| 2026-12-30T16:30 | Donchian 20/10 · 1h | buy | BTC-USD | 5.79 | — | rebalance up |
| 2026-12-30T16:30 | Donchian 20/10 · 1h | sell | SOL-USD | 3.40 | -0.05 | rebalance down |
| 2026-12-30T16:30 | Donchian 20/10 · 1h | sell | PLTR | 3.72 | 0.13 | rebalance down |
| 2026-12-30T16:30 | Donchian 20/10 · 1h | sell | ETH-USD | 3.56 | -0.02 | rebalance down |
| 2026-12-30T16:30 | Donchian 20/10 · 1h | sell | AMZN | 3.55 | 0.02 | rebalance down |
| 2026-12-30T16:30 | OBV trend · 1h | sell | AMD | 6.03 | -0.09 | exit signal |
| 2026-12-30T16:30 | RSI momentum · 1h | buy | PLTR | 4.50 | — | rebalance up |
| 2026-12-30T16:30 | RSI momentum · 1h | buy | MSFT | 4.39 | — | rebalance up |
| 2026-12-30T16:30 | RSI momentum · 1h | buy | ETHU | 4.41 | — | rebalance up |
| 2026-12-30T16:30 | RSI momentum · 1h | buy | AMZN | 4.72 | — | rebalance up |
| 2026-12-30T16:30 | RSI momentum · 1h | sell | UPRO | 3.40 | 0.26 | exit signal |
| 2026-12-30T16:30 | RSI momentum · 1h | sell | SPY | 3.28 | 0.09 | exit signal |
| 2026-12-30T16:30 | RSI momentum · 1h | sell | QQQ | 3.26 | 0.06 | exit signal |
| 2026-12-30T16:30 | ROC + volume · 1h | sell | TECL | 5.27 | -0.11 | exit signal |
| 2026-12-30T16:30 | Trend pullback · 1h | sell | TQQQ | 19.73 | -0.44 | exit signal |
| 2026-12-30T16:30 | Heikin-Ashi · 1h | buy | PLTR | 14.67 | — | entry signal |
| 2026-12-30T16:30 | Heikin-Ashi · 1h | buy | ETHU | 14.67 | — | entry signal |
| 2026-12-30T16:30 | Heikin-Ashi · 1h | buy | BITX | 14.67 | — | entry signal |
| 2026-12-30T16:30 | ADX DI cross · 1h | buy | SQQQ | 11.49 | — | entry signal |
| 2026-12-30T16:30 | ADX DI cross · 1h | sell | SPY | 9.85 | 0.04 | exit signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
