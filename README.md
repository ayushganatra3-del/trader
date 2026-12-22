# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T18:01:05.000141+00:00 · 108998 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.42 (-23.58%)

Closed trades 363, win rate 39.9%, fees £9.04, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.29 | -0.00 |
| BITX | 15.28 | -0.01 |
| SOXL | 15.28 | -0.01 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-22 | NNI 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12%, JUSH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 31758 decisions in 3210 calls, $0.4010 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T18:01 | 7 / 15 / 8 | cash |  |
| Breezy | 2026-12-22T18:01 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-22T18:01 | 4 / 26 / 0 | COIN 55% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 2.66 | +12.17% | 10 |
| MFI reversion | BITX | 2.58 | +12.65% | 5 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |
| CCI reversion | AMZN | 2.10 | +1.81% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.57 | 19.57 | 0 | — | 7.37 | 2.49 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.24 | 6.24 | 38 | 55.3 | 4.26 | 0.79 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.24 | -0.14 | -10.18 | 0 |
| 5 | Gap and go | momentum | 103.15 | 3.15 | 310 | 35.5 | 12.47 | 3.56 | -4.07 | 219 |
| 6 | Copy: Insider buying | copy | 101.97 | 1.97 | 88 | 45.5 | 15.97 | 2.20 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.61 | 1.61 | 0 | — | 2.59 | 0.65 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 101.52 | 1.52 | 37 | 29.7 | 5.87 | 1.49 | -3.43 | 20 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.73 | -2.27 | 0 | — | -5.95 | -1.32 | -11.00 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.54 | -4.46 | 236 | 34.7 | -4.62 | -3.21 | -6.78 | 38 |
| 13 | Agent (rotation) | meta | 95.38 | -4.62 | 393 | 35.4 | -3.00 | -0.69 | -9.40 | 246 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 93.79 | -6.21 | 0 | — | -6.87 | -1.23 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.89 | -7.12 | 60 | 25.0 | -11.58 | -1.50 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.27 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.13 | -15.87 | 107 | 22.4 | -7.28 | -2.08 | -12.68 | 55 |
| 20 | Opening range 30m | breakout | 84.10 | -15.90 | 665 | 35.9 | -8.00 | -2.30 | -10.11 | 494 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.70 | -1.27 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.83 | -19.17 | 169 | 41.4 | -4.76 | -1.22 | -10.59 | 83 |
| 23 | Trend pullback · 1h | trend | 80.47 | -19.53 | 150 | 20.7 | -12.65 | -4.97 | -13.00 | 33 |
| 24 | Daily: Bullish score | daily | 80.08 | -19.91 | 28 | 21.4 | -13.40 | -3.41 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.67 | -22.33 | 3 | 0.0 | -12.18 | -1.15 | -27.46 | 1 |
| 26 | Agent | meta | 76.42 | -23.58 | 363 | 39.9 | -18.56 | -3.87 | -23.03 | 197 |
| 27 | Opening range 15m | breakout | 74.34 | -25.66 | 859 | 34.0 | -17.17 | -4.58 | -18.24 | 649 |
| 28 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -23.05 | -4.10 | -24.34 | 131 |
| 29 | Parabolic SAR · 1h | trend | 72.41 | -27.59 | 302 | 29.1 | -30.52 | -5.22 | -34.25 | 189 |
| 30 | Volume breakout · 1h | breakout | 72.28 | -27.72 | 272 | 35.3 | -14.27 | -5.74 | -15.97 | 58 |
| 31 | Keltner breakout · 1h | breakout | 70.66 | -29.34 | 210 | 28.6 | -22.99 | -4.66 | -29.56 | 151 |
| 32 | ADX DI cross · 1h | trend | 69.19 | -30.81 | 371 | 21.6 | -36.61 | -5.53 | -40.33 | 297 |
| 33 | Connors RSI(2) · 1h | reversion | 68.91 | -31.09 | 317 | 39.1 | -15.27 | -7.29 | -15.61 | 91 |
| 34 | Ichimoku · 1h | trend | 67.62 | -32.38 | 148 | 14.9 | -23.01 | -5.42 | -23.36 | 94 |
| 35 | Bollinger breakout · 1h | breakout | 66.77 | -33.23 | 292 | 28.4 | -26.29 | -4.98 | -32.89 | 195 |
| 36 | Donchian 55/20 · 1h | breakout | 66.77 | -33.23 | 131 | 13.7 | -28.50 | -7.00 | -29.01 | 88 |
| 37 | MACD zero-line · 1h | trend | 66.61 | -33.39 | 269 | 27.1 | -20.90 | -3.98 | -27.13 | 171 |
| 38 | Supertrend · 1h | trend | 65.31 | -34.69 | 292 | 25.0 | -32.22 | -5.16 | -35.23 | 201 |
| 39 | Daily: Momentum burst | daily | 65.13 | -34.87 | 41 | 14.6 | -36.54 | -4.67 | -38.38 | 36 |
| 40 | RSI momentum · 1h | momentum | 63.99 | -36.01 | 267 | 19.1 | -31.23 | -5.77 | -35.56 | 177 |
| 41 | Donchian 20/10 · 1h | breakout | 63.46 | -36.54 | 257 | 23.0 | -30.85 | -5.32 | -35.53 | 179 |
| 42 | Max aggression: 1-day momentum | meta | 62.48 | -37.52 | 47 | 29.8 | -26.94 | -0.71 | -55.29 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 60.83 | -39.16 | 181 | 11.0 | -27.29 | -5.48 | -30.41 | 112 |
| 44 | Stochastic reversion · 1h | reversion | 60.65 | -39.35 | 614 | 38.3 | -37.83 | -3.82 | -41.89 | 430 |
| 45 | Heikin-Ashi · 1h | trend | 59.73 | -40.27 | 784 | 26.1 | -35.38 | -5.14 | -39.22 | 591 |
| 46 | ROC + volume · 1h | momentum | 57.84 | -42.16 | 630 | 28.9 | -34.54 | -5.32 | -39.91 | 315 |
| 47 | Hold BTC | benchmark | 57.80 | -42.20 | 7 | 14.3 | -46.71 | -5.29 | -51.53 | 1 |
| 48 | Triple EMA stack · 1h | trend | 57.05 | -42.95 | 244 | 15.6 | -31.90 | -6.43 | -34.46 | 150 |
| 49 | Max aggression: 5-day momentum ⏸ | meta | 55.95 | -44.05 | 38 | 34.2 | -59.10 | -2.34 | -67.77 | 24 |
| 50 | EMA 9/21 cross · 1h | trend | 55.53 | -44.47 | 401 | 14.7 | -35.14 | -6.05 | -39.11 | 281 |
| 51 | OBV trend · 1h | momentum | 54.96 | -45.04 | 472 | 20.1 | -40.49 | -8.54 | -41.88 | 208 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.39 | -9.02 | -62.51 | 661 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.22 | -9.26 | -58.80 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -34.60 | -98.95 | 5374 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.01 | -26.10 | -84.03 | 1336 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.37 | -36.75 | -92.37 | 2218 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.77 | -24.98 | -89.79 | 1803 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.90 | -28.59 | -88.92 | 2109 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.83 | -21.77 | -81.86 | 1728 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.54 | -39.05 | -97.54 | 3248 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.62 | -39.00 | -95.62 | 3173 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.97 | -31.45 | -91.97 | 2177 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.50 | -27.19 | -77.54 | 1465 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -49.61 | -99.74 | 6161 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.10 | -6.75 | -52.69 | 481 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.27 | -28.56 | -91.27 | 2346 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.06 | -32.11 | -93.06 | 2968 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -57.71 | -99.77 | 5797 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.37 | -36.89 | -92.37 | 2090 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.44 | -23.17 | -53.44 | 653 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.64 | -26.06 | -84.64 | 1854 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.23 | -9.27 | -58.43 | 1130 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.15 | -44.65 | -96.15 | 3016 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -41.42 | -5.03 | -42.29 | 213 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.73 | -6.25 | -49.85 | 481 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -51.41 | -99.19 | 4982 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.02 | -20.26 | -69.08 | 1206 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.75 | -37.56 | -93.76 | 2582 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.01 | -4.46 | -42.56 | 417 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.71 | -4.29 | -46.16 | 270 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.76 | -30.07 | -82.78 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.42 | -99.74 | 6240 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.85 | -28.41 | -92.87 | 2467 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.03 | -22.52 | -87.11 | 1973 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.84 | -27.97 | -91.87 | 2113 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -46.83 | -98.43 | 3965 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -91.12 | -42.35 | -91.12 | 2225 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.67 | -29.39 | -66.67 | 801 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -65.08 | -16.83 | -65.08 | 1067 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.68 | -16.96 | -87.84 | 1860 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -44.82 | -98.32 | 4301 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -99.86 | -99.90 | 7789 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -35.04 | -4.66 | -42.06 | 196 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.31 | -5.42 | -48.05 | 276 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T18:00 | Agent (rotation) | sell | SQQQ | 31.61 | -0.14 | rebalance down |
| 2026-12-22T18:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | SQQQ | 113.47 | -0.88 | target is flat |
| 2026-12-22T18:00 | Agent (aggressive) | buy | BITX | 40.42 | — | following MFI reversion, RSI(14) reversion |
| 2026-12-22T18:00 | Agent | buy | BITX | 15.29 | — | following MFI reversion, RSI(14) reversion |
| 2026-12-22T17:45 | Agent | buy | AMZN | 15.30 | — | following CCI reversion |
| 2026-12-22T17:30 | Agent (rotation) | buy | SQQQ | 31.77 | — | rebalance up |
| 2026-12-22T17:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | SQQQ | 114.35 | — | entry |
| 2026-12-22T17:30 | Volume breakout · 1h | sell | AAPL | 18.00 | -0.05 | exit signal |
| 2026-12-22T17:30 | Donchian 20/10 · 1h | buy | TSLA | 4.52 | — | rebalance up |
| 2026-12-22T17:30 | Donchian 20/10 · 1h | buy | PLTR | 3.90 | — | rebalance up |
| 2026-12-22T17:30 | Donchian 20/10 · 1h | buy | MSFT | 3.83 | — | rebalance up |
| 2026-12-22T17:30 | Donchian 20/10 · 1h | buy | META | 4.02 | — | rebalance up |
| 2026-12-22T17:30 | Donchian 20/10 · 1h | buy | GOOGL | 4.05 | — | rebalance up |
| 2026-12-22T17:30 | Donchian 20/10 · 1h | buy | AMZN | 5.14 | — | rebalance up |
| 2026-12-22T17:30 | Donchian 20/10 · 1h | buy | AAPL | 4.29 | — | rebalance up |
| 2026-12-22T17:30 | Donchian 20/10 · 1h | sell | UPRO | 3.89 | 0.20 | exit signal |
| 2026-12-22T17:30 | Donchian 20/10 · 1h | sell | TNA | 3.97 | 0.01 | exit signal |
| 2026-12-22T17:30 | Donchian 20/10 · 1h | sell | SPY | 3.79 | 0.05 | exit signal |
| 2026-12-22T17:30 | RSI momentum · 1h | sell | NVDA | 3.21 | 0.01 | exit signal |
| 2026-12-22T17:30 | RSI momentum · 1h | sell | COIN | 3.52 | -0.13 | exit signal |
| 2026-12-22T17:30 | ROC + volume · 1h | buy | MSFT | 5.72 | — | rebalance up |
| 2026-12-22T17:30 | ROC + volume · 1h | buy | META | 6.16 | — | rebalance up |
| 2026-12-22T17:30 | ROC + volume · 1h | buy | GOOGL | 5.76 | — | rebalance up |
| 2026-12-22T17:30 | ROC + volume · 1h | buy | AMZN | 5.72 | — | rebalance up |
| 2026-12-22T17:30 | ROC + volume · 1h | buy | AAPL | 5.76 | — | rebalance up |
| 2026-12-22T17:30 | ROC + volume · 1h | sell | SPY | 5.82 | -0.02 | exit signal |
| 2026-12-22T17:30 | ROC + volume · 1h | sell | PLTR | 5.79 | 0.14 | stop-loss |
| 2026-12-22T17:30 | Heikin-Ashi · 1h | sell | BITX | 14.74 | -0.25 | exit signal |
| 2026-12-22T17:30 | Heikin-Ashi · 1h | sell | AMZN | 14.97 | 0.07 | exit signal |
| 2026-12-22T17:30 | ADX DI cross · 1h | buy | UPRO | 4.14 | — | rebalance up |
| 2026-12-22T17:30 | ADX DI cross · 1h | buy | TSLA | 4.18 | — | rebalance up |
| 2026-12-22T17:30 | ADX DI cross · 1h | buy | SPY | 4.21 | — | rebalance up |
| 2026-12-22T17:30 | ADX DI cross · 1h | buy | PLTR | 4.00 | — | rebalance up |
| 2026-12-22T17:30 | ADX DI cross · 1h | buy | MSFT | 4.12 | — | rebalance up |
| 2026-12-22T17:30 | ADX DI cross · 1h | buy | META | 4.11 | — | rebalance up |
| 2026-12-22T17:30 | ADX DI cross · 1h | buy | IWM | 4.25 | — | rebalance up |
| 2026-12-22T17:30 | ADX DI cross · 1h | buy | GOOGL | 4.13 | — | rebalance up |
| 2026-12-22T17:30 | ADX DI cross · 1h | sell | TNA | 3.46 | 0.04 | exit signal |
| 2026-12-22T17:30 | ADX DI cross · 1h | sell | TECL | 3.42 | -0.00 | exit signal |
| 2026-12-22T17:30 | ADX DI cross · 1h | sell | NVDA | 3.43 | 0.25 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
