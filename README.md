# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T19:55:05.000145+00:00 · 121942 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.28 (-24.72%)

Closed trades 397, win rate 40.1%, fees £9.58, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.11 | +0.05 |
| TSLA | 15.09 | +0.05 |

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

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 23.05 · VIX 16.82 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 41991 decisions in 3555 calls, $0.5207 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T19:55 | 9 / 17 / 3 | ARKK 16%, AMZN 16%, MSTR 15%, UPRO 14% |  |
| Breezy | 2026-12-31T19:55 | 0 / 27 / 2 | cash |  |
| Boozy | 2026-12-31T19:55 | 10 / 18 / 1 | MSTR 78% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.60 | 21.60 | 0 | — | 6.85 | 2.40 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 115.09 | 15.09 | 54 | 42.6 | 14.77 | 3.22 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.76 | 5.75 | 42 | 54.8 | -0.59 | 0.12 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -1.29 | -0.21 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 12.70 | 3.67 | -3.64 | 185 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 9 | Copy: Insider buying | copy | 99.10 | -0.90 | 98 | 44.9 | 14.06 | 2.20 | -12.34 | 76 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 98.82 | -1.18 | 0 | — | 2.62 | 0.69 | -11.14 | 1 |
| 11 | Hold SPY | benchmark | 98.09 | -1.91 | 0 | — | -5.51 | -1.18 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 14 | Agent (rotation) | meta | 95.12 | -4.88 | 420 | 35.7 | 3.78 | 1.17 | -7.58 | 216 |
| 15 | Copy: Congress Democrats (NANC) | copy | 93.97 | -6.04 | 0 | — | -6.58 | -1.21 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.12 | -6.88 | 66 | 25.8 | -6.56 | -0.72 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.76 | -5.62 | -6.08 | 13 |
| 19 | Opening range 30m | breakout | 83.72 | -16.29 | 720 | 36.0 | -5.65 | -1.59 | -11.06 | 450 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.08 | -2.11 | -11.85 | 69 |
| 22 | Agent (aggressive) | meta | 80.50 | -19.50 | 184 | 42.4 | -4.18 | -1.32 | -7.24 | 93 |
| 23 | Daily: Bullish score | daily | 79.88 | -20.12 | 28 | 21.4 | -10.95 | -2.88 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 78.95 | -21.05 | 171 | 21.1 | -13.56 | -5.00 | -14.52 | 61 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 76.86 | -23.14 | 3 | 0.0 | -10.11 | -1.00 | -23.39 | 1 |
| 26 | Agent | meta | 75.28 | -24.72 | 397 | 40.1 | -16.63 | -3.48 | -18.86 | 208 |
| 27 | Parabolic SAR · 1h | trend | 73.73 | -26.27 | 348 | 29.9 | -20.15 | -3.35 | -26.56 | 199 |
| 28 | VWAP reversion · 1h | reversion | 72.34 | -27.66 | 270 | 40.0 | -22.53 | -4.08 | -23.43 | 134 |
| 29 | Opening range 15m | breakout | 71.52 | -28.48 | 930 | 33.8 | -14.88 | -4.07 | -16.40 | 593 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -19.69 | -2.86 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.87 | -31.13 | 396 | 23.2 | -26.85 | -4.64 | -31.30 | 279 |
| 32 | Volume breakout · 1h | breakout | 68.11 | -31.89 | 294 | 33.7 | -17.82 | -6.24 | -19.13 | 61 |
| 33 | Keltner breakout · 1h | breakout | 67.85 | -32.15 | 244 | 28.7 | -26.64 | -5.93 | -27.34 | 162 |
| 34 | RSI momentum · 1h | momentum | 65.93 | -34.07 | 299 | 22.1 | -27.56 | -5.23 | -30.88 | 172 |
| 35 | Supertrend · 1h | trend | 65.18 | -34.82 | 329 | 27.1 | -22.74 | -3.93 | -26.54 | 186 |
| 36 | Bollinger breakout · 1h | breakout | 64.10 | -35.90 | 341 | 27.9 | -24.76 | -4.70 | -26.58 | 202 |
| 37 | Hold BTC | benchmark | 63.87 | -36.13 | 7 | 14.3 | -36.00 | -3.46 | -49.18 | 1 |
| 38 | Ichimoku · 1h | trend | 63.67 | -36.33 | 177 | 16.9 | -18.25 | -4.24 | -24.01 | 94 |
| 39 | Connors RSI(2) · 1h | reversion | 63.25 | -36.75 | 394 | 38.1 | -18.92 | -10.39 | -19.39 | 139 |
| 40 | Donchian 55/20 · 1h | breakout | 63.22 | -36.78 | 159 | 15.7 | -27.89 | -6.64 | -29.48 | 99 |
| 41 | MACD zero-line · 1h | trend | 61.71 | -38.29 | 291 | 25.8 | -22.26 | -4.79 | -24.10 | 160 |
| 42 | Max aggression: 1-day momentum | meta | 61.58 | -38.42 | 53 | 30.2 | -30.34 | -0.95 | -55.29 | 36 |
| 43 | Donchian 20/10 · 1h | breakout | 60.72 | -39.28 | 299 | 23.4 | -26.21 | -4.90 | -26.93 | 185 |
| 44 | Stochastic reversion · 1h | reversion | 59.96 | -40.03 | 672 | 39.1 | -33.04 | -3.42 | -36.33 | 453 |
| 45 | EMA 20/50 cross · 1h | trend | 59.36 | -40.64 | 203 | 12.3 | -27.90 | -6.49 | -28.68 | 116 |
| 46 | Heikin-Ashi · 1h | trend | 58.46 | -41.54 | 849 | 26.7 | -38.48 | -6.02 | -38.80 | 593 |
| 47 | EMA 9/21 cross · 1h | trend | 56.75 | -43.25 | 443 | 17.8 | -24.11 | -4.45 | -28.18 | 247 |
| 48 | ROC + volume · 1h | momentum | 56.53 | -43.47 | 715 | 29.2 | -30.69 | -4.85 | -33.95 | 308 |
| 49 | Triple EMA stack · 1h | trend | 56.50 | -43.50 | 282 | 17.0 | -34.10 | -7.87 | -34.61 | 166 |
| 50 | Max aggression: 5-day momentum ⏸ | meta | 55.47 | -44.53 | 42 | 35.7 | -47.84 | -1.73 | -58.72 | 24 |
| 51 | OBV trend · 1h | momentum | 54.99 | -45.01 | 555 | 21.4 | -36.09 | -8.17 | -37.28 | 242 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.33 | -8.32 | -57.95 | 603 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.24 | -8.16 | -52.59 | 587 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.62 | -31.99 | -98.62 | 5245 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.87 | -25.41 | -83.01 | 1325 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.38 | -37.45 | -92.44 | 2229 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.35 | -22.87 | -88.43 | 1762 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.07 | -26.33 | -88.26 | 2132 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.91 | -23.18 | -82.92 | 1770 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.28 | -37.08 | -97.29 | 3207 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.58 | -37.28 | -95.58 | 3180 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.62 | -30.62 | -91.62 | 2249 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.25 | -28.23 | -79.35 | 1485 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.64 | -46.51 | -99.64 | 5976 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -43.78 | -6.45 | -47.24 | 465 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.84 | -25.97 | -89.98 | 2319 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.54 | -35.67 | -93.56 | 2967 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.97 | -99.68 | 5670 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.42 | -33.07 | -91.48 | 2089 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.68 | -23.20 | -53.68 | 641 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.47 | -24.05 | -83.49 | 1885 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.81 | -9.04 | -53.93 | 1105 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.43 | -42.05 | -95.44 | 2980 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -39.31 | -4.92 | -42.57 | 198 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.06 | -5.70 | -45.73 | 463 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -47.61 | -99.00 | 4846 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.24 | -19.46 | -68.32 | 1217 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.64 | -33.42 | -92.70 | 2589 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -32.87 | -3.57 | -39.51 | 409 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.98 | -4.72 | -44.10 | 234 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.63 | -25.22 | -80.29 | 1532 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.62 | -47.83 | -99.62 | 6063 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.61 | -28.54 | -92.63 | 2402 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.32 | -23.04 | -86.39 | 1939 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.16 | -27.84 | -91.22 | 2061 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.98 | -41.57 | -97.99 | 3847 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.81 | -35.80 | -89.98 | 2198 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.40 | -21.69 | -63.40 | 814 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.52 | -14.40 | -60.23 | 1053 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.04 | -16.17 | -86.14 | 1866 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.96 | -42.72 | -97.97 | 4217 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -101.26 | -99.89 | 7689 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.22 | -5.49 | -39.48 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -33.48 | -4.48 | -39.32 | 221 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T19:55 | EMA 9/21 cross · 1h | buy | TSLA | 2.85 | — | rebalance up |
| 2026-12-31T19:55 | EMA 9/21 cross · 1h | sell | MSTR | 2.85 | 0.06 | rebalance down |
| 2026-12-31T19:40 | Agent (aggressive) | buy | TSLA | 40.19 | — | following Ichimoku, Z-score reversion |
| 2026-12-31T19:40 | Agent | buy | TSLA | 15.04 | — | following Ichimoku, Z-score reversion |
| 2026-12-31T19:40 | VWAP reversion · 1h | buy | COIN | 18.05 | — | entry |
| 2026-12-31T19:40 | RSI momentum · 1h | buy | SQQQ | 3.31 | — | rebalance up |
| 2026-12-31T19:35 | EMA 20/50 cross · 1h | buy | PLTR | 2.97 | — | rebalance up |
| 2026-12-31T19:35 | EMA 20/50 cross · 1h | buy | AMZN | 2.97 | — | rebalance up |
| 2026-12-31T19:30 | Stochastic reversion · 1h | buy | GOOGL | 2.30 | — | entry |
| 2026-12-31T19:30 | Stochastic reversion · 1h | sell | AMD | 3.06 | -0.07 | rebalance down |
| 2026-12-31T19:30 | Connors RSI(2) · 1h | buy | QQQ | 3.16 | — | rebalance up |
| 2026-12-31T19:30 | Connors RSI(2) · 1h | buy | ETH-USD | 5.27 | — | rebalance up |
| 2026-12-31T19:30 | Connors RSI(2) · 1h | buy | BTC-USD | 6.11 | — | rebalance up |
| 2026-12-31T19:30 | Connors RSI(2) · 1h | sell | META | 5.04 | 0.01 | exit signal |
| 2026-12-31T19:30 | Connors RSI(2) · 1h | sell | AMZN | 12.67 | 0.08 | exit signal |
| 2026-12-31T19:30 | Connors RSI(2) · 1h | sell | AMD | 12.61 | -0.19 | exit signal |
| 2026-12-31T19:30 | Trend pullback · 1h | buy | TSLA | 19.71 | — | entry signal |
| 2026-12-31T19:30 | Triple EMA stack · 1h | buy | TSLA | 14.07 | — | entry signal |
| 2026-12-31T19:30 | EMA 20/50 cross · 1h | buy | BTC-USD | 2.98 | — | rebalance up |
| 2026-12-31T19:30 | EMA 20/50 cross · 1h | sell | SPY | 11.82 | 0.02 | exit signal |
| 2026-12-31T19:30 | EMA 9/21 cross · 1h | buy | TSLA | 5.81 | — | entry signal |
| 2026-12-31T19:30 | EMA 9/21 cross · 1h | sell | PLTR | 2.92 | 0.11 | rebalance down |
| 2026-12-31T19:30 | EMA 9/21 cross · 1h | sell | BITX | 2.89 | 0.11 | rebalance down |
| 2026-12-31T18:35 | OBV trend · 1h | buy | BITX | 2.74 | — | rebalance up |
| 2026-12-31T18:30 | Stochastic reversion · 1h | buy | ETH-USD | 2.15 | — | entry |
| 2026-12-31T18:30 | Stochastic reversion · 1h | buy | DOGE-USD | 2.39 | — | entry |
| 2026-12-31T18:30 | Stochastic reversion · 1h | buy | AMZN | 2.39 | — | entry signal |
| 2026-12-31T18:30 | Stochastic reversion · 1h | buy | AAPL | 2.39 | — | entry signal |
| 2026-12-31T18:30 | Stochastic reversion · 1h | sell | MSTR | 3.22 | 0.01 | rebalance down |
| 2026-12-31T18:30 | Stochastic reversion · 1h | sell | LABU | 3.05 | -0.04 | rebalance down |
| 2026-12-31T18:30 | Stochastic reversion · 1h | sell | BTC-USD | 3.03 | -0.02 | rebalance down |
| 2026-12-31T18:30 | Connors RSI(2) · 1h | buy | META | 5.02 | — | entry signal |
| 2026-12-31T18:30 | Connors RSI(2) · 1h | sell | ETH-USD | 5.02 | -0.11 | rebalance down |
| 2026-12-31T18:30 | Bollinger breakout · 1h | sell | TSLA | 15.97 | -0.16 | exit signal |
| 2026-12-31T18:30 | ROC + volume · 1h | buy | ETHU | 14.05 | — | entry |
| 2026-12-31T18:30 | Trend pullback · 1h | sell | TSLA | 19.55 | -0.20 | exit signal |
| 2026-12-31T18:30 | Triple EMA stack · 1h | sell | TSLA | 13.98 | -0.14 | exit signal |
| 2026-12-31T18:30 | EMA 20/50 cross · 1h | buy | TSLA | 3.41 | — | rebalance up |
| 2026-12-31T18:30 | EMA 20/50 cross · 1h | buy | SPY | 3.37 | — | rebalance up |
| 2026-12-31T18:30 | EMA 20/50 cross · 1h | buy | PLTR | 3.34 | — | rebalance up |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
