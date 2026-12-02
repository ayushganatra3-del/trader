# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T10:10:05.000139+00:00 · 81462 ticks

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

Today: 8085 decisions in 1617 calls, $0.1129 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T10:10 | 0 / 2 / 3 | cash |  |
| Breezy | 2026-12-02T10:10 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-02T10:10 | 0 / 5 / 0 | cash |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.80 | 15.80 | 0 | — | 15.22 | 5.05 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.45 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.61 | 4.62 | 0 | — | 6.07 | 1.68 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.10 | 2.10 | 70 | 45.7 | 9.31 | 1.48 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.70 | -0.30 | 251 | 32.3 | 3.56 | 1.21 | -5.59 | 225 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.91 | -1.09 | 0 | — | -0.71 | -0.01 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 97.78 | -2.22 | 265 | 34.0 | 4.58 | 1.51 | -4.98 | 181 |
| 11 | Hold SPY | benchmark | 97.76 | -2.24 | 0 | — | -3.05 | -0.68 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.08 | -2.92 | 26 | 19.2 | -1.94 | -1.34 | -6.24 | 25 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.94 | -3.17 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 181 | 33.1 | -1.74 | -1.89 | -4.00 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.20 | -6.80 | 0 | — | -8.26 | -1.66 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.51 | -8.49 | 28 | 39.3 | -43.34 | -1.69 | -67.33 | 22 |
| 18 | Opening range 30m | breakout | 90.51 | -9.49 | 525 | 36.4 | -2.30 | -0.59 | -12.40 | 545 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.39 | -11.18 | 22 |
| 20 | Trend pullback · 1h | trend | 89.22 | -10.78 | 124 | 23.4 | -5.77 | -4.31 | -6.82 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.62 | -3.22 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.70 | -16.30 | 21 | 19.0 | -15.36 | -3.45 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.54 | -0.73 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -16.12 | -3.13 | -20.11 | 148 |
| 25 | Opening range 15m | breakout | 81.70 | -18.30 | 668 | 33.4 | -12.56 | -3.27 | -21.36 | 677 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.48 | -5.72 | -16.06 | 63 |
| 27 | Volume breakout · 1h | breakout | 79.07 | -20.93 | 200 | 34.0 | -17.48 | -7.30 | -20.24 | 59 |
| 28 | Parabolic SAR · 1h | trend | 79.04 | -20.96 | 231 | 28.6 | -25.08 | -5.81 | -28.40 | 184 |
| 29 | Agent (aggressive) | meta | 77.76 | -22.24 | 124 | 34.7 | -10.92 | -2.85 | -13.76 | 87 |
| 30 | Agent | meta | 75.66 | -24.34 | 269 | 36.1 | -24.88 | -5.42 | -26.59 | 197 |
| 31 | Max aggression: 1-day momentum | meta | 75.46 | -24.54 | 36 | 30.6 | -50.59 | -2.91 | -63.62 | 36 |
| 32 | Keltner breakout · 1h | breakout | 75.41 | -24.59 | 149 | 23.5 | -22.88 | -5.65 | -25.40 | 147 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 74.94 | -25.06 | 3 | 0.0 | -17.58 | -1.90 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 74.85 | -25.15 | 277 | 19.9 | -33.46 | -5.83 | -37.98 | 287 |
| 35 | Connors RSI(2) · 1h | reversion | 74.42 | -25.58 | 262 | 38.9 | -16.32 | -7.26 | -16.49 | 65 |
| 36 | Donchian 55/20 · 1h | breakout | 74.38 | -25.62 | 99 | 12.1 | -26.78 | -6.93 | -28.12 | 78 |
| 37 | Ichimoku · 1h | trend | 73.29 | -26.71 | 126 | 15.1 | -25.16 | -6.10 | -27.18 | 98 |
| 38 | Daily: Momentum burst | daily | 72.87 | -27.13 | 31 | 16.1 | -30.56 | -4.08 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 70.91 | -29.09 | 227 | 18.5 | -34.64 | -6.13 | -40.49 | 214 |
| 40 | Hold BTC | benchmark | 69.37 | -30.63 | 3 | 0.0 | -29.17 | -5.16 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.15 | -30.85 | 225 | 23.1 | -30.43 | -7.93 | -32.05 | 203 |
| 42 | MACD zero-line · 1h | trend | 67.74 | -32.26 | 206 | 16.5 | -28.89 | -7.07 | -33.32 | 192 |
| 43 | OBV trend · 1h | momentum | 66.80 | -33.20 | 345 | 19.1 | -36.23 | -8.91 | -38.12 | 212 |
| 44 | Stochastic reversion · 1h | reversion | 66.38 | -33.62 | 437 | 40.3 | -34.23 | -3.58 | -42.28 | 417 |
| 45 | RSI momentum · 1h | momentum | 65.98 | -34.02 | 212 | 15.6 | -36.78 | -7.52 | -39.55 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 64.98 | -35.02 | 193 | 16.6 | -35.77 | -7.46 | -40.04 | 199 |
| 47 | EMA 20/50 cross · 1h | trend | 64.49 | -35.51 | 139 | 9.4 | -33.77 | -9.31 | -35.51 | 123 |
| 48 | Triple EMA stack · 1h | trend | 64.17 | -35.83 | 186 | 14.5 | -35.94 | -8.81 | -37.62 | 155 |
| 49 | ROC + volume · 1h | momentum | 64.06 | -35.94 | 486 | 26.3 | -34.59 | -6.29 | -38.20 | 331 |
| 50 | Heikin-Ashi · 1h | trend | 63.29 | -36.71 | 599 | 23.5 | -40.69 | -7.36 | -45.52 | 618 |
| 51 | MFI reversion · 1h | reversion | 63.06 | -36.94 | 575 | 32.7 | -34.54 | -4.93 | -39.25 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 61.55 | -38.45 | 326 | 12.6 | -38.71 | -7.78 | -44.20 | 299 |
| 53 | MACD cross · 1h | trend | 60.91 | -39.09 | 514 | 21.0 | -48.46 | -8.47 | -54.03 | 492 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -26.15 | -3.51 | -29.39 | 268 |
| 55 | CCI reversion · 1h | reversion | 55.11 | -44.89 | 493 | 40.0 | -46.73 | -7.18 | -52.67 | 492 |
| 56 | VWAP momentum · 1h | momentum | 53.52 | -46.48 | 1173 | 22.8 | -54.52 | -10.65 | -57.18 | 1162 |
| 57 | Bollinger reversion · 1h | reversion | 52.57 | -47.43 | 423 | 36.9 | -39.26 | -4.68 | -44.87 | 433 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.16 | -9.02 | -57.21 | 684 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.88 | -8.78 | -58.95 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -40.43 | -98.91 | 5287 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.74 | -29.92 | -81.83 | 1354 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.27 | -40.29 | -93.27 | 2351 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.28 | -28.50 | -89.28 | 1824 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.12 | -30.12 | -89.18 | 2180 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.77 | -24.00 | -86.93 | 1878 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -43.96 | -97.89 | 3309 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.23 | -43.26 | -96.23 | 3323 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.53 | -32.26 | -92.54 | 2105 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.87 | -29.64 | -80.25 | 1528 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -56.11 | -99.69 | 6125 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.69 | -31.38 | -91.84 | 2429 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.91 | -33.79 | -93.91 | 3086 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -60.68 | -99.79 | 5941 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.55 | -40.22 | -92.55 | 2166 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.21 | -17.89 | -48.82 | 650 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.43 | -21.38 | -76.68 | 1600 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.07 | -46.13 | -97.07 | 3189 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.06 | -55.67 | -99.06 | 5005 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.68 | -21.50 | -68.02 | 1197 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.84 | -38.44 | -93.91 | 2619 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.22 | -5.33 | -51.40 | 277 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.94 | -27.95 | -82.02 | 1621 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -64.87 | -99.71 | 6329 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.50 | -30.64 | -91.50 | 2433 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.22 | -20.03 | -83.32 | 1945 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.81 | -32.85 | -91.81 | 2111 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.03 | -44.86 | -98.05 | 3945 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.26 | -42.44 | -89.26 | 2146 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.93 | -28.09 | -66.93 | 772 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -70.08 | -23.22 | -70.12 | 1153 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.45 | -19.15 | -84.54 | 1803 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.99 | -48.92 | -98.00 | 4307 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -86.74 | -99.93 | 8139 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.41 | -5.92 | -52.48 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-02T02:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 2.77 | -0.03 | exit signal |
| 2026-12-02T01:01 | Bollinger reversion · 1h | buy | SOL-USD | 2.65 | — | rebalance up |
| 2026-12-02T01:01 | Bollinger reversion · 1h | sell | XRP-USD | 2.65 | -0.01 | rebalance down |
| 2026-12-02T01:00 | Stochastic reversion · 1h | buy | BTC-USD | 5.55 | — | entry signal |
| 2026-12-02T01:00 | Stochastic reversion · 1h | sell | ETH-USD | 5.50 | -0.03 | rebalance down |
| 2026-12-02T01:00 | Bollinger reversion · 1h | buy | SOL-USD | 5.30 | — | entry signal |
| 2026-12-02T01:00 | Bollinger reversion · 1h | buy | ETH-USD | 10.58 | — | entry signal |
| 2026-12-02T01:00 | Bollinger reversion · 1h | buy | BTC-USD | 10.58 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 10:10:05.000139+00:00 -> 2026-12-02 10:20:05.000139+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
