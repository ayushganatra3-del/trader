# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T18:40:05.000146+00:00 · 101921 ticks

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

Today: 35325 decisions in 3330 calls, $0.4406 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T18:40 | 0 / 17 / 13 | cash |  |
| Breezy | 2026-12-17T18:40 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-17T18:40 | 6 / 22 / 2 | COIN 57% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.92 | 15.92 | 0 | — | 6.46 | 2.02 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.14 | 13.14 | 51 | 41.2 | 10.59 | 2.19 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.28 | 5.28 | 36 | 52.8 | -1.52 | -0.01 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.22 | 4.22 | 287 | 33.8 | 13.99 | 3.98 | -4.07 | 229 |
| 5 | Three white soldiers · 1h | momentum | 103.68 | 3.68 | 35 | 25.7 | 8.01 | 2.17 | -4.14 | 22 |
| 6 | Copy: Insider buying | copy | 100.89 | 0.89 | 86 | 45.3 | 2.31 | 0.54 | -13.58 | 68 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Daily: SMA 20/50 cross · AAPL | daily | 99.85 | -0.15 | 0 | — | -3.57 | -0.95 | -10.18 | 0 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 98.94 | -1.06 | 0 | — | -0.05 | 0.14 | -11.91 | 1 |
| 11 | Hold SPY | benchmark | 96.67 | -3.33 | 0 | — | -5.95 | -1.33 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 95.88 | -4.12 | 357 | 33.3 | 0.34 | 0.20 | -9.58 | 229 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -1.83 | -1.81 | -3.80 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.65 | -6.35 | 57 | 24.6 | -12.29 | -1.63 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 93.13 | -6.87 | 225 | 32.4 | -3.23 | -1.76 | -7.39 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.85 | -7.15 | 0 | — | -8.47 | -1.58 | -14.21 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.35 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -5.38 | -1.75 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.11 | -13.88 | 619 | 35.2 | -4.03 | -1.12 | -10.11 | 504 |
| 20 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -9.41 | -6.19 | -10.56 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 83.70 | -16.30 | 101 | 19.8 | -11.07 | -3.28 | -15.45 | 63 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.04 | -0.83 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -7.68 | -2.18 | -11.73 | 89 |
| 24 | Daily: Bullish score | daily | 78.14 | -21.86 | 27 | 22.2 | -13.79 | -3.61 | -15.75 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.16 | -22.84 | 3 | 0.0 | -8.35 | -0.76 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 76.14 | -23.86 | 288 | 28.8 | -24.15 | -3.87 | -33.70 | 200 |
| 27 | Opening range 15m | breakout | 75.68 | -24.32 | 810 | 32.7 | -14.50 | -3.83 | -18.79 | 661 |
| 28 | Agent | meta | 74.76 | -25.24 | 352 | 39.5 | -19.79 | -4.20 | -23.45 | 216 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 74.13 | -25.87 | 240 | 34.2 | -16.20 | -6.91 | -18.08 | 64 |
| 31 | Connors RSI(2) · 1h | reversion | 71.86 | -28.14 | 294 | 39.5 | -13.61 | -6.87 | -13.61 | 69 |
| 32 | Keltner breakout · 1h | breakout | 71.37 | -28.63 | 183 | 24.6 | -25.00 | -5.25 | -29.36 | 151 |
| 33 | ADX DI cross · 1h | trend | 69.34 | -30.66 | 345 | 20.3 | -37.56 | -6.02 | -41.96 | 305 |
| 34 | Donchian 55/20 · 1h | breakout | 69.17 | -30.83 | 121 | 13.2 | -30.12 | -7.62 | -32.39 | 88 |
| 35 | Ichimoku · 1h | trend | 68.28 | -31.73 | 145 | 14.5 | -25.25 | -6.81 | -26.13 | 93 |
| 36 | Max aggression: 1-day momentum | meta | 66.85 | -33.15 | 45 | 28.9 | -46.90 | -2.03 | -61.17 | 35 |
| 37 | Bollinger breakout · 1h | breakout | 66.73 | -33.27 | 266 | 24.8 | -29.20 | -5.72 | -35.41 | 198 |
| 38 | MACD zero-line · 1h | trend | 66.56 | -33.44 | 246 | 21.5 | -24.44 | -4.59 | -30.17 | 185 |
| 39 | Daily: Momentum burst | daily | 66.21 | -33.79 | 41 | 14.6 | -33.54 | -4.35 | -38.38 | 31 |
| 40 | Supertrend · 1h | trend | 66.03 | -33.97 | 275 | 21.5 | -31.14 | -4.92 | -37.59 | 212 |
| 41 | RSI momentum · 1h | momentum | 64.85 | -35.15 | 252 | 16.7 | -32.65 | -6.26 | -37.67 | 186 |
| 42 | Donchian 20/10 · 1h | breakout | 64.55 | -35.45 | 237 | 19.4 | -30.42 | -5.26 | -36.52 | 180 |
| 43 | Max aggression: 5-day momentum | meta | 63.93 | -36.07 | 36 | 33.3 | -57.89 | -2.34 | -70.02 | 24 |
| 44 | EMA 20/50 cross · 1h | trend | 62.26 | -37.74 | 172 | 9.9 | -29.22 | -6.57 | -33.41 | 114 |
| 45 | Stochastic reversion · 1h | reversion | 62.10 | -37.90 | 595 | 37.8 | -35.67 | -3.51 | -41.83 | 446 |
| 46 | Heikin-Ashi · 1h | trend | 60.30 | -39.70 | 736 | 24.6 | -39.68 | -5.95 | -44.63 | 613 |
| 47 | Hold BTC | benchmark | 59.26 | -40.74 | 7 | 14.3 | -43.43 | -4.77 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 58.69 | -41.31 | 226 | 13.7 | -35.40 | -7.37 | -38.43 | 157 |
| 49 | ROC + volume · 1h | momentum | 58.46 | -41.54 | 586 | 27.1 | -38.14 | -5.93 | -43.21 | 325 |
| 50 | OBV trend · 1h | momentum | 57.00 | -43.00 | 439 | 18.9 | -44.80 | -8.64 | -47.35 | 217 |
| 51 | EMA 9/21 cross · 1h | trend | 56.45 | -43.55 | 384 | 13.5 | -36.57 | -6.25 | -41.52 | 286 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.95 | -8.04 | -60.49 | 657 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.88 | -8.24 | -58.04 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -35.11 | -99.07 | 5421 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.65 | -24.80 | -83.93 | 1349 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.62 | -36.47 | -92.95 | 2255 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.26 | -23.92 | -89.92 | 1809 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.15 | -28.56 | -89.59 | 2126 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.58 | -22.61 | -84.28 | 1725 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.55 | -39.02 | -97.66 | 3277 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.86 | -39.18 | -95.96 | 3173 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.22 | -31.09 | -92.33 | 2135 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.54 | -27.46 | -79.34 | 1486 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -50.22 | -99.73 | 6105 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -49.57 | -6.89 | -54.15 | 509 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.63 | -28.08 | -92.10 | 2400 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.04 | -32.45 | -93.06 | 2908 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.47 | -99.77 | 5782 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.12 | -35.88 | -92.15 | 2098 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.86 | -20.87 | -52.17 | 646 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.44 | -23.25 | -82.73 | 1814 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.44 | -9.66 | -62.08 | 1146 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.59 | -46.04 | -96.62 | 3059 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.34 | -4.43 | -43.19 | 225 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.88 | -5.49 | -48.15 | 492 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.59 | -99.15 | 4954 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.67 | -20.52 | -70.10 | 1217 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.15 | -37.24 | -94.18 | 2631 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.00 | -3.87 | -42.12 | 434 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.05 | -3.57 | -45.17 | 267 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.32 | -28.78 | -82.51 | 1570 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.40 | -99.74 | 6237 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.52 | -28.13 | -92.64 | 2484 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.46 | -21.95 | -86.66 | 1945 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.37 | -28.01 | -91.62 | 2066 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -46.03 | -98.34 | 3941 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.31 | -38.74 | -90.59 | 2196 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.52 | -27.71 | -67.52 | 796 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.36 | -16.28 | -66.50 | 1078 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.34 | -16.30 | -86.69 | 1803 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -43.94 | -98.24 | 4298 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -96.72 | -99.92 | 7896 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.92 | -4.28 | -42.06 | 199 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.53 | -4.30 | -45.16 | 275 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T18:30 | Stochastic reversion · 1h | sell | AAPL | 15.45 | 0.07 | exit signal |
| 2026-12-17T18:30 | Ichimoku · 1h | buy | GOOGL | 6.83 | — | entry signal |
| 2026-12-17T18:30 | Ichimoku · 1h | buy | AMZN | 4.44 | — | rebalance up |
| 2026-12-17T18:30 | Ichimoku · 1h | sell | TQQQ | 5.68 | 0.06 | rebalance down |
| 2026-12-17T18:30 | Ichimoku · 1h | sell | QQQ | 5.59 | 0.01 | rebalance down |
| 2026-12-17T18:30 | EMA 20/50 cross · 1h | buy | QQQ | 3.47 | — | entry signal |
| 2026-12-17T18:30 | EMA 20/50 cross · 1h | sell | DOGE-USD | 3.47 | 0.09 | rebalance down |
| 2026-12-17T18:25 | Agent (rotation) | sell | AMZN | 2.23 | 0.02 | selected signal exited |
| 2026-12-17T18:25 | Gap and go | buy | PLTR | 6.95 | — | entry |
| 2026-12-17T18:25 | Gap and go | sell | AMZN | 7.33 | 0.07 | stop-loss |
| 2026-12-17T18:15 | Agent (rotation) | buy | MSFT | 2.00 | — | entry |
| 2026-12-17T18:15 | Agent (rotation) | sell | BITX | 2.00 | 0.02 | selected signal exited |
| 2026-12-17T18:15 | Gap and go | buy | MSFT | 6.51 | — | entry |
| 2026-12-17T18:15 | Gap and go | sell | BITX | 6.56 | 0.07 | target is flat |
| 2026-12-17T18:08 | Copy: Insider buying | buy | RBCAA | 10.78 | — | entry |
| 2026-12-17T18:07 | Agent (rotation) | sell | CBIO | 4.91 | 0.51 | selected signal exited |
| 2026-12-17T18:07 | Copy: Insider buying | sell | CBIO | 10.78 | 1.13 | target is flat |
| 2026-12-17T17:50 | Ichimoku · 1h | buy | AMZN | 3.46 | — | rebalance up |
| 2026-12-17T17:50 | Ichimoku · 1h | sell | SOXL | 3.46 | 0.03 | rebalance down |
| 2026-12-17T17:45 | Agent (rotation) | buy | BITX | 1.98 | — | following VWAP reversion, MFI reversion |
| 2026-12-17T17:45 | Agent (rotation) | sell | MSFT | 1.86 | 0.01 | selected signal exited |
| 2026-12-17T17:45 | Gap and go | buy | NVDA | 2.34 | — | entry |
| 2026-12-17T17:45 | Gap and go | buy | BITX | 6.48 | — | entry |
| 2026-12-17T17:45 | Gap and go | sell | MSFT | 7.94 | 0.05 | target is flat |
| 2026-12-17T17:30 | Stochastic reversion · 1h | buy | SQQQ | 15.56 | — | entry signal |
| 2026-12-17T17:30 | Ichimoku · 1h | buy | AMZN | 3.51 | — | entry signal |
| 2026-12-17T17:30 | Ichimoku · 1h | sell | META | 3.51 | 0.03 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | UPRO | 1.84 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | TQQQ | 3.90 | — | entry |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | TECL | 3.90 | — | entry |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | SPY | 3.90 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | QQQ | 3.90 | — | entry |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | NVDA | 3.90 | — | entry |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | GOOGL | 3.90 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | buy | AMZN | 3.90 | — | entry signal |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | XRP-USD | 4.32 | 0.08 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | SOL-USD | 4.33 | 0.08 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | PLTR | 4.26 | 0.17 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | ETH-USD | 4.43 | 0.14 | rebalance down |
| 2026-12-17T17:30 | MACD zero-line · 1h | sell | DOGE-USD | 3.64 | 0.18 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 18:40:05.000146+00:00 -> 2026-12-17 18:50:05.000146+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
