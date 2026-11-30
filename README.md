# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T16:20:05.000160+00:00 · 79292 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.41 (-25.59%)

Closed trades 257, win rate 35.0%, fees £6.99, max drawdown -25.96%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| TNA | 14.90 | +0.03 |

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

Today: 18747 decisions in 2523 calls, $0.2446 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T16:20 | 4 / 23 / 3 | TECL 15% |  |
| Breezy | 2026-11-30T16:20 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-11-30T16:20 | 7 / 21 / 2 | COIN 67% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 24.21 | 3.59 | -5.42 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.30 | 16.30 | 0 | — | 15.04 | 5.01 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.56 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.72 | 5.72 | 0 | — | 7.28 | 1.99 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.04 | 0.04 | 229 | 32.3 | 2.48 | 0.85 | -7.53 | 214 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.10 | -0.90 | 67 | 43.3 | 6.59 | 1.34 | -14.79 | 64 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.66 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.12 | -2.88 | 0 | — | -2.49 | -0.40 | -12.24 | 1 |
| 11 | Hold SPY | benchmark | 96.93 | -3.08 | 0 | — | -3.99 | -0.94 | -11.71 | 1 |
| 12 | Agent (rotation) | meta | 96.92 | -3.08 | 242 | 29.8 | 4.16 | 1.36 | -4.98 | 162 |
| 13 | Three white soldiers · 1h | momentum | 96.20 | -3.80 | 26 | 19.2 | -2.79 | -2.09 | -6.39 | 25 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.16 | -2.61 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.51 | -2.72 | -3.52 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.44 | -7.56 | 0 | — | -9.67 | -1.99 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.43 | -9.57 | 118 | 23.7 | -4.47 | -3.71 | -6.75 | 16 |
| 18 | Opening range 30m | breakout | 89.41 | -10.59 | 505 | 35.0 | -4.86 | -1.38 | -12.94 | 537 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.41 | -11.13 | 22 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.55 | -2.68 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.25 | -16.75 | 20 | 20.0 | -15.08 | -3.34 | -19.56 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.71 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -18.10 | -6.72 | -18.10 | 69 |
| 25 | Max aggression: 5-day momentum | meta | 80.99 | -19.01 | 28 | 39.3 | -48.51 | -2.23 | -67.33 | 22 |
| 26 | Opening range 15m | breakout | 80.96 | -19.04 | 633 | 32.9 | -14.37 | -3.85 | -22.04 | 661 |
| 27 | Parabolic SAR · 1h | trend | 77.33 | -22.67 | 223 | 26.9 | -29.43 | -7.25 | -31.37 | 186 |
| 28 | Volume breakout · 1h | breakout | 76.89 | -23.11 | 183 | 30.1 | -20.05 | -8.96 | -20.66 | 63 |
| 29 | Agent (aggressive) | meta | 75.73 | -24.27 | 116 | 32.8 | -13.75 | -3.89 | -14.28 | 85 |
| 30 | Connors RSI(2) · 1h | reversion | 75.31 | -24.69 | 253 | 39.1 | -15.40 | -6.86 | -15.40 | 59 |
| 31 | Agent | meta | 74.41 | -25.59 | 257 | 35.0 | -26.72 | -6.00 | -26.95 | 194 |
| 32 | Keltner breakout · 1h | breakout | 73.64 | -26.36 | 147 | 23.8 | -26.69 | -6.75 | -27.78 | 154 |
| 33 | Donchian 55/20 · 1h | breakout | 73.39 | -26.61 | 93 | 12.9 | -28.61 | -7.52 | -28.97 | 77 |
| 34 | Max aggression: 1-day momentum | meta | 73.14 | -26.86 | 35 | 28.6 | -50.67 | -2.90 | -63.62 | 36 |
| 35 | Ichimoku · 1h | trend | 72.49 | -27.51 | 121 | 14.9 | -27.35 | -6.86 | -28.64 | 97 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 71.87 | -28.12 | 3 | 0.0 | -20.76 | -2.39 | -33.66 | 1 |
| 37 | ADX DI cross · 1h | trend | 71.85 | -28.16 | 276 | 19.6 | -36.03 | -6.62 | -38.47 | 283 |
| 38 | Daily: Momentum burst | daily | 71.75 | -28.25 | 31 | 16.1 | -31.55 | -4.26 | -35.32 | 25 |
| 39 | Supertrend · 1h | trend | 69.01 | -30.99 | 225 | 18.7 | -34.16 | -6.33 | -38.72 | 221 |
| 40 | Hold BTC | benchmark | 68.84 | -31.16 | 3 | 0.0 | -29.07 | -5.10 | -36.10 | 1 |
| 41 | Stochastic reversion · 1h | reversion | 68.19 | -31.81 | 428 | 40.2 | -31.96 | -3.27 | -43.09 | 418 |
| 42 | Bollinger breakout · 1h | breakout | 68.00 | -32.00 | 220 | 23.2 | -32.01 | -8.61 | -32.50 | 203 |
| 43 | OBV trend · 1h | momentum | 65.58 | -34.42 | 341 | 19.1 | -36.55 | -9.07 | -37.82 | 206 |
| 44 | MACD zero-line · 1h | trend | 65.55 | -34.45 | 206 | 16.5 | -31.37 | -8.09 | -33.78 | 184 |
| 45 | RSI momentum · 1h | momentum | 64.35 | -35.65 | 208 | 15.4 | -38.70 | -8.21 | -40.54 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 63.58 | -36.42 | 188 | 17.0 | -37.78 | -8.10 | -40.68 | 199 |
| 47 | EMA 20/50 cross · 1h | trend | 63.55 | -36.45 | 137 | 8.8 | -35.50 | -9.98 | -36.30 | 112 |
| 48 | Triple EMA stack · 1h | trend | 63.45 | -36.55 | 181 | 14.9 | -37.34 | -9.17 | -39.07 | 150 |
| 49 | MFI reversion · 1h | reversion | 63.37 | -36.63 | 535 | 34.2 | -36.35 | -5.61 | -39.07 | 187 |
| 50 | ROC + volume · 1h | momentum | 62.76 | -37.24 | 477 | 26.8 | -39.12 | -7.26 | -41.16 | 338 |
| 51 | Heikin-Ashi · 1h | trend | 62.43 | -37.57 | 582 | 22.2 | -43.41 | -8.04 | -47.19 | 621 |
| 52 | EMA 9/21 cross · 1h | trend | 59.65 | -40.35 | 322 | 12.7 | -40.43 | -8.64 | -43.74 | 300 |
| 53 | MACD cross · 1h | trend | 59.46 | -40.54 | 502 | 20.9 | -49.29 | -9.14 | -52.85 | 497 |
| 54 | Agent (ML meta-label) | meta | 55.18 | -44.82 | 2079 | 25.4 | -29.58 | -3.90 | -34.07 | 330 |
| 55 | CCI reversion · 1h | reversion | 54.78 | -45.22 | 485 | 39.2 | -49.52 | -7.67 | -54.73 | 488 |
| 56 | VWAP momentum · 1h | momentum | 52.77 | -47.23 | 1141 | 21.9 | -55.95 | -11.17 | -57.83 | 1157 |
| 57 | Bollinger reversion · 1h | reversion | 51.66 | -48.34 | 419 | 36.3 | -40.55 | -4.93 | -45.22 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.83 | -9.14 | -58.09 | 685 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.19 | -8.63 | -59.17 | 586 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -39.25 | -98.92 | 5298 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.78 | -30.72 | -82.84 | 1372 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.52 | -41.38 | -93.55 | 2359 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.37 | -28.35 | -89.44 | 1835 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.74 | -31.81 | -90.02 | 2176 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.33 | -24.24 | -87.44 | 1883 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.01 | -45.22 | -98.01 | 3331 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.44 | -44.19 | -96.48 | 3321 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.75 | -32.61 | -92.79 | 2068 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.76 | -31.38 | -81.40 | 1529 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -54.62 | -99.67 | 6152 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.91 | -32.52 | -92.09 | 2432 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.21 | -34.47 | -94.25 | 3087 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -60.75 | -99.79 | 5973 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.81 | -40.71 | -92.81 | 2186 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.83 | -18.26 | -49.82 | 647 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.08 | -22.05 | -77.43 | 1607 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.19 | -46.57 | -97.23 | 3169 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -55.34 | -99.03 | 5005 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.54 | -22.15 | -69.10 | 1197 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.97 | -39.45 | -94.13 | 2619 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.08 | -5.28 | -51.07 | 283 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.29 | -28.58 | -82.90 | 1624 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -64.61 | -99.71 | 6352 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.53 | -30.77 | -91.59 | 2448 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.37 | -20.12 | -83.52 | 1955 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.68 | -32.91 | -91.71 | 2118 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -46.41 | -98.10 | 3958 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.34 | -42.54 | -89.38 | 2156 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.68 | -27.27 | -67.04 | 771 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -70.19 | -23.29 | -71.08 | 1140 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.27 | -18.97 | -84.40 | 1800 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.88 | -46.89 | -97.89 | 4287 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -93.00 | -99.93 | 8143 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.70 | -5.92 | -52.92 | 289 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T16:20 | Opening range 30m | buy | TQQQ | 8.96 | — | entry signal |
| 2026-11-30T16:20 | Opening range 30m | buy | QQQ | 17.89 | — | entry signal |
| 2026-11-30T16:20 | Opening range 30m | sell | GOOGL | 4.91 | 0.10 | rebalance down |
| 2026-11-30T16:20 | Opening range 15m | buy | TQQQ | 13.48 | — | entry signal |
| 2026-11-30T16:20 | Opening range 15m | buy | QQQ | 13.50 | — | entry signal |
| 2026-11-30T16:20 | Opening range 15m | sell | TECL | 6.42 | 0.00 | rebalance down |
| 2026-11-30T16:20 | Opening range 15m | sell | SOXL | 6.73 | 0.00 | rebalance down |
| 2026-11-30T16:20 | Opening range 15m | sell | GOOGL | 7.16 | 0.14 | rebalance down |
| 2026-11-30T16:20 | Opening range 15m | sell | AMZN | 6.67 | -0.03 | rebalance down |
| 2026-11-30T16:15 | Agent (aggressive) | buy | TNA | 37.83 | — | following Triple EMA stack |
| 2026-11-30T16:15 | Agent | buy | TNA | 14.88 | — | following Triple EMA stack |
| 2026-11-30T16:15 | VWAP momentum · 1h | buy | AMZN | 2.64 | — | rebalance up |
| 2026-11-30T16:15 | Opening range 30m | buy | TECL | 22.32 | — | entry signal |
| 2026-11-30T16:15 | Opening range 30m | buy | SOXL | 22.32 | — | entry signal |
| 2026-11-30T16:15 | Opening range 15m | buy | TECL | 19.90 | — | entry signal |
| 2026-11-30T16:15 | Opening range 15m | buy | SOXL | 20.21 | — | entry signal |
| 2026-11-30T16:05 | Agent (ML meta-label) | sell | SOXL | 13.82 | 0.03 | selected signal exited |
| 2026-11-30T16:05 | Agent | sell | MSFT | 14.89 | -0.07 | selected signal exited |
| 2026-11-30T16:05 | Opening range 30m | sell | MSFT | 22.16 | -0.18 | stop-loss |
| 2026-11-30T16:05 | Opening range 15m | sell | MSFT | 20.08 | -0.16 | stop-loss |
| 2026-11-30T16:00 | Agent (ML meta-label) | buy | SOXL | 13.79 | — | entry |
| 2026-11-30T16:00 | Stochastic reversion · 1h | buy | ETH-USD | 10.35 | — | entry signal |
| 2026-11-30T16:00 | Stochastic reversion · 1h | buy | BTC-USD | 13.65 | — | entry signal |
| 2026-11-30T16:00 | Stochastic reversion · 1h | sell | NVDA | 3.64 | 0.11 | rebalance down |
| 2026-11-30T16:00 | Stochastic reversion · 1h | sell | MSFT | 3.48 | 0.04 | rebalance down |
| 2026-11-30T16:00 | VWAP momentum · 1h | buy | PLTR | 2.68 | — | rebalance up |
| 2026-11-30T16:00 | VWAP momentum · 1h | buy | MSFT | 2.65 | — | rebalance up |
| 2026-11-30T16:00 | VWAP momentum · 1h | sell | DOGE-USD | 10.50 | -0.09 | exit signal |
| 2026-11-30T16:00 | Parabolic SAR · 1h | buy | TECL | 6.28 | — | entry |
| 2026-11-30T16:00 | Parabolic SAR · 1h | buy | GOOGL | 6.43 | — | entry |
| 2026-11-30T16:00 | Parabolic SAR · 1h | sell | XRP-USD | 6.36 | -0.09 | exit signal |
| 2026-11-30T16:00 | Parabolic SAR · 1h | sell | DOGE-USD | 6.35 | -0.11 | exit signal |
| 2026-11-30T15:55 | Agent (ML meta-label) | sell | SOXL | 13.84 | 0.07 | selected signal exited |
| 2026-11-30T15:55 | Gap and go | buy | TQQQ | 24.89 | — | entry signal |
| 2026-11-30T15:55 | Gap and go | buy | TECL | 24.89 | — | entry signal |
| 2026-11-30T15:50 | Agent (ML meta-label) | buy | SOXL | 13.77 | — | entry |
| 2026-11-30T15:45 | Agent | sell | LABU | 14.38 | -0.68 | selected signal exited |
| 2026-11-30T15:40 | Opening range 30m | buy | MSFT | 22.33 | — | entry signal |
| 2026-11-30T15:40 | Opening range 30m | sell | SQQQ | 22.08 | -0.25 | exit signal |
| 2026-11-30T15:40 | Opening range 15m | buy | MSFT | 20.24 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 16:20:05.000160+00:00 -> 2026-11-30 16:30:05.000160+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
