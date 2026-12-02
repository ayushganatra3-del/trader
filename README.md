# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T13:10:05.000107+00:00 · 81613 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.66 (-24.34%)

Closed trades 269, win rate 36.1%, fees £7.23, max drawdown -26.28%.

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

Today: 10350 decisions in 2070 calls, $0.1446 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T13:10 | 0 / 4 / 1 | cash |  |
| Breezy | 2026-12-02T13:10 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-02T13:10 | 2 / 3 / 0 | ETH-USD 55% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.69 | 15.69 | 0 | — | 15.22 | 5.05 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.45 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.52 | 4.52 | 0 | — | 6.07 | 1.68 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.01 | 2.01 | 70 | 45.7 | 9.31 | 1.48 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.70 | -0.30 | 251 | 32.3 | 3.56 | 1.21 | -5.59 | 225 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.82 | -1.18 | 0 | — | -0.71 | -0.01 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 97.75 | -2.25 | 265 | 34.0 | 4.58 | 1.51 | -4.98 | 181 |
| 11 | Hold SPY | benchmark | 97.67 | -2.33 | 0 | — | -3.05 | -0.68 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.02 | -2.98 | 26 | 19.2 | -1.94 | -1.34 | -6.24 | 25 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.94 | -3.17 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 181 | 33.1 | -1.74 | -1.89 | -4.00 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.11 | -6.89 | 0 | — | -8.26 | -1.66 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.43 | -8.57 | 28 | 39.3 | -43.34 | -1.69 | -67.33 | 22 |
| 18 | Opening range 30m | breakout | 90.51 | -9.49 | 525 | 36.4 | -2.30 | -0.59 | -12.40 | 545 |
| 19 | Trend pullback · 1h | trend | 89.28 | -10.72 | 124 | 23.4 | -5.69 | -4.26 | -6.82 | 20 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.39 | -11.18 | 22 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.62 | -3.22 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.67 | -16.33 | 21 | 19.0 | -15.36 | -3.45 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.54 | -0.73 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -16.12 | -3.13 | -20.11 | 148 |
| 25 | Opening range 15m | breakout | 81.70 | -18.30 | 668 | 33.4 | -12.56 | -3.27 | -21.36 | 677 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -14.95 | -5.51 | -16.06 | 62 |
| 27 | Volume breakout · 1h | breakout | 79.01 | -20.99 | 200 | 34.0 | -17.48 | -7.30 | -20.24 | 59 |
| 28 | Parabolic SAR · 1h | trend | 78.98 | -21.02 | 231 | 28.6 | -25.05 | -5.80 | -28.40 | 184 |
| 29 | Agent (aggressive) | meta | 77.76 | -22.24 | 124 | 34.7 | -10.92 | -2.85 | -13.76 | 87 |
| 30 | Agent | meta | 75.66 | -24.34 | 269 | 36.1 | -24.88 | -5.42 | -26.59 | 197 |
| 31 | Max aggression: 1-day momentum | meta | 75.39 | -24.61 | 36 | 30.6 | -50.59 | -2.91 | -63.62 | 36 |
| 32 | Keltner breakout · 1h | breakout | 75.35 | -24.65 | 149 | 23.5 | -22.88 | -5.65 | -25.40 | 147 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 74.87 | -25.13 | 3 | 0.0 | -17.58 | -1.90 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 74.78 | -25.22 | 277 | 19.9 | -33.55 | -5.86 | -37.98 | 288 |
| 35 | Connors RSI(2) · 1h | reversion | 74.42 | -25.58 | 262 | 38.9 | -16.32 | -7.26 | -16.49 | 65 |
| 36 | Donchian 55/20 · 1h | breakout | 74.33 | -25.67 | 99 | 12.1 | -26.77 | -6.93 | -28.12 | 78 |
| 37 | Ichimoku · 1h | trend | 73.26 | -26.74 | 126 | 15.1 | -25.16 | -6.10 | -27.18 | 98 |
| 38 | Daily: Momentum burst | daily | 72.83 | -27.17 | 31 | 16.1 | -30.56 | -4.08 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 70.84 | -29.16 | 227 | 18.5 | -34.64 | -6.13 | -40.49 | 214 |
| 40 | Hold BTC | benchmark | 69.61 | -30.39 | 3 | 0.0 | -28.79 | -5.07 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.10 | -30.90 | 225 | 23.1 | -29.48 | -7.64 | -31.57 | 200 |
| 42 | MACD zero-line · 1h | trend | 67.68 | -32.33 | 206 | 16.5 | -28.89 | -7.07 | -33.32 | 192 |
| 43 | OBV trend · 1h | momentum | 66.69 | -33.31 | 347 | 19.0 | -36.27 | -8.92 | -38.12 | 213 |
| 44 | Stochastic reversion · 1h | reversion | 66.45 | -33.55 | 437 | 40.3 | -34.13 | -3.56 | -42.28 | 417 |
| 45 | RSI momentum · 1h | momentum | 65.93 | -34.07 | 212 | 15.6 | -36.78 | -7.52 | -39.55 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 64.94 | -35.06 | 193 | 16.6 | -34.43 | -7.13 | -39.79 | 196 |
| 47 | EMA 20/50 cross · 1h | trend | 64.44 | -35.56 | 140 | 9.3 | -33.79 | -9.31 | -35.52 | 123 |
| 48 | Triple EMA stack · 1h | trend | 64.15 | -35.85 | 186 | 14.5 | -35.94 | -8.81 | -37.62 | 155 |
| 49 | ROC + volume · 1h | momentum | 64.01 | -35.99 | 486 | 26.3 | -34.74 | -6.32 | -38.26 | 331 |
| 50 | Heikin-Ashi · 1h | trend | 63.23 | -36.77 | 599 | 23.5 | -41.04 | -7.46 | -45.52 | 618 |
| 51 | MFI reversion · 1h | reversion | 63.14 | -36.87 | 575 | 32.7 | -34.39 | -4.90 | -39.25 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 61.50 | -38.50 | 326 | 12.6 | -38.70 | -7.77 | -44.20 | 299 |
| 53 | MACD cross · 1h | trend | 60.85 | -39.15 | 515 | 21.0 | -48.48 | -8.47 | -54.03 | 493 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -27.47 | -3.75 | -31.18 | 275 |
| 55 | CCI reversion · 1h | reversion | 55.14 | -44.86 | 493 | 40.0 | -46.64 | -7.16 | -52.67 | 492 |
| 56 | VWAP momentum · 1h | momentum | 53.46 | -46.54 | 1173 | 22.8 | -55.20 | -10.91 | -57.18 | 1162 |
| 57 | Bollinger reversion · 1h | reversion | 52.54 | -47.46 | 423 | 36.9 | -39.23 | -4.68 | -44.87 | 433 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.33 | -9.06 | -57.37 | 690 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.81 | -8.76 | -58.95 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -40.08 | -98.89 | 5277 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.64 | -29.69 | -81.89 | 1352 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.23 | -40.08 | -93.24 | 2349 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.24 | -28.33 | -89.33 | 1824 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.23 | -30.36 | -89.24 | 2185 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.77 | -24.03 | -86.91 | 1878 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -44.03 | -97.90 | 3312 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.20 | -42.88 | -96.20 | 3321 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.52 | -32.27 | -92.54 | 2106 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.82 | -29.53 | -80.20 | 1527 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -55.83 | -99.69 | 6126 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.77 | -31.61 | -91.92 | 2434 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.83 | -33.61 | -93.83 | 3081 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.62 | -99.78 | 5936 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.53 | -40.15 | -92.53 | 2167 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.21 | -17.89 | -48.82 | 650 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.41 | -21.28 | -76.75 | 1600 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.02 | -45.49 | -97.03 | 3183 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.06 | -55.79 | -99.06 | 5005 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.75 | -21.56 | -68.02 | 1198 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.89 | -38.73 | -93.96 | 2624 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.22 | -5.33 | -51.40 | 277 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.02 | -28.07 | -82.09 | 1624 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -64.49 | -99.71 | 6328 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.46 | -30.45 | -91.50 | 2429 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.17 | -19.94 | -83.35 | 1943 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.78 | -32.74 | -91.79 | 2109 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.03 | -44.84 | -98.05 | 3941 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.21 | -41.66 | -89.25 | 2145 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.90 | -28.06 | -66.92 | 772 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -70.02 | -23.17 | -70.12 | 1150 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.45 | -19.15 | -84.54 | 1803 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.99 | -48.98 | -98.01 | 4307 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -86.26 | -99.92 | 8136 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.85 | -6.02 | -52.48 | 297 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T12:00 | OBV trend · 1h | buy | ETH-USD | 3.93 | — | entry signal |
| 2026-12-02T12:00 | VWAP momentum · 1h | buy | ETH-USD | 2.73 | — | entry signal |
| 2026-12-02T12:00 | MACD cross · 1h | buy | ETH-USD | 1.56 | — | entry signal |
| 2026-12-02T11:00 | OBV trend · 1h | sell | ETH-USD | 3.91 | -0.02 | exit signal |
| 2026-12-02T11:00 | MACD cross · 1h | sell | DOGE-USD | 1.56 | -0.02 | exit signal |
| 2026-12-02T10:40 | OBV trend · 1h | buy | ETH-USD | 3.93 | — | entry |
| 2026-12-02T10:40 | OBV trend · 1h | sell | XRP-USD | 5.27 | -0.09 | stop-loss |
| 2026-12-02T10:40 | EMA 20/50 cross · 1h | sell | XRP-USD | 3.53 | -0.05 | stop-loss |
| 2026-12-02T10:00 | Donchian 20/10 · 1h | sell | XRP-USD | 3.49 | -0.05 | exit signal |
| 2026-12-02T10:00 | VWAP momentum · 1h | sell | DOGE-USD | 2.73 | -0.01 | exit signal |
| 2026-12-02T10:00 | Trend pullback · 1h | sell | SOL-USD | 22.16 | -0.27 | exit signal |
| 2026-12-02T10:00 | Ichimoku · 1h | sell | DOGE-USD | 14.51 | -0.18 | exit signal |
| 2026-12-02T09:00 | Bollinger reversion · 1h | buy | XRP-USD | 2.67 | — | rebalance up |
| 2026-12-02T09:00 | Bollinger reversion · 1h | buy | SOL-USD | 5.28 | — | rebalance up |
| 2026-12-02T09:00 | Bollinger reversion · 1h | buy | BTC-USD | 2.65 | — | rebalance up |
| 2026-12-02T09:00 | Bollinger reversion · 1h | sell | ETH-USD | 10.61 | 0.03 | exit signal |
| 2026-12-02T08:00 | OBV trend · 1h | buy | SOL-USD | 3.94 | — | entry signal |
| 2026-12-02T08:00 | Trend pullback · 1h | buy | SOL-USD | 22.43 | — | entry signal |
| 2026-12-02T08:00 | Ichimoku · 1h | buy | DOGE-USD | 14.70 | — | entry signal |
| 2026-12-02T07:00 | MACD cross · 1h | buy | DOGE-USD | 1.58 | — | entry signal |
| 2026-12-02T06:00 | CCI reversion · 1h | buy | XRP-USD | 3.01 | — | entry |
| 2026-12-02T06:00 | CCI reversion · 1h | buy | SOL-USD | 4.89 | — | rebalance up |
| 2026-12-02T06:00 | CCI reversion · 1h | sell | DOGE-USD | 7.90 | 0.02 | exit signal |
| 2026-12-02T06:00 | Parabolic SAR · 1h | buy | DOGE-USD | 2.70 | — | entry signal |
| 2026-12-02T06:00 | Triple EMA stack · 1h | buy | DOGE-USD | 5.84 | — | entry signal |
| 2026-12-02T06:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 2.93 | — | entry signal |
| 2026-12-02T05:00 | MFI reversion · 1h | buy | ETH-USD | 14.38 | — | entry signal |
| 2026-12-02T05:00 | CCI reversion · 1h | buy | SOL-USD | 4.35 | — | entry signal |
| 2026-12-02T05:00 | CCI reversion · 1h | buy | ETH-USD | 7.91 | — | entry signal |
| 2026-12-02T05:00 | CCI reversion · 1h | buy | BTC-USD | 7.91 | — | entry signal |
| 2026-12-02T05:00 | CCI reversion · 1h | sell | DOGE-USD | 5.95 | 0.00 | rebalance down |
| 2026-12-02T05:00 | Connors RSI(2) · 1h | sell | XRP-USD | 18.60 | -0.09 | exit signal |
| 2026-12-02T05:00 | Trend pullback · 1h | buy | DOGE-USD | 22.42 | — | entry signal |
| 2026-12-02T04:00 | Connors RSI(2) · 1h | sell | SOL-USD | 18.57 | -0.13 | exit signal |
| 2026-12-02T04:00 | Connors RSI(2) · 1h | sell | ETH-USD | 18.50 | -0.34 | exit signal |
| 2026-12-02T03:00 | CCI reversion · 1h | buy | DOGE-USD | 13.84 | — | entry signal |
| 2026-12-02T03:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 14.95 | -0.02 | exit signal |
| 2026-12-02T03:00 | VWAP momentum · 1h | buy | DOGE-USD | 2.74 | — | entry signal |
| 2026-12-02T02:00 | RSI momentum · 1h | sell | XRP-USD | 3.63 | -0.04 | exit signal |
| 2026-12-02T02:00 | Triple EMA stack · 1h | sell | XRP-USD | 4.48 | -0.04 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 13:10:05.000107+00:00 -> 2026-12-02 13:20:05.000107+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
