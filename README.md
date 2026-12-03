# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T15:05:05.000114+00:00 · 82930 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.33 (-23.67%)

Closed trades 275, win rate 36.7%, fees £7.37, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.23 | +0.02 |
| LABU | 15.30 | +0.07 |
| TNA | 30.56 | +0.06 |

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

Today: 14016 decisions in 2316 calls, $0.1895 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T15:05 | 7 / 20 / 3 | cash |  |
| Breezy | 2026-12-03T15:05 | 0 / 29 / 1 | cash |  |
| Boozy | 2026-12-03T15:05 | 5 / 25 / 0 | COIN 67% |  |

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
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.45 | 19.45 | 29 | 62.1 | 24.60 | 3.62 | -7.13 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.44 | 15.45 | 0 | — | 13.74 | 4.53 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.07 | 0.69 | -9.11 | 28 |
| 4 | Copy: Insider buying | copy | 103.84 | 3.84 | 70 | 45.7 | 10.96 | 1.69 | -16.77 | 64 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 0 | — | 3.79 | 1.09 | -6.60 | 0 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.34 | 0.34 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.46 | -0.54 | 253 | 32.0 | 4.81 | 1.61 | -4.78 | 210 |
| 10 | Agent (rotation) | meta | 98.25 | -1.75 | 269 | 33.8 | 5.59 | 1.83 | -4.98 | 186 |
| 11 | Hold SPY | benchmark | 97.68 | -2.32 | 0 | — | -4.46 | -1.06 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 96.65 | -3.35 | 28 | 25.0 | -1.64 | -1.13 | -6.05 | 24 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.74 | -4.26 | 47 | 25.5 | -5.76 | -0.67 | -20.12 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.99 | -4.06 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.06 | -5.94 | 189 | 32.8 | -3.01 | -2.63 | -4.79 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.63 | -6.37 | 0 | — | -8.89 | -1.81 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.14 | -9.86 | 528 | 36.4 | -1.49 | -0.36 | -10.44 | 524 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.71 | -10.91 | 21 |
| 19 | Trend pullback · 1h | trend | 88.61 | -11.39 | 126 | 23.0 | -4.31 | -3.36 | -5.90 | 19 |
| 20 | Max aggression: 5-day momentum | meta | 87.65 | -12.35 | 29 | 41.4 | -39.16 | -1.36 | -67.33 | 20 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.34 | -4.08 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.87 | -16.13 | 22 | 18.2 | -17.12 | -3.88 | -19.02 | 17 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.92 | -1.06 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.17 | -17.83 | 197 | 40.1 | -17.18 | -3.37 | -20.11 | 148 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.62 | -5.85 | -16.71 | 60 |
| 26 | Opening range 15m | breakout | 80.17 | -19.83 | 696 | 33.2 | -13.33 | -3.52 | -19.39 | 688 |
| 27 | Parabolic SAR · 1h | trend | 78.82 | -21.18 | 239 | 30.5 | -25.77 | -6.04 | -27.97 | 180 |
| 28 | Agent (aggressive) | meta | 78.47 | -21.53 | 126 | 35.7 | -10.26 | -2.65 | -13.87 | 92 |
| 29 | Volume breakout · 1h | breakout | 78.10 | -21.90 | 210 | 33.8 | -19.14 | -8.42 | -20.42 | 61 |
| 30 | Max aggression: 1-day momentum | meta | 77.79 | -22.21 | 37 | 29.7 | -48.23 | -2.66 | -63.62 | 36 |
| 31 | Agent | meta | 76.33 | -23.67 | 275 | 36.7 | -23.29 | -4.97 | -25.69 | 208 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 75.90 | -24.10 | 3 | 0.0 | -17.13 | -1.84 | -33.66 | 1 |
| 33 | Keltner breakout · 1h | breakout | 75.46 | -24.54 | 158 | 24.1 | -21.84 | -5.40 | -23.77 | 142 |
| 34 | Connors RSI(2) · 1h | reversion | 74.51 | -25.49 | 264 | 39.0 | -15.47 | -6.90 | -15.69 | 65 |
| 35 | Donchian 55/20 · 1h | breakout | 74.24 | -25.76 | 101 | 11.9 | -26.24 | -6.69 | -27.06 | 75 |
| 36 | ADX DI cross · 1h | trend | 74.16 | -25.84 | 282 | 20.2 | -34.91 | -6.18 | -38.01 | 279 |
| 37 | Daily: Momentum burst | daily | 73.70 | -26.30 | 32 | 18.8 | -29.01 | -3.81 | -35.32 | 27 |
| 38 | Ichimoku · 1h | trend | 73.29 | -26.71 | 127 | 15.0 | -26.03 | -6.41 | -26.48 | 95 |
| 39 | Supertrend · 1h | trend | 69.32 | -30.68 | 230 | 18.3 | -36.10 | -6.46 | -38.82 | 210 |
| 40 | Bollinger breakout · 1h | breakout | 67.23 | -32.77 | 232 | 24.1 | -31.49 | -8.07 | -32.58 | 193 |
| 41 | OBV trend · 1h | momentum | 66.52 | -33.48 | 352 | 19.0 | -37.23 | -9.30 | -38.29 | 211 |
| 42 | RSI momentum · 1h | momentum | 65.89 | -34.12 | 214 | 15.4 | -39.02 | -8.20 | -40.08 | 190 |
| 43 | Stochastic reversion · 1h | reversion | 64.34 | -35.66 | 452 | 38.9 | -37.26 | -3.98 | -42.55 | 427 |
| 44 | Donchian 20/10 · 1h | breakout | 64.15 | -35.85 | 198 | 16.2 | -35.34 | -7.38 | -39.41 | 187 |
| 45 | EMA 20/50 cross · 1h | trend | 64.14 | -35.86 | 145 | 9.7 | -35.22 | -9.78 | -35.77 | 117 |
| 46 | Triple EMA stack · 1h | trend | 64.03 | -35.97 | 187 | 14.4 | -37.16 | -8.92 | -38.20 | 149 |
| 47 | ROC + volume · 1h | momentum | 63.62 | -36.38 | 508 | 27.6 | -33.89 | -6.14 | -36.54 | 312 |
| 48 | Hold BTC ⏸ | benchmark | 62.98 | -37.02 | 4 | 0.0 | -38.29 | -6.12 | -41.40 | 1 |
| 49 | MACD zero-line · 1h ⏸ | trend | 62.82 | -37.18 | 222 | 20.7 | -34.82 | -8.29 | -36.19 | 190 |
| 50 | Heikin-Ashi · 1h | trend | 61.63 | -38.37 | 620 | 24.0 | -43.45 | -7.96 | -44.74 | 605 |
| 51 | EMA 9/21 cross · 1h | trend | 61.01 | -38.99 | 330 | 12.4 | -41.48 | -8.54 | -45.43 | 298 |
| 52 | MFI reversion · 1h | reversion | 58.45 | -41.55 | 584 | 32.4 | -39.12 | -5.50 | -39.18 | 194 |
| 53 | MACD cross · 1h | trend | 56.91 | -43.09 | 534 | 22.5 | -52.23 | -9.41 | -54.01 | 495 |
| 54 | Agent (ML meta-label) | meta | 55.12 | -44.88 | 2131 | 25.8 | -29.55 | -4.00 | -34.43 | 254 |
| 55 | CCI reversion · 1h | reversion | 54.02 | -45.98 | 502 | 39.2 | -48.85 | -7.59 | -53.02 | 495 |
| 56 | VWAP momentum · 1h | momentum | 51.45 | -48.55 | 1207 | 22.6 | -57.72 | -11.45 | -58.36 | 1158 |
| 57 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.94 | -9.19 | -58.10 | 696 |
| 58 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.00 | -9.43 | -58.41 | 580 |
| 59 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -39.69 | -98.91 | 5341 |
| 60 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.13 | -29.66 | -82.22 | 1371 |
| 61 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.11 | -38.49 | -93.16 | 2329 |
| 62 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.46 | -27.62 | -89.74 | 1855 |
| 63 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.95 | -29.26 | -89.05 | 2184 |
| 64 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.24 | -23.48 | -86.26 | 1839 |
| 65 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.86 | -42.16 | -97.90 | 3325 |
| 66 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.98 | -40.72 | -95.99 | 3268 |
| 67 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.32 | -31.90 | -92.32 | 2128 |
| 68 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.00 | -28.30 | -79.02 | 1512 |
| 69 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -55.74 | -99.72 | 6205 |
| 70 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.94 | -31.41 | -92.09 | 2441 |
| 71 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.57 | -32.55 | -93.58 | 3036 |
| 72 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.10 | -99.79 | 5931 |
| 73 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.46 | -38.16 | -92.56 | 2167 |
| 74 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.87 | -17.97 | -48.87 | 657 |
| 75 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.03 | -20.61 | -76.28 | 1584 |
| 76 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.96 | -44.06 | -96.96 | 3156 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.13 | -58.59 | -99.15 | 5058 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.46 | -21.12 | -67.53 | 1182 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.82 | -38.26 | -93.83 | 2624 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.78 | -4.77 | -43.93 | 440 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.03 | -5.43 | -50.76 | 282 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.06 | -27.52 | -81.08 | 1597 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -66.25 | -99.74 | 6355 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.89 | -30.97 | -92.02 | 2475 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.00 | -20.10 | -85.28 | 2021 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.11 | -32.94 | -92.24 | 2136 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.26 | -47.68 | -98.29 | 3998 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.28 | -41.05 | -89.46 | 2152 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.47 | -26.16 | -65.47 | 750 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.34 | -22.17 | -69.73 | 1137 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.05 | -19.68 | -86.57 | 1822 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.16 | -49.95 | -98.18 | 4336 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -87.92 | -99.92 | 8106 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.91 | -5.98 | -52.42 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T15:05 | RSI momentum · 1h | buy | SOXL | 2.80 | — | entry |
| 2026-12-03T15:05 | RSI momentum · 1h | sell | META | 2.80 | -0.03 | stop-loss |
| 2026-12-03T15:00 | Day trade: Open breakout · TQQQ/SQQQ | buy | TQQQ | 119.91 | — | entry |
| 2026-12-03T15:00 | Agent (ML meta-label) | buy | DOGE-USD | 13.79 | — | entry |
| 2026-12-03T15:00 | Agent (aggressive) | buy | TNA | 39.11 | — | following CCI reversion, Williams %R |
| 2026-12-03T15:00 | Agent (aggressive) | buy | IWM | 39.11 | — | following CCI reversion |
| 2026-12-03T15:00 | Agent | buy | TNA | 15.22 | — | rebalance up |
| 2026-12-03T15:00 | Agent | buy | IWM | 15.20 | — | following CCI reversion |
| 2026-12-03T15:00 | MFI reversion · 1h | buy | SOL-USD | 8.32 | — | entry signal |
| 2026-12-03T15:00 | MFI reversion · 1h | buy | ETH-USD | 8.36 | — | entry signal |
| 2026-12-03T15:00 | MFI reversion · 1h | buy | BTC-USD | 8.36 | — | entry signal |
| 2026-12-03T15:00 | MFI reversion · 1h | sell | XRP-USD | 6.30 | -0.05 | rebalance down |
| 2026-12-03T15:00 | MFI reversion · 1h | sell | SQQQ | 4.05 | -0.05 | rebalance down |
| 2026-12-03T15:00 | MFI reversion · 1h | sell | MSFT | 6.33 | -0.07 | rebalance down |
| 2026-12-03T15:00 | MFI reversion · 1h | sell | DOGE-USD | 6.23 | 0.06 | rebalance down |
| 2026-12-03T15:00 | CCI reversion · 1h | buy | XRP-USD | 9.00 | — | entry signal |
| 2026-12-03T15:00 | CCI reversion · 1h | buy | SOL-USD | 9.02 | — | entry signal |
| 2026-12-03T15:00 | CCI reversion · 1h | buy | DOGE-USD | 9.02 | — | entry signal |
| 2026-12-03T15:00 | CCI reversion · 1h | sell | SQQQ | 4.20 | -0.11 | rebalance down |
| 2026-12-03T15:00 | CCI reversion · 1h | sell | MSFT | 4.61 | -0.02 | rebalance down |
| 2026-12-03T15:00 | CCI reversion · 1h | sell | ETH-USD | 4.72 | 0.04 | rebalance down |
| 2026-12-03T15:00 | VWAP momentum · 1h | buy | DOGE-USD | 4.68 | — | entry signal |
| 2026-12-03T15:00 | Opening range 15m | buy | UPRO | 16.06 | — | entry signal |
| 2026-12-03T15:00 | Opening range 15m | buy | TQQQ | 16.07 | — | entry signal |
| 2026-12-03T15:00 | Opening range 15m | buy | SPY | 16.07 | — | entry signal |
| 2026-12-03T15:00 | Opening range 15m | buy | QQQ | 16.07 | — | entry signal |
| 2026-12-03T15:00 | Opening range 15m | sell | TSLA | 4.11 | 0.02 | rebalance down |
| 2026-12-03T14:55 | Agent (ML meta-label) | sell | DOGE-USD | 13.99 | 0.31 | selected signal exited |
| 2026-12-03T14:55 | Agent | buy | TNA | 15.28 | — | following CCI reversion, Williams %R |
| 2026-12-03T14:55 | CCI reversion · 1h | sell | AAPL | 13.51 | -0.17 | stop-loss |
| 2026-12-03T14:55 | Stochastic reversion · 1h | buy | NVDA | 4.75 | — | rebalance up |
| 2026-12-03T14:55 | Stochastic reversion · 1h | sell | AAPL | 9.37 | -0.14 | stop-loss |
| 2026-12-03T14:50 | Day trade: Stocks in Play ORB | buy | SOXL | 23.36 | — | entry |
| 2026-12-03T14:50 | Day trade: Stocks in Play ORB | sell | UPRO | 23.73 | -0.08 | target is flat |
| 2026-12-03T14:50 | MFI reversion · 1h | buy | XRP-USD | 2.99 | — | rebalance up |
| 2026-12-03T14:50 | Stochastic reversion · 1h | buy | NVDA | 4.42 | — | entry |
| 2026-12-03T14:50 | Stochastic reversion · 1h | buy | BTC-USD | 5.03 | — | rebalance up |
| 2026-12-03T14:50 | Stochastic reversion · 1h | sell | MSFT | 9.44 | -0.18 | stop-loss |
| 2026-12-03T14:50 | Opening range 15m | buy | TSLA | 20.05 | — | entry signal |
| 2026-12-03T14:46 | Agent (rotation) | buy | TEAM | 4.08 | — | entry |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 15:05:05.000114+00:00 -> 2026-12-03 15:15:05.000114+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
