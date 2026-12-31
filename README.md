# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T15:25:05.000121+00:00 · 121673 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.74 (-24.26%)

Closed trades 394, win rate 40.4%, fees £9.53, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.10 | -0.06 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, KYMR 12%, PRLD 12%, TEAM 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: <urlopen error timed out> |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 23.05 · VIX 16.82 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 17733 decisions in 2748 calls, $0.2367 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T15:25 | 1 / 4 / 25 | cash |  |
| Breezy | 2026-12-31T15:25 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-31T15:25 | 4 / 19 / 7 | COIN 62% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.66 | 21.66 | 0 | — | 7.54 | 2.77 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 15.58 | 3.36 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 42 | 54.8 | 2.69 | 0.57 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.38 | -0.21 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 11.47 | 3.30 | -3.76 | 196 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 99.54 | -0.46 | 0 | — | -1.15 | -0.08 | -11.14 | 1 |
| 10 | Copy: Insider buying | copy | 98.73 | -1.27 | 97 | 45.4 | 13.70 | 2.15 | -12.34 | 76 |
| 11 | Hold SPY | benchmark | 98.26 | -1.74 | 0 | — | -4.40 | -0.85 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Agent (rotation) | meta | 94.67 | -5.33 | 420 | 35.7 | 5.93 | 1.64 | -7.47 | 213 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.56 | -5.44 | 0 | — | -4.92 | -0.81 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.97 | -8.03 | 66 | 25.8 | -7.53 | -0.87 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.73 | -5.61 | -6.06 | 13 |
| 19 | Opening range 30m | breakout | 83.45 | -16.55 | 720 | 36.0 | -6.27 | -1.78 | -11.06 | 458 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.03 | -2.10 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 79.68 | -20.32 | 28 | 21.4 | -11.19 | -2.91 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.27 | -20.73 | 169 | 21.3 | -12.66 | -4.63 | -14.06 | 59 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.27 | -22.73 | 3 | 0.0 | -8.20 | -0.77 | -23.39 | 1 |
| 26 | Parabolic SAR · 1h | trend | 76.39 | -23.61 | 346 | 29.8 | -17.22 | -2.76 | -26.56 | 198 |
| 27 | Agent | meta | 75.74 | -24.26 | 394 | 40.4 | -16.16 | -3.37 | -19.16 | 200 |
| 28 | VWAP reversion · 1h | reversion | 74.01 | -25.99 | 266 | 40.6 | -21.64 | -3.89 | -22.60 | 134 |
| 29 | Opening range 15m | breakout | 71.29 | -28.71 | 930 | 33.8 | -15.56 | -4.27 | -16.40 | 603 |
| 30 | Keltner breakout · 1h | breakout | 69.83 | -30.17 | 240 | 28.8 | -26.20 | -5.75 | -28.34 | 172 |
| 31 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -20.73 | -2.86 | -27.19 | 31 |
| 32 | ADX DI cross · 1h | trend | 69.32 | -30.68 | 393 | 22.9 | -27.42 | -4.69 | -32.26 | 278 |
| 33 | Volume breakout · 1h | breakout | 68.62 | -31.38 | 293 | 33.8 | -19.75 | -6.76 | -21.15 | 64 |
| 34 | RSI momentum · 1h | momentum | 67.58 | -32.42 | 294 | 22.1 | -24.38 | -4.40 | -30.04 | 173 |
| 35 | Supertrend · 1h | trend | 66.65 | -33.35 | 324 | 26.5 | -22.29 | -3.69 | -28.30 | 189 |
| 36 | Bollinger breakout · 1h | breakout | 66.63 | -33.37 | 336 | 28.0 | -24.06 | -4.62 | -28.82 | 213 |
| 37 | Ichimoku · 1h | trend | 66.26 | -33.74 | 173 | 17.3 | -14.90 | -3.74 | -20.97 | 91 |
| 38 | Donchian 55/20 · 1h | breakout | 65.51 | -34.49 | 154 | 16.2 | -25.46 | -6.10 | -26.73 | 97 |
| 39 | Hold BTC | benchmark | 65.11 | -34.89 | 7 | 14.3 | -35.21 | -3.27 | -49.18 | 1 |
| 40 | Max aggression: 1-day momentum | meta | 64.17 | -35.83 | 53 | 30.2 | -27.26 | -0.74 | -55.29 | 36 |
| 41 | Connors RSI(2) · 1h | reversion | 63.65 | -36.34 | 390 | 37.9 | -17.47 | -9.46 | -17.68 | 136 |
| 42 | Donchian 20/10 · 1h | breakout | 62.61 | -37.39 | 293 | 23.5 | -25.36 | -4.74 | -28.34 | 192 |
| 43 | MACD zero-line · 1h | trend | 61.51 | -38.49 | 291 | 25.8 | -22.65 | -4.87 | -24.12 | 161 |
| 44 | Stochastic reversion · 1h | reversion | 60.58 | -39.42 | 667 | 39.4 | -32.20 | -3.31 | -36.42 | 434 |
| 45 | EMA 20/50 cross · 1h | trend | 59.60 | -40.40 | 194 | 11.3 | -29.04 | -6.45 | -29.22 | 119 |
| 46 | Max aggression: 5-day momentum | meta | 59.03 | -40.97 | 41 | 36.6 | -45.16 | -1.54 | -58.72 | 24 |
| 47 | Heikin-Ashi · 1h | trend | 58.72 | -41.28 | 848 | 26.8 | -35.21 | -5.21 | -37.87 | 600 |
| 48 | ROC + volume · 1h | momentum | 58.15 | -41.85 | 711 | 29.4 | -30.33 | -4.75 | -34.71 | 315 |
| 49 | Triple EMA stack · 1h | trend | 57.95 | -42.05 | 279 | 17.2 | -29.40 | -6.20 | -30.92 | 158 |
| 50 | EMA 9/21 cross · 1h | trend | 57.92 | -42.08 | 439 | 17.5 | -23.41 | -4.13 | -29.46 | 249 |
| 51 | OBV trend · 1h | momentum | 56.37 | -43.63 | 549 | 21.5 | -36.23 | -7.86 | -37.42 | 246 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.15 | -7.98 | -56.36 | 614 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -50.90 | -7.86 | -51.68 | 583 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.63 | -32.00 | -98.63 | 5276 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.14 | -25.49 | -83.36 | 1343 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.46 | -37.71 | -92.50 | 2242 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.14 | -22.90 | -88.44 | 1769 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.19 | -26.33 | -88.45 | 2136 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.75 | -23.17 | -82.75 | 1776 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.29 | -37.08 | -97.30 | 3195 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.50 | -37.37 | -95.50 | 3206 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.74 | -31.18 | -91.74 | 2273 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.45 | -28.33 | -79.51 | 1488 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.63 | -45.81 | -99.63 | 5965 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.75 | -5.12 | -44.47 | 471 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.93 | -25.99 | -90.13 | 2323 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.51 | -36.10 | -93.51 | 2982 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.44 | -99.68 | 5662 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.47 | -33.09 | -91.52 | 2081 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.94 | -23.36 | -53.94 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.36 | -23.88 | -83.62 | 1896 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.41 | -8.88 | -53.67 | 1124 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.59 | -42.34 | -95.59 | 3002 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -43.82 | -5.20 | -46.45 | 205 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -40.97 | -5.37 | -45.54 | 460 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.99 | -47.16 | -98.99 | 4844 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.24 | -19.46 | -68.49 | 1220 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.68 | -33.18 | -92.79 | 2586 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.14 | -3.81 | -39.68 | 398 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.16 | -5.00 | -46.29 | 231 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.80 | -25.23 | -80.49 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -47.21 | -99.63 | 6073 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.51 | -28.24 | -92.51 | 2386 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.39 | -22.69 | -86.39 | 1939 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.00 | -27.48 | -91.02 | 2069 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.97 | -40.74 | -97.97 | 3860 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.55 | -35.36 | -89.88 | 2197 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.41 | -21.62 | -63.41 | 807 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.15 | -14.66 | -60.89 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.92 | -15.93 | -86.09 | 1850 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.96 | -42.02 | -97.96 | 4222 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.41 | -99.89 | 7689 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.31 | -5.51 | -39.51 | 188 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.46 | -4.67 | -42.62 | 238 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T15:25 | Stochastic reversion · 1h | buy | TECL | 3.24 | — | rebalance up |
| 2026-12-31T15:25 | Stochastic reversion · 1h | sell | QQQ | 3.99 | -0.03 | stop-loss |
| 2026-12-31T15:25 | Opening range 30m | buy | SQQQ | 20.87 | — | entry signal |
| 2026-12-31T15:25 | Opening range 15m | buy | SQQQ | 17.83 | — | entry signal |
| 2026-12-31T15:20 | Ichimoku · 1h | sell | DOGE-USD | 16.23 | -0.51 | stop-loss |
| 2026-12-31T15:20 | Triple EMA stack · 1h | buy | SOL-USD | 3.38 | — | rebalance up |
| 2026-12-31T15:20 | Triple EMA stack · 1h | buy | ETHU | 2.92 | — | rebalance up |
| 2026-12-31T15:20 | Triple EMA stack · 1h | buy | BTC-USD | 3.26 | — | rebalance up |
| 2026-12-31T15:20 | Triple EMA stack · 1h | sell | DOGE-USD | 9.68 | -0.26 | stop-loss |
| 2026-12-31T15:10 | Keltner breakout · 1h | sell | BTC-USD | 17.37 | 0.00 | stop-loss |
| 2026-12-31T15:10 | Bollinger breakout · 1h | sell | BTC-USD | 16.47 | 0.03 | stop-loss |
| 2026-12-31T15:10 | ROC + volume · 1h | sell | SOL-USD | 14.19 | -0.20 | stop-loss |
| 2026-12-31T15:10 | Parabolic SAR · 1h | sell | SOL-USD | 19.00 | -0.49 | stop-loss |
| 2026-12-31T15:05 | Keltner breakout · 1h | buy | SQQQ | 5.66 | — | rebalance up |
| 2026-12-31T15:05 | Keltner breakout · 1h | buy | ETHU | 5.84 | — | rebalance up |
| 2026-12-31T15:05 | Keltner breakout · 1h | buy | ETH-USD | 3.52 | — | rebalance up |
| 2026-12-31T15:05 | Keltner breakout · 1h | buy | BTC-USD | 3.88 | — | rebalance up |
| 2026-12-31T15:05 | Keltner breakout · 1h | sell | SOL-USD | 11.48 | -0.30 | stop-loss |
| 2026-12-31T15:05 | Heikin-Ashi · 1h | sell | SOL-USD | 14.33 | -0.39 | stop-loss |
| 2026-12-31T15:00 | Connors RSI(2) · 1h | buy | BTC-USD | 15.98 | — | entry signal |
| 2026-12-31T15:00 | Volume breakout · 1h | sell | BTC-USD | 17.40 | 0.27 | exit signal |
| 2026-12-31T15:00 | Keltner breakout · 1h | buy | ETH-USD | 4.24 | — | rebalance up |
| 2026-12-31T15:00 | Keltner breakout · 1h | sell | DOGE-USD | 11.06 | -0.17 | exit signal |
| 2026-12-31T15:00 | Bollinger breakout · 1h | sell | DOGE-USD | 16.41 | -0.26 | exit signal |
| 2026-12-31T15:00 | Donchian 20/10 · 1h | buy | ETH-USD | 3.62 | — | rebalance up |
| 2026-12-31T15:00 | Donchian 20/10 · 1h | buy | BTC-USD | 3.64 | — | rebalance up |
| 2026-12-31T15:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 8.86 | -0.13 | exit signal |
| 2026-12-31T15:00 | OBV trend · 1h | sell | XRP-USD | 6.26 | -0.09 | exit signal |
| 2026-12-31T15:00 | OBV trend · 1h | sell | DOGE-USD | 5.63 | -0.08 | exit signal |
| 2026-12-31T15:00 | ROC + volume · 1h | sell | DOGE-USD | 14.40 | -0.22 | exit signal |
| 2026-12-31T15:00 | ADX DI cross · 1h | sell | XRP-USD | 8.81 | -0.12 | exit signal |
| 2026-12-31T15:00 | Parabolic SAR · 1h | buy | SOL-USD | 6.53 | — | rebalance up |
| 2026-12-31T15:00 | Parabolic SAR · 1h | buy | PLTR | 6.32 | — | rebalance up |
| 2026-12-31T15:00 | Parabolic SAR · 1h | buy | MSTR | 6.34 | — | rebalance up |
| 2026-12-31T15:00 | Parabolic SAR · 1h | buy | ETHU | 6.49 | — | rebalance up |
| 2026-12-31T15:00 | Parabolic SAR · 1h | sell | ETH-USD | 12.82 | 0.08 | exit signal |
| 2026-12-31T15:00 | Parabolic SAR · 1h | sell | BTC-USD | 12.50 | 0.19 | exit signal |
| 2026-12-31T15:00 | MACD zero-line · 1h | sell | DOGE-USD | 15.26 | -0.22 | exit signal |
| 2026-12-31T14:55 | Day trade: Stocks in Play ORB | sell | MSTR | 23.94 | -0.07 | target is flat |
| 2026-12-31T14:50 | Agent (rotation) | sell | BITX | 7.79 | -0.11 | selected signal exited |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
