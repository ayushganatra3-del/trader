# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T18:25:05.000127+00:00 · 121852 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.17 (-24.83%)

Closed trades 397, win rate 40.1%, fees £9.57, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.04 | -0.01 |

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

Today: 33888 decisions in 3285 calls, $0.4261 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T18:25 | 9 / 13 / 8 | cash |  |
| Breezy | 2026-12-31T18:25 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-31T18:25 | 5 / 22 / 3 | MSTR 65% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.14 | 21.14 | 0 | — | 7.68 | 2.58 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 116.08 | 16.08 | 54 | 42.6 | 17.80 | 3.74 | -4.02 | 16 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.67 | 6.67 | 42 | 54.8 | 4.92 | 0.87 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.09 | -0.21 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 11.47 | 3.30 | -3.76 | 196 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.48 | -1.52 | 0 | — | -2.75 | -0.39 | -11.14 | 1 |
| 10 | Copy: Insider buying | copy | 98.38 | -1.62 | 98 | 44.9 | 13.35 | 2.10 | -12.34 | 76 |
| 11 | Hold SPY | benchmark | 97.76 | -2.24 | 0 | — | -4.37 | -0.99 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Agent (rotation) | meta | 95.40 | -4.60 | 420 | 35.7 | 6.71 | 1.83 | -7.47 | 214 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.93 | -6.07 | 66 | 25.8 | -5.65 | -0.58 | -27.00 | 42 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.66 | -6.34 | 0 | — | -6.67 | -1.23 | -12.89 | 1 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.76 | -5.62 | -6.08 | 13 |
| 19 | Opening range 30m | breakout | 83.90 | -16.10 | 720 | 36.0 | -5.80 | -1.63 | -11.06 | 458 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -7.79 | -2.03 | -11.85 | 67 |
| 22 | Agent (aggressive) | meta | 80.38 | -19.62 | 184 | 42.4 | -2.95 | -0.87 | -7.24 | 91 |
| 23 | Daily: Bullish score | daily | 79.30 | -20.70 | 28 | 21.4 | -11.31 | -3.03 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 78.78 | -21.22 | 170 | 21.2 | -13.47 | -4.96 | -14.27 | 61 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 76.41 | -23.59 | 3 | 0.0 | -8.78 | -0.91 | -23.39 | 1 |
| 26 | Agent | meta | 75.17 | -24.83 | 397 | 40.1 | -17.22 | -3.62 | -19.26 | 205 |
| 27 | Parabolic SAR · 1h | trend | 73.49 | -26.50 | 348 | 29.9 | -20.35 | -3.39 | -26.56 | 199 |
| 28 | VWAP reversion · 1h | reversion | 72.20 | -27.80 | 270 | 40.0 | -21.47 | -3.84 | -22.60 | 131 |
| 29 | Opening range 15m | breakout | 71.67 | -28.33 | 930 | 33.8 | -15.14 | -4.13 | -16.40 | 603 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -16.57 | -2.86 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.92 | -31.07 | 396 | 23.2 | -25.18 | -4.23 | -30.08 | 280 |
| 32 | Volume breakout · 1h | breakout | 68.26 | -31.74 | 294 | 33.7 | -17.63 | -6.18 | -18.94 | 61 |
| 33 | Keltner breakout · 1h | breakout | 67.97 | -32.03 | 244 | 28.7 | -26.92 | -5.98 | -28.24 | 160 |
| 34 | RSI momentum · 1h | momentum | 65.70 | -34.30 | 299 | 22.1 | -28.13 | -5.39 | -31.22 | 175 |
| 35 | Supertrend · 1h | trend | 64.98 | -35.02 | 329 | 27.1 | -22.40 | -3.91 | -26.05 | 188 |
| 36 | Bollinger breakout · 1h | breakout | 64.23 | -35.77 | 340 | 27.9 | -24.51 | -4.67 | -26.54 | 202 |
| 37 | Ichimoku · 1h | trend | 63.67 | -36.33 | 177 | 16.9 | -18.25 | -4.24 | -24.01 | 94 |
| 38 | Hold BTC | benchmark | 63.55 | -36.45 | 7 | 14.3 | -35.94 | -3.49 | -49.18 | 1 |
| 39 | Donchian 55/20 · 1h | breakout | 63.09 | -36.91 | 159 | 15.7 | -27.98 | -6.49 | -29.43 | 99 |
| 40 | Connors RSI(2) · 1h | reversion | 63.00 | -37.00 | 391 | 37.9 | -19.15 | -10.38 | -19.39 | 138 |
| 41 | MACD zero-line · 1h | trend | 61.85 | -38.15 | 291 | 25.8 | -22.12 | -4.75 | -24.08 | 160 |
| 42 | Max aggression: 1-day momentum | meta | 61.01 | -38.99 | 53 | 30.2 | -30.91 | -0.99 | -55.29 | 36 |
| 43 | Donchian 20/10 · 1h | breakout | 60.76 | -39.24 | 299 | 23.4 | -25.80 | -4.83 | -26.53 | 185 |
| 44 | Stochastic reversion · 1h | reversion | 59.67 | -40.33 | 672 | 39.1 | -33.30 | -3.45 | -36.34 | 446 |
| 45 | EMA 20/50 cross · 1h | trend | 59.02 | -40.98 | 201 | 11.9 | -32.97 | -7.45 | -34.02 | 117 |
| 46 | Heikin-Ashi · 1h | trend | 58.59 | -41.41 | 849 | 26.7 | -37.40 | -5.78 | -38.17 | 593 |
| 47 | EMA 9/21 cross · 1h | trend | 56.66 | -43.34 | 443 | 17.8 | -23.40 | -4.30 | -28.11 | 242 |
| 48 | Triple EMA stack · 1h | trend | 56.23 | -43.77 | 281 | 17.1 | -33.50 | -7.71 | -34.03 | 165 |
| 49 | ROC + volume · 1h | momentum | 56.18 | -43.82 | 715 | 29.2 | -31.01 | -4.89 | -33.95 | 307 |
| 50 | Max aggression: 5-day momentum ⏸ | meta | 55.47 | -44.53 | 42 | 35.7 | -48.31 | -1.76 | -58.72 | 24 |
| 51 | OBV trend · 1h | momentum | 54.59 | -45.41 | 555 | 21.4 | -36.25 | -7.82 | -37.10 | 248 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.42 | -8.42 | -57.98 | 602 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.49 | -8.27 | -52.66 | 583 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.59 | -31.97 | -98.60 | 5249 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.76 | -25.38 | -82.90 | 1326 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.36 | -37.50 | -92.44 | 2232 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.31 | -22.92 | -88.36 | 1753 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.97 | -26.24 | -88.21 | 2125 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.78 | -23.18 | -82.78 | 1774 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.27 | -36.98 | -97.29 | 3181 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.58 | -37.33 | -95.59 | 3185 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.63 | -30.63 | -91.63 | 2260 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.25 | -28.20 | -79.41 | 1487 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.64 | -46.51 | -99.64 | 5967 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -40.40 | -5.62 | -44.53 | 471 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.95 | -25.94 | -90.13 | 2318 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.54 | -35.67 | -93.55 | 2975 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -51.09 | -99.68 | 5672 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.32 | -33.14 | -91.39 | 2070 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.03 | -23.41 | -54.03 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.62 | -23.97 | -83.62 | 1886 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.04 | -9.13 | -54.16 | 1108 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.50 | -42.35 | -95.50 | 2992 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -43.69 | -5.52 | -45.73 | 195 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.77 | -5.48 | -45.39 | 461 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -47.54 | -99.01 | 4847 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.31 | -19.46 | -68.35 | 1214 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.73 | -33.36 | -92.78 | 2583 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -32.84 | -3.54 | -39.51 | 400 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.16 | -4.75 | -44.10 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.78 | -25.03 | -80.47 | 1538 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -47.80 | -99.63 | 6066 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.60 | -28.53 | -92.62 | 2405 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.48 | -23.15 | -86.52 | 1938 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.21 | -27.93 | -91.23 | 2055 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.00 | -41.58 | -98.01 | 3848 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.87 | -35.61 | -90.06 | 2185 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.38 | -21.63 | -63.38 | 808 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.45 | -14.32 | -60.31 | 1055 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.08 | -16.20 | -86.12 | 1850 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.97 | -42.69 | -97.97 | 4222 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -101.02 | -99.89 | 7680 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.27 | -5.50 | -39.54 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -31.05 | -4.06 | -37.89 | 226 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T18:15 | Volume breakout · 1h | sell | MSTR | 16.40 | -0.76 | stop-loss |
| 2026-12-31T18:15 | Keltner breakout · 1h | sell | MSTR | 16.63 | -0.72 | stop-loss |
| 2026-12-31T18:15 | Bollinger breakout · 1h | sell | MSTR | 15.86 | -0.69 | stop-loss |
| 2026-12-31T18:15 | Donchian 55/20 · 1h | sell | MSTR | 15.54 | -0.61 | stop-loss |
| 2026-12-31T18:15 | Donchian 20/10 · 1h | sell | MSTR | 14.97 | -0.48 | stop-loss |
| 2026-12-31T18:15 | OBV trend · 1h | buy | TSLA | 5.39 | — | rebalance up |
| 2026-12-31T18:15 | OBV trend · 1h | sell | MSTR | 13.46 | -0.46 | stop-loss |
| 2026-12-31T18:15 | RSI momentum · 1h | buy | ETHU | 3.32 | — | rebalance up |
| 2026-12-31T18:15 | RSI momentum · 1h | sell | MSTR | 10.77 | -0.44 | stop-loss |
| 2026-12-31T18:15 | ROC + volume · 1h | sell | MSTR | 13.90 | -0.57 | stop-loss |
| 2026-12-31T18:12 | Copy: Insider buying | buy | KYMR | 12.07 | — | entry |
| 2026-12-31T18:12 | Copy: Insider buying | sell | DMRA | 12.07 | -0.77 | target is flat |
| 2026-12-31T18:10 | VWAP reversion · 1h | sell | COIN | 18.05 | -0.03 | target is flat |
| 2026-12-31T18:00 | VWAP reversion · 1h | buy | XRP-USD | 18.06 | — | entry signal |
| 2026-12-31T18:00 | VWAP reversion · 1h | buy | SOL-USD | 18.06 | — | entry signal |
| 2026-12-31T18:00 | Connors RSI(2) · 1h | buy | BTC-USD | 3.16 | — | rebalance up |
| 2026-12-31T18:00 | Connors RSI(2) · 1h | sell | AMD | 3.16 | -0.05 | rebalance down |
| 2026-12-31T18:00 | Parabolic SAR · 1h | buy | MSTR | 3.69 | — | rebalance up |
| 2026-12-31T18:00 | Triple EMA stack · 1h | sell | BTC-USD | 14.09 | -0.26 | exit signal |
| 2026-12-31T18:00 | EMA 9/21 cross · 1h | buy | SQQQ | 4.47 | — | rebalance up |
| 2026-12-31T18:00 | EMA 9/21 cross · 1h | buy | PLTR | 7.24 | — | rebalance up |
| 2026-12-31T18:00 | EMA 9/21 cross · 1h | buy | MSTR | 4.91 | — | rebalance up |
| 2026-12-31T18:00 | EMA 9/21 cross · 1h | buy | BITX | 6.94 | — | rebalance up |
| 2026-12-31T18:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 9.37 | -0.04 | exit signal |
| 2026-12-31T18:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 9.41 | -0.07 | exit signal |
| 2026-12-31T17:55 | Max aggression: 5-day momentum | sell | ETHU | 55.47 | -4.64 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-31T17:50 | ROC + volume · 1h | buy | TSLA | 6.29 | — | rebalance up |
| 2026-12-31T17:50 | ROC + volume · 1h | buy | BITX | 2.83 | — | rebalance up |
| 2026-12-31T17:50 | ROC + volume · 1h | sell | PLTR | 11.37 | -0.26 | stop-loss |
| 2026-12-31T17:45 | Agent (aggressive) | sell | TSLA | 40.01 | -0.35 | selected signal exited |
| 2026-12-31T17:45 | Agent | sell | TSLA | 14.93 | -0.13 | selected signal exited |
| 2026-12-31T17:45 | Stochastic reversion · 1h | buy | UPRO | 3.31 | — | entry |
| 2026-12-31T17:45 | Stochastic reversion · 1h | sell | AAPL | 3.31 | -0.03 | stop-loss |
| 2026-12-31T17:45 | VWAP reversion · 1h | buy | COIN | 18.08 | — | entry |
| 2026-12-31T17:35 | Stochastic reversion · 1h | buy | TQQQ | 1.71 | — | entry |
| 2026-12-31T17:35 | Stochastic reversion · 1h | buy | TECL | 3.73 | — | entry |
| 2026-12-31T17:35 | Stochastic reversion · 1h | sell | GOOGL | 5.44 | -0.07 | stop-loss |
| 2026-12-31T17:30 | Agent | buy | MSFT | 15.06 | — | following Stochastic reversion · 1h |
| 2026-12-31T17:30 | Stochastic reversion · 1h | buy | SPY | 2.07 | — | entry signal |
| 2026-12-31T17:30 | Stochastic reversion · 1h | buy | QQQ | 3.52 | — | entry signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
