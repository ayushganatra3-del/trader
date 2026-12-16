# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T17:20:05.000133+00:00 · 100414 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.37 (-24.63%)

Closed trades 345, win rate 39.1%, fees £8.71, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| ETHU | 30.16 | -0.04 |
| SQQQ | 15.09 | -0.00 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-16 | FLG 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-15)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 32.04 · VIX 25.40 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.3, META 5.4, PLTR 4.6, LABU 0.5, ETHU 0.5, MSTR 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 28038 decisions in 3090 calls, $0.3573 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T17:20 | 1 / 16 / 13 | cash |  |
| Breezy | 2026-12-16T17:20 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-16T17:20 | 3 / 24 / 3 | MSTR 75% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| CCI reversion | SQQQ | 2.44 | +9.20% | 12 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| RSI(14) reversion | ETHU | 1.93 | +7.47% | 7 |
| Z-score reversion | ETHU | 1.93 | +8.36% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.10 | 15.10 | 0 | — | 5.76 | 2.08 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 10.24 | 2.00 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 103.93 | 3.93 | 35 | 54.3 | 1.58 | 0.42 | -20.19 | 26 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 10.90 | 3.33 | -4.07 | 205 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 98.98 | -1.02 | 0 | — | -5.71 | -1.11 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.72 | -3.28 | 0 | — | -3.00 | -0.47 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.54 | -4.46 | 82 | 45.1 | -2.86 | -0.28 | -13.58 | 67 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.80 | -2.75 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.57 | -6.42 | 0 | — | -10.06 | -2.53 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.54 | -9.46 | 345 | 31.9 | -5.06 | -1.58 | -9.47 | 210 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 89.85 | -10.15 | 220 | 31.4 | -7.82 | -6.76 | -7.82 | 42 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.76 | -10.24 | 0 | — | -12.25 | -2.49 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.26 | -2.71 | -11.12 | 1 |
| 19 | Trend pullback · 1h | trend | 85.26 | -14.74 | 134 | 22.4 | -10.02 | -7.80 | -10.16 | 23 |
| 20 | Opening range 30m | breakout | 84.18 | -15.81 | 610 | 34.8 | -6.83 | -2.00 | -10.11 | 488 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.08 | -1.28 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.36 | -18.64 | 158 | 41.1 | -3.01 | -0.74 | -11.73 | 91 |
| 23 | Squeeze breakout · 1h | breakout | 79.93 | -20.07 | 101 | 19.8 | -14.66 | -5.26 | -14.85 | 59 |
| 24 | Daily: Bullish score | daily | 79.61 | -20.39 | 27 | 22.2 | -14.37 | -3.66 | -15.43 | 18 |
| 25 | Agent | meta | 75.37 | -24.63 | 345 | 39.1 | -19.05 | -4.01 | -23.45 | 217 |
| 26 | Opening range 15m | breakout | 73.90 | -26.10 | 798 | 32.5 | -17.08 | -4.70 | -18.78 | 640 |
| 27 | VWAP reversion · 1h | reversion | 73.20 | -26.80 | 235 | 39.6 | -23.57 | -4.24 | -24.36 | 137 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.63 | -27.37 | 3 | 0.0 | -17.50 | -2.03 | -27.46 | 1 |
| 30 | Volume breakout · 1h | breakout | 72.17 | -27.83 | 238 | 34.0 | -19.33 | -8.48 | -19.42 | 52 |
| 31 | Parabolic SAR · 1h | trend | 68.49 | -31.51 | 287 | 28.9 | -31.83 | -6.81 | -33.65 | 194 |
| 32 | Donchian 55/20 · 1h | breakout | 68.32 | -31.68 | 120 | 13.3 | -31.71 | -8.22 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.70 | -32.30 | 182 | 24.7 | -30.10 | -6.91 | -30.57 | 139 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.35 | -6.92 | -27.51 | 95 |
| 35 | Daily: Momentum burst | daily | 65.32 | -34.68 | 40 | 15.0 | -36.50 | -4.89 | -37.69 | 31 |
| 36 | ADX DI cross · 1h | trend | 64.81 | -35.19 | 345 | 20.3 | -42.45 | -7.56 | -43.20 | 285 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -59.22 | -3.56 | -61.17 | 35 |
| 38 | Supertrend · 1h | trend | 61.91 | -38.09 | 274 | 21.5 | -35.31 | -6.15 | -37.59 | 190 |
| 39 | Bollinger breakout · 1h | breakout | 61.08 | -38.92 | 266 | 24.8 | -36.26 | -9.00 | -37.39 | 187 |
| 40 | MACD zero-line · 1h | trend | 60.22 | -39.78 | 246 | 21.5 | -30.06 | -7.00 | -30.23 | 169 |
| 41 | Max aggression: 5-day momentum ⏸ | meta | 59.60 | -40.40 | 36 | 33.3 | -68.61 | -3.77 | -70.70 | 24 |
| 42 | RSI momentum · 1h | momentum | 59.51 | -40.49 | 251 | 16.7 | -39.59 | -8.01 | -39.87 | 177 |
| 43 | EMA 20/50 cross · 1h | trend | 59.03 | -40.97 | 172 | 9.9 | -39.53 | -7.95 | -39.75 | 111 |
| 44 | Donchian 20/10 · 1h | breakout | 58.56 | -41.44 | 237 | 19.4 | -37.59 | -7.43 | -38.71 | 173 |
| 45 | Stochastic reversion · 1h | reversion | 58.10 | -41.90 | 571 | 35.4 | -38.48 | -4.02 | -41.03 | 450 |
| 46 | Triple EMA stack · 1h | trend | 55.50 | -44.50 | 226 | 13.7 | -39.47 | -8.19 | -39.55 | 146 |
| 47 | Hold BTC | benchmark | 55.36 | -44.64 | 7 | 14.3 | -47.80 | -5.59 | -51.56 | 1 |
| 48 | Heikin-Ashi · 1h | trend | 55.20 | -44.80 | 734 | 24.4 | -45.66 | -8.06 | -45.82 | 603 |
| 49 | OBV trend · 1h | momentum | 54.47 | -45.53 | 438 | 18.9 | -45.73 | -9.53 | -46.02 | 204 |
| 50 | ROC + volume · 1h | momentum | 52.88 | -47.12 | 578 | 26.8 | -44.15 | -8.15 | -44.49 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 52.62 | -47.38 | 383 | 13.3 | -42.92 | -8.57 | -42.92 | 277 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.45 | -10.30 | -61.86 | 668 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.11 | -9.66 | -57.70 | 588 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.14 | -39.68 | -99.14 | 5441 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.51 | -30.13 | -84.51 | 1368 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.13 | -40.59 | -93.13 | 2249 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.58 | -27.07 | -90.64 | 1824 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.94 | -31.12 | -89.94 | 2121 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.49 | -24.81 | -84.50 | 1722 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.82 | -43.10 | -97.83 | 3305 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.17 | -42.85 | -96.17 | 3156 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.98 | -31.42 | -91.98 | 2047 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.80 | -29.64 | -79.80 | 1457 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -54.12 | -99.76 | 6253 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.56 | -8.62 | -54.89 | 489 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.52 | -32.16 | -92.57 | 2386 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.14 | -33.30 | -93.15 | 2919 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -58.89 | -99.79 | 5824 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.51 | -37.24 | -92.51 | 2113 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.11 | -21.43 | -52.42 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.18 | -24.43 | -83.33 | 1785 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -63.36 | -12.25 | -63.45 | 1144 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.70 | -47.09 | -96.70 | 2994 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.81 | -3.96 | -46.17 | 217 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.73 | -7.31 | -48.43 | 479 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -53.64 | -99.24 | 5067 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.65 | -21.50 | -70.73 | 1182 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.38 | -38.12 | -94.42 | 2597 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.77 | -4.98 | -42.57 | 434 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.58 | -5.23 | -45.64 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.80 | -29.68 | -82.99 | 1530 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.64 | -99.77 | 6364 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.04 | -29.38 | -93.10 | 2549 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.38 | -22.50 | -87.48 | 2039 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.13 | -29.83 | -92.19 | 2138 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.42 | -47.98 | -98.44 | 4025 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -91.06 | -42.98 | -91.06 | 2203 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.80 | -28.25 | -66.80 | 768 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.66 | -20.38 | -67.66 | 1051 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.27 | -16.89 | -87.43 | 1886 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.35 | -45.49 | -98.37 | 4395 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.91 | -99.92 | 7837 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -39.36 | -5.79 | -42.38 | 191 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.67 | -5.80 | -44.83 | 269 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T17:10 | Agent (aggressive) | buy | SQQQ | 40.68 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-16T17:10 | Agent | buy | SQQQ | 15.09 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-16T17:05 | Opening range 30m | buy | TNA | 11.47 | — | entry signal |
| 2026-12-16T17:05 | Opening range 30m | buy | IWM | 12.09 | — | entry signal |
| 2026-12-16T17:05 | Opening range 30m | sell | UPRO | 9.13 | 0.02 | rebalance down |
| 2026-12-16T17:05 | Opening range 30m | sell | SPY | 4.84 | -0.00 | rebalance down |
| 2026-12-16T17:05 | Opening range 30m | sell | LABU | 4.79 | 0.00 | rebalance down |
| 2026-12-16T17:05 | Opening range 30m | sell | GOOGL | 4.80 | -0.00 | rebalance down |
| 2026-12-16T17:00 | Stochastic reversion · 1h | buy | ETH-USD | 2.58 | — | entry signal |
| 2026-12-16T17:00 | Stochastic reversion · 1h | buy | DOGE-USD | 2.77 | — | entry signal |
| 2026-12-16T17:00 | Stochastic reversion · 1h | buy | BTC-USD | 2.77 | — | entry signal |
| 2026-12-16T17:00 | VWAP reversion · 1h | buy | XRP-USD | 18.32 | — | entry signal |
| 2026-12-16T17:00 | VWAP reversion · 1h | buy | BTC-USD | 18.32 | — | entry signal |
| 2026-12-16T16:55 | Opening range 30m | buy | PLTR | 12.69 | — | entry signal |
| 2026-12-16T16:55 | Opening range 30m | buy | GOOGL | 16.89 | — | entry signal |
| 2026-12-16T16:55 | Opening range 30m | sell | SPY | 4.24 | -0.01 | rebalance down |
| 2026-12-16T16:55 | Opening range 30m | sell | LABU | 4.58 | 0.01 | rebalance down |
| 2026-12-16T16:55 | Opening range 15m | buy | PLTR | 12.34 | — | entry signal |
| 2026-12-16T16:55 | Opening range 15m | buy | GOOGL | 12.35 | — | entry signal |
| 2026-12-16T16:55 | Opening range 15m | sell | UPRO | 5.78 | -0.02 | rebalance down |
| 2026-12-16T16:55 | Opening range 15m | sell | SQQQ | 6.21 | -0.01 | rebalance down |
| 2026-12-16T16:55 | Opening range 15m | sell | SPY | 6.18 | -0.01 | rebalance down |
| 2026-12-16T16:55 | Opening range 15m | sell | LABU | 6.52 | 0.02 | rebalance down |
| 2026-12-16T16:50 | Agent | buy | ETHU | 15.14 | — | rebalance up |
| 2026-12-16T16:50 | Opening range 30m | buy | UPRO | 21.17 | — | entry signal |
| 2026-12-16T16:50 | Opening range 30m | buy | SPY | 21.17 | — | entry signal |
| 2026-12-16T16:50 | Opening range 30m | sell | SQQQ | 20.82 | -0.40 | stop-loss |
| 2026-12-16T16:50 | Opening range 15m | buy | UPRO | 18.20 | — | entry signal |
| 2026-12-16T16:50 | Opening range 15m | buy | SPY | 18.55 | — | entry signal |
| 2026-12-16T16:30 | Max aggression: 5-day momentum | sell | SOXL | 59.60 | -4.13 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-16T16:30 | Stochastic reversion · 1h | buy | MSTR | 3.60 | — | entry signal |
| 2026-12-16T16:30 | Donchian 20/10 · 1h | sell | TSLA | 14.69 | -0.05 | exit signal |
| 2026-12-16T16:30 | Heikin-Ashi · 1h | buy | AMD | 13.77 | — | entry signal |
| 2026-12-16T16:10 | Day trade: Open breakout · TQQQ/SQQQ | buy | SQQQ | 105.81 | — | entry |
| 2026-12-16T16:05 | Agent (aggressive) | sell | SQQQ | 40.85 | 0.86 | selected signal exited |
| 2026-12-16T16:05 | Agent | sell | SQQQ | 15.18 | 0.32 | selected signal exited |
| 2026-12-16T16:05 | Stochastic reversion · 1h | sell | GOOGL | 2.91 | -0.03 | stop-loss |
| 2026-12-16T16:05 | Opening range 30m | buy | SQQQ | 21.22 | — | entry signal |
| 2026-12-16T15:45 | Agent (aggressive) | sell | SQQQ | 40.51 | 0.51 | rebalance down |
| 2026-12-16T15:45 | Agent | buy | ETHU | 15.06 | — | following RSI(14) reversion, Z-score reversion |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 17:20:05.000133+00:00 -> 2026-12-16 17:30:05.000133+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
