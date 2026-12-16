# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T20:20:05.000133+00:00 · 100592 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.02 (-24.98%)

Closed trades 347, win rate 39.2%, fees £8.74, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 29.86 | -0.30 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-16 | FLG 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-15)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 32.04 · VIX 25.40 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.3, META 5.4, PLTR 4.6, LABU 0.5, ETHU 0.5, MSTR 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 44034 decisions in 3624 calls, $0.5438 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T20:20 | 5 / 12 / 13 | AMD 16% |  |
| Breezy | 2026-12-16T20:20 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-16T20:20 | 7 / 17 / 6 | COIN 63% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| CCI reversion | SQQQ | 2.44 | +9.20% | 12 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| RSI(14) reversion | ETHU | 1.93 | +7.47% | 7 |
| Z-score reversion | ETHU | 1.93 | +8.36% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.76 | 14.76 | 0 | — | 4.71 | 1.63 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 11.26 | 2.18 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 102.44 | 2.44 | 36 | 52.8 | -2.94 | -0.23 | -20.83 | 25 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 10.99 | 3.35 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.51 | -0.49 | 0 | — | -5.31 | -1.21 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.69 | -3.31 | 0 | — | -3.00 | -0.47 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 96.28 | -3.72 | 85 | 44.7 | -2.07 | -0.15 | -13.58 | 67 |
| 10 | Three white soldiers · 1h | momentum | 96.12 | -3.88 | 35 | 25.7 | -0.05 | 0.00 | -4.14 | 20 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.77 | -2.62 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 94.32 | -5.68 | 0 | — | -9.63 | -2.33 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.87 | -9.13 | 349 | 32.1 | -12.38 | -2.49 | -12.95 | 210 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.55 | -9.45 | 220 | 31.4 | -6.97 | -5.74 | -7.89 | 45 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.28 | -9.72 | 0 | — | -11.27 | -2.26 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -8.97 | -7.17 | -10.02 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.13 | -2.57 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.47 | -14.53 | 611 | 34.7 | -4.92 | -1.44 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 84.88 | -15.12 | 135 | 22.2 | -10.41 | -7.79 | -10.55 | 23 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.21 | -1.22 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 80.82 | -19.18 | 101 | 19.8 | -15.10 | -4.84 | -16.23 | 65 |
| 23 | Agent (aggressive) | meta | 79.41 | -20.59 | 159 | 40.9 | -5.36 | -1.47 | -11.73 | 92 |
| 24 | Daily: Bullish score | daily | 79.13 | -20.87 | 27 | 22.2 | -15.23 | -3.86 | -15.43 | 18 |
| 25 | Agent | meta | 75.02 | -24.98 | 347 | 39.2 | -19.32 | -4.08 | -23.45 | 214 |
| 26 | Opening range 15m | breakout | 74.59 | -25.41 | 800 | 32.4 | -15.77 | -4.36 | -18.78 | 639 |
| 27 | VWAP reversion · 1h | reversion | 74.44 | -25.56 | 236 | 39.8 | -22.25 | -3.93 | -24.36 | 138 |
| 28 | Copy: Cathie Wood (ARKK) | copy | 73.92 | -26.08 | 3 | 0.0 | -15.44 | -1.65 | -27.46 | 1 |
| 29 | Connors RSI(2) · 1h | reversion | 72.89 | -27.11 | 293 | 39.6 | -12.88 | -6.57 | -13.91 | 70 |
| 30 | Volume breakout · 1h | breakout | 72.11 | -27.89 | 239 | 33.9 | -19.33 | -8.48 | -19.42 | 52 |
| 31 | Parabolic SAR · 1h | trend | 70.13 | -29.87 | 288 | 28.8 | -30.14 | -6.35 | -33.64 | 194 |
| 32 | Keltner breakout · 1h | breakout | 68.43 | -31.57 | 182 | 24.7 | -31.39 | -7.11 | -32.57 | 133 |
| 33 | Donchian 55/20 · 1h | breakout | 67.90 | -32.10 | 120 | 13.3 | -32.20 | -8.41 | -32.84 | 79 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.38 | -7.15 | -27.53 | 91 |
| 35 | ADX DI cross · 1h | trend | 65.62 | -34.38 | 345 | 20.3 | -41.49 | -7.28 | -42.98 | 285 |
| 36 | Daily: Momentum burst | daily | 64.58 | -35.42 | 40 | 15.0 | -37.19 | -5.04 | -37.69 | 31 |
| 37 | Supertrend · 1h | trend | 62.38 | -37.62 | 274 | 21.5 | -34.99 | -6.04 | -37.87 | 189 |
| 38 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -56.20 | -3.27 | -61.17 | 35 |
| 39 | Bollinger breakout · 1h | breakout | 61.76 | -38.24 | 266 | 24.8 | -35.70 | -8.71 | -37.53 | 188 |
| 40 | MACD zero-line · 1h | trend | 61.13 | -38.87 | 246 | 21.5 | -28.82 | -6.61 | -30.05 | 169 |
| 41 | RSI momentum · 1h | momentum | 59.84 | -40.16 | 252 | 16.7 | -38.92 | -7.80 | -39.59 | 176 |
| 42 | Max aggression: 5-day momentum ⏸ | meta | 59.60 | -40.40 | 36 | 33.3 | -66.29 | -3.48 | -70.70 | 24 |
| 43 | Donchian 20/10 · 1h | breakout | 59.48 | -40.52 | 237 | 19.4 | -36.77 | -7.13 | -38.87 | 174 |
| 44 | Stochastic reversion · 1h | reversion | 59.38 | -40.62 | 576 | 35.9 | -39.83 | -4.26 | -42.07 | 447 |
| 45 | EMA 20/50 cross · 1h | trend | 59.29 | -40.70 | 172 | 9.9 | -37.68 | -8.82 | -38.17 | 111 |
| 46 | Hold BTC | benchmark | 56.27 | -43.73 | 7 | 14.3 | -47.05 | -5.46 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 55.96 | -44.04 | 734 | 24.4 | -44.53 | -7.76 | -45.39 | 609 |
| 48 | Triple EMA stack · 1h | trend | 55.76 | -44.24 | 226 | 13.7 | -40.48 | -8.28 | -40.81 | 148 |
| 49 | OBV trend · 1h | momentum | 54.29 | -45.72 | 439 | 18.9 | -45.55 | -9.72 | -45.61 | 203 |
| 50 | ROC + volume · 1h | momentum | 54.14 | -45.86 | 581 | 26.7 | -42.49 | -7.71 | -44.29 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 53.42 | -46.58 | 383 | 13.3 | -41.63 | -8.37 | -42.80 | 278 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.23 | -10.05 | -62.36 | 672 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.83 | -9.30 | -57.25 | 597 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.11 | -39.34 | -99.13 | 5413 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.17 | -30.21 | -84.49 | 1384 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.95 | -40.04 | -93.14 | 2261 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.35 | -26.77 | -90.54 | 1832 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.79 | -31.03 | -90.00 | 2137 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.83 | -23.28 | -84.34 | 1705 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.77 | -42.74 | -97.83 | 3297 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.07 | -42.17 | -96.16 | 3165 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.82 | -30.67 | -91.92 | 2065 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.92 | -28.34 | -79.69 | 1463 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.04 | -99.75 | 6228 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.91 | -8.47 | -55.27 | 499 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.31 | -31.49 | -92.46 | 2384 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.97 | -32.37 | -93.04 | 2903 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.50 | -99.78 | 5821 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.35 | -37.00 | -92.46 | 2121 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.15 | -21.35 | -52.33 | 642 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.54 | -23.91 | -82.94 | 1771 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -61.42 | -12.19 | -62.43 | 1159 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.65 | -45.97 | -96.71 | 3013 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.70 | -3.81 | -36.02 | 220 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.58 | -7.00 | -48.40 | 490 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -53.45 | -99.21 | 5051 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.71 | -20.49 | -70.46 | 1194 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.28 | -37.31 | -94.41 | 2603 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.51 | -4.78 | -42.39 | 439 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.75 | -4.97 | -45.17 | 270 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.57 | -29.12 | -82.86 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.66 | -99.76 | 6320 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.95 | -29.36 | -93.06 | 2517 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.96 | -22.50 | -87.13 | 2006 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.82 | -29.62 | -91.99 | 2114 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.40 | -47.77 | -98.42 | 4009 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.82 | -42.86 | -91.03 | 2205 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.63 | -27.57 | -67.02 | 773 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.63 | -20.20 | -67.92 | 1070 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.11 | -16.83 | -87.41 | 1872 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.33 | -45.41 | -98.35 | 4374 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.59 | -99.92 | 7860 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.06 | -5.53 | -42.07 | 196 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.48 | -5.28 | -45.78 | 285 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T20:00 | VWAP reversion · 1h | sell | BTC-USD | 18.59 | 0.27 | exit signal |
| 2026-12-16T19:55 | Agent (rotation) | sell | NVDA | 7.58 | 0.01 | selected signal exited |
| 2026-12-16T19:55 | Three white soldiers · 1h | sell | NVDA | 24.06 | 0.04 | target is flat |
| 2026-12-16T19:55 | Volume breakout · 1h | sell | AMD | 17.98 | -0.07 | target is flat |
| 2026-12-16T19:55 | OBV trend · 1h | sell | SQQQ | 13.39 | -0.20 | target is flat |
| 2026-12-16T19:55 | ROC + volume · 1h | buy | PLTR | 4.47 | — | rebalance up |
| 2026-12-16T19:55 | ROC + volume · 1h | buy | META | 4.47 | — | rebalance up |
| 2026-12-16T19:55 | ROC + volume · 1h | sell | TSLA | 4.95 | -0.02 | target is flat |
| 2026-12-16T19:55 | ROC + volume · 1h | sell | TQQQ | 8.94 | -0.04 | target is flat |
| 2026-12-16T19:50 | Day trade: Stocks in Play ORB | buy | BITX | 22.50 | — | entry |
| 2026-12-16T19:30 | Agent (rotation) | buy | NVDA | 7.57 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | buy | XRP-USD | 3.12 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | buy | SOL-USD | 3.12 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | buy | ETHU | 3.12 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | buy | COIN | 3.12 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | buy | BITX | 3.12 | — | entry |
| 2026-12-16T19:30 | Stochastic reversion · 1h | sell | TQQQ | 3.80 | 0.14 | exit signal |
| 2026-12-16T19:30 | Stochastic reversion · 1h | sell | TECL | 3.65 | 0.13 | exit signal |
| 2026-12-16T19:30 | Stochastic reversion · 1h | sell | SOXL | 3.93 | 0.47 | exit signal |
| 2026-12-16T19:30 | Stochastic reversion · 1h | sell | QQQ | 3.51 | 0.05 | exit signal |
| 2026-12-16T19:30 | Stochastic reversion · 1h | sell | PLTR | 3.53 | 0.15 | exit signal |
| 2026-12-16T19:30 | Connors RSI(2) · 1h | buy | SQQQ | 18.25 | — | entry signal |
| 2026-12-16T19:30 | Three white soldiers · 1h | buy | NVDA | 24.02 | — | entry signal |
| 2026-12-16T19:30 | Volume breakout · 1h | buy | AMD | 18.04 | — | entry signal |
| 2026-12-16T19:30 | Squeeze breakout · 1h | buy | PLTR | 20.16 | — | entry signal |
| 2026-12-16T19:30 | Bollinger breakout · 1h | buy | PLTR | 15.40 | — | entry signal |
| 2026-12-16T19:30 | Donchian 20/10 · 1h | buy | PLTR | 14.83 | — | entry signal |
| 2026-12-16T19:30 | RSI momentum · 1h | sell | SQQQ | 14.44 | -0.45 | exit signal |
| 2026-12-16T19:30 | ROC + volume · 1h | buy | TSLA | 4.97 | — | entry signal |
| 2026-12-16T19:30 | ROC + volume · 1h | buy | TQQQ | 8.98 | — | entry signal |
| 2026-12-16T19:30 | ROC + volume · 1h | sell | PLTR | 4.55 | 0.05 | rebalance down |
| 2026-12-16T19:30 | ROC + volume · 1h | sell | META | 4.54 | 0.03 | rebalance down |
| 2026-12-16T19:30 | Trend pullback · 1h | sell | SQQQ | 20.90 | -0.36 | exit signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | UPRO | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | TQQQ | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | TNA | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | TECL | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | SPY | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | SOXL | 4.64 | — | entry signal |
| 2026-12-16T19:30 | Heikin-Ashi · 1h | buy | QQQ | 4.64 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 20:20:05.000133+00:00 -> 2026-12-16 20:30:05.000133+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
