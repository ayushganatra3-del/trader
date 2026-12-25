# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-25T10:15:05.000155+00:00 · 112804 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.58 (-23.42%)

Closed trades 373, win rate 40.5%, fees £9.17, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, PRLD 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-24)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 20.14 · VIX 14.82 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.3, PLTR 6.0, SPY 5.8, QQQ 5.6, META 5.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 9135 decisions in 1827 calls, $0.1273 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-25T10:15 | 0 / 5 / 0 | cash |  |
| Breezy | 2026-12-25T10:15 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-25T10:15 | 2 / 3 / 0 | ETH-USD 67% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | AMZN | 3.19 | +1.37% | 9 |
| CCI reversion | SOXL | 2.81 | +16.14% | 14 |
| Stochastic reversion | SOXL | 2.56 | +14.20% | 10 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| EMA 9/21 cross | ETHU | 2.40 | +17.10% | 7 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.91 | 20.91 | 0 | — | 8.61 | 2.74 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.89 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 1.19 | 0.36 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.97 | 3.97 | 315 | 36.5 | 13.76 | 3.86 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.72 | 3.72 | 91 | 45.1 | 21.02 | 2.78 | -12.34 | 69 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.85 | -0.39 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.20 | 2.20 | 0 | — | 0.74 | 0.29 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.32 | 0.32 | 39 | 28.2 | 4.60 | 1.18 | -3.82 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.73 | -0.27 | 0 | — | -2.75 | -0.48 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.90 | -3.10 | 250 | 35.6 | -5.12 | -4.16 | -7.14 | 40 |
| 13 | Agent (rotation) | meta | 96.60 | -3.40 | 405 | 37.0 | -1.19 | -0.21 | -8.90 | 244 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.55 | -4.46 | 0 | — | -5.67 | -0.98 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.14 | -4.86 | 62 | 27.4 | -8.83 | -1.04 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.83 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.79 | -13.21 | 114 | 27.2 | -3.83 | -0.97 | -12.40 | 63 |
| 20 | Opening range 30m | breakout | 84.59 | -15.41 | 683 | 36.3 | -6.57 | -1.81 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.23 | -18.77 | 176 | 42.0 | -2.89 | -0.80 | -8.49 | 85 |
| 23 | Daily: Bullish score | daily | 80.73 | -19.27 | 28 | 21.4 | -9.66 | -2.44 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 80.52 | -19.48 | 158 | 22.2 | -10.68 | -3.81 | -14.18 | 48 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.85 | -20.15 | 3 | 0.0 | -5.71 | -0.40 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 373 | 40.5 | -17.25 | -3.57 | -21.58 | 205 |
| 27 | Parabolic SAR · 1h | trend | 76.52 | -23.48 | 310 | 30.0 | -25.31 | -4.13 | -33.35 | 210 |
| 28 | Opening range 15m | breakout | 73.64 | -26.36 | 887 | 34.0 | -15.72 | -4.16 | -18.78 | 655 |
| 29 | VWAP reversion · 1h | reversion | 73.08 | -26.92 | 248 | 40.7 | -21.35 | -3.73 | -22.82 | 125 |
| 30 | Keltner breakout · 1h | breakout | 71.68 | -28.32 | 216 | 29.6 | -27.16 | -5.77 | -31.43 | 168 |
| 31 | Volume breakout · 1h | breakout | 71.02 | -28.98 | 284 | 34.5 | -17.42 | -6.75 | -17.42 | 69 |
| 32 | ADX DI cross · 1h | trend | 70.91 | -29.09 | 372 | 21.8 | -29.58 | -4.49 | -36.41 | 296 |
| 33 | Bollinger breakout · 1h | breakout | 69.96 | -30.04 | 301 | 29.9 | -22.38 | -4.22 | -32.17 | 206 |
| 34 | Ichimoku · 1h | trend | 69.87 | -30.13 | 152 | 15.8 | -20.55 | -4.69 | -23.81 | 106 |
| 35 | Connors RSI(2) · 1h | reversion | 69.60 | -30.40 | 338 | 40.5 | -14.17 | -6.69 | -15.43 | 100 |
| 36 | Daily: Momentum burst | daily | 69.22 | -30.78 | 51 | 31.4 | -30.09 | -3.61 | -37.58 | 34 |
| 37 | Donchian 55/20 · 1h | breakout | 68.05 | -31.95 | 134 | 13.4 | -25.57 | -6.15 | -27.56 | 96 |
| 38 | Supertrend · 1h | trend | 67.13 | -32.87 | 300 | 24.7 | -26.35 | -4.07 | -33.24 | 207 |
| 39 | Max aggression: 1-day momentum | meta | 66.68 | -33.32 | 49 | 30.6 | -19.03 | -0.25 | -55.29 | 35 |
| 40 | RSI momentum · 1h | momentum | 66.45 | -33.55 | 270 | 18.9 | -27.18 | -4.75 | -34.57 | 189 |
| 41 | Donchian 20/10 · 1h | breakout | 65.35 | -34.65 | 262 | 23.3 | -24.77 | -4.54 | -32.18 | 185 |
| 42 | MACD zero-line · 1h | trend | 64.98 | -35.02 | 276 | 27.2 | -24.47 | -4.78 | -28.50 | 174 |
| 43 | Hold BTC | benchmark | 64.75 | -35.25 | 7 | 14.3 | -37.65 | -3.63 | -49.74 | 1 |
| 44 | Max aggression: 5-day momentum | meta | 63.92 | -36.08 | 38 | 34.2 | -51.96 | -1.72 | -67.08 | 24 |
| 45 | Stochastic reversion · 1h | reversion | 63.40 | -36.60 | 634 | 39.7 | -31.72 | -2.93 | -39.24 | 431 |
| 46 | EMA 20/50 cross · 1h | trend | 62.07 | -37.93 | 185 | 10.8 | -23.60 | -4.74 | -28.44 | 117 |
| 47 | Heikin-Ashi · 1h | trend | 61.30 | -38.70 | 796 | 26.1 | -36.11 | -5.37 | -40.20 | 608 |
| 48 | ROC + volume · 1h | momentum | 61.06 | -38.94 | 652 | 30.2 | -30.56 | -4.56 | -39.73 | 336 |
| 49 | Triple EMA stack · 1h | trend | 58.82 | -41.18 | 251 | 15.1 | -27.49 | -5.33 | -31.43 | 168 |
| 50 | EMA 9/21 cross · 1h | trend | 57.97 | -42.03 | 407 | 15.2 | -26.50 | -4.39 | -33.76 | 275 |
| 51 | OBV trend · 1h | momentum | 56.28 | -43.72 | 482 | 20.5 | -38.15 | -7.71 | -40.70 | 227 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.96 | -7.97 | -60.59 | 633 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.21 | -7.88 | -56.25 | 587 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.81 | -32.43 | -98.82 | 5388 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.15 | -24.32 | -83.52 | 1340 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -91.99 | -35.35 | -92.07 | 2259 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.45 | -22.54 | -88.65 | 1804 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.11 | -25.92 | -88.21 | 2152 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.07 | -22.53 | -83.10 | 1794 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.13 | -35.05 | -97.15 | 3214 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.65 | -37.24 | -95.68 | 3286 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.69 | -30.16 | -91.70 | 2273 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.44 | -26.37 | -77.58 | 1495 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -45.63 | -99.68 | 5968 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -45.50 | -5.92 | -52.52 | 493 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.31 | -25.87 | -90.36 | 2395 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.53 | -33.34 | -93.53 | 2997 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.72 | -48.94 | -99.72 | 5727 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.26 | -31.11 | -91.30 | 2071 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.62 | -23.44 | -54.62 | 678 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.16 | -24.20 | -84.21 | 1941 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.79 | -9.40 | -60.22 | 1137 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.99 | -41.61 | -96.01 | 3109 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.87 | -4.30 | -39.57 | 199 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.52 | -5.33 | -48.24 | 474 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.11 | -47.19 | -99.11 | 4872 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.01 | -18.75 | -68.07 | 1258 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.08 | -32.73 | -93.10 | 2654 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.00 | -3.65 | -40.87 | 409 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.67 | -3.78 | -42.55 | 246 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.60 | -26.55 | -81.63 | 1616 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -50.34 | -99.71 | 6143 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.15 | -26.49 | -92.20 | 2369 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.99 | -21.66 | -86.01 | 1892 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.23 | -26.89 | -91.25 | 2065 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.30 | -43.06 | -98.30 | 3887 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.37 | -38.06 | -90.40 | 2246 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.25 | -23.31 | -65.32 | 839 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.79 | -15.67 | -63.66 | 1106 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.77 | -15.87 | -85.92 | 1774 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.15 | -41.25 | -98.15 | 4222 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -90.26 | -99.90 | 7845 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -29.66 | -3.74 | -41.91 | 180 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.46 | -5.14 | -46.59 | 248 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-25T10:00 | Keltner breakout · 1h | buy | BTC-USD | 4.78 | — | entry signal |
| 2026-12-25T10:00 | Bollinger breakout · 1h | buy | BTC-USD | 4.37 | — | entry signal |
| 2026-12-25T10:00 | Donchian 55/20 · 1h | buy | BTC-USD | 4.25 | — | entry signal |
| 2026-12-25T09:00 | Bollinger breakout · 1h | buy | ETH-USD | 4.66 | — | entry signal |
| 2026-12-25T09:00 | Supertrend · 1h | buy | ETH-USD | 3.05 | — | entry signal |
| 2026-12-25T08:00 | Stochastic reversion · 1h | sell | DOGE-USD | 16.04 | 0.26 | exit signal |
| 2026-12-25T08:00 | ROC + volume · 1h | buy | BTC-USD | 3.39 | — | entry signal |
| 2026-12-25T08:00 | Ichimoku · 1h | buy | ETH-USD | 5.59 | — | entry signal |
| 2026-12-25T08:00 | Ichimoku · 1h | buy | DOGE-USD | 5.81 | — | entry signal |
| 2026-12-25T06:00 | Parabolic SAR · 1h | buy | DOGE-USD | 2.92 | — | entry signal |
| 2026-12-25T04:00 | ROC + volume · 1h | sell | XRP-USD | 2.78 | 0.01 | exit signal |
| 2026-12-25T04:00 | ROC + volume · 1h | sell | BTC-USD | 2.79 | 0.03 | exit signal |
| 2026-12-25T04:00 | Heikin-Ashi · 1h | buy | SOL-USD | 2.61 | — | entry |
| 2026-12-25T04:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 2.61 | -0.02 | exit signal |
| 2026-12-25T03:00 | Parabolic SAR · 1h | buy | ETH-USD | 4.01 | — | entry signal |
| 2026-12-25T02:00 | VWAP reversion · 1h | sell | DOGE-USD | 18.42 | 0.20 | exit signal |
| 2026-12-25T02:00 | Parabolic SAR · 1h | buy | XRP-USD | 4.24 | — | entry signal |
| 2026-12-25T02:00 | Parabolic SAR · 1h | buy | SOL-USD | 4.24 | — | entry signal |
| 2026-12-25T02:00 | Parabolic SAR · 1h | buy | BTC-USD | 4.24 | — | entry signal |
| 2026-12-25T00:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 2.62 | — | entry signal |
| 2026-12-24T23:00 | Connors RSI(2) · 1h | sell | XRP-USD | 17.50 | 0.15 | exit signal |
| 2026-12-24T23:00 | Connors RSI(2) · 1h | sell | ETH-USD | 17.32 | -0.01 | exit signal |
| 2026-12-24T23:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 17.33 | -0.04 | exit signal |
| 2026-12-24T23:00 | Connors RSI(2) · 1h | sell | BTC-USD | 17.45 | 0.13 | exit signal |
| 2026-12-24T22:30 | Connors RSI(2) · 1h | buy | ETH-USD | 3.44 | — | rebalance up |
| 2026-12-24T22:00 | Connors RSI(2) · 1h | buy | XRP-USD | 6.90 | — | rebalance up |
| 2026-12-24T22:00 | Connors RSI(2) · 1h | buy | BTC-USD | 3.53 | — | rebalance up |
| 2026-12-24T22:00 | Connors RSI(2) · 1h | sell | SOL-USD | 13.86 | -0.03 | exit signal |
| 2026-12-24T21:00 | Stochastic reversion · 1h | buy | DOGE-USD | 15.78 | — | entry signal |
| 2026-12-24T21:00 | VWAP reversion · 1h | buy | DOGE-USD | 18.22 | — | entry signal |
| 2026-12-24T20:20 | Connors RSI(2) · 1h | buy | XRP-USD | 3.44 | — | rebalance up |
| 2026-12-24T20:20 | Connors RSI(2) · 1h | sell | ETH-USD | 3.44 | -0.04 | rebalance down |
| 2026-12-24T20:05 | Connors RSI(2) · 1h | buy | XRP-USD | 3.43 | — | rebalance up |
| 2026-12-24T20:05 | Connors RSI(2) · 1h | sell | SOL-USD | 3.43 | -0.04 | rebalance down |
| 2026-12-24T20:05 | Donchian 55/20 · 1h | sell | XRP-USD | 6.66 | -0.17 | stop-loss |
| 2026-12-24T20:00 | Connors RSI(2) · 1h | buy | XRP-USD | 3.58 | — | entry signal |
| 2026-12-24T20:00 | Connors RSI(2) · 1h | buy | BTC-USD | 13.79 | — | entry signal |
| 2026-12-24T20:00 | Donchian 20/10 · 1h | sell | SOL-USD | 3.00 | -0.12 | exit signal |
| 2026-12-24T20:00 | Supertrend · 1h | sell | ETH-USD | 3.80 | -0.08 | exit signal |
| 2026-12-24T20:00 | Supertrend · 1h | sell | DOGE-USD | 3.55 | -0.11 | exit signal |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
