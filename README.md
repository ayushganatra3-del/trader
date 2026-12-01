# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T15:51:05.000128+00:00 · 80496 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.71 (-24.29%)

Closed trades 266, win rate 35.7%, fees £7.14, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 30.42 | +0.66 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-01 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: timed out |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-30)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.46 · VIX 21.96 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, AAPL 6.1, LABU 5.3, SQQQ 4.3, META 3.8, AMZN 3.2

### AI bees (Jev: typesafe/jev-1.13)

Today: 17115 decisions in 2427 calls, $0.2251 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T15:51 | 2 / 12 / 16 | cash |  |
| Breezy | 2026-12-01T15:51 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-01T15:51 | 1 / 25 / 4 | COIN 58% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |
| CCI reversion | TNA | 2.36 | +5.31% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 22.44 | 3.35 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.94 | 15.94 | 0 | — | 14.90 | 5.21 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.50 | 4.50 | 0 | — | 3.81 | 1.54 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 100.91 | 0.91 | 67 | 43.3 | 7.66 | 1.29 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Gap and go | momentum | 97.93 | -2.07 | 240 | 31.2 | 0.21 | 0.16 | -6.92 | 230 |
| 9 | Hold SPY | benchmark | 97.47 | -2.53 | 0 | — | -3.94 | -0.73 | -11.71 | 1 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.38 | -2.62 | 0 | — | -2.10 | -0.31 | -12.24 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.80 | -3.20 | 26 | 19.2 | -2.00 | -1.42 | -6.39 | 25 |
| 12 | Agent (rotation) | meta | 96.71 | -3.29 | 247 | 30.0 | 3.73 | 1.27 | -4.98 | 169 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.21 | -2.90 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.48 | -5.52 | 180 | 32.8 | -2.44 | -2.58 | -4.38 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.48 | -7.52 | 0 | — | -8.74 | -1.79 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.70 | -9.30 | 120 | 24.2 | -3.27 | -2.75 | -6.01 | 19 |
| 18 | Opening range 30m | breakout | 89.45 | -10.55 | 515 | 35.1 | -3.26 | -0.89 | -12.40 | 536 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.37 | -2.97 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum | meta | 87.27 | -12.73 | 28 | 39.3 | -45.88 | -1.97 | -67.33 | 22 |
| 22 | Daily: Bullish score | daily | 83.37 | -16.63 | 21 | 19.0 | -16.29 | -3.37 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.00 | -0.72 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.74 | -20.49 | 150 |
| 25 | Squeeze breakout · 1h | breakout | 81.32 | -18.68 | 88 | 18.2 | -16.52 | -6.20 | -17.60 | 67 |
| 26 | Opening range 15m | breakout | 80.75 | -19.25 | 651 | 32.7 | -13.85 | -3.70 | -21.36 | 679 |
| 27 | Volume breakout · 1h | breakout | 78.52 | -21.48 | 187 | 31.0 | -18.50 | -8.10 | -20.24 | 64 |
| 28 | Parabolic SAR · 1h | trend | 78.42 | -21.58 | 230 | 28.7 | -25.30 | -5.99 | -28.39 | 177 |
| 29 | Agent (aggressive) | meta | 77.65 | -22.35 | 121 | 33.9 | -11.03 | -2.92 | -13.76 | 85 |
| 30 | Max aggression: 1-day momentum | meta | 75.80 | -24.20 | 36 | 30.6 | -50.29 | -2.89 | -63.62 | 36 |
| 31 | Agent | meta | 75.71 | -24.29 | 266 | 35.7 | -25.14 | -5.55 | -26.74 | 194 |
| 32 | Connors RSI(2) · 1h | reversion | 75.42 | -24.58 | 256 | 39.5 | -14.63 | -6.52 | -14.91 | 64 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 75.26 | -24.74 | 3 | 0.0 | -17.60 | -1.77 | -33.66 | 1 |
| 34 | Keltner breakout · 1h | breakout | 75.15 | -24.85 | 147 | 23.8 | -24.19 | -6.10 | -26.83 | 151 |
| 35 | Donchian 55/20 · 1h | breakout | 74.33 | -25.67 | 98 | 12.2 | -26.58 | -6.91 | -28.12 | 77 |
| 36 | Ichimoku · 1h | trend | 73.97 | -26.04 | 121 | 14.9 | -25.23 | -6.13 | -27.23 | 99 |
| 37 | ADX DI cross · 1h | trend | 73.92 | -26.08 | 276 | 19.6 | -35.50 | -6.38 | -40.79 | 288 |
| 38 | Daily: Momentum burst | daily | 72.63 | -27.37 | 31 | 16.1 | -30.73 | -4.15 | -35.32 | 26 |
| 39 | Hold BTC | benchmark | 70.74 | -29.26 | 3 | 0.0 | -28.06 | -4.68 | -36.10 | 1 |
| 40 | Supertrend · 1h | trend | 70.64 | -29.36 | 225 | 18.7 | -36.42 | -6.62 | -41.49 | 220 |
| 41 | Bollinger breakout · 1h | breakout | 69.16 | -30.84 | 223 | 23.3 | -30.69 | -8.08 | -33.19 | 207 |
| 42 | Stochastic reversion · 1h | reversion | 67.36 | -32.64 | 435 | 40.5 | -31.37 | -3.21 | -42.43 | 416 |
| 43 | MACD zero-line · 1h | trend | 66.84 | -33.16 | 206 | 16.5 | -29.78 | -7.48 | -33.60 | 194 |
| 44 | OBV trend · 1h | momentum | 66.73 | -33.27 | 342 | 19.3 | -35.11 | -8.64 | -37.04 | 205 |
| 45 | RSI momentum · 1h | momentum | 65.57 | -34.43 | 209 | 15.3 | -36.59 | -7.59 | -39.24 | 193 |
| 46 | Donchian 20/10 · 1h | breakout | 64.68 | -35.32 | 189 | 16.9 | -35.03 | -7.37 | -40.07 | 203 |
| 47 | EMA 20/50 cross · 1h | trend | 64.44 | -35.56 | 138 | 9.4 | -33.30 | -9.22 | -35.17 | 117 |
| 48 | Triple EMA stack · 1h | trend | 64.31 | -35.69 | 182 | 14.8 | -36.82 | -9.03 | -38.60 | 152 |
| 49 | ROC + volume · 1h | momentum | 63.73 | -36.27 | 481 | 26.6 | -35.35 | -6.59 | -38.51 | 337 |
| 50 | MFI reversion · 1h | reversion | 63.60 | -36.40 | 574 | 32.6 | -33.27 | -4.64 | -39.07 | 189 |
| 51 | Heikin-Ashi · 1h | trend | 63.11 | -36.89 | 595 | 23.5 | -42.13 | -7.81 | -45.79 | 616 |
| 52 | EMA 9/21 cross · 1h | trend | 61.04 | -38.96 | 323 | 12.7 | -39.22 | -8.04 | -45.16 | 304 |
| 53 | MACD cross · 1h | trend | 60.58 | -39.42 | 509 | 21.2 | -48.50 | -8.58 | -53.98 | 492 |
| 54 | Agent (ML meta-label) | meta | 56.00 | -44.00 | 2099 | 25.7 | -32.73 | -4.82 | -33.73 | 323 |
| 55 | CCI reversion · 1h | reversion | 55.64 | -44.36 | 491 | 39.9 | -45.66 | -6.96 | -52.53 | 489 |
| 56 | VWAP momentum · 1h | momentum | 53.33 | -46.67 | 1160 | 22.8 | -55.73 | -11.22 | -57.34 | 1153 |
| 57 | Bollinger reversion · 1h | reversion | 52.92 | -47.08 | 422 | 36.7 | -39.01 | -4.68 | -45.09 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.46 | -9.16 | -57.75 | 684 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.32 | -8.46 | -58.70 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -40.19 | -98.90 | 5296 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.56 | -28.86 | -82.20 | 1365 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.13 | -39.94 | -93.24 | 2343 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.19 | -28.43 | -89.26 | 1841 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.21 | -30.70 | -89.51 | 2178 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.95 | -25.08 | -87.21 | 1880 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.92 | -44.23 | -97.93 | 3318 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.18 | -43.63 | -96.23 | 3292 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.77 | -34.01 | -92.77 | 2101 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.98 | -30.49 | -80.62 | 1526 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -55.78 | -99.67 | 6160 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.93 | -32.73 | -92.02 | 2432 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.06 | -35.60 | -94.10 | 3096 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.70 | -99.79 | 5978 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.57 | -39.82 | -92.65 | 2175 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.22 | -17.84 | -49.49 | 645 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.51 | -21.86 | -76.75 | 1606 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.15 | -47.89 | -97.16 | 3177 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -58.71 | -99.04 | 5013 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.66 | -21.72 | -68.17 | 1199 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.90 | -39.78 | -93.92 | 2619 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.76 | -5.29 | -51.42 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.22 | -28.90 | -82.38 | 1631 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -67.77 | -99.71 | 6353 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.55 | -31.30 | -91.63 | 2457 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -84.00 | -20.72 | -84.07 | 1989 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.71 | -33.15 | -91.71 | 2129 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.07 | -47.59 | -98.10 | 3965 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.29 | -43.01 | -89.32 | 2146 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.92 | -28.30 | -66.97 | 773 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.75 | -23.17 | -70.03 | 1151 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.48 | -19.18 | -84.62 | 1813 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.91 | -49.21 | -97.94 | 4303 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -98.16 | -99.93 | 8149 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.99 | -6.23 | -53.74 | 297 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T15:50 | Agent (rotation) | buy | IWM | 5.37 | — | following CCI reversion |
| 2026-12-01T15:50 | Agent (rotation) | buy | AMZN | 5.37 | — | entry |
| 2026-12-01T15:50 | Opening range 30m | buy | IWM | 14.90 | — | entry signal |
| 2026-12-01T15:50 | Opening range 30m | buy | AMZN | 14.91 | — | entry signal |
| 2026-12-01T15:50 | Opening range 30m | sell | TNA | 7.44 | 0.01 | rebalance down |
| 2026-12-01T15:50 | Opening range 30m | sell | PLTR | 7.48 | 0.01 | rebalance down |
| 2026-12-01T15:50 | Opening range 30m | sell | META | 7.42 | -0.00 | rebalance down |
| 2026-12-01T15:50 | Opening range 30m | sell | AMD | 7.47 | 0.01 | rebalance down |
| 2026-12-01T15:45 | Agent (rotation) | buy | TNA | 8.05 | — | following Williams %R, CCI reversion |
| 2026-12-01T15:45 | Agent (rotation) | buy | PLTR | 7.97 | — | rebalance up |
| 2026-12-01T15:45 | Agent | sell | TNA | 15.12 | 0.24 | selected signal exited |
| 2026-12-01T15:45 | Agent | sell | IWM | 15.05 | 0.05 | selected signal exited |
| 2026-12-01T15:45 | Opening range 30m | buy | TNA | 22.31 | — | entry signal |
| 2026-12-01T15:45 | Opening range 30m | buy | PLTR | 22.37 | — | entry signal |
| 2026-12-01T15:40 | Agent (rotation) | buy | META | 8.03 | — | entry |
| 2026-12-01T15:40 | Agent (rotation) | buy | AMD | 8.03 | — | entry |
| 2026-12-01T15:40 | Agent (ML meta-label) | sell | TQQQ | 14.04 | 0.05 | selected signal exited |
| 2026-12-01T15:40 | Agent (aggressive) | sell | TNA | 38.49 | 0.69 | selected signal exited |
| 2026-12-01T15:40 | Agent | buy | LABU | 14.85 | — | rebalance up |
| 2026-12-01T15:40 | Agent | sell | TNA | 15.18 | 0.20 | rebalance down |
| 2026-12-01T15:40 | Bollinger breakout · 1h | sell | IWM | 3.46 | 0.05 | rebalance down |
| 2026-12-01T15:40 | Donchian 55/20 · 1h | buy | GOOGL | 7.95 | — | entry |
| 2026-12-01T15:40 | Donchian 55/20 · 1h | sell | BTC-USD | 7.95 | -0.05 | target is flat |
| 2026-12-01T15:40 | Supertrend · 1h | buy | GOOGL | 1.27 | — | entry |
| 2026-12-01T15:40 | Supertrend · 1h | buy | ETH-USD | 2.94 | — | entry |
| 2026-12-01T15:40 | Supertrend · 1h | sell | TNA | 3.53 | 0.43 | rebalance down |
| 2026-12-01T15:40 | Opening range 30m | buy | META | 22.34 | — | entry signal |
| 2026-12-01T15:40 | Opening range 30m | buy | AMD | 22.34 | — | entry signal |
| 2026-12-01T15:35 | Agent (ML meta-label) | buy | TQQQ | 13.99 | — | entry |
| 2026-12-01T15:35 | Agent (ML meta-label) | sell | UPRO | 14.06 | -0.03 | selected signal exited |
| 2026-12-01T15:35 | Opening range 15m | buy | TQQQ | 6.69 | — | entry signal |
| 2026-12-01T15:35 | Opening range 15m | buy | TECL | 6.71 | — | entry signal |
| 2026-12-01T15:35 | Opening range 15m | buy | SOXL | 6.71 | — | entry signal |
| 2026-12-01T15:35 | Opening range 15m | buy | QQQ | 6.71 | — | entry signal |
| 2026-12-01T15:35 | Opening range 15m | buy | MSTR | 6.71 | — | entry |
| 2026-12-01T15:35 | Opening range 15m | sell | TSLA | 4.70 | -0.00 | rebalance down |
| 2026-12-01T15:35 | Opening range 15m | sell | PLTR | 4.82 | 0.04 | rebalance down |
| 2026-12-01T15:35 | Opening range 15m | sell | META | 4.78 | 0.02 | rebalance down |
| 2026-12-01T15:35 | Opening range 15m | sell | GOOGL | 4.71 | -0.01 | rebalance down |
| 2026-12-01T15:35 | Opening range 15m | sell | BITX | 4.88 | 0.01 | rebalance down |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 15:51:05.000128+00:00 -> 2026-12-01 16:01:05.000128+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
