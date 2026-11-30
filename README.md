# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T19:20:05.000126+00:00 · 79450 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.12 (-25.88%)

Closed trades 261, win rate 34.9%, fees £7.05, max drawdown -26.25%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 14.84 | +0.00 |
| MSFT | 14.84 | -0.00 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-11-30 | SHMD 12%, PLTR 12%, COHR 12%, KNOP 12%, BORR 12%, BH 12%, PAM 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-27)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 23.81 · last follow-through day 2026-11-11

Best bullish scores: AAPL 6.6, TSLA 6.2, SQQQ 6.0, LABU 3.9, META 3.7, PLTR 2.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 32910 decisions in 2997 calls, $0.4100 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T19:20 | 3 / 9 / 18 | cash |  |
| Breezy | 2026-11-30T19:20 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-11-30T19:20 | 2 / 21 / 7 | COIN 53% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | MSFT | 2.00 | +0.70% | 5 |
| Triple EMA stack | TNA | 1.94 | +3.37% | 4 |
| Parabolic SAR | MSFT | 1.93 | +0.89% | 3 |
| Triple EMA stack | LABU | 1.93 | +7.62% | 4 |
| ROC + volume | UPRO | 1.87 | +9.02% | 5 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 24.21 | 3.62 | -5.42 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.11 | 16.11 | 0 | — | 15.32 | 5.17 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.57 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.70 | 5.70 | 0 | — | 7.45 | 2.12 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.46 | -0.54 | 231 | 32.0 | 1.77 | 0.65 | -7.53 | 215 |
| 8 | Copy: Insider buying | copy | 98.78 | -1.22 | 67 | 43.3 | 6.36 | 1.31 | -14.79 | 64 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.67 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.35 | -2.65 | 0 | — | -2.19 | -0.33 | -12.24 | 1 |
| 11 | Hold SPY | benchmark | 96.90 | -3.10 | 0 | — | -4.47 | -1.07 | -11.71 | 1 |
| 12 | Agent (rotation) | meta | 96.80 | -3.20 | 242 | 29.8 | 4.10 | 1.36 | -4.98 | 162 |
| 13 | Three white soldiers · 1h | momentum | 96.18 | -3.82 | 26 | 19.2 | -2.76 | -2.08 | -6.39 | 25 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.35 | -2.74 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.52 | -2.75 | -3.53 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.48 | -7.52 | 0 | — | -9.48 | -1.96 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.37 | -9.63 | 118 | 23.7 | -3.77 | -3.26 | -6.01 | 17 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.47 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 89.27 | -10.73 | 507 | 34.9 | -4.63 | -1.32 | -12.77 | 542 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.06 | -2.81 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.37 | -16.63 | 20 | 20.0 | -15.59 | -3.44 | -19.62 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.73 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.75 | -6.33 | -17.71 | 66 |
| 25 | Opening range 15m | breakout | 80.96 | -19.04 | 636 | 32.7 | -14.60 | -3.95 | -22.10 | 664 |
| 26 | Max aggression: 5-day momentum | meta | 80.78 | -19.22 | 28 | 39.3 | -48.60 | -2.25 | -67.33 | 22 |
| 27 | Parabolic SAR · 1h | trend | 77.33 | -22.67 | 224 | 27.2 | -28.83 | -7.11 | -30.67 | 184 |
| 28 | Volume breakout · 1h | breakout | 77.13 | -22.87 | 184 | 30.4 | -19.05 | -8.46 | -20.17 | 62 |
| 29 | Agent (aggressive) | meta | 75.44 | -24.56 | 118 | 33.1 | -13.75 | -3.92 | -14.14 | 83 |
| 30 | Connors RSI(2) · 1h | reversion | 75.29 | -24.71 | 254 | 39.0 | -15.38 | -6.92 | -15.51 | 61 |
| 31 | Agent | meta | 74.12 | -25.88 | 261 | 34.9 | -26.65 | -6.03 | -26.85 | 190 |
| 32 | Keltner breakout · 1h | breakout | 73.86 | -26.14 | 147 | 23.8 | -24.76 | -6.31 | -26.65 | 153 |
| 33 | Donchian 55/20 · 1h | breakout | 73.61 | -26.39 | 93 | 12.9 | -28.52 | -7.57 | -29.34 | 77 |
| 34 | Max aggression: 1-day momentum | meta | 72.95 | -27.05 | 35 | 28.6 | -50.76 | -2.93 | -63.62 | 36 |
| 35 | Ichimoku · 1h | trend | 72.74 | -27.26 | 121 | 14.9 | -27.06 | -6.81 | -28.66 | 97 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 72.14 | -27.86 | 3 | 0.0 | -20.80 | -2.41 | -33.66 | 1 |
| 37 | Daily: Momentum burst | daily | 71.86 | -28.14 | 31 | 16.1 | -31.43 | -4.28 | -35.32 | 25 |
| 38 | ADX DI cross · 1h | trend | 71.83 | -28.17 | 276 | 19.6 | -36.04 | -6.68 | -38.59 | 280 |
| 39 | Supertrend · 1h | trend | 68.88 | -31.12 | 225 | 18.7 | -37.43 | -7.02 | -41.19 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 68.12 | -31.88 | 221 | 23.1 | -30.87 | -8.27 | -32.61 | 200 |
| 41 | Stochastic reversion · 1h | reversion | 67.71 | -32.29 | 429 | 40.3 | -32.47 | -3.37 | -43.06 | 419 |
| 42 | Hold BTC | benchmark | 67.57 | -32.43 | 3 | 0.0 | -30.72 | -5.41 | -36.10 | 1 |
| 43 | OBV trend · 1h | momentum | 65.66 | -34.34 | 342 | 19.3 | -35.61 | -8.84 | -37.51 | 201 |
| 44 | MACD zero-line · 1h | trend | 65.50 | -34.50 | 206 | 16.5 | -31.13 | -8.12 | -33.47 | 187 |
| 45 | RSI momentum · 1h | momentum | 64.45 | -35.55 | 208 | 15.4 | -38.67 | -8.29 | -40.63 | 191 |
| 46 | EMA 20/50 cross · 1h | trend | 63.74 | -36.26 | 138 | 9.4 | -34.99 | -9.96 | -36.40 | 111 |
| 47 | Donchian 20/10 · 1h | breakout | 63.70 | -36.30 | 188 | 17.0 | -35.74 | -7.70 | -39.75 | 195 |
| 48 | Triple EMA stack · 1h | trend | 63.61 | -36.39 | 181 | 14.9 | -37.68 | -9.35 | -39.32 | 151 |
| 49 | ROC + volume · 1h | momentum | 62.67 | -37.33 | 477 | 26.8 | -36.13 | -6.88 | -38.18 | 331 |
| 50 | Heikin-Ashi · 1h | trend | 62.47 | -37.53 | 587 | 22.8 | -43.09 | -8.06 | -46.90 | 621 |
| 51 | MFI reversion · 1h | reversion | 61.93 | -38.07 | 537 | 34.1 | -37.64 | -5.86 | -39.07 | 188 |
| 52 | EMA 9/21 cross · 1h | trend | 59.62 | -40.38 | 322 | 12.7 | -42.99 | -9.40 | -46.82 | 297 |
| 53 | MACD cross · 1h | trend | 59.09 | -40.91 | 506 | 21.1 | -48.84 | -9.17 | -52.86 | 494 |
| 54 | Agent (ML meta-label) | meta | 55.20 | -44.80 | 2087 | 25.5 | -26.06 | -3.45 | -29.55 | 312 |
| 55 | CCI reversion · 1h | reversion | 53.61 | -46.39 | 485 | 39.2 | -50.56 | -8.06 | -54.71 | 491 |
| 56 | VWAP momentum · 1h | momentum | 53.04 | -46.96 | 1144 | 22.0 | -56.48 | -11.40 | -58.98 | 1148 |
| 57 | Bollinger reversion · 1h | reversion | 51.42 | -48.58 | 419 | 36.3 | -40.05 | -4.87 | -45.02 | 429 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.98 | -9.60 | -58.17 | 681 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.89 | -8.95 | -58.70 | 578 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -40.62 | -98.93 | 5292 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.93 | -31.77 | -82.93 | 1375 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.44 | -42.18 | -93.46 | 2343 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.48 | -29.05 | -89.51 | 1837 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.67 | -32.61 | -89.89 | 2167 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.17 | -24.92 | -87.25 | 1888 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.01 | -46.38 | -98.02 | 3324 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.41 | -46.00 | -96.43 | 3309 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.67 | -32.88 | -92.68 | 2070 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.65 | -32.08 | -81.22 | 1520 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -58.10 | -99.68 | 6157 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.97 | -33.52 | -92.11 | 2420 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.06 | -35.77 | -94.12 | 3073 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.73 | -99.79 | 5966 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.95 | -42.13 | -92.96 | 2195 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.91 | -18.60 | -49.82 | 647 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.88 | -22.28 | -77.20 | 1592 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.15 | -48.34 | -97.17 | 3160 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -59.51 | -99.04 | 5008 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.89 | -23.05 | -69.04 | 1188 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.01 | -41.25 | -94.10 | 2606 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.19 | -5.62 | -51.28 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.38 | -29.79 | -82.82 | 1615 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -69.87 | -99.72 | 6363 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.63 | -31.78 | -91.63 | 2448 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.45 | -20.45 | -83.56 | 1956 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.71 | -33.87 | -91.71 | 2121 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -48.73 | -98.09 | 3958 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.51 | -43.31 | -89.51 | 2153 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.95 | -28.41 | -66.95 | 768 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.99 | -23.79 | -70.88 | 1133 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.58 | -19.54 | -84.58 | 1808 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.88 | -49.10 | -97.88 | 4292 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -106.34 | -99.93 | 8142 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.44 | -6.17 | -52.99 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T19:20 | Agent (ML meta-label) | sell | SOXL | 13.75 | -0.07 | selected signal exited |
| 2026-11-30T19:15 | Agent (ML meta-label) | buy | SOXL | 13.82 | — | entry |
| 2026-11-30T19:15 | Agent (aggressive) | sell | TNA | 37.78 | 0.11 | selected signal exited |
| 2026-11-30T19:15 | Agent | sell | TNA | 14.89 | 0.04 | selected signal exited |
| 2026-11-30T19:06 | Agent | buy | LABU | 14.84 | — | following Triple EMA stack |
| 2026-11-30T19:06 | MFI reversion · 1h | buy | BTC-USD | 6.39 | — | entry |
| 2026-11-30T19:00 | Agent | sell | LABU | 14.77 | -0.10 | selected signal exited |
| 2026-11-30T19:00 | MFI reversion · 1h | sell | BTC-USD | 6.39 | -0.12 | target is flat |
| 2026-11-30T18:55 | Agent (aggressive) | buy | MSFT | 37.67 | — | following Bollinger reversion, Parabolic SAR |
| 2026-11-30T18:55 | Agent | buy | MSFT | 14.85 | — | following Bollinger reversion, Parabolic SAR |
| 2026-11-30T18:55 | Agent | sell | UPRO | 14.80 | -0.09 | selected signal exited |
| 2026-11-30T18:45 | Agent (ML meta-label) | sell | SOXL | 13.83 | 0.02 | selected signal exited |
| 2026-11-30T18:40 | Agent (ML meta-label) | buy | SOXL | 13.81 | — | entry |
| 2026-11-30T18:35 | Agent (ML meta-label) | sell | SOXL | 13.78 | -0.04 | selected signal exited |
| 2026-11-30T18:30 | Agent (ML meta-label) | buy | SOXL | 13.82 | — | entry |
| 2026-11-30T18:30 | Connors RSI(2) · 1h | buy | SQQQ | 18.80 | — | entry signal |
| 2026-11-30T18:30 | Volume breakout · 1h | buy | TQQQ | 19.31 | — | entry signal |
| 2026-11-30T18:30 | Trend pullback · 1h | buy | AAPL | 22.61 | — | entry signal |
| 2026-11-30T18:30 | Heikin-Ashi · 1h | buy | NVDA | 5.45 | — | entry signal |
| 2026-11-30T18:30 | MACD cross · 1h | sell | BITX | 3.90 | -0.16 | exit signal |
| 2026-11-30T18:25 | Volume breakout · 1h | sell | SOXL | 19.27 | 0.01 | target is flat |
| 2026-11-30T18:06 | EMA 9/21 cross · 1h | buy | SOXL | 2.99 | — | entry |
| 2026-11-30T18:06 | EMA 9/21 cross · 1h | sell | LABU | 2.99 | 0.49 | rebalance down |
| 2026-11-30T18:00 | CCI reversion · 1h | buy | ETH-USD | 9.06 | — | entry signal |
| 2026-11-30T18:00 | CCI reversion · 1h | buy | BTC-USD | 9.08 | — | entry signal |
| 2026-11-30T18:00 | CCI reversion · 1h | sell | SOL-USD | 4.41 | -0.02 | rebalance down |
| 2026-11-30T18:00 | CCI reversion · 1h | sell | MSTR | 4.75 | 0.07 | rebalance down |
| 2026-11-30T18:00 | CCI reversion · 1h | sell | MSFT | 4.40 | -0.02 | rebalance down |
| 2026-11-30T18:00 | CCI reversion · 1h | sell | BITX | 4.58 | -0.06 | rebalance down |
| 2026-11-30T18:00 | Connors RSI(2) · 1h | sell | SQQQ | 18.14 | -1.65 | stop-loss |
| 2026-11-30T18:00 | Parabolic SAR · 1h | buy | DOGE-USD | 6.38 | — | entry signal |
| 2026-11-30T17:55 | Agent (ML meta-label) | sell | SOXL | 13.94 | 0.16 | selected signal exited |
| 2026-11-30T17:55 | Agent | buy | UPRO | 14.89 | — | following ROC + volume |
| 2026-11-30T17:55 | Opening range 30m | buy | SPY | 6.77 | — | entry signal |
| 2026-11-30T17:55 | Opening range 30m | sell | GOOGL | 6.77 | 0.18 | rebalance down |
| 2026-11-30T17:51 | Agent (ML meta-label) | buy | SOXL | 13.78 | — | entry |
| 2026-11-30T17:50 | Agent | buy | LABU | 14.86 | — | following Triple EMA stack |
| 2026-11-30T17:35 | Agent (ML meta-label) | sell | SOXL | 13.73 | -0.06 | selected signal exited |
| 2026-11-30T17:30 | Agent (ML meta-label) | buy | SOXL | 13.80 | — | entry |
| 2026-11-30T17:30 | Stochastic reversion · 1h | buy | XRP-USD | 8.14 | — | rebalance up |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 19:20:05.000126+00:00 -> 2026-11-30 19:30:05.000126+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
