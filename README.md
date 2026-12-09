# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T13:00:05.000141+00:00 · 90223 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.10 (-24.90%)

Closed trades 306, win rate 37.6%, fees £7.92, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-09 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-08)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 21.83 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.4, META 6.1, SQQQ 5.5, LABU 4.8, AAPL 4.6, AMZN 4.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 10230 decisions in 2046 calls, $0.1428 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T13:00 | 2 / 2 / 1 | cash |  |
| Breezy | 2026-12-09T13:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-09T13:00 | 3 / 2 / 0 | ETH-USD 72% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.54 | +2.90% | 12 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Stochastic reversion | AMZN | 2.10 | +1.05% | 11 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |
| Stochastic reversion | LABU | 2.04 | +10.53% | 12 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 19.45 | 2.95 | -8.32 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.26 | 16.26 | 0 | — | 14.10 | 4.31 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.05 | 0.52 | -9.11 | 24 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.32 | 5.32 | 0 | — | 5.18 | 1.14 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.63 | 2.51 | -4.07 | 202 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.03 | -2.97 | 0 | — | -2.81 | -0.46 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.64 | -3.36 | 75 | 49.3 | 4.47 | 0.89 | -13.09 | 69 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 11 | Hold SPY | benchmark | 95.69 | -4.31 | 0 | — | -6.72 | -1.59 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.45 | -4.28 | -6.66 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.72 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -4.78 | -5.15 | -5.28 | 44 |
| 15 | Agent (rotation) | meta | 92.19 | -7.81 | 309 | 34.6 | -1.48 | -0.31 | -7.23 | 220 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.88 | -8.12 | 0 | — | -10.50 | -2.15 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.46 | -11.54 | 562 | 35.9 | -0.72 | 0.10 | -10.11 | 499 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 19 | Trend pullback · 1h | trend | 87.31 | -12.69 | 128 | 22.7 | -4.01 | -3.16 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.41 | -4.28 | -19.05 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.17 | -17.83 | 93 | 21.5 | -14.22 | -5.07 | -15.85 | 59 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.83 | -3.84 | -17.79 | 17 |
| 24 | Agent (aggressive) | meta | 78.65 | -21.35 | 142 | 38.0 | -9.01 | -2.33 | -12.95 | 92 |
| 25 | Opening range 15m | breakout | 78.03 | -21.97 | 739 | 33.4 | -13.54 | -3.33 | -17.29 | 667 |
| 26 | Max aggression: 5-day momentum | meta | 76.01 | -23.99 | 30 | 40.0 | -52.25 | -2.15 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.38 | -24.62 | 209 | 39.7 | -23.44 | -4.26 | -25.38 | 147 |
| 28 | Agent | meta | 75.10 | -24.90 | 306 | 37.6 | -22.03 | -4.70 | -23.50 | 213 |
| 29 | Volume breakout · 1h | breakout | 74.27 | -25.73 | 229 | 34.5 | -18.23 | -8.02 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 73.41 | -26.59 | 264 | 29.5 | -26.67 | -5.48 | -28.39 | 200 |
| 31 | Connors RSI(2) · 1h | reversion | 71.98 | -28.02 | 274 | 39.4 | -17.70 | -7.40 | -17.95 | 71 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 71.97 | -28.03 | 3 | 0.0 | -19.65 | -2.12 | -30.17 | 1 |
| 33 | ADX DI cross · 1h | trend | 71.25 | -28.75 | 312 | 21.8 | -36.61 | -6.24 | -37.74 | 287 |
| 34 | Keltner breakout · 1h | breakout | 71.06 | -28.94 | 170 | 25.3 | -28.64 | -6.51 | -28.80 | 144 |
| 35 | Ichimoku · 1h | trend | 70.84 | -29.16 | 134 | 15.7 | -26.30 | -6.53 | -26.31 | 103 |
| 36 | Donchian 55/20 · 1h | breakout | 70.25 | -29.75 | 112 | 13.4 | -32.22 | -7.80 | -32.80 | 82 |
| 37 | Max aggression: 1-day momentum | meta | 69.78 | -30.22 | 40 | 27.5 | -55.93 | -3.36 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.06 | -32.94 | 35 | 17.1 | -34.14 | -4.58 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.22 | -33.78 | 254 | 21.7 | -36.97 | -6.31 | -37.80 | 211 |
| 40 | Bollinger breakout · 1h | breakout | 65.42 | -34.58 | 246 | 25.6 | -32.47 | -7.98 | -33.58 | 195 |
| 41 | MACD zero-line · 1h | trend | 63.29 | -36.71 | 230 | 22.2 | -31.38 | -7.29 | -33.25 | 191 |
| 42 | RSI momentum · 1h | momentum | 62.90 | -37.10 | 232 | 17.7 | -39.05 | -7.79 | -39.53 | 190 |
| 43 | Hold BTC | benchmark | 62.84 | -37.16 | 6 | 0.0 | -39.83 | -4.48 | -51.56 | 1 |
| 44 | Donchian 20/10 · 1h | breakout | 62.27 | -37.73 | 217 | 19.8 | -36.09 | -7.04 | -37.10 | 186 |
| 45 | EMA 20/50 cross · 1h | trend | 61.55 | -38.45 | 160 | 8.8 | -35.00 | -9.65 | -36.13 | 119 |
| 46 | OBV trend · 1h | momentum | 60.38 | -39.62 | 396 | 19.4 | -40.31 | -9.24 | -41.17 | 207 |
| 47 | Heikin-Ashi · 1h | trend | 60.36 | -39.64 | 660 | 24.5 | -43.57 | -7.53 | -45.47 | 609 |
| 48 | Stochastic reversion · 1h | reversion | 60.02 | -39.98 | 501 | 36.9 | -41.34 | -4.46 | -42.82 | 431 |
| 49 | ROC + volume · 1h | momentum | 59.81 | -40.19 | 530 | 27.7 | -35.88 | -6.36 | -36.52 | 309 |
| 50 | Triple EMA stack · 1h | trend | 59.49 | -40.51 | 207 | 14.5 | -39.29 | -9.27 | -39.99 | 151 |
| 51 | EMA 9/21 cross · 1h | trend | 57.85 | -42.16 | 357 | 14.0 | -39.78 | -7.96 | -41.04 | 294 |
| 52 | MACD cross · 1h | trend | 53.91 | -46.09 | 572 | 22.2 | -52.22 | -8.44 | -56.11 | 502 |
| 53 | MFI reversion · 1h | reversion | 53.22 | -46.78 | 641 | 32.1 | -40.35 | -5.62 | -45.33 | 187 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.84 | -9.21 | -58.73 | 687 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.80 | -9.47 | -58.89 | 584 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.97 | -36.90 | -98.99 | 5343 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.64 | -28.42 | -83.13 | 1375 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.02 | -39.51 | -93.15 | 2329 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.51 | -25.72 | -90.86 | 1854 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.21 | -29.35 | -89.49 | 2185 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.98 | -24.75 | -86.11 | 1821 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.82 | -42.16 | -97.87 | 3335 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.86 | -40.87 | -95.95 | 3240 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.32 | -33.04 | -92.39 | 2159 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.95 | -28.48 | -79.02 | 1500 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -53.45 | -99.73 | 6210 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.34 | -31.75 | -92.54 | 2446 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.74 | -35.02 | -93.74 | 2992 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.20 | -99.78 | 5902 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.31 | -37.34 | -92.36 | 2147 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.55 | -18.08 | -50.17 | 653 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.32 | -22.55 | -80.87 | 1730 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.92 | -11.56 | -60.68 | 1151 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.71 | -47.11 | -96.75 | 3084 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.77 | -4.07 | -37.27 | 193 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.77 | -7.74 | -51.60 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -52.19 | -99.19 | 5066 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.43 | -20.98 | -69.97 | 1198 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.70 | -37.65 | -93.86 | 2626 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.09 | -4.83 | -47.73 | 262 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.73 | -5.10 | -44.60 | 444 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.05 | -28.44 | -82.43 | 1592 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -58.29 | -99.75 | 6389 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.50 | -28.71 | -92.57 | 2472 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.61 | -20.56 | -85.72 | 2034 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.77 | -27.40 | -91.85 | 2121 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -46.68 | -98.33 | 3982 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.94 | -40.74 | -90.25 | 2188 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.33 | -27.39 | -66.68 | 766 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.38 | -18.78 | -67.94 | 1097 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.48 | -16.60 | -86.21 | 1814 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.20 | -46.32 | -98.21 | 4373 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -87.79 | -99.91 | 8035 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.88 | -5.71 | -48.15 | 289 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T13:00 | MFI reversion · 1h | sell | SOL-USD | 6.07 | 0.13 | exit signal |
| 2026-12-09T13:00 | Stochastic reversion · 1h | sell | DOGE-USD | 3.77 | 0.09 | exit signal |
| 2026-12-09T13:00 | Squeeze breakout · 1h | buy | XRP-USD | 20.57 | — | entry signal |
| 2026-12-09T13:00 | Squeeze breakout · 1h | buy | SOL-USD | 20.57 | — | entry signal |
| 2026-12-09T13:00 | Keltner breakout · 1h | buy | SOL-USD | 6.75 | — | entry signal |
| 2026-12-09T13:00 | Keltner breakout · 1h | buy | ETH-USD | 14.23 | — | entry signal |
| 2026-12-09T13:00 | Keltner breakout · 1h | buy | BTC-USD | 14.23 | — | entry signal |
| 2026-12-09T13:00 | Bollinger breakout · 1h | buy | ETH-USD | 1.33 | — | entry signal |
| 2026-12-09T13:00 | Bollinger breakout · 1h | buy | DOGE-USD | 7.27 | — | entry signal |
| 2026-12-09T13:00 | Bollinger breakout · 1h | sell | BTC-USD | 6.01 | 0.09 | rebalance down |
| 2026-12-09T13:00 | Donchian 55/20 · 1h | buy | BTC-USD | 17.57 | — | entry signal |
| 2026-12-09T13:00 | Donchian 20/10 · 1h | buy | ETH-USD | 1.59 | — | entry signal |
| 2026-12-09T13:00 | Donchian 20/10 · 1h | buy | DOGE-USD | 6.92 | — | entry signal |
| 2026-12-09T13:00 | Donchian 20/10 · 1h | sell | BTC-USD | 5.77 | 0.11 | rebalance down |
| 2026-12-09T13:00 | OBV trend · 1h | buy | SOL-USD | 5.79 | — | entry signal |
| 2026-12-09T13:00 | ROC + volume · 1h | buy | DOGE-USD | 3.21 | — | entry signal |
| 2026-12-09T13:00 | ROC + volume · 1h | buy | BTC-USD | 6.65 | — | entry signal |
| 2026-12-09T13:00 | ROC + volume · 1h | sell | SOL-USD | 3.47 | 0.05 | rebalance down |
| 2026-12-09T13:00 | Ichimoku · 1h | buy | ETH-USD | 5.74 | — | entry signal |
| 2026-12-09T13:00 | Ichimoku · 1h | buy | DOGE-USD | 11.81 | — | entry signal |
| 2026-12-09T13:00 | MACD zero-line · 1h | buy | DOGE-USD | 3.79 | — | entry signal |
| 2026-12-09T13:00 | MACD zero-line · 1h | sell | SOL-USD | 3.79 | 0.05 | rebalance down |
| 2026-12-09T13:00 | Triple EMA stack · 1h | buy | SOL-USD | 3.72 | — | entry signal |
| 2026-12-09T13:00 | Triple EMA stack · 1h | sell | BTC-USD | 3.72 | 0.15 | rebalance down |
| 2026-12-09T13:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 3.68 | — | entry signal |
| 2026-12-09T10:00 | Parabolic SAR · 1h | buy | XRP-USD | 4.92 | — | entry signal |
| 2026-12-09T09:00 | Stochastic reversion · 1h | sell | ETH-USD | 3.49 | 0.06 | exit signal |
| 2026-12-09T09:00 | Bollinger breakout · 1h | buy | BTC-USD | 13.05 | — | entry signal |
| 2026-12-09T09:00 | ROC + volume · 1h | buy | SOL-USD | 9.95 | — | entry signal |
| 2026-12-09T09:00 | MACD zero-line · 1h | buy | XRP-USD | 2.95 | — | entry signal |
| 2026-12-09T09:00 | MACD zero-line · 1h | buy | SOL-USD | 12.62 | — | entry signal |
| 2026-12-09T08:00 | Donchian 20/10 · 1h | buy | BTC-USD | 12.43 | — | entry signal |
| 2026-12-09T08:00 | OBV trend · 1h | buy | XRP-USD | 12.01 | — | entry signal |
| 2026-12-09T08:00 | OBV trend · 1h | sell | BTC-USD | 3.33 | 0.05 | rebalance down |
| 2026-12-09T08:00 | Parabolic SAR · 1h | buy | ETH-USD | 12.12 | — | entry signal |
| 2026-12-09T08:00 | Parabolic SAR · 1h | buy | DOGE-USD | 12.12 | — | entry signal |
| 2026-12-09T08:00 | Parabolic SAR · 1h | sell | BTC-USD | 6.41 | 0.08 | rebalance down |
| 2026-12-09T08:00 | Supertrend · 1h | buy | BTC-USD | 8.12 | — | entry signal |
| 2026-12-09T08:00 | MACD cross · 1h | buy | ETH-USD | 2.41 | — | entry signal |
| 2026-12-09T06:00 | Heikin-Ashi · 1h | buy | BTC-USD | 2.29 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 13:00:05.000141+00:00 -> 2026-12-09 13:10:05.000141+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
