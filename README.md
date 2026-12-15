# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T19:05:05.000133+00:00 · 99092 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.79 (-25.21%)

Closed trades 344, win rate 39.0%, fees £8.64, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-15 | UTI 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12%, BPRE 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-14)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.72 · VIX 24.61 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.2, META 5.4, PLTR 4.6, QQQ 0.7, LABU 0.6, ETHU 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 37488 decisions in 3402 calls, $0.4680 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T19:05 | 4 / 16 / 10 | cash |  |
| Breezy | 2026-12-15T19:05 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-15T19:05 | 4 / 26 / 0 | ETHU 74% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| CCI reversion | SQQQ | 1.96 | +7.17% | 10 |
| VWAP reversion | BITX | 1.74 | +3.29% | 4 |
| Candlestick reversal | SQQQ | 1.65 | +9.21% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 112.86 | 12.86 | 0 | — | 3.67 | 1.26 | -7.18 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 1.53 | 0.42 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 10.75 | 3.28 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.04 | -0.96 | 0 | — | -4.31 | -0.96 | -8.82 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.24 | -2.76 | 0 | — | -2.27 | -0.32 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 96.08 | -3.92 | 82 | 45.1 | -0.27 | 0.14 | -13.58 | 64 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -3.27 | -3.12 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 92.61 | -7.39 | 0 | — | -9.91 | -2.44 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.10 | -8.90 | 343 | 32.1 | -3.79 | -1.01 | -8.94 | 250 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.66 | -7.25 | -8.66 | 45 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.75 | -10.25 | 55 | 23.6 | -12.11 | -1.58 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 88.84 | -11.16 | 0 | — | -12.31 | -2.50 | -14.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.19 | -11.21 | 19 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -9.52 | -3.07 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.57 | -14.43 | 601 | 34.9 | -2.65 | -0.67 | -10.11 | 499 |
| 20 | Trend pullback · 1h | trend | 85.52 | -14.48 | 133 | 21.8 | -8.75 | -6.74 | -10.67 | 21 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -15.19 | -5.44 | -15.19 | 60 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -15.15 | -3.96 | -16.35 | 19 |
| 25 | Opening range 15m | breakout | 74.99 | -25.01 | 789 | 32.4 | -13.53 | -3.51 | -17.90 | 651 |
| 26 | Agent | meta | 74.79 | -25.21 | 344 | 39.0 | -18.61 | -3.87 | -23.45 | 209 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -21.54 | -3.72 | -24.06 | 144 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.26 | -8.41 | -19.37 | 52 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.61 | -28.39 | 3 | 0.0 | -15.00 | -1.53 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.29 | -30.71 | 286 | 29.0 | -29.46 | -6.17 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.20 | -31.80 | 120 | 13.3 | -31.56 | -7.94 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.17 | -6.69 | -29.85 | 137 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.88 | -6.59 | -27.03 | 98 |
| 35 | Max aggression: 1-day momentum | meta | 65.56 | -34.44 | 43 | 27.9 | -57.99 | -3.49 | -61.17 | 35 |
| 36 | Daily: Momentum burst | daily | 65.40 | -34.60 | 40 | 15.0 | -36.74 | -4.98 | -37.87 | 32 |
| 37 | ADX DI cross · 1h | trend | 65.30 | -34.70 | 342 | 20.5 | -42.78 | -7.58 | -43.07 | 292 |
| 38 | Max aggression: 5-day momentum | meta | 63.53 | -36.47 | 34 | 35.3 | -65.25 | -3.35 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.98 | -37.02 | 272 | 21.7 | -35.85 | -6.20 | -38.06 | 199 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -36.29 | -9.00 | -37.08 | 194 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -33.20 | -7.85 | -33.20 | 176 |
| 42 | RSI momentum · 1h | momentum | 59.64 | -40.36 | 250 | 16.8 | -38.33 | -7.81 | -38.71 | 176 |
| 43 | EMA 20/50 cross · 1h | trend | 58.85 | -41.15 | 172 | 9.9 | -40.57 | -8.65 | -40.75 | 116 |
| 44 | Donchian 20/10 · 1h | breakout | 58.66 | -41.34 | 236 | 19.5 | -38.21 | -7.46 | -38.84 | 179 |
| 45 | Stochastic reversion · 1h | reversion | 58.33 | -41.67 | 561 | 36.0 | -37.42 | -3.88 | -39.42 | 437 |
| 46 | Hold BTC | benchmark | 57.97 | -42.03 | 7 | 14.3 | -44.72 | -5.05 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.29 | -43.71 | 726 | 24.5 | -43.29 | -7.51 | -43.58 | 611 |
| 48 | Triple EMA stack · 1h | trend | 55.51 | -44.49 | 225 | 13.8 | -39.16 | -8.28 | -39.32 | 151 |
| 49 | OBV trend · 1h | momentum | 54.37 | -45.63 | 438 | 18.9 | -46.21 | -9.63 | -46.38 | 208 |
| 50 | ROC + volume · 1h | momentum | 53.84 | -46.16 | 573 | 26.9 | -41.26 | -7.41 | -41.52 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 53.17 | -46.83 | 380 | 13.4 | -39.95 | -7.70 | -41.25 | 286 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.12 | -9.99 | -61.37 | 663 |
| 53 | MFI reversion · 1h | reversion | 50.83 | -49.17 | 701 | 32.5 | -36.75 | -5.26 | -41.02 | 188 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.40 | -9.25 | -55.99 | 594 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.16 | -39.88 | -99.16 | 5450 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.78 | -29.67 | -83.82 | 1377 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.08 | -39.90 | -93.10 | 2296 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.25 | -26.37 | -90.32 | 1837 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.57 | -30.48 | -89.61 | 2149 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.93 | -25.03 | -85.03 | 1757 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.78 | -42.60 | -97.79 | 3309 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.97 | -41.18 | -95.98 | 3189 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.06 | -31.96 | -92.08 | 2077 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.93 | -28.52 | -79.13 | 1492 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -53.99 | -99.74 | 6200 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.14 | -8.49 | -54.51 | 496 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.53 | -32.15 | -92.57 | 2412 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.40 | -33.96 | -93.40 | 2955 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.20 | -99.78 | 5824 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.31 | -36.76 | -92.32 | 2122 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.98 | -18.44 | -51.33 | 633 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.85 | -24.08 | -82.94 | 1776 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.98 | -11.51 | -59.06 | 1154 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.81 | -48.39 | -96.82 | 3047 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -39.63 | -4.33 | -42.01 | 256 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.62 | -7.09 | -46.93 | 474 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.58 | -99.24 | 5066 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.52 | -21.53 | -70.59 | 1192 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.34 | -37.88 | -94.35 | 2616 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.94 | -4.69 | -40.84 | 430 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.86 | -5.05 | -45.76 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.28 | -28.52 | -82.46 | 1534 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.88 | -99.76 | 6359 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.17 | -29.33 | -93.19 | 2530 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.18 | -20.88 | -86.72 | 1999 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.81 | -29.22 | -91.84 | 2104 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -47.87 | -98.40 | 4007 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.69 | -41.59 | -90.69 | 2206 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.00 | -28.12 | -67.13 | 767 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.85 | -19.75 | -67.28 | 1072 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.74 | -16.70 | -86.75 | 1867 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -45.08 | -98.27 | 4399 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -91.57 | -99.91 | 7849 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.46 | -5.07 | -41.68 | 268 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-15T19:00 | ROC + volume · 1h | buy | SOL-USD | 8.16 | — | entry signal |
| 2026-12-15T19:00 | ROC + volume · 1h | buy | ETH-USD | 10.78 | — | entry signal |
| 2026-12-15T19:00 | ROC + volume · 1h | sell | TSLA | 2.73 | 0.01 | rebalance down |
| 2026-12-15T19:00 | ROC + volume · 1h | sell | SQQQ | 2.87 | 0.03 | rebalance down |
| 2026-12-15T19:00 | ADX DI cross · 1h | buy | XRP-USD | 15.82 | — | entry signal |
| 2026-12-15T19:00 | ADX DI cross · 1h | buy | ETH-USD | 16.34 | — | entry signal |
| 2026-12-15T18:45 | MFI reversion · 1h | buy | COIN | 3.98 | — | entry |
| 2026-12-15T18:40 | Agent (rotation) | sell | LOMA | 4.38 | -0.09 | selected signal exited |
| 2026-12-15T18:40 | Copy: Insider buying | buy | GLXY | 1.23 | — | rebalance up |
| 2026-12-15T18:40 | Copy: Insider buying | buy | BPRE | 10.80 | — | rebalance up |
| 2026-12-15T18:40 | Copy: Insider buying | sell | LOMA | 12.03 | -0.26 | target is flat |
| 2026-12-15T18:40 | MFI reversion · 1h | buy | SQQQ | 3.42 | — | rebalance up |
| 2026-12-15T18:40 | MFI reversion · 1h | sell | TSLA | 6.35 | -0.06 | target is flat |
| 2026-12-15T18:40 | MFI reversion · 1h | sell | TNA | 1.05 | -0.00 | target is flat |
| 2026-12-15T18:35 | Agent | sell | SQQQ | 15.07 | 0.14 | selected signal exited |
| 2026-12-15T18:30 | MFI reversion · 1h | buy | TNA | 1.06 | — | entry signal |
| 2026-12-15T18:30 | MFI reversion · 1h | buy | MSTR | 6.36 | — | entry signal |
| 2026-12-15T18:30 | MFI reversion · 1h | sell | TSLA | 3.70 | -0.03 | rebalance down |
| 2026-12-15T18:30 | MFI reversion · 1h | sell | GOOGL | 3.72 | -0.07 | rebalance down |
| 2026-12-15T18:30 | OBV trend · 1h | sell | META | 13.57 | -0.07 | exit signal |
| 2026-12-15T18:30 | RSI momentum · 1h | buy | SQQQ | 14.89 | — | entry signal |
| 2026-12-15T18:30 | Heikin-Ashi · 1h | sell | META | 14.00 | -0.15 | exit signal |
| 2026-12-15T18:30 | Opening range 30m | sell | SQQQ | 4.32 | 0.01 | rebalance down |
| 2026-12-15T18:15 | Agent | buy | SQQQ | 14.93 | — | following Z-score reversion, RSI(14) reversion, CCI reversion, Candlestick reversal |
| 2026-12-15T18:15 | MFI reversion · 1h | buy | SQQQ | 4.99 | — | entry |
| 2026-12-15T18:05 | Opening range 30m | buy | ETHU | 12.98 | — | entry signal |
| 2026-12-15T18:05 | Opening range 30m | buy | BITX | 17.14 | — | entry signal |
| 2026-12-15T18:05 | Opening range 30m | buy | AMD | 17.14 | — | entry signal |
| 2026-12-15T18:05 | Opening range 30m | sell | PLTR | 4.42 | 0.03 | rebalance down |
| 2026-12-15T18:05 | Opening range 15m | buy | BITX | 15.02 | — | entry signal |
| 2026-12-15T18:05 | Opening range 15m | buy | AMD | 15.02 | — | entry signal |
| 2026-12-15T18:05 | Opening range 15m | sell | SQQQ | 3.89 | 0.01 | rebalance down |
| 2026-12-15T18:05 | Opening range 15m | sell | PLTR | 3.84 | 0.03 | rebalance down |
| 2026-12-15T18:05 | Opening range 15m | sell | ETHU | 3.94 | 0.04 | rebalance down |
| 2026-12-15T17:55 | Agent | sell | MSTR | 14.98 | 0.06 | selected signal exited |
| 2026-12-15T17:50 | Opening range 15m | buy | ETHU | 18.74 | — | entry signal |
| 2026-12-15T17:40 | Agent | sell | SQQQ | 14.98 | 0.13 | selected signal exited |
| 2026-12-15T17:35 | Agent | buy | MSTR | 14.92 | — | following MFI reversion |
| 2026-12-15T17:30 | Heikin-Ashi · 1h | buy | PLTR | 14.13 | — | entry signal |
| 2026-12-15T17:25 | Agent | sell | SQQQ | 14.92 | 0.04 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 19:05:05.000133+00:00 -> 2026-12-15 19:15:05.000133+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
