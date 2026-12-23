# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T04:28:05.000105+00:00 · 109619 ticks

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

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.35 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 4020 decisions in 804 calls, $0.0564 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T04:28 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-23T04:28 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-23T04:28 | 4 / 1 / 0 | ETH-USD 67% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.06 | 20.06 | 0 | — | 7.12 | 2.22 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.58 | 1.88 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.85 | 4.85 | 39 | 53.8 | 0.65 | 0.29 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.69 | -0.44 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.27 | 3.51 | -4.07 | 218 |
| 6 | Copy: Insider buying | copy | 102.47 | 2.47 | 90 | 45.6 | 16.42 | 2.25 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.69 | 0.69 | 0 | — | 0.77 | 0.30 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.24 | -1.76 | 0 | — | -4.49 | -0.97 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.70 | -3.30 | 237 | 35.0 | -3.20 | -2.09 | -6.78 | 39 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.89 | -0.39 | -9.40 | 248 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.31 | -5.69 | 0 | — | -6.04 | -1.08 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.67 | -8.33 | 61 | 26.2 | -12.70 | -1.62 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -9.10 | -7.38 | -9.16 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.20 | -1.38 | -13.36 | 63 |
| 20 | Opening range 30m | breakout | 83.75 | -16.25 | 669 | 36.0 | -9.06 | -2.43 | -10.11 | 495 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.30 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.32 | -18.68 | 172 | 41.9 | 1.40 | 0.53 | -7.24 | 81 |
| 23 | Daily: Bullish score | daily | 80.35 | -19.65 | 28 | 21.4 | -12.80 | -2.82 | -15.36 | 19 |
| 24 | Trend pullback · 1h | trend | 80.16 | -19.84 | 151 | 20.5 | -14.06 | -5.44 | -14.35 | 37 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.36 | -21.64 | 3 | 0.0 | -8.91 | -0.62 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 368 | 40.2 | -16.47 | -3.44 | -21.10 | 195 |
| 27 | Parabolic SAR · 1h | trend | 74.62 | -25.38 | 302 | 29.1 | -29.60 | -5.02 | -34.93 | 193 |
| 28 | Opening range 15m | breakout | 74.16 | -25.84 | 863 | 34.1 | -17.24 | -4.22 | -17.78 | 644 |
| 29 | VWAP reversion · 1h | reversion | 72.53 | -27.47 | 244 | 39.8 | -22.39 | -3.97 | -22.82 | 125 |
| 30 | Volume breakout · 1h | breakout | 71.71 | -28.29 | 277 | 35.0 | -15.37 | -6.22 | -16.01 | 65 |
| 31 | Keltner breakout · 1h | breakout | 70.95 | -29.05 | 212 | 28.8 | -24.23 | -4.86 | -30.41 | 151 |
| 32 | ADX DI cross · 1h | trend | 69.62 | -30.38 | 371 | 21.6 | -32.25 | -5.06 | -36.75 | 297 |
| 33 | Connors RSI(2) · 1h | reversion | 69.27 | -30.73 | 324 | 39.5 | -14.80 | -7.12 | -15.61 | 94 |
| 34 | Ichimoku · 1h | trend | 68.45 | -31.55 | 150 | 16.0 | -22.49 | -5.41 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 67.61 | -32.39 | 295 | 28.8 | -27.13 | -5.15 | -34.64 | 201 |
| 36 | Donchian 55/20 · 1h | breakout | 66.99 | -33.01 | 133 | 13.5 | -28.02 | -6.85 | -28.26 | 91 |
| 37 | Daily: Momentum burst | daily | 66.57 | -33.43 | 41 | 14.6 | -33.96 | -4.26 | -37.58 | 36 |
| 38 | Supertrend · 1h | trend | 66.00 | -33.99 | 293 | 24.9 | -29.65 | -4.66 | -34.02 | 199 |
| 39 | MACD zero-line · 1h | trend | 65.27 | -34.73 | 274 | 27.0 | -26.34 | -5.21 | -30.63 | 177 |
| 40 | RSI momentum · 1h | momentum | 64.51 | -35.49 | 268 | 19.0 | -30.73 | -5.74 | -35.75 | 184 |
| 41 | Donchian 20/10 · 1h | breakout | 64.07 | -35.93 | 257 | 23.0 | -29.95 | -5.26 | -35.29 | 185 |
| 42 | Stochastic reversion · 1h | reversion | 61.76 | -38.24 | 618 | 38.5 | -36.66 | -3.63 | -42.10 | 433 |
| 43 | Max aggression: 1-day momentum | meta | 61.50 | -38.50 | 47 | 29.8 | -28.17 | -0.78 | -55.29 | 34 |
| 44 | EMA 20/50 cross · 1h | trend | 60.89 | -39.12 | 184 | 10.9 | -26.75 | -5.74 | -29.58 | 114 |
| 45 | Hold BTC | benchmark | 60.47 | -39.53 | 7 | 14.3 | -43.43 | -4.42 | -50.56 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 60.18 | -39.82 | 786 | 26.1 | -34.89 | -5.06 | -39.22 | 599 |
| 47 | ROC + volume · 1h | momentum | 58.30 | -41.70 | 637 | 29.4 | -34.36 | -5.34 | -40.07 | 320 |
| 48 | Triple EMA stack · 1h | trend | 57.29 | -42.71 | 247 | 15.4 | -30.65 | -6.22 | -33.33 | 154 |
| 49 | EMA 9/21 cross · 1h | trend | 56.22 | -43.78 | 404 | 14.9 | -33.01 | -5.56 | -37.87 | 280 |
| 50 | Max aggression: 5-day momentum | meta | 55.95 | -44.05 | 38 | 34.2 | -58.61 | -2.30 | -67.77 | 24 |
| 51 | OBV trend · 1h | momentum | 55.37 | -44.63 | 473 | 20.1 | -40.90 | -8.69 | -41.71 | 212 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.58 | -8.52 | -61.36 | 643 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.48 | -8.77 | -58.13 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -33.42 | -98.94 | 5379 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.52 | -25.80 | -83.93 | 1354 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.17 | -35.12 | -92.49 | 2241 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.19 | -23.73 | -89.57 | 1809 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.53 | -26.84 | -88.96 | 2133 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.42 | -22.12 | -82.42 | 1743 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.39 | -36.41 | -97.48 | 3271 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.52 | -37.39 | -95.69 | 3206 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.61 | -30.45 | -91.81 | 2171 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.91 | -25.70 | -77.55 | 1468 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -50.36 | -99.73 | 6115 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.38 | -6.32 | -52.76 | 486 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.70 | -26.11 | -91.12 | 2366 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -33.22 | -93.38 | 2980 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.75 | -50.34 | -99.76 | 5777 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.93 | -31.99 | -92.38 | 2115 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.23 | -22.44 | -53.24 | 659 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.91 | -23.75 | -84.77 | 1874 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.64 | -9.41 | -59.45 | 1142 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.99 | -40.54 | -96.18 | 3037 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.72 | -4.61 | -43.17 | 245 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.51 | -5.73 | -49.28 | 482 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -50.69 | -99.18 | 4966 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.92 | -18.49 | -68.81 | 1211 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.33 | -32.76 | -93.70 | 2610 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.59 | -4.39 | -42.45 | 422 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.01 | -4.09 | -45.50 | 266 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.63 | -25.98 | -82.77 | 1557 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -54.95 | -99.73 | 6227 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.44 | -27.29 | -92.49 | 2445 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.61 | -22.17 | -86.65 | 1938 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.65 | -27.59 | -91.69 | 2098 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -44.79 | -98.39 | 3947 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.50 | -39.62 | -90.84 | 2238 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.22 | -23.06 | -66.90 | 811 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.06 | -15.83 | -65.61 | 1077 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.14 | -16.49 | -87.20 | 1835 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.28 | -44.42 | -98.29 | 4289 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -84.92 | -99.90 | 7795 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.86 | -4.10 | -42.06 | 188 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.84 | -4.63 | -45.23 | 266 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-23T01:10 | Triple EMA stack · 1h | buy | ETH-USD | 3.36 | — | entry |
| 2026-12-23T01:10 | Triple EMA stack · 1h | sell | DOGE-USD | 3.36 | -0.11 | stop-loss |
| 2026-12-23T01:10 | EMA 20/50 cross · 1h | sell | DOGE-USD | 4.56 | -0.15 | stop-loss |
| 2026-12-23T01:00 | Three white soldiers · 1h | sell | SOL-USD | 25.02 | -0.36 | exit signal |
| 2026-12-23T01:00 | Volume breakout · 1h | sell | SOL-USD | 10.18 | -0.14 | exit signal |
| 2026-12-23T00:35 | Three white soldiers · 1h | sell | XRP-USD | 24.88 | -0.62 | stop-loss |
| 2026-12-23T00:35 | ROC + volume · 1h | sell | ETH-USD | 14.41 | -0.17 | stop-loss |
| 2026-12-23T00:25 | ROC + volume · 1h | buy | ETH-USD | 11.64 | — | rebalance up |
| 2026-12-23T00:25 | ROC + volume · 1h | sell | DOGE-USD | 11.64 | -0.10 | stop-loss |
| 2026-12-23T00:25 | EMA 20/50 cross · 1h | buy | ETH-USD | 1.75 | — | entry |
| 2026-12-23T00:25 | EMA 20/50 cross · 1h | sell | SOL-USD | 1.75 | -0.06 | stop-loss |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
