# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T17:41:05.000248+00:00 · 97585 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.90 (-25.10%)

Closed trades 339, win rate 38.3%, fees £8.52, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SOXL | 30.07 | +0.18 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-14 | UTI 12%, LOMA 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 28818 decisions in 3159 calls, $0.3666 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T17:41 | 1 / 19 / 10 | cash |  |
| Breezy | 2026-12-14T17:41 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-14T17:41 | 4 / 20 / 6 | COIN 65% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.03 | +5.21% | 4 |
| Z-score reversion | SOXL | 2.03 | +13.18% | 5 |
| CCI reversion | SQQQ | 1.94 | +6.97% | 10 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| Candlestick reversal | SOXL | 1.71 | +9.58% | 11 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.69 | 14.70 | 0 | — | 7.63 | 2.53 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.04 | 9.04 | 50 | 42.0 | 5.51 | 1.10 | -9.11 | 27 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 2.64 | 0.57 | -17.99 | 27 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 11.75 | 3.53 | -4.07 | 206 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 100.56 | 0.56 | 0 | — | -2.88 | -0.59 | -7.52 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.23 | -1.77 | 0 | — | -3.28 | -0.51 | -12.28 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.70 | -0.48 | -4.38 | 21 |
| 10 | Copy: Insider buying | copy | 95.46 | -4.54 | 80 | 46.2 | 0.36 | 0.24 | -13.58 | 65 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.81 | -3.81 | -4.87 | 1 |
| 12 | Hold SPY | benchmark | 93.97 | -6.03 | 0 | — | -9.83 | -2.41 | -11.39 | 1 |
| 13 | Agent (rotation) | meta | 91.03 | -8.97 | 339 | 32.4 | -6.15 | -1.68 | -8.94 | 249 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -10.50 | -7.42 | -10.50 | 47 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.45 | -10.55 | 0 | — | -12.94 | -2.63 | -14.88 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.85 | -3.76 | -14.13 | 1 |
| 18 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 87.15 | -12.85 | 55 | 23.6 | -15.21 | -2.11 | -26.76 | 43 |
| 19 | Opening range 30m | breakout | 85.78 | -14.22 | 599 | 34.9 | -1.74 | -0.39 | -10.11 | 494 |
| 20 | Trend pullback · 1h | trend | 84.80 | -15.20 | 133 | 21.8 | -8.75 | -6.53 | -9.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Agent (aggressive) | meta | 80.82 | -19.18 | 156 | 41.0 | -3.74 | -0.93 | -11.99 | 93 |
| 23 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -14.75 | -5.23 | -14.75 | 60 |
| 24 | Daily: Bullish score | daily | 78.83 | -21.18 | 27 | 22.2 | -18.62 | -4.75 | -18.82 | 18 |
| 25 | Opening range 15m | breakout | 75.15 | -24.85 | 786 | 32.4 | -14.55 | -3.73 | -17.63 | 654 |
| 26 | VWAP reversion · 1h | reversion | 74.94 | -25.06 | 226 | 40.3 | -21.99 | -3.83 | -23.97 | 143 |
| 27 | Agent | meta | 74.90 | -25.10 | 339 | 38.3 | -20.24 | -4.23 | -23.45 | 214 |
| 28 | Connors RSI(2) · 1h | reversion | 72.84 | -27.16 | 292 | 39.4 | -15.83 | -6.49 | -16.81 | 78 |
| 29 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 236 | 33.9 | -19.28 | -8.45 | -19.45 | 54 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.39 | -28.61 | 3 | 0.0 | -20.50 | -2.28 | -28.08 | 1 |
| 31 | Parabolic SAR · 1h | trend | 68.93 | -31.07 | 286 | 29.0 | -30.10 | -6.20 | -30.93 | 195 |
| 32 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.22 | -6.70 | -29.96 | 136 |
| 33 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.52 | -27.01 | 98 |
| 34 | Donchian 55/20 · 1h | breakout | 67.56 | -32.45 | 120 | 13.3 | -32.07 | -7.99 | -32.60 | 80 |
| 35 | ADX DI cross · 1h | trend | 65.37 | -34.63 | 341 | 20.5 | -42.64 | -7.29 | -43.05 | 300 |
| 36 | Max aggression: 5-day momentum ⏸ | meta | 64.97 | -35.03 | 34 | 35.3 | -63.76 | -3.24 | -68.69 | 24 |
| 37 | Daily: Momentum burst | daily | 64.60 | -35.40 | 39 | 15.4 | -37.43 | -5.08 | -37.87 | 32 |
| 38 | Supertrend · 1h | trend | 62.87 | -37.13 | 271 | 21.8 | -38.16 | -6.50 | -38.58 | 207 |
| 39 | Max aggression: 1-day momentum | meta | 61.78 | -38.22 | 42 | 26.2 | -61.40 | -3.91 | -61.76 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.04 | -38.96 | 265 | 24.5 | -36.49 | -8.99 | -37.18 | 195 |
| 41 | Stochastic reversion · 1h | reversion | 60.40 | -39.60 | 540 | 36.9 | -36.19 | -3.64 | -38.41 | 429 |
| 42 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -31.96 | -7.13 | -32.18 | 187 |
| 43 | Hold BTC | benchmark | 59.83 | -40.17 | 7 | 14.3 | -43.75 | -4.95 | -51.56 | 1 |
| 44 | RSI momentum · 1h | momentum | 59.69 | -40.31 | 250 | 16.8 | -39.53 | -8.05 | -39.94 | 178 |
| 45 | EMA 20/50 cross · 1h | trend | 58.82 | -41.18 | 171 | 9.4 | -35.03 | -8.26 | -35.46 | 112 |
| 46 | Donchian 20/10 · 1h | breakout | 58.49 | -41.51 | 236 | 19.5 | -38.47 | -7.47 | -38.92 | 180 |
| 47 | Heikin-Ashi · 1h | trend | 56.61 | -43.39 | 719 | 24.6 | -43.67 | -7.46 | -44.06 | 615 |
| 48 | Triple EMA stack · 1h | trend | 55.47 | -44.53 | 225 | 13.8 | -37.96 | -8.52 | -38.15 | 149 |
| 49 | OBV trend · 1h | momentum | 54.36 | -45.64 | 433 | 18.7 | -43.73 | -9.82 | -43.95 | 208 |
| 50 | ROC + volume · 1h | momentum | 53.47 | -46.53 | 572 | 26.7 | -40.64 | -7.14 | -41.40 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 52.74 | -47.26 | 380 | 13.4 | -41.67 | -8.11 | -42.11 | 289 |
| 52 | MFI reversion · 1h | reversion | 51.49 | -48.51 | 684 | 32.9 | -38.76 | -5.58 | -41.18 | 189 |
| 53 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.97 | -9.30 | -59.21 | 669 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.00 | -9.46 | -57.36 | 585 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.15 | -39.02 | -99.15 | 5419 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.51 | -29.22 | -84.55 | 1399 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.41 | -40.47 | -93.42 | 2302 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.90 | -26.32 | -90.91 | 1841 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.12 | -29.84 | -90.14 | 2157 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.56 | -23.99 | -84.58 | 1734 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -41.65 | -97.90 | 3295 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.14 | -41.33 | -96.14 | 3205 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.38 | -31.52 | -92.46 | 2114 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.55 | -28.75 | -79.57 | 1493 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -51.56 | -99.74 | 6268 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.70 | -8.36 | -54.02 | 495 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.88 | -31.78 | -92.92 | 2421 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.32 | -32.05 | -93.32 | 2938 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -56.74 | -99.79 | 5841 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.52 | -35.91 | -92.57 | 2122 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.07 | -18.90 | -51.40 | 647 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.66 | -23.26 | -82.72 | 1767 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.85 | -11.54 | -59.87 | 1152 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.81 | -46.38 | -96.81 | 3031 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.37 | -3.79 | -45.12 | 238 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -48.15 | -7.25 | -48.55 | 495 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -52.33 | -99.19 | 5090 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.97 | -21.30 | -70.97 | 1198 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.38 | -36.75 | -94.42 | 2613 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.07 | -4.51 | -40.09 | 426 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.65 | -4.33 | -44.59 | 257 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.82 | -28.29 | -82.87 | 1546 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -57.48 | -99.75 | 6383 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.65 | -28.87 | -92.68 | 2516 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.75 | -20.98 | -85.78 | 2054 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.94 | -28.77 | -91.97 | 2133 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -46.19 | -98.36 | 4050 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.60 | -39.60 | -90.64 | 2182 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.11 | -27.83 | -67.11 | 764 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.54 | -19.72 | -67.57 | 1080 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.11 | -16.37 | -86.17 | 1873 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -43.73 | -98.28 | 4426 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -83.79 | -99.92 | 7889 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.67 | -4.96 | -42.42 | 269 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T17:35 | Agent (aggressive) | buy | SOXL | 40.29 | — | following Z-score reversion, Candlestick reversal |
| 2026-12-14T17:35 | Agent | buy | SOXL | 29.89 | — | following Z-score reversion, Candlestick reversal |
| 2026-12-14T17:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | SQQQ | 110.29 | — | entry |
| 2026-12-14T17:30 | Connors RSI(2) · 1h | buy | META | 18.18 | — | entry signal |
| 2026-12-14T17:30 | OBV trend · 1h | sell | META | 14.09 | -0.30 | exit signal |
| 2026-12-14T17:30 | ROC + volume · 1h | sell | NVDA | 13.34 | -0.24 | exit signal |
| 2026-12-14T17:30 | Trend pullback · 1h | buy | SQQQ | 21.26 | — | entry signal |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | buy | TSLA | 4.59 | — | rebalance up |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | sell | TQQQ | 9.16 | -0.42 | exit signal |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | sell | QQQ | 9.45 | -0.15 | exit signal |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | sell | GOOGL | 9.49 | -0.15 | exit signal |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | sell | ETHU | 9.43 | -0.17 | exit signal |
| 2026-12-14T17:30 | ADX DI cross · 1h | sell | LABU | 16.37 | -0.40 | exit signal |
| 2026-12-14T17:30 | Parabolic SAR · 1h | sell | META | 18.17 | 0.09 | exit signal |
| 2026-12-14T17:30 | Supertrend · 1h | sell | META | 13.33 | 0.29 | exit signal |
| 2026-12-14T17:30 | MACD cross · 1h | sell | UPRO | 3.35 | -0.07 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | TQQQ | 4.93 | -0.21 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | SPY | 5.10 | -0.05 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | SOXL | 3.23 | -0.03 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | QQQ | 5.72 | -0.04 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | NVDA | 4.61 | -0.05 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | META | 3.33 | -0.07 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | LABU | 4.23 | -0.10 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | IWM | 1.19 | -0.01 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | GOOGL | 4.26 | -0.07 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | BITX | 3.44 | -0.00 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | AMZN | 3.44 | -0.01 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | AMD | 3.43 | -0.05 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | EMA 9/21 cross · 1h | buy | TSLA | 13.19 | — | entry signal |
| 2026-12-14T17:30 | EMA 9/21 cross · 1h | sell | AMD | 13.07 | -0.41 | exit signal |
| 2026-12-14T17:20 | MFI reversion · 1h | buy | TSLA | 3.08 | — | rebalance up |
| 2026-12-14T17:20 | MFI reversion · 1h | sell | UPRO | 4.66 | -0.06 | stop-loss |
| 2026-12-14T17:20 | MFI reversion · 1h | sell | SPY | 4.71 | -0.04 | stop-loss |
| 2026-12-14T17:20 | MFI reversion · 1h | sell | MSFT | 4.70 | -0.05 | stop-loss |
| 2026-12-14T17:20 | ROC + volume · 1h | buy | TSLA | 5.54 | — | rebalance up |
| 2026-12-14T17:20 | ROC + volume · 1h | buy | NVDA | 5.69 | — | rebalance up |
| 2026-12-14T17:20 | ROC + volume · 1h | buy | AMZN | 5.58 | — | rebalance up |
| 2026-12-14T17:20 | ROC + volume · 1h | sell | SOXL | 7.16 | -0.74 | stop-loss |
| 2026-12-14T17:20 | ROC + volume · 1h | sell | QQQ | 7.76 | -0.14 | stop-loss |
| 2026-12-14T17:20 | ROC + volume · 1h | sell | AMD | 7.54 | -0.36 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 17:41:05.000248+00:00 -> 2026-12-14 17:51:05.000248+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
