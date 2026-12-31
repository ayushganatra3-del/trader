# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T12:58:05.000131+00:00 · 121528 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.86 (-24.14%)

Closed trades 393, win rate 40.5%, fees £9.51, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMD | 15.20 | +0.05 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, KYMR 12%, PRLD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 23.05 · VIX 16.82 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 11565 decisions in 2313 calls, $0.1614 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T12:58 | 0 / 2 / 3 | cash |  |
| Breezy | 2026-12-31T12:58 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-31T12:58 | 2 / 3 / 0 | SOL-USD 55% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| Stochastic reversion · 1h | MSFT | 2.08 | +2.67% | 3 |
| Bollinger reversion | ETHU | 1.98 | +2.81% | 10 |
| RSI(14) reversion | ETHU | 1.94 | +3.33% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.10 | 22.10 | 0 | — | 8.50 | 2.81 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.16 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 42 | 54.8 | 1.94 | 0.47 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.64 | -0.28 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.86 | 3.38 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.31 | 0.31 | 0 | — | -0.06 | 0.14 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.31 | -4.17 | 20 |
| 10 | Hold SPY | benchmark | 98.86 | -1.14 | 0 | — | -3.98 | -0.81 | -10.45 | 1 |
| 11 | Copy: Insider buying | copy | 98.81 | -1.19 | 97 | 45.4 | 14.10 | 2.19 | -12.34 | 75 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.81 | -5.36 | -6.43 | 39 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 94.95 | -5.05 | 0 | — | -4.89 | -0.86 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.40 | 1.50 | -7.47 | 213 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.22 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.73 | -5.56 | -6.06 | 13 |
| 19 | Opening range 30m | breakout | 83.46 | -16.54 | 720 | 36.0 | -7.10 | -2.01 | -11.06 | 466 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -11.21 | -2.88 | -14.63 | 75 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -3.19 | -0.93 | -7.31 | 89 |
| 23 | Daily: Bullish score | daily | 80.24 | -19.76 | 28 | 21.4 | -9.80 | -2.51 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.43 | -20.57 | 169 | 21.3 | -12.42 | -4.49 | -14.06 | 59 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.69 | -22.31 | 3 | 0.0 | -8.29 | -0.77 | -23.39 | 1 |
| 26 | Agent | meta | 75.86 | -24.14 | 393 | 40.5 | -16.02 | -3.31 | -19.17 | 200 |
| 27 | Parabolic SAR · 1h | trend | 74.27 | -25.73 | 343 | 29.4 | -18.38 | -2.99 | -26.56 | 197 |
| 28 | VWAP reversion · 1h | reversion | 72.52 | -27.48 | 262 | 40.5 | -21.83 | -3.90 | -22.60 | 134 |
| 29 | Opening range 15m | breakout | 71.30 | -28.70 | 930 | 33.8 | -16.76 | -4.57 | -17.47 | 611 |
| 30 | ADX DI cross · 1h | trend | 69.69 | -30.31 | 392 | 23.0 | -23.53 | -3.86 | -29.37 | 280 |
| 31 | Volume breakout · 1h | breakout | 68.75 | -31.25 | 292 | 33.6 | -20.28 | -6.82 | -21.82 | 65 |
| 32 | Keltner breakout · 1h | breakout | 68.52 | -31.48 | 237 | 28.7 | -25.85 | -5.59 | -27.24 | 162 |
| 33 | Daily: Momentum burst | daily | 68.19 | -31.81 | 53 | 32.1 | -23.79 | -3.55 | -30.20 | 31 |
| 34 | Ichimoku · 1h | trend | 67.15 | -32.85 | 172 | 17.4 | -13.72 | -3.39 | -20.66 | 91 |
| 35 | Bollinger breakout · 1h | breakout | 66.71 | -33.29 | 334 | 27.8 | -24.60 | -4.64 | -29.45 | 213 |
| 36 | Donchian 55/20 · 1h | breakout | 66.37 | -33.63 | 154 | 16.2 | -24.42 | -5.71 | -26.71 | 97 |
| 37 | Supertrend · 1h | trend | 66.03 | -33.97 | 324 | 26.5 | -21.49 | -3.55 | -26.67 | 184 |
| 38 | Hold BTC | benchmark | 65.81 | -34.19 | 7 | 14.3 | -34.06 | -3.14 | -49.18 | 1 |
| 39 | RSI momentum · 1h | momentum | 64.99 | -35.01 | 293 | 22.2 | -24.98 | -4.53 | -29.86 | 173 |
| 40 | Connors RSI(2) · 1h | reversion | 64.41 | -35.59 | 384 | 38.5 | -16.94 | -9.03 | -17.68 | 135 |
| 41 | Donchian 20/10 · 1h | breakout | 62.93 | -37.07 | 292 | 23.6 | -25.57 | -4.66 | -29.11 | 192 |
| 42 | MACD zero-line · 1h | trend | 61.29 | -38.71 | 290 | 25.9 | -22.84 | -4.88 | -24.37 | 160 |
| 43 | Stochastic reversion · 1h | reversion | 60.40 | -39.60 | 664 | 39.6 | -31.79 | -3.23 | -36.36 | 433 |
| 44 | EMA 20/50 cross · 1h | trend | 60.37 | -39.63 | 194 | 11.3 | -27.13 | -6.10 | -28.32 | 117 |
| 45 | Max aggression: 5-day momentum | meta | 59.13 | -40.87 | 40 | 35.0 | -42.37 | -1.28 | -60.88 | 23 |
| 46 | Max aggression: 1-day momentum | meta | 59.04 | -40.96 | 52 | 28.8 | -33.10 | -1.12 | -55.29 | 35 |
| 47 | Heikin-Ashi · 1h | trend | 58.86 | -41.14 | 846 | 26.7 | -35.25 | -5.12 | -38.35 | 599 |
| 48 | ROC + volume · 1h | momentum | 58.66 | -41.34 | 706 | 29.2 | -30.40 | -4.64 | -35.30 | 320 |
| 49 | Triple EMA stack · 1h | trend | 57.35 | -42.65 | 278 | 17.3 | -28.13 | -5.80 | -29.77 | 163 |
| 50 | EMA 9/21 cross · 1h | trend | 56.84 | -43.16 | 438 | 17.6 | -24.76 | -4.19 | -30.20 | 254 |
| 51 | OBV trend · 1h | momentum | 54.56 | -45.44 | 545 | 21.5 | -35.93 | -7.86 | -37.49 | 247 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.66 | -8.36 | -57.92 | 610 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.39 | -8.00 | -54.23 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.62 | -31.86 | -98.62 | 5275 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.74 | -24.02 | -83.32 | 1341 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.42 | -36.57 | -92.45 | 2247 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.15 | -22.14 | -88.47 | 1773 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.09 | -25.35 | -88.43 | 2139 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.66 | -22.53 | -82.66 | 1781 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.28 | -35.93 | -97.30 | 3206 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.45 | -36.14 | -95.47 | 3213 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.63 | -30.32 | -91.65 | 2273 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.44 | -27.83 | -79.48 | 1485 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.62 | -44.28 | -99.63 | 5949 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.48 | -5.02 | -44.46 | 473 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.97 | -25.37 | -90.25 | 2328 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.46 | -35.05 | -93.46 | 2992 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -49.36 | -99.69 | 5679 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.48 | -32.54 | -91.52 | 2082 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.75 | -22.83 | -54.06 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.42 | -23.20 | -83.74 | 1899 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.57 | -8.80 | -54.16 | 1122 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.56 | -40.69 | -95.57 | 3004 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.46 | -4.20 | -37.87 | 228 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.45 | -5.04 | -45.54 | 459 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.99 | -45.55 | -98.99 | 4840 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.95 | -18.84 | -68.09 | 1218 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.74 | -32.38 | -92.92 | 2591 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.21 | -3.68 | -39.68 | 399 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.35 | -4.82 | -46.36 | 231 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.06 | -24.94 | -80.78 | 1541 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -46.08 | -99.63 | 6069 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.48 | -27.47 | -92.49 | 2394 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.06 | -22.14 | -86.12 | 1902 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.22 | -27.34 | -91.25 | 2061 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.97 | -39.65 | -97.97 | 3846 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.57 | -33.78 | -89.92 | 2200 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.14 | -21.00 | -63.38 | 808 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.86 | -14.19 | -60.90 | 1070 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.87 | -15.86 | -86.19 | 1843 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.97 | -41.53 | -97.98 | 4214 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -91.18 | -99.89 | 7714 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.60 | -5.31 | -42.78 | 189 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -33.53 | -4.39 | -38.42 | 233 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T12:55 | Triple EMA stack · 1h | buy | DOGE-USD | 2.87 | — | rebalance up |
| 2026-12-31T12:55 | Triple EMA stack · 1h | sell | SOL-USD | 2.87 | 0.03 | rebalance down |
| 2026-12-31T12:00 | Connors RSI(2) · 1h | sell | SOL-USD | 9.90 | 0.02 | exit signal |
| 2026-12-31T11:00 | MACD zero-line · 1h | sell | XRP-USD | 15.07 | -0.34 | exit signal |
| 2026-12-31T11:00 | MACD zero-line · 1h | sell | SOL-USD | 15.18 | -0.31 | exit signal |
| 2026-12-31T09:20 | Keltner breakout · 1h | buy | DOGE-USD | 1.42 | — | rebalance up |
| 2026-12-31T09:20 | Keltner breakout · 1h | buy | BTC-USD | 3.92 | — | rebalance up |
| 2026-12-31T09:20 | Keltner breakout · 1h | sell | SOL-USD | 5.33 | -0.12 | stop-loss |
| 2026-12-31T09:20 | Bollinger breakout · 1h | buy | ETH-USD | 5.52 | — | rebalance up |
| 2026-12-31T09:20 | Bollinger breakout · 1h | buy | DOGE-USD | 5.49 | — | rebalance up |
| 2026-12-31T09:20 | Bollinger breakout · 1h | buy | BTC-USD | 5.53 | — | rebalance up |
| 2026-12-31T09:20 | Bollinger breakout · 1h | sell | SOL-USD | 10.94 | -0.24 | stop-loss |
| 2026-12-31T09:00 | Connors RSI(2) · 1h | buy | SOL-USD | 9.89 | — | entry signal |
| 2026-12-31T09:00 | Volume breakout · 1h | sell | XRP-USD | 17.05 | -0.19 | exit signal |
| 2026-12-31T08:00 | Heikin-Ashi · 1h | sell | ETH-USD | 11.92 | 0.30 | exit signal |
| 2026-12-31T08:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 11.85 | 0.23 | exit signal |
| 2026-12-31T07:10 | Bollinger breakout · 1h | sell | XRP-USD | 5.71 | -0.07 | stop-loss |
| 2026-12-31T07:00 | Heikin-Ashi · 1h | sell | SOL-USD | 8.58 | 0.04 | exit signal |
| 2026-12-31T07:00 | Heikin-Ashi · 1h | sell | BTC-USD | 11.79 | 0.16 | exit signal |
| 2026-12-31T05:00 | Ichimoku · 1h | buy | SOL-USD | 16.74 | — | entry signal |
| 2026-12-31T05:00 | Ichimoku · 1h | buy | DOGE-USD | 16.74 | — | entry signal |
| 2026-12-31T05:00 | Triple EMA stack · 1h | buy | DOGE-USD | 3.20 | — | entry signal |
| 2026-12-31T05:00 | Triple EMA stack · 1h | sell | BTC-USD | 3.20 | 0.09 | rebalance down |
| 2026-12-31T04:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 4.17 | — | entry signal |
| 2026-12-31T02:45 | OBV trend · 1h | buy | BTC-USD | 4.07 | — | rebalance up |
| 2026-12-31T02:45 | OBV trend · 1h | sell | ETH-USD | 4.42 | 0.18 | rebalance down |
| 2026-12-31T02:00 | ROC + volume · 1h | buy | DOGE-USD | 6.24 | — | entry signal |
| 2026-12-31T02:00 | ROC + volume · 1h | sell | ETH-USD | 3.16 | 0.07 | rebalance down |
| 2026-12-31T02:00 | ROC + volume · 1h | sell | BTC-USD | 3.08 | 0.06 | rebalance down |
| 2026-12-31T02:00 | MACD zero-line · 1h | buy | XRP-USD | 15.41 | — | entry signal |
| 2026-12-31T01:00 | Volume breakout · 1h | buy | XRP-USD | 17.24 | — | entry signal |
| 2026-12-31T01:00 | Keltner breakout · 1h | buy | SOL-USD | 5.45 | — | entry signal |
| 2026-12-31T01:00 | Keltner breakout · 1h | buy | ETH-USD | 9.82 | — | entry signal |
| 2026-12-31T01:00 | Keltner breakout · 1h | buy | DOGE-USD | 9.82 | — | entry signal |
| 2026-12-31T01:00 | Keltner breakout · 1h | sell | BTC-USD | 7.66 | 0.16 | rebalance down |
| 2026-12-31T01:00 | Bollinger breakout · 1h | buy | XRP-USD | 5.78 | — | entry signal |
| 2026-12-31T01:00 | Bollinger breakout · 1h | buy | SOL-USD | 11.18 | — | entry signal |
| 2026-12-31T01:00 | Bollinger breakout · 1h | buy | DOGE-USD | 11.18 | — | entry signal |
| 2026-12-31T01:00 | Bollinger breakout · 1h | sell | ETH-USD | 5.76 | 0.11 | rebalance down |
| 2026-12-31T01:00 | Bollinger breakout · 1h | sell | BTC-USD | 5.79 | 0.12 | rebalance down |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
