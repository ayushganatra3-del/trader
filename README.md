# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T18:40:05.000148+00:00 · 93353 ticks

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

Today: 35220 decisions in 3324 calls, $0.4407 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T18:40 | 2 / 13 / 15 | cash |  |
| Breezy | 2026-12-11T18:40 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-11T18:40 | 4 / 22 / 4 | COIN 72% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.43 | 14.43 | 0 | — | 8.78 | 2.91 | -5.82 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.16 | 13.16 | 48 | 41.7 | 6.97 | 1.34 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.95 | 3.95 | 267 | 32.6 | 12.36 | 3.76 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.52 | 2.52 | 0 | — | -0.22 | 0.07 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.83 | -3.17 | 0 | — | -3.70 | -0.61 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.71 | -5.29 | 0 | — | -8.80 | -2.14 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 93.45 | -6.55 | 80 | 46.2 | 0.51 | 0.26 | -13.09 | 74 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.46 | -7.54 | 211 | 32.2 | -6.56 | -7.49 | -7.21 | 48 |
| 14 | Agent (rotation) | meta | 90.76 | -9.24 | 329 | 32.8 | -2.49 | -0.59 | -8.93 | 235 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.44 | -9.56 | 0 | — | -12.88 | -2.61 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Opening range 30m | breakout | 88.24 | -11.76 | 578 | 35.1 | -0.58 | -0.06 | -10.11 | 506 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 20 | Trend pullback · 1h | trend | 85.76 | -14.24 | 131 | 22.1 | -7.82 | -6.05 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.98 | -15.90 | 60 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -5.23 | -1.41 | -11.99 | 96 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 78.16 | -21.84 | 757 | 32.9 | -12.40 | -3.21 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.29 | -24.71 | 224 | 40.2 | -23.70 | -4.12 | -25.81 | 156 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -20.95 | -4.44 | -23.45 | 222 |
| 28 | Connors RSI(2) · 1h | reversion | 72.85 | -27.15 | 281 | 39.9 | -17.10 | -6.94 | -18.07 | 75 |
| 29 | Parabolic SAR · 1h | trend | 72.69 | -27.31 | 274 | 29.9 | -26.07 | -5.46 | -27.33 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.80 | -28.20 | 235 | 33.6 | -22.28 | -9.21 | -22.61 | 59 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.93 | -29.07 | 3 | 0.0 | -21.91 | -2.50 | -29.13 | 1 |
| 32 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 33 | Keltner breakout · 1h | breakout | 68.66 | -31.34 | 179 | 24.6 | -30.98 | -7.15 | -31.10 | 144 |
| 34 | Donchian 55/20 · 1h | breakout | 68.37 | -31.63 | 116 | 13.8 | -31.59 | -7.88 | -31.86 | 77 |
| 35 | Max aggression: 5-day momentum | meta | 68.24 | -31.76 | 32 | 37.5 | -61.29 | -3.03 | -67.33 | 23 |
| 36 | ADX DI cross · 1h | trend | 67.92 | -32.08 | 331 | 21.1 | -41.17 | -7.03 | -41.67 | 303 |
| 37 | Daily: Momentum burst | daily | 64.53 | -35.47 | 39 | 15.4 | -37.36 | -5.10 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.66 | -36.34 | 266 | 21.8 | -39.68 | -6.69 | -40.12 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 62.36 | -37.64 | 41 | 26.8 | -63.97 | -4.19 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.87 | -38.13 | 259 | 24.7 | -36.87 | -9.16 | -36.98 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.37 | -32.03 | 186 |
| 42 | RSI momentum · 1h | momentum | 61.00 | -39.00 | 243 | 16.9 | -40.00 | -8.06 | -40.13 | 182 |
| 43 | Stochastic reversion · 1h | reversion | 60.90 | -39.10 | 531 | 36.7 | -38.19 | -3.87 | -40.32 | 454 |
| 44 | Donchian 20/10 · 1h | breakout | 60.30 | -39.70 | 227 | 19.4 | -38.68 | -7.59 | -39.08 | 181 |
| 45 | EMA 20/50 cross · 1h | trend | 60.08 | -39.92 | 168 | 9.5 | -36.97 | -9.18 | -37.99 | 116 |
| 46 | Hold BTC | benchmark | 59.49 | -40.51 | 7 | 14.3 | -43.86 | -4.95 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 58.56 | -41.44 | 692 | 25.0 | -42.75 | -7.33 | -43.20 | 610 |
| 48 | OBV trend · 1h | momentum | 57.35 | -42.65 | 414 | 19.6 | -41.28 | -9.13 | -41.58 | 200 |
| 49 | ROC + volume · 1h | momentum | 57.03 | -42.97 | 558 | 27.1 | -40.35 | -7.19 | -40.73 | 317 |
| 50 | Triple EMA stack · 1h | trend | 56.92 | -43.08 | 217 | 14.3 | -39.19 | -8.95 | -39.48 | 146 |
| 51 | EMA 9/21 cross · 1h | trend | 55.56 | -44.44 | 368 | 13.9 | -40.85 | -8.32 | -40.95 | 288 |
| 52 | MFI reversion · 1h | reversion | 52.20 | -47.80 | 665 | 32.8 | -40.45 | -5.67 | -43.41 | 196 |
| 53 | MACD cross · 1h | trend | 52.08 | -47.92 | 600 | 22.2 | -54.59 | -8.59 | -55.24 | 503 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.06 | -9.86 | -61.69 | 685 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.19 | -9.23 | -57.98 | 600 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.05 | -37.71 | -99.06 | 5416 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.78 | -29.55 | -84.01 | 1391 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.06 | -40.44 | -93.16 | 2298 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.74 | -26.44 | -90.85 | 1869 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.66 | -30.15 | -89.72 | 2173 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.00 | -25.07 | -85.00 | 1747 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -42.65 | -97.90 | 3354 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.85 | -41.79 | -95.89 | 3192 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.51 | -33.27 | -92.53 | 2163 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.26 | -28.50 | -78.42 | 1477 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.40 | -99.75 | 6315 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.66 | -31.87 | -92.77 | 2442 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.34 | -33.93 | -93.36 | 2950 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.95 | -99.79 | 5923 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.51 | -37.10 | -92.54 | 2156 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.49 | -18.63 | -50.49 | 651 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.80 | -22.97 | -82.06 | 1770 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.39 | -11.06 | -59.77 | 1135 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.61 | -46.94 | -96.63 | 3037 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -17.34 | -1.98 | -25.57 | 199 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.09 | -7.55 | -51.16 | 510 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.75 | -99.24 | 5142 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.49 | -20.93 | -69.98 | 1192 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.11 | -37.44 | -94.18 | 2632 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.49 | -4.75 | -43.60 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.87 | -4.81 | -47.98 | 270 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.36 | -28.56 | -82.51 | 1566 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.32 | -99.76 | 6464 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.18 | -29.41 | -93.34 | 2562 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.43 | -21.33 | -86.66 | 2061 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.90 | -29.20 | -91.96 | 2145 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -47.85 | -98.44 | 4059 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.99 | -43.05 | -91.04 | 2250 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.73 | -26.54 | -66.01 | 751 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.58 | -19.78 | -67.97 | 1089 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.22 | -16.93 | -87.34 | 1878 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.34 | -46.40 | -98.36 | 4444 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -91.36 | -99.92 | 7981 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.66 | -5.33 | -44.92 | 293 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 18:40:05.000148+00:00 -> 2026-12-11 18:50:05.000148+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
