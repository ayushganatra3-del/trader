# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T20:00:05.000138+00:00 · 120522 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.83 (-24.17%)

Closed trades 392, win rate 40.3%, fees £9.50, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMD | 15.20 | +0.06 |
| AMZN | 15.15 | -0.00 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, PRLD 12%, TEAM 12%, DMRA 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-29)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.71 · VIX 15.55 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, PLTR 6.1, AMZN 6.0, TSLA 5.4, SPY 5.3, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 42501 decisions in 3573 calls, $0.5264 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T20:00 | 10 / 14 / 6 | MSTR 14% |  |
| Breezy | 2026-12-30T20:00 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-30T20:00 | 7 / 21 / 2 | MSTR 75% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| CCI reversion | AMZN | 2.12 | +0.77% | 9 |
| Connors RSI(2) · 1h | AMD | 1.93 | +1.23% | 4 |
| Bollinger reversion | PLTR | 1.83 | +1.58% | 7 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.22 | 22.22 | 0 | — | 8.34 | 2.78 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.57 | 6.57 | 41 | 53.7 | 2.24 | 0.51 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.52 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.86 | 3.41 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.62 | 1.62 | 0 | — | 1.23 | 0.39 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 10 | Copy: Insider buying | copy | 99.73 | -0.27 | 96 | 45.8 | 13.54 | 2.12 | -12.34 | 75 |
| 11 | Hold SPY | benchmark | 98.70 | -1.30 | 0 | — | -3.99 | -0.82 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.39 | -3.61 | 261 | 34.5 | -5.81 | -5.41 | -6.43 | 39 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Agent (rotation) | meta | 94.78 | -5.22 | 419 | 35.8 | 5.41 | 1.51 | -7.47 | 212 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.59 | -5.41 | 0 | — | -5.58 | -1.01 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 83.73 | -16.27 | 719 | 35.9 | -6.92 | -1.96 | -11.06 | 466 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.06 | -2.11 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 79.69 | -20.31 | 28 | 21.4 | -12.77 | -3.33 | -14.53 | 16 |
| 24 | Trend pullback · 1h | trend | 78.51 | -21.50 | 168 | 20.8 | -12.73 | -4.51 | -13.29 | 56 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.22 | -22.78 | 3 | 0.0 | -8.68 | -0.83 | -23.39 | 1 |
| 26 | Agent | meta | 75.83 | -24.17 | 392 | 40.3 | -15.95 | -3.31 | -19.09 | 199 |
| 27 | Parabolic SAR · 1h | trend | 73.56 | -26.44 | 343 | 29.4 | -19.98 | -3.32 | -26.56 | 195 |
| 28 | VWAP reversion · 1h | reversion | 72.41 | -27.59 | 262 | 40.5 | -20.90 | -3.69 | -22.60 | 130 |
| 29 | Opening range 15m | breakout | 71.53 | -28.47 | 929 | 33.7 | -16.55 | -4.55 | -17.60 | 612 |
| 30 | ADX DI cross · 1h | trend | 68.60 | -31.40 | 392 | 23.0 | -23.99 | -4.02 | -28.60 | 279 |
| 31 | Volume breakout · 1h | breakout | 68.54 | -31.46 | 291 | 33.7 | -20.31 | -6.96 | -21.58 | 63 |
| 32 | Keltner breakout · 1h | breakout | 68.45 | -31.55 | 236 | 28.8 | -26.03 | -5.73 | -27.76 | 163 |
| 33 | Daily: Momentum burst | daily | 68.18 | -31.82 | 53 | 32.1 | -31.66 | -4.01 | -36.09 | 31 |
| 34 | Ichimoku · 1h | trend | 66.98 | -33.02 | 172 | 17.4 | -14.53 | -3.65 | -20.03 | 91 |
| 35 | Bollinger breakout · 1h | breakout | 66.44 | -33.56 | 332 | 28.0 | -24.24 | -4.66 | -28.91 | 208 |
| 36 | Donchian 55/20 · 1h | breakout | 65.57 | -34.44 | 154 | 16.2 | -25.65 | -6.13 | -26.71 | 95 |
| 37 | Supertrend · 1h | trend | 64.71 | -35.29 | 324 | 26.5 | -24.56 | -4.15 | -28.45 | 188 |
| 38 | RSI momentum · 1h | momentum | 64.20 | -35.80 | 293 | 22.2 | -28.14 | -5.40 | -31.97 | 168 |
| 39 | Connors RSI(2) · 1h | reversion | 64.18 | -35.82 | 381 | 38.3 | -17.94 | -9.92 | -18.33 | 135 |
| 40 | Hold BTC | benchmark | 62.51 | -37.49 | 7 | 14.3 | -38.81 | -3.74 | -49.18 | 1 |
| 41 | Donchian 20/10 · 1h | breakout | 62.46 | -37.54 | 292 | 23.6 | -25.36 | -4.73 | -28.45 | 187 |
| 42 | MACD zero-line · 1h | trend | 62.06 | -37.94 | 288 | 26.0 | -22.44 | -4.86 | -23.64 | 164 |
| 43 | Stochastic reversion · 1h | reversion | 60.18 | -39.82 | 664 | 39.6 | -29.84 | -2.96 | -36.33 | 435 |
| 44 | EMA 20/50 cross · 1h | trend | 59.96 | -40.04 | 193 | 10.9 | -24.73 | -5.49 | -25.66 | 111 |
| 45 | Max aggression: 5-day momentum | meta | 59.68 | -40.32 | 40 | 35.0 | -41.84 | -1.26 | -60.88 | 23 |
| 46 | Max aggression: 1-day momentum | meta | 59.15 | -40.85 | 52 | 28.8 | -32.99 | -1.13 | -55.29 | 35 |
| 47 | Heikin-Ashi · 1h | trend | 58.27 | -41.73 | 842 | 26.4 | -35.76 | -5.34 | -37.85 | 598 |
| 48 | ROC + volume · 1h | momentum | 57.89 | -42.12 | 706 | 29.2 | -30.30 | -4.75 | -34.73 | 314 |
| 49 | Triple EMA stack · 1h | trend | 56.67 | -43.33 | 278 | 17.3 | -25.87 | -5.32 | -28.71 | 154 |
| 50 | EMA 9/21 cross · 1h | trend | 56.00 | -44.00 | 437 | 17.6 | -25.03 | -4.22 | -29.14 | 258 |
| 51 | OBV trend · 1h | momentum | 53.88 | -46.12 | 544 | 21.3 | -33.80 | -7.48 | -35.57 | 229 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.47 | -8.26 | -58.03 | 631 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.65 | -7.87 | -53.47 | 587 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.59 | -31.84 | -98.59 | 5234 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.67 | -26.26 | -83.83 | 1345 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.58 | -37.54 | -92.66 | 2236 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.62 | -23.12 | -88.86 | 1759 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.47 | -26.50 | -88.68 | 2129 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.41 | -22.38 | -82.42 | 1768 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.32 | -37.09 | -97.37 | 3184 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.59 | -37.61 | -95.63 | 3194 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.34 | -30.57 | -91.35 | 2244 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.45 | -28.37 | -79.58 | 1478 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.66 | -46.38 | -99.66 | 6019 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -38.53 | -5.12 | -45.84 | 464 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.19 | -26.24 | -90.43 | 2320 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.22 | -34.78 | -93.24 | 2968 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.78 | -99.69 | 5664 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.45 | -33.16 | -91.57 | 2071 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -54.02 | -23.52 | -54.29 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.73 | -24.15 | -83.80 | 1891 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.03 | -9.06 | -54.33 | 1116 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.63 | -42.78 | -95.65 | 2992 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.69 | -3.63 | -34.49 | 219 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -40.42 | -5.24 | -45.54 | 455 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -47.60 | -99.03 | 4856 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.61 | -18.77 | -68.16 | 1212 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.83 | -33.58 | -92.98 | 2579 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.29 | -3.70 | -39.68 | 386 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.51 | -4.90 | -46.29 | 228 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.52 | -26.33 | -80.79 | 1537 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.95 | -99.65 | 6084 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.50 | -28.19 | -92.53 | 2400 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.68 | -23.00 | -86.72 | 1927 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.65 | -28.17 | -91.72 | 2071 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.08 | -41.86 | -98.09 | 3863 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.05 | -38.17 | -90.16 | 2198 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.22 | -21.77 | -63.22 | 805 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.48 | -15.30 | -61.80 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.01 | -16.09 | -86.14 | 1841 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.04 | -42.76 | -98.05 | 4210 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -100.41 | -99.89 | 7677 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.79 | -5.40 | -41.68 | 189 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -33.46 | -4.20 | -39.78 | 245 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T19:50 | Agent | sell | PLTR | 15.21 | 0.07 | selected signal exited |
| 2026-12-30T19:50 | RSI momentum · 1h | buy | ETH-USD | 3.21 | — | rebalance up |
| 2026-12-30T19:45 | Agent | buy | AMZN | 15.16 | — | following CCI reversion |
| 2026-12-30T19:40 | VWAP reversion · 1h | buy | TSLA | 18.04 | — | entry |
| 2026-12-30T19:35 | Agent | buy | PLTR | 15.14 | — | following Bollinger reversion |
| 2026-12-30T19:30 | Agent | buy | AMD | 15.14 | — | following Connors RSI(2) · 1h |
| 2026-12-30T19:30 | Agent | sell | AMZN | 15.10 | -0.06 | selected signal exited |
| 2026-12-30T19:30 | Stochastic reversion · 1h | buy | AAPL | 3.33 | — | entry signal |
| 2026-12-30T19:30 | Stochastic reversion · 1h | sell | TNA | 3.34 | -0.02 | rebalance down |
| 2026-12-30T19:30 | VWAP reversion · 1h | sell | SOXL | 17.91 | -0.21 | stop-loss |
| 2026-12-30T19:30 | Connors RSI(2) · 1h | buy | UPRO | 1.79 | — | entry signal |
| 2026-12-30T19:30 | Connors RSI(2) · 1h | buy | SPY | 7.11 | — | entry signal |
| 2026-12-30T19:30 | Connors RSI(2) · 1h | buy | AMD | 7.11 | — | entry signal |
| 2026-12-30T19:30 | Keltner breakout · 1h | buy | SQQQ | 17.11 | — | entry signal |
| 2026-12-30T19:30 | OBV trend · 1h | buy | PLTR | 4.49 | — | rebalance up |
| 2026-12-30T19:30 | OBV trend · 1h | buy | MSTR | 2.69 | — | rebalance up |
| 2026-12-30T19:30 | OBV trend · 1h | buy | ETHU | 4.47 | — | rebalance up |
| 2026-12-30T19:30 | OBV trend · 1h | sell | AMZN | 8.95 | -0.07 | exit signal |
| 2026-12-30T19:30 | RSI momentum · 1h | buy | PLTR | 3.27 | — | rebalance up |
| 2026-12-30T19:30 | RSI momentum · 1h | buy | ETHU | 3.19 | — | rebalance up |
| 2026-12-30T19:30 | RSI momentum · 1h | sell | MSFT | 12.79 | 0.09 | exit signal |
| 2026-12-30T19:30 | ROC + volume · 1h | sell | TSLA | 14.43 | -0.10 | exit signal |
| 2026-12-30T19:30 | ROC + volume · 1h | sell | ETHU | 14.43 | -0.21 | exit signal |
| 2026-12-30T19:30 | Trend pullback · 1h | sell | AMZN | 19.55 | -0.17 | stop-loss |
| 2026-12-30T19:30 | Ichimoku · 1h | sell | PLTR | 17.24 | 0.22 | exit signal |
| 2026-12-30T19:30 | Ichimoku · 1h | sell | ETHU | 16.22 | -0.55 | exit signal |
| 2026-12-30T19:30 | Parabolic SAR · 1h | sell | AMD | 18.27 | -0.32 | stop-loss |
| 2026-12-30T19:30 | Supertrend · 1h | buy | ETH-USD | 4.28 | — | rebalance up |
| 2026-12-30T19:30 | Supertrend · 1h | sell | AMZN | 6.46 | 0.09 | exit signal |
| 2026-12-30T19:30 | MACD zero-line · 1h | buy | SQQQ | 15.54 | — | entry signal |
| 2026-12-30T19:30 | Triple EMA stack · 1h | sell | AMZN | 14.25 | 0.06 | exit signal |
| 2026-12-30T19:30 | EMA 9/21 cross · 1h | buy | SQQQ | 4.51 | — | rebalance up |
| 2026-12-30T19:30 | EMA 9/21 cross · 1h | buy | MSTR | 3.11 | — | rebalance up |
| 2026-12-30T19:30 | EMA 9/21 cross · 1h | buy | ETH-USD | 5.03 | — | rebalance up |
| 2026-12-30T19:30 | EMA 9/21 cross · 1h | sell | MSFT | 5.57 | 0.08 | exit signal |
| 2026-12-30T19:30 | EMA 9/21 cross · 1h | sell | AMZN | 5.57 | 0.08 | exit signal |
| 2026-12-30T19:25 | Connors RSI(2) · 1h | sell | SPY | 8.02 | -0.04 | stop-loss |
| 2026-12-30T19:20 | Connors RSI(2) · 1h | sell | UPRO | 7.98 | -0.12 | stop-loss |
| 2026-12-30T19:05 | Agent | sell | PLTR | 15.08 | -0.10 | selected signal exited |
| 2026-12-30T19:05 | VWAP reversion · 1h | buy | SOXL | 18.12 | — | entry |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
