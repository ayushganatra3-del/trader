# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T21:00:05.000178+00:00 · 89381 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.10 (-24.90%)

Closed trades 306, win rate 37.6%, fees £7.92, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-08 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-07)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 32.44 · VIX 23.26 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.7, META 5.3, LABU 4.9, PLTR 4.2, AAPL 3.5, TSLA 2.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 27957 decisions in 936 calls, $0.3264 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-08T21:00 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-08T21:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-08T21:00 | 0 / 5 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.37 | +1.83% | 10 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Z-score reversion | TSLA | 2.32 | +2.38% | 6 |
| MFI reversion | QQQ | 2.28 | +0.87% | 4 |
| Bollinger reversion | TSLA | 2.22 | +2.46% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 19.45 | 2.95 | -8.32 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.55 | 16.55 | 0 | — | 14.16 | 4.65 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.05 | 0.52 | -9.11 | 24 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.63 | 5.63 | 0 | — | 5.29 | 1.47 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.62 | 2.51 | -4.07 | 202 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.20 | -2.81 | 0 | — | -1.26 | -0.13 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.76 | -3.24 | 75 | 49.3 | 4.44 | 0.89 | -13.09 | 69 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.60 | -1.13 | -5.48 | 23 |
| 11 | Hold SPY | benchmark | 95.93 | -4.07 | 0 | — | -6.66 | -1.65 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.45 | -4.84 | -6.66 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.82 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -4.78 | -5.15 | -5.28 | 44 |
| 15 | Agent (rotation) | meta | 92.23 | -7.77 | 309 | 34.6 | -1.63 | -0.36 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.87 | -8.13 | 0 | — | -10.88 | -2.25 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.46 | -11.54 | 562 | 35.9 | -0.72 | -0.13 | -10.11 | 499 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 19 | Trend pullback · 1h | trend | 87.37 | -12.63 | 128 | 22.7 | -3.98 | -3.13 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.41 | -4.84 | -19.05 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.48 | -17.52 | 92 | 21.7 | -13.94 | -4.98 | -15.85 | 57 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.83 | -4.34 | -17.79 | 17 |
| 24 | Agent (aggressive) | meta | 78.65 | -21.35 | 142 | 38.0 | -9.01 | -2.33 | -12.95 | 92 |
| 25 | Opening range 15m | breakout | 78.03 | -21.97 | 739 | 33.4 | -13.54 | -3.57 | -17.29 | 667 |
| 26 | Max aggression: 5-day momentum | meta | 75.94 | -24.06 | 30 | 40.0 | -52.39 | -2.17 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.44 | -24.55 | 209 | 39.7 | -24.30 | -4.43 | -25.44 | 151 |
| 28 | Agent | meta | 75.10 | -24.90 | 306 | 37.6 | -22.00 | -4.70 | -23.50 | 213 |
| 29 | Volume breakout · 1h | breakout | 74.32 | -25.68 | 229 | 34.5 | -18.23 | -8.01 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 73.02 | -26.98 | 261 | 29.9 | -26.86 | -5.58 | -27.59 | 196 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 72.19 | -27.81 | 3 | 0.0 | -19.55 | -2.20 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.03 | -27.97 | 274 | 39.4 | -17.72 | -7.41 | -17.95 | 71 |
| 33 | ADX DI cross · 1h | trend | 71.41 | -28.59 | 312 | 21.8 | -37.01 | -6.33 | -38.16 | 290 |
| 34 | Ichimoku · 1h | trend | 71.33 | -28.68 | 133 | 15.8 | -26.43 | -6.54 | -26.96 | 104 |
| 35 | Keltner breakout · 1h | breakout | 71.26 | -28.74 | 170 | 25.3 | -28.24 | -6.39 | -28.56 | 140 |
| 36 | Donchian 55/20 · 1h | breakout | 69.93 | -30.07 | 112 | 13.4 | -32.57 | -7.94 | -32.80 | 81 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 69.78 | -30.22 | 40 | 27.5 | -55.86 | -3.36 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.11 | -32.89 | 35 | 17.1 | -34.15 | -4.57 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 65.96 | -34.05 | 254 | 21.7 | -37.81 | -6.49 | -38.81 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 65.46 | -34.54 | 245 | 25.7 | -32.47 | -8.00 | -33.58 | 190 |
| 41 | MACD zero-line · 1h | trend | 63.21 | -36.79 | 230 | 22.2 | -32.49 | -7.66 | -33.77 | 190 |
| 42 | RSI momentum · 1h | momentum | 63.04 | -36.96 | 232 | 17.7 | -39.35 | -7.88 | -39.53 | 186 |
| 43 | Donchian 20/10 · 1h | breakout | 62.37 | -37.63 | 216 | 19.9 | -36.10 | -7.05 | -37.12 | 181 |
| 44 | EMA 20/50 cross · 1h | trend | 61.06 | -38.94 | 159 | 8.8 | -36.66 | -10.33 | -36.88 | 123 |
| 45 | Heikin-Ashi · 1h | trend | 60.45 | -39.55 | 659 | 24.6 | -43.35 | -7.49 | -45.40 | 607 |
| 46 | OBV trend · 1h | momentum | 60.29 | -39.71 | 393 | 19.6 | -40.76 | -9.36 | -40.76 | 202 |
| 47 | Hold BTC | benchmark | 60.23 | -39.77 | 6 | 0.0 | -43.10 | -5.24 | -51.56 | 1 |
| 48 | Stochastic reversion · 1h | reversion | 60.12 | -39.88 | 499 | 36.7 | -40.45 | -4.32 | -42.98 | 439 |
| 49 | ROC + volume · 1h | momentum | 59.80 | -40.20 | 530 | 27.7 | -36.48 | -6.51 | -36.78 | 305 |
| 50 | Triple EMA stack · 1h | trend | 59.13 | -40.87 | 206 | 14.6 | -39.54 | -9.43 | -39.71 | 146 |
| 51 | EMA 9/21 cross · 1h | trend | 57.76 | -42.24 | 356 | 14.0 | -40.37 | -8.19 | -41.07 | 291 |
| 52 | MACD cross · 1h | trend | 53.97 | -46.03 | 569 | 22.3 | -52.17 | -8.43 | -56.11 | 494 |
| 53 | MFI reversion · 1h | reversion | 53.17 | -46.83 | 640 | 32.0 | -40.72 | -5.71 | -45.33 | 193 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.59 | -9.14 | -58.97 | 690 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.25 | -9.60 | -59.20 | 592 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.96 | -37.44 | -98.96 | 5332 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.78 | -29.17 | -82.78 | 1370 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.15 | -41.20 | -93.17 | 2324 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.91 | -26.88 | -90.95 | 1855 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.33 | -29.61 | -89.36 | 2179 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.73 | -24.86 | -85.75 | 1803 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.82 | -42.18 | -97.83 | 3323 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.82 | -42.16 | -95.83 | 3212 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.87 | -34.78 | -92.87 | 2195 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.07 | -28.72 | -79.13 | 1496 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.91 | -99.74 | 6233 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.35 | -31.67 | -92.39 | 2440 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.63 | -33.87 | -93.64 | 2979 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.34 | -99.78 | 5904 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.24 | -36.99 | -92.30 | 2143 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.85 | -18.38 | -50.56 | 656 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -80.03 | -21.67 | -80.36 | 1716 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.41 | -11.77 | -60.88 | 1145 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.70 | -47.83 | -96.70 | 3075 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.04 | -4.27 | -39.84 | 221 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.69 | -7.72 | -51.60 | 499 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.21 | -55.21 | -99.22 | 5071 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.64 | -21.07 | -69.65 | 1197 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.76 | -37.92 | -93.79 | 2622 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.16 | -4.84 | -47.73 | 262 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.96 | -4.96 | -44.72 | 449 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.95 | -27.81 | -82.06 | 1585 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -61.83 | -99.76 | 6399 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.89 | -29.10 | -93.03 | 2482 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.16 | -21.05 | -86.33 | 2049 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.14 | -28.45 | -92.20 | 2124 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -48.29 | -98.37 | 3992 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.16 | -41.29 | -90.23 | 2194 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.99 | -26.96 | -66.12 | 762 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.73 | -19.44 | -67.86 | 1090 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.11 | -17.05 | -86.87 | 1829 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -48.10 | -98.24 | 4380 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.63 | -99.92 | 8037 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.36 | -5.60 | -48.18 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T21:00 | OBV trend · 1h | buy | DOGE-USD | 12.07 | — | entry signal |
| 2026-12-08T21:00 | OBV trend · 1h | sell | XRP-USD | 15.03 | -0.20 | exit signal |
| 2026-12-08T21:00 | ROC + volume · 1h | sell | SOL-USD | 7.85 | -0.15 | exit signal |
| 2026-12-08T21:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 3.73 | — | entry signal |
| 2026-12-08T21:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 3.73 | 0.06 | rebalance down |
| 2026-12-08T20:55 | OBV trend · 1h | buy | META | 6.08 | — | entry |
| 2026-12-08T20:55 | OBV trend · 1h | sell | PLTR | 3.03 | -0.00 | rebalance down |
| 2026-12-08T20:55 | OBV trend · 1h | sell | AMZN | 3.05 | -0.01 | rebalance down |
| 2026-12-08T20:55 | Opening range 30m | sell | COIN | 22.06 | -0.08 | end-of-day flatten |
| 2026-12-08T20:55 | Opening range 15m | sell | MSFT | 19.59 | 0.09 | end-of-day flatten |
| 2026-12-08T20:55 | Opening range 15m | sell | COIN | 19.50 | -0.07 | end-of-day flatten |
| 2026-12-08T20:50 | MFI reversion · 1h | buy | TNA | 5.90 | — | entry |
| 2026-12-08T20:50 | MFI reversion · 1h | buy | QQQ | 5.92 | — | entry |
| 2026-12-08T20:50 | MFI reversion · 1h | buy | IWM | 5.92 | — | entry |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | TSLA | 2.94 | 0.01 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | TQQQ | 2.99 | 0.05 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | SOL-USD | 2.90 | -0.02 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | MSTR | 2.94 | -0.03 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | BITX | 2.97 | 0.12 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | AMD | 2.97 | 0.00 | rebalance down |
| 2026-12-08T20:50 | VWAP reversion · 1h | buy | LABU | 18.87 | — | entry |
| 2026-12-08T20:35 | MFI reversion · 1h | buy | AMD | 8.88 | — | entry |
| 2026-12-08T20:35 | MFI reversion · 1h | sell | LABU | 8.90 | 0.06 | target is flat |
| 2026-12-08T20:30 | OBV trend · 1h | buy | XRP-USD | 5.13 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | buy | PLTR | 4.95 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | buy | BTC-USD | 5.04 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | buy | AMZN | 5.02 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | sell | SQQQ | 10.04 | -0.30 | exit signal |
| 2026-12-08T20:30 | ROC + volume · 1h | sell | SQQQ | 8.50 | -0.23 | exit signal |
| 2026-12-08T20:30 | Heikin-Ashi · 1h | buy | BTC-USD | 2.31 | — | entry |
| 2026-12-08T20:30 | Heikin-Ashi · 1h | buy | BITX | 3.18 | — | entry signal |
| 2026-12-08T20:30 | Heikin-Ashi · 1h | sell | META | 5.50 | 0.02 | exit signal |
| 2026-12-08T20:30 | ADX DI cross · 1h | buy | COIN | 11.88 | — | entry signal |
| 2026-12-08T20:05 | MFI reversion · 1h | buy | TSLA | 8.82 | — | entry |
| 2026-12-08T20:05 | MFI reversion · 1h | sell | AMD | 8.82 | -0.07 | target is flat |
| 2026-12-08T20:00 | MACD cross · 1h | buy | SPY | 3.18 | — | entry |
| 2026-12-08T20:00 | MACD cross · 1h | buy | DOGE-USD | 3.18 | — | entry signal |
| 2026-12-08T20:00 | MACD cross · 1h | sell | PLTR | 2.76 | 0.02 | rebalance down |
| 2026-12-08T20:00 | MACD cross · 1h | sell | AMZN | 2.81 | 0.02 | rebalance down |
| 2026-12-08T19:35 | Agent (aggressive) | sell | SQQQ | 39.50 | 0.20 | selected signal exited |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 21:00:05.000178+00:00 -> 2026-12-08 21:10:05.000178+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
