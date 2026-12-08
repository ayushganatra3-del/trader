# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T00:03:05.000131+00:00 · 88327 ticks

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
| Copy: Insider buying | 2026-12-07 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-07)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.33 · VIX 23.39 · last follow-through day 2026-11-11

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
| Stochastic reversion | LABU | 3.13 | +14.04% | 9 |
| Connors RSI(2) | LABU | 2.50 | +8.31% | 17 |
| Bollinger reversion | LABU | 2.50 | +7.84% | 8 |
| CCI reversion | TNA | 2.33 | +5.63% | 10 |
| Opening range 30m | TECL | 2.26 | +7.25% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 23.60 | 3.53 | -7.99 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.47 | 16.47 | 0 | — | 14.05 | 4.62 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.55 | 0.61 | -9.11 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.30 | 4.30 | 0 | — | 4.64 | 1.32 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.00 | 0.00 | 257 | 31.9 | 8.14 | 2.68 | -4.07 | 198 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.33 | -2.67 | 0 | — | -1.49 | -0.18 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.20 | -5.59 | 24 |
| 10 | Copy: Insider buying | copy | 96.17 | -3.83 | 75 | 49.3 | 0.76 | 0.30 | -13.91 | 68 |
| 11 | Hold SPY | benchmark | 95.57 | -4.43 | 0 | — | -6.96 | -1.74 | -11.46 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.37 | -4.63 | 50 | 26.0 | -6.47 | -0.78 | -20.12 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.39 | -4.56 | -6.77 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.03 | -5.97 | 196 | 33.2 | -5.77 | -5.44 | -6.22 | 47 |
| 15 | Agent (rotation) | meta | 92.54 | -7.46 | 307 | 34.9 | -0.68 | -0.09 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.14 | -8.86 | 0 | — | -11.82 | -2.47 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 88.93 | -11.07 | 560 | 36.1 | -0.50 | -0.06 | -10.11 | 515 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.14 | -8.01 | -11.96 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.21 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.27 | -4.55 | -19.35 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.42 | -16.58 | 91 | 20.9 | -13.50 | -4.55 | -16.33 | 58 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 80.96 | -19.04 | 24 | 20.8 | -16.94 | -4.08 | -17.66 | 17 |
| 24 | Opening range 15m | breakout | 79.91 | -20.09 | 726 | 33.9 | -11.73 | -3.08 | -18.20 | 671 |
| 25 | Agent (aggressive) | meta | 78.52 | -21.48 | 136 | 37.5 | -9.72 | -2.54 | -13.17 | 91 |
| 26 | Max aggression: 5-day momentum | meta | 78.27 | -21.73 | 30 | 40.0 | -51.16 | -2.07 | -67.33 | 22 |
| 27 | Agent | meta | 75.53 | -24.47 | 300 | 37.3 | -21.88 | -4.83 | -24.27 | 210 |
| 28 | VWAP reversion · 1h | reversion | 75.51 | -24.49 | 207 | 39.1 | -24.26 | -4.42 | -26.13 | 156 |
| 29 | Parabolic SAR · 1h | trend | 74.74 | -25.26 | 255 | 30.2 | -26.70 | -5.69 | -27.03 | 186 |
| 30 | Volume breakout · 1h | breakout | 74.62 | -25.38 | 226 | 34.1 | -18.00 | -7.90 | -19.83 | 56 |
| 31 | Max aggression: 1-day momentum | meta | 74.47 | -25.53 | 38 | 28.9 | -53.05 | -3.05 | -63.62 | 35 |
| 32 | Ichimoku · 1h | trend | 72.32 | -27.68 | 130 | 16.2 | -25.13 | -6.19 | -25.57 | 97 |
| 33 | Connors RSI(2) · 1h | reversion | 72.19 | -27.81 | 273 | 39.2 | -17.34 | -7.23 | -17.83 | 70 |
| 34 | ADX DI cross · 1h | trend | 71.55 | -28.45 | 308 | 22.1 | -37.73 | -6.50 | -38.95 | 291 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 71.45 | -28.55 | 3 | 0.0 | -20.60 | -2.36 | -30.17 | 1 |
| 36 | Keltner breakout · 1h | breakout | 71.35 | -28.65 | 169 | 25.4 | -26.77 | -5.96 | -27.36 | 138 |
| 37 | Donchian 55/20 · 1h | breakout | 69.96 | -30.04 | 112 | 13.4 | -32.60 | -7.95 | -32.66 | 80 |
| 38 | Daily: Momentum burst | daily | 68.93 | -31.07 | 35 | 17.1 | -33.58 | -4.49 | -34.10 | 28 |
| 39 | Supertrend · 1h | trend | 66.33 | -33.67 | 252 | 21.8 | -37.25 | -6.39 | -37.91 | 209 |
| 40 | Bollinger breakout · 1h | breakout | 66.33 | -33.67 | 243 | 25.5 | -31.00 | -7.55 | -33.43 | 186 |
| 41 | MACD zero-line · 1h | trend | 63.79 | -36.21 | 228 | 21.9 | -32.21 | -7.59 | -34.19 | 185 |
| 42 | RSI momentum · 1h | momentum | 63.39 | -36.61 | 230 | 17.8 | -39.90 | -8.06 | -40.16 | 184 |
| 43 | Donchian 20/10 · 1h | breakout | 63.20 | -36.80 | 215 | 20.0 | -35.15 | -6.79 | -36.92 | 177 |
| 44 | OBV trend · 1h | momentum | 61.98 | -38.02 | 381 | 19.2 | -38.85 | -9.06 | -38.85 | 193 |
| 45 | Heikin-Ashi · 1h | trend | 61.59 | -38.41 | 654 | 24.5 | -41.63 | -7.11 | -44.77 | 597 |
| 46 | EMA 20/50 cross · 1h | trend | 61.35 | -38.65 | 155 | 9.0 | -36.70 | -9.52 | -36.70 | 118 |
| 47 | Stochastic reversion · 1h | reversion | 60.38 | -39.62 | 492 | 36.8 | -44.25 | -4.85 | -44.68 | 443 |
| 48 | Triple EMA stack · 1h | trend | 60.28 | -39.72 | 203 | 14.3 | -38.69 | -9.00 | -39.11 | 142 |
| 49 | Hold BTC | benchmark | 60.24 | -39.77 | 6 | 0.0 | -44.70 | -5.52 | -52.06 | 1 |
| 50 | ROC + volume · 1h | momentum | 59.62 | -40.38 | 526 | 27.6 | -35.77 | -6.24 | -36.17 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 58.64 | -41.36 | 352 | 14.2 | -39.47 | -7.97 | -40.97 | 287 |
| 52 | MACD cross · 1h | trend | 54.34 | -45.66 | 564 | 22.3 | -52.34 | -8.42 | -56.41 | 488 |
| 53 | MFI reversion · 1h | reversion | 53.56 | -46.44 | 627 | 31.7 | -45.61 | -6.34 | -48.72 | 200 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.13 | -9.51 | -59.59 | 691 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.64 | -10.00 | -59.76 | 587 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -36.42 | -98.87 | 5278 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.69 | -29.21 | -82.69 | 1353 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.99 | -40.52 | -92.99 | 2303 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.79 | -26.72 | -90.79 | 1846 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.06 | -29.28 | -89.06 | 2157 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.50 | -23.91 | -85.52 | 1805 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.79 | -41.74 | -97.79 | 3324 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.72 | -41.39 | -95.72 | 3185 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.47 | -33.56 | -92.47 | 2146 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.58 | -28.03 | -78.60 | 1483 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -57.05 | -99.76 | 6258 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.20 | -31.38 | -92.20 | 2422 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.52 | -32.71 | -93.52 | 3005 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.30 | -99.78 | 5910 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.36 | -37.40 | -92.36 | 2136 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.98 | -18.49 | -49.98 | 648 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.90 | -21.61 | -79.99 | 1692 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.51 | -11.12 | -61.24 | 1138 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.70 | -47.15 | -96.70 | 3061 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -25.61 | -2.96 | -34.09 | 200 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -51.12 | -8.07 | -51.92 | 495 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.25 | -56.04 | -99.25 | 5079 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.50 | -21.07 | -69.50 | 1186 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.65 | -37.58 | -93.65 | 2614 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.08 | -4.71 | -47.82 | 268 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -44.53 | -5.29 | -45.12 | 452 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.55 | -27.46 | -81.55 | 1568 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -62.43 | -99.76 | 6414 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.16 | -29.78 | -93.20 | 2509 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.76 | -21.41 | -86.88 | 2074 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.55 | -28.76 | -92.66 | 2154 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.45 | -49.14 | -98.47 | 4033 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.27 | -41.84 | -90.27 | 2189 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.55 | -26.59 | -65.57 | 746 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.04 | -19.30 | -67.97 | 1081 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.04 | -17.60 | -87.76 | 1852 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -48.29 | -98.31 | 4393 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -92.81 | -99.91 | 8022 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -45.74 | -6.13 | -50.75 | 296 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-07T20:55 | Opening range 30m | sell | BITX | 12.50 | 0.15 | end-of-day flatten |
| 2026-12-07T20:55 | Opening range 30m | sell | AMD | 12.81 | -0.02 | end-of-day flatten |
| 2026-12-07T20:55 | Opening range 15m | sell | SQQQ | 11.81 | -0.11 | end-of-day flatten |
| 2026-12-07T20:55 | Opening range 15m | sell | NVDA | 13.43 | 0.03 | end-of-day flatten |
| 2026-12-07T20:55 | Opening range 15m | sell | MSTR | 9.20 | 0.04 | end-of-day flatten |
| 2026-12-07T20:55 | Opening range 15m | sell | ETHU | 11.30 | -0.12 | end-of-day flatten |
| 2026-12-07T20:55 | Opening range 15m | sell | COIN | 11.38 | 0.29 | end-of-day flatten |
| 2026-12-07T20:55 | Opening range 15m | sell | BITX | 11.35 | 0.14 | end-of-day flatten |
| 2026-12-07T20:55 | Opening range 15m | sell | AMD | 11.43 | -0.02 | end-of-day flatten |
| 2026-12-07T20:31 | Day trade: Last half hour · TQQQ/SQQQ | buy | SQQQ | 88.47 | — | entry |
| 2026-12-07T20:31 | VWAP reversion · 1h | buy | UPRO | 18.85 | — | entry signal |
| 2026-12-07T20:31 | Connors RSI(2) · 1h | sell | LABU | 17.85 | -0.31 | exit signal |
| 2026-12-07T20:31 | Heikin-Ashi · 1h | buy | MSTR | 14.64 | — | entry signal |
| 2026-12-07T20:31 | Heikin-Ashi · 1h | buy | AAPL | 15.37 | — | entry signal |
| 2026-12-07T20:31 | Heikin-Ashi · 1h | sell | META | 14.70 | -0.11 | exit signal |
| 2026-12-07T20:31 | Heikin-Ashi · 1h | sell | GOOGL | 15.31 | -0.07 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 00:03:05.000131+00:00 -> 2026-12-08 00:13:05.000131+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
