# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T17:30:05.000137+00:00 · 120373 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.93 (-24.07%)

Closed trades 388, win rate 40.5%, fees £9.44, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.19 | +0.02 |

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

Today: 29016 decisions in 3126 calls, $0.3685 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T17:30 | 2 / 16 / 11 | cash |  |
| Breezy | 2026-12-30T17:30 | 0 / 25 / 4 | cash |  |
| Boozy | 2026-12-30T17:30 | 5 / 22 / 2 | COIN 56% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 122.25 | 22.25 | 0 | — | 8.82 | 3.04 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.86 | 4.86 | 41 | 53.7 | -0.18 | 0.18 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.76 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.64 | 2.64 | 318 | 36.2 | 11.56 | 3.33 | -3.77 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.63 | 1.63 | 0 | — | 1.23 | 0.39 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.73 | 1.22 | -4.17 | 21 |
| 10 | Copy: Insider buying | copy | 99.86 | -0.14 | 96 | 45.8 | 13.48 | 2.11 | -12.34 | 75 |
| 11 | Hold SPY | benchmark | 99.15 | -0.85 | 0 | — | -4.67 | -1.04 | -10.53 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.59 | -3.41 | 260 | 34.6 | -5.62 | -5.26 | -6.43 | 39 |
| 13 | Copy: Congress Democrats (NANC) | copy | 95.27 | -4.73 | 0 | — | -5.24 | -0.93 | -12.89 | 1 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Agent (rotation) | meta | 94.87 | -5.13 | 417 | 36.0 | 5.55 | 1.55 | -7.47 | 212 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.83 | -9.17 | 66 | 25.8 | -9.96 | -1.23 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 83.39 | -16.61 | 719 | 35.9 | -7.62 | -2.17 | -11.06 | 468 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.98 | -17.02 | 123 | 25.2 | -7.64 | -2.01 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.27 | -19.73 | 28 | 21.4 | -11.78 | -3.17 | -14.53 | 16 |
| 24 | Trend pullback · 1h | trend | 79.01 | -20.99 | 165 | 21.2 | -13.28 | -4.76 | -13.76 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.82 | -22.18 | 3 | 0.0 | -12.59 | -1.33 | -26.90 | 1 |
| 26 | Agent | meta | 75.93 | -24.07 | 388 | 40.5 | -16.17 | -3.36 | -19.41 | 196 |
| 27 | Parabolic SAR · 1h | trend | 74.24 | -25.76 | 339 | 29.8 | -18.77 | -3.09 | -26.56 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.97 | -27.03 | 259 | 40.9 | -20.42 | -3.60 | -21.99 | 129 |
| 29 | Opening range 15m | breakout | 71.27 | -28.73 | 928 | 33.7 | -17.06 | -4.67 | -17.42 | 616 |
| 30 | ADX DI cross · 1h | trend | 68.90 | -31.10 | 391 | 23.0 | -23.83 | -4.01 | -28.47 | 280 |
| 31 | Keltner breakout · 1h | breakout | 68.89 | -31.11 | 235 | 28.9 | -25.78 | -5.74 | -27.93 | 163 |
| 32 | Volume breakout · 1h | breakout | 68.79 | -31.21 | 290 | 33.8 | -19.93 | -6.85 | -21.27 | 63 |
| 33 | Daily: Momentum burst | daily | 68.23 | -31.77 | 53 | 32.1 | -31.47 | -4.00 | -36.09 | 31 |
| 34 | Ichimoku · 1h | trend | 67.80 | -32.20 | 169 | 17.2 | -15.96 | -4.01 | -19.26 | 94 |
| 35 | Bollinger breakout · 1h | breakout | 66.59 | -33.41 | 330 | 28.2 | -23.97 | -4.61 | -28.85 | 207 |
| 36 | Donchian 55/20 · 1h | breakout | 65.98 | -34.02 | 152 | 15.1 | -25.19 | -6.03 | -26.21 | 95 |
| 37 | Supertrend · 1h | trend | 65.10 | -34.90 | 321 | 26.5 | -26.09 | -4.41 | -29.45 | 189 |
| 38 | RSI momentum · 1h | momentum | 64.73 | -35.27 | 290 | 21.7 | -27.38 | -5.07 | -31.64 | 172 |
| 39 | Connors RSI(2) · 1h | reversion | 64.63 | -35.37 | 378 | 38.6 | -17.15 | -9.53 | -17.26 | 128 |
| 40 | Hold BTC | benchmark | 62.89 | -37.11 | 7 | 14.3 | -39.83 | -3.68 | -49.18 | 1 |
| 41 | Donchian 20/10 · 1h | breakout | 62.79 | -37.21 | 288 | 23.6 | -24.84 | -4.63 | -28.36 | 187 |
| 42 | MACD zero-line · 1h | trend | 62.62 | -37.38 | 285 | 26.3 | -21.76 | -4.71 | -23.64 | 163 |
| 43 | Stochastic reversion · 1h | reversion | 60.60 | -39.40 | 662 | 39.7 | -30.15 | -2.96 | -37.07 | 425 |
| 44 | EMA 20/50 cross · 1h | trend | 60.46 | -39.54 | 191 | 11.0 | -24.46 | -5.43 | -25.81 | 112 |
| 45 | Max aggression: 1-day momentum | meta | 59.74 | -40.26 | 52 | 28.8 | -32.33 | -1.09 | -55.29 | 35 |
| 46 | Max aggression: 5-day momentum | meta | 58.72 | -41.28 | 40 | 35.0 | -42.78 | -1.32 | -60.88 | 23 |
| 47 | Heikin-Ashi · 1h | trend | 58.48 | -41.52 | 839 | 26.5 | -35.61 | -5.32 | -37.35 | 600 |
| 48 | ROC + volume · 1h | momentum | 58.44 | -41.56 | 700 | 29.4 | -29.80 | -4.66 | -34.74 | 313 |
| 49 | Triple EMA stack · 1h | trend | 57.37 | -42.63 | 276 | 17.0 | -25.19 | -5.19 | -28.14 | 155 |
| 50 | EMA 9/21 cross · 1h | trend | 56.29 | -43.71 | 433 | 17.3 | -24.55 | -4.13 | -29.12 | 258 |
| 51 | OBV trend · 1h | momentum | 54.50 | -45.50 | 538 | 21.6 | -34.21 | -7.60 | -35.54 | 234 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.02 | -8.20 | -57.46 | 622 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.79 | -7.92 | -53.43 | 586 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.60 | -31.92 | -98.60 | 5286 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.67 | -26.25 | -83.80 | 1344 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.56 | -37.24 | -92.60 | 2235 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.76 | -23.22 | -88.93 | 1765 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.54 | -26.52 | -88.75 | 2130 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.38 | -22.40 | -82.40 | 1770 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.34 | -37.20 | -97.39 | 3186 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.55 | -37.53 | -95.58 | 3196 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.52 | -30.88 | -91.52 | 2258 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.53 | -28.34 | -79.58 | 1478 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -45.96 | -99.65 | 6011 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.48 | -4.95 | -45.59 | 462 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.34 | -26.50 | -90.55 | 2323 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.14 | -34.82 | -93.14 | 2974 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -50.52 | -99.69 | 5652 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.46 | -33.20 | -91.59 | 2075 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.97 | -23.45 | -54.16 | 645 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.88 | -24.31 | -83.93 | 1891 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.13 | -9.10 | -54.34 | 1118 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.61 | -42.58 | -95.61 | 2992 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -39.47 | -5.03 | -41.90 | 205 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.73 | -5.11 | -45.65 | 458 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -47.31 | -99.03 | 4838 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.67 | -18.77 | -68.16 | 1211 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.83 | -33.57 | -92.97 | 2579 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.43 | -3.80 | -39.68 | 385 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.51 | -4.90 | -46.29 | 228 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.56 | -26.25 | -80.76 | 1540 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.82 | -99.65 | 6079 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.38 | -28.02 | -92.38 | 2387 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.01 | -23.09 | -87.05 | 1935 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.59 | -28.03 | -91.62 | 2080 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.11 | -41.51 | -98.11 | 3856 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.18 | -38.45 | -90.20 | 2199 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.43 | -21.99 | -63.43 | 803 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.27 | -15.23 | -61.54 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.43 | -16.08 | -86.43 | 1820 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.05 | -42.60 | -98.05 | 4197 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -99.95 | -99.89 | 7680 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.41 | -5.34 | -41.68 | 188 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -36.43 | -4.26 | -42.38 | 253 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T17:30 | Agent | sell | PLTR | 15.20 | 0.03 | selected signal exited |
| 2026-12-30T17:30 | Stochastic reversion · 1h | buy | TNA | 1.34 | — | entry signal |
| 2026-12-30T17:30 | Stochastic reversion · 1h | buy | SOXL | 5.51 | — | entry signal |
| 2026-12-30T17:30 | Stochastic reversion · 1h | buy | LABU | 5.51 | — | entry signal |
| 2026-12-30T17:30 | Stochastic reversion · 1h | buy | IWM | 5.51 | — | entry signal |
| 2026-12-30T17:30 | Stochastic reversion · 1h | buy | GOOGL | 5.51 | — | entry signal |
| 2026-12-30T17:30 | Stochastic reversion · 1h | sell | TQQQ | 3.11 | -0.06 | rebalance down |
| 2026-12-30T17:30 | Stochastic reversion · 1h | sell | QQQ | 3.17 | -0.02 | rebalance down |
| 2026-12-30T17:30 | Stochastic reversion · 1h | sell | MSTR | 3.12 | -0.04 | rebalance down |
| 2026-12-30T17:30 | Stochastic reversion · 1h | sell | AMD | 4.58 | 0.02 | rebalance down |
| 2026-12-30T17:30 | ROC + volume · 1h | sell | AMD | 8.33 | -0.07 | exit signal |
| 2026-12-30T17:30 | Heikin-Ashi · 1h | buy | SQQQ | 14.62 | — | entry signal |
| 2026-12-30T17:30 | EMA 9/21 cross · 1h | buy | MSFT | 3.04 | — | rebalance up |
| 2026-12-30T17:30 | EMA 9/21 cross · 1h | buy | AMZN | 3.04 | — | rebalance up |
| 2026-12-30T17:30 | EMA 9/21 cross · 1h | sell | TECL | 4.67 | -0.01 | exit signal |
| 2026-12-30T17:30 | EMA 9/21 cross · 1h | sell | SPY | 2.52 | 0.07 | exit signal |
| 2026-12-30T17:20 | Stochastic reversion · 1h | buy | AMD | 3.88 | — | rebalance up |
| 2026-12-30T17:20 | Stochastic reversion · 1h | sell | COIN | 6.62 | -0.19 | stop-loss |
| 2026-12-30T17:20 | ROC + volume · 1h | buy | TSLA | 3.07 | — | rebalance up |
| 2026-12-30T17:20 | ROC + volume · 1h | buy | PLTR | 3.00 | — | rebalance up |
| 2026-12-30T17:20 | ROC + volume · 1h | buy | ETHU | 3.07 | — | rebalance up |
| 2026-12-30T17:20 | ROC + volume · 1h | buy | ETH-USD | 3.02 | — | rebalance up |
| 2026-12-30T17:20 | ROC + volume · 1h | buy | BTC-USD | 2.99 | — | rebalance up |
| 2026-12-30T17:20 | ROC + volume · 1h | buy | BITX | 3.03 | — | rebalance up |
| 2026-12-30T17:20 | ROC + volume · 1h | buy | AMD | 3.02 | — | rebalance up |
| 2026-12-30T17:20 | ROC + volume · 1h | sell | DOGE-USD | 5.31 | -0.09 | stop-loss |
| 2026-12-30T17:20 | ADX DI cross · 1h | buy | PLTR | 3.92 | — | rebalance up |
| 2026-12-30T17:20 | ADX DI cross · 1h | buy | MSFT | 3.91 | — | rebalance up |
| 2026-12-30T17:20 | ADX DI cross · 1h | buy | DOGE-USD | 3.98 | — | rebalance up |
| 2026-12-30T17:20 | ADX DI cross · 1h | buy | BTC-USD | 3.92 | — | rebalance up |
| 2026-12-30T17:20 | ADX DI cross · 1h | sell | XRP-USD | 9.78 | -0.18 | stop-loss |
| 2026-12-30T17:05 | Agent (rotation) | sell | ETH-USD | 7.88 | -0.07 | selected signal exited |
| 2026-12-30T17:05 | Squeeze breakout · 1h | sell | ETH-USD | 16.71 | -0.15 | stop-loss |
| 2026-12-30T17:05 | Keltner breakout · 1h | sell | ETH-USD | 17.30 | -0.16 | stop-loss |
| 2026-12-30T17:05 | Bollinger breakout · 1h | sell | ETH-USD | 13.35 | -0.12 | stop-loss |
| 2026-12-30T17:05 | OBV trend · 1h | buy | TECL | 3.08 | — | rebalance up |
| 2026-12-30T17:05 | OBV trend · 1h | buy | PLTR | 3.00 | — | rebalance up |
| 2026-12-30T17:05 | OBV trend · 1h | buy | ETH-USD | 3.00 | — | rebalance up |
| 2026-12-30T17:05 | OBV trend · 1h | buy | BTC-USD | 3.03 | — | rebalance up |
| 2026-12-30T17:05 | OBV trend · 1h | buy | BITX | 3.02 | — | rebalance up |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
