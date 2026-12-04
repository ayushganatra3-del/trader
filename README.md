# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T14:05:05.000157+00:00 · 84136 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.65 (-23.35%)

Closed trades 285, win rate 36.8%, fees £7.53, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-04 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-03)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.46 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, LABU 5.5, PLTR 5.0, AMZN 4.5, IWM 4.0, AMD 3.6

### AI bees (Jev: typesafe/jev-1.13)

Today: 11340 decisions in 2268 calls, $0.1588 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T14:05 | 2 / 2 / 1 | cash |  |
| Breezy | 2026-12-04T14:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-04T14:05 | 2 / 3 / 0 | ETH-USD 52% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | TNA | 3.62 | +9.11% | 13 |
| CCI reversion | IWM | 3.57 | +2.06% | 12 |
| Stochastic reversion | LABU | 3.50 | +15.73% | 8 |
| Stochastic reversion | TNA | 3.49 | +11.81% | 12 |
| Williams %R | IWM | 3.33 | +1.90% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.97 | 20.97 | 30 | 63.3 | 24.68 | 3.64 | -7.40 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.48 | 16.48 | 0 | — | 13.92 | 4.64 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.52 | 7.52 | 44 | 43.2 | 2.19 | 0.54 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.68 | 4.68 | 71 | 46.5 | 11.47 | 2.18 | -16.12 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.80 | 3.80 | 0 | — | 3.13 | 0.93 | -6.60 | 0 |
| 6 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 7.11 | 2.32 | -4.07 | 206 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.38 | 0.38 | 0 | — | 1.47 | 0.44 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 98.25 | -1.75 | 288 | 34.7 | 5.80 | 1.90 | -4.98 | 203 |
| 11 | Hold SPY | benchmark | 98.23 | -1.77 | 0 | — | -4.37 | -1.04 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 96.95 | -3.05 | 48 | 27.1 | -4.53 | -0.47 | -20.12 | 43 |
| 13 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.77 | -1.22 | -6.05 | 26 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.20 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.04 | 190 | 33.2 | -3.17 | -2.79 | -4.55 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.54 | -5.46 | 0 | — | -8.58 | -1.74 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 93.16 | -6.84 | 29 | 41.4 | -37.55 | -1.22 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 90.16 | -9.84 | 547 | 36.4 | -0.81 | -0.15 | -10.32 | 534 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.31 | -10.76 | 20 |
| 20 | Trend pullback · 1h | trend | 88.50 | -11.50 | 126 | 23.0 | -4.32 | -3.37 | -6.20 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.22 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.99 | -16.01 | 22 | 18.2 | -17.57 | -4.15 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -0.99 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.39 | -17.61 | 199 | 40.2 | -17.23 | -3.37 | -20.11 | 150 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.15 | -5.61 | -16.19 | 63 |
| 26 | Parabolic SAR · 1h | trend | 80.26 | -19.74 | 242 | 31.4 | -22.52 | -5.26 | -25.89 | 181 |
| 27 | Opening range 15m | breakout | 80.24 | -19.76 | 713 | 33.9 | -12.82 | -3.36 | -19.41 | 691 |
| 28 | Max aggression: 1-day momentum | meta | 79.99 | -20.00 | 37 | 29.7 | -47.18 | -2.53 | -63.62 | 35 |
| 29 | Agent (aggressive) | meta | 79.13 | -20.87 | 130 | 36.9 | -12.86 | -3.11 | -17.16 | 95 |
| 30 | Volume breakout · 1h | breakout | 78.09 | -21.91 | 220 | 35.0 | -17.97 | -7.76 | -20.33 | 61 |
| 31 | Agent | meta | 76.65 | -23.35 | 285 | 36.8 | -24.19 | -5.14 | -26.65 | 219 |
| 32 | Keltner breakout · 1h | breakout | 76.50 | -23.50 | 158 | 24.1 | -20.61 | -5.00 | -23.53 | 139 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.16 | -23.84 | 3 | 0.0 | -18.37 | -2.03 | -33.66 | 1 |
| 34 | Daily: Momentum burst | daily | 74.89 | -25.11 | 32 | 18.8 | -28.23 | -3.65 | -35.32 | 27 |
| 35 | Donchian 55/20 · 1h | breakout | 74.80 | -25.20 | 101 | 11.9 | -27.29 | -7.20 | -28.58 | 78 |
| 36 | ADX DI cross · 1h | trend | 74.69 | -25.31 | 293 | 21.2 | -36.95 | -6.58 | -40.29 | 291 |
| 37 | Connors RSI(2) · 1h | reversion | 74.60 | -25.40 | 266 | 39.5 | -15.60 | -6.96 | -15.84 | 68 |
| 38 | Ichimoku · 1h | trend | 74.03 | -25.97 | 128 | 15.6 | -25.14 | -6.13 | -26.29 | 94 |
| 39 | Supertrend · 1h | trend | 70.05 | -29.95 | 235 | 19.1 | -35.03 | -6.28 | -38.37 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 67.70 | -32.30 | 232 | 24.1 | -31.47 | -8.22 | -32.69 | 191 |
| 41 | OBV trend · 1h | momentum | 67.53 | -32.47 | 356 | 19.1 | -33.77 | -8.44 | -35.51 | 192 |
| 42 | RSI momentum · 1h | momentum | 66.81 | -33.19 | 214 | 15.4 | -37.89 | -7.88 | -39.50 | 183 |
| 43 | ROC + volume · 1h | momentum | 65.03 | -34.97 | 510 | 27.8 | -31.40 | -5.56 | -35.40 | 312 |
| 44 | Triple EMA stack · 1h | trend | 64.99 | -35.01 | 188 | 14.4 | -33.18 | -7.83 | -34.84 | 144 |
| 45 | Donchian 20/10 · 1h | breakout | 64.91 | -35.09 | 201 | 17.4 | -35.61 | -7.59 | -40.16 | 186 |
| 46 | EMA 20/50 cross · 1h | trend | 64.76 | -35.24 | 145 | 9.7 | -33.81 | -9.28 | -34.83 | 114 |
| 47 | Stochastic reversion · 1h | reversion | 63.66 | -36.34 | 459 | 39.0 | -38.65 | -4.13 | -42.88 | 434 |
| 48 | MACD zero-line · 1h | trend | 62.82 | -37.18 | 222 | 20.7 | -33.40 | -8.08 | -34.19 | 185 |
| 49 | Hold BTC | benchmark | 61.99 | -38.01 | 4 | 0.0 | -38.86 | -6.24 | -42.40 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 61.54 | -38.46 | 335 | 12.5 | -38.47 | -8.16 | -41.95 | 296 |
| 51 | Heikin-Ashi · 1h | trend | 59.77 | -40.23 | 633 | 23.9 | -44.73 | -8.05 | -45.23 | 604 |
| 52 | MFI reversion · 1h | reversion | 56.89 | -43.11 | 599 | 32.2 | -43.03 | -5.81 | -43.29 | 197 |
| 53 | MACD cross · 1h | trend | 55.21 | -44.79 | 548 | 22.3 | -52.38 | -9.65 | -52.48 | 490 |
| 54 | CCI reversion · 1h | reversion | 53.52 | -46.48 | 509 | 39.3 | -48.58 | -7.61 | -52.27 | 502 |
| 55 | VWAP momentum · 1h | momentum | 51.91 | -48.09 | 1227 | 23.1 | -57.40 | -11.45 | -58.50 | 1147 |
| 56 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.90 | -8.97 | -57.10 | 696 |
| 57 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.25 | -9.37 | -57.95 | 590 |
| 58 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -39.84 | -98.91 | 5331 |
| 59 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.36 | -30.05 | -82.55 | 1360 |
| 60 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.98 | -40.00 | -93.01 | 2323 |
| 61 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.98 | -28.57 | -90.15 | 1865 |
| 62 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.09 | -29.78 | -89.19 | 2190 |
| 63 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.71 | -23.59 | -85.71 | 1814 |
| 64 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.85 | -42.89 | -97.86 | 3331 |
| 65 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.97 | -41.30 | -95.98 | 3268 |
| 66 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.99 | -32.04 | -92.00 | 2131 |
| 67 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.98 | -26.73 | -78.27 | 1487 |
| 68 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -55.45 | -99.73 | 6211 |
| 69 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.09 | -32.12 | -92.14 | 2444 |
| 70 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.46 | -32.88 | -93.46 | 3009 |
| 71 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -61.17 | -99.78 | 5942 |
| 72 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.34 | -36.42 | -92.34 | 2164 |
| 73 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.89 | -18.06 | -48.89 | 649 |
| 74 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -77.63 | -21.49 | -77.63 | 1616 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.96 | -46.10 | -96.97 | 3140 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -25.13 | -3.04 | -25.48 | 244 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -57.56 | -99.15 | 5056 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.67 | -21.86 | -68.67 | 1184 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.84 | -38.48 | -93.84 | 2643 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.63 | -4.60 | -42.10 | 438 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.77 | -5.34 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.55 | -27.80 | -81.55 | 1602 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -64.42 | -99.75 | 6364 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.38 | -31.76 | -92.40 | 2491 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.23 | -19.81 | -85.60 | 2012 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.28 | -32.00 | -92.37 | 2141 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.28 | -46.87 | -98.29 | 4001 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.79 | -42.13 | -89.79 | 2185 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.98 | -27.03 | -65.98 | 757 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.99 | -21.72 | -69.15 | 1124 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.86 | -20.05 | -86.04 | 1813 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.21 | -48.82 | -98.22 | 4346 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -89.68 | -99.92 | 8087 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.48 | -6.39 | -53.84 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T14:00 | VWAP momentum · 1h | sell | DOGE-USD | 3.69 | -0.03 | exit signal |
| 2026-12-04T14:00 | MACD cross · 1h | buy | XRP-USD | 7.87 | — | entry signal |
| 2026-12-04T13:01 | VWAP reversion · 1h | sell | ETH-USD | 20.76 | 0.21 | exit signal |
| 2026-12-04T13:01 | VWAP momentum · 1h | buy | ETH-USD | 2.03 | — | entry signal |
| 2026-12-04T13:01 | VWAP momentum · 1h | buy | DOGE-USD | 3.71 | — | entry signal |
| 2026-12-04T13:01 | VWAP momentum · 1h | buy | BTC-USD | 3.71 | — | entry signal |
| 2026-12-04T13:01 | Heikin-Ashi · 1h | buy | ETH-USD | 14.94 | — | entry signal |
| 2026-12-04T13:01 | ADX DI cross · 1h | buy | ETH-USD | 8.89 | — | entry signal |
| 2026-12-04T13:01 | MACD cross · 1h | buy | ETH-USD | 9.20 | — | entry signal |
| 2026-12-04T13:01 | MACD cross · 1h | buy | DOGE-USD | 9.20 | — | entry signal |
| 2026-12-04T12:00 | Stochastic reversion · 1h | buy | XRP-USD | 5.29 | — | entry signal |
| 2026-12-04T11:00 | CCI reversion · 1h | buy | ETH-USD | 8.88 | — | entry signal |
| 2026-12-04T11:00 | CCI reversion · 1h | buy | DOGE-USD | 8.88 | — | entry signal |
| 2026-12-04T11:00 | CCI reversion · 1h | sell | BTC-USD | 4.59 | -0.02 | rebalance down |
| 2026-12-04T11:00 | Stochastic reversion · 1h | buy | SOL-USD | 5.78 | — | entry signal |
| 2026-12-04T11:00 | Stochastic reversion · 1h | buy | DOGE-USD | 5.78 | — | entry signal |
| 2026-12-04T11:00 | VWAP reversion · 1h | buy | XRP-USD | 20.53 | — | entry signal |
| 2026-12-04T10:41 | MFI reversion · 1h | buy | DOGE-USD | 11.36 | — | entry |
| 2026-12-04T10:41 | VWAP reversion · 1h | sell | BTC-USD | 20.42 | -0.21 | target is flat |
| 2026-12-04T10:35 | MFI reversion · 1h | sell | SOL-USD | 7.08 | -0.11 | target is flat |
| 2026-12-04T10:35 | MFI reversion · 1h | sell | ETH-USD | 7.03 | -0.16 | target is flat |
| 2026-12-04T10:35 | MFI reversion · 1h | sell | DOGE-USD | 7.10 | -0.10 | target is flat |
| 2026-12-04T10:35 | VWAP reversion · 1h | buy | BTC-USD | 20.62 | — | entry |
| 2026-12-04T09:00 | Stochastic reversion · 1h | buy | BTC-USD | 7.05 | — | entry signal |
| 2026-12-04T09:00 | MACD cross · 1h | sell | SOL-USD | 11.01 | -0.23 | exit signal |
| 2026-12-04T08:20 | CCI reversion · 1h | buy | BTC-USD | 2.79 | — | rebalance up |
| 2026-12-04T08:20 | CCI reversion · 1h | sell | XRP-USD | 12.86 | -0.66 | stop-loss |
| 2026-12-04T08:00 | MACD cross · 1h | buy | SOL-USD | 4.19 | — | rebalance up |
| 2026-12-04T08:00 | MACD cross · 1h | sell | XRP-USD | 7.76 | -0.18 | exit signal |
| 2026-12-04T07:55 | MFI reversion · 1h | sell | BTC-USD | 6.82 | -0.37 | stop-loss |
| 2026-12-04T07:55 | Stochastic reversion · 1h | sell | BTC-USD | 7.68 | -0.34 | stop-loss |
| 2026-12-04T07:15 | MACD cross · 1h | sell | BTC-USD | 6.78 | -0.26 | stop-loss |
| 2026-12-04T07:00 | Agent (ML meta-label) | sell | BTC-USD | 12.48 | -0.24 | selected signal exited |
| 2026-12-04T07:00 | CCI reversion · 1h | buy | BTC-USD | 10.72 | — | entry signal |
| 2026-12-04T07:00 | Stochastic reversion · 1h | buy | ETH-USD | 7.07 | — | entry signal |
| 2026-12-04T07:00 | VWAP reversion · 1h | buy | ETH-USD | 20.54 | — | entry signal |
| 2026-12-04T07:00 | MACD cross · 1h | buy | XRP-USD | 7.94 | — | entry signal |
| 2026-12-04T06:55 | Agent (ML meta-label) | buy | BTC-USD | 4.34 | — | rebalance up |
| 2026-12-04T06:45 | Agent (ML meta-label) | buy | BTC-USD | 8.38 | — | entry |
| 2026-12-04T06:00 | Stochastic reversion · 1h | sell | XRP-USD | 7.68 | -0.25 | stop-loss |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 14:05:05.000157+00:00 -> 2026-12-04 14:15:05.000157+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 14:05:05.000157+00:00 -> 2026-12-04 14:15:05.000157+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
