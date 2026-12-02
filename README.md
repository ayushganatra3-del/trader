# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T15:10:05.000099+00:00 · 81714 ticks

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

Today: 13830 decisions in 2373 calls, $0.1878 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T15:10 | 2 / 13 / 15 | cash |  |
| Breezy | 2026-12-02T15:10 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-02T15:10 | 3 / 23 / 4 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.07 | +1.46% | 10 |
| Stochastic reversion | LABU | 2.98 | +12.75% | 7 |
| CCI reversion | TNA | 2.86 | +6.36% | 10 |
| Triple EMA stack | LABU | 2.79 | +10.65% | 8 |
| Stochastic reversion | TNA | 2.74 | +9.57% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.64 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 114.95 | 14.95 | 0 | — | 14.09 | 4.67 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.45 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.52 | 4.52 | 0 | — | 6.64 | 1.82 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 103.37 | 3.37 | 70 | 45.7 | 10.63 | 1.65 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.17 | -0.82 | 252 | 32.1 | 2.89 | 1.00 | -5.59 | 226 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.95 | -1.05 | 0 | — | 1.05 | 0.36 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 98.34 | -1.66 | 265 | 34.0 | 4.86 | 1.59 | -4.98 | 185 |
| 11 | Hold SPY | benchmark | 97.84 | -2.16 | 0 | — | -2.82 | -0.62 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.27 | -2.73 | 26 | 19.2 | -1.35 | -0.92 | -6.05 | 24 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.17 | -2.59 | -7.38 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.92 | -5.08 | 183 | 33.3 | -1.71 | -1.81 | -4.17 | 50 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.86 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.14 | -6.86 | 0 | — | -9.47 | -1.94 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.51 | -9.49 | 525 | 36.4 | -2.69 | -0.71 | -11.85 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.39 | -11.18 | 22 |
| 19 | Trend pullback · 1h | trend | 89.18 | -10.82 | 124 | 23.4 | -3.96 | -3.23 | -5.32 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.53 | -2.64 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum ⏸ | meta | 85.58 | -14.42 | 29 | 41.4 | -43.28 | -1.68 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.50 | -16.50 | 22 | 18.2 | -15.48 | -3.48 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -10.86 | -0.57 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.33 | -17.67 | 195 | 40.5 | -16.88 | -3.30 | -20.11 | 148 |
| 25 | Opening range 15m | breakout | 81.22 | -18.78 | 669 | 33.3 | -13.92 | -3.69 | -21.32 | 683 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.45 | -5.75 | -16.55 | 61 |
| 27 | Parabolic SAR · 1h | trend | 78.72 | -21.28 | 231 | 28.6 | -25.34 | -5.87 | -28.41 | 182 |
| 28 | Volume breakout · 1h | breakout | 77.89 | -22.11 | 206 | 33.5 | -19.49 | -8.66 | -20.42 | 59 |
| 29 | Agent (aggressive) | meta | 77.85 | -22.15 | 125 | 35.2 | -10.80 | -2.82 | -13.76 | 88 |
| 30 | Agent | meta | 75.84 | -24.16 | 271 | 36.5 | -24.65 | -5.36 | -26.53 | 203 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 75.76 | -24.24 | 3 | 0.0 | -16.38 | -1.73 | -33.66 | 1 |
| 32 | Keltner breakout · 1h | breakout | 75.70 | -24.30 | 150 | 23.3 | -24.07 | -6.03 | -26.16 | 152 |
| 33 | Max aggression: 1-day momentum | meta | 75.38 | -24.62 | 37 | 29.7 | -49.67 | -2.81 | -63.62 | 36 |
| 34 | Donchian 55/20 · 1h | breakout | 74.76 | -25.25 | 100 | 12.0 | -26.46 | -6.81 | -28.12 | 78 |
| 35 | ADX DI cross · 1h | trend | 74.58 | -25.42 | 277 | 19.9 | -33.89 | -5.90 | -38.12 | 288 |
| 36 | Connors RSI(2) · 1h | reversion | 74.42 | -25.58 | 262 | 38.9 | -15.88 | -7.11 | -16.05 | 64 |
| 37 | Ichimoku · 1h | trend | 73.47 | -26.53 | 126 | 15.1 | -25.58 | -6.22 | -27.28 | 97 |
| 38 | Daily: Momentum burst | daily | 73.15 | -26.85 | 32 | 18.8 | -30.35 | -4.04 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.68 | -29.32 | 227 | 18.5 | -33.38 | -6.01 | -38.96 | 217 |
| 40 | Hold BTC | benchmark | 69.15 | -30.85 | 3 | 0.0 | -29.78 | -5.31 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.78 | -31.22 | 227 | 23.3 | -30.65 | -8.04 | -32.28 | 201 |
| 42 | MACD zero-line · 1h | trend | 66.99 | -33.02 | 207 | 16.9 | -30.01 | -7.40 | -33.36 | 192 |
| 43 | OBV trend · 1h | momentum | 66.50 | -33.50 | 350 | 18.9 | -36.76 | -9.07 | -38.09 | 211 |
| 44 | Stochastic reversion · 1h | reversion | 66.48 | -33.52 | 437 | 40.3 | -34.31 | -3.59 | -42.36 | 418 |
| 45 | RSI momentum · 1h | momentum | 66.22 | -33.78 | 212 | 15.6 | -37.55 | -7.75 | -39.86 | 190 |
| 46 | Donchian 20/10 · 1h | breakout | 64.76 | -35.24 | 193 | 16.6 | -34.90 | -7.27 | -39.78 | 196 |
| 47 | EMA 20/50 cross · 1h | trend | 64.23 | -35.77 | 142 | 9.2 | -34.47 | -9.55 | -35.60 | 122 |
| 48 | Triple EMA stack · 1h | trend | 64.13 | -35.87 | 186 | 14.5 | -36.10 | -8.81 | -37.68 | 144 |
| 49 | ROC + volume · 1h | momentum | 63.46 | -36.55 | 491 | 26.7 | -35.91 | -6.59 | -38.80 | 327 |
| 50 | Heikin-Ashi · 1h | trend | 62.52 | -37.48 | 604 | 23.5 | -41.97 | -7.69 | -45.22 | 615 |
| 51 | MFI reversion · 1h | reversion | 61.91 | -38.09 | 575 | 32.7 | -35.09 | -5.04 | -39.22 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 61.25 | -38.75 | 326 | 12.6 | -40.04 | -8.23 | -44.91 | 297 |
| 53 | MACD cross · 1h | trend | 60.11 | -39.89 | 517 | 21.1 | -49.22 | -8.67 | -54.08 | 494 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -23.29 | -3.35 | -26.55 | 282 |
| 55 | CCI reversion · 1h | reversion | 55.24 | -44.76 | 493 | 40.0 | -46.54 | -7.16 | -52.53 | 492 |
| 56 | VWAP momentum · 1h | momentum | 53.31 | -46.69 | 1177 | 22.8 | -55.74 | -11.09 | -57.06 | 1161 |
| 57 | Bollinger reversion · 1h | reversion | 52.40 | -47.60 | 423 | 36.9 | -39.72 | -4.76 | -45.09 | 434 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.45 | -9.29 | -58.39 | 691 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.84 | -8.70 | -57.70 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -39.50 | -98.87 | 5294 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.49 | -29.11 | -81.89 | 1344 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.23 | -39.90 | -93.25 | 2329 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.35 | -28.50 | -89.42 | 1834 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.17 | -30.26 | -89.24 | 2174 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.70 | -24.06 | -86.90 | 1869 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -43.94 | -97.90 | 3295 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.12 | -41.97 | -96.13 | 3303 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.51 | -32.22 | -92.52 | 2106 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.59 | -28.92 | -80.01 | 1522 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -55.22 | -99.69 | 6114 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.85 | -31.91 | -91.97 | 2442 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.75 | -33.20 | -93.82 | 3082 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.84 | -99.78 | 5922 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.49 | -39.60 | -92.49 | 2149 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.66 | -18.13 | -48.78 | 654 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.39 | -21.24 | -76.65 | 1605 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.03 | -45.65 | -97.04 | 3172 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.07 | -56.59 | -99.07 | 5016 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.21 | -21.90 | -68.35 | 1200 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.92 | -39.06 | -93.98 | 2625 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.26 | -5.34 | -51.40 | 277 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.85 | -27.98 | -82.04 | 1634 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -65.20 | -99.72 | 6326 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.52 | -30.70 | -91.52 | 2445 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.41 | -20.28 | -83.41 | 1951 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.66 | -32.75 | -91.67 | 2114 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.07 | -45.62 | -98.08 | 3960 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.34 | -41.57 | -89.39 | 2144 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.43 | -27.18 | -66.61 | 773 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.71 | -22.76 | -70.17 | 1150 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.57 | -19.26 | -84.65 | 1788 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.01 | -49.32 | -98.02 | 4312 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -83.08 | -99.92 | 8119 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.26 | -5.89 | -52.02 | 291 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T15:10 | Opening range 15m | buy | TECL | 7.94 | — | entry |
| 2026-12-02T15:10 | Opening range 15m | sell | SOXL | 7.94 | -0.23 | exit signal |
| 2026-12-02T15:06 | Day trade: Stocks in Play ORB | buy | LABU | 23.77 | — | entry |
| 2026-12-02T15:06 | Day trade: Stocks in Play ORB | sell | SOXL | 23.51 | -0.37 | target is flat |
| 2026-12-02T15:06 | Keltner breakout · 1h | buy | TQQQ | 1.98 | — | entry |
| 2026-12-02T15:06 | Keltner breakout · 1h | buy | TECL | 5.42 | — | entry |
| 2026-12-02T15:06 | Keltner breakout · 1h | sell | GOOGL | 7.40 | -0.04 | stop-loss |
| 2026-12-02T15:06 | Bollinger breakout · 1h | buy | TSLA | 3.55 | — | rebalance up |
| 2026-12-02T15:06 | Bollinger breakout · 1h | buy | MSTR | 3.67 | — | rebalance up |
| 2026-12-02T15:06 | Bollinger breakout · 1h | buy | META | 3.60 | — | rebalance up |
| 2026-12-02T15:06 | Bollinger breakout · 1h | buy | IWM | 3.49 | — | rebalance up |
| 2026-12-02T15:06 | Bollinger breakout · 1h | buy | COIN | 3.76 | — | rebalance up |
| 2026-12-02T15:06 | Bollinger breakout · 1h | sell | GOOGL | 6.21 | 0.15 | stop-loss |
| 2026-12-02T15:06 | ROC + volume · 1h | sell | MSTR | 2.83 | -0.04 | target is flat |
| 2026-12-02T15:00 | OBV trend · 1h | buy | TECL | 4.33 | — | entry |
| 2026-12-02T15:00 | OBV trend · 1h | buy | SOXL | 3.44 | — | rebalance up |
| 2026-12-02T15:00 | OBV trend · 1h | sell | SOL-USD | 3.89 | -0.05 | exit signal |
| 2026-12-02T15:00 | OBV trend · 1h | sell | ETH-USD | 3.88 | -0.05 | exit signal |
| 2026-12-02T15:00 | VWAP momentum · 1h | buy | TECL | 2.92 | — | rebalance up |
| 2026-12-02T15:00 | VWAP momentum · 1h | sell | ETH-USD | 2.70 | -0.03 | exit signal |
| 2026-12-02T15:00 | VWAP momentum · 1h | sell | DOGE-USD | 3.12 | -0.01 | exit signal |
| 2026-12-02T15:00 | MACD cross · 1h | sell | DOGE-USD | 3.15 | -0.02 | exit signal |
| 2026-12-02T14:55 | ROC + volume · 1h | sell | AMZN | 2.98 | 0.10 | target is flat |
| 2026-12-02T14:55 | VWAP momentum · 1h | sell | META | 3.31 | -0.02 | target is flat |
| 2026-12-02T14:51 | Day trade: Stocks in Play ORB | buy | SOXL | 23.88 | — | entry |
| 2026-12-02T14:51 | Day trade: Stocks in Play ORB | buy | QQQ | 23.88 | — | entry |
| 2026-12-02T14:51 | Day trade: Stocks in Play ORB | sell | LABU | 24.28 | 0.54 | target is flat |
| 2026-12-02T14:51 | Agent (aggressive) | sell | IWM | 38.97 | 0.10 | selected signal exited |
| 2026-12-02T14:51 | Agent | sell | TNA | 15.28 | 0.14 | selected signal exited |
| 2026-12-02T14:51 | Agent | sell | IWM | 15.17 | 0.04 | selected signal exited |
| 2026-12-02T14:51 | Opening range 15m | buy | UPRO | 8.17 | — | entry signal |
| 2026-12-02T14:51 | Opening range 15m | buy | TQQQ | 8.17 | — | entry signal |
| 2026-12-02T14:51 | Opening range 15m | buy | TNA | 8.17 | — | entry signal |
| 2026-12-02T14:51 | Opening range 15m | buy | SPY | 8.17 | — | entry signal |
| 2026-12-02T14:51 | Opening range 15m | buy | SOXL | 8.17 | — | entry signal |
| 2026-12-02T14:51 | Opening range 15m | buy | QQQ | 8.17 | — | entry signal |
| 2026-12-02T14:51 | Opening range 15m | buy | LABU | 8.17 | — | entry signal |
| 2026-12-02T14:51 | Opening range 15m | buy | IWM | 8.17 | — | entry signal |
| 2026-12-02T14:51 | Opening range 15m | buy | COIN | 8.17 | — | entry signal |
| 2026-12-02T14:51 | Opening range 15m | buy | AMD | 8.17 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 15:10:05.000099+00:00 -> 2026-12-02 15:20:05.000099+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
