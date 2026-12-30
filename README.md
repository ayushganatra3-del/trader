# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T19:00:05.000137+00:00 · 120462 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.78 (-24.22%)

Closed trades 389, win rate 40.4%, fees £9.46, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.14 | -0.03 |
| PLTR | 15.11 | -0.06 |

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

Today: 37065 decisions in 3393 calls, $0.4627 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T19:00 | 6 / 9 / 15 | cash |  |
| Breezy | 2026-12-30T19:00 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-30T19:00 | 4 / 22 / 4 | MSTR 53% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.16 | 22.16 | 0 | — | 8.96 | 3.03 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.34 | 6.34 | 41 | 53.7 | 1.27 | 0.38 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.85 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.56 | 3.33 | -3.77 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.59 | 1.59 | 0 | — | 1.23 | 0.39 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 10 | Copy: Insider buying | copy | 99.59 | -0.41 | 96 | 45.8 | 13.24 | 2.08 | -12.34 | 75 |
| 11 | Hold SPY | benchmark | 98.73 | -1.27 | 0 | — | -4.17 | -0.87 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.71 | -5.33 | -6.43 | 38 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 94.93 | -5.07 | 0 | — | -5.51 | -0.99 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.41 | 1.51 | -7.47 | 212 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 83.68 | -16.32 | 719 | 35.9 | -7.28 | -2.07 | -11.06 | 468 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.06 | -2.11 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 79.63 | -20.37 | 28 | 21.4 | -12.57 | -3.34 | -14.53 | 16 |
| 24 | Trend pullback · 1h | trend | 78.55 | -21.45 | 167 | 21.0 | -12.81 | -4.53 | -13.24 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.59 | -22.41 | 3 | 0.0 | -13.00 | -1.36 | -26.90 | 1 |
| 26 | Agent | meta | 75.78 | -24.22 | 389 | 40.4 | -16.82 | -3.51 | -19.82 | 200 |
| 27 | Parabolic SAR · 1h | trend | 73.66 | -26.34 | 342 | 29.5 | -19.62 | -3.26 | -26.56 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.57 | -27.43 | 261 | 40.6 | -19.53 | -3.42 | -21.71 | 128 |
| 29 | Opening range 15m | breakout | 71.49 | -28.51 | 929 | 33.7 | -16.80 | -4.60 | -17.42 | 616 |
| 30 | Volume breakout · 1h | breakout | 68.54 | -31.46 | 291 | 33.7 | -20.21 | -6.96 | -21.48 | 63 |
| 31 | ADX DI cross · 1h | trend | 68.54 | -31.46 | 392 | 23.0 | -24.03 | -4.03 | -28.60 | 279 |
| 32 | Keltner breakout · 1h | breakout | 68.52 | -31.48 | 236 | 28.8 | -25.98 | -5.68 | -27.75 | 162 |
| 33 | Daily: Momentum burst | daily | 68.22 | -31.78 | 53 | 32.1 | -30.45 | -4.00 | -36.09 | 31 |
| 34 | Ichimoku · 1h | trend | 67.20 | -32.80 | 170 | 17.1 | -14.23 | -3.59 | -19.94 | 91 |
| 35 | Bollinger breakout · 1h | breakout | 66.40 | -33.60 | 332 | 28.0 | -24.39 | -4.69 | -29.02 | 208 |
| 36 | Donchian 55/20 · 1h | breakout | 65.57 | -34.43 | 154 | 16.2 | -25.64 | -6.13 | -26.58 | 95 |
| 37 | Supertrend · 1h | trend | 64.69 | -35.31 | 323 | 26.3 | -25.28 | -4.28 | -28.89 | 187 |
| 38 | Connors RSI(2) · 1h | reversion | 64.16 | -35.84 | 379 | 38.5 | -17.75 | -9.76 | -17.84 | 133 |
| 39 | RSI momentum · 1h | momentum | 64.09 | -35.91 | 292 | 21.9 | -26.90 | -5.01 | -30.49 | 171 |
| 40 | Donchian 20/10 · 1h | breakout | 62.42 | -37.58 | 292 | 23.6 | -25.32 | -4.73 | -28.38 | 187 |
| 41 | Hold BTC | benchmark | 62.39 | -37.61 | 7 | 14.3 | -40.08 | -3.76 | -49.18 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.16 | -37.84 | 288 | 26.0 | -22.32 | -4.83 | -23.64 | 163 |
| 43 | Stochastic reversion · 1h | reversion | 60.26 | -39.74 | 664 | 39.6 | -30.60 | -3.01 | -37.10 | 432 |
| 44 | EMA 20/50 cross · 1h | trend | 59.94 | -40.06 | 193 | 10.9 | -25.12 | -5.57 | -25.81 | 112 |
| 45 | Max aggression: 5-day momentum | meta | 59.55 | -40.45 | 40 | 35.0 | -41.95 | -1.27 | -60.88 | 23 |
| 46 | Max aggression: 1-day momentum | meta | 59.01 | -40.99 | 52 | 28.8 | -33.13 | -1.14 | -55.29 | 35 |
| 47 | Heikin-Ashi · 1h | trend | 58.23 | -41.77 | 842 | 26.4 | -35.80 | -5.35 | -37.85 | 599 |
| 48 | ROC + volume · 1h | momentum | 57.97 | -42.03 | 704 | 29.3 | -30.18 | -4.73 | -34.72 | 314 |
| 49 | Triple EMA stack · 1h | trend | 56.67 | -43.33 | 277 | 17.0 | -25.94 | -5.30 | -28.56 | 155 |
| 50 | EMA 9/21 cross · 1h | trend | 55.99 | -44.01 | 435 | 17.2 | -25.11 | -4.23 | -29.18 | 258 |
| 51 | OBV trend · 1h | momentum | 53.76 | -46.24 | 542 | 21.4 | -34.55 | -7.69 | -35.99 | 231 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.80 | -8.23 | -58.12 | 609 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.20 | -8.01 | -53.69 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.58 | -31.88 | -98.59 | 5252 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.68 | -26.27 | -83.82 | 1345 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.57 | -37.49 | -92.64 | 2235 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.75 | -23.21 | -88.93 | 1765 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.49 | -26.52 | -88.74 | 2129 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.42 | -22.38 | -82.43 | 1769 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.33 | -37.19 | -97.39 | 3184 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.57 | -37.58 | -95.61 | 3195 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.34 | -30.51 | -91.36 | 2244 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.46 | -28.37 | -79.58 | 1478 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -46.28 | -99.66 | 6013 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -38.03 | -5.04 | -45.59 | 463 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.23 | -26.34 | -90.47 | 2321 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.20 | -34.77 | -93.20 | 2971 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.78 | -99.69 | 5646 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.47 | -33.24 | -91.60 | 2073 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.97 | -23.48 | -54.25 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.69 | -24.11 | -83.75 | 1891 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.07 | -9.09 | -54.36 | 1117 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.61 | -42.61 | -95.62 | 2994 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.18 | -4.67 | -40.43 | 227 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -40.65 | -5.28 | -45.65 | 457 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -47.45 | -99.05 | 4839 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.62 | -18.77 | -68.16 | 1212 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.82 | -33.60 | -92.97 | 2578 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.26 | -3.70 | -39.68 | 385 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.51 | -4.90 | -46.29 | 228 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.50 | -26.28 | -80.76 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.98 | -99.65 | 6076 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.48 | -28.17 | -92.48 | 2393 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.96 | -23.25 | -87.04 | 1938 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.58 | -28.12 | -91.60 | 2080 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -41.78 | -98.09 | 3853 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.11 | -38.29 | -90.23 | 2206 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.18 | -21.75 | -63.20 | 803 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.41 | -15.27 | -61.71 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.08 | -16.08 | -86.08 | 1821 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.05 | -42.69 | -98.06 | 4216 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.48 | -99.89 | 7663 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.46 | -5.36 | -42.52 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -33.58 | -4.27 | -39.04 | 234 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T19:00 | RSI momentum · 1h | buy | PLTR | 4.78 | — | rebalance up |
| 2026-12-30T19:00 | RSI momentum · 1h | buy | MSFT | 4.76 | — | rebalance up |
| 2026-12-30T19:00 | RSI momentum · 1h | buy | ETHU | 4.89 | — | rebalance up |
| 2026-12-30T19:00 | RSI momentum · 1h | buy | ETH-USD | 3.65 | — | rebalance up |
| 2026-12-30T19:00 | RSI momentum · 1h | buy | BITX | 3.71 | — | rebalance up |
| 2026-12-30T19:00 | RSI momentum · 1h | sell | BTC-USD | 9.15 | -0.13 | exit signal |
| 2026-12-30T19:00 | ROC + volume · 1h | buy | ETHU | 2.90 | — | rebalance up |
| 2026-12-30T19:00 | MACD zero-line · 1h | sell | BTC-USD | 15.60 | -0.25 | exit signal |
| 2026-12-30T19:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 4.59 | -0.06 | exit signal |
| 2026-12-30T18:50 | Volume breakout · 1h | sell | PLTR | 16.87 | -0.35 | stop-loss |
| 2026-12-30T18:50 | ROC + volume · 1h | sell | PLTR | 14.37 | -0.19 | stop-loss |
| 2026-12-30T18:45 | VWAP reversion · 1h | buy | MSTR | 18.17 | — | entry |
| 2026-12-30T18:40 | Agent | buy | AMZN | 15.17 | — | following CCI reversion |
| 2026-12-30T18:35 | OBV trend · 1h | buy | MSTR | 7.16 | — | entry |
| 2026-12-30T18:35 | OBV trend · 1h | buy | ETHU | 8.99 | — | entry |
| 2026-12-30T18:35 | OBV trend · 1h | sell | TSLA | 4.49 | 0.00 | rebalance down |
| 2026-12-30T18:35 | OBV trend · 1h | sell | PLTR | 4.49 | -0.04 | rebalance down |
| 2026-12-30T18:35 | OBV trend · 1h | sell | AMZN | 4.50 | -0.02 | rebalance down |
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

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
