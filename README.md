# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T20:05:05.000114+00:00 · 88153 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.50 (-24.50%)

Closed trades 298, win rate 37.2%, fees £7.80, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.16 | +0.07 |
| TNA | 15.09 | -0.01 |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 23.60 | 3.53 | -7.99 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.59 | 16.59 | 0 | — | 14.22 | 4.69 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.55 | 0.61 | -9.11 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.90 | 3.90 | 0 | — | 4.30 | 1.24 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.00 | 0.00 | 257 | 31.9 | 8.14 | 2.68 | -4.07 | 198 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.62 | -2.38 | 0 | — | -1.14 | -0.10 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.20 | -5.59 | 24 |
| 10 | Copy: Insider buying | copy | 96.29 | -3.71 | 75 | 49.3 | 0.91 | 0.33 | -13.91 | 68 |
| 11 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.37 | -4.63 | 50 | 26.0 | -6.47 | -0.78 | -20.12 | 43 |
| 12 | Hold SPY | benchmark | 95.32 | -4.68 | 0 | — | -7.15 | -1.79 | -11.46 | 1 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.39 | -4.56 | -6.77 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.03 | -5.97 | 196 | 33.2 | -5.77 | -5.44 | -6.22 | 47 |
| 15 | Agent (rotation) | meta | 92.52 | -7.48 | 301 | 34.6 | -0.70 | -0.09 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.97 | -9.03 | 0 | — | -11.93 | -2.49 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 88.90 | -11.10 | 553 | 36.2 | -0.50 | -0.06 | -10.11 | 515 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.82 | -7.76 | -11.53 | 20 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.21 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.27 | -4.55 | -19.35 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.57 | -16.43 | 91 | 20.9 | -13.34 | -4.45 | -16.33 | 58 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 80.93 | -19.07 | 24 | 20.8 | -16.96 | -4.08 | -17.66 | 17 |
| 24 | Opening range 15m | breakout | 79.88 | -20.12 | 719 | 33.8 | -11.74 | -3.08 | -18.20 | 671 |
| 25 | Max aggression: 5-day momentum | meta | 78.82 | -21.18 | 30 | 40.0 | -50.79 | -2.04 | -67.33 | 22 |
| 26 | Agent (aggressive) | meta | 78.36 | -21.64 | 135 | 37.0 | -9.89 | -2.58 | -13.17 | 91 |
| 27 | Agent | meta | 75.50 | -24.50 | 298 | 37.2 | -21.90 | -4.83 | -24.27 | 210 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.14 | -4.40 | -25.97 | 153 |
| 29 | Parabolic SAR · 1h | trend | 75.01 | -24.99 | 255 | 30.2 | -26.34 | -5.62 | -27.03 | 185 |
| 30 | Max aggression: 1-day momentum | meta | 75.00 | -25.00 | 38 | 28.9 | -52.69 | -3.02 | -63.62 | 35 |
| 31 | Volume breakout · 1h | breakout | 74.76 | -25.24 | 226 | 34.1 | -17.85 | -7.76 | -19.83 | 56 |
| 32 | Ichimoku · 1h | trend | 72.37 | -27.63 | 130 | 16.2 | -25.07 | -6.18 | -25.57 | 96 |
| 33 | Connors RSI(2) · 1h | reversion | 72.05 | -27.95 | 272 | 39.3 | -17.46 | -7.22 | -17.83 | 70 |
| 34 | ADX DI cross · 1h | trend | 71.84 | -28.16 | 308 | 22.1 | -37.37 | -6.42 | -38.95 | 291 |
| 35 | Keltner breakout · 1h | breakout | 71.48 | -28.52 | 169 | 25.4 | -26.62 | -5.95 | -27.36 | 138 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 71.08 | -28.92 | 3 | 0.0 | -20.88 | -2.39 | -30.17 | 1 |
| 37 | Donchian 55/20 · 1h | breakout | 70.03 | -29.97 | 112 | 13.4 | -32.53 | -7.95 | -32.66 | 80 |
| 38 | Daily: Momentum burst | daily | 68.75 | -31.25 | 35 | 17.1 | -33.73 | -4.51 | -34.10 | 28 |
| 39 | Supertrend · 1h | trend | 66.55 | -33.45 | 252 | 21.8 | -36.95 | -6.32 | -37.91 | 209 |
| 40 | Bollinger breakout · 1h | breakout | 66.45 | -33.55 | 243 | 25.5 | -30.86 | -7.48 | -33.43 | 186 |
| 41 | RSI momentum · 1h | momentum | 63.91 | -36.09 | 228 | 18.0 | -39.36 | -7.89 | -40.16 | 184 |
| 42 | MACD zero-line · 1h | trend | 63.90 | -36.10 | 228 | 21.9 | -32.01 | -7.51 | -34.12 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 63.38 | -36.62 | 215 | 20.0 | -34.96 | -6.74 | -36.92 | 177 |
| 44 | OBV trend · 1h | momentum | 62.23 | -37.77 | 381 | 19.2 | -38.56 | -9.03 | -38.58 | 193 |
| 45 | Heikin-Ashi · 1h | trend | 61.59 | -38.41 | 652 | 24.5 | -41.59 | -7.09 | -44.77 | 595 |
| 46 | EMA 20/50 cross · 1h | trend | 61.56 | -38.44 | 155 | 9.0 | -36.47 | -9.48 | -36.54 | 118 |
| 47 | Hold BTC | benchmark | 60.56 | -39.44 | 6 | 0.0 | -44.42 | -5.43 | -52.10 | 1 |
| 48 | Triple EMA stack · 1h | trend | 60.46 | -39.54 | 202 | 14.4 | -38.48 | -8.96 | -39.11 | 141 |
| 49 | Stochastic reversion · 1h | reversion | 59.88 | -40.12 | 492 | 36.8 | -44.14 | -4.82 | -44.47 | 441 |
| 50 | ROC + volume · 1h | momentum | 59.67 | -40.34 | 526 | 27.6 | -35.69 | -6.23 | -36.17 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 59.06 | -40.94 | 350 | 14.3 | -38.99 | -7.83 | -40.97 | 287 |
| 52 | MACD cross · 1h | trend | 54.18 | -45.82 | 564 | 22.3 | -52.37 | -8.45 | -56.38 | 487 |
| 53 | MFI reversion · 1h | reversion | 53.36 | -46.64 | 627 | 31.7 | -45.38 | -6.31 | -48.36 | 198 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.63 | -9.54 | -59.76 | 691 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.49 | -9.96 | -59.63 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -36.68 | -98.90 | 5287 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.47 | -28.82 | -82.69 | 1348 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.91 | -40.48 | -92.91 | 2298 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.71 | -26.66 | -90.73 | 1843 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.94 | -29.10 | -88.97 | 2154 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.23 | -23.82 | -85.25 | 1798 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.77 | -41.47 | -97.77 | 3321 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.68 | -41.62 | -95.68 | 3183 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.36 | -33.80 | -92.36 | 2139 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.36 | -28.00 | -78.39 | 1477 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -56.64 | -99.76 | 6258 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.20 | -31.44 | -92.20 | 2421 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.50 | -32.71 | -93.51 | 3003 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.19 | -99.78 | 5898 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.25 | -37.21 | -92.26 | 2129 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.03 | -18.51 | -50.03 | 644 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.85 | -21.64 | -79.94 | 1689 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.45 | -11.10 | -61.24 | 1132 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.67 | -46.82 | -96.67 | 3059 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.27 | -4.23 | -38.04 | 190 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -51.72 | -8.16 | -52.39 | 495 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.25 | -55.74 | -99.26 | 5080 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.42 | -21.21 | -69.48 | 1184 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.60 | -37.61 | -93.61 | 2609 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.17 | -4.72 | -47.82 | 268 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -44.95 | -5.34 | -45.20 | 450 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.62 | -27.50 | -81.63 | 1568 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -61.98 | -99.77 | 6419 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.31 | -29.77 | -93.35 | 2520 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.86 | -21.42 | -86.93 | 2076 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.52 | -28.66 | -92.69 | 2154 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.47 | -48.99 | -98.49 | 4037 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.29 | -41.90 | -90.29 | 2190 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.61 | -26.59 | -65.63 | 747 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.95 | -19.22 | -67.97 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.05 | -17.57 | -87.80 | 1855 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.33 | -47.99 | -98.33 | 4396 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -93.35 | -99.91 | 8018 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -46.20 | -6.19 | -50.89 | 296 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T20:05 | Agent | buy | TNA | 15.10 | — | following CCI reversion |
| 2026-12-07T20:00 | OBV trend · 1h | buy | BTC-USD | 15.55 | — | entry signal |
| 2026-12-07T20:00 | Triple EMA stack · 1h | sell | DOGE-USD | 15.12 | -0.20 | exit signal |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 20:05:05.000114+00:00 -> 2026-12-07 20:15:05.000114+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
