# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T16:00:05.000143+00:00 · 108879 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.32 (-23.68%)

Closed trades 361, win rate 39.9%, fees £9.00, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| NVDA | 15.22 | -0.05 |
| SOXL | 15.51 | +0.30 |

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

Today: 21036 decisions in 2853 calls, $0.2755 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T16:00 | 2 / 12 / 15 | cash |  |
| Breezy | 2026-12-22T16:00 | 0 / 25 / 4 | cash |  |
| Boozy | 2026-12-22T16:00 | 5 / 20 / 4 | BITX 66% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 2.66 | +12.17% | 10 |
| Z-score reversion | NVDA | 2.31 | +2.99% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |
| MFI reversion | BITX | 2.11 | +11.38% | 6 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.27 | 19.27 | 0 | — | 7.15 | 2.44 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.43 | 2.05 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 4.20 | 0.78 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.26 | -0.14 | -10.18 | 0 |
| 5 | Gap and go | momentum | 103.08 | 3.08 | 309 | 35.6 | 12.49 | 3.57 | -4.07 | 219 |
| 6 | Copy: Insider buying | copy | 102.64 | 2.64 | 88 | 45.5 | 16.76 | 2.29 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.54 | 1.54 | 0 | — | 2.59 | 0.65 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 101.52 | 1.52 | 37 | 29.7 | 5.87 | 1.49 | -3.43 | 20 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.82 | -2.18 | 0 | — | -6.05 | -1.28 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 235 | 34.9 | -4.17 | -2.87 | -6.78 | 38 |
| 13 | Agent (rotation) | meta | 95.60 | -4.39 | 392 | 35.5 | -2.74 | -0.62 | -9.40 | 246 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.13 | -5.87 | 0 | — | -6.68 | -1.19 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.35 | -7.65 | 60 | 25.0 | -12.02 | -1.58 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.27 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 84.59 | -15.41 | 660 | 36.2 | -7.36 | -2.12 | -10.11 | 493 |
| 20 | Squeeze breakout · 1h | breakout | 84.13 | -15.87 | 107 | 22.4 | -7.28 | -2.08 | -12.68 | 55 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.63 | -1.27 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.52 | -19.48 | 166 | 41.0 | -5.69 | -1.49 | -10.59 | 83 |
| 23 | Trend pullback · 1h | trend | 80.43 | -19.57 | 150 | 20.7 | -12.68 | -4.98 | -12.91 | 33 |
| 24 | Daily: Bullish score | daily | 79.95 | -20.05 | 28 | 21.4 | -13.30 | -3.44 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.32 | -21.68 | 3 | 0.0 | -11.85 | -1.06 | -27.46 | 1 |
| 26 | Agent | meta | 76.32 | -23.68 | 361 | 39.9 | -18.76 | -3.93 | -23.03 | 196 |
| 27 | Opening range 15m | breakout | 74.73 | -25.27 | 853 | 34.2 | -16.66 | -4.45 | -18.25 | 648 |
| 28 | Parabolic SAR · 1h | trend | 72.73 | -27.27 | 302 | 29.1 | -30.23 | -5.19 | -34.28 | 189 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -22.83 | -4.07 | -24.13 | 130 |
| 30 | Volume breakout · 1h | breakout | 72.41 | -27.59 | 270 | 35.6 | -14.08 | -5.71 | -15.97 | 58 |
| 31 | Keltner breakout · 1h | breakout | 70.72 | -29.28 | 208 | 28.4 | -23.46 | -4.84 | -29.57 | 152 |
| 32 | ADX DI cross · 1h | trend | 69.29 | -30.71 | 368 | 21.2 | -36.57 | -5.76 | -40.51 | 304 |
| 33 | Connors RSI(2) · 1h | reversion | 69.03 | -30.98 | 317 | 39.1 | -15.04 | -7.21 | -15.10 | 88 |
| 34 | Ichimoku · 1h | trend | 67.67 | -32.33 | 148 | 14.9 | -22.88 | -5.41 | -23.19 | 94 |
| 35 | MACD zero-line · 1h | trend | 67.00 | -33.00 | 266 | 26.7 | -21.25 | -4.00 | -27.92 | 172 |
| 36 | Donchian 55/20 · 1h | breakout | 66.86 | -33.14 | 130 | 13.8 | -28.35 | -6.98 | -29.01 | 88 |
| 37 | Bollinger breakout · 1h | breakout | 66.80 | -33.20 | 290 | 28.3 | -26.20 | -4.97 | -32.89 | 195 |
| 38 | Supertrend · 1h | trend | 65.68 | -34.32 | 289 | 24.2 | -32.52 | -5.09 | -36.10 | 199 |
| 39 | Daily: Momentum burst | daily | 65.45 | -34.55 | 41 | 14.6 | -36.01 | -4.64 | -38.38 | 36 |
| 40 | RSI momentum · 1h | momentum | 64.25 | -35.75 | 264 | 18.6 | -30.86 | -5.72 | -35.56 | 177 |
| 41 | Donchian 20/10 · 1h | breakout | 63.61 | -36.39 | 253 | 21.7 | -30.54 | -5.28 | -35.53 | 179 |
| 42 | Max aggression: 1-day momentum | meta | 62.12 | -37.88 | 47 | 29.8 | -27.30 | -0.73 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 61.07 | -38.93 | 613 | 38.2 | -35.12 | -3.41 | -39.94 | 436 |
| 44 | EMA 20/50 cross · 1h | trend | 60.89 | -39.11 | 181 | 11.0 | -26.76 | -5.38 | -30.03 | 111 |
| 45 | Heikin-Ashi · 1h | trend | 59.98 | -40.02 | 781 | 26.1 | -35.47 | -5.16 | -39.35 | 594 |
| 46 | Hold BTC | benchmark | 58.42 | -41.58 | 7 | 14.3 | -46.24 | -5.18 | -51.53 | 1 |
| 47 | ROC + volume · 1h | momentum | 58.14 | -41.86 | 625 | 28.8 | -34.15 | -5.26 | -39.95 | 315 |
| 48 | Triple EMA stack · 1h | trend | 57.19 | -42.81 | 242 | 15.3 | -30.90 | -6.48 | -33.69 | 150 |
| 49 | Max aggression: 5-day momentum ⏸ | meta | 55.95 | -44.05 | 38 | 34.2 | -58.87 | -2.32 | -67.77 | 24 |
| 50 | EMA 9/21 cross · 1h | trend | 55.80 | -44.20 | 399 | 14.3 | -34.38 | -5.83 | -38.74 | 282 |
| 51 | OBV trend · 1h | momentum | 55.00 | -44.99 | 470 | 19.8 | -39.92 | -8.36 | -41.35 | 206 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.85 | -8.85 | -62.27 | 657 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.89 | -9.18 | -58.96 | 590 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -34.41 | -98.94 | 5398 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.85 | -26.18 | -83.85 | 1339 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.29 | -36.50 | -92.30 | 2220 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.60 | -24.88 | -89.62 | 1801 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.90 | -28.52 | -88.90 | 2112 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.74 | -21.66 | -81.77 | 1723 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.52 | -38.71 | -97.52 | 3252 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.63 | -39.22 | -95.63 | 3176 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.02 | -31.78 | -92.02 | 2167 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.53 | -27.14 | -77.59 | 1466 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -49.23 | -99.74 | 6166 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.49 | -6.63 | -52.69 | 479 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.33 | -28.41 | -91.33 | 2354 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.96 | -31.97 | -92.96 | 2958 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -56.87 | -99.77 | 5790 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.35 | -36.49 | -92.37 | 2095 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.36 | -23.11 | -53.36 | 652 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.80 | -26.07 | -84.81 | 1861 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.19 | -9.22 | -58.53 | 1141 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.13 | -44.49 | -96.13 | 3016 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.10 | -4.11 | -36.34 | 201 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.32 | -6.16 | -50.03 | 481 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -50.98 | -99.19 | 4978 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.87 | -20.07 | -69.03 | 1209 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.76 | -37.35 | -93.76 | 2587 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.04 | -4.47 | -42.87 | 418 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.48 | -4.19 | -45.36 | 271 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.84 | -30.00 | -82.84 | 1543 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -54.98 | -99.74 | 6240 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.77 | -28.21 | -92.77 | 2481 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.04 | -22.40 | -87.04 | 1971 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.74 | -27.86 | -91.76 | 2106 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -46.52 | -98.44 | 3978 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.96 | -42.21 | -90.97 | 2223 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.92 | -29.63 | -66.94 | 803 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.74 | -16.66 | -64.77 | 1067 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.59 | -16.82 | -87.87 | 1850 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -44.71 | -98.32 | 4299 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -98.38 | -99.91 | 7800 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.63 | -4.60 | -42.06 | 196 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.85 | -5.03 | -45.68 | 263 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T16:00 | Opening range 30m | sell | MSFT | 12.10 | -0.07 | stop-loss |
| 2026-12-22T16:00 | Opening range 15m | buy | SQQQ | 1.31 | — | entry signal |
| 2026-12-22T16:00 | Opening range 15m | buy | BITX | 9.34 | — | entry |
| 2026-12-22T16:00 | Opening range 15m | sell | MSFT | 10.65 | -0.07 | stop-loss |
| 2026-12-22T15:55 | Agent (rotation) | buy | SQQQ | 7.96 | — | entry |
| 2026-12-22T15:55 | Gap and go | buy | SQQQ | 25.73 | — | entry signal |
| 2026-12-22T15:50 | Agent (rotation) | sell | SQQQ | 7.93 | -0.04 | selected signal exited |
| 2026-12-22T15:50 | Gap and go | sell | SQQQ | 25.68 | -0.11 | exit signal |
| 2026-12-22T15:45 | Agent (rotation) | buy | SQQQ | 7.97 | — | entry |
| 2026-12-22T15:45 | Gap and go | buy | SQQQ | 25.80 | — | entry signal |
| 2026-12-22T15:40 | Agent (rotation) | buy | BITX | 7.97 | — | following RSI(14) reversion, MFI reversion |
| 2026-12-22T15:40 | Opening range 30m | buy | META | 12.13 | — | entry |
| 2026-12-22T15:40 | Opening range 30m | buy | BITX | 12.14 | — | entry signal |
| 2026-12-22T15:40 | Opening range 30m | sell | TSLA | 4.78 | -0.01 | rebalance down |
| 2026-12-22T15:40 | Opening range 30m | sell | MSTR | 4.98 | 0.04 | rebalance down |
| 2026-12-22T15:40 | Opening range 30m | sell | MSFT | 4.79 | -0.01 | rebalance down |
| 2026-12-22T15:40 | Opening range 30m | sell | GOOGL | 4.86 | 0.00 | rebalance down |
| 2026-12-22T15:40 | Opening range 30m | sell | AMZN | 4.85 | 0.00 | rebalance down |
| 2026-12-22T15:40 | Gap and go | buy | BITX | 25.80 | — | entry signal |
| 2026-12-22T15:30 | Agent (rotation) | buy | META | 7.97 | — | entry |
| 2026-12-22T15:30 | Day trade: Stocks in Play ORB | sell | PLTR | 23.98 | 0.06 | target is flat |
| 2026-12-22T15:30 | Stochastic reversion · 1h | buy | LABU | 15.25 | — | entry signal |
| 2026-12-22T15:30 | Connors RSI(2) · 1h | buy | TQQQ | 17.40 | — | entry signal |
| 2026-12-22T15:30 | Connors RSI(2) · 1h | buy | QQQ | 17.40 | — | entry signal |
| 2026-12-22T15:30 | Connors RSI(2) · 1h | buy | PLTR | 17.40 | — | entry signal |
| 2026-12-22T15:30 | Connors RSI(2) · 1h | buy | AMD | 17.40 | — | entry signal |
| 2026-12-22T15:30 | Three white soldiers · 1h | sell | NVDA | 26.33 | 2.30 | exit signal |
| 2026-12-22T15:30 | Volume breakout · 1h | buy | MSFT | 12.87 | — | rebalance up |
| 2026-12-22T15:30 | Volume breakout · 1h | buy | AMZN | 12.83 | — | rebalance up |
| 2026-12-22T15:30 | Volume breakout · 1h | buy | AAPL | 12.86 | — | rebalance up |
| 2026-12-22T15:30 | Volume breakout · 1h | sell | UPRO | 5.24 | 0.02 | exit signal |
| 2026-12-22T15:30 | Volume breakout · 1h | sell | TNA | 5.63 | -0.08 | exit signal |
| 2026-12-22T15:30 | Volume breakout · 1h | sell | TECL | 5.29 | -0.33 | exit signal |
| 2026-12-22T15:30 | Volume breakout · 1h | sell | QQQ | 7.26 | -0.04 | exit signal |
| 2026-12-22T15:30 | Volume breakout · 1h | sell | PLTR | 5.28 | 0.00 | exit signal |
| 2026-12-22T15:30 | Volume breakout · 1h | sell | NVDA | 5.05 | -0.16 | exit signal |
| 2026-12-22T15:30 | Donchian 55/20 · 1h | sell | AMD | 8.20 | -0.32 | exit signal |
| 2026-12-22T15:30 | Donchian 20/10 · 1h | buy | COIN | 5.32 | — | entry |
| 2026-12-22T15:30 | Donchian 20/10 · 1h | sell | TQQQ | 3.89 | 0.16 | exit signal |
| 2026-12-22T15:30 | Donchian 20/10 · 1h | sell | TECL | 3.84 | 0.11 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
