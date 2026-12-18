# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-18T18:00:05.000138+00:00 · 103303 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.68 (-24.32%)

Closed trades 355, win rate 39.7%, fees £8.88, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-18 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, BHVN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-17)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 27.11 · VIX 20.38 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.5, META 6.3, AMD 4.3, LABU 4.2, QQQ 3.4, AMZN 3.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 31656 decisions in 3198 calls, $0.3986 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-18T18:00 | 11 / 11 / 8 | cash |  |
| Breezy | 2026-12-18T18:00 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-18T18:00 | 3 / 24 / 3 | MSTR 73% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| RSI(14) reversion | ETHU | 2.03 | +7.95% | 7 |
| MFI reversion | BITX | 2.00 | +9.64% | 8 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |
| Z-score reversion | ETHU | 1.92 | +8.30% | 8 |
| Squeeze breakout | ETHU | 1.90 | +10.00% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 117.83 | 17.83 | 0 | — | 7.75 | 2.51 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.15 | 13.15 | 52 | 42.3 | 8.74 | 1.86 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.04 | 5.04 | 37 | 54.1 | -0.09 | 0.19 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.64 | 3.90 | -4.07 | 221 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.29 | 2.29 | 0 | — | -1.92 | -0.33 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 102.09 | 2.09 | 36 | 27.8 | 6.58 | 1.64 | -4.14 | 22 |
| 7 | Copy: Insider buying | copy | 102.00 | 2.00 | 86 | 45.3 | 9.78 | 1.62 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.23 | 0.23 | 0 | — | 0.87 | 0.32 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.73 | -2.27 | 0 | — | -5.48 | -1.17 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.94 | -4.06 | 229 | 33.6 | -0.42 | -0.13 | -7.39 | 53 |
| 13 | Agent (rotation) | meta | 95.84 | -4.16 | 380 | 35.8 | 0.82 | 0.31 | -9.58 | 245 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.02 | -5.98 | 0 | — | -7.33 | -1.32 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.70 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.51 | -13.49 | 637 | 36.1 | -3.26 | -0.88 | -10.11 | 517 |
| 20 | Trend pullback · 1h | trend | 85.55 | -14.45 | 136 | 22.8 | -9.09 | -6.14 | -9.98 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 84.73 | -15.27 | 102 | 19.6 | -7.46 | -2.07 | -13.14 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -4.80 | -1.24 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 79.27 | -20.73 | 28 | 21.4 | -13.48 | -3.39 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.57 | -21.43 | 3 | 0.0 | -8.08 | -0.67 | -27.46 | 1 |
| 26 | Opening range 15m | breakout | 76.52 | -23.48 | 830 | 33.7 | -13.64 | -3.55 | -18.79 | 675 |
| 27 | Agent | meta | 75.68 | -24.32 | 355 | 39.7 | -19.37 | -4.08 | -23.53 | 214 |
| 28 | Parabolic SAR · 1h | trend | 75.40 | -24.60 | 292 | 28.8 | -25.29 | -4.19 | -33.80 | 198 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.87 | -3.85 | -24.36 | 137 |
| 30 | Volume breakout · 1h | breakout | 73.05 | -26.95 | 254 | 35.4 | -17.14 | -7.64 | -17.88 | 61 |
| 31 | Keltner breakout · 1h | breakout | 71.65 | -28.35 | 190 | 25.3 | -24.85 | -5.20 | -29.80 | 156 |
| 32 | Connors RSI(2) · 1h | reversion | 71.27 | -28.73 | 295 | 39.3 | -13.83 | -6.75 | -13.92 | 71 |
| 33 | ADX DI cross · 1h | trend | 69.63 | -30.37 | 353 | 20.7 | -36.65 | -5.91 | -41.82 | 311 |
| 34 | Donchian 55/20 · 1h | breakout | 69.27 | -30.73 | 124 | 12.9 | -29.95 | -7.63 | -32.31 | 91 |
| 35 | Ichimoku · 1h | trend | 69.24 | -30.76 | 145 | 14.5 | -22.60 | -5.93 | -24.63 | 89 |
| 36 | Daily: Momentum burst | daily | 67.67 | -32.33 | 41 | 14.6 | -33.14 | -4.23 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 67.23 | -32.77 | 271 | 25.5 | -27.94 | -5.36 | -35.19 | 200 |
| 38 | MACD zero-line · 1h | trend | 67.23 | -32.77 | 251 | 23.1 | -22.98 | -4.31 | -29.52 | 187 |
| 39 | Supertrend · 1h | trend | 66.27 | -33.73 | 280 | 22.1 | -31.26 | -4.90 | -38.09 | 216 |
| 40 | RSI momentum · 1h | momentum | 65.27 | -34.73 | 257 | 17.1 | -35.27 | -6.29 | -41.62 | 186 |
| 41 | Donchian 20/10 · 1h | breakout | 64.81 | -35.19 | 243 | 19.8 | -29.90 | -5.21 | -36.38 | 182 |
| 42 | Max aggression: 1-day momentum ⏸ | meta | 64.23 | -35.77 | 46 | 30.4 | -41.17 | -1.54 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 62.63 | -37.37 | 175 | 10.3 | -27.79 | -6.54 | -31.57 | 113 |
| 44 | Stochastic reversion · 1h | reversion | 62.45 | -37.55 | 599 | 38.2 | -34.34 | -3.35 | -40.68 | 446 |
| 45 | Max aggression: 5-day momentum ⏸ | meta | 61.43 | -38.57 | 37 | 35.1 | -56.37 | -2.14 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 60.76 | -39.24 | 745 | 25.1 | -37.44 | -5.49 | -43.39 | 614 |
| 47 | ROC + volume · 1h | momentum | 59.01 | -40.99 | 602 | 28.1 | -35.54 | -5.46 | -42.08 | 326 |
| 48 | Triple EMA stack · 1h | trend | 58.96 | -41.04 | 231 | 14.7 | -34.05 | -7.25 | -37.08 | 163 |
| 49 | Hold BTC | benchmark | 58.60 | -41.40 | 7 | 14.3 | -44.12 | -4.92 | -51.56 | 1 |
| 50 | OBV trend · 1h | momentum | 56.87 | -43.13 | 448 | 19.2 | -42.78 | -8.50 | -46.34 | 217 |
| 51 | EMA 9/21 cross · 1h | trend | 56.83 | -43.17 | 390 | 13.8 | -34.43 | -6.16 | -40.04 | 290 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.70 | -7.93 | -60.74 | 653 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.79 | -7.97 | -57.27 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.00 | -35.81 | -99.01 | 5450 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.66 | -25.75 | -83.53 | 1359 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.34 | -36.67 | -92.50 | 2252 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.36 | -24.56 | -89.75 | 1822 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.90 | -28.24 | -89.29 | 2152 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.49 | -22.33 | -84.29 | 1761 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.52 | -39.44 | -97.58 | 3301 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.80 | -40.34 | -95.86 | 3220 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.25 | -31.36 | -92.32 | 2161 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.21 | -27.19 | -78.78 | 1504 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -49.15 | -99.73 | 6132 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -49.23 | -6.93 | -54.68 | 498 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.54 | -27.85 | -91.90 | 2425 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.20 | -31.65 | -93.28 | 2967 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -56.64 | -99.77 | 5811 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.11 | -35.92 | -92.20 | 2111 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.59 | -20.77 | -51.90 | 651 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.24 | -24.43 | -83.52 | 1850 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.24 | -9.52 | -61.18 | 1145 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.47 | -44.88 | -96.51 | 3069 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -27.73 | -2.90 | -34.95 | 230 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -38.68 | -4.91 | -48.15 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.14 | -51.02 | -99.16 | 4989 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.25 | -20.01 | -69.68 | 1222 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.04 | -36.17 | -94.13 | 2654 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.04 | -3.91 | -41.31 | 428 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.20 | -3.73 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.13 | -28.11 | -82.32 | 1579 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.46 | -99.74 | 6276 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.38 | -28.01 | -92.55 | 2490 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.34 | -21.88 | -86.76 | 1968 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.94 | -27.19 | -91.23 | 2084 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -46.34 | -98.35 | 3974 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.47 | -40.41 | -90.61 | 2242 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.97 | -27.78 | -68.29 | 818 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.70 | -16.14 | -65.96 | 1101 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.50 | -16.42 | -86.69 | 1786 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -44.74 | -98.29 | 4331 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -92.32 | -99.91 | 7949 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.20 | -3.82 | -42.25 | 200 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.78 | -5.04 | -44.98 | 268 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-18T18:00 | Bollinger breakout · 1h | buy | SOL-USD | 2.63 | — | entry signal |
| 2026-12-18T18:00 | OBV trend · 1h | buy | SOL-USD | 3.18 | — | entry signal |
| 2026-12-18T18:00 | Triple EMA stack · 1h | buy | SOL-USD | 2.51 | — | entry signal |
| 2026-12-18T18:00 | Triple EMA stack · 1h | buy | GOOGL | 3.47 | — | entry |
| 2026-12-18T18:00 | Triple EMA stack · 1h | buy | DOGE-USD | 3.47 | — | entry |
| 2026-12-18T18:00 | Triple EMA stack · 1h | sell | TSLA | 3.16 | 0.11 | rebalance down |
| 2026-12-18T18:00 | Triple EMA stack · 1h | sell | TQQQ | 3.22 | 0.14 | rebalance down |
| 2026-12-18T18:00 | Triple EMA stack · 1h | sell | AMZN | 3.08 | 0.07 | rebalance down |
| 2026-12-18T17:55 | Agent (rotation) | sell | MSFT | 8.01 | 0.03 | selected signal exited |
| 2026-12-18T17:55 | Gap and go | sell | MSFT | 26.08 | 0.11 | stop-loss |
| 2026-12-18T17:35 | OBV trend · 1h | buy | SPY | 4.07 | — | entry |
| 2026-12-18T17:35 | OBV trend · 1h | sell | NVDA | 4.10 | 0.04 | target is flat |
| 2026-12-18T17:35 | OBV trend · 1h | sell | GOOGL | 3.16 | -0.00 | target is flat |
| 2026-12-18T17:30 | Keltner breakout · 1h | buy | SOXL | 4.00 | — | entry signal |
| 2026-12-18T17:30 | OBV trend · 1h | buy | GOOGL | 3.16 | — | entry signal |
| 2026-12-18T17:30 | OBV trend · 1h | sell | TQQQ | 3.16 | 0.16 | rebalance down |
| 2026-12-18T17:30 | MACD zero-line · 1h | buy | AAPL | 2.49 | — | entry signal |
| 2026-12-18T17:05 | ROC + volume · 1h | buy | SOL-USD | 2.47 | — | entry |
| 2026-12-18T17:05 | ROC + volume · 1h | sell | AMD | 2.97 | 0.12 | rebalance down |
| 2026-12-18T17:00 | Bollinger breakout · 1h | buy | DOGE-USD | 3.75 | — | entry signal |
| 2026-12-18T17:00 | ROC + volume · 1h | buy | QQQ | 1.49 | — | entry |
| 2026-12-18T17:00 | ROC + volume · 1h | buy | MSFT | 2.46 | — | entry |
| 2026-12-18T17:00 | ROC + volume · 1h | buy | LABU | 2.46 | — | entry |
| 2026-12-18T17:00 | ROC + volume · 1h | sell | UPRO | 2.99 | 0.15 | rebalance down |
| 2026-12-18T17:00 | ROC + volume · 1h | sell | TQQQ | 3.02 | 0.16 | rebalance down |
| 2026-12-18T17:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 4.07 | — | entry signal |
| 2026-12-18T17:00 | Heikin-Ashi · 1h | buy | BTC-USD | 4.07 | — | entry signal |
| 2026-12-18T17:00 | Heikin-Ashi · 1h | sell | AMZN | 3.50 | 0.07 | rebalance down |
| 2026-12-18T17:00 | Ichimoku · 1h | buy | ETH-USD | 7.55 | — | entry signal |
| 2026-12-18T17:00 | Ichimoku · 1h | sell | SOXL | 3.82 | 0.06 | rebalance down |
| 2026-12-18T17:00 | Ichimoku · 1h | sell | META | 3.73 | 0.05 | rebalance down |
| 2026-12-18T17:00 | ADX DI cross · 1h | buy | SOL-USD | 3.88 | — | entry signal |
| 2026-12-18T17:00 | ADX DI cross · 1h | buy | BTC-USD | 3.88 | — | entry signal |
| 2026-12-18T17:00 | Parabolic SAR · 1h | buy | DOGE-USD | 10.58 | — | entry signal |
| 2026-12-18T17:00 | Supertrend · 1h | buy | SOL-USD | 1.22 | — | entry signal |
| 2026-12-18T17:00 | Supertrend · 1h | buy | DOGE-USD | 2.55 | — | entry signal |
| 2026-12-18T17:00 | Supertrend · 1h | buy | BTC-USD | 2.55 | — | entry signal |
| 2026-12-18T16:35 | Day trade: Open breakout · TQQQ/SQQQ | buy | TQQQ | 105.12 | — | entry |
| 2026-12-18T16:35 | OBV trend · 1h | buy | NVDA | 4.05 | — | entry |
| 2026-12-18T16:35 | OBV trend · 1h | sell | SPY | 4.05 | -0.00 | target is flat |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-20 18:00:05.000138+00:00 -> 2026-12-18 18:10:05.000138+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
