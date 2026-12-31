# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T15:55:05.000118+00:00 · 121702 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.73 (-24.27%)

Closed trades 394, win rate 40.4%, fees £9.53, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.09 | -0.07 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, KYMR 12%, PRLD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 23.05 · VIX 16.82 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 20361 decisions in 2835 calls, $0.2675 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T15:55 | 10 / 11 / 9 | cash |  |
| Breezy | 2026-12-31T15:55 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-31T15:55 | 4 / 23 / 3 | COIN 56% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| Stochastic reversion · 1h | MSFT | 2.08 | +2.67% | 3 |
| Bollinger reversion | ETHU | 1.98 | +2.81% | 10 |
| RSI(14) reversion | ETHU | 1.94 | +3.33% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.12 | 21.12 | 0 | — | 7.07 | 2.61 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.22 | 14.22 | 54 | 42.6 | 16.35 | 3.50 | -4.02 | 16 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.96 | 4.96 | 42 | 54.8 | 2.85 | 0.60 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.08 | -0.21 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 11.47 | 3.30 | -3.76 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.38 | 0.38 | 0 | — | -0.32 | 0.09 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 10 | Copy: Insider buying | copy | 98.83 | -1.17 | 97 | 45.4 | 13.82 | 2.17 | -12.34 | 76 |
| 11 | Hold SPY | benchmark | 98.11 | -1.89 | 0 | — | -4.33 | -0.89 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Agent (rotation) | meta | 94.88 | -5.12 | 420 | 35.7 | 6.16 | 1.70 | -7.47 | 214 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.11 | -5.89 | 0 | — | -5.23 | -0.91 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.42 | -7.58 | 66 | 25.8 | -7.07 | -0.80 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.76 | -5.62 | -6.08 | 13 |
| 19 | Opening range 30m | breakout | 83.56 | -16.44 | 720 | 36.0 | -6.16 | -1.74 | -11.06 | 458 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.30 | -2.18 | -11.85 | 69 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 79.61 | -20.39 | 28 | 21.4 | -11.17 | -2.93 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.18 | -20.82 | 169 | 21.3 | -12.76 | -4.68 | -14.06 | 59 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 76.82 | -23.18 | 3 | 0.0 | -8.72 | -0.84 | -23.39 | 1 |
| 26 | Agent | meta | 75.73 | -24.27 | 394 | 40.4 | -16.16 | -3.37 | -19.16 | 200 |
| 27 | Parabolic SAR · 1h | trend | 75.61 | -24.39 | 346 | 29.8 | -17.91 | -2.92 | -26.56 | 199 |
| 28 | VWAP reversion · 1h | reversion | 73.79 | -26.21 | 266 | 40.6 | -21.87 | -3.94 | -22.60 | 134 |
| 29 | Opening range 15m | breakout | 71.38 | -28.62 | 930 | 33.8 | -15.46 | -4.24 | -16.40 | 603 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -19.79 | -2.86 | -27.14 | 31 |
| 31 | Keltner breakout · 1h | breakout | 69.06 | -30.94 | 241 | 28.6 | -25.66 | -5.72 | -26.68 | 163 |
| 32 | ADX DI cross · 1h | trend | 69.05 | -30.95 | 393 | 22.9 | -27.35 | -4.70 | -31.84 | 281 |
| 33 | Volume breakout · 1h | breakout | 68.62 | -31.38 | 293 | 33.8 | -17.14 | -5.99 | -18.57 | 61 |
| 34 | RSI momentum · 1h | momentum | 66.83 | -33.17 | 296 | 22.0 | -24.80 | -4.53 | -29.75 | 175 |
| 35 | Supertrend · 1h | trend | 66.11 | -33.90 | 324 | 26.5 | -20.51 | -3.51 | -26.04 | 187 |
| 36 | Bollinger breakout · 1h | breakout | 65.85 | -34.15 | 337 | 28.2 | -24.69 | -4.80 | -28.58 | 207 |
| 37 | Ichimoku · 1h | trend | 65.24 | -34.76 | 173 | 17.3 | -16.20 | -4.01 | -22.09 | 94 |
| 38 | Donchian 55/20 · 1h | breakout | 64.69 | -35.31 | 155 | 16.1 | -26.38 | -6.31 | -27.55 | 100 |
| 39 | Hold BTC | benchmark | 64.46 | -35.54 | 7 | 14.3 | -35.64 | -3.36 | -49.18 | 1 |
| 40 | Connors RSI(2) · 1h | reversion | 63.47 | -36.53 | 390 | 37.9 | -18.00 | -9.89 | -18.06 | 135 |
| 41 | Max aggression: 1-day momentum | meta | 62.96 | -37.04 | 53 | 30.2 | -28.64 | -0.83 | -55.29 | 36 |
| 42 | Donchian 20/10 · 1h | breakout | 61.98 | -38.02 | 294 | 23.5 | -24.32 | -4.59 | -26.55 | 185 |
| 43 | MACD zero-line · 1h | trend | 61.59 | -38.41 | 291 | 25.8 | -22.55 | -4.84 | -24.17 | 160 |
| 44 | Stochastic reversion · 1h | reversion | 60.31 | -39.69 | 668 | 39.4 | -32.35 | -3.33 | -36.36 | 433 |
| 45 | EMA 20/50 cross · 1h | trend | 59.35 | -40.65 | 197 | 11.7 | -27.29 | -6.40 | -27.45 | 116 |
| 46 | Heikin-Ashi · 1h | trend | 58.72 | -41.28 | 848 | 26.8 | -35.21 | -5.21 | -37.87 | 600 |
| 47 | Max aggression: 5-day momentum | meta | 58.07 | -41.93 | 41 | 36.6 | -46.06 | -1.61 | -58.72 | 24 |
| 48 | ROC + volume · 1h | momentum | 57.54 | -42.46 | 711 | 29.4 | -30.62 | -4.80 | -34.29 | 314 |
| 49 | EMA 9/21 cross · 1h | trend | 57.46 | -42.54 | 441 | 17.5 | -24.20 | -4.32 | -29.53 | 248 |
| 50 | Triple EMA stack · 1h | trend | 57.30 | -42.70 | 280 | 17.1 | -29.71 | -6.34 | -30.42 | 164 |
| 51 | OBV trend · 1h | momentum | 55.87 | -44.13 | 550 | 21.5 | -35.22 | -7.90 | -35.82 | 247 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.82 | -8.22 | -57.03 | 615 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -51.22 | -7.90 | -51.69 | 584 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.64 | -31.99 | -98.64 | 5281 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.02 | -25.48 | -83.31 | 1340 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.43 | -37.67 | -92.50 | 2249 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.16 | -22.91 | -88.46 | 1770 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.18 | -26.31 | -88.42 | 2134 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.68 | -23.16 | -82.68 | 1773 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.27 | -37.05 | -97.30 | 3194 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.55 | -37.35 | -95.55 | 3210 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.66 | -31.19 | -91.68 | 2268 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.39 | -28.27 | -79.50 | 1487 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.63 | -46.16 | -99.63 | 5949 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -38.35 | -5.23 | -44.47 | 474 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.88 | -25.95 | -90.13 | 2321 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.53 | -36.00 | -93.53 | 2982 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.51 | -99.68 | 5658 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.45 | -33.06 | -91.51 | 2080 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.03 | -23.41 | -54.03 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.41 | -23.93 | -83.61 | 1891 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.91 | -9.05 | -53.93 | 1119 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.59 | -42.34 | -95.59 | 3002 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.15 | -3.87 | -33.25 | 199 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.22 | -5.41 | -45.54 | 461 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.99 | -47.29 | -98.99 | 4842 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.30 | -19.46 | -68.49 | 1220 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.71 | -33.18 | -92.79 | 2586 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.47 | -3.87 | -39.51 | 399 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.31 | -5.02 | -46.29 | 231 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.81 | -25.13 | -80.52 | 1540 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -47.40 | -99.63 | 6078 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.56 | -28.38 | -92.56 | 2397 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.14 | -22.83 | -86.21 | 1919 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.07 | -27.72 | -91.11 | 2067 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.98 | -41.02 | -97.98 | 3851 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.57 | -35.41 | -89.91 | 2197 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.44 | -21.62 | -63.44 | 808 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.19 | -14.63 | -60.97 | 1070 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.90 | -16.02 | -85.96 | 1852 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.96 | -42.24 | -97.96 | 4230 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.33 | -99.89 | 7688 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.30 | -5.51 | -39.49 | 187 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.33 | -4.97 | -44.00 | 243 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T15:55 | Keltner breakout · 1h | buy | MSTR | 6.84 | — | rebalance up |
| 2026-12-31T15:55 | Keltner breakout · 1h | buy | BITX | 3.61 | — | rebalance up |
| 2026-12-31T15:55 | Keltner breakout · 1h | sell | ETH-USD | 13.80 | -0.26 | stop-loss |
| 2026-12-31T15:55 | Bollinger breakout · 1h | buy | MSTR | 6.54 | — | rebalance up |
| 2026-12-31T15:55 | Bollinger breakout · 1h | buy | ETHU | 3.43 | — | rebalance up |
| 2026-12-31T15:55 | Bollinger breakout · 1h | buy | BITX | 3.45 | — | rebalance up |
| 2026-12-31T15:55 | Bollinger breakout · 1h | sell | ETH-USD | 16.42 | -0.03 | stop-loss |
| 2026-12-31T15:55 | Donchian 55/20 · 1h | sell | SOL-USD | 9.24 | -0.27 | stop-loss |
| 2026-12-31T15:55 | Donchian 20/10 · 1h | buy | MSTR | 8.86 | — | entry |
| 2026-12-31T15:55 | Donchian 20/10 · 1h | sell | SOL-USD | 10.08 | -0.39 | stop-loss |
| 2026-12-31T15:55 | OBV trend · 1h | sell | SOL-USD | 5.46 | -0.26 | stop-loss |
| 2026-12-31T15:55 | RSI momentum · 1h | buy | SQQQ | 7.70 | — | rebalance up |
| 2026-12-31T15:55 | RSI momentum · 1h | sell | SOL-USD | 8.20 | -0.38 | stop-loss |
| 2026-12-31T15:55 | RSI momentum · 1h | sell | DOGE-USD | 8.34 | -0.25 | stop-loss |
| 2026-12-31T15:55 | Triple EMA stack · 1h | sell | SOL-USD | 14.33 | -0.36 | stop-loss |
| 2026-12-31T15:55 | EMA 20/50 cross · 1h | sell | SOL-USD | 4.89 | -0.14 | stop-loss |
| 2026-12-31T15:55 | EMA 9/21 cross · 1h | buy | MSTR | 3.18 | — | rebalance up |
| 2026-12-31T15:55 | EMA 9/21 cross · 1h | buy | ETH-USD | 3.36 | — | rebalance up |
| 2026-12-31T15:55 | EMA 9/21 cross · 1h | buy | BTC-USD | 3.42 | — | rebalance up |
| 2026-12-31T15:55 | EMA 9/21 cross · 1h | sell | SOL-USD | 5.09 | -0.15 | stop-loss |
| 2026-12-31T15:55 | EMA 9/21 cross · 1h | sell | DOGE-USD | 6.13 | -0.18 | stop-loss |
| 2026-12-31T15:50 | Stochastic reversion · 1h | sell | TECL | 4.60 | -0.07 | stop-loss |
| 2026-12-31T15:40 | Day trade: Open breakout · TQQQ/SQQQ | buy | SQQQ | 105.24 | — | entry |
| 2026-12-31T15:40 | EMA 20/50 cross · 1h | sell | DOGE-USD | 4.04 | -0.13 | stop-loss |
| 2026-12-31T15:30 | Agent (rotation) | buy | SQQQ | 31.56 | — | entry |
| 2026-12-31T15:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | SQQQ | 113.47 | — | entry |
| 2026-12-31T15:30 | Volume breakout · 1h | buy | SQQQ | 17.16 | — | entry signal |
| 2026-12-31T15:30 | Volume breakout · 1h | buy | MSTR | 17.16 | — | entry signal |
| 2026-12-31T15:30 | Keltner breakout · 1h | buy | MSTR | 10.51 | — | entry signal |
| 2026-12-31T15:30 | Keltner breakout · 1h | buy | BITX | 13.98 | — | entry signal |
| 2026-12-31T15:30 | Keltner breakout · 1h | sell | SQQQ | 3.64 | 0.04 | rebalance down |
| 2026-12-31T15:30 | Keltner breakout · 1h | sell | ETH-USD | 3.49 | -0.03 | rebalance down |
| 2026-12-31T15:30 | Bollinger breakout · 1h | buy | MSTR | 10.01 | — | entry signal |
| 2026-12-31T15:30 | Bollinger breakout · 1h | buy | ETHU | 13.33 | — | entry signal |
| 2026-12-31T15:30 | Bollinger breakout · 1h | buy | BITX | 13.33 | — | entry signal |
| 2026-12-31T15:30 | Bollinger breakout · 1h | sell | SQQQ | 3.67 | 0.09 | rebalance down |
| 2026-12-31T15:30 | Donchian 55/20 · 1h | buy | MSTR | 9.31 | — | entry signal |
| 2026-12-31T15:30 | Donchian 55/20 · 1h | buy | ETHU | 9.38 | — | entry signal |
| 2026-12-31T15:30 | Donchian 55/20 · 1h | buy | BITX | 9.38 | — | entry signal |
| 2026-12-31T15:30 | Donchian 55/20 · 1h | sell | SOL-USD | 6.65 | -0.11 | rebalance down |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
