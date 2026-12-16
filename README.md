# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T23:50:05.000138+00:00 · 100801 ticks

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
| Copy: Insider buying | 2026-12-16 | FLG 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-16)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 30.42 · VIX 23.45 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 6.8, PLTR 6.2, META 6.0, AMD 2.4, LABU 1.3, TQQQ 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 50124 decisions in 4251 calls, $0.6207 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T23:50 | 1 / 4 / 0 | DOGE-USD 23% |  |
| Breezy | 2026-12-16T23:50 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-16T23:50 | 5 / 0 / 0 | DOGE-USD 69% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| CCI reversion | SQQQ | 2.44 | +9.20% | 12 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| RSI(14) reversion | ETHU | 1.93 | +7.47% | 7 |
| Z-score reversion | ETHU | 1.93 | +8.36% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.82 | 14.82 | 0 | — | 4.84 | 1.67 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 11.26 | 2.18 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 102.44 | 2.44 | 36 | 52.8 | -2.94 | -0.23 | -20.83 | 25 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 11.17 | 3.41 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.27 | -0.73 | 0 | — | -5.46 | -1.25 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.17 | -1.83 | 0 | — | -1.44 | -0.14 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 95.66 | -4.34 | 85 | 44.7 | -2.64 | -0.24 | -13.58 | 67 |
| 10 | Three white soldiers · 1h | momentum | 95.54 | -4.46 | 35 | 25.7 | -0.66 | -0.45 | -4.14 | 22 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.77 | -2.62 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.98 | -6.02 | 0 | — | -9.89 | -2.41 | -11.08 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 90.87 | -9.13 | 223 | 31.8 | -6.64 | -5.23 | -7.89 | 45 |
| 14 | Agent (rotation) | meta | 90.47 | -9.53 | 349 | 32.1 | -12.68 | -2.56 | -12.91 | 212 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.10 | -9.90 | 0 | — | -11.36 | -2.29 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.35 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.13 | -2.57 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.07 | -14.93 | 619 | 35.2 | -5.36 | -1.57 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 84.88 | -15.12 | 135 | 22.2 | -10.99 | -7.93 | -11.14 | 24 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.21 | -1.22 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 80.63 | -19.37 | 101 | 19.8 | -15.21 | -4.90 | -16.19 | 65 |
| 23 | Daily: Bullish score | daily | 79.33 | -20.67 | 27 | 22.2 | -14.97 | -3.80 | -15.43 | 18 |
| 24 | Agent (aggressive) | meta | 79.26 | -20.74 | 160 | 40.6 | -5.52 | -1.52 | -11.73 | 92 |
| 25 | Agent | meta | 74.97 | -25.03 | 348 | 39.1 | -19.37 | -4.10 | -23.45 | 214 |
| 26 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.16 | -3.91 | -24.36 | 138 |
| 27 | Opening range 15m | breakout | 74.28 | -25.72 | 808 | 32.8 | -16.15 | -4.46 | -18.78 | 639 |
| 28 | Copy: Cathie Wood (ARKK) | copy | 73.62 | -26.38 | 3 | 0.0 | -15.71 | -1.69 | -27.46 | 1 |
| 29 | Connors RSI(2) · 1h | reversion | 73.08 | -26.92 | 293 | 39.6 | -12.63 | -6.42 | -13.91 | 70 |
| 30 | Volume breakout · 1h | breakout | 72.00 | -28.00 | 239 | 33.9 | -19.33 | -8.48 | -19.42 | 52 |
| 31 | Parabolic SAR · 1h | trend | 69.76 | -30.24 | 288 | 28.8 | -30.46 | -6.46 | -33.64 | 194 |
| 32 | Keltner breakout · 1h | breakout | 68.33 | -31.67 | 182 | 24.7 | -31.43 | -7.14 | -32.57 | 133 |
| 33 | Donchian 55/20 · 1h | breakout | 68.08 | -31.92 | 120 | 13.3 | -32.00 | -8.35 | -32.84 | 79 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.38 | -7.15 | -27.53 | 91 |
| 35 | ADX DI cross · 1h | trend | 65.28 | -34.72 | 345 | 20.3 | -41.78 | -7.37 | -42.98 | 286 |
| 36 | Daily: Momentum burst | daily | 64.77 | -35.23 | 40 | 15.0 | -37.01 | -5.01 | -37.69 | 31 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -56.82 | -3.33 | -61.17 | 35 |
| 38 | Supertrend · 1h | trend | 62.06 | -37.94 | 274 | 21.5 | -35.29 | -6.09 | -37.87 | 189 |
| 39 | Bollinger breakout · 1h | breakout | 61.31 | -38.69 | 266 | 24.8 | -36.13 | -8.90 | -37.53 | 189 |
| 40 | MACD zero-line · 1h | trend | 60.72 | -39.28 | 246 | 21.5 | -29.26 | -6.78 | -30.05 | 170 |
| 41 | Max aggression: 5-day momentum ⏸ | meta | 59.60 | -40.40 | 36 | 33.3 | -66.76 | -3.54 | -70.70 | 24 |
| 42 | Stochastic reversion · 1h | reversion | 59.33 | -40.67 | 578 | 36.0 | -39.69 | -4.24 | -41.91 | 447 |
| 43 | RSI momentum · 1h | momentum | 59.20 | -40.80 | 252 | 16.7 | -39.54 | -7.94 | -39.82 | 178 |
| 44 | EMA 20/50 cross · 1h | trend | 59.07 | -40.94 | 172 | 9.9 | -37.87 | -8.90 | -38.16 | 113 |
| 45 | Donchian 20/10 · 1h | breakout | 59.06 | -40.94 | 237 | 19.4 | -37.19 | -7.27 | -38.87 | 175 |
| 46 | Hold BTC | benchmark | 56.62 | -43.38 | 7 | 14.3 | -46.66 | -5.43 | -51.56 | 1 |
| 47 | Triple EMA stack · 1h | trend | 55.58 | -44.42 | 226 | 13.7 | -40.87 | -8.37 | -41.04 | 150 |
| 48 | Heikin-Ashi · 1h | trend | 55.52 | -44.48 | 734 | 24.4 | -44.86 | -7.85 | -45.39 | 617 |
| 49 | OBV trend · 1h | momentum | 54.08 | -45.92 | 439 | 18.9 | -45.98 | -9.82 | -45.98 | 206 |
| 50 | ROC + volume · 1h | momentum | 53.76 | -46.24 | 582 | 26.6 | -42.94 | -7.85 | -44.43 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 53.21 | -46.79 | 383 | 13.3 | -41.84 | -8.43 | -42.80 | 278 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.50 | -10.10 | -62.55 | 674 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.80 | -9.30 | -57.19 | 599 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.12 | -39.44 | -99.12 | 5453 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.02 | -30.05 | -84.39 | 1384 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.93 | -40.02 | -93.12 | 2264 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.25 | -26.70 | -90.47 | 1829 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.72 | -30.98 | -89.93 | 2135 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.84 | -23.29 | -84.34 | 1707 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.74 | -42.65 | -97.80 | 3291 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.06 | -42.23 | -96.11 | 3178 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.95 | -31.15 | -91.96 | 2082 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.05 | -28.68 | -79.82 | 1471 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -53.91 | -99.75 | 6220 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.11 | -8.53 | -55.28 | 503 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.30 | -31.67 | -92.41 | 2383 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.94 | -32.13 | -93.00 | 2901 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.13 | -99.78 | 5822 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.33 | -37.00 | -92.42 | 2119 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.33 | -21.43 | -52.40 | 645 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.97 | -24.12 | -83.26 | 1788 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -62.05 | -12.08 | -62.77 | 1164 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.64 | -46.30 | -96.70 | 3019 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.04 | -3.85 | -36.15 | 212 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.60 | -7.01 | -48.35 | 494 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -53.58 | -99.21 | 5052 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.98 | -21.02 | -70.40 | 1198 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.27 | -37.63 | -94.36 | 2603 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.31 | -4.75 | -42.39 | 439 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.04 | -4.84 | -45.17 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.69 | -29.36 | -82.86 | 1540 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.72 | -99.76 | 6320 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.93 | -29.34 | -93.04 | 2513 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.91 | -22.49 | -87.08 | 2002 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.84 | -29.64 | -92.00 | 2128 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -47.69 | -98.41 | 4007 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.87 | -42.98 | -90.99 | 2211 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.67 | -27.77 | -66.98 | 779 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.56 | -20.22 | -67.83 | 1072 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.04 | -16.80 | -87.37 | 1866 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -45.39 | -98.33 | 4372 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.46 | -99.92 | 7863 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.12 | -5.54 | -42.17 | 201 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.04 | -5.39 | -45.78 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-16T20:30 | ROC + volume · 1h | sell | TSLA | 4.79 | -0.01 | exit signal |
| 2026-12-16T20:30 | ADX DI cross · 1h | buy | NVDA | 15.24 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 23:50:05.000138+00:00 -> 2026-12-17 00:00:05.000138+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
