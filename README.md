# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T06:30:05.000126+00:00 · 88660 ticks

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
| MFI reversion | QQQ | 2.77 | +1.18% | 5 |
| Bollinger reversion | SQQQ | 2.37 | +1.83% | 10 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Z-score reversion | TSLA | 2.32 | +2.38% | 6 |
| Bollinger reversion | TSLA | 2.22 | +2.46% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 23.60 | 3.50 | -7.99 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.53 | 16.53 | 0 | — | 14.05 | 4.58 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.55 | 0.61 | -9.11 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.36 | 4.36 | 0 | — | 4.64 | 1.31 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.00 | 0.00 | 257 | 31.9 | 8.11 | 2.65 | -4.07 | 198 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.38 | -2.62 | 0 | — | -1.49 | -0.17 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.19 | -5.59 | 24 |
| 10 | Copy: Insider buying | copy | 96.22 | -3.78 | 75 | 49.3 | 3.58 | 0.75 | -13.09 | 69 |
| 11 | Hold SPY | benchmark | 95.62 | -4.38 | 0 | — | -6.96 | -1.73 | -11.46 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.37 | -4.63 | 50 | 26.0 | -6.47 | -0.77 | -20.12 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.39 | -4.52 | -6.77 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.03 | -5.97 | 196 | 33.2 | -5.69 | -5.35 | -6.15 | 47 |
| 15 | Agent (rotation) | meta | 92.56 | -7.44 | 307 | 34.9 | -0.69 | -0.09 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.19 | -8.81 | 0 | — | -11.82 | -2.45 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 88.93 | -11.07 | 560 | 36.1 | -0.50 | -0.06 | -10.11 | 515 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.14 | -7.93 | -11.96 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.19 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.27 | -4.51 | -19.35 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.43 | -16.57 | 91 | 20.9 | -13.50 | -4.52 | -16.33 | 58 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 80.97 | -19.03 | 24 | 20.8 | -16.94 | -4.05 | -17.66 | 17 |
| 24 | Opening range 15m | breakout | 79.91 | -20.09 | 726 | 33.9 | -11.96 | -3.11 | -18.20 | 672 |
| 25 | Agent (aggressive) | meta | 78.52 | -21.48 | 136 | 37.5 | -9.72 | -2.52 | -13.17 | 91 |
| 26 | Max aggression: 5-day momentum | meta | 78.31 | -21.69 | 30 | 40.0 | -51.16 | -2.05 | -67.33 | 22 |
| 27 | Agent | meta | 75.53 | -24.47 | 300 | 37.3 | -21.88 | -4.79 | -24.27 | 210 |
| 28 | VWAP reversion · 1h | reversion | 75.52 | -24.48 | 207 | 39.1 | -24.04 | -4.34 | -25.88 | 151 |
| 29 | Volume breakout · 1h | breakout | 74.63 | -25.37 | 226 | 34.1 | -18.00 | -7.83 | -19.83 | 56 |
| 30 | Parabolic SAR · 1h | trend | 74.62 | -25.38 | 256 | 30.1 | -26.80 | -5.67 | -27.47 | 188 |
| 31 | Max aggression: 1-day momentum | meta | 74.51 | -25.49 | 38 | 28.9 | -53.05 | -3.03 | -63.62 | 35 |
| 32 | Connors RSI(2) · 1h | reversion | 72.20 | -27.80 | 273 | 39.2 | -17.34 | -7.16 | -17.83 | 70 |
| 33 | Ichimoku · 1h | trend | 72.20 | -27.80 | 131 | 16.0 | -25.24 | -6.17 | -25.57 | 97 |
| 34 | ADX DI cross · 1h | trend | 71.54 | -28.46 | 311 | 21.9 | -37.84 | -6.46 | -38.95 | 291 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 71.48 | -28.52 | 3 | 0.0 | -20.60 | -2.34 | -30.17 | 1 |
| 36 | Keltner breakout · 1h | breakout | 71.37 | -28.63 | 169 | 25.4 | -26.77 | -5.91 | -27.36 | 138 |
| 37 | Donchian 55/20 · 1h | breakout | 70.18 | -29.82 | 112 | 13.4 | -32.41 | -7.80 | -32.69 | 80 |
| 38 | Daily: Momentum burst | daily | 68.95 | -31.05 | 35 | 17.1 | -33.58 | -4.46 | -34.10 | 28 |
| 39 | Supertrend · 1h | trend | 66.50 | -33.50 | 253 | 21.7 | -37.18 | -6.32 | -38.06 | 209 |
| 40 | Bollinger breakout · 1h | breakout | 66.34 | -33.66 | 243 | 25.5 | -31.00 | -7.48 | -33.43 | 186 |
| 41 | MACD zero-line · 1h | trend | 63.80 | -36.20 | 228 | 21.9 | -32.21 | -7.52 | -34.17 | 185 |
| 42 | RSI momentum · 1h | momentum | 63.66 | -36.34 | 230 | 17.8 | -39.67 | -7.91 | -40.22 | 184 |
| 43 | Donchian 20/10 · 1h | breakout | 63.40 | -36.60 | 215 | 20.0 | -34.97 | -6.68 | -36.92 | 177 |
| 44 | OBV trend · 1h | momentum | 61.81 | -38.19 | 383 | 19.1 | -38.94 | -8.97 | -39.10 | 194 |
| 45 | Heikin-Ashi · 1h | trend | 61.62 | -38.38 | 654 | 24.5 | -41.64 | -7.04 | -44.77 | 598 |
| 46 | EMA 20/50 cross · 1h | trend | 61.57 | -38.44 | 155 | 9.0 | -36.51 | -9.33 | -37.19 | 118 |
| 47 | Hold BTC | benchmark | 60.50 | -39.50 | 6 | 0.0 | -43.68 | -5.31 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 60.44 | -39.56 | 203 | 14.3 | -38.65 | -8.89 | -39.21 | 143 |
| 49 | Stochastic reversion · 1h | reversion | 60.41 | -39.59 | 492 | 36.8 | -43.35 | -4.66 | -44.47 | 439 |
| 50 | ROC + volume · 1h | momentum | 59.64 | -40.36 | 526 | 27.6 | -36.07 | -6.20 | -36.47 | 309 |
| 51 | EMA 9/21 cross · 1h | trend | 58.72 | -41.28 | 353 | 14.2 | -39.40 | -7.87 | -40.97 | 288 |
| 52 | MACD cross · 1h | trend | 54.37 | -45.63 | 564 | 22.3 | -51.23 | -8.10 | -55.97 | 484 |
| 53 | MFI reversion · 1h | reversion | 53.58 | -46.42 | 627 | 31.7 | -44.47 | -6.07 | -47.80 | 197 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.74 | -9.33 | -59.21 | 691 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.99 | -9.70 | -59.24 | 583 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -35.66 | -98.90 | 5288 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.60 | -28.34 | -82.70 | 1356 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.94 | -38.54 | -92.99 | 2306 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.77 | -26.13 | -90.88 | 1848 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.09 | -28.71 | -89.16 | 2162 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.50 | -23.42 | -85.55 | 1806 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.79 | -40.00 | -97.82 | 3328 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.70 | -39.45 | -95.73 | 3193 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.55 | -32.76 | -92.55 | 2152 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.55 | -27.27 | -78.60 | 1483 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.12 | -99.75 | 6247 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.22 | -30.69 | -92.28 | 2427 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.52 | -31.72 | -93.52 | 3005 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.22 | -99.78 | 5917 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.40 | -36.53 | -92.40 | 2138 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.37 | -18.52 | -50.37 | 653 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.77 | -21.26 | -79.99 | 1695 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.41 | -10.96 | -61.25 | 1142 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.67 | -44.29 | -96.68 | 3062 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.87 | -3.71 | -43.73 | 216 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.52 | -7.88 | -51.46 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.24 | -53.05 | -99.24 | 5079 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.62 | -20.92 | -69.71 | 1190 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.66 | -36.51 | -93.68 | 2618 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.08 | -4.67 | -47.82 | 268 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -44.49 | -5.24 | -45.13 | 452 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.63 | -27.04 | -81.71 | 1572 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -58.46 | -99.76 | 6415 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.08 | -29.07 | -93.12 | 2508 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.47 | -20.99 | -86.57 | 2065 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.50 | -28.37 | -92.57 | 2151 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -47.15 | -98.44 | 4026 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.28 | -40.77 | -90.28 | 2186 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.48 | -26.02 | -65.49 | 746 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.89 | -18.91 | -67.67 | 1083 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.25 | -17.14 | -87.98 | 1856 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -46.83 | -98.31 | 4394 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -84.73 | -99.91 | 8030 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -45.60 | -6.06 | -50.59 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-07T20:55 | Agent (rotation) | sell | COIN | 7.98 | 0.19 | selected signal exited |
| 2026-12-07T20:55 | Agent (rotation) | sell | BITX | 7.90 | 0.12 | selected signal exited |
| 2026-12-07T20:55 | Agent (rotation) | sell | AMD | 5.16 | -0.02 | selected signal exited |
| 2026-12-07T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | SQQQ | 88.15 | -0.32 | target is flat |
| 2026-12-07T20:55 | Agent | sell | TNA | 15.05 | -0.05 | selected signal exited |
| 2026-12-07T20:55 | Opening range 30m | sell | SQQQ | 13.42 | -0.10 | end-of-day flatten |
| 2026-12-07T20:55 | Opening range 30m | sell | NVDA | 14.96 | 0.02 | end-of-day flatten |
| 2026-12-07T20:55 | Opening range 30m | sell | MSTR | 10.14 | -0.05 | end-of-day flatten |
| 2026-12-07T20:55 | Opening range 30m | sell | ETHU | 12.46 | -0.22 | end-of-day flatten |
| 2026-12-07T20:55 | Opening range 30m | sell | COIN | 12.64 | 0.22 | end-of-day flatten |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 06:30:05.000126+00:00 -> 2026-12-08 06:40:05.000126+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
