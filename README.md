# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2027-01-01T04:51:05.000100+00:00 · 122468 ticks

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
| Copy: Insider buying | 2026-12-31 | KOD 12%, UTI 12%, KYMR 12%, BORR 12%, PRLD 12%, TEAM 12%, NESR 12%, DMRA 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: <urlopen error timed out> |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-31)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.60 · VIX 17.69 · last follow-through day 2026-11-11

Best bullish scores: PLTR 7.0, TSLA 6.0, AMZN 5.9, META 5.3, SPY 3.2, QQQ 3.0

### AI bees (Jev: typesafe/jev-1.13)

Today: 4305 decisions in 861 calls, $0.0601 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2027-01-01T04:51 | 4 / 1 / 0 | cash |  |
| Breezy | 2027-01-01T04:51 | 0 / 5 / 0 | cash |  |
| Boozy | 2027-01-01T04:51 | 3 / 2 / 0 | ETH-USD 50% |  |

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
| 10 | Copy: Insider buying | copy | 98.88 | -1.12 | 98 | 44.9 | 13.74 | 2.16 | -12.34 | 76 |
| 11 | Hold SPY | benchmark | 98.30 | -1.70 | 0 | — | -5.23 | -1.11 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Agent (rotation) | meta | 94.97 | -5.04 | 421 | 35.9 | 1.36 | 0.50 | -7.58 | 214 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.32 | -5.68 | 0 | — | -5.97 | -1.09 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.67 | -7.33 | 67 | 26.9 | -7.01 | -0.79 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.92 | -13.08 | 38 | 18.4 | -5.21 | -5.04 | -5.79 | 13 |
| 19 | Opening range 30m | breakout | 83.61 | -16.39 | 721 | 36.1 | -5.94 | -1.68 | -11.06 | 450 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -7.88 | -2.06 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.61 | -19.39 | 185 | 42.7 | -3.62 | -1.13 | -7.24 | 88 |
| 23 | Daily: Bullish score | daily | 80.17 | -19.83 | 28 | 21.4 | -11.22 | -2.96 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.06 | -20.93 | 171 | 21.1 | -11.53 | -4.12 | -12.64 | 59 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.38 | -22.62 | 3 | 0.0 | -9.40 | -0.91 | -23.26 | 1 |
| 26 | Agent | meta | 75.37 | -24.63 | 398 | 40.2 | -15.53 | -3.24 | -18.07 | 203 |
| 27 | Parabolic SAR · 1h | trend | 73.77 | -26.23 | 348 | 29.9 | -19.69 | -3.27 | -26.56 | 197 |
| 28 | VWAP reversion · 1h | reversion | 72.45 | -27.55 | 273 | 40.3 | -23.30 | -4.22 | -24.31 | 137 |
| 29 | Opening range 15m | breakout | 71.43 | -28.57 | 931 | 33.8 | -15.14 | -4.15 | -16.40 | 593 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -20.23 | -2.89 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.53 | -31.47 | 397 | 23.2 | -23.81 | -3.89 | -28.98 | 287 |
| 32 | Volume breakout · 1h | breakout | 68.02 | -31.98 | 294 | 33.7 | -18.37 | -6.46 | -19.72 | 62 |
| 33 | Keltner breakout · 1h | breakout | 67.77 | -32.23 | 244 | 28.7 | -25.73 | -5.64 | -26.54 | 158 |
| 34 | RSI momentum · 1h | momentum | 65.83 | -34.17 | 299 | 22.1 | -26.46 | -4.95 | -30.19 | 171 |
| 35 | Supertrend · 1h | trend | 65.13 | -34.87 | 329 | 27.1 | -23.90 | -4.09 | -26.83 | 188 |
| 36 | Bollinger breakout · 1h | breakout | 63.95 | -36.05 | 341 | 27.9 | -24.96 | -4.73 | -26.58 | 203 |
| 37 | Ichimoku · 1h | trend | 63.67 | -36.33 | 177 | 16.9 | -18.25 | -4.24 | -24.01 | 94 |
| 38 | Hold BTC | benchmark | 63.65 | -36.35 | 7 | 14.3 | -36.53 | -3.52 | -49.18 | 1 |
| 39 | Donchian 55/20 · 1h | breakout | 63.24 | -36.76 | 159 | 15.7 | -27.59 | -6.57 | -29.48 | 98 |
| 40 | Connors RSI(2) · 1h | reversion | 63.20 | -36.80 | 397 | 38.0 | -18.97 | -10.39 | -19.39 | 139 |
| 41 | MACD zero-line · 1h | trend | 61.56 | -38.44 | 291 | 25.8 | -22.40 | -4.78 | -24.58 | 162 |
| 42 | Max aggression: 1-day momentum | meta | 61.47 | -38.53 | 53 | 30.2 | -30.34 | -0.96 | -55.29 | 35 |
| 43 | Donchian 20/10 · 1h | breakout | 60.71 | -39.29 | 299 | 23.4 | -25.85 | -4.82 | -26.58 | 184 |
| 44 | Stochastic reversion · 1h | reversion | 60.19 | -39.81 | 673 | 39.2 | -32.87 | -3.40 | -36.50 | 451 |
| 45 | EMA 20/50 cross · 1h | trend | 59.42 | -40.58 | 203 | 12.3 | -28.77 | -6.52 | -30.29 | 113 |
| 46 | Heikin-Ashi · 1h | trend | 58.19 | -41.81 | 851 | 26.7 | -39.06 | -6.11 | -39.12 | 593 |
| 47 | EMA 9/21 cross · 1h | trend | 56.79 | -43.21 | 443 | 17.8 | -23.19 | -4.07 | -28.19 | 244 |
| 48 | Triple EMA stack · 1h | trend | 56.56 | -43.44 | 282 | 17.0 | -30.19 | -6.54 | -31.47 | 163 |
| 49 | ROC + volume · 1h | momentum | 56.43 | -43.56 | 715 | 29.2 | -30.06 | -4.70 | -33.93 | 309 |
| 50 | Max aggression: 5-day momentum | meta | 55.47 | -44.53 | 42 | 35.7 | -37.10 | -1.07 | -54.73 | 23 |
| 51 | OBV trend · 1h | momentum | 55.06 | -44.94 | 556 | 21.6 | -37.18 | -8.17 | -38.67 | 245 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.71 | -7.85 | -56.48 | 631 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -51.99 | -8.07 | -52.29 | 601 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.61 | -31.45 | -98.61 | 5245 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.14 | -25.46 | -83.16 | 1342 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.41 | -36.65 | -92.41 | 2232 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.39 | -22.54 | -88.39 | 1772 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.14 | -25.95 | -88.14 | 2147 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.39 | -22.46 | -82.40 | 1751 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.33 | -36.26 | -97.33 | 3211 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.49 | -36.67 | -95.49 | 3193 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.63 | -30.16 | -91.63 | 2258 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.27 | -27.37 | -79.31 | 1486 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.64 | -44.66 | -99.64 | 5974 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -44.90 | -6.73 | -48.50 | 460 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.87 | -25.52 | -89.87 | 2324 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.35 | -34.14 | -93.36 | 2946 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -48.66 | -99.68 | 5668 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.47 | -32.65 | -91.47 | 2099 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.26 | -22.53 | -53.26 | 635 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.52 | -24.02 | -83.52 | 1895 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.37 | -9.09 | -54.40 | 1123 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.35 | -40.13 | -95.35 | 2969 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.53 | -3.79 | -32.84 | 192 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.83 | -5.68 | -45.63 | 478 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.99 | -45.57 | -98.99 | 4843 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.36 | -19.17 | -68.36 | 1224 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.65 | -32.55 | -92.65 | 2599 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -32.87 | -3.57 | -39.68 | 412 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.55 | -4.65 | -44.17 | 239 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.68 | -24.80 | -80.17 | 1549 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.62 | -45.92 | -99.62 | 6058 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.48 | -27.79 | -92.50 | 2393 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.47 | -22.84 | -86.54 | 1943 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.28 | -27.84 | -91.31 | 2070 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.95 | -40.06 | -97.95 | 3843 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.88 | -35.35 | -89.88 | 2207 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.26 | -21.12 | -63.26 | 807 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.73 | -14.31 | -59.97 | 1062 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.85 | -16.02 | -85.93 | 1859 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.95 | -41.14 | -97.95 | 4216 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -88.81 | -99.89 | 7692 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.69 | -5.59 | -39.50 | 192 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -36.14 | -4.66 | -40.92 | 245 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2027-01-01T03:00 | VWAP reversion · 1h | sell | XRP-USD | 14.47 | -0.01 | exit signal |
| 2027-01-01T02:15 | VWAP reversion · 1h | sell | XRP-USD | 3.62 | -0.01 | rebalance down |
| 2027-01-01T01:00 | VWAP reversion · 1h | buy | XRP-USD | 4.00 | — | rebalance up |
| 2027-01-01T01:00 | VWAP reversion · 1h | sell | SOL-USD | 12.12 | 0.05 | exit signal |
| 2027-01-01T01:00 | Heikin-Ashi · 1h | sell | SOL-USD | 14.44 | -0.15 | exit signal |
| 2027-01-01T00:00 | ADX DI cross · 1h | sell | SOL-USD | 16.90 | -0.21 | exit signal |
| 2026-12-31T23:10 | VWAP reversion · 1h | buy | XRP-USD | 3.81 | — | rebalance up |
| 2026-12-31T23:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.58 | — | entry signal |
| 2026-12-31T23:00 | ADX DI cross · 1h | buy | SOL-USD | 17.11 | — | entry signal |
| 2026-12-31T22:00 | ADX DI cross · 1h | buy | ETH-USD | 17.22 | — | entry signal |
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

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
