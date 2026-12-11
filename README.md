# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T19:10:05.000175+00:00 · 93383 ticks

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

Today: 37929 decisions in 3414 calls, $0.4723 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T19:10 | 3 / 9 / 18 | SQQQ 14% |  |
| Breezy | 2026-12-11T19:10 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-11T19:10 | 4 / 21 / 5 | ETHU 67% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.63 | +7.37% | 13 |
| MFI reversion | TSLA | 1.95 | +2.95% | 3 |
| MACD zero-line | UPRO | 1.80 | +1.29% | 3 |
| Z-score reversion | SOXL | 1.77 | +11.00% | 6 |
| Squeeze breakout | AMD | 1.74 | +9.44% | 6 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.39 | 14.39 | 0 | — | 8.74 | 2.90 | -5.82 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.21 | 12.21 | 48 | 41.7 | 6.07 | 1.20 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.50 | 3.50 | 268 | 32.8 | 11.89 | 3.67 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.39 | 2.39 | 0 | — | -0.35 | 0.04 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.44 | -2.56 | 0 | — | -3.10 | -0.48 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.52 | -5.48 | 0 | — | -8.99 | -2.20 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 93.26 | -6.74 | 80 | 46.2 | 0.31 | 0.23 | -13.09 | 74 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.21 | -7.79 | 211 | 32.2 | -6.82 | -7.89 | -7.21 | 48 |
| 14 | Agent (rotation) | meta | 90.70 | -9.30 | 329 | 32.8 | -2.55 | -0.61 | -8.93 | 235 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.53 | -9.47 | 0 | — | -12.79 | -2.59 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Opening range 30m | breakout | 87.69 | -12.31 | 579 | 35.1 | -1.20 | -0.24 | -10.11 | 506 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 20 | Trend pullback · 1h | trend | 85.96 | -14.04 | 131 | 22.1 | -7.61 | -6.13 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.98 | -15.90 | 60 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -6.05 | -1.63 | -11.99 | 96 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.67 | -22.33 | 759 | 32.8 | -12.80 | -3.34 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.25 | -24.75 | 224 | 40.2 | -23.65 | -4.10 | -25.64 | 157 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -21.23 | -4.52 | -23.45 | 222 |
| 28 | Connors RSI(2) · 1h | reversion | 73.02 | -26.98 | 281 | 39.9 | -16.91 | -6.85 | -18.07 | 75 |
| 29 | Parabolic SAR · 1h | trend | 72.57 | -27.43 | 274 | 29.9 | -26.20 | -5.50 | -27.33 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.68 | -28.32 | 235 | 33.6 | -22.41 | -9.30 | -22.61 | 59 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.99 | -29.01 | 3 | 0.0 | -21.84 | -2.49 | -29.13 | 1 |
| 32 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 33 | Max aggression: 5-day momentum | meta | 68.86 | -31.14 | 32 | 37.5 | -60.93 | -3.00 | -67.33 | 23 |
| 34 | Keltner breakout · 1h | breakout | 68.55 | -31.45 | 179 | 24.6 | -31.15 | -7.19 | -31.16 | 144 |
| 35 | Donchian 55/20 · 1h | breakout | 68.41 | -31.59 | 116 | 13.8 | -31.55 | -7.87 | -31.86 | 77 |
| 36 | ADX DI cross · 1h | trend | 67.71 | -32.29 | 331 | 21.1 | -41.53 | -7.13 | -41.85 | 304 |
| 37 | Daily: Momentum burst | daily | 64.69 | -35.31 | 39 | 15.4 | -37.22 | -5.08 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.71 | -36.29 | 266 | 21.8 | -39.64 | -6.69 | -40.12 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 62.93 | -37.07 | 41 | 26.8 | -63.64 | -4.16 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.76 | -38.24 | 259 | 24.7 | -36.97 | -9.19 | -36.98 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.37 | -32.03 | 186 |
| 42 | RSI momentum · 1h | momentum | 61.04 | -38.96 | 243 | 16.9 | -39.96 | -8.05 | -40.13 | 182 |
| 43 | Stochastic reversion · 1h | reversion | 60.67 | -39.33 | 531 | 36.7 | -38.42 | -3.91 | -40.32 | 454 |
| 44 | Donchian 20/10 · 1h | breakout | 60.34 | -39.66 | 227 | 19.4 | -38.43 | -7.53 | -38.87 | 180 |
| 45 | EMA 20/50 cross · 1h | trend | 59.94 | -40.06 | 168 | 9.5 | -37.11 | -9.26 | -37.99 | 116 |
| 46 | Hold BTC | benchmark | 59.58 | -40.42 | 7 | 14.3 | -43.76 | -4.93 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 58.26 | -41.74 | 692 | 25.0 | -43.04 | -7.38 | -43.20 | 611 |
| 48 | OBV trend · 1h | momentum | 57.25 | -42.75 | 414 | 19.6 | -42.06 | -9.34 | -42.06 | 201 |
| 49 | Triple EMA stack · 1h | trend | 56.83 | -43.17 | 217 | 14.3 | -39.24 | -8.97 | -39.48 | 146 |
| 50 | ROC + volume · 1h | momentum | 56.79 | -43.21 | 558 | 27.1 | -40.52 | -7.23 | -40.65 | 317 |
| 51 | EMA 9/21 cross · 1h | trend | 55.57 | -44.43 | 368 | 13.9 | -39.84 | -8.03 | -40.00 | 284 |
| 52 | MFI reversion · 1h | reversion | 52.09 | -47.91 | 666 | 32.7 | -40.56 | -5.69 | -43.41 | 195 |
| 53 | MACD cross · 1h | trend | 51.80 | -48.20 | 600 | 22.2 | -54.21 | -8.47 | -54.85 | 501 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.12 | -9.87 | -61.69 | 685 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.31 | -9.26 | -57.98 | 600 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.04 | -37.70 | -99.05 | 5413 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.82 | -29.69 | -84.01 | 1394 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.07 | -40.68 | -93.14 | 2298 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.76 | -26.46 | -90.85 | 1869 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.67 | -30.16 | -89.70 | 2173 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.00 | -25.07 | -85.00 | 1747 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -42.69 | -97.89 | 3352 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.85 | -42.00 | -95.88 | 3200 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.54 | -33.42 | -92.54 | 2165 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.36 | -28.70 | -78.48 | 1482 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.40 | -99.75 | 6314 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.70 | -32.02 | -92.77 | 2442 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.37 | -34.06 | -93.37 | 2952 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.95 | -99.78 | 5924 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.49 | -37.06 | -92.55 | 2156 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.49 | -18.63 | -50.49 | 651 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.83 | -23.00 | -82.07 | 1767 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.52 | -11.09 | -59.77 | 1135 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.61 | -47.14 | -96.61 | 3035 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.52 | -3.84 | -36.23 | 205 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.23 | -7.58 | -51.16 | 510 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.87 | -99.24 | 5141 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.48 | -20.91 | -69.98 | 1192 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.13 | -37.55 | -94.17 | 2632 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.68 | -4.78 | -43.62 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.92 | -4.82 | -47.98 | 270 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.45 | -28.68 | -82.52 | 1567 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.48 | -99.76 | 6467 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.13 | -29.30 | -93.31 | 2559 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.44 | -21.27 | -86.70 | 2063 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.94 | -29.34 | -91.94 | 2151 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -47.98 | -98.44 | 4060 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.88 | -43.05 | -90.91 | 2240 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.75 | -26.63 | -66.06 | 751 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.73 | -19.90 | -67.97 | 1089 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.19 | -16.91 | -87.34 | 1878 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.35 | -46.51 | -98.36 | 4451 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -91.56 | -99.92 | 7984 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.29 | -5.26 | -44.92 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-11T18:30 | Copy: Insider buying | sell | KYMR | 9.97 | -1.06 | target is flat |
| 2026-12-11T18:30 | Copy: Insider buying | sell | HOOD | 11.56 | -1.22 | target is flat |
| 2026-12-11T18:30 | Stochastic reversion · 1h | buy | TSLA | 2.74 | — | entry signal |
| 2026-12-11T18:30 | Connors RSI(2) · 1h | sell | PLTR | 18.42 | 0.28 | exit signal |
| 2026-12-11T18:30 | Heikin-Ashi · 1h | buy | TECL | 5.27 | — | entry signal |
| 2026-12-11T18:30 | Heikin-Ashi · 1h | buy | BTC-USD | 5.32 | — | entry |
| 2026-12-11T18:30 | Heikin-Ashi · 1h | sell | LABU | 5.29 | -0.03 | exit signal |
| 2026-12-11T18:30 | Heikin-Ashi · 1h | sell | AMZN | 5.30 | -0.05 | exit signal |
| 2026-12-11T18:15 | Agent (aggressive) | buy | TSLA | 39.74 | — | following MFI reversion |
| 2026-12-11T18:15 | Agent | buy | TSLA | 14.91 | — | following MFI reversion |
| 2026-12-11T18:15 | MFI reversion · 1h | buy | TQQQ | 2.14 | — | entry |
| 2026-12-11T18:15 | MFI reversion · 1h | buy | TECL | 4.76 | — | entry |
| 2026-12-11T18:15 | MFI reversion · 1h | buy | ETHU | 4.76 | — | entry |
| 2026-12-11T18:15 | MFI reversion · 1h | sell | NVDA | 5.85 | 0.05 | target is flat |
| 2026-12-11T18:15 | MFI reversion · 1h | sell | GOOGL | 5.80 | -0.00 | target is flat |
| 2026-12-11T18:00 | Stochastic reversion · 1h | sell | BTC-USD | 2.60 | -0.00 | exit signal |
| 2026-12-11T18:00 | MACD cross · 1h | buy | DOGE-USD | 3.14 | — | entry signal |
| 2026-12-11T18:00 | MACD cross · 1h | sell | BTC-USD | 3.14 | 0.00 | rebalance down |
| 2026-12-11T17:30 | MFI reversion · 1h | buy | BITX | 5.07 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 19:10:05.000175+00:00 -> 2026-12-11 19:20:05.000175+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
