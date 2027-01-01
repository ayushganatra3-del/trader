# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2027-01-01T20:05:05.000135+00:00 · 123364 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.37 (-24.63%)

Closed trades 398, win rate 40.2%, fees £9.59, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.16 | +0.10 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-31 | KOD 12%, UTI 12%, KYMR 12%, BORR 12%, PRLD 12%, TEAM 12%, NESR 12%, DMRA 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-31)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.60 · VIX 17.69 · last follow-through day 2026-11-11

Best bullish scores: PLTR 7.0, TSLA 6.0, AMZN 5.9, META 5.3, SPY 3.2, QQQ 3.0

### AI bees (Jev: typesafe/jev-1.13)

Today: 17739 decisions in 3549 calls, $0.2473 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2027-01-01T20:05 | 0 / 3 / 2 | cash |  |
| Breezy | 2027-01-01T20:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2027-01-01T20:05 | 1 / 4 / 0 | ETH-USD 54% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Supertrend | UPRO | 2.20 | +2.75% | 6 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| Donchian 20/10 | SQQQ | 2.12 | +7.34% | 6 |
| EMA 9/21 cross | SQQQ | 2.00 | +6.41% | 7 |
| MACD zero-line | SQQQ | 1.94 | +5.94% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.66 | 21.66 | 0 | — | 6.54 | 2.31 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.53 | 14.53 | 55 | 43.6 | 14.22 | 3.12 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 43 | 55.8 | -0.14 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -0.84 | -0.08 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 12.86 | 3.72 | -3.64 | 184 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 99.40 | -0.60 | 0 | — | 2.15 | 0.59 | -11.14 | 1 |
| 10 | Copy: Insider buying | copy | 98.88 | -1.12 | 98 | 44.9 | 8.82 | 1.51 | -12.34 | 75 |
| 11 | Hold SPY | benchmark | 98.30 | -1.70 | 0 | — | -5.23 | -1.11 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Agent (rotation) | meta | 94.97 | -5.04 | 421 | 35.9 | 1.34 | 0.49 | -7.58 | 216 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.32 | -5.68 | 0 | — | -5.97 | -1.09 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.67 | -7.33 | 67 | 26.9 | -7.01 | -0.79 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.92 | -13.08 | 38 | 18.4 | -5.21 | -5.04 | -5.79 | 13 |
| 19 | Opening range 30m | breakout | 83.61 | -16.39 | 721 | 36.1 | -5.94 | -1.68 | -11.06 | 450 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -7.70 | -2.01 | -11.85 | 67 |
| 22 | Agent (aggressive) | meta | 80.61 | -19.39 | 185 | 42.7 | -3.62 | -1.13 | -7.24 | 88 |
| 23 | Daily: Bullish score | daily | 80.17 | -19.83 | 28 | 21.4 | -11.22 | -2.96 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.14 | -20.86 | 171 | 21.1 | -11.44 | -4.08 | -12.64 | 61 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.38 | -22.62 | 3 | 0.0 | -9.40 | -0.91 | -23.26 | 1 |
| 26 | Agent | meta | 75.37 | -24.63 | 398 | 40.2 | -15.53 | -3.24 | -18.07 | 203 |
| 27 | Parabolic SAR · 1h | trend | 73.78 | -26.22 | 348 | 29.9 | -19.33 | -3.19 | -26.56 | 198 |
| 28 | VWAP reversion · 1h | reversion | 72.45 | -27.55 | 273 | 40.3 | -23.30 | -4.22 | -24.31 | 137 |
| 29 | Opening range 15m | breakout | 71.43 | -28.57 | 931 | 33.8 | -15.14 | -4.15 | -16.40 | 593 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -20.23 | -2.89 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.59 | -31.41 | 398 | 23.1 | -23.60 | -3.86 | -28.98 | 286 |
| 32 | Volume breakout · 1h | breakout | 68.02 | -31.98 | 294 | 33.7 | -18.37 | -6.46 | -19.72 | 62 |
| 33 | Keltner breakout · 1h | breakout | 67.77 | -32.23 | 244 | 28.7 | -25.29 | -5.53 | -26.54 | 156 |
| 34 | RSI momentum · 1h | momentum | 65.83 | -34.17 | 299 | 22.1 | -26.14 | -4.88 | -30.19 | 170 |
| 35 | Supertrend · 1h | trend | 65.13 | -34.87 | 329 | 27.1 | -22.98 | -3.89 | -26.67 | 186 |
| 36 | Ichimoku · 1h | trend | 63.67 | -36.33 | 177 | 16.9 | -17.78 | -4.12 | -24.01 | 91 |
| 37 | Hold BTC | benchmark | 63.61 | -36.39 | 7 | 14.3 | -36.73 | -3.53 | -49.18 | 1 |
| 38 | Bollinger breakout · 1h | breakout | 63.50 | -36.50 | 344 | 27.6 | -25.41 | -4.83 | -26.37 | 205 |
| 39 | Connors RSI(2) · 1h | reversion | 63.20 | -36.80 | 397 | 38.0 | -18.97 | -10.39 | -19.39 | 139 |
| 40 | Donchian 55/20 · 1h | breakout | 63.15 | -36.85 | 160 | 15.6 | -27.71 | -6.61 | -29.48 | 98 |
| 41 | Max aggression: 1-day momentum | meta | 61.47 | -38.53 | 53 | 30.2 | -30.41 | -0.97 | -55.29 | 36 |
| 42 | MACD zero-line · 1h | trend | 61.35 | -38.65 | 291 | 25.8 | -22.19 | -4.73 | -24.76 | 163 |
| 43 | Donchian 20/10 · 1h | breakout | 60.71 | -39.29 | 299 | 23.4 | -25.79 | -4.80 | -26.58 | 183 |
| 44 | Stochastic reversion · 1h | reversion | 60.22 | -39.78 | 676 | 39.3 | -32.82 | -3.39 | -36.50 | 451 |
| 45 | EMA 20/50 cross · 1h | trend | 59.44 | -40.56 | 204 | 12.3 | -28.75 | -6.54 | -30.17 | 114 |
| 46 | Heikin-Ashi · 1h | trend | 57.89 | -42.12 | 856 | 26.6 | -39.11 | -6.12 | -39.29 | 595 |
| 47 | EMA 9/21 cross · 1h | trend | 56.79 | -43.21 | 443 | 17.8 | -23.61 | -4.15 | -28.19 | 248 |
| 48 | Triple EMA stack · 1h | trend | 56.52 | -43.48 | 282 | 17.0 | -29.55 | -6.36 | -31.47 | 161 |
| 49 | ROC + volume · 1h | momentum | 56.43 | -43.56 | 715 | 29.2 | -30.06 | -4.70 | -33.93 | 310 |
| 50 | Max aggression: 5-day momentum | meta | 55.47 | -44.53 | 42 | 35.7 | -37.16 | -1.08 | -54.73 | 24 |
| 51 | OBV trend · 1h | momentum | 55.05 | -44.95 | 556 | 21.6 | -36.75 | -8.06 | -38.67 | 244 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.41 | -7.77 | -56.48 | 629 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -51.69 | -8.00 | -52.16 | 602 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.57 | -31.67 | -98.57 | 5232 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.16 | -25.90 | -83.16 | 1342 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.39 | -37.73 | -92.39 | 2230 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.40 | -22.95 | -88.40 | 1776 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.07 | -26.50 | -88.07 | 2145 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.02 | -22.71 | -82.02 | 1738 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.34 | -37.08 | -97.34 | 3215 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.51 | -37.71 | -95.51 | 3193 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.92 | -30.98 | -91.92 | 2279 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.95 | -28.02 | -78.95 | 1476 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.63 | -45.35 | -99.63 | 5956 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -44.28 | -6.60 | -48.50 | 460 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.07 | -26.15 | -90.07 | 2335 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.45 | -34.74 | -93.45 | 2954 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.92 | -99.68 | 5673 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.52 | -33.22 | -91.52 | 2101 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.17 | -23.06 | -53.17 | 636 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.89 | -24.60 | -83.89 | 1905 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.52 | -8.96 | -53.58 | 1118 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.28 | -41.92 | -95.28 | 2964 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -29.50 | -3.21 | -36.54 | 188 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.28 | -5.58 | -45.63 | 477 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.98 | -46.96 | -98.98 | 4838 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.51 | -19.51 | -68.51 | 1227 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.71 | -33.66 | -92.71 | 2606 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -32.82 | -3.56 | -39.68 | 413 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.37 | -4.62 | -44.17 | 238 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -80.08 | -25.59 | -80.08 | 1560 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.61 | -47.30 | -99.62 | 6050 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.43 | -27.93 | -92.45 | 2391 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.49 | -22.95 | -86.51 | 1947 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.30 | -28.07 | -91.31 | 2078 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.91 | -40.52 | -97.91 | 3832 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.99 | -36.20 | -89.99 | 2215 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.49 | -21.66 | -63.49 | 810 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.00 | -14.72 | -60.00 | 1065 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.88 | -16.02 | -85.97 | 1861 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.93 | -42.23 | -97.93 | 4212 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -101.46 | -99.89 | 7688 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.46 | -5.54 | -39.50 | 192 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -36.01 | -4.64 | -40.92 | 243 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2027-01-01T18:00 | Heikin-Ashi · 1h | buy | XRP-USD | 14.49 | — | entry signal |
| 2027-01-01T17:11 | MACD zero-line · 1h | buy | XRP-USD | 3.08 | — | entry |
| 2027-01-01T17:11 | MACD zero-line · 1h | sell | ETH-USD | 3.08 | -0.01 | rebalance down |
| 2027-01-01T16:00 | Trend pullback · 1h | buy | SOL-USD | 19.80 | — | entry signal |
| 2027-01-01T15:00 | Donchian 55/20 · 1h | sell | BTC-USD | 12.66 | -0.21 | exit signal |
| 2027-01-01T15:00 | ROC + volume · 1h | buy | ETH-USD | 2.09 | — | entry signal |
| 2027-01-01T15:00 | Heikin-Ashi · 1h | sell | XRP-USD | 14.44 | -0.10 | exit signal |
| 2027-01-01T15:00 | Heikin-Ashi · 1h | sell | ETH-USD | 14.48 | -0.02 | exit signal |
| 2027-01-01T15:00 | ADX DI cross · 1h | sell | XRP-USD | 16.72 | -0.18 | exit signal |
| 2027-01-01T14:35 | Bollinger breakout · 1h | buy | SOL-USD | 5.37 | — | rebalance up |
| 2027-01-01T14:35 | Bollinger breakout · 1h | sell | XRP-USD | 2.55 | -0.05 | stop-loss |
| 2027-01-01T14:35 | Bollinger breakout · 1h | sell | ETH-USD | 10.48 | -0.18 | stop-loss |
| 2027-01-01T14:35 | Bollinger breakout · 1h | sell | DOGE-USD | 10.45 | -0.21 | stop-loss |
| 2027-01-01T14:35 | Heikin-Ashi · 1h | buy | ETH-USD | 2.90 | — | rebalance up |
| 2027-01-01T13:00 | Heikin-Ashi · 1h | buy | XRP-USD | 2.92 | — | rebalance up |
| 2027-01-01T13:00 | Heikin-Ashi · 1h | sell | SOL-USD | 11.64 | 0.01 | exit signal |
| 2027-01-01T13:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 8.75 | -0.06 | exit signal |
| 2027-01-01T13:00 | Heikin-Ashi · 1h | sell | BTC-USD | 14.45 | -0.09 | exit signal |
| 2027-01-01T12:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 8.81 | — | entry signal |
| 2027-01-01T12:00 | Heikin-Ashi · 1h | sell | XRP-USD | 2.92 | 0.01 | rebalance down |
| 2027-01-01T12:00 | Heikin-Ashi · 1h | sell | SOL-USD | 2.91 | 0.00 | rebalance down |
| 2027-01-01T12:00 | Heikin-Ashi · 1h | sell | ETH-USD | 2.95 | 0.01 | rebalance down |
| 2027-01-01T11:00 | Bollinger breakout · 1h | buy | XRP-USD | 2.60 | — | entry signal |
| 2027-01-01T11:00 | Bollinger breakout · 1h | buy | SOL-USD | 10.66 | — | entry signal |
| 2027-01-01T11:00 | Bollinger breakout · 1h | buy | ETH-USD | 10.66 | — | entry signal |
| 2027-01-01T11:00 | Bollinger breakout · 1h | buy | DOGE-USD | 10.66 | — | entry signal |
| 2027-01-01T11:00 | MACD zero-line · 1h | buy | SOL-USD | 14.97 | — | entry signal |
| 2027-01-01T11:00 | MACD zero-line · 1h | buy | ETH-USD | 15.39 | — | entry signal |
| 2027-01-01T11:00 | Triple EMA stack · 1h | buy | ETH-USD | 3.03 | — | entry signal |
| 2027-01-01T11:00 | Triple EMA stack · 1h | sell | SOL-USD | 2.84 | -0.00 | rebalance down |
| 2027-01-01T10:00 | Stochastic reversion · 1h | sell | ETH-USD | 2.18 | 0.03 | exit signal |
| 2027-01-01T10:00 | OBV trend · 1h | buy | SOL-USD | 5.41 | — | entry signal |
| 2027-01-01T10:00 | ADX DI cross · 1h | buy | XRP-USD | 16.90 | — | entry signal |
| 2027-01-01T10:00 | Triple EMA stack · 1h | buy | SOL-USD | 14.14 | — | entry signal |
| 2027-01-01T10:00 | EMA 20/50 cross · 1h | buy | SOL-USD | 14.86 | — | entry signal |
| 2027-01-01T09:00 | Stochastic reversion · 1h | sell | SOL-USD | 2.43 | -0.01 | exit signal |
| 2027-01-01T09:00 | Heikin-Ashi · 1h | buy | XRP-USD | 14.54 | — | entry signal |
| 2027-01-01T09:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.54 | — | entry signal |
| 2027-01-01T09:00 | Heikin-Ashi · 1h | buy | BTC-USD | 14.54 | — | entry signal |
| 2027-01-01T08:00 | Heikin-Ashi · 1h | buy | ETH-USD | 14.55 | — | entry signal |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
