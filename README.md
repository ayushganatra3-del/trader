# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T17:25:05.000202+00:00 · 121792 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.30 (-24.70%)

Closed trades 396, win rate 40.2%, fees £9.56, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| TSLA | 15.05 | -0.01 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, KYMR 12%, PRLD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 23.05 · VIX 16.82 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 28491 decisions in 3105 calls, $0.3629 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T17:25 | 8 / 18 / 3 | TSLA 14% |  |
| Breezy | 2026-12-31T17:25 | 0 / 25 / 4 | cash |  |
| Boozy | 2026-12-31T17:25 | 8 / 21 / 0 | BITX 65% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.02 | 21.02 | 0 | — | 7.41 | 2.57 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 115.50 | 15.50 | 54 | 42.6 | 17.64 | 3.72 | -4.02 | 16 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.13 | 6.13 | 42 | 54.8 | 4.51 | 0.82 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.97 | -0.21 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 11.47 | 3.30 | -3.76 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.39 | 0.39 | 0 | — | -0.32 | 0.09 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 10 | Copy: Insider buying | copy | 98.66 | -1.34 | 97 | 45.4 | 13.48 | 2.12 | -12.34 | 76 |
| 11 | Hold SPY | benchmark | 97.78 | -2.22 | 0 | — | -4.09 | -0.96 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Agent (rotation) | meta | 95.23 | -4.77 | 420 | 35.7 | 6.56 | 1.79 | -7.47 | 214 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 93.75 | -6.25 | 0 | — | -5.52 | -0.98 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.46 | -6.54 | 66 | 25.8 | -6.04 | -0.64 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.73 | -5.61 | -6.06 | 13 |
| 19 | Opening range 30m | breakout | 83.79 | -16.21 | 720 | 36.0 | -5.89 | -1.66 | -11.06 | 458 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.30 | -2.18 | -11.85 | 69 |
| 22 | Agent (aggressive) | meta | 80.70 | -19.30 | 183 | 42.6 | -2.24 | -0.64 | -7.24 | 88 |
| 23 | Daily: Bullish score | daily | 79.38 | -20.62 | 28 | 21.4 | -11.29 | -2.98 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 78.94 | -21.06 | 170 | 21.2 | -13.07 | -4.81 | -14.06 | 59 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 76.50 | -23.50 | 3 | 0.0 | -7.91 | -0.89 | -23.39 | 1 |
| 26 | Agent | meta | 75.30 | -24.70 | 396 | 40.2 | -16.64 | -3.48 | -19.15 | 202 |
| 27 | Parabolic SAR · 1h | trend | 73.67 | -26.33 | 348 | 29.9 | -20.07 | -3.34 | -26.56 | 199 |
| 28 | VWAP reversion · 1h | reversion | 72.36 | -27.64 | 269 | 40.1 | -22.50 | -4.07 | -22.93 | 130 |
| 29 | Opening range 15m | breakout | 71.58 | -28.42 | 930 | 33.8 | -15.22 | -4.16 | -16.40 | 603 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -18.12 | -2.86 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.81 | -31.19 | 396 | 23.2 | -26.46 | -4.46 | -30.96 | 279 |
| 32 | Volume breakout · 1h | breakout | 68.33 | -31.67 | 293 | 33.8 | -17.50 | -6.13 | -18.81 | 61 |
| 33 | Keltner breakout · 1h | breakout | 68.06 | -31.94 | 243 | 28.8 | -27.74 | -6.18 | -28.84 | 164 |
| 34 | RSI momentum · 1h | momentum | 65.81 | -34.19 | 298 | 22.1 | -26.41 | -4.90 | -29.88 | 175 |
| 35 | Supertrend · 1h | trend | 65.03 | -34.97 | 329 | 27.1 | -22.27 | -3.89 | -26.05 | 188 |
| 36 | Bollinger breakout · 1h | breakout | 64.46 | -35.54 | 339 | 28.0 | -26.43 | -5.12 | -28.69 | 207 |
| 37 | Ichimoku · 1h | trend | 63.66 | -36.34 | 176 | 17.0 | -18.24 | -4.24 | -24.01 | 94 |
| 38 | Hold BTC | benchmark | 63.62 | -36.38 | 7 | 14.3 | -36.12 | -3.47 | -49.18 | 1 |
| 39 | Donchian 55/20 · 1h | breakout | 63.23 | -36.77 | 158 | 15.8 | -27.83 | -6.46 | -29.30 | 99 |
| 40 | Connors RSI(2) · 1h | reversion | 63.01 | -36.99 | 391 | 37.9 | -19.07 | -10.39 | -19.28 | 138 |
| 41 | MACD zero-line · 1h | trend | 61.77 | -38.23 | 291 | 25.8 | -22.32 | -4.79 | -24.08 | 160 |
| 42 | Max aggression: 1-day momentum | meta | 61.26 | -38.74 | 53 | 30.2 | -30.57 | -0.96 | -55.29 | 36 |
| 43 | Donchian 20/10 · 1h | breakout | 60.80 | -39.20 | 298 | 23.5 | -25.70 | -4.81 | -26.42 | 185 |
| 44 | Stochastic reversion · 1h | reversion | 59.79 | -40.21 | 670 | 39.3 | -33.04 | -3.42 | -36.33 | 436 |
| 45 | EMA 20/50 cross · 1h | trend | 59.09 | -40.91 | 200 | 12.0 | -27.45 | -6.28 | -28.29 | 116 |
| 46 | Heikin-Ashi · 1h | trend | 58.55 | -41.45 | 848 | 26.8 | -36.19 | -5.51 | -37.87 | 595 |
| 47 | EMA 9/21 cross · 1h | trend | 56.73 | -43.27 | 441 | 17.5 | -23.52 | -4.33 | -28.11 | 244 |
| 48 | ROC + volume · 1h | momentum | 56.45 | -43.55 | 713 | 29.3 | -30.93 | -4.90 | -33.95 | 307 |
| 49 | Triple EMA stack · 1h | trend | 56.44 | -43.56 | 280 | 17.1 | -33.88 | -7.87 | -34.35 | 164 |
| 50 | Max aggression: 5-day momentum | meta | 55.86 | -44.14 | 41 | 36.6 | -48.11 | -1.74 | -58.72 | 24 |
| 51 | OBV trend · 1h | momentum | 54.80 | -45.20 | 554 | 21.5 | -35.65 | -7.89 | -36.61 | 244 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.56 | -8.10 | -56.67 | 619 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.14 | -8.50 | -53.35 | 585 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.59 | -31.98 | -98.60 | 5274 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.75 | -25.32 | -82.96 | 1327 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.39 | -37.50 | -92.46 | 2240 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.14 | -22.90 | -88.42 | 1763 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.04 | -26.22 | -88.30 | 2129 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.81 | -23.18 | -82.81 | 1774 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.25 | -36.96 | -97.30 | 3196 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.59 | -37.40 | -95.59 | 3197 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.60 | -30.87 | -91.62 | 2268 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.23 | -28.15 | -79.41 | 1487 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.63 | -46.45 | -99.63 | 5951 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -39.20 | -5.38 | -44.55 | 471 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.86 | -25.87 | -90.13 | 2321 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.55 | -35.71 | -93.56 | 2985 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.94 | -99.68 | 5662 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.38 | -33.05 | -91.46 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.03 | -23.41 | -54.03 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.31 | -23.82 | -83.59 | 1890 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.62 | -8.97 | -53.71 | 1112 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.52 | -42.35 | -95.52 | 2996 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.81 | -5.30 | -42.12 | 203 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.63 | -5.45 | -45.54 | 461 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.99 | -47.47 | -99.00 | 4836 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.21 | -19.44 | -68.35 | 1218 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.69 | -33.15 | -92.79 | 2586 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.07 | -4.01 | -39.51 | 398 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.10 | -4.74 | -44.10 | 229 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.56 | -25.02 | -80.35 | 1540 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.62 | -47.68 | -99.63 | 6076 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.54 | -28.44 | -92.55 | 2407 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.28 | -23.06 | -86.39 | 1941 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.10 | -27.97 | -91.24 | 2079 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.00 | -41.50 | -98.00 | 3833 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.73 | -35.45 | -89.96 | 2184 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.39 | -21.63 | -63.39 | 809 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.45 | -14.35 | -60.31 | 1055 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.06 | -16.16 | -86.08 | 1841 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.97 | -42.62 | -97.98 | 4213 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.45 | -99.89 | 7684 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.27 | -5.50 | -39.54 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.24 | -4.66 | -41.35 | 244 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T17:25 | Agent (aggressive) | buy | TSLA | 40.36 | — | following Ichimoku, Z-score reversion |
| 2026-12-31T17:25 | Agent | buy | TSLA | 15.06 | — | following Ichimoku, Z-score reversion |
| 2026-12-31T17:25 | VWAP reversion · 1h | sell | COIN | 18.02 | -0.08 | target is flat |
| 2026-12-31T17:20 | EMA 20/50 cross · 1h | buy | TSLA | 3.79 | — | rebalance up |
| 2026-12-31T17:20 | EMA 20/50 cross · 1h | buy | SPY | 3.97 | — | rebalance up |
| 2026-12-31T17:20 | EMA 20/50 cross · 1h | buy | PLTR | 3.63 | — | rebalance up |
| 2026-12-31T17:20 | EMA 20/50 cross · 1h | buy | BTC-USD | 3.02 | — | rebalance up |
| 2026-12-31T17:20 | EMA 20/50 cross · 1h | buy | AMZN | 3.80 | — | rebalance up |
| 2026-12-31T17:20 | EMA 20/50 cross · 1h | sell | UPRO | 5.00 | -0.19 | stop-loss |
| 2026-12-31T17:15 | VWAP reversion · 1h | sell | SOXL | 18.00 | -0.86 | stop-loss |
| 2026-12-31T17:05 | Connors RSI(2) · 1h | buy | BTC-USD | 6.52 | — | entry |
| 2026-12-31T17:05 | Connors RSI(2) · 1h | sell | QQQ | 3.15 | 0.00 | rebalance down |
| 2026-12-31T17:05 | Connors RSI(2) · 1h | sell | AMZN | 3.15 | -0.00 | rebalance down |
| 2026-12-31T17:00 | Stochastic reversion · 1h | buy | BTC-USD | 5.44 | — | entry signal |
| 2026-12-31T17:00 | RSI momentum · 1h | buy | SQQQ | 3.51 | — | rebalance up |
| 2026-12-31T17:00 | RSI momentum · 1h | buy | PLTR | 4.80 | — | rebalance up |
| 2026-12-31T17:00 | RSI momentum · 1h | buy | ETHU | 5.17 | — | rebalance up |
| 2026-12-31T17:00 | RSI momentum · 1h | buy | BITX | 5.19 | — | rebalance up |
| 2026-12-31T17:00 | RSI momentum · 1h | sell | ETH-USD | 7.87 | 0.07 | exit signal |
| 2026-12-31T17:00 | Supertrend · 1h | buy | BITX | 3.79 | — | rebalance up |
| 2026-12-31T17:00 | Supertrend · 1h | sell | ETH-USD | 9.24 | -0.01 | exit signal |
| 2026-12-31T16:55 | Agent | sell | MSFT | 14.99 | -0.17 | selected signal exited |
| 2026-12-31T16:55 | Stochastic reversion · 1h | sell | MSFT | 4.01 | -0.04 | stop-loss |
| 2026-12-31T16:45 | Agent | sell | ETHU | 14.81 | -0.33 | selected signal exited |
| 2026-12-31T16:45 | Keltner breakout · 1h | sell | BITX | 16.75 | -0.84 | stop-loss |
| 2026-12-31T16:45 | Bollinger breakout · 1h | sell | BITX | 15.97 | -0.80 | stop-loss |
| 2026-12-31T16:45 | Donchian 55/20 · 1h | sell | BITX | 12.65 | -0.54 | stop-loss |
| 2026-12-31T16:45 | Donchian 20/10 · 1h | sell | BITX | 15.20 | -0.51 | stop-loss |
| 2026-12-31T16:45 | ROC + volume · 1h | sell | BITX | 14.11 | -0.62 | stop-loss |
| 2026-12-31T16:45 | Parabolic SAR · 1h | sell | BITX | 18.43 | -0.82 | stop-loss |
| 2026-12-31T16:40 | Donchian 20/10 · 1h | buy | MSTR | 3.04 | — | rebalance up |
| 2026-12-31T16:35 | ROC + volume · 1h | buy | MSTR | 2.84 | — | rebalance up |
| 2026-12-31T16:30 | Connors RSI(2) · 1h | buy | QQQ | 15.75 | — | entry signal |
| 2026-12-31T16:30 | Connors RSI(2) · 1h | buy | AMZN | 15.75 | — | entry signal |
| 2026-12-31T16:30 | Bollinger breakout · 1h | sell | ETHU | 15.90 | -0.86 | stop-loss |
| 2026-12-31T16:30 | Donchian 55/20 · 1h | buy | MSTR | 3.25 | — | rebalance up |
| 2026-12-31T16:30 | Donchian 55/20 · 1h | sell | ETHU | 12.62 | -0.58 | stop-loss |
| 2026-12-31T16:30 | Donchian 20/10 · 1h | buy | SQQQ | 4.39 | — | rebalance up |
| 2026-12-31T16:30 | Donchian 20/10 · 1h | buy | PLTR | 4.96 | — | rebalance up |
| 2026-12-31T16:30 | Donchian 20/10 · 1h | buy | BITX | 3.10 | — | rebalance up |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
