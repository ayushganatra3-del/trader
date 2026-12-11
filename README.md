# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T17:40:05.000148+00:00 · 93294 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.57 (-25.43%)

Closed trades 335, win rate 38.2%, fees £8.43, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, NTZ 12%, BHVN 12%, TEAM 12%, SKYD 12%, CBIO 12%, LRN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-10)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 34.14 · VIX 26.23 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.9, PLTR 4.9, META 4.5, LABU 4.0, COIN 0.8, QQQ 0.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 29940 decisions in 3147 calls, $0.3792 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T17:40 | 7 / 12 / 11 | cash |  |
| Breezy | 2026-12-11T17:40 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-11T17:40 | 6 / 20 / 4 | COIN 61% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.63 | +7.37% | 13 |
| MACD zero-line | UPRO | 1.80 | +1.29% | 3 |
| Z-score reversion | SOXL | 1.77 | +11.00% | 6 |
| Squeeze breakout | AMD | 1.74 | +9.44% | 6 |
| ROC + volume | AMD | 1.70 | +9.46% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.09 | 14.09 | 0 | — | 8.57 | 2.84 | -5.82 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.37 | 12.37 | 48 | 41.7 | 6.34 | 1.24 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.31 | 3.31 | 267 | 32.6 | 11.74 | 3.64 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.34 | 2.34 | 0 | — | -0.29 | 0.05 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.73 | -3.27 | 0 | — | -3.70 | -0.61 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.48 | -5.52 | 0 | — | -8.93 | -2.18 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 94.11 | -5.89 | 77 | 48.1 | 0.80 | 0.31 | -13.09 | 74 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.38 | -7.62 | 211 | 32.2 | -6.59 | -7.54 | -7.21 | 48 |
| 14 | Agent (rotation) | meta | 90.90 | -9.10 | 326 | 33.1 | -2.39 | -0.56 | -8.83 | 235 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.26 | -9.74 | 0 | — | -12.96 | -2.63 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Opening range 30m | breakout | 87.89 | -12.11 | 578 | 35.1 | -1.11 | -0.21 | -10.11 | 506 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 20 | Trend pullback · 1h | trend | 85.87 | -14.13 | 131 | 22.1 | -7.67 | -6.11 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.98 | -15.90 | 60 |
| 23 | Agent (aggressive) | meta | 79.49 | -20.51 | 154 | 40.3 | -5.04 | -1.36 | -11.99 | 96 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.85 | -22.14 | 757 | 32.9 | -12.70 | -3.31 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.25 | -24.75 | 224 | 40.2 | -23.72 | -4.12 | -25.81 | 156 |
| 27 | Agent | meta | 74.57 | -25.43 | 335 | 38.2 | -21.11 | -4.49 | -23.45 | 222 |
| 28 | Connors RSI(2) · 1h | reversion | 72.89 | -27.11 | 280 | 39.6 | -17.01 | -6.90 | -18.07 | 75 |
| 29 | Parabolic SAR · 1h | trend | 72.58 | -27.42 | 274 | 29.9 | -26.17 | -5.49 | -27.33 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.69 | -28.31 | 235 | 33.6 | -22.38 | -9.28 | -22.61 | 59 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.66 | -29.34 | 3 | 0.0 | -22.13 | -2.53 | -29.13 | 1 |
| 32 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 33 | Max aggression: 5-day momentum | meta | 68.60 | -31.40 | 32 | 37.5 | -61.04 | -3.00 | -67.33 | 23 |
| 34 | Keltner breakout · 1h | breakout | 68.56 | -31.44 | 179 | 24.6 | -31.09 | -7.18 | -31.12 | 144 |
| 35 | Donchian 55/20 · 1h | breakout | 68.35 | -31.65 | 116 | 13.8 | -31.57 | -7.87 | -31.86 | 77 |
| 36 | ADX DI cross · 1h | trend | 67.77 | -32.23 | 331 | 21.1 | -41.25 | -7.06 | -41.67 | 303 |
| 37 | Daily: Momentum burst | daily | 64.62 | -35.38 | 39 | 15.4 | -37.26 | -5.08 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.66 | -36.34 | 266 | 21.8 | -40.60 | -6.92 | -40.76 | 214 |
| 39 | Max aggression: 1-day momentum | meta | 62.69 | -37.31 | 41 | 26.8 | -63.74 | -4.17 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.77 | -38.23 | 259 | 24.7 | -36.95 | -9.18 | -36.98 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.37 | -32.03 | 186 |
| 42 | RSI momentum · 1h | momentum | 60.99 | -39.01 | 243 | 16.9 | -39.98 | -8.05 | -40.13 | 182 |
| 43 | Stochastic reversion · 1h | reversion | 60.62 | -39.38 | 530 | 36.8 | -38.38 | -3.90 | -40.32 | 453 |
| 44 | Donchian 20/10 · 1h | breakout | 60.29 | -39.71 | 227 | 19.4 | -38.66 | -7.59 | -39.08 | 181 |
| 45 | EMA 20/50 cross · 1h | trend | 59.89 | -40.11 | 168 | 9.5 | -37.13 | -9.27 | -37.99 | 116 |
| 46 | Hold BTC | benchmark | 59.49 | -40.51 | 7 | 14.3 | -43.76 | -4.94 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 58.41 | -41.59 | 690 | 25.1 | -42.92 | -7.36 | -43.31 | 609 |
| 48 | OBV trend · 1h | momentum | 57.26 | -42.74 | 414 | 19.6 | -42.06 | -9.33 | -42.09 | 201 |
| 49 | Triple EMA stack · 1h | trend | 56.83 | -43.17 | 217 | 14.3 | -39.22 | -8.96 | -39.48 | 146 |
| 50 | ROC + volume · 1h | momentum | 56.69 | -43.31 | 558 | 27.1 | -40.69 | -7.27 | -40.73 | 317 |
| 51 | EMA 9/21 cross · 1h | trend | 55.53 | -44.47 | 368 | 13.9 | -40.83 | -8.31 | -40.95 | 288 |
| 52 | MFI reversion · 1h | reversion | 52.11 | -47.89 | 663 | 32.7 | -40.56 | -5.69 | -43.41 | 193 |
| 53 | MACD cross · 1h | trend | 51.84 | -48.16 | 600 | 22.2 | -54.63 | -8.60 | -55.10 | 502 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.16 | -9.88 | -61.69 | 683 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.34 | -9.27 | -57.98 | 599 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.06 | -37.71 | -99.07 | 5415 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.77 | -29.60 | -84.01 | 1387 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.08 | -40.63 | -93.15 | 2293 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.77 | -26.47 | -90.85 | 1867 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.69 | -30.16 | -89.72 | 2170 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.00 | -25.07 | -85.00 | 1747 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -42.70 | -97.89 | 3349 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.84 | -41.80 | -95.88 | 3187 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.52 | -33.35 | -92.52 | 2158 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.23 | -28.41 | -78.42 | 1473 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.48 | -99.75 | 6315 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.76 | -32.03 | -92.82 | 2443 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.34 | -33.88 | -93.36 | 2949 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.93 | -99.79 | 5916 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.52 | -37.11 | -92.56 | 2153 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.38 | -18.60 | -50.38 | 650 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.70 | -22.93 | -81.94 | 1755 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.52 | -11.09 | -59.77 | 1131 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.62 | -47.05 | -96.63 | 3025 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -24.71 | -3.03 | -33.50 | 207 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.24 | -7.58 | -51.16 | 507 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.73 | -99.24 | 5140 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.70 | -21.05 | -70.02 | 1193 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.19 | -37.61 | -94.22 | 2633 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.66 | -4.78 | -43.60 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.37 | -4.89 | -47.98 | 271 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.49 | -28.65 | -82.54 | 1565 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.25 | -99.76 | 6459 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.19 | -29.37 | -93.35 | 2563 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.51 | -21.31 | -86.76 | 2066 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.01 | -29.31 | -92.01 | 2160 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -47.84 | -98.44 | 4058 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.95 | -43.08 | -90.97 | 2246 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.62 | -26.38 | -65.94 | 749 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.67 | -19.85 | -67.97 | 1087 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.22 | -16.94 | -87.33 | 1870 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.34 | -46.33 | -98.36 | 4441 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -90.58 | -99.92 | 7961 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.48 | -5.30 | -44.92 | 292 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-11T17:30 | MFI reversion · 1h | buy | BITX | 5.07 | — | entry signal |
| 2026-12-11T17:30 | ROC + volume · 1h | buy | SOXL | 14.18 | — | entry signal |
| 2026-12-11T17:30 | Heikin-Ashi · 1h | buy | UPRO | 5.30 | — | entry signal |
| 2026-12-11T17:30 | Heikin-Ashi · 1h | buy | TQQQ | 5.31 | — | entry signal |
| 2026-12-11T17:30 | Heikin-Ashi · 1h | buy | TNA | 5.31 | — | entry signal |
| 2026-12-11T17:30 | Heikin-Ashi · 1h | buy | SPY | 5.31 | — | entry signal |
| 2026-12-11T17:30 | Heikin-Ashi · 1h | buy | SOXL | 5.31 | — | entry signal |
| 2026-12-11T17:30 | Heikin-Ashi · 1h | buy | QQQ | 5.31 | — | entry signal |
| 2026-12-11T17:30 | Heikin-Ashi · 1h | buy | LABU | 5.31 | — | entry signal |
| 2026-12-11T17:30 | Heikin-Ashi · 1h | buy | IWM | 5.31 | — | entry signal |
| 2026-12-11T17:30 | Heikin-Ashi · 1h | buy | AMD | 5.31 | — | entry signal |
| 2026-12-11T17:30 | Heikin-Ashi · 1h | sell | META | 9.34 | 0.01 | rebalance down |
| 2026-12-11T17:30 | Heikin-Ashi · 1h | sell | AMZN | 9.21 | -0.07 | rebalance down |
| 2026-12-11T17:30 | ADX DI cross · 1h | buy | QQQ | 16.95 | — | entry signal |
| 2026-12-11T17:30 | Parabolic SAR · 1h | sell | SQQQ | 17.94 | -0.07 | exit signal |
| 2026-12-11T17:30 | MACD cross · 1h | buy | TQQQ | 1.48 | — | entry signal |
| 2026-12-11T17:30 | MACD cross · 1h | buy | SOL-USD | 5.76 | — | entry |
| 2026-12-11T17:30 | MACD cross · 1h | buy | QQQ | 5.76 | — | entry signal |
| 2026-12-11T17:30 | MACD cross · 1h | sell | SQQQ | 6.53 | -0.21 | exit signal |
| 2026-12-11T17:30 | MACD cross · 1h | sell | ETHU | 6.47 | 0.03 | exit signal |
| 2026-12-11T17:25 | Agent | sell | AMD | 14.87 | -0.05 | selected signal exited |
| 2026-12-11T17:20 | Agent | buy | AMD | 14.93 | — | following Squeeze breakout, ROC + volume |
| 2026-12-11T17:20 | Agent | sell | UPRO | 15.13 | 0.17 | selected signal exited |
| 2026-12-11T17:15 | Agent (aggressive) | sell | UPRO | 39.80 | 0.12 | selected signal exited |
| 2026-12-11T17:15 | MFI reversion · 1h | buy | SPY | 3.08 | — | rebalance up |
| 2026-12-11T17:15 | MFI reversion · 1h | sell | TECL | 5.84 | 0.05 | target is flat |
| 2026-12-11T17:00 | Agent (aggressive) | buy | UPRO | 39.69 | — | following MACD zero-line |
| 2026-12-11T16:50 | MFI reversion · 1h | buy | TECL | 3.46 | — | rebalance up |
| 2026-12-11T16:50 | MFI reversion · 1h | sell | MSFT | 5.76 | -0.01 | target is flat |
| 2026-12-11T16:45 | Day trade: Stocks in Play ORB | sell | GOOGL | 23.09 | -0.14 | target is flat |
| 2026-12-11T16:45 | Agent (aggressive) | sell | TSLA | 39.58 | -0.23 | selected signal exited |
| 2026-12-11T16:45 | Agent | sell | TSLA | 14.87 | -0.09 | selected signal exited |
| 2026-12-11T16:45 | MFI reversion · 1h | buy | TECL | 2.33 | — | entry |
| 2026-12-11T16:40 | Agent (aggressive) | buy | TSLA | 39.81 | — | following MFI reversion |
| 2026-12-11T16:40 | Agent (aggressive) | sell | UPRO | 40.38 | 0.57 | selected signal exited |
| 2026-12-11T16:40 | Agent | buy | TSLA | 14.95 | — | following MFI reversion |
| 2026-12-11T16:40 | Agent | sell | AMD | 14.91 | -0.04 | selected signal exited |
| 2026-12-11T16:35 | Day trade: Stocks in Play ORB | buy | GOOGL | 23.23 | — | entry |
| 2026-12-11T16:35 | ROC + volume · 1h | sell | SQQQ | 14.16 | -0.05 | stop-loss |
| 2026-12-11T16:30 | MFI reversion · 1h | buy | NVDA | 5.80 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 17:40:05.000148+00:00 -> 2026-12-11 17:50:05.000148+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
