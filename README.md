# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T18:30:05.000137+00:00 · 120432 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.83 (-24.17%)

Closed trades 389, win rate 40.4%, fees £9.45, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| PLTR | 15.14 | -0.03 |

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

Today: 34347 decisions in 3303 calls, $0.4309 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T18:30 | 2 / 20 / 9 | cash |  |
| Breezy | 2026-12-30T18:30 | 0 / 27 / 4 | cash |  |
| Boozy | 2026-12-30T18:30 | 5 / 26 / 0 | MSTR 79% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.25 | 22.25 | 0 | — | 8.84 | 3.05 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.85 | 5.85 | 41 | 53.7 | 0.80 | 0.31 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.78 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.56 | 3.33 | -3.77 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.59 | 1.59 | 0 | — | 1.23 | 0.39 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 10 | Copy: Insider buying | copy | 99.74 | -0.26 | 96 | 45.8 | 13.46 | 2.11 | -12.34 | 75 |
| 11 | Hold SPY | benchmark | 98.87 | -1.13 | 0 | — | -5.10 | -1.09 | -10.53 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.71 | -5.33 | -6.43 | 38 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.02 | -4.98 | 0 | — | -5.46 | -0.98 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.41 | 1.51 | -7.47 | 212 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 83.58 | -16.41 | 719 | 35.9 | -7.39 | -2.10 | -11.06 | 468 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.06 | -2.11 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 79.77 | -20.23 | 28 | 21.4 | -12.43 | -3.31 | -14.53 | 16 |
| 24 | Trend pullback · 1h | trend | 78.60 | -21.40 | 167 | 21.0 | -12.76 | -4.51 | -13.24 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.32 | -22.68 | 3 | 0.0 | -13.12 | -1.40 | -26.90 | 1 |
| 26 | Agent | meta | 75.83 | -24.17 | 389 | 40.4 | -16.75 | -3.49 | -19.82 | 199 |
| 27 | Parabolic SAR · 1h | trend | 73.84 | -26.16 | 342 | 29.5 | -18.84 | -3.09 | -26.56 | 193 |
| 28 | VWAP reversion · 1h | reversion | 72.67 | -27.33 | 261 | 40.6 | -19.73 | -3.46 | -21.71 | 127 |
| 29 | Opening range 15m | breakout | 71.41 | -28.59 | 929 | 33.7 | -16.90 | -4.63 | -17.42 | 616 |
| 30 | Volume breakout · 1h | breakout | 68.60 | -31.40 | 290 | 33.8 | -20.14 | -6.93 | -21.45 | 63 |
| 31 | Keltner breakout · 1h | breakout | 68.58 | -31.42 | 236 | 28.8 | -24.72 | -5.36 | -27.64 | 162 |
| 32 | ADX DI cross · 1h | trend | 68.55 | -31.45 | 392 | 23.0 | -23.87 | -4.00 | -28.47 | 278 |
| 33 | Daily: Momentum burst | daily | 68.27 | -31.73 | 53 | 32.1 | -30.57 | -3.99 | -36.09 | 31 |
| 34 | Ichimoku · 1h | trend | 67.29 | -32.71 | 170 | 17.1 | -14.12 | -3.56 | -19.94 | 91 |
| 35 | Bollinger breakout · 1h | breakout | 66.32 | -33.68 | 332 | 28.0 | -24.33 | -4.68 | -28.88 | 208 |
| 36 | Donchian 55/20 · 1h | breakout | 65.60 | -34.40 | 154 | 16.2 | -25.60 | -6.12 | -26.56 | 95 |
| 37 | Supertrend · 1h | trend | 64.75 | -35.25 | 323 | 26.3 | -25.84 | -4.39 | -28.81 | 190 |
| 38 | Connors RSI(2) · 1h | reversion | 64.31 | -35.69 | 379 | 38.5 | -17.56 | -9.71 | -17.73 | 133 |
| 39 | RSI momentum · 1h | momentum | 64.27 | -35.73 | 291 | 22.0 | -26.68 | -4.95 | -30.50 | 171 |
| 40 | Hold BTC | benchmark | 62.54 | -37.46 | 7 | 14.3 | -40.29 | -3.73 | -49.30 | 1 |
| 41 | Donchian 20/10 · 1h | breakout | 62.38 | -37.62 | 292 | 23.6 | -25.35 | -4.73 | -28.36 | 187 |
| 42 | MACD zero-line · 1h | trend | 62.25 | -37.75 | 287 | 26.1 | -22.21 | -4.81 | -23.64 | 163 |
| 43 | Stochastic reversion · 1h | reversion | 60.38 | -39.62 | 664 | 39.6 | -30.38 | -2.99 | -37.07 | 431 |
| 44 | EMA 20/50 cross · 1h | trend | 60.07 | -39.93 | 192 | 10.9 | -24.67 | -5.49 | -25.54 | 111 |
| 45 | Max aggression: 5-day momentum | meta | 59.28 | -40.72 | 40 | 35.0 | -42.22 | -1.28 | -60.88 | 23 |
| 46 | Max aggression: 1-day momentum | meta | 59.20 | -40.80 | 52 | 28.8 | -32.91 | -1.12 | -55.29 | 35 |
| 47 | Heikin-Ashi · 1h | trend | 58.16 | -41.84 | 842 | 26.4 | -35.87 | -5.36 | -37.85 | 599 |
| 48 | ROC + volume · 1h | momentum | 58.02 | -41.98 | 703 | 29.3 | -30.14 | -4.72 | -34.74 | 314 |
| 49 | Triple EMA stack · 1h | trend | 56.76 | -43.24 | 277 | 17.0 | -26.48 | -5.48 | -28.56 | 158 |
| 50 | EMA 9/21 cross · 1h | trend | 56.07 | -43.93 | 435 | 17.2 | -25.32 | -4.03 | -29.79 | 259 |
| 51 | OBV trend · 1h | momentum | 53.92 | -46.08 | 542 | 21.4 | -34.94 | -7.81 | -36.37 | 232 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.25 | -8.37 | -57.92 | 612 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.13 | -8.00 | -53.70 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.61 | -31.91 | -98.61 | 5259 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.73 | -26.29 | -83.85 | 1346 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.56 | -37.40 | -92.62 | 2235 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.76 | -23.21 | -88.93 | 1765 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.50 | -26.51 | -88.74 | 2129 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.42 | -22.38 | -82.43 | 1770 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.32 | -37.16 | -97.38 | 3182 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.57 | -37.57 | -95.61 | 3196 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.32 | -30.59 | -91.33 | 2242 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.48 | -28.36 | -79.58 | 1478 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -46.26 | -99.66 | 6018 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.91 | -5.02 | -45.59 | 463 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.33 | -26.51 | -90.55 | 2322 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.20 | -34.82 | -93.20 | 2972 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.76 | -99.69 | 5643 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.46 | -33.20 | -91.59 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.91 | -23.46 | -54.19 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.83 | -24.27 | -83.87 | 1892 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.22 | -9.12 | -54.46 | 1118 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.62 | -42.65 | -95.63 | 2995 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.39 | -3.91 | -35.31 | 227 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -40.51 | -5.26 | -45.65 | 457 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -47.48 | -99.04 | 4852 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.66 | -18.77 | -68.16 | 1212 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.83 | -33.59 | -92.97 | 2578 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.19 | -3.68 | -39.68 | 385 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.51 | -4.90 | -46.29 | 228 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.60 | -26.41 | -80.83 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.94 | -99.65 | 6074 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.45 | -28.14 | -92.46 | 2392 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.91 | -23.19 | -86.95 | 1937 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.55 | -28.07 | -91.59 | 2075 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.12 | -41.67 | -98.13 | 3877 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.01 | -37.98 | -90.12 | 2197 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.54 | -22.04 | -63.56 | 806 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.41 | -15.24 | -61.66 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.28 | -16.07 | -86.31 | 1822 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.06 | -42.71 | -98.07 | 4209 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.04 | -99.89 | 7659 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.74 | -5.39 | -41.68 | 189 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.99 | -4.73 | -43.49 | 236 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T18:30 | Stochastic reversion · 1h | buy | QQQ | 4.03 | — | entry signal |
| 2026-12-30T18:30 | Stochastic reversion · 1h | buy | NVDA | 4.03 | — | entry signal |
| 2026-12-30T18:30 | Stochastic reversion · 1h | buy | COIN | 4.03 | — | entry signal |
| 2026-12-30T18:30 | Stochastic reversion · 1h | sell | TSLA | 3.58 | 0.00 | rebalance down |
| 2026-12-30T18:30 | Stochastic reversion · 1h | sell | BITX | 3.47 | 0.01 | rebalance down |
| 2026-12-30T18:30 | Connors RSI(2) · 1h | buy | TQQQ | 8.01 | — | entry signal |
| 2026-12-30T18:30 | Connors RSI(2) · 1h | buy | QQQ | 8.05 | — | entry signal |
| 2026-12-30T18:30 | Connors RSI(2) · 1h | buy | META | 8.05 | — | entry signal |
| 2026-12-30T18:30 | Connors RSI(2) · 1h | buy | AMZN | 8.05 | — | entry signal |
| 2026-12-30T18:30 | Connors RSI(2) · 1h | sell | UPRO | 7.98 | -0.06 | rebalance down |
| 2026-12-30T18:30 | Connors RSI(2) · 1h | sell | SPY | 4.82 | -0.01 | rebalance down |
| 2026-12-30T18:30 | Connors RSI(2) · 1h | sell | GOOGL | 8.04 | -0.06 | rebalance down |
| 2026-12-30T18:30 | Connors RSI(2) · 1h | sell | ETH-USD | 8.08 | -0.01 | rebalance down |
| 2026-12-30T18:30 | Bollinger breakout · 1h | buy | SQQQ | 16.58 | — | entry signal |
| 2026-12-30T18:30 | Donchian 55/20 · 1h | sell | NVDA | 16.44 | -0.04 | exit signal |
| 2026-12-30T18:30 | Donchian 55/20 · 1h | sell | AMZN | 16.37 | 0.01 | exit signal |
| 2026-12-30T18:30 | Donchian 20/10 · 1h | sell | AMZN | 15.57 | -0.04 | exit signal |
| 2026-12-30T18:30 | OBV trend · 1h | buy | TSLA | 5.35 | — | rebalance up |
| 2026-12-30T18:30 | OBV trend · 1h | buy | PLTR | 2.71 | — | rebalance up |
| 2026-12-30T18:30 | OBV trend · 1h | buy | AMZN | 2.73 | — | rebalance up |
| 2026-12-30T18:30 | OBV trend · 1h | sell | QQQ | 13.45 | -0.03 | exit signal |
| 2026-12-30T18:30 | RSI momentum · 1h | sell | AMZN | 8.05 | 0.13 | exit signal |
| 2026-12-30T18:30 | ROC + volume · 1h | buy | TSLA | 2.92 | — | rebalance up |
| 2026-12-30T18:30 | ROC + volume · 1h | buy | SQQQ | 5.73 | — | rebalance up |
| 2026-12-30T18:30 | ROC + volume · 1h | sell | BITX | 11.60 | -0.11 | exit signal |
| 2026-12-30T18:30 | Trend pullback · 1h | sell | QQQ | 15.81 | -0.11 | exit signal |
| 2026-12-30T18:30 | Trend pullback · 1h | sell | AMD | 19.67 | -0.00 | exit signal |
| 2026-12-30T18:30 | Heikin-Ashi · 1h | sell | PLTR | 14.54 | -0.13 | exit signal |
| 2026-12-30T18:30 | Heikin-Ashi · 1h | sell | ETHU | 14.40 | -0.27 | exit signal |
| 2026-12-30T18:30 | Heikin-Ashi · 1h | sell | BITX | 14.43 | -0.24 | exit signal |
| 2026-12-30T18:30 | Supertrend · 1h | buy | BTC-USD | 3.48 | — | rebalance up |
| 2026-12-30T18:30 | Supertrend · 1h | sell | TECL | 6.43 | -0.17 | exit signal |
| 2026-12-30T18:25 | Connors RSI(2) · 1h | buy | GOOGL | 3.22 | — | rebalance up |
| 2026-12-30T18:25 | ROC + volume · 1h | buy | SQQQ | 8.79 | — | entry |
| 2026-12-30T18:25 | ROC + volume · 1h | sell | TSLA | 2.94 | -0.00 | rebalance down |
| 2026-12-30T18:25 | ROC + volume · 1h | sell | ETHU | 2.95 | -0.03 | rebalance down |
| 2026-12-30T18:25 | ROC + volume · 1h | sell | BITX | 2.90 | -0.03 | rebalance down |
| 2026-12-30T18:25 | Parabolic SAR · 1h | buy | AMD | 3.65 | — | rebalance up |
| 2026-12-30T18:20 | ROC + volume · 1h | buy | PLTR | 2.83 | — | rebalance up |
| 2026-12-30T18:15 | Connors RSI(2) · 1h | buy | ETH-USD | 9.54 | — | rebalance up |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
