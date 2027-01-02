# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2027-01-02T12:25:05.000125+00:00 · 124330 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.36 (-24.64%)

Closed trades 398, win rate 40.2%, fees £9.59, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.14 | +0.09 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-31 | KOD 12%, UTI 12%, KYMR 12%, BORR 12%, PRLD 12%, TEAM 12%, NESR 12%, DMRA 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-31)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.60 · VIX 17.69 · last follow-through day 2026-11-11

Best bullish scores: PLTR 7.0, TSLA 6.0, AMZN 5.9, META 5.3, SPY 3.2, QQQ 3.0

### AI bees (Jev: typesafe/jev-1.13)

Today: 11034 decisions in 2211 calls, $0.1544 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2027-01-02T12:25 | 3 / 2 / 0 | cash |  |
| Breezy | 2027-01-02T12:25 | 0 / 5 / 0 | cash |  |
| Boozy | 2027-01-02T12:25 | 3 / 2 / 0 | ETH-USD 64% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| EMA 9/21 cross | SQQQ | 2.41 | +7.07% | 6 |
| Donchian 20/10 | SQQQ | 2.39 | +7.86% | 4 |
| Donchian 20/10 | TQQQ | 2.13 | +1.14% | 5 |
| ROC + volume | SQQQ | 1.98 | +5.87% | 6 |
| Keltner breakout | SQQQ | 1.98 | +6.69% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.56 | 21.56 | 0 | — | 6.54 | 2.30 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.53 | 14.53 | 55 | 43.6 | 14.22 | 3.10 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 43 | 55.8 | -0.16 | 0.17 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -0.84 | -0.08 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 12.86 | 3.69 | -3.64 | 184 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.31 | -4.17 | 20 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 99.32 | -0.68 | 0 | — | 2.15 | 0.59 | -11.14 | 1 |
| 10 | Copy: Insider buying | copy | 98.80 | -1.20 | 98 | 44.9 | 11.61 | 1.85 | -12.34 | 72 |
| 11 | Hold SPY | benchmark | 98.22 | -1.78 | 0 | — | -5.23 | -1.10 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.09 | -5.62 | -6.43 | 40 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 14 | Agent (rotation) | meta | 94.97 | -5.04 | 421 | 35.9 | 0.20 | 0.15 | -7.58 | 229 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.25 | -5.75 | 0 | — | -5.97 | -1.08 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.67 | -7.33 | 67 | 26.9 | -7.01 | -0.78 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.92 | -13.08 | 38 | 18.4 | -5.24 | -5.01 | -5.81 | 13 |
| 19 | Opening range 30m | breakout | 83.61 | -16.39 | 721 | 36.1 | -5.95 | -1.67 | -11.06 | 450 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -7.29 | -1.88 | -11.85 | 65 |
| 22 | Agent (aggressive) | meta | 80.61 | -19.39 | 185 | 42.7 | -3.62 | -1.12 | -7.24 | 88 |
| 23 | Daily: Bullish score | daily | 80.11 | -19.89 | 28 | 21.4 | -11.22 | -2.93 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 77.98 | -22.02 | 173 | 20.8 | -12.94 | -4.56 | -13.33 | 62 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.31 | -22.68 | 3 | 0.0 | -9.40 | -0.90 | -23.26 | 1 |
| 26 | Agent | meta | 75.36 | -24.64 | 398 | 40.2 | -15.52 | -3.21 | -18.07 | 203 |
| 27 | Parabolic SAR · 1h | trend | 73.64 | -26.36 | 350 | 29.7 | -19.62 | -3.21 | -26.56 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.25 | -27.75 | 274 | 40.1 | -22.12 | -3.95 | -22.92 | 138 |
| 29 | Opening range 15m | breakout | 71.43 | -28.57 | 931 | 33.8 | -15.15 | -4.12 | -16.40 | 593 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -20.23 | -2.87 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.44 | -31.56 | 399 | 23.1 | -22.72 | -3.66 | -28.98 | 282 |
| 32 | Volume breakout · 1h | breakout | 68.01 | -31.99 | 294 | 33.7 | -18.37 | -6.40 | -19.72 | 62 |
| 33 | Keltner breakout · 1h | breakout | 67.76 | -32.24 | 244 | 28.7 | -25.02 | -5.40 | -26.54 | 154 |
| 34 | RSI momentum · 1h | momentum | 65.78 | -34.22 | 299 | 22.1 | -26.09 | -4.81 | -30.19 | 169 |
| 35 | Supertrend · 1h | trend | 65.08 | -34.92 | 329 | 27.1 | -22.17 | -3.70 | -26.67 | 185 |
| 36 | Ichimoku · 1h | trend | 63.67 | -36.33 | 177 | 16.9 | -17.80 | -3.95 | -24.01 | 92 |
| 37 | Bollinger breakout · 1h | breakout | 63.18 | -36.82 | 345 | 27.5 | -24.88 | -4.66 | -26.14 | 201 |
| 38 | Donchian 55/20 · 1h | breakout | 63.14 | -36.86 | 160 | 15.6 | -27.32 | -6.41 | -29.48 | 97 |
| 39 | Connors RSI(2) · 1h | reversion | 62.76 | -37.24 | 398 | 37.9 | -19.54 | -10.62 | -19.60 | 140 |
| 40 | Max aggression: 1-day momentum | meta | 61.42 | -38.58 | 53 | 30.2 | -30.41 | -0.96 | -55.29 | 36 |
| 41 | Hold BTC | benchmark | 61.09 | -38.91 | 7 | 14.3 | -39.62 | -3.88 | -49.18 | 1 |
| 42 | Donchian 20/10 · 1h | breakout | 60.68 | -39.31 | 299 | 23.4 | -25.32 | -4.65 | -26.58 | 181 |
| 43 | MACD zero-line · 1h | trend | 60.66 | -39.34 | 294 | 25.5 | -23.08 | -4.89 | -25.36 | 163 |
| 44 | Stochastic reversion · 1h | reversion | 60.07 | -39.92 | 677 | 39.3 | -33.33 | -3.44 | -36.50 | 454 |
| 45 | EMA 20/50 cross · 1h | trend | 58.99 | -41.01 | 205 | 12.2 | -28.65 | -6.62 | -28.80 | 112 |
| 46 | Heikin-Ashi · 1h | trend | 57.77 | -42.23 | 857 | 26.6 | -39.23 | -6.09 | -39.38 | 595 |
| 47 | EMA 9/21 cross · 1h | trend | 56.75 | -43.25 | 443 | 17.8 | -23.27 | -4.05 | -28.19 | 244 |
| 48 | ROC + volume · 1h | momentum | 56.35 | -43.65 | 716 | 29.2 | -29.70 | -4.60 | -33.93 | 307 |
| 49 | Triple EMA stack · 1h | trend | 56.07 | -43.93 | 284 | 16.9 | -30.54 | -6.55 | -31.85 | 161 |
| 50 | Max aggression: 5-day momentum | meta | 55.47 | -44.53 | 42 | 35.7 | -37.16 | -1.07 | -54.73 | 24 |
| 51 | OBV trend · 1h | momentum | 54.86 | -45.14 | 557 | 21.5 | -38.20 | -8.31 | -39.56 | 244 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.35 | -7.69 | -56.49 | 629 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -51.56 | -7.89 | -52.16 | 604 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.54 | -31.78 | -98.54 | 5221 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.87 | -25.07 | -82.91 | 1336 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.15 | -35.83 | -92.16 | 2214 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.11 | -22.46 | -88.14 | 1765 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.77 | -25.73 | -87.78 | 2135 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.60 | -21.91 | -81.60 | 1724 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.28 | -36.09 | -97.28 | 3202 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.36 | -36.00 | -95.36 | 3176 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.68 | -30.45 | -91.68 | 2263 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.58 | -26.94 | -78.58 | 1465 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -45.40 | -99.65 | 5984 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -44.97 | -6.69 | -48.50 | 462 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.94 | -25.73 | -89.95 | 2327 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.33 | -32.99 | -93.33 | 2940 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -49.36 | -99.68 | 5673 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.41 | -32.39 | -91.42 | 2091 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.99 | -22.72 | -52.99 | 634 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.88 | -24.17 | -83.88 | 1906 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -52.89 | -8.72 | -53.58 | 1112 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.09 | -39.25 | -95.09 | 2940 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.86 | -3.22 | -32.54 | 186 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.29 | -5.53 | -45.63 | 477 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -46.47 | -99.02 | 4846 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.06 | -18.93 | -68.10 | 1219 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.65 | -32.86 | -92.66 | 2598 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -32.41 | -3.48 | -39.68 | 413 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.66 | -4.64 | -44.17 | 240 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.52 | -24.60 | -79.52 | 1545 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -46.42 | -99.63 | 6062 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.81 | -28.33 | -92.81 | 2407 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.34 | -23.55 | -87.35 | 1967 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.62 | -28.26 | -91.63 | 2087 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.05 | -41.17 | -98.05 | 3852 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.02 | -35.75 | -90.04 | 2217 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.24 | -21.16 | -63.24 | 807 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.60 | -14.34 | -59.68 | 1062 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.49 | -16.33 | -86.53 | 1873 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.05 | -41.44 | -98.05 | 4224 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.88 | -91.38 | -99.88 | 7656 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -38.80 | -5.93 | -40.15 | 197 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -36.15 | -4.63 | -40.92 | 247 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2027-01-02T02:00 | Stochastic reversion · 1h | buy | ETH-USD | 1.67 | — | entry signal |
| 2027-01-02T02:00 | Stochastic reversion · 1h | buy | BTC-USD | 2.40 | — | entry signal |
| 2027-01-02T02:00 | VWAP reversion · 1h | sell | DOGE-USD | 14.32 | -0.17 | exit signal |
| 2027-01-02T00:00 | Stochastic reversion · 1h | buy | DOGE-USD | 2.86 | — | entry signal |
| 2027-01-02T00:00 | VWAP reversion · 1h | buy | DOGE-USD | 14.48 | — | entry signal |
| 2027-01-01T21:20 | Stochastic reversion · 1h | sell | BTC-USD | 2.33 | -0.07 | stop-loss |
| 2027-01-01T21:20 | Connors RSI(2) · 1h | sell | ETH-USD | 15.36 | -0.44 | stop-loss |
| 2027-01-01T21:20 | OBV trend · 1h | sell | SOL-USD | 5.25 | -0.16 | stop-loss |
| 2027-01-01T21:20 | Trend pullback · 1h | sell | SOL-USD | 19.25 | -0.55 | stop-loss |
| 2027-01-01T21:20 | Trend pullback · 1h | sell | ETH-USD | 19.26 | -0.51 | stop-loss |
| 2027-01-01T21:20 | MACD zero-line · 1h | sell | XRP-USD | 14.88 | -0.32 | stop-loss |
| 2027-01-01T21:20 | Triple EMA stack · 1h | sell | SOL-USD | 13.87 | -0.38 | stop-loss |
| 2027-01-01T21:20 | EMA 20/50 cross · 1h | sell | SOL-USD | 14.43 | -0.43 | stop-loss |
| 2027-01-01T21:10 | Bollinger breakout · 1h | sell | SOL-USD | 15.71 | -0.32 | stop-loss |
| 2027-01-01T21:10 | ROC + volume · 1h | sell | ETH-USD | 2.05 | -0.04 | stop-loss |
| 2027-01-01T21:10 | Parabolic SAR · 1h | sell | SOL-USD | 3.26 | -0.06 | stop-loss |
| 2027-01-01T21:10 | MACD zero-line · 1h | sell | SOL-USD | 14.60 | -0.36 | stop-loss |
| 2027-01-01T21:10 | Triple EMA stack · 1h | buy | SOL-USD | 2.95 | — | rebalance up |
| 2027-01-01T21:10 | Triple EMA stack · 1h | sell | ETH-USD | 2.95 | -0.08 | stop-loss |
| 2027-01-01T21:00 | Connors RSI(2) · 1h | buy | ETH-USD | 15.80 | — | entry signal |
| 2027-01-01T21:00 | Heikin-Ashi · 1h | sell | XRP-USD | 14.31 | -0.18 | exit signal |
| 2027-01-01T21:00 | ADX DI cross · 1h | sell | ETH-USD | 17.21 | -0.00 | exit signal |
| 2027-01-01T21:00 | Parabolic SAR · 1h | buy | SOL-USD | 3.31 | — | entry |
| 2027-01-01T21:00 | Parabolic SAR · 1h | sell | ETH-USD | 3.31 | -0.01 | exit signal |
| 2027-01-01T21:00 | MACD zero-line · 1h | buy | XRP-USD | 12.12 | — | rebalance up |
| 2027-01-01T21:00 | MACD zero-line · 1h | sell | ETH-USD | 12.12 | -0.18 | exit signal |
| 2027-01-01T18:00 | Heikin-Ashi · 1h | buy | XRP-USD | 14.49 | — | entry signal |
| 2027-01-01T17:11 | MACD zero-line · 1h | buy | XRP-USD | 3.08 | — | entry |
| 2027-01-01T17:11 | MACD zero-line · 1h | sell | ETH-USD | 3.08 | -0.01 | rebalance down |
| 2027-01-01T16:00 | Trend pullback · 1h | buy | SOL-USD | 19.80 | — | entry signal |
| 2027-01-01T15:00 | Donchian 55/20 · 1h | sell | BTC-USD | 12.66 | -0.21 | exit signal |
| 2027-01-01T15:00 | ROC + volume · 1h | buy | ETH-USD | 2.09 | — | entry signal |
| 2027-01-01T15:00 | Heikin-Ashi · 1h | sell | XRP-USD | 14.44 | -0.10 | exit signal |
| 2027-01-01T15:00 | Heikin-Ashi · 1h | sell | ETH-USD | 14.48 | -0.02 | exit signal |
| 2027-01-01T15:00 | ADX DI cross · 1h | sell | XRP-USD | 16.72 | -0.18 | exit signal |
| 2027-01-01T14:35 | Bollinger breakout · 1h | buy | SOL-USD | 5.37 | — | rebalance up |
| 2027-01-01T14:35 | Bollinger breakout · 1h | sell | XRP-USD | 2.55 | -0.05 | stop-loss |
| 2027-01-01T14:35 | Bollinger breakout · 1h | sell | ETH-USD | 10.48 | -0.18 | stop-loss |
| 2027-01-01T14:35 | Bollinger breakout · 1h | sell | DOGE-USD | 10.45 | -0.21 | stop-loss |
| 2027-01-01T14:35 | Heikin-Ashi · 1h | buy | ETH-USD | 2.90 | — | rebalance up |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
