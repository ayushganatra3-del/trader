# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T15:10:05.000160+00:00 · 93145 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.62 (-25.38%)

Closed trades 329, win rate 38.3%, fees £8.35, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SOXL | 15.06 | +0.17 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, NTZ 12%, BHVN 12%, TEAM 12%, SKYD 12%, CBIO 12%, LRN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-10)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 34.14 · VIX 26.23 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.9, PLTR 4.9, META 4.5, LABU 4.0, COIN 0.8, QQQ 0.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 16458 decisions in 2700 calls, $0.2220 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T15:10 | 9 / 18 / 3 | cash |  |
| Breezy | 2026-12-11T15:10 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-11T15:10 | 5 / 25 / 0 | MSTR 62% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.63 | +7.37% | 13 |
| MACD zero-line | UPRO | 1.80 | +1.29% | 3 |
| Z-score reversion | SOXL | 1.77 | +11.00% | 6 |
| Squeeze breakout | AMD | 1.74 | +9.44% | 6 |
| ROC + volume | AMD | 1.70 | +9.46% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.83 | 13.83 | 0 | — | 8.57 | 2.84 | -5.82 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.56 | 9.56 | 48 | 41.7 | 3.72 | 0.81 | -9.11 | 27 |
| 4 | Gap and go | momentum | 101.87 | 1.87 | 267 | 32.6 | 10.23 | 3.24 | -4.07 | 199 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.66 | 1.66 | 0 | — | -0.73 | -0.06 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 96.07 | -3.93 | 0 | — | -4.14 | -0.70 | -12.24 | 1 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Copy: Insider buying | copy | 94.05 | -5.95 | 77 | 48.1 | 1.01 | 0.34 | -13.09 | 74 |
| 12 | Hold SPY | benchmark | 93.61 | -6.39 | 0 | — | -9.56 | -2.36 | -11.43 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -6.77 | -7.83 | -7.17 | 44 |
| 14 | Agent (rotation) | meta | 90.87 | -9.13 | 326 | 33.1 | -2.33 | -0.54 | -8.79 | 235 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.04 | -10.96 | 0 | — | -13.94 | -2.87 | -16.07 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 19 | Opening range 30m | breakout | 86.90 | -13.10 | 578 | 35.1 | -1.68 | -0.38 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 86.62 | -13.38 | 131 | 22.1 | -6.84 | -6.24 | -7.86 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.98 | -15.90 | 60 |
| 23 | Agent (aggressive) | meta | 79.92 | -20.08 | 150 | 40.0 | -4.43 | -1.18 | -11.99 | 94 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 25 | Opening range 15m | breakout | 76.66 | -23.34 | 757 | 32.9 | -13.61 | -3.59 | -17.13 | 650 |
| 26 | Agent | meta | 74.62 | -25.38 | 329 | 38.3 | -21.13 | -4.49 | -23.45 | 219 |
| 27 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 220 | 39.5 | -24.34 | -4.26 | -25.63 | 157 |
| 28 | Parabolic SAR · 1h | trend | 72.83 | -27.17 | 273 | 30.0 | -25.82 | -5.39 | -27.33 | 187 |
| 29 | Connors RSI(2) · 1h | reversion | 72.47 | -27.53 | 279 | 39.4 | -17.42 | -7.09 | -18.07 | 73 |
| 30 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -22.60 | -9.42 | -22.60 | 58 |
| 31 | Max aggression: 5-day momentum | meta | 70.95 | -29.05 | 32 | 37.5 | -59.61 | -2.87 | -67.33 | 23 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 70.02 | -29.98 | 3 | 0.0 | -22.66 | -2.61 | -29.13 | 1 |
| 33 | Keltner breakout · 1h | breakout | 68.99 | -31.01 | 178 | 24.7 | -30.61 | -7.05 | -30.72 | 143 |
| 34 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 35 | Donchian 55/20 · 1h | breakout | 68.73 | -31.27 | 116 | 13.8 | -31.15 | -7.74 | -31.48 | 76 |
| 36 | ADX DI cross · 1h | trend | 67.55 | -32.45 | 331 | 21.1 | -41.39 | -7.09 | -41.67 | 301 |
| 37 | Daily: Momentum burst | daily | 65.22 | -34.78 | 39 | 15.4 | -36.70 | -4.98 | -36.83 | 31 |
| 38 | Max aggression: 1-day momentum | meta | 64.84 | -35.16 | 41 | 26.8 | -62.41 | -4.02 | -62.82 | 36 |
| 39 | Supertrend · 1h | trend | 63.71 | -36.28 | 264 | 22.0 | -40.01 | -6.79 | -40.39 | 213 |
| 40 | Bollinger breakout · 1h | breakout | 62.16 | -37.84 | 258 | 24.8 | -36.51 | -9.04 | -36.62 | 194 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.37 | -32.03 | 186 |
| 42 | RSI momentum · 1h | momentum | 61.36 | -38.64 | 243 | 16.9 | -39.61 | -7.95 | -40.13 | 181 |
| 43 | Donchian 20/10 · 1h | breakout | 60.65 | -39.35 | 227 | 19.4 | -38.07 | -7.44 | -38.87 | 179 |
| 44 | Stochastic reversion · 1h | reversion | 59.56 | -40.44 | 529 | 36.7 | -39.50 | -4.08 | -40.32 | 448 |
| 45 | EMA 20/50 cross · 1h | trend | 59.38 | -40.62 | 168 | 9.5 | -37.59 | -9.50 | -37.99 | 116 |
| 46 | Heikin-Ashi · 1h | trend | 59.10 | -40.90 | 689 | 25.1 | -42.21 | -7.21 | -43.31 | 598 |
| 47 | Hold BTC | benchmark | 58.23 | -41.77 | 7 | 14.3 | -44.83 | -5.11 | -51.56 | 1 |
| 48 | OBV trend · 1h | momentum | 57.68 | -42.32 | 413 | 19.4 | -41.38 | -9.21 | -41.52 | 200 |
| 49 | ROC + volume · 1h | momentum | 57.15 | -42.85 | 557 | 27.1 | -40.10 | -7.13 | -40.51 | 315 |
| 50 | Triple EMA stack · 1h | trend | 56.67 | -43.33 | 217 | 14.3 | -39.44 | -9.04 | -39.48 | 145 |
| 51 | EMA 9/21 cross · 1h | trend | 55.78 | -44.22 | 368 | 13.9 | -40.55 | -8.23 | -40.58 | 287 |
| 52 | MFI reversion · 1h | reversion | 51.45 | -48.55 | 659 | 32.3 | -41.26 | -5.84 | -43.41 | 186 |
| 53 | MACD cross · 1h | trend | 51.24 | -48.76 | 596 | 22.3 | -54.87 | -8.62 | -54.96 | 492 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.39 | -9.91 | -61.69 | 676 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.63 | -9.35 | -57.98 | 580 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.08 | -37.77 | -99.08 | 5378 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.09 | -29.87 | -84.09 | 1378 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.24 | -41.19 | -93.24 | 2289 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.86 | -26.51 | -90.86 | 1847 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.76 | -30.15 | -89.77 | 2153 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.98 | -25.01 | -84.99 | 1748 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -42.76 | -97.91 | 3326 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.93 | -42.23 | -95.93 | 3180 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.51 | -33.31 | -92.51 | 2146 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.23 | -28.32 | -78.42 | 1472 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -54.73 | -99.76 | 6311 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.81 | -32.15 | -92.81 | 2422 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.33 | -33.86 | -93.36 | 2947 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -58.25 | -99.79 | 5889 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.59 | -37.13 | -92.59 | 2134 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.00 | -18.42 | -50.03 | 646 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.88 | -23.06 | -82.05 | 1741 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.34 | -11.25 | -59.77 | 1119 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.61 | -46.48 | -96.61 | 3016 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -32.58 | -4.18 | -38.91 | 208 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.21 | -7.50 | -51.16 | 496 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.24 | -55.21 | -99.25 | 5130 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.02 | -21.31 | -70.10 | 1189 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.22 | -37.65 | -94.22 | 2618 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -42.47 | -4.92 | -43.60 | 433 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.57 | -5.05 | -47.98 | 264 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.50 | -28.65 | -82.50 | 1552 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.44 | -99.77 | 6445 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.29 | -29.82 | -93.35 | 2552 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.65 | -21.61 | -86.72 | 2059 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.14 | -29.19 | -92.14 | 2158 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.44 | -47.99 | -98.45 | 4060 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.97 | -43.06 | -90.97 | 2224 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.83 | -26.76 | -65.85 | 744 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.86 | -19.94 | -67.94 | 1075 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.26 | -17.00 | -87.30 | 1869 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.36 | -46.54 | -98.37 | 4436 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -89.38 | -99.92 | 7914 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.86 | -5.34 | -44.92 | 289 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-11T15:10 | Opening range 15m | buy | AMD | 19.17 | — | entry signal |
| 2026-12-11T15:05 | Agent | buy | SOXL | 14.89 | — | following Z-score reversion |
| 2026-12-11T15:00 | Stochastic reversion · 1h | sell | TNA | 2.79 | -0.14 | stop-loss |
| 2026-12-11T15:00 | Stochastic reversion · 1h | sell | MSTR | 2.76 | -0.09 | stop-loss |
| 2026-12-11T15:00 | Stochastic reversion · 1h | sell | IWM | 2.85 | -0.04 | stop-loss |
| 2026-12-11T15:00 | VWAP reversion · 1h | buy | SOL-USD | 4.15 | — | rebalance up |
| 2026-12-11T15:00 | VWAP reversion · 1h | sell | MSTR | 12.12 | -0.60 | target is flat |
| 2026-12-11T15:00 | MACD cross · 1h | buy | TSLA | 4.21 | — | rebalance up |
| 2026-12-11T15:00 | MACD cross · 1h | buy | SQQQ | 4.17 | — | rebalance up |
| 2026-12-11T15:00 | MACD cross · 1h | buy | ETHU | 4.30 | — | rebalance up |
| 2026-12-11T15:00 | MACD cross · 1h | buy | BITX | 4.34 | — | rebalance up |
| 2026-12-11T15:00 | MACD cross · 1h | sell | SOL-USD | 8.53 | -0.12 | stop-loss |
| 2026-12-11T15:00 | MACD cross · 1h | sell | BTC-USD | 8.49 | -0.17 | stop-loss |
| 2026-12-11T15:00 | Opening range 15m | sell | AMD | 18.98 | -0.25 | exit signal |
| 2026-12-11T14:50 | Agent (rotation) | buy | UTI | 4.33 | — | entry |
| 2026-12-11T14:50 | Agent (rotation) | buy | SKYD | 4.33 | — | entry |
| 2026-12-11T14:50 | Agent (rotation) | buy | LRN | 4.33 | — | entry |
| 2026-12-11T14:50 | Copy: Insider buying | buy | LRN | 13.49 | — | entry |
| 2026-12-11T14:50 | Opening range 15m | buy | AMD | 19.23 | — | entry signal |
| 2026-12-11T14:40 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 89.47 | -0.66 | target is flat |
| 2026-12-11T14:40 | MFI reversion · 1h | sell | SOL-USD | 12.82 | -0.15 | stop-loss |
| 2026-12-11T14:40 | Stochastic reversion · 1h | buy | UPRO | 3.31 | — | entry |
| 2026-12-11T14:40 | Stochastic reversion · 1h | sell | XRP-USD | 2.64 | -0.08 | stop-loss |
| 2026-12-11T14:40 | Stochastic reversion · 1h | sell | SOL-USD | 2.51 | -0.10 | stop-loss |
| 2026-12-11T14:40 | Stochastic reversion · 1h | sell | GOOGL | 2.82 | -0.07 | stop-loss |
| 2026-12-11T14:40 | VWAP reversion · 1h | buy | SOXL | 5.16 | — | rebalance up |
| 2026-12-11T14:40 | VWAP reversion · 1h | buy | MSTR | 5.13 | — | rebalance up |
| 2026-12-11T14:40 | VWAP reversion · 1h | buy | LABU | 4.73 | — | rebalance up |
| 2026-12-11T14:40 | VWAP reversion · 1h | buy | BITX | 5.28 | — | rebalance up |
| 2026-12-11T14:40 | VWAP reversion · 1h | buy | AMD | 4.98 | — | rebalance up |
| 2026-12-11T14:40 | VWAP reversion · 1h | sell | COIN | 7.42 | -0.18 | target is flat |
| 2026-12-11T14:40 | MACD cross · 1h | buy | TSLA | 2.85 | — | rebalance up |
| 2026-12-11T14:40 | MACD cross · 1h | buy | SQQQ | 2.78 | — | rebalance up |
| 2026-12-11T14:40 | MACD cross · 1h | buy | SOL-USD | 2.87 | — | rebalance up |
| 2026-12-11T14:40 | MACD cross · 1h | buy | ETHU | 2.90 | — | rebalance up |
| 2026-12-11T14:40 | MACD cross · 1h | buy | BTC-USD | 5.07 | — | rebalance up |
| 2026-12-11T14:40 | MACD cross · 1h | buy | BITX | 2.90 | — | rebalance up |
| 2026-12-11T14:40 | MACD cross · 1h | sell | NVDA | 5.74 | -0.15 | stop-loss |
| 2026-12-11T14:40 | MACD cross · 1h | sell | ETH-USD | 5.70 | -0.07 | stop-loss |
| 2026-12-11T14:40 | MACD cross · 1h | sell | DOGE-USD | 5.71 | -0.06 | stop-loss |

## Data problems on the last tick

- GURU: yfinance: $GURU: possibly delisted; no price data found  (5m 2026-12-10 15:10:05.000160+00:00 -> 2026-12-11 15:20:05.000160+00:00); yahoo: cooling down after a rate limit
- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 15:10:05.000160+00:00 -> 2026-12-11 15:20:05.000160+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
