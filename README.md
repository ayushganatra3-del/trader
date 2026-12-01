# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T14:50:05.000138+00:00 · 80450 ticks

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

Today: 12960 decisions in 2289 calls, $0.1768 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T14:50 | 5 / 19 / 6 | AMD 19%, SOXL 15% |  |
| Breezy | 2026-12-01T14:50 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-01T14:50 | 6 / 22 / 2 | MSTR 68% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.97 | 15.97 | 0 | — | 15.06 | 4.98 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.40 | 0.58 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.36 | 4.36 | 0 | — | 3.41 | 0.99 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Copy: Insider buying | copy | 99.76 | -0.24 | 67 | 43.3 | 6.39 | 1.11 | -16.77 | 63 |
| 8 | Gap and go | momentum | 99.51 | -0.49 | 232 | 32.3 | 1.88 | 0.68 | -6.92 | 221 |
| 9 | Hold SPY | benchmark | 97.41 | -2.59 | 0 | — | -4.03 | -0.94 | -11.71 | 1 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.37 | -2.63 | 0 | — | -2.10 | -0.31 | -12.24 | 1 |
| 11 | Agent (rotation) | meta | 97.19 | -2.81 | 245 | 30.2 | 4.17 | 1.39 | -4.98 | 167 |
| 12 | Three white soldiers · 1h | momentum | 96.70 | -3.30 | 26 | 19.2 | -2.10 | -1.50 | -6.39 | 25 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 95.21 | -4.79 | 178 | 33.1 | -1.69 | -1.81 | -3.55 | 48 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.06 | -3.20 | -7.38 | 1 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.73 | -7.28 | 0 | — | -9.13 | -1.86 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.89 | -9.11 | 120 | 24.2 | -3.07 | -2.53 | -6.01 | 17 |
| 18 | Opening range 30m | breakout | 89.62 | -10.38 | 514 | 35.2 | -3.08 | -0.83 | -12.40 | 529 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.35 | -11.13 | 21 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.96 | -3.26 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum | meta | 86.94 | -13.06 | 28 | 39.3 | -46.08 | -1.98 | -67.33 | 22 |
| 22 | Daily: Bullish score | daily | 83.31 | -16.69 | 21 | 19.0 | -15.76 | -3.52 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.17 | -0.88 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.72 | -20.49 | 150 |
| 25 | Squeeze breakout · 1h | breakout | 81.41 | -18.59 | 88 | 18.2 | -15.78 | -5.90 | -17.33 | 69 |
| 26 | Opening range 15m | breakout | 81.26 | -18.74 | 642 | 33.2 | -13.34 | -3.52 | -21.36 | 667 |
| 27 | Parabolic SAR · 1h | trend | 78.35 | -21.65 | 226 | 27.9 | -25.09 | -5.90 | -28.08 | 179 |
| 28 | Volume breakout · 1h | breakout | 77.99 | -22.01 | 186 | 30.6 | -18.23 | -7.75 | -20.16 | 61 |
| 29 | Max aggression: 1-day momentum | meta | 76.72 | -23.28 | 36 | 30.6 | -49.68 | -2.79 | -63.62 | 36 |
| 30 | Agent (aggressive) | meta | 75.61 | -24.39 | 120 | 33.3 | -13.52 | -3.82 | -14.14 | 84 |
| 31 | Connors RSI(2) · 1h | reversion | 75.48 | -24.52 | 256 | 39.5 | -14.56 | -6.42 | -14.91 | 63 |
| 32 | Keltner breakout · 1h | breakout | 75.06 | -24.94 | 147 | 23.8 | -24.48 | -6.01 | -27.11 | 153 |
| 33 | Agent | meta | 74.57 | -25.43 | 264 | 35.2 | -26.04 | -5.81 | -26.62 | 190 |
| 34 | Donchian 55/20 · 1h | breakout | 74.48 | -25.52 | 95 | 12.6 | -26.43 | -6.81 | -28.02 | 76 |
| 35 | Ichimoku · 1h | trend | 74.30 | -25.70 | 121 | 14.9 | -24.92 | -5.96 | -27.23 | 98 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 74.27 | -25.73 | 3 | 0.0 | -18.62 | -2.05 | -33.66 | 1 |
| 37 | ADX DI cross · 1h | trend | 73.61 | -26.39 | 276 | 19.6 | -35.44 | -6.31 | -40.37 | 285 |
| 38 | Daily: Momentum burst | daily | 72.82 | -27.18 | 31 | 16.1 | -30.57 | -4.08 | -35.32 | 26 |
| 39 | Hold BTC | benchmark | 71.19 | -28.81 | 3 | 0.0 | -27.47 | -4.66 | -36.10 | 1 |
| 40 | Supertrend · 1h | trend | 70.44 | -29.56 | 225 | 18.7 | -35.38 | -6.35 | -40.68 | 218 |
| 41 | Bollinger breakout · 1h | breakout | 69.05 | -30.95 | 223 | 23.3 | -30.43 | -7.93 | -32.90 | 206 |
| 42 | Stochastic reversion · 1h | reversion | 67.53 | -32.47 | 435 | 40.5 | -31.13 | -3.15 | -42.43 | 416 |
| 43 | OBV trend · 1h | momentum | 66.70 | -33.30 | 342 | 19.3 | -34.96 | -8.50 | -36.81 | 203 |
| 44 | MACD zero-line · 1h | trend | 66.62 | -33.38 | 206 | 16.5 | -29.62 | -7.38 | -33.60 | 191 |
| 45 | RSI momentum · 1h | momentum | 65.44 | -34.56 | 209 | 15.3 | -36.28 | -7.44 | -38.96 | 189 |
| 46 | Donchian 20/10 · 1h | breakout | 64.59 | -35.41 | 188 | 17.0 | -34.71 | -7.24 | -39.76 | 200 |
| 47 | MFI reversion · 1h | reversion | 64.40 | -35.60 | 574 | 32.6 | -32.47 | -4.34 | -39.07 | 189 |
| 48 | EMA 20/50 cross · 1h | trend | 64.35 | -35.65 | 138 | 9.4 | -33.51 | -9.26 | -35.19 | 117 |
| 49 | Triple EMA stack · 1h | trend | 64.22 | -35.78 | 181 | 14.9 | -35.68 | -8.56 | -37.42 | 144 |
| 50 | ROC + volume · 1h | momentum | 63.74 | -36.26 | 481 | 26.6 | -33.80 | -6.17 | -37.18 | 334 |
| 51 | Heikin-Ashi · 1h | trend | 63.04 | -36.96 | 594 | 23.4 | -42.39 | -7.81 | -45.92 | 616 |
| 52 | EMA 9/21 cross · 1h | trend | 60.84 | -39.16 | 323 | 12.7 | -39.32 | -8.07 | -44.75 | 302 |
| 53 | MACD cross · 1h | trend | 60.51 | -39.49 | 509 | 21.2 | -47.31 | -8.40 | -52.96 | 491 |
| 54 | Agent (ML meta-label) | meta | 56.20 | -43.80 | 2092 | 25.6 | -27.63 | -3.53 | -32.40 | 303 |
| 55 | CCI reversion · 1h | reversion | 56.05 | -43.95 | 489 | 39.7 | -47.46 | -7.01 | -54.43 | 491 |
| 56 | VWAP momentum · 1h | momentum | 53.52 | -46.48 | 1156 | 22.5 | -55.79 | -11.08 | -57.55 | 1152 |
| 57 | Bollinger reversion · 1h | reversion | 53.23 | -46.77 | 421 | 36.6 | -38.55 | -4.55 | -44.97 | 427 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.11 | -8.91 | -57.82 | 676 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.45 | -8.30 | -59.01 | 572 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -39.01 | -98.88 | 5286 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.65 | -27.77 | -82.41 | 1366 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.15 | -38.53 | -93.30 | 2345 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.12 | -27.95 | -89.28 | 1837 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.32 | -30.37 | -89.66 | 2179 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.04 | -24.63 | -87.11 | 1884 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -43.39 | -97.92 | 3318 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.19 | -42.58 | -96.25 | 3300 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.70 | -32.57 | -92.72 | 2097 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.98 | -29.80 | -80.64 | 1519 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -54.98 | -99.68 | 6130 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.92 | -32.51 | -91.92 | 2431 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.07 | -34.40 | -94.07 | 3089 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.37 | -99.78 | 5973 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.56 | -39.16 | -92.68 | 2174 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.29 | -17.86 | -49.49 | 643 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.35 | -21.38 | -76.52 | 1600 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.14 | -46.07 | -97.14 | 3176 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -56.89 | -99.05 | 5015 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.50 | -21.28 | -68.16 | 1200 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.81 | -38.77 | -93.82 | 2618 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.46 | -5.17 | -51.42 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.05 | -28.08 | -82.39 | 1626 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -64.73 | -99.71 | 6350 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.58 | -30.67 | -91.65 | 2452 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.46 | -20.26 | -83.58 | 1952 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.67 | -32.46 | -91.78 | 2121 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -47.09 | -98.11 | 3968 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.13 | -41.61 | -89.14 | 2139 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.56 | -27.53 | -66.60 | 771 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.65 | -22.74 | -70.12 | 1150 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.38 | -19.06 | -84.53 | 1804 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.94 | -48.33 | -97.96 | 4302 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -87.76 | -99.93 | 8124 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -45.80 | -6.27 | -54.35 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T14:50 | Day trade: Stocks in Play ORB | buy | BITX | 23.81 | — | entry |
| 2026-12-01T14:50 | Day trade: ORB 5m · TQQQ/SQQQ | sell | SQQQ | 95.77 | -1.97 | target is flat |
| 2026-12-01T14:50 | Agent (ML meta-label) | sell | SOXL | 14.82 | 1.03 | selected signal exited |
| 2026-12-01T14:50 | Donchian 55/20 · 1h | buy | BTC-USD | 8.16 | — | entry |
| 2026-12-01T14:50 | Supertrend · 1h | buy | DOGE-USD | 1.02 | — | entry |
| 2026-12-01T14:50 | Supertrend · 1h | buy | BTC-USD | 3.06 | — | entry |
| 2026-12-01T14:50 | Supertrend · 1h | sell | MSTR | 3.53 | 0.27 | rebalance down |
| 2026-12-01T14:50 | Opening range 15m | buy | UPRO | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | TQQQ | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | TECL | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | SPY | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | SOXL | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | QQQ | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | PLTR | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | MSTR | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | META | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | GOOGL | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | ETHU | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | BITX | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | AMZN | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Opening range 15m | buy | AMD | 5.81 | — | entry signal |
| 2026-12-01T14:50 | Gap and go | buy | UPRO | 11.06 | — | entry signal |
| 2026-12-01T14:50 | Gap and go | buy | TQQQ | 11.06 | — | entry signal |
| 2026-12-01T14:50 | Gap and go | buy | TECL | 11.06 | — | entry signal |
| 2026-12-01T14:50 | Gap and go | buy | SOXL | 11.06 | — | entry signal |
| 2026-12-01T14:50 | Gap and go | buy | MSTR | 11.06 | — | entry signal |
| 2026-12-01T14:50 | Gap and go | buy | ETHU | 11.06 | — | entry signal |
| 2026-12-01T14:50 | Gap and go | buy | BITX | 11.06 | — | entry signal |
| 2026-12-01T14:50 | Gap and go | buy | AMD | 11.06 | — | entry signal |
| 2026-12-01T14:50 | Gap and go | sell | PLTR | 13.84 | 0.00 | rebalance down |
| 2026-12-01T14:45 | Agent (rotation) | buy | KYMR | 4.05 | — | entry |
| 2026-12-01T14:45 | Agent (rotation) | buy | HOOD | 4.05 | — | entry |
| 2026-12-01T14:45 | Agent (rotation) | buy | ET | 4.05 | — | entry |
| 2026-12-01T14:45 | Day trade: Stocks in Play ORB | sell | COIN | 23.87 | 0.10 | target is flat |
| 2026-12-01T14:45 | Agent (ML meta-label) | buy | UPRO | 13.96 | — | entry |
| 2026-12-01T14:45 | Donchian 55/20 · 1h | sell | BTC-USD | 8.16 | -0.06 | target is flat |
| 2026-12-01T14:45 | Gap and go | buy | PLTR | 24.89 | — | entry signal |
| 2026-12-01T14:40 | Day trade: Stocks in Play ORB | buy | COIN | 23.76 | — | entry |
| 2026-12-01T14:40 | Day trade: Stocks in Play ORB | buy | AMZN | 23.76 | — | entry |
| 2026-12-01T14:40 | Agent (ML meta-label) | sell | UPRO | 13.86 | -0.06 | selected signal exited |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 14:50:05.000138+00:00 -> 2026-12-01 15:00:05.000138+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
