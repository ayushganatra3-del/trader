# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-30T02:31:05.000115+00:00 · 119482 ticks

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
| Copy: Insider buying | 2026-12-29 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, PRLD 12%, TEAM 12%, DMRA 12%, CMCT 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-29)

**Correction** since 2026-11-13 · level correction · 2 distribution days in 25 sessions · timing exposure 0% · VXN 21.71 · VIX 15.55 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, PLTR 6.1, AMZN 6.0, TSLA 5.4, SPY 5.3, QQQ 5.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 2265 decisions in 453 calls, $0.0316 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-30T02:31 | 2 / 3 / 0 | cash |  |
| Breezy | 2026-12-30T02:31 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-30T02:31 | 2 / 3 / 0 | ETH-USD 76% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.90 | 21.90 | 0 | — | 8.38 | 3.00 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.18 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.67 | 4.67 | 41 | 53.7 | -0.13 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.77 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.96 | 2.96 | 317 | 36.3 | 11.90 | 3.42 | -3.77 | 195 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 101.46 | 1.46 | 0 | — | 1.27 | 0.40 | -11.14 | 1 |
| 7 | Copy: Insider buying | copy | 101.42 | 1.42 | 96 | 45.8 | 16.24 | 2.51 | -12.34 | 74 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 4.54 | 1.17 | -4.17 | 22 |
| 11 | Hold SPY | benchmark | 99.62 | -0.38 | 0 | — | -4.43 | -0.89 | -10.64 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 259 | 34.7 | -5.48 | -5.11 | -6.43 | 36 |
| 13 | Agent (rotation) | meta | 95.46 | -4.54 | 412 | 36.4 | 6.27 | 1.74 | -7.47 | 205 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.28 | -4.72 | 0 | — | -6.50 | -1.20 | -13.48 | 1 |
| 15 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.68 | -8.32 | 65 | 26.2 | -11.10 | -1.11 | -27.00 | 42 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -4.91 | -5.02 | -5.30 | 12 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 84.31 | -15.69 | 119 | 26.1 | -7.11 | -1.87 | -12.57 | 65 |
| 20 | Opening range 30m | breakout | 83.40 | -16.60 | 717 | 36.0 | -9.54 | -2.16 | -11.06 | 479 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.63 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 28 | 21.4 | -11.37 | -3.14 | -14.82 | 16 |
| 24 | Trend pullback · 1h | trend | 79.26 | -20.74 | 162 | 21.6 | -12.71 | -4.43 | -13.39 | 57 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.49 | -21.51 | 3 | 0.0 | -12.45 | -1.21 | -27.46 | 1 |
| 26 | Agent | meta | 75.91 | -24.09 | 386 | 40.4 | -16.33 | -3.40 | -19.41 | 194 |
| 27 | Parabolic SAR · 1h | trend | 74.29 | -25.71 | 339 | 29.8 | -19.95 | -3.29 | -26.56 | 196 |
| 28 | VWAP reversion · 1h | reversion | 72.87 | -27.13 | 256 | 40.6 | -20.11 | -3.47 | -21.71 | 130 |
| 29 | Opening range 15m | breakout | 71.96 | -28.04 | 922 | 33.9 | -17.67 | -4.44 | -18.96 | 619 |
| 30 | Keltner breakout · 1h | breakout | 69.81 | -30.18 | 233 | 29.2 | -24.32 | -5.29 | -27.55 | 152 |
| 31 | ADX DI cross · 1h | trend | 69.47 | -30.53 | 384 | 22.9 | -27.17 | -4.36 | -32.25 | 289 |
| 32 | Volume breakout · 1h | breakout | 68.89 | -31.11 | 290 | 33.8 | -19.94 | -6.80 | -21.22 | 62 |
| 33 | Ichimoku · 1h | trend | 68.32 | -31.68 | 167 | 17.4 | -15.49 | -3.85 | -19.26 | 91 |
| 34 | Daily: Momentum burst | daily | 67.53 | -32.47 | 52 | 30.8 | -32.23 | -4.12 | -37.17 | 31 |
| 35 | Bollinger breakout · 1h | breakout | 67.36 | -32.64 | 326 | 28.5 | -23.67 | -4.48 | -29.52 | 201 |
| 36 | Donchian 55/20 · 1h | breakout | 66.52 | -33.48 | 147 | 12.9 | -24.45 | -5.82 | -25.67 | 94 |
| 37 | Supertrend · 1h | trend | 65.15 | -34.85 | 316 | 25.6 | -23.55 | -4.12 | -27.32 | 184 |
| 38 | RSI momentum · 1h | momentum | 64.71 | -35.29 | 284 | 20.8 | -25.75 | -4.73 | -30.30 | 169 |
| 39 | Connors RSI(2) · 1h | reversion | 64.68 | -35.32 | 373 | 38.6 | -16.84 | -9.32 | -17.12 | 124 |
| 40 | MACD zero-line · 1h | trend | 63.19 | -36.81 | 284 | 26.4 | -21.14 | -4.57 | -23.88 | 159 |
| 41 | Donchian 20/10 · 1h | breakout | 62.94 | -37.06 | 287 | 23.7 | -24.96 | -4.60 | -28.84 | 182 |
| 42 | Hold BTC | benchmark | 62.44 | -37.56 | 7 | 14.3 | -39.52 | -3.73 | -49.74 | 1 |
| 43 | Stochastic reversion · 1h | reversion | 61.30 | -38.70 | 653 | 39.7 | -31.99 | -2.93 | -38.43 | 433 |
| 44 | EMA 20/50 cross · 1h | trend | 60.90 | -39.10 | 190 | 11.1 | -22.72 | -5.02 | -24.77 | 110 |
| 45 | Max aggression: 1-day momentum | meta | 60.78 | -39.22 | 51 | 29.4 | -31.31 | -1.01 | -55.29 | 35 |
| 46 | ROC + volume · 1h | momentum | 59.25 | -40.75 | 695 | 29.6 | -29.01 | -4.46 | -34.93 | 307 |
| 47 | Heikin-Ashi · 1h | trend | 59.10 | -40.90 | 832 | 26.6 | -36.94 | -5.42 | -37.87 | 611 |
| 48 | Max aggression: 5-day momentum | meta | 57.63 | -42.37 | 40 | 35.0 | -45.33 | -1.51 | -60.88 | 23 |
| 49 | Triple EMA stack · 1h | trend | 57.45 | -42.55 | 270 | 17.0 | -24.84 | -5.11 | -28.14 | 152 |
| 50 | EMA 9/21 cross · 1h | trend | 56.42 | -43.58 | 426 | 16.7 | -24.87 | -3.89 | -30.31 | 253 |
| 51 | OBV trend · 1h | momentum | 54.71 | -45.29 | 531 | 21.5 | -33.87 | -7.51 | -35.05 | 229 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.04 | -8.11 | -58.12 | 612 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.68 | -8.30 | -56.55 | 597 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.62 | -31.39 | -98.62 | 5286 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.26 | -25.31 | -83.66 | 1335 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.23 | -37.42 | -92.25 | 2214 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.29 | -22.65 | -88.45 | 1755 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.13 | -26.06 | -88.15 | 2117 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -81.16 | -21.72 | -81.19 | 1734 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.25 | -36.20 | -97.27 | 3185 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.33 | -36.23 | -95.35 | 3180 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.25 | -30.98 | -91.26 | 2248 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.93 | -27.63 | -79.08 | 1469 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.65 | -43.92 | -99.66 | 6021 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.43 | -4.93 | -45.68 | 459 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.13 | -25.84 | -90.18 | 2330 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.86 | -33.67 | -92.87 | 2932 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.69 | -48.66 | -99.69 | 5652 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.30 | -32.21 | -91.33 | 2070 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.60 | -23.01 | -53.67 | 640 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.71 | -23.61 | -83.73 | 1886 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.93 | -9.24 | -55.38 | 1127 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.57 | -41.75 | -95.57 | 2985 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.65 | -3.53 | -37.82 | 197 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.07 | -5.50 | -47.86 | 470 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -45.12 | -99.03 | 4840 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.39 | -18.25 | -67.51 | 1216 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.79 | -32.71 | -92.81 | 2586 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -34.86 | -3.70 | -39.68 | 392 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.17 | -5.09 | -47.81 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.37 | -25.55 | -80.37 | 1533 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.64 | -45.38 | -99.64 | 6063 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.63 | -27.54 | -92.63 | 2405 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.90 | -22.73 | -86.94 | 1913 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.60 | -27.34 | -91.62 | 2073 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.11 | -40.07 | -98.11 | 3868 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.27 | -37.39 | -90.27 | 2207 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -62.97 | -21.31 | -62.98 | 797 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.42 | -14.96 | -60.85 | 1061 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.81 | -15.72 | -85.89 | 1775 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.02 | -40.49 | -98.02 | 4193 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -87.16 | -99.89 | 7703 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.51 | -4.91 | -42.91 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -34.48 | -4.02 | -39.31 | 240 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-30T02:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 14.66 | -0.13 | exit signal |
| 2026-12-30T01:00 | VWAP reversion · 1h | sell | XRP-USD | 12.13 | -0.08 | exit signal |
| 2026-12-30T01:00 | VWAP reversion · 1h | sell | ETH-USD | 12.14 | -0.01 | exit signal |
| 2026-12-30T00:00 | Heikin-Ashi · 1h | buy | XRP-USD | 14.78 | — | entry signal |
| 2026-12-30T00:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.78 | — | entry signal |
| 2026-12-29T23:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 14.79 | — | entry signal |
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

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
