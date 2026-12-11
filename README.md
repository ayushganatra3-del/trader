# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T19:40:05.000120+00:00 · 93413 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.65 (-25.35%)

Closed trades 336, win rate 38.4%, fees £8.44, max drawdown -26.28%.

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

Today: 40635 decisions in 3504 calls, $0.5039 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T19:40 | 5 / 15 / 11 | cash |  |
| Breezy | 2026-12-11T19:40 | 0 / 25 / 6 | cash |  |
| Boozy | 2026-12-11T19:40 | 4 / 25 / 2 | COIN 50% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.63 | +7.37% | 13 |
| MFI reversion | TSLA | 2.40 | +3.66% | 4 |
| MACD zero-line | UPRO | 1.80 | +1.29% | 3 |
| Z-score reversion | SOXL | 1.77 | +11.00% | 6 |
| Squeeze breakout | AMD | 1.74 | +9.44% | 6 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.35 | 14.35 | 0 | — | 8.76 | 2.91 | -5.82 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.15 | 12.15 | 48 | 41.7 | 6.07 | 1.20 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.53 | 3.53 | 268 | 32.8 | 11.94 | 3.68 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.42 | 2.42 | 0 | — | -0.27 | 0.06 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.38 | -2.62 | 0 | — | -3.10 | -0.48 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.43 | -5.57 | 0 | — | -9.02 | -2.21 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 93.03 | -6.97 | 80 | 46.2 | 0.08 | 0.19 | -13.09 | 74 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.07 | -7.93 | 211 | 32.2 | -6.92 | -8.02 | -7.39 | 48 |
| 14 | Agent (rotation) | meta | 90.62 | -9.38 | 329 | 32.8 | -2.63 | -0.63 | -8.97 | 235 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.06 | -9.94 | 0 | — | -13.19 | -2.69 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Opening range 30m | breakout | 87.56 | -12.44 | 580 | 35.0 | -1.30 | -0.27 | -10.11 | 506 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 20 | Trend pullback · 1h | trend | 85.94 | -14.06 | 131 | 22.1 | -7.61 | -6.13 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.09 | -4.90 | -15.80 | 59 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -6.05 | -1.63 | -11.99 | 96 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.59 | -22.41 | 759 | 32.8 | -12.85 | -3.35 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.12 | -24.88 | 224 | 40.2 | -24.16 | -4.23 | -26.02 | 158 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -21.23 | -4.52 | -23.45 | 222 |
| 28 | Connors RSI(2) · 1h | reversion | 73.00 | -27.00 | 281 | 39.9 | -16.91 | -6.85 | -18.07 | 75 |
| 29 | Parabolic SAR · 1h | trend | 72.60 | -27.40 | 274 | 29.9 | -26.16 | -5.48 | -27.33 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.71 | -28.29 | 235 | 33.6 | -22.37 | -9.27 | -22.61 | 59 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.53 | -29.46 | 3 | 0.0 | -22.31 | -2.56 | -29.13 | 1 |
| 32 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 33 | Max aggression: 5-day momentum | meta | 68.82 | -31.18 | 32 | 37.5 | -60.94 | -3.00 | -67.33 | 23 |
| 34 | Keltner breakout · 1h | breakout | 68.58 | -31.43 | 179 | 24.6 | -31.08 | -7.18 | -31.13 | 144 |
| 35 | Donchian 55/20 · 1h | breakout | 68.42 | -31.58 | 116 | 13.8 | -31.51 | -7.86 | -31.86 | 77 |
| 36 | ADX DI cross · 1h | trend | 67.72 | -32.28 | 333 | 21.0 | -41.37 | -7.09 | -41.69 | 303 |
| 37 | Daily: Momentum burst | daily | 64.68 | -35.32 | 39 | 15.4 | -37.22 | -5.08 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.73 | -36.27 | 266 | 21.8 | -39.61 | -6.68 | -40.12 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 62.89 | -37.11 | 41 | 26.8 | -63.64 | -4.16 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.79 | -38.21 | 259 | 24.7 | -36.94 | -9.18 | -36.99 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.37 | -32.03 | 186 |
| 42 | RSI momentum · 1h | momentum | 61.06 | -38.94 | 243 | 16.9 | -39.93 | -8.04 | -40.13 | 182 |
| 43 | Stochastic reversion · 1h | reversion | 60.59 | -39.41 | 531 | 36.7 | -38.49 | -3.92 | -40.32 | 454 |
| 44 | Donchian 20/10 · 1h | breakout | 60.35 | -39.65 | 227 | 19.4 | -38.39 | -7.52 | -38.87 | 180 |
| 45 | EMA 20/50 cross · 1h | trend | 59.99 | -40.01 | 168 | 9.5 | -37.04 | -9.22 | -37.99 | 116 |
| 46 | Hold BTC | benchmark | 59.31 | -40.69 | 7 | 14.3 | -44.00 | -4.97 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 58.18 | -41.83 | 695 | 24.9 | -43.11 | -7.39 | -43.23 | 612 |
| 48 | OBV trend · 1h | momentum | 57.28 | -42.72 | 414 | 19.6 | -42.04 | -9.33 | -42.08 | 201 |
| 49 | Triple EMA stack · 1h | trend | 56.85 | -43.15 | 217 | 14.3 | -39.21 | -8.96 | -39.48 | 146 |
| 50 | ROC + volume · 1h | momentum | 56.80 | -43.20 | 559 | 27.2 | -40.50 | -7.23 | -40.65 | 317 |
| 51 | EMA 9/21 cross · 1h | trend | 55.58 | -44.41 | 368 | 13.9 | -39.81 | -8.02 | -40.00 | 284 |
| 52 | MFI reversion · 1h | reversion | 51.93 | -48.07 | 666 | 32.7 | -40.69 | -5.72 | -43.41 | 195 |
| 53 | MACD cross · 1h | trend | 51.68 | -48.32 | 600 | 22.2 | -54.29 | -8.49 | -54.85 | 505 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.19 | -9.89 | -61.69 | 685 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.37 | -9.28 | -57.98 | 600 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.05 | -37.70 | -99.06 | 5419 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.82 | -29.70 | -84.01 | 1394 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.09 | -40.88 | -93.14 | 2300 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.79 | -26.49 | -90.85 | 1870 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.71 | -30.16 | -89.73 | 2174 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.02 | -25.12 | -85.02 | 1749 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -42.73 | -97.89 | 3352 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.84 | -42.11 | -95.86 | 3199 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.53 | -33.40 | -92.54 | 2165 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.49 | -28.97 | -78.57 | 1483 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.64 | -99.75 | 6326 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.72 | -32.11 | -92.75 | 2442 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -34.13 | -93.39 | 2953 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.18 | -99.78 | 5925 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.54 | -37.16 | -92.55 | 2157 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.49 | -18.63 | -50.49 | 651 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.82 | -23.02 | -82.03 | 1763 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.57 | -11.10 | -59.77 | 1140 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.63 | -47.31 | -96.63 | 3038 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -20.62 | -2.45 | -29.30 | 205 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.29 | -7.59 | -51.16 | 511 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.99 | -99.24 | 5158 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.47 | -20.97 | -69.98 | 1192 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.14 | -37.62 | -94.17 | 2633 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.71 | -4.79 | -43.62 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.10 | -4.84 | -47.98 | 270 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.43 | -28.70 | -82.48 | 1566 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.61 | -99.76 | 6483 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.13 | -29.36 | -93.29 | 2562 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.51 | -21.38 | -86.73 | 2068 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.95 | -29.34 | -91.95 | 2149 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -48.03 | -98.44 | 4080 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.96 | -43.05 | -90.96 | 2242 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.73 | -26.61 | -66.04 | 751 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.76 | -19.92 | -68.04 | 1089 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.26 | -16.93 | -87.39 | 1885 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.35 | -46.59 | -98.35 | 4459 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -91.61 | -99.92 | 7984 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.41 | -5.28 | -44.92 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-11T19:30 | ROC + volume · 1h | sell | SOXL | 14.30 | 0.12 | exit signal |
| 2026-12-11T19:30 | Heikin-Ashi · 1h | buy | NVDA | 5.82 | — | entry signal |
| 2026-12-11T19:30 | Heikin-Ashi · 1h | buy | DOGE-USD | 5.82 | — | entry |
| 2026-12-11T19:30 | Heikin-Ashi · 1h | sell | TNA | 5.24 | -0.07 | exit signal |
| 2026-12-11T19:30 | Heikin-Ashi · 1h | sell | IWM | 5.29 | -0.03 | exit signal |
| 2026-12-11T19:30 | Heikin-Ashi · 1h | sell | AMD | 5.27 | -0.04 | exit signal |
| 2026-12-11T19:30 | ADX DI cross · 1h | sell | QQQ | 16.94 | -0.01 | exit signal |
| 2026-12-11T19:30 | ADX DI cross · 1h | sell | AMZN | 16.80 | -0.17 | exit signal |
| 2026-12-11T19:30 | MACD cross · 1h | buy | SPY | 1.59 | — | entry signal |
| 2026-12-11T19:30 | MACD cross · 1h | buy | ETH-USD | 3.45 | — | entry |
| 2026-12-11T19:30 | MACD cross · 1h | buy | BITX | 3.45 | — | entry signal |
| 2026-12-11T19:30 | MACD cross · 1h | buy | AMZN | 3.45 | — | entry signal |
| 2026-12-11T19:30 | MACD cross · 1h | sell | SOXL | 3.10 | 0.17 | rebalance down |
| 2026-12-11T19:30 | MACD cross · 1h | sell | META | 3.04 | 0.03 | rebalance down |
| 2026-12-11T19:30 | MACD cross · 1h | sell | LABU | 2.79 | -0.11 | rebalance down |
| 2026-12-11T19:30 | MACD cross · 1h | sell | AMD | 2.99 | -0.03 | rebalance down |
| 2026-12-11T19:15 | Opening range 30m | buy | NVDA | 1.27 | — | entry |
| 2026-12-11T19:15 | Opening range 30m | buy | MSFT | 5.84 | — | entry |
| 2026-12-11T19:15 | Opening range 30m | sell | LABU | 7.11 | -0.16 | stop-loss |
| 2026-12-11T19:10 | Opening range 15m | buy | NVDA | 1.14 | — | entry |
| 2026-12-11T19:10 | Opening range 15m | buy | MSFT | 5.18 | — | entry |
| 2026-12-11T19:10 | Opening range 15m | sell | LABU | 6.32 | -0.12 | exit signal |
| 2026-12-11T19:10 | Gap and go | sell | META | 25.67 | 0.15 | stop-loss |
| 2026-12-11T19:05 | Opening range 30m | buy | ETHU | 1.70 | — | entry |
| 2026-12-11T19:05 | Opening range 30m | buy | BITX | 5.49 | — | entry |
| 2026-12-11T19:05 | Opening range 30m | sell | AMZN | 7.19 | -0.06 | stop-loss |
| 2026-12-11T19:05 | Opening range 15m | buy | ETHU | 1.51 | — | entry |
| 2026-12-11T19:05 | Opening range 15m | buy | BITX | 4.86 | — | entry |
| 2026-12-11T19:05 | Opening range 15m | sell | AMZN | 6.37 | -0.05 | stop-loss |
| 2026-12-11T18:45 | MFI reversion · 1h | buy | GOOGL | 2.14 | — | entry |
| 2026-12-11T18:45 | MFI reversion · 1h | sell | TQQQ | 2.14 | -0.00 | target is flat |
| 2026-12-11T18:40 | Agent (aggressive) | sell | TSLA | 39.97 | 0.23 | selected signal exited |
| 2026-12-11T18:40 | Agent | sell | TSLA | 15.00 | 0.08 | selected signal exited |
| 2026-12-11T18:37 | Agent (rotation) | sell | ET | 3.94 | -0.11 | selected signal exited |
| 2026-12-11T18:37 | Copy: Insider buying | buy | UTI | 4.92 | — | rebalance up |
| 2026-12-11T18:37 | Copy: Insider buying | sell | ET | 12.44 | -0.34 | target is flat |
| 2026-12-11T18:30 | Agent (rotation) | sell | KYMR | 3.71 | -0.34 | selected signal exited |
| 2026-12-11T18:30 | Agent (rotation) | sell | HOOD | 3.72 | -0.33 | selected signal exited |
| 2026-12-11T18:30 | Copy: Insider buying | buy | UTI | 8.44 | — | entry |
| 2026-12-11T18:30 | Copy: Insider buying | buy | SKYD | 13.39 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 19:40:05.000120+00:00 -> 2026-12-11 19:50:05.000120+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
