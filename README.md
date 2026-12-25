# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-25T14:15:05.000132+00:00 · 113042 ticks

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

Today: 12684 decisions in 2538 calls, $0.1768 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-25T14:15 | 0 / 4 / 1 | cash |  |
| Breezy | 2026-12-25T14:15 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-25T14:15 | 3 / 2 / 0 | ETH-USD 65% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.79 | 20.79 | 0 | — | 8.61 | 2.74 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.89 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 1.19 | 0.36 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.95 | 3.95 | 315 | 36.5 | 13.76 | 3.86 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 103.62 | 3.62 | 91 | 45.1 | 21.02 | 2.78 | -12.34 | 69 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.85 | -0.39 | -10.18 | 0 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 102.10 | 2.10 | 0 | — | 0.74 | 0.29 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.30 | 0.30 | 39 | 28.2 | 4.60 | 1.18 | -3.82 | 23 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.63 | -0.37 | 0 | — | -2.75 | -0.48 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.86 | -3.14 | 250 | 35.6 | -5.12 | -4.16 | -7.14 | 40 |
| 13 | Agent (rotation) | meta | 96.58 | -3.42 | 405 | 37.0 | -1.19 | -0.21 | -8.90 | 244 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.45 | -4.55 | 0 | — | -5.67 | -0.98 | -14.03 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.05 | -4.95 | 62 | 27.4 | -8.83 | -1.04 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.83 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.75 | -13.25 | 114 | 27.2 | -3.54 | -0.88 | -12.40 | 62 |
| 20 | Opening range 30m | breakout | 84.51 | -15.48 | 683 | 36.3 | -6.57 | -1.81 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.23 | -18.77 | 176 | 42.0 | -2.89 | -0.80 | -8.49 | 85 |
| 23 | Daily: Bullish score | daily | 80.65 | -19.35 | 28 | 21.4 | -9.66 | -2.44 | -15.17 | 18 |
| 24 | Trend pullback · 1h | trend | 80.44 | -19.55 | 158 | 22.2 | -10.92 | -3.93 | -14.18 | 48 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.78 | -20.23 | 3 | 0.0 | -5.71 | -0.40 | -27.46 | 1 |
| 26 | Agent | meta | 76.58 | -23.42 | 373 | 40.5 | -17.26 | -3.57 | -21.59 | 204 |
| 27 | Parabolic SAR · 1h | trend | 76.27 | -23.73 | 313 | 29.7 | -25.49 | -4.17 | -33.36 | 210 |
| 28 | Opening range 15m | breakout | 73.57 | -26.43 | 887 | 34.0 | -15.72 | -4.16 | -18.78 | 655 |
| 29 | VWAP reversion · 1h | reversion | 73.08 | -26.92 | 248 | 40.7 | -21.35 | -3.73 | -22.82 | 125 |
| 30 | Keltner breakout · 1h | breakout | 71.40 | -28.60 | 218 | 29.4 | -27.49 | -5.86 | -31.43 | 170 |
| 31 | Volume breakout · 1h | breakout | 70.98 | -29.02 | 284 | 34.5 | -17.42 | -6.75 | -17.42 | 69 |
| 32 | ADX DI cross · 1h | trend | 70.84 | -29.16 | 372 | 21.8 | -29.84 | -4.54 | -36.41 | 297 |
| 33 | Bollinger breakout · 1h | breakout | 69.78 | -30.22 | 303 | 29.7 | -22.51 | -4.25 | -32.17 | 206 |
| 34 | Ichimoku · 1h | trend | 69.74 | -30.26 | 152 | 15.8 | -20.18 | -4.60 | -23.81 | 105 |
| 35 | Connors RSI(2) · 1h | reversion | 69.54 | -30.46 | 338 | 40.5 | -14.25 | -6.73 | -15.43 | 103 |
| 36 | Daily: Momentum burst | daily | 69.19 | -30.81 | 51 | 31.4 | -30.09 | -3.61 | -37.58 | 34 |
| 37 | Donchian 55/20 · 1h | breakout | 67.91 | -32.09 | 134 | 13.4 | -25.75 | -6.20 | -27.56 | 99 |
| 38 | Supertrend · 1h | trend | 66.96 | -33.04 | 300 | 24.7 | -26.53 | -4.15 | -32.94 | 207 |
| 39 | Max aggression: 1-day momentum | meta | 66.62 | -33.38 | 49 | 30.6 | -19.03 | -0.25 | -55.29 | 35 |
| 40 | RSI momentum · 1h | momentum | 66.34 | -33.66 | 270 | 18.9 | -27.28 | -4.77 | -34.58 | 189 |
| 41 | Donchian 20/10 · 1h | breakout | 65.16 | -34.84 | 262 | 23.3 | -24.93 | -4.58 | -32.18 | 187 |
| 42 | MACD zero-line · 1h | trend | 64.96 | -35.04 | 276 | 27.2 | -24.41 | -4.77 | -28.65 | 174 |
| 43 | Hold BTC | benchmark | 63.96 | -36.04 | 7 | 14.3 | -37.27 | -3.58 | -49.74 | 1 |
| 44 | Max aggression: 5-day momentum | meta | 63.86 | -36.14 | 38 | 34.2 | -40.62 | -1.17 | -60.88 | 23 |
| 45 | Stochastic reversion · 1h | reversion | 63.38 | -36.62 | 634 | 39.7 | -31.22 | -2.87 | -39.24 | 431 |
| 46 | EMA 20/50 cross · 1h | trend | 61.99 | -38.01 | 185 | 10.8 | -23.38 | -4.80 | -27.39 | 114 |
| 47 | Heikin-Ashi · 1h | trend | 61.22 | -38.78 | 797 | 26.1 | -35.59 | -5.27 | -39.50 | 607 |
| 48 | ROC + volume · 1h | momentum | 60.98 | -39.02 | 652 | 30.2 | -30.61 | -4.57 | -39.73 | 336 |
| 49 | Triple EMA stack · 1h | trend | 58.72 | -41.28 | 251 | 15.1 | -27.00 | -5.22 | -31.37 | 167 |
| 50 | EMA 9/21 cross · 1h | trend | 57.85 | -42.15 | 407 | 15.2 | -26.37 | -4.37 | -33.56 | 274 |
| 51 | OBV trend · 1h | momentum | 56.13 | -43.87 | 482 | 20.5 | -38.24 | -7.74 | -40.70 | 227 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.74 | -7.91 | -60.51 | 633 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.12 | -7.86 | -56.16 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.80 | -32.00 | -98.80 | 5382 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.28 | -24.76 | -83.36 | 1336 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.06 | -35.78 | -92.10 | 2262 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.53 | -22.71 | -88.64 | 1804 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.19 | -26.13 | -88.21 | 2153 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.90 | -22.41 | -82.92 | 1793 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.12 | -34.74 | -97.15 | 3211 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.67 | -37.47 | -95.69 | 3290 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.96 | -30.97 | -91.96 | 2292 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.64 | -26.60 | -77.64 | 1499 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -44.69 | -99.68 | 5966 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -46.12 | -6.03 | -52.94 | 494 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.30 | -25.82 | -90.37 | 2393 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.42 | -33.32 | -93.43 | 2995 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.72 | -49.81 | -99.72 | 5733 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.25 | -31.03 | -91.29 | 2069 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.64 | -23.44 | -54.64 | 678 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.28 | -24.33 | -84.28 | 1945 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.89 | -9.44 | -60.22 | 1137 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.02 | -41.90 | -96.02 | 3113 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.03 | -3.56 | -34.76 | 213 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.29 | -5.28 | -48.24 | 473 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.09 | -45.72 | -99.09 | 4862 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.98 | -18.72 | -68.02 | 1257 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.08 | -32.68 | -93.12 | 2653 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.00 | -3.65 | -40.87 | 409 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.54 | -3.76 | -42.55 | 244 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.62 | -26.65 | -81.63 | 1614 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.70 | -48.90 | -99.70 | 6138 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.14 | -26.44 | -92.18 | 2367 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.77 | -21.31 | -85.84 | 1892 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.20 | -26.79 | -91.23 | 2069 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.25 | -41.64 | -98.25 | 3879 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.33 | -37.69 | -90.40 | 2246 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.32 | -23.35 | -65.32 | 840 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.88 | -15.71 | -63.66 | 1106 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.59 | -15.69 | -85.78 | 1770 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.13 | -40.73 | -98.14 | 4220 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -90.89 | -99.90 | 7853 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -29.66 | -3.74 | -41.91 | 180 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.28 | -5.29 | -46.88 | 253 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-25T14:00 | Connors RSI(2) · 1h | buy | SOL-USD | 17.40 | — | entry signal |
| 2026-12-25T14:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 17.40 | — | entry signal |
| 2026-12-25T14:00 | Connors RSI(2) · 1h | buy | BTC-USD | 17.40 | — | entry signal |
| 2026-12-25T14:00 | Heikin-Ashi · 1h | sell | SOL-USD | 2.59 | -0.01 | exit signal |
| 2026-12-25T14:00 | Parabolic SAR · 1h | sell | XRP-USD | 4.23 | -0.01 | exit signal |
| 2026-12-25T14:00 | Parabolic SAR · 1h | sell | SOL-USD | 4.22 | -0.02 | exit signal |
| 2026-12-25T14:00 | Parabolic SAR · 1h | sell | BTC-USD | 4.23 | -0.01 | exit signal |
| 2026-12-25T13:20 | Keltner breakout · 1h | sell | XRP-USD | 2.84 | -0.07 | stop-loss |
| 2026-12-25T13:11 | Keltner breakout · 1h | sell | BTC-USD | 4.68 | -0.10 | stop-loss |
| 2026-12-25T13:11 | Bollinger breakout · 1h | sell | ETH-USD | 4.62 | -0.04 | stop-loss |
| 2026-12-25T13:11 | Bollinger breakout · 1h | sell | BTC-USD | 4.28 | -0.09 | stop-loss |
| 2026-12-25T12:00 | Keltner breakout · 1h | buy | XRP-USD | 2.91 | — | entry signal |
| 2026-12-25T11:00 | Keltner breakout · 1h | buy | ETH-USD | 4.48 | — | entry signal |
| 2026-12-25T11:00 | Donchian 55/20 · 1h | buy | ETH-USD | 2.41 | — | entry signal |
| 2026-12-25T11:00 | Donchian 20/10 · 1h | buy | SOL-USD | 3.27 | — | entry signal |
| 2026-12-25T11:00 | Donchian 20/10 · 1h | buy | ETH-USD | 3.27 | — | entry signal |
| 2026-12-25T11:00 | Supertrend · 1h | buy | DOGE-USD | 2.92 | — | entry signal |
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

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
