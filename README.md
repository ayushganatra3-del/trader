# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T11:30:05.000132+00:00 · 88919 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.53 (-24.47%)

Closed trades 300, win rate 37.3%, fees £7.81, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-08 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-07)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 32.44 · VIX 23.26 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.7, META 5.3, LABU 4.9, PLTR 4.2, AAPL 3.5, TSLA 2.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 0 decisions in 0 calls, $0.0000 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-07T04:56 | 1 / 3 / 1 | cash | HTTP 402: Insufficient credits. Add more using https://openrouter.ai/settings/credits |
| Breezy | 2026-12-07T04:56 | 0 / 5 / 0 | cash | HTTP 402: Insufficient credits. Add more using https://openrouter.ai/settings/credits |
| Boozy | 2026-12-07T04:56 | 2 / 3 / 0 | ETH-USD 69% | HTTP 402: Insufficient credits. Add more using https://openrouter.ai/settings/credits |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.37 | +1.83% | 10 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Z-score reversion | TSLA | 2.32 | +2.38% | 6 |
| Bollinger reversion | TSLA | 2.22 | +2.46% | 9 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 23.60 | 3.50 | -7.99 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.33 | 16.33 | 0 | — | 14.05 | 4.59 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.55 | 0.61 | -9.11 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.17 | 4.17 | 0 | — | 4.64 | 1.31 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.00 | 0.00 | 257 | 31.9 | 8.11 | 2.65 | -4.07 | 198 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.21 | -2.79 | 0 | — | -1.49 | -0.17 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.19 | -5.59 | 24 |
| 10 | Copy: Insider buying | copy | 96.07 | -3.93 | 75 | 49.3 | 3.58 | 0.75 | -13.09 | 69 |
| 11 | Hold SPY | benchmark | 95.45 | -4.55 | 0 | — | -6.96 | -1.73 | -11.46 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.37 | -4.63 | 50 | 26.0 | -6.47 | -0.77 | -20.12 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.39 | -4.52 | -6.77 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.03 | -5.97 | 196 | 33.2 | -5.49 | -5.20 | -6.08 | 47 |
| 15 | Agent (rotation) | meta | 92.48 | -7.52 | 307 | 34.9 | -0.69 | -0.09 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.03 | -8.97 | 0 | — | -11.82 | -2.45 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 88.93 | -11.07 | 560 | 36.1 | -0.50 | -0.06 | -10.11 | 515 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.14 | -7.93 | -11.96 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.19 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.27 | -4.51 | -19.35 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.40 | -16.60 | 91 | 20.9 | -13.50 | -4.52 | -16.33 | 58 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 80.94 | -19.06 | 24 | 20.8 | -16.94 | -4.05 | -17.66 | 17 |
| 24 | Opening range 15m | breakout | 79.91 | -20.09 | 726 | 33.9 | -11.73 | -3.05 | -18.20 | 671 |
| 25 | Agent (aggressive) | meta | 78.52 | -21.48 | 136 | 37.5 | -9.72 | -2.52 | -13.17 | 91 |
| 26 | Max aggression: 5-day momentum | meta | 78.17 | -21.83 | 30 | 40.0 | -51.16 | -2.05 | -67.33 | 22 |
| 27 | Agent | meta | 75.53 | -24.47 | 300 | 37.3 | -21.88 | -4.79 | -24.27 | 210 |
| 28 | VWAP reversion · 1h | reversion | 75.49 | -24.51 | 207 | 39.1 | -23.86 | -4.30 | -25.79 | 149 |
| 29 | Volume breakout · 1h | breakout | 74.60 | -25.40 | 226 | 34.1 | -18.00 | -7.83 | -19.83 | 56 |
| 30 | Parabolic SAR · 1h | trend | 74.57 | -25.43 | 256 | 30.1 | -26.67 | -5.64 | -27.70 | 189 |
| 31 | Max aggression: 1-day momentum | meta | 74.38 | -25.62 | 38 | 28.9 | -53.05 | -3.03 | -63.62 | 35 |
| 32 | Ichimoku · 1h | trend | 72.20 | -27.80 | 131 | 16.0 | -25.54 | -6.25 | -25.87 | 99 |
| 33 | Connors RSI(2) · 1h | reversion | 72.17 | -27.83 | 273 | 39.2 | -17.34 | -7.16 | -17.83 | 70 |
| 34 | ADX DI cross · 1h | trend | 71.55 | -28.45 | 311 | 21.9 | -37.38 | -6.36 | -38.60 | 289 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 71.36 | -28.64 | 3 | 0.0 | -20.60 | -2.34 | -30.17 | 1 |
| 36 | Keltner breakout · 1h | breakout | 71.31 | -28.69 | 169 | 25.4 | -26.77 | -5.91 | -27.36 | 138 |
| 37 | Donchian 55/20 · 1h | breakout | 70.23 | -29.77 | 112 | 13.4 | -32.33 | -7.77 | -32.69 | 80 |
| 38 | Daily: Momentum burst | daily | 68.89 | -31.11 | 35 | 17.1 | -33.58 | -4.46 | -34.10 | 28 |
| 39 | Supertrend · 1h | trend | 66.56 | -33.44 | 253 | 21.7 | -37.04 | -6.28 | -38.06 | 209 |
| 40 | Bollinger breakout · 1h | breakout | 66.28 | -33.72 | 243 | 25.5 | -31.00 | -7.48 | -33.43 | 186 |
| 41 | MACD zero-line · 1h | trend | 63.77 | -36.23 | 228 | 21.9 | -32.53 | -7.62 | -34.43 | 186 |
| 42 | RSI momentum · 1h | momentum | 63.74 | -36.26 | 230 | 17.8 | -39.25 | -7.78 | -39.99 | 183 |
| 43 | Donchian 20/10 · 1h | breakout | 63.42 | -36.58 | 215 | 20.0 | -34.89 | -6.66 | -36.92 | 177 |
| 44 | OBV trend · 1h | momentum | 61.75 | -38.25 | 383 | 19.1 | -38.81 | -8.97 | -39.20 | 197 |
| 45 | EMA 20/50 cross · 1h | trend | 61.64 | -38.36 | 155 | 9.0 | -37.03 | -9.45 | -37.71 | 121 |
| 46 | Heikin-Ashi · 1h | trend | 61.51 | -38.49 | 654 | 24.5 | -42.05 | -7.15 | -44.77 | 602 |
| 47 | Hold BTC | benchmark | 60.78 | -39.22 | 6 | 0.0 | -42.85 | -5.16 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 60.48 | -39.52 | 203 | 14.3 | -38.72 | -8.90 | -39.28 | 145 |
| 49 | Stochastic reversion · 1h | reversion | 60.30 | -39.70 | 492 | 36.8 | -43.06 | -4.61 | -44.47 | 438 |
| 50 | ROC + volume · 1h | momentum | 59.56 | -40.44 | 526 | 27.6 | -35.77 | -6.19 | -36.17 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 58.80 | -41.20 | 353 | 14.2 | -39.22 | -7.82 | -40.97 | 288 |
| 52 | MACD cross · 1h | trend | 54.27 | -45.73 | 564 | 22.3 | -51.53 | -8.18 | -56.11 | 488 |
| 53 | MFI reversion · 1h | reversion | 53.49 | -46.51 | 627 | 31.7 | -43.64 | -5.91 | -47.31 | 193 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.34 | -9.24 | -58.95 | 687 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.51 | -9.59 | -58.79 | 581 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.93 | -36.62 | -98.95 | 5314 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.86 | -28.95 | -82.98 | 1361 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.14 | -40.24 | -93.17 | 2320 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.96 | -26.63 | -90.99 | 1857 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.35 | -29.35 | -89.37 | 2172 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.71 | -23.82 | -85.77 | 1815 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.84 | -40.99 | -97.85 | 3339 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.86 | -41.12 | -95.90 | 3210 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.69 | -33.23 | -92.70 | 2167 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.88 | -27.99 | -78.92 | 1491 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -52.81 | -99.74 | 6235 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.33 | -31.10 | -92.35 | 2432 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.56 | -31.95 | -93.57 | 3009 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -54.94 | -99.78 | 5916 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.44 | -36.77 | -92.45 | 2144 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.94 | -18.16 | -50.15 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.16 | -21.59 | -80.31 | 1702 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.09 | -10.87 | -61.03 | 1141 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.74 | -45.71 | -96.76 | 3077 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.94 | -3.71 | -41.08 | 221 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.43 | -7.85 | -51.47 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -52.23 | -99.22 | 5074 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.94 | -21.11 | -69.97 | 1192 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.77 | -37.15 | -93.78 | 2627 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.08 | -4.67 | -47.82 | 268 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.86 | -5.14 | -44.41 | 450 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.84 | -27.39 | -81.87 | 1578 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -57.56 | -99.75 | 6408 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.90 | -28.44 | -92.95 | 2496 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.17 | -20.72 | -86.28 | 2058 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.35 | -27.77 | -92.44 | 2142 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -46.18 | -98.37 | 4011 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.31 | -40.95 | -90.33 | 2191 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.63 | -26.13 | -65.67 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.53 | -19.30 | -67.67 | 1088 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.33 | -16.98 | -87.10 | 1839 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -45.98 | -98.24 | 4383 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -86.99 | -99.91 | 8045 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.71 | -5.92 | -49.88 | 292 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T11:10 | Triple EMA stack · 1h | buy | DOGE-USD | 3.02 | — | rebalance up |
| 2026-12-08T11:10 | Triple EMA stack · 1h | sell | BTC-USD | 3.02 | -0.01 | rebalance down |
| 2026-12-08T11:00 | OBV trend · 1h | buy | ETH-USD | 7.07 | — | entry signal |
| 2026-12-08T11:00 | OBV trend · 1h | sell | XRP-USD | 3.60 | 0.02 | rebalance down |
| 2026-12-08T11:00 | OBV trend · 1h | sell | BTC-USD | 3.47 | -0.02 | rebalance down |
| 2026-12-08T11:00 | Triple EMA stack · 1h | buy | DOGE-USD | 6.06 | — | entry signal |
| 2026-12-08T11:00 | Triple EMA stack · 1h | sell | XRP-USD | 3.21 | 0.05 | rebalance down |
| 2026-12-08T09:00 | OBV trend · 1h | buy | DOGE-USD | 5.91 | — | entry signal |
| 2026-12-08T08:00 | OBV trend · 1h | buy | BTC-USD | 12.34 | — | entry signal |
| 2026-12-08T08:00 | OBV trend · 1h | sell | XRP-USD | 3.08 | -0.01 | rebalance down |
| 2026-12-08T06:00 | Triple EMA stack · 1h | buy | BTC-USD | 15.12 | — | entry signal |
| 2026-12-08T05:00 | Parabolic SAR · 1h | buy | XRP-USD | 17.33 | — | entry signal |
| 2026-12-08T05:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 14.65 | — | entry signal |
| 2026-12-08T04:00 | OBV trend · 1h | buy | XRP-USD | 15.42 | — | entry signal |
| 2026-12-08T04:00 | Parabolic SAR · 1h | sell | BTC-USD | 17.33 | -0.26 | exit signal |
| 2026-12-08T04:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 14.47 | -0.06 | exit signal |
| 2026-12-08T02:00 | Supertrend · 1h | buy | XRP-USD | 4.95 | — | rebalance up |
| 2026-12-08T02:00 | Supertrend · 1h | buy | BTC-USD | 4.80 | — | rebalance up |
| 2026-12-08T02:00 | Supertrend · 1h | sell | DOGE-USD | 8.20 | -0.18 | exit signal |
| 2026-12-08T01:00 | OBV trend · 1h | sell | XRP-USD | 15.35 | -0.22 | exit signal |
| 2026-12-08T01:00 | OBV trend · 1h | sell | BTC-USD | 15.23 | -0.32 | exit signal |
| 2026-12-08T01:00 | Ichimoku · 1h | sell | XRP-USD | 17.92 | -0.17 | exit signal |
| 2026-12-08T01:00 | ADX DI cross · 1h | buy | XRP-USD | 9.98 | — | rebalance up |
| 2026-12-08T01:00 | ADX DI cross · 1h | sell | ETH-USD | 7.78 | -0.26 | exit signal |
| 2026-12-08T01:00 | ADX DI cross · 1h | sell | DOGE-USD | 7.79 | -0.25 | exit signal |
| 2026-12-08T01:00 | ADX DI cross · 1h | sell | BTC-USD | 7.87 | -0.16 | exit signal |
| 2026-12-08T00:00 | RSI momentum · 1h | buy | XRP-USD | 5.24 | — | rebalance up |
| 2026-12-08T00:00 | RSI momentum · 1h | buy | BTC-USD | 5.28 | — | rebalance up |
| 2026-12-08T00:00 | RSI momentum · 1h | sell | ETH-USD | 10.53 | -0.09 | exit signal |
| 2026-12-08T00:00 | RSI momentum · 1h | sell | DOGE-USD | 10.52 | -0.09 | exit signal |
| 2026-12-08T00:00 | Ichimoku · 1h | buy | XRP-USD | 18.09 | — | entry signal |
| 2026-12-07T23:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 4.82 | — | rebalance up |
| 2026-12-07T23:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 4.88 | — | rebalance up |
| 2026-12-07T23:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 9.79 | -0.02 | exit signal |
| 2026-12-07T22:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 9.79 | -0.03 | exit signal |
| 2026-12-07T21:00 | Triple EMA stack · 1h | sell | ETH-USD | 15.12 | -0.14 | exit signal |
| 2026-12-07T20:55 | Agent (rotation) | sell | SQQQ | 6.03 | -0.01 | rebalance down |
| 2026-12-07T20:55 | Agent (rotation) | sell | NVDA | 5.19 | 0.01 | selected signal exited |
| 2026-12-07T20:55 | Agent (rotation) | sell | MSTR | 4.40 | -0.02 | selected signal exited |
| 2026-12-07T20:55 | Agent (rotation) | sell | ETHU | 5.10 | -0.05 | selected signal exited |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 11:30:05.000132+00:00 -> 2026-12-08 11:40:05.000132+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
