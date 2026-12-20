# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-20T03:46:05.000169+00:00 · 105303 ticks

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

Today: 3375 decisions in 675 calls, $0.0472 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-20T03:46 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-20T03:46 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-20T03:46 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 3.11 | +15.08% | 8 |
| RSI(14) reversion | ETHU | 2.73 | +9.64% | 5 |
| RSI(14) reversion | BITX | 2.20 | +8.00% | 5 |
| EMA 9/21 cross | AMD | 1.99 | +8.96% | 4 |
| MFI reversion | ETHU | 1.95 | +14.58% | 5 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.62 | 18.62 | 0 | — | 8.32 | 2.66 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.89 | 2.07 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 0.97 | 0.34 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.85 | 4.00 | -4.07 | 224 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.65 | 2.65 | 0 | — | -1.70 | -0.22 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 102.60 | 2.60 | 36 | 27.8 | 7.13 | 1.78 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.34 | 2.34 | 86 | 45.3 | 10.18 | 1.67 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.95 | 0.95 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -5.27 | -1.08 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.46 | -3.54 | 382 | 36.1 | 2.23 | 0.64 | -9.49 | 239 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.34 | -0.10 | -7.18 | 53 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.40 | -5.60 | 0 | — | -7.07 | -1.25 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.64 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.48 | -10.11 | 517 |
| 20 | Squeeze breakout · 1h | breakout | 85.36 | -14.64 | 103 | 20.4 | -6.82 | -1.86 | -13.12 | 63 |
| 21 | Trend pullback · 1h | trend | 83.59 | -16.41 | 140 | 22.1 | -11.25 | -6.73 | -11.46 | 29 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.04 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -5.76 | -1.53 | -11.73 | 84 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.49 | -20.52 | 3 | 0.0 | -7.13 | -0.51 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.35 | -20.65 | 28 | 21.4 | -13.45 | -3.49 | -15.90 | 19 |
| 26 | Parabolic SAR · 1h | trend | 76.67 | -23.33 | 296 | 29.4 | -24.77 | -4.08 | -32.94 | 192 |
| 27 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.21 | -18.79 | 675 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.30 | -4.07 | -23.53 | 207 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.18 | -3.93 | -24.16 | 130 |
| 30 | Volume breakout · 1h | breakout | 73.31 | -26.69 | 256 | 35.5 | -15.31 | -6.18 | -18.16 | 65 |
| 31 | Keltner breakout · 1h | breakout | 72.22 | -27.78 | 194 | 25.3 | -22.78 | -4.65 | -29.36 | 155 |
| 32 | Connors RSI(2) · 1h | reversion | 70.65 | -29.35 | 301 | 40.2 | -14.67 | -7.16 | -14.92 | 82 |
| 33 | ADX DI cross · 1h | trend | 70.53 | -29.47 | 358 | 21.5 | -35.11 | -5.52 | -41.65 | 310 |
| 34 | Donchian 55/20 · 1h | breakout | 70.24 | -29.75 | 125 | 13.6 | -28.04 | -7.00 | -31.31 | 91 |
| 35 | Ichimoku · 1h | trend | 69.99 | -30.01 | 146 | 15.1 | -19.73 | -5.00 | -23.10 | 88 |
| 36 | Daily: Momentum burst | daily | 68.40 | -31.60 | 41 | 14.6 | -32.50 | -3.91 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 68.01 | -31.99 | 275 | 26.2 | -27.11 | -5.13 | -35.19 | 202 |
| 38 | MACD zero-line · 1h | trend | 67.81 | -32.19 | 253 | 23.3 | -22.68 | -4.17 | -29.88 | 187 |
| 39 | Supertrend · 1h | trend | 67.00 | -33.00 | 280 | 22.1 | -31.45 | -4.95 | -36.94 | 212 |
| 40 | RSI momentum · 1h | momentum | 65.92 | -34.08 | 258 | 17.1 | -34.90 | -6.17 | -41.62 | 186 |
| 41 | Donchian 20/10 · 1h | breakout | 65.33 | -34.67 | 246 | 19.9 | -30.87 | -5.39 | -36.57 | 186 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -40.00 | -1.46 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 63.35 | -36.65 | 175 | 10.3 | -26.29 | -6.02 | -31.63 | 113 |
| 44 | Stochastic reversion · 1h | reversion | 62.30 | -37.70 | 600 | 38.3 | -35.02 | -3.43 | -40.89 | 439 |
| 45 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.06 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 61.12 | -38.88 | 756 | 25.5 | -36.94 | -5.32 | -42.91 | 619 |
| 47 | ROC + volume · 1h | momentum | 59.73 | -40.27 | 608 | 28.5 | -34.52 | -5.30 | -42.07 | 327 |
| 48 | Triple EMA stack · 1h | trend | 59.71 | -40.29 | 231 | 14.7 | -32.48 | -6.78 | -37.59 | 161 |
| 49 | Hold BTC | benchmark | 59.65 | -40.35 | 7 | 14.3 | -44.15 | -4.77 | -51.56 | 1 |
| 50 | OBV trend · 1h | momentum | 57.58 | -42.42 | 453 | 19.9 | -42.12 | -8.28 | -46.29 | 215 |
| 51 | EMA 9/21 cross · 1h | trend | 57.43 | -42.57 | 391 | 13.8 | -33.27 | -5.83 | -39.22 | 286 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.32 | -8.11 | -60.74 | 647 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.72 | -8.21 | -57.20 | 590 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -33.46 | -98.93 | 5436 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.40 | -24.78 | -83.22 | 1355 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.38 | -36.01 | -92.38 | 2277 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.33 | -23.80 | -89.64 | 1821 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.95 | -27.69 | -89.09 | 2153 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.04 | -22.03 | -83.33 | 1786 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.50 | -37.61 | -97.50 | 3310 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.86 | -39.46 | -95.86 | 3255 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.94 | -31.99 | -91.97 | 2168 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.24 | -26.93 | -78.24 | 1524 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -47.52 | -99.72 | 6144 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.78 | -6.56 | -54.73 | 494 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.47 | -27.93 | -91.54 | 2428 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.31 | -31.93 | -93.31 | 3005 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.18 | -99.77 | 5840 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.21 | -34.92 | -92.21 | 2113 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.69 | -20.43 | -51.98 | 648 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.90 | -24.46 | -83.90 | 1881 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.17 | -8.90 | -60.09 | 1137 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.38 | -43.78 | -96.38 | 3103 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.65 | -4.13 | -41.50 | 247 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.73 | -5.11 | -48.15 | 483 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.13 | -49.27 | -99.13 | 5005 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.38 | -20.11 | -69.38 | 1232 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.02 | -36.38 | -94.02 | 2662 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.81 | -3.87 | -41.29 | 420 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.70 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.28 | -28.62 | -82.28 | 1577 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -53.04 | -99.73 | 6293 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.37 | -27.49 | -92.37 | 2489 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.23 | -21.54 | -86.24 | 1959 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.68 | -26.41 | -90.69 | 2072 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -45.03 | -98.33 | 3990 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.66 | -39.91 | -90.66 | 2249 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.00 | -27.79 | -68.07 | 818 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.89 | -16.23 | -65.27 | 1101 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.66 | -16.31 | -86.70 | 1795 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.23 | -43.39 | -98.23 | 4333 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -84.58 | -99.91 | 7958 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.02 | -4.20 | -42.93 | 196 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.98 | -5.07 | -44.98 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-20T03:00 | ADX DI cross · 1h | sell | DOGE-USD | 4.06 | 0.25 | exit signal |
| 2026-12-20T03:00 | ADX DI cross · 1h | sell | BTC-USD | 3.96 | 0.08 | exit signal |
| 2026-12-20T02:56 | Keltner breakout · 1h | sell | BTC-USD | 3.41 | -0.03 | stop-loss |
| 2026-12-20T02:56 | Trend pullback · 1h | buy | BTC-USD | 12.41 | — | rebalance up |
| 2026-12-20T02:56 | Trend pullback · 1h | sell | XRP-USD | 20.80 | -0.46 | stop-loss |
| 2026-12-20T02:40 | Keltner breakout · 1h | buy | SOL-USD | 1.39 | — | entry |
| 2026-12-20T02:40 | Keltner breakout · 1h | sell | DOGE-USD | 1.39 | -0.03 | stop-loss |
| 2026-12-20T02:00 | Connors RSI(2) · 1h | buy | XRP-USD | 17.79 | — | entry signal |
| 2026-12-20T02:00 | Trend pullback · 1h | buy | BTC-USD | 8.73 | — | entry signal |
| 2026-12-20T02:00 | Trend pullback · 1h | sell | SOL-USD | 4.30 | -0.01 | rebalance down |
| 2026-12-20T02:00 | Trend pullback · 1h | sell | ETH-USD | 4.43 | 0.01 | rebalance down |
| 2026-12-20T02:00 | ADX DI cross · 1h | sell | XRP-USD | 3.88 | -0.06 | exit signal |
| 2026-12-20T01:00 | OBV trend · 1h | sell | XRP-USD | 1.47 | 0.03 | exit signal |
| 2026-12-20T01:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 4.66 | -0.05 | exit signal |
| 2026-12-20T00:00 | OBV trend · 1h | buy | ETH-USD | 3.40 | — | entry |
| 2026-12-20T00:00 | Heikin-Ashi · 1h | buy | ETH-USD | 4.71 | — | entry signal |
| 2026-12-20T00:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 4.71 | — | entry signal |
| 2026-12-19T22:00 | Connors RSI(2) · 1h | sell | XRP-USD | 6.07 | 0.00 | exit signal |
| 2026-12-19T22:00 | Connors RSI(2) · 1h | sell | SOL-USD | 11.89 | 0.06 | exit signal |
| 2026-12-19T22:00 | Connors RSI(2) · 1h | sell | ETH-USD | 11.89 | 0.06 | exit signal |
| 2026-12-19T22:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 11.85 | 0.02 | exit signal |
| 2026-12-19T22:00 | Connors RSI(2) · 1h | sell | BTC-USD | 11.85 | 0.02 | exit signal |
| 2026-12-19T22:00 | Trend pullback · 1h | buy | XRP-USD | 21.26 | — | entry signal |
| 2026-12-19T22:00 | Trend pullback · 1h | buy | DOGE-USD | 21.37 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-22 03:46:05.000169+00:00 -> 2026-12-20 03:56:05.000169+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
