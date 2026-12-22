# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T21:00:05.000109+00:00 · 109174 ticks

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

Today: 47523 decisions in 3738 calls, $0.5848 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T21:00 | 3 / 2 / 0 | cash |  |
| Breezy | 2026-12-22T21:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-22T21:00 | 5 / 0 / 0 | BTC-USD 58% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 119.97 | 19.97 | 0 | — | 7.22 | 2.36 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.85 | 4.85 | 39 | 53.8 | 0.65 | 0.29 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.69 | -0.28 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.07 | 3.45 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.30 | 2.30 | 90 | 45.6 | 16.41 | 2.25 | -13.58 | 68 |
| 7 | Three white soldiers · 1h | momentum | 101.44 | 1.44 | 37 | 29.7 | 5.79 | 1.47 | -3.43 | 21 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.22 | 0.22 | 0 | — | 0.48 | 0.24 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.05 | -1.95 | 0 | — | -4.51 | -0.94 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.70 | -3.30 | 237 | 35.0 | -3.20 | -2.09 | -6.78 | 39 |
| 13 | Agent (rotation) | meta | 95.57 | -4.42 | 395 | 35.4 | -2.80 | -0.63 | -9.40 | 249 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 93.98 | -6.02 | 0 | — | -6.20 | -1.10 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.67 | -8.33 | 61 | 26.2 | -12.70 | -1.69 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.78 | -15.22 | 107 | 22.4 | -6.03 | -1.65 | -13.36 | 63 |
| 20 | Opening range 30m | breakout | 83.75 | -16.25 | 669 | 36.0 | -9.06 | -2.61 | -10.11 | 495 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.30 | -0.89 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.32 | -18.68 | 172 | 41.9 | 2.12 | 0.76 | -7.24 | 80 |
| 23 | Trend pullback · 1h | trend | 80.56 | -19.44 | 150 | 20.7 | -13.54 | -5.23 | -13.99 | 35 |
| 24 | Daily: Bullish score | daily | 80.24 | -19.76 | 28 | 21.4 | -12.80 | -3.26 | -15.36 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.94 | -22.06 | 3 | 0.0 | -9.24 | -0.83 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 368 | 40.2 | -16.20 | -3.37 | -21.10 | 195 |
| 27 | Parabolic SAR · 1h | trend | 74.23 | -25.77 | 302 | 29.1 | -29.55 | -5.00 | -34.93 | 192 |
| 28 | Opening range 15m | breakout | 74.16 | -25.84 | 863 | 34.1 | -17.24 | -4.60 | -17.78 | 644 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -24.08 | -4.31 | -24.52 | 134 |
| 30 | Volume breakout · 1h | breakout | 72.23 | -27.77 | 272 | 35.3 | -14.38 | -5.76 | -16.01 | 62 |
| 31 | Keltner breakout · 1h | breakout | 70.78 | -29.22 | 210 | 28.6 | -24.53 | -4.90 | -30.41 | 151 |
| 32 | ADX DI cross · 1h | trend | 69.48 | -30.52 | 371 | 21.6 | -32.82 | -5.15 | -37.28 | 300 |
| 33 | Connors RSI(2) · 1h | reversion | 69.31 | -30.69 | 324 | 39.5 | -14.76 | -7.10 | -15.61 | 91 |
| 34 | Ichimoku · 1h | trend | 68.19 | -31.81 | 150 | 16.0 | -22.65 | -5.43 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.47 | -32.53 | 292 | 28.4 | -27.50 | -5.22 | -34.64 | 201 |
| 36 | Donchian 55/20 · 1h | breakout | 67.15 | -32.85 | 131 | 13.7 | -27.26 | -6.66 | -28.24 | 87 |
| 37 | MACD zero-line · 1h | trend | 66.49 | -33.51 | 271 | 27.3 | -24.77 | -4.90 | -30.60 | 175 |
| 38 | Daily: Momentum burst | daily | 66.33 | -33.67 | 41 | 14.6 | -34.08 | -4.41 | -37.58 | 36 |
| 39 | Supertrend · 1h | trend | 66.04 | -33.96 | 292 | 25.0 | -30.18 | -4.76 | -34.52 | 200 |
| 40 | RSI momentum · 1h | momentum | 64.51 | -35.49 | 267 | 19.1 | -30.62 | -5.69 | -35.75 | 184 |
| 41 | Donchian 20/10 · 1h | breakout | 63.98 | -36.02 | 257 | 23.0 | -29.76 | -5.20 | -35.29 | 185 |
| 42 | Stochastic reversion · 1h | reversion | 61.60 | -38.40 | 618 | 38.5 | -37.36 | -3.73 | -42.43 | 438 |
| 43 | Max aggression: 1-day momentum | meta | 61.45 | -38.55 | 47 | 29.8 | -28.11 | -0.78 | -55.29 | 34 |
| 44 | EMA 20/50 cross · 1h | trend | 61.17 | -38.83 | 181 | 11.0 | -25.94 | -5.52 | -29.64 | 108 |
| 45 | Hold BTC | benchmark | 60.34 | -39.66 | 7 | 14.3 | -44.63 | -4.80 | -51.59 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 59.91 | -40.09 | 786 | 26.1 | -34.84 | -5.04 | -39.22 | 598 |
| 47 | ROC + volume · 1h | momentum | 58.28 | -41.72 | 633 | 29.2 | -34.09 | -5.28 | -40.07 | 320 |
| 48 | Triple EMA stack · 1h | trend | 57.40 | -42.60 | 245 | 15.5 | -30.19 | -6.11 | -33.33 | 150 |
| 49 | EMA 9/21 cross · 1h | trend | 56.25 | -43.76 | 403 | 14.9 | -32.21 | -5.40 | -37.25 | 277 |
| 50 | Max aggression: 5-day momentum ⏸ | meta | 55.95 | -44.05 | 38 | 34.2 | -58.63 | -2.30 | -67.77 | 24 |
| 51 | OBV trend · 1h | momentum | 55.29 | -44.71 | 472 | 20.1 | -39.89 | -8.42 | -41.68 | 206 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.36 | -8.48 | -61.17 | 648 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.51 | -9.06 | -58.81 | 601 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -34.37 | -98.92 | 5353 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.38 | -26.12 | -83.90 | 1353 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.23 | -36.76 | -92.48 | 2240 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.29 | -24.53 | -89.60 | 1808 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.60 | -28.03 | -88.96 | 2133 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.10 | -21.93 | -82.10 | 1736 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.43 | -38.37 | -97.50 | 3274 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.50 | -38.54 | -95.63 | 3172 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.63 | -30.64 | -91.84 | 2169 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.94 | -26.35 | -77.55 | 1467 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -49.98 | -99.73 | 6129 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.00 | -6.29 | -52.76 | 486 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.90 | -27.65 | -91.20 | 2369 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -32.15 | -93.09 | 2954 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -54.84 | -99.77 | 5784 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.06 | -34.74 | -92.38 | 2115 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.23 | -23.14 | -53.24 | 659 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.01 | -25.00 | -84.64 | 1869 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.57 | -9.38 | -59.45 | 1141 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.06 | -43.51 | -96.18 | 3036 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.50 | -4.04 | -36.95 | 220 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.80 | -5.79 | -49.79 | 487 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -51.49 | -99.18 | 4968 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.10 | -19.22 | -68.81 | 1211 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.48 | -35.89 | -93.70 | 2610 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.71 | -4.41 | -42.45 | 422 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.18 | -4.11 | -45.66 | 266 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.04 | -28.46 | -82.76 | 1557 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.76 | -99.74 | 6235 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.63 | -28.33 | -92.68 | 2455 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.02 | -22.50 | -87.17 | 1948 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.71 | -27.93 | -91.73 | 2096 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.41 | -46.87 | -98.41 | 3951 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.60 | -41.59 | -90.96 | 2240 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.76 | -26.64 | -66.71 | 807 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.40 | -16.44 | -65.61 | 1077 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.36 | -16.74 | -87.69 | 1848 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.28 | -44.97 | -98.28 | 4293 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -99.55 | -99.90 | 7801 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.69 | -4.42 | -42.06 | 193 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.16 | -4.53 | -45.23 | 264 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-22T21:00 | MACD zero-line · 1h | buy | BTC-USD | 16.66 | — | entry signal |
| 2026-12-22T21:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 2.64 | — | entry signal |
| 2026-12-22T21:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 2.81 | — | entry signal |
| 2026-12-22T21:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 2.81 | — | entry signal |
| 2026-12-22T20:55 | Day trade: Stocks in Play ORB | sell | ETHU | 25.05 | 1.16 | target is flat |
| 2026-12-22T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | SQQQ | 104.85 | -1.30 | target is flat |
| 2026-12-22T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | SQQQ | 87.43 | -0.27 | target is flat |
| 2026-12-22T20:55 | Day trade: ORB 5m · TQQQ/SQQQ | sell | SQQQ | 91.67 | 0.03 | target is flat |
| 2026-12-22T20:55 | Ichimoku · 1h | buy | META | 3.33 | — | rebalance up |
| 2026-12-22T20:55 | Opening range 30m | sell | TSLA | 21.00 | 0.02 | end-of-day flatten |
| 2026-12-22T20:55 | Opening range 30m | sell | META | 16.85 | -0.05 | end-of-day flatten |
| 2026-12-22T20:55 | Opening range 30m | sell | GOOGL | 21.00 | 0.02 | end-of-day flatten |
| 2026-12-22T20:55 | Opening range 15m | sell | TSLA | 18.73 | 0.15 | end-of-day flatten |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
