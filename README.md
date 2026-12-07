# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T16:05:05.000104+00:00 · 87966 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.58 (-24.42%)

Closed trades 295, win rate 37.3%, fees £7.75, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.09 | -0.32 |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 22.76 | 3.38 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.77 | 16.77 | 0 | — | 14.14 | 4.64 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.77 | 3.77 | 0 | — | 4.30 | 1.23 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.00 | 0.00 | 257 | 31.9 | 7.88 | 2.57 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.52 | -1.48 | 0 | — | -0.28 | 0.08 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 97.10 | -2.90 | 75 | 49.3 | 1.88 | 0.48 | -13.91 | 68 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.19 | -5.59 | 24 |
| 11 | Hold SPY | benchmark | 95.62 | -4.38 | 0 | — | -7.52 | -1.88 | -11.58 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.37 | -4.63 | 50 | 26.0 | -6.47 | -0.77 | -20.12 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -7.29 | -5.26 | -7.24 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.51 | -5.49 | 194 | 33.5 | -5.49 | -5.20 | -6.08 | 46 |
| 15 | Agent (rotation) | meta | 93.35 | -6.65 | 299 | 34.8 | -0.82 | -0.13 | -6.68 | 220 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.63 | -8.37 | 0 | — | -11.16 | -2.30 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 90.26 | -9.74 | 551 | 36.3 | 0.62 | 0.28 | -10.11 | 514 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.19 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -20.62 | -5.25 | -20.58 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.41 | -16.59 | 91 | 20.9 | -12.19 | -4.28 | -14.98 | 55 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Opening range 15m | breakout | 81.02 | -18.98 | 717 | 33.9 | -11.15 | -2.88 | -18.20 | 673 |
| 24 | Daily: Bullish score | daily | 80.89 | -19.11 | 24 | 20.8 | -20.29 | -4.78 | -20.73 | 17 |
| 25 | Max aggression: 5-day momentum | meta | 78.20 | -21.80 | 30 | 40.0 | -51.19 | -2.05 | -67.33 | 22 |
| 26 | Agent (aggressive) | meta | 78.10 | -21.90 | 133 | 36.8 | -7.50 | -2.01 | -12.02 | 90 |
| 27 | Agent | meta | 75.58 | -24.42 | 295 | 37.3 | -22.94 | -4.86 | -24.78 | 211 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.11 | -4.35 | -25.93 | 154 |
| 29 | Parabolic SAR · 1h | trend | 74.97 | -25.03 | 255 | 30.2 | -26.73 | -5.67 | -27.30 | 186 |
| 30 | Volume breakout · 1h | breakout | 74.61 | -25.39 | 226 | 34.1 | -17.92 | -7.79 | -19.74 | 56 |
| 31 | Max aggression: 1-day momentum | meta | 74.41 | -25.59 | 38 | 28.9 | -53.08 | -3.03 | -63.62 | 35 |
| 32 | Ichimoku · 1h | trend | 72.37 | -27.63 | 130 | 16.2 | -24.26 | -6.04 | -24.44 | 92 |
| 33 | ADX DI cross · 1h | trend | 72.24 | -27.76 | 306 | 22.2 | -38.20 | -6.58 | -40.10 | 295 |
| 34 | Connors RSI(2) · 1h | reversion | 72.11 | -27.89 | 272 | 39.3 | -17.79 | -7.33 | -17.79 | 72 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 71.69 | -28.31 | 3 | 0.0 | -22.60 | -2.61 | -31.10 | 1 |
| 36 | Keltner breakout · 1h | breakout | 71.43 | -28.57 | 169 | 25.4 | -27.10 | -6.02 | -27.35 | 143 |
| 37 | Donchian 55/20 · 1h | breakout | 70.35 | -29.65 | 110 | 13.6 | -32.81 | -8.02 | -33.07 | 81 |
| 38 | Daily: Momentum burst | daily | 68.65 | -31.35 | 35 | 17.1 | -34.68 | -4.62 | -34.96 | 28 |
| 39 | Supertrend · 1h | trend | 67.17 | -32.83 | 249 | 21.3 | -36.83 | -6.30 | -38.10 | 219 |
| 40 | Bollinger breakout · 1h | breakout | 66.40 | -33.60 | 243 | 25.5 | -30.73 | -7.38 | -33.42 | 186 |
| 41 | RSI momentum · 1h | momentum | 64.21 | -35.79 | 227 | 18.1 | -39.50 | -7.84 | -40.67 | 185 |
| 42 | MACD zero-line · 1h | trend | 63.78 | -36.22 | 228 | 21.9 | -32.48 | -7.62 | -34.43 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 63.39 | -36.61 | 215 | 20.0 | -35.08 | -6.73 | -37.17 | 180 |
| 44 | OBV trend · 1h | momentum | 62.43 | -37.57 | 380 | 19.2 | -38.36 | -8.94 | -38.55 | 190 |
| 45 | EMA 20/50 cross · 1h | trend | 62.10 | -37.90 | 154 | 9.1 | -36.51 | -9.76 | -37.07 | 116 |
| 46 | Heikin-Ashi · 1h | trend | 61.42 | -38.58 | 651 | 24.6 | -41.67 | -7.04 | -44.67 | 599 |
| 47 | Triple EMA stack · 1h | trend | 61.14 | -38.86 | 200 | 14.5 | -35.29 | -8.03 | -36.75 | 139 |
| 48 | Hold BTC | benchmark | 60.77 | -39.23 | 6 | 0.0 | -44.32 | -5.38 | -52.16 | 1 |
| 49 | Stochastic reversion · 1h | reversion | 60.19 | -39.81 | 490 | 36.7 | -43.70 | -4.78 | -44.10 | 433 |
| 50 | ROC + volume · 1h | momentum | 59.80 | -40.20 | 524 | 27.7 | -34.95 | -6.02 | -36.08 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 59.44 | -40.56 | 348 | 14.1 | -39.12 | -7.67 | -41.64 | 291 |
| 52 | MACD cross · 1h | trend | 54.08 | -45.92 | 564 | 22.3 | -52.30 | -8.30 | -56.45 | 488 |
| 53 | MFI reversion · 1h | reversion | 53.65 | -46.35 | 626 | 31.8 | -43.80 | -5.81 | -47.87 | 203 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.44 | -9.96 | -61.49 | 701 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.76 | -9.77 | -59.96 | 598 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -35.69 | -98.93 | 5307 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.36 | -27.83 | -82.74 | 1355 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.82 | -38.60 | -92.86 | 2288 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.42 | -25.66 | -90.55 | 1856 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.77 | -28.01 | -88.88 | 2158 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.88 | -22.88 | -84.90 | 1788 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.73 | -39.27 | -97.77 | 3313 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.64 | -39.82 | -95.66 | 3166 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.40 | -32.79 | -92.41 | 2146 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.09 | -27.35 | -78.21 | 1474 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -55.08 | -99.76 | 6281 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.03 | -30.79 | -92.08 | 2422 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.47 | -31.68 | -93.47 | 3007 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.47 | -99.78 | 5909 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.05 | -35.08 | -92.12 | 2137 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.34 | -18.04 | -49.39 | 640 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.28 | -21.44 | -79.34 | 1684 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.49 | -10.58 | -60.55 | 1138 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.64 | -44.12 | -96.64 | 3056 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.19 | -4.58 | -36.78 | 209 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -53.49 | -8.47 | -54.30 | 498 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.26 | -53.92 | -99.26 | 5085 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.02 | -21.08 | -69.07 | 1169 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.47 | -36.30 | -93.54 | 2606 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.05 | -4.92 | -49.85 | 276 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -45.77 | -5.46 | -45.86 | 439 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.17 | -26.90 | -81.22 | 1566 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -59.34 | -99.77 | 6417 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.30 | -28.97 | -93.36 | 2537 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.99 | -21.35 | -87.02 | 2095 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.47 | -28.02 | -92.75 | 2160 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.50 | -48.15 | -98.51 | 4054 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.96 | -39.61 | -90.09 | 2197 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.70 | -26.21 | -65.71 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.98 | -18.94 | -68.08 | 1080 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.99 | -17.31 | -87.88 | 1871 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.33 | -46.54 | -98.35 | 4406 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -84.93 | -99.91 | 8005 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -45.36 | -6.06 | -50.25 | 310 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T16:01 | Agent | sell | LABU | 14.93 | -0.29 | rebalance down |
| 2026-12-07T16:01 | ROC + volume · 1h | buy | XRP-USD | 9.06 | — | entry signal |
| 2026-12-07T16:01 | ROC + volume · 1h | buy | BTC-USD | 11.95 | — | entry signal |
| 2026-12-07T16:01 | ROC + volume · 1h | sell | SQQQ | 3.02 | 0.00 | rebalance down |
| 2026-12-07T16:01 | ROC + volume · 1h | sell | META | 3.01 | 0.01 | rebalance down |
| 2026-12-07T16:01 | ADX DI cross · 1h | buy | XRP-USD | 8.01 | — | entry signal |
| 2026-12-07T16:01 | ADX DI cross · 1h | buy | SOL-USD | 8.03 | — | entry signal |
| 2026-12-07T16:01 | ADX DI cross · 1h | buy | ETH-USD | 8.03 | — | entry signal |
| 2026-12-07T16:01 | ADX DI cross · 1h | buy | DOGE-USD | 8.03 | — | entry signal |
| 2026-12-07T16:01 | ADX DI cross · 1h | buy | BTC-USD | 8.03 | — | entry signal |
| 2026-12-07T16:01 | ADX DI cross · 1h | sell | SQQQ | 10.75 | 0.50 | rebalance down |
| 2026-12-07T16:01 | ADX DI cross · 1h | sell | META | 9.52 | 0.03 | rebalance down |
| 2026-12-07T16:01 | ADX DI cross · 1h | sell | GOOGL | 9.95 | -0.04 | rebalance down |
| 2026-12-07T16:01 | ADX DI cross · 1h | sell | AAPL | 9.94 | -0.05 | rebalance down |
| 2026-12-07T15:55 | Agent (rotation) | sell | SOXL | 4.37 | -0.09 | selected signal exited |
| 2026-12-07T15:55 | Opening range 30m | sell | SOXL | 1.81 | -0.04 | target is flat |
| 2026-12-07T15:55 | Opening range 15m | sell | SOXL | 9.99 | -0.21 | target is flat |
| 2026-12-07T15:50 | Agent | sell | TNA | 15.07 | -0.23 | selected signal exited |
| 2026-12-07T15:50 | Connors RSI(2) · 1h | sell | IWM | 18.32 | -0.21 | stop-loss |
| 2026-12-07T15:50 | EMA 20/50 cross · 1h | sell | SPY | 7.75 | -0.11 | stop-loss |
| 2026-12-07T15:50 | Opening range 15m | sell | TQQQ | 1.20 | -0.02 | exit signal |
| 2026-12-07T15:40 | Agent (rotation) | buy | SOXL | 4.46 | — | entry |
| 2026-12-07T15:40 | Agent (rotation) | buy | MSTR | 4.46 | — | entry |
| 2026-12-07T15:40 | Agent (rotation) | sell | PLTR | 7.68 | -0.11 | selected signal exited |
| 2026-12-07T15:40 | Opening range 30m | buy | SOXL | 1.85 | — | entry signal |
| 2026-12-07T15:40 | Opening range 30m | buy | MSTR | 12.97 | — | entry signal |
| 2026-12-07T15:40 | Opening range 30m | sell | PLTR | 14.82 | -0.21 | stop-loss |
| 2026-12-07T15:40 | Opening range 15m | buy | TQQQ | 1.21 | — | entry |
| 2026-12-07T15:40 | Opening range 15m | buy | SOXL | 10.20 | — | entry signal |
| 2026-12-07T15:40 | Opening range 15m | sell | PLTR | 11.41 | -0.16 | stop-loss |
| 2026-12-07T15:30 | MFI reversion · 1h | buy | MSFT | 13.21 | — | entry signal |
| 2026-12-07T15:30 | MFI reversion · 1h | buy | ETHU | 13.21 | — | entry signal |
| 2026-12-07T15:30 | MFI reversion · 1h | buy | BITX | 13.21 | — | entry signal |
| 2026-12-07T15:30 | MFI reversion · 1h | sell | SQQQ | 13.13 | -0.11 | exit signal |
| 2026-12-07T15:30 | Stochastic reversion · 1h | buy | TECL | 1.02 | — | entry signal |
| 2026-12-07T15:30 | Stochastic reversion · 1h | buy | SOXL | 7.52 | — | entry signal |
| 2026-12-07T15:30 | Connors RSI(2) · 1h | buy | LABU | 18.17 | — | entry signal |
| 2026-12-07T15:30 | Connors RSI(2) · 1h | sell | META | 19.24 | 0.72 | exit signal |
| 2026-12-07T15:30 | Keltner breakout · 1h | buy | SQQQ | 17.82 | — | entry signal |
| 2026-12-07T15:30 | Donchian 55/20 · 1h | sell | LABU | 16.70 | 0.25 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 16:05:05.000104+00:00 -> 2026-12-07 16:15:05.000104+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
