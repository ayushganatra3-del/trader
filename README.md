# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T23:29:05.000149+00:00 · 120728 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.88 (-24.12%)

Closed trades 393, win rate 40.5%, fees £9.51, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMD | 15.21 | +0.07 |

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

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.90 · VIX 16.85 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 50037 decisions in 4191 calls, $0.6193 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T23:29 | 1 / 1 / 3 | cash |  |
| Breezy | 2026-12-30T23:29 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-30T23:29 | 1 / 4 / 0 | BTC-USD 53% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.12 | 22.12 | 0 | — | 8.50 | 2.83 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 42 | 54.8 | 1.92 | 0.47 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.64 | -0.28 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.86 | 3.41 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.33 | 0.33 | 0 | — | -0.06 | 0.14 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 10 | Hold SPY | benchmark | 98.88 | -1.12 | 0 | — | -3.97 | -0.82 | -10.45 | 1 |
| 11 | Copy: Insider buying | copy | 98.84 | -1.16 | 97 | 45.4 | 14.10 | 2.20 | -12.34 | 75 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.71 | -5.33 | -6.43 | 38 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 94.97 | -5.03 | 0 | — | -4.89 | -0.86 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.41 | 1.51 | -7.47 | 212 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.76 | -5.62 | -6.08 | 13 |
| 19 | Opening range 30m | breakout | 83.46 | -16.54 | 720 | 36.0 | -7.10 | -2.03 | -11.06 | 466 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -10.72 | -2.76 | -14.24 | 73 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -3.19 | -0.94 | -7.31 | 89 |
| 23 | Daily: Bullish score | daily | 80.26 | -19.74 | 28 | 21.4 | -9.80 | -2.53 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 78.88 | -21.12 | 168 | 20.8 | -13.25 | -4.86 | -14.28 | 60 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.70 | -22.30 | 3 | 0.0 | -8.29 | -0.78 | -23.39 | 1 |
| 26 | Agent | meta | 75.88 | -24.12 | 393 | 40.5 | -15.99 | -3.33 | -19.17 | 199 |
| 27 | Parabolic SAR · 1h | trend | 73.77 | -26.23 | 343 | 29.4 | -19.71 | -3.27 | -26.56 | 199 |
| 28 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 262 | 40.5 | -20.54 | -3.67 | -21.71 | 132 |
| 29 | Opening range 15m | breakout | 71.30 | -28.70 | 930 | 33.8 | -16.76 | -4.61 | -17.47 | 611 |
| 30 | ADX DI cross · 1h | trend | 69.20 | -30.80 | 392 | 23.0 | -24.18 | -4.04 | -29.37 | 278 |
| 31 | Volume breakout · 1h | breakout | 68.52 | -31.48 | 291 | 33.7 | -20.52 | -6.98 | -21.82 | 64 |
| 32 | Keltner breakout · 1h | breakout | 68.25 | -31.75 | 236 | 28.8 | -25.72 | -5.59 | -27.20 | 157 |
| 33 | Daily: Momentum burst | daily | 68.20 | -31.80 | 53 | 32.1 | -23.79 | -3.58 | -30.20 | 31 |
| 34 | Ichimoku · 1h | trend | 66.98 | -33.02 | 172 | 17.4 | -13.99 | -3.49 | -20.03 | 89 |
| 35 | Bollinger breakout · 1h | breakout | 66.26 | -33.74 | 332 | 28.0 | -24.91 | -4.76 | -29.37 | 209 |
| 36 | Donchian 55/20 · 1h | breakout | 65.76 | -34.24 | 154 | 16.2 | -25.42 | -6.08 | -26.71 | 96 |
| 37 | Supertrend · 1h | trend | 65.11 | -34.89 | 324 | 26.5 | -22.38 | -3.77 | -26.67 | 181 |
| 38 | RSI momentum · 1h | momentum | 64.50 | -35.51 | 293 | 22.2 | -26.42 | -4.91 | -30.00 | 172 |
| 39 | Connors RSI(2) · 1h | reversion | 64.41 | -35.59 | 383 | 38.4 | -17.03 | -9.19 | -17.68 | 134 |
| 40 | Hold BTC | benchmark | 64.25 | -35.75 | 7 | 14.3 | -35.52 | -3.38 | -49.18 | 1 |
| 41 | Donchian 20/10 · 1h | breakout | 62.50 | -37.50 | 292 | 23.6 | -26.00 | -4.80 | -29.11 | 188 |
| 42 | MACD zero-line · 1h | trend | 61.92 | -38.08 | 288 | 26.0 | -22.67 | -4.89 | -23.97 | 161 |
| 43 | Stochastic reversion · 1h | reversion | 60.42 | -39.58 | 664 | 39.6 | -31.55 | -3.22 | -36.36 | 435 |
| 44 | EMA 20/50 cross · 1h | trend | 60.19 | -39.81 | 194 | 11.3 | -27.37 | -6.23 | -28.31 | 114 |
| 45 | Max aggression: 5-day momentum | meta | 59.14 | -40.86 | 40 | 35.0 | -42.37 | -1.29 | -60.88 | 23 |
| 46 | Max aggression: 1-day momentum | meta | 59.06 | -40.94 | 52 | 28.8 | -33.10 | -1.13 | -55.29 | 35 |
| 47 | Heikin-Ashi · 1h | trend | 58.13 | -41.87 | 842 | 26.4 | -36.40 | -5.42 | -38.32 | 598 |
| 48 | ROC + volume · 1h | momentum | 57.73 | -42.27 | 706 | 29.2 | -31.26 | -4.87 | -35.25 | 316 |
| 49 | Triple EMA stack · 1h | trend | 56.82 | -43.18 | 278 | 17.3 | -29.16 | -6.11 | -29.77 | 163 |
| 50 | EMA 9/21 cross · 1h | trend | 56.20 | -43.80 | 438 | 17.6 | -26.38 | -4.55 | -30.69 | 256 |
| 51 | OBV trend · 1h | momentum | 54.12 | -45.88 | 545 | 21.5 | -37.81 | -8.41 | -38.12 | 246 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.79 | -8.47 | -58.21 | 614 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.89 | -7.95 | -54.23 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.56 | -31.89 | -98.58 | 5241 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.70 | -26.28 | -83.94 | 1350 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.57 | -37.72 | -92.68 | 2243 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.44 | -23.02 | -88.86 | 1775 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.50 | -26.79 | -88.70 | 2142 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.75 | -22.70 | -82.75 | 1783 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.27 | -36.72 | -97.35 | 3196 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.55 | -37.63 | -95.63 | 3209 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.63 | -31.22 | -91.63 | 2262 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.43 | -28.37 | -79.58 | 1481 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.64 | -46.58 | -99.65 | 5978 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -38.75 | -5.31 | -44.46 | 472 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.12 | -26.24 | -90.44 | 2331 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.23 | -34.66 | -93.23 | 2968 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.87 | -99.69 | 5669 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.42 | -33.10 | -91.60 | 2082 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.98 | -23.50 | -54.49 | 649 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.60 | -24.01 | -83.80 | 1897 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.64 | -9.19 | -54.82 | 1124 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.61 | -42.75 | -95.65 | 2995 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.50 | -3.77 | -36.46 | 224 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.79 | -5.15 | -45.54 | 459 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -47.53 | -99.01 | 4850 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.71 | -18.85 | -68.37 | 1217 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.84 | -33.88 | -93.04 | 2591 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -33.91 | -3.66 | -39.68 | 398 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.35 | -4.86 | -46.36 | 231 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.60 | -26.69 | -80.99 | 1545 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -48.03 | -99.64 | 6068 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.46 | -28.07 | -92.49 | 2396 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.24 | -22.90 | -86.28 | 1916 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.43 | -28.20 | -91.49 | 2080 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.01 | -41.64 | -98.02 | 3853 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.89 | -37.22 | -90.12 | 2212 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.39 | -21.71 | -63.41 | 806 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.64 | -15.28 | -61.89 | 1076 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.83 | -16.06 | -86.15 | 1832 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.99 | -42.80 | -98.00 | 4208 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -101.08 | -99.89 | 7702 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.77 | -5.39 | -42.78 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -32.36 | -4.23 | -38.11 | 230 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T23:05 | OBV trend · 1h | buy | BTC-USD | 2.71 | — | entry |
| 2026-12-30T23:05 | OBV trend · 1h | sell | ETH-USD | 2.71 | 0.01 | rebalance down |
| 2026-12-30T23:00 | Volume breakout · 1h | buy | BTC-USD | 17.14 | — | entry signal |
| 2026-12-30T23:00 | Keltner breakout · 1h | buy | BTC-USD | 17.07 | — | entry signal |
| 2026-12-30T23:00 | Bollinger breakout · 1h | buy | BTC-USD | 16.57 | — | entry signal |
| 2026-12-30T23:00 | Donchian 55/20 · 1h | buy | BTC-USD | 16.45 | — | entry signal |
| 2026-12-30T23:00 | Donchian 20/10 · 1h | buy | BTC-USD | 15.63 | — | entry signal |
| 2026-12-30T23:00 | RSI momentum · 1h | buy | BTC-USD | 3.33 | — | entry signal |
| 2026-12-30T23:00 | RSI momentum · 1h | sell | ETH-USD | 3.33 | 0.01 | rebalance down |
| 2026-12-30T23:00 | ROC + volume · 1h | buy | BTC-USD | 14.44 | — | entry signal |
| 2026-12-30T23:00 | Parabolic SAR · 1h | buy | ETH-USD | 5.97 | — | entry signal |
| 2026-12-30T23:00 | Parabolic SAR · 1h | buy | BTC-USD | 12.30 | — | entry signal |
| 2026-12-30T23:00 | Triple EMA stack · 1h | buy | BTC-USD | 14.21 | — | entry signal |
| 2026-12-30T23:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 5.47 | — | entry signal |
| 2026-12-30T22:00 | Connors RSI(2) · 1h | sell | ETH-USD | 9.89 | 0.03 | exit signal |
| 2026-12-30T22:00 | OBV trend · 1h | buy | ETH-USD | 13.46 | — | entry signal |
| 2026-12-30T22:00 | Trend pullback · 1h | buy | ETH-USD | 19.70 | — | entry signal |
| 2026-12-30T22:00 | ADX DI cross · 1h | buy | SOL-USD | 3.52 | — | entry signal |
| 2026-12-30T22:00 | ADX DI cross · 1h | sell | BTC-USD | 3.52 | -0.01 | rebalance down |
| 2026-12-30T22:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 9.34 | — | entry signal |
| 2026-12-30T21:00 | Connors RSI(2) · 1h | buy | ETH-USD | 1.82 | — | rebalance up |
| 2026-12-30T21:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 6.96 | -0.07 | exit signal |
| 2026-12-30T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | SQQQ | 105.24 | 0.57 | target is flat |
| 2026-12-30T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | SQQQ | 86.67 | -0.76 | target is flat |
| 2026-12-30T20:55 | Opening range 30m | sell | SQQQ | 21.12 | 0.31 | end-of-day flatten |
| 2026-12-30T20:55 | Opening range 15m | sell | SQQQ | 18.11 | 0.26 | end-of-day flatten |
| 2026-12-30T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | SQQQ | 87.43 | — | entry |
| 2026-12-30T20:30 | VWAP reversion · 1h | buy | SOXL | 10.35 | — | entry signal |
| 2026-12-30T20:30 | VWAP reversion · 1h | buy | META | 10.36 | — | entry signal |
| 2026-12-30T20:30 | VWAP reversion · 1h | buy | IWM | 10.36 | — | entry signal |
| 2026-12-30T20:30 | VWAP reversion · 1h | buy | COIN | 10.36 | — | entry signal |
| 2026-12-30T20:30 | VWAP reversion · 1h | sell | TSLA | 7.82 | 0.06 | rebalance down |
| 2026-12-30T20:30 | VWAP reversion · 1h | sell | MSTR | 7.66 | -0.06 | rebalance down |
| 2026-12-30T20:30 | VWAP reversion · 1h | sell | ETHU | 7.78 | 0.02 | rebalance down |
| 2026-12-30T20:30 | Connors RSI(2) · 1h | buy | UPRO | 6.25 | — | rebalance up |
| 2026-12-30T20:30 | Connors RSI(2) · 1h | sell | GOOGL | 8.07 | -0.03 | exit signal |
| 2026-12-30T20:30 | OBV trend · 1h | buy | BITX | 2.70 | — | rebalance up |
| 2026-12-30T20:30 | Trend pullback · 1h | buy | TSLA | 19.66 | — | entry signal |
| 2026-12-30T20:30 | EMA 20/50 cross · 1h | sell | GOOGL | 4.49 | 0.02 | exit signal |
| 2026-12-30T20:25 | Agent | sell | AMZN | 15.19 | 0.03 | selected signal exited |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
