# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T08:00:05.000133+00:00 · 121231 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.89 (-24.11%)

Closed trades 393, win rate 40.5%, fees £9.51, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMD | 15.22 | +0.08 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, KYMR 12%, PRLD 12%, TEAM 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: timed out |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 23.05 · VIX 16.82 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 7110 decisions in 1422 calls, $0.0992 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T08:00 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-31T08:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-31T08:00 | 2 / 3 / 0 | ETH-USD 54% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| Stochastic reversion · 1h | MSFT | 2.08 | +2.67% | 3 |
| Bollinger reversion | ETHU | 1.98 | +2.81% | 10 |
| RSI(14) reversion | ETHU | 1.94 | +3.33% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.22 | 22.22 | 0 | — | 8.50 | 2.81 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.16 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 42 | 54.8 | 1.92 | 0.47 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.64 | -0.28 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.86 | 3.38 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.42 | 0.41 | 0 | — | -0.06 | 0.14 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.21 | -4.17 | 21 |
| 10 | Hold SPY | benchmark | 98.97 | -1.03 | 0 | — | -3.97 | -0.81 | -10.45 | 1 |
| 11 | Copy: Insider buying | copy | 98.92 | -1.08 | 97 | 45.4 | 14.10 | 2.19 | -12.34 | 75 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.71 | -5.29 | -6.43 | 38 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.05 | -4.95 | 0 | — | -4.89 | -0.86 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.40 | 1.50 | -7.47 | 213 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.22 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.76 | -5.57 | -6.08 | 13 |
| 19 | Opening range 30m | breakout | 83.46 | -16.54 | 720 | 36.0 | -7.10 | -2.01 | -11.06 | 466 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -11.19 | -2.87 | -14.61 | 75 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -3.19 | -0.93 | -7.31 | 89 |
| 23 | Daily: Bullish score | daily | 80.32 | -19.68 | 28 | 21.4 | -9.80 | -2.51 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.47 | -20.53 | 169 | 21.3 | -12.64 | -4.57 | -14.28 | 60 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.77 | -22.23 | 3 | 0.0 | -8.29 | -0.77 | -23.39 | 1 |
| 26 | Agent | meta | 75.89 | -24.11 | 393 | 40.5 | -16.01 | -3.30 | -19.17 | 200 |
| 27 | Parabolic SAR · 1h | trend | 74.44 | -25.56 | 343 | 29.4 | -18.13 | -2.93 | -26.56 | 197 |
| 28 | VWAP reversion · 1h | reversion | 72.60 | -27.40 | 262 | 40.5 | -20.53 | -3.63 | -21.71 | 134 |
| 29 | Opening range 15m | breakout | 71.30 | -28.70 | 930 | 33.8 | -16.76 | -4.57 | -17.47 | 611 |
| 30 | ADX DI cross · 1h | trend | 69.74 | -30.26 | 392 | 23.0 | -23.93 | -3.95 | -29.37 | 281 |
| 31 | Volume breakout · 1h | breakout | 68.99 | -31.01 | 291 | 33.7 | -20.00 | -6.68 | -21.82 | 65 |
| 32 | Keltner breakout · 1h | breakout | 68.76 | -31.24 | 236 | 28.8 | -25.57 | -5.51 | -27.20 | 162 |
| 33 | Daily: Momentum burst | daily | 68.21 | -31.79 | 53 | 32.1 | -23.79 | -3.55 | -30.20 | 31 |
| 34 | Bollinger breakout · 1h | breakout | 67.03 | -32.97 | 333 | 27.9 | -24.24 | -4.55 | -29.44 | 213 |
| 35 | Ichimoku · 1h | trend | 66.76 | -33.24 | 172 | 17.4 | -14.27 | -3.54 | -20.44 | 91 |
| 36 | Hold BTC | benchmark | 66.25 | -33.75 | 7 | 14.3 | -34.46 | -3.19 | -49.18 | 1 |
| 37 | Donchian 55/20 · 1h | breakout | 66.16 | -33.84 | 154 | 16.2 | -24.76 | -5.83 | -26.71 | 97 |
| 38 | Supertrend · 1h | trend | 66.00 | -34.00 | 324 | 26.5 | -21.57 | -3.57 | -26.67 | 184 |
| 39 | RSI momentum · 1h | momentum | 65.13 | -34.87 | 293 | 22.2 | -26.03 | -4.75 | -30.42 | 176 |
| 40 | Connors RSI(2) · 1h | reversion | 64.46 | -35.54 | 383 | 38.4 | -17.03 | -9.11 | -17.68 | 134 |
| 41 | Donchian 20/10 · 1h | breakout | 62.98 | -37.02 | 292 | 23.6 | -25.60 | -4.66 | -29.11 | 192 |
| 42 | MACD zero-line · 1h | trend | 61.80 | -38.20 | 288 | 26.0 | -22.75 | -4.87 | -24.03 | 162 |
| 43 | Stochastic reversion · 1h | reversion | 60.47 | -39.53 | 664 | 39.6 | -31.79 | -3.23 | -36.36 | 433 |
| 44 | EMA 20/50 cross · 1h | trend | 60.34 | -39.66 | 194 | 11.3 | -27.28 | -6.16 | -28.25 | 117 |
| 45 | Max aggression: 5-day momentum | meta | 59.19 | -40.81 | 40 | 35.0 | -42.37 | -1.28 | -60.88 | 23 |
| 46 | Max aggression: 1-day momentum | meta | 59.11 | -40.89 | 52 | 28.8 | -33.10 | -1.12 | -55.29 | 35 |
| 47 | Heikin-Ashi · 1h | trend | 58.87 | -41.12 | 846 | 26.7 | -35.59 | -5.18 | -38.35 | 603 |
| 48 | ROC + volume · 1h | momentum | 58.45 | -41.55 | 706 | 29.2 | -30.56 | -4.67 | -35.30 | 320 |
| 49 | Triple EMA stack · 1h | trend | 57.12 | -42.88 | 278 | 17.3 | -28.95 | -6.00 | -29.77 | 165 |
| 50 | EMA 9/21 cross · 1h | trend | 56.83 | -43.17 | 438 | 17.6 | -24.71 | -4.18 | -30.20 | 254 |
| 51 | OBV trend · 1h | momentum | 54.69 | -45.31 | 545 | 21.5 | -37.70 | -8.26 | -38.52 | 252 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.01 | -8.20 | -57.66 | 603 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.39 | -8.00 | -54.23 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.61 | -31.71 | -98.61 | 5268 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.99 | -24.32 | -83.57 | 1343 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.48 | -36.71 | -92.54 | 2246 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.23 | -22.26 | -88.59 | 1773 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.14 | -25.44 | -88.55 | 2137 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.74 | -22.26 | -82.74 | 1786 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.28 | -35.83 | -97.31 | 3202 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.55 | -36.64 | -95.57 | 3219 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.37 | -29.74 | -91.37 | 2256 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.46 | -27.86 | -79.55 | 1486 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.63 | -44.33 | -99.63 | 5966 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.32 | -4.98 | -44.46 | 471 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.03 | -25.50 | -90.28 | 2326 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.49 | -34.77 | -93.49 | 2993 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -48.53 | -99.68 | 5672 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.55 | -32.67 | -91.55 | 2081 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.76 | -22.83 | -54.08 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.48 | -23.35 | -83.68 | 1899 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.56 | -8.78 | -54.49 | 1126 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.57 | -40.84 | -95.57 | 3003 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.73 | -4.76 | -40.95 | 231 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.44 | -5.04 | -45.54 | 459 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.99 | -45.43 | -98.99 | 4850 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.93 | -18.82 | -68.15 | 1217 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.78 | -32.63 | -92.93 | 2589 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.22 | -3.68 | -39.68 | 399 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.35 | -4.82 | -46.36 | 231 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.27 | -25.39 | -80.85 | 1542 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -45.92 | -99.63 | 6076 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.39 | -27.14 | -92.42 | 2391 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.12 | -22.26 | -86.16 | 1909 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.30 | -27.35 | -91.37 | 2065 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.98 | -39.66 | -97.98 | 3848 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.71 | -34.67 | -89.98 | 2203 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.23 | -21.10 | -63.37 | 808 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.68 | -14.66 | -61.45 | 1073 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.96 | -15.92 | -86.27 | 1849 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.97 | -41.15 | -97.98 | 4214 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -90.70 | -99.89 | 7707 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.48 | -5.29 | -42.78 | 191 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -32.62 | -4.24 | -38.11 | 228 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T08:00 | Heikin-Ashi · 1h | sell | ETH-USD | 11.92 | 0.30 | exit signal |
| 2026-12-31T08:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 11.85 | 0.23 | exit signal |
| 2026-12-31T07:10 | Bollinger breakout · 1h | sell | XRP-USD | 5.71 | -0.07 | stop-loss |
| 2026-12-31T07:00 | Heikin-Ashi · 1h | sell | SOL-USD | 8.58 | 0.04 | exit signal |
| 2026-12-31T07:00 | Heikin-Ashi · 1h | sell | BTC-USD | 11.79 | 0.16 | exit signal |
| 2026-12-31T05:00 | Ichimoku · 1h | buy | SOL-USD | 16.74 | — | entry signal |
| 2026-12-31T05:00 | Ichimoku · 1h | buy | DOGE-USD | 16.74 | — | entry signal |
| 2026-12-31T05:00 | Triple EMA stack · 1h | buy | DOGE-USD | 3.20 | — | entry signal |
| 2026-12-31T05:00 | Triple EMA stack · 1h | sell | BTC-USD | 3.20 | 0.09 | rebalance down |
| 2026-12-31T04:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 4.17 | — | entry signal |
| 2026-12-31T02:45 | OBV trend · 1h | buy | BTC-USD | 4.07 | — | rebalance up |
| 2026-12-31T02:45 | OBV trend · 1h | sell | ETH-USD | 4.42 | 0.18 | rebalance down |
| 2026-12-31T02:00 | ROC + volume · 1h | buy | DOGE-USD | 6.24 | — | entry signal |
| 2026-12-31T02:00 | ROC + volume · 1h | sell | ETH-USD | 3.16 | 0.07 | rebalance down |
| 2026-12-31T02:00 | ROC + volume · 1h | sell | BTC-USD | 3.08 | 0.06 | rebalance down |
| 2026-12-31T02:00 | MACD zero-line · 1h | buy | XRP-USD | 15.41 | — | entry signal |
| 2026-12-31T01:00 | Volume breakout · 1h | buy | XRP-USD | 17.24 | — | entry signal |
| 2026-12-31T01:00 | Keltner breakout · 1h | buy | SOL-USD | 5.45 | — | entry signal |
| 2026-12-31T01:00 | Keltner breakout · 1h | buy | ETH-USD | 9.82 | — | entry signal |
| 2026-12-31T01:00 | Keltner breakout · 1h | buy | DOGE-USD | 9.82 | — | entry signal |
| 2026-12-31T01:00 | Keltner breakout · 1h | sell | BTC-USD | 7.66 | 0.16 | rebalance down |
| 2026-12-31T01:00 | Bollinger breakout · 1h | buy | XRP-USD | 5.78 | — | entry signal |
| 2026-12-31T01:00 | Bollinger breakout · 1h | buy | SOL-USD | 11.18 | — | entry signal |
| 2026-12-31T01:00 | Bollinger breakout · 1h | buy | DOGE-USD | 11.18 | — | entry signal |
| 2026-12-31T01:00 | Bollinger breakout · 1h | sell | ETH-USD | 5.76 | 0.11 | rebalance down |
| 2026-12-31T01:00 | Bollinger breakout · 1h | sell | BTC-USD | 5.79 | 0.12 | rebalance down |
| 2026-12-31T01:00 | Donchian 55/20 · 1h | buy | SOL-USD | 16.26 | — | entry signal |
| 2026-12-31T01:00 | Donchian 55/20 · 1h | buy | ETH-USD | 16.55 | — | entry signal |
| 2026-12-31T01:00 | Donchian 20/10 · 1h | buy | SOL-USD | 4.54 | — | entry signal |
| 2026-12-31T01:00 | Donchian 20/10 · 1h | buy | ETH-USD | 8.99 | — | entry signal |
| 2026-12-31T01:00 | Donchian 20/10 · 1h | buy | DOGE-USD | 8.99 | — | entry signal |
| 2026-12-31T01:00 | Donchian 20/10 · 1h | sell | BTC-USD | 7.01 | 0.15 | rebalance down |
| 2026-12-31T01:00 | RSI momentum · 1h | buy | BTC-USD | 4.72 | — | rebalance up |
| 2026-12-31T01:00 | RSI momentum · 1h | sell | ETH-USD | 5.22 | 0.20 | rebalance down |
| 2026-12-31T01:00 | ROC + volume · 1h | buy | SOL-USD | 14.39 | — | entry signal |
| 2026-12-31T01:00 | MACD zero-line · 1h | buy | SOL-USD | 15.48 | — | entry signal |
| 2026-12-31T01:00 | MACD zero-line · 1h | buy | DOGE-USD | 15.48 | — | entry signal |
| 2026-12-31T01:00 | Triple EMA stack · 1h | buy | SOL-USD | 14.14 | — | entry signal |
| 2026-12-31T01:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 5.03 | — | entry signal |
| 2026-12-31T01:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 5.23 | — | entry signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
