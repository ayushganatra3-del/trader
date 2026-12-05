# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-05T05:09:05.000153+00:00 · 84923 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.44 (-23.57%)

Closed trades 294, win rate 37.4%, fees £7.71, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-04 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-04)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.33 · VIX 21.67 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.3, LABU 5.0, PLTR 4.6, SQQQ 4.4, IWM 4.2, AAPL 2.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 4065 decisions in 813 calls, $0.0570 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-05T05:09 | 3 / 2 / 0 | XRP-USD 17% |  |
| Breezy | 2026-12-05T05:09 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-05T05:09 | 4 / 1 / 0 | ETH-USD 71% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Stochastic reversion | LABU | 3.83 | +17.20% | 10 |
| Connors RSI(2) | LABU | 2.98 | +9.56% | 19 |
| CCI reversion | TNA | 2.77 | +6.51% | 11 |
| Bollinger reversion | LABU | 2.50 | +7.83% | 9 |
| Bollinger reversion | TNA | 2.50 | +6.22% | 7 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 24.34 | 3.62 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.55 | 17.55 | 0 | — | 15.27 | 5.05 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.21 | 3.21 | 0 | — | 2.81 | 0.85 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 6.80 | 2.24 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.58 | -0.42 | 72 | 47.2 | 5.42 | 1.08 | -16.12 | 64 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.57 | -1.43 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 10 | Hold SPY | benchmark | 96.54 | -3.46 | 0 | — | -5.77 | -1.42 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.40 | -4.60 | 291 | 35.1 | 1.61 | 0.57 | -4.98 | 205 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -3.16 | -2.80 | -4.55 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.71 | -7.29 | 0 | — | -10.12 | -2.09 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.30 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.84 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.14 | -16.86 | 24 | 20.8 | -18.23 | -4.36 | -19.08 | 17 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 23 | Squeeze breakout · 1h | breakout | 81.25 | -18.75 | 89 | 19.1 | -15.17 | -5.68 | -15.61 | 61 |
| 24 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.34 | -19.41 | 692 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -12.79 | -3.12 | -16.83 | 95 |
| 26 | Max aggression: 5-day momentum | meta | 78.03 | -21.97 | 30 | 40.0 | -49.12 | -1.91 | -67.33 | 21 |
| 27 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -23.47 | -4.99 | -26.03 | 219 |
| 28 | Parabolic SAR · 1h | trend | 75.46 | -24.54 | 252 | 30.6 | -26.43 | -5.68 | -26.75 | 183 |
| 29 | VWAP reversion · 1h | reversion | 74.62 | -25.38 | 206 | 38.8 | -25.04 | -4.57 | -26.27 | 156 |
| 30 | Connors RSI(2) · 1h | reversion | 74.30 | -25.70 | 269 | 39.4 | -15.83 | -7.14 | -16.17 | 73 |
| 31 | Max aggression: 1-day momentum | meta | 74.24 | -25.76 | 38 | 28.9 | -52.31 | -2.98 | -63.62 | 36 |
| 32 | Volume breakout · 1h | breakout | 74.11 | -25.89 | 225 | 34.2 | -17.37 | -7.58 | -19.91 | 58 |
| 33 | Keltner breakout · 1h | breakout | 73.90 | -26.10 | 163 | 25.2 | -24.71 | -5.58 | -24.76 | 135 |
| 34 | Ichimoku · 1h | trend | 73.38 | -26.62 | 129 | 15.5 | -25.66 | -6.34 | -26.29 | 94 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.28 | -26.72 | 3 | 0.0 | -21.24 | -2.42 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 72.48 | -27.52 | 107 | 13.1 | -30.64 | -7.77 | -30.74 | 78 |
| 37 | Daily: Momentum burst | daily | 72.02 | -27.98 | 32 | 18.8 | -30.75 | -4.06 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.45 | -28.55 | 301 | 21.3 | -38.87 | -6.93 | -39.78 | 290 |
| 39 | Supertrend · 1h | trend | 66.74 | -33.26 | 247 | 21.1 | -38.67 | -6.82 | -38.67 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.28 | -34.72 | 236 | 24.6 | -34.19 | -8.74 | -34.32 | 188 |
| 41 | RSI momentum · 1h | momentum | 63.83 | -36.17 | 224 | 17.0 | -41.26 | -8.44 | -41.32 | 184 |
| 42 | OBV trend · 1h | momentum | 63.30 | -36.70 | 374 | 19.3 | -36.94 | -8.69 | -37.11 | 188 |
| 43 | EMA 20/50 cross · 1h | trend | 62.61 | -37.39 | 150 | 9.3 | -36.53 | -9.88 | -36.82 | 114 |
| 44 | MACD zero-line · 1h | trend | 62.30 | -37.70 | 223 | 20.6 | -35.07 | -8.58 | -35.19 | 186 |
| 45 | Donchian 20/10 · 1h | breakout | 61.87 | -38.13 | 210 | 18.6 | -38.97 | -7.97 | -38.97 | 183 |
| 46 | Triple EMA stack · 1h | trend | 61.51 | -38.49 | 197 | 14.7 | -35.52 | -8.09 | -35.74 | 138 |
| 47 | ROC + volume · 1h | momentum | 60.73 | -39.27 | 517 | 27.9 | -35.81 | -6.28 | -36.00 | 311 |
| 48 | Stochastic reversion · 1h | reversion | 60.10 | -39.90 | 486 | 36.8 | -42.50 | -4.61 | -43.19 | 453 |
| 49 | Heikin-Ashi · 1h | trend | 59.76 | -40.24 | 634 | 23.8 | -44.87 | -8.18 | -45.34 | 602 |
| 50 | EMA 9/21 cross · 1h | trend | 59.16 | -40.84 | 345 | 13.3 | -40.89 | -8.57 | -41.73 | 296 |
| 51 | Hold BTC | benchmark | 57.61 | -42.39 | 5 | 0.0 | -47.50 | -6.88 | -50.67 | 1 |
| 52 | MFI reversion · 1h | reversion | 54.28 | -45.72 | 620 | 31.8 | -45.59 | -6.16 | -46.17 | 201 |
| 53 | MACD cross · 1h | trend | 54.22 | -45.78 | 553 | 22.1 | -54.97 | -9.84 | -55.18 | 490 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.10 | -9.51 | -58.72 | 713 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -60.14 | -9.87 | -60.86 | 608 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.99 | -40.50 | -99.00 | 5373 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.80 | -31.30 | -82.82 | 1358 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.90 | -39.22 | -92.90 | 2313 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.30 | -28.36 | -90.47 | 1867 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.41 | -29.04 | -89.47 | 2195 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.29 | -23.66 | -85.34 | 1793 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.83 | -40.89 | -97.86 | 3345 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.86 | -40.21 | -95.87 | 3255 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.93 | -32.60 | -91.94 | 2128 |
| 65 | CCI reversion · 1h | reversion | 50.34 | -49.66 | 523 | 38.6 | -51.84 | -8.15 | -52.27 | 514 |
| 66 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.93 | -27.14 | -77.93 | 1481 |
| 67 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -57.22 | -99.76 | 6310 |
| 68 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.29 | -30.87 | -92.36 | 2462 |
| 69 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.04 | -32.17 | -93.10 | 2980 |
| 70 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -58.52 | -99.80 | 5986 |
| 71 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.29 | -35.79 | -92.37 | 2170 |
| 72 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.08 | -17.72 | -49.08 | 650 |
| 73 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.18 | -21.20 | -78.23 | 1634 |
| 74 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.86 | -12.09 | -61.02 | 1158 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.87 | -45.92 | -96.89 | 3119 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -26.89 | -2.91 | -32.63 | 246 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -55.57 | -99.25 | 5112 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.79 | -20.70 | -68.87 | 1181 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.78 | -36.99 | -93.81 | 2647 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.72 | -5.16 | -44.26 | 458 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -47.16 | -5.86 | -49.03 | 290 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.33 | -27.01 | -81.33 | 1594 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -60.92 | -99.78 | 6456 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.16 | -30.40 | -93.33 | 2542 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.25 | -21.04 | -86.58 | 2068 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.95 | -30.03 | -93.05 | 2164 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.42 | -48.07 | -98.47 | 4087 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.31 | -42.48 | -90.36 | 2221 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.72 | -26.54 | -65.72 | 752 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.31 | -22.02 | -69.31 | 1124 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.65 | -18.52 | -88.11 | 1894 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.35 | -47.16 | -98.39 | 4422 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -88.97 | -99.92 | 8133 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -48.51 | -6.77 | -53.77 | 305 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-05T05:00 | MFI reversion · 1h | buy | ETH-USD | 13.54 | — | entry signal |
| 2026-12-05T05:00 | MFI reversion · 1h | buy | DOGE-USD | 13.54 | — | entry signal |
| 2026-12-05T05:00 | CCI reversion · 1h | buy | XRP-USD | 4.57 | — | entry signal |
| 2026-12-05T05:00 | CCI reversion · 1h | buy | SOL-USD | 4.57 | — | entry signal |
| 2026-12-05T05:00 | CCI reversion · 1h | buy | ETH-USD | 4.57 | — | entry signal |
| 2026-12-05T05:00 | CCI reversion · 1h | buy | DOGE-USD | 4.57 | — | entry signal |
| 2026-12-05T05:00 | CCI reversion · 1h | buy | BTC-USD | 4.57 | — | entry signal |
| 2026-12-05T03:00 | Stochastic reversion · 1h | buy | DOGE-USD | 3.16 | — | entry signal |
| 2026-12-05T03:00 | Stochastic reversion · 1h | buy | BTC-USD | 3.16 | — | entry signal |
| 2026-12-05T03:00 | VWAP reversion · 1h | sell | XRP-USD | 18.59 | -0.44 | exit signal |
| 2026-12-05T03:00 | VWAP reversion · 1h | sell | SOL-USD | 18.46 | -0.58 | exit signal |
| 2026-12-05T03:00 | VWAP reversion · 1h | sell | ETH-USD | 18.54 | -0.50 | exit signal |
| 2026-12-05T01:00 | MFI reversion · 1h | buy | XRP-USD | 13.49 | — | entry signal |
| 2026-12-05T00:00 | Hold BTC | buy | BTC-USD | 58.73 | — | entry |
| 2026-12-05T00:00 | Stochastic reversion · 1h | buy | SOL-USD | 3.53 | — | entry |
| 2026-12-05T00:00 | VWAP reversion · 1h | buy | XRP-USD | 19.03 | — | entry signal |
| 2026-12-05T00:00 | VWAP reversion · 1h | buy | SOL-USD | 19.03 | — | entry signal |
| 2026-12-05T00:00 | VWAP reversion · 1h | buy | ETH-USD | 19.03 | — | entry signal |
| 2026-12-04T22:50 | VWAP reversion · 1h | sell | XRP-USD | 18.90 | -1.39 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T22:50 | VWAP reversion · 1h | sell | SOL-USD | 17.95 | -2.34 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T22:50 | VWAP reversion · 1h | sell | BTC-USD | 19.01 | -1.28 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-04T22:00 | Supertrend · 1h | sell | DOGE-USD | 13.09 | -0.69 | exit signal |
| 2026-12-04T21:05 | Supertrend · 1h | buy | DOGE-USD | 3.96 | — | rebalance up |
| 2026-12-04T21:05 | Supertrend · 1h | sell | ETH-USD | 9.46 | -0.33 | target is flat |
| 2026-12-04T21:00 | VWAP reversion · 1h | buy | XRP-USD | 20.28 | — | entry signal |
| 2026-12-04T21:00 | VWAP reversion · 1h | buy | SOL-USD | 20.28 | — | entry signal |
| 2026-12-04T21:00 | VWAP reversion · 1h | buy | BTC-USD | 20.28 | — | entry signal |
| 2026-12-04T20:55 | Agent (rotation) | sell | SQQQ | 8.01 | 0.03 | selected signal exited |
| 2026-12-04T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | SQQQ | 120.68 | -0.29 | target is flat |
| 2026-12-04T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | SQQQ | 88.47 | -0.77 | target is flat |
| 2026-12-04T20:55 | Opening range 30m | sell | SQQQ | 22.49 | 0.07 | end-of-day flatten |
| 2026-12-04T20:55 | Opening range 15m | sell | SQQQ | 20.18 | 0.12 | end-of-day flatten |
| 2026-12-04T20:40 | Agent | sell | IWM | 15.29 | 0.02 | selected signal exited |
| 2026-12-04T20:35 | Agent | sell | LABU | 15.29 | -0.02 | selected signal exited |
| 2026-12-04T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | SQQQ | 89.24 | — | entry |
| 2026-12-04T20:30 | Agent | buy | IWM | 15.27 | — | following CCI reversion, Williams %R |
| 2026-12-04T20:30 | Connors RSI(2) · 1h | buy | PLTR | 18.53 | — | entry signal |
| 2026-12-04T20:30 | Connors RSI(2) · 1h | buy | META | 18.53 | — | entry signal |
| 2026-12-04T20:30 | Connors RSI(2) · 1h | buy | IWM | 18.53 | — | entry signal |
| 2026-12-04T20:30 | Donchian 55/20 · 1h | buy | TNA | 3.68 | — | rebalance up |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-07 05:09:05.000153+00:00 -> 2026-12-05 05:19:05.000153+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-07 05:09:05.000153+00:00 -> 2026-12-05 05:19:05.000153+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
