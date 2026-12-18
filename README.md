# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-18T18:30:05.000131+00:00 · 103333 ticks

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

Today: 34347 decisions in 3288 calls, $0.4299 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-18T18:30 | 2 / 18 / 10 | cash |  |
| Breezy | 2026-12-18T18:30 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-18T18:30 | 7 / 22 / 1 | MSTR 76% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| RSI(14) reversion | ETHU | 2.03 | +7.95% | 7 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |
| Z-score reversion | ETHU | 1.92 | +8.30% | 8 |
| Squeeze breakout | ETHU | 1.90 | +10.00% | 3 |
| MFI reversion | BITX | 1.86 | +9.18% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 117.89 | 17.89 | 0 | — | 7.76 | 2.51 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.89 | 13.89 | 52 | 42.3 | 9.41 | 1.99 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.73 | 5.73 | 37 | 54.1 | 0.53 | 0.28 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.64 | 3.90 | -4.07 | 221 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.44 | 2.44 | 0 | — | -1.82 | -0.30 | -10.18 | 0 |
| 6 | Copy: Insider buying | copy | 102.23 | 2.23 | 86 | 45.3 | 10.02 | 1.65 | -13.58 | 66 |
| 7 | Three white soldiers · 1h | momentum | 102.18 | 2.18 | 36 | 27.8 | 6.67 | 1.67 | -4.14 | 22 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.26 | 0.26 | 0 | — | 0.87 | 0.32 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.84 | -2.16 | 0 | — | -5.41 | -1.15 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.49 | -3.51 | 229 | 33.6 | 0.10 | 0.11 | -7.39 | 53 |
| 13 | Agent (rotation) | meta | 96.08 | -3.92 | 380 | 35.8 | 1.05 | 0.37 | -9.58 | 245 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.03 | -5.97 | 0 | — | -7.35 | -1.33 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.70 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.67 | -13.33 | 637 | 36.1 | -2.91 | -0.77 | -10.11 | 517 |
| 20 | Trend pullback · 1h | trend | 85.59 | -14.41 | 136 | 22.8 | -9.05 | -6.12 | -9.98 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 84.82 | -15.18 | 102 | 19.6 | -7.40 | -2.05 | -13.14 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -6.02 | -1.65 | -11.73 | 85 |
| 24 | Daily: Bullish score | daily | 79.31 | -20.68 | 28 | 21.4 | -13.45 | -3.38 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.82 | -21.18 | 3 | 0.0 | -7.82 | -0.64 | -27.46 | 1 |
| 26 | Opening range 15m | breakout | 76.80 | -23.20 | 830 | 33.7 | -13.34 | -3.44 | -18.79 | 675 |
| 27 | Parabolic SAR · 1h | trend | 75.85 | -24.15 | 292 | 28.8 | -24.88 | -4.11 | -33.80 | 198 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.44 | -4.10 | -23.53 | 215 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.87 | -3.85 | -24.36 | 137 |
| 30 | Volume breakout · 1h | breakout | 73.11 | -26.89 | 254 | 35.4 | -16.85 | -7.41 | -17.88 | 63 |
| 31 | Keltner breakout · 1h | breakout | 71.88 | -28.12 | 190 | 25.3 | -24.31 | -5.06 | -29.65 | 155 |
| 32 | Connors RSI(2) · 1h | reversion | 71.30 | -28.70 | 295 | 39.3 | -13.80 | -6.73 | -13.92 | 71 |
| 33 | ADX DI cross · 1h | trend | 69.86 | -30.14 | 353 | 20.7 | -36.63 | -5.90 | -41.95 | 312 |
| 34 | Donchian 55/20 · 1h | breakout | 69.62 | -30.38 | 124 | 12.9 | -29.71 | -7.52 | -32.31 | 91 |
| 35 | Ichimoku · 1h | trend | 69.60 | -30.40 | 145 | 14.5 | -22.24 | -5.78 | -24.63 | 89 |
| 36 | Daily: Momentum burst | daily | 68.01 | -31.99 | 41 | 14.6 | -32.84 | -4.17 | -38.38 | 38 |
| 37 | MACD zero-line · 1h | trend | 67.51 | -32.49 | 251 | 23.1 | -22.04 | -4.09 | -29.22 | 185 |
| 38 | Bollinger breakout · 1h | breakout | 67.43 | -32.57 | 271 | 25.5 | -27.75 | -5.30 | -35.19 | 200 |
| 39 | Supertrend · 1h | trend | 66.55 | -33.45 | 280 | 22.1 | -31.00 | -4.84 | -38.09 | 216 |
| 40 | RSI momentum · 1h | momentum | 65.52 | -34.48 | 257 | 17.1 | -35.04 | -6.22 | -41.62 | 186 |
| 41 | Donchian 20/10 · 1h | breakout | 65.02 | -34.98 | 243 | 19.8 | -29.71 | -5.16 | -36.38 | 182 |
| 42 | Max aggression: 1-day momentum ⏸ | meta | 64.23 | -35.77 | 46 | 30.4 | -40.71 | -1.51 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 62.90 | -37.10 | 175 | 10.3 | -27.84 | -6.41 | -32.93 | 115 |
| 44 | Stochastic reversion · 1h | reversion | 62.45 | -37.55 | 599 | 38.2 | -34.35 | -3.35 | -40.68 | 446 |
| 45 | Max aggression: 5-day momentum ⏸ | meta | 61.43 | -38.57 | 37 | 35.1 | -55.64 | -2.08 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 60.95 | -39.05 | 745 | 25.1 | -37.27 | -5.45 | -43.39 | 618 |
| 47 | ROC + volume · 1h | momentum | 59.23 | -40.77 | 602 | 28.1 | -35.22 | -5.39 | -42.08 | 326 |
| 48 | Triple EMA stack · 1h | trend | 59.22 | -40.78 | 231 | 14.7 | -33.50 | -7.08 | -36.86 | 162 |
| 49 | Hold BTC | benchmark | 58.89 | -41.11 | 7 | 14.3 | -43.90 | -4.86 | -51.56 | 1 |
| 50 | OBV trend · 1h | momentum | 57.12 | -42.88 | 448 | 19.2 | -43.09 | -8.53 | -46.83 | 219 |
| 51 | EMA 9/21 cross · 1h | trend | 57.05 | -42.95 | 390 | 13.8 | -34.21 | -6.10 | -40.04 | 290 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.83 | -7.97 | -60.74 | 654 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.72 | -7.95 | -57.27 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.99 | -35.73 | -99.01 | 5455 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.55 | -25.55 | -83.51 | 1359 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.31 | -36.36 | -92.50 | 2253 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.30 | -24.43 | -89.75 | 1822 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.84 | -28.02 | -89.29 | 2152 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.35 | -22.06 | -84.22 | 1764 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.51 | -39.26 | -97.58 | 3302 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.76 | -39.82 | -95.85 | 3212 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.25 | -31.39 | -92.34 | 2165 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.20 | -27.15 | -78.78 | 1508 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -49.20 | -99.73 | 6134 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -49.05 | -6.88 | -54.68 | 498 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.49 | -27.66 | -91.89 | 2425 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.17 | -31.51 | -93.26 | 2966 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -56.54 | -99.77 | 5814 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.10 | -35.88 | -92.20 | 2112 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.58 | -20.76 | -51.90 | 650 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.35 | -24.59 | -83.53 | 1852 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.11 | -9.46 | -61.18 | 1147 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.46 | -44.75 | -96.51 | 3084 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.24 | -3.29 | -38.49 | 234 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -38.33 | -4.84 | -48.15 | 485 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.14 | -51.06 | -99.16 | 4997 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.28 | -20.06 | -69.68 | 1224 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.02 | -35.95 | -94.13 | 2656 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.04 | -3.91 | -41.31 | 428 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.91 | -3.69 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.98 | -27.82 | -82.26 | 1578 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.48 | -99.74 | 6281 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.39 | -28.05 | -92.55 | 2490 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.35 | -21.92 | -86.77 | 1968 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.90 | -26.99 | -91.23 | 2086 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -46.32 | -98.35 | 3975 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.44 | -40.24 | -90.60 | 2248 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.72 | -27.88 | -68.14 | 809 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.56 | -15.99 | -65.96 | 1101 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.51 | -16.43 | -86.69 | 1787 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -44.67 | -98.29 | 4331 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -92.83 | -99.91 | 7963 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -30.93 | -3.77 | -42.25 | 200 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.55 | -4.99 | -44.98 | 269 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-18T17:00 | ADX DI cross · 1h | buy | BTC-USD | 3.88 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-20 18:30:05.000131+00:00 -> 2026-12-18 18:40:05.000131+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
