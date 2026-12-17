# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T17:10:05.000289+00:00 · 101831 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.76 (-25.24%)

Closed trades 352, win rate 39.5%, fees £8.82, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-17 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-16)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 23.77 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 6.8, PLTR 6.2, META 6.0, AMD 2.4, LABU 1.3, TQQQ 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 27249 decisions in 3060 calls, $0.3466 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T17:10 | 5 / 17 / 8 | cash |  |
| Breezy | 2026-12-17T17:10 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-17T17:10 | 8 / 20 / 2 | ETHU 75% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| VWAP reversion | BITX | 2.14 | +2.02% | 5 |
| MFI reversion | BITX | 2.03 | +8.78% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.67 | 15.67 | 0 | — | 6.04 | 1.89 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.73 | 12.73 | 51 | 41.2 | 7.97 | 1.74 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.89 | 4.89 | 36 | 52.8 | -2.42 | -0.14 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.94 | 3.94 | 284 | 33.1 | 13.50 | 3.91 | -4.07 | 229 |
| 5 | Three white soldiers · 1h | momentum | 103.10 | 3.10 | 35 | 25.7 | 7.35 | 2.14 | -4.14 | 22 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 100.07 | 0.07 | 0 | — | -4.01 | -0.94 | -10.18 | 0 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Copy: Insider buying | copy | 99.93 | -0.07 | 85 | 44.7 | 1.48 | 0.41 | -13.58 | 68 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 99.13 | -0.87 | 0 | — | -0.05 | 0.14 | -11.91 | 1 |
| 11 | Hold SPY | benchmark | 96.74 | -3.26 | 0 | — | -6.19 | -1.36 | -11.08 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.02 | -1.81 | -3.80 | 1 |
| 13 | Agent (rotation) | meta | 95.19 | -4.81 | 353 | 32.6 | -8.08 | -1.37 | -12.37 | 234 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.31 | -6.69 | 57 | 24.6 | -12.78 | -1.73 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 92.96 | -7.04 | 225 | 32.4 | -3.59 | -2.09 | -7.39 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.80 | -7.20 | 0 | — | -8.01 | -1.47 | -14.21 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.35 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -5.93 | -1.75 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.96 | -14.04 | 619 | 35.2 | -4.19 | -1.18 | -10.11 | 504 |
| 20 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -9.41 | -6.19 | -10.56 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 83.50 | -16.50 | 101 | 19.8 | -12.04 | -3.66 | -16.03 | 63 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.82 | -0.83 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -7.68 | -2.18 | -11.73 | 89 |
| 24 | Daily: Bullish score | daily | 78.17 | -21.83 | 27 | 22.2 | -13.88 | -3.62 | -15.75 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.01 | -22.99 | 3 | 0.0 | -9.24 | -0.81 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 76.33 | -23.66 | 288 | 28.8 | -22.92 | -3.74 | -33.28 | 201 |
| 27 | Opening range 15m | breakout | 75.63 | -24.37 | 810 | 32.7 | -14.65 | -3.90 | -18.79 | 661 |
| 28 | Agent | meta | 74.76 | -25.24 | 352 | 39.5 | -20.02 | -4.26 | -23.45 | 216 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 73.98 | -26.02 | 240 | 34.2 | -16.91 | -7.38 | -18.50 | 65 |
| 31 | Connors RSI(2) · 1h | reversion | 71.86 | -28.14 | 294 | 39.5 | -14.08 | -6.95 | -14.08 | 70 |
| 32 | Keltner breakout · 1h | breakout | 71.42 | -28.58 | 183 | 24.6 | -26.39 | -5.53 | -30.36 | 157 |
| 33 | ADX DI cross · 1h | trend | 69.50 | -30.50 | 345 | 20.3 | -37.32 | -5.96 | -41.95 | 304 |
| 34 | Donchian 55/20 · 1h | breakout | 69.28 | -30.72 | 121 | 13.2 | -30.23 | -7.68 | -32.46 | 87 |
| 35 | Ichimoku · 1h | trend | 68.02 | -31.98 | 145 | 14.5 | -25.61 | -6.96 | -26.13 | 91 |
| 36 | Bollinger breakout · 1h | breakout | 66.70 | -33.30 | 266 | 24.8 | -30.91 | -6.13 | -36.69 | 203 |
| 37 | MACD zero-line · 1h | trend | 66.61 | -33.39 | 246 | 21.5 | -24.80 | -4.74 | -30.39 | 179 |
| 38 | Supertrend · 1h | trend | 66.11 | -33.90 | 275 | 21.5 | -31.22 | -4.93 | -37.50 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 65.99 | -34.01 | 45 | 28.9 | -47.68 | -2.14 | -61.17 | 35 |
| 40 | Daily: Momentum burst | daily | 65.72 | -34.28 | 41 | 14.6 | -34.24 | -4.47 | -38.38 | 31 |
| 41 | RSI momentum · 1h | momentum | 64.91 | -35.09 | 252 | 16.7 | -36.70 | -6.65 | -41.41 | 189 |
| 42 | Donchian 20/10 · 1h | breakout | 64.54 | -35.46 | 237 | 19.4 | -32.09 | -5.52 | -37.91 | 187 |
| 43 | Max aggression: 5-day momentum | meta | 63.12 | -36.88 | 36 | 33.3 | -58.51 | -2.43 | -70.02 | 24 |
| 44 | EMA 20/50 cross · 1h | trend | 62.42 | -37.58 | 172 | 9.9 | -33.90 | -7.08 | -37.38 | 115 |
| 45 | Stochastic reversion · 1h | reversion | 62.27 | -37.73 | 594 | 37.7 | -35.41 | -3.47 | -41.73 | 445 |
| 46 | Heikin-Ashi · 1h | trend | 60.16 | -39.84 | 736 | 24.6 | -39.79 | -6.00 | -44.63 | 616 |
| 47 | Hold BTC | benchmark | 59.54 | -40.46 | 7 | 14.3 | -43.27 | -4.73 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 58.84 | -41.16 | 226 | 13.7 | -36.82 | -7.27 | -39.72 | 157 |
| 49 | ROC + volume · 1h | momentum | 58.54 | -41.46 | 586 | 27.1 | -37.27 | -5.43 | -43.41 | 327 |
| 50 | OBV trend · 1h | momentum | 57.16 | -42.84 | 439 | 18.9 | -44.36 | -8.63 | -46.86 | 215 |
| 51 | EMA 9/21 cross · 1h | trend | 56.53 | -43.47 | 384 | 13.5 | -35.40 | -6.33 | -40.41 | 283 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.67 | -8.48 | -61.65 | 668 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.02 | -8.26 | -58.16 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.03 | -35.14 | -99.08 | 5463 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.50 | -24.21 | -83.88 | 1348 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.59 | -36.02 | -92.95 | 2263 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.26 | -23.67 | -89.97 | 1812 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.11 | -28.38 | -89.60 | 2133 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.47 | -22.67 | -84.24 | 1725 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.58 | -38.68 | -97.69 | 3290 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.85 | -39.42 | -95.92 | 3189 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.35 | -31.45 | -92.44 | 2134 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.48 | -27.26 | -79.34 | 1484 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -50.04 | -99.73 | 6124 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -50.33 | -7.06 | -54.81 | 510 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.68 | -28.08 | -92.14 | 2404 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.03 | -32.53 | -93.05 | 2902 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.06 | -99.77 | 5786 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.11 | -35.79 | -92.15 | 2105 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.70 | -20.60 | -52.17 | 646 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.30 | -22.91 | -82.72 | 1828 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.62 | -9.80 | -62.14 | 1156 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.62 | -45.79 | -96.65 | 3051 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.06 | -3.98 | -44.02 | 218 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.71 | -5.46 | -48.15 | 491 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.42 | -99.15 | 4975 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.66 | -20.48 | -70.12 | 1223 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.19 | -37.18 | -94.23 | 2631 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.02 | -3.56 | -45.17 | 267 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.81 | -3.98 | -42.72 | 436 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.35 | -28.53 | -82.60 | 1558 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.73 | -99.74 | 6260 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.52 | -28.13 | -92.64 | 2484 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.28 | -21.59 | -86.55 | 1948 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.28 | -27.79 | -91.64 | 2097 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -45.87 | -98.34 | 3953 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.32 | -38.16 | -90.65 | 2199 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.36 | -28.28 | -67.39 | 811 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.87 | -16.49 | -66.98 | 1088 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.23 | -16.26 | -86.68 | 1812 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -43.75 | -98.24 | 4311 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -95.96 | -99.92 | 7891 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.75 | -4.53 | -42.06 | 199 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.45 | -4.97 | -46.09 | 284 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T17:05 | Agent | sell | BITX | 15.05 | 0.12 | selected signal exited |
| 2026-12-17T17:00 | Agent | buy | BITX | 14.93 | — | following VWAP reversion, MFI reversion |
| 2026-12-17T17:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 1.51 | — | entry |
| 2026-12-17T17:00 | Heikin-Ashi · 1h | sell | BTC-USD | 1.51 | 0.01 | exit signal |
| 2026-12-17T16:55 | Agent | sell | BITX | 14.94 | 0.01 | selected signal exited |
| 2026-12-17T16:50 | Agent | buy | BITX | 14.92 | — | following VWAP reversion, MFI reversion |
| 2026-12-17T16:40 | Volume breakout · 1h | buy | UPRO | 5.23 | — | entry |
| 2026-12-17T16:40 | Volume breakout · 1h | buy | SPY | 5.26 | — | entry |
| 2026-12-17T16:40 | Volume breakout · 1h | buy | QQQ | 5.26 | — | entry |
| 2026-12-17T16:40 | Volume breakout · 1h | buy | PLTR | 5.26 | — | entry |
| 2026-12-17T16:40 | Volume breakout · 1h | buy | MSFT | 5.26 | — | entry |
| 2026-12-17T16:40 | Volume breakout · 1h | buy | GOOGL | 5.26 | — | entry |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | TQQQ | 3.95 | 0.05 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | TECL | 4.02 | 0.07 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | SOXL | 3.97 | 0.05 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | NVDA | 4.00 | 0.06 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | META | 3.90 | 0.02 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | LABU | 3.84 | -0.01 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | ETH-USD | 3.86 | -0.05 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | AMD | 3.99 | 0.06 | rebalance down |
| 2026-12-17T16:35 | Agent (aggressive) | sell | SQQQ | 38.69 | -0.94 | selected signal exited |
| 2026-12-17T16:35 | Agent | sell | SQQQ | 14.64 | -0.36 | selected signal exited |
| 2026-12-17T16:30 | Agent | sell | BITX | 14.95 | 0.01 | selected signal exited |
| 2026-12-17T16:30 | Stochastic reversion · 1h | sell | MSTR | 15.69 | 0.66 | exit signal |
| 2026-12-17T16:30 | Stochastic reversion · 1h | sell | COIN | 15.56 | 0.32 | exit signal |
| 2026-12-17T16:30 | Stochastic reversion · 1h | sell | BITX | 15.57 | 0.42 | exit signal |
| 2026-12-17T16:30 | Ichimoku · 1h | buy | TQQQ | 16.89 | — | entry signal |
| 2026-12-17T16:30 | Ichimoku · 1h | buy | SOXL | 16.94 | — | entry signal |
| 2026-12-17T16:30 | Ichimoku · 1h | buy | QQQ | 16.94 | — | entry signal |
| 2026-12-17T16:30 | MACD zero-line · 1h | buy | LABU | 3.46 | — | rebalance up |
| 2026-12-17T16:30 | MACD zero-line · 1h | sell | SOXL | 3.46 | 0.60 | rebalance down |
| 2026-12-17T16:30 | Triple EMA stack · 1h | buy | BTC-USD | 3.00 | — | entry |
| 2026-12-17T16:30 | Triple EMA stack · 1h | sell | ETH-USD | 3.00 | 0.06 | rebalance down |
| 2026-12-17T16:30 | EMA 20/50 cross · 1h | buy | SOXL | 1.44 | — | entry signal |
| 2026-12-17T16:25 | Agent | buy | BITX | 14.94 | — | following MFI reversion, Three white soldiers |
| 2026-12-17T16:25 | Opening range 30m | buy | TECL | 5.01 | — | entry |
| 2026-12-17T16:25 | Opening range 30m | buy | SOXL | 5.03 | — | entry |
| 2026-12-17T16:25 | Opening range 30m | buy | PLTR | 5.03 | — | entry |
| 2026-12-17T16:25 | Opening range 30m | buy | NVDA | 5.03 | — | entry signal |
| 2026-12-17T16:25 | Opening range 30m | buy | MSFT | 5.03 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 17:10:05.000289+00:00 -> 2026-12-17 17:20:05.000289+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
