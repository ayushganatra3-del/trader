# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T20:20:05.000166+00:00 · 110561 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.79 (-23.21%)

Closed trades 371, win rate 40.4%, fees £9.14, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 43785 decisions in 3630 calls, $0.5409 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T20:20 | 4 / 15 / 11 | cash |  |
| Breezy | 2026-12-23T20:20 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-23T20:20 | 7 / 20 / 3 | COIN 77% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.16 | +16.17% | 12 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| CCI reversion | AMZN | 2.38 | +1.99% | 9 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.70 | 20.70 | 0 | — | 7.51 | 2.46 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.17 | 6.17 | 39 | 53.8 | 1.96 | 0.47 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.30 | 3.30 | 91 | 45.1 | 17.31 | 2.36 | -13.58 | 69 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -3.07 | -0.61 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.44 | 3.56 | -4.07 | 216 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.14 | 1.14 | 0 | — | 0.81 | 0.31 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.03 | -0.97 | 0 | — | -3.64 | -0.73 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.69 | -3.31 | 246 | 35.4 | -5.48 | -4.67 | -7.14 | 36 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.95 | -0.41 | -9.40 | 248 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.02 | -4.98 | 0 | — | -5.42 | -0.94 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.66 | -5.34 | 61 | 26.2 | -9.36 | -1.14 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.95 | -1.62 | -12.87 | 58 |
| 20 | Opening range 30m | breakout | 84.19 | -15.81 | 671 | 35.9 | -7.85 | -2.22 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -8.93 | -2.11 | -14.62 | 89 |
| 23 | Daily: Bullish score | daily | 80.60 | -19.40 | 28 | 21.4 | -10.05 | -2.52 | -15.17 | 18 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.38 | -20.62 | 3 | 0.0 | -6.23 | -0.46 | -27.46 | 1 |
| 25 | Trend pullback · 1h | trend | 79.38 | -20.62 | 154 | 20.1 | -13.81 | -5.34 | -14.50 | 43 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -17.75 | -3.69 | -22.73 | 199 |
| 27 | Parabolic SAR · 1h | trend | 74.65 | -25.35 | 305 | 29.5 | -29.73 | -5.20 | -34.88 | 198 |
| 28 | Opening range 15m | breakout | 73.53 | -26.47 | 870 | 33.8 | -16.68 | -4.47 | -18.78 | 647 |
| 29 | VWAP reversion · 1h | reversion | 72.85 | -27.15 | 245 | 40.0 | -21.92 | -3.88 | -22.84 | 127 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.63 | -6.49 | -16.69 | 60 |
| 31 | Keltner breakout · 1h | breakout | 71.08 | -28.92 | 212 | 28.8 | -24.18 | -5.37 | -28.77 | 147 |
| 32 | ADX DI cross · 1h | trend | 70.10 | -29.90 | 372 | 21.8 | -31.37 | -4.85 | -36.22 | 301 |
| 33 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.15 | -6.73 | -15.37 | 96 |
| 34 | Ichimoku · 1h | trend | 68.24 | -31.76 | 150 | 16.0 | -22.57 | -5.44 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.94 | -32.06 | 296 | 29.1 | -28.69 | -5.52 | -35.74 | 191 |
| 36 | Donchian 55/20 · 1h | breakout | 67.75 | -32.25 | 133 | 13.5 | -27.22 | -6.59 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 67.48 | -32.52 | 41 | 14.6 | -31.52 | -3.97 | -37.58 | 34 |
| 38 | Supertrend · 1h | trend | 65.85 | -34.15 | 298 | 24.8 | -29.54 | -4.74 | -33.75 | 201 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.78 | -4.65 | -28.23 | 174 |
| 40 | RSI momentum · 1h | momentum | 64.76 | -35.23 | 270 | 18.9 | -30.28 | -5.64 | -35.58 | 185 |
| 41 | Donchian 20/10 · 1h | breakout | 64.48 | -35.52 | 259 | 23.6 | -32.16 | -5.54 | -37.29 | 176 |
| 42 | Max aggression: 1-day momentum | meta | 62.98 | -37.02 | 48 | 29.2 | -23.64 | -0.51 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 62.68 | -37.31 | 622 | 38.7 | -35.57 | -3.46 | -41.65 | 435 |
| 44 | EMA 20/50 cross · 1h | trend | 61.34 | -38.66 | 185 | 10.8 | -25.26 | -5.25 | -27.76 | 118 |
| 45 | Hold BTC | benchmark | 60.69 | -39.31 | 7 | 14.3 | -42.35 | -4.41 | -49.83 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 59.97 | -40.03 | 790 | 25.9 | -36.18 | -5.37 | -39.48 | 609 |
| 47 | ROC + volume · 1h | momentum | 58.69 | -41.31 | 638 | 29.3 | -33.63 | -5.22 | -40.62 | 315 |
| 48 | Max aggression: 5-day momentum | meta | 57.94 | -42.06 | 38 | 34.2 | -58.13 | -2.26 | -67.77 | 24 |
| 49 | Triple EMA stack · 1h | trend | 57.49 | -42.51 | 251 | 15.1 | -28.24 | -5.59 | -30.71 | 160 |
| 50 | EMA 9/21 cross · 1h | trend | 56.46 | -43.54 | 407 | 15.2 | -29.46 | -5.06 | -34.78 | 275 |
| 51 | OBV trend · 1h | momentum | 55.29 | -44.71 | 478 | 20.1 | -39.72 | -8.23 | -40.84 | 225 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.47 | -7.82 | -59.56 | 628 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.76 | -8.84 | -58.37 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -34.34 | -98.95 | 5394 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.49 | -25.95 | -83.68 | 1351 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.21 | -36.37 | -92.32 | 2256 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.11 | -24.10 | -89.40 | 1802 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.30 | -27.36 | -88.49 | 2140 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.46 | -22.58 | -82.72 | 1739 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.42 | -37.40 | -97.46 | 3259 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.53 | -38.86 | -95.59 | 3218 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.46 | -30.35 | -91.50 | 2195 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.53 | -25.94 | -77.08 | 1477 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -51.43 | -99.71 | 6032 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.19 | -6.62 | -54.04 | 480 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.52 | -26.89 | -90.68 | 2371 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.20 | -32.94 | -93.20 | 2936 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -52.98 | -99.74 | 5750 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.82 | -33.12 | -92.02 | 2097 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.77 | -23.15 | -53.81 | 668 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.72 | -23.99 | -84.25 | 1881 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.97 | -9.90 | -60.06 | 1138 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.01 | -42.79 | -96.07 | 3076 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -39.98 | -4.91 | -41.57 | 206 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.74 | -5.78 | -49.93 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -51.79 | -99.17 | 4908 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.02 | -18.91 | -68.53 | 1230 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.23 | -34.01 | -93.38 | 2629 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.58 | -3.79 | -42.49 | 247 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.15 | -4.15 | -42.19 | 420 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.29 | -26.56 | -82.19 | 1574 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -56.18 | -99.72 | 6169 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.48 | -28.29 | -92.51 | 2422 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.37 | -22.62 | -86.43 | 1910 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.50 | -28.40 | -91.61 | 2064 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -46.30 | -98.36 | 3905 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.51 | -40.73 | -90.57 | 2227 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.94 | -23.33 | -66.05 | 815 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.20 | -16.16 | -64.41 | 1091 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.64 | -16.76 | -86.77 | 1795 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -44.88 | -98.24 | 4247 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -98.62 | -99.90 | 7835 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.03 | -4.34 | -42.06 | 189 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -35.68 | -4.44 | -44.18 | 242 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-23T20:00 | VWAP reversion · 1h | sell | BTC-USD | 18.16 | 0.03 | exit signal |
| 2026-12-23T19:30 | EMA 9/21 cross · 1h | buy | TECL | 1.82 | — | entry signal |
| 2026-12-23T19:25 | Day trade: Stocks in Play ORB | buy | QQQ | 24.22 | — | entry |
| 2026-12-23T19:25 | Day trade: Stocks in Play ORB | sell | TECL | 24.18 | -0.03 | target is flat |
| 2026-12-23T19:10 | Day trade: Stocks in Play ORB | buy | LABU | 24.21 | — | entry |
| 2026-12-23T19:00 | Stochastic reversion · 1h | buy | MSFT | 5.68 | — | entry |
| 2026-12-23T19:00 | Stochastic reversion · 1h | sell | XRP-USD | 5.19 | 0.08 | exit signal |
| 2026-12-23T19:00 | Stochastic reversion · 1h | sell | SOL-USD | 6.20 | 0.02 | exit signal |
| 2026-12-23T19:00 | OBV trend · 1h | buy | DOGE-USD | 2.76 | — | entry signal |
| 2026-12-23T19:00 | OBV trend · 1h | sell | TQQQ | 2.79 | 0.03 | rebalance down |
| 2026-12-23T18:55 | Day trade: Stocks in Play ORB | buy | TECL | 24.21 | — | entry |
| 2026-12-23T18:55 | Day trade: Stocks in Play ORB | sell | QQQ | 24.24 | 0.04 | target is flat |
| 2026-12-23T18:32 | Copy: Insider buying | buy | KOD | 5.68 | — | rebalance up |
| 2026-12-23T18:32 | Copy: Insider buying | sell | JUSH | 11.14 | -1.64 | target is flat |
| 2026-12-23T18:30 | Stochastic reversion · 1h | buy | LABU | 4.80 | — | entry |
| 2026-12-23T18:30 | Stochastic reversion · 1h | sell | COIN | 5.31 | 0.22 | exit signal |
| 2026-12-23T18:30 | RSI momentum · 1h | buy | COIN | 3.59 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | XRP-USD | 4.25 | — | entry |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | UPRO | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | TSLA | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | TECL | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | SOXL | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | NVDA | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | MSFT | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | ETHU | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | TQQQ | 5.73 | 0.04 | rebalance down |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | SPY | 5.67 | 0.01 | rebalance down |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | QQQ | 5.68 | 0.01 | rebalance down |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | PLTR | 5.67 | 0.00 | rebalance down |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | COIN | 5.73 | 0.08 | rebalance down |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | BITX | 5.64 | 0.11 | rebalance down |
| 2026-12-23T18:30 | Parabolic SAR · 1h | buy | TQQQ | 9.29 | — | entry signal |
| 2026-12-23T18:30 | Parabolic SAR · 1h | buy | QQQ | 9.29 | — | entry signal |
| 2026-12-23T18:30 | Parabolic SAR · 1h | buy | NVDA | 9.29 | — | entry signal |
| 2026-12-23T18:30 | Parabolic SAR · 1h | sell | UPRO | 8.33 | 0.10 | rebalance down |
| 2026-12-23T18:30 | Parabolic SAR · 1h | sell | SPY | 9.03 | 0.02 | rebalance down |
| 2026-12-23T18:30 | Parabolic SAR · 1h | sell | ETHU | 5.61 | 0.31 | rebalance down |
| 2026-12-23T18:30 | Parabolic SAR · 1h | sell | BITX | 5.51 | 0.10 | rebalance down |
| 2026-12-23T18:30 | Supertrend · 1h | buy | COIN | 4.38 | — | entry signal |
| 2026-12-23T18:30 | Supertrend · 1h | sell | SQQQ | 3.83 | -0.25 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
