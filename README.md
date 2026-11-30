# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T06:20:05.000129+00:00 · 78777 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.27 (-24.73%)

Closed trades 253, win rate 35.6%, fees £6.93, max drawdown -25.09%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.19 | -0.10 |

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

Today: 4878 decisions in 978 calls, $0.0681 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T06:20 | 3 / 1 / 1 | cash |  |
| Breezy | 2026-11-30T06:20 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-30T06:20 | 1 / 4 / 0 | ETH-USD 51% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.68 | 16.68 | 0 | — | 15.04 | 5.24 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 5.81 | 1.11 | -9.74 | 33 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 106.26 | 6.26 | 0 | — | 4.92 | 1.61 | -6.60 | 1 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 98.92 | -1.08 | 44 | 27.3 | -3.51 | -0.53 | -16.65 | 44 |
| 8 | Gap and go | momentum | 98.50 | -1.50 | 225 | 31.6 | 0.05 | 0.10 | -7.66 | 214 |
| 9 | Three white soldiers · 1h | momentum | 95.87 | -4.13 | 24 | 12.5 | -2.34 | -1.75 | -6.24 | 24 |
| 10 | Hold SPY | benchmark | 95.86 | -4.14 | 0 | — | -4.97 | -1.16 | -11.71 | 1 |
| 11 | Day trade: Stocks in Play ORB | daytrade | 95.29 | -4.71 | 172 | 32.6 | -2.70 | -2.90 | -4.04 | 51 |
| 12 | Copy: Hedge-fund gurus (GURU) | copy | 95.26 | -4.74 | 0 | — | -4.63 | -0.84 | -13.24 | 1 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.51 | -2.59 | -7.38 | 2 |
| 14 | Agent (rotation) | meta | 95.18 | -4.82 | 236 | 28.8 | 2.69 | 0.92 | -4.98 | 155 |
| 15 | Copy: Insider buying | copy | 94.78 | -5.22 | 64 | 42.2 | 2.84 | 0.69 | -14.79 | 61 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.64 | -9.36 | 0 | — | -10.32 | -2.13 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.17 | -9.82 | 118 | 23.7 | -4.82 | -3.47 | -6.94 | 19 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.41 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.15 | -11.85 | 490 | 33.9 | -7.99 | -2.05 | -15.30 | 553 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.56 | -2.67 | -20.94 | 2 |
| 21 | Daily: Bullish score | daily | 84.15 | -15.85 | 20 | 20.0 | -14.90 | -3.24 | -19.56 | 18 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.71 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.30 | -5.87 | -17.38 | 80 |
| 25 | Opening range 15m | breakout | 79.90 | -20.10 | 618 | 31.9 | -17.45 | -4.55 | -24.19 | 679 |
| 26 | Parabolic SAR · 1h | trend | 76.65 | -23.34 | 221 | 27.1 | -29.32 | -7.23 | -30.90 | 184 |
| 27 | Max aggression: 5-day momentum | meta | 76.54 | -23.46 | 27 | 37.0 | -51.07 | -2.47 | -67.33 | 21 |
| 28 | Volume breakout · 1h | breakout | 76.20 | -23.80 | 183 | 30.1 | -21.70 | -9.13 | -21.71 | 69 |
| 29 | Connors RSI(2) · 1h | reversion | 75.88 | -24.12 | 252 | 38.9 | -14.44 | -6.53 | -14.82 | 60 |
| 30 | Agent (aggressive) | meta | 75.59 | -24.41 | 115 | 33.0 | -13.06 | -3.66 | -14.14 | 82 |
| 31 | Agent | meta | 75.27 | -24.73 | 253 | 35.6 | -26.22 | -5.86 | -26.92 | 191 |
| 32 | Keltner breakout · 1h | breakout | 73.11 | -26.89 | 147 | 23.8 | -25.97 | -6.38 | -26.80 | 152 |
| 33 | Donchian 55/20 · 1h | breakout | 73.09 | -26.91 | 93 | 12.9 | -28.95 | -7.65 | -29.23 | 78 |
| 34 | Ichimoku · 1h | trend | 72.16 | -27.84 | 121 | 14.9 | -27.62 | -6.96 | -28.95 | 96 |
| 35 | Daily: Momentum burst | daily | 71.70 | -28.30 | 31 | 16.1 | -31.52 | -4.26 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.36 | -28.64 | 274 | 19.7 | -36.29 | -6.70 | -38.16 | 282 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 70.27 | -29.73 | 3 | 0.0 | -22.00 | -2.59 | -33.66 | 1 |
| 38 | Hold BTC | benchmark | 69.45 | -30.55 | 3 | 0.0 | -28.81 | -5.06 | -36.10 | 1 |
| 39 | Supertrend · 1h | trend | 68.41 | -31.59 | 225 | 18.7 | -34.88 | -6.56 | -38.31 | 212 |
| 40 | Stochastic reversion · 1h | reversion | 68.32 | -31.68 | 428 | 40.2 | -29.60 | -2.93 | -42.39 | 424 |
| 41 | Bollinger breakout · 1h | breakout | 67.77 | -32.23 | 220 | 23.2 | -29.61 | -7.69 | -31.73 | 212 |
| 42 | Max aggression: 1-day momentum | meta | 66.04 | -33.96 | 35 | 28.6 | -56.98 | -3.69 | -63.62 | 37 |
| 43 | OBV trend · 1h | momentum | 65.20 | -34.80 | 339 | 19.2 | -37.08 | -9.18 | -37.72 | 211 |
| 44 | MACD zero-line · 1h | trend | 64.90 | -35.10 | 206 | 16.5 | -32.93 | -8.59 | -34.87 | 186 |
| 45 | EMA 20/50 cross · 1h | trend | 64.08 | -35.92 | 134 | 9.0 | -35.89 | -10.11 | -36.48 | 117 |
| 46 | Triple EMA stack · 1h | trend | 63.91 | -36.09 | 179 | 15.1 | -38.50 | -9.46 | -39.51 | 158 |
| 47 | RSI momentum · 1h | momentum | 63.72 | -36.28 | 208 | 15.4 | -38.76 | -8.23 | -40.56 | 187 |
| 48 | MFI reversion · 1h | reversion | 63.36 | -36.64 | 532 | 33.8 | -32.39 | -4.72 | -38.90 | 194 |
| 49 | Donchian 20/10 · 1h | breakout | 63.07 | -36.93 | 188 | 17.0 | -36.72 | -7.86 | -39.62 | 199 |
| 50 | ROC + volume · 1h | momentum | 61.45 | -38.55 | 477 | 26.8 | -36.42 | -6.84 | -38.22 | 342 |
| 51 | Heikin-Ashi · 1h | trend | 61.42 | -38.58 | 577 | 21.8 | -44.92 | -8.50 | -47.61 | 637 |
| 52 | EMA 9/21 cross · 1h | trend | 59.31 | -40.70 | 322 | 12.7 | -42.64 | -9.45 | -45.74 | 310 |
| 53 | MACD cross · 1h | trend | 58.82 | -41.18 | 502 | 20.9 | -49.59 | -9.20 | -53.23 | 501 |
| 54 | Agent (ML meta-label) | meta | 55.44 | -44.56 | 2076 | 25.4 | -18.11 | -2.35 | -22.80 | 290 |
| 55 | CCI reversion · 1h | reversion | 53.54 | -46.46 | 477 | 38.4 | -49.70 | -7.77 | -55.11 | 495 |
| 56 | Bollinger reversion · 1h | reversion | 51.90 | -48.10 | 417 | 36.5 | -39.75 | -4.77 | -45.50 | 431 |
| 57 | VWAP momentum · 1h | momentum | 51.88 | -48.12 | 1128 | 21.4 | -57.23 | -11.48 | -58.60 | 1176 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.91 | -9.17 | -59.13 | 689 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.74 | -8.81 | -59.48 | 588 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -39.71 | -98.95 | 5320 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.96 | -31.07 | -83.03 | 1398 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.64 | -41.57 | -93.64 | 2383 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.46 | -28.53 | -89.51 | 1853 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.13 | -33.05 | -90.32 | 2200 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.50 | -24.59 | -87.56 | 1909 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.01 | -44.91 | -98.03 | 3368 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.56 | -45.12 | -96.56 | 3357 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.89 | -32.79 | -92.89 | 2078 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -81.43 | -33.45 | -81.43 | 1530 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -53.70 | -99.68 | 6221 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.24 | -34.33 | -92.35 | 2463 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.21 | -34.13 | -94.21 | 3118 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.71 | -99.79 | 6014 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.74 | -40.18 | -92.78 | 2229 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.02 | -18.39 | -50.14 | 648 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.42 | -22.54 | -77.78 | 1621 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.31 | -49.04 | -97.31 | 3188 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -54.53 | -99.03 | 5042 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.95 | -22.63 | -69.12 | 1210 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.15 | -41.89 | -94.23 | 2651 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.37 | -5.80 | -51.27 | 286 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -83.21 | -30.66 | -83.52 | 1649 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -63.58 | -99.72 | 6429 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.39 | -30.25 | -91.39 | 2452 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.30 | -20.10 | -83.63 | 1971 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.31 | -32.46 | -91.51 | 2147 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -46.21 | -98.10 | 3989 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.28 | -41.90 | -89.40 | 2181 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.28 | -27.76 | -67.28 | 783 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -71.35 | -25.07 | -71.48 | 1156 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.22 | -19.12 | -84.64 | 1832 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.88 | -46.51 | -97.89 | 4342 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -97.65 | -99.93 | 8212 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.42 | -5.94 | -52.60 | 298 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T06:02 | Triple EMA stack · 1h | sell | BTC-USD | 3.20 | -0.01 | rebalance down |
| 2026-11-30T06:00 | Triple EMA stack · 1h | buy | ETH-USD | 12.80 | — | entry signal |
| 2026-11-30T05:00 | Heikin-Ashi · 1h | buy | SOL-USD | 3.24 | — | entry signal |
| 2026-11-30T05:00 | Heikin-Ashi · 1h | buy | ETH-USD | 3.24 | — | entry signal |
| 2026-11-30T05:00 | EMA 20/50 cross · 1h | buy | ETH-USD | 9.18 | — | entry signal |
| 2026-11-30T02:00 | Triple EMA stack · 1h | buy | BTC-USD | 16.01 | — | entry signal |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 06:20:05.000129+00:00 -> 2026-11-30 06:30:05.000129+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
