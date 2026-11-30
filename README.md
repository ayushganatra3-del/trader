# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T18:50:05.000138+00:00 · 79422 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.18 (-25.82%)

Closed trades 258, win rate 34.9%, fees £7.02, max drawdown -26.16%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 14.80 | -0.06 |
| TNA | 14.92 | +0.06 |
| UPRO | 14.81 | -0.07 |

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

Today: 30405 decisions in 2913 calls, $0.3807 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T18:50 | 2 / 13 / 14 | cash |  |
| Breezy | 2026-11-30T18:50 | 0 / 27 / 2 | cash |  |
| Boozy | 2026-11-30T18:50 | 4 / 23 / 2 | COIN 66% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.08 | 16.08 | 0 | — | 14.53 | 4.94 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.57 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.66 | 5.66 | 0 | — | 7.10 | 2.11 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.45 | -0.55 | 231 | 32.0 | 1.91 | 0.69 | -7.46 | 215 |
| 8 | Copy: Insider buying | copy | 99.34 | -0.66 | 67 | 43.3 | 6.95 | 1.40 | -14.79 | 64 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.67 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.20 | -2.80 | 0 | — | -2.34 | -0.37 | -12.24 | 1 |
| 11 | Agent (rotation) | meta | 97.00 | -3.00 | 242 | 29.8 | 4.30 | 1.42 | -4.98 | 162 |
| 12 | Hold SPY | benchmark | 96.91 | -3.10 | 0 | — | -4.13 | -0.96 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 96.21 | -3.79 | 26 | 19.2 | -2.72 | -2.05 | -6.39 | 25 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.38 | -2.74 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.52 | -2.75 | -3.53 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.48 | -7.52 | 0 | — | -9.48 | -1.96 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.45 | -9.55 | 118 | 23.7 | -3.68 | -3.17 | -6.01 | 17 |
| 18 | Opening range 30m | breakout | 89.39 | -10.61 | 507 | 34.9 | -4.71 | -1.34 | -12.94 | 542 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.47 | -11.13 | 22 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.18 | -2.81 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.46 | -16.54 | 20 | 20.0 | -15.49 | -3.42 | -19.62 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.73 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.43 | -6.20 | -17.40 | 66 |
| 25 | Max aggression: 5-day momentum | meta | 81.16 | -18.84 | 28 | 39.3 | -48.37 | -2.23 | -67.33 | 22 |
| 26 | Opening range 15m | breakout | 81.07 | -18.93 | 636 | 32.7 | -14.24 | -3.84 | -22.04 | 666 |
| 27 | Parabolic SAR · 1h | trend | 77.40 | -22.60 | 224 | 27.2 | -28.76 | -7.08 | -30.67 | 184 |
| 28 | Volume breakout · 1h | breakout | 77.22 | -22.78 | 184 | 30.4 | -18.96 | -8.38 | -20.17 | 62 |
| 29 | Agent (aggressive) | meta | 75.51 | -24.50 | 117 | 32.5 | -13.68 | -3.90 | -14.14 | 82 |
| 30 | Connors RSI(2) · 1h | reversion | 75.27 | -24.73 | 254 | 39.0 | -15.40 | -6.92 | -15.51 | 61 |
| 31 | Agent | meta | 74.18 | -25.82 | 258 | 34.9 | -26.58 | -6.02 | -26.79 | 188 |
| 32 | Keltner breakout · 1h | breakout | 73.83 | -26.17 | 147 | 23.8 | -24.78 | -6.31 | -26.64 | 152 |
| 33 | Donchian 55/20 · 1h | breakout | 73.55 | -26.45 | 93 | 12.9 | -28.58 | -7.59 | -29.34 | 77 |
| 34 | Max aggression: 1-day momentum | meta | 73.29 | -26.71 | 35 | 28.6 | -50.53 | -2.90 | -63.62 | 36 |
| 35 | Ichimoku · 1h | trend | 72.58 | -27.42 | 121 | 14.9 | -27.22 | -6.87 | -28.66 | 97 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 72.09 | -27.91 | 3 | 0.0 | -20.31 | -2.37 | -33.66 | 1 |
| 37 | ADX DI cross · 1h | trend | 71.84 | -28.16 | 276 | 19.6 | -36.13 | -6.70 | -38.61 | 281 |
| 38 | Daily: Momentum burst | daily | 71.71 | -28.29 | 31 | 16.1 | -31.57 | -4.30 | -35.32 | 25 |
| 39 | Supertrend · 1h | trend | 68.96 | -31.04 | 225 | 18.7 | -37.32 | -6.99 | -41.19 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 68.17 | -31.83 | 221 | 23.1 | -30.76 | -8.22 | -32.57 | 200 |
| 41 | Hold BTC | benchmark | 67.87 | -32.13 | 3 | 0.0 | -30.38 | -5.37 | -36.10 | 1 |
| 42 | Stochastic reversion · 1h | reversion | 67.82 | -32.18 | 429 | 40.3 | -32.41 | -3.36 | -43.11 | 419 |
| 43 | OBV trend · 1h | momentum | 65.74 | -34.26 | 342 | 19.3 | -36.07 | -8.98 | -37.48 | 202 |
| 44 | MACD zero-line · 1h | trend | 65.54 | -34.45 | 206 | 16.5 | -31.21 | -8.13 | -33.47 | 188 |
| 45 | RSI momentum · 1h | momentum | 64.46 | -35.54 | 208 | 15.4 | -38.95 | -8.35 | -40.66 | 191 |
| 46 | EMA 20/50 cross · 1h | trend | 63.79 | -36.21 | 138 | 9.4 | -35.05 | -9.94 | -35.97 | 112 |
| 47 | Donchian 20/10 · 1h | breakout | 63.69 | -36.31 | 188 | 17.0 | -35.73 | -7.69 | -39.75 | 195 |
| 48 | Triple EMA stack · 1h | trend | 63.66 | -36.34 | 181 | 14.9 | -37.68 | -9.34 | -39.24 | 151 |
| 49 | ROC + volume · 1h | momentum | 62.73 | -37.27 | 477 | 26.8 | -35.96 | -6.83 | -38.18 | 331 |
| 50 | Heikin-Ashi · 1h | trend | 62.56 | -37.44 | 587 | 22.8 | -43.12 | -8.05 | -47.00 | 621 |
| 51 | MFI reversion · 1h | reversion | 62.44 | -37.56 | 536 | 34.1 | -37.28 | -5.81 | -39.13 | 188 |
| 52 | EMA 9/21 cross · 1h | trend | 59.67 | -40.33 | 322 | 12.7 | -43.12 | -9.42 | -46.82 | 298 |
| 53 | MACD cross · 1h | trend | 59.16 | -40.84 | 506 | 21.1 | -49.07 | -9.22 | -52.86 | 495 |
| 54 | Agent (ML meta-label) | meta | 55.26 | -44.73 | 2086 | 25.6 | -22.20 | -2.85 | -26.28 | 320 |
| 55 | CCI reversion · 1h | reversion | 53.86 | -46.14 | 485 | 39.2 | -50.34 | -8.00 | -54.72 | 491 |
| 56 | VWAP momentum · 1h | momentum | 53.12 | -46.88 | 1144 | 22.0 | -56.59 | -11.43 | -58.99 | 1151 |
| 57 | Bollinger reversion · 1h | reversion | 51.63 | -48.37 | 419 | 36.3 | -39.85 | -4.84 | -45.09 | 429 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.94 | -9.60 | -58.27 | 688 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.11 | -8.99 | -58.83 | 579 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -40.56 | -98.94 | 5298 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.01 | -31.74 | -83.01 | 1376 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.49 | -42.24 | -93.50 | 2349 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.47 | -29.03 | -89.47 | 1839 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.71 | -32.51 | -89.95 | 2170 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.15 | -24.85 | -87.26 | 1887 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.03 | -46.41 | -98.03 | 3329 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.43 | -45.71 | -96.46 | 3314 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.70 | -32.78 | -92.73 | 2072 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.60 | -31.68 | -81.24 | 1519 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -57.98 | -99.68 | 6154 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.93 | -33.34 | -92.09 | 2424 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.06 | -35.80 | -94.11 | 3071 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.62 | -99.79 | 5974 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.97 | -42.12 | -92.97 | 2196 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.91 | -18.60 | -49.82 | 647 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.95 | -22.32 | -77.25 | 1600 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.16 | -48.34 | -97.19 | 3158 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -59.40 | -99.03 | 5004 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.82 | -22.98 | -69.01 | 1187 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.03 | -41.12 | -94.13 | 2612 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.12 | -5.59 | -51.33 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.37 | -29.70 | -82.83 | 1615 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -69.38 | -99.71 | 6355 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.59 | -31.73 | -91.60 | 2446 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.36 | -20.39 | -83.52 | 1955 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.70 | -33.86 | -91.71 | 2121 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.08 | -48.56 | -98.09 | 3956 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.46 | -43.38 | -89.46 | 2156 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.95 | -28.41 | -66.95 | 768 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.93 | -23.65 | -70.88 | 1133 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.50 | -19.48 | -84.51 | 1805 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.88 | -49.04 | -97.88 | 4290 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -105.62 | -99.93 | 8140 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.95 | -6.04 | -53.17 | 292 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-11-30T17:30 | Stochastic reversion · 1h | sell | NVDA | 13.88 | 0.65 | exit signal |
| 2026-11-30T17:30 | Connors RSI(2) · 1h | buy | AAPL | 18.83 | — | entry signal |
| 2026-11-30T17:30 | Volume breakout · 1h | buy | SOXL | 19.26 | — | entry signal |
| 2026-11-30T17:30 | VWAP momentum · 1h | buy | UPRO | 4.07 | — | entry signal |
| 2026-11-30T17:30 | VWAP momentum · 1h | buy | TSLA | 4.09 | — | entry signal |
| 2026-11-30T17:30 | VWAP momentum · 1h | buy | TNA | 4.09 | — | entry signal |
| 2026-11-30T17:30 | VWAP momentum · 1h | buy | SPY | 4.09 | — | entry signal |
| 2026-11-30T17:30 | VWAP momentum · 1h | buy | META | 4.09 | — | entry signal |
| 2026-11-30T17:30 | VWAP momentum · 1h | buy | IWM | 4.09 | — | entry signal |
| 2026-11-30T17:30 | VWAP momentum · 1h | buy | AMD | 4.09 | — | entry signal |
| 2026-11-30T17:30 | VWAP momentum · 1h | sell | TQQQ | 2.82 | 0.03 | rebalance down |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 18:50:05.000138+00:00 -> 2026-11-30 19:00:05.000138+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
