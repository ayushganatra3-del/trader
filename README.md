# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-13T03:12:05.000125+00:00 · 95292 ticks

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

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 2895 decisions in 579 calls, $0.0403 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-13T03:12 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-13T03:12 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-13T03:12 | 2 / 3 / 0 | ETH-USD 67% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SOXL | 2.03 | +13.14% | 5 |
| RSI(14) reversion | ETHU | 1.98 | +7.71% | 8 |
| Supertrend | TNA | 1.88 | +2.21% | 4 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| MACD zero-line | UPRO | 1.81 | +2.00% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.97 | 13.97 | 0 | — | 8.45 | 2.75 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.03 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.67 | 3.62 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.60 | 1.60 | 0 | — | -1.01 | -0.08 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.83 | -3.17 | 0 | — | -3.61 | -0.59 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.44 | -3.56 | 31 | 25.8 | -0.37 | -0.24 | -4.56 | 22 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.27 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.03 | -5.97 | 0 | — | -9.37 | -2.30 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.31 | -7.69 | 80 | 46.2 | -2.04 | -0.15 | -13.58 | 67 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -9.06 | -7.82 | -9.46 | 49 |
| 14 | Agent (rotation) | meta | 90.38 | -9.62 | 329 | 32.8 | -1.87 | -0.42 | -9.27 | 236 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.89 | -10.11 | 0 | — | -13.32 | -2.68 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.59 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.23 | -16.43 | 1 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.98 | -0.25 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.10 | -13.90 | 131 | 22.1 | -6.97 | -5.74 | -8.89 | 19 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.07 | -18.93 | 98 | 20.4 | -15.18 | -4.92 | -15.80 | 60 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -4.22 | -1.12 | -11.99 | 92 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.69 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.45 | -3.39 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -23.09 | -3.88 | -25.23 | 157 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -21.09 | -4.49 | -23.45 | 216 |
| 28 | Connors RSI(2) · 1h | reversion | 73.22 | -26.78 | 284 | 40.1 | -16.58 | -6.67 | -17.99 | 76 |
| 29 | Parabolic SAR · 1h | trend | 72.73 | -27.27 | 274 | 29.9 | -25.85 | -5.40 | -27.32 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.81 | -28.19 | 235 | 33.6 | -21.03 | -8.75 | -21.52 | 55 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.93 | -29.07 | 3 | 0.0 | -21.83 | -2.41 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.31 | -30.69 | 32 | 37.5 | -60.64 | -2.97 | -67.33 | 23 |
| 33 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 34 | Keltner breakout · 1h | breakout | 68.67 | -31.33 | 179 | 24.6 | -28.88 | -6.59 | -30.09 | 134 |
| 35 | Donchian 55/20 · 1h | breakout | 68.64 | -31.36 | 116 | 13.8 | -31.27 | -7.78 | -31.86 | 77 |
| 36 | ADX DI cross · 1h | trend | 67.33 | -32.67 | 338 | 20.7 | -41.11 | -7.02 | -41.68 | 306 |
| 37 | Daily: Momentum burst | daily | 64.80 | -35.20 | 39 | 15.4 | -37.10 | -5.06 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.88 | -36.12 | 266 | 21.8 | -39.38 | -6.63 | -40.12 | 214 |
| 39 | Max aggression: 1-day momentum | meta | 63.34 | -36.66 | 41 | 26.8 | -63.36 | -4.13 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.77 | -38.23 | 260 | 24.6 | -36.10 | -8.92 | -36.27 | 192 |
| 41 | RSI momentum · 1h | momentum | 61.25 | -38.75 | 244 | 16.8 | -39.97 | -8.05 | -40.23 | 186 |
| 42 | Hold BTC | benchmark | 61.01 | -38.99 | 7 | 14.3 | -42.67 | -4.56 | -51.56 | 1 |
| 43 | MACD zero-line · 1h | trend | 60.99 | -39.01 | 243 | 21.8 | -32.04 | -7.39 | -32.20 | 189 |
| 44 | Donchian 20/10 · 1h | breakout | 60.25 | -39.75 | 231 | 19.5 | -37.27 | -7.23 | -37.51 | 178 |
| 45 | Stochastic reversion · 1h | reversion | 60.21 | -39.79 | 531 | 36.7 | -36.80 | -3.66 | -40.13 | 447 |
| 46 | EMA 20/50 cross · 1h | trend | 60.07 | -39.93 | 168 | 9.5 | -36.62 | -9.03 | -37.82 | 118 |
| 47 | Heikin-Ashi · 1h | trend | 57.33 | -42.67 | 708 | 24.7 | -42.99 | -7.31 | -43.46 | 614 |
| 48 | OBV trend · 1h | momentum | 56.96 | -43.04 | 417 | 19.4 | -42.25 | -9.45 | -42.52 | 208 |
| 49 | Triple EMA stack · 1h | trend | 56.95 | -43.05 | 217 | 14.3 | -39.07 | -8.89 | -39.50 | 149 |
| 50 | ROC + volume · 1h | momentum | 56.51 | -43.49 | 561 | 27.1 | -39.62 | -7.01 | -39.96 | 308 |
| 51 | EMA 9/21 cross · 1h | trend | 55.85 | -44.15 | 369 | 13.8 | -39.49 | -7.94 | -40.04 | 289 |
| 52 | MFI reversion · 1h | reversion | 51.77 | -48.23 | 675 | 32.7 | -40.80 | -5.76 | -43.41 | 196 |
| 53 | MACD cross · 1h | trend | 51.62 | -48.38 | 608 | 22.7 | -53.68 | -8.33 | -53.95 | 504 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.43 | -9.66 | -60.93 | 680 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.97 | -9.01 | -57.27 | 598 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.04 | -36.33 | -99.05 | 5409 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.67 | -28.78 | -83.79 | 1397 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.17 | -39.80 | -93.19 | 2307 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.62 | -25.53 | -90.65 | 1862 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.47 | -29.06 | -89.49 | 2165 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.79 | -24.48 | -84.80 | 1746 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.82 | -40.39 | -97.83 | 3346 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.04 | -40.91 | -96.05 | 3227 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.28 | -32.27 | -92.28 | 2154 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.77 | -28.65 | -78.80 | 1492 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -50.17 | -99.74 | 6309 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.78 | -31.22 | -92.79 | 2445 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.30 | -33.08 | -93.30 | 2951 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -54.30 | -99.79 | 5940 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.40 | -35.64 | -92.42 | 2145 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.73 | -18.44 | -50.86 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.41 | -22.91 | -82.44 | 1771 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.50 | -11.08 | -59.29 | 1145 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.77 | -45.79 | -96.78 | 3053 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.88 | -3.76 | -38.14 | 196 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.18 | -7.35 | -50.71 | 510 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -51.16 | -99.22 | 5146 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.46 | -21.24 | -70.50 | 1206 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.29 | -36.42 | -94.30 | 2643 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.67 | -4.49 | -42.42 | 435 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.22 | -4.86 | -47.16 | 266 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.32 | -28.09 | -82.37 | 1556 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -55.65 | -99.75 | 6469 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.15 | -28.75 | -93.17 | 2561 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.36 | -20.69 | -86.41 | 2063 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.95 | -27.80 | -91.97 | 2151 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.41 | -45.04 | -98.41 | 4072 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.72 | -39.86 | -90.76 | 2231 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.63 | -27.46 | -66.66 | 750 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.85 | -19.52 | -66.94 | 1077 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.99 | -16.33 | -87.12 | 1870 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.28 | -42.88 | -98.29 | 4455 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -80.98 | -99.92 | 7991 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.88 | -5.21 | -44.07 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-13T03:05 | RSI momentum · 1h | buy | DOGE-USD | 3.06 | — | entry |
| 2026-12-13T03:05 | RSI momentum · 1h | sell | BTC-USD | 3.06 | 0.00 | rebalance down |
| 2026-12-13T03:00 | Agent (rotation) | buy | ETH-USD | 7.53 | — | entry |
| 2026-12-13T03:00 | Agent (rotation) | buy | DOGE-USD | 7.53 | — | entry |
| 2026-12-13T03:00 | Three white soldiers · 1h | buy | ETH-USD | 24.13 | — | entry signal |
| 2026-12-13T03:00 | Three white soldiers · 1h | buy | DOGE-USD | 24.13 | — | entry signal |
| 2026-12-13T03:00 | Bollinger breakout · 1h | buy | DOGE-USD | 15.45 | — | entry signal |
| 2026-12-13T03:00 | OBV trend · 1h | buy | DOGE-USD | 11.39 | — | entry signal |
| 2026-12-13T03:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 14.04 | — | entry signal |
| 2026-12-13T03:00 | Supertrend · 1h | buy | DOGE-USD | 15.97 | — | entry signal |
| 2026-12-13T03:00 | MACD cross · 1h | buy | DOGE-USD | 4.69 | — | entry signal |
| 2026-12-13T02:00 | ADX DI cross · 1h | buy | BTC-USD | 16.84 | — | entry signal |
| 2026-12-13T02:00 | Parabolic SAR · 1h | buy | DOGE-USD | 18.18 | — | entry signal |
| 2026-12-13T02:00 | Triple EMA stack · 1h | buy | DOGE-USD | 14.03 | — | entry signal |
| 2026-12-13T00:00 | Donchian 20/10 · 1h | sell | XRP-USD | 15.00 | -0.12 | exit signal |
| 2026-12-13T00:00 | Donchian 20/10 · 1h | sell | BTC-USD | 12.10 | 0.04 | exit signal |
| 2026-12-13T00:00 | OBV trend · 1h | sell | DOGE-USD | 11.30 | -0.11 | exit signal |
| 2026-12-13T00:00 | RSI momentum · 1h | buy | BTC-USD | 3.05 | — | rebalance up |
| 2026-12-13T00:00 | RSI momentum · 1h | sell | XRP-USD | 3.05 | -0.05 | exit signal |
| 2026-12-13T00:00 | ROC + volume · 1h | sell | BTC-USD | 14.03 | -0.16 | exit signal |
| 2026-12-13T00:00 | Heikin-Ashi · 1h | sell | BTC-USD | 14.04 | -0.21 | exit signal |
| 2026-12-13T00:00 | ADX DI cross · 1h | sell | ETH-USD | 15.76 | -0.12 | exit signal |
| 2026-12-13T00:00 | ADX DI cross · 1h | sell | DOGE-USD | 16.85 | -0.08 | exit signal |
| 2026-12-13T00:00 | ADX DI cross · 1h | sell | BTC-USD | 16.81 | -0.07 | exit signal |
| 2026-12-13T00:00 | MACD cross · 1h | sell | BTC-USD | 4.63 | -0.07 | exit signal |
| 2026-12-12T23:15 | Squeeze breakout · 1h | sell | BTC-USD | 20.19 | -0.10 | stop-loss |
| 2026-12-12T23:15 | Bollinger breakout · 1h | sell | BTC-USD | 15.39 | -0.08 | stop-loss |
| 2026-12-12T23:00 | Heikin-Ashi · 1h | buy | BTC-USD | 14.25 | — | entry signal |
| 2026-12-12T23:00 | MACD zero-line · 1h | sell | XRP-USD | 15.28 | -0.05 | exit signal |
| 2026-12-12T23:00 | MACD cross · 1h | buy | BTC-USD | 4.70 | — | entry signal |
| 2026-12-12T23:00 | MACD cross · 1h | sell | XRP-USD | 3.72 | 0.04 | exit signal |
| 2026-12-12T22:00 | Connors RSI(2) · 1h | sell | BTC-USD | 18.33 | 0.02 | exit signal |
| 2026-12-12T22:00 | OBV trend · 1h | buy | DOGE-USD | 11.41 | — | entry signal |
| 2026-12-12T22:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 5.70 | — | entry |
| 2026-12-12T22:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 5.70 | -0.07 | exit signal |
| 2026-12-12T21:45 | EMA 20/50 cross · 1h | buy | DOGE-USD | 3.00 | — | entry |
| 2026-12-12T21:45 | EMA 20/50 cross · 1h | sell | ETH-USD | 3.00 | -0.01 | rebalance down |
| 2026-12-12T21:00 | Connors RSI(2) · 1h | sell | ETH-USD | 18.26 | -0.05 | exit signal |
| 2026-12-12T21:00 | OBV trend · 1h | sell | DOGE-USD | 11.32 | -0.10 | exit signal |
| 2026-12-12T21:00 | MACD zero-line · 1h | sell | BTC-USD | 12.27 | 0.02 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-15 03:12:05.000125+00:00 -> 2026-12-13 03:22:05.000125+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
