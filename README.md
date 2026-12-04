# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-04T17:36:05.000154+00:00 · 84307 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.76 (-23.24%)

Closed trades 288, win rate 37.5%, fees £7.57, max drawdown -26.28%.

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

Today: 25239 decisions in 2781 calls, $0.3221 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-04T17:36 | 2 / 4 / 25 | cash |  |
| Breezy | 2026-12-04T17:36 | 0 / 24 / 7 | cash |  |
| Boozy | 2026-12-04T17:36 | 3 / 22 / 6 | COIN 58% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.33 | 19.32 | 30 | 63.3 | 23.08 | 3.44 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.17 | 17.17 | 0 | — | 15.06 | 5.00 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.62 | 3.62 | 0 | — | 3.36 | 0.99 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 100.46 | 0.46 | 71 | 46.5 | 7.42 | 1.45 | -16.12 | 64 |
| 6 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 7.37 | 2.38 | -4.07 | 207 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 99.97 | -0.03 | 0 | — | 1.62 | 0.48 | -12.24 | 1 |
| 10 | Hold SPY | benchmark | 96.69 | -3.31 | 0 | — | -5.49 | -1.35 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 12 | Agent (rotation) | meta | 95.99 | -4.01 | 289 | 34.6 | 2.54 | 0.87 | -4.98 | 204 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -3.16 | -2.80 | -4.55 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.90 | -7.10 | 0 | — | -9.81 | -2.02 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.68 | -10.32 | 548 | 36.3 | -1.34 | -0.31 | -10.32 | 535 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.14 | -7.38 | -10.76 | 20 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.17 | -16.83 | 24 | 20.8 | -18.17 | -4.34 | -19.03 | 17 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 23 | VWAP reversion · 1h | reversion | 81.47 | -18.53 | 199 | 40.2 | -18.07 | -3.60 | -20.11 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 80.99 | -19.01 | 89 | 19.1 | -15.66 | -5.90 | -15.85 | 62 |
| 25 | Opening range 15m | breakout | 80.14 | -19.86 | 713 | 33.9 | -12.90 | -3.41 | -19.41 | 692 |
| 26 | Agent (aggressive) | meta | 79.34 | -20.66 | 131 | 37.4 | -12.34 | -2.99 | -16.94 | 94 |
| 27 | Max aggression: 5-day momentum ⏸ | meta | 78.03 | -21.97 | 30 | 40.0 | -48.31 | -1.87 | -67.33 | 21 |
| 28 | Agent | meta | 76.76 | -23.24 | 288 | 37.5 | -23.52 | -5.00 | -26.29 | 216 |
| 29 | Parabolic SAR · 1h | trend | 75.78 | -24.22 | 251 | 30.7 | -27.02 | -5.91 | -27.33 | 186 |
| 30 | Max aggression: 1-day momentum ⏸ | meta | 74.24 | -25.76 | 38 | 28.9 | -51.55 | -2.93 | -63.62 | 36 |
| 31 | Keltner breakout · 1h | breakout | 74.16 | -25.84 | 163 | 25.2 | -24.40 | -5.57 | -25.09 | 138 |
| 32 | Connors RSI(2) · 1h | reversion | 74.15 | -25.85 | 268 | 39.2 | -15.93 | -7.19 | -16.17 | 70 |
| 33 | Volume breakout · 1h | breakout | 74.08 | -25.92 | 224 | 34.4 | -17.89 | -7.79 | -20.33 | 62 |
| 34 | Ichimoku · 1h | trend | 73.66 | -26.34 | 129 | 15.5 | -25.37 | -6.25 | -26.29 | 94 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.42 | -26.58 | 3 | 0.0 | -20.98 | -2.39 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 73.19 | -26.81 | 105 | 12.4 | -29.82 | -7.77 | -30.36 | 78 |
| 37 | Daily: Momentum burst | daily | 72.67 | -27.33 | 32 | 18.8 | -30.04 | -3.96 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.71 | -28.29 | 300 | 21.3 | -38.99 | -7.00 | -40.14 | 292 |
| 39 | Supertrend · 1h | trend | 67.68 | -32.32 | 244 | 20.9 | -37.77 | -6.78 | -38.37 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.27 | -34.73 | 236 | 24.6 | -34.34 | -8.82 | -34.83 | 192 |
| 41 | RSI momentum · 1h | momentum | 64.59 | -35.41 | 223 | 16.6 | -40.57 | -8.46 | -41.07 | 183 |
| 42 | OBV trend · 1h | momentum | 64.07 | -35.93 | 368 | 19.6 | -37.53 | -8.85 | -37.65 | 193 |
| 43 | EMA 20/50 cross · 1h | trend | 62.86 | -37.14 | 148 | 9.5 | -35.86 | -9.80 | -36.20 | 113 |
| 44 | MACD zero-line · 1h | trend | 62.41 | -37.59 | 223 | 20.6 | -34.96 | -8.57 | -35.10 | 185 |
| 45 | Donchian 20/10 · 1h | breakout | 62.23 | -37.77 | 208 | 17.8 | -39.20 | -8.16 | -40.16 | 187 |
| 46 | Triple EMA stack · 1h | trend | 61.88 | -38.12 | 196 | 14.3 | -35.99 | -8.35 | -36.36 | 143 |
| 47 | Stochastic reversion · 1h | reversion | 61.53 | -38.47 | 462 | 38.7 | -40.91 | -4.46 | -42.88 | 444 |
| 48 | ROC + volume · 1h ⏸ | momentum | 60.73 | -39.27 | 517 | 27.9 | -35.31 | -6.27 | -36.00 | 309 |
| 49 | Hold BTC | benchmark | 59.96 | -40.04 | 4 | 0.0 | -40.69 | -6.50 | -42.40 | 1 |
| 50 | Heikin-Ashi · 1h | trend | 59.57 | -40.43 | 634 | 23.8 | -44.88 | -8.17 | -45.41 | 605 |
| 51 | EMA 9/21 cross · 1h | trend | 59.36 | -40.64 | 344 | 13.1 | -40.79 | -8.63 | -41.95 | 296 |
| 52 | MFI reversion · 1h | reversion | 55.21 | -44.79 | 603 | 32.2 | -43.93 | -6.10 | -43.93 | 201 |
| 53 | MACD cross · 1h | trend | 54.27 | -45.73 | 551 | 22.1 | -54.93 | -9.87 | -55.03 | 491 |
| 54 | CCI reversion · 1h | reversion | 51.99 | -48.01 | 512 | 39.3 | -49.81 | -7.96 | -52.27 | 505 |
| 55 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.38 | -9.39 | -57.19 | 697 |
| 56 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.69 | -9.77 | -59.00 | 599 |
| 57 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -40.32 | -98.92 | 5346 |
| 58 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.71 | -31.21 | -82.84 | 1362 |
| 59 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.96 | -41.16 | -92.98 | 2321 |
| 60 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.10 | -29.02 | -90.10 | 1863 |
| 61 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.25 | -30.36 | -89.25 | 2191 |
| 62 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.83 | -24.42 | -85.83 | 1822 |
| 63 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -43.83 | -97.87 | 3342 |
| 64 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -42.27 | -95.92 | 3259 |
| 65 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.97 | -32.90 | -92.01 | 2128 |
| 66 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.16 | -27.51 | -78.16 | 1493 |
| 67 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -58.48 | -99.73 | 6248 |
| 68 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.16 | -32.27 | -92.16 | 2453 |
| 69 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.37 | -33.78 | -93.40 | 3007 |
| 70 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.40 | -99.78 | 5966 |
| 71 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.30 | -37.13 | -92.30 | 2162 |
| 72 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.07 | -18.35 | -49.07 | 651 |
| 73 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.08 | -21.46 | -78.10 | 1626 |
| 74 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.55 | -11.95 | -60.27 | 1149 |
| 75 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.98 | -47.78 | -96.98 | 3143 |
| 76 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -24.62 | -2.73 | -25.54 | 251 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -60.48 | -99.17 | 5082 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.72 | -21.73 | -68.72 | 1183 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.79 | -38.97 | -93.79 | 2651 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.91 | -5.06 | -42.13 | 445 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.39 | -5.73 | -49.03 | 285 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.50 | -28.00 | -81.50 | 1599 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -68.63 | -99.75 | 6402 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.53 | -32.35 | -92.59 | 2511 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.50 | -20.40 | -85.61 | 2038 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.50 | -32.83 | -92.50 | 2152 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -49.46 | -98.32 | 4033 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.95 | -43.18 | -89.95 | 2204 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.97 | -27.47 | -65.97 | 762 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.20 | -22.36 | -69.21 | 1125 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.41 | -20.41 | -86.42 | 1835 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -51.57 | -98.26 | 4387 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.32 | -99.92 | 8111 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -47.82 | -6.69 | -53.77 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-04T17:30 | MFI reversion · 1h | buy | TSLA | 4.34 | — | entry signal |
| 2026-12-04T17:30 | MFI reversion · 1h | buy | TQQQ | 6.14 | — | entry signal |
| 2026-12-04T17:30 | MFI reversion · 1h | buy | QQQ | 6.14 | — | entry signal |
| 2026-12-04T17:30 | MFI reversion · 1h | buy | NVDA | 6.14 | — | entry signal |
| 2026-12-04T17:30 | MFI reversion · 1h | sell | SQQQ | 5.43 | 0.11 | rebalance down |
| 2026-12-04T17:30 | MFI reversion · 1h | sell | DOGE-USD | 4.99 | -0.10 | rebalance down |
| 2026-12-04T17:30 | MFI reversion · 1h | sell | COIN | 4.90 | -0.02 | rebalance down |
| 2026-12-04T17:30 | MFI reversion · 1h | sell | BITX | 7.43 | -0.38 | rebalance down |
| 2026-12-04T17:30 | CCI reversion · 1h | buy | AMD | 5.81 | — | entry signal |
| 2026-12-04T17:30 | CCI reversion · 1h | sell | XRP-USD | 2.72 | -0.11 | rebalance down |
| 2026-12-04T17:30 | CCI reversion · 1h | sell | META | 3.09 | 0.02 | rebalance down |
| 2026-12-04T17:30 | Stochastic reversion · 1h | buy | QQQ | 3.24 | — | entry signal |
| 2026-12-04T17:30 | Stochastic reversion · 1h | buy | NVDA | 3.24 | — | entry signal |
| 2026-12-04T17:30 | Stochastic reversion · 1h | buy | ETHU | 3.24 | — | entry signal |
| 2026-12-04T17:30 | Stochastic reversion · 1h | buy | AMD | 3.24 | — | entry signal |
| 2026-12-04T17:30 | Stochastic reversion · 1h | sell | META | 3.08 | 0.00 | rebalance down |
| 2026-12-04T17:30 | Stochastic reversion · 1h | sell | ETH-USD | 3.76 | -0.04 | rebalance down |
| 2026-12-04T17:30 | Stochastic reversion · 1h | sell | BTC-USD | 3.66 | -0.09 | rebalance down |
| 2026-12-04T17:30 | MACD cross · 1h | buy | AAPL | 13.56 | — | entry signal |
| 2026-12-04T17:30 | Triple EMA stack · 1h | buy | PLTR | 5.15 | — | rebalance up |
| 2026-12-04T17:30 | Triple EMA stack · 1h | buy | IWM | 5.18 | — | rebalance up |
| 2026-12-04T17:30 | Triple EMA stack · 1h | sell | TSLA | 12.32 | 0.16 | exit signal |
| 2026-12-04T17:30 | Triple EMA stack · 1h | sell | QQQ | 12.38 | -0.02 | exit signal |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | buy | TNA | 8.01 | — | rebalance up |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | buy | PLTR | 7.98 | — | rebalance up |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | buy | LABU | 7.64 | — | rebalance up |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | buy | IWM | 8.33 | — | rebalance up |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | buy | AMD | 8.01 | — | rebalance up |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | sell | TSLA | 3.50 | 0.19 | exit signal |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | sell | TQQQ | 5.92 | -0.04 | exit signal |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | sell | TECL | 3.24 | -0.03 | exit signal |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | sell | SOXL | 6.00 | -0.07 | exit signal |
| 2026-12-04T17:30 | EMA 9/21 cross · 1h | sell | QQQ | 5.03 | 0.02 | exit signal |
| 2026-12-04T17:25 | MFI reversion · 1h | buy | GOOGL | 2.77 | — | rebalance up |
| 2026-12-04T17:25 | MFI reversion · 1h | sell | COIN | 2.77 | -0.01 | rebalance down |
| 2026-12-04T17:20 | MFI reversion · 1h | buy | GOOGL | 5.15 | — | entry |
| 2026-12-04T17:10 | MFI reversion · 1h | buy | COIN | 8.54 | — | rebalance up |
| 2026-12-04T17:10 | MFI reversion · 1h | sell | MSTR | 13.70 | -0.28 | stop-loss |
| 2026-12-04T17:00 | MACD cross · 1h | sell | DOGE-USD | 13.61 | -0.26 | exit signal |
| 2026-12-04T16:56 | Agent (rotation) | sell | SQQQ | 7.79 | -0.17 | selected signal exited |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-06 17:36:05.000154+00:00 -> 2026-12-04 17:46:05.000154+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-06 17:36:05.000154+00:00 -> 2026-12-04 17:46:05.000154+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
