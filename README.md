# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T09:00:05.000120+00:00 · 119869 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.91 (-24.09%)

Closed trades 386, win rate 40.4%, fees £9.40, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-29 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, PRLD 12%, TEAM 12%, DMRA 12%, CMCT 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-29)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.71 · VIX 15.55 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, PLTR 6.1, AMZN 6.0, TSLA 5.4, SPY 5.3, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 8070 decisions in 1614 calls, $0.1125 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T09:00 | 2 / 3 / 0 | SOL-USD 15% |  |
| Breezy | 2026-12-30T09:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-30T09:00 | 3 / 2 / 0 | ETH-USD 71% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.96 | 21.96 | 0 | — | 8.38 | 3.00 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.77 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 11.90 | 3.42 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.51 | 1.51 | 0 | — | 1.27 | 0.40 | -11.14 | 1 |
| 7 | Copy: Insider buying | copy | 101.47 | 1.47 | 96 | 45.8 | 16.24 | 2.51 | -12.34 | 74 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.54 | 1.17 | -4.17 | 22 |
| 11 | Hold SPY | benchmark | 99.67 | -0.33 | 0 | — | -4.43 | -0.89 | -10.64 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 259 | 34.7 | -5.42 | -5.07 | -6.43 | 36 |
| 13 | Agent (rotation) | meta | 95.39 | -4.61 | 412 | 36.4 | 6.17 | 1.71 | -7.47 | 210 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.32 | -4.68 | 0 | — | -6.50 | -1.20 | -13.48 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.68 | -8.32 | 65 | 26.2 | -11.10 | -1.11 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.10 | -15.90 | 119 | 26.1 | -7.36 | -1.94 | -12.57 | 70 |
| 20 | Opening range 30m | breakout | 83.40 | -16.60 | 717 | 36.0 | -9.55 | -2.16 | -11.06 | 479 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.24 | -19.76 | 28 | 21.4 | -11.37 | -3.14 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.30 | -20.70 | 162 | 21.6 | -12.71 | -4.43 | -13.39 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.53 | -21.47 | 3 | 0.0 | -12.45 | -1.21 | -27.46 | 1 |
| 26 | Agent | meta | 75.91 | -24.09 | 386 | 40.4 | -16.33 | -3.40 | -19.41 | 194 |
| 27 | Parabolic SAR · 1h | trend | 74.32 | -25.68 | 339 | 29.8 | -19.95 | -3.29 | -26.56 | 197 |
| 28 | VWAP reversion · 1h | reversion | 72.89 | -27.11 | 256 | 40.6 | -19.64 | -3.44 | -21.71 | 130 |
| 29 | Opening range 15m | breakout | 71.96 | -28.04 | 922 | 33.9 | -17.67 | -4.44 | -18.96 | 619 |
| 30 | Keltner breakout · 1h | breakout | 69.77 | -30.23 | 233 | 29.2 | -24.38 | -5.30 | -27.55 | 154 |
| 31 | ADX DI cross · 1h | trend | 69.51 | -30.49 | 384 | 22.9 | -27.15 | -4.36 | -32.25 | 292 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.94 | -6.80 | -21.22 | 62 |
| 33 | Ichimoku · 1h | trend | 68.46 | -31.54 | 167 | 17.4 | -15.36 | -3.81 | -19.26 | 93 |
| 34 | Daily: Momentum burst | daily | 67.55 | -32.45 | 52 | 30.8 | -32.23 | -4.12 | -37.17 | 31 |
| 35 | Bollinger breakout · 1h | breakout | 67.49 | -32.51 | 326 | 28.5 | -23.58 | -4.46 | -29.52 | 206 |
| 36 | Donchian 55/20 · 1h | breakout | 66.52 | -33.48 | 147 | 12.9 | -24.48 | -5.83 | -25.67 | 95 |
| 37 | Supertrend · 1h | trend | 65.23 | -34.77 | 316 | 25.6 | -23.45 | -4.10 | -27.32 | 185 |
| 38 | RSI momentum · 1h | momentum | 64.75 | -35.25 | 284 | 20.8 | -25.76 | -4.74 | -30.33 | 172 |
| 39 | Connors RSI(2) · 1h | reversion | 64.71 | -35.29 | 373 | 38.6 | -16.84 | -9.32 | -17.12 | 124 |
| 40 | MACD zero-line · 1h | trend | 63.34 | -36.66 | 284 | 26.4 | -21.00 | -4.54 | -23.88 | 162 |
| 41 | Donchian 20/10 · 1h | breakout | 63.05 | -36.95 | 287 | 23.7 | -24.92 | -4.59 | -28.84 | 185 |
| 42 | Hold BTC | benchmark | 63.00 | -37.00 | 7 | 14.3 | -39.26 | -3.65 | -49.74 | 1 |
| 43 | Stochastic reversion · 1h | reversion | 61.41 | -38.59 | 656 | 39.9 | -29.52 | -2.72 | -38.43 | 429 |
| 44 | EMA 20/50 cross · 1h | trend | 60.91 | -39.09 | 190 | 11.1 | -23.01 | -5.08 | -24.82 | 112 |
| 45 | Max aggression: 1-day momentum | meta | 60.81 | -39.19 | 51 | 29.4 | -31.31 | -1.01 | -55.29 | 35 |
| 46 | ROC + volume · 1h | momentum | 59.40 | -40.60 | 695 | 29.6 | -28.89 | -4.44 | -34.93 | 311 |
| 47 | Heikin-Ashi · 1h | trend | 59.05 | -40.95 | 834 | 26.5 | -36.21 | -5.43 | -37.36 | 612 |
| 48 | Max aggression: 5-day momentum | meta | 57.63 | -42.37 | 40 | 35.0 | -45.33 | -1.51 | -60.88 | 23 |
| 49 | Triple EMA stack · 1h | trend | 57.48 | -42.52 | 270 | 17.0 | -24.95 | -5.13 | -28.14 | 153 |
| 50 | EMA 9/21 cross · 1h | trend | 56.47 | -43.53 | 426 | 16.7 | -24.83 | -3.89 | -30.31 | 257 |
| 51 | OBV trend · 1h | momentum | 54.73 | -45.27 | 531 | 21.5 | -33.71 | -7.48 | -34.97 | 229 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.02 | -8.15 | -58.12 | 609 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.82 | -8.03 | -55.62 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.58 | -31.54 | -98.61 | 5285 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.36 | -25.56 | -83.64 | 1337 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.36 | -38.07 | -92.43 | 2222 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.28 | -22.72 | -88.55 | 1755 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.04 | -26.20 | -88.21 | 2118 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.22 | -21.83 | -81.34 | 1740 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.24 | -36.61 | -97.27 | 3185 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.37 | -37.24 | -95.43 | 3184 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.21 | -30.93 | -91.21 | 2248 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.91 | -27.85 | -79.25 | 1475 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -44.44 | -99.65 | 6008 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -36.72 | -4.79 | -45.68 | 461 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.10 | -26.08 | -90.12 | 2331 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.95 | -34.37 | -92.95 | 2941 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -49.33 | -99.69 | 5659 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.28 | -32.40 | -91.37 | 2072 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.77 | -23.31 | -53.98 | 642 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.63 | -23.58 | -83.71 | 1890 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.92 | -9.24 | -55.43 | 1132 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.55 | -42.39 | -95.60 | 2987 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.33 | -3.19 | -31.13 | 209 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.04 | -5.30 | -47.86 | 466 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -45.85 | -99.02 | 4841 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.28 | -18.38 | -67.32 | 1213 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.76 | -33.11 | -92.78 | 2585 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.49 | -3.68 | -39.68 | 386 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -5.09 | -47.81 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.19 | -25.90 | -80.21 | 1531 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -46.52 | -99.65 | 6064 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.68 | -27.72 | -92.69 | 2413 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.84 | -22.64 | -86.96 | 1910 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.56 | -27.52 | -91.66 | 2067 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -40.21 | -98.11 | 3868 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.16 | -37.57 | -90.27 | 2206 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.03 | -21.51 | -63.07 | 801 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.71 | -15.15 | -61.25 | 1066 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.90 | -15.72 | -86.01 | 1785 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.01 | -41.24 | -98.02 | 4195 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -94.68 | -99.89 | 7716 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.15 | -4.83 | -42.91 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -31.64 | -3.76 | -39.31 | 235 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T09:00 | Agent (rotation) | buy | XRP-USD | 6.36 | — | entry |
| 2026-12-30T09:00 | Agent (rotation) | buy | SOL-USD | 6.36 | — | entry |
| 2026-12-30T09:00 | Agent (rotation) | buy | DOGE-USD | 6.36 | — | entry |
| 2026-12-30T09:00 | Agent (rotation) | buy | BTC-USD | 6.36 | — | entry |
| 2026-12-30T09:00 | Stochastic reversion · 1h | sell | XRP-USD | 6.98 | 0.03 | exit signal |
| 2026-12-30T09:00 | Squeeze breakout · 1h | buy | XRP-USD | 16.85 | — | entry signal |
| 2026-12-30T09:00 | Squeeze breakout · 1h | buy | SOL-USD | 16.86 | — | entry signal |
| 2026-12-30T09:00 | Squeeze breakout · 1h | buy | DOGE-USD | 16.86 | — | entry signal |
| 2026-12-30T09:00 | Squeeze breakout · 1h | buy | BTC-USD | 16.86 | — | entry signal |
| 2026-12-30T09:00 | Squeeze breakout · 1h | sell | ETH-USD | 4.21 | -0.01 | rebalance down |
| 2026-12-30T09:00 | Keltner breakout · 1h | buy | SOL-USD | 17.45 | — | entry signal |
| 2026-12-30T09:00 | Donchian 55/20 · 1h | buy | SOL-USD | 8.32 | — | entry signal |
| 2026-12-30T09:00 | Donchian 20/10 · 1h | buy | DOGE-USD | 3.14 | — | entry signal |
| 2026-12-30T09:00 | Donchian 20/10 · 1h | sell | SOL-USD | 3.14 | 0.01 | rebalance down |
| 2026-12-30T09:00 | RSI momentum · 1h | buy | BTC-USD | 4.98 | — | entry signal |
| 2026-12-30T09:00 | MACD zero-line · 1h | buy | BTC-USD | 15.85 | — | entry signal |
| 2026-12-30T09:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 5.08 | — | entry signal |
| 2026-12-30T09:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 3.77 | — | entry signal |
| 2026-12-30T08:01 | Heikin-Ashi · 1h | buy | SOL-USD | 5.87 | — | rebalance up |
| 2026-12-30T08:01 | Heikin-Ashi · 1h | sell | ETH-USD | 2.94 | -0.01 | rebalance down |
| 2026-12-30T08:01 | Heikin-Ashi · 1h | sell | DOGE-USD | 2.93 | -0.01 | rebalance down |
| 2026-12-30T08:00 | Heikin-Ashi · 1h | buy | SOL-USD | 2.93 | — | entry signal |
| 2026-12-30T08:00 | Heikin-Ashi · 1h | buy | BTC-USD | 11.77 | — | entry signal |
| 2026-12-30T08:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 4.03 | — | entry signal |
| 2026-12-30T07:00 | Heikin-Ashi · 1h | buy | ETH-USD | 14.71 | — | entry signal |
| 2026-12-30T07:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 14.71 | — | entry signal |
| 2026-12-30T07:00 | MACD zero-line · 1h | buy | SOL-USD | 15.80 | — | entry signal |
| 2026-12-30T07:00 | MACD zero-line · 1h | buy | ETH-USD | 15.80 | — | entry signal |
| 2026-12-30T06:00 | Agent (rotation) | buy | ETH-USD | 7.96 | — | entry |
| 2026-12-30T06:00 | Stochastic reversion · 1h | sell | DOGE-USD | 6.86 | 0.05 | exit signal |
| 2026-12-30T06:00 | Stochastic reversion · 1h | sell | BTC-USD | 6.86 | 0.04 | exit signal |
| 2026-12-30T06:00 | Squeeze breakout · 1h | buy | ETH-USD | 21.08 | — | entry signal |
| 2026-12-30T06:00 | Keltner breakout · 1h | buy | ETH-USD | 17.45 | — | entry signal |
| 2026-12-30T06:00 | Bollinger breakout · 1h | buy | XRP-USD | 13.47 | — | entry signal |
| 2026-12-30T06:00 | Bollinger breakout · 1h | buy | SOL-USD | 13.47 | — | entry signal |
| 2026-12-30T06:00 | Bollinger breakout · 1h | buy | ETH-USD | 13.47 | — | entry signal |
| 2026-12-30T06:00 | Bollinger breakout · 1h | buy | DOGE-USD | 13.47 | — | entry signal |
| 2026-12-30T06:00 | Bollinger breakout · 1h | buy | BTC-USD | 13.47 | — | entry signal |
| 2026-12-30T06:00 | Donchian 20/10 · 1h | buy | SOL-USD | 15.65 | — | entry signal |
| 2026-12-30T06:00 | Donchian 20/10 · 1h | buy | ETH-USD | 15.73 | — | entry signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
