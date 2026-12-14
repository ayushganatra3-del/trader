# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T21:40:05.000132+00:00 · 97822 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.42 (-25.58%)

Closed trades 341, win rate 38.4%, fees £8.58, max drawdown -26.28%.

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

### Market regime (QQQ, 2026-12-14)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.50 · VIX 24.26 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.2, META 5.4, PLTR 4.6, QQQ 0.7, LABU 0.6, ETHU 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 47046 decisions in 3870 calls, $0.5812 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T21:40 | 0 / 0 / 5 | cash |  |
| Breezy | 2026-12-14T21:40 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-14T21:40 | 1 / 4 / 0 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.73 | 14.73 | 0 | — | 8.08 | 2.68 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 5.42 | 1.10 | -9.11 | 26 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 4.53 | 0.83 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 10.99 | 3.35 | -4.07 | 205 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 100.41 | 0.41 | 0 | — | -3.81 | -0.84 | -7.98 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.67 | -2.33 | 0 | — | -3.53 | -0.57 | -11.94 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.41 | -4.59 | 81 | 45.7 | 0.29 | 0.23 | -13.58 | 65 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.36 | -3.77 | -4.54 | 1 |
| 12 | Hold SPY | benchmark | 93.49 | -6.51 | 0 | — | -9.74 | -2.40 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 90.98 | -9.02 | 340 | 32.4 | -4.80 | -1.31 | -8.94 | 265 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -10.50 | -7.49 | -10.50 | 47 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.84 | -10.16 | 0 | — | -11.98 | -2.44 | -14.29 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.19 | -11.21 | 19 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.64 | -3.72 | -13.22 | 1 |
| 18 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 87.15 | -12.85 | 55 | 23.6 | -15.21 | -2.13 | -26.76 | 43 |
| 19 | Opening range 30m | breakout | 86.04 | -13.96 | 600 | 35.0 | -1.45 | -0.32 | -10.11 | 494 |
| 20 | Trend pullback · 1h | trend | 85.38 | -14.62 | 133 | 21.8 | -8.14 | -6.58 | -10.09 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.83 | -4.98 | -16.94 | 66 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.66 | -0.94 | -11.99 | 93 |
| 24 | Daily: Bullish score | daily | 78.73 | -21.27 | 27 | 22.2 | -18.06 | -4.69 | -18.59 | 18 |
| 25 | Opening range 15m | breakout | 75.38 | -24.62 | 787 | 32.5 | -12.71 | -3.26 | -17.63 | 645 |
| 26 | VWAP reversion · 1h | reversion | 74.47 | -25.53 | 226 | 40.3 | -22.63 | -3.99 | -23.97 | 143 |
| 27 | Agent | meta | 74.42 | -25.58 | 341 | 38.4 | -20.69 | -4.38 | -23.45 | 213 |
| 28 | Connors RSI(2) · 1h | reversion | 72.75 | -27.25 | 292 | 39.4 | -14.37 | -7.19 | -15.25 | 73 |
| 29 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 236 | 33.9 | -19.30 | -8.54 | -19.45 | 54 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.15 | -28.85 | 3 | 0.0 | -19.11 | -2.13 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.38 | -30.62 | 286 | 29.0 | -29.65 | -6.22 | -31.10 | 196 |
| 32 | Donchian 55/20 · 1h | breakout | 67.95 | -32.05 | 120 | 13.3 | -31.71 | -7.94 | -32.60 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.14 | -6.90 | -29.57 | 135 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.58 | -27.01 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.28 | -34.72 | 341 | 20.5 | -42.51 | -7.15 | -43.54 | 297 |
| 36 | Daily: Momentum burst | daily | 65.02 | -34.98 | 39 | 15.4 | -37.10 | -5.06 | -37.87 | 32 |
| 37 | Max aggression: 5-day momentum ⏸ | meta | 64.97 | -35.03 | 34 | 35.3 | -66.09 | -3.45 | -69.97 | 24 |
| 38 | Supertrend · 1h | trend | 63.12 | -36.88 | 272 | 21.7 | -37.91 | -6.50 | -38.82 | 205 |
| 39 | Max aggression: 1-day momentum | meta | 61.76 | -38.24 | 42 | 26.2 | -61.44 | -3.95 | -61.76 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.04 | -38.97 | 265 | 24.5 | -36.44 | -9.08 | -37.12 | 195 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.84 | -7.73 | -33.05 | 185 |
| 42 | Stochastic reversion · 1h | reversion | 59.66 | -40.34 | 542 | 36.7 | -37.21 | -3.82 | -38.55 | 433 |
| 43 | RSI momentum · 1h | momentum | 59.61 | -40.39 | 250 | 16.8 | -39.75 | -8.05 | -40.00 | 177 |
| 44 | Hold BTC | benchmark | 59.29 | -40.71 | 7 | 14.3 | -44.61 | -5.05 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 58.73 | -41.27 | 172 | 9.9 | -38.55 | -8.38 | -38.85 | 113 |
| 46 | Donchian 20/10 · 1h | breakout | 58.41 | -41.59 | 236 | 19.5 | -37.97 | -7.41 | -38.47 | 179 |
| 47 | Heikin-Ashi · 1h | trend | 56.60 | -43.40 | 719 | 24.6 | -42.91 | -7.37 | -43.21 | 606 |
| 48 | Triple EMA stack · 1h | trend | 55.40 | -44.60 | 225 | 13.8 | -37.36 | -8.52 | -37.46 | 150 |
| 49 | OBV trend · 1h | momentum | 54.59 | -45.41 | 435 | 18.9 | -45.98 | -9.86 | -46.48 | 210 |
| 50 | ROC + volume · 1h | momentum | 53.57 | -46.43 | 572 | 26.7 | -40.63 | -7.21 | -41.47 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 53.00 | -47.00 | 380 | 13.4 | -40.37 | -7.87 | -41.17 | 288 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -62.57 | -10.40 | -62.57 | 672 |
| 53 | MFI reversion · 1h | reversion | 50.86 | -49.14 | 688 | 33.0 | -39.68 | -5.79 | -41.11 | 190 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.85 | -9.65 | -56.88 | 587 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.12 | -39.64 | -99.12 | 5382 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.34 | -30.18 | -84.41 | 1393 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.34 | -41.82 | -93.35 | 2294 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.84 | -27.22 | -90.86 | 1842 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.96 | -30.72 | -89.98 | 2151 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.52 | -24.36 | -84.62 | 1732 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -43.41 | -97.90 | 3310 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.08 | -42.93 | -96.09 | 3194 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.23 | -32.42 | -92.35 | 2104 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.36 | -29.34 | -79.41 | 1491 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.21 | -99.74 | 6253 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.96 | -8.40 | -53.96 | 497 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.85 | -32.49 | -92.85 | 2423 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.27 | -33.09 | -93.27 | 2935 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.55 | -99.78 | 5833 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.62 | -37.06 | -92.62 | 2134 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.93 | -19.15 | -51.33 | 645 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.68 | -23.80 | -82.71 | 1767 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.15 | -11.46 | -59.50 | 1141 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.81 | -48.48 | -96.81 | 3032 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.80 | -3.87 | -44.74 | 249 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.50 | -7.63 | -49.52 | 495 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -54.87 | -99.19 | 5090 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.97 | -21.64 | -71.00 | 1201 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.42 | -38.01 | -94.43 | 2621 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.17 | -4.75 | -40.27 | 420 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.77 | -4.89 | -45.59 | 255 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.75 | -28.68 | -82.75 | 1541 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.74 | -99.75 | 6383 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.79 | -29.40 | -92.79 | 2518 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.11 | -21.44 | -86.11 | 2014 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.99 | -29.32 | -91.99 | 2137 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -47.89 | -98.36 | 4031 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.62 | -41.50 | -90.64 | 2197 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.09 | -28.44 | -67.10 | 762 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.16 | -19.93 | -67.33 | 1074 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.52 | -16.74 | -86.53 | 1878 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -45.51 | -98.31 | 4425 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.43 | -99.92 | 7884 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.68 | -5.18 | -42.44 | 278 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T21:05 | Stochastic reversion · 1h | sell | ETH-USD | 3.12 | -0.12 | stop-loss |
| 2026-12-14T21:00 | MFI reversion · 1h | buy | DOGE-USD | 3.38 | — | rebalance up |
| 2026-12-14T20:55 | Agent (aggressive) | sell | SOXL | 39.41 | -0.87 | selected signal exited |
| 2026-12-14T20:55 | Agent | sell | SOXL | 29.39 | -0.77 | selected signal exited |
| 2026-12-14T20:55 | Opening range 30m | sell | SQQQ | 21.83 | 0.43 | end-of-day flatten |
| 2026-12-14T20:55 | Opening range 15m | sell | SQQQ | 19.13 | 0.38 | end-of-day flatten |
| 2026-12-14T20:45 | MFI reversion · 1h | buy | TSLA | 6.40 | — | entry |
| 2026-12-14T20:45 | MFI reversion · 1h | sell | BITX | 6.37 | -0.07 | target is flat |
| 2026-12-14T20:45 | OBV trend · 1h | sell | META | 13.54 | -0.05 | target is flat |
| 2026-12-14T20:30 | Agent | buy | SOXL | 15.14 | — | rebalance up |
| 2026-12-14T20:30 | OBV trend · 1h | buy | SQQQ | 13.59 | — | entry signal |
| 2026-12-14T20:30 | EMA 20/50 cross · 1h | sell | PLTR | 14.50 | -0.13 | exit signal |
| 2026-12-14T20:28 | Agent (rotation) | sell | LRN | 4.22 | -0.11 | selected signal exited |
| 2026-12-14T20:28 | Copy: Insider buying | buy | MELI | 11.92 | — | entry |
| 2026-12-14T20:28 | Copy: Insider buying | sell | LRN | 13.14 | -0.35 | target is flat |
| 2026-12-14T20:10 | Agent | sell | SQQQ | 15.18 | 0.12 | selected signal exited |
| 2026-12-14T20:05 | Agent | sell | SOXL | 14.89 | 0.01 | rebalance down |
| 2026-12-14T19:50 | Agent | buy | SOXL | 15.15 | — | rebalance up |
| 2026-12-14T19:45 | MFI reversion · 1h | buy | BITX | 6.44 | — | entry |
| 2026-12-14T19:45 | MFI reversion · 1h | sell | TSLA | 6.50 | 0.05 | target is flat |
| 2026-12-14T19:45 | OBV trend · 1h | buy | META | 13.59 | — | entry |
| 2026-12-14T19:30 | MFI reversion · 1h | sell | AMZN | 5.80 | 0.03 | exit signal |
| 2026-12-14T19:15 | MFI reversion · 1h | sell | BITX | 5.69 | -0.02 | target is flat |
| 2026-12-14T19:15 | OBV trend · 1h | sell | META | 13.60 | 0.00 | target is flat |
| 2026-12-14T19:00 | Agent | buy | SQQQ | 15.06 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-14T19:00 | MFI reversion · 1h | buy | DOGE-USD | 5.17 | — | entry signal |
| 2026-12-14T19:00 | Stochastic reversion · 1h | buy | DOGE-USD | 3.36 | — | entry signal |
| 2026-12-14T19:00 | VWAP reversion · 1h | buy | XRP-USD | 18.72 | — | entry signal |
| 2026-12-14T18:45 | Agent | sell | SOXL | 15.48 | 0.33 | rebalance down |
| 2026-12-14T18:30 | Stochastic reversion · 1h | buy | COIN | 3.55 | — | entry signal |
| 2026-12-14T18:30 | Stochastic reversion · 1h | buy | AAPL | 3.55 | — | entry signal |
| 2026-12-14T18:30 | Parabolic SAR · 1h | buy | SQQQ | 17.23 | — | entry signal |
| 2026-12-14T18:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | SQQQ | 109.79 | -0.50 | target is flat |
| 2026-12-14T18:00 | Stochastic reversion · 1h | sell | DOGE-USD | 3.16 | -0.08 | stop-loss |
| 2026-12-14T18:00 | Supertrend · 1h | sell | SOL-USD | 15.75 | -0.30 | exit signal |
| 2026-12-14T17:45 | MFI reversion · 1h | buy | BITX | 5.72 | — | entry |
| 2026-12-14T17:45 | OBV trend · 1h | buy | META | 13.59 | — | entry |
| 2026-12-14T17:35 | Agent (aggressive) | buy | SOXL | 40.29 | — | following Z-score reversion, Candlestick reversal |
| 2026-12-14T17:35 | Agent | buy | SOXL | 29.89 | — | following Z-score reversion, Candlestick reversal |
| 2026-12-14T17:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | SQQQ | 110.29 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 21:40:05.000132+00:00 -> 2026-12-14 21:50:05.000132+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
