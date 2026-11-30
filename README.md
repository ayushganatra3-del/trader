# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T04:20:05.000132+00:00 · 78675 ticks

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

Today: 3360 decisions in 672 calls, $0.0469 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T04:20 | 0 / 0 / 5 | cash |  |
| Breezy | 2026-11-30T04:20 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-30T04:20 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | MSFT | 2.00 | +0.70% | 5 |
| Triple EMA stack | TNA | 1.94 | +3.37% | 4 |
| Parabolic SAR | MSFT | 1.93 | +0.89% | 3 |
| Triple EMA stack | LABU | 1.93 | +7.62% | 4 |
| OBV trend | QQQ | 1.91 | +1.18% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 24.21 | 3.59 | -5.42 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.76 | 16.76 | 0 | — | 15.04 | 5.24 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 5.81 | 1.11 | -9.74 | 33 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 106.33 | 6.33 | 0 | — | 4.92 | 1.61 | -6.60 | 1 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 98.92 | -1.08 | 44 | 27.3 | -3.51 | -0.53 | -16.65 | 44 |
| 8 | Gap and go | momentum | 98.55 | -1.46 | 225 | 31.6 | 0.05 | 0.10 | -7.66 | 214 |
| 9 | Three white soldiers · 1h | momentum | 95.94 | -4.06 | 24 | 12.5 | -2.31 | -1.73 | -6.24 | 25 |
| 10 | Hold SPY | benchmark | 95.92 | -4.08 | 0 | — | -4.97 | -1.16 | -11.71 | 1 |
| 11 | Day trade: Stocks in Play ORB | daytrade | 95.32 | -4.68 | 172 | 32.6 | -2.70 | -2.90 | -4.04 | 51 |
| 12 | Copy: Hedge-fund gurus (GURU) | copy | 95.32 | -4.68 | 0 | — | -4.63 | -0.84 | -13.24 | 1 |
| 13 | Agent (rotation) | meta | 95.22 | -4.78 | 236 | 28.8 | 2.69 | 0.92 | -4.98 | 156 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.51 | -2.59 | -7.38 | 2 |
| 15 | Copy: Insider buying | copy | 94.85 | -5.16 | 64 | 42.2 | -1.59 | -0.17 | -14.79 | 66 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.70 | -9.30 | 0 | — | -10.32 | -2.13 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.26 | -9.74 | 118 | 23.7 | -4.74 | -3.41 | -6.94 | 19 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.41 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.21 | -11.79 | 490 | 33.9 | -7.93 | -2.02 | -15.30 | 553 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.56 | -2.67 | -20.94 | 2 |
| 21 | Daily: Bullish score | daily | 84.16 | -15.84 | 20 | 20.0 | -14.90 | -3.24 | -19.56 | 18 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.71 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.67 | -5.96 | -17.38 | 81 |
| 25 | Opening range 15m | breakout | 79.96 | -20.04 | 618 | 31.9 | -17.40 | -4.52 | -24.19 | 679 |
| 26 | Parabolic SAR · 1h | trend | 76.71 | -23.29 | 221 | 27.1 | -29.23 | -7.20 | -30.90 | 184 |
| 27 | Max aggression: 5-day momentum | meta | 76.59 | -23.41 | 27 | 37.0 | -51.07 | -2.47 | -67.33 | 21 |
| 28 | Volume breakout · 1h | breakout | 76.21 | -23.79 | 183 | 30.1 | -21.70 | -9.13 | -21.71 | 69 |
| 29 | Connors RSI(2) · 1h | reversion | 75.89 | -24.11 | 252 | 38.9 | -14.44 | -6.53 | -14.82 | 60 |
| 30 | Agent (aggressive) | meta | 75.61 | -24.39 | 115 | 33.0 | -13.06 | -3.66 | -14.14 | 82 |
| 31 | Agent | meta | 75.28 | -24.72 | 253 | 35.6 | -26.22 | -5.86 | -26.92 | 191 |
| 32 | Keltner breakout · 1h | breakout | 73.15 | -26.85 | 147 | 23.8 | -25.97 | -6.38 | -26.80 | 152 |
| 33 | Donchian 55/20 · 1h | breakout | 73.13 | -26.87 | 93 | 12.9 | -28.95 | -7.65 | -29.23 | 78 |
| 34 | Ichimoku · 1h | trend | 72.17 | -27.83 | 121 | 14.9 | -27.62 | -6.96 | -28.95 | 96 |
| 35 | Daily: Momentum burst | daily | 71.72 | -28.28 | 31 | 16.1 | -31.52 | -4.26 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.41 | -28.59 | 274 | 19.7 | -36.26 | -6.70 | -38.16 | 282 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 70.31 | -29.69 | 3 | 0.0 | -22.00 | -2.59 | -33.66 | 1 |
| 38 | Hold BTC | benchmark | 69.78 | -30.22 | 3 | 0.0 | -27.96 | -4.87 | -36.10 | 1 |
| 39 | Supertrend · 1h | trend | 68.45 | -31.55 | 225 | 18.7 | -36.97 | -6.96 | -40.13 | 217 |
| 40 | Stochastic reversion · 1h | reversion | 68.34 | -31.66 | 428 | 40.2 | -29.64 | -2.94 | -42.39 | 424 |
| 41 | Bollinger breakout · 1h | breakout | 67.82 | -32.18 | 220 | 23.2 | -29.61 | -7.69 | -31.73 | 212 |
| 42 | Max aggression: 1-day momentum | meta | 66.08 | -33.92 | 35 | 28.6 | -56.98 | -3.69 | -63.62 | 37 |
| 43 | OBV trend · 1h | momentum | 65.29 | -34.71 | 339 | 19.2 | -38.27 | -9.32 | -38.59 | 216 |
| 44 | MACD zero-line · 1h | trend | 64.94 | -35.06 | 206 | 16.5 | -32.51 | -8.44 | -34.55 | 183 |
| 45 | EMA 20/50 cross · 1h | trend | 64.24 | -35.76 | 134 | 9.0 | -35.50 | -10.02 | -36.11 | 112 |
| 46 | Triple EMA stack · 1h | trend | 64.09 | -35.91 | 179 | 15.1 | -38.42 | -9.43 | -39.65 | 158 |
| 47 | RSI momentum · 1h | momentum | 63.76 | -36.24 | 208 | 15.4 | -38.93 | -8.29 | -40.56 | 187 |
| 48 | MFI reversion · 1h | reversion | 63.40 | -36.60 | 532 | 33.8 | -32.38 | -4.72 | -38.90 | 194 |
| 49 | Donchian 20/10 · 1h | breakout | 63.11 | -36.89 | 188 | 17.0 | -36.72 | -7.86 | -39.62 | 199 |
| 50 | Heikin-Ashi · 1h | trend | 61.51 | -38.49 | 577 | 21.8 | -44.86 | -8.48 | -47.60 | 635 |
| 51 | ROC + volume · 1h | momentum | 61.49 | -38.51 | 477 | 26.8 | -36.66 | -6.93 | -38.31 | 342 |
| 52 | EMA 9/21 cross · 1h | trend | 59.34 | -40.66 | 322 | 12.7 | -42.40 | -9.39 | -45.48 | 310 |
| 53 | MACD cross · 1h | trend | 58.86 | -41.14 | 502 | 20.9 | -50.03 | -9.29 | -53.23 | 504 |
| 54 | Agent (ML meta-label) | meta | 55.45 | -44.55 | 2076 | 25.4 | -23.23 | -2.96 | -27.65 | 291 |
| 55 | CCI reversion · 1h | reversion | 53.57 | -46.43 | 477 | 38.4 | -49.70 | -7.77 | -55.11 | 495 |
| 56 | VWAP momentum · 1h | momentum | 51.91 | -48.09 | 1128 | 21.4 | -57.20 | -11.46 | -58.60 | 1176 |
| 57 | Bollinger reversion · 1h | reversion | 51.90 | -48.10 | 417 | 36.5 | -39.75 | -4.77 | -45.50 | 431 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.59 | -9.06 | -59.13 | 690 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.09 | -8.92 | -59.48 | 589 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -38.60 | -98.92 | 5307 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.94 | -30.91 | -83.05 | 1398 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.68 | -41.52 | -93.69 | 2386 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.42 | -28.43 | -89.47 | 1855 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.20 | -33.05 | -90.40 | 2204 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.54 | -24.67 | -87.63 | 1910 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.99 | -44.53 | -98.03 | 3366 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.57 | -45.03 | -96.58 | 3360 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.80 | -32.70 | -92.80 | 2076 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -81.53 | -33.49 | -81.55 | 1532 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -53.21 | -99.68 | 6216 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.16 | -34.01 | -92.27 | 2464 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.13 | -33.72 | -94.13 | 3112 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.24 | -99.79 | 6013 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.72 | -40.06 | -92.76 | 2228 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.99 | -18.67 | -50.19 | 652 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.46 | -22.52 | -77.81 | 1626 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.34 | -49.11 | -97.34 | 3192 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -54.09 | -99.02 | 5036 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.78 | -22.39 | -69.03 | 1208 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.12 | -41.57 | -94.20 | 2652 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.37 | -5.80 | -51.27 | 286 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -83.24 | -30.69 | -83.55 | 1654 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -62.99 | -99.72 | 6428 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.39 | -30.25 | -91.39 | 2452 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.30 | -20.10 | -83.63 | 1971 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.17 | -32.20 | -91.38 | 2147 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -46.04 | -98.10 | 3987 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.27 | -41.81 | -89.39 | 2176 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.21 | -27.65 | -67.21 | 786 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -71.40 | -25.03 | -71.56 | 1157 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.17 | -19.07 | -84.59 | 1831 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.87 | -46.10 | -97.89 | 4336 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -96.20 | -99.93 | 8220 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.42 | -5.94 | -52.60 | 298 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-11-29T21:00 | Heikin-Ashi · 1h | sell | SOL-USD | 3.23 | -0.01 | exit signal |
| 2026-11-29T21:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 3.24 | 0.01 | exit signal |
| 2026-11-29T21:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 8.10 | — | entry signal |
| 2026-11-29T20:51 | Ichimoku · 1h | buy | SOL-USD | 18.23 | — | entry |
| 2026-11-29T20:51 | Ichimoku · 1h | buy | DOGE-USD | 18.23 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 04:20:05.000132+00:00 -> 2026-11-30 04:30:05.000132+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
