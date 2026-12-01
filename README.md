# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T08:50:05.000150+00:00 · 80148 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.57 (-25.43%)

Closed trades 264, win rate 35.2%, fees £7.08, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-01 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-30)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.46 · VIX 21.96 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, AAPL 6.1, LABU 5.3, SQQQ 4.3, META 3.8, AMZN 3.2

### AI bees (Jev: typesafe/jev-1.13)

Today: 6915 decisions in 1383 calls, $0.0966 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T08:50 | 3 / 1 / 1 | cash |  |
| Breezy | 2026-12-01T08:50 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-01T08:50 | 2 / 3 / 0 | BTC-USD 66% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |
| CCI reversion | TNA | 2.36 | +5.31% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 25.72 | 3.80 | -5.42 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.30 | 15.30 | 0 | — | 14.64 | 4.85 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.56 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.55 | 4.55 | 0 | — | 6.11 | 1.68 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.54 | -0.46 | 232 | 32.3 | 1.91 | 0.68 | -6.92 | 212 |
| 8 | Copy: Insider buying | copy | 98.42 | -1.58 | 67 | 43.3 | 5.05 | 0.92 | -16.77 | 60 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.66 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.14 | -2.86 | 0 | — | -2.10 | -0.31 | -12.24 | 1 |
| 11 | Agent (rotation) | meta | 96.55 | -3.45 | 242 | 29.8 | 4.01 | 1.32 | -4.98 | 162 |
| 12 | Hold SPY | benchmark | 96.44 | -3.56 | 0 | — | -4.69 | -1.13 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 95.83 | -4.17 | 26 | 19.2 | -2.77 | -2.07 | -6.24 | 24 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.80 | -3.05 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.60 | -2.85 | -3.52 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.31 | -7.69 | 0 | — | -9.18 | -1.87 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.98 | -9.02 | 119 | 24.4 | -3.07 | -2.53 | -6.01 | 17 |
| 18 | Opening range 30m | breakout | 89.62 | -10.38 | 514 | 35.2 | -4.11 | -1.14 | -12.92 | 539 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.35 | -11.13 | 21 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.27 | -3.11 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.20 | -16.80 | 20 | 20.0 | -17.02 | -3.78 | -19.62 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.72 | -20.49 | 150 |
| 24 | Opening range 15m | breakout | 81.30 | -18.70 | 642 | 33.2 | -13.99 | -3.70 | -22.07 | 660 |
| 25 | Squeeze breakout · 1h | breakout | 81.23 | -18.77 | 88 | 18.2 | -16.12 | -6.06 | -17.54 | 70 |
| 26 | Max aggression: 5-day momentum | meta | 78.96 | -21.04 | 28 | 39.3 | -49.61 | -2.33 | -67.33 | 22 |
| 27 | Volume breakout · 1h | breakout | 77.17 | -22.83 | 185 | 30.8 | -18.72 | -8.07 | -20.16 | 61 |
| 28 | Parabolic SAR · 1h | trend | 77.03 | -22.97 | 224 | 27.2 | -27.53 | -6.63 | -29.57 | 183 |
| 29 | Agent (aggressive) | meta | 75.61 | -24.39 | 120 | 33.3 | -13.52 | -3.82 | -14.14 | 84 |
| 30 | Connors RSI(2) · 1h | reversion | 75.31 | -24.69 | 256 | 39.5 | -14.72 | -6.51 | -14.91 | 62 |
| 31 | Agent | meta | 74.57 | -25.43 | 264 | 35.2 | -26.13 | -5.84 | -26.71 | 192 |
| 32 | Keltner breakout · 1h | breakout | 73.79 | -26.21 | 147 | 23.8 | -23.49 | -5.84 | -25.07 | 145 |
| 33 | Ichimoku · 1h | trend | 73.54 | -26.46 | 121 | 14.9 | -25.55 | -6.19 | -27.23 | 98 |
| 34 | Donchian 55/20 · 1h | breakout | 73.40 | -26.60 | 93 | 12.9 | -27.21 | -7.11 | -28.02 | 75 |
| 35 | Daily: Momentum burst | daily | 72.42 | -27.58 | 31 | 16.1 | -30.89 | -4.14 | -35.32 | 25 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 72.31 | -27.69 | 3 | 0.0 | -20.26 | -2.30 | -33.66 | 1 |
| 37 | ADX DI cross · 1h | trend | 71.56 | -28.44 | 276 | 19.6 | -36.21 | -6.67 | -38.61 | 283 |
| 38 | Max aggression: 1-day momentum | meta | 71.31 | -28.69 | 35 | 28.6 | -51.72 | -3.04 | -63.62 | 36 |
| 39 | Hold BTC | benchmark | 70.52 | -29.48 | 3 | 0.0 | -27.50 | -4.71 | -36.10 | 1 |
| 40 | Supertrend · 1h | trend | 68.41 | -31.59 | 225 | 18.7 | -34.95 | -6.52 | -39.14 | 215 |
| 41 | Stochastic reversion · 1h | reversion | 68.06 | -31.94 | 435 | 40.5 | -29.70 | -2.96 | -41.91 | 416 |
| 42 | Bollinger breakout · 1h | breakout | 67.88 | -32.12 | 222 | 23.4 | -30.29 | -7.99 | -32.03 | 204 |
| 43 | OBV trend · 1h | momentum | 65.61 | -34.39 | 342 | 19.3 | -36.98 | -9.17 | -37.82 | 207 |
| 44 | MACD zero-line · 1h | trend | 65.10 | -34.90 | 206 | 16.5 | -31.13 | -8.03 | -33.66 | 191 |
| 45 | RSI momentum · 1h | momentum | 64.37 | -35.63 | 208 | 15.4 | -38.11 | -8.06 | -39.67 | 192 |
| 46 | Donchian 20/10 · 1h | breakout | 63.49 | -36.51 | 188 | 17.0 | -35.84 | -7.66 | -39.80 | 200 |
| 47 | EMA 20/50 cross · 1h | trend | 63.36 | -36.64 | 138 | 9.4 | -33.86 | -9.57 | -34.64 | 114 |
| 48 | Triple EMA stack · 1h | trend | 63.23 | -36.77 | 181 | 14.9 | -38.07 | -9.40 | -38.42 | 156 |
| 49 | Heikin-Ashi · 1h | trend | 62.32 | -37.68 | 592 | 23.3 | -42.77 | -7.96 | -45.75 | 614 |
| 50 | ROC + volume · 1h | momentum | 62.26 | -37.74 | 479 | 26.7 | -35.26 | -6.61 | -37.33 | 334 |
| 51 | MFI reversion · 1h | reversion | 59.58 | -40.42 | 574 | 32.6 | -37.40 | -5.79 | -39.22 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 59.30 | -40.70 | 323 | 12.7 | -40.96 | -8.79 | -44.60 | 304 |
| 53 | MACD cross · 1h | trend | 58.70 | -41.30 | 506 | 21.1 | -48.71 | -9.01 | -52.73 | 492 |
| 54 | Agent (ML meta-label) | meta | 54.83 | -45.17 | 2090 | 25.6 | -28.95 | -3.96 | -33.70 | 319 |
| 55 | CCI reversion · 1h | reversion | 54.45 | -45.55 | 489 | 39.7 | -49.37 | -7.69 | -54.35 | 492 |
| 56 | VWAP momentum · 1h | momentum | 52.70 | -47.30 | 1149 | 22.2 | -56.53 | -11.31 | -57.99 | 1155 |
| 57 | Bollinger reversion · 1h | reversion | 51.80 | -48.20 | 421 | 36.6 | -39.93 | -4.83 | -44.76 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.77 | -8.86 | -57.50 | 675 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.45 | -8.73 | -58.80 | 576 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.86 | -38.97 | -98.88 | 5274 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.06 | -29.37 | -82.55 | 1368 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.54 | -40.80 | -93.56 | 2352 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.04 | -27.67 | -89.28 | 1828 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.22 | -30.10 | -89.58 | 2163 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.28 | -24.71 | -87.29 | 1894 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.92 | -43.55 | -97.94 | 3320 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.31 | -43.24 | -96.33 | 3309 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.55 | -31.98 | -92.55 | 2091 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.34 | -30.88 | -80.83 | 1516 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -55.20 | -99.68 | 6150 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.87 | -32.16 | -92.10 | 2428 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.03 | -34.48 | -94.03 | 3089 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.47 | -99.78 | 5977 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.70 | -40.26 | -92.74 | 2182 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.57 | -18.04 | -49.82 | 645 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.39 | -21.43 | -77.02 | 1589 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.10 | -45.85 | -97.10 | 3168 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -56.59 | -99.03 | 5010 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.24 | -22.16 | -68.61 | 1193 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.82 | -38.69 | -93.98 | 2608 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.44 | -5.61 | -51.47 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.13 | -28.24 | -82.71 | 1611 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -64.22 | -99.71 | 6355 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.55 | -30.56 | -91.59 | 2444 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.47 | -20.26 | -83.56 | 1961 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.72 | -32.62 | -91.74 | 2120 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.08 | -46.67 | -98.08 | 3961 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.24 | -42.47 | -89.26 | 2157 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.96 | -28.02 | -66.96 | 771 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.04 | -21.95 | -70.20 | 1132 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.29 | -18.94 | -84.55 | 1804 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.90 | -47.26 | -97.90 | 4295 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -90.14 | -99.93 | 8140 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.74 | -6.08 | -53.24 | 282 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T07:00 | Heikin-Ashi · 1h | buy | ETH-USD | 6.24 | — | entry |
| 2026-12-01T07:00 | Heikin-Ashi · 1h | sell | SOL-USD | 6.99 | 0.06 | exit signal |
| 2026-12-01T06:25 | Squeeze breakout · 1h | sell | DOGE-USD | 20.15 | -0.13 | stop-loss |
| 2026-12-01T06:25 | Bollinger breakout · 1h | buy | ETH-USD | 6.05 | — | entry |
| 2026-12-01T06:25 | Bollinger breakout · 1h | sell | DOGE-USD | 6.05 | -0.01 | stop-loss |
| 2026-12-01T06:00 | Ichimoku · 1h | buy | BTC-USD | 6.80 | — | entry signal |
| 2026-12-01T06:00 | Ichimoku · 1h | sell | SOL-USD | 6.80 | 0.09 | rebalance down |
| 2026-12-01T05:55 | MFI reversion · 1h | sell | BTC-USD | 13.40 | -0.11 | target is flat |
| 2026-12-01T05:45 | MFI reversion · 1h | buy | BTC-USD | 13.50 | — | entry |
| 2026-12-01T05:40 | MFI reversion · 1h | sell | BTC-USD | 13.50 | -0.09 | target is flat |
| 2026-12-01T05:35 | MFI reversion · 1h | buy | BTC-USD | 13.60 | — | entry |
| 2026-12-01T05:30 | MFI reversion · 1h | sell | BTC-USD | 13.60 | -0.12 | target is flat |
| 2026-12-01T05:20 | MFI reversion · 1h | buy | BTC-USD | 13.72 | — | entry |
| 2026-12-01T05:15 | MFI reversion · 1h | sell | BTC-USD | 13.72 | -0.07 | target is flat |
| 2026-12-01T05:10 | MFI reversion · 1h | buy | BTC-USD | 13.79 | — | entry |
| 2026-12-01T04:55 | MFI reversion · 1h | sell | BTC-USD | 13.79 | -0.07 | target is flat |
| 2026-12-01T04:50 | MFI reversion · 1h | buy | BTC-USD | 13.86 | — | entry |
| 2026-12-01T04:45 | MFI reversion · 1h | sell | BTC-USD | 13.86 | -0.09 | target is flat |
| 2026-12-01T04:40 | MFI reversion · 1h | buy | BTC-USD | 13.95 | — | entry |
| 2026-12-01T04:25 | MFI reversion · 1h | sell | BTC-USD | 13.95 | -0.10 | target is flat |
| 2026-12-01T04:20 | MFI reversion · 1h | buy | BTC-USD | 14.05 | — | entry |
| 2026-12-01T04:15 | MFI reversion · 1h | sell | BTC-USD | 14.05 | -0.09 | target is flat |
| 2026-12-01T04:10 | MFI reversion · 1h | buy | BTC-USD | 14.14 | — | entry |
| 2026-12-01T04:00 | MFI reversion · 1h | sell | BTC-USD | 14.14 | -0.08 | target is flat |
| 2026-12-01T04:00 | Bollinger breakout · 1h | buy | BTC-USD | 3.57 | — | entry signal |
| 2026-12-01T04:00 | Bollinger breakout · 1h | sell | DOGE-USD | 3.57 | 0.06 | rebalance down |
| 2026-12-01T03:45 | MFI reversion · 1h | buy | BTC-USD | 14.22 | — | entry |
| 2026-12-01T03:40 | MFI reversion · 1h | sell | BTC-USD | 14.22 | -0.07 | target is flat |
| 2026-12-01T03:35 | MFI reversion · 1h | buy | BTC-USD | 14.30 | — | entry |
| 2026-12-01T03:25 | MFI reversion · 1h | sell | BTC-USD | 14.30 | -0.09 | target is flat |
| 2026-12-01T03:15 | MFI reversion · 1h | buy | BTC-USD | 14.38 | — | entry |
| 2026-12-01T03:11 | MFI reversion · 1h | sell | BTC-USD | 14.38 | -0.07 | target is flat |
| 2026-12-01T03:05 | MFI reversion · 1h | buy | BTC-USD | 14.46 | — | entry |
| 2026-12-01T03:00 | MFI reversion · 1h | sell | BTC-USD | 14.46 | -0.09 | target is flat |
| 2026-12-01T03:00 | CCI reversion · 1h | sell | XRP-USD | 7.80 | 0.03 | exit signal |
| 2026-12-01T03:00 | CCI reversion · 1h | sell | ETH-USD | 9.23 | 0.17 | exit signal |
| 2026-12-01T03:00 | CCI reversion · 1h | sell | BTC-USD | 9.21 | 0.13 | exit signal |
| 2026-12-01T02:56 | MFI reversion · 1h | buy | BTC-USD | 14.54 | — | entry |
| 2026-12-01T02:45 | MFI reversion · 1h | sell | BTC-USD | 12.10 | -0.08 | target is flat |
| 2026-12-01T02:40 | MFI reversion · 1h | buy | BTC-USD | 12.18 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 08:50:05.000150+00:00 -> 2026-12-01 09:00:05.000150+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
