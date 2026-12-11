# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T18:10:05.000127+00:00 · 93323 ticks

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

Today: 32529 decisions in 3234 calls, $0.4093 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T18:10 | 5 / 14 / 10 | NVDA 15% |  |
| Breezy | 2026-12-11T18:10 | 0 / 24 / 5 | cash |  |
| Boozy | 2026-12-11T18:10 | 5 / 19 / 5 | COIN 61% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.63 | +7.37% | 13 |
| MFI reversion | TSLA | 2.29 | +3.37% | 4 |
| MACD zero-line | UPRO | 1.80 | +1.29% | 3 |
| Z-score reversion | SOXL | 1.77 | +11.00% | 6 |
| Squeeze breakout | AMD | 1.74 | +9.44% | 6 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.18 | 14.18 | 0 | — | 8.66 | 2.87 | -5.82 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.90 | 12.90 | 48 | 41.7 | 6.84 | 1.32 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.77 | 3.77 | 267 | 32.6 | 12.23 | 3.74 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.50 | 2.50 | 0 | — | -0.13 | 0.09 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.73 | -3.27 | 0 | — | -3.70 | -0.61 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.60 | -5.40 | 0 | — | -8.81 | -2.14 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 94.18 | -5.82 | 77 | 48.1 | 1.00 | 0.34 | -13.09 | 74 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.52 | -7.48 | 211 | 32.2 | -6.45 | -7.29 | -7.21 | 48 |
| 14 | Agent (rotation) | meta | 90.96 | -9.04 | 326 | 33.1 | -2.33 | -0.55 | -8.83 | 235 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.26 | -9.74 | 0 | — | -12.96 | -2.63 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Opening range 30m | breakout | 88.17 | -11.83 | 578 | 35.1 | -0.74 | -0.11 | -10.11 | 506 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 20 | Trend pullback · 1h | trend | 85.76 | -14.24 | 131 | 22.1 | -7.79 | -6.07 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.98 | -15.90 | 60 |
| 23 | Agent (aggressive) | meta | 79.49 | -20.51 | 154 | 40.3 | -6.05 | -1.63 | -11.99 | 96 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 78.10 | -21.90 | 757 | 32.9 | -12.38 | -3.20 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 224 | 40.2 | -23.62 | -4.10 | -25.81 | 156 |
| 27 | Agent | meta | 74.57 | -25.43 | 335 | 38.2 | -21.23 | -4.52 | -23.45 | 222 |
| 28 | Connors RSI(2) · 1h | reversion | 72.80 | -27.20 | 280 | 39.6 | -17.10 | -6.95 | -18.07 | 75 |
| 29 | Parabolic SAR · 1h | trend | 72.62 | -27.38 | 274 | 29.9 | -26.13 | -5.48 | -27.33 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.73 | -28.27 | 235 | 33.6 | -22.41 | -9.26 | -22.68 | 59 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.88 | -29.12 | 3 | 0.0 | -21.89 | -2.50 | -29.13 | 1 |
| 32 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 33 | Keltner breakout · 1h | breakout | 68.60 | -31.40 | 179 | 24.6 | -30.82 | -7.12 | -30.89 | 143 |
| 34 | Donchian 55/20 · 1h | breakout | 68.31 | -31.70 | 116 | 13.8 | -31.62 | -7.89 | -31.86 | 77 |
| 35 | Max aggression: 5-day momentum | meta | 68.26 | -31.74 | 32 | 37.5 | -61.23 | -3.02 | -67.33 | 23 |
| 36 | ADX DI cross · 1h | trend | 67.80 | -32.20 | 331 | 21.1 | -41.23 | -7.05 | -41.67 | 303 |
| 37 | Daily: Momentum burst | daily | 64.54 | -35.46 | 39 | 15.4 | -37.34 | -5.10 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.61 | -36.39 | 266 | 21.8 | -39.70 | -6.70 | -40.12 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 62.38 | -37.62 | 41 | 26.8 | -63.92 | -4.19 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.80 | -38.20 | 259 | 24.7 | -36.91 | -9.17 | -36.98 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.37 | -32.03 | 186 |
| 42 | RSI momentum · 1h | momentum | 60.95 | -39.05 | 243 | 16.9 | -40.02 | -8.06 | -40.13 | 182 |
| 43 | Stochastic reversion · 1h | reversion | 60.86 | -39.14 | 531 | 36.7 | -38.16 | -3.87 | -40.32 | 453 |
| 44 | Donchian 20/10 · 1h | breakout | 60.24 | -39.76 | 227 | 19.4 | -38.76 | -7.61 | -39.14 | 181 |
| 45 | EMA 20/50 cross · 1h | trend | 59.93 | -40.07 | 168 | 9.5 | -37.09 | -9.25 | -37.99 | 116 |
| 46 | Hold BTC | benchmark | 59.60 | -40.40 | 7 | 14.3 | -43.66 | -4.92 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 58.56 | -41.44 | 690 | 25.1 | -42.69 | -7.32 | -43.18 | 609 |
| 48 | OBV trend · 1h | momentum | 57.29 | -42.71 | 414 | 19.6 | -41.32 | -9.14 | -41.58 | 200 |
| 49 | ROC + volume · 1h | momentum | 56.93 | -43.07 | 558 | 27.1 | -40.32 | -7.18 | -40.63 | 316 |
| 50 | Triple EMA stack · 1h | trend | 56.87 | -43.13 | 217 | 14.3 | -39.23 | -8.97 | -39.48 | 146 |
| 51 | EMA 9/21 cross · 1h | trend | 55.51 | -44.49 | 368 | 13.9 | -40.93 | -8.34 | -41.00 | 288 |
| 52 | MFI reversion · 1h | reversion | 52.24 | -47.77 | 663 | 32.7 | -40.35 | -5.65 | -43.41 | 195 |
| 53 | MACD cross · 1h | trend | 52.04 | -47.96 | 600 | 22.2 | -54.45 | -8.56 | -55.10 | 503 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.06 | -9.86 | -61.69 | 684 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.21 | -9.23 | -57.98 | 599 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.05 | -37.71 | -99.06 | 5415 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.72 | -29.50 | -84.01 | 1389 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.06 | -40.46 | -93.15 | 2297 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.73 | -26.43 | -90.85 | 1868 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.67 | -30.17 | -89.74 | 2173 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.00 | -25.07 | -85.00 | 1747 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -42.64 | -97.90 | 3353 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.82 | -41.63 | -95.88 | 3189 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.52 | -33.34 | -92.53 | 2163 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.22 | -28.40 | -78.42 | 1474 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.45 | -99.75 | 6314 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.68 | -31.90 | -92.78 | 2441 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.34 | -33.88 | -93.36 | 2949 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.89 | -99.78 | 5920 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.51 | -37.09 | -92.56 | 2155 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.49 | -18.63 | -50.49 | 651 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.85 | -23.01 | -82.08 | 1760 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.37 | -11.05 | -59.77 | 1134 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.61 | -46.94 | -96.62 | 3034 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -26.50 | -3.25 | -34.31 | 205 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.07 | -7.55 | -51.16 | 508 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.65 | -99.24 | 5140 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.56 | -20.95 | -69.98 | 1192 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.13 | -37.44 | -94.19 | 2631 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.48 | -4.75 | -43.60 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.80 | -4.80 | -47.98 | 270 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.35 | -28.53 | -82.48 | 1564 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.21 | -99.76 | 6462 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.18 | -29.36 | -93.35 | 2563 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.52 | -21.29 | -86.77 | 2066 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.94 | -29.28 | -91.96 | 2147 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -47.85 | -98.44 | 4058 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.95 | -43.04 | -91.01 | 2248 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.72 | -26.51 | -66.03 | 750 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.57 | -19.77 | -67.97 | 1089 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.19 | -16.93 | -87.29 | 1875 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.34 | -46.33 | -98.36 | 4444 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -91.08 | -99.92 | 7978 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.31 | -5.27 | -44.92 | 292 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-11T18:00 | Stochastic reversion · 1h | sell | BTC-USD | 2.60 | -0.00 | exit signal |
| 2026-12-11T18:00 | MACD cross · 1h | buy | DOGE-USD | 3.14 | — | entry signal |
| 2026-12-11T18:00 | MACD cross · 1h | sell | BTC-USD | 3.14 | 0.00 | rebalance down |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 18:10:05.000127+00:00 -> 2026-12-11 18:20:05.000127+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
