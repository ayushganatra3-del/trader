# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T01:47:05.000130+00:00 · 100917 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.97 (-25.03%)

Closed trades 348, win rate 39.1%, fees £8.76, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-16 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-16)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 32.04 · VIX 25.40 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 6.8, PLTR 6.2, META 6.0, AMD 2.4, LABU 1.3, TQQQ 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 1590 decisions in 318 calls, $0.0222 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T01:47 | 3 / 2 / 0 | DOGE-USD 16% |  |
| Breezy | 2026-12-17T01:47 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-17T01:47 | 5 / 0 / 0 | ETH-USD 79% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| MFI reversion | BITX | 2.00 | +9.64% | 8 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.77 | 14.77 | 0 | — | 4.84 | 1.66 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 11.26 | 2.16 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 102.44 | 2.44 | 36 | 52.8 | -2.94 | -0.23 | -20.83 | 25 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 11.17 | 3.38 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.23 | -0.77 | 0 | — | -5.46 | -1.24 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.13 | -1.87 | 0 | — | -1.44 | -0.14 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 95.62 | -4.38 | 85 | 44.7 | -2.64 | -0.24 | -13.58 | 67 |
| 10 | Three white soldiers · 1h | momentum | 95.52 | -4.48 | 35 | 25.7 | -0.66 | -0.45 | -4.14 | 22 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.77 | -2.60 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.94 | -6.06 | 0 | — | -9.89 | -2.39 | -11.08 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 90.87 | -9.13 | 223 | 31.8 | -6.64 | -5.18 | -7.89 | 45 |
| 14 | Agent (rotation) | meta | 90.45 | -9.55 | 349 | 32.1 | -12.68 | -2.54 | -12.91 | 212 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.06 | -9.94 | 0 | — | -11.36 | -2.27 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.52 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.29 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.13 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.07 | -14.93 | 619 | 35.2 | -5.36 | -1.55 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 84.87 | -15.13 | 135 | 22.2 | -10.99 | -7.86 | -11.14 | 24 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.21 | -1.21 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 80.62 | -19.38 | 101 | 19.8 | -15.21 | -4.85 | -16.19 | 65 |
| 23 | Daily: Bullish score | daily | 79.32 | -20.68 | 27 | 22.2 | -14.97 | -3.77 | -15.43 | 18 |
| 24 | Agent (aggressive) | meta | 79.26 | -20.74 | 160 | 40.6 | -5.52 | -1.50 | -11.73 | 92 |
| 25 | Agent | meta | 74.97 | -25.03 | 348 | 39.1 | -19.37 | -4.06 | -23.45 | 214 |
| 26 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.10 | -3.87 | -24.36 | 138 |
| 27 | Opening range 15m | breakout | 74.28 | -25.72 | 808 | 32.8 | -16.15 | -4.42 | -18.78 | 639 |
| 28 | Copy: Cathie Wood (ARKK) | copy | 73.59 | -26.41 | 3 | 0.0 | -15.71 | -1.67 | -27.46 | 1 |
| 29 | Connors RSI(2) · 1h | reversion | 73.07 | -26.93 | 293 | 39.6 | -12.63 | -6.36 | -13.91 | 70 |
| 30 | Volume breakout · 1h | breakout | 71.99 | -28.01 | 239 | 33.9 | -19.33 | -8.40 | -19.42 | 52 |
| 31 | Parabolic SAR · 1h | trend | 69.74 | -30.26 | 288 | 28.8 | -30.46 | -6.40 | -33.64 | 194 |
| 32 | Keltner breakout · 1h | breakout | 68.32 | -31.68 | 182 | 24.7 | -31.43 | -7.07 | -32.57 | 133 |
| 33 | Donchian 55/20 · 1h | breakout | 68.06 | -31.94 | 120 | 13.3 | -32.00 | -8.27 | -32.84 | 79 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.34 | -7.07 | -27.43 | 92 |
| 35 | ADX DI cross · 1h | trend | 65.26 | -34.74 | 345 | 20.3 | -41.58 | -7.25 | -42.98 | 287 |
| 36 | Daily: Momentum burst | daily | 64.76 | -35.24 | 40 | 15.0 | -37.01 | -4.97 | -37.69 | 31 |
| 37 | Max aggression: 1-day momentum | meta | 62.32 | -37.68 | 45 | 28.9 | -56.82 | -3.31 | -61.17 | 35 |
| 38 | Supertrend · 1h | trend | 62.03 | -37.97 | 274 | 21.5 | -35.29 | -6.04 | -37.87 | 189 |
| 39 | Bollinger breakout · 1h | breakout | 61.30 | -38.70 | 266 | 24.8 | -36.13 | -8.81 | -37.53 | 189 |
| 40 | MACD zero-line · 1h | trend | 60.70 | -39.30 | 246 | 21.5 | -29.26 | -6.72 | -30.05 | 170 |
| 41 | Max aggression: 5-day momentum | meta | 59.60 | -40.40 | 36 | 33.3 | -66.76 | -3.51 | -70.70 | 24 |
| 42 | Stochastic reversion · 1h | reversion | 59.43 | -40.57 | 580 | 36.2 | -39.54 | -4.18 | -41.91 | 447 |
| 43 | RSI momentum · 1h | momentum | 59.17 | -40.83 | 252 | 16.7 | -39.54 | -7.87 | -39.82 | 178 |
| 44 | EMA 20/50 cross · 1h | trend | 59.05 | -40.95 | 172 | 9.9 | -37.88 | -8.82 | -38.16 | 113 |
| 45 | Donchian 20/10 · 1h | breakout | 59.04 | -40.96 | 237 | 19.4 | -37.19 | -7.20 | -38.87 | 175 |
| 46 | Hold BTC | benchmark | 58.17 | -41.83 | 7 | 14.3 | -45.04 | -5.06 | -51.56 | 1 |
| 47 | Triple EMA stack · 1h | trend | 55.57 | -44.43 | 226 | 13.7 | -40.84 | -8.28 | -41.00 | 150 |
| 48 | Heikin-Ashi · 1h | trend | 55.50 | -44.50 | 734 | 24.4 | -44.62 | -7.71 | -45.39 | 617 |
| 49 | OBV trend · 1h | momentum | 54.06 | -45.94 | 439 | 18.9 | -45.74 | -9.68 | -45.74 | 205 |
| 50 | ROC + volume · 1h | momentum | 53.74 | -46.26 | 582 | 26.6 | -42.94 | -7.78 | -44.43 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 53.19 | -46.81 | 383 | 13.3 | -41.94 | -8.38 | -42.90 | 278 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.39 | -9.95 | -62.57 | 674 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.70 | -9.17 | -57.19 | 599 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.10 | -37.32 | -99.12 | 5457 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.61 | -27.76 | -84.28 | 1380 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.81 | -37.17 | -93.08 | 2266 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.00 | -25.28 | -90.42 | 1827 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.50 | -29.28 | -89.85 | 2134 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.82 | -22.82 | -84.34 | 1708 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.70 | -39.70 | -97.78 | 3292 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.00 | -39.28 | -96.10 | 3179 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.89 | -29.58 | -92.00 | 2087 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.73 | -27.05 | -79.67 | 1471 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -50.20 | -99.75 | 6218 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.03 | -8.41 | -55.42 | 506 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.15 | -29.91 | -92.38 | 2385 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.94 | -31.21 | -93.00 | 2904 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -53.50 | -99.78 | 5820 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.24 | -35.32 | -92.37 | 2116 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.40 | -21.12 | -52.40 | 645 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.82 | -23.29 | -83.26 | 1793 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -62.00 | -11.91 | -62.84 | 1166 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.58 | -42.48 | -96.67 | 3019 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.29 | -4.77 | -39.23 | 224 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.40 | -6.89 | -48.48 | 495 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -49.97 | -99.20 | 5048 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.75 | -20.33 | -70.40 | 1202 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.18 | -35.42 | -94.34 | 2606 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.18 | -4.69 | -42.17 | 434 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.68 | -4.74 | -45.17 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.54 | -28.19 | -82.82 | 1544 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -54.97 | -99.76 | 6318 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.93 | -28.57 | -93.04 | 2513 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.92 | -22.07 | -87.08 | 2003 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.82 | -28.83 | -91.99 | 2128 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -45.05 | -98.40 | 4004 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.72 | -39.27 | -90.98 | 2210 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.36 | -26.45 | -66.88 | 781 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.56 | -18.87 | -67.49 | 1069 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.99 | -16.53 | -87.33 | 1861 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -43.00 | -98.33 | 4368 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -82.24 | -99.92 | 7867 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.81 | -5.43 | -42.17 | 201 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.82 | -5.11 | -45.78 | 285 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T01:00 | Stochastic reversion · 1h | sell | ETH-USD | 2.67 | 0.09 | exit signal |
| 2026-12-17T01:00 | Stochastic reversion · 1h | sell | BTC-USD | 2.84 | 0.08 | exit signal |
| 2026-12-16T23:00 | Stochastic reversion · 1h | sell | DOGE-USD | 2.81 | 0.05 | exit signal |
| 2026-12-16T23:00 | VWAP reversion · 1h | sell | XRP-USD | 18.47 | 0.14 | exit signal |
| 2026-12-16T23:00 | VWAP reversion · 1h | sell | DOGE-USD | 18.48 | 0.09 | exit signal |
| 2026-12-16T21:00 | VWAP reversion · 1h | sell | ETH-USD | 18.64 | 0.42 | exit signal |
| 2026-12-16T20:55 | Day trade: Stocks in Play ORB | sell | TECL | 22.78 | 0.32 | target is flat |
| 2026-12-16T20:55 | Day trade: Stocks in Play ORB | sell | SOXL | 23.16 | 0.70 | target is flat |
| 2026-12-16T20:55 | Day trade: Stocks in Play ORB | sell | BITX | 22.49 | -0.01 | target is flat |
| 2026-12-16T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | TQQQ | 88.23 | -0.20 | target is flat |
| 2026-12-16T20:55 | Agent (aggressive) | sell | SQQQ | 79.26 | -0.85 | selected signal exited |
| 2026-12-16T20:55 | Agent | sell | SQQQ | 29.80 | -0.35 | selected signal exited |
| 2026-12-16T20:55 | Opening range 30m | sell | UPRO | 12.28 | 0.23 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | TNA | 11.57 | 0.11 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | SPY | 12.15 | 0.07 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | MSFT | 12.16 | -0.02 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | LABU | 12.29 | 0.21 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | IWM | 12.12 | 0.03 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | GOOGL | 12.20 | 0.10 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | UPRO | 8.36 | 0.16 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | TNA | 10.58 | 0.04 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | SPY | 8.27 | 0.05 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | MSFT | 8.18 | -0.05 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | LABU | 8.28 | 0.16 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | IWM | 10.60 | 0.04 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | GOOGL | 8.32 | 0.07 | end-of-day flatten |
| 2026-12-16T20:35 | Opening range 30m | buy | MSFT | 10.21 | — | rebalance up |
| 2026-12-16T20:35 | Opening range 30m | sell | AAPL | 10.51 | -0.04 | stop-loss |
| 2026-12-16T20:35 | Opening range 15m | buy | TNA | 4.66 | — | rebalance up |
| 2026-12-16T20:35 | Opening range 15m | sell | AAPL | 8.18 | -0.05 | stop-loss |
| 2026-12-16T20:30 | Agent (rotation) | buy | SOXL | 7.57 | — | entry |
| 2026-12-16T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | TQQQ | 88.43 | — | entry |
| 2026-12-16T20:30 | Stochastic reversion · 1h | sell | LABU | 3.56 | 0.03 | exit signal |
| 2026-12-16T20:30 | Three white soldiers · 1h | buy | SOXL | 24.04 | — | entry signal |
| 2026-12-16T20:30 | Bollinger breakout · 1h | buy | SOXL | 15.46 | — | entry signal |
| 2026-12-16T20:30 | Donchian 20/10 · 1h | buy | SOXL | 14.02 | — | entry signal |
| 2026-12-16T20:30 | OBV trend · 1h | buy | PLTR | 13.58 | — | entry signal |
| 2026-12-16T20:30 | OBV trend · 1h | buy | AMD | 13.58 | — | entry signal |
| 2026-12-16T20:30 | RSI momentum · 1h | buy | SOXL | 14.56 | — | entry signal |
| 2026-12-16T20:30 | RSI momentum · 1h | buy | PLTR | 14.97 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 01:47:05.000130+00:00 -> 2026-12-17 01:57:05.000130+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
