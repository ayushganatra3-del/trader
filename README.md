# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-19T09:00:05.000132+00:00 · 104188 ticks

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

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.53 · VIX 17.39 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.1, META 5.8, AMD 5.2, LABU 4.0, TECL 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 7995 decisions in 1599 calls, $0.1114 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-19T09:00 | 2 / 3 / 0 | cash |  |
| Breezy | 2026-12-19T09:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-19T09:00 | 3 / 2 / 0 | ETH-USD 51% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 3.40 | +15.83% | 9 |
| RSI(14) reversion | ETHU | 3.34 | +11.57% | 6 |
| RSI(14) reversion | BITX | 2.36 | +8.40% | 6 |
| CCI reversion | ETHU | 1.93 | +7.43% | 15 |
| Opening range 15m | GOOGL | 1.93 | +3.26% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.62 | 18.62 | 0 | — | 8.32 | 2.65 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.89 | 2.07 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 0.97 | 0.34 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.65 | 3.92 | -4.07 | 224 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.65 | 2.65 | 0 | — | -1.70 | -0.27 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 102.60 | 2.60 | 36 | 27.8 | 6.66 | 1.69 | -3.80 | 21 |
| 7 | Copy: Insider buying | copy | 102.34 | 2.34 | 86 | 45.3 | 10.18 | 1.67 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.95 | 0.95 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -5.27 | -1.12 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.55 | -3.45 | 381 | 36.0 | 2.17 | 0.63 | -9.55 | 239 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.56 | -0.20 | -7.39 | 53 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.40 | -5.60 | 0 | — | -7.07 | -1.26 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.70 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.76 | -10.11 | 517 |
| 20 | Squeeze breakout · 1h | breakout | 85.57 | -14.43 | 102 | 19.6 | -6.59 | -1.79 | -13.14 | 63 |
| 21 | Trend pullback · 1h | trend | 85.25 | -14.74 | 137 | 22.6 | -9.41 | -6.32 | -9.98 | 24 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -4.80 | -1.24 | -11.73 | 86 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.49 | -20.52 | 3 | 0.0 | -7.13 | -0.55 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.35 | -20.65 | 28 | 21.4 | -13.45 | -3.38 | -15.90 | 19 |
| 26 | Parabolic SAR · 1h | trend | 77.14 | -22.86 | 292 | 28.8 | -23.55 | -3.81 | -33.46 | 194 |
| 27 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.42 | -18.78 | 675 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.24 | -4.05 | -23.53 | 213 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.18 | -3.93 | -24.16 | 130 |
| 30 | Volume breakout · 1h | breakout | 73.31 | -26.69 | 256 | 35.5 | -15.17 | -6.09 | -18.24 | 67 |
| 31 | Keltner breakout · 1h | breakout | 72.40 | -27.60 | 190 | 25.3 | -22.88 | -4.68 | -29.36 | 155 |
| 32 | Connors RSI(2) · 1h | reversion | 71.04 | -28.96 | 295 | 39.3 | -14.13 | -6.91 | -14.24 | 71 |
| 33 | ADX DI cross · 1h | trend | 70.89 | -29.11 | 353 | 20.7 | -35.21 | -5.56 | -40.82 | 307 |
| 34 | Donchian 55/20 · 1h | breakout | 70.40 | -29.60 | 124 | 12.9 | -27.55 | -6.86 | -31.68 | 91 |
| 35 | Ichimoku · 1h | trend | 70.10 | -29.90 | 145 | 14.5 | -20.70 | -5.21 | -24.52 | 92 |
| 36 | Daily: Momentum burst | daily | 68.40 | -31.60 | 41 | 14.6 | -32.51 | -4.11 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 68.21 | -31.79 | 271 | 25.5 | -26.87 | -5.06 | -35.19 | 202 |
| 38 | MACD zero-line · 1h | trend | 67.80 | -32.20 | 252 | 23.0 | -21.59 | -3.97 | -29.22 | 186 |
| 39 | Supertrend · 1h | trend | 67.15 | -32.85 | 280 | 22.1 | -31.02 | -4.87 | -37.45 | 214 |
| 40 | RSI momentum · 1h | momentum | 66.05 | -33.95 | 258 | 17.1 | -33.72 | -5.86 | -41.62 | 187 |
| 41 | Donchian 20/10 · 1h | breakout | 65.41 | -34.59 | 244 | 19.7 | -30.66 | -5.33 | -36.58 | 186 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -40.00 | -1.46 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 63.55 | -36.45 | 175 | 10.3 | -26.70 | -6.13 | -31.57 | 115 |
| 44 | Stochastic reversion · 1h | reversion | 62.30 | -37.70 | 600 | 38.3 | -34.69 | -3.40 | -40.60 | 438 |
| 45 | Heikin-Ashi · 1h | trend | 61.47 | -38.53 | 748 | 25.4 | -36.55 | -5.25 | -43.39 | 621 |
| 46 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.06 | -67.77 | 23 |
| 47 | Hold BTC | benchmark | 60.44 | -39.56 | 7 | 14.3 | -42.91 | -4.67 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 59.92 | -40.08 | 231 | 14.7 | -32.61 | -6.78 | -36.74 | 161 |
| 49 | ROC + volume · 1h | momentum | 59.90 | -40.10 | 603 | 28.0 | -34.59 | -5.31 | -42.08 | 328 |
| 50 | OBV trend · 1h | momentum | 57.91 | -42.09 | 449 | 19.2 | -40.83 | -7.84 | -46.13 | 214 |
| 51 | EMA 9/21 cross · 1h | trend | 57.53 | -42.47 | 391 | 13.8 | -32.50 | -5.69 | -38.81 | 286 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.57 | -8.13 | -61.08 | 649 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.15 | -8.08 | -57.24 | 587 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -33.36 | -98.94 | 5424 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.77 | -23.87 | -83.46 | 1349 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.04 | -34.41 | -92.38 | 2268 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.77 | -23.22 | -89.75 | 1816 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.40 | -27.06 | -89.29 | 2149 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.17 | -21.74 | -84.14 | 1794 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.41 | -36.52 | -97.52 | 3310 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.68 | -38.65 | -95.79 | 3247 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.46 | -28.76 | -91.80 | 2143 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.11 | -27.10 | -78.37 | 1523 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -46.71 | -99.72 | 6125 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.53 | -6.74 | -54.68 | 499 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.31 | -27.73 | -91.77 | 2435 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -32.84 | -93.39 | 3020 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -54.74 | -99.76 | 5835 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.05 | -35.26 | -92.12 | 2111 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.58 | -20.76 | -51.94 | 651 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.38 | -24.83 | -83.62 | 1871 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.37 | -9.03 | -60.69 | 1142 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.37 | -42.80 | -96.40 | 3107 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -36.20 | -3.72 | -42.76 | 237 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.29 | -5.03 | -48.15 | 481 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.13 | -48.04 | -99.14 | 4999 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.59 | -20.52 | -69.61 | 1235 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.96 | -36.41 | -94.03 | 2668 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.82 | -3.88 | -41.29 | 420 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.70 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.01 | -28.91 | -82.31 | 1580 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -52.89 | -99.74 | 6296 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.38 | -27.33 | -92.52 | 2487 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.36 | -21.43 | -86.65 | 1960 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.76 | -26.22 | -91.06 | 2069 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -44.28 | -98.32 | 3978 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.40 | -40.14 | -90.61 | 2256 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.85 | -28.21 | -68.31 | 816 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -62.97 | -15.87 | -65.72 | 1102 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.64 | -16.16 | -86.77 | 1785 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -42.51 | -98.25 | 4336 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -88.97 | -99.91 | 7973 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.35 | -4.09 | -42.17 | 195 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.98 | -5.07 | -44.98 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-19T03:00 | Heikin-Ashi · 1h | buy | BTC-USD | 3.84 | — | entry signal |
| 2026-12-19T00:35 | Donchian 55/20 · 1h | buy | DOGE-USD | 3.63 | — | entry |
| 2026-12-19T00:35 | Donchian 55/20 · 1h | sell | ETH-USD | 3.63 | 0.29 | rebalance down |
| 2026-12-19T00:35 | Triple EMA stack · 1h | buy | BTC-USD | 3.02 | — | entry |
| 2026-12-19T00:35 | Triple EMA stack · 1h | sell | ETH-USD | 3.02 | 0.17 | rebalance down |
| 2026-12-19T00:05 | Agent (rotation) | buy | XRP-USD | 8.03 | — | entry |
| 2026-12-19T00:00 | Heikin-Ashi · 1h | sell | BTC-USD | 4.07 | 0.00 | exit signal |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-21 09:00:05.000132+00:00 -> 2026-12-19 09:10:05.000132+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
