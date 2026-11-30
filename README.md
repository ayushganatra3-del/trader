# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T19:50:05.000163+00:00 · 79472 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.13 (-25.87%)

Closed trades 261, win rate 34.9%, fees £7.05, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 14.90 | +0.06 |
| MSFT | 14.79 | -0.05 |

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

Today: 34878 decisions in 3063 calls, $0.4331 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T19:50 | 1 / 7 / 22 | cash |  |
| Breezy | 2026-11-30T19:50 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-11-30T19:50 | 2 / 22 / 6 | cash |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.19 | 16.19 | 0 | — | 15.28 | 5.16 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.57 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.51 | 5.51 | 0 | — | 7.68 | 2.08 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.45 | -0.55 | 231 | 32.0 | 1.90 | 0.69 | -7.34 | 214 |
| 8 | Copy: Insider buying | copy | 98.43 | -1.57 | 67 | 43.3 | 6.06 | 1.26 | -14.79 | 64 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.67 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.28 | -2.72 | 0 | — | -2.19 | -0.33 | -12.24 | 1 |
| 11 | Hold SPY | benchmark | 96.79 | -3.21 | 0 | — | -4.66 | -1.12 | -11.71 | 1 |
| 12 | Agent (rotation) | meta | 96.65 | -3.35 | 242 | 29.8 | 3.99 | 1.33 | -4.98 | 162 |
| 13 | Three white soldiers · 1h | momentum | 96.09 | -3.91 | 26 | 19.2 | -2.80 | -2.11 | -6.39 | 25 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.31 | -2.74 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.37 | -2.58 | -3.53 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.37 | -7.63 | 0 | — | -9.46 | -1.96 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.19 | -9.81 | 118 | 23.7 | -3.93 | -3.41 | -6.01 | 17 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.47 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 89.10 | -10.89 | 507 | 34.9 | -4.65 | -1.33 | -12.91 | 539 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.96 | -2.81 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.35 | -16.65 | 20 | 20.0 | -15.31 | -3.43 | -19.62 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.73 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.60 | -6.31 | -17.57 | 68 |
| 25 | Opening range 15m | breakout | 80.81 | -19.19 | 636 | 32.7 | -14.48 | -3.92 | -22.07 | 660 |
| 26 | Max aggression: 5-day momentum | meta | 80.56 | -19.44 | 28 | 39.3 | -48.71 | -2.26 | -67.33 | 22 |
| 27 | Parabolic SAR · 1h | trend | 77.14 | -22.86 | 224 | 27.2 | -28.96 | -7.15 | -30.67 | 184 |
| 28 | Volume breakout · 1h | breakout | 77.04 | -22.96 | 184 | 30.4 | -19.10 | -8.51 | -20.17 | 62 |
| 29 | Agent (aggressive) | meta | 75.32 | -24.68 | 118 | 33.1 | -13.86 | -3.95 | -14.14 | 83 |
| 30 | Connors RSI(2) · 1h | reversion | 75.30 | -24.70 | 255 | 39.2 | -15.04 | -6.76 | -15.22 | 61 |
| 31 | Agent | meta | 74.13 | -25.87 | 261 | 34.9 | -26.62 | -6.03 | -26.86 | 190 |
| 32 | Keltner breakout · 1h | breakout | 73.78 | -26.22 | 147 | 23.8 | -25.03 | -6.35 | -26.88 | 152 |
| 33 | Donchian 55/20 · 1h | breakout | 73.51 | -26.49 | 93 | 12.9 | -28.56 | -7.58 | -29.34 | 77 |
| 34 | Ichimoku · 1h | trend | 72.78 | -27.22 | 121 | 14.9 | -26.99 | -6.78 | -28.66 | 97 |
| 35 | Max aggression: 1-day momentum | meta | 72.76 | -27.25 | 35 | 28.6 | -50.86 | -2.95 | -63.62 | 36 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 72.05 | -27.95 | 3 | 0.0 | -21.01 | -2.44 | -33.66 | 1 |
| 37 | Daily: Momentum burst | daily | 71.94 | -28.06 | 31 | 16.1 | -31.35 | -4.26 | -35.32 | 25 |
| 38 | ADX DI cross · 1h | trend | 71.76 | -28.24 | 276 | 19.6 | -36.07 | -6.68 | -38.59 | 280 |
| 39 | Supertrend · 1h | trend | 68.71 | -31.29 | 225 | 18.7 | -37.15 | -6.97 | -40.85 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 68.01 | -31.99 | 221 | 23.1 | -30.91 | -8.28 | -32.57 | 200 |
| 41 | Stochastic reversion · 1h | reversion | 67.63 | -32.37 | 429 | 40.3 | -31.09 | -3.17 | -42.43 | 419 |
| 42 | Hold BTC | benchmark | 67.48 | -32.52 | 3 | 0.0 | -30.80 | -5.42 | -36.10 | 1 |
| 43 | OBV trend · 1h | momentum | 65.48 | -34.52 | 342 | 19.3 | -36.18 | -9.06 | -37.94 | 202 |
| 44 | MACD zero-line · 1h | trend | 65.38 | -34.62 | 206 | 16.5 | -31.22 | -8.16 | -33.47 | 187 |
| 45 | RSI momentum · 1h | momentum | 64.33 | -35.67 | 208 | 15.4 | -38.72 | -8.30 | -40.60 | 192 |
| 46 | EMA 20/50 cross · 1h | trend | 63.62 | -36.38 | 138 | 9.4 | -35.16 | -9.95 | -36.49 | 114 |
| 47 | Donchian 20/10 · 1h | breakout | 63.62 | -36.38 | 188 | 17.0 | -35.80 | -7.72 | -39.75 | 195 |
| 48 | Triple EMA stack · 1h | trend | 63.48 | -36.52 | 181 | 14.9 | -37.88 | -9.43 | -39.44 | 152 |
| 49 | ROC + volume · 1h | momentum | 62.53 | -37.47 | 477 | 26.8 | -35.72 | -6.78 | -37.73 | 332 |
| 50 | Heikin-Ashi · 1h | trend | 62.38 | -37.62 | 588 | 23.0 | -43.25 | -8.10 | -47.01 | 619 |
| 51 | MFI reversion · 1h | reversion | 61.70 | -38.30 | 539 | 34.1 | -37.69 | -5.87 | -39.07 | 187 |
| 52 | EMA 9/21 cross · 1h | trend | 59.54 | -40.46 | 322 | 12.7 | -41.78 | -9.00 | -45.63 | 300 |
| 53 | MACD cross · 1h | trend | 58.99 | -41.01 | 506 | 21.1 | -48.89 | -9.18 | -52.84 | 494 |
| 54 | Agent (ML meta-label) | meta | 55.24 | -44.76 | 2088 | 25.6 | -27.81 | -3.76 | -31.38 | 319 |
| 55 | CCI reversion · 1h | reversion | 53.48 | -46.52 | 485 | 39.2 | -50.66 | -8.09 | -54.73 | 491 |
| 56 | VWAP momentum · 1h | momentum | 52.96 | -47.04 | 1146 | 22.0 | -56.55 | -11.43 | -59.01 | 1148 |
| 57 | Bollinger reversion · 1h | reversion | 51.38 | -48.62 | 419 | 36.3 | -40.05 | -4.87 | -45.02 | 429 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.54 | -9.41 | -57.99 | 680 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.47 | -9.12 | -58.83 | 579 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -40.68 | -98.93 | 5285 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.93 | -31.77 | -82.94 | 1372 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.42 | -42.17 | -93.44 | 2338 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.49 | -29.07 | -89.52 | 1834 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.65 | -32.66 | -89.86 | 2164 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.16 | -24.96 | -87.25 | 1889 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.00 | -46.39 | -98.01 | 3323 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.40 | -46.06 | -96.42 | 3300 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.68 | -32.85 | -92.69 | 2077 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.65 | -32.09 | -81.21 | 1521 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -58.14 | -99.68 | 6153 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.01 | -33.73 | -92.13 | 2418 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.06 | -35.78 | -94.12 | 3072 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.79 | -99.79 | 5970 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.92 | -42.11 | -92.92 | 2190 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.84 | -18.56 | -49.76 | 645 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.92 | -22.30 | -77.23 | 1592 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.15 | -48.43 | -97.18 | 3161 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -59.69 | -99.04 | 5011 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.90 | -23.05 | -69.05 | 1188 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.03 | -41.31 | -94.12 | 2605 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.22 | -5.63 | -51.28 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.36 | -29.74 | -82.81 | 1607 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -70.30 | -99.72 | 6367 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.66 | -31.80 | -91.66 | 2452 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.36 | -20.40 | -83.47 | 1953 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.73 | -33.88 | -91.73 | 2123 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -48.83 | -98.09 | 3958 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.50 | -43.21 | -89.50 | 2154 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.92 | -28.40 | -66.92 | 767 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.99 | -23.88 | -70.83 | 1132 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.39 | -19.35 | -84.40 | 1803 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.88 | -49.23 | -97.88 | 4297 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -106.48 | -99.93 | 8128 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.75 | -5.86 | -51.66 | 289 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T19:50 | MFI reversion · 1h | sell | BTC-USD | 15.41 | -0.13 | target is flat |
| 2026-11-30T19:35 | Agent (ML meta-label) | sell | SOXL | 13.85 | 0.05 | selected signal exited |
| 2026-11-30T19:30 | Agent (ML meta-label) | buy | SOXL | 13.80 | — | entry |
| 2026-11-30T19:30 | MFI reversion · 1h | buy | MSTR | 3.10 | — | rebalance up |
| 2026-11-30T19:30 | MFI reversion · 1h | buy | BTC-USD | 9.15 | — | rebalance up |
| 2026-11-30T19:30 | MFI reversion · 1h | sell | AMZN | 12.65 | 0.38 | exit signal |
| 2026-11-30T19:30 | Connors RSI(2) · 1h | sell | AAPL | 18.89 | 0.06 | exit signal |
| 2026-11-30T19:30 | OBV trend · 1h | buy | SPY | 1.50 | — | entry signal |
| 2026-11-30T19:30 | OBV trend · 1h | buy | GOOGL | 9.38 | — | entry signal |
| 2026-11-30T19:30 | VWAP momentum · 1h | buy | AMZN | 4.42 | — | entry |
| 2026-11-30T19:30 | VWAP momentum · 1h | sell | IWM | 4.08 | -0.01 | exit signal |
| 2026-11-30T19:30 | VWAP momentum · 1h | sell | AMD | 4.06 | -0.03 | exit signal |
| 2026-11-30T19:30 | Heikin-Ashi · 1h | buy | META | 5.68 | — | entry signal |
| 2026-11-30T19:30 | Heikin-Ashi · 1h | sell | AMD | 6.19 | 0.13 | exit signal |
| 2026-11-30T19:30 | Triple EMA stack · 1h | buy | TNA | 1.83 | — | rebalance up |
| 2026-11-30T19:30 | Triple EMA stack · 1h | buy | GOOGL | 9.08 | — | entry signal |
| 2026-11-30T19:30 | Triple EMA stack · 1h | sell | TSLA | 3.77 | 0.11 | rebalance down |
| 2026-11-30T19:30 | Triple EMA stack · 1h | sell | PLTR | 3.59 | 0.04 | rebalance down |
| 2026-11-30T19:30 | Triple EMA stack · 1h | sell | AAPL | 3.56 | 0.00 | rebalance down |
| 2026-11-30T19:30 | EMA 20/50 cross · 1h | buy | GOOGL | 7.61 | — | entry signal |
| 2026-11-30T19:30 | EMA 9/21 cross · 1h | buy | TQQQ | 2.74 | — | entry |
| 2026-11-30T19:30 | EMA 9/21 cross · 1h | buy | NVDA | 3.51 | — | entry signal |
| 2026-11-30T19:30 | EMA 9/21 cross · 1h | sell | TSLA | 3.15 | 0.17 | rebalance down |
| 2026-11-30T19:30 | EMA 9/21 cross · 1h | sell | IWM | 3.09 | 0.07 | rebalance down |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 19:50:05.000163+00:00 -> 2026-11-30 20:00:05.000163+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
