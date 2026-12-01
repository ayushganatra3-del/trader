# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T20:45:05.000154+00:00 · 80748 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.73 (-24.27%)

Closed trades 268, win rate 35.8%, fees £7.23, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.15 | -0.00 |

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

Today: 39762 decisions in 3183 calls, $0.4891 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T20:45 | 3 / 18 / 8 | cash |  |
| Breezy | 2026-12-01T20:45 | 0 / 27 / 2 | cash |  |
| Boozy | 2026-12-01T20:45 | 3 / 22 / 4 | MSTR 71% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |
| VWAP momentum | LABU | 2.36 | +14.45% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.67 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.21 | 16.21 | 0 | — | 15.59 | 5.21 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.62 | 4.62 | 0 | — | 6.04 | 1.69 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.23 | 2.23 | 70 | 45.7 | 9.39 | 1.50 | -16.77 | 63 |
| 6 | Gap and go | momentum | 100.10 | 0.10 | 246 | 31.3 | 4.41 | 1.47 | -5.59 | 224 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 99.13 | -0.87 | 0 | — | -0.53 | 0.03 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 97.91 | -2.09 | 251 | 30.7 | 4.68 | 1.56 | -4.98 | 178 |
| 11 | Hold SPY | benchmark | 97.87 | -2.13 | 0 | — | -2.98 | -0.67 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.17 | -2.83 | 26 | 19.2 | -1.67 | -1.14 | -6.65 | 25 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.94 | -3.19 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.84 | -5.16 | 180 | 32.8 | -1.87 | -2.06 | -4.00 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.12 | -6.88 | 0 | — | -8.51 | -1.73 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 92.06 | -7.94 | 28 | 39.3 | -43.01 | -1.67 | -67.33 | 22 |
| 18 | Trend pullback · 1h | trend | 90.98 | -9.02 | 120 | 24.2 | -3.94 | -3.13 | -6.82 | 18 |
| 19 | Opening range 30m | breakout | 90.67 | -9.33 | 515 | 35.1 | -2.12 | -0.54 | -12.40 | 545 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.43 | -10.57 | 29 | 17.2 | -10.25 | -7.28 | -11.18 | 22 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.62 | -3.25 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.59 | -16.41 | 21 | 19.0 | -15.48 | -3.52 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.54 | -0.74 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -16.51 | -3.25 | -20.11 | 148 |
| 25 | Opening range 15m | breakout | 81.84 | -18.16 | 654 | 32.6 | -12.40 | -3.25 | -21.36 | 677 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.78 | -5.88 | -16.33 | 65 |
| 27 | Volume breakout · 1h | breakout | 79.22 | -20.78 | 200 | 34.0 | -17.95 | -7.58 | -20.24 | 65 |
| 28 | Parabolic SAR · 1h | trend | 79.17 | -20.83 | 230 | 28.7 | -24.66 | -5.71 | -28.40 | 179 |
| 29 | Agent (aggressive) | meta | 77.76 | -22.24 | 124 | 34.7 | -10.92 | -2.87 | -13.76 | 87 |
| 30 | Agent | meta | 75.73 | -24.27 | 268 | 35.8 | -25.14 | -5.57 | -26.51 | 195 |
| 31 | Max aggression: 1-day momentum | meta | 75.68 | -24.32 | 36 | 30.6 | -50.46 | -2.91 | -63.62 | 36 |
| 32 | Keltner breakout · 1h | breakout | 75.66 | -24.34 | 148 | 23.6 | -23.27 | -5.77 | -26.52 | 152 |
| 33 | Connors RSI(2) · 1h | reversion | 75.32 | -24.68 | 257 | 39.7 | -15.36 | -6.93 | -15.59 | 63 |
| 34 | Copy: Cathie Wood (ARKK) | copy | 75.26 | -24.74 | 3 | 0.0 | -17.25 | -1.86 | -33.66 | 1 |
| 35 | ADX DI cross · 1h | trend | 75.04 | -24.96 | 277 | 19.9 | -33.62 | -5.89 | -38.27 | 285 |
| 36 | Donchian 55/20 · 1h | breakout | 74.76 | -25.24 | 98 | 12.2 | -26.37 | -6.82 | -28.12 | 78 |
| 37 | Ichimoku · 1h | trend | 74.26 | -25.74 | 121 | 14.9 | -24.31 | -5.92 | -26.39 | 95 |
| 38 | Daily: Momentum burst | daily | 72.94 | -27.06 | 31 | 16.1 | -30.51 | -4.10 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 71.12 | -28.88 | 225 | 18.7 | -36.23 | -6.46 | -42.50 | 219 |
| 40 | Hold BTC | benchmark | 70.49 | -29.51 | 3 | 0.0 | -27.91 | -4.79 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.24 | -30.76 | 225 | 23.1 | -29.69 | -7.77 | -32.15 | 206 |
| 42 | MACD zero-line · 1h | trend | 67.83 | -32.17 | 206 | 16.5 | -28.75 | -7.05 | -33.32 | 192 |
| 43 | OBV trend · 1h | momentum | 67.07 | -32.93 | 344 | 19.2 | -36.01 | -8.90 | -38.09 | 211 |
| 44 | Stochastic reversion · 1h | reversion | 66.88 | -33.12 | 436 | 40.4 | -33.23 | -3.47 | -42.28 | 414 |
| 45 | RSI momentum · 1h | momentum | 66.17 | -33.83 | 209 | 15.3 | -36.45 | -7.44 | -39.55 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 65.32 | -34.68 | 190 | 16.8 | -35.05 | -7.31 | -40.44 | 201 |
| 47 | EMA 20/50 cross · 1h | trend | 64.80 | -35.20 | 138 | 9.4 | -33.03 | -9.14 | -34.86 | 121 |
| 48 | Triple EMA stack · 1h | trend | 64.66 | -35.34 | 182 | 14.8 | -35.52 | -8.68 | -37.62 | 154 |
| 49 | ROC + volume · 1h | momentum | 64.25 | -35.75 | 484 | 26.4 | -34.49 | -6.35 | -38.13 | 336 |
| 50 | Heikin-Ashi · 1h | trend | 63.40 | -36.60 | 599 | 23.5 | -40.66 | -7.41 | -45.52 | 618 |
| 51 | MFI reversion · 1h | reversion | 63.22 | -36.78 | 575 | 32.7 | -33.78 | -4.78 | -39.25 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 61.78 | -38.22 | 323 | 12.7 | -39.69 | -8.04 | -45.67 | 302 |
| 53 | MACD cross · 1h | trend | 61.06 | -38.94 | 514 | 21.0 | -48.33 | -8.49 | -54.03 | 491 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -28.67 | -3.90 | -32.68 | 281 |
| 55 | CCI reversion · 1h | reversion | 55.32 | -44.68 | 492 | 39.8 | -46.35 | -7.16 | -52.67 | 490 |
| 56 | VWAP momentum · 1h | momentum | 53.64 | -46.36 | 1170 | 22.8 | -54.83 | -10.78 | -57.18 | 1166 |
| 57 | Bollinger reversion · 1h | reversion | 52.95 | -47.05 | 422 | 36.7 | -38.74 | -4.63 | -44.87 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.12 | -9.10 | -57.21 | 682 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.97 | -8.56 | -58.95 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -39.67 | -98.88 | 5235 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.73 | -29.64 | -82.24 | 1356 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.19 | -41.06 | -93.19 | 2352 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.18 | -28.58 | -89.26 | 1824 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.07 | -30.46 | -89.44 | 2181 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.02 | -25.13 | -87.27 | 1894 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -45.07 | -97.91 | 3316 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.18 | -43.22 | -96.20 | 3278 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.62 | -33.82 | -92.63 | 2116 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.81 | -29.81 | -80.63 | 1532 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -57.57 | -99.67 | 6104 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.71 | -32.34 | -91.82 | 2433 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.97 | -35.08 | -93.99 | 3097 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.12 | -99.79 | 5948 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.53 | -41.06 | -92.53 | 2169 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.32 | -18.04 | -49.23 | 650 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.94 | -21.53 | -76.22 | 1594 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.10 | -48.18 | -97.10 | 3195 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -59.35 | -99.03 | 4997 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.51 | -21.64 | -68.04 | 1198 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.80 | -39.53 | -93.80 | 2619 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.19 | -5.37 | -51.40 | 277 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.99 | -28.48 | -82.28 | 1628 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -68.87 | -99.71 | 6324 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.41 | -31.30 | -91.43 | 2433 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.42 | -20.53 | -83.46 | 1950 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.56 | -33.55 | -91.60 | 2108 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.00 | -46.83 | -98.03 | 3937 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.16 | -43.12 | -89.16 | 2141 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.75 | -28.07 | -66.92 | 772 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.40 | -22.97 | -70.06 | 1149 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.19 | -19.15 | -84.34 | 1797 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.91 | -49.84 | -97.92 | 4295 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -101.54 | -99.93 | 8153 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.48 | -5.99 | -52.48 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T20:45 | Gap and go | buy | AMD | 19.79 | — | entry |
| 2026-12-01T20:45 | Gap and go | sell | PLTR | 19.79 | 0.42 | stop-loss |
| 2026-12-01T20:40 | Agent | sell | LABU | 15.05 | -0.01 | rebalance down |
| 2026-12-01T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | TQQQ | 89.28 | — | entry |
| 2026-12-01T20:30 | Heikin-Ashi · 1h | buy | TNA | 1.61 | — | entry |
| 2026-12-01T20:30 | Heikin-Ashi · 1h | buy | TECL | 4.23 | — | entry |
| 2026-12-01T20:30 | Heikin-Ashi · 1h | buy | SOXL | 4.23 | — | entry |
| 2026-12-01T20:30 | Heikin-Ashi · 1h | buy | PLTR | 4.23 | — | entry |
| 2026-12-01T20:30 | Heikin-Ashi · 1h | sell | TSLA | 6.45 | 0.40 | exit signal |
| 2026-12-01T20:30 | Heikin-Ashi · 1h | sell | MSTR | 3.94 | -0.02 | exit signal |
| 2026-12-01T20:30 | Heikin-Ashi · 1h | sell | COIN | 3.90 | -0.06 | exit signal |
| 2026-12-01T20:25 | Agent (ML meta-label) | sell | META | 14.02 | 0.00 | selected signal exited |
| 2026-12-01T20:20 | Agent (ML meta-label) | buy | META | 14.02 | — | entry |
| 2026-12-01T20:15 | Agent | buy | LABU | 15.14 | — | rebalance up |
| 2026-12-01T20:10 | Agent (aggressive) | sell | TNA | 38.91 | 0.04 | selected signal exited |
| 2026-12-01T20:10 | Agent | sell | TNA | 15.20 | 0.01 | selected signal exited |
| 2026-12-01T20:10 | Agent | sell | IWM | 15.21 | -0.01 | selected signal exited |
| 2026-12-01T20:10 | Opening range 15m | buy | TNA | 1.11 | — | entry |
| 2026-12-01T20:10 | Opening range 15m | buy | LABU | 5.46 | — | entry |
| 2026-12-01T20:10 | Opening range 15m | sell | MSTR | 6.56 | -0.15 | exit signal |
| 2026-12-01T20:05 | Agent (aggressive) | sell | LABU | 38.84 | -0.03 | selected signal exited |
| 2026-12-01T20:05 | Agent | sell | LABU | 15.16 | 0.08 | rebalance down |
| 2026-12-01T20:00 | ROC + volume · 1h | buy | SPY | 1.33 | — | entry |
| 2026-12-01T20:00 | ROC + volume · 1h | buy | SOL-USD | 2.92 | — | entry |
| 2026-12-01T20:00 | ROC + volume · 1h | sell | BTC-USD | 3.92 | -0.02 | exit signal |
| 2026-12-01T19:55 | MFI reversion · 1h | sell | MSTR | 16.78 | 1.17 | target is flat |
| 2026-12-01T19:50 | Agent (rotation) | buy | LABU | 2.18 | — | following Stochastic reversion, Triple EMA stack, VWAP momentum |
| 2026-12-01T19:30 | Agent (rotation) | sell | LABU | 2.27 | -0.04 | selected signal exited |
| 2026-12-01T19:30 | Connors RSI(2) · 1h | sell | AAPL | 18.91 | 0.06 | exit signal |
| 2026-12-01T19:30 | OBV trend · 1h | buy | AMZN | 3.94 | — | entry signal |
| 2026-12-01T19:30 | OBV trend · 1h | sell | DOGE-USD | 3.35 | 0.10 | rebalance down |
| 2026-12-01T19:30 | VWAP momentum · 1h | buy | XRP-USD | 1.06 | — | entry |
| 2026-12-01T19:30 | VWAP momentum · 1h | buy | AAPL | 3.15 | — | entry signal |
| 2026-12-01T19:30 | VWAP momentum · 1h | sell | TSLA | 4.21 | 0.12 | exit signal |
| 2026-12-01T19:30 | Heikin-Ashi · 1h | buy | AMZN | 1.22 | — | entry signal |
| 2026-12-01T19:30 | Heikin-Ashi · 1h | sell | NVDA | 1.22 | -0.01 | exit signal |
| 2026-12-01T19:30 | MACD cross · 1h | sell | LABU | 1.58 | -0.03 | exit signal |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | buy | TQQQ | 2.54 | — | entry |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | buy | TECL | 3.81 | — | entry signal |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | buy | AMZN | 3.81 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 20:45:05.000154+00:00 -> 2026-12-01 20:55:05.000154+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
