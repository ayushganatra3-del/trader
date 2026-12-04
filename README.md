# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T02:05:05.000117+00:00 · 83495 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.65 (-23.35%)

Closed trades 285, win rate 36.8%, fees £7.53, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-04 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-03)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.46 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, LABU 5.5, PLTR 5.0, AMZN 4.5, IWM 4.0, AMD 3.6

### AI bees (Jev: typesafe/jev-1.13)

Today: 1725 decisions in 345 calls, $0.0242 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T02:05 | 0 / 0 / 5 | cash |  |
| Breezy | 2026-12-04T02:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-04T02:05 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | TNA | 3.62 | +9.11% | 13 |
| CCI reversion | IWM | 3.57 | +2.06% | 12 |
| Stochastic reversion | LABU | 3.50 | +15.73% | 8 |
| Stochastic reversion | TNA | 3.49 | +11.81% | 12 |
| Williams %R | IWM | 3.33 | +1.90% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.97 | 20.97 | 30 | 63.3 | 24.68 | 3.64 | -7.40 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.45 | 16.45 | 0 | — | 13.92 | 4.64 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.54 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.65 | 4.65 | 71 | 46.5 | 11.90 | 1.81 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.78 | 3.78 | 0 | — | 3.13 | 0.93 | -6.60 | 0 |
| 6 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 7.11 | 2.32 | -4.07 | 206 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.35 | 0.35 | 0 | — | 1.47 | 0.44 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 98.24 | -1.76 | 288 | 34.7 | 5.80 | 1.90 | -4.98 | 203 |
| 11 | Hold SPY | benchmark | 98.21 | -1.79 | 0 | — | -4.37 | -1.04 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 96.95 | -3.05 | 48 | 27.1 | -4.53 | -0.47 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.22 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.20 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 190 | 33.2 | -2.21 | -2.23 | -4.79 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.52 | -5.48 | 0 | — | -8.58 | -1.74 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 93.14 | -6.86 | 29 | 41.4 | -37.55 | -1.22 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.16 | -9.84 | 547 | 36.4 | -0.81 | -0.15 | -10.32 | 534 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.31 | -10.76 | 20 |
| 20 | Trend pullback · 1h | trend | 88.49 | -11.51 | 126 | 23.0 | -4.32 | -3.37 | -6.20 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.22 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.97 | -16.03 | 22 | 18.2 | -17.57 | -4.15 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -0.99 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.70 | -3.49 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.10 | -5.58 | -15.90 | 64 |
| 26 | Parabolic SAR · 1h | trend | 80.24 | -19.76 | 242 | 31.4 | -23.93 | -5.57 | -27.24 | 185 |
| 27 | Opening range 15m | breakout | 80.24 | -19.76 | 713 | 33.9 | -12.82 | -3.36 | -19.41 | 691 |
| 28 | Max aggression: 1-day momentum | meta | 79.97 | -20.03 | 37 | 29.7 | -47.18 | -2.53 | -63.62 | 35 |
| 29 | Agent (aggressive) | meta | 79.13 | -20.87 | 130 | 36.9 | -12.86 | -3.11 | -17.16 | 95 |
| 30 | Volume breakout · 1h | breakout | 78.07 | -21.93 | 220 | 35.0 | -18.00 | -7.78 | -20.33 | 62 |
| 31 | Agent | meta | 76.65 | -23.35 | 285 | 36.8 | -24.19 | -5.14 | -26.65 | 219 |
| 32 | Keltner breakout · 1h | breakout | 76.48 | -23.52 | 158 | 24.1 | -20.62 | -5.01 | -23.24 | 141 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.14 | -23.86 | 3 | 0.0 | -18.37 | -2.03 | -33.66 | 1 |
| 34 | Daily: Momentum burst | daily | 74.87 | -25.13 | 32 | 18.8 | -28.23 | -3.65 | -35.32 | 27 |
| 35 | ADX DI cross · 1h | trend | 74.81 | -25.19 | 292 | 21.2 | -36.68 | -6.52 | -40.14 | 289 |
| 36 | Donchian 55/20 · 1h | breakout | 74.78 | -25.22 | 101 | 11.9 | -27.29 | -7.20 | -28.58 | 78 |
| 37 | Connors RSI(2) · 1h | reversion | 74.59 | -25.41 | 266 | 39.5 | -15.60 | -6.96 | -15.84 | 68 |
| 38 | Ichimoku · 1h | trend | 74.02 | -25.98 | 128 | 15.6 | -25.33 | -6.19 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 70.11 | -29.89 | 235 | 19.1 | -34.81 | -6.22 | -38.37 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 67.68 | -32.32 | 232 | 24.1 | -31.12 | -8.07 | -32.53 | 193 |
| 41 | OBV trend · 1h | momentum | 67.51 | -32.49 | 356 | 19.1 | -36.00 | -8.83 | -37.63 | 202 |
| 42 | RSI momentum · 1h | momentum | 66.80 | -33.20 | 214 | 15.4 | -39.14 | -8.21 | -40.74 | 188 |
| 43 | ROC + volume · 1h | momentum | 65.02 | -34.98 | 510 | 27.8 | -31.25 | -5.53 | -35.35 | 314 |
| 44 | Triple EMA stack · 1h | trend | 64.97 | -35.03 | 188 | 14.4 | -34.36 | -8.09 | -35.98 | 149 |
| 45 | Donchian 20/10 · 1h | breakout | 64.90 | -35.10 | 201 | 17.4 | -35.23 | -7.41 | -40.28 | 187 |
| 46 | EMA 20/50 cross · 1h | trend | 64.74 | -35.26 | 145 | 9.7 | -33.63 | -9.21 | -34.65 | 113 |
| 47 | Stochastic reversion · 1h | reversion | 64.05 | -35.95 | 457 | 39.2 | -38.29 | -4.07 | -42.88 | 429 |
| 48 | MACD zero-line · 1h | trend | 62.82 | -37.18 | 222 | 20.7 | -33.59 | -8.13 | -34.27 | 186 |
| 49 | Hold BTC | benchmark | 62.48 | -37.52 | 4 | 0.0 | -38.18 | -6.10 | -41.40 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 61.73 | -38.27 | 332 | 12.7 | -38.16 | -8.04 | -42.39 | 297 |
| 51 | Heikin-Ashi · 1h | trend | 60.00 | -40.00 | 632 | 23.9 | -44.62 | -8.02 | -45.10 | 605 |
| 52 | MFI reversion · 1h | reversion | 57.44 | -42.56 | 595 | 32.4 | -41.00 | -5.62 | -42.04 | 196 |
| 53 | MACD cross · 1h | trend | 56.26 | -43.74 | 543 | 22.5 | -51.44 | -9.39 | -52.54 | 486 |
| 54 | CCI reversion · 1h | reversion | 53.76 | -46.24 | 508 | 39.4 | -48.37 | -7.56 | -52.27 | 498 |
| 55 | VWAP momentum · 1h | momentum | 51.93 | -48.07 | 1226 | 23.1 | -57.80 | -11.59 | -58.64 | 1149 |
| 56 | Agent (ML meta-label) | meta | 51.68 | -48.32 | 2190 | 25.5 | -21.75 | -2.56 | -23.75 | 273 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.51 | -8.86 | -57.10 | 692 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.91 | -9.27 | -57.95 | 585 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -39.48 | -98.95 | 5351 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.45 | -30.35 | -82.47 | 1363 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.24 | -40.81 | -93.24 | 2340 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.93 | -28.73 | -89.93 | 1868 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.19 | -30.03 | -89.19 | 2197 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.27 | -24.00 | -86.27 | 1842 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -42.59 | -97.89 | 3341 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.02 | -41.61 | -96.02 | 3268 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.22 | -32.65 | -92.22 | 2150 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.42 | -27.25 | -78.71 | 1497 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -53.09 | -99.72 | 6195 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.08 | -32.12 | -92.08 | 2447 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.57 | -33.02 | -93.59 | 3025 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.55 | -99.78 | 5947 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.31 | -36.18 | -92.54 | 2174 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.67 | -17.84 | -48.67 | 650 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.30 | -21.06 | -76.30 | 1603 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.97 | -46.03 | -96.97 | 3154 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.13 | -55.38 | -99.13 | 5052 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.84 | -21.59 | -67.84 | 1178 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.80 | -38.38 | -93.81 | 2643 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.33 | -4.55 | -42.10 | 437 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.10 | -5.21 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.04 | -27.67 | -81.10 | 1601 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -62.31 | -99.74 | 6361 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.03 | -31.01 | -92.21 | 2479 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.37 | -19.97 | -85.84 | 2015 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.90 | -31.99 | -92.06 | 2136 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.25 | -45.71 | -98.27 | 3997 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.49 | -41.84 | -89.49 | 2179 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.62 | -26.68 | -65.69 | 757 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.35 | -22.06 | -69.66 | 1131 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.37 | -19.64 | -86.32 | 1801 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.17 | -47.45 | -98.17 | 4336 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -84.27 | -99.92 | 8098 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.15 | -6.32 | -53.79 | 302 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T02:05 | Agent (ML meta-label) | buy | BTC-USD | 12.93 | — | entry |
| 2026-12-04T02:00 | Agent (ML meta-label) | sell | BTC-USD | 12.87 | -0.16 | selected signal exited |
| 2026-12-04T02:00 | VWAP momentum · 1h | sell | XRP-USD | 0.99 | -0.01 | exit signal |
| 2026-12-04T02:00 | VWAP momentum · 1h | sell | SOL-USD | 4.78 | 0.10 | exit signal |
| 2026-12-04T02:00 | VWAP momentum · 1h | sell | DOGE-USD | 3.68 | -0.03 | exit signal |
| 2026-12-04T02:00 | ADX DI cross · 1h | buy | DOGE-USD | 9.06 | — | entry signal |
| 2026-12-04T02:00 | ADX DI cross · 1h | sell | SOL-USD | 9.06 | -0.12 | exit signal |
| 2026-12-04T01:55 | Agent (ML meta-label) | buy | BTC-USD | 2.64 | — | rebalance up |
| 2026-12-04T01:55 | Agent (ML meta-label) | sell | XRP-USD | 11.87 | -0.13 | selected signal exited |
| 2026-12-04T01:45 | Agent (ML meta-label) | buy | BTC-USD | 10.39 | — | entry |
| 2026-12-04T01:25 | Agent (ML meta-label) | buy | XRP-USD | 12.01 | — | entry |
| 2026-12-04T01:20 | Agent (ML meta-label) | sell | BTC-USD | 12.89 | -0.14 | selected signal exited |
| 2026-12-04T01:15 | Agent (ML meta-label) | buy | BTC-USD | 13.04 | — | entry |
| 2026-12-04T01:05 | Agent (ML meta-label) | sell | XRP-USD | 10.41 | -0.04 | selected signal exited |
| 2026-12-04T01:05 | Agent (ML meta-label) | sell | BTC-USD | 10.43 | -0.02 | selected signal exited |
| 2026-12-04T01:00 | Agent (ML meta-label) | buy | XRP-USD | 10.45 | — | entry |
| 2026-12-04T01:00 | Agent (ML meta-label) | buy | BTC-USD | 10.45 | — | entry |
| 2026-12-04T01:00 | Agent (ML meta-label) | sell | DOGE-USD | 13.02 | -0.09 | selected signal exited |
| 2026-12-04T01:00 | CCI reversion · 1h | buy | XRP-USD | 2.73 | — | rebalance up |
| 2026-12-04T01:00 | CCI reversion · 1h | sell | DOGE-USD | 9.15 | 0.14 | exit signal |
| 2026-12-04T01:00 | VWAP momentum · 1h | buy | XRP-USD | 1.00 | — | entry signal |
| 2026-12-04T01:00 | VWAP momentum · 1h | buy | DOGE-USD | 3.71 | — | entry |
| 2026-12-04T01:00 | VWAP momentum · 1h | sell | ETH-USD | 4.71 | 0.07 | exit signal |
| 2026-12-04T01:00 | Heikin-Ashi · 1h | sell | SOL-USD | 14.92 | -0.23 | exit signal |
| 2026-12-04T01:00 | ADX DI cross · 1h | buy | SOL-USD | 9.19 | — | entry |
| 2026-12-04T01:00 | ADX DI cross · 1h | sell | ETH-USD | 8.27 | -0.09 | exit signal |
| 2026-12-04T01:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 2.82 | — | entry signal |
| 2026-12-04T00:55 | Agent (ML meta-label) | buy | DOGE-USD | 6.54 | — | rebalance up |
| 2026-12-04T00:55 | Agent (ML meta-label) | sell | XRP-USD | 6.52 | -0.02 | selected signal exited |
| 2026-12-04T00:55 | Agent (ML meta-label) | sell | BTC-USD | 6.52 | -0.06 | selected signal exited |
| 2026-12-04T00:50 | Agent (ML meta-label) | buy | XRP-USD | 6.54 | — | entry |
| 2026-12-04T00:50 | Agent (ML meta-label) | sell | DOGE-USD | 3.90 | -0.03 | rebalance down |
| 2026-12-04T00:50 | Agent (ML meta-label) | sell | BTC-USD | 3.89 | -0.03 | rebalance down |
| 2026-12-04T00:45 | Agent (ML meta-label) | buy | DOGE-USD | 10.50 | — | entry |
| 2026-12-04T00:45 | Agent (ML meta-label) | buy | BTC-USD | 10.50 | — | entry |
| 2026-12-04T00:45 | Agent (ML meta-label) | sell | XRP-USD | 13.08 | -0.04 | selected signal exited |
| 2026-12-04T00:40 | Agent (ML meta-label) | buy | XRP-USD | 13.12 | — | entry |
| 2026-12-04T00:36 | Agent (ML meta-label) | sell | BTC-USD | 13.06 | -0.08 | selected signal exited |
| 2026-12-04T00:35 | Agent (ML meta-label) | buy | BTC-USD | 13.14 | — | entry |
| 2026-12-04T00:30 | Agent (ML meta-label) | sell | XRP-USD | 7.57 | 0.08 | selected signal exited |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 02:05:05.000117+00:00 -> 2026-12-04 02:15:05.000117+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 02:05:05.000117+00:00 -> 2026-12-04 02:15:05.000117+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
