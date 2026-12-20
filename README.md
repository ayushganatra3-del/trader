# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-20T00:50:05.000126+00:00 · 105129 ticks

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

Today: 765 decisions in 153 calls, $0.0107 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-20T00:50 | 1 / 2 / 2 | cash |  |
| Breezy | 2026-12-20T00:50 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-20T00:50 | 1 / 4 / 0 | ETH-USD 52% |  |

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
| 21 | Trend pullback · 1h | trend | 85.21 | -14.79 | 137 | 22.6 | -9.46 | -6.35 | -9.98 | 28 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.04 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -5.76 | -1.53 | -11.73 | 84 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.49 | -20.52 | 3 | 0.0 | -7.13 | -0.51 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.35 | -20.65 | 28 | 21.4 | -13.45 | -3.49 | -15.90 | 19 |
| 26 | Parabolic SAR · 1h | trend | 76.67 | -23.33 | 296 | 29.4 | -24.77 | -4.08 | -32.94 | 192 |
| 27 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.21 | -18.79 | 675 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.30 | -4.07 | -23.53 | 207 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.18 | -3.93 | -24.16 | 130 |
| 30 | Volume breakout · 1h | breakout | 73.31 | -26.69 | 256 | 35.5 | -15.31 | -6.18 | -18.16 | 65 |
| 31 | Keltner breakout · 1h | breakout | 72.29 | -27.71 | 191 | 25.7 | -22.96 | -4.71 | -29.36 | 155 |
| 32 | Connors RSI(2) · 1h | reversion | 71.15 | -28.86 | 301 | 40.2 | -14.01 | -6.83 | -14.48 | 77 |
| 33 | ADX DI cross · 1h | trend | 70.78 | -29.22 | 354 | 20.9 | -34.82 | -5.47 | -41.15 | 308 |
| 34 | Donchian 55/20 · 1h | breakout | 70.37 | -29.63 | 124 | 12.9 | -27.61 | -6.88 | -31.68 | 91 |
| 35 | Ichimoku · 1h | trend | 70.08 | -29.92 | 145 | 14.5 | -19.22 | -4.86 | -23.10 | 88 |
| 36 | Daily: Momentum burst | daily | 68.40 | -31.60 | 41 | 14.6 | -32.50 | -3.91 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 68.01 | -31.99 | 275 | 26.2 | -27.11 | -5.13 | -35.19 | 202 |
| 38 | MACD zero-line · 1h | trend | 67.81 | -32.19 | 253 | 23.3 | -22.68 | -4.17 | -29.88 | 187 |
| 39 | Supertrend · 1h | trend | 67.13 | -32.87 | 280 | 22.1 | -31.74 | -4.98 | -38.01 | 214 |
| 40 | RSI momentum · 1h | momentum | 66.03 | -33.97 | 258 | 17.1 | -34.52 | -6.08 | -41.62 | 186 |
| 41 | Donchian 20/10 · 1h | breakout | 65.36 | -34.64 | 245 | 20.0 | -30.83 | -5.38 | -36.57 | 186 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -40.00 | -1.46 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 63.51 | -36.49 | 175 | 10.3 | -26.01 | -5.95 | -31.57 | 113 |
| 44 | Stochastic reversion · 1h | reversion | 62.30 | -37.70 | 600 | 38.3 | -34.69 | -3.39 | -40.60 | 438 |
| 45 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.06 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 61.19 | -38.80 | 754 | 25.6 | -36.86 | -5.30 | -42.91 | 619 |
| 47 | Hold BTC | benchmark | 60.40 | -39.60 | 7 | 14.3 | -43.18 | -4.66 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 59.89 | -40.11 | 231 | 14.7 | -31.60 | -6.50 | -37.55 | 161 |
| 49 | ROC + volume · 1h | momentum | 59.73 | -40.27 | 608 | 28.5 | -34.52 | -5.30 | -42.07 | 327 |
| 50 | OBV trend · 1h | momentum | 57.78 | -42.22 | 450 | 19.3 | -42.13 | -8.30 | -46.30 | 215 |
| 51 | EMA 9/21 cross · 1h | trend | 57.52 | -42.48 | 391 | 13.8 | -32.84 | -5.74 | -39.01 | 287 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.19 | -8.07 | -60.74 | 648 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.50 | -8.12 | -57.59 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -33.28 | -98.93 | 5434 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.35 | -24.60 | -83.27 | 1356 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.41 | -35.82 | -92.43 | 2281 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.37 | -23.72 | -89.71 | 1823 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.05 | -27.65 | -89.20 | 2158 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.97 | -21.92 | -83.33 | 1785 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.51 | -37.45 | -97.51 | 3313 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.92 | -39.25 | -95.92 | 3265 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.05 | -31.80 | -92.08 | 2177 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.28 | -26.86 | -78.31 | 1527 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -45.83 | -99.71 | 6130 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.78 | -6.56 | -54.73 | 494 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.66 | -27.93 | -91.73 | 2437 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.32 | -31.92 | -93.32 | 3005 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -54.24 | -99.77 | 5845 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.23 | -34.77 | -92.23 | 2115 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.85 | -20.43 | -51.98 | 650 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.94 | -24.46 | -83.94 | 1882 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.22 | -8.87 | -60.09 | 1138 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.41 | -43.71 | -96.41 | 3109 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.11 | -3.47 | -39.66 | 238 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.36 | -5.03 | -48.15 | 482 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.11 | -47.92 | -99.11 | 5000 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.89 | -20.11 | -69.89 | 1238 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.15 | -36.38 | -94.15 | 2671 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.82 | -3.88 | -41.29 | 420 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.70 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.57 | -28.62 | -82.57 | 1582 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -51.19 | -99.73 | 6289 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.23 | -26.97 | -92.32 | 2480 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.05 | -21.26 | -86.23 | 1950 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.58 | -26.02 | -90.70 | 2066 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.28 | -43.50 | -98.28 | 3979 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.62 | -39.43 | -90.62 | 2248 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.16 | -27.79 | -68.16 | 820 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.25 | -16.23 | -65.59 | 1106 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.41 | -16.08 | -86.59 | 1785 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.18 | -41.78 | -98.19 | 4327 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -83.14 | -99.91 | 7967 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.02 | -4.20 | -42.93 | 196 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.98 | -5.07 | -44.98 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-19T22:00 | ADX DI cross · 1h | buy | XRP-USD | 3.94 | — | entry signal |
| 2026-12-19T21:00 | Trend pullback · 1h | buy | SOL-USD | 21.31 | — | entry signal |
| 2026-12-19T21:00 | Trend pullback · 1h | buy | ETH-USD | 21.31 | — | entry signal |
| 2026-12-19T21:00 | ADX DI cross · 1h | sell | XRP-USD | 3.94 | 0.13 | exit signal |
| 2026-12-19T19:00 | Agent (rotation) | sell | XRP-USD | 8.16 | 0.13 | selected signal exited |
| 2026-12-19T19:00 | Connors RSI(2) · 1h | buy | XRP-USD | 6.07 | — | entry signal |
| 2026-12-19T19:00 | Connors RSI(2) · 1h | buy | SOL-USD | 11.83 | — | entry signal |
| 2026-12-19T19:00 | Connors RSI(2) · 1h | buy | ETH-USD | 11.83 | — | entry signal |
| 2026-12-19T19:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 11.83 | — | entry signal |
| 2026-12-19T19:00 | Connors RSI(2) · 1h | buy | BTC-USD | 11.83 | — | entry signal |
| 2026-12-19T19:00 | Squeeze breakout · 1h | sell | XRP-USD | 19.78 | 0.19 | exit signal |
| 2026-12-19T19:00 | Bollinger breakout · 1h | sell | SOL-USD | 2.73 | 0.10 | exit signal |
| 2026-12-19T19:00 | Bollinger breakout · 1h | sell | DOGE-USD | 3.93 | 0.19 | exit signal |
| 2026-12-19T19:00 | Bollinger breakout · 1h | sell | BTC-USD | 3.39 | -0.01 | exit signal |
| 2026-12-19T19:00 | Donchian 20/10 · 1h | buy | BTC-USD | 3.63 | — | entry |
| 2026-12-19T19:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 3.55 | 0.13 | exit signal |
| 2026-12-19T19:00 | OBV trend · 1h | sell | ETH-USD | 4.16 | 0.10 | exit signal |
| 2026-12-19T19:00 | ROC + volume · 1h | sell | XRP-USD | 2.57 | -0.04 | exit signal |
| 2026-12-19T19:00 | ROC + volume · 1h | sell | SOL-USD | 2.57 | 0.11 | exit signal |
| 2026-12-19T19:00 | ROC + volume · 1h | sell | DOGE-USD | 3.45 | 0.23 | exit signal |
| 2026-12-19T19:00 | ROC + volume · 1h | sell | BTC-USD | 2.63 | 0.07 | exit signal |
| 2026-12-19T19:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 5.02 | -0.09 | exit signal |
| 2026-12-19T19:00 | Parabolic SAR · 1h | sell | SOL-USD | 10.80 | -0.20 | exit signal |
| 2026-12-19T19:00 | Parabolic SAR · 1h | sell | DOGE-USD | 11.10 | 0.53 | exit signal |
| 2026-12-19T18:15 | Keltner breakout · 1h | buy | DOGE-USD | 1.42 | — | entry |
| 2026-12-19T18:15 | Keltner breakout · 1h | buy | BTC-USD | 3.44 | — | entry |
| 2026-12-19T18:15 | Keltner breakout · 1h | sell | ETH-USD | 4.58 | 0.10 | stop-loss |
| 2026-12-19T18:15 | Bollinger breakout · 1h | buy | BTC-USD | 3.41 | — | entry |
| 2026-12-19T18:15 | Bollinger breakout · 1h | sell | ETH-USD | 4.04 | 0.09 | stop-loss |
| 2026-12-19T18:00 | ROC + volume · 1h | buy | XRP-USD | 2.60 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-22 00:50:05.000126+00:00 -> 2026-12-20 01:00:05.000126+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
