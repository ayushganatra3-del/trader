# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T03:50:05.000127+00:00 · 79884 ticks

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

Today: 2955 decisions in 591 calls, $0.0413 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T03:50 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-01T03:50 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-01T03:50 | 2 / 3 / 0 | ETH-USD 62% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.48 | 15.47 | 0 | — | 14.64 | 4.85 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.56 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.71 | 4.71 | 0 | — | 6.11 | 1.68 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.54 | -0.46 | 232 | 32.3 | 1.91 | 0.68 | -6.92 | 212 |
| 8 | Copy: Insider buying | copy | 98.57 | -1.43 | 67 | 43.3 | 6.30 | 1.29 | -14.79 | 64 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.66 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.29 | -2.71 | 0 | — | -2.10 | -0.31 | -12.24 | 1 |
| 11 | Agent (rotation) | meta | 96.64 | -3.36 | 242 | 29.8 | 4.01 | 1.32 | -4.98 | 162 |
| 12 | Hold SPY | benchmark | 96.59 | -3.41 | 0 | — | -4.69 | -1.13 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 95.93 | -4.07 | 26 | 19.2 | -2.77 | -2.07 | -6.24 | 24 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.80 | -3.05 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.60 | -2.85 | -3.52 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.45 | -7.55 | 0 | — | -9.18 | -1.87 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 91.01 | -8.99 | 119 | 24.4 | -3.07 | -2.53 | -6.01 | 17 |
| 18 | Opening range 30m | breakout | 89.62 | -10.38 | 514 | 35.2 | -4.11 | -1.14 | -12.92 | 539 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.35 | -11.13 | 21 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.27 | -3.11 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.30 | -16.70 | 20 | 20.0 | -17.02 | -3.78 | -19.62 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.72 | -20.49 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 81.84 | -18.16 | 87 | 18.4 | -15.62 | -5.79 | -17.54 | 70 |
| 25 | Opening range 15m | breakout | 81.30 | -18.70 | 642 | 33.2 | -13.99 | -3.70 | -22.07 | 660 |
| 26 | Max aggression: 5-day momentum | meta | 79.08 | -20.92 | 28 | 39.3 | -49.61 | -2.33 | -67.33 | 22 |
| 27 | Parabolic SAR · 1h | trend | 77.29 | -22.71 | 224 | 27.2 | -28.19 | -6.81 | -30.20 | 185 |
| 28 | Volume breakout · 1h | breakout | 77.26 | -22.74 | 185 | 30.8 | -18.72 | -8.07 | -20.16 | 61 |
| 29 | Agent (aggressive) | meta | 75.61 | -24.39 | 120 | 33.3 | -13.52 | -3.82 | -14.14 | 84 |
| 30 | Connors RSI(2) · 1h | reversion | 75.31 | -24.69 | 256 | 39.5 | -14.72 | -6.51 | -14.91 | 62 |
| 31 | Agent | meta | 74.57 | -25.43 | 264 | 35.2 | -26.13 | -5.84 | -26.71 | 192 |
| 32 | Keltner breakout · 1h | breakout | 73.91 | -26.09 | 147 | 23.8 | -23.22 | -5.75 | -25.07 | 144 |
| 33 | Ichimoku · 1h | trend | 73.76 | -26.24 | 121 | 14.9 | -25.77 | -6.25 | -27.71 | 96 |
| 34 | Donchian 55/20 · 1h | breakout | 73.51 | -26.49 | 93 | 12.9 | -26.94 | -7.02 | -28.02 | 74 |
| 35 | Daily: Momentum burst | daily | 72.45 | -27.55 | 31 | 16.1 | -30.89 | -4.14 | -35.32 | 25 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 72.42 | -27.58 | 3 | 0.0 | -20.26 | -2.30 | -33.66 | 1 |
| 37 | ADX DI cross · 1h | trend | 71.63 | -28.37 | 276 | 19.6 | -36.43 | -6.73 | -38.84 | 286 |
| 38 | Max aggression: 1-day momentum | meta | 71.41 | -28.59 | 35 | 28.6 | -51.72 | -3.04 | -63.62 | 36 |
| 39 | Hold BTC | benchmark | 70.19 | -29.81 | 3 | 0.0 | -27.58 | -4.76 | -36.10 | 1 |
| 40 | Supertrend · 1h | trend | 68.51 | -31.49 | 225 | 18.7 | -37.24 | -6.95 | -41.17 | 219 |
| 41 | Stochastic reversion · 1h | reversion | 68.10 | -31.90 | 435 | 40.5 | -29.63 | -2.95 | -41.91 | 417 |
| 42 | Bollinger breakout · 1h | breakout | 68.10 | -31.90 | 221 | 23.1 | -30.11 | -7.91 | -32.03 | 203 |
| 43 | OBV trend · 1h | momentum | 65.89 | -34.11 | 342 | 19.3 | -36.88 | -9.10 | -37.76 | 204 |
| 44 | MACD zero-line · 1h | trend | 65.20 | -34.80 | 206 | 16.5 | -31.09 | -8.01 | -33.66 | 190 |
| 45 | RSI momentum · 1h | momentum | 64.58 | -35.42 | 208 | 15.4 | -38.75 | -8.24 | -39.70 | 194 |
| 46 | Donchian 20/10 · 1h | breakout | 63.59 | -36.41 | 188 | 17.0 | -35.76 | -7.63 | -39.81 | 200 |
| 47 | EMA 20/50 cross · 1h | trend | 63.45 | -36.55 | 138 | 9.4 | -33.89 | -9.49 | -34.95 | 112 |
| 48 | Triple EMA stack · 1h | trend | 63.33 | -36.67 | 181 | 14.9 | -38.18 | -9.39 | -38.93 | 153 |
| 49 | Heikin-Ashi · 1h | trend | 62.48 | -37.52 | 591 | 23.2 | -42.62 | -7.91 | -45.75 | 613 |
| 50 | ROC + volume · 1h | momentum | 62.36 | -37.64 | 479 | 26.7 | -35.18 | -6.59 | -37.33 | 334 |
| 51 | MFI reversion · 1h | reversion | 60.42 | -39.58 | 565 | 33.1 | -37.34 | -5.77 | -39.22 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 59.40 | -40.60 | 323 | 12.7 | -40.87 | -8.76 | -44.60 | 304 |
| 53 | MACD cross · 1h | trend | 58.86 | -41.14 | 506 | 21.1 | -48.32 | -8.88 | -52.91 | 494 |
| 54 | Agent (ML meta-label) | meta | 54.85 | -45.15 | 2090 | 25.6 | -27.15 | -3.62 | -28.82 | 318 |
| 55 | CCI reversion · 1h | reversion | 54.49 | -45.51 | 489 | 39.7 | -49.37 | -7.69 | -54.35 | 492 |
| 56 | VWAP momentum · 1h | momentum | 52.78 | -47.22 | 1149 | 22.2 | -56.44 | -11.27 | -57.99 | 1155 |
| 57 | Bollinger reversion · 1h | reversion | 51.82 | -48.18 | 421 | 36.6 | -39.93 | -4.83 | -44.76 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.68 | -8.82 | -57.64 | 682 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.46 | -8.74 | -58.80 | 577 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -39.16 | -98.89 | 5287 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.14 | -29.19 | -83.11 | 1374 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.28 | -38.78 | -93.55 | 2348 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.92 | -27.28 | -89.48 | 1833 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.05 | -29.32 | -89.77 | 2167 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.11 | -24.32 | -87.26 | 1887 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -42.61 | -97.98 | 3324 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.29 | -42.59 | -96.35 | 3314 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.60 | -32.12 | -92.69 | 2097 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.36 | -30.60 | -81.00 | 1520 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -54.26 | -99.68 | 6152 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.76 | -31.56 | -92.11 | 2429 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.89 | -33.78 | -93.89 | 3070 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.86 | -99.79 | 5981 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.74 | -40.05 | -92.82 | 2185 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.57 | -18.04 | -49.82 | 645 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.60 | -21.49 | -77.10 | 1595 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.10 | -45.49 | -97.14 | 3174 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -54.58 | -99.01 | 5003 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.08 | -21.73 | -68.75 | 1194 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.81 | -37.85 | -94.02 | 2614 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.44 | -5.61 | -51.47 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.02 | -27.89 | -82.71 | 1613 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -62.96 | -99.71 | 6359 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.52 | -30.39 | -91.59 | 2442 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.44 | -20.21 | -83.56 | 1962 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.75 | -32.42 | -91.83 | 2122 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.06 | -45.79 | -98.07 | 3956 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.19 | -41.69 | -89.26 | 2157 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.70 | -27.38 | -66.90 | 771 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.98 | -21.66 | -70.83 | 1137 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.32 | -18.98 | -84.52 | 1806 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.89 | -46.69 | -97.90 | 4293 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -87.69 | -99.93 | 8145 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.74 | -6.08 | -53.24 | 282 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T03:45 | MFI reversion · 1h | buy | BTC-USD | 14.22 | — | entry |
| 2026-12-01T03:40 | MFI reversion · 1h | sell | BTC-USD | 14.22 | -0.07 | target is flat |
| 2026-12-01T03:35 | MFI reversion · 1h | buy | BTC-USD | 14.30 | — | entry |
| 2026-12-01T03:25 | MFI reversion · 1h | sell | BTC-USD | 14.30 | -0.09 | target is flat |
| 2026-12-01T03:15 | MFI reversion · 1h | buy | BTC-USD | 14.38 | — | entry |
| 2026-12-01T03:11 | MFI reversion · 1h | sell | BTC-USD | 14.38 | -0.07 | target is flat |
| 2026-12-01T03:05 | MFI reversion · 1h | buy | BTC-USD | 14.46 | — | entry |
| 2026-12-01T03:00 | MFI reversion · 1h | sell | BTC-USD | 14.46 | -0.09 | target is flat |
| 2026-12-01T03:00 | CCI reversion · 1h | sell | XRP-USD | 7.80 | 0.03 | exit signal |
| 2026-12-01T03:00 | CCI reversion · 1h | sell | ETH-USD | 9.23 | 0.17 | exit signal |
| 2026-12-01T03:00 | CCI reversion · 1h | sell | BTC-USD | 9.21 | 0.13 | exit signal |
| 2026-12-01T02:56 | MFI reversion · 1h | buy | BTC-USD | 14.54 | — | entry |
| 2026-12-01T02:45 | MFI reversion · 1h | sell | BTC-USD | 12.10 | -0.08 | target is flat |
| 2026-12-01T02:40 | MFI reversion · 1h | buy | BTC-USD | 12.18 | — | entry |
| 2026-12-01T02:35 | MFI reversion · 1h | sell | BTC-USD | 12.09 | -0.11 | target is flat |
| 2026-12-01T02:30 | MFI reversion · 1h | buy | BTC-USD | 12.20 | — | entry |
| 2026-12-01T02:25 | MFI reversion · 1h | sell | BTC-USD | 12.22 | 0.02 | target is flat |
| 2026-12-01T02:20 | Trend pullback · 1h | sell | DOGE-USD | 23.56 | 1.01 | take-profit |
| 2026-12-01T02:15 | MFI reversion · 1h | buy | BTC-USD | 12.20 | — | entry |
| 2026-12-01T02:05 | MFI reversion · 1h | sell | BTC-USD | 12.17 | -0.03 | target is flat |
| 2026-12-01T02:00 | MFI reversion · 1h | buy | BTC-USD | 12.21 | — | entry |
| 2026-12-01T01:50 | MFI reversion · 1h | sell | BTC-USD | 12.13 | -0.10 | target is flat |
| 2026-12-01T01:45 | MFI reversion · 1h | buy | BTC-USD | 12.23 | — | entry |
| 2026-12-01T01:35 | MFI reversion · 1h | sell | BTC-USD | 14.84 | -0.09 | target is flat |
| 2026-12-01T01:20 | MFI reversion · 1h | buy | BTC-USD | 14.93 | — | entry |
| 2026-12-01T01:00 | MFI reversion · 1h | sell | BTC-USD | 12.19 | -0.07 | target is flat |
| 2026-12-01T01:00 | Squeeze breakout · 1h | buy | DOGE-USD | 20.28 | — | entry signal |
| 2026-12-01T00:55 | MFI reversion · 1h | buy | BTC-USD | 12.26 | — | entry |
| 2026-12-01T00:40 | MFI reversion · 1h | sell | BTC-USD | 12.22 | -0.05 | target is flat |
| 2026-12-01T00:30 | MFI reversion · 1h | buy | BTC-USD | 12.26 | — | entry |
| 2026-12-01T00:10 | MFI reversion · 1h | sell | BTC-USD | 12.22 | -0.06 | target is flat |
| 2026-12-01T00:05 | MFI reversion · 1h | buy | BTC-USD | 12.28 | — | entry |
| 2026-12-01T00:00 | CCI reversion · 1h | buy | XRP-USD | 7.76 | — | entry |
| 2026-12-01T00:00 | CCI reversion · 1h | sell | SOL-USD | 9.23 | 0.14 | exit signal |
| 2026-12-01T00:00 | Stochastic reversion · 1h | sell | XRP-USD | 13.76 | 0.09 | exit signal |
| 2026-12-01T00:00 | Stochastic reversion · 1h | sell | BTC-USD | 13.71 | 0.06 | exit signal |
| 2026-12-01T00:00 | Squeeze breakout · 1h | buy | SOL-USD | 20.32 | — | entry signal |
| 2026-12-01T00:00 | OBV trend · 1h | buy | SOL-USD | 3.90 | — | entry signal |
| 2026-12-01T00:00 | OBV trend · 1h | sell | DOGE-USD | 3.90 | 0.11 | rebalance down |
| 2026-12-01T00:00 | Heikin-Ashi · 1h | buy | BTC-USD | 4.39 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 03:50:05.000127+00:00 -> 2026-12-01 04:00:05.000127+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
