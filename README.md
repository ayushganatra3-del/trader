# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T15:40:05.000107+00:00 · 81742 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.84 (-24.16%)

Closed trades 271, win rate 36.5%, fees £7.27, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-02 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-01)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 27.26 · VIX 19.26 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, LABU 5.2, AAPL 3.9, META 3.9, SQQQ 3.8, PLTR 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 16350 decisions in 2457 calls, $0.2173 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T15:40 | 0 / 12 / 18 | cash |  |
| Breezy | 2026-12-02T15:40 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-02T15:40 | 3 / 23 / 4 | COIN 58% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.07 | +1.46% | 10 |
| Stochastic reversion | LABU | 2.98 | +12.75% | 7 |
| OBV trend | QQQ | 2.88 | +2.25% | 8 |
| CCI reversion | TNA | 2.86 | +6.36% | 10 |
| Triple EMA stack | LABU | 2.79 | +10.65% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.67 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.38 | 15.38 | 0 | — | 14.70 | 4.80 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.38 | 4.38 | 0 | — | 6.99 | 1.69 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 103.15 | 3.15 | 70 | 45.7 | 10.40 | 1.63 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.28 | -0.72 | 252 | 32.1 | 2.95 | 1.03 | -5.59 | 227 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.85 | -1.15 | 0 | — | 1.05 | 0.36 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 98.06 | -1.94 | 265 | 34.0 | 5.77 | 1.91 | -4.98 | 186 |
| 11 | Hold SPY | benchmark | 97.48 | -2.52 | 0 | — | -3.27 | -0.80 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 96.84 | -3.16 | 26 | 19.2 | -1.92 | -1.33 | -6.19 | 25 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.31 | -3.12 | -7.38 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.87 | -20.08 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.31 | -5.69 | 184 | 33.2 | -2.26 | -2.35 | -4.17 | 50 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.11 | -6.89 | 0 | — | -9.41 | -1.95 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.48 | -9.52 | 525 | 36.4 | -2.72 | -0.72 | -11.85 | 538 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.46 | -11.18 | 22 |
| 19 | Trend pullback · 1h | trend | 89.04 | -10.96 | 124 | 23.4 | -4.08 | -3.33 | -5.44 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.93 | -3.18 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum ⏸ | meta | 85.58 | -14.42 | 29 | 41.4 | -44.96 | -1.80 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.63 | -16.37 | 22 | 18.2 | -15.33 | -3.73 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -11.49 | -0.82 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.33 | -17.67 | 195 | 40.5 | -16.88 | -3.33 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.40 | -5.76 | -16.50 | 61 |
| 26 | Opening range 15m | breakout | 80.29 | -19.70 | 679 | 32.8 | -14.91 | -3.95 | -21.32 | 687 |
| 27 | Parabolic SAR · 1h | trend | 78.10 | -21.90 | 233 | 29.2 | -25.96 | -6.08 | -28.41 | 183 |
| 28 | Agent (aggressive) | meta | 77.85 | -22.15 | 125 | 35.2 | -10.80 | -2.84 | -13.76 | 88 |
| 29 | Volume breakout · 1h | breakout | 77.76 | -22.24 | 207 | 33.3 | -19.58 | -8.77 | -20.42 | 60 |
| 30 | Agent | meta | 75.84 | -24.16 | 271 | 36.5 | -24.71 | -5.43 | -26.47 | 203 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 75.00 | -25.00 | 3 | 0.0 | -17.16 | -1.77 | -33.66 | 1 |
| 32 | Keltner breakout · 1h | breakout | 74.92 | -25.08 | 152 | 23.0 | -23.15 | -5.75 | -24.50 | 145 |
| 33 | Max aggression: 1-day momentum | meta | 74.44 | -25.56 | 37 | 29.7 | -50.24 | -2.89 | -63.62 | 36 |
| 34 | Connors RSI(2) · 1h | reversion | 74.41 | -25.59 | 262 | 38.9 | -15.90 | -7.19 | -16.05 | 65 |
| 35 | Donchian 55/20 · 1h | breakout | 74.23 | -25.77 | 100 | 12.0 | -25.86 | -6.68 | -27.06 | 75 |
| 36 | ADX DI cross · 1h | trend | 73.64 | -26.36 | 280 | 20.0 | -34.54 | -6.09 | -38.12 | 288 |
| 37 | Daily: Momentum burst | daily | 72.84 | -27.16 | 32 | 18.8 | -30.61 | -4.12 | -35.32 | 27 |
| 38 | Ichimoku · 1h | trend | 72.72 | -27.28 | 127 | 15.0 | -26.26 | -6.44 | -27.28 | 97 |
| 39 | Supertrend · 1h | trend | 70.29 | -29.71 | 227 | 18.5 | -34.14 | -6.22 | -39.16 | 215 |
| 40 | Hold BTC | benchmark | 69.05 | -30.95 | 3 | 0.0 | -29.85 | -5.44 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.44 | -31.56 | 227 | 23.3 | -31.02 | -8.18 | -32.30 | 196 |
| 42 | Stochastic reversion · 1h | reversion | 66.36 | -33.64 | 437 | 40.3 | -34.87 | -3.69 | -42.87 | 418 |
| 43 | MACD zero-line · 1h | trend | 66.32 | -33.68 | 209 | 17.7 | -30.49 | -7.54 | -33.24 | 192 |
| 44 | OBV trend · 1h | momentum | 65.92 | -34.08 | 351 | 18.8 | -37.52 | -9.38 | -38.29 | 212 |
| 45 | RSI momentum · 1h | momentum | 65.70 | -34.30 | 212 | 15.6 | -37.55 | -7.73 | -39.31 | 190 |
| 46 | Donchian 20/10 · 1h | breakout | 64.10 | -35.90 | 195 | 16.4 | -35.69 | -7.54 | -39.96 | 193 |
| 47 | EMA 20/50 cross · 1h | trend | 63.77 | -36.23 | 143 | 9.1 | -34.96 | -9.76 | -35.81 | 122 |
| 48 | Triple EMA stack · 1h | trend | 63.73 | -36.27 | 186 | 14.5 | -37.13 | -9.24 | -38.36 | 154 |
| 49 | ROC + volume · 1h | momentum | 62.97 | -37.03 | 495 | 26.9 | -35.79 | -6.59 | -38.17 | 316 |
| 50 | Heikin-Ashi · 1h | trend | 61.84 | -38.16 | 612 | 24.0 | -43.11 | -7.99 | -45.51 | 615 |
| 51 | MFI reversion · 1h | reversion | 61.53 | -38.47 | 575 | 32.7 | -35.34 | -5.11 | -39.13 | 190 |
| 52 | EMA 9/21 cross · 1h | trend | 60.68 | -39.32 | 326 | 12.6 | -40.51 | -8.42 | -44.91 | 297 |
| 53 | MACD cross · 1h | trend | 59.57 | -40.43 | 519 | 21.4 | -49.62 | -8.85 | -54.08 | 494 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -26.01 | -3.68 | -29.96 | 263 |
| 55 | CCI reversion · 1h | reversion | 55.21 | -44.79 | 493 | 40.0 | -46.52 | -7.22 | -52.53 | 492 |
| 56 | VWAP momentum · 1h | momentum | 52.55 | -47.45 | 1188 | 22.7 | -56.66 | -11.45 | -57.32 | 1152 |
| 57 | Bollinger reversion · 1h | reversion | 52.16 | -47.84 | 423 | 36.9 | -39.92 | -4.83 | -45.09 | 434 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.74 | -9.30 | -56.81 | 685 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.43 | -8.94 | -58.01 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -40.18 | -98.89 | 5292 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.55 | -29.88 | -81.93 | 1350 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.26 | -40.99 | -93.31 | 2352 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.45 | -28.96 | -89.57 | 1835 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.22 | -30.77 | -89.33 | 2173 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.83 | -24.77 | -86.90 | 1863 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -45.02 | -97.91 | 3290 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.16 | -43.26 | -96.17 | 3288 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.51 | -33.32 | -92.52 | 2106 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.73 | -29.75 | -80.01 | 1528 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -58.50 | -99.69 | 6134 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.98 | -33.05 | -92.07 | 2443 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.79 | -34.65 | -93.81 | 3091 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.92 | -99.78 | 5922 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.52 | -40.95 | -92.52 | 2149 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.75 | -18.22 | -48.78 | 654 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.75 | -21.63 | -76.79 | 1606 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.05 | -47.35 | -97.05 | 3173 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.08 | -59.50 | -99.08 | 5019 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.24 | -22.02 | -68.36 | 1197 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.98 | -40.23 | -94.01 | 2625 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.04 | -5.51 | -51.97 | 276 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.96 | -28.41 | -82.01 | 1634 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -69.96 | -99.72 | 6333 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.61 | -31.78 | -91.61 | 2457 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.43 | -20.66 | -83.59 | 1972 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.69 | -33.54 | -91.72 | 2116 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -49.02 | -98.10 | 3966 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.37 | -43.39 | -89.43 | 2147 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.55 | -27.24 | -66.65 | 776 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.98 | -23.14 | -70.41 | 1148 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.71 | -19.76 | -84.75 | 1790 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.03 | -51.41 | -98.05 | 4322 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -92.59 | -99.92 | 8114 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.29 | -5.86 | -51.06 | 281 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T15:35 | Opening range 15m | buy | TNA | 20.06 | — | entry signal |
| 2026-12-02T15:35 | Opening range 15m | buy | IWM | 20.07 | — | entry signal |
| 2026-12-02T15:30 | MFI reversion · 1h | buy | SQQQ | 10.44 | — | entry signal |
| 2026-12-02T15:30 | MFI reversion · 1h | sell | MSTR | 3.14 | -0.07 | rebalance down |
| 2026-12-02T15:30 | MFI reversion · 1h | sell | ETHU | 3.76 | 0.00 | rebalance down |
| 2026-12-02T15:30 | MFI reversion · 1h | sell | BITX | 3.54 | 0.02 | rebalance down |
| 2026-12-02T15:30 | Connors RSI(2) · 1h | buy | META | 18.61 | — | entry signal |
| 2026-12-02T15:30 | Volume breakout · 1h | buy | LABU | 19.46 | — | entry signal |
| 2026-12-02T15:30 | Volume breakout · 1h | sell | GOOGL | 19.12 | -0.41 | exit signal |
| 2026-12-02T15:30 | Donchian 20/10 · 1h | sell | GOOGL | 3.50 | -0.06 | exit signal |
| 2026-12-02T15:30 | ROC + volume · 1h | buy | QQQ | 4.50 | — | entry signal |
| 2026-12-02T15:30 | ROC + volume · 1h | buy | AMZN | 4.50 | — | entry signal |
| 2026-12-02T15:30 | ROC + volume · 1h | buy | AMD | 4.50 | — | entry signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | buy | SQQQ | 13.16 | — | entry signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | buy | PLTR | 7.71 | — | rebalance up |
| 2026-12-02T15:30 | VWAP momentum · 1h | buy | LABU | 13.18 | — | entry signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | buy | AAPL | 10.03 | — | rebalance up |
| 2026-12-02T15:30 | VWAP momentum · 1h | sell | UPRO | 3.54 | -0.02 | exit signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | sell | TQQQ | 1.77 | -0.04 | exit signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | sell | TNA | 3.31 | -0.03 | exit signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | sell | TECL | 4.01 | -0.12 | exit signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | sell | SPY | 3.13 | -0.01 | exit signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | sell | SOXL | 2.89 | -0.25 | exit signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | sell | QQQ | 3.12 | -0.02 | exit signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | sell | IWM | 3.14 | -0.00 | exit signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | sell | GOOGL | 3.07 | -0.07 | exit signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | sell | AMZN | 4.48 | 0.06 | exit signal |
| 2026-12-02T15:30 | VWAP momentum · 1h | sell | AMD | 5.41 | 0.09 | exit signal |
| 2026-12-02T15:30 | Heikin-Ashi · 1h | buy | PLTR | 11.24 | — | rebalance up |
| 2026-12-02T15:30 | Heikin-Ashi · 1h | buy | AMZN | 9.27 | — | rebalance up |
| 2026-12-02T15:30 | Heikin-Ashi · 1h | sell | UPRO | 6.36 | 0.25 | exit signal |
| 2026-12-02T15:30 | Heikin-Ashi · 1h | sell | TQQQ | 3.26 | 0.20 | exit signal |
| 2026-12-02T15:30 | Heikin-Ashi · 1h | sell | TECL | 3.99 | -0.24 | exit signal |
| 2026-12-02T15:30 | Heikin-Ashi · 1h | sell | SPY | 6.26 | 0.10 | exit signal |
| 2026-12-02T15:30 | Heikin-Ashi · 1h | sell | SOXL | 3.75 | -0.48 | exit signal |
| 2026-12-02T15:30 | Heikin-Ashi · 1h | sell | QQQ | 6.27 | 0.14 | exit signal |
| 2026-12-02T15:30 | Heikin-Ashi · 1h | sell | GOOGL | 6.23 | 0.02 | exit signal |
| 2026-12-02T15:30 | Heikin-Ashi · 1h | sell | AMD | 3.91 | -0.05 | exit signal |
| 2026-12-02T15:30 | ADX DI cross · 1h | buy | MSTR | 7.36 | — | entry |
| 2026-12-02T15:30 | ADX DI cross · 1h | sell | SOXL | 6.75 | 0.17 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 15:40:05.000107+00:00 -> 2026-12-02 15:50:05.000107+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
