# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T07:10:05.000123+00:00 · 101237 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.97 (-25.03%)

Closed trades 348, win rate 39.1%, fees £8.76, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-17 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-16)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 23.77 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 6.8, PLTR 6.2, META 6.0, AMD 2.4, LABU 1.3, TQQQ 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 6390 decisions in 1278 calls, $0.0890 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T07:10 | 2 / 3 / 0 | DOGE-USD 16% |  |
| Breezy | 2026-12-17T07:10 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-17T07:10 | 3 / 2 / 0 | SOL-USD 61% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| MFI reversion | BITX | 2.00 | +9.64% | 8 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.69 | 14.69 | 0 | — | 4.84 | 1.66 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 11.26 | 2.16 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 102.44 | 2.44 | 36 | 52.8 | -2.94 | -0.23 | -20.83 | 25 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 10.89 | 3.30 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.16 | -0.84 | 0 | — | -5.46 | -1.24 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.06 | -1.94 | 0 | — | -1.44 | -0.14 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 95.55 | -4.45 | 85 | 44.7 | -2.64 | -0.24 | -13.58 | 67 |
| 10 | Three white soldiers · 1h | momentum | 95.49 | -4.51 | 35 | 25.7 | -0.41 | -0.27 | -4.14 | 22 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.77 | -2.60 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.88 | -6.12 | 0 | — | -9.89 | -2.39 | -11.08 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 90.87 | -9.13 | 223 | 31.8 | -6.55 | -5.04 | -7.86 | 45 |
| 14 | Agent (rotation) | meta | 90.41 | -9.59 | 349 | 32.1 | -12.68 | -2.54 | -12.98 | 212 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.00 | -10.00 | 0 | — | -11.36 | -2.27 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.52 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.29 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.13 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.07 | -14.93 | 619 | 35.2 | -5.36 | -1.55 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 84.85 | -15.14 | 135 | 22.2 | -10.40 | -7.72 | -10.55 | 23 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.21 | -1.21 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 80.59 | -19.41 | 101 | 19.8 | -15.21 | -4.85 | -16.19 | 65 |
| 23 | Daily: Bullish score | daily | 79.29 | -20.71 | 27 | 22.2 | -14.97 | -3.77 | -15.43 | 18 |
| 24 | Agent (aggressive) | meta | 79.26 | -20.74 | 160 | 40.6 | -5.52 | -1.50 | -11.73 | 92 |
| 25 | Agent | meta | 74.97 | -25.03 | 348 | 39.1 | -19.37 | -4.06 | -23.45 | 214 |
| 26 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.77 | -24.36 | 136 |
| 27 | Opening range 15m | breakout | 74.28 | -25.72 | 808 | 32.8 | -16.15 | -4.42 | -18.79 | 639 |
| 28 | Copy: Cathie Wood (ARKK) | copy | 73.54 | -26.46 | 3 | 0.0 | -15.71 | -1.67 | -27.46 | 1 |
| 29 | Connors RSI(2) · 1h | reversion | 73.06 | -26.94 | 293 | 39.6 | -12.63 | -6.36 | -13.91 | 70 |
| 30 | Volume breakout · 1h | breakout | 71.98 | -28.02 | 239 | 33.9 | -19.33 | -8.40 | -19.42 | 52 |
| 31 | Parabolic SAR · 1h | trend | 69.70 | -30.30 | 288 | 28.8 | -30.46 | -6.40 | -33.64 | 194 |
| 32 | Keltner breakout · 1h | breakout | 68.27 | -31.73 | 182 | 24.7 | -31.47 | -7.08 | -32.57 | 135 |
| 33 | Donchian 55/20 · 1h | breakout | 68.04 | -31.96 | 120 | 13.3 | -32.00 | -8.27 | -32.84 | 79 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.34 | -7.07 | -27.43 | 92 |
| 35 | ADX DI cross · 1h | trend | 65.21 | -34.79 | 345 | 20.3 | -41.26 | -7.16 | -42.98 | 290 |
| 36 | Daily: Momentum burst | daily | 64.75 | -35.25 | 40 | 15.0 | -37.01 | -4.97 | -37.69 | 31 |
| 37 | Max aggression: 1-day momentum | meta | 62.32 | -37.68 | 45 | 28.9 | -56.82 | -3.31 | -61.17 | 35 |
| 38 | Supertrend · 1h | trend | 61.99 | -38.01 | 274 | 21.5 | -34.79 | -5.92 | -37.87 | 193 |
| 39 | Bollinger breakout · 1h | breakout | 61.28 | -38.72 | 266 | 24.8 | -36.00 | -8.76 | -37.53 | 192 |
| 40 | MACD zero-line · 1h | trend | 60.68 | -39.32 | 246 | 21.5 | -29.02 | -6.65 | -30.05 | 175 |
| 41 | Max aggression: 5-day momentum | meta | 59.60 | -40.40 | 36 | 33.3 | -66.76 | -3.51 | -70.70 | 24 |
| 42 | Stochastic reversion · 1h | reversion | 59.38 | -40.62 | 582 | 36.4 | -39.66 | -4.20 | -41.96 | 443 |
| 43 | RSI momentum · 1h | momentum | 59.13 | -40.87 | 252 | 16.7 | -39.36 | -7.81 | -40.03 | 183 |
| 44 | EMA 20/50 cross · 1h | trend | 59.01 | -40.99 | 172 | 9.9 | -37.88 | -8.82 | -38.16 | 113 |
| 45 | Donchian 20/10 · 1h | breakout | 59.00 | -41.00 | 237 | 19.4 | -37.09 | -7.18 | -38.87 | 179 |
| 46 | Hold BTC | benchmark | 57.98 | -42.02 | 7 | 14.3 | -45.29 | -5.11 | -51.56 | 1 |
| 47 | Triple EMA stack · 1h | trend | 55.54 | -44.46 | 226 | 13.7 | -40.45 | -8.20 | -40.66 | 148 |
| 48 | Heikin-Ashi · 1h | trend | 55.46 | -44.54 | 734 | 24.4 | -44.48 | -7.67 | -45.39 | 619 |
| 49 | OBV trend · 1h | momentum | 54.03 | -45.97 | 439 | 18.9 | -46.05 | -9.74 | -46.05 | 207 |
| 50 | ROC + volume · 1h | momentum | 53.70 | -46.30 | 582 | 26.6 | -42.94 | -7.78 | -44.43 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 53.15 | -46.85 | 383 | 13.3 | -41.47 | -8.23 | -42.63 | 282 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.60 | -9.77 | -61.85 | 669 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.68 | -9.18 | -57.04 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.08 | -36.63 | -99.11 | 5451 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.31 | -26.70 | -84.16 | 1377 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.70 | -36.15 | -93.02 | 2260 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.79 | -24.70 | -90.34 | 1821 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.29 | -28.42 | -89.75 | 2127 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.71 | -22.64 | -84.32 | 1713 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.65 | -38.80 | -97.76 | 3284 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.91 | -38.85 | -96.01 | 3180 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.08 | -30.55 | -92.10 | 2106 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.35 | -26.38 | -79.31 | 1464 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -49.94 | -99.75 | 6212 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.71 | -8.33 | -55.25 | 504 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.96 | -29.26 | -92.24 | 2378 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.00 | -31.53 | -93.00 | 2911 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -54.63 | -99.77 | 5819 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.19 | -35.19 | -92.31 | 2111 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.11 | -20.90 | -52.21 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.77 | -23.39 | -83.08 | 1791 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -62.15 | -11.93 | -63.02 | 1167 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.56 | -42.69 | -96.60 | 3017 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.76 | -3.96 | -36.50 | 220 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.17 | -6.86 | -48.15 | 494 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -49.91 | -99.20 | 5039 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.75 | -20.49 | -70.19 | 1205 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.07 | -35.35 | -94.21 | 2602 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.22 | -4.70 | -42.17 | 434 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.78 | -4.76 | -45.17 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.07 | -27.06 | -82.50 | 1536 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -55.10 | -99.76 | 6311 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.91 | -28.56 | -93.02 | 2510 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.91 | -22.07 | -87.07 | 2000 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.69 | -28.59 | -91.96 | 2116 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -44.90 | -98.39 | 3998 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.67 | -38.72 | -91.01 | 2211 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.60 | -27.12 | -66.69 | 781 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -65.49 | -17.79 | -66.82 | 1061 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.02 | -16.55 | -87.37 | 1871 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.30 | -43.00 | -98.32 | 4366 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -89.46 | -99.92 | 7860 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.48 | -5.35 | -42.25 | 200 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.12 | -5.17 | -45.78 | 285 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T07:00 | Keltner breakout · 1h | buy | XRP-USD | 17.08 | — | entry signal |
| 2026-12-17T07:00 | Keltner breakout · 1h | buy | DOGE-USD | 17.08 | — | entry signal |
| 2026-12-17T06:00 | MACD zero-line · 1h | buy | DOGE-USD | 4.50 | — | rebalance up |
| 2026-12-17T06:00 | MACD zero-line · 1h | sell | BTC-USD | 4.50 | -0.03 | rebalance down |
| 2026-12-17T04:00 | MACD zero-line · 1h | buy | DOGE-USD | 2.66 | — | entry signal |
| 2026-12-17T04:00 | MACD zero-line · 1h | buy | BTC-USD | 12.13 | — | entry signal |
| 2026-12-17T02:00 | Stochastic reversion · 1h | sell | XRP-USD | 3.15 | 0.03 | exit signal |
| 2026-12-17T02:00 | Stochastic reversion · 1h | sell | SOL-USD | 3.17 | 0.05 | exit signal |
| 2026-12-17T02:00 | Bollinger breakout · 1h | buy | DOGE-USD | 2.81 | — | entry signal |
| 2026-12-17T02:00 | Bollinger breakout · 1h | buy | BTC-USD | 12.26 | — | entry signal |
| 2026-12-17T01:00 | Stochastic reversion · 1h | sell | ETH-USD | 2.67 | 0.09 | exit signal |
| 2026-12-17T01:00 | Stochastic reversion · 1h | sell | BTC-USD | 2.84 | 0.08 | exit signal |
| 2026-12-16T23:00 | Stochastic reversion · 1h | sell | DOGE-USD | 2.81 | 0.05 | exit signal |
| 2026-12-16T23:00 | VWAP reversion · 1h | sell | XRP-USD | 18.47 | 0.14 | exit signal |
| 2026-12-16T23:00 | VWAP reversion · 1h | sell | DOGE-USD | 18.48 | 0.09 | exit signal |
| 2026-12-16T21:00 | VWAP reversion · 1h | sell | ETH-USD | 18.64 | 0.42 | exit signal |
| 2026-12-16T20:55 | Day trade: Stocks in Play ORB | sell | TECL | 22.78 | 0.32 | target is flat |
| 2026-12-16T20:55 | Day trade: Stocks in Play ORB | sell | SOXL | 23.16 | 0.70 | target is flat |
| 2026-12-16T20:55 | Day trade: Stocks in Play ORB | sell | BITX | 22.49 | -0.01 | target is flat |
| 2026-12-16T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | TQQQ | 88.23 | -0.20 | target is flat |
| 2026-12-16T20:55 | Agent (aggressive) | sell | SQQQ | 79.26 | -0.85 | selected signal exited |
| 2026-12-16T20:55 | Agent | sell | SQQQ | 29.80 | -0.35 | selected signal exited |
| 2026-12-16T20:55 | Opening range 30m | sell | UPRO | 12.28 | 0.23 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | TNA | 11.57 | 0.11 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | SPY | 12.15 | 0.07 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | MSFT | 12.16 | -0.02 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | LABU | 12.29 | 0.21 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | IWM | 12.12 | 0.03 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | GOOGL | 12.20 | 0.10 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | UPRO | 8.36 | 0.16 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | TNA | 10.58 | 0.04 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | SPY | 8.27 | 0.05 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | MSFT | 8.18 | -0.05 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | LABU | 8.28 | 0.16 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | IWM | 10.60 | 0.04 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | GOOGL | 8.32 | 0.07 | end-of-day flatten |
| 2026-12-16T20:35 | Opening range 30m | buy | MSFT | 10.21 | — | rebalance up |
| 2026-12-16T20:35 | Opening range 30m | sell | AAPL | 10.51 | -0.04 | stop-loss |
| 2026-12-16T20:35 | Opening range 15m | buy | TNA | 4.66 | — | rebalance up |
| 2026-12-16T20:35 | Opening range 15m | sell | AAPL | 8.18 | -0.05 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 07:10:05.000123+00:00 -> 2026-12-17 07:20:05.000123+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
