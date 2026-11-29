# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-29T02:05:05.000121+00:00 · 77466 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.26 (-24.74%)

Closed trades 253, win rate 35.6%, fees £6.93, max drawdown -25.09%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.18 | -0.11 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-11-27 | SHMD 12%, PLTR 12%, WWB 12%, COHR 12%, PEPG 12%, KNOP 12%, BORR 12%, ANAB 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-27)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 23.81 · last follow-through day 2026-11-11

Best bullish scores: AAPL 6.6, TSLA 6.2, SQQQ 6.0, LABU 3.9, META 3.7, PLTR 2.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 1662 decisions in 333 calls, $0.0233 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-29T02:05 | 2 / 3 / 0 | DOGE-USD 18% |  |
| Breezy | 2026-11-29T02:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-29T02:05 | 4 / 1 / 0 | SOL-USD 59% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Triple EMA stack | TNA | 1.94 | +3.37% | 4 |
| Parabolic SAR | MSFT | 1.93 | +0.89% | 3 |
| Triple EMA stack | IWM | 1.85 | +0.91% | 4 |
| Connors RSI(2) | TNA | 1.75 | +0.78% | 6 |
| MACD zero-line | TNA | 1.53 | +5.79% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 24.21 | 3.62 | -5.42 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.61 | 16.61 | 0 | — | 15.04 | 5.29 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 5.81 | 1.12 | -9.74 | 33 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 106.19 | 6.19 | 0 | — | 4.92 | 1.62 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 98.92 | -1.08 | 44 | 27.3 | -3.51 | -0.54 | -16.65 | 44 |
| 8 | Gap and go | momentum | 98.45 | -1.54 | 225 | 31.6 | 0.12 | 0.13 | -7.66 | 214 |
| 9 | Three white soldiers · 1h | momentum | 95.81 | -4.19 | 24 | 12.5 | -2.31 | -1.74 | -6.24 | 25 |
| 10 | Hold SPY | benchmark | 95.80 | -4.20 | 0 | — | -4.97 | -1.17 | -11.71 | 1 |
| 11 | Day trade: Stocks in Play ORB | daytrade | 95.26 | -4.74 | 172 | 32.6 | -2.70 | -2.92 | -4.04 | 51 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.51 | -2.61 | -7.38 | 1 |
| 13 | Copy: Hedge-fund gurus (GURU) | copy | 95.19 | -4.81 | 0 | — | -4.63 | -0.85 | -13.24 | 1 |
| 14 | Agent (rotation) | meta | 95.15 | -4.85 | 236 | 28.8 | 1.35 | 0.51 | -5.25 | 159 |
| 15 | Copy: Insider buying | copy | 94.72 | -5.28 | 64 | 42.2 | -0.62 | 0.04 | -14.79 | 69 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.59 | -9.41 | 0 | — | -10.32 | -2.15 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.22 | -9.78 | 118 | 23.7 | -6.19 | -4.33 | -8.09 | 22 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.47 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.10 | -11.90 | 490 | 33.9 | -7.93 | -2.04 | -15.30 | 553 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.56 | -2.69 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 84.13 | -15.87 | 20 | 20.0 | -14.90 | -3.27 | -19.56 | 14 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.32 | -2.71 | -20.49 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 81.80 | -18.20 | 84 | 19.0 | -17.41 | -6.13 | -17.45 | 79 |
| 25 | Opening range 15m | breakout | 79.85 | -20.15 | 618 | 31.9 | -17.41 | -4.56 | -24.20 | 679 |
| 26 | Volume breakout · 1h | breakout | 76.81 | -23.19 | 181 | 30.4 | -21.66 | -8.68 | -21.70 | 69 |
| 27 | Connors RSI(2) · 1h | reversion | 76.61 | -23.39 | 244 | 38.9 | -15.00 | -6.87 | -15.16 | 60 |
| 28 | Parabolic SAR · 1h | trend | 76.61 | -23.39 | 221 | 27.1 | -29.84 | -7.43 | -32.33 | 181 |
| 29 | Max aggression: 5-day momentum | meta | 76.49 | -23.51 | 27 | 37.0 | -51.07 | -2.49 | -67.33 | 21 |
| 30 | Agent (aggressive) | meta | 75.56 | -24.44 | 115 | 33.0 | -13.04 | -3.68 | -14.14 | 82 |
| 31 | Agent | meta | 75.26 | -24.74 | 253 | 35.6 | -26.21 | -5.91 | -26.92 | 189 |
| 32 | Keltner breakout · 1h | breakout | 73.06 | -26.94 | 147 | 23.8 | -26.28 | -6.52 | -27.60 | 151 |
| 33 | Donchian 55/20 · 1h | breakout | 73.06 | -26.95 | 93 | 12.9 | -30.32 | -8.10 | -30.69 | 81 |
| 34 | Ichimoku · 1h | trend | 72.91 | -27.09 | 119 | 15.1 | -28.17 | -7.18 | -29.43 | 97 |
| 35 | Daily: Momentum burst | daily | 71.69 | -28.31 | 31 | 16.1 | -31.57 | -4.29 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.32 | -28.68 | 274 | 19.7 | -36.48 | -6.80 | -39.26 | 275 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 70.22 | -29.78 | 3 | 0.0 | -22.00 | -2.61 | -33.66 | 1 |
| 38 | Stochastic reversion · 1h | reversion | 68.73 | -31.27 | 419 | 40.6 | -29.73 | -2.97 | -42.39 | 423 |
| 39 | Hold BTC | benchmark | 68.56 | -31.44 | 3 | 0.0 | -29.26 | -5.18 | -36.10 | 1 |
| 40 | Supertrend · 1h | trend | 68.36 | -31.64 | 225 | 18.7 | -35.48 | -6.76 | -39.13 | 209 |
| 41 | Bollinger breakout · 1h | breakout | 67.73 | -32.27 | 220 | 23.2 | -29.95 | -7.87 | -31.73 | 211 |
| 42 | Max aggression: 1-day momentum | meta | 65.99 | -34.01 | 35 | 28.6 | -56.20 | -3.63 | -63.62 | 38 |
| 43 | OBV trend · 1h | momentum | 65.70 | -34.30 | 336 | 19.3 | -38.41 | -9.53 | -39.20 | 213 |
| 44 | EMA 20/50 cross · 1h | trend | 64.88 | -35.12 | 131 | 9.2 | -35.44 | -9.87 | -36.30 | 112 |
| 45 | MACD zero-line · 1h | trend | 64.86 | -35.14 | 206 | 16.5 | -32.82 | -8.58 | -35.82 | 184 |
| 46 | Triple EMA stack · 1h | trend | 64.77 | -35.23 | 177 | 15.3 | -39.39 | -9.79 | -41.02 | 162 |
| 47 | RSI momentum · 1h | momentum | 63.68 | -36.32 | 208 | 15.4 | -39.94 | -8.57 | -41.46 | 187 |
| 48 | MFI reversion · 1h | reversion | 63.46 | -36.54 | 529 | 33.8 | -34.35 | -5.19 | -38.87 | 192 |
| 49 | Donchian 20/10 · 1h | breakout | 63.03 | -36.97 | 188 | 17.0 | -37.68 | -8.15 | -40.87 | 198 |
| 50 | Heikin-Ashi · 1h | trend | 61.53 | -38.47 | 572 | 21.9 | -45.93 | -8.67 | -48.02 | 637 |
| 51 | ROC + volume · 1h | momentum | 61.41 | -38.59 | 477 | 26.8 | -37.94 | -7.27 | -39.62 | 337 |
| 52 | EMA 9/21 cross · 1h | trend | 59.65 | -40.35 | 318 | 12.9 | -43.27 | -9.69 | -46.63 | 311 |
| 53 | MACD cross · 1h | trend | 58.78 | -41.22 | 502 | 20.9 | -50.47 | -9.51 | -54.37 | 502 |
| 54 | Agent (ML meta-label) | meta | 55.43 | -44.57 | 2076 | 25.4 | -21.28 | -2.68 | -27.62 | 306 |
| 55 | CCI reversion · 1h | reversion | 53.64 | -46.36 | 469 | 38.6 | -49.27 | -7.72 | -55.11 | 493 |
| 56 | Bollinger reversion · 1h | reversion | 51.85 | -48.15 | 408 | 36.8 | -39.83 | -4.82 | -45.50 | 426 |
| 57 | VWAP momentum · 1h | momentum | 51.84 | -48.16 | 1128 | 21.4 | -58.41 | -11.88 | -59.71 | 1178 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.35 | -9.07 | -59.13 | 690 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.57 | -8.85 | -59.48 | 587 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.02 | -41.19 | -99.02 | 5321 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.23 | -30.91 | -83.42 | 1401 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.75 | -42.01 | -93.82 | 2374 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.69 | -28.83 | -89.73 | 1856 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.61 | -33.56 | -90.95 | 2205 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -88.00 | -25.67 | -88.15 | 1915 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.02 | -45.11 | -98.02 | 3363 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.68 | -46.41 | -96.76 | 3350 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.78 | -33.54 | -92.78 | 2061 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -81.47 | -33.72 | -81.52 | 1523 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -54.00 | -99.69 | 6243 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.38 | -35.17 | -92.44 | 2463 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.19 | -34.43 | -94.19 | 3111 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.80 | -61.48 | -99.80 | 6035 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.77 | -40.53 | -92.77 | 2229 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.01 | -18.67 | -50.51 | 652 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.49 | -22.54 | -77.85 | 1614 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.47 | -50.70 | -97.47 | 3198 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.06 | -55.70 | -99.06 | 5047 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.85 | -22.84 | -69.16 | 1206 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.31 | -43.42 | -94.32 | 2647 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.34 | -5.85 | -51.27 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -83.36 | -30.65 | -83.83 | 1642 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -66.14 | -99.74 | 6457 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.23 | -30.37 | -91.24 | 2457 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -82.85 | -20.05 | -82.85 | 1961 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.12 | -32.02 | -91.13 | 2148 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.11 | -46.50 | -98.11 | 4002 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.67 | -43.01 | -89.67 | 2179 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.15 | -27.64 | -67.15 | 775 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -71.76 | -25.15 | -72.36 | 1155 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.05 | -19.11 | -84.07 | 1827 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.97 | -47.62 | -97.97 | 4360 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.94 | -89.40 | -99.94 | 8239 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.27 | -5.97 | -52.60 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-29T02:00 | VWAP reversion · 1h | sell | XRP-USD | 20.98 | -0.19 | exit signal |
| 2026-11-29T02:00 | VWAP reversion · 1h | sell | SOL-USD | 20.99 | -0.16 | exit signal |
| 2026-11-29T01:56 | VWAP reversion · 1h | sell | DOGE-USD | 20.48 | -0.13 | target is flat |
| 2026-11-29T01:40 | VWAP reversion · 1h | buy | DOGE-USD | 20.61 | — | entry |
| 2026-11-29T01:35 | VWAP reversion · 1h | sell | DOGE-USD | 20.53 | -0.11 | target is flat |
| 2026-11-29T01:30 | VWAP reversion · 1h | buy | DOGE-USD | 20.64 | — | entry |
| 2026-11-29T01:25 | VWAP reversion · 1h | sell | DOGE-USD | 20.51 | -0.16 | target is flat |
| 2026-11-29T01:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 3.38 | -0.04 | exit signal |
| 2026-11-29T00:35 | VWAP reversion · 1h | buy | DOGE-USD | 20.67 | — | entry |
| 2026-11-29T00:30 | VWAP reversion · 1h | sell | DOGE-USD | 20.57 | -0.13 | target is flat |
| 2026-11-29T00:25 | VWAP reversion · 1h | buy | DOGE-USD | 20.71 | — | entry |
| 2026-11-29T00:15 | VWAP reversion · 1h | sell | DOGE-USD | 20.60 | -0.18 | target is flat |
| 2026-11-29T00:00 | VWAP reversion · 1h | buy | DOGE-USD | 20.78 | — | entry |
| 2026-11-29T00:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 3.42 | — | entry signal |
| 2026-11-28T23:55 | VWAP reversion · 1h | sell | DOGE-USD | 20.68 | -0.16 | target is flat |
| 2026-11-28T23:40 | VWAP reversion · 1h | buy | DOGE-USD | 20.84 | — | entry |
| 2026-11-28T23:35 | VWAP reversion · 1h | sell | DOGE-USD | 20.73 | -0.13 | target is flat |
| 2026-11-28T23:15 | VWAP reversion · 1h | buy | DOGE-USD | 20.86 | — | entry |
| 2026-11-28T23:10 | VWAP reversion · 1h | sell | DOGE-USD | 20.78 | -0.10 | target is flat |
| 2026-11-28T23:05 | VWAP reversion · 1h | buy | DOGE-USD | 20.89 | — | entry |
| 2026-11-28T23:00 | Stochastic reversion · 1h | buy | XRP-USD | 3.47 | — | rebalance up |
| 2026-11-28T23:00 | Stochastic reversion · 1h | buy | SOL-USD | 10.24 | — | rebalance up |
| 2026-11-28T23:00 | Stochastic reversion · 1h | sell | DOGE-USD | 13.74 | -0.05 | exit signal |
| 2026-11-28T23:00 | VWAP reversion · 1h | sell | DOGE-USD | 20.82 | -0.07 | target is flat |
| 2026-11-28T22:55 | Stochastic reversion · 1h | buy | SOL-USD | 3.43 | — | rebalance up |
| 2026-11-28T22:55 | Stochastic reversion · 1h | sell | DOGE-USD | 3.43 | -0.01 | rebalance down |
| 2026-11-28T22:25 | VWAP reversion · 1h | buy | DOGE-USD | 20.89 | — | entry |
| 2026-11-28T22:15 | VWAP reversion · 1h | sell | DOGE-USD | 20.78 | -0.12 | target is flat |
| 2026-11-28T22:10 | VWAP reversion · 1h | buy | DOGE-USD | 20.90 | — | entry |
| 2026-11-28T22:05 | VWAP reversion · 1h | sell | DOGE-USD | 20.84 | -0.07 | target is flat |
| 2026-11-28T21:55 | VWAP reversion · 1h | buy | DOGE-USD | 20.91 | — | entry |
| 2026-11-28T21:45 | VWAP reversion · 1h | sell | DOGE-USD | 20.80 | -0.14 | target is flat |
| 2026-11-28T21:40 | VWAP reversion · 1h | buy | DOGE-USD | 20.94 | — | entry |
| 2026-11-28T21:30 | VWAP reversion · 1h | sell | DOGE-USD | 20.88 | -0.10 | target is flat |
| 2026-11-28T20:45 | VWAP reversion · 1h | buy | DOGE-USD | 20.98 | — | entry |
| 2026-11-28T20:45 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.06 | -0.12 | target is flat |
| 2026-11-28T20:40 | VWAP reversion · 1h | sell | DOGE-USD | 20.89 | -0.14 | target is flat |
| 2026-11-28T20:40 | Connors RSI(2) · 1h | buy | DOGE-USD | 19.18 | — | entry |
| 2026-11-28T20:00 | VWAP reversion · 1h | buy | DOGE-USD | 21.03 | — | entry |
| 2026-11-28T20:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.11 | -0.10 | target is flat |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-01 02:05:05.000121+00:00 -> 2026-11-29 02:15:05.000121+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
