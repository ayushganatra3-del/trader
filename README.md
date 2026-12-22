# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T20:30:05.000170+00:00 · 109145 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.58 (-23.42%)

Closed trades 368, win rate 40.2%, fees £9.09, max drawdown -26.28%.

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

Today: 44988 decisions in 3651 calls, $0.5553 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T20:30 | 10 / 16 / 4 | BTC-USD 17%, MSTR 14%, ETH-USD 14% |  |
| Breezy | 2026-12-22T20:30 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-22T20:30 | 9 / 19 / 2 | MSTR 72% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 2.66 | +12.17% | 10 |
| MFI reversion | BITX | 2.58 | +12.65% | 5 |
| Z-score reversion | NVDA | 2.31 | +2.99% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.81 | 19.81 | 0 | — | 7.08 | 2.32 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.12 | 5.12 | 38 | 55.3 | 0.92 | 0.33 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.69 | -0.28 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.07 | 3.45 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 101.92 | 1.92 | 90 | 45.6 | 15.95 | 2.20 | -13.58 | 68 |
| 7 | Three white soldiers · 1h | momentum | 101.52 | 1.52 | 37 | 29.7 | 5.87 | 1.49 | -3.43 | 20 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.22 | 0.22 | 0 | — | 0.48 | 0.24 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.92 | -2.08 | 0 | — | -4.63 | -0.97 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.18 | -3.82 | 236 | 34.7 | -3.72 | -2.53 | -6.78 | 39 |
| 13 | Agent (rotation) | meta | 95.51 | -4.49 | 395 | 35.4 | -2.86 | -0.65 | -9.40 | 247 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.10 | -5.90 | 0 | — | -6.09 | -1.07 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.91 | -8.09 | 60 | 25.0 | -12.47 | -1.65 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.66 | -12.34 | 35 | 17.1 | -8.86 | -7.18 | -9.01 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.62 | -15.38 | 107 | 22.4 | -6.20 | -1.70 | -13.36 | 61 |
| 20 | Opening range 30m | breakout | 83.78 | -16.22 | 666 | 35.9 | -9.03 | -2.60 | -10.11 | 495 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.30 | -0.89 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.32 | -18.68 | 172 | 41.9 | 2.12 | 0.76 | -7.24 | 80 |
| 23 | Trend pullback · 1h | trend | 80.44 | -19.56 | 150 | 20.7 | -13.67 | -5.29 | -13.99 | 35 |
| 24 | Daily: Bullish score | daily | 80.06 | -19.95 | 28 | 21.4 | -12.99 | -3.32 | -15.36 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.73 | -22.27 | 3 | 0.0 | -9.49 | -0.85 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 368 | 40.2 | -16.20 | -3.37 | -21.10 | 195 |
| 27 | Opening range 15m | breakout | 74.18 | -25.82 | 860 | 34.0 | -17.20 | -4.59 | -17.78 | 644 |
| 28 | Parabolic SAR · 1h | trend | 73.56 | -26.44 | 302 | 29.1 | -30.14 | -5.10 | -34.93 | 191 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -23.95 | -4.29 | -24.39 | 133 |
| 30 | Volume breakout · 1h | breakout | 72.36 | -27.64 | 272 | 35.3 | -14.20 | -5.74 | -16.01 | 58 |
| 31 | Keltner breakout · 1h | breakout | 70.71 | -29.29 | 210 | 28.6 | -24.49 | -4.89 | -30.41 | 146 |
| 32 | ADX DI cross · 1h | trend | 69.32 | -30.68 | 371 | 21.6 | -33.12 | -5.21 | -37.28 | 300 |
| 33 | Connors RSI(2) · 1h | reversion | 69.31 | -30.69 | 324 | 39.5 | -14.76 | -7.10 | -15.61 | 91 |
| 34 | Ichimoku · 1h | trend | 67.82 | -32.18 | 150 | 16.0 | -23.08 | -5.48 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.18 | -32.82 | 292 | 28.4 | -27.83 | -5.28 | -34.64 | 197 |
| 36 | Donchian 55/20 · 1h | breakout | 67.00 | -33.00 | 131 | 13.7 | -27.43 | -6.69 | -28.24 | 87 |
| 37 | MACD zero-line · 1h | trend | 66.64 | -33.36 | 271 | 27.3 | -24.60 | -4.87 | -30.60 | 172 |
| 38 | Daily: Momentum burst | daily | 65.94 | -34.06 | 41 | 14.6 | -34.44 | -4.46 | -37.58 | 36 |
| 39 | Supertrend · 1h | trend | 65.85 | -34.15 | 292 | 25.0 | -30.52 | -4.82 | -34.52 | 196 |
| 40 | RSI momentum · 1h | momentum | 64.32 | -35.68 | 267 | 19.1 | -30.86 | -5.73 | -35.75 | 179 |
| 41 | Donchian 20/10 · 1h | breakout | 63.75 | -36.25 | 257 | 23.0 | -30.09 | -5.25 | -35.29 | 181 |
| 42 | Max aggression: 1-day momentum | meta | 61.82 | -38.18 | 47 | 29.8 | -27.67 | -0.75 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 61.37 | -38.63 | 616 | 38.5 | -37.55 | -3.76 | -42.36 | 437 |
| 44 | EMA 20/50 cross · 1h | trend | 61.02 | -38.98 | 181 | 11.0 | -26.17 | -5.55 | -29.64 | 108 |
| 45 | Hold BTC | benchmark | 59.75 | -40.25 | 7 | 14.3 | -45.26 | -4.92 | -51.66 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 59.46 | -40.54 | 786 | 26.1 | -35.24 | -5.10 | -39.22 | 595 |
| 47 | ROC + volume · 1h | momentum | 57.87 | -42.13 | 633 | 29.2 | -34.48 | -5.34 | -40.07 | 316 |
| 48 | Triple EMA stack · 1h | trend | 57.21 | -42.80 | 245 | 15.5 | -30.45 | -6.15 | -33.33 | 150 |
| 49 | EMA 9/21 cross · 1h | trend | 55.96 | -44.04 | 403 | 14.9 | -32.57 | -5.46 | -37.25 | 274 |
| 50 | Max aggression: 5-day momentum ⏸ | meta | 55.95 | -44.05 | 38 | 34.2 | -58.79 | -2.32 | -67.77 | 24 |
| 51 | OBV trend · 1h | momentum | 55.09 | -44.91 | 472 | 20.1 | -40.11 | -8.45 | -41.68 | 206 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.36 | -8.48 | -61.17 | 648 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.74 | -9.13 | -58.75 | 600 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -34.45 | -98.93 | 5356 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.53 | -26.18 | -83.90 | 1353 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.31 | -37.10 | -92.48 | 2240 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.38 | -24.67 | -89.60 | 1808 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.73 | -28.33 | -88.96 | 2133 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.10 | -21.93 | -82.10 | 1736 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.45 | -38.65 | -97.50 | 3274 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.53 | -38.74 | -95.62 | 3172 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.70 | -30.99 | -91.83 | 2169 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.13 | -26.75 | -77.55 | 1467 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -50.02 | -99.73 | 6133 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.66 | -6.47 | -52.76 | 486 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.01 | -28.10 | -91.20 | 2369 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -32.15 | -93.09 | 2954 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -55.71 | -99.77 | 5784 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.17 | -35.65 | -92.38 | 2115 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.23 | -23.14 | -53.24 | 659 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.22 | -25.53 | -84.64 | 1866 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.00 | -9.48 | -59.47 | 1140 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.10 | -44.00 | -96.18 | 3036 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -39.91 | -4.83 | -40.78 | 230 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.93 | -5.86 | -49.56 | 486 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -51.49 | -99.18 | 4970 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.50 | -19.83 | -68.81 | 1211 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.56 | -36.64 | -93.70 | 2610 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.95 | -4.45 | -42.44 | 422 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.18 | -4.11 | -45.66 | 266 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.28 | -29.25 | -82.76 | 1557 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.75 | -99.74 | 6237 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.63 | -28.33 | -92.68 | 2455 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.92 | -22.49 | -87.08 | 1945 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.75 | -27.95 | -91.80 | 2091 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -46.85 | -98.43 | 3957 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.71 | -42.21 | -90.96 | 2240 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.21 | -28.26 | -66.71 | 807 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.80 | -16.72 | -65.61 | 1077 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.44 | -16.73 | -87.77 | 1850 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.28 | -44.97 | -98.29 | 4295 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -100.15 | -99.90 | 7802 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.73 | -4.42 | -42.06 | 192 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.17 | -4.53 | -45.23 | 264 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | SQQQ | 87.71 | — | entry |
| 2026-12-22T20:30 | Stochastic reversion · 1h | sell | ETHU | 5.35 | 0.27 | exit signal |
| 2026-12-22T20:30 | Bollinger breakout · 1h | buy | BITX | 6.84 | — | entry signal |
| 2026-12-22T20:30 | Bollinger breakout · 1h | sell | DOGE-USD | 3.63 | 0.07 | rebalance down |
| 2026-12-22T20:30 | OBV trend · 1h | buy | ETHU | 6.12 | — | entry signal |
| 2026-12-22T20:30 | RSI momentum · 1h | buy | BITX | 4.59 | — | entry signal |
| 2026-12-22T20:30 | ROC + volume · 1h | buy | SOL-USD | 14.48 | — | entry |
| 2026-12-22T20:30 | ROC + volume · 1h | buy | ETHU | 14.48 | — | entry signal |
| 2026-12-22T20:30 | ROC + volume · 1h | buy | AAPL | 2.91 | — | rebalance up |
| 2026-12-22T20:30 | ROC + volume · 1h | sell | MSFT | 11.56 | 0.04 | exit signal |
| 2026-12-22T20:30 | ROC + volume · 1h | sell | META | 11.53 | 0.15 | exit signal |
| 2026-12-22T20:30 | ROC + volume · 1h | sell | GOOGL | 11.63 | 0.02 | exit signal |
| 2026-12-22T20:30 | Heikin-Ashi · 1h | buy | TSLA | 11.89 | — | entry signal |
| 2026-12-22T20:30 | Heikin-Ashi · 1h | buy | GOOGL | 11.90 | — | entry signal |
| 2026-12-22T20:30 | Heikin-Ashi · 1h | buy | ETHU | 11.90 | — | entry signal |
| 2026-12-22T20:30 | Heikin-Ashi · 1h | buy | BITX | 11.90 | — | entry signal |
| 2026-12-22T20:30 | Heikin-Ashi · 1h | buy | AMZN | 11.90 | — | entry signal |
| 2026-12-22T20:30 | Heikin-Ashi · 1h | sell | META | 14.95 | -0.04 | exit signal |
| 2026-12-22T20:30 | Ichimoku · 1h | buy | GOOGL | 5.50 | — | rebalance up |
| 2026-12-22T20:30 | Ichimoku · 1h | buy | ETHU | 16.96 | — | entry signal |
| 2026-12-22T20:30 | Ichimoku · 1h | buy | AMZN | 5.01 | — | rebalance up |
| 2026-12-22T20:30 | Ichimoku · 1h | sell | TQQQ | 11.49 | 0.23 | exit signal |
| 2026-12-22T20:30 | Ichimoku · 1h | sell | QQQ | 11.40 | 0.04 | exit signal |
| 2026-12-22T20:30 | Parabolic SAR · 1h | buy | BITX | 18.39 | — | entry signal |
| 2026-12-22T20:30 | MACD zero-line · 1h | sell | AAPL | 16.72 | -0.04 | exit signal |
| 2026-12-22T20:30 | Triple EMA stack · 1h | buy | ETHU | 4.77 | — | entry signal |
| 2026-12-22T20:30 | EMA 9/21 cross · 1h | buy | BITX | 3.29 | — | entry signal |
| 2026-12-22T20:30 | EMA 9/21 cross · 1h | sell | TECL | 2.45 | -0.00 | exit signal |
| 2026-12-22T20:30 | EMA 9/21 cross · 1h | sell | NVDA | 3.75 | 0.04 | exit signal |
| 2026-12-22T20:00 | Agent (rotation) | buy | DOGE-USD | 7.94 | — | entry |
| 2026-12-22T20:00 | Stochastic reversion · 1h | buy | COIN | 5.09 | — | entry |
| 2026-12-22T20:00 | Stochastic reversion · 1h | sell | ETH-USD | 5.12 | 0.06 | exit signal |
| 2026-12-22T20:00 | Squeeze breakout · 1h | buy | DOGE-USD | 21.03 | — | entry signal |
| 2026-12-22T20:00 | Bollinger breakout · 1h | buy | DOGE-USD | 16.70 | — | entry signal |
| 2026-12-22T20:00 | Donchian 20/10 · 1h | buy | DOGE-USD | 2.72 | — | entry signal |
| 2026-12-22T20:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 3.10 | — | entry signal |
| 2026-12-22T19:55 | Day trade: Stocks in Play ORB | buy | ETHU | 23.89 | — | entry |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | TQQQ | 11.59 | -0.10 | exit signal |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | SPY | 11.50 | 0.00 | exit signal |
| 2026-12-22T19:30 | Connors RSI(2) · 1h | sell | QQQ | 11.53 | -0.03 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
