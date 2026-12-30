# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T16:30:05.000174+00:00 · 120314 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.86 (-24.14%)

Closed trades 387, win rate 40.3%, fees £9.42, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| PLTR | 15.16 | -0.02 |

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

Today: 23688 decisions in 2949 calls, $0.3061 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T16:30 | 3 / 15 / 12 | cash |  |
| Breezy | 2026-12-30T16:30 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-30T16:30 | 5 / 21 / 4 | MSTR 66% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.02 | 22.02 | 0 | — | 8.59 | 3.05 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.65 | 4.65 | 41 | 53.7 | -0.15 | 0.18 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.67 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.56 | 3.33 | -3.77 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.40 | 1.40 | 0 | — | 1.23 | 0.39 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 10 | Copy: Insider buying | copy | 99.56 | -0.44 | 96 | 45.8 | 13.45 | 2.11 | -12.34 | 75 |
| 11 | Hold SPY | benchmark | 98.97 | -1.03 | 0 | — | -4.78 | -1.03 | -10.53 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.50 | -3.50 | 260 | 34.6 | -5.65 | -5.28 | -6.43 | 39 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.11 | -4.89 | 0 | — | -5.00 | -0.88 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.91 | -5.09 | 416 | 36.1 | 5.65 | 1.58 | -7.47 | 212 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 83.34 | -16.66 | 719 | 35.9 | -7.61 | -2.17 | -11.06 | 468 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 83.02 | -16.98 | 122 | 25.4 | -7.44 | -1.96 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.15 | -19.85 | 28 | 21.4 | -11.79 | -3.15 | -14.53 | 16 |
| 24 | Trend pullback · 1h | trend | 78.86 | -21.14 | 165 | 21.2 | -13.40 | -4.80 | -13.78 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.62 | -22.38 | 3 | 0.0 | -13.31 | -1.33 | -27.14 | 1 |
| 26 | Agent | meta | 75.86 | -24.14 | 387 | 40.3 | -16.17 | -3.36 | -19.41 | 195 |
| 27 | Parabolic SAR · 1h | trend | 74.29 | -25.71 | 339 | 29.8 | -18.54 | -3.04 | -26.56 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.89 | -27.11 | 259 | 40.9 | -20.43 | -3.60 | -21.95 | 129 |
| 29 | Opening range 15m | breakout | 71.19 | -28.81 | 928 | 33.7 | -17.06 | -4.67 | -17.40 | 616 |
| 30 | Keltner breakout · 1h | breakout | 69.08 | -30.92 | 234 | 29.1 | -25.44 | -5.66 | -27.93 | 163 |
| 31 | ADX DI cross · 1h | trend | 68.91 | -31.09 | 390 | 23.1 | -26.80 | -4.35 | -31.43 | 288 |
| 32 | Volume breakout · 1h | breakout | 68.73 | -31.27 | 290 | 33.8 | -19.95 | -6.86 | -21.23 | 63 |
| 33 | Daily: Momentum burst | daily | 68.36 | -31.64 | 53 | 32.1 | -31.85 | -3.97 | -36.49 | 31 |
| 34 | Ichimoku · 1h | trend | 68.02 | -31.98 | 168 | 17.3 | -15.54 | -3.89 | -19.26 | 94 |
| 35 | Bollinger breakout · 1h | breakout | 66.62 | -33.38 | 329 | 28.3 | -23.80 | -4.58 | -28.88 | 207 |
| 36 | Donchian 55/20 · 1h | breakout | 65.85 | -34.15 | 152 | 15.1 | -25.21 | -6.03 | -26.13 | 95 |
| 37 | Supertrend · 1h | trend | 65.14 | -34.86 | 321 | 26.5 | -25.86 | -4.36 | -29.45 | 189 |
| 38 | RSI momentum · 1h | momentum | 64.82 | -35.18 | 289 | 21.8 | -27.06 | -5.00 | -31.59 | 172 |
| 39 | Connors RSI(2) · 1h | reversion | 64.54 | -35.46 | 378 | 38.6 | -17.08 | -9.48 | -17.14 | 128 |
| 40 | Hold BTC | benchmark | 62.94 | -37.06 | 7 | 14.3 | -39.97 | -3.65 | -49.44 | 1 |
| 41 | Donchian 20/10 · 1h | breakout | 62.81 | -37.19 | 287 | 23.7 | -24.66 | -4.58 | -28.36 | 187 |
| 42 | MACD zero-line · 1h | trend | 62.79 | -37.22 | 284 | 26.4 | -21.43 | -4.63 | -23.64 | 163 |
| 43 | Stochastic reversion · 1h | reversion | 60.73 | -39.27 | 661 | 39.8 | -29.97 | -2.93 | -37.07 | 422 |
| 44 | EMA 20/50 cross · 1h | trend | 60.37 | -39.63 | 191 | 11.0 | -23.99 | -5.30 | -25.35 | 110 |
| 45 | Max aggression: 1-day momentum | meta | 60.24 | -39.76 | 52 | 28.8 | -31.60 | -1.04 | -55.29 | 35 |
| 46 | Heikin-Ashi · 1h | trend | 58.65 | -41.35 | 839 | 26.5 | -36.34 | -5.47 | -37.29 | 612 |
| 47 | ROC + volume · 1h | momentum | 58.62 | -41.38 | 696 | 29.6 | -29.52 | -4.62 | -34.85 | 314 |
| 48 | Max aggression: 5-day momentum | meta | 58.61 | -41.40 | 40 | 35.0 | -42.77 | -1.32 | -60.88 | 23 |
| 49 | Triple EMA stack · 1h | trend | 57.44 | -42.56 | 276 | 17.0 | -25.12 | -5.17 | -28.14 | 155 |
| 50 | EMA 9/21 cross · 1h | trend | 56.32 | -43.68 | 431 | 17.2 | -24.51 | -4.11 | -29.29 | 259 |
| 51 | OBV trend · 1h | momentum | 54.48 | -45.52 | 537 | 21.6 | -33.95 | -7.55 | -35.28 | 234 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.80 | -8.50 | -58.23 | 621 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.73 | -7.92 | -53.45 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.58 | -31.89 | -98.58 | 5267 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.59 | -26.17 | -83.75 | 1344 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.54 | -37.34 | -92.59 | 2235 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.76 | -23.22 | -88.92 | 1767 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.50 | -26.63 | -88.73 | 2132 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.33 | -22.41 | -82.38 | 1769 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.34 | -37.20 | -97.39 | 3186 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.52 | -37.56 | -95.56 | 3196 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.42 | -30.58 | -91.43 | 2253 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.40 | -28.04 | -79.49 | 1479 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -45.76 | -99.66 | 6022 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.28 | -4.90 | -45.69 | 459 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.34 | -26.50 | -90.55 | 2325 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.11 | -34.93 | -93.13 | 2972 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.43 | -99.69 | 5636 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.46 | -33.21 | -91.59 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.07 | -23.45 | -54.16 | 646 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.01 | -24.37 | -84.06 | 1896 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.02 | -9.07 | -54.23 | 1118 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.59 | -42.57 | -95.61 | 2988 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.73 | -3.37 | -36.73 | 202 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.34 | -5.02 | -45.69 | 459 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -47.17 | -99.04 | 4849 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.69 | -18.77 | -68.16 | 1212 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.84 | -33.58 | -92.97 | 2582 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.83 | -3.71 | -39.68 | 385 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.51 | -4.90 | -46.29 | 228 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.64 | -26.36 | -80.81 | 1540 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.71 | -99.65 | 6073 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.63 | -28.28 | -92.66 | 2406 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.04 | -22.99 | -87.05 | 1938 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.61 | -27.88 | -91.63 | 2076 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.12 | -41.38 | -98.12 | 3864 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.19 | -38.44 | -90.20 | 2204 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.48 | -22.02 | -63.48 | 803 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.24 | -15.23 | -61.49 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.52 | -16.04 | -86.54 | 1823 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.05 | -42.53 | -98.05 | 4214 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -99.61 | -99.89 | 7681 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.10 | -5.11 | -42.39 | 189 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.69 | -4.60 | -42.93 | 250 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-30T16:30 | ADX DI cross · 1h | sell | AAPL | 8.58 | 0.03 | exit signal |
| 2026-12-30T16:30 | Supertrend · 1h | buy | TECL | 3.80 | — | rebalance up |
| 2026-12-30T16:30 | Supertrend · 1h | buy | SQQQ | 6.52 | — | entry signal |
| 2026-12-30T16:30 | Supertrend · 1h | buy | PLTR | 3.70 | — | rebalance up |
| 2026-12-30T16:30 | Supertrend · 1h | buy | MSTR | 3.75 | — | rebalance up |
| 2026-12-30T16:30 | Supertrend · 1h | buy | MSFT | 3.87 | — | rebalance up |
| 2026-12-30T16:30 | Supertrend · 1h | buy | ETHU | 3.63 | — | rebalance up |
| 2026-12-30T16:30 | Supertrend · 1h | buy | AMZN | 3.87 | — | rebalance up |
| 2026-12-30T16:30 | Supertrend · 1h | sell | UPRO | 2.63 | 0.20 | exit signal |
| 2026-12-30T16:30 | Supertrend · 1h | sell | SPY | 2.57 | 0.07 | exit signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
