# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T18:35:05.000161+00:00 · 99062 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.79 (-25.21%)

Closed trades 344, win rate 39.0%, fees £8.64, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-15 | UTI 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12%, BPRE 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-14)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.72 · VIX 24.61 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.2, META 5.4, PLTR 4.6, QQQ 0.7, LABU 0.6, ETHU 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 34803 decisions in 3312 calls, $0.4366 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T18:35 | 1 / 3 / 26 | cash |  |
| Breezy | 2026-12-15T18:35 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-15T18:35 | 4 / 19 / 7 | COIN 55% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| CCI reversion | SQQQ | 1.96 | +7.17% | 10 |
| VWAP reversion | BITX | 1.74 | +3.29% | 4 |
| Candlestick reversal | SQQQ | 1.65 | +9.21% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.04 | 13.04 | 0 | — | 5.23 | 1.73 | -7.06 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 1.53 | 0.42 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 10.71 | 3.27 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.05 | -0.95 | 0 | — | -4.22 | -0.96 | -8.80 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.24 | -2.76 | 0 | — | -2.27 | -0.32 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 96.05 | -3.95 | 81 | 45.7 | -0.25 | 0.14 | -13.58 | 64 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -3.39 | -3.12 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 92.71 | -7.29 | 0 | — | -9.97 | -2.49 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.08 | -8.92 | 342 | 32.2 | -3.79 | -1.01 | -8.94 | 250 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.66 | -7.25 | -8.66 | 45 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 55 | 23.6 | -12.57 | -1.67 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 88.84 | -11.16 | 0 | — | -12.31 | -2.50 | -14.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.19 | -11.21 | 19 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -9.88 | -3.07 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.55 | -14.45 | 601 | 34.9 | -2.70 | -0.68 | -10.11 | 499 |
| 20 | Trend pullback · 1h | trend | 85.40 | -14.60 | 133 | 21.8 | -8.87 | -6.86 | -10.67 | 21 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -15.19 | -5.44 | -15.19 | 60 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.41 | -20.59 | 27 | 22.2 | -15.33 | -3.98 | -16.35 | 19 |
| 25 | Opening range 15m | breakout | 74.96 | -25.05 | 789 | 32.4 | -13.57 | -3.52 | -17.90 | 651 |
| 26 | Agent | meta | 74.79 | -25.21 | 344 | 39.0 | -18.61 | -3.87 | -23.45 | 209 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -21.54 | -3.72 | -24.06 | 144 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.26 | -8.41 | -19.37 | 52 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.88 | -28.12 | 3 | 0.0 | -17.39 | -1.87 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.26 | -30.74 | 286 | 29.0 | -29.49 | -6.18 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.15 | -31.85 | 120 | 13.3 | -31.61 | -7.96 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.17 | -6.69 | -29.85 | 137 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.88 | -6.59 | -27.03 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.37 | -34.63 | 342 | 20.5 | -42.71 | -7.56 | -43.07 | 290 |
| 36 | Daily: Momentum burst | daily | 65.30 | -34.70 | 40 | 15.0 | -36.82 | -5.00 | -37.87 | 32 |
| 37 | Max aggression: 1-day momentum | meta | 65.22 | -34.78 | 43 | 27.9 | -58.21 | -3.52 | -61.17 | 35 |
| 38 | Max aggression: 5-day momentum | meta | 63.53 | -36.47 | 34 | 35.3 | -65.25 | -3.35 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.84 | -37.16 | 272 | 21.7 | -35.99 | -6.24 | -38.06 | 199 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -36.39 | -9.00 | -37.17 | 194 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -33.19 | -7.85 | -33.19 | 176 |
| 42 | RSI momentum · 1h | momentum | 59.60 | -40.40 | 250 | 16.8 | -38.37 | -7.83 | -38.71 | 176 |
| 43 | EMA 20/50 cross · 1h | trend | 58.89 | -41.11 | 172 | 9.9 | -40.56 | -8.64 | -40.78 | 116 |
| 44 | Donchian 20/10 · 1h | breakout | 58.70 | -41.30 | 236 | 19.5 | -38.17 | -7.45 | -38.84 | 179 |
| 45 | Stochastic reversion · 1h | reversion | 58.53 | -41.47 | 561 | 36.0 | -37.24 | -3.85 | -39.37 | 437 |
| 46 | Hold BTC | benchmark | 57.90 | -42.10 | 7 | 14.3 | -44.62 | -5.06 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.37 | -43.63 | 726 | 24.5 | -43.21 | -7.49 | -43.50 | 611 |
| 48 | Triple EMA stack · 1h | trend | 55.55 | -44.45 | 225 | 13.8 | -39.12 | -8.27 | -39.32 | 151 |
| 49 | OBV trend · 1h | momentum | 54.37 | -45.63 | 438 | 18.9 | -46.21 | -9.62 | -46.37 | 208 |
| 50 | ROC + volume · 1h | momentum | 53.83 | -46.17 | 573 | 26.9 | -40.81 | -7.28 | -41.52 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 53.19 | -46.81 | 380 | 13.4 | -40.09 | -7.74 | -41.31 | 287 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.38 | -9.79 | -61.21 | 665 |
| 53 | MFI reversion · 1h | reversion | 50.79 | -49.21 | 699 | 32.6 | -37.26 | -5.37 | -41.02 | 189 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.10 | -9.15 | -55.78 | 593 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.16 | -39.88 | -99.16 | 5455 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.80 | -29.61 | -83.80 | 1379 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.08 | -39.85 | -93.08 | 2297 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.23 | -26.34 | -90.31 | 1838 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.47 | -30.26 | -89.47 | 2145 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.92 | -25.07 | -85.00 | 1754 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.78 | -42.59 | -97.78 | 3310 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.94 | -40.94 | -95.94 | 3186 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.03 | -31.84 | -92.10 | 2079 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.98 | -28.53 | -79.13 | 1493 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.17 | -99.74 | 6218 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.08 | -8.48 | -54.46 | 496 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.54 | -32.15 | -92.58 | 2415 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -33.72 | -93.40 | 2955 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.10 | -99.78 | 5827 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.27 | -36.46 | -92.27 | 2127 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.03 | -18.39 | -51.33 | 633 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.66 | -23.85 | -82.88 | 1784 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.93 | -11.50 | -59.08 | 1152 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.80 | -48.27 | -96.80 | 3048 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -44.78 | -4.67 | -48.73 | 270 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.09 | -6.96 | -47.11 | 479 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.21 | -54.49 | -99.22 | 5077 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.47 | -21.45 | -70.47 | 1191 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.30 | -37.72 | -94.30 | 2619 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.55 | -4.62 | -40.84 | 433 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.82 | -5.04 | -45.76 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.41 | -28.59 | -82.46 | 1539 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.90 | -99.76 | 6370 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.15 | -29.30 | -93.20 | 2529 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.31 | -21.16 | -86.73 | 2011 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.69 | -29.16 | -91.79 | 2094 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.80 | -98.39 | 4018 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.60 | -41.31 | -90.60 | 2196 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.93 | -28.29 | -66.93 | 764 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.82 | -19.75 | -67.21 | 1072 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.65 | -16.67 | -86.76 | 1862 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.28 | -45.20 | -98.28 | 4393 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -91.67 | -99.91 | 7848 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.56 | -5.09 | -41.68 | 268 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-15T18:35 | Agent | sell | SQQQ | 15.07 | 0.14 | selected signal exited |
| 2026-12-15T18:30 | MFI reversion · 1h | buy | TNA | 1.06 | — | entry signal |
| 2026-12-15T18:30 | MFI reversion · 1h | buy | MSTR | 6.36 | — | entry signal |
| 2026-12-15T18:30 | MFI reversion · 1h | sell | TSLA | 3.70 | -0.03 | rebalance down |
| 2026-12-15T18:30 | MFI reversion · 1h | sell | GOOGL | 3.72 | -0.07 | rebalance down |
| 2026-12-15T18:30 | OBV trend · 1h | sell | META | 13.57 | -0.07 | exit signal |
| 2026-12-15T18:30 | RSI momentum · 1h | buy | SQQQ | 14.89 | — | entry signal |
| 2026-12-15T18:30 | Heikin-Ashi · 1h | sell | META | 14.00 | -0.15 | exit signal |
| 2026-12-15T18:30 | Opening range 30m | sell | SQQQ | 4.32 | 0.01 | rebalance down |
| 2026-12-15T18:15 | Agent | buy | SQQQ | 14.93 | — | following Z-score reversion, RSI(14) reversion, CCI reversion, Candlestick reversal |
| 2026-12-15T18:15 | MFI reversion · 1h | buy | SQQQ | 4.99 | — | entry |
| 2026-12-15T18:05 | Opening range 30m | buy | ETHU | 12.98 | — | entry signal |
| 2026-12-15T18:05 | Opening range 30m | buy | BITX | 17.14 | — | entry signal |
| 2026-12-15T18:05 | Opening range 30m | buy | AMD | 17.14 | — | entry signal |
| 2026-12-15T18:05 | Opening range 30m | sell | PLTR | 4.42 | 0.03 | rebalance down |
| 2026-12-15T18:05 | Opening range 15m | buy | BITX | 15.02 | — | entry signal |
| 2026-12-15T18:05 | Opening range 15m | buy | AMD | 15.02 | — | entry signal |
| 2026-12-15T18:05 | Opening range 15m | sell | SQQQ | 3.89 | 0.01 | rebalance down |
| 2026-12-15T18:05 | Opening range 15m | sell | PLTR | 3.84 | 0.03 | rebalance down |
| 2026-12-15T18:05 | Opening range 15m | sell | ETHU | 3.94 | 0.04 | rebalance down |
| 2026-12-15T17:55 | Agent | sell | MSTR | 14.98 | 0.06 | selected signal exited |
| 2026-12-15T17:50 | Opening range 15m | buy | ETHU | 18.74 | — | entry signal |
| 2026-12-15T17:40 | Agent | sell | SQQQ | 14.98 | 0.13 | selected signal exited |
| 2026-12-15T17:35 | Agent | buy | MSTR | 14.92 | — | following MFI reversion |
| 2026-12-15T17:30 | Heikin-Ashi · 1h | buy | PLTR | 14.13 | — | entry signal |
| 2026-12-15T17:25 | Agent | sell | SQQQ | 14.92 | 0.04 | rebalance down |
| 2026-12-15T17:20 | MFI reversion · 1h | buy | TSLA | 5.11 | — | rebalance up |
| 2026-12-15T17:20 | MFI reversion · 1h | sell | MSFT | 10.10 | -0.13 | stop-loss |
| 2026-12-15T17:20 | Stochastic reversion · 1h | buy | TQQQ | 3.66 | — | entry |
| 2026-12-15T17:20 | Stochastic reversion · 1h | sell | MSFT | 3.43 | -0.09 | stop-loss |
| 2026-12-15T17:10 | MFI reversion · 1h | buy | TSLA | 5.03 | — | entry |
| 2026-12-15T16:45 | Agent | buy | SQQQ | 14.85 | — | rebalance up |
| 2026-12-15T16:45 | MFI reversion · 1h | buy | MSFT | 2.96 | — | rebalance up |
| 2026-12-15T16:45 | MFI reversion · 1h | buy | GOOGL | 2.91 | — | rebalance up |
| 2026-12-15T16:45 | MFI reversion · 1h | sell | AMZN | 7.24 | -0.03 | target is flat |
| 2026-12-15T16:40 | Opening range 30m | buy | SQQQ | 21.39 | — | entry signal |
| 2026-12-15T16:30 | Agent | buy | SQQQ | 14.88 | — | following Z-score reversion, RSI(14) reversion, CCI reversion |
| 2026-12-15T16:30 | Stochastic reversion · 1h | buy | TNA | 3.46 | — | entry signal |
| 2026-12-15T16:30 | Stochastic reversion · 1h | buy | SOXL | 3.46 | — | entry signal |
| 2026-12-15T16:30 | Stochastic reversion · 1h | buy | QQQ | 3.46 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 18:35:05.000161+00:00 -> 2026-12-15 18:45:05.000161+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
