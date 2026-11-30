# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T20:20:05.000103+00:00 · 79494 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.23 (-25.77%)

Closed trades 262, win rate 34.7%, fees £7.07, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 14.96 | +0.13 |
| TNA | 14.84 | -0.01 |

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

Today: 36855 decisions in 3129 calls, $0.4562 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T20:20 | 4 / 20 / 6 | cash |  |
| Breezy | 2026-11-30T20:20 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-11-30T20:20 | 5 / 23 / 2 | MSTR 58% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 25.72 | 3.83 | -5.42 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.12 | 16.12 | 0 | — | 15.19 | 5.13 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.57 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.80 | 5.80 | 0 | — | 7.13 | 1.98 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.40 | -0.60 | 231 | 32.0 | 1.70 | 0.63 | -6.92 | 213 |
| 8 | Copy: Insider buying | copy | 98.62 | -1.38 | 67 | 43.3 | 6.26 | 1.30 | -14.79 | 64 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.67 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.28 | -2.72 | 0 | — | -2.19 | -0.33 | -12.24 | 1 |
| 11 | Hold SPY | benchmark | 96.84 | -3.16 | 0 | — | -4.52 | -1.09 | -11.71 | 1 |
| 12 | Agent (rotation) | meta | 96.74 | -3.26 | 242 | 29.8 | 4.08 | 1.35 | -4.98 | 162 |
| 13 | Three white soldiers · 1h | momentum | 96.16 | -3.84 | 26 | 19.2 | -2.57 | -1.94 | -6.24 | 24 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.80 | -3.07 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.61 | -2.88 | -3.53 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.28 | -7.72 | 0 | — | -9.43 | -1.95 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.34 | -9.66 | 118 | 23.7 | -3.76 | -3.25 | -6.01 | 17 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 19 | Opening range 30m | breakout | 88.87 | -11.13 | 507 | 34.9 | -4.84 | -1.40 | -12.92 | 539 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.27 | -3.14 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.50 | -16.50 | 20 | 20.0 | -16.86 | -3.77 | -19.62 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.73 | -2.81 | -20.49 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.56 | -6.29 | -17.52 | 68 |
| 25 | Opening range 15m | breakout | 80.58 | -19.42 | 636 | 32.7 | -14.64 | -3.98 | -22.07 | 660 |
| 26 | Max aggression: 5-day momentum | meta | 79.96 | -20.04 | 28 | 39.3 | -49.09 | -2.30 | -67.33 | 22 |
| 27 | Parabolic SAR · 1h | trend | 77.11 | -22.89 | 224 | 27.2 | -28.93 | -7.15 | -30.61 | 184 |
| 28 | Volume breakout · 1h | breakout | 77.04 | -22.96 | 184 | 30.4 | -19.10 | -8.51 | -20.17 | 62 |
| 29 | Agent (aggressive) | meta | 75.40 | -24.60 | 119 | 32.8 | -13.77 | -3.93 | -14.14 | 84 |
| 30 | Connors RSI(2) · 1h | reversion | 75.33 | -24.67 | 255 | 39.2 | -14.61 | -6.52 | -14.83 | 61 |
| 31 | Agent | meta | 74.23 | -25.77 | 262 | 34.7 | -26.47 | -5.98 | -26.71 | 192 |
| 32 | Keltner breakout · 1h | breakout | 73.79 | -26.21 | 147 | 23.8 | -23.25 | -5.82 | -25.12 | 141 |
| 33 | Donchian 55/20 · 1h | breakout | 73.50 | -26.50 | 93 | 12.9 | -28.44 | -7.54 | -29.23 | 75 |
| 34 | Ichimoku · 1h | trend | 72.82 | -27.18 | 121 | 14.9 | -26.95 | -6.76 | -28.66 | 97 |
| 35 | Max aggression: 1-day momentum | meta | 72.21 | -27.79 | 35 | 28.6 | -51.22 | -3.00 | -63.62 | 36 |
| 36 | Daily: Momentum burst | daily | 72.03 | -27.97 | 31 | 16.1 | -31.28 | -4.25 | -35.32 | 25 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 72.03 | -27.98 | 3 | 0.0 | -20.77 | -2.41 | -33.66 | 1 |
| 38 | ADX DI cross · 1h | trend | 71.65 | -28.36 | 276 | 19.6 | -36.49 | -6.81 | -38.83 | 284 |
| 39 | Supertrend · 1h | trend | 68.61 | -31.39 | 225 | 18.7 | -35.98 | -6.83 | -39.67 | 213 |
| 40 | Bollinger breakout · 1h | breakout | 67.95 | -32.05 | 221 | 23.1 | -30.47 | -8.14 | -32.08 | 199 |
| 41 | Stochastic reversion · 1h | reversion | 67.67 | -32.33 | 429 | 40.3 | -30.44 | -3.08 | -41.91 | 417 |
| 42 | Hold BTC | benchmark | 67.40 | -32.60 | 3 | 0.0 | -30.71 | -5.43 | -36.10 | 1 |
| 43 | OBV trend · 1h | momentum | 65.44 | -34.56 | 342 | 19.3 | -36.28 | -9.12 | -37.88 | 203 |
| 44 | MACD zero-line · 1h | trend | 65.32 | -34.68 | 206 | 16.5 | -31.48 | -8.22 | -33.66 | 188 |
| 45 | RSI momentum · 1h | momentum | 64.38 | -35.62 | 208 | 15.4 | -39.20 | -8.45 | -41.02 | 193 |
| 46 | Donchian 20/10 · 1h | breakout | 63.66 | -36.34 | 188 | 17.0 | -35.89 | -7.74 | -39.81 | 195 |
| 47 | EMA 20/50 cross · 1h | trend | 63.60 | -36.40 | 138 | 9.4 | -35.23 | -10.02 | -36.21 | 114 |
| 48 | Triple EMA stack · 1h | trend | 63.45 | -36.55 | 181 | 14.9 | -37.84 | -9.43 | -39.29 | 152 |
| 49 | ROC + volume · 1h | momentum | 62.43 | -37.56 | 477 | 26.8 | -35.34 | -6.69 | -37.33 | 330 |
| 50 | Heikin-Ashi · 1h | trend | 62.31 | -37.69 | 588 | 23.0 | -43.76 | -8.30 | -47.40 | 613 |
| 51 | MFI reversion · 1h | reversion | 61.32 | -38.68 | 541 | 34.0 | -38.01 | -5.92 | -39.22 | 187 |
| 52 | EMA 9/21 cross · 1h | trend | 59.43 | -40.57 | 322 | 12.7 | -40.96 | -8.90 | -44.77 | 302 |
| 53 | MACD cross · 1h | trend | 58.87 | -41.13 | 506 | 21.1 | -48.86 | -9.14 | -52.91 | 492 |
| 54 | Agent (ML meta-label) | meta | 55.28 | -44.72 | 2089 | 25.6 | -29.05 | -3.82 | -32.87 | 293 |
| 55 | CCI reversion · 1h | reversion | 53.42 | -46.59 | 485 | 39.2 | -50.25 | -8.01 | -54.35 | 490 |
| 56 | VWAP momentum · 1h | momentum | 52.90 | -47.10 | 1146 | 22.0 | -56.63 | -11.47 | -59.04 | 1146 |
| 57 | Bollinger reversion · 1h | reversion | 51.36 | -48.63 | 419 | 36.3 | -40.43 | -4.96 | -44.76 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.80 | -9.53 | -57.81 | 682 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.17 | -9.04 | -58.80 | 576 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -40.77 | -98.92 | 5288 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.14 | -31.64 | -83.14 | 1378 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.51 | -42.15 | -93.53 | 2338 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.50 | -29.06 | -89.51 | 1833 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.63 | -32.70 | -89.82 | 2165 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.19 | -25.09 | -87.21 | 1878 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.03 | -46.45 | -98.03 | 3325 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.42 | -46.32 | -96.43 | 3297 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.73 | -32.96 | -92.73 | 2089 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.70 | -32.25 | -81.25 | 1521 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -58.34 | -99.68 | 6164 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.03 | -33.86 | -92.13 | 2420 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.08 | -35.87 | -94.11 | 3078 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -65.04 | -99.79 | 5982 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.92 | -42.09 | -92.92 | 2187 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.91 | -18.60 | -49.82 | 644 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.89 | -22.25 | -77.23 | 1591 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.16 | -48.72 | -97.18 | 3161 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -59.71 | -99.04 | 5010 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.89 | -23.05 | -69.04 | 1188 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.04 | -41.44 | -94.12 | 2608 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.56 | -5.69 | -51.47 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.28 | -29.68 | -82.76 | 1602 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -70.41 | -99.72 | 6373 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.69 | -31.82 | -91.69 | 2452 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.56 | -20.64 | -83.63 | 1960 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.71 | -33.77 | -91.71 | 2124 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -49.00 | -98.10 | 3966 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.54 | -43.35 | -89.54 | 2162 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.93 | -28.42 | -66.93 | 767 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -70.01 | -23.93 | -70.83 | 1133 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.46 | -19.39 | -84.46 | 1808 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.89 | -49.28 | -97.89 | 4297 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -106.52 | -99.93 | 8130 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.74 | -6.13 | -53.24 | 282 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T20:20 | Agent (aggressive) | buy | TNA | 37.71 | — | following Triple EMA stack |
| 2026-11-30T20:20 | Agent | buy | TNA | 14.85 | — | following Triple EMA stack |
| 2026-11-30T20:20 | MFI reversion · 1h | sell | BTC-USD | 15.27 | -0.08 | target is flat |
| 2026-11-30T20:15 | MFI reversion · 1h | buy | BTC-USD | 15.35 | — | entry |
| 2026-11-30T20:10 | MFI reversion · 1h | sell | BTC-USD | 15.32 | -0.14 | target is flat |
| 2026-11-30T20:05 | Agent (ML meta-label) | sell | SOXL | 13.84 | 0.03 | selected signal exited |
| 2026-11-30T20:01 | Agent (ML meta-label) | buy | SOXL | 13.81 | — | entry |
| 2026-11-30T19:55 | Agent (aggressive) | sell | MSFT | 37.64 | -0.03 | selected signal exited |
| 2026-11-30T19:55 | Agent | sell | MSFT | 14.83 | -0.01 | selected signal exited |
| 2026-11-30T19:55 | MFI reversion · 1h | buy | BTC-USD | 15.45 | — | entry |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 20:20:05.000103+00:00 -> 2026-11-30 20:30:05.000103+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
