# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T20:10:05.000151+00:00 · 102010 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.76 (-25.24%)

Closed trades 352, win rate 39.5%, fees £8.82, max drawdown -26.28%.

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

Today: 43353 decisions in 3597 calls, $0.5342 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T20:10 | 7 / 14 / 9 | cash |  |
| Breezy | 2026-12-17T20:10 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-17T20:10 | 8 / 19 / 3 | COIN 67% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| VWAP reversion | BITX | 1.88 | +2.86% | 5 |
| Three white soldiers | BITX | 1.85 | +6.06% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.93 | 15.93 | 0 | — | 6.00 | 2.02 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.48 | 13.48 | 51 | 41.2 | 8.82 | 1.87 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.59 | 5.59 | 36 | 52.8 | 0.22 | 0.23 | -20.87 | 26 |
| 4 | Gap and go | momentum | 104.52 | 4.52 | 296 | 35.1 | 13.98 | 3.93 | -4.07 | 223 |
| 5 | Three white soldiers · 1h | momentum | 103.88 | 3.88 | 35 | 25.7 | 8.22 | 2.18 | -4.14 | 22 |
| 6 | Copy: Insider buying | copy | 101.59 | 1.59 | 86 | 45.3 | 2.99 | 0.63 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.27 | 0.27 | 0 | — | 1.32 | 0.40 | -11.91 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Daily: SMA 20/50 cross · AAPL | daily | 99.65 | -0.35 | 0 | — | -4.52 | -1.01 | -10.18 | 0 |
| 11 | Hold SPY | benchmark | 96.78 | -3.22 | 0 | — | -6.48 | -1.43 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.14 | -3.86 | 366 | 34.4 | -7.71 | -1.21 | -12.88 | 246 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.93 | -6.07 | 57 | 24.6 | -12.00 | -1.57 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 93.29 | -6.71 | 225 | 32.4 | -3.20 | -1.71 | -7.39 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.78 | -7.22 | 0 | — | -8.60 | -1.61 | -14.21 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.35 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.25 | -13.75 | 619 | 35.2 | -3.97 | -1.10 | -10.11 | 497 |
| 20 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -8.83 | -5.95 | -9.98 | 23 |
| 21 | Squeeze breakout · 1h | breakout | 83.66 | -16.34 | 101 | 19.8 | -8.99 | -2.59 | -13.46 | 63 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -7.54 | -2.14 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 78.12 | -21.88 | 27 | 22.2 | -14.77 | -3.86 | -15.75 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.30 | -22.70 | 3 | 0.0 | -9.90 | -0.90 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 76.15 | -23.85 | 288 | 28.8 | -24.22 | -3.84 | -33.80 | 199 |
| 27 | Opening range 15m | breakout | 75.67 | -24.33 | 811 | 32.7 | -14.56 | -3.85 | -18.79 | 653 |
| 28 | Agent | meta | 74.76 | -25.24 | 352 | 39.5 | -20.20 | -4.31 | -23.53 | 219 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 74.23 | -25.77 | 240 | 34.2 | -16.07 | -6.79 | -18.08 | 64 |
| 31 | Connors RSI(2) · 1h | reversion | 71.86 | -28.14 | 294 | 39.5 | -13.01 | -6.71 | -13.01 | 69 |
| 32 | Keltner breakout · 1h | breakout | 71.46 | -28.54 | 183 | 24.6 | -25.03 | -5.25 | -29.44 | 151 |
| 33 | ADX DI cross · 1h | trend | 69.34 | -30.66 | 345 | 20.3 | -37.05 | -5.95 | -41.82 | 305 |
| 34 | Donchian 55/20 · 1h | breakout | 69.20 | -30.80 | 121 | 13.2 | -29.98 | -7.58 | -32.31 | 87 |
| 35 | Ichimoku · 1h | trend | 68.33 | -31.66 | 145 | 14.5 | -25.15 | -6.76 | -26.13 | 93 |
| 36 | Max aggression: 1-day momentum | meta | 67.07 | -32.93 | 45 | 28.9 | -41.28 | -1.62 | -57.01 | 34 |
| 37 | Bollinger breakout · 1h | breakout | 66.76 | -33.24 | 266 | 24.8 | -28.85 | -5.61 | -35.19 | 197 |
| 38 | MACD zero-line · 1h | trend | 66.63 | -33.37 | 246 | 21.5 | -24.06 | -4.48 | -30.20 | 187 |
| 39 | Daily: Momentum burst | daily | 66.39 | -33.61 | 41 | 14.6 | -34.47 | -4.51 | -38.38 | 31 |
| 40 | Supertrend · 1h | trend | 66.03 | -33.97 | 275 | 21.5 | -31.96 | -5.03 | -38.09 | 212 |
| 41 | RSI momentum · 1h | momentum | 64.91 | -35.09 | 252 | 16.7 | -36.89 | -6.62 | -41.62 | 188 |
| 42 | Donchian 20/10 · 1h | breakout | 64.60 | -35.40 | 237 | 19.4 | -30.20 | -5.20 | -36.38 | 179 |
| 43 | Max aggression: 5-day momentum | meta | 64.14 | -35.86 | 36 | 33.3 | -56.26 | -2.19 | -67.77 | 23 |
| 44 | EMA 20/50 cross · 1h | trend | 62.31 | -37.69 | 172 | 9.9 | -30.42 | -6.93 | -33.87 | 117 |
| 45 | Stochastic reversion · 1h | reversion | 62.02 | -37.98 | 595 | 37.8 | -35.42 | -3.49 | -41.54 | 443 |
| 46 | Heikin-Ashi · 1h | trend | 60.36 | -39.64 | 736 | 24.6 | -39.51 | -5.93 | -44.44 | 613 |
| 47 | Hold BTC | benchmark | 58.87 | -41.13 | 7 | 14.3 | -44.06 | -4.85 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 58.78 | -41.22 | 226 | 13.7 | -35.91 | -7.54 | -38.80 | 157 |
| 49 | ROC + volume · 1h | momentum | 58.48 | -41.52 | 586 | 27.1 | -38.48 | -6.50 | -42.15 | 323 |
| 50 | OBV trend · 1h | momentum | 57.03 | -42.97 | 439 | 18.9 | -44.93 | -8.90 | -47.31 | 215 |
| 51 | EMA 9/21 cross · 1h | trend | 56.47 | -43.53 | 384 | 13.5 | -35.37 | -6.31 | -40.50 | 286 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.40 | -8.36 | -61.45 | 656 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.94 | -8.22 | -58.10 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.02 | -35.13 | -99.07 | 5410 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.59 | -24.68 | -83.87 | 1348 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.58 | -37.23 | -92.84 | 2244 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.33 | -24.11 | -89.95 | 1805 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.16 | -28.79 | -89.57 | 2134 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.64 | -22.62 | -84.32 | 1731 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.55 | -39.33 | -97.65 | 3281 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.76 | -39.05 | -95.87 | 3166 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.22 | -31.34 | -92.29 | 2126 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.63 | -27.71 | -79.34 | 1487 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -50.47 | -99.73 | 6118 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -50.90 | -7.28 | -55.38 | 502 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.70 | -28.02 | -92.15 | 2403 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.14 | -32.38 | -93.14 | 2926 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.93 | -99.77 | 5786 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.12 | -35.88 | -92.15 | 2098 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.73 | -20.90 | -52.04 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.85 | -23.67 | -83.07 | 1804 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.44 | -9.73 | -61.98 | 1142 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.60 | -46.51 | -96.60 | 3058 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.89 | -3.88 | -39.91 | 215 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.66 | -5.52 | -48.15 | 491 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.84 | -99.15 | 4971 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.71 | -20.54 | -70.12 | 1221 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.21 | -37.29 | -94.21 | 2638 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.05 | -3.89 | -41.98 | 435 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.98 | -3.73 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.31 | -28.75 | -82.50 | 1554 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -56.67 | -99.75 | 6255 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.51 | -28.09 | -92.64 | 2485 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.56 | -22.05 | -86.75 | 1953 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.37 | -28.03 | -91.61 | 2071 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -46.31 | -98.34 | 3951 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.38 | -39.40 | -90.59 | 2217 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.65 | -28.07 | -67.65 | 793 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.34 | -16.25 | -66.50 | 1080 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.37 | -16.33 | -86.73 | 1796 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -44.09 | -98.25 | 4307 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -99.82 | -99.91 | 7898 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.88 | -4.28 | -42.06 | 197 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.88 | -4.84 | -45.01 | 275 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T19:30 | Agent (rotation) | buy | NVDA | 4.89 | — | rebalance up |
| 2026-12-17T19:30 | Agent (rotation) | sell | TQQQ | 4.01 | 0.15 | selected signal exited |
| 2026-12-17T19:30 | Agent (rotation) | sell | QQQ | 3.91 | 0.04 | selected signal exited |
| 2026-12-17T19:30 | Agent (rotation) | sell | MSFT | 1.98 | -0.01 | selected signal exited |
| 2026-12-17T19:30 | Agent (rotation) | sell | COIN | 2.24 | 0.03 | selected signal exited |
| 2026-12-17T19:30 | OBV trend · 1h | buy | AMZN | 3.73 | — | entry signal |
| 2026-12-17T19:30 | OBV trend · 1h | sell | DOGE-USD | 3.19 | 0.08 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | buy | TQQQ | 2.75 | — | entry signal |
| 2026-12-17T19:30 | Triple EMA stack · 1h | buy | SOXL | 4.89 | — | entry |
| 2026-12-17T19:30 | Triple EMA stack · 1h | buy | QQQ | 4.89 | — | entry |
| 2026-12-17T19:30 | Triple EMA stack · 1h | buy | LABU | 4.89 | — | entry signal |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | SOL-USD | 3.43 | 0.04 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | PLTR | 3.45 | 0.18 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | META | 3.43 | 0.15 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | DOGE-USD | 3.55 | 0.11 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | AMD | 3.55 | 0.29 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | buy | TSLA | 4.44 | — | entry |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | buy | TQQQ | 4.44 | — | entry |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | buy | LABU | 4.44 | — | entry signal |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | buy | AMZN | 4.44 | — | entry signal |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | XRP-USD | 3.36 | 0.08 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | SOL-USD | 3.28 | 0.05 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | PLTR | 3.31 | 0.16 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | META | 3.29 | 0.31 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | BTC-USD | 3.23 | 0.03 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | AMD | 3.40 | 0.28 | rebalance down |
| 2026-12-17T19:30 | Gap and go | buy | TECL | 9.70 | — | rebalance up |
| 2026-12-17T19:30 | Gap and go | buy | SOXL | 9.60 | — | rebalance up |
| 2026-12-17T19:30 | Gap and go | buy | PLTR | 10.35 | — | rebalance up |
| 2026-12-17T19:30 | Gap and go | buy | NVDA | 7.86 | — | rebalance up |
| 2026-12-17T19:30 | Gap and go | buy | GOOGL | 9.91 | — | rebalance up |
| 2026-12-17T19:30 | Gap and go | buy | AMD | 9.83 | — | rebalance up |
| 2026-12-17T19:30 | Gap and go | sell | TQQQ | 7.52 | 0.28 | stop-loss |
| 2026-12-17T19:30 | Gap and go | sell | QQQ | 7.34 | 0.08 | stop-loss |
| 2026-12-17T19:30 | Gap and go | sell | MSFT | 6.47 | -0.04 | stop-loss |
| 2026-12-17T19:30 | Gap and go | sell | COIN | 7.37 | 0.11 | stop-loss |
| 2026-12-17T19:20 | Opening range 15m | buy | BITX | 3.60 | — | entry |
| 2026-12-17T19:20 | Opening range 15m | sell | TSLA | 4.07 | -0.06 | stop-loss |
| 2026-12-17T19:10 | Agent (rotation) | sell | LABU | 1.84 | -0.01 | selected signal exited |
| 2026-12-17T19:10 | Gap and go | sell | LABU | 6.02 | -0.03 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 20:10:05.000151+00:00 -> 2026-12-17 20:20:05.000151+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
