# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T08:50:05.000128+00:00 · 78904 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.29 (-24.71%)

Closed trades 253, win rate 35.6%, fees £6.93, max drawdown -25.09%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.21 | -0.08 |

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

Today: 6780 decisions in 1359 calls, $0.0947 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T08:50 | 0 / 4 / 1 | cash |  |
| Breezy | 2026-11-30T08:50 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-30T08:50 | 1 / 4 / 0 | ETH-USD 58% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.83 | 16.84 | 0 | — | 15.04 | 5.24 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 5.81 | 1.11 | -9.74 | 33 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 106.40 | 6.40 | 0 | — | 4.92 | 1.61 | -6.60 | 1 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 98.92 | -1.08 | 44 | 27.3 | -3.51 | -0.53 | -16.65 | 44 |
| 8 | Gap and go | momentum | 98.59 | -1.41 | 225 | 31.6 | 0.05 | 0.10 | -7.66 | 214 |
| 9 | Three white soldiers · 1h | momentum | 96.00 | -4.00 | 24 | 12.5 | -2.31 | -1.73 | -6.24 | 25 |
| 10 | Hold SPY | benchmark | 95.98 | -4.02 | 0 | — | -4.97 | -1.16 | -11.71 | 1 |
| 11 | Copy: Hedge-fund gurus (GURU) | copy | 95.38 | -4.62 | 0 | — | -4.63 | -0.84 | -13.24 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.35 | -4.65 | 172 | 32.6 | -2.70 | -2.90 | -4.04 | 51 |
| 13 | Agent (rotation) | meta | 95.25 | -4.75 | 236 | 28.8 | 2.69 | 0.92 | -4.98 | 156 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.51 | -2.59 | -7.38 | 2 |
| 15 | Copy: Insider buying | copy | 94.90 | -5.10 | 64 | 42.2 | 2.84 | 0.69 | -14.79 | 61 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.76 | -9.24 | 0 | — | -10.32 | -2.13 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.27 | -9.73 | 118 | 23.7 | -4.75 | -3.42 | -6.94 | 19 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.47 | -7.41 | -11.13 | 22 |
| 19 | Opening range 30m | breakout | 88.27 | -11.73 | 490 | 33.9 | -7.93 | -2.02 | -15.30 | 553 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.56 | -2.67 | -20.94 | 2 |
| 21 | Daily: Bullish score | daily | 84.17 | -15.83 | 20 | 20.0 | -14.90 | -3.24 | -19.56 | 18 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.42 | -2.71 | -20.49 | 151 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.26 | -5.86 | -17.38 | 79 |
| 25 | Opening range 15m | breakout | 80.01 | -19.99 | 618 | 31.9 | -17.40 | -4.52 | -24.19 | 679 |
| 26 | Parabolic SAR · 1h | trend | 76.75 | -23.25 | 221 | 27.1 | -29.37 | -7.24 | -30.90 | 184 |
| 27 | Max aggression: 5-day momentum | meta | 76.64 | -23.36 | 27 | 37.0 | -51.07 | -2.47 | -67.33 | 21 |
| 28 | Volume breakout · 1h | breakout | 76.22 | -23.78 | 183 | 30.1 | -21.67 | -9.12 | -21.71 | 69 |
| 29 | Connors RSI(2) · 1h | reversion | 75.90 | -24.10 | 252 | 38.9 | -14.44 | -6.53 | -14.82 | 60 |
| 30 | Agent (aggressive) | meta | 75.64 | -24.36 | 115 | 33.0 | -13.06 | -3.66 | -14.14 | 82 |
| 31 | Agent | meta | 75.29 | -24.71 | 253 | 35.6 | -26.22 | -5.86 | -26.92 | 191 |
| 32 | Keltner breakout · 1h | breakout | 73.20 | -26.80 | 147 | 23.8 | -26.00 | -6.39 | -26.82 | 153 |
| 33 | Donchian 55/20 · 1h | breakout | 73.17 | -26.83 | 93 | 12.9 | -28.95 | -7.65 | -29.23 | 78 |
| 34 | Ichimoku · 1h | trend | 72.18 | -27.82 | 121 | 14.9 | -27.62 | -6.96 | -28.95 | 96 |
| 35 | Daily: Momentum burst | daily | 71.73 | -28.27 | 31 | 16.1 | -31.52 | -4.26 | -35.32 | 25 |
| 36 | ADX DI cross · 1h | trend | 71.46 | -28.54 | 274 | 19.7 | -36.29 | -6.71 | -38.16 | 281 |
| 37 | Copy: Cathie Wood (ARKK) | copy | 70.36 | -29.64 | 3 | 0.0 | -22.00 | -2.59 | -33.66 | 1 |
| 38 | Hold BTC | benchmark | 69.01 | -30.98 | 3 | 0.0 | -29.55 | -5.22 | -36.10 | 1 |
| 39 | Supertrend · 1h | trend | 68.50 | -31.50 | 225 | 18.7 | -34.91 | -6.57 | -38.31 | 212 |
| 40 | Stochastic reversion · 1h | reversion | 68.37 | -31.63 | 428 | 40.2 | -29.60 | -2.93 | -42.39 | 424 |
| 41 | Bollinger breakout · 1h | breakout | 67.86 | -32.14 | 220 | 23.2 | -29.44 | -7.64 | -31.73 | 212 |
| 42 | Max aggression: 1-day momentum | meta | 66.12 | -33.88 | 35 | 28.6 | -56.98 | -3.69 | -63.62 | 37 |
| 43 | OBV trend · 1h | momentum | 65.32 | -34.68 | 339 | 19.2 | -37.34 | -9.27 | -37.72 | 213 |
| 44 | MACD zero-line · 1h | trend | 64.98 | -35.02 | 206 | 16.5 | -32.76 | -8.53 | -34.87 | 185 |
| 45 | EMA 20/50 cross · 1h | trend | 63.99 | -36.01 | 134 | 9.0 | -35.98 | -10.10 | -36.56 | 115 |
| 46 | Triple EMA stack · 1h | trend | 63.82 | -36.18 | 179 | 15.1 | -38.51 | -9.45 | -39.69 | 157 |
| 47 | RSI momentum · 1h | momentum | 63.80 | -36.20 | 208 | 15.4 | -38.81 | -8.25 | -40.56 | 187 |
| 48 | MFI reversion · 1h | reversion | 63.44 | -36.56 | 532 | 33.8 | -32.38 | -4.72 | -38.90 | 194 |
| 49 | Donchian 20/10 · 1h | breakout | 63.15 | -36.85 | 188 | 17.0 | -36.67 | -7.86 | -39.58 | 199 |
| 50 | ROC + volume · 1h | momentum | 61.53 | -38.47 | 477 | 26.8 | -36.84 | -6.95 | -38.45 | 343 |
| 51 | Heikin-Ashi · 1h | trend | 61.49 | -38.51 | 579 | 21.8 | -44.80 | -8.47 | -47.60 | 636 |
| 52 | EMA 9/21 cross · 1h | trend | 59.36 | -40.64 | 322 | 12.7 | -42.66 | -9.45 | -45.76 | 310 |
| 53 | MACD cross · 1h | trend | 58.89 | -41.11 | 502 | 20.9 | -49.49 | -9.17 | -53.18 | 501 |
| 54 | Agent (ML meta-label) | meta | 55.46 | -44.54 | 2076 | 25.4 | -20.86 | -2.64 | -25.49 | 299 |
| 55 | CCI reversion · 1h | reversion | 53.60 | -46.40 | 477 | 38.4 | -49.70 | -7.77 | -55.11 | 495 |
| 56 | VWAP momentum · 1h | momentum | 51.94 | -48.06 | 1128 | 21.4 | -57.24 | -11.48 | -58.60 | 1176 |
| 57 | Bollinger reversion · 1h | reversion | 51.91 | -48.09 | 417 | 36.5 | -39.75 | -4.77 | -45.50 | 431 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.48 | -9.03 | -59.13 | 689 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.74 | -8.81 | -59.48 | 588 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -39.38 | -98.94 | 5315 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.01 | -31.14 | -83.05 | 1398 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.73 | -42.10 | -93.73 | 2385 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.50 | -28.62 | -89.55 | 1852 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.25 | -33.21 | -90.43 | 2203 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.53 | -24.67 | -87.56 | 1915 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.01 | -45.13 | -98.04 | 3366 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.58 | -45.34 | -96.58 | 3360 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.84 | -32.67 | -92.84 | 2077 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -81.54 | -33.81 | -81.54 | 1529 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -54.41 | -99.68 | 6226 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.19 | -34.20 | -92.30 | 2462 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.22 | -34.21 | -94.22 | 3119 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -60.33 | -99.79 | 6013 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.74 | -40.37 | -92.78 | 2229 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.21 | -18.86 | -50.14 | 649 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.26 | -22.40 | -77.61 | 1621 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.30 | -49.05 | -97.30 | 3185 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -55.26 | -99.03 | 5046 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.92 | -22.52 | -69.25 | 1210 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.11 | -41.61 | -94.19 | 2650 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.37 | -5.80 | -51.27 | 286 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -83.14 | -30.60 | -83.44 | 1648 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -63.98 | -99.72 | 6431 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.47 | -30.64 | -91.48 | 2457 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.39 | -20.23 | -83.63 | 1974 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.22 | -32.59 | -91.37 | 2150 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.11 | -46.91 | -98.11 | 3991 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.33 | -42.07 | -89.45 | 2180 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.14 | -27.59 | -67.15 | 782 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -71.31 | -25.06 | -71.44 | 1153 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.23 | -19.14 | -84.64 | 1835 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.88 | -46.83 | -97.90 | 4343 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -98.30 | -99.93 | 8207 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.42 | -5.94 | -52.60 | 298 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T08:01 | EMA 20/50 cross · 1h | buy | XRP-USD | 7.69 | — | entry signal |
| 2026-11-30T07:00 | Heikin-Ashi · 1h | sell | SOL-USD | 3.22 | -0.01 | exit signal |
| 2026-11-30T07:00 | Heikin-Ashi · 1h | sell | ETH-USD | 3.21 | -0.03 | exit signal |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 08:50:05.000128+00:00 -> 2026-11-30 09:00:05.000128+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
