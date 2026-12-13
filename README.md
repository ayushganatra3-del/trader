# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-13T08:10:05.000129+00:00 · 95587 ticks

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

Today: 7320 decisions in 1464 calls, $0.1019 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-13T08:10 | 2 / 2 / 1 | cash |  |
| Breezy | 2026-12-13T08:10 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-13T08:10 | 4 / 1 / 0 | ETH-USD 61% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.97 | 13.97 | 0 | — | 8.46 | 2.75 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.03 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.67 | 3.62 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.60 | 1.60 | 0 | — | -1.01 | -0.08 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 97.23 | -2.77 | 31 | 25.8 | 0.44 | 0.36 | -4.56 | 22 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 96.83 | -3.17 | 0 | — | -3.61 | -0.59 | -12.24 | 1 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.27 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.03 | -5.97 | 0 | — | -9.37 | -2.30 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.31 | -7.69 | 80 | 46.2 | -2.16 | -0.18 | -13.58 | 65 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -9.06 | -7.82 | -9.46 | 49 |
| 14 | Agent (rotation) | meta | 90.63 | -9.37 | 329 | 32.8 | -1.60 | -0.34 | -9.30 | 236 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.89 | -10.11 | 0 | — | -13.32 | -2.68 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.59 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.23 | -16.43 | 1 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.98 | -0.25 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.10 | -13.90 | 131 | 22.1 | -6.97 | -5.74 | -8.89 | 19 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.16 | -18.84 | 98 | 20.4 | -15.09 | -4.88 | -15.80 | 63 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -4.22 | -1.12 | -11.99 | 92 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.69 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.45 | -3.39 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -22.29 | -3.88 | -24.36 | 155 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -21.09 | -4.49 | -23.45 | 216 |
| 28 | Parabolic SAR · 1h | trend | 73.42 | -26.58 | 274 | 29.9 | -25.09 | -5.18 | -27.32 | 190 |
| 29 | Connors RSI(2) · 1h | reversion | 73.22 | -26.78 | 284 | 40.1 | -16.58 | -6.67 | -17.99 | 76 |
| 30 | Volume breakout · 1h | breakout | 71.81 | -28.19 | 235 | 33.6 | -21.03 | -8.75 | -21.52 | 55 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.93 | -29.07 | 3 | 0.0 | -21.83 | -2.41 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.31 | -30.69 | 32 | 37.5 | -60.64 | -2.97 | -67.33 | 23 |
| 33 | Ichimoku · 1h | trend | 68.92 | -31.08 | 141 | 14.9 | -27.26 | -6.59 | -27.50 | 94 |
| 34 | Keltner breakout · 1h | breakout | 68.76 | -31.23 | 179 | 24.6 | -28.78 | -6.56 | -30.09 | 136 |
| 35 | Donchian 55/20 · 1h | breakout | 68.74 | -31.26 | 116 | 13.8 | -31.17 | -7.75 | -31.86 | 81 |
| 36 | ADX DI cross · 1h | trend | 67.54 | -32.46 | 338 | 20.7 | -41.31 | -7.04 | -41.68 | 308 |
| 37 | Daily: Momentum burst | daily | 64.80 | -35.20 | 39 | 15.4 | -37.10 | -5.06 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 64.30 | -35.70 | 266 | 21.8 | -39.02 | -6.54 | -40.12 | 217 |
| 39 | Max aggression: 1-day momentum | meta | 63.34 | -36.66 | 41 | 26.8 | -63.36 | -4.13 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 62.15 | -37.85 | 260 | 24.6 | -35.70 | -8.75 | -36.29 | 195 |
| 41 | Hold BTC | benchmark | 61.77 | -38.23 | 7 | 14.3 | -42.00 | -4.43 | -51.56 | 1 |
| 42 | RSI momentum · 1h | momentum | 61.65 | -38.35 | 244 | 16.8 | -39.16 | -7.78 | -40.17 | 187 |
| 43 | MACD zero-line · 1h | trend | 61.02 | -38.98 | 243 | 21.8 | -32.00 | -7.37 | -32.23 | 190 |
| 44 | EMA 20/50 cross · 1h | trend | 60.45 | -39.55 | 168 | 9.5 | -36.08 | -8.77 | -37.70 | 119 |
| 45 | Donchian 20/10 · 1h | breakout | 60.34 | -39.66 | 231 | 19.5 | -37.18 | -7.20 | -37.51 | 182 |
| 46 | Stochastic reversion · 1h | reversion | 60.21 | -39.79 | 531 | 36.7 | -36.47 | -3.66 | -40.13 | 446 |
| 47 | Triple EMA stack · 1h | trend | 57.57 | -42.43 | 217 | 14.3 | -38.26 | -8.55 | -39.34 | 149 |
| 48 | Heikin-Ashi · 1h | trend | 57.52 | -42.48 | 708 | 24.7 | -42.60 | -7.20 | -43.58 | 618 |
| 49 | OBV trend · 1h | momentum | 57.49 | -42.52 | 417 | 19.4 | -41.57 | -9.18 | -42.34 | 208 |
| 50 | ROC + volume · 1h | momentum | 56.61 | -43.39 | 561 | 27.1 | -39.50 | -6.98 | -40.10 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 56.29 | -43.71 | 369 | 13.8 | -38.96 | -7.74 | -40.06 | 290 |
| 52 | MACD cross · 1h | trend | 51.81 | -48.19 | 608 | 22.7 | -53.64 | -8.31 | -54.04 | 509 |
| 53 | MFI reversion · 1h | reversion | 51.77 | -48.23 | 675 | 32.7 | -40.80 | -5.76 | -43.41 | 196 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.86 | -9.77 | -61.40 | 684 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.09 | -9.00 | -57.15 | 594 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -35.91 | -99.03 | 5398 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.41 | -27.93 | -83.79 | 1396 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.05 | -39.27 | -93.13 | 2305 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.33 | -25.15 | -90.57 | 1856 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.24 | -28.53 | -89.50 | 2162 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.68 | -24.36 | -84.76 | 1752 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.78 | -39.81 | -97.81 | 3343 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.96 | -40.55 | -96.01 | 3224 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.23 | -32.01 | -92.28 | 2158 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.79 | -28.90 | -78.82 | 1499 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -50.26 | -99.74 | 6302 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.61 | -31.11 | -92.70 | 2440 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.39 | -33.67 | -93.39 | 2960 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.15 | -99.78 | 5937 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.41 | -35.81 | -92.41 | 2144 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.38 | -18.44 | -50.67 | 646 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.33 | -23.23 | -82.50 | 1770 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.35 | -11.02 | -59.29 | 1149 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -46.41 | -96.80 | 3063 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -24.23 | -2.83 | -31.00 | 189 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.33 | -7.38 | -50.22 | 506 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.21 | -51.62 | -99.21 | 5140 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.65 | -21.47 | -70.67 | 1209 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.30 | -36.84 | -94.31 | 2647 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.56 | -4.65 | -42.37 | 430 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.22 | -4.86 | -47.16 | 266 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.32 | -28.39 | -82.52 | 1558 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -56.36 | -99.75 | 6464 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.00 | -28.75 | -93.02 | 2552 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.53 | -20.69 | -86.57 | 2066 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.85 | -27.71 | -91.89 | 2148 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -45.21 | -98.39 | 4068 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.47 | -38.70 | -90.62 | 2223 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.09 | -28.29 | -67.10 | 758 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.76 | -19.42 | -67.10 | 1081 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.16 | -16.33 | -87.30 | 1876 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -43.03 | -98.27 | 4451 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -85.24 | -99.92 | 7994 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.65 | -5.15 | -44.93 | 289 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-13T08:00 | Squeeze breakout · 1h | buy | XRP-USD | 20.30 | — | entry signal |
| 2026-12-13T08:00 | RSI momentum · 1h | buy | SOL-USD | 3.60 | — | entry signal |
| 2026-12-13T08:00 | RSI momentum · 1h | sell | BTC-USD | 3.60 | 0.05 | rebalance down |
| 2026-12-13T08:00 | Supertrend · 1h | buy | SOL-USD | 7.45 | — | entry signal |
| 2026-12-13T08:00 | Supertrend · 1h | sell | DOGE-USD | 3.76 | 0.05 | rebalance down |
| 2026-12-13T08:00 | Supertrend · 1h | sell | BTC-USD | 3.69 | 0.04 | rebalance down |
| 2026-12-13T07:00 | Squeeze breakout · 1h | buy | ETH-USD | 20.27 | — | entry signal |
| 2026-12-13T07:00 | Squeeze breakout · 1h | buy | DOGE-USD | 20.27 | — | entry signal |
| 2026-12-13T07:00 | Keltner breakout · 1h | buy | DOGE-USD | 17.15 | — | entry signal |
| 2026-12-13T07:00 | OBV trend · 1h | buy | XRP-USD | 7.98 | — | entry signal |
| 2026-12-13T07:00 | Triple EMA stack · 1h | buy | XRP-USD | 2.93 | — | entry signal |
| 2026-12-13T07:00 | Triple EMA stack · 1h | sell | ETH-USD | 2.93 | 0.03 | rebalance down |
| 2026-12-13T07:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 4.59 | — | rebalance up |
| 2026-12-13T07:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 4.59 | 0.02 | rebalance down |
| 2026-12-13T06:00 | Keltner breakout · 1h | buy | ETH-USD | 17.17 | — | entry signal |
| 2026-12-13T06:00 | Bollinger breakout · 1h | buy | XRP-USD | 8.98 | — | entry signal |
| 2026-12-13T06:00 | Bollinger breakout · 1h | buy | BTC-USD | 12.40 | — | entry signal |
| 2026-12-13T06:00 | Bollinger breakout · 1h | sell | ETH-USD | 3.13 | 0.01 | rebalance down |
| 2026-12-13T06:00 | Bollinger breakout · 1h | sell | DOGE-USD | 3.14 | 0.01 | rebalance down |
| 2026-12-13T06:00 | Donchian 55/20 · 1h | buy | ETH-USD | 11.25 | — | entry signal |
| 2026-12-13T06:00 | Donchian 55/20 · 1h | buy | DOGE-USD | 11.44 | — | entry signal |
| 2026-12-13T06:00 | Donchian 55/20 · 1h | buy | BTC-USD | 11.44 | — | entry signal |
| 2026-12-13T06:00 | Donchian 20/10 · 1h | buy | ETH-USD | 8.95 | — | entry signal |
| 2026-12-13T06:00 | Donchian 20/10 · 1h | buy | DOGE-USD | 10.04 | — | entry signal |
| 2026-12-13T06:00 | Donchian 20/10 · 1h | buy | BTC-USD | 10.04 | — | entry signal |
| 2026-12-13T06:00 | RSI momentum · 1h | buy | DOGE-USD | 4.21 | — | rebalance up |
| 2026-12-13T06:00 | RSI momentum · 1h | sell | ETH-USD | 4.21 | 0.03 | rebalance down |
| 2026-12-13T06:00 | ROC + volume · 1h | buy | XRP-USD | 8.08 | — | entry signal |
| 2026-12-13T06:00 | ROC + volume · 1h | buy | ETH-USD | 11.30 | — | entry signal |
| 2026-12-13T06:00 | ROC + volume · 1h | buy | DOGE-USD | 11.30 | — | entry signal |
| 2026-12-13T06:00 | ROC + volume · 1h | buy | BTC-USD | 11.30 | — | entry signal |
| 2026-12-13T06:00 | Ichimoku · 1h | buy | BTC-USD | 17.23 | — | entry signal |
| 2026-12-13T06:00 | Supertrend · 1h | buy | ETH-USD | 8.79 | — | entry signal |
| 2026-12-13T06:00 | Supertrend · 1h | sell | DOGE-USD | 3.23 | 0.01 | rebalance down |
| 2026-12-13T06:00 | Supertrend · 1h | sell | BTC-USD | 3.28 | 0.02 | rebalance down |
| 2026-12-13T06:00 | MACD zero-line · 1h | buy | SOL-USD | 15.25 | — | entry signal |
| 2026-12-13T06:00 | MACD cross · 1h | buy | BTC-USD | 1.17 | — | entry signal |
| 2026-12-13T05:00 | Bollinger breakout · 1h | buy | ETH-USD | 15.45 | — | entry signal |
| 2026-12-13T05:00 | Heikin-Ashi · 1h | buy | BTC-USD | 5.81 | — | entry |
| 2026-12-13T05:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 5.81 | -0.02 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-15 08:10:05.000129+00:00 -> 2026-12-13 08:20:05.000129+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
