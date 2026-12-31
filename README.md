# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T21:25:05.000154+00:00 · 122031 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.36 (-24.64%)

Closed trades 398, win rate 40.2%, fees £9.59, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.15 | +0.09 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, KYMR 12%, PRLD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-31)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.63 · VIX 17.74 · last follow-through day 2026-11-11

Best bullish scores: PLTR 7.0, TSLA 6.0, AMZN 5.9, META 5.3, SPY 3.2, QQQ 3.0

### AI bees (Jev: typesafe/jev-1.13)

Today: 48057 decisions in 3822 calls, $0.5923 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T21:25 | 3 / 1 / 1 | SOL-USD 18%, ETH-USD 15% |  |
| Breezy | 2026-12-31T21:25 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-31T21:25 | 4 / 1 / 0 | ETH-USD 75% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| Stochastic reversion · 1h | MSFT | 2.08 | +2.67% | 3 |
| Bollinger reversion | ETHU | 1.98 | +2.81% | 10 |
| RSI(14) reversion | ETHU | 1.94 | +3.33% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.45 | 21.45 | 0 | — | 6.42 | 2.27 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.53 | 14.53 | 55 | 43.6 | 14.22 | 3.12 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 43 | 55.8 | -0.16 | 0.18 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -0.84 | -0.08 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 12.83 | 3.71 | -3.64 | 184 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 99.25 | -0.75 | 0 | — | 2.06 | 0.57 | -11.14 | 1 |
| 10 | Copy: Insider buying | copy | 99.10 | -0.90 | 98 | 44.9 | 14.06 | 2.20 | -12.34 | 76 |
| 11 | Hold SPY | benchmark | 98.25 | -1.75 | 0 | — | -5.22 | -1.11 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Agent (rotation) | meta | 94.97 | -5.04 | 421 | 35.9 | 3.61 | 1.13 | -7.58 | 216 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.24 | -5.76 | 0 | — | -6.00 | -1.09 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.67 | -7.33 | 67 | 26.9 | -7.01 | -0.79 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.92 | -13.08 | 38 | 18.4 | -5.24 | -5.05 | -5.81 | 13 |
| 19 | Opening range 30m | breakout | 83.61 | -16.39 | 721 | 36.1 | -5.95 | -1.68 | -11.06 | 450 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.30 | -2.18 | -11.85 | 69 |
| 22 | Agent (aggressive) | meta | 80.61 | -19.39 | 185 | 42.7 | -4.05 | -1.28 | -7.24 | 93 |
| 23 | Daily: Bullish score | daily | 80.13 | -19.88 | 28 | 21.4 | -11.22 | -2.96 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.04 | -20.95 | 171 | 21.1 | -11.53 | -4.12 | -12.64 | 59 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.33 | -22.67 | 3 | 0.0 | -9.40 | -0.91 | -23.26 | 1 |
| 26 | Agent | meta | 75.36 | -24.64 | 398 | 40.2 | -15.83 | -3.31 | -18.17 | 209 |
| 27 | Parabolic SAR · 1h | trend | 73.74 | -26.26 | 348 | 29.9 | -20.11 | -3.35 | -26.56 | 200 |
| 28 | VWAP reversion · 1h | reversion | 72.56 | -27.44 | 271 | 40.2 | -23.05 | -4.18 | -24.16 | 148 |
| 29 | Opening range 15m | breakout | 71.43 | -28.57 | 931 | 33.8 | -15.15 | -4.15 | -16.40 | 593 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -20.23 | -2.89 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.84 | -31.16 | 396 | 23.2 | -22.95 | -3.73 | -28.98 | 282 |
| 32 | Volume breakout · 1h | breakout | 68.01 | -31.99 | 294 | 33.7 | -17.94 | -6.28 | -19.30 | 61 |
| 33 | Keltner breakout · 1h | breakout | 67.77 | -32.23 | 244 | 28.7 | -25.55 | -5.60 | -26.54 | 157 |
| 34 | RSI momentum · 1h | momentum | 65.80 | -34.20 | 299 | 22.1 | -27.33 | -5.14 | -30.43 | 174 |
| 35 | Supertrend · 1h | trend | 65.10 | -34.90 | 329 | 27.1 | -22.97 | -3.89 | -26.67 | 186 |
| 36 | Hold BTC | benchmark | 64.02 | -35.98 | 7 | 14.3 | -35.81 | -3.44 | -49.18 | 1 |
| 37 | Bollinger breakout · 1h | breakout | 63.94 | -36.06 | 341 | 27.9 | -24.96 | -4.73 | -26.58 | 203 |
| 38 | Ichimoku · 1h | trend | 63.67 | -36.33 | 177 | 16.9 | -18.25 | -4.24 | -24.01 | 94 |
| 39 | Donchian 55/20 · 1h | breakout | 63.30 | -36.70 | 159 | 15.7 | -27.47 | -6.54 | -29.48 | 98 |
| 40 | Connors RSI(2) · 1h | reversion | 63.20 | -36.80 | 397 | 38.0 | -18.97 | -10.39 | -19.39 | 139 |
| 41 | MACD zero-line · 1h | trend | 61.54 | -38.46 | 291 | 25.8 | -22.60 | -4.82 | -24.58 | 162 |
| 42 | Max aggression: 1-day momentum | meta | 61.43 | -38.57 | 53 | 30.2 | -30.35 | -0.96 | -55.29 | 35 |
| 43 | Donchian 20/10 · 1h | breakout | 60.69 | -39.31 | 299 | 23.4 | -25.85 | -4.82 | -26.58 | 184 |
| 44 | Stochastic reversion · 1h | reversion | 60.19 | -39.81 | 673 | 39.2 | -32.83 | -3.39 | -36.50 | 451 |
| 45 | EMA 20/50 cross · 1h | trend | 59.48 | -40.52 | 203 | 12.3 | -29.31 | -6.68 | -30.23 | 115 |
| 46 | Heikin-Ashi · 1h | trend | 58.34 | -41.66 | 850 | 26.7 | -39.02 | -6.10 | -39.21 | 593 |
| 47 | EMA 9/21 cross · 1h | trend | 56.76 | -43.24 | 443 | 17.8 | -23.54 | -4.14 | -28.19 | 245 |
| 48 | Triple EMA stack · 1h | trend | 56.54 | -43.46 | 282 | 17.0 | -30.95 | -6.70 | -31.47 | 165 |
| 49 | ROC + volume · 1h | momentum | 56.41 | -43.59 | 715 | 29.2 | -29.61 | -4.63 | -33.93 | 305 |
| 50 | Max aggression: 5-day momentum ⏸ | meta | 55.47 | -44.53 | 42 | 35.7 | -37.07 | -1.07 | -54.73 | 23 |
| 51 | OBV trend · 1h | momentum | 55.03 | -44.97 | 556 | 21.6 | -37.97 | -8.31 | -38.71 | 246 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.70 | -7.84 | -56.48 | 630 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -51.90 | -8.05 | -52.31 | 598 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.60 | -31.99 | -98.60 | 5245 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.92 | -25.52 | -83.07 | 1337 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.36 | -37.49 | -92.41 | 2231 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.31 | -22.85 | -88.40 | 1772 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.06 | -26.35 | -88.24 | 2147 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.85 | -23.14 | -82.86 | 1766 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.30 | -36.91 | -97.32 | 3210 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.54 | -37.32 | -95.55 | 3185 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.55 | -30.21 | -91.55 | 2252 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.24 | -28.20 | -79.35 | 1485 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.64 | -46.52 | -99.64 | 5972 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -45.12 | -6.78 | -48.50 | 462 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.86 | -25.97 | -89.98 | 2328 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.52 | -35.51 | -93.53 | 2965 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.99 | -99.68 | 5672 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.40 | -32.98 | -91.47 | 2095 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.71 | -23.24 | -53.71 | 641 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.55 | -24.14 | -83.57 | 1887 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.37 | -9.15 | -54.47 | 1120 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.42 | -42.25 | -95.43 | 2976 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.94 | -4.96 | -40.71 | 191 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.72 | -5.67 | -45.63 | 473 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -47.63 | -99.00 | 4845 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.39 | -19.50 | -68.47 | 1225 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.67 | -33.55 | -92.70 | 2604 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -32.84 | -3.57 | -39.68 | 412 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.46 | -4.64 | -44.17 | 240 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.66 | -25.32 | -80.28 | 1550 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.62 | -47.88 | -99.62 | 6056 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.61 | -28.53 | -92.63 | 2402 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.55 | -23.06 | -86.63 | 1945 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.15 | -27.84 | -91.24 | 2055 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.97 | -41.61 | -97.98 | 3846 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.76 | -35.79 | -89.94 | 2199 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.30 | -21.58 | -63.47 | 809 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.49 | -14.49 | -60.05 | 1062 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.96 | -16.14 | -86.13 | 1865 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.97 | -42.76 | -97.97 | 4215 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -101.19 | -99.89 | 7702 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -35.77 | -5.40 | -39.50 | 191 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -35.85 | -4.61 | -40.92 | 244 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T20:55 | Agent (rotation) | sell | SQQQ | 31.85 | 0.30 | selected signal exited |
| 2026-12-31T20:55 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | SQQQ | 114.53 | 1.06 | target is flat |
| 2026-12-31T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | SQQQ | 105.24 | 0.00 | target is flat |
| 2026-12-31T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | SQQQ | 86.92 | 0.25 | target is flat |
| 2026-12-31T20:55 | Day trade: ORB 5m · TQQQ/SQQQ | sell | SQQQ | 92.67 | 1.84 | target is flat |
| 2026-12-31T20:55 | Agent (aggressive) | sell | TSLA | 40.42 | 0.23 | selected signal exited |
| 2026-12-31T20:55 | Agent | sell | TSLA | 15.13 | 0.09 | selected signal exited |
| 2026-12-31T20:55 | Opening range 30m | sell | SQQQ | 21.02 | 0.15 | end-of-day flatten |
| 2026-12-31T20:55 | Opening range 15m | sell | SQQQ | 17.95 | 0.13 | end-of-day flatten |
| 2026-12-31T20:50 | OBV trend · 1h | buy | MSTR | 5.63 | — | rebalance up |
| 2026-12-31T20:50 | OBV trend · 1h | sell | AMZN | 11.04 | 0.03 | target is flat |
| 2026-12-31T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | SQQQ | 86.67 | — | entry |
| 2026-12-31T20:30 | Stochastic reversion · 1h | buy | PLTR | 2.41 | — | entry |
| 2026-12-31T20:30 | Stochastic reversion · 1h | buy | IWM | 2.41 | — | entry |
| 2026-12-31T20:30 | Stochastic reversion · 1h | sell | TSLA | 4.11 | 0.09 | exit signal |
| 2026-12-31T20:30 | VWAP reversion · 1h | buy | ETHU | 3.80 | — | rebalance up |
| 2026-12-31T20:30 | VWAP reversion · 1h | sell | NVDA | 7.61 | 0.02 | exit signal |
| 2026-12-31T20:30 | Connors RSI(2) · 1h | sell | QQQ | 15.85 | 0.09 | exit signal |
| 2026-12-31T20:30 | Bollinger breakout · 1h | buy | TSLA | 16.00 | — | entry signal |
| 2026-12-31T20:30 | OBV trend · 1h | buy | MSTR | 5.41 | — | entry signal |
| 2026-12-31T20:30 | OBV trend · 1h | buy | ETHU | 9.19 | — | entry signal |
| 2026-12-31T20:30 | OBV trend · 1h | sell | TSLA | 4.68 | 0.05 | rebalance down |
| 2026-12-31T20:30 | OBV trend · 1h | sell | BITX | 4.59 | 0.04 | rebalance down |
| 2026-12-31T20:30 | Heikin-Ashi · 1h | sell | SQQQ | 14.42 | -0.22 | exit signal |
| 2026-12-31T20:30 | Parabolic SAR · 1h | buy | TSLA | 18.48 | — | entry signal |
| 2026-12-31T20:30 | Supertrend · 1h | buy | TSLA | 8.66 | — | entry signal |
| 2026-12-31T20:30 | MACD zero-line · 1h | buy | TSLA | 15.39 | — | entry signal |
| 2026-12-31T20:20 | VWAP reversion · 1h | buy | ETHU | 8.29 | — | entry |
| 2026-12-31T20:20 | VWAP reversion · 1h | sell | XRP-USD | 4.11 | -0.00 | rebalance down |
| 2026-12-31T20:20 | VWAP reversion · 1h | sell | COIN | 4.18 | 0.02 | rebalance down |
| 2026-12-31T20:10 | VWAP reversion · 1h | buy | BITX | 11.68 | — | entry |
| 2026-12-31T20:10 | VWAP reversion · 1h | sell | SOL-USD | 5.96 | -0.03 | rebalance down |
| 2026-12-31T20:10 | VWAP reversion · 1h | sell | MSTR | 5.71 | -0.04 | rebalance down |
| 2026-12-31T20:05 | VWAP reversion · 1h | buy | NVDA | 7.59 | — | entry |
| 2026-12-31T20:05 | VWAP reversion · 1h | sell | XRP-USD | 3.65 | 0.00 | rebalance down |
| 2026-12-31T20:05 | VWAP reversion · 1h | sell | COIN | 3.62 | 0.00 | rebalance down |
| 2026-12-31T20:00 | Connors RSI(2) · 1h | sell | ETH-USD | 15.82 | -0.16 | exit signal |
| 2026-12-31T20:00 | Connors RSI(2) · 1h | sell | BTC-USD | 15.76 | -0.02 | exit signal |
| 2026-12-31T19:55 | EMA 9/21 cross · 1h | buy | TSLA | 2.85 | — | rebalance up |
| 2026-12-31T19:55 | EMA 9/21 cross · 1h | sell | MSTR | 2.85 | 0.06 | rebalance down |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
