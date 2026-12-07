# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T03:36:05.000170+00:00 · 87316 ticks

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
| Copy: Insider buying | 2026-12-04 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-04)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.33 · VIX 21.67 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.3, LABU 5.0, PLTR 4.6, SQQQ 4.4, IWM 4.2, AAPL 2.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 2940 decisions in 588 calls, $0.0411 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-07T03:36 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-07T03:36 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-07T03:36 | 1 / 4 / 0 | ETH-USD 60% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Stochastic reversion | LABU | 3.13 | +14.04% | 9 |
| Connors RSI(2) | LABU | 2.50 | +8.31% | 17 |
| Bollinger reversion | LABU | 2.50 | +7.84% | 8 |
| CCI reversion | TNA | 2.33 | +5.63% | 10 |
| Opening range 30m | TECL | 2.26 | +7.25% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 24.34 | 3.59 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.64 | 17.64 | 0 | — | 15.27 | 5.02 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.52 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.29 | 3.29 | 0 | — | 2.81 | 1.08 | -6.60 | 1 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 6.80 | 2.22 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.65 | -0.35 | 72 | 47.2 | 6.16 | 1.20 | -14.79 | 64 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.64 | -1.36 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 10 | Hold SPY | benchmark | 96.61 | -3.39 | 0 | — | -5.77 | -1.48 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.32 | -6.05 | 25 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.86 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.45 | -4.55 | 291 | 35.1 | 1.60 | 0.57 | -4.98 | 209 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.68 | -7.38 | 2 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -4.44 | -4.05 | -5.80 | 53 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.78 | -7.22 | 0 | — | -10.12 | -2.09 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.38 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.04 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.69 | -20.94 | 2 |
| 21 | Daily: Bullish score | daily | 83.15 | -16.85 | 24 | 20.8 | -18.23 | -4.18 | -19.08 | 21 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Squeeze breakout · 1h | breakout | 82.16 | -17.84 | 89 | 19.1 | -13.10 | -4.80 | -15.17 | 60 |
| 24 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.39 | -19.41 | 692 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -15.08 | -3.61 | -18.91 | 94 |
| 26 | Max aggression: 5-day momentum | meta | 78.03 | -21.97 | 30 | 40.0 | -49.12 | -1.89 | -67.33 | 21 |
| 27 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -22.78 | -4.84 | -25.44 | 209 |
| 28 | Parabolic SAR · 1h | trend | 75.52 | -24.48 | 252 | 30.6 | -25.74 | -5.46 | -26.04 | 182 |
| 29 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.40 | -4.42 | -26.27 | 155 |
| 30 | Connors RSI(2) · 1h | reversion | 74.36 | -25.64 | 269 | 39.4 | -15.83 | -7.08 | -16.17 | 73 |
| 31 | Max aggression: 1-day momentum | meta | 74.24 | -25.76 | 38 | 28.9 | -51.89 | -2.92 | -63.62 | 35 |
| 32 | Volume breakout · 1h | breakout | 73.74 | -26.26 | 226 | 34.1 | -18.35 | -8.12 | -19.91 | 58 |
| 33 | Keltner breakout · 1h | breakout | 73.57 | -26.43 | 164 | 25.0 | -24.79 | -5.55 | -25.65 | 136 |
| 34 | Ichimoku · 1h | trend | 73.39 | -26.61 | 129 | 15.5 | -24.11 | -5.86 | -24.75 | 89 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.34 | -26.66 | 3 | 0.0 | -21.24 | -2.59 | -33.66 | 1 |
| 36 | ADX DI cross · 1h | trend | 72.95 | -27.05 | 302 | 21.2 | -36.60 | -6.23 | -39.16 | 292 |
| 37 | Donchian 55/20 · 1h | breakout | 72.51 | -27.48 | 107 | 13.1 | -30.64 | -7.70 | -30.74 | 78 |
| 38 | Daily: Momentum burst | daily | 72.07 | -27.93 | 32 | 18.8 | -30.75 | -4.15 | -35.32 | 29 |
| 39 | Supertrend · 1h | trend | 67.15 | -32.85 | 247 | 21.1 | -36.26 | -6.21 | -37.52 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 66.49 | -33.51 | 237 | 24.9 | -31.94 | -7.86 | -33.43 | 189 |
| 41 | RSI momentum · 1h | momentum | 63.88 | -36.12 | 224 | 17.0 | -40.18 | -8.06 | -40.96 | 185 |
| 42 | Donchian 20/10 · 1h | breakout | 63.51 | -36.49 | 210 | 18.6 | -36.20 | -7.04 | -38.10 | 184 |
| 43 | MACD zero-line · 1h | trend | 62.99 | -37.01 | 226 | 21.2 | -33.48 | -7.96 | -34.51 | 186 |
| 44 | OBV trend · 1h | momentum | 62.95 | -37.05 | 374 | 19.3 | -36.39 | -8.49 | -36.46 | 187 |
| 45 | EMA 20/50 cross · 1h | trend | 62.55 | -37.45 | 150 | 9.3 | -35.84 | -9.52 | -35.93 | 114 |
| 46 | Triple EMA stack · 1h | trend | 61.48 | -38.52 | 197 | 14.7 | -34.56 | -7.75 | -35.25 | 135 |
| 47 | ROC + volume · 1h | momentum | 60.85 | -39.15 | 521 | 27.8 | -33.64 | -5.74 | -34.89 | 307 |
| 48 | Heikin-Ashi · 1h | trend | 60.35 | -39.65 | 647 | 24.3 | -43.02 | -7.43 | -44.94 | 604 |
| 49 | Stochastic reversion · 1h | reversion | 59.96 | -40.04 | 489 | 36.8 | -42.70 | -4.60 | -43.33 | 448 |
| 50 | Hold BTC | benchmark | 59.57 | -40.43 | 6 | 0.0 | -45.47 | -5.65 | -52.55 | 1 |
| 51 | EMA 9/21 cross · 1h | trend | 59.20 | -40.80 | 345 | 13.3 | -37.67 | -7.50 | -40.56 | 292 |
| 52 | MACD cross · 1h | trend | 53.65 | -46.35 | 560 | 22.1 | -53.62 | -8.60 | -57.06 | 492 |
| 53 | MFI reversion · 1h | reversion | 52.96 | -47.04 | 625 | 31.8 | -47.04 | -6.35 | -49.01 | 203 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.55 | -9.21 | -58.74 | 709 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.94 | -9.71 | -60.57 | 604 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -36.02 | -98.95 | 5346 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.93 | -29.10 | -83.08 | 1367 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.11 | -40.17 | -93.13 | 2331 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.80 | -26.41 | -90.86 | 1879 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.28 | -29.10 | -89.32 | 2197 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.73 | -22.80 | -84.74 | 1791 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.82 | -40.87 | -97.84 | 3349 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.80 | -40.93 | -95.82 | 3245 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.35 | -32.94 | -92.35 | 2156 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.22 | -27.30 | -78.23 | 1489 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -53.03 | -99.75 | 6307 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.12 | -31.01 | -92.19 | 2458 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.23 | -31.15 | -93.23 | 3010 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -54.28 | -99.78 | 5976 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.34 | -36.40 | -92.39 | 2170 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.88 | -17.72 | -49.36 | 649 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.02 | -21.31 | -79.15 | 1690 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.44 | -10.95 | -60.99 | 1152 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.74 | -44.42 | -96.77 | 3110 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -29.77 | -3.53 | -32.58 | 224 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -51.70 | -8.02 | -52.99 | 510 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -51.06 | -99.24 | 5114 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.70 | -20.65 | -68.80 | 1181 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.55 | -36.58 | -93.61 | 2641 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.43 | -4.94 | -48.94 | 287 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.63 | -5.12 | -44.61 | 453 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.41 | -27.33 | -81.53 | 1587 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -55.74 | -99.76 | 6449 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.23 | -28.80 | -93.44 | 2533 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.27 | -20.50 | -86.78 | 2071 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.28 | -27.48 | -92.84 | 2175 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.45 | -45.98 | -98.46 | 4082 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.22 | -40.46 | -90.27 | 2231 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.01 | -26.44 | -66.03 | 755 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.39 | -19.70 | -69.28 | 1117 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.68 | -17.11 | -87.93 | 1872 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.28 | -44.05 | -98.31 | 4416 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -81.40 | -99.91 | 8112 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -48.20 | -6.44 | -53.66 | 311 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T03:00 | Bollinger breakout · 1h | buy | ETH-USD | 7.06 | — | entry signal |
| 2026-12-07T03:00 | Bollinger breakout · 1h | sell | DOGE-USD | 3.47 | 0.05 | rebalance down |
| 2026-12-07T03:00 | Bollinger breakout · 1h | sell | BTC-USD | 3.59 | 0.14 | rebalance down |
| 2026-12-07T03:00 | OBV trend · 1h | buy | ETH-USD | 15.85 | — | entry signal |
| 2026-12-07T03:00 | MACD cross · 1h | buy | XRP-USD | 9.32 | — | entry signal |
| 2026-12-07T03:00 | MACD cross · 1h | buy | ETH-USD | 10.81 | — | entry signal |
| 2026-12-07T02:00 | OBV trend · 1h | buy | DOGE-USD | 15.76 | — | entry signal |
| 2026-12-07T02:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 6.25 | — | entry signal |
| 2026-12-07T01:05 | Keltner breakout · 1h | sell | SOL-USD | 18.04 | -0.43 | stop-loss |
| 2026-12-07T01:05 | Bollinger breakout · 1h | buy | XRP-USD | 3.04 | — | entry |
| 2026-12-07T01:05 | Bollinger breakout · 1h | buy | DOGE-USD | 6.62 | — | rebalance up |
| 2026-12-07T01:05 | Bollinger breakout · 1h | buy | BTC-USD | 3.36 | — | rebalance up |
| 2026-12-07T01:05 | Bollinger breakout · 1h | sell | SOL-USD | 13.02 | 0.25 | stop-loss |
| 2026-12-07T01:00 | ROC + volume · 1h | buy | DOGE-USD | 5.03 | — | rebalance up |
| 2026-12-07T01:00 | ROC + volume · 1h | sell | XRP-USD | 10.06 | -0.16 | exit signal |
| 2026-12-07T01:00 | ROC + volume · 1h | sell | SOL-USD | 10.07 | 0.22 | exit signal |
| 2026-12-07T01:00 | ROC + volume · 1h | sell | ETH-USD | 10.13 | -0.08 | exit signal |
| 2026-12-07T01:00 | ROC + volume · 1h | sell | BTC-USD | 10.09 | -0.12 | exit signal |
| 2026-12-07T01:00 | MACD zero-line · 1h | buy | DOGE-USD | 5.20 | — | rebalance up |
| 2026-12-07T01:00 | MACD zero-line · 1h | buy | BTC-USD | 5.26 | — | rebalance up |
| 2026-12-07T01:00 | MACD zero-line · 1h | sell | XRP-USD | 12.50 | -0.13 | exit signal |
| 2026-12-07T01:00 | MACD zero-line · 1h | sell | ETH-USD | 10.46 | 0.11 | exit signal |
| 2026-12-07T01:00 | MACD cross · 1h | sell | XRP-USD | 9.24 | 0.33 | exit signal |
| 2026-12-07T01:00 | MACD cross · 1h | sell | ETH-USD | 10.89 | 0.72 | exit signal |
| 2026-12-07T00:00 | MACD zero-line · 1h | buy | XRP-USD | 7.14 | — | rebalance up |
| 2026-12-07T00:00 | MACD zero-line · 1h | sell | SOL-USD | 10.44 | 0.27 | exit signal |
| 2026-12-07T00:00 | Triple EMA stack · 1h | buy | SOL-USD | 15.38 | — | entry signal |
| 2026-12-06T23:01 | Volume breakout · 1h | sell | BTC-USD | 18.15 | -0.38 | exit signal |
| 2026-12-06T22:00 | Heikin-Ashi · 1h | sell | ETH-USD | 15.06 | 0.48 | exit signal |
| 2026-12-06T22:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 15.04 | 0.71 | exit signal |
| 2026-12-06T20:00 | OBV trend · 1h | buy | SOL-USD | 15.83 | — | entry signal |
| 2026-12-06T20:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 6.96 | — | entry signal |
| 2026-12-06T19:00 | Heikin-Ashi · 1h | buy | ETH-USD | 5.00 | — | rebalance up |
| 2026-12-06T19:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 4.76 | — | rebalance up |
| 2026-12-06T19:00 | Heikin-Ashi · 1h | sell | XRP-USD | 4.71 | 0.11 | exit signal |
| 2026-12-06T19:00 | Heikin-Ashi · 1h | sell | SOL-USD | 10.10 | 0.22 | exit signal |
| 2026-12-06T19:00 | Heikin-Ashi · 1h | sell | BTC-USD | 10.06 | 0.18 | exit signal |
| 2026-12-06T14:00 | Squeeze breakout · 1h | buy | XRP-USD | 20.42 | — | entry signal |
| 2026-12-06T13:00 | Volume breakout · 1h | buy | BTC-USD | 18.53 | — | entry signal |
| 2026-12-06T13:00 | Keltner breakout · 1h | buy | SOL-USD | 18.47 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 03:36:05.000170+00:00 -> 2026-12-07 03:46:05.000170+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
