# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T00:00:05.000118+00:00 · 109352 ticks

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

### Market regime (QQQ, 2026-12-22)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 23.97 · VIX 17.34 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, PLTR 6.4, TSLA 6.2, META 5.9, QQQ 4.5, AMD 3.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 15 decisions in 3 calls, $0.0002 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T00:00 | 1 / 1 / 3 | DOGE-USD 17% |  |
| Breezy | 2026-12-23T00:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-23T00:00 | 2 / 3 / 0 | DOGE-USD 54% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 2.66 | +12.17% | 10 |
| MFI reversion | BITX | 2.31 | +11.90% | 7 |
| Z-score reversion | NVDA | 2.31 | +2.99% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.88 | 19.88 | 0 | — | 7.12 | 2.33 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.85 | 4.85 | 39 | 53.8 | 0.65 | 0.29 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.69 | -0.28 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.27 | 3.51 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.33 | 2.33 | 90 | 45.6 | 16.42 | 2.25 | -13.58 | 68 |
| 7 | Three white soldiers · 1h | momentum | 101.39 | 1.39 | 37 | 29.7 | 5.73 | 1.45 | -3.43 | 22 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.54 | 0.54 | 0 | — | 0.77 | 0.30 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.10 | -1.90 | 0 | — | -4.49 | -0.93 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.70 | -3.30 | 237 | 35.0 | -3.20 | -2.09 | -6.78 | 39 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -2.45 | -0.54 | -9.40 | 249 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.17 | -5.83 | 0 | — | -6.04 | -1.06 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.67 | -8.33 | 61 | 26.2 | -12.70 | -1.69 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.20 | -1.38 | -13.36 | 63 |
| 20 | Opening range 30m | breakout | 83.75 | -16.25 | 669 | 36.0 | -9.06 | -2.61 | -10.11 | 495 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.30 | -0.89 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.32 | -18.68 | 172 | 41.9 | 1.73 | 0.63 | -7.24 | 82 |
| 23 | Trend pullback · 1h | trend | 80.55 | -19.45 | 150 | 20.7 | -13.55 | -5.23 | -13.99 | 35 |
| 24 | Daily: Bullish score | daily | 80.26 | -19.74 | 28 | 21.4 | -12.80 | -3.25 | -15.36 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.25 | -21.75 | 3 | 0.0 | -8.91 | -0.79 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 368 | 40.2 | -16.33 | -3.40 | -21.10 | 196 |
| 27 | Parabolic SAR · 1h | trend | 74.61 | -25.39 | 302 | 29.1 | -29.01 | -4.90 | -34.93 | 192 |
| 28 | Opening range 15m | breakout | 74.16 | -25.84 | 863 | 34.1 | -17.24 | -4.60 | -17.78 | 644 |
| 29 | Volume breakout · 1h | breakout | 73.04 | -26.96 | 272 | 35.3 | -13.49 | -5.64 | -16.01 | 64 |
| 30 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -23.55 | -4.22 | -23.82 | 131 |
| 31 | Keltner breakout · 1h | breakout | 70.92 | -29.08 | 211 | 28.9 | -24.10 | -4.82 | -30.41 | 151 |
| 32 | ADX DI cross · 1h | trend | 69.52 | -30.48 | 371 | 21.6 | -32.95 | -5.17 | -37.56 | 302 |
| 33 | Connors RSI(2) · 1h | reversion | 69.31 | -30.69 | 324 | 39.5 | -14.76 | -7.10 | -15.61 | 91 |
| 34 | Ichimoku · 1h | trend | 68.35 | -31.65 | 150 | 16.0 | -22.49 | -5.41 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.64 | -32.36 | 294 | 28.9 | -27.01 | -5.12 | -34.64 | 201 |
| 36 | Donchian 55/20 · 1h | breakout | 67.15 | -32.85 | 131 | 13.7 | -27.52 | -6.69 | -28.24 | 91 |
| 37 | MACD zero-line · 1h | trend | 67.11 | -32.89 | 271 | 27.3 | -24.39 | -4.83 | -30.90 | 178 |
| 38 | Daily: Momentum burst | daily | 66.47 | -33.53 | 41 | 14.6 | -33.96 | -4.39 | -37.58 | 36 |
| 39 | Supertrend · 1h | trend | 66.34 | -33.66 | 292 | 25.0 | -29.19 | -4.56 | -34.02 | 199 |
| 40 | RSI momentum · 1h | momentum | 64.83 | -35.17 | 267 | 19.1 | -30.26 | -5.63 | -35.75 | 184 |
| 41 | Donchian 20/10 · 1h | breakout | 64.07 | -35.93 | 257 | 23.0 | -29.30 | -5.11 | -35.29 | 185 |
| 42 | Stochastic reversion · 1h | reversion | 61.69 | -38.31 | 618 | 38.5 | -36.72 | -3.64 | -42.05 | 436 |
| 43 | Hold BTC | benchmark | 61.61 | -38.39 | 7 | 14.3 | -43.11 | -4.54 | -51.27 | 1 |
| 44 | Max aggression: 1-day momentum | meta | 61.41 | -38.59 | 47 | 29.8 | -26.88 | -0.70 | -55.29 | 34 |
| 45 | EMA 20/50 cross · 1h | trend | 61.12 | -38.88 | 181 | 11.0 | -26.34 | -5.62 | -29.64 | 113 |
| 46 | Heikin-Ashi · 1h | trend | 60.10 | -39.90 | 786 | 26.1 | -34.30 | -4.95 | -39.22 | 599 |
| 47 | ROC + volume · 1h | momentum | 58.63 | -41.38 | 633 | 29.2 | -33.38 | -5.14 | -40.07 | 321 |
| 48 | Triple EMA stack · 1h | trend | 57.43 | -42.57 | 245 | 15.5 | -30.30 | -6.13 | -33.33 | 154 |
| 49 | EMA 9/21 cross · 1h | trend | 56.51 | -43.49 | 403 | 14.9 | -31.99 | -5.36 | -37.28 | 277 |
| 50 | Max aggression: 5-day momentum | meta | 55.95 | -44.05 | 38 | 34.2 | -58.61 | -2.30 | -67.77 | 24 |
| 51 | OBV trend · 1h | momentum | 55.35 | -44.65 | 472 | 20.1 | -40.34 | -8.54 | -41.68 | 212 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.15 | -8.43 | -61.09 | 645 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.28 | -9.00 | -58.59 | 600 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.87 | -33.80 | -98.91 | 5364 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.16 | -25.88 | -83.92 | 1354 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.15 | -36.29 | -92.47 | 2240 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.14 | -24.25 | -89.57 | 1807 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.43 | -27.48 | -88.96 | 2133 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.18 | -21.97 | -82.18 | 1739 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.39 | -37.96 | -97.49 | 3272 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.50 | -38.43 | -95.69 | 3201 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.64 | -30.57 | -91.88 | 2180 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.91 | -26.30 | -77.55 | 1468 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -50.83 | -99.72 | 6112 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -45.42 | -6.12 | -52.76 | 486 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.75 | -27.07 | -91.17 | 2368 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.18 | -32.13 | -93.18 | 2960 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.75 | -53.93 | -99.76 | 5780 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.93 | -33.39 | -92.38 | 2115 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.23 | -23.14 | -53.24 | 659 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.05 | -24.43 | -84.90 | 1876 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.35 | -9.33 | -59.45 | 1141 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.99 | -42.17 | -96.18 | 3037 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.14 | -3.67 | -35.57 | 215 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.56 | -5.74 | -49.76 | 486 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -51.68 | -99.16 | 4964 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.92 | -18.89 | -68.81 | 1211 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.33 | -34.14 | -93.70 | 2610 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.51 | -4.38 | -42.37 | 422 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.14 | -4.11 | -45.64 | 266 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.61 | -26.67 | -82.76 | 1557 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -55.97 | -99.73 | 6225 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.52 | -28.26 | -92.57 | 2450 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.46 | -22.55 | -86.62 | 1932 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.66 | -27.95 | -91.68 | 2101 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.40 | -46.86 | -98.40 | 3949 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.45 | -40.63 | -90.93 | 2240 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.30 | -23.84 | -66.97 | 811 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.06 | -16.14 | -65.61 | 1077 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.21 | -16.75 | -87.55 | 1834 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -44.97 | -98.25 | 4286 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -100.07 | -99.90 | 7803 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.16 | -4.16 | -42.06 | 189 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.46 | -4.58 | -45.23 | 265 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T23:40 | Agent (rotation) | sell | SOL-USD | 8.01 | 0.04 | selected signal exited |
| 2026-12-22T23:40 | Agent (rotation) | sell | BTC-USD | 8.08 | 0.12 | selected signal exited |
| 2026-12-22T23:40 | Squeeze breakout · 1h | sell | SOL-USD | 21.33 | 0.10 | stop-loss |
| 2026-12-22T23:40 | Squeeze breakout · 1h | sell | BTC-USD | 21.53 | 0.31 | stop-loss |
| 2026-12-22T23:40 | Keltner breakout · 1h | buy | ETH-USD | 7.04 | — | entry |
| 2026-12-22T23:40 | Keltner breakout · 1h | sell | BTC-USD | 7.04 | 0.10 | stop-loss |
| 2026-12-22T23:40 | Bollinger breakout · 1h | buy | ETH-USD | 9.43 | — | rebalance up |
| 2026-12-22T23:40 | Bollinger breakout · 1h | sell | BTC-USD | 9.60 | 0.05 | stop-loss |
| 2026-12-22T23:30 | Agent (rotation) | sell | DOGE-USD | 8.32 | 0.38 | selected signal exited |
| 2026-12-22T23:30 | Squeeze breakout · 1h | sell | DOGE-USD | 22.04 | 1.01 | stop-loss |
| 2026-12-22T23:30 | Bollinger breakout · 1h | buy | ETH-USD | 4.13 | — | entry |
| 2026-12-22T23:30 | Bollinger breakout · 1h | buy | BTC-USD | 3.45 | — | rebalance up |
| 2026-12-22T23:30 | Bollinger breakout · 1h | sell | DOGE-USD | 7.58 | 0.35 | stop-loss |
| 2026-12-22T23:15 | Volume breakout · 1h | buy | ETH-USD | 10.50 | — | entry |
| 2026-12-22T23:15 | Volume breakout · 1h | sell | SOL-USD | 4.22 | 0.06 | rebalance down |
| 2026-12-22T23:15 | Volume breakout · 1h | sell | DOGE-USD | 4.24 | 0.07 | rebalance down |
| 2026-12-22T23:15 | Volume breakout · 1h | sell | BTC-USD | 4.37 | 0.11 | rebalance down |
| 2026-12-22T23:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 1.81 | — | entry signal |
| 2026-12-22T22:00 | Three white soldiers · 1h | buy | XRP-USD | 25.49 | — | entry signal |
| 2026-12-22T22:00 | Donchian 55/20 · 1h | buy | DOGE-USD | 3.44 | — | entry signal |
| 2026-12-22T22:00 | Donchian 55/20 · 1h | buy | BTC-USD | 6.11 | — | entry signal |
| 2026-12-22T22:00 | OBV trend · 1h | buy | BTC-USD | 2.94 | — | entry signal |
| 2026-12-22T22:00 | MACD zero-line · 1h | buy | XRP-USD | 13.48 | — | entry signal |
| 2026-12-22T22:00 | MACD zero-line · 1h | buy | ETH-USD | 13.51 | — | entry signal |
| 2026-12-22T22:00 | MACD zero-line · 1h | sell | SOL-USD | 3.44 | 0.05 | rebalance down |
| 2026-12-22T22:00 | MACD zero-line · 1h | sell | DOGE-USD | 3.45 | 0.05 | rebalance down |
| 2026-12-22T22:00 | MACD zero-line · 1h | sell | BTC-USD | 3.44 | 0.05 | rebalance down |
| 2026-12-22T22:00 | Triple EMA stack · 1h | buy | DOGE-USD | 3.47 | — | entry signal |
| 2026-12-22T22:00 | Triple EMA stack · 1h | buy | BTC-USD | 4.10 | — | entry signal |
| 2026-12-22T22:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 4.71 | — | entry signal |
| 2026-12-22T22:00 | EMA 20/50 cross · 1h | buy | BTC-USD | 4.71 | — | entry signal |
| 2026-12-22T21:00 | Agent (rotation) | buy | SOL-USD | 7.97 | — | entry |
| 2026-12-22T21:00 | Agent (rotation) | buy | BTC-USD | 7.97 | — | entry |
| 2026-12-22T21:00 | Stochastic reversion · 1h | sell | XRP-USD | 5.26 | 0.13 | exit signal |
| 2026-12-22T21:00 | Three white soldiers · 1h | buy | SOL-USD | 25.38 | — | entry signal |
| 2026-12-22T21:00 | Volume breakout · 1h | buy | XRP-USD | 10.73 | — | entry signal |
| 2026-12-22T21:00 | Volume breakout · 1h | buy | SOL-USD | 14.48 | — | entry signal |
| 2026-12-22T21:00 | Volume breakout · 1h | buy | DOGE-USD | 14.48 | — | entry signal |
| 2026-12-22T21:00 | Volume breakout · 1h | buy | BTC-USD | 14.48 | — | entry signal |
| 2026-12-22T21:00 | Squeeze breakout · 1h | buy | SOL-USD | 21.23 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
