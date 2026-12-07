# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T01:35:05.000126+00:00 · 87207 ticks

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

Today: 1305 decisions in 261 calls, $0.0183 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-07T01:35 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-07T01:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-07T01:35 | 1 / 4 / 0 | ETH-USD 53% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.58 | 17.58 | 0 | — | 15.27 | 5.02 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.52 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.23 | 3.23 | 0 | — | 2.81 | 1.08 | -6.60 | 1 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 6.80 | 2.22 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.60 | -0.40 | 72 | 47.2 | 6.16 | 1.20 | -14.79 | 64 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.59 | -1.41 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 10 | Hold SPY | benchmark | 96.56 | -3.44 | 0 | — | -5.77 | -1.48 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.32 | -6.05 | 25 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.86 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.41 | -4.59 | 291 | 35.1 | 1.60 | 0.57 | -4.98 | 209 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.68 | -7.38 | 2 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -4.44 | -4.05 | -5.80 | 53 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.73 | -7.27 | 0 | — | -10.12 | -2.09 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.38 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.04 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.69 | -20.94 | 2 |
| 21 | Daily: Bullish score | daily | 83.14 | -16.86 | 24 | 20.8 | -18.23 | -4.18 | -19.08 | 21 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Squeeze breakout · 1h | breakout | 81.68 | -18.32 | 89 | 19.1 | -13.57 | -5.01 | -15.17 | 60 |
| 24 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.39 | -19.41 | 692 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -15.08 | -3.61 | -18.91 | 94 |
| 26 | Max aggression: 5-day momentum | meta | 78.03 | -21.97 | 30 | 40.0 | -49.12 | -1.89 | -67.33 | 21 |
| 27 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -22.78 | -4.84 | -25.44 | 209 |
| 28 | Parabolic SAR · 1h | trend | 75.48 | -24.52 | 252 | 30.6 | -25.37 | -5.36 | -25.74 | 179 |
| 29 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.40 | -4.42 | -26.27 | 155 |
| 30 | Connors RSI(2) · 1h | reversion | 74.32 | -25.68 | 269 | 39.4 | -15.83 | -7.08 | -16.17 | 73 |
| 31 | Max aggression: 1-day momentum | meta | 74.24 | -25.76 | 38 | 28.9 | -51.89 | -2.92 | -63.62 | 35 |
| 32 | Volume breakout · 1h | breakout | 73.73 | -26.27 | 226 | 34.1 | -18.61 | -8.28 | -19.91 | 59 |
| 33 | Keltner breakout · 1h | breakout | 73.43 | -26.57 | 164 | 25.0 | -24.91 | -5.59 | -25.65 | 136 |
| 34 | Ichimoku · 1h | trend | 73.38 | -26.62 | 129 | 15.5 | -24.11 | -5.86 | -24.75 | 89 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.30 | -26.70 | 3 | 0.0 | -21.24 | -2.59 | -33.66 | 1 |
| 36 | ADX DI cross · 1h | trend | 72.52 | -27.48 | 302 | 21.2 | -37.08 | -6.35 | -39.16 | 292 |
| 37 | Donchian 55/20 · 1h | breakout | 72.49 | -27.51 | 107 | 13.1 | -30.64 | -7.70 | -30.74 | 78 |
| 38 | Daily: Momentum burst | daily | 72.03 | -27.97 | 32 | 18.8 | -30.75 | -4.15 | -35.32 | 29 |
| 39 | Supertrend · 1h | trend | 66.85 | -33.15 | 247 | 21.1 | -36.63 | -6.30 | -37.52 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 66.10 | -33.90 | 237 | 24.9 | -32.35 | -8.00 | -33.43 | 188 |
| 41 | RSI momentum · 1h | momentum | 63.85 | -36.15 | 224 | 17.0 | -40.53 | -8.17 | -40.96 | 185 |
| 42 | Donchian 20/10 · 1h | breakout | 63.13 | -36.87 | 210 | 18.6 | -36.68 | -7.18 | -38.10 | 184 |
| 43 | OBV trend · 1h | momentum | 62.95 | -37.05 | 374 | 19.3 | -36.52 | -8.49 | -36.61 | 185 |
| 44 | MACD zero-line · 1h | trend | 62.65 | -37.35 | 226 | 21.2 | -33.82 | -8.08 | -34.52 | 186 |
| 45 | EMA 20/50 cross · 1h | trend | 62.47 | -37.53 | 150 | 9.3 | -35.85 | -9.52 | -35.93 | 112 |
| 46 | Triple EMA stack · 1h | trend | 61.36 | -38.64 | 197 | 14.7 | -34.72 | -7.80 | -35.25 | 135 |
| 47 | ROC + volume · 1h | momentum | 60.73 | -39.27 | 521 | 27.8 | -34.07 | -5.78 | -35.19 | 306 |
| 48 | Heikin-Ashi · 1h | trend | 60.34 | -39.66 | 647 | 24.3 | -43.02 | -7.43 | -44.94 | 604 |
| 49 | Stochastic reversion · 1h | reversion | 59.96 | -40.04 | 489 | 36.8 | -42.70 | -4.60 | -43.33 | 448 |
| 50 | EMA 9/21 cross · 1h | trend | 59.17 | -40.83 | 345 | 13.3 | -38.04 | -7.61 | -40.56 | 292 |
| 51 | Hold BTC | benchmark | 58.73 | -41.27 | 6 | 0.0 | -46.24 | -5.80 | -52.55 | 1 |
| 52 | MACD cross · 1h | trend | 53.60 | -46.40 | 560 | 22.1 | -53.42 | -8.58 | -56.79 | 488 |
| 53 | MFI reversion · 1h | reversion | 52.96 | -47.04 | 625 | 31.8 | -46.16 | -6.33 | -48.16 | 202 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.83 | -9.26 | -58.97 | 711 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.95 | -9.71 | -60.58 | 604 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -36.41 | -98.97 | 5360 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.81 | -28.83 | -83.11 | 1362 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.06 | -39.68 | -93.08 | 2326 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.81 | -26.36 | -90.90 | 1876 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.22 | -28.94 | -89.27 | 2192 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.72 | -22.79 | -84.72 | 1791 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.84 | -41.01 | -97.86 | 3350 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.75 | -40.12 | -95.77 | 3232 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.21 | -32.23 | -92.21 | 2141 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.19 | -27.22 | -78.19 | 1485 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -53.72 | -99.75 | 6316 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.14 | -30.85 | -92.21 | 2457 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.23 | -31.13 | -93.24 | 3008 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -54.76 | -99.78 | 5972 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.36 | -36.26 | -92.41 | 2169 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.19 | -17.93 | -49.66 | 653 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.94 | -21.24 | -79.08 | 1686 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.43 | -10.92 | -61.09 | 1148 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.75 | -44.86 | -96.75 | 3104 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.62 | -3.51 | -34.55 | 226 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -51.75 | -8.03 | -53.03 | 510 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.24 | -52.07 | -99.24 | 5119 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.67 | -20.68 | -68.76 | 1182 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.54 | -36.33 | -93.60 | 2638 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.43 | -4.94 | -48.94 | 287 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -44.04 | -5.18 | -45.04 | 454 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.28 | -27.06 | -81.41 | 1582 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -57.26 | -99.77 | 6456 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.28 | -28.94 | -93.44 | 2539 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.31 | -20.56 | -86.78 | 2074 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.28 | -27.85 | -92.77 | 2182 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.45 | -46.26 | -98.46 | 4087 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.28 | -40.46 | -90.33 | 2233 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.99 | -26.29 | -66.01 | 754 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.17 | -19.49 | -69.27 | 1113 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.03 | -17.16 | -88.06 | 1884 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -45.22 | -98.32 | 4422 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -79.32 | -99.91 | 8110 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -48.75 | -6.51 | -54.15 | 314 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-06T13:00 | Keltner breakout · 1h | buy | DOGE-USD | 18.47 | — | entry signal |
| 2026-12-06T13:00 | Bollinger breakout · 1h | buy | DOGE-USD | 9.94 | — | entry signal |
| 2026-12-06T13:00 | Bollinger breakout · 1h | sell | SOL-USD | 3.68 | 0.13 | rebalance down |
| 2026-12-06T13:00 | Bollinger breakout · 1h | sell | BTC-USD | 3.58 | 0.10 | rebalance down |
| 2026-12-06T13:00 | Donchian 20/10 · 1h | buy | ETH-USD | 5.11 | — | entry signal |
| 2026-12-06T13:00 | Donchian 20/10 · 1h | buy | BTC-USD | 9.05 | — | entry signal |
| 2026-12-06T13:00 | Donchian 20/10 · 1h | sell | SOL-USD | 7.03 | 0.25 | rebalance down |
| 2026-12-06T13:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 7.14 | 0.35 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 01:35:05.000126+00:00 -> 2026-12-07 01:45:05.000126+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
