# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T18:11:05.000158+00:00 · 97614 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.54 (-25.46%)

Closed trades 339, win rate 38.3%, fees £8.52, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SOXL | 29.70 | -0.19 |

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

Today: 31434 decisions in 3246 calls, $0.3973 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T18:11 | 1 / 8 / 21 | cash |  |
| Breezy | 2026-12-14T18:11 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-14T18:11 | 4 / 21 / 5 | COIN 62% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.74 | 14.74 | 0 | — | 7.64 | 2.53 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.24 | 1.23 | -9.11 | 27 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 2.64 | 0.57 | -17.99 | 27 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 11.75 | 3.53 | -4.07 | 206 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 100.50 | 0.50 | 0 | — | -2.76 | -0.57 | -7.64 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.23 | -1.77 | 0 | — | -3.28 | -0.51 | -12.28 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.70 | -0.48 | -4.38 | 21 |
| 10 | Copy: Insider buying | copy | 95.56 | -4.44 | 80 | 46.2 | 0.34 | 0.23 | -13.58 | 65 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.88 | -3.88 | -4.87 | 1 |
| 12 | Hold SPY | benchmark | 93.95 | -6.05 | 0 | — | -9.95 | -2.44 | -11.42 | 1 |
| 13 | Agent (rotation) | meta | 91.03 | -8.97 | 339 | 32.4 | -6.15 | -1.68 | -8.94 | 249 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -10.50 | -7.42 | -10.50 | 47 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.45 | -10.55 | 0 | — | -12.94 | -2.63 | -14.88 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.04 | -3.83 | -14.13 | 1 |
| 18 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 87.15 | -12.85 | 55 | 23.6 | -15.21 | -2.11 | -26.76 | 43 |
| 19 | Opening range 30m | breakout | 85.86 | -14.14 | 599 | 34.9 | -1.65 | -0.37 | -10.11 | 494 |
| 20 | Trend pullback · 1h | trend | 84.88 | -15.12 | 133 | 21.8 | -8.66 | -6.54 | -9.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Agent (aggressive) | meta | 80.32 | -19.68 | 156 | 41.0 | -4.32 | -1.11 | -11.99 | 93 |
| 23 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -14.75 | -5.23 | -14.75 | 60 |
| 24 | Daily: Bullish score | daily | 78.80 | -21.20 | 27 | 22.2 | -18.76 | -4.79 | -18.84 | 18 |
| 25 | Opening range 15m | breakout | 75.22 | -24.78 | 786 | 32.4 | -14.47 | -3.71 | -17.63 | 654 |
| 26 | VWAP reversion · 1h | reversion | 74.85 | -25.16 | 226 | 40.3 | -22.10 | -3.85 | -23.97 | 143 |
| 27 | Agent | meta | 74.54 | -25.46 | 339 | 38.3 | -20.63 | -4.33 | -23.45 | 214 |
| 28 | Connors RSI(2) · 1h | reversion | 72.82 | -27.18 | 292 | 39.4 | -15.03 | -6.69 | -15.99 | 77 |
| 29 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 236 | 33.9 | -19.28 | -8.45 | -19.45 | 54 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.32 | -28.68 | 3 | 0.0 | -20.54 | -2.29 | -28.02 | 1 |
| 31 | Parabolic SAR · 1h | trend | 68.93 | -31.07 | 286 | 29.0 | -30.10 | -6.20 | -30.93 | 195 |
| 32 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.29 | -6.73 | -30.04 | 136 |
| 33 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.88 | -6.53 | -27.03 | 98 |
| 34 | Donchian 55/20 · 1h | breakout | 67.60 | -32.40 | 120 | 13.3 | -32.02 | -7.97 | -32.60 | 80 |
| 35 | ADX DI cross · 1h | trend | 65.34 | -34.66 | 341 | 20.5 | -42.66 | -7.30 | -43.03 | 301 |
| 36 | Max aggression: 5-day momentum ⏸ | meta | 64.97 | -35.03 | 34 | 35.3 | -64.20 | -3.28 | -68.69 | 24 |
| 37 | Daily: Momentum burst | daily | 64.65 | -35.35 | 39 | 15.4 | -37.38 | -5.07 | -37.87 | 32 |
| 38 | Supertrend · 1h | trend | 62.75 | -37.25 | 272 | 21.7 | -37.98 | -6.48 | -38.47 | 209 |
| 39 | Max aggression: 1-day momentum | meta | 61.77 | -38.23 | 42 | 26.2 | -61.40 | -3.91 | -61.76 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.04 | -38.96 | 265 | 24.5 | -36.49 | -8.99 | -37.18 | 195 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -31.96 | -7.13 | -32.18 | 187 |
| 42 | Stochastic reversion · 1h | reversion | 60.17 | -39.83 | 541 | 36.8 | -36.47 | -3.68 | -38.41 | 429 |
| 43 | RSI momentum · 1h | momentum | 59.67 | -40.33 | 250 | 16.8 | -39.46 | -8.02 | -39.78 | 178 |
| 44 | Hold BTC | benchmark | 59.52 | -40.48 | 7 | 14.3 | -44.11 | -5.00 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 58.74 | -41.26 | 171 | 9.4 | -35.11 | -8.27 | -35.38 | 112 |
| 46 | Donchian 20/10 · 1h | breakout | 58.47 | -41.53 | 236 | 19.5 | -38.49 | -7.48 | -38.92 | 180 |
| 47 | Heikin-Ashi · 1h | trend | 56.60 | -43.40 | 719 | 24.6 | -43.66 | -7.46 | -44.05 | 615 |
| 48 | Triple EMA stack · 1h | trend | 55.45 | -44.55 | 225 | 13.8 | -37.98 | -8.52 | -38.08 | 149 |
| 49 | OBV trend · 1h | momentum | 54.36 | -45.63 | 433 | 18.7 | -43.69 | -9.83 | -43.94 | 208 |
| 50 | ROC + volume · 1h | momentum | 53.52 | -46.48 | 572 | 26.7 | -40.59 | -7.14 | -41.40 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 52.77 | -47.23 | 380 | 13.4 | -41.64 | -8.11 | -42.16 | 289 |
| 52 | MFI reversion · 1h | reversion | 51.34 | -48.66 | 684 | 32.9 | -38.91 | -5.61 | -41.15 | 189 |
| 53 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.24 | -9.40 | -59.38 | 672 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.95 | -9.51 | -57.14 | 585 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.14 | -38.90 | -99.15 | 5402 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.46 | -29.28 | -84.51 | 1398 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.39 | -40.35 | -93.40 | 2300 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.84 | -26.36 | -90.87 | 1838 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.09 | -29.88 | -90.13 | 2156 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.64 | -23.96 | -84.66 | 1732 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -41.90 | -97.91 | 3297 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.13 | -41.19 | -96.13 | 3201 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.39 | -31.53 | -92.47 | 2119 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.53 | -28.74 | -79.56 | 1492 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -51.57 | -99.74 | 6268 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.88 | -8.40 | -54.07 | 495 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.87 | -31.77 | -92.92 | 2420 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.29 | -32.04 | -93.29 | 2936 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -56.37 | -99.79 | 5853 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.50 | -35.96 | -92.55 | 2122 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.92 | -18.75 | -51.33 | 645 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.66 | -23.25 | -82.73 | 1765 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.78 | -11.52 | -59.84 | 1153 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.80 | -46.21 | -96.80 | 3031 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.89 | -2.94 | -38.48 | 232 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -48.19 | -7.25 | -48.36 | 495 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -52.15 | -99.19 | 5092 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.75 | -21.33 | -70.75 | 1199 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.38 | -36.73 | -94.42 | 2612 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.42 | -4.56 | -40.12 | 426 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.92 | -4.37 | -44.59 | 257 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.75 | -28.10 | -82.82 | 1544 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -57.41 | -99.75 | 6381 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.69 | -28.89 | -92.71 | 2519 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.87 | -20.99 | -85.91 | 2059 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.99 | -28.81 | -92.02 | 2135 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -46.13 | -98.36 | 4047 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.59 | -40.09 | -90.64 | 2185 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.15 | -27.87 | -67.15 | 763 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.57 | -19.73 | -67.63 | 1080 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.19 | -16.41 | -86.23 | 1879 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -43.68 | -98.28 | 4424 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -83.29 | -99.92 | 7883 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.33 | -5.39 | -44.77 | 277 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T18:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | SQQQ | 109.79 | -0.50 | target is flat |
| 2026-12-14T18:00 | Stochastic reversion · 1h | sell | DOGE-USD | 3.16 | -0.08 | stop-loss |
| 2026-12-14T18:00 | Supertrend · 1h | sell | SOL-USD | 15.75 | -0.30 | exit signal |
| 2026-12-14T17:45 | MFI reversion · 1h | buy | BITX | 5.72 | — | entry |
| 2026-12-14T17:45 | OBV trend · 1h | buy | META | 13.59 | — | entry |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 18:11:05.000158+00:00 -> 2026-12-14 18:21:05.000158+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
