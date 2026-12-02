# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T13:40:05.000117+00:00 · 81641 ticks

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

Today: 10770 decisions in 2154 calls, $0.1505 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T13:40 | 1 / 2 / 2 | cash |  |
| Breezy | 2026-12-02T13:40 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-02T13:40 | 0 / 4 / 1 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.07 | +1.46% | 10 |
| Stochastic reversion | LABU | 2.98 | +12.75% | 7 |
| CCI reversion | TNA | 2.86 | +6.36% | 10 |
| Triple EMA stack | LABU | 2.79 | +10.65% | 8 |
| OBV trend | QQQ | 2.75 | +2.45% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.64 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.73 | 15.73 | 0 | — | 15.22 | 5.05 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.45 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.55 | 4.55 | 0 | — | 6.07 | 1.68 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.04 | 2.04 | 70 | 45.7 | 9.31 | 1.48 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.70 | -0.30 | 251 | 32.3 | 3.55 | 1.21 | -5.59 | 225 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.85 | -1.15 | 0 | — | -0.71 | -0.01 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 97.76 | -2.24 | 265 | 34.0 | 4.58 | 1.51 | -4.98 | 181 |
| 11 | Hold SPY | benchmark | 97.70 | -2.30 | 0 | — | -3.05 | -0.68 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.04 | -2.96 | 26 | 19.2 | -1.95 | -1.34 | -6.24 | 25 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.94 | -3.17 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 181 | 33.1 | -1.74 | -1.89 | -4.00 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.14 | -6.86 | 0 | — | -8.26 | -1.66 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.45 | -8.55 | 28 | 39.3 | -39.21 | -1.41 | -67.33 | 21 |
| 18 | Opening range 30m | breakout | 90.51 | -9.49 | 525 | 36.4 | -2.30 | -0.59 | -12.40 | 545 |
| 19 | Trend pullback · 1h | trend | 89.35 | -10.65 | 124 | 23.4 | -5.61 | -4.21 | -6.82 | 20 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.39 | -11.18 | 22 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.62 | -3.22 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.68 | -16.32 | 21 | 19.0 | -15.36 | -3.45 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.54 | -0.73 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -16.12 | -3.13 | -20.11 | 148 |
| 25 | Opening range 15m | breakout | 81.70 | -18.30 | 668 | 33.4 | -12.56 | -3.27 | -21.36 | 677 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -14.90 | -5.48 | -16.01 | 62 |
| 27 | Volume breakout · 1h | breakout | 79.03 | -20.97 | 200 | 34.0 | -17.48 | -7.30 | -20.24 | 59 |
| 28 | Parabolic SAR · 1h | trend | 79.01 | -20.99 | 231 | 28.6 | -25.02 | -5.79 | -28.40 | 184 |
| 29 | Agent (aggressive) | meta | 77.76 | -22.24 | 124 | 34.7 | -10.92 | -2.85 | -13.76 | 87 |
| 30 | Agent | meta | 75.66 | -24.34 | 269 | 36.1 | -24.81 | -5.41 | -26.47 | 201 |
| 31 | Max aggression: 1-day momentum | meta | 75.42 | -24.58 | 36 | 30.6 | -49.59 | -2.81 | -63.62 | 35 |
| 32 | Keltner breakout · 1h | breakout | 75.37 | -24.63 | 149 | 23.5 | -22.68 | -5.59 | -25.35 | 147 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 74.89 | -25.11 | 3 | 0.0 | -17.58 | -1.90 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 74.80 | -25.20 | 277 | 19.9 | -33.55 | -5.86 | -37.98 | 288 |
| 35 | Connors RSI(2) · 1h | reversion | 74.42 | -25.58 | 262 | 38.9 | -16.32 | -7.26 | -16.49 | 65 |
| 36 | Donchian 55/20 · 1h | breakout | 74.40 | -25.60 | 99 | 12.1 | -26.73 | -6.91 | -28.12 | 78 |
| 37 | Ichimoku · 1h | trend | 73.27 | -26.73 | 126 | 15.1 | -25.16 | -6.10 | -27.18 | 98 |
| 38 | Daily: Momentum burst | daily | 72.84 | -27.16 | 31 | 16.1 | -30.56 | -4.08 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 70.87 | -29.13 | 227 | 18.5 | -34.62 | -6.13 | -40.49 | 214 |
| 40 | Hold BTC | benchmark | 69.61 | -30.39 | 3 | 0.0 | -29.02 | -5.13 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.11 | -30.89 | 225 | 23.1 | -29.44 | -7.62 | -31.52 | 200 |
| 42 | MACD zero-line · 1h | trend | 67.70 | -32.30 | 206 | 16.5 | -28.89 | -7.07 | -33.32 | 192 |
| 43 | OBV trend · 1h | momentum | 66.72 | -33.28 | 347 | 19.0 | -36.17 | -8.89 | -38.10 | 213 |
| 44 | Stochastic reversion · 1h | reversion | 66.44 | -33.56 | 437 | 40.3 | -34.13 | -3.56 | -42.28 | 417 |
| 45 | RSI momentum · 1h | momentum | 65.94 | -34.05 | 212 | 15.6 | -36.78 | -7.52 | -39.55 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 64.97 | -35.03 | 193 | 16.6 | -34.41 | -7.13 | -39.79 | 196 |
| 47 | EMA 20/50 cross · 1h | trend | 64.46 | -35.54 | 140 | 9.3 | -33.78 | -9.31 | -35.52 | 123 |
| 48 | Triple EMA stack · 1h | trend | 64.18 | -35.82 | 186 | 14.5 | -35.92 | -8.80 | -37.62 | 155 |
| 49 | ROC + volume · 1h | momentum | 64.03 | -35.97 | 486 | 26.3 | -34.67 | -6.32 | -38.10 | 332 |
| 50 | Heikin-Ashi · 1h | trend | 63.25 | -36.75 | 599 | 23.5 | -41.04 | -7.46 | -45.52 | 618 |
| 51 | MFI reversion · 1h | reversion | 63.12 | -36.88 | 575 | 32.7 | -34.42 | -4.91 | -39.25 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 61.53 | -38.47 | 326 | 12.6 | -38.69 | -7.77 | -44.20 | 299 |
| 53 | MACD cross · 1h | trend | 60.87 | -39.13 | 515 | 21.0 | -48.49 | -8.48 | -54.03 | 493 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -27.61 | -3.69 | -31.72 | 277 |
| 55 | CCI reversion · 1h | reversion | 55.16 | -44.84 | 493 | 40.0 | -46.64 | -7.16 | -52.67 | 492 |
| 56 | VWAP momentum · 1h | momentum | 53.47 | -46.53 | 1173 | 22.8 | -55.24 | -10.92 | -57.22 | 1162 |
| 57 | Bollinger reversion · 1h | reversion | 52.59 | -47.41 | 423 | 36.9 | -39.20 | -4.67 | -44.87 | 433 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.91 | -8.92 | -57.37 | 691 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.81 | -8.75 | -58.95 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -39.81 | -98.88 | 5273 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.58 | -29.47 | -81.91 | 1351 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.22 | -39.90 | -93.24 | 2351 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.20 | -28.20 | -89.33 | 1822 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.24 | -30.33 | -89.25 | 2186 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.77 | -24.04 | -86.91 | 1877 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -43.47 | -97.88 | 3307 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.20 | -43.01 | -96.20 | 3325 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.49 | -32.20 | -92.51 | 2104 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.61 | -28.97 | -80.01 | 1524 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -55.24 | -99.69 | 6117 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.79 | -31.72 | -91.93 | 2435 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.83 | -33.63 | -93.83 | 3081 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.06 | -99.78 | 5933 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.48 | -39.72 | -92.52 | 2164 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.26 | -17.93 | -48.82 | 651 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.27 | -21.05 | -76.62 | 1599 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.01 | -45.33 | -97.01 | 3180 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.06 | -56.00 | -99.06 | 5009 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.80 | -21.61 | -68.04 | 1200 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.90 | -38.76 | -93.97 | 2625 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.22 | -5.33 | -51.40 | 277 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.01 | -28.05 | -82.09 | 1623 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -64.55 | -99.71 | 6329 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.46 | -30.45 | -91.50 | 2429 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.17 | -19.94 | -83.35 | 1943 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.65 | -32.62 | -91.66 | 2108 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.03 | -44.68 | -98.05 | 3938 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.13 | -41.25 | -89.19 | 2146 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.59 | -27.37 | -66.61 | 772 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -70.05 | -23.19 | -70.12 | 1150 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.42 | -19.11 | -84.51 | 1803 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.99 | -48.95 | -98.01 | 4307 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -86.56 | -99.93 | 8142 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.84 | -6.01 | -52.48 | 297 |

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

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 13:40:05.000117+00:00 -> 2026-12-02 13:50:05.000117+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
