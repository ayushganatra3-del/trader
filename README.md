# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T15:20:05.000129+00:00 · 80466 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.55 (-25.45%)

Closed trades 264, win rate 35.2%, fees £7.10, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 14.91 | -0.01 |
| TNA | 14.91 | -0.01 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-01 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: timed out |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-30)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.46 · VIX 21.96 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, AAPL 6.1, LABU 5.3, SQQQ 4.3, META 3.8, AMZN 3.2

### AI bees (Jev: typesafe/jev-1.13)

Today: 14415 decisions in 2337 calls, $0.1937 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T15:20 | 4 / 18 / 8 | cash |  |
| Breezy | 2026-12-01T15:20 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-01T15:20 | 4 / 25 / 1 | COIN 59% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 22.44 | 3.35 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.84 | 15.84 | 0 | — | 14.69 | 5.18 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.99 | 6.99 | 42 | 42.9 | 1.58 | 0.44 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.39 | 4.39 | 0 | — | 3.99 | 1.51 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 100.11 | 0.11 | 67 | 43.3 | 6.37 | 1.11 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 97.49 | -2.51 | 240 | 31.2 | -0.22 | 0.03 | -6.92 | 222 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 97.37 | -2.63 | 0 | — | -2.10 | -0.31 | -12.24 | 1 |
| 10 | Hold SPY | benchmark | 97.02 | -2.98 | 0 | — | -4.41 | -0.85 | -11.71 | 1 |
| 11 | Agent (rotation) | meta | 96.26 | -3.74 | 247 | 30.0 | 3.31 | 1.13 | -4.98 | 164 |
| 12 | Three white soldiers · 1h | momentum | 96.22 | -3.78 | 26 | 19.2 | -2.64 | -1.97 | -6.39 | 25 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.02 | -2.90 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.23 | -5.77 | 180 | 32.8 | -2.69 | -2.76 | -4.35 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.67 | -7.33 | 0 | — | -9.19 | -1.89 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.39 | -9.61 | 120 | 24.2 | -3.60 | -3.02 | -6.01 | 19 |
| 18 | Opening range 30m | breakout | 89.36 | -10.64 | 515 | 35.1 | -3.36 | -0.92 | -12.40 | 530 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.86 | -2.97 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum | meta | 84.32 | -15.68 | 28 | 39.3 | -47.70 | -2.16 | -67.33 | 22 |
| 22 | Daily: Bullish score | daily | 83.42 | -16.58 | 21 | 19.0 | -15.77 | -3.35 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.35 | -0.72 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.74 | -20.49 | 150 |
| 25 | Squeeze breakout · 1h | breakout | 81.16 | -18.84 | 88 | 18.2 | -16.73 | -6.31 | -17.92 | 68 |
| 26 | Opening range 15m | breakout | 80.20 | -19.80 | 651 | 32.7 | -14.45 | -3.85 | -21.36 | 669 |
| 27 | Volume breakout · 1h | breakout | 78.06 | -21.94 | 187 | 31.0 | -18.91 | -8.42 | -20.16 | 60 |
| 28 | Parabolic SAR · 1h | trend | 77.89 | -22.11 | 228 | 28.1 | -25.64 | -6.16 | -28.10 | 178 |
| 29 | Agent (aggressive) | meta | 75.57 | -24.43 | 120 | 33.3 | -13.33 | -3.79 | -13.76 | 85 |
| 30 | Connors RSI(2) · 1h | reversion | 75.28 | -24.72 | 256 | 39.5 | -14.79 | -6.61 | -14.91 | 63 |
| 31 | Max aggression: 1-day momentum | meta | 75.14 | -24.86 | 36 | 30.6 | -50.72 | -2.95 | -63.62 | 36 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 74.84 | -25.16 | 3 | 0.0 | -18.07 | -1.85 | -33.66 | 1 |
| 33 | Agent | meta | 74.55 | -25.45 | 264 | 35.2 | -26.00 | -5.85 | -26.50 | 190 |
| 34 | Keltner breakout · 1h | breakout | 74.44 | -25.56 | 147 | 23.8 | -24.60 | -6.23 | -26.54 | 155 |
| 35 | Donchian 55/20 · 1h | breakout | 73.81 | -26.19 | 97 | 12.4 | -26.94 | -7.08 | -28.02 | 75 |
| 36 | Ichimoku · 1h | trend | 73.28 | -26.72 | 121 | 14.9 | -25.94 | -6.37 | -27.23 | 98 |
| 37 | ADX DI cross · 1h | trend | 72.71 | -27.29 | 276 | 19.6 | -36.12 | -6.62 | -40.62 | 285 |
| 38 | Daily: Momentum burst | daily | 71.95 | -28.05 | 31 | 16.1 | -31.32 | -4.25 | -35.32 | 26 |
| 39 | Hold BTC | benchmark | 70.41 | -29.59 | 3 | 0.0 | -28.48 | -4.78 | -36.10 | 1 |
| 40 | Supertrend · 1h | trend | 70.07 | -29.93 | 225 | 18.7 | -35.94 | -6.53 | -40.94 | 218 |
| 41 | Bollinger breakout · 1h | breakout | 68.84 | -31.16 | 223 | 23.3 | -30.42 | -8.06 | -32.61 | 205 |
| 42 | Stochastic reversion · 1h | reversion | 67.71 | -32.29 | 435 | 40.5 | -30.92 | -3.15 | -42.36 | 416 |
| 43 | OBV trend · 1h | momentum | 66.41 | -33.59 | 342 | 19.3 | -35.39 | -8.77 | -36.81 | 204 |
| 44 | MACD zero-line · 1h | trend | 65.99 | -34.01 | 206 | 16.5 | -30.52 | -7.85 | -33.60 | 191 |
| 45 | RSI momentum · 1h | momentum | 64.86 | -35.14 | 209 | 15.3 | -36.92 | -7.76 | -38.91 | 189 |
| 46 | EMA 20/50 cross · 1h | trend | 64.09 | -35.91 | 138 | 9.4 | -33.73 | -9.49 | -35.19 | 116 |
| 47 | Donchian 20/10 · 1h | breakout | 63.98 | -36.02 | 188 | 17.0 | -35.29 | -7.54 | -39.73 | 200 |
| 48 | Triple EMA stack · 1h | trend | 63.89 | -36.11 | 181 | 14.9 | -36.00 | -8.79 | -37.42 | 144 |
| 49 | MFI reversion · 1h | reversion | 63.22 | -36.78 | 574 | 32.6 | -33.65 | -4.77 | -39.07 | 189 |
| 50 | ROC + volume · 1h | momentum | 63.04 | -36.96 | 481 | 26.6 | -35.17 | -6.61 | -37.81 | 334 |
| 51 | Heikin-Ashi · 1h | trend | 62.83 | -37.17 | 594 | 23.4 | -42.55 | -7.95 | -45.85 | 616 |
| 52 | EMA 9/21 cross · 1h | trend | 60.25 | -39.75 | 323 | 12.7 | -39.53 | -8.33 | -44.86 | 302 |
| 53 | MACD cross · 1h | trend | 59.89 | -40.11 | 509 | 21.2 | -47.86 | -8.74 | -52.96 | 491 |
| 54 | Agent (ML meta-label) | meta | 55.86 | -44.14 | 2096 | 25.7 | -21.03 | -2.64 | -29.82 | 306 |
| 55 | CCI reversion · 1h | reversion | 55.61 | -44.39 | 489 | 39.7 | -47.86 | -7.23 | -54.43 | 491 |
| 56 | VWAP momentum · 1h | momentum | 53.10 | -46.90 | 1156 | 22.5 | -55.91 | -11.31 | -57.37 | 1150 |
| 57 | Bollinger reversion · 1h | reversion | 52.82 | -47.17 | 421 | 36.6 | -39.11 | -4.70 | -45.09 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.43 | -9.11 | -57.91 | 678 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.67 | -8.57 | -58.72 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -40.16 | -98.90 | 5289 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.83 | -29.34 | -82.39 | 1364 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.23 | -40.56 | -93.29 | 2338 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.26 | -28.61 | -89.27 | 1838 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.33 | -31.02 | -89.57 | 2174 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.23 | -25.43 | -87.29 | 1886 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.93 | -44.43 | -97.93 | 3318 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.23 | -44.14 | -96.24 | 3293 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.81 | -33.98 | -92.83 | 2104 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.17 | -31.12 | -80.62 | 1525 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -56.89 | -99.68 | 6157 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.00 | -32.78 | -92.03 | 2432 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.07 | -35.62 | -94.10 | 3097 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.51 | -99.78 | 5958 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.54 | -39.62 | -92.64 | 2171 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.29 | -17.91 | -49.49 | 643 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.69 | -21.91 | -76.77 | 1602 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.16 | -47.93 | -97.16 | 3171 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -58.97 | -99.05 | 5014 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.89 | -21.92 | -68.26 | 1201 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.90 | -39.88 | -93.90 | 2619 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.96 | -5.34 | -51.42 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.31 | -28.96 | -82.39 | 1628 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -67.80 | -99.71 | 6353 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.55 | -31.29 | -91.63 | 2451 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.79 | -20.67 | -83.86 | 1975 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.76 | -33.07 | -91.78 | 2127 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.08 | -47.86 | -98.10 | 3968 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.28 | -43.06 | -89.28 | 2142 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.86 | -28.09 | -66.91 | 772 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -70.05 | -23.32 | -70.16 | 1152 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.37 | -19.17 | -84.51 | 1807 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.94 | -49.72 | -97.96 | 4308 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -97.81 | -99.93 | 8133 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.03 | -6.35 | -54.47 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T15:20 | Agent (rotation) | sell | AMZN | 7.97 | -0.09 | selected signal exited |
| 2026-12-01T15:20 | Day trade: Stocks in Play ORB | sell | BITX | 23.29 | -0.52 | target is flat |
| 2026-12-01T15:20 | Agent (ML meta-label) | buy | SOXL | 13.97 | — | entry |
| 2026-12-01T15:20 | Agent (aggressive) | buy | TNA | 37.81 | — | following Williams %R, CCI reversion |
| 2026-12-01T15:20 | Agent (aggressive) | buy | LABU | 37.81 | — | following Stochastic reversion, Triple EMA stack |
| 2026-12-01T15:20 | Agent | buy | TNA | 14.91 | — | following Williams %R, CCI reversion |
| 2026-12-01T15:20 | Agent | buy | LABU | 14.91 | — | following Stochastic reversion, Triple EMA stack |
| 2026-12-01T15:20 | Volume breakout · 1h | sell | GOOGL | 19.86 | 0.70 | target is flat |
| 2026-12-01T15:20 | Donchian 55/20 · 1h | sell | BTC-USD | 8.00 | -0.08 | target is flat |
| 2026-12-01T15:20 | Opening range 30m | sell | AMZN | 22.15 | -0.26 | stop-loss |
| 2026-12-01T15:15 | Agent (rotation) | sell | TQQQ | 31.60 | -0.84 | selected signal exited |
| 2026-12-01T15:15 | Day trade: Open breakout · TQQQ/SQQQ | sell | TQQQ | 119.91 | -3.20 | target is flat |
| 2026-12-01T15:15 | Agent (ML meta-label) | sell | SOXL | 13.74 | -0.34 | selected signal exited |
| 2026-12-01T15:15 | Opening range 15m | buy | TSLA | 11.41 | — | entry |
| 2026-12-01T15:15 | Opening range 15m | buy | PLTR | 5.62 | — | rebalance up |
| 2026-12-01T15:15 | Opening range 15m | buy | META | 5.62 | — | rebalance up |
| 2026-12-01T15:15 | Opening range 15m | buy | GOOGL | 5.64 | — | rebalance up |
| 2026-12-01T15:15 | Opening range 15m | buy | BITX | 5.76 | — | rebalance up |
| 2026-12-01T15:15 | Opening range 15m | buy | AMZN | 5.65 | — | rebalance up |
| 2026-12-01T15:15 | Opening range 15m | buy | AMD | 5.71 | — | rebalance up |
| 2026-12-01T15:15 | Opening range 15m | sell | UPRO | 5.71 | -0.10 | stop-loss |
| 2026-12-01T15:15 | Opening range 15m | sell | TQQQ | 5.69 | -0.12 | stop-loss |
| 2026-12-01T15:15 | Opening range 15m | sell | TECL | 5.65 | -0.15 | stop-loss |
| 2026-12-01T15:15 | Opening range 15m | sell | SPY | 5.77 | -0.04 | stop-loss |
| 2026-12-01T15:15 | Opening range 15m | sell | SOXL | 5.56 | -0.25 | stop-loss |
| 2026-12-01T15:15 | Opening range 15m | sell | QQQ | 5.76 | -0.04 | stop-loss |
| 2026-12-01T15:15 | Opening range 15m | sell | NVDA | 5.34 | -0.04 | stop-loss |
| 2026-12-01T15:15 | Opening range 15m | sell | ETHU | 5.64 | -0.16 | stop-loss |
| 2026-12-01T15:15 | Gap and go | sell | SOXL | 24.01 | -0.78 | stop-loss |
| 2026-12-01T15:15 | Gap and go | sell | BITX | 24.45 | -0.32 | exit signal |
| 2026-12-01T15:15 | Gap and go | sell | AMD | 24.41 | -0.24 | exit signal |
| 2026-12-01T15:11 | Agent (rotation) | buy | AMZN | 8.06 | — | entry |
| 2026-12-01T15:11 | Opening range 30m | buy | AMZN | 22.41 | — | entry signal |
| 2026-12-01T15:11 | Opening range 15m | buy | NVDA | 5.37 | — | entry |
| 2026-12-01T15:11 | Opening range 15m | sell | MSTR | 5.66 | -0.15 | stop-loss |
| 2026-12-01T15:11 | Gap and go | buy | SOXL | 13.73 | — | rebalance up |
| 2026-12-01T15:11 | Gap and go | buy | PLTR | 13.46 | — | rebalance up |
| 2026-12-01T15:11 | Gap and go | buy | BITX | 13.71 | — | rebalance up |
| 2026-12-01T15:11 | Gap and go | buy | AMD | 13.59 | — | rebalance up |
| 2026-12-01T15:11 | Gap and go | sell | UPRO | 10.95 | -0.10 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 15:20:05.000129+00:00 -> 2026-12-01 15:30:05.000129+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
