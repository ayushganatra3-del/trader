# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T22:00:05.000139+00:00 · 109233 ticks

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

Today: 48408 decisions in 3915 calls, $0.5971 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T22:00 | 2 / 3 / 0 | cash |  |
| Breezy | 2026-12-22T22:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-22T22:00 | 5 / 0 / 0 | ETH-USD 75% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.84 | 19.84 | 0 | — | 7.12 | 2.33 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.85 | 4.85 | 39 | 53.8 | 0.65 | 0.29 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.69 | -0.28 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.07 | 3.45 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.29 | 2.29 | 90 | 45.6 | 16.42 | 2.25 | -13.58 | 68 |
| 7 | Three white soldiers · 1h | momentum | 101.90 | 1.90 | 37 | 29.7 | 6.28 | 1.58 | -3.43 | 22 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.50 | 0.50 | 0 | — | 0.77 | 0.30 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.06 | -1.94 | 0 | — | -4.49 | -0.93 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.70 | -3.30 | 237 | 35.0 | -3.20 | -2.09 | -6.78 | 39 |
| 13 | Agent (rotation) | meta | 96.09 | -3.91 | 395 | 35.4 | -2.28 | -0.50 | -9.40 | 249 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.14 | -5.86 | 0 | — | -6.04 | -1.06 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.67 | -8.33 | 61 | 26.2 | -12.70 | -1.69 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.14 | -13.86 | 107 | 22.4 | -4.53 | -1.15 | -13.36 | 63 |
| 20 | Opening range 30m | breakout | 83.75 | -16.25 | 669 | 36.0 | -9.06 | -2.61 | -10.11 | 495 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.30 | -0.89 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.32 | -18.68 | 172 | 41.9 | 2.12 | 0.76 | -7.24 | 80 |
| 23 | Trend pullback · 1h | trend | 80.55 | -19.45 | 150 | 20.7 | -13.55 | -5.23 | -13.99 | 35 |
| 24 | Daily: Bullish score | daily | 80.24 | -19.76 | 28 | 21.4 | -12.80 | -3.25 | -15.36 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.22 | -21.78 | 3 | 0.0 | -8.91 | -0.79 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 368 | 40.2 | -16.20 | -3.37 | -21.10 | 195 |
| 27 | Parabolic SAR · 1h | trend | 74.59 | -25.41 | 302 | 29.1 | -29.02 | -4.90 | -34.93 | 192 |
| 28 | Opening range 15m | breakout | 74.16 | -25.84 | 863 | 34.1 | -17.24 | -4.60 | -17.78 | 644 |
| 29 | Volume breakout · 1h | breakout | 73.39 | -26.61 | 272 | 35.3 | -12.98 | -5.41 | -16.01 | 63 |
| 30 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -23.92 | -4.29 | -24.37 | 133 |
| 31 | Keltner breakout · 1h | breakout | 70.93 | -29.07 | 210 | 28.6 | -23.67 | -4.74 | -30.41 | 151 |
| 32 | ADX DI cross · 1h | trend | 69.49 | -30.51 | 371 | 21.6 | -32.60 | -5.11 | -37.28 | 300 |
| 33 | Connors RSI(2) · 1h | reversion | 69.31 | -30.69 | 324 | 39.5 | -14.76 | -7.10 | -15.61 | 91 |
| 34 | Ichimoku · 1h | trend | 68.33 | -31.67 | 150 | 16.0 | -22.49 | -5.41 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.80 | -32.20 | 292 | 28.4 | -26.59 | -5.03 | -34.64 | 201 |
| 36 | MACD zero-line · 1h | trend | 67.44 | -32.56 | 271 | 27.3 | -23.69 | -4.67 | -30.60 | 177 |
| 37 | Donchian 55/20 · 1h | breakout | 67.14 | -32.86 | 131 | 13.7 | -27.28 | -6.67 | -28.24 | 89 |
| 38 | Daily: Momentum burst | daily | 66.45 | -33.55 | 41 | 14.6 | -33.96 | -4.39 | -37.58 | 36 |
| 39 | Supertrend · 1h | trend | 66.41 | -33.59 | 292 | 25.0 | -29.76 | -4.68 | -34.52 | 200 |
| 40 | RSI momentum · 1h | momentum | 64.88 | -35.12 | 267 | 19.1 | -30.17 | -5.61 | -35.75 | 184 |
| 41 | Donchian 20/10 · 1h | breakout | 64.06 | -35.94 | 257 | 23.0 | -29.18 | -5.09 | -35.29 | 185 |
| 42 | Stochastic reversion · 1h | reversion | 61.67 | -38.33 | 618 | 38.5 | -37.32 | -3.72 | -42.44 | 438 |
| 43 | Hold BTC | benchmark | 61.59 | -38.41 | 7 | 14.3 | -43.26 | -4.52 | -51.40 | 1 |
| 44 | Max aggression: 1-day momentum | meta | 61.39 | -38.61 | 47 | 29.8 | -28.17 | -0.78 | -55.29 | 34 |
| 45 | EMA 20/50 cross · 1h | trend | 61.16 | -38.84 | 181 | 11.0 | -26.18 | -5.59 | -29.64 | 111 |
| 46 | Heikin-Ashi · 1h | trend | 60.08 | -39.92 | 786 | 26.1 | -34.23 | -4.94 | -39.22 | 600 |
| 47 | ROC + volume · 1h | momentum | 58.70 | -41.30 | 633 | 29.2 | -33.12 | -5.09 | -40.07 | 320 |
| 48 | Triple EMA stack · 1h | trend | 57.42 | -42.58 | 245 | 15.5 | -30.17 | -6.11 | -33.33 | 152 |
| 49 | EMA 9/21 cross · 1h | trend | 56.57 | -43.43 | 403 | 14.9 | -31.82 | -5.33 | -37.25 | 277 |
| 50 | Max aggression: 5-day momentum ⏸ | meta | 55.95 | -44.05 | 38 | 34.2 | -58.61 | -2.30 | -67.77 | 24 |
| 51 | OBV trend · 1h | momentum | 55.34 | -44.66 | 472 | 20.1 | -40.05 | -8.48 | -41.68 | 209 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.98 | -8.63 | -61.74 | 652 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.46 | -9.04 | -58.81 | 601 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -34.01 | -98.92 | 5353 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.04 | -25.71 | -83.90 | 1353 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.07 | -35.69 | -92.48 | 2240 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.07 | -24.03 | -89.60 | 1808 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.37 | -27.23 | -88.96 | 2133 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.06 | -21.93 | -82.08 | 1735 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.38 | -37.51 | -97.50 | 3274 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.41 | -37.68 | -95.63 | 3172 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.43 | -29.51 | -91.80 | 2166 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.84 | -26.13 | -77.55 | 1467 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -49.93 | -99.73 | 6123 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -45.27 | -6.08 | -52.76 | 486 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.71 | -26.74 | -91.20 | 2369 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -32.15 | -93.09 | 2954 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.75 | -53.49 | -99.76 | 5780 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.90 | -33.09 | -92.38 | 2115 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.23 | -23.14 | -53.24 | 659 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.68 | -23.97 | -84.64 | 1869 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.23 | -9.30 | -59.45 | 1141 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.99 | -42.23 | -96.18 | 3037 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.34 | -3.93 | -37.97 | 212 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.72 | -5.77 | -49.79 | 487 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -51.49 | -99.18 | 4967 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.93 | -18.91 | -68.81 | 1211 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.35 | -34.40 | -93.70 | 2610 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.59 | -4.39 | -42.45 | 422 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.18 | -4.11 | -45.66 | 266 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.67 | -26.94 | -82.76 | 1557 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -55.77 | -99.73 | 6230 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.63 | -28.33 | -92.68 | 2455 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.81 | -22.46 | -86.96 | 1941 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.67 | -27.94 | -91.69 | 2094 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.40 | -46.87 | -98.40 | 3949 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.41 | -39.90 | -90.96 | 2240 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.15 | -24.11 | -66.71 | 807 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.67 | -15.73 | -65.61 | 1077 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.33 | -16.74 | -87.66 | 1847 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -44.96 | -98.26 | 4286 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -98.48 | -99.90 | 7803 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.69 | -4.42 | -42.06 | 193 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.79 | -4.77 | -45.23 | 268 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-22T21:00 | Squeeze breakout · 1h | buy | BTC-USD | 21.23 | — | entry signal |
| 2026-12-22T21:00 | Keltner breakout · 1h | buy | BTC-USD | 6.94 | — | entry signal |
| 2026-12-22T21:00 | Bollinger breakout · 1h | buy | BTC-USD | 6.10 | — | entry signal |
| 2026-12-22T21:00 | Bollinger breakout · 1h | sell | DOGE-USD | 6.10 | 0.20 | rebalance down |
| 2026-12-22T21:00 | RSI momentum · 1h | buy | XRP-USD | 2.12 | — | entry signal |
| 2026-12-22T21:00 | RSI momentum · 1h | buy | SOL-USD | 3.40 | — | entry signal |
| 2026-12-22T21:00 | RSI momentum · 1h | buy | ETH-USD | 3.40 | — | entry signal |
| 2026-12-22T21:00 | RSI momentum · 1h | buy | DOGE-USD | 3.40 | — | entry signal |
| 2026-12-22T21:00 | RSI momentum · 1h | buy | BTC-USD | 3.40 | — | entry signal |
| 2026-12-22T21:00 | ROC + volume · 1h | buy | BTC-USD | 7.29 | — | entry signal |
| 2026-12-22T21:00 | ROC + volume · 1h | sell | SOL-USD | 7.31 | 0.05 | rebalance down |
| 2026-12-22T21:00 | Parabolic SAR · 1h | buy | BTC-USD | 5.06 | — | entry signal |
| 2026-12-22T21:00 | Supertrend · 1h | buy | XRP-USD | 3.30 | — | entry signal |
| 2026-12-22T21:00 | Supertrend · 1h | buy | SOL-USD | 3.30 | — | entry signal |
| 2026-12-22T21:00 | Supertrend · 1h | buy | ETH-USD | 3.30 | — | entry signal |
| 2026-12-22T21:00 | Supertrend · 1h | buy | DOGE-USD | 3.30 | — | entry signal |
| 2026-12-22T21:00 | MACD zero-line · 1h | buy | SOL-USD | 16.66 | — | entry signal |
| 2026-12-22T21:00 | MACD zero-line · 1h | buy | DOGE-USD | 16.66 | — | entry signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
