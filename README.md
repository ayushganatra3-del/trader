# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T12:20:05.000152+00:00 · 80324 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.57 (-25.43%)

Closed trades 264, win rate 35.2%, fees £7.08, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-01 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-30)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.46 · VIX 21.96 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, AAPL 6.1, LABU 5.3, SQQQ 4.3, META 3.8, AMZN 3.2

### AI bees (Jev: typesafe/jev-1.13)

Today: 9552 decisions in 1911 calls, $0.1334 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T12:20 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-01T12:20 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-01T12:20 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| OBV trend | QQQ | 2.37 | +1.70% | 7 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 25.72 | 3.80 | -5.42 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.21 | 15.21 | 0 | — | 14.64 | 4.85 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.56 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.46 | 4.46 | 0 | — | 6.11 | 1.68 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.54 | -0.46 | 232 | 32.3 | 1.91 | 0.68 | -6.92 | 212 |
| 8 | Copy: Insider buying | copy | 98.34 | -1.66 | 67 | 43.3 | 5.05 | 0.92 | -16.77 | 60 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.66 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.06 | -2.94 | 0 | — | -2.10 | -0.31 | -12.24 | 1 |
| 11 | Agent (rotation) | meta | 96.51 | -3.49 | 242 | 29.8 | 4.01 | 1.32 | -4.98 | 162 |
| 12 | Hold SPY | benchmark | 96.37 | -3.63 | 0 | — | -4.69 | -1.13 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 95.77 | -4.23 | 26 | 19.2 | -2.76 | -2.07 | -6.24 | 24 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.80 | -3.05 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.60 | -2.85 | -3.52 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.24 | -7.76 | 0 | — | -9.18 | -1.87 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.96 | -9.04 | 119 | 24.4 | -3.07 | -2.53 | -6.01 | 17 |
| 18 | Opening range 30m | breakout | 89.62 | -10.38 | 514 | 35.2 | -4.11 | -1.14 | -12.92 | 539 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.35 | -11.13 | 21 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.27 | -3.11 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.15 | -16.85 | 20 | 20.0 | -17.02 | -3.78 | -19.62 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.87 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.72 | -20.49 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 81.35 | -18.65 | 88 | 18.2 | -17.10 | -6.32 | -18.14 | 70 |
| 25 | Opening range 15m | breakout | 81.30 | -18.70 | 642 | 33.2 | -13.99 | -3.70 | -22.07 | 660 |
| 26 | Max aggression: 5-day momentum | meta | 78.96 | -21.04 | 28 | 39.3 | -49.57 | -2.33 | -67.33 | 22 |
| 27 | Volume breakout · 1h | breakout | 77.12 | -22.88 | 185 | 30.8 | -18.72 | -8.07 | -20.16 | 61 |
| 28 | Parabolic SAR · 1h | trend | 76.97 | -23.03 | 225 | 27.6 | -27.49 | -6.61 | -29.57 | 183 |
| 29 | Agent (aggressive) | meta | 75.61 | -24.39 | 120 | 33.3 | -13.52 | -3.82 | -14.14 | 84 |
| 30 | Connors RSI(2) · 1h | reversion | 75.31 | -24.69 | 256 | 39.5 | -14.72 | -6.51 | -14.91 | 62 |
| 31 | Agent | meta | 74.57 | -25.43 | 264 | 35.2 | -26.01 | -5.80 | -26.59 | 194 |
| 32 | Keltner breakout · 1h | breakout | 73.73 | -26.27 | 147 | 23.8 | -23.09 | -5.72 | -24.42 | 141 |
| 33 | Ichimoku · 1h | trend | 73.60 | -26.40 | 121 | 14.9 | -25.32 | -6.11 | -27.23 | 98 |
| 34 | Donchian 55/20 · 1h | breakout | 73.34 | -26.66 | 93 | 12.9 | -27.10 | -7.08 | -28.02 | 76 |
| 35 | Daily: Momentum burst | daily | 72.41 | -27.59 | 31 | 16.1 | -30.89 | -4.14 | -35.32 | 25 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 72.25 | -27.75 | 3 | 0.0 | -20.26 | -2.30 | -33.66 | 1 |
| 37 | ADX DI cross · 1h | trend | 71.56 | -28.44 | 276 | 19.6 | -36.76 | -6.77 | -40.68 | 285 |
| 38 | Max aggression: 1-day momentum | meta | 71.30 | -28.70 | 35 | 28.6 | -51.69 | -3.04 | -63.62 | 36 |
| 39 | Hold BTC | benchmark | 70.94 | -29.06 | 3 | 0.0 | -28.47 | -4.84 | -36.10 | 1 |
| 40 | Supertrend · 1h | trend | 68.35 | -31.65 | 225 | 18.7 | -34.87 | -6.50 | -39.14 | 215 |
| 41 | Stochastic reversion · 1h | reversion | 68.04 | -31.96 | 435 | 40.5 | -29.88 | -2.98 | -41.91 | 414 |
| 42 | Bollinger breakout · 1h | breakout | 67.88 | -32.12 | 222 | 23.4 | -30.37 | -8.02 | -32.55 | 204 |
| 43 | OBV trend · 1h | momentum | 65.63 | -34.37 | 342 | 19.3 | -36.62 | -9.08 | -37.36 | 205 |
| 44 | MACD zero-line · 1h | trend | 65.05 | -34.95 | 206 | 16.5 | -31.14 | -8.02 | -34.08 | 192 |
| 45 | RSI momentum · 1h | momentum | 64.35 | -35.65 | 208 | 15.4 | -38.03 | -8.03 | -39.67 | 192 |
| 46 | Donchian 20/10 · 1h | breakout | 63.44 | -36.56 | 188 | 17.0 | -35.79 | -7.63 | -39.85 | 200 |
| 47 | EMA 20/50 cross · 1h | trend | 63.31 | -36.69 | 138 | 9.4 | -34.28 | -9.61 | -35.35 | 116 |
| 48 | Triple EMA stack · 1h | trend | 63.18 | -36.82 | 181 | 14.9 | -36.60 | -9.00 | -37.82 | 150 |
| 49 | Heikin-Ashi · 1h | trend | 62.34 | -37.66 | 592 | 23.3 | -42.69 | -7.94 | -45.70 | 615 |
| 50 | ROC + volume · 1h | momentum | 62.22 | -37.78 | 479 | 26.7 | -35.04 | -6.56 | -37.30 | 333 |
| 51 | MFI reversion · 1h | reversion | 59.54 | -40.46 | 574 | 32.6 | -37.40 | -5.79 | -39.22 | 189 |
| 52 | EMA 9/21 cross · 1h | trend | 59.26 | -40.74 | 323 | 12.7 | -40.31 | -8.58 | -44.77 | 303 |
| 53 | MACD cross · 1h | trend | 58.66 | -41.34 | 507 | 21.1 | -48.44 | -8.92 | -52.73 | 490 |
| 54 | Agent (ML meta-label) | meta | 54.83 | -45.17 | 2090 | 25.6 | -24.22 | -3.42 | -30.77 | 317 |
| 55 | CCI reversion · 1h | reversion | 54.43 | -45.57 | 489 | 39.7 | -49.37 | -7.69 | -54.35 | 492 |
| 56 | VWAP momentum · 1h | momentum | 52.66 | -47.34 | 1149 | 22.2 | -56.44 | -11.28 | -57.99 | 1155 |
| 57 | Bollinger reversion · 1h | reversion | 51.79 | -48.21 | 421 | 36.6 | -39.93 | -4.83 | -44.76 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.26 | -8.67 | -57.74 | 689 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.50 | -8.74 | -58.80 | 575 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.84 | -38.36 | -98.86 | 5258 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.94 | -28.99 | -82.50 | 1369 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.38 | -39.87 | -93.42 | 2348 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.05 | -27.73 | -89.27 | 1831 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.27 | -30.29 | -89.61 | 2169 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.25 | -24.75 | -87.26 | 1894 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -43.42 | -97.94 | 3322 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.28 | -43.36 | -96.29 | 3317 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.45 | -32.32 | -92.48 | 2089 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.32 | -30.79 | -80.74 | 1519 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -54.09 | -99.68 | 6142 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.91 | -32.54 | -91.97 | 2428 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.08 | -34.63 | -94.08 | 3097 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.25 | -99.78 | 5979 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.73 | -40.61 | -92.74 | 2184 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.34 | -17.90 | -49.49 | 644 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.39 | -21.39 | -76.52 | 1589 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.12 | -46.12 | -97.12 | 3175 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -56.19 | -99.03 | 5009 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.16 | -22.10 | -68.30 | 1193 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.84 | -39.04 | -93.85 | 2611 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.44 | -5.61 | -51.47 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.13 | -28.16 | -82.35 | 1611 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -64.74 | -99.71 | 6360 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.54 | -30.45 | -91.55 | 2443 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.43 | -20.20 | -83.61 | 1957 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.56 | -32.43 | -91.58 | 2117 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.08 | -46.51 | -98.08 | 3960 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.16 | -42.28 | -89.17 | 2156 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.25 | -27.16 | -66.25 | 769 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.34 | -22.38 | -70.20 | 1137 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.37 | -19.06 | -84.58 | 1808 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.90 | -47.29 | -97.91 | 4299 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -92.70 | -99.93 | 8142 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.91 | -5.88 | -53.25 | 288 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T09:00 | Parabolic SAR · 1h | buy | ETH-USD | 6.41 | — | entry |
| 2026-12-01T09:00 | Parabolic SAR · 1h | sell | DOGE-USD | 6.41 | 0.03 | exit signal |
| 2026-12-01T09:00 | MACD cross · 1h | buy | BTC-USD | 3.09 | — | entry |
| 2026-12-01T09:00 | MACD cross · 1h | sell | DOGE-USD | 3.25 | -0.02 | exit signal |
| 2026-12-01T07:00 | Heikin-Ashi · 1h | buy | ETH-USD | 6.24 | — | entry |
| 2026-12-01T07:00 | Heikin-Ashi · 1h | sell | SOL-USD | 6.99 | 0.06 | exit signal |
| 2026-12-01T06:25 | Squeeze breakout · 1h | sell | DOGE-USD | 20.15 | -0.13 | stop-loss |
| 2026-12-01T06:25 | Bollinger breakout · 1h | buy | ETH-USD | 6.05 | — | entry |
| 2026-12-01T06:25 | Bollinger breakout · 1h | sell | DOGE-USD | 6.05 | -0.01 | stop-loss |
| 2026-12-01T06:00 | Ichimoku · 1h | buy | BTC-USD | 6.80 | — | entry signal |
| 2026-12-01T06:00 | Ichimoku · 1h | sell | SOL-USD | 6.80 | 0.09 | rebalance down |
| 2026-12-01T05:55 | MFI reversion · 1h | sell | BTC-USD | 13.40 | -0.11 | target is flat |
| 2026-12-01T05:45 | MFI reversion · 1h | buy | BTC-USD | 13.50 | — | entry |
| 2026-12-01T05:40 | MFI reversion · 1h | sell | BTC-USD | 13.50 | -0.09 | target is flat |
| 2026-12-01T05:35 | MFI reversion · 1h | buy | BTC-USD | 13.60 | — | entry |
| 2026-12-01T05:30 | MFI reversion · 1h | sell | BTC-USD | 13.60 | -0.12 | target is flat |
| 2026-12-01T05:20 | MFI reversion · 1h | buy | BTC-USD | 13.72 | — | entry |
| 2026-12-01T05:15 | MFI reversion · 1h | sell | BTC-USD | 13.72 | -0.07 | target is flat |
| 2026-12-01T05:10 | MFI reversion · 1h | buy | BTC-USD | 13.79 | — | entry |
| 2026-12-01T04:55 | MFI reversion · 1h | sell | BTC-USD | 13.79 | -0.07 | target is flat |
| 2026-12-01T04:50 | MFI reversion · 1h | buy | BTC-USD | 13.86 | — | entry |
| 2026-12-01T04:45 | MFI reversion · 1h | sell | BTC-USD | 13.86 | -0.09 | target is flat |
| 2026-12-01T04:40 | MFI reversion · 1h | buy | BTC-USD | 13.95 | — | entry |
| 2026-12-01T04:25 | MFI reversion · 1h | sell | BTC-USD | 13.95 | -0.10 | target is flat |
| 2026-12-01T04:20 | MFI reversion · 1h | buy | BTC-USD | 14.05 | — | entry |
| 2026-12-01T04:15 | MFI reversion · 1h | sell | BTC-USD | 14.05 | -0.09 | target is flat |
| 2026-12-01T04:10 | MFI reversion · 1h | buy | BTC-USD | 14.14 | — | entry |
| 2026-12-01T04:00 | MFI reversion · 1h | sell | BTC-USD | 14.14 | -0.08 | target is flat |
| 2026-12-01T04:00 | Bollinger breakout · 1h | buy | BTC-USD | 3.57 | — | entry signal |
| 2026-12-01T04:00 | Bollinger breakout · 1h | sell | DOGE-USD | 3.57 | 0.06 | rebalance down |
| 2026-12-01T03:45 | MFI reversion · 1h | buy | BTC-USD | 14.22 | — | entry |
| 2026-12-01T03:40 | MFI reversion · 1h | sell | BTC-USD | 14.22 | -0.07 | target is flat |
| 2026-12-01T03:35 | MFI reversion · 1h | buy | BTC-USD | 14.30 | — | entry |
| 2026-12-01T03:25 | MFI reversion · 1h | sell | BTC-USD | 14.30 | -0.09 | target is flat |
| 2026-12-01T03:15 | MFI reversion · 1h | buy | BTC-USD | 14.38 | — | entry |
| 2026-12-01T03:11 | MFI reversion · 1h | sell | BTC-USD | 14.38 | -0.07 | target is flat |
| 2026-12-01T03:05 | MFI reversion · 1h | buy | BTC-USD | 14.46 | — | entry |
| 2026-12-01T03:00 | MFI reversion · 1h | sell | BTC-USD | 14.46 | -0.09 | target is flat |
| 2026-12-01T03:00 | CCI reversion · 1h | sell | XRP-USD | 7.80 | 0.03 | exit signal |
| 2026-12-01T03:00 | CCI reversion · 1h | sell | ETH-USD | 9.23 | 0.17 | exit signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 12:20:05.000152+00:00 -> 2026-12-01 12:30:05.000152+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
