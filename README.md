# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2027-01-01T00:55:05.000160+00:00 · 122237 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.35 (-24.64%)

Closed trades 398, win rate 40.2%, fees £9.59, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.14 | +0.09 |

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

Today: 840 decisions in 168 calls, $0.0117 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2027-01-01T00:55 | 2 / 3 / 0 | cash |  |
| Breezy | 2027-01-01T00:55 | 0 / 5 / 0 | cash |  |
| Boozy | 2027-01-01T00:55 | 2 / 3 / 0 | SOL-USD 51% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Supertrend | UPRO | 2.20 | +2.75% | 6 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| Donchian 20/10 | SQQQ | 2.12 | +7.34% | 6 |
| EMA 9/21 cross | SQQQ | 2.00 | +6.37% | 7 |
| MACD zero-line | SQQQ | 1.93 | +5.90% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.56 | 21.56 | 0 | — | 6.54 | 2.30 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.53 | 14.53 | 55 | 43.6 | 14.22 | 3.10 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 43 | 55.8 | -0.16 | 0.17 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -0.84 | -0.08 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 12.86 | 3.69 | -3.64 | 184 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.31 | -4.17 | 20 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 99.32 | -0.69 | 0 | — | 2.15 | 0.59 | -11.14 | 1 |
| 10 | Copy: Insider buying | copy | 98.80 | -1.20 | 98 | 44.9 | 13.74 | 2.14 | -12.34 | 76 |
| 11 | Hold SPY | benchmark | 98.22 | -1.78 | 0 | — | -5.23 | -1.10 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.09 | -5.62 | -6.43 | 40 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 14 | Agent (rotation) | meta | 94.97 | -5.04 | 421 | 35.9 | 3.57 | 1.11 | -7.58 | 224 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.25 | -5.75 | 0 | — | -5.97 | -1.08 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.67 | -7.33 | 67 | 26.9 | -7.01 | -0.78 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.92 | -13.08 | 38 | 18.4 | -5.24 | -5.01 | -5.81 | 13 |
| 19 | Opening range 30m | breakout | 83.61 | -16.39 | 721 | 36.1 | -5.95 | -1.67 | -11.06 | 450 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -7.88 | -2.04 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.61 | -19.39 | 185 | 42.7 | -4.05 | -1.27 | -7.24 | 93 |
| 23 | Daily: Bullish score | daily | 80.11 | -19.89 | 28 | 21.4 | -11.22 | -2.93 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.04 | -20.96 | 171 | 21.1 | -11.76 | -4.17 | -12.87 | 60 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.31 | -22.69 | 3 | 0.0 | -9.40 | -0.90 | -23.26 | 1 |
| 26 | Agent | meta | 75.35 | -24.64 | 398 | 40.2 | -15.84 | -3.29 | -18.17 | 209 |
| 27 | Parabolic SAR · 1h | trend | 73.71 | -26.29 | 348 | 29.9 | -19.92 | -3.28 | -26.56 | 198 |
| 28 | VWAP reversion · 1h | reversion | 72.49 | -27.51 | 271 | 40.2 | -21.79 | -3.88 | -22.92 | 136 |
| 29 | Opening range 15m | breakout | 71.43 | -28.57 | 931 | 33.8 | -15.15 | -4.12 | -16.40 | 593 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -20.23 | -2.87 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.55 | -31.45 | 397 | 23.2 | -23.88 | -3.88 | -28.98 | 287 |
| 32 | Volume breakout · 1h | breakout | 68.01 | -31.99 | 294 | 33.7 | -18.37 | -6.40 | -19.72 | 62 |
| 33 | Keltner breakout · 1h | breakout | 67.76 | -32.24 | 244 | 28.7 | -25.79 | -5.61 | -26.54 | 158 |
| 34 | RSI momentum · 1h | momentum | 65.78 | -34.22 | 299 | 22.1 | -26.58 | -4.93 | -30.19 | 172 |
| 35 | Supertrend · 1h | trend | 65.08 | -34.92 | 329 | 27.1 | -23.35 | -3.93 | -26.67 | 187 |
| 36 | Bollinger breakout · 1h | breakout | 63.93 | -36.07 | 341 | 27.9 | -24.96 | -4.69 | -26.58 | 203 |
| 37 | Hold BTC | benchmark | 63.74 | -36.26 | 7 | 14.3 | -36.50 | -3.48 | -49.18 | 1 |
| 38 | Ichimoku · 1h | trend | 63.67 | -36.33 | 177 | 16.9 | -18.25 | -4.21 | -24.01 | 94 |
| 39 | Donchian 55/20 · 1h | breakout | 63.24 | -36.76 | 159 | 15.7 | -27.55 | -6.50 | -29.48 | 98 |
| 40 | Connors RSI(2) · 1h | reversion | 63.20 | -36.80 | 397 | 38.0 | -18.97 | -10.28 | -19.39 | 139 |
| 41 | MACD zero-line · 1h | trend | 61.53 | -38.47 | 291 | 25.8 | -22.65 | -4.80 | -24.58 | 163 |
| 42 | Max aggression: 1-day momentum | meta | 61.42 | -38.58 | 53 | 30.2 | -30.34 | -0.95 | -55.29 | 35 |
| 43 | Donchian 20/10 · 1h | breakout | 60.68 | -39.32 | 299 | 23.4 | -25.85 | -4.78 | -26.58 | 184 |
| 44 | Stochastic reversion · 1h | reversion | 60.16 | -39.84 | 673 | 39.2 | -32.85 | -3.37 | -36.50 | 451 |
| 45 | EMA 20/50 cross · 1h | trend | 59.41 | -40.59 | 203 | 12.3 | -28.74 | -6.48 | -30.17 | 113 |
| 46 | Heikin-Ashi · 1h | trend | 58.24 | -41.76 | 850 | 26.7 | -39.11 | -6.06 | -39.21 | 594 |
| 47 | EMA 9/21 cross · 1h | trend | 56.75 | -43.25 | 443 | 17.8 | -24.45 | -4.29 | -28.51 | 249 |
| 48 | Triple EMA stack · 1h | trend | 56.52 | -43.48 | 282 | 17.0 | -29.84 | -6.38 | -31.47 | 161 |
| 49 | ROC + volume · 1h | momentum | 56.39 | -43.61 | 715 | 29.2 | -30.06 | -4.66 | -33.93 | 309 |
| 50 | Max aggression: 5-day momentum | meta | 55.47 | -44.53 | 42 | 35.7 | -37.10 | -1.06 | -54.73 | 23 |
| 51 | OBV trend · 1h | momentum | 55.01 | -44.98 | 556 | 21.6 | -37.94 | -8.23 | -39.31 | 245 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.27 | -7.91 | -56.63 | 635 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -51.97 | -7.99 | -52.29 | 601 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.60 | -31.24 | -98.60 | 5245 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.11 | -25.36 | -83.12 | 1342 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.42 | -36.52 | -92.42 | 2233 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.38 | -22.52 | -88.40 | 1772 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.13 | -25.99 | -88.21 | 2147 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.59 | -22.47 | -82.60 | 1759 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.34 | -36.08 | -97.34 | 3212 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.48 | -36.54 | -95.48 | 3191 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.59 | -29.33 | -91.59 | 2256 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.20 | -27.49 | -79.32 | 1484 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.64 | -44.07 | -99.64 | 5976 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -45.38 | -6.77 | -48.50 | 464 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.84 | -25.45 | -89.91 | 2323 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.47 | -34.10 | -93.48 | 2959 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -48.44 | -99.68 | 5674 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.46 | -32.29 | -91.46 | 2099 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.44 | -22.83 | -53.44 | 638 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.44 | -23.49 | -83.44 | 1894 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.44 | -9.08 | -54.53 | 1121 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.37 | -40.51 | -95.38 | 2971 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.92 | -4.48 | -37.63 | 194 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.81 | -5.63 | -45.63 | 478 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -45.11 | -99.00 | 4848 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.36 | -19.18 | -68.39 | 1224 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.66 | -32.59 | -92.66 | 2599 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -32.84 | -3.54 | -39.68 | 412 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.55 | -4.61 | -44.17 | 239 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.64 | -24.96 | -80.17 | 1548 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.62 | -45.38 | -99.62 | 6062 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.51 | -27.55 | -92.54 | 2395 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.64 | -22.76 | -86.72 | 1947 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.25 | -27.34 | -91.32 | 2067 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.97 | -39.74 | -97.97 | 3845 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.81 | -35.18 | -89.87 | 2201 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.23 | -21.17 | -63.26 | 809 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.75 | -14.50 | -60.05 | 1063 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.10 | -16.03 | -86.20 | 1863 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.97 | -40.92 | -97.97 | 4219 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -85.12 | -99.89 | 7696 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.45 | -5.67 | -39.50 | 192 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -36.49 | -4.68 | -40.92 | 250 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-31T20:10 | VWAP reversion · 1h | buy | BITX | 11.68 | — | entry |
| 2026-12-31T20:10 | VWAP reversion · 1h | sell | SOL-USD | 5.96 | -0.03 | rebalance down |
| 2026-12-31T20:10 | VWAP reversion · 1h | sell | MSTR | 5.71 | -0.04 | rebalance down |
| 2026-12-31T20:05 | VWAP reversion · 1h | buy | NVDA | 7.59 | — | entry |
| 2026-12-31T20:05 | VWAP reversion · 1h | sell | XRP-USD | 3.65 | 0.00 | rebalance down |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
