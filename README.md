# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T17:34:05.000165+00:00 · 83042 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.88 (-23.12%)

Closed trades 279, win rate 37.3%, fees £7.43, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.34 | -0.05 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-03 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, ET 12%, BH 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-02)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.38 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, PLTR 6.4, AMZN 6.2, LABU 5.3, IWM 4.0, META 3.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 24141 decisions in 2652 calls, $0.3075 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T17:34 | 5 / 7 / 18 | SOXL 14% |  |
| Breezy | 2026-12-03T17:34 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-03T17:34 | 5 / 19 / 6 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.76 | +1.70% | 11 |
| CCI reversion | TNA | 3.50 | +7.76% | 12 |
| Stochastic reversion | LABU | 3.33 | +13.59% | 8 |
| Triple EMA stack | LABU | 3.27 | +11.89% | 9 |
| Williams %R | TNA | 3.13 | +6.80% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 122.69 | 22.69 | 29 | 62.1 | 27.99 | 4.05 | -7.40 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.75 | 15.75 | 0 | — | 13.75 | 4.60 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.47 | 7.46 | 43 | 41.9 | 2.58 | 0.61 | -9.11 | 29 |
| 4 | Copy: Insider buying | copy | 104.91 | 4.91 | 70 | 45.7 | 11.94 | 1.83 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.37 | 3.37 | 0 | — | 3.66 | 1.04 | -6.60 | 0 |
| 6 | Gap and go | momentum | 100.43 | 0.43 | 255 | 32.2 | 5.79 | 1.90 | -4.78 | 210 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.42 | 0.42 | 0 | — | 1.65 | 0.48 | -12.24 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Agent (rotation) | meta | 99.12 | -0.88 | 269 | 33.8 | 5.85 | 1.93 | -4.98 | 202 |
| 11 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 98.34 | -1.67 | 47 | 25.5 | -3.19 | -0.26 | -20.12 | 43 |
| 12 | Hold SPY | benchmark | 98.18 | -1.82 | 0 | — | -3.87 | -0.92 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 96.69 | -3.31 | 29 | 27.6 | -1.59 | -1.10 | -6.05 | 26 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 95.44 | -4.56 | 189 | 32.8 | -1.72 | -1.78 | -4.79 | 51 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.61 | -3.95 | -7.38 | 1 |
| 16 | Copy: Congress Democrats (NANC) | copy | 94.58 | -5.42 | 0 | — | -8.28 | -1.68 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 92.68 | -7.32 | 29 | 41.4 | -35.66 | -1.09 | -67.33 | 20 |
| 18 | Opening range 30m | breakout | 91.17 | -8.83 | 528 | 36.4 | -0.50 | -0.05 | -10.44 | 543 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.79 | -10.91 | 21 |
| 20 | Trend pullback · 1h | trend | 88.70 | -11.30 | 126 | 23.0 | -4.45 | -3.48 | -5.93 | 22 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.32 | -3.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 84.35 | -15.65 | 22 | 18.2 | -15.23 | -3.38 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.21 | -1.03 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.22 | -3.40 | -20.11 | 147 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.20 | -6.17 | -16.83 | 62 |
| 26 | Opening range 15m | breakout | 81.14 | -18.86 | 696 | 33.2 | -12.19 | -3.17 | -19.39 | 701 |
| 27 | Parabolic SAR · 1h | trend | 80.63 | -19.37 | 242 | 31.4 | -23.95 | -5.54 | -27.72 | 185 |
| 28 | Max aggression: 1-day momentum | meta | 79.48 | -20.52 | 37 | 29.7 | -47.09 | -2.55 | -63.62 | 36 |
| 29 | Agent (aggressive) | meta | 79.08 | -20.93 | 128 | 36.7 | -8.27 | -2.09 | -12.71 | 90 |
| 30 | Volume breakout · 1h | breakout | 78.04 | -21.96 | 213 | 34.7 | -20.11 | -9.21 | -21.64 | 62 |
| 31 | Agent | meta | 76.88 | -23.12 | 279 | 37.3 | -22.61 | -4.82 | -25.47 | 209 |
| 32 | Keltner breakout · 1h | breakout | 76.61 | -23.39 | 158 | 24.1 | -20.47 | -5.00 | -23.46 | 145 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 76.48 | -23.52 | 3 | 0.0 | -16.21 | -1.75 | -33.66 | 1 |
| 34 | ADX DI cross · 1h | trend | 75.29 | -24.71 | 287 | 21.6 | -35.92 | -6.37 | -39.95 | 285 |
| 35 | Donchian 55/20 · 1h | breakout | 74.86 | -25.14 | 101 | 11.9 | -25.46 | -6.55 | -27.02 | 77 |
| 36 | Connors RSI(2) · 1h | reversion | 74.81 | -25.19 | 265 | 39.2 | -15.15 | -6.75 | -15.69 | 68 |
| 37 | Daily: Momentum burst | daily | 74.66 | -25.34 | 32 | 18.8 | -27.67 | -3.64 | -35.32 | 27 |
| 38 | Ichimoku · 1h | trend | 74.01 | -25.99 | 127 | 15.0 | -25.30 | -6.23 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 70.16 | -29.84 | 235 | 19.1 | -33.38 | -6.05 | -37.05 | 217 |
| 40 | Bollinger breakout · 1h | breakout | 67.85 | -32.15 | 232 | 24.1 | -31.68 | -8.36 | -33.17 | 196 |
| 41 | OBV trend · 1h | momentum | 67.61 | -32.38 | 355 | 19.2 | -35.70 | -8.64 | -38.13 | 210 |
| 42 | RSI momentum · 1h | momentum | 66.84 | -33.16 | 214 | 15.4 | -37.64 | -7.89 | -39.65 | 188 |
| 43 | ROC + volume · 1h | momentum | 65.17 | -34.83 | 510 | 27.8 | -33.07 | -5.96 | -37.27 | 318 |
| 44 | Triple EMA stack · 1h | trend | 65.02 | -34.98 | 187 | 14.4 | -36.04 | -8.57 | -37.81 | 154 |
| 45 | Donchian 20/10 · 1h | breakout | 64.96 | -35.04 | 201 | 17.4 | -35.41 | -7.46 | -40.52 | 190 |
| 46 | EMA 20/50 cross · 1h | trend | 64.87 | -35.13 | 145 | 9.7 | -33.78 | -9.20 | -35.03 | 116 |
| 47 | Stochastic reversion · 1h | reversion | 64.60 | -35.40 | 452 | 38.9 | -37.00 | -3.97 | -42.33 | 431 |
| 48 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -37.03 | -6.05 | -41.40 | 1 |
| 49 | MACD zero-line · 1h ⏸ | trend | 62.82 | -37.18 | 222 | 20.7 | -34.32 | -8.37 | -35.81 | 189 |
| 50 | EMA 9/21 cross · 1h | trend | 61.93 | -38.07 | 331 | 12.4 | -40.49 | -8.47 | -44.94 | 296 |
| 51 | Heikin-Ashi · 1h | trend | 61.61 | -38.39 | 622 | 24.3 | -43.33 | -8.01 | -44.60 | 605 |
| 52 | MFI reversion · 1h | reversion | 58.66 | -41.34 | 584 | 32.4 | -39.52 | -5.61 | -39.56 | 196 |
| 53 | MACD cross · 1h | trend | 56.93 | -43.07 | 536 | 22.6 | -52.31 | -9.59 | -54.19 | 490 |
| 54 | CCI reversion · 1h | reversion | 53.99 | -46.01 | 503 | 39.2 | -48.18 | -7.59 | -52.39 | 497 |
| 55 | Agent (ML meta-label) | meta | 53.14 | -46.86 | 2161 | 25.7 | -31.37 | -4.20 | -35.49 | 244 |
| 56 | VWAP momentum · 1h | momentum | 52.21 | -47.79 | 1211 | 22.7 | -58.25 | -11.59 | -59.52 | 1154 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.84 | -8.99 | -57.47 | 692 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.26 | -9.32 | -57.74 | 586 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -39.91 | -98.91 | 5354 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.10 | -29.98 | -82.36 | 1367 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.08 | -39.33 | -93.22 | 2345 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.32 | -27.64 | -89.74 | 1866 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.74 | -28.97 | -89.11 | 2193 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.02 | -23.61 | -86.16 | 1838 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.79 | -42.25 | -97.88 | 3328 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.95 | -42.01 | -95.99 | 3264 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.11 | -32.66 | -92.15 | 2138 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.46 | -27.43 | -79.03 | 1512 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -58.32 | -99.72 | 6151 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.74 | -30.97 | -92.05 | 2445 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.55 | -33.71 | -93.55 | 3025 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.38 | -99.79 | 5931 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.32 | -38.05 | -92.54 | 2170 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.86 | -18.16 | -48.86 | 656 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.76 | -20.43 | -76.32 | 1592 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.98 | -46.07 | -96.99 | 3161 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.10 | -60.52 | -99.13 | 5023 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.35 | -21.43 | -67.49 | 1182 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.64 | -38.24 | -93.83 | 2635 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.62 | -4.80 | -43.73 | 441 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.77 | -5.21 | -49.03 | 281 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.79 | -27.28 | -81.14 | 1607 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.73 | -69.90 | -99.74 | 6337 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.98 | -32.05 | -92.08 | 2475 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.05 | -20.24 | -85.28 | 1995 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.92 | -33.57 | -92.16 | 2115 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.20 | -49.45 | -98.26 | 3970 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.24 | -41.85 | -89.45 | 2165 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.53 | -26.58 | -65.58 | 760 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.79 | -21.49 | -69.76 | 1135 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.64 | -19.64 | -86.26 | 1802 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.10 | -51.50 | -98.15 | 4315 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -92.74 | -99.92 | 8120 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.79 | -5.68 | -50.85 | 306 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T17:30 | Agent (ML meta-label) | buy | XRP-USD | 7.59 | — | entry |
| 2026-12-03T17:30 | Agent (ML meta-label) | buy | SOL-USD | 7.61 | — | entry |
| 2026-12-03T17:30 | Agent (ML meta-label) | buy | ETH-USD | 7.61 | — | entry |
| 2026-12-03T17:30 | Agent (ML meta-label) | buy | DOGE-USD | 7.61 | — | entry |
| 2026-12-03T17:30 | Agent (ML meta-label) | buy | COIN | 7.61 | — | entry |
| 2026-12-03T17:30 | Agent (ML meta-label) | sell | BTC-USD | 5.69 | -0.11 | rebalance down |
| 2026-12-03T17:30 | Agent (ML meta-label) | sell | BITX | 5.66 | -0.15 | rebalance down |
| 2026-12-03T17:30 | Stochastic reversion · 1h | buy | BITX | 2.41 | — | entry |
| 2026-12-03T17:30 | Stochastic reversion · 1h | buy | AAPL | 5.38 | — | entry signal |
| 2026-12-03T17:30 | Stochastic reversion · 1h | sell | SQQQ | 3.83 | -0.29 | rebalance down |
| 2026-12-03T17:30 | Stochastic reversion · 1h | sell | NVDA | 3.97 | 0.08 | rebalance down |
| 2026-12-03T17:30 | Connors RSI(2) · 1h | sell | AMZN | 18.79 | 0.17 | exit signal |
| 2026-12-03T17:30 | Three white soldiers · 1h | buy | UPRO | 24.18 | — | entry signal |
| 2026-12-03T17:30 | Three white soldiers · 1h | buy | SPY | 24.18 | — | entry signal |
| 2026-12-03T17:30 | Trend pullback · 1h | buy | AMZN | 22.18 | — | entry signal |
| 2026-12-03T17:30 | Heikin-Ashi · 1h | buy | TQQQ | 7.64 | — | entry signal |
| 2026-12-03T17:30 | Heikin-Ashi · 1h | buy | TECL | 7.71 | — | entry signal |
| 2026-12-03T17:30 | Heikin-Ashi · 1h | buy | SOXL | 7.71 | — | entry signal |
| 2026-12-03T17:30 | Heikin-Ashi · 1h | buy | QQQ | 7.71 | — | entry signal |
| 2026-12-03T17:30 | Heikin-Ashi · 1h | sell | SOL-USD | 7.76 | -0.05 | rebalance down |
| 2026-12-03T17:30 | Heikin-Ashi · 1h | sell | ETH-USD | 7.70 | -0.07 | rebalance down |
| 2026-12-03T17:30 | Heikin-Ashi · 1h | sell | DOGE-USD | 7.52 | -0.16 | rebalance down |
| 2026-12-03T17:30 | Heikin-Ashi · 1h | sell | AMD | 7.79 | -0.02 | rebalance down |
| 2026-12-03T17:30 | MACD cross · 1h | buy | SOL-USD | 8.14 | — | entry |
| 2026-12-03T17:30 | MACD cross · 1h | sell | LABU | 8.19 | 0.19 | exit signal |
| 2026-12-03T17:26 | Agent (ML meta-label) | buy | BTC-USD | 4.44 | — | rebalance up |
| 2026-12-03T17:26 | Agent (ML meta-label) | buy | BITX | 4.54 | — | rebalance up |
| 2026-12-03T17:26 | Agent (ML meta-label) | sell | XRP-USD | 8.90 | -0.10 | selected signal exited |
| 2026-12-03T17:26 | Agent (ML meta-label) | sell | SOL-USD | 8.91 | -0.06 | selected signal exited |
| 2026-12-03T17:26 | Agent (ML meta-label) | sell | MSTR | 7.61 | -0.06 | selected signal exited |
| 2026-12-03T17:26 | Agent (ML meta-label) | sell | DOGE-USD | 7.64 | -0.07 | selected signal exited |
| 2026-12-03T17:20 | Agent (ML meta-label) | buy | SOL-USD | 6.38 | — | rebalance up |
| 2026-12-03T17:20 | Agent (ML meta-label) | sell | ETH-USD | 8.96 | -0.06 | selected signal exited |
| 2026-12-03T17:20 | Gap and go | sell | SOXL | 26.28 | 1.52 | stop-loss |
| 2026-12-03T17:16 | Agent (ML meta-label) | buy | SOL-USD | 2.59 | — | entry |
| 2026-12-03T17:16 | Agent (ML meta-label) | buy | MSTR | 7.67 | — | entry |
| 2026-12-03T17:16 | Agent (ML meta-label) | sell | DOGE-USD | 3.05 | -0.02 | rebalance down |
| 2026-12-03T17:10 | Agent (ML meta-label) | buy | DOGE-USD | 10.78 | — | entry |
| 2026-12-03T17:10 | Agent (ML meta-label) | sell | SOL-USD | 8.96 | -0.06 | selected signal exited |
| 2026-12-03T17:10 | Agent (ML meta-label) | sell | MSTR | 9.03 | -0.06 | selected signal exited |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 17:34:05.000165+00:00 -> 2026-12-03 17:44:05.000165+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
