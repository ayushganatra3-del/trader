# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-12T17:53:05.000138+00:00 · 94736 ticks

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

Today: 16020 decisions in 3204 calls, $0.2232 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-12T17:53 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-12T17:53 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-12T17:53 | 1 / 4 / 0 | ETH-USD 56% |  |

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
| 22 | Squeeze breakout · 1h | breakout | 81.31 | -18.69 | 97 | 20.6 | -14.37 | -4.67 | -15.80 | 60 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -5.21 | -1.39 | -11.99 | 93 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.46 | -3.54 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -24.14 | -4.24 | -26.16 | 158 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -21.16 | -4.51 | -23.45 | 218 |
| 28 | Connors RSI(2) · 1h | reversion | 73.25 | -26.75 | 282 | 40.1 | -16.54 | -6.65 | -17.99 | 74 |
| 29 | Parabolic SAR · 1h | trend | 72.70 | -27.30 | 274 | 29.9 | -26.04 | -5.45 | -27.32 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.81 | -28.19 | 235 | 33.6 | -20.81 | -8.73 | -21.30 | 54 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.93 | -29.07 | 3 | 0.0 | -21.83 | -2.49 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.31 | -30.69 | 32 | 37.5 | -60.64 | -2.97 | -67.33 | 23 |
| 33 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 34 | Keltner breakout · 1h | breakout | 68.67 | -31.33 | 179 | 24.6 | -28.88 | -6.59 | -30.09 | 134 |
| 35 | Donchian 55/20 · 1h | breakout | 68.64 | -31.36 | 116 | 13.8 | -31.27 | -7.78 | -31.86 | 77 |
| 36 | ADX DI cross · 1h | trend | 67.92 | -32.08 | 333 | 21.0 | -40.71 | -6.92 | -41.49 | 306 |
| 37 | Daily: Momentum burst | daily | 64.80 | -35.20 | 39 | 15.4 | -37.10 | -5.06 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.89 | -36.11 | 266 | 21.8 | -39.42 | -6.65 | -40.12 | 213 |
| 39 | Max aggression: 1-day momentum | meta | 63.34 | -36.66 | 41 | 26.8 | -63.36 | -4.13 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.97 | -38.03 | 259 | 24.7 | -35.89 | -8.84 | -36.27 | 191 |
| 41 | MACD zero-line · 1h | trend | 61.46 | -38.54 | 238 | 21.8 | -31.77 | -7.31 | -32.07 | 190 |
| 42 | RSI momentum · 1h | momentum | 61.19 | -38.81 | 243 | 16.9 | -39.55 | -7.93 | -40.13 | 184 |
| 43 | Hold BTC | benchmark | 60.90 | -39.10 | 7 | 14.3 | -42.83 | -4.78 | -51.56 | 1 |
| 44 | Donchian 20/10 · 1h | breakout | 60.66 | -39.34 | 227 | 19.4 | -36.76 | -7.09 | -37.51 | 178 |
| 45 | Stochastic reversion · 1h | reversion | 60.21 | -39.79 | 531 | 36.7 | -38.81 | -3.97 | -40.30 | 453 |
| 46 | EMA 20/50 cross · 1h | trend | 59.96 | -40.04 | 168 | 9.5 | -37.08 | -9.22 | -37.94 | 119 |
| 47 | Heikin-Ashi · 1h | trend | 57.62 | -42.38 | 706 | 24.8 | -42.70 | -7.24 | -43.22 | 612 |
| 48 | OBV trend · 1h | momentum | 57.24 | -42.76 | 414 | 19.6 | -41.83 | -9.34 | -41.96 | 205 |
| 49 | Triple EMA stack · 1h | trend | 56.82 | -43.18 | 217 | 14.3 | -39.28 | -8.98 | -39.47 | 148 |
| 50 | ROC + volume · 1h | momentum | 56.77 | -43.23 | 559 | 27.2 | -39.34 | -6.94 | -39.71 | 307 |
| 51 | EMA 9/21 cross · 1h | trend | 55.79 | -44.21 | 368 | 13.9 | -39.68 | -7.98 | -40.12 | 290 |
| 52 | MACD cross · 1h | trend | 51.82 | -48.18 | 602 | 22.1 | -54.28 | -8.46 | -54.97 | 506 |
| 53 | MFI reversion · 1h | reversion | 51.77 | -48.23 | 675 | 32.7 | -40.30 | -5.78 | -43.41 | 194 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.45 | -9.97 | -61.78 | 687 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.64 | -9.38 | -57.93 | 597 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.07 | -37.63 | -99.07 | 5418 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.94 | -29.61 | -83.94 | 1395 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.30 | -41.92 | -93.30 | 2313 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.70 | -26.21 | -90.70 | 1863 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.69 | -29.97 | -89.69 | 2171 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.73 | -24.50 | -84.73 | 1743 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.86 | -42.42 | -97.86 | 3349 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.10 | -43.20 | -96.10 | 3228 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.67 | -33.66 | -92.67 | 2166 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.34 | -29.89 | -79.34 | 1501 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -52.75 | -99.74 | 6316 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.80 | -32.33 | -92.80 | 2444 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.21 | -33.20 | -93.21 | 2944 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.16 | -99.79 | 5939 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.44 | -36.54 | -92.44 | 2146 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.91 | -18.94 | -50.91 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.37 | -23.39 | -82.39 | 1766 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.25 | -10.99 | -59.35 | 1139 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.84 | -48.14 | -96.84 | 3062 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -17.62 | -1.84 | -25.03 | 185 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.37 | -7.61 | -51.13 | 512 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -53.97 | -99.22 | 5149 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.54 | -21.78 | -70.60 | 1207 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.34 | -38.14 | -94.34 | 2645 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.88 | -4.82 | -43.59 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.22 | -4.86 | -47.16 | 266 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.38 | -28.70 | -82.38 | 1558 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -58.95 | -99.75 | 6476 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.04 | -28.97 | -93.10 | 2551 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.28 | -21.15 | -86.40 | 2056 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.94 | -28.48 | -91.94 | 2149 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -46.39 | -98.39 | 4072 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.87 | -41.68 | -90.87 | 2238 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.30 | -27.61 | -66.30 | 747 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.90 | -19.91 | -67.90 | 1087 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.12 | -16.81 | -87.33 | 1882 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.29 | -45.21 | -98.29 | 4458 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -91.16 | -99.92 | 7988 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.44 | -5.29 | -44.91 | 292 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-12T12:00 | Triple EMA stack · 1h | buy | ETH-USD | 14.23 | — | entry signal |
| 2026-12-12T11:20 | MACD zero-line · 1h | buy | XRP-USD | 3.06 | — | rebalance up |
| 2026-12-12T11:20 | MACD zero-line · 1h | sell | ETH-USD | 3.06 | -0.01 | rebalance down |
| 2026-12-12T11:00 | MFI reversion · 1h | sell | ETH-USD | 5.88 | 0.11 | exit signal |
| 2026-12-12T11:00 | OBV trend · 1h | buy | ETH-USD | 14.34 | — | entry signal |
| 2026-12-12T11:00 | RSI momentum · 1h | buy | BTC-USD | 15.31 | — | entry signal |
| 2026-12-12T11:00 | MACD zero-line · 1h | buy | XRP-USD | 6.18 | — | entry signal |
| 2026-12-12T11:00 | MACD zero-line · 1h | sell | SOL-USD | 3.07 | -0.01 | rebalance down |
| 2026-12-12T11:00 | MACD zero-line · 1h | sell | BTC-USD | 3.10 | -0.00 | rebalance down |
| 2026-12-12T11:00 | EMA 20/50 cross · 1h | buy | ETH-USD | 15.00 | — | entry signal |
| 2026-12-12T09:00 | Heikin-Ashi · 1h | buy | ETH-USD | 14.41 | — | entry |
| 2026-12-12T09:00 | Heikin-Ashi · 1h | sell | SOL-USD | 9.63 | 0.02 | exit signal |
| 2026-12-12T09:00 | Heikin-Ashi · 1h | sell | BTC-USD | 4.78 | 0.01 | exit signal |
| 2026-12-12T09:00 | MACD zero-line · 1h | buy | SOL-USD | 15.34 | — | entry signal |
| 2026-12-12T07:00 | ADX DI cross · 1h | buy | ETH-USD | 10.32 | — | entry signal |
| 2026-12-12T07:00 | ADX DI cross · 1h | sell | SOL-USD | 4.70 | -0.00 | rebalance down |
| 2026-12-12T07:00 | ADX DI cross · 1h | sell | BTC-USD | 5.62 | -0.02 | rebalance down |
| 2026-12-12T05:00 | MFI reversion · 1h | sell | BTC-USD | 5.90 | 0.13 | exit signal |
| 2026-12-12T05:00 | Donchian 20/10 · 1h | buy | SOL-USD | 5.15 | — | entry signal |
| 2026-12-12T05:00 | Donchian 20/10 · 1h | buy | DOGE-USD | 12.13 | — | entry signal |
| 2026-12-12T05:00 | Donchian 20/10 · 1h | sell | BTC-USD | 3.08 | 0.01 | rebalance down |
| 2026-12-12T05:00 | ADX DI cross · 1h | buy | XRP-USD | 3.42 | — | entry signal |
| 2026-12-12T05:00 | ADX DI cross · 1h | sell | DOGE-USD | 3.42 | 0.00 | rebalance down |
| 2026-12-12T05:00 | MACD zero-line · 1h | buy | ETH-USD | 15.35 | — | entry signal |
| 2026-12-12T05:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 5.77 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-14 17:53:05.000138+00:00 -> 2026-12-12 18:03:05.000138+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
