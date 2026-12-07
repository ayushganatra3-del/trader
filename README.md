# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T12:05:05.000115+00:00 · 87779 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.44 (-23.57%)

Closed trades 294, win rate 37.4%, fees £7.71, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-04 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-04)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.33 · VIX 21.67 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.3, LABU 5.0, PLTR 4.6, SQQQ 4.4, IWM 4.2, AAPL 2.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 4020 decisions in 804 calls, $0.0561 spent.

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 24.34 | 3.59 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.45 | 17.45 | 0 | — | 15.27 | 5.02 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.52 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.12 | 3.12 | 0 | — | 2.81 | 1.08 | -6.60 | 1 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 6.80 | 2.22 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.51 | -0.49 | 72 | 47.2 | 5.25 | 1.05 | -13.91 | 65 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.48 | -1.52 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.32 | -6.05 | 25 |
| 11 | Hold SPY | benchmark | 96.45 | -3.54 | 0 | — | -5.77 | -1.48 | -11.71 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.86 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.35 | -4.65 | 291 | 35.1 | 1.60 | 0.57 | -4.98 | 209 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.68 | -7.38 | 2 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -4.44 | -4.05 | -5.80 | 53 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.63 | -7.37 | 0 | — | -10.12 | -2.09 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.38 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.04 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.69 | -20.94 | 2 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Daily: Bullish score | daily | 83.12 | -16.88 | 24 | 20.8 | -18.23 | -4.18 | -19.08 | 21 |
| 23 | Squeeze breakout · 1h | breakout | 82.91 | -17.09 | 89 | 19.1 | -12.21 | -4.33 | -15.17 | 60 |
| 24 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.39 | -19.41 | 692 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -15.08 | -3.61 | -18.91 | 94 |
| 26 | Max aggression: 5-day momentum | meta | 78.03 | -21.97 | 30 | 40.0 | -49.12 | -1.89 | -67.33 | 21 |
| 27 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -22.78 | -4.84 | -25.44 | 209 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.40 | -4.42 | -26.27 | 155 |
| 29 | Parabolic SAR · 1h | trend | 75.40 | -24.60 | 252 | 30.6 | -25.31 | -5.34 | -26.04 | 183 |
| 30 | Max aggression: 1-day momentum | meta | 74.24 | -25.76 | 38 | 28.9 | -51.89 | -2.92 | -63.62 | 35 |
| 31 | Connors RSI(2) · 1h | reversion | 74.24 | -25.76 | 269 | 39.4 | -15.83 | -7.08 | -16.17 | 73 |
| 32 | Volume breakout · 1h | breakout | 73.71 | -26.29 | 226 | 34.1 | -18.61 | -8.28 | -19.91 | 59 |
| 33 | Ichimoku · 1h | trend | 73.36 | -26.64 | 129 | 15.5 | -24.11 | -5.86 | -24.75 | 89 |
| 34 | ADX DI cross · 1h | trend | 73.23 | -26.77 | 302 | 21.2 | -36.16 | -6.11 | -39.18 | 292 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.22 | -26.78 | 3 | 0.0 | -21.24 | -2.59 | -33.66 | 1 |
| 36 | Keltner breakout · 1h | breakout | 72.82 | -27.18 | 164 | 25.0 | -25.55 | -5.74 | -25.83 | 139 |
| 37 | Donchian 55/20 · 1h | breakout | 72.18 | -27.82 | 107 | 13.1 | -31.16 | -7.87 | -31.16 | 82 |
| 38 | Daily: Momentum burst | daily | 71.96 | -28.04 | 32 | 18.8 | -30.75 | -4.15 | -35.32 | 29 |
| 39 | Supertrend · 1h | trend | 67.35 | -32.65 | 247 | 21.1 | -35.80 | -6.08 | -37.52 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 66.83 | -33.17 | 237 | 24.9 | -31.19 | -7.55 | -33.43 | 190 |
| 41 | RSI momentum · 1h | momentum | 63.78 | -36.22 | 224 | 17.0 | -39.69 | -7.87 | -40.96 | 185 |
| 42 | Donchian 20/10 · 1h | breakout | 63.77 | -36.23 | 210 | 18.6 | -35.52 | -6.81 | -38.10 | 184 |
| 43 | OBV trend · 1h | momentum | 63.46 | -36.55 | 374 | 19.3 | -35.68 | -8.19 | -36.35 | 188 |
| 44 | MACD zero-line · 1h | trend | 63.27 | -36.73 | 227 | 21.6 | -33.11 | -7.81 | -34.52 | 186 |
| 45 | EMA 20/50 cross · 1h | trend | 62.60 | -37.40 | 150 | 9.3 | -35.52 | -9.38 | -36.01 | 116 |
| 46 | Triple EMA stack · 1h | trend | 61.39 | -38.61 | 197 | 14.7 | -34.61 | -7.77 | -35.25 | 139 |
| 47 | Heikin-Ashi · 1h | trend | 60.69 | -39.31 | 651 | 24.6 | -42.65 | -7.33 | -44.94 | 608 |
| 48 | ROC + volume · 1h | momentum | 60.64 | -39.36 | 521 | 27.8 | -34.12 | -5.79 | -35.19 | 308 |
| 49 | Hold BTC | benchmark | 60.22 | -39.78 | 6 | 0.0 | -45.11 | -5.55 | -52.55 | 1 |
| 50 | Stochastic reversion · 1h | reversion | 59.96 | -40.04 | 489 | 36.8 | -41.02 | -4.39 | -41.67 | 443 |
| 51 | EMA 9/21 cross · 1h | trend | 59.11 | -40.89 | 345 | 13.3 | -37.16 | -7.32 | -40.56 | 292 |
| 52 | MACD cross · 1h | trend | 54.14 | -45.86 | 561 | 22.3 | -52.23 | -8.30 | -56.18 | 488 |
| 53 | MFI reversion · 1h | reversion | 52.96 | -47.04 | 625 | 31.8 | -46.10 | -6.32 | -48.10 | 202 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.92 | -9.10 | -58.08 | 704 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.72 | -9.66 | -60.45 | 603 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -35.79 | -98.94 | 5353 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.43 | -28.03 | -82.88 | 1361 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.88 | -38.97 | -92.94 | 2322 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.51 | -25.87 | -90.72 | 1870 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.94 | -28.47 | -89.13 | 2187 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.91 | -23.01 | -84.93 | 1805 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.76 | -40.07 | -97.80 | 3342 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.70 | -40.52 | -95.72 | 3228 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.46 | -33.00 | -92.46 | 2164 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.29 | -27.62 | -78.29 | 1488 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.29 | -99.75 | 6306 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.14 | -31.23 | -92.21 | 2459 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.40 | -31.69 | -93.40 | 3030 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.67 | -99.78 | 5974 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.22 | -36.12 | -92.28 | 2161 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.39 | -18.11 | -49.88 | 656 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.19 | -21.49 | -79.32 | 1700 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.62 | -10.65 | -60.58 | 1152 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.69 | -44.90 | -96.70 | 3106 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -25.44 | -3.03 | -27.89 | 229 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.56 | -7.80 | -51.88 | 506 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -52.06 | -99.24 | 5117 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.80 | -20.84 | -68.89 | 1185 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.57 | -36.98 | -93.63 | 2645 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.35 | -4.91 | -43.86 | 448 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.43 | -4.94 | -48.94 | 287 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.40 | -27.40 | -81.52 | 1589 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -56.63 | -99.76 | 6455 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.25 | -28.88 | -93.44 | 2533 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.20 | -20.36 | -86.78 | 2065 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.29 | -27.92 | -92.77 | 2180 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.45 | -46.47 | -98.48 | 4079 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.13 | -40.67 | -90.20 | 2221 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.00 | -26.63 | -66.03 | 757 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.71 | -19.38 | -68.74 | 1111 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.88 | -17.00 | -88.12 | 1875 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.29 | -44.87 | -98.30 | 4424 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -85.08 | -99.91 | 8116 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -47.01 | -6.25 | -52.60 | 306 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T12:00 | Heikin-Ashi · 1h | sell | XRP-USD | 12.25 | 0.25 | exit signal |
| 2026-12-07T12:00 | MACD zero-line · 1h | sell | DOGE-USD | 15.91 | 0.20 | exit signal |
| 2026-12-07T12:00 | MACD cross · 1h | buy | XRP-USD | 4.07 | — | rebalance up |
| 2026-12-07T12:00 | MACD cross · 1h | buy | ETH-USD | 2.75 | — | rebalance up |
| 2026-12-07T12:00 | MACD cross · 1h | sell | DOGE-USD | 11.30 | 1.13 | exit signal |
| 2026-12-07T11:00 | ROC + volume · 1h | buy | XRP-USD | 15.26 | — | entry signal |
| 2026-12-07T11:00 | Heikin-Ashi · 1h | sell | ETH-USD | 12.10 | 0.04 | exit signal |
| 2026-12-07T11:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 9.19 | -0.04 | exit signal |
| 2026-12-07T11:00 | Heikin-Ashi · 1h | sell | BTC-USD | 12.02 | 0.02 | exit signal |
| 2026-12-07T09:00 | Keltner breakout · 1h | buy | XRP-USD | 11.43 | — | entry signal |
| 2026-12-07T09:00 | Keltner breakout · 1h | buy | ETH-USD | 14.81 | — | entry signal |
| 2026-12-07T09:00 | Keltner breakout · 1h | buy | BTC-USD | 14.81 | — | entry signal |
| 2026-12-07T09:00 | Keltner breakout · 1h | sell | DOGE-USD | 4.25 | 0.12 | rebalance down |
| 2026-12-07T09:00 | Donchian 55/20 · 1h | buy | DOGE-USD | 4.19 | — | entry signal |
| 2026-12-07T09:00 | Donchian 55/20 · 1h | sell | BTC-USD | 4.19 | 0.01 | rebalance down |
| 2026-12-07T08:00 | Triple EMA stack · 1h | buy | BTC-USD | 7.02 | — | entry signal |
| 2026-12-07T08:00 | Triple EMA stack · 1h | sell | SOL-USD | 3.49 | 0.01 | rebalance down |
| 2026-12-07T08:00 | Triple EMA stack · 1h | sell | DOGE-USD | 3.53 | -0.00 | rebalance down |
| 2026-12-07T07:00 | Donchian 55/20 · 1h | buy | XRP-USD | 7.13 | — | entry signal |
| 2026-12-07T07:00 | Donchian 55/20 · 1h | buy | BTC-USD | 14.50 | — | entry signal |
| 2026-12-07T07:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 9.24 | — | entry signal |
| 2026-12-07T07:00 | Heikin-Ashi · 1h | sell | XRP-USD | 3.07 | 0.04 | rebalance down |
| 2026-12-07T07:00 | Heikin-Ashi · 1h | sell | ETH-USD | 3.05 | 0.02 | rebalance down |
| 2026-12-07T07:00 | Heikin-Ashi · 1h | sell | BTC-USD | 3.12 | 0.04 | rebalance down |
| 2026-12-07T06:00 | ROC + volume · 1h | buy | ETH-USD | 15.25 | — | entry signal |
| 2026-12-07T05:00 | OBV trend · 1h | buy | XRP-USD | 10.58 | — | entry signal |
| 2026-12-07T05:00 | OBV trend · 1h | buy | BTC-USD | 10.58 | — | entry signal |
| 2026-12-07T05:00 | OBV trend · 1h | sell | SOL-USD | 5.15 | -0.04 | rebalance down |
| 2026-12-07T05:00 | OBV trend · 1h | sell | ETH-USD | 5.32 | 0.00 | rebalance down |
| 2026-12-07T05:00 | OBV trend · 1h | sell | DOGE-USD | 5.35 | 0.04 | rebalance down |
| 2026-12-07T05:00 | Triple EMA stack · 1h | buy | ETH-USD | 6.17 | — | entry signal |
| 2026-12-07T05:00 | Triple EMA stack · 1h | buy | DOGE-USD | 12.32 | — | entry signal |
| 2026-12-07T05:00 | Triple EMA stack · 1h | sell | SOL-USD | 3.15 | 0.01 | rebalance down |
| 2026-12-07T04:00 | Heikin-Ashi · 1h | buy | XRP-USD | 15.03 | — | entry signal |
| 2026-12-07T04:00 | Heikin-Ashi · 1h | buy | ETH-USD | 15.09 | — | entry signal |
| 2026-12-07T04:00 | Heikin-Ashi · 1h | buy | BTC-USD | 15.09 | — | entry signal |
| 2026-12-07T03:00 | Bollinger breakout · 1h | buy | ETH-USD | 7.06 | — | entry signal |
| 2026-12-07T03:00 | Bollinger breakout · 1h | sell | DOGE-USD | 3.47 | 0.05 | rebalance down |
| 2026-12-07T03:00 | Bollinger breakout · 1h | sell | BTC-USD | 3.59 | 0.14 | rebalance down |
| 2026-12-07T03:00 | OBV trend · 1h | buy | ETH-USD | 15.85 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 12:05:05.000115+00:00 -> 2026-12-07 12:15:05.000115+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
