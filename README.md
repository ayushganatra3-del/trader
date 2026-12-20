# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-20T09:45:05.000124+00:00 · 105658 ticks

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

Today: 8700 decisions in 1740 calls, $0.1215 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-20T09:45 | 1 / 4 / 0 | cash |  |
| Breezy | 2026-12-20T09:45 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-20T09:45 | 0 / 5 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 3.11 | +15.08% | 8 |
| RSI(14) reversion | ETHU | 2.73 | +9.64% | 5 |
| VWAP momentum | TNA | 2.56 | +4.24% | 6 |
| RSI(14) reversion | BITX | 2.20 | +8.00% | 5 |
| EMA 9/21 cross | AMD | 1.99 | +8.96% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.62 | 18.62 | 0 | — | 8.32 | 2.66 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.89 | 2.07 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 0.97 | 0.34 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 14.01 | 4.04 | -4.07 | 224 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.65 | 2.65 | 0 | — | -1.70 | -0.22 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 102.60 | 2.60 | 36 | 27.8 | 6.86 | 1.72 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.34 | 2.34 | 86 | 45.3 | 7.88 | 1.34 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.95 | 0.95 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -5.27 | -1.08 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.46 | -3.54 | 382 | 36.1 | 3.15 | 0.85 | -9.46 | 231 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.34 | -0.10 | -7.18 | 53 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.40 | -5.60 | 0 | — | -7.07 | -1.25 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.64 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.48 | -10.11 | 517 |
| 20 | Squeeze breakout · 1h | breakout | 85.35 | -14.65 | 103 | 20.4 | -6.82 | -1.87 | -13.12 | 63 |
| 21 | Trend pullback · 1h | trend | 83.95 | -16.05 | 140 | 22.1 | -10.85 | -6.77 | -11.46 | 30 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.04 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -5.76 | -1.53 | -11.73 | 84 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.49 | -20.52 | 3 | 0.0 | -7.13 | -0.51 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.35 | -20.65 | 28 | 21.4 | -13.45 | -3.49 | -15.90 | 19 |
| 26 | Parabolic SAR · 1h | trend | 76.67 | -23.33 | 296 | 29.4 | -24.77 | -4.08 | -32.94 | 193 |
| 27 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.21 | -18.78 | 675 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.30 | -4.07 | -23.53 | 207 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.18 | -3.93 | -24.16 | 130 |
| 30 | Volume breakout · 1h | breakout | 73.31 | -26.69 | 256 | 35.5 | -15.16 | -6.05 | -18.15 | 67 |
| 31 | Keltner breakout · 1h | breakout | 72.22 | -27.78 | 194 | 25.3 | -23.13 | -4.76 | -29.36 | 155 |
| 32 | Connors RSI(2) · 1h | reversion | 70.63 | -29.37 | 306 | 39.5 | -14.71 | -7.17 | -14.92 | 82 |
| 33 | ADX DI cross · 1h | trend | 70.53 | -29.47 | 359 | 21.7 | -36.33 | -5.78 | -41.50 | 310 |
| 34 | Donchian 55/20 · 1h | breakout | 70.27 | -29.73 | 125 | 13.6 | -26.25 | -6.49 | -29.60 | 86 |
| 35 | Ichimoku · 1h | trend | 69.99 | -30.01 | 146 | 15.1 | -19.72 | -5.00 | -23.10 | 88 |
| 36 | Daily: Momentum burst | daily | 68.40 | -31.60 | 41 | 14.6 | -32.51 | -3.91 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 68.01 | -31.99 | 275 | 26.2 | -27.11 | -5.13 | -35.19 | 202 |
| 38 | MACD zero-line · 1h | trend | 67.81 | -32.19 | 253 | 23.3 | -20.63 | -3.77 | -29.06 | 182 |
| 39 | Supertrend · 1h | trend | 67.09 | -32.91 | 280 | 22.1 | -31.04 | -4.87 | -36.37 | 210 |
| 40 | RSI momentum · 1h | momentum | 66.00 | -34.00 | 259 | 17.4 | -35.12 | -6.24 | -41.13 | 184 |
| 41 | Donchian 20/10 · 1h | breakout | 65.33 | -34.67 | 246 | 19.9 | -30.87 | -5.39 | -36.57 | 186 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -40.00 | -1.46 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 63.50 | -36.51 | 175 | 10.3 | -26.13 | -5.97 | -31.63 | 113 |
| 44 | Stochastic reversion · 1h | reversion | 62.31 | -37.69 | 600 | 38.3 | -34.77 | -3.41 | -40.72 | 439 |
| 45 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.06 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 61.12 | -38.88 | 756 | 25.5 | -36.94 | -5.32 | -42.91 | 619 |
| 47 | Hold BTC | benchmark | 59.85 | -40.15 | 7 | 14.3 | -43.63 | -4.74 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 59.77 | -40.23 | 234 | 15.4 | -33.01 | -6.93 | -37.00 | 161 |
| 49 | ROC + volume · 1h | momentum | 59.73 | -40.27 | 608 | 28.5 | -34.52 | -5.30 | -42.07 | 327 |
| 50 | OBV trend · 1h | momentum | 57.58 | -42.42 | 455 | 20.0 | -42.53 | -8.43 | -46.27 | 218 |
| 51 | EMA 9/21 cross · 1h | trend | 57.48 | -42.52 | 393 | 14.0 | -32.79 | -5.75 | -38.83 | 284 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.97 | -8.01 | -60.74 | 650 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.39 | -8.13 | -57.13 | 590 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -33.94 | -98.91 | 5434 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.34 | -24.99 | -83.05 | 1358 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.27 | -36.34 | -92.27 | 2274 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.19 | -23.89 | -89.48 | 1819 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.93 | -28.16 | -88.93 | 2157 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.00 | -21.98 | -83.30 | 1786 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.47 | -38.11 | -97.48 | 3310 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.83 | -40.39 | -95.83 | 3260 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.18 | -32.48 | -92.18 | 2177 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.06 | -26.82 | -78.13 | 1522 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -48.22 | -99.72 | 6143 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.06 | -6.64 | -54.73 | 489 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.42 | -28.27 | -91.43 | 2429 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.28 | -31.91 | -93.28 | 3002 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -56.72 | -99.77 | 5836 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.23 | -35.81 | -92.23 | 2116 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.42 | -20.59 | -52.21 | 646 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.04 | -24.76 | -84.04 | 1883 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.21 | -8.91 | -60.09 | 1140 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.35 | -44.86 | -96.35 | 3105 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.52 | -3.38 | -38.24 | 210 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.41 | -5.04 | -48.15 | 487 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.11 | -49.55 | -99.11 | 4999 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.53 | -20.38 | -69.56 | 1235 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.02 | -37.13 | -94.04 | 2664 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.62 | -3.84 | -41.29 | 424 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.70 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.33 | -29.14 | -82.41 | 1579 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -53.56 | -99.73 | 6291 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.24 | -27.50 | -92.27 | 2477 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.20 | -21.56 | -86.23 | 1957 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.66 | -26.54 | -90.69 | 2077 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -45.35 | -98.32 | 3989 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.78 | -40.79 | -90.78 | 2256 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.78 | -28.09 | -68.20 | 813 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.95 | -16.34 | -65.27 | 1105 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.69 | -16.29 | -86.76 | 1792 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.21 | -43.52 | -98.21 | 4328 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -91.46 | -99.90 | 7955 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.48 | -4.27 | -42.94 | 196 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.40 | -4.96 | -45.00 | 273 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-20T09:00 | OBV trend · 1h | buy | SOL-USD | 3.84 | — | entry signal |
| 2026-12-20T09:00 | OBV trend · 1h | buy | ETH-USD | 3.84 | — | entry signal |
| 2026-12-20T09:00 | ADX DI cross · 1h | buy | DOGE-USD | 5.04 | — | entry signal |
| 2026-12-20T09:00 | Parabolic SAR · 1h | buy | DOGE-USD | 12.78 | — | entry signal |
| 2026-12-20T08:00 | OBV trend · 1h | buy | DOGE-USD | 4.43 | — | entry signal |
| 2026-12-20T08:00 | Trend pullback · 1h | buy | DOGE-USD | 20.95 | — | entry signal |
| 2026-12-20T07:00 | Connors RSI(2) · 1h | sell | XRP-USD | 11.79 | -0.16 | exit signal |
| 2026-12-20T07:00 | Connors RSI(2) · 1h | sell | SOL-USD | 14.13 | -0.06 | exit signal |
| 2026-12-20T07:00 | Connors RSI(2) · 1h | sell | ETH-USD | 11.74 | -0.09 | exit signal |
| 2026-12-20T07:00 | Connors RSI(2) · 1h | sell | BTC-USD | 11.72 | -0.10 | exit signal |
| 2026-12-20T07:00 | Triple EMA stack · 1h | sell | ETH-USD | 3.12 | 0.16 | exit signal |
| 2026-12-20T06:00 | Connors RSI(2) · 1h | buy | SOL-USD | 8.14 | — | rebalance up |
| 2026-12-20T06:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 11.80 | -0.03 | exit signal |
| 2026-12-20T06:00 | Triple EMA stack · 1h | sell | SOL-USD | 2.59 | 0.07 | exit signal |
| 2026-12-20T06:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 1.03 | -0.01 | exit signal |
| 2026-12-20T05:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 1.03 | — | entry |
| 2026-12-20T05:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 1.03 | 0.01 | exit signal |
| 2026-12-20T04:00 | Stochastic reversion · 1h | buy | XRP-USD | 15.58 | — | entry signal |
| 2026-12-20T04:00 | OBV trend · 1h | sell | SOL-USD | 3.28 | 0.10 | exit signal |
| 2026-12-20T04:00 | OBV trend · 1h | sell | ETH-USD | 3.35 | -0.06 | exit signal |
| 2026-12-20T04:00 | RSI momentum · 1h | buy | SOL-USD | 3.05 | — | entry |
| 2026-12-20T04:00 | RSI momentum · 1h | sell | BTC-USD | 3.05 | 0.04 | exit signal |
| 2026-12-20T04:00 | ADX DI cross · 1h | sell | ETH-USD | 4.02 | 0.21 | exit signal |
| 2026-12-20T04:00 | Triple EMA stack · 1h | sell | BTC-USD | 3.01 | -0.00 | exit signal |
| 2026-12-20T03:10 | Trend pullback · 1h | sell | BTC-USD | 20.80 | -0.34 | stop-loss |
| 2026-12-20T03:05 | Trend pullback · 1h | buy | SOL-USD | 4.19 | — | rebalance up |
| 2026-12-20T03:05 | Trend pullback · 1h | sell | DOGE-USD | 20.83 | -0.54 | stop-loss |
| 2026-12-20T03:00 | Connors RSI(2) · 1h | buy | SOL-USD | 6.05 | — | entry signal |
| 2026-12-20T03:00 | Connors RSI(2) · 1h | buy | ETH-USD | 11.83 | — | entry signal |
| 2026-12-20T03:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 11.83 | — | entry signal |
| 2026-12-20T03:00 | Connors RSI(2) · 1h | buy | BTC-USD | 11.83 | — | entry signal |
| 2026-12-20T03:00 | Connors RSI(2) · 1h | sell | XRP-USD | 5.76 | -0.08 | rebalance down |
| 2026-12-20T03:00 | Keltner breakout · 1h | sell | SOL-USD | 1.38 | -0.01 | exit signal |
| 2026-12-20T03:00 | Donchian 55/20 · 1h | sell | DOGE-USD | 3.64 | 0.02 | exit signal |
| 2026-12-20T03:00 | Donchian 20/10 · 1h | sell | BTC-USD | 3.60 | -0.04 | exit signal |
| 2026-12-20T03:00 | OBV trend · 1h | sell | DOGE-USD | 4.22 | 0.16 | exit signal |
| 2026-12-20T03:00 | OBV trend · 1h | sell | BTC-USD | 3.62 | 0.05 | exit signal |
| 2026-12-20T03:00 | Heikin-Ashi · 1h | sell | ETH-USD | 4.64 | -0.07 | exit signal |
| 2026-12-20T03:00 | Ichimoku · 1h | sell | ETH-USD | 7.76 | 0.21 | exit signal |
| 2026-12-20T03:00 | ADX DI cross · 1h | sell | SOL-USD | 4.04 | 0.16 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-22 09:45:05.000124+00:00 -> 2026-12-20 09:55:05.000124+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
