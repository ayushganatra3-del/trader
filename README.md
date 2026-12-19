# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-19T16:55:05.000133+00:00 · 104657 ticks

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

Today: 15030 decisions in 3006 calls, $0.2089 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-19T16:55 | 0 / 4 / 1 | cash |  |
| Breezy | 2026-12-19T16:55 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-19T16:55 | 3 / 2 / 0 | BTC-USD 70% |  |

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
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 14.01 | 4.04 | -4.07 | 224 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.65 | 2.65 | 0 | — | -1.70 | -0.27 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 102.60 | 2.60 | 36 | 27.8 | 6.86 | 1.72 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.34 | 2.34 | 86 | 45.3 | 10.18 | 1.67 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.95 | 0.95 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -5.27 | -1.12 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.56 | -3.44 | 381 | 36.0 | 2.28 | 0.65 | -9.46 | 239 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.34 | -0.10 | -7.18 | 53 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.40 | -5.60 | 0 | — | -7.07 | -1.26 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.70 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.76 | -10.11 | 517 |
| 20 | Squeeze breakout · 1h | breakout | 85.58 | -14.42 | 102 | 19.6 | -6.56 | -1.78 | -13.12 | 63 |
| 21 | Trend pullback · 1h | trend | 85.25 | -14.74 | 137 | 22.6 | -9.41 | -6.32 | -9.98 | 24 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -4.80 | -1.24 | -11.73 | 86 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.49 | -20.52 | 3 | 0.0 | -7.13 | -0.55 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.35 | -20.65 | 28 | 21.4 | -13.45 | -3.38 | -15.90 | 19 |
| 26 | Parabolic SAR · 1h | trend | 76.95 | -23.05 | 294 | 29.3 | -24.49 | -4.02 | -32.94 | 192 |
| 27 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.42 | -18.78 | 675 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.24 | -4.05 | -23.53 | 213 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.18 | -3.93 | -24.16 | 130 |
| 30 | Volume breakout · 1h | breakout | 73.31 | -26.69 | 256 | 35.5 | -14.74 | -5.84 | -18.22 | 70 |
| 31 | Keltner breakout · 1h | breakout | 72.38 | -27.62 | 190 | 25.3 | -22.48 | -4.58 | -29.36 | 155 |
| 32 | Connors RSI(2) · 1h | reversion | 70.98 | -29.02 | 296 | 39.2 | -14.20 | -6.95 | -14.24 | 72 |
| 33 | ADX DI cross · 1h | trend | 70.88 | -29.12 | 353 | 20.7 | -35.31 | -5.56 | -41.15 | 312 |
| 34 | Donchian 55/20 · 1h | breakout | 70.38 | -29.62 | 124 | 12.9 | -27.55 | -6.86 | -31.68 | 91 |
| 35 | Ichimoku · 1h | trend | 70.07 | -29.93 | 145 | 14.5 | -19.12 | -4.83 | -23.10 | 88 |
| 36 | Daily: Momentum burst | daily | 68.40 | -31.60 | 41 | 14.6 | -32.51 | -4.11 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 68.19 | -31.82 | 271 | 25.5 | -26.87 | -5.06 | -35.19 | 202 |
| 38 | MACD zero-line · 1h | trend | 67.81 | -32.19 | 253 | 23.3 | -21.05 | -3.86 | -29.06 | 185 |
| 39 | Supertrend · 1h | trend | 67.15 | -32.85 | 280 | 22.1 | -31.24 | -4.89 | -37.46 | 213 |
| 40 | RSI momentum · 1h | momentum | 66.06 | -33.94 | 258 | 17.1 | -34.34 | -6.03 | -41.62 | 186 |
| 41 | Donchian 20/10 · 1h | breakout | 65.41 | -34.59 | 244 | 19.7 | -30.65 | -5.33 | -36.57 | 186 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -40.00 | -1.46 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 63.53 | -36.47 | 175 | 10.3 | -25.98 | -5.94 | -31.57 | 113 |
| 44 | Stochastic reversion · 1h | reversion | 62.30 | -37.70 | 600 | 38.3 | -34.69 | -3.40 | -40.60 | 438 |
| 45 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.06 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 61.33 | -38.67 | 753 | 25.6 | -37.03 | -5.39 | -43.20 | 619 |
| 47 | Hold BTC | benchmark | 60.66 | -39.34 | 7 | 14.3 | -42.01 | -4.63 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 59.91 | -40.09 | 231 | 14.7 | -31.94 | -6.59 | -37.55 | 161 |
| 49 | ROC + volume · 1h | momentum | 59.89 | -40.11 | 603 | 28.0 | -34.39 | -5.27 | -42.07 | 327 |
| 50 | OBV trend · 1h | momentum | 57.90 | -42.10 | 449 | 19.2 | -42.19 | -8.23 | -46.66 | 214 |
| 51 | EMA 9/21 cross · 1h | trend | 57.53 | -42.47 | 391 | 13.8 | -31.96 | -5.59 | -38.92 | 285 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.36 | -8.07 | -61.08 | 650 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.15 | -8.08 | -57.24 | 587 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -35.33 | -98.95 | 5460 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.93 | -24.68 | -83.46 | 1355 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.19 | -36.36 | -92.38 | 2278 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.05 | -24.31 | -89.75 | 1825 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.61 | -27.99 | -89.29 | 2156 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.93 | -21.88 | -83.52 | 1785 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.41 | -38.63 | -97.51 | 3308 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.75 | -40.20 | -95.83 | 3251 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.94 | -30.84 | -91.96 | 2161 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.16 | -27.22 | -78.37 | 1530 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -47.84 | -99.71 | 6118 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.90 | -6.82 | -54.78 | 496 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.41 | -28.45 | -91.77 | 2439 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.40 | -33.02 | -93.40 | 3015 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.76 | -57.60 | -99.77 | 5840 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.07 | -36.18 | -92.19 | 2114 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.97 | -21.29 | -52.22 | 655 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.46 | -25.07 | -83.69 | 1880 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.52 | -9.02 | -60.09 | 1140 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.47 | -45.01 | -96.47 | 3122 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.92 | -3.54 | -39.89 | 253 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.29 | -5.03 | -48.15 | 481 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.11 | -49.45 | -99.11 | 4996 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.70 | -20.55 | -69.73 | 1234 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.05 | -37.26 | -94.17 | 2674 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.82 | -3.88 | -41.29 | 420 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.70 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.31 | -29.51 | -82.61 | 1589 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -54.40 | -99.73 | 6289 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.19 | -27.38 | -92.32 | 2474 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.04 | -21.43 | -86.34 | 1950 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.69 | -26.55 | -90.87 | 2074 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.30 | -45.11 | -98.30 | 3976 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.42 | -41.29 | -90.64 | 2251 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.39 | -29.33 | -68.61 | 822 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.45 | -16.27 | -65.72 | 1106 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.34 | -16.14 | -86.60 | 1775 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.19 | -43.25 | -98.19 | 4333 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -95.11 | -99.91 | 7974 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.76 | -4.17 | -43.02 | 199 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.98 | -5.07 | -44.98 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-19T16:00 | Connors RSI(2) · 1h | sell | ETH-USD | 17.70 | -0.06 | exit signal |
| 2026-12-19T16:00 | MACD zero-line · 1h | sell | BTC-USD | 3.85 | 0.10 | exit signal |
| 2026-12-19T15:00 | Connors RSI(2) · 1h | buy | ETH-USD | 17.76 | — | entry signal |
| 2026-12-19T15:00 | Parabolic SAR · 1h | buy | SOL-USD | 10.99 | — | entry signal |
| 2026-12-19T14:00 | Heikin-Ashi · 1h | sell | XRP-USD | 5.07 | -0.05 | exit signal |
| 2026-12-19T14:00 | Parabolic SAR · 1h | sell | XRP-USD | 9.65 | 0.38 | exit signal |
| 2026-12-19T13:00 | Heikin-Ashi · 1h | buy | XRP-USD | 3.39 | — | rebalance up |
| 2026-12-19T13:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 4.30 | 0.23 | exit signal |
| 2026-12-19T13:00 | Parabolic SAR · 1h | sell | ETH-USD | 11.29 | 0.70 | exit signal |
| 2026-12-19T11:00 | Heikin-Ashi · 1h | sell | SOL-USD | 4.35 | -0.04 | exit signal |
| 2026-12-19T10:01 | Heikin-Ashi · 1h | buy | XRP-USD | 1.73 | — | entry |
| 2026-12-19T10:01 | Heikin-Ashi · 1h | buy | SOL-USD | 4.39 | — | entry |
| 2026-12-19T10:01 | Heikin-Ashi · 1h | sell | ETH-USD | 1.87 | 0.07 | exit signal |
| 2026-12-19T10:01 | Heikin-Ashi · 1h | sell | BTC-USD | 3.84 | 0.00 | exit signal |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-21 16:55:05.000133+00:00 -> 2026-12-19 17:05:05.000133+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
