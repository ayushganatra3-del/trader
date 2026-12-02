# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T06:44:05.000149+00:00 · 81284 ticks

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

Today: 5415 decisions in 1083 calls, $0.0757 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T06:44 | 1 / 4 / 0 | cash |  |
| Breezy | 2026-12-02T06:44 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-02T06:44 | 2 / 3 / 0 | ETH-USD 53% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.82 | 15.82 | 0 | — | 15.22 | 5.05 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.45 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.64 | 4.64 | 0 | — | 6.07 | 1.68 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.12 | 2.12 | 70 | 45.7 | 9.31 | 1.48 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 99.70 | -0.30 | 251 | 32.3 | 3.55 | 1.21 | -5.59 | 225 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.93 | -1.07 | 0 | — | -0.71 | -0.01 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 97.79 | -2.21 | 265 | 34.0 | 4.58 | 1.51 | -4.98 | 181 |
| 11 | Hold SPY | benchmark | 97.78 | -2.22 | 0 | — | -3.05 | -0.68 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.09 | -2.91 | 26 | 19.2 | -2.04 | -1.40 | -6.65 | 26 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.94 | -3.17 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 181 | 33.1 | -1.74 | -1.89 | -4.00 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.22 | -6.79 | 0 | — | -8.26 | -1.66 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 91.53 | -8.47 | 28 | 39.3 | -43.34 | -1.69 | -67.33 | 22 |
| 18 | Opening range 30m | breakout | 90.51 | -9.49 | 525 | 36.4 | -2.30 | -0.59 | -12.40 | 545 |
| 19 | Trend pullback · 1h | trend | 89.68 | -10.32 | 123 | 23.6 | -5.30 | -3.98 | -6.82 | 19 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.39 | -11.18 | 22 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.62 | -3.22 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.71 | -16.29 | 21 | 19.0 | -15.36 | -3.45 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -12.54 | -0.73 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -16.12 | -3.13 | -20.11 | 148 |
| 25 | Opening range 15m | breakout | 81.70 | -18.30 | 668 | 33.4 | -12.56 | -3.27 | -21.36 | 677 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.34 | -5.67 | -16.19 | 65 |
| 27 | Volume breakout · 1h | breakout | 79.08 | -20.92 | 200 | 34.0 | -17.82 | -7.46 | -20.24 | 60 |
| 28 | Parabolic SAR · 1h | trend | 79.08 | -20.92 | 231 | 28.6 | -24.85 | -5.74 | -28.40 | 181 |
| 29 | Agent (aggressive) | meta | 77.76 | -22.24 | 124 | 34.7 | -10.92 | -2.85 | -13.76 | 87 |
| 30 | Agent | meta | 75.66 | -24.34 | 269 | 36.1 | -24.81 | -5.41 | -26.47 | 201 |
| 31 | Max aggression: 1-day momentum | meta | 75.48 | -24.52 | 36 | 30.6 | -50.59 | -2.91 | -63.62 | 36 |
| 32 | Keltner breakout · 1h | breakout | 75.43 | -24.57 | 149 | 23.5 | -23.06 | -5.70 | -25.93 | 151 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 74.95 | -25.05 | 3 | 0.0 | -17.58 | -1.90 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 74.87 | -25.14 | 277 | 19.9 | -33.29 | -5.80 | -37.98 | 285 |
| 35 | Donchian 55/20 · 1h | breakout | 74.45 | -25.55 | 99 | 12.1 | -26.73 | -6.91 | -28.12 | 78 |
| 36 | Connors RSI(2) · 1h | reversion | 74.42 | -25.58 | 262 | 38.9 | -16.32 | -7.26 | -16.49 | 65 |
| 37 | Ichimoku · 1h | trend | 73.48 | -26.52 | 125 | 15.2 | -24.97 | -6.04 | -27.18 | 97 |
| 38 | Daily: Momentum burst | daily | 72.88 | -27.12 | 31 | 16.1 | -30.56 | -4.08 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 70.94 | -29.06 | 227 | 18.5 | -34.60 | -6.12 | -40.49 | 214 |
| 40 | Hold BTC | benchmark | 69.67 | -30.33 | 3 | 0.0 | -28.59 | -5.02 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.16 | -30.84 | 225 | 23.1 | -30.08 | -7.83 | -31.87 | 205 |
| 42 | MACD zero-line · 1h | trend | 67.75 | -32.25 | 206 | 16.5 | -28.89 | -7.07 | -33.32 | 192 |
| 43 | OBV trend · 1h | momentum | 66.91 | -33.09 | 345 | 19.1 | -35.98 | -8.82 | -38.08 | 210 |
| 44 | Stochastic reversion · 1h | reversion | 66.43 | -33.57 | 437 | 40.3 | -34.14 | -3.56 | -42.28 | 417 |
| 45 | RSI momentum · 1h | momentum | 65.99 | -34.01 | 212 | 15.6 | -36.86 | -7.55 | -39.55 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 65.05 | -34.95 | 192 | 16.7 | -35.29 | -7.35 | -40.41 | 201 |
| 47 | EMA 20/50 cross · 1h | trend | 64.54 | -35.46 | 139 | 9.4 | -33.33 | -9.17 | -35.10 | 123 |
| 48 | Triple EMA stack · 1h | trend | 64.23 | -35.77 | 186 | 14.5 | -35.79 | -8.75 | -37.58 | 155 |
| 49 | ROC + volume · 1h | momentum | 64.07 | -35.93 | 486 | 26.3 | -34.46 | -6.29 | -38.12 | 334 |
| 50 | Heikin-Ashi · 1h | trend | 63.30 | -36.70 | 599 | 23.5 | -40.64 | -7.35 | -45.52 | 618 |
| 51 | MFI reversion · 1h | reversion | 63.09 | -36.91 | 575 | 32.7 | -34.52 | -4.93 | -39.25 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 61.58 | -38.41 | 326 | 12.6 | -39.08 | -7.89 | -44.20 | 300 |
| 53 | MACD cross · 1h | trend | 60.95 | -39.05 | 514 | 21.0 | -48.43 | -8.46 | -54.03 | 491 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2106 | 25.9 | -29.24 | -4.03 | -33.45 | 264 |
| 55 | CCI reversion · 1h | reversion | 55.17 | -44.83 | 493 | 40.0 | -46.37 | -7.10 | -52.67 | 493 |
| 56 | VWAP momentum · 1h | momentum | 53.55 | -46.45 | 1172 | 22.8 | -54.60 | -10.69 | -57.18 | 1162 |
| 57 | Bollinger reversion · 1h | reversion | 52.75 | -47.25 | 422 | 36.7 | -39.09 | -4.65 | -44.87 | 433 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.89 | -8.91 | -57.48 | 691 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.82 | -8.76 | -58.95 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -40.12 | -98.90 | 5276 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.69 | -29.64 | -81.92 | 1355 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.19 | -39.59 | -93.19 | 2346 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.32 | -28.48 | -89.35 | 1825 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.18 | -30.28 | -89.30 | 2182 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.71 | -24.06 | -86.86 | 1879 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.92 | -44.07 | -97.92 | 3314 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.19 | -42.55 | -96.19 | 3321 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.55 | -32.72 | -92.56 | 2109 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.90 | -29.51 | -80.47 | 1528 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -55.74 | -99.69 | 6122 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.78 | -32.02 | -91.80 | 2433 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.87 | -33.26 | -93.88 | 3085 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -60.28 | -99.79 | 5941 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.60 | -40.15 | -92.60 | 2168 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.37 | -18.01 | -48.92 | 652 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.07 | -21.00 | -76.22 | 1598 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.05 | -45.60 | -97.06 | 3184 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.05 | -54.78 | -99.05 | 5003 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.53 | -21.38 | -68.02 | 1194 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.83 | -38.42 | -93.87 | 2616 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.22 | -5.33 | -51.40 | 277 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.89 | -27.84 | -82.04 | 1620 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -64.51 | -99.71 | 6333 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.48 | -30.55 | -91.48 | 2434 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.11 | -19.87 | -83.31 | 1945 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.62 | -32.41 | -91.64 | 2109 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.02 | -44.53 | -98.03 | 3943 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.21 | -42.20 | -89.21 | 2148 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.29 | -26.92 | -66.29 | 767 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.66 | -22.90 | -69.87 | 1149 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.40 | -19.09 | -84.50 | 1804 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.97 | -48.15 | -97.97 | 4304 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -86.77 | -99.93 | 8148 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.99 | -6.04 | -52.97 | 302 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-02T01:00 | Triple EMA stack · 1h | sell | SOL-USD | 5.73 | -0.07 | exit signal |
| 2026-12-02T01:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 1.10 | -0.00 | exit signal |
| 2026-12-02T00:25 | Connors RSI(2) · 1h | buy | SOL-USD | 3.73 | — | rebalance up |
| 2026-12-02T00:00 | Bollinger reversion · 1h | buy | XRP-USD | 13.23 | — | entry signal |
| 2026-12-02T00:00 | Trend pullback · 1h | sell | XRP-USD | 22.36 | -0.33 | exit signal |
| 2026-12-02T00:00 | Ichimoku · 1h | sell | XRP-USD | 10.44 | -0.08 | exit signal |
| 2026-12-02T00:00 | Ichimoku · 1h | sell | SOL-USD | 10.38 | 0.03 | exit signal |
| 2026-12-02T00:00 | Triple EMA stack · 1h | sell | BTC-USD | 5.68 | -0.12 | exit signal |
| 2026-12-02T00:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 2.80 | — | entry |
| 2026-12-02T00:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 2.95 | -0.06 | exit signal |
| 2026-12-01T23:25 | Connors RSI(2) · 1h | buy | XRP-USD | 10.92 | — | rebalance up |
| 2026-12-01T23:25 | Connors RSI(2) · 1h | sell | BTC-USD | 18.45 | -0.37 | stop-loss |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 06:44:05.000149+00:00 -> 2026-12-02 06:54:05.000149+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
