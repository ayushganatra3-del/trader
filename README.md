# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-21T14:35:05.000122+00:00 · 107374 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.69 (-24.31%)

Closed trades 356, win rate 39.9%, fees £8.89, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-21 | FLG 12%, RBCAA 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, JUSH 12%, NMM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-18)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.53 · VIX 17.39 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.1, META 5.8, AMD 5.2, LABU 4.0, TECL 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 13020 decisions in 2604 calls, $0.1823 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-21T14:35 | 0 / 1 / 4 | cash |  |
| Breezy | 2026-12-21T14:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-21T14:35 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 3.16 | +15.83% | 7 |
| Donchian 20/10 | AMD | 2.38 | +7.82% | 6 |
| Z-score reversion | NVDA | 2.35 | +3.26% | 6 |
| RSI(14) reversion | ETHU | 2.27 | +6.98% | 4 |
| RSI(14) reversion | BITX | 2.24 | +8.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.41 | 18.41 | 0 | — | 8.32 | 2.64 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.74 | 2.09 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 3.28 | 0.65 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 14.34 | 4.10 | -4.07 | 223 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -0.65 | -0.02 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 103.14 | 3.14 | 36 | 27.8 | 7.43 | 1.83 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.16 | 2.16 | 86 | 45.3 | 10.42 | 1.69 | -13.58 | 67 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.77 | 0.77 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.62 | -1.38 | 0 | — | -4.77 | -0.98 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.38 | -3.62 | 384 | 36.2 | 3.61 | 0.95 | -9.40 | 230 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -2.11 | -1.09 | -6.78 | 42 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.23 | -5.77 | 0 | — | -7.07 | -1.24 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.93 | -7.07 | 59 | 25.4 | -11.51 | -1.49 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.67 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -3.03 | -0.81 | -10.11 | 490 |
| 20 | Squeeze breakout · 1h | breakout | 85.48 | -14.52 | 104 | 20.2 | -5.76 | -1.54 | -12.80 | 61 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.34 | -1.15 | -26.65 | 3 |
| 22 | Trend pullback · 1h | trend | 80.81 | -19.19 | 149 | 20.8 | -12.17 | -4.72 | -12.40 | 31 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -5.62 | -1.48 | -11.73 | 85 |
| 24 | Daily: Bullish score | daily | 80.06 | -19.94 | 28 | 21.4 | -13.09 | -3.24 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.34 | -20.66 | 3 | 0.0 | -7.13 | -0.51 | -27.46 | 1 |
| 26 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -14.12 | -3.73 | -18.39 | 648 |
| 27 | Parabolic SAR · 1h | trend | 75.85 | -24.15 | 300 | 29.0 | -27.34 | -4.62 | -34.20 | 191 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.30 | -4.03 | -23.15 | 199 |
| 29 | Volume breakout · 1h | breakout | 74.47 | -25.53 | 259 | 36.3 | -11.73 | -4.54 | -16.91 | 64 |
| 30 | VWAP reversion · 1h | reversion | 73.93 | -26.07 | 239 | 40.6 | -22.73 | -4.01 | -24.16 | 132 |
| 31 | Keltner breakout · 1h | breakout | 72.89 | -27.11 | 195 | 25.1 | -21.77 | -4.38 | -29.36 | 150 |
| 32 | ADX DI cross · 1h | trend | 70.68 | -29.32 | 364 | 21.4 | -33.41 | -5.11 | -39.96 | 308 |
| 33 | Ichimoku · 1h | trend | 70.35 | -29.65 | 147 | 15.0 | -19.98 | -4.88 | -23.37 | 94 |
| 34 | Donchian 55/20 · 1h | breakout | 70.34 | -29.66 | 127 | 14.2 | -24.13 | -5.81 | -27.94 | 85 |
| 35 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 311 | 39.2 | -15.15 | -7.15 | -15.32 | 86 |
| 36 | Daily: Momentum burst | daily | 68.90 | -31.10 | 41 | 14.6 | -32.05 | -4.02 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 68.60 | -31.40 | 277 | 26.0 | -26.36 | -4.88 | -35.17 | 199 |
| 38 | MACD zero-line · 1h | trend | 68.17 | -31.83 | 254 | 23.2 | -20.12 | -3.69 | -28.78 | 179 |
| 39 | Supertrend · 1h | trend | 67.24 | -32.76 | 284 | 23.2 | -30.38 | -4.71 | -36.15 | 211 |
| 40 | RSI momentum · 1h | momentum | 66.39 | -33.61 | 262 | 17.9 | -32.66 | -5.74 | -39.44 | 178 |
| 41 | Donchian 20/10 · 1h | breakout | 65.91 | -34.09 | 247 | 19.8 | -29.24 | -4.99 | -36.23 | 183 |
| 42 | Max aggression: 1-day momentum | meta | 64.20 | -35.80 | 46 | 30.4 | -27.89 | -0.75 | -55.29 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 63.49 | -36.51 | 178 | 11.2 | -25.87 | -5.65 | -31.78 | 114 |
| 44 | Max aggression: 5-day momentum | meta | 61.40 | -38.60 | 37 | 35.1 | -56.58 | -2.14 | -67.77 | 24 |
| 45 | Heikin-Ashi · 1h | trend | 61.40 | -38.60 | 766 | 25.6 | -32.20 | -4.50 | -39.88 | 591 |
| 46 | Stochastic reversion · 1h | reversion | 60.48 | -39.52 | 604 | 38.1 | -38.04 | -3.80 | -41.85 | 442 |
| 47 | ROC + volume · 1h | momentum | 59.90 | -40.10 | 612 | 28.3 | -32.57 | -4.86 | -41.25 | 318 |
| 48 | Triple EMA stack · 1h | trend | 59.86 | -40.14 | 239 | 15.5 | -28.31 | -5.83 | -34.01 | 147 |
| 49 | EMA 9/21 cross · 1h | trend | 57.78 | -42.23 | 398 | 14.3 | -32.30 | -5.56 | -39.24 | 285 |
| 50 | Hold BTC | benchmark | 57.60 | -42.40 | 7 | 14.3 | -45.71 | -5.10 | -51.56 | 1 |
| 51 | OBV trend · 1h | momentum | 57.26 | -42.74 | 465 | 19.6 | -41.58 | -8.31 | -45.05 | 218 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.73 | -8.52 | -61.43 | 662 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.27 | -8.49 | -56.94 | 590 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -33.90 | -98.93 | 5380 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.98 | -24.99 | -83.00 | 1339 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.35 | -35.78 | -92.35 | 2226 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.38 | -24.29 | -89.43 | 1790 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.94 | -28.03 | -88.94 | 2114 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.38 | -21.61 | -82.49 | 1725 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.52 | -38.63 | -97.52 | 3248 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.83 | -39.37 | -95.84 | 3187 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.08 | -30.60 | -92.08 | 2163 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.72 | -26.20 | -77.74 | 1488 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -47.66 | -99.73 | 6104 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.16 | -6.66 | -54.34 | 480 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.41 | -28.30 | -91.41 | 2374 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.92 | -30.47 | -92.92 | 2910 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -56.22 | -99.77 | 5753 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.19 | -35.47 | -92.19 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.63 | -22.20 | -52.66 | 634 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.26 | -25.20 | -84.26 | 1866 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.23 | -8.40 | -58.81 | 1117 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.28 | -43.06 | -96.28 | 3061 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.43 | -3.82 | -39.48 | 205 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.73 | -5.59 | -48.15 | 488 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -49.21 | -99.17 | 4951 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.78 | -20.50 | -69.78 | 1221 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.95 | -37.09 | -93.95 | 2617 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.13 | -3.95 | -45.17 | 271 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.48 | -4.36 | -42.71 | 420 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.73 | -29.47 | -82.73 | 1554 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -52.77 | -99.74 | 6222 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.73 | -27.86 | -92.74 | 2463 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.87 | -21.91 | -86.91 | 1930 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.37 | -27.24 | -91.41 | 2080 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -44.43 | -98.40 | 3950 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.63 | -40.52 | -90.63 | 2220 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.44 | -29.12 | -68.44 | 806 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.54 | -16.47 | -64.57 | 1083 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.35 | -16.64 | -87.36 | 1813 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -43.07 | -98.26 | 4275 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -90.95 | -99.91 | 7842 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.34 | -4.34 | -42.06 | 191 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.85 | -4.84 | -45.12 | 284 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-21T14:35 | Max aggression: 5-day momentum | buy | TECL | 61.43 | — | entry |
| 2026-12-21T14:35 | Max aggression: 1-day momentum | buy | TSLA | 64.23 | — | entry |
| 2026-12-21T14:35 | Agent (rotation) | buy | TSLA | 8.03 | — | entry |
| 2026-12-21T14:35 | Agent (rotation) | buy | PLTR | 8.03 | — | entry |
| 2026-12-21T14:35 | Agent (rotation) | buy | AMD | 8.03 | — | following Donchian 20/10 |
| 2026-12-21T14:35 | Agent (rotation) | sell | NVDA | 8.38 | 0.88 | selected signal exited |
| 2026-12-21T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | TQQQ | 92.98 | — | entry |
| 2026-12-21T14:35 | Daily: Bullish score | buy | AMZN | 20.02 | — | entry |
| 2026-12-21T14:35 | Daily: SMA 20/50 cross · AAPL | sell | AAPL | 103.16 | 3.16 | target is flat |
| 2026-12-21T14:35 | Stochastic reversion · 1h | buy | SOL-USD | 9.04 | — | rebalance up |
| 2026-12-21T14:35 | Stochastic reversion · 1h | sell | SQQQ | 15.02 | -1.12 | target is flat |
| 2026-12-21T14:35 | Volume breakout · 1h | buy | TNA | 4.40 | — | rebalance up |
| 2026-12-21T14:35 | Volume breakout · 1h | buy | AMD | 5.73 | — | entry |
| 2026-12-21T14:35 | Volume breakout · 1h | sell | SPY | 5.25 | 0.03 | target is flat |
| 2026-12-21T14:35 | Volume breakout · 1h | sell | IWM | 5.23 | 0.01 | target is flat |
| 2026-12-21T14:35 | Volume breakout · 1h | sell | GOOGL | 5.45 | 0.23 | target is flat |
| 2026-12-21T14:35 | Donchian 55/20 · 1h | buy | SPY | 2.43 | — | entry |
| 2026-12-21T14:35 | Donchian 55/20 · 1h | buy | AMZN | 6.40 | — | entry |
| 2026-12-21T14:35 | Donchian 20/10 · 1h | buy | TSLA | 3.52 | — | entry |
| 2026-12-21T14:35 | OBV trend · 1h | buy | TECL | 4.77 | — | entry |
| 2026-12-21T14:35 | OBV trend · 1h | buy | GOOGL | 4.77 | — | entry |
| 2026-12-21T14:35 | ROC + volume · 1h | buy | TSLA | 3.15 | — | entry |
| 2026-12-21T14:35 | Heikin-Ashi · 1h | buy | SOXL | 5.58 | — | entry |
| 2026-12-21T14:35 | Heikin-Ashi · 1h | buy | MSTR | 5.58 | — | entry |
| 2026-12-21T14:35 | Heikin-Ashi · 1h | sell | META | 2.81 | 0.05 | target is flat |
| 2026-12-21T14:35 | Heikin-Ashi · 1h | sell | AMZN | 4.11 | 0.13 | target is flat |
| 2026-12-21T14:35 | Heikin-Ashi · 1h | sell | AMD | 2.76 | -0.01 | target is flat |
| 2026-12-21T14:35 | Heikin-Ashi · 1h | sell | AAPL | 2.79 | 0.02 | target is flat |
| 2026-12-21T14:35 | Ichimoku · 1h | buy | GOOGL | 4.49 | — | rebalance up |
| 2026-12-21T14:35 | Parabolic SAR · 1h | buy | SOXL | 15.17 | — | entry |
| 2026-12-21T14:35 | Parabolic SAR · 1h | buy | META | 4.39 | — | rebalance up |
| 2026-12-21T14:35 | Parabolic SAR · 1h | buy | AMZN | 4.27 | — | rebalance up |
| 2026-12-21T14:35 | Parabolic SAR · 1h | buy | AMD | 4.33 | — | rebalance up |
| 2026-12-21T14:35 | MACD zero-line · 1h | buy | COIN | 4.01 | — | entry |
| 2026-12-21T14:35 | Triple EMA stack · 1h | buy | UPRO | 3.50 | — | entry |
| 2026-12-21T14:35 | Triple EMA stack · 1h | buy | TECL | 4.28 | — | entry |
| 2026-12-21T14:35 | Triple EMA stack · 1h | buy | SPY | 4.28 | — | entry |
| 2026-12-21T14:35 | EMA 20/50 cross · 1h | buy | TECL | 4.88 | — | entry |
| 2026-12-21T13:30 | Stochastic reversion · 1h | buy | ETH-USD | 2.98 | — | rebalance up |
| 2026-12-21T13:30 | Stochastic reversion · 1h | sell | XRP-USD | 2.98 | -0.02 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-23 14:35:05.000122+00:00 -> 2026-12-21 14:45:05.000122+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
