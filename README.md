# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T16:50:05.000122+00:00 · 100385 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.35 (-24.65%)

Closed trades 345, win rate 39.1%, fees £8.70, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| ETHU | 30.14 | -0.06 |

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

Today: 25416 decisions in 3003 calls, $0.3268 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T16:50 | 9 / 20 / 1 | TNA 18%, UPRO 15%, TECL 15%, AMZN 15% |  |
| Breezy | 2026-12-16T16:50 | 0 / 29 / 1 | cash |  |
| Boozy | 2026-12-16T16:50 | 7 / 22 / 1 | MSTR 68% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.83 | 14.83 | 0 | — | 5.48 | 2.01 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 9.56 | 1.88 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 103.59 | 3.59 | 35 | 54.3 | 1.25 | 0.38 | -19.91 | 26 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 10.90 | 3.33 | -4.07 | 205 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 98.92 | -1.08 | 0 | — | -5.58 | -1.13 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.72 | -3.28 | 0 | — | -3.00 | -0.47 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.30 | -4.70 | 82 | 45.1 | -2.79 | -0.27 | -13.58 | 67 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.72 | -2.75 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.63 | -6.37 | 0 | — | -10.23 | -2.52 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.55 | -9.45 | 345 | 31.9 | -4.41 | -1.37 | -9.46 | 209 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 89.85 | -10.15 | 220 | 31.4 | -7.82 | -6.76 | -7.82 | 42 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.26 | -10.74 | 0 | — | -12.61 | -2.59 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.03 | -2.71 | -11.12 | 1 |
| 19 | Trend pullback · 1h | trend | 85.21 | -14.79 | 134 | 22.4 | -11.19 | -7.84 | -11.27 | 25 |
| 20 | Opening range 30m | breakout | 84.64 | -15.36 | 610 | 34.8 | -6.34 | -1.86 | -10.11 | 484 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.76 | -1.28 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.36 | -18.64 | 158 | 41.1 | -3.00 | -0.74 | -11.73 | 90 |
| 23 | Squeeze breakout · 1h | breakout | 80.02 | -19.98 | 101 | 19.8 | -14.52 | -5.20 | -14.81 | 59 |
| 24 | Daily: Bullish score | daily | 79.56 | -20.44 | 27 | 22.2 | -14.41 | -3.68 | -15.43 | 18 |
| 25 | Agent | meta | 75.35 | -24.65 | 345 | 39.1 | -19.07 | -4.02 | -23.45 | 216 |
| 26 | Opening range 15m | breakout | 74.20 | -25.80 | 798 | 32.5 | -16.70 | -4.62 | -18.44 | 636 |
| 27 | VWAP reversion · 1h | reversion | 73.33 | -26.67 | 235 | 39.6 | -23.42 | -4.21 | -24.36 | 135 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.25 | -27.75 | 3 | 0.0 | -18.30 | -2.09 | -27.46 | 1 |
| 30 | Volume breakout · 1h | breakout | 72.17 | -27.83 | 238 | 34.0 | -19.33 | -8.48 | -19.42 | 52 |
| 31 | Parabolic SAR · 1h | trend | 68.63 | -31.37 | 287 | 28.9 | -31.68 | -6.77 | -33.65 | 194 |
| 32 | Donchian 55/20 · 1h | breakout | 68.28 | -31.73 | 120 | 13.3 | -31.76 | -8.23 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.78 | -32.22 | 182 | 24.7 | -30.38 | -6.94 | -30.92 | 136 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.35 | -6.92 | -27.51 | 95 |
| 35 | Daily: Momentum burst | daily | 65.26 | -34.74 | 40 | 15.0 | -36.62 | -4.90 | -37.69 | 31 |
| 36 | ADX DI cross · 1h | trend | 64.95 | -35.05 | 345 | 20.3 | -42.15 | -7.48 | -43.16 | 283 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -58.95 | -3.54 | -61.17 | 35 |
| 38 | Supertrend · 1h | trend | 61.96 | -38.04 | 274 | 21.5 | -35.30 | -6.15 | -37.58 | 190 |
| 39 | Bollinger breakout · 1h | breakout | 61.15 | -38.85 | 266 | 24.8 | -36.19 | -8.98 | -37.39 | 187 |
| 40 | MACD zero-line · 1h | trend | 60.29 | -39.71 | 246 | 21.5 | -29.98 | -6.98 | -30.23 | 169 |
| 41 | Max aggression: 5-day momentum ⏸ | meta | 59.60 | -40.40 | 36 | 33.3 | -68.40 | -3.74 | -70.70 | 24 |
| 42 | RSI momentum · 1h | momentum | 59.56 | -40.44 | 251 | 16.7 | -39.54 | -8.00 | -39.82 | 177 |
| 43 | EMA 20/50 cross · 1h | trend | 59.04 | -40.96 | 172 | 9.9 | -39.60 | -7.96 | -39.84 | 112 |
| 44 | Donchian 20/10 · 1h | breakout | 58.64 | -41.36 | 237 | 19.4 | -37.50 | -7.41 | -38.71 | 173 |
| 45 | Stochastic reversion · 1h | reversion | 58.23 | -41.77 | 571 | 35.4 | -38.40 | -4.00 | -41.03 | 445 |
| 46 | Triple EMA stack · 1h | trend | 55.51 | -44.49 | 226 | 13.7 | -39.85 | -8.27 | -39.91 | 148 |
| 47 | Heikin-Ashi · 1h | trend | 55.26 | -44.73 | 734 | 24.4 | -45.68 | -8.07 | -45.86 | 604 |
| 48 | Hold BTC | benchmark | 55.26 | -44.74 | 7 | 14.3 | -48.10 | -5.60 | -51.56 | 1 |
| 49 | OBV trend · 1h | momentum | 54.44 | -45.56 | 438 | 18.9 | -45.89 | -9.56 | -46.15 | 205 |
| 50 | ROC + volume · 1h | momentum | 53.03 | -46.97 | 578 | 26.8 | -44.26 | -8.18 | -44.80 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 52.69 | -47.31 | 383 | 13.3 | -43.00 | -8.56 | -43.02 | 277 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.00 | -10.17 | -61.54 | 661 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.26 | -9.43 | -57.05 | 587 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.14 | -39.59 | -99.14 | 5436 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.57 | -30.21 | -84.57 | 1367 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.13 | -40.54 | -93.13 | 2258 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.55 | -27.02 | -90.66 | 1833 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.93 | -31.15 | -89.93 | 2122 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.40 | -24.72 | -84.43 | 1725 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.83 | -43.04 | -97.83 | 3306 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.13 | -42.48 | -96.14 | 3160 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.99 | -31.55 | -91.99 | 2048 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.93 | -29.75 | -79.93 | 1460 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -54.13 | -99.76 | 6259 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.88 | -8.68 | -55.36 | 492 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.51 | -32.11 | -92.57 | 2385 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.19 | -33.45 | -93.21 | 2921 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -58.81 | -99.79 | 5822 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.49 | -37.21 | -92.49 | 2105 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.02 | -21.40 | -52.33 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.17 | -24.42 | -83.32 | 1789 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -63.44 | -12.25 | -63.49 | 1144 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.76 | -47.13 | -96.76 | 3000 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.13 | -3.74 | -40.20 | 216 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.51 | -7.26 | -48.42 | 479 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -53.55 | -99.24 | 5076 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.46 | -21.46 | -70.57 | 1179 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.36 | -38.06 | -94.41 | 2598 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.65 | -4.96 | -42.60 | 433 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.41 | -5.20 | -45.59 | 261 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.95 | -29.63 | -83.07 | 1537 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.60 | -99.77 | 6366 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.13 | -29.36 | -93.19 | 2554 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.32 | -22.50 | -87.46 | 2035 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.14 | -29.83 | -92.19 | 2137 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.42 | -47.98 | -98.44 | 4027 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.84 | -43.00 | -91.04 | 2203 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.03 | -28.19 | -67.03 | 768 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.64 | -20.38 | -67.64 | 1051 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.27 | -16.88 | -87.41 | 1884 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.35 | -45.48 | -98.37 | 4413 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.64 | -99.92 | 7833 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -39.19 | -5.76 | -42.37 | 192 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.34 | -5.57 | -44.83 | 262 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-16T15:45 | Agent | sell | SQQQ | 15.41 | 0.19 | rebalance down |
| 2026-12-16T15:45 | Stochastic reversion · 1h | sell | COIN | 2.77 | -0.15 | stop-loss |
| 2026-12-16T15:45 | Opening range 30m | sell | PLTR | 21.13 | -0.30 | stop-loss |
| 2026-12-16T15:45 | Opening range 15m | sell | PLTR | 18.44 | -0.26 | stop-loss |
| 2026-12-16T15:40 | Stochastic reversion · 1h | sell | XRP-USD | 3.18 | -0.05 | stop-loss |
| 2026-12-16T15:40 | Stochastic reversion · 1h | sell | SOL-USD | 2.85 | -0.05 | stop-loss |
| 2026-12-16T15:40 | Opening range 30m | sell | META | 21.08 | -0.35 | stop-loss |
| 2026-12-16T15:40 | Opening range 15m | sell | META | 18.31 | -0.30 | stop-loss |
| 2026-12-16T15:35 | Opening range 30m | sell | AAPL | 21.28 | -0.16 | stop-loss |
| 2026-12-16T15:35 | Opening range 15m | buy | SQQQ | 18.57 | — | entry signal |
| 2026-12-16T15:35 | Opening range 15m | sell | AAPL | 18.57 | -0.14 | stop-loss |
| 2026-12-16T15:30 | Agent (rotation) | sell | META | 7.55 | -0.01 | selected signal exited |
| 2026-12-16T15:30 | Stochastic reversion · 1h | buy | TNA | 2.49 | — | entry signal |
| 2026-12-16T15:30 | Stochastic reversion · 1h | buy | IWM | 3.06 | — | entry signal |
| 2026-12-16T15:30 | Stochastic reversion · 1h | buy | AAPL | 3.06 | — | entry signal |
| 2026-12-16T15:30 | Volume breakout · 1h | sell | TSLA | 17.98 | -0.08 | exit signal |
| 2026-12-16T15:30 | Squeeze breakout · 1h | buy | AMD | 20.04 | — | entry signal |
| 2026-12-16T15:30 | Keltner breakout · 1h | buy | AMD | 16.97 | — | entry signal |
| 2026-12-16T15:30 | Bollinger breakout · 1h | buy | AMD | 15.31 | — | entry signal |
| 2026-12-16T15:30 | Donchian 20/10 · 1h | buy | AMD | 14.74 | — | entry signal |
| 2026-12-16T15:30 | OBV trend · 1h | buy | META | 13.63 | — | entry signal |
| 2026-12-16T15:30 | RSI momentum · 1h | buy | AMD | 14.91 | — | entry signal |
| 2026-12-16T15:30 | ROC + volume · 1h | buy | SOXL | 10.64 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 16:50:05.000122+00:00 -> 2026-12-16 17:00:05.000122+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
