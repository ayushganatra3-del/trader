# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T01:51:05.000130+00:00 · 78544 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.28 (-24.72%)

Closed trades 253, win rate 35.6%, fees £6.93, max drawdown -25.09%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.20 | -0.09 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-11-27 | SHMD 12%, PLTR 12%, COHR 12%, KNOP 12%, BORR 12%, BH 12%, PAM 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-27)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 23.81 · last follow-through day 2026-11-11

Best bullish scores: AAPL 6.6, TSLA 6.2, SQQQ 6.0, LABU 3.9, META 3.7, PLTR 2.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 1395 decisions in 279 calls, $0.0195 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T01:51 | 1 / 4 / 0 | SOL-USD 18% |  |
| Breezy | 2026-11-30T01:51 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-30T01:51 | 4 / 1 / 0 | ETH-USD 65% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.72 | 16.72 | 0 | — | 15.04 | 5.24 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 5.81 | 1.11 | -9.74 | 33 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 106.30 | 6.29 | 0 | — | 4.92 | 1.61 | -6.60 | 1 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 98.92 | -1.08 | 44 | 27.3 | -3.51 | -0.53 | -16.65 | 44 |
| 8 | Gap and go | momentum | 98.52 | -1.48 | 225 | 31.6 | 0.05 | 0.10 | -7.66 | 214 |
| 9 | Three white soldiers · 1h | momentum | 95.90 | -4.10 | 24 | 12.5 | -2.34 | -1.75 | -6.24 | 24 |
| 10 | Hold SPY | benchmark | 95.89 | -4.11 | 0 | — | -4.97 | -1.16 | -11.71 | 1 |
| 11 | Day trade: Stocks in Play ORB | daytrade | 95.30 | -4.70 | 172 | 32.6 | -2.70 | -2.90 | -4.04 | 51 |
| 12 | Copy: Hedge-fund gurus (GURU) | copy | 95.29 | -4.71 | 0 | — | -4.63 | -0.84 | -13.24 | 1 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.51 | -2.59 | -7.38 | 2 |
| 14 | Agent (rotation) | meta | 95.20 | -4.80 | 236 | 28.8 | 2.69 | 0.92 | -4.98 | 155 |
| 15 | Copy: Insider buying | copy | 94.81 | -5.19 | 64 | 42.2 | -1.59 | -0.17 | -14.79 | 66 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.67 | -9.33 | 0 | — | -10.32 | -2.13 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.14 | -9.86 | 118 | 23.7 | -4.86 | -3.51 | -6.94 | 19 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.41 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.18 | -11.82 | 490 | 33.9 | -7.99 | -2.05 | -15.30 | 553 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.56 | -2.67 | -20.94 | 2 |
| 21 | Daily: Bullish score | daily | 84.15 | -15.85 | 20 | 20.0 | -14.90 | -3.24 | -19.56 | 18 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.71 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.32 | -5.88 | -17.38 | 81 |
| 25 | Opening range 15m | breakout | 79.93 | -20.07 | 618 | 31.9 | -17.45 | -4.55 | -24.19 | 679 |
| 26 | Parabolic SAR · 1h | trend | 76.68 | -23.32 | 221 | 27.1 | -28.99 | -7.13 | -30.93 | 182 |
| 27 | Max aggression: 5-day momentum | meta | 76.57 | -23.43 | 27 | 37.0 | -51.07 | -2.47 | -67.33 | 21 |
| 28 | Volume breakout · 1h | breakout | 76.20 | -23.80 | 183 | 30.1 | -21.70 | -9.13 | -21.71 | 69 |
| 29 | Connors RSI(2) · 1h | reversion | 75.88 | -24.12 | 252 | 38.9 | -14.44 | -6.53 | -14.82 | 60 |
| 30 | Agent (aggressive) | meta | 75.60 | -24.40 | 115 | 33.0 | -13.06 | -3.66 | -14.14 | 82 |
| 31 | Agent | meta | 75.28 | -24.72 | 253 | 35.6 | -26.22 | -5.86 | -26.92 | 191 |
| 32 | Keltner breakout · 1h | breakout | 73.13 | -26.87 | 147 | 23.8 | -26.22 | -6.42 | -27.03 | 153 |
| 33 | Donchian 55/20 · 1h | breakout | 73.11 | -26.89 | 93 | 12.9 | -28.95 | -7.65 | -29.23 | 78 |
| 34 | Ichimoku · 1h | trend | 72.17 | -27.83 | 121 | 14.9 | -27.94 | -7.06 | -28.95 | 97 |
| 35 | Daily: Momentum burst | daily | 71.71 | -28.29 | 31 | 16.1 | -31.52 | -4.26 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.39 | -28.61 | 274 | 19.7 | -36.81 | -6.83 | -39.89 | 283 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 70.29 | -29.71 | 3 | 0.0 | -22.00 | -2.59 | -33.66 | 1 |
| 38 | Hold BTC | benchmark | 69.56 | -30.44 | 3 | 0.0 | -27.83 | -4.84 | -36.10 | 1 |
| 39 | Supertrend · 1h | trend | 68.43 | -31.57 | 225 | 18.7 | -37.06 | -6.99 | -40.13 | 217 |
| 40 | Stochastic reversion · 1h | reversion | 68.33 | -31.67 | 428 | 40.2 | -29.64 | -2.94 | -42.39 | 424 |
| 41 | Bollinger breakout · 1h | breakout | 67.79 | -32.21 | 220 | 23.2 | -29.61 | -7.69 | -31.73 | 212 |
| 42 | Max aggression: 1-day momentum | meta | 66.06 | -33.94 | 35 | 28.6 | -56.98 | -3.69 | -63.62 | 37 |
| 43 | OBV trend · 1h | momentum | 65.20 | -34.80 | 339 | 19.2 | -37.74 | -9.30 | -38.07 | 215 |
| 44 | MACD zero-line · 1h | trend | 64.92 | -35.08 | 206 | 16.5 | -33.50 | -8.78 | -35.41 | 186 |
| 45 | EMA 20/50 cross · 1h | trend | 64.20 | -35.80 | 134 | 9.0 | -35.65 | -10.08 | -36.42 | 113 |
| 46 | Triple EMA stack · 1h | trend | 64.03 | -35.97 | 179 | 15.1 | -38.41 | -9.43 | -39.64 | 159 |
| 47 | RSI momentum · 1h | momentum | 63.74 | -36.26 | 208 | 15.4 | -38.97 | -8.30 | -40.56 | 187 |
| 48 | MFI reversion · 1h | reversion | 63.38 | -36.62 | 532 | 33.8 | -32.39 | -4.72 | -38.90 | 194 |
| 49 | Donchian 20/10 · 1h | breakout | 63.09 | -36.91 | 188 | 17.0 | -36.72 | -7.86 | -39.62 | 199 |
| 50 | Heikin-Ashi · 1h | trend | 61.49 | -38.51 | 577 | 21.8 | -44.86 | -8.48 | -47.60 | 635 |
| 51 | ROC + volume · 1h | momentum | 61.47 | -38.53 | 477 | 26.8 | -36.32 | -6.81 | -38.22 | 342 |
| 52 | EMA 9/21 cross · 1h | trend | 59.32 | -40.68 | 322 | 12.7 | -42.33 | -9.37 | -45.40 | 309 |
| 53 | MACD cross · 1h | trend | 58.84 | -41.16 | 502 | 20.9 | -50.13 | -9.32 | -53.34 | 502 |
| 54 | Agent (ML meta-label) | meta | 55.44 | -44.56 | 2076 | 25.4 | -19.73 | -2.43 | -24.68 | 307 |
| 55 | CCI reversion · 1h | reversion | 53.55 | -46.45 | 477 | 38.4 | -49.70 | -7.77 | -55.11 | 495 |
| 56 | Bollinger reversion · 1h | reversion | 51.90 | -48.10 | 417 | 36.5 | -39.75 | -4.77 | -45.50 | 431 |
| 57 | VWAP momentum · 1h | momentum | 51.89 | -48.11 | 1128 | 21.4 | -57.16 | -11.45 | -58.60 | 1171 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.81 | -9.13 | -59.13 | 694 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.09 | -8.92 | -59.48 | 589 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -39.32 | -98.94 | 5319 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.97 | -31.00 | -83.05 | 1397 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.65 | -41.29 | -93.65 | 2381 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.40 | -28.35 | -89.46 | 1850 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.20 | -33.06 | -90.41 | 2203 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.58 | -24.76 | -87.68 | 1907 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.98 | -44.19 | -98.01 | 3363 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.56 | -44.90 | -96.56 | 3357 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.83 | -32.87 | -92.83 | 2079 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -81.56 | -33.48 | -81.56 | 1532 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -53.26 | -99.68 | 6218 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.19 | -34.11 | -92.31 | 2464 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.08 | -33.41 | -94.11 | 3102 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.29 | -99.79 | 6016 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.71 | -40.02 | -92.75 | 2227 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.94 | -18.31 | -50.19 | 651 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.42 | -22.46 | -77.77 | 1621 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.34 | -49.02 | -97.34 | 3192 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -54.41 | -99.03 | 5043 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.05 | -22.79 | -69.23 | 1213 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.17 | -41.84 | -94.24 | 2652 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.37 | -5.80 | -51.27 | 286 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -83.20 | -30.56 | -83.55 | 1650 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -63.21 | -99.72 | 6434 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.40 | -30.26 | -91.40 | 2453 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.30 | -20.10 | -83.63 | 1971 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.34 | -32.50 | -91.55 | 2148 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -46.06 | -98.11 | 3990 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.32 | -41.72 | -89.44 | 2177 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.24 | -27.69 | -67.25 | 786 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -71.33 | -24.98 | -71.52 | 1157 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.12 | -19.02 | -84.54 | 1828 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.87 | -46.18 | -97.89 | 4337 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -93.08 | -99.94 | 8223 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.42 | -5.94 | -52.60 | 298 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T01:00 | MFI reversion · 1h | sell | ETH-USD | 5.41 | 0.04 | exit signal |
| 2026-11-30T01:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 10.70 | — | entry signal |
| 2026-11-30T00:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 19.02 | 0.07 | exit signal |
| 2026-11-30T00:00 | OBV trend · 1h | buy | SOL-USD | 4.19 | — | entry signal |
| 2026-11-30T00:00 | OBV trend · 1h | buy | DOGE-USD | 10.86 | — | entry signal |
| 2026-11-30T00:00 | Trend pullback · 1h | buy | DOGE-USD | 22.56 | — | entry signal |
| 2026-11-29T23:15 | EMA 9/21 cross · 1h | sell | ETH-USD | 4.51 | -0.06 | stop-loss |
| 2026-11-29T23:10 | EMA 9/21 cross · 1h | sell | BTC-USD | 3.65 | -0.08 | stop-loss |
| 2026-11-29T22:10 | EMA 9/21 cross · 1h | buy | ETH-USD | 4.57 | — | entry |
| 2026-11-29T22:10 | EMA 9/21 cross · 1h | sell | SOL-USD | 4.47 | -0.12 | stop-loss |
| 2026-11-29T22:10 | EMA 9/21 cross · 1h | sell | DOGE-USD | 4.48 | -0.11 | stop-loss |
| 2026-11-29T22:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 18.95 | — | entry signal |
| 2026-11-29T22:00 | Volume breakout · 1h | sell | SOL-USD | 18.85 | -0.35 | exit signal |
| 2026-11-29T22:00 | Volume breakout · 1h | sell | DOGE-USD | 18.93 | -0.27 | exit signal |
| 2026-11-29T22:00 | Heikin-Ashi · 1h | sell | ETH-USD | 2.89 | -0.04 | exit signal |
| 2026-11-29T21:45 | OBV trend · 1h | sell | BTC-USD | 10.79 | -0.15 | stop-loss |
| 2026-11-29T21:45 | EMA 20/50 cross · 1h | sell | BTC-USD | 7.92 | -0.17 | stop-loss |
| 2026-11-29T21:40 | OBV trend · 1h | sell | SOL-USD | 4.27 | -0.08 | stop-loss |
| 2026-11-29T21:40 | Triple EMA stack · 1h | sell | SOL-USD | 15.93 | -0.35 | stop-loss |
| 2026-11-29T21:40 | EMA 20/50 cross · 1h | sell | SOL-USD | 9.03 | -0.23 | stop-loss |
| 2026-11-29T21:35 | OBV trend · 1h | buy | SOL-USD | 1.92 | — | rebalance up |
| 2026-11-29T21:35 | OBV trend · 1h | buy | BTC-USD | 7.28 | — | rebalance up |
| 2026-11-29T21:35 | OBV trend · 1h | sell | DOGE-USD | 9.20 | -0.24 | stop-loss |
| 2026-11-29T21:35 | Ichimoku · 1h | sell | SOL-USD | 17.85 | -0.38 | stop-loss |
| 2026-11-29T21:35 | Ichimoku · 1h | sell | DOGE-USD | 17.84 | -0.39 | stop-loss |
| 2026-11-29T21:35 | Triple EMA stack · 1h | buy | SOL-USD | 3.36 | — | rebalance up |
| 2026-11-29T21:35 | Triple EMA stack · 1h | sell | DOGE-USD | 15.78 | -0.42 | stop-loss |
| 2026-11-29T21:35 | EMA 20/50 cross · 1h | sell | DOGE-USD | 10.54 | -0.28 | stop-loss |
| 2026-11-29T21:25 | Squeeze breakout · 1h | sell | SOL-USD | 20.21 | -0.24 | stop-loss |
| 2026-11-29T21:05 | Squeeze breakout · 1h | sell | DOGE-USD | 20.30 | -0.15 | stop-loss |
| 2026-11-29T21:05 | Squeeze breakout · 1h | sell | BTC-USD | 20.33 | -0.14 | stop-loss |
| 2026-11-29T21:00 | OBV trend · 1h | buy | BTC-USD | 3.66 | — | entry signal |
| 2026-11-29T21:00 | OBV trend · 1h | sell | DOGE-USD | 3.66 | -0.04 | rebalance down |
| 2026-11-29T21:00 | Heikin-Ashi · 1h | sell | XRP-USD | 2.91 | -0.02 | exit signal |
| 2026-11-29T21:00 | Heikin-Ashi · 1h | sell | SOL-USD | 3.23 | -0.01 | exit signal |
| 2026-11-29T21:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 3.24 | 0.01 | exit signal |
| 2026-11-29T21:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 8.10 | — | entry signal |
| 2026-11-29T20:51 | Ichimoku · 1h | buy | SOL-USD | 18.23 | — | entry |
| 2026-11-29T20:51 | Ichimoku · 1h | buy | DOGE-USD | 18.23 | — | entry |
| 2026-11-29T18:00 | OBV trend · 1h | buy | SOL-USD | 2.43 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 01:51:05.000130+00:00 -> 2026-11-30 02:01:05.000130+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
