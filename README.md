# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T18:16:05.000135+00:00 · 80603 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.85 (-24.15%)

Closed trades 266, win rate 35.7%, fees £7.17, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.20 | -0.02 |
| LABU | 30.28 | +0.45 |
| TNA | 15.17 | -0.02 |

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

Today: 26766 decisions in 2748 calls, $0.3376 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T18:16 | 3 / 17 / 10 | cash |  |
| Breezy | 2026-12-01T18:16 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-01T18:16 | 3 / 25 / 2 | BITX 50% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 22.44 | 3.35 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.07 | 16.07 | 0 | — | 15.20 | 5.19 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.11 | 4.11 | 0 | — | 3.78 | 1.39 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.20 | 2.20 | 70 | 45.7 | 9.43 | 1.50 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 99.23 | -0.77 | 0 | — | -0.39 | 0.06 | -12.24 | 1 |
| 9 | Gap and go | momentum | 98.78 | -1.22 | 245 | 31.0 | 1.41 | 0.53 | -7.10 | 231 |
| 10 | Hold SPY | benchmark | 97.68 | -2.32 | 0 | — | -3.72 | -0.71 | -11.71 | 1 |
| 11 | Agent (rotation) | meta | 97.62 | -2.38 | 250 | 30.8 | 4.29 | 1.44 | -4.98 | 182 |
| 12 | Three white soldiers · 1h | momentum | 97.02 | -2.98 | 26 | 19.2 | -1.95 | -1.36 | -6.59 | 26 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.08 | -2.90 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.66 | -5.34 | 180 | 32.8 | -1.76 | -1.89 | -4.00 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.13 | -6.87 | 0 | — | -7.99 | -1.61 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.40 | -9.60 | 120 | 24.2 | -3.69 | -3.10 | -6.01 | 20 |
| 18 | Max aggression: 5-day momentum | meta | 90.07 | -9.93 | 28 | 39.3 | -44.22 | -1.80 | -67.33 | 22 |
| 19 | Opening range 30m | breakout | 90.05 | -9.95 | 515 | 35.1 | -2.76 | -0.74 | -12.40 | 545 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.02 | -2.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.46 | -16.54 | 21 | 19.0 | -15.75 | -3.36 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.51 | -0.72 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.74 | -20.49 | 150 |
| 25 | Opening range 15m | breakout | 81.34 | -18.66 | 652 | 32.7 | -13.54 | -3.61 | -21.36 | 680 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.39 | -6.24 | -17.68 | 66 |
| 27 | Volume breakout · 1h | breakout | 78.86 | -21.14 | 197 | 33.5 | -17.95 | -7.58 | -20.24 | 64 |
| 28 | Parabolic SAR · 1h | trend | 78.83 | -21.17 | 230 | 28.7 | -24.94 | -5.84 | -28.39 | 179 |
| 29 | Agent (aggressive) | meta | 77.72 | -22.28 | 122 | 34.4 | -10.96 | -2.89 | -13.76 | 86 |
| 30 | Agent | meta | 75.85 | -24.15 | 266 | 35.7 | -25.06 | -5.54 | -26.57 | 196 |
| 31 | Keltner breakout · 1h | breakout | 75.50 | -24.50 | 148 | 23.6 | -24.03 | -6.06 | -26.84 | 154 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 75.43 | -24.57 | 3 | 0.0 | -17.16 | -1.76 | -33.66 | 1 |
| 33 | Max aggression: 1-day momentum | meta | 75.30 | -24.70 | 36 | 30.6 | -50.69 | -2.94 | -63.62 | 36 |
| 34 | Connors RSI(2) · 1h | reversion | 75.12 | -24.88 | 256 | 39.5 | -15.55 | -7.04 | -15.57 | 64 |
| 35 | Donchian 55/20 · 1h | breakout | 74.62 | -25.38 | 98 | 12.2 | -26.49 | -6.87 | -28.12 | 78 |
| 36 | ADX DI cross · 1h | trend | 74.56 | -25.44 | 277 | 19.9 | -35.01 | -6.26 | -40.26 | 288 |
| 37 | Ichimoku · 1h | trend | 74.05 | -25.95 | 121 | 14.9 | -25.20 | -6.13 | -27.08 | 98 |
| 38 | Daily: Momentum burst | daily | 73.12 | -26.88 | 31 | 16.1 | -30.34 | -4.07 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 70.79 | -29.21 | 225 | 18.7 | -36.40 | -6.54 | -41.58 | 221 |
| 40 | Hold BTC | benchmark | 70.29 | -29.71 | 3 | 0.0 | -28.11 | -4.84 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.19 | -30.81 | 225 | 23.1 | -30.59 | -8.08 | -32.98 | 207 |
| 42 | MACD zero-line · 1h | trend | 67.46 | -32.54 | 206 | 16.5 | -29.52 | -7.39 | -33.29 | 192 |
| 43 | Stochastic reversion · 1h | reversion | 67.06 | -32.95 | 436 | 40.4 | -33.11 | -3.46 | -42.34 | 415 |
| 44 | OBV trend · 1h | momentum | 66.80 | -33.20 | 344 | 19.2 | -35.07 | -8.64 | -37.05 | 205 |
| 45 | RSI momentum · 1h | momentum | 65.95 | -34.05 | 209 | 15.3 | -36.69 | -7.60 | -39.45 | 193 |
| 46 | Donchian 20/10 · 1h | breakout | 65.02 | -34.98 | 190 | 16.8 | -34.97 | -7.33 | -40.11 | 203 |
| 47 | EMA 20/50 cross · 1h | trend | 64.61 | -35.39 | 138 | 9.4 | -33.34 | -9.23 | -35.26 | 117 |
| 48 | Triple EMA stack · 1h | trend | 64.49 | -35.51 | 182 | 14.8 | -36.57 | -8.95 | -38.40 | 154 |
| 49 | ROC + volume · 1h | momentum | 63.94 | -36.06 | 483 | 26.5 | -35.21 | -6.54 | -38.66 | 335 |
| 50 | Heikin-Ashi · 1h | trend | 63.29 | -36.71 | 595 | 23.5 | -40.81 | -7.48 | -45.45 | 615 |
| 51 | MFI reversion · 1h | reversion | 62.97 | -37.03 | 574 | 32.6 | -34.01 | -4.88 | -39.11 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 61.44 | -38.56 | 323 | 12.7 | -40.36 | -8.35 | -45.91 | 302 |
| 53 | MACD cross · 1h | trend | 60.74 | -39.26 | 513 | 21.1 | -49.17 | -8.78 | -54.28 | 494 |
| 54 | Agent (ML meta-label) | meta | 56.10 | -43.90 | 2104 | 25.9 | -25.37 | -3.56 | -28.58 | 305 |
| 55 | CCI reversion · 1h | reversion | 55.42 | -44.58 | 492 | 39.8 | -45.96 | -7.07 | -52.53 | 490 |
| 56 | VWAP momentum · 1h | momentum | 53.37 | -46.63 | 1167 | 22.7 | -55.48 | -11.13 | -57.30 | 1168 |
| 57 | Bollinger reversion · 1h | reversion | 52.92 | -47.08 | 422 | 36.7 | -38.90 | -4.66 | -44.99 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.53 | -9.21 | -57.74 | 687 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.65 | -8.59 | -58.60 | 574 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -39.93 | -98.90 | 5269 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.61 | -29.74 | -82.06 | 1366 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.08 | -40.24 | -93.13 | 2340 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.09 | -28.46 | -89.14 | 1838 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.07 | -30.34 | -89.44 | 2177 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.09 | -25.14 | -87.35 | 1888 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -44.61 | -97.91 | 3309 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.18 | -43.80 | -96.21 | 3283 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.78 | -33.86 | -92.79 | 2114 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.77 | -29.67 | -80.59 | 1531 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -57.24 | -99.67 | 6117 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.85 | -32.68 | -91.95 | 2432 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.06 | -35.51 | -94.08 | 3104 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.38 | -99.78 | 5956 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.48 | -39.90 | -92.55 | 2165 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.21 | -17.88 | -49.43 | 644 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.37 | -21.90 | -76.56 | 1599 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.13 | -48.13 | -97.13 | 3189 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -59.50 | -99.04 | 5002 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.27 | -21.29 | -68.04 | 1192 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.84 | -39.82 | -93.87 | 2614 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.03 | -5.35 | -51.42 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.19 | -28.80 | -82.40 | 1636 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -68.61 | -99.71 | 6332 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.47 | -31.45 | -91.47 | 2432 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.68 | -20.76 | -83.70 | 1961 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.65 | -33.61 | -91.66 | 2127 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.06 | -47.70 | -98.08 | 3952 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.34 | -43.20 | -89.34 | 2148 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.69 | -28.02 | -66.69 | 772 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.30 | -22.86 | -69.87 | 1153 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.21 | -19.13 | -84.35 | 1798 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.92 | -50.00 | -97.92 | 4292 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -100.38 | -99.93 | 8134 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.65 | -5.94 | -53.51 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T18:10 | Agent | buy | IWM | 15.22 | — | following CCI reversion |
| 2026-12-01T18:08 | Agent (rotation) | sell | TEAM | 4.03 | 0.00 | selected signal exited |
| 2026-12-01T18:08 | Agent (rotation) | sell | PAM | 4.06 | 0.03 | selected signal exited |
| 2026-12-01T18:08 | Agent (rotation) | sell | KNOP | 4.32 | 0.39 | selected signal exited |
| 2026-12-01T18:08 | Copy: Insider buying | buy | KYMR | 11.02 | — | entry |
| 2026-12-01T18:08 | Copy: Insider buying | buy | HOOD | 12.78 | — | entry |
| 2026-12-01T18:08 | Copy: Insider buying | buy | ET | 12.78 | — | entry |
| 2026-12-01T18:08 | Copy: Insider buying | sell | TEAM | 12.25 | 0.01 | target is flat |
| 2026-12-01T18:08 | Copy: Insider buying | sell | PAM | 12.34 | 0.09 | target is flat |
| 2026-12-01T18:08 | Copy: Insider buying | sell | KNOP | 12.01 | 0.85 | target is flat |
| 2026-12-01T18:05 | Agent (aggressive) | buy | TNA | 38.88 | — | following Williams %R |
| 2026-12-01T18:05 | Agent | buy | TNA | 15.19 | — | following Williams %R |
| 2026-12-01T18:00 | Squeeze breakout · 1h | sell | SOL-USD | 20.38 | 0.07 | exit signal |
| 2026-12-01T18:00 | Bollinger breakout · 1h | sell | SOL-USD | 3.53 | -0.01 | exit signal |
| 2026-12-01T18:00 | Donchian 20/10 · 1h | buy | COIN | 3.25 | — | entry |
| 2026-12-01T18:00 | Donchian 20/10 · 1h | sell | ETH-USD | 3.50 | -0.05 | exit signal |
| 2026-12-01T18:00 | OBV trend · 1h | buy | TQQQ | 5.14 | — | entry |
| 2026-12-01T18:00 | OBV trend · 1h | buy | TNA | 5.14 | — | entry |
| 2026-12-01T18:00 | OBV trend · 1h | sell | ETH-USD | 5.44 | -0.08 | exit signal |
| 2026-12-01T18:00 | OBV trend · 1h | sell | BTC-USD | 5.48 | -0.04 | exit signal |
| 2026-12-01T18:00 | VWAP momentum · 1h | buy | MSTR | 2.13 | — | entry |
| 2026-12-01T18:00 | VWAP momentum · 1h | buy | COIN | 3.14 | — | entry |
| 2026-12-01T18:00 | VWAP momentum · 1h | sell | BTC-USD | 5.27 | -0.04 | exit signal |
| 2026-12-01T18:00 | ADX DI cross · 1h | buy | COIN | 1.38 | — | entry |
| 2026-12-01T18:00 | ADX DI cross · 1h | buy | BITX | 5.33 | — | entry |
| 2026-12-01T18:00 | ADX DI cross · 1h | sell | BTC-USD | 6.58 | 0.07 | exit signal |
| 2026-12-01T18:00 | MACD cross · 1h | buy | PLTR | 3.06 | — | entry |
| 2026-12-01T18:00 | MACD cross · 1h | sell | BTC-USD | 3.06 | -0.03 | exit signal |
| 2026-12-01T18:00 | Opening range 15m | buy | LABU | 1.52 | — | entry |
| 2026-12-01T18:00 | Opening range 15m | buy | IWM | 5.08 | — | entry |
| 2026-12-01T18:00 | Opening range 15m | sell | BITX | 6.61 | -0.09 | stop-loss |
| 2026-12-01T17:51 | Agent (rotation) | buy | GOOGL | 2.17 | — | entry |
| 2026-12-01T17:51 | Volume breakout · 1h | buy | IWM | 13.17 | — | entry |
| 2026-12-01T17:51 | Volume breakout · 1h | sell | TQQQ | 9.90 | 0.05 | target is flat |
| 2026-12-01T17:51 | Volume breakout · 1h | sell | NVDA | 9.84 | -0.02 | target is flat |
| 2026-12-01T17:51 | Volume breakout · 1h | sell | AMD | 9.88 | 0.03 | target is flat |
| 2026-12-01T17:30 | Agent (ML meta-label) | sell | UPRO | 14.01 | 0.02 | selected signal exited |
| 2026-12-01T17:30 | Agent (ML meta-label) | sell | TQQQ | 14.03 | 0.01 | selected signal exited |
| 2026-12-01T17:30 | Agent (ML meta-label) | sell | SOXL | 14.10 | 0.11 | selected signal exited |
| 2026-12-01T17:25 | Agent (ML meta-label) | buy | TQQQ | 14.01 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 18:16:05.000135+00:00 -> 2026-12-01 18:26:05.000135+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
