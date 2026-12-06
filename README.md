# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-06T02:05:05.000125+00:00 · 85983 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.44 (-23.57%)

Closed trades 294, win rate 37.4%, fees £7.71, max drawdown -26.28%.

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

### Market regime (QQQ, 2026-12-04)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.33 · VIX 21.67 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.3, LABU 5.0, PLTR 4.6, SQQQ 4.4, IWM 4.2, AAPL 2.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 1605 decisions in 321 calls, $0.0224 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-06T02:05 | 1 / 4 / 0 | SOL-USD 19% |  |
| Breezy | 2026-12-06T02:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-06T02:05 | 3 / 2 / 0 | SOL-USD 75% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Stochastic reversion | LABU | 3.13 | +14.04% | 9 |
| Connors RSI(2) | LABU | 2.50 | +8.31% | 17 |
| Bollinger reversion | LABU | 2.50 | +7.84% | 8 |
| CCI reversion | TNA | 2.33 | +5.63% | 10 |
| Opening range 30m | TECL | 2.26 | +7.25% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 24.34 | 3.62 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.55 | 17.55 | 0 | — | 15.27 | 5.06 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.21 | 3.21 | 0 | — | 2.81 | 1.09 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 6.80 | 2.24 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.58 | -0.42 | 72 | 47.2 | 6.99 | 1.34 | -14.79 | 64 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.57 | -1.43 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 10 | Hold SPY | benchmark | 96.54 | -3.46 | 0 | — | -5.77 | -1.49 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.86 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.40 | -4.60 | 291 | 35.1 | 1.61 | 0.57 | -4.98 | 205 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.72 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -4.44 | -4.09 | -5.80 | 53 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.71 | -7.29 | 0 | — | -10.12 | -2.11 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.38 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.84 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.73 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.14 | -16.86 | 24 | 20.8 | -18.23 | -4.21 | -19.08 | 17 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -0.99 | -26.65 | 5 |
| 23 | Squeeze breakout · 1h | breakout | 81.25 | -18.75 | 89 | 19.1 | -14.83 | -5.59 | -15.27 | 60 |
| 24 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.42 | -19.41 | 692 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -11.17 | -2.72 | -16.21 | 92 |
| 26 | Max aggression: 5-day momentum | meta | 78.03 | -21.97 | 30 | 40.0 | -49.12 | -1.91 | -67.33 | 21 |
| 27 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -21.77 | -4.59 | -25.30 | 205 |
| 28 | Parabolic SAR · 1h | trend | 75.46 | -24.54 | 252 | 30.6 | -25.37 | -5.40 | -25.74 | 179 |
| 29 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.27 | -4.45 | -26.27 | 156 |
| 30 | Connors RSI(2) · 1h | reversion | 74.30 | -25.70 | 269 | 39.4 | -15.83 | -7.14 | -16.17 | 73 |
| 31 | Max aggression: 1-day momentum | meta | 74.24 | -25.76 | 38 | 28.9 | -52.31 | -2.98 | -63.62 | 36 |
| 32 | Volume breakout · 1h | breakout | 74.11 | -25.89 | 225 | 34.2 | -18.24 | -8.19 | -20.18 | 59 |
| 33 | Keltner breakout · 1h | breakout | 73.90 | -26.10 | 163 | 25.2 | -24.44 | -5.50 | -24.76 | 134 |
| 34 | Ichimoku · 1h | trend | 73.38 | -26.62 | 129 | 15.5 | -24.11 | -5.91 | -24.75 | 89 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.28 | -26.72 | 3 | 0.0 | -21.24 | -2.61 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 72.48 | -27.52 | 107 | 13.1 | -30.64 | -7.77 | -30.74 | 78 |
| 37 | Daily: Momentum burst | daily | 72.02 | -27.98 | 32 | 18.8 | -30.75 | -4.18 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.45 | -28.55 | 301 | 21.3 | -39.05 | -6.96 | -40.01 | 291 |
| 39 | Supertrend · 1h | trend | 66.74 | -33.26 | 247 | 21.1 | -36.70 | -6.38 | -37.12 | 207 |
| 40 | Bollinger breakout · 1h | breakout | 65.27 | -34.73 | 236 | 24.6 | -34.20 | -8.75 | -34.32 | 189 |
| 41 | RSI momentum · 1h | momentum | 63.83 | -36.17 | 224 | 17.0 | -40.25 | -8.16 | -40.25 | 180 |
| 42 | OBV trend · 1h | momentum | 63.30 | -36.70 | 374 | 19.3 | -36.03 | -8.43 | -36.08 | 183 |
| 43 | EMA 20/50 cross · 1h | trend | 62.61 | -37.39 | 150 | 9.3 | -35.59 | -9.52 | -35.85 | 111 |
| 44 | MACD zero-line · 1h | trend | 62.30 | -37.70 | 223 | 20.6 | -35.30 | -8.63 | -35.32 | 186 |
| 45 | Donchian 20/10 · 1h | breakout | 61.86 | -38.14 | 210 | 18.6 | -38.99 | -7.98 | -39.02 | 184 |
| 46 | Triple EMA stack · 1h | trend | 61.51 | -38.49 | 197 | 14.7 | -34.57 | -7.82 | -35.10 | 134 |
| 47 | ROC + volume · 1h | momentum | 60.73 | -39.27 | 517 | 27.9 | -34.69 | -6.03 | -34.88 | 305 |
| 48 | Stochastic reversion · 1h | reversion | 59.91 | -40.09 | 488 | 36.7 | -42.76 | -4.65 | -43.33 | 448 |
| 49 | EMA 9/21 cross · 1h | trend | 59.16 | -40.84 | 345 | 13.3 | -40.38 | -8.45 | -41.22 | 293 |
| 50 | Heikin-Ashi · 1h | trend | 58.71 | -41.29 | 640 | 23.8 | -45.49 | -8.26 | -45.93 | 607 |
| 51 | Hold BTC | benchmark | 55.51 | -44.49 | 6 | 0.0 | -49.61 | -6.85 | -52.58 | 1 |
| 52 | MFI reversion · 1h | reversion | 53.08 | -46.92 | 623 | 31.6 | -46.98 | -6.39 | -49.07 | 203 |
| 53 | MACD cross · 1h | trend | 51.43 | -48.57 | 558 | 21.9 | -55.28 | -9.70 | -56.76 | 488 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.83 | -9.61 | -59.63 | 719 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.87 | -9.82 | -60.78 | 609 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.04 | -38.40 | -99.05 | 5386 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.42 | -29.90 | -83.69 | 1368 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.96 | -37.54 | -93.10 | 2308 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -91.10 | -26.80 | -91.29 | 1881 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.40 | -28.38 | -89.63 | 2192 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.57 | -22.88 | -84.62 | 1769 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -40.86 | -97.93 | 3344 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.77 | -38.93 | -95.83 | 3228 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.92 | -32.82 | -91.94 | 2121 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.78 | -26.82 | -77.94 | 1470 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -54.24 | -99.77 | 6325 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.18 | -30.07 | -92.32 | 2458 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.85 | -31.57 | -92.85 | 2956 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -54.67 | -99.80 | 5979 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.42 | -36.02 | -92.52 | 2179 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.32 | -17.20 | -49.02 | 647 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.67 | -20.92 | -78.95 | 1661 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -61.21 | -11.98 | -61.80 | 1154 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.85 | -45.15 | -96.87 | 3098 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -23.35 | -2.83 | -30.65 | 216 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -51.97 | -8.14 | -53.36 | 514 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.26 | -53.19 | -99.28 | 5123 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.69 | -20.66 | -68.78 | 1174 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.72 | -36.49 | -93.82 | 2640 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -44.06 | -5.22 | -45.05 | 454 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -47.62 | -5.89 | -50.26 | 294 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.37 | -26.55 | -81.50 | 1577 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -58.11 | -99.78 | 6466 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.51 | -29.67 | -93.70 | 2553 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.41 | -20.86 | -86.86 | 2075 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.83 | -29.13 | -93.15 | 2181 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.50 | -47.32 | -98.53 | 4096 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.28 | -39.84 | -90.44 | 2231 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.57 | -26.08 | -65.65 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.98 | -21.73 | -70.10 | 1120 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.37 | -17.56 | -88.24 | 1901 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.38 | -46.90 | -98.40 | 4429 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -80.54 | -99.91 | 8112 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -50.50 | -7.05 | -54.69 | 321 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-06T02:00 | Bollinger breakout · 1h | buy | SOL-USD | 16.32 | — | entry signal |
| 2026-12-06T02:00 | Donchian 20/10 · 1h | buy | SOL-USD | 15.47 | — | entry signal |
| 2026-12-06T02:00 | Heikin-Ashi · 1h | buy | ETH-USD | 14.67 | — | entry signal |
| 2026-12-06T02:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 14.67 | — | entry signal |
| 2026-12-06T01:00 | Stochastic reversion · 1h | sell | DOGE-USD | 3.07 | -0.08 | exit signal |
| 2026-12-06T00:00 | Hold BTC | buy | BTC-USD | 54.86 | — | entry |
| 2026-12-06T00:00 | Heikin-Ashi · 1h | sell | SOL-USD | 14.54 | -0.24 | exit signal |
| 2026-12-06T00:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 14.58 | -0.20 | exit signal |
| 2026-12-06T00:00 | MACD cross · 1h | buy | XRP-USD | 8.92 | — | entry |
| 2026-12-06T00:00 | MACD cross · 1h | buy | ETH-USD | 10.17 | — | entry |
| 2026-12-06T00:00 | MACD cross · 1h | buy | DOGE-USD | 10.17 | — | entry |
| 2026-12-06T00:00 | MACD cross · 1h | buy | BTC-USD | 10.17 | — | entry |
| 2026-12-05T22:00 | Stochastic reversion · 1h | sell | SOL-USD | 3.49 | -0.04 | exit signal |
| 2026-12-05T22:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.78 | — | entry signal |
| 2026-12-05T22:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 14.78 | — | entry signal |
| 2026-12-05T20:00 | Heikin-Ashi · 1h | sell | SOL-USD | 14.72 | -0.08 | exit signal |
| 2026-12-05T19:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.80 | — | entry signal |
| 2026-12-05T18:00 | VWAP reversion · 1h | sell | ETH-USD | 19.44 | 0.79 | exit signal |
| 2026-12-05T15:50 | MACD cross · 1h | sell | XRP-USD | 12.75 | -0.60 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-05T15:50 | MACD cross · 1h | sell | BTC-USD | 12.61 | -0.24 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-05T15:00 | MACD cross · 1h | buy | BTC-USD | 12.85 | — | entry signal |
| 2026-12-05T14:00 | VWAP reversion · 1h | buy | ETH-USD | 18.65 | — | entry signal |
| 2026-12-05T13:10 | MFI reversion · 1h | buy | XRP-USD | 4.10 | — | rebalance up |
| 2026-12-05T13:10 | MFI reversion · 1h | buy | SOL-USD | 4.34 | — | rebalance up |
| 2026-12-05T13:10 | MFI reversion · 1h | sell | DOGE-USD | 8.18 | -0.80 | stop-loss |
| 2026-12-05T13:10 | MFI reversion · 1h | sell | BTC-USD | 8.34 | -0.69 | stop-loss |
| 2026-12-05T13:00 | MACD cross · 1h | sell | SOL-USD | 12.59 | -0.98 | stop-loss |
| 2026-12-05T12:50 | MFI reversion · 1h | sell | ETH-USD | 8.41 | -0.68 | stop-loss |
| 2026-12-05T12:50 | MACD cross · 1h | sell | ETH-USD | 12.68 | -0.62 | stop-loss |
| 2026-12-05T12:25 | MACD cross · 1h | buy | XRP-USD | 2.67 | — | rebalance up |
| 2026-12-05T12:25 | MACD cross · 1h | buy | ETH-USD | 8.32 | — | rebalance up |
| 2026-12-05T12:25 | MACD cross · 1h | sell | BTC-USD | 12.65 | -0.92 | stop-loss |
| 2026-12-05T11:00 | Heikin-Ashi · 1h | sell | XRP-USD | 14.77 | 0.02 | exit signal |
| 2026-12-05T11:00 | MACD cross · 1h | buy | ETH-USD | 4.97 | — | entry signal |
| 2026-12-05T11:00 | MACD cross · 1h | sell | XRP-USD | 2.88 | 0.00 | rebalance down |
| 2026-12-05T10:35 | Hold BTC | sell | BTC-USD | 54.86 | -3.88 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-05T10:30 | CCI reversion · 1h | sell | XRP-USD | 4.64 | 0.07 | Kill switch: down 50% from peak |
| 2026-12-05T10:30 | CCI reversion · 1h | sell | SOL-USD | 4.51 | -0.06 | Kill switch: down 50% from peak |
| 2026-12-05T10:30 | CCI reversion · 1h | sell | ETH-USD | 4.52 | -0.06 | Kill switch: down 50% from peak |
| 2026-12-05T10:30 | CCI reversion · 1h | sell | DOGE-USD | 4.49 | -0.08 | Kill switch: down 50% from peak |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-08 02:05:05.000125+00:00 -> 2026-12-06 02:15:05.000125+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
