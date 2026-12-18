# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-18T19:30:05.000132+00:00 · 103391 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.69 (-24.31%)

Closed trades 356, win rate 39.9%, fees £8.89, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-18 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, BHVN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-17)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 27.11 · VIX 20.38 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.5, META 6.3, AMD 4.3, LABU 4.2, QQQ 3.4, AMZN 3.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 39525 decisions in 3462 calls, $0.4903 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-18T19:30 | 13 / 11 / 6 | cash |  |
| Breezy | 2026-12-18T19:30 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-18T19:30 | 7 / 21 / 2 | MSTR 71% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 2.11 | +10.02% | 9 |
| RSI(14) reversion | ETHU | 2.03 | +7.95% | 7 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |
| Z-score reversion | ETHU | 1.92 | +8.30% | 8 |
| Squeeze breakout | ETHU | 1.90 | +10.00% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 117.64 | 17.64 | 0 | — | 7.55 | 2.46 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.98 | 13.98 | 52 | 42.3 | 9.52 | 2.01 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 37 | 54.1 | 0.63 | 0.29 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.64 | 3.90 | -4.07 | 221 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.52 | 2.52 | 0 | — | -1.72 | -0.28 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 102.18 | 2.18 | 36 | 27.8 | 6.67 | 1.67 | -4.14 | 22 |
| 7 | Copy: Insider buying | copy | 101.91 | 1.92 | 86 | 45.3 | 9.66 | 1.60 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.80 | 0.80 | 0 | — | 1.43 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.81 | -2.19 | 0 | — | -5.42 | -1.15 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.24 | -3.76 | 229 | 33.6 | -0.14 | 0.00 | -7.39 | 53 |
| 13 | Agent (rotation) | meta | 96.10 | -3.90 | 380 | 35.8 | 1.09 | 0.38 | -9.58 | 245 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.26 | -5.74 | 0 | — | -7.11 | -1.27 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.70 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.72 | -13.29 | 637 | 36.1 | -2.83 | -0.74 | -10.11 | 517 |
| 20 | Trend pullback · 1h | trend | 85.25 | -14.74 | 137 | 22.6 | -9.41 | -6.32 | -9.98 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 84.88 | -15.12 | 102 | 19.6 | -7.48 | -2.07 | -13.28 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -4.80 | -1.24 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 79.30 | -20.70 | 28 | 21.4 | -13.46 | -3.39 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.82 | -21.18 | 3 | 0.0 | -7.81 | -0.63 | -27.46 | 1 |
| 26 | Opening range 15m | breakout | 76.75 | -23.25 | 830 | 33.7 | -13.27 | -3.41 | -18.79 | 675 |
| 27 | Parabolic SAR · 1h | trend | 75.80 | -24.20 | 292 | 28.8 | -24.92 | -4.12 | -33.80 | 199 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.31 | -4.06 | -23.53 | 215 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.87 | -3.85 | -24.36 | 137 |
| 30 | Volume breakout · 1h | breakout | 73.13 | -26.88 | 254 | 35.4 | -17.09 | -7.60 | -18.17 | 63 |
| 31 | Keltner breakout · 1h | breakout | 71.90 | -28.11 | 190 | 25.3 | -24.18 | -5.03 | -29.39 | 156 |
| 32 | Connors RSI(2) · 1h | reversion | 71.03 | -28.97 | 295 | 39.3 | -14.12 | -6.90 | -14.13 | 71 |
| 33 | ADX DI cross · 1h | trend | 69.85 | -30.15 | 353 | 20.7 | -36.57 | -5.88 | -41.89 | 312 |
| 34 | Donchian 55/20 · 1h | breakout | 69.62 | -30.38 | 124 | 12.9 | -29.70 | -7.52 | -32.31 | 91 |
| 35 | Ichimoku · 1h | trend | 69.59 | -30.41 | 145 | 14.5 | -22.24 | -5.78 | -24.63 | 89 |
| 36 | Daily: Momentum burst | daily | 68.06 | -31.94 | 41 | 14.6 | -32.77 | -4.16 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 67.46 | -32.54 | 271 | 25.5 | -27.72 | -5.29 | -35.19 | 201 |
| 38 | MACD zero-line · 1h | trend | 67.44 | -32.56 | 252 | 23.0 | -22.08 | -4.09 | -29.22 | 185 |
| 39 | Supertrend · 1h | trend | 66.53 | -33.47 | 280 | 22.1 | -31.00 | -4.84 | -38.09 | 216 |
| 40 | RSI momentum · 1h | momentum | 65.48 | -34.52 | 257 | 17.1 | -35.08 | -6.23 | -41.62 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.01 | -34.99 | 243 | 19.8 | -29.74 | -5.16 | -36.38 | 183 |
| 42 | Max aggression: 1-day momentum ⏸ | meta | 64.23 | -35.77 | 46 | 30.4 | -40.56 | -1.50 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 62.83 | -37.17 | 175 | 10.3 | -28.06 | -6.35 | -33.87 | 118 |
| 44 | Stochastic reversion · 1h | reversion | 62.41 | -37.59 | 600 | 38.3 | -34.39 | -3.36 | -40.68 | 446 |
| 45 | Max aggression: 5-day momentum ⏸ | meta | 61.43 | -38.57 | 37 | 35.1 | -55.69 | -2.08 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 60.94 | -39.06 | 747 | 25.3 | -37.25 | -5.44 | -43.39 | 618 |
| 47 | ROC + volume · 1h | momentum | 59.20 | -40.80 | 602 | 28.1 | -35.56 | -5.47 | -42.08 | 326 |
| 48 | Triple EMA stack · 1h | trend | 59.15 | -40.85 | 231 | 14.7 | -33.55 | -7.10 | -36.86 | 164 |
| 49 | Hold BTC | benchmark | 58.76 | -41.24 | 7 | 14.3 | -44.08 | -4.89 | -51.56 | 1 |
| 50 | OBV trend · 1h | momentum | 57.04 | -42.95 | 449 | 19.2 | -43.23 | -8.58 | -46.83 | 218 |
| 51 | EMA 9/21 cross · 1h | trend | 57.03 | -42.97 | 390 | 13.8 | -34.24 | -6.10 | -40.07 | 291 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.94 | -8.00 | -60.74 | 655 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.74 | -7.96 | -57.27 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.99 | -35.69 | -99.01 | 5452 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.54 | -25.54 | -83.52 | 1359 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.31 | -36.33 | -92.50 | 2256 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.29 | -24.42 | -89.75 | 1822 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.84 | -28.00 | -89.29 | 2154 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.28 | -21.97 | -84.16 | 1767 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.50 | -39.25 | -97.58 | 3305 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.77 | -40.00 | -95.84 | 3210 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.18 | -31.22 | -92.28 | 2164 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.22 | -27.19 | -78.78 | 1512 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -49.39 | -99.73 | 6138 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -49.03 | -6.87 | -54.68 | 499 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.42 | -27.70 | -91.82 | 2424 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.18 | -31.62 | -93.24 | 2973 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -56.83 | -99.77 | 5816 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.08 | -35.79 | -92.20 | 2113 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.59 | -20.77 | -51.90 | 651 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.31 | -24.56 | -83.48 | 1851 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.09 | -9.46 | -61.18 | 1147 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.46 | -44.82 | -96.51 | 3092 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -23.54 | -2.35 | -33.28 | 232 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -38.25 | -4.82 | -48.15 | 485 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.14 | -51.22 | -99.16 | 5000 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.23 | -19.98 | -69.68 | 1225 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.99 | -35.95 | -94.11 | 2657 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.05 | -3.91 | -41.32 | 428 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.78 | -3.67 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.90 | -27.91 | -82.16 | 1577 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.58 | -99.74 | 6292 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.39 | -28.06 | -92.55 | 2490 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.41 | -22.01 | -86.76 | 1968 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.89 | -27.01 | -91.23 | 2073 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -46.31 | -98.35 | 3977 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.47 | -40.24 | -90.63 | 2252 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.73 | -27.40 | -68.17 | 817 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.55 | -15.99 | -65.96 | 1102 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.54 | -16.44 | -86.69 | 1785 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -44.76 | -98.29 | 4336 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -94.47 | -99.91 | 7973 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -30.27 | -3.66 | -42.25 | 199 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.19 | -4.92 | -44.98 | 270 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-18T19:30 | OBV trend · 1h | buy | BTC-USD | 3.57 | — | entry |
| 2026-12-18T19:30 | OBV trend · 1h | sell | LABU | 4.00 | -0.10 | exit signal |
| 2026-12-18T19:30 | Trend pullback · 1h | sell | LABU | 20.87 | -0.59 | exit signal |
| 2026-12-18T19:30 | Heikin-Ashi · 1h | buy | PLTR | 3.21 | — | entry |
| 2026-12-18T19:30 | Heikin-Ashi · 1h | buy | NVDA | 3.21 | — | entry |
| 2026-12-18T19:30 | Heikin-Ashi · 1h | buy | GOOGL | 3.21 | — | entry |
| 2026-12-18T19:30 | Heikin-Ashi · 1h | sell | TNA | 5.04 | 0.40 | exit signal |
| 2026-12-18T19:30 | Heikin-Ashi · 1h | sell | IWM | 4.76 | 0.12 | exit signal |
| 2026-12-18T19:30 | MACD zero-line · 1h | buy | BTC-USD | 3.75 | — | entry |
| 2026-12-18T19:30 | MACD zero-line · 1h | sell | LABU | 4.48 | -0.23 | exit signal |
| 2026-12-18T19:00 | Stochastic reversion · 1h | sell | XRP-USD | 15.73 | 0.13 | exit signal |
| 2026-12-18T18:30 | Heikin-Ashi · 1h | buy | ETH-USD | 1.81 | — | entry |
| 2026-12-18T18:30 | Heikin-Ashi · 1h | buy | AMD | 2.77 | — | entry signal |
| 2026-12-18T18:30 | Heikin-Ashi · 1h | buy | AAPL | 2.77 | — | entry |
| 2026-12-18T18:30 | Heikin-Ashi · 1h | sell | MSFT | 3.28 | -0.02 | rebalance down |
| 2026-12-18T18:30 | Heikin-Ashi · 1h | sell | META | 3.33 | 0.01 | rebalance down |
| 2026-12-18T18:15 | Agent | sell | BITX | 15.15 | 0.01 | selected signal exited |
| 2026-12-18T18:10 | Agent | buy | BITX | 15.14 | — | following VWAP reversion, MACD cross |
| 2026-12-18T18:00 | Bollinger breakout · 1h | buy | SOL-USD | 2.63 | — | entry signal |
| 2026-12-18T18:00 | OBV trend · 1h | buy | SOL-USD | 3.18 | — | entry signal |
| 2026-12-18T18:00 | Triple EMA stack · 1h | buy | SOL-USD | 2.51 | — | entry signal |
| 2026-12-18T18:00 | Triple EMA stack · 1h | buy | GOOGL | 3.47 | — | entry |
| 2026-12-18T18:00 | Triple EMA stack · 1h | buy | DOGE-USD | 3.47 | — | entry |
| 2026-12-18T18:00 | Triple EMA stack · 1h | sell | TSLA | 3.16 | 0.11 | rebalance down |
| 2026-12-18T18:00 | Triple EMA stack · 1h | sell | TQQQ | 3.22 | 0.14 | rebalance down |
| 2026-12-18T18:00 | Triple EMA stack · 1h | sell | AMZN | 3.08 | 0.07 | rebalance down |
| 2026-12-18T17:55 | Agent (rotation) | sell | MSFT | 8.01 | 0.03 | selected signal exited |
| 2026-12-18T17:55 | Gap and go | sell | MSFT | 26.08 | 0.11 | stop-loss |
| 2026-12-18T17:35 | OBV trend · 1h | buy | SPY | 4.07 | — | entry |
| 2026-12-18T17:35 | OBV trend · 1h | sell | NVDA | 4.10 | 0.04 | target is flat |
| 2026-12-18T17:35 | OBV trend · 1h | sell | GOOGL | 3.16 | -0.00 | target is flat |
| 2026-12-18T17:30 | Keltner breakout · 1h | buy | SOXL | 4.00 | — | entry signal |
| 2026-12-18T17:30 | OBV trend · 1h | buy | GOOGL | 3.16 | — | entry signal |
| 2026-12-18T17:30 | OBV trend · 1h | sell | TQQQ | 3.16 | 0.16 | rebalance down |
| 2026-12-18T17:30 | MACD zero-line · 1h | buy | AAPL | 2.49 | — | entry signal |
| 2026-12-18T17:05 | ROC + volume · 1h | buy | SOL-USD | 2.47 | — | entry |
| 2026-12-18T17:05 | ROC + volume · 1h | sell | AMD | 2.97 | 0.12 | rebalance down |
| 2026-12-18T17:00 | Bollinger breakout · 1h | buy | DOGE-USD | 3.75 | — | entry signal |
| 2026-12-18T17:00 | ROC + volume · 1h | buy | QQQ | 1.49 | — | entry |
| 2026-12-18T17:00 | ROC + volume · 1h | buy | MSFT | 2.46 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-20 19:30:05.000132+00:00 -> 2026-12-18 19:40:05.000132+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
