# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-29T21:35:05.000127+00:00 · 119189 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.91 (-24.09%)

Closed trades 386, win rate 40.4%, fees £9.40, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-29 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, PRLD 12%, DMRA 12%, TEAM 12%, CMCT 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-29)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.63 · VIX 15.60 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, PLTR 6.1, AMZN 6.0, TSLA 5.4, SPY 5.3, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 47880 decisions in 3840 calls, $0.5906 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-29T21:35 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-29T21:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-29T21:35 | 2 / 1 / 2 | ETH-USD 59% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | AMZN | 2.46 | +0.84% | 6 |
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| CCI reversion | PLTR | 2.03 | +0.68% | 7 |
| Stochastic reversion | PLTR | 2.00 | +1.46% | 7 |
| Williams %R | PLTR | 1.97 | +0.77% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.85 | 21.85 | 0 | — | 8.38 | 2.78 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.77 | -0.56 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 11.88 | 3.42 | -3.77 | 195 |
| 6 | Copy: Insider buying | copy | 101.37 | 1.37 | 96 | 45.8 | 16.24 | 2.51 | -12.34 | 74 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.27 | 1.27 | 0 | — | 1.12 | 0.37 | -11.14 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.14 | 1.08 | -4.17 | 23 |
| 11 | Hold SPY | benchmark | 99.57 | -0.43 | 0 | — | -4.44 | -0.92 | -10.64 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 259 | 34.7 | -5.48 | -5.11 | -6.43 | 36 |
| 13 | Agent (rotation) | meta | 95.46 | -4.54 | 412 | 36.4 | 6.57 | 1.81 | -7.47 | 207 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.15 | -4.85 | 0 | — | -6.59 | -1.18 | -13.48 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.68 | -8.32 | 65 | 26.2 | -11.10 | -1.40 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.31 | -15.69 | 119 | 26.1 | -7.11 | -1.87 | -12.57 | 65 |
| 20 | Opening range 30m | breakout | 83.40 | -16.60 | 717 | 36.0 | -9.55 | -2.70 | -11.06 | 479 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.17 | -19.83 | 28 | 21.4 | -11.37 | -2.91 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.22 | -20.78 | 162 | 21.6 | -12.71 | -4.43 | -13.39 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.46 | -21.54 | 3 | 0.0 | -12.45 | -1.26 | -27.46 | 1 |
| 26 | Agent | meta | 75.91 | -24.09 | 386 | 40.4 | -16.07 | -3.35 | -19.41 | 191 |
| 27 | Parabolic SAR · 1h | trend | 74.28 | -25.72 | 339 | 29.8 | -20.13 | -3.33 | -26.56 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.80 | -27.20 | 254 | 40.9 | -20.95 | -3.71 | -21.71 | 132 |
| 29 | Opening range 15m | breakout | 71.96 | -28.04 | 922 | 33.9 | -17.67 | -4.82 | -18.96 | 619 |
| 30 | Keltner breakout · 1h | breakout | 69.81 | -30.18 | 233 | 29.2 | -24.32 | -5.29 | -27.55 | 152 |
| 31 | ADX DI cross · 1h | trend | 69.44 | -30.56 | 384 | 22.9 | -26.84 | -4.30 | -32.25 | 287 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.94 | -6.80 | -21.22 | 62 |
| 33 | Ichimoku · 1h | trend | 68.30 | -31.70 | 167 | 17.4 | -15.49 | -3.85 | -19.26 | 91 |
| 34 | Daily: Momentum burst | daily | 67.52 | -32.48 | 52 | 30.8 | -32.23 | -4.11 | -37.17 | 31 |
| 35 | Bollinger breakout · 1h | breakout | 67.36 | -32.64 | 326 | 28.5 | -23.67 | -4.48 | -29.52 | 201 |
| 36 | Donchian 55/20 · 1h | breakout | 66.49 | -33.51 | 147 | 12.9 | -24.45 | -5.82 | -25.67 | 94 |
| 37 | Supertrend · 1h | trend | 65.10 | -34.90 | 316 | 25.6 | -23.62 | -4.13 | -27.32 | 184 |
| 38 | RSI momentum · 1h | momentum | 64.69 | -35.31 | 284 | 20.8 | -25.75 | -4.73 | -30.30 | 169 |
| 39 | Connors RSI(2) · 1h | reversion | 64.66 | -35.34 | 373 | 38.6 | -16.84 | -9.32 | -17.12 | 124 |
| 40 | MACD zero-line · 1h | trend | 63.19 | -36.81 | 284 | 26.4 | -20.89 | -4.51 | -23.88 | 158 |
| 41 | Donchian 20/10 · 1h | breakout | 62.92 | -37.08 | 287 | 23.7 | -24.96 | -4.60 | -28.84 | 182 |
| 42 | Hold BTC | benchmark | 61.89 | -38.11 | 7 | 14.3 | -41.14 | -4.15 | -49.74 | 1 |
| 43 | Stochastic reversion · 1h | reversion | 61.13 | -38.87 | 653 | 39.7 | -31.93 | -3.03 | -38.43 | 434 |
| 44 | EMA 20/50 cross · 1h | trend | 60.88 | -39.12 | 190 | 11.1 | -22.75 | -5.02 | -24.77 | 110 |
| 45 | Max aggression: 1-day momentum | meta | 60.74 | -39.26 | 51 | 29.4 | -31.32 | -1.01 | -55.29 | 35 |
| 46 | ROC + volume · 1h | momentum | 59.25 | -40.75 | 695 | 29.6 | -30.61 | -4.75 | -36.09 | 305 |
| 47 | Heikin-Ashi · 1h | trend | 59.18 | -40.82 | 831 | 26.6 | -36.94 | -5.58 | -38.15 | 610 |
| 48 | Max aggression: 5-day momentum ⏸ | meta | 57.63 | -42.37 | 40 | 35.0 | -45.33 | -1.51 | -60.88 | 23 |
| 49 | Triple EMA stack · 1h | trend | 57.43 | -42.57 | 270 | 17.0 | -25.12 | -5.16 | -28.14 | 152 |
| 50 | EMA 9/21 cross · 1h | trend | 56.41 | -43.59 | 426 | 16.7 | -24.89 | -3.90 | -30.31 | 253 |
| 51 | OBV trend · 1h | momentum | 54.68 | -45.31 | 531 | 21.5 | -33.56 | -7.43 | -34.84 | 222 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.20 | -8.19 | -58.12 | 611 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.74 | -8.53 | -56.60 | 596 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.58 | -31.91 | -98.58 | 5247 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.42 | -25.94 | -83.61 | 1334 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.04 | -37.41 | -92.04 | 2198 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.29 | -22.86 | -88.32 | 1754 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.10 | -26.47 | -88.12 | 2115 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.35 | -22.00 | -81.40 | 1739 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.21 | -36.69 | -97.21 | 3175 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.32 | -37.23 | -95.32 | 3142 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.22 | -30.80 | -91.23 | 2239 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.54 | -27.46 | -78.64 | 1457 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -46.65 | -99.67 | 6034 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.25 | -4.90 | -45.68 | 456 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.03 | -26.33 | -90.06 | 2324 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.03 | -34.76 | -93.06 | 2948 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.77 | -99.68 | 5641 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.29 | -32.70 | -91.30 | 2072 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.52 | -23.15 | -53.52 | 639 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.78 | -24.26 | -83.80 | 1877 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.70 | -9.46 | -56.70 | 1129 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.44 | -41.83 | -95.44 | 2968 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -26.58 | -3.24 | -30.99 | 202 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.18 | -5.52 | -47.86 | 468 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -47.62 | -99.05 | 4838 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -66.83 | -18.61 | -66.90 | 1205 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.69 | -33.64 | -92.71 | 2577 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -37.05 | -4.06 | -40.00 | 395 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -5.09 | -47.81 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.24 | -26.40 | -80.25 | 1529 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.65 | -47.83 | -99.65 | 6067 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.66 | -28.50 | -92.66 | 2408 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.17 | -23.48 | -87.17 | 1919 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.63 | -28.25 | -91.64 | 2067 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.16 | -42.00 | -98.16 | 3875 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.29 | -39.27 | -90.32 | 2209 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -62.86 | -21.78 | -62.87 | 795 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.98 | -14.95 | -60.51 | 1055 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.04 | -16.15 | -86.05 | 1789 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.12 | -42.22 | -98.13 | 4211 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.88 | -100.49 | -99.88 | 7695 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.96 | -4.99 | -42.91 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -33.53 | -4.06 | -39.31 | 244 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-29T20:55 | Opening range 30m | sell | SQQQ | 20.99 | 0.17 | end-of-day flatten |
| 2026-12-29T20:55 | Opening range 15m | sell | SQQQ | 18.11 | 0.15 | end-of-day flatten |
| 2026-12-29T20:35 | Agent | sell | PLTR | 15.20 | 0.04 | selected signal exited |
| 2026-12-29T20:30 | Stochastic reversion · 1h | buy | BITX | 4.08 | — | entry signal |
| 2026-12-29T20:30 | Stochastic reversion · 1h | sell | TSLA | 4.60 | 0.02 | rebalance down |
| 2026-12-29T20:30 | VWAP reversion · 1h | buy | TSLA | 12.08 | — | entry signal |
| 2026-12-29T20:30 | VWAP reversion · 1h | buy | SOXL | 12.12 | — | entry signal |
| 2026-12-29T20:30 | VWAP reversion · 1h | buy | NVDA | 12.12 | — | entry signal |
| 2026-12-29T20:30 | VWAP reversion · 1h | buy | MSTR | 12.12 | — | entry signal |
| 2026-12-29T20:30 | VWAP reversion · 1h | sell | XRP-USD | 5.91 | -0.07 | rebalance down |
| 2026-12-29T20:30 | VWAP reversion · 1h | sell | ETH-USD | 6.00 | -0.04 | rebalance down |
| 2026-12-29T20:30 | Connors RSI(2) · 1h | buy | TSLA | 12.94 | — | entry |
| 2026-12-29T20:30 | Connors RSI(2) · 1h | buy | AMD | 12.94 | — | entry |
| 2026-12-29T20:30 | Connors RSI(2) · 1h | sell | UPRO | 10.82 | 0.01 | exit signal |
| 2026-12-29T20:30 | Connors RSI(2) · 1h | sell | SPY | 10.81 | 0.02 | exit signal |
| 2026-12-29T20:30 | Connors RSI(2) · 1h | sell | GOOGL | 10.77 | -0.04 | exit signal |
| 2026-12-29T20:30 | OBV trend · 1h | buy | PLTR | 13.62 | — | entry signal |
| 2026-12-29T20:30 | Trend pullback · 1h | buy | SPY | 2.43 | — | entry signal |
| 2026-12-29T20:30 | ADX DI cross · 1h | buy | IWM | 2.87 | — | entry signal |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | UPRO | 4.65 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | SPY | 3.88 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | QQQ | 3.21 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | PLTR | 2.94 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | NVDA | 4.34 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | ETHU | 3.26 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | buy | AMZN | 4.60 | — | rebalance up |
| 2026-12-29T20:30 | Triple EMA stack · 1h | sell | TQQQ | 6.35 | 0.14 | exit signal |
| 2026-12-29T20:30 | Triple EMA stack · 1h | sell | TECL | 3.88 | 0.07 | exit signal |
| 2026-12-29T20:30 | EMA 9/21 cross · 1h | sell | TQQQ | 3.06 | 0.13 | exit signal |
| 2026-12-29T20:20 | Agent | sell | PLTR | 15.20 | 0.01 | rebalance down |
| 2026-12-29T19:45 | Agent | buy | PLTR | 15.17 | — | rebalance up |
| 2026-12-29T19:40 | Agent | buy | PLTR | 15.17 | — | following CCI reversion, Stochastic reversion, Williams %R |
| 2026-12-29T19:40 | Stochastic reversion · 1h | buy | MSFT | 3.23 | — | rebalance up |
| 2026-12-29T19:40 | Stochastic reversion · 1h | buy | GOOGL | 3.48 | — | rebalance up |
| 2026-12-29T19:40 | Stochastic reversion · 1h | sell | ETH-USD | 6.71 | -0.12 | stop-loss |
| 2026-12-29T19:40 | OBV trend · 1h | buy | NVDA | 13.62 | — | entry |
| 2026-12-29T19:40 | OBV trend · 1h | buy | BITX | 13.62 | — | entry |
| 2026-12-29T19:40 | OBV trend · 1h | buy | AMZN | 13.62 | — | entry |
| 2026-12-29T19:35 | Max aggression: 5-day momentum | sell | MSTR | 57.63 | -3.29 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-29T19:30 | Agent | sell | PLTR | 30.24 | -0.16 | selected signal exited |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
