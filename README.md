# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T12:25:05.000119+00:00 · 110093 ticks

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
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 11130 decisions in 2226 calls, $0.1558 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T12:25 | 1 / 4 / 0 | SOL-USD 17% |  |
| Breezy | 2026-12-23T12:25 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-23T12:25 | 3 / 2 / 0 | ETH-USD 70% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.16 | +16.17% | 12 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| CCI reversion | AMZN | 2.38 | +1.99% | 9 |
| MFI reversion | BITX | 2.31 | +11.90% | 7 |
| RSI(14) reversion | BITX | 2.25 | +7.91% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.16 | 20.16 | 0 | — | 7.12 | 2.22 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.85 | 4.85 | 39 | 53.8 | 0.65 | 0.29 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.69 | -0.44 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.27 | 3.51 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.55 | 2.55 | 90 | 45.6 | 16.42 | 2.25 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.77 | 0.77 | 0 | — | 0.77 | 0.30 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.33 | -1.68 | 0 | — | -4.49 | -0.97 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.70 | -3.30 | 237 | 35.0 | -3.20 | -2.09 | -6.78 | 39 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.89 | -0.39 | -9.40 | 248 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.39 | -5.61 | 0 | — | -6.04 | -1.08 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.67 | -8.33 | 61 | 26.2 | -12.70 | -1.62 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.20 | -1.38 | -13.36 | 63 |
| 20 | Opening range 30m | breakout | 83.75 | -16.25 | 669 | 36.0 | -9.06 | -2.43 | -10.11 | 495 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.30 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.32 | -18.68 | 172 | 41.9 | 1.40 | 0.53 | -7.24 | 81 |
| 23 | Daily: Bullish score | daily | 80.40 | -19.60 | 28 | 21.4 | -12.80 | -2.82 | -15.36 | 19 |
| 24 | Trend pullback · 1h | trend | 80.13 | -19.87 | 151 | 20.5 | -14.13 | -5.47 | -14.71 | 39 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.43 | -21.57 | 3 | 0.0 | -8.91 | -0.62 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 368 | 40.2 | -16.47 | -3.44 | -21.10 | 195 |
| 27 | Parabolic SAR · 1h | trend | 74.67 | -25.33 | 303 | 29.0 | -29.62 | -5.03 | -34.93 | 193 |
| 28 | Opening range 15m | breakout | 74.16 | -25.84 | 863 | 34.1 | -17.24 | -4.22 | -17.78 | 644 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -22.31 | -3.97 | -22.82 | 123 |
| 30 | Volume breakout · 1h | breakout | 71.73 | -28.27 | 277 | 35.0 | -15.37 | -6.22 | -16.01 | 65 |
| 31 | Keltner breakout · 1h | breakout | 71.01 | -28.99 | 212 | 28.8 | -24.66 | -4.96 | -30.41 | 152 |
| 32 | ADX DI cross · 1h | trend | 69.68 | -30.32 | 371 | 21.6 | -31.66 | -4.93 | -36.29 | 294 |
| 33 | Connors RSI(2) · 1h | reversion | 69.49 | -30.51 | 327 | 40.1 | -14.59 | -6.99 | -15.61 | 94 |
| 34 | Ichimoku · 1h | trend | 68.51 | -31.49 | 150 | 16.0 | -22.49 | -5.41 | -23.71 | 97 |
| 35 | Bollinger breakout · 1h | breakout | 67.66 | -32.34 | 295 | 28.8 | -27.13 | -5.15 | -34.64 | 201 |
| 36 | Donchian 55/20 · 1h | breakout | 67.03 | -32.97 | 133 | 13.5 | -28.02 | -6.85 | -28.26 | 91 |
| 37 | Daily: Momentum burst | daily | 66.63 | -33.37 | 41 | 14.6 | -33.96 | -4.26 | -37.58 | 36 |
| 38 | Supertrend · 1h | trend | 66.07 | -33.93 | 294 | 24.8 | -29.62 | -4.65 | -34.02 | 199 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -26.03 | -5.12 | -30.31 | 176 |
| 40 | RSI momentum · 1h | momentum | 64.61 | -35.39 | 268 | 19.0 | -30.66 | -5.73 | -35.75 | 184 |
| 41 | Donchian 20/10 · 1h | breakout | 64.13 | -35.87 | 257 | 23.0 | -29.84 | -5.23 | -35.29 | 185 |
| 42 | Stochastic reversion · 1h | reversion | 61.80 | -38.20 | 618 | 38.5 | -36.78 | -3.65 | -41.95 | 433 |
| 43 | Max aggression: 1-day momentum | meta | 61.56 | -38.44 | 47 | 29.8 | -28.17 | -0.78 | -55.29 | 34 |
| 44 | EMA 20/50 cross · 1h | trend | 60.96 | -39.04 | 184 | 10.9 | -26.83 | -5.76 | -29.58 | 114 |
| 45 | Hold BTC | benchmark | 60.92 | -39.08 | 7 | 14.3 | -42.28 | -4.37 | -49.89 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 60.23 | -39.77 | 786 | 26.1 | -35.04 | -5.09 | -39.22 | 600 |
| 47 | ROC + volume · 1h | momentum | 58.34 | -41.66 | 637 | 29.4 | -34.36 | -5.34 | -40.07 | 320 |
| 48 | Triple EMA stack · 1h | trend | 57.34 | -42.66 | 247 | 15.4 | -30.57 | -6.19 | -33.33 | 155 |
| 49 | EMA 9/21 cross · 1h | trend | 56.31 | -43.69 | 404 | 14.9 | -31.49 | -5.26 | -36.49 | 274 |
| 50 | Max aggression: 5-day momentum | meta | 55.95 | -44.05 | 38 | 34.2 | -58.61 | -2.30 | -67.77 | 24 |
| 51 | OBV trend · 1h | momentum | 55.42 | -44.58 | 473 | 20.1 | -40.88 | -8.68 | -41.71 | 213 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.73 | -8.31 | -60.56 | 638 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.64 | -8.83 | -57.97 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.95 | -34.27 | -98.95 | 5405 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.42 | -25.99 | -83.65 | 1355 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.18 | -36.11 | -92.36 | 2245 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.07 | -23.89 | -89.38 | 1808 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.50 | -27.31 | -88.74 | 2135 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.83 | -22.56 | -82.85 | 1756 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.42 | -37.54 | -97.42 | 3279 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.54 | -38.39 | -95.61 | 3212 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.64 | -30.53 | -91.71 | 2175 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.00 | -26.01 | -77.48 | 1473 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -50.85 | -99.71 | 6092 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.38 | -6.31 | -52.76 | 485 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.66 | -26.60 | -90.93 | 2366 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.42 | -33.57 | -93.42 | 2985 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -52.01 | -99.75 | 5773 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.90 | -32.61 | -92.25 | 2119 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.46 | -22.82 | -53.46 | 661 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.90 | -23.86 | -84.71 | 1875 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.92 | -9.48 | -59.53 | 1143 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.08 | -42.47 | -96.13 | 3051 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.37 | -4.57 | -38.43 | 231 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.50 | -5.72 | -49.28 | 482 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -51.11 | -99.16 | 4955 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.83 | -18.70 | -68.53 | 1214 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.31 | -33.54 | -93.56 | 2611 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.67 | -3.89 | -45.08 | 261 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.50 | -4.38 | -42.36 | 422 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.46 | -26.15 | -82.58 | 1554 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -55.60 | -99.72 | 6215 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.33 | -27.30 | -92.38 | 2434 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.20 | -22.14 | -86.30 | 1925 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.50 | -27.69 | -91.53 | 2093 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -45.34 | -98.36 | 3940 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.40 | -40.15 | -90.65 | 2234 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.01 | -23.33 | -66.53 | 809 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.06 | -16.02 | -65.36 | 1077 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.48 | -16.44 | -86.66 | 1814 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -44.66 | -98.23 | 4277 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -94.56 | -99.90 | 7813 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.94 | -4.12 | -42.06 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -36.55 | -4.26 | -45.23 | 258 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-23T12:00 | Stochastic reversion · 1h | buy | SOL-USD | 6.18 | — | entry signal |
| 2026-12-23T10:00 | Parabolic SAR · 1h | sell | BTC-USD | 5.05 | -0.01 | exit signal |
| 2026-12-23T09:00 | MACD zero-line · 1h | sell | BTC-USD | 13.29 | 0.01 | exit signal |
| 2026-12-23T08:00 | Connors RSI(2) · 1h | sell | SOL-USD | 17.48 | 0.15 | exit signal |
| 2026-12-23T08:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 17.34 | 0.02 | exit signal |
| 2026-12-23T08:00 | Trend pullback · 1h | buy | SOL-USD | 19.94 | — | entry signal |
| 2026-12-23T08:00 | Trend pullback · 1h | buy | DOGE-USD | 20.07 | — | entry signal |
| 2026-12-23T07:00 | Connors RSI(2) · 1h | sell | XRP-USD | 17.33 | 0.01 | exit signal |
| 2026-12-23T07:00 | Supertrend · 1h | sell | DOGE-USD | 3.22 | -0.08 | exit signal |
| 2026-12-23T06:00 | MACD zero-line · 1h | sell | DOGE-USD | 16.25 | -0.35 | exit signal |
| 2026-12-23T05:00 | Triple EMA stack · 1h | buy | XRP-USD | 3.98 | — | entry signal |
| 2026-12-23T04:00 | Connors RSI(2) · 1h | buy | XRP-USD | 17.33 | — | entry signal |
| 2026-12-23T04:00 | Connors RSI(2) · 1h | buy | SOL-USD | 17.33 | — | entry signal |
| 2026-12-23T04:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 17.33 | — | entry signal |
| 2026-12-23T04:00 | Volume breakout · 1h | sell | XRP-USD | 17.87 | -0.19 | exit signal |
| 2026-12-23T04:00 | Volume breakout · 1h | sell | BTC-USD | 14.37 | -0.05 | exit signal |
| 2026-12-23T04:00 | Trend pullback · 1h | sell | SOL-USD | 19.85 | -0.29 | exit signal |
| 2026-12-23T04:00 | Supertrend · 1h | sell | SOL-USD | 3.21 | -0.10 | exit signal |
| 2026-12-23T03:15 | Volume breakout · 1h | buy | XRP-USD | 3.60 | — | rebalance up |
| 2026-12-23T03:00 | Volume breakout · 1h | sell | DOGE-USD | 14.36 | -0.18 | exit signal |
| 2026-12-23T03:00 | Trend pullback · 1h | buy | SOL-USD | 20.14 | — | entry signal |
| 2026-12-23T03:00 | Trend pullback · 1h | buy | ETH-USD | 20.14 | — | entry signal |
| 2026-12-23T02:10 | Volume breakout · 1h | buy | XRP-USD | 3.73 | — | rebalance up |
| 2026-12-23T02:10 | Volume breakout · 1h | buy | DOGE-USD | 4.24 | — | rebalance up |
| 2026-12-23T02:10 | Volume breakout · 1h | buy | BTC-USD | 4.20 | — | rebalance up |
| 2026-12-23T02:10 | Volume breakout · 1h | sell | ETH-USD | 10.11 | -0.39 | stop-loss |
| 2026-12-23T02:10 | Donchian 55/20 · 1h | sell | BTC-USD | 5.93 | -0.18 | stop-loss |
| 2026-12-23T02:10 | OBV trend · 1h | buy | ETH-USD | 2.86 | — | entry |
| 2026-12-23T02:10 | OBV trend · 1h | sell | BTC-USD | 2.86 | -0.09 | stop-loss |
| 2026-12-23T02:10 | MACD zero-line · 1h | sell | ETH-USD | 13.09 | -0.42 | stop-loss |
| 2026-12-23T02:10 | Triple EMA stack · 1h | sell | BTC-USD | 3.98 | -0.12 | stop-loss |
| 2026-12-23T02:10 | EMA 20/50 cross · 1h | sell | BTC-USD | 4.57 | -0.14 | stop-loss |
| 2026-12-23T02:05 | RSI momentum · 1h | sell | SOL-USD | 3.30 | -0.10 | stop-loss |
| 2026-12-23T02:05 | MACD zero-line · 1h | sell | SOL-USD | 16.24 | -0.44 | stop-loss |
| 2026-12-23T02:05 | EMA 9/21 cross · 1h | sell | SOL-USD | 2.73 | -0.08 | stop-loss |
| 2026-12-23T02:00 | EMA 20/50 cross · 1h | buy | XRP-USD | 4.35 | — | entry signal |
| 2026-12-23T01:35 | MACD zero-line · 1h | buy | SOL-USD | 3.42 | — | rebalance up |
| 2026-12-23T01:35 | MACD zero-line · 1h | buy | DOGE-USD | 3.34 | — | rebalance up |
| 2026-12-23T01:35 | MACD zero-line · 1h | sell | XRP-USD | 13.11 | -0.37 | stop-loss |
| 2026-12-23T01:10 | Donchian 55/20 · 1h | sell | DOGE-USD | 3.34 | -0.11 | stop-loss |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
