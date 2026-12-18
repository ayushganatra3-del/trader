# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-18T19:00:05.000148+00:00 · 103362 ticks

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

Today: 36951 decisions in 3375 calls, $0.4602 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-18T19:00 | 10 / 16 / 4 | MSTR 16%, AMD 14% |  |
| Breezy | 2026-12-18T19:00 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-18T19:00 | 8 / 20 / 2 | MSTR 76% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| RSI(14) reversion | ETHU | 2.03 | +7.95% | 7 |
| MFI reversion | BITX | 2.00 | +9.64% | 8 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |
| Z-score reversion | ETHU | 1.92 | +8.30% | 8 |
| Squeeze breakout | ETHU | 1.90 | +10.00% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 117.89 | 17.89 | 0 | — | 7.75 | 2.51 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.31 | 14.31 | 52 | 42.3 | 9.81 | 2.06 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.12 | 6.12 | 37 | 54.1 | 0.90 | 0.33 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.64 | 3.90 | -4.07 | 221 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.48 | 2.48 | 0 | — | -1.77 | -0.29 | -10.18 | 0 |
| 6 | Copy: Insider buying | copy | 102.45 | 2.45 | 86 | 45.3 | 10.20 | 1.68 | -13.58 | 66 |
| 7 | Three white soldiers · 1h | momentum | 102.19 | 2.19 | 36 | 27.8 | 6.67 | 1.67 | -4.14 | 22 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.82 | 0.82 | 0 | — | 1.43 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.92 | -2.08 | 0 | — | -5.34 | -1.13 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.36 | -3.64 | 229 | 33.6 | -0.03 | 0.05 | -7.39 | 53 |
| 13 | Agent (rotation) | meta | 96.20 | -3.80 | 380 | 35.8 | 1.18 | 0.40 | -9.58 | 245 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.28 | -5.72 | 0 | — | -7.11 | -1.27 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.70 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.78 | -13.22 | 637 | 36.1 | -2.72 | -0.71 | -10.11 | 517 |
| 20 | Trend pullback · 1h | trend | 85.46 | -14.54 | 136 | 22.8 | -9.19 | -6.20 | -9.98 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 84.96 | -15.04 | 102 | 19.6 | -7.27 | -2.00 | -13.14 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -4.80 | -1.24 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 79.31 | -20.69 | 28 | 21.4 | -13.45 | -3.38 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.90 | -21.10 | 3 | 0.0 | -7.73 | -0.63 | -27.46 | 1 |
| 26 | Opening range 15m | breakout | 76.85 | -23.15 | 830 | 33.7 | -13.19 | -3.38 | -18.79 | 675 |
| 27 | Parabolic SAR · 1h | trend | 75.87 | -24.13 | 292 | 28.8 | -24.85 | -4.10 | -33.80 | 198 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.37 | -4.08 | -23.53 | 214 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.87 | -3.85 | -24.36 | 137 |
| 30 | Volume breakout · 1h | breakout | 73.17 | -26.83 | 254 | 35.4 | -16.58 | -7.18 | -17.88 | 64 |
| 31 | Keltner breakout · 1h | breakout | 71.99 | -28.01 | 190 | 25.3 | -24.54 | -5.10 | -29.80 | 158 |
| 32 | Connors RSI(2) · 1h | reversion | 71.19 | -28.81 | 295 | 39.3 | -13.93 | -6.81 | -13.93 | 71 |
| 33 | ADX DI cross · 1h | trend | 69.90 | -30.10 | 353 | 20.7 | -36.57 | -5.88 | -41.95 | 312 |
| 34 | Donchian 55/20 · 1h | breakout | 69.77 | -30.23 | 124 | 12.9 | -29.59 | -7.47 | -32.31 | 91 |
| 35 | Ichimoku · 1h | trend | 69.73 | -30.27 | 145 | 14.5 | -22.12 | -5.72 | -24.63 | 89 |
| 36 | Daily: Momentum burst | daily | 68.16 | -31.84 | 41 | 14.6 | -32.69 | -4.14 | -38.38 | 38 |
| 37 | MACD zero-line · 1h | trend | 67.61 | -32.39 | 251 | 23.1 | -21.93 | -4.05 | -29.22 | 185 |
| 38 | Bollinger breakout · 1h | breakout | 67.52 | -32.48 | 271 | 25.5 | -27.66 | -5.28 | -35.19 | 201 |
| 39 | Supertrend · 1h | trend | 66.62 | -33.38 | 280 | 22.1 | -30.91 | -4.82 | -38.09 | 216 |
| 40 | RSI momentum · 1h | momentum | 65.60 | -34.40 | 257 | 17.1 | -34.97 | -6.19 | -41.62 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.13 | -34.87 | 243 | 19.8 | -29.63 | -5.14 | -36.38 | 183 |
| 42 | Max aggression: 1-day momentum ⏸ | meta | 64.23 | -35.77 | 46 | 30.4 | -40.40 | -1.49 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 62.97 | -37.03 | 175 | 10.3 | -27.75 | -6.37 | -32.93 | 116 |
| 44 | Stochastic reversion · 1h | reversion | 62.37 | -37.63 | 600 | 38.3 | -34.43 | -3.36 | -40.68 | 446 |
| 45 | Max aggression: 5-day momentum ⏸ | meta | 61.43 | -38.57 | 37 | 35.1 | -55.31 | -2.05 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 61.04 | -38.96 | 745 | 25.1 | -37.17 | -5.43 | -43.39 | 618 |
| 47 | Triple EMA stack · 1h | trend | 59.28 | -40.72 | 231 | 14.7 | -33.44 | -7.06 | -36.86 | 163 |
| 48 | ROC + volume · 1h | momentum | 59.28 | -40.72 | 602 | 28.1 | -35.15 | -5.37 | -42.08 | 326 |
| 49 | Hold BTC | benchmark | 58.81 | -41.19 | 7 | 14.3 | -44.02 | -4.88 | -51.56 | 1 |
| 50 | OBV trend · 1h | momentum | 57.19 | -42.81 | 448 | 19.2 | -43.04 | -8.51 | -46.83 | 220 |
| 51 | EMA 9/21 cross · 1h | trend | 57.14 | -42.86 | 390 | 13.8 | -34.13 | -6.08 | -40.04 | 291 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.82 | -7.97 | -60.74 | 654 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.74 | -7.96 | -57.27 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.99 | -35.69 | -99.01 | 5457 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.53 | -25.51 | -83.51 | 1359 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.30 | -36.26 | -92.50 | 2255 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.28 | -24.40 | -89.75 | 1822 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.83 | -27.96 | -89.29 | 2154 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.26 | -21.91 | -84.16 | 1767 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.50 | -39.20 | -97.58 | 3303 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.75 | -39.67 | -95.84 | 3210 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.25 | -31.28 | -92.36 | 2166 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.18 | -27.10 | -78.78 | 1510 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -49.27 | -99.73 | 6138 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.99 | -6.86 | -54.68 | 499 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.48 | -27.62 | -91.89 | 2427 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.17 | -31.53 | -93.26 | 2967 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -56.81 | -99.77 | 5817 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.08 | -35.78 | -92.20 | 2112 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.58 | -20.76 | -51.90 | 650 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.39 | -24.64 | -83.54 | 1854 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.04 | -9.43 | -61.18 | 1146 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.46 | -44.67 | -96.51 | 3090 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.59 | -3.20 | -38.57 | 232 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -38.30 | -4.83 | -48.15 | 485 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.14 | -51.07 | -99.16 | 4997 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.24 | -20.00 | -69.68 | 1225 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.01 | -35.80 | -94.14 | 2657 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.04 | -3.91 | -41.31 | 428 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.79 | -3.67 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.94 | -27.63 | -82.28 | 1578 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.54 | -99.74 | 6286 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.40 | -28.07 | -92.55 | 2490 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.38 | -21.98 | -86.77 | 1968 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.85 | -26.82 | -91.23 | 2082 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -46.26 | -98.35 | 3975 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.42 | -40.18 | -90.60 | 2249 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.80 | -27.75 | -68.23 | 813 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.51 | -15.94 | -65.96 | 1101 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.53 | -16.44 | -86.69 | 1786 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -44.67 | -98.29 | 4331 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -93.24 | -99.91 | 7964 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.27 | -3.83 | -42.25 | 201 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.55 | -4.99 | -44.98 | 269 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-18T17:00 | ROC + volume · 1h | buy | LABU | 2.46 | — | entry |
| 2026-12-18T17:00 | ROC + volume · 1h | sell | UPRO | 2.99 | 0.15 | rebalance down |
| 2026-12-18T17:00 | ROC + volume · 1h | sell | TQQQ | 3.02 | 0.16 | rebalance down |
| 2026-12-18T17:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 4.07 | — | entry signal |
| 2026-12-18T17:00 | Heikin-Ashi · 1h | buy | BTC-USD | 4.07 | — | entry signal |
| 2026-12-18T17:00 | Heikin-Ashi · 1h | sell | AMZN | 3.50 | 0.07 | rebalance down |
| 2026-12-18T17:00 | Ichimoku · 1h | buy | ETH-USD | 7.55 | — | entry signal |
| 2026-12-18T17:00 | Ichimoku · 1h | sell | SOXL | 3.82 | 0.06 | rebalance down |
| 2026-12-18T17:00 | Ichimoku · 1h | sell | META | 3.73 | 0.05 | rebalance down |
| 2026-12-18T17:00 | ADX DI cross · 1h | buy | SOL-USD | 3.88 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-20 19:00:05.000148+00:00 -> 2026-12-18 19:10:05.000148+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
