# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-28T18:45:05.000142+00:00 · 117599 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.23 (-23.77%)

Closed trades 377, win rate 40.6%, fees £9.23, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, PRLD 12%, DMRA 12%, CMCT 12%, TEAM 12%, CRH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-24)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 20.14 · VIX 14.82 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.3, PLTR 6.0, SPY 5.8, QQQ 5.6, META 5.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 34452 decisions in 3354 calls, $0.4322 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-28T18:45 | 7 / 20 / 3 | AMD 18%, TECL 15%, SOXL 15% |  |
| Breezy | 2026-12-28T18:45 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-28T18:45 | 7 / 21 / 2 | COIN 74% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | MSTR | 2.36 | +2.43% | 9 |
| CCI reversion | AMZN | 2.30 | +0.60% | 5 |
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| OBV trend | MSTR | 2.23 | +5.17% | 8 |
| MFI reversion | TECL | 2.05 | +4.14% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.60 | 21.60 | 0 | — | 8.62 | 2.82 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 12.25 | 2.60 | -4.61 | 19 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -1.84 | -0.06 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.81 | 3.81 | 91 | 45.1 | 18.92 | 2.80 | -12.34 | 72 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.64 | -0.26 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 10.99 | 3.10 | -3.77 | 198 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.88 | 1.88 | 0 | — | 2.89 | 0.70 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.07 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.66 | -0.34 | 0 | — | -4.24 | -0.86 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.56 | -3.44 | 255 | 34.9 | -6.04 | -5.74 | -6.81 | 37 |
| 13 | Agent (rotation) | meta | 95.79 | -4.21 | 410 | 36.6 | -0.14 | 0.07 | -8.90 | 233 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.33 | -4.67 | 0 | — | -6.85 | -1.22 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.55 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 64 | 26.6 | -10.44 | -1.28 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -6.85 | -6.24 | -6.94 | 15 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.51 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.17 | -14.83 | 117 | 26.5 | -5.51 | -1.41 | -11.93 | 61 |
| 20 | Opening range 30m | breakout | 83.36 | -16.64 | 702 | 35.5 | -9.36 | -2.64 | -11.06 | 485 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.87 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.67 | -19.33 | 179 | 42.5 | -2.03 | -0.55 | -7.24 | 90 |
| 23 | Daily: Bullish score | daily | 80.23 | -19.77 | 28 | 21.4 | -12.18 | -3.11 | -15.12 | 16 |
| 24 | Trend pullback · 1h | trend | 79.91 | -20.09 | 160 | 21.9 | -13.58 | -4.65 | -14.63 | 56 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.43 | -21.57 | 3 | 0.0 | -10.79 | -1.02 | -27.46 | 1 |
| 26 | Agent | meta | 76.23 | -23.77 | 377 | 40.6 | -16.94 | -3.49 | -19.79 | 202 |
| 27 | Parabolic SAR · 1h | trend | 74.94 | -25.06 | 332 | 29.2 | -19.16 | -3.09 | -26.62 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.70 | -27.30 | 252 | 40.9 | -22.13 | -3.86 | -22.82 | 128 |
| 29 | Opening range 15m | breakout | 71.93 | -28.07 | 907 | 33.4 | -18.93 | -5.06 | -19.76 | 636 |
| 30 | Keltner breakout · 1h | breakout | 70.19 | -29.81 | 230 | 28.3 | -25.49 | -5.48 | -27.82 | 163 |
| 31 | ADX DI cross · 1h | trend | 70.10 | -29.90 | 377 | 22.3 | -27.19 | -4.25 | -32.96 | 283 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.92 | -6.53 | -21.20 | 65 |
| 33 | Ichimoku · 1h | trend | 68.77 | -31.23 | 163 | 16.6 | -15.19 | -3.70 | -19.26 | 92 |
| 34 | Bollinger breakout · 1h | breakout | 68.37 | -31.63 | 319 | 28.5 | -22.26 | -4.17 | -29.53 | 198 |
| 35 | Daily: Momentum burst | daily | 68.04 | -31.96 | 52 | 30.8 | -31.18 | -3.79 | -37.58 | 34 |
| 36 | Donchian 55/20 · 1h | breakout | 66.89 | -33.11 | 141 | 12.8 | -24.31 | -5.70 | -25.69 | 95 |
| 37 | Supertrend · 1h | trend | 65.63 | -34.37 | 310 | 24.8 | -31.69 | -4.89 | -35.56 | 205 |
| 38 | RSI momentum · 1h | momentum | 65.37 | -34.63 | 275 | 19.6 | -24.76 | -4.44 | -30.29 | 166 |
| 39 | Connors RSI(2) · 1h | reversion | 65.16 | -34.84 | 364 | 38.7 | -17.66 | -8.06 | -18.42 | 124 |
| 40 | MACD zero-line · 1h | trend | 64.04 | -35.96 | 281 | 26.7 | -24.59 | -4.82 | -27.58 | 172 |
| 41 | Donchian 20/10 · 1h | breakout | 63.84 | -36.16 | 274 | 23.0 | -25.32 | -4.65 | -29.77 | 182 |
| 42 | Max aggression: 1-day momentum | meta | 63.42 | -36.58 | 50 | 30.0 | -29.12 | -0.86 | -55.29 | 35 |
| 43 | Hold BTC | benchmark | 62.42 | -37.58 | 7 | 14.3 | -40.04 | -3.95 | -49.74 | 1 |
| 44 | EMA 20/50 cross · 1h | trend | 61.18 | -38.82 | 189 | 11.1 | -22.48 | -4.87 | -25.07 | 108 |
| 45 | Max aggression: 5-day momentum | meta | 61.14 | -38.86 | 38 | 34.2 | -40.69 | -1.17 | -60.88 | 22 |
| 46 | Stochastic reversion · 1h | reversion | 61.13 | -38.87 | 648 | 39.5 | -34.96 | -3.24 | -40.61 | 441 |
| 47 | ROC + volume · 1h | momentum | 59.92 | -40.08 | 675 | 29.6 | -31.89 | -4.84 | -38.69 | 327 |
| 48 | Heikin-Ashi · 1h | trend | 59.76 | -40.24 | 821 | 26.8 | -37.42 | -5.56 | -39.20 | 605 |
| 49 | Triple EMA stack · 1h | trend | 57.77 | -42.23 | 263 | 15.6 | -28.77 | -6.36 | -31.58 | 155 |
| 50 | EMA 9/21 cross · 1h | trend | 56.91 | -43.09 | 417 | 15.8 | -25.79 | -4.20 | -31.67 | 260 |
| 51 | OBV trend · 1h | momentum | 55.24 | -44.76 | 506 | 21.3 | -33.77 | -7.35 | -35.48 | 220 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.51 | -7.99 | -59.22 | 624 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.80 | -7.91 | -56.07 | 589 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.63 | -30.68 | -98.64 | 5328 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.83 | -25.08 | -83.86 | 1342 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.36 | -35.90 | -92.36 | 2238 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.17 | -22.13 | -88.21 | 1762 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.88 | -25.27 | -87.94 | 2126 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.06 | -21.07 | -81.08 | 1711 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.20 | -34.69 | -97.20 | 3198 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.41 | -35.26 | -95.41 | 3204 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.13 | -29.40 | -91.15 | 2245 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.30 | -26.29 | -78.32 | 1463 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -42.10 | -99.66 | 6004 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -41.36 | -5.53 | -47.76 | 467 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.01 | -25.43 | -90.05 | 2334 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.02 | -32.34 | -93.02 | 2910 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -45.68 | -99.68 | 5652 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.11 | -30.65 | -91.14 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.11 | -22.75 | -54.17 | 650 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.99 | -23.55 | -84.03 | 1902 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.13 | -9.30 | -57.03 | 1113 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.49 | -38.72 | -95.50 | 2996 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.97 | -3.75 | -37.62 | 180 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.56 | -5.47 | -48.40 | 476 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -42.68 | -99.01 | 4815 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -66.82 | -18.08 | -66.89 | 1225 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.71 | -31.96 | -92.73 | 2604 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.37 | -3.78 | -40.91 | 413 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.12 | -4.34 | -43.94 | 245 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.72 | -25.56 | -80.78 | 1558 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -42.95 | -99.64 | 6060 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.31 | -26.51 | -92.33 | 2362 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.73 | -22.49 | -86.81 | 1911 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.60 | -26.84 | -91.65 | 2067 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -38.30 | -98.11 | 3845 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.15 | -36.59 | -90.19 | 2213 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.17 | -21.30 | -64.17 | 821 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.19 | -15.02 | -61.19 | 1061 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.63 | -15.59 | -85.69 | 1742 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.09 | -38.82 | -98.10 | 4197 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -72.35 | -99.89 | 7686 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.09 | -4.50 | -41.91 | 183 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.57 | -5.06 | -45.10 | 257 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-28T18:45 | Connors RSI(2) · 1h | sell | UPRO | 16.26 | 0.09 | target is flat |
| 2026-12-28T18:30 | Stochastic reversion · 1h | buy | AMD | 4.28 | — | entry signal |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | buy | UPRO | 8.12 | — | rebalance up |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | buy | TQQQ | 8.09 | — | rebalance up |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | buy | QQQ | 8.13 | — | rebalance up |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | buy | AMD | 8.12 | — | rebalance up |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | sell | SPY | 8.09 | 0.02 | exit signal |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | sell | PLTR | 8.11 | 0.00 | exit signal |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | sell | META | 8.14 | 0.07 | exit signal |
| 2026-12-28T18:30 | Connors RSI(2) · 1h | sell | GOOGL | 8.12 | 0.06 | exit signal |
| 2026-12-28T18:30 | OBV trend · 1h | buy | GOOGL | 5.01 | — | entry signal |
| 2026-12-28T18:30 | ROC + volume · 1h | buy | GOOGL | 3.99 | — | entry signal |
| 2026-12-28T18:30 | Trend pullback · 1h | buy | META | 19.53 | — | entry signal |
| 2026-12-28T18:20 | OBV trend · 1h | buy | TQQQ | 5.51 | — | entry |
| 2026-12-28T18:20 | OBV trend · 1h | sell | GOOGL | 5.52 | 0.00 | target is flat |
| 2026-12-28T18:00 | Stochastic reversion · 1h | buy | TSLA | 7.96 | — | rebalance up |
| 2026-12-28T18:00 | Stochastic reversion · 1h | sell | SOL-USD | 12.23 | 0.07 | exit signal |
| 2026-12-28T17:30 | Stochastic reversion · 1h | buy | TSLA | 4.27 | — | entry signal |
| 2026-12-28T17:30 | Stochastic reversion · 1h | sell | XRP-USD | 4.27 | -0.07 | rebalance down |
| 2026-12-28T17:30 | Trend pullback · 1h | buy | GOOGL | 19.91 | — | entry signal |
| 2026-12-28T17:30 | Ichimoku · 1h | buy | GOOGL | 11.30 | — | entry signal |
| 2026-12-28T17:30 | ADX DI cross · 1h | buy | GOOGL | 6.77 | — | entry signal |
| 2026-12-28T17:20 | OBV trend · 1h | buy | GOOGL | 5.51 | — | entry |
| 2026-12-28T17:15 | Agent (aggressive) | sell | MSTR | 40.45 | 0.24 | selected signal exited |
| 2026-12-28T17:15 | Agent | sell | MSTR | 15.32 | 0.09 | selected signal exited |
| 2026-12-28T17:00 | VWAP reversion · 1h | sell | ETH-USD | 18.22 | 0.03 | exit signal |
| 2026-12-28T17:00 | ADX DI cross · 1h | sell | BTC-USD | 6.77 | -0.03 | exit signal |
| 2026-12-28T17:00 | Opening range 30m | buy | UPRO | 7.54 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | buy | TQQQ | 7.56 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | buy | SPY | 7.56 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | buy | QQQ | 7.56 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | buy | BITX | 7.56 | — | entry signal |
| 2026-12-28T17:00 | Opening range 30m | sell | TECL | 6.29 | 0.01 | rebalance down |
| 2026-12-28T17:00 | Opening range 30m | sell | SOXL | 6.32 | 0.07 | rebalance down |
| 2026-12-28T17:00 | Opening range 30m | sell | PLTR | 6.29 | -0.00 | rebalance down |
| 2026-12-28T17:00 | Opening range 30m | sell | NVDA | 6.25 | 0.03 | rebalance down |
| 2026-12-28T17:00 | Opening range 30m | sell | ETHU | 6.34 | 0.03 | rebalance down |
| 2026-12-28T17:00 | Opening range 30m | sell | AMZN | 6.27 | -0.00 | rebalance down |
| 2026-12-28T17:00 | Opening range 15m | buy | UPRO | 6.50 | — | entry signal |
| 2026-12-28T17:00 | Opening range 15m | buy | TQQQ | 6.52 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
