# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-22T14:00:05.000151+00:00 · 108761 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.06 (-23.94%)

Closed trades 361, win rate 39.9%, fees £8.99, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-21 | NNI 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12%, JUSH 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 12495 decisions in 2499 calls, $0.1747 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-22T14:00 | 2 / 2 / 1 | cash |  |
| Breezy | 2026-12-22T14:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-22T14:00 | 2 / 3 / 0 | ETH-USD 51% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 2.66 | +12.17% | 10 |
| MFI reversion | BITX | 2.31 | +11.90% | 7 |
| RSI(14) reversion | BITX | 2.25 | +7.91% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |
| CCI reversion | AMZN | 2.10 | +1.81% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.65 | 18.66 | 0 | — | 6.47 | 2.24 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.43 | 2.05 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 3.32 | 0.66 | -20.87 | 26 |
| 4 | Gap and go | momentum | 103.51 | 3.51 | 306 | 35.9 | 12.67 | 3.69 | -4.07 | 213 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | 0.25 | -0.14 | -10.18 | 1 |
| 6 | Copy: Insider buying | copy | 102.63 | 2.62 | 88 | 45.5 | 16.60 | 2.27 | -13.58 | 66 |
| 7 | Three white soldiers · 1h | momentum | 102.62 | 2.62 | 36 | 27.8 | 6.92 | 1.73 | -3.43 | 20 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 101.64 | 1.64 | 0 | — | 2.58 | 0.65 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.53 | -1.47 | 0 | — | -4.99 | -1.14 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -2.11 | -1.10 | -6.78 | 42 |
| 13 | Agent (rotation) | meta | 95.74 | -4.26 | 389 | 35.7 | -2.69 | -0.61 | -9.40 | 240 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.82 | -5.18 | 0 | — | -7.21 | -1.29 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.64 | -8.36 | 60 | 25.0 | -12.75 | -1.68 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -8.96 | -7.27 | -9.48 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.12 | -14.88 | 658 | 36.3 | -5.98 | -1.94 | -10.11 | 499 |
| 20 | Squeeze breakout · 1h | breakout | 84.13 | -15.87 | 107 | 22.4 | -8.68 | -2.48 | -13.94 | 57 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.32 | -1.27 | -26.65 | 4 |
| 22 | Trend pullback · 1h | trend | 80.59 | -19.41 | 150 | 20.7 | -12.50 | -4.90 | -12.73 | 32 |
| 23 | Copy: Cathie Wood (ARKK) | copy | 80.19 | -19.81 | 3 | 0.0 | -8.84 | -0.82 | -27.46 | 1 |
| 24 | Agent (aggressive) | meta | 79.88 | -20.11 | 166 | 41.0 | -6.22 | -1.66 | -10.59 | 82 |
| 25 | Daily: Bullish score | daily | 79.88 | -20.12 | 28 | 21.4 | -12.58 | -3.48 | -15.90 | 22 |
| 26 | Agent | meta | 76.06 | -23.94 | 361 | 39.9 | -19.06 | -4.00 | -23.03 | 194 |
| 27 | Parabolic SAR · 1h | trend | 75.62 | -24.38 | 301 | 29.2 | -28.36 | -4.74 | -34.86 | 192 |
| 28 | Opening range 15m | breakout | 75.39 | -24.61 | 850 | 34.4 | -15.21 | -4.26 | -18.32 | 652 |
| 29 | Volume breakout · 1h | breakout | 73.78 | -26.22 | 261 | 36.0 | -12.28 | -4.96 | -15.93 | 62 |
| 30 | VWAP reversion · 1h | reversion | 73.75 | -26.25 | 241 | 40.2 | -23.07 | -4.11 | -24.24 | 132 |
| 31 | Keltner breakout · 1h | breakout | 72.23 | -27.77 | 199 | 26.1 | -22.61 | -4.54 | -30.37 | 147 |
| 32 | Ichimoku · 1h | trend | 70.02 | -29.98 | 147 | 15.0 | -20.01 | -4.84 | -23.01 | 94 |
| 33 | ADX DI cross · 1h | trend | 70.01 | -29.99 | 368 | 21.2 | -35.12 | -5.52 | -40.08 | 305 |
| 34 | Donchian 55/20 · 1h | breakout | 69.79 | -30.21 | 128 | 14.1 | -26.04 | -6.49 | -29.01 | 88 |
| 35 | Connors RSI(2) · 1h | reversion | 69.59 | -30.41 | 317 | 39.1 | -14.16 | -6.79 | -14.71 | 85 |
| 36 | Daily: Momentum burst | daily | 68.33 | -31.67 | 41 | 14.6 | -32.48 | -4.26 | -38.38 | 42 |
| 37 | Bollinger breakout · 1h | breakout | 67.85 | -32.15 | 283 | 26.9 | -26.54 | -5.00 | -34.54 | 196 |
| 38 | MACD zero-line · 1h | trend | 67.56 | -32.44 | 261 | 25.3 | -20.49 | -3.83 | -27.86 | 172 |
| 39 | Supertrend · 1h | trend | 66.84 | -33.16 | 284 | 23.2 | -29.40 | -4.73 | -34.41 | 197 |
| 40 | RSI momentum · 1h | momentum | 65.99 | -34.01 | 262 | 17.9 | -28.96 | -5.34 | -35.64 | 178 |
| 41 | Donchian 20/10 · 1h | breakout | 65.47 | -34.53 | 247 | 19.8 | -28.19 | -4.83 | -35.27 | 179 |
| 42 | EMA 20/50 cross · 1h | trend | 63.05 | -36.95 | 179 | 11.2 | -25.76 | -5.21 | -31.12 | 114 |
| 43 | Max aggression: 1-day momentum | meta | 62.54 | -37.45 | 46 | 30.4 | -26.88 | -0.70 | -55.29 | 33 |
| 44 | Max aggression: 5-day momentum | meta | 60.82 | -39.18 | 37 | 35.1 | -55.22 | -2.04 | -67.77 | 23 |
| 45 | Stochastic reversion · 1h | reversion | 60.52 | -39.48 | 613 | 38.2 | -36.84 | -3.68 | -40.81 | 437 |
| 46 | Heikin-Ashi · 1h | trend | 60.31 | -39.69 | 777 | 26.3 | -35.28 | -5.13 | -39.32 | 595 |
| 47 | ROC + volume · 1h | momentum | 59.61 | -40.39 | 617 | 28.5 | -32.12 | -4.84 | -39.87 | 313 |
| 48 | Triple EMA stack · 1h | trend | 59.31 | -40.69 | 240 | 15.4 | -29.24 | -5.85 | -34.16 | 150 |
| 49 | Hold BTC | benchmark | 57.95 | -42.05 | 7 | 14.3 | -46.74 | -5.27 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.36 | -42.64 | 399 | 14.3 | -32.06 | -5.43 | -38.21 | 285 |
| 51 | OBV trend · 1h | momentum | 56.81 | -43.19 | 466 | 19.7 | -38.04 | -8.09 | -41.13 | 210 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.81 | -8.41 | -59.63 | 636 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.75 | -8.35 | -56.13 | 598 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -33.97 | -98.91 | 5333 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.76 | -26.22 | -83.78 | 1333 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.40 | -36.76 | -92.41 | 2236 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.56 | -24.80 | -89.57 | 1794 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.90 | -28.31 | -88.90 | 2111 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.88 | -21.70 | -81.88 | 1729 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.49 | -38.17 | -97.51 | 3248 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.75 | -40.23 | -95.75 | 3192 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.90 | -31.40 | -91.90 | 2166 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.65 | -27.10 | -77.65 | 1470 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -49.02 | -99.74 | 6142 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.75 | -6.69 | -52.84 | 481 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.23 | -28.23 | -91.27 | 2367 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.92 | -31.85 | -92.92 | 2951 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -56.04 | -99.77 | 5789 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.33 | -35.98 | -92.33 | 2085 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.10 | -23.03 | -53.30 | 652 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.61 | -25.93 | -84.72 | 1858 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.02 | -8.99 | -58.54 | 1133 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.16 | -44.24 | -96.16 | 3033 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.09 | -4.31 | -42.34 | 219 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.01 | -6.52 | -50.48 | 481 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -50.93 | -99.19 | 4972 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.01 | -20.13 | -69.09 | 1210 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.70 | -36.83 | -93.72 | 2595 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.03 | -4.12 | -45.17 | 273 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.76 | -4.58 | -43.37 | 420 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.63 | -29.75 | -82.69 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -54.93 | -99.74 | 6228 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.82 | -28.14 | -92.83 | 2477 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.80 | -22.35 | -86.99 | 1948 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.77 | -28.02 | -91.80 | 2094 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.44 | -46.58 | -98.44 | 3966 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.87 | -41.74 | -90.88 | 2212 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.94 | -29.29 | -67.96 | 798 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.90 | -16.78 | -64.97 | 1064 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.52 | -16.99 | -87.71 | 1822 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -44.71 | -98.32 | 4289 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -94.14 | -99.90 | 7806 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -34.08 | -4.48 | -42.06 | 194 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -36.79 | -4.55 | -44.18 | 246 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-22T14:00 | ADX DI cross · 1h | sell | BTC-USD | 5.33 | -0.06 | exit signal |
| 2026-12-22T14:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 2.97 | -0.05 | exit signal |
| 2026-12-22T11:00 | Stochastic reversion · 1h | sell | DOGE-USD | 15.29 | 0.18 | exit signal |
| 2026-12-22T11:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 3.02 | — | entry signal |
| 2026-12-22T10:00 | ADX DI cross · 1h | buy | BTC-USD | 5.39 | — | entry signal |
| 2026-12-22T08:00 | Stochastic reversion · 1h | buy | XRP-USD | 15.11 | — | entry signal |
| 2026-12-22T08:00 | Stochastic reversion · 1h | buy | ETH-USD | 15.11 | — | entry signal |
| 2026-12-22T08:00 | Stochastic reversion · 1h | buy | DOGE-USD | 15.11 | — | entry signal |
| 2026-12-22T05:30 | Bollinger breakout · 1h | sell | ETH-USD | 4.72 | -0.16 | stop-loss |
| 2026-12-22T05:30 | Bollinger breakout · 1h | sell | BTC-USD | 4.75 | -0.12 | stop-loss |
| 2026-12-22T05:30 | ADX DI cross · 1h | sell | BTC-USD | 4.90 | -0.13 | stop-loss |
| 2026-12-22T05:00 | ADX DI cross · 1h | sell | ETH-USD | 4.94 | -0.09 | exit signal |
| 2026-12-22T04:00 | Stochastic reversion · 1h | sell | XRP-USD | 15.12 | 0.08 | exit signal |
| 2026-12-22T04:00 | Stochastic reversion · 1h | sell | DOGE-USD | 15.16 | 0.19 | exit signal |
| 2026-12-22T04:00 | Bollinger breakout · 1h | buy | ETH-USD | 4.87 | — | entry signal |
| 2026-12-22T04:00 | Bollinger breakout · 1h | buy | BTC-USD | 4.87 | — | entry signal |
| 2026-12-22T04:00 | ADX DI cross · 1h | buy | ETH-USD | 5.03 | — | entry signal |
| 2026-12-22T04:00 | ADX DI cross · 1h | buy | BTC-USD | 5.03 | — | entry signal |
| 2026-12-22T04:00 | Supertrend · 1h | buy | BTC-USD | 2.91 | — | entry signal |
| 2026-12-22T03:00 | Stochastic reversion · 1h | sell | BTC-USD | 15.15 | 0.17 | exit signal |
| 2026-12-22T02:55 | Stochastic reversion · 1h | buy | XRP-USD | 3.03 | — | rebalance up |
| 2026-12-22T02:00 | VWAP reversion · 1h | sell | BTC-USD | 18.40 | -0.22 | exit signal |
| 2026-12-21T23:00 | Stochastic reversion · 1h | buy | DOGE-USD | 3.12 | — | rebalance up |
| 2026-12-21T23:00 | Stochastic reversion · 1h | buy | BTC-USD | 3.01 | — | rebalance up |
| 2026-12-21T23:00 | Stochastic reversion · 1h | sell | SOL-USD | 12.15 | 0.07 | exit signal |
| 2026-12-21T22:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 17.37 | -0.03 | exit signal |
| 2026-12-21T21:00 | Stochastic reversion · 1h | buy | DOGE-USD | 11.85 | — | entry signal |
| 2026-12-21T21:00 | Stochastic reversion · 1h | buy | BTC-USD | 11.97 | — | entry signal |
| 2026-12-21T21:00 | Stochastic reversion · 1h | sell | XRP-USD | 3.01 | -0.02 | rebalance down |
| 2026-12-21T21:00 | Stochastic reversion · 1h | sell | SOL-USD | 3.02 | -0.04 | rebalance down |
| 2026-12-21T20:55 | Agent | sell | NVDA | 15.23 | -0.02 | selected signal exited |
| 2026-12-21T20:55 | Opening range 30m | sell | COIN | 21.26 | -0.00 | end-of-day flatten |
| 2026-12-21T20:55 | Opening range 15m | sell | SQQQ | 18.88 | -0.10 | end-of-day flatten |
| 2026-12-21T20:55 | Opening range 15m | sell | COIN | 18.73 | -0.00 | end-of-day flatten |
| 2026-12-21T20:50 | Agent (rotation) | sell | TSLA | 7.83 | -0.20 | selected signal exited |
| 2026-12-21T20:50 | Squeeze breakout · 1h | sell | TSLA | 19.83 | 0.58 | stop-loss |
| 2026-12-21T20:50 | Keltner breakout · 1h | sell | TSLA | 3.82 | 0.11 | stop-loss |
| 2026-12-21T20:50 | Bollinger breakout · 1h | buy | UPRO | 3.53 | — | rebalance up |
| 2026-12-21T20:50 | Bollinger breakout · 1h | sell | TSLA | 3.57 | 0.10 | stop-loss |
| 2026-12-21T20:50 | Opening range 30m | buy | COIN | 4.27 | — | rebalance up |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
