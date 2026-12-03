# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T15:34:05.000139+00:00 · 82947 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £77.16 (-22.84%)

Closed trades 276, win rate 37.0%, fees £7.39, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.28 | +0.07 |
| LABU | 15.40 | -0.00 |
| TNA | 30.91 | +0.41 |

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
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-02)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.38 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, PLTR 6.4, AMZN 6.2, LABU 5.3, IWM 4.0, META 3.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 15555 decisions in 2367 calls, $0.2074 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T15:34 | 4 / 22 / 4 | cash |  |
| Breezy | 2026-12-03T15:34 | 0 / 29 / 1 | cash |  |
| Boozy | 2026-12-03T15:34 | 7 / 22 / 1 | COIN 75% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.31 | 20.31 | 29 | 62.1 | 25.53 | 3.77 | -7.40 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.20 | 15.20 | 0 | — | 13.70 | 4.39 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.07 | 0.70 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 104.59 | 4.59 | 70 | 45.7 | 11.56 | 1.78 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.46 | 3.46 | 0 | — | 4.10 | 1.07 | -6.60 | 0 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.30 | 0.30 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.65 | -0.35 | 254 | 31.9 | 5.03 | 1.69 | -4.78 | 210 |
| 10 | Agent (rotation) | meta | 98.46 | -1.54 | 269 | 33.8 | 5.37 | 1.78 | -4.98 | 193 |
| 11 | Hold SPY | benchmark | 97.71 | -2.29 | 0 | — | -4.34 | -1.04 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 96.72 | -3.29 | 29 | 27.6 | -1.56 | -1.08 | -6.05 | 24 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 96.42 | -3.58 | 47 | 25.5 | -5.05 | -0.56 | -20.12 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.76 | -3.95 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.42 | -5.58 | 189 | 32.8 | -2.73 | -2.60 | -4.79 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.85 | -6.15 | 0 | — | -8.80 | -1.82 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.09 | -9.91 | 528 | 36.4 | -1.55 | -0.38 | -10.44 | 533 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.79 | -10.91 | 21 |
| 19 | Max aggression: 5-day momentum | meta | 88.95 | -11.05 | 29 | 41.4 | -38.23 | -1.30 | -67.33 | 20 |
| 20 | Trend pullback · 1h | trend | 88.60 | -11.40 | 126 | 23.0 | -4.32 | -3.40 | -5.91 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.74 | -3.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.98 | -16.02 | 22 | 18.2 | -16.59 | -3.48 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.66 | -1.03 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.22 | -3.40 | -20.11 | 147 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.04 | -6.11 | -16.59 | 61 |
| 26 | Opening range 15m | breakout | 80.60 | -19.40 | 696 | 33.2 | -13.02 | -3.45 | -19.39 | 695 |
| 27 | Parabolic SAR · 1h | trend | 79.11 | -20.89 | 242 | 31.4 | -25.47 | -6.01 | -27.97 | 182 |
| 28 | Agent (aggressive) | meta | 79.05 | -20.95 | 126 | 35.7 | -7.22 | -1.74 | -12.04 | 91 |
| 29 | Volume breakout · 1h | breakout | 78.14 | -21.86 | 210 | 33.8 | -18.82 | -8.34 | -20.40 | 61 |
| 30 | Max aggression: 1-day momentum | meta | 77.71 | -22.29 | 37 | 29.7 | -48.26 | -2.68 | -63.62 | 36 |
| 31 | Agent | meta | 77.16 | -22.84 | 276 | 37.0 | -22.67 | -4.82 | -25.81 | 210 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 76.34 | -23.66 | 3 | 0.0 | -16.51 | -1.77 | -33.66 | 1 |
| 33 | Keltner breakout · 1h | breakout | 76.01 | -23.99 | 158 | 24.1 | -21.83 | -5.42 | -24.08 | 144 |
| 34 | Donchian 55/20 · 1h | breakout | 74.74 | -25.25 | 101 | 11.9 | -25.60 | -6.58 | -27.05 | 75 |
| 35 | ADX DI cross · 1h | trend | 74.55 | -25.45 | 287 | 21.6 | -34.49 | -6.13 | -38.03 | 280 |
| 36 | Connors RSI(2) · 1h | reversion | 74.49 | -25.51 | 264 | 39.0 | -15.49 | -6.97 | -15.69 | 67 |
| 37 | Daily: Momentum burst | daily | 74.35 | -25.65 | 32 | 18.8 | -28.36 | -3.70 | -35.32 | 27 |
| 38 | Ichimoku · 1h | trend | 74.01 | -25.99 | 127 | 15.0 | -25.31 | -6.23 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 69.69 | -30.31 | 235 | 19.1 | -33.77 | -6.12 | -37.05 | 213 |
| 40 | Bollinger breakout · 1h | breakout | 67.83 | -32.17 | 232 | 24.1 | -31.62 | -8.34 | -33.13 | 194 |
| 41 | OBV trend · 1h | momentum | 66.80 | -33.20 | 354 | 19.2 | -36.94 | -9.27 | -38.29 | 211 |
| 42 | RSI momentum · 1h | momentum | 66.30 | -33.70 | 214 | 15.4 | -38.61 | -8.17 | -40.08 | 190 |
| 43 | Stochastic reversion · 1h | reversion | 64.71 | -35.30 | 452 | 38.9 | -36.61 | -3.94 | -42.35 | 428 |
| 44 | Donchian 20/10 · 1h | breakout | 64.46 | -35.54 | 201 | 17.4 | -34.89 | -7.33 | -39.41 | 187 |
| 45 | Triple EMA stack · 1h | trend | 64.35 | -35.65 | 187 | 14.4 | -36.86 | -8.89 | -38.20 | 149 |
| 46 | EMA 20/50 cross · 1h | trend | 64.32 | -35.68 | 145 | 9.7 | -34.97 | -9.77 | -35.77 | 117 |
| 47 | ROC + volume · 1h | momentum | 64.06 | -35.94 | 510 | 27.8 | -33.42 | -6.09 | -36.55 | 316 |
| 48 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -37.11 | -6.07 | -41.40 | 1 |
| 49 | MACD zero-line · 1h ⏸ | trend | 62.82 | -37.18 | 222 | 20.7 | -34.78 | -8.37 | -36.19 | 190 |
| 50 | Heikin-Ashi · 1h | trend | 62.16 | -37.84 | 622 | 24.3 | -43.04 | -7.94 | -44.83 | 605 |
| 51 | EMA 9/21 cross · 1h | trend | 61.33 | -38.67 | 331 | 12.4 | -41.13 | -8.54 | -45.43 | 298 |
| 52 | MFI reversion · 1h | reversion | 58.86 | -41.14 | 584 | 32.4 | -38.34 | -5.48 | -38.98 | 194 |
| 53 | MACD cross · 1h | trend | 57.29 | -42.71 | 535 | 22.4 | -51.89 | -9.47 | -54.00 | 495 |
| 54 | Agent (ML meta-label) | meta | 55.21 | -44.79 | 2136 | 25.9 | -29.70 | -4.14 | -32.28 | 238 |
| 55 | CCI reversion · 1h | reversion | 54.31 | -45.69 | 502 | 39.2 | -48.47 | -7.60 | -52.94 | 495 |
| 56 | VWAP momentum · 1h | momentum | 51.83 | -48.17 | 1209 | 22.7 | -57.78 | -11.58 | -58.71 | 1164 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.96 | -9.26 | -58.22 | 697 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.38 | -9.43 | -58.06 | 581 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -40.12 | -98.90 | 5352 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.16 | -30.26 | -82.32 | 1373 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.05 | -39.37 | -93.17 | 2333 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.38 | -27.89 | -89.75 | 1860 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.79 | -29.49 | -89.05 | 2184 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.10 | -23.86 | -86.17 | 1835 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.83 | -42.71 | -97.90 | 3330 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.99 | -42.18 | -96.01 | 3280 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.33 | -32.98 | -92.35 | 2140 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.80 | -28.60 | -79.01 | 1518 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -58.18 | -99.72 | 6175 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.88 | -31.58 | -92.09 | 2443 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.57 | -33.62 | -93.57 | 3030 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.46 | -99.79 | 5940 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.44 | -39.37 | -92.56 | 2167 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.88 | -18.16 | -48.88 | 657 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.92 | -20.83 | -76.25 | 1586 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.95 | -46.08 | -96.96 | 3161 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.12 | -60.49 | -99.14 | 5051 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.44 | -21.52 | -67.55 | 1181 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.77 | -39.41 | -93.84 | 2626 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.02 | -4.70 | -43.81 | 440 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.37 | -5.38 | -50.72 | 282 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.95 | -27.89 | -81.10 | 1601 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -70.02 | -99.74 | 6354 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.86 | -31.94 | -92.02 | 2481 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.32 | -20.35 | -85.62 | 2013 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.04 | -33.40 | -92.25 | 2138 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.24 | -49.33 | -98.29 | 3995 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.18 | -41.19 | -89.48 | 2159 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.45 | -26.58 | -65.45 | 749 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.07 | -22.12 | -69.73 | 1139 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.98 | -19.69 | -86.55 | 1817 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.13 | -51.57 | -98.18 | 4330 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.61 | -99.92 | 8109 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.60 | -5.97 | -52.44 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T15:30 | Agent (rotation) | buy | TQQQ | 3.64 | — | entry |
| 2026-12-03T15:30 | Agent (rotation) | buy | QQQ | 3.64 | — | entry |
| 2026-12-03T15:30 | Agent (rotation) | buy | BITX | 3.64 | — | entry |
| 2026-12-03T15:30 | Agent (rotation) | sell | IWM | 10.02 | 0.03 | rebalance down |
| 2026-12-03T15:30 | Agent (ML meta-label) | sell | XRP-USD | 13.81 | 0.16 | selected signal exited |
| 2026-12-03T15:30 | Agent (ML meta-label) | sell | SOL-USD | 13.94 | 0.30 | selected signal exited |
| 2026-12-03T15:30 | Agent (ML meta-label) | sell | DOGE-USD | 13.74 | -0.03 | selected signal exited |
| 2026-12-03T15:30 | Stochastic reversion · 1h | buy | GOOGL | 4.62 | — | entry signal |
| 2026-12-03T15:30 | Connors RSI(2) · 1h | buy | META | 18.63 | — | entry signal |
| 2026-12-03T15:30 | Connors RSI(2) · 1h | buy | AMZN | 18.63 | — | entry signal |
| 2026-12-03T15:30 | Three white soldiers · 1h | sell | IWM | 24.37 | 0.66 | exit signal |
| 2026-12-03T15:30 | Volume breakout · 1h | buy | LABU | 19.54 | — | entry signal |
| 2026-12-03T15:30 | Donchian 20/10 · 1h | sell | UPRO | 3.58 | 0.16 | exit signal |
| 2026-12-03T15:30 | Donchian 20/10 · 1h | sell | SPY | 3.58 | 0.08 | exit signal |
| 2026-12-03T15:30 | Donchian 20/10 · 1h | sell | META | 3.54 | 0.12 | exit signal |
| 2026-12-03T15:30 | OBV trend · 1h | buy | AMD | 5.57 | — | entry |
| 2026-12-03T15:30 | OBV trend · 1h | sell | META | 5.49 | -0.05 | exit signal |
| 2026-12-03T15:30 | OBV trend · 1h | sell | GOOGL | 5.45 | -0.01 | exit signal |
| 2026-12-03T15:30 | ROC + volume · 1h | buy | TQQQ | 9.14 | — | entry signal |
| 2026-12-03T15:30 | ROC + volume · 1h | buy | TECL | 9.16 | — | entry signal |
| 2026-12-03T15:30 | ROC + volume · 1h | buy | SOXL | 9.16 | — | entry signal |
| 2026-12-03T15:30 | ROC + volume · 1h | buy | AMD | 9.16 | — | entry signal |
| 2026-12-03T15:30 | ROC + volume · 1h | sell | UPRO | 12.74 | 0.24 | exit signal |
| 2026-12-03T15:30 | ROC + volume · 1h | sell | TSLA | 3.62 | 0.08 | rebalance down |
| 2026-12-03T15:30 | ROC + volume · 1h | sell | SPY | 12.70 | 0.01 | exit signal |
| 2026-12-03T15:30 | ROC + volume · 1h | sell | PLTR | 3.53 | 0.08 | rebalance down |
| 2026-12-03T15:30 | ROC + volume · 1h | sell | LABU | 4.01 | 0.30 | rebalance down |
| 2026-12-03T15:30 | Trend pullback · 1h | buy | TSLA | 22.15 | — | entry signal |
| 2026-12-03T15:30 | Heikin-Ashi · 1h | sell | TSLA | 15.49 | 0.11 | exit signal |
| 2026-12-03T15:30 | Heikin-Ashi · 1h | sell | LABU | 15.98 | 0.50 | exit signal |
| 2026-12-03T15:30 | ADX DI cross · 1h | buy | TQQQ | 11.66 | — | rebalance up |
| 2026-12-03T15:30 | ADX DI cross · 1h | buy | PLTR | 11.68 | — | rebalance up |
| 2026-12-03T15:30 | ADX DI cross · 1h | buy | LABU | 11.45 | — | rebalance up |
| 2026-12-03T15:30 | ADX DI cross · 1h | buy | AMD | 10.69 | — | rebalance up |
| 2026-12-03T15:30 | ADX DI cross · 1h | sell | UPRO | 8.27 | 0.12 | exit signal |
| 2026-12-03T15:30 | ADX DI cross · 1h | sell | TNA | 6.72 | 0.53 | exit signal |
| 2026-12-03T15:30 | ADX DI cross · 1h | sell | META | 7.06 | 0.24 | exit signal |
| 2026-12-03T15:30 | ADX DI cross · 1h | sell | IWM | 6.64 | 0.22 | exit signal |
| 2026-12-03T15:30 | ADX DI cross · 1h | sell | AMZN | 7.26 | 0.25 | exit signal |
| 2026-12-03T15:30 | Parabolic SAR · 1h | buy | SOXL | 19.79 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 15:34:05.000139+00:00 -> 2026-12-03 15:44:05.000139+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
