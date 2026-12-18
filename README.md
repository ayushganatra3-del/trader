# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-18T22:00:05.000122+00:00 · 103537 ticks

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

### Market regime (QQQ, 2026-12-18)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.95 · VIX 17.39 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.1, META 5.8, AMD 5.2, LABU 3.9, TECL 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 48186 decisions in 3900 calls, $0.5932 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-18T22:00 | 2 / 3 / 0 | ETH-USD 17%, SOL-USD 14% |  |
| Breezy | 2026-12-18T22:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-18T22:00 | 4 / 1 / 0 | ETH-USD 81% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.67 | 18.67 | 0 | — | 8.32 | 2.65 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.89 | 2.07 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 0.97 | 0.34 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.64 | 3.90 | -4.07 | 221 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.70 | 2.70 | 0 | — | -1.70 | -0.27 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 102.62 | 2.62 | 36 | 27.8 | 7.06 | 1.77 | -4.14 | 22 |
| 7 | Copy: Insider buying | copy | 102.39 | 2.39 | 86 | 45.3 | 10.18 | 1.67 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 101.14 | 1.14 | 0 | — | 1.62 | 0.46 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.12 | -1.88 | 0 | — | -5.27 | -1.12 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.34 | -3.66 | 381 | 36.0 | 1.32 | 0.43 | -9.58 | 245 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.56 | -0.20 | -7.39 | 53 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.53 | -5.47 | 0 | — | -6.98 | -1.24 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.70 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.76 | -10.11 | 517 |
| 20 | Trend pullback · 1h | trend | 85.25 | -14.74 | 137 | 22.6 | -9.41 | -6.32 | -9.98 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 85.14 | -14.86 | 102 | 19.6 | -7.15 | -1.96 | -13.14 | 63 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -6.57 | -1.83 | -11.73 | 86 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.52 | -20.48 | 3 | 0.0 | -7.13 | -0.55 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.37 | -20.63 | 28 | 21.4 | -13.45 | -3.38 | -15.90 | 19 |
| 26 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.42 | -18.79 | 675 |
| 27 | Parabolic SAR · 1h | trend | 76.18 | -23.82 | 292 | 28.8 | -24.61 | -4.05 | -33.80 | 199 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.97 | -4.25 | -23.53 | 214 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.87 | -3.85 | -24.36 | 137 |
| 30 | Volume breakout · 1h | breakout | 73.34 | -26.66 | 256 | 35.5 | -16.86 | -7.41 | -18.14 | 66 |
| 31 | Keltner breakout · 1h | breakout | 72.31 | -27.69 | 190 | 25.3 | -24.28 | -5.02 | -29.80 | 158 |
| 32 | Connors RSI(2) · 1h | reversion | 71.05 | -28.95 | 295 | 39.3 | -14.13 | -6.91 | -14.24 | 71 |
| 33 | ADX DI cross · 1h | trend | 70.31 | -29.69 | 353 | 20.7 | -36.35 | -5.81 | -41.51 | 311 |
| 34 | Donchian 55/20 · 1h | breakout | 70.15 | -29.85 | 124 | 12.9 | -29.37 | -7.36 | -32.31 | 92 |
| 35 | Ichimoku · 1h | trend | 69.93 | -30.07 | 145 | 14.5 | -21.94 | -5.64 | -24.63 | 89 |
| 36 | Daily: Momentum burst | daily | 68.43 | -31.57 | 41 | 14.6 | -32.50 | -4.10 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 67.87 | -32.13 | 271 | 25.5 | -27.41 | -5.19 | -35.19 | 202 |
| 38 | MACD zero-line · 1h | trend | 67.75 | -32.25 | 252 | 23.0 | -21.83 | -4.03 | -29.22 | 186 |
| 39 | Supertrend · 1h | trend | 66.89 | -33.11 | 280 | 22.1 | -30.74 | -4.78 | -38.09 | 217 |
| 40 | RSI momentum · 1h | momentum | 65.83 | -34.17 | 258 | 17.1 | -34.17 | -5.97 | -41.62 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.29 | -34.71 | 244 | 19.7 | -29.48 | -5.10 | -36.38 | 186 |
| 42 | Max aggression: 1-day momentum ⏸ | meta | 64.23 | -35.77 | 46 | 30.4 | -40.00 | -1.46 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 63.20 | -36.80 | 175 | 10.3 | -27.26 | -6.31 | -31.57 | 115 |
| 44 | Stochastic reversion · 1h | reversion | 62.31 | -37.69 | 600 | 38.3 | -34.53 | -3.38 | -40.68 | 446 |
| 45 | Max aggression: 5-day momentum ⏸ | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.06 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 61.30 | -38.70 | 747 | 25.3 | -36.99 | -5.38 | -43.39 | 619 |
| 47 | ROC + volume · 1h | momentum | 59.54 | -40.46 | 603 | 28.0 | -35.28 | -5.41 | -42.08 | 327 |
| 48 | Triple EMA stack · 1h | trend | 59.53 | -40.47 | 231 | 14.7 | -33.39 | -7.01 | -36.96 | 164 |
| 49 | Hold BTC | benchmark | 59.17 | -40.83 | 7 | 14.3 | -43.60 | -4.82 | -51.56 | 1 |
| 50 | OBV trend · 1h | momentum | 57.41 | -42.59 | 449 | 19.2 | -42.86 | -8.39 | -47.00 | 220 |
| 51 | EMA 9/21 cross · 1h | trend | 57.37 | -42.63 | 391 | 13.8 | -33.81 | -5.99 | -40.03 | 291 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.13 | -8.06 | -60.74 | 650 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.74 | -7.96 | -57.27 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.97 | -35.42 | -99.00 | 5452 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.31 | -25.09 | -83.46 | 1354 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.32 | -36.51 | -92.49 | 2274 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.23 | -24.34 | -89.75 | 1822 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.80 | -27.87 | -89.29 | 2157 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.18 | -21.81 | -84.11 | 1778 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.49 | -39.34 | -97.56 | 3315 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.79 | -40.26 | -95.85 | 3221 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.03 | -30.77 | -92.18 | 2168 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.18 | -27.12 | -78.75 | 1519 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -49.89 | -99.73 | 6146 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.85 | -6.82 | -54.68 | 499 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.46 | -27.89 | -91.82 | 2438 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.15 | -31.56 | -93.15 | 2993 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -57.19 | -99.77 | 5836 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.06 | -35.68 | -92.15 | 2114 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.61 | -20.80 | -51.90 | 651 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.40 | -24.65 | -83.43 | 1852 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.18 | -9.19 | -60.68 | 1142 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.42 | -44.32 | -96.47 | 3101 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -25.17 | -2.47 | -35.46 | 238 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -38.29 | -4.83 | -48.15 | 485 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -51.44 | -99.16 | 5009 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.44 | -20.32 | -69.66 | 1230 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.00 | -36.13 | -94.09 | 2670 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.49 | -3.82 | -41.29 | 426 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.70 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.06 | -28.36 | -82.16 | 1583 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -57.03 | -99.74 | 6300 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.40 | -28.09 | -92.55 | 2491 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.45 | -22.08 | -86.75 | 1964 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.98 | -27.55 | -91.19 | 2081 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -46.77 | -98.34 | 3985 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.41 | -40.48 | -90.60 | 2254 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.24 | -26.68 | -67.75 | 814 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.84 | -16.26 | -65.98 | 1107 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.54 | -16.44 | -86.69 | 1786 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -44.89 | -98.28 | 4338 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -94.70 | -99.91 | 7981 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -30.59 | -3.71 | -42.25 | 200 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.98 | -5.07 | -44.98 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-18T22:00 | Squeeze breakout · 1h | buy | XRP-USD | 19.58 | — | entry signal |
| 2026-12-18T20:55 | Agent (rotation) | sell | TQQQ | 32.31 | 0.39 | selected signal exited |
| 2026-12-18T20:55 | Day trade: Stocks in Play ORB | sell | PLTR | 23.73 | 0.52 | target is flat |
| 2026-12-18T20:55 | Day trade: Stocks in Play ORB | sell | IWM | 23.32 | 0.11 | target is flat |
| 2026-12-18T20:55 | Day trade: Stocks in Play ORB | sell | ETHU | 24.20 | 0.99 | target is flat |
| 2026-12-18T20:55 | Day trade: Stocks in Play ORB | sell | BITX | 24.54 | 1.33 | target is flat |
| 2026-12-18T20:55 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | TQQQ | 114.35 | 1.38 | target is flat |
| 2026-12-18T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | TQQQ | 106.15 | 1.03 | target is flat |
| 2026-12-18T20:55 | Volume breakout · 1h | buy | TNA | 1.31 | — | entry |
| 2026-12-18T20:55 | Opening range 30m | sell | UPRO | 8.00 | 0.22 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 30m | sell | TQQQ | 8.06 | 0.24 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 30m | sell | TNA | 7.81 | 0.00 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 30m | sell | SPY | 7.88 | 0.06 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 30m | sell | QQQ | 7.91 | 0.07 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 30m | sell | PLTR | 7.12 | -0.05 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 30m | sell | MSFT | 7.88 | 0.06 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 30m | sell | IWM | 7.82 | -0.01 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 30m | sell | GOOGL | 7.90 | 0.07 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 30m | sell | AMZN | 7.85 | 0.08 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 30m | sell | AAPL | 7.91 | 0.09 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 15m | sell | UPRO | 7.10 | 0.24 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 15m | sell | TQQQ | 7.13 | 0.27 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 15m | sell | TNA | 6.89 | 0.03 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 15m | sell | SPY | 6.94 | 0.08 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 15m | sell | QQQ | 6.95 | 0.09 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 15m | sell | PLTR | 6.92 | 0.06 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 15m | sell | MSFT | 6.94 | 0.08 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 15m | sell | IWM | 6.87 | 0.01 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 15m | sell | ETHU | 7.05 | 0.19 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 15m | sell | BITX | 6.99 | 0.13 | end-of-day flatten |
| 2026-12-18T20:55 | Opening range 15m | sell | AMZN | 6.85 | 0.05 | end-of-day flatten |
| 2026-12-18T20:35 | Volume breakout · 1h | buy | UPRO | 5.22 | — | entry |
| 2026-12-18T20:35 | Volume breakout · 1h | buy | TQQQ | 5.22 | — | entry |
| 2026-12-18T20:35 | Volume breakout · 1h | buy | SPY | 5.22 | — | entry |
| 2026-12-18T20:35 | Volume breakout · 1h | buy | NVDA | 5.22 | — | entry |
| 2026-12-18T20:35 | Volume breakout · 1h | buy | GOOGL | 5.22 | — | entry |
| 2026-12-18T20:35 | Volume breakout · 1h | sell | TSLA | 3.92 | -0.00 | rebalance down |
| 2026-12-18T20:35 | Volume breakout · 1h | sell | PLTR | 3.82 | -0.04 | rebalance down |
| 2026-12-18T20:35 | Volume breakout · 1h | sell | MSFT | 3.99 | 0.03 | rebalance down |
| 2026-12-18T20:35 | Volume breakout · 1h | sell | META | 3.88 | -0.02 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-20 22:00:05.000122+00:00 -> 2026-12-18 22:10:05.000122+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
