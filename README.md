# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T19:35:05.000127+00:00 · 88134 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.43 (-24.57%)

Closed trades 298, win rate 37.2%, fees £7.79, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.08 | -0.01 |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 22.76 | 3.41 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.55 | 16.55 | 0 | — | 14.04 | 4.63 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.55 | 0.61 | -9.11 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.87 | 3.87 | 0 | — | 4.32 | 1.24 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.00 | 0.00 | 257 | 31.9 | 8.14 | 2.68 | -4.07 | 198 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.62 | -2.38 | 0 | — | -1.14 | -0.10 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.20 | -5.59 | 24 |
| 10 | Copy: Insider buying | copy | 96.32 | -3.68 | 75 | 49.3 | 0.96 | 0.33 | -13.91 | 68 |
| 11 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.37 | -4.63 | 50 | 26.0 | -6.47 | -0.78 | -20.12 | 43 |
| 12 | Hold SPY | benchmark | 95.30 | -4.70 | 0 | — | -7.15 | -1.79 | -11.46 | 1 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -7.15 | -5.11 | -7.11 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.03 | -5.97 | 196 | 33.2 | -5.77 | -5.44 | -6.22 | 47 |
| 15 | Agent (rotation) | meta | 92.46 | -7.54 | 301 | 34.6 | -0.74 | -0.10 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.11 | -8.89 | 0 | — | -11.80 | -2.46 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 88.88 | -11.12 | 553 | 36.2 | -1.06 | -0.23 | -10.11 | 517 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.84 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.21 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -20.29 | -5.12 | -20.25 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.57 | -16.43 | 91 | 20.9 | -11.68 | -4.05 | -14.73 | 56 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 80.86 | -19.14 | 24 | 20.8 | -20.06 | -4.73 | -20.50 | 17 |
| 24 | Opening range 15m | breakout | 79.87 | -20.13 | 719 | 33.8 | -12.34 | -3.27 | -18.20 | 675 |
| 25 | Max aggression: 5-day momentum | meta | 78.81 | -21.19 | 30 | 40.0 | -50.80 | -2.04 | -67.33 | 22 |
| 26 | Agent (aggressive) | meta | 78.15 | -21.85 | 135 | 37.0 | -10.13 | -2.64 | -13.17 | 91 |
| 27 | Agent | meta | 75.43 | -24.57 | 298 | 37.2 | -22.23 | -4.93 | -24.28 | 208 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -23.91 | -4.34 | -25.78 | 154 |
| 29 | Max aggression: 1-day momentum | meta | 74.99 | -25.02 | 38 | 28.9 | -52.70 | -3.02 | -63.62 | 35 |
| 30 | Parabolic SAR · 1h | trend | 74.96 | -25.04 | 255 | 30.2 | -26.39 | -5.63 | -27.03 | 185 |
| 31 | Volume breakout · 1h | breakout | 74.76 | -25.24 | 226 | 34.1 | -17.76 | -7.71 | -19.74 | 56 |
| 32 | Ichimoku · 1h | trend | 72.37 | -27.63 | 130 | 16.2 | -24.94 | -6.15 | -25.35 | 95 |
| 33 | Connors RSI(2) · 1h | reversion | 71.99 | -28.01 | 272 | 39.3 | -17.54 | -7.21 | -17.83 | 70 |
| 34 | ADX DI cross · 1h | trend | 71.76 | -28.24 | 308 | 22.1 | -38.36 | -6.68 | -39.83 | 294 |
| 35 | Keltner breakout · 1h | breakout | 71.48 | -28.52 | 169 | 25.4 | -26.94 | -6.05 | -27.34 | 142 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 71.27 | -28.73 | 3 | 0.0 | -20.44 | -2.33 | -30.17 | 1 |
| 37 | Donchian 55/20 · 1h | breakout | 70.05 | -29.95 | 112 | 13.4 | -32.51 | -7.95 | -32.66 | 80 |
| 38 | Daily: Momentum burst | daily | 68.65 | -31.34 | 35 | 17.1 | -34.55 | -4.65 | -34.92 | 28 |
| 39 | Supertrend · 1h | trend | 66.46 | -33.55 | 252 | 21.8 | -36.23 | -6.30 | -36.88 | 213 |
| 40 | Bollinger breakout · 1h | breakout | 66.45 | -33.55 | 243 | 25.5 | -30.71 | -7.42 | -33.42 | 186 |
| 41 | MACD zero-line · 1h | trend | 63.90 | -36.10 | 228 | 21.9 | -32.07 | -7.60 | -34.18 | 185 |
| 42 | RSI momentum · 1h | momentum | 63.81 | -36.19 | 228 | 18.0 | -39.34 | -7.88 | -40.04 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 63.39 | -36.61 | 215 | 20.0 | -34.54 | -6.68 | -36.53 | 179 |
| 44 | OBV trend · 1h | momentum | 62.28 | -37.72 | 381 | 19.2 | -38.43 | -9.14 | -38.48 | 191 |
| 45 | Heikin-Ashi · 1h | trend | 61.55 | -38.45 | 652 | 24.5 | -40.35 | -6.73 | -44.38 | 598 |
| 46 | EMA 20/50 cross · 1h | trend | 61.50 | -38.50 | 155 | 9.0 | -37.55 | -10.04 | -37.55 | 119 |
| 47 | Triple EMA stack · 1h | trend | 60.46 | -39.53 | 201 | 14.4 | -37.63 | -8.83 | -38.27 | 139 |
| 48 | Hold BTC | benchmark | 60.40 | -39.60 | 6 | 0.0 | -44.65 | -5.46 | -52.17 | 1 |
| 49 | Stochastic reversion · 1h | reversion | 59.90 | -40.10 | 492 | 36.8 | -45.11 | -5.00 | -45.29 | 442 |
| 50 | ROC + volume · 1h | momentum | 59.66 | -40.34 | 526 | 27.6 | -35.74 | -6.24 | -36.22 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 58.96 | -41.04 | 350 | 14.3 | -40.45 | -8.11 | -42.29 | 288 |
| 52 | MACD cross · 1h | trend | 54.16 | -45.84 | 564 | 22.3 | -51.65 | -8.28 | -55.71 | 491 |
| 53 | MFI reversion · 1h | reversion | 53.12 | -46.88 | 627 | 31.7 | -44.98 | -6.33 | -47.74 | 199 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.04 | -9.86 | -61.09 | 705 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.56 | -9.97 | -59.64 | 587 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -36.66 | -98.91 | 5295 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.52 | -28.86 | -82.74 | 1357 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.90 | -40.47 | -92.91 | 2294 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.73 | -26.68 | -90.74 | 1843 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.98 | -29.13 | -89.02 | 2164 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.27 | -23.80 | -85.29 | 1793 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.77 | -41.33 | -97.77 | 3322 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.70 | -41.76 | -95.71 | 3177 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.45 | -33.74 | -92.45 | 2147 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.36 | -28.08 | -78.42 | 1478 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -56.62 | -99.76 | 6255 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.18 | -31.42 | -92.19 | 2420 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.50 | -32.70 | -93.51 | 3005 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.13 | -99.77 | 5891 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.23 | -37.14 | -92.25 | 2139 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.05 | -18.53 | -50.05 | 645 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.85 | -21.64 | -79.94 | 1689 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.71 | -10.76 | -60.55 | 1136 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.67 | -46.66 | -96.67 | 3057 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.39 | -4.15 | -43.28 | 219 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -51.87 | -8.19 | -52.44 | 496 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.25 | -55.74 | -99.26 | 5076 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.39 | -21.29 | -69.49 | 1173 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.58 | -37.58 | -93.60 | 2608 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.36 | -4.76 | -47.82 | 268 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -45.76 | -5.50 | -45.99 | 451 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.68 | -27.61 | -81.69 | 1570 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -61.98 | -99.77 | 6407 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.32 | -29.77 | -93.36 | 2521 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.83 | -21.43 | -86.90 | 2070 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.52 | -28.64 | -92.70 | 2160 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.47 | -48.99 | -98.49 | 4033 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.31 | -41.89 | -90.31 | 2208 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.61 | -26.59 | -65.63 | 747 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.97 | -19.24 | -67.97 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.03 | -17.59 | -87.76 | 1855 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.33 | -47.96 | -98.33 | 4395 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -93.31 | -99.91 | 8018 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.43 | -5.63 | -47.39 | 307 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T19:35 | Agent (aggressive) | buy | LABU | 39.09 | — | following Stochastic reversion, Connors RSI(2), Bollinger reversion |
| 2026-12-07T19:35 | Agent | buy | LABU | 15.09 | — | following Stochastic reversion, Connors RSI(2), Bollinger reversion |
| 2026-12-07T19:35 | Agent | sell | TNA | 14.91 | -0.17 | selected signal exited |
| 2026-12-07T19:30 | OBV trend · 1h | buy | SQQQ | 15.57 | — | entry signal |
| 2026-12-07T19:30 | MACD cross · 1h | buy | MSTR | 7.47 | — | entry signal |
| 2026-12-07T19:30 | MACD cross · 1h | sell | SQQQ | 3.04 | 0.26 | rebalance down |
| 2026-12-07T19:30 | MACD cross · 1h | sell | AAPL | 4.43 | -0.02 | rebalance down |
| 2026-12-07T19:30 | EMA 20/50 cross · 1h | buy | SQQQ | 6.84 | — | entry signal |
| 2026-12-07T19:15 | EMA 20/50 cross · 1h | buy | ETH-USD | 3.34 | — | rebalance up |
| 2026-12-07T19:15 | EMA 20/50 cross · 1h | sell | SOL-USD | 6.64 | -0.31 | stop-loss |
| 2026-12-07T19:11 | MFI reversion · 1h | buy | ETHU | 2.76 | — | rebalance up |
| 2026-12-07T19:11 | MFI reversion · 1h | buy | BITX | 2.82 | — | rebalance up |
| 2026-12-07T19:11 | MFI reversion · 1h | sell | PLTR | 5.94 | -0.00 | target is flat |
| 2026-12-07T19:00 | OBV trend · 1h | buy | XRP-USD | 15.58 | — | entry signal |
| 2026-12-07T19:00 | ROC + volume · 1h | sell | XRP-USD | 14.94 | -0.12 | exit signal |
| 2026-12-07T19:00 | Supertrend · 1h | sell | SOL-USD | 8.11 | -0.08 | exit signal |
| 2026-12-07T18:55 | ROC + volume · 1h | buy | META | 2.85 | — | rebalance up |
| 2026-12-07T18:40 | Day trade: Stocks in Play ORB | sell | SQQQ | 23.28 | -0.31 | target is flat |
| 2026-12-07T18:30 | MFI reversion · 1h | buy | PLTR | 5.94 | — | entry signal |
| 2026-12-07T18:30 | MFI reversion · 1h | sell | ETHU | 2.83 | 0.07 | rebalance down |
| 2026-12-07T18:30 | MFI reversion · 1h | sell | BITX | 3.11 | 0.14 | rebalance down |
| 2026-12-07T18:30 | Stochastic reversion · 1h | buy | QQQ | 1.73 | — | entry signal |
| 2026-12-07T18:30 | Stochastic reversion · 1h | buy | ETHU | 3.76 | — | entry signal |
| 2026-12-07T18:30 | Stochastic reversion · 1h | buy | AMD | 3.76 | — | entry signal |
| 2026-12-07T18:30 | Stochastic reversion · 1h | sell | SOXL | 3.70 | -0.03 | rebalance down |
| 2026-12-07T18:30 | Stochastic reversion · 1h | sell | COIN | 5.55 | 0.35 | exit signal |
| 2026-12-07T18:30 | ADX DI cross · 1h | sell | GOOGL | 8.03 | -0.03 | exit signal |
| 2026-12-07T18:30 | Supertrend · 1h | buy | COIN | 9.57 | — | entry signal |
| 2026-12-07T18:25 | Agent (rotation) | buy | MSTR | 4.43 | — | entry |
| 2026-12-07T18:25 | ROC + volume · 1h | buy | SQQQ | 3.00 | — | rebalance up |
| 2026-12-07T18:25 | Opening range 30m | buy | MSTR | 10.19 | — | entry signal |
| 2026-12-07T18:25 | Opening range 30m | buy | ETHU | 5.48 | — | rebalance up |
| 2026-12-07T18:25 | Opening range 30m | sell | COIN | 5.22 | 0.16 | rebalance down |
| 2026-12-07T18:25 | Opening range 30m | sell | BITX | 5.49 | 0.20 | rebalance down |
| 2026-12-07T18:25 | Opening range 30m | sell | AMD | 4.96 | -0.01 | rebalance down |
| 2026-12-07T18:16 | Opening range 15m | buy | MSTR | 9.16 | — | entry signal |
| 2026-12-07T18:16 | Opening range 15m | buy | ETHU | 4.91 | — | rebalance up |
| 2026-12-07T18:16 | Opening range 15m | sell | COIN | 4.64 | 0.14 | rebalance down |
| 2026-12-07T18:16 | Opening range 15m | sell | BITX | 4.83 | 0.10 | rebalance down |
| 2026-12-07T18:16 | Opening range 15m | sell | AMD | 4.60 | -0.01 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 19:35:05.000127+00:00 -> 2026-12-07 19:45:05.000127+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
