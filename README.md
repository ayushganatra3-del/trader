# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-29T04:35:05.000130+00:00 · 77592 ticks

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

Today: 3552 decisions in 711 calls, $0.0497 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-29T04:35 | 0 / 1 / 4 | cash |  |
| Breezy | 2026-11-29T04:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-29T04:35 | 0 / 5 / 0 | cash |  |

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
| 17 | Trend pullback · 1h | trend | 90.22 | -9.78 | 118 | 23.7 | -6.39 | -4.40 | -8.20 | 22 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.47 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.10 | -11.90 | 490 | 33.9 | -7.93 | -2.04 | -15.30 | 553 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.56 | -2.69 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 84.13 | -15.87 | 20 | 20.0 | -14.90 | -3.27 | -19.56 | 14 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.73 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.80 | -18.20 | 84 | 19.0 | -17.01 | -6.08 | -17.05 | 79 |
| 25 | Opening range 15m | breakout | 79.85 | -20.15 | 618 | 31.9 | -17.41 | -4.56 | -24.20 | 679 |
| 26 | Volume breakout · 1h | breakout | 76.81 | -23.19 | 181 | 30.4 | -21.66 | -8.68 | -21.70 | 69 |
| 27 | Parabolic SAR · 1h | trend | 76.61 | -23.39 | 221 | 27.1 | -29.84 | -7.43 | -32.33 | 181 |
| 28 | Connors RSI(2) · 1h | reversion | 76.53 | -23.48 | 244 | 38.9 | -15.08 | -6.91 | -15.14 | 61 |
| 29 | Max aggression: 5-day momentum | meta | 76.49 | -23.51 | 27 | 37.0 | -51.07 | -2.49 | -67.33 | 21 |
| 30 | Agent (aggressive) | meta | 75.56 | -24.44 | 115 | 33.0 | -13.04 | -3.68 | -14.14 | 82 |
| 31 | Agent | meta | 75.26 | -24.74 | 253 | 35.6 | -26.21 | -5.91 | -26.92 | 189 |
| 32 | Keltner breakout · 1h | breakout | 73.06 | -26.94 | 147 | 23.8 | -26.12 | -6.48 | -27.56 | 151 |
| 33 | Donchian 55/20 · 1h | breakout | 73.06 | -26.95 | 93 | 12.9 | -30.36 | -8.11 | -30.69 | 81 |
| 34 | Ichimoku · 1h | trend | 72.91 | -27.09 | 119 | 15.1 | -28.14 | -7.17 | -29.40 | 97 |
| 35 | Daily: Momentum burst | daily | 71.69 | -28.31 | 31 | 16.1 | -31.57 | -4.29 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.32 | -28.68 | 274 | 19.7 | -36.11 | -6.72 | -38.68 | 274 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 70.22 | -29.78 | 3 | 0.0 | -22.00 | -2.61 | -33.66 | 1 |
| 38 | Hold BTC | benchmark | 68.58 | -31.42 | 3 | 0.0 | -28.64 | -5.17 | -36.10 | 1 |
| 39 | Stochastic reversion · 1h | reversion | 68.56 | -31.44 | 419 | 40.6 | -29.91 | -3.00 | -42.39 | 423 |
| 40 | Supertrend · 1h | trend | 68.36 | -31.64 | 225 | 18.7 | -37.44 | -7.22 | -40.58 | 212 |
| 41 | Bollinger breakout · 1h | breakout | 67.73 | -32.27 | 220 | 23.2 | -29.92 | -7.86 | -31.73 | 211 |
| 42 | Max aggression: 1-day momentum | meta | 65.99 | -34.01 | 35 | 28.6 | -56.20 | -3.63 | -63.62 | 38 |
| 43 | OBV trend · 1h | momentum | 65.70 | -34.30 | 336 | 19.3 | -38.56 | -9.58 | -39.35 | 214 |
| 44 | EMA 20/50 cross · 1h | trend | 64.88 | -35.12 | 131 | 9.2 | -35.31 | -9.86 | -36.31 | 111 |
| 45 | MACD zero-line · 1h | trend | 64.86 | -35.14 | 206 | 16.5 | -32.87 | -8.60 | -35.87 | 184 |
| 46 | Triple EMA stack · 1h | trend | 64.77 | -35.23 | 177 | 15.3 | -39.41 | -9.79 | -41.02 | 162 |
| 47 | RSI momentum · 1h | momentum | 63.68 | -36.32 | 208 | 15.4 | -39.95 | -8.57 | -41.47 | 187 |
| 48 | MFI reversion · 1h | reversion | 63.42 | -36.58 | 529 | 33.8 | -34.41 | -5.20 | -38.87 | 191 |
| 49 | Donchian 20/10 · 1h | breakout | 63.03 | -36.97 | 188 | 17.0 | -37.61 | -8.14 | -40.81 | 198 |
| 50 | Heikin-Ashi · 1h | trend | 61.53 | -38.47 | 572 | 21.9 | -45.91 | -8.67 | -48.01 | 637 |
| 51 | ROC + volume · 1h | momentum | 61.41 | -38.59 | 477 | 26.8 | -37.89 | -7.26 | -39.57 | 337 |
| 52 | EMA 9/21 cross · 1h | trend | 59.65 | -40.35 | 318 | 12.9 | -43.43 | -9.73 | -46.68 | 311 |
| 53 | MACD cross · 1h | trend | 58.78 | -41.22 | 502 | 20.9 | -50.54 | -9.53 | -54.42 | 502 |
| 54 | Agent (ML meta-label) | meta | 55.43 | -44.57 | 2076 | 25.4 | -14.37 | -1.66 | -20.72 | 303 |
| 55 | CCI reversion · 1h | reversion | 53.63 | -46.37 | 469 | 38.6 | -49.32 | -7.73 | -55.11 | 493 |
| 56 | VWAP momentum · 1h | momentum | 51.84 | -48.16 | 1128 | 21.4 | -58.46 | -11.88 | -59.69 | 1176 |
| 57 | Bollinger reversion · 1h | reversion | 51.79 | -48.21 | 408 | 36.8 | -39.96 | -4.85 | -45.50 | 426 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.37 | -9.07 | -59.13 | 693 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.65 | -8.87 | -59.48 | 587 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.07 | -41.46 | -99.07 | 5360 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.35 | -31.26 | -83.56 | 1405 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.76 | -42.32 | -93.84 | 2378 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.73 | -28.90 | -89.75 | 1859 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.62 | -33.66 | -90.95 | 2208 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.86 | -25.67 | -88.01 | 1910 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.03 | -45.89 | -98.04 | 3367 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.69 | -46.68 | -96.76 | 3357 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.80 | -33.54 | -92.80 | 2064 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -81.47 | -33.92 | -81.63 | 1526 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -55.11 | -99.69 | 6245 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.37 | -35.27 | -92.46 | 2463 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.08 | -34.37 | -94.09 | 3102 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.80 | -62.45 | -99.80 | 6031 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.81 | -41.12 | -92.81 | 2231 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.90 | -18.67 | -50.48 | 651 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.49 | -22.54 | -77.85 | 1614 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.48 | -50.94 | -97.48 | 3201 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -56.22 | -99.04 | 5045 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.13 | -23.10 | -69.18 | 1208 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.32 | -43.68 | -94.34 | 2649 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.34 | -5.85 | -51.27 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -83.37 | -30.69 | -83.83 | 1643 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -66.78 | -99.74 | 6457 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.22 | -30.52 | -91.22 | 2456 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -82.59 | -20.10 | -82.81 | 1954 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.12 | -32.14 | -91.12 | 2148 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -46.85 | -98.09 | 3994 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.73 | -43.29 | -89.73 | 2183 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.18 | -27.70 | -67.18 | 776 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -71.76 | -25.15 | -72.36 | 1155 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -83.87 | -19.12 | -84.07 | 1821 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.94 | -47.58 | -97.94 | 4351 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.94 | -92.77 | -99.94 | 8235 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.17 | -5.93 | -52.60 | 298 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-29T04:00 | Connors RSI(2) · 1h | buy | XRP-USD | 19.15 | — | entry signal |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-01 04:35:05.000130+00:00 -> 2026-11-29 04:45:05.000130+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
