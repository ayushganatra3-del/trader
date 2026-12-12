# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-12T19:50:05.000144+00:00 · 94851 ticks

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

Today: 17745 decisions in 3549 calls, $0.2473 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-12T19:50 | 1 / 4 / 0 | SOL-USD 17% |  |
| Breezy | 2026-12-12T19:50 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-12T19:50 | 3 / 2 / 0 | BTC-USD 55% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SOXL | 2.20 | +13.98% | 7 |
| MACD zero-line | UPRO | 2.08 | +2.25% | 4 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| Candlestick reversal | ETHU | 1.67 | +16.01% | 20 |
| Stochastic reversion | SQQQ | 1.57 | +6.57% | 16 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.97 | 13.97 | 0 | — | 8.45 | 2.80 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.03 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.66 | 3.62 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.60 | 1.60 | 0 | — | -1.01 | -0.13 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.83 | -3.17 | 0 | — | -3.61 | -0.59 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.29 | -0.18 | -4.56 | 20 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.03 | -5.97 | 0 | — | -9.37 | -2.31 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.31 | -7.69 | 80 | 46.2 | -2.04 | -0.15 | -13.58 | 67 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -9.11 | -7.78 | -9.51 | 49 |
| 14 | Agent (rotation) | meta | 90.40 | -9.60 | 329 | 32.8 | -1.84 | -0.41 | -9.23 | 234 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.89 | -10.11 | 0 | — | -13.32 | -2.72 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.81 | -0.42 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.10 | -13.90 | 131 | 22.1 | -6.97 | -5.74 | -8.89 | 19 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.24 | -18.76 | 97 | 20.6 | -14.44 | -4.70 | -15.80 | 60 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -5.21 | -1.39 | -11.99 | 93 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.46 | -3.54 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -23.88 | -4.19 | -25.91 | 159 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -21.16 | -4.51 | -23.45 | 218 |
| 28 | Connors RSI(2) · 1h | reversion | 73.23 | -26.77 | 282 | 40.1 | -16.57 | -6.66 | -17.99 | 76 |
| 29 | Parabolic SAR · 1h | trend | 72.70 | -27.30 | 274 | 29.9 | -26.04 | -5.45 | -27.32 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.81 | -28.19 | 235 | 33.6 | -21.03 | -8.75 | -21.52 | 55 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.93 | -29.07 | 3 | 0.0 | -21.83 | -2.49 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.31 | -30.69 | 32 | 37.5 | -60.64 | -2.97 | -67.33 | 23 |
| 33 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 34 | Keltner breakout · 1h | breakout | 68.67 | -31.33 | 179 | 24.6 | -28.88 | -6.59 | -30.09 | 134 |
| 35 | Donchian 55/20 · 1h | breakout | 68.64 | -31.36 | 116 | 13.8 | -31.27 | -7.78 | -31.86 | 77 |
| 36 | ADX DI cross · 1h | trend | 67.61 | -32.39 | 335 | 20.9 | -41.17 | -7.03 | -41.53 | 307 |
| 37 | Daily: Momentum burst | daily | 64.80 | -35.20 | 39 | 15.4 | -37.10 | -5.06 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.83 | -36.16 | 266 | 21.8 | -39.43 | -6.65 | -40.12 | 213 |
| 39 | Max aggression: 1-day momentum | meta | 63.34 | -36.66 | 41 | 26.8 | -63.36 | -4.13 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.92 | -38.08 | 259 | 24.7 | -35.94 | -8.86 | -36.27 | 191 |
| 41 | RSI momentum · 1h | momentum | 61.12 | -38.88 | 243 | 16.9 | -39.66 | -7.96 | -40.13 | 184 |
| 42 | MACD zero-line · 1h | trend | 61.03 | -38.97 | 241 | 21.6 | -32.24 | -7.45 | -32.32 | 190 |
| 43 | Hold BTC | benchmark | 60.70 | -39.30 | 7 | 14.3 | -43.03 | -4.82 | -51.56 | 1 |
| 44 | Donchian 20/10 · 1h | breakout | 60.43 | -39.57 | 229 | 19.2 | -37.07 | -7.18 | -37.51 | 178 |
| 45 | Stochastic reversion · 1h | reversion | 60.21 | -39.79 | 531 | 36.7 | -38.63 | -3.95 | -40.13 | 453 |
| 46 | EMA 20/50 cross · 1h | trend | 59.90 | -40.10 | 168 | 9.5 | -37.23 | -9.28 | -37.99 | 119 |
| 47 | Heikin-Ashi · 1h | trend | 57.57 | -42.43 | 707 | 24.8 | -42.81 | -7.27 | -43.26 | 612 |
| 48 | OBV trend · 1h | momentum | 57.07 | -42.93 | 415 | 19.5 | -41.72 | -9.39 | -41.84 | 204 |
| 49 | Triple EMA stack · 1h | trend | 56.76 | -43.24 | 217 | 14.3 | -39.29 | -8.98 | -39.47 | 148 |
| 50 | ROC + volume · 1h | momentum | 56.59 | -43.41 | 560 | 27.1 | -39.53 | -6.99 | -39.90 | 308 |
| 51 | EMA 9/21 cross · 1h | trend | 55.70 | -44.30 | 368 | 13.9 | -39.83 | -8.02 | -40.11 | 290 |
| 52 | MFI reversion · 1h | reversion | 51.77 | -48.23 | 675 | 32.7 | -40.55 | -5.74 | -43.41 | 195 |
| 53 | MACD cross · 1h | trend | 51.71 | -48.29 | 605 | 22.5 | -53.75 | -8.33 | -54.10 | 502 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.20 | -9.89 | -61.62 | 684 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.63 | -9.37 | -57.92 | 597 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.06 | -37.73 | -99.06 | 5411 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.85 | -29.57 | -83.85 | 1392 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.30 | -41.92 | -93.30 | 2313 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.70 | -26.21 | -90.70 | 1863 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.69 | -29.96 | -89.69 | 2170 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.73 | -24.50 | -84.73 | 1743 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.85 | -42.44 | -97.85 | 3348 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.11 | -43.23 | -96.11 | 3230 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.62 | -33.39 | -92.62 | 2168 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.34 | -29.89 | -79.34 | 1501 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -53.46 | -99.74 | 6315 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.78 | -32.33 | -92.78 | 2443 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.24 | -33.14 | -93.24 | 2946 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.35 | -99.79 | 5941 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.40 | -36.50 | -92.40 | 2144 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.91 | -18.94 | -50.91 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.31 | -23.44 | -82.33 | 1767 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.39 | -11.05 | -59.35 | 1139 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.83 | -48.09 | -96.83 | 3061 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -16.76 | -1.71 | -26.65 | 188 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.37 | -7.61 | -51.13 | 512 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -54.67 | -99.22 | 5150 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.54 | -21.78 | -70.60 | 1207 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.32 | -38.14 | -94.32 | 2643 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.10 | -4.71 | -43.01 | 439 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.22 | -4.86 | -47.16 | 266 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.38 | -28.70 | -82.38 | 1558 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.93 | -99.76 | 6475 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.09 | -29.27 | -93.10 | 2556 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.38 | -21.27 | -86.42 | 2062 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.93 | -28.71 | -91.94 | 2153 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.40 | -47.28 | -98.40 | 4073 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.87 | -41.80 | -90.87 | 2238 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.39 | -27.70 | -66.39 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.90 | -19.91 | -67.90 | 1087 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.00 | -16.81 | -87.21 | 1875 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.30 | -45.86 | -98.31 | 4462 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -91.77 | -99.92 | 7987 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.89 | -5.36 | -44.96 | 293 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-12T19:00 | Connors RSI(2) · 1h | buy | ETH-USD | 18.31 | — | entry signal |
| 2026-12-12T19:00 | Connors RSI(2) · 1h | buy | BTC-USD | 18.31 | — | entry signal |
| 2026-12-12T19:00 | Donchian 20/10 · 1h | buy | XRP-USD | 15.12 | — | entry |
| 2026-12-12T19:00 | Donchian 20/10 · 1h | sell | SOL-USD | 5.08 | -0.08 | exit signal |
| 2026-12-12T19:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 11.98 | -0.15 | exit signal |
| 2026-12-12T19:00 | OBV trend · 1h | buy | ETH-USD | 2.87 | — | rebalance up |
| 2026-12-12T19:00 | OBV trend · 1h | buy | BTC-USD | 2.87 | — | rebalance up |
| 2026-12-12T19:00 | OBV trend · 1h | sell | DOGE-USD | 11.30 | -0.17 | exit signal |
| 2026-12-12T19:00 | ROC + volume · 1h | sell | ETH-USD | 14.01 | -0.21 | exit signal |
| 2026-12-12T19:00 | ADX DI cross · 1h | buy | ETH-USD | 5.56 | — | rebalance up |
| 2026-12-12T19:00 | ADX DI cross · 1h | buy | DOGE-USD | 3.40 | — | rebalance up |
| 2026-12-12T19:00 | ADX DI cross · 1h | buy | BTC-USD | 5.56 | — | rebalance up |
| 2026-12-12T19:00 | ADX DI cross · 1h | sell | XRP-USD | 13.43 | -0.15 | exit signal |
| 2026-12-12T19:00 | MACD zero-line · 1h | buy | XRP-USD | 6.09 | — | rebalance up |
| 2026-12-12T19:00 | MACD zero-line · 1h | sell | SOL-USD | 12.12 | -0.15 | exit signal |
| 2026-12-12T19:00 | MACD zero-line · 1h | sell | ETH-USD | 12.19 | -0.08 | exit signal |
| 2026-12-12T19:00 | MACD zero-line · 1h | sell | DOGE-USD | 12.15 | -0.13 | exit signal |
| 2026-12-12T19:00 | MACD cross · 1h | sell | SOL-USD | 1.99 | 0.00 | exit signal |
| 2026-12-12T19:00 | MACD cross · 1h | sell | ETH-USD | 3.46 | 0.02 | exit signal |
| 2026-12-12T19:00 | MACD cross · 1h | sell | DOGE-USD | 3.15 | 0.01 | exit signal |
| 2026-12-12T18:05 | MACD zero-line · 1h | sell | DOGE-USD | 3.06 | -0.01 | rebalance down |
| 2026-12-12T18:00 | ROC + volume · 1h | buy | BTC-USD | 14.19 | — | entry signal |
| 2026-12-12T18:00 | Heikin-Ashi · 1h | sell | BTC-USD | 14.25 | -0.12 | exit signal |
| 2026-12-12T18:00 | ADX DI cross · 1h | buy | XRP-USD | 10.16 | — | rebalance up |
| 2026-12-12T18:00 | ADX DI cross · 1h | sell | SOL-USD | 11.25 | -0.03 | exit signal |
| 2026-12-12T17:01 | OBV trend · 1h | sell | ETH-USD | 2.86 | -0.01 | rebalance down |
| 2026-12-12T17:00 | OBV trend · 1h | buy | DOGE-USD | 11.47 | — | entry signal |
| 2026-12-12T17:00 | OBV trend · 1h | sell | BTC-USD | 2.86 | -0.01 | rebalance down |
| 2026-12-12T17:00 | Heikin-Ashi · 1h | buy | BTC-USD | 11.48 | — | rebalance up |
| 2026-12-12T17:00 | Heikin-Ashi · 1h | sell | ETH-USD | 11.48 | -0.04 | exit signal |
| 2026-12-12T16:00 | ROC + volume · 1h | buy | ETH-USD | 14.22 | — | entry signal |
| 2026-12-12T15:00 | RSI momentum · 1h | buy | XRP-USD | 3.10 | — | entry signal |
| 2026-12-12T15:00 | RSI momentum · 1h | sell | BTC-USD | 3.10 | 0.00 | rebalance down |
| 2026-12-12T15:00 | Heikin-Ashi · 1h | buy | BTC-USD | 2.88 | — | entry |
| 2026-12-12T15:00 | Heikin-Ashi · 1h | sell | ETH-USD | 2.88 | -0.00 | rebalance down |
| 2026-12-12T15:00 | Triple EMA stack · 1h | buy | BTC-USD | 14.24 | — | entry signal |
| 2026-12-12T14:00 | OBV trend · 1h | buy | BTC-USD | 14.34 | — | entry signal |
| 2026-12-12T14:00 | RSI momentum · 1h | buy | ETH-USD | 14.33 | — | entry signal |
| 2026-12-12T14:00 | Supertrend · 1h | buy | BTC-USD | 15.98 | — | entry signal |
| 2026-12-12T14:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 14.54 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-14 19:50:05.000144+00:00 -> 2026-12-12 20:00:05.000144+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
