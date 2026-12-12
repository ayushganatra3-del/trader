# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-12T08:55:05.000130+00:00 · 94201 ticks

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

Today: 7995 decisions in 1599 calls, $0.1114 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-12T08:55 | 1 / 3 / 1 | ETH-USD 14% |  |
| Breezy | 2026-12-12T08:55 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-12T08:55 | 3 / 2 / 0 | ETH-USD 67% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SOXL | 2.20 | +13.94% | 7 |
| MACD zero-line | UPRO | 2.08 | +2.25% | 4 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| Candlestick reversal | ETHU | 1.67 | +16.01% | 20 |
| Stochastic reversion | SQQQ | 1.57 | +6.57% | 16 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.97 | 13.97 | 0 | — | 8.46 | 2.80 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.03 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.67 | 3.62 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.60 | 1.60 | 0 | — | -1.01 | -0.13 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.83 | -3.17 | 0 | — | -3.61 | -0.59 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Hold SPY | benchmark | 94.03 | -5.97 | 0 | — | -9.37 | -2.31 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.31 | -7.69 | 80 | 46.2 | -2.04 | -0.15 | -13.58 | 67 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -7.26 | -8.28 | -7.67 | 48 |
| 14 | Agent (rotation) | meta | 90.40 | -9.60 | 329 | 32.8 | -1.84 | -0.41 | -9.23 | 234 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.89 | -10.11 | 0 | — | -13.32 | -2.72 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.98 | -0.47 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.10 | -13.90 | 131 | 22.1 | -7.43 | -6.19 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.15 | -18.85 | 97 | 20.6 | -14.54 | -4.74 | -15.80 | 60 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -5.04 | -1.36 | -11.99 | 96 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.45 | -3.54 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -23.89 | -4.19 | -25.92 | 159 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -21.31 | -4.54 | -23.45 | 218 |
| 28 | Connors RSI(2) · 1h | reversion | 73.25 | -26.75 | 282 | 40.1 | -16.54 | -6.65 | -17.99 | 74 |
| 29 | Parabolic SAR · 1h | trend | 72.70 | -27.30 | 274 | 29.9 | -26.04 | -5.45 | -27.33 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.81 | -28.19 | 235 | 33.6 | -21.03 | -8.75 | -21.52 | 55 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.93 | -29.07 | 3 | 0.0 | -21.83 | -2.49 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.31 | -30.69 | 32 | 37.5 | -60.64 | -2.97 | -67.33 | 23 |
| 33 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 34 | Keltner breakout · 1h | breakout | 68.67 | -31.33 | 179 | 24.6 | -29.89 | -6.86 | -30.09 | 138 |
| 35 | Donchian 55/20 · 1h | breakout | 68.64 | -31.36 | 116 | 13.8 | -31.27 | -7.78 | -31.86 | 77 |
| 36 | ADX DI cross · 1h | trend | 67.77 | -32.23 | 333 | 21.0 | -40.86 | -6.96 | -41.49 | 306 |
| 37 | Daily: Momentum burst | daily | 64.80 | -35.20 | 39 | 15.4 | -37.10 | -5.06 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.92 | -36.09 | 266 | 21.8 | -39.40 | -6.64 | -40.12 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 63.34 | -36.66 | 41 | 26.8 | -63.36 | -4.13 | -64.47 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.85 | -38.15 | 259 | 24.7 | -36.02 | -8.89 | -36.27 | 191 |
| 41 | MACD zero-line · 1h | trend | 61.34 | -38.66 | 238 | 21.8 | -32.08 | -7.39 | -32.22 | 189 |
| 42 | RSI momentum · 1h | momentum | 61.26 | -38.74 | 243 | 16.9 | -39.45 | -7.90 | -40.12 | 181 |
| 43 | Donchian 20/10 · 1h | breakout | 60.54 | -39.46 | 227 | 19.4 | -37.66 | -7.33 | -38.29 | 180 |
| 44 | Hold BTC | benchmark | 60.43 | -39.57 | 7 | 14.3 | -42.89 | -4.87 | -51.56 | 1 |
| 45 | Stochastic reversion · 1h | reversion | 60.21 | -39.79 | 531 | 36.7 | -38.81 | -3.97 | -40.30 | 453 |
| 46 | EMA 20/50 cross · 1h | trend | 60.02 | -39.98 | 168 | 9.5 | -36.67 | -9.07 | -37.82 | 115 |
| 47 | Heikin-Ashi · 1h | trend | 57.77 | -42.23 | 703 | 24.6 | -42.83 | -7.27 | -43.12 | 613 |
| 48 | OBV trend · 1h | momentum | 57.36 | -42.64 | 414 | 19.6 | -41.87 | -9.31 | -42.09 | 203 |
| 49 | Triple EMA stack · 1h | trend | 56.93 | -43.07 | 217 | 14.3 | -39.16 | -8.94 | -39.50 | 146 |
| 50 | ROC + volume · 1h | momentum | 56.89 | -43.12 | 559 | 27.2 | -39.70 | -7.03 | -39.84 | 308 |
| 51 | EMA 9/21 cross · 1h | trend | 55.70 | -44.30 | 368 | 13.9 | -39.72 | -8.00 | -40.00 | 289 |
| 52 | MFI reversion · 1h | reversion | 51.78 | -48.22 | 674 | 32.6 | -40.76 | -5.75 | -43.41 | 196 |
| 53 | MACD cross · 1h | trend | 51.74 | -48.26 | 602 | 22.1 | -54.35 | -8.49 | -54.95 | 507 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.34 | -9.91 | -61.67 | 687 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.64 | -9.38 | -57.93 | 597 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.06 | -37.10 | -99.06 | 5424 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.78 | -29.08 | -84.03 | 1395 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.17 | -40.84 | -93.26 | 2310 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.55 | -25.76 | -90.76 | 1862 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.46 | -29.24 | -89.58 | 2166 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.82 | -25.05 | -84.82 | 1749 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.82 | -41.33 | -97.83 | 3346 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.01 | -42.57 | -96.03 | 3226 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.50 | -33.48 | -92.50 | 2161 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.69 | -29.61 | -78.97 | 1493 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -51.90 | -99.74 | 6320 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.65 | -31.74 | -92.71 | 2441 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.27 | -33.98 | -93.27 | 2945 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.85 | -99.79 | 5934 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.31 | -35.64 | -92.36 | 2142 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.12 | -18.26 | -50.15 | 647 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.23 | -23.27 | -82.39 | 1766 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.12 | -11.25 | -59.54 | 1146 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.75 | -47.94 | -96.78 | 3057 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -21.97 | -2.29 | -32.43 | 195 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.37 | -7.61 | -51.13 | 512 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -52.63 | -99.22 | 5150 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.97 | -21.57 | -70.32 | 1203 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.19 | -37.61 | -94.23 | 2639 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.90 | -4.83 | -43.60 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.23 | -4.87 | -47.16 | 266 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.35 | -28.37 | -82.40 | 1564 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -56.98 | -99.75 | 6471 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.05 | -28.86 | -93.14 | 2553 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.37 | -21.12 | -86.51 | 2061 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.94 | -28.40 | -91.97 | 2148 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.40 | -45.62 | -98.40 | 4073 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.74 | -41.16 | -90.81 | 2239 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.01 | -27.25 | -66.25 | 747 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.66 | -19.64 | -68.22 | 1089 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.97 | -16.77 | -87.18 | 1872 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -44.44 | -98.31 | 4460 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -84.27 | -99.92 | 7984 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.71 | -5.33 | -44.94 | 293 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-12T05:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 3.38 | — | rebalance up |
| 2026-12-12T05:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 3.21 | 0.00 | rebalance down |
| 2026-12-12T05:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 5.94 | -0.02 | rebalance down |
| 2026-12-12T04:00 | MACD zero-line · 1h | buy | DOGE-USD | 15.35 | — | entry signal |
| 2026-12-12T04:00 | MACD zero-line · 1h | buy | BTC-USD | 15.35 | — | entry signal |
| 2026-12-12T03:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 4.59 | — | entry signal |
| 2026-12-12T03:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 2.78 | -0.01 | rebalance down |
| 2026-12-12T02:00 | Squeeze breakout · 1h | buy | BTC-USD | 20.29 | — | entry signal |
| 2026-12-12T02:00 | Bollinger breakout · 1h | buy | BTC-USD | 15.47 | — | entry signal |
| 2026-12-12T02:00 | ADX DI cross · 1h | buy | SOL-USD | 15.99 | — | entry signal |
| 2026-12-12T02:00 | ADX DI cross · 1h | buy | DOGE-USD | 16.95 | — | entry signal |
| 2026-12-12T02:00 | ADX DI cross · 1h | buy | BTC-USD | 16.95 | — | entry signal |
| 2026-12-12T02:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 13.94 | — | entry signal |
| 2026-12-12T02:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 13.94 | — | entry signal |
| 2026-12-12T01:00 | Donchian 20/10 · 1h | buy | BTC-USD | 15.14 | — | entry signal |
| 2026-12-12T01:00 | Heikin-Ashi · 1h | buy | BTC-USD | 4.77 | — | entry signal |
| 2026-12-12T01:00 | Heikin-Ashi · 1h | sell | SOL-USD | 4.77 | -0.01 | rebalance down |
| 2026-12-12T00:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.39 | — | entry signal |
| 2026-12-11T23:00 | VWAP reversion · 1h | sell | SOL-USD | 19.01 | 0.12 | exit signal |
| 2026-12-11T22:00 | MACD cross · 1h | buy | SOL-USD | 1.99 | — | entry signal |
| 2026-12-11T21:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 14.39 | -0.07 | exit signal |
| 2026-12-11T21:00 | MACD cross · 1h | buy | XRP-USD | 3.68 | — | entry signal |
| 2026-12-11T21:00 | MACD cross · 1h | sell | SOL-USD | 5.66 | -0.09 | exit signal |
| 2026-12-11T20:55 | Day trade: Stocks in Play ORB | sell | UPRO | 22.96 | -0.11 | target is flat |
| 2026-12-11T20:55 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | TQQQ | 110.97 | 1.41 | target is flat |
| 2026-12-11T20:55 | Opening range 30m | sell | UPRO | 7.19 | -0.03 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | TQQQ | 7.30 | 0.08 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | TECL | 7.36 | 0.11 | end-of-day flatten |
| 2026-12-11T20:55 | Opening range 30m | sell | SPY | 7.24 | -0.01 | end-of-day flatten |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-14 08:55:05.000130+00:00 -> 2026-12-12 09:05:05.000130+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
