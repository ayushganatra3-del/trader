# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T11:00:05.000112+00:00 · 121410 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.86 (-24.14%)

Closed trades 393, win rate 40.5%, fees £9.51, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMD | 15.19 | +0.05 |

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

Today: 9795 decisions in 1959 calls, $0.1367 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T11:00 | 2 / 3 / 0 | cash |  |
| Breezy | 2026-12-31T11:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-31T11:00 | 1 / 4 / 0 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.97 | 21.97 | 0 | — | 8.50 | 2.81 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.16 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 42 | 54.8 | 1.92 | 0.47 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.64 | -0.28 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.86 | 3.38 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.20 | 0.20 | 0 | — | -0.06 | 0.14 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.31 | -4.17 | 20 |
| 10 | Hold SPY | benchmark | 98.76 | -1.24 | 0 | — | -3.97 | -0.81 | -10.45 | 1 |
| 11 | Copy: Insider buying | copy | 98.71 | -1.29 | 97 | 45.4 | 14.10 | 2.19 | -12.34 | 75 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.71 | -5.29 | -6.43 | 38 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 94.85 | -5.15 | 0 | — | -4.89 | -0.86 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.40 | 1.50 | -7.47 | 213 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.22 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.76 | -5.57 | -6.08 | 13 |
| 19 | Opening range 30m | breakout | 83.46 | -16.54 | 720 | 36.0 | -7.10 | -2.01 | -11.06 | 466 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -11.21 | -2.88 | -14.63 | 75 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -3.19 | -0.93 | -7.31 | 89 |
| 23 | Daily: Bullish score | daily | 80.16 | -19.84 | 28 | 21.4 | -9.80 | -2.51 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.40 | -20.60 | 169 | 21.3 | -12.64 | -4.57 | -14.28 | 60 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.61 | -22.39 | 3 | 0.0 | -8.29 | -0.77 | -23.39 | 1 |
| 26 | Agent | meta | 75.86 | -24.14 | 393 | 40.5 | -16.01 | -3.30 | -19.17 | 200 |
| 27 | Parabolic SAR · 1h | trend | 74.15 | -25.85 | 343 | 29.4 | -18.47 | -3.01 | -26.56 | 197 |
| 28 | VWAP reversion · 1h | reversion | 72.44 | -27.56 | 262 | 40.5 | -20.53 | -3.63 | -21.71 | 134 |
| 29 | Opening range 15m | breakout | 71.30 | -28.70 | 930 | 33.8 | -16.76 | -4.57 | -17.47 | 611 |
| 30 | ADX DI cross · 1h | trend | 69.48 | -30.52 | 392 | 23.0 | -24.06 | -3.98 | -29.37 | 280 |
| 31 | Volume breakout · 1h | breakout | 68.70 | -31.30 | 292 | 33.6 | -20.32 | -6.83 | -21.82 | 65 |
| 32 | Keltner breakout · 1h | breakout | 68.32 | -31.68 | 237 | 28.7 | -26.02 | -5.64 | -27.24 | 162 |
| 33 | Daily: Momentum burst | daily | 68.18 | -31.82 | 53 | 32.1 | -23.79 | -3.55 | -30.20 | 31 |
| 34 | Ichimoku · 1h | trend | 66.50 | -33.50 | 172 | 17.4 | -14.51 | -3.61 | -20.66 | 91 |
| 35 | Bollinger breakout · 1h | breakout | 66.45 | -33.55 | 334 | 27.8 | -24.81 | -4.69 | -29.45 | 213 |
| 36 | Donchian 55/20 · 1h | breakout | 65.71 | -34.29 | 154 | 16.2 | -25.10 | -5.94 | -26.71 | 97 |
| 37 | Supertrend · 1h | trend | 65.65 | -34.35 | 324 | 26.5 | -21.89 | -3.64 | -26.67 | 184 |
| 38 | Hold BTC | benchmark | 65.63 | -34.37 | 7 | 14.3 | -34.47 | -3.20 | -49.18 | 1 |
| 39 | RSI momentum · 1h | momentum | 64.88 | -35.12 | 293 | 22.2 | -25.50 | -4.66 | -29.86 | 173 |
| 40 | Connors RSI(2) · 1h | reversion | 64.28 | -35.72 | 383 | 38.4 | -17.09 | -9.15 | -17.68 | 135 |
| 41 | Donchian 20/10 · 1h | breakout | 62.63 | -37.37 | 292 | 23.6 | -26.09 | -4.78 | -29.11 | 192 |
| 42 | MACD zero-line · 1h | trend | 61.17 | -38.83 | 290 | 25.9 | -23.16 | -4.96 | -24.33 | 161 |
| 43 | Stochastic reversion · 1h | reversion | 60.35 | -39.66 | 664 | 39.6 | -31.79 | -3.23 | -36.36 | 433 |
| 44 | EMA 20/50 cross · 1h | trend | 60.12 | -39.88 | 194 | 11.3 | -27.34 | -6.19 | -28.25 | 118 |
| 45 | Max aggression: 5-day momentum | meta | 59.07 | -40.93 | 40 | 35.0 | -42.37 | -1.28 | -60.88 | 23 |
| 46 | Max aggression: 1-day momentum | meta | 58.98 | -41.02 | 52 | 28.8 | -33.10 | -1.12 | -55.29 | 35 |
| 47 | Heikin-Ashi · 1h | trend | 58.84 | -41.16 | 846 | 26.7 | -35.61 | -5.19 | -38.35 | 601 |
| 48 | ROC + volume · 1h | momentum | 58.05 | -41.95 | 706 | 29.2 | -31.13 | -4.80 | -35.30 | 320 |
| 49 | Triple EMA stack · 1h | trend | 56.84 | -43.16 | 278 | 17.3 | -28.40 | -5.89 | -29.77 | 161 |
| 50 | EMA 9/21 cross · 1h | trend | 56.55 | -43.45 | 438 | 17.6 | -25.38 | -4.32 | -30.20 | 255 |
| 51 | OBV trend · 1h | momentum | 54.47 | -45.53 | 545 | 21.5 | -37.25 | -8.19 | -37.97 | 249 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.66 | -8.36 | -57.92 | 610 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.39 | -8.00 | -54.23 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.62 | -31.89 | -98.62 | 5269 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.12 | -24.66 | -83.59 | 1344 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.49 | -37.01 | -92.49 | 2247 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.22 | -22.29 | -88.52 | 1770 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.20 | -25.64 | -88.55 | 2137 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.62 | -22.50 | -82.62 | 1780 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.28 | -35.89 | -97.29 | 3200 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.55 | -36.87 | -95.55 | 3217 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.69 | -30.53 | -91.69 | 2273 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.50 | -27.96 | -79.53 | 1486 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.64 | -45.28 | -99.64 | 5969 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.95 | -5.11 | -44.46 | 473 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.96 | -25.34 | -90.25 | 2323 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.48 | -35.11 | -93.48 | 2993 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -49.28 | -99.69 | 5677 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.60 | -32.96 | -91.63 | 2082 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.76 | -22.83 | -54.08 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.45 | -23.31 | -83.68 | 1898 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.83 | -8.88 | -54.20 | 1122 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.59 | -41.14 | -95.59 | 3003 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.43 | -4.23 | -38.52 | 227 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.44 | -5.04 | -45.54 | 459 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.01 | -46.33 | -99.01 | 4849 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.81 | -18.71 | -68.09 | 1215 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.76 | -32.52 | -92.92 | 2587 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.21 | -3.68 | -39.68 | 399 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.35 | -4.82 | -46.36 | 231 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.17 | -25.26 | -80.78 | 1540 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -46.64 | -99.63 | 6075 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.48 | -27.48 | -92.48 | 2394 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.35 | -22.65 | -86.35 | 1914 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.27 | -27.51 | -91.27 | 2064 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.99 | -40.04 | -97.99 | 3851 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.65 | -34.37 | -89.96 | 2200 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.13 | -20.98 | -63.36 | 806 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.05 | -14.35 | -60.90 | 1069 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.17 | -16.05 | -86.43 | 1852 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.98 | -41.61 | -97.98 | 4212 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -89.92 | -99.89 | 7704 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.73 | -5.34 | -42.78 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -32.84 | -4.28 | -38.11 | 232 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-31T01:00 | Donchian 55/20 · 1h | buy | SOL-USD | 16.26 | — | entry signal |
| 2026-12-31T01:00 | Donchian 55/20 · 1h | buy | ETH-USD | 16.55 | — | entry signal |
| 2026-12-31T01:00 | Donchian 20/10 · 1h | buy | SOL-USD | 4.54 | — | entry signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
