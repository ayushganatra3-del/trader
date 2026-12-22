# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T18:30:05.000134+00:00 · 109027 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.60 (-23.40%)

Closed trades 366, win rate 40.2%, fees £9.06, max drawdown -26.28%.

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

Today: 34377 decisions in 3297 calls, $0.4315 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T18:30 | 12 / 14 / 4 | AMD 19%, SOXL 16%, TECL 16% |  |
| Breezy | 2026-12-22T18:30 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-22T18:30 | 8 / 21 / 1 | MSTR 76% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.65 | 19.65 | 0 | — | 7.44 | 2.52 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.45 | 5.45 | 38 | 55.3 | 3.51 | 0.69 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.38 | -0.14 | -10.18 | 0 |
| 5 | Gap and go | momentum | 103.02 | 3.02 | 311 | 35.7 | 12.34 | 3.53 | -4.07 | 219 |
| 6 | Copy: Insider buying | copy | 102.42 | 2.42 | 90 | 45.6 | 16.57 | 2.27 | -13.58 | 68 |
| 7 | Three white soldiers · 1h | momentum | 101.52 | 1.52 | 37 | 29.7 | 5.87 | 1.49 | -3.43 | 20 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.24 | 0.24 | 0 | — | 0.48 | 0.24 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.89 | -2.11 | 0 | — | -5.97 | -1.28 | -11.00 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.54 | -4.46 | 236 | 34.7 | -4.62 | -3.21 | -6.78 | 38 |
| 13 | Agent (rotation) | meta | 95.34 | -4.66 | 394 | 35.3 | -3.03 | -0.70 | -9.40 | 246 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 93.77 | -6.23 | 0 | — | -6.88 | -1.23 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.19 | -7.81 | 60 | 25.0 | -12.22 | -1.61 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.27 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.13 | -15.87 | 107 | 22.4 | -6.99 | -1.99 | -12.40 | 54 |
| 20 | Opening range 30m | breakout | 83.90 | -16.09 | 665 | 35.9 | -8.21 | -2.35 | -10.11 | 496 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.94 | -1.27 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.39 | -18.61 | 171 | 42.1 | -3.98 | -0.98 | -10.59 | 82 |
| 23 | Trend pullback · 1h | trend | 80.51 | -19.49 | 150 | 20.7 | -12.60 | -4.95 | -13.00 | 33 |
| 24 | Daily: Bullish score | daily | 80.15 | -19.85 | 28 | 21.4 | -13.32 | -3.39 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.96 | -22.04 | 3 | 0.0 | -11.96 | -1.11 | -27.46 | 1 |
| 26 | Agent | meta | 76.60 | -23.40 | 366 | 40.2 | -18.26 | -3.79 | -23.03 | 196 |
| 27 | Opening range 15m | breakout | 74.30 | -25.70 | 859 | 34.0 | -17.23 | -4.60 | -18.24 | 650 |
| 28 | Parabolic SAR · 1h | trend | 72.57 | -27.43 | 302 | 29.1 | -30.35 | -5.21 | -34.25 | 189 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -22.60 | -4.02 | -23.90 | 128 |
| 30 | Volume breakout · 1h | breakout | 72.32 | -27.68 | 272 | 35.3 | -14.21 | -5.73 | -15.97 | 58 |
| 31 | Keltner breakout · 1h | breakout | 70.77 | -29.23 | 210 | 28.6 | -23.11 | -4.74 | -29.45 | 152 |
| 32 | ADX DI cross · 1h | trend | 69.36 | -30.64 | 371 | 21.6 | -36.50 | -5.51 | -40.36 | 298 |
| 33 | Connors RSI(2) · 1h | reversion | 69.20 | -30.80 | 318 | 39.3 | -14.90 | -7.16 | -15.61 | 91 |
| 34 | Ichimoku · 1h | trend | 67.79 | -32.21 | 148 | 14.9 | -22.76 | -5.40 | -23.36 | 94 |
| 35 | Donchian 55/20 · 1h | breakout | 66.96 | -33.04 | 131 | 13.7 | -28.25 | -6.97 | -29.01 | 88 |
| 36 | Bollinger breakout · 1h | breakout | 66.82 | -33.18 | 292 | 28.4 | -26.22 | -4.97 | -32.89 | 195 |
| 37 | MACD zero-line · 1h | trend | 66.67 | -33.33 | 269 | 27.1 | -20.83 | -3.97 | -27.15 | 171 |
| 38 | Daily: Momentum burst | daily | 65.54 | -34.47 | 41 | 14.6 | -36.09 | -4.62 | -38.31 | 36 |
| 39 | Supertrend · 1h | trend | 65.41 | -34.59 | 292 | 25.0 | -30.97 | -4.93 | -34.55 | 199 |
| 40 | RSI momentum · 1h | momentum | 64.15 | -35.85 | 267 | 19.1 | -30.96 | -5.74 | -35.56 | 177 |
| 41 | Donchian 20/10 · 1h | breakout | 63.61 | -36.39 | 257 | 23.0 | -30.65 | -5.29 | -35.53 | 179 |
| 42 | Max aggression: 1-day momentum | meta | 62.01 | -37.99 | 47 | 29.8 | -27.46 | -0.74 | -55.29 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 61.01 | -38.99 | 181 | 11.0 | -27.02 | -5.45 | -30.41 | 112 |
| 44 | Stochastic reversion · 1h | reversion | 60.88 | -39.12 | 614 | 38.3 | -37.50 | -3.77 | -41.84 | 438 |
| 45 | Heikin-Ashi · 1h | trend | 59.60 | -40.40 | 784 | 26.1 | -35.51 | -5.16 | -39.22 | 591 |
| 46 | Hold BTC | benchmark | 57.96 | -42.04 | 7 | 14.3 | -46.74 | -5.26 | -51.53 | 1 |
| 47 | ROC + volume · 1h | momentum | 57.95 | -42.05 | 630 | 28.9 | -34.17 | -5.26 | -39.87 | 315 |
| 48 | Triple EMA stack · 1h | trend | 57.20 | -42.80 | 244 | 15.6 | -31.67 | -6.40 | -34.46 | 150 |
| 49 | Max aggression: 5-day momentum ⏸ | meta | 55.95 | -44.05 | 38 | 34.2 | -58.87 | -2.32 | -67.77 | 24 |
| 50 | EMA 9/21 cross · 1h | trend | 55.70 | -44.30 | 401 | 14.7 | -34.92 | -6.03 | -39.14 | 281 |
| 51 | OBV trend · 1h | momentum | 55.09 | -44.91 | 472 | 20.1 | -40.33 | -8.52 | -41.88 | 208 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.67 | -8.85 | -61.84 | 655 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.79 | -9.16 | -58.52 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -34.60 | -98.94 | 5359 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.03 | -26.09 | -84.03 | 1337 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.38 | -36.84 | -92.38 | 2220 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.67 | -24.96 | -89.71 | 1803 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.93 | -28.61 | -88.93 | 2114 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.85 | -21.80 | -81.87 | 1728 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.54 | -39.03 | -97.54 | 3260 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.61 | -38.92 | -95.61 | 3168 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.00 | -31.54 | -92.00 | 2178 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.41 | -27.04 | -77.45 | 1464 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -49.49 | -99.74 | 6170 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.94 | -6.72 | -52.69 | 481 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.27 | -28.57 | -91.28 | 2353 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.06 | -32.12 | -93.06 | 2968 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -57.44 | -99.77 | 5798 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.35 | -36.83 | -92.36 | 2095 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.29 | -23.15 | -53.36 | 656 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.61 | -26.04 | -84.62 | 1850 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.35 | -9.29 | -58.45 | 1131 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.14 | -44.54 | -96.15 | 3017 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.05 | -4.76 | -43.66 | 213 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -44.89 | -6.09 | -49.56 | 480 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -51.26 | -99.19 | 4981 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.83 | -20.16 | -68.90 | 1207 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.75 | -37.55 | -93.76 | 2591 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.94 | -4.45 | -42.53 | 422 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.62 | -4.28 | -46.16 | 270 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.78 | -30.09 | -82.78 | 1541 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.37 | -99.74 | 6228 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.76 | -28.31 | -92.82 | 2464 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.05 | -22.44 | -87.16 | 1961 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.81 | -27.90 | -91.87 | 2099 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -46.82 | -98.44 | 3963 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -91.03 | -42.44 | -91.05 | 2232 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.66 | -29.34 | -66.70 | 803 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -65.18 | -16.86 | -65.18 | 1068 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.60 | -16.88 | -87.81 | 1854 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -44.81 | -98.32 | 4300 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -99.64 | -99.90 | 7788 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.80 | -4.62 | -42.06 | 196 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.05 | -5.39 | -47.96 | 275 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T18:30 | Agent | sell | AMZN | 15.32 | 0.02 | selected signal exited |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | TQQQ | 5.02 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | TNA | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | TECL | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | SOXL | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | QQQ | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | NVDA | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | IWM | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | ETHU | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | buy | AMD | 5.08 | — | entry signal |
| 2026-12-22T18:30 | Stochastic reversion · 1h | sell | XRP-USD | 9.86 | -0.12 | rebalance down |
| 2026-12-22T18:30 | Stochastic reversion · 1h | sell | LABU | 9.97 | -0.14 | rebalance down |
| 2026-12-22T18:30 | Stochastic reversion · 1h | sell | ETH-USD | 10.06 | 0.01 | rebalance down |
| 2026-12-22T18:30 | Connors RSI(2) · 1h | buy | GOOGL | 11.52 | — | entry |
| 2026-12-22T18:30 | Connors RSI(2) · 1h | sell | TSLA | 11.52 | 0.03 | exit signal |
| 2026-12-22T18:30 | Opening range 30m | buy | TSLA | 20.98 | — | entry signal |
| 2026-12-22T18:30 | Opening range 30m | buy | GOOGL | 20.98 | — | entry signal |
| 2026-12-22T18:27 | Copy: Insider buying | buy | NNI | 12.81 | — | entry |
| 2026-12-22T18:27 | Copy: Insider buying | buy | KNOP | 9.07 | — | rebalance up |
| 2026-12-22T18:27 | Copy: Insider buying | sell | SKYD | 16.28 | 2.89 | target is flat |
| 2026-12-22T18:27 | Copy: Insider buying | sell | NMM | 12.77 | -0.04 | target is flat |
| 2026-12-22T18:25 | Agent (aggressive) | sell | SOXL | 40.89 | 0.45 | selected signal exited |
| 2026-12-22T18:25 | Agent | sell | SOXL | 15.46 | 0.17 | selected signal exited |
| 2026-12-22T18:25 | Opening range 15m | buy | SQQQ | 3.73 | — | rebalance up |
| 2026-12-22T18:25 | Opening range 15m | buy | GOOGL | 18.58 | — | entry signal |
| 2026-12-22T18:10 | Agent | sell | BITX | 15.24 | -0.04 | selected signal exited |
| 2026-12-22T18:05 | Agent (rotation) | sell | SQQQ | 7.92 | -0.06 | selected signal exited |
| 2026-12-22T18:05 | Agent (aggressive) | sell | BITX | 40.49 | 0.07 | selected signal exited |
| 2026-12-22T18:05 | Gap and go | sell | SQQQ | 25.86 | 0.13 | stop-loss |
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

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
